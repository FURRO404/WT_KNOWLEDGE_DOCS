# data

Reference data files that back the docs. These are datamine-derived, not code.

| File | Description | Doc |
|---|---|---|
| `level_catalog.json` | Every level: key, level path, localized names, map extents, and per-mission lists. 170 levels, 1056 missions, from datamine 2.58.0.24. | [../docs/07-terrain-maps-and-missions.md](../docs/07-terrain-maps-and-missions.md) |
| `dm_part_names_2.59.json` | Global damage-model part id to part name (5,076 names), built from `config/damagemodelparts.blk` of game 2.59. Replay part-kill messages use these ids. | [../docs/03-replays.md](../docs/03-replays.md) |
| `dm_part_names_2.63.json` | The same list for game 2.63 (5,131 names). Ids differ from 2.59. | [../docs/03-replays.md](../docs/03-replays.md) |
| `hudmsg_phrases_2.61.0.64.json` | The kill-feed (battle log) phrases of all 21 game languages: the `NET_UNIT_*` / `NET_PLAYER_*` keys the battle log uses and `streaks/default/other`, raw cell text from `lang.vromfs.bin` of game 2.61.0.64. | [../docs/04-localhost-8111-api.md](../docs/04-localhost-8111-api.md) |
| `icon_glyphs.json` | All 132 `icon/*` text keys: glyph, codepoints, color markup, and which game font draws each one (from `fonts.dynfont.blk`). 2026-10 client. | [../docs/02-file-formats.md](../docs/02-file-formats.md) §3.8 |
| `custom_battle_options_2.61.json` | The 35 custom battle options and the 30 toggles of the custom difficulty: label, values, default, room field, show condition and script source. From datamine 2.61.0.12. The `enforcement` values are inferred. | [../docs/12-matching-server.md](../docs/12-matching-server.md) §6.6 |

Put a new reference file here and add a row above. Keep the file datamine-derived
and non-sensitive.
