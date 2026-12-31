# 08 — Vehicles and models

> Initial research: FURRO404, vehicle model extraction. https://github.com/FURRO404
> Contributors: Dagor-Asset-Explorer by Gredwitch, 2023-10-28 (model, mesh, and pack formats); DagorEngine by Gaijin Entertainment; War-Thunder-Datamine by gszabi99.

This section covers War Thunder vehicles as 3D data. It covers model formats,
camouflages, the X-ray and damage model, and turret and gun articulation.

The data source is the datamine: static `.blk` files and DagorEngine resource
packs on disk. The data does not change while the game runs.

For armor and penetration that consume the damage model, see
[06-ballistics-and-armor.md](06-ballistics-and-armor.md). For the raw pack and
BLK formats, see [02-file-formats.md](02-file-formats.md). For terrain props,
see [07-terrain-maps-and-missions.md](07-terrain-maps-and-missions.md). For replays that name
which vehicle a player drove, see [03-replays.md](03-replays.md).

---

## 1. Vehicle model formats and extraction

### 1.1 How the game stores models

War Thunder ships every playable vehicle as a DagorEngine **dynamic model**
inside a `.grp` resource pack. A dynamic-model resource carries class id
`0xB4B7D9C4` (`DYN_MODEL_CLASS_ID`). A skeleton carries class id `0x56F81B6D`
(`GEOM_NODE_TREE_CLASS_ID`).

The model extractor decodes these meshes into Wavefront **OBJ** geometry. The
viewer then draws the real vehicle.

Each vehicle class stores its packs in a different place:

| Class | GRP location | Layout |
|---|---|---|
| Tanks | `content/base/res/tanks/*.grp` | ~949 packs. One pack often bundles several variants. `_dmg` and `_xray` variants sit inline. |
| Aircraft | `content/base/res/aircrafts/*.grp` + `content/base/res/aircrafts.grp` | Family packs. One pack holds a whole family. ~400 packs, ~1,600 models. No `_xray`/`_dmg`/`_collision` inline. |
| Helicopters | `content/base/res/heliaircrafts.grp` | One mega-pack at the `res/` root, sibling of `aircrafts.grp`. ~110 models. |
| Ships | `content/base/res/ships/*.grp` + `content/base/res/ships.grp` | 589 packs, plus a root `ships.grp` with 146 more. 873 models. `_dmg`/`_xray`/`_collision` sit inline, like tanks. |

A tank pack bundles several variants. For example `usa_m4a3e8_76w_sherman.grp`
holds `m4a2_76w_sherman`, `m4a3_105_sherman`, and `m4a3e8_76w_sherman`. Extract
every bundled variant, not one per pack.

### 1.2 How a vehicle id becomes a mesh

All four classes resolve the same way: `unit BLK → model resource → GRP`.

1. **Unit to model resource.** Each unit `.blk` names its model resource in a
   `model` param. Read that param. The step is the same for every class. Unit
   BLK locations:
   - Tanks: `gamedata/units/tankmodels/<unit>.blk`
   - Aircraft and helicopters: `gamedata/flightmodels/<unit>.blk`
   - Ships: `gamedata/units/ships/<unit>.blk`
2. **Model resource to GRP.** A cached index maps each model resource to its
   GRP pack, because resources move between packs. Keep one such index per
   class (tanks, aircraft, ships). Rebuild an index with the `--reindex` option
   after a pack-scope change.

The BLK path needs no alias table. A pack-alias table and a resource-alias
table exist, but only replay mode uses them.

The helicopter index must scan both root packs, or every heli model drops:

```python
for name in ("aircrafts.grp", "heliaircrafts.grp"):
    root_grp = AIR_RES_DIR.parent / name
    if root_grp.exists():
        grp_paths.append(root_grp)
```

### 1.3 Two extraction modes

The model extractor has two modes:

- **Replay mode** (pass one replay id). It reads one replay, finds its
  vehicles, and exports them with camo textures. It writes a replay-scoped
  manifest JSON.
- **Bulk mode** (pass the `--all` option). It exports every tank, plane,
  helicopter, and ship, geometry only. It writes a catalog JSON (the bulk
  library index).

Bulk mode skips all texture work. The viewer draws each bulk vehicle as a solid
red or blue mesh, colored by team at render time. Texture resolution was ~60% of
the old script and its most failure-prone part.

### 1.4 Bulk enumeration and dedup

Many units share one mesh. The bulk target step dedups by model resource. On
the air side ~13,124 flightmodel BLKs resolve to ~1,600 meshes. On the tank
side ~2,400 tankmodel BLKs collapse onto fewer resources.

To build the bulk worklist for a class, do three steps:

1. Walk every unit `.blk` key under its prefix. Skip the `weaponpresets/`
   subdir. For ships, skip `debris/` too.
2. Resolve each unit to its model resource. Drop a unit with no `model` param or
   a model that no GRP holds.
3. Dedup by model resource. Produce `unit_id → model_resource` (the
   many-to-one lookup) and `grp_name → [model_resource…]` (the worklist,
   grouped by GRP so each pack opens once).

### 1.5 Parallelism

Mesh decode is CPU-bound on Oodle/zstd decompression. Bulk mode fans out across
a `ProcessPoolExecutor`. It partitions work by GRP, so there is no shared state
and each pack opens once. The per-class worker task shares one shape for tanks,
aircraft, and ships: open the pack once, then loop its targeted resources.

Each worker process must first initialize the DAE loader and repair the
real-resource class map. Run both once per worker, as the executor
`initializer`. The `--jobs` option defaults to `os.cpu_count()`. A full run
takes ~15 to 20 minutes on 16 cores for ~2,300 meshes.

### 1.6 LOD and skeleton

Choose **LOD1** by default (`min(1, lodCount-1)`). LOD0 carries the full vertex
cost. LOD2 and LOD3 often collapse the turret or hull. LOD1 keeps the
silhouette at a fraction of the LOD0 triangle count. Override with the `--lod N`
option.

Bind the model `<resource>_skeleton` geom-node tree (class `0x56F81B6D`)
through `setGeomNodeTree()`. Rigid nodes then land in world space.

Aircraft meshes from the game use `+X` nose, `+Y` up, `+Z` right wing.
Example: the F-15A canopy is at `x` +5.1 m, the tail at -5.9 m, and the left
wing at `z` -5.5 m. [verified, 2.58]

### 1.7 Skinned-object overlay

`Model.getOBJ()` skips every `obj.skinned` object. It has no per-vertex skin
weighting, so it would export at one point. This drops tracks, launcher racks,
and camo nets. To keep them, write a second OBJ (the track overlay) with every
skinned object. Catalog entries reference it under `trackOverlay`. Skinned
objects export in bind pose, which is the visible pose for vehicle attachments.

The overlay excludes these:

- `*_dmg` damage-state variants.
- Effect objects (`isEffectObject()`).
- Sunken bind poses (ground vehicles only). Drop a skinned object whose AABB
  dips more than 0.3 m below ground.
- Bind-pose ammo ribbons. Drop an object when its AABB dips below ground
  (`y_min < −0.05`) or when it is a thin long ribbon (min dimension < 6 cm and
  max dimension > 2 m).

Do not apply the sunken filter to aircraft or ships. On aircraft, `y = 0` is the
fuselage datum. On ships, `y = 0` is the waterline, and the filter would drop
the whole underwater hull.

### 1.8 The fmt-17/32 vertex-format fix

Camo netting used to export as self-intersecting blobs. The cause was a
vertex-format decode bug in Dagor-Asset-Explorer
`MatVData.VertexData.FORMATS[17][32]`. The entry read the position at byte
offset 8, but those bytes hold the bone indices and weights. The verified
32-byte layout is:

```
b0-3   per-byte 00/ff mask        b16-21 position (3 × int16 norm)
b4-7   UV set 0 (2 × int16/4096)  b22-23 const 0x7fff (position w)
b8-11  bone indices (4 × uint8)   b24-27 packed normal
b12-15 bone weights (4 × uint8,   b28-31 UV (2 × int16/4096)
       sum ≈ 255)
```

The corrected entry is `PADDING(16), SHORT_VERTEX(), PADDING(6), SHORT_UV()`.

### 1.9 Naval specifics

Ships are a fourth instance of the tank path:
`gamedata/units/ships/*.blk → res/ships/*.grp`. 706 ship unit BLKs resolve to
629 distinct meshes. The decoder needs no ship-specific change.

Note these naval facts:

- `y = 0` is the waterline. Fuso reaches −9.64 m, Chikugo −6.65 m. Turn the
  ground sunken filter off for ships.
- Ship skinned objects (gun masks, flags, antennas) decode to garbage. Skip the
  `_tracks` overlay for ships. This is a known gap.
- The per-vehicle export step takes an explicit vehicle class (`"ground"` /
  `"air"` / `"naval"`). It drives the sunken filter and the cancelled-pose
  switch (see section 3.6) from that value.
- The ship worker task exports the `_xray`, `_dmg`, and `_collision` resources
  direct from the same GRP.

### 1.10 Output

Bulk mode writes these artifacts:

- One OBJ file per mesh (one mesh per vehicle/model, LOD1, geometry only).
- A catalog JSON (the standalone bulk library index).
- A replay-scoped manifest JSON (replay mode only).

Each mesh file uses the model resource as its key. Resource names normalize
dashes to underscores. The catalog JSON holds these keys:

- `tanks` / `air` / `ships` — one entry per mesh, keyed by resource. Heli
  entries are `air` entries with `grp: heliaircrafts.grp`.
- `tankUnits` / `airUnits` / `shipUnits` — every unit id to its mesh key.
- `rigs` — per-unit articulation limits (see section 4).
- `failures` — per-model decode errors, collected not fatal.

Example catalog entry:

```json
{
  "tanks": {
    "m4a3e8_76w_sherman": {
      "obj": "m4a3e8_76w_sherman.obj",
      "resource": "m4a3e8_76w_sherman",
      "skeleton": "m4a3e8_76w_sherman_skeleton",
      "faces": 12345, "vertices": 6789, "lod": 1, "lodCount": 4
    }
  },
  "tankUnits": { "us_m4a3e8_76w_sherman": "m4a3e8_76w_sherman" }
}
```

Current library (2026-07-27): 1,103 tank meshes, 1,220 air meshes (1,124
planes + 96 helicopters), 627 ship meshes, 8 benign failures. The whole
`models/` tree is ~28 GB after brotli compression.

### 1.11 Aircraft OBJ group names

An aircraft OBJ is assembled, with all parts in place, in metres. +X is the
nose, +Y is up and +Z is the right wing. One OBJ group per skeleton node. The
names that recur on jets (checked on about 15 jets, 2026-11-25):

- Airframe: `fuse` (fuselage, often with the intakes, LERX and nacelles),
  `tail` (fixed fins and stabiliser roots), `wing_l` / `wing_r` (a swing-wing
  or cranked jet can add `wing1_l` / `wing1_r`).
- Control surfaces, one group each: `aileron_l/_r`, `flap_l/_r` (several flaps:
  `flap1_l`, `flap2_l`, ...), `flaperon_l/_r`, `elevon_l/_r`, `slat_l/_r` (or
  `slat1_l` ...), `elevator0` (left) / `elevator1` (right), `rudder` (single
  fin) or `rudder0` / `rudder1` (twin fins, left / right), `airbrake_*`, and
  `aileron_interceptor_*` (spoilers). On jets with an all-moving tail the
  `elevator` group is the whole stabiliser panel.
- Engines: `nozzle1_<n>` / `nozzle2_<n>` are the nozzle petals of engines 1
  and 2. Other `nozzle<k>` groups (k >= 3) are small parts, not engine exits.
- Canopy: the glass faces use a material with `glass` in its name. They are
  in `fuse`, `cockpit` or a `blister<n>` group, depending on the model.
- Gear: `gear_*` and `wheel_*` groups are stored in the retracted pose.
  The movement is in the `<model>_anim` animation, between its labels `start`
  (up) and `finish` (down): legs, doors and wheels all have tracks. The same
  animation also moves flaps, slats, canopy and nozzles, so take only the gear
  nodes. The flight model has `GearActuatorSpeed` in 1/s (F-35A 0.2, P-51D-5
  0.1). Its inverse, 5 s and 10 s, fits as the travel time; this is not timed in
  the game. [read from data, 2026-12]
- A weapon hangs at its emitter node with the node's turn, not only its place.
  Aircraft without `WeaponSlots` have whole-plane preset files, and each one
  lists in `HideNodes` the nodes that the other presets use.
  [read from data, 2026-12]
- Not airframe: pylons and stores (`pylon_*`, launcher and bomb names),
  `seat_*`, `optic*`, `chute*`, `hatch*`, `blind*`, `radiator*`, `antenna`,
  `prop*`, and `*_sweep_lim` (wing-sweep limit helpers).
- Some files put the whole aircraft in a single `@root` group. Another variant
  of the same aircraft often has the named groups.

---

## 2. Camouflages and textures

The camo extractor adds the texture half that bulk model extraction skips. It
walks the catalog tanks and resolves each model's default camo diffuse from the
DXP texture packs.

### 2.1 The base layer and the overlay

The per-vehicle `_c` diffuse is the **unpainted** base layer. It is what a
destroyed wreck shows in game. The in-game paint is a separate tiled camo
overlay texture. The shader blends the overlay over the base, masked by the base
alpha channel. Hull plates read alpha ≈ 1 (painted). Tracks and tools read
alpha ≈ 0. A render of the `_c` alone looks like a dead tank.

### 2.2 Where the textures live

| What | Where |
|---|---|
| HQ per-vehicle packs | `content.hq/hq_tex/res/hq_tex_tanks/<grp-stem>.dxp.bin` (preferred) |
| Base-quality packs | `content/base/res/tanks/<grp-stem>.dxp.bin` (fallback) |
| Common nation camo overlays | `content/base/res/zzz-tq_pack.dxp.bin` + `content/base/res/tanks/gm.dxp.bin` |
| Per-unit skins | `skin` blocks in the unit BLK (`replace_tex` / `set_tex`) |
| Marketplace / live (UGC) skins | `cache/contentUGC/**/*.ddsx` |

Texture names split per part: `<model>_body_c` (diffuse), `_n` (normal), `_ao`
(ambient occlusion), plus `_turret_c` and `_gun_c`. Modern vehicles often ship
one whole-vehicle atlas, for example `challenger_mk_3_c`, with no part split.
Formats are DXT1/DXT5 (BC1/BC3). `DDSLoader` uploads them direct.

A texture pack does not always share the GRP stem. A texture-name to DXP-pack
index maps each texture name to its pack. HQ packs win a collision. Rebuild the
index with the `--reindex` option.

### 2.3 How a mesh gets its textures

`content/base/res/dynModelDesc.bin` is the game material description DB. It holds
15k+ models with exact per-slot diffuse bindings and shader classes. Load it in
each worker during bulk export, so exported OBJs carry real `usemtl` names, for
example `2s1_body_ussr_camo_green`. Key the per-resource material JSON
(`mtl.json`) by the same `model.getMaterialName(i)` call. The two sides agree by
construction.

Shader class drives slot behavior: `masked` → camo overlay, `glass` →
translucent, `atest`/`propeller`/`alpha_blend` → alpha-tested, `weapon_fire` →
hidden effect anchor, `decal` → hidden.

A model absent from the desc falls back to name inference. Vote each material
body/turret/gun by mesh-object name, then pick the `_<part>_c` map. For a
single-atlas vehicle, use the whole-vehicle texture and mark the entry
`"wholeTex": true`.

Texture slots of the `dynamic_masked_tank` shader [read from data, 2026-12]:
slot 0 is the colour with the paint mask in alpha, slot 1 the camouflage, slot 2
the normal map (x in alpha, y in green, smoothness in red, metal in blue), slot 3
ambient occlusion in green. The camouflage uses the second UV set.

Bone index 255 in a skinned vertex means "no bone". An aircraft model in its
rest pose has the gear up. The objects `prop01`, `prop02` and `prop03` are the
propeller at rest, at slow speed and at full speed: draw only one of them.
[read from data, 2026-12]

### 2.4 Output

Per resource, the camo extractor writes:

- A per-resource material JSON (`mtl.json`) — usemtl name to
  `{d, part, usage, decal, inferred}`.
- One DDS per texture — extracted once, deduped.
- A camos JSON — per-resource rows, the `units` map (unit id to default camo),
  `unitSkins`, `repaints`, and a `failures` map.

### 2.5 Skin kinds

There are two `skin` block kinds. They render through different viewer paths:

- **Camo-slot skin.** `replace_tex from=us_camo_olive* to=<camo>*`. It swaps
  the shared camo slot. The `<camo>` texture is a mask-blended overlay. It lands
  in `unitSkins` and renders as `camo:<tex>`.
- **Full-repaint skin.** `replace_tex from=<part>_c* to=<part>_skin_<name>_c*`
  for every part. It is a per-material diffuse replacement, not an overlay. It
  renders through the repaint path as `repaint:<name>`, which sets
  `camoTex=null`. The M1A1 "Kate" is the reference example.

A full-repaint default reads from two BLK sources: a signature `skin` block, or
a `default_skin` block with `set_tex` directives.

### 2.6 The camo overlay blend

The viewer injects the camo through `onBeforeCompile` and replaces the three.js
`map_fragment` chunk:

```glsl
mask  = smoothstep(0.03, 0.30, base.a);   // fresh-paint boost
paint = clamp(camo.rgb * (0.5 + 2.0 * luma(base)), 0.0, 1.0);
rgb   = mix(base.rgb, paint, mask);
```

The base alpha is a paint-wear map, mean ≈ 0.2. A linear mix leaves tanks as
wrecks, so the smoothstep boosts fresh paint. The paint color is the camo
modulated by base luminance detail.

**`camo_skin_tex`.** A `default_skin` or `skin` block can set this texture for a
body texture. It has the UVs of the body and lies on the camouflage by its own
alpha: `camo = mix(camo, skin.rgb, skin.a)` and `part = mix(part, 1, skin.a)`,
before the camouflage goes on the body. Most of them hold only numbers and
signs. A texture with `noskin` in the name has alpha 0 everywhere and removes
the signs. [verified in the open engine source and on the textures, 2026-12]

### 2.7 Aircraft and cached skins

Aircraft paint differs from tanks. Every aircraft skin is a full painted
diffuse, with no overlay and no mask. The flightmodel BLK `user_skin` `from`
slot names the default. The `--only air` option wires aircraft and helis.

Downloadable skins are not in any pack. Two caches hold them:
`cache/contentUGC/` (marketplace, for example Maus X-1) and `cache/content/`
(official downloadable camos, for example jet unlockables). Both hold
content-addressed DDSx blobs, and the cache folder has no name manifest. Both
lists can be read elsewhere, and the textures can be downloaded without the game:
see [05 section 3.13](05-char-server-api.md#313-marketplace-and-inventory-reads).
The vehicle of a
Marketplace skin is in `aces.vromfs.bin` `config/skins_market.blk`; see
[05 section 3.12](05-char-server-api.md#312-cosmetics-names-and-sources). The cached-skin recovery
step correlates each blob against each aircraft default diffuse by edge-map
cross-correlation, then writes a `cached<N>` repaint. UGC repaints carry
alpha = 0 everywhere, so the overlay blend disables itself on them.

---

## 3. X-ray and damage model

The X-ray shows internal modules, crew, and ammo. The damage model (DM) is the
data source. The aircraft X-ray extractor exports aircraft X-ray in the same
shape the tank pipeline
([06-ballistics-and-armor.md](06-ballistics-and-armor.md)) produces: a per-unit
damage JSON and an X-ray OBJ. The viewer consumes both classes the same way.

### 3.1 Tank armor data

Each tank `DamageParts` child declares `armorClass` and `armorThickness` direct.
The DM data feeds armor thickness into penetration. See
[06-ballistics-and-armor.md](06-ballistics-and-armor.md).

Commander cupola: no tank DM has a part named `cupola`. The cupola armor is the
part `turret_commander_dm` (an armor plate, class CHA or RHA, usually 20 to
100 mm, filed under the `turret`, `mask` or `hull` group). It is in about 565
ground collision models. Do not mix it up with `commander_dm` (the crew member)
or `commander_panoramic_sight_dm` (an optics module).

### 3.2 Aircraft armor data

Aircraft differ from tanks in five ways:

1. **Group name is the armor class.** Aircraft `DamageParts` group by
   armor-class name. The parts carry only `hp` and `genericDamageMult`:

   ```
   DamageParts
     armor10            <- this group name is an armor class
       armor2_dm { hp=40 }
     glass60            <- 60mm bulletproof glass
       armor1_dm { hp=100 }
     steel_pilot        <- pilot back-armor
       pilot_dm { hp=20, fireProtectionHp=20 }
     c_dural7           <- composite: 90% dural + 10% dural7
       fuse_dm { hp=44.5 }
   ```

   Class definitions resolve in `gamedata/flightmodels/dm/armorclasses.blk`
   (347 classes), NOT the tank file. Resolve a composite class to a
   probability-weighted `armorThickness` plus a `compositeMembers` map. The
   extractor synthesizes a pseudo-part per group in `partsByName`.

2. **No per-vehicle damage resources in the family GRPs.** Aircraft family GRPs
   hold only `<model>`, `_anim`, `_animtree`, `_char`, `_skeleton`. There is no
   dmg mesh, so the Armor mode stays disabled. The reader must assemble the
   X-ray.

3. **Real X-ray meshes exist for ~220 modern jets and helicopters only.** The
   dynmodel and its skeleton ship in different packs. The `<model>_xray`
   dynmodel sits in `res/aircraft_xray.grp` and the per-nation
   `*aircraft_xray.grp` packs. The `<model>_xray_skeleton` GeomNodeTree sits in
   the `*aircraft_logic.grp` packs. Attach the skeleton with `setGeomNodeTree()`
   before `getModel()`. Xray node rotations include a y↔z swap (det −1), so
   derive face winding from the total transform determinant.

4. **WW2 props have no real internal meshes anywhere.** The extractor
   synthesizes stand-ins: engines shaped from the FM
   (`gamedata/flightmodels/fm/<fmFile>.blk`), guns as a breech box plus barrel,
   and real seated pilot figures from `res/pilots.grp`. The pilot into-OBJ
   transform is `(x, y, z) → (−z, y−0.25, −x)` with winding reversed (det −1).

5. **Positions come from the plane skeleton and emitter aliases.** Resolve a
   part position in this order: the exact node `<part>_dm` or `<part>`; then
   aliases (`pilotN`, `emtr_fuel<N>` for `tank<N>`, `emtr_oil<N>` for oil
   coolers, `emtr_water<N>` for water radiators, `emtr_shellrejection<N>` for
   cowl guns, `cockpit`); then skip.

### 3.3 Collision hulls

Collision ships for aircraft in the `*aircraft_logic.grp` packs. There are 1,247
`<model>_collision` resources, and every one of the 1,557 air units resolves
one. The payload is the same `0xACE50001`-zstd node format that tanks use. The
collision-mesh parser reads it unchanged. Nodes are named exactly `<part>_dm`,
one convex hull per DM part.

Newer tank collision resources use a different class, `0xACE50003`. Its name
table is positional and correct: each 48-byte node record holds its own name
offset, the names equal the `dm_skeleton` node set (less `root`), and each
record's local bounding box equals the bounding box of its paired mesh. But one
node mesh can hold many DM plates. On a modern hull (tested on the M1A1 HC), the
node count fell and the triangle count rose against the older `0xACE50001`
file, and one node (`turret_02_top_dm`) covers most of the hull shell. Plates
such as `body_front_dm` and `superstructure_*` then have no node of their own.
The 16-bit value after each BVH leaf is a triangle edge-active mask, not a part
id. It holds 3 bits per triangle (up to 4 triangles per leaf, low triangle
first), and the top 4 bits are 0. Bit e is the edge from vertex e to vertex
e+1. A bit is set when the edge is a mesh boundary or a concave edge with a
dihedral angle above about 4 to 5 degrees. It is clear on flat and convex
edges. The resource holds no other per-triangle table, so a merged node mesh
carries no plate id. Do not assume that a node name names the plate under the
hit. Recover the plate from the layer geometry (thickness and position) or from
a live capture.

**Class id in the pack versus in the data.** In the 2.61 install every tank
`<model>_collision` entry of the pack table has class id `0xACE50000`, but the
resource bytes themselves start with the u32 `0xACE50003` (1,351 of 1,351
tank collision resources). Trust the leading u32 of the data, not the table.
After it comes a Dagor compressed block head: a u32 whose low 24 bits are the
packed size and whose top byte is the method (`0x40` zstd, `0x00` stored; a
few small non-vehicle resources are stored). The zstd frame is followed by
padding up to the next resource, so cut the input to the size in the head
before decoding. [verified, 2.61.0.37 install, 2026-11]

**Finding a unit's collision resource.** The unit file's `model` names the
model, and the resource is `<model>_collision`. Only about 46 % of ground units
(587 of 1,263) have a pack named `<unit id>.grp` that holds it. The others sit
in a pack of a related vehicle, so build an index of all
`content/base/res/tanks/*.grp` name tables (pack heads only, a fraction of a
second). Name lookups should ignore case. [verified, 2.61.0.37 install, 2026-11]

**Plates are thin sheets.** In the collision mesh a plain armour plate
(`body_front_dm`, `body_side_dm`, ...) is a closed sheet about 10 mm deep,
whatever its `armorThickness`; on the Tiger H1 the 60 mm `body_side` and the
100 mm `body_front` are both about 10 to 12 mm deep along the normal. Solid
parts are modelled at full depth: the cast `turret_side` of the Tiger is 82 mm
deep along the normal, equal to its `armorThickness`. This is why the game
charges plain parts by the nominal value and SOLID parts by the chord (see
`06-ballistics-and-armor.md` section 4.6). [verified, 2.61.0.12, 2026-11]

Each node also carries `CollisionNode` behaviour flags: the u16 at `+6` of the
node's 8-byte meta entry, which is also the u16 at `+8` of its 48-byte record.
The flags are TRACEABLE 0x1, PHYS_COLLIDABLE 0x2, SOLID 0x4, then
FLAG_ALLOW_HOLE, FLAG_DAMAGE_REQUIRED, FLAG_CUT_REQUIRED, FLAG_CHECK_SIDE,
FLAG_ALLOW_BULLET_DECAL and FLAG_ALLOW_SPLASH_HOLE. The order comes from the
client's enum name table. SOLID decides if a hit on the node is charged from
the mesh chord (see `06-ballistics-and-armor.md` section 4.6). On a T-80UE1,
the hull front layers are 0x7 and most other nodes are 0x3.

**Axis handedness.** Collision node vertices (after the node transform) are in
the game's native frame. A visual or X-ray mesh exported to OBJ through the DAE
`getOBJ()` path has z negated. So a raw collision export is the mirror image of
the visual model on z: on the M1A1 HC, `track_l_dm` sits at z = +1.32 in the
collision data, while the visual `wheel_l_*` sits at z = −1.36. To overlay the
two, negate the collision z and reverse its triangle winding. The winding
reversal keeps the native facing: tank collision meshes are wound inward
(negative signed volume).

### 3.4 How the X-ray OBJ is assembled

Assemble per unit, in this order. A later step skips a part base an earlier step
covered:

1. Real X-ray dynmodel objects, posed by the dedicated X-ray skeleton.
2. Base-mesh copies of `armor_*` and `radiator*` render objects.
3. Collision hulls for DM parts the earlier steps missed. Object names get a
   `_hull` suffix. Exclude crew, so the seated figure in step 4 wins. Hulls are
   authored with the opposite face orientation, so do not run them through the
   usual winding reversal.
4. Stand-ins for whatever remains. Object names get a `_standin` suffix.

The JSON carries `hasRealXray`, `hasCollisionHulls`, `collisionHulls`,
`standins`, `partsByName`, `armorClasses`, and `objectPartMap`.

### 3.5 Weapon loadouts

The loadout extractor reads the unit BLK `WeaponSlots` block. Each
`WeaponSlot` holds `WeaponPreset`s. Each preset lists `ShowNodes` (pylon and
rail meshes baked into the base model, hidden by default) and
`Weapon { blk, emitter }`, where `emitter` names the skeleton node the ordnance
hangs from. Each weapon BLK carries a `mesh` param naming the ordnance
dynmodel. Output is a per-unit loadout JSON.

Each `Weapon` block also names its damage parts with `barrelDP` and
`breechDP`. Do not take a numbered barrel name as the main gun. On the
T-80BVM, `gun_barrel_dm` / `cannon_breech_dm` is the 125 mm gun,
`gun_barrel_01_dm` is the coaxial PKTM and `gun_barrel_02_dm` is the NSV. The
Pantsir SM-SV has no plain name at all: its four 30 mm 2A38M barrels are
`gun_barrel_01_dm` to `_04_dm` (breeches `cannon_breech_01_dm` and `_02_dm`),
and `gun_barrel_05_dm` is the 57E6M missile launcher. [verified, datamine,
2026-11]

### 3.6 Cancelled-pose rigids

Tanks and planes need opposite handling. A ground vehicle renders a
cancelled-pose node untransformed. An aircraft applies the wtm to it. Use a
per-class switch: untransformed for ground, apply the wtm for aircraft. The
per-vehicle export step sets it from the vehicle class.

### 3.7 Client runtime state of a vehicle

This section is about the running client, not the datamine. The client keeps
vehicle state in daECS components (looked up by the FNV-1a hash of the name)
and in a native unit object. Component names are stable across patches. Unit
object offsets move with each build, so each one carries its build id.

**Ammunition** [verified, Linux client build `00ae3f17`, custom battle,
T-80BVM, 2026-11]

| component | content |
|---|---|
| `ammo_slots__node` | one 16-byte record per rack slot: a pointer to the slot's collision record, then a pointer to its live 4x4 matrix |
| `ammo_slots__numAmmo` | a `u32` per slot. NOT reliable on the client: an enemy with 4 rounds read 16 full slots, and the local vehicle read 53 full slots for 16 rounds |
| `ammo_stowage__weaponAmmoCount` | a `u32` per stowage: rounds in the racks, the round in the breech not included. Correct for other players too (4 for a spawn with 5), and it goes down by one on each shot they fire |
| `ammo_clusters__slotsRange` | a `[begin, end)` pair of `u32` per rack group (`shells` or `charges` block) |
| `ammo_clusters__typeAndStage` | 2 bytes per group: byte 0 is 1 for charges and 0 for shells, byte 1 is the stage (1 first, 2 second) |
| `ammo_stowages__clustersRange` | a `[begin, end)` pair of group indices per stowage |

The client's slot list is the unit file's list **reversed**, groups and slots
both. On the T-80BVM, slot 0 is `ammo_body_28_dm` and slot 27 is
`ammo_body_01_dm`; slots 28 to 55 are `ammo_turret_28_dm` to `_01_dm`. So the
spawn fill of [06 §3.5](06-ballistics-and-armor.md) ("from the last listed
slot", "the cluster listed last first") runs from the lowest slot index up in
the client's list. With N rounds in the racks, the first N shell slots and the
first N charge slots of that order matched the in-game X-ray at spawn.

An ammo slot's collision record is 0x40 bytes, with the box corners as two
`float3` at +0x08 and +0x14 in the node's own frame. [build `00ae3f17`]

**Collision node names.** The per-model collision node table has 0x48-byte
entries: a record pointer at +0x00 and the name at +0x20. A short name is
inline and NUL terminated. A long name (seen from 24 characters, for example
`composite_armor_turret_01_dm`) is stored as a pointer and a `u64` length at
+0x20 instead. A T-80BVM has 461 entries. [build `00ae3f17`]

**Life and death.** The unit object holds two battle-clock floats: the time
of death (-1.0 while alive) and the spawn time of the current life. On build
`00ae3f17` they are at unit + 0x10a8 and unit + 0xaa0. In a custom battle a
vehicle can respawn in the same ECS entity, and its time of death is then not
cleared. A helicopter died at 2796.8 and respawned 95 m away on its pad; its
time of death stayed 2796.8 and its spawn time became 2812.4. A spawn time
later than the time of death means a new life; every wreck in the same
battle read an earlier spawn time. [verified, 2026-11]

**Repair parts.** `repair_system_parts_id` holds 6-byte records: a part id and
an `int32` global id. The high byte of the global id equals the part id. The
low 16 bits matched the index into the `config/damagemodelparts.blk` name
list ([03 §2.4b](03-replays.md#24b-spawns-ecs-messages-and-damage-state)) plus
2, on 20 of 21 parts of one Leopard. `repair_system_parts_state` is a `u32` per
part; bit 0 is "broken". A destroyed (black) barrel did not set bit 0, so
that state is stored somewhere else, not yet found. [partly verified,
2026-11]

**A live enemy with no position.** In a ground battle the client does not
always hold the position of a live enemy ground vehicle. The entity stays, with
the same index and generation, but the translation of its `transform` is exactly
(0, 0, 0). In one 45 s watch, five entities of the enemy team did this 1 to 4 s
after they appeared at a spawn point. Two of them then got a real position again,
about 650 m from the spawn point, 1.1 s and 9.0 s later. No vehicle of the
player's own team did this. The rule that decides when the position returns
(distance, line of sight or other) was not found, and it is not known whether
the server withholds the position or the client clears it. [verified live,
2.63.0.47, 2026-12-28, one battle]

### 3.8 Ground field repair time

The tank field repair is daScript, so the rule can be read in the datamine:
`game.vromfs.bin/gamecommon/unit/repair_system.das` and
`repair_system_common.das`. [verified from source and in 2.61 server
replays, 2026-11]

- The parts and their values come from `config/damagemodel.blk`
  `repairTanks`: per part `speed` (default 1), `partRepairHp` (top-level
  default 0.7), `hpForRepair` (default 0), `serially`, `completely`,
  `modRequired` (default true), `onlySurfaceRepair`. [verified, source]
- A part can be repaired when its relative hp is at or below `hpForRepair`.
  With the default 0 only a destroyed part is repaired. [verified, source]
- Repair speed `S` = tool kit `speedMultiplier` (product of all such keys in
  the mod effects; `tank_tool_kit` has none in `effects`, 1.1 only in
  `upgradeEffect` and `overdriveEffect`) x a free or consumable tool kit
  factor (native) x the difficulty `tankRepairSpeed` (RB/SB 3.5, AB 5.0) x
  the crew repair factor. On a repair point it also takes
  `tankRepairOnBaseMul`. [verified, source]
- Time of one part = (part hp x `partRepairHp` - current hp) / (part `speed`
  x `S`). The hp is the absolute `hp` of the part in the unit's
  `DamageParts` (a part with no own `hp` takes its group's). [verified,
  source and replays]
- All parts repair at the same time. The repair time is the longest part
  time; each part is restored as soon as it reaches its target. Parts with
  `serially` would be summed and done one at a time; no stock `repairTanks`
  entry sets `serially`. In 107 of 139 replay repairs with two or more
  destroyed parts, every part gave the same `S` within 5 %, tracks included
  (300 hp x 0.7 / 1.7). The first remaining time sent equals the time of the
  last part restored. [verified, source and replays]
- The start delay is `repairDelayTimerForTanks` (the `repairTanks`
  `repairDelayTimer`, 1.5 s). [verified, source and replays]
- `wpcost.blk` `maxDmPartRepairTimeSec` = floor of the largest part hp x
  `partRepairHp` / `speed` of the unit. Examples: 140 = a track part of
  300 hp x 0.7 / 1.5; 166 = a 250 hp barrel / 1.5 (KV-2, M109, Object 268).
  [verified, data]
- The crew menu value "maximum possible time to repair the tank"
  (`fieldRepairTankFullRepairTime`) is `maxDmPartRepairTimeSec` /
  `tankRepairSpeed` / the mean `fieldRepairSpeedMultiplier` of the five tank
  roles (the client sums the five values and multiplies by 0.2).
  `fieldRepairSpeedMultiplier` goes from 1.0 to 2.0 (`rank.blk`). With 140,
  RB: 40 s at no skill, 20 s at full skill. With 166 at full skill it is
  23.7 s. Players report "20 s aced" and about 24 s for the large-gun
  tanks. [verified, client code]
- Crew factor in battle (`crewRepairSpeedMultiplier`, native). In 351
  replay repairs, `S` / 3.5 ran from about 0.7 to 2.5 (median 1.13).
  Knocked-out crew lower it: median 1.26 with none out in the 90 s before the
  start, 1.09 with one, 0.84 with two, 0.74 with three. A 2024 dev blog says
  the mean over the crew counts, a knocked-out member counts as unskilled,
  and health maps linearly to a factor of 0.5 to 1. A mean of skill factor x
  (0.5 + 0.5 x health) with a knocked-out member at 1.0 x 0.5 fits these
  numbers. [probable; the native code was not read. Values above 2.0 are
  not explained (leadership or the tool kit upgrade?)]
- Example, RB, full skill (2.0), parts from 0 hp: a 200 hp main barrel
  19.0 s, a 50 hp barrel segment 4.8 s, the breech (150) 17.9 s, a turret
  drive (250, to 0.7, speed 1.3) 19.2 s, the engine (100, speed 0.8) 17.9 s,
  a track (300) 17.6 s. With all of them damaged the repair takes 19.2 s.

### 3.9 Smoke grenade launchers

**Unit BLK.** A tank's smoke launcher is a `Weapon` block with
`triggerGroup = "smoke"`, in `commonWeapons` or in a modification's
`effects/commonWeapons` (often `tank_smoke_screen_system_mod`; on the M1A2
SEP v2 the `laser_rangefinder_lws_sep` mod swaps the 12-tube 66 mm launcher
for a 30-tube 40 mm one). Its keys:

- `emitter`, `emitterGenRange = [first, last]`, `emitterGenFmt =
  "emtr_mortar_flame_%02d"`: one skeleton node per tube. `bullets` equals the
  tube count on the units checked (12 on the M1A2, 14 on the Leclerc).
- `salvo` (2 on most, 4 on the M1A2 and Kanonenjagdpanzer, 7 on the
  Leclerc, 1 on a smoke mortar) and `salvoDelay` (0.5 s).
- `turret { head, gun }`, nearly always `bone_grenade` (617 entries;
  `bone_grenade_01` / `_02` for a second launcher). `limits yaw = [0, 0]`:
  the launcher node never traverses on its own.
- A few vehicles carry two smoke weapons on different triggers, for example a
  60 mm smoke mortar (`maxDistance` 2000) plus a grenade launcher on the
  Merkava Mk.4 and the Namer.

**Weapon BLK** (`groundModels_weapons/*smoke*`, `*galix*`,
`81mm_tucha_launcher`, `81mm_3d17_smoke_launcher`, `*_smoke_barrel_launcher`):
the `rocket` block holds `startSpeed`, `maxDistance` / `minDistance` (12 m on
most 66 to 81 mm launchers, 17 m for the 3D17, 35 m for GALIX, 2000 m for
mortars and the old Soviet smoke barrels), `maxDeltaAngle` (20, 30 or 40),
`maxDeltaAngleVertical` (2), `smokeShellRad` (9), `smokeActivateTime` (2 s,
5 s for mortars and barrels) and `smokeTime` (20 s). The meaning of
`maxDeltaAngle` for a smoke grenade is not known.

**The cloud in the running game.** Each grenade makes one ECS entity when it
lands. Its archetype carries `smoke__pos` (12-byte float3, world position of
the cloud centre), `smoke__radius` (float, per entity: 9.0 for a Merkava Mk.4M grenade, which
equals its `smokeShellRad`, and 16.0 for the M416 105 mm smoke shell fired
from an XM-1),
`smoke__time` (float, remaining life, counts down from `smokeTime` 20 s),
`smoke__activate_time` (float, counts down to about 0, then the cloud is
active), `smoke__fx_time` (float, `smoke__time` minus 4 s), `smoke__fx_id`,
`smoke__smokeFxName` (inline string, `smokescreen_medium` for the grenade,
`smokescreen_big` for the shell), `smoke__transparent_for_thermal` (u8) and
`smoke__target_signature_type_flags` (i32 25). The entity is removed when
`smoke__time` ends. These components are not in the registry until the first
smoke of the session spawns, and the archetype index differs between
sessions (44 for the grenade, 42 for the shell after a change of vehicle), so find
the clouds by component, not by archetype. The `smoke_occluder__*` names in the published
ECS hash list did not resolve on the tank cloud. [verified live, test drive,
2026-12-08: one Merkava salvo gave 3 entities, two centres 12.6 m ahead of
the tank and 2.2 m up, one 30 m ahead; one entity started 4.7 s after the
others]

**Direction is in the model, not the data.** Each `emtr_mortar_flame_NN` node
in `<resource>_skeleton` has its own orientation; the local +X axis is the
launch direction (it points out of the tube: forward and up, toward the
tube's own side). Its parent is the `bone_grenade` node, and that sits under
`bone_turret` on a turreted tank (the tubes turn with the turret) or under
`root` on a hull mount. Yaw from the hull/turret forward axis, + toward the
node's own side, and pitch, at turret yaw 0: [verified, datamine 2.61.0.12]

| Vehicle | Tubes | Mount | Yaw per tube pair (deg) | Pitch |
|---|---|---|---|---|
| M1A2 SEP v2 (66 mm) | 12 | turret | ±5, ±25, ±55, ±15, ±45, ±35 | 25-28 |
| Leopard 2A7V | 12 | turret | +2/-6, +2/-3, +9/-7, +9/-7, +24/-17, +24/-13 | 45 |
| Leclerc S2 (GALIX) | 14 | turret | ±86, ±54, ±45, ±21, ±4, ±119, ±160 | 10-19 |
| T-80BVM (Tucha) | 8 | turret | all 0 | 45 |
| Challenger 2 TES | 10 | turret | ±13, ±35, ±48, ±25, ±3 | 23-31 |
| Type 10 | 8 | turret | ±3, ±10, ±18, ±23 | 46 |
| Merkava Mk.4M | 12 | turret | +11 / -9 | 16 |
| Strv 122 (GALIX) | 8 | turret | 13 to 49 each side | 5-10 |
| ZTZ99A | 10 | turret | ±1, ±14, ±25, ±9, ±1 | 26-28 |
| Ariete AMV | 8 | turret | ±23, ±32, ±38, ±55 | 10 |
| Kanonenjagdpanzer | 8 | hull | 0, ±14, ±27, ±39 | 38-45 |
| Namer (hull set) | 12 | hull | ±12 | 18 |
| VBCI (rear set) | 6 | hull | ±73, ±112, ±160 | 9-17 |

The Leclerc's GALIX tubes face from the front round to the rear, so its
salvos land all around the tank; most other MBTs fan the tubes within about
60 degrees of the turret front. The Strv 103 has its launcher under a fixed
`bone_turret` node (the turretless hull does not traverse), so it should act
as a hull mount [probable]. Which tubes a salvo uses (in
emitter order or otherwise) is not confirmed. [probable: `salvo` is the
number of grenades per press]

More skeleton details [verified, datamine 2.61.0.12, all tank skeletons]:

- A second launcher on the same vehicle often uses the node name
  `emtr_mortart_flame_%02d` (with the extra "t"), and its Weapon block's
  `emitterGenFmt` names it so (VBCI and Jaguar EBRC rear sets, Namer hull
  set, Leopard 2A5 PSO, Tortoise). A reader that only matches
  `emtr_mortar_flame` misses these tubes.
- A one-tube smoke mortar can have `emitterGenRange = [1, 1]` with
  `emitter` set to another node (Merkava Mk.4: `emtr_mortar_flame_13`); the
  `emitter` node is the tube.
- Hull mounts (the tube's parent chain does not pass through the main
  gun's turret bone) are mostly WWII German Nebelkerzen sets (Pz.III,
  Pz.IV, StuG III, Jagdpanther, Kanonenjagdpanzer), the old Soviet rear
  smoke barrels (IS-2/3/4, T-10, T-54, Object 268 / 416), Italian and
  Hungarian WWII vehicles, and a few modern sets (Namer, VBCI, Jaguar EBRC,
  Pbv 301). Some vehicles have both: the Namer has a turret 6-tube set, a
  hull 12-tube set and a 60 mm mortar; the VBCI a turret 8-tube GALIX set
  and a rear hull 6-tube set.

---

## 4. Turret traverse and gun elevation

The primary gun barrel and turret angles come from two datamine sources, joined
per unit.

### 4.1 The two data sources

- **Unit BLK.** `gamedata/units/tankmodels/<unit>.blk` carries the primary
  weapon under `commonWeapons`. It gives the bone names, the slew rates, and the
  elevation limits:

  ```
  [commonWeapons][Weapon] trigger='gunner0'
    [turret]  head='bone_turret'  gun='bone_gun'  barrel='bone_gun_barrel'
    speedYaw = 40.0    speedPitch = 40.0
    [limits]      yaw=(-180,180)   pitch=(-9,20)
    [limitsTable] lim1=(-180,-105, 3,20)
                  lim2=(-105, 105,-9,20)
                  lim3=( 105, 180, 3,20)
  ```

  `limitsTable` rows are `(yawMin, yawMax, pitchMin, pitchMax)`. They model the
  hull-clearance depression limit over the engine deck. Select the `Weapon`
  whose `trigger` is `gunner0`. Otherwise select the first `Weapon` that has a
  `[turret]` block and whose `blk` is not `dummy_weapon.blk`. Seven vehicles
  name a mount other than `bone_turret`/`bone_gun`, for example the M113.

- **Skeleton.** The `<resource>_skeleton` GeomNodeTree gives the node
  hierarchy and the pivot origins. Node names match OBJ group names exactly,
  because `realres.py::getOBJ` calls `skeleton.getNodeByName(obj.name)`. Model
  +X is forward, +Y is up. Traverse rotates about Y at the head-bone origin.
  Elevation rotates about the lateral axis at the gun-bone origin.

- **Collision parts.** The `*_dm` collision parts are posed by their own
  skeleton, `<resource>_dm_skeleton`, which carries its own `bone_turret` and
  `bone_gun`. A part traverses when its node lies under the head bone and
  elevates when it lies under the gun bone. Part names do not tell you this.
  On the M1A1, `turret_02_front_dm`, `turret_03_back_dm`, `turret_02_side_dm`
  and `turret_02_top_dm` hang off the root, so they are hull plates. Many
  turret add-ons (`ex_armor_*`, `ex_decor_*`, the turret ammo) are under
  `bone_turret` with no "turret" in the name. On the T-80BVM, the autoloader
  carousel (`ammo_body_*`, most `ammo_turret_*`, `autoloader_dm`) is under
  `bone_turret`, so it turns with the turret. Some hull-front plates are
  named `turret_0N_front_dm`. On both, the head-bone origin is the same in
  the main and the `_dm` skeleton. [verified, 2026-11]

### 4.2 Articulation math

Turret traverse and gun elevation reduce to a small set of angle operations on
top of the two data sources above, all in degrees:

- Normalize an accumulated heading to `(-180, 180]` before comparing it against
  a limit or slewing toward it — a turret that has spun three revolutions
  arrives near 1080 degrees.
- Clamp traverse to the yaw arc from `[limits]`.
- For a unit with a `limitsTable`, select the band whose yaw range contains the
  current yaw and clamp pitch to that band's range; fall back to the flat
  `[limits]` pitch arc when the unit has no table.
- Slew toward a target at no more than `rate * dt`, taking the shortest arc.

The turret is driven from `aimYaw`/`aimPitch`, which arrive as world-absolute
radians. The target turret yaw is `wrapAngle(aimYaw - hullHeading)`. The target
gun pitch is `aimPitch`, because ground hulls render flat. The recorded track is
the sight ray, not the gun, so it must still be clamped to the unit's limits: a
Leopard 2A4 elevates to +20 while the track reaches +50.

Articulation does not apply to aircraft, ships, or secondary turrets — a replay
records one aim direction per entity.

## 5. Battle rating

The battle rating (BR) is in `char.vromfs.bin/config/wpcost.blk`, one block per
unit id: `BR = economicRank / 3 + 1`, rounded to one decimal. Each mode has its
own key: `economicRankArcade` (AB), `economicRankHistorical` (RB) and
`economicRankSimulation` (SB). The plain `economicRank` key is not a mode BR.
Example: `us_m47_patton_II` has `economicRankHistorical` 19 (BR 7.3).
[verified, 2.58]

- Aircraft have a second set of keys for ground battles with aircraft (SQB,
  ground RB): `economicRankTankHistorical` and `economicRankTankSimulation`.
  Use them before `economicRankHistorical`. Example: `f_16c_block_50` has
  `economicRankHistorical` 38 (BR 13.7) but `economicRankTankHistorical` 35
  (BR 12.7). [verified, 2.58]
- A few aircraft (43 in the 2026-10 datamine, all jets near BR 9) also have
  keys for naval battles: `economicRankShipArcade` and
  `economicRankShipHistorical`. There is no ship simulator key. All of them
  have the value 25 (BR 9.3). Example: `f3h-2` has AB 9.3, RB 9.0, SB 9.3,
  ground 8.7 and naval 9.3. [verified, 2026-10 datamine]
- The ground keys exist on 521 aircraft. Ground battles have no arcade key
  for aircraft.
- The vehicle card writes the BR of the current mode, then the BRs of the
  other battle types that differ, in brackets and split by `" | "`, each after
  its unit-type glyph: `6.0 (▮ 6.3)`. It does not show a ship BR in simulator
  mode. The glyphs are text keys in `lang.vromfs.bin/lang/*.csv` that the
  game's symbol font (`symbols_skyquake.ttf`) draws: `icon/unittype/aircraft`
  `▭` (U+25AD), `tank` `▮` (U+25AE), `ship` `┚` (U+251A), `boat` `⋛`
  (U+22DB), `helicopter` `⋡` (U+22E1), `human` `╞` (U+255E).
  [read, `gui.vromfs.bin/scripts/airInfo.nut`, 2026-10 datamine]
- Some aircraft unit files have no `wpcost.blk` block at all. These are AI,
  tutorial and event units (for example `dummy_plane`, `fau-1`, `ju-52`,
  `spitfire_ix_tutorial`), not planes that a player can fly. A missing block
  is a simple filter for them. [verified, 2026-10 datamine]
- Every unit block in `wpcost.blk` has at least one `economicRank*` key. A
  lookup fails only when the unit id is wrong. Some ids are not the short
  name: the M1A2 SEP is `us_m1a2_sep_abrams` and the 2S6 is `ussr_zprk_2s6`.
  [verified, 2.58]
- The vehicle ids of the TSS tournament site are the same unit ids. All 245
  ids in six sampled tournaments were in `wpcost.blk`. See
  [10-sre-tss-info.md](10-sre-tss-info.md). [verified, 2.58]
- Unit ids in `wpcost.blk` keep their mixed case (`germ_pzkpfw_VI_ausf_h1_tiger`,
  `cn_type_63_I`). The unit and weapon file paths inside `aces.vromfs.bin` are
  lower case, as in the datamine, and the wiki uses lower-case ids. Weapon
  paths in unit files are mixed case (`groundModels_weapons`).
  About 108 of 1239 ground ids differ only by case, so match ids
  case-insensitively. The `lang/units.csv` keys (`<id>_shop`) use the mixed case.
  [verified, 2.61.0.12 datamine and 2.61.0.37 install, 2026-11]
- `wpcost.blk` holds only the BR of its patch. For a BR at an earlier date, read
  the `char.vromfs.bin` of that patch.

## 5a. Unit type tags (`unittags.blk`)

Each unit in `unittags.blk` carries a set of tags. The `type_*` tags give
the role, and the plain tags `air`, `aircraft`, `tank`, `helicopter`,
`ship` and `boat` give the class.

- `type_assault` is the attacker (ground-attack) aircraft class. It is
  never on a ground vehicle. Examples: Ayit (`a_4n`), Yak-130
  (`yak_130_early`). These units usually also carry
  `type_strike_aircraft`, but `type_assault` comes first in the tag order.
- Do not map `type_assault` to a tank role. If a classifier takes the
  first `type_*` tag it finds, a wrong `type_assault` entry wins over
  `type_strike_aircraft`.
- In one cache of about 3,000 units, 253 units carried `type_assault`.
  All 253 had `air` and none had `tank`. No unit had both `aircraft` and
  `tank`.
- Ground role tags: `type_light_tank`, `type_medium_tank`,
  `type_heavy_tank`, `type_tank_destroyer`, `type_spaa`,
  `type_missile_tank`, `type_football_tank`.

## 5b. Display names (`lang/units.csv`)

The display name of a unit is in `lang/units.csv` in `lang.vromfs.bin`.
The key is `<id>_shop` (the research tree name). The tanks that were
examined also have `<id>_0` and `<id>_1` with the same name, and `<id>_2`
with the class name, for example `MBT`.

- The game's own name can differ between two copies of the same vehicle
  in different nations. The Swedish `sw_t_80u` is `T 80 U` (spaces), but
  the Soviet `ussr_t_80u` is `T-80U`. Show the name from the table. Do not
  "correct" it. [verified, lang.vromfs.bin, Oct 2026]
- Names can carry decoration glyphs: country markers (`▄`, `▀`), event and
  premium markers (`◊`), and Private Use Area characters. A renderer whose
  font cannot draw them must strip them.
- The UI function `getUnitName(unit, shopName = true)` in
  `gui.vromfs.bin/scripts/unit/unitinfo.nut` reads `<id>_shop` by default and
  `<id>_0` when `shopName` is false. The debriefing and the kill card also use
  `_shop`. `_0` is the long name: for 1903 of 3474 `wpcost.blk` units it
  differs from `_shop`, often by a nickname (`A6M2` and `A6M2 Reisen`).
  [read, 2.61.0.44 install, 2026-11]
- In the 2.61.0.44 install, 3427 of 3474 `wpcost.blk` units have a `_shop`
  key. The 47 infantry weapons (`exp_human`) have none, and the two
  `*_m551_football` tanks have an empty value. [verified, 2026-11]
- The marker glyphs in `_shop` names are Unicode symbols of class So (for
  example `▄` U+2584, `␗` U+2417, `☢` U+2622, `◄` U+25C4), one math symbol
  (`⋠` U+22E0, class Sm) and one Private Use Area character (U+F059). They
  come before the name, except U+F059. Names also hold U+00A0 (no-break
  space) and U+2019 (right single quote), which are normal text.
  [verified, 2.61.0.44 install, 2026-11]
- The last row of `lang/units.csv` is a marker row with the key
  `SHIPS_LANG_KEEP_IT_ALWAYS_FIRST`. The last row of
  `lang/missions_locations.csv` is `MISSIONS_LOCATIONS_LANG_KEEP_IT_ALWAYS_FIRST`.
  Both files use `;` as the delimiter and quote each field.
  [verified, 2.61.0.44 install, 2026-11]
- Gun and round names are in `lang/units_weaponry.csv`. A gun's key is
  `weapons/<weapon file name without .blk>`, for example
  `weapons/75mm_m3_user_cannon` is `75 mm M3 cannon`. A round's key is its
  `bulletName`, for example `75mm_m61` is `M61 shot`. Two weapon files can
  have the same gun name (`75mm_m3_open_turret_user_cannon` is also
  `75 mm M3 cannon`). [verified, lang.vromfs.bin 2.61.0.37, Nov 2026]

## 5c. Research tree layout (`shop.blk`)

`char.vromfs.bin/config/shop.blk` holds the research trees. The top blocks are
`country_<nation>`, in the game's nation order (usa, germany, ussr, britain,
japan, china, italy, france, sweden, israel). Each holds `army`,
`helicopters`, `aviation`, `ships` and `boats`. [verified, 2.61.0.12 datamine
and 2.61.0.37 install, 2026-11]

- Each `range` block of a tree is one column of the tree. The ground trees
  have 5 to 7 ranges.
- A unit is a block named by its unit id, with `rank` (the tree rank) and
  optional params: `reqAir` (`""` means no earlier unit is needed), `gift`,
  `event`, `marketplaceItemdefId`, `hideFeature`, `showOnlyWhenBought`,
  `showOnlyWhenAvailableForPurchase`, `isClanVehicle` and `reqFeature`
  (squadron vehicles), `slaveUnit`, `image`.
- A group (folder) is a block without `rank`, for example
  `us_sherman_group`, with `image:t="#ui/unitskin#<group>"` and the unit
  blocks inside. The group takes the rank of its first unit.
- A unit with `slaveUnit` (for example a SAM fire control vehicle) shows the
  slave unit (its launcher) with it. The slave unit also has its own block in
  a premium range, with `showOnlyWhenBought`.
- The units of a rank fill the rows of their column in file order. The order
  is the layout, so a reader that turns the BLK into a hash map loses it. In
  a binary BLK, the block table keeps the children of each block next to each
  other in file order.
- The premium vehicles sit in their own ranges at the end of the tree (two
  ranges for most nations, one for Israel). More than half of the units of
  such a range have `costGold` in `wpcost.blk`, `gift`, `event`,
  `marketplaceItemdefId` or `isClanVehicle`. A few plain units sit in these
  ranges too (for example `germ_panther_II`), and a research range can hold
  one premium unit (`ussr_is_2_1944_321`).
- With this layout the 10 ground trees match the wiki trees of 2026-11 cell
  for cell (columns, rows, folders, the premium side, ranks; Israel starts at
  rank IV). The wiki leaves out 15 units with `showOnlyWhenBought`: event
  copies (`*_event`, `*_race`), the football tanks and a few more. No param
  tells them from the other `showOnlyWhenBought` units that the wiki shows.
- The wiki marks a unit premium when `wpcost.blk` has `costGold`, and squadron
  when `isClanVehicle` is set. Gifts and event prizes without `costGold` have
  no mark.
- The ground role is a `type_*` tag of `unittags.blk` (5a). Its name is the
  key `mainmenu/type_<tag>` of `lang/menu.csv`, for example `Light Tank`. The
  nation name is the key `country_<nation>` of `lang/_common_languages.csv`.
- A unit block in `shop.blk` has no class key. The tree block that holds the
  unit (`army`, `aviation`, `helicopters`, `ships`, `boats`) gives the unit
  type. No unit id is in two trees. The nation block of each unit agrees
  with the `country` of its `wpcost.blk` block. [verified, 2.61.0.44 install,
  2026-11]
- The `unitClass` of `wpcost.blk` is a finer class. Each value occurs in one
  tree only:
  - `army`: `exp_tank` (light and medium tanks), `exp_heavy_tank`,
    `exp_tank_destroyer`, `exp_SPAA`
  - `aviation`: `exp_fighter`, `exp_bomber`, `exp_assault`
  - `helicopters`: `exp_helicopter`
  - `ships`: `exp_cruiser`, `exp_destroyer`
  - `boats`: `exp_gun_boat`, `exp_torpedo_boat`, `exp_torpedo_gun_boat`,
    `exp_submarine_chaser`, `exp_naval_ferry_barge`

  [verified, 2.61.0.44 install, 2026-11]
- Each unit of `shop.blk` has a `wpcost.blk` block. The reverse is not true.
  In the 2.61.0.44 install, 133 of 3474 `wpcost.blk` units are not in
  `shop.blk`:
  - 47 infantry weapons with `unitClass` `exp_human` (`ussr_ak_47`, `m4a1`)
  - killstreak aircraft (`*_killstreak`)
  - test and tutorial units (`*_missile_test`, `*_tutorial`)
  - a few event and old units (`*_event`, `ussr_t_72b3_2017_race`,
    `us_amx_13_75`, `md_460_usa`)

  [verified, 2.61.0.44 install, 2026-11]

## 5d. Unit pictures and tree slot icons

The install keeps the UI pictures in `ui/atlases.vromfs.bin`,
`ui/tex.vromfs.bin` and `ui/images.vromfs.bin`. These three containers are
stored unpacked (packed word `0x80000000`, §1.2 of
[02](02-file-formats.md)), so a reader can read the file table and single
files with byte ranges. [verified, 2.61.0.37 install, 2026-11]

- The tree slot icon of a unit (`#ui/unitskin#<id>`) is
  `ui/atlases.vromfs.bin`, `units/<id>.ddsx`, with lower-case names. There are
  4096 of them (all unit types and groups). All are DXT5 DDSx, 68 x 68 for a
  unit (84 x 68 for some groups), one mip, flags `0x60008011` (Oodle). The
  first byte pair of the Oodle stream is `8C 0C`: decoder type 12, Leviathan.
  `ooz` decodes it. The datamine stores them as PNG
  (`atlases.vromfs.bin_u/units/<id>.png`).
- The large unit picture is `ui/tex.vromfs.bin`, `tanks/<id>.avif` (1273
  ground units), `aircrafts/`, `ships/`, and 5 `groups/<group>.avif`. They are
  512 x 256 AVIF images with a transparent background (groups 990 x 330). A
  browser decodes them as they are. The datamine stores them as PNG.
- `ui/atlases.vromfs.bin`, `gameuiskin/<id>_ico.svg` is the white silhouette
  of the unit (40 x 40 view box), for HUD and lists.
- Event copies of units (`*_event`, `*_race`) and tutorial units have no
  picture of their own in `tex.vromfs.bin`.

## 6. Aircraft flight model data

### 6.1 Where it is

The unit BLK `gamedata/flightmodels/<unit>.blk` names its flight model in the
`fmFile` param, for example `fm/f_5a.blk`. The flight model is
`gamedata/flightmodels/fm/<name>.blk`. Many units share one file: the F-5C
uses `fm/f_5a.blk`. [verified, 2.58]

There are two layouts:

- **Older layout.** `Areas` (wing panels `WingLeftIn` ... in m², `Fuselage`,
  `Stabilizer`, `Keel`), `Wingspan`, `Mass.WingCritOverload` (`[neg, pos]` in
  N), and `Aerodynamics` with `lineClCoeff` (lift slope per degree),
  `OswaldsEfficiencyNumber`, Mach multiplier sets 1 to 7, and polars
  `NoFlaps` / `FullFlaps` (`Cl0`, `alphaCritHigh`, `ClCritHigh`, `CdMin`).
- **Newer layout.** `Aerodynamics.WingPlane` holds `Span`, `Areas`,
  `FlapsPolar0` / `FlapsPolar1` (the same polar keys) and
  `Strength { CritOverload [neg, pos] N, VNE, MNE }`. `FuselagePlane`,
  `HorStabPlane` and `VerStabPlane` have their own polars.
  [verified, 2.58]

Engine data is in `EngineType0.Main`. The count of `Engine<N>` blocks gives the
engine count.

- `Type` (`Jet` for jets), `Thrust`, `AfterburnerBoost`.
- `ThrustMax` table: `Altitude_i` (m), `Velocity_j` (km/h, `VelocityType`
  `TAS`), `ThrustMaxCoeff_i_j` (dry) and `ThrAftMaxCoeff_i_j` (afterburner).
- `Mode0` ... `Mode5`: throttle position to `ThrustMult`. `Mode5` is
  `Throttle` 1.1 (afterburner).

`Passport` holds hangar-style performance: `Alt.maxSpeedWep` `[[alt_m, km/h]]`,
`Alt.minTurnTimeWep` `[alt_m, s]`, `IAS.maxRollRateLeft` `[[ias_kmh, deg/s]]`.
[verified, 2.58]

### 6.2 Template values for modern jets

For many jets the `Main.Thrust` and `Passport` values in the client files are
a template, not the aircraft's real performance:

- `EngineType0.Main.Thrust` is `2200` in 71 of 371 jet flight models and
  `2600` in 91 of them, for example the F-5C, F-16A, F-15A and MiG-29 9-12.
  The real F-16A engine gives about 6,500 kgf dry.
- The F-16A and F-15A `Passport` blocks are copies of the F-5 values
  (`maxSpeedWep` starts `[0, 1150.09]`).
- The live `aces.vromfs.bin` and the newer
  `cache/binary.<version>/aces.vromfs.bin` hold the same values.

The real dry thrust is in `EngineType0.Main.ThrustMax.ThrustMax0` (kgf for
each engine, static, sea level). All 371 jet flight models have it. It
matches the real engines: F-16A 6490, Su-27 7680, F-104G 4490, J-7E 4100.
`ThrustMaxCoeff_i_j` scales it by altitude and TAS. [verified, 2.58]

The client calculates the jet thrust as follows. [read, Linux client 2.58]

```
dry  = ThrustMax0 × 9.81 × ThrustMaxCoeff(alt, TAS)        (N, bilinear)
mult = ThrustMult(rpm / RPMMax)                            (Mode table)
ab   = AfterburnerBoost × ThrAftMaxCoeff(alt, TAS)         (bilinear)
thrust = dry × mult × (ab if the afterburner is on) × engine count
```

- The `Mode<N>` table maps `Throttle` to a target `RPM` fraction, and the RPM
  fraction to `ThrustMult`. The table key is the shaft speed as a fraction of
  `RPMMax` (the loader stores `RPMMax × π/30`), not the throttle. The usual
  jet table gives `ThrustMult` 1.0 at throttle 1.0 (RPM 0.99) and the `Mode5`
  value at throttle 1.1 (RPM 1.0). [read; the throttle-to-RPM step is a guess]
- The two tables use the same `Altitude_i` (m) and `Velocity_j` (km/h TAS)
  grid. The F-16A static values are 6490 kgf dry and 6490 × 1.26 × 1.1 =
  8995 kgf with the afterburner. `ThrAftMaxCoeff` rises with speed (1.55 at
  1,000 km/h at sea level, up to 4.05 at 12 km), so the static ratio is low
  but the ratio in flight is high.
- The modifications `hp_105_jet` (`thrustMult` 0.945) and
  `new_compressor_jet` (0.96) in `char.vromfs.bin/config/modifications.blk`
  scale `ThrustMax0` as `× (1 + (thrustMult − 1) × k)`. A stock jet is
  probably about 9% weaker than a jet with all modifications. [read; when
  k is 1 is a guess]

The wing polar values (`lineClCoeff`, `ClCritHigh`, `CdMin`, wing areas,
`CritOverload`) differ per jet and look real. [verified, 2.58 and 2.59]

`gamedata/flightmodels/performance/<unit>.blk` (663 files) gives `altSpecs`
per 1,000 m (`maxSpeed`, `optSpeed`, `maxClimb`) for props and early jets
only. [verified, 2.58]

For real performance, use the 8111 API in a test drive (see
[04](04-localhost-8111-api.md)), or fit from replay tracks.

### 6.2a How the client uses a polar

Each lifting surface (`WingPlane` `FlapsPolar0/1`, `FuselagePlane.Polar`,
`HorStabPlane.Polar`, `VerStabPlane.Polar`) is one polar. Angles are in
degrees. [read, Linux client 2.58]

**Flaps.** The client blends `FlapsPolar0` and `FlapsPolar1` by the flap
position: a linear blend for each key, clamped between the two values.

**Mach.** For `MachFactor` 3, each of the seven blocks `<N>` gives a
multiplier m(M):

- below `MachCrit<N>`: the base value (1; 0 for block 6)
- from `MachCrit<N>` to `MachMax<N>`: a cubic with f(MachCrit) = base,
  f′(MachCrit) = 0, f(MachMax) = `MultMachMax<N>`, f′(MachMax) =
  `MultLineCoeff<N>` (the loader solves the 4×4 system)
- above `MachMax<N>`: `MultMachMax + (M − MachMax) × MultLineCoeff`, limited
  by `MultLimit` (a maximum if the slope is positive or zero, a minimum if it
  is negative)

| Block | Scales |
|---|---|
| 1 | `CdMin` |
| 2 | `lineClCoeff` (with `CombinedCl`: × (m1 + 1 − m2) instead of × m2) |
| 3 | `ClCritHigh` and `ClCritLow`: Cl = m3 × (ClCrit − Cl0′) + Cl0 |
| 4 | `alphaCritHigh` and `alphaCritLow` |
| 5 | the induced factor k = 1 / (π × e × span² / area) |
| 6 | an extra term, 0 below `MachCrit6` [use not known] |
| 7 | `Cl0` (Cl0′ = Cl0 × m7) |

The client computes the cubic in float32. It builds the 4×4 matrix
[0, 0, 1, 1; 1, 1, c, mx; 2c, 2mx, c², mx²; 3c², 3mx², c³, mx³] (c =
`MachCrit`, mx = `MachMax`, all float32, c³ in double and rounded once),
inverts it by cofactors in double, and rounds the inverse to float32. The
coefficients are float32 of a dot product with (slope, base, `MultMachMax`),
and the cubic is evaluated in Horner form in float32. The coefficients are
large, so the rounding shows in the result. A singular matrix gives the
cubic 0·M³ + 0·M² + 0·M + base. [verified by emulation of the client code,
2.58]

A wing polar with another `MachFactor` value uses the polar with no Mach
change. A propeller blade polar is different, see 6.2b.

**Lift.** With s = `lineClCoeff` (per degree):

- From α1L to α1H: Cl = Cl0 + s·α.
- α1H = 2 × (ClCritHigh − Cl0) / s − alphaCritHigh. α1L is the same on the
  low side. If α1H < α1L, the two are set to their mean.
- From α1H to `alphaCritHigh`: a parabola, Cl = ClCritHigh − a·(αcrit − α)²,
  with a = (ClCritHigh − Cl0 − s·α1H) / (αcrit − α1H)². It reaches
  `ClCritHigh` at `alphaCritHigh` with zero slope.
- Past the critical angle: a parabola of width `AfterCritParabAngle` down
  to `ClAfterCritHigh × sin(α × π/80)`. It uses `AfterCritDeclineCoeff`,
  `AfterCritMaxDistanceAngle` (at least 40°) and a cosine to 180°.

**Drag.** Cd = CdMin + k × (Cl0 + s·α)². The linear lift is used, not the
stalled lift. Past the critical angle on each side, the client adds
`CxAfterCoeff × (α − αcrit)`. Cd is limited to
`|sin α| × ClCritHigh + 0.15`.

**Instructor limits (data only, rule not read).** The flight model has an
`Instructor` block with `critMult` [2 values], `overloadMult` [4 values],
`overloadTimeRange` and `limitOverload`. The loader stores them at struct
offsets +0xec, +0xf8 and +0x10c. Some unit files (84 in the 2026-10 datamine,
most of them late jets) also have `instructorCritMult` and
`instructorOverloadMult` at the top level, for example [0.8, 0.8] and
[0.6, 0.67, 0.85, 0.92]. These are smaller than the flight model's own
values (often [0.86, 0.86] and [0.85, 0.92, 0.85, 0.92]). A unit value is
probably an override of the flight model value.

A guess, not checked in the game: the instructor G limit is
`overloadMult[1]` × the wing strength G, and the wing strength G is
2 × `CritOverload[1]` / (m·g). For the F-16A at half fuel this gives
0.67 × 14.0 = 9.4 G, near the real F-16 limit of 9 G. The role of the other
values is not known.

**Wing strength per sweep.** A swing wing (`WingPlaneSweep<N>`) has its own
`Strength` block (`CritOverload`, `VNE`, `MNE`) for each sweep position. The
forward position has the lowest limits.

### 6.2b Piston engines and propellers

The rules below were read in the Linux client 2.58 and checked by emulation
of the client functions: 560 propellers and about 690 engines give the same
values. Items marked [guess] are not from the client code.

**Layouts.** A flight model holds its piston engines in one of three forms:

- Type layout: `Transmission<n>` links `Engine<i>.Type` to an `EngineType<k>`
  block and `Propeller<j>.Type` to a `PropellerType<k>` block.
- Inline layout: `Engine<n>` and `Propeller<n>` hold the blocks themselves
  (the engine stub has no `Type` key, and `Propeller<n>.Geometry` has
  `Radius`).
- Old layout: `Engine<n>.Propellor` holds the propeller, with
  `AdvancedPropRadius`, `PropPhi_i` (blade pitch), `PropWidth_i`, `Diameter`,
  `PhiMin`/`PhiMax` and `Reductor`. Each engine has its own transmission.
  The old loader reads the polar with the same function as the new one.
  `ShaftRPMMin`/`ShaftRPMMax` default to the `Propellor` keys
  `GovernorMinParam`/`GovernorMaxParam`, and `RPMAfterburner` defaults to
  `RPMMax`.

Some `Main`, `Compressor` and blade keys are lists in a few files. The first
value is probably the one that the client uses. [guess]

**Supercharger (`Compressor.Type` 1 and 2).** The inlet pressure is
p_in = (p + 0.5 × `SpeedManifoldMultiplier` × ρ × V²) / 101325. The client
picks the best stage from the `Altitude<i>`, `Power<i>`,
`AltitudeConstRPM<i>`, `PowerConstRPM<i>`, `Ceiling<i>` and
`PowerAtCeiling<i>` keys. Below a stage's rated altitude the power factor
is ((1 − p_in) / (1 − p_stage)) × (P − g) + g. When p_in goes above the
stage pressure (ram air at a very high speed), the divisor goes near zero
and the factor becomes very large: the Spitfire IX gives a factor of 276 at
p_in 1.3. This only occurs past the speed limit.

**Turbocharger (`Compressor.Type` 3).** In steady state the turbo speed is
n = min((nmax / x) × boost, nmax), with nmax =
`TurboChargerRPMMaxAllowed`, boost the manifold pressure that the throttle
asks for, and x the manifold pressure without the turbo (p_in × the
compressor RPM term × `ATA` / (k × `Altitude0`)). The meaning of k is not
known. The loader keeps `TurboChargerRPMMin`,
`TurboChargerRPMMaxAllowed`, `TurboChargerRPMMax` (rad/s) and
1 / `TurboChargerTimeConst`.

**Governor.** The engine runs at `GovernorMaxParam` (WEP:
`GovernorAfterburnerParam`). The prop turns at engine ω × the reductor. The
governor sets the blade pitch, between `PitchMin` and `PitchMax`, so that
the prop torque × ω equals the engine power. At a pitch stop the RPM moves
until the two balance. [the pitch-stop rule is a guess]

**Blade element.** The client cuts each blade into four elements at
r = (0.35 + 0.2i) × R, with width `BladeWidth<i>` × R and twist
`BladePitch<i>` (degrees). For each element:

```
tang = r × ω            W² = tang² + va²        phi = atan2(va, tang)
aoa  = pitch + twist − phi                      (degrees for the polar)
f    = width × 0.2R² × W² × ρ/2
T   += Cl·f·ml × tang/W − Cd·f·md × va/W
Q   += r × (Cd·f·md × tang/W + Cl·f·ml × va/W)
```

T and Q are × `NumBlades`. va = V + w/2, with the wake speed w from
momentum: w = √(2T / (ρA) + V²) − V, limited to ±150 m/s, A = π(D/2)².
A wake swirl s = Q / (0.5 × |V + w/2| × ρA × (D/2)²), limited to 0–20,
lowers the blade speed by 0.25 × s. The steady state is a fixed point. A
relaxation of 0.5 for 60 steps converges.

**Blade polar.** A blade polar takes its missing keys from defaults:
`lineClCoeff` 0.075, `Cl0` 0.4, `ClCritHigh` 1.4, `ClCritLow` −0.9,
`alphaCritHigh` 17, `alphaCritLow` −17, `CdMin` 0.012, `MachFactor` 2,
`CombinedCl` true. The aspect ratio for k is
`OswaldsEfficiencyNumber` / (0.2 × Σ width), or 55.5 when the key is
missing. A missing blade Mach key reads as 0, not as the wing default.

The blade Mach number is W / a. By `MachFactor`:

- 1: f = max(|1 − min(M, 0.9)²|^0.3, 0.2). Cd × 1/f, Cl × √(1/f).
- 2: the same, with no 0.9 limit. The blade also uses fixed stall corners
  from a default polar at Mach 0: α1H 9.6667, α1L −17.6667, kh 0.0051136,
  kl −0.0562501.
- 3: the seven Mach blocks of 6.2a.

**Check.** With these rules, the WEP top speed and climb from
`performance/<unit>.blk` `altSpecs` agree at 233 points: top speed median
−0.1% (10th to 90th percentile −3.8% to +8.2%), climb median +0.6%
(−13.7% to +23.7%). The airframe drag model adds part of this error.
[verified, 2.58]

### 6.3 What replay tracks show

Aircraft positions in replays sample at about 4 Hz (about 250 ms). A local
quadratic fit over ±0.8 s gives usable velocity and acceleration. In TSS
realistic and simulator air duels (jets, under about 3 km altitude) the load
factor normal to the flight path has a median of about 4 G and a 97th
percentile of about 10 G. The distribution does not change with a wider fit
window (±1.75 s), so the high values are real pulls, not noise. Top jets
(F-15A, F-16A) show turn rates of 26 to 28 deg/s at the 90th percentile.
[verified, 2026-10 data]

**Angle of attack and gun aim.** The angle between the nose and the flight
path, measured in the lift plane, grows with the load factor and stops at a
limit. In about 700 TSS duels (props and jets together) it stops near 12–14°.
Jets fly up to about 25° at low speed. The angle per g falls fast with speed:
for the F-15A it is about 10.7°/g at 50–75 m/s, 2.9°/g at 125–150 m/s and
0.55°/g at 250 m/s. A prop at high speed can fly a little nose-low, from its
wing incidence.

The guns fire along the nose, not along the flight path. At 1,381 gun hits in
those duels, the lead error of the nose had a median of 1.4–3.3° (by speed
band), and the lead error of the flight path had a median of 4–9°. At the
hits, the shooters flew a median 9.5° angle of attack at only 1.5 g: most gun
hits come from slow jets at high angle of attack. A model that aims along the
flight path misses most real gun solutions. [verified, 2026-10 data]

**Load factor at low speed.** F-15A and F-15J tracks pull a lift load of 1.43 g
at 40–50 m/s, 1.78 g at 50–60 m/s and 2.21 g at 60–70 m/s (97th
percentile). The path turns at most about 23–28°/s at every speed from 40 to
130 m/s. [verified, 2026-10 data]

---

### `MaxFuelMass0` includes the drop tanks

`Mass.MaxFuelMass0` can include drop tanks. On the EF-2000 it is 7110 kg, the
sum of all ten `Parts.tank<n>_capacity` values. Tanks 8 to 10 (820 kg each) are
the drop tanks, so the internal fuel is 4650 kg. Subtract the drop tanks before
you use it as internal fuel. [verified in the datamine for the EF-2000,
2026-12]

## 7. Ground mobility, crew skills and spawn cost inputs

From the datamine, 2026-11. The key names are checked. The runtime use is
checked only where this section says so.

### 7.1 Speed and terrain

- Unit file `VehiclePhys`: `engine.horsePowers`, `engine.maxRPM`, and
  `mechanics.gearRatios.ratio[]` (negative is reverse, 0 is neutral),
  `mainGearRatio`, `sideGearRatio`, `driveGearRadius` (m).
- The top-level `maxFwdSpeed` and `maxRevSpeed` are 75 and 10 on almost every
  tank. They are not the player speeds.
- The gear speed in m/s is `maxRPM / 60 * 2 * pi * driveGearRadius /
  (|ratio| * mainGearRatio * sideGearRatio)`. The highest forward and reverse
  values fit known vehicles. **Not tested in game.**
- `config/physmat.blkx` `InteractPropsList.tankTrack` and `.wheel` give each
  surface `fk` (grip multiplier) and `rollingFrictionK`. Track / wheel
  examples: soil 1.0, 0.055 / 1.0, 0.045; road 0.9, 0.05 / 1.0, 0.0166; ice
  0.1, 0.045 / 0.15, 0.02.

### 7.2 Reload, turret and crew data

- The best cannon reload is `1 / shotFreq`. `shotFreq` on the unit's weapon
  entry overrides the weapon file. It equals `wpcost.reloadTime_cannon` on 996
  ground units; the units that differ are missile vehicles.
- An autoloader has `autoLoader: true` or `wpcost.primaryWeaponAutoLoader`. The
  game text says that the loader skill does not change its reload rate. In the
  2.61.0.12 datamine, 175 tank files set `autoLoader: true` on a
  `commonWeapons.Weapon` entry. `primaryWeaponAutoLoader` is true on 164 of
  them and on no other unit, so the weapon entry is the full list.
- `char.vromfs.bin` `config/rank.blkx` `crew_parameters.tank_crew` gives each
  value at the lowest and the highest skill:
  - loader `loadingTimeMult` 1.3 to 1.0
  - gunner `targetingSpeedYawMult` and `targetingSpeedPitchMult` 0.7 to 1.0
  - driver `gearChangeTime` 1.0 to 0.1 s, `brakesTau` 0.1 to 0.05
  - driver `maxForwardSpeed` and `maxBackSpeed` 1.0 to 1.0 (the skill does not
    raise top speed)
  - all crew `visionSpottingDistanceMultiplier` 0.45 to 1.0
- `config/crew_skills.blkx` holds the level costs and, in `crew_skills_calc`,
  a `pow_coef` per skill. The shape of the curve from level to value is not
  known.
- The unit file also holds the turret and gun rates (`speedYaw`, `speedPitch`,
  section 4.1) and `gunStabilizer`. The formulas that use the reload,
  stabilizer and skill fields are not traced in the client.
- Magazine guns: the weapon file has `bulletsCartridge` (shots of one barrel
  per magazine) and `reloadTime` (the magazine reload, s). The unit's weapon
  entry can override `reloadTime` (for example 4.0 s on the ZSU-23-4). The
  40 mm M2 has `shotFreq` 2.0, `bulletsCartridge` 8 and `reloadTime` 0.5.
- A gun with many barrels has one `commonWeapons.Weapon` entry per barrel, with
  the same `trigger` and `blk`. Each barrel fires at its own `shotFreq`.
  `timeOffset` on an entry staggers that barrel (0.125 s on the second M42
  barrel, 0.035 s on two of the four ZSU-23-4 barrels). An entry with no
  `timeOffset` fires with the first barrel. The rounds of the gun are the sum
  of the entries' `bullets` (Gepard 2 x 340 = 680, Pantsir S1 / SM-SV
  4 x 351 = 1404).
- Belts of a belt-fed gun: each top-level group of the weapon file that holds a
  `bullet` list is one belt; the list order is the belt order, repeated (for
  example `35mm_kda_HE`: HEI-T, HEI-T, HEI-T, API-T). The top-level `bullet`
  list is the stock belt. A group can carry its own `bulletsCartridge` below
  the gun's: `35mm_kda_APDS` 20 against the gun's 320 (Gepard),
  `25mm_kba_APDS` 15 against 150. On the Gepard the entry's 340 = 320 + 20, and
  the stowage matches it: `ammo_body_dm` 640 and `ammo_turret_dm` 40 rounds.
  `changeBulletTypeReloadTime` (1.0 s on the 35 mm KDA) is on some weapon
  files; what it times is not traced.
- Rearm: `gameparams.blkx` sets `tankRearmOnCaptureZone` true in every mode
  block and `tankRearmOnField` true only in the first block (false in the
  other two). Per-round rearm time by calibre is `rearmBulletTimeByCaliber`
  in `gameplay.blkx` (0.2 s for 30 and 35 mm).
- A guided round has a `rocket` block with `guidance`, `guidanceType`,
  `operated` or `operatedDist`. Unguided rockets have none of these keys.
- Parts that stop a gun, on the weapon entry: `barrelDP` (the barrel),
  `breechDP` (the breech), and in its `turret` block `gunnerDm`, `loaderDm`,
  `horDriveDm` and `verDriveDm`. A drive key can be one part or a list of
  parts (the ZSU-23-4 lists the drive, the hydraulics and the fire control
  parts). `brokenBarrelAllowShoot: true` on an entry lets the gun fire with a
  broken barrel. The effect of a part list on a drive is not traced.
- `turret.secondGunnerDm` (often `commander_dm`) names a second crew part on
  about 400 main guns. It is the best match for a commander who can fire the
  main gun. This is not traced in the client.
- Crew seat change, read and not traced: the unit's `tank_crew.<member>` block
  has `substitute`, the members that can take the seat, and `tank_crew` has
  `changeTimeMult` (1.0 on the files read). `aces.vromfs.bin`
  `config/gameparams.blkx` has `gunnerChangeTime` 3.0 and
  `common.waitReloadingWhileChangeCrewman` 4.0. `rank.blkx`
  `crew_parameters.tank_crew.<role>.changeTimeMultiplier` is 1.3 to 0.8 on each
  role. A guess at the time is 3.0 x `changeTimeMult` x 0.8 = 2.4 s with the
  best crew.

### 7.3 Spawn point cost inputs

- `config/warpoints.blkx` `respawn_points` has `base_respawn_points_coef` 450,
  `TankHistorical.respawn_cost_mul_by_exp_class` (`exp_tank` 0.34,
  `exp_heavy_tank` 0.36, `exp_tank_destroyer` 0.30, `exp_SPAA` 0.25),
  `br_diff_mul_Tank` 0.33, `max_br_diff` 1.0 and `spawn_pow` 1.0. Rounds add
  `spawnCostMul` in `wpcost.blk`. The final formula is in native code and is
  **not known**.
