# 03 — War Thunder replays (`.wrpl`) and replay tooling

> Initial research: wrpl-inspector by maxsupermanhd (flexcoral), 2025-09-23. https://github.com/maxsupermanhd/wrpl-inspector
> Contributors: WrplReplayParser by LivingTheDagor; wt_sensor by the Warthunder-Open-Source-Foundation.

This page documents the War Thunder replay file format (`.wrpl`) and the tools
that read it. It uses real field names, byte offsets, and packet types from the
source code of two projects:

- `WrplReplayParser` — a C++ parser with Python bindings.
- `wrpl-inspector` — a Go library and GUI.

For the Dagor `BLK` (DataBlock) and `VROMFs` container formats that the header,
settings, and results sections use, see
[02-file-formats.md](02-file-formats.md).

---

## 1. The `.wrpl` container

### 1.1 File identity and versions

A `.wrpl` file starts with two `uint32` values:

- `header` at offset 0. Its value is `0x1000ACE5`. On disk the first four bytes
  are `E5 AC 00 10` (little-endian). Every parser checks these four bytes. Do
  not confuse it with the next field.
- `magic` at offset 4. This is the format version, and it changes each major
  game version. The newest value is
  `0x00018C37` (game 2.63, current at 2026-12). Game 2.61 has `0x00018C2D`, game
  2.59 has `0x00018C1C`, and the value before it was `0x00018C0B`.
  `WrplReplayParser` calls it `CURR_MAGIC`. Dev-server values seen:
  `0x00018C0A` and `0x00018C28`.

The C++ and Go parsers check `magic == CURR_MAGIC` and reject an unknown
version.

Server replay parts downloaded in 2026-10 (game 2.59) have `magic`
`0x00018C1C` (`1C 8C 01 00` on disk). See 2.1 for the compression change that
came with it. [verified, 2026-10]

Version history: `0x00018C0B` (zlib stream), `0x00018C1C` (game 2.59, zstd
stream), `0x00018C28` (dev server, 2026-10), `0x00018C2D` (game 2.61),
`0x00018C37` (game 2.63). The layout changes between them:

- 2.59 to 2.61: a ground vehicle sync has one extra bit after the drive bytes
  (see 2.4a), the store projectile types in an ECS creation have a tail of 16
  bytes, not 15, and the ECS has a new component `active_protection_system`.
- 2.61 to 2.63: new optional fields in the aircraft record and in the
  target-designation record (see 2.4), a new field in `EventSpawnBulletNetMsg`,
  one more bit in the reflection variable 6:6, two new reflection variables,
  and one new 0xD039 class (see 2.4b). The ECS creations (`0x24`/`0x25`) have
  the same layout in both versions.

A parser built for one version cannot read the syncs of the next one.
[verified, 2026-12, on replays of all three versions]

### 1.2 The fixed header (1234 bytes)

Every `.wrpl` file, finished or live, starts with a packed C struct of exactly
1234 bytes. `WrplReplayParser`'s `ReplayHeader` (in `ReplayStructs.h`) is the
authority. The struct uses `#pragma pack(push, 1)`, so there is no padding.
`static_assert(sizeof(ReplayHeader) == 1234)` fixes the size.

| Offset | Type | Field | Meaning |
|---|---|---|---|
| 0 | `uint32` | `header` | File identifier `0x1000ACE5`. |
| 4 | `uint32` | `magic` | Format version (`0x00018C37` game 2.63; `0x00018C2D` game 2.61; `0x00018C1C` game 2.59; `0x00018C0B` before it). |
| 8 | `char[128]` | `level_path` | Level asset path, for example `levels/avg_guadalcanal.bin`. NUL-terminated. |
| 136 | `char[260]` | `mission_file` | Mission `.blk` path. |
| 396 | `char[128]` | `mission_name` | Mission or game-mode name. |
| 524 | `char[128]` | `environment` | Environment name. |
| 652 | `char[32]` | `weather` | Weather name. `offsetof(weather) == 0x28C` is asserted. |
| 684 | `uint32` | `footer_blk_offset` | Byte offset of the results/footer BLK. It is 0 when the file has no results block. |
| 688 | `uint64` | `difficulty_part_1` | Difficulty settings, part 1. See the bit table below. |
| 696 | `uint64` | `difficulty_part_2` | Difficulty settings, part 2. |
| 704 | `char[20]` | `unk0` | Unused, always zero. The recorder does not write it and the 2.63 reader does not use it. |
| 724 | `uint32` | `SessionType` | Unused, always zero (name from an old parser). |
| 728 | `uint32` | `player_count` | Player count. |
| 732 | `uint64` | `session_id` | Match identifier. Every part of one match shares it. |
| 740 | `uint16` | `replay_part_number` | Ordinal of this file in a server replay part sequence. The client writes a `uint16`. Byte 741 (the old `unk1`) is its high byte. |
| 742 | `uint16` | `segmentLengthSec` | Server segment length in seconds. |
| 744 | `uint32` | `skiesInitialRandomSeed` | Sky random seed. |
| 748 | `uint32` | `settings_blk_size` | Size in bytes of the settings BLK after the header. The client writes a `uint32`, and its loader tests the `int32` for `> 0`. |
| 752 | `char[23]` | `unk3` | Unused. Always zero. |
| 775 | `int32` | `maxRespawns` | Respawn limit of the mission. `-1` is no limit. Values seen: 1, -1, 4, 0, 3. |
| 779 | `bool` | `isWorldWar` | World War mode flag. |
| 780 | `char[128]` | `location_name` | Localized location name. |
| 908 | `uint32` | `start_time` | Start time of this file, Unix seconds. In a server replay each part has its own value (parts 0, 2 and 4 are about 0, 92 and 182 s). Part 0 has the match start. [verified, 2026-12, 13 battles] |
| 912 | `uint32` | `time_limit` | Match time limit, seconds. |
| 916 | `uint32` | `score_limit` | Match score limit. |
| 920 | `uint32` | `killLimit` | Match kill limit. |
| 924 | `uint32` | `gameType` | Game type. |
| 928 | `uint32` | `restoreType` | Restore type. |
| 932 | `int32` | `playerNo` | Index of the player who recorded the file. A server replay uses the sentinel `0x80000000`. |
| 936 | `uint32` | `unk4` | Unused, always zero. |
| 940 | `uint32` | `numAttempts` | Attempt count. |
| 944 | `uint32` | `maxAttempts` | Maximum attempts. |
| 948 | `bool` | `isAttempts` | Attempts flag. |
| 949 | `bool` | `isLimitedAmmo` | Limited-ammo flag. |
| 950 | `bool` | `isLimitedFuel` | Limited-fuel flag. |
| 951 | `bool` | `isMultiplayer` | 1 when the match was an online session. See below. |
| 952 | `char[12]` | `unk5` | Unused. Always zero. |
| 964 | `uint32` | `gameMode` | Game mode. |
| 968 | `char[128]` | `chapterName` | Chapter name. |
| 1096 | `char[128]` | `battle_kill_streak` | Battle kill-streak string. |
| 1224 | `uint16` | `snapshotPeriodSec` | Snapshot period in seconds. 0 in server replays. |
| 1226 | `uint64` | `gameVersion` | Game version a.b.c.d, 16 bits each, a in the top bits (`0x0002003D00000021` = 2.61.0.33). |

`wrpl-inspector`'s Go `WRPLHeader` struct maps the same layout with different
field names (for example `Raw_Level`, `Raw_LevelSettings`, `ResultsBlkOffset`,
`SettingsBLKSize`, `StartTime`).

**Difficulty bits (offset 688, 16 bytes).** Bit n is bit n mod 8 of byte
n / 8. Fields are listed from bit 0. The width is 1 bit when no number is
given. [layout from another parser. Verified in 561 server replays, 2026-12:
bits 117 to 127 are always 0, and the fields `setDifficulty` to
`torqueAndGyro` and `noRespawns` have the values that the mode needs. The
other fields are probable]

| Byte | Fields |
|---|---|
| 0 | `setDifficulty` 2, `baseDifficulty` 2, `baseDifficultyPreset` 2, `engineControl` 2 |
| 1 | `realGunnery` 2, `realDamageModels`, `stallsAndSpins`, `redOuts`, `mortalPilots`, `manualTrimming`, `torqueAndGyro` |
| 2 | `limitedBombsMissiles`, `sensor` 2, `seeker` 2, `radarAssist`, `radar` 2 |
| 3 | `rwr` 2, `noArcadeBoost` 2, `limitViews` 2, `airplaneLimitViews` 2 |
| 4 | `droneLimitViews` 2, `tankLimitViews` 2, `shipLimitViews` 2, `humanLimitViews` 2 |
| 5 | `hudAimPrediction`, `hudMarkers` 3, `hudMarkerArrows`, `hudAircraftMarkersMaxDist` 2, `hudIndicators` |
| 6 | `hudShowTankDistance`, `hudTankRangefinder` 2, `hudMapAircraftMarkers` 2, `hudMapGroundMarkers` 2, `hudMapProjectileMarkers` |
| 7 | `hudMarkersBlink`, `hudShowAttentionMarkForAircraft`, `hudRadar`, `hudDamageModel` 2, `hudDamageIndicator`, `hudLargeAwardMessages`, `hudWarnings` |
| 8 | `flutter`, `respDifficulty` 2, `noRespawns`, `aircraftHelpers`, `collectiveDetection`, `serverSideCollectiveDetectionUseWhiteList`, `forceAircraftVisibleOnMap` |
| 9 | `detectTanksFromCamPos`, `allowControlHelpers` 2, `forceInstructor`, `distDetection` 2, `playerTurretDeviation` 2 |
| 10 | `hudOutline`, `ctaCaptureMul` 2, `damageModel` 2, `hudSpawnShotMarkers`, `hudShowEnemyDamageLog`, `bombAssaultFuseTimeOverride` |
| 11 | `noviceDM`, `crewHealingOnlyOnCaptureZone`, `showBombSight`, `showRadarGunSight`, `visibleNotTraceableIndicators`, `checkTreesForIndicators`, `drawShipBulletFallIndicator`, `showShipBulletTimer` |
| 12 | `ignoreReplenishment`, `aircraftFriendlyFireForBanOnly`, `enableLeaveKills`, `enableCrashKills`, `airToAirMissileDetection`, `missileEvasionMessage`, `rocketSpotting`, `nightVisionInTPS` |
| 13 | `hudDetectAlly`, `keepDeadTankOnMap`, `keepDeadShipOnMap`, `hudSendSquare`, `shipSupportPlanes`, `lightDM`, `checkActivityByPlayerDamage`, `shipGunsRearm` |
| 14 | `opticalAgmArcadeControl`, `independentRestock`, `submarineNoise`, `showCompartmentHpIndicator`, `allowWebUi` |

- `setDifficulty` and `baseDifficulty` are 0 in arcade, 1 in realistic and 2 in
  simulator battles. [verified, 2026-12, 11 air simulator battles of 2.63]
- `engineControl` is 0 in arcade, 1 in random realistic and 2 in squadron and
  simulator battles. `noRespawns` is 1 only in squadron battles. It is 0 also in the
  air missions with `_norespawn` in the name.

**The game's own names for the header fields.** The client gives the header
to its scripts as a table with these keys, in header order: `version` (4),
`scene` (8), `missionFile`, `missionName`, `environment`, `weather`,
`customDifficulty` (688, the two `uint64` as one 16-byte value),
`numPlayers` (728), `sessionId` (732, formatted as hex), `segmentLengthSec`,
`skiesInitialRandomSeed`, `isWorldWar`, `locName` (780), `startTime`,
`timeLimit`, `scoreLimit`, `killLimit`, `gameType`, `restoreType`,
`playerNo`, `numAttempts`, `maxAttempts`, `isAttempts`, `isLimitedAmmo`,
`isLimitedFuel`, `gameMode`, `chapterName`, `nameKillStreaks` (1096),
`snapshotPeriodSec` and `gameVersion`. The table has no key for the part
number, the settings size, `maxRespawns` or byte 951. [verified, Linux
client 2.59, static analysis]

**How the client fills the header.** The client replay recorder
(`ReplayRecorder::startRecord`) copies the mission globals into the header.
Then it writes the 1234 bytes, the settings BLK, and puts the BLK size at
offset 748. The replay player copies the same fields back into the mission
globals. [verified, Linux client 2.59, static analysis]

- `maxRespawns` (775) is the global that the script function
  `missionGetMaxRespawns` and the respawn-screen checks read.
- `isMultiplayer` (951) comes from a function that returns 1 when an online
  session exists. During playback it returns the stored byte. When
  `numPlayers` is 0, the player uses 32 players if the byte is 1, and 1
  player if it is 0.
- `isAttempts` (948) is set to `restoreType == 0`.
- The recorder does not write offsets 704–723 (`unk0`), the `uint32` at 724
  (`SessionType`), 752–774, 936 (`unk4`) or 952–963. They were zero in all
  792 server parts of 68 matches, and in 1,537 more parts of 112 battles of
  2.61 and 2.63 [verified, 2027-01]. The other new fields were also checked on
  these files: byte 741 was 0 in all of them, the largest part number was 27,
  the `uint32` at 748 agreed with the `uint16` in all of them, and byte 951
  was 1 in all of them. [verified, 2026-10]

**Server-replay detection uses two different methods.** `wrpl-inspector` tests
the byte at offset 742 for `0x5A` (`isServer`). `WrplReplayParser` tests
`playerNo == 0x80000000` instead. A server replay has no local player. Offset
742 is `segmentLengthSec`, so the `0x5A` test only checks for the 90-second
server segment.

**A client replay carries the match's real session ID.** A `.wrpl` that the
game client saves in its `Replays` folder has the same `session_id` at offset
732 as the server-side record of that match. Checked on squadron battles: the
hex value matched the match ID of the server data. The client can split one match into
several files, and each file has the same `session_id`. Read it as a
little-endian `uint64`, then format it as hex. To read only this ID, you do not
need to decompress the file. [verified, 2026-10] To download the server
replay of the same match with this ID, see
[10-sre-tss-info.md](10-sre-tss-info.md) section 7a.

### 1.3 Section layout

The header defines the position of every later section:

```
[0, 1234)                                   ReplayHeader (fixed)
[1234, 1234 + settings_blk_size)            settings BLK  (optional)
[zlib_offs, footer_blk_offset or EOF)       packet stream (zstd from 2.59 on, zlib before)
[footer_blk_offset, EOF)                     results/footer BLK (optional)
```

`WrplReplayParser` computes:

- `zlib_offs = sizeof(ReplayHeader) + settings_blk_size` (that is `1234 +
  settings_blk_size`).
- `zlib_size = footer_blk_offset - zlib_offs` when `footer_blk_offset` is set.
- `zlib_size = file_size - zlib_offs` when `footer_blk_offset == 0` (no results
  block; the stream runs to the end of the file).

### 1.4 The datablock parts (settings and footer)

Two sections are Dagor `BLK` (DataBlock) blobs. See
[02-file-formats.md](02-file-formats.md) for the BLK format.

- **Settings BLK.** It sits right after the header, and its length is
  `settings_blk_size`. It holds the mission and match settings. `WrplReplayParser`
  loads it into `header_blk` with `DataBlock::loadFromStream`. `wrpl-inspector`
  reads `SettingsBLKSize` bytes into `Settings`.
- **Footer / results BLK.** It exists only when `footer_blk_offset != 0` — that
  is, only after the game finalizes the match. It holds the post-match results
  (players, scores, awards). `WrplReplayParser` loads it into `footer_blk`.
  `wrpl-inspector` seeks to `ResultsBlkOffset` and reads to the end. A client
  replay recorded locally may have no footer.

---

## 2. The packet stream

### 2.1 Compression

The section between the settings BLK and the footer is one compressed stream.
It is **zstd** from version `0x00018C1C` (game 2.59) on, also in 2.61 and 2.63.
In older versions it is **zlib deflate**. Read the first bytes to tell them
apart. For a zlib stream the parsers use a standard library:

- `WrplReplayParser` uses `libdeflate` (`libdeflate_zlib_decompress`). It can
  decompress the whole stream at once (`FullDecompressReplayReader`) or stream
  it packet by packet (`CompressedReplayReader`).
- `wrpl-inspector` uses `compress/zlib` (`zlib.NewReader`) as a streaming
  reader.

A zstd stream starts with the
zstd magic `28 B5 2F FD`. The span and offsets are the same (from
`1234 + settingsSize` to `resultsOffset`, or to the end of the file). After a
zstd decompress, the packet stream parses with the old framing. One full
server replay (12 parts, 18,802 packets) decoded with the old packet and
WeaponSync rules after this one change. A zlib-only parser fails with
"incorrect header check". [verified, 2026-10]

### 2.2 Packet framing

The inflated stream is a sequence of packets. Each packet has a variable-length
size prefix, then a body.

**Size prefix.** `getPacketSize` in `WrplReplayParser` decodes it as follows:

1. Read the first byte.
2. If bit `0x80` is set, the size is `first & 0x7F` (one byte, values 0–127).
3. Otherwise the highest set bit among `0x40`, `0x20`, `0x10` selects a 1, 2, or
   3 byte big-endian continuation. Accumulate the value from the first byte
   forward, then XOR out the length selector: `0x4000` for one byte, `0x200000`
   for two, `0x10000000` for three.
4. If none of those bits is set, the next four bytes are a raw little-endian
   `uint32`.

`writePacketSize` in `WrplReplayParser` is the inverse and writes the smallest
form that fits. A prefix of size 0 is padding, not a packet.

**Chat packet (type 3).** A string (varint length and bytes) with the sender,
a string with the text, a `uint8` channel (0 team, 1 all, 2 squad; 3 is direct
and was not seen), two bits (a local flag and a quick-message flag), and the
complaints string (for example `0, 0, 0, 0`). See
[11-misc-game-info.md](11-misc-game-info.md). [layout verified, 2026-12, 323 of
323 packets; the names are from the chat code]

**The game reader is stricter.** The client (Linux 2.61) refuses a prefix
whose next flag bit is also set: a one-byte prefix with `0x40` set, a
two-byte prefix with `0x20` set, a three-byte prefix with `0x10` set. It
treats a refused prefix as the end of the stream. So the one-byte form holds
only sizes 0 to 63, the two-byte form up to `0x1FFF`, the three-byte form up
to `0xFFFFF`. Server replays follow this: no packet of 64 to 127 bytes has a
one-byte prefix (0 of about 240,000 in three files). A writer that uses
`0x80 | n` for n up to 127 makes a file that the game opens, but it stops
reading at the first such packet: the log shows `replay initial loading
completed (0)` and `scene load failed, load aborted`, and the replay closes
at once. [verified, 2026-11, decompiled reader + game log]

**Body.** The first two bytes of the body are a `uint16` `type_t` (the packet
type). The timestamp follows a rule that saves space:

- If `(type_t & 0x10) == 0`, the next four bytes are a little-endian `uint32`
  millisecond timestamp. It becomes the new running time.
- If `(type_t & 0x10) != 0`, the parser strips the `0x10` bit and the packet
  inherits the running time of the last timestamped packet.

So two packets with the same timestamp encode the time only once, on the first.
The packet body (after the type and the optional timestamp) is the payload.

### 2.3 Packet types

`WrplReplayParser`'s `ReplayPacketType` enum and `wrpl-inspector`'s name table
agree:

| Value | Name | Meaning |
|---|---|---|
| 0 | `EndMarker` | Last packet in a replay. |
| 1 | `StartMarker` | Empty body. It ends each even (state) part of a server replay, just before the type 5 packet. See 2.6. |
| 2 | `AircraftSmall` | Aircraft flight-model state. |
| 3 | `Chat` | Chat message. |
| 4 | `MPI` | MPI network message. Carries unit movement and battle messages. |
| 5 | `NextSegment` | The body is a `uint16`: the number of the part that continues the stream. It is the last packet of each part except the last part. |
| 6 | `ECS` | Network ECS message (entity/component state). |
| 7 | `Snapshot` | A full ECS state, every 60 s in a client replay. Server replays have none. See 2.7. |
| 8 | `ReplayHeaderInfo` | ECS message hashes for synchronization. One in each part of a server replay, one in a client replay. |

The client recorder writes only the types 0 to 8. No other type occurs in its
code. [verified, Linux client 2.59, static analysis]

### 2.4 Per-tick unit state

Timing works in milliseconds. Each packet carries `timestamp_ms`, either its own
or the inherited running time. A parser records each unit position as a
time-stamped sample. `wrpl-inspector`'s `game.SpaceTime` is `{Time uint32, X,
Y, Z float64}`. `WrplReplayParser`'s `unit::Unit` keeps a `positions` vector of
`SpaceTime{time_ms, Point3 location}`. `snapshotPeriodSec` and
`segmentLengthSec` in the header set the snapshot and segment cadence.

**Ground vehicles.** Movement rides in MPI (type 4) packets, in the ground sync
0xF074 (see 2.4a). Its positions are packed, not `float64`. The message with
three `float64` at the payload offsets 11, 19 and 27 is 0xF0F7, a thrown tank
turret (see 2.4c).

**Aircraft.** Type 2 packets carry flight-model records: position and
orientation samples, plus one sensor-state record per onboard sensor. Sensor
kind 1 is a radar or IRST, kind 2 is a laser. Kinds 3 and 4 have a layout in
the client, but they were not in any of 6.1 million records of 2.61 and 2.63. Each sensor record ends with an optional contact list:
up to 63 `uint32` entries, each `0xFFFF0000 | unit_uid`, which name the units
that the sensor detects. `WrplReplayParser`'s `PositionSync.cpp` decodes the
same records and unpacks quantized fields with `netutils::UNPACKS<int16_t>` at a
scale (for example `PI` for angles).

**Aircraft sync record layout (game 2.61).** All 284,039 type 2 packets of
115 battles (all modes) read to the last byte with this layout, and a
re-encode gives the same bytes. [verified, 2026-11; layout from the
decompiled client reader]
- For each aircraft: a bit; when set, a varint uid follows (14 bits); when
  clear, the uid is the last uid + 1. The uid `0x3FFF` ends the list. After
  the list come three `float`.
- Then a "hidden" bit. When it is set, no state follows. Else two flag bits;
  when both are set, no state follows.
- The state: a bit, a `float`, a bit, a bit that adds 3 bits, a 4-bit count
  and that many bits; a zigzag varint weapon count, and for each weapon a
  zigzag varint of rounds left, a zigzag count and that many zigzag values;
  the position (3 `float`), a packed `uint32` attitude, a packed `uint32`
  velocity; an align to a byte and 7 bytes (2.63 adds one optional field here, see below); an engine count (`uint8`, at most
  15) and for each engine {bit, `uint8`, `int16` when the bit is set, bit and
  `int8` when set, `uint8`, `uint8`}; a sensor count (`uint8`, at most 8), the
  sensor records and a `uint8` when the count is not 0; a countermeasure
  count (`uint8`, at most 2), 2 bytes each and a `uint8` when the count is
  not 0; a 4-bit target count (at most 8) with the designation records; a
  bit and two `uint16`; a bit and a seeker block (`uint32` bit count and the
  bits).
- The weapon count is zigzag: a reader that takes it as a plain varint reads
  twice the count and fails.
- Packed `uint32` attitude, sign and magnitude [verified, 2026-12, 112,823
  samples of 3 air battles]:

  | Angle | Magnitude bits | Scale | Sign bit |
  |---|---|---|---|
  | heading | 19-28 | / 1023 x pi | 31 |
  | pitch | 10-18 | / 511 x pi/2 | 30 |
  | roll | 0-9 | / 1023 x pi | 29 |

  The nose from these angles is a median 1.9 deg from the flight path (p90
  9.3 deg). The roll sign was checked against the lift direction.
- Packed `uint32` velocity [verified, 2026-12, 158,000 samples of 13
  battles: median 0.5 to 0.8 m/s from the change of position]: 0 is no
  velocity. Else y = bits 0-8 / 511, x = bits 9-17 / 511,
  z = sqrt(1 - x^2 - y^2), speed = bits 18-28 x 500 / 2047 m/s. Bits 31, 30
  and 29 negate x, y and z.
- Target-designation record, first part: `uint8`, `uint8`, a bit (when set,
  3 `float`), a bit `packed`, 3 `float`, then 3 `int16` when `packed` is set,
  else 3 `float`. The 3 `float` that are always present are the target
  position (median 38.6 m from the named unit, 53,243 records). The 3 `int16`
  are the target velocity RELATIVE to the own aircraft, scale 4000 / 32767
  m/s (direction error median 0.17 deg). [verified, 2026-12, 8 air and 6
  squadron battles, only for records whose trailing `uint32` names a unit]

**Sync layout change in game 2.63.** [verified, 2026-12, on 78 server replays
of version `0x00018C37`; the first version with the change is not known, it is
after `0x00018C2D` and probably not later than `0x00018C33`]
- Aircraft record: a bit follows the 7 aligned bytes, before the engine count.
  When it is set, a `uint16` follows. Only the F-35 family set it (6,587 of
  564,691 records in 3 air simulator battles). The value is four 4-bit numbers
  from 0 to 15, the opening of doors. Bits 0–3 and 4–7 are the two weapon
  bays: each opens for a launch from its own stations. Bits 8–11 are the gun
  and countermeasure door (`0x0F00` is the most common value): it was open in
  12 of 13 gun bursts and at almost all flare and chaff releases. Bits 12–15
  were always 0. [verified layout and aircraft; meaning from launches and
  releases, 2027-01]
- Target-designation record: one more bit at the end. When it is set, a varint
  follows. The ground sync 0xF074 uses the same record, so it changes too. The
  bit was clear in all 9,578 ground records and in all 617,020 aircraft records
  of 3 air simulator battles. The varint is from a reference parser and was not
  seen. An aircraft record had up to 8 targets.
- With this layout, all 115,264 type 2 packets read with no error, and all
  10,859,797 ground states end in their last byte. With the 2.61 layout,
  107,708 of the type 2 packets fail and 1,511 ground states do not fit.
- A reader must check each count before it allocates memory. With the wrong
  layout, the weapon count can be a random 32-bit number.

**Aircraft attitude from the orientation samples.** Replay tracks give an
aircraft's yaw, pitch and roll in radians for each position sample. In world
axes (`x` east, `y` up, `z` north):

- Nose: `f = (cos p · cos y, sin p, -cos p · sin y)`.
- Wings-level up: `u0 = normalize((0, 1, 0) - f · f.y)`.
- Up with bank: `up = cos r · u0 + sin r · (f × u0)`.

Checks on TSS air-duel tracks:

- The nose lies within 0.5 rad of the flight path in more than 80% of samples
  above 150 m/s. The rest are high angle-of-attack moments in hard turns.
- In every sample with more than 3 G of lift, `up` points along the lift:
  the normal part of `acceleration + g`. The mean cosine is 0.95. With the
  other roll sign, it is -0.07.

[verified, 2026-10 data]

**Sensor record fields.** Two 2.59 server replays (a 4v4 top-tier jet battle
and a combined-arms battle) gave these results. [verified, 2026-10]

- The first byte after the leading bit holds the sensor kind in the high nibble
  and the sensor slot in the low nibble. The slot is the index of the sensor in
  the vehicle's `sensors { sensor {...} }` list (aircraft `flightmodels/*.blk`,
  ground `units/tankmodels/*.blk`). An RWR in that list sends no record, but it
  keeps its slot number.
- The leading bit is "on". When it is 0 the record carries no values.
- In a kind-1 record one more bit follows the type byte. When it is 0, the
  record stops there and carries no state, also when "on" is 1.
- A kind-2 record (a laser, for example a tank's) has a different layout: a
  bit, an `int16` angle at scale `PI`, then two blocks of 96 bits. A decoder
  that keeps one struct for all kinds must not read the kind-1 fields from it.
- In a kind-1 record the packed `int16` holds three indexes into the sensor's
  own BLK (`gamedata/sensors/*.blk`), each in the key order of its block:
  bits 0–3 index `transivers`, bits 4–9 index `scanPatterns`, bits 10–13 index
  `signals`. All three read 15, 63, 15 for a sensor that has no state.
- The scan pattern tells the mode. A pattern of `type: "no"` (named `track`,
  `hmdTrack`, `radarTrack` and similar) is a single-target track. Patterns of
  type `pyramide`, `cone` or `cylinder` are scans (search, TWS, ACM or HMD
  lock acquisition).
- The `float` after the packed `int16` is the battle time in seconds of the last
  mode change.
- The two `int16` values at scale `PI` are the scan-centre azimuth and
  elevation in radians, relative to the vehicle. In search they hold the
  scan-zone offset that the player set. In track they follow the target.
- The `int16` at scale 1 is the phase q of the scan, 0 to 1, at the time of the
  last mode change. The phase at battle time t is the fraction of
  q + (t − mode time) / `period`, with the `period` of the scan pattern. When a
  radar set the same pattern again, the new q agreed with this to 4 decimals.
  A change of pattern can reset the phase. [verified, 2027-01]
- Bit 15 of the packed `int16` tells that a `uint8` follows the two scan-centre
  angles: the radar mode name (table below). Then a bit and an optional second
  `uint8` follow. The second was seen only as 24 (PD HMD), only in track modes
  (1,520 of 1,520), so it is probably a second mode. Bit 14 is set mostly in
  TWS search. Its meaning is not known. [2027-01]
- The `uint8` after the sensor list has one bit for each sensor of the BLK list
  (the RWR counts too). About 95% of the non-zero values are on dead aircraft,
  so it is probably "sensor broken". [probable, 2027-01]
- The 6-bit value after the contact list is the index of the selected target in
  that list. 32 is none. It named the same unit as the selected radar
  designation in 98,124 of 106,245 cases. [verified, 2027-01]
- In the target-designation records of the same sync, a record whose first
  byte is 6 carries the tracked target in its trailing `uint32`
  (`0xFFFF0000 | unit_uid`). It appears less than 1 s after the target first
  shows in the sensor's contact list.
- A unit uid is unique only per unit kind. An aircraft and a ground vehicle in
  the same battle can share one uid.
- Only a designation record whose trailing `uint32` has `0xFFFF` in its high
  16 bits names a target. Other values occur in the same record kind and are
  not unit uids. A radar in TWS also sends the designated target.
- The scan-centre angles are relative to the full body frame (yaw, then
  pitch, then roll of the vehicle). They stop at the antenna limits of the
  scan pattern (`azimuthLimits`, `elevationLimits`), also while the target is
  outside those limits. Client replays of the 2.59 game carry the same
  records for both aircraft of a duel. [verified, 2026-10]
- The contact list at the end of the record (a 6-bit count, then that many
  `uint32` values, then a 6-bit value) lists the targets that the sensor
  detects at that sync. A contact names a unit as `0xFFFF0000 | unit_uid`.
  Other values (about 5%) have other high bits and are not unit uids. In a 4v4
  jet battle, no contact named the sensor's own unit, and all contacts were
  inside the transceiver's range. In track, the contacts sit at the scan
  centre (median 0.4–0.7° off). In search, they sit inside the scanned zone.
  In TWS, a contact can stay in the list after the target leaves the zone,
  like a TWS track file. [verified, 2026-10]
- The record does not carry the beam's position directly, but the scan phase
  and the `period` give the position in the scan cycle (see above).
  [verified, 2027-01]

**Radar mode index.** The index is the place in the mode name list of the
game's HUD script. Two 2.63 air simulator battles (202,796 records) agree: GTM and SEA
modes came only on ground and sea transceivers (5,998 of 5,998), IRST modes
only on `infraRed` ones (293 of 293), ESM modes on `radarIntercept` ones, and
a track mode never had a scanning pattern (0 of 9,660). [verified, 2027-01]

| Index | Group | Modes in order |
|---|---|---|
| 0–7 | (none) | standby, search, acquisition, ACM, HMD, BST, VSL, track |
| 8–13 | PD VS | standby, search, acquisition, ACM, BST, VSL |
| 14–19 | PD HDN VS | standby, search, acquisition, ACM, BST, VSL |
| 20–28 | PD | standby, search, acquisition, ACM, HMD, BST, VSL, track, RAM |
| 29–36 | PD HDN | standby, search, acquisition, ACM, HMD, BST, VSL, track |
| 37–43 | GTM | standby, search, acquisition, ACM, BST, VSL, track |
| 44–50 | SEA | standby, search, acquisition, ACM, BST, VSL, track |
| 51–55 | LD | standby, search, acquisition, ACM, track |
| 56–60 | MTI | standby, search, acquisition, ACM, track |
| 61–67 | TWS | standby, search, acquisition, ACM, BST, VSL, track |
| 68–74 | TWS HDN | standby, search, acquisition, ACM, BST, VSL, track |
| 75–81 | TWS GTM | standby, search, acquisition, ACM, BST, VSL, track |
| 82–88 | TWS SEA | standby, search, acquisition, ACM, BST, VSL, track |
| 89–94 | IRST | standby, search, acquisition, ACM, HMD, track |
| 95–100 | ESM | standby, search, acquisition, ACM, HMD, track |
| 101–106 | (none) | air search, ground search, auto acquisition, auto ACM, auto HMD, track memory |

**Target-designation record, all fields.** [layout verified, no reading error
in 2.61 and 2.63; names of the source and the mask from a public parser, the
data agree, 2027-01]

- `uint8` source: 0 dummy, 1 crosshair, 2 camera, 3 helmet, 4 INS, 5 sensor,
  6 radar, 7 radar (SS), 8 ESM, 9 shell camera, 255 invalid. Source 3 is
  always a direction near the nose (median 1.4°). Source 1 stops at 30 km.
  Source 9 has its sight origin 5 to 28 km from the aircraft, at the missile.
- `uint8` mask of the weapons that can use it: bit 0 air-to-ground missiles,
  bit 1 air-to-air missiles, bit 2 guided bombs.
- A bit and an optional sight origin (3 `float`).
- A bit "has distance". When it is 1: position (3 `float`) and relative
  velocity (3 `int16`, scale 4000 / 32767 m/s). When it is 0: unit direction
  (3 `float`) and its rate (3 `float`).
- `float` battle time of the measurement (median age about 0.1 s).
- Bits: has a Doppler speed, laser illumination; a bit and an optional `uint8`
  laser angle (/ 255); radar illumination; "has a track number"; "is
  selected".
- When it has one: `uint8` track number. It stays with the same target id in
  143,142 of 144,730 neighbour pairs. The seeker blocks use the same number.
- A bit and an optional `uint32` target id: `0xFFFF0000 | unit_uid`, or an ECS
  entity id.
- 2.63: a bit and an optional varint, never set in the data (a public parser
  names it the trigger number; not checked).

**Aircraft controls and engines in the flight-model sync.** Data from five
2.59 jet battles (2v2 to 4v4) and four client air duels (J-10A, F-16A,
Spitfire IX and Bf 109 F-4). In a client replay, the cockpit message
(0xD04A, below) gives the author's own instruments, which checks the sync
fields. A second check on fresh TSS battles (6 jet duels, 4 prop duels and
4 jet battles of 2v2 and 4v4) gave the same signs: pitch to load factor
r = +0.62, roll to roll rate −0.76, rudder to sideslip +0.57, and excess
power below 2 g of −0.21 g below full throttle, +0.04 g at full throttle,
+0.71 g with afterburner and −0.84 g with the airbrake. The P-63 props of
those battles never sent the afterburner value. [verified, 2026-10]

- The first bit of an aircraft's record is the landing gear lever: 1 is gear
  down. It is not "on the ground", as an older version of this page said. It
  went to 0 in 388 take-offs, at 23 to 43 m above the start height (medians of
  the battles), in the climb. It went to 1 in 46 approaches at 87 to 197 m
  above the landing height, 24 to 36 s before the aircraft was slow. The client writes it to the gear control. It is the
  lever, not the position of the gear. [verified, 2027-01]
- After it come a `float` and one bit. The `float` is the fuel that the
  aircraft dumps, in kg for each tick of 1/48 s. It is 0 without a dump. All
  values seen were 0.2083 = 10/48, and the datamine has `fuelDumpingRate` 10.0
  (kg/s). They came from a Mirage IIIC, a Mirage F1C and a JAS 39E in client
  replays and from an MB-326K in a server replay. The bit tells that the
  dumped fuel burns: the client then draws the `burningFx` of
  `fuelDumpingSettings`. [value verified, meaning of the bit read from the
  client, 2027-01]
- Before each aircraft record come two bits, `isFarAway` and
  `isFarAwayForSensors`. They are 0 in server replays. In client replays they
  change for all aircraft except the author's own. When both are 1, no record
  follows. When only the first is 1, the aircraft is also in the far list at
  the end of the sync (see below). [names from the client, 2027-01]
- Then a flag bit for the gun triggers. It is 1 only while the pilot fires.
  It was 1 in 1,436 of the 131,693 syncs. In four replays with gun round
  counters, 482 of 697 flagged syncs had a counter drop in the same sync and
  25 one sync (about 250 ms) before or after. Of the other 190, 189 were the
  opponent in a client duel, whose counters never fell in that replay.
  Behind the flag come four fields. [verified, 2026-10]
  - Bit 1: machine-gun trigger.
  - Bit 2: cannon trigger. On P-63s (four 12.7 mm guns, one 37 mm), bit 2
    alone came with a drop of only the 37 mm counter 67 times. Bits 1 and 2
    came with a drop of all five counters 47 times. Bit 1 alone came with
    a drop of only the 12.7 mm counters 3 times. The single gun of a jet
    uses bit 2. The Bf 109 E and F sent both bits together.
  - Bit 3: the trigger of the additional guns (flight-model trigger
    `additional gun`: gun pods and guns below the wings). It was 1 in 218
    syncs, only on aircraft with such guns (Me 262 A-1/U1, Ar 234 B-2,
    F-4C, A-7E, A-10A and others). [verified, 2026-10]
  - A 4-bit count, then one bit for each entry. The count is the number of
    gun-type entries in the weapon list of the aircraft: the guns, the gun
    pods, the turret guns, the dummy turrets of the optics and the HMD
    (`dummy_weapon.blk`, trigger `gunner0`) and the targeting pods (for
    example Litening). Drop tanks, boosters, bombs and missiles are not
    counted. It agreed for 338 of 338 aircraft. A JAS 39C sends 2 (the
    cannon and one dummy turret), and 3 with a Litening pod. The bit for each
    entry was 1 in only 19 syncs. The client copies it to the "is firing"
    state of that gun. [count verified, bit read from the client, 2027-01]
- After the packed velocity, the record aligns to a byte and holds 7 bytes of
  control state: 14 numbers of 4 bits. Centred channels (elevator, rudder,
  ailerons) are (value − 8) / 7. All others are value / 15. The low 4 bits of
  a byte come first in this table. [order read from the client; each channel
  checked on data, 2027-01]

  | Byte | Low 4 bits | High 4 bits |
  |---|---|---|
  | 0 | elevator | flaps |
  | 1 | rudder | ailerons |
  | 2 | airbrake | cockpit door |
  | 3 | bomb bay door | bomb release arm |
  | 4 | brake chute | arrestor hook |
  | 5 | throttle lever | wing sweep |
  | 6 | VTOL nozzles | thrust reverser |

  - Bomb release arm: only on SB2C and A-35B dive bombers. It starts about
    0.5 s before the bomb counter drops and is back at 0 after about 1 s (9 of
    10 cases). [verified, 2027-01]
  - Brake chute: 16 of 16 openings were in the landing roll, at 32 to 82 m/s.
    The pilots released it at about 15 to 20 m/s (Su-34, Su-30SM, Su-35S,
    MiG-21 Bison, Typhoon). [verified, 2027-01]
  - Arrestor hook: lowered in the approach at 82 to 195 m/s, raised after the
    stop (38 cases: F/A-18, F-16, F-35, F-15EX, F-2A, J-15T, Su-33, Typhoon).
    [verified, 2027-01]
  - VTOL nozzles: only on AV-8A, AV-8B, Harrier, Yak-38M and Yak-141. Some
    pilots keep 15 for the whole flight on the Yak-38M (median 223 m/s), so a
    full value alone does not prove a hover. [verified aircraft, 2027-01]
  - Thrust reverser: only on AJ 37 and JA 37 Viggens, near the ground at a
    median of 2 to 50 m/s. [verified, 2027-01]

  The list below counts bits from the low bit of the first byte:
  - Bits 0–3: pitch stick, 1 to 15, centre 8. It follows the load factor one
    sync later (r = +0.87).
  - Bits 4–7: flaps, 0 to 15. In 126,000 airborne syncs of 31 replays,
    the median speed was 149 m/s at 0, 89–106 m/s at 1 to 4, and 64–75 m/s
    at 5 to 15. A Spitfire IX sent only 0 and 15. A Bf 109 F-4 sent 0, 3,
    4 and 15. F/A-18s sent up to 7 at take-off. [verified, 2026-10]
  - Bits 8–11: rudder, 1 to 15, centre 8. It follows the sideslip angle one
    or two syncs later: r = +0.70 and +0.59 on two Bf 109 F-4s, +0.57 on a
    Spitfire IX and +0.52 on an F-16A. The yaw rate has the opposite sign
    (r = −0.4 to −0.5 on the props).
  - Bits 12–15: roll stick, 1 to 15, centre 8. It follows the roll rate
    (r = −0.75).
  - Bits 16–19: airbrake, 0 to 15. At 15 the median excess power was −1.4 g
    at about 250 m/s.
  - Bits 20–23: probably the cockpit door or canopy, 0 to 15 (another parser
    names it so from the client). It opened at a median of 1.5 m/s after a
    landing and closed at a median of 13 m/s in the take-off run, at up to
    34 m/s. A wheel brake would be released before the run. An older
    version of this page called it the wheel brake. [probable, 2026-12]
  - Bits 40–43: throttle lever, 0 to 15 for 0 to 100%. In flight at
    200–350 m/s and below 2 g, the median excess power was −0.35 g at 0 and
    +0.12 g at 15. On the Spitfire and the Bf 109 it follows the cockpit
    throttle with r = 0.99. The cockpit value lags the lever, so the steps do
    not map one to one. Any throttle above 100% (WEP or afterburner) reads
    15.
- Each engine record has a flag bit A, a state `uint8`, an `int16` if A is
  set, a flag bit B, an `int8` if B is set, and two `uint8`. The engine count
  is equal to the number of `EngineN` blocks in the flight model. This count
  includes rocket boosters, for example 3 on an A-4N and 14 on a B-66B. It
  agreed in 998,941 of 998,941 syncs of 158 replays. [verified, 2026-10]
- The state byte: [verified, 2026-10]
  - 7: the engine runs.
  - 8: the engine is destroyed. In server replays the health is 0 in all
    19,549 records with state 8. When one engine of a Rafale was hit, only
    that engine went to 8, in the same sync as the damage message.
  - At a kill, the state changes a median of 0.27 s after the kill message:
    to 8 on jets (51 of 60 kills), and mostly to 0 on props (19 of 27). Some
    aircraft keep 7 until they hit the ground.
  - A start on the ground goes 0, 1, 2, 3, 4, 5, then 7, in about 12 s.
  - 6 occurs for 4 to 24 s, mostly with the throttle at 0. It is probably a
    shut-down.
  - Rocket boosters show 0 while they are not in use.
- The `int16` (scale 1.1) is the engine throttle with afterburner. It is sent
  only while the throttle is above 1.0. [verified, 2026-10]
  - Only engines with `Afterburner.Type` 3 and `AfterburnerBoost` above 1.0 in
    the flight model send it: 705,949 of 969,746 records. Jets with no
    afterburner, engines with `AfterburnerBoost` 1.0 (B-66B, Buccaneer, Sea
    Vixen, F-117), water-injection Harriers, rocket boosters and all props
    never sent it, also at a cockpit throttle of 1.1.
  - It is equal to the cockpit ids 240, 247 and 248 (median difference
    0.0000). 58 of 11,938 syncs differ, all at a throttle change.
  - In server replays it comes only while the throttle lever reads 15
    (55,679 of 55,680). In client replays the lever of the other aircraft
    often reads 0.
  - In two 4v4 battles of Rafales and Su-27s, alive aircraft sent it in 89% of
    syncs: 89–93% on the ground, 95–97% in the first 60 s in the air, and
    72–79% within 3 km of another aircraft. Dead aircraft sent it in 0% of
    syncs. The sync of a dead aircraft continues to the end of the replay, so
    a share over all syncs is much lower (62% in one battle).
  - No message marks the WEP of a prop: at 31 WEP changes in a Spitfire duel,
    the only packets near them were damage updates at deaths. Thus the WEP of
    a prop is in the replay only for the author of a client replay (cockpit
    id 240 reaches 1.1). For all other props, the lever reads 15 at both 100%
    and WEP.
- The `int8` (scale 1.0) is the engine health. It is sent only below 1.0
  (maximum 126/127). [verified, 2026-10]
  - It starts in 5 s or less after a hit in 240 of 254 cases.
  - It can then fall in steps of 1/127 for many seconds, probably because of
    fire.
  - It is 0 when the state is 8.
- The two `uint8` are the radiator positions, 0 to 255. [verified, 2026-10]
  - They are 0 on all jets.
  - They are equal on an aircraft with a common radiator (Spitfire,
    `hasCommonRadiator` true).
  - They are different on aircraft with separate water and oil radiators
    (Bf 109, P-63, Yak-1B). Which byte is the water radiator is not known.
  - Values 63, 101, 127 and 255 occur often. They are probably manual
    radiator settings.
  - In a client replay they are 0 for the aircraft other than the author.
- The RPM is not in the flight-model sync. MPI message 0xD047 (`FmwRpm`)
  carries it. [verified, 2026-10]
  - The extended object id is the ECS entity handle of the aircraft.
  - The payload is a nested bitstream preceded by its compressed bit length.
    The nested stream contains consecutive `uint16` RPM values; its bit length
    divided by 16 gives the number of values. The length prefix can occupy
    multiple bytes, so its first byte is not an engine count. A valid RPM
    stream has a bit length divisible by 16.
  - The RPM is in steps of about 9.55 (1 rad/s). It follows cockpit id 81
    with r = 0.97 to 1.00.
  - It comes every 3.1 s for each aircraft in a server replay, and every
    0.11 s for the author in a client replay.
  - A stopped jet engine reads 2,000.
- Manifold pressure, propeller pitch and mixture were not found in server
  data. Only the cockpit message (0xD04A) of a client replay has them.
  [verified, 2026-10]
- In a client replay, the fields of the author's own aircraft are complete.
  The fields of the opponent are less reliable: in the J-10A duel they stayed
  constant most of the time, also with the afterburner on, and in the prop
  duels the rudder link was only r = +0.2 to +0.3.
- The sync carries the gear lever (its first bit, above), but not the position
  of the gear or the wheel brakes. [verified, 2027-01]
- The countermeasure states: a count (at most 2), then for each launcher an
  `int8` launcher index and a state `uint8`, then one `uint8` bit mask with one
  bit for each launcher. They are for jammers, not for flares: the count is 0
  on most aircraft. In server replays only the Su-25TM sent them (1 launcher,
  index 0). Its state was 1 in almost all syncs and 0 in the first ones, so 1
  is probably "on". The mask was 1 only when the aircraft was lost, so it is
  probably "broken". Recent client replays had a count above 0 in 5,785 syncs
  (helicopters and jets). [verified layout, probable meaning, 2027-01]
- The two optional `int16` after the target designations are signed angles in
  1/64 degree, yaw then pitch: in 2.63 all values lay in −153° to +95° and −59°
  to +85°. Only bombers and attackers with turrets (Tu-2, Pe-8, Lancaster) and
  jets with a targeting optic (Su-34, F-35A, Su-30SM2) sent them. The client
  writes them to the turret that the current gunner controls. [verified
  values; meaning read from the client, 2027-01]
- After the last aircraft record (the end marker is uid `0x3FFF`, also in 2.59),
  the sync ends with three
  `float` values. In a client replay they are the world position of the
  author's own aircraft: equal to its sync position (0.0 m) in 2,195 of 2,199,
  3,120 of 3,132 and 17,397 of 17,412 syncs of three duels. In a server
  replay they are always 0. [verified, 2026-10]
- A client replay can have a list of far aircraft after these three `float`
  values. It was in 38 of 31,952 packets of four 2.59 client replays. All 38
  end exactly with this layout. [verified, 2027-01]
  - For each entry: `int16` index, `uint16` a, `uint16` b, `int16` c, `int16` d,
    `uint8` e. The index `0x7FFF` ends the list. When the index is negative,
    the real index is its bitwise NOT, and a `uint16` unit uid comes at the
    end of the entry. Pairs of {`uint16` index, `uint16` uid} can follow the
    end marker. [the uid and the pairs are read from the client, not seen]
  - It gives only a direction from the author, no range. Heading from +z
    toward +x = (a / 65535 − 0.25) · 2π, elevation = (b / 65535 − 0.5) · π. Both
    agreed with the real direction to about 0.1° and 0.02° at 13 to 14.5 km.
  - c and d, divided by 131072, are the change of the direction in radians.
    The exact rule is not known. The meaning of e is not known.
  - The index is not the unit uid. In exactly these packets, one aircraft
    record has only the first of its two flag bits set.

**Seeker blocks in 2.61 and 2.63.** The two sections below use 2.59 offsets.
From 2.61 the lengths and offsets differ; use these. Checked on 2.61 test data
and 11 air simulator battles of 2.63. [verified, 2026-12]

| In flight (0xF11A) | Radar | Radar, state change | IR |
|---|---|---|---|
| length (bits) | 609 | 641 | 277 |
| target position (3 × `float`) | 12, 44, 76 | +32 | none |
| line of sight (3 × `int16`) | 342, 358, 374 | +32 | 51, 67, 83 |
| range (`uint16`) | 456 | +32 | none |

- Radar state is bits 8–9: `11` track, `00` search. `10` is the 641-bit block;
  it follows a track block (983 of 983). Its bits 10–41 are a `float`, the
  battle time of the record.
- The block in the aircraft sync is a list of slots: one flag bit, `uint32`
  weapon id, `uint8` class id, class body. In 2.63 the slots run to the end of
  the block (1 to 3 seen); the 2.61 client writes 9 flags. A parser built from
  the client writer reads 161,643 of 161,643 blocks of one 2.63 battle.
  [verified]
- Class ids: 0 optical (IR and TV), 2 laser, 3 radar, 5 satellite guidance to a ground point (the 281-bit entry: `uint8` state, `float` time, a far world point,
  a small vector, `uint8`).
- With `p` = the flag bit: the state is a full `uint8` at `p+41` (0, 0x20,
  0x21, 0x30, 0x31, 0x40, 0x50). Its top 3 bits are the old 0, 2, 3, 4, 5
  state. State 0x21 adds one `float`.
- Optical entry: lock time `p+49`, gimbals `p+85` and `p+117`, axis `p+149`,
  angular velocity of the axis `p+245..340` (rad/s; median 0.997 of the true
  line-of-sight rate), half fov `p+341` and `p+373`, acquisition time `p+405`
  (see "Lock states and lock fields" below).
- Target designation inside an entry (289 or 297 bits): capability bit,
  presence bit, position, velocity, a third vector (always 0), a bit and an
  optional `uint8`. Position median 43 to 76 m from the nearest aircraft,
  velocity median 1.7 m/s off. A radar with no designation capability has no
  presence bit (the 591-bit entry).
- In flight, radar: the position at bit 12 is the designation position and its
  velocity is at 108. The state is 2 bits: 0 search, 3 track, 2 adds the time
  `float`. The range is an `int16` with scale 30000 m, so reading it as a plain
  number gives 9% too high. [probable]

**Lock states and lock fields (2.59 to 2.63).** With the layout of this
section, every lock block ends on its last bit: 980,837 blocks of 11 air
simulator battles of 2.63 and 709,131 blocks of 30 air battles of 2.61. The 2.59
blocks (518, 599 and 895 bits) also do, with two differences: a designation
has no capability bit, and its last `uint8` has no presence bit. [verified,
2027-01]

- State `uint8` [names from the client, 2027-01]:

  | Value | Name |
  |---|---|
  | 0x00 | standby |
  | 0x10 | power on |
  | 0x20 | warming up |
  | 0x30 | locking |
  | 0x40 | tracking |
  | 0x50 | lock after launch |

  0x21 and 0x31 are sub-states of the same groups. 0x21 adds one `float`, the
  time when it started. Optical seekers go 0, 0x20, then 0x30, 0x31 or 0x40.
  Most radar seekers go 0, 0x20, 0x50, then 0: they get their lock after
  launch. A few also use 0x30 and 0x40. [transitions verified]
- Classes: 0 optical, 1 optical flow, 2 laser, 3 radar, 4 sonar, 5 satellite,
  6 SACLOS, 7 MCLOS. Classes 1, 4 and 7 were not seen. [numbers 0, 2, 3 and 5
  verified, the other names from a public parser; 6 was seen in 1,196 blocks]
- Order of an entry: state, (`float` for 0x21), `float` state time, optional
  `uint8` for optical, designation, seeker fields, one last bit.
- Seeker fields of all classes: a "compact" bit, two gimbal angles, the axis,
  and the angular rate. They are `float`, or `int16` with the scales π, 1 and
  15 when the compact bit is 1. Blocks in flight use the compact form.
- The `uint8` at the end of a designation is the track number of the
  aircraft's own target designation. It was equal in 2,126 of 2,126 cases. The
  last `uint8` of a satellite entry is the same number. 0 is none. [verified]
- Radar seeker fields after the common ones, in order: a value (always 0), two
  bits, the range, the target speed along the line of sight, a bit, the closing
  speed, a last value, an index, two varints and an optional value.
  [verified, 11,065 blocks]
  - The second bit tells that the range is valid. The range is in metres
    (ratio to the true range 1.000).
  - The next value is the target's own speed along the line of sight in m/s
    (median error 0.27).
  - The third bit tells that the Doppler is valid. The closing speed is in m/s
    (median error 0.01, quartiles ±0.3).
  - Without a target, the range is 450 and the closing speed is −2998.
  - The last value is small (median −3). Its meaning is not known. The
    indexes were always 0 or −1 in server data.
- Optical seeker fields after the half fov: the acquisition time (`float` in
  steps of 1/48 s, growing at 1 s per second from the start of states 0x30 and
  0x31, kept at 1.002 in 0x50), a bit and an optional world point, a varint and
  a value (±30000), a second timer, a bit and an optional `uint8`. The world
  point lies on the seeker axis (median 0.1° off) at 8 to 63 km. The second
  timer also runs in steps of 1/48 s, up to 5.6 s. Its meaning is not known.
  [verified]
- Laser seeker fields: the common ones and the acquisition time. [verified]
- The meaning of the last bit of an entry is not known. On radar seekers it is
  set mostly in state 0x50.

**Seeker blocks of a guided missile in flight.** The weapon sync of a missile
carries a seeker block of a fixed bit length for each seeker kind. Read the
bits MSB first in each byte. A multi-byte number is little-endian from its bit
offset. [verified, 2026-10]

- Radar seeker, 607 bits. Bits 8–10 are `111` in track and `001` in search.
  Three `float` values at bits 11, 43 and 75 are the seeker's estimate of the
  target position in world axes. In track it was a median of 34 m from the
  true target. Three `int16` values at bits 340, 356 and 372, divided by 32767,
  are the unit line of sight from the missile in world axes. A `uint16` at bit
  454 is the range in metres. In track it read 0 to 15% (median 10%) above the
  true distance.
- Radar seeker, 639 bits. This block occurs one time per change from search to
  track. Bits 8–10 are `100`, then 32 bits follow whose meaning is not known.
  After them the 607-bit layout continues at an offset of +32 bits (line of
  sight at 372, 388 and 404, range at 486).
- IR seeker, 283 bits. The line of sight is at bits 58, 74 and 90 (same
  scale). The block has no lock bit. Bits 218–233 are a counter that runs on
  some missiles (AIM-9M, RB 74M, AAM-3) near the moment when the line of
  sight leaves the target. Its meaning is not known.

**Lock timer in the weapon sync.** Before the seeker block, the weapon sync
of a guided missile holds a `float` and one bit. [verified, 2026-10]

- The `float` is the time in seconds since the seeker lost its target. It is
  0 while the seeker holds a lock, and also before the first lock. On radar
  missiles it was 0 in all 60,948 blocks in track (bits 8–10 `111`). In
  search (`001`) it was above 0 in 98,440 blocks. The 8,881 search blocks
  with 0 came before the first lock. At each change from track to search it
  starts from 0 and grows at 1 s per second.
- A second check on four fresh 2v2 and 4v4 jet battles: 0 in all 12,799
  blocks in track; above 0 in 31,553 search blocks; 1,704 search blocks
  with 0, all before the first lock.
- On IR missiles the same timer gives the lock state. It stayed 0 on the
  missiles that kept the target, and also while a missile flew at a flare (a
  lock on the flare). It started when the seeker lost everything.
- The flags byte before it has bit 0 set on all guided missiles. The value
  behind that bit (a compressed `uint32`, minus 1, divided by 48) is the time
  since launch in seconds. It was a median 0.02 s from the replay's time
  since launch in 46,841 blocks.

**Lock slots in the block at the end of the aircraft sync (2.61).** The block
starts with nine slots. Each has a present bit and, when it is set, a
`uint32` weapon number and a `uint8` class, then the lock state. Slot 0 is
for air-to-ground missiles, slot 1 for air-to-air missiles, slot 2 for guided
bombs. Class 0 is optical, 2 laser, 3 radar, 5 satellite guidance. The first
used slot had these classes: slot 0 optical, laser and radar, slot 1 only
radar and optical, slot 2 laser, optical and satellite (103,758 blocks).
Slots 3 to 8 are for other weapons and were not seen here as the first used
slot. The length of the
block thus depends on which slots are used. [verified for the first used
slot, 2026-12, 13 battles, game 2.61]

**Seeker blocks of a missile still on the aircraft (2.59 offsets).** The
flight-model sync of an aircraft ends with a flag bit and an optional seeker
block. It is the slot list described above: one slot for each selected weapon
kind, so its length depends on the used slots. The fixed offsets below are for
the slot layouts of 2.59. Data from a 2.59 4v4 jet battle (5,368 blocks) and a client
air duel (14,291 blocks). [verified, 2026-10]

- In one 4v4 battle the block had one of three lengths: 518, 599 or 895
  bits. The length follows the state of the selected missile: the same PL-12
  gave all three lengths. Over 173 replays there are more lengths (for
  example 379, 443, 572, 668 and 807 bits), because other slots and seeker
  classes were in use. [verified, 2026-10]
- For the replay author in the J-10A client duel, the block had 599 bits
  between launches and 895 bits in each period that ended with a PL-12
  launch. It had 518 bits at spawn and in the one period that ended with an
  IR missile (PL-5E II) launch.
- In the observed 895-bit blocks, three `float` values at bits 83,
  115 and 147 (read as in the missile blocks: MSB first in each byte,
  little-endian) are a target position in world axes. Its median distance to
  the closest other aircraft was 368 m (10th percentile 26 m). Each of the 23
  radar-missile launches in the 4v4 battle had an 895-bit block in the last
  second before launch. That position was a median of 274 m from the
  missile's own first target estimate, about 0.8 s later. In four fresh
  jet battles, 52 of 60 radar launches gave 24 to 504 m at 0.6 to 0.9 s.
  The other 8 missiles first locked 4 to 14 s after launch. These offsets have
  not been established for every possible slot layout.
- In the observed blocks, the three lengths shared their first 50 bits and
  bits 0–1 were `01`. Aircraft blocks include slot presence flags and a weapon
  ID before a present seeker state, so other slot layouts can shift the state.
  The line of sight and the range of the missile's radar block were not found
  at fixed offsets in the 895-bit block.
- The opponent's aircraft in that client replay sent 518 bits almost all
  the time, also before its PL-12 launches. Its block is not reliable.
- The 518-bit block carries the IR lock before launch. The offsets below apply
  when the second slot is present, as in the observed `01` headers. For a
  first-slot state subtract one bit from each offset; for a third-slot state
  add one bit. Read the presence flags to determine the slot before decoding;
  a block with no present slot has no decoded state. Other slot cases still
  need broader replay validation:
  - Bits 50–81 are a `float` battle time in seconds: the time of the last
    change out of state 0 or 2. A change between 3 and 4 keeps the time (87
    of 87), and so do 4 to 0, 3 to 0 and 0 to 4. It is −3.4·10^38 (minus the
    `float` maximum) before the first change. [verified, 2026-10, 1,000
    changes]
  - Bits 43–45 are a seeker state. 0 is no lock, and it also follows each
    launch. 2 is the seeker on at the boresight, at the start of a lock.
    4: the seeker axis points at an aircraft (median 0.32°, 491 of 694 blocks
    within 1°). [verified, 2026-10] 3: the seeker has a target, but its axis
    is not on an aircraft (median 22° from the closest one). On seekers that
    the pilot cannot uncage it stays at the boresight. It is not a lock on a
    flare. [probable, 2026-10] A state 6 also occurs, with a different
    layout.
  - Three `float` values at bits 149, 181 and 213 are the seeker axis, a unit
    vector in world axes. In states 0 and 2 it is the forward axis of the
    aircraft, about 2° down. [verified, 2026-10]
  - Two `float` values at bits 85 and 117 are the gimbal angles of the seeker
    in radians, relative to the aircraft: azimuth (positive to the left) and
    elevation (positive up). They are 0 while the seeker is caged, and they
    stop at the missile's `angleMax` (0.785 for 45°). [verified, 2026-10]
  - Two equal `float` values at bits 341 and 373 are half of the seeker
    `fov` in radians (0.0314 for an AIM-9M with `fov` 3.6°).
    [verified, 2026-10]
  - The `float` at bit 405 is the acquisition time (see above). An older
    version of this page read a `float` at bit 412, which is not aligned with
    any field. [verified, 2027-01]

**Sensor kind in the sensor BLK.** The `type` of most sensor BLKs is `radar`,
also for IRSTs and optical trackers. The transceiver tells the kind: its
`visibilityType` is `infraRed` for an IRST, `optic` for a TV tracker,
`radarIntercept` for an ESM receiver, and absent for a radar. One sensor can
mix kinds: a radar BLK with an `irst` transceiver and `irst*` scan patterns.
The transceiver index in the replay record thus tells radar from IR for each
sample. An IR transceiver can give `range0` to `range7` in place of `range`.
[verified, 2026-10]

The numeric type codes above are the replay runtime layer. The static sensor
definitions live in the datamine. [wt_sensor](https://github.com/Warthunder-Open-Source-Foundation/wt_sensor)
parses those BLK files. It models a radar as a set of transceivers with types
`pulse`, `pulseDoppler`, `hprf`, and `mprf`, and it models IRST as a transceiver
with `visibilityType: infraRed`. The datamine names the kinds by string, not by
the replay's numeric code.

**Guided weapons.** Rocket, bomb, and torpedo sync rides in the MPI/flight
stream. Positions use bit-packed quantized values (`netutils::read_vector`,
`UNPACKS`). Weapon and armor context
is in [06-ballistics-and-armor.md](06-ballistics-and-armor.md).

**Countermeasures.** Each flare and each chaff charge is its own projectile in
the replay, with the same object kind as a rocket. It names its owner unit and
its launcher, a weapon BLK `gameData/Weapons/rocketGuns/countermeasure_*.blk`.
Data from a 2.59 4v4 jet battle (708 releases) and a client air duel (1,072
releases): [verified, 2026-10]

- The launcher name does not tell flare from chaff. A "split" launcher holds
  a flare `bullet` (`bulletType` `flr`) and a nested chaff block
  (`countermeasures_launcher_chaff*`, `bulletType` `chff`).
- The life of the projectile tells the kind. The datamine `rocket/timeLife`
  is 4.4–4.5 s for a flare (1.8 s for the flares of a `_bol` launcher), 15 s
  for small chaff and 20 s for large chaff. A flare's `timeFire` (burn time)
  is the same as its `timeLife`. A chaff charge has `timeFire` 0. Of the
  releases that have a destroy time, 547 of 585 (server) and 1,046 of 1,048
  (client) last their flare or chaff life to ±0.6 s. The other releases have
  no destroy time in the replay.
- A chaff-only launcher (`..._only_chaff_large`) gave only 20 s lives. A
  `_bol` launcher gave only 2.0 s and 15 s lives. Thus the short life is the
  flare and the long life is the chaff.
- The same `rocket` block of a flare also has `smokeActivateTime` 5 s and
  `smokeTime` 20 s. Their effect on the visible trail was not checked.
- The low word of the weapon reference counts the dispenser groups of the
  aircraft (for example 0 to 6 on a Mirage 2000-5F).
- The countermeasure states in the flight-model sync (a count of up to 2
  records of two bytes, then one byte) were empty in all 21,583 aircraft syncs
  of one server battle. Recent client replays do send them (see the
  flight-model sync above).

**ECS (type 6).** ECS packets define entities, templates, and components, and
carry incremental per-entity updates. `wrpl-inspector`'s `ecs2` package decodes
this wire format. Key points:

- Components are named by hash. `WrplReplayParser` loads hashes from templates
  and, where needed, from `char.vromfs.bin` (see
  [02-file-formats.md](02-file-formats.md)).
  [wrpl-inspector](https://github.com/maxsupermanhd/wrpl-inspector)
  ships the same table as `ecshashes.json`: a `components` map (186 entries,
  `hash -> type name`, for example `0xbf9bf563 -> net::Object`) and a
  `dataComponents` map (`hash -> {name, comp}`, for example
  `0x6c81acdd -> {name:"eid"}`).
- Some ECS snapshots are LZ4-compressed.
- Field tables use an `IdFieldSerializer` (32-field and 255-field variants). A
  field size is a 3-bit selector into `[0, 1, 8, 16, 32, 64, 96, 128]` bits; a
  selector of 0 means a varint size follows. The `idfieldserializer` package in
  wrpl-inspector confirms this table. It also shows both variants start
  byte-aligned: the 32-field variant reads a `uint16` offset then a compressed
  bitmask, and the 255-field variant reads a `uint16` offset then a `uint16`
  where the low 12 bits are the field count and the top 4 bits are the
  bits-per-index.
- An entity id (`eid`) carries generation bits, because the engine recycles
  index numbers. Parsers keep the full `eid`, not the bare index.
- ECS carries the domain identity: a unit `uid`, an owner `playerId`, the unit
  class or mission name, and the loadout in a `*StorageComponent`.

**Other in-packet compression.** LZ4 covers ECS snapshots as noted above.

### 2.4a Ground vehicles, cameras and missiles

Data for the three blocks below: 20 server replays of game 2.59 (version
`0x00018C1C`): combined-arms battles of 8v8 to 4v4, naval 3v3, jets 4v4,
arcade tanks and air duels, 294 MB of packet stream. [verified, 2026-10]

**Ground vehicle sync 0xF074.** [verified, 2026-10]
- 0xF073 does not occur in server replays of 2.59, 2.61 or 2.63. 0xF074 occurs in all ground
  and naval battles.
- The payload starts with a varint, the bit size of the sync (2 bytes in
  187,012 packets). Then follow a `uint16` first uid, a `uint16` end uid
  (exclusive), a `float` server time in seconds and a `uint16` that is
  always 0.
- Then, for each uid, a bit tells if a record is present. The record has a
  weapon count, a delta-compressed vehicle state, an optional aim point and
  an optional weapon-state list.
- The state uses Dagor net delta compression with 32 history slots and a
  13-bit packet number, stored as the low 8 bits and then the high 5 bits
  [verified, 2026-12]. A full state comes as plain bytes. A partial state is
  the XOR of a base state and an "rle0ki" stream.
- The rle0ki stream is a list of 4-bit codes, low nibble first, and ends
  with a parity byte (222 = both nibbles of the last byte are used, 111 =
  only the low one). The unit is 2 bits. A code is two units: the first
  picks the kind, the second is its argument. Kind 0 is 3 to 6 zero units,
  kind 3 is 7 to 10 zero units, kind 2 is one literal unit, kind 1 is one
  literal unit followed by a second code of two literal units (when the
  first literal is 0 and the second code is 0, that code is 39 zero units
  instead). So the byte 0xFF is 40 zero bits. In one 2.4 h naval battle
  0xFF was 47 % of all stream bytes; a stream was 53 bytes on average and
  decoded to 168 bytes (4.83 M streams). In one ground battle the averages
  were 19 and 60 bytes (0.83 M streams). [verified, 2026-11]
- The packed position in the state is two `uint32` a and b: 22-bit x
  (a >> 10), 20-bit y ((a & 0x3FF) << 10 | b >> 22) and 22-bit z
  (b & 0x3FFFFF). x and z map to ±36,000 m, but y maps to −100 to +7,900 m.
  That y is relative to the level `water_level`: add `water_level` to get the
  world height (ground units only, see `07-terrain-maps-and-missions.md`). A
  reader that leaves out the −100 puts each ground vehicle 100.0 m too high.
  [verified, 2026-12]
- A bit before the state tells if it is delta-compressed. A compressed state
  is a block with its own length. A reader can skip a state that it cannot
  decode, or whose base packet is missing, and still read the aim point, the
  weapon-state list and the seeker block after it. An uncompressed state
  comes inline, aligned to a byte, with no length. The reader must decode
  all of it, to the end of the target-designation list, to find the next
  field. No uncompressed state occurred in 1,014,619 0xF074 packets of 68
  server replays. [verified for the compressed state, 2026-10; the
  uncompressed layout is from the decompiled reader and was not seen]
- The weapon-state list (after the aim point, when its flag bit is set) has
  one record per weapon of the record's weapon count: a bit, and if it is
  set a `uint8`, two `float`s, a `uint8` count and that many `uint16` values
  (rounds left per ammunition type in the decompiled reader). The `uint8` has
  the loaded ammunition type in the low nibble and the next one in the high
  nibble. The first `float` is the server time at which loading started, the
  second the time at which the weapon is ready. The start also moves when no
  round is used, so it is not always the last shot. So a record is
  1 bit, or 81 + 16 × count bits, not byte aligned. Ships have many weapons,
  so these records make up much of a naval sync. [verified, 2026-12: a reader
  that skips whole records by these sizes gave the same output as the
  field-by-field reader on 115 server replays of `0x00018C2D`]
- The state holds a spawn byte, heading, pitch and roll (`int16`), the
  position, the velocity (`int16`, ×100/32767 m/s), the angular velocity
  (`int8`, ×π/127 rad/s), the two track speeds (`int8`, 0.1266 m/s per unit),
  steering, throttle (127, 0 or −127), engine speed (`uint8`), flags, and one
  record for each weapon. The velocity agrees with the position change: median
  error 0.00 m/s (n = 21,765).
- Axes of the state (game 2.61): the velocity is in world axes (x, y up, z).
  The heading `int16` is ×π/32767 rad, and the hull points along
  (cos h, 0, −sin h). The second angular-velocity component is the yaw rate
  (it equals the change of the heading over time). The gun direction of the
  camera message 0xF0CC has the yaw heading + turret yaw (median 0.14°,
  n = 545, one tank). [verified, 2026-11, 1 battle]
- The weapon record holds a "disabled" bit, the barrel heat (`uint8`), and the
  turret yaw and elevation in degrees relative to the hull (`int16`,
  ×180/32767). The turret yaw agrees with the gun direction of the camera
  message minus the hull heading: median 0.31° (n = 24,689).
- After the two `int16` angles the turret record has two more bytes. The
  client reads them as signed `int8` ×180/127° (yaw, then elevation). It
  stores them as the turret angles and turns the turret toward them, taking
  the short way (the difference is wrapped to ±180°) at the traverse speed.
  In real data the byte yaw follows the `int16` yaw (median difference 0.7°,
  99th percentile 12–15°). So a tool that changes the turret angles must
  change these two bytes as well: if it only changes the `int16` values, the
  client still turns the turret toward the old byte angles. [verified in the
  decompiled reader and the data, game 2.61, 2026-11; the in-game effect was
  seen once]
- The `int8` pair is the current turret direction and the `int16` pair is the
  commanded one. While a turret turns, the byte yaw is a median 5.8° behind.
  In all 8 shots where the two differed by more than 3 to 4°, the bullet left
  along the byte yaw (0.4 to 2.6° off, against 1.8 to 16.9° for the `int16`
  yaw). With the turret at rest the `int16` pair is the finer value (0.05°
  from the bullet). [verified, 2026-12, 73 ground battles]
- Each weapon record uses the weapon's own traverse speeds, and the client
  sets the angles at once (a jump) when the turn would take too long.
  Secondary mounts that sit on the turret (an ATGM launcher, a commander
  sight, roof machine guns) hold angles relative to the turret, inside their
  own limits. On a BMP-2 the launcher yaw stays in −15..37° and the
  commander sight in about ±42°, while the cannon record swings ±150°. If a
  tool writes the turret yaw into these records too, they turn at other
  speeds, hit their limits and jump. [verified in the data and the
  decompiled reader, 2 BMP-2, game 2.61, 2026-11; the in-game effect was
  seen once]
- The turret follow rule in numbers: per weapon record the client takes
  t = |wrap(drawn angle − byte angle)| / speed, with speed = the weapon's
  `speedYaw` / `speedPitch` from the vehicle file (read in game as exactly
  24.0, 30, 90, 90 for the four mounts of a Leopard A1A1 and 15.7, 5.0 for
  a Ha-Go). If t > 1 s it sets the angles at once; if 0.1 s < t ≤ 1 s it
  turns at up to 2× speed (1 + (t − 0.1) / 0.9); else at speed. A replay
  that turns the turret over the hull faster than `speedYaw` therefore
  shows a turret that lags and then jumps (a Ha-Go commanded at 60°/s: 54
  jumps in 20 s, drawn rate up to 489°/s), or one that turns at up to twice
  its real speed with a steady lag (a Leopard at 45°/s: 22° behind). At
  0.75× `speedYaw` the drawn turret follows smoothly (18 and 12°/s: no
  jumps, drawn rate within 0.6°/s of the commanded rate for 90% of
  records, lag 2.6–4.7°).
  Real players' records can show turret-over-hull rates of about 1.5× to
  2.5× `speedYaw` (traverse modifications and crew skill, and the hull
  turning under a stabilised turret). [verified, game 2.61, hardware
  breakpoints in the reader during replay playback + decompiled reader,
  2026-11]
- Hull pitch and roll: the pitch `int16` is ×90/32767°, nose up positive (a
  fit against the ground slope gave 2.02 for the ×180/32767 scale). The roll
  `int16` is ×180/32767°, positive when the right side of the hull is higher
  than the left. [verified, game 2.61, fit of 75 vehicle lives of one battle
  against the ground slope: factor 1.06 for roll and 1.01 for pitch, 2026-12]
- The first `float` of the weapon-state list is often called the last-shot
  time. See above: it is the start of the loading. A present ammunition record can have `ready == 0` after a
  positive last-shot time; the meaning and validity of that zero are not
  established, so do not assume it is a usable ready timestamp. The low nibble
  of the ammunition byte was the fired type in 1,288 of 1,289 shots.
- The aim point has four `float` values: the negative world yaw of the aim in
  degrees, the aim pitch in degrees, and two distances to
  the point below the aim. The two are equal on tanks (694,943 of 694,943) and
  almost always different on ships (2,142,953 of 2,143,517). Values above 10,000 m have been observed; that is not a
  maximum. It is present only while a player is
  in the vehicle. The "player in vehicle" bit goes to 0 about 10 s after the
  kill (median, n = 52).
- One state bit goes to 0 in 100 ms or less after the kill (66 of 70 kills).
  The engine speed goes to 0 at the kill (70 of 70).
- The spawn byte holds two 4-bit counters. Both increase at each new spawn of
  the same player (51 of 51).
- Most states repeat: on an 18-minute ground battle, only 399,499 of
  1,628,054 vehicle states (24.5%) differed from the previous state of the
  same vehicle. A tool that stores only the changes keeps the same value at
  each time. [verified, 2026-10]
- For one battle, the server replay and a client replay agree on units,
  kills and hits for the time that the client replay covers. A client replay
  ends early when its author leaves the battle. [verified, 2026-10, 48
  battles]
- From game 2.61 on the drive block (the bit before the two track speeds) holds
  one more bit after the four `int8`. The client reads a sensor list only
  when the sensor count is 1 to 4 (the `uint8` after the records too), the
  countermeasure records only when the count is 1 or 2, and the designation
  records only when the 4-bit count is at most 8. With these rules all
  39,385,626 vehicle states of 115 battles (ground, naval, air and server
  replays) read to the last byte; a reader without the drive bit and these
  rules read 5.6% of them. The client reads nothing after the designation
  list. The padding bits of the last byte are not always 0 (5.7% of states).
  [verified, 2026-11; from the decompiled client reader]
- Ships use the same record. Their state adds a ship block after the engine
  byte. After the ship block a ship sends 2 bits (always 0), then the same
  tail as a tank: the turret-angles bit, the "player in vehicle" bit, one
  weapon record for each weapon, the sensor count, the countermeasure count
  and the 4-bit designation count. All 233,534 ship states of 3 naval
  battles decode to the end. A ship sends no alive bit: the 2 bits are 0 on
  every live ship. [verified, 2026-10]
- The same holds on version `0x00018C2D`: all 7,123,083 ship
  states of 5 naval battles (arcade, realistic, coastal boats, enduring
  confrontation) decode to the last byte when the reader takes exactly 2
  bits after the ship block, both 0, before the turret-angles bit. A reader
  that takes the 3 bits that a tank sends there (2 flag bits and the drive
  bit) misreads 40 to 85% of the ship states of a battle. The 2 bits are
  bitwise the same as the drive bit and the sub-vehicle bit of a tank with
  both at 0, so the data alone does not tell which pair the ship omits.
  [verified, 2026-11]
- Naval random battles use `gamedata/missions/cta/ships/` missions on
  `avn_*` levels and on `dover_strait`, `midway`, `guadalcanal` and
  `air_denmark`. An `*_N2M` mission (enduring confrontation) can run over
  2 hours. On it the `MPlayer` variable `dummyForSpawnDelayTimes` (id 30)
  is longer in the stream than a `uint16` vector reader takes (field size
  120 to 2,496 bits). It is a list of lists: `uint8` n, then n times {`uint8` k,
  k `uint16`}. This form reads every record to its exact size. [verified,
  2026-12]
- The ship block: [verified, 2026-10, 233,534 ship states]
  - Bytes s3 and s4 are always equal: the throttle (127 stop, 254 full
    ahead, 0 full reverse). Byte s5 is the rudder (127 centre). The four
    drive bytes of a tank are 0 on ships.
  - A bit c is 1 exactly when s1 or s2 is not 0 (11,949 records). While c is
    0, the three bytes w0 to w2 are 127. Probable: c is flooding and s0 to s2
    are water levels. They go up and down, and the hull goes down while they
    go up. Only destroyers and large boats set c. s0 starts to increase at
    the kill and goes to 255 while the ship sinks. The meaning of w0 to w2 is
    not known. [probable, 2026-10]
  - The list has one byte for each `transmission_NN_dm` part of the ship
    (18 of 18 ship types). 255 is intact, and the value decreases with hits.
    After the kill it is 102 or 40. Probably the health of each propeller
    shaft.
- The weapons of a ship: [verified, 2026-10]
  - The order is the weapons of the weapon preset first, then the
    `commonWeapons` of the ship. A Yugumo with 4 preset weapons sends 14
    records: 2 torpedo launchers, 2 mortars, 6 guns and 4 AA guns.
  - In a twin mount, only the first barrel sends angles.
  - The yaw is in degrees from the rest direction of the mount. The rest
    direction is 0, ±90 or 180 degrees from the bow. A mount that the player
    controls points at the aim within 2 degrees in 75 to 97% of samples.
  - The two aim bits are always equal: 1 when the player controls the mount,
    0 for an AI gunner. Ships send no barrel heat and no third angle.
  - The mount index of 0xD020 is the weapon index of 0xF074, and the angles
    are the same values in degrees.
- The reflection data of a ship holds all base variables 5 to 64, with the
  expected sizes and values. The variable ids go to 92 on fortifications, to
  140 (and 192, 193) on tanks and to 156 on ships. Tanks and ships share the ids
  67 to 129, but the ids from 132 up have other meanings on each, so decode
  those by unit type (see the variable list in 2.4b). Variable 72 changes to 1 at the kill (12 of 12). Variable 132
  changes to 1 20 to 60 s after the kill. [verified, 2026-10]

**Camera message 0xF0CC.** [verified, 2026-10] Ground vehicles and aircraft of
players send it in server replays (in 11 air simulator battles of 2.63 it is
2.4 million aircraft messages). Client air replays do not have it.
- It is an id-field message. Field 1 is the camera quaternion (x, y, z, w).
  The view direction is (0, 0, 1) turned by it. In the gunner sight it is
  0.26° from the gun (median, n = 3,892).
- Field 3 is the gun direction, not the camera direction.
- Field 2 is the camera position relative to the unit, in world axes. In the
  third-person view it sits behind the gun direction and above the unit (for
  example −8, 4, 3 m). [verified, 1 tank, 2026-11]
- Field 4 is the camera kind (29 third person, 39 gunner sight). Field 5 is
  the zoom.

**Gun angles 0xD020.** [verified, 2026-10]
- Gun mounts that an AI aims send this message: AI flak guns, and the mounts
  of ships.
- It has four 32-bit fields: a mount index, the yaw in degrees, the elevation
  in degrees, and an unknown `float`. The yaw and the elevation are equal to
  the next turret angles in the ground sync (0.00°, n = 2,235).

**Store sync 0xF11A.** [verified, 2026-10]
- It carries missiles, rockets and bombs. It does not carry gun shells. The
  client message 0xF0DB (`ShellsData`) has the same body (36,451 of 36,451 read
  to the last byte). [verified, 2026-12]
- Each record has a time tick in 1/48 s (0–42 ms after the packet time,
  n = 88,007).
- The velocity is three signed `int16` components, each multiplied by
  `2000 / 32767`, in m/s. It agrees with the change of
  position: median error 2.6 m/s, 0.8% of the speed (2.57 million steps of 3
  air simulator battles). [verified, 2026-12]
- Hit results name a missile as `index << 8 | generation`. In one battle, 15
  of 106 hit results named a 0xF11A entity.
- Body: a varint bit count, an align, then three lists (rockets, bombs,
  torpedoes), each a `uint8` count and its records. A record is: bit
  "SACLOS", bit "position only", `uint32` entity id (`index << 10 |
  generation`), bit "full position", then 3 `float` or the 64-bit packed
  position (22-bit x and z, 20-bit y, each scaled over ±15,000 m). Unless
  "position only": the tick (zigzag), 3 `float` (roll, heading in rad with
  the hull rule forward = (cos h, 0, −sin h), pitch in rad), the velocity
  (3 `int16`), the angular velocity (3 `int16`, full scale 15 rad/s; the first is
  minus the roll rate, the other two are the yaw and pitch rates in the axes of
  the missile [roll verified, others probable, 2026-12]), an optional varint, a `uint8` flag set and
  up to 4 varints (the first is the ticks since launch + 1), then for a
  non-SACLOS record a `float` "lost for" time, a bit, a `uint16` bit count
  and that many seeker bits; a SACLOS record has its own small block. All
  F11A bodies of one battle re-encode to the same bytes (2,447 packets).
  [verified, 1 ground battle, game 2.61, 2026-11]
- A ground ATGM (9M133 Kornet of a BMP-2M) sends one record every 2 ticks.
  Its speed rises about linearly from 74 m/s at launch to 315 m/s at 1.0 s,
  then stays at about 316 m/s (one 2.1 s flight). [verified, 1 flight,
  2026-11]
- In replay playback the client moves a ground ATGM along the recorded 0xF11A
  states. It does not steer the missile itself toward the launcher's aim. A
  written Kornet path with a 23 m sideways swing was shown swinging, while
  the launcher stayed aimed straight at the target. When a recorded path
  went into a hill, the missile stopped at the hill and stayed there. The
  later recorded states did not move it again. So the client still runs
  its own collision of the missile against the terrain. [verified in game,
  3 written replays, game 2.61, 2026-11]
- **Written rockets in playback (ground ATGM entity clones).** A replay can
  hold many extra rocket entities: each one an ECS creation of the `rocket`
  template with its own entity id, plus 0xF11A records. Observations with
  Kornet clones (about 1,550 drawn at once in one test, no frame-rate or
  memory change seen):
  - Records hold the pose: a rocket with zero velocity hangs still in the air
    at its recorded position, with the recorded yaw, pitch and roll.
  - Between records the client flies the rocket itself (thrust and gravity).
    With a record every 84 ms the rocket stays in place. With a record every
    250 ms it wobbles and sinks. A record far from the drawn position is not a
    snap: the client moves the rocket there over one to several seconds.
  - For about 15 to 20 s after the launch time in its creation, the rocket
    shows its burning tracer (flame, light on nearby ground). A burning rocket
    held near terrain drifts into it and is destroyed.
  - The client removes each rocket 35 s after its launch time, which is the
    weapon's `timeLife`.
  - Rockets created before the battle phase (before the first unit spawns)
    were not drawn.
  - Pose changes are not instant. A 180° turn is drawn as a turn through
    the side view over about 0.3 to 1 s.
  - Clones of other rocket entities of the same file (helicopter, plane and
    SAM rockets whose launching unit was removed from the file) were not
    drawn, also with the owner field set to a unit that is in the file and
    with records after the weapon's props registry entry. The cause is not
    known.
  [verified in game, game 2.61, 2026-11]
- **Written tank units hanging in the air.** Extra tank units (each an ECS
  `tank+player_unit` creation with its 4 module entities, its own uid and
  storage uid, and a record in every 0xF074 packet) are drawn at the recorded
  position and hull yaw, pitch and roll, also far above the ground or the
  sea. They hold that pose for minutes and show no name label.
  - A position change of more than about 50 m (between 47 and 60 m) is drawn
    at once: a unit stepped 120 m under the sea and back every 100 ms blinked
    at every step. Smaller changes are smoothed (next item).
  - How the client draws such a unit between records (lateral and vertical
    motion, Leopard 1, Ferdinand and Centauro classes, 0xF074 records about
    every 41 ms; fitted to video frames against a clock of 60 m jumps, rms
    0.6 m):
    - The drawn position follows the latest record, held from its packet
      time. There is no interpolation between records and no extrapolation.
    - Its desired velocity is (record − drawn) / 0.095 s. The speed is capped
      at about 51 m/s and the change of velocity at about 400 m/s². The cap
      is the same for slow and fast classes.
    - The velocity field of the record has no visible effect: units with
      velocity 0 in every record were drawn within 0.3 m of the same path.
    - Measured lags: 97 ms at a steady 5 m/s and 112 ms at 40 m/s. A ramp at
      80 m/s is drawn at about 51 m/s and falls behind. A 30 m sine with a
      period of 2 s (peak 94 m/s) is drawn with 71 % of its amplitude and a
      lag of 0.33 s.
    - Steps: 0.5 m reaches 90 % in 177 ms, 8 m in 311 ms and 24 m in 548 ms.
      Steps of 32 to 56 m did not finish within 0.6 s.
    - These times and limits run in replay time, not wall time. At replay
      speeds 0.125x, 0.25x, 0.5x and 2x the same fit holds in replay
      seconds (tau 0.094–0.105 s, about 50–52 m/s, about 375–406 m/s²,
      rms 0.6–0.9 m). The same constants taken as wall time fit 8 to 10 times
      worse. Speeds down to 0.125x play back normally.
    - A 90° hull yaw step is drawn within about 100 ms. Hull pitch and roll
      steps (15°, 45°, 90°) reach half of the change within one 60 fps frame
      and 90 % within about 30 to 250 ms. A step of the position along the
      view ray (3 m and 7 m) follows the position model above.
    - The turret yaw of the 0xF074 weapon record is drawn at once: a 90°
      step showed within one 60 fps frame, with no turn-rate limit. A
      positive turret yaw turns the gun to the hull's right, the same sense
      as the hull heading.
    - Lead compensation works. A record that holds the wanted position
      0.11 s ahead gave these rms errors against the wanted path (wanted
      speed up to 50 m/s): 8 m sine with a 1 s period 3.48 → 0.65 m; 20 m sine
      with a 3 s period 3.18 → 0.29 m; 10 Hz random walk 1.30 → 0.39 m;
      30 m/s ramps with stops 2.59 → 0.21 m.
  - The replay HUD timer changes only about every 0.3 s.
  - All 128 units of 128 different classes were drawn fully textured, the
    same as 8 units alone. Views from below show dark undersides.
  - Units of many different vehicle classes can be mixed in one file (64
    classes tested).
  - Frame rate in one test (1440p, all units on screen, about 85 m away): 64
    units 122 to 127 FPS, 256 units 41 FPS, 360 units about 57 FPS when most
    were small or off screen. Memory rose by about 0.6 GB for 256 units.
  - A server file writes one 0xF074 packet per tick with the records of all
    units, about 130 bytes per unit with a full state (131 KB at 1,024
    units). One tick can also be split into several 0xF074 packets with the
    same time, each covering its own disjoint uid range (`first` / `end`)
    of at most 400 uids. With 1,024 units in three such packets per tick
    all 1,024 units were drawn and held their pose without flicker. The
    frame rate was about 10 FPS with all of them on screen at 1440p.
  - Ways to hide such a unit and show it again, each drawn within about
    50 ms and reversible many times: a recorded position 30 km away, at
    y 7000 m or 120 m under the sea; unit flags (reflection kind 1 var 20)
    with the delayed bits `0x1000014`; an ECS destruction of its 5 entities
    and a new creation (same or new entity ids) followed by a unit-flags
    reflection object. A creation without that flags object stays unseen.
  - No visible change from: replication `grid_obj__hidden` = 1,
    `active` = 0, `grid_obj__fixedTmScale` = 3, the dead flag bits
    `0x80000c0`, or 0xF074 `alive` = 0 (no wreck drawn).
  [verified in game, game 2.61, 2026-11]
- **Replay end and length of an edited file.** [verified in game, game 2.61,
  2026-12]
  - Playback ends about 1 s after the MPI message `FadeToDebriefing`
    (0xF05D), not at the last packet. A file whose last packets come later
    still stops there.
  - Move that message to a later time and add 0xF074 packets after the last
    original tick (one every 41.5 ms, the server tick). Playback then runs to
    the new end, and the HUD shows the new length. One 29 min 48 s file
    (about 3.9 million unit records, 29 MB) played to its end at 2x.
  - A unit that gets no 0xF074 record in later ticks holds its last drawn
    pose. If an edit stops writing records, the units freeze; they do not
    vanish.
  - Each added 0xF074 packet must carry its own sync time (the float
    `time` field of the ground-sync header, in seconds). If every added
    packet repeats the time of the last original tick, the client skips
    small moves (units glide not at all). It still applies large jumps, so
    units only appear and disappear. With the correct time per packet,
    gliding works past the original end as before it.
- **Replay camera when a file opens.** A server replay opens in a free
  spectator camera at a fixed pose. This pose does not come from the file's
  packets. In one level it was 40 m above the ground with a pitch of -0.1 rad
  and an 80° horizontal field of view. Its height depends on the level (40.4,
  40.6 and 193.3 m in three levels); its x/z position and direction were the
  same. In one base file, when the first player in the roster spawned, the
  camera switched by itself to the third-person view of that player's
  vehicle; in another base file it did not switch and stayed in the free
  camera for the whole replay. If that vehicle's recorded state never changes, this
  camera stays fixed: about 8 m behind and 4 m above the vehicle, pitch
  -0.1 rad, steady to 1e-4 m. No message in the file was found that sets the
  playback camera pose. [verified in game with a debugger, game 2.61, 2026-11]
- **Replay camera buttons.** The replay bar has camera buttons 1-6 and
  R, F, C, A, H. The tooltips of 1-6 are: 1 "Default view" (F5), 2 "Switch
  to player's view" (;), 3 "Operator view" (L.Ctrl + F4), 4 "Fly by view"
  (L.Ctrl + F3), 5 "Wing view" (L.Ctrl + F2), 6 "Gun view" (L.Ctrl + F1).
  On a followed ground vehicle, "Gun view" puts the camera at the gun: the
  hull is out of the frame and only the barrel shows. "Player's view" stays
  in third person with an aim circle. The tank keys V, Shift and the driver
  view key did not change the replay camera. A synthetic L.Ctrl + F1
  (xdotool) opened the help screen, so a click on button 6 is the safe way
  to get the gun view. While the help screen is open, the replay is paused.
  [verified in game, game 2.61, 2026-12]
- **Hide the replay HUD.** Shift + Z in a replay hides the whole HUD, the
  replay bar and the chat included. [verified in game, game 2.63, 2026-12]
- **Files of 2.61 in client 2.63.** Client 2.63.0.50 (version `18c37`)
  refuses a `18c2d` file as recorded in an older version. With only the
  header version changed, the client crashed. Two changes were found: 0xD039
  class ids from `0x0C` up are one higher in 2.63 (one more class), and the
  mission object layouts are longer. The file plays when the 0xD039 records
  of all classes except 5, 6 and `0x0A` are also removed. The 2.61 layouts
  of 0xF074, of the ECS unit creation and of the unit reflection still work.
  [verified in game, 3 edited files made from one base file, 2026-12]

### 2.4b Spawns, ECS messages and damage state

**Unit spawns.** A unit spawn makes two records. [verified, 2026-10]

- First, an MPI message 0xD039 (`DeferredReplicatedObjectCreate`) to the
  global object `0x5802`. The payload is `00 01 00 cc`: a flag byte, a
  `uint16` record count of 1, and the class id `cc`. Class 5 is `FlightModelWrap`
  (aircraft). Class 6 is `IGroundModel` (tank, ship, fortification). For
  these two classes the payload is always 4 bytes (3,935 of 3,935). The
  record holds no unit id, no player and no vehicle name.
- Then, about 41 ms later (median, maximum 186 ms, 406 player spawns), the
  type 6 ECS creation (`0x24`, or `0x25` with LZ4) of the unit entity. 2,115
  of 2,120 unit entities had a 0xD039 of the same class in the 300 ms
  before them. Most 0xD039 records without an entity come in the batch at
  battle start (1,586 of 1,820).
- So "player X spawned vehicle Y as unit Z at time T" comes from the ECS
  entity, not from 0xD039. The entity components are:

  | Component | Type | Meaning |
  |---|---|---|
  | `uid` | `int` | Unit id (low 11 bits). The kill record and the flight stream use it. |
  | `unit__className` | string | Vehicle: `spitfire_f24`, `tankModels/fr_amx_m4`, `ships/jp_destroyer_yugumo`, `structures/ussr_122mm_m30`, or `dummy_plane`. |
  | `unit__playerId` | `int` | Player slot index: the order of the `player` blocks in the results BLK (13 of 15 in a battle with bots; a sort of the uids as text matches only when the battle has no bots). `-1` for a unit with no player. |
  | `unit__missionName` | string | Mission slot, for example `t1_player05_0`. A support unit adds a suffix, for example `t1_player05_0_support_0005cc01`. In random battles `t1_playerNN` has `unit__playerId` NN-1 and `t2_playerNN` has 16 + NN-1 (10 of 10 battles). The prefix is NOT the team: both prefixes hold both teams. Squadron battles use `t1_player01` to `16` for both teams; 2 of 8 had shifted slots, so read `unit__playerId` when it is present. [verified, 2026-12] |
  | `team` | `int` | Team. |
  | `unitType` | `int` | 0 aircraft, 3 tank, 5 ship, 8 fortification. |
  | `ownedByPlr` | entity id | The player entity. |
  | `unit_storage__aircraft`, `__tank`, `__ship`, ... | field table | Spawn data, below. |

- The entity template names the domain: `aircraft+player_unit`,
  `tank+player_unit`, `ship+player_unit`, `fortification`.
- At battle start each player slot of the mission (32 to 64 in these
  battles) gets a `dummy_plane` entity with a `uid`. A later vehicle of the
  same player kept that `uid` in 239 of 406 spawns and got a new `uid` in
  167. A `uid` is thus not fixed for a player. To name the vehicle of a
  `uid` at a time, take the newest unit entity with that `uid` that was
  created before that time.
- A flight-model sync can come before the ECS creation of its aircraft. In
  126 server and client replays, 106 aircraft had a sync before their
  creation. The creation came 20 to 223 ms after the first such sync. No
  sync named a `uid` between the destruction of its entity and the next
  creation of that `uid`. A tool that finds the aircraft of a sync by `uid`
  must keep these early syncs and give them to the next aircraft created
  with that `uid`. [verified, 2026-10]
- The kill check: in 261 of 261 kill records (0xF058) with a killer, field 2
  (killer vehicle) equals `unit__className` (without the `tankModels/` or
  `ships/` prefix) of the newest entity with the killer `uid` (field 4).
  This held for 172 tank, 62 aircraft and 27 ship killers.
- The storage component is an `IdFieldSerializer255` table. Fields: 5 spawn
  `TMatrix`, 6 unit name, 7 mission slot name, 8 loadout name (for example
  `spitfire_f24_rockets` or `custom5`), 9 skin, 13 owner player slot, 0x33
  weapons (count, then `launcher`, `bullet`, `count` per weapon; then the
  weapon modifications and flight-model modifications), 0x34 camouflage
  BLK, 0x40 custom weapons BLK.

**ECS packet ids (type 6).** The first payload byte is the packet id.
[verified, 2026-10]

| Id | Meaning | Share of stream |
|---|---|---|
| `0x20` | Entity message | 0.57% |
| `0x21` | Entity message, LZ4 body | 0.02% |
| `0x22` | Component replication | 0.14% |
| `0x23` | Component replication, LZ4 | 0.00% |
| `0x24` | Entity creation | 0.11% |
| `0x25` | Entity creation, LZ4 | 0.45% |
| `0x26` | Entity destruction | 0.01% |

**ECS creation, replication and destruction bodies (`0x22` to `0x26`).**
The layout follows the open Dagor `daECS/net` code (`connection.cpp`,
`serialize.cpp`). All 536,248 such packets of 115 battles of game
2.61 (server and client replays, all modes) read to the last byte, and a
re-encode of every read value gives the same bytes. [verified, 2026-11]
- The `0x21`, `0x23` and `0x25` bodies are raw LZ4 blocks (no frame header).
  The block inflates to at most 8 times its size.
- Creation: `uint8` count − 1, then for each entity: the entity id, a varint
  block size in bytes, and the block. The block starts with a varint template
  id. The server sends each template once, in id order: a varint-length name,
  a `uint16` component count, and for each component a varint server
  component index. The first time an index appears, a `uint32` name hash and
  a `uint32` type hash follow (both FNV-1a 32 of the name). Then come new
  object keys (zero-terminated string and a 10-bit key index, until an empty
  string), the count of sent components (`uint8`, or `uint16` when the
  template has 256 or more components), an align to a byte, and for each sent
  component a `uint8` step (the first is the index, later ones add step + 1)
  and its value. The block is padded to a whole byte.
- Replication (after a `int32` send time): `uint16` sequence, then repeated
  {bit 1, entity id, varint block size, repeated {bit 1, varint server
  component index, value}, bit 0}, and bit 0 at the end. The block size
  counts from the bit after the varint, so the block does not start on a
  byte boundary.
- Destruction: `uint8` count − 1, then the entity ids.
- Values are read by type: plain types at their size (`bool` is 1 bit),
  `ecs::string` zero-terminated, lists as a varint count and the items,
  `ecs::Object` as a varint count and per item a key (bit 1: a string, bit 0:
  a 10-bit index of an earlier key) and a `uint32` type hash with the value,
  `*StorageComponent` as a varint bit count and the bits. A multi-bit read of
  fewer than 32 bits, such as the 10-bit key index, takes a whole byte first
  and then the remaining bits.
- The component named `transform` has its own form: an "orthonormal" bit,
  then a 62-bit packed rotation and a scale bit (with a `float` when set), or
  nine `float`; then the position as three `float`.
- The store projectile types `Rocket`, `Payload`, `Bomb`, `Torpedo` and
  `Jettisoned` have a fixed layout: varint, owner and second entity id,
  `uint8`, two `uint32` (the second is a weapon reference), launch position
  (3 `float`), a quaternion (4 `float`), launch velocity, one more vector, two
  `uint8` (the second is the shell type), the release time (`float`), a
  `uint32`, two vectors, a `uint8`, a `float`, three bit blocks (`uint16` bit
  count, then the bits rounded up to a byte) and a tail: 16 bytes in 2.61 and
  2.63, 15 bytes in 2.59. [verified, 2026-12, 1,364 creation packets of four
  2.59 client replays]
- In one sample of battles, 38 component types and 328 named components
  occurred. The hashes that are not in the public table are named in "ECS
  components" below.
- The entity messages `0x20` and `0x21` (54% of the type 6 bytes): see below.

**Entity message bodies.** Each class writes its fields in order with the
plain bit stream rules (`bool` 1 bit, no alignment, varints in 8-bit groups,
int lengths and counts zigzag). The body starts on a byte and is padded
with 0. A `danet::BitStream` field is a varint bit count, an align to a
byte, then the bytes. All 1,121,669 messages of 115 battles of game 2.61
read to the end with the layouts below, and re-encoding the values gave the
same bytes. [verified, 2026-11]
- `EventSpawnBulletNetMsg`: 3 `bool`, 3 `uint8`, 2 `uint16`, 2 varints, a
  zigzag varint, position and velocity (`Point3` each), a `float`, the
  projectile props id (varint), a `uint8` bullet type, and a `uint32` that
  is sent only for some bullet types.
- `EventDamagePartKilledNetMsg`: local and global part id (`uint16` each),
  `uint16`. `EventDamagePartRestoredNetMsg`: the two ids, `float` HP.
- `EventShellVisualExplosionNetMsg`: `uint8`, props id (varint), `uint16`,
  `bool`, position, two 24-bit values, `bool`, `uint8`, `uint32`. The
  server sends about 46 more bits that the game client does not read.
- `0x5ef9d823` (unnamed, sent with each shell explosion): `bool`, two
  `uint32`, entity id, position, two `float`, an entity id list, a `Point3`
  list, an entity id list. The second `float` is the square of the first
  (63,016 of 63,016); the first is 0 for most shells, else 16 to 209, probably
  a radius in metres. [verified relation, 2027-01]
- `EventShipAddBreachNetMsg`: part ids, `uint32`, `uint16`, position,
  normal, `float`, `uint16`, `uint32`. `EventDoAmmoExplodeNetMsg`: 2 `bool`,
  position, 11 more 32-bit values.
- `EventOnUnitLaunchShellNetMsg`: 20 bytes. Offset 0 flags, 1 kind (0 bomb,
  1 rocket, 2 torpedo, `0xFF` other), 2 ammunition byte, 3 shell type (2
  bomb, 3 rocket or missile, 4 torpedo, 5 payload, 6 jettisoned), 4 bomb
  kind, 5 tube, 6-7 padding, 8 weapon key (`uint32`), 12 reload scale
  (`float`, 1.0 to 1.3), 16 launch time (`float`, battle seconds, 0 to 0.4 s
  before the packet). [verified for offsets 3, 8, 12 and 16, 4,992 messages,
  2026-12; the others from another parser]
- The weapon key is `trigger << 16 | index of the weapon in that trigger`.
  Triggers: 0 machine gun, 1 cannon, 2 additional gun, 3 rockets, 4 bombs, 5
  mines, 6 torpedoes, 7 air-to-ground missile, 8 air-to-air missile, 9 guided
  bombs, 10 fuel tanks, 11 boosters, 12 undercarriage, 13 airdrops, 14
  countermeasures, 15 towed decoys, 16 special gun, 17 smoke, 18 targeting
  pod, 19 + N `gunnerN`. So the ids 19, 20, 21 of 0xF01B are `gunner0`,
  `gunner1`, `gunner2`: guns and missiles of tanks and ship torpedoes use the
  gunner triggers. [verified for 3, 4, 8, 9, 10, 14 and 19 and up: their
  shell types agree in 4,992 launches, 2026-12; the others from another
  parser]
- `RiDestrDataUpdateMsg`, `RiDataSnapshotMsg`, `RiexSyncUpdateMsg`,
  `GlobalPropsRegistryInitial` and `GlobalPropsRegistryDiff` are one
  `danet::BitStream` each. `EventProjectilePhysStateNetMsg` and its partial
  form are a `uint8`, a `uint32` and a `danet::BitStream`.
- Inside `DasEventMsg`, `EventAmmoStowageNetSync.bs` is: zigzag stowage
  count, per stowage a bit and (when set) the `float` replenish time left;
  zigzag slot count, per slot a bit "empty", else the `uint8` ammo type, a
  bit "full", else the zigzag round count.
  `EventProximityVisualDamageNetSync.bs` is an `int` count, then per part an
  `int16` part id and a `Point3` in unit space.
- A replay writer can send `0x20` in place of `0x21`: the client takes
  both, and the LZ4 step is only a size saving.

**Notes for tools that remove entities from a replay.** [verified in the
data, 2026-11, 1 ground battle of game 2.61; not yet tested in the client]
- A template and a new component index are defined only once, inside the
  first creation that uses them, and template ids come in order. If a tool
  drops that creation, later creations of the same template cannot be read.
  It must give the definition to the next creation it keeps, and renumber
  the template ids in the order of first use. The same applies to the new
  object keys of a dropped creation.
- The MPI objects of a unit (ground model, aircraft, their damage state,
  weapons, emitters) use the extended uid `index << 10 | generation` of the
  unit entity, so they can be filtered by the entity id.
- In a ground battle, tanks are created hidden before they appear:
  `grid_obj__hidden` 1, `active` 0, and a `transform` far outside the map
  (about 29 km). A replication of `grid_obj__hidden` shows the tank at its
  spawn, and its 0xF074 states start then (15 s later in one battle).
- An automatic cannon (BMP-2, 30 mm) sends no `EventSpawnBulletNetMsg`. A
  burst is `GmDoStartFire` 0xF01B (field 1 = 19, field 2 = 0), one
  `UnitBulletRearm` 0xF0BD per round (barrel, ammo slot, rounds left; about
  123 ms apart), then `GmDoStopFire` 0xF01C (field 1 = 19), all on the unit
  object. The last-shot time and the rounds left of the 0xF074 weapon-state
  list follow the rounds.
- 0xF01B / 0xF01C pair by trigger id (field 1). In one ground battle every
  start had its stop (trigger 19 cannon: 44 pairs, median 266 ms; 21 ATGM: 9,
  median 754 ms; 20, 22, 23 too). The only open starts left were units that
  died while holding the trigger: a dead unit sends no 0xF01C. In playback
  the client keeps firing a trigger that is not released, until an 0xF01C
  for that id comes (or the replay ends). A built replay that keeps a unit
  alive past such a death must write the release itself. [verified, 1 ground
  battle + in-game look at a built replay, 2026-11]
- In replay playback the hit camera (X-ray inset) plays for a kill whose
  packet group on the victim has `UnitHitEffects` 0xF0E9 (offender key =
  the shooter's uid | 0x800), 0xF117, 0xF13A, 0xF04B, 0xF133, 0xF0C2, 0xF144,
  0xF0BC, the DVM pair, the crew `EventDamagePartKilledNetMsg` events and an
  0xF058 kill report. It showed the killed crew. That group had no
  `UnitHitAnalysis` 0xF15F, so the X-ray does not need it. Which of the
  others it reads is not isolated. [verified in game with a built replay,
  2026-11]
- A tank main gun (105 mm) shot is `GmDoStartFire` 0xF01B (field 1 = 19,
  field 2 = ammo slot), `UnitSingleShot` 0xF0B1 (fields 0, slot, 0) and
  `GmDoStopFire` 0xF01C, all in one millisecond on the unit object. About
  20 ms later `EventSpawnBulletNetMsg` goes to entity 1:1 with the muzzle
  position, the world velocity (m/s) and the shooter uid (5 copies for an
  APDS round, 1 for another slot). The 0xF074 weapon state gets the last-shot
  time, the ready time (about 7 s later) and the rounds of each ammo slot.
  When the reload ends, one `UnitBulletRearm` 0xF0BD per ammo slot gives the
  rounds left. [verified, 5 shots of one tank, game 2.61, 2026-11]
- At a kill, the unit reflection variable `killer` holds 64 raw bits that
  start with the killer's user id (`uint32`, little-endian; the same number
  as `userId` in the results BLK), then the killer uid | 0x800 and the
  killer's vehicle name. `dummyForDeathInfo` holds the same uid. The hit
  messages of the killing hit (0xF117, 0xF133, 0xF0C2, 0xF0BC, and 0xF0E9
  after 2 bytes) start field 1 with the offender's uid | 0x800 (`uint16`).
  [verified on one kill, 2026-11]
- **Death kind and crew at a kill** (unit reflection, sent about 40 ms after
  the kill). `dummyForDeathInfo` is `[9, reason, killer uid | 0x800, 0, 0]`
  for a ground kill by a ground unit (first value 8 or 12 also seen). Reason
  18 always came with `deathEffectFireAmmo` = 1 (an ammunition kill: the
  ammo parts were among the destroyed parts); reason 14 came without it
  (crew or fire kill). Reasons 16, 17 and 19 also occur. Most deaths also
  set `deathEffectOpenHatches`, `deathEffectFireTotal`,
  `deathEffectCutAttaches` and `scorched`. `fullExploded` was never set in
  30 ground battles. `dummyVarForCrewLayout` lists the crew in the order of
  the unit's `tankCrew` block; each entry is `[index, dead, 0, float]`,
  with dead = 1 for the crew members killed (it matched the crew part kills
  of two kills) and the float −1.0 for living members. [verified layout,
  probable meaning, 2 ground battles of game 2.61, 2026-11]
- Dropping `TextKillReport` 0xF058 does not remove all kill data. At each
  kill the stream also has player reflection updates (type 14): `guiState`
  2 → 3, the death and kill counters in `dummyForPlayerStat` (indexes 2 and
  3), `dummyForKillStreaksProgress` and `dummyForRoundScore`. It also has
  type 15 team `tickets` (−100 per ground kill) and `roundScore`. In one
  battle, 5 of 5 kills had these updates 40 to 90 ms after the 0xF058. A type
  21 (team visibility) flag was also set to 1 at 3 of the 5 kills and set
  back to 0 about 12 s later. [verified in the data, 1 ground battle, 2026-11]
- The spotted state of a ground unit is in its unit reflection object
  (type 1): bit `0x8` of `dummyForUnitFlags` (id 20) and bit `0x800000` of
  `lowRateUnitFlags` (id 21). The two bits change together (187 of 187
  changes). Each rise came with an 0xF037 `UnitDetected` naming the unit as
  `B` within 0.5 s (66 of 66). The rest of the 0xF037 entries came while the
  unit was already spotted. The bits clear 5 to 97 s later (median 15 s).
  Type 21 objects carry no unit id: in a squadron Domination battle they
  went to 1 only after some kills, never at a spot. [verified in the data, 1
  ground battle, 2026-11]
- `dummyForUnitFlags` (id 20) is the client's unit flags word. Values in
  server replays: `0x440004` at creation (unit not yet in play), `0x440000`
  after the spawn, bit `0x8` while spotted, `0x84400c8` / `0x84400c0` at
  death (bits `0xC0` and `0x8000000` added). Within one life no unit got bit
  `0x4` back. The client calls a unit "delayed" while `flags & 0x1000014` is
  not 0 (log line `unit delayed status changed uid:.. delayed:1`) and does
  not draw it. A replay that sets bit `0x4` again after the spawn hides the
  unit from every viewer and both teams until a later value clears the bit.
  [verified, 2.61 client static analysis + game log of a built replay,
  2026-11]
- Unit reflection object type 13 has one variable (id 2), the effect slots of
  the unit (layout: "Kind 13" below). It is a 32-bit 0 at creation, gets used
  slots after hits and one more at a kill, and starts again at 0 in a new life.
  Copying a unit's stream into a built replay without its kill carries the
  kill's entry along. [data verified in 1 ground battle, 2026-11]
- The spectator roster text comes from `scripts/replays/spectator.nut`
  (`getPlayerStateDesc`): a player in play whose `isDead` is true and who has
  0 deaths shows `spectator/player_connecting` ("Connecting"); a living one
  with `canBeSwitchedTo` false shows
  `multiplayer/state/player_in_game/location_unknown` ("Location temporarily
  unknown"). The native `isDead` is 1 unless the player's unit exists and has
  no delayed bit (`0x1000014`); then it follows the unit's damage state.
  `canBeSwitchedTo` also needs bit `0x80000000` of the flags clear. So a
  delayed unit makes its player read "Connecting". [verified, 2.61 client
  static analysis + game scripts, 2026-11]
- A tank's ECS creation carries `unit_storage__tank`, and the client takes
  the unit's uid and player from this blob, not from the ECS `uid` and
  `unit__playerId` components. Layout: `u16`, `u16`, `u32` uid, `u32` unit
  flags, `u8`, `u8` unit type, `u8` version, 12 floats (transform), four
  strings (`u8` length + bytes: class, mission slot, weapon preset, skin),
  `u8` army, `u8`, `u8`, `u32` player id. Two tanks with the same uid here
  give `duplicate allocation for unit uid:N` in the game log; the second one
  is never matched to its 0xF074 records, so it stays at its spawn point.
  [verified, game log of a built replay, 2026-11]
- The transform in `unit_storage__tank` is four rows of 3 floats: forward,
  up, side, then the position. The ECS creation value list of the same
  vehicle type differs between spawns (34 to 36 values): it is sparse and
  each value's step is the delta of component indices, so the lists can not
  be compared by position. [verified, 4 vehicle types in 2 battles, game
  2.61, 2026-11]
- Most of a tank's spawn creation data follows from the vehicle's game data
  plus a few match facts (eids, uid, player, team, slot, transform, tick,
  loadout, fitted modifications, options, skin). Regenerated from those,
  the whole `unit_storage__tank` table, about 30 ECS creation values and 108
  unit reflection (type 1) values came out byte-exact on 2,975 of 2,975
  player tank spawns (667 vehicle types, 80 battles). Rules found:
  - In the id-field table form of `unit_storage__tank` (55 fields), field 66
    is the constant bit string `0000100000000000000` (19 bits), with 3 more
    0 bits (22 bits) when the bit length of field 62 is not a multiple of 8.
  - Extinguisher: with `manual_extinguisher` fitted, count and max 2,
    extinguisher time min and max 2, crew busy time 5; without it 1, 4, 4,
    10.
  - `repair_system_state` = 16513, or 16521 (| 8) with `tank_tool_kit`.
  - The smoke-screen modification entity has count 3, and reflection
    `smokeScreenCount` is 3, when `tank_engine_smoke_screen_system` is
    fitted.
  - Reflection `lowRateUnitFlags` (id 21) = the vehicle type bit from
    `config/unittags.blk` in char.vromfs (light tank 256, medium 512,
    heavy 1024, tank destroyer 2048, SPAA 4096), plus the session bits
    `0x4000` and `0x800000` (spotted).
  - Reflection `supportPlanesCount` (id 49) = 1 when the vehicle or an
    applied modification effect sets `allowSupportPlane`. A modification
    applies its `effects` block when fitted and its `disableModEffects`
    block when not; `invertEnableLogic` swaps the two.
  - `repair_system_parts_id` = the `repairTanks` list of
    `config/damagemodel.blk`, then the vehicle's own `repairParts` block (an
    entry with a name already present replaces it in place, others are
    appended), kept only for parts present in the damage-model skeleton;
    each record is {local part id, global part id, `u16` unknown}. Some
    vehicles add skeleton parts after these with global id 65535; their
    order is not known.
  - 0xF074 state sensors: radar and tracker blocks first with sb 16 + i,
    then the rangefinder modification and laser beam riding with sb 32 +
    list index.
  Not derived: the ammo rack fill order on some tanks (F09A bits 67%),
  belt and pack round counts of autocannons and missiles (F074 rounds 77%),
  the smoke grenade mask in reflection type 25 (68%), the count of extra
  skeleton parts in F09A n (13%), `canReloadFromBox`,
  `repair_system_toolkit_count_max`. A replay whose unit carries only
  regenerated creation data (no copied unit) plays: correct model, name,
  ammunition count, crew count and X-ray, for a common and for a tier I
  vehicle with no spawn in the data, and the unit can move, turn hull and
  turret, fire and be killed. [verified, 2,975 spawns + in-game playback of
  built replays, game 2.61, 2026-11]
- Capture zones are type 5 objects, one index per zone in the mission's zone
  order (A, B, C in Domination). Variables: `armyNo` (id 2, owning team),
  `mpTimeX100` (id 67, capture progress from −100 to 100; team 1 drives it
  toward −100, team 2 toward +100), `conqTeam` (id 68, the team capturing).
  During a capture the server sends `mpTimeX100` about once a second;
  `armyNo` changes when the value reaches ±100. Checked against the decoded
  unit positions: in 71 of 73 updates a unit of the capturing team stood
  inside that zone. [verified in the data, 1 Domination battle, 2026-11]
- Team type 15 variable `tickets` (id 3) starts at the mission
  `scoreLimit` when the units spawn and is resent once a second while a
  team bleeds. [verified in the data, 1 Domination battle, 2026-11]
- Player type 14 variable `uid` (id 2) is a 720-bit blob: the user id
  (`uint64`, little-endian), then the player's name as a NUL-ended UTF-8
  string, then other data. Variable 5 is `clanTag`, 6 `title`, 42
  `squadronId` (one value per squad side in a squadron battle).
  [verified in the data, 16 players of 1 battle, 2026-11]
- The kill record 0xF058 field 10 is the killing projectile's `bulletName`
  from the vehicle's weapon data (for example `30mm_UBR6` for a 30 mm
  APDS round, `152mm_9m133` for a Kornet), not the weapon name. [verified,
  2 kills, 2026-11]
- When a capture stops (the capturer leaves the zone), the server sets
  `conqTeam` to 0 and sends `mpTimeX100` moving back toward 0 (−17 to −13
  in one second in one case). [probable, 1 sample, 2026-11]
- A ground ATGM launch (BMP-2M, Kornet): `GmDoStartFire` 0xF01B with field 1
  = 21 on the unit object, and `EventOnUnitLaunchShellNetMsg` to the unit
  entity with the weapon reference and a time of (launch tick − 1) / 48.
  About 21 ms later the `rocket` entity is created. Its `rocket_component`
  holds the props id, the owner unit entity, the weapon reference, the
  position, a quaternion (x, y, z, w) that turns +X onto the flight
  direction, the velocity (about 75 m/s at launch), an up vector and the
  launch time (tick / 48). The launcher weapon state in 0xF074 loses one
  round, and its ready time is 0.47 s after the launch. A cannon round and
  an ATGM launch each come with a `DasEventMsg` `EventAmmoStowageNetSync` on
  the unit at the shot time: slot 0 holds the cannon round count (one less
  per round), and an ATGM slot becomes empty at the launch. The 0xF0BD of a
  round comes about 21 ms after its stowage sync. [verified, 1 burst and 1
  launch of one BMP-2M, game 2.61, 2026-11]
- On a BMP-2M the weapon records are: 0 cannon, 1 coaxial machine gun (0,
  0), 2 ATGM launcher (yaw 0, pitch = cannon pitch + 1.1°), 3 grenade
  launcher (cannon yaw, cannon pitch − 0.3°), 4 commander sight (0, 6.3°),
  5 (0, 0). `GmDoStartFire` field 1 = 23 with 0xF0BD weapon 3 is the AGS-30
  grenade launcher, not the ATGM. [verified, 1 BMP-2M, 2026-11]
- On a BTR-90 (`ussr_btr_90_2004`) the 0xF074 weapon records are 5: 0 the
  30 mm cannon, 1 the Kornet launcher (yaw 0, pitch = cannon pitch + 1.2°,
  pitch limits −5° to 10°), 2 the AG-30 grenade launcher (cannon yaw and
  pitch), 3 the PKTM machine gun (0, 0), 4 the commander sight (0, cannon
  pitch). The Kornet launch is `GmDoStartFire` field 1 = 21, the 30 mm
  is 19. [verified, 2 BTR-90s in 2 battles, game 2.61, 2026-11]
- Hard-kill active protection (APS). A unit with it has the ECS template
  `tank+unit_aps+player_unit`. `unit_aps` replicates `aps__rearmState`,
  `aps__timeToRearm`, `aps__shotCountRemain` (one count per module),
  `aps__timeToReady`, `aps__demandAngles` and `aps__engaged`. An
  interception is one 20 ms packet group: MPI 0xF121
  `ActiveProtectionSystemTriggering` on the defender (field 1 the module,
  field 2 the world intercept point), the threat's
  `EventShellVisualExplosionNetMsg` (killer field 2047 = none) and
  `0x5ef9d823` at its last point, the rocket entity destroyed 20 ms later,
  and the warhead's blast on the defender (hit messages and a `DasEventMsg`
  `EventProximityVisualDamageNetSync`). After it, `aps__shotCountRemain`
  drops by one and `aps__timeToReady` is the battle time + the reload time.
  When the APS stops a cannon round, the shooter gets 0xF132
  `ShotFailedApsWorking` in the same millisecond. [verified, 2 real
  rocket interceptions in 2 battles, game 2.61, 2026-11; the cannon-round
  case seen once]
- The Trophy on the Merkava Mk.4M and the Leopard 2A8 has 2 modules (0xF121
  field 1 = 0 or 1), so `aps__shotCountRemain`, `aps__timeToReady` and
  `aps__engaged` are 2-entry lists. [verified, 2 battles, game 2.61, 2026-11;
  game files: 3 shots per module, reload 1.5 s]
- Replay playback does not run the APS. In playback the client gives every
  unit the remote-proxy network role, and the APS update returns at once for
  that role; only a unit with authority detects, engages and sends 0xF121.
  The client only plays the recorded 0xF121 effect, the recorded rocket
  end and the replicated APS state. So a replay shows an interception only
  if the file holds one. [verified in the decompiled client 2.61, 2026-11;
  not tested in the client]

**ECS entity messages (`0x20`, `0x21`).** These carry the game's network
events. [verified, 2026-10, 51,157 messages]

- Layout: the id byte, the entity id (2, 3 or 4 bytes, see below), one
  byte with the message class id in the high bits, then the message body.
  For `0x21`, the body is one raw LZ4 block.
- Entity id: read a little-endian `uint16`. If bit 0 is 1, it is the 2-byte
  form: index = value >> 2, generation = bit 1. If bit 1 is 1, a generation
  byte follows (generation = byte + 2). Else a second `uint16` follows
  (4-byte form). 39,812 messages used the 2-byte form and 11,345 the 3-byte
  form. The index equals the MPI extended uid of the same unit shifted right
  by 10.
- Class id byte: the top `n` bits are the class id, the next bit is an odd
  parity bit of the class id, the rest is padding. `n` is the bit length of
  the larger of the two counts in the type 8 packet. There are 50
  server-to-client classes in 2.59, 52 in 2.61 and 56 in 2.63, so `n` is 6 in
  all of them.
  The parity bit was correct in 51,157 of 51,157 messages.
- The class id indexes the server-to-client message hashes of the type 8
  packet, sorted in ascending order. The type 8 payload is a `uint16` count,
  then that many `uint32` hashes, then a `uint16` count of client-to-server
  hashes. The client-to-server hashes come first.
- A message hash is the 32-bit FNV-1 hash (not FNV-1a) of the class name.
  An ECS event sent on the network has the class name of the event plus
  `NetMsg`. Most server-to-client names were found, for example
  `EventDamagePartKilledNetMsg` (`0xd9bb0dac`), `EventSpawnBulletNetMsg`
  (`0x9503de54`), `DasEventMsg` (`0x9aae167c`).
- The largest classes by bytes: `DasEventMsg` (9,311 messages),
  `0x5ef9d823` (unnamed, 3,616), `EventSpawnBulletNetMsg` (4,890),
  `EventDamagePartKilledNetMsg` (13,627), `EventShellVisualExplosionNetMsg`
  (3,616), `EventRepairSystemNetSyncNetMsg` (6,314), `0x2a247962`
  (unnamed, 4,649), `EventOnUnitLaunchShellNetMsg` (3,661).

**Names of ECS message classes.** The release game does not keep the class
names of network messages: the engine sets the name to null in release
builds. Only the hash is in the type 8 packet. A name can be found when the
game keeps the name of the event, because the class name is the event name
plus `NetMsg`. Engine classes keep the name of the engine source.
[verified, 2026-10]

- Engine names: `0x6c6b5b0a` `RiexSyncUpdateMsg` (server to client, one time
  at battle start, the body is a bit stream), and the client-to-server
  classes `0x7be55262` `ClientControlledEntityDasEventMsg`, `0xae9ad41f`
  `ClientDasEventMsg`, `0xc86d153f` `DasEventHandshakeMsg` and `0xfa420ecb`
  `ClientSQEventMsg`.
- New in 2.63: `0x2a8a8cef` `EventAimMemPointNetSkipLink` and `0xe879b3e4`
  `EventAimMemPointNetLinkedSlots` (both plus `NetMsg`; the event names are in
  the client). `0x517239f7` and `0xc15ae071` are also new and have no name.
  None of the four was seen in 31 battles of 2.63. [verified by hash, 2026-12]
- `0x0655c599` is `VACServerToClientMsg` and `0x38b3dd81` is the reply class
  `VACClientToServerMsg`: anti-cheat data, most probably of Viking, not of
  Valve Anti-Cheat (see [11](11-misc-game-info.md#anti-cheat-systems)). The first was seen only in client
  replays, to entity 1:1. Both classes are in the type 8 list of server replays
  too. [verified by FNV-1 hash; the client registers both in its VAC source
  file, static analysis of 2.61]
  - Body: a varint length, then that many bytes. 24 bytes come about once per
    60 s, 32 bytes around the large blocks. The large blocks have the same sizes
    in the same order in each battle: 27,272 (twice), 49,192, 69,672, then a
    minute later 27,272 (twice), 77,864, 208,936. So the bytes are not about
    the battle. [verified, 4 client replays of 2.59, 209 messages]
  - The bytes are encrypted: 8.000 bits of entropy per byte, no 8-byte block
    occurs twice in 2.3 MB, and blocks of the same size in two battles
    agree only by chance. A reader can skip the class. In the
    Linux client the handler passes them to an empty function.
- Probable names, from a hash search only: `0x2a247962`
  `RiDestrDataUpdateMsg` (to the global entity, all through ground battles,
  a bit stream with lists of object ids), `0x773e4201` `RiDataSnapshotMsg`
  (one per battle, at the start), `0x4a040d29` `SandWormSnapshotMsg` and
  `0xfbd8b78c` `BuravSnapshotMsg` (event modes, not seen). [probable,
  2026-10]
- More names, equal to the hash of the event name plus `NetMsg`: `0x0a428688`
  `EventTeamKill`, `0x000cad30` `EventOnShellToggleGuidance`, `0x4d9c3e6c`
  `EventRepairAssistantChanged`, `0x5c4d2cf3` `EventFinishAssist`,
  `0x24b3e5bf` `EventFuelLeakEffectStart`, `0x95b50dde`
  `EventShipRemoveBreach`, `0x772b7f0d` `EventBrakeTrack`, `0x2c334e83`
  `EventRocketSurvivedEngineVisualFxStart`, `0x9ef29d90`
  `EventOnGmFireTypeChangedChanged`, `0xf39b3b0f`
  `EventOnBombingZoneStateChanged`. [verified by hash, 2026-12]
- `0x5ef9d823` has no name. It comes at the same millisecond as each
  `EventShellVisualExplosionNetMsg` (3,616 of 3,616), with the same packed
  position.

**DasEventMsg body.** [verified, 2026-10, 9,311 of 9,311 messages]

- The body is one bit stream: a varint (7 bits in each byte, low group
  first) with the bit count, then the bytes.
- The bit stream starts with a `uint32` event type. The type is the 32-bit
  FNV-1a hash (not FNV-1) of the daScript event name.
- The event fields follow in the order of the declaration, with no
  alignment: `bool` is 1 bit, and a list is a varint count, then the items.
  The declarations are the `[event(..., routing=ROUTING_SERVER_TO_CLIENT)]`
  structs in `game.vromfs.bin`, `gamecommon/**/*.das`.
- Types seen: `0x68e53f5d` `EventAmmoStowageNetSync` (bit stream),
  `0xc3125684` `EventEngineOverheatDamage` (`bool start`), `0xb99f9703`
  `EventProximityVisualDamageNetSync` (`float3` position, `uint` projectile
  props id, bit stream), `0x589c510a` `EventFireSystemNetSync` (`bool`, int
  list), `0xcc8b46ca` `EventExtinguishSystemNetSync` (3 `float`, `int`),
  `0x93a6ec2c` `EventShipWaterNetSync` (`uint8`, float list), `0xba3383c0`
  `EventShipBreachesNetSync` (`uint8`, point4 list, int list, float list),
  `0x41d8dea8` `EventAmmoStowageNetSyncReplanishmentReset` (`int`, `float`).
- List shapes [verified, 2026-12; the meanings are not checked]: the
  `EventFireSystemNetSync` int list is triples (1,215 of 1,215), and a burning
  unit can have an empty list; `EventShipBreachesNetSync` has N point4, 3N
  ints and 3N floats (731 of 731); the `EventShipWaterNetSync` float count is
  even (953 of 953).
- The projectile props id is a small number that changes in each battle.
  Some ids have bit 27 set.

**Part killed and part restored.** [verified for the ids, 2026-10]

- `EventDamagePartKilledNetMsg` goes to the unit entity. The body is a
  `uint16` local part id, a `uint16` global part id, and two more bytes
  (the HP before the hit, see below).
- `EventDamagePartRestoredNetMsg` (repair) has the same two ids, then a
  `float` (the restored part HP fraction, for example 0.7 or 1.0).
- `EventRepairSystemNetSyncNetMsg` goes to the unit entity. Its body is 13
  bytes: `uint32` 0, `float` start delay, `float` remaining repair time in
  seconds, then one bit (`00` or `80`; in another parser the bit is named
  `repairWithoutModsOnly` and the first field is the toolkit count, not
  checked). [verified, 60,679 of 60,679
  messages in 80 ground battles of game 2.61, 2026-11]
  - When repair is pressed it sends delay 1.5 and remaining -1.
  - After the delay the remaining time counts down by 1 s each second and
    is sent about every 0.5 s. It reaches 0 at the same millisecond as the
    last `EventDamagePartRestoredNetMsg` of that repair.
  - This times a tank's field repair from the replay
    ([08 §3.8](08-vehicles-and-models.md#38-ground-field-repair-time)).
- The 2.59 part name list does not fit game 2.61 as is. In 2.61 replays the
  global ids were 6 higher from `transmission_dm` (2.59 id 912) on, and 8
  higher from `gun_barrel_dm` (2.59 id 1366) on; `engine_dm` (858) was
  unchanged. This matched the repair times of the restored parts. Build the
  list from the BLK of the same game version. [probable, 2026-11]
- The local part id is always smaller than the part count of the same
  vehicle in 0xF0C2 (7,942 of 7,942). On one vehicle a local id always has
  the same global id (2,123 of 2,123 pairs). The same global id occurs on
  many vehicles with different local ids.
- The last `uint16` is the HP of the part just before this hit, as a fraction
  × 65,535. So 65535 = a part with full HP, and 0 = a part that was dead
  already (a dead part that is hit again sends the message again, often
  several at one millisecond). Check: the first non-zero value after a repair
  to less than full HP was the restored HP in 204 of 258 cases (0.7 gives
  45875), and lower in the other 54, never higher. [verified, 93,521 messages
  of 112 battles, 2027-01]

**Part names.** The global part id is an index into a list of part names.
The game makes this list from `config/damagemodelparts.blk` in
`aces.vromfs.bin`. [verified, 2026-10, 2,123 of 2,123 pairs on 93 vehicles]

- Read the BLK in file order and go into each sub-block. Skip `default` and
  `default_v1`.
- A block with no sub-block is one part. Its name is the block name.
- A block with a `template` parameter is a numbered series. `name_#N#` gives
  the numbers 1 to N. `name#a:b#` gives the numbers a to b. The number of
  digits in `N` (or in `a`) sets the zero padding, so `#05#` gives `01` to
  `05` and `#2#` gives `1` to `2`. The number can be in the middle of the
  name (`body_#15#_front`).
- A block with sub-blocks is a group. Its name is not a part.
- Add `_dm` to each name. The global id is the list index plus 2. Examples:
  2 `body_dm`, 858 `engine_dm`, 912 `transmission_dm`, 1447
  `cannon_breech_dm`, 1524 `track_l_dm`, 1526 `track_r_dm`, 1629
  `commander_dm`, 1630 `driver_dm`, 1631 `gunner_dm`, 1652 `loader_dm`.
  The 2.59 data gives 5,076 names. The largest id seen in replays was 4,314.
- Each generated name was a node of the vehicle's `<model>_dm_skeleton`. The
  ids were the same in replays from three different servers. They change
  when the BLK changes, so build the list from the BLK of the same game
  version.
- The list for game 2.59 is in `data/dm_part_names_2.59.json`. The list for
  game 2.63 (5,131 names) is in `data/dm_part_names_2.63.json`. Ids moved
  between the two: 2.63 has 918 `transmission_dm`, 1456 `cannon_breech_dm`,
  1533 `track_l_dm`, 1638 `commander_dm`, 1661 `loader_dm`, 4338 `fuse_dm`,
  4539 `wing_l_dm`, 4549 `tail_dm`, 4697 `pilot_dm`. [verified, 2026-12]
- Build the list from the binary BLK. A JSON export that merges repeated
  blocks changes the order and gives wrong names for the high ids.

**Local part id.** Read the leaf blocks of `DamageParts` in the unit BLK in
file order, nested blocks included. Keep only the parts that the vehicle
model has. The local id is the index in this list. With the nodes of
`<model>_dm_skeleton` as the filter, all ids agree on 73 of 75 vehicles
(1,923 of 2,002 pairs). On the other vehicles the skeleton has a few hull
nodes that the damage model does not use. [verified for the order, probable
for the filter, 2026-10]

For game 2.61, the global ids built from the 2.61 `damagemodelparts.blk`
named the right parts for all 24 distinct part kills seen on one tank type
(crew, modules, ammo racks, fuel tanks). [verified, game 2.61, 2026-11]

**0xF13A.** Field 2 is the local part id of a part that is killed at that
time (12 of 12 on tanks, mostly crew). [verified, 2026-10]

**Parts from modifications.** A modification can add parts to the damage
model, so the local ids and the part count change with the fitted
modifications. On an M18 with the add-on armour modification, all local
ids were 12 higher than on an M18 without it (10 of 10 ids). The 12 parts
are the `ex_decor_*_dm` leaves of `DamageParts` before that position, which
the base `_dm_skeleton` does not have. Thus build the part list from the
model with its fitted modifications. Skeleton nodes that are not
`DamageParts` leaves (for example `antenna_dm` and many `ex_decor_*` and
`ex_lantern_*` nodes) are not parts. [probable, 2026-10]

**Repeated part kills.** The server sends the kill of a part again while it
stays dead. In the first group of messages for a part, exactly one has a
tail that is not `00 00`. After that the same part comes again with the tail
`00 00` about every 100 to 400 ms. One `engine_dm` came 104 times in 1.5 s,
probably fire on a dead part. One M18 had 220 part-kill messages for 10
parts. To count the parts that were killed, count each (unit, local id) one
time. [verified for the repeats, 2026-10]

**Reflection messages 0xF02D, 0xF0AA, 0xD136.** They share one layout.
[verified, 2026-10, 90,179 + 58,734 + 92 messages, no read error]

- 0xF02D: a flag byte. 1 means: a varint packed size, a varint raw size,
  and a zstd block that holds the rest. 0 means: the rest follows. 0.5% are
  compressed. 0xF0AA has no flag byte. 0xD136 always has flag 1 and comes
  with the full-state resend about every 90 s.
- The rest: a `uint16` count of objects. For each object: a `uint16` byte
  size, a `uint16` MPI object id (with a varint extended uid when the low 11
  bits are `0x7FF`), then an `IdFieldSerializer255` table of reflection
  variables. Table: `uint16` offset of the size codes from the table start,
  `uint16` with the variable count in the low 12 bits and the bits per id in
  the top 4 bits, the variable data, the variable ids (packed, just before
  the size codes), the 3-bit size codes.
- The object type is the object id >> 11: 0 aircraft (`FlightModelWrap`),
  1 ground model (tank, ship), 11 global, 12 and 13 effects, 14 player, 15
  team, 16 and 17 damage state of an aircraft and of a ground model, 22
  mission area, 25 weapons.
- All variable ids with their names are in "Reflection variable list" below.
  On tanks the largest is id 126 (1,344 bits).
- The damage-state objects (types 16, 17) send variable 3 (a flag byte, a
  `uint16` count, then the entries) and variable 4 (the
  decoration mask).

**Reflection variable names and coders.** Each variable is registered in the
client by a call that passes the variable meta, the persistent id, the name,
the flags and the bit count. The meta holds the id (`u8` at 0), flags (`u16`
at 2), bit count (`u16` at 4), name pointer (8), coder pointer (0x10) and
next (0x18); the value follows at 0x20. So all names and ids can be read
statically from the binary. [verified, game 2.61, 2026-11]

- Id ranges follow the class level: base unit variables 2 to 64, level 2
  (aircraft flight model, ground model) 67 to 129, level 3 (tank, ship) 132
  to 195. Tanks and ships share level-3 ids with different meanings; ship
  records carry ids 132, 133, 139 and 141 to 156, which tanks never send;
  tank records carry 192 or 193.
- More object types: 3 map object (visible flag + 3x4 float transform),
  4 temporary zone, 5 mission zone (capture, bombing, rearm, pickup),
  6 objective unit group, 8 timed objective, 9 and 10 units that send only the
  base ids (air and naval modes), 18 a handler stub (value always `STUB`),
  20 score and orders used, 21 team visibility. Type 11 objects: 0x5801
  respawn state, 0x5804 `GeneralState`, 0x5808 team Elo.
- Common wire forms: bool = 1 bit; strings = varint length + bytes; unit
  references = `uint16` object id (0xFFFF none); ECS entity ids are packed in
  16, 24 or 32 bits (bit 0 of the first `uint16` set = 16 bits; bit 1 set =
  one more byte; else one more `uint16`).
- Weapon type 25 variable 2: repeated {varint weapon index, varint n, n-bit
  ammo-part mask}, ended by varint 0xFFFF. Tank ground-model id 126 (1,344
  bits) is 24 x {`u8`, `u32`, `u8`, `u8`} rearm slots.
- Checked against 6.7 million records: 418 of 426 seen (type, id) pairs
  decode to their exact field size. The layouts of the other ones (types 12 and 13, the
  `GeneralState` custom state and the ship variable 148) were found later, see
  "Kind 12", "Kind 13" and "Still raw" below.
  [verified, 2026-11]

**0xF09A and 0xF0CB: unit part damage state.** They go to the damage-state
object of a unit (type 16 for aircraft, type 17 for ground models), always in
pairs at the same millisecond (0xF09A first). Both set the per-part HP that the
client draws (the X-ray part colours); a replay that leaves them out after a
hit shows no part damage. [layout from the 2.61 client's receive code (static
analysis); verified on 303,449 0xF09A and 272,055 ground 0xF0CB of 80 recorded
battles: every message reads to its last bit and writes back byte-exact,
2026-11]

- Both payloads are a LEB128 bit count, then the bits (MSB first per byte;
  `u16` values little-endian).
- 0xF09A (`DvmUnreliableHpReflectionData`): `int32` v. Transport: v > 0 = an
  LZ4 block (the rest of the bytes) that unpacks to ceil(v / 8) bytes; v < 0 =
  −v raw bits. These bytes end with a 96-bit trailer {`int32` s, `uint32`
  base, `uint32` cur}. Content: base 0 = a full state of s bits; base ≠ 0 and
  s ≥ 0 = XOR with the stored state number base; base ≠ 0 and s < 0 = ~s bits
  of 3-byte patches {`u16` byte offset, `u8` new byte} on state base. The
  client stores each rebuilt state (without the trailer) under cur and drops a
  message whose base it does not hold. In the data: 63,218 full, 24,714 XOR,
  215,517 patch; every base was found earlier in the same replay.
- 0xF09A ground state: `u8` ver, LEB128 n (parts), LEB128 m, n × {`u16` hp,
  1 bit}, m × {`u64`, LEB128} (m was 0 in all states), `u8` (ignored by the
  client). Index = local part id. hp: 65535 = full, 0 = destroyed; every
  0xF13A part kill (12,056 of 12,057) has hp 0 in the state of the same
  millisecond (latest 62 ms later). The bit is 0 on empty ammunition slots
  (the damage-model event stream's b0). ver = field 5 of the unit's last
  0xF030 spawn (7,682 of 7,682 states in one battle); the client skips a
  state whose ver differs from the unit's.
- **Aircraft (type 16) use the same layout** for 0xF09A and 0xF0CB: 152,554 of
  152,554 states of 2.61 and 2.63 read to the last bit. The part index is the
  leaf index of `DamageParts` in the flight model BLK, with no skeleton filter
  (2.63: hp 0 at the 0xF031 part for 2,890 of 2,902). n is often larger than the
  leaf count: the extra entries are probably external stores, with the bit
  cleared on release. 0xF0CB marks 2 and 3 also occur (3 only with hp 65535).
  [verified layout and index; probable extras, 2026-12]
- 0xF0CB (`DvmDamageDataForReferee`; 0xF13B uses the same reader, 135 of 135
  messages of client replays read to the last bit): `u8` ver,
  1 bit x, [x = 1: `i16` n2, `u16` unit id (0xFFFF none), n2 × (bit 0 | bit 1
  + `u16`); x was 0 in all messages], `i16` n, n × (bit 0 = default | bit 1, 4
  bits level, 2 bits mark). The client sets part hp = 0xFFFF for a default
  entry and level << 12 otherwise; only the high nibble of ver must match.
  Against the paired 0xF09A: same n and ver in all pairs; default exactly when
  hp = 65535; otherwise level = 0 when hp = 0, else max(1, hp >> 12), so a
  part that still has hp never gets level 0 (all of 3,309,559 non-default
  entries in 8 ground battles). Level and
  mark equal the damage-model event stream E entries of the same hit (99.9% /
  98.8% of 52,909 parts). Mark (0, 1, 3): in another parser 0 normal, 1 damaged, 2 cut off (not checked); parts killed by
  a hit mostly keep mark 0 (8,995 of 9,877).
- A dead ground unit gets no more pairs after the kill millisecond (its
  last state stays). A burning or damaged living unit gets small patches
  about every second while hp changes.
- At spawn the ground pair is a full state: 0xF09A with base 0, cur 1, ver =
  `unitVersion` + 1, hp 65535 on every part, the bit 0 on empty ammunition
  slots and on parts `<node>_dm` whose node an applied modification hides
  (`hideNodes`), else 1; 0xF0CB with the same ver, x 0 and n default
  entries. The part list (index = local part id) is the vehicle's
  `DamageParts` leaf blocks that exist in `<model>_dm_skeleton` (names
  compared case-insensitively), in block order; real states sometimes have
  extra parts after these. [verified, 2,975 spawns (bits exact on 67%, part
  list on the local part range), 2026-11]
- In replay playback a dead tank showed red destroyed parts in the X-ray when
  its kill carried 0xF0CB but an 0xF09A whose base was missing (not
  rebuildable); tanks whose kill carried no pair showed no per-part damage,
  even with the damage-model event stream. So 0xF0CB alone is enough for the
  dead X-ray. [probable, in-game looks at built replays, 2026-11]

**0xD039 batches.** A 0xD039 with bit 15 of the `int16` flag set holds a
zstd block (varint packed size, varint raw size). In server replays they come
about every 90 s and hold large objects, mostly `ObjectsGroup` (the map objects,
class 14 up to 2.61 and 15 in 2.63). [verified for the frame, 2026-10]

The payload is a `uint8` flag (0 in all server replays; 1 on the zstd batch that
a client replay holds every 60 s), a `uint16` count (bit
15 = zstd) and the records. A record is a `uint8` class id and its fields. The
class id is the position in the list of class names in ASCII order. In 2.61:
0 `Airfield`, 1 `BombingZone`, 2 `CaptureZone`, 3 `DMSquad`, 4 `ExitZone`, 5
`FlightModelWrap`, 6 `IGroundModel`, 7 `InfantryTroop`, 8 `InteractiveObject`,
9 `InteractiveObjectProxy`, 10 `MissionArea`, 11 `MissionDrawing`, 12
`MissionObjective`, 13 `MissionZone`, 14 `ObjectsGroup`, 15
`OrderPlayerProgress`, 16 `PickupZone`, 17 `RaceMode`, 18 `RearmZone`, 19
`RespawnBase`, 20 `Squadron`, 21 `UnitWinch`, 22 `Waypoint`, 23 `Wing`. In 2.63
`MissionModels` is new at 12, so the ids from 12 up are one higher.
[verified, 2026-12, by the object names in the records of 0, 3, 8, 12, 14 and
19, the empty records of 5 and 6, and the shift of 14 and 19 in 2.63; the
other names are from another parser]

#### ECS components (2.61 and 2.63, 2026-12) (type 6, 0x22-0x26)

All 20 name hashes that had no name are now named (FNV-1a 32 of the name; names from client strings and datamine templates) [verified by hash]:

| Hash | Name | Type, seen on |
|---|---|---|
| 07477738 | aps__timeToRearm | float, replicated only (counts down from 45) |
| 43f23139 | aps__rearmState | int 0/1/2, replicated |
| 175f954e | aps__timeToReady | FloatList, tank+unit_aps |
| 34bd8c00 | aps__demandAngles | Int16List |
| 67aa31b4 | aps__engaged | BoolList |
| 893de59e | aps__shotCountRemain | IntList |
| 80223126 | curFrameDt | float, every unit creation (~0.019) |
| fa3309f6 | curUnitTickDt | float, same value as curFrameDt |
| 93c0ddd6 | unit_storage__light_vehicle | storage blob, template light_vehicle (2.61 only) |
| d0545e1c | torpedo_program__diveDepth | torpedo (value 1) |
| de470071 | torpedo_program__magneticFuseSensitivity | torpedo (2000; 2.63 only) |
| 0ddbb81a | sound_point__near_dist | sound_point_constant |
| 6efc2f19 | sound_point__event_name | e.g. ground/ambient/radio_station |
| 932ce483 | sound_point__length | sound_radio_localized |
| 2e7180c1 / a389dcd9 / 5018b92c / f2245d7c | sound_area__use_height / __grid_step / __event_name / __area_names | sound_area |
| 5d66b208 / ae63f7f2 | emitter__intensity / emitter__material | envi_emitter_cylinder ("water") |

Templates seen (58): aircraft, tank, ship, fortification (each with +player_unit, +unit_aps, +cloth_wind), light_vehicle, simple_tank, simple_ship, unit_loader+rail_wagon, sync_player(+bot_player), rocket, rocket+arh_shell, bomb, payload, jettisoned, torpedo, damage_area, smoke, ammo_box_primary/secondary/special, extinguisher_ecs, medicalkit_ecs, toolkit_ecs, tank_smokescreen_ecs, ship_extinguisher_ecs/ship_toolkit_ecs/ship_smokescreen_ecs, destroy_ri_box_area, destroy_ri_sphere_area, destructed_model, ri_gpu_object, camera_fx, ecs_fx, sparks_short_circuit, lamps (lamppost_a/b/c, omni_light*, spot_light, aircraft_warning_light_red, tunnel_a_light_orange), sound_*, envi_emitter_cylinder, ad_water_supply_medium, msg_sink, server_load_stat.

172 components seen in total. Useful ones that the bank does not list yet (counts: creations + replications in 2.63 ground / 2.63 sim / 2.61):
- `killerEid` (unit; 0 / 92 / 2254): entity of the killer, set at creation of the dead unit's next entity. `unit__changedFromEid` (1333 / 420 / 5403): previous entity of the same unit.
- `supportForPlr` (2.61: 458 + 189 replications): player entity a support unit (drone, scout plane) belongs to. `ownedByPlr` is also replicated (1896 times in 2.61).
- `grid_obj__hidden` replicated (1441 / 643 / 5311): unit shown or hidden. `team` is replicated too (251 in sim).
- `mod__count`, `mod__total_count`, `mod__ownerEid` on the modification entities (extinguisher_ecs, medicalkit_ecs, toolkit_ecs, tank_smokescreen_ecs, ship_*): charges left, replicated at each use (1363 / 3690 / 13575). 4294967295 = unlimited. `modEids` on the unit lists them.
- `tank_engine__overheat` (351 / 296 / 1821 replications) and `tank_engine__isWorking` (91 / - / 138): engine overheat flag and engine on/off.
- `reloadedFromAmmoBoxCount` (IntList[3], replicated 106 / - / 479), `canReloadFromBox` (BoolList[3]), `reloadFromBoxTriggerGroupMask`; ammo boxes: `ammo_box__bulletCount`, `ri_extra__owner` (unit that placed it), `ri_extra__riSyncDesc`.
- Ships: `ship__repairBreachesRemainingTime` (932,112 replications in 2.61), `ship__unwateringRemainingTime` (121,794), `ship_cover_parts__*` (compartment ids, positions, water as Point4 per compartment, weight), `ship_breaches__*`, `ship_damage_control__presets / __priorities / __isPresetBased / __timePenalty`, `ship__pumpsPartId`.
- `smoke` entity: `smoke__pos`, `__radius`, `__time`, `__fx_time`, `__activate_time`, `__smokeFxName` (smokescreen_medium, ...), `__target_signature_type_flags`, `__transparent_for_thermal`. Every smoke screen with position and lifetime.
- `damage_area` entity (napalm, external ammo fire): `damage_area__pos1/pos2`, `__radius`, `__damage`, `__damageTypeId` (9), `__endTime`, `__vel`, `__fallVel`, `__burnFxType` (explosion_napalm_firespot, fire_ammo_external), `__seed`.
- `destroy_ri_box_area__bbox__bmin/bmax/itm`, `destroy_ri_sphere_area__pos/radius`: areas where the mission removes map objects.
- `server_load_stat__load` (float, 28,445 / 20,148 / 70,058 replications): server load, about once per second.
- `base_player_id` on sync_player (player slot), `buffered_hud_data` (25-27 byte blob per unit, replicated; not decoded), `unitVersion` (1, 16, 17, 32, 48: same two nibbles as the 0xF030 spawn counter), `repair_system_parts_hp` (Point4 per part), `extinguish_system_*`, `fire_damage__nextUpdateTime`, `torpedo_component`, `payload_component`.
Low value: ri_gpu_object__* (debris scatter), camera_fx__*, ecs_fx__*, lamps, sound_*.

#### More message classes (2026-12)

- New name: `0xf5e6b5c2` = `EventWarheadVisualExplosionNetMsg` [verified by FNV-1 hash; name token is in the 2.61 client]. 32 messages in 5 battles of 2.61. Layout already read: props id (varint), entity id, position, u16, float, 2 x u32.
- `0x5ef9d823`: still no name (all identifier tokens of the client and datamine tried with Event/Cmd prefix and NetMsg/Msg suffix).
- `0x2a247962`, `0x773e4201` stay "probable".
- DasEventMsg: every event type seen in all 204 battles has a name. Nine types: EventAmmoStowageNetSync, EventAmmoStowageNetSyncReplanishmentReset, CmdAmmoStowageForceReloadGun (15, 2.61), EventEngineOverheatDamage, EventExtinguishSystemNetSync, EventFireSystemNetSync, EventProximityVisualDamageNetSync, EventShipBreachesNetSync, EventShipWaterNetSync. No unnamed type exists in this data.
- **2.63 change in `EventSpawnBulletNetMsg`** [verified, 4,868 of 4,868 in 78 battles]: one new 8-bit field (varint or u8) after the second u16; value 0 in 4,865, 2 in 3. With it, all positions and velocities are sane; the 2.61 layout fails on every 2.63 message. The trailing u32 is sent only for bullet type 0 (4,848) and not for types 1 and 2 (20). In 2.61 it was the float -1.0; in 2.63 on airfield AA guns it is a float of 4,300 to 4,900 (probably fuse distance in metres; probable). The first u8 has the values 1, 17, 18, 33, 34, 49, 65, like `unitVersion` (probably the shooter's unit version).
- The 2.63 air sim replays hold no EventSpawnBulletNetMsg at all (0 in 11 battles).

#### Reflection variable list (2026-12)

Names, read from the 2.61 client registration calls (id name:wire form). Every id below was seen in the data and decodes to its exact size unless marked.

Base unit (kinds 0, 1, 9, 10): 2 dummyVarForCrewLayout, 5 dummyVarForMissionAddText (2 strings), 6 visualReloadProgress u8 (gone in 2.63), 7 briefMalfunctionState u16, 8 bombDelayExplosion f32, 9 delayWithFlightTime bool, 10 rocketFuseDist f32, 11 dummyForDeathInfo, 12 lastContactFrom vec3, 13 lastContactTo vec3, 14 lastContactTimeRel f32, 15 repairAssistee eid, 16 repairAssistant eid, 17 invulnerable bool, 18 enableGunners u8, 19 vulnerableByUnitUId int, 20 dummyForUnitFlags u32, 21 lowRateUnitFlags int, 22 unitState u16, 23 unitArmyNo u8, 24 stealthRadiusSq f32, 25 stealthArmyMask u8, 26 scoutStartTime f32, 27 scoutCooldown f32, 28 prepareRepairAssisteeTime f32, 29 nextUseArtilleryTime f32, 30 killer, 31 lastContactTime f32, 32 maskingFactor f32, 33 isAlternativeShotFreq bool, 34 isNeedRepairHelp bool, 35 prepareRepairAssistantTime f32, 37 prepareRepairCooldownsTime f32, 38 repairCooldowns bool, 39 fpvShellCameraControlEnabled bool, 40 curNightVisionMode int, 43 allowBailout bool, 45 extinguishAssistee eid, 46 extinguishAssistant eid, 47 prepareExtinguishAssistantTime f32, 48 isNeedExtinguishHelp bool, 49 supportPlanesCount int, 50 supportPlaneCatapultsFuseMask u8, 51 timeToNextSmokeScreen f32, 52 smokeScreenCount u8, 53 smokeScreenActived bool, 54 brokenTurretDriveJammedTime vec3, 55 brokenTurretDriveSpeed f32, 56 brokenTurretDriveMult f32, 57 isBreechDamaged bool, 58 hasModuleEffectsToRepair bool, 59 moduleEffectsRepairAtTime f32, 60 farthestExitZoneId int, 61 fuseModeIndex int, 62 lastBuildingTime f32, 63 crewStatMult f32, 64 enableCiwsGunners u8.

Aircraft (kind 0): 67 timeRepair f32, 68 repairTimer f32, 69 timeToRearm f32, 71 persistentAerobaticsSmoke bool, 79 brokenPropFlags u8, 80 wingBreakRnd u8, 82 extThrustMult f32, 83 timeToRefuel f32, 84 timeToSurrender f32, 86 isOnAirfieldAndCanRearmedVal bool, 87 persistentAerobaticsSmokeId int, 88 ignoreCollisionDamage bool, 89 childUnit eid, 90 parentUnit eid, 92 droppedPlaneYawPitch vec3, **93 dummyVarForCrashDeformImpacts** (new in 2.63, see "Crash and explosion marks" below).

Ground model (kind 1, tank and ship): 67 isUnderwater bool, 68 underwaterTime f32, 69 superArtilleryCount u8, 70 camoGamma f32, 72 scorched bool, 73 healingCrewPart u16, 74 timeToHealingCrew f32, 75 gunnerTargetingQuality f32, 76 gunnerTargetingSpeedYawMult f32, 77 gunnerTargetingSpeedPitchMult f32, 78 timeToRearmNextBullet, 79 timeToRearmNextSecondaryBullet, 80 timeToRearmNextRocket, 81 timeToRearmNextSmokeGrenade, 85 timeToRearmNextTorpedo, 86 timeToRearmNextBomb, 87 timeToRearmNextMine (all f32), 88 playAnimId int, 89 timeToRearmNextMachineGun, 90 timeToRearmNextCoaxialGun, 91 timeToRearmNextMortar, 92 engineBrokenCooldownTimer, 93 transmissonBrokenCooldownTimer (f32), 96 batteryCharge f32, 97 deathEffectFireAmmo, 98 deathEffectOpenHatches, 99 deathEffectFireTotal, 100 deathEffectBarrelDown, 101 deathEffectCutAttaches, 102 isOpticRaised, 103 moveSysTraceRI (bool), 104 stealthCharge f32, 105 stealthEnabled bool, 106 stealthAnimTimer f32, 109 maxSpeedMult f32, 110 maxPowerMult f32, 111 fullExploded bool, 112 currentTriggerNo int, 113 isSpawnCamper bool, 114 sensorsExRefl u8, 115 deathEffectDamaged bool, 126 dummyVarForRearmState, 127 dummyVarForIndependentRearm (u32 list), 129 isEnableAlternativeTankControl bool.

Tank level 3: 134 irProjectorEnabled bool, 135 dummyVarForTerraform, 136 sightDistance f32, 137 dummyVarForWeaponCooldown (u32 n, n x {u32, f32, u32}), 138 dummyVarForTrackDamage (2 bool), 140 gunnerAvailableTime f32, 192 rageScannerActive bool, 193 isCrewRegenerating bool.

Ship level 3: 132 shouldDieAndFlip, 133 isPeriscopeEnabled, 134 periscopeCanBeEnabled (bool), 135 timeToKraken f32, 136 curTriggerGroup int, 137 isGrounded bool, 138 isSeparatedEnginesControl, 139 isVeryFewCrew (bool), 140 speedBoosterTime f32, 141 speedBoosterCount u8, 142 speedBoosterActivated bool, 143 speedBoosterStartTime f32, 144 metapartsRepairProgress f32, 145 oxygenAmount f32, 146 isElectronicWarfareActive, 147 isAbovePeriscopeDepth (bool), **148 dummyVarForPatches** (see below), 149 arePriSecTriggersCombined, 150 isCapturedByAsm (bool), 151 selectedEnemyBuoyancy int, 152 dummyVarForCrewLayoutInit u16, 153 isCoverDestroyed bool, 154 dummyVarForCapturers (eid list), 155 dcExplosionDepth f32, 156 lastCiwsActivateTime f32.

Other kinds: 3: 2 isVisible, 4 dummyVarForChangeTm. 4: 2 curEnabledTime, 3 curZoneIntegrity, 4 dummyVarForChangeArea, 5 hudNumber. 5 (zone, by zone class): 2 armyNo, 3 flags, 67 mpTimeX100 / curZoneIntegrity / showOnTacticalMap, 68 conqTeam / reloadExplosives, 69 iconIdx, 70 dummyVarForCapturers, 71 dummyVarForCapturePart, 72 dummyVarForNumOfActiveCapturers. 6: 2 army, 3 missionObjective, 4 active, 5 visibilityTeamMask, 6 dummyVarForModules. 8: 2 status, 3 extendedEnding, 4 timeLeft, 5 targetPlayerId, 6 starterPlayerId, 7 targetPos, 8 timeToSwitchTarget, 9 customTimerValue. 11 object 0x5801: 2 timeToStayInRespawn, 3 countDownTimer, 4 state, 5 defaultTeam. 11 object 0x5804 (GeneralState): 2 lastSuperArtilleryTime, 3 battleAreaChangeTime, 4 battleAreaChangeToId, 5 useCustomSuperArtillery, 6 timeLeft u16, 7 dummyForBombingEvent, 8 customState (BLK), 9 forcedMapCellsAir, 10 forcedMapCellsGround, 11 dummyForUnlimitedControlEvent, 12 waterWindStrengthClamp, 13 weatherEffectsDummyVar, 14 dummyForExitZonesSettings, 15 dummyForMapTimers, 16 totalDomTeam, 17 totalDomTime, 18 totalDomMult. 0x5808: 2 teamAvgEloRatings (3 floats). 12: 2 dummyVarForEmitters. 13: 2 dummyVarForEvents. 15 team: 2 score, 3 tickets, 4 orderCooldownTotal, 5 orderCooldownLeft, 6 spawnScore f32, 7 roundScore f32. 16/17: 3 dummyVarForDamagedStateReflection, **4 dummyVarForDecorMask** (u8, varint n, n-bit mask: the decoration mask, pairs with 0xF14C; reads exactly on all records). 18: 2 reflectionHandlerVariable. 20: 2 score f32, 3 ordersUsed u8 (2.61 only). 21: 2 visible, 3 forTeam. 22: 2 areaFlags, 3 mapVisibilityDist. 25: 2 dummyVarForAmmoPartsMask.

Player (kind 14): 2 uid, 3 invitedNickName, 4 nickLocKey, 5 clanTag, 6 title, 7 publicFlags, 8 decals (BLK), 9 team, 10 countryId, 11 memberId, 12 customState (BLK), 13 score u16, 14 dummyForSupportPlanes, 15 dummyForCrewUnitsList, 16 disabledByMatchingSlots, 17 brokenSlots, 18 wasReadySlots, 19 spareAircraftInSlots, 20 ownedSlots, 21 classinessMark, 22 timeToRespawn, 23 timeToRespawnInCoop, 24 forcedRespawn, 25 timeToKick, 26 guiState, 27 spectatedModel eid, 28 dummyForCountUsedSlots, 29 dummyForSpawnCosts, 30 dummyForSpawnDelayTimes, 31 dummyForKillStreaksProgress, 32 stateRefl u16, 33 squadScore, 34 ownedUnitRef, 35 controlledUnitRef, 36 supportUnitRef, 37 wreckedPartShipUnitRef, 38 dummyForRoundScore, 39 dummyForPlayerStat, 40 dummyForFootballStat, 41 realNick, 42 squadronId, 43 forceLockTarget u16, 44 cachedIsAutoSquad, 45 nickFrame, 46 missionSupportUnitRef, 47 missionSupportUnitEnabled, 48 rageTokens u16, 50 numFreeSpareUsed, 51 spawnScoreOverflow int (new in 2.63, 0 in all 40,180 records).

##### Kind 12 `dummyVarForEmitters` [layout verified on 61,450 records of 16 battles, 2.61 and 2.63; slot groups 2027-01]
- 12:2 is the emitter variable of aircraft, 13:2 the event variable of ground units and ships.
- One kind 12 object per aircraft (extended uid = the aircraft entity); tanks have none in these battles.
- Wire: `u8` n, n x `u32` (little-endian: bits 0-6 a small value, bits 7 and up a slot index), then 128 bits. Size is always 136 + 32 n bits.
- The full state has n = 163 with slots 0 to 162 in order (177 of 177 full states, same n on every aircraft type, props and jets). An update lists only the changed slots.
- Value: 0 (31,050), 1 (2,536), 2 to 9 (470). Slots that change most: 0, 1 (toggle 0/1 several times a second on player aircraft; not on AI aircraft in sim), 5-9, 40-44, 73, 89-95, 105, 106, 147.
- The slots are in ascending order and below 163. The 128-bit tail is 4 `uint32` masks. In the third only bits 0-19 are used, in the fourth only bit 0 (61,450 of 61,450).
- The tail is 0 in 70% of records; else it holds small per-byte values (for example `00000000 4000 4400 ...`, `01000000 ...`).

- Slot groups, from the client code and a count on 2,129 aircraft with a known engine count (length of 0xD047):

| Slots | Meaning | Evidence |
|---|---|---|
| 105–120 | fire and smoke of engine 0–15 | verified: with 1 engine the highest used slot was 105 (563 of 578), with 2 engines it was at most 106 (739 of 751) |
| 147–162 | a second effect per engine 0–15 (value 1), probably the afterburner flame | verified per engine, effect probable |
| 89–104 | 16 parts that can burn, not engines; probably fuel tanks | burning verified in the client, part type probable |
| 121–130 | 10 more parts that can burn | client only, never used in the data |
| 0, 1 | left and right, value 0 or 1; probably the trails at high g (client nodes `emtr_inversion_l`, `emtr_inversion_r`) | probable |

- Tail masks: mask 0 bits 0–15 = slot 105 + i burns, mask 1 bits 0–15 = slot 89 + i burns, mask 2 bits 0–9 = slot 121 + i burns. When a bit goes off the client ends that fire, and the aircraft stops burning when no fire is left. Bits 16–31 of masks 0 and 1 and bits 10–19 of mask 2 are a second on/off value of the same parts, and mask 3 bit 0 is one value for the aircraft; their meaning is not known. [client code, 2027-01]
- Values in 89–130 go from 1 to 6. They select the effect; which number is which effect is not known.

##### Kind 13 `dummyVarForEvents` [layout verified on 102,127 records of 16 battles, 2.61 and 2.63, 2026-12]
- Effects on ground units and ships, probably fires and smoke. 32 slots in order. Each slot is one present bit and, when it is set: a bit `extinguishing`, `int32` preset id, `uint16`, 3 `float`, a 24-bit packed direction, `uint8` n, n bits. n was 0 or 56.
- So an empty record has 32 bits and each used slot adds 177 + n bits. Every record read to its last bit.
- The preset id was 0 to 52. The `uint16` was often 65535. The 3 `float` are small numbers, probably a point on the unit in metres (the first up to 124 on ships).

##### Player score and statistics [verified, 2026-12, against the results BLK]
- 14:38 `dummyForRoundScore`: `int32` score, `uint8` count, that many `int32`. The count is 45 in 2.61 and 49 in 2.63. The sum of the words is the score (19,202 of 19,202). The words are the parts of the score, see the table below.
- 14:39 `dummyForPlayerStat`, 432 bits, `int16` unless noted: 0 kills (aircraft), 1 teamKills, 2 deaths, 3 groundKills, 4 humanKills, 5 navalKills, 6 aiKills, 7 aiGroundKills, 8 aiNavalKills, 9 deaths that do not count against the respawn limit, 10 assists, 11 captureZone, 12 damageZone (`int32`), 13 destroyZone (`int32`), 14 spawnScore (`uint16`), 15 and 16 not read by the client (always 0), 17 scoutKills, 18 awardDamage (`int32`), 19 deaths that do not count against the respawn limit, 20 airSevereDamage, 21 shipSevereDamage, 22 missileEvades, 23 shell interceptions.
- The last values in the stream are equal to the results BLK for all 240 players of 9 battles. Non-zero values were seen for 0, 1, 2, 3, 6, 7, 10, 11, 12 and 22. The names of the others are probable.
- Word 9: the client compares `deaths − word 9` with the respawn limit. It was 1 three times, else 0. [client code, 2027-01]
- Word 19 is −1 while the player is in the battle. After that it is the mission time in seconds at which the player was last in it. The client uses the current mission time when the word is negative. [client code and 3,594 changes in the data, 2027-01]
- Non-zero values were also seen in 8, 9, 13, 17, 19, 20, 21 and 23. Words 4, 5, 14, 15, 16 and 18 were always 0 in about 200 battles.

**Parts of the score (words of 14:38).** The index is the script enum `EXP_EVENT_*` of the client. Its TOTAL is 45 in 2.61 and 49 in 2.63, the same as the word count. [client code, 2027-01]

| Index | Names in order |
|---|---|
| 0–6 | LANDING, TAKEOFF, CAPTURE_ZONE, DESTROY_ZONE, SIGHT, KILL (aircraft), KILL_GROUND |
| 7 | no name, never used |
| 8–15 | SESSION_AWARD, ROUND_AWARD, CRITICAL_HIT, KILL_BY_TEAM, INSURANCE_RETURN, HIT, ASSIST, BATTLETIME |
| 16–23 | STREAK, DAMAGE_ZONE, OVERKILL, BATTLETROPHY, INEFFECTIVE_HIT, RESPAWN, OBJECTIVE, RACE_FINISHED |
| 24–31 | UNIT_DAMAGE, SCOUT, SCOUT_CRITICAL_HIT, SCOUT_KILL, SCOUT_KILL_UNKNOWN, TIMED_AWARD, DEATH, MISSION_ACTION |
| 32–39 | HELP_TO_ALLIES, EXPENSES_COMPENSATION, SKILL_BONUS, SEVERE_DAMAGE, MISSILE_EVADE, SHELL_INTERCEPTION, RETURN_SPAWN_COST, KILL_HUMAN |
| 40–44 | SECTOR_CAPTURE, SUPPLIES_DELIVERY, SUPPLIES_RETURN, SUPPLIES_DESTROY, SUPPLIES_ESCORT |
| 45–48 (2.63) | PASSENGERS_DELIVERY, RESUPPLY_BOX_PLACEMENT, RESUPPLY_BOX_USE, GARRISON_KILL |

Check in 99 battles, a word grows within 150 ms of its event: capture with `captureZone` 287 of 287, assist 373 of 373, death 1,421 of 1,421, shell interception 39 of 39, severe damage with 0xF157 601 of 601, destroyed zone 96%, damaged zone 87%. Air kills match in at least 91%, ground kills (players and AI) in 96%. Words seen non-zero: 2, 3, 5, 6, 10, 13, 14, 17, 24, 25, 26, 27, 30, 32, 35, 37. [verified, 2027-01]

##### Still raw
- 1:137 tank `dummyVarForWeaponCooldown` is solved: u32 n, n x {u32, f32, u32} reads every record of 2.61 and 2.63. On ships the same id is a bool, so a reader must know the unit type; the ids in one record do not always tell it.
- 6:6 `dummyVarForModules`: 2.61 form is bit, bit, [5 x u32] (2 or 162 bits); 2.63 has one more bit (3 or 163 bits). The 2.61 reader fails on all 2.63 records (3,532 + 27,634).
- 11:7 `dummyForBombingEvent`: always 40 zero bits.
- 11:8 `customState` is solved: varint byte length + binary BLK. Nothing follows in a third of the records and 7 more bits follow in the others (1,030 of 1,030 in samples of 2.59 and 2.63).

##### Crash and explosion marks on the hull [verified, 2027-01]
- 0:93 aircraft `dummyVarForCrashDeformImpacts` (2.63): the dents of ground contacts and collisions. `u8` n (the client keeps at most 32), n × `uint64` little-endian. Name and bit layout are from the client.

| Bits | Meaning |
|---|---|
| 0–7 | strength / 255 |
| 8–15, 16–23 | y and x of an octahedral direction: 7 bits / 127, top bit = sign. z = 1 − abs x − abs y; if z < 0 fold as usual, then normalize |
| 24–36, 37–49, 50–62 | z, y, x of the point in the aircraft frame: 12 bits × 32/4095 m, top bit = sign |
| 63 | 0 |

- Data: 246,834 records of 2.63, all with the exact size, 97% empty. All points are inside aircraft size (x −13.4 to 17.2 m, y −7.4 to 11.7 m, z −7.6 to 13.6 m). Points of one contact share direction and strength. A belly landing gives points about 1 m under the centre with direction (0, −1, 0).
- 1:148 ship `dummyVarForPatches`: the explosion marks on a ship. Varint n, then n × {`uint32`, varint, varint × 20/65535 m size, 3 × `int16` × 500/32767 m position in the ship frame, 24-bit packed direction, 1 bit}. The varints explain records that look 8 to 32 bits longer than 129 n. 29,150 records of 2.63 and 4,163 of 2.61 (4 battles) read to the last bit. The list only grows. Sizes were 0.26 to 7.8 m. The `uint32` was always 0xFFFF0004, the first varint 32 or 34 and the last bit 1; their meaning is not known.

### 2.4c Other MPI messages

Sample: 20 server replays of game 2.59
(version `0x00018C1C`): 13 combined arms, 3 naval, 2 jet 4v4, 2 air duels.
"Object kind" is `object id >> 11` (0 aircraft, 1 ground unit or ship,
11 global, 16/17 damage-model objects, 24 interactive object). A field number
is a field of the IdFieldSerializer32 table. An offset counts from the start
of the MPI payload. Many global messages are sent one time per receiving
player, so the replay holds the same packet 2 to 8 times at the same
millisecond.

#### Aircraft

**0xD048, ground contacts (no name in the parser).** Object kind 0. The server
sends it about every 0.2 s while an aircraft touches the ground: after a
landing, a crash landing, or while the wreck lies on the ground. It starts
when the aircraft speed falls below about 20 m/s and it stops when the unit is
removed. In a jet 4v4 battle, all five series started at the moment when the
track speed fell to 0 to 25 m/s. [verified, 2026-10]

- The payload is a count (varint), then that count of 24-byte records.
- Record: `uint32` contact point index (2 to 70), 4 bytes of padding, `double` depth (−0.01 to −1.0 m, settles near −0.01 to
  −0.05 m on a parked aircraft), `uint8` water flag, 7 bytes of padding. The
  padding holds old memory, not values. (An older version of this page read
  it as flags and a second `double`.) The same record can occur two times in
  one packet. [probable, 2026-10]
- The water flag is 1 for contact with water: the altitude of the aircraft was
  then a median of −2.3 m, against more than 17 m in 90% of the packets with
  0. [verified, 2026-12, 2,671 packets of 39 air battles]

**0xD041, turret target (no name).** Object kind 0, 20 bytes, every 0.5 s for
each turret of each aircraft. [verified, 2026-10]

- Field 1 (`uint16`): turret index, 0 to N−1. N agrees with the turrets of
  the flight model: Rafale, Su-27SM, JAS 39C 1; Su-30SM2, Mirage 2000-5F,
  Me 410 2; Tu-2, F/A-18 3.
- Field 2 (bit): 1 while the turret tracks an air target. This was 1 in only
  69 of 28,060 records.
- Field 3 (3 × `float`): the world position of the tracked aircraft, 0 when
  field 2 is 0. In all 69 records it was 4 to 98 m from another aircraft, on
  the path behind it. It was 37 to 616 m from the sending aircraft.
  In 78 low-rank battles of game 2.63 all 8,929 checked targets were enemy
  aircraft (median 6 m). [verified, 2026-12]

**0xF093, aircraft state at spawn (no name).** Object kind 11 (global 2).
55 bytes. About 2 s after an aircraft spawns, and one time when it is parked.
Field 1 `uint16` aircraft uid; field 2 `uint32` physics tick at 48 per second
(tick ÷ 48 = battle time); field 3 position; field 4 quaternion (4 `float`);
field 5 velocity (about 100 to 260 m/s at an air spawn); field 6 the spawn
counter byte (see 0xF030); fields 7 and 8 two bits, both 1 with velocity 0.
12 packets of this id go to object kind 4 with no fields. [verified for 1–5,
2026-10]

**0xF031, aircraft part cut off (no name).** Object kind 0. It is the `cut`
damage effect. Field 1 `uint32` global part id, field 2 `uint32` random seed of
the cut event (parts of one event share it). Field 3 bit selects the destroyed
variant (part state 4, not 2): probably destroyed by explosion or crash, not
shot off (with a hit at the same millisecond in 3 of 1,058, against 473 of
1,808 for bit 0). Field 4 bit (36 of 2,902, flaps) is probably a flap torn off
by airspeed. [verified ids and field 3 effect in client code; probable
meanings, 2026-12]

**0xF13E, damage effect on an aircraft part (no name).** Object kind 0. Field 1
bit: 0 = effect flag `0x4`, 1 = flag `0x8` of the part's damage effect mask,
probably `smoke` and `flame`. Field 2 `uint32` global part id, field 3 `float`
1.4 to 3.9 (probably the duration in seconds), field 4 the point (3 ×
`float`, metres, same axes as 0xF0E9). 12,438 of 15,363 have a 0xF0E9 on the
same aircraft at the same millisecond. [verified flags in client code;
probable names, 2026-12]

**0xF070 and 0xF052, turret fire of an aircraft (no names).** Object kind 0,
same layout: field 1 `uint8` spawn counter byte (equal to field 5 of 0xF030),
field 2 `uint16` index of the turret gun, fields 3 and 4 `int16` aim angles in
the turret's own axes. About every 0.5 s while the gun fires. [verified,
2026-12]

- 0xF052 is probably the AI gunner: in 1,739 of 1,740 messages a turret of
  that aircraft had an air target in 0xD041 at most 0.6 s away. 0xF070 is
  probably the player's own aim: this was so in only 30 of 8,184.
- The angle is value / 64 degrees. The largest value was 11,520 = 180 × 64
  (5,461 messages of 39 air battles). [verified, 2026-12] Rear turrets measure from the rear. Some turrets have turned axes.
  [probable, 1 battle, 2026-12]

**0xF075 and 0xF077, service on the airfield (no names).** Object kind 0.
0xF075 has no fields and starts the service. About 2.3 s later 0xF077 comes
with one `uint8` of bits. Bit 4 is a refuel (0xF0F9 `UnitRefuel` at the same
millisecond) and bit 2 is a rearm (0xF054 `UnitRearm`). This was so in 48 of
48. Bit 1 is a repair (0xF033 `UnitRepair`). In the same millisecond the
order is 0xF033, 0xF054, 0xF0F9 for the bits that are set, then always one
more 0xF033. So 0xF033 alone does not prove a repair. [verified, 2026-12, 24
services]

**0xF028 `RunTriggerAction`.** Object 0x5802. Field 1: `uint8` length and the
action name. Field 2: varint size and a binary BLK (first byte 1). Field 3:
varint bit count and a list of `uint16`. Actions seen: `unitAttackTarget`
(nearly all), `unitWakeUp`, `unitPutToSleep`, `unitSetIndication`,
`unitSetProperties`. Only `unitAttackTarget` had a filled `uint16` list. The values are
unit ids: all 31,966 were ids of units in the battle, with 0 in the top 5
bits. [verified, 2026-12, 8,207 messages for the layout]

**0xF0C3 `MessageStartGame`.** 17 to 66 copies per battle. `double` at +3:
battle time in seconds (median 0.020 s or less from the packet time). `uint8`
N at +11 (7 to 13 seen), a varint bit length of 32N, then N `uint32` that are the
same in all copies of a battle. Another parser reads them from the client as
hashes of the level and its resources. [layout verified, 2026-12; meaning not
checked]

#### Units in general

**0xF030, unit spawn (no name; probably the response to 0xF02F
`UnitRequestRespawn`).** Object kind 0 or 1, 71 bytes, one per spawn.
[verified, 2026-10]

- Field 1 `float`: battle time in seconds (packet time ± 0.04 s).
- Field 2: spawn position. It equals the first track position (0.0 m).
- Field 3: orientation quaternion (4 `float`, |q| = 1).
- Field 4: start velocity (about 180 m/s for an air spawn, 0 on the ground).
- Field 5 `uint8`, two nibbles: the low nibble counts the uses of this uid
  (+1 per spawn), the high nibble probably counts the owner's spawns.
  [probable]
- Field 6 bit: 1 for an aircraft that spawns in flight. Field 8 `int32`:
  spawn point index (8 or 9 for air spawns, 2 to 7 for ground). Field 9
  `int32`: slot at the spawn point, 0 to 6. Both are −1 for placeholder units
  that spawn at (0, 24.6, 0). [probable]

**0xF13A, part health (no name).** Object kind 1, 7 bytes. Field 2 `uint16`
damage-model part index, field 3 `uint8` part health 0 to 255. On ships the
value falls hit by hit (254, 251, 248 …), goes to 0, and rises again during a
repair. On tanks only 0 occurs, at the kill, for the destroyed parts. Naval
battles hold 79% of the 4,173 records. [probable, 2026-10]

**0xF156, ship damage state (no name).** Only in naval battles, 9,946
packets, object kind 17 (ground DVM) and 16 (aircraft DVM). One field: a bit
stream (varint bit length, `0x11`, one byte, then a bit set). The bit set
grows as the ship takes damage and is re-sent every 0.1 to 0.5 s. 80% of
packets come within 1 s after a hit on the same unit. [probable, 2026-10]

**0xD046 `UnitReloadGun`.** Object kind 0 or 1. Field 1 `uint16` weapon
group, field 2 `uint16` index in the group; one packet for each weapon of the
group at the same millisecond. Group 8 with 8 or 12 indices on jets (probably
the countermeasure dispensers), 3/4 on attackers, 21/23/24 on tanks.
[probable, 2026-10]

**0xF0BC `UnitResponseDamageModelEvents`.** Object kind 1 (the victim),
188 packets, 0.7 to 3.6 kB. It comes at the same millisecond as the kill
message 0xF058. Field 1 (`uint16`) is the killer uid: equal to the
0xF058 killer uid in 188 of 188. Field 2 is the victim's damage-model event
stream (same bytes as 0xF0C2 field 3; format under "Hit result fields").
[verified, 2026-10; format 2026-11]

#### Battle log, artillery and turret damage

Checked on 78 battles of game 2.63 (2026-12).

**0xF056 `TextCriticalHitReport`, 0xF157 `TextSevereDamageReport`.** Global
2. The damage lines of the battle log. Field 1 `uint16` victim object id (uid,
`| 0x800` for a ground unit), field 2 `uint32` player slot of the attacker,
field 3 the attacker's vehicle (string). A 0xF0E9 of that attacker hits that
victim at the same time in 562 of 564. [verified, client handler and data]

- 0xF056: field 4 `uint16` attacker object id or `0xFFFF`, field 5 bool (1 =
  set afire, 0 = critical hit; 1 goes with `0xFFFF`), field 6 `uint8`
  attacker unit type (0 aircraft, 3 tank, 5 ship).
- 0xF157 (severe damage): field 4 attacker object id, field 5 the attacker
  unit type. Victims are aircraft and ships.

**0xF078 `TextStreak`.** Global 2. Every award, at the time it happens. Field
1 `uint32` player slot, field 2 award name (string, `hidden_*` ones
included), field 3 `uint32` stage, field 4 Silver Lions, field 5 research
points. There is no score field. The results block holds no award list.
[verified in the client handler]

**0xF0A6 `UnitArtilleryShootingAtPos`.** Object kind 1 (the artillery unit).
Field 1 target position (3 × `float`), field 2 `uint32` (probably a seed),
field 3 `float` battle time of the call, field 4 `uint64` user id of the
caller (matches the results block in 140 of 140). Ranging shots (0xD08E kind
8) follow 6 to 8 s later near the position. [verified]

**0xF09C `EconUpdateWeapon`.** Global 7. Field 1 `uint64` user id (57 of 57
in the results block), field 2 vehicle (string), field 3 weapon preset
(string), field 4 `uint32`, always `0xFFFFFFFF`. When the game sends it is not
known. [verified layout]

**0xF026 `TurretYawImmobile`, 0xF027 `TurretPitchImmobile`.** Object kind 1.
Field 1 `uint32` weapon index, field 2 `float` (probably the angle where the
gun stuck, in degrees), field 3 bit (1 in all but one). 32 of 34 came with a
hit on the unit. It marks a broken turret drive. [verified name and hit link]

**0xD01F `PlayFlakExplosionVisual`.** Global 2. Field 1 position, field 2
`float` 0.9 to 1.1 (probably a size), field 3 `uint32` effect kind (9 or
397). These are flak bursts. Only 10 of 1,868 match a 0xD08E.

#### Ids solved in 2026-12

Checked on 78 battles of game 2.63 and static reads of the 2.61 client.

| Id | Meaning | Certainty |
|---|---|---|
| 0xD044 | Sent by the replay snapshot writer at the start of each part that follows a state part. `int32`, always −1, probably the locally controlled unit | sender verified |
| 0xD079 | A unit changed vehicle. `uint32` old unit object id, bit 1. Pairs with the new entity that has `unit__changedFromEid` (1,294 of 1,333) | verified |
| 0xD11B | Mission setting `useKillStreaks`, one time at start | verified |
| 0xF015 | A ground unit is destroyed by leaving it, the kill goes to the last attacker. `int32`, then the 6-byte projectile key | probable (4 of 4) |
| 0xF04E | Aircraft death by drowning. 3 × `float` position | verified |
| 0xF04F | Engine i destroyed, for an engine with no part that can be cut off. `uint8` engine, `uint8` spawn counter, `float` battle time | probable |
| 0xF061 | Aircraft state at spawn: spawn counter, 3 weapon trigger bits, one flight model bit, a bit that is 1 on airfield spawns (probably gear down), a bit always 1 | probable |
| 0xF09F | A turret gun finished its reload. `uint16` trigger, `uint16` gun, `uint32` (−1, or 5,798 to 55,824 seen; the rounds left in the belts in another parser) | verified first two, last unchecked |
| 0xF0A1 | A turret reload is scheduled. `uint8` trigger, `int32` end tick at 48 per second | verified (24 of 29) |
| 0xF0C7 | A winch detaches. `uint16` unit object id | verified |
| 0xF0E3 `RocketAuthorityApprovedState` | State of a rocket in flight about every 0.33 s: 11 header bytes, position (3 `double`), quaternion (4 `float`), velocity (3 `double`), `uint32` tick at 48 per second, 5 zero bytes | verified |
| 0xF0F6 `UnitScoutResult` | On the scout. Two bits, the second is success | verified |
| 0xF14B | Damage effect on one weapon: 3 bits, `uint32` weapon slot, `uint32` index, projectile key. Tanks: probably smoke launchers; aircraft: rockets and bombs | probable |
| 0xF14C | Damage effect on a 3D decoration of a ground unit: `uint8` index, bits fire, explosion, cut | verified |
| 0xF17A | The shell explodes in the main gun. Payload `00 01 02` | probable (3 of 3) |
| 0xF17B | `uint8` 0, `float` 5.0. Weapon misfire: weapon index and delay in seconds, from another parser | unchecked (1 message) |

ECS message classes:

- `0xb4b5f29f` `EventNetExhaustBackfireFxStartNetMsg` (tank exhaust effect,
  empty body) and `0x1645a316` `EventCreateNotLockedFxNetMsg` (effect name and
  transform). Both verified by hash.
- `0x5ef9d823` (no name): the explosion of a bomb or rocket with its targets.
  The entity is the bomb or rocket. The first list holds aircraft, each with 9
  `Point3`; the last list holds ground entities. [layout verified on 1,386 of
  1,402]
- A second check for a guessed message name: the event type hash is FNV-1a of
  the event name without `NetMsg`.

#### Ids solved in 2027-01

Checked on battles of 2.61 and 2.63 (ground, air, naval, air sim) and 4 client
replays of 2.59. "Exact" means that each message reads to its last bit. Most
layouts were first read in public parsers and then tested here. "No fields"
means an empty payload.

| Id | Object kind | Fields and meaning | Certainty |
|---|---|---|---|
| 0xD045 | 0x5803, client replays | `int32` player slot of the author (equal to the header's `playerNo` in 4 of 4), `int32` 0 or 1, not known | first verified |
| 0xD0AD `UnitDelayedStatusChange` | 0, 1 | Bit: 1 = the unit is "delayed", not active in the battle. The first value of a unit is always 0 (5,477 of 5,477) and the values then alternate. 0 comes with the spawn message 0xF030 in the same millisecond. 1 comes some time after the death, or at once after 0xF030 on some ground units | layout and order verified, meaning probable |
| 0xF016 `GmGroundExplosionSmokeEffect`, 0xF017 `...FireEffect` | 1 | `int32` (0 and 2 seen), probably a part index. Always with 0xF015 and 0xF018 in the same millisecond (118 of 118) | layout verified |
| 0xF018 `GmDoInactive` | 1 | No fields. A ground unit is destroyed, mostly with 0xF133 | verified |
| 0xF01A `GmDoSingleShotReliable` | 1 | `int32` trigger, `int32` weapon in the trigger, −1 = all (2,454 of 2,471). Ships | verified |
| 0xF0A0 `GmDoSingleShotUnreliable` | 1 | `int32` trigger (19 or 20, the ids of 0xF01B). A request to fire, not a shot: in one sample there were 14,705 of these and only 4,396 had a 0xF0B1 `UnitSingleShot` within 0.1 s | layout verified |
| 0xF04D `UnitDoExplosion` | 0 | Bit, `int32`, 3 x vec3. Bit 1 always has index −1; with bit 0 the index is 0 to 10 (probably a fuel tank) or −1. The first vector has length 1 or less, the second is the world position, the third is 0, a short vector or a world position | layout and position verified |
| 0xF050 `UnitBailoutResponse` | 0, 1 | No fields. The crew bails out. About half come with 0xF04B | layout verified |
| 0xF082 | 1 | `int32` count, 2 `float` delay, vec3 offset, 2 `float` radius: a series of effects on a unit | layout verified on 2 messages, meaning not checked |
| 0xF08F `UnitAttachEffectRelative` | 1 | vec3, quaternion, `int32`, `float` | layout verified on 1 message |
| 0xF092, 0xF094 | 4 | No fields. Another parser: respawn base destroyed, respawn base restored | meaning not checked |
| 0xF09D, 0xF0C1 | 0x5807 | Always a pair (35 of 35), air sim. 0xF09D: `uint64` user id, `int32` index, `int32` count. 0xF0C1: user id, vehicle, ammunition belt (`GAU_8A_ground_targets`) | layout verified |
| 0xF0B8 `PlayAreaEffects` | 0x5800 | Bit count, then 160-bit records: vec3, `int32` effect, `float` scale | not seen here, from another parser |
| 0xF0C9 | 0x5804 | `uint8`, 0 in all 4. Probably the answer to an order request, 0 = accepted | probable |
| 0xF0D2 `OrderResult` | 0x5802 | `int32` player slot, order item name (string), `float` score, 2 x `int32` (probably Silver Lions and research points) | layout verified |
| 0xF0D8 `HudMarkMapSquare` | 0x5802 | World position, `float` 20.0 in all 253 (probably the lifetime in seconds), `uint8` 1 or 2 (probably the team) | layout verified |
| 0xF0FF | 1 (ships) | `uint32`, 2 in all 247. Another parser: steam effect state | layout verified |
| 0xF10C `RecreateTorpedoes` | 0x5800 | See below | verified |
| 0xF120 `UnitFriendlyFire` | 0, 1 | No fields. Friendly fire warning | layout verified |
| 0xF126 `GmDoWeaponLockOnUnreliable` | 1 | Bit (lock requested), `int32` trigger. The bit was 0 in all 323 checked | layout verified |
| 0xF129 `UnitResponseSwitchOnSupport` | 1 | Bit active, `int32` support slot, `int32` catapult (−1 on tanks), bit, `float` 10.0 | layout verified |
| 0xF13D `GmCutAllWreckedParts` | 1 | `uint32`, probably a random seed | layout verified on 2 messages |
| 0xF159 | 1 | `uint16` object id of another unit, `uint32`, `uint32` 1. Probably a crew hit notice | layout verified |
| 0xF15E | 1 (ships) | 2 x `uint32`: a key and a small number (0 to 100). 72% come with 0xF13A. Probably crew losses | layout verified |
| 0xF172 | 1 (ships) | `uint16` object id of the selected target, `0xFFFF` = none | layout verified, 25,150 messages |
| 0xF176 | 1 (ships) | `uint32` 0. Another parser: torpedo hit | meaning not checked |

**0xF0AB `DvmCutDecor`.** Object kind 17. Visual parts that come off a ground unit
or ship at a hit. [verified layout, 3,052 messages of 2.61 and 2.63, all exact]

- A varint bit count, then records up to that count, with no count field and no
  alignment: varint node, 24-bit packed direction (as in 0xF144), a bit, then
  for bit 0 a varint with a half float (5 exponent bits, bias 15, 11 mantissa
  bits). Bit 1 (a `uint8`) did not occur.
- A node occurs at most once in a message (1,473 of 1,473). Another parser: it is
  a node of the vehicle's collision model, not a damage part id. [not checked]
- The direction is in the vehicle's own axes, like 0xF0E9: on messages with a
  shell hit, 44% of the directions lie within 26° of the local shell direction
  and 5% within 26° of the world one. The others probably point away from an
  explosion.
- The float is 4 to 15, or 0 (15 of 9,863). Probably the start speed of the part
  in m/s.

**0xF099 `PlayLandcrashExplosions`.** Object 0x5800. The list of aircraft
explosions so far, mostly sent at the start of a replay part so that a viewer
who jumps there sees the burning places. [verified, 346 messages, all exact]

- A varint bit count, then records of 225 bits with no alignment: `int32` uid of
  the aircraft or −1, world position (vec3), `int32` effect, `int32` effect for
  the other case, a bit, `float` battle time of the explosion.
- Each record repeats one 0xF04D: same uid (191 of 191) and the same time and
  place (647 of 651). So do not count the records as new events.
- Effects: 79 and 80 with bit 1 in nearly all, 41 and 41 with bit 0 in a few.
  Another parser: a player in a tank gets the second effect. [not checked]

**0xF10C `RecreateTorpedoes`.** The torpedoes in the water, sent at the start of a
part. A varint bit count, then records: `uint32` extended uid of the torpedo
entity, `uint32` 1 or 2 (not known), name (varint length and bytes), `float`
maximum range in metres, `float` distance run, world position (vec3), `float`
heading = −atan2(dz, dx). Between two messages the distance run grows by the
distance moved (within 1% on 27 pairs). [verified]

**0xD137 `UnitDataSnapshot`.** Object 0x5802, only in client replays, right after
0xD136 and 0xF13B, every 60 s. Varint packed size, varint raw size, a zstd
frame. [verified, 135 of 135 messages of 2.59 exact]

- Raw: `uint16` unit count, then per unit, with no alignment: varint uid
  (ascending), a bit (probably 1 = not delayed), `uint32` size in bits, and in
  that size a `uint16` type and the data.
- Type 0 (aircraft): `uint8`, one bit per weapon group, probably "firing".
  Types 3 and 8 (ground units): `uint8` n, then n × {`uint32` weapon key, bit,
  `float` seconds}. Only n = 0 was seen here; the record is from another parser.
- Then a varint slot count, and for each slot a present bit, an active bit, a
  13-bit sequence number and 32 bit streams (the delta history of the ground
  sync). The count was 0 in all files here, so this part is from another
  parser.

##### Hit analysis 0xF15F and 0xD0FE

0xF15F field 2, in order with no alignment inside. [verified, 7,380 of 7,380
messages of 2.61 and 2.63 exact; names from the client's own field names in
another parser]

`uint16` version (10), `float` time, varint props id, `uint32` projectile uid,
`uint32` weapon index, `int32` bullet set (−1 = none), `int32` round number, vec3
`pos`, vec3 `dir`, vec3 local `pos`, vec3 local `dir`, `float` speed, `float`
distance flown, `float` piercing shift, `uint32` seed, 5 `float` stability, `uint8` n
and n × 2 `float` turret angles, varint part count and the parts, bit
`justExplosion`, bit `supportGun`, bit 0, `float` `shotDistance`, `float` start
penetration, `float` start damage, `uint8` n and n × {`float` range, `float`
penetration}, bit `isSabot`, bit `isSecond`, one enabled bit per part, 2 `float`
start velocity (horizontal, vertical), `float` start altitude, `float` distance from
the last hit.

- A part: bit 0 = untouched; 1, 1 = hp 0; 1, 0 = bit [`uint16` hp before], bit
  [`uint8` level after, 0 to 15].
- `justExplosion` is 1 when the hit has no 0xF0E9 (7,332 of 7,380): splash damage
  only.
- The penetration table is the curve of the round that hit, with 2 to 21 points.
  So a replay gives the penetration at any range for each such hit.

0xD0FE `ProjectileHitReplay` is the client's copy of a hit on or by the replay
author, in client replays. It has the same projectile uid, position, bullet set
and round number as the 0xF15F of the same unit and millisecond. [verified, 104
of 104 messages of 2.59 exact] One field, a varint bit count and then:

`uint16` version (10), `float` time, `uint32` projectile uid, bit, 7 strings (varint
length and bytes: shooter name, victim name, victim vehicle, shooter vehicle,
weapon file, round name, round type), `int32` bullet set, `int32` round number, bit
`isBelt`, the 4 vec3 as above, `float` speed, `float` distance flown, `float` piercing
shift, `uint32` seed, `uint8` role (0 = the author is the shooter, 1 = the victim),
5 `float`, varint n and n × 2 `float`, varint part count and the parts (the level
after is a full `uint16` hp here), 3 bits, string (vehicle of the weapon), then as
in 0xF15F from `shotDistance`, with a varint count in front of the enabled bits.

#### Effects and world

**0xD08E `PlayExplosionVisual`.** Object kind 11. Field 1 `uint32` effect
kind, field 2 world position, field 3 `float` scale (1.0 in 97%), field 4
unit vector of the projectile flight (0 in 3%). 8,428 distinct events (each
event is sent two times). Kinds: 550 (5,365), 395 (1,770), 8 (879), 9 (390),
813 (27), 455 (1). Kind 550 occurs in pairs every 0.08 s at a height of up to
2 km, along a line upwards: flak bursts of an anti-aircraft gun. Kinds 8
and 395 are the artillery strike of ground battles: 4 kind 8 events
(ranging shots, about 5 s apart), then about 11 kind 395 events (about
0.3 s apart) near the same point, with a downward direction. This agrees
with the artillery data in `units/structures/*.blk`
(`artilleryNumBulletsForAdjustment` 4, `artilleryTimeBetweenAdjustmentsShots`
5, `artilleryTimeBetweenShots` 0.3); 48 full strikes. The kind numbers are
the same in all battles, so they are not projectile props ids. Kinds 9, 813
and 455 are not known. [verified layout and pattern, 2026-10]

**0xF0DF `CustomWeatherParams`.** Object kind 11 (global 0). About 20 per
battle: many in the first 20 s, then two every 90 s. [verified, 2026-10]

- Fields 1 and 2: a varint size, then a binary DataBlock (first byte 1 =
  `BBF_full_binary_in_stream`). Field 1 keys: `isMoon`, `serverTime`,
  `cloudsOffsetX/Z`, `strataCloudsOffsetX/Z`, `sunDir`, `moonDir`, `wind`,
  `sunColor`, `skyColor`, and `sunColor0Ht0..2`, `skyColorHt0..2`. Field 2
  has `isAnimatedDay` in place of `wind`.
- Field 3 `float`: seconds until the target state: field 1 `serverTime`
  minus the current time (for example 94.85 − 17.17 = 77.68). It is 90 at each
  90 s resync. Field 4 is a bit, always 0.

**0xF0F7 / 0xF0F8 `InteractiveObject…State`.** Object kind 24. In ground
battles the interactive object is a tank turret thrown off by an ammunition
explosion (the create record holds `cls_turret`, `bone_turret` and the tank
model). [verified, 2026-10]

- 0xF0F8 (77 bytes, every 1 s): offset 1 `uint32` physics tick (24 per
  second; tick ÷ 24 = battle time), offset 7 position (3 × `double`),
  offset 31 quaternion (4 × `float`), offset 47 velocity (3 × `double`, equal
  to the position difference), offset 71 the tick again.
- 0xF0F7 (124 bytes, every 4 s): offset 7 tick, offset 11 position
  (3 × `double`), offset 35 quaternion, then `float` × 3 each from offset
  51: velocity, angular velocity, angular acceleration, acceleration, added
  force, added moment (the last four always 0). Then 1 bit asleep (1 on
  13,088 of 14,780) and 1 bit + [7 bits] controls tick difference. Offset 5 is
  a varint bit count, 930 or 937. The velocity equals 0xF0F8 of the same tick
  in 243 of 255 cases. The names of the zero vectors are from another parser.
  [verified, 14,780 messages, 2027-01]

**0xF122 `TerraformPatchAlt` / 0xF123 `TerraformData`.** Object `0x5800`,
ground battles. Ground deformation. Payload: varint bit length, `uint8` flag.
Flag 1: varint packed size, varint raw size, a zstd frame. Flag 0: the raw
bytes follow (raw size 255 or less). [verified, 2026-12]

- A patch is 256 × 256 cells. Cell index = x + 256 × y. Patch number =
  px + 128 × py.
- Cell value `alt`: height offset = alt × 5 / 255 − 4.1 m (`terraform` in
  `config/gameparams.blk`: `minLevel` −4.1, `maxLevel` 0.9). 209 is zero.
  [zero verified; scale probable]
- 0xF122 raw: varint row count, then rows {`uint16` patch, `uint8` alt, varint
  k, k varints}. The first varint is a cell index, each later one is the step to
  the next. 3,703 of 3,703 end exactly. Alt 209 removes the cell.
- 0xF123 raw, the full state (about every 90 s): per patch `uint16` patch,
  `uint32` block size in bits (from the start of this field), runs of {`uint8`
  alt, varint start step from the previous run start, `uint8` count}. Zero
  cells are left out. This is `TerraformComponent::serialize` of the Dagor
  source. 5,606 of 5,606 blocks end exactly.
- Applying 0xF122 on a 0xF123 gives the next 0xF123: 3,160,630 of 3,160,630
  changed cells with one alt in the message match. A cell with two alts in one
  message (0.7%) takes the later row in 91%.
- The 32,768-cell grid covers the heightmap world box. [from the engine source,
  not checked]

#### Airfields and helipads

A type 4 packet that starts with `02 58 39 D0` describes an object of the
mission. For an airfield or helipad the first one has the name, the class (both
with a length byte in front) and a 3x4 float32 matrix. The next one has the tag
`14 50 01`, one byte for the team, and then the start and the end of the runway
as 6 float32 in world space. The heights are the final ones, after the game put
the group on the land. The record is in the first part of the replay.
[verified against the wheels of parked aircraft, within 0.3 m, 2026-12]

#### Mission

**0xF07A `MissionProgressData`.** Global 2. Field 1 `uint8` counter (+1 per
change), field 2 `uint8` team (1 or 2, one record per team), field 3 two
bytes (`e0 06`) and 27 `float`. In team deathmatch, float 12 is the team's
own score and float 13 the other team's score. Both start at 100. Each fall of
1 came 0.04 to 1.0 s after a kill message: 23 kills gave 16 + 7 falls. In
domination and air battles all 27 floats are 0. [verified, 2026-10]

**0xF07C `MissionProgressTimeData`.** Global 2. Field 1 `uint8` counter,
field 2 = `uint8` 0x40, `uint32` 0, `float` seconds. In air duels it counts
29, 28, 27 … before a round. [probable, 2026-10]

**0xF0EC `MissionPlayHint`.** Global 2, only in the air duels (1,487). One
field: a varint size and a binary DataBlock with `hintType`, `name`
(`hints/duel_prepare_battle`, `hints/youre_living_battlearea`, …),
`action` (`show`/`hide`), `shouldFadeOut`, `time`, `priority`, `isOverFade`,
`target_marking`, `object_var_*`. [verified, 2026-10]

**0xF0D7, unit map marker (no name).** Global 2, 40 bytes. Field 1 is the
position and field 9 `uint32` the uid of the marked unit (position within 30 m
in 1,061 of 1,061 ground records). Field 2 is a class bit. In game 2.63:
`0x100` light tank, `0x200` medium, `0x400` heavy, `0x800` tank destroyer,
`0x1000` anti-aircraft. In 2.59 the ground values were 256 times larger, and
ships used `0x100`, `0x400`, `0x800`, `0x800000`. Field 5 `float` is the
lifetime in seconds, field 6 the team (1/2), field 8 the kind of marker, field
10 a second unit uid or `0xFFFFFFFF`. [verified position and uid, 2026-10;
class bits of 2.63 on 1,782 messages, 2026-12]

- Kind 0, lifetime 5 s: a hit. 1,257 of 1,278 came at the same millisecond as
  a hit on that unit. Field 6 is the team of the marked unit.
- Kind 4, lifetime 2 s: sent again every 2.0 s while the mark stays. Field 6
  is the enemy team, which sees the mark. In 2.59, 127 of 178 series started at
  most 1 s after a 0xF037 `UnitDetected` for the unit; in 2.63, 5 of 30.
- Kind 7, lifetime 4 s: a hit on a unit that still has spawn protection. Field
  10 is the shooter, the only one who sees it. At most one per 0.5 s per unit.
  Field 4 is the marked unit's type (3 tank, 5 ship). [verified in the sender]

**0xF142 `TargetDesignationMark`.** Global 2. Field 1 world position, field 2
`uint32` is the player slot of the player who set the mark (36 of 42 marks lay
at most 2.3° from the aim of that player [verified, 1 battle, 2026-12]),
field 3 a bit (always 1). Each mark is
sent one time per team mate (7 copies in 8v8, 3 in 4v4, 2 in 3v3). Median
53 m to the nearest unit. [verified layout, 2026-10]

**0xF095 (no name).** Object kind 4, index 0 and 1, only in the air duels.
Field 1 `uint8` team (1/2), field 2 `int32` 0 at round start and −1 at round
end. **0xF097 (no name).** Object kind 5 (zone), no payload, 8 in air
battles. Another parser reads 0xF095 as a respawn base with its team and a
`disableAfter` time, and 0xF097 as the reset of a capture zone. [unchecked,
2027-01]

#### Hit messages (layout as read by WrplReplayParser)

The projectile key is 6 bytes: `uint16` offender object id (uid | kind « 11),
`uint8` generation, `uint16` projectile index, `uint8` 0. In 0xF133 and 0xF117
it is field 1 at offset 3. In 0xF0E9 it follows a 2-byte varint bit length at
offset 5. 0xF117 adds `uint8` damage class and `float` amount. 0xF133 adds two
bits (1 in 69% and 2%) and a `uint32` that was 0 in all 5,953. 0xF144 has three
packed direction bytes and a fourth `uint8` of flags (see "Hit result
fields" below). 0xF0BD has `uint8` barrel, `uint8` slot and
`uint32` rounds left.

**Hit geometry fields.** [verified in the data, 2 ground battles of game
2.61, 2026-11; the packing functions are from the public Dagor engine source]
- A packed direction (3 bytes, little-endian 24 bits) is the engine's
  `pack_dir`: bits 0–10 the azimuth |a| / π × 2047, bits 11–21 the elevation
  |e| / (π/2) × 2047, bit 23 the azimuth sign, bit 22 the elevation sign, with
  a = −atan2(z, x) and e = atan2(y, √(x² + z²)). The 0xF144 fields 1–3 are
  these 3 bytes and give the world direction of the shell (equal to the 0xF15F
  world direction to 0.01).
- 0xF0E9 body (after the 6-byte key): a zigzag LEB128 integer (the global
  damage part id of the first part hit, see below), the local hit
  point as 3 × `int16` (value × 50 / 32767 m on tanks; see the correction below), the local shell direction (3
  packed bytes), then the local surface normal (3 packed bytes). Up to here the
  body is byte-aligned. Local axes: x forward, y up, z = forward × up. Hits on
  a hull side came with the normal (0, 0, ±1).
- 0xF15F field 2 body: `uint16` version (10), `float` battle time (s), the
  projectile props id (LEB128). With P = the offset after the props id: world
  hit point at P + 16, world shell direction at P + 28, local shell direction
  at P + 52 (equal to the 0xF0E9 direction), speed (m/s) at P + 64, flight
  distance (m) at P + 68, all `float`. Seen: 1,414 m/s for a 75 mm APFSDS at
  465 m, 256 m/s for a Kornet after 0.72 s. The 12 bytes at P + 40 are
  the local hit point, see below. The full layout is under
  [Hit analysis](#hit-analysis-0xf15f-and-0xd0fe). (Reading the points as 16-byte padded gives shifted values.)
- The scale of the 0xF0E9 hit point depends on the unit type: 300 m for
  aircraft, 50 m for tanks and 350 m for ships. On ships the local point in
  0xF15F is a median 365 times the 0xF0E9 value (10,227 hits, the lowest
  factor 162), so 50 is wrong there. [verified, 2026-12] Another parser gives 60 m for
  balloons, 150 m for fortifications and 20 m for light vehicles and other
  units. [not checked]
- The 12 bytes at P + 40 of 0xF15F are the local hit point (3 `float`,
  metres, same axes as 0xF0E9). Together with P + 16 it is the last simulated
  point before the hit, so it is not exactly on the surface. [verified on
  ships, 2026-12; the last sentence is from another parser]
- **Correction: scale and z sign of the 0xF0E9 hit point.** The `int16`
  values are value × 50 / 32767 m (2.5 times the × 20 read before), in the
  vehicle's model frame with no offset, and the z axis is the mirror of the
  z axis of the vehicle model files (model z = −hit z; in the model files z
  points to the vehicle's right). Fit: 71 real hit points on one tank type
  lie within 2 cm of a model face with the same normal for 60 of 71 at scale
  2.494, and 14 points on another tank type at scale 2.501; with z mirrored,
  a penetration model shot along the recorded hit line reproduces the parts
  that the recorded kills destroyed (three kills), unmirrored it does not.
  The local direction and normal use the same mirrored z. The `pos` of
  `EventFireSystemStartBurnWithOffenderInPosNetMsg` is in the same frame in
  plain metres (a fuel tank fire point matched its model part with z
  mirrored). [verified, 2 ground battles of game 2.61, 2026-11]
- **Aircraft use another scale.** The 0xF0E9 hit point of an aircraft is
  value × 300 / 32767 m. The point in 0xF13E of the same hit gives the factor
  300 as the median on all three axes (2,429 points on x). Wingspans agree:
  the farthest sideways hit reached 95 to 99.5 % of the flight model half span
  on the Tu-2, SB2C-4, Saab T18B and TIS (MA) airframes checked, and
  92 % on the PV-2D. A scale of 1 cm per step would put hits outside the wing.
  Ground vehicles
  keep 50: the side tracks then lie 1.25 m from the centre. [verified, 78
  battles of game 2.63, 2026-12]
- Fields 1 and 3 of 0xF15F and field 1 of 0xF0C2 hold the offender object id
  (`uint16`, uid | 0x800 for a ground unit).

**0xF0E9 tail after the normal.** From the client's writer and reader (2.61),
checked on 153,268 hits of 2.61 and 30,991 of 2.63. Bit 0 is the first bit
after the normal, MSB first. It has no second direction. [2026-12]

| Bits | Type | Meaning |
|---|---|---|
| 0–7 | zigzag varint | physmat id of the part: index in `physmat.blk` without `__DefaultParams` (27 steel, 28 aluminum armor, 34 ship wood). Probable mapping |
| 8 | bit | shell stopped (no penetration) |
| 9 | bit | ricochet |
| 10 | bit | shell exploded on this hit (62,735 of 62,799 with a 0xF133). Probable |
| 11–26 | `int16` × 20/32767 m | splash inner radius (`explosiveMassToInnerRadius`), 0 with no filler. Probable table |
| 27–42 | `int16` × 20/32767 m | half the caliber |
| 43–58 | `int16` / 32767 m | caliber |
| 59–74 | `int16` × 100/32767 | damage of the direct hit, at most 100. Probable |
| 75–90 | zigzag varint | hit effect (FX) id, differs per game build |
| 91–98 | `int8` × 5/127 | always 1.0 |
| 99– | LEB128, 1 or 2 bytes | projectile props id, as in 0xF15F |
| next 8 | `int8` × π/127 | angle from the shell props, meaning not known |
| last 8 | `int8` × π/127 | second angle, meaning not known |

The two angles are constant per shell (props record). Only (0°, 40°), (40°,
40°) and (0°, 0°) occur; the BLK parameter is not known.

**Hit result fields.** [verified in the data, 17,700 hits from recorded ground battles of game
2.61, 2026-11]
- Message names (from the game's MPI name table): 0xF0E9 `UnitHitEffects`,
  0xF144 `UnitOnHit`, 0xF117 `UnitOnEffectiveHit`, 0xF133 `UnitOnExplosion`,
  0xF0C2 `UnitLastEffectiveHit`, 0xF15F `UnitHitAnalysis`, 0xF13C
  `UnitOnEffectiveCritHit`, 0xF0AB `DvmCutDecor`, 0xF04B `OnUnitDead`, 0xF0BC
  `UnitResponseDamageModelEvents`, 0xF118 `UnitDamagePartKill`, 0xF0E6
  `GmApplyExplosionImpulse`.
- The 0xF0E9 zigzag integer is the global damage part id of the first part the
  shell met (the part name is entry id − 2 of the game's global list of damage
  part names). There is one 0xF0E9 per projectile per unit; a shell that goes on
  into a second unit gets a second 0xF0E9 on that unit.
- 0xF0E9 result code: after the normal, bits 8 and 9 of the bit tail (MSB first
  in each byte) are 00 = penetration, 10 = no penetration, 01 = ricochet. Code
  01 occurs only at incidence 40° or more (none below). Part kills follow 27%
  of 00 hits and 3–4% of 10 and 01 hits. Screens and other thin parts give 00
  (that contact was perforated). The field is padded to whole bytes.
- The 0xF0E9 normal always faces the shell (outward). The vehicle collision
  meshes are wound inward: the recorded normal is the reverse of the mesh face
  normal (3,302 of 3,631 hull hits).
- Turret and gun hits: the 0xF0E9 point is in the hull model frame with the
  turret posed. In the model-file frame, turn the turret bone subtree about +y
  at its pivot by −(turret yaw) and the gun subtree about +z at the gun pivot by
  +(gun pitch), the angles from the unit's movement record. Posed, the median
  distance of 2,832 turret/gun hits to their part face is 1 mm (169 mm
  unposed).
- Sides: the hit frame rows are hull forward, up and forward × up. On a
  tank collision mesh the model +z side holds the `_r_` (right) parts, so the
  mirrored hit-frame +z is the vehicle's left. A hit whose point and normal sit
  on the side away from the shooter makes the replay X-ray show the wrong
  side. [verified on one tank model + in-game look, 2026-11]
- 0xF144 field 4 flags: 0x20 always set, 0x01 a counted shell hit (most main
  gun hits, penetrating or not), 0x02 parts damaged, 0x04 critical hit, 0x10
  explosive. Fields 1–3 = world shell direction.
- 0xF117: field 1 the key, field 2 a damage class (its low nibble was always
  1 to 8, probably a number of hits; so also in field 2 of 0xF13C), field 3 a little-endian
  `float` amount. Class 17 comes on non-penetrations and ricochets (median
  amount 0.19 and 0.83); classes 81 and 209 (bit 0x40 set) come on
  penetrations.
- 0xF0C2: field 1 the offender, field 2 the 4 projectile key bytes after the
  offender (generation, index `uint16` LE, 0; equal to the 0xF0E9 key on
  every hit seen), field 3 a damage model event stream of about 200 bytes
  (format below; part ids are the victim's local ids). The projectile index of one shooter
  steps by 4 per projectile. The 0xF15F field 2 body holds the same 4 bytes
  as a `uint32` right after the props id.
- Crew and module loss on a unit that lives on (2 ground battles): the hit
  group carries the part kills, 0xF13A, 0xF0E9 code 00, 0xF144, 0xF117,
  0xF15F, 0xF0C2 and 0xF09A / 0xF0CB / 0xF0CC (0xF13C on crits), and no death
  messages. 40–80 ms later the unit reflection sends `dummyVarForCrewLayout`
  with dead = 1 on the killed members; their float is a positive value (2.9 to
  12.7 seen), the seconds until another member takes the seat, while living
  members keep −1.0. A gunner or
  commander loss also changes `gunnerTargetingQuality` and
  `gunnerTargetingSpeedYawMult` / `PitchMult`; an engine or transmission kill
  sets `engineBrokenCooldownTimer` / `transmissonBrokenCooldownTimer` to 30
  and often `briefMalfunctionState`. A crew member coming back sends
  `EventDamagePartRestoredNetMsg` and `isCrewRegenerating` = 1.
- `dummyVarForCrewLayout` field `id` is the number of living crew (3,308 of
  3,308 layouts in 3 ground battles); a dead member's float counts down by
  about 1 per second while the unit lives. When it reaches 0 another member
  sits in the seat and his old seat becomes vacant (610 of 610 refilled
  seats, median 0.04 s after the time). The first value of a member is the
  number of the crew member in the seat, 255 = vacant. The second bit means
  that the seat recovers health (probable). The last `float` of the layout is
  −1, or a battle time 60 s ahead: the end of the healing cooldown (6 of 6).
  [verified, 112 battles, 2027-01] The game HUD crew count follows
  `id`. [verified in the data, 2026-11]
- The damage-model event stream is byte-equal in 0xF0C2 field 3 and 0xF0BC
  field 2 of the same kill. The replay hit view draws the shell path and the
  damage from this stream, not from 0xF0E9: a replay that carries another
  hit's stream shows that other hit (side, entry angle, kill). [verified in
  game with written replays, 2026-11]

**Damage-model event stream format (game 2.61).** [layout from the client's
reader and writer (static analysis of the 2.61.0.44 client); verified on
40,438 streams of 80 recorded ground battles: every stream reads to its last
bit and writes back byte-exact, 2026-11]
- The field is a LEB128 `uint32` bit count, then the stream bits. Bits are
  MSB first in each byte; `u8` and raw values are whole bytes at any bit
  offset; raw floats are little-endian `float32`.
- Primitives: `v16` = LEB128 of at most 3 bytes (the third byte gives bits
  14–15); `zz16` / `zz32` = zigzag in `v16` / LEB128 `uint32`; `dir` = the
  3-byte `pack_dir`; `v16m1` = `v16` of value + 1 (−1 → 0).
- Compressed float `cf(signed, byteMode, scale)`: a sign bit if signed, then a
  mode bit. Mode 1 (written when |v| < scale): quantized, `u8` × scale / 255 in
  byte mode, else `v16` × scale / 65535 (rounded to nearest). Mode 0: in byte
  mode a `v16` holding an unsigned half float (5 exponent bits, bias 15, 11
  mantissa bits), else a raw `float32`. Formats used: P = (signed, 30),
  R = (signed, byte, 2π), U1 = (1.0), S = (byte, 0.1), L = (byte, 0.5),
  B1 = (byte, 1.0), N = (byte, −1: always raw).
- Order:
  1. A: `v16` n × {`u8` type, `u8` index, cf P x, y, z, `dir`} — shell path
     points in the hit frame of 0xF0E9 (model frame, z mirrored). A[0] is the
     0xF0E9 hit point and A's dir the 0xF0E9 shell dir. Type 0 = entry into
     the part B[index]; type 2 (index 255) = a spall cone origin at a plate
     exit; type 1 = a ricochet point (index into D); type 3 = an entry
     of list C (the counts of types 1 and 3 equal the lengths of D and C in
     24,375 of 24,375 streams); type 5 = the point of an explosive hit; type 4
     is rare (476 points), not known.
  2. B: `u8` n × {`zz16` local part id, bit, cf R, cf R, cf U1} — the parts
     the shell crossed, in order (B[0] = the 0xF0E9 part). The bit is 1 on the
     part that stopped the shell. The U1 value falls along the path (0.98 to
     0.1, probably the share of penetration left); the two R values were 0 in
     all streams.
  3. C: `u8` n × {`zz16`, bit}. 4. D: `u8` n × {`zz16`, `dir`, cf R × 3,
     cf U1} — one per ricochet point: the local id of the part the shell
     bounced off (the part whose 0xF0CB cell changes on that hit), the
     outgoing shell dir, the three R values mostly 0, U1 median 0.83.
  5. E: `v16` n × (bit 0 = default {1, 1, 15, 0} | bit 1, bit b0, bit b1,
     4 bits level, 2 bits mark) — the state of every damage part after the
     hit, index = local part id (n is larger than the collision part count;
     one tank model: 204 for 171 collision parts). Level = hp 0–15; mark 1 or
     3 on the parts this hit destroyed; b0 = 0 on empty ammunition slots;
     b1 = 0 on parts destroyed before. A kill's part kills (0xF13A) all have
     level 0 here.
  6. F: `v16` n × {`zz16`, cf P × 3, cf B1}. Meaning not known.
  7. G: `v16` n × spall source {bit b0, `v16` id, raw `float32` × 3 origin,
     bit, `dir`, (b0 = 0: cf B1, cf B1, bit), then fragments: (bit 1, cf S
     size, `dir`, parts: (bit 1, `zz16` local part id, cf L distance from the
     origin in m, bit, bit)*, bit 0)*, bit 0}. With b0 = 1 the id is the
     index of the A point at the cone origin. Fragment sizes seen: 0.030,
     0.015, 0.010.
  8. H: `v16` n × {`u8`, `zz32`, `zz32`}. Meaning not known.
  9. Tail: `v16m1`, `v16m1`, `u8` result kind, bit, `u8` (always 100), bit, raw point
     (victim position), raw point (shooter position when it fired), `v16`,
     `v16`, bit [`v16`, `v16`], bit [4 × `u8`, `u8` n × `v16m1`], raw point
     (shot origin), raw point, bit, bit, raw point, cf R × 2, a nested bit
     stream (LEB128 bit count + bits), two 32-bit packed vectors, then bit 1 +
     `uint32` shell props value (`ns << 27 | low`; page ns holds 128 << ns
     entries; the value is the same hit's 0xF15F props id minus 1 in this
     paged form, e.g. F15F 28 -> 0x1b, F15F 142 -> 0x0800000d; 628 of 675
     hits of 3 battles, the rest are a few ids higher) and the end, or bit 0 + `v16m1`, 5 strings (`v16` length + bytes), bit,
     cf N × 4. The three positions are the units' replay positions with y
     lower by 5.4 m (1,210 of 1,210 streams of one battle).
  Tail fields [verified on 24,375 streams of 2.61 and 2.63, 2027-01]:
  - second `v16m1` = turret index of the shooter (255 or −1 = none);
  - `u8` 100 = buoyancy in percent, the next bit = the ship has a breach
    (names from another parser);
  - the two `v16` after the shooter position = living crew of the victim after
    this hit (24,237 of 24,298 against `dummyVarForCrewLayout`) and the minimum
    crew (2 on nearly all tanks);
  - optional [`v16`, `v16`] and the optional ship block were never present;
  - the raw point after the shot origin = velocity of the shell in m/s
    (median 938; its direction is the line from origin to victim);
  - the two cf R = yaw and pitch in degrees of the shooter's turret at the
    shot (hull heading + yaw = shell azimuth within 2° in 11,073 of 11,147
    shots with a yaw over 5°);
  - the nested bit stream has one bit per crew seat of the victim (24,151 of
    24,298). The last seat comes first. 1 = the seat is taken, also by a dead
    member, 0 = vacant (24,144 of 24,151);
  - the two 32-bit vectors = the orientation of the victim and the shooter.
  H was empty in all of these streams.
  The tail's third value (`u8` result kind) sets the hit camera title: it is
  0 on every non-penetration (469 of 470) and ricochet (157 of 157) and 6, 4
  or 1 on kills (0 or 9 on penetrations without a kill). A ricochet stream
  with kind 6 shows "CREW KNOCKED OUT"; with 0 and an A type-1 point it shows
  "RICOCHET", and a single stopping B entry shows "NON-PENETRATION".
  [verified in game with written replays, 2026-11]
  Forms of single kinetic hits (4 ground battles): a non-penetration is one
  A type-0 point (the 0xF0E9 point) and one B entry with the stop bit, no D
  or G (473 of 473; B value median 0.94); a ricochet starts with A type 1 and
  has one D record per type-1 point (169 of 170), then A type 0 / B entries
  for parts the bounced shell enters. Explosive hits (with 0xF133) add an A
  type-5 point and a G source with b0 = 0; type 3 points come with C records.
  E holds no non-default entry equal to {1, 1, 15, 0}: a part with hp under
  65535 but level 15 and no mark is written as default, while 0xF0CB shows it
  as level 15. About 25–40% of non-penetrations and ricochets also send
  0xF09A + 0xF0CB on the same millisecond, where the struck part leaves the
  default state at level 15. [verified in the data, 2026-11]
  The client keeps the last stream per unit (0xF0C2 stores it with the
  offender). Its last-hit view check on the watched unit (client 2.61, static)
  needs: a non-empty stream, the victim point, the shot origin and the
  second raw point after it all non-zero, an offender unit of an allowed type
  (or the bit after that point set), and a ground victim. The props value is
  looked up in the client's props registries (by kind) when the stream is
  applied; the hit view's camera choice reads it.
- Unit reflection `invulnerable` (spawn protection) is 0 at creation, 1 at
  the spawn and 0 again 6–10 s later. [verified in the data, 1 battle]
- Fire on a unit that lives: `EventFireSystemStartBurnWithOffenderInPosNetMsg`
  and the daScript event `EventFireSystemNetSync` {`isBurning` 1, int list}
  at the start; `dummyForDeathInfo` [0, 19, 65535, 0, 0] 40–80 ms later (the
  same value also follows crew or module loss without fire); about 4.5 s
  later `EventExtinguishSystemNetSync` {`crewBusyRemainingTime` 10 or 5,
  `extinguisherRemainingTime` 4 or 2, `timeToNextExtinguisher` −1,
  `extinguisherCount` n}; when the fire is out, the same event with −1, −1,
  the extinguisher cooldown (about 200–340 s) and n − 1, then
  `EventFireSystemNetSync` {`isBurning` 0, []}; about 20 s after the start
  `dummyForDeathInfo` returns to [0, 0, 65535, 0, 0]. [verified, 3 fires]
- Death reasons in `dummyForDeathInfo` [9, reason, killer, 0, 0] (first
  death of each life, 3 ground battles): 14 in 143 (30 of them with an
  ammunition explosion event), 18 in 20 (always `deathEffectFireAmmo`), 17 in
  28 (27 with `EventDoAmmoExplodeNetMsg`), 16 and 19 twice each.
  `EventDoAmmoExplodeNetMsg` goes to the unit entity, mostly at the death
  millisecond, sometimes 1–8 s later (a cook-off). [verified in the data]
- An isolated main-gun AP non-penetration or ricochet sends 0xF0E9 (code 10 or
  01), 0xF144 (flags 0x21), 0xF117 (class 17) and 0xF0C2, sometimes 0xF15F
  (on only 2% of all code 10/01 hits). There is no separate ricochet
  continuation message, and projectile sounds are not in replays (the client
  makes them). Penetrations add 0xF13A, part kills, 0xF13C on crits and
  0xF0AB / 0xF04B / 0xF0BC on kills.
- 0xF0BD (rounds left) is rarely sent for tank main guns, so a replay does not
  give the ammo rack load.

**Projectile props ids.** [verified in the data, 2 ground battles of game
2.61: 334 of 336 and 592 of 594 rocket entities, 2026-11]
- `GlobalPropsRegistryDiff` (ECS message to entity 1:1) is a `uint32`, then
  entries of `uint32` name hash and `uint32` value, then an end hash. The
  value is `ns << 27 | low` with ns 0, 1 or 2. A diff comes when a unit with
  new weapons spawns.
- The props id used by `rocket_component` (first field), by 0xF15F and by
  `EventShellVisualExplosionNetMsg` is low + 0, 128 or 384 for ns 0, 1 or 2.
  `EventProximityVisualDamageNetSync` carries the raw `ns << 27 | low` value.
- The ids differ between battles: the same Kornet hash was id 122 in one
  battle and 292 (ns 1, low 164) in another.

### 2.5 The clog decryptor is not part of the packet stream

`WrplReplayParser` ships a separate tool, `ClogDecryptor`. It decrypts Gaijin
encrypted client debug logs (`.clog`), not the `.wrpl` packet stream. It XORs
the bytes with a fixed 128-byte key and a rolling index (`data[i] ^
xor_key[index % xor_key_len]`). It stops at the marker string
`flush_all_std_and_debug`. Keep it separate from replay parsing; it helps
reverse-engineering only.

### 2.6 Multi-part server replays

The game splits a server-recorded match into several `.wrpl` part files.

- Every part shares the same `session_id`. A parser rejects a set with mixed
  session ids.
- Server parts sort by `replay_part_number`. Part 0 must exist.
- The game interleaves short state parts (even numbers) with packet-stream parts
  (odd numbers). The odd parts form the continuity sequence 1, 3, 5, and so on.
  A parser checks that the odd parts increase by two with no gap.
- Each part has its own compressed stream and its own running timestamp. A parser
  inflates and parses each part on its own, then concatenates the packet lists.
  It must not byte-concatenate the raw streams first, because the inherited-time
  state must not leak across a part boundary.
- The last part carries the results BLK. Part 1 also carries one, with the
  same layout but without the `status` and `success` keys. This was true in
  all 68 matches. Use the block of the last part. [verified, 2026-10]
- The even parts from part 2 up hold no spawns: the ECS creations of the
  player units are only in part 0 and the odd parts. Reading only those
  parts gave the same spawns as all parts in 151 of 151 squadron battles.
  [verified, 2026-12]
- An even part from part 2 up is a snapshot: a nearly incompressible outer
  stream with a type 8 packet, then MPI packets with inner zstd blobs (mission
  objects, and the player table with a mission block that holds a `spawns`
  count for each uid), then the type 1 and type 5 packets. It holds no player
  unit names. [verified, 2026-12, 541 even parts of 151 squadron battles]
- The zstd stream of a part decodes from a prefix, in 128 KB blocks. Part 0
  plus a `Range` prefix of part 1 gives the early spawns. The spawns decoded
  from such prefixes were the same as from the full files in 229 of 229
  squadron battles. [verified, 2026-12]
- Spawns in squadron battles (229 battles, 3,659 players): 3,620 players used
  one vehicle, 38 used two and 1 used three. The first spawn came at a median
  of 19 s, 90% by 91 s; 9.5% of first spawns are after part 1.
  [verified, 2026-12]
- In the results BLK, `captureZone` > 0 only with a ground vehicle as the
  last vehicle (599 of 599 players). [verified, 2026-12]
- The results BLK of the last part holds a `player` block for each player:
  `name`, `clanTag`, `userId` (text), `team`, `squadId`, `kills`,
  `groundKills`, `navalKills`, `humanKills`, `teamKills`, `aiKills`,
  `aiGroundKills`, `aiNavalKills`, `assists`, `deaths`, `captureZone`,
  `damageZone`, `score`, `awardDamage`, `missileEvades`, `isBot` and
  `autoSquad`. The root has `status` and `timePlayed`. A `matchingInfo`
  block has one child for each uid with the player's `mrank` and
  `crafts_info`. The stats were equal to the final scoreboard for 96 of 96
  players in 6 squadron battles. [verified, 2026-12]
- The part order is in the packets. [verified, 2026-10, 792 parts of 68
  matches]
  - Each even part ends with an empty type 1 packet, then a type 5 packet.
  - Each other part, except the last, ends with a type 5 packet.
  - The type 5 body is a `uint16`: part + 1 after an even part, part + 2
    after an odd part. So part 2N holds the state at the start of part
    2N + 1. Part 0 points to part 1, and part 2 to part 3.
  - The last part ends with a type 0 packet and has no type 5.
- The client code that ends a segment does the same. When the part number is
  odd, it opens part + 1, writes the type 1 packet and the type 5 packet, and
  then opens part + 2. The player has replay anchors (`moveToAnchor`,
  `get_replay_anchors`), so the even parts are probably the seek points for
  rewind. [verified for the order, probable for the purpose, Linux client
  2.59]

`wrpl-inspector`'s `OpenPartedReplay` and `WrplReplayParser`'s
`ServerReplayReader` both follow this rule. A client replay is a single
self-contained file; `isServer` is false and there are no parts.

### 2.7 Client replays

Most facts here come from version `0x00018C1C` (game 2.59).

Two client replays of custom air duels (game 2.59, 1.8 MB and 2.5 MB, header
`version` `0x00018C1C`) gave these results. [verified, 2026-10]

- **The zstd frame has no content size.** `ZSTD_getFrameContentSize` gives
  "unknown". A decoder that then uses a fixed output buffer fails when the
  stream is larger. `@bokuweb/zstd-wasm` `decompress()` uses a 1 MiB default
  and fails with error code -70 (destination too small). Use a streaming
  decoder, or give a larger buffer. Server parts are small, so they did not
  show this problem.
- **ECS entities read as in server replays.** All 172 `player_unit` entities of
  four client replays gave `uid`, `unit__playerId` and `unit__className` with the
  layout of 2.4b. (A reader with the 2.58 component layout got none.) One unit id
  holds all the rounds of a duel. [verified, 2026-12]
- **Type 7 packets are full ECS states.** One comes every 60 s (the header
  `snapshotPeriodSec`). Body: `uint16` entity count, then for each entity a
  `uint8` 0, the entity id, a varint size and the same block as in an ECS
  creation (2.4b). Template and component indexes start again in each packet.
  Then comes a `uint16` template count and for each template a varint id and its
  definition, with its own component indexes, and 8 bytes `01 00 00 00 00 00 00
  00`. [verified, 2026-12, 135 of 135 packets read to the last byte, 15,817
  entities]
- **The kill record ties a unit id to a player.** The kill message is an MPI
  (type 4) packet whose payload starts with `02 58 58 F0`, then a 32-field
  `IdFieldSerializer` table. The fields that were checked:

  | Field | Type | Meaning |
  |---|---|---|
  | 1 | `uint32` | Killer's player slot index (the slot table index). `0xFFFFFFFF` when there is no killer. |
  | 2 | string | **Killer's** vehicle name, for example `f_16a_block_15_adf`. Empty when there is no killer (a crash). |
  | 3 | `uint16` | Victim unit id (low 11 bits), the same id as the flight stream. |
  | 4 | `uint16` | Killer unit id (low 11 bits). `0xFFFF` for a crash with no killer. |
  | 10 | string | Weapon or round name, for example `ap_i_t` or `he_frag_i`. |
  | 11 | `uint32` | Death reason, the same code as the second value of `dummyForDeathInfo` (2.4b): mostly 14 (also 11, 16, 17, 18, 21, 31) on ground units, mostly 0, 1, 3, 9 and 10 on aircraft. Where both records were found, they were equal in 724 of 725 kills of 2.59, 2.61 and 2.63. [verified, 2026-12] |

  Fields 1 and 4 together give the unit id of each player who scores a kill.
  The kill counts that this gives agree with the kills and deaths in the
  results BLK.

  Field 2 names the killer's vehicle, not the victim's, although decoders
  often call it the victim unit. Five client replays of duels were checked
  against the pilots' own report of who flew what. With field 2 read as the
  victim's vehicle, the two pilots got each other's aircraft in every file.
  Read as the killer's vehicle, every file was correct. Crash records, which
  have no killer, have an empty field 2. [verified, 2026-10]
- **Two MPI messages carry hits.** They use the same 32-field table after a
  4-byte signature. Server replays have both too.
  - `02 58 56 F0` is 0xF056 `TextCriticalHitReport` (2.4c). Field 1 is the
    victim unit id, field 3 the **attacker's** vehicle name, and field 4 the
    attacker unit id (`0xFFFF` with field 5 = 1 for a fire). Older versions of
    this page called field 3 the victim's vehicle. Where the two vehicles were
    different and the attacker was named, it was the attacker's in 212 of 212 messages. With a fire the name can also be of another vehicle. [verified, 2026-12, 2.59, 2.61 and 2.63]
  - `02 58 18 F1` is 0xF118 `UnitDamagePartKill`. Field 1 is the damaged
    aircraft, and field 2 is the global part id (`int16`, −1 also occurs): the
    ids name airframe parts such as `tail_dm`, `wing_l_dm` and `pilot_dm` in the
    part name list of the same game version. It comes in bursts, often several
    messages in the same millisecond. In a client replay it holds only the hits
    of the replay author (the hit marker). [verified, 2026-12, 1,404 messages; the "only the author" rule is from 2.59 duels] In a duel where the author died three times to
    gunfire, no message named the author's unit, and all of them named the
    opponent. So a client replay gives the author's hits on others, but not
    the hits that others make on the author.
- **The ECS create record names the vehicle.** In the type 6 packets that
  create a player aircraft, the vehicle name (a length byte, then the name) is
  followed by a mission slot name such as `t2_player03_0` (also with a length
  byte). There is one record for each player aircraft. This record
  is the source of the vehicle name of a player who never scores a kill.
- **The results BLK of a client replay** holds `timePlayed`, `authorUserId`,
  `author`, an empty `matchingInfo`, a `player` list (`name`, `clanTag`,
  `userId`, `team`, `kills`, `deaths`, `assists`, `score`, and more; unused
  rows have `userId` `-1`), and `uiScriptsData`. It has no `crafts_info`, so it
  does not name the vehicles.
- **The settings BLK of a client replay** (binary BLK, the same format as the
  results BLK) holds the mission settings: `name`, `level`, `type` (for example
  `domination`), `chapter`, `environment`, `weather`, `timeLimit`,
  `scoreLimit`, `userMission`, `allowedUnitTypes`, `missionType` flags, and
  `stars` (date, time and position). It has no gun-lock or weapon-delay value.
- **The cockpit message 0xD04A (`ReplayCockpitParams`) holds the author's
  instruments.** It occurs only in client replays, once per flight-model sync
  of the author's aircraft (for example 7,758 messages for 7,771 syncs). The
  packet begins `03 58 4A D0` and the message payload contains a compressed
  bit length followed by a nested bitstream. That stream holds a `uint16`
  count, then that many pairs of a `uint16` id and a `float` value. The length
  prefix is variable length: it occupies one byte for 0–2 parameters, two for
  3–340, and three starting at 341. Validate that the declared nested length
  and parameter count fit before reading the pairs. The set of ids
  changes with the aircraft. The client reads 522 instrument slots (ids 0 to
  521) and sends only the slots with `|value| > 0.00001`. Thus a missing id
  means a zero value, not an unknown one. [verified, Linux client 2.59,
  static analysis] Checked against the author's track in four duels
  (r is the correlation): [verified, 2026-10]
  - 0: airspeed in m/s (r = 0.98–1.00, 0.93–0.96 of the track speed).
  - 39: vertical speed (r = 1.00).
  - 40: altitude. It is in metres for the J-10A and the Bf 109, and in feet
    for the Spitfire and the F-16A (6,249 ft for a track height of 1,918 m).
    41 is the same value modulo 1,000.
  - 52: roll angle in degrees (r = 0.93–0.98). 53: pitch angle in degrees
    with the opposite sign (r = −1.00).
  - 240, 247 and 248: throttle of each engine, 0 to 1.1. 1.1 is WEP or full
    afterburner. It is −1 after the engine is lost.
  - 81: engine RPM (about 3,000 at full throttle on the Spitfire).
  - 75: probably manifold pressure on the props (0.6 to 2.9). It follows the
    throttle (r = 0.90–0.92).
  - 135 and 141: probably engine temperatures (oil, water or gas). 141 is
    about 60 to 140 on props and reaches about 980 on jets. 135 showed in one
    of 4 replays (60 to 106). Both drop back at a respawn.
  - 195: fuel left, probably in kg. It falls through a sortie and jumps back to
    the full value at a respawn (checked in 4 client replays: about 89 on a
    prop, about 990 on a jet). [verified, 2026-12]
- **Tank cameras in server replays.** A ground vehicle's player camera
  comes in MPI message 0xF0CC (`UnitCamera`), sent to the unit's own
  object, about 8 times per second for each player. In the raw packet the
  object is `ff 0f` and bytes 2–3 (for example `81 80`) name one player's
  current vehicle: the key starts at that vehicle's spawn and ends at its
  death. Little-endian `float` values of the 63-byte packet: the camera
  quaternion at byte 11, the camera offset from the vehicle position at
  byte 27 (about 8 to 10 m in the third-person view), the unit direction of
  the gun aim circle in world axes at byte 39, and the zoom at byte 53
  (1.192 in the normal view, 5 to 11 in the gunner sight). In the gunner
  sight of a casemate tank destroyer, the aim yaw followed the hull yaw
  (median 7.9°). Aircraft of players send the same message in server replays.
  [verified, 2026-10; aircraft 2026-12]
- **The client camera 0xD043 (`ReplayCameraParams`)** occurs only in client
  replays, with a fixed length of 70 bytes and about 6 messages per flight-model
  sync. It is an id-field message: field 1 the camera quaternion (the view
  direction is (0, 0, 1) turned by it), field 2 the camera offset from the
  aircraft in world axes (median 16 m, behind the view direction), field 3 a
  `float` zoom (1.0 in the normal view), field 4 the same offset in the axes of
  the aircraft (x along the nose), field 5 a unit direction close to the view
  direction (probably the mouse aim), field 6 a bit (always 0), field 7 a
  `uint16` (always 1). [verified, 2026-12, 182,792 messages; field 5 probable]
- **A mission's gun lock is not in the replay.** Two client replays of a
  custom air-duel mission with a TSS-style gun lock (25 rounds) were checked.
  For the TSS duel missions and their gun lock, see
  [10-sre-tss-info.md](10-sre-tss-info.md) section 6.1.
  No packet kind marks the unlock: none occurs 28 to 32 s after the round
  starts more often than at control offsets, and no packet text names a lock,
  a timer or a countdown. The mission script enforces the lock on the server.
  It shows only in the hits: the earliest hit in a round came 21.5 s after the
  MPI message `02 58 37 F0` and about 29 s after the previous round's kill.
  `02 58 37 F0` occurs once per round, 6 to 8 s after the kill that ended the
  previous round. [verified, 2026-10]
- **MPI message `02 58 37 F0` (id 0xF037) is a unit detection, not a
  respawn.** The game's message table names it `UnitDetected`. The payload is
  `07 00 06 A B 6c`, with `A` and `B` as `uint16` unit ids. For aircraft, `A`
  and `B` were always on opposite teams.
  An aircraft id is its uid. A ground vehicle id is `0x0800 | uid` (for
  example `0x0824` for the vehicle with uid 36). Data from 22 server
  battles and four client duels: [verified, 2026-10]
  - In four 2v2 to 4v4 jet battles it occurs 10 to 16 times, at 1.2 to
    8.4 km. Some pairs occur in both directions, some in one direction only,
    and some again after a pause. One aircraft can be `A` for two or three
    enemies at the same moment.
  - In a combined-arms battle it occurs 60 times: 52 between ground vehicles,
    6 between an aircraft and a ground vehicle, 2 between aircraft.
  - In four client air duels, `A` was always the replay author and `B` the
    opponent. The author was found by matching the cockpit altitude
    (0xD04A) to the tracks. Many entries come less than 0.5 s after one of
    the two aircraft spawns while the other is already in the air.
  - `A` is the unit that spots `B`, and `B` gets the red mark on `A`'s
    screen. The proof is the tank aim direction (below). In 29 tank duels,
    after the entry, the aim of `A` turned onto `B` (into 20° around it)
    0.30 to 0.85 s later in 17 of 143 cases (12%). At 8,015 random moments
    this happened in 3.4%. The aim of `B` turned onto `A` in 6 of 143 (4%),
    the same as chance. The delay is a human reaction time: the player of
    `A` turns to the new mark. A second set of 18 fresh duels gave 7 of 75
    (9%) against 3.9%. This agrees with the client replays, which hold only
    the entries where `A` is the author.
  - The aim does not show when an entry comes. At the entry, both tanks had
    the other within 40° of the aim in 61 of 68 cases.
  - In air battles some ground ids name no unit of the battle's unit list,
    probably the ground targets of the map.
  - In 11 TSS realistic tank duels (2.59) it occurs 3 to 14 times per
    battle, 91 times in all, at 28 to 1,169 m. Most pairs come in both
    directions, often less than 2 s apart (25 times within 5 s). The same
    `(A, B)` comes again after 6 to 105 s (median about 30 s), so a lost
    spot gives a new entry later. No message marks the loss of a spot.
  - A shot does not cause it. Only 2 to 7% of the entries came less than 3 s
    after a shot by `A` or `B`, near the 2 to 6% for a random moment.
  - In six TSS realistic air duels (Bf 109 E) it occurs once per round in
    each direction, at about 1.4 km, mostly less than 0.5 s apart, at the
    spawn.

### 2.8 Kill credit in a mid-air collision

In a mid-air collision that one aircraft survives, the game gives the kill to
the aircraft that survives. The kill record has no weapon and no crash flag.
At the same moment, the victim gets a damage record with no attacker
(attacker id 0). In the clearest case, the death reason was "burn" ("Plane
burnt down"), 0.7 s after a head-on pass with an estimated miss distance of
2 m. The guns of that duel were still locked, and neither aircraft fired. The
scoreboard counts the collision as an air kill for the survivor.

Thus a kill with no weapon is not always a crash or a shoot-down. A check for a
near pass (tens of meters) in the second before the death finds these
collisions. In about 700 TSS air duels, 4 more such kills were found.
[verified on one battle in detail, 2026-10]

### 2.9 How the client opens a replay

Static analysis of the Linux client 2.61.0.44. [verified, static analysis,
2026-11, unless marked otherwise]

- **Command line.** The client reads Dagor-style options (`-name:value`,
  `-name=value`, or `-name value`). `-replay:<path>` stores the path in the
  setting `viewReplay`. At startup this takes the same branch as
  `-benchmarkMode`, and the client then calls its replay start function with
  that path. That this mode needs no login is probable, not proven.
  `-replaysDir:<dir>` sets the folder of the replay list.
- **Single file.** The player checks only the identifier `0x1000ACE5` and
  `version == CURRENT_VERSION` (`0x00018C2D` in 2.61). On a mismatch it logs
  `header.version (%u) != CURRENT_VERSION (%d)` and shows a message box. It
  reads the settings BLK, and the results BLK when the `uint32` at 684 is
  greater than 1233. It copies `stars` and `customWeather` (and
  `isPreciseCollisionDetectionEnabled`) from the settings BLK into the mission
  settings, so these values in the file control the time of day and weather of
  the playback. No hash, signature or CRC check of the file was found.
- **Parts.** To change segment, the player takes the folder of the current
  file and opens `<folder>/%04d.wrpl` with the part number. The next part to
  prefetch is `(part + 1 & ~1) + 1`, from the header `replay_part_number`. So
  a folder of server parts plays from its `0000.wrpl`.
- **Folder form.** A path that ends in `/` is a parted replay. The player
  first reads `<path>meta.json`. The key `version` must equal the current
  format version (else `incompatible replay protocol %d (expected %d)`). When
  `game.endTime` is 0 (a battle in progress) it starts at the part
  `lastKeyFrameId`, else at part 0. Other keys of this file are not known.
- **Local HTTP control.** Beside the `/editor/fm_*` handlers of the local web
  server (probably the 8111 server) the client has `GET /replay/status`
  (answers `{"status":"%s", "version":%d}`) and `GET
  /replay/start?uid=<own user id>&position=<0..9999>&url=<base>&timeline=0|1`.
  The second plays `<base>/<position as %04d>.wrpl`. Both accept only
  127.0.0.1. `/replay/start` refuses with `not logged in`, `game is loading or
  in progress`, `replay playing is in progress`, `invalid user` or `bad
  request`. So it needs a logged-in client in the hangar.
- **Log lines.** Replay lines in the client log have the channel `REPL`:
  `startPlayInternal '<path>'`, `ReplayPlayer::startPlayReplay(): room
  sessionId:%llx file:'%s' ver:%u`, `replay initial loading started`,
  `replay initial loading completed (%i) in %i ms`, and `applying
  PT_ECS_MSG_ID_SYNC` for the type 8 packet. [verified, client log 2.61]
  The client records to a temporary `__tempNNN.wrpl` first and saves the
  `#<date>.wrpl` file in `Replays` later. [verified, client log 2.61]
- **Tank HUD STAB / LWS / IRCM in playback.** The damage-indicator script
  (`reactivegui/hud/tankHudDebuffs.nut`) draws STAB and LWS hidden at -1,
  red ("dmg") at 2, dark ("off") at 0 and white ("on") otherwise; IRCM is
  hidden at -1, red at 2, dark at 3 and white otherwise (so 0 is drawn as
  on). In the client one tank HUD updater is the only writer of these
  values. STAB = -1 when the weapons have no stabilizer, 2 when any part in
  the stabilizer part list of a stabilized weapon has hp 0, else 0 / 1
  (off / on). That list is the weapon's `stabilizerDmPart` names; when the
  weapon has none, the client uses `fire_control_system_dm` +
  `power_system_dm`, and drops names the damage model does not hold. In
  replay playback the updater returns early for every unit, also for the
  hero chosen by a double-click: the unit flag test `& 0x1000014` is
  non-zero. So the replay never sets these indicators. The HUD shows the
  values of the viewer's own last live tank, kept in a HUD object that lasts
  for the whole client process. A red STAB in a replay is then a leftover,
  not data from the file. [verified: static analysis of 2.61.0.44 + gdb
  breakpoints during playback (updater entered with a hero but returned
  before the values; stored STAB 2 across three replay loads), a built unit
  and a copied real unit both showed the same red STAB, 2026-11]

**Rebuilding a file.** The settings BLK and the results BLK (FAT, leading
byte 0x01) re-encode byte for byte from the decoded tree only when the name
map keeps its stored order. The name map is in the order the game added the
names (child block names come between the parameters of the parent), not in
the serialized order. The packet framing re-encodes byte for byte: every size
prefix uses the smallest form. The zstd frame of a server part did not
re-encode byte for byte with the reference zstd 1.5.7 at any level from -5 to
19 (same frame flags: no content size, no checksum, window 2 MiB). A rebuilt
file therefore needs a fresh zstd frame and is compared by the decompressed
stream (checked on the 6 parts of one battle). Server parts carry the time in
absolute milliseconds of the battle, so the packets of parts 0, 1, 3, 5, ...
join into one continuous stream. [verified, 2026-11]

---

## 3. The two parsers compared

### 3.1 `WrplReplayParser` (C++, with Python bindings)

The most complete parser. It reconstructs the whole match into a `ParserState`:
players, teams, mission zones, chat, battle messages, ECS entities, and unit
positions from the FM (flight) and GM (ground) sync streams. It reads client
replays and segmented server replays (`ServerReplayReader`). It offers a full
decompress reader and a streaming compressed reader. It loads `VROMFs`
containers for templates and translation. It exposes the whole API through
`pybind11` bindings for prototypes and test oracles. It also ships the standalone
`ClogDecryptor`. Its `CURR_MAGIC` is `0x00018C0B` on the `main` branch and
`0x00018C37` (game 2.63) on `develop`. [checked 2027-01-01] When the version is
different, it rejects the replay. `char.vromfs.bin`
loading is done. A VROMFs repacker is still a TODO item.

### 3.2 `wrpl-inspector` (Go, with a dear-imgui GUI)

A Go library (`wrpl`) plus a GUI (`inspector`). The library parses the header,
the settings and results BLK, and the packet stream. It has pluggable parsers
for chat, most of the ECS system, awards, kills, full-precision ground movement,
aircraft state, camera angles, critical and fatal damage, and player
information. The GUI adds a kill log and a map view. It downloads a server
replay from a session id and combines the segments. It shares the packet-stream
and ECS reverse-engineering approach with `WrplReplayParser`. It does not build a
single unified domain model as large as the C++ `ParserState`; it exposes
per-parser results instead.

### 3.3 How they differ

- **Language and target.** C++ (native and Python) and Go (native and GUI).
- **Depth.** The C++ parser builds the fullest domain model and loads VROMFs.
  `wrpl-inspector` gives per-parser results and an inspection GUI.
- **Server replays.** Both read and combine segmented server parts, with the
  same even/odd part rule and the same per-part timestamp handling.
- **The framing is shared.** Both implement the same magic check, the same
  1234-byte header, the same variable-length size prefix, and the same
  timestamp-inheritance rule. They agree on the packet-type numbers.

### 3.4 The carve model (wrpl-inspector)

[wrpl-inspector](https://github.com/maxsupermanhd/wrpl-inspector)
(Go) carves one match out of the replay parts into a `CarvedReplay`. It is the
ingest backend behind the heatmap stats
(see [07-terrain-maps-and-missions.md §4](07-terrain-maps-and-missions.md#4-coordinate-systems)). Its
data model is a good summary of what a replay yields:

- `Kill`: time, killer and victim (player id, model, entity index, position),
  and weapon.
- `Damage`: time, a variant (`Hit`, `Critical`, `Severe`), offender and
  offended, and a fire flag.
- `Entity`: player id, entity index, model name, and the position path.
- `Player`: id, name, clan tag, team, crafts, and the scoreboard stats from the
  results BLK (kills, deaths, assists, score, capture, and more).

Its `cmd/service` exposes an HTTP ingest API: `POST /api/0/carve/bundle` takes a
tar of replay parts and returns a tar of `carve.json` and `carve.gob`. The repo
is AGPL-3.0.

---

## Repository status

- **`WrplReplayParser`** — C++ with Python bindings. The most complete parser.
  Supported version `18c0b` on `main`, `18c37` on `develop`. Working.
- **`wrpl-inspector`** — Go library plus a GUI. Working.
