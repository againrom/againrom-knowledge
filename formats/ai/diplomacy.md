# Diplomacy

[Reference](format.md)

## Diplomacy matrix

50 × 50 bytes at `session+0xa9c4`, all zero at construction — with nothing written, no unit ever
finds an enemy. Cell `[i][j]` is indexed by `Player+0x04`, stride 50; the engine reads three
bits of it.

| bit | meaning |
|---|---|
| 0 | *i* treats *j* as hostile. This is the only bit acquisition tests. |
| 1 | locked: combat may not turn this pair hostile. Forced on every diagonal. |
| 2 | read (`AND …,0x7`) and unused by any shipped map. |

Column0 stores the low byte of `Player+0x28`, replaced with zero only when
the complete dword equals 2. Row0 marks the slot live. This projection is
distinct from the full-word tests elsewhere: `0x100` produces column0 zero,
whereas `0x102` produces two. — SESS-073

<a id="the-six-writers"></a>

### Named matrix writers

These are distinct entry paths. Registration and the authored map-row writer
have separate callers; native ordering is not inferred from this list.
— SESS-073

| # | when | routine | writes | symmetric? | respects bit 1? |
|---|---|---|---|---|---|
| 1 | map load | `R0128` | the `.alm` type-5 record's sixteen `u16` at file `+0x2c` into columns 1…16 of that player's row (low byte only), then forces the diagonal to 2 | one way | n/a |
| 2 | a player joins | `R0263` | column0 = low byte of control, except full value2 maps to 0; row0 = 1; template selection tests the two column0 bytes for zero; forces diagonal2 — SESS-073 | both | no |
| 3 | a player leaves | `R0264` | row 0 = 0 for that slot | n/a | n/a |
| 4 | a mission join | `R0131` / `R0132` | clones a reference player's row *and* column, allies with it, forces neutrality or 2 between participants | both | no |
| 5 | script action **10** | `R0262` | `matrix[p0][p1] = (v &~ 3) + p2` | **one way** | **no — it clears it** |
| 6 | session command **0x45** | `R0061` | assigns the whole row `matrix[setter][*]` from a `u16` array in the command body, each element `& 7` | **one way** | **no** |
| 7 | a blow landing, or a spell cast | `R0126` | sets bit 0 in both directions, each direction **separately** gated on `(cell & 3) == 0` | both | **yes** |

Writer 7 tests `matrix[attacker][victim]` first and `matrix[victim][attacker]` second, each on its own: a cell that
already holds bit 0 (war) or bit 1 (alliance) is left, and the other cell still gets bit 0 when its low two bits are
clear. A one-way alliance therefore stays allied in its own direction (Medium: the readers of bit 1 were not read) while the struck direction turns hostile.
— AI-1218

The template of writer2 is four bytes at `session+0xa9bc`, initialized to
`{1,1,0,0}`. With that template, relations between different zero/nonzero
classes are hostile both ways; two unequal nonzero bytes select the same
class. The diagonal is forced to 2. Registration calls this routine only
when the session global exists, and map load has a separate later relation
writer. — SESS-073

These local template, live-slot, diagonal and leave operations retain
AI-DIPLO-083, partially retracted for its universal owner interpretation
and unequal-byte hostility rule. Those interpretations do not apply. Native join order remains
Unknown.

### What a change reaches

Writers 1–6 are **bare**: they change the byte and nothing else. The one exception is the
spell-cast entry into writer 7, which rebuilds the caster's group candidate list in the same
instruction stream. Everything else propagates only because a consumer re-reads the cell — which
for the 95.6 % of hostile placements under a group order means the next AI tick, since the
candidate list is rebuilt and re-filtered on every evaluation. **An order already issued keeps
running**: making a faction friendly does not stop a unit that is already attacking, it stops that
unit being re-selected.

### What the script can do with it

Action opcode **10** writes `matrix[p0][p1]`, one direction, clearing the low two bits and then
**adding** `p2`. Nothing clamps `p2`, so a value ≥ 4 carries into the bits above and ≥ 256
truncates in the byte store; shipped maps use only `{0, 1, 2}`. Check opcode **10** reads
`matrix[A][B] & 3` into a script slot — **narrower than the action can write**.

Mutual changes require two action nodes, one for each ordered pair;
one action never updates the reverse relation. — AI-DIPLO-005

For a player loaded from the map, a caster that hooks itself in its own Darkness meets the forced diagonal, so the flip writes nothing (other writers during play are not counted). — AI-984

The cast arm `R0003` is reached by three rel32 calls; two of them pass the actor whose `+0x64` object it runs on and the
third passes its caller's argument (Medium). In the swept `.text` no decoded instruction with a base register addresses
`+0xbbe9..+0xbbed`; the hook's callee `R0126` was not read. — AI-1264

### Persistence and the wire

The matrix is serialised **verbatim** as part of the 2508-byte (`8 + 2500`) sub-object at
`session+0xa9bc`, in the world half of a save, and read back verbatim. Nothing re-derives it from
the map on a save load. Outbound, a changed row is broadcast as message `0xb9` carrying the whole
row widened to `u16`; inbound, session command `0x45` receives a row in the same width. The
relation is byte-wide in the simulation and **word-wide on the wire in both directions**.

The relation is directional: `matrix[A][B]` and `matrix[B][A]` can
differ, including hostility bit 0. Store ordered pairs independently.
— AI-DIPLO-005

The routine `R0293` (called from the session-list cast routine) that lists the units at a cell reads bit 0 of this byte for each unit and drops the units whose bit equals its parameter (`AI-797`).

Bit 1 is one-sided as the loader writes it in 9 ordered player pairs over 4 of the 38 EN maps and in
6 over 3 of the 34 RU maps, 33 of which yield a type-5 record under this parser (`Horror.alm`
yields none). — HERO-XPMAP-204

The experience sink reads bit 1 the other way from acquisition: `matrix[victim][payer]`, the
struck or killed side's row. With bit 1 at `[P][Q]` only, as the loader writes it, a blow by one
of Q's human-class actors on one of P's actors that leaves P's actor at 0 or more health is
refused, and the mirror blow is not; a blow leaving -9..-1 or a kill passes (HERO-XPCELL-202 High,
HERO-XPKILL-203 High / Medium; not observed in the original). — HERO-XPCELL-202

The book-cast school award `R1053` reads the Spells collection row `L05046` of the spell id
(`L16239`); its own body reads no matrix cell, and the sink it calls through `vt+0x5c` is the
reader described above (MAGIC-501, High / Medium). — MAGIC-501
The column getter body returns element 1 of the row's parameter array for the award (MAGIC-608,
High / Medium). — MAGIC-608

A spell kill is credited to the caster recorded at victim `+0x40`; a mage's kill pays the Fire
slot for damage kinds 1..5 (High as code; Medium for the school paid in play). — MAGIC-473
A hero mage's Lightning kill credited after the PointEffect tail pays Air alone (High as code; Medium
in play). — MAGIC-637
An area kill pays the Sphere of the row whose id the area's inner effect holds at `+0xc`; the 28 Spells rows of the EN and RU tables name no Blizzard, and the raw bytes of 139 EN and 42 RU installed files hold no ASCII `blizzard` and no cp1251 буран, вьюга, метель or пурга (High / Medium). — MAGIC-638
A mage's strike kill (a mage whose weapon has no castSpell; a castSpell weapon casts instead) pays the attacker's live kind `+0xbb`: 0 with no worn element, refused by
the sink; a worn kind 1..5 pays Fire (High as code; Medium in play). — MAGIC-639

`World\Data\ai.reg` contributes one value on this path: `[Scanning] MinimalGuardRange`, the floor
of the argument-0 callers on a group's notice radius. The code default is 10; **the shipped file sets 8**. The file has four
records in total and its other scalar, `[Tasker] IntelligentCons` = 15, has no literal anywhere in
the image — nothing reads it.

Each of the five `R0020` calls in the six cast-chain windows centres on the actor's own cell (AI-862, Medium).

## Kill credit byte

The PointEffect tail writes the victim's kill-credit byte from `[[PointEffect+0x48]+0xc]`, which holds the killing spell's id for a payload `R0003` built; a kill credited after the tail pays that spell's own Sphere, not the Fire slot the resolver store gives (MAGIC-517, MAGIC-473, Medium). Whether the tail runs for a Building target, whose byte `+0x40` and word `+0x42` are a selector and a hit-point word, is unread (MAGIC-531). The attack arm scorer reads no spell (AI-1161; Medium that no operand depends on the book). The nine callees that AI-862 lists as unread take no spell cell and count no units on one (AI-1162, Medium); the empty kept list takes the id-28 lookup (MAGIC-568).

An attack order on a Building by a mage whose weapon carries a Spell is not refused by the guard: reach above 1 reads matrix row 0, which has no zero, and the Building's `vt+0x20` is 0. Fire Arrow and Lightning then take max(B+r-5, 0) hit points with r drawn from 0..S; 11 of the 22 Fire Arrow cells of the Humans table with the mage bit can take 0 (the Generator table holds 4 more, 2 with minimum 0) (Medium, `MAGIC-617`). In a run of the EN original, at one Tower with one hero, a main-view click under the attack cursor built the move order `0x16` (High / Medium, `AI-1232`) and two minimap clicks built no order (Medium, `AI-1233`), so no attack order on a Building was received and the weapon Spell did not strike the Tower (Medium, `MAGIC-622`); group and script orders and other Buildings were not tried.

A weapon-borne area release is centred on a copy of the victim's Position record and faces from the caster's cell toward it; the wrapper's point bytes 0 and 0 reach only a null victim (MAGIC-571). A loaded Spell keeps its saved cost word at +0x0c with no refresh found (Medium: the book walk that rewrites `+09` after LOAD is not shown to leave `+0x0c` alone) (MAGIC-574).

In one EN run four book Fire Ball casts by click reached `R0003` with a null target and the clicked cell; the area record was that cell with fine 128, and the stored facing matched the sector rule (`MAGIC-723`, High / Medium). A weapon-borne release and a size-2 target were not observed.

One Fire Ball blast applies to the ground unit and the flier of the target cell (slots `+4` then `+8`, no domain test before the damage), and to a two-cell-wide unit once per footprint cell inside the 3x3 square, each time with base and spread divided by 4 (MAGIC-640, High as code; Medium for shipped classes).

With a fire-key armour worn after a plain sword a blow carries kind 1 (Fire) with the armour's base and spread; taking the armour off keeps them, a plain dagger taken up sets kind 0 and no elemental part, a save and load keep the state, and no routine re-walks the worn items (ITEM-323, High as code; Medium composed).

## Mage slot draw and a computer group's return (first game)

The engage selector's slot draw and the Mind-gated pick `R0393` are reached, over rel32 and dword references, only from the AI pass, so they run only on AI-pass ticks (`AI-1267`, High / Medium). A computer actor with the mage bit, reach below 2 and filled slots draws its slots at each selector call of an AI pass (no known build makes such an actor); under group order 0 the draw stops at the pass that reads the victim dead, under group orders 1, 2, 3 and 5 it can continue at a corpse, and a miss runs `R0393` (`AI-1268`, Medium). The writers found are the class setup at construction, a LOAD and three block re-creations (the carry importer, the join walk and the repair replace the order block with a zeroed one); when the re-creations run, and on which actors, is not read here (`MAGIC-633`, High / Medium; it amends `AI-341`, partially retracted for two accesses of another structure).

When `[L00285]+0x0c` is nonzero (read as a hosted session, Medium), map load gives every nonempty group of a Player whose `+0x28` is nonzero (read as computer control, Medium) an Outpost at the truncated mean member cell, with one entry per member and a countdown of 120 (`MISSION-112`, High / Medium). A felled body is torn down `dyingTime` sub-ticks after death once its health is at or below -10, and then decays through stages 2..5 at one point per two full ticks (`UNIT-214`, High / Medium). When the last member of the group is torn down, the Outpost rebuilds every entry as a new actor at the 121st phase-12 step, seated by a random-then-raster search around its cell; a member whose search fails stays away until the next build (`MISSION-113`, High / Medium).

With a Building victim the swing start runs as for a unit: an invisible attacker's id-15 counter is set to 1 at `L14864` when the Building has an owner, and left when its owner word is 0 (AI-1278, Medium).

Of the shipped weapon spells, Fire Arrow, Lightning and Stone Curse read the target's virtual predicates `vt+0x2c` and `vt+0x34`, its owner and, for Stone Curse, the word `+0xca` at application, and, in the bodies read, no distance or sight; Prismatic Spray's selector ranks by distance and gates by visibility; the transport flight of Fire Arrow and Lightning is unread (MAGIC-645, Medium).

No Effect-class token body read (poison token 8, sight tokens `0xc` and `0x11`, key slot `+0x48`) calls the struck hook, the resolver or DirectDamage directly, and their callees are partly unread; the hook's callers are the resolver, the PointEffect tick and the AreaEffect occupant tail (AI-1276, High / Medium).

PointEffect byte `+0x41` is 1 from both SpellEffect base constructors and `(Spell+0x0a == 0)` from the one builder store `L06026`, is saved and loaded with the effect, and when 0 skips the tick's credit stores and struck-hook call, for a Defensive point spell; the child's resolver path is separate (AI-650, MAGIC-637; MAGIC-643, High / Medium).

A player's click with a nonempty selection under a cast cursor the hover turned into move issues a move order
`0x16` and clears a nonzero armed mode; it issues no cast (AI-1286).

At a cast release the stored target `actor+0x5c` is passed as is; the prelude of the apply tests the target only against null (MAGIC-644; arms of ids 20, 6, 11 read it further, MAGIC-482); what a deleted target does is Unknown.

No read routine rewrites the attackers of a removed or deleted victim (their state, pending order, `ord+0x0c` or `actor+0x5c`); in three code zones no operand of displacement `0x4c` tests the victim's off-map bit 8 and rows 5, 6 and 8 read none, so the next executor pass acts on the raw pointer; seven register loads of that byte in the zones are not followed, and whether a paid scroll is returned is Unknown (AI-1291, Medium). Of the 19 operands of displacement `0xb94`, the four that read the veto matrix lie in the two group scorers; displacements `0xb95..0xba3` and 14 operands outside the AI module were not searched or read. The guard post and cover scans list a domain-3 actor only from cell slot `+4`, and the cover scan has its own `vt+0x20` = 3 rule; the standing scan adds 1 to the distance of a `vt+0x20` = 3 candidate in its first list; the reacquisition and the strike read no domain in their own bodies, so that a melee unit strikes a flier on them is an inference with their callees unread (AI-1292, Medium). The routines holding `L16823` and `L02055`, `R2211` (a copy of arm 3) and `L21342` (a score table fill), are named by no rel32 site, dword or immediate in the image and call no order-3 setter; a computed address is not excluded, so their reachability is Medium (AI-1290; AI-910, AI-1258). A manual cast leaves command state 0xc and pending 0 at its install pass and `ord+0x0c` keeps a held victim until a state-0xc pass; whether that pass runs inside the wind-up is Unknown (AI-1293, Medium). The near search aimed at a zeroed `mover+0x76` searches toward cell 0, 0 and, with no label within 7 rings of it, stores `mover+0x98` = 1 when `actor+0x184` is 0 and no `mover+0x90` (MOVE-292, High / Medium; AI-1112). Under the tail's tests (domain above 0, area id not 0xc or 0x13, nonzero `area+0x3c`, both owners nonzero) a Darkness tail reaching a unit of the caster's owner stores `+0x40`, `+0x48` and the hook fields; the flip writes nothing for a player loaded from the map and is Medium for a joined player; the group gets no hostile candidate; the per-tick cadence is Unknown (MAGIC-653, Medium).

## Group-pass, heal-key, Ghost and cast-approach findings

- Orders 1 and 2 store no command state for a human participant's member without a group target; order 4 stores state 0xc and zeroes `mover+0x7c` only on its arrival or latch pass; in `L06931..L18337` `mover+0x7c` changes only there (Medium for callees outside the arms) (`AI-1294`).
- A refused kind-8 approach stores `ord+8` = 0 and reacquires with `actor+0x50` unchanged; the state arm re-stores kind 8 at the next AI-slot pass (`AI-1296`, Medium).
- A player's book cast zeroes `mover+0x7c` and stores none of the four words the first approach pass writes (`MAGIC-658`, Medium).
- In `R0037`, health 0 takes the wind-down arm: action and state 0; with `+0x13c` = 0 it sets stage 1 and a count, and at the count's end a movement byte above 1 sets health -1000 and, at -10 or below, action 0x10; no executor call lies on that path. Whether a raised Ghost starts with `+0x13c` = 0 and on which tick the routine first runs are unread (`UNIT-224`, Medium).
- A missed or zero blow still records the attacker in the victim's `+0x40` (`UNIT-225`).
- Group LOAD (`L08194`) adds members to a Group whose order it restored, so order 4 is possible there (`AI-1295`, High; other sites Medium).
- The attack and cast paths hold the victim as an object pointer, not an id or index; no read body re-resolves or clears it (`MAGIC-657`, Medium).
- A Teleport scroll used in melee stops the strike action at the use; after relocation `R0044` leaves `+0x54` = 0, state 0xc, pending 0 and progress 2 (`MAGIC-659`, Medium).

A kind-8 target that dies or leaves the map stays an allocated object while the caster holds its pointer, in the bodies
read (Medium). `R1388` deletes an actor through its vtable slot `+4` with flag 1, which reaches `HeapFree` or an
unread branch (`L21484`, `L21486`); its two rel32 sites are the mission-end discard and the group conversion, and
the Group destructor (AI-1111) and the session teardown (SAV-1387) also delete actors and are not censused (MAGIC-660,
narrowing MAGIC-541 and AI-1291). Of seven literal compares of `+0x54` with 0x10 in the AI, actor and step zones, only
the state-3 test of `R0008` stands a state-3 member down on its victim's death; none of the seven routines'
instructions read loads the dead victim's owner `+0x14`; register-held tests and the 18 unclassified health rows are not
excluded (AI-1297, Medium). A 2 by 2 unit's occupy enters its cells row-major up to the first taken slot; a cell without
a record gets plane bit 0x20 from `R1351`, so the computer mage's Heal block lists the unit once per entered cell in
its square; whether a unit placed beside another shares a cell depends on the placing routine (MOVE-087), not read
(AI-1298, Medium). The Prismatic Spray selector's edge gap `R0036` measures a footprint larger than one cell from
its nearest cell: per axis the centre distance less `(n1+n2) << 7`, floored at 0, and the larger axis shifted right 8
plus 1, so a resting candidate gets max(1, Chebyshev distance between the nearest cells) (AI-813 has the per-axis arithmetic;
MAGIC-736 adds the nearest-cell form).

## Relocation return, wait verdict, victim install and facing (first game)

After the kind-0x1a relocation the call `R0059(actor, 0, -1)` (the arguments as MOVE-129 reads the caller) walks the player list, recursing per accepted player (the walk SAV-1390 reads), and returns 0 at its only return; its own stores reach its frame and the record `L00126`; the relocation does not test it, and the unit ends on the payload's destination cell when both footprint checks pass (MOVE-304, High / Medium; amends MOVE-129).

The wait verdict `R0402` is nonzero only for an actor of footprint side 1 whose Player word `+0x28` is 0 (a participant made by the factory or a map-authored 0, AI-633 Medium) and whose `Mover+0x80` is not the cell, before a centred occupant with pending 1 or 4 or an off-centre listed actor leaving the cell; its fallback list is the bit-5 cells with a record of the 3x3 block at the cell, centre first; a refused walk waits for the Move reissue: the group pass runs once per 16 counter values (AI-1092); the actor's AI call is at its slot in that pass (AI-1114); both Medium (MOVE-305, Medium; amends MOVE-132).

The install `R0005` (progress 1, `ord+0x15` 0, action 3, `actor+0x5c` from `ord+0x0c`, no phase store) has one rel32 site, in `R0004`, whose one site is the executor tail; a cycle in progress reaches it, on the paths found, only with a nonzero entry `mover+0x98`, as after a LOAD (AI-1303, Medium).

`R0810`, the seven callees AI-646 and AI-637 left unread and 13 of their callees hold no `0x154` operand; the five writers of `ord+9 = 1` that call `R0041` pass the facing gate; `L06163` (pending order 2) stores `ord+9 = 1` without it (AI-405, which is partially retracted in its opposite gate clause and corrected by AI-455) and is not read here; so a read gated cycle ends with the facing it was installed with; the install at `L06163`, the virtual call at `L04468` and 32 unread callees stay open (AI-1304, Medium; amends AI-646 and AI-637).

After a pickup completes at command state 0xc, the actor acquires through `R0022` at the next group pass that reaches the actor, 1 to 16 ticks later (AI-1092, AI-1114, Medium): hostile candidates on its sight cells and the remembered cell, lowest score kept within reach, then pending 6 or 0xb; with no candidate `ord+0x0c` does not change (AI-642) (AI-1305, Medium).

Script cast actor fields: a script cast actor leaves its builder with `+0x1c` = 0
(High / Medium) and `+0x3c` = 0 at `L06151` (Medium: `R0185` is not read
here; the base register and the call come from `MAGIC-241`); the class setup
store of `+0x1c` is not on its path. — UNIT-236, AI-927

AI pass walk: in `L21782..L21783` per group only the word `+0xb388` (the
safe-mode word of `AI-378`) or the group AI byte `+0x45` gates the group walker,
and no side, owner or Player field is read there; over the rel32 paths that rise
to this pass or stop at an owner with no site or dword (`AI-1267`), an actor
reaches the slot draw as a walked group's member (Medium). — AI-1310

The driver calls the dispatcher directly per Group at sub-tick 6 of 16, Players head to tail and Groups head to tail; `+0xb388`
of the session or the Group AI byte `+0x45` lets a Group through. — SESS-199

Sight map writers: the clear and the stamp have 4 rel32 sites each and the unit stamp routine one, in the standing
acquisition (`AI-983`); at direct-call depth 3 (`AI-718`; executor jump-table targets and the callees' indirect calls
unread, `AI-868`) and over rel32 sites, a target-set strike reaches them only through acquisition or reacquisition
(Medium / Unknown). — AI-1311

Escort heal and mana floor: the escort healer `R0305` tests the protected unit's damage (skipped when a non-zero
floor is at least `+0x9c` + 3), then compares the cost word of the book's id-6 record, not null-tested, with mana
`+0x9a`, not with the floor `+0xa0`; it reads no range or position (AI-1316, High). A refused admission is expected to
repeat the install (AI-1316, Medium; the cadence is Unknown). A book caster makes the school-training call before the
Heal arm's exits if the id-6 table entry is the arm read (MAGIC-682, MAGIC-465, HERO-256, Medium). The type-6 spawner
runs the derive before it stores the owner, so the floor is maximum mana at that derive; the loader's loot setup can
derive again with the owner set, so the floor of a unit with an equipped weapon after load is not shown to be maximum
mana (UNIT-239, AI-968, Medium). Through the three rel32 call sites of the autocasting sender (Ctrl+U and Game Options
send the setting mod 3, signed; the start sends it raw) the human participant's `+0x58` at a new game's start is 50 by
default, and 3..100 only for a registry value of 3..100 (SAV-1675, Medium for other senders and writers).
— AI-1316, MAGIC-682, MAGIC-465, HERO-256, UNIT-239, AI-968, SAV-1675

## First-game cross-references (magic set 3)

Trace output: the turn and script trace flags are read in the world tick and the script machine, and three readers format a line while the fourth passes a buffer built before its window, all sent through `R0443` (AI-1322, High / Medium; the `0x91` record and the reader census are Medium: AI-378, SAV-791). Placed heroes: no rel32 serializer call lies in the map loader and type-6 spawner zone (51 sites; calls through a register or a vtable slot and other senders of the equipment message are outside the census), so that a placed hero's first equipment message comes from another caller is Medium and its order against his first attack is Unknown (HERO-271; MAGIC-426 counts 27 of the 51 sites as -1 or a register mask against 43 here, left Unknown). The cast cue waits the AttackDelay of the drawn class record (MAGIC-693). — AI-1322, HERO-271, MAGIC-693

Trace console: the Alt+I reply prints last and average times and the active and scripted actor counts of the AI driver; Safe
mode and these sums end with the AI session at a mission end, while the trace flags stay with the server. — SESS-235, SESS-236

Cross-machine note: a client caster casting with no target keeps its prior facing in the code read (Medium). — UNIT-245

Cross-machine note: the kind-9 step cell of a slot-drawn Acid Stream or Teleport is two 8-bit adds to the caster cell, so cell 0 with step −1 gives 255; no compare sits between the adds and the order's store, and an Acid Stream whose step cell lies outside 8..size−9 applies no cell (MAGIC-714, High / Medium). — MAGIC-714

Cross-machine note: of the 8 Spellbook constructor sites, 3 allocate only when `+0x140` is 0, 3 allocate on another test (the dword `R0476` returns for slot `0x30`, a positive word `+0x9c`, a nonzero archive byte) and 2 on none (HERO-277, High / Medium; `L21950` is `AI-843`'s, not re-read here). — HERO-277

In one EN run the client caster kept `+0x6c` and `+0x85` from the 0x86 message to the end of action 8 in 2 Fire Ball and 6 Heal casts and for 204 logged frames of Lightning (probe limit reached); a turn before the message in one Fire Ball cast changed both (`UNIT-251`, High / Medium, amending `UNIT-245`).

In an EN run a pickup order word was 0 with the pack strip unscrolled and 1 after one scroll right (Medium: one run). — ITEM-342

The dead-list word `[[L00285]+0x14]+0xc` that Control Spirit and the phase-12 pass `R0860` both test for zero before walking has one writer found in four zones, `L22079` in the game data load `R0119`, which stores the list built by `R0120` or 0 on the arm that skips the constructor (condition unread); that the stored-to object is the session object's `+0x14` target is not read; whether the word is 0 while a mission runs is Unknown (`UNIT-260`, Medium; it amends `MAGIC-539` and `MAGIC-657`).

First-game simulation results that reach this machine: the passes of one pursuit sub-tick (`AI-1351`, Medium); a Building whose damage reaches its HP is not freed in the two bodies read and changes only `+0x42` in the strike body (`UNIT-258`, High / Medium); no play-time Building construction route was found in the sites censused (`UNIT-259`, Medium / Unknown); the dead-list container word has one writer found (`UNIT-260`, Medium); a placed unit with its own start cell is placed at radius 0 (`MISSION-115`, Medium); for Human units built from a Humans row, protection keys 20..25 add with a floor at 0 after each add in order weapon, shield, armor 2..9 (`ITEM-349`, Medium).

Picker B's north/south arm divides dx by dy with no zero test, so coincident centres divide 0 by 0; only the east/west arm replaces a zero divisor (AI-1357).

First-game server-thread launcher: `R0456` has no rel8 entry and no fall-through, so with the whole-file scans no encoded reference reaches it; the group pass runs once per 16 counter values on `R0147` unless a computed address starts the thread (`AI-1380`, High / Medium).

First-game withdrawal list, for a unit with an invisible hero at ring 3 and groupmates of the same Player: the Withdraw test lists the 5 by 5 square around the unit, the hero lies outside it and the forced diagonal relation 2 drops the groupmates; no pursuit end named in the six sites of `AI-POST-097` re-anchors the post (`AI-1383`, High / Medium).

## Bodies, scroll orders, flee stores, near searches and the AI-pass route

- No direct call from the teardown `R0208..L22200` or the decay `R0867` unlinks a dead actor; the world step
  `R0427` unlinks an actor with `+0x54 = 0x10` at `L01926` (AI-719), and in the same pass appends it to
  the dead list at `L01927` (MISSION-185). A Load click over a live session (a live server and screen bit 0) empties the list
  in `R0826` before the file is read, and the LOAD arm refills it (AI-1361, AI-1176, AI-653).
- The direct calls of the teardown from `L04740` to its return include no cell, slot, claim, plane or on-map-list
  routine; callees and virtual targets are unread, so that the claim bits and later slots stay set after an early
  release is Medium (MOVE-332, MOVE-309).
- A Stand Ground setter that replaces pending row 8 or 9 leaves the scroll item in `actor+0x68` and the parked Spell in
  `+0x44`; on the player's path the dispatcher helper `R0014` runs first and may clear `+0x64` and `+0x68` (AI-1360,
  AI-351).
- The near search aimed at a cell whose dynamic plane byte meets the mover mask (the equivalence with terrain closure
  is Medium, AI-943) never labels it; picker A returns the least-labelled cell of the first ring 1..7 holding a label,
  else no route is built (AI-1362).
- The nine register-valued stores to `ord+0x50` left unresolved store 0 in the ten windows read, if callees keep `ebx`
  and `edi` (AI-1363, AI-851). The Wimpy and Withdraw flee routines hold no store with displacement 0x50 in the zones
  searched; their callees are unread (AI-1364).
- Every route found that runs the group tail is the counter route `R0147`; the nine stores of the session mode
  `+0x6bc` are listed, and the value is 2 in a new or loaded campaign, 0 for a network client,
  1 for a host that plays and 3 for a server (AI-1365, MENU-256; Medium for the session names).
  By this value the mission menu disables Save in phases 0 and 1 and offers Load only in phase 2; its Game Options button
  works in every phase (MISSION-183).

## Divergence set rom1-ai-3 findings (first game)

- The executor is entered from the actor tick only. In the rows read whole one pass makes one turn call through its
  pending row's callee and one more through the tail when `mover+0x98` is set; each call stores its own desired byte,
  so a later target overwrites the earlier one (AI-1450).
- Opcode 0x19 stores state 3 with a Building pointer as with an actor. State 3 compares Building `+0x54`, zero after
  construction (later writers not censused), with 0x10 and then stores pending 5 with the Building (AI-1451).
- The Alt+U report counts actors with diplomacy bit 0 toward the requester: the two vtables read as Humanoid and Human
  on one line, other kinds by byte `+0xc` with the row name, xp as the sum of `+0x1c`, then monster and mission totals
  (AI-1452).
- Radius-0 placement fails on any footprint cell whose dynamic or static byte meets the mover mask; the Ghost's mask
  0x44 does not meet the flyer bit 0x80 (MOVE-394).
- For a walker larger than 1 by 1 the wait verdict is always 0, so a blocked next footprint, far corner included,
  re-runs the search; the step's occupy refusal is ignored (MOVE-395).
- Teleport is sent by the cell sender when cast through the dispatcher; the dispatcher selects the unit sender only
  for Spell Target 1, and Teleport's Spell Target is 2 (MAGIC-798).
- The server sends a participant its primary hero first, at creation and first again at mission entry; the client's
  first drawable is not established (ANIM-259).
- Message lines wrap strictly at the rectangle width and keep an over-wide word whole; by MENU-238 and MENU-241 they
  paint before the map view's children (ANIM-260). In town the lines are kept but neither drawn nor aged
  (SESS-247, Medium).
- The spawner's authored defence, absorption and protection words stand until a Human's next derive resets them (when
  that derive runs for the NPC Lord is not established) (UNIT-321). The clause of UNIT-321 that skills lie outside that
  derive is retracted: it overwrites them (UNIT-352). `+0xbe` and `+0xc0` are stored as words, from nonzero bytes only
  (UNIT-323).
- The use and fountain arms take the first Building in list order within two cells, by max(abs dx, abs dy), of the
  actor's cell, shifted by (-1, -1) for the use arm (UNIT-322).

## Divergence set rom1-ai-4 findings (first game)

- Ten call sites found add an actor to the world list, always at the tail: load, join, party record, map spawner,
  `.ini` groups, returns to the map, summons and side fill. No other add was found (Medium) (AI-1470).
- Group arms 1, 2, 3 and 5 reissue a pursuit through a branch that stores order fields only. The static route, its end
  cell and the remembered victim stay, and the next pass outside the stop distance goes on with that route; computer
  mages are Medium. Two other branches choose a target themselves and may release the claimed cell (AI-1471).
- Map load lists players in type-5 record order with the record ordinal as id, except that record 1 can reuse a sole
  existing player. The script group map is read only at four sites of the script binder (Medium) (AI-1472).
  In single player that reused player keeps its Diary across the town and into the next mission (Medium) (UNIT-417).
- The group Move arm does not test for an unwritten member cell: it is 0, cell (0,0), and the walk is reissued to it.
  Whether play reaches this is Unknown (AI-1473).
- Cell traps fire from the footprint occupy for ground domains, on crossings, placement, relocation and teleporter
  arrival; how often is Unknown (MOVE-404).
- A walk keys its stored route by goal cell and a pursuit by victim, both compared only at cell centres outside the
  stop distance. A crossing frees only the near list (MOVE-405).
- A step claims the next footprint before the turn starts and without testing a rival. A reset at a cell centre clears
  the claim outside the current footprint and the turn (MOVE-406).
- The constructors store 0 at the General resistance byte (UNIT-331). Attack types 6 to 9 would read past the six
  resistance bytes; no shipped weapon has one (UNIT-332).
- A hero built without its Humans row is shown as a fighter figure of the chosen sex, drawn from worn items; no store
  to actor `+0x0c` was found (Medium) (UNIT-333).
- A cell has one area layer slot per spell, so a repeated landing replaces its own slot; in the per-cell paint the
  conflict rule runs after the store (MAGIC-808).
- Protection from Fire on a plain creature leaves its Fire Arrow resistance unchanged, before a save and after a load
  (Medium) (MAGIC-809).

## Structures at HP 0 (first game)

- No destruction at HP 0 was found on the paths read. The phase-12 walker itself tests no HP; it calls slot `+0x14` of
  every structure, whose bodies were not read for this. The container's one delete path is its teardown drain
  `L22541`, and only the Building destructor releases the footprint. No detach of an order's target was found; a
  delete through a computed slot is outside the census (UNIT-341).


## Divergence set rom1-ai-6 findings (first game)

- For a centred mover a Withdraw or Wimpy flee cell that clamps onto its own cell starts no search: the walk is called
  with stop 0 and returns first, and the route-failure flag is neither raised nor read there (AI-1510). With that flag
  clear both route lists stay, and the pending walk repeats while no other writer changes it (MOVE-424).
- The idle turn's divisor is the constant 0x8000 the manager's base constructor stores; no other writer was found
  (Medium) (AI-1511).
- A move set during a strike or cast stores pending kind 1 and keeps the progress byte and the pass counter; the
  executor reads the pending kind only after the progress byte is 0. The bytes of a SAVE taken there are Medium
  (AI-1512).
- The script's off-map and placement arms both write the occupant slot of each covered cell up to the first refusing
  cell (MOVE-425).
- The area-effect step precedes the actor walk in a sub-tick and re-derives a layered cell's cost byte at once; a
  domain-1 transit started later in that sub-tick reads it, divided by 4 while a layer stands (MOVE-426).
- The map-wide visibility clear calls the stamp slot of every drawable, structures included; a structure is stamped
  under two guards, the owner row's bit 3 and a nonzero sight word (ANIM-289).
- A placed Human is derived again by load change, weapon change, revive, training, effects and list walks over its
  Player's units, and by skill gain only with a class word in 0x21..0x3f (UNIT-351). The derive replaces all five
  authored skill words with the base words; for that class an experience call before it does the same (UNIT-352).

## Campaign set rom1-campaign-1 findings (first game)

- The turn and script trace dwords of the server block `+0x118` start at 0. The debug console flips them, and a LOAD
  copies all 400 saved bytes over them, so a save can carry tracing on. No read of dwords 2 to 99 was found (Medium)
  (TRIG-216).


## Divergence set rom1-saves-2 findings (first game)

- An unfinished book cast keeps its Spell in `actor+0x64` through recovery, a new player order and a death. A scroll release and
  a death in a scroll's wind-up store 0. The cut routine `R1380` also stores 0 and completion 1 and leaves the order's
  progress byte; only two restore sequences call it. A scroll's Spell is lost by a SAVE (Medium) (SAV-1771).
- The countdown byte `actor+0x6c` falls by 1 per actor tick, at one place in the wind-up and another in the recovery;
  completion becomes 1 when the recovery ends. LOAD tests neither byte (SAV-1773).
- LOAD restores action, phase, target, cell, Spell, countdown and order of a book cast. Saved in its wind-up it counts on to
  its release; saved earlier it starts from its order fields (both Medium) (SAV-1807).
- The Sack message sends the frame byte as the truncated decimal logarithm of the value: 0 for 0 to 9, then one more per
  power of ten, at most 5 at the client. Value 0 relies on a masked processor exception (Medium) (SESSION-211).


## Divergence set rom1-saves-3 findings (first game)

- None of the pursuit callees `AI-350` left unread writes the order's stage, victim or progress (Medium, direct calls to
  depth 6); the approach stores progress 3 when the actor is off a cell centre. The pursuit pass is not reached while
  progress is nonzero (UNIT-427, AI-350).
- An effect's owner pointer survives its caster's death and names an object still allocated on the dead list; that no
  routine clears it is Medium (SAV-1787, MAGIC-454).
- A saved order's dword `+0x60` arms nothing by itself; it makes a cast order of kind 8 or 9 repeat (Medium) (SAV-1786).
- No live reader of mover `+0x72` was found (Medium); the transit start reads speed and cost itself (UNIT-429, MOVE-240).
- The regeneration stamp is set by turns, steps, swing starts and cast starts and is not reset by a cancel (UNIT-430, AI-561).
- In a process that owns the simulation the first executor call after a LOAD comes from the first sub-tick's actor walk
  (SESSION-223).
- The occupy call runs at placement, teleport, script relocation and once per cell entry, not once per step
  (UNIT-428).
- A cell-record key that LOAD cannot map stays as the saved nonzero number (SAV-1788).

A city-hired ROM1 Human's first SAVE has constructor zeros in the mover's motion words, no Diary, and, at Medium, allocator residue in Token `+0x08`, Position `+0x06`, actor `+0x6c`, `+0xbc`, `+0x12a` (SAV-1785, High / Medium).


## Client session word and map view hits (first game)

- Bit 9 of `+0x3dc` belongs to the statistics page: its opening sets the bit and its close clears it (MENU-341).
- The map view hits registered unit and structure rectangles, last registered first, and reads no picture pixel. A
  selection box takes an object when it covers more than half of its rectangle (ANIM-387).
- The word wrapper of the message lines breaks a line only at a space; there is no discretionary hyphen (TEXT-231).
