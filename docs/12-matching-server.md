# 12 — Matching server

> Initial research: FURRO404, matching server websocket checks and squad presence, 2026-12. https://github.com/FURRO404
> Contributors: War-Thunder-Datamine by gszabi99 (the client scripts); a community matching client (C#) for the binary protocol.

The matching server handles the queue, the squads, the custom battle rooms and
the presence of players. The game client talks to it with named calls over one
connection. This chapter holds the protocol, the calls, the error codes and the
limits. Other chapters use these facts:

- [10-sre-tss-info.md](10-sre-tss-info.md) section 7a: the replay CDN, which
  takes the session id from this server.
- [11-misc-game-info.md](11-misc-game-info.md): the in-game chat (IRC) and the
  text markup.
- [05-char-server-api.md](05-char-server-api.md): the `char` server, which gives
  the JWT for the login.

Each fact has a tag: `[verified]` was seen live, `[datamine]` and `[binary]`
come from the client files, `[observed once]` has one sample, `[not tested]`
comes from a report or from code. Live tests were done in 2026-12 on build
2.63.0.21, unless a line says otherwise.

## 1. Transport and frames

There are two transports.

**Websocket** [verified, 2026-12]:

- The client connects first to `wss://mgate-live-NN.warthunder.com:8443` (the
  `mgate_sel` log lines list the hosts). It uses a TCP connection on port 7853
  after a reconnect. A text frame is refused with close code 1007.
- Frame: a `0x01` byte, then two little-endian int32 values (the length of the
  LZ4 data, the length before compression), then one LZ4 block. The
  uncompressed text starts with a `0x1A` byte, then the JSON. A reply has the
  same frame, and its text starts with a `0x1B` byte.
- Request: `{"data":{"data":<params>,"name":"<api>"},"id":N,"type":52}`. The
  reply has `type` 50 and the same `id`. The reply data is
  `{"name":"<api>","data":{...}}`. `error` 0 means success.

**Raw TCP with encryption** (from a community client for the matching server,
C#, published on a cheat forum). The items marked "binary" are also in the
2026-10-28 Linux client. The other items come only from that code. [not tested]

- Transport: one TCP connection. Each message is JSON.
- Envelope: `{"data": {"name": "<api>", "data": {...}}, "id": N, "error": E,
  "type": T}`. `id` pairs a reply with its request. `type` 52 is an API call,
  64 is the login, and 24 closes the connection. A reply with an `error` value
  other than 0 failed.
- Compression: the JSON text gets a `0x1A` byte in front and is compressed
  with LZ4 (block format). The frame is a `0x01` byte, the frame length
  (int32), the length before compression (int32), then the LZ4 data.
- Encryption: AES-128-CBC with PKCS7 padding. The client makes a random
  session key. The IV is four int32 values: 0, then the length before
  compression three times. Each encrypted frame has a 16-byte header: the
  encrypted length, then that same IV value three times.

## 2. Login and session rules

### 2.1 Websocket login [verified, 2026-12]

- The first request is `mlogin.login` with `id` 0. Its params are `auth_jwt`
  (the `char` server token), `caps` (`["force-reconnect-response"]`),
  `hostname`, `name`, `platform` (`linux64`), `protocol` (34 in 2.63),
  `user_id`, `version` and `vrom_version` (the game version as text). The
  `version` value packs the four parts as 16-bit fields:
  `(2<<48)|(63<<32)|(0<<16)|21` for 2.63.0.21. No RSA field or `login` object
  was needed.
- A wrong `protocol` gives error `0x80001006` with no message. A missing field
  gives `SERVER_ERROR_BAD_REQUEST` with the field name in `message`.
- The game's own log call hides `auth_jwt` and `login`, so its log does not show
  those two values.
- Unknown request fields are not checked. An unknown room group returns an
  empty list with `error` 0, so a group name cannot be found by guessing.

The JWT comes from the login request in
[05-char-server-api.md](05-char-server-api.md) section 1. It lives 30 days for
an account without two-step login, and about 24 hours with two-step login.

### 2.2 Login of the raw TCP client [binary, not tested]

Login (`type` 64, `id` 0): the client encrypts `{"chard_token",
"session_key_evp"}` with the server's RSA-2048 public key (PKCS#1 v1.5) and
sends it as `login`, with `auth_jwt`, `platform`, `protocol`, `version` (the
game version as four 16-bit parts in one 64-bit value), `user_id` and `name`.
The field names and the public key are in the client binary. [binary]

### 2.3 Session rules [verified, 2026-12]

* One matching session for each account. A second login with the same account
  stops the first one. The first connection stays open, but every later call on
  it answers `0x80001004`. This is not a rate limit. A new login is necessary.
  The game then logs in again by itself.
* So give each program its own account. Two programs on one account stop each
  other in a loop. The matching login of an account that a person plays on
  closes the match session of that person. Do not use an account that people
  use.
* An account that the game banned for cheating gets `0x80001017` with the
  category `CHEAT` and a text that the account is blocked. The login request of
  such an account still gives a valid JWT. The matching server refuses it. `char`
  reads with that JWT were not tested.
* The account probably needs a game profile (it has started the game once).
  This is not tested.
* The `char` reads do not touch the matching session. A program can read the
  `char` server and the matching server with the same token at the same time.

## 3. Error codes

Error names: the client binary holds the full `SERVER_ERROR_*`,
`CLIENT_ERROR_*` and `HOST_ERROR_*` list, from `OPERATION_COMPLETE` to
`SERVER_ERROR_LOBBY_MATCH_STARTED`. The scripts import some of them from the
native `matching.errors` module. [binary, datamine]

Codes seen live: [verified, 2026-12]

| Code | Meaning |
|---|---|
| `0x80000001` | a known service with an unknown method |
| `0x80001004` | the matching session is no longer valid (a second login took it) |
| `0x80001006` | wrong protocol number in the login (no message) |
| `0x8000100c` | bad request: more than 128 uids, or an unknown parameter |
| `0x80001010` | a known method with bad parameters |
| `0x80001017` | login refused: account banned (`CHEAT`) |
| `0x80001110` | `SERVER_ERROR_ROOM_NOT_FOUND` |
| `0x80001fff` | `SERVER_ERROR_GENERIC` |

An unknown service gets no reply.

The binary registers each name with its value, so the names of other codes
can be read from it. Example: `0x80001110` is `SERVER_ERROR_ROOM_NOT_FOUND`.
[binary]

## 4. Call limits [verified, 2026-12]

* The server limits the calls of one login. A login can send about 60 calls at
  once, and gets 3 more calls each second. The server drops each call above
  that. It gives no reply and no error. At 10 calls a second, the first
  83 calls got a reply, then 3 of each 10. At 50 or more calls in flight, about
  half of the replies were missing in a test.
* A client can send many calls before the first reply comes back. 30 calls in
  flight gave all replies in about 0.4 s (30 replies in 0.38 s).
* A call takes about 0.2 s when sent one at a time (0.18 s for a squad call, 0.2
  s for 100 uids). One login can send many calls one after the other.
* 73 calls in 5 minutes 20 seconds, at one call per 4 to 5 s, gave no error. 28
  calls in 12 s gave no error. No other call rate limit is known.
* `mrooms.get_room` needs `roomId` as an integer.

## 5. API names and pushes [datamine]

The scripts call `mrooms.*`, `match.*`, `mlogin.*`, `mpresence.*`, `hmanager.*`
and `mrpc.*`. Server pushes have names like `mrooms.on_room_member_joined` and
`mlogin.update_online_info`. The push `mlogin.update_online_info` comes every
10 s and holds only `rooms_total` and `players_total`, with no list of battles.
One test gave about 3,800 rooms and 179,000 players, another about 4,900 rooms.

At start the client does these steps: login, contact presence push, cluster list
(`wtmm_static.fetch_clusters_list`), game modes, game settings, hosts list, squad
info, nick request, `match.check_reconnect`. None gives the id of a battle of
another player.

## 6. Rooms

A custom battle is a room on the matching server. The client talks to it with
`mrooms.*` calls (`matching/serviceNotifications/mroomsApi.nut`):
`create_room`, `get_room`, `join_room`, `leave_room`, `destroy_room`,
`set_attributes`, `set_member_attributes`, `set_password`, `set_ready_state`,
`kick_from_room`, `invite_player`, `start_session`, `fetch_rooms_digest2`.
Each call carries a `roomId` and a `public` (or `private`) table.

- `mrooms.set_attributes` changes the room's `public` table. The room owner
  sends it. The stock client sends its full settings table again, which
  includes `creator`.
- `mrooms.set_member_attributes` changes the sender's own member entry. The
  stock client sends its own `clanTag`, `country`, `team`, `spectator`,
  `state` and `ready`. The values come from the client, so a client can send
  any `clanTag`.

The server stores these values as the client sends them. A program that acts
as a client can set a `creator`, a `roomName` or a `clanTag` that the stock UI
cannot make. [datamine; community report, agrees with the live list]

### 6.1 Room data

Room data from `mrooms.get_room`: `public` (`creator`, `creatorId`,
`players`, `hidden`, `mission`, `missionURL`, `chatPassword`, `room_key`,
`sessionId`, `hasSession`), `private` (`blacklist`, `room_secret`), `size`,
and `members` (`memberId`, `userId`, `name`, `public`, `private`). A member's
`public.playerInfo` holds the server's record: `name`, `clanTag`, `clanId`,
`country`, `rank`, `mrank`, `squad`, `team` and `crafts_info`.

- `crafts_info` (also in a replay's `meta.json` and results BLK) lists the
  lineup as `array0`, `array1`, ..., each with `name` and `mrank`, sorted by
  `mrank` from high to low. [verified, 2026-12]
- In a battle record the player's own `mrank` is the `mrank` of the vehicle
  that the player spawned in last. It is absent before the first spawn. The
  lineup vehicles with that `mrank` contain the vehicle used in 1,338 of
  1,339 cases. The one miss was an aircraft in a ground battle whose player
  `mrank` came from the other battle rating table (the tank one), not the
  value in `crafts_info`. [verified, 2026-12]
- The results BLK at the end of a server replay's last part holds the final
  value in `matchingInfo.<uid>.mrank`: the rank of the player's last vehicle
  at the end of the battle. In 5 squadron battles (80 players) that rank left
  one lineup vehicle for 47 players (59%). For the rest, 2 to 4 lineup
  vehicles share the rank, sometimes ground and air vehicles together.
  [verified, 2026-12]

- Room bans: `private.blacklist` is a list of user ids. The owner changes it
  with `mrooms.set_attributes`.

### 6.2 The room id [verified, 2026-12]

* The room id is a decimal string in the lists and a 64-bit integer in
  `mrooms.get_room`. In hex, padded to 16 digits, it is the session id and the
  folder name on the replay CDN (section 7).
* The low 32 bits are not a time counter. Ids of one account's battles in one
  day jumped by up to 2 million between battles.
* The high 32 bits are an id of the matching service instance, not a time. They
  were `0928cb88` for days and then `1cb092cf` for new rooms. Both appeared in
  the lists at the same time after the change. A community client treats the
  high bits as seconds after 2022-11-09 12:30:38 UTC. The tests do not agree
  with that.
* The structure, from about 690,000 squadron battle ids (2026-09-29 to
  2026-12-19) [observed]: bit 63 is zero, then a 31-bit instance value, then 10
  zero bits, then a 22-bit low part. In the hex form (16 digits) the first 8
  digits are the instance value and the last 8 digits are the low part.
* The instance value changes each time the matching service restarts (1 to 11
  days). Each instance can make 4,194,304 ids.
* Until 2026-12-01 05:46 UTC the low part was a counter that rose with time at 3
  to 9 ids per second. Squadron, random and custom battles shared it. With the
  exact end time, the id was within 1,320 ids of the trend (95%).
* Since 2026-12-01 14:22 UTC the low part is uniform and random for each
  instance. It has no relation to time, mode or cluster. There are no
  duplicates, so the ids are drawn without replacement. Simple bit scrambles
  and all odd multipliers modulo 2^22 do not fit. A keyed permutation is not
  excluded. Lobby room ids use the same id space.
* So a battle id can not be predicted or scanned in the random regime. At 1
  request per second a scan of one instance takes about 48 days, and only about
  1 id in 10,000 is a live battle. The CDN gives `AccessDenied` for a folder
  list.
* Dense test of the random regime [observed, 2026-12-21]: 9,051 random battle
  ids of one instance over 53 minutes (3.4 ids per second, from the replay site
  list, which holds a random battle 20 to 60 s after its end). In start time
  order, no difference between neighbours repeats (2,730 pairs, 0.9 expected by
  chance) and no xor repeats, so the low part is not an affine or bit-linear map
  of a counter. No 22-bit low value repeats (about 9.8 repeats expected for
  independent random draws), so the ids come without replacement. This fits a
  keyed permutation of a counter. A guess of the next id is not possible.
* Exception, the mode Enduring Confrontation [observed, 2026-12-21]: one room
  holds a chain of battles for hours. Round n has the id of round 0 plus
  `n << 22` (bits 22 to 31 of the low 32 bits count the rounds; 0 to 34 seen,
  every step is +1). Only round 0 is random. 14 of the 9,051 ids had these bits
  set and all 14 were this mode. In 500 battles of the mode, 54 chains had 2 or
  more rounds, for example rounds 20 to 34 with no gap, all on one map. The next
  id of a chain is known from any earlier id: `previous + 0x400000`. Test: of 4
  predicted ids, 3 were later on the CDN and in the site list (the fourth round
  had not started in 25 min). The part 0 file and the list entry both appeared
  6 to 12 min after the round start, so the prediction gives no data earlier
  than the list.
* One room id from October 2026 decodes to 2026-07-29 under the time reading of
  the community client. [not tested]
* The order of ids on the CDN side is in
  [10-sre-tss-info.md](10-sre-tss-info.md) section 7a.

### 6.3 Room lists

`mrooms.fetch_rooms_digest2` takes `group`, `filter`, `cursor` and `count`. The
stock client sends `{"public/platformRestriction":{"test":"eq","value":null}}`
as the filter on PC. [verified, 2026-12]

- Group `custom-lobby` lists custom battles. Group `matching-lobby` lists the
  rooms of the modes that use a lobby. The client uses `matching-lobby` with a
  `public/game_mode_id` filter for events that have a lobby. In the test it
  returned 123 rooms, 119 of them in one air game mode, while
  `mlogin.update_online_info` reported about 4,900 rooms. The rooms of the other
  queue modes were not in any group that was tried.
- Each entry has `roomId`, `cluster`, `membersCnt`, `size`, `session`
  (`teams.A.players` and `teams.B.players`) and `public` (`game_mode_id`,
  `hasSession`, `matchStartTime`, `creator`, `mmRange`, `teamA`, `teamB`,
  `country_axis`, `country_allies` and `mission`).
- The reply has `cursor` and `remains`. To get the next page, send the reply
  `cursor` as `cursor`. It is a room id, not an offset. A numeric offset
  returns the first page again. `remains` is 0 on the last page.
- The filter did not change the result. With no filter, `matching-lobby`
  gave 121 rooms and `custom-lobby` gave 690 custom rooms. A `game_mode_id`
  filter with ids of other modes gave 0 rooms. The queue battles of the
  other modes (about 4,800 rooms) are not in any list that a client can
  request.
- For two rooms that were in progress, part 0 was already on the replay CDN (206
  on a one-byte range request). The upload time was close to the room start
  time.
- `mrooms.fetch_rooms_digest` (without the 2) exists. It returns the custom
  rooms only, with the extra fields `missionURL`, `hasPassword` and `allowJIP`.
- `mrooms.get_room` worked for lobby rooms. The ids next to a live room, and the
  ids of other queue battles, gave `SERVER_ERROR_ROOM_NOT_FOUND`. With the room
  id of a live queue battle it returned that error three times in 60 s. The
  account that sent it was in that battle. The battle was not in the
  `matching-lobby` list either. A queue battle is not a room that the `mrooms`
  calls can read.
- `mrooms.join_room` is the call that the client sends after an invite to a
  queue battle. The reply lists every player with squad, clan tag and tier.
  Whether the call works without an invite is not tested.
- The menu chat (IRC) has a channel `#lobby_room_<roomId>` only for custom
  rooms. No channel exists for a queue battle. Spectator works only in custom
  lobby rooms.

- Filter keys that the stock client sends: `public/platformRestriction`,
  `public/game_mode_id` (test `in`), `public/mission/difficulty`,
  `public/cluster` (test `in`) and `public/game_mode_name` (test `eq`, when the
  event has no game mode ids). The client sends `count` 100. A filter on
  `public/hasSession` equal to true is valid. It gave a subset of the
  unfiltered `matching-lobby` list (82 of 94 rooms), so the group limit is
  applied before the filter. The filters `public/mission/difficulty` and
  `public/cluster` with guessed values gave 0 rooms. [verified, 2026-12]
- `wtmm_static.calc_ranks` takes a game mode id and a list of players with
  crafts and returns battle ratings. It takes no room id. [script fact, not called]
- A `battleId` (text) is a second key for `mrooms.join_room`. The client uses it
  for tournament and World War battles. It is not a room id. [script fact,
  not tested]

### 6.4 Host names in the room list

The room list ("Game Creator" column) shows `public.creator`, after
`getPlayerName`. The stock client sets it to the player's own name. The list
puts it in a `textareaNoTab` and escapes only quotes (`stripTags`), so markup
in it works:

- `<color=#RRGGBB>...</color>` gives a color. One tag on each character gives
  a gradient.
- `<b>...</b>` gives larger, bold text. The game's own texts do not use this
  tag. [community report; seen in the live list]
- A platform suffix changes to an icon: `@live` (Xbox) shows `⋇` (a gamepad
  glyph) on PC, `@psn` shows the PSN icon, `@steam` and `@epic` are removed
  (`user/nickTools.nut`, `user/remapNick.nut`).

The mission column shows `public.roomName` when it is set, and the stock
client never sets it. That column is an `activeText`, so it shows
symbol-font glyphs but no color markup.

### 6.5 Limits of the room data changes

The changes apply only to the room data. The host must own the room to change
`public`. In a normal battle, the player does not own the room, and the name
and the clan tag come from the server's player record. Battle chat also takes
the sender name from that record. So this procedure cannot change a player's
name in normal battles. [community report; agrees with the battle chat
routing in [11-misc-game-info.md](11-misc-game-info.md), section "Battle chat"]

### 6.6 Custom battle options [datamine 2.61]

The full list is in `data/custom_battle_options_2.61.json`: 35 options and the
30 toggles of the custom difficulty. `getBriefingOptions` (`briefing.nut`)
selects the rows. `prepareSettings` (`matchingRooms/sessionLobbyManager.nut`)
copies a fixed list of fields to the room.

- `public` holds the nations, player count, cluster, `allowJIP` and
  `missionURL`. `public.mission` holds the battle rules.
- `difficulty` is `arcade`, `realistic`, `hardcore` (the simulator) or
  `custom`. With `custom`, `custDifficulty` is a table of toggle names and
  values. [the table: verified in live rooms, 2026-12]
- BR limits are economic ranks: BR = rank / 3 + 1.
- `_gameType` is a bit mask that the client makes from the mission file.
- A mission can hide these options: difficulty, fuel, ammunition, bots and
  respawns. Time of day, weather, time limit, nations, BR, player count, cluster
  and password always show.
- The merge of `mrooms.set_attributes` is one level deep. A `mission` table with
  only some fields replaces the full one, on the server and in the clients. The
  lobby then shows `options/null` and "You have no available vehicles for this
  game mode". Send the full `mission` table. [verified, 2026-12]
- `public.lastStartFailStatus` holds the reason of a failed start, for example
  `HOST_ERROR_BAD_MISSION` for a mission that the server cannot load.
  [verified, 2026-12]

**Mission list.** `char.vromfs.bin_u/config/mislist.blkx`, block `skirmish`:
1,138 missions in 54 chapters. 616 missions in 14 chapters are normal ones. The
others are in the `hidden` and `test` chapters (48) or have a debug flag (474).
`public.mission.name` is the exact name from this file, for example
`poland_Dom`. The mission file names in the datamine are lower case.

### 6.7 Invites to a custom room

- `mrooms.invite_player` takes `roomId`, `userId` and `password`. The invited
  player does not type the password. [verified, 2026-12]
- The text is fixed: "{player} has invited you to play "{missionName}" (Custom
  Battles)". It has a row in the Invites window. [verified, 2026-12]
- An invite lives for 1 hour. A client that is in a battle or in a loading
  screen refuses it. [datamine]
- If the sender is blocked, or the friends-only option is on, the client hides
  the invite but still answers "accepted". Only
  `mrooms.on_room_member_joined` shows that the player joined. [datamine]
- Tournament (TSS) invites are a different class. They come from a message log
  entry that a Gaijin service makes. [datamine]

### 6.8 End of a custom battle [verified, 2026-12]

- The battle server is a member of the room, with a negative user id and
  `host: true`. It leaves at the end, and then `hasSession` becomes false.
- When the last player left, the server ended the battle about 6 s later.
- The room pushes hold no winner and no score.
- A custom battle of about 1 minute had no `meta.json` and no part 0 on the
  replay CDN during the battle and for 80 s after it. An older custom battle of
  about 22 minutes also had none. So custom battles probably have no public
  server replay.

### 6.9 Rooms without the game client

A program with a matching login (section 2) can host a custom battle. All facts
here are [verified, 2026-12-26, game 2.63.0.47, one account] unless a tag says
something else.

**Create**

`mrooms.create_room {size, password, public}`. `public` holds `missionURL`,
`players`, `hidden`, `creator`, `hasPassword`, `cluster`, `allowJIP`, `coop`,
`friendOnly`, `connect_on_join`, `country_allies`, `country_axis`,
`chatPassword`, `teamA`, `teamB` (`countries`, `allowedCrafts`) and `mission`.

- `mission` needs the correct `_gameType` for the mission. Any entry of the
  `custom-lobby` list with the same mission gives a correct block.
- `custDifficulty` in a room is a table of toggle names and values.
- The reply holds the room, with `size` 64 for a request of 4. `public.players` keeps 4.
- The creator is `memberId` 0 with `operator: true`.
- One room at a time for each account (`0x80001116`).
- After 7 rooms in a few minutes, each create gave `0x80001018` (busy). Other calls worked.

**Start**

`mrooms.start_session {roomId, cluster}`.

- The owner can be alone, a spectator, not ready, and without a game client.
- About 1 s later the battle server joins as a member with a negative user id,
  `host: true` and `serverURLs`. Then `connect_ready` and `in_session` become true.
- A bad mission name, or text in `missionURL` that is not an address, gives
  `0x80002001`. `public.lastStartFailStatus.errorStr` is then `HOST_ERROR_BAD_MISSION`.
- A mission address of live.warthunder.com works for an account that has no
  `user_mission_access`. Only the client checks that right.
- An empty battle ran for at least 45 s. Its room was gone about 100 s after the start.

**Leave and return**

- The owner can leave during the battle, make a second room, and join the first
  again with the password. `operator: true` comes back.
- A wrong or missing password gives `0x80001114`, also for the creator.
- An idle room with no other member is gone within 5 s of a lost connection.
- `destroy_room` during a battle was refused once (`0x80001111`) and accepted once.

**Team lists [verified with a second player]**

`public.teamA.players` with a list of user ids is accepted by
`mrooms.set_attributes`. The server also sets `private.whitelist` to those ids.
A listed player stays in that team with each nation and has no team button.

The list locks the room: later `set_attributes` and `destroy_room` calls give
`0x80001111`. `start_session` and `leave_room` still work. So the order is:
options, invite, join, list, start.

`referees` and `spectators` lists exist too. [datamine, not tested]

**Invite text [verified with a second player]**

`mrooms.invite_player {roomId, userId, password}` has no text field. The invite
shows `public.missionURL` when it is not empty, else the mission name. Steps for
own text:

1. Set `missionURL` to the text.
2. Send the invite.
3. Set `missionURL` to `""` before the start. About 1 s later is sufficient. The
   invite keeps its text.

`mission.locName` does not work with a normal game mission: the client uses its
own name for that mission. Hosts in the public list use both fields for free text.

**Ready and lineup [verified]**

When a player sets ready, the server pushes `playerInfo` for the member:
`crafts_info` (name, type, rank, mrank), nation, team, squadron. A player can
remove ready again, so read the last state before the start call. A player who
set ready 9 s after the start still got into the battle.

A full flow from create to start with one real player took 16 s. The owner was
never in the battle.

**Limits**

- The create block (`0x80001018`, after 7 rooms in a few minutes) ended within 5 minutes.
- No winner, score or public replay was found for a custom battle. See section
  6.8.
- The license agreement (EULA 3.2.8) forbids connections with programs that
  Gaijin does not permit, and the terms (3.4) forbid more than one account.
  (https://legal.gaijin.net/termsofservice)

## 7. Session id, hosts and clusters

Checked on 295 battle joins in client logs (clog), builds to 2.63.0.21.

- The room id of a queue battle is the session id. `match.on_room_invite`
  carries `roomId` in decimal about 1 s before the client joins. It was the
  same number as the joined `sessionId` in 115 of 115 joins. This is the id
  that the replay CDN uses, see
  [10-sre-tss-info.md](10-sre-tss-info.md) section 7a. [verified, 2026-12]
- The log line `AcesMpContext: onJoinMatch : sessionId:<hex>` gives the id
  with no leading zero. Pad it to 16 digits. [verified, 2026-12]
- `hmanager.fetch_hosts_list` returns the battle hosts as a map from IP
  address to a list of clusters, for example `{"<ip>": ["EU"]}`. The clusters
  are `EU`, `NA`, `CIS` and `SA`. The client asks for it after the matching
  login. `hmanager.notify_hosts_list_changed` sends the full map again when it
  changes. The list had about 109 hosts. [verified, 2026-12]
- A host can be in two clusters (one host had `["EU", "NA"]`), and hosts come
  and go, so keep old lists. [verified, 2026-12]
- The log cuts long matching messages, so the full map is not in it. The
  `[CLUSTERS_RTT] Host <ip> (<cluster>) responded` lines give the same pairs,
  one host on each line. [verified, 2026-12]
- The host sends `serverURLs` in its public member data when it enters the
  room. The log prints one `[MM] server_url <ip>:<port>` line for each URL,
  directly before the `onJoinMatch` line. The first is the battle server. The
  others are relay routes and are often in other clusters, so use only the
  first. The address to cluster join worked for 294 of 295 joins.
  [verified, 2026-12]
- The `cluster` in `match.notify_queue_join` is the cluster of one queue, not
  of the battle. A player can be in queues of several clusters. The last one
  in the log was correct for only 128 of 211 joins. [verified, 2026-12]
- The hosts answer a 32-byte UDP echo on port 3843 (`onlineinfo/optimalclusters.nut`).
  The request is four big-endian int64 fields: request number, the client time
  in ms, a check value, and a delay of 0. The check value has the low `s` bits
  set, with `s = 31 - (popcount(number) + popcount(time) + popcount(delay)) % 31`.
  The client sends nothing else to the hosts outside a battle.
- The reply copies the number and the client time, gives the check value with
  its bytes in reverse order, and gives a delay of 0. It holds no server time,
  load, session or cluster data, so it gives only the round-trip time.
  [verified, 8 probes to hosts of all clusters, 2026-12-22]
- The client probes the hosts every 2 hours (10 min after a failure), takes
  the median round-trip time for each cluster, and marks the clusters at
  100 ms or less as optimal. If no cluster is at 100 ms or less, it marks the
  clusters within 25 ms of the best one. [datamine]
- The battle server is on a UDP port from 20010 to 20120, one port for each
  battle process. Some battle IPs were not in the host list.
  [verified, 278 joins in client logs]
- The upper 32 bits of a session id change over time (for example 39c496a8,
  555f8da1, 0928cb88, 1cb092cf), and each value occurs on all clusters. The
  session id does not hold the cluster. [verified, 278 joins and 65,000
  squadron battles]
- No call that lists all queue battles was seen in the logs (sections 5 and
  6.3). [verified, 2026-12]

## 8. Presence

**Presence gives the live battle of a contact.** The client sends
`mpresence.set_presence`, and contacts get `mpresence.notify_presence_update`:

- `in_game_ex`: `gameModeId`, `gameQueueId`, `mission`, `roomId` and `team`.
  The client uses it for "join team" on a friend. It becomes null when the
  player leaves the room. [datamine; `team` and `roomId` seen in logs]
- `status`: `in_game` or `in_queue`, with `country`, `diff` and `eventId`.
  [datamine]
- `replay_streaming_id`: a decimal id, set by native code at the battle join
  and null after it. First seen with 2.63. It agrees with the session id in
  269 of 269 messages, but the log keeps only the first 11 of 18 digits.

The client gets presence through its contact list
(`mpresence.reload_contact_list`). Squadron members are not in it by
default. The client finds their online state from the users of the squadron
chat room, which gives no battle id. [datamine]

### 8.1 Who receives presence [verified, client logs 2026-12]

* Only approved contacts. A pending friend request does not give presence.
  The client sends `mpresence.notify_friend_added` and
  `mpresence.reload_contact_list` right after the contact action, but no
  `mpresence.notify_presence_update` for the target arrives while the request
  is pending. The first presence for
  the target came 0.1 s after the approval (`mpresence.on_added_to_contact_list`
  and a mail with the same subject), 262 s after the request. A rejected
  request gives no presence for the requestor either; the reject also sends a
  reload and `mpresence.notify_friend_added`.

### 8.2 Contact groups and actions [datamine; logs]

* The contacts server keeps the groups `approved`, `myRequests`,
  `requestsToMe`, `myBlacklist` and `meInBlacklist` inside the app group
  `warthunder`. The client maps `approved` and `myRequests` to the friend list
  and `myBlacklist` to the block list. `requestsToMe` and `meInBlacklist` are
  used only for invites and for the blocked-me flag. The `GetContacts`
  JSON-RPC asks for `groups = ["warthunder"]` and
  `satus = ["requestsToMe","meInBlacklist"]` (the typo `satus` is in the
  script).
* The client sends `cln_request_for_contact`, `cln_cancel_request_for_contact`,
  `cln_approve_request_for_contact`, `cln_reject_request_for_contact` and
  `cln_break_approval_contact` with `apprUid` or `requestorUid` and
  `groupName`; it blocks with `cln_blacklist_request_for_contact`
  (`requestorUid`) and unblocks with `cln_remove_from_blacklist_for_contact`.
  Blocking is one-sided: no approval is needed. The success handler of the
  block action sends the same `mpresence.notify_friend_added` to matching as a
  friend add.
* `cln_set_allowed_to_be_added_to_contacts {ata: bool}` and
  `cln_get_allowed_to_be_added_to_contacts` back the option "Allow add yourself
  in friendlist" (default true).

### 8.3 Presence calls known to the client binary [binary fact, 2026-12]

The 2.63 client binary lists two presence calls that no script uses. The
native matching layer converts 64-bit id fields of a message per message name.
For `mpresence.get_friend_presences` it converts `presences.roomId` and
`presences.in_game_ex.roomId`; for `mpresence.get_friends_presences` it
converts `presences.*.presences.roomId` and
`presences.*.presences.in_game_ex.roomId`. The same table holds
`mpresence.set_presence`, `mpresence.reload_contact_list` and
`mpresence.notify_presence_update`. Both names are absent from the scripts and
from 70 client logs, and the earlier sweep of guessed calls did not try them.
Their parameters, and whether the server limits the answer to approved
contacts, are not tested.

Test [observed, 2026-12-21, an account with no contacts]:

* `mpresence.get_friends_presences` takes no parameter. It ignores any body
  (wrong types and unknown keys give no error) and answers
  `{"presences": []}`. It is the presence list of the contacts of the account.
* Unknown call names give the error `-2147483647`.


## 11. Game modes [verified, 2026-12]

* `wtmm_static.fetch_game_modes_digest` returns the list of game mode ids (85
  ids in the test). `wtmm_static.fetch_clusters_list` returns `CIS`, `EU`, `NA`
  and `SA`.
* `match.fetch_game_modes_info {"byId":[...],"asString":true,"timeout":60}`
  gives each game mode with its rules. The key `mission_decl.missions_list`
  holds the mission pool of the mode, and each entry can carry an `enableIf`
  rule with a minimum and maximum matchmaking rank. `maxBannedMissions`,
  `maxLikedMissions`, `maxDislikedMissions` and `missionsBanMode` give the ban
  and like rules. This is the pool, not the map of a running battle. Any
  logged-in account can read it. The call takes 5 ids at most in the client.
* A mode id is the 32-bit FNV-1 hash (multiply by 16777619, then xor with the
  byte; start value 2166136261) of the mode name followed by the mode tag. This
  matched all 85 modes of the digest.
* The squadron battle mode is in the digest only while its slot is open.
  `clan_battles_2_m` (tag `common`, id 229923565) was in the list at 01:10 UTC,
  in the US slot. At the same time a read of `clan_battles_2_e` by its id
  (2384908901) gave an empty list. The read gives the max BR and the slot times:
  see [10-sre-tss-info.md](10-sre-tss-info.md) section 9.8. [verified 2026-12-27,
  US slot only]
* Modes that open and close carry `startTime` and `endTime`, Unix seconds UTC.
  For an open mode, `endTime` is the close of this window and `startTime` is the
  next opening, so `startTime` is the larger value.
* `fetch_game_modes_info` accepts `byId` only. `byName` and `byEconomicName`
  give an error.
* The map of a
  running battle is in no call. A lobby room has `public.mission`. Friend
  presence has a `mission` field in `in_game_ex` (section 8, contacts only).

## 12. Calls and sources that give no battle id [verified, 2026-12]

Results of a search for a feed of live or just finished queue battles.

* A sweep of about 290 matching calls found no call for the id, map or
  scoreboard of a queue battle. Unknown services get no reply. About 165 guessed
  method names do not exist (error codes in section 3). Two more presence
  method names from the client binary (`mpresence.get_friend_presences` and
  `mpresence.get_friends_presences`, section 8.3) were not in this sweep and
  are not tested.
* The client has no spectator, replay-stream or live-battle service. The
  presence key `replay_streaming_id` is set by the client code itself. It holds
  the room id from the battle join to the battle end. Approved contacts receive
  it (section 8.1).
* Other hosts that the client uses: the `char` server and its proxies (userstat,
  inventory, contacts, user content), a nick resolver
  (`mproxy.nick_server_request`), a statsd sink (client telemetry), a log upload
  host, and an IRC chat pool. None lists battles.
* The `char` server reads give no battle id either
  ([05-char-server-api.md](05-char-server-api.md) section 3.10).
* The replay site and the replay CDN: see
  [10-sre-tss-info.md](10-sre-tss-info.md) section 7a.

## 13. Circuits, hosts and client-only calls [client strings, 2026-12]

Read from the client files (version 2.63). The client does not run these calls
for other players' battles. [string facts]

* **Circuits.** The client picks a backend by circuit name: `production`,
  `production_scee`, `production_scea`, `dev`, `dev-stable`, `nightly`,
  `backstage`, `ext-experimental`, `experimental`, `ps4submission`,
  `xbox-submission`, `internal`, `tournament`. A config key (`curCircuit`)
  selects one. A list key (`multipleAvailableCircuits`) makes the circuit picker
  of the login screen. The dev server is a circuit with its own hosts.
* **Matching hosts of the production circuit.** `mgate-live-01` to `-04` (raw
  TCP port 7853, websocket port 8443), `mgate-fallback-01/02`, `mgate-elb-01/02`.
  Other circuits use `match-dev-*` (7853/7852), `match-nightly-*` (7854) and
  `match-non-prod-*` (7857/7852, websocket 8081).
* **Char hosts.** Production `char-lw-nl-005-2` to `-5`. Other circuits use
  `char-dev-*`, `char-nightly-*`, `char-backstage-*` and `char-ext-experimental-*`.
  Side services per circuit: userstat, inventory, contacts, user content,
  nick resolver, trade.
* **Chat.** IRC pool `chat-lw-nl-02` to `-05` on port 443. Dev circuits use
  plain IRC ports (6665 to 6668).
* **Services in the client scripts.** `mlogin`, `match`, `wtmm_static`, `hmanager`,
  `mkeeper`, `mrooms`, `msquad`, `mpresence`, `mproxy`, `postbox`, `worldwar`,
  `mrpc`. No spectator, replay-stream, tournament-list or statistics service
  exists in them.
* **Calls the bank did not list.** `mrpc.generic_notify` and `mrpc.generic_rpc`
  (the server pushes actions to the logged-in client, sender `web-service`:
  `join_battle`, `replay_start`, `replay_status`, `start_remote_mission`,
  `open_url`). `postbox.add_mail`, `postbox.notify_mail`, `postbox.notify_read`
  (mail with `roomId` and an invite class). `mkeeper.notify_service_started`.
  `msquad.send_event`, `set_squad_data`, `set_member_data`,
  `update_member_data_json`. `mrooms.join_session`, `leave_session`,
  `on_host_notify`. The `worldwar.*` calls serve World War only. The client scripts hold 7 of them: `worldwar.join_battle`
  (`clusters`, `operationId`, `battleId`, `country`, `team`), `leave_battle`,
  `get_queue_info` (`all_queues`), `subscribe_operation_notify` and
  `unsubscribe_operation_notify` (`operationId`). The pushes are
  `worldwar.on_join_to_battle`, `on_leave_from_battle` (reason `battle-started`
  comes before the room invite) and `notify`. `worldwar.get_queue_info` with
  `all_queues` true gave `{"queues": []}` for an account that is not in an
  operation. [verified, 2026-12] The battle list of World War comes from the
  `char` actions `cln_ww_global_status`, `cln_ww_global_status_short` and
  `cln_ww_queue_status`. Its battle block has `id` and `desc.sessionId`. No
  call exists for squadron battles. [script fact]
* **Char actions with an `adm_` prefix** (ban, clan disband, presence check-in,
  World War status) exist in the client. They need a role. Do not call them.
  Other unlisted char actions are World War ones (`cln_ww_*`) and
  `cln_leaderboard_team_get`.
* **Console commands in the client scripts** include `contacts.*` (including a
  fake presence command) and `debug.*` helpers. They run on the local client.
