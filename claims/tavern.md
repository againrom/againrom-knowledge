# TAVERN — mercenary hire

Claims about the inn's hiring hall. The inn is a town building, not a file
format. Its other half, the mission-giver (`InnMission` / `InnNPC`, EXP-0060),
is covered by `REG-SCN-064`; the two halves share the view and the record and
nothing else. Format of this file: [registry.md](registry.md).

## Terms

The terms follow the engine's own indexing.

- A type is the 1-based subscript that `byte [unit + 0x15b]` (client) and
  `byte [unit + 0x14c]` (server) carry. It is also the `[npc<t>]` section number
  in `scenario.res::npc.reg` and the index into `[General] MercenaryCount`.
  There are fifteen types.
- A pool is how many units of one type exist.
- A shelf is what a given mission offers.

## Types, shelf, hire, price and level

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MERC-TYPE-001 | A mercenary is a `CUnit` carrying a 1..15 type id, and the type is the index everything else is keyed by. | High | ● active (amended) | [EXP-0062](../experiments/EXP-0062-mercenaries/) |
| MERC-SHELF-002 | The tavern offers `[Mission<n>] Mercenaries` ∩ a permanent unlock list ∩ a non-empty pool: three sets under three separate keys. | High / Medium / Unknown | ● active (partially retracted) | [EXP-0062](../experiments/EXP-0062-mercenaries/) |
| MERC-HIRE-003 | A hire is one flag per type, and it takes the whole squad of that type, not one man. | High | ● active | [EXP-0062](../experiments/EXP-0062-mercenaries/) |
| MERC-PRICE-004 | `cost(type, mission) = (PriceA + n · PriceB) × unitPrice(mission)`, and `PriceA`/`PriceB` are the `npc.reg` fields whose use `SHOP-NPC-012` left Unknown. | High / Medium | ● active (amended) | [EXP-0062](../experiments/EXP-0062-mercenaries/) |
| MERC-LEVEL-005 | A mercenary's level is a step function of the mission number alone, and it selects a different `Data.bin` template rather than scaling one. | High | ● active | [EXP-0062](../experiments/EXP-0062-mercenaries/) |
| MERC-CMD-007 | The tavern is a simulation class the image names, `Tavern`, driven by command `0x37` (rebuild the roster) and command `0x38` (spawn and pay for the hire). | High / Unknown | ● active (amended) | [EXP-0062](../experiments/EXP-0062-mercenaries/) |

### MERC-TYPE-001

- `R0746` builds the inn's list from the campaign document's
  `CMapPtrToPtr` (`[campaignScreen+0xd0] + 0x9bc`, size `+0x9c0`, count
  `+0x9c4`). It admits a value iff `CObject::IsKindOf` returns true for the
  `CRuntimeClass` at `L00620`, whose fields decode as name `L10118` =
  `"CUnit"`, object size `0x1b0`, schema `0xffff`, no `CreateObject`.
- The type id is `byte [unit + 0x15b]`. Three routines use it as a subscript:
  `word [record+0x60 + (t−1)·2]` at `L07506`, the same at `L07507`, and
  `dword [record+0x88 + (t−1)·4]` at `L07508`.
- On the server the same id is `byte [obj + 0x14c]`, written at `L09214` from
  the spawn loop's own counter.
- Fifteen is the loop bound of the roster builder `R1555`: `t = 1..2`
  builds `Unit` objects from the literals `"Catapult"` and `"Ballista"`
  (`L10119`, `L10120`), and `t = 3..15` builds `Human` objects from
  `"NPC%02d_%d"`. It matches the 15 elements `[General] MercenaryCount` ships.
- The inn draws each type with `graphics\interface\inn\Unit%d\sprites.16a` keyed
  by the same byte (`L10121`).

**Confidence.** High. The class is read off its own `CRuntimeClass` record, and
the three subscript computations are named instructions on the repaired table.
`refto:L00620` returns 13 hits in 12 owners, 0 in orphan or undisassembled code.

**Amended.** `TAVERN-TALKPIC-016` (EXP-0400) corrects this claim's attribution
of `L10122`: that address is the talk loop's non-Hero branch.

### MERC-SHELF-002

- `R1412`, the inn view's `vt+0x80`, walks `Mercenaries`
  (`campaignScreen+0x5e4`/`+0x5e8` = `record+0x9c`/`+0xa0`). It is the only
  reader of `Mercenaries` on an image-wide `EnumRefs disp:`. It keeps an element
  only if `R1606` finds it in the array at `record+0xac`
  (`m_pData +0xb0`, `m_nSize +0xb4`). `R0746` then drops any type whose
  pool is 0.
- Only `R1797`, an append, fills the `+0xac` list. Its two callers are
  vtable slot 0 of the two mission-record classes: `R1798` (main record,
  vptr `L10123`) and `R1799` (sub-mission record, vptr `L07494`).
  Each drains its own record's `[Mission<n>] EnableMercenary` (`record+0x30`,
  `REG-SCN-059`'s destination) into the main record's list, then
  `SetSize(0,−1)`s it. An unlock is consumed once and never cleared.
- The chooser `R1669` has exactly one caller, `L10124`, inside the
  mission-end arm of `R0701`. It picks the record whose mission number
  equals `record+0x118`, the accepted mission. `EnableMercenary` is therefore a
  completion reward.
- Corpus, all three roots (`evidence/offers.csv`): 13 values over 5 sections.
  `[Mission10]` unlocks nine types; side missions 41, 71, 111 and 121 unlock one
  each.
- Four types are named by a `Mercenaries` key before they are unlocked: type 10
  named at `Mission40` and unlocked by side mission 41, type 8 at 70 / 71, type
  1 at 10 (and 20, and 110) / 111, type 5 at 120 / 121.
- Being named is not being shown: `R1412` applies the filter before it
  builds the list, so the tavern draws nothing for a type not yet unlocked. On
  the main-mission ladder in ascending order, the first shelf that can show each
  of the four is 50, 80, 120, 130 respectively (`evidence/checks.txt` C8, all
  three roots). A consumer keeps "named by this mission" and "hireable in this
  mission's town" apart.

**Confidence.** High for the three sets: every step is a named instruction.
`callto:R1797` returns 2 hits and `callto:R1669` 1, both on the repaired table
with `.rdata` slots included. Both writers are reachable only through a vtable,
so an `imm:`-shaped sweep would report zero callers for each. Medium that no
fourth set narrows the shelf: the reader enumeration is `disp:` over the array
object and its data and size fields, image-wide, with 0 orphan hits, but it
cannot see a pointer laundered out of the record. Unknown when within a chapter
a side mission's unlock starts to bite.

**Unknown.** The first-shelf figures walk the main-mission ladder in ascending
order, a reading of the data and not of a routine. A side mission completed
during its own chapter's town visit would apply its `EnableMercenary` at
`L10124` with the record still on that chapter. Whether the record advances at
that point turns on `R1414`, which `REG-SCN-065` describes as deleting
the finished sub-mission and `SHOP-TOWN-022` glosses as advancing the main
mission. One measurement narrows this without settling it. The other mission-end
arm, `L10125`'s `R1414` + `R0785`, is dead: its guard reads
`[L10126]`, a global with 2 references image-wide, both reads, both in
`R0701`, and no writer. Its static value is 10 against a
signed less-or-equal-to-10 test, which therefore always jumps. Every mission end takes
`R1411` at `L07487`. This leaves `SHOP-TOWN-022`'s reading of the
reachable site at `L09711` untouched.

**Amended.** The clause "Four types appear on a shelf one main mission before
the side mission that unlocks them, so the intersection is observable in play"
is retracted ([`retracted.md`](retracted.md), EXP-0062). The first missions at
which the four can appear are 50 / 80 / 120 / 130, not 40 / 70 / 10 / 120.
TAVERN-UNLOCK-043 settles the former within-chapter Unknown for the read
ordinary side-completion branch: the existing chapter can show the newly
unlocked type. The forward-main-ladder figures are not earliest possible
chapters; native timing and alternate branches remain open.

### MERC-HIRE-003

- `R1442` (hire) and `R1443` (dismiss) are mirror routines over
  `dword [record+0x88 + (t−1)·4]`. Each is gated on `R1606` and has
  exactly one caller (`R1441`, `R1440`).
- The flag's only other writers are the record reset `R0757`
  (zero-fill 15) and `R1605` (zero-fill 15, `MERC-DEATH-006`).
- Nothing is committed inside the inn. Leaving it runs `R0786`, which
  calls `R1653`. That routine culls every non-hero `CUnit` from the
  document map and sends command `0x38` carrying `R1654`'s vector
  `out[i] = working[i] × hired[i]` (a 16-bit multiply by the word at `hired + i·4`, at
  `L10127`): the entire surviving pool of each hired type.
- The server's `R1142` then runs `for (i = 1; i <= n; i++)`, creating one
  object per head.
- The client's affordability gate is `R1556`. `record+0x138` is the local
  player's money (`[[view+0x68]+0x9b4]+0x0c`) minus the price of every type
  already hired, and `R1441` refuses a hire whose price exceeds it. The
  check is local only. The money moves once, on the server, by
  `R0449(−Tavern+0x9c, 0)` at `L04977`.

**Confidence.** High. Both flag routines, the vector's `IMUL`, the spawn loop's
bound and the single debit are read at instruction level. `callto:` was run on
all five routines, `.rdata` slots included.

### MERC-PRICE-004

- Server (`R1142`, `L07464`…`L10128`): `PriceA` =
  `R1800(R1285(L02112, t))` = `[npc + 0x18]` and `PriceB` =
  `R1801(…)` = `[npc + 0x1c]`, the two fields `R0499` writes
  (`SHOP-NPC-012`). `n` is the hired count for that type, and the third factor
  is `R0589`.
- Client preview (`R1557`, `L10129`…`L10130`):
  `(byte[unit+0x155] · avail + byte[unit+0x156]) × (i16)[unit+0x158]`.
- The mapping between the two is witnessed on both sides of the wire, not
  inferred from the arithmetic. `R0059` emits `{type, PriceA, PriceB}` in
  that order under mask `0x40000000` (`L10131`, `L07833`, `L07834`), and
  `R0509` receives them into `{+0x15b, +0x156, +0x155}` (`L10132`,
  `L10133`, `L10134`). So `+0x156` is `PriceA` and `+0x155` is `PriceB`.
- `+0x158` is not sent: the client runs the ladder itself at `L03283`.
- `unitPrice` is a jump table at `L10135` on `mission/10 − 3`, arms
  `10 15 20 40 60 80 100 600 800 1000 6000 8000 10000`, everything outside
  `0..12` → 0. Its first argument, the type id, is pushed and read by no
  instruction, so the factor is per chapter and not per mercenary.
- Corpus, all three roots identical (`evidence/types.csv`,
  `evidence/costs.csv`): `PriceA` 28..80 and `PriceB` 0..15, present on exactly
  the 13 types whose pool is nonzero. The five pool-1 types all carry
  `PriceB = 0`, a flat price where the per-head term cannot bite.

**Confidence.** High for both formulas, read at instruction level, and for the
wire mapping, witnessed by the sender's and the receiver's own field order.
`callto:R1800` and `callto:R1801` return 2 hits each on the repaired table,
and the `refto:L00620`-style orphan check is clean. Medium that this is the only
price path: `R0589` short-circuits to a flat 450 when
`[L03937] == 2`.

**Unknown.** Which mode writes 2 to `[L03937]`. The global has 5 writers,
all in the `L09260` app/menu family, and none was read.

**Amended.** `TAVERN-089` answers the Unknown: the global has nine direct stores, not 5, and each writes 1 or 0. No store of 2 was found, so the flat 450 has no known selector (Medium).

### MERC-LEVEL-005

- `R1802(mission)` computes `k = mission/10 − 1`, rejects `k > 14`,
  indexes the 15-byte arm table at `L10136`
  (`00 00 00 00 00 01 01 01 01 02 02 02 03 03 03`) and jumps through `L10137`
  to four arms returning 1, 2, 3, 4.
- Missions 10–50 give level 1, 60–90 level 2, 100–120 level 3 and 130–150
  level 4.
- Both consumers build a class name from it: `R1142` at
  `L10138`/`L10139` and `R0645` at `L10140`. Each formats
  `"NPC%02d_%d"` (`L10141` / `L10142`) and hands it to `R0497`
  (`new Human(0x1e8)`).
- Types 1 and 2 take no level: they are `Unit(0x198)` objects named by the
  literals `"Catapult"` / `"Ballista"`.
- A level is therefore a different character record, not a levelled-up one.
- Census over `world.res:data/data.bin`, all three roots: all 33 reachable
  `NPC<t>_<lvl>` names exist, and so do the 19 unreachable ones plus `Catapult`
  and `Ballista`, 60/60. The reading requires this, because `R1555`
  builds every one of the fifteen types unconditionally at whatever level the
  town is at.

**Confidence.** High. The ladder is transcribed from its own arm table and jump
table, and both consumers' `sprintf` sites are named. The `Data.bin` census is a
whole-string count over the length-prefixed names on 3/3 roots, and the reading
predicted it before the file was opened.

### MERC-CMD-007

- `Tavern` is `L10143`-vtabled, `0xa0` bytes, `: Building : Token`, in the
  `.data` `CRuntimeClass` table (`EXP-0057/evidence/runtime-classes.csv`). The
  single-player instance is the static `L08104`, the counterpart of
  `SHOP-ENTRY-003`'s `L09667`.
- Command `0x37` (`R0645`, opcode written at `L09231`, payload
  `dword cmd+0x0a` = `R1802(mission)`) reaches
  `R1555(player, level)`. That routine destroys the previous roster,
  refunds `Tavern+0x9c` in full, and rebuilds one object for every type 1..15 at
  that level.
- Command `0x38` (`R1653`, `L09233`; `word cmd+0x0e` = the mission
  number, `dword cmd+0x0a` = element count, payload from `L10144`'s `memcpy`)
  reaches `R1142(player, vector)`. That routine reads element 0 as the
  mission, `RemoveAt(0,1)`, spawns `n` of each remaining type and debits the
  accumulated cost once.
- Both arms sit in `R0061` at `L08101` / `L08145`, and both call the
  static instance.

**Confidence.** High. Both senders' opcode stores and payload writes, and both
dispatcher arms, are read at instruction level, and the payload layouts match
field for field between sender and handler. Unknown for a map-placed `Tavern`.

**Amended.** `TAVERN-048` narrows the Unknown about a map-placed `Tavern` to the exact-base scan of the static and the callers it names (Medium); it is not closed.

**Unknown.** Whether a map-placed `Tavern` is reachable in play. Only the static
instance was followed, and no analogue of `SHOP-ENTRY-016`'s `server+0x14c` test
was looked for on this class.

## The pool across missions

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MERC-DEATH-006 | At every mission end a hired type's pool becomes its live tally, an idle type regains one head up to `MercenaryCount`, and every hire flag is cleared. | High | ● active (amended) | [EXP-0062](../experiments/EXP-0062-mercenaries/), [EXP-0836](../experiments/EXP-0836-hire-bit/) |
| MERC-POOL-011 | The shelf filter and the inn's price preview read one location, the working-pool `CWordArray` at campaign-record `+0x5c`; the server's own `n` is a different storage. | High / Unknown | ● active (amended) | [EXP-0395](../experiments/EXP-0395-mercenary-pool-persistence/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| MERC-POOL-012 | Nothing inside the tavern writes the pool; its four element writers and three storage routines are reached only from record construction, new-campaign reset, mission end, LOAD and record destruction. | High / Medium | ● active | [EXP-0395](../experiments/EXP-0395-mercenary-pool-persistence/) |

### MERC-DEATH-006

- Death and recovery are an explicit restore, not an absent write, and they are
  two different mechanisms.
- At the end of every mission `R0701` calls `R0809` (`L07290`),
  whose first act is `record->R1374()` (`L10145`; `callto:R1374` = 1
  hit).
- `R1374` collects eligible local units through `R1373`
  (owner `[unit+0x14] == doc+0x9b4`, corpse stage `byte[unit+0x15a] == 0`) and
  tallies them per type into a 15-element scratch array (`L10146`…`L10147`).
- It then merges per type (`L10148`…`L10149`):
  - a hired type gets `working[t] = the live tally`, so every man that died is
    gone from the pool for good;
  - a type not hired gets `working[t] += 1`, and only while
    `working[t] < MercenaryCount[t]` (an unsigned 16-bit compare with `word[record+0x74 + i]` that skips the increment when not below).
- Then `R1605` zeroes all fifteen hire flags (`L10150`, its only
  caller), so no hire survives a mission.
- The tally runs before `R0809`'s own cull. The cull keeps only `CUnit`s
  with `+0x18c & 1` (player character; `PARTY-FLAG-003`, `PARTY-CULL-004`),
  `(i16)[+0xfc] > −10` and the player's owner id, and drops every mercenary from
  the map.
- A consumer must implement the consequence: a squad wiped on a mission takes as
  many further missions to rebuild as it lost men, and only while it is left at
  home.

**Confidence.** High. The merge is six instructions on one branch. Both in-play
writers of the pool's elements are enumerated, this routine and the record
reset, and the cap is a read of the pristine `MercenaryCount` array. `callto:`
on both routines returns 1 hit each, `.rdata` slots included.

**Amended.** EXP-0077 corrected the cull's gloss of `+0x18c & 1` from hero to
player character (`PARTY-FLAG-003`, `PARTY-CULL-004`;
[`retracted.md`](retracted.md)). `MERC-POOL-012` (EXP-0395) narrows the writer
enumeration: it is complete for the in-play paths and not for the document path.
The campaign reader `R0434` writes the same elements directly at
`L08025` and resizes the array at `L08024`, so "both writers" is not the
whole writer population of the storage ([`retracted.md`](retracted.md)). The
merge, its arms, its cap and the flag clearing are unaffected.

**Amended.** ROM1 EN and RU. The live tally means the second list of `R1373` filtered by type. A stage-zero siege hire on the fresh class path contributes zero even before LOAD (`PARTY-106`).

### MERC-POOL-011

- `MERC-SHELF-002`'s collector `R0746` and `MERC-PRICE-004`'s client
  preview `R1557` each reach the campaign object through
  the call to `R0347` and its `vt+0x7c`. Each then subscripts the same `m_pData`
  at `campaignObject+0x5a8` = `record+0x60` by `type − 1`:
  - `L10151` loads the 32-bit pointer at offset 0x5a8, then
    `L07507` compares the 16-bit element at index `type − 1` with zero and branches on unsigned below-or-equal, which drops a
    type whose unsigned word is zero;
  - `L10152` loads the 32-bit pointer at offset 0x5a8, then
    `L07506` reads the 16-bit element at index `type − 1` and
    `L10153` stores it as a 32-bit value into the local slot, storing exactly the value
    that `L10154` (a 32-bit multiply by that slot) multiplies by `PriceB`.
- `MERC-PRICE-004`'s client `n` is therefore the working pool. `R1557`
  also reads the pristine array's `m_pData` at `+0x5bc` (`L10155`, `L10156`)
  into a second out-parameter: the inn holds both the current and the full
  headcount and prices on the first.
- Image-wide census over the campaign-object-relative form of all three record
  collections: `disp:5a4` 0 hits; `disp:5a8` exactly two, both reads, the two
  above; `disp:5ac` 0; `disp:5b8` 0; `disp:5bc` 1 read; `disp:5c0` 0. The
  bare-immediate form of all six is 0 instructions. The 739 `imm:` hits over the
  same six are code-region-shaped constants and code-region-shaped string
  addresses that the prefix-matching mode returns, inspected as such.
- The server's price operand is a different storage. `R1142` runs
  `L08142` calls `R0130` (`ElementAt` on its argument array),
  `L10157` loads the 16-bit element, and `L10158` multiplies it by the 32-bit local at frame offset -0x24:
  a stack `CWordArray` built from command `0x38`'s payload, whose elements are
  `working[i] × hired[i]` (`MERC-HIRE-003`). For a hired type the two agree
  numerically and are two locations.
- Width: `PARTY-MERC-007` carries the pool across a mission boundary as "fifteen
  integers" and `SAV-629` quotes it as a "fifteen-integer mercenary pool-count".
  It is fifteen u16 words at `+0x60`; the fifteen dwords at `+0x88` beside it
  are the hire flags. Both rows cite `MERC-DEATH-006`'s merge, so both mean this
  array; only the word width is corrected, and neither row's finding changes.
- Evidence files: `evidence/enum-abs-release.txt`,
  `evidence/d-pool-release.txt`, `evidence/corpus-searches.txt`. Also cites
  `REG-SCN-064`.

**Confidence.** High. A closed census, not plausibility, excludes two separate
storages for the two readers: the two `disp:5a8` hits are the image's only two,
and neither offset has any immediate form at all. It also excludes the server
reading the client's location: `L08142` is `ElementAt` on a stack array, not a
campaign-object displacement.

**Unknown.** `MERC-PRICE-004`'s flat-450 mode, which this claim does not touch.

**Amended.** ROM1 RU and EN, High for the listed instructions. In the paint path the two unsigned words become dwords. The product at L10130 stays a dword through formatting. The two formats at L04526 and L02664 distinguish the output order.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `R2379` | Format outputs one and two of R1557 as current/full, then output three as price. | call L27637 |

### MERC-POOL-012

- `R1442` (hire) and `R1443` (dismiss) were read whole. Each is
  under thirty instructions, is gated on `R1606`, and touches exactly one
  location: the 32-bit store of 1 at `L10159` and the 32-bit store of 0 at `L10160`, both to the address `[object+0x88] + (t−1)·4`.
  Neither references `+0x5c`, `+0x60` or `+0x64`, so a hire sets a flag and
  leaves the headcount alone until mission end.
- The four element writers:
  - the 16-bit element store at `L10161` in the record reset
    `R0757`, copying `working[i] = pristine[i]` over fifteen iterations
    (`L07504`…`L07505`) after `L07470` has read `[General] MercenaryCount`
    into the pristine array;
  - the 16-bit element stores at `L10162` and
    `L10163`, the hired and idle arms of the mission-end
    merge `R1374` (`MERC-DEATH-006`);
  - the indirect read call at `L08025` in the campaign reader `R0434`, a raw read of
    `2·count` bytes straight into `m_pData` (the byte count is pushed at `L10164`).
- The three storage routines:
  - the empty-array constructor `R1549` at `L09117`;
  - `SetSize` (`R1622`, which zero-fills a grown tail and frees and NULLs
    `m_pData` at size 0) at `L10165` with 15 and at `L08024` with the
    document's own count;
  - the teardown `L10166`, which the record destructor `R1803` calls
    on each pool object at `L10167` and `L10168`. That routine is a
    destructor by its own SEH frame, unwind-state stores, element-free loops and
    base-vptr stores. `L10166`'s own body was not read, so its effect on the
    storage is a role name from its call position.
- The events reaching those seven:
  - the constructor `R0677` has one call site, `L03281` (`SAV-600`);
  - the reset has three, `L09120`, `L08431` (`SESS-START-034`'s new-campaign
    arm) and `L03810`, whose own only caller is `R0701` at `L10169`;
    all three are new-campaign initialisation;
  - the merge is reached only from `L10145`, at mission end;
  - the reader is reached from `L08112` and `L08116`, the two campaign LOAD
    drivers (`SAV-CAMPTAIL-070`).
- `R1654`, which builds the wire vector on the way out of the inn, reads
  `[ESI + 0x60]` and `[ESI + 0x88]` and writes only its argument.
- Record-relative `+0x64` has exactly one object reference in the whole campaign
  family, the SAVE count read; the other eleven hits at that displacement inside
  `L07481..L07482` are `[ESP + 0x64]` stack locals. So neither tavern reader
  bounds-checks the subscript against `m_nSize`.
- Evidence files: `evidence/enum-rel-release.txt`, `evidence/range-release.txt`,
  `evidence/d-pool-release.txt`, `evidence/d-drivers-release.txt`,
  `evidence/d-reset-callers-release.txt`, `evidence/callers-release.txt`,
  `evidence/callers2-release.txt`. Also cites `MERC-HIRE-003` and `REG-SCN-067`.

**Confidence.** High for the four element writes, the three storage operations
and for hiring not debiting the pool. Both flag routines are short and were read
whole, so "no write" is a reading of the routine rather than an absence
argument; it excludes the live alternative that a hire debits immediately and
the mission-end merge only restores. Medium that there is no eighth writer. The
campaign-object-relative census is closed. The record-relative census was
crossed against all 35 record-base owners, whose 47 `+0x5c`/`+0x60`/`+0x64`
instructions split into 20 `[ESP + ...]` stack locals and 27 object references
read in place. Every one resolves to `[EDI+0xd0]` or `[EDI+0xec]`, a field
compared against the constant `0x445`, a halved dimension in a centring
computation, or an indirect call through a slot.

**Unknown.** A routine that receives the record pointer as a plain argument
while appearing in neither census; 1 093 bytes of `L07481..L07482` are
undisassembled.

## Roster cells, pictures, statistics and voice

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-MERCVOICE-008 | The fourteen mercenary bios ship on all three roots, but 16 of 21 mercenary voice parts are EN/RU-only; where the pre-release root carries voice, its byte size matches EN's, not RU's. | High / Medium | ● active (amended) | [EXP-0393](../experiments/EXP-0393-inn-text-closure/) |
| TAVERN-ORDER-015 | The mercenary cells follow the walk of the campaign document's actor map, not any persisted list. | High / Medium | ● active | [EXP-0400](../experiments/EXP-0400-tavern-roster-presentation/) |
| TAVERN-TALKPIC-016 | A talk-only cell draws the sheet of the object `R0741(InnNPC[j])` returns: `HeroMage`/`HeroFighter` when `+0x18c` bit 0 is set, else `Unit<+0x15b>`; the selected cell animates it. | High / Medium | ● active (amended) | [EXP-0400](../experiments/EXP-0400-tavern-roster-presentation/) |
| TAVERN-TALKSTATS-017 | Selecting a talk-only cell shows that object's statistics in the upper left panel only when its `+0x18c` bit `0x40` is clear, and a synthesised object is created with it set. | High / Medium | ● active (amended) | [EXP-0400](../experiments/EXP-0400-tavern-roster-presentation/) |

### TAVERN-MERCVOICE-008

- The fourteen bios, `text/inn/mercenary/npc*.txt`, ship on all three roots: 0
  asymmetric.
- Their voice does not: 16 of 21 `inn/mercenary/*.wav` parts are EN/RU-only.
- `npc09p3.wav` and `npc13p3.wav` ship on EN with no RU counterpart: a
  text/voice split inside the same bio, EN richer.
- A fourth, owner-supplied pre-release root carries none of the 21 mercenary
  voice parts except `npc04p1.wav`, `npc10p1.wav` and `npc35p1.wav`. For those
  three its byte size equals the EN file's exactly (190188/179332/630792 bytes
  respectively), while RU's own recording of the same three differs
  (174496/371180/634548).
- This is the hiring hall's own text/voice census, distinct from the
  mission-giver half this ledger excludes (`DLG-INNVOICE-030`).

**Confidence.** High for the presence plus byte-size figures: direct per-root
reads over a named, closed set of 21+14 paths
(`evidence/dialogue-presence.csv`). Medium for reading the three size matches as
unlocalized or reused audio: consistent with a byte-identical payload, but only
size was compared, not a payload hash, so exact identity is not established.

**Amended.** One of the fourteen text files, `npc35`, is the town gate line, and one
of the 21 voice parts, `npc35p1.wav`, is its voice; the other thirteen text files
are type bios (`TAVERN-BUTTON-020`, `TOWN-475`). The presence and size figures
stand.

### TAVERN-ORDER-015

- `R0746` visits the map's buckets from index 0 and each bucket's chain
  from its head (`L10170`..`L10171`). It keeps a `CUnit` whose type is in
  the unlock-filtered `Mercenaries` list and whose working pool is non-zero
  (`L10172`..`L10173`), and appends in walk order. The inn view copies the
  list unchanged (`L08031`..`L10174`).
- The bucket is `((key & 0xffff) >> 4) % size` (`L10175`..`L10176`), and the
  client inserts at the bucket head (`L10177`..`L10178`). Units with
  consecutive ids inside one 16-id block therefore come out newest first.
- `Mercenaries`, the unlock list and the pools decide membership only.
- Owner screenshot of the original EN tavern for a mission-130 SAV
  (`Mercenaries` `14,6,10,13,4,8,7,3,1,9,2,12,5`): the cells read
  `10 9 8 7 6 5 4 3 2 1 14 13 12` from position 0. That is descending type in
  two runs, the pattern of stock units created in type order with the id block
  boundary between types 10 and 12.
- The owner's statistics panels tie the three 420,000 cells (types 3, 4, 5) to
  `NPC04_4`, `NPC03_4`, `NPC05_4` field for field. Under the seat's
  left-to-right reading this puts types 5, 4, 3 at positions 5, 6, 7, as the
  rule predicts.
- Evidence files: `evidence/listing.txt`, `evidence/model-scores.txt`,
  `evidence/roster-grid.csv`, `evidence/mage-templates.csv`. Cites
  `MERC-SHELF-002`, `MERC-LEVEL-005`, `SAV-928` (the same walk, for membership),
  `MERC-CMD-007`, `SAV-918`, `SAV-926` (command `0x37` at tavern entry rebuilds
  types 1..15 in fixed type order, so the ordering ids are assigned after any
  load).

**Confidence.** High that the order is the actor-map walk. Rivals excluded on
the same 14 cells: `Mercenaries` key order matches 2, ascending type 2,
descending type 1 (`evidence/model-scores.txt`). Medium for the id-block split:
the stock units' ids were not derived from code, so where a split falls is
fitted to one screenshot, and the mage tie rests on the seat's reading of the
owner's click order.

### TAVERN-TALKPIC-016

- Loader `L10179`..`L10180`. When `+0x18c` bit 0 is set, bit 1 picks
  `HeroMage` over `HeroFighter`.
- The object is a live `CUnit` passing the npc section's `Flags` terms
  (`DLG-SPEAKER-023`) or, when none passes, the synthesised object with
  `+0x18c = 0x48` plus the token bits and `+0x15b` = the npc id (`L03489`,
  `L10181`).
- Paint advances a cell's frame `(frame+1) % frameCount` only while its position
  equals the selection and more than 125 ms have passed
  (`L10182`..`L10183`); other cells hold their frame.
- A sheet that does not ship aborts: the `.16a` constructor formats
  `"FATAL ERROR: can't load "` + path, shows it and calls `abort`
  (`L03528`..`L03529`, `R0754`).
- Over the 22 `InnNPC` elements per root (EN = RU):
  - npc22 draws `HeroMage`, npc23 and npc25 `HeroFighter` on either arm;
  - on the synthesised arm npc2, 30, 32, 41, 52, 62 and 64 draw their shipped
    `Unit<id>`;
  - npc90 (Mission40) and npc59 (Mission70) have no `Unit<id>` sheet. They are
    the only Human candidates a stock mercenary template of the stage's level
    passes on sex, class and face (`NPC10_1`, `NPC08_2`), paired with side
    missions 41 and 71, which unlock types 10 and 8.
- The mission-130 SAV's candidate npc25 draws
  `graphics\interface\inn\HeroFighter\sprites.16a`, a shared sheet, not a
  per-character one.
- `L10122` is this loader's non-Hero talk branch; this corrects
  `MERC-TYPE-001`'s attribution of that address.
- Evidence files: `evidence/listing.txt`, `evidence/talk-candidates.csv`,
  `evidence/inn-sheets.csv`. Also cites `REG-NPC-088`, `DLG-SPEAKER-022`,
  `MERC-CMD-007`, `SAV-926` and `MERC-LEVEL-005` (the level-1 type-10 stock unit
  `NPC10_1` at Mission40).

**Confidence.** High for the rule and for the Hero candidates' sheets. Rival
excluded: a sheet keyed by the `InnNPC` value alone, which would give npc25 the
unshipped `Unit25` and abort. Medium that npc90 and npc59 resolve to a live
stock mercenary: `Platoon`, `+0x15a` and the walk order were not evaluated, and
no running original was observed at those stages.

**Amended.** `TAVERN-101` evaluates `Platoon`, `+0x15a` and the stock order for npc90 and npc59: `NPC10_1` and `NPC08_2` pass. That no earlier unit also matches stays Medium.

### TAVERN-TALKSTATS-017

- `R1804` passes `view+0xec[sel − view+0xc8]` to `R0892`. That
  routine blits `LeftStats.bmp` and `LeftPicture.bmp`, and calls the shared
  character/unit panel `R0877` with rect `(12,0)-(172,238)` only when
  `+0x18c & 0x40` is clear (`L10184`..`L10185`).
- Below the panel it draws the object's composed figure through a temporary
  `allods%d.$$$` file when `+0x18c & 0x11` is set (`L10186`..`L10187`), else
  its `graphics\infowindow\<InfoPicture>.bmp` (`L10188`..`L10189`).
- The synthesiser stores `0x48` (`L03489`) and afterwards only ORs in token
  bits: `1` for `Hero`, `0x10` for `Human`, `4`, `2` and the hero-relative sex
  and class bits. None clears a bit.
- The client class setter keeps only bit `0x80` of the old value and sets `9`
  for heroes or `0x18` for human classes (`L10190`..`L07801`).
- A synthesised candidate therefore shows no statistics. Below the panel, one
  with `Hero` or `Human` shows its composed face figure. One with neither
  (`0x48 & 0x11 = 0`) takes the `infowindow` arm with the class name the object
  holds, and the synthesiser sets `+0x20` only under a `Picture` token.
- The one such shipped record is npc2 (Mission110, `Flags` `Platoon`), identical
  on both roots.
- For the mission-130 SAV the owner saw statistics for npc25's cell, so that
  cell holds a live actor passing `Hero,Face,!Female,!Mage`. When several pass,
  the first in the actor-map walk is taken. The owner identifies Brian.
- Evidence file: `evidence/listing.txt`. Cites `TEXT-UI-034`, `DLG-SPEAKER-022`,
  `HERO-APPEAR-053` (names the same two literals in `R0892`).

**Confidence.** High for the gate and the value at creation. Rival excluded:
statistics drawn from the npc record itself; no `npc.reg` field reaches
`R0877`, which takes the object. Medium that the synthesised object keeps
bit `0x40` for its lifetime. The nine immediate dword stores to `+0x18c` in the
linear listing are `0x48` (`L03489`), `0x29`/`0x2b` (`L02788`/`L07287`),
`0` (`L03487`, `L10191`) and four `0` stores (`L10192`, `L10193`,
`L10194`, `L10195`) set aside as another class's field: their routines zero
`+0x190` beside it, call an import on `this+0x3b0`, or pass the old value to an
import before zeroing it. Register stores such as the mask-with-0xf7 merge at
`L10196` (clears bit 3 only) were not all traced, nor other virtual slots or
pointers to the object. Medium also that no other path sets bit `0x40` on a live
actor.

**Unknown.** npc2's picture, and whether a live actor answers its `Platoon`
term.

**Amended.** By `TAVERN-066`: `Platoon` compares the npc id with the mercenary type, and a live type 2 unit
(`Ballista`) answers npc2 (Medium). `TAVERN-065` gives the position of the picture.

## Roster and button clicks

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-CLICK-019 | In the tavern a click on an occupied roster cell selects it and a double click hires or dismisses a mercenary or opens a talk dialogue; no routine read gives the candle, cauldron or tender a click test. | High / Medium | ● active (amended) | [EXP-0409](../experiments/EXP-0409-town-figures/) |
| TAVERN-BUTTON-020 | The three tavern buttons are rectangles that act on release over the pressed one: the upper hires or dismisses, the middle opens the bio or talk dialogue, the lower leaves for the town. | High | ● active (amended) | [EXP-0409](../experiments/EXP-0409-town-figures/) |
| TAVERN-FIGURE-021 | Without the tip popup, a press on the tavern's candle, cauldron or tender reaches the roster; only occupied-cell pixels select: none on the candle, 5456/15120 on the cauldron and 13680/38160 on the tender with 18 cells. | High / Medium | ● active | [EXP-0412](../experiments/EXP-0412-town-square/EXP-0412.md), `evidence/figure-presses.tsv`, `evidence/windows.tsv`, `evidence/d-tavern.txt`, `evidence/d-dispatch.txt`, `evidence/popup-presses.tsv`; extends TAVERN-CLICK-019, TOWN-467, TOWN-468 |
| TAVERN-LINES-022 | Read hire refusals request sound alone, and read training refusal branches post no message line. No Sleep action was found in the inspected room handlers, import callers or either shipped text corpus. | High / Medium | ● active | [EXP-0412](../experiments/EXP-0412-town-square/EXP-0412.md), `evidence/d-tavern.txt`, `evidence/d-school.txt`, `evidence/d-shop.txt`, `evidence/d-town.txt`, `evidence/poster-callers.tsv`, `evidence/api-summary.tsv`, `evidence/text-search.tsv`, `evidence/exe-ascii-search.tsv`, `evidence/code-anchors.tsv`; extends TAVERN-CLICK-019, TAVERN-BUTTON-020, MISSION-MSGPOST-058 |

### TAVERN-CLICK-019

- A click reaches the child that holds the point through the base dispatcher's
  children broadcast (`TOWN-139`, `TOWN-211`), and the view's own `+0x54`
  forwards to the same child (`TOWN-013`, `TOWN-014`). Of the three children
  (`TOWN-064`) the left panel's `+0x54` (`R1805`) returns 0, and the
  right-button slots `+0x60`, `+0x64` and `+0x68` are default stubs in all three
  (`evidence/refs.txt`, `evidence/d-tavern.txt`).
- Roster `+0x54`, `R1806`, runs the cell test `R1528`: `PtInRect` over the
  cell rectangles `i` below `view+0xc8` plus `view+0xf0`, so only occupied cells
  count, mercenary cells first (`TOWN-066`, `TOWN-467`, `TOWN-468`). A hit
  stores `i` at `view+0xb8`, refreshes the first button caption (`R0600`,
  `TOWN-391`), requests sound `+0xa8` (`R1807`) and returns 1. A miss returns
  0. The roster's left-up slot `+0x58` is a stub.
- Roster `+0x5c`, `R1437`, is the double-click slot (`TOWN-211`, `TOWN-406`).
  It runs `+0x54` first and returns 0 when that misses. On a hit, a selection
  below the mercenary count `view+0xc8` reads the type byte `unit+0x15b` and
  calls dismiss `R1440` when `[campaign+0x5d0][type-1]` is nonzero, hire
  `R1441` otherwise, then refreshes the caption. Hire is refused with sound
  `+0xa0` when the price exceeds the money left (`MERC-HIRE-003`). A selection
  at or above the count calls the talk routine `R0702`. Every hit returns 1.
- `R0702` formats `inn\NPC\npc%02dm%d` (literal `L07593`) from
  `InnNPC[idx]` and `InnMission[idx]` at `idx=sel-count`. When `InnMission[idx]`
  is 0 the second number is the live main mission. It opens the dialogue through
  `R0695`, queues a nonzero mission and requests sound `+0xb4` (`REG-118`,
  `REG-SCN-064`, `DLG-ZEROARM-029`). The text nodes are `main.res`
  `text/inn/npc/npc<NN>m<M>.txt`: 22 nodes and 17499 bytes on EN, 29 nodes and
  22758 bytes on RU (`evidence/node-families.tsv`, `evidence/nodes.tsv`).
- The candle (160,48)-(240,168), the cauldron (420,160)-(480,412) and the tender
  (240,152)-(420,364) are placed by painter addends (`TOWN-407`). No click slot
  read tests them. The candle overlaps no cell rectangle, the cauldron overlaps
  cells 11 and 17, and the tender overlaps cells 7 to 11 and 13 to 17. A click
  there reaches the cell test, which selects only an occupied cell
  (`evidence/rooms.tsv`). The tip popup that the tavern's enter builds at
  `L10197` over (0,0)-(312,200) while the tips option is on (`TOWN-015`)
  contains the candle whole and overlaps the tender; `evidence/rooms.tsv` has no
  popup row and the popup's controls were not read for mouse messages
  (`TOWN-207`).
- The hero figure in the right column is the shared character panel
  (`SHOP-FIGURE-041`, `TOWN-349`).

**Confidence.** High for the slot words, the cell test, the double-click routing
and the talk routine: each was read at instruction level, and both roots run one
program (`evidence/rom-program-digest.tsv`). Rival excluded: a hit test on the
candle, cauldron or tender inside the roster child, whose click slots are the
two above and stubs. Medium that no other routine acts on a click in the figure
rectangles: the tavern view's own message handler `R1808` (`vt+0x48`) and the
controls of the tip popup were not read for mouse messages. High that a double
click reaches `+0x5c`: the base dispatcher maps message `0x203` to it
(`TOWN-211`, `TOWN-406`), and the frame's window class requests it (`MENU-143`).

**Unknown.** The files bound to the sounds `+0x98` to `+0xb4`, the voice nodes of
the talk family, and what the tip popup's controls do with a left click.

**Amended.** `MENU-143` reads the window class style and the frame's `0x203`
arm; the double-click routing clause rises from Medium to High. `MENU-146`
states that the double click repeats the roster press before acting.
TAVERN-028 binds the sounds: `+0x98` `SFX\Add.wav`, `+0x9c` `SFX\NoAdd.wav`,
`+0xa0` `SFX\Town\Shop\nofit.wav`, `+0xa4` `SFX\Town\Inn\enter.wav`, `+0xa8`
`SFX\Town\Inn\Helper.wav`, `+0xac` `SFX\Town\Shop\Breath.wav`, `+0xb0`
`SFX\Out.wav` and `+0xb4` `SFX\Talk.wav`. TOWN-547 reads the tip popup's
controls: a press on its Close button requests `click01.wav`.

### TAVERN-BUTTON-020

- The buttons child (vtable `L08008`, rectangle (480,0)-(640,238), `TOWN-064`)
  has three rectangles that its initializer `R1809` stores at `+0x90`,
  `+0xa0` and `+0xb0`: index 0 (484,44)-(624,90), index 1 (484,91)-(624,137) and
  index 2 (484,138)-(624,184). They are the upper, middle and lower bands
  `TOWN-214` draws the buttons in (`evidence/d-capstone.txt`,
  `evidence/exe-anchors.tsv`). The hit test `R1810` runs `PtInRect` on them
  with the point relative to the parent origin and returns the first index or
  -1.
- Left down `+0x54`, `R1811`, stores the hit index at `+0xc0` (-1 on a miss),
  requests sound `parent+0xb0` for index 2 and returns 1 for any point. Double
  click `+0x5c`, `L10198`, repeats `+0x54`. The pointer slot `+0x4c`,
  `L10199`, only updates the highlight `+0xc4` (`L10200`) and returns 0.
- Left up `+0x58`, `R0703`, acts only when `+0xc0` is 0, 1 or 2 and the hit
  test at the release point returns the same index. It clears `+0xc0` and
  returns 1 on every path. The actions:
  - Index 0, upper: for a selection below the mercenary count it dismisses
    through `R1440` when `[campaign+0x5d0][type-1]` is nonzero and hires
    through `R1441` otherwise, then refreshes the caption. For a talk cell it
    does nothing.
  - Index 1, middle: for a selection at or above the count it calls `R0702`
    (`TAVERN-CLICK-019`). Otherwise it formats `inn\mercenary\npc%02d` (literal
    `L07592`) with the type byte `unit+0x15b`, opens it through `R0695` and
    requests sound `+0xb4`.
  - Index 2, lower: `L10201` sends `0x445` through the view's `vt+0x48` and
    posts `0x42e` to the window `[object+0x1c]`, which reopens the town view
    (`TOWN-477`).
- The captions are `main.txt` slot 258 or 259 for the upper button by hire state
  and empty for a talk cell, slot 242 for the middle and slot 232 for the lower
  (`TOWN-391`, `TOWN-383`).
- The bio nodes are `main.res` `text/inn/mercenary/npc<NN>.txt` for NN 01 to 10,
  12, 13 and 14: 13 nodes on each root (EN 3026 bytes, RU 2603 bytes). The
  family holds one more node, `npc35`, which is the town gate line (`TOWN-475`;
  14 nodes, EN 3249 bytes, RU 2836 bytes). No node exists for types 11 and 15 on
  either root (`evidence/node-families.tsv`, `evidence/nodes.tsv`). This narrows
  `TAVERN-MERCVOICE-008`, whose fourteen bios include `npc35`.

**Confidence.** High for the three rectangles, the hit test, the three slot
bodies and the action switch: each was read at instruction level, the
initializer's stores were checked byte for byte against the rectangle fields,
and both roots run one program (`evidence/rom-program-digest.tsv`). The index
order agrees with the caption order of `TOWN-391` and `TOWN-392`. Rival
excluded: an action on release without the pressed index, which `L10202` rules
out.

**Unknown.** The sound files bound to `parent+0xb0` and `+0xb4`, and what
`R0695` shows for a bio node that does not exist.

**Amended.** TAVERN-028 settles the sound files: `parent+0xb0` is
`SFX\Out.wav`, requested on the press of the lower button, and `+0xb4` is
`SFX\Talk.wav`. The release actions stand.

### TAVERN-FIGURE-021

The base figure routes and no-action results below assume the tip popup is absent and no capture child is set.

- Route. The campaign window procedure sends the press to the root view `[campaign+0xcc]`. The root's children broadcast gives it to the tavern view, whose message slot `R1808` forwards to the base handler `R0716` and the base dispatcher `R0390`. That slot (54 instructions, read whole) has arms only for messages `0x402`..`0x45a` and no mouse arm. The dispatcher's children broadcast gives the press to the roster child (id `0x450`, vtable `L10203`, (160,0)-(480,480)). The candle (160,48)-(240,168; 9600 px), the cauldron (420,160)-(480,412; 15120 px) and the tender (240,152)-(420,364; 38160 px) are the painter rectangles of `TAVERN-CLICK-019`. All three lie inside the roster's rectangle and overlap neither the left panel (0,0)-(160,480) nor the buttons child (480,0)-(640,238) (`evidence/windows.tsv`).
- Left-down. The roster's `+0x54`, `R1806`, runs the cell test `R1528` (`TAVERN-CLICK-019`). The 18 cells are 48x64 px in 6 columns (x 176 to 464) and 3 rows (y 288 to 480), numbered 0 to 17 from the bottom left, row by row. Only occupied cells count, in index order from 0. A hit selects the cell (`view+0xb8`), refreshes the first button's caption and requests sound `+0xa8`, and the routine returns 1. A miss returns 0. The tavern view's redelivery `R0790` then offers the press to the roster once more with the same result, and the press ends unconsumed (`TOWN-479`).
- Pixels pressed (`evidence/figure-presses.tsv`, identical on both roots). With no cell occupied every pixel of all three figures is unconsumed. With 18 cells occupied the candle's 9600 px are unconsumed because it overlaps no cell. The cauldron has 5456 px that select a cell (cell 17: 2816 px; cell 11: 2640 px) and 9664 unconsumed. The tender has 13680 px that select a cell (cells 14, 15 and 16: 3072 px each; cell 13: 2048; cells 8, 9 and 10: 576 each; cell 7: 384; cell 17: 256; cell 11: 48) and 24480 unconsumed. With fewer occupied cells only the cells below the count select: the cauldron selects nothing while the count is 11 or less, the tender nothing while it is 7 or less, and the candle never.
- Left-up. The roster's `+0x58` and the tavern view's `+0x58` are the stub `R1812`, which returns 0, so a release on any figure pixel is unconsumed and does nothing. A double click (`0x203`) reaches the roster's `+0x5c`, `R1437`, which runs `+0x54` first and returns 0 on a miss; on a selecting pixel it hires, dismisses or opens the talk dialogue as for the cell itself (`TAVERN-CLICK-019`).
- Player-visible result. A press on a figure outside an occupied cell posts no text, opens no dialogue, plays no sound and writes no state. On a cell's pixels it selects that cell exactly as a press on the cell does.
- With the tip popup shown (`TOWN-480`), the popup (160,0)-(472,200) lies over the candle, the top 48 rows of the tender and the top 40 rows of the cauldron. Its check box (200,160)-(348,176) consumes a press on 320 px of the candle and 1728 px of the tender and writes the tips flag `[L03631]` on down. Its Close button (352,160)-(432,178) consumes down on 1224 px of the tender and 216 px of the cauldron, registers the press and can post `0x45a` on release inside (`TOWN-480`). These are known actions outside every roster cell. On the other figure pixels under the popup the press passes to the roster, whose cells (y 288 and below) lie 0 px under the popup, so it ends unconsumed (`evidence/popup-presses.tsv`).

**Confidence.** High for the route, the cell test, the cell geometry, the pixel counts and the popup overlaps: each was read at instruction level or computed from committed anchors and archive sizes, and both roots run one program (`evidence/rom-program-digest.tsv`). For the popup-absent figure routes, alternative (a), a named window acting on the press, holds only through the roster's cell test. Alternative (b), a handler that does nothing, is the result on every other pixel. Alternative (c), another base route, was not found: the left panel's `+0x54` (`R1805`) returns 0 and the figures lie outside it. With the popup shown, the measured check-box and Close overlaps instead have the known actions above. Medium that no other routine acts on the press: the roster's children were enumerated from its constructor only, the figure rectangles are painter rectangles with no opaque-pixel mask, and the model assumes no capture child at the press. The occupancy states 0 and 18 were run; intermediate counts follow from the prefix rule of `R1528`.

**Unknown.** The occupancy a shipped save gives the roster at the moment of the press, and the pixels of the figures that are transparent in their frames.

### TAVERN-LINES-022

No message-line post was found in the tavern, school, shop or town routine bodies preserved for this experiment. The exported direct-reference census of the two message posters names 44 sites for `R0588`, in owners `R0819` (7), `R0509` (36) and `R0701` (1), and one site for `R1193` in `R0231` (`evidence/poster-callers.tsv`; `MISSION-MSGPOST-058`). Neither census names a room routine as a poster caller. This is a result over these bodies and direct references, not a proof that no computed code pointer can post elsewhere.

The hire refusal arm requests only the tavern sound slot `+0xa0`; hire success uses `+0x98` and dismissal uses `+0x9c`. No dismissal refusal arm was found in the read handler (`evidence/d-tavern.txt`). The two training refusal tests return through the same exit: purse after price below zero at `L10204`, and price at or below zero at `L10205`. Neither refusal branch itself posts text or requests sound (`evidence/d-school.txt`). A normal button's preceding presentation or input work is outside this narrower statement about refusal feedback. These paths provide no string-resource slot for a refusal line.

The tavern loader's other sound slots are `+0xa8` for the Helper.wav filename, `+0xb0` for Out.wav and `+0xb4` for Talk.wav. The preserved loader and consuming call sites establish the slot identities; the filename alone is not their authority (`evidence/d-tavern.txt`, `evidence/code-anchors.tsv`). These resolve the sound-file questions of `TAVERN-CLICK-019` and `TAVERN-BUTTON-020` for the read paths.

No Sleep action was found in the inspected tavern handlers. The imported `Sleep` function has five call sites in four owners, `R0075`, `L10206`, `L10207` and `L10208`, all in the read network population (`evidence/api-summary.tsv`). The executable ASCII-run scan searched 10044 runs and found four matching runs, including the import name; it did not identify a tavern action (`evidence/exe-ascii-search.tsv`). The sleep/rest/night-related text-node search covered 422 EN nodes and 434 RU nodes, with matches in 16 and 24 nodes respectively (`evidence/text-search.tsv`). Those matches include dialogue, event and item wording but supply no read tavern action route. The corpus search is corroboration, not authority to infer a handler from words. A line 'after Sleep' is consequently not identified by this evidence.

**Confidence.** High for the local hire and training refusal branches and the loader-to-slot associations: the preserved instructions distinguish a sound request from a message post and read the refusal tests themselves. Medium for absence of room message posts or a Sleep action beyond those paths: the direct-reference export misses computed pointers, and a bounded vocabulary/ASCII search cannot exclude an action named by other text or assembled dynamically. The recorded counts state the searched population. EN/RU instruction agreement is one program, not independent confirmation (`evidence/rom-program-digest.tsv`).

**Unknown.** Unread indirect message-poster callers, callers through code pointers outside the inspected tables, a differently named or dynamically composed action outside the read handlers, and the consumers of `0x472` and `0x444`.

## Pending mission identities

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-023 | The inn appends each nonzero heard mission to a dword array without an identity comparison; its commit loop calls registration for every entry, including repeats. | High | ✔ promoted | [EXP-0415](../experiments/EXP-0415-dialogue-queue/) |
| TAVERN-024 | Repeated inn registration removes the first matching offer, sets one mission's announce flag and skips an existing journal identity; the offered-mission consumer reads flagged campaign records. | High / Unknown | ✔ promoted | [EXP-0415](../experiments/EXP-0415-dialogue-queue/) |

### TAVERN-023

`R0702` reads paired `InnMission`/`InnNPC` words. The nonzero mission arm
opens the dialogue at `L03607`, then passes the mission and current count
`view+0x118` to `L10209` with `this = view+0x110`. The zero arm opens dialogue
keyed by the live main mission and skips append (`REG-SCN-064`).

The embedded array holds data at `+0x114`, count at `+0x118`, capacity at
`+0x11c` and growth at `+0x120`. `L10209` compares the supplied index with
array `+8`; when needed it calls `L10210(index+1,-1)`, then stores the supplied
dword at `data[index]`. `L10210` allocates/grows, copies old dwords, zeroes
new storage and sets count. Neither compares stored mission identities.

`R0786` reads count and visits indices 0 through count-1. At `L10211` it
calls `R0785` on `campaign+0x548` for each stored dword. It does not compare
the current mission with an earlier entry and does not clear the array in
this loop. Its later UI teardown is outside the queue proof.

Original-code Unicorn vectors execute `L10209` and `L10210`, with explicit
allocation, free, zero-fill and overlap-safe copy hooks. The commit range
`L10212..L10213` runs with registration hooked to record arguments. Inputs
`31`, `31,31`, `31,41,31` and `0,31` produce exact stored and called sequences.
Zero is a container control, not a value the talk path appends.

**Confidence.** High for this append/container/commit path. The repeated and
mixed vectors distinguish retention from deduplication or replacement. The
callee hook proves commit calls, not registration effects; those use the
separate read in `TAVERN-024`. EN/RU have identical code, one observation.

**Unknown.** Native reentry/event ordering and aliases outside the named bodies.
No claim says the queue survives another inn visit or that repeated calls imply
repeated rewards, missions or visible journal entries.

### TAVERN-024

`R0785` calls `R1413`, `R1407`, `R1410` and `R1325` in that order.
`R1413` searches the u16 InnMission array at record `+0xd4` by identity and
removes the first match from both it and the paired InnNPC array at `+0xc0`,
using `L10214(index,1)`. A second call searches the remaining array again.
Thus a duplicated offer array could lose a second matching row; with one
matching offer, the second search finds none. Offer multiplicity is distinct
from the inn pending array's multiplicity.

`R1407` routes multiples of ten to `R0755`; an already-current main
identity takes its equality arm and writes selected `record+0x118` from the
current identity, without calling the mission loader `R1297`. Other
identities use `R0756`, a first-match search of 0x4c-byte side records whose
identity is `+4`, and write selected `record+0x118`.

`R1410` finds the current main record or the first side record with that
identity and calls `R1415`. The latter writes announce `+0x18 = 1` only
when it is zero. `R1408`, called by `R1409` and through `R1416`, walks
side records with a cursor at `record+0x44`, skips entries whose `+0x18` is
zero, and returns a flagged entry's `+4` identity. It consumes campaign flags,
not the inn pending array. Repeated flag writes do not add campaign records.

`R1325` compares the mission with each 0x14-byte journal record's first
dword at `record+0x15c`, count `+0x160`. A match at `L10215` skips the journal
append at `L10216..L10217`. This is an independent identity guard after the
other three calls, not deduplication of the pending queue or commit loop.

**Confidence.** High for the named comparisons, first-match removals, main
identity equality branch, flag latch, journal guard and first consumer. Unknown
for complete campaign consequences: the mission loader, registry/string
helpers, journal constructors/copy helpers and later mission execution are not
read here. No reward-count or native-play conclusion is drawn.

**Unknown.** Mutation by external aliases, preexisting duplicate campaign side
records or journal records, native interleaving and later reward effects. The
selected flow does not prove all repeated registrations are globally harmless.

## Tavern sound requests

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-027 | Pressing a roster cell requests the one sample `Helper.wav` when idle, at three sites (press, previous and next stepper); a double click repeats the press first. That both cell kinds reach it is Medium (test `R1528` unread). | High / Medium | ● active (branch candidate) | [EXP-0574](../experiments/EXP-0574-town-sounds/) |
| TAVERN-028 | The tavern requests `Inn/enter` on enter, `Out.wav` on pressing the lower button, `Add`, `Shop/nofit` or `NoAdd` on hire, refusal or dismissal, and `Talk.wav` once builder `R0695` returns; leaving requests none in the bodies read. | High / Medium | ● active (branch candidate) | [EXP-0574](../experiments/EXP-0574-town-sounds/) |

### TAVERN-027

- Roster press `R1806` runs cell test `R1528` and, on a hit, calls
  `R1807` with the cell index. That routine stores the selection, refreshes the caption and
  requests `+0xa8` (`SFX\Town\Inn\Helper.wav`) at `L13072` when the sample is
  idle, with effects volume, pan 0, repeat 0 and priority 128. No test of the
  cell kind precedes that request, so it requests the same file for every index it receives. Which
  pointer positions `R1528` turns into an index, and whether a mission-giver position is one,
  is that routine's behaviour, which was not read.
- Roster double click `R1437` calls the press slot first, which requests
  `Helper.wav` again when idle, then dismisses (`R1440`), hires
  (`R1441`) or talks (`R0702`) as TAVERN-CLICK-019 states.
- Steppers `L13069` (previous cell, wrapping to count minus one) and
  `L13071` (next cell) request the same sample at `L13068` and `L13070`.
  The function index records no direct caller for either.

**Confidence.** High for the three request sites, the idle gate and the press and double-click
routing: committed instruction listings. Medium that any occupied cell of either kind reaches
the request: that rests on cell test `R1528`, which lies outside every committed window.

**Unknown.** What invokes the two steppers, perhaps a key or virtual slot. Resolve their table
references to settle it. Which pointer positions cell test `R1528` maps to an index, and
whether a mission-giver position is one; a window of `R1528` would settle it.

### TAVERN-028

The loader `L11544` first calls cleanup `L11542`, then binds `+0x84`
`drink`, `+0x88` `glotok`, `+0x8c` `steam`, `+0x90` `water`, `+0x94` `chair`
under `SFX\Town\Inn`, `+0x98` `SFX\Add.wav`, `+0x9c` `SFX\NoAdd.wav`, `+0xa0`
`SFX\Town\Shop\nofit.wav`, `+0xa4` `SFX\Town\Inn\enter.wav`, `+0xa8`
`SFX\Town\Inn\Helper.wav`, `+0xac` `SFX\Town\Shop\Breath.wav`, `+0xb0`
`SFX\Out.wav` and, at `L16058`, `+0xb4` `SFX\Talk.wav`. Leave calls the same
cleanup at `L16059`.

| event | routine | site | sample |
|---|---|---|---|
| enter | `R1412` | `L09960` | `Inn\enter.wav`, once per enter |
| room slot `+0x2c` | `R1935` | `L09959` | `water.wav`, repeat 1 |
| press of the lower button (index 2) | `R1811` | `L09952` | `Out.wav` |
| hire with money `[+0x138]` below the price | `R1441` | `L09962` | `Shop\nofit.wav` |
| hire after command `R1442` | `R1441` | `L09961` | `Add.wav` |
| dismiss after command `R1443` | `R1440` | `L09963` | `NoAdd.wav` |
| mission-giver talk, requested after builder `R0695` returns | `R0702` | `L09964` | `Talk.wav` |
| mercenary bio, requested after builder `R0695` returns (middle button) | `R0703` | `L09953` | `Talk.wav` |

Each request uses effects volume, pan 0 and priority 128 and is skipped while
the sample plays. Presses of the upper and middle buttons request nothing in the bodies read. The
release of the lower button and the Escape key slot `L16060` both call leave
`L10201` and request nothing in the bodies read. The enter routine builds the tip popup when
`TipsMode` is set (TOWN-516) and opens no dialogue. The `0x45a` arm `L11615`
removes the popup with no request.

**Confidence.** High for every request site, slot binding and argument listed: committed
instruction and string listings, and EN and RU run one byte-equal program. Medium for the
negatives (the upper and middle buttons, leaving) and for the order of `Talk.wav` against the
dialogue's display. Hit test `R1810` lies one byte past the end of window c05, builder
`R0695` ends in the unread `R0361`, and virtual callees were not read. A blocking show
inside the builder would move `Talk.wav` to the close.

**Unknown.** Native audibility; hit test `R1810`; `R0361`; requests in virtual callees of
these routines.

## Route observation: the inn screen in the running original

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-ROUTE-031 | The EN inn opens with a tip and the first roster cell selected; a hired mercenary's button reads Fire with his price, an unhired one's Hire, a red-cell person's is blank; Exit shows the purse; no tooltips. | High | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |
| TAVERN-ROUTE-032 | In the EN inn the Talk dialogue is modal: further roster and button clicks change nothing until its last page's Ok; the red-cell person spoke four pages and the clubman two. | High | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |

### TAVERN-ROUTE-031

Steps `T031`..`T038`, `U004`..`U008`, and the inn of every loaded file. Window points: roster
cells from (391,588) at 48-pixel steps, Hire or Fire (745,206), Talk (745,256), Exit (745,302),
tip CLOSE (583,313).

- The tip popup explains grey cells (mercenaries for hire), red cells (other persons, who give
  missions), the Talk, Hire and Fire buttons and the purse on Exit.
- The left panel shows the selected cell's name, the four statistics, health, mana, damage,
  attack, absorb, defence, skills, resistances, sight and speed; a red-cell person's panel adds
  weight and experience.
- A cell shows the price above it and HIRED across a hired one. Files showed 1 to more than
  12 cells.
- Button 1 read Hire with the price for an unhired mercenary, Fire with the price for a hired
  one, and was blank for a red-cell person (`T038`).
- Roster cells and the three buttons show no tooltip on hover (`T033`..`T037`).

**Confidence.** High; hire and fire were never clicked.

**Unknown.** What Hire and Fire do; a roster longer than the visible rows.

### TAVERN-ROUTE-032

Steps `T039`..`T053`. Talk with the red-cell person: four pages (an adventurer three days in the
town, her road to Plagat, the Burgomaster's recruiting for plague-struck Billewell, an offer to
go together). Talk with the clubman: two pages (peasants driven off by monsters, looking to sign
on). Clicks on a roster cell and on Talk while a page was open left the page unchanged
(`T041`, `T042`, `T044`, `T045`).

**Confidence.** High for this file.

**Unknown.** Whether talking changed the campaign state: the file was not saved afterwards.

## Selected card spellcaster flag

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-035 | The read inn stock path rebuilds Human spellbooks from mission-selected NPC templates and sends their known-spell mask to drawable +0x1c; constructor zero and masked receive are the identified client writers. | High / Medium | ✔ promoted | [EXP-0627](../experiments/EXP-0627-inn-spellcaster/) |
| TAVERN-036 | Sixteen inspected EN inn card states show SPELLCASTER on the two selected mercenary mages only; template-derived masks predict both, while the hero branch excludes Reniesta independently of her mask. | High / Medium | ✔ promoted | [EXP-0627](../experiments/EXP-0627-inn-spellcaster/) |

### TAVERN-035

The read stock builder `R1555` removes previous nonzero-type stock and
constructs Unit types 1..2 and Human types 3..15. Human names are
`NPC%02d_%d`; the second value is the mission-derived tier (MERC-LEVEL-005).
The Human wrapper `R0497` calls `R0656`.

Unit initialization sets book pointer `actor+0x140` to zero (`L17057`) and
maximum mana to zero (`L13971`). The Human stream writes maximum mana at
`L17071`; its word helper skips -1. When signed maximum mana is positive,
`L13963..L13972` constructs a book, reads parameter 25 (`knownSpells`),
and populates spell ids 1..28 selected by that mask. A nonzero mana value
alone does not make a nonempty book. In each EN/RU stock-template population,
12 mage templates yield nonzero masks and 40 other templates yield zero under
this constructor model.

The book mask routine `R2254` ORs `1 << id` for occupied slots from id 1.
Sender `L17072` calls it when a book exists and update bit `0x400000` is
requested; `L17073` packs the dword. Receiver `L17074` assigns that dword
to drawable `+0x1c` under the same bit. Base constructor `L17075` writes
zero. A missing update leaves the previous value. These writes occur at
drawable construction and message receipt, rather than in the card painter.

The read `teachSpell` arm (`L05050..L17076`) can add a missing spell to an
existing book. Every pass through the arm sets update bit `0x400000` at
`L17077..L17078`, including with no book or an already known spell.
The loaded campaign's mission can select a template; the stock reconstruction
path does not take the tested
dword directly from the campaign document. SAV-918 bounds the ordering of
the command-37 request and view activation.

**Confidence.** High for the named positive instructions and parsed template
parameters. Medium for a complete lifecycle account: only the identified
construction, send, receive and teaching paths were expanded. The linear
drawable-range census covers direct overlapping-width operands and immediate
offsets, but cannot exclude pointer aliases, bulk copies, indirect callbacks
or an intervening writer. No repaired decompiler project was available in
this checkout. No all-image writer absence is claimed.

**Unknown.** Actual update delivery and the selected drawable's intervening
history; loaded-book paths outside fresh stock reconstruction.

### TAVERN-036

The 16 receipt-verified card witnesses are T032, T038, U004, U029, U042,
U058, U071, U084, U100, U116, U132, U157, U184, U210, U238 and W007.
The two positive witnesses show SPELLCASTER below the skill rows:
U132 matches `NPC03_3`, constructed mask `0x05cc106e`; U157 matches
`NPC04_2`, constructed mask `0x008534c2`. The names on both cards are
MERCENARY MAGE. SPELLCASTER is a separate flag row, not part of the name.

The 14 negative witnesses comprise seven Clubman cards, three Archer cards, one
Horseman card, two Axeman cards and Reniesta. The capture table preserves
the exact per-step population and inferred template identities. Reniesta's
mask was not read; the hero branch suffices to predict no caption.

**Confidence.** High for the visible caption readings and receipt equality.
Medium for the template-to-selected-object reconciliation: identities match
displayed primary values, skills and catalogue context, but native object
addresses and mask values were not observed. No disagreement was found among
the 16 inspected states. These shots do not distinguish the nonzero-mask
rule from positive maximum mana or a mage class: none pairs positive
mana with a zero mask, or zero mana with a nonzero mask. The rule's High
comes from TEXT-135's code, not from these shots.
Repeated captures of those selections and unselected roster cells are not
extra independent witnesses.

**Unknown.** Masks of unselected cells, native selected-object identities and
the actual received masks. A read-only trace at selection and masked receive
would settle these, but no original program ran in this experiment.

## Roster and campaign presence

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-ORDER-038 | Stock IDs come from the lowest free bit; cells follow bucket order, including ID-to-bucket wrap. | Medium | ● active (amended) | [EXP-0641](../experiments/EXP-0641-tavern-unknowns/) |
| TAVERN-STAY-039 | Read hire and talk handlers retain cell order; activation rebuilds lists and clears heard missions. | Medium | ● active | [EXP-0641](../experiments/EXP-0641-tavern-unknowns/) |
| TAVERN-LIMIT-040 | ROM1 inn: neither the page, the purse test `R1441`, the hire routine `R1142` nor the list appends compare a head count (High). Each squad on offer can be hired once a visit while the money lasts; no other test was found (Medium). | High / Medium | ● active (amended) | [EXP-0641](../experiments/EXP-0641-tavern-unknowns/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |
| TAVERN-ACCEPT-041 | Exit removes the heard offer pair; before exit the same pair can be selected again. | Medium | ● active | [EXP-0641](../experiments/EXP-0641-tavern-unknowns/) |
| TAVERN-BIO-042 | A rejected first bio page uses the constructed-panel rule; absent-resource display remains Unknown. | Medium / Unknown | ● active | [EXP-0641](../experiments/EXP-0641-tavern-unknowns/) |
| TAVERN-UNLOCK-043 | The read side-completion route can expose a new mercenary in the same main chapter. | Medium | ● active (amended) | [EXP-0641](../experiments/EXP-0641-tavern-unknowns/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| TAVERN-PEOPLE-044 | All 24 campaign sections give 22 tavern pairs per root: 12 npc IDs, 19 offers and 3 zero offers. | High / Medium | ● active | [EXP-0641](../experiments/EXP-0641-tavern-unknowns/) |
| TAVERN-ROOTS-045 | EN and RU have one executable and equal scenario.reg; localized archives differ. | High | ● active | [EXP-0641](../experiments/EXP-0641-tavern-unknowns/) |

### TAVERN-ORDER-038

R1555 explicitly allocates types 1..2 and 3..15 in ascending type order after each constructor, then publishes in type order. R0936 scans for the first clear bitmap bit and marks it. The stock refresh frees IDs of removed nonzero-type party actors first. Constructor and publication internals remain boundaries.

L05558 computes ((key & 0xffff) >> 4) modulo the map's stored bucket count. The client insertion at L10177..L10178 links at the head. R0746 walks increasing buckets and each chain from its head, retaining matching CUnits with nonzero pool. Its array append and return are committed through L17482. The inn copies that order at L08031..L10174.

With an explicit synthetic 17-bucket premise, IDs 266..280 place types 7..15 in bucket 0, ahead of types 1..6 in bucket 16. This is a projection, not a runtime observation. No universal concrete first roster follows without the current bitmap and intervening allocations.

**Confidence.** Medium for the composed allocation/publication rule. Named arithmetic and stores are read; constructor, publication, pump and container-lifetime alternatives are not closed. There is no census excluding other allocators or map writers.

**Unknown.** Exact stock IDs and native chronology after new campaign, mission return or town LOAD. Evidence: order listings, presence roster tail, closure activation and order-model.tsv in the linked experiment.

**Amended.** `TAVERN-153`: with no earlier inn visit or LOAD, the marks at the first entry after mission 10 are 0, the party and the placed or spawned units not at decay stage 5, so the stock takes 2 to 16, or 3 to 17 with a companion who holds 2 (Medium).

### TAVERN-STAY-039

R1441 and R1440 route hire/dismiss to per-type flag setters and sound requests. R0702 opens dialogue and appends a nonzero heard identity without removing its offer. These bodies do not explicitly rebuild the cell arrays.

R1412 rebuilds the mercenary and talk halves and calls the pending dword array size helper with 0 at L17483..L17484. R0786 visits pending entries, calls registration, submits the hire vector and then clears the view lists. R1318 invokes stock refresh before activation.

**Confidence.** Medium for one-stay and repeated-entry composition: complete named local handlers and the activation call order were read, but constructors, publication and UI callbacks remain open. Array helper semantics reuse TAVERN-023.

**Unknown.** Native re-entry ordering and SAVE requested before exit; an unread SAVE caller may first commit. Evidence: presence hire/exit/flag, order activation and closure activation listings.

### TAVERN-LIMIT-040

R1556 subtracts already-hired squad prices from available money. R1441 compares money with the selected price and requests refusal slot +a0 on the less-than arm; success requests +98. R1442 checks unlock membership and writes the per-type flag. The dismiss path clears the flag and requests +9c.

The complete spawn body R1142 through return L17485 creates one Group per nonzero requested type and loops over every requested head. No explicit party-headcount comparison occurs in these named bodies. No call-site census or transitive constructor/list-insertion proof was made.

**Confidence.** High for the bodies named. Medium that no other test exists: constructors, publication and indirect routes were not all read.

**Unknown.** Nothing the question asks.

**Amended.** EXP-0808 Q3. The page's hire button (`R0703`, `R1437`) reads the flag of the squad's type at campaign `+0x5d0`: set, it dismisses (`R1440`); clear, it hires. The hire tests the purse (`L27946`) and then the unlock and the flag (`R1442`). `R1654` turns the flags into the head counts sent to the server. The paid append paths through `R0032` and `R0152` reach `R0292` and `R0412`, whose tests concern attachment and storage.

`SHOP-322` also shows that a price above the purse gives no disabled or dim Hire button; the test runs on release.

### TAVERN-ACCEPT-041

R0702 reads the selected paired words, opens dialogue, and appends only a nonzero mission. R0786 commits that pending list. R1413 finds the first matching InnMission and removes the same index from InnMission and InnNPC. The next activation builds talk cells from the remaining InnNPC array. The zero arm queues no acceptance.

On the normal path an accepted pair therefore disappears on the next activation rather than receiving a retained disabled-cell state. Completing its side mission later does not explicitly append that pair in R1414. A later authored zero-offer conversation with the same npc id is a separate pair.

**Confidence.** Medium for the composed visible result: local stores and array consumers are read, while external writers, chapter reload, native input and pixels remain open. Removal/append helper semantics reuse TAVERN-023 and TAVERN-024.

**Unknown.** Altered-state completion/LOAD and direct external mutation. Evidence: presence talk, exit, registration and completion, and order view-enter listings.

### TAVERN-BIO-042

The biography route uses the shared dialogue builder. A constructed panel's show slot ignores first pager failure. Existing readable text with no accepted part 1 can therefore retain the default and continue to part 2 under DIALOGUE-049 and amended DLG-EMPTY-004.

The constructor calls R0720. That payload loader calls R0535 without testing its return before asking for length. The open helper can return zero on lookup miss. The resource lookup, length/read methods and exception path are outside this read, so a failed open is not treated as a successful empty payload.

**Confidence.** Medium for applying the constructed-panel rule to the biography route. Unknown for absent-resource pixels, closure or error behavior. No original runtime was invoked.

**Unknown.** Missing-bio presentation and actual sound. Evidence: presence dialogue builder/payload/show and closure payload-open listings. The complete inventory has fourteen bio-family nodes per root, including npc35, and no npc11/npc15 node.

### TAVERN-UNLOCK-043

The mission-end caller invokes R1669 at L10124 before normal town-return completion. The selected side callback R1799 appends EnableMercenary values and clears its reward array. R1414 removes the completed side record and requests -1 from the main selector. The established equality arm keeps the current main record. Tavern activation then filters that chapter's named types against the grown unlock set and positive pool.

The committed two-root campaign table gives these conditional cases: type10 after mission41 in chapter40; type8 after71 in 70; type1 after111 in 110; type5 after121 in 120. Each is already named in that chapter. The claim does not assert a first frame of native visibility.

**Amends.** MERC-SHELF-002's within-chapter Unknown is settled for this read ordinary branch. Its 50/80/120/130 figures remain a qualified forward-main-ladder calculation.

**Confidence.** Medium: the caller, side callback, completion and activation are read. The main-selector equality semantics reuse SAV-1329; dispatch/publication and native journey remain transitive boundaries.

**Unknown.** Native entry timing.

**Amended.** `TAVERN-106` answers the routing Unknown: the unlock comes before the routing on every win arm except the last-mission arm. Native entry timing stays open.
EXP-0810. Squads on offer around side mission 41, from the saved lists and pools: chapter 40 offers types 14 and 6 before and 14, 6 and 10 after; chapter 50 offers 14, 6 and 13 before and 14, 6, 10 and 13 after. Before: High. After: Medium, no original save.

### TAVERN-PEOPLE-044

The complete two-root scenario.reg walk publishes chapter, index, InnNPC id, InnMission and addressed conversation for every pair in campaign-persons.tsv. All 24 Mission sections were enumerated, yielding 22 pairs, 12 distinct npc ids, 19 nonzero offers and 3 zero offers per root. Chapters10/20 and the side sections contribute no pair. All addressed conversations ship. An npc id is an authored identity key, not an inferred physical actor name.

Fresh main-record load supplies the chapter's pairs; normal exit acceptance can remove a nonzero pair, while hearing a zero offer does not remove it. A loaded shortened array need not equal the fresh authored table. This table is not a census of every realized visible cell or altered quest state.

**Confidence.** High for the finite registry population and node resolution, recomputed from committed output. Medium for normal lifetime composition. Live/synthetic actor resolution, selection-gated drawing, external mutation and complete town LOAD remain boundaries.

**Unknown.** Complete native lifetime table and visibility in every state. Evidence: campaign-persons.tsv, campaign-mercenaries.tsv, dialogue-inventory.tsv and the committed loader/activation/registration listings.

### TAVERN-ROOTS-045

Both 1,977,344-byte executables have SHA256 942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03. All 29 selected ranges per root have equal hashes and equal instruction text after the root-label header. The 4,592-byte scenario.reg payload on each root has SHA256 0af3b58f6e542c53fd0c32613aedd470ca19172f20399ab4bb7c81eec9de1436.

The scenario/main archives differ by full SHA256. The authored 22-pair table is equal, but RU has seven unaddressed NPC dialogue nodes while EN has zero. No voice samples or original output were read.

**Confidence.** High for equality of these exact inputs and ranges, from full digests and regenerated output comparisons. One equal program is one witness. This grade does not establish any behavior left open by another claim.

**Unknown.** Equal native pixels, localized text/voice and actual sound delivery. Evidence: the three code input/range manifests, data-inputs.tsv and dialogue-inventory.tsv.

## Message line and the town panels (EXP-0681)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-060 | The shop, tavern, school and dialogue panels' routines contain no direct call of the two message-line posts: the 45 direct calls lie in map-session, key and chat routines, and the read refusal arms request sounds. | High / Medium | ● active | [EXP-0681](../experiments/EXP-0681-rom1-town-save-reads/) |

### TAVERN-060

Listings `evidence/listings/pass04/refs.txt` (`callto:R0588`, `callto:R1193`) and `spans.tsv`.

- `EnumRefs callto:R0588` finds 44 direct calls in 3 owners: `R0819` (7), `R0509` (36) and `R0701` (1, at `L06584`); `callto:R1193` finds 1, in `R0231` (`L06271`). 0 hits in orphan code. `MISSION-MSGPOST-058` found the same 44 and 1 calls and no jump by a rel32 scan of every executable byte; `TAVERN-LINES-022` gives the same counts and states they are not a proof that no computed code pointer posts elsewhere. 36 of the sites lie in `R0509`, which also sends message `0x413` to the shop view (`SHOP-180`), and one in `R0701`, the routine that also holds the dialogue entry (`DLG-WIN-001`) and the shop gate; the dialogue panel's own routines were not read. The earlier censuses also name each site's message: key toggles, speed, pickups, gold, chat, player and diplomacy notices, the save notice, and in phase 3 the `0x471` chat line.
- None of the four owners is a routine of the shop view class (`L03649`; `SHOP-124` finds no call of either post in `L09774..L14000`), the tavern or school rooms (`TAVERN-LINES-022`), or the dialogue panel class of `DLG-WIN-001`.
- What leave, close and a refused accept write: the hire and training refusal arms request a sound and post no line (`TAVERN-LINES-022`, read in its listings); the shop refusal and close paths were not found to call either post (`SHOP-124`'s scan of the shop range). So no direct call of a message-line post is found in the panels' routines, and whether a later write replaces or keeps an earlier panel line is not reached by this read. The one line the image has is the map view's list, where a post appends at the bottom and drops the oldest past its capacity (`MISSION-MSGLINE-057`).

- Older claims cited: `MISSION-MSGPOST-058`, `TAVERN-LINES-022`, `SHOP-124`, `MISSION-MSGLINE-056`, `MISSION-MSGLINE-057`, `MENU-061`.

**Confidence.** High within the direct-call census (44 and 1 calls, 0 orphan; listings committed). Medium for the whole screens: a call through a code pointer, a computed address or a routine reached by a jump instead of a call is outside the census, the dialogue panel's own routines were not read in this experiment, and whether a map line stays visible while a panel is open is not read.

**Unknown.** Any message line the original shows inside these panels by another mechanism. The run that settles it: in the original, open each panel, trigger leave, close and a refused purchase, a refused hire, a refused training and a dialogue close, and look for any text line outside the panel's own captions.

**Extends.** `TAVERN-LINES-022`, `SHOP-124`, `MISSION-MSGPOST-058`, `MISSION-MSGLINE-057`, `DLG-WIN-001`.

## Id allocator across tavern entries and the posters' references (EXP-0731)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-077 | ROM1's id bitmap `L06793` is cleared only by world construction and LOAD, not at a campaign mission's start or end; each tavern entry marks 15 stock ids, and no release of them was found (Medium: the actor destructors are unread). | High / Medium | ● active (amended) | [EXP-0731](../experiments/EXP-0731-rom1-town-2/) |
| TAVERN-078 | ROM1's two message-line posts `R0588` and `R1193` occur as no dword at any byte offset of the image and have no direct call in the tavern's routines; no Sleep action was found there (Medium: not all slot bodies were read). | High / Medium | ● active (amended) | [EXP-0731](../experiments/EXP-0731-rom1-town-2/) |

### TAVERN-077

Censuses `evidence/nav/r1-rom1/q6-abs-L06793.txt`, `q6-callers.txt`, `r2-rom1/q6-callers-ctor.txt`,
`r3-rom1/q6-callers-start.txt`; windows `r2-rom1/q6-win-*.txt`, `r3-rom1/q6-win-*.txt`, `r4-rom1/q6-win-*.txt`,
`r7-rom1/q6-win-*.txt`.

- Reset `R1339` has two direct callers: the world constructor `R0119` (`L22825`) and LOAD `R0414`
  (`L05933`). `R0119` is called from `R1304` and `R1662`. Campaign start `R1382` calls `R1304`
  (`L07363`). Its other four callers are `L09302` in the LOAD driver `R1284` and `L09303`, `L09304`, `L09305` in
  three session starts, so a session start clears the bitmap too. After the reset only bit 0 is marked (`SAV-1368`).
- The mission-end routine `R0826` (`L07384`) holds no reset call.
- LOAD marks the saved ids again through `L08090` (`L17024`).
- Release `R0868` has four direct callers: the corpse decay (`L06794`), the Building destructor (`L17022`), the Sack
  destructor (`L17021`) and the roster rebuild (`L17020`).
- Roster rebuild `R1555`, command `0x37`, sent on entry. It releases the id of each actor in the Player's list with
  `+0x14c` nonzero, the hired men. It then zeroes the 16 stock slots (`L22826..L22827`) without a release and
  allocates 15 ids: types 1 and 2 (`L17010`), 3 to 15 (`L17011`).
- Hire commit `R1142`, command `0x38`, sent on exit. It allocates one id per hired man (`L14330`), then deletes every
  stock object through slot `+4` (`L22828`) and zeroes the slots; it holds no release call.
- So, unless an unread destructor releases them, the 15 stock ids stay marked after an exit while their objects are gone.
  The next entry gets the lowest free ids
  above or between the marked ones.
- The flat destroy `R1388` unlinks an actor and calls its slot `+4`; it holds no release call either.

**Confidence.** High for the resets, the callers and the two command bodies. Medium for "no release" as a whole: the slot
`+4` destructors of the actor classes were not read; they are not among the direct callers of `R0868`, and a call through
a pointer was not searched. Medium for the count over several visits, which is composed and not observed.

**Unknown.** The exact ids at the first tavern entry of a new game and after a mission. Settle with the original: start a
new game, dump `L06793..L08253` and the ids `+0x04` of the 15 stock actors at `L08104+0x6c` on tavern entry; leave,
enter again and dump; play mission 1 to its end, enter and dump.

**Extends.** `TAVERN-ORDER-038`, `SAV-1368`, `MOVE-ID-016`, `PARTY-043`, `TOWN-680` (the "old units" whose ids the rebuild
frees are the actors of the Player's list with `+0x14c` nonzero, not the stock slots).

**Amended.** `TAVERN-153`: no direct release call stands in the actor's destructor (four direct calls in the image; a call through a pointer was not searched); with no earlier inn visit, LOAD or companion the first stock after mission 10 takes ids 2 to 16 (Medium).

### TAVERN-078

Censuses `evidence/nav/r1-rom1/q7-callers.txt`, `r2-rom1/q7-dwr-posts.txt`, `q7-dwr-posts2.txt`; table
`r2-rom1/q7-dw-L09234.txt`.

- `R0588` has 44 direct calls and `R1193` one. The owners are those `TAVERN-060` lists; none is a tavern routine.
- A scan of every byte offset of every section finds neither address as a little-endian dword. So no table, vtable or
  immediate push holds either address in the file.
- The tavern view's class table `L09234` was dumped over 34 dwords, slot addresses only; no slot body was read here for an
  action. The message arms of `TOWN-136`, the three buttons of `TAVERN-BUTTON-020` and the handlers of `TAVERN-LINES-022`
  hold no Sleep action.

**Confidence.** High for the two censuses. Medium for "the tavern cannot post a line": an address formed by arithmetic at run
time is not seen by either census. Medium for "no Sleep action": it rests on the
cited claims' handlers, and not every slot body was read.

**Extends.** `TAVERN-060`, `TAVERN-LINES-022`, `MISSION-MSGPOST-058`.

**Amended.** `SHOP-275` gives 0 entries of both posts over one refused hire, one refused step and one paid step.

## Lower-left picture and the npc2 speaker

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-065 | ROM1 inn: the lower-left picture of a selected cell, hired or talk-only, is one 160x240 draw at panel left + 11, top + 240; a composed figure and a flat infowindow picture share the call and the position. | High / Medium | ● active | [EXP-0725](../experiments/EXP-0725-rom1-town-1/EXP-0725.md) |
| TAVERN-066 | ROM1: `Platoon` in the live-actor test `R0742` compares the npc id with the unit's mercenary type byte `+0x15b`; npc2 is type 2, `Ballista`, which the inn roster builds, so a live Ballista answers it (Medium). | High / Medium | ● active | [EXP-0725](../experiments/EXP-0725-rom1-town-1/EXP-0725.md) |

### TAVERN-065

Windows `evidence/nav/r1-rom1/q02-panel.txt`, `q02-panel-tail.txt`, `evidence/nav/r3-rom1/q02-pick.txt`.

- Pick. `R1804` reads the selection `+0xb8`. Below 0 it passes 0 to `R0892`. Below the count `+0xc8` it passes the
  hired-list element `[+0xc4][sel]`; otherwise the talk-list element `[+0xec][sel - count]`. One routine draws both.
- Draw. Both picture kinds end in the bitmap object `[panel+0x70]`. The one draw is its slot `+0x38` at `L20661`, with
  x = left + 0xb (`L22829`), y = top + 0xf0 (`L22830`), source 0, 0 and size 0xa0 by 0xf0
  (`L12720`..`L22831`).
- The arm for the flat `infowindow` picture loads the file into the same object and does not change the position. No test
  of the talk list lies between the load and the draw.

So a talk-only selection such as npc2 shows its picture in the same rectangle as a hired unit.

**Confidence.** High for the pick, the call and its constants. Medium for the picture on screen: the pixel sizes of the
shipped `infowindow` files were not measured, and a file smaller than 160x240 may leave part of the rectangle unchanged.

**Extends.** `TAVERN-TALKSTATS-017`.

### TAVERN-066

Windows `evidence/nav/r1-rom1/q07-*.txt`, `evidence/nav/r4-rom1/q07-*.txt`.

- Test. The `Platoon` term reads the candidate's byte `+0x15b` (`L22832`) and compares it with the routine's argument,
  the npc id (`L22833`). The candidates are the units of the client map `+0x9b8` (`DLG-SPEAKER-023`). The byte is
  written from a state message (`L10132`); the server's byte is `+0x14c`.
- npc2. `Platoon` is the only `Flags` token of section npc2 (EXP-0166 `evidence/npc-arms.csv`), so the match on the type settles
  its predicate, save for the state byte below.
- The eight callers of the create-by-name constructor `R0501`: `L09220`, `L09221`, `L02317`, `L09222`,
  `L03125`, `L09223`, `L09218` and `L09219`. The two inn callers are the last two.
- Inn roster `R1555`. For its first two types it takes the name from the table `L09213 + 4 * type`
  (`L22834`): 1 is `Catapult`, 2 is `Ballista`. It stores the type at `+0x14c` (`L08091`, `L08092`) and then a new
  runtime id. The other types are Humans with formatted names.
- Hire commit `R1142`. It uses the same names (`L22835`), stores the type at `+0x14c` (`L09214`) and takes a new id
  (`L14330`).

So while the client's list holds a type 2 unit, npc2 resolves to the first such unit whose state byte `+0x15a` is at most 1
(`DLG-SPEAKER-023`; Medium), not to a synthesised object.

**Confidence.** High for the comparison, the two inn callers and the names. Medium that a type 2 unit is alive in the
client map when the page selects npc2: the roster's arrival in that map was not traced. The six callers outside the inn
were counted, not read for this.

**Unknown.** The picture shown for npc2 on screen. The run: a save before mission 110's inn, select npc2, record the
statistics block and the picture with a Ballista on offer.

**Amends.** `TAVERN-TALKSTATS-017`: its Unknown on `Platoon`. **Extends.** `DLG-SPEAKER-023`, `MERC-TYPE-001`,
`TAVERN-TALKPIC-016`.

## First-game inn: resolver, paint route, series and unlock (EXP-0741)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-101 | ROM1: the inn builds stock units of types 1..15 before its talk list. Client stage byte `+0x15a` is 0 and `+0x15b` is the type, so `NPC10_1` answers npc90 and `NPC08_2` npc59, unless another Human non-hero unit matches earlier (Medium). | High / Medium | ✔ promoted (amended) | [EXP-0741](../experiments/EXP-0741-rom1-town-4/EXP-0741.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| TAVERN-102 | ROM1 inn: the centre child's painter `R1902` has no direct caller; the child walk of the parent's paint calls it as slot `+0x2c`. The inn repaints on `0x402` only while `campaign+0x3dc` is 4, so an open panel stops that route. | High / Medium | ✔ promoted | [EXP-0741](../experiments/EXP-0741-rom1-town-4/EXP-0741.md) |
| TAVERN-103 | ROM1 inn: the centre picture's clocks, mode, direction and random delay at `L11536..L23368` have 40 references, all in the painter `R1902`; neither enter nor leave resets them, so they last from visit to visit. | High / Medium | ✔ promoted (amended) | [EXP-0741](../experiments/EXP-0741-rom1-town-4/EXP-0741.md) |
| TAVERN-104 | ROM1 inn: the callees of the party pickers and the centre child's input slots that were read write the selection, the hire flag and totals, the heard list and the button caption; none stores to the picture series or their clocks. | High / Medium | ✔ promoted | [EXP-0741](../experiments/EXP-0741-rom1-town-4/EXP-0741.md) |
| TAVERN-105 | ROM1 inn leave `R0786`: the four child cleanup calls delete the pictures of the button panel, the centre child (two calls) and the left panel and empty the centre child's arrays; four `L11541` calls then empty the picture series. | High | ✔ promoted | [EXP-0741](../experiments/EXP-0741-rom1-town-4/EXP-0741.md) |
| TAVERN-106 | ROM1: a won mission unlocks its mercenary types in `R1669` at `L10124`, before the routing. `AutoGetMission` and the town return change only when the next inn opens; the last-mission arm skips the unlock. | High / Medium | ✔ promoted | [EXP-0741](../experiments/EXP-0741-rom1-town-4/EXP-0741.md) |

### TAVERN-101

Windows `q2-*.txt` in `evidence/nav/r1-rom1/` and `r4-rom1/`; data of `experiments/EXP-0141-npc-fields-and-tag/` (npc rows) and
`experiments/EXP-0400-tavern-roster-presentation/evidence/talk-candidates.csv`, equal on EN and RU.

- `Platoon`. The flag strings are npc90 `Human,!Mage,Female,Face` and npc59 `Human,!Mage,!Female,Face`, both face 2. Neither
  names `Platoon`, so the comparison of the npc id with `+0x15b` (`L03473`..`L23369`) is not made for them.
- Stage byte. `L03478`..`L16896` rejects a unit whose `+0x15a` is above 1. The image has five direct stores to it: 0
  in `R0809`, 0 in the synthesiser `R0743`, 0 in the unit constructor `R0593`, a copy from another unit in
  `R0595`, and the state message (`L02541`) when mask bit 8 is set. That message carries the server's stage, 0 for a
  living unit (`ANIM-DEATH-007`).
- Order. The inn opener calls the roster request `R0645` (`L09216`) before the view's enter slot (`L16022`), where
  the talk list is resolved. The request sends command `0x37`; when `campaign+0x6b8` and `[L00285]` are nonzero it runs
  the server pass `R0192` and the client pump `R0509` at once (`L23370`..`L03781`).
- Stock. The server builder `R1555` loops over types 1..15 (`L23371`, `L23372`), stores the type at `+0x14c`
  (`L08091`, `L08092`) and sends each unit. It does not ask what is on offer or hired. The client keeps the type at `+0x15b`.
- `Human` tests bit `0x10` of `+0x18c`. The class setter `R0590` gives a unit with a type below 0x1a the bits 0x18
  (`L23373`..`L11021`) and a hero, type 0x20 to 0x3f, the bits 9 and never `0x10` (`L03166`..`L11017`).
- Result. At the chapter's level the only stock templates that pass the tokens are `NPC10_1` for npc90 (chapter 40,
  level 1) and `NPC08_2` for npc59 (chapter 70, level 2). The two cells then draw the sheets `Unit10` and `Unit8`.

**Confidence.** High for the tokens, the stage test, the call order and the builder's range. Medium that the stock
unit is the one that answers: the walk returns the first match, and the units in the client's map before the stock were not
listed. A party hero is not a rival: its drawable never carries bit `0x10` (`DLG-SPEAKER-041`, `UNIT-PICT-035`). A hired
unit of the same type draws the same sheet.

**Amends.** `TAVERN-TALKPIC-016` (its Medium on npc90 and npc59). **Extends.** `TAVERN-066`, `MERC-LEVEL-005`,
`DLG-SPEAKER-041`, `UNIT-PICT-035`.

**Amended.** EXP-0810. After a town LOAD the result is the same. The client then holds the Player's own heroes (`UNIT-415`), none with bit 0x10. The inn removes all units with a stock type and builds the stock anew before the talk list, so the first match is `NPC10_1` for npc90 in chapter 40 and `NPC08_2` for npc59 in chapter 70; portrait and statistics are theirs. High for the routines, Medium in play.

### TAVERN-102

Windows and tables `q6-*.txt` in `evidence/nav/r2-rom1/`; `q5-win-*.txt` in `evidence/nav/r1-rom1/`.

- References. `R1902` has no rel32 caller and one dword reference, `L11573`, slot `+0x2c` of the child table
  `L10203`.
- Walk. `R1991` goes through the children in list order and calls `+0x2c` of each whose flag `0x20` is clear. The inn's
  own paint `R1935` (slot `+0x2c` of `L09234`) runs only while `view+0x13c` is nonzero and calls `R1311`, which
  calls the view's `+0x30` and then the walk.
- First route. Message `0x402` in `R1808` compares the whole word `campaign+0x3dc` with 4 (`L11612`) and then calls
  the view's `+0x34`: `R0366` calls `+0x2c` and `+0x38` when flag `0x20` is clear.
- Second route. The root view's `+0x2c` is the same walk (`L21728`), so a repaint of the root paints the inn too. Opening
  and closing a panel repaint the root (`R0361`, `R0709`).
- Enter. `R1412` sets `view+0x13c` (`L12096`), calls the show routine (`L23374`) and paints once (`L23375`).
  Leave `R0786` paints once more before it frees the pictures, then clears `+0x13c` (`L23376`) and hides.
- Focus and capture. Show and hide store them in the root view (`TOWN-715`). The painter has no focus or menu argument;
  a panel changes only which route calls it: the word is then not 4 and the `0x402` route stops.

**Confidence.** High for the slot, the walk, the gates and the enter and leave calls. Medium that these two routes are all:
a call of the child's own slot `+0x34` (`L23377`, `R0366`), which also calls `+0x2c`, and a call through a computed
pointer were not searched in the whole image. `L23378`..`L23379` holds five `+0x34` calls: three on the inn view and
two on sound objects.

**Unknown.** The rate of `0x402` in play.

**Amends.** `TOWN-063` (its Unknown on what calls a child's `+0x2c`), `TOWN-414` (the invocation route).

### TAVERN-103

Files `q7-*.txt`, `q9-win-L11541.txt` and `q6-win-R1902.txt` in `evidence/nav/r2-rom1/`.

- Census. The instruction census of `L11536..L23368` and a census of every dword at every byte offset of every section
  give the same 40 references, all inside `R1902`. No table, pointer or neighbouring routine holds an address in the range.
- One-time start. Bits 1, 2, 4, 8 and `0x10` of `L11540` mark each clock and the delay as set. The painter fills them on
  its first paint in the process and never clears the byte.
- What a visit does reset. Enter calls `L07745` for the four series, which stores index 0 and the first picture. Leave
  calls `L11541`, which stores index -1 and picture 0. Both write the series objects, not the static block.
- Effect. The painter compares the stored clocks with `timeGetTime`. After an absence longer than the stored delay the
  first paint of the next visit is already due, so an episode can start at once with a freshly loaded series.

**Confidence.** High for the census and the two reset bodies. Medium for the effect on the first paint, which is composed
and not observed, and for the absence of a bulk write by a computed address.

**Unknown.** The run: EN, enter the inn, wait for a breath or drink episode, leave, wait 20 s, enter again and record the
first two seconds; read `L11536..L23368` before and after the enter.

**Amends.** `TOWN-412` (its Unknown on cross-visit retention).

**Amended.** `TAVERN-125` answers the run line.

### TAVERN-104

Windows `q8-*.txt` in `evidence/nav/r2-rom1/` and `r4-rom1/`.

- Pickers `R1920` and `R1921`: message `0x405` to `view+0x68`, a wrap of the index `view+0xbc` over the count
  `view+0xdc`, slot `+0x14` of the chosen entry with 1, then `R0082`.
- Left press `R1806`: the hit test `R1528` stores nothing outside its frame. `R1807` stores the hit index at
  `parent+0xb8`, refreshes the caption through `R0600` and requests one sound.
- Double click `R1437`: it repeats the hit test. A mercenary cell calls `R1440` when its hire flag is set and
  `R1441` when it is clear. They store 0 through `R1443` and 1 through `R1442`; the hire computes the totals first
  (`R1556`, which stores `view+0x130`, `+0x134` and `+0x138`; `L23380`, `L23381`, `L23382`). The price helper
  `R1557` stores only through its three argument pointers, which are locals of the callers. The search `R1606` under
  the two flag routines stores nothing. A talk cell calls `R0702`, which opens the dialogue `R0695` and, for a nonzero mission word, appends the word to the
  heard list at `view+0x110` (`L23383`..`L23384`).
- Alias. The painter's static block has no reference outside the painter (`TAVERN-103`). The windows hold no store at the
  series' offsets `+0x1dc..+0x29b` of the centre child.
- Indirect effect. The talk opens a panel, so mask 8 of `campaign+0x3dc` stops the inn's `0x402` repaint while it is up
  (`TAVERN-102`, `TOWN-716`). The clocks keep the time, not the pictures.

**Confidence.** High for the bodies in the windows. Medium for the negative: the bodies behind message `0x405`, slot
`+0x14`, `R0082`, the call through slot `+0xc` of `campaign+0x548` at `L23385`, the dialogue builder and the sound
calls were not followed.

**Amends.** `TOWN-414` (its open callees and aliases).

### TAVERN-105

Windows `q9-*.txt` and `q6-win-R0786.txt` in `evidence/nav/r2-rom1/`; array helpers in `r4-rom1/`.

| Call | Object | Effect |
|---|---|---|
| `L23386` | `view+0x74`, button panel | deletes the pictures at `+0x74..+0x8c` (seven) and stores 0 in each |
| `L23387` | `view+0x7c`, centre child | deletes `+0x1d0`, `+0x1d4`, `+0x1d8`, `+0x29c`, `+0x2a0`, `+0x2a4` and stores 0 in each |
| `L23388` | `view+0x7c`, centre child | deletes every sheet of the arrays at `+0x184` and `+0x198`, then sets the sizes of the arrays at `+0x180`, `+0x1a8`, `+0x194` and `+0x1bc` to 0 (`L23389`, `L23390`, `L23391`, `L23392`) |
| `L23393` | `view+0x70`, left panel | deletes `+0x78` and `+0x7c` and stores 0 in each |

- Arrays. The helpers `L23394` and `L10210`, called with size 0, free the memory and store 0 in the pointer, the count and
  the capacity.
- Series. `L11541` then runs on the centre child's `+0x1dc`, `+0x20c`, `+0x26c` and `+0x23c` in that order. It deletes
  every picture, frees the pointer array, stores 0 in the pointer, the count, the capacity and the current picture, and
  stores -1 at index `+0x18`.
- None of the five bodies writes the selection, the clocks of `TAVERN-103`, a focus or a capture pointer.
- Among the rest, the leave registers the markers (`L10211`), sends the hires (`L09217`), moves the child `view+0x6c` back
  to `campaign+0xd4` (`L23395`..`L23396`), stops the sounds (`L11542`), empties the arrays at `view+0xc0` and `view+0xd4`, frees
  `view+0xec` and hides the view (`R1228`).
- `R1994` calls `L23386` and `R2326` calls `L23387` first, so a second load does not keep old pictures.

**Confidence.** High: the five bodies and the size-0 arms of the two array helpers are read whole, and the calls are read in the leave routine.

**Amends.** `TOWN-412` (its Unknown on the release of the series).

### TAVERN-106

Windows `q12-*.txt` and `q12-callers.txt` in `evidence/nav/r3-rom1/`; data `experiments/EXP-0641-tavern-unknowns/evidence/campaign-mercenaries.tsv`.

- One site. `R1669` has one caller, `L10124`. It compares the played mission with the main record and calls slot 0 of
  that record or of the matching side record (`R1798`, `R1799`). Each appends the record's reward words to the
  permanent list and empties the reward array. The append `R1797` has only these two callers.
- Before it. When `campaign+0x664`, the main record's `LastMission` (`SAV-1336`), is nonzero and the played mission is a multiple of 10, the arm calls `R0802`, posts
  `0x428` and leaves (`L12196`..`L13769`). No unlock is made there. Otherwise the payment calls come first
  (`L23397`, `L07509`).
- After it. The world map opens (`L23398`). Then `R1411` reads the main record's `AutoGetMission` (`+0x110`):
  - not -1: it hands the value to `R0755`, which loads a chapter above the current one (`SAV-1329`), latches the main
    record and returns 1. The party travels on, `R1414` is not called and no town
    visit lies between.
  - -1: `R1414` runs. A main mission loads the chapter 10 higher; a side mission removes its record and keeps the
    chapter. The party returns to the town.
- A third arm runs when `[L10126]` is above 10. The preserved value is 10.
- Data, EN = RU. Only Mission10 holds `AutoGetMission`, value 20 (`REG-SCN-063`). `REG-SCN-063` also named mission 20; by the
  -1 arm above its end returns to the town. Its nine types are therefore unlocked before the
  journey to mission 20, and the first inn after them is the one after mission 20.

**Confidence.** High for the order, the callers and the arms. Medium for the journey in play: no run was made, and the
mission-failed arms before `L23399` are not described here.

**Unknown.** The run: EN, win mission 10 and read the permanent list (`campaign+0x548+0xb0`, count `+0xb4`) at the world
map; expect nine words before the party starts to move.

**Amends.** `TAVERN-UNLOCK-043` (its Unknown on other routing branches), `REG-SCN-063` (its clause on mission 20).
**Extends.** `MERC-SHELF-002`, `SAV-1336`.

## Talk command and the picture of a candidate (EXP-0744)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-113 | ROM1 tavern: one routine, `R0702`, opens a talk for the middle button and for a double click; a candidate not yet hired uses the same `Unit<id>` sheet as a hired one, and in the cell painter the hired flag adds only a text. | High / Medium | ● active | [EXP-0744](../experiments/EXP-0744-rom1-town-5/EXP-0744.md) |

### TAVERN-113

Windows `evidence/nav/r1-rom1/q5-*.txt`, `evidence/nav/r3-rom1/q5-sheet-draw-tail.txt`, `evidence/nav/r5-rom1/q5-*.txt`.

- Dispatch. `R0702` has two callers: the button release `R0703` (`L07579`) and the double click `R1437`
  (`L07582`).
- Button release. The middle button with a selection at or past the mercenary count (`+0xc8`) calls it. With a mercenary
  selected the middle button opens the biography `inn\mercenary\npc%02d` instead (`L23930`..`L03609`).
- Double click. A cell at or past the mercenary count calls it. On a mercenary the double click hires or dismisses by the
  hired flag (`L23931`..`L23932`).
- `R0702` takes the npc id from `[campaign+0x60c]` and the mission from `[campaign+0x620]`, formats the text name and opens
  the dialogue with `R0695`. A mission of 0 uses the current main mission (`L03601`..`L23385`).
- Mercenary cell pictures. The loader formats the sheet name from the type byte `+0x15b` (`L10121`..`L23933`) for every
  mercenary, with no read of the hired flag.
- Talk cell pictures. Bit 0 of `+0x18c` picks one of two hero sheets by bit 1; otherwise the same `Unit` name is used
  (`L23934`..`L23935`).
- Hired flag. The array `[campaign+0x5d0]` has five reads in the image: `L23936`, `L23937`, `L11491`, `L23931`,
  `L23938`. The one in the cell painter only draws the string at `[L04369]+0x404`, text index 257, centred over a hired
  mercenary's cell (`L23939`..`L23940`). `L23936` and `L23931` choose hire or dismiss. `L23937` chooses the string of
  the button, text index 259 for a hired one and 258 otherwise (`L23941`..`L23942`). `L23938` subtracts the price of each
  hired mercenary from the purse for the money left at `+0x138` (`L23943`..`L23382`).
- Lower left picture. `R0892` draws the composed figure when `+0x18c` has a bit of `0x11` (`L10186`), else the
  `infowindow` picture. It does not read the hired flag either.

**Confidence.** High for the two callers, the picture names and the five reads. Medium that no copy of the hired flag chooses a
picture elsewhere: the search was by the displacement `0x5d0`.

**Extends.** `TAVERN-TALKPIC-016`, `TAVERN-CLICK-019`, `TAVERN-BUTTON-020`, `TAVERN-065`, `TOWN-468`.

## Map inn quests and rewards (EXP-0667)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-046 | No body that offers a delivery quest, a gold reward or a skill-training reward at a map inn is found: 14 rel32 calls of the purse routine, one of the school step and the words quest, reward and deliver in `rom.exe` were searched. | Medium / Unknown | ● active (amended) | [EXP-0667](../experiments/EXP-0667-rom1-goods-inns/) |
| TAVERN-047 | In use arm `L00196` an inn (43..45) or school (49..51) Building meets no branch: its path has no store, message, purse, item or experience call (High); helper effects, a second receiver, scripts stay open (Medium). | High / Medium | ● active | [EXP-0667](../experiments/EXP-0667-rom1-goods-inns/) |
| TAVERN-048 | No map building is a Tavern object: the two direct callers of its constructor are the static `L08104` and the class creator; the exact address of the static occurs only in its init, its exit and session arms 0x37 and 0x38. | High / Medium | ● active (amended) | [EXP-0667](../experiments/EXP-0667-rom1-goods-inns/) |
| TAVERN-049 | No purse call or traced `+0x38` write is traced to a map inn; of 35 kind compares none has 43..45 or 49..51, and 14 compare word `+0x0e` with 0x21, 0x3f or 0x40, a band holding both sets (unread). | Medium / Unknown | ● active | [EXP-0667](../experiments/EXP-0667-rom1-goods-inns/) |

### TAVERN-046

Evidence EXP-0667 `evidence/p2/callsto.tsv`, `evidence/p3-en/`, `evidence/p3-ru/`.

- Strings. Runs of 4 or more printable characters, 8-bit and 16-bit, holding `quest`, `reward` or `deliver` (excluding `request` and `question`) in the executables and libraries of each root: one hit per root, the item name `Quest Documents` in `rom.exe`. The map editor is outside the search. Resource archives are not searched.
- Purse routine `R0449`: 14 direct calls in a linear sweep of `.text`: `L04967`, `L04968`, `L04971`, `L04969`, `L04976`, `L04966`, `L04970`, `L04980`, `L04973`, `L04977`, `L04978`, `L04979`, `L04974` and the uncalled copy `L04975`. The roles of the flag-0 calls are in `ITEM-PURSECALLER-216`; none is a map inn's reward. `L04967`, `L04968`, `L04969`, `L04970` and `L04980` pass another flag and are not read here.
- School step `R0838`: one direct call, `L18910`, in the school train arm (`ITEM-PURSECALLER-216`).
- The same population answers the gold step and the training reward: no increment, payment step, experience amount or spread rule of such a reward was found, because no such body was found.

**Confidence.** Medium: a word search misses a name in a resource or a run-time string, a direct-call census misses indirect calls, direct stores of `Player+0x38` were not censused, and five purse calls are unread. Unknown whether the multiplayer building of the tavern class holds such a routine.

**Amends.** None.

**Amended.** `TAVERN-047` reads the building-entry path for the inn kinds, `TAVERN-048` the Tavern class and `TAVERN-049` the five purse calls, the writes at `+0x38`, the kind comparisons and the resource words. The clauses "not read here" and "not censused" and the Unknown about the tavern class are narrowed there at the grades they state, with the unread populations named there (10 + 39 writes at `+0x38`, 121 immediates, 14 band compares, the maps' own texts); the negative stands at Medium.

**Unknown.** Settle with the original: in a hosted session on a map with two inns, enter one, press each button, return after carrying an item to the other, and record the messages, the purse and the skill values.

### TAVERN-047

Listings of the arm: EXP-0163 `evidence/listing-actor-tick.txt` (`L00196..L02936`), EXP-0455 `evidence/disasm-use-arm-L00009.txt`, both read by `UNIT-STRUCTUSE-137`. Kind names are `structures.reg` rows (EXP-0037 `evidence/reg-structures-rows.csv`): 43, 44, 45 `Inn 1..3`, 49, 50, 51 `Training School 1..3`.

- A type-4 record of kind 0x22 or 0x23 builds a Shop, every other kind a Building (`ALM-CLS-037`, `ALM-127`). The setup copies kind byte `+0x40` to word `+0x0e` (`UNIT-154`).
- Order 0x24 reaches the arm as `AI-STRUCTUSE-306` states.
- The arm looks up a Building near the actor (`L12566`, `L18911`). A zero result jumps to `L12565` (`L18912`).
- `R0214` tests the Shop class record (`L18913`); zero for a Building, `je L18914`.
- Word `+0x0e` is compared with 0x42 (`L18915`, `jne L12564`), with 0x1c (`L18916`, `je L18917`) and with 0x1d (`L18918`, `jne L12565`). For 43..45 and 49..51 the path is `L12564`, `L18919`, `L12565`.
- At `L12565` `L12567` looks up again from `actor+0x10`; zero ends the arm (`L18920`, `L18921`). Byte `+0x40` is compared with 0x0f (`L18922`, `jne L18923`) and 0x10 (`L18924`, `jne L02936`); `L02936` is the arm's exit.
- On this path the calls are `L12566`, `R0214` and `L12567`. In the use arm `L00196` the path for kinds 43..45 and 49..51 holds no store, message call (`L03039`, `L12802`, `R0562`), purse, item or experience call of its own (High; `AI-485` reads the same path for kinds 39 and 40, `AI-484` the 0x42 branch of the arm); the lookup helpers' effects, a nearby second receiver and mission scripts are not excluded (Medium). The path holds no test of the participants dword `server+0x0c`.
- The second lookup is made from a position, so it can return another Building (a well of kind 15 or 16) that stands within the helper's distance of 2 (`UNIT-STRUCTUSE-090`); the well branch then runs.
- The client's use order starts from a class whose `Usable` field is nonzero (`UNIT-STRUCTHIT-138`). Kinds 43..45 and 49..51 are not in the usable set of either root (`UNIT-153`). The order builder `R2084` has one rel32 caller, `L12804` (`evidence/p9/callers.tsv`, kind `call` only), the `town`-cursor arm of the click dispatcher, so a click on an inn building produces no use order on that cursor path. No dword, jump or vtable reference to `R2084` was searched, and the other branches a click on a building reaches were not read.
- Inn buildings do stand on installed maps (`evidence/p7-en/maps.tsv`, `evidence/p8-ru/maps.tsv`): 34 records of kinds 43..45 on 13 EN maps, eight of which state 8, 12 or 16 participants, and 15 records on 9 RU maps.

**Confidence.** High for the arm's instructions on the stated kinds and for the one direct `call` caller. Medium for "in play nothing happens at an inn": the lookup helpers' effects, a nearby second receiver, mission scripts, another client message and a computed or tail-call reference to the builder are not excluded, and the lookup helpers' callees are read at the cited claims' grades (`AI-485`, `AI-STRUCTUSE-306`).

**Amends.** `UNIT-STRUCTHIT-138` (the direct callers of `R2084`; a computed or tail-call reference was not searched). Corroborates `AI-485`, which reads the same arm for kinds 39 and 40 and leaves the same effects Unknown.

**Unknown.** Settle with the original: EN `rom.exe`, hosted session on `Cross.ALM`, walk the hero to an inn building, click it, and compare the cursor, the messages, the purse, the pack and the skill values before and after.

### TAVERN-048

Evidence EXP-0667 `evidence/p5/callers.tsv`, `dwordrefs.tsv`, `tables.tsv`, `listings/w-L18925-multi.txt`; EXP-0246 and EXP-0248 (constructor and creator listings).

- The class record `L18926` (`SHOP-CLS-001`) occurs as a dword at three places, all in the class's own stubs: `L18925` (GetRuntimeClass), `L18927` and `L18928`. The identity test of the use arm is on the Shop record, not on it.
- The constructor `L18929` has two rel32 callers: `L18930`, for the static object `L08104`, and `L18931` in the creator `L18932`. The creator's address occurs once as a dword, in the class record at `L18933`, and has no rel32 caller. The vtable `L10143` occurs in the constructor (`L18934`) and the destructor (`L18935`).
- The exact address of the static occurs at `L18936` (construction), `L18937` (destruction) and in the session arms 0x37 (`L18938`) and 0x38 (`L18939`) (`evidence/p5/dwordrefs.tsv`, four hits). A reference to a field inside the object (`L08104 + k`, such as the `+0x9c` purse word) is a different dword and was not searched.
- Slots 0 to 15 of the vtable equal Building's except slots 0, 1 and 2 (class, destructor, serialize). Slot 5, the tick, is Building's `R0538`; the census holds no other compare of word `+0x0e` or byte `+0x40` within six instructions of its load in `R0538` than kinds 15 and 16 (`evidence/p6/kinds.tsv`, `L18940`, `L18941`); the body was not read whole. Where the table ends is not established.
- The arms resolve the Player by the command's key and call `R1555` and `R1142` (EXP-0249 `evidence/route-listings.txt`, `L08101..L08146`). Neither arm tests the participants word `server+0x0c`.
- The client's producer of 0x37, `R0645`, is called by the tavern open `R1318` (function index `calls.tsv`), which runs for message `0x42b` only while `campaign+0x3dc` is 0 (`TOWN-475`); a map session has 1 there (`SESS-SCREEN-003`).

**Confidence.** High for the dword references, the direct callers and the arms' lack of a participants test. Medium for "no map building is a Tavern": the creator can run from an archive that names the class, and a computed address or a field reference is not seen by an exact-dword scan; the constructor has only `rel32` caller rows (`callers.tsv`, kind `call`). Medium for the client side, which rests on `TOWN-475`'s census and carries the caveats of `SAV-1138` (register-sourced stores of 0x37 and 0x38, 21 unread pushes, the callers of the inn view slot `+0x84`).

**Amends.** `TAVERN-046` (the tavern class). `MERC-CMD-007`: the Unknown about a map-placed Tavern is narrowed to the exact-base scan and the callers named here.

**Unknown.** Whether any client path in a hosted session sends 0x37 or 0x38. Settle with the original: record the session commands while a hosted session is played on a map with an inn.

**Amended.** `SAV-1411` searches the field reference `+0x9c` over `L17261..L18997` and `L16571..L18998` only; the scan of other zones is not done.

### TAVERN-049

Evidence EXP-0667 `evidence/p2/callsto.tsv`, `evidence/p6/`, `evidence/p7-en/`, `evidence/p8-ru/`; EXP-0408 `evidence/r-gold.txt`, EXP-0249 `evidence/route-listings.txt`, EXP-0528 `evidence/w09-human-teardown.txt`.

- The five purse calls `TAVERN-046` left unread. `L04967` (join) and `L04968` (mission entry) pass amount 0 and flag 1. `L04969` is session arm 0x3e (`MISSION-103`). `L04970` is in `L08088`, slot `+0x48` of Humanoid and Human: `server+0x0c` equal to 0 skips it (`L18942`), a nonzero result of the argument's slot `+0x30` skips it (`L18943`), a nonzero result of `R1561` on the object itself skips it (`L18944`); otherwise the Player at its `+0x14` gets the dword at `+0x1c` of the argument, flag 1 (`SAV-959`). `L04980` is in the wrapper `R1029`, which has no caller (`ITEM-PURSECALLER-216`).
- Kind comparisons: 35 compares, subtractions, additions or tests of an immediate with a value loaded at most six instructions before from word `+0x0e` or byte `+0x40` of an object, or with that memory itself (`evidence/p6/kinds.tsv`, 554,587 decoded instructions of `.text`). Of the 35 kind comparisons none has an immediate of 43..45 or 49..51; 14 compare word `+0x0e` with 0x21, 0x3f or 0x40 (`L07389`, `L07390`, `L03733`, `L18945`, `L04120`, `L18946`, `L18947`, `L03735`, `L18948`, `L18949`, `L18950`, `L18951`, `L18952`, `L18953`), a band that contains both kind sets, and whether the object tested there can be a Building was not read (Medium). Older claims place these sites in the party end cull (`PARTY-ENDCULL-026`), the fame and kill sends (`FAME-026`, `HERO-KILL-027`) and the band gate `L12435`. Byte `+0x40` is compared at `L18922`, `L18924`, `L18940` and `L18941` only, with 15 and 16.
- 121 compares, subtractions and additions anywhere in `.text` hold an immediate of 43..45 or 49..51 (`evidence/p6/inn.tsv`); 38 lie in `L17286..L03695`. None of the 121 sites is in `kinds.tsv`. What each compares was not read.
- Writes of 32 bits at `[base+0x38]` in `L17286..L03695`: 45 (`evidence/p6/stores38.tsv`); 39 more lie outside and were not read. Player writes: the constructor `L07367`, the start grant `L07369`, the purse routine `L07371`, the gold drop `L18954`, the shop's `L18955` and `L18956`, the character import `L07310` (`evidence/p9/listings/w-L03852-multi.txt`, with `+0x48` and `+0x54`), the load `L08305`. 26 rows load the base from `+0x158` of an object; `L00178` writes into an element of a collection at `+0xc2b0`; the other 10 were not read.
- Skills: the school step keeps its one caller, and the award sink is a virtual (`HERO-SKILLUP-073`) that no call of the inn path names (`TAVERN-047`).
- Resource words (`quest`, `reward`, `deliver`; Russian stems of reward, task, delivery, errand, quest in cp1251 and cp866) in the text, registry and configuration nodes of every archive in the roots and in loose `.txt` and `.ini` files: 17 rows EN, 21 RU (`words.tsv`). The node paths of the rows name campaign inn, shop, school, briefing, battle and document texts and the mission tips, and item names. No node path names a map's inn. The 7 EN `dialogs.txt` and 12 RU `pattern.txt` hits were not recorded; their meaning is Unknown. Maps' own texts were not scanned.

**Confidence.** Medium: the 14 band compares above, the 121 immediates, 10 + 39 writes at `+0x38`, the maps' own texts and the five purse calls read only in the cited cards are not excluded; a kind read further than six instructions from its compare, a table indexed by the kind, a write of the purse outside the zone or by a block copy, and a Player reached through an unread store are not excluded. High for each purse call's branches.

**Amends.** `TAVERN-046` (unread calls, uncensused writes, resources).

**Unknown.** Questions of a delivery quest, a gold offer and a training reward at a map's inn have no body in this population. The run that would overturn the negative is `TAVERN-047`'s.

## Hire price selector and mounted squads

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-089 | ROM1: no store of 2 to `[L03937]`, which selects the flat hire price 450, was found: nine direct stores write 1 or 0. It is the flag of the "CD" check, not the session mode (meaning Medium), so no session pays 450 (Medium). | High / Medium | ✔ promoted | [EXP-0737](../experiments/EXP-0737-rom1-town-3/EXP-0737.md) |
| TAVERN-090 | ROM1: 16 Humans rows have type 0x13 or 0x15, among them all rows of hired squads 8 and 9; the derive adds 10 to their speed. Computed speeds (Medium): lancers placed on map 71 28, squad 8 28 (27 at level 4), squad 9 29. | High / Medium | ✔ promoted | [EXP-0737](../experiments/EXP-0737-rom1-town-3/EXP-0737.md) |

### TAVERN-089

Censuses `evidence/nav/r1-rom1/q2-abs-L03937.txt`, `q2-dwr-L03937.txt`, `r2-rom1/q2-callers-L23400.txt`; windows
`r1-rom1/q2-win-*.txt`, `r2-rom1/q2-win-*.txt`, `r6-rom1/q2-win-*.txt`; the strings `r3-rom1/q2-asc-*.txt`.

- `R0589` returns 0x1c2 when `[L03937]` is 2 (`L23401`..`L23402`) and the mission ladder otherwise.
- The stores:

| store | value |
|---|---|
| `L23403` | 1 (`L23400`); no call or table entry of `L23400` found |
| `L23404`, `L23405`, `L23406`, `L23407` | 1, in start-up `R0326` |
| `L23408` | the byte 1 (`L23409`), in a catch block |
| `L23410` | 0 (`L23411`), in a catch block |
| `L23412` | 1, when the name read does not match |
| `L23413` | 0: EDI, zeroed at `L23414` and not changed on the path from `L23415` |

- Meaning. Both routines ask for the entry `CD` (`L23416`) and compare a name with `ALLODS` (`L23417`).
  `R2314` runs outside phase 2 and repeats the check (`HERO-213`).
- It is not the session word: `L04211`..`L23418` tests `[L03937]` and `+0x6bc` one after the other.
- The same compare with 2 selects the hero's starting skill 20 (`L23419`..`L03938`), so that arm has no selector
  either.

**Confidence.** High for the nine stores and their values: the instruction census and the search for the address at every
byte offset give the same operand sites. Medium for the flag's meaning, taken from the two strings, and for "no session": a store through a computed address or a block write
over the globals is not excluded.

**Unknown.** The run: EN and RU, start with and without the disc, new campaign, hosted and joined session, read
`[L03937]` at the inn; a value of 2 refutes the negative.

**Amends.** `MERC-PRICE-004`, `HERO-START-039`. **Extends.** `ITEM-DOC-069`: its Unknown on the fresh-campaign value of
this word is narrowed.

### TAVERN-090

Windows `evidence/nav/r2-rom1/q6-*.txt`; tables `evidence/data/mounted-en.tsv` and `mounted-ru.tsv`, which are equal.

- The derive `R0280` adds 10 when the type word `+0xe` is 0x13 or 0x15 (`L23420`..`L23421`), after
  reaction / 5 + 12 and before the load penalty.
- Rows of `Data.bin` Humans (215 rows on each install):

| rows | type | reaction | computed speed |
|---|---|---|---|
| `ManHorse_SwordShield`, `ManHorse_LanceShield` | 0x13, 0x15 | 25 | 27 |
| `NPC08_1`, `NPC08_2`, `NPC08_3`, `NPC08_4` | 0x15 | 30 | 28, 28, 28, 27 |
| `NPC09_1`..`NPC09_4` | 0x13 | 36 | 29 |
| `H_Knight1`..`H_Knight4` | 0x15 | 30, 35, 40, 45 | 28, 29, 30, 31 |
| `M71_HorseLancers` | 0x15 | 47 | 31 |
| `M131_KnightSwordHorse` | 0x15 | 45 | 31 |

- `NPC08_4` carries 467 against a capacity of 431 and loses 1. The other rows stay below their capacity.
- The inn roster `R1555` builds squad types 3..15 from the row `NPC%02d_%d` (`L23422`); the hire commit `R1142`
  uses the same names (`TAVERN-066`). So types 8 and 9 are the mounted squads.
- Placement, reused from the 465-row table of `ANIM-116`: of these rows the campaign maps place only `NPC08_2`, three
  times on map 71, and `M131_KnightSwordHorse`, once on map 131. `M71_HorseLancers` is placed nowhere.

**Confidence.** High for the test, the row types and the reactions. Medium for the speeds: the load is computed from the
rows' equipment with the factors of `ITEM-SCALE-017`, and no running value was read.

**Unknown.** The number the unit card prints. The run: map 71, select a lancer of player "Self" at (52,66) with knowledge
level 2 or more; read the Speed row and the actor word `+0x8c`.

**Amends.** `HERO-SPEED-008`. **Extends.** `MERC-TYPE-001`, `MERC-LEVEL-005`.

## Runs of the original: town rooms, menu, mission 10 to its win (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-125 | EN run: an inn episode left running goes on at once on the next entry. Left while waiting, with a longer absence than the wait, the inn starts an episode within 0.5 s of the entry. The clocks keep their values over the visit to the town. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### TAVERN-125

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 2. Table `evidence/derived/tavern.tsv`, polls of
`L11536..L23368`.

- First exit 0.4 s into an episode of mode 2, 21 s in the town. At the first poll after the entry the mode is 2 and
  the clocks step again; the episode ends 1.7 s later and a new wait of 3229 ms is drawn.
- Second exit during a wait of 3634 ms, 12 s away. At the first poll after the entry the mode is 2: an episode has
  started. It lasts 1.6 s.
- Observed waits: 4192, 3229, 4868, 4211, 3634 and 3419 ms. Two episodes of mode 1 ran 6.5 s, forward and back; mode 2
  ran 1.6 to 2.1 s.

**Confidence.** High for the kept words, as the listing gives. Medium for the times: polls are about 0.15 s apart.

**Unknown.** The full range of the wait.

**Amends.** `TAVERN-103`.

## Runs of the original, set 4 (EXP-0768)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-149 | EN run: with one kind of mercenary the inn's order is the same at each entry. With two kinds the first entry after mission 30 shows clubmen, archers and every later entry of that stay archers, clubmen. | Medium | ✔ promoted | [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md) |
| TAVERN-150 | EN run: a town SAVE made before the inn, after a mission won with three hired men, loads with the men gone and on offer again. Entering and leaving the inn changes no gold. | High / Medium | ✔ promoted | [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md) |

### TAVERN-149

Launches 6 and 8, Plagat. Rows Q21 of `evidence/runs/readings-a.tsv` and `evidence/runs/readings-b.tsv`.

- After mission 20: the mercenary, then the person; two entries in one run and four in the other.
- After mission 30: 780 and 1155 with two persons after them at the first entry; 1155, 780 and the same two persons at entries two to five.
- The persons kept their places.

**Confidence.** Medium: one run with two kinds. The order is the walk of the client's actor map (`TAVERN-ORDER-015`), and the entry builds the actors anew.

**Unknown.** The unit ids at each entry were not read.

**Extends.** `TAVERN-ORDER-015`.

### TAVERN-150

Launch 8, game with three hired clubmen, mission 20 won, Plagat. Rows Q22 of `evidence/runs/readings-b.tsv`.

- The purse shows 5744 before the SAVE, after the LOAD and at both later entries. The offer is 3 of 3 for 520.
- `R1555` ran at each exit of the inn with its fee word `+0x9c` 0, so `R0449` added 0.

**Confidence.** High that the leaving routine pays back the fee word (`SAV-1136`). Medium that nothing is paid after such a LOAD: one save.

**Unknown.** The fifteen flags of the tavern record were not read in the run.

**Extends.** `SAV-1136`.

## The runtime ids of the stock (EXP-0779)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-153 | ROM1: with no earlier inn visit, LOAD or companion the stock after mission 10 has ids 2 to 16 (from the code, no file shows a stock; the inn after mission 10 and the numbers: Medium). A Building frees its id, an undecayed actor does not. | High / Medium | ✔ promoted (branch candidate) | [EXP-0779](../experiments/EXP-0779-last-reads-3/) |

### TAVERN-153

Windows `q3-*` of `evidence/windows.tsv`. `evidence/ids/saves.tsv`: the runtime ids in the 31 files that `EXP-0321` names original-authored.

- **Who frees an id.** Four direct calls of the release `R0868` exist: decay stage 5 (`L06794`), the Building's destructor (`L17022`), the Sack's destructor (`L17021`) and the roster rebuild for hired men
  (`L17020`). The actor's destructor makes none. The allocator `R0936` gives the lowest clear bit.
- **Mission end.** The cull (`L25028` on, `L09062`) deletes every Building, so its id is free again, and every living actor outside the type words 0x21 to 0x3f, whose id stays marked. The kept party members keep object and id.
- **Order in a mission.** Buildings take their ids first, then the placed units, then what is spawned. A new game gives the hero 1. In mission 10 Buildings hold 2 to 19, units 20 to 54, sacks 55 to 58
  (seventeen files and both installs' map records: 18 and 35).
- **After mission 10.** Marked are 0, the party and those of 20 to 54 that did not decay. Two files of mission 20 show it: Buildings on 2 to 19, 33, 40, 55 to 64 and on 2 to 19, 37, 39 to 41, 55 to 62; units from 63 or 65 up.
- **First stock.** Fifteen actors, one of each type 1 to 15 in that order, take 2 to 16; with a companion who took 2 they take 3 to 17. The screen walk goes by bucket (id / 16) mod 17, newest first in a bucket: types 14 to 1 and then
  type 15; with ids 3 to 17: types 13 to 1, then 15 and 14.
- **Later visits.** The exit deletes the stock objects without a release (`L22828`), so each visit leaves 15 more bits marked. Bits freed by Buildings lie below them. After the second mission the first stock takes the 15
  lowest clear ids again; which they are depends on the visits, the decayed bodies and the companions of that play.
- **LOAD.** It takes the marks of the file's objects only (`SAV-1370`), so a LOAD in town makes the next stock start at the lowest number the party does not hold.

**Confidence.** High for the callers, the rule and the ids in the files. Medium that the first visit comes after mission 10 (`TOWN-ROUTE-555`, one EN run) and for the numbers 2 to 16, which no file shows with a stock.

**Unknown.** The ids in one named play after two missions. Run: EN original, new game, mission 10 and mission 20 without a LOAD; read `L06793` and `+0x04` of the 15 stock actors at each inn entry.

**Amends.** `TAVERN-077`, `TAVERN-ORDER-038`. **Extends.** `SAV-1370`, `TAVERN-ORDER-015`.

## Unread routines at L02478 to L15278 (EXP-0787)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-166 | ROM1: the server hires by the row numbers in the client's message. It does not look at the list of men it offered, the mission's offer or the purse, and a row past its price table is read from the memory behind it (Medium: crash). | High / Medium | ● active (branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/) |

### TAVERN-166

Windows `q9-*` of `evidence/windows.tsv`; census `q9-callers`.

- **List.** `R1555`, command 0x37, sets the Building's list to 16 places and sets each to 0. Place 0 stays empty, 1 and 2 are the two engines, 3 to 15 the men. The old pointers are cleared without a delete, so a second 0x37 without a hire or a leave between
  them leaves 15 objects in memory. The men hired before are dismissed and their price is given back (`PARTY-043`).
- **Hire.** `R1142`, command 0x38, takes the first word of the message as the mission and removes it. Row n of the rest is a number of men. A row of 0 is passed over. For the others it reads the price of row n + 1 from the table `L02112`, makes the group and
  builds new men by name. It never reads the list.
- **No test.** The loop runs to the number of words in the message. `R1285` and `R2246` return an address without a compare. Neither the offer of the mission nor the purse is tested here; the sum is taken off the purse at the end.
- **After the hire** places 1 to 15 are deleted and cleared. The leave does the same (`L18988`).
- For the player this shows only with a changed client: the program's own window sends 15 rows.

**Confidence.** High for the list and the missing tests. Medium for the crash: the memory behind the table was not read. Medium that the program's own client never sends a row it did not offer (`PARTY-040`, `PARTY-043` hold the window's side).

**Unknown.** Nothing the question asks.

**Extends.** `PARTY-040`, `PARTY-043`, `TAVERN-153`.

## Unread routines of the town windows, the lists and the menu (EXP-0793)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-196 | ROM1 Inn figure window: a picture is read into a fixed table of 160 by 240 cells and its size is not tested. More pixels than that run past the table's end (effect Medium), fewer leave old cells. All 167 shipped files fit. | High / Medium | ● active (branch candidate, amended) | [EXP-0793](../experiments/EXP-0793-unread-k/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| TAVERN-197 | ROM1 Inn: its windows are made once per run. At each entry its pictures, sounds and lists are made anew and the first cell is chosen. The last figure picture and its name stay, so the same one is not read again (Medium). | High / Medium | ● active (branch candidate) | [EXP-0793](../experiments/EXP-0793-unread-k/) |

### TAVERN-196

Windows `q9-*`; sizes from `experiments/EXP-0138-actor-pictures/evidence/picture-geometry.csv`.

- **Tables.** The constructor's body `L25686` makes two: 16-bit cells for the picture (`+0x70`, `R0744`) and 8-bit cells for the part under the pointer (`+0x74`, `R2032`). Both are 0xa0 by 0xf0. Only the second is cleared. The destructor `L25687` frees both.
- **Read.** `L20570` takes width and height from the file's own header, reads width times height times 3 bytes and writes the cells one after another from the table's start. It compares neither number with the table and does not change the table's own size.
- **More than 38,400 pixels.** The cells go past the table's 76,800 bytes into memory next to it.
- **Fewer pixels.** Only the first width times height cells change. The draw `L20661` always takes 160 by 240, so rows of another width run on and the rest is the old picture.
- **Shipped files.** `graphics\infowindow`: 86 in EN and 81 in RU, every one 160 by 240.
- **Kept name.** The window keeps the name of the picture at `+0x60`, 16 bytes before the table's pointer `+0x70`. The same name again is not read. The class's `InfoPicture` field has 16 bytes too (`REG-PICT-083`), and the copy runs to the zero byte: a name of 16 or more characters reaches the pointer.
- **Item names.** For a flat picture the second table is cleared, so the pointer finds no worn item.

**Confidence.** High for the tables, the read and the shipped sizes. Medium for the effect: what stands behind the table was not read and nothing was run.

**Unknown.** What a picture with more pixels does. Run: EN original with a 320 by 240 `infowindow` picture for one hired creature, open the Inn, choose it and leave.

**Extends.** `TAVERN-065` (its open point on a smaller file), `SESS-340`, `HERO-FIGURE-058`.

**Amended.** ROM1 RU and EN, High for the listed instructions. The outer pair links the existing buffer routines to table L11816.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27638` | Call L25687, then 572860 if bit 0 is set. Return receiver. | pointer L27639 |
| `R2380` | Call R0773 with a trailing zero, install L11816, store stack argument six at +5c, call L25686. | call 480213 |

### TAVERN-197

Windows `q10-*`, `q9-*`.

- **Once.** The root's constructor `R0315` makes the Inn (`R1996`, its one caller). The Inn's body `R1939` makes three inner windows: figure (0x44d), buttons (0x44e), roster (0x450).
- **Entry** `R1412`:
  - the list of hired men and the list of talkers are filled anew;
  - the chosen cell `+0xb8` is 0, or -1 when the first list is empty;
  - the shown hero `+0xbc` is searched anew;
  - four picture series are read: candle 10, cauldron 21, tender 24 and 40 pictures;
  - the button pictures, the middle pictures and the two backgrounds of the figure window are read;
  - the list of heard missions `+0x110` is emptied, then the sounds are read.
- **Leave** `R0786`: the heard missions are entered one by one, the hire message is sent, and all these pictures, series, sounds and lists are freed. The tip box is deleted.
- **What stays.** The figure window's two tables and the kept name (`TAVERN-196`). Neither the entry nor the leave writes them.
- **End.** The destructors run when the root frees its windows: `L25688`, `L25689`, `L25690` and `L25691` for the lists.

**Confidence.** High for the entry, the leave and the one constructor call. Medium for the kept picture: no store to the name was found in the routines read, and an equipped figure with changed things is drawn anew in any case (`SESS-340`).

**Extends.** `TAVERN-ROUTE-031`, `TAVERN-023`, `TOWN-730`.

## Unread routines at L06645 to L16114 (EXP-0802)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| TAVERN-241 | ROM1 hire list: a visit's 15 units are in no world list, so none is ended in use; the hire or the building's end deletes them, a repeated list request leaks them. An outpost's stock is numbers; units are made with the group. | High | ● active (branch candidate) | [EXP-0802](../experiments/EXP-0802-unread-t/) |

### TAVERN-241

Windows `q11-*` of `evidence/windows.tsv`; census `q11-callers`.

- **Made.** Command 0x37 (`R1555`) makes 2 engines and 13 men, gives each the player as owner and a number (`R0936`), and sends them to him. They enter no group and no list of units, so the world's step never meets them.
- **Ended.** The hire 0x38 (`R1142`) deletes all 15 after it has made new units for the men taken. The end of the building (`L18988`) does the same. A second 0x37 before that writes 0 over the pointers and leaves the 15 in memory (`TAVERN-166`).
- **In use.** The hire makes its own units and does not take one from the list. No routine read keeps a pointer to a unit of the list past its end.
- **Numbers.** The end of a unit (`R1136`, `R1130`) does not free its number, and the 15 numbers of a visit are none of the four freed cases of `TAVERN-153`. They come back at the start of a game or at a LOAD (`TAVERN-077`).
- **Outpost.** Its stock is an array of four 16-bit numbers for each entry (`L17269`): what to make and how many. No unit exists until the group is built (`R0432`). The array ends with the outpost.
- **Routines read for this.** Both arrays: `L26533`, `L26534`, `L26535`, `L26536`, `L26537`, `L26538`, `L26539`, `L26540`.

**Confidence.** High: the makers, the hire, both ends of the list and the parts of both arrays were read, with their callers.

**Unknown.** Nothing the question asks.

**Amends.** `MOVE-541`: a further source of numbers that are not given back. **Extends.** `TAVERN-166`, `TAVERN-077`, `TAVERN-153`, `PARTY-043`, `MISSION-266`.
