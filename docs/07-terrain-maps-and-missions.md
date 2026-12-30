# 07 — Terrain, maps and missions

> Initial research: FURRO404, the initial 3D replay viewer and terrain decode. https://github.com/FURRO404
> Contributors: DagorEngine by Gaijin Entertainment (the landmesh source); wt-heatmaps by maxsupermanhd (coordinate math); War-Thunder-Datamine by gszabi99; Dagor-Asset-Explorer by Gredwitch (DBLD tags).
> Section 4 initial research: wt-heatmaps by maxsupermanhd (flexcoral), 2026-07-02. https://github.com/maxsupermanhd/wt-heatmaps
> Section 4 contributors: wrpl-inspector by maxsupermanhd (carve and ingest).

This document is a decode reference for War Thunder terrain, level props,
terrain color, coordinates and terrain sampling, the level catalog, and mission
rules. The team reconstructs terrain and props from the level `.bin` file. The
team does not estimate color from the map image.

The block framing, the codec names, and the coordinate math come from a
terrain extraction pipeline and from the DagorEngine source. Keep the exact
offsets and codec names in this file.

Read these related documents:

- [`02-file-formats.md`](02-file-formats.md) covers the `.blk`/`.blkx` and
  `vromfs` containers that hold level and mission data.
- [`04-localhost-8111-api.md`](04-localhost-8111-api.md) covers the localhost
  `8111` map API and the normalized map coordinates.
- [`08-vehicles-and-models.md`](08-vehicles-and-models.md) covers vehicle models
  and the shared model geometry pipeline.

---

## 1. Heightmap decode

A level `.bin` file is a Dagor `DBLD3x64` container. It holds two terrain
heightfields:

- The `HM2` block holds a fine heightmap for the 4 km battle crop.
- The `lmap` block holds a LandRayTracer dump for the whole level.

### 1.1 The Oodle (ooz/Kraken) codec

Both heightfields compress their payload with the Oodle Kraken codec. The team
decodes it on Linux with the vendored `ooz_linux` tool. The Dagor block header
marks the codec in its top two bits. Flag value `2` means OODLE (Kraken). Flag
value `1` means ZSTD.

The `HM2` payload is a raw Kraken stream. It has no size prefix. To decode it,
prepend an 8-byte little-endian `uint64` that holds the decompressed size, then
run `ooz_linux -d -f in out`.

The `RIGz` prop stream and the `dxp` texture stream use a different framing. See
section 2.

### 1.2 The HM2 block (battle crop)

The 4 km playable tank area uses a Dagor `HM2` `CompressedHeightmap`. Find the
`HM2` literal in the file. The header starts at `tag_offset+3`, because the NUL
of the 4-character tag overlaps the first byte of `cell`.

```
HM2 header (little-endian, starts at tag_offset+3):
  float32  cell          cell size in metres
  float32  hMin          minimum world height
  float32  hScale        height scale
  float32  ofsX          world X offset of the grid origin
  float32  ofsY          world Z offset of the grid origin
  int32    width  | (version << 24)
  int32    height | (mirror  << 31)
  int32[4] exclude bounding box
  int32    chunkSz       (present only when version == 2)

  chunkSz = 0x403 (Rheinland):
    block_shift = chunkSz & 0xFF          = 3
    hrb_subsz   = 1 << ((chunkSz>>8) & 0xF) = 16
    loadData chunk_sz = chunkSz & ~0xFFF  = 0  -> single block

Then one Dagor beginBlock frame:
  int32   (flags << 30) | len30    flags 2=OODLE, 1=ZSTD
  byte[len]  Kraken payload (raw, no size prefix)
```

Compute the decompressed size, prepend it, and decode with `ooz_linux`. For a
2048x2048 map with `block_shift=3` and `hrb_subsz=16` the size is 4543824 bytes:

```
size = ((bw*bh*(4+64)) + 0xF & ~0xF) + sHierGridOffsets[log2(w/hrb_subsz)] * 16
```

Reconstruct the `uint16` heightmap from the decompressed buffer:

```
Buffer layout:
  BlockInfo   : per 8x8 block, u16 mn, u16 delta
  variance    : per block, 64 u8 (cumulative-delta per block, u8 wrap)
  htRangeBlocks : ignore

Per cell:
  raw_u16 = (delta == 0) ? mn : mn + (v*delta + 127) // 255
  cells are row-major   cy*8 + cx
  blocks are row-major  by*bw + bx

World height:
  worldY = hMin + raw_u16 * hScale / 65535
```

The extractor reads `<WT>/levels/<stem>.bin`, decodes the single Oodle block,
reconstructs the 2048x2048 `uint16` grid, converts to metres, and downsamples by
2 to 1024x1024. It writes:

- `<stem>.f32`: row-major `float32` heights in metres, Z rows by X columns.
- `<stem>.json`: world extent, grid dimensions, `cellW`, `hMin`, `hScale`,
  `yMin`, `yMax`.

Verified: the terrain height matches the recorded tank height to about 0.03 m on
HM2 maps.

Limit: the decoder handles single-Oodle-chunk maps only (`chunkSz=0x403`). It
does not handle multi-chunk HM2 yet.

### 1.3 The LandRayTracer full-map heightfield

The `HM2` crop covers about 4 km. The level `.bin` also holds a LandRayTracer
dump inside the `lmap` (LandMeshManager) block. This dump covers the whole map.
Its per-sub-cell `gridHt` array is the terrain maximum-height field. The team
validated it against the HM2 area to mean -0.12 m and standard deviation 0.24 m.
The two fields share the replay/Dagor world frame with no flips.

```
Container path (all little-endian):
  Find the lmap tag. The dump starts at the following lndm magic.

  lndm header:
    char[4] "lndm"
    int32   ver = 4
    float32 gridCellSize
    float32 landCellSize
    int32[2] mapSize
    int32[2] origin
    int32    useTile

  baseDataOffset = lndm + 36   (right after useTile)

  Four ints, each RELATIVE to baseDataOffset (not to lndm):
    int32 meshOfs
    int32 detailOfs
    int32 tileDataOfs
    int32 rayTracerOfs

  At baseDataOffset + rayTracerOfs a Dagor beginBlock frame starts.
  The u32 header is the 4 bytes BEFORE that point (rayTracerOfs == tell()+4):
    fmt = (hdr >> 30) & 3     2=OODLE, 1=ZSTD
    len =  hdr & 0x3FFFFFFF
  For OODLE: the next u32 at block-data start is src_sz (decompressed size),
  then an Oodle stream of len-4 bytes.
```

To decode the Oodle case, prepend `<u64 src_sz>` and run `ooz_linux -d -f in
out`. This matches the HM2 convention.

```
Decompressed dump:
  int32   dump_sz
  char[6] "LTdump"
  int32   numCellsX
  int32   numCellsY
  float32 cellSize
  Point3  ofs   (3 float)
  BBox3   box   (6 float)
  Six Dagor writeTabs, each [int32 count][count x elem], packed, no padding:
    cellsD      64 B each
    grid        u32
    gridHt      f32   <- heights
    allFaces    u16
    allVerts    8 B
    faceIndices u16
```

```
LandRayCellD (64 B):
  vec4f ofs            (16)
  vec4f scale          (16)
  f32   maxHt
  u32   gridHtStart
  u32   gridStart
  u32   fistart_gridsize
  u32   facesStart
  u32   vertsStart
  u32   _resv[2]

  gridSize = fistart_gridsize & 1023   (8..32 -> 256..64 m/texel; 0 = empty)

Height query:
  px = X - ofs.x;  pz = Z - ofs.z
  cx = floor(px / cellSize);  cz = floor(pz / cellSize)
  ci = cx + cz * numCellsX
  g  = gridSize[ci]
  gx = floor(frac_x * g);  gy = floor(frac_z * g)
  height = gridHt[gridHtStart[ci] + gx + gy*g]
```

The `gridHt` value is the sub-cell maximum terrain height. It is a ray-cull
bound. It sits about 10 m above the true surface. The sentinel `-FLT_MAX` marks
an empty sub-cell. `LandRayTracer` is `BaseLandRayTracer<uint16,uint16>`.

The extractor decodes the `gridHt` field and writes `<stem>_full.{f32,json}` at
1024x1024. It fills holes (empty cells and the HM2 band) by an iterative
4-neighbour mean.

### 1.4 How HM2 relates to the full field

The `HM2` crop is fine. The LandRay field is coarse and covers the whole level.
The server attaches the full field as `terrain.full` when HM2 also exists. The
server serves the full field as the primary terrain when HM2 is absent
(LandRay-only levels).

The viewer blends the HM2 crop into the full field over 1.5 km. The blend hides
the seam where the finer HM2 surface meets the coarse LandRay maximum-height
field (a 5 m to 80 m step). This gives real heights to the far terrain under
aircraft. The empty diagonal band of LandRay cells is where the fine HM2 field
takes over.

LandRay-only levels include:

- `arcade_norway_fjords`: +/-16384 m, 32 m/texel.
- `arcade_phiphi_crater`: +/-16384 m, 32 m/texel, 7 landclasses.
- `kursk`: +/-32768 m, 64 m/texel, 7 landclasses, about 241k props.

Source of truth: DagorEngine `prog/gameLibs/landMesh/` (landRayTracer.cpp,
lmeshManager.cpp loadDump) and `prog/engine/ioSys/baseIo.cpp`. The DAE
`dbld.py` `lmap_add`/`ltdu` path is dead code. Its offsets are wrong. Use the
engine source for this block.

### 1.5 The blocks of a level file (census)

After `DBLD`, `3x64` and an `int32` texture count, a level file is a chain of
tagged blocks: `uint32 length` (low 30 bits, counts the tag), then a 4-byte
tag, then the body. The chain ends with `END`. A walk of all 162 level files
of install 2.63.0.47 (2.78 GB) found 27 tags. [verified, 2026-12]

| Tag | Files | Total | Content |
|---|---|---|---|
| `lmap` | 162 | 1119 MB | landmesh: cell meshes, landclasses, DetailMap, ray tracer |
| `TEX` | 162 | 776 MB | embedded DDSx textures (see below) |
| `HM2` | 101 | 327 MB | fine heightmap (section 1.2) |
| `RIGz` | 162 | 298 MB | rendinst instances (section 2) |
| `LMp2` | 159 | 122 MB | physmat map with decals |
| `SCol` | 108 | 58 MB | collision data, no reader in the public engine source |
| `SCN` | 162 | 25 MB | static render scene (bridges, lofts, river banks) |
| `stbl` | 120 | 17 MB | spline intersection table |
| `Lnav` | 108 | 15 MB | navigation mesh |
| `hspl` | 120 | 12 MB | spline paths (name, then in/pos/out points) |
| `Lnvs` | 2 | 8.5 MB | navigation data |
| `RqRL` | 162 | 1.2 MB | list of required resources |
| `spgz` | 120 | 1.0 MB | zstd grid of spline points |
| `Wire` | 32 | 0.6 MB | cables: u32 count, then 32 bytes each: start, radius, end, sag in metres. A negative radius marks a torn cable. y at t (0 to 1) is the straight line plus `4 * sag * t * (t - 1)` |
| `Obj` | 58 | 0.5 MB | objects to place (name, matrices) |
| `FRT` | 1 | 0.4 MB | ray tracer dump |
| `OCCL`, `WCol` | 31, 30 | 0.3 MB each | occluders; water collision |
| `eVER`, `DxP2`, `TEX.`, `WBBX`, `wt3d`, `lmct`, `d2co`, `Lnv2` | | small | version, texture pack list, world box, water marker, colour settings |

- In all 61 `avg_*` levels the `TEX` block holds one texture,
  `<level>_lightmap*`, DXT5 with a full mip chain: 2048x2048 in 50 levels and
  4096x4096 in 11. In the public engine source this texture holds the land
  normal (x, z in the green and alpha channels) and ambient occlusion (blue).
- All 61 `avg_*` levels have an `HM2` block. Grid and cell size: 2048x2048 at
  2 m in 49 levels, 2048x2048 at 1 m in 6, 4096x4096 at 1 m in 2, 4096x4096
  at 0.5 m in 2, 1024x1024 at 2 m in 1, and 2048x2048 at 4 m in 1.

---

## 2. Props and rendinsts

Static props are buildings, trees, vehicles as scenery, debris, fences, and
rocks. War Thunder stores them as rendinsts in the level `.bin` under the `RIGz`
tag. The same `ooz_linux` Kraken decoder reads them.

### 2.1 The RIGz block

Scan for the `RIGz` literal. Validate the next `CompressedData` header, because
the first literal match is a false positive.

```
CompressedData header:
  u24 size
  u8  method     0x80 = Oodle, 0x40 = zstd
```

An Oodle `CompressedData` block has a 4-byte uncompressed-size prefix before the
Kraken stream. This differs from the raw HM2 stream. `ooz_linux` decodes it. The
team prepends the size as a `u64`.

After the tag there are up to 2 layers. Each layer is a `CompressedData`. Layer 0
decompresses to the `RendInstGenData` dump (about 7.0 MB for Rheinland).
Immediately after layer 0 there is `[int32 size][riDataRel block]`, which holds
the per-cell compressed instance streams.

### 2.2 Grid header and pool descriptors

The `RendInstGenData` dump holds the grid parameters and the pool table.

| Field | Description |
|---|---|
| `cellNumW` | grid width (32 Rheinland, 64 Sinai) |
| `cellSz` | cell size in grid units (256 Rheinland, 128 Sinai) |
| `grid2world` | grid-to-world scale (8.0 Rheinland, 16 Sinai) |
| `world0` | world origin (-32768 Rheinland, -65536 Sinai) |
| `perInstDataDwords` | extra per-instance seed dwords (1 for Rheinland) |
| `pregenEnt` tab | pool descriptors |

```
PregenEntPoolDesc (32 B):
  riRes                ptr
  riName               ptr -> asset name
  colPair              8 B
  flags                u32
  paletteRotationCount i32

Flags:
  posInst         =  flags & 1
  paletteRotation = (flags >> 1) & 1
  zeroInstSeeds   = (flags >> 2) & 1
```

`posInst==0` marks a building with a full transform. `posInst==1` marks a tree
with position and palette only. Read the flags raw from the dump at descriptor
`ofs + 24`, because DAE drops bit 2.

### 2.3 Per-cell instance stream

The DAE `getCellEntities` function is wrong for current War Thunder files.
Decode the per-cell stream directly.

- The counter table holds `(poolIdx:u32, count:u32)` pairs, not bit-packed
  counters. The `PregEntCounter.structSize=8` value is the hint. For sub-cell
  `i`, iterate `range(entCnt[i], entCnt[i+1], 2)` to read `pool, count`.
- Cell origin: `(g2w*x*cellSz + world0x, htMin, g2w*z*cellSz + world0z)`.
- Height delta: `htDelta = cell.htDelta or 0x2000`.
- Scale vector: `v482 = (cxz/32767, htDelta/32767, cxz/32767)`, where
  `cxz = cellSz * grid2world`.

```
Matrix instance (posInst == 0), 24 B base:
  int16 mat[12]         3x4 row-major (3 basis rows + 1 translation short per row)
  world pos = cellOrigin + (mat[3], mat[7], mat[11]) * v482
  3x3 basis = 9 non-translation shorts / 256

Pos instance (posInst == 1, trees), 8 B base:
  int16 pos[4]          x, y, z, palette
  world pos = cellOrigin + pos * v482
```

The seed stride is per-pool. When `zeroInstSeeds` is CLEAR, the stream adds
`perInstDataDwords*4` seed bytes after each instance, so the stride is 28 B or
12 B. When bit 2 is SET, there is no seed, so the stride is 24 B or 8 B.

The extractor writes `<level>_instances.{json,bin}`:

- `.bin`: packed `<12f` per instance = `(x, y, z, m00..m22)` in game metres,
  row-major. Trees get an identity basis.
- `.json`: grid parameters and `pools:[{name, posInst, count, byteOffset,
  byteLength}]`.

Counts: Rheinland 38254 instances / 488 pools. Sinai 27593 / 407.

The decoded `(x, y, z)` are game-world metres. They share the frame of the
terrain mesh and the replay entities. See section 4.

The basis applies to the model in the game's native frame: world = B * local +
pos, with B the row-major 3x3 above and no axis change. The pool's collision
resource `<pool>_collision` is in that frame, so its mesh placed this way lies
on the visible building in the running game. Do not take the z flip of a
DAE-exported model into this transform: a flip there turns every rotated
building the wrong way. [verified in game, collision outlines on the test
ground, 2026-12]

A v3 collision resource (`0xACE50003`) has a u32 after the class id. Bit 30
set means one zstd frame follows; clear means the payload is stored raw, and
the low 30 bits are its length. Small models (crates, blocks) are raw. The
resource is padded after the zstd frame, so a decoder must stop at the end of
the first frame. Header floats 8 to 13 of the payload are the model box. A
model made only of simple shapes (box nodes, no mesh) has only this box.
[verified, 2026-12] The tree palette Y-rotation
is not decoded yet, so trees use an identity basis.

For pool geometry and textures see [`08-vehicles-and-models.md`](08-vehicles-and-models.md).
The pool name maps to a game resource pack (`*.grp`), and the model textures
come from `*.dxp.bin` packs.

### 2.4 Dynamic composits (airfield dynaf)

Air maps do not bake the airfield into the level `.bin`. A mission places a
`dynaf_*` composit (a dynamic airfield) through an `objectGroups` node. The node
holds a `unit_class` equal to the composit name and a world transform `tm`.

For Korea (the "38th Parallel" mission) the mission file is
`gamedata/missions/cta/tournament/korea_3_cap_jets_ad.blk`. The composit is
`gamedata/objectgroups/dynaf_korea_2k.blk` at world (16716, 106, 8729), yaw
152.5 degrees.

Only the red airfield is decodable, because it is the single `dynaf` composit in
the mission. The blue runway is baked into the static level texture, so there is
nothing to extract for blue.

The composit holds 659 nodes:

- 657 placeable nodes (buildings, hangars, towers, and 585
  `airfield_flight_light_*` nodes).
- 1 `++` helper box (skip it).
- 1 `^^` baked mesh `^^dynaf_korea_2k_mesh` (the runway surface).

The runway mesh is engine-generated at runtime from the `airfield` block rect
(start, end, width). It is not a shipped asset. The team reproduces it as a flat
quad from the decoded rect (Korea: width 210 m, length about 2080 m). The team
applies the shipped `asphalt_a_tex_d` texture, because the surface is
engine-generated.

The extractor composes the world transform as `placement_TM * node_TM` for every
node. It uses the same position-plus-row-major-3x3 layout as section 2.3. It
merges the airfield into `korea_instances.{json,bin}` as new pools. It dedups by
a position bounding box, so the real coastal port stays put.

The terrain flatten step belongs to the terrain extractor, which is the single
writer of `korea_full.f32`. It flattens an oriented box sized to the decoded
instance footprint down to the runway plane Y with a smoothstep blend. Without
the flatten step the coarse LandRay surface buries the flat runway.

Ground missions use the same object groups [read from data, 2026-12]:

- `gamedata/objectgroups/<unit_class>.blk` holds a list of `node` blocks. The
  characters `$ % * # ^ > +` in front of a node name are options, not a part of
  the resource name.
- A node name is a RendInst or a DynModel. The rest pose of a DynModel is the
  GeomNodeTree `<name>_skeleton`.
- A `++NoTreesBox...` node marks an area without trees. Its size is the length
  of the `tm` rows. [inference]
- A structure (`gamedata/units/structures/<class>.blk`) names its model in the
  key `model`.
- `missionDestroyArea` with `target_type` `permanent_rendinst` removes the
  props of the level in an area.

---

#### Height of airfields and helipads

The height in the mission file does not matter. The game puts an object group
with an `airfield` block on the land when the battle starts. [verified on 662
places in recordings of game 2.61 to 2.63, 2026-12]

- A group with a `ground_level` node lies on the highest land inside the box of
  that node, minus the height of the node in the group.
- A group without it (all helipads, `dynaf_universal_*`) lies on the highest
  land in a strip around the runway: as long as the first number of `size`, as
  wide as `airfield.width`, centred on the runway. The land mesh of the group
  (`^^` node) is then 1 m higher for a helipad and 4 m for a small airfield.
- The rule fits most places within 0.15 m. On steep land the game is some
  decimetres to a few metres lower than the exact maximum, so it probably takes
  a coarse set of points.
- The same place has the same height in every battle of one game version. The
  game sometimes changes the airfield type of a mission: a replay from
  2026-07 had other runway heights on `avg_karpaty_passage` (386.8 m, later
  412.1 m).
- A server replay has the final height, see chapter 03, "Airfields and
  helipads".

## 3. Terrain albedo

War Thunder textures the terrain with the Dagor indexed-landclass biome system.
It does not use the map image. The team bakes a real albedo from this system.
The runtime viewer shader tiles the biome textures over the map.

### 3.1 The indexed landclass chain

The chain lives in the `lmap` block landclass `MetaDataBlock` at `detailDataOfs`.

```
loadLandClasses = beginBlock:
  int32 landClassCount
  per landclass:
    beginBlock
    readString name (u16 length prefix)
    embedded flat BLK, or an external gameres reference
```

The biome landclass is the one whose BLK shader equals
`landmesh_indexed_landclass`. Its BLK gives:

- `landClassTextures/indices`: the biome INDEX texture name (for example
  `avg_egypt_sinai_detailed_biome_tex_b`, 4096x4096, 1 byte per texel, fourcc
  `0x32` raw). Read the bytes after the 128-byte DDS header.
- A `details` block with the material defs. Each def has param0 `albedo` =
  `biome_detail_<name>_tex_d` and param1 `reflectance` = `_tex_r`.
- One `scheme` block, then 65 ordered `detail` entries.

```
Resolve a biome index value V to an albedo texture:
  V -> detail entry V
  detail entry has tex_a / tex_b params = name-map indices (mask val & 0x7FFFFFFF)
  name-map index -> material def -> albedo texture
```

Validated on Sinai: `V=4` (dominant) maps to `sand_dune_b`; `V=22` maps to
`rock_chunks_b`. The desert layout is correct.

Parse the flat binary BLK with a flat-BLK parser, because the DAE parser is
wrong for this variant.

```
Flat BLK layout:
  u8   fmt (0)
  VLQ  v0, v1, namesCount, namesDataSize
  bytes[namesDataSize]  NUL-separated names
  VLQ  blocksCount, paramsCount, dataSize
  bytes[dataSize]       paramsData pool
  paramsCount x 8-byte params:
    u32 flags
    u32 val
    nameId = flags & 0xFFFFFF   (no -1 for params)
    type   = flags >> 24        1=string@paramsData[val], 2/3=int,
                                 4=float bits, 9=bool
  per-block descriptors:
    VLQ nameId-1, pcount, bcount, (firstChild if bcount)
  params are concatenated in block order; block0 is the root.
```

### 3.2 World mapping and tiling

The biome index does not span the whole map. It covers `size.x` metres and tiles
(repeats). Dagor calls this "mega detail". The authoritative source is
DagorEngine `prog/gameLibs/landMesh/shaders/biomes.dshl` (`getBiomeIndices`) and
`lmeshLandClasses.cpp`.

```
Biome index UV (repeat-wrapped):
  tc = world.xz * mulOffset.xy + mulOffset.zw

Sinai: size = (4096, 4096) -> tile = 1/4096, 1 texel per metre.
The index repeats every 4096 m. The Z axis is flipped (mul.y and mul.w negative).

  mulOffset = [ tile,
               -tile,
                offx*tile + 0.5/indexW,
              -(offy*tile + 0.5/indexW) ]
  offx = -blkOffset.x - originX * landCellSize
```

The root `size` and `offset` are BLK type `0x04` (Point2). The `val` field is an
offset into `paramsData`. They are not floats. If you read them as float you get
0, which stretches the index over the whole map at the wrong scale.

The detail grain tiles by `landClassParams.detailMul1/2` (Sinai about
6.17/6.29 tiles per metre). The detail UV is `world.xz * detailMul`. The blend
is a 4-neighbour bilinear over the index.

The old baked `_albedo.png` path is superseded, because a single bake cannot
stay sharp over the map. The runtime viewer material tiles the textures.

### 3.3 LC_MEGA splatting

City and field materials that a simple landclass cannot cover use LC_MEGA
splatting. The extractor reads the `splattingmap`, the per-channel detail
textures, the tile sizes, and the per-cell `DetailMap`. It exports the splatting
map as an RGB blend-weight PNG and 4 detail albedo textures (R/G/B/K channels).
It computes the world-to-splatting UV transform (`mulOffset`). The viewer
implements the Dagor `get_mega()` fragment shader.

The `DetailMap` section holds 7-byte landclass IDs per cell (32x32 cells at
2048 m each). The blend-weight PNGs pack 4 class weights per RGBA texture. The
slot budget is 12 across up to three atlas PNGs. The parser merges duplicate
landclass entries, so a real class does not fall past the last slot.

### 3.4 Details, trees, decals and grass

Found while drawing all ground levels and comparing some with the game
[2026-12]:

- The id of a grass or detail rule is the biome index of section 3.1.
- An absent detail texture counts as zero. It is not white and not a default.
- The alpha of a detail texture is the weight of the paint colour on it. A
  building with a paint palette takes one entry of the palette for each
  instance, and only the painted parts change. If the weight is ignored, whole
  buildings get a colour that the game does not show.
- The random colour of a tree applies only to alpha-tested leaf materials. Bark
  keeps its own colour.
- Decals that blend by height: with `height_above` 0 the shader divides by
  `1 - alpha_threshold / 255`, not by the threshold, and applies the gamma to
  the result. The wrong divisor gives decal edges that are too sharp.
  [read from the compiled shader]
- The red channel of a decal `_r` texture is smoothness. On far mips it must
  fall, or wet decals shine white from above.
- The `_a` texture of a plant is its cut-out.
- Grass colours in the level settings are stored with blue first.

### Packed land weight atlas (from game 2.61)

The `DetailMap` header is four `int32`: `sizeX`, `sizeY`, `texSize`,
`texElemSize`. Before 2.61, `texSize` was the size of each per-cell weight
texture, and a table of `sizeX*sizeY` offsets pointed at one record per cell:
7 landclass id bytes, `int32 len`, `int32 tex2Offset`, then 1 or 2 DDSx weight
textures. From 2.61 (seen on air and ground levels), `texSize` is 0
(`PACKED_TEX_SIZE`) and the level ships one packed atlas instead
(DagorEngine `LandWeightAtlas::readPacked`, `land_weight_atlas.hlsli`):

1. The legacy offset table is still there, but every entry points at one stub
   record that follows it (7 bytes `0xFF`, then 8 zero bytes). Loaders older
   than 2.61 read every cell as "no landclass".
2. `int32 pagesPerRow`, `int32 pageCount`.
3. `sizeX*sizeY` records of 12 bytes: a `uint32` pages word, then 7 landclass
   id bytes, then 1 pad byte. In the pages word, page 0 = `w & 0x3FFF`,
   page 1 = `(w >> 14) & 0x3FFF`, and the blended landclass count =
   `((w >> 28) & 7) + 1`.
4. `int32 len`, then a DDSx texture of `len` bytes: the page atlas (DXT1).

A page is `pageW = (texElemSize + 2*2 + 3) & ~3` texels per side, with a
2-texel border of neighbour weights. Page `p` is at
`((p % pagesPerRow) * pageW, (p / pagesPerRow) * pageW)`. Weight channel `c`
of a cell is colour channel `c % 3` (R, G, B) of the cell's page `c / 3`, read
at cell texel `(x+2, y+2)`. The last channel is not stored: it is 1 minus the
sum of the others. A cell with one landclass has no page.

---

## 4. Coordinate systems

This section covers the world axes, the per-level map extents, the world to
map transform, the terrain sampling alignment, and a position sample codec.
For the live source of world positions, see
[04-localhost-8111-api.md](04-localhost-8111-api.md) and
[03-replays.md](03-replays.md).

### 4.1 World coordinates

The game uses a right-hand world in meters. A position has three axes:

- `x` runs west to east.
- `z` runs south to north.
- `y` is the height above sea level.

Replay entity positions are Dagor world positions. The decoded terrain
heights and the level prop positions use the same frame, with no axis swap or
flip.

A tank map is flat, so a heatmap uses `x` and `z` only. It uses `y` for the
height of the ground.

### 4.2 Per-level map extents

Each level names two boxes in world meters. The datamine holds them in the
level `.blkx` file. The `levelcoords` package reads these four fields:

```
mapCoord0      [x, z]   air map corner 0, in meters
mapCoord1      [x, z]   air map corner 1, in meters
tankMapCoord0  [x, z]   tank map corner 0, in meters
tankMapCoord1  [x, z]   tank map corner 1, in meters
```

A heatmap tool without a local copy can fetch this `.blkx` from the public
datamine mirror at
`https://raw.githubusercontent.com/gszabi99/War-Thunder-Datamine/refs/heads/master/aces.vromfs.bin_u/<level>.blkx`.

The tank map corners give the world box that the tank minimap covers. The air
map corners give the larger box that the air minimap covers.

- The level files are `levels/<level>.blk` in `aces.vromfs.bin`. The install
  2.61.0.44 has 168 such files. 92 of them have `tankMapCoord0`, and the
  others (mostly `air_*` levels) do not. The values agree with the 2.61.0.12
  datamine for all 91 levels that both have. [verified, 2.61.0.44 install,
  2026-11]
- A key can occur two times in one level file. `levels/avg_egypt_sinai.blk`
  has `mapCoord0` two times, with the same value. In the `.blkx` JSON, the
  value is then a list of two points, so a reader that expects one point
  fails on this level. [verified, 2.61.0.44 install and 2.61.0.12 datamine,
  2026-11]

### 4.2.1 The tank map and air map pictures

The minimap pictures are DDSx textures in the DXP2 pack
`content/base/res/locations_maps.dxp.bin`. They are not files in any vromfs.
Only the pack header has a copy in `content/base/res/grp_hdr.vromfs.bin`, as
`locations_maps.dxp.bincache.bin`. See
[02-file-formats.md](02-file-formats.md) section 3.1. [verified, 2.61.0.44
install, 2026-11]

- The level BLK names the picture. `customLevelTankMap` names the tank map
  and `customLevelMap` names the air map, for example `avg_maginot_tankmap*`.
- When a level has no `customLevelTankMap`, the tank map is
  `<level>_tankmap*`, for example `avg_mozdok_tankmap*`. The air map of an
  air level is `<level>_map*`.
- Each picture has a `_thumb` texture at 256x256.
- In 2.61.0.44 the base pack has 86 tank maps. 60 are DXT1 and 26 are
  DXT5. 84 are 1024x1024 with one mip and `hqPartLevels` 1.
  `avg_falklands_tankmap` and `avg_ireland_tankmap` are 4096x4096 with two
  mips.
- The 2048x2048 tank maps are in the high quality pack
  `content.hq/hq_tex/res/hq_tex_locations_maps.dxp.bin`, as
  `<level>_tankmap$hq*`. The DDSx flags have the HQ part bit (0x80000). 84
  have a body. The `$hq` entries for Falklands and Ireland are empty. The
  pack header copy is `hq_tex_locations_maps.dxp.bincache.bin` in
  `content.hq/hq_tex/res/grp_hdr.vromfs.bin`.
- The installer package `pkg_main` holds `content.hq\hq_tex`. A client with
  no `pkg_main` has no 2048 tank maps. The `warthunder.yup` manifest lists
  both pack files with a SHA-1 hash.
- All 170 tank map bodies in the two packs use Oodle compression (flag 0x60)
  and start with `8c 0c`, the Oodle Leviathan block header.
- The DXT data has no size prefix. A raw Oodle decoder with the output size
  from the DDSx header (`memSz`) decodes it. The stream can have extra bytes
  after the last block.
- The base `avg_falklands_tankmap` and `avg_ireland_tankmap` have the DDSx
  flag 0x40000, which stores the smallest mip first. The decoded stream
  holds the 2048 mip, then the 4096 mip. The 2048 mip is equal to the
  2048 PNG of the public WtMiniMapPictures set. [verified, 2.61.0.44
  install, 2026-11]
- A standard DXT1/DXT5 decode (565 colors expanded by bit copy, 2/3 and 1/3
  mixes) of the `$hq` textures gives the same pixels as the public PNG set
  for `avg_mozdok`, `avg_berlin` and `avg_maginot`.
- The 2048x2048 PNG files of the public WtMiniMapPictures set are the `$hq`
  textures, not an upscale of the 1024 textures. For `avg_mozdok` the root
  mean square error against the decoded `$hq` texture is 0.59 of 255 for each
  channel. Against the upscaled 1024 texture it is 4.62. The mean absolute
  Laplacian of the green channel is 9.31 for the PNG, 9.07 for `$hq`, and
  2.21 for the upscaled 1024 texture.
- The `hvg_*` levels name their tank maps in the BLK, but those textures are
  not in the base pack. The `hvg_*` levels belong to the optional infantry
  content package of the installer.
- The game links Oodle into its main binary. The install has no separate
  Oodle library.

### 4.3 World to map transform

The 8111 API (`map_obj.json`) and the replay give some positions as normalized
map coordinates from 0 to 1. `x` grows to the right and `y` grows down, so
`(0, 0)` is the top-left corner of the map picture. The top of the picture is
the maximum `z`, so the `z` axis flips.

Corner 0 is the minimum corner `[minX, minZ]` and corner 1 is the maximum
corner:

```
areaW  = abs(corner1.x - corner0.x)
areaH  = abs(corner1.z - corner0.z)

fracX  = (worldX - corner0.x) / areaW
fracZ  = 1 - (worldZ - corner0.z) / areaH

worldX = corner0.x + fracX * areaW
worldZ = corner0.z + (1 - fracZ) * areaH
```

Use the tank map corners for a tank map picture and the air map corners for an
air map picture. In the 8111 API, `map_info.json` gives the corners of the
picture that the HUD shows, as `map_min` and `map_max`. For `air_afghan` the
air map corners are `[-65536, -65536]` and `[65536, 65536]`.

Source: the render code of wt-heatmaps, which paints over the level minimap.
This formula is not checked live against a replay position.

wt-heatmaps (`levelcoords.TankMapAreaToWorld`) also moves the inverse by half
a meter (`originX = corner0.x - 0.5`, `originZ = corner0.z + 0.5`), so that an
area edge falls on a pixel edge of its 1 m heatmap image. This offset comes
from the tool, not from the game. The tool clamps a fraction outside 0 to 1 to
the edge.

### 4.4 The terrain sampling alignment (verified fix)

To sample the HM2 grid at a world position, use the header `ofsX`/`ofsY` and
`cell`. Do not swap or flip any axis.

```
col = (X - ofsX) / cell
row = (Z - ofsZ) / cell
```

This gave a mean error of 0.02 m against the recorded tank Y. The LandRay field
uses its own per-cell origin (section 1.3) in the same frame. A tank level spans
4096x4096 m in world coordinates (0..4096). The playable sub-region is a crop
inside that span.

The recorded Y of a ground unit is relative to the level `water_level` (from
the level `.blk`, see section 5.2). It is not the absolute world Y. Add
`water_level` to the recorded ground Y to get the world Y:

```
worldY = recordedY + water_level      (ground units only)
```

Air units are already in absolute world Y. Mission positions (spawns, capture
zones) are also absolute. On most levels `water_level` is 0, so the offset does
not show. Where it is not 0, every ground sample sits exactly `water_level`
metres off the HM2 surface until you apply it. A check on 72 server replays
over 36 tank levels gave a median error of 0.1 m or less after the shift.
Examples of non-zero values: avg_karelia_forest_a +30, avg_berlin +35,
avg_snow_alps -100, avg_japan -1493, avg_northern_india +920. The value has no
relation to a visible water surface. Some levels with a large value have no
water at all.

### 4.5 Trajectory codec (coordencode)

A delta-and-varint codec packs a list of timed positions to a small byte
stream. A `SpaceTime` sample holds a `uint32` time in milliseconds and three
`float64` axes `X`, `Y`, `Z`.

The encode step does the following:

1. Round each axis to 1/16 meter. Multiply by 16. Round to the nearest whole
   number. This is 4-bit fixed point.
2. Take the delta of each axis and of the time against the previous sample.
3. Skip a sample when all three axis deltas are zero.
4. Write one version byte set to 0.
5. Write the sample count as a little-endian `uint64`.
6. Write four channels one after the other: time, then `X`, then `Y`, then `Z`.

Each channel is a run of variable-length integers. The time channel uses
unsigned varints. The three axis channels use signed varints. The channels are
separate, so like values sit together and pack well.

The decode step reverses this: it reads the version byte, the count, then the
four channels in order, sums each delta run, and divides each axis by 16 to get
meters back.

This codec is the `coordencode` package of
[wt-heatmaps](https://github.com/maxsupermanhd/wt-heatmaps), the Go server that
stores kill events per level and paints a heatmap over the level minimap.

For the replay carve step that feeds such a server, see
[03-replays.md](03-replays.md) §3.4.

---

## 5. The level catalog

### 5.1 Level naming

A level key is the Gaijin internal codename. It is the stem of the level path.
The path is `levels/<stem>.bin`. The key often looks nothing like the display
name. Examples: `avg_syria` is "Middle East", `avg_greece` is "Attica", `krymsk`
is "Kuban".

War Thunder reuses a location name across unrelated levels. "Vietnam" is both
`air_vietnam` (a 131 km air map) and `avg_vietnam_hills` (a coastal tank map).
Resolve every level by its stem, not by its display name. A ground level and a
plane-only level often share one display name, for example `avg_berlin` and
`berlin`.

A winter variant is a level of its own, and it can have its own name, map box
and pictures. `avg_rheinland_snow` is "Christmas Cologne", and `avg_rheinland`
is "Advance to the Rhine". The tank map box of the winter level is
`[2953, 1525]` to `[4303, 2873]`. The box of the base level is `[3040, 1591]`
to `[4094, 2645]`. Do not use the box or the picture of the base level for a
winter level. `avg_rheinland_snow` has one mission in the game files,
`gamedata/missions/cta/tanks/avg_rheinland_snow/rheinland_snow_dom.blk`
(Domination), and squadron battles use it. Its level file has no
`customLevelTankMap` or `customLevelMap`, so the default picture names apply.
[verified, 2.63.0.47 install, 2.63.0.50 datamine and a server replay drawn on
the tank map, 2026-12]

### 5.2 Catalog schema

The catalog ships in this repository at
[`data/level_catalog.json`](https://github.com/FURRO404/WT_KNOWLEDGE_DOCS/blob/master/data/level_catalog.json). A build step reads the
datamine and writes it. The catalog has four top-level maps:

```
level_catalog.json:
  levels               map: level key -> level entry
  by_mission_path      map: mission .blk path -> level key
  by_name              map: display name -> [level key, ...]
  by_localized_name    map: localized name -> [level key, ...]
```

```
level entry:
  level_path        "levels/<stem>.bin"
  names             map: language -> localized level name
  name_key          localization key, e.g. "location/air_afghan"
  name_exact        bool
  level_def:
    present         bool
    map_coords:
      mapCoord0     [minX, minZ]   world metres (see section 4.2)
      mapCoord1     [maxX, maxZ]
    water_level     float
    average_ground_level  float or null
    custom_level_tank_map float or null
    custom_level_map      float or null
  mission_counts    map: branch -> count, plus "total"
  missions:
    <branch>:                     e.g. "tanks", "planes", "helicopters"
      <mission key>:
        mission_path  "gamedata/missions/.../<key>.blk"
        names         map: language -> localized mission name
        loc_keys      list of localization keys tried
        type          game mode, e.g. "domination"
        postfix       mission postfix, or null
        environment   e.g. "Day"
        weather       e.g. "hazy"
        allowed_unit_types  {isAirplanesAllowed, isTanksAllowed,
                             isShipsAllowed, isHelicoptersAllowed}
        use_alternative_map_coord  bool or null
        difficulties  list, e.g. ["realistic", "hardcore"]
        capture_areas [{name, type, x, z, radius}, ...]
        battle_areas  [{name, type, x, z, radius}, ...]
```

The `map_coords` block is empty for a level that defines no map extent (a test
or utility level). The build reads the datamine, so the file tracks the game
version. The current copy holds 173 levels (157 with localized names) and 1068
missions, built from datamine 2.63.0.50.

Use `by_mission_path` to map a replay mission to a level. Use `by_name` and
`by_localized_name` to map a display name to a level key.

---

### 5.3 Flat ground in the shipped levels

- `avg_football_field` (the tank football event level) is the flattest
  ground level. Its HM2 field (1 m cells, world -1024..1023) is exactly
  20.000 m over the whole square from -100 to +100 m on both axes (standard
  deviation 0). The floor sits inside a large hangar: walls near `x = ±91`
  and `z = ±119`, a roof, goal netting at `z = ±118.8`, flags and cables
  hung 35 to 47 m up. The level file sets `tankMapCoord` to ±170 m and
  `average_ground_level` 8. Its missions are the football events under
  `gamedata/missions/cta/events/tanks/football/`. [verified, 2.61 HM2 and
  RIGz decode, 2026-11]
- In the battle areas of `avg_guadalcanal`, `avg_netherlands`,
  `avg_tunisia_desert` and `avg_falklands` no 150 m square is both free of
  props and flatter than 0.6 m. The best 100 m squares: Falklands near
  (1320, 3574), 0.03 m; Tunisia desert near (2981, 1409), 0.54 m;
  Guadalcanal near (222, 2247), 0.79 m. (Prop test: the collision occupancy
  of a third-party simulator, 2 m probe.) [verified, 2026-11]
- A replay names its level twice: the header `level_path` and the settings
  BLK parameter `level`. The mission comes from the header `mission_file`,
  loaded from the game's own files. The client checks the level files
  against hashes the server sent ("level integrity check"); a mismatch is
  only logged, the check does not stop the load. [verified, 2.61 static
  analysis, 2026-11] Whether a ground replay plays on a different level
  than the one it was recorded on is not tested.

## 6. Mission rules: air battle bases (bombing areas)

This section covers the rules that a mission sets for a battle. For the
replay objects that carry mission state, see [03-replays.md](03-replays.md).

### 6.1 The bombing area

- A base is a "bombing area". A mission makes one with the
  `missionSetBombingArea` action. Its keys include `target`, `army`, `hp`,
  `use_variable`/`var_value` (take `hp` from a mission variable), `airfield`,
  `isAirfield`, `isUnit`, `hpFireMult`, `fireSpeed`, `spawnEffect`, and
  `runwayWidth`. Other actions are `missionGetBombingAreaHP`,
  `missionBombingAreaDamage{damageHP}`, and `missionIsBombingAreaDestroyed`.
  [verified, datamine 2026-10]
- Base bleed: `hpFireMult` is the integrity fraction below which the base
  burns down by itself, and `fireSpeed` is the burn rate as a fraction of full
  health per second. The base templates use `hpFireMult 0.1` and
  `fireSpeed 0.03`: below 10% the base loses 3% per second, so it dies in
  about 3 s. Replays show the same: the bleed starts only below 0.100, and it
  removes 0.00246 per 0.082 s step (0.030 per second). [verified, datamine and
  11 server replays, 2026-10]
- Thus a base dies when the bombs remove more than 90% of its health.
  [verified]
- Event and PvE missions set a fixed `hp` in the mission file (8000 to 30000
  for most events; 105000 and 320000 for the Korea "Black Thursday" events).
  [verified, datamine 2026-10]
- `aces.vromfs.bin_u/config/gameparams.blkx` holds
  `bombingZoneHpToTntEquivalentTons: 0.000125`. Its use is not known.
  [verified key only]

### 6.2 Base health by battle rank

Random air battles import a base template. Each template reads the battle's
balance level with `missionGetBalanceLevel` and sets the health variable.
[verified, datamine 2026-10]

`templates/enduring_confrontation/bdt_bases_destroy_template.blk` (the
`*_bfd_norespawn` Air Realistic missions, respawning bases):

| Balance level | Base HP |
|---|---|
| 0–3 | 4000 |
| 4–7 | 6000 |
| 8–11 | 10000 |
| 12–16 | 16000 |
| 17–20 | 22000 |
| 21+ | 25900 |

- The template comments say "dlya istorii" (for Realistic). The template has
  no Arcade factor. In helicopter mode (`bdt_mission_mode = "heli"`) it
  divides the health by 10.
- Template defaults: `bdt_t1_total_bases_max_count 3`,
  `bdt_t1_active_bases_max_count 2`, `bdt_respawn_time 240`. Missions change
  the total count (seen 7, 8, 9, 11, 13, 17 to 21) and the respawn time (seen
  120). A destroyed base comes back after the respawn time.
- If the balance level is the economic rank (BR = 1.0 + level / 3), the
  bracket edges fall between BR 2.0/2.3, 3.3/3.7, 4.7/5.0, 6.3/6.7, and
  7.7/8.0. This mapping is not proven here.

`templates/destroy_bomb_areas_template.blk` (the older `*_gs` ground strike
missions, bases that do not respawn):

| Balance level | Base HP (Realistic) | Arcade factor | Zones |
|---|---|---|---|
| 0–3 | 6000 | 2.5 | 3 |
| 4–7 | 8000 | 3.2 | 3 |
| 8–11 | 10000 | 3.2 | 3 |
| 12–16 | 12000 | 4.2 | 4 |
| 17+ | 12000 | 4.2 | 4 |

- In Arcade the template multiplies the health by the factor (for example
  6000 × 2.5 = 15000). It also multiplies by `bomb_areas_spawns_count` when
  that variable is above 0.
- The datamine does not show which of these missions are in the current
  match rotation.

### 6.3 Bomb damage against a base

- `char.vromfs.bin_u/config/wpcost.blkx` gives each aircraft weapon preset a
  `weaponDamage`: the sum of the base damage of its bombs. For example, Tu-4
  presets: 40 × FAB-100 = 55760, 20 × FAB-500 = 118800, 8 × FAB-1500 = 97504,
  4 × FAB-3000 = 79200. [verified, datamine 2026-10]
- A bomb removes `weaponDamage / baseHP` of the integrity. Server replays at
  the 25900 bracket give exact matches (measured drop → value × 25900):

  | Bomb | Damage | Drop measured | Expected |
  |---|---|---|---|
  | Mk 82 / AGM-154A1 | 2464 | 0.09513 | 0.09514 |
  | LS-6 500 | 3808 | 0.14702 | 0.14703 |
  | FAB-500M-62 (×2) | 6307 | 0.48699 | 0.48703 |
  | Grom-2 | 8051 | 0.31086 | 0.31085 |
  | Mk 84 / GBU-64 | 10983 | 0.42404 | 0.42405 |
  | FAB-1500M-54 | 12188 | 0.47056 | 0.47058 |
  | FAB-3000 UMPK | 24236 | 0.93812 | 0.93575 + one bleed step |

  [verified, 11 server replays, 2026-10]
- The damage does not scale linearly with explosive mass. Many small bombs do
  more base damage than one large bomb of the same explosive mass: 4 × FAB-500
  (4 × 325 kg TNT) = 23760, but one FAB-3000M-46 (1400 kg TNT) = 19800.
  [verified, datamine]
- Incendiary bombs: the `weaponDamage` value is the total of the impact and
  the burn. The impact gives about 65–70% of it, and the fire gives the rest
  over about 30 s (the bomb's `fireDamage.lifeTime` is 30). ZB-500 and BLU-27/B
  (12943): impact 0.34916 = 9043, then 0.00502 (130 HP) per bomb per second.
  Mk 77 mod 4 (10860): impact 0.27375 = 7090. [verified, server replays
  2026-10]
- Some integrity drops (0.0597 steps, about 1 s apart) had no bomb near them.
  Their cause is not known.

### 6.4 Reward multiplier for bases

`gui.vromfs.bin_u/globals/econweaponutils.nut` (`getPresetRewardMul`)
calculates the multiplier that the loadout screen shows, with the
`BombingRewardMultipliers` block of `char.vromfs.bin_u/config/warpoints.blkx`
(`presetDmgMin 18000`, `presetDmgMax 97500`, `bombingRewardModifier 2.0`,
`fighterBombingRewardMul 0.8`, `premBombingRewardMul 1.2`). D is the preset
`weaponDamage`. [verified, datamine 2026-10]

```
if D >= 200000: mul = interpolate(piecewiseLinearTable, D)
                # [200000, 0.3], [1200000, 0.17], [50000000, 0.017]
else:
    scale = 1 + (2.0 - 1) * (D - 18000) / (97500 - 18000)
    mul   = scale * 18000 / D
    if the unit has costGold (premium): mul *= 1.2
    mul = min(mul, 1.0)
if unitClass == "exp_fighter": mul *= 0.8
```

The UI shows `mul × 10`. Thus the cap is 10, and 8 for fighters. A smaller
preset gets a higher multiplier. The formula gives the community chart's value
for 11 of 11 checked loadouts (for example Tu-4 20 × FAB-500: 3.44; IL-28
4 × FAB-500: 8.12; a fighter with 2 × BLU-27: 6.1).

### 6.5 Base integrity in replays

The replicated `BombingZone` object (zone kind 5) carries `curZoneIntegrity`
(reflection field 0x43, `float`). It is 1.0 for a full base and 0.0 when the
base is destroyed. The server sends it on each change, so each bomb hit shows
as one step. Join the steps to bomb entities by their end time (within about
0.1 s) to get the damage of each bomb. [verified, server and client replays,
2026-10]

### 6.6 Community chart: claims that the game files do not support

A community bomb chart (Google Sheets, version 2.28, 2026-10-11,
https://docs.google.com/spreadsheets/d/1oNwp_MXszU5J2dcaz5IoCtSAQ-infPdOWhwtJXqtrwU)
uses the `wpcost` damage values, the bdt health table of 6.2, and
`ceil(baseHP × 0.9018 / damage)` bombs for each base. These parts agree with
6.1 to 6.4. Two claims do not agree with the templates:

- "On 3-base maps a base takes about half the payload." The gs template
  (6.2) gives 6000, 8000, 10000, 12000, 12000 HP. That is more than the bdt
  health at low rank and about half only at the top ranks.
- "In Arcade, bases that do not respawn have two times the health." The gs
  template uses factors of 2.5 to 4.2, not 2.

---

## 7. Mission rules: ground battles

Checked against the datamine mission files, templates and ground replays,
2026-11. Each item says how far it is checked.

### 7.1 Modes

- The mission `postfix` names the mode: `_Dom` (Domination), `_Conq1` to
  `_Conq4` (Conquest), `_Bttl` (Battle), `_Bto` (Break), `_DBttlA/B`
  (Defence), `_CnvA/B` (Column). `_aadefa/b` and `_deepdefa/b` are two more
  defence variants. [verified data]

### 7.2 Shapes, spawns and difficulty

- A `Box` area is the unit cube (-0.5 to 0.5) scaled by the rows of `tm`. The
  radius of a `Cylinder` is the length of row 0; it matches the zone radius in
  replays. [verified]
- A tank spawn slot is a `Sphere` area with a row length of 10. The slots are
  in `area_squad` groups of 16. Row 0 of `tm` is the facing. [read from data;
  the use of row 0 is an inference]
- Area names take the suffix `_arcade`, `_realistic` or `_hardcore`. A missing
  `_realistic` or `_hardcore` name falls back to `_arcade`. [read from
  templates]
- The playable area is the target of `missionBattleArea`, minus the
  `battlearea_exclude_squad` shapes (both teams), minus the enemy
  `t1_killarea` / `t2_killarea` squads. [read from data and templates, not
  checked in game]
- `t1_killarea` holds the shapes around team A's spawns; the template applies
  it as a kill area for team B (and the reverse). Most are `Cylinder`s with a
  radius of 100 to 350 m. On large maps the centre is often outside the battle
  area. For example, `falklands_bttl` (Darwin Hill) has radii of 237 to 338 m,
  and the team A spawn slots are 180 to 256 m from the nearest centre. With
  radius = row 0 length, every spawn slot is inside a kill area. With
  radius = half of it, the slots would be outside. [read from data]
- The kill areas are deadly only in simulator battles. In arcade and realistic
  battles the templates use the same squads only to detect enemies near the
  spawn. [read from templates, 2026-12, not checked in game]
- `gameparams.blkx` has `maxTimeToReturnToMapForTanks` 25 (s) and
  `killDistFromBattleAreaForTanks` 5 (m). [verified keys; the meaning is an
  inference]

- `gameparams.blkx` `timesOfDay` turns the mission `environment` into a time.
  The values are fractions of the daylight: 0 is sunrise, 1 is sunset, negative
  is night. Dawn is 0 to 0.01, morning 0.05 to 0.1, day 0.33, noon 0.55 to 0.8,
  evening 0.9 to 0.95, dusk 0.99 to 1, night -0.17 to -0.82. The date and the
  latitude in the level settings give the clock time. [verified keys; the
  meaning is an inference]

### 7.3 Capture and tickets

- The capture time is `gameplay.blkx` `cta.ctaZoneCaptureTime` (15 s) times the
  zone `timeMultiplier` (1.5 in Domination, Conquest and Break; 10 in Battle).
  A full capture took 22.5 s in 4 realistic replays. The effect of more tanks
  in the zone is not measured.
- A zone the enemy fully holds goes back to neutral at the same rate, then is
  captured: taking it costs twice the capture time. In 13 realistic Domination
  replays the owned-zone drain had a median of 4.1 %/s (286 one-second
  samples), the same as a neutral zone's capture (4.1 %/s, 492 samples), and
  neutral to full took 22.3 s. Battle mode was not measured (no replay); by its
  template one tank would need 150 s to neutralise and 300 s to take the enemy
  zone. [measured in replays; Battle read from the template]
- Start tickets are the mission `scoreLimit`. A ground death costs
  `cta.ctaDeathTicketPenalty` (100) times the mission `deathPenaltyMul`.
- Realistic Domination: the team with fewer zones loses 28 tickets
  (`cta.ctaCaptureZoneDominationPenalty`) about each 0.98 s. The step was the
  same for a lead of 1, 2 and 3 zones. [1 replay, 430 ticks]
- Battle: while the enemy holds your zone, you lose 10% of the score limit each
  second (`bttl_template`). [read from the template, not measured]
- Break: after the whole zone chain of a team falls, it loses 2% of the score
  limit each second (`bto_template`). [read from the template, not measured]

### 7.4 Object destruction

- `aces.vromfs.bin` `config/rendinst_dmg.blkx` holds destruction and
  bullet-stop data per rendinst pool name (12,053 `dmg` entries): `immortal`,
  `destructionImpulse`, `stopsBullets`, `destroyedModelName`, `material`,
  `dmPreset`. It also has `DamageParts` armor per material and `default_tree`.
  [verified keys; the meaning is an inference]
- The trains, trams and railway wagons that stand on a level are not in its
  RIGz block. The scene file `gamedata/scenes/<level>_objects.blk` places them
  as `unit_loader` entities. 19 levels have such a file with models. Some
  missions add more of them as units with the class `railway` or `panzerzug`.
  [verified]

### 7.5 Fine terrain around the ground battle area

- On 53 of 56 ground levels the HM2 heightfield covers the playable area. On
  Arctic the battle box goes 81 m past it. Only 21 of 56 levels also hold 500 m
  around the playable area inside HM2. Past HM2, use the full-map field
  (section 1.3). [measured]

---

## Repository status

- The raw-format decode notes in this file stay accurate; verify a file/line
  claim against the current engine source before you assert it as fact.
