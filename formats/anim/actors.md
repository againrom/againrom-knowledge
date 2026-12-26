# Actor action phases

[Reference](format.md)

## State and identity

Animation fields belong to the client drawable CUnit. The simulation actor
holds its action-end tick at+0x138; drawable frames/phases are not serialized.
The paced0x401 game tick drives presentation at `1000/tps` milliseconds,
with `tps={8,10,12,14,16,20,24,28,32}` and default 16. Truncating division
gives periods `{125,100,83,71,62,50,41,35,31}` milliseconds. Stopping the
tick stops animation. Idle, attack, shoot, cast, death and placed-object
timelines advance by ticks; walking advances by distance, one step per 1/16
cell. — ANIM-CLOCK-001, ANIM-WALK-013, ANIM-AMBIENT-016

## Drawable state block

```
+0x6c  facing, 16-way                       +0x94  the running action's clock
+0x70  phase, consumed by the frame switch  +0xa0  ticks the action still has to run
+0x74  draw state = a copy of +0x84         +0xbc  turn accumulator, 1/16 of a facing step
+0x84  action code, one byte                +0x15a corpse stage (the server's, shipped)
+0x85  the facing the action ends on        +0x88/+0x8c  move delta or death X/Y snapshot
```

## Tick driver

```
R0333 (map view message handler), arm msg == 0x401
  -> R0334
       CMapView+0xa70 += 1                        the object / water animation counter
       for each drawable in the view's container:
            vt+0x3c()                             = R0548 for a CUnit
            returns false -> drop it from the walk

R0548:
  ticksRemaining (+0xa0) == 0  ->  state := 0
        IdlePhases != 0 : clock++ ; phase := clock % len(IdleAnimTime expansion)
        IdlePhases == 0 : phase := 0 ; clock := 0     (the stand / corpse fork draws)
  otherwise                     ->  switch (actionCode - 1), 8 arms
        ... the arm updates phase / position / facing ...
        state := actionCode ; ticksRemaining -= 1
```

## Action states

| code | run | what advances the phase | run length `+0xa0` |
|---|---|---|---|
| 1 | move | `clock += \|step\|`, `phase = clock/16`; the draw takes it **mod** `len(MoveAnimTime expansion)` | the message's duration byte (the mover's per-step ticks) |
| 2 | — | nothing; the arm only assigns the state | — |
| 3 | attack | `phase = clock`, `clock++`; **no modulo** | `len(AttackAnimTime expansion)` |
| 4 | — | nothing | — |
| 5 | turn | facing interpolates by the shortest arc; the draw takes the **stand** arm | the message's duration byte |
| 6 | die | `phase = clock`, `clock++`; the draw halves it | `2 × classes[Dying].DyingPhases` |
| 7 | shoot | as attack, plus the projectile spawn on the tick `clock == ShootDelay` | `len(AttackAnimTime expansion)` |
| 8 | cast | as attack, over `ShootDelay` / `AttackDelay` | `len(AttackAnimTime expansion)` |

Codes **2 and 4 are set by no immediate anywhere in the image**, which is why the frame switch's
arms 2 and 4 fall to a default that draws the class id.

Attack animation length comes from the class timeline. The client does
not read the attackChargeTime+attackRelaxTime duration in the server's
attack message; animation and simulation action durations can differ.

**A walk cycle is advanced by distance, not by time.** The clock `+0x94` accumulates the
**Euclidean** length of each tick's own displacement — `FSQRT` of `sx² + sy²`, truncated per tick —
so it is an odometer in 1/256 of a cell, and `phase = clock >> 4` is one timeline step per **1/16
of a cell**. No speed term appears anywhere in the animation code: a slow unit takes more ticks to
cover the same distance and holds each frame longer; it never skips one.

- **A straight cell is exactly 16 timeline steps, for every unit at every speed**.
  A **diagonal** is `256√2 = 362` in that metric, so 20…22 steps after the per-tick truncation.
- **How many *cycles* those 16 steps are is data**: `class+0x50 = len(MoveAnimTime expansion)`, and
  `16/L` is the cycles per cell. The shipped convention is `MovePhases = 8` frames held two steps
  each, `L = 16`, **one cycle per cell**. `Bee` and the two `Catapult`s run four
  cycles per cell, `Ghost` two, Other installed pairs have `16 mod L != 0` and are not cell-aligned at all.
- **The clock is not reset when a walk starts**, so consecutive cells continue one odometer. It
  *is* zeroed by any turn, attack, shoot or death message, and by standing still for a single tick
  when `IdlePhases == 0` (`ANIM-WALK-013`…`015`).

## Motion frames

The simulation actor's action word does not select the frame directly. The
drawable driver copies its own action byte to draw state after an active pass,
then decrements its own remaining count. A zero count selects state 0 on the
next pass. — AI-460

| Drawable state | Phase and frame |
|---|---|
| 0, no idle art and stage 0 | Standing frame `(facing - 8) & 15` |
| 0, idle art | Idle timeline at `clock % timeline length`; the driver increments the clock once per presentation tick |
| 5, turn | Standing frame at the interpolated facing; no turn timeline |
| 1, step | Move timeline at `phase % timeline length`, after the move-begin block; `phase = trunc(clock / 16)` |
| 6, death | Dying class's frame at `trunc(phase / 2)`; the driver samples the clock, then increments it |

The move driver divides each remaining axis delta by the remaining ticks with
signed division. It updates drawable X/Y, subtracts those shares from the
deltas, and stores `trunc(clock + sqrt(shareX^2 + shareY^2))`. The phase therefore
depends on travelled distance. A turn instead divides the shortest wrapped
arc by the remaining ticks in its facing accumulator. These are presentation
updates, separate from the simulation Mover's turn and step fields. — AI-460

Both body and shadow compute these frame arms. With stone-curse kind `0x30`
present and corpse stage at most 2, their later override selects the standing
frame at the current facing instead. Flip mirrors the upper directions.
— AI-460, MAGIC-STONEDRAW-084

## Idle and fidget

State 0 selects idle animation or a standing/corpse frame according to the
class IdlePhases value. — ANIM-IDLE-009, ANIM-IDLE-010

```
state 0, IdlePhases != 0     clock++ once per tick; phase = clock % len(IdleAnimTime expansion)
                             frame = idleBase + dir*IdlePhases + idleTL[phase]   (NO modulo)
                             idleBase = S + D*(MoveBegin+Move+Attack+Dying)      = the BONE base
state 0, IdlePhases == 0     phase = 0, clock = 0
                             corpse stage >= 1 -> the dying/bone fork; else the standing frame
```

Three consequences, each of which a consumer gets wrong by default:

- **The corpse fork is unreachable for a class with idle art.** The draw reads `IdlePhases` before
  it reads the corpse stage, and the idle and bone blocks share one base — so a class either
  fidgets or leaves bones, never both, and the sheet layout is consistent because it has to be.
- **The idle clock is the action clock.** `+0x94` is not reset when an action ends, only when one
  starts, so a unit resumes its idle loop at `(whatever the last action left) % len` — two units of
  one class idle out of phase. Reproducing this needs no extra field; forgetting it makes a group of
  monsters flap in lockstep, which the engine never does.
- **The loop length is the expansion's length, not `IdlePhases`.** `Ghost` carries 3 frames and a
  4-step timeline `0 1 2 1` — a ping-pong. `IdlePhases` sizes the *block*; `class+0x80` sizes the
  *loop*.

Shipped data, all five classes, one step = one animation tick (62.5 ms at the default speed index):

| class | `IdlePhases` | timeline (expanded) | loop | cycle @16 tps | placements / 8094 |
|---|---:|---|---:|---:|---:|
| Bee (73) | 4 | `0 1 2 3` | 4 | 250 ms | 608 |
| Ghost (69) | 3 | `0 0 0 1 1 1 2 2 2 1 1 1` | 12 | 750 ms | 416 |
| Sonic Bat (70) | 6 | `0 0 1 1 2 2 3 3 4 4 5 5` | 12 | 750 ms | 580 |
| Dragon (71) | 7 | `0 0 1 1 … 6 6` | 14 | 875 ms | 135 |
| Death Star (72) | 7 | `0 0 1 1 … 6 6` | 14 | 875 ms | 1 |

The other 29 classes carry no `IdlePhases`, and their whole idle presentation is the standing
block: one frame per facing, changing only when the facing does.

## Directions

One 16-way facing field. The standing block indexes it whole, `(facing − 8) & 0xf`; every other
block halves it, `((facing − 8) >> 1) & 7`; `Flip` mirrors the upper half (`SPR256-UNIT-024`,
`REG-UNITS-051`). There is no separate turning run: while the turn action is active the unit is
drawn standing at a facing that advances by `(target − current)/ticksRemaining` sixteenths per tick,
wrapping by the shortest arc.

The server sends the turn message once per new desired facing, from an actor
in action 1 whose position did not change in that tick, with the target
rounded to a sixteenth and the turn estimate as the count — ANIM-134. The
client starts from its drawn facing, moves a 1/256 accumulator by the shortest
arc divided by the ticks left, and lands on the target in the last tick. A
turn of up to two sixteenths, such as one heading of an 8-way walk, is one
tick when the server's active turn flag was clear and the run is not
replaced; otherwise the client follows the message count, so a short turn
after a stop reset can take two ticks. Larger turns take ceil(arc/rate)
ticks — ANIM-136.

## Action messages

`R0509` dispatches on `msg+0x9` biased by 3, through a byte arm-index table at `L02523`
into a jump table at `L02524`.

```
0x6b  action 1 move    facing, duration, and the per-direction delta from L02525 / L02526
0x6d  action 5 turn    facing, duration
0x71  action 3 attack  facing            (refused while an action is running, or AttackPhases == 0)
0x72  action 7 shoot   facing, and the target's runtime id at +0x86
0x86  action 1 or 8 · 0x8a action 8 · 0x8b action 1 · 0x8c action 1
0x6c 0x6e 0x6f 0x70    the field-masked state sync — one bit per field:
      0 health  1 mana  2 +0x108  3 corpse stage  4 facing  5 position
```

The move and turn arms apply their message even while a run is active; they
replace it after an "Overriding ... segments lost" log line. The shoot arm
returns without applying its message in that state — ANIM-135.

## Death and corpse phases

Stage 0 to 1 replaces any current drawable action with action 6. It sets the
remaining count to twice the dying class's phase count, clears the action clock
and both axis odometers, and stores the drawable's current absolute X/Y in
`+0x88/+0x8c`. Each death driver pass restores X/Y from that snapshot. Stage
1 to 1 takes a new snapshot, sets four remaining ticks and resumes the last two
dying frames. — AI-461

The simulation's death send uses mask `0x409`, without the position or facing
bits. The snapshot therefore freezes the drawable coordinates when the sync
is handled. The simulation freezes its existing Position and later recentres
it on its stored cell during teardown. Equality of these two positions and the
message-to-presentation-tick delay remain Unknown. MOVE-134's route-list freeing
clause is withdrawn; its supported local recentre relation stands, with
route-list cleanup across unexpanded callees Unknown. — AI-461, MOVE-133, MOVE-134

```
server   actor+0x13c = 1 at death; R0867 raises it to 2 / 3 / 4 as health passes
         -10 / -20 / -40, and to 5 below -600; every change is broadcast
client   the stage arrives in the state sync under mask bit 3; the client keeps the previous
         value and, on every state sync it applies, dispatches on the TRANSITION:
             0 -> 1   action 6, 2 x DyingPhases ticks, clock 0        the fall
                      and the hurt hook with k = 3, called as the message is handled
             1 -> 1   action 6, 4 ticks, clock 2*DyingPhases - 4      the last two frames again
                      and the hurt hook with k = 2, called as the message is handled
             N -> 0   N != 0: the action is cleared
         when the run ends, no action runs and the frame switch's state-0 corpse fork draws
         on the stage alone:
             1        dying frame DyingPhases - 1, frozen
             2 3 4    bone frames 0 1 2
             5        the actor is gone
```

The hurt hook reads a voice bank's `die` file for `k = 3` and its `hard` file for `k = 2` when
`+0x18c & 0x11` is non-zero, and the class's `Sound[4]` and `Sound[3]` otherwise; `k = 2` stays
silent within 1500 ms of the drawable's voice timestamp `+0x190`, which `k = 3` neither tests nor
sets (`ANIM-094`, `ANIM-095`).

A `0x73` blow plays no frame of a body. A state sync at stage 1, from bleeding or from a heal that leaves the body down, shows
D−2, D−2, D−1, D−1 for one tick each, D being `DyingPhases`. Two in one tick give one such replay; a later one starts it anew (`ANIM-765`).

The named death, bleed and session-entry routes stand. A projector call is not
necessarily an ordinary state-sync send: mask 0 and mask `0x80` alone do not
emit one; effective-mask admission is ANIM-129. The finite remaining caller
predicates are in [State-projector callers](state-projector.md), with dynamic
attachment masks and native reachability Unknowns (ANIM-131, ANIM-132).
Restoration that crosses zero sends server stage 0 when dirty is used;
restoration remaining nonpositive can leave client stage 1 (ANIM-130).
The three intervening client helpers do not clear stage at native bindings
(ANIM-133). The death arm sends mask
`0x409` to every player once, on the tick it sets stage 1 (`k = 3`). The negative-health bleed
sends mask `0x1` to the owner only, every fourth full tick, at most 9 times for a corpse that starts
at health -1 to -9 on the live list, with the stage unchanged (`k = 2`). The session-entry projection sends every actor of the world list and
every dead-list actor below stage 5 to the joining player once, so each stage-1 corpse plays
`k = 3` once per join or load (`ANIM-126`). Event 0 of the hook comes from a `0x73` message of a
zero-damage unit strike that leaves the target above -10; area damage and the Token-8 applier send
only for non-zero damage, and a structure target gets tag `0x82` (`ANIM-125`).

The thresholds never reach the client as numbers — it sees only the stage. The four
`movementType > 1` classes (`Ghost`, `Bee`, `Bat_Sonic`, `Dragon`) take `health = -1000` the moment
`dyingTime` expires, so they pass −10 without pausing, never occupy stages 2..4, and leave neither
corpse nor bones.

`Death Star` (ID72, `Daemon`) has absent `BonePhases`, loaded as `-1`.
The corpse arm checks only `==0`; its bone index is therefore
`BaseBone − dir + stage − 2`, inside the dying block and decreasing with
facing. Other installed unit/face pairs have `BonePhases >=3`.

## Objects

Same clock, different mechanism, no second driver. The routine that ticks every drawable also
increments `CMapView+0xa70`, and a placed object's frame is a pure function of that counter and its
cell — `Index + T[(animCtr + col·(row+1)) mod class+0x3c]`, recomputed at every draw, with no
per-instance state at all (`TERR-SPR-042`, `REG-OBJ-046`). The animated arm's gate is the four-corner `0xc000` test that 0 of
880 704 cells of a shipped **map file** satisfy (`TERR-TILE-044`) — but those two bits are. The track ends with the shorter list; only a time of 0 gives no step, a negative one is read as a huge number.
**runtime** state: `vt+0x48` ORs `0xc0` into the tile word's high byte at exactly those four corners
around every drawable, and the 32-tick sweep `R0374` clears bit 14 map-wide (`ANIM-TICK-011`).
Those two bits are the **fog of war**, and the gate holds on exactly the cells the local player can
currently see, so the arm **does** fire: a shipped map's fires and trees animate inside the field of
view and hold frame 0 outside it (`TERR-TILE-079`; `ANIM-OBJ-008`, whose unreachability clause is
withdrawn).

**Cadence, which is the thing the walk does not share.** `CMapView+0xa70` advances an object's
timeline **one step per tick**, unshifted. The ambient *repaint* is throttled by a second field:
`CMapView+0xa74` latches the counter, and a redraw is admitted only once it has advanced by more
than 3 — **one ambient frame per 4 ticks**, i.e. 248 ms at the default speed. Neither field is the
walk clock and neither is the mover's tick count: they are a third counter on the same pacer, and
no game-speed setting changes the ratio between them (`ANIM-AMBIENT-016`, `ANIM-PACE-017`).

## State requirements

One tick source at the game-speed rate; per unit, the eight-field block above; the eight arms
**and the state-0 idle fork**; the frame switch of [TERRAIN](../terrain/format.md); the sheet layout of
[SPR256](../spr256/format.md). For objects, one
counter and a pure function of `(animCtr, cell)`. Nothing here belongs in a hash of simulation
state, and nothing here belongs in a save.

**And two cadences, not one.** Everything above runs at one timeline step per tick; the walk runs
at one step per 1/16 cell. A consumer that implements a single "animation frame counter" produces a
walk that is in step with the world for units of `Speed` 16–17 and out of step for every other, and
no amount of tuning the tick rate fixes it — the ratio is the same at all nine game speeds
(`ANIM-WALK-013`, `ANIM-AMBIENT-016`, `ANIM-PACE-017`).

## Refused-actor state (`ANIM-PARK-039`)

`R0016`, the per-actor order machine, runs immediately before the actor tick's own
act-state switch, and it can leave the actor in a state that switch has no arm for.

The actor tick's switch reads `actor+0x54` at `L00538`, subtracts 1, and compares the result as unsigned against 14 at `L02934`; an out-of-range value branches at `L02935` to `L02936`, the epilogue, not a fifteenth arm.

The machine writes `actor+0x54 = 0x1a` from four sites: its early-out at `L00089`, the refusing
progress arm at `L02932`, the `ord+0x09 == 0xff` arm at `L00544`, and the default progress arm.
`0x1a − 1 = 0x19` exceeds the switch's bound of `0xe`, so none of the fifteen arms runs and the tick
returns. The value means "the machine had nothing to run" and carries no information about why, so
it cannot be used to identify a spell, a death or a halt.

What the client draws for such an actor is decided on the drawable, not here. For `stone_curse` the
unit draw replaces the frame index with the unit's facing, so the frame no longer follows the
animation clock, and separately replaces the shade table with a greyscale one; both are keyed on the
effect record's `+0x0e` rather than on `actor+0x144` (`MAGIC-STONEDRAW-084`). The two are separate
mechanisms in the two hierarchies this ledger's header keeps apart: the draw substitution is
presentation and is not serialized, the action refusal is simulation and is.

## Teleport caster projection and first-frame boundary

The shared geometry body projects cached drawable +0x28/+0x2c and the view
origin; its centre adds the virtual tile extents. The read caster body uses
that cached centre, lift and sprite/class sizing. State 8 selects the class
Attack timeline; movement's separate driver arm divides remaining displacement
by ticks remaining. No Teleport-specific hide was found in these own bodies
(Medium). Reception, cache refresh, camera updates and the first post-relocation
sprite remain Unknown. — ANIM-TELEPORT-167, ANIM-TELEPORT-169

## Teleport caster after relocation

The client state-sync arm's own stores move an existing drawable's raw point and
cache from mask bit 0x20 and change action, clock and remaining only when the
stage byte changes. This is the arm's own instructions in a whole-arm listing;
its callees and the pointers it copies were not followed and no section scan
ran. A living Teleport caster therefore keeps action 8 when its relocation
update arrives (Medium). — ANIM-TELEPORT-171

The body plays Attack phases 0..7 at the source cache and 8..11 at the
destination, then idles (Medium: the split depends on the relocation sync being
dequeued before the sweep in its timer step). Paint order, the body centre derivation and the first
native frame at each end remain Unknown. — ANIM-TELEPORT-172

## Drawable created at LOAD

The constructors give a new actor drawable action `+0x84`, clock `+0x94`, `+0xa0` and stage
`+0x15a` 0. No mask bit of the state arm stores the action; the sender puts actor `+0x13c`, 0
until death, in the stage. A living actor whose entry message carries stage 0 is therefore
drawn in action 0 at the message point until a later message sets its action, whatever its
loaded action `+0x54`. Other writers before the first frame were not read (Medium). The
stage source stands in ANIM-DEATH-007; only its 0 → 0 clause is retracted.
— ANIM-194, ANIM-DEATH-007

One first-game attack posts its attack message or the cast admission's 0x86, not both (Medium). A 0x72 or an even 0x86 that
meets `+0xa0` nonzero is dropped, and a weapon change neither tests nor clears `+0xa0`. The shot then follows the class of now: its ShootDelay on
the running clock and its Projectile. A bow changed for a melee weapon before tick 21 shows no arrow (Medium: delivery).
In play a drag is refused while the blow or shot is drawn (Medium). With that test passed by a write, a pike changed for a crossbow in the
blow gave no bolt, and a crossbow changed for a pike at countdown 11 gave none. A mage's staff changed in the wind-up decides at the release: a Lightning staff changed for one of Stone Curse gives both
spells, the reverse gives none. No mana is spent. A cast from the book is not changed by a new staff: the book's spell comes and its mana is paid. — ANIM-313, ANIM-775, ANIM-789

First-game start and end of the walking state: draw state `+0x74` becomes 1 on the first driver pass after message 0x6b of
the first position step, not when the order is accepted. It lasts `mover+0xaa` passes per crossing, and the pass that finds
the count `+0xa0` at zero stores 0. Arrival and a stall send no message. The delay from the order is Medium.
— ANIM-327

In one EN run a walk of two cells took one turn message and two step messages; the draw state stayed 1 over the cell
border and the phase counter ran on (ANIM-480, Medium).

A dead unit (stage 2 or more) and a unit with `+0x18c` bit 0x80 are drawn in painter phase 3, before all ordinary units, and
append no hover record. An ordinary unit appends in phase 4 after the structure of its cell; an air unit appends in phase 8
at any stage. — ANIM-330, AI-768

## Readings of routines without a claim (first game)

- First game, network: the server answers 0x08 and 0x09 with a text (0x09 also asks it to end) and 0x1c with a move order, but nothing was found that sends them. Eight more kinds are known to the reader alone. No kind is made without a reader (all Medium) (SESSION-445, High / Medium).

## ROM1 program paths

For equipment during death, see the [related rule](state-projector.md#rom1-program-paths) (ANIM-131).
