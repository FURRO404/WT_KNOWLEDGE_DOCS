# WT Knowledge Docs

A knowledge bank for War Thunder (WT) reverse-engineering work. It holds what we
found about how the game stores data, how it talks on the wire, how it computes
combat, and how the world and the units are built.

## Chapters

| # | Chapter | Topic |
|---|---|---|
| 01 | [Glossary](01-glossary.md) | Terms and abbreviations |
| 02 | [File formats](02-file-formats.md) | VROMFS, BLK/DataBlock, assets, the datamine |
| 03 | [Replays](03-replays.md) | The `.wrpl` replay format and parsers |
| 04 | [Localhost 8111 API](04-localhost-8111-api.md) | The local web API on port 8111 |
| 05 | [Char server API](05-char-server-api.md) | The online `char` server API: minting the JWT (login, 2FA, limits), data reads (profiles, cosmetics, squadrons, leaderboards, prices, Marketplace), state-changing actions, an index of every action name in the client |
| 06 | [Ballistics and armor](06-ballistics-and-armor.md) | Ballistics, penetration, armor, air-to-air missile flight |
| 07 | [Terrain, maps and missions](07-terrain-maps-and-missions.md) | Terrain decode, props, terrain color, coordinates and map transforms, the level catalog, air battle base rules |
| 08 | [Vehicles and models](08-vehicles-and-models.md) | Vehicles, models, camos, X-ray, damage model, flight model data |
| 09 | [Tooling and repos](09-tooling-and-repos.md) | The repositories and tools |
| 10 | [Game modes: TSS, SRE](10-sre-tss-info.md) | Game modes and their APIs: the tournament site (TSS), Squadron Realistic (SRE) ratings and season timing |
| 11 | [Misc game information](11-misc-game-info.md) | Native Linux client windows, focus, audio, launcher flags, Steam detection; the in-game chat (IRC menu chat, battle chat, commands, name privacy); user sights folder and sight settings; research tree economy (wpcost, rank unlock rule, RP penalties) |
| 12 | [Matching server](12-matching-server.md) | The matching server websocket API: frames, login, error codes, call limits, rooms and room lists, the room id and session id, hosts and clusters, presence, game modes |

## How the pieces fit

The game ships its data in VROMFS containers of BLK blocks (chapter 02). The
datamine is that data unpacked. A match writes a `.wrpl` replay of BLK plus a
packet stream (chapter 03). While a match runs, the game answers a local web API
on port 8111 (chapter 04) and talks to the online `char` server (chapter 05).

Chapter 06 covers the combat math. Chapters 07 and 08 cover the world and the
units that move in it, from the static datamine. Chapter 07 also covers world
axes, the change from world positions to map positions, and mission rules.
Chapter 09 lists repositories and tools. Chapter 10 describes the TSS
tournament API and the SRE squadron rating. Chapter 11 holds other notes, for
example on the game client and the launcher. Chapter 12 describes the matching
server.

## Data sources, in short

- Datamine: static game files. Truth for shell stats, armor, models, levels.
- Replay (`.wrpl`): the recorded state of one match.
- Port 8111: a live, local, read-only telemetry feed while you play.
- `char` server: the online account and inventory API.
- TSS site: the public tournament API, with brackets, results and replay ids.
- SRE rating: the personal and squadron `dr_era5_hist` values from the `char`
  server. The rating settings are in the static datamine.

## Data

Reference data files live in the `data/` directory of the repository:

- [`level_catalog.json`](https://github.com/FURRO404/WT_KNOWLEDGE_DOCS/blob/master/data/level_catalog.json)
  — every level's key, path, localized names, map extents, and per-mission
  lists. 170 levels and 1056 missions, from datamine 2.58.0.24. See
  [chapter 07](07-terrain-maps-and-missions.md).

## Sources

These public repositories back the facts in this bank. Chapter 09 lists them
with their role, and each chapter names its own initial research and
contributors at the top.

Game engine and data:

- DagorEngine — https://github.com/GaijinEntertainment/DagorEngine
- War Thunder Datamine — https://github.com/gszabi99/War-Thunder-Datamine

Format tools:

- wt-tools — https://github.com/klensy/wt-tools
- Dagor Asset Explorer — https://github.com/quentin-dh/Dagor-Asset-Explorer
- wt_ext_cli (WOSF) — https://github.com/Warthunder-Open-Source-Foundation/wt_ext_cli
- wt_blk (WOSF) — https://github.com/Warthunder-Open-Source-Foundation/wt_blk
- WtFileUtils — https://github.com/LivingTheDagor/WtFileUtils
- WOSF organization — https://github.com/Warthunder-Open-Source-Foundation

Replays:

- WrplReplayParser — https://github.com/LivingTheDagor/WrplReplayParser
- wrpl-inspector — https://github.com/maxsupermanhd/wrpl-inspector (the carve and ingest work started in the now-archived https://github.com/maxsupermanhd/wrpl-inspector-private and moved here)
- wt_sensor (WOSF) — https://github.com/Warthunder-Open-Source-Foundation/wt_sensor

Ballistics:

- wt_ballistics_calc (WOSF) — https://github.com/Warthunder-Open-Source-Foundation/wt_ballistics_calc

Maps, heatmaps, stats:

- wt-heatmaps — https://github.com/maxsupermanhd/wt-heatmaps
- Minimap pictures — https://github.com/LivingTheDagor/WtMiniMapPictures

## Credits

- Compiled by FURRO404 (https://github.com/FURRO404).
- Reviewed and redacted by llamaz (https://github.com/llama-for3ver).
- Reviewed, with editorial advice, by Max (https://github.com/maxsupermanhd).

Each chapter names its initial research and its contributors at the top.
