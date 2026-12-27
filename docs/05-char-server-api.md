# War Thunder `char` server API and JWT auth

> Initial research: llamaz (https://github.com/llama-for3ver), Lux, and axiangcoding (https://github.com/axiangcoding).
> Contributors: DagorEngine by Gaijin Entertainment (the BLK wire format and the `yuplay2auth` login library). https://github.com/GaijinEntertainment/DagorEngine

This document describes the War Thunder online `char` server API and the login
that mints its JWT. The sources are empirical research against the live server
on a throwaway account, clients that use these requests in production, the
datamine (v2.57.x), the retail `aces` binary, and the public DagorEngine
`yuplay2auth` login library.

The document has four parts:

* Section 1: how to mint a token for your own account.
* Sections 2 and 3: requests that only get data.
* Section 4: actions that change the account state.
* Section 7: an index of every action name that the client holds.

The `char` server holds the account profile, the economy, and the clan data.
Each item has a tag:

* [verified]: seen working in a client or in recorded answers.
* [source]: read from the client code or the DagorEngine source, not tried live.
* [unverified]: reported or inferred, not proven.
* [documented]: from the public Gaijin Application Platform (GAP) docs, not
  tried with a War Thunder token.
  https://gaijinentertainment.github.io/gaijin-application-platform/

All ids, nicks and tokens in the examples are placeholders.

For the DataBlock (BLK) binary format, see
[02-file-formats.md](02-file-formats.md). This document names the two BLK
variants (FAT `0x01` and BBF3) but does not re-explain the format. For the
squadron rating fields, see [10-sre-tss-info.md](10-sre-tss-info.md) section 9.
For the repositories and tools, see
[09-tooling-and-repos.md](09-tooling-and-repos.md).

---

## 1. Mint a token (login)

The `char` server authenticates each request with a JWT (JSON Web Token). The
Gaijin auth server issues the JWT when an account logs in with its email and
password. Use this only for your own account.

### 1.1 The login request

* URL: `https://auth.gaijinent.com/login.php`. The client config also names
  the fallback host `auth-fallback.gaijinent.com`. [verified; the fallback is
  from config only]
* Method: `POST`.
* `Content-Type: application/x-www-form-urlencoded`.
* The answer is JSON, with HTTP 200 for a success and for most failures.

The minimal form works: [verified]

| Field | Type | Value |
|---|---|---|
| `login` | string | the account email |
| `password` | string | the account password |
| `v` | int | `2` (the login protocol version) |
| `lang` | string | optional, for example `en` |

The game client sends more fields. Clients that copy this form also work:
[verified]

| Field | Type | Value |
|---|---|---|
| `game` | string | `wt` |
| `gapp_id` | int | `50278`, the War Thunder production app id. `50277` and `50276` are the dev and nightly ids. |
| `meta` | int | `1` adds the `meta` block to the answer (section 1.3). |
| `client` | string | the machine id. The server does not check it: any value works. |

Headers that the game client sends, and that work: [verified]

    User-Agent: yuplay2 lib / WarThunder
    X-Client-Id: <the same value as client>

A login without these headers also works, so the server does not require
them. [verified]

Other fields from the DagorEngine login library: [source]

* `declient=<machine id>` instead of `client`, when the client does not want
  to register the machine.
* `nojwt=1`, sent when the client has no app id. The answer then holds no JWT.
* `2step=<code>`, for the second step of a two-step login (section 1.4).
* `distr=<distributor>`, a distribution tag.

One third-party client also sends `jwt_public_key` (an RSA public key). This
is only for signed `/call_signed/` requests, not for the `char` server.
[unverified]

### 1.2 Example

    POST /login.php HTTP/1.1
    Host: auth.gaijinent.com
    User-Agent: yuplay2 lib / WarThunder
    Content-Type: application/x-www-form-urlencoded

    login=<email>&password=<password>&v=2&game=wt&gapp_id=50278&meta=1&client=0

### 1.3 Success response

On success, `status` is `OK`. The JSON holds: [verified]

| Field | Type | Meaning |
|---|---|---|
| `status` | string | `OK` |
| `jwt` | string | the RS256 JWT, about 1 KB. This is the `char` credential. |
| `token` | string | a 64-character session token. It is not the JWT. |
| `token_exp` | int | `3600`. The life in seconds of the session `token`, not of the JWT. |
| `user_id` | string | the account uid (digits) |
| `nick` | string | the game nick |
| `nickorig` | string | the nick as registered |
| `gjnick` | string | the Gaijin account nick |
| `login` | string | the login email |
| `lang`, `country` | string | language and country, two letters |
| `tags` | string | comma list, for example `email_verified,lang_en,player_wt,sso,...` |
| `level` | string | account level, for example `normal` |
| `auth` | string | the login method, for example `login` |
| `reg_time` | string | registration time, Unix seconds |
| `meta` | object | only with `meta=1`. It holds `doc` (JSON text with the accept times of the EULA, privacy policy and terms), `ip`, `geo_city`, `geo_country`, `r_tags` and `type_registration`. |

The DagorEngine library also reads `nicksfx` (a nick suffix). [source]

Do not use `token_exp` as the life of the JWT. Read `exp` from the JWT
(section 1.6). A client that used `token_exp` logs in every hour for nothing.
[verified]

### 1.4 Two-step login (2FA) [source]

The account may have a second factor. The login then answers `status: 2STEP`
with no JWT. The answer holds:

| Field | Type | Meaning |
|---|---|---|
| `userId` | string | the account uid |
| `requestId` | string | the id of this login attempt |
| `hasGjPass` | bool | the account uses the Gaijin Pass app |
| `hasTwoStepEmail` | bool | the account gets a code by email |
| `hasWTR` | bool | a third authenticator kind; its meaning is not known |

The client then sends the same login again with the field `2step=<code>`. A
wrong code gives `status: 2STEPERROR`. None of the clients in this research
used an account with 2FA, so this flow is not tried live.

### 1.5 Login failure

A failed login has a `status` other than `OK`, and often an `error` field.
The HTTP status is usually 200.

Seen live: [verified]

    {"status":"ERROR","error":"IP_ADDRESS_FORBIDDEN"}   the IP address is banned
    HTTP 429                                             rate limited

The `status` values that the DagorEngine library knows: [source]

    OK  ERROR  LOGINERROR (wrong login or password)  EXPIRED  FROZEN
    ERASED (profile deleted)  NOEULA  2STEP  2STEPERROR
    NEED_2STEP (the action needs a two-step login)  RETRY  UPDATE
    FORBIDDEN  NOTFOUND  WRONGEMAIL

`FROZEN` with an `error` text that holds `Account bruteforce` means that the
account is locked after too many bad passwords. [source]

### 1.6 JWT claims

The JWT has three base64url segments. The header is
`{"alg":"RS256","typ":"JWT","kid":"<key id>"}`. The payload holds: [verified]

    app_perm   = 50278 (the War Thunder app id)
    prj        = warthunder
    uid        = <account uid, as a string>
    nick       = <account nick>
    exp, iat   = Unix seconds. exp - iat = 2 592 000 (30 days).
    perm       = ["login.can", "private_data.token_env.production"]
                 (the order varies)
    tgs        = "diffcurr,email_verified,lang_en,player_wt,sso,
                  sso_allowed_post,..."
    auth       = login
    lng, cntry = language, country
    slt        = random salt
    fac        = sha256(factor + slt). The factor is the device id of the login.
    loc        = sha256(location of the login IP address + slt)
    iss, kid   = issuer ("1" is the Gaijin login service) and key id

The meanings of `slt`, `fac`, `loc` and `iss` are [documented]. Other claims
that a Gaijin JWT can hold: [documented]

    rat        = time of the last refresh. Only in a refreshed token.
    rev        = token revision. An administrator raises the revision of the
                 account to revoke all older tokens.
    aud        = the one application id that accepts the token
    fip        = the IP networks (CIDR) that can use the token
    links      = linked platform ids, for example steam_id, psn_id, live_xuid
    svc        = "1" for a service account

A reader can decode the payload to get `uid` and `exp` without the key. The
client does not verify the signature. The `char` server verifies it.

The public keys are open to all, with no login: [verified 2026-12]

* `GET https://login.gaijin.net/proxy/api/keys`: all keys, in JWKS format.
* `GET https://login.gaijin.net/proxy/api/key/<kid>`: one key, in PEM format.

A server that receives a JWT from a user must verify the signature with the
key for `kid`, then `iss` and `exp`.

### 1.7 Lifetime and renewal

* The JWT of an account without 2FA lives 30 days. [verified]
* The JWT of an account with 2FA lives about 24 hours. For a long-lived token,
  use an account without 2FA. [verified]
* To renew the JWT, log in again before `exp`. Keep a margin, for example one
  minute to one hour. [verified]
* A refresh request also works, and it needs no password:
  `POST https://login.gaijin.net/api/permissions/refreshJwt` with the JSON body
  `{"jwt":"<jwt>"}`. The answer is `{"status":"OK","jwt":"<new>"}`. The new
  token lives 30 days from the refresh. `iat` does not change, and a `rat`
  claim holds the refresh time. The `char` server accepts the new token, and it
  still accepts the old one. [verified 2026-12, one account without 2FA, with a
  token that was not expired]
* The docs say that the refresh also updates `nick` and `tgs`, and that it
  accepts an expired token. [documented]
* `POST https://login.gaijin.net/proxy/oauth/exchange` with the header
  `Authorization: Bearer <game JWT>` and an empty JSON body gives an `id_token`.
  It lives 1 hour and holds `sub` (the uid), `nickname` and `email`. The
  `char` server is not one of its audiences. [verified 2026-12]
* The permission calls (`/api/permissions/user/info`, `/api/permissions/meta/data`)
  need the header `Factor`: the `client` value of the login. A missing factor
  gives `wrong token factor hash`. [verified 2026-12]
* A `GET /json` read answers the JSON errors `TOKEN_EXPIRED` or
  `INVALID_TOKEN` when it rejects the token (section 2.5). Treat these two
  codes as the signal to log in again. [verified]
* On `POST /char`, the error code for a bad token is not known. [unverified]
* The DagorEngine library can log in again with the session `token` (form
  field `token`) at a separate token-login URL. That URL is not in the public
  source. [source]

### 1.8 Login in the browser, without the password [documented]

A program can let the user log in on the Gaijin page and then receive the
result. The program never sees the password. The host is `login.gaijin.net`.

1. `POST /proxy/api/gameSession/getGsid`. All fields are optional: `factor`
   (needed to get a JWT), `gapp_id`, `public_key`, `fixed_ip`, `meta`. The
   answer holds `gsid`. The session lives 2 minutes. Each poll extends it, to
   20 minutes at most.
2. Open `https://login.gaijin.net/?gsid=<gsid>` in the browser.
3. `POST /proxy/api/gameSession/getGsidResult` with `gsid`. The server holds
   the request for up to 30 s. On `RETRY`, wait `delay` seconds and poll again.
   On `OK`, the answer holds the fields of section 1.3.
4. `POST /proxy/api/gameSession/closeGsid` with `gsid` and `status`
   (`Success` or `Error`).

Send the fields as a form, not as JSON. The docs show JSON, but the server then
answers `Empty game session ID`. `getGsid` does not check `gapp_id`: a made-up
id also gives a `gsid`. The poll answers `RETRY` after about 30 s. [verified
2026-12; the full login is not tried]

The poll must come from the IP address that made the session. If the first
request sent a `public_key` (RSA, base64), the later requests carry a
`Request-Sign` header (RSA SHA-256 of the body) and the IP is not checked.

### 1.9 OAuth 2.0 / OpenID Connect

`login.gaijin.net` is also an OpenID Connect provider (authorization code
flow). The configuration is public at `/.well-known/openid-configuration`.
[verified 2026-12] A site needs a `client_id` and a `client_secret` from
Gaijin. The scopes are `openid`, `email`, `profile`, `offline_access` and
`trust`. The `sub` claim is the user id. [documented]

### 1.10 Login limits (IP ban)

Many logins from one IP address likely cause an IP ban (not proven). Observed
case: a login about every 2 s for some days. After that, each login from that
IP returned HTTP 200 with `IP_ADDRESS_FORBIDDEN`. The ban applies to the IP
address, not to the account. [verified]

* Log in once and keep the JWT for its 30 day life. Do not log in per request.
* Share one login between parallel requests. Do not let each request log in.
* On a failed login, wait before the next attempt (back off). Wait longer on
  `IP_ADDRESS_FORBIDDEN` or HTTP 429, for example 15 minutes and more.
* A `char` error about the requested id is not a token fault. Do not log in
  again for it.

A login takes about 4 s. [verified]

---

## 2. Request basics

### 2.1 Hosts

The `char` endpoint is a per-region host, for example
`https://char-lw-nl-005-2.warthunder.com`. Hosts `-2` to `-5` exist. The client
selects a host from a "circuit blk" that it pulls from
`public-configs.warthunder.com`. [verified]

### 2.2 The `token` header

The client sends the JWT in the `token` HTTP header on every `char` request,
read and write. The `token` header is the only credential. There is no
request signature. [verified]

### 2.3 Read transports

A read action works on two transports. The action name, the token and every
argument are HTTP headers on both. There is no body. [verified]

* `GET https://char-<host>.warthunder.com/json`
* `POST https://char-<host>.warthunder.com/char` with no body.

The two transports give the same success body. They differ in the failure
body (section 2.5).

Header values must be Latin-1. A client library may refuse to send other
characters. [verified]

Some actions also need the platform headers `platform: PC` and
`platform_id: 2`. The game client sends `platform_id: 9` on writes
(section 4.2). [verified]

### 2.4 Success response

The success response is a binary DataBlock. Two formats occur. See
[02-file-formats.md](02-file-formats.md) for the format details. [verified]

* FAT, first byte `0x01`. Most read answers use this format. The `/char`
  write-success profile blob also uses this format.
* BBF3, first five bytes `00 42 42 46 03` (`\0BBF\3`). The older format. Some
  read answers still use it, for example `cln_get_meta_blk`.

A decoder picks the format from the leading bytes. Some decoders wrap the
result in a `root` block. Unwrap it before you read the fields. A list with one
item decodes as a single object, not a list. [verified]

The game client asks for a compressed answer with the header
`chardcompressedanswer: on`. The first body byte is then the codec (`b` =
bzip2). A client that does not send this header gets the plain blob.
[verified]

### 2.5 Failure response

* `GET /json`: HTTP 200 with a small JSON body:

        {"result":{"success":false,"error":"<CODE>"}}

    A JSON body from a read is always an error. A success is always binary.

* `POST /char`: HTTP 200 with a text body `!ERROR:<CODE>`. A BLK success never
  starts with `!` (`0x21`), so the first byte tells the two apart.

[verified]

HTTP errors also occur. Clients retry with a growing wait on HTTP 403 and on
network errors. One client logs HTTP 503 as a rate limit. The exact meaning of
403 and 503 is not known. [unverified]

### 2.6 Read error codes

    LANGUAGE_REQUIRE            missing lang header
    CLAN_IS_NOT_EXISTS          unknown clan
    NO_DATA_RECEIVED            missing required data
    NAME_EXPECTED               action needs a name
    PLATFORM_EXPECTED           action needs the platform headers
    BAD_ACTION                  the action name is in the binary but this
                                cluster rejects it
    BAD_REQUEST                 a bad argument value, for example sortField
    BAD_USERID                  both userId and userid were sent
    FULL_DOWNLOAD_DENIED        the full profile blob is not downloadable
    UNKNOWN_USERID              needs a valid target uid
    UNKNOWN_STORAGE_TYPE        unknown storage type for a stored blob
    INVALID_VALUE               bad leaderboard params
    INVALID_REQUEST             the action needs request params
    INVALID_PARAMS_NO_CACHE_ID  a request without its cache id
    INVALID_SHARD_ID_PROVIDED   a request with a bad shard id
    DECLINE_TO_CREATE_NEW_PROFILE  the uid has no game profile
    OBSOLETE_USER_PROFILE       an old account with no migrated profile
    ACCESS_DENIED_FOR_OTHER_PROFILES  the action reads only your own profile
    TOKEN_EXPIRED, INVALID_TOKEN      the JWT is rejected (section 1.7)

[verified]

---

## 3. Data reads

These actions only get data. Each one is a read on `GET /json` or
`POST /char` with no body (section 2.3).

### 3.1 `ano_get_public_userstat`: public profile and awards

The public profile of any player. [verified]

Headers:

| Header | Type | Value |
|---|---|---|
| `action` | string | `ano_get_public_userstat` |
| `token` | string | the JWT |
| `userId` | int | the target uid. `userid` also works. Send one of them only: both give `BAD_USERID`. |

Example:

    GET /json HTTP/1.1
    Host: char-lw-nl-005-2.warthunder.com
    action: ano_get_public_userstat
    token: <JWT>
    userId: 100000001

Response: a FAT block of about 29 KB. Top-level fields:

| Field | Type | Meaning |
|---|---|---|
| `userid`, `nick` | string | the account uid and nick |
| `clanId`, `clanTag`, `clanName` | string | the squadron. Absent when the player has none. |
| `clanMemberRole`, `clanType` | int | role in the squadron, squadron type |
| `lastDay`, `registerDay` | int | last login and registration, Unix seconds |
| `exp`, `expConverted` | int | account experience |
| `numEliteUnits` | int | count of elite vehicles |
| `title` | string | the title in use, an unlock id, or empty |
| `titles.name` | string or list | the earned titles. A bare string when there is one. |
| `icon`, `iconName`, `frame`, `background`, `shcType` | | avatar and card look |
| `penaltyStatus` | string | `CLEAN`, `DEVOICE` (chat ban) or `BAN` |
| `era.<country>` | block | highest rank per class (`Aircraft`, `Tank`, `Ship`, `Helicopter`, `Boat`, `Human`). `-1` where the tree is not open. |
| `unitsPerCountry.<country>` | block | `numUnits`, `numEliteUnits` |
| `aircrafts.<country>` | block | despite the name, every owned unit of that nation, all unit types, premiums included, as `<unit id>: 0, 1 or 2`. The key count equals `unitsPerCountry.<country>.numUnits`; the number of 2s equals `numEliteUnits` (2 = elite; 0 and 1 not decoded). [verified 2026-12] |
| `slots.<country>` | block | units in the crew slots, `<unit id>: <n>` |
| `summary.<bucket>.<difficulty>` | block | totals per game type. Buckets: `pvp_played`, `skirmish_played`, `single_played`, `campaign_played`, `dynamic_played`, `builder_played`, `other_played`. Difficulties: `arcade`, `realistic`, `hardcore`. Each holds `missionsComplete`, `victories`, and per vehicle class (`fighter`, `tank`, `SPAA`, `ship`, ...) `timePlayed` (s), `air_kills`, `ground_kills`, `naval_kills`, `respawns`, plus `*_ai` and `*_bot` kill counts. |
| `userstat.<mode>.total.<unit>` | block | per-vehicle lifetime counters: `flyouts`, `deaths`, `victories`, `defeats`, `air_kills`, `ground_kills`, `naval_kills`, `wp_total`, `online_exp_total`, `was_in_session`. A zero is left out. Modes seen: `none`, `arcade`, `historical`. |
| `leaderboard.<queue>` | block | per-queue standings, for example `air_realistic`, `tank_arcade`, plus `arcade`, `historical`, `simulation`. `value_total.<metric>` is all time, `value_inhistory.<metric>` is the last month. Each metric has the value and `idx`, the global position, zero-based (`-1` = no standing). Random Battles only. |
| `unlocks` | dict | every award as `{type, stage?}` |
| `closedUnlocks`, `classinessAwards` | dict | seen empty |

Awards: one account held 750 `unlocks` entries:

    achievement 434 · challenge 156 · medal 91 · trophy_steam 69

The profile holds no skins or decals. Unlock ids such as `ch_skins` or
`decal_applied` record an action, not an item. [verified]

Not in this profile, nor in `ano_get_bin` (section 3.2): RP already put into
a unit under research, units researched but not bought, the current research
target, free RP, premium account time, boosters and talismans. The `hangar`
block of `ano_get_bin` holds per-unit state (`eliteStatus`, `tierNumber`,
`modificationComplete`, `battlesCount`, `investMode`) only for some units, not
the whole tree. `userstat.<mode>.total.<unit>.online_exp_total` is the battle
score, not RP: on one profile its sum over the aircraft in `historical` was
97% of `leaderboard.air_realistic.value_total.score`. `flyouts` counts spawns.
`was_in_session` counts battles that had the unit in the line-up, so it can be
higher than `flyouts`. `historical` also holds aircraft sorties flown in
ground Realistic battles (the aircraft `flyouts` sum was well above the air
leaderboard `flyouts`; inferred). `wp_total` is the SL earned with the unit.
Play time exists only per class and difficulty
(`summary.pvp_played.<difficulty>.<class>.timePlayed`, seconds), not per unit.
The leaderboard gives the real battle count (`each_player_session`) and
`averageScore` per queue. [verified 2026-12]

Errors: `DECLINE_TO_CREATE_NEW_PROFILE` (a uid with no profile),
`OBSOLETE_USER_PROFILE` (an old account with no migrated profile),
`BAD_USERID`. [verified]

### 3.2 `ano_get_bin`: owned cosmetics and hangar state

The owned skins, decals and decorations of any player, and the skin last
selected on each vehicle. [verified]

Headers: `action: ano_get_bin`, `token`, `userId: <uid>` (one id header only,
as in section 3.1).

    GET /json HTTP/1.1
    action: ano_get_bin
    token: <JWT>
    userId: 100000001

Response: a FAT block of about 470 KB with these keys:

    serverTime registerTime expiredTimeCorrection clanId clanMemberRole
    clanType clanTag clanName hangar weapons modifications crews decals
    attachables unitsExtraData resourcesInfo weaponPresets

* `resourcesInfo.core`: every owned resource, as `{exteriorInfoParams}`
  (values 1, 8 and 32 seen; meaning not known). A stock skin is
  `<unit>/<skin>`, for example `fr_leclerc_azur/esp_market`. A bare key is a
  decal or a decoration. A workshop (UGC) skin is a bare UUID of the form
  `xxxxf000-5a1e-406b-b033-52c0dfa43067`. One account held 1315 entries:
  312 skins, 900 decals, 98 decorations, 5 UUIDs. [verified]
* `hangar.<unit>.lastSkin`: the skin last selected on that unit. A change in
  the hangar shows in the next read within seconds. The `hangar` block held
  only 53 units of that account, with per-unit state (last ammo, last weapon,
  repairs, battle count). 20 of them had no `lastSkin`. Probably the field is
  left out for the standard skin. [verified; the reason is inferred]
* `decals.<unit>.<skin>` and `attachables.<unit>.<skin>`: the decal layout and
  mounted decorations per skin. These blocks hold an entry for every workshop
  skin that was opened in the hangar, owned or not. Do not use them to find
  ownership or the vehicle of a workshop skin. [verified]
* A Marketplace skin that is still a tradable item stays in the Gaijin
  inventory. It is not in `resourcesInfo`, and only the owner's own token can
  read the inventory. [inferred]

Errors: `UNKNOWN_USERID` without a valid uid. [verified]

Section 3.12 tells how to name these items.

### 3.3 `ano_get_wishlist_json`: public wishlist

Headers: `action: ano_get_wishlist_json`, `token`, `userId: <uid>`.
[verified]

The answer is JSON, not BLK:

    {"userId": "<uid>",
     "units": [{"unit": "<unit id>", "comment": "<text>", "time": <Unix s>}]}

### 3.4 `cln_clan_get`: squadron, roster and ratings

Headers: [verified]

| Header | Type | Value |
|---|---|---|
| `action` | string | `cln_clan_get` |
| `token` | string | the JWT |
| `clanId` | int | the squadron id, or |
| `clanName` | string | the full squadron name (Latin-1) |
| `platform`, `platform_id` | string, int | `PC`, `2`. Sent by clients; whether they are required is not tested. |

A `clanTag` header is used by one client. It is not verified. [unverified]

Example:

    GET /json HTTP/1.1
    action: cln_clan_get
    token: <JWT>
    clanId: 1000001
    platform: PC
    platform_id: 2

Response: a FAT block, sometimes wrapped in a block with a single key. Unwrap
it until `members` is present. Fields: [verified]

| Field | Type | Meaning |
|---|---|---|
| `_id` | string | squadron id |
| `name`, `tag`, `lastPaidTag` | string | full name, tag with its decorations, last paid tag |
| `slogan`, `desc` | string | slogan and description |
| `status` | string | `open` when applications are open |
| `autoaccept` | bool | applications are accepted at once |
| `cdate`, `changed_time` | int | creation and change time, Unix seconds |
| `creator_uid` | string | founder uid |
| `members_cnt`, `mlimit` | int | member count and capacity |
| `maxClanActivity` | int | activity cap |
| `members` | list | the roster: `uid`, `nick`, `role`, `platform`, `max_unit_rank`, `date` (joined, Unix s), `initiator`, `initiator_nick` (who accepted the member; absent on founders). One member decodes as a single object. |
| `member_ratings.<uid>` | block | per-member ratings, for example `dr_era5_hist` (personal SRE rating) |
| `activity.<uid>` | block | per-member `exp`, `activity`, `cur`, `total`, `expActivity.<period>.activity`, `history` |
| `astat` | block | squadron stats: `dr_era0..9_{arc,hist,sim}`, `ftime_hist`, `akills_hist`, `gkills_hist`, `battles_hist`, `wins_hist`, `deaths_hist`, `activity`, `clan_activity_by_periods` |

After a season reset, an inactive squadron can lack `astat` and
`member_ratings` but still have `members`. Treat that as 0 points. A deleted
squadron answers `CLAN_IS_NOT_EXISTS`. [verified]

The answer is about 13 KB. It also carries `transactions` (section 3.4.1). Notes
on the fields: [verified]

* `member_ratings.<uid>.dr_era5_hist` is the personal SRE rating of each member.
  The squadron rating is computed from the best 20 member ratings
  ([10-sre-tss-info.md](10-sre-tss-info.md) section 9.2), so a member rating
  change moves the squadron rating.
* `activity.<uid>` holds, for each member, the day values of the last 14 days
  (`history`, keyed by a day number), `exp`, `total`, `cur` and `expActivity` by
  period. It shows who was active on which day. It shows no single battle.
* `astat` holds the totals that change after a squadron battle. One squadron
  battle changed `battles_hist` +1, `wins_hist` +1 (a win), `dr_era5_hist` +8,
  `deaths_hist` +3, `akills_hist` +3, `gkills_hist` +5, and left `activity`
  unchanged. [observed once, 2026-12]

#### 3.4.0 The public web leaderboard and squadron page [verified, 2026-12]

* `GET https://warthunder.com/en/community/getclansleaderboard/dif/_hist/page/<N>/sort/dr_era5`
  needs no login. The JSON (`status`, `data`) has 20 squadrons a page, each
  with `astat` and `transactions`. Page 2000 still answers.
* `https://warthunder.com/en/community/claninfo/<name>` is public HTML: each
  member's nick, rating as a whole number, activity, role and join date.
* The Internet Archive has about 490 days of copies of the page
  `/community/clansleaderboard` (2014 to 2026), but the page loads its rows with
  a script. The tested copies (2014, 2015, 2016, 2019 and 2026) hold no
  leaderboard rows, and no copy of the JSON address was found. It has copies of
  many `claninfo` pages. [verified, 2026-12]
* The player profile pages answer 403 with a Cloudflare challenge.
* How fast the web leaderboard follows the `char` leaderboard after a battle
  is not measured.

#### 3.4.1 The `transactions` ring [observed, meaning not known]

The squadron page and the leaderboard rows carry `transactions`, a list of
exactly 100 ids of 63 bits.

* In the top 100 squadrons, 10,000 slots held 8,222 different ids.
* Each repeated id (1,778) appears in exactly 2 squadrons, never in 3 or more.
  Some pairs of squadrons share up to 16 ids. This looks like one key for each
  battle between two squadrons. It is not proven.
* A small squadron with 53 battles still had 100 ids, so non-battle events are
  in the ring too.
* Against replays of known squadron pairs: 12 of 12 pairs shared an id in
  their rings, where two random squadrons share one at a rate of 5.0%. So a
  shared id marks a battle between those two squadrons. [verified, 2026-12]
* None of 93 known session ids matched an id or one half of an id. The hash of a
  session id (MD5, SHA-1, SHA-256, SHA-512, several string forms) does not equal
  any `transactions` id of the squadron pairs that fought in the stored battles.
* The upper bits are uniform. The low byte is not: in 8,222 different ids it
  runs from 16 to 80, a bell shape with its peak at 26 or 27 (95% between 19 and
  30). Bits 6 and 7 are always 0 and bit 4 is almost always 1. The low byte is
  not the bit count of the rest. Single and shared ids have the same shape. So
  the id is not plain random: it is a random part plus a small derived value.
* A shared id sits at neighbouring ring positions in both squadrons (for example
  93 and 94), so each ring is a circular buffer.
* Timing (observed live, 2026-12-20, polling the squadron leaderboard every 3 to
  4 s): when a squadron battle ends, one new id is appended at the last position
  (index 99) of the ring and the oldest id (index 0) drops out. This happens in
  the same poll step as the change of `astat` (battles, wins, points), and within
  0 to 5 s of the end time of the battle in the replay data. So the last element
  is the newest. The leaderboard row and the squadron page show the same ring.
  Eight such events were seen in 6 minutes among the top 100 squadrons.
* The new id was not equal, and not simply related (xor, difference, halves), to
  the session id of the same battle (4 battles checked).
* Not known: how the id is made, and whether the opposing squadron gets the same
  id at the same moment (the opponent was often outside the top 100).

#### 3.4.2 Past season results in the squadron block [verified, 2026-12]

`cln_clan_get` and each row of `cln_clan_get_leaderboard` also hold the season
awards of the squadron. Thus 10 leaderboard calls of 200 rows give the past
award tiers of the current top 2000 squadrons. The log holds no rating and no
exact place below 3. Old seasons are not complete, because squadrons that
disbanded or fell out of the top 2000 are missing. Of the 100 awards of each
season, such a read found 90 for season 62, 66 for season 59, 43 for season 50,
21 for season 30 and 8 for season 1.

| Field | Meaning |
|---|---|
| `clanRewardLog` | one block per award, key `seasonId<N>_<tier>` (`top5`, `till10`, `till20`, `till50`, `till100`). Absent when the squadron has no award. |
| `clanSeasonRewards` | the newest place award, `regaliaTags` is the tier |
| `clanSeasonRatingRewards` | the award of the current season for 1000 points (`regaliaTags` `common`). It holds the id, start and end of the current season. |
| `clanBestRewards` | the awards that the squadron shows on its page |
| `clanRewardRatingPerUser_<N>` | `d<day>` blocks for season N. The day number is days since 1970-01-01. |
| `currentTagRegalia` | the tag decoration in use |

Each `clanRewardLog` block holds:

| Field | Meaning |
|---|---|
| `seasonId` | season number since the first season |
| `seasonStartTimestamp`, `seasonEndTimestamp` | start and end, Unix seconds UTC |
| `numInYear` | 0 to 5. The game shows it plus 1 as a Roman numeral. |
| `t` | time of the award |
| `titles` | `<place>@<difficulty>`, for example `place3@historical`, `top50@historical`. It can be a list. |
| `type` | `worldWar` for a World War award. These have their own season ids. |

Only squadrons that still exist show their past places. Section 9 of
[10-sre-tss-info.md](10-sre-tss-info.md) gives the season calendar.

### 3.5 `cln_clan_find_by_prefix`: squadron search

Headers: [verified]

| Header | Type | Value |
|---|---|---|
| `action` | string | `cln_clan_find_by_prefix` |
| `token` | string | the JWT |
| `namePrefix` | string | start of the name, as typed |
| `tagPrefix` | string | start of the tag, lower case, with no decorations (`=ABC=` → `abc`) |
| `start` | int | offset, `0` |
| `count` | int | rows. The server returns 100 at most. |
| `shortMode` | string | `on` leaves out the roster of each row (about 13 KB per row without it) |
| `platform`, `platform_id` | string, int | `PC`, `2` |

Send `namePrefix`, `tagPrefix`, or both. With both, the answer is the union.
The tag matches the stored field `tagl` (the tag, lower case, decorations
removed).

Response: a block with a `clan` list. Each row holds `_id`, `tag`, `name`,
`members_cnt`, `status`, and, without `shortMode`, the fields of section 3.4.
An empty result has no `clan` key; it holds `endOfList`. [verified]

### 3.6 `cln_clan_get_leaderboard`: squadron leaderboard

Headers: [verified]

| Header | Type | Value |
|---|---|---|
| `action` | string | `cln_clan_get_leaderboard` |
| `token` | string | the JWT |
| `sortField` | string | the `astat` column to sort by |
| `start` | int | zero-based offset |
| `count` | int | rows per page |
| `seasonOrdinalNumber` | int | `-1` = the current season; the season id of the previous season gives its final table (see below) |
| `shortMode` | string | `on` or `off` (as in section 3.5) |
| `platform`, `platform_id` | string, int | `PC`, `2` |

`sortField` values: [verified]

* Accepted: `dr_era5_hist` (the squadron battle rating), `activity`,
  `clan_activity_by_periods`.
* `dr_era5_arc` is accepted, but it gives 0 for every squadron.
* `dr_era5_sim` and `members_cnt` give `BAD_REQUEST`.

* One leaderboard page is a snapshot of the `astat` totals of up to 100
  squadrons for one call. [verified]
* The values of the leaderboard equal the values of the squadron page
  (`cln_clan_get`) for 30 squadrons that were compared. No lag was seen, but no
  battle ended between the two reads, so a lag after a battle is not excluded.
  [verified for equality, lag unknown]
* **Previous season** [verified, 2026-12, during season 63]. With
  `seasonOrdinalNumber: 62` the server gives the final table of season 62: the
  rating and the season totals (`battles_hist`, `wins_hist`, `akills_hist`,
  `gkills_hist`, `deaths_hist`, `ftime_hist`) of each squadron. 665 squadrons had
  a rating above 0. Ranks 1 to 110 agreed with the season awards (section 3.4.2),
  except for one squadron with no award.
  * Only one past season is there. The server has 3 slots, and the slot is the
    number modulo 3: 59 and 5 also gave the table of 62, and 60 gave the current
    one. So check that the answer is the season that you asked for.
  * Season 61, two seasons back, was empty (no ratings). The slot is probably
    cleared for the next season. So read the final table of a season before the
    following season ends. [inferred]
  * The number of the next season gives `FUTURE_SEASON_ORDINAL_NUMBER_PROVIDED`.
  * Other headers (`season`, `seasonId`, `history`, `date`) have no effect.
* `akills_hist`, `gkills_hist`, `deaths_hist` and `ftime_hist` are also accepted
  as `sortField`. `battles_hist`, `wins_hist` and `cdate` give `BAD_REQUEST`.
  [verified]
* 200 rows per page work. [verified]
* 6 pages cover 600 squadrons. A cycle of 6 calls took 10 to 20 s at about one
  call per 1.2 s. The `char` server gave no error and no rate limit at that
  pace. A faster rate was not tested. [verified, 2026-12]
* The `region` label of a squadron row is not the cluster of a battle.
  [verified]

Example:

    GET /json HTTP/1.1
    action: cln_clan_get_leaderboard
    token: <JWT>
    sortField: dr_era5_hist
    start: 0
    count: 50
    seasonOrdinalNumber: -1
    shortMode: on
    platform: PC
    platform_id: 2

Response: a block with a `clan` list (an empty page holds `endOfList`). Each
row holds `pos` (zero-based rank on the whole board), `_id`, `tag`, `name`,
`desc`, `slogan`, `region`, `members_cnt`, `status` and `astat` (section
3.4). The sort value is `astat.<sortField>`. [verified]

### 3.7 `cln_get_price_ex`: price and localisation table

Headers: `action: cln_get_price_ex`, `token`. No arguments. [verified]

Response: a FAT block of about 5.4 MB (about 20 MB as JSON). It has two
top-level blocks, `Common` (the values) and `English` (a localised mirror).
Each holds:

    aircrafts skills exp_to_gold_rate xpRate wpRate xpFirstWinInDayMul
    wpFirstWinInDayMul xpFirstBattleForDayMul wpFirstBattleForDayMul
    xpRateForFirstBattlesOnAircraftMul unlocks unlockCrew unlockCrewGold
    trophy warbonds items decals skins attachable discounts ...

* `Common/attachable/<id>.costGold`: the server price of a decoration. `-1`
  means not for sale. The same holds for `decals` and `skins`.
* `Common/trophy/<id>`: the trophy boxes with price and prizes.
* `Common/warbonds/WarBond/<season>`: the current warbond shop. The shop is
  server-driven. It is not in the datamine.

### 3.8 `cln_get_meta_blk`: meta block

Headers: `action: cln_get_meta_blk`, `token`. No arguments. The answer is a
small BBF3 block (about 660 bytes). Its content is not described. [verified]

### 3.9 Other read actions

These names are in the client. A call with no arguments gave the error in the
last column, which names the missing argument. The arguments are from the
client scripts and are not verified. [unverified unless marked]

| Action | Known arguments | Answer to a bare call |
|---|---|---|
| `ano_get_external_ids` | `userid` | an 8-byte FAT block for the own uid (nearly empty). Meant to hold linked platform ids. |
| `cln_get_entitlements_price_ex` | none | a 6-byte body that starts with `!` (an error) |
| `cln_get_initial_meta` | `platform`, `platform_id` | `PLATFORM_EXPECTED`, then `NO_DATA_RECEIVED` with them [verified] |
| `cln_get_news_ex` | `lang` | `LANGUAGE_REQUIRE` [verified] |
| `cln_get_general_blk` | storage type, `name` | `UNKNOWN_STORAGE_TYPE` [verified] |
| `cln_get_binary` | `name` | `NAME_EXPECTED`. The full profile blob gives `FULL_DOWNLOAD_DENIED`. [verified] |
| `cln_get_leaderboard` | leaderboard params | `INVALID_VALUE` [verified] |
| `cln_get_items_count_for_limit` | data | `NO_DATA_RECEIVED` [verified] |
| `cln_get_events_winners` | data | `NO_DATA_RECEIVED` [verified] |
| `cln_clan_get_log` | `_id`, `count`, `events`, `last` (client script) | `NO_DATA_RECEIVED` for a real squadron too. The client uses it for membership events (create, join, leave), not for battles. [verified] |
| `cln_ww_get_operation` | cache id | `INVALID_PARAMS_NO_CACHE_ID` [verified] |
| `cln_ww_get_logs` | shard id | `INVALID_SHARD_ID_PROVIDED` [verified] |
| `cln_find_users_by_nick_prefix` | `prefix` | `NO_DATA_RECEIVED` [verified] |
| `cln_get_events_leaderboard` | the event name | an empty list for `clan_battles_2_m` and `clan_battles_2_e`. The global leaderboard modes have no squadron battle mode. [verified, 2026-12] The call needs the headers `event`, `sortField`, `start`, `count`, `inverse`, `clan`, `version`, `targetPlatformFilter` and `tournamentMode`. `tournamentMode` takes the text `TM_NONE` (a number gives `INVALID_TOURNAMENT_MODE`). `sortField` `rating` is valid (an empty or unknown name gives `INVALID_FIELD_NAME`). With `clan=true`, `clan_battles_1_e` and `clan_battles_2_e` give no rows (`endOfList` true, `superiorityBattlesThreshold` 10), also in the self-row form (`start=-1`, `count=-1`, `clanId`). [verified, 2026-12] |
| `ano_get_leaderboard_json`, `cln_get_leaderboard_json`, `cln_clans_list_get_short_info` | sections 7.7 and 7.9 | not tried |

These answer `BAD_ACTION` on the production cluster: `cln_details`,
`cln_legacy_get_userdata`, `cln_get_userstat`, `cln_get_ugc_items_info`.
[verified]

### 3.10 Reads refused for a foreign id

These actions answer `ACCESS_DENIED_FOR_OTHER_PROFILES` for an id that is not
the token's own: `cln_get_showcases`, `cln_get_short_user_info_jwt`,
`cln_get_partner_executed_unlocks`. The userstat proxy actions (`GetStats`,
`GetUnlocks`, `GetUserStatDescList`, `GetTablesInfo`) also refuse a foreign id.
[verified]

The public profile (`ano_get_public_userstat`) holds a day-level last-seen
value and lifetime counters only. The full `cln_get_short_user_info_jwt` answer
is a JWT with a `zip` header of `ZSTD` (decompress the payload first). It holds
`short_user_info` with about 1,400 profile fields: penalties, chat state,
squadron id, role and tag, battle and win counts, profile icon and frame, total
experience, premium flag, and the maximum economic rank per unit class and
mode. It is about 36 KB. It has no battle id, no session and no region. The
member data of the matching server holds a version of about 1 KB
([12-matching-server.md](12-matching-server.md)). No `char` call gives a last
battle, a session id or a region of a battle. The reads that are not tied to a
foreign id give only lifetime counters, ratings and rosters. A squadron record
holds cumulative counters (`battles_hist`, `wins_hist`): a change in them shows
that a squadron battle ended, and gives no id. A sweep of about 210 read calls
on the `char` server and its proxies (userstat, contacts, inventory, ugc, nick)
found no battle, session, map or cluster field. [verified, 2026-12]

`cln_get_users_terse_info` does work for foreign ids. The id list goes in the
header `usersList`, separated by `;`. The client sends hundreds at once. The
answer is a block keyed by uid with `nick`, `clanTag`, `clanName`, `title`,
`pilotIcon`, `pilotId`, `frame`, `background` and `shcType`. [verified 2026-12]

### 3.11 Player search by nick

The `char` server has no known working nick lookup. The companion-app gateway
has one, and it needs no token: [verified]

    GET https://companion-app.warthunder.com/call/
        ?nick=<prefix>&count=999&classname=eaw_Contacts
        &method=jzx_findUsersByNickPrefix&v=9

* The answer is a JSON object `{"<uid>": "<nick>", ...}`.
* The match is a case-insensitive prefix match.
* The server returns 300 results at most, whatever the `count`.
* The answer is in uid order. Sort by nick length to put the exact match first.
* An empty `nick` gives HTTP 500.

Working alternatives (2026-12) [verified]:

* Prefix search: POST to the contact proxy `/json`, headers `action:
  cln_find_users_by_nick_prefix_json`, `token`, `appid: 1067`, content type
  `application/octet-stream`. The body is JSON `{"nick":"<prefix>",
  "max_count":500,"ignore_case":true}`. The answer is `{"<uid>":"<nick>"}`.
  With `ignore_case` false the match is case sensitive.
* Exact nick to uid: POST to the nick service `/public/resolve/nicks` with the
  header `Authorization: Bearer <jwt>` and the body `{"nicks":["a","b"]}`. The
  answer is `{"status":"OK","result":{"<nick>":<uid>}}`.

Status 2026-12-13: this gateway path now answers HTTP 404 (`Cannot GET /call/`,
nginx + Express) for the same query. No CORS header is sent. [verified]

Public pages, for a client-side web tool: the official profile page
`warthunder.com/<lang>/community/userinfo/?nick=<nick>` answers 403 with
`cf-mitigated: challenge` (Cloudflare) and `cross-origin-resource-policy:
same-origin`, and `robots.txt` disallows `*/userinfo/*`. So a page on another
site cannot read a player's profile. No public source shows research progress
(RP put into a vehicle); only the game client has it. [verified 2026-12-13]

### 3.12 Cosmetics: names and sources

How to name the items of `ano_get_bin` (section 3.2). All from the game files:

| Item | Lang key | Source |
|---|---|---|
| Stock skin | `<unit>/<skin>` | `lang/unlocks_skins.csv`, `regional_skins.csv` |
| Stock skin, no own row | the key that `skins_localization.blk` gives | `aces.vromfs.bin` `config/` |
| Stock skin, last fallback | `skin/<skin>` | `lang/unlocks_skins.csv` |
| Standard skin | `default_skin_loc` | `lang/unlocks_skins.csv` |
| Decal | `decals/<id>` | `lang/unlocks_decals.csv`, `regional_decals.csv` |
| Decoration | `attachables/<id>` | `lang/unlocks_attachables.csv` |
| Workshop skin | none | item definition name (section 3.13) |

`skins_localization.blk` maps pairs such as `germ_leopard_2a6/lederbraun` to
`skin/ger_camo_lederbraun` (10153 pairs). These rules named all 312 skins and
all but one of 900 decals of the account above. [verified]

**Stock and special decals.** Most owned decals are stock: every player can get
them. A decal or decoration is stock when its definition
(`char.vromfs.bin` `config/decals.blk` or `attachable.blk`, plus
`regional.vromfs.bin` `config/decals_ext.blk`) has `costGold > 0`, or when its
`unlock` (a string or a list) names an entry in `config/unlocks.blk`
`unlockable[]` whose `mode.type` is a play-progress counter:

    missionsWonScore missionsPlayedScore missionsWon killedPlayersScore
    killedGroundScore burnedUnitsScore totalMissionScore awardDamage
    amountDamagesZone char_aircrafts_in_era char_login_time_range

`char_login_time_range` grants the 160 `common/numbers` decals at login. The
other decals (`costGold -1` and no progress unlock) come from events, packs,
tournaments, partners or the Marketplace. Of one account's 900 decals, 607 were
stock. Of its 98 decorations, 24 were stock. `unlocks.blk` `default.unlock` (51
ids) holds no decals. [verified]

**Vehicle of a workshop skin.** `aces.vromfs.bin` `config/skins_market.blk` is
keyed by unit. Each block (a list when the unit has several) has a
`marketplaceItemdefId`. The client reads this file to list Marketplace skins
per vehicle. Join it with the item definition that has the UUID as its
`resource` (section 3.13). This mapped all 5 owned workshop skins of the
account above. A few itemdefs are listed for more than one unit. [verified]

### 3.13 Marketplace and inventory reads

These services are not the `char` server, but they take the same JWT.

**Item definitions.** [verified]

    POST https://inventory-proxy-01.gaijin.net/char
    action: GetItemDefsClient
    token: <JWT>
    appid: 1067

    {"itemdefids": "<id>,<id>", "language": "english"}

The ids are a comma string. A JSON array gives
`!ERROR:INVENTORY_INVALID_PARAMETERS`. The answer is `response.itemdef_json`,
about 2.7 MB with 2470 definitions, and it seems to hold the whole client
catalog whatever ids are sent. Fields used:

    itemdefid  name  marketable  market_hash_name  tags  icon_url
    meta = resourceType:t="skin"; resource:t="<uuid or resource id>"

`GetInventory` (the own inventory) and `GetItemPrices` are on the same host.
Their arguments are not described. [unverified]

**Market search.** `POST https://market-proxy.gaijin.net/web` as a form:
[verified]

    action=cln_market_search  token=<JWT>  skip  count (100 works)
    text  language=en_US  options=any_sell_orders  appid_filter=1067

Without `token` the answer is `TOKEN_REQUIRED`. Each asset has `hash_name`,
`name`, `price`, `depth` and `tags` (`type:skin|decal|attachable|chest|key|…`).
The full War Thunder listing was 2829 items over 29 pages.

**Hash name forms.** [verified]

    ugcitem_<itemdefid>        workshop skins
    id<itemdefid>_<resource>   decals and decorations, e.g. id300016_direct_hit_decal
    <display name>             older items and vehicles

The resource id in the second form is the same id as in `resourcesInfo.core`.
Stock, pack, event and esports skins are not Marketplace items. Of one
account's 1315 resources, 16 had a listing.

**Listing page.** `https://trade.gaijin.net/market/1067/<hash_name>`, from the
site's route `market/:app_id/:item_hash_name`. `/?a=<app>&n=<hash>` redirects
there. [verified from the site bundle]

### 3.14 The userstat server: battle pass, seasons and event progress

[verified 2026-12, reads with the token of the own account] The stats,
contacts, inventory and leaderboard services of the game are the general
services of the Gaijin Application Platform (GAP).

    POST https://userstat-proxy-01.gaijin.net/char   (also -02)
    action: <name>
    token: <JWT>
    appid: 1067

There is no body. The answer is JSON: `{"response": {...}}`.

| Action | Gives |
|---|---|
| `GetTablesInfo` | the time tables: `interval` and `prevInterval`, each with `start`, `end` and `index` |
| `GetUserStatDescList` | the definition of every stat and unlock. The game also sends the header `language`. |
| `GetStats` | the stat values of the own account, per table and mode |
| `GetUnlocks` | the progress of the own unlocks: `stage`, `lastRewardedStage`, `progress`, `nextStage`. The game sends the header `changedSince` to get only the changes. |

* The table `seasons` is the battle pass season. `index` is the season number.
  Season 25 is 2026-10-21 12:00 to 2027-01-20 11:59:59 UTC. The table
  `21d_cycle_game_pass` is a cycle of 21 days.
* The battle pass is in `GetUserStatDescList` as unlocks:
  `battlepass_season_common_<N>` and `battlepass_season_premium_<N>` (151 stages
  each in season 25), `battlepass_season_wbshop_<N>` (the Warbond shop levels),
  and `battlepass_season_<N>_challenge_<1..14>` and `_challenge_all`.
* A stage holds `progress` (the needed value) and can hold `rewards`, a map from
  item definition id to count. `GetItemDefsClient` (section 3.13) gives the
  names, for example `740018` = "400 Warbonds". With two ids in the request, the
  answer held only these two definitions.
* The answer holds the current season only. The next season was not there 24
  days before its start.
* The config format of stats, unlocks, tables and modes is public:
  https://gaijinentertainment.github.io/dev-portal/

### 3.15 World War and custom event leaderboards

World War is not active. Players report no season for years. The newest World
War award in the reward logs of 2000 squadrons (section 3.4.2) is from
2020-07-20. The server still answers with the old tables, and its `startTime`
is only the time of the last calculation. Do not read it as a sign of activity.

[verified 2026-12] `cln_get_leaderboard_json` works on `POST /char` with the
headers `action`, `token` and `appid`, and a JSON body:

    {"gameMode": "ww_users", "table": "season", "category": "rating",
     "start": 0, "count": 100, "resolveNick": 1, "platformFilter": "",
     "valueType": "value_total"}

* `appid` 1134 is World War. `appid` 1231 is the custom event leaderboards.
  1067 gives `INVALID_APPID`.
* `cmn_get_global_leaderboard_modes_json` with the same `appid` and no body
  lists the `modes`, `tables` and `groups`.
* World War modes: `ww_users`, `ww_users_manager` (commanders) and
  `ww_users_clan` (needs `group`, the squadron id). A suffix selects a map and a
  country, for example `ww_users__fulda_gap_wwmap__country_ussr`.
* World War tables: `season`, and `day1` to `day10`.
* `tableIndex` selects a season. The previous season also answered, with
  `"history": 1` in the `$` block.
* Custom event tables in 2026-12: `snail_cup` and `snail_cup_training`, mode
  `stats`, categories such as `score_rating` and `wins`.
* The answer is a map from nick (or uid, with `resolveNick` 0) to a row. `idx`
  is the place from 0, `_id` is the uid. Each stat is `{"value_total": n}`. The
  first row has a `$` block with `total` (the number of players), `startTime`
  and `deltaTime` (the time and the length of the last calculation).
* One request gives 256 rows at most. Use `start` for the next page. One World
  War season held 324,293 players.
* A bad `category` gives `INVALID_VALUE` and names the category.

---

## 4. State-changing actions

These actions change the account. They act on the token's own account. Use
them only on your own account. This section lists only actions with known
arguments.

### 4.1 Request format

* Endpoint: `https://char-<host>.warthunder.com/char`
* Method: `POST`.
* The action and the auth go in headers.
* The arguments go in the request body as a binary DataBlock (FAT type
  `0x01`). Send the body uncompressed. Do not send the `compr` header.

Example:

    POST /char HTTP/1.1
    action: <action name>
    token: <JWT>
    uidHint: 100000001
    Content-Type: application/octet-stream
    gameVersion: 2.57.1.91
    platform: PC
    platform_id: 9
    transactid: <random 63-bit integer>
    rpver: 0    rsati: 0@00    rpsui: 0
    <body = FAT 0x01 block of the action arguments>

[verified]

### 4.2 Headers

The retail client sends this header set (from its own logs):

    action  gameVersion  comprTypes  internalIp  platform  platform_id
    uidHint  token  rpver  rsati  rpsui  transactid
    Content-Type: application/octet-stream  compr  Expect:

Header notes: [verified]

    token       the JWT. The only credential.
    uidHint     the client's local session uid. The server ignores it: the
                actor is the token's account. Values 0, 1 and a wrong uid all
                gave the same result.
    gameVersion the server validates it. A stale build gets
                !ERROR:INVALID_VERSION. Send the current datamine version, for
                example 2.57.1.91.
    transactid  a 63-bit random value. Reused across retries as an idempotency
                key.
    rpver, rsati, rpsui   session counters. Default values are tolerated.

### 4.3 Compression

Do not send the `compr` header for the body unless you reproduce the client's
exact compression framing. With `compr` present the server tries to decompress
the body and returns `INCORRECT_DATA_RECEIVED<N>`. Plain bodies are accepted.
For a compressed answer, see section 2.4. [verified]

### 4.4 Success response: the profile blob

The success response is the account profile blob as a FAT block (first byte
`0x01`). One recorded success is 378 599 bytes with 22 379 leaf values. The
server is authoritative: each write answers with the new account state. The
blob holds: [verified]

    resourcesInfo   owned resources, each with spendGold
    goldBalance     the gold balance
    attachables     per-vehicle mounted decorations
    warBonds        warbond state
    trophies        trophy state
    userlogs        account event log (buy events are type 47)

A body that the decoder cannot read does not mean that the write failed. In
one recorded case the success body did not decode, but the `userlogs` entry
showed that the server applied the write. [verified]

### 4.5 Failure response

The failure response is HTTP 200 with a `!ERROR:<CODE>` text body. Some codes
add `:<detail>`, for example `!ERROR:OFFER_NOT_FOUND:<offer>`. [verified]

### 4.6 JSON body variant (`EATT_JSON_REQUEST`)

Some `char` actions use `char_send_custom_action(action, EATT_JSON_REQUEST,
blk, text, -1)` instead of `char_send_blk`. The framing is the same request
with the body replaced: [verified]

* The body is the text payload (JSON, or a blk in text form).
* The params blk rides as headers.
* `Content-Type` stays `application/octet-stream`. The server picks the body
  format from the action, not from the content type.

For an inventory action, the `char` server forwards the body to the
inventory service. An error then comes back as a `!ERROR:<CODE>` text body
that carries that service's own JSON envelope:

    !ERROR:<CODE>:{"response":{"success":false,"error":"<CODE>"}}

### 4.7 Known actions

The body arguments are from the GUI scripts of the datamine (v2.57.x). "Live"
means that the action was sent and the server answered with the listed codes.

| Action | Body arguments (FAT block) | What it does | Status | Codes seen |
|---|---|---|---|---|
| `cln_buy_resource` | `name` (string, resource id), `type` (string: `skin`, `decal`, `attachable`, `ship_flag`), `unitName` (string), `cost` (int, SL), `costGold` (int, GE) | buys a skin, decal or decoration | live; success seen | `INVALID_GOODS_COST`, `RESOURCE_ALREADY_EXIST`, `NOT_ENOUGH_GOLD` |
| `cln_buy_unlock` | `name`, `unitName`, `wpCost` (int), `goldCost` (int) | buys an unlock with a price | live | `BAD_INPUT_NAME` |
| `cln_manual_reward_unlock` | `unlock` (string) | opens an unlock that is opened by hand | live | `INVALID_UNLOCK_NAME:<id>` |
| `cln_require_unlock` | `id` (string, not `unlock`) | asks for an unlock | live | `UNLOCK_NOT_FOUND`, `ALREADY_UNLOCKED`, `UNLOCK_NOT_ALLOWED` |
| `cln_buy_trophy` | `name` (trophy id), `index` (int), `cost`, `costGold` | buys a trophy box | live | `BAD_INPUT_NAME`, `TROPHY_CANT_BE_BOUGHT` |
| `cln_exchange_warbonds` | `warbond`, `stage`, `type`, `name` or `amount` | buys from the warbond shop | live | `WARBOND_AWARD_INFO_NOT_FOUND_IN_CONFIG`, `WARBOND_NOT_ENOUGH_SHOP_LEVEL` |
| `cln_reward_specific_battle_task` | `unlockName` (string) | claims a battle-task reward | live | `BAD_INPUT_NAME`; `UNLOCK_NAME_EXPECTED` with a wrong argument name |
| `cln_buy_personal_offer` | `offer` (string) | buys a personal offer | live | `OFFER_NOT_FOUND:<offer>` |
| `cln_inventory_exchange_items` | JSON body (section 4.6) | crafts or exchanges inventory items | live; the framing works | `INVENTORY_INVALID_OUTPUTITEMDEFID`, `INVENTORY_TRANSACTID_EXPECTED`, `INVENTORY_INVALID_MATERIAL`, `FEATURE_IS_NOT_PRESENT:<feature>` |
| `cln_userstat_grant_rewards` | JSON `{unlock, stage}` body, `appid` header | claims a finished challenge reward | live; refuses every body | `INVALID_JSON_RECEIVED`; `REQUEST_GRANT_REWARDS_FAILED` with an empty body |

Notes: [verified]

* `cln_buy_resource`: the server applies its own price. A buy that sends
  `costGold=0` for an item on sale is charged the full price. An item with
  price `-1` gives `INVALID_GOODS_COST` whatever cost is sent. The balance is
  checked before ownership.
* `cln_inventory_exchange_items`: the body needs a `transactid`. A
  `permission` value that the account does not have gives
  `FEATURE_IS_NOT_PRESENT:<permission>`.
* `cln_userstat_grant_rewards`: the correct body for this action is not known.

Actions with arguments from the scripts only, not sent: [source]

| Action | Body arguments | What it does |
|---|---|---|
| `cln_consume_inventory_item` | `itemId` (64-bit item uid), `quantity` | uses an inventory item, for example a coupon |
| `cln_inventory_purchase_item` | `key`, `itemDefId`, `goldCost`, `wpCost`, `amount` | buys an inventory item |
| `cln_multi_consume_inventory_item_json` | text blk body (`textBlk = true`) | uses many inventory items |
| `cln_management_personal_unlocks` | `mode` (`accept` or `decline`), `unlockName` | accepts or declines a battle task |

The client binary names many more write actions (vehicle buys, crew, repairs,
research, saves, clan management). Section 7 lists them all, with the arguments
that the scripts show.
`cln_save_attachables` and `cln_save_decals` save the mounted list only.
`cln_update` needs an economy-delta body whose layout is not known.

### 4.8 Server-side rules for writes

* The server re-prices each buy. It does not trust a cost that the client
  sends. [verified]
* The actor is the token's account. The server ignores `uidHint`. [verified]
* A save to the account's own namespace (for example, mounted decorations)
  writes the mounted list only. It cannot add a resource that the account does
  not own. [source]
* The server gates operator tasks by role. [inferred]

---

## 5. Error code list

Read codes: see section 2.6.

Write and economy codes:

    INVALID_GOODS_COST · RESOURCE_ALREADY_EXIST · NOT_ENOUGH_GOLD ·
    UNLOCK_NOT_FOUND · INVALID_UNLOCK_NAME · BAD_INPUT_NAME · OFFER_NOT_FOUND ·
    WARBOND_AWARD_INFO_NOT_FOUND_IN_CONFIG · TROPHY_CANT_BE_BOUGHT ·
    WARBOND_NOT_ENOUGH_SHOP_LEVEL · ALREADY_UNLOCKED · UNLOCK_NOT_ALLOWED ·
    UNLOCK_NAME_EXPECTED

Framing and transport codes:

    INVALID_VERSION · INCORRECT_DATA_RECEIVED<N> · INVALID_JSON_RECEIVED ·
    REQUEST_GRANT_REWARDS_FAILED · INVALID_REQUEST · CONTENT_SIGN_VALIDATION_FAILED

Inventory codes:

    INVENTORY_INVALID_OUTPUTITEMDEFID · INVENTORY_TRANSACTID_EXPECTED ·
    INVENTORY_INVALID_MATERIAL · INVENTORY_INVALID_PARAMETERS ·
    FEATURE_IS_NOT_PRESENT:<feature>

Auth codes (JSON error body of a read): `TOKEN_EXPIRED` · `INVALID_TOKEN`.
Login codes: see section 1.5.

---

## 6. Open questions

* Whether `refreshJwt` (section 1.7) accepts an expired token, how often a token
  can be refreshed, and the new life for an account with 2FA.
* Whether the browser login (section 1.8) returns a War Thunder token for
  `gapp_id` 50278, its life, and whether the `char` server accepts it.
* The two-step login (section 1.4) is from the source only. The meaning of
  `hasWTR` is not known.
* The URL of the session-token login, and whether a third-party client can use
  the session `token` at all.
* The `char` error code for an expired or bad token on `POST /char`.
* The exact meaning of HTTP 403 and 503 from the `char` host, and the read
  rate limits.
* The leaderboard page cap (100 or 200 rows).
* Whether `cln_clan_get` needs the platform headers, and whether a `clanTag`
  header works.
* The arguments of the reads in section 3.9, and of the actions marked "name
  only" in section 7.
* The body of `cln_userstat_grant_rewards` and of `cln_update`.

---

## 7. Action index

This section lists every `char` action name found in the 2.63 client: the
Linux client binary and the game scripts of the datamine (2.63.0.47). Together
they hold 153 names that start with `cln_` or `ano_`, and a few names with other
prefixes. The server can know more actions than the client names, so this is
not a list of every action on the server. [source]

How to read the tables:

* "Arguments" come from the game scripts, unless the row points to a section
  above. They are not tried live. [source]
* "Name only" means that the name is in the client binary and no script shows
  the arguments. The purpose is then read from the name. [inferred]
* `cost` is the price in Silver Lions and `costGold` the price in Golden
  Eagles.
* A script write sends its arguments as a FAT block (section 4.1). A script
  read sends them as headers (section 2.3). "JSON body" means the variant of
  section 4.6.

The prefix shows the type of caller. [inferred] `cln_` is a client action,
`ano_` can name another profile or squadron, `cmn_` is common data, `noa_` is a
call without a login, `adm_` is an operator action and `dev_` is a developer
action.

### 7.1 Profile, account and storage

| Action | Arguments | Purpose |
|---|---|---|
| `ano_get_public_userstat` | section 3.1 | public profile |
| `ano_get_bin` | section 3.2 | owned cosmetics and hangar state |
| `ano_get_external_ids` | section 3.9 | linked platform ids |
| `cln_get_users_terse_info` | section 3.10 | short profile of many users |
| `cln_get_short_user_info_jwt` | section 3.10 | own profile as a JWT |
| `cln_get_showcases` | none | own showcase data |
| `cln_get_partner_executed_unlocks` | none | own partner unlocks |
| `cln_find_users_by_nick_prefix` | section 3.9 | player search |
| `cln_find_users_by_external_id_list` | name only | player search by platform id |
| `cln_details` | section 3.9 | `BAD_ACTION` on production |
| `cln_get_binary`, `cln_get_binary_explicit` | section 3.9 for the first, name only for the second | profile blob |
| `cln_get_binary_diff`, `cln_get_binary_diff_explicit` | name only | change of the profile blob |
| `cln_get_general_blk` | section 3.9 | reads a general storage block |
| `cln_set_general_blk`, `cln_bulk_set_gblk` | name only | writes one or many general storage blocks |
| `cln_legacy_get_userdata`, `cln_legacy_put_userdata` | name only | old user data. The read gives `BAD_ACTION` (section 3.9). |
| `cln_update` | not known | economy delta (section 4.7) |
| `cln_accept_eula` | name only | accepts the licence |
| `cln_set_external_id` | name only | links a platform id |
| `cln_set_starting_info` | `country` (string), `unitType` (int), `unlock` (string, repeated), the crew presets | first choice of a new account |
| `cln_save_pilot_appearance` | one string for each image type, for example the pilot icon | avatar, frame and background |
| `cln_save_profile_showcase` | `showcaseType` (string), then the fields of that type, for example `battleHardenedMode`, or `favoriteUnit` and `favoriteUnitDifficulty` | profile showcase |
| `cln_select_title` | name only | profile title |
| `cln_steam_achievement_awarded` | name only | reports a Steam achievement |
| `cln_complaint` | name only | report of a player |
| `cln_banuser` | name only | ban of a player |

### 7.2 Prices, shop, meta and news

| Action | Arguments | Purpose |
|---|---|---|
| `cln_get_price_ex` | section 3.7 | prices and names |
| `cln_get_entitlements_price_ex` | section 3.9 | prices of entitlements |
| `cln_get_meta_blk` | section 3.8 | meta block |
| `cln_get_initial_meta` | section 3.9 | meta block at the start |
| `cln_get_news_ex` | section 3.9 | news |
| `cln_buy_entitlement` | name only | buys an entitlement, for example premium time |
| `cln_buy_entitlement_and_get_reward_for_day` | name only | buys an entitlement and claims a day reward |
| `cln_upd_entitlements_full` | name only | refreshes the entitlements |
| `cln_buy_personal_offer` | section 4.7 | buys a personal offer |
| `cln_exchange_warbonds` | section 4.7 | warbond shop |
| `cln_convert_exp` | name only | converts research points |

### 7.3 Vehicles, research and weapons

| Action | Arguments | Purpose |
|---|---|---|
| `cln_buy_aircraft` | `name`, `cost`, `costGold` | buys a vehicle of any class |
| `cln_buy_not_researched_clans_unit` | `unit`, `cost`, `costGold` | buys a squadron vehicle before its research ends |
| `cln_buy_spare_aircrafts` | `aircraft`, `count`, `cost`, `costGold` | buys backup vehicles |
| `cln_buy_weapon` | `aircraft`, `weapon`, `count`, `cost`, `costGold` | buys a weapon |
| `cln_buy_modification` | `aircraft`, `modification`, `open` (bool), `count`, `cost`, `costGold` | buys a modification |
| `cln_buy_all_modification` | `unit`, `forceOpen` (bool), `cost`, `costGold` | buys all modifications of a vehicle |
| `cln_enable_modifications` | name only | turns modifications on or off |
| `cln_prepare_aircraft` | `name`, `cost`, `costGold` | repairs one vehicle |
| `cln_repair_all`, `cln_repair_all_in_slots` | name only | repairs many vehicles |
| `cln_set_researchable`, `cln_reset_researchable` | name only | sets or clears the current research |
| `cln_set_research_clan_unit` | `unit`, optional `auto` (bool, spends the stored points) | sets the squadron vehicle research |
| `cln_flush_clan_exp_to_unit` | none | puts the stored squadron points into the current research |
| `cln_move_exp_to_unit` | `unit` | moves excess research points to a vehicle |
| `cln_move_exp_to_module` | `unit`, `mod` | moves excess research points to a modification |
| `cln_set_dest_rp_unit_type` | `country` (string), `srcType` (int), `destType` (int) | sends research points of tanks to another class, for example helicopters |
| `cln_set_unit_selected_mrank` | `unit`, `addMrank` (int) | selects the added battle rating rank |
| `cln_save_weapon_presets` | one block with the vehicle id. It holds one block for each preset id. An empty preset block removes the preset. | custom weapon presets |
| `cln_save_units_extra_data` | name only | extra data of vehicles |
| `cln_save_attachables`, `cln_save_decals` | section 4.7 | mounted decorations |
| `cln_buy_resource` | section 4.7 | buys a skin, decal or decoration |

### 7.4 Crew

| Action | Arguments | Purpose |
|---|---|---|
| `cln_buy_slot` | name only | buys a crew slot |
| `cln_unlock_crew` | `crew` (int), `gold` (bool), `cost`, `costGold` | unlocks a locked crew |
| `cln_train_aircraft` | name only | trains one crew for a vehicle |
| `cln_bulk_train_aircraft` | block `batchTrainCrew` with one block `trainCrew` for each pair: `crewId`, `unitName` | trains many crews |
| `cln_upgrade_crew` | name only | raises crew skills |
| `cln_specialize_crew` | name only | crew specialization |
| `cln_purchase_skill_points` | name only | buys crew points |

### 7.5 Items and inventory

| Action | Arguments | Purpose |
|---|---|---|
| `cln_buy_item` | `name`, `count`, `cost`, `costGold` | buys an item |
| `cln_buy_trophy` | section 4.7 | buys a trophy box |
| `cln_get_items_count_for_limit` | section 3.9 | counts for shop limits |
| `cln_set_current_booster` | `name` (item uid) | starts a booster |
| `cln_set_current_wager` | `name` (item uid), `wager` (int) | starts a wager |
| `cln_set_current_personal_discount` | `name` (item uid) | starts a discount |
| `cln_apply_spare_item` | `uid`, `unit`, `useItemsCount` (int) | uses universal backups on a vehicle |
| `cln_upgrade_modification_item` | `uid`, `unit`, `mod` | upgrades a modification with an item |
| `cln_activate_mod_overdrive_item` | `uid` | starts an overdrive item |
| `cln_recycle_items` | block `items` with `item` blocks: `itemId` (string), `count` (int, only for items that stack) | recycles items |
| `cln_consume_inventory_item` | section 4.7 | uses an inventory item |
| `cln_multi_consume_inventory_item_json` | text body: block `items` with `item` blocks (the item uid and `quantity`) | uses many inventory items |
| `cln_inventory_purchase_item` | section 4.7 | buys an inventory item |
| `cln_inventory_exchange_items` | JSON body: `outputitemdefid`, `quantity`, `materials`, optional `permission`. See section 4.7. | crafts or exchanges items |
| `cln_get_ugc_items_info` | section 3.9 | `BAD_ACTION` on production |
| `ano_get_wishlist_json` | section 3.3 | public wishlist |
| `cln_add_to_wish_list` | `type` (`unit`), `unit`, `comment` | adds to the wishlist |
| `cln_remove_from_wish_list` | `type` (`unit`), `unit` | removes from the wishlist |
| `cln_set_wishlist_visibility` | name only | who can see the wishlist |

### 7.6 Unlocks and battle tasks

| Action | Arguments | Purpose |
|---|---|---|
| `cln_buy_unlock` | section 4.7 | buys an unlock |
| `cln_manual_reward_unlock` | section 4.7 | opens an unlock by hand |
| `cln_require_unlock` | section 4.7 | asks for an unlock |
| `cln_reward_specific_battle_task` | section 4.7 | claims a battle task reward |
| `cln_reroll_battle_task` | `unlockName` | changes one battle task |
| `cln_reroll_all_battle_tasks_for_meta` | `unlockName`, `metaTypeName` | changes the special tasks |
| `cln_management_personal_unlocks` | section 4.7 | accepts or declines a battle task |
| `cln_userstat_grant_rewards` | section 4.7. The scripts send the JSON body `{unlock, stage}` and the block argument `appid` (int). | claims a challenge reward |

### 7.7 Squadrons

| Action | Arguments | Purpose |
|---|---|---|
| `cln_clan_get` | section 3.4 | squadron and roster |
| `cln_clan_find_by_prefix` | section 3.5 | squadron search |
| `cln_clan_get_leaderboard` | section 3.6 | squadron leaderboard |
| `cln_clans_list_get_short_info` | block `body` with one string `clanId` for each squadron | short data of many squadrons |
| `cln_clan_get_log` | section 3.9. For another squadron the client sends `events` = `create;info`. | squadron log |
| `cln_clan_create` | `name`, `tag`, `slogan`, `region`, `type`, and `desc` and `announcement` if the type permits them | creates a squadron |
| `cln_clan_change_info` | `version` (2), and each changed field: `name`, `tag`, `desc`, `slogan`, `announcement`, `region`. The link of these fields to this action is [inferred]. | edits a squadron |
| `cln_clan_upgrade` | `type`, `tag`, `desc`, `announcement`. The native call adds the squadron id. | changes the squadron type |
| `cln_clan_members_upgrade` | none. The native call adds the squadron id. | raises the member limit |
| `cln_clan_set_membership_requirements` | `_id`, block `membership_req`, optional `autoaccept` (bool) | join rules |
| `cln_clan_membership_request` | name only | asks to join |
| `ano_clan_accept_membership_request`, `ano_clan_reject_membership_request` | name only | answers a join request |
| `ano_clan_change_member_role` | name only | role of a member |
| `ano_clan_dismiss_member` | name only | removes a member |
| `ano_clan_edit_blacklist` | name only | squadron blacklist |
| `cln_clan_leave` | name only | leaves the squadron |
| `cln_clan_disband` | name only | ends the squadron |
| `cln_clan_sync_profile_and_clan` | name only | aligns the profile with the squadron |
| `cln_set_clan_best_rewards` | JSON text body `{clanId, bestRewards}` | rewards shown on the squadron page |

### 7.8 Contacts

These actions carry a JSON body. The scripts send them through the contacts
client, not through the block request of section 4.1. [source]

| Action | Arguments | Purpose |
|---|---|---|
| `cln_cs_login` | `game`, optional `operatorName` and `publisher`; headers `token`, `appid` | login to the contacts service |
| `cln_find_users_by_nick_prefix_json` | section 3.11. A second script sends `maxCount`, `ignoreCase` and `specificAppId`. | player search |
| `cln_change_single_contact_json` | `{friend: {add: [uid]}}` or `{friend: {remove: [uid]}}` | changes the friend list |
| `cln_request_for_contact`, `cln_cancel_request_for_contact` | `apprUid`, `groupName` | sends or cancels a friend request |
| `cln_approve_request_for_contact`, `cln_reject_request_for_contact`, `cln_break_approval_contact` | `requestorUid`, `groupName` | answers a friend request, or ends the approval |
| `cln_blacklist_request_for_contact`, `cln_remove_from_blacklist_for_contact` | `requestorUid`, `groupName` | blocks or unblocks a player |
| `cln_get_allowed_to_be_added_to_contacts` | none | reads the option "allow add to contacts" |
| `cln_set_allowed_to_be_added_to_contacts` | `ata` (bool) | sets that option |

### 7.9 Leaderboards and tournaments

| Action | Arguments | Purpose |
|---|---|---|
| `cln_get_leaderboard` | section 3.9 | player leaderboard |
| `cln_get_events_leaderboard` | section 3.9 | event leaderboard |
| `cln_get_leaderboard_json` | JSON: `gameMode`, `table`, `start`, `count`, `category`, `platformFilter`, `valueType`, `resolveNick`; header `appId` | custom leaderboard, for example World War |
| `ano_get_leaderboard_json` | the same, with the header `userId` | the row of one user or squadron |
| `cln_leaderboard_team_get` | `table`, `index` (contacts client) | team leaderboard |
| `cln_subscribe_tournament` | `eventName` | joins a tournament |

### 7.10 World War

The scripts send the army orders through a World War request function. The
native code can add more fields, for example the operation id. [inferred]

| Action | Arguments | Purpose |
|---|---|---|
| `cln_ww_global_status` | none | state of all operations and maps |
| `cln_ww_global_status_short` | optional `clanId`, `operationId` | short state |
| `cln_ww_queue_status` | none | state of the operation queue |
| `cln_ww_get_operation` | section 3.9 | one operation |
| `cln_ww_get_logs` | section 3.9 | operation log |
| `cln_ww_autoselect_operation` | `country`, `clusters`, optional `squadMembers` (uids with `;`) | finds an operation |
| `cln_clan_register_ww_army_group` | `mapName`, `country`, `clusters` | puts the squadron in the operation queue |
| `cln_clan_unregister_ww_army_group` | `mapName` | removes it from the queue |
| `cln_ww_move_army_to` | army: `moveType`, `army`, `targetCellIdx`, optional `targetAirfieldIdx`, `appendToPath`, `targetName`. Aircraft from an airfield: `targetCellIdx`, `airfield`, `side`, `country`, `armyGroupIdx`, `unitName<i>`, `unitCount<i>`, `unitWeapon<i>`, optional `targetName`. | moves an army |
| `cln_ww_move_armies_to` | `army<i>`, `targetCellIdx<i>`, optional `appendToPath`, `targetName` | moves many armies |
| `cln_ww_stop_armies`, `cln_ww_entrench_armies` | `army<i>` | stops or entrenches armies |
| `cln_ww_emplace_reinforcement` | `cellIdx` (int), `name` | places a reinforcement |
| `cln_ww_artillery_strike` | `army`, `point` (`x,y`), `radius` (string), `forcedTargetArmyName` | artillery fire |
| `cln_ww_load_transport` | `transportName`, `armyName` | loads an army |
| `cln_ww_unload_transport` | `transportName`, `armyName`, `cellIdx` (int) | unloads an army |

### 7.11 Telemetry, common, operator and developer actions

| Action | Arguments | Purpose |
|---|---|---|
| `cln_bq_put_batch_json` | JSON list of events; headers `appid`, `token` | sends client statistics |
| `noa_bigquery_client_noauth` | the same, with an empty token | the same before the login |
| `cln_crash`, `noa_crash`, `noa_crash_nologin` | name only | crash reports |
| `cmn_get_config_bin` | `configname`, for example `ww_rewards` | reads a server configuration |
| `cmn_get_bin` | name only | reads common data |
| `adm_banuser`, `adm_clan_disband`, `adm_presence_check_in` | name only | operator actions |
| `dev_hack` | `what` (`addItem`), `item`, `howmuch` (int) | developer command in the debug scripts |

### 7.12 Service actions without a prefix

The scripts also name actions of the services behind the proxies:

* userstat: `GetStats`, `GetUnlocks`, `GetUserStatDescList`, `GetTablesInfo`
  (section 3.10)
* contacts: `GetContacts` with `groups`, sent as a JSON-RPC call

### 7.13 Names that the 2.63 client does not hold

These names are in older client binaries (2.61 or before) and not in the 2.63
binary or scripts. The server can still answer them. [source]

* `cln_buy_all_weapons`
* `cln_get_events_winners` (section 3.9)
* `cln_get_userstat` (`BAD_ACTION`, section 3.9)
* `cln_mail_subscription`
* `cmn_change_nick_ex`
