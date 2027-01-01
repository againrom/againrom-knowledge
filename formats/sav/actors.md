# SAV Unit, Humanoid and Human

[Format reference](format.md) · [Token](token.md) · [Human state](human-state.md)

## Unit programme

`Unit::Serialize` is `R0210`. Each row follows the previous one without
padding. Sources are offsets in the actor unless an indirection is shown.
`list32` and `Count` are different primitives. — SAV-UNITPROG-156

| Order | Wire | Source |
|---:|---|---|
| 1 | Token37 | Base Token |
| 2 | `list32<Effect>` | `+20` |
| 3 | `Count(n)`, `n*u16` | Static route at `+15c` |
| 4 | `Count(n)`, `n*u16` | Dynamic route at `+178` |
| 5 | raw 24 | `+a6` |
| 6 | raw 22 | `+be` |
| 7 | raw 24 | `+114` |
| 8 | raw 64 | `+d4` |
| 9 | raw 180 | Mover at `*(+154)` |
| 10 | raw 148 | Order at `*(+158)` |
| 11 | `Count(n)`, `n*u16` | List at `*(*(this+158)+90)`, inside order serializer `R0199` |
| 12 | u8 each | `+49,+4a,+4b,+4c` |
| 13 | raw 4 each | `+50,+54,+58` |
| 14 | u8 each | `+60,+61,+6c` |
| 15 | Two `objref` operations | `+74,+78` |
| 16 | CString | `+80`, name |
| 17 | u16 each | `+84,+86,+88,+8a,+8c,+8e,+90,+92,+94,+96,+98,+9a,+9c,+9e` |
| 18 | u8 each | `+a2,+a3` |
| 19 | u16 each | `+a0,+a4` |
| 20 | u8, u32, three u8 | `+12c,+130,+134,+135,+136` |
| 21 | u32, u8, u32, u32 | `+138,+13c,+148,+144` |
| 22 | `objref` | `+68` |
| 23 | u8 presence; if nonzero, direct container | `*(+7c)` |
| 24 | u8 presence; if nonzero, direct Spellbook | `*(+140)` |
| 25 | Four u32, then u8 | `+5c,+64,+44,+40,+48` |

Row 10's bytes `0x90..0x93` are Order `+90`, the pointer to row 11's list.
STORE writes its live bits; LOAD replaces it with a fresh list before row 11.
Any saved value, including 0, loads alike. — SAV-1113

The Order constructor allocates that `0x1c`-byte list and stores its address,
or 0 when the allocation fails. STORE dispatches through the word, so a
completed STORE saw a heap address. No other direct store nulls it in the
ranges scanned (Medium). Record `+0x1f7` of a Human with empty Effect and
route lists is this word. — SAV-1391

Speed sits in row 17's `+8c` and in byte `+0a` of the row 9 Mover block. The
traced LOAD bodies do not recompute it, and SAVE writes both live values.
Whether the original re-derives speed after LOAD is Unknown; on one mission-140
pair the derive formula reproduces the saved values. — SAV-1116

On a humanoid the speed effect writes the modifier `+0xd8`, which every effect dispatch zeroes
when it is above 24; on a Unit it writes `+8c` directly, with no bound. — MAGIC-476

The six raw block writes in rows 5..10 total 462 bytes. SAVE first copies
`u8 +14c` into `u32 +148`; this is a local SAVE mutation. Presence producers
emit 0/1 while the load arms accept every nonzero byte. The inventory presence
flag stores no container identity: a preconstructed container receives its
count, references, insertion index and load. — SAV-UNITPROG-156,
SAV-CITYSTORE-516, SAV-DEADLOAD-130

The store arm writes presence 1 whenever `+7c` is non-null, and the
constructor always creates that container, so an actor carrying nothing is
written as presence 1, count 0 and the two tail dwords. Presence 0 is written
only for a null `+7c` (no such route is known; Medium). On LOAD presence 0
leaves the constructor's empty container (index 10000, load 0) and presence 1
with count 0 leaves an empty container with the file's tails; nothing records
which case was read. — SAV-1472

Humanoid appends raw XP24 at `+1cc`, twelve equipment `objref`s at
`+198+4*i` for `i=1..12`, then a Diary `objref` at `+1e4`. Human inherits
that whole programme and adds no bytes in its own store arm. Inventory,
equipment, Spellbook and Diary are separate constructs.
— SAV-HUMAN-043, SAV-CARRY-050 (death-container identity clause partially
retracted; the four mechanisms stand)

The array those twelve references come from is thirteen dwords wide, not
twelve. The Humanoid constructor zero-fills `+198+4*i` for `i=0..12`, then six
dwords at `+1cc+4*i` for `i=0..5`, then `+1e4` on its own — the same three
widths the store arm uses, from one routine. The destructor walks `i=1..12` and
deletes each non-null element, so the index the serializer skips is the index
the destructor skips: element 0 is allocated storage that the load arm never
writes, the store arm never emits and the destructor never frees. It is never
filled either, because the only routine that can place a non-null item there
refuses a slot number of 0 outright. What array indices 1 and 2 hold remains
Unknown.
— SAV-1028, SAV-HUMAN-043, SAV-CARRY-050 (death-container identity clause
partially retracted; worn-slot measurements stand), ITEM-EQUIP-006

A roster record carries one 24-byte stat layout twice, the 22-byte layout once
and the whole 64-byte modifier block, and one routine per layout is both its
write site and its read site. Before the store/load split,
`Unit::Serialize` reaches four fixed spans by adding a literal offset to the object pointer:
`+a6`, `+be`, `+114` and `+d4`. Three helpers serve them, and `+a6` and `+114`
share one. Each helper tests store-or-load, then pushes a single literal length
and calls either the archive's raw span write or its raw span read — `0x18`
for the 24-byte layout, `0x16` for the 22-byte one, `0x40` for the modifier
block. Store and load cannot disagree, and neither arm computes anything.

Under the three-copy layout, `+a6` is the live copy and `+114` the base copy of
one 24-byte stat record, `+be` is the live copy of the 22-byte defence record,
and `+d4..+113` is the modifier block carrying both layouts' modifiers and the
five scalar modifiers. The file therefore holds two records of one 24-byte
layout, `0x6e` apart. The scalar words are stored folded, not raw: the store arm
emits fourteen consecutive u16 from `+84` to `+9e`, then `+a0` and `+a4`, and
the fold's five scalar adds land inside that set.

For a consumer: both forms of the 24-byte layout are in the file. For the
22-byte layout and for the five folded scalars the file carries live and
modifier but no base, so a base is recoverable only by subtraction, and only as
far as the fold is additive — one field of the 24-byte layout is assigned
rather than added and is available only because the base copy is stored. The
spawn adjustment writes the live copies and not the base copy, so live minus
modifier is not in general the base.

The live/base/modifier naming is carried from the actor-layout rows, not
established on the wire; what the wire shows is one helper serving two spans of
one width. What the individual bytes of the 22-byte and 64-byte spans mean
beyond those field lists is Unknown. In the permitted save corpus (90 files, 1,360 actor
records) 14 records in 7 files carry a nonzero modifier damage-kind byte; the 7 files are 4
distinct files (three are byte copies), so these are 8 records from one dated series. All are Humans whose six
damage-kind bytes and six protection words are 100, the output pattern of the one routine that
stores there. Which path produced them is Unknown (`HERO-MODDK-161`).
— SAV-1031, SAV-UNITPROG-156, SAV-CITYSTORE-516, SAV-HUMLOAD-445, HERO-MOD-016,
HERO-MODDK-161, UNIT-CTOR-004, UNIT-GATE-013

Ranged Weapon removal's selector `+b6` is member 16 of live attack `+a6`.
Its to-hit word `+e6` is Modifier members 18..19, and damage bytes
`+f9/+fa/+fb` are Modifier members 37/38/39. Physical-kind 5 `+f4/+f5` are
members 32/33 and `+fe` is members 42..43. Unit serialization transfers
the current spans with literal lengths 24/64; it does not reconstruct those
members from equipment references. The next actual SAVE vector remains
Unknown. — SAV-1180

A city-shape save's roster is measured end to end in decoded-stream
coordinates. One preserved 6,110-byte stream: head `0..75`, Player list
`75..5696`, the Player record `87..5696` whose fixed field run is `94..145`
with `+3c` at 119, two group records at `149..3041` and `3041..4942`, two Human
records at `248..3029` and `3131..4930`, the Player's own raw 32 at
`4942..4974` and its Diary at `4974..5696`. Between the list head and the first
Human there is a Player record and a group record and no count of characters:
membership is the nesting, not a roster object. Each Human's variable-length
parts tile the record with no residue under the programme above.
— SAV-1028, PARTY-ROSTER-002 (its `+0x1c` group-id clause is superseded by
SAV-GRPFLD-060; the three-level roster stands), SAV-UNITPROG-156

The actor Diary reference may resolve to an existing archive object. The
typed LOAD does not establish exclusive ownership; a new object is registered
before its virtual serializer. The bounded actor-method search reaches SAVE
and destruction but no ordinary independent Diary array consumer. — SAV-982,
SAV-984

Actor `+1e4` also equals `+1cc+4*6`. The two selected progress branches lack
a local index<=5 check, so index6 would address the Diary pointer word as a
scalar. Native reach of that index and a resulting pointer change remain
Unknown. It defines neither a seventh skill nor Diary array meaning. — SAV-983

## Scalar meanings

| Runtime field | Wire width | Established meaning |
|---|---:|---|
| `+84,+86,+88,+8a` | 2 each | Body, Reaction, Mind, Spirit |
| `+8c` | 2 | Speed |
| `+8e` | 2 | Actor's own carried weight |
| `+90` | 2 | Derived load: own weight plus half the container's running weight |
| `+92` | 2 | Capacity |
| `+94,+96,+98` | 2 each | Signed health, maximum and regeneration period |
| `+9a,+9c,+9e` | 2 each | Signed mana, maximum and regeneration period |
| `+a2,+a3` | 1 each | Separately saved regeneration remainders, unsigned on reload |
| `+a4` | 2 | Sight radius in 1/256-cell units |
| `+12c` | 1 | Range, including equipment delta |
| `+130` | 4 | Aggregate experience, simulation i32 |
| `+13c` | 1 | Actor stage |
| `+6c` | 1 | Signed timer; countdown while dying |

The archive restores weight, load and sight without recomputation. The named
Unit constructor capacity is based on default Body 30 and stays 300 on that
arm; that is not a general relation to restored Body. The direct weight-delta
helper adds a 16-bit delta and recalculates load. Its 64000 threshold is a
signed compare; a wrapped negative load removes the speed penalty in the
located arithmetic; native acceptance of such loaded values remains Unknown.
— SAV-UNITFLD-049, UNIT-CTOR-004, SAV-635, ITEM-LOAD-005, HERO-SIGHT-007 (amended),
AI-SIGHT-092, SAV-792, SAV-793, SAV-REGENWIDTH-528, SAV-REGENWIRE-532

Capacity `+92` 0 in a Unit survives LOAD and SAVE. The first load change divides by
it at `L19706` before any store, with no test. The Human derive step stores
body × 10 + 1, which is never 0. — UNIT-580

A stored load of 181 with own weight 178 and an empty container can survive
original load/resave; recomputing would destroy that state. Sight is not
restricted to whole cells. Its named constructor gives `0x0500`; LOAD can retain
zero without that becoming a general constructor/default value. — SAV-794, SAV-795, SAV-796
The six Humans whose sight exceeds the stat formula wear an Armor with a scanRange effect of 1: 1781 + 256 = 2037. (SAV-795)

LOAD restores health `+94` and maximum `+96` as stored and SAVE writes them as held; no LOAD step rescales them by the session difficulty. The drawable fill
scales the prototype maximum by the session difficulty, which holds the head value while LOAD's client loop runs; the unit card's figure after LOAD is that
fill, not these words (Medium). In one EN run difficulty words written between SAVE and LOAD were restored by the LOAD, and a Troll.3 made on Easy kept 506 of
506 in the words and on the card (Medium). — UNIT-163, UNIT-164

### Cast fields in original saves

What the original saves for state 13 is Unknown: the 31 labelled original files have no actor in state 13 or 14, and the one
described file with state 13 (sub-phase 7, countdown 9, `+0x64` set) has no proven writer. State 14 is known from
one Teleport cast: sub-phase 5, countdown 6 to 2, `+0x64` set, then action 0 with sub-phase 7 (Medium for the files' origin). By
the program a cast without an item keeps `+0x64` after recovery. — SAV-1755, SAV-1263, UNIT-373

`+0x44` is 0 in a save at every moment of an order's cast: the walk, the wind-up, the recovery and a refusal for mana.
The exception in play is a book order refused at a cell. It leaves the refused Spell's key there until the next cast order, also
through automatic casts, which do not touch the field. The unit's order block stays as it was, but the unit stands in a new Group of order 0. LOAD maps the key to the Spell or to 0. No read routine acts on it
before the next cast order (Medium for the whole program). The file with state 13 holds a nonzero `+0x44` in two mages, each
equal to order `+30` and each the Heal (id 6) of the unit's own book. Such a refusal can leave that Spell. One mage has a cell and no target
in the order, which a single refusal does not give, so whether refusals or another writer made it is Unknown. — SAV-1545 as amended, SAV-1263

In 242 original ROM1 saves, all 25 nonzero `+0x44` keys among 14,975
actor records repeat one state in five files. The hero belongs to slot 1.
Four mages belong to slot 2, three in death stage 3. Slot 1 orders cannot
select those four. Their keys likely came through LOAD. The earlier writer
is Unknown. High for the fields, Medium for that history.
(`SAV-1545` as amended, `SAV-2238`)

## Skills and experience

| Source | Wire position | Meaning |
|---|---|---|
| `+a8+2*i`, `i=0..5` | Bytes 2..13 of raw-a6 | Six u16 levels |
| `+130` | Scalar row 20 | Aggregate XP, simulation i32 |
| `+1cc+4*i`, `i=0..5` | First 24 bytes of Humanoid suffix | Six XP values, simulation i32 |

The level word and XP dword share index i. Initializers and award paths update
them and the aggregate, but LOAD copies all three independently. The word at
`+a6` is not level slot zero. `aggregate=sum(XP)` is not enforced by LOAD. The original programme fixes six slots; extending
the XP tail shifts the following references and requires an external versioned
extension. — SAV-HEROXP-063, SAV-HEROSKILL-064

LOAD keeps a slot whose XP lies above its level's threshold. The next award to that slot adds its gain, at most one step of
the threshold or a fifth of it when `[L00285]+0c` is nonzero, and raises the level by one, once per award (the course of
play after LOAD is Medium). Training itself leaves XP one above the threshold. — SAV-1775

The four primary statistics are stored after modifiers and have no unmodified copy. The modifier bytes `+d4..+d7` hold
the sum of lasting item and effect amounts; a single-use gain is in the word only (`R0843` as the only live producer is
Medium). — SAV-1774

Weapon-borne spell awards use the same fields; no separate item-cast skill or
award-source tag is stored. Progress belongs to the containing Human object,
not its Group position. Player `+34` selects a primary character without
changing other members' shape. — HERO-ITEMSKILL-096, SAV-HEROID-065

## Definition and presentation binding

The restored row byte `+0c` and type word `+0e` are separate selectors. Let
`U=[L08211]` and `H=[L08213]` be Units/Humans array bases.

| Exact loaded class | Definition pointer `+3c` after local serializer return |
|---|---|
| Unit | `U + 48*u8(+0c)` |
| Humanoid | 0 |
| Human | `H + 48*(u16(+0e)<33 ? u8(+0c) : 5)` |

The arithmetic wraps at 32 bits and has no collection-size check. The fixed
Human row-5 branch covers every zero-extended word 33..65535. These branches
do not rewrite the selectors. Class Item has a size-checked lookup; Armor,
Shield and Weapon have an unchecked stride-`0x3c` lookup (see
[Items](items.md#definition-binding)). — SAV-ACTORBIND-544, SAV-1088

Row 0 is not refused. A row-0 Human points at Humans element 0, which has no name
and no parameters (Medium). LOAD reads its name and clears byte `+14c`; the dying-time slot
sees parameter count 0 and returns 8 (Medium for other readers). — SAV-1856

Unit copies lowByte(`+148`) to `+14c`; exact Unit then clears the byte,
Humanoid preserves it, and Human retains a nonzero byte only with a nonnull
definition whose name contains `NPC`. The substring need not start the name;
the suffix preserves values such as 2/255 rather than Booleanizing them.
The dword remains unchanged until later SAVE widens the effective byte into
it. A sender uses the byte to select a separate collection at `L02112`.
Other character modes and full runtime remain outside this local result.
— SAV-ACTORDISPLAY-545

In ROM1 EN and RU this byte is the tavern type. A first SAVE of a hired
siege Unit stores 1 or 2. LOAD clears the effective byte while the backing
dword still holds the old number. The next SAVE writes zero. An NPC hire
retains its type. A zero from a summon or map placement stays zero, even
with an NPC template. The client computes bit 4 from class separately.
Two RU town saves hold the same two siege ids with type zero and both
hire flags set. One also holds two more engines with types 1 and 2.
High for the code and saved fields. Medium for the town sequence and
the uninterrupted paths in play.
(`SAV-1137` as amended, `SAV-2238`, `PARTY-106`)

Archive creation invokes constructors first. Human's creator uses
`R0656("Man_Unarmed",0,0)`; constructor definition/equipment/type setup is
not rerun by the load suffix. Actor `+154/+158` allocation identities are
fresh; their 180/148 bytes come from SAV, and the order helper replaces its
`+90` list. These constructor outputs are not post-load defaults.
— SAV-ACTORCTOR-546

Footprint/domain `+49/+4a`, face/class `+4b/+4c` and mover mask `+5` restore
independently. That mask selects the passability plane. — TERR-PASS-051 (amended, superseded)

The selected post-read hooks do not normalize their consistency.
Stage zero admits key repair in the fresh order object for
`+0c,+10,+18,+20,+28,+30,+68`; hits replace, misses retain raw words, without
class/lifetime checks. Other stages skip that repair. — SAV-ACTORINPUT-547,
SAV-HUMRESUME-460 (reference-repair shorthand superseded by this field-specific
rule)

The repaired list excludes both the pending-order byte `ord+0x08` and the order-progress byte
`ord+0x09`; neither is touched by stage zero's own repair or by any other located LOAD-side
writer, and `Order::Serialize` copies its own fixed-size block through one raw archive
read/write pair, so a saved value at either offset sits unchanged after LOAD. A dying,
not-yet-torn-down actor (signed `+94 <= 0`, stage `+13c != 0`, `+54 != 0x10`) carries `ord+0x08`
confined to `{0x00, 0x0b}` and `ord+0x0c` zero across the permitted archive's own 48 such
records — 59 saves read from 7 of the eleven pinned directories, 4 original and 44 ROM1 resaves
of Againrom-produced/modified documents (`SAV-1059`) — because the per-tick routine's dying
branch never reaches the order machine that would otherwise consume either field, on any dying
tick. A crossing actor is action state `+54 == 1` **and** order-progress `ord+0x09 == 3`
together, not state `1` alone: `MOVE-STEP-040`'s own progress-3 arm is what sets state 1 for a
transit, and state `1` is also the arrival state of two idle-turn order arms at a different
progress value. It carries its own attack-cycle countdown `actor+0x6c` — an actor
field, outside this repaired order-object list regardless — cancelled, not frozen: every
state-`1` tick stores the attack sub-phase `+58 = 0` and never reaches the dispatch span that
reads or advances `+6c`, so a crossing actor's own countdown sits stale through the crossing and
is overwritten, not resumed, at the next charge start. Of the permitted archive's alive
population, 38 state-1/progress-3 (crossing) records exist, and every one carries
`actor+0x6c = 0`: the corpus holds no example of a crossing actor with a live countdown. —
HERO-DYINGTICK-145, HERO-CROSSHOLD-146

A creature's three class-spellbook slot pairs (`ord+0x78`..`+0x8c`, [MAGIC](../magic/casting.md),
`AI-341`) sit inside `Order::Serialize`'s own raw `0x94`-byte span but are not among the
key-repaired offsets above, so LOAD carries whatever the archive stored there unrepaired.
AI-341's two R0169 typed classifications are partially retracted. Its no-writer
inference remains Medium, bounded to the literal-displacement sweep; the two untyped
accesses cannot support it. A carried value equals a hypothetical class-derived rebuild
only while nothing else has changed those slots since spawn (`SAV-1066`).

Exact Humanoid's null definition is not established as safe: its shared Unit
`vt+58` uses `+3c+8` without a local null guard. Exact-class acceptance, loaded
reach and the first frame/move/save chronology remain Unknown.
— SAV-ACTORLIMIT-548

## Mover and first event

Mover `R1348` transfers 180 bytes without field normalization, including
current/desired bytes `+0/+1`, rotation speed `+a`, counter byte `+9d`, active
dword `+a0` and estimate byte `+a4`. Unit passes its `+154` receiver and the
same archive. The selected Unit/Humanoid/Human serializers contain no later
direct replacement of rotation-speed byte `+a`; their virtual/embedded calls
and later Human derive are separate mutation boundaries. — SAV-TURNLOAD-822,
SAV-MOVRATE-866, MOVE-TURN-044

After the transfer LOAD itself reads one mover field: the saved key `+7c` of an
actor with `+13c` = 0, replaced by the new pointer on a map hit. The entry
message then reads `+0`, and `+6/+7` for an actor off the cell centre; the actor
pass reads `+0/+1` and hands over to the order executor, which changes fields
by order kind. No routine read clears the block as a whole. That nothing reads
it earlier, and the order of message and pass, are Medium. — SAV-1819, SAV-TURNLOAD-822

World LOAD rebuilds Player and global actor membership using the same actor
pointers, excluding actor `+4c` mask `0x08`. The insertion helper `R0032`
does not include the creator helper's `+4` assignment. Post-load `actor+24`
uses the base hook; stage zero reaches mover `+7c` reference repair. These
selected bodies provide no unconditional derive-before-read guarantee.
— SAV-LOADREG-878, SAV-LOADHOOK-879

Common tick processes attached Effect `+38` before HP/order admission.
The selected pending-order-10 turn requires positive signed HP, nonzero
`+3c` and its admitted order prefix. Its inactive snap skips the allocated
byte read; an admitted continuous Effect can call actor `+50` first.
Frontend, world, phase and command callbacks precede the selected actor suffix,
so the first actual restored mover event, its value and native timing remain
Unknown. — MOVE-EVENT-060, MOVE-EVENT-061, SAV-FIRSTMOVE-880

A mover saved between cells is restored as saved in the read bodies: step count `+ac`, duration
`+aa`, octant `+ae`, strides `+b0`/`+b1`, next cell `+06` and the Position sub bytes `+4`/`+5`
come from the document. In the read bodies the post-load hooks rewrite only mover `+7c` and Position `+08`; the load
arm's slot `+30` call returns a constant and writes no mover byte. The walk continues the step on
its next walk call, if one is made (Medium). — SAV-1406

The pursuit fields mover `+7c`, `+8a`, `+8c`, `+78`, `+09`, `+74` and `+76` lie inside the 0xb4 mover bytes the
writer stores and the reader restores raw. On LOAD, with actor byte `+13c` zero, `L08765` replaces a nonzero `+7c`
with its identity-map lookup only when the lookup succeeds; a failed lookup, a zero `+7c` or a nonzero `+13c` leaves
the saved value (Medium for the archive calls). In one EN run of an original save written mid-chase, five pursuers'
`+7c` held the victim's new address after LOAD, and for four it was read before their first pursuit pass (SAV-1691, High / Medium).
— SAV-1465, SAV-1691

Because the mover is transferred raw, a document with rotation speed `+a` = 0
terminates the original with an integer divide by zero at `L09136` on the
first turn of an ordinary move. Original Humans carry 15..22 and Units 8..22.
A written mover block needs a nonzero rate. — SAV-1092

Mover byte `+08` is the hostile radius of the guard block, the Wimpy test
and explicit Retreat, and the sight radius. It is restored raw: no post-load
pass found rewrites it. All 1 134 Unit and Human records of the 27 original install
saves hold 5, the constructor value. A document holding another value keeps it
until the mover is rebuilt. — AI-693, AI-BREAK-041, TERR-SIGHT-115

Original restart-slot saves (`game9999.sav`) hold, for
every map-placed Unit record, exactly the Mover the placement builds, and, for the
carried party, the join walk's constructor-state Mover with the derived rate in
`+0x0a`. Both route lists are empty except on one carried hero, whose lists lie
42..50 cells from its cell. — SAV-1213, SAV-1214

Play writers of action references and raw mover and order bytes, as read (code reads of the cited claims, none observed in a save; an absence is bounded by the claim's own population); LOAD keeps each raw except where
the Dead actors section names a map repair:

| Field | Play writers read | Play readers read | Claim |
|---|---|---|---|
| Unit `+44` | order reception stores the Spell; both cast setters move it into order `+30` and store 0; a refused scroll, the constructors, the destructor, a hero's import, the mission end and a LOAD without a map store 0; a refused book order at a cell leaves it set | the reception and the two setters (Medium for no other) | SAV-1545 as amended |
| Unit `+60`, `+61` | kind-9 install copies order `+3c`/`+3d`; caster wrapper from its arguments | phase-0 admission, release | SAV-1546 |
| Mover `+72`, `+82..+89` | step-entry and claim routines copy Position cell and sub-cell bytes | `+72` read; `+82..+89` none in the census | MOVE-240 |
| Mover `+06`, `+70`, `+9c`, `+94`, `+96` | stepper: next cell, own cell, 0; near search: goal and own cell | not established for `+94`/`+96` | MOVE-241 |
| Mover `+0b..+6b` | a 16-entry table: count, kind bytes, two word arrays, and a byte `+0x1c+k` from the argument at `[esp+0x38]` | not established | MOVE-242 No use of this code by the program was found: no relative call or jump and no stored address aims into it. |
| Mover `+03`, `+79..+7b`, `+8e`, `+8f`, `+9e`, `+9f`, `+a5`, `+b2`, `+b3` | none in the census | none in the census | MOVE-243 |
| Order `+10`, `+68` | setters (unread) | group pass: dead test and follow call; `+68` copied with kind 0xf | AI-1146 |
| Order `+16`, `+17`, `+1c..+1f`, `+2c..+2f`, `+34..+37`, `+3e`, `+3f`, `+48..+4b`, `+4d..+4f`, `+5b`, `+64..+67`, `+6c..+6f`, `+72..+77` | none in the census | none in the census | AI-1147 |

### Start state a written mission document needs

Hero control on the first LOAD depends on the document, not on the process
that loads it. A generated mission-10 document without control regained it
when the human participant's subtree took an original resave's values: hero
sub-cell `+4/+5` 128,128, no pending move order, an empty `+0x178` word list,
the hero's 462-byte block after that list and its 19-byte block,
Player body `+57`, group AI `+0x48` and session wire 1400..1415. Player body
`+57` alone and the group's own AI block `+0x48` alone are each individually
insufficient; the remaining hero Token/block/word-list/session subgroup, taken
together, is sufficient. Which single byte within that subgroup decides control
is Unknown. — SAV-1095, SAV-1100. What decides is the hero's sub-cell pair: off the centre the client is given the cell of the mover word +0x06. Within the subgroup only the hero's sub-cell pair matters (SAV-1095).

An AI start state of zeros (post 0,0, 19-byte block `+4` 0, mover `+08/+09`
0,0, group centre and guard radius 0, diplomacy template 0) coincides with an
AI fight at mission start that the original start does not show. Copying the
mission-start original's values removed it. The driver is the actor's own
16-byte personal AI-start record, not its owner's AI group's 12-byte block:
reverting the personal record alone reproduces the fight regardless of the
group's state, and reverting the group alone does not, regardless of the
personal record's state. — SAV-1096, SAV-1101. The field that decides is the post (SAV-1843). Within the record the post decides (SAV-1843).

Of the start fields the tail of the group arm for order 1 reads only the post `ord+0x00`, once the
member has no candidate: a member away from its post, or with a post of 0,0,
gets a move order to the post. The arm does not repair a zero post. That this walk
starts the fight is Medium. The record's 16 bytes are two of the Position, nine of the mover block,
the post, order `+0x14` and `+0x71` and actor `+0x50`; all are 0 where she fought, and which one
decides was not isolated. — SAV-1843. Restored alone, only the post keeps the witch in place.

### Town document and the next mission start

A document stored in the town holds two kinds of actor. A kept actor passed
the mission-end cull: it holds `+0x50` = 0 and `+0x136` = 1 from the cull, and
`+0x6c`, `+0x138`, Mover, Order, both word lists and Diary as the mission left
them. A town-built actor holds Unit constructor values: `+0x50` = 0xb,
`+0x136` = 1, `+0x138` = 0, a constructor Mover and Order, empty lists and a
new Diary. No constructor stores `+0x6c`. The store arm
`L08871`..`L05933` writes none of these fields; the serializers it reaches
through virtual calls were not followed, and `+0x50` and the block were not
censused there. — SAV-1353

| Field | First use after a town LOAD |
|---|---|
| `+0x50` | Join walk regroup stores 0xc before any read |
| `+0x6c` | Tick stores before it reads while `+0x54` = 0 |
| `+0x136` | Read by the active-list walk and attack AI; both producers store 1 |
| `+0x138` | Regeneration reads `clock - stamp`: rate 1 up to 80 ticks, else 3 |
| `+0x154`, `+0x158` | Placement reads Mover word `+0x80`; the walk then installs new Mover and Order |
| `+0x15c`, `+0x178`, `+0x1e4` | No town reader; first mission reader Unknown |

The mission clock restarts at 0, so a kept actor's stamp delays the faster
regeneration rate until the clock passes the stamp plus 80 ticks or the actor
strikes again. — SAV-1354, SAV-1355, SAV-1356, SAV-1357

A turn, a step and the start of a swing store the clock plus their duration at
`+0x138`; a cast stores the clock alone, the constructor 0, LOAD the saved dword.
— UNIT-535, SAV-1355

In a world built with mode 2, the campaign builders (`world+0c` = 0), a kept
actor's Position holds the last mission cell, sub-cell and terrain word at a
town STORE and after a town LOAD. The cull deletes the terrain and writes no
Position, so the terrain word is the deleted terrain's address. In a world
built with mode 0 (`world+0c` nonzero) the cull first re-places each hero,
which stores its cell, sub-cell `0x80`/`0x80` and the live terrain address;
the delete then makes that word stale. The next join walk reads only the
packed cell `+02` against the new terrain, then stores the start cell,
sub-cell `0x80`/`0x80` and the live terrain. The start cell is Player `+60`
when world `+0c` and that word are nonzero (mode-0 worlds only), else an
element of the world `+6c` list, else `0x1e + rand(0x46)` per coordinate.
Medium that no town routine writes the Position before the STORE in a mode-2
world. — SAV-1393

### Client drawable after LOAD

The selected entry state message does not populate every numeric card field.
A non-owned Human outside types 33..63 receives mask `50fb`, preserving
current/max health and mana but omitting primary and combat values. Types
9/24 also take no prototype-stat copy. The subsequent numeric card reads
drawable bytes; local omitted fields retain their existing contents.
Other client writers and first-frame contents remain Unknown. — SAV-1125,
SAV-1126

One external mission-151 SAV and its reported original resave, 546 full-clock
units apart, retain the primary values of five Human candidates matching
owner screenshots by class and maxima. Those primary values differ from
the displayed ones. Screenshots do not identify a unique actor, and an
original resave does not establish a regenerated drawable cache. — SAV-1127

A native mission 151 control and its entry autosave share217 unique nonzero
authored ids with that external/resave pair. External/native primary words,
attack, maximum health, type and definition index match on all 217. Other
actor/member differences remain, including Human+1e4 Diary references and
live scalar values. Five zero-id actors per file are not identity-matched.
Exact member-span coverage is not complete semantic equivalence of all
document records. — SAV-1128

The four selected targets' absorption 200 is a map-script assignment to
actor+c0. Native observations0/10 do not establish a required saved default:
the repeatable setter coexists with delayed temporary casts whose effect
application can invoke Human derive, clear the defence/absorption block and
fold equipment modifiers. The last runtime writer at SAVE remains Unknown.
The separate +be field is defence; the +c0 server field is a word, even
where client projection reads only its low byte. — SAV-1128

The session-entry join sends every tick-list actor, and every dead-list actor
below stage 5, through the actor-state sender with a full mask. The client
state arm creates a drawable for an unknown runtime id whose message passes
the owner, class and `0x4001` tests. The drawable's position is the one the
message names. — SAV-1118

On a local LOAD the start runs one server sub-tick before play and sends this
state inside it. The facing field comes from the current direction byte, not
the wanted one. The first turn message `0x6d` can follow in the actor pass of
the same sub-tick at the earliest (Medium). — SAV-1797

In one EN run nine SAVE and LOAD pairs went on from the next counter with mover bytes equal to those of the unbroken
run, for walking, turning, casting and resting heroes; the turn sent no new 0x6d (SAV-1879, High for these pairs).

A SAVE in the middle of a turn holds the facing reached (mover `+0`) and the facing wanted (`+1`). After the LOAD the turn goes on. An order given before the first sub-tick lets the server facing take one more step of the old turn (the drawn figure does not show it; one man, order behind him); then the man
turns to the new side from where he stands (SAV-2219, High / Medium). Stand Ground or Guard stops him a step on, on the server between two of 16 directions, while the figure keeps its built one; an attack on a man behind him first ends the old turn and its step (one LOAD; SAV-2223, High / Medium).

A party hero dead at stage 2 to 4 gets a new drawable with class byte 0, and its
class is derived from the slots of its body (Medium for the picture). — UNIT-451
A dead fighter hero comes back with class 1, a dead mage hero with class 23. (UNIT-451)

That full mask includes bit `0x8000`, so the owner's Human drawable receives
the saved load word `+0x90` for the sheet's weight row (Medium). — HERO-260

A dead party hero's drawable created by that send takes its class from the
stage the message carries; the SAV holds no drawn class. At stage 1 the
stage arm sets action 6 and the class is 1 for a fighter or 24 for a mage,
whatever the items. At stages 2 to 4 no arm sets action 6, and the
equipment message derives the class from the slots the body still holds;
the teardown has moved the shield and may have kept the weapon. Medium:
other writers of the action byte were not enumerated. — HERO-191

The sender names the Token Position only when both sub-cell bytes `+4/+5` are
`0x80`. Otherwise it names the mover word `*(+154)+06` as a cell centre. An
actor that is still mid-step when the entry send reads it gets its drawable
at the mover cell while the simulation keeps it at its Position. For a
restored actor that is the saved mover cell only if no tick before the entry
send moved it. The pre-entry tick runs when campaign `+0x6b8` is nonzero, and
the number of ticks before the send was not established. Whether the client
shows the drawable was not read. Ordinary move messages add deltas to the
drawable and do not restore an absolute position. — SAV-1119

Mission-141 documents of this project carry three Units with a non-centred
sub-cell and mover word 0, among them map unit 57; unless the pre-entry tick
moves it first, its drawable is created at map cell 0,0 (Medium). None of 76
distinct original-written documents of the owner save tree holds an actor
whose mover cell is more than one cell from its Position (Medium).
— SAV-1120, SAV-1121

The drawable built for such an actor starts in action 0 when its entry message carries
stage 0, whatever the loaded action `+0x54` (Medium). In one foreign-written mission-91
document four casting mages are mid-step with stage 0; their drawables start in action 0 at
their mover-cell centres, two of them one cell from their Positions (Medium).
— ANIM-194, ANIM-195

The entry message replaces the point of an actor off its cell centre by `(cell << 8) + 80h` of the mover's cell; the
actor's own sub-cell is not sent. With stage 0 in the message the new drawable starts there in action 0 (Medium). Its point
and action after the first frame are Unknown. — SESSION-213

## Dead actors and source references

Dead actors leave the owner graph and remain in the exact top-level dead list.
LOAD creates/resolves them through CArchive, then the later manager callback
runs `actor->vt+24`, repairing Position and `+5c,+64,+44,+68,+40` references.
It does not join an authored ALM record or derive actor state. Timer `+6c`,
signed health `+94` and stage `+13c` remain separately restored fields.
— SAV-DEATH-051 (tag-scan counts superseded by SAV-DEADLOAD-124; removal from
the owner graph stands), SAV-DEADLOAD-124, SAV-DEADLOAD-125, SAV-DEADLOAD-126

Health, stage, timer and stamp of a dead body come from its record. The first
decay pass after LOAD may take 1 health and then sets the stage from the result:
below -10 gives 2, -20 gives 3, -40 gives 4, -600 gives 5. When health, after that
pass's own drop, is -10 or more the saved stage stays; a stored health below -10000
is left alone. Mover and Order keys are repaired only at stage 0. — SAV-1837

In an EN run a monster corpse saved at stage 3 or 4 came back at LOAD with its stored health, stage, timer and run id, decayed on by one health per two full ticks, and the next SAVE wrote the advanced tuple (Medium: one run, deaths by a health poke). — SAV-1695

Stage-5 health is not restricted to -10001: the decay consumer retains every
signed value below -10000. Producers of the other observed residues remain
Unknown. Death moves/adopts or drains the old inventory into a Sack and gives
the corpse a fresh container; the saved corpse container is not the Sack
container identity. — SAV-DEADLOAD-127, SAV-DEADLOAD-129, SAV-DEADLOAD-130,
ITEM-DEATH-012 (its unconditional container-identity sentence is retracted;
ITEM-GROUNDMOVE-130 holds both Sack branches)

The worn items follow the carried ones in the Sack, or merge into an equal stack, and an
existing Sack's gold grows by the death gold. — ITEM-256

Unit `+40` is a raw old actor-address key; `+64` is temporary attribution;
`+68` is initially an archive object reference; signed `+48` is an attribution
byte. World lifecycle separately map-repairs `+40/+64/+68`, nulling misses;
no-world LOAD clears `+40`, and `+48` is retained at that boundary. The `+68`
second lookup uses its then-current word, so archive resolution alone does
not prove its survival. Ordinary item-cast completion clears `+64/+68`.
— SAV-908, MAGIC-ITEMKILL-117, ITEM-CASTSTATE-056 (its `+68`-only remap clause
is retracted; the cast lifetime stands)

World lifecycle also repairs `+5c` and `+44` through the old-address map, with
the same miss clear; action `+54`, phase `+58`, countdown `+6c`, `+134..+136` and
the order block are restored raw, and order `+30` keeps its stored word on a
miss. A Spell record enters its old address into that map. The executor replaces
the stored action word on every pass. At order progress 2, before the exit test
passes, a `+64` that restores to 0 is dereferenced at phase 0 or when the phase-5
countdown reaches zero, and the original faults; a weapon-borne cast rewrites
`+64` from the weapon first (Medium; observed at phase 0 only; the phase-5 path
with order `+5c` 0 is Unknown). The rule and its case table are in SAV-1264.
— SAV-1262, SAV-1263, SAV-1264
A save in the wind-up of a scroll cast ends the program after LOAD when the countdown reaches zero: the scroll's Spell has no record and the release reads address 4 (Medium: read, not seen). (SAV-1264)

A book cast saved in its wind-up continues: LOAD restores action `+54`, phase `+58`, target `+5c`,
cell `+60/61`, Spell `+64`, countdown `+6c`, done `+136` and the order, and the countdown runs on.
A cast saved before the wind-up starts from its order fields. In the bodies read, mana is
charged only in phase 0 (Medium for the first pass after LOAD). — SAV-1807

In one EN run a fireball saved with raised arms was released after LOAD at the counter of the unbroken run; one saved
before the raise turned and raised at the same counters and ended one sub-tick earlier (SAV-1880, Medium).

An unfinished cast by stage: a book cast keeps its Spell at `+64` through recovery; a scroll or weapon release stores 0
at `+64` and `+68`. The cut routine `R1380`, called only by two restore sequences, stores 0 at `+64`, `+58`, `+54` and `+50`
and 1 at `+136`, and leaves order `+09` and the countdown. The prologue of a new player order leaves `+64` and `+68` of a
running cast. A death leaves the Spell of a book cast, but returns a scroll in wind-up to the pack and stores 0 in both
words. A scroll's Spell has no record in the file, so LOAD restores 0 for it (Medium). A script's temporary caster is
not saved (Medium). — SAV-1771
LOAD of a save made in a scroll's wind-up ends the program at the end of the countdown (Medium in play). (SAV-1771)

The countdown `+6c` falls by 1 per actor tick in the wind-up (phase 5), in the recovery (phase 7) and between death
stages. Completion `+136` is 0 from the start of a cycle to the end of recovery, then 1. LOAD tests neither byte.
— SAV-1773

LOAD keeps `+8e`, `+90` and the modifier object as stored and runs no equip
routine (Medium); the first derive and a later weapon or shield removal start
from the stored values. — HERO-170, HERO-171
Removing a worn weapon after LOAD lowers `+0x8e` and `+0x90` by its weight; the speed stays unless the quotient of load by capacity changes. (HERO-171)

A Human the map places starts with `+8e` = 0 from Unit init. Each equip adds
the worn item's `+4a` after storing the slot and each removal subtracts it; a
pickup adds 0. The first STORE of the mission therefore holds the sum of the
worn items' `+4a` (Medium that every worn item arrives through equip).
— HERO-194
In the 31 saves the original wrote every living Human's `+0x8e` equals the sum of the worn items' `+0x4a` (351 of 351). (HERO-194)

After LOAD the stored `+90` is read by the weight-delta helper, which derives
only when `load/capacity` changes, and by the compact sender; the first derive
or weight change rewrites it. In 107 corpus SAVs without `Againrom` state
records, 216 of 1,382 Humans hold a `+90` that equals neither form of the
derive's load. — SAV-1378

The derive writes the mana maximum `+9c`, as do its modifier fold (also called
from a second site), the init and `L17042`, whose caller and role were not
identified; both archive arms copy it. Whether any other routine writes it is
Medium. — SAV-1380

Every actor constructor builds an empty container at `+7c`. LOAD with
presence 0 skips the container body and keeps that container, so the next SAVE
writes presence 1, count 0 and `(10000, 0)`. No Human or Unit in those 107
SAVs has presence 0. — SAV-1379

Actor word `+50`, the AI state, is rewritten at death in two steps. The per-tick routine returns at once for
`+54` = `0x10`; otherwise it stores 0 into `+50` and `+54` on every tick with signed health at or below 0. Teardown
stores `0x10` into both and the actor moves to the dead list. A dying record therefore stores 0 and a dead-list
record outside every group stores `0x10`. LOAD copies the word as four raw bytes with no test, and the post-load
rebind and its direct-call closure hold no operand at `+50`. An actor in a group is appended to the tick list by
World LOAD unless `+4c` bit 3 is set; a dead one with `+54` not `0x10` gets 0 at its first tick, while a dead actor
only in the dead list is never ticked and keeps the loaded value. The one witnessed load is five records, `0xb` in
and 0 out, in one engine-to-original resave lineage. Other values, a grouped dead actor with `+54` = `0x10`, and the
producer of the exception records are Unknown. — SAV-1169, SAV-1170, SAV-1171

Decayed corpses at stages 3 to 5 also hold `10` in both words (stages 4 and 5 Medium). Order `+90` keeps the old address of its
word list at every stage and names no record; LOAD replaces it. — UNIT-403

### Consequence receivers

The selected Unit callbacks `+48/+60/+64` are empty. Humanoid/Human use
`L08088/R1054/R0870`; the latter two keep the source actor as the
receiver of progress slot `+5c ->R0810`. Constructor and vtable provenance
identify these classes. A restored address-map hit or actor type word does
not validate an arbitrary receiver's class or allocation lifetime. — SAV-958

The source callback pair belongs to actor manager `R0427`, after its
admitted actor tick/removal work. Humanoid/Human `+48` can add victim `+1c`
to source-owner Player `+38` and enter notification dispatch. It bypasses that
helper for server `+0c==0`, a nonzero victim class predicate, or negative
source HP. The manager then rereads signed victim `+48` and victim `+40`
for `+60`, without another null/type/health check. Notification callbacks
remain an unresolved mutation boundary. — SAV-959

A `+60` refusal does not necessarily suppress the manager's later accounting.
After it returns, the manager rereads the current source and owner, updates
that Player's selected counter, and calls the Player-owned Diary with the
victim. Missing victim owner or the paired multiplayer/owner gate can refuse
progress while that later Diary operation still runs on the admitted prefix.
Arithmetic and notification cuts limit the joined evidence to Medium;
native awards and first post-LOAD recipients remain Unknown. — SAV-960

Before the current actor's tick, the manager clears nonzero actor `+40` when
the referenced source's `+14` is null. It dereferences that source to make
the check; this is not an allocation-lifetime test. — SAV-962

Before the callback pair, the removed victim's attached-list loop sets each reached
Effect's counter `+42=1` and source `+44=0` before its tick callback. This is
not a global walk of Effects referring to the removed actor. Nested removal,
derived Effect and notification callbacks, actual destruction, full LOAD
ordering and the `+68` second lookup remain open. — SAV-962

### Bounds on enemy card initialization

The selected creation constructors directly omit +138..+13b and
+142..+154. Their embedded helper covers +124..+137; their twelve-dword
clear covers +15c..+18b. The requested allocation is 0x1b0 bytes. These
local extents do not establish the allocator's returned contents or exclude
an intervening writer. Allocation history, saved allocation workload and
first-draw contents remain Unknown. — SAV-1242

Two located writers have other sources: the copy constructor transfers
another drawable, and the character-screen routine transfers values through
a temporary actor into the manager's selected drawable. Their execution
before the first enemy card draw after LOAD is Unknown. — SAV-1244

The named SAVE/LOAD programme transfers four actor primary words and raw
24-byte/22-byte combat blocks. In each of three mission-151 inputs, all 50
Human type-9/24 records owned by another Player have four nonzero primary
words, including the original-created control and original resave. A zero
card does not imply zero actor primary fields in SAV. This is a finite,
exactly parsed input population; it does not establish original defaults
for every save or the runtime drawable values. — SAV-1243

The measured EN/RU executables are byte-identical. No RU save or localized
definition census establishes equal runtime initialization. — SAV-1245

### Terminal decay and the next SAVE

The standing ordinary local decay rule reaches stage 5, health -10001 and
runtime ID 0 (Medium for this conditional composition). Retention through
notification and until SAVE is Unknown; other stage-5 health residues remain
possible. The exclusive direct-write and cursor/no-unlink clauses are
partially retracted. — SAV-1238

The ladder's tests are strict (stage 2, 3, 4 and 5 below -10, -20, -40 and -600), a body
below -10000 is left unchanged, and no class or hero is exempt. — HERO-207

If the actor remains archived with state 5/-10001/0 and intervening archive
operations preserve it, the standing current-field list/scalar STORE contracts
predict those saved values (Medium). The actual original post-decay SAVE is
Unknown. New document ordering, accessor/filter, source-site, mutation and
identity details are partially retracted. — SAV-1239

The standing dead-list LOAD, scalar restoration and rebind contracts predict
the same values from that retained record, conditional on later callbacks
preserving it (Medium). The completed original LOAD and the zero-ID helper
bypass are Unknown here. The new bypass, exact call-site/table-target and
helper-prefix clauses are partially retracted. — SAV-1240

Unit, Humanoid and Human inherit the base scalar wire programme (Medium for
conditional composition). Successful live-death transfer, Hero lifecycle and
EN/RU equivalence are Unknown here. The new table/selector, no-suffix,
predicate-absence, transfer-wrapper and image-equality clauses are partially
retracted. — SAV-1241


The read +20 list archive transfers every element without a spell-kind filter.
For the 113 observed mode-1 attachments, the listed isolated countdown invocation
does not reach expiry. This local result is Medium; all intervening LOAD hooks,
actual tick count and next action remain Unknown. — SAV-1396

A Human's `+0x3c` after LOAD is stored by the Human LOAD body after the Unit tail clears it (`SAV-ACTORBIND-544`, read earlier; `SAV-1421` confirms it and adds the executor gate, High / Medium). For a person of type 33 or more that is Humans row 5: a mage hero then dies in 8 sub-ticks, not 12, and no value of the row is found shown (`SAV-2198`, High / Medium).

### Dead record below stage 5 with health under -10000

The stage routine returns at once for such a record, so its stage and id stay. The routine itself stores -10001 only with
stage 5. The client draws by stage and would keep the frame (Medium). Whether play makes such a record is Unknown; the 30
original files read hold none. — UNIT-375

## Order, mover word `+0x72` and regeneration stamp after LOAD (first game)

- LOAD constructs the Unit and its Order and then overwrites all 148 order bytes. A saved order dword `+0x60` = 1 with
  progress 0 arms nothing; it makes a cast order of kind 8 or 9 repeat (Medium) (SAV-1786).
- No live reader of mover `+0x72` was found but the raw copy into the save (Medium); the next transit start reads speed and cost itself
  (UNIT-429, MOVE-240).
- Actor `+0x138` is stamped by turns, steps, swing starts and cast starts. A cancelled action keeps its stamp, which after
  a swing, turn or step can lie in the future and then gives regeneration rate 1; a cast stamps the clock itself
  (UNIT-430, UNIT-535, SAV-1355).
- In a process that owns the simulation the first executor call after a LOAD comes from the first sub-tick's actor walk,
  not from a post-load hook (SESSION-223, SAV-TURNLOAD-822).
- A hired Human's `+0x6c` in the first SAVE is no constructor value: 0x86, 0x64 and 0 in the three seen; allocator residue
  is Medium (SAV-1785, SAV-1353).

### Two victims and an action in progress

The order's queued victim (order `+0c`) and the actor's active victim (`+5c`) are two saved words. In 31 original files 80 of 1,274
actor records hold two different values: in 58 both words are nonzero (at most 17 name two actors of the file), in 22 only the queued one. The strike install copies the queued word into
the active one. On LOAD a miss clears the active word; the queued word is repaired only for an actor with stage 0, and a miss keeps it.
In these files every nonzero active word names a record. The queued word names none in 41 dead actors and 1 living one.
— SAV-1867 (partially retracted), SAV-1903

Either word may hold the key of a structure. The file marks no kind: LOAD gives every Token, Building included, its new address and maps the word
to it (Medium). No original file read holds such a victim. — UNIT-649. After a LOAD both words name the Building, the swing goes on, and the first strike lands.

The pending order byte 2 occurs in none of the 1,274 records, and mover `+0x98` is 0 in all of them. — AI-1598, AI-1600

LOAD changes neither the health nor the stage of a body. A stage 1 record at -601 to -10000 goes to stage 5 when its saved countdown is out. The
primary hero is set to -50 first. A stage 4 record at -601 to -10000 goes to stage 5 at the first dead-list walk. — UNIT-650

| state in the same files | action `+54` | progress order `+9` | phase `+58` | countdown `+6c` | completion `+136` | records |
|---|---:|---:|---:|---:|---:|---:|
| walk (progress 3); 18 of 44 have a queued victim | 1 | 3 | 0 | 0 | 1 | 44 |
| progress 3, action not yet set | 0 | 3 | 0 | 0 | 1 | 1 |
| strike installed | 3 | 1 | 0 | 0 | 1 | 2 |
| strike, phase 5 | 3 | 1 | 5 | 1 | 0 | 1 |
| strike, phase 7 | 3 | 1 | 7 | 1, 2, 6 | 0 | 3 |

LOAD keeps these scalars as stored; that the strike goes on where it stood is Medium. None of the 31 files holds a cast in progress. One
file without a recorded original mark does (SAV-1263).
— SAV-1869, SAV-1262

## A running action over the mission's end

- First game: the mission's end stores no Order or Mover byte of a kept member. A town SAVE carries his strike, cast or step under way in Order `+9`; the actor's own action words are cleared (SAV-1990, High / Medium, amending SAV-1353).
  A town SAVE after a cast cut by the mission end has Order `+9` 2 (wind-up) or 3 or 0 (walk), an old address in Order `+0x30` and no item in the cast slot. The clause that a waiting scroll always goes back to the pack is retracted: it holds only for a Spell of the same id. (SAV-1990)
- First game: the pending order and the queued target words of a kept member stay in his Order as old addresses, also of deleted objects. Only the actor's own target words become 0 (SAV-1991, High).

## Ten named questions about the first game

- First game, start files of missions 10, 20, 30 and 41 as the original writes them: 29 fields have no origin found; many Unit and Human fields are tied to the map and `Data.bin` only by repeating for one map record and row (Medium). Free for a writer, for no constructor read stores them (Medium): position `+06` of every object; Unit `+bc`, `+bd`, `+12a`, `+12b`, `+6c`; Building Token `+0c` and `+46`; Sack Token `+08`, `+0c`, `+0e`. In the Groups of player 1, `+1c` and AI `+0a`, `+0b`, `+24`..`+2c`, `+44`, `+48` are left from before (writer Unknown). The cost and height planes are not in the file (SAV-2017, High / Medium).

## Script orders while unconscious

After an already fallen size-one member steps at health -9 through 0, SAVE holds zero order and action. The 0x94-byte command still carries the attack victim at +0xc or escort subject and range at +0x10/+0x70, or the own cell at +0 for self or veto. Prepared +8 is zero. (SAV-2225)

## Two scrolls during one wind-up

After the second setter, unit +0x64 still names Spell 1, +0x68 holds item 2 and command +0x30 names Spell 2. SAVE writes only the current hand as an item through +0x68. Missing Spell keys leave zero on the unit and the old command word. The missing records in play remain Medium. (SAV-2226)

## What a second scroll order costs

The first release, or a cut after the action is restored, destroys the second scroll in the hand. After an ordinary release the second Spell stays in the command (SAV-2226).
