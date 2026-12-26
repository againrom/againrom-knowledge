# Coordination, ticks and cell transitions

[Reference](format.md)

## Seed endpoint and immediate caller

The selected centred zero-radius R0178 static-search tail uses route
count, not the picker's nonzero answer. An admitted substitute equal to the
seed and no substitute both yield zero count from an empty input list. The
caller writes current cell to mover+76, sets+98=1, clears the dynamic list,
then sets+90=1 and returns on current cell==+76. With nonzero static count,
it takes node+8 from actor+164, the resolved end; that branch preserves+98.
The local relation is High; topology replay under declared private services
is Medium. Native actor/order continuation and notification effects remain
Unknown. — MOVE-082

A direct centred zero-radius request equal to current cell exits earlier,
before search and these stores. It preserves prior routes, target/resolved
fields and+90/+98. This local shortcut does not establish native invocation,
later order cadence or final actor behaviour. — MOVE-083

## Coordination between units

The **dynamic block plane is the only channel**, and it carries two things: where units *are* and
where they are *going*.

- **Occupancy.** `R0058` ORs the mover's own bit (`0x40` ground for movementType < 3, `0x80`
  air for 3) over its n×n footprint; `R1332` clears it. The cell is recorded in `mover+0xa6`.
  A dynamic search brackets itself with clear/restore at the unit's own cell so it does not block
  itself.
- **Reservation.** Before stepping, `R0054` reads the next route cell into `mover+0x06` and,
  if it differs from `mover+0x80`, releases the old claim (`R0046`) and marks the new one
  (`R0257`) — on a cell the unit has **not yet entered**. `mover+0x80` is the unit's intended
  cell. The pair is asymmetric: the claim ORs unconditionally, the release skips any cell inside the
  unit's current footprint, so releasing never un-occupies the ground it stands on.
  The claim precedes the facing compare in the same call: a unit that must turn holds its next cell
  from the first turning call, and later turning calls find `mover+0x80` already equal. The wait turn
  and the in-range turn of the walk claim nothing. — MOVE-219
- Every mask includes its own domain's occupancy bit — `0x41` = terrain bit 0 + ground bit 6,
  `0x44` = object bit 2 + bit 6, `0x82` = border bit 1 + air bit 7 — which is why the same predicate
  serves both planes, and why the static search is unit-blind: bits 6/7 are never set on
  `world+0x10000`.
- **Blocked next cell:** a centred ordinary walk chooses a turn-and-return branch or a dynamic
  search through `R0402`; the verdict depends on the requesting actor and the blocker.
  Pursuit has no such verdict branch. An admitted transit continues without a destination-plane
  test, and the occupy can refuse after Position changes. The local branches are High; the
  no-occupant fallback population and later retry cadence remain Medium or Unknown.
  — MOVE-130, MOVE-131, MOVE-132, MOVE-127
- **No priority.** The tick loop (`R0427` → the actor's `vt+0x18`) applies no sort and no
  priority key, and claims land in the shared plane immediately — so whichever unit the loop reaches
  first that tick takes the cell.
- **Formation, conditionally** (`MOVE-FORM-036`; `MOVE-ORDER-023`'s "no formation" is retracted).
  A group Move / Swarm-2 order runs one of two arms. **In formation**, each member is ordered to
  `target + (memberCell − groupCentroidCell)` — the offsets are kept at `ord+0x24`/`ord+0x26` — so
  the destinations differ by construction. **Out of formation**, and for `R0025`'s group
  order 2, every member gets the same loop-invariant cell and spreads only because each one's own
  search fails at the crowded cell and substitutes independently against a plane that already
  carries the earlier movers' claims. Which arm runs is the same gate that decides the group rate
  term — see [group speed gates](rate.md).
- **Formation destination at the map edge** (`MOVE-216`). Each axis is an 8-bit sum of the command
  cell and the offset's low byte, taken modulo 256, then clamped by unsigned compares to
  `world+0x58ee0..+0x58ee3`, each axis on its own. A sum of 0 to 7 goes to the near bound; a sum
  below 0 wraps to a high byte and goes to the far bound (or stays, when the wrapped byte is inside);
  a sum above 255 wraps to a low byte. The stored offsets stay unclamped and no member is refused.


## Tick ordering (`MOVE-TICK-013…017`, `MOVE-ID-016`)

The loop walks a pooled doubly-linked list embedded at `+4` of the manager at `[L00240]`
(12-byte nodes: next/prev/element; CPlex blocks of 10), head→tail. **The order is insertion
history and nothing else** — the family's only insert is AddTail; no sort, no AddHead, no
mid-list insert exists.

```
fresh map:    party first, then the map's type-6 records in record order
              (Humans, Units, Sacks tick here; no Building insert was found)
during play:  death       -> unlink (no hole), actor moves to the dead list *(world+0xc)
              spawn/summon-> AddTail (one sack creator is the actor tick itself)
              garrison    -> unlink;  return to map -> AddTail (loses its old position)
              owner change-> tick position unchanged (only player/group lists move)
save/load:    the tick list is NOT serialized. The stream carries player -> group -> actors
              (each list head->tail); the loader rebuilds the tick list as
                for each player (manager order):
                  for its list (groups in creation order, actors in group order):
                    AddTail, skipping off-map actors (actor+0x4c bit 3)
              => within-group relative order survives; the cross-player interleave does NOT.
                 A save/load cycle can change which of two contending units moves first.
```

The **runtime id** (`actor+0x04`, the SAV head id) is *not* the order: it is the lowest free bit
of the bitmap `L06793`, assigned at insert, freed (and the field zeroed) when a corpse reaches
decay stage 5, reused by the next spawn, and restored exactly across save/load (read back and
re-marked by the head serializer `R0950`). A consumer reproducing contention must keep the
**list**, not sort by id.


## Motion fields and dispatch

Position is `*(actor+0x10)`, Mover is `*(actor+0x154)` and the order block is
`*(actor+0x158)`. Centred means both Position fractions are `0x80`; it does
not mean the turn flag is clear. Motion state and order progress are separate.
— MOVE-125, MOVE-126, AI-417. An exact zero after the Human modifier fold survives the byte copy. Ordinary inputs producing it remain Unknown.

| Owner and field | Width | Meaning |
|---|---|---|
| Position `+00`, `+01`, `+02` | byte, byte, word | Cell X, cell Y, packed `(Y<<8)\|X` |
| Position `+04`, `+05` | byte each | X and Y fractions |
| Mover `+00`, `+01`, `+0a` | byte each | Current facing, desired facing, rotation rate |
| Mover `+a0`, `+9d`, `+a4` | dword, byte, byte | Active turn, admitted turn-call count, recomputed pre-step estimate |
| Mover `+06`, `+70` | word each | Next route cell, source cell of the selected transit |
| Mover `+80`, `+a6` | word each | Target claim, footprint most recently marked by a claim helper |
| Mover `+a8`, `+aa`, `+ac`, `+ae` | word each | Translation rate, transit duration, elapsed calls, direction |
| Mover `+b0`, `+b1` | signed byte each | X and Y strides in 1/256-cell units |
| Order `+08`, `+09` | byte each | Pending order, action progress; progress 3 continues a transit |

The selected stepper `R0054` writes next cell, source cell and the
target reservation before comparing facings. `R0056` either snaps an
inactive arc of at most 32 or applies one rotation-rate step along the shorter
arc, addition on the 128 tie. It recomputes `+a4`, increments `+9d` and clears
`+a0` on equality. For an unchanged heading and nonzero rate, completion takes
one admitted call for the inactive short snap, otherwise `ceil(arc/rate)`.
The exact local law is High. Actor/order gates, new headings and rate producers
prevent an unconditional elapsed-time promise. — MOVE-125

| Entry condition | Local action | Next condition |
|---|---|---|
| Centred, route nonempty, current != desired | Turn and return without a Position step | A later admitted call can start the transit |
| Centred, route nonempty, current == desired | Derive the frozen stride, reset elapsed, take step 1 | Off-centre Position enters progress 3 |
| Dynamic route empty | Call the turn leaf only | Desired, active flag, estimate and Position are unchanged by this path |
| Progress 3 | `R0039` takes one live step | Centred arrival clears progress and skips the pending arm in that invocation |

The empty-route leaf does not maintain the driver's active flag or estimate.
A changed desired heading continues from the current byte while active stays
nonzero. The stop reset copies current into desired without clearing active;
the next short turn can therefore advance by rate instead of snapping.
Whole command-arrival scheduling remains conditional. — MOVE-125, MOVE-107,
MOVE-090, AI-417

## Fine position and boundary calls

`R0047` increments word `+ac`, adds the signed strides to the low 16-bit
fine axes, and compares the resulting cell bytes with the stored cells. For
directions 1 and 5, resulting fractions `0/0` subtract one from fine X modulo
65536. At unsigned `+ac >= +aa`, both fractions become `0x80`; the final snap
does not run another boundary transaction. These local stores and the derived
grid are High; they are not observed runtime timing. — MOVE-126

For a centred straight transit of magnitude `s`, duration is `ceil(256/s)`
calls. Cell-byte change occurs on `ceil(128/s)` for a positive axis and
`floor(128/s)+1` for a negative axis, counting the start call as 1. With equal
diagonal magnitudes, direction 1 uses the negative-axis crossing call and
direction 5 the positive-axis call; the zero-fraction correction aligns the
two axes when `s` divides 128. Translation rate is frozen at the start of the
transit. — MOVE-126, MOVE-RATE-029, MOVE-DIR-034

The speed under that clamp has no lower bound of its own: a Unit's speed effect adds to `+0x8c`
with no floor, and a humanoid's negative derived speed only zeroes the modifier. — MAGIC-476

**Footprint position** (`MOVE-087`). The stored cell is the top-left cell of the `n x n` footprint, with
`n` = actor byte `+0x49`. The fine value `P = (cell << 8) + sub-cell` is that corner. The centre that the
range test, the edge gap and the bearing read is `P + (n-1) * 128` per axis, 16 bits. A step moves `P` by the
step bytes whatever `n` is. A resting mover has both sub-cell bytes `0x80`, so its centre is the geometric
centre of its block. The range test returns 1 when the centre distance minus `((n1+n2) << 7) - 0x100` is at
most `0x180`, else `(v + 0x40) >> 8`; the edge gap subtracts `(n1+n2) << 7`, clamps at 0 and returns
`(v >> 8) + 1`; at rest that is max(1, Chebyshev distance between the nearest footprint cells), and the Prismatic Spray selector measures its candidates this way (`AI-813` has the per-axis arithmetic; `MAGIC-736` adds the nearest-cell form). The Units rows read with `n` above 1 are Catapult, Ballista, Ogre, Troll and Daemon (2) and Dragon (3); 62 Units rows have no value and are read as 1 (`MAGIC-451`, Medium). A spell cast at a target with `n` of 2 or more is placed at `P + (n-1) * 128 - 1` per axis (`MAGIC-449`). Picker B's north/south arm divides dx by dy with no zero test, so coincident centres (code 14, the north edge) divide 0 by 0, while the east/west arm replaces a zero divisor (`AI-1357`). Picker B reads a moving victim's live centre, sub-cell bytes included; its slope is stored as a single and its intercept and ring entries are chopped by `R0279`; the image requests precision 53-bit (persistent setter `L03714`, mask 0x30000; three runtime entries reload 0x27f) and, at four of the 20 call sites of the merge helper `L03753`, 64-bit precision (0x133f; the other 16 push a saved word, `FAME-027`); the native word stays Unknown (`MOVE-230`). For a creature of side 2 at rest the record is its anchor cell with fine 255 on both axes, and a SAVE in the flight holds it. The precision matters only at 24 bits, and then by one cell in rare cases (MISSION-107).

### What the cell-boundary calls do (`TERR-CELLREC-146`, `TERR-FOOTPRINT-147` (amended, partially retracted))

`R0050(map, actor)` and `R0057(map, actor, x, y)` are the enter and the leave of the
map's **cell record**, the per-cell structure [TERRAIN](../terrain/format.md) specifies. Both read the
actor's movement domain through `vt+0x20` and pick a slot from it: domain 1 or 2 uses the record's
`payload+0x04`, domain 3 uses `payload+0x08`. The per-cell entry refuses other
domain values; the detach statement here is scoped to domains 1/2/3. `R0050` reads the
footprint side once (`L05505`) and writes the actor into **every** one of the `n x n` cells it
covers, through `R0458`, one call per cell; each call fails when that cell's slot is already
taken, and one failure stops further iteration without local rollback of earlier
cells or the mover+72/+82..85 caches. Only successful cell entries reach `R0453`,
which recomputes that cell's cost byte and both block-plane bytes from the record — which is where
dynamic bits 6 and 7 come from, and where an area effect reaches the search at all
(`MOVE-AREA-038`).

The former all-or-nothing interpretation is withdrawn. A2x2 footprint can retain
its completed row-major prefix on refusal. The step caller stops its old-cell
detach loop on false but continues the position rewrite, and it does not test
entry's return before the center test. At center, the known dynamic-route cleanup
and progress 3 completion can occur despite a refused destination entry. Local
selected serializers subsequently emit that state; no rollback or next-SAVE
reconciliation is established. The local failure branches are High; later
callback and other-actor effects remain Unknown. — MOVE-127, SAV-CELLFAIL-583,
SAV-CROSSNEXT-585

Entry samples Position cell-X/Y through getters `R0299/R0300` into
caller locals before `R1345`; the domain-1 cost read uses those argument
low bytes. After normal return, the caller explicitly stores mover +72,
+82/+83 from the local cell bytes, then +84/+85 from full-X/Y getters
(`R0165/R0166`, hence Position+04/+05). Full-X/Y are sampled after the
call. Word+72 is that call's AX, not a proved numeric default; the synthetic
`0x1357` cut does not establish a state default. The native local CFG places
the call before every path to these five explicit mover stores.
Successful detach instead directly loads Position+00/+01/+04/+05 into
+86/+87/+88/+89, in that order, after recompute/optional removal. It reloads
actor+10 for each source. Neither sequence establishes callback purity or an
atomic entry snapshot. — SAV-CELLFAIL-583, SAV-CELLLEAVE-584, SAV-1161

**Crossing order and removal** (`MOVE-088`, `MOVE-089`). The release loop, the claim, the position rewrite and
the occupy are one call of the step, so the per-cell recompute runs in the tick of the crossing. A release whose
slot is empty and an occupy whose slot is taken skip that cell's recompute and end their loop. A release that finds no
cell record returns 0, and a domain outside 1..3 recomputes without a slot test. The domain 1 and 2 occupy
builds the cell's trigger caster before its slot test; the taken branch then calls a routine that is one `RET 4`.
No deferred recompute exists in these bodies. The release clears a
non-zero slot whatever actor holds it. Removal (`R0865`) runs the same release loop at the stored
position at once, then clears the claim bits when every release succeeded and the claim cell differs from the
current cell; an empty slot ends it early with 0 and the claim state is left. Whether a caller tests that
result is Unknown.

Two consequences a consumer must reproduce. A unit of footprint side `n` is present in `n²` cell
records while it stands, so anything walking cells finds it `n²` times — that is what makes
`fire_ball`'s footprint-squared divide a normalisation (`MAGIC-FIREDIV-047` (amended and partially retracted in the ledger)). And `R0453`
assigns the dynamic byte from the static byte before rebuilding bits 6 and 7 from the record, so
occupancy written straight onto the dynamic plane for a cell that holds a record does not survive
the next recompute of that cell.

### Occupancy phases

For successful footprint release and entry, with no intervening unrelated
recompute, the source and destination have these distinct slot/plane states.
— MOVE-127

| Phase | Cell-record actor slots | Dynamic plane |
|---|---|---|
| Centred before transit | Current footprint holds actor | Current occupied; next footprint reserved before turning or stepping |
| Before cell-byte change | Source footprint holds actor | Source occupied and destination reserved |
| After cell-byte change | Destination footprint holds actor | Source claim and destination occupancy |
| Centred completion | Destination footprint holds actor | Source-only cells cleared; current footprint retained |

### Cell trap timing

A cell trap is a cell record whose payload byte `+2c` is a spell id other than
0 and `0x1a`. In the step body `R0047` the trap is reached only on its
crossing call c (other routes to the occupy follow; the census of callers is
a rel32 byte scan, Medium), the call whose cell byte changes: Position is
rewritten into the new cell, then the occupy enters each footprint cell and
the domain 1/2 entry builds the temporary caster before its slot test. The
start call and the centring of a finished step enter no trap; the live step's
one other occupy is the `0x1a` relocation block (`MOVE-197`). — MOVE-194

The 0x6b arm does not write the drawn position from Position; the driver
advances it (other client paths that write it were not read). The 0x6b of
call 1 carries facing and duration only; its arm sets the remaining offset to
one cell per moving axis and the count to N without touching the drawn
position, and each 0x401 pass adds remaining/count. When call c's simulation runs, c-1 driver
calls have run: at stride 16 the unit is drawn 112/256 of a cell from the
source centre on a positive axis (c=8, 9 calls left) and 128/256 on a
negative axis (c=9, 8 calls left) for a unit at rest at its centre (Medium,
`MOVE-195`), while Position is already in the destination cell. — MOVE-195

Every crossing enters the whole new `n x n` footprint, so a footprint cell
kept from the old position fires its trap again; the first refused cell still
fires. Standing makes no entry call and leaving calls the release.
Placement, relocation (Teleport), the `0x1a` arrival and the fine-position
setter `L07101` also call the occupy, which enters every footprint cell; a
cell whose `+2c` is nonzero and not `0x1a` builds a caster, subject to the
two unread gate helpers of `MOVE-194`. Relocation writes the destination
centre before it and sends the actor-state projection after it. Where the
client draws a placed unit then is Unknown. — MOVE-196, MOVE-197

Each sub-tick ticks the receiver list `+2c`, then walks the effect list, then
runs the ordinary actor pass, so an effect an ordinary actor appends on tick
R is first visited on R+1 and one a receiver-list caster appends on R is
visited on R. The trap's caster is appended to the receiver list during the
step, holds HP 30 and charge and recovery 1, and first ticks on c+1.
— MAGIC-435, UNIT-169

| Sub-tick | Lightning trap (spell 13) |
|---|---|
| c | crossing call; caster built |
| c+1 | caster phase 0 sends 0x8b, 5 segments; projectile driven on c+1..c+5 |
| c+2 | phase 5 releases a SpellTransport of count 10 |
| c+11 | transport fires, appending its PointEffect |
| c+12 when the transport is the last effect, c+11 when another node follows it; the iterator fixes the successor before the visit (SESS-239) | PointEffect applies DirectDamage; 0x73 sent and applied in that timer step |

The schedule is a Medium composition. A trap spell whose row is not
delivery 2 sends no cast message and its effect is first visited on c+2; a
delivery-2 row other than 13 and 14 counts distance/Speed. Which ids those
are was not read. Over the installed maps' 438 EN and 154 RU cell-entry
records, 25 EN and 21 RU payload values occur, never 14; 26 is the
relocation. Ids 6 and 11 take an unread branch. — MAGIC-433, MAGIC-434

## Centred arrival

`R0039` takes one step and, after a cell-byte change, updates word
`mover+72` from the new cell cost and actor speed. It does not replace the frozen
strides. When both fractions are `0x80`, it zeroes words `+a8/+aa/+ac`, clears
the source claim at word `+70`, zeroes words `+80/+a6`, and frees the whole
dynamic route. The source, next-cell, direction and stride fields retain their
values in this local cleanup. Claim clear excludes the current footprint.
The instruction relation is High; callback purity and reconciliation of a
refused footprint are not established. — MOVE-128, SAV-CROSSNEXT-585

Twelve callees of the step and of the stride start were read: none stores into the
dynamic or the static route list, and the two calls after a failed footprint
test only return. A restored dynamic route therefore ends at the first centre; the
static route stays (Medium for calls below these bodies). — UNIT-557

After cleanup, a current cell record with payload byte `+2c == 0x1a` can
relocate the actor. Payload `+30/+31` supplies the destination. Both dynamic
and static footprint checks must pass. The helper releases the stored
footprint, writes the destination cell with fractions `0x80/0x80`, occupies it,
and calls the order reset and notification. A failed release or occupy does
not locally roll back that Position write. — MOVE-129

The reached reset copies current facing into desired, zeroes actor action
`+54`, writes actor command state `+50 = 0x0c`, stores the current cell in
order word `+00`, clears pending byte `+08` and cached target `mover+7c`, and
writes order byte `+14` from actor reach `+12c` and order dwords `+50/+60 = 0`.
Its own body leaves turn active `+a0` and order progress `+09` untouched.
The relocation/reset clauses are local; their whole outcome is Medium because
the final notification and callback effects remain Unknown. — MOVE-129

The arrival block of the step calls that relocation after it looks up the cell record in the
hash table, copies the record, and finds type `0x1a` and two passing guards; the call site
is at `L00117`. — MOVE-149

The relocation of a type 0x1a cell record needs a free footprint at the target. It releases the old cells' occupancy
slots, stores the target cell with a centred sub-cell and takes the slots of the new cells. The cell-record hash is the
only registry these bodies change (Medium for others in unread callees). — UNIT-374. With normal occupancy bits even one overlapping cell blocks relocation before release.

At the cell centre the step clears its stride counters, releases the claim of the old cell and empties the dynamic route list; the
executor clears the order's progress. When the unit does not yet face the next cell, the step start only turns it: the next cell, the
claim and the progress stay, and no stride counter is set. No callback slot is called in either case. — UNIT-452. The kept claim turns away only units that search their way after it (MOVE-618).

A cost byte of 0 at the step's divide raises an error that no frame read resumes (Medium for the program's end). — SESS-238

The step and its stepper touch these mover words: reads `+70`, `+80`, `+a6`, `+aa`, `+ac`, `+ae`,
`+b0`, `+b1`; writes `+72`, `+76`, `+80`, `+a6`, `+a8`, `+aa`, `+ac`; neither body has an operand at the
order record. — MOVE-148

Word `+ac` has three writers in the walk's step. Transit start stores 0 once facing equals wanted
facing and then makes the first step call; each step call adds 1; the live step stores 0 when the
step ends centred. A unit whose order runs through the walk arm `R0178` finishes the
uncentred step before a new transit start resets the count; other order consumers were not read.
A byte-scan census of the displacement finds no writer in an order or stop routine; its
completeness is Medium. — MOVE-199

`mover+0x6c` has five dword stores of 1 (the executor move arm, the kind-9 wrapper and three copies in the code after
`R0042`), the constructor and the 180-byte serializer as bulk writers, and no reader in a linear census of the code
section (Medium for the absence). — MOVE-250

A diagonal step adds `trunc(0.707 v)` to each axis, truncated toward zero, for
`ceil(256 / trunc(0.707 v))` calls; a straight one adds `v` for `ceil(256 / v)`. At v = 16 that
is 24 calls of 11 against 16 calls of 16. In the diagonal octants both cell bytes change on the
same call for v 2..63; at v = 1 the diagonal stride is 0. — MOVE-200

A zero-stride diagonal transit leaves the cell and sub bytes unchanged, so the next walk call finds the unit centred,
adds 1 to `+0x78` and restarts the transit (`+0xac` 0, then 1); the unit does not leave its cell in the walk arm's own instructions (Medium in play, `MOVE-282`) and
the 256-call duration is not reached in them. The walk's `+0x78` rises only on centred calls. — MOVE-282, MOVE-200,
MOVE-REFRESH-012

## Blocked routes and retries

An off-centre ordinary walk or pursuit continues `R0039` and returns
before its search branches. A blocker that appears during an admitted transit
therefore does not cause a local destination check or return to the source.
The boundary occupy can still refuse. — MOVE-130, MOVE-131, MOVE-127

For the centred ordinary walk, a needed dynamic route tests the adjacent
static waypoint against the dynamic plane. If the waypoint is not exactly one
Chebyshev cell away, this test uses cell 0. A blocked footprint calls
`R0402`; nonzero turns and returns without a search or step, while zero
runs the near search. Unequal heading stores pending `0x0a`; an already matched
heading stores pending 0. Retry cadence after those pending changes is not
proved by the verdict alone. — MOVE-130, MOVE-132

Let `A` be the requesting actor, `C` the tested cell and `B` its ground-slot
actor returned by `R0035`. The verdict applies these guards in order.
Return values 1 and 2 both take the current caller's turn-and-return branch.
The table gives High local conditions; the no-occupant lookup population,
unread getter dependencies and semantic name of the `A+14` guard remain
Medium or Unknown. — MOVE-132

| Condition | Verdict |
|---|---|
| A footprint side != 1 | 0 |
| Dword `[[A+14]+28] != 0` | 0 |
| A Mover word `+80 == C` | 0 |
| B exists and signed HP word `+94 < 1` | 0 |
| B is centred, pending byte is neither 1 nor 4 | 0 |
| B is centred, pending byte is 1 or 4 | 2 when A order word `+0a != C`, otherwise 0 |
| B is off-centre | 1 when A Mover word `+06 != C`, otherwise 0 |
| B absent | 2 if the fallback list contains an off-centre actor whose Mover source word `+70 == C`, otherwise 0 |

The last row is conditional on the fallback list supplied by `R0020`,
which appends the ground-slot actors of the 3 by 3 block. It is not a global absence or wait-policy
claim. The centred and off-centre rows read A's fields, not B's destination.
— MOVE-132, AI-571

No row reads a movement class or the air slot `+8` of the cell record. A single-cell flyer blocked
by another flyer over open ground gets verdict 0 and the walk continues to the near search `R0055` (the plan-around is Medium); it waits only when a
ground unit under the cell meets a row above. — MOVE-220

| Driver | Counter and trigger | Effect |
|---|---|---|
| Ordinary walk | Target differs from word `+74`, or byte `+09 > StaticRefreshRate` | Full static search, reset `+09`, discard dynamic route |
| Ordinary walk | Dynamic route empty, or byte `+78 > DynamicRefreshRate` | Blocked verdict or near search; near search increments `+09` and clears `+78` |
| Pursuit | Byte `+09 > static count/3 + 1` | Full search when cached word `+8a > StaticIsntNeeded`, otherwise single-node rebuild |
| Pursuit | Dynamic route empty, or byte `+78 > DynamicRefreshRate`, and facings match | Near search, increment `+09`, clear `+78` |

Both counters are bytes and wrap. They count admitted passes/searches, not
seconds. Ordinary walk increments `+78` only on a centred out-of-stop pass;
pursuit does likewise, with no ordinary blocked-verdict branch. A changed
pursuit target resets its cached static route, while a route-end match
increments `+09`, clears cached target `+7c` and returns. Shipped thresholds
are 16, 32 and 5. No give-up counter exists in these read driver bodies;
empty-search failure and its executor-tail consumption are separate.
— MOVE-130, MOVE-131, MOVE-PARAM-006, AI-384, AI-ROUTE-045

On every centred ordinary-walk call beyond its range the walk compares the cell
with resolved word `+76`; equal sets `+90 = 1` and returns before the dynamic
admission and the step, with no refusal. A static search that returns no route
collapses `+76` onto the cell first, so it ends the same way with `+98 = 1`. A
destination held by a unit is labelled on the static plane, so the static search
routes to it; near the route's end the near search substitutes the cheapest
labelled cell of the first ring around it and, once the walker stands in that
ring, its own cell, which leaves the dynamic route empty and sets `+98 = 1`.
One linear `.text` pass finds nine mover-based writes of `+90`, value 1 only in the walk, and nine of `+76`; 225 rows stay unresolved, so completeness is Medium.
— MOVE-181, MOVE-182, MOVE-183

A Move onto an adjacent cell that a hostile holds stays a Move: the walk is refused beside the cell, the unit stands down and the Move is re-issued, and from the second refusal the reacquisition strikes a hostile in reach, normally the occupant (AI-1221).


## Restored actor registration and the reached turn

LOAD rebuilds Player+20 from group membership, then the global actor list from
those Player lists, skipping actor+4c mask0x08. The restored registration helper
appends the exact actor pointer; the creator helper's ID assignment is a separate
path. The later manager+4 callback invokes actor+24, not actor+50. Unit uses the base hook;
Humanoid and Human delegate to it. Stage BYTE+13c=0 admits
mover reference repair at+7c. These local paths do not by themselves establish
preservation through every callback. — SAV-LOADREG-878, SAV-LOADHOOK-879

The three measured actor classes share the+18 tick. It processes attached effects
before signed HP and order admission; HP>0 and actor+3c!=0 are necessary for the
selected order call. Within an admitted order prefix, progress+9=0 without the
status hold lets pending byte+8=10 choose the explicit turn arm. Unequal current
and desired facing call the turn with the same actor; equality clears the pending
byte. The inactive short-arc turn arm snaps without reading mover+a, whereas the
other arm reads that actor's allocated byte. — MOVE-EVENT-060

A selected continuous Effect callback can call the same actor's derive first:
its original+38 -> +40 -> generic+48 route passes the unchanged actor to+50.
Unit's derive differs from Humanoid/Human's, whose reached store replaces mover+a
with low8(actor+8c). Empty/ineligible effects and special identities can skip that
route. This conditional order does not identify the first restored effect or the
first post-LOAD mover access. — MOVE-EVENT-061

The selected frontend resume can bootstrap a server call, but earlier world,
frontend, phase-dependent full-tick, command and world-object callbacks remain
between LOAD and the selected actor consumer. Absolute first producer/read order,
the byte at that read and native resume timing remain Unknown. — SAV-FIRSTMOVE-880

In the read bodies LOAD restores a mid-step mover as saved. The 180 mover bytes and the 12
Position bytes are transferred raw; the post-load hooks rewrite only mover `+7c` and Position
`+08`; the walk continues the uncentred step through the live step, with no snap and no count
reset. Unread archive and hook helpers keep this Medium. — SAV-1406

After LOAD the flee picker reads the unit's restored raw Position, `cell * 256 + sub` per axis
(High); when the same walk calls precede its read in both runs, it reads the same Position bytes
as the run without the save (Medium). The number of calls between LOAD and that read is Unknown.
— MOVE-201

## Mover state at mission start

The actor base constructor builds every spawned actor's Mover: zero bytes, mask `+0x05` 0x41,
`+0x08` 5, `+0x09` 0xff, rate `+0x0a` 0x10 then 8, and facing `+0x00` equal to wanted facing
`+0x01` = 0x40 plus one `rand()` draw over 0..0x80. Of the image's four Mover constructor calls
only this one stores a facing. — MOVE-119

A type-6 placement then takes its mask from its movement domain, its rate from the Units table or,
for a Human, from the derive the spawner runs before placing it, and five fields from the occupy:
word `+0x72` from the speed word and the cell's cost byte, `+0x82`/`+0x83` the cell and
`+0x84`/`+0x85` the sub-cell. The spawner places at radius 0, so the placement's own attempts
draw no random value, and the occupy enters the footprint's cell-record slots. — MOVE-120,
MOVE-121

The start constructs the type-6 actors in record order, each drawing its facing before the next
construction, and constructs no carried member. A footprint cell that carries a cell-entry tail
makes the occupy construct a temporary caster, one more facing draw; the type-9 tails are written
after the spawner, so on the fresh-map path such a draw falls between the carried members'
placements (Medium for tails before the spawner). — MOVE-141

The join walk places a carried member the same way, then replaces its Mover and order block
with constructor-state ones: facing 0, mask 0x41, no cell fields, and rate 0x10. The walk leaves
the two embedded route lists as they were. — MOVE-122

After the join, the start's settings command `0x46` subtype 3 runs `vt+0x50` on every actor of
the sending player's list, so the Human derive stores the low byte of the speed word at `+0x0a`
of each carried member's new Mover before the restart save (Medium: delivery of the command is
unread). All 22 carried members in the
original restart-slot saves hold that derived rate (15..20, 16 of 22 differ from 0x10). That this
command is the first write after the walk is Medium as well. — MOVE-142, MOVE-122

## Other step routine and death

The second release, claim and occupy sequence is in a run of code at `L07128`..`L07129` with no direct relative transfer or literal dword reference found (Medium).
It releases, claims at the old cell, rewrites the position and occupies in the live step's order and does not test
the occupy return (`MOVE-093`).

After attached effects, signed HP at or below 0 excludes the order executor.
The selected death path does not advance the admitted step or turn; the stored
cell and fractions survive the death countdown. Thus a pre-boundary death
keeps the source cell and a post-boundary death the destination cell, with
their current fractions until teardown. Motion exclusion is High; composed
body/occupancy outcomes and callback effects are bounded separately.
— MOVE-133, MOVE-096

In the first game a unit felled in mid-step closes two cells to the dynamic search: the
cell it stands in, until its teardown, and its claim, the next cell before the border or
the old cell after it, until the teardown or an earlier recompute of that cell. A SAVE
carries both. Raised past the border it leaves the claimed cell
closed (Medium). — MOVE-641

Teardown releases the footprint at that stored cell and calls the recentre
helper: the fractions become `0x80/0x80`, without changing the stored cell or
returning to the transit source. Claim clear runs only after every footprint
release succeeds and the nonzero `+a6` cell differs from the current cell.
An early release refusal retains the remaining slots and claim fields.
These local branches are High; later repairs and other-actor consequences
remain Unknown. The route-list freeing clause of MOVE-134 is withdrawn;
route-list cleanup across unexpanded callees remains Unknown, and complete
death aftermath remains Medium. — MOVE-134, MOVE-095, MOVE-089

After the release and the recentre, the teardown's four callees named by `MOVE-095`
(`L07144..L04740`) get items and the container: the shield `+0x78` and the
weapon `+0x74` each go to the actor's `vt+0x40` and then to the container
`+0x7c`, the weapon only when its parameter 15 entry is non-zero. A zero hand
slot skips its pair. Shield removal receives the actor; no callee is passed the
cell, a cell-record slot or the claim directly, so the state an early release
leaves is not their input at depth 1 (High / Medium); the callees from
`L04627` on are not read. Shield removal zeroes `+0x78` with no compare of
the item and the slot. — MOVE-309

## Death and map departure fields

Footprint release caches Position before recenter. A release refusal skips the
reservation tail; success clears words `+a6/+80/+76` only when the nonzero
reservation differs from the retained current cell. Occupancy clearing selects
a nonempty slot without comparing its actor pointer. — MOVE-135

Death teardown selects action/policy `0x10` and centers the retained cell.
Departure instead sets off-map bit8 and unlinks the normal actor without direct
stores to its queued order, current strike target, phase or countdown. Return
bodies place, append and clear bit8. Complete callback cleanup and all tick
callers remain Unknown. — MOVE-136

A departed actor has no tick and no mover search; both resume after its return. A
body healed above 0 before teardown gets the stand order and searches again. A
torn-down body goes to the dead list and does not in a campaign (Medium); in a
network game this is Unknown. — UNIT-581. A network hero comes back with action 0 and full health and mana, and his ticks resume.

Inside `R0193`, `R0426` precedes normal-actor manager
`R0427` (High). Inside `R0426`, the manager `+2c` list precedes
global-effect manager `R0641` (High). Joining these local orders gives
manager `+2c`, global effects, then normal actors (Medium). Terminal actors
are reaped immediately after their own slot. The every-actor-before-every-area-effect
clause of MOVE-084 is retracted; its transit-cost and crossing facts stand.
Full-frame and pixel-paint order remain Unknown. — AI-474 (amended)

The measured Unit destructor passes Mover `+154` and Orders `+158` to separate
cleanup callees and zeros both pointers (MOVE-137). Both route lists and the
patrol points of the order block are freed with it. The moment of the
destruction after death remains Unknown. — MOVE-562

The step's callees store mover `+0xa6`, `+0x86`..`+0x89`, `+0x72`, `+0x82`..`+0x85`, claim-flag bits and cell-record slots; `R0048` stores nothing (`MOVE-156`). `R1544`, which has no inventory path to the step, stores mover `+1` and links a dynamic-list node at `actor+0x17c` (tail) and `actor+0x180` (head) (`MOVE-156`). The pickers `R0392` and `R0435` store nothing outside their stack frames (`MOVE-157`, `MOVE-ALT-019`, `MOVE-ALT-020`). The cell-record hash at manager `+0x540b4` and the position record builder are read in `MOVE-158`.

## Teleport position and command reset

The read relocation centres Position even when old-cell release or new-cell
entry reports failure. A successful release saves the old cell and fine
bytes at Mover +0x86..+0x89; occupy writes +0x72 and +0x82..+0x85. The stand
helper resets command state and pending kind, anchors a current-cell post
and reconciles wanted facing. Local reset stores do not establish complete
transit, route or target cleanup through the unread call closure.
— MOVE-087 (its located-writer Unknown is narrowed), MAGIC-TELEPORT-356,
MAGIC-TELEPORT-357

At a cast release the stored target `actor+0x5c` is passed as is; the prelude of the apply tests the target only against null (MAGIC-644; arms of ids 20, 6, 11 read it further, MAGIC-482); what a deleted target does is Unknown.

## Relocation return, wait verdict, victim install and facing (first game)

After the kind-0x1a relocation the call `R0059(actor, 0, -1)` (the arguments as MOVE-129 reads the caller) walks the player list, recursing per accepted player (the walk SAV-1390 reads), and returns 0 at its only return; its own stores reach its frame and the record `L00126`; the relocation does not test it, and the unit ends on the payload's destination cell when both footprint checks pass (MOVE-304, High / Medium; amends MOVE-129).

The wait verdict `R0402` is nonzero only for an actor of footprint side 1 whose Player word `+0x28` is 0 (a participant made by the factory or a map-authored 0, AI-633 Medium) and whose `Mover+0x80` is not the cell, before a centred occupant with pending 1 or 4 or an off-centre listed actor leaving the cell; its fallback list is the bit-5 cells with a record of the 3x3 block at the cell, centre first; a refused walk waits for the Move reissue: the group pass runs once per 16 counter values (AI-1092 as amended); the actor's AI call is at its slot in that pass (AI-1114); both Medium (MOVE-305, Medium; amends MOVE-132). With the arrival latch clear the group arm reissues without counting waits.

The install `R0005` (progress 1, `ord+0x15` 0, action 3, `actor+0x5c` from `ord+0x0c`, no phase store) has one rel32 site, in `R0004`, whose one site is the executor tail; a cycle in progress reaches it, on the paths found, only with a nonzero entry `mover+0x98`, as after a LOAD (AI-1303, Medium).

`R0810`, the seven callees AI-646 and AI-637 left unread and 13 of their callees hold no `0x154` operand; the five writers of `ord+9 = 1` that call `R0041` pass the facing gate; `L06163` (pending order 2) stores `ord+9 = 1` without it (AI-405, which is partially retracted in its opposite gate clause and corrected by AI-455) and is not read here; so a read gated cycle ends with the facing it was installed with; the install at `L06163`, the virtual call at `L04468` and 32 unread callees stay open (AI-1304, Medium; amends AI-646 and AI-637).

After a pickup completes at command state 0xc, the actor acquires through `R0022` at the next group pass that reaches the actor, 1 to 16 ticks later (AI-1092 as amended, AI-1114, Medium): hostile candidates on its sight cells and the remembered cell, lowest score kept within reach, then pending 6 or 0xb; with no candidate `ord+0x0c` does not change (AI-642) (AI-1305, Medium).

A placed unit with its own start cell is placed at radius 0: the clamp to 8..size-9, the n by n footprint test of both planes against Mover byte `+0x05`, then the occupy; a failure destroys it, and the Group lookup and stances follow placement (`MISSION-115`, Medium, composed from `MOVE-120`, `MISSION-109` and `SESSION-124`).

First-game server-thread launcher: `R0456` has no rel8 entry and no fall-through, so with the whole-file scans no encoded reference reaches it; the group pass runs once per 16 counter values on `R0147` unless a computed address starts the thread (`AI-1380`, High / Medium).

First-game Stand Ground scorer distance: `R0252` takes max(abs dx, abs dy) of the two stored cell words `+2` (`R0167` on word `+2` of each Position object); no footprint term (`AI-1382`, High). That this word is the top-left anchor is the convention of `MOVE-196` (High / Medium), not read in `AI-1382`.

## Teardown after an early release

The direct calls of the teardown from `L04740` to its return include no cell, slot, claim, plane or on-map-list
routine and no instruction names either manager global; callees and virtual targets are unread, so that the claim
bits at the stored footprint and the slots after the empty cell stay set after an early release is Medium (MOVE-332,
MOVE-309, MOVE-095).

## Occupy calls and the first step after a LOAD (first game)

- The occupy `R0050` runs at placement, teleport, script relocation and once per cell entry, not once per step. Mover
  `+0x82..+0x85` hold the cell and sub-cell of the last entry. Exception: the join walk replaces the mover after
  placement, so a carried member holds 0 there until its first cell entry (UNIT-428, MOVE-121).
- After a LOAD, in a process that owns the simulation, an off-centre actor continues its crossing in the first sub-tick's actor walk (SESSION-223,
  SAV-CROSSNEXT-585).

No two placed-unit records of one map in the EN `scenario.res` name the same start cell, and no two units shared one
at sub-ticks 5 to 7 of missions 10, 60 and 151 (MOVE-437).

## A wide unit placed on a taken cell (first game)

The occupy walks the n by n cells row by row and ends at the first taken one. The cells before it keep the unit and the occupy undoes nothing. The next cell crossing or the removal
walks the same order, clears each slot without comparing the holder, and ends at the first empty slot. It therefore also clears the slot of the unit that held the taken cell.
(UNIT-740, High / Medium). None of the six direct call sites rolls back the occupied prefix.

- Between the area pass and the actor walk of a sub-tick nothing touches a unit's health or place (MOVE-473, High).
- One slot of a unit runs its attached effects, tests health, runs the order (a step moves the unit there), then one arm: a blow or a cast. A fallen unit gets no order;
  the kill award and the kill count follow its teardown in the walk, at the victim's place; the award for a blow is paid in the striker's slot (AI-1658, High / Medium).
- First game: a lasting effect laid on a unit in step R first runs in the effect pass of step R+1, before any unit of that step, and the target's property changes in that same call (MAGIC-938, High, amending MAGIC-435 and MAGIC-702).

## Unread routines of the client, seventh part (first game)

- Map file unit on a border cell: moved into 8..size-9, then tested; only a taken or blocked cell removes it (ROM1, mission and multiplayer). ROM2 EN moves it too, but with Session +0x74 set a row under 12 is refused (R2-ENGINE-2094) (TERR-408, High / Medium).

A reservation alone does not reset layered cost. Two admitted steps reading one cell before refresh would compound the shift (Medium). (MOVE-354)

After a release stops early, the examined actor and effect callbacks do not directly retry it. Later cleanup remains open. (MOVE-355)

First game: two ground units whose routes were made before either claimed a cell can both claim it. The one that already faces it goes in first, and the other follows without a test, so both stand on one cell. (MOVE-618, High) Two groups led through each other 34 times did not show it.

First game, four cases: two men beside a free cell are ordered to it in one stop of the clock. The first in the list claims the cell in that pass and keeps the claim while he turns. The other finds no route, stays, and asks
again every 16 sub-ticks. The order of the clicks did not change it. The second man never faced the cell in these cases. (MOVE-645, High / Medium)

## Additional branch conditions

ROM1 order 2, normal centred arrival at the goal with mover +0x98 clear and an active group. In phases 0 through 15 the lift and stop precede idle acquisition. A centred walk to the same cell preserves +0x98. A failed search can set it before arrival. The earlier phase exception is withdrawn If the walk step is still prepared after the centre is reached at counter T, the group pass that prepares the lift comes (6 - T) mod 16 ticks later, 16 when that is 0. (AI-1092 as amended, AI-645 as amended, Medium).
