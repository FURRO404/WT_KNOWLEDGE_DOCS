# 10 — Game modes: TSS tournaments and Squadron Realistic

> Initial research: FURRO404, TSS API capture and squadron rating decode. https://github.com/FURRO404
> Contributors: War-Thunder-Datamine by gszabi99 (the `clanDuel` settings).

This document has two parts:

- Sections 1–8: the public data API of the War Thunder Tournament Service
  System (TSS), `https://tss.warthunder.com`, and the tournament replay page
  and CDN.
- Section 9: the rating of Squadron Realistic Battles (SRE, also called SQB),
  the squadron roster and ratings from the `char` server, and the datamined
  rating settings and the season timing.

New information about the game modes (their APIs and their rules) goes in
this chapter.

The TSS source is empirical research against the live site on 2026-09-24
(about 70 requests, no login) and a read of the site JavaScript
(`static-tss.warthunder.com/js/script.js?v=113`).

Each fact carries a marker:
- **[verified]**: seen in a live reply.
- **[js]**: read from the site JavaScript, not seen in a live reply.
- **[datamine]**: a value in the unpacked game files.
- **[inferred]**: a conclusion that was not tested.

For the replay and session ids that TSS links to, see
[03-replays.md](03-replays.md). For vehicle ids and the economic rank, see
[08-vehicles-and-models.md](08-vehicles-and-models.md). For the `char` server
transport and the BLK reply format, see
[05-char-server-api.md](05-char-server-api.md).

---

## 1. Transport

- There is one endpoint: `https://tss.warthunder.com/functions.php`. The field
  `action` selects the call. [verified]
- A call is a form-encoded POST or a GET with query parameters. Most calls
  accept both. `DetailTournament` works only as a GET, and a POST returns an
  empty body. [verified]
- The replies are JSON, but the server labels them `Content-Type: text/html`.
  [verified]
- The public calls below need no login, no cookie and no token. The server sets
  `PHPSESSID` and `lang=en`, but a client does not need to send them back.
  [verified]
- The server sends `Cache-Control: no-store, no-cache` and no ETag or
  Last-Modified. A client must compare payloads itself to find changes.
  [verified]
- No rate-limit header and no HTTP 429 came back at about one request per
  2 s. The limits are not known.
- All times are Unix epoch seconds in UTC. Most numbers arrive as strings.
  [verified]
- The parameter name for the tournament id changes between calls: `id`,
  `tournamentID` or `tournamentId`. Use the exact name in the tables below.
  [verified]
- Some field names are Gaijin spellings: `single-elumination`,
  `double-elumination`, `coutnryFlag`, `tornamentStatusStyle`,
  `confarmationTeam`. [verified]

## 2. Tournament list: `GetActiveTournaments`

`POST action=GetActiveTournaments`. The reply is about 250 KB. The site sends
`countCard=N`, but the server ignores it and returns the full list. A region or
cluster parameter changes nothing. [verified]

```json
{"status":"OK","my_rating":{"userID":0,"rating":"no_rating"},"countViewTournament":14,
 "data":[{"tournamentID":"25923","nameEN":"Firestorm 4v4 AA Division","typeTournament":"swiss",
  "cluster":"EU","teamSize":"4","minTeamSize":"1","maxTeamSize":"5","amountTeam":"32",
  "countAllTeamsConfirm":"0","dateStartReg":"1790056800","dateConfirmation":"1790545799",
  "dateStartTournament":"1790545800","dateEndTournament":"1790632200",
  "prize_pool":"11250 Golden eagles","icon_tournament":null,"status":"1","active":"0",
  "gameMode":"RB","statisticGroup":"mixed","blitz":"1","rating_a":"0","rating_b":"100000",
  "timeWinnerStr":"1790546400, 1790547420, ...","timeFinal":"1790638920"}]}
```

- The list holds all upcoming tournaments (`status` "1") and the finished
  tournaments of about the last 29 days (`status` "0"). On 2026-09-24 it held
  29 upcoming and 275 finished rows. [verified]
- `active` was "0" on all 304 rows, upcoming and finished. No tournament was
  live in any sample, so the value while a tournament runs is not known. The
  site JavaScript does not read `active` from a list row. Do not use it until a
  live sample shows what it means. [verified values, js]
- `typeTournament`: `single-elumination`, `double-elumination`, `swiss`.
  [verified]
- `gameMode`: `RB`, `AB`, `HB`. HB means Historical Battles, the TSS name for
  Simulator Battles (SB). In the game files `historical` means RB, not SB.
  [verified]
- `statisticGroup`: `tank`, `aircraft`, `ship`, `mixed` (tanks and aircraft).
  [verified]
- `teamSize`: 1, 2, 3, 4, 5 and 8 were seen. `minTeamSize`–`maxTeamSize` is the
  roster size. [verified]
- `rating_a`–`rating_b` is a gate on the player PvP rating, the same scale as
  the `pvp_ratio` that `infoTeam` returns. This TSS rating is not the SRE
  rating (section 9.1). `0`–`100000` means no gate. The
  "Division" events use caps such as `0`–`1215` or `0`–`1300`. The site filters
  the list against the viewer rating in the browser. [verified values, js filter]
- `cluster` was "EU" on every row, also for events that start at times for
  other regions. [verified]
- `amountTeam` is the maximum number of teams. `countAllTeamsConfirm` is the
  number of confirmed teams (section 5). [verified]
- The site caches this list for 20 minutes in the browser. [js]

### 2.1 Banner image

`https://tss.warthunder.com/icon_tournament/{name}.png`. `{name}` is
`icon_tournament` when it is not null, else `md5(str(tournamentID))`. The
detail reply gives the full file name in `icon_name`. [verified]

### 2.2 Tournament page

`https://tss.warthunder.com/index.php?action=tournament&id={id}`. The page is a
JavaScript shell. The HTML holds no tournament data. [verified]

Changes seen on 2026-12-27, with one tournament live: [verified]

- `status` and `active` are JSON numbers, not strings. Accept both forms.
- The live tournament had list `status` 1 and `active` 1, and the detail had
  `tournamentStatus` `live`, `status_live` "" and `status_bracket` null. All
  other rows had `active` 0. `get_about_info` still gave `active` 0 for the
  live tournament.
- 30 minutes after the start, `dateEndTournament` was still the placeholder
  (start + 86400).
- A list row also has `nameRU`, `groupType`, `tournamentBracket`,
  `type_access`, `ticket_access`, `countAllKeyAccess`, `teamInGroup`, `teamID`
  and `user_tournament`. Their meaning was not tested.

## 3. Lifecycle and times

| Phase | List `status` | Detail `tournamentStatus` / style | `status_registration` |
|---|---|---|---|
| Registration open | "1" | `open` / `success` | "" |
| Live | "1" [inferred] | `live` / `danger` [js] | not seen |
| Finished | "0" | `past` / `default` | "off" |

- The site computes the status as follows, and the server value matched it on
  every sample: `past` when `dateEndTournament <= now`, else `open` when
  `dateStartReg <= now <= dateStartTournament`, else `live` when
  `dateStartTournament <= now <= dateEndTournament`. [js, verified match]
- No tournament showed before its registration opened. Registration opens at
  06:00 UTC on almost all rows (303 of 304). For the usual events it opens
  3.3 to 7.5 days before the start. Special events (qualifiers and finals of a
  series) opened up to 18 days before the start. [verified]
- Before the start, `dateEndTournament` is a placeholder: exactly
  `dateStartTournament + 86400`. After the end, the server writes the real end
  time. A multi-day final had a real end 251 hours after its start. Do not use
  it as an end time before the tournament is finished. [verified]
- `dateConfirmation` is `dateStartTournament - 1`. Registration closes at the
  start. [verified]
- A timed check-in exists only when `get_about_info` gives `check_in` "1". The
  site then shows a check-in deadline at `dateStartTournament - 3600`. `check_in`
  was "0" on every sample. [verified values, js rule]
- `status_live` and `status_confirmation` were "off" on every sample, before and
  after. `status_bracket` was `false`. [verified]
- `timeWinnerStr` and `timeFinal` (list) and `dateBattle.playOffTime[]` and
  `dateBattle.final` (detail) are the planned round times. [verified]

## 4. Tournament detail: `DetailTournament`

`GET functions.php?action=DetailTournament&id={id}`. The reply is a flat
object of about 60 KB, with no `data` wrapper. It also works for tournaments
older than the list window. [verified]

```json
{"tournamentID":"25920","nameEN":"2x2 RBm Tanks","typeTournament":"single-elumination",
 "typeTournamentShort":"SE","difficulty":"realistic","gameMode":"RB","teamSize":"2",
 "maxTeamSize":"2","amountTeam":"64","cluster":"EU","timeLimit":"15","maxRespawns":"3",
 "isLimitedAmmo":"1","amountBattles":"1",
 "countryTeamA":"usa, germany, china, ussr, britain, japan, italy, france, sweden, israel",
 "prize_pool":"3600 Golden eagles","countAllTeamsConfirm":"3","tournamentStatus":"open",
 "rewards":{"1":{"place":"1","reward":"Premium Account 3 days (Premium), ... 500 (GE)"}},
 "allLocations":[{"key":"normandy_Conq2","name":"[Conquest 2]\nNormandy","image":"normandy"}],
 "allTechnics":{"usa":[{"image":"us_m47_patton_II","rank":"5","name":"M47"}]},
 "dateBattle":{"playOffTime":["1790514000","1790515020"],"final":"1790519100"},
 "blockRegTournament":{"start":"22.09 06:00 UTC","finish":"27.09  12:49 UTC"},
 "descriptionTournamentEN":"[b]Blitz Tournament 2х2 RBm[/b]\n...",
 "discussion_EN":"[url=https://discord.gg/wt-esport]Discord[/url]",
 "icon_name":"709732b52c5bf782d327f289404e5491.png","listTeams":[],"listTeams_not_confirm":[]}
```

- **Vehicles.** `allTechnics` maps a nation to a fixed list of allowed
  vehicles. `image` is the unit id of the datamine. `rank` is the vehicle rank
  (era I–VIII), the same value as `rank` in `char.vromfs.bin/config/wpcost.blk`.
  The battle rating is not in the reply. Compute it from `wpcost.blk`:
  `BR = economicRank / 3 + 1`, with `economicRankHistorical` for RB,
  `economicRankArcade` for AB and `economicRankSimulation` for SB. Example:
  `us_m47_patton_II` has economic rank 19 → BR 7.3. [verified]
- Every sampled tournament (tank, aircraft SB, naval, mixed) used a fixed
  `allTechnics` list. No sample used the player's own vehicles or a BR range.
  The match data model has `ranksmin`/`ranksmax` fields (section 6), but they
  were empty. [verified]
- `countryTeamA` and `countryTeamB` were the same on every sample. [verified]
- **Maps.** `allLocations[]` gives `key`, a display `name` (with a mode prefix
  and a newline) and an `image` key. [verified]
- **Rules.** `timeLimit` (minutes), `maxRespawns`, `isLimitedAmmo`,
  `isLimitedFuel`, `amountBattles` (games per match), `killLimit`,
  `scoreLimit`, `weather`, `daytime`. [verified]
- **Text.** `descriptionTournamentEN`/`RU` and `regulationsEN`/`RU` are BBCode
  (`[b]`, `[br]`, `[url=...]`). `descriptionTournament` and `regulations` are the
  HTML forms. Entry rules such as "anticheat required" are only in this free
  text. [verified]
- **Status.** The detail also has `status` ("1" or "0", the same value as
  the list row) and `active` ("0"). [verified]
- **Teams.** `listTeams` (confirmed) and `listTeams_not_confirm`. The same lists
  as `GetListAllTeam` (section 5). [verified]

### 4.1 `get_about_info`

`POST action=get_about_info&tournamentId={id}` gives the tournament fields under
`data.tournaments`. The detail does not have `statisticGroup`, `rating_a` or
`rating_b`, and this call has all three. [verified] It also gives `check_in`, `check_captain_online`, `second_chance`, `autoBattle`,
`bronzeMatch`, `rating`, `time_start {timeWinnerStr, timeFinal, startDelayTime,
timeInviteGroup}`, `allRewards` and `missions`. [verified]
`data.tournaments.tournamentName` is an internal id such as
`40405763_1788802280`, not a display name. Use `nameEN`. [verified]

## 5. Teams and registration

`POST action=GetListAllTeam&tournamentID={id}` gives:

- `listTeamsReady`: confirmed teams. The count equals `countAllTeamsConfirm`.
- `listTeamsNotReady`: registered teams that are not confirmed.
- `listTeamsId`: all teams, as an object with `idTeam` keys, not a list.

[verified]

```json
{"idTeam":"<team id>","teamName":"<team name>","teamCaptainID":"<captain uid>",
 "nickCaptain":"<captain nick>","coutnryFlag":"ru","iconTeam":false,"numberMember":3}
```

- **Confirmed** means that the captain confirmed the roster. The confirm
  button shows only when `teamSize <= members <= maxTeamSize`, and the captain
  can undo it (`confarmationTeamRevert`). A team with a full roster can still be
  unconfirmed. [js, verified example]
- `numberMember` is a display row index, not a member count. [verified]
- No registration time exists. `idTeam` is a global auto-increment number, so it
  shows the order of registration. A diff of the `idTeam` sets between two reads
  finds new teams. [verified]
- Teams can leave, disband or lose confirmation, so the sets can shrink. The
  confirmed count of one tournament fell from 3 to 2 in 16 minutes. [verified]
- `POST action=searchAllTeam&tournamentID={id}` gives `usersCount` (the real
  member count), `confirmed`, `typeRegister` and `needPassword`, for
  unconfirmed teams only. [verified]
- `POST action=infoTeam&tournamentID={id}&teamID={idTeam}` gives
  `users_team[] {userID, nick, role ("captain"|"member"), realName, pvp_ratio}`
  and `param_team.confirmed`. [verified]

## 6. Schedule, results and replays

- **Single and double elimination.**
  `POST action=get_shedule_matches&tournamentId={id}` gives
  `data.all_teams[] {teamName (uuid), realName, id_team}` and
  `data.all_matches[] {id, typeBracket, round, teamA, teamB, winner, scoreA,
  scoreB, finished, timeInvite, timeStart}`. `teamA`, `teamB` and `winner` are
  uuids that map through `all_teams`. `typeBracket` values include `Winner`,
  `Looser`, `LooserFinal`, `Semifinal` and `Final`. It returns an empty list for
  Swiss. [verified]
- The schedule times are the plan, not what happened. `timeStart = timeInvite
  + 60`, and the Final `timeInvite` equals `timeFinal`, which can be later than
  the real end. [verified]
- **Swiss.** `POST action=GetArraySwissData&tournamentID={id}&id_group=1` gives
  `data.GroupMatch[] {id, round, teamA, teamB, realNameA, realNameB, winner,
  scoreA, scoreB, statsStatus (1 = played), timeInvite, timeStart}` and
  `data.GroupStage[][] {realName, points, won, draw, defeats, buchholz_points,
  KD, frag}`. The Swiss times match the real play. [verified]
- In a 2026-10 reply, `data.GroupMatch` was not a flat list. It was an
  object of the form `{"0": {"<timeInvite>": [match, ...]}}`, with the matches
  grouped by their invite time. Read all nested lists. [verified, 2026-10]
- **Groups.** `GetArrayGroupData` / `GetArrayGroupDataShort` (`tournamentID`,
  `id_group`). Empty for Swiss. [verified]
- **Bracket tree.** `GetArrayBracketData` / `GetArrayBracketDataShort`
  (`tournamentID`) give the nested tree that the site draws. [verified]
- **Battles of a match.**
  `GET action=getListAllBattles&tournamentID={id}&idMatch={m}&typeBracket={t}`
  gives `[{name, url, winner, statusReplay, host, teamA, teamB}]`. `url` is the
  decimal session id of the replay. `statusReplay` is `view replay`,
  `technical victory` (a forfeit, with an empty `url`) or `wait` [js]. [verified]
- For a Swiss tournament, send `typeBracket=Swiss` with a capital S. The
  lowercase `swiss` gives an empty reply. `getInfoMatch` takes the same value
  in `typeMatch`. [verified, 2026-10]
- **One match.** `GET action=getInfoMatch&tournamentID=&idMatch=&typeMatch=`
  gives the team names, `userListA`/`userListB`, the scores, `timeInviteMatch`,
  `timeStartMatch`, `allBattleTime` and `lisUnits {ranksmin, ranksmax, class,
  maxCount, type}`. [verified]
- More `getInfoMatch` fields, seen in 2026-10: `matchParametrs` holds the
  map that was played (`mission[]`), `killLimit`, `scoreLimit`,
  `isLimitedFuel` and `spectators`. `listDictTeamA` and `listDictTeamB` map
  each `userID` to a nick. Each `lisUnits[]` entry also has the display `name`
  of the vehicle and a `team`. In those replies `ranksmin`, `ranksmax`,
  `class` and `maxCount` were empty. A roster can be larger than `teamSize`:
  the 8v8 events had 9 to 10 players for each team. [verified, 2026-10]
- The map keys in the tournament's `allLocations` do not have the same case as
  the mission files. For example `sinai_Dom` and `tss_rheinland_Dom` are the
  missions `cta/tanks/sinai/sinai_dom.blk` and
  `cta/tournament/tss_rheinland_dom.blk`. Naval maps are
  `cta/ships/<map>/<map>_ndom.blk`. [verified, 2026-10]
- **Player stats of a match.** `POST action=tournamentInfoAll` (`tournamentID`,
  `idMatch`, `typeMatch`). [verified]
- **Final placings.** `POST action=GetStatsTournamentShort&tournamentID={id}`
  gives `readyTopTeamsTournament[] {realName, place, userID, role, FRAG, DEATH,
  ...}`. [verified]
- `tournamentInfoAll` gives `data.matchResults["{matchId}"]`, a list of
  lists of rows `{nick, teamName, userID, values {FRAG, DEATH, EXP_ASSIST,
  EXP_CAPTURE_ZONE, EXP_CRITICAL_HIT, EXP_HIT}}`. It works while the
  tournament runs. It is a source of player statistics with no replay. It has
  no vehicle. [verified 2026-12-27]
- `GetStatsTournamentShort` gives `allUserStats[]` (all players, `place` 0)
  and an empty `readyTopTeamsTournament` while the tournament runs. In finished
  tournaments `FRAG` and `DEATH` are fractions, so they are probably means per
  battle. [verified values, inferred meaning]
- Old tournaments stay readable. `DetailTournament` answered for id 3000
  (January 2018) and `GetStatsTournamentShort` for id 10000 (September 2019).
  Id 100 gave an empty reply. [verified 2026-12-27]
- `GetArrayBracketData` answers `Tournament is not found` for a Swiss
  tournament. [verified 2026-12-27]
- No call gives a per-match result time. `dateEndTournament` (after the end) is
  the only real completion time. [verified]

### 6.1 Air duel missions

- TSS air duels use the missions `gladiators_air_1x1_norespawn`,
  `gladiators_air_2x2_norespawn`, `gladiators_europe_air_1x1_norespawn` and
  `gladiators_europe_air_2x2_norespawn` (`gamedata/missions/cta/planes/duel/`),
  in realistic and simulator difficulty. A "2x2" battle is often played by one
  player on each side. One replay can hold several rounds: the same player uid
  then has one track entity for each round. [verified, 2026-10 data]
- The replay JSON gives these duels an empty `mission_mode`. Some 1x1 duels
  are also played in arcade difficulty. Simulator shows as the `difficulty`
  value `hardcore`. [verified, 2026-10 data]
- TSS team air battles use Air Domination missions, not the duel missions.
  Their `mission_path` is under `gamedata/missions/cta/tournament/`, not
  `cta/planes/`, and their `mission_mode` is `Air Domination`. Examples:
  `korea_#_cap_jets_ad`, `norway_#_cap_jets_ad`, `arcade_canyon_snow_#_cap_jets_ad`,
  `korea_lake_#_cap_jet_ad`, `air_kamchatka_noautocap_jet_ad`,
  `avg_red_desert_noautocap_jet_ad`, `avn_japan_noautocap_jet_ad` (`#` is a
  number). Most are 2v2 and some are 4v4 (45 and 10 in a sample of 60).
  The same folder also holds ground `Domination` missions with tanks, such as
  `tss_normandy_dom` and `tss_rheinland_dom`. Thus a filter on `/planes/` in
  the path finds only the duels. [verified, 2026-10 data, about 3,000 Air
  Domination battles against 900 duels]
- Guns are locked for the first 30 s of each round. In the replay tracks this
  shows as no gun hit earlier than 23.0 s after the shooter's first track
  sample of that round (9,227 gun hits checked), because a track starts about
  7 s into the round. The lock applies to every round, not only the first.
  Missiles are not part of this check. [verified, 2026-10 data]

## 7a. warthunder.com replay page

The replay page `https://warthunder.com/{lang}/tournament/replay/` is a Vue app
that shows only after login. Its API paths (from the page code):

| Purpose | Call |
|---|---|
| Replay list | `GET /{lang}/api/replay`, or `POST` with filter fields |
| One replay | `GET /{lang}/api/replay/{id}` |
| Start the replay in the game client | `GET /{lang}/tournament/watch?sessionId={decimal session id}` |
| Download all parts as a zip | `/{lang}/tournament/replayDownload` |
| Report a player | `POST /{lang}/tournament/claim`, categories from `GET /{lang}/api/replay/claim_categories` |

- **Start replay** sends the session ID in decimal. The page shows it in hex,
  for example `72e390f0000bdcdc` = `8278619900504431836`. Use a 64-bit integer
  (JavaScript `BigInt`) for the conversion. The call needs only the site login
  cookie, and the reply is JSON with a `status` field. `{"status":"ok"}` starts
  the replay in the client that is logged in with the same account.
  `{"error":"SERVER_ERROR_PEER_LOGOUT","status":"failed"}` means that no such
  client is running. [verified, 2026-10]
- Each replay part is a file:
  `https://wt-game-replays.warthunder.com/{hex session id}/0000.wrpl`, then
  `0001.wrpl`, and so on. [verified, 2026-10]
- The CDN path needs all 16 hex digits of the session ID. Some tools write the
  hex ID with no leading zero (15 digits, for example `74b12d40024ef1e`). The
  CDN gives 404 for that form and 302 to the file for the padded form
  `074b12d40024ef1e`. Pad the ID to 16 digits with zeros before you build the
  URL. [verified, 2026-10]
- Session IDs do not always increase with time. Until 2026-09-28 the SQB IDs
  increased, from `0x05eb…` in January to `0x074f…`. From 2026-09-29 the IDs
  come in blocks of 1 to 11 days, and the blocks are not in order:
  `0x6e07…`, `0x72e3…`, `0x0d3e…`, `0x127b…`, `0x4ad2…`, `0x0112…`,
  `0x0be9…`, `0x2b31…` (to 2026-11-06). An ID sort, as numbers or as hex
  text, does not give the match order. To find the newest match, sort by the
  match end time. [verified, about 610,000 SQB matches, 2026-11]
- The CDN sends a 302 to the file on a second host,
  `https://wt-replays-cdnnow.cdn.gaijin.net/{hex session id}/NNNN.wrpl`.
  [verified, 2026-10]
- The CDN is not only for tournaments. It also keeps the server replays of
  normal random battles (ground and air). A client replay holds the session
  ID at header offset 732, so the server replay of the same battle can be
  downloaded with it. 48 of 76 random battles from the previous 3 weeks were
  still there. [verified, 2026-10]
- The CDN host `wt-replays-cdnnow.cdn.gaijin.net` sends
  `Access-Control-Allow-Origin` with the origin of the request (also for
  `github.io` and `localhost`, and also on a 404). A web page can thus fetch
  the parts directly. The `wt-game-replays.warthunder.com` address sends only
  a 302 with no CORS header, so a browser cannot follow it.
  [verified, 2026-10]
- The server uploads the parts while the battle is still in progress, about
  10 minutes behind it. The first part appears about 10 minutes after the
  start, then more parts come about every 90 s. When the battle ends, the
  server uploads the rest at once. In 3 of 3 random battles the last part had
  a `Last-Modified` time 13 to 24 s after the mission success time in the
  client log. So a delay of hours on the replay page is a delay of the list,
  not of the files. [verified, random battles, 2026-12]
- Squadron battles do the same. In 10 of 10 battles (6 to 24 parts) the last
  part was uploaded at the end of the recorded time. Nine of them were
  shorter than 10 minutes, and all their parts came within 2 s. The one long
  battle had its first part at 618 s and its last at 1017 s. [verified, 2026-12]
- Squadron replays do not stay long. On 2026-12-19, 10 of 10 from 7 to 15
  December were there, and 13 of 13 from 21 to 30 November gave 404.
  [verified, 2026-12]
- The CDN limits the request rate. Six parallel downloads gave
  `429 Too Many Requests` for four of them, with an HTML body. Check the
  status before you save a part. [verified, 2026-12]
- To find out if a part exists, send a GET, not a HEAD. A HEAD gives 404 also
  for a part that exists. A GET gives 302, and a GET with a `Range` header
  gives 206. The last part of a replay is the one before the first 404.
  [verified, 2026-10]
- The CDN host `wt-replays-cdnnow.cdn.gaijin.net` serves the parts and
  `meta.json` directly, with no redirect. A request to it saves the round
  trip of the 302. [verified, 2026-12]
- The `ETag` of a part is the MD5 of the file. [verified, 2026-12]
- A request with one `Range` gives 206 with `Content-Range`. A request with
  more than one range is not supported. [verified, 2026-12]
- The results of a finished battle can be read without the full last part:
  a range read of bytes 684 to 687 gives the `uint32` offset of the results
  BLK, and a second range read from that offset to the end gives the BLK
  (7.6 KB for a 16-player squadron battle). The block holds each player's
  stats and the `matchingInfo` (see `03-replays.md` 2.6). [verified, 2026-12]
- The CDN does not keep replays for a long time. On 2026-10-12, all parts of
  sessions from tournaments of 2026-09-24 to 2026-09-28 gave 404, also with the
  padded ID. The example above, which downloaded earlier in 2026-10, also gave
  404. Sessions from 2026-10-01 and later still downloaded. The retention seems
  to be about two weeks. The exact time is not known. Download a replay soon
  after the match. [verified, 2026-10]

### 7a.1 How to get the session id of a battle

The replay holds the full scoreboard, all players of both teams, and the
vehicles. For a random battle, part 0 is on the CDN while the battle runs. For a squadron
battle of less than 10 minutes, all parts come 4 to 17 s after the end (12 of 12
battles, 2026-12-21 [observed]), and part 0 is not there earlier. The CDN needs the session id of the battle. The room
id of a queue battle on the matching server is the session id
([12-matching-server.md](12-matching-server.md), section 7). The routes to the
id:

| Route | State |
|---|---|
| a client of a player in the battle (the client log shows the session id) | works for players who run a tool next to their game. Not for all players. |
| friend presence key `replay_streaming_id` | works only for contacts of the logged-in account |
| the replay site list, searched by player nick or squadron | needs a site login. A fixed query lags 15 to 70 s after the end, median 29 s, because of a 60 s response cache. A query that misses the cache shows the battle 1 to 3 s after the CDN upload (section 7a.2). |
| a third-party web service that streams parsed replays with the server region (section 7a.3) | key needed |
| the session id as a number from the room id | not possible: the high 32 bits are a matching service instance, and the low 32 bits do not count up |
| listing the CDN folder, or scanning ids | not possible and not allowed (the CDN answers `429` for parallel requests) |

* The replay CDN root answers `File not found`. A folder listing answers
  `AccessDenied`. A part file exists only for a known id. [verified]
* The client has no spectator, replay-stream or live-battle service in its
  matching API names, its scripts, its binary strings or its network config.
  [verified]
* The map of a battle is in the replay (part 0). For a squadron battle part 0
  is on the CDN only at the end (see above). See [12-matching-server.md](12-matching-server.md), section 11, for the
  mission pool of a mode.

### 7a.2 The replay site and its list API

* The replay page (`/tournament/replay/`, also on a `live.` host) redirects an
  anonymous request to the Gaijin login (`login.gaijin.net`, a plain form that
  posts `login`, `password`, `action`, `referer`, `fingerprint` and `app_id`).
  Its list requests are not public. A forum report says that the list can lag by
  hours. [verified for the redirect]
* The dynamic pages of `warthunder.com` did not answer in the morning of
  2026-12-20 (the TLS handshake completed, then no HTTP answer), and answered
  normally in the afternoon. [observed]
* The list API is a POST to `/<lang>/api/replay`. An anonymous request answers
  JSON with `items: []`, `limit: 0` and `total_count: 0`, whatever the
  parameters. The game JWT as a bearer header, a `token` header or a cookie does
  not log in. The list needs a site session from the web login. [observed]
* The web login is one form post to `login.gaijin.net/en/sso/login/procedure/`
  (fields `login`, `password`, `action`, `referer`, `fingerprint`, `app_id`; no
  token or captcha in 2026-12 for an account without two-step login). It
  redirects back to the replay page with the site cookies (`identity_sid`,
  `identity_token`, `identity_id`). [verified 2026-12-20]
* The replay page script gives the request body (JSON): [verified 2026-12-20]

      {"gameMode":["arcade","realistic","simulation"],
       "gameType":"clanBattle", "techType":"all",
       "findMissionValue":"", "findUserValue":"", "findUserType":"USERNAME",
       "isUserOwnReplays":false, "rankRange":"", "limit":20, "page":1}

  `gameType` is `clanBattle` (squadron battle), `randomBattle`,
  `squadron_tournament` or `tournaments`. `findUserType` is `USERNAME` or `ID`.
  A search by the uid of one player returned the battles of that player
  (43 squadron battles for the first player tried), newest first.
* The reply holds `items`, `count`, `total_count` (15,155 squadron battles and
  4.78 million random battles on 2026-12-20) and `pagination`. Each item has
  `sessionId` (decimal), `sessionIdHex` (the CDN folder name), `startTime`,
  `endTime`, `missionName` (the map and mode), `partsCount`, `isCompleted`,
  `gameVersion`, `statisticGroup`, `url` (the CDN folder) and `players`
  (`team_1` and `team_2`, each with `userId` and `name`). It has no cluster
  field and no scoreboard. `GET /<lang>/api/replay/<sessionId>` gives the
  replay record and its parts list. [verified]
* Without a login, `GET /en/api/replay/<id>` answers 200 with
  `{"replay":[],"replay_parts":[],"is_member":false}`. A logged-in record
  has no vehicle fields. [verified, 2026-12]
* `partsCount` is the number of the last part file, not the number of files:
  a finished battle has the parts `0000` to `partsCount`. [verified, 2026-12]
* Lag of the list (16 new squadron battles, poll step 3 s): a battle showed in
  the list 15 to 70 s after its `endTime` (median 29 s). All listed items were
  completed. [observed 2026-12-20] The list gives the session id of any
  squadron battle about 30 s after the end. The forum report of a lag of hours
  does not hold for this list.
* The cause of that lag is a response cache on the site server [verified,
  random battles, 2026-12-21]. The headers say `no-store` and
  `cf-cache-status: DYNAMIC`, but one list query gives the same answer for
  about 60 s (58 to 64 s between changes). Each query has its own timer. The
  key includes the language path (`en`, `ru`, `de`, ...), `limit` and
  `findMissionValue`. It does not include an unknown extra field, the order of
  `gameMode`, spaces in `findMissionValue`, or a `limit` above 100 (the server
  cuts it to 100). The list POST also sends `x-ratelimit-limit: 4`.
* A query that misses the cache shows a battle 0 to 3.4 s (median 1.75 s, 14
  battles) after the `Last-Modified` time of its last part on the CDN. A body
  with a different `limit` (60 to 98) on each request, one request every 2 s,
  gave a median of 12.6 s after `endTime` (169 battles, 3.5 to 25.7 s). A
  fixed body polled at the same time gave 35.5 s. So the time to the session
  id is the upload time of the parts plus 1 to 3 s. [verified, random
  battles; the same for squadron battles is inferred]
* The record `GET /<lang>/api/replay/<id>` is cached for more than 300 s per
  language and id. A query string does not change that. Another language path
  gives a fresh record. [verified]
* Battles that still run are in the list. A battle shows when its first parts
  reach the CDN (about 620 s after `startTime`), and `endTime` and
  `partsCount` grow every 90 s while it runs. `endTime` is the end of the last
  uploaded part. No item had `isCompleted` false in about 1,400 polls. The
  list is sorted by `startTime`, newest first, so use `limit` 100. A squadron
  battle longer than about 10 minutes probably shows while it runs, with its
  session id. [verified for random battles; squadron battles inferred]
* The list has no sort or status field (`sort`, `order`, `isCompleted`,
  `status` had no effect). The page has no websocket or event stream. Extra
  item fields: `id` (equals `sessionId`), `policy`, `title`,
  `missionDescription`, `tournamentName`, `totalViews`, `version`,
  `teamNames`, `clanBattle`, `isNewbies`, `gameType`, `gameMode`, `visible`.
  [verified]

### 7a.3 A third-party replay service [observed from its public schema]

A third-party web service streams parsed server replays for squadron battles,
tournaments and random battles, with the server region and a status of
`pending`, `in_progress`, `completed` or `failed`. [unverified]

* The schema says that `status`, `ttp`, `delay`, `cluster`, `tss`, `clan_elo`
  and `elo` do not come from the replay file (so status, region, tournament flag
  and rating fields come from elsewhere). The source of the cluster is not
  known.
* The schema says that the replay id is the session id, and for custom lobbies
  it can equal the lobby id. The service runs logged-in game accounts.
* The newest published schema defines `delay` as the seconds between the battle
  end and the parse. Measured on 600 consecutive squadron battles (2026-12-20):
  median 45 s, 90th percentile 74 s, maximum 144 s. The two stored records of
  174 s and 188 s that were seen first were rare cases and are not typical.
  [observed]
* The delay changed on 2026-12-17. Before 05:00 UTC that day the median was
  16 to 17 s, and battles longer than about 640 s already had a median of
  45 s. From 14:00 UTC that day all battles had a median of 42 to 45 s.
  [observed, all squadron records 2026-11-13 to 12-22]
* The service has a search call, `POST /v1/replays/sort`, with a bearer key. The
  body takes `sortField` (`sqb`, `tss`, `random`), `count` (100 at most),
  `fromTs`, `toTs`, `clanTag`, `playerName`, `playerId`, `missionName`,
  `missionMode` and `fullData`. The reply is MessagePack: a map from the replay id
  to a zstd frame. The frame is an envelope (`schema_version`, `kind`, `body`)
  and the body is the light replay (id, map, mode, start and end time, winner and
  loser tag, `cluster`, `status`, `delay`, squadron points, the scoreboard).
  [observed]
* The `cluster` of 600 squadron battles was EU 44%, CIS 41% and NA 15%. It is not
  predictable from the session id (the low bits show no relation), from the
  squadron region label (free text; CIS-labelled squadrons also fought on the
  EU cluster), from the CDN headers (`x-s3-origin` was `eu-1` for every battle
  of both clusters) or from the strings of replay part 0. The main cluster of a
  squadron, taken from its other battles, was right for 76% of the battles
  (squadrons with 3 or more battles). The source of the cluster is not known.
  [observed]
* The service fills the cluster for random battles too. One page of 100 random
  battles (2026-12-22) gave NA 38, CIS 28, EU 26 and SA 8. A page of 100
  tournament battles was all EU. [observed]
* The replay site does not hold the cluster. The list items and the full
  records (`GET /<lang>/api/replay/<id>`) of 198 squadron battles have no field
  that differs by cluster (`version`, `statisticGroup`, `policy`,
  `gameVersion`, `visible`, `partsCount` and the other fields). The upper 32 bits
  of the session id (11 values in 65,000 battles) do not separate the clusters
  either. [observed, 2026-12-22]
* In 2,500 squadron battles (53 hours), the cluster was EU 47%, CIS 39% and NA
  14%. A battle of a squadron was on the same cluster as its previous battle in
  74% of the cases (4,756 pairs). [observed, 2026-12]
* A test of the replay files against a known cluster [observed, 2026-12-21]: 101
  squadron battles (CIS 41, EU 39, NA 21) with the cluster of the third-party
  service. None of these separates the clusters: any byte of the 1,234-byte
  header, the length of the settings block, the timing of the packets (median
  step 20 ms, mean step, 95th and 99th percentile, packets per second by type),
  the printable strings of all packets that are not unit or MPI packets, an
  8-byte pattern that is only in one cluster (stream start, last part and a
  sample of all parts), and the bytes with 2 to 4 values in the first 80 ECS,
  chat and header-info packets. The `ReplayHeaderInfo` packets are the same in
  all battles. So the cluster is not in the replay file in a form that these
  tests can see.
* A field-by-field test of the same 101 replays [observed, 2026-12-21]: 3,769
  decoded fields of the MPI, ECS, reflection and settings data, tested against
  the cluster. No server id, host id, region code or instance number is in
  them. No categorical field passed the correction for many tests. The same
  method found the map as a separating field (purity 0.76 against a baseline
  of 0.08), so the method can find a field that exists. Not decoded: the ECS
  event packets (kinds 32 and 33), the chat and type 2 aircraft sync fields,
  the vehicle and damage reflection objects, 6% of the reflection packets that
  failed to decode, and message bodies with no field table.
* Two weak signals differ by cluster [observed, 2026-12-21, same 101 replays].
  The ECS value `server_load_stat__load` has the medians 12.8 (CIS), 8.8 (EU)
  and 9.5 (NA). The time from the replay start to the game start has the
  medians 5.22 s (CIS), 4.54 s (EU) and 4.85 s (NA). Each separates CIS from
  the other two in about 80% of the battles. EU and NA do not separate (p
  0.18 for the load). A nearest-neighbour test on both values gives 65% for
  the three clusters (the largest class is 41%) and 82% for CIS against the
  rest. This is a weak guess, not a label.
* More tests of these signals [observed, 2026-12-21]. On 800 newer battles
  the first load value and the start delay gave 64% to 71% for the three
  clusters (largest class 49%). The load value is the mean per-frame load of
  one battle process (template `server_load_stat`, sent each 1 s), not of the
  host: 78 battles that ran at the same time (538 pairs) showed no shared
  trace. The load divided by the replay traffic (kB/s), from 60 s on, gave 85%
  to 91% for CIS against the rest (179 battles), but 80% on newer battles with
  a split point set on older ones. It does not separate EU and NA. The
  replay and the scoreboard have no ping field for a player.
* A test of a guess from the squadron history [observed, 2026-12-21]: 11,284
  labelled squadron battles (EU 5,987, CIS 3,756, NA 1,541), in time order.
  The cluster of the squadron's previous battle was right in 67% (7,507 of
  11,193). The majority cluster of the squadron, with 6 or more earlier
  battles, was right in 70% (7,399 of 10,593). When the previous clusters of
  both squadrons agreed, it was right in 84% (4,572 of 5,478). The hour of the
  day moves the shares: 01 to 06 UTC is almost only NA and EU, and 14 to 21
  UTC is mostly EU and CIS. So a third-party cluster label that is more
  accurate than this has another source.
* The replay CDN gives an `x-s3-origin` header. All 7 sampled squadron parts
  showed `eu-1`. It is not shown to be the cluster.
* The `Last-Modified` header of a part is its upload time. It matched the stored
  part 0 time in 5 of 6 battles, and was 8 s later in one.

## 7. Other calls

| Action | Method | Params | Notes |
|---|---|---|---|
| `rating_user` | POST | `type` (tank/aircraft/ship/mixed), `page` | Public PvP rating board. `data.rating` has `ab`, `rb` and `hb` lists of 50 rows. `page` counts from 0. |
| `get_bracket_youtube` | POST | `tournamentId` | Group and bracket data together |
| `get_dynamic_score` | GET link | `id`, `name_image` | A score image |
| `GetActiveMyTournaments`, `info_my_team` | POST | | Needs login |
| `get_activeList_room`, `join_room`, `replay_start` | GET | `userID`, `token`, ... | Needs login. The lobby and invite state of a live match. |
| `GetRegion`, `GetAllCountry`, `saveRegionUser` | POST | | Needs login. The profile country, not the server cluster. |
| `addNewTeam`, `joinToTeam`, `liveTeam`, `disbandTeam`, `delUserTeam`, `confarmationTeam`, `confarmationTeamRevert` | POST | | Team write actions. Not probed. |

- The site JavaScript redirects (301) from `static-tss.warthunder.com/js/` to
  `tss.warthunder.com/js/`. It also names
  `GetArrayMissionTournamentAndTestBattle`, which needs `tournamentID`,
  `teamID` and `userID`. The `league_seasons` page showed only template
  placeholder text. [verified 2026-12-27]
- There is no news, folder or series call. `folderID` was "" everywhere.
  League pages are separate `index.php?action=league_*` routes. [verified]

## 8. Open questions

- The value of `status_confirmation` while a tournament runs.
- Whether the server moves the placeholder `dateEndTournament` while a
  tournament runs. If it does not, the rule in section 3 gives `past` at
  start + 24 h, also for a tournament that runs longer. Until this is known,
  use list `status` "0" as the sign of the end.
- Whether a `check_in` "1" tournament exists, and how its window behaves.
- The rate limits of the site.

---

## 9. Squadron Realistic Battles rating

This section covers the rating of Squadron Realistic Battles (SRE, also called
SQB): the `char` server calls that give the squadron data, the squadron rating
formula, and the datamined settings.

### 9.1 `cln_clan_get`: roster and ratings

- `cln_clan_get` is a `GET /json` read (see
  [05-char-server-api.md](05-char-server-api.md)). Send the header
  `clanId: <id>` or `clanName: <name>`. [verified]
- The answer can be wrapped in a block with a single key. Unwrap it until
  `member_ratings` is present. [verified]
- `members` holds the roster. `member_ratings` holds the ratings of each
  member. `astat` holds the ratings of the squadron. [verified]
- The personal SRE rating is `member_ratings[uid].dr_era5_hist`. The squadron
  rating is `astat.dr_era5_hist`. They are different ratings. [verified]
- `astat` also holds `dr_era0..7_{arc,hist,sim}`, `ftime_hist`,
  `akills_hist`, `gkills_hist`, `battles_hist`, `wins_hist`, `deaths_hist`,
  `activity` and `clan_activity_by_periods`. [verified]
- The TSS rating of a player (`pvp_ratio`, section 5) is also a different
  value. Do not use it as the SRE personal rating. [verified]

### 9.2 Squadron rating formula

The squadron rating is the sum of the 20 best member ratings, plus the sum of
all other member ratings divided by 20, rounded down:

```
astat.dr_era5_hist = floor( sum(top 20 member dr_era5_hist)
                          + sum(all other member dr_era5_hist) / 20 )
```

- The values 20 and 20 are `topPlayersCountForClanRating` and
  `otherPlayersDivisorForClanRating` in the `clanDuel` block (section 9.4).
- The formula was checked on 6 live squadrons with 78 to 128 members. Each
  result matched `astat.dr_era5_hist` to within the rounding. Example: top-20
  sum 40043.6, sum of the others 163603.3, result 48223.7, `astat` 48223.
  [verified 2026-10-18]

### 9.3 Squadron leaderboard

- The leaderboard action is `cln_clan_get_leaderboard` with
  `sortField=dr_era5_hist`. A page holds 200 rows at most. [verified]
- `sortField=dr_era5_sim` gives `BAD_REQUEST`. `sortField=dr_era5_arc` is
  accepted, but it gives 0 for every squadron. [verified]

### 9.4 Datamined `clanDuel` settings

The unpacked file `char.vromfs.bin_u/config/game_settings.blkx` has a
`clanDuel` block with these keys: [datamine]

| Key | Value |
|---|---:|
| `useSingleEra` | `true` |
| `fastGrowthLimit` | 1500 |
| `tier1Limit` | 2100 |
| `tier2Limit` | 2400 |
| `tier1EloK` | 32 |
| `tier2EloK` | 24 |
| `tier3EloK` | 16 |
| `topPlayersCountForClanRating` | 20 |
| `otherPlayersDivisorForClanRating` | 20.0 |
| `periodicDiminish1Multiplier` | 0.9 |
| `periodicDiminish1PeriodDays` | 7 |
| `periodicDiminish2Multiplier` | 0.8 |
| `periodicDiminish2PeriodDays` | 7 |
| `periodicDiminish3Multiplier` | 0.5 |
| `periodicDiminish3PeriodDays` | 7 |
| `reward/firstRewardDayUnixTime` | 1402927200 |
| `reward/rewardPeriodDays` | 14 |
| `reward/topPlayersRewarded` | 20 |
| `reward/{arcade,historical,simulation}/era5/place1Gold` | 10000 |
| `reward/{arcade,historical,simulation}/era5/place2Gold` | 5000 |
| `reward/{arcade,historical,simulation}/era5/place3Gold` | 2500 |
| `battle_royale_small/superiorityBattlesThreshold` | 20 |
| `battle_royale_small_rb/superiorityBattlesThreshold` | 20 |

- `fastGrowthLimit` 1500 suggests that a different rule applies below 1500
  points. [inferred]

### 9.5 Personal awards

Players reported these approximate awards per match. They are not verified.
[reported, unverified]

| Player points | Win | Loss |
|---:|---:|---:|
| 0–800 | about +32 | about −1 |
| 1500 | about +16 | about −16 |
| 1850 | about +4 | about −28 |
| 2000 and above | about +1 | about −31 to −32 |

The calculation of a personal award is not known. The effect of the
`periodicDiminish*` keys is not known.

### 9.6 Season and BR-cap timing [verified, 2026 match and rating history]

A season lasts two months and starts on the 1st of an odd month (January, March,
May, July, September, November). The max BR steps down once a week. Gaijin
posts the schedule in one forum post that it edits for each season
(`forum.warthunder.com/t/4446`). The post often comes out late, and its edit
history is not public. The edits for the last two seasons came on the first day
of the season: 2026-09-01 at 11:18 UTC and 2026-11-01 at 14:42 UTC.

Two events happen at the season start, and they are independent:

- **The point reset.** Squadron points go to 0 at about 00:00 UTC on the 1st.
  The rating history puts it between 22:30 UTC on the last day of the old season
  and 00:50 UTC on the 1st. The reset was on time at each start from March to
  September 2026.
- **The BR-cap change.** The cap changes later on the 1st. Usually this is in
  the gap between the US slot and the EU slot (about 07:00 to 14:00 UTC).

So the US slot on the 1st usually counts for the new season but plays at the
last cap of the old season (4.7 or 5.0). The exceptions:

| Season start | Points | BR cap |
|---|---|---|
| 2026-01-01 | reset (forum report; the rating history starts after it) | stayed at 4.7. The mode closed and came back at the top cap on Jan 3 at about 21:25 UTC |
| 2026-03-01 | reset 22:30–02:04 UTC | top cap from about 06:53 UTC, at the end of the US slot |
| 2026-05-01 | reset 22:30–04:09 UTC | top cap between 06:25 and 14:08 UTC |
| 2026-07-01 | reset 22:30–02:47 UTC | stayed at 5.0 until about 14:30 UTC, inside the EU slot |
| 2026-09-01 | reset 22:30–00:50 UTC | top cap between 06:47 and 14:05 UTC |

The weekly steps change at the same time of day as the cap change, between the
two slots on the date of the schedule. They fall on the weekday of the season
start (Jan: Thursday, May: Friday, Jul: Wednesday, Sep: Tuesday). A season that
starts on a Sunday steps on Mondays, and week 1 runs 8 days, from Sunday the 1st
to Monday the 9th. March 2026 did this in the game. The November 2026 post has
the same layout (steps on 09.11, 16.11 and each Monday after). The posted
schedule can differ from the game. The 2026-01 post put the last step on
Tue 24.02, but the game kept the Thursday rhythm and changed on Thu 26.02.

The match data cannot show the exact minute of a change that falls between the
two slots, because no matches are played then.

**The calendar is in the game data.** `char.vromfs.bin_u/config/clan_rewards.blkx`
lists the season starts in `seasons`: day 1 of months 1, 3, 5, 7, 9 and 11
[datamine]. The server gives the exact times in the squadron block
([05-char-server-api.md](05-char-server-api.md) section 3.4.2). A season runs
from 00:00:00 UTC on the 1st to 23:59:59 UTC on the last day. The awards have the
time 00:00 UTC after the end. [verified, seasons 1 to 63]

| Season id | Dates | Name |
|---:|---|---|
| 1 | 2016-08-08 to 2016-08-31 | first season |
| 3 | 2016-11-01 to 2017-01-01 | the only later season with a different end |
| 4 | 2017-01-02 to 2017-02-28 | 2017-I |
| 58 | 2026-01-01 to 2026-02-28 | 2026-I |
| 62 | 2026-09-01 to 2026-10-31 | 2026-V |
| 63 | 2026-11-01 to 2026-12-31 | 2026-VI |
| 64 | 2027-01-01 to 2027-02-28 | 2027-I [inferred] |

From season 4: `id = 4 + 6 * (year - 2017) + (month - 1) / 2`, where `month` is
the odd start month.

**The BR pattern.** From week 2, two fixed lists alternate. All seasons with a
known post from 2025-IV to 2026-VI follow this rule:

| Season number | Week 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | last days |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| I, III, V | top | 12.0 | 11.0 | 10.0 | 9.0 | 8.0 | 7.0 | 6.0 | 5.0 |
| II, IV, VI | top | 12.0 | 10.7 | 9.7 | 8.7 | 7.3 | 6.3 | 5.7 | 4.7 |

- **The cap uses the ground battle BR.** For aircraft and helicopters this is
  `economicRankTankHistorical` in `wpcost.blkx`, if the vehicle has it, else
  `economicRankHistorical`. BR = rank / 3 + 1.
- **Week 1 has no real limit.** The posted number follows the top aircraft BR of
  air battles, sometimes one step late. The top ground battle BR was lower in
  every 2026 season: 13.0 until 2.57, 14.0 in 2.61, 14.3 in 2.63 (2026-12-25).
- **Check against the game.** The vehicles of the 2026 battles agree with the
  posted cap of each week from week 2, with two late changes: 2026-I began at the
  old cap, and its last step came on Feb 26, not Feb 24. [verified 2026-12-27]

All schedule posts that were found, from the English and Russian official forums
and their archived copies:

| Season | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | last days |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2023-V | 12.0 | 11.0 | 10.3 | 9.3 | 8.3 | 7.3 | 6.7 | 5.7 | 4.7 |
| 2023-VI | 12.3 | 11.0 | 10.3 | 9.7 | 8.7 | 7.7 | 6.3 | 5.3 | 4.3 |
| 2024-I | 12.3 | 11.0 | ? | ? | ? | ? | ? | ? | ? |
| 2024-II | 12.7 | 11.3 | 10.3 | 9.3 | 8.3 | 7.3 | 6.3 | 5.3 | 4.3 |
| 2024-III | 12.7 | 11.7 | 10.7 | 9.7 | 8.7 | 7.7 | 6.7 | 5.7 | 4.7 |
| 2024-IV | 13.0 | 11.3 | 10.3 | 9.3 | 8.3 | 7.3 | 6.3 | 5.3 | 4.3 |
| 2024-VI | 13.7 | 12.0 | ? | ? | ? | ? | ? | ? | ? |
| 2025-I | 12.7 | 11.7 | 10.7 | 9.7 | 8.7 | 7.7 | 6.7 | 5.7 | 4.7 |
| 2025-II | 13.7 | 12.0 | 10.7 | 10.0 | 9.0 | 8.3 | 7.3 | 6.3 | 5.7 |
| 2025-IV | 14.0 | 12.0 | 10.7 | 9.7 | 8.7 | 7.3 | 6.3 | 5.7 | 4.7 |
| 2025-V | 14.0 | 12.0 | 11.0 | 10.0 | 9.0 | 8.0 | 7.0 | 6.0 | 5.0 |
| 2026-I | 14.3 | 12.0 | 11.0 | 10.0 | 9.0 | 8.0 | 7.0 | 6.0 | 5.0 |
| 2026-II | 14.3 | 12.0 | 10.7 | 9.7 | 8.7 | 7.3 | 6.3 | 5.7 | 4.7 |
| 2026-III | 14.3 | 12.0 | 11.0 | 10.0 | 9.0 | 8.0 | 7.0 | 6.0 | 5.0 |
| 2026-IV | 14.7 | 12.0 | 10.7 | 9.7 | 8.7 | 7.3 | 6.3 | 5.7 | 4.7 |
| 2026-V | 14.7 | 12.0 | 11.0 | 10.0 | 9.0 | 8.0 | 7.0 | 6.0 | 5.0 |
| 2026-VI | 14.7 | 12.0 | 10.7 | 9.7 | 8.7 | 7.3 | 6.3 | 5.7 | 4.7 |

No post was found for 2023-IV, 2024-V, 2025-III and 2025-VI. The 2025-I post was
possibly out of date: a player said that its 12.7 was wrong.

**Step days.** Week 1 is usually 7 days, so each step falls on the weekday of the
1st. Exceptions: a season that starts on a Sunday has 8 days (2026-II, 2026-VI),
and two posts in 2025 had 6 days (2025-II and 2025-IV).

**2027-I** starts on a Friday. If the pattern holds, the steps are Jan 8 (12.0),
Jan 15 (11.0), Jan 22 (10.0), Jan 29 (9.0), Feb 5 (8.0), Feb 12 (7.0), Feb 19
(6.0) and Feb 26 (5.0). [inferred, not posted as of 2026-12-27]

### 9.7 Vehicles per player and mission modes [verified, 300 server replays, 2026-11]

- Squadron Realistic Battles give each player one vehicle per match. There is
  no respawn into a second vehicle.
- Some vehicles add child units, and the replay lists each child unit as a
  separate `used` unit of the player:
  - Remote SAM launchers of radar SPAA, for example `germ_iris_slm_launcher`,
    `it_samp_t_launcher`, `fr_samp_t_launcher`, `uk_sky_sabre_launcher`,
    `ussr_buk_m3_launcher`, `sw_nasams_launcher`, `us_sl_amraam_launcher`,
    `jp_type_81_tansam_launcher`. The unit type is `tank` and the class is
    `spaa`.
  - Drones that some light tanks can launch. [reported]
- The main vehicle is the first `used` unit in the player's unit list. Kills
  made by a launcher name the launcher as the offender unit.
- About 4% of player-matches had a child unit. 3.6% of kills came from a child
  unit.
- Mission modes seen (difficulty `realistic`): Domination 76%, Conquest #1 18%,
  Conquest #3 3%, Conquest #2 3%.

### 9.8 The live mode rules: max BR and slot times [verified, 2026-12-27, US slot]

The matching server gives the rules of the open squadron battle mode
(`match.fetch_game_modes_info`, see
[12-matching-server.md](12-matching-server.md) section 11). The mode is in the
list only while its slot is open. Any logged-in account can read it.

- **Max BR.** `teamA.forbiddenCrafts[].mranks` is `{"min": 15, "max": 43}`. The
  range is the forbidden ranks, so the highest permitted rank is `min - 1` = 14.
  `BR = rank / 3 + 1`, so 14 is BR 5.7. This agrees with the posted cap of that
  week.
- **Slot times.** `endTime` was 07:00 UTC of the same day, and `startTime` was
  01:00 UTC of the next day. The US slot is thus 01:00 to 07:00 UTC.
  The Russian schedule post gives both daily slots: 01:00 to 07:00 UTC and 14:00
  to 22:00 UTC. The second slot was not read from the game.
- This read shows a cap change in the game itself, with no need for the forum
  post. It does not show the caps of later weeks.
- **Matchmaking.** `balancerMode` is `elo`. `minEloRange` 200, `maxEloRange`
  800, `eloIncSpeed` 2.0, `minWaitTime` 90, `maxWaitTime` 300,
  `allowSameClanInTeams` false. The names suggest that the rating window grows
  from 200 to 800 with the wait. [inferred]
- **Teams.** `minTeamSize` and `maxTeamSize` are 8. `minSquadSize` is 1 and
  `maxSquadSize` is 8. The shared pool of a team permits 8 spawns, with at most 8
  tanks and 4 aircraft, and 1 spawn for each player.
- **Maps.** The pool had 203 missions (Domination and Conquest).
- `disabled` and `visible` were both false while the mode was open. Do not use
  them to find out if the slot is open.

### 9.9 Season awards [datamine, `char.vromfs.bin_u/config/clan_rewards.blkx`]

This file holds the season awards. The game reads its award list from it, and not
from the older gold values in the `clanDuel` block (section 9.4).

| Place | Gold | Tier |
|---|---:|---|
| 1 | 30000 | `place1` |
| 2 | 20000 | `place2` |
| 3 | 10000 | `place3` |
| 4 to 5 | 4000 | `top5` |
| 6 to 10 | 3500 | `top10` |
| 11 to 20 | 3000 | `top20` |
| 21 to 50 | 0 | `top50` |
| 51 to 100 | 0 | `top100` |

- Each tier gives a tag decoration. Places 1 to 10 also give decals. Each tier
  has a medal for the players.
- `topPlayersRewarded` is 20.
- A squadron rating of 1000 gives the common tag decorations.
- The awards are for realistic battles only (`historical`). Awards for arcade
  battles are in the logs up to season 27 (2020-11 to 2020-12). [verified]
