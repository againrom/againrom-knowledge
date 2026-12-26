# ANIM — what drives a unit's animation

Not a file format. This ledger owns the **boundary** between the simulation and
what is drawn: how an actor's behaviour becomes a message, how the client turns
that message into a frame per tick, and which of the two sides owns each field.
`claims/spr256.md` owns the sheet's layout (`SPR256-UNIT-024`),
`claims/terrain.md` the switch that turns `(state, phase, facing)` into an index
(`TERR-SPR-047`) and the blit; `claims/hero.md` and `claims/move.md` own the
simulation-side timers this ledger's runs are compared against. Format of this
file: [registry.md](registry.md). IDs are permanent.

## Terms

Vocabulary is the engine's own field layout. The **drawable** is `CUnit`
(vtable `L02468`, the `CRuntimeClass` at `L00620` names it; `CAirUnit`
and `CProjectile` derive from it). The **actor** is the simulation object of
vtable family `L00001`/`L00002`/`L00003`, whose class names in the
engine's own runtime-class table are `Unit` / `Humanoid` / `Human`. The two
hierarchies are disjoint and only the actor is serialized.

## Clock, draw state and phase

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-CLOCK-001 | Animation is presentation state, and it advances on the game tick — outside the simulation, inside the simulation's clock. | High / Medium | ● active | [EXP-0071](../experiments/EXP-0071-animation-driver/) |
| ANIM-STATE-002 | The nine-value draw state is a copy of a one-byte action code, and two of its nine values are set by nothing. | High / Medium | ● active (amended) | [EXP-0071](../experiments/EXP-0071-animation-driver/) |
| ANIM-PHASE-003 | What advances the phase is per action, and the walk cycle is advanced by DISTANCE, not by time. | High | ● active (amended) | [EXP-0071](../experiments/EXP-0071-animation-driver/) |
| ANIM-RUN-004 | A run's length comes from the ART, not from the duration the simulation ships — and the two disagree on 143 of 262 shipped pairs. | High / Medium | ● active | [EXP-0071](../experiments/EXP-0071-animation-driver/) |
| ANIM-MSG-005 | Eleven message opcodes fill the action block, and the mapping is read out of the dispatcher's own two tables. | High / Medium / Unknown | ● active (partially retracted) | [EXP-0071](../experiments/EXP-0071-animation-driver/) |
| ANIM-DIR-006 | The facing is sixteen-way, it is client state, and a turn is the standing frame at a moving facing. | High | ● active | [EXP-0071](../experiments/EXP-0071-animation-driver/) |
| ANIM-DEATH-007 | The whole death animation is driven by one byte the server ships, and `REG-UNITS-050`'s "what advances `unit+0x15a`" is answered: nothing on the client does. | High / Medium | ● active (amended, partially retracted) | [EXP-0071](../experiments/EXP-0071-animation-driver/), **[EXP-0405](../experiments/EXP-0405-hurt-voice-bank/)**, [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |

### ANIM-CLOCK-001

No simulation actor carries a frame, a phase or an animation state: its entire
animation surface is `actor+0x138`, the tick the current run is due to end
(written at `L02469`/`L02470`, read only by `R0547`, 3 callers), plus
the notifications it broadcasts. Every animated quantity lives on the
**drawable** `CUnit` — `+0x70` phase, `+0x74` draw state, `+0x84` action code,
`+0x85` target facing, `+0x88`/`+0x8c` remaining position delta, `+0x94` the
action's clock, `+0xa0` ticks remaining, `+0xbc` the turn accumulator, `+0x15a`
corpse stage — and the drawable is **not** among the 28 `CRuntimeClass` records
at `L02471..L02472` that the save stream carries (`SAV-STREAM-013`), so
no animation quantity is ever written to a save. The advance is `R0548` =
`CUnit vt+0x3c`, and the chain above it is single-caller at every step:
`R0334` calls it for every drawable in the map view's container
(`L02473`, `L02474`) and increments the object/water counter
`CMapView+0xa70` in the same pass (`L02475..L02476`);
`EnumRefs callto:R0334` → **1 hit, 1 owner, 0 orphan**, and that hit is
`L02477`, arm 0 of `R0333`'s `msg − 0x401` jump table — the **`0x401`
paced play-loop tick** of `TERR-ANIM-008`, one per `1000/tps` ms with
`tps ∈ {8,10,12,14,16,20,24,28,32}` from the game-speed index (16 tps, 62 ms, by
default). **Consequence for a consumer:** the frame is not hashed state and need
not be reproduced deterministically, but it must be stepped by the same tick as
the simulation — it slows when the game speed drops and stops when the tick
stops

**Confidence.** **High** (the field census, the caller chain and the tick's
identity are named instructions; the rival "a field of simulation state advanced
once per simulation tick" is excluded by *absent* instructions, not plausibility
— a `disp:70` sweep returns 581 hits over 276 owners and a `disp:74` sweep 465
over 243, and **not one owner of either is in the actor module**
`L02478..L00612`; and a serializable drawable would have to appear in the
28-record table, which is enumerated in full) / **Medium** (that no
`memcpy`-shaped write reaches these fields: a displacement sweep cannot see a
wholesale structure copy)

### ANIM-STATE-002

`TERR-SPR-047`'s `unit+0x74` is assigned at the common tail of every arm of
`R0548`: the sign-extended action-code byte `+0x84` is stored as the
32-bit state `+0x74` (`L02479`/`L02480`), alongside `L02481`, which
decrements the ticks-remaining counter `+0xa0`. The action code `+0x84` selects
the arm through an 8-entry jump table at `L02482` indexed `code − 1`
(`ScanField data:L02482:8`): **1 move · 2 → the bare tail · 3 attack · 4 → the
bare tail · 5 turn · 6 die · 7 shoot · 8 cast**, and `code > 8` also falls to
the tail (`L02483`: an unsigned compare of the biased index with 7 skips the
table). With `+0xa0 == 0` no arm runs at all and
the state is forced to 0 (`L02484`). **Codes 2 and 4 are written by no
immediate anywhere in the image**, which is why `TERR-SPR-047`'s arms 2 and 4
fall to a default that draws the class id: they are unreachable

**Confidence.** **High** (the copy and the table are read instructions, the
table is dumped from static data; the write census is complete under the field's
own width — `+0x84` is a byte, so all **20** byte-wide writes image-wide are
listed by address in the experiment's `evidence/rom-anim-excerpt.md` §C, and
every immediate among them is one of `{0,1,3,5,6,7,8}`; a dword hit at that
displacement would span `+0x85`, the target facing, and there is none in the
drawable module) / **Medium** (the stronger reading *"2 and 4 are never set at
all"*: four of the 20 writes take a register — the base constructor `L02485`
writing the constant 0 loaded three instructions earlier, the copy constructor `L02486`
copying another instance's own byte, and `L02487`/`L02488`, both outside the
class and not shown not to alias a `CUnit`. **Both re-read by [EXP-0084]** and
neither is an origin: `L02487`'s stored byte is the return of the key/value getter
`R0452` called with the field's own current value as the default
(`L02489`), under the keys `"action"`/`"actiondir"`/`"actionphase"`/… — a
**restore** of a value that store was given; `L02488` writes `[arg+0x154]`,
not the argument, beside two stream-fed byte stores to `+0x82`/`+0x83`
(`L02490`, `L02491`). Narrowed, **not lifted**: the first can reproduce
whatever a drawable already carried)

**Amended.** The Medium clause, that codes 2 and 4 are never set at all, is
narrowed and not lifted by EXP-0084's re-read of the register writers `L02487`
and `L02488`; **Confidence.** carries that re-read.

### ANIM-PHASE-003

One call of `R0548` per tick. **move (1)**: the arm divides the remaining
delta `+0x88`/`+0x8c` by the ticks remaining and adds it to the `/256` position
(`L02492`, `L02493`, `L02494`), then adds the step's length —
the root of the sum of the two squared per-axis steps, `L02495..L02496` — to the
clock `+0x94` and sets `phase = clock / 16` (`L02497`, an arithmetic right shift by 4); the draw
then takes it **modulo** `len(MoveAnimTime expansion)` (`L02498`). One walk
frame is therefore 16/256 of a cell of travel, independent of speed, so a slow
unit holds each frame longer and no speed term appears anywhere in the animation
code. **attack (3) / shoot (7) / cast (8) / die (6)**: `phase = +0x94`,
incremented once per tick (`L02499`, `L02500`, `L02501`), indexed with
**no** modulo. **turn (5)**: no run of its own — `+0xbc` interpolates the facing
in 1/16 steps toward `+0x85 << 4` by the shortest arc (`±0x80` wrap at
`L02502`/`L02503`), divided by the ticks remaining, and
`facing = +0xbc >> 4` (`L02504`); the draw takes the **stand** arm at that
facing. **idle (state 0, `IdlePhases != 0`)**: `+0x94` free-runs and
`phase = +0x94 % len(IdleAnimTime expansion)` (`L02505`); with
`IdlePhases == 0` both are pinned to 0 (`L02506`, `L02507`) and the draw
takes the stand/corpse fork. *(amended by [EXP-0111]: the pairing below is a
MERGE across arms and reads as though every arm fired all four. Per arm it is
attack -> `vt+0x64` only, shoot -> `vt+0x58` then `vt+0x64`, cast -> `vt+0x60`
and `vt+0x5c`, die and turn -> none: `ANIM-STATE-023`. And `vt+0x64` is a sound,
while `vt+0x68`, a fifth hook, is fired by the message dispatcher rather than by
this driver: `ANIM-SND-022`.)* The hooks the arms fire are class scalars, on the
exact tick the clock equals them: `ShootDelay` → `vt+0x58` (the projectile
spawn, gated `Projectile != 0`) and `vt+0x5c`; `AttackDelay` → `vt+0x60` and
`vt+0x64`

**Confidence.** **High** (every arm read at instruction level; the FPU sequence
is quoted from the raw listing, not from a decompilation)

**Amended.** The hook pairing at the end of the body is a merge across arms. The
per-arm firing is `ANIM-STATE-023`, and `vt+0x68` is fired by the message
dispatcher, not by this driver (`ANIM-SND-022`); the inline EXP-0111 note in the
body carries the correction.

### ANIM-RUN-004

`+0xa0`, the ticks the action lasts, is set by the message arm and decremented
once per tick at `L02481`. For **attack and shoot** it is `class+0x68`, the
length of the `AttackAnimTime` expansion (`L02508`/`L02509` for opcode
`0x71`, `L02510`/`L02511` for `0x72`) — the duration byte the server puts in
the message is **not read by either arm** (0 hits for the operand text `0xd]`
over the whole `0x71` arm `L02512..L02513`). For **death** it is
`2 × classes[Dying].DyingPhases` (`L02514` doubles the count / `L02515`), which is
exactly what the draw's `phase/2` needs to play the run once. For **move and
turn** it is the message's own byte `msg+0xd` (`L02516`, `L02517`), which
the mover fills with its per-step tick count. Both attack arms additionally
refuse while `+0xa0 != 0` (`L02518`, `L02519`) and when `AttackPhases == 0`
(`L02520`). Because every run is sized from the art and its clock starts at 0,
**no arm can index outside its own run**, and the corpus confirms the three
checks the arms cannot make for themselves: every `AttackAnimFrame` value lands
inside its own direction slot **262/262**, `ShootDelay` and `AttackDelay` both
fall inside the run **262/262** (a hook outside it would never fire), and
`BonePhases ≥ 3` on **261/262**. Measured over the same 262 (class, definition)
pairs: `len(AttackTL) − (attackChargeTime + attackRelaxTime)` =
`-36:1 -22:1 -14:4 -4:15 -2:16 **+0:119** +2:1 +12:5 +13:5 +14:71 +16:23 +26:1`,
and `2·DyingPhases − dyingTime` = `**+0:114** +9:132 +15:16` — so the fall
outlasts the corpse's hold on its cells on 148 pairs

**Confidence.** **High** (each `+0xa0` source is a named instruction, and the
"not read" is a text search over one enumerated arm, which is the shape that can
carry it) / **Medium** (the two difference histograms: a corpus statistic over
`units.reg` × `Data.bin`, 34 classes resolved to 262 definition rows by
`R0495`'s rule, EN root)

### ANIM-MSG-005

`R0509` dispatches on `msg+0x9` biased by 3 (`L02521` subtracts 3,
`L02522` bounds the biased index at 0xbb), through a 188-byte arm-index table at `L02523` into
a 46-entry jump table at `L02524` — both decoded from the image by
`tools/animdrv -mode dispatch`, and every field-writing instruction attributed
to the arm containing it. `0x6b` → action **1 move**, with `+0x85 = msg+0xc`,
`+0xa0 = msg+0xd` and the remaining delta taken from **two per-direction tables
at `L02525` and `L02526`** shifted left 8 (`L02527`, `L02528`).
`0x6d` → **5 turn**. `0x71` → **3 attack**. `0x72` → **7 shoot**, and it alone
also stores `msg+0xe`, the target's runtime id, at `+0x86` (`L02529`). `0x86`
→ **1** or **8 cast**; `0x8a` → **8**; `0x8b`, `0x8c` → **1**. Opcodes `0x6c`,
`0x6e`, `0x6f`, `0x70` share one arm (`L02530`): a **field-masked state
sync** whose mask at `rec+0x14` gates health `+0xfc` (bit 0), mana `+0x13c` (1),
`+0x108` (2), **corpse stage `+0x15a` (3)**, facing `+0x6c` (4) and position
`+0x8` (5), each read from its own decode slot in `L02531..L02532`. On
the producing side, `R0549` — the only caller of both builders, itself
called only from the swing start `R0245` — sends `0x72` when
`actor+0x12c > 1` and `0x71` otherwise, carrying
`attackChargeTime + attackRelaxTime` as the duration; and `R0550`,
reached from arm 1 of the actor tick's 15-entry state table at `L01776`,
sends `0x6d` when the actor's `1/256` position has changed since its caller
sampled it and `0x6b` when it has not and both fine coordinates read `0x80`
(cell-centred), the latter carrying `2 × mover+0xae` as the facing and
`mover+0xaa` as the duration

**Confidence.** **High** (the tables are static data decoded from `rom.exe` by
RVA with no disassembler in the path, and each attribution is an address inside
one arm's own range) / **Medium** (the *reading* of `R0550`'s two arms as
"the position changed" vs "centred and about to step": the tests are
instructions, the situation each serves is inference) / **Unknown** (what
distinguishes `0x86`/`0x8a`/`0x8b`/`0x8c` from `0x6b`/`0x71`)

**Amended.** The Medium reading of `R0550` is refuted by EXP-0498: 0x6d goes when the position is unchanged and the desired facing byte changed, and 0x6b when the position changed from a centred start (`ANIM-134`; see [`retracted.md`](retracted.md)). The opcode-to-action mapping stands.

### ANIM-DIR-006

`unit+0x6c` is written on the client by three routes and by no other: from the
action block's `+0x85` when a move or attack arm runs (`L02533`, `L02534`,
`L02535`), by the turn arm's interpolation (`L02536`), and directly from the
state sync under mask bit 4 (`L02537`). The draw's stand arm indexes it whole,
`(facing − 8) & 0xf` (`L02538`); every other block halves it,
`((facing − 8) >> 1) & 7` (`L02539`/`L02540`); `Flip` mirrors the upper half
(`SPR256-UNIT-024`, `REG-UNITS-051`, unchanged). So a consumer needs **one**
facing field, quantised to 16, and needs no separate "turning" animation: while
`+0x84 == 5` the unit is drawn standing, at a facing that advances by
`(target − current)/ticksRemaining` sixteenths per tick

**Confidence.** **High** (writers enumerated by `disp:6c` and read in place; the
arithmetic is immediates in two functions read end to end)

### ANIM-DEATH-007

The corpse stage is written by exactly one non-zeroing instruction image-wide
(`L02541`, the state sync under mask bit 3 — `REG-UNITS-050`'s own census, now
with its source), and the value is the server's `actor+0x13c`, the decay stage
`HERO-DEATH-026` reads: 1 at death, 2/3/4 as health passes **−10 / −20 / −40**,
5 below −600. The client saves the previous value first (`L02542`) and
dispatches on the **transition**, through a six-arm table at `L02543`: **0 →
1** starts action 6 for `2 × classes[Dying].DyingPhases` ticks with the clock at
0 — the fall, one dying frame held for exactly two ticks; **1 → 1** re-runs
action 6 for **4** ticks with the clock preset to `2·DyingPhases − 4`
(`L02544`, `L02545`), replaying the last two frames; **0 → 0** clears the
action. When the run's counter reaches 0 no arm runs and the draw's state-0
corpse fork takes over on the stage alone (`TERR-SPR-047`): 1 freezes on dying
frame `DyingPhases − 1`, 2/3/4 draw bone frames 0/1/2, and at 5 the actor is
gone (`MOVE-ID-016`). **The thresholds never reach the client as numbers** — it
sees only the stage — and the four `movementType > 1` classes (`Ghost`, `Bee`,
`Bat_Sonic`, `Dragon`) take `actor+0x94 = -1000` the moment `dyingTime` expires
(`L02546`), so they pass −10 without pausing and never occupy stages 2..4:
they play the fall and vanish, leaving no corpse and no bones. Corpus:
`BonePhases ≥ 3` on 261 of 262 pairs; the exception is `Death Star` (ID 72,
`Daemon`), whose `BonePhases` is the loader's **absent −1**, which the corpse
arm's guard (`L02547` compares the 32-bit field `+0x24` of the drawable with zero and skips on equal) does not catch — its
bone frame is `BaseBone − dir + stage − 2`, an index inside the dying block that
walks backwards with the facing

**Confidence.** **High** (every transition, immediate and threshold is a named
instruction; the writer census is `disp:15a`, complete, and its blind spot — a
store through a computed pointer — is `REG-UNITS-050`'s own and is restated
here) / **Medium** (the `Daemon` consequence: the arithmetic is read, whether
the class is placed on a shipped map was not re-measured)

**Amended.** The arm for a current stage of 0 acts only on a non-zero saved
stage: it clears the action and, on a hero-shaped drawable, calls
`R0551`; **0 → 0** does nothing (`claims/retracted.md`). Both stage-1 arms also fire the hurt hook, 3 on
**0 → 1** and 2 on **1 → 1**, and the switch runs on every state sync that
reaches it, whether or not its mask carries bit 3 (`ANIM-095`).

**Amended.** `ANIM-765` gives the replay of the 1 → 1 arm frame by frame for a body that is struck, bleeds or is healed.

## Objects, idle and the animation tick

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-OBJ-008 | Objects animate off the same clock and by a different mechanism, and there is no second driver. | High | ● active (amended, partially retracted) | [EXP-0071](../experiments/EXP-0071-animation-driver/), **[EXP-0085](../experiments/EXP-0085-tile-gate-and-polarity/)** |
| ANIM-IDLE-009 | The fidget is draw state 0 forking on `IdlePhases`, and it runs on the drawable's own clock — one animation tick per timeline step. | High / Medium | ● active | [EXP-0084](../experiments/EXP-0084-idle-animation/) |
| ANIM-IDLE-010 | Five of the 34 `units.reg` classes carry idle art; the other 29 stand on a single frame per facing, and the cadence is data. | High / Medium | ● active | [EXP-0084](../experiments/EXP-0084-idle-animation/) |
| ANIM-TICK-011 | The animation tick has a second job — and it is the writer of tile bits 15..14 that `TERR-TILE-044` looked for and could not find. | High / Medium / Unknown | ● active | [EXP-0084](../experiments/EXP-0084-idle-animation/) |
| ANIM-VT-012 | `CAirUnit` shares the driver and both draw passes verbatim; `CProjectile` shares none of them. | High / Unknown | ● active (partially retracted, amended) | [EXP-0084](../experiments/EXP-0084-idle-animation/), [EXP-0569](../experiments/EXP-0569-teleport/) |

### ANIM-OBJ-008

`R0334` does both jobs in one pass of the `0x401` tick: it increments
`CMapView+0xa70` (`L02475..L02476`), the counter `TERR-SPR-042`'s animated
object arm and `TERR-SEM-004`'s water phase both read, **and** calls `vt+0x3c`
on every drawable in the container. But a placed object carries no per-instance
animation state at all — no phase, no clock, no action code: its frame is
`Index + T[(animCtr + col·(row+1)) mod class+0x3c]` recomputed at every draw
(`TERR-SPR-042`), where `T` is the built `AnimationTime`/`AnimationFrame`
expansion (`REG-OBJ-046`). So the two systems share a clock and nothing else,
and the object arm's gate is the four-corner `0xc000` test that 0 of 880 704
shipped **cells** satisfy (`TERR-TILE-044`). **⚠ The clause this row printed
next — that the arm is therefore “unreachable anyway” on a shipped map — is
withdrawn by [EXP-0084]**: the census is of map *data*, and `ANIM-TICK-011`
finds the runtime writer, `vt+0x48` ORing `0xc0` into the high byte of exactly
those four corners around every drawable, with `R0374` clearing bit 14
map-wide every 32 ticks. Whether the gate is satisfied in play is now
**unestablished** — the two conditions guarding the stamp are unread — rather
than answered either way. **⚠ RESOLVED by [EXP-0085]: it IS satisfied, and the
arm fires.** The guards are three, all read (`TERR-TILE-079`), and the stamp's
immediate is `0xc0` — both gate bits into one word — so a single stamped cell
passes the four-corner OR. Bits 15..14 are the **fog of war**, and the
animated-object arm therefore runs on **exactly the cells the local player can
currently see**: a shipped map's fires and trees animate inside the field of
view and hold frame 0 outside it. A consumer needs one tick source, one per-unit
state block, and for objects a pure function of `(animCtr, cell)` **plus the fog
state of the cell's own quad**

**Confidence.** **High** (the shared increment and the dispatch are in one
function read end to end; the object side is `TERR-SPR-042`/`REG-OBJ-046`, cited
not re-derived) / ~~**Unknown** (the reachability of the object arm)~~ — **High
by [EXP-0085]**, on named instructions and two enumerations that state their
instruments

**Amended.** The clause that the object arm is unreachable on a shipped map is
withdrawn (`claims/retracted.md`), and EXP-0085 resolves the arm's reachability:
the gate bits are the fog of war, so the arm runs on the cells the local player
can see. The two ⚠ notes in the body carry both changes.

### ANIM-IDLE-009

When the action counter `+0xa0` is 0 no arm of `ANIM-STATE-002`'s 8-entry table
runs (`L02548`, `L02549`), the draw state is forced to 0 (`L02484`), and
the class's `IdlePhases` (`class+0x28`, `REG-UNITS-049`) decides everything
after that: **nonzero** and the clock `+0x94` is incremented **once per tick**
(`L02550`, `L02551`) with `phase = clock mod class+0x80`, the length of the
*built* Idle timeline; **zero** and phase and clock are both pinned to 0
(`L02506`, `L02507`). Both draw passes read the same fork before anything
else and compute the same index —
`idleBase + dir·IdlePhases + idleTL[unit+0x70]`, with **no** modulo — body
`R0552` arm 0 (`L02552`, `L02553`, `L02554`, `L02555`/`L02556`)
and shadow `R0553` arm 0 (`L02557`, `L02558`, `L02559`,
`L02560`/`L02561`), the base being `SPR256-UNIT-024`'s `S + D·(MB+MV+AT+DY)`
— read here for the **body** pass for the first time. Three things a consumer
must carry: **(a) idle is not a state of its own** — a fidgeting bee and a
motionless swordsman are both in state 0 and the difference is one registry key,
so `TERR-SPR-047`'s state list needs no tenth entry; **(b) the corpse fork is
unreachable for a class with idle art**, because this arm forks on `IdlePhases`
before it reads the corpse stage `+0x15a` — which is *why* `SPR256-UNIT-024`
found the idle and bone blocks sharing a base with no class carrying both: the
collision is unreachable, not merely absent; **(c) the idle clock is the action
clock** — nothing on the path from an action ending to this arm stores 0 into
`+0x94`, every reset being at an action's *start* in the message dispatcher
(`L02562`, `L02563`, `L02564`, `L02565`, `L02566`, `L02567` := 0;
`L02568`, `L02569`, `L02570` := −1), so a unit enters its idle loop at
whatever phase its last action left it and two units of one class idle **out of
phase** unless neither has ever acted. The drawable also raises its repaint flag
`+0x10c` on every tick while `class+0x28 > 0` and not otherwise (`L02571`,
`L02572`)

**Confidence.** **High** (the fork, the increment, the modulus and both draw
arms are named instructions in functions read end to end, and the computation
appears **twice independently** — body and shadow, instruction for instruction;
the driver's referrer set is `callto:R0548` = 2 hits, 0 owners, 0 orphan, both
of them RDATA `vt+0x3c` slots, so nothing else in the image calls it) /
**Medium** (that no *other* per-tick route varies an idle unit's frame: the two
per-tick virtuals the driver itself calls, `vt+0x44` at `L02573`/`L02574`
and `vt+0x50` at `L02575`, were read and touch no animation field, but a
`callto:` sweep cannot enumerate an indirect call, so this is a reading of one
call chain rather than an enumeration)

### ANIM-IDLE-010

Re-executing the loader's own run-length expansion over all 34 classes:
`Sonic Bat` (ID 70) 6 frames / 12-step loop, `Bee` (73) 4 / 4, `Dragon` (71) 7 /
14, `Ghost` (69) **3 frames over a 4-step ping-pong** `0 1 2 1` / 12,
`Death Star` (72) 7 / 14 — the loop length is the *expansion's* length, not
`IdlePhases`, which is why the two disagree on `Ghost` exactly as
`REG-UNITS-018`'s withdrawn clause predicted from the other side. One step is
one animation tick, so at the shipped speed index (16 tps, 62.5 ms) the cycles
are 750 / 250 / 875 / 750 / 875 ms and they scale over the whole nine-arm ladder
— `Bee` runs 500 ms at 8 tps and 125 ms at 32. Every `(direction, phase)` index
lands inside its own direction slot **5/5** and inside the sheet **5/5**, and in
all five the highest idle index is the sheet's **last** frame (108/109, 88/89,
163/164, 98/99, 153/154), which closes the block layout at the top end. Corpus
over the 38 shipped maps: **1740 of 8094** type-6 placements (21.5 %) are of a
class that can fidget, on **34 of 38** maps — `Bee` 608, `Sonic Bat` 580,
`Ghost` 416, `Dragon` 135, `Death Star` **1** (`scn:150.alm`, the last campaign
mission). Four of the five are exactly the four `movementType > 1` classes of
`MOVE-DOM-028`; that is a coincidence of the shipped data, **not** a rule
anything in the image states

**Confidence.** **Medium** (a corpus measurement over one registry and 38 maps,
which caps at Medium by `METHODOLOGY.md`; the arithmetic it re-executes is
`ANIM-IDLE-009`'s and is High) / **High** (the in-slot and in-sheet closure: it
is an exhaustive re-execution of the draw's own index expression over every
direction and every phase of every class, against each sheet's own frame count)

### ANIM-TICK-011

`R0374`, the routine this ledger listed as located and unread, runs once
every 32 counts of the same `0x401` tick (`L02576`..`L01627`, gated
`[L01661] == 0`): it sets `CMapView+0xdc`/`+0xe0` to 1, **clears bit 14 of
every tile word of the map** — `L01659` masks each word with 0xbfff over
`[mapView+0x84] × [mapView+0x88]` words of `[[mapView+0x80]+0xc]`, the map's own
grid — and then walks the same drawable container the driver walks, calling
`vt+0x48` on each (`L02577`). It writes **no** animation field. `vt+0x48`
(`R0554` → `L02578`, also reached once per tick per drawable through
`vt+0x44`'s position-changed test at `L02579`) is the stamp: gated on
`[[mapView+0x9b4]+0x38][player·2] & 8` and `unit+0x102 != 0`, it walks a 41×41
window centred on the drawable, masked by a 41×41 dword table at
`CMapView+0x17cc` (`L02580`), and for each admitted cell executes **four**
bit-set operations (0xc0 into the high byte of the tile word) at `idx`, `idx+1`, `idx+W+1`, `idx+W`
(`L02581`, `L02582`, `L02583`, `L02584`) — **exactly the four corners
`TERR-TILE-044`'s gate ORs together**. The immediate is `0xc0` on the word's
**high byte**, which is why that row's sweep for the 16-bit immediates
`0xc000`/`0x4000`/`0x8000` returned nothing: the failure was the operand width,
not a missing instruction. The two halves also explain that row's own
three-state finding — bit 15 is set by the stamp and cleared by nothing
(`imm:bfff` = 2 hits image-wide, one of them this clear, the other an unrelated
dword mask), while bit 14 is cleared every 32 ticks and re-set by the next
stamp, so `== 0x8000` and `== 0xc000` distinguish *stamped once* from *stamped
this cycle*

**Confidence.** **High** (the clear, the walk, the four ORs and the two gates
are named instructions in three functions read end to end, and the four
displacements are the gate's four corners — an agreement of shape, not of
plausibility) / **Medium** (that this is *the* writer: it was found by reading
the tick's own call chain, and an `imm:` sweep for byte-wide ORs of `0xc0` is
far too common to enumerate, so a second writer elsewhere is not excluded) /
**Unknown** (what the `CMapView+0x17cc` mask holds, what `unit+0x102` and the
`&8` player flag are, and therefore whether the four-corner gate is actually
satisfied in a running game — what falls is `ANIM-OBJ-008`'s and
`TERR-TILE-044`'s *“the arm is unreachable”*, which was inferred from a census
of map **data**; what replaces it is not “it fires” but “unestablished”, and it
needs its own experiment)

### ANIM-VT-012

The three drawable vtables, dumped whole: `CUnit` `L02468`, `CAirUnit`
`L02585` (the immediate its constructor stores, `L02586`), `CProjectile`
`L02587` (the only referrer of its `GetRuntimeClass` stub `R0555`).
`CAirUnit` differs from `CUnit` in **four** of 33 slots — `+0x00`
`GetRuntimeClass`, `+0x04` the destructor, `+0x10`, and `+0x38` the draw-layer
registration `REG-UNITS-061` already named — and slots `+0x28` body, `+0x2c`
shadow and `+0x3c` driver are the *same functions*, so a flier is animated by
the routine this ledger describes and by no other. `CProjectile` overrides all
three: body `R0556`, shadow `R0557`, driver `R0558`, which
is why `callto:R0548` finds exactly two RDATA slots and no third. A consumer
therefore needs one animation model for units and fliers and a **separate** one
for projectiles

**Confidence.** **High** (three vtable dumps on the repaired function table, 0
of 33 slots without a function in each, and each base established from an
instruction or an RTTI referrer rather than from where a run of pointers happens
to start) / **Unknown** (what `R0558` does — the projectile's own driver
is located and unread)

**Amended.** EXP-0569 reads `R0558` whole in
[drive.txt](../experiments/EXP-0569-teleport/evidence/out/drive.txt), through the
return at `L16006`. ANIM-TELEPORT-168 establishes its local countdown and phase
operands. The own driver instructions are no longer unread. The virtual helper
`R1089`, other unread callees, complete object lifetime, scheduling and
native frames remain Unknown; the standing High / Unknown grades are retained.

**Amended.** Only the CProjectile component of the three-whole-table and
zero-of-33-unattributed-function enumeration is partially retracted. The acquired
[projectile_vtable.txt](../experiments/EXP-0569-teleport/evidence/out/projectile_vtable.txt)
attributes a prefix of 21 slots through `+0x50` (`R1089`). Twelve following
dwords have no class attribution, including zero at `L16007` (`+0x54`).
This does not establish the table's exact extent. The CUnit and CAirUnit
33-slot facts stand, as do the projectile body `R0556` at `+0x28`, shadow
`R0557` at `+0x2c` and driver `R0558` at `+0x3c`. The scoped entry in
[retracted.md](retracted.md) withdraws only that CProjectile enumeration.

## Walk cadence and the pacer

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-WALK-013 | The walk phase is advanced by an ODOMETER, and it is the only animation in the engine not advanced by the tick. | High / Medium | ● active | [EXP-0095](../experiments/EXP-0095-walk-cadence/) |
| ANIM-WALK-014 | One straight cell crossing advances the Move timeline by exactly 16 steps — for every unit, at every speed, and the engine fixes it rather than the data. | High / Medium | ● active | [EXP-0095](../experiments/EXP-0095-walk-cadence/) |
| ANIM-WALK-015 | How many walk CYCLES those 16 steps are is data — and the shipped data puts exactly one cycle in one cell on 208 of 262 pairs and leaves 44 unaligned. | High / Medium | ● active | [EXP-0095](../experiments/EXP-0095-walk-cadence/) |
| ANIM-AMBIENT-016 | The world's ambient animation is a THIRD counter on the same pacer, and it coincides with the walk at exactly one movement rate. | High / Medium | ● active | [EXP-0095](../experiments/EXP-0095-walk-cadence/) |
| ANIM-PACE-017 | The game-speed index moves every clock together and moves no ratio — and the pacer is a catch-up loop, not a frame scaler. | High / Medium | ● active | [EXP-0095](../experiments/EXP-0095-walk-cadence/) |
| ANIM-ARM-018 | There is a SECOND walk-advance arm, on a different pair of odometers, and no claim had noticed it. | High / Unknown | ● active | [EXP-0095](../experiments/EXP-0095-walk-cadence/) |

### ANIM-WALK-013

`R0548`'s move arm splits the remaining delta by the ticks remaining
(`L02492`/`L02588` signed divide by the ticks remaining, `unit+0xa0` loaded at `L02548` before
the tail's decrement at `L02481`), applies it to the `/256` position, and then
adds the **Euclidean length of that tick's own displacement** to the clock
`unit+0x94` — squares each per-axis step (`L02589`, `L02590`), sums and
roots them in floating point (`L02495..L02591`), adds the 32-bit clock
`+0x94` (`L02592`), truncates toward zero through the CRT float-to-int
helper R0279 (`L02496`) and stores the result back to `+0x94`
(`L02593`) — then shifts it right by 4 (arithmetic) and stores the result as
the phase at `+0x70` (`L02497`/`L02594`). So `+0x94` is
**distance travelled in 1/256 of a cell**, truncated once per tick, and one
Move-timeline step is **16/256 = 1/16 of a cell**. Every other timeline in the
image is `+1` per tick at the same field: idle `L02550` (an increment), attack
`L02595`, shoot `L02500`, cast/die `L02501` — and a placed object's is
`+1` per tick on a different counter (`ANIM-AMBIENT-016`). The arm also
maintains two **per-axis** odometers, `+0x98 += |sx|` (`L02596`/`L02597`)
and `+0x9c += |sy|` (`L02598`/`L02599`), which the phase does not use
(`ANIM-ARM-018`). **The clock is not reset when a walk starts**: over
`EnumRefs disp:94`, every writer inside the message dispatcher — `L02562`,
`L02600`, `L02563`, `L02564`, `L02565`, `L02568`, `L02566`,
`L02569`, `L02567`, `L02570` — is in the death, turn, attack, shoot or
`0x86`/`0x8a`/`0x8b`/`0x8c` arm, and **none** lies in `[L02516, L02517)`,
the `0x6b` move arm; so consecutive cells continue one odometer. What does reset
it is standing still for one tick with `IdlePhases == 0`, which stores 0 into
both `+0x70` and `+0x94` (`L02506`, `L02507`), so for the 29 classes without
idle art the walk restarts from frame 0 after any pause

**Confidence.** **High** (the arm is transcribed from the raw listing operand by
operand — the rival "a per-tick counter" is excluded by a *present* `FSQRT`, not
by plausibility, and the four tick-driven arms are quoted beside it for
contrast; the reset census is `disp:94`, whose hits are read by address rather
than by function name) / **Medium** (that nothing else writes `+0x94`: a `disp:`
sweep cannot see a wholesale copy of the drawable, and `ANIM-CLOCK-001` already
bounds the same blind spot)

### ANIM-WALK-014

The `0x6b` arm loads the remaining delta from the two per-direction tables at
`L02525`/`L02526` shifted left 8 (`ANIM-MSG-005`), so a straight cell is
`±256` on one axis; the per-tick shares sum to exactly 256 by construction (each
tick takes `rx / ticksRemaining` and subtracts it), and for a straight step
`sqrt(sx² + 0)` is the integer `|sx|`, so **no truncation occurs** and the clock
lands on 256 and the phase on `256>>4 = 16`. Re-executed by `tools/walkcadence`
over all **262** (class, definition) pairs at every shipped `Speed`: **262/262
advance exactly 16**, histogram `16:262`. A **diagonal** cell is `±256` on
*both* axes — `256√2 = 362` in the metric the clock accumulates — but the
per-tick `ftol` truncation removes up to 1 per tick, giving `20:6 21:126 22:130`
over the same pairs. Two consequences a consumer must carry: the frame count per
cell is a property of the **grid**, not of the unit, so a slow unit holds each
frame longer and never skips one; and the walk is the one animation whose rate a
consumer cannot get right by counting ticks

**Confidence.** **High** (an exhaustive re-execution of a transcribed arm over
the whole shipped input domain, not a sample, and the straight case additionally
closes by an arithmetic identity that a rounding error would break — the rival
"the count varies with the unit" scores 0 of 262) / **Medium** (the diagonal
histogram and the 262-pair join: one root, and the `units.reg`↔`Data.bin`
resolution is EXP-0071's rule, cited not re-derived)

### ANIM-WALK-015

The modulus is `class+0x50`, the element count of the
`MoveAnimTime`/`MoveAnimFrame` run-length expansion: `R0395` reads the
two keys at `L02601`/`L02602` (`StrDump fnstr:R0395`), expands them at
`L02603..L02604`, and stores the array's own count at
`class+0x50` (`L02605`); the body draw applies it as
`phase mod class+0x50` (`L02606` Flip arm, `L02607` non-Flip) and indexes
the array at `class+0x40` (`L02608`/`L02609`). Re-expanding the loader's
loop over all 34 `units.reg` classes, `class+0x50` per pair is
`4:6 8:4 10:4 12:8 14:20 16:208 20:8 24:4`. The standard shape is
**`MovePhases = 8` art frames each held two timeline steps**, `L = 16`, one
cycle per cell, on 23 of the 34 classes. The exceptions are exact: `Bee` and
both `Catapult`s run **four** cycles per cell (`L=4`), `Ghost` two (`L=8`), and
the **44 pairs with `L ∈ {10,12,14,20,24}`** — `Squirrel`, `Snake`,
`Ogre (Lord)`, `Turtle`, both heroes, both `Goblin`s, `Sonic Bat` — have
`16 mod L != 0`, so their walk cycle is **not** cell-aligned and its phase at a
cell boundary depends on how far the unit has walked since its last stop.
Nothing in the code requires alignment: it is an authoring convention
`units.reg` mostly keeps

**Confidence.** **High** (the modulus, the array and the builder are named
instructions, and the key binding is a `StrDump` of the loader's own `PUSH`
operands, so the field↔key pairing is read rather than assumed) / **Medium**
(the histogram: a corpus measurement over one registry on one root, which caps
here by rule)

### ANIM-AMBIENT-016

It is neither the walk clock (`unit+0x94`, per drawable) nor the displacement
counter (`mover+0xac`, per mover, simulation side): it is `CMapView+0xa70`,
incremented once per `0x401` tick at `L02475`/`L02610`/`L02476`.
`EnumRefs disp:a70` is **21 hits / 13 owners / 0 orphan**, with exactly one
non-increment writer (`L02611 := 0`, the map view's construction) and no owner
in the drawable module. A placed object reads it **unshifted** —
`frame = Index + T[(animCtr + col + row·col) mod class+0x3c]`
(`L02612..L02613`, `TERR-SPR-042`) — so an object's timeline advances **one
step per tick**, the same cadence as idle, attack and death. The *repaint* is
throttled separately by a latch: the elapsed count is the 32-bit field `+0xa70` less the latch `+0xa74` (`L02614`/`L02615`), `L02616` tests it signed-above 3, and `L02617` writes the latch `+0xa74` — one ambient frame per **4** ticks, and
`disp:a74` is **3 hits / 2 owners / 0 orphan** (the constructor's zero plus
those two), so nothing else in the image touches it. **The arithmetic that
answers the question:** the walk advances `16 / ceil(256/v)` timeline steps per
tick and everything else advances 1, so they are in step **iff
`ceil(256/v) == 16`, i.e. `v ∈ {16,17}`** — **78 of 262** shipped pairs (29.8
%); over the remaining 184 the walk runs between **0.5×** (`Speed 8`, 32 ticks
per cell) and **2.0×** (`Speed 35`, 8 ticks) the universal cadence.
**Falsifiable prediction:** at the map-load speed a `Human Swordsman` at
`Speed 19` on cost-8 ground crosses a cell in **14 ticks ≈ 868 ms** playing
exactly **one** 8-frame walk cycle, so its feet cycle 1.14× faster than a fire
beside it; a `Fat troll` at `Speed 8` takes 32 ticks and cycles at half the
fire's rate. A stopwatch on either refutes this row

**Confidence.** **High** (the increment, the object arm's shift and the latch
are named instructions in three functions read end to end, and both `disp:`
enumerations report 0 orphan; the rival "one shared counter" is excluded by two
disjoint owner sets rather than by argument) / **Medium** (the 78/262 and the
two example durations: a corpus join on one root at `meanCost = 8`, and no
runtime session has been observed)

### ANIM-PACE-017

`R0559` clamps the index to `[0,8]` (`L02618`, `L02619`), selects
`tps ∈ {8,10,12,14,16,20,24,28,32}` through the jump table at `L02620`, and
computes `dtMs` with a **truncating** divide — `L02621`/`L02622` divide 0x3e8 by the selected tps (signed) — storing it at `campaign+0x3f0` (`L02623`) while zeroing
the window index `+0x3e4` and rebasing `+0x3ec`. `EnumRefs disp:3f0` is **7 hits
/ 5 owners / 0 orphan** and `L02623` is its only writer, so nothing else
alters the pace. `R0454` returns unless
`base + (step+1)·dtMs <= timeGetTime()` (`L02624`/`L02625`), and after
running one tick body — the simulation sub-tick `L02626`, then the `0x401`
presentation tick `L02627`/`L02628`, in that order, in one iteration — it
re-tests and **repeats the whole body** while still overdue (`L02629`,
`L02630 JBE`). The step index wraps `& 0xf` (`L02631`) and `base` is re-read
from the wall clock whenever it is 0 (`L02632`), so lateness is discarded
every **16** ticks: a slow machine loses time permanently and a fast one cannot
run ahead. Realised `dtMs` at the nine indices is
`125 100 83 71 62 50 41 35 31`, and only three of the nine divide 1000 — the
map-load default is **62 ms, i.e. 16.13 ticks/s, not 16**. What the index does
**not** change: ticks per cell (`ceil(256/v)`), walk steps per cell (16), object
steps per tick (1) — so the walk:ambient ratio is the same at all nine speeds
and **no speed setting can bring them into step**. **`campaign+0x3e4` animates
nothing**: `disp:3e4` is **20 hits / 9 owners / 0 orphan** and every owner is a
pacer, the speed setter, or the in-game `+`/`-` handler — no renderer reads it

**Confidence.** **High** (the clamp, the ladder, the truncating divide, the
deadline test, the repeat branch, the wrap and the rebase are named instructions
in two functions read end to end, and the three `disp:` enumerations each report
0 orphan; the "no renderer reads `+0x3e4`" is an absence over a complete owner
list, not over a name search) / **Medium** (that `R0454` is the arm a
normal single-player session runs: that is `TERR-ANIM-008`'s selection through
`R0560`, cited not re-derived, and `R0455` is a second pacer of
the same shape that was not read)

### ANIM-ARM-018

The branch at `L02633`/`L02634` to `L02635`, taken when `unit+0x20` is negative — the
class id the driver itself uses as `classes[+0x20]` at `L02636`/`L02637` —
diverts the move arm's tail into roughly 600 bytes that never touch `+0x94`.
They read the **per-axis** odometers instead: `+0x98` divided by 32
(`L02638` shifts right by 5) and by 25 (`L02639` magic `0x51eb851f`,
`L02640` shifts right by 3), `+0x9c` by 26 (`L02641` magic `0x4ec4ec4f`,
`L02642` shifts right by 3), each masked to **8 states**; the state is latched in
`unit+0x30` and re-entered only on change (an equality test against `+0x30` jumps to `L02643`
in every arm), it is keyed on the facing through a 13-entry byte table at
`L02644` into the jump table at `L02645` with facings above 12 falling
to `L02646`, and each state writes a sub-cell draw offset of ±8/256 into
`+0x28`/`+0x2c` (`L02647`..`L02648`, `L02649` forming a base plus doubled index,
`L02650`/`L02651`). This is what the two per-axis odometers of
`ANIM-WALK-013` exist for; the main arm computes them and never reads them.
**Reachability is open and the row does not claim it either way.** Two things
point at unreachable: no instruction image-wide stores a negative immediate into
a `+0x20` displacement (`EnumRefs`, a regular-expression search for immediate stores into that displacement — every
hit on a drawable stores a small non-negative class id, `1..0xb`, `5`, `0x24`),
and **both** draw passes dereference `classes[unit+0x20]` unconditionally before
any sign test (`L02652` loads the class pointer from the class table at the id, then
`L02653` reads the 32-bit field `+0x14` of that class), so a drawable reaching this arm would already
have faulted in its own draw on the same tick

**Confidence.** **High** (the divisors, the magics, the state latch, both tables
and the offsets are transcribed from a full listing of the arm, and the two
odometers' writers are the main arm's own instructions) / **Unknown** (whether
any drawable ever has `unit+0x20 < 0`. Two things would settle it: a classified
`disp:20` write census over the drawable module — the immediate sweep above
cannot see a store from a register, which is how a `Data.bin` absent `−1` would
arrive — or a runtime witness. Until then the arm is located and read, not
attributed)

## Blow display and unit sounds

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-BLOW-019 | When a blow lands the original draws a NUMERAL and plays a sound, and those two are the whole of it — and the engine names the event itself. | High / Medium | ● active (amended, partially retracted) | [EXP-0111](../experiments/EXP-0111-blow-display/), **[EXP-0323](../experiments/EXP-0323-damage-numeral-pacing/)**, **[EXP-0405](../experiments/EXP-0405-hurt-voice-bank/)** |
| ANIM-NUM-020 | The numeral is a 0x24-byte object with a 1000 ms life, drawn in the VICTIM OWNER's colour, and its whole existence is four routines with one caller each. | High / Medium | ● active (amended) | [EXP-0111](../experiments/EXP-0111-blow-display/), **[EXP-0323](../experiments/EXP-0323-damage-numeral-pacing/)** |
| ANIM-NUM-021 | A severity colour is chosen on every landed blow and read by nothing — a live computation with no consumer, which is neither a dead arm nor a dead field. | High / Medium | ● active | [EXP-0111](../experiments/EXP-0111-blow-display/) |
| ANIM-SND-022 | Two hooks, not one — the attacker's swing and the victim's hurt cue — both positional DirectSound, but the hurt hook can switch from the five-element `Sound` array to a filename-composed voice bank. | High / Medium | ● active (amended, partially retracted) | [EXP-0111](../experiments/EXP-0111-blow-display/), **[EXP-0230](../experiments/EXP-0230-non-music-sfx-events/)**, **[EXP-0405](../experiments/EXP-0405-hurt-voice-bank/)**, **[EXP-0474](../experiments/EXP-0474-sfx-spatial-inputs/)** |
| ANIM-STATE-023 | Which arm fires which hook: `ANIM-PHASE-003`'s four hooks are not two arms firing two each, they are three arms firing one or two apiece — and the delay keys are shared, not owned. | High | ● active | [EXP-0111](../experiments/EXP-0111-blow-display/) |
| ANIM-CLOCK-024 | The swing's sound and the swing's damage are timed by two different files, and on the shipped data the sound comes FIRST on 153 of the 157 pairs that answer. | High / Medium | ● active | [EXP-0111](../experiments/EXP-0111-blow-display/) |
| ANIM-094 | The hurt hook's voice-bank field is fixed by the event index alone — k=1 `+0x24` easy.wav, k=2 `+0x28` hard.wav, k=3 `+0x2c` die.wav — whenever `unit+0x18c & 0x11` is non-zero, and k=0 always plays class `Sound[1]`. | High | ✔ promoted | [EXP-0405](../experiments/EXP-0405-hurt-voice-bank/) |
| ANIM-095 | Five `vt+0x68` calls in the client dispatcher emit the hurt event: the `0x73` arm passes 0, 1 or 2 from the drawable's health before the message, and the state-sync stage switch passes 3 on stage 0→1 and 2 on 1→1. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0405](../experiments/EXP-0405-hurt-voice-bank/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| ANIM-096 | For a hero-shaped drawable each hurt branch has one source: the bank follows `+0x18c` bits 0x2 (mage) and 0x4 (sex), the field follows k, and equipment and the drawn class change only the no-damage cue. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0405](../experiments/EXP-0405-hurt-voice-bank/) |
| ANIM-119 | The five voice readers `vt+0x6c`..`+0x7c` each read one bank slot, except `+0x6c` (`command1..3` or `defend`) and `+0x78` (`select1` or `select2`), which draw once from `rand()`; they write only the stamp `unit+0x190`. | High / Medium / Unknown | ● active | [EXP-0445](../experiments/EXP-0445-command-voices/) |
| ANIM-120 | The default drawable constructor sets the voice stamp `+0x190` to 0, so a first command or selection reply is admitted once `timeGetTime` reaches 3000 ms (2000 ms for the selection reply); the copy constructor carries the source's stamp. | High / Medium / Unknown | ● active (amended) | [EXP-0445](../experiments/EXP-0445-command-voices/) |

### ANIM-BLOW-019

The strike `R0246`, read end to end, ends in exactly two calls: the
experience payment `HERO-KILL-027` owns, and `R0561(target, dmg)` at
`L02654`, gated on the target having been alive before the blow or still above
-10. That builder is twelve instructions read whole and sends **opcode `0x73`**
(`L02655` supplies 0x73 as the opcode argument) through `R0562`, and **it never reads the
damage**: `dmg` is pushed at the call site (`L02656`) and its 8-byte callee-popped
frame's second argument is touched by no instruction. What the message carries
is the victim's **new health as a level** — the client stores `msg+0xc` into the
drawable's health at `L02657` — and the **client subtracts** to get the delta,
`L02658` / `L02659` / `L02660`. The client arm is `L02661`, resolved
from the dispatcher's own two tables by RVA with no disassembler in the path
(`evidence/tables.md`), 231 instructions with **0 bytes in range never
disassembled**, and the engine's own name for the opcode sits in that arm's
failure path: `L02662` = `Invalid unit #%d. Command Take damage.` The arm
does five things and stops. It resolves the victim through `view+0x9b8`
(`AI-SELECT-065`), logging and returning when the id is unknown. If `view+0xaa4`
is set **and** the drawable's health exceeds `msg+0xc`, it builds the floating
numeral (`ANIM-NUM-020`). It calls `vt+0x68` with 0, 1 or 2 by remaining-health
band (`ANIM-SND-022`). It stores the new health. And if the victim is the map
view's `+0x138` it posts `0x408` to the two panels at `view+0xe0` / `+0xe4`,
then raises the drawable's repaint flag `+0x10c`. **There is no palette swap, no
overlay frame, no flash and no second sprite** — and the field-masked state sync
of `ANIM-MSG-005` cannot supply one either, being 616 instructions of stores
with no call among them. `EnumRefs callto:R0561` is **5 hits / 4 owners / 0
orphan**: this strike, the structure strike `R0563` (whose target's
health is a `u16` at `+0x42`, not `+0x94`), `R0564` twice and
`R0565`

**Confidence.** **High** for what the strike emits and what the arm does — both
read end to end, every step a named instruction, and the opcode-to-arm binding
decoded from static data / **Medium** for *these two are the only things a blow
produces*: the strike side is an enumeration over one routine read whole, but
the three non-strike producers of `0x73` were not read, so a spell arriving at
the same actor is covered by the arm half and not by the producer half

**Amended.** The fifth owner's own gate is read by `ANIM-074`; the producer
population, the melee/missile/structure synthesis and the
wall_of_fire/poison_cloud cross-reference are given by `ANIM-075`. The band
operand is the health before the message, not the remaining health, and the
state sync is not call-free: its arm holds 22 calls and its stage switch fires
the hurt hook with 3 and 2 (`ANIM-095`, `claims/retracted.md`). Whether any of
those calls draws was not read.

### ANIM-NUM-020

`R0566` constructs it on the arm's own stack (`L02663`) and
`R0567(this, format, dmg)` formats the string at `rec+0x00` — the format
literal is `L02664` = `%d`, so what is drawn is a decimal numeral and
nothing else. `rec+0x04` keeps the number, `rec+0x08` the colour table
`L02665 + (Player+0x8 << 5)` taken from the **victim's** owning `Player`
(`L02666`..`L02667`), `rec+0x0c` / `+0x10` the offset from the victim's own
screen position, `rec+0x14` `timeGetTime()` at birth
(`L02668`, an indirect call through the import slot `L00849`), `rec+0x18` the not-mine flag and
`rec+0x1c` the victim drawable. `R0568` appends it to the map view's list
at `view+0x3f3c` at stride `0x24` and **merges rather than duplicates**: a
record already present with the same `+0x1c` and `+0x20` takes the new damage
**added into its own `+0x04`** (`L02669`..`L02670`). `R0569`, called
once per `0x401` animation tick from `R0334` (`L02671`), steps every
record — `+0x10 -= 2` unconditionally and `+0x0c` by one, **away** from the
local player's own units and toward everyone else's (`L02672`..`L02673`).
`R0570`, called once per frame from the map view's paint `R0379`
(`L02674`), draws and expires: `L02675`..`L02676` take `timeGetTime` less the birth time `rec+0x14` and test the difference against 0x3e8 (unsigned) — past **1000
ms of wall clock** the record returns 0 and is destructed and the array
compacted with a repeated 32-bit string move. Under it, and unless the victim drawable's `+0x78`
is non-zero, it calls `R0571` on the global at `L02677` at
`(rec+0x0c + owner+0x60, rec+0x10 + owner+0x64 - owner+0x68)`, which issues the
same text virtual **twice** at offset positions — a shadow and a face. The
initial offset is the victim's own `vt+0x20()` scaled: 16 horizontally with the
sign taken from ownership, `-0x30` vertically. **The display is optional and
defaults to on**: `view+0xaa4` is set to 1 by the map view's constructor
(`L02678`) and flipped by the arm at `L02679`, which requires the Ctrl
latch `[L00627]` (`AI-KEYMOD-059`) and is reached from vkey `0x4c` alone —
**Ctrl+L** — solved by scanning the handler's own byte table at `L02680` for
every vkey whose arm is that address, 1 of 161 (`evidence/tables.md`). **So the
life is wall-clock and the drift is tick-paced**, and how far a numeral drifts
before it vanishes scales with the tick count at each speed rather than a single
ratio this row names — `ANIM-071` separately narrows when two hits on one victim
merge to sub-tick granularity, and `ANIM-073` gives the per-speed tick counts
and scopes the drift ratio (1:2 against the default speed, 1:4 against the
fastest, 1:3 against 24 tps)

**Confidence.** **High** (all four routines read end to end; `callto:` on each
is **1 hit / 1 owner / 0 orphan**, so the chain has no second entry and no
second consumer; the lifetime, the drift, the stride, the merge and the key are
immediates or static bytes) / **Medium** (that the global at `L02677` is a
glyph blit: it has one writer and 135 reads over 22 owners and was not followed
into the font. What carries *drawn on the map* independently of that is the
position — an offset from the victim drawable's own coordinates — and the
drain's caller being the map view's paint rather than a text control)

**Amended.** `ANIM-071` names `+0x20` and shows the merge window this row's own
`+0x1c`/`+0x20` condition gates is bounded by sub-tick granularity, narrower
than the 1000 ms life stated two sentences later in this same row —
`claims/retracted.md`; the closing ratio is scoped by `ANIM-073` —
`claims/retracted.md`.

**Amended.** `SESSION-370`: on a second machine the record is made when the packets of the server step are drained, with that machine's clock; no pause stops the 1,000 ms.

### ANIM-NUM-021

Between resolving the victim and constructing the numeral the `0x73` arm picks
one of three word arrays by the victim's **remaining** health:
`msg+0xc >= (unit+0x100)/2` takes `L02681` (`L02682`), else
`>= (unit+0x100)/4` takes `L02683` (`L02684`), else `L02685`
(`L02686`); the choice is stored in the stack local at frame displacement 0xfffffaa0. An
operand-text scan of the containing function's complete listing —
`R0509`, 3 500 instructions, **0 bytes in range never disassembled** —
returns **three writes of that slot and zero reads**, and no `LEA` of it either,
so nothing can alias it. The numeral is coloured instead by the owner's player
colour, which `R0566` takes unconditionally because the arm's second
argument is the literal 0 at `L02687` and that constructor has one caller. The
three targets are not strings: they are **word arrays**, written only by
`R0572` at `L02688`, `L02689` and `L02690`, each the store at the
end of a shift-and-OR of three channel fields, i.e. a colour packed into the
surface's own pixel format. **Consequence for a consumer:** rendering the
numeral in a severity colour adds something the original computes on every blow
and then discards, and the bands it would have used are `>= max/2`, `>= max/4`,
below

**Confidence.** **High** (the three-way test and the three writes are named
instructions; the absence of a read rests on a text scan of one function's
complete listing, an instrument that cannot miss a frame-local displacement, and
whose only blind spot — an address taken of the slot — the same scan excludes) /
**Medium** (that the three arrays are colour ramps: `R0572` was read at
the three stores and at its packing idiom, not decoded, so *colour* is a reading
of a shift-and-OR rather than a decoded table)

### ANIM-SND-022

The `units.reg` class record's `Sound` key builds a `CArray` at `class+0xbc`
whose data pointer is `class+0xc0` and element count `class+0xc4`; the loader
reads it at `L02691` and falls back to the parent section when the **count**
is 0 (`L02692`). **The swing** is `CUnit vt+0x64` = `R0573`, fired by
the driver's attack arm (`L02693`) and shoot arm (`L02694`) on the tick
`unit+0x94 == class+0x100`, `AttackDelay`: it reads `Sound[0]` (`L02695`),
does nothing when that element is 0, converts the drawable's map position into a
pan and an attenuation through `R0574` — clamped to 10000 either way at
`L02696` / `L02697`, computed with an `FSQRT` distance and a `log10`
(the log10 arithmetic label is retracted; VIDEO-SFX-088 establishes exp) — and
hands the pair to `R0386`. **The grunt** is `vt+0x68` = `R0575`,
which the animation driver never calls: the `0x73` arm does, with **0** when the
health did not change (`L02698`), **2** when the new health is below
`unit+0x100 / 2` and **1** otherwise, the latter two only while the new health
is above -10 (`L02699`). **Amended by
[EXP-0230](../experiments/EXP-0230-non-music-sfx-events/):** `k=0` plays
`Sound[1]`. For `k` in 1 or 2 it is **throttled per drawable to one in 1500
ms**; after that gate it plays `Sound[k+1]` only when `unit+0x18c` has neither
bit `0x01` nor bit `0x10`. Either bit instead selects the filename-composed
voice-bank receiver identified by `HERO-FIGURE-061`, and the two sources
converge at terminal call `L02700` (`VIDEO-SFX-018`):
`L02701` takes `timeGetTime` less the field `unit+0x190`; a difference below 0x5dc (unsigned)
returns without playing. `R0386` is the channel manager and it is
**DirectSound**: its first act is
`L02702`, a branch on the 32-bit global `L02703` being non-zero, and `[L02703]` is the
out-parameter `R0576` hands to `DirectSoundCreate` at `L02704` /
`L02705`, zeroed again when that call fails. `CAirUnit` shares both hook slots
with `CUnit`; `CProjectile` shares neither. Shipped, **byte-identical on both
roots**: 34 of 34 classes ship exactly **five** elements, and the element a hook
reads is the silent 0 on `Sound[0]` for **3** classes (both unarmed fighters and
the unarmed mage), `Sound[1]` for **10**, and `Sound[2]` / `Sound[3]` for **2**
(both `Catapult`s)

**Confidence.** **High** (both hooks and the three driver arms that fire them
read end to end; the key-to-field binding is a `StrDump` of the loader's own
`PUSH` operands; the element indices, the throttle and the clamps are
immediates; `callto:` on each hook is **2 RDATA slots / 0 code callers / 0
orphan**, so neither is reachable except through a vtable; and the DirectSound
identification is the *same global* the play routine gates on, read at the
`DirectSoundCreate` call site) / **Medium** (the census: `units.reg` re-executed
by the loader's own rule over 34 classes, which caps at Medium by
`METHODOLOGY.md` however exact)

**Amended.** EXP-0230 withdrew the universal registry-array source for the
victim grunt (`claims/retracted.md`); the correction is the inline EXP-0230 note
in the body. The operand of the `0x73` arm's band tests is the stored health
before the message, not the new health (`claims/retracted.md`, `ANIM-095`); the
state-sync stage switch also calls the grunt, with 3 and 2 (`ANIM-095`); and
`ANIM-094` binds each `k` to its bank field.

**Amended by EXP-0474.** Only the former log10 arithmetic label is refuted.
The reached original body uses exp after distance division by 256 and 8;
VIDEO-SFX-088 states the attenuation and pan separately, including clamp and
conversion placement. Original-instruction controls at explicit CW027f are
synthetic execution, not native precision or playback observations. The
hooks, selectors, throttle, shipped population and their grades above stand.

### ANIM-STATE-023

The action jump table at `L02482`, decoded out of the image
(`evidence/tables.md`): 1 move `L02706` · 2 `L02707` · 3 **attack**
`L02708` · 4 `L02707` · 5 turn `L02709` · 6 die `L02710` · 7 **shoot**
`L02711` · 8 **cast** `L02712`. Each hook call is an instruction inside
exactly one arm's own range. **attack (3)** fires `vt+0x64` and nothing else,
when the clock equals `class+0x100` = `AttackDelay` (`L02713` the compare,
`L02693` the call). **shoot (7)** fires `vt+0x58`, the projectile spawn, at
`class+0xfc` = `ShootDelay` and only while `class+0xd4` = `Projectile` is
non-zero (`L02714`, `L02715`, `L02716`), then `vt+0x64` at `AttackDelay`
(`L02717`, `L02694`). **cast (8)** fires `vt+0x60` at `AttackDelay`
(`L02718`, `L02719`) and `vt+0x5c` at `ShootDelay` — or at clock 0 instead,
when `unit+0xa4` is `0x3c` (`L02720`, `L02721`, `L02722`, `L02723`).
**die (6) and turn (5) fire none.** So a swing is action code **3** when the
attacker's reach is 1 and **7** when it is greater — `R0549` chooses on
`actor+0x12c > 1` (`ANIM-MSG-005`) — it is entered by that message and left when
the run counter `+0xa0` reaches 0 and the state is forced to 0 (`L02484`); and
a consumer needs one hook on the melee and ranged swing and a **different** one
on a cast

**Confidence.** **High** (the table is static data read by RVA with no
disassembler in the path, and every call site is an address inside one arm's own
range, the arm bounds coming from the table itself rather than from a function
name)

### ANIM-CLOCK-024

The sound fires at `class+0x100`, the `units.reg` **`AttackDelay`** key (stored
at `L02724`), counted in ticks because the attack arm's clock is `+1` per tick
from 0 and its run is sized from the art (`ANIM-PHASE-003`, `ANIM-RUN-004`). The
blow is fired by `actor+0x6c`, loaded from `Data.bin`'s **`attackChargeTime`**
at attack sub-phase 0 and reaching the strike on the tick it decrements to
exactly 0 (`HERO-CADENCE-023`). Both are counted from the same instant: the
swing start sends the `0x71` / `0x72` message at `L02725` and its caller loads
the countdown at `L02726`, inside the **same call** of the actor's own tick
`R0037`. Joined over the (class, definition) pairs by EXP-0071's
resolution rule and measured **identically on both shipped roots**: of 262
pairs, **105 are excluded** because their `attackChargeTime` cell is **absent**,
not zero — every one of them a `Humans` row, whose charge comes from the
equipped weapon instead (`HERO-CADENCE-023` amendment) — leaving **157** that
carry a template answer. Over those, `attackChargeTime - AttackDelay` in ticks
is `-2:2 +0:2 +1:39 +2:6 +3:34 +4:27 +6:21 +7:4 +8:17 +12:1 +15:4`: the sound
leads the numeral on **153**, coincides on **2**, and trails on **2**.
`len(AttackTL) - attackChargeTime` is **negative on 4** pairs, so on those the
blow resolves after the attack animation has already ended and the unit is
standing again. **The exclusion is the finding's own weak point and is stated as
one**: counting an absent cell as -1 would have produced 105 phantom pairs, all
of them negative, and reversed the conclusion. **Consequence for a consumer:**
the swing frame, the swing sound and the damage are three events scheduled from
three different numbers, and binding any two of them together reproduces the
original on at most 2 of the 157 pairs that answer. Parameters, carried with the
figures: `units.reg` joined to `Data.bin` `Units` / `Humans`, both roots,
**template** columns — a weapon overrides `+0x134` and `+0x135` on 16 of 56
classes (`HERO-CADENCE-023` amendment), and a ranged swing adds `R0245`'s
own `extra = (d*256+128)/200` to the charge, so these are the unarmed melee
figures

**Confidence.** **High** (both clocks, and their common origin, are named
instructions re-read here) / **Medium** (the histograms: a corpus join over one
registry and one table, which caps at Medium by rule, though it was measured on
both roots and agrees exactly; and the 105-pair exclusion is a judgement about
what an absent cell means, argued from `HERO-CADENCE-023` rather than re-derived
here)

### ANIM-094

`R0575` is `CUnit`/`CAirUnit` `vt+0x68` (slots `L02727`,
`L02728`), a thiscall with one stack argument `k` (the callee pops 4 bytes). Read whole:

- `0 < k < 3`: silent while `timeGetTime` less `unit+0x190` is below `0x5dc`
  (1500 ms, `L02729`); otherwise the time goes to `+0x190` (`L02730`)
  before a source is chosen. `k = 0` and `k = 3` skip this gate.
- `k = 0`: `Sound[1]` of the class `[L02113][unit+0x20]`
(`L02731` reads offset `+0x4` of the array at `class+0xc0`), with no flag test, played at
  `L02732` with the attenuation offset `[L02733]`.
- `k ≠ 0` with `unit+0x18c & 0x11` non-zero (`L02734`): `R0577`
  returns the bank, and a `DEC` chain reads `[bank+0x24]` for `k = 1`
  (`L02735`), `[bank+0x28]` for 2 (`L02736`) and `[bank+0x2c]` for 3
  (`L02737`); any other `k` keeps the source 0, which is silent.
- `k ≠ 0` with the mask clear: `Sound[k+1]` (`L02738`).
- Both `k ≠ 0` sources play at `L02700` with the attenuation offset
  `[L02739]`.

`+0x190` is one voice timestamp per drawable. The five other callers of
`R0577` — `R0578`, `R0579`, `R0580`, `R0581`
and `R0582` — test it against 3000 or 2000 ms and store it too; they read
`+0x04`..`+0x20` and never a field at `+0x24` or above.

`R0583`, the bank constructor, sets each field to a 20-byte object that
`R0584` builds from one path: `+0x04`/`+0x08` `sfx\<bank>\select1/2.wav`,
`+0x0c`..`+0x14` `sfx\<bank>\command1..3.wav`, then `sfx\<bank>` followed by
`\retreat.wav` at `+0x18`, `\defend.wav` at `+0x1c`, `\idle.wav` at `+0x20`,
**`\easy.wav` at `+0x24`** (`L02740`), **`\hard.wav` at `+0x28`**
(`L02741`) and **`\die.wav` at `+0x2c`** (`L02742`), with those three
strings at `L02743`, `L02744` and `L02745`. `R0585` names
the eight banks `mf_hero`/`ff_hero` (`L02746`/`L02747`), `mf_merc`/`ff_merc`
(`L02748`/`L02749`), `m_mage`/`f_mage` (`L02750`/`L02751`) and
`m_peasant`/`f_peasant` (`L02752`/`L02753`) (`HERO-FIGURE-061`). Both
roots' `sfx.res` hold all 88 constructed leaves, eight banks by eleven files,
the 24 hurt leaves among them; each EN payload differs from its RU payload.

**Confidence.** **High**: the receiver, the selector, the constructor, the
initializer and the five other callers are read whole from raw bytes; the three
displacements are distinct immediates chosen by `k` alone, which rules out one
field shared by both health branches and a field chosen by any other input; the
strings are read at their pushed addresses; the corpus is an exact set
comparison on both roots.

**Unknown.** A later store into a bank field through a computed pointer. Of the
92 dwords naming an address in `[L02750, L02754)`, 69 name `L02755`..
`L02756`, the gap between the mage and the peasant banks, and 23 name a bank:
the initializer, four static thunks that run the default constructor and
register the destructor, the cleanup, the selector, two address comparisons in
`R0578` (`L02757`, `L02758`) and one read of `mf_merc`'s `+0x08` at
`L02759`. None is a store at an absolute bank address; the constructor writes
the fields through `this`.

### ANIM-095

**The `0x73` arm** (`L02661`) tests the drawable's stored health
`unit+0xfc`, the level before this message; it stores the new level `msg+0xc`
after the call, at `L02657`:

- stored equals `msg+0xc`: k = 0 (`L02698`);
- stored differs and is at most -10: no call (the signed compare at `L02699`);
- stored differs, is above -10 and below half: k = 2 (`L02760`);
- stored differs, is above -10 and at least half: k = 1 (`L02761`);
- half is `unit+0x100 / 2`, truncated toward 0 (`L02762`).

No instruction of the arm from its entry to the band test stores at
displacement `0xfc`. The calls on that path are the drawable's `vt+0x20`
(`R0586`, a five-instruction getter of `class+0xd0`) and, when a numeral
is built, `R0566`, `R0568` and `R0587` (`ANIM-NUM-020`).
`R0566` takes the drawable as its sixth argument, reads its `+0x14` and
keeps the pointer at numeral `+0x1c`; every store it makes goes to the numeral,
the stack or the exception chain. `R0568` is passed two arguments, the
numeral and the list at the dispatcher's `this + 0x3f3c`, and `R0587` is
one tail jump. Neither `R0566` nor `R0568` stores at displacement
`0xfc`; the routines they call were not read.

**The state-sync arm** (`L02530`, opcodes `0x6c`/`0x6e`/`0x6f`/`0x70`,
`ANIM-MSG-005`) saves the corpse stage `unit+0x15a` at `L02763`, applies the
mask-bit-3 store at `L02541`, and switches on the current stage at `L02764`
through the six-entry table `L02543`:

```
current 1, saved 0      action 6 for 2 x DyingPhases ticks, then k = 3   L02765
current 1, saved 1      action 6 re-run for 4 ticks, then k = 2         L02766
current 1, saved 2..5   nothing
current 0, saved != 0   +0x84 = 0, then R0551 when +0x18c & 1
current 0, saved 0      nothing
current 2..5            cases L02767 and L02768, no vt+0x68 call
```

The arm's 1004 instructions `[L02530, L02769)` hold no indirect jump
and no return. Five direct jumps leave for the dispatcher exit `L02770`,
each right after a call to the logger `R0588`; every other path reaches the
switch, so the switch runs on each state-sync message that takes none of those
five exits, whether or not bit 3 is in its mask.

**Census.** A raw scan of `.text` for `FF /2` and `FF /4` through displacement
`0x68`, 8- and 32-bit, with and without SIB, finds 96 matches: 21 are
instruction starts in a linear decode from the nearest routine start, 75 lie
inside other instructions. Besides the five above, the 21 hold four calls that
pass the receiver on the stack (`L02771`, `L02772`, `L02773`,
`L02774`), eight that push 0, 2 or 3 arguments where `R0575` takes one
(`L02775`, `L02776`, `L02777`, `L02778`, `L02779`, `L02780`,
`L02781`, `L02782`), one whose caller pops two arguments after a call
through the table `R0228` returns (`L02783`), and three
one-argument calls on MFC objects identified by `CRuntimeClass` and
vtable (`L02784`, `L02785`, `L02786`). Ghidra 12.1.2 (fresh project,
`RepairVtables` twice) holds 20 of the 21 in 15 functions and leaves `L02771`
undisassembled; `callto:R0575` finds only the two vtable slots, and no dword
names either slot. Its seven same-function pairs of a displacement-`0x68`
load and a call through the loaded value, and the calls through frame-local or stack slots in
the seven functions that also hold such a load, include no one-argument call of
a `+0x68` slot; indirect calls in orphan or undisassembled bytes lie in routines
with no displacement-`0x68` load.

**Confidence.** **High** for the five sites and the condition of each `k`: named
instructions, and the dispatch is the table `ANIM-MSG-005` decodes / **Medium**
that no other emitter exists: the census covers direct, register-held and
stack-held slot calls, and a slot address computed another way, or code outside
both decodes, is not excluded / **Unknown** how often the stage-1 arms run:
which server events send a state sync while a drawable's stage is 1 was not
measured.

**Unknown.** Alternative receiver bindings and native message ordering.
ANIM-133 resolves the three intervening calls for their native bindings:
`L02787` is the campaign record's scalar getter, `R0589` is scalar
with stack stores only, and `R0544` copies 12 bytes into
drawable offsets `0xe4..0xef`, outside stage `+0x15a`.

**Amended.** `EXP-0463`: the voice call of the stage switch is made when the message is handled, after the action stores and before `R0551`, not after the action's ticks (`ANIM-126`). The senders of the stage-1 syncs are the death arm, the negative-health bleed and the session-entry projection (`ANIM-126`); the zero-change `0x73` of event 0 comes from a zero-damage strike (`ANIM-125`). ANIM-133 resolves the three-helper Unknown for native receiver bindings.

**Amended.** `ANIM-765`: the `0x73` arm changes no frame of a body; two stage-1 syncs in one tick make one replay.

### ANIM-096

**Which drawables.** `+0x18c` bit `0x1` marks the hero-shaped drawable
(`HERO-APPEAR-041`, which reads bit `0x4` as the sex axis and bit `0x2` as the
fighter/mage axis). The three routines read here that set it take it from a
wire class or a record's `+0x74` bits, none from an equipment slot:

- `R0590`, for a wire class `T` in `[0x20, 0x40)`: `0x9`, then `0x4`
  when `(T - 0x21) & 1` and `0x2` when `(T - 0x21) & 2`;
- `R0591`, on the view's `+0x3f54` drawable: the word set to 0, then
  `0x2` on a record's `+0x74` bit `0x40`, `0x4` on its bit `0x80`, then `0x9`;
- `R0592`: `0x29`, or `0x2b` on the record's `+0x74` bit `0x40`, then
  `0x4` on its bit `0x80` (`L02788`..`L02789`).

For `T` below `0x1a`, `R0590` sets `0x18` instead, `0x4` from its
parameter's bit `0x80`, and `0x2` for `T` `0x17` and `0x18`: such a drawable
takes the bank through bit `0x10`, the mage pair when bit `0x2` is set, and
otherwise the slot-0 choice between the merc and the peasant pairs.

**Each branch, bit `0x1` set.** Bit `0x1` is inside the receiver's `0x11`
mask, so every `k ≠ 0` takes a bank (`ANIM-094`), and `R0577` returns on
bit `0x2` or bit `0x1` before it reads slot 0 at `+0x15c`:

```
event (ANIM-095)                   k   source (ANIM-094)             gate
0x73, health unchanged             0   Sound[1] of the drawn class   none
0x73, stored >= half and > -10     1   bank +0x24  easy.wav          1500 ms
0x73, stored <  half and > -10     2   bank +0x28  hard.wav          1500 ms
0x73, stored <= -10                -   nothing
state sync, stage 0 -> 1           3   bank +0x2c  die.wav           none
state sync, stage 1 -> 1           2   bank +0x28  hard.wav          1500 ms

bank   bit 0x2 set:   m_mage, or f_mage when bit 0x4 is set
       bit 0x2 clear: mf_hero, or ff_hero when bit 0x4 is set
```

**The no-damage cue.** `k = 0` reads `Sound[1]` of `unit+0x20`, which
`R0551` derives from slots 0 and 1 and the mage bit (`HERO-APPEAR-042`).
Shipped `Sound[1]`, the same on both roots: `units\soft2` for classes 1, 2, 14,
23 and 24; `units\metal1` for 3, 5, 10 and 12; `units\metal2` for 7 and 9;
`units\metal3` for 4, 8, 11 and 13; `units\soft3` for 15. `Sound[k+1]`, the
mask-clear source, cannot be reached while bit `0x1` is set.

For a hero-shaped drawable, fighter or mage, the sex bit picks the `f` bank of
the pair and the mage bit picks the mage pair over the hero pair. Equipment
slots 0 and 1 and the drawn class `+0x20` enter neither the bank nor the field
of any `k ≠ 0` event; they reach only the `k = 0` cue, through `+0x20`.

**Confidence.** **High** for the table given bit `0x1`: every step is a named
instruction in a routine read whole (`ANIM-094`, `ANIM-095`) / **Medium** for
the `k = 0` sample per class: the sixteen ids are `HERO-APPEAR-042`'s, and the
`units.reg` join is re-executed by the loader's rule, which caps at Medium /
**Unknown** whether another store changes a hero drawable's bits later: Ghidra
counts 68 stores to displacement `0x18c` in 39 functions; 13 are the three
writers above and 6 are the dispatcher's, which set or clear only bits `0x8`,
`0x20` and `0x80`; the other 49, in 35 functions, were not classified by object
type.

**Amended.** `EXP-0463`: for a class below `0x1a` the parameter whose bit `0x80` sets the sex bit is server `actor+0x4b`; its sources are the spawner's secondary-key byte and placement flag bit 2, or the Humans-row constructor value (`ANIM-127`).

### ANIM-119

- **Slots.** `CUnit` (`L02468`) and `CAirUnit` (`L02585`) hold the same five routines: `+0x6c` `R0578`, `+0x70` `R0580`, `+0x74` `R0581`, `+0x78` `R0579`, `+0x7c` `R0582`. Ten dwords name them (`L02790..L02791`, `L02792..L02793`) and no direct call does (`evidence/xref-voice.txt`).
- **Common shape.** Each routine calls `timeGetTime` (`[L00849]`), subtracts `unit+0x190` and leaves when the unsigned difference is below its threshold; otherwise it stores the time to `+0x190` before it chooses a source. The bank comes from `R0577` (`HERO-APPEAR-055`), the source is a bank field, `R0574` turns the drawable's position into pan and volume without a branch on its result, and a null field skips the play. A refused call stores nothing; a call whose field is null stores the stamp and plays nothing.
- **Fixed readers.** `+0x70` reads `[bank+0x1c]` (`defend`), `+0x74` `[bank+0x18]` (`retreat`), `+0x7c` `[bank+0x20]` (`idle`), each at 3000 ms (`0x0bb8`), with no `rand()` call.
- **`+0x6c`, 3000 ms.** `r = rand() >> 13` (`L02794`, `L02795`), 0..3. For `r < 3`, or when the bank is `m_peasant` or `f_peasant` (`L02752`, `L02753`; `L02757`, `L02758`), it reads `[bank + 0xc + (r mod 3) * 4]` (`L02796`): `command1..3`. Otherwise (`r = 3`, any other bank) it reads `[bank+0x1c]`, `defend`. Over the 32768 values of `rand()`, a non-peasant bank gives `command1`, `command2`, `command3` and `defend` 8192 each; a peasant bank gives `command1` 16384, `command2` 8192, `command3` 8192.
- **`+0x78`, 2000 ms.** `r = rand() >> 14` (`L02797`..`L02798`), 0 or 1, reads `[bank + 4 + 4r]` (`L02799`): `select1` or `select2`, 16384 values each.
- **State.** The CRT generator (`R0179`, result masked to `0x7fff` at `L02800`, seed in the per-thread block `+0x14`) is the only other state a reply touches; the chooser and `+0x6c` and `+0x78` draw from it (5 of 88 direct call sites). No bank field, index or cycle position is stored. Executed on the original instructions with a sentinel in each of the eleven fields of all eight banks, 192 bank and draw combinations and 40 clock and stamp combinations, the reply is a function of bank, draw, clock and stamp alone: the writes the five routines make are the stamp and nothing else, and the drawable displacements read are `+0x08`, `+0x0c`, `+0xe0`, `+0x15c`, `+0x18c` and `+0x190`.
- **Boundary.** At stamp 0, `+0x6c`, `+0x70`, `+0x74` and `+0x7c` play at clock 3000 and not at 2999, `+0x78` at 2000 and not at 1999. A stamp later than the clock (difference wraps) plays.

**Confidence.** **High** for the five routines' arithmetic, thresholds, fields and stores: each read whole and executed on both roots (EN = RU, one executable), which excludes a fixed slot per gesture, a cycle and a stored index; the only drawable store in them is the stamp. **Medium** for the rand-share count (a direct-call census) and for the unit-wide state claim: a store through a computed pointer to a drawable or a bank, or a bulk copy of a drawable, is outside the sweep. **Unknown** whether the sample service `R0386`, reached at the end of each routine, refuses or queues the request (channel availability, its global at `L02703`); the executed boundary is the call, not a sound.

### ANIM-120

- **Constructor.** `R0593` stores zero to the field `+0x190` (`L02801`) beside `+0x18c` and the other `0x15c` block fields; executed on a block filled with `0xa5`, it leaves `+0x190 = 0` and `+0x18c = 0`. `CAirUnit`'s constructor `R0594` calls it and then sets its vtable (`L02802`, `L02586`).
- **Copy.** `R0595` copies the field `+0x190` from the source object to the destination object (`L02803`, `L02804`). Its only caller is `R0596` (`L02805`), which no direct call or table dword names.
- **Creation.** Direct calls to the default constructor: `L02806`, `L02807`, `L02808`, `L02809`, `L02810`, and `L02811` for `CAirUnit` (`evidence/xref-voice.txt`). `L02807` is the client dispatcher's unit creation block (`ANIM-117`). The drawable is not among the classes the save stream carries (`SAV-STREAM-013`), so no stamp is loaded from a save.
- **Other stores.** The sweep for displacement `0x190` finds 22 register-based stores: 8 on this object (constructor, copy, the hurt hook and the five voice routines) and 14 in 11 other owner routines (nearest-entry owners `R0597`, `R0598`, `R0599`, `R0600`, `R0601`, `L02812`, `R0602`, `L02813`, `L02814`, `L02815`, `L02816`), classed as other objects by their neighbouring fields, not by a receiver proof (`evidence/store-0x190.txt`).
- **Hurt hook.** The hurt hook `R0575` tests the same stamp against 1500 ms (`L02729`, `ANIM-094`), so a hurt reply is admitted at clock 1500, not 3000.
- **First reply.** Executed: after the constructor, `+0x6c` plays no recording at clock 2999 and plays one at 3000. The comparison is unsigned and the clock is `timeGetTime` (WINMM), so a first reply of the five voice readers is refused only while `timeGetTime` is below the threshold.

**Confidence.** **High** for the constructor's value, the copy, and the first-reply boundary. **Medium** that every drawable starts from the constructor: five direct constructor callers and no vtable or clone path were found, and the load path to them was not traced. **Unknown** the stamp of a drawable made by a bulk copy, and the first-reply result in the first 3000 ms after the operating system's clock starts or after the 32-bit clock wraps.

**Amended.** The first reply in the first 3000 ms and after the 32-bit wrap is read in `UNIT-475`: it is refused without a stamp or a draw.

## Projectile driver and draw

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-PROJ-025 | The projectile driver uses a countdown and refreshes a resolved target each positive-count call. | High / Medium | ● active (amended, partially retracted) | [EXP-0139](../experiments/EXP-0139-spell-pictures/) |
| ANIM-PROJ-026 | The projectile's draw: the frame index is `Phases * facing + phase`, `Flip` HALVES the sheet exactly as it does for a unit, and two sprites outside the registry are the smoke. | High / Medium | ● active (partially retracted) | [EXP-0139](../experiments/EXP-0139-spell-pictures/); [EXP-0508](../experiments/EXP-0508-shot-remainder/) |
| ANIM-CAST-027 | (rom.exe) The projectile draw is not uniform: `R0556` switches on the picture id, with six special arms and a smoke trail in the default one. | High / Unknown | ● active | [EXP-0140](../experiments/EXP-0140-cast-art-drawn/) |
| ANIM-PHASECLOCK-028 | (rom.exe) A projectile advances one sheet frame every TWO game ticks, and four picture ids replace that clock with their own. | High | ● active (amended, partially retracted) | [EXP-0167](../experiments/EXP-0167-spell-art/) |
| ANIM-BOLTDRAW-034 | Each 8-byte bolt point is stamped once; all points of one link share its sheet frame, with picture 36 adding five times the link tag and both arms centring by eight pixels. | High | ✔ promoted (partially retracted) | [EXP-0178](../experiments/EXP-0178-bolt-path/); [EXP-0504](../experiments/EXP-0504-bolt-figure/) |
| ANIM-BOLTRAMP-035 | (rom.exe) Pictures 34 and 36 replace the projectile frame clock with a fixed 13-step ramp, and that ramp and the two shipped sheets tile each other exactly. | High | ✔ promoted (amended) | [EXP-0178](../experiments/EXP-0178-bolt-path/); [EXP-0504](../experiments/EXP-0504-bolt-figure/) |

### ANIM-PROJ-025

`R0558` is `CProjectile`'s `vt+0x3c` (`ANIM-VT-012`, vtable
`L02587`). The engine's own names for the fields come from the savegame
loader `R0099`, which reads a `[Prj%d]` section key by key: `x` `+0x08`,
`y` `+0x0c`, `z` `+0x10`, **`picture` `+0x20`**, `dir` `+0x6c`, `phase` `+0x70`,
`lastaction` `+0x74`, `action` `+0x84` (byte), `actiondir` `+0x85` (byte),
`actiontarget` `+0x86` (word), `actionx`/`actiony`/`actionz`
`+0x88`/`+0x8c`/`+0x90`, `actionphase` `+0x94`, `actionsegments` `+0xa0`,
`actionspell` `+0xa4`; the object is `0x14c` bytes and the save also carries
`[Projectiles] Count`, `FreeIndex` and `IDs`. The driver:
`L02817` reads the 32-bit field `actionsegments` at `+0xa0` — when it is 0 it
returns 0 and the object is finished (`L02818` sets the return value to 0), first setting the
view's `+0x74` when `picture` is 13 (`L02819` compares the 32-bit field `+0x20` with 0xd);
otherwise `L02820` and `L02821` fetch `[L02822][picture]`,
`L02823` takes the 16-bit field `+0x86` and walks the world's hash at `+0x9bc` for
`actiontarget`, and `L02824`, `L02825`, `L02826` **overwrite
`actionx`/`actiony`/`actionz` from the target's current position on every tick**
— so tracking is a property of having a target, not of `Homing`, which the
driver never reads; `L02827` calls L02828 to recompute `actiondir` from the
two coordinates; `L02829`..`L02830` is three signed divides by
`actionsegments`, i.e. **`step = (actionx - x) / actionsegments`** in each
axis, a straight line onto wherever the target is now; `L02831` and `L02832`
increment `actionphase`; `L02833` biases `picture` by −13 and `L02834` bounds the
result at 0x33, a `switch` on `picture` biased by 13 and spanning
13..64; and `L02835`..`L02836` set `lastaction = action` and
`actionsegments -= 1` before returning 1. Decompiled rather than cited by
address, the arms are: `0x0d` writes tile bit `0x2000` over a 3x3 block at tick
8; `0x12 0x18 0x1c 0x28 0x2c 0x30 0x34 0x36 0x38 0x3e 0x40` snap to the target
and notify it; `0x14 0x1e` do the same into the target's own slot array at
`+0x128`; `0x22 0x24` take `phase` from a fixed 13-step ramp; `0x33` travels and
raises a quake at tick 8; the former `0x3c` phase=actionphase clause is withdrawn (ANIM-TELEPORT-168); the
default travels with `phase = (actionphase / 2) % Phases`. **So caster-attached,
target-attached, travelling and area are one mechanism**: one class, one array,
one driver, and a `switch` on the picture id. The other spawner of the same
object is `R0603`, a unit's shot, which takes `picture` from the
`units.reg` class record's `+0xd4` and sets `actionsegments` to
`ftol(<distance term>) / 200`. **G2:** the lifetime is a per-object integer with
no clamp in the driver, so a longer-lived cast is a spawner change and touches
no shipped file

**Confidence.** High (the entry, the target re-read, the three `IDIV`s, the
switch bias and the exit are each their own instructions in a dumped listing,
and the field names are the game's own registry keys rather than ours) / Medium
(the per-arm reading, which is decompiled)

**Amended.** The former decompiled picture-60 phase=actionphase clause is partially retracted. ANIM-TELEPORT-168 reads the increment followed by phase=actionphase-1 and direct phase draw. The entry countdown, target refresh, division and remaining per-arm grades stand.

### ANIM-PROJ-026

`R0556` is `CProjectile`'s `vt+0x28`. `L02837`, `L02838` and
`L02839` refuse a `picture` past the global at `L02840` and `L02841`, `L02842`,
`L02843` an empty slot — in both cases **nothing at all is drawn**, which is
what makes `MAGIC-PIC-026`'s seven undefined ids silent rather than a crash.
Then `L02844` with `L02845` and `L02846` subtract `Width / 2` and
`L02847` with `L02848` and `L02849` `Height / 2`, so the art is centred on
the object, minus `z` (`L02850`) and the view's own offset (`L02851`);
`L02852` reads `dir` (`+0x6c`), `L02853` subtracts 8 and `L02854` masks the
result with 0xf, which folds `dir` to a 16-way facing biased by 8;
`L02855` reads `Flip` (the 32-bit record field `+0x30`), `L02856` compares the facing with 8 and
`L02857`/`L02858` form 16 minus the facing, which **mirrors facings 9..15 onto
7..1, leaving nine stored facings**; `L02859` reads the record's `Phases` (the 32-bit field `+0x10`),
`L02860` multiplies it by the facing and `L02861` adds the phase, giving
**`frame = Phases * facing + phase`**, overridden to `frame = phase` when
`RotationPhases == 1` (`L02862`, `L02863`, `L02864`); and
`L02865` biases `picture` by −7, `L02866` bounds the result at 0x35 and
`L02867` reads one byte of the table at `L02868`: a second `switch` on `picture`,
**biased by 7 and spanning 7..60 through a `0x36`-byte arm-index table at
`L02868`** — a different bias and a different span from the driver's.
Decompiled: `Palette == 0` blits through the surface's `vt+0x14` with the shared
the global at `L01248` (`projectiles.pal`) and otherwise through `vt+0x18` with the
sheet's own; `class+0x38 == 0` calls `R0604`, so a projectile's sheet is
loaded **on first draw**, not at start-up; and `picture` 10 and 12 additionally
blit `[L02869][0]` and `[1]` — the two
`graphics\projectiles\smoke%d\sprites.16a` sheets that `projectiles.reg` does
not mention — once per point of the object's own trail array (`+0x13c` count,
`+0x140` pointer). **G2:** the frame formula is the binding limit on the art — a
sheet must hold `Phases * 9` frames when `Flip` is set and
`Phases * RotationPhases` otherwise, so adding a facing or a phase changes a
shipped `.16a` or `.256`'s bytes

**Confidence.** High (every quantity in the formula is its own `IMUL`, `SAR`,
`SUB` or `CMP` in a dumped listing, and the two refusals are their own
conditional jumps) / Medium (the palette fork, the lazy load and the smoke
trail, which are decompiled)

**Amended.** The clause "(`+0x13c` count, `+0x140` pointer)" is retracted
([`retracted.md`](retracted.md)): the trail count is `+0x140` and the data
pointer `+0x13c` (`ANIM-140`). `ANIM-142` gives the frame each trail point
draws. The rest of the claim stands.

### ANIM-CAST-027

The routine is the projectile draw (`MAGIC-PIC-027` fixes `+0x20` as the picture
id and `0x14c` as the object size); it is reached only through the vtable slot
at `L02870`. It looks the record up as `[L02822][picture]`, centres by
the registry's `Width`/`Height` halves, folds the direction (`(dir - 8) & 0xf`,
mirrored above 8 when `Flip` is set), computes `frame = Phases * facing + base`
unless `RotationPhases == 1`, and then forks: **id 7** calls `R0605` and
blits nothing; **id 20** (`healing`) has an arm that falls straight through with
**no blit at all**; **ids 34 and 36** (`lightnin`, `chain`) ignore the
projectile's own position and instead iterate a point list at `+0x114` of length
`+0x118`, stamping the sheet at each `(x-8, y-8)` -- chain adding a per-point
phase of `byte * 5` from the fourth `short` of each 8-byte record, which is what
its 35 frames are for; **id 51** (`Meteor`) forces frame 8 and lifts the sprite
by `0x1c - 4*frame` while its frame is below 8, so the meteor descends; **id
60** (`teleport`) blits the raw `+0x70` frame with no direction fold; and the
**default** arm, after the sprite pass, walks a trail of `+0x140` points at
`+0x13c` and stamps `[L02869][0]` for id 10 and `[1]` for id 12 -- the two
`smoke%d` sheets `R0606` loads and the registry never names. The blit
slot itself is chosen by the record's `Palette` (`REG-PROJ-087`): zero takes
`vt+0x14` with the global at `L01248` and a light level, non-zero takes `vt+0x18` with
the sprite's own table and then `vt+0x38` on the `b` sibling when one exists.
**G2:** every one of these arms is a hard-coded id in `.text`, so re-pointing a
spell's art at a different `projectiles.reg` row moves the art but **not** the
behaviour -- a customisation that gave lightning a new id would lose its
polyline, and one that reused id 20 would get a picture that never draws. That
is an engine limit and lifting it edits `rom.exe`

**Confidence.** High (the switch and every arm read from the raw listing of one
routine, with the vtable offsets confirmed against a side-by-side dump of both
sprite vtables) / Unknown (what the routine's third argument is: it is a light
level on the `.256` arm -- multiplied by `0x200` and added to a table base --
and a raw table **pointer** on the `.16a` arm, and the only value safe for both
is 0. The caller was not read)

### ANIM-PHASECLOCK-028

`ANIM-PROJ-025` reported the default arm as `phase = (actionphase / 2) % Phases`
from a decompilation; the code is a sign-corrected signed halving of the
just-incremented `actionphase` (`L02871` increments it; `L02872`..`L02873`),
a signed divide of that half by the 32-bit field `+0x10` of the record, its `Phases`
(`REG-PROJ-086`, `L02874`), and a store of the remainder as `phase` at `+0x70`
(`L02875`); the same three steps appear at `L02876`..`L02877`
on the sibling arm. When the record pointer is null the arm stores `phase = 0`
instead (`L02878`). The exceptions, from the 52-byte switch table at
`L02879` read out of the PE by section walk: picture **60** takes
`phase = actionphase - 1` with no modulus (`L02880` decrements it), pictures **34**
and **36** take `phase` from a 13-entry jump table at `L02881` bounded by
bounded at 0xc (`L02882`) that yields the constants 4, 3, 2 and 1, and picture
**51** takes `phase = actionphase` raw (`L02883`). The clock is therefore not
the unit clock: `MAGIC-CASTANIM-029` fixes a unit's action frame as the tick
index with no divisor, so **a consumer needs two frame clocks, one per tick for
units and one per two ticks for projectiles.** Corroboration from the shipped
data: the two burst lifetimes that are not the default 16 are 18 and 22
(`MAGIC-BURSTLIFE-034`), against `acid`'s 9 phases and `fireexpl`'s 11 --
`2 * Phases` in both cases, which is one pass under this clock and under no
other divisor. **G2:** the divisor is a `SAR` by 1 in `.text` and the
per-picture exceptions are table entries, so the frame rate of effect art is an
**engine** limit; a sheet's frame count is data and free

**Confidence.** High (the divisor, the modulus and the increment are each their
own instruction in a listing dumped over an address range, the exception table
is read from the PE by section walk, and the competing model "one frame per
tick" is excluded both by the `SAR` and by the two shipped lifetimes agreeing
with `2 * Phases` rather than `Phases`)

**Amended.** Ramp enumeration amended: the 13-entry table yields five distinct
constants, 0 among them, and the full sequence is in `claims/retracted.md`; the
two-tick divisor, the modulus, the increment, the null-record store and the
picture 51 and 60 exceptions stand.

### ANIM-BOLTDRAW-034

The record is written in the generator's rotation loop:
`L02884` and `L02885` store the two 32-bit halves of an 8-byte record slot
(offsets 0 and 4 of slot `index * 8`), assembled from a zero 16-bit word
(`L02886`, local stack offset `0x2c`), the tag byte argument read from `[EBP+0x28]` in the generator's stack frame
(`L02887`/`L02888`, local stack offset `0x2e`) and a zero byte (`L02889`, local stack offset `0x2f`), plus two coordinate words each
produced by the CRT float-to-int helper R0279 on a rotated double. So the layout is
`int16 x; int16 y; int16 zero; uint8 tag; uint8 zero`. Both draw arms iterate
the array at `+0x114` with stride 8 (`L02890` forms the slot address) while
the index is below `+0x118`, read the two coordinate words as sign-extended 16-bit
values (`L02891`, `L02892`), and subtract the immediate 8 from each
(`L02893`, `L02894`) rather than the `Width`/`Height` halves the routine
computed at `L02895` to `L02849`. The **frame** is `+0x70` for picture 34,
the same value for every point of the figure, and `phase + 5 * record[6]` for
picture 36 — `L02896`..`L02897` read the tag byte at offset 6 of the record, multiply
it by 5 and add the phase. The **sheet** is a
constant, not the projectile's own picture:
`L02898` loads the table entry at offset 0x88, `[L02822][34]`, and `L02899` the
entry at offset 0x90, `[L02822][36]`. Neither arm
reads the direction. Both shipped records carry `RotationPhases = 1`, which
already disables `ANIM-PROJ-026`'s `Phases * facing` term, so **no rotation law
reaches these two arms from either side**. **G2:** the 8-pixel centring is an
immediate, so a replacement sheet of any size other than 16 by 16 draws
off-centre; the tag stride 5 is an immediate; the two sheet indices are
immediates, so the art of these two figures cannot be re-pointed by data

**Confidence.** High. Every store, load, immediate and displacement above is its
own instruction in a dumped listing, and all are re-read from the raw image
bytes at their own addresses by `tools/boltpath -mode asserts`, 74 of 74 holding
on three roots. The `RotationPhases` values are a corpus measurement over both
preserved roots (`tools/castflight -mode map`)

**Amended.** The same-frame headline is narrowed from an entire figure to
one link; picture 36 can assign distinct frames to distinct links. The tag
operand is a stack argument, not caller-object+0x28. Those clauses are
partially retracted in claims/retracted.md; MAGIC-275 and MAGIC-280 supply
the exact argument and draw scopes. Record layout and body formulas stand.

### ANIM-BOLTRAMP-035

`ANIM-PHASECLOCK-028` reports that these two picture ids take their phase from a
13-entry jump table at `L02881` bounded at 0xc by `L02882` and
yielding the constants 4, 3, 2 and 1. Read out of the PE by section walk, the
table's thirteen entries in order are the arms `L02900`, `L02901`,
`L02902`, `L02903`, `L02878`, `L02903`, `L02902`, `L02903`,
`L02878`, `L02903`, `L02902`, `L02901`, `L02900`, which write `+0x70` =
**4, 3, 2, 1, 0, 1, 2, 1, 0, 1, 2, 3, 4** for `actionphase` 1 through 13. The
index is `actionphase - 1` and `actionphase` is incremented once per tick at
`L02871` (an increment), so the ramp is one value per tick and consumes the normal
caster route's 13 successful calls (`MAGIC-BOLTSTILL-072`, amended). The fifth constant is 0, which
`ANIM-PHASECLOCK-028` did not list. Two independent quantities agree on the
frame budget: the ramp's range is 0 to 4 and `lightnin` ships **5** phases;
picture 36 adds `5 * (linkIndex mod 7)` to the same ramp, so its range is 0 to
34 and `chain` ships **35** phases, which is `7 * 5`. **G2:** the ramp is a
`.text` jump table, so the flicker pattern of these two figures is an engine
limit; a sheet with a different frame count is a data change that the ramp will
index past or under

**Confidence.** High for the ramp: the table is read out of the PE by section
walk with no disassembler in the path, and the bound, the index and the
increment are each their own instruction. High for the tiling, because the two
quantities come from disjoint instruments — a `.text` jump table and a walked
frame count in a shipped archive, measured on both preserved roots
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration. The agreement between the per-root
data stands as corroboration: the archive frame counts are separate files in each root.

**Amended.** The universal 13-tick lifetime clause is narrowed to normal
caster construction in claims/retracted.md. MAGIC-281 preserves the ramp
but measures route-specific initial phases and countdowns. The thirteen
values and shipped frame-budget agreement stand.

## Retained area effects

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-AREAPHASE-029 | (rom.exe) A retained area-effect cell advances one sheet frame every two game ticks, from the shared object clock plus a per-cell constant offset. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| ANIM-AREAOFFSET-030 | (rom.exe) The per-cell phase offset is the cell's position in the VIEW, not in the world, and the one other animated term in the same feature uses the world position instead. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| ANIM-AREANOSTATE-031 | (rom.exe) A retained area effect carries no per-instance animation state at all, on either side. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| ANIM-AREATRANS-032 | (rom.exe) The blast and the staged modes create ordinary projectiles, so `ANIM-PROJ-025` and `ANIM-PROJ-026` govern them unchanged. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |
| ANIM-WALLFIREFRAME-033 | (rom.exe) `wall_of_fire`'s overlay frame law is not `mod Phases`: it uses five of its sheet's eleven frames, on a 10-tick cycle. | High | ● active | [EXP-0176](../experiments/EXP-0176-area-draw/) |

### ANIM-AREAPHASE-029

`R0607` computes, per arm,
`phase = abs(view+0xa70 / 2 + screenX * screenY) mod Phases`:
`L02904` reads the counter at `view+0xa70`, `L02905` halves it (signed shift
right by 1), `L02906` multiplies it by the 32-bit stack slot at frame offset +0xc,
`L02907` calls the absolute-value helper R0376, `L02908` is a signed
divide by the 32-bit field `+0x10` of the record, its `Phases`
(`REG-PROJ-086`), repeated at `L02909` and `L02910`. `view+0xa70` is
`ANIM-CLOCK-001`'s object and water counter, incremented once per paced
play-loop tick, so the rate is one frame per two ticks, the same rate
`ANIM-PHASECLOCK-028` establishes for a projectile and half the rate
`MAGIC-CASTANIM-029` establishes for a unit action. The offset differs per cell,
so cells of one effect are at different frames in the same video frame. **G2:**
the divisor is a `SAR` by 1 in `.text`; the sheet's frame count is data

**Confidence.** High: every term is its own instruction, re-asserted as bytes on
both roots, and the routine was read whole
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### ANIM-AREAOFFSET-030

The two draw call sites pass `screenX = 32 * viewColumn + 16`
(`L02911` shifts left by 5, `L02912` adds 0x10) and `screenY` = the average of
two per-corner altitude arrays at `view+0xb8` and `view+0xbc` (`L02913`,
`L02914`, `L02915`), both indexed by the cell's row and column **within the
visible window**. `ANIM-AREAPHASE-029`'s offset is their product, so the frame a
given world cell shows is a function of where that cell currently sits on
screen. The `wall_of_fire` light flicker in `R0608` computes its offset
from the world cell instead: `L02916` halves a value (signed shift right by 1) and
`L02917` multiplies it by the 32-bit frame local at offset −0x20 over the cell key's own low byte and
high byte (`L02918`, `L02919`). The two laws are therefore not the same
function of position

**Confidence.** High for both expressions, byte-asserted at their own addresses
in two routines read end to end. That scrolling the map changes a standing
effect's frame is a consequence of the first expression, not a separate
observation; the instrument that would show it is a running original

### ANIM-AREANOSTATE-031

The client stores one dword per covered cell, a mask of active area layers, and
`R0483` writes nothing else into the hash node: the only stores into that
node's payload are `L02920` on the add and `L02921` on the remove, and the
third `+0xc` store in the routine, `L02922`, belongs to `wall_of_fire`'s
separate hash at `view+0xa7c`. The draw recomputes the frame from the shared
counter and the cell's screen position on every pass, so there is nothing to
seed, nothing to reset and nothing to save. Two consequences a consumer needs:
an effect laid later is automatically in phase with an earlier one at the same
screen cell, and the frame does not restart when an effect is re-laid over the
same cell. This is the opposite of the drawable model `ANIM-PROJ-025`
establishes for a projectile, whose phase is its own `actionphase` field

**Confidence.** High: the store is one routine read end to end, and the absence
is structural rather than a search: the hash node has one payload dword and both
writers write the mask into it

### ANIM-AREATRANS-032

The client arm for opcode `0x86` allocates `0x14c` bytes, runs the projectile
constructor `R0609`, writes the message's picture into `proj+0x20`, the
cell centre into `proj+0x8`/`+0xc`, the message's lifetime word `msg+0x0f` into
`proj+0xa0` (`L02923`, `L02924`), which is `actionsegments`, and action code
1 into `proj+0x84`. The three lifetimes the senders write are 16 (`L02925`),
18 for `acid_stream` (`L02926`) and 22 for `fire_ball` (`L02927`). Under
`ANIM-PHASECLOCK-028`'s default clock of one frame per two ticks, 18 is exactly
one pass of `acid`'s 9 phases and 22 exactly one pass of `fireexpl`'s 11. The
default 16 is **not** a whole pass of either sheet it serves: `smallxpl` has 11
phases and `Meteor` 9, and picture 51 takes `ANIM-PROJ-026`'s raw-`actionphase`
arm rather than the default one. A transient burst is therefore not a loop and
is not tied to the effect's duration, but only two of the three lifetimes are
one pass of their own sheet

**Confidence.** High: the allocation, the constructor call and the four field
writes are in one listing read end to end, and the lifetime immediates are
byte-asserted at their own addresses on both roots
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### ANIM-WALLFIREFRAME-033

Arm 1 of `R0607` replaces the record's phase count with the immediate 5
(`L02928`) and biases the remainder by 3 (`L02929`),
so the frame is `abs(counter/2 + screenX*screenY) mod 5 + 3` and only frames 3,
4, 5, 6 and 7 of the 11-frame `firewall` sheet are ever drawn. At one frame per
two ticks the cycle is 10 ticks, against 22 for an 11-phase sheet under the same
clock. The other three arms take the record's own `Phases` (`L02908`,
`L02909`, `L02910`). The `wall_of_fire` light flicker in `R0608` also
divides by 5 (`L02930`) but then takes the low bit of the quotient
(`L02931`), giving 10 ticks bright and 10 ticks dim, so the sprite cycle and
the light cycle have the same period and different waveforms. **G2:** the 5 and
the 3 are `.text` immediates, so the five frames a burning cell can show are an
engine limit that no `projectiles.reg` edit moves

**Confidence.** High: the divisor, the bias and the three unmodified arms are
each their own instruction, byte-asserted on both roots; the eleven-frame sheet
count is `REG-PROJ-086`'s field measured over the shipped `projectiles.reg`
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

## Effect action and spell visuals

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-PARK-039 | (rom.exe) The act state the refusal writes falls outside the actor tick's own state switch, so no state arm runs either — and the value does not identify the spell. | High / Medium | ● active | [EXP-0179](../experiments/EXP-0179-effect-action/) |
| ANIM-044 | (rom.exe) Actor marks rebuild once per paced presentation tick before the unit action branch, then draw around that actor body by signed depth. | High | ✔ promoted | [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| ANIM-045 | (rom.exe) Shield record composition is deterministic and ordered: every Component A source point and pair precedes every Component B source point and pair. | High | ✔ promoted | [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| ANIM-046 | (rom.exe) A Meteor is stationary in world space and draws sixteen exact phases: eight falling stamps of frame 8, then impact frames 0–7. | High | ✔ promoted | [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/) |
| ANIM-047 | (rom.exe) Projectiles have a no-op grid-registration slot and are associated with the separate collection between retained-area phases. | Medium | ✔ promoted (partially retracted) | [EXP-0189](../experiments/EXP-0189-spell-visual-algorithms/); [EXP-0333](../experiments/EXP-0333-drawable-cell-passes/) |

### ANIM-PARK-039

`R0016` writes `actor+0x54 = 0x1a` on both exits of progress arm 4
(`L02932`). Four instructions after the call, the actor tick dispatches on
that field: `L00538` reads the 32-bit field `+0x54`, `L02933` subtracts 1, and
`L02934`/`L02935` branch when the biased index (kept in a frame slot at −0x78) exceeds 0xe, to `L02936` (rel32
`0x806`). `0x1a − 1 = 0x19` exceeds `0xe`, so the branch is taken, and
`L02936` is the routine's epilogue — `L02937` is its return — not a fifteenth arm.
The same value is written by three other sites of the same routine: the
early-out at `L00089`, the `ord+0x09 == 0xff` arm at `L00544`, and the
default progress arm at `L00544`/`L00542`. So `0x1a` is the machine's
"nothing to do" act state and carries no information about why. What the client
draws for an actor in it is a separate question with a separate answer:
`MAGIC-ACTOR-066` reports the unit draw `R0552` holding the animation
frame for the same spell, keyed on the effect record's `+0x0e`
(`2 × id + 8 = 0x30`) on the drawable's own list rather than on `actor+0x144`.
The two hierarchies are disjoint and this ledger's header says only the actor is
serialized, so the animation hold and the action refusal are two consequences of
one spell, independently keyed and independently readable

**Confidence.** **High** (the comparison, its branch displacement, the epilogue
and the four writers of the value are named instructions, byte-asserted at their
own addresses by `tools/effectgate -mode asserts`) / **Medium** for the relation
to the draw: `MAGIC-ACTOR-066` was read and cited, not re-derived, and it grades
its own animation-hold reading Medium

### ANIM-044

The paced `0x401` map tick drives CUnit/CAirUnit; their unit driver invokes
vtable `+0x50` once before its action switch and both vtables bind that slot to
`R0610`. Rebuild finishes before the element countdown decrements. The
compositor centres a mark at `x=unit[+0x60]-Width/2+dx`,
`y=unit[+0x64]-unit[+0x68]-unit[+0x10]-Height/2+dy-depth`; positive depth draws
before that actor body and non-positive depth after it, preserving array order
within each pass. At default 16 ticks/s, one rebuild is one 62-ms paced tick;
game speed scales wall time.

**Confidence.** High. Driver call, two vtable bindings and decrement order are
byte-asserted on all three roots; the anchor/pass split is the independently
reviewed consumer chain.

### ANIM-045

Within one sampled midpoint iteration the source order is
`(+,+),(-,+),(+,-),(-,-)` including duplicates; each source's first record
precedes its second. The shared mark compositor then performs its positive-depth
pass and non-positive-depth pass without reordering inside either subset.
Because `.16a` is alpha-composited, duplicates and this order are visible rather
than set-equivalent geometry.

**Confidence.** High for producer and mark-pass order, reconstructed
independently from asserted loops and stores. Exact host reproduction of x87
transcendental boundary cases remains outside the committed Go hashes.

### ANIM-046

The sender initializes `actionphase=-1`; each paced projectile-driver tick
increments it and picture 51 copies it raw. For phases 0–7 the draw forces sheet
frame 8 and adds `4*phase-28` to y, giving offsets
`-28,-24,-20,-16,-12,-8,-4,0`. For phases 8–15 it uses frame `phase-8` at zero
offset. The object ends on frame 7 and never wraps to frame 8 or the beginning.
Its centred anchor is `x=projectile[+0x50]-Width/2`,
`y=projectile[+0x54]-Height/2-projectile[+0x10]-projectile[+0x68]+yOffset`. At
the default clock the 16 ticks last one second.

**Confidence.** High. Sender initialization, driver increment/store, phase fork
and both frame formulas are byte-asserted on all three roots; all sixteen rows
are enumerated in evidence and independently reviewed.

### ANIM-047

The relevant painter order is: earlier ordinary/alternate CUnit cell
compositions and retained-area selector1; selector3 (+0x90) shadow sweep; the
+0x9d4 collection payload body call; retained-area selector0; selector3 body
sweep; later marker/bar and shroud phases. The late split population is CAirUnit
through its registration override, not every CUnit (ANIM-CATEGORY-084,
ANIM-AIRPASS-086). Selector1 contains the wall_of_fire/wall_of_earth arms;
selector0 contains freezing_cloud/poison_cloud. Earlier ordinary CUnit bodies
are not repainted by the late body sweep. The complete projectile insertion/type
population and native overlap order remain Unknown.

**Confidence.** Medium overall. The original no-registration vtable and painter
order are confirmed, but the projectile-to-collection assignment remains a
type/lifecycle inference. The former all-unit-body population and unconditional
Meteor overlap conclusion are narrowed; no native pixel witness.

**Amended.** The all-unit-body ordering and the unconditional Meteor overlap are
withdrawn (`claims/retracted.md`); the body states the narrowed
selector3/CAirUnit population.

## Numeral merge, pacing and producers

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-071 | The numeral's `+0x20` merge key is the raw campaign sub-tick counter. Matching a victim alone or sharing a 1000 ms display window does not merge two records. | High / Medium / Unknown | ● active (amended) | [EXP-0323](../experiments/EXP-0323-damage-numeral-pacing/) |
| ANIM-072 | `R0509` uses the caller's low argument byte as a wanted opcode: the shared post-dispatch tail returns 1 when the handled message matches. It is not merely an empty-queue retry flag. | High / Unknown | ● active | [EXP-0323](../experiments/EXP-0323-damage-numeral-pacing/) |
| ANIM-073 | The nominal numeral tick-life table is `floor(1000/dtMs)` through that value plus one; it is not a realised bound on a stalled machine. | High / Unknown | ● active | [EXP-0323](../experiments/EXP-0323-damage-numeral-pacing/) |
| ANIM-074 | The general effect applier `R0565` notifies damage in its Token-8 branch only when computed damage is nonzero. | High / Unknown | ● active (amended) | [EXP-0323](../experiments/EXP-0323-damage-numeral-pacing/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) |
| ANIM-075 | The five numeral-producing calls `ANIM-BLOW-019` counts are the complete population for direct calls; every other health-changing path this ledger's own claims identify is cross-referenced against that closed census, not re-read. | High / Medium | ● active (amended, partially retracted) | [EXP-0323](../experiments/EXP-0323-damage-numeral-pacing/) · [EXP-0332](../experiments/EXP-0332-area-damage-overlap/) |

### ANIM-071

In `R0566`, the campaign-object fetch established by `SESS-OBJ-001` is
followed by `L02938`, which reads the 32-bit field `+0x3e0` of that object, and `L02939`, which stores it at `+0x20` of the new record.
`SESS-TICK-026` identifies that field as the sub-tick counter mirrored by opcode
`0x64`. The intervening `L02940`, a load of the stack argument at `+0x8`, leaves the counter unchanged:
there is no shift, excluding the rival that the stored key is the `>>4`
full-tick derivative and permits a sixteen-sub-tick merge window. A separate
`timeGetTime` call writes birth at `+0x14`; it does not supply `+0x20`. The
found branch of `R0568` compares victim `+0x1c` at `L02941` and
sub-tick `+0x20` at `L02942`, both exact dword comparisons. Only identical
keys merge. `L02669`..`L02670` adds damage into `+0x04`;
`L02943`..`L02944` immediately re-formats the text through `R0567`.
No store in that branch refreshes birth, drift, colour or either key, excluding
the rival that merging restarts lifetime or position. The remaining branch is
captured through `L02945`: it appends a full `0x24`-byte record, with array
growth capped at `0x400`. `ANIM-072` establishes the normal paced ordering:
simulation, pump until a `0x64` is handled, then `0x401`. This is a key equality
rule, not a measured wall-time merge bound under delayed delivery This claim
extends `ANIM-NUM-020`.

**Confidence.** High for key identity, exact comparisons and immediate
formatting: named instructions and the full merge routine exclude the full-tick
and refresh rivals. **Medium** for design intent; **Unknown** for transport
batching and correspondence between a received broadcast and the latest server
tick, since `R0611`/`R0562` are unread

**Amended.** The sender, the client loop and the queue are read in `SESS-261`: the key is the number of the last `0x64` handled before the blow, one less than the sub-tick of the blow. Order within a delayed transport is Medium.

### ANIM-072

Entry `L02422`..`L02522` pops from `L00625` with `R0513` and
dispatches on the popped message's `+0x9` byte. At `L02770`..`L02946`, the
shared tail reloads that byte and compares it with the low byte of the first stack argument (`+0x8`); a match
returns 1 (`L02947`..`L02948`), a mismatch re-polls
(`L02949`..`L02950`). The `0x64` arm writes `campaign+0x3e0` and jumps to
that comparison (`L02951`..`L02952`). This reached argument read excludes
the bare-retry-flag rival. A whole-range frame-displacement sweep also finds the
empty-queue read at `L02953`: that path re-polls while the low argument byte
is nonzero or `campaign+0x3dc & 1` is set, otherwise returns 0. **Not every arm
reaches the match tail:** the conditional branch at `L02954` to `L02955` (taken on zero) drains/discards the
remaining queue and explicitly returns 0 at `L02956`..`L02957`. The ten
direct call sites comprise eight that supply 0x64 and two that supply 0; four
callers test the return, including `L02958`, which tests the return value for zero. The normal paced arm
orders simulation (`L02626`), the call supplying 0x64 and the pump (`L02959`..`L02960`),
then a separate virtual `0x401` post (`L02627`..`L02628`). Normal matching
completion therefore applies a sub-tick broadcast before presentation; the
exceptional return and transport freshness are separate boundaries. In the
paused idle path, the call supplying 0 and the pump at `L02961`..`L02962` precedes a distinct
guarded `0x402` virtual post at `L02963`..`L02964`. `SESS-IDLE-007` was
correct to name both operations; the five idle outcomes are specified by
`SESS-IDLE-019`, with the paused command work qualified by `SESS-PAUSE-020`

**Confidence.** High for the two argument reads, reached `0x64` comparison,
bounded direct-call census and separate window-message posts: reproduced static
disassembly excludes the retry-only rival. **Unknown** for server-broadcast
transport through `R0611`/`R0562`, which are not read here;
neither the caller census nor this tail capture proves every dispatch arm's
behaviour

### ANIM-073

Applying `ANIM-NUM-020`'s 1000 ms wall-clock expiry cutoff to `ANIM-PACE-017`'s
nine `dtMs` values `{125,100,83,71,62,50,41,35,31}` gives nominal counts
`{8..9,10..11,12..13,14..15,16..17,20..21,24..25,28..29,32..33}`. The arithmetic
is reproduced in `q3-tick-life-table.tsv`; the extra tick allows different
birth/tick alignment. Drift stays `-2` per tick at every speed, so slower
nominal cadence gives fewer ticks and less total drift, excluding a
speed-independent tick-count or total-drift reading of the wall-clock lifetime.
`ANIM-PACE-017`'s catch-up loop repeats while overdue and discards lateness
every sixteen ticks: actual ticks in a wall-time window can fall below or rise
above the nominal counts. `ANIM-NUM-020`'s aside "a third as far" names no
reference speed. The nominal lower counts give slowest/default = 1:2,
slowest/fastest = 1:4 and slowest/24-tps = 1:3. The aside is unscoped, not
disproved, and no correction to that row is asserted. The exact merge-key
equality is separately established by `ANIM-071` This claim scopes the
reference-speed comparison; it does not overturn `ANIM-NUM-020`.

**Confidence.** High for the nominal arithmetic from two published constants and
for fixed per-tick drift excluding speed-independent total drift. **Unknown**
for realised timing, catch-up and rendering on a running original; no stopwatch
observation was made

### ANIM-074

The whole routine `R0565`..`L02965` dispatches on Effect Token `+0x0c`: 8
at `L02966`, 12 at `L02967`, 17 at `L02968`, otherwise general apply
through a virtual call of the slot at offset 0x48 with the argument 1 at `L02969`. `ITEM-EFFDISP-075` states
that the equipment grammar makes Token 0, not 8/12/17. This capture did not
identify an item equip/use producer. `MAGIC-POISONINPUT-157` now identifies the
Poison Cloud arm as a spell producer of Token 8; it does not establish a
separate item equip/use producer. Its damage arm starts with `-magnitude` from
`this+0x40` and, for nonzero `target+0xc6`, scales by `(100 - target+0xc6)/100`
and adds `0.5` before truncating conversion (`L02970`..`L02971`). The
captured PE constants are `L02972 = 100.0` and `L02973 = 0.5`.
a zero-result test (`L02974`/`L02975`: the local at frame offset −0x4 against zero, branching to `L02976` when equal) skips both the health write
and notification; `L02976` jumps to `L02977`, which reaches the epilogue. This real
zero-result branch excludes unconditional notification once magnitude is
computed. Otherwise it writes `target+0x94 -= computed`, runs the
Building-repair check, and calls `R0561(target, 0)` with L00522 as the receiver
at `L02978`..`L02979`. The same zero `dmg` argument agrees with
`ANIM-BLOW-019`'s builder reading. `HERO-HEALTH-032` names this writer without
reading its gate; the retained `R0565` corpus search scopes that novelty This
claim closes the `R0565` clause of Open item 10.

**Confidence.** High for Token dispatch, resistance constants, zero gate and
notify arguments: the full routine and PE constant reads exclude the
unconditional-notify rival. **Unknown** for a separate item equip/use producer;
the Poison spell producer is joined by `MAGIC-POISONINPUT-157` and
`MAGIC-POISONREFRESH-158`

**Amended.** Poison producer amended (`claims/retracted.md`):
`MAGIC-POISONINPUT-157` identifies the Poison Cloud arm as a spell producer of
Token 8, and an item equip/use producer remains Unknown.

### ANIM-075

**The complete population of numeral-producing calls is the five `ANIM-BLOW-019`
already counts, full stop for direct calls; every other health-changing path
this ledger's own claims name is cross-referenced against that closed census,
not re-read.** `ANIM-BLOW-019`'s `EnumRefs callto:R0561` (5 hits / 4 owners / 0
orphan) is a complete direct-call census: melee/general strike `R0246`,
structure strike `R0563`, area `R0564` (twice) and, by `ANIM-074`,
the general effect applier's Token-8 branch `R0565` (a general
dispatcher, not an item-specific one; `MAGIC-POISONINPUT-157` now identifies the
Poison spell producer). **Melee and missile are the same producer, delayed, not
two paths**: `ANIM-MSG-005` names `R0549` — called only from swing-start
`R0245` — as the sole chooser between opcode `0x71` (melee) and `0x72`
(missile); `UNIT-STRUCTDELIVERY-065` shows both "remain in action 3's countdown
and reach `R0001` at phase-5 expiry" regardless of which opcode was sent,
and `UNIT-STRUCTDAMAGE-064` shows that same `R0001` branches only on the
TARGET's own vtable — unit to `R0246`, Building to `R0563` — both
numeral producers, so a missile hit produces the identical numeral a melee hit
does, later by the projectile's own travel countdown, and a Building under
physical attack gets one too. **Wall_of_fire and poison_cloud share the same
outer dispatch and differ only in inner class**: `MAGIC-AREATICK-036`'s own
corpus count places both in the six "cloud"-mode `AreaEffect` spells, so their
per-tick call into `R0267`'s target apply is identical. `MAGIC-ARM-014`
shows `wall_of_fire` is one of "the seven pure damage spells" whose kind-parsed
Effect-building arm never executes because it carries positive scratch damage,
and `UNIT-AREADIRECT-072` independently reads that same fork in `R0003`:
"positive scratch damage takes its generic damage arm" — the arm that installs
`Effect_DirectDamage`'s vtable (`L02980`, `+0x3c = R0564`) rather than
base-`Effect`'s (`L02981`, `+0x3c = R0612`). `poison_cloud`'s `Effects`
column ("health=-2") is instead parsed by the kind-lookup arm
(`MAGIC-EFFECT-015`), which builds the base-`Effect` object. The former
inference from `R0612`'s absence in the direct-call census to Poison
changing health with NO numeral is retracted. First attachment and periodic
ticking invoke base Effect virtual `+0x40`, reaching `R0565`'s Token-8
branch; nonzero computed damage writes HP and calls `R0561`, while zero
skips both (`ANIM-074`, `MAGIC-POISONINPUT-157`, `MAGIC-POISONREFRESH-158`,
`MAGIC-POISONPHASE-159`). This establishes the local notification call, not a
drawable numeral or client pacing. **What this claim does not establish**: no
claim, including this one, reads the instruction that writes `wall_of_fire`'s
own scratch-damage columns as positive — `MAGIC-ARM-014`'s classification of it
as one of the seven is itself the evidence; and the same reasoning was not
extended to `fire_arrow`, `lightning` or `prismatic_spray`, three of the seven
that are not among `MAGIC-AREATICK-036`'s ten `AreaEffect` spells and so never
reach `R0267` through this route at all — how their damage is delivered
is untraced here. **The broader census**: `HERO-ZERO-070`'s 36-writer
attribution of `+0x94` names heal, removal from the map, constructor, template,
load, script action and the clock (regen/decay) alongside "a blow"/"an effect"
as causes of a health change; none of those other categories' write sites is
among `ANIM-BLOW-019`'s four owners, so by the same closed census they change
health with no numeral

**Confidence.** High that the five-site, four-owner census is exhaustive over
direct calls (`ANIM-BLOW-019`'s own enumeration, `0` orphan) and that
melee/missile/structure share one producer (three claims' own instructions,
cross-read rather than re-disassembled) / High that wall_of_fire's
positive-damage classification routes it through `UNIT-AREADIRECT-072`'s own
"generic damage arm"/`DirectDamage` fork, agreeing across two independently
authored claims / **Medium** overall: neither claim names wall_of_fire's own
cast-time instruction by address, the three non-`AreaEffect` pure-damage spells
are outside this cross-reference entirely, and an indirect call to
`R0561` outside the direct-call census would not be seen by it

**Amended.** Poison notification inference amended (`claims/retracted.md`): the
intervening virtual `+0x40` application reaches the Token-8 body, which calls
`R0561` when computed damage is nonzero. The inference that periodic
reapplication changes health with no numeral is withdrawn; notification is
shown, a visible numeral is not. The five-site direct-call census stands.

## Drawable registration and cell composition

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-REGISTER-083 | (rom.exe) Registration selectors 0,1,2,3,4 map to view fields +0x98,+0x94,+0x8c,+0x90,+0x9c respectively. | High | ✔ promoted (amended) | [EXP-0333](../experiments/EXP-0333-drawable-cell-passes/) |
| ANIM-CATEGORY-084 | (rom.exe) The category join uses actual runtime-class tables, not the informal word unit. | High / Unknown | ✔ promoted | [EXP-0333](../experiments/EXP-0333-drawable-cell-passes/) |
| ANIM-CELL-085 | (rom.exe) Ordinary and alternate CUnit populations participate in different per-cell compositions. | High | ✔ promoted | [EXP-0333](../experiments/EXP-0333-drawable-cell-passes/) |
| ANIM-AIRPASS-086 | (rom.exe) The separated late shadow and body sweeps read selector3 storage (+0x90), reached by CAirUnit registration. | High / Medium | ✔ promoted | [EXP-0333](../experiments/EXP-0333-drawable-cell-passes/) |
| ANIM-DRAWGATE-087 | (rom.exe) Both structure body phases accept signed drawable+0x78<2. | High | ✔ promoted | [EXP-0333](../experiments/EXP-0333-drawable-cell-passes/) |
| ANIM-WALKORDER-088 | (rom.exe) The painter composition has nine cell sweeps and one intervening non-cell collection walk. | High | ✔ promoted | [EXP-0333](../experiments/EXP-0333-drawable-cell-passes/) |

### ANIM-REGISTER-083

The five-entry switch in `R0613` reads `L02982`. Registration first
requires drawable+0x4c nonzero. Selector1 writes the supplied pointer over the
inclusive prepared +0x3c/+0x40..+0x44/+0x48 rectangle; the other four select one
anchor using virtual dimensions and +0x28/+0x2c, bounded to columns
[-3,visibleCols+3) and rows [-3,visibleRows+7). Index is
`(row+3)*(visibleCols+6)+col+3`. `R0614` clips the prepared rectangle. A cell
stores one pointer, so a later write replaces it. The out-of-table arm uses the
selector argument as a pointer, not a validated default plane. Native refresh
order, competing last writer and stale-entry lifetime remain Unknown.

**Confidence.** High for the complete switch, store/clip instructions and
conditional instruction vectors. No native lifetime or malformed-memory safety
claim.

**Amended.** `ANIM-670` answers the Unknown on the last writer: the pointer written last in the order of the rebuild stays, and the others are not drawn.

### ANIM-CATEGORY-084

CBackPack calls registration selector0; CStructure and the three bridge tables
call selector1. CUnit calls selector2 only while unsigned byte +0x15a<2 and
(+0x18c&0x80)==0, otherwise selector4. CAirUnit calls selector3 without either
test. Thus a stage1 CUnit can remain in selector2 and a stage0 CUnit can use
selector4. The CUnit/CAirUnit body and shadow slots share targets
R0552/R0553 while their registration slots differ. CProjectile
registration is a bare return. CAirUnit construction also writes +0x10=16; this
is separate from the registry Z value. The broader server-Sack/client-CBackPack
message join and native reachability of synthetic stage/flag combinations are
not established here.

**Confidence.** High for the joined vtable records and complete producer bodies,
with 36 CUnit/CAirUnit branch vectors. Unknown for untraced lifecycle
populations.

### ANIM-CELL-085

In the earlier cell sweep, selector4 shadow/body dispatches at L02983/L02984
precede CBackPack shadow/body at L02985/L02986 within that cell. A later
cell sweep dispatches non-flat structure body at L02987, selector2 shadow/body
at L02988/L02989, an optional auxiliary +0x18 dispatch at L02990, the
map-byte static-object path, then retained-area selector1 at L02991. Static
objects use the map-byte/class-array path rather than a joined drawable
registration selector; their cull at L02992 can skip both shadow and body.
Presence/visibility/shadow gates apply independently. These are call-order
facts, not an unconditional pixel-overlap result.

**Confidence.** High for complete painter control flow, actual loads/dispatches
and the selector4/CBackPack gate vectors. Auxiliary marker meaning, pixel
coverage and unrelated helper side effects are not promoted.

### ANIM-AIRPASS-086

The complete shadow sweep calls L02993; the non-cell +0x9d4 collection walk
calls L02994; retained-area selector0 runs at L02995; the complete body
sweep calls L02996. Retained-area selector1 already ran inside the earlier
main cell sweep. These area selectors belong to R0607 and are a different
domain from registration selectors. Ordinary selector2 and alternate selector4
CUnit body calls occur earlier, so the late body phase cannot be called all unit
bodies. The projectile-to-collection interpretation of amended ANIM-047 remains
Medium: CProjectile has no grid registration, but complete insertion/type
population is unjoined.

**Confidence.** High for the selector/storage/control-flow join; Medium for the
inherited projectile-list type interpretation. No native pixel or
insertion-order witness.

### ANIM-DRAWGATE-087

Their Flat predicates are opposite: nonzero early, zero in the main cell sweep.
The main body is called at L02987 before the later +0x78==0 test guarding
rectangle/mark work; that later test is not a body gate. The complete CStructure
body contains no +0x78 test. Selector2/3/4 and CBackPack body paths require
+0x78==0. Selector2 additionally queries key0x26 through R0615: when found,
the tested indexed 16-bit mask must contain bit8. This does not assign a new
meaning to that key. Shadow calls have their separate global enable gate; it can
skip the whole selector3 shadow sweep without skipping the body sweep.

**Confidence.** High for the inspected local predicates and 36 conditional
painter vectors. No assertion that malformed signed fog values or every tested
lifecycle combination occurs natively.

### ANIM-WALKORDER-088

Retain phase labels1..10 with phase6 denoting the collection, not a cell sweep.
Phases1..5,7..8 iterate rows -4 through visibleRows+7 ascending and columns
visibleCols+3 through -4 descending. The phase9 marker/bar walk is narrower:
rows -3 through visibleRows+6 and columns visibleCols+2 through -3. Phase10
shroud is column-major: columns 0..<visibleCols and rows 0..<visibleRows+4,
ascending. Within a drawable cell sweep, later cells have greater row or equal
row and smaller column; across phases, the earlier phase finishes before the
later one regardless of coordinates. Dispatch guards further reduce the visited
population; visit order alone does not guarantee opaque pixel overpainting.

**Confidence.** High for the complete painter branch/initializer/index operands.
Decoder instruction totals are instrument measurements, not game properties; no
runtime pixel equivalence claim.

## Picture-7 coordinate callback

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-097 | In the inspected picture-7 callback, each admitted pixel is a whole 16-bit word copied in place from the current buffer through a signed coordinate map. | High | ✔ promoted | [EXP-0416](../experiments/EXP-0416-projectile-callback/) |
| ANIM-098 | The visited initializer constructs picture 7's shared coordinate map with 20 and 16, producing 19 by 19 source pairs and write offsets -18..18 around its centre. | High | ✔ promoted | [EXP-0416](../experiments/EXP-0416-projectile-callback/) |
| ANIM-099 | The inspected picture-7 callback clips each copy's destination and source separately against its captured active rectangle; rejected copies preserve the destination. | High | ✔ promoted | [EXP-0416](../experiments/EXP-0416-projectile-callback/) |
| ANIM-100 | The reached picture-7 draw passes a shared map and projected centre coordinates, bypassing the computed sprite frame, facing and registry-centred extents. | High | ✔ promoted | [EXP-0416](../experiments/EXP-0416-projectile-callback/) |

### ANIM-097

Callback R0605 reads the buffer base at L01168 and its stride in words
at L01169. Receiver+0 contains row pointers; each entry is a pair of signed
16-bit source offsets. For indices i and j descending from receiver[+0c]-1
to 0, it copies the four reflected offsets in this order: (+i,+j), (+i,-j),
(-i,+j), (-i,-j), from the corresponding signs of (sx,sy).

Each copy reads and stores two bytes in the same buffer. It preserves the
entire word, with no channel conversion or blending in the complete bounded
body. It has no sprite or palette input. Axes and the centre are copied more
than once. No source snapshot is created by this callback.

**Confidence.** High for the bounded body: 195 raw instructions and four word
stores, confirmed by independent decoder boundaries and original-instruction
replay. The live map fits both snapshot and in-place models. A synthetic
overlap map distinguishes them by two final words; only the in-place model
matches the original instruction trace.

**Unknown.** The actual buffer RGB masks, previous-frame retention and native
compositing remain unobserved. Copying a packed word does not establish them.

### ANIM-098

Initializer R0616 calls constructor L02997 with A=20 and B=16. It stores
the returned 16-byte map object at L02998. Its +4/+8 fields hold A/B; +0c
holds N=trunc(sqrt(A*A-(A-B)*(A-B)))=19.

Builder L02999 defines f[0]=1 and f[k]=k/(20*sin(atan(k/4))) for k=1..18.
For i,j=0..18, k=trunc(sqrt(i*i+j*j)+0.5). If k<19 the source pair is
(trunc(i*f[k]+0.5),trunc(j*f[k]+0.5)); otherwise it is (i,j). The original
R0279 conversion helper temporarily selects truncation toward zero and
restores its incoming x87 control word.

The live callback writes a 37 by 37 square, with identity copies in its outer
corners. A unique-word 75 by 61 synthetic background at centre (37,30) receives
1444 copies at 1369 distinct words; 1084 final words change. A constant word
background has no changed words. Reapplying to the first output can change it
again; the callback is not generally idempotent.

**Confidence.** High for the visited construction and reached 20/16 mapping.
Original x87 replay and an independently expressed model agree on all 361
entries and five smaller valid synthetic parameter pairs with control word
037f. The square-root simplification is a real-arithmetic identity, not a claim
of every transcendental implementation's identical rounding.

**Unknown.** Other precision modes, invalid/custom constructor parameters,
initialization failures and indirect changes to the shared map remain open.

### ANIM-099

The callback snapshots the RECT at L01503 through R0372/CopyRect. Every
quadrant first calls imported PtInRect for the destination; on success it
calls the same API for the source, then copies only if both succeed. It neither
clamps the source nor rejects an entire straddling effect.

The rectangle contract includes left/top and excludes right/bottom. Empty and
inverted rectangles reject the selected point population. A synthetic admitted
destination whose two reflected sources lie outside the rectangle produces no
write. Four edges, one corner, an inset rectangle, an outside centre and an
empty rectangle preserve all guards and match the per-copy model.

**Confidence.** High for the complete local two-test/store gates. Original
callback replay bridges the imported APIs to native host user32 on synthetic
structs; 20 separate rectangle cases check the boundary contract. This is a
static/synthetic result rather than an original game's native rendering witness.

**Unknown.** The actual native rectangle/surface supplied during play and the
original 32-bit OS linkage are not observed.

### ANIM-100

Draw R0556 is projectile vtable+28 at L02870. The picture-7 switch arm
calls R0605 on the object at [L02998] (the `this` argument), x=P[+50], and
y=P[+54]-P[+10]-P[+68], using 32-bit arithmetic. The callback pops 8 bytes
on return. The registry count and nonnull-slot guards still apply.

The arm reloads stored coordinates after the ordinary width/height halves,
direction fold and frame computation. It supplies no phase or draw-entry
argument. The complete callback reads no clock and changes no map entry.
Position, height, the underlying buffer and clipping remain output inputs;
unchanged centre alone does not imply unchanged pixels.

**Confidence.** High for the bounded handoff and body. Six synthetic prefix
cases per locale independently vary spatial fields and phase/facing/registry
extents, and exercise null/count refusals. EN/RU images are byte-identical.

**Unknown.** The complete invocation schedule and indirect map mutations remain
open. Three classified whole-image absolute references to the shared pointer
do not establish that aliases or bulk writes cannot change its object.

## Physical shot flight, direction and the Fire_Ball burst arm

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-101 | The projectile driver's default arm moves a record each call by the truncated quotient (action - position) / actionsegments per axis; stored arrow, bolt and rock records from three original saves reproduce exactly. | High | ● active | [EXP-0430](../experiments/EXP-0430-physical-projectiles/) |
| ANIM-102 | `L02828` turns a vector into a 16-way direction (0 north, 4 east, 8 south, 12 west, y down) from slope bins 1/4, 3/4, 4/3 and 4 in each quadrant; the saved actiondir of three records agrees. | High | ● active | [EXP-0430](../experiments/EXP-0430-physical-projectiles/) |
| ANIM-103 | Picture 13 (`fireexpl`) draws frame (actionphase / 2) mod 11 for 22 calls; its driver arm acts when actionphase is 4 (a 3x3 cell registration) and 8 (an OR of tile-word bit 0x2000 over the 3x3 block). | High / Medium | ● active (amended) | [EXP-0430](../experiments/EXP-0430-physical-projectiles/) |
| ANIM-109 | Projectile records of picture 14 or more come only from the cast spawner (even picture 2*spell+8), client arm 0x86 (odd: 17, 27, 51), arm 0x8b, arm 0x8c (picture 36) and the loader; no shipped unit class has Projectile above 12. | High / Medium | ● active | [EXP-0432](../experiments/EXP-0432-projectile-pictures/) |
| ANIM-110 | The only immediate stores of opcode 0x8b and 0x8c are in `R0617`/`R0618` and `R0619` (spell 14, picture 36), reached via `R0268` from the actor tick `R0037`; two register-form writers stay unresolved. | High / Medium | ● active (amended) | [EXP-0432](../experiments/EXP-0432-projectile-pictures/) |
| ANIM-111 | Every Fire_Ball area effect, from any actor or the siege rider, is built by `R0003`, waits in a SpellTransport of distance/384 ticks and ends in one blast-arm 0x86 (picture 13, 22 calls); shipped data gives no second 0x86. | High / Medium | ● active | [EXP-0432](../experiments/EXP-0432-projectile-pictures/) |
| ANIM-112 | An area effect stores spell id at +0x0c and picture 2*spell+9 at +0x0e; in shipped data only spells 2, 4, 9 and 21 send that picture in an 0x86 (13, 17, 27, 51), the other area-effect spells send 0x87 masks. | High | ● active | [EXP-0432](../experiments/EXP-0432-projectile-pictures/) |
| ANIM-113 | In `R0260` and `R0454` one timer step runs the simulation step, the client dispatcher, then the 0x401 pass, which sweeps the actor map (CUnit driver `R0548`) before the record map (CProjectile driver `R0558`). | High / Medium | ● active (amended) | [EXP-0441](../experiments/EXP-0441-shot-timing/) |
| ANIM-114 | A Fire_Ball burst record is built by client arm 0x86 from a message the inner effect's first tick sends; an effect appended in the walk's last visit waits for the next walk, and same-step delivery is not traced. | High / Medium | ● active (amended) | [EXP-0441](../experiments/EXP-0441-shot-timing/), [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md), [EXP-0820](../experiments/EXP-0820-rom1-runs-10/EXP-0820.md) |
| ANIM-115 | A catapult or ballista Fire_Ball rider builds one area effect and one SpellTransport and appends only the transport; the damage message 0x73 follows, and the burst 0x86 comes later from the inner effect. | High / Medium | ● active (amended) | [EXP-0441](../experiments/EXP-0441-shot-timing/) |
| ANIM-121 | On the local peer path the flush `R0611` appends the packets to the client endpoint's receive list in the same call, so the client dispatcher of the same timer step dequeues them: the flush-to-dequeue delay is 0 ticks. | High / Medium | ● active | [EXP-0453](../experiments/EXP-0453-shot-burst/) |
| ANIM-122 | No routine read builds a world record for a projectile picture of 14 or above except the cast spawner, the loader and client arms 0x86, 0x8b and 0x8c; the writers `ANIM-110` left open write no projectile opcode. | Medium / Unknown | ● active | [EXP-0453](../experiments/EXP-0453-shot-burst/) |
| ANIM-123 | The Fire_Ball burst message carries picture 13, the cell, and a segment word of 22, and the client builds a 0x14c-byte record from them with no size field: its footprint registration is a constant 3 x 3. | High / Medium | ● active | [EXP-0453](../experiments/EXP-0453-shot-burst/) |
| ANIM-124 | Client arm 0x73 applies the damage message when it is dispatched: it sets the target's hit points from the message and reads no burst or projectile state, so a pending burst does not delay or queue it. | High / Medium | ● active | [EXP-0453](../experiments/EXP-0453-shot-burst/) |
| ANIM-125 | The server builds damage message 0x73 only for an actor target; of its five senders, only the unit strike sends it for zero damage, so hurt event 0 comes only from a zero-damage unit strike leaving the target above -10. | High / Medium | ● active | [EXP-0463](../experiments/EXP-0463-hurt-voice-event/) |
| ANIM-126 | Identified senders of state syncs giving hurt event 3 or 2: the death arm, the negative-health bleed, the session-entry projection and a heal leaving a body at 0 or below; other projector sites were classified by mask only. | High / Medium | ● active (amended) | [EXP-0463](../experiments/EXP-0463-hurt-voice-event/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| ANIM-127 | For a person class below 0x1a, the setter's stack value is server actor+0x4b: spawner bytes when the placement's secondary key word is non-zero, otherwise the Humans-row constructor value; its bit 0x80 is the sex bit. | High / Medium | ● active (amended) | [EXP-0463](../experiments/EXP-0463-hurt-voice-event/) |
| ANIM-128 | [L02739] is the speech volume attenuation of the sound configuration object (default -700, saved as SoundSpeechPos); it does not combine with the effects attenuation [L02733], and each is added once to the distance term. | High / Medium | ● active | [EXP-0463](../experiments/EXP-0463-hurt-voice-event/) |

### ANIM-101

- Each call of `R0558` with segments non-zero and action 1 does the following (listing in `evidence/disasm-driver-entry-and-arm-0d.txt`). If ActionTarget is non-zero and found in the unit hash, ActionX, ActionY and ActionZ take the target's `+0x58`, `+0x5c` and `+0x10`, and actiondir takes `L02828`'s result. Three `IDIV` by actionsegments give the per-axis step `(action - position) / segments`, truncated toward zero.
- `dir` takes actiondir, actionphase gains 1 and the default arm adds the three steps, sets `phase = (actionphase / 2) mod Phases` (`ANIM-PHASECLOCK-028`), sets lastaction to action and subtracts 1 from actionsegments.
- The order is: direction from the position before the step, then the step, then the counters.
- Check (`evidence/flight-model.txt`, `evidence/prj-leaf-values.txt`), target stationary in all three saves: starting at the `SAV-1142` positions with the target at (6016, 24448), 6 calls of Prj27, 5 of Prj28 and 3 of Prj30 reproduce the saved x, y, dir, phase and actionsegments exactly: (6016, 24448), (5764, 24666), (5888, 25162).
- Pictures 1, 2 and 5 have Phases 1 in projectiles.reg (`evidence/projectiles-reg-rows.txt`), so phase stays 0, as saved.

**Confidence.** High: the arithmetic is instructions and three records agree on every moving leaf. The target was stationary in all three saves, so the per-call re-read of its position is not exercised by them.

**Unknown.** A shot at a moving target in a save.

### ANIM-102

- With a = |dx| and c = |dy|, where dx and dy are action minus position: bin b is 0 if a >= 4c; else 1 if 3a >= 4c; else 4 if c >= 4a; else 2 if 3c < 4a, 3 otherwise.
- The result is (4 - b) & 15 for dx >= 0 and dy <= 0, (b + 4) & 15 for dx > 0 and dy > 0, (12 - b) & 15 for dx <= 0 and dy > 0, and (b + 12) & 15 for dx < 0 and dy <= 0. A zero vector gives 4.
- The three saved records end on bins 3, 2 and 4 (Prj27, Prj28, Prj30), and the saved actiondir 1, 2 and 0 agree. Prj29 keeps its constructed 0 because ActionTarget 0 skips the call.

**Confidence.** High for the function (a full listing, `evidence/disasm-direction-L02828.txt`) and for the three agreements. Bins 0 and 1 are not exercised by a record.

### ANIM-103

- The driver's picture switch (`L02879`, `L03000`) gives picture 13 alone the arm `L03001` (`evidence/driver-tables.txt`). Every other picture takes another arm or the default.
- Arm 0x0d acts only on the call whose incremented actionphase is 4 or 8. Other calls fall to the shared phase store.
- At 4, a cell of the 3x3 block around the record's cell (`+0x34`, `+0x38`) whose tile word has bit 0x2000 is skipped. Of the others, a cell whose second-plane byte is non-zero and whose terrain-type entry `+0x44` is not -1 is added to the hash at `+0xa7c` of the record's `+0xe0` object, key `(y << 8) | x`; a cell whose tile type field (bits 6 to 12) is 8 to 11 is added likewise.
- At 8, each of the 9 tile words gets bit 0x2000, except where the type field is 8 to 11 and the plane byte is 0.
- Frame: projectiles.reg ID 13 has Phases 11 and RotationPhases 1, so `frame = (actionphase / 2) mod 11` is one pass of 11 frames over 22 calls (`ANIM-PHASECLOCK-028`, `SAV-1144`). `MAGIC-BURSTLIFE-034` gives the sound.
- The saved Prj29 has actionphase 7: the call-4 registration has run and the call-8 write has not. The frame law has one sample (actionphase 7, phase 3), which several rival laws fit; it rests on the code reading and `ANIM-PHASECLOCK-028`, not on the save.
- The bit and the `+0xa7c` hash are the ones `MAGIC-WALLFIRE-058` records for `wall_of_fire`.

**Confidence.** High for the tick numbers, the 3x3 extent, the bit and the frame law, read from the listing. Medium for the cell predicates, whose table at `L02099` and plane meaning were not decoded.

**Unknown.** Whether bit 0x2000 or the hash entries survive into a SAV: the terrain cells around (23, 95) in a later save were not compared. Next question: those cells in a save taken after tick 8 of a burst.

**Amended.** The persistence Unknown is answered in part by `SAV-1150` and `SAV-1151`: the Fog store writes bit 15 only, no other store of the tile plane into a SAV was found, and no SAV store or load routine addresses the `+0xa7c` hash. Whether a load clears the bit is Medium (`SAV-1150`), and a saved-cell comparison does not apply since a SAV carries no tile plane beyond the Fog runs.

### ANIM-109

- Constructor `R0609` has six direct call sites: client arms 0x86, 0x8b, 0x8c (`L03002`, `L03003`, `L03004`), unit shot `R0603` (`L03005`), cast spawner `R0620` (`L03006`) and the loader (`L03007`). The copy constructor `L03008` has one, the spawner's second record for picture 60 (`L03009`). Seven `push 0x14c` allocations match (`evidence/xrefs.txt`, `evidence/imm-14c-record-size.txt`). Neither address appears in a table or as an immediate.
- Unit shot: the picture is the class Projectile. The 266 unit rows of `EXP-0428` `shot-classes.csv` that carry a value hold 0 to 7, 10 and 12, so no shipped unit shot has picture 14 or more.
- Cast spawner: the picture is `actionspell`, which the cast message sets to `2*spell+8` (`MAGIC-CASTSPAWN-033`). Pictures 14 to 64 take the arm `L03010` (0 segments) except 20 and 30 (1), 34 and 36 (13) and 60 (21) (`evidence/spawner-driver-tables.txt`). The record starts at actionphase 0 (`SAV-1147`).
- Client arm 0x86 builds a record only for an odd picture with a loaded registry slot (`L03011`, `L03012`); an even picture sets the caster's action (`L03013` to `L03014`, `evidence/disasm-client-arm-86-even-path.txt`). The odd pictures of 14 or more that a sender writes are 17, 27 and 51 (`ANIM-112`); each has a registry row (`evidence/spell-pictures.txt`).
- Client arm 0x8b builds a record of the picture in `msg+0xc` with no parity guard. Leaves: x and y are `msg+0xa` and `msg+0xb` times 256 plus 128; ActionTarget is the word at `msg+0xd` when the registry slot's `+0x2c` is non-zero, otherwise ActionX and ActionY come from `msg+0xd` and `msg+0xe` the same way; actionsegments is the word at `msg+0xf`; actionphase is -1 (`L03015` to `L03016`). The senders write `2*spell+8` (`ANIM-110`).
- Client arm 0x8c builds picture 36 only (`L03017`): x and y from the two bytes of `msg+0xe` (`L03018` to `L03019`), actionsegments 13 (`L03020`), actionphase -1, ActionTarget the word at `msg+0x10`, and a list of the words from `msg+0x10` on, counted by the dword at `msg+0xa`.
- The loader restores records and is not a picture source.

**Confidence.** High for the site list: a raw `rel32` scan (`evidence/xrefs.txt`) and a linear sweep of `.text` (`evidence/sweep-constructor-calls.txt`) agree, and both constructors are referenced by direct calls only. High for the unit class bound over the 266 rows. Medium for the odd pictures 17, 27 and 51 as the only ones an 0x86 sender writes: they take the grade of `ANIM-110` and `ANIM-112`. The spawner is reached through its vtable slot only (`MAGIC-CASTSPAWN-033`).

**Unknown.** Arm 0x8a has no constructor site and carries no picture; what it does for picture 36 was not read. Pictures above 64, or a registry with other rows (customised data), are outside the shipped population.

### ANIM-110

- Opcode stores: A search for immediate byte stores at offset +0x9 finds 0x8b at `L03021` and `L03022` and 0x8c at `L03023`, each once (`evidence/opcode-stores.txt`, 59 stores in `.text`: 25 immediate, 34 register form). Their routines are `R0617` and `R0618` (0x8b) and `R0619` (0x8c).
- Callers by raw `rel32` scan (`evidence/xrefs.txt`): `R0617` at `L03024` and `R0618` at `L03025`, both inside the spell apply `R0268`; `R0619` at `L03026`, inside `R0269`, whose one call site is `L03027` in `R0268`. Spell id 14 takes that branch (`L03028`). The other spells reach `L03029`, where `R0621` selects one of the two 0x8b senders.
- `R0268` has two call sites, `L01994` and `L01995`, both in the actor tick `R0037`, which is installed in three vtables (`L03030`, `L03031`, `L03032`); those `.rdata` slots are its only references (`evidence/xrefs.txt`).
- `R0617` and `R0618` write opcode 0x86 first and rewrite it to 0x8b when the source's word at `+0xe` is zero. The source's cell goes to `msg+0xa` and `msg+0xb`; `msg+0xc` is `2*spell+8`; `msg+0xd` is the target's id word (`R0617`) or its cell bytes (`R0618`); `msg+0xf` is the segment count. The count is distance/speed when spell parameter 5 is 2, 5 for spell ids 13 and 14, and 0 otherwise; `L03033` returns without a send when `R0416` is non-zero (`L03034` to `L03035`).
- `R0619` writes 0x8a, or 0x8c when the source's word at `+0xe` is zero. It writes no picture byte (`MAGIC-PIC-027`).
- Register-form writers (`evidence/callargs.txt` lists every call site with the visible pushes):
  - `R0622`: the opcode argument is a constant at each call site, 0x71 (`L03036`), 0x6d (`L03037`) and 0 (`L03038`, written as 0x6b). None is 0x86, 0x8b or 0x8c.
  - `L03039`: constants 0xb7, 0xb8, 0xaf, 0x03, 0x83. `R0623`: constants 0x0b, 0xaa, 0x84, 0xb4, 0xb5, 0x74, 0x92, 0x67, 0x97.
  - `R0624` and `R0625` copy spell parameter 6 into `msg+9` (`L03040`, `L03041`); the shipped spell rows hold 0, 1, 3, 5, 6, 7, 8 and 10 there.
  - `L02428` is the receive-side decoder keyed on its opcode argument; `R0626` sets 0x86 once in the shared buffer `L03042` (`evidence/xrefs-message-buffer-L03042.txt`).
  - `R0562` and `R0627` take the opcode as an argument whose callers pass variables (13 and 3 call sites); `R0628` passes 0x89 to the second.

**Confidence.** High for the immediate stores and the call chain: instructions in listings and scans over all of `.text`. Medium for "no other routine sends 0x8b or 0x8c": the register-form writers above are resolved except the last two, and the scan does not see a block copy or an encoding it does not decode. This answers the open item of `MAGIC-PIC-027`.

**Unknown.** Whether any call of `R0562` or `R0627` carries 0x8b or 0x8c. A customised Data.bin could put 0x8b or 0x8c into spell parameter 6 and reach `R0624` or `R0625`. The condition on the source's `+0xe` word was not decoded.

**Amended.** `EXP-0453`: the two register-form writers are read and write no projectile opcode (`ANIM-122`).

### ANIM-111

- `R0003` has three call sites: `L00008` in the actor tick `R0037`, `L03043` in `R0269` (spell 14) and `L03044` in `R0002`. `R0002` has two callers, `L00007` in the actor tick and `L03045` in the rider `R0246`; it skips spell id 14 (`evidence/xrefs.txt`, `evidence/disasm-effect-create-R0002.txt`).
- Default arm `L03046`: when spell parameter 8 is not 1 it builds an AreaEffect (`L03047`) with `+0x0c` the spell id and `+0x0e` `2*id+9` (`L03048` to `L03049`, `L03050` to `L03051`). When parameter 5 is 2 it then builds a SpellTransport around it (`L03052`) and adds the transport to the effect list (`L03053`), not the inner effect. Its tests read spell parameters 5, 8, 11 and the spell id.
- Fire_Ball is spell 2: parameter 5 is 2, parameter 7 is 384, parameter 8 is 3, parameter 11 is 0 (`evidence/databin-spell-rows-en-ru.txt`). The effect's mode word `+8` stays 0, so the tick `R0629` takes the blast arm `R0630` (`R0631`, `R0632`; `MAGIC-AREADRAW-049`).
- Transport: countdown `distance/speed` at `+0x4c` (`R0633`); each tick subtracts 1; at 0 it adds the inner effect to the list and sets its own reap flag (`R0634`).
- Blast arm: one call `R0635(effect, 1)` at `L03054`. For spell id 2 it writes opcode 0x86, picture `+0x0e` (13) and 22 calls (`L03055` to `L02927`). The arm then sets the reap flag (`L03056`).
- The cell loop calls `R0636`, which dispatches on spell id minus 2 (`evidence/layer-erase-table.txt`). Its sends pass an object found in the cell's layer slots, not the blast; such a send is an 0x86 only if that object's spell id is 2. The blast arm registers nothing in the layers, so shipped Fire_Ball sends no second 0x86. The cloud end arm `R0637` is reached only with mode bit 1 set (`L03057`, `L03058`).
- The one other caller of `R0635` for live effects is the player-join routine `R0131` (`L03059`), which walks the effect list.

**Confidence.** High that every Fire_Ball effect takes this creation path and single send: all three call sites enter one creator whose default arm tests spell parameters only. Medium for the shipped-data limit on the second send, which rests on layer registration being cloud-only (`MAGIC-AREADRAW-049`), not on a run. A Data.bin that gives Fire_Ball a duration changes `+8` and the mode.

**Unknown.** The branch tests in the actor tick that choose `L00008` or `L00007`. A Fire_Ball cast by a caster outside the classes that use `R0037`. Whether a SAV restores a live effect (the loader was not read for effects), which would be a creation path outside `R0003`.

### ANIM-112

- `R0003` stores `+0x0c = [spell+8]` (the spell id) and `+0x0e = 2*id + 9` (`L03048` to `L03049`, `L03050` to `L03051`).
- Senders: `R0638` (staged arm `R0639`, one send per accepted cell, `L03060`) writes opcode 0x86 with `msg+0xc = [effect+0xe]`; `R0635` writes 0x86 with `msg+0xc = [effect+0xe]` only when `[effect+0xc]` is 2 and writes 0x87 otherwise.
- The staged mode is `+8 = 2`, set when parameter 8 is 5 (`L03061`); the shipped spells with parameter 8 equal to 5 are 4, 9 and 21. Spell 2 is the one blast. So the odd pictures sent in an 0x86 are 13, 17, 27 and 51, and each has a projectiles.reg row, so the client builds the record (`evidence/spell-pictures.txt`).
- The other area-effect spells (3, 7, 8, 12, 17, 19: pictures 15, 23, 25, 33, 43, 47) send 0x87; pictures 33 and 43 have no registry row.
- Data.bin has 28 spell rows; the EN and RU parameter lists are compared in `evidence/databin-spell-rows-en-ru.txt`.

**Confidence.** High: the formula and both senders are instructions; the spell sets come from the parameter columns of the shipped rows (28 rows).

**Unknown.** Customised Data.bin rows move spells between the modes (G2).

### ANIM-113

- Timer handler `R0260` calls the simulation step `R0147` (`L03062`), the client dispatcher `R0509` (`L03063`) and the window's virtual slot +0x48 (`L03064`), which carries the 0x401 broadcast. `R0147` calls the sub-tick `R0193` at `L01863`. `R0454` makes the same three calls in the same order (`R0147`, `R0509`, slot +0x48). `R0455` calls `R0147` but no `R0509` and no slot +0x48; `R0640` calls `R0611`, `R0509` and slot +0x48 but not `R0147` (`evidence/calls-q1.txt`).
- Sub-tick `R0193`: message drain `R0191`, `R0426`, `R0427`, queue flush `R0611`. `R0426` calls virtual slot +0x18 of every element of the list at `[sim]+0x2c`, then the effect walk `R0641` on the list at `[sim]+4` (`L03065` to `L03066`).
- Slot +0x48 of the class table at `L03067` is `R0333` (`evidence/vtable-L03067.txt`). `R0333` calls `R0390` first (`L03068`; it forwards to the children through `R0642`) and, when that returns zero, switches on the message; the 0x401 case reaches `R0334` at `L02477` (`evidence/disasm-window-handler-R0333.txt`). `R0334` sweeps the map at view `+0x9b8` with virtual slot +0x3c (`L02473`), the same map with slot +0x4c (`L03069`), then the map at view `+0x9d4` with slot +0x3c (`L02474`). Each sweep takes the next bucket entry before it calls.
- Slot +0x3c of the CUnit and CAirUnit tables (`L02468`, `L02585`) is `R0548` (`L03070`, `L03071`); its action-7 arm calls slot +0x58 (`L02716`) when the phase equals ShootDelay. Slot +0x3c of the CProjectile table (`L02587`) is `R0558` (`L03072`).
- The client dispatcher stores records into `+0x9d4` at `L03073`, `L03074` and `L03075`; the unit-shot constructor `R0603` stores into it at `L03076` to `L03077`, chaining the new entry at the head of bucket `(id >> 4) mod count`.

**Confidence.** High: the call order inside `R0260` and `R0454` and the sweep order are instructions read from the EN image (the RU image is byte-identical, `evidence/image-hashes.txt`). Medium for the delivery path from the flush `R0611` to the queue the dispatcher drains: the sender chain was read through `R0217` and `R0643`; the queue's first dequeue in `R0509` was not traced.

**Unknown.** Which timer entry the saved battles ran through: `R0455` and `R0640` lack part of the order, and `R0193` has a second caller (`L01864`), `R0509` two others (`R0644`, `R0645`). Whether `L03078` skips the 0x401 case when `R0390` returns nonzero, and on what input. What the map at `+0x9b8` holds besides actors (`AI-SELECT-065` calls it the unit-id map). The conditions on which `R0509` skips an arm.

**Amended.** `ANIM-323` observes dispatcher before unit driver in one run; the record sweep `R0558` was not logged
with them. `AI-1533`: the loop was `R0454`.

### ANIM-114

- The inner effect's first tick `R0629` reaches `R0630` (`L03079`) when neither stage test `R0631` nor `R0632` holds. `R0630` calls `R0635(effect, 1)` (`L03054`), which calls `R0646` (`L03080`); the client builds the record in arm 0x86 (`ANIM-112`).
- The send happens inside the effect walk, which precedes the flush `R0611` in the same sub-tick (`ANIM-113`). If the dispatcher of the same timer step drains that flush, it builds the record and the record sweep (`+0x9d4`) of that step runs after it, so the record's first driver call would be on the tick of the send. That drain was not traced.
- The effect list is a linked list with head at `+4` and tail at `+8`; the append `R0647` passes the tail field as the previous node (`L03081`). The iterator start `R0648` and the step `R0649` both return the current node and move the cursor to its successor before the caller visits it (`R0650`; the walk calls slot +0x18 at `L03082`). A node appended while the last node is visited is therefore not reached in that walk, and a node appended while an earlier node is visited is (`evidence/disasm-effect-walk-R0641.txt`, `evidence/calls-q2.txt`).
- The transport's fire arm `R0634` appends the inner effect to the same list through `R1113` (`L03083`, `L03084`).

**Confidence.** High for the builder, its caller and the pass order (instructions). Medium for same-step delivery and the first driver call on the send tick (the dequeue was not traced). High for the iterator taking the successor before the visit (`R0648`, `R0649`, `R0650` read); Medium for the append rule, because the tail link of `R0651` was not read.

**Unknown.** Whether another effect can follow the transport in the list when it fires (it would make the inner effect run in the same walk).

**Amended.** `EXP-0453`: the flush-to-dequeue path delivers in the sending timer step on the local path (`ANIM-121`).

**Amended.** `EXP-0768`, EN run (`readings-c.tsv`, Q31), a LOAD of a mission 150 save with a catapult shot in the air. The transport `R0634` ran at steps 12,
13 and 14 after the LOAD with the word `+0x4c` 3, 2 and 1. The inner effect's first tick `R0629` came at step 15, from the same walk `L24818`. This agrees
with the append rule: the burst starts on the step after the transport fires. The World effect list was not recorded; the agreement with the append rule assumes
the transport was the last node.

**Amended.** EXP-0820: three Fire Ball bursts after a LOAD, one of them of a ball saved in flight (the ogre's health was written to 3000): the inner effect's first tick and the blows at sub-tick n, the flames marked at n + 4 (phase 4), the ground at n + 8 (phase 8), so 5169, 5173, 5177 for the saved ball. Phase 4 at n + 4 means, at one driver call a sub-tick, a first call at n (Medium): the headline's open same-step delivery is so narrowed (`ANIM-121`). The cell was the burst's own.

### ANIM-115

- Rider `R0246`: `R0002` (`L03045`) builds the effect, then the damage message `R0561` (opcode 0x73, `L02655`) is sent when the target's hit points are above -10 (`L03085` to `L02654`).
- `R0003` builds the area effect by `R0652` and then the SpellTransport by `R0633` with the effect as inner object (`L03052`), the caster position and the spell's speed (`ANIM-111`). It sets the transport's countdown to 10 for spell ids 13 and 14 (`L03086`) and appends the transport alone (`L03053`, `R1113`); the inner effect is appended when the transport fires (`ANIM-114`).
- The messages are, in order: 0x73 at the rider tick, then 0x86 from the inner effect's first tick, one transport countdown later (`SAV-1154`). The rider calls `R0002` first, so the transport already exists when 0x73 is sent.
- Catapult and Ballista Units rows: charge 2, relax 38 and 50, token size 2 (`evidence/shot-class-columns.txt`, EN root).

**Confidence.** High: the rider, the constructor arguments and the append are instructions. Medium that the Catapult and Ballista reach this path through Fire_Ball: `EXP-0428` `shot-classes.csv` gives the Catapult's weapon spell; the Ballista's was not read here.

**Unknown.** The Ballista row's weapon spell. What the client does with the 0x73 message while the burst is pending.

**Amended.** `EXP-0453`: the Ballista weapon spell is Fire_Ball (`MAGIC-247`); client arm 0x73 applies at dispatch and holds no burst state (`ANIM-124`).

### ANIM-121

- Sim sub-tick `R0193` ends with the flush `R0611` on manager `L00522`. For a local session the setup `L03087` to `L03088` (when `+0x6bc` is 1 or 2) calls `L03089`, which sets each manager's peer pointer (`+8`) to the other (`L00522` and `L00625`); `L03090` moves the pending endpoints into the active list (`evidence/disasm-session-link-L13133.txt`, `evidence/disasm-peer-link-L03089.txt`, `evidence/disasm-pending-to-active-L03090.txt`).
- The pump `R0643` calls `L02449` per endpoint. For an endpoint whose local flag (`+0x104c`, set by `L03091`) is set, `L02449` finds the peer's local endpoint (`L03092`) and calls `L03093`, which appends the packet to that endpoint's receive list (`+0x1014`) under a critical section, before returning (`evidence/disasm-endpoint-send-L02449.txt`, `evidence/disasm-local-append-L03093.txt`, `evidence/disasm-local-peer-endpoint-L13134.txt`).
- The client dispatcher `R0509` loops `R0513` (dequeue through `L02425`, `L02429`) until the queue is empty, in the same timer step that ran the simulation step (`ANIM-113`; `evidence/disasm-client-dispatcher-R0509.txt`, `evidence/disasm-dequeue-R0513.txt`). A packet flushed in the sub-tick is therefore dequeued in that timer step.
- A TCP mode exists in the same code for multiplayer; it is not the local path and was not read for latency.

**Confidence.** High for the append and the dequeue loop (instructions). Medium that the saved battles ran the local path: the runtime value of `+0x6bc` is not in a save.

**Unknown.** Latency on the multiplayer socket path.

### ANIM-122

- The projectile-picture sources are the cast spawner (even pictures), client arm 0x86 (13, and the odd 17, 27 and 51), arm 0x8b, arm 0x8c (picture 36) and the loader (`ANIM-109`, `ANIM-110`).
- `R0562` stores only opcode 0x73 (when its argument is 0x73), 0x7a and 0x82; it has 13 direct call sites and no data-pointer reference. `R0627` stores 0x88 (argument 0) or its argument byte; its 3 call sites (`L03094`, `L03095`, `L03096`) push 0, 0x89 and 0 as the first-pushed argument and it has no data-pointer reference (`evidence/disasm-opcode-writer-R0562.txt`, `evidence/disasm-opcode-writer-R0627.txt`, `evidence/disasm-callsite-R0627-from-L03094.txt`, `evidence/disasm-callsite-R0627-from-L03096.txt`, `evidence/xrefs-q7.txt`). The 13 call sites of `R0562` are listed in `evidence/xrefs-q7.txt`; their arguments were not read, and the stored opcodes above do not depend on them. This closes the two register-form writers `ANIM-110` left open: neither writes an opcode that arms 0x86, 0x8b or 0x8c handle.
- Arm 0x8a (`L03097`) builds no record. It looks up an existing drawable by the id word in the `+0x9b8` map and sets its `+0xa0` from its class, `+0x84` = 8, `+0x94` = 0, a word list, `+0x86` and `+0xa4` = 0x24 (36): it starts the picture-36 channel on a drawable (`evidence/disasm-client-arm-0x8a-L03097.txt`, `evidence/dispatch-arms.txt`).
- Saves: the rescan of 120 `.sav` files finds 79 with a Projectiles store, 5 non-empty, pictures 1, 2, 5, 10 and 13, none of 14 or above (`evidence/corpus-projectiles.txt`). These are the counts of `SAV-1152` without the one engine-written save, which is excluded as not ROM1 evidence; the engine-written file is not counted.

**Confidence.** Medium: the census is of direct calls and data pointers to the two writers and of the arms the dispatcher tables name. Calls through a register formed elsewhere are not enumerated.

**Unknown.** A projectile record with picture 14 or above built from a message the tables do not route; no save holds one.

### ANIM-123

- Sim side: `R0630` calls `R0635(effect, 1)` (`L03054`, `evidence/disasm-blast-arm-R0630.txt`). For spell id 2 it fills buffer `L03042`: opcode byte `+9` = 0x86, effect id word `+0xa`, picture byte `+0xc` copied from effect `+0xe` (13 for Fire_Ball, `EXP-0432` `evidence/spell-pictures.txt`), cell x and y bytes at `+0xd` and `+0xe`, word `+0xf` = 0x16 (22) (`evidence/disasm-effect-sender-R0635.txt`).
- Client arm 0x86 (`L03098`) builds the record by constructor `R0609`: picture at `+0x20`, x and y = cell * 256 + 128, action phase `+0x94` = -1, action segments `+0xa0` = message word `+0xf`, `+0x84` = 1, `+0x14` = view `+0x9b4`; the id comes from the counter at view `+0xa0c` and the record is stored in the map `+0x9d4` (`evidence/disasm-client-arm-0x86-L03098.txt`).
- `R0614` derives from the record through CProjectile slots `+0x20` and `+0x24` (`L03099`, `L03100`), both returning the constant 1 (`evidence/disasm-record-derived-R0614.txt`, `evidence/disasm-projectile-size-slots-L03099.txt`). Driver arm 0x0d (`L03001`) registers cells -1 to +1 on both axes, a constant 3 x 3 (`evidence/disasm-driver-arm-0x0d-L03001.txt`).
- The record has no size field; the size byte exists only on the simulation side (`MAGIC-246`).

**Confidence.** High for the message layout and the record constructor (instructions); Medium that the word `+0xf` feeds only the segment count: the population searched is client arm 0x86 and `R0614`, and the other readers of the record's `+0xa0` were not enumerated.

**Unknown.** The readers of record `+0xa0` outside the two routines read.

### ANIM-124

- Dispatcher arm 0x73 (`L02661`; `evidence/dispatch-arms.txt`) reads the id word at message `+0xa` and the new hit points at `+0xc`, looks the id up in the `+0x9b8` map and, when absent, logs and ends (`evidence/disasm-client-arm-0x73-L02661.txt`).
- When the stored hit points (`+0xfc`) exceed the message value and view flag `+0xaa4` is set, it builds a `R0566` object and adds it by `R0568` to the list at view `+0x3f3c`; it then calls actor slot `+0x68` with 0 for equal values, else 2 or 1 depending on the new value against half the maximum (`+0x100`), stores the hit points, sends 0x408 to the two windows at `+0xe0` and `+0xe4` when the actor is the selection (view `+0x138`), and sets `+0x10c` = 1.
- The arm touches the `+0x9b8` map and the `+0x3f3c` list only; it reads neither the `+0x9d4` record map nor any burst or projectile field.

**Confidence.** High for the arm's reads and writes (instructions); Medium for the role of the `R0566` object, which is inferred as a damage figure from its arguments.

**Unknown.** The role of the `+0x3f3c` list's object; how the hit reaction of slot `+0x68` looks.

### ANIM-125

- Builder. `R0561(target, dmg)` pushes tag `0x73` and sends through the layout routine `R0562`. That routine builds `0x73` only when the target's `vt+0x2c` returns non-zero (`L03101`..`L03102`, then the tag test at `L03103`); the message carries the target id at `+0xa` and the target's current health `[target+0x94]` at `+0xc`, and `dmg` is not copied. A target whose `vt+0x2c` is zero goes to the class-cast branch at `L03104` (tag `0x7a`) or, for a structure, to the `vt+0x34` branch at `L03105`, which builds tag `0x82` with the `+0x42` health at message `+0x12`; the tag argument is not tested there. Delivery goes to human or owner players, filtered by `L09285` and `R0676`. The builder has five direct call sites (`evidence/callers.txt`) and the image holds no other four-byte occurrence of its entry address.
- Unit strike `R0246` (`L02654`). It subtracts the damage from the target's health, then sends when the target was alive before the blow (`L03106` tests the saved flag at frame offset −8), whatever the damage; for a target that was already dead it sends when the health after the blow is above -10 (`L03107`). It returns without sending when the reach test fails or the attacker or target is null.
- Structure strike `R0563` (`L03108`). The same alive-before gate on `+0x42`, with damage from `R0653`; its target is a structure, so the layout routine builds tag `0x82` and not `0x73`. The structure arm of area direct damage (`L03109`) does the same.
- Area direct damage `R0564` (`L03110`, `L03109`) sends only after `jle` skips a non-positive damage (`L03111`, `L03112`). The Token-8 applier `R0565` (`L02979`) sends only for a non-zero result (`ANIM-074`).
- Zero damage in the unit strike. The resolver `R0265` returns `max(total, 0)` (`HERO-HEALTH-032`); the physical component is clamped at 0 after absorption (`HERO-CLAMP-030`). A unit-strike blow with total 0 leaves health unchanged and still reaches `0x73`.
- Client. Arm `0x73` compares the drawable's stored `+0xfc` with `msg+0xc` as signed 16-bit values and calls the hook with 0 when they are equal (`L02698`), before any band test (`ANIM-095`); the call has no view-flag gate.

**Confidence.** High for the five sites, their gates and the arm's order: instructions in routines read whole, and no pointer form of the builder. Medium that a shipped blow reaches zero damage in play: the strike's zero return is read, the population of shipped attackers and targets that produce it was not measured.

**Unknown.** The client arm that receives tag `0x82`, and whether it calls a hurt hook; whether the stored `+0xfc` can differ from the server's health at the time of a zero-damage message (a regen sync in flight would turn event 0 into a band event).

### ANIM-126

- Stage switch. The state-sync arm saves the old stage `+0x15a` at `L02542`, applies a new stage only under mask bit 3 (`L02541`), then switches on the stage (`L02764`). Stage 1 with old 0 stores action 6, calls `vt+0x68(3)` at `L02765` and then `R0551`; stage 1 with old 1 calls `vt+0x68(2)` at `L02766`. The call follows the action stores in program order: it is made when the message is handled, not after the action's ticks. The switch runs on any state sync that reaches it, whatever the mask.
- Projector `R0059(object, recipient, mask)` has 51 direct call sites and no pointer form. Recipient 0 means every human player and the owner; non-zero means that player only. Mask bit `0x1` health, `0x2` `+0x9a`, `0x4` a dword at `+0x130`, `0x8` the stage byte, `0x20` position, `0x4000` class and `actor+0x4b`.
- Death arm `L12989`, from the actor tick `R0037`: on the tick where the dying branch finds stage 0 it sets the stage to 1 and sends mask `0x409`, recipient 0, once. The client sees 0 to 1 and plays event 3 (`die.wav`, no 1500 ms gate).
- Bleed `R0654` (`L03113`): for health below 0, when the low two bits of the full-tick counter `[[L00285]]` are 0 (every fourth full tick), it subtracts 1 from health and sends mask `0x1` to the owner `[actor+0x14]` only. The stage byte is unchanged, so the client sees 1 to 1 and plays event 2 (`hard.wav`), subject to the 1500 ms gate. By `HERO-DECAY-069` health goes from -h to -10 in `(10 - h) x 4` full ticks, so a corpse that starts the live-list decay at health -1 to -9 produces at most 9 such syncs, 4 full ticks apart. The same routine's positive-health regen sends mask 1 or 2 to recipient 0.
- Session-entry projection `L03114` (callers `L03115`, `L03116`): for the joining player it sends mask -1 for the player's actor and every actor on the world list, then for every dead-list actor with stage below 5. A new drawable starts at stage 0, so a stage-1 corpse yields 0 to 1 and event 3 once per corpse per join or load. A second projection `R0655` sends the same mask for the owner's actors.
- Other senders of the projector (spell casts, effect ticks, hire, command handlers, chargen, experience, decay, teardown) were classified by mask in the listings, not by trigger. A projector call whose mask omits bit 3 preserves client stage only if it emits an ordinary state sync that reaches the switch. ANIM-129 establishes the effective ordinary-mask send gate; mask 0 and mask `0x80` alone do not emit that sync.

**Confidence.** High for the death arm, the bleed and the entry projection: named instructions and gates. Medium for the completeness of the sender list: ANIM-129 reproduces the finite 51 direct sites, and ANIM-129..133 classify their local predicates; computed callers and native stage-1 reachability outside the named controls remain unresolved.

**Unknown.** Native stage-1 reachability and scheduling outside the named paths.
ANIM-129..133 provide the finite per-site trigger table and bounded remaining
aliases/callbacks. Dead-list decay sends stages 2..5 under mask 9; it is a
transition away from stage 1, not a repeated-stage source.

**Amended.** `ANIM-095`: the voice call is immediate; the "then" in its table is an order of stores, not a delay. ANIM-129 narrows the omitted-stage-mask clause to admitted ordinary state syncs; ANIM-130..133 add bounded remaining caller predicates and client helper bindings. The named death, bleed and entry routes and Medium completeness stand.

**Amended.** `ANIM-765`: a heal that leaves a body at 0 or below is one more sender of the stage-1 sync, to every human player and the owner.

### ANIM-127

- Setter. `R0590` (sole caller `L03117`, in the state-sync arm) takes the stack value P, the second byte of the mask-`0x4000` field, which is server `actor+0x4b` (`HERO-APPEAR-040`). For a class `T` below `0x1a` it stores `+0x24 = P & 0x7f`, sets `+0x18c = (old & 0x80) | 0x18`, ORs `4` when `P & 0x80` (the sex bit) and `2` for `T` `0x17` and `0x18`. For `T` in `[0x20, 0x40)` the sex bit comes from `(T - 0x21) & 1` instead (`ANIM-096`).
- Humans row constructor `R0656`: P starts as the row's slot 17 (`R0657`; -1 keeps the base constructor value 1). A key with a dot gives a face number (the digits two characters after the dot, applied when above 0) and a female flag (the character after the dot equals `f`); a key without a dot gives female 1. A non-negative row slot 18 replaces the flag (`L03118`..`L03119`). With hero mode 0, `P |= female << 7` (`L03120`..`L03121`); with hero mode non-zero the class becomes `0x21` or `0x23` plus the flag instead.
- Map placement `R0151`. Ordinary Human type-key arm: always `P = secondary key low byte`, then bit 7 set or cleared from placement flag bit 2 (`ALM-FLAGPATH-109`). Definition-id arm: the same stores only when the secondary key word is non-zero; otherwise P stays the constructor value. NPC arm: no store; the constructor gets hero mode from the `Hero` flag.
- Tavern hire. The call sites `L03122` and `L03123` build the key with the format `NPC%02d_%d` and pass hero mode 0; the site `L03124` passes a Humans row by index. None overrides P, so the value is the constructor's.
- Summons. The cast spawner `R0003` builds an actor with the Units constructor `R0501` (`L03125`). The Humans constructor has 19 direct call sites, none in the cast spawner, and no pointer form. No row of the Units collection has a class below `0x1a` (118 rows, both roots), so a summoned unit does not take the below-`0x1a` branch of the setter.
- Data, both roots (`evidence/people-*.txt`). 215 Humans rows each; slot 18 is -1, 0 or 1 in 31, 110 and 74 rows on both roots; no Humans key contains a dot, so the face and the dot flag are not reached. Slot 17 differs in four rows (the `F_Kadagan` rows, 1 on EN and 29 on RU), slot 16 in four (the `NPC10_` rows, 3 on EN and 4 on RU). The 52 `NPC%02d_%d` rows give 28 male and 24 female values on both roots. Human-band placements, over ten hard-coded root map names where the file is present plus the `scenario.res` M7R payloads (464 per root): 1422 on EN and 625 on RU. RU lacks four of the ten root files (`Tomb`, `Beast`, `Cross`, `Kids2`), so the two counts are install populations and are not comparable data. Of EN's, 972 go through the constructor only (396 with the bit set), 433 through the spawner's stores (152 with the bit set), 15 are NPC and 2 type-key. Of RU's, 592 go through the constructor only (241 with the bit set), 17 through the spawner's stores (none with the bit set), 15 NPC and 1 type-key. No placement resolves to a row whose slot 18 is -1, so the default female flag is not reached by shipped placements.

**Confidence.** High for the setter, the constructor and spawner stores and the summon route (instructions; call census with no pointer form). Medium that the loader's `actor+0x4b` store, which goes through a pointer and is not visible by displacement, adds no further source.

**Unknown.** The loader's store. Hero-mode persons (`0x21`/`0x23`) take their sex bit from the class, so this claim does not cover them.

**Amended.** `ANIM-096`: the source of the setter's parameter bit `0x80`. `UNIT-772`: slot 16 differs between the installs in eight rows, the four `NPC10_` rows and
the four `F_Kadagan` rows, not in four.

### ANIM-128

- Object. The sound configuration object at `L03126` is built by `R0658` (via `L03127`): music, effects and speech attenuations at `+0x8`, `+0x10`, `+0x18` are each `0xfffffd44` (-700), with range words `0x1388` at `+0xc`, `+0x14`, `+0x1c`. `[L02733]` is `+0x10` (effects) and `[L02739]` is `+0x18` (speech). The object's only code references are the constructor, the options load and save (`L03128`, `L03129`) and the dialog creation (`L03130`).
- Writers of `[L02739]`. The dialog handler `L03131` stores it at `L03132` for control id 8, from `R0659(position, range)`, `trunc(-(a - b)^2 / b)` (range -max to 0). The registry load `R0660` (single caller `L03133`) reads `SoundSpeechPos` into `+0x18` through a pointer with `RegQueryValueExA`, without clamping; the save `L03134` writes it back. The effects slider (id 7) stores `[L02733]` at `L03135`.
- Readers of `[L02739]`: the slider's test sound (`L03136`), the hurt hook for event 1 to 3 (`L03137`), five other bank voice routines (`L03138`, `L03139`, `L03140`, `L03141`, `L03142`), `L03143`, `L03144`, `L03145`, `L03146` and the town pager voice (`L03147`). `[L02733]` has more than 100 reader sites, among them the swing and the hurt event 0.
- Combination. The hurt hook passes `out1 + setting` to `R0386`, where `out1` is the distance term of `R0574`, and the setting is `[L02739]` for event 1 to 3 and `[L02733]` for event 0 (`ANIM-094`). No instruction combines the two settings. `R0386` clamps only the low side at -10000 before `SetVolume`.

**Confidence.** High for the writers visible by absolute address, the reader list, the default and the absence of a combining instruction. Medium that no pointer-based store changes the object elsewhere: the object's address has four code references, and the load writes through a pointer.

**Unknown.** What a positive value from the registry does at `SetVolume` (inferred to fail); the roles of the `L03143`, `L03144`, `L03145` and `L03146` readers.

## Human class record and swing sound

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-105 | The swing hook `R0573` plays `Sound[0]` of the class record `units.reg[drawable+0x20]` and reads no equipment; it plays nothing for classes 1, 2 and 23 (3 of 34, EN = RU) and when the sound buffer slot is empty. | High | ● active | [EXP-0431](../experiments/EXP-0431-human-class-sound/) |
| ANIM-106 | A map-authored human holds its Humans-row `typeID` as class record from tick zero: `R0657` streams row slot 16 into `actor+0xe`, the client copies it to `drawable+0x20`, equipment does not choose it; npc `Hero` placements excepted. | High / Medium | ● active | [EXP-0431](../experiments/EXP-0431-human-class-sound/) |
| ANIM-107 | A hero's drawn class is re-derived from visible equipment on each equipment message: Weapons row D picks a `heropicture` name, a shield adds `_`, armour is not read; a dagger gives swordsman (class 3, `Sound[0]` 100). | High / Medium | ● active | [EXP-0431](../experiments/EXP-0431-human-class-sound/) |
| ANIM-108 | `heropicture.txt` is 26 entries, not 25: `R0661` makes every line an entry, a blank one included, so Weapons rows 24 and 25 meet their own names and row 27 indexes past the file into the next loaded file. | High | ● active | [EXP-0431](../experiments/EXP-0431-human-class-sound/) |
| ANIM-116 | A placed human built by the definition-id arm holds its Humans row's typeID as class; `R0151` reads the record's class key only for the band test and the type-key and Units arms. 7 of 7 differing saved actors (2 maps) agree. | High / Medium | ● active | [EXP-0442](../experiments/EXP-0442-class-swing/) |
| ANIM-117 | No store reachable from the client unit dispatcher `R0509` sets `+0x18c` bit 0 for a class below 0x1a, so `R0551` returns and equipment does not re-select a placed human's class. | High / Medium | ● active (amended, partially retracted) | [EXP-0442](../experiments/EXP-0442-class-swing/) |
| ANIM-118 | The dragontooth mage (`141.alm` unit 5, Humans row 208) holds class 24 and its swing hook is passed slot 510, `magic/arrow.wav`; its record class key 23 would be silent. 43 placements in 10 maps share that pair. | High / Medium | ● active | [EXP-0442](../experiments/EXP-0442-class-swing/) |

### ANIM-105

- `R0573` (`evidence/disasm-swing-hook-R0573.txt`) loads the 32-bit field `+0x20` of the drawable (`R0573`), indexes the class array `[L02113]` with it (`L03148`, `L03149`), reads the `Sound` data pointer `class+0xc0` (`L03150`) and returns when `Sound[0]` is 0 (`L03151` compares the value with zero, jumping to `L03152` on equal). Otherwise it takes `[L01636][Sound[0] * 4]` as the buffer (`L03153`, `L03154`), returns when that is null (`L03155`) and passes it to the channel manager `R0386` (`L03156`).
- The routine reads drawable fields `+0x08`, `+0x0c`, `+0x20` and `+0xe0` only (pan and distance come from the first, second and last). It reads no equipment slot (`+0x15c...`) and no flag word (`+0x18c`), and it keeps no copy of the class or the sound: each call resolves the class from `+0x20` again.
- `units.reg` `Sound[0]` of the 34 shipped classes (`evidence/class-sound-en.txt`; the RU file is byte-identical, `evidence/roots-comparison.txt`): 0 for class 1 (Unarmed Fighter), 2 (Unarmed Fighter with Shield) and 23 (Unarmed Mage). The others hold 100 (swordsman family, ids 3 to 5, 19, 80), 110 (axe family, ogre), 120 (club family, catapults), 130 (archer, orc archer), 140 (crossbow), 150 (pike family, goblin, lance hero), 510 (Human Mage, id 24) and creature values from 160 to 512.
- Two vtable copies carry the hook (`.rdata` `L03157` and `L03158`, `evidence/dword-scan-class-routines.txt`), and no direct call reaches it (`evidence/callers-class-routines.txt`). `ANIM-SND-022` names the driver arms that fire it.
- A human attack therefore plays no swing in these cases: the drawn class is 1, 2 or 23; the buffer slot of `Sound[0]` is null; or no DirectSound object exists (`ANIM-SND-022`). A drawn class among the 31 sounding ids (3, 4, 5, 7 to 15, 19, 21, 24, 26, 27, 64 to 66, 68 to 76, 79, 80) passes the first test; ids 6, 16 to 18, 20 and 22 are not shipped classes.

**Confidence.** High: a routine of fewer than 50 instructions read whole, both vtable slots and the absence of direct callers enumerated, the `Sound[0]` table read from both roots by the loader's own arithmetic.

**Unknown.** Whether each shipped `Sound[0]` id has a loaded buffer (the population of `[L01636]` was not read). "Plays" here means the pair is handed to `R0386`.

### ANIM-106

- **Server.** The Humans constructor `R0656` (`evidence/disasm-humans-ctor-R0656.txt`) zeroes `actor+0xe` (`L03159`) and calls `R0657` (`L03160`) with the row cursor at `row+8`. That routine reads 17 values in a fixed order through three row readers (`R0662` u16, `R0281` u8, `R0663` u16). The 17th, after 10 single reads and a 6-element loop, is the u16 read through `R0663` at `L03161`, with the row offset advanced by 0xe at `L03162` (`evidence/disasm-humans-row-stream-R0657.txt`). The reader stores only when the cell is not -1. Row slot 16 is titled `typeID` in the shipped Data.bin (`evidence/humans-rows-en.txt` header).
- **Overwrite.** `L03163` compares the constructor-mode argument (frame offset +0xc) with zero and jumps to `L03120` on equal, which skips the player-character stores `L03164` and `L03165` (`gender + 0x23` or `+ 0x21`) when the constructor mode is 0. ALM placements by definition id or explicit typeID pass 0; the npc arm passes the npc's `Hero` flag (`PARTY-M20-031`), so only npc placements carrying that flag take the hero path of `ANIM-107`.
- **Client.** The creation block of `R0509` stores the wire class byte into `drawable+0x20` (`L02143`, `evidence/disasm-client-creation-class-store.txt`; the byte is `word[actor+0xe]`, `HERO-APPEAR-040`). `R0590` (`L03117`) rewrites `+0x20` only for ids in `[0x20, 0x40)` (`L03166`, `L03167`, stores `L03168` and `L03169`); every other id jumps to `L03170`, whose branches write `+0x24` and flag bits and no `+0x20` (`evidence/disasm-drawable-class-split-R0590.txt`). `R0551` tests bit 0 of the flag word `+0x18c` (`L03171`) and leaves to `L03172` when it is clear (`evidence/disasm-hero-derive-gate-R0551.txt`). The hero block sets that bit (`L03173` sets bits 0 and 3); the character-screen routines `R0592` and `R0591` set it on their own drawables.
- **Population.** The EN Humans table has 215 entries: 5 without a `typeID` (slot -1), 3 whose `typeID` (17, 18, 20) names no `units.reg` class, 207 with a class (`evidence/humans-rows-en.txt`). The name chain of `HERO-APPEAR-042`, applied to each row's weapon cell and shield cell, would assign a different class to 60 of the 207 (52 in RU, where 8 sword-and-shield rows carry `typeID` 4 instead of 3), and a different `Sound[0]` to 33 of them. 21 rows carry a silent class (typeID 1 or 23) and none of the 21 names a weapon.
- **Saves.** The original saves, all EN (15 dated folders, 63 `game*.sav`, `evidence/save-corpus-digest.txt`) hold 161 Human records owned by a human Player in 50 saves. 93 carry `word[actor+0xe]` in `0x21..0x24`. The other 68 (rows 50, 54, 58, 200 and 201) carry exactly their EN row's `typeID`: 68 of 68 (`evidence/save-typeword-join.txt`), but on a small population of distinct actors: row 58 is 3 guards of one map (43 records in 15 saves), row 54 is 3 actors in two saves of one dated folder (6 records), and rows 50, 200 and 201 agree under both rules. The join is against EN rows; row 54 separates the rules only in EN (`typeID` 3, chain 4; RU `typeID` 4, chain 4). `savunit -mode party` prints no visible weapon or shield, so the chain value is computed from the authored Humans cells and the constructor equip rule, not from saved equipment. That includes 6 records of row 54 (sword and shield: the name chain gives class 4, the saved word is 3) and 43 of row 58 (mace and shield: chain 11, saved 10).
- **Mission 20.** Sarindar is Humans row 201, `typeID` 23, Unarmed Mage, `Sound[0]` 0, no weapon cell (row 201 has 7 saved records, word `0x17`). His swing plays nothing. The three guards are row 58, class 10 (club family), `Sound[0]` 120 (43 saved records, word `0x0a`).

**Confidence.** High for the server stream, the mode test, the client creation store and the two class gates; the High rests on the constructor and gate listings, and the saved words (68 of 68) corroborate on about 6 actors over 2 maps, on which the equipment-derived alternative gives a different class for rows 54 and 58. Medium for "nothing rewrites the class during play": the instrument is a capstone linear sweep of every code section for stores to `+0x0e` of width 2 (54 hits, `evidence/sweep-word-stores-disp-0e.txt`) and `+0x20` of width 4 (629 hits, `evidence/sweep-dword-stores-disp-20.txt`). The actor-family hits were read (`L03174`, `L03175`, `L03159`, `L03164`, `L03165`, `L03176`); the drawable-class hits read are the virtual init `R0664`, `L02143`, `R0590` and the 17 arms of `R0551`. The rest of the 629 were not each classified. Writes through block string moves or a copied object are outside the sweep.

**Unknown.** The three rows with `typeID` 17, 18 and 20 (ManHorse) name no class; whether any shipped map places them is open. The creation path through `R0664`'s caller was not listed. The client store at `L02143` runs only when creation mask bit `0x4000` is set (`L03177`, the bit of `HERO-APPEAR-040`). The 5 Humans rows with no `typeID` leave `actor+0xe` at the 0 written at `L03159`, a value that names no class.

### ANIM-107

- **Inputs.** Visible-equipment slot 0 is `actor+0x74` and slot 1 is `actor+0x78` (`HERO-APPEAR-047`). Slot 0's low five bits D index the `heropicture` entries (`HERO-APPEAR-042`, `HERO-APPEAR-052`); a non-null slot 1 appends `_`; a mage whose name stays `unarmed` becomes `mage`. D is the Weapons runtime row: `R0665` stores the `R0666` lookup at `item+0x0c` (`L03178`, `L03179`), and `R0667` builds the word as `(material << 12) | (kind << 8) | (shape << 5) | row` (`evidence/disasm-weapon-item-word.txt`, `L03180`, `L03181`).
- **Table** (`evidence/hero-class-table-en.txt`, RU identical). Fighter without shield: rows 2 to 5 (Dagger, Short, Long, Bastard Sword) swordsman, class 3, `Sound[0]` 100; row 6 swordsman2h, 5, 100; rows 7 to 10 clubman, 10, 120; rows 11 and 18 axeman, 7, 110; rows 12 and 19 axeman2h, 9, 110; rows 13 and 14 (staves) mage_st, 24, 510; rows 15 to 17 pikeman, 12, 150; rows 20 and 21 archer, 14, 130; row 22 xbowman, 15, 140. With a shield: rows 2 to 5 give class 4, rows 7 to 10 class 11, rows 11 and 18 class 8, rows 15 to 17 class 13, each with the same `Sound[0]`.
- **Dagger.** Row 2 gives D 2, entry 1 `swordsman`, class 3, `Sound[0]` 100 (class 4 with a shield, also 100). The first swing after the message that carries the dagger reads class 3.
- **Silent heroes.** Empty slot 0 or BareHands (row 1) gives class 1 (class 2 with a shield) and a mage gives 23: all `Sound[0]` 0. Rows 23, 24 and 25 name entries that match no arm (blank, `Sonic Beam`, `Flame Thrower`); a name no arm matches leaves class 1, stored at `L03169`. Row 26 (Boulder Thrower) reads the last entry, `swordsman`, and gives class 3 (`Sound[0]` 100), an audible row. A two-handed weapon, staff or bow with a shield gives a `_` name no arm matches and also leaves class 1. Row 27 reads the entry past the file (`ANIM-108`) and gives class 1.
- **What changes it.** For a living hero only a change to slot 0 or the shield presence of slot 1 changes the class; a mage whose action code `+0x84` is 6 (dying) takes the `mage_st` arm of `HERO-APPEAR-042`. The armour material D-field of slot 7 selects a sheet directory (`HERO-APPEAR-043`) and never the class. The class is rewritten on each processed message that runs `R0551` (`HERO-APPEAR-044`); the hook of `ANIM-105` re-reads `+0x20` at each call, so the swing after such a message uses the new class and the swing before it the old one.

**Confidence.** High for the derivation inputs and the table: every row is the recomputation of `HERO-APPEAR-042`'s chain over the shipped `heropicture.txt`, `Weapons` and `units.reg` on both roots, the row-to-D identity read from the constructor and the builder. Medium for timing: outside the actor serializer only two unauthored trigger arms send equipment (`HERO-FIGURE-064`), and the serializer sends it on mask bit `0x80` (`L03182`, `evidence/disasm-equipment-sender.txt`); which serializer call carries that bit after an equip, drop or swap was not enumerated.

**Unknown.** Whether a hero can hold a two-hander with a shield (`Weapon::Equip` has a two-hand arm, not traced here).

### ANIM-108

- `R0661` (`evidence/disasm-heropicture-loader-lines.txt`) runs one loop per line: store the line start in the shared pointer table (`L03183`), scan to the next CR (`L03184`...`L03185`), zero it (`L03186`), step two bytes and stop at the payload end (`L03187`). A blank line is an entry of its own.
- The shipped `heropicture.txt` therefore has 26 entries in both roots: entries 0 to 21 are the names listed in `HERO-APPEAR-052`, entry 22 is blank, entries 23, 24 and 25 are `Sonic Beam`, `Flame Thrower` and `swordsman`. `HERO-APPEAR-052` numbered the last three 22, 23 and 24.
- Check by names neither side was fitted to: Weapons row 24 is `Sonic Beam` and row 25 `Flame Thrower`, and index D - 1 reaches those very names only with the blank counted. Row 23 (`rem`) reaches the blank entry; row 26 reaches `swordsman`.
- `R0668` adds the file's base `[this+0xc]` to the index with no bound (`HERO-FIGURE-063`), and each file's base is the running table count (stored at `+0xc` of the file object by `L03188`). The files load in the order `L03189` (`heropicture.txt`) then `L03190` (`stats.txt`, string at `L03191`), so D = 27 (Weapons row 27) reads the first entry of `stats.txt`. That text matches no chain arm, so the class stays 1 (`evidence/hero-class-table-en.txt`, row 27). `HERO-FIGURE-063` put the first past-the-end index at D = 26; it is D = 27.

**Confidence.** High for the line loop, the 26 entries and the name alignment (both roots). The `TEXT` ledger independently records the shared-index bases `heropicture` 274 and `stats` 300 (`TEXT-STRTAB-023`), a difference of 26, which matches the 26 entries and puts `stats.txt` immediately after. High for the adjacency of `stats.txt` on those bases and the two call sites; the first-entry text is the shipped `stats.txt` line, and the table is not readable statically (`HERO-APPEAR-052`).

Corrects the entry numbering and the length in `HERO-APPEAR-052` and the first out-of-range index in `HERO-FIGURE-063` (`retracted.md`).

### ANIM-116

- **Arm.** In `R0151` a record with class key below `0x1a`, flag bit 0 clear and a nonzero definition id other than `0xcdcdcdcd` takes the definition-id arm (`L03192`..`L03193`). It calls `R0498(L02110, record+0x10)` (`L03194`..`L03195`), which scans the Humans table from the last row down for the row whose server id (slot `0x18`) equals the definition id, and passes that row to the Human constructor `R0497` with mode 0 and `record+0x48 & 0x80` (`L03196`..`L02315`). `R0657` then streams Humans slot 16, `typeID`, into `actor+0xe` (`ANIM-106`) and the equipment cells are equipped after it.
- **Class key.** `record+0x08` is read at `L03197` for the lookup `R0495(L02110, ...)` and at `L03198` for the band test. The lookup result (frame local −0x38) is read at `L03199` (the type-key arm, where the key is the `typeID` by construction) and `L03200` (the Units arm) only. The definition-id arm reads `record+0x10`, `record+0x48` and, for the face byte, `record+0x0c` (`L03201`..`L03202`). The flag-bit consumers are `ALM-FLAGPATH-109`; the arm order is `MISSION-ARM-006`. The listing is `evidence/disasm-spawner-R0151.txt`.
- **Population.** `tools/campaign -mode swing` over every type-6 record of the 28 campaign maps with a Humans-band placement (`evidence/swing-en.tsv`, `swing-ru.tsv`): 464 placements, 448 definition-id, 15 npc, 1 type-key; all resolve a Humans row whose `typeID` names a `units.reg` class. Four are npc placements with the `Hero` token (constructor mode nonzero), which take the hero path of `ANIM-107`. Of the 449 definition-id and type-key placements, `record+0x08` differs from the row `typeID` in 102 (EN) and 97 (RU), and names a class with a different `Sound[0]` in 77 (both roots) (`evidence/census-en.txt`, `census-ru.txt`).
- **Saves.** Four original-written documents (two of mission 41, two of mission 141) hold 17 distinct map-placed Humans. The serialized type word equals the row `typeID` for 17 of 17 and equals the record key for 10 of 17; for the 7 actors whose key differs (mission 141 unit 5; mission 41 units 34, 35, 40, 64, 65, 66) it never equals the key (`evidence/save-typeword-mages.txt`). Mission 41 units 34, 35, 64, 65, 66 (saved 3, key 4, chain 4) separate the row `typeID` from both the key and the equipment chain; the two mage units (mission 141 unit 5, mission 41 unit 40) separate it from the key only, their chain also being 24. The four documents are 2 independent samples from 2 maps.

**Confidence.** High for the arm, its reads and the row resolution: one routine read from `L03203` to `L03204`, with the lookup result's only consumers enumerated by operand. Medium for the population and the saved words: a join of decoded tables, and 7 differing actors on 2 maps (2 independent samples).

**Unknown.** Whether any later store changes `actor+0xe` of a placed human (the instrument is the word-store sweep of `ANIM-106`, Medium).

### ANIM-117

- **Gate.** `R0551` reads the flag word `+0x18c` at `L03205` and leaves to `L03172` at `L03206` when bit 0 is clear (`evidence/disasm-hero-derive-gate-R0551.txt` of `EXP-0431`). The hero arm of `R0590` sets bits 0 and 3 (`L03173`). For a class below `0x1a` it stores `(old & 0x80) | 0x18`, plus 4 when the face byte's bit 7 is set and plus 2 for classes 23 and 24 (`L03207`..`L03208`), so bit 0 is clear at creation for every map-authored human of the shipped classes.
- **Message arms.** `R0509` holds all six callers of `R0551` on the client's unit path (`L03209`, `L03210`, `L03211`, `L03212`, `L03213`, `L03214`; `HERO-APPEAR-044`). Its stores to `+0x18c` are six, none setting bit 0: `L03215`..`L03216` sets bit 0x20, `L03217`, `L03218` and `L03219` set bit 0x08, `L03220` sets bit 0x80 and `L03221` masks the word with 0x7f (`TERR-194`). `R0592` (stores of `0x29` and `0x2b`) and `R0591` set bit 0 on the character screen's own drawables (`ANIM-106`). `R0339` and `R0240` also call `R0551` and store to `+0x18c`; their receivers were not traced.
- **Class stores.** The dispatcher has nine stores to the class field `+0x20` (`ITEM-136`). Four are the backpack arm. `L02143` is the unit creation block after allocations of `0x1b0` bytes (`L03222` then `R0593`); its class source is the global `[L03223]`, decoded under creation-mask bit `0x4000` (`L03177`). That it runs on creation only rests on that guard and the allocation, not on a traced dominance proof (Medium). `L03224` is the Building arm, allocations of `0x138` bytes then `L03225`. `L03226`, `L03015` and `L03017` are the projectile arms, allocations of `0x14c` bytes then `R0609` (`evidence/dispatcher-class-stores.txt`).
- **Swing.** The hook resolves `units.reg[drawable+0x20]` on every call and keeps no second class field (`ANIM-105`). A hero is the exception: `ANIM-107` derives its class on each equipment message.
- **Effect.** A placed human that picks up, drops or swaps a weapon keeps its class and so its `Sound[0]`. A silent class stays silent whatever it wields: 66 of the 460 mode-0 placements of the shipped maps hold class 1 or 23. The 448 definition-id placements are read here; the 11 npc and 1 type-key placements are the arms of `MISSION-ARM-006` and share the count by that claim, not by a read of their own.

**Confidence.** High for the gate, the creation values and the attribution of the dispatcher's nine class stores and six flag stores: named instructions and allocation sizes. Medium for the creation-only reading of `L02143` and for the `+0x20` population outside the dispatcher, which was not classified.

**Unknown.** The `+0x20` population outside the dispatcher.

**Amended.** The dispatcher's flag stores are six, not four (`TERR-194`); the former wording "Its only stores to `+0x18c` are four" is withdrawn in `retracted.md`. The 68 displacement store sites are classified by receiver by hand (Medium) in `TERR-194`: of the 45 that reach a drawable, five set bit 0, and the unit path's single setter is the hero arm (`UNIT-140`).

### ANIM-118

- **Unit.** `141.alm` (80 by 80) places six Humans-band records (`tools/campaign -mode place`, `-mode swing`). Record 0 is map unit 5 at cell 35,68, owner slot 3 `MageAlchemist`, flags `0x4`, class key 23, secondary key 0, definition id 517. Definition id 517 resolves to Humans row 208 `M141_MageTooth`: `typeID` 24, weapon cell Weapons row 13, no shield; the equipment chain of `HERO-APPEAR-042` also gives 24 (`evidence/census-en.txt`, RU identical).
- **Class.** Class 24 is `Human Mage` and class 23 `Unarmed Mage`. `Sound[0]` is 510 for 24 and 0 for 23, five elements each. The mage's attack fields are `AttackPhases` 6, `AttackDelay` 8, `ShootDelay` 8, `Projectile` 10 (`evidence/class-attack-en.txt`, RU identical).
- **Sound.** Registry slot 510 is `magic\arrow`, archive member `magic/arrow.wav`, 22446 bytes, the same hash on both roots (`evidence/sound-slot-510.txt`, from the `VIDEO-SFX-015` and `VIDEO-SFX-020` tables). The hook of `ANIM-105` is passed slot 510 and, when the buffer is non-null, plays it with a pan and an attenuation. Action 3 or 7 reaches it at tick 8 (`ANIM-STATE-023`).
- **Saves.** The owner's resave of the document, written by the original, and a second original-written save of the mission hold type word 24 for unit 5 at cell 35,68 (`evidence/save-typeword-mages.txt`). The class key would give 23, silent.
- **Same pattern.** 43 definition-id placements in 10 maps (41, 61, 80, 90, 100, 110, 111, 130, 141, 151) carry class key 23 with a Humans row of type 24, all mages; in mission 41 unit 40 is saved as 24 as well.

**Confidence.** High for the unit identity, row, class and registry join, and for the hook being passed slot 510: decoded tables joined by the arm of `ANIM-116`. Medium for the population and the saved words; that a sound plays is Unknown: a join of decoded tables, 2 actors in 2 maps.

**Unknown.** Whether `[L01636][510]` is non-null at run time. Whether the regular attack is action 3 or 7 (the actor reach, `actor+0x12c`; `ANIM-STATE-023`); both fire the hook at tick 8. Which sound a cast plays: it uses `vt+0x60` and `vt+0x5c`, outside this question.

## Open questions

1. **Opcodes `0x86` / `0x8a` / `0x8b` / `0x8c`** — *narrowed by `MAGIC-PIC-027`*: all four are
   cast messages, `0x86`/`0x8b` are one sender's unit- and cell-addressed forms and carry the
   picture id in `msg+0xc`, `0x8a`/`0x8c` are another's and carry none. What remains open is which
   routine calls each sender, and therefore which spells take the deferred path.
2. ~~**`R0558`**, `CProjectile`'s own driver, and `R0556`, its own body draw~~ —
   closed by `ANIM-PROJ-025` and `ANIM-PROJ-026`. A projectile is indeed a different animation
   model: its phase is not advanced by the animation tick but by a per-object countdown the
   spawner sets, and its behaviour is a `switch` on the picture id rather than on an action code.
3. **What `ANIM-TICK-011`'s stamp is for.** The 41×41 dword mask at `CMapView+0x17cc`, the
   `unit+0x102` guard and the `&8` player flag are all unread, so *whether* a shipped map ever
   satisfies the four-corner `0xc000` gate in play is open — and with it `TERR-SPR-042`'s animated
   object arm and `TERR-EDGE-024`'s partial-repaint renderer. This is a TERRAIN-ledger question and
   wants its own experiment.
4. **Action codes 2 and 4** — narrowed by `ANIM-STATE-002`'s amendment, still not shown unwritable.
5. **No runtime session.** The witnesses are now cheap, precise and **six**: a `Bee` standing idle must
   cycle four frames in **250 ms** at the default game speed and **500 ms** at the slowest, and must
   stop dead on pause (EXP-0084's instrument); and a `Human Swordsman` at `Speed 19` must cross a cell
   in **14 ticks ≈ 868 ms** while playing exactly **one** whole walk cycle, i.e. 1.14× the rate of a
   fire beside it, at **every** one of the nine game speeds (`ANIM-AMBIENT-016`). `ANIM-CLOCK-001`
   rests on the caller chain alone; one stopwatch settles all of them. [EXP-0111] adds three of
   the same kind, all on one blow: the numeral over a struck unit must be the colour of **its own
   owner** rather than of the attacker, must vanish **1000 ms** after it appears **at every game
   speed** while its drift slows with the speed, and a second blow inside that second must **raise
   the first numeral's value** rather than add a second numeral. The same blow's two sounds must be
   separable: the swing is heard `attackChargeTime - AttackDelay` ticks before the numeral, which for
   a `Human Swordsman` is **+3 ticks ≈ 190 ms** (`ANIM-CLOCK-024`), and the struck unit's grunt must
   not repeat more than once per **1500 ms** however fast it is being hit (`ANIM-SND-022`).
6. **Whether `unit+0x20` is ever negative** (`ANIM-ARM-018`) — the second walk-advance arm is
   transcribed and its reachability is argued, not shown. A classified `disp:20` write census over
   the drawable module would settle it; the immediate sweep already run cannot see a register store.
7. **Why the walk is distance-clocked at all** while every other timeline is tick-clocked
   (`ANIM-WALK-013`). The consequence is measured (`ANIM-AMBIENT-016`); no instruction states the
   intent, and none is expected to — recorded so the asymmetry is not later read as a defect.
8. **What the three colour ramps at `L02681` / `L02683` / `L02685` were for.**
   `ANIM-NUM-021` establishes that the `0x73` arm chooses one on every landed blow and reads it
   back nowhere; `R0572`, their only writer, was read at the three stores and at its packing
   idiom, not decoded. Whoever else consumes those arrays would say what the discarded choice
   would have coloured.
9. **`drawable+0x78`**, the flag that suppresses the numeral's draw while leaving the record alive
   and ageing (`ANIM-NUM-020`, `L03227`). A `disp:78` sweep puts most of its hits inside the map
   view's paint, on objects this experiment did not separate.
10. ~~**The three non-strike producers of `0x73`** — `R0564` (twice) and `R0565`
    (`ANIM-BLOW-019`). The client arm is the same for all five, so what is open is only whether a
    spell's numeral carries the same value law, not whether it appears.~~ — `R0565`'s own
    gate and value law are closed by `ANIM-074`: it notifies iff its own computed damage is
    nonzero, through the same builder and pool, with the same unread literal-zero `dmg` argument
    the strike uses, so the value law is the same by construction (one shared builder, not five
    separate ones). `R0564`'s two call sites remain addressed only by citation
    (`UNIT-AREADIRECT-072`, `UNIT-AREAHP-073`), not independently re-read — `ANIM-075` names this
    as its own scope boundary rather than closing it.

## State-projector trigger contract

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-129 | The 51 direct projector sites do not all emit state sync: the ordinary send requires the effective mask, masked with 0xff7fff7f, to be nonzero, while 0x80 and 0x800000 have separate sends. | High / Medium | ✔ promoted | [EXP-0475](../experiments/EXP-0475-hurt-projector-triggers/) |
| ANIM-130 | Token 6 sends dirty after restoration: health remaining nonpositive keeps stage, crossing zero adds mask 0x428 and stage 0; token 11's caster instead sends literal mask 1, omitting that stage reset. | High / Medium | ✔ promoted (amended) | [EXP-0475](../experiments/EXP-0475-hurt-projector-triggers/) |
| ANIM-131 | Four attachment sites send callback-made dirty masks; an empty mask sends no state sync. A mage dying at stage 1 can still be sent armour while selected: order `0x22` tests no health or stage (Medium). How long he stays selected is Unknown. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0475](../experiments/EXP-0475-hurt-projector-triggers/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |
| ANIM-132 | The finite direct-site table separates command, projection, placement, award, stock and shop predicates from client stage; full-mask stage-zero and decay sends move old stage 1 away rather than repeat it. | High / Medium | ✔ promoted | [EXP-0475](../experiments/EXP-0475-hurt-projector-triggers/) |
| ANIM-133 | The three intervening client calls do not clear corpse stage at native bindings: campaign-record scalar getter, scalar price helper and a 12-byte copy into drawable+0xe4..0xef. | High / Medium | ✔ promoted | [EXP-0475](../experiments/EXP-0475-hurt-projector-triggers/) |

### ANIM-129

The current identical EN/RU executable has SHA256
`942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`.
The raw `.text` E8 scan to `R0059` reproduces 51 hits. Each is at an
instruction boundary in a linear Capstone 5.0.7 decode from the original-owned
inventory entry. A raw four-byte scan of the image finds zero entry-address
occurrences. The canonical `state-projector.md` table retains every direct hit,
including recipient recursion `L03228` and construction paths.

Recipient zero selects human players (`L03229..L03230`) or the actor's
owner (`L03231..L03232`) and recurses with the same object and mask.
For a nonowner, kind/class predicates reduce mask using `0x507b`, `0x50fb`
and a possible `0x1000` clear (`L03233..L03234`). Maximum mana zero
clears `0x2` (`L03235..L03236`). Stage bit 8 survives these reductions.

The ordinary send `L03237` requires the effective mask, masked with `0xff7fff7f`,
to be nonzero (`L03238..L03239`). Mask `0x80` calls the separate routine
`R0669` at `L03240`; mask `0x800000` calls `R0670` at
`L03241` only for the owner. Mask 0, and mask `0x80` alone, do not emit an
ordinary state sync. Dynamic dirty and nonowner reductions must be evaluated
before inferring repeated-stage receipt. This narrows ANIM-126's any-mask
omitting-stage wording; its death, bleed and entry facts stand.

**Confidence.** High for the named branches, 51 raw direct hits and finite
argument classification. Medium for completeness: Capstone plus inventory
navigation verifies these literal E8 sites, not computed calls, undiscovered
code or equivalent entry arithmetic. No new displacement/width field absence
claim is made; pointer-table scanning excludes literal pointers only.

**Unknown.** Computed callers, native scheduling, recipient visibility changes,
and callback dirty-mask effects outside the selected closure.

### ANIM-130

Token selector `token+8` dispatches through `L03242` at `L03243`.
Token 6 enters `L03244`. It requires the relationship gate,
signed health above -10 and nonzero `actor+0x98` (`L03245..L03246`).
It clears dirty at `L03247`, calls `R0671` at `L03248` with a
restoration capped to maximum minus current health, then projects the target's
dirty to recipient zero at `L03249`.

`R0671` ORs dirty with 1 (`L03250..L03251`), records initial
health <=0, adds the signed word delta and caps at maximum. A crossing to
positive health calls `R0672` (`L03252..L03253`). That helper ORs
dirty with `0x428` at `L03254` and writes stage 0 at `L03255`, agreeing
with HERO-REVIVE-068. Thus token-6 restoration still <=0 supplies no stage
bit and can preserve a client's stage 1; crossing zero sends stage 0.

Token 11 enters `L03256`: actor target, positive
`min(request, target.health+10)` at `L03257..L03258`. It subtracts the
amount and sends target mask 1 at `L03259`. It restores the caster through
the same helper, then sends literal mask 1 at `L03260`. That literal omits
a stage reset even if the helper produced one. Native caster-stage admission
is not established by this local argument.

Unicorn 2.1.4 executes the original local health and dirty/stage slices.
Health -5, max 100, stage 1, dirty 0 with deltas 3/5/6 produce
`(-2,1,1)/(0,1,1)/(1,0x429,0)` for health/dirty/stage. The position call,
subsequent derive and registration are outside those controls.

**Confidence.** High for local predicates, literal masks and the restoration
split. Medium for native repeated-stage feasibility: the tested local slices
and selected token body do not establish every upstream actor admission,
callback side effect or message order.

**Unknown.** Native occurrence and frequency, upstream target-kind and caster admission at stage 1,
and indirect callback/alias effects outside the selected closure.

**Amended.** `MAGIC-968` answers the admission of the caster: his health is above 0 when token 11 works, so its literal mask 1 leaves no stage reset out, unless the caster drains himself. Stage 1 with health above 0 needs another raise of the health.

### ANIM-131

Four sites send `actor+0x150` to recipient zero. `R0673` accepts an
attachment when its `+0x3d` intersects byte `[L04012]` or `[L04013]` through
`R0674`. At `L03261` the continuous flag `[L04013]` is set and
duration is divisible by 8; dirty is cleared before slot `0x40`.
At `L03262`, duration <=9600 decrements to zero, the continuous flag is
clear, and dirty is cleared before slot `0x44`.

`R0612` clears dirty at entry. Site `L03263` follows removal of an
opposite pair of effect types `0x17/0x1b` and its slot `0x44` callback.
Site `L03264` follows the other application path: same-type refresh or
replacement, construction/application of a new attachment, or a direct
non-timed callback through slot `0x40`. None of these four supplied masks is
a constant stage-free send. ANIM-129's effective-mask gate decides whether
an ordinary state sync is sent at all.

**Confidence.** High for the four sites, local flags, duration gates and mask
provenance. Medium for finite path classification beyond the callbacks.
Unknown for their native repeated-stage reachability; indirect callbacks and
their dirty/stage contribution are not exhaustively enumerated here.

**Unknown.** How long a mage at stage 1 stays selected. The refresh is at `L27898` in the message arm `R0509`; the time needs a run.

**Amended.** EXP-0808 Q11. The stage-1 arms do not remove the selection, later stages do. The equip panel `R0240` tests selection and owner before the `0x22` sender. The sender `R0238` has no health or stage test. Medium for the sending: indirect deselection was not excluded.

### ANIM-132

The canonical direct-site table retains the original local gates for every
command, projection, placement, skill-award, stock and shop site, including
construction and unresolved paths. It assigns numeric opcodes from byte
table `L00564`, dword table `L03265` and bias 2; command byte `+4` must
be zero. It invents no command name.

`L03266` supplies full mask after a server-stage-zero check
(`L03267..L03268`); old client stage 1 would move to 0. Other string
branches in that handler bypass this check. Site `L03269` supplies mask
`0x1f001304`, omitting stage; its local checks are lookup, index 0..5, cost
and actor slot `0x30`, not client stage. `L03270` ORs local mask bits with
dirty; the local bits omit 8 but helper dirty contributions remain unresolved.

The full-projection wrapper `R0675` requires human recipient, actor
kind and `R0676` true. The last helper returns true exactly when
`actor.word18 & recipient.word2c` is zero. Its direct routes include actor
event `0x73`, player-list message broadcast and player-list re-entry projection;
clearing/re-entry lifetime is not established. Successful placement at
`L03271` and `L03272` sends mask `0x20`; neither local body tests stage.

Decay `L03273/L03274` sends mask 9 only when its stage changes. Its
explicit threshold stores supply 2/3/4 or 5, so old client stage 1 moves
away. Token 25 likewise writes stage 5 before `L03275`, then separately
constructs the actor sent at `L03276`. These are not repeated-stage sends.
Teardown `L03277` supplies mask `0x80`, which is a separate send under
ANIM-129. Construction paths do not prove an existing actor's reachability.

**Confidence.** High for the named local gates, arguments and explicit stage
stores. Medium for finite per-site interpretation and completeness; outer
command, shop, placement and collection admission is not a native play proof.

**Unknown.** Upstream actor admission, opaque derive/load helpers, dirty/stage
aliases, previous drawable/id reuse and message scheduling.

### ANIM-133

The state-sync arm saves old stage at `L02542`, applies stage under mask 8
at `L02541`, and switches at `L02764` (ANIM-095).

The call `L02787` receives the embedded record at campaign screen `+0x548`.
Dispatcher frame local −0x10 comes from the application singleton's slot
`0x7c` (`L03278..L03279`), not the dispatcher's incoming receiver.
The campaign constructor calls record constructor `R0677` for `+0x548`
at `L03280..L03281`. That constructor writes vptr `L10123` at `L03282`.
Slot `L13135` points to `R0678`: returns the 32-bit field at offset 4 of the object, no store or
call. REG-SCN-064 supplies the embedded-record native association.

`R0589` at `L03283` receives two scalar arguments and has no store
outside its stack. `R0544` at `L03284` receives destination
`drawable+0xe4`, source cursor and length 12. Its count-controlled copying
ends at `drawable+0xef`, before corpse stage `+0x15a`. Sixteen original-code
Unicorn controls cover four destination alignments and equal, forward-overlap,
backward-overlap and disjoint pointers: every observed destination write stays
in the 12-byte range and a stage-1 sentinel survives. No callback is called.

These three native bindings do not clear the stage between receipt and switch.
This resolves the three-helper Unknown in ANIM-095 within that receiver scope.

**Confidence.** High for explicit scalar getter/price-helper stores and the
copy's supplied length, destination and tested writes. Medium for the native
receiver closure: replacement singleton objects/vptrs and malformed pointers
are outside the selected original constructor association.

**Unknown.** Alternative receiver bindings, malformed aliases, callback paths
elsewhere in the arm and native message ordering. This is not a global stage
writer or audibility census.

## Turn message and drawn turn

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-134 | Turn message 0x6d has one found sender, the action-1 arm of the actor tick; it goes when the tick left the position unchanged and changed the desired facing byte, with (desired+8)>>4 and the estimate mover+0xa4. | High / Medium | ✔ promoted | [EXP-0498](../experiments/EXP-0498-hero-turn-rate/EXP-0498.md) |
| ANIM-135 | The client 0x6b and 0x6d arms apply a message while a run is active, replacing it after an Overriding log line; only the 0x72 shoot arm returns without applying it. | High | ✔ promoted | [EXP-0498](../experiments/EXP-0498-hero-turn-rate/EXP-0498.md) |
| ANIM-136 | A turn is drawn standing at a 16-way facing moving from the drawn facing to the message target over the message count: one tick for a snap with server flag +0xa0 clear, ceil(arc/rate) ticks otherwise. | High / Medium | ✔ promoted | [EXP-0498](../experiments/EXP-0498-hero-turn-rate/EXP-0498.md) |

### ANIM-134

- The actor tick samples the two position words (`R0165`/`R0166`: cell byte times 256 plus sub-cell byte), `mover+0` and `mover+1` (`L04563`..`L13307`) before the executor call at `L00086`. Action value 1 selects `L01777` (table `L01775`), which calls `R0550` with those samples; that call at `L04571` is its only direct reference.
- When both words are unchanged, `R2134` compares the sampled desired byte with the current `mover+1`. When they differ it returns `mover+0xa4`, and `L13308`..`L03037` builds 0x6d with facing `(mover+1 + 8) >> 4` (0..16) and that count. The builder `R0622` writes opcode, facing at `msg+0xc`, count at `msg+0xd`, and `actor+0x138` = clock + count.
- When a word changed and both sampled sub-cell bytes were 0x80, the arm builds 0x6b with `2 * mover+0xae` and `mover+0xaa` instead.
- So one 0x6d goes per new desired byte of an action-1 actor, in the sub-tick of the turn call; a continuing turn sends none. A fresh snap sends count 1. A tick that ends with an action other than 1, such as after the stop reset, sends no turn message.
- Search: among four raw `push 0x6d` sites in `.text`, `L13308` is the only one feeding a message; the other three feed `R0668` and `L11280`. No byte-immediate store of 0x6d to `+9` exists. `R0622` has three direct callers, `L03036` (0x71), `L03037` (0x6d) and `L03038` (opcode 0, written as 0x6b).

**Confidence.** High for the arm, both predicates and the fields. Medium for the sender being the only one: the scans cover immediate pushes and byte-immediate stores, not an opcode built in a register.

**Unknown.** Message delivery latency between the server tick and the client's next presentation tick.

### ANIM-135

- 0x6d arm: `L13309` tests `+0xa0`. When it is nonzero the arm formats "Overriding '<action>' by 'Turn'. %d segments lost." by the running action (strings `L13310`..`L13311`), logs it only when `[L04662]` is nonzero, and continues to `L13312`. There it writes `+0xa0` = `msg+0xd`, `+0x84` = 5, `+0x85` = `msg+0xc`, `+0xbc` = `+0x6c << 4`, and zeroes `+0x94`, `+0x9c` and `+0x98`.
- 0x6b arm: the same structure at `L13313`..`L13314`, with "... by 'Move' ..." strings at `L13315`..`L13316`.
- 0x72 arm: `L02519` jumps away when `+0xa0` is nonzero; that path formats "... by 'Shoot' ..." and ends at `L13317` without writing the action block.
- A turn or move message therefore replaces a running attack, shoot, cast, move or turn run on the client at once.

**Confidence.** High: each branch and store is a named instruction and the strings are read from their addresses.

### ANIM-136

- Driver turn arm `L02709`..`L02536`, once per presentation tick with n = `+0xa0`: d = (`+0x85` << 4) − `+0xbc`, folded into (−128, 128]; `+0xbc` += d / n, truncated toward zero; a negative result adds 256; `+0x6c` = `+0xbc >> 4`. The tail decrements `+0xa0` (`L02481`). The last tick, n = 1, lands on the target exactly.
- The draw takes the standing frame at the whole 16-way facing during the turn; move and attack frames halve it to 8 (`ANIM-DIR-006`). The server byte has 256 steps; the client sees only the message target rounded to a sixteenth.
- Composed with `MOVE-105` and `ANIM-134` (`evidence/turnsim.txt`), drawn facings per tick from 0: rate 16, 8/16: 1 2 3 4 5 6 7 8; rates 19 and 20, 8/16: 1 2 3 4 5 6 8; rate 23, 8/16: 1 2 3 5 6 8; rates 16..21, 4/16: 1 2 3 4; any rate, 1/16 or 2/16: one tick.
- A turn of up to two sixteenths, which includes every one-heading change of an 8-way walk, is drawn as a one-tick change of facing when the server active flag `mover+0xa0` was clear at the turn call and the client run is not replaced. With the flag set the call takes the leaf and sends its count: after the stop reset of `MOVE-107`, a 2/16 request at rate 16 sends count 2 and is drawn 1, 2 (`evidence/turnsim.txt`, `A32:2`).

**Confidence.** High for the conditional arithmetic and the drawn sequences given a delivered, uninterrupted message run. Medium that server and client ticks stay aligned through a turn: delivery order in the session loop was not read.

**Unknown.** Rendering of a frame between presentation ticks; observed play.

## Unit-shot direction and smoke trail

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-138 | The direction helper `L02828` maps a coordinate difference to one of 16 values by signed integer slope comparisons with quadrant boundaries 1/4, 3/4, 4/3 and 4; the zero vector gives 4. | High | ✔ promoted | [EXP-0505](../experiments/EXP-0505-unit-shot-leaves/) |
| ANIM-139 | Every action-1 projectile driver call with non-zero actionsegments that resolves actiontarget recomputes actiondir from the shot's current x/y to the target's current centre, then copies actiondir to dir. | High | ✔ promoted (amended) | [EXP-0505](../experiments/EXP-0505-unit-shot-leaves/); [EXP-0508](../experiments/EXP-0508-shot-remainder/) |
| ANIM-140 | The projectile driver's trail arm appends the pre-move point to the trail array at `+0x138` for pictures 10 and 12 only, keeping at most six points and dropping the oldest; other trail writers were not searched. | High | ✔ promoted (amended) | [EXP-0505](../experiments/EXP-0505-unit-shot-leaves/); [EXP-0508](../experiments/EXP-0508-shot-remainder/) |

### ANIM-138

- `L02828..L13440` is the whole helper: no call, no FPU instruction. It
  subtracts the object's `+08/+0c` from its two coordinate arguments, so
  `dx = argX - x`, `dy = argY - y`, then `a = abs(dx)`, `b = abs(dy)` by the
  CDQ/XOR/SUB sequence.
- q is chosen in this order, every comparison signed 32-bit:

  ```text
  a >= 4*b      -> q = 0
  3*a >= 4*b    -> q = 1
  b >= 4*a      -> q = 4
  otherwise     -> q = 2 + (3*b >= 4*a)
  ```

- dy > 0: result `(4+q) & 15` for dx > 0, else `(12-q) & 15`. dy <= 0:
  `(12+q) & 15` for dx < 0, else `(4-q) & 15`. The zero vector gives 4.
- With y growing downward, (0,-1) gives 0, (1,0) 4, (0,1) 8, (-1,0) 12; the
  diagonals give 2, 6, 10, 14. Without overflow the quadrant boundaries are the
  slopes b/a = 1/4, 3/4, 4/3 and 4. A slope exactly on 1/4 or 3/4 takes the
  lower q; one exactly on 4/3 or 4 takes q 3 or 4. The sectors are not equal
  angles and there is no rounding step.
- The products wrap at 32 bits. For |dx| or |dy| at or above 2^29 the slope
  description fails; the instruction arithmetic still holds.

**Confidence.** High. The listing is the complete body. The original
instructions, run on synthetic memory, equal the integer model above on all
1,681 vectors in [-20,20]² and 18 wrap-edge vectors. The two owner EN
mission-150 records with a target and segments left (`SAV-1130` leaves) carry
the actiondir the model gives from their saved x/y to actionx/y (2 and 0).

**Evidence.** [EXP-0505](../experiments/EXP-0505-unit-shot-leaves/),
`evidence/disasm-direction-start.txt`, `evidence/direction/direction-vectors.tsv`,
`evidence/direction/direction-boundaries.tsv`, `evidence/save-observations.txt`.

### ANIM-139

- The driver `R0558` returns at once when actionsegments `+0xa0` is zero
  (`L02817`). Otherwise it saves the pre-move x/y (`L05514`) and, when action
  `+0x84` is 1 (`L13441`), looks up the word actiontarget `+0x86` in the unit
  hash at world `+0x9bc/+0x9c0` (`L02823..L13442`).
- Found: it copies the target's `+0x58/+0x5c` to actionx/y and `+0x10` to
  actionz, calls `L02828` with the shot as object and actionx/y as arguments,
  and stores the low byte in actiondir `+0x85` (`L13443..L13444`). The
  helper reads the shot's current `+08/+0c`, not the cached `+28/+2c`.
- Not found, or actiontarget 0: actionx/y/z and actiondir keep their values.
- Either way `L13256` sets dir `+0x6c` to the sign-extended actiondir, and the
  travel arm `L05578`, which every picture below 13 or above 64 takes, moves the shot and
  sets dir from actiondir again (`L13445`).
- The world tick calls the driver through vtable slot `+0x3c` at `L02474`
  for each store record (`SAV-1133`). The prologue `R0558..L02817` has no
  return. The picture dispatch `L02833..L13446` sends pictures below 13
  and above 64 to `L05578`.
- No call-count test gates the recompute: the counter `+0x94` is incremented
  after it (`L02831`). The first call is therefore one case of every call;
  `SAV-1133` states the target lookup.

**Confidence.** High for this path. Four synthetic runs of the original
fragment `L02823..L02831` separate a moved shot, a moved target and a
missing target while `+28/+2c` hold unrelated values.

**Unknown.** Which call comes first after a LOAD relative to the first draw;
no native run was made. The direction writes of the picture-13+ arms.

**Amended.** `ANIM-143` settles the picture-13+ Unknown: no picture-13+ arm
writes actiondir or stores into dir anything other than actiondir; arm 51 and
the travel arm repeat the copy made at `L13256`. `ANIM-144` gives the
producers' values.

**Evidence.** [EXP-0505](../experiments/EXP-0505-unit-shot-leaves/),
`evidence/disasm-direction-start.txt`, `evidence/direction/later-direction.tsv`.

### ANIM-140

- The projectile constructor `R0609` builds a CArray at `+0x138`
  (`L05586`: data `+0x13c`, count `+0x140`, both 0).
- `L05588..L05518`: for picture 10 or 12 only, when the count is at least 6
  it removes element 0 (`L05593`), then appends `(oldY << 16) | oldX` at
  index count (`L05595`), where oldX/oldY are the x/y saved at `L05514`
  before the move. Any other picture skips both arms. The arm runs after the
  travel move of an action-1 call with actionsegments non-zero.
- The draw loop takes the drawer index from its argument for any picture
  other than 10 and 12 (`L13447`), so it does not by itself exclude a trail
  on another picture.
- Draw: the projectile vtable `L02587` slot `+0x28` is `R0556`. Its loop
  `L13448..L13449` runs only with a non-zero count, selects the drawer
  `[L02869 + 4k]` with k = 0 for picture 10 and 1 for picture 12, and visits indices 0..count-1, oldest
  first. For each point it takes `(p >> 3) & 0x1fff` and `p >> 19`, that is
  x/8 and y/8, subtracts the view origin, half the sheet size, the shot's
  current `+0x68` and `+0x10`, and passes the index as the third argument of
  that drawer's slot `+0x18`.
- Unit shots use pictures 1..7 and 12 (`SAV-1129`). The owner EN saves hold
  pictures 1, 2 and 5 for the arrow, bolt and rock; the driver's trail arm
  appends nothing for them.

**Confidence.** High for the driver's append arm, the six-point bound and the
draw loop: complete listings. The statement is bounded to the driver. A replay of the remove/append rule over eight calls is in
`evidence/smoke-replay.txt`.

**Unknown.** Other writers of `+0x138..+0x140`, so whether any other path
gives pictures 1, 2 or 5 a trail. A typed census of stores to those fields over
`.text` would settle it. What the
drawer's slot `+0x18` does with the index argument was not read.

**Amended.** `ANIM-142` settles the drawer Unknown: the index is the frame
number in the smoke sheet, and the loop is reached only for a
Palette-non-zero row.

**Evidence.** [EXP-0505](../experiments/EXP-0505-unit-shot-leaves/),
`evidence/disasm-smoke.txt`, `evidence/vtables.txt`, `evidence/smoke-replay.txt`.

## Projectile trail frame and direction for pictures 13 and above

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-142 | Trail point i, oldest first, draws frame i of the smoke0 sheet for picture 10 or smoke1 for picture 12, only for a Palette-non-zero row; slot `R1785` reads the frame without a bound and centring uses frame 0's size. | High | ✔ promoted | [EXP-0508](../experiments/EXP-0508-shot-remainder/) |
| ANIM-143 | The projectile driver writes actiondir only at `L13444` and dir only as a copy of actiondir; arm 51 and the travel arm repeat the copy made at `L13256`, and a call with actionsegments 0 writes neither. | High | ✔ promoted | [EXP-0508](../experiments/EXP-0508-shot-remainder/) |
| ANIM-144 | The cast producer sets a record's dir and actiondir to the caster's dir, then, when the caster has a target, actiondir toward the caster's actionx/y; client arms 0x86, 0x8b and 0x8c leave both at the constructor's 0. | High | ✔ promoted | [EXP-0508](../experiments/EXP-0508-shot-remainder/) |
| ANIM-145 | All 21 shipped projectile rows at picture 13 or above have RotationPhases 1 and Flip 0, so dir selects neither their frame nor a mirror and actiondir is not read by the draw; a customised row could make dir select both. | High | ✔ promoted | [EXP-0508](../experiments/EXP-0508-shot-remainder/) |

### ANIM-142

- The trail loop of the draw `R0556` (`L13448..L13609`) runs for
  i = 0..count−1, count at `+0x140`, data at `+0x13c`. For each point it calls
  the sheet's slot `+0x18` with five arguments: x, y, frame = i, the surface
  argument `[esp+0x40]`, and 0 (`L13610..L13611`).
- The loop is reached only from the default draw arm's Palette-non-zero path
  (`L13612..L13448`). A row with Palette 0 blits its body at
  `L13449..L13613` and returns at `L13614` without the loop. Shipped rows
  10 and 12 have Palette 1.
- The sheet is `[L02869 + 4k]`, k = 0 for picture 10 and 1 for picture 12
  (`L13615..L13616`). The loader loop `L13617..L13618` fills
  `[L02869]` and `[L13619]` from `graphics\projectiles\smoke%d\sprites.16a`
  for d = 0 and 1.
- The sheet vtable `L07521` has slot `+0x18` = `R1785`. It loads the frame
  record `[this+0xc][i]` (`L13620`) with no count test, takes the surface from
  the fourth argument or `this+0x1c` when it is 0, and blits through
  `R1518` when the fifth argument is 0, otherwise `R1784`.
- Centring: before each point the loop calls slot `+0x20` (`R1787`) and
  slot `+0x24` (`R0817`) with frame 0, which return frame 0's width and
  height, and subtracts half of each. The frame drawn and the frame used for
  centring differ when frame sizes differ.
- Sheets (EN and RU, same SHA-256): smoke0 holds 6 frames of 12x12 and smoke1
  6 frames of 24x24.
- With the driver's six-point bound (`ANIM-140`), the newest point draws
  frame count−1 and, once six points are held, each append shifts every older
  point's frame down by one, so a point fades from frame 5 to frame 0.

**Confidence.** High: complete listings of the loop, the slot, the two size
slots and the loader; the sheet frame counts are read from both installs.

**Unknown.** A customised trail sheet with fewer frames than trail points:
the slot reads past the frame array. What `R1518` does with the frame was
not read.

**Evidence.** [EXP-0508](../experiments/EXP-0508-shot-remainder/),
`evidence/q4-listings.txt`, `evidence/inputs.txt`.

### ANIM-143

- A store census of the driver `R0558..L13621` finds four stores to dir
  `+0x6c` or actiondir `+0x85`:
  - `L13444`: actiondir := `L02828` from the shot's current x/y to the
    found target's `+0x58/+0x5c`, on an action-1 call whose target lookup
    succeeds (`ANIM-139`);
  - `L13256`: dir := actiondir, before the picture switch, for every picture;
  - `L13622`: dir := actiondir in arm 51;
  - `L13445`: dir := actiondir in the travel arm.
- The driver returns before any of them when actionsegments `+0xa0` is 0
  (`L02817`).
- Picture switch (bias 13, byte table `L02879`, dword table `L03000`):
  13 → `L03001`; 20, 30 → `L05684`; 18, 24, 28, 40, 44, 48, 52, 54, 56,
  62, 64 → `L05687`; 60 → `L02880`; 34, 36 → `L05580`; 51 → `L13623`;
  every other picture from 14 to 63 → `L13624`, which enters the travel arm
  at `L05578`.
- No picture-13+ arm writes actiondir or stores into dir anything other than
  actiondir. Arm 51 (`L13622`) and the travel arm (`L13445`), which the
  default arm `L13624` enters for every picture from 14 to 63 without its
  own arm, store dir := actiondir; nothing writes actiondir after `L13256`
  on the same call, so they repeat the value already stored.
- The driver calls two routines with the record as `this`: the direction
  helper `L02828` at `L02827`, and the record's vtable `L02587` slot
  `+0x50` = `R1089` at `L05519`, on every action-1 call with non-zero
  actionsegments. `L02828` (73 instructions) has no memory store.
  `R1089` (212 instructions, intra-procedural) has no operand at `+0x6c`
  or `+0x85`; its direct callees `L05558`, `R1093`, `L13625`,
  `L13626`, `L13627`, `R1090` and `R0525` were not read. The other
  driver calls take another object as `this`.
- So for every picture the record's dir after a driver call with
  actionsegments non-zero equals its actiondir, and actiondir changes only
  when an action-1 target is found. Without a found target, both keep the
  values the producer or LOAD gave.

**Confidence.** High, bounded to direct stores in the driver body and in
`L02828` and `R1089`; the switch tables are read in full.

**Unknown.** Stores by the callees of `R1089`, by writers outside the
driver and by the producers of `ANIM-144`; no census of `+0x6c`/`+0x85` stores
on projectile records over all of `.text` was made.

**Evidence.** [EXP-0508](../experiments/EXP-0508-shot-remainder/),
`evidence/q5-listings.txt`.

### ANIM-144

- The base constructor `R1652`, called by the projectile constructor at
  `L13628`, stores 0 into `+0x6c` (`L13629`) and `+0x85` (`L13630`).
- Cast producer `R0620`: `L13393..L13631` copies the caster's dir
  `+0x6c` into the record's actiondir (low byte) and dir. When the caster's
  target word `+0x86` is non-zero (`L13632`), the record takes the target's
  `+0x58/+0x5c/+0x10` as actionx/y/z and `L13633` sets actiondir :=
  `L02828` with the caster as object, so from the caster's current
  `+08/+0c` to the caster's own actionx/y `+0x88/+0x8c`. With target 0 the
  record copies the caster's actionx/y/z and actiondir stays the caster's dir.
  The record's action is 1 (`L05376`); actionsegments comes from a picture
  switch and is 0 for pictures outside its arms (`L13634..L03010`).
- The picture-60 second record is built by the copy constructor `L03008`,
  whose base `R2159` copies `+0x6c` (`L13635`) and `+0x85` (`L13636`)
  from the first record.
- Client arms 0x86 (`L03098..L13637`), 0x8b (`L05320..L13638`) and 0x8c
  (`L05321..L13639`) build records with `R0609` and store neither field.
  Arm 0x86 builds only for an odd picture, sets target 0 and actionx/y equal to
  x/y; arms 0x8b and 0x8c are `SAV-1199`.
- Combined with `ANIM-143`: a cast record with a found target turns toward it
  on each driver call; a 0x86, 0x8b or 0x8c record without a found target
  keeps dir 0, and a cast record without a target keeps the caster's dir.

**Confidence.** High: listings of the constructor stores, the producer
windows, the copy constructor and the three client arms.

**Unknown.** The unit shot `R0603`'s own direction store was not part of
this question; `SAV-1130` lists its leaves.

**Evidence.** [EXP-0508](../experiments/EXP-0508-shot-remainder/),
`evidence/q5-listings.txt`, `evidence/q2-listings.txt`.

### ANIM-145

- Draw switch on picture (bias 7, byte table `L02868`, dword table
  `L05529`): 7 → `L13640`, 34 → `L05530`, 36 → `L05531`,
  51 → `L13641`, 60 → `L13642`, 20 → `L13614` (the routine's exit: no
  body is drawn), every other picture → `L13612`.
- Before the switch (`L02852..L13643`) the draw computes facing =
  (dir − 8) & 15; with `Flip` non-zero and facing above 8 it sets a mirror flag
  and uses 16 − facing. Frame = Phases × facing + phase, or frame = phase when
  RotationPhases `+0x18` is 1 (`ANIM-PROJ-026`). The loader
  `L13644..L13645` reads RotationPhases with default 16. actiondir is not
  read by the draw.
- The default arm passes that frame and the mirror flag to the sheet. The
  special arms read neither: arm 7 calls `R0605` with no frame, arms 34 and
  36 draw a point list with frames from phase `+0x70`, arms 51 and 60 pass a
  frame from phase.
- EN `projectiles/projectiles.reg` (31 rows; RU has the same SHA-256) has 21
  rows at picture 13 or above: 13, 15, 17, 18, 20, 23, 24, 25, 27, 28, 30, 34,
  36, 40, 44, 47, 51, 52, 54, 60, 62. Each has RotationPhases 1 and Flip 0.
- So no shipped picture-13+ row selects a frame or a mirror from dir; a
  customised row with RotationPhases other than 1 or with Flip set would
  through the default arm.

**Confidence.** High: the facing computation, both switch tables and every
special arm are complete listings, and the registry rows are measured on both
installs.

**Unknown.** The frame the special arms 7, 34, 36, 51 and 60 select is outside
this question.

**Evidence.** [EXP-0508](../experiments/EXP-0508-shot-remainder/),
`evidence/q5-listings.txt`, `evidence/q5-projectile-rows.tsv`,
`evidence/q4-listings.txt`.

## Records in flight: producers, life and the burst's last tick

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-147 | A cast by a caster with a client ID reaches the cast producer (through 0x86, or 0x8a for spell 14), which builds one record of picture 2 × spell + 8 (two for 60); 21 of the 28 get 0 segments and die in that 0x401 pass. | High / Medium | ✔ promoted | [EXP-0509](../experiments/EXP-0509-flight-records/) |
| ANIM-148 | Odd records come only from Fire Ball's blast (13, 22 segments) and the staged arm of spells 4, 9 and 21 (17, 27, 51; 16, 18, 16 segments); the bursts of 3, 7, 8, 12, 17 and 19 build no record. | High / Medium | ✔ promoted | [EXP-0509](../experiments/EXP-0509-flight-records/) |
| ANIM-149 | At picture 13 or above, shipped producers give non-zero segments only to 13, 17, 20, 27, 30, 34, 36, 51 and 60, so the eleven-picture mark arm `L05687` runs only for a 0x8b record with a non-zero segment word. | High / Medium | ✔ promoted (amended) | [EXP-0509](../experiments/EXP-0509-flight-records/); [EXP-0527](../experiments/EXP-0527-projectile-flight/); [EXP-0582](../experiments/EXP-0582-projectile-callback-lifetime/) |
| ANIM-150 | The picture-13 burst record returns 1 on driver calls 1 to 22 and is destroyed in the sweep of call 23, which also sets view `+0x74`; a SAVE between calls 22 and 23 holds it with 0 segments. | High | ✔ promoted | [EXP-0509](../experiments/EXP-0509-flight-records/) |

### ANIM-147

- Spell apply `R0268` sends one message per cast for every spell. Its two
  call sites `L01994` and `L01995` are in the actor tick `R0037`
  (`ANIM-110`). Spell 14 goes to `R0269` (0x8a or 0x8c, `MAGIC-287`).
  Every other spell goes to the target sender `R0617` or the cell sender
  `R0618`, which write 0x86 with picture byte 2 × spell + 8, or 0x8b when
  the source has no client ID.
- Client arm 0x86, even picture (`L03013`): the caster is looked up in the
  unit hash `+0x9b8`. The message is dropped when the caster's run counter
  `+0xa0` is non-zero or its class word `+0x1c` is 0. Otherwise the caster
  gets action 8, actionphase 0, run counter = class `+0x68`, and
  actionspell := picture; its aim is described in `MAGIC-288`. Arm 0x8a
  (`L03097`) does the same for spell 14 with actionspell 36 (`ANIM-122`).
- Cast producer `R0620` builds the record at the cast frame. It is slot
  `+0x5c` of the CUnit and CAirUnit vtables, called by the action-8 arm of
  the actor driver `R0548` (`MAGIC-261`; `evidence/tables.txt` shows no
  rel32 caller and two vtable dwords). When the caster's target `+0x86` is
  non-zero and not in the unit hash it returns with no record. It reads no
  registry row. It copies the caster's word list `+0xa8` into the record,
  sets action 1 and actionphase 0, and takes segments from the switch
  `L05380`/`L05382`: picture 10 dist/200, 12 dist/384, 20 and 30: 1,
  34 and 36: 13, 60: 21, every other picture 0. Picture 60 gets a second
  record by the copy constructor `L03008`.
- Over the 28 shipped spells (EN and RU Data.bin Spells rows equal), the
  pictures with non-zero segments are 10, 12, 20, 30, 34, 36 and 60 (spells
  1, 2, 6, 11, 13, 14, 26). The 0x401 pass `R0334` sweeps the actor map,
  which runs `R0548` and so the producer, before the record map
  (`ANIM-113`). The other 21 records therefore return 0 on their first
  driver call (`L02817`) in the same pass and are destroyed by its record
  sweep (`L13423`), after consuming a counter ID.
- `CProjectile` (vtable `L02587`) is built at seven call sites only: arms
  0x86 (`L03002`), 0x8b (`L03003`), 0x8c (`L03004`), the unit shot
  (`L03005`), the cast producer (`L03006`, `L03009`) and LOAD
  (`L03007`). The vtable dword occurs only in the two constructors.
- Unit shots: nine EN `units/units.reg` sections hold their own Projectile,
  values 1 to 7, 10 and 12 (RU file identical). All are below 13.

**Confidence.** High for the routes, the segment table and the same-pass
death of a 0-segment cast record: listings, jump-table reads, the builder
enumeration by rel32 and raw-dword passes, and the pass order of `ANIM-113`
and `MAGIC-261`. Medium that every cast enters `R0268`: its callers are
in the actor tick (`ANIM-110`), but no census of casts that bypass that
tick was made.

**Unknown.** Inheritance of Projectile by the 25 sections without their own
key is `SAV-1196`'s scope, not read here.

**Evidence.** [EXP-0509](../experiments/EXP-0509-flight-records/),
`evidence/q1-listings.txt`, `evidence/tables.txt`,
`evidence/q1-spell-routes.tsv`, `evidence/q1-shot-classes.tsv`.

### ANIM-148

- The opcode sweep over `.text` finds 11 immediate byte stores of 0x86,
  0x87, 0x8a, 0x8b or 0x8c at displacement 9. The 0x86 stores are the two
  cast senders, the staged sender `R0638` (`L05303`) and the blast
  sender `R0635` (`L03055`), plus the static constructor of the shared
  buffer `L03042`. Register-form writers and senders that reuse that
  buffer without writing `+9` are closed by `ANIM-110` and `ANIM-122`.
- Blast sender `R0635`: for an effect whose byte `+0xc` is 2 it sends
  0x86 with picture = effect `+0xe` (13 for Fire Ball), the cell bytes of the
  effect position and segment word 22 (`ANIM-123`). For any other effect it
  sends the 0x87 mask from `L13741`.
- Staged sender `R0638` has one caller, `L03060`, in the ring walker
  `R0639`. Its lifetime byte is 16, or 18 for spell 9 (`L02925`,
  `L02926`). The walker runs for an AreaEffect whose mode `+0x08` is 2,
  which the builder stores for Distribution 5 (`L05400`,
  `MAGIC-AREATICK-036`); that rule is read from that claim, not from a
  listing here. Spells with Distribution 5 are 4, 9 and 21: pictures 17, 27
  and 51.
- Client arm 0x86, odd picture with an in-range non-null registry slot,
  builds the record at the cell centre with actionx/y/z = x/y/z, target 0,
  actionphase −1, action 1 and segments from the message, and plays sound
  500 + picture except for 51.
- Spells 3, 7, 8, 12, 17 and 19 build an AreaEffect in cloud mode with a
  map layer (`MAGIC-BURST-031`, `MAGIC-AREATICK-036`, `MAGIC-MAPLAYER-040`).
  No 0x86 writer carries a burst picture for them, so their burst builds no
  record; their cast still builds a 0-segment record (`ANIM-147`). In the
  effect creator's spell switch (`evidence/tables.txt`) spell 3 takes the
  default arm `L03046`, and 7, 8, 12, 17 and 19 take their own arms
  `L13012`, `L13013`, `L05462`, `L05463` and `L05129`, which were
  not listed.
- Odd rows 15, 23, 25 and 47 exist in `projectiles.reg` but no found 0x86
  writer carries them.

**Confidence.** High for the odd producers: the sweep, the caller pass and
the listings agree, with `ANIM-110` and `ANIM-122` closing register-form
writes and buffer reuse. The sweep does not see an opcode copied by a relay
of a received message. Medium for the class and mode of the six non-burst
spells, which rest on the cited claims and not on listings here.

**Evidence.** [EXP-0509](../experiments/EXP-0509-flight-records/),
`evidence/q1-opcode-sweep.txt`, `evidence/q1-listings.txt`,
`evidence/tables.txt`.

### ANIM-149

Life of each record at picture 13 or above, from the driver `R0558`
(`ANIM-143` gives the switch map):

| Picture | Producer, segments | Per call | Last call |
|---|---|---|---|
| 13 | blast, 22, actionphase −1 | phase (ap/2) mod 11; no move; ap 4 registers 3 × 3 cells in view hash `+0xa7c`; ap 8 ORs 0x2000 into 3 × 3 tile words | call 23 sets view `+0x74` (`ANIM-150`) |
| 17, 27 | staged, 16 or 18, −1 | travel arm with zero step; phase (ap/2) mod Phases | call 17 or 19 returns 0 |
| 51 | staged, 16, −1 | arm `L13623`: phase = ap; sound 551 at ap 8 | call 17 returns 0 |
| 20, 30 | cast, 1, 0 | target found: snap to actionx/y, phase 1, put (picture << 16) or 0x20 into the target's `+0x124` array | call 2 returns 0 |
| 34, 36 | cast 13, 0; 0x8b 5, −1; 0x8c 13, −1 | ramp `L02881`; `R1089` rebuilds `+0x110` | call 14 or 6 returns 0 |
| 60 | cast, 21, 0, two records | phase = ap − 1; no move | call 22 returns 0 |
| 18, 24, 28, 40, 44, 48, 52, 54, 56, 62, 64 | cast, 0 | arm `L05687` not reached | call 1 returns 0 |
| other even 14 to 64 | cast, 0 | none | call 1 returns 0 |

- Every call, including the one that returns 0, first calls `R0347` and,
  when it returns an object, that object's slot `+0x7c`
  (`L13742..L13743`), then `CALL [L13744]` at `L13745` with view
  `+0xf4` passed twice and a local rectangle built from `+0x50/+0x54/+0x68`;
  the `R0347` result/callback remains unresolved; ANIM-157 resolves the import as `USER32!UnionRect`. After the zero test
  at `L02817`, the returning path stores only picture 13's view `+0x74`
  and allocates and sends nothing.
- The record's end also runs its destructor through vtable `+4`
  (`L13746`) in the record sweep; that routine was not listed.
- A 0x8b record's segment word is the message's `+0xf`: dist/Speed for
  spells 1 and 2, 5 for spell 13, 0 otherwise, or a stale value when the
  target sender has a null target (`MAGIC-288`). Only such a record reaches
  arm `L05687`.

**Confidence.** High for the arms (complete driver listing). Medium for
reachability of `L05687`: which sources send 0x8b is Unknown.

**Unknown.** What draws pictures 18, 24, 28, 40, 44, 52, 54 and 62 on their
target, if anything; how the target's `+0x124` mark of 20 and 30 is removed.
ANIM-176 lists the selected destructor bodies; they do not directly inspect
that target array. Their nonempty owned-child dispatch remains an open edge.

**Evidence.** [EXP-0509](../experiments/EXP-0509-flight-records/),
`evidence/q2-listings.txt`, `evidence/q2-life.tsv`,
`evidence/tables.txt`.


**Amended.** ANIM-157 identifies the pre-zero-test import as `USER32!UnionRect`.
ANIM-175 resolves the bound prologue slot as a window getter, and ANIM-176
supplies the selected destructor chain. The target-mark lifecycle remains
Unknown. The arm/lifetime conclusions and their grades stand.

### ANIM-150

- Arm 0x86 builds the picture-13 record with actionphase −1 and segments 22.
  Each driver call with non-zero segments increments actionphase and ends
  with segments − 1 and return 1 (`L05583`, `L13747`). Call 22 leaves
  segments 0 and actionphase 21.
- Call 23 tests segments at `L02817`; with 0 and picture 13 it stores 1
  into view `+0x74` (`L13748`) and returns 0.
- The 0x401 pass collects every record whose driver returned 0, unlinks it
  and calls its destructor through vtable `+4` at `L13423`, in the same
  step. The record therefore leaves the store in the 23rd sweep that calls
  it.
- In the timer entries `R0260` and `R0454` the client dispatcher runs
  before the 0x401 pass (`ANIM-113`), so a record built by a message arm
  gets call 1 in the step that dispatches the message and call 23, its
  removal, 22 steps later.
- View `+0x74` is read at `L13749` and `L13750` in the view frame
  `R0379`, and set to 1 by `L13751` before it calls that frame.
- SAVE between calls 22 and 23 writes the record like any other
  (`SAV-1202`), with segments 0; LOAD rebuilds it and its first call is the
  removal call.
- Corpus: `game0024` holds picture 13 at actionphase 7, segments 14 and
  phase 3, which is the build state after 8 calls.

**Confidence.** High: the zero test precedes the decrement in one routine,
and the sweep's collection and destroy are listed.

**Unknown.** What a redraw request through view `+0x74` repaints. The step
count from the message's arrival through the timer entries `R0455` and
`R0640` and the other callers of `R0509` (`R0644`, `R0645`),
which `ANIM-113` leaves open.

**Evidence.** [EXP-0509](../experiments/EXP-0509-flight-records/),
`evidence/q2-listings.txt`, `evidence/q3-listings.txt`,
`evidence/corpus-projectiles.txt`.

## Flight with a moving target

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-155 | On the client driver's default travel arm, each positive-count call adds trunc((current aim - current position)/remaining) per axis; a resolved target refreshes aim and direction before the step. | High | ✔ promoted | [EXP-0527](../experiments/EXP-0527-projectile-flight/) |
| ANIM-156 | Unit-shot records retain a client target word even for picture 12; a normal Fire Ball spell record instead retains a cell-centre point with target word zero. | High | ✔ promoted | [EXP-0527](../experiments/EXP-0527-projectile-flight/) |
| ANIM-157 | A missing client target preserves aim and direction until countdown completion; opcode 0x74 changes the target's visibility flag, without removing a projectile in that arm. | High / Medium | ✔ promoted (amended) | [EXP-0527](../experiments/EXP-0527-projectile-flight/); [EXP-0582](../experiments/EXP-0582-projectile-callback-lifetime/) |

### ANIM-155

In action 1 of `R0558`, a nonzero word `actiontarget +0x86` is resolved
through view `+0x9b8`. A found node supplies its drawable pointer. The driver
copies target `+0x58/+0x5c/+0x10` into `actionx/y/z +0x88/+0x8c/+0x90` and
recomputes byte `actiondir +0x85` using `L02828` from projectile current
`x/y +8/+0xc`. These are the target's current horizontal footprint centre
and height, not a release line (`ANIM-101`, `ANIM-139`).

For each axis, signed subtraction and `IDIV` produce
`step = trunc((aim-position)/actionsegments)`. The default arm at `L05578`
adds those steps to `x/y/z`. It copies actiondir to dword `dir +0x6c`.
The tail decrements the counter. At remaining 1 the step reaches the aim
used by that call exactly. The following call sees zero and returns
finished before movement. The counter is not extended when the target moves.

The direction helper and draw frame rule remain `ANIM-138` and
`ANIM-PROJ-026`, whose trail-field clause is partially retracted. A step can
be zero because division truncates. A moving target can change both speed
and direction. The final point is the last resolved aim, or the retained
aim when resolution fails.

**Confidence.** High for this local default arm: the complete driver,
direction helper and fixed synthetic fragment bounds are committed.
Twenty steps in five trajectories reproduce stationary, moving, missing
and cached-zero-HP targets. Countdown decrement in those fragment trials
is supplied by the harness; the native decrement and zero test are listed.
This is not a native schedule or whole-image writer enumeration.

**Unknown.** Exact native update/draw ordering and coordinate arithmetic
outside the measured ordinary signed-coordinate population. Other driver
arms use the separate rules of ANIM-149.

### ANIM-156

`R0603` writes the shooter's client target word into record `+0x86`.
It sets action 1, actionphase 0 and segments to the truncated source-to-target
distance divided by 200. Its distance uses shooter and target current x/y
and excludes the class ShootOffset adjustment in the projectile start
point. The new record's aim starts at the constructor's zero values and is
refreshed by the first successful target lookup (`SAV-1130`, `SAV-1188`).

The shipped unit registry's resolved shot pictures are 1 through 7, 10 and
12 (`ANIM-147`). Every one takes the default travel arm. Picture 12 alone
therefore does not imply a point cast. Unit-shot target identity survives
independently of that picture's absent Homing key.

For spell messages, the producer obeys the source's actiontarget and aim.
Client arms 0x86 and 0x8b use registry Homing: nonzero selects a target word;
zero selects packed cell bytes and expands each coordinate to cell*256+128
(`MAGIC-288`). Shipped Fire Arrow picture 10 has Homing 1 and target sender;
Fire Ball picture 12 has Homing 0 and cell sender. Its normal spell record
has target zero and a fixed point. The spell sender/point calculation and
the simulation destination are distinct from the unit-shot producer.

**Confidence.** High for the named release branches and installed EN/RU
registries/28 spell parameter rows. Listings and `spell-routes.tsv` preserve
the selection facts. This does not claim that all sources without a client
ID have been observed, or that every target pointer survives release.

### ANIM-157

When actiontarget lookup fails at `L14296..L13254`, the driver does not
write actionx/y/z or actiondir. The default arm continues toward that held
point, including zero when no successful lookup has ever occurred. Target
cached HP is not an admission test in this lookup/movement path. A resolved
synthetic target with cached HP word `+0xfc` zero takes the same four steps
as a resolved positive-HP target.

Client opcode 0x74 resolves the actor at `L14297` and sets or clears bit
0x80 of its `+0x18c` flags. This arm does not unlink the actor hash node,
read a projectile or cancel a projectile. The read layer selector and
minimap gate consume that bit. An actor becoming hidden is therefore not
the same local operation as its target word becoming unresolvable.

The import at `L13744`, called before the driver's zero test, is
`USER32!UnionRect`. Its call merges rectangles; it is not an unresolved
damage callback. ANIM-149's import Unknown is amended by this result.

**Confidence.** High for the named local driver, opcode arm, flag consumers
and PE import identity. Medium for continued target resolvability after
death or leave-map: the linear displacement/immediate scan preserves 237
hits, but their ownership and indirect/bulk-copy paths are not closed.
No global target-lifetime or removal-set absence is claimed.

**Unknown.** The client hash's complete corpse/removal/ID-reuse lifetime.
Static closure of all actor deletion paths, or a native identity watchpoint
from release through death/leave-map, would settle it.

**Amended.** ANIM-175 resolves the bound prologue window getter; ANIM-176
lists the selected projectile destructor chain. Neither result closes the
client hash's complete actor lifetime or the nonempty owned-child dispatch.

## Projectile prologue, destructor and geometry

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-175 | On the application binding, the projectile prologue calls a window getter, then UnionRect with view +0xf4 before the zero-count test. | High / Unknown | ● active | [EXP-0582](../experiments/EXP-0582-projectile-callback-lifetime/) |
| ANIM-176 | The selected projectile destructor submits its own array buffers to R0525; a nonempty base pointer array first dispatches each nonnull child's slot +4. | High / Unknown | ● active | [EXP-0582](../experiments/EXP-0582-projectile-callback-lifetime/) |
| ANIM-177 | With the projectile table, R0614 derives cell, screen and terrain-height fields from cached +0x28/+0x2c; its two size slots return 1. | High | ● active | [EXP-0582](../experiments/EXP-0582-projectile-callback-lifetime/) |

### ANIM-175

The retained driver prologue calls `R0347`, tests the result, then calls
it again and dispatches the returned object's slot `+0x7c`. The driver
does not use that slot's return value. `R0347` reads thread-state `+4`,
falling back to module-state `+4` when zero. Application base constructor
`R2293` stores its receiver in both fields. Application constructor
`L01312` installs table `L01179`; its slot at `L16170` is
`R2294`.

That bound slot returns receiver dword `+0x20` when nonzero, then `+0x1c`
when nonzero. With both zero it calls `USER32!GetActiveWindow` and
`R2295`. The latter obtains thread-state `+0x14`'s handle map, creating
it on a null pointer, looks up a handle and can insert a temporary wrapper.
Its reached posthelper can clear a prior wrapper link and pair the returned
wrapper's `+0x38` with another object's `+0x24`. Thread-data accessors also
have lazy-initialization calls. These are framework-state paths, not a
projectile receiver passed to slot `+0x7c`. The reached map owner, lookup
and posthelpers are `R2296`, `R2297`, `R2298` and
`R2299`.

The next prologue call is `USER32!UnionRect`, with view `+0xf4` as both
destination and first source. Its second source is built from projectile
screen x `+0x50`, screen y `+0x54` and terrain height `+0x68`: left is
`(x-64)&~31`, right is `((x+64)&~31)+32`, top is `y-height-64`, bottom is
`y-height+64`. This call precedes the `+0xa0` zero test, including a call
that returns finished. The union may equal the prior rectangle; no effective
runtime rectangle growth was measured.

**Confidence.** High for the named constructor stores, table slot, guard
order, local field operations and retained rectangle call. The selected
Capstone listings preserve instruction widths and local branch targets;
the import-table walk identifies GetActiveWindow among 471 imports. This
is one byte-identical EN/RU image. Unknown for runtime receiver variants,
fallback reachability and effects of unread framework initialization,
factory, map-insertion and allocation callees. No whole-image absence is
claimed.

**Unknown.** Native entry with another thread-object table, null-window
fallback activation and complete framework helper effects. Capture the
returned thread/table and getter path, or close those named helper bodies.
This result supplies no runtime scheduling or pixel witness.

**Evidence.** [EXP-0582](../experiments/EXP-0582-projectile-callback-lifetime/EXP-0582.md),
[bound getter](../experiments/EXP-0582-projectile-callback-lifetime/evidence/w17-thread-main-window-getter.txt),
[application binding](../experiments/EXP-0582-projectile-callback-lifetime/evidence/w16-application-base-constructor.txt),
[fallback tail](../experiments/EXP-0582-projectile-callback-lifetime/evidence/w23b-window-map-tail.txt).

### ANIM-176

Constructor `R0609` installs projectile table `L02587`. Slot `+4` is
scalar destructor `L13746`: it calls `R2300`, then calls `R0525`
with the projectile pointer only when flag byte `[esp+8]&1` is nonzero.
Body `R2300` calls `R2301` on projectile `+0x138`, then base
destructor `R2302` on the projectile.

The base first installs `L16171`. While dword count `+0xd0` is nonzero,
it reads the first pointer from data `+0xcc`. A nonnull pointer receives
virtual slot `+4` with argument 1. The base shifts the remaining pointers
by `count-1` dwords, decrements count and repeats, including a null entry.
It then calls `R2301` on its own `+0x124`, submits nonnull data pointers
`+0x114`, `+0xcc` and `+0xac` to `R0525`, and rewrites the embedded
tables and final object table to their base forms. `R2301` submits its
embedded receiver's data `+4` without a local null test. AI-573 identifies
`R0525` as the one-call wrapper for `L11036`.

**Confidence.** High for these complete selected bodies, dword widths,
guards, copy count and call order. Unknown for the dynamic child's type,
the effects of its slot `+4`, and the unread `L11036` primitive. Buffer
submission is observed; complete heap-release semantics are not asserted.

**Unknown.** A nonempty pointer array's child constructor/table binding and
runtime reachability. Identify a pointer inserted into projectile `+0xcc`,
retain its table and trace slot `+4`. The selected bodies do not directly
look up actiontarget or erase its `+0x124` marks; the dynamic child edge
prevents a whole-lifetime absence conclusion.

**Evidence.** [EXP-0582](../experiments/EXP-0582-projectile-callback-lifetime/EXP-0582.md),
[scalar wrapper](../experiments/EXP-0582-projectile-callback-lifetime/evidence/w01-projectile-scalar-destructor.txt),
[projectile body](../experiments/EXP-0582-projectile-callback-lifetime/evidence/w05-projectile-destructor.txt),
[base body](../experiments/EXP-0582-projectile-callback-lifetime/evidence/w10-base-destructor.txt).

### ANIM-177

`R0614` derives cell `+0x34/+0x38` from arithmetic right shifts of cached
`+0x28/+0x2c` by 8. It computes viewport bounds `+0x3c..+0x4c`, screen
`+0x50/+0x54`, centre/cache fields `+0x58..+0x64`, and terrain height
`+0x68`. The projectile table binds size slots `+0x20/+0x24` to
`L03099` and `L03100`; both return 1. Screen x is `(cachedX>>3)-(view[+5c]<<5)`;
screen y uses cachedY and view `+0x60` in the same expression. Terrain
height reads four signed terrain bytes and interpolates the subcell point.

**Confidence.** High for the complete selected geometry body and both bound
six-byte getters. Its stores target the projectile or stack locals; its
four calls are the two constant size getters. The body does not write the
view, alter cached `+0x28/+0x2c`, or register a map node. This is a local
body statement, not a writer or registration census.

**Unknown.** Native ordering of this derivation, the driver and drawing,
and external writers of cached coordinates. A native post-LOAD trace of
those calls would settle their order; none was run.

**Evidence.** [EXP-0582](../experiments/EXP-0582-projectile-callback-lifetime/EXP-0582.md),
[geometry](../experiments/EXP-0582-projectile-callback-lifetime/evidence/w20-cached-geometry.txt),
[size X](../experiments/EXP-0582-projectile-callback-lifetime/evidence/w25-projectile-width.txt),
[size Y](../experiments/EXP-0582-projectile-callback-lifetime/evidence/w26-projectile-height.txt).

## Death and departure lifecycle

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-164 | A client flight resolves only its target word key: miss keeps the last aim, a same-key replacement supplies new aim; corpse stage 5 makes the simulation numeric ID eligible for reuse without freeing that actor. | High / Unknown | ● active (branch candidate) | [EXP-0528](../experiments/EXP-0528-death-lifecycle/) |
| ANIM-166 | The measured lifecycle windows use byte-identical installed EN/RU executables; unsearched lifecycle data and locale runtime outcomes remain Unknown. | High / Unknown | ● active (branch candidate) | [EXP-0528](../experiments/EXP-0528-death-lifecycle/) |

### ANIM-164

`L05558` compares the 16-bit key only. CProjectile `R0558` looks up actiontarget word `+86` each call. Hit copies the found drawable point; miss retains aim and direction and continues countdown. A replacement resolving under that key therefore supplies the next aim, conditionally on hash contents.

Corpse `R0867` at HP<-600 sets stage 5 and HP=-10001, emits an update, clears its ID bit through `R0868`, then stores identity `+4=0`. Its body does not free the actor; HP<-10000 returns on later calls. `R0936` selects and sets the lowest free bitmap bit when a clear bit exists. It has no generation read. Simulation strike/PointEffect pointers are not these word-key lookups.

**Confidence.** High for the named local stores, branch predicates and call order. The weakest new dependency is aligned x86 decoding and the selected branch/table identity; the committed windows preserve those boundaries. Unknown for the whole-lifetime or scheduling alternatives named below.

**Unknown.** Native same-key replacement before flight expiry, all client hash mutation paths, full bitmap exhaustion and simulation heap-address reuse. Trace a live flight across delete/create timing and close pointer owners; an ID reuse alone does not change stored pointer bits.

**Evidence.** [EXP-0528](../experiments/EXP-0528-death-lifecycle/EXP-0528.md), [w23-actor-lookup.txt](../experiments/EXP-0528-death-lifecycle/evidence/w23-actor-lookup.txt), [w39-identity-bitmap.txt](../experiments/EXP-0528-death-lifecycle/evidence/w39-identity-bitmap.txt), [w06-decay.txt](../experiments/EXP-0528-death-lifecycle/evidence/w06-decay.txt), [w54-client-projectile-driver.txt](../experiments/EXP-0528-death-lifecycle/evidence/w54-client-projectile-driver.txt), [w52-effect-input-cleanup.txt](../experiments/EXP-0528-death-lifecycle/evidence/w52-effect-input-cleanup.txt), [w35-physical-expiry.txt](../experiments/EXP-0528-death-lifecycle/evidence/w35-physical-expiry.txt)

### ANIM-166

The probe reads both installed ROM1 `rom.exe` files and compares full bytes and SHA-256. Equal bytes make the selected branch, table and pointer measurements one shared code witness, not independent confirmation. MAGIC-295 supplies existing equality for its projectile/spell route-selecting data population. No new data-member census or runtime is performed here.

**Confidence.** High for full executable byte equality, with recorded hashes. This is one shared code witness. Unknown for unsearched data and runtime.

**Unknown.** Data consumed by unread lifecycle paths and locale runtime outcomes. Enumerate their native data reads and compare those members before claiming whole-lifecycle locale equality.

**Evidence.** [EXP-0528](../experiments/EXP-0528-death-lifecycle/EXP-0528.md), [image-hashes.txt](../experiments/EXP-0528-death-lifecycle/evidence/image-hashes.txt), [instrument.txt](../experiments/EXP-0528-death-lifecycle/evidence/instrument.txt)

## Selected client stage and key updates

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-163 | The selected client stage 5 arm deletes the word-key actor drawable; the selected creation/update path writes its supplied drawable on both key hit and miss. | High / Unknown | ● active (branch candidate) | [EXP-0528](../experiments/EXP-0528-death-lifecycle/) |

### ANIM-163

The six-entry table at `L02543` maps stages 2..4 to `L02767` and stage 5
to `L02768`. The stage 5 body unlinks the `view+9b8` word-key association,
recycles its node, decrements count and calls the drawable scalar destructor
through slot `+4` with argument 1 at `L14303`. The measured CUnit driver
returns 1 on its local exits; expiry alone is not this deletion path.

The selected creation/update path at `L14304` calls word-key lookup. A hit
skips node allocation. Both hit and miss write the supplied frame-local drawable
pointer into node `+c` at `L14305`. Thus a different supplied drawable can
become the next word-key lookup result, without a generation check. ANIM-164
states the conditional projectile consequence and simulation ID allocator.

**Confidence.** High for the aligned branch, stage table, hash writes and
scalar-delete call in the committed windows. The weakest dependency is the
selected dispatch object's decoded stage and supplied drawable identity.
Unknown for upstream allocation, the full sender/decoder link and occurrence.

**Unknown.** Complete wire decode from simulation actor `+13c` to the selected
client `+15a`, all client hash mutation paths and native replacement timing.
Trace that decode and a retained flight across delete/create before asserting
native same-ID retarget occurrence.

**Evidence.** [EXP-0528](../experiments/EXP-0528-death-lifecycle/EXP-0528.md),
[w40](../experiments/EXP-0528-death-lifecycle/evidence/w40-actor-sync.txt),
[w58](../experiments/EXP-0528-death-lifecycle/evidence/w58-stage-tail.txt),
[w59](../experiments/EXP-0528-death-lifecycle/evidence/w59-stage-dispatch.txt),
[w62](../experiments/EXP-0528-death-lifecycle/evidence/w62-actor-create-update.txt),
[w22](../experiments/EXP-0528-death-lifecycle/evidence/w22-client-unit-driver.txt),
[w57](../experiments/EXP-0528-death-lifecycle/evidence/w57-actor-message-sender.txt).

## Teleport relocation and presentation

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-TELEPORT-167 | The read geometry uses cached drawable coordinates; Teleport's copied source cache can still feed projection. | High / Medium | ● active (branch candidate, amended) | [EXP-0569](../experiments/EXP-0569-teleport/) |
| ANIM-TELEPORT-168 | The read picture-60 driver sets phase to incremented actionphase minus one; its drawer uses that phase directly. | High / Medium | ● active (branch candidate, amended) | [EXP-0569](../experiments/EXP-0569-teleport/) |
| ANIM-TELEPORT-169 | The read caster body uses the Attack timeline at draw state 8; first post-relocation frames remain Unknown. | High / Medium / Unknown | ● active (branch candidate, amended) | [EXP-0569](../experiments/EXP-0569-teleport/) |
| ANIM-TELEPORT-171 | The read client state-sync arm moves an existing drawable's raw point and cache from mask bit 0x20; the arm's own stores change action, clock and remaining only when the stage byte changes. | High / Medium | ● active (branch candidate) | [EXP-0572](../experiments/EXP-0572-teleport-timing/) |
| ANIM-TELEPORT-172 | Over a Teleport cast the source record keeps its point while the caster body keeps its Attack run; from the relocation step the body's cache holds the destination. | Medium | ● active (branch candidate) | [EXP-0572](../experiments/EXP-0572-teleport-timing/) |
| ANIM-183 | The selected view-flag frame path installs its recorded clip rectangle. | High / Unknown | ● active | [EXP-0584](../experiments/EXP-0584-projectile-notifications/EXP-0584.md) |
| ANIM-184 | The selected first frame-callee prefix guards and stores an object-table dispatch result. | High / Unknown | ● active | [EXP-0584](../experiments/EXP-0584-projectile-notifications/EXP-0584.md) |
| ANIM-185 | The selected second frame-callee prefix conditions a repeated object-table dispatch on recorded results. | High / Unknown | ● active | [EXP-0584](../experiments/EXP-0584-projectile-notifications/EXP-0584.md) |
| ANIM-186 | The selected completion-flag work does not identify its concrete downstream interface effects. | Unknown | ● active | [EXP-0584](../experiments/EXP-0584-projectile-notifications/EXP-0584.md) |

### ANIM-TELEPORT-167

R0614 reads cached Position +0x28/+0x2c. It stores screen +0x50 = arithmetic_shift_right(cacheX,3)-32*viewOriginX and +0x54 analogously for y. Footprint-centre +0x58/+0x5c is cache plus 128*(virtual tile extent-1); view-relative centre +0x60/+0x64 follows the same shift and scroll subtraction. Signed terrain-corner interpolation supplies +0x68.

The complete geometry body has no own raw +8/+0xc read. MAGIC-TELEPORT-358's second object copies source cache, changes its raw point to the destination-derived point, then calls this geometry body. R0558 later copies current +8/+0xc to cache at L13400/L13401. Its slot +0x50 is R1089, not this geometry routine. MAGIC-BOLTGATE-069 bounds that different slot at its existing grade.

**Confidence.** High for direct cache operands, coordinate arithmetic and the driver-tail stores. Medium for the composed old-point projection and local absence of a raw-coordinate term: virtual extent getters and external geometry scheduling were not read. No field-reader census or section scans were run.

**Unknown.** When each caster/projectile cache and geometry are refreshed relative to reception and paint. Current-state interpolation in R0548 and view scrolling are distinct inputs; actual first frames, camera follow, global cache writers and indirect scheduling remain Unknown. A complete Teleport reception/frame trace through R0509 and its view frame would settle this.

**Amended.** SAV-1255 observes both records' first driver call in their creation step (one call per head sub-tick from sub-tick 10656), so the driver tail replaces the copied source cache in that step. Paint order relative to the sweep stays Unknown.

### ANIM-TELEPORT-168

The decoded driver selector for picture 60 is index 47, value 15, target L02880. With action 1 and nonzero remaining count, R0558 increments actionphase +0x94 first, then stores phase +0x70 = actionphase-1. The common tail decrements remaining +0xa0, copies raw current coordinates into cache and returns 1. Entry with remaining 0 returns 0 before the arm.

The normal producer initializes actionphase 0 and remaining 21 for both Teleport records (MAGIC-TELEPORT-358). The local countdown model gives phases 0..20 over 21 positive-count calls and a terminal zero-count call. This counts driver calls, not measured frames or elapsed time. R1089 is an unread virtual callee here; MAGIC-BOLTGATE-069 supplies its picture-60 no-work branch as prior evidence.

The decoded drawer selector for picture 60 is index 53, value 5, target L13642. R0556 passes +0x70 directly as frame to sprite slot +0x18. It bypasses the default folded-direction frame expression. ANIM-PROJ-025's former decompiled phase=actionphase clause is partially retracted.

**Confidence.** High for the freshly read dispatch tables, phase stores and draw arguments. Medium for the 21-call composed lifetime because the virtual callee and destruction/scheduling sweep were not freshly read. Sprite virtual implementation and actual visible stamps were not observed.

**Unknown.** Removal pass, first successful call relative to spawn/paint, loaded first draw, redraw count and sprite asset frame availability. ANIM-150's picture-13 timer/sweep proof is not generalized to Teleport scheduling.

**Amended.** SAV-1255 observes, in one owner series, actionphase plus remaining equal to 21 and phase equal to actionphase - 1 in all ten stored records, with one driver call per head sub-tick from the creation step. The removal pass and native frames stay Unknown.

### ANIM-TELEPORT-169

The nine decoded state pointers of R0552 map state +0x74 = 8 to L16008, also used by states 3 and 7. This arm reads phase +0x70 through class timeline +0x58, with the class direction/block expression and Flip handling. Body positioning reads view-relative cached centre +0x60/+0x64, class sizing/centre differences, z +0x10 and terrain lift +0x68. Hero sheets +0x194/+0x198 and ordinary class sheets use their own sprite calls.

The complete body also reads stone and invisibility effects; these can replace frame/palette or suppress the body by ownership. No direct actionspell +0xa4 test was found in this body. R0548's action-8 arm stores the current clock as phase, increments it and copies current position to cache. Its action-1 arm instead divides remaining x/y displacement by ticks remaining before storing current position.

**Confidence.** High for the state table, positive frame/position operands and action-driver stores. Medium for the bounded absence of a Teleport-specific hide or interpolation branch in these two bodies: no section scans or indirect-call census were run. Unknown for the exact first post-relocation sprite.

**Unknown.** Reception of R0059's updates in R0509, synchronization of raw/current/cache/action, geometry-versus-paint order, view/camera updates, helper effects and sprite virtuals. These bodies cannot establish immediate disappearance, a trail from the old point or the first visible new-point frame.

**Amended.** ANIM-TELEPORT-171 reads the Unknown's reception arm in R0509: a 0x20 update moves raw point and cache and keeps action 8. ANIM-TELEPORT-172 composes the post-relocation Attack frames at Medium. The first visible sprite stays Unknown.

### ANIM-TELEPORT-171

Opcodes 0x6c, 0x6e, 0x6f and 0x70 select arm L02530 (ANIM-MSG-005), read whole to the next arm at L04899. It decodes mask dword msg +0x14; bit 0x20 supplies two words to [L02531]/[L16031]. A drawable found in view +0x9b8 joins the creation path at L16032. There bit 0x20 stores raw +8 and +0xc (L09189, L09190). For every message the arm then copies raw to cache +0x28/+0x2c and stores +0x10 = 0 (L16033..L16034). Bit 0x10 stores facing +0x6c.

The arm's only stores to +0x84, +0xa0 and +0x94 follow the stage switch at L02769. Its decoded table L02543 sends stage 0 to L16035, 1 to L16036, 2 to 4 to L02767 and 5 to L02768. Stage 0 after an old stage of 0 stores none of them; after a nonzero old stage it stores +0x84 = 0. Stage 1 after 0 starts action 6. The tail calls R0614 when view +0x3dc bit 0 and view +0x80 are set.

The relocation sends R0059 with mask -1 from the stand helper and 0x20 from the arm (MAGIC-TELEPORT-356); bit 0x20 survives the sender's reductions (SAV-1118). A living caster therefore takes the destination point in the client in the timer step its sync is dequeued, keeping action 8, its clock and its remaining count.

**Confidence.** High for the arm's own stores, the decoded stage table and the absence of other +0x84/+0xa0/+0x94 stores inside the arm, from the whole-arm listing (evidence/out/state_arm.txt) of displacements 0x81 to 0x84, 0x91 to 0x97 and 0x9d to 0xa3. The arm's callees and pointers it copies into registers were not followed, and no section scan ran, so the claim covers the arm's own instructions only. Medium for the caster effect: the stage byte sent for a living caster and the dequeue step are cited, not read here.

**Unknown.** Other client writers of drawable +0x84 between the sync and the sweep; the dispatcher's other arms were not read. The arm's callees were not read: R0551 (4 sites), R1196 (5), R0588 (5), R0082 (3), R0747 (2), R0544, R0589, R0594, R0590, R0593 and others. Paint order.

### ANIM-TELEPORT-172

Record 652, the first picture-60 record (MAGIC-TELEPORT-358), holds raw (5200, 15943) in all five saves of SAV-1255, including the save after the relocation. That is the source cell centre (5248, 16000) offset by (-48, -57); MAGIC-TELEPORT-358 routes picture 60 through MAGIC-261's Selection fallback, whose per-class value was not read here. The driver changes phase and count only (ANIM-TELEPORT-168), and phase k falls on driver call k + 1: phases 0 to 20 over steps S to S + 20, independent of the caster. Record 653 holds the destination raw point; its copied source cache is replaced on its first driver call (ANIM-TELEPORT-167).

The caster runs action 8, the Attack run of ANIM-TELEPORT-169's state-8 arm, with phase = clock: phases 0 to 11 for Attack length 12. At the relocation step S + 8 the sync sets raw and cache to the destination (ANIM-TELEPORT-171) before the sweep, and R0548 copies raw to cache on each call (MAGIC-TELEPORT-371). Phases 0 to 7 thus have a source cache and phases 8 to 11 a destination cache. At S + 12 the driver takes its idle branch. At the relocation step the records draw phase 8 of 21.

**Confidence.** Medium. Paint order relative to the sweep, the body centre +0x60/+0x64 derived from the cache, the cue's audibility and sprite virtuals are not read. No read body draws a trail or hides the caster; this is a local negative without section scans.

**Unknown.** The first native frame at each end, and any camera or view update.

### ANIM-183

The retained three-field gate admits the selected frame path for nonzero
view+0x74, +0x78 or +0x7c. The measured range builds
(V5c,V60,V5c+V64,V60+V68), calls R0541 with this tuple and the recorded
view+0x80/+0xa8 operands, then calls L16181 and L16182 with ECX reloaded
from [L16183]. It passes view+0xf4 to R0373. TERR-218 establishes this
setter copying four dwords into clip globals L01503..L01506.

A fresh nonzero view+0x74 test admits the separately measured R0355 call.
The earlier callees may change state before that test; the first range is
not exclusively guarded by +0x74.

**Confidence.** High for the selected local operands, call order and immediate
clip setter bound by TERR-218. ANIM-150 supplies the retained gate context.
These static instructions do not establish complete repaint extent or pixels.

**Unknown.** Complete callees, runtime admission, changed state between the
tests and the externally observable result. No dynamic interface is inferred.

**Evidence.** [EXP-0584](../experiments/EXP-0584-projectile-notifications/EXP-0584.md), [frame work](../experiments/EXP-0584-projectile-notifications/evidence/r01-three-field-gate-work.txt),
[fresh flag arm](../experiments/EXP-0584-projectile-notifications/evidence/r02-74-nonzero-work.txt); ANIM-150 and TERR-218.

### ANIM-184

For receiver S passed from [L16183], the selected L16181..L16184 prefix
returns 0 when [S+0x12cc] is zero. Otherwise it builds
(0,0,[S+0x1298],[S+0x129c]), chooses 1 or 3 according to [S+0x858], and dispatches
the table+0x30 of [S+0x83c] with the explicit recorded stack operands. It
stores the return value in [S+4] and returns whether that value was zero.

**Confidence.** High for these selected instructions on the identified image.
The bounded 128-byte prefix decodes completely. This is not a body census.

**Unknown.** The receiver construction, concrete table target and externally
observable operation. Zero is a comparison value, not an inferred API result.

**Evidence.** [EXP-0584](../experiments/EXP-0584-projectile-notifications/EXP-0584.md), [selected prefix](../experiments/EXP-0584-projectile-notifications/evidence/r03-dark-entry-prefix.txt).

### ANIM-185

For receiver S passed from [L16183], the selected L16182..L16185 prefix
dispatches [S+0x838]'s table+0x4c and returns 0 for a nonzero result. On zero
it admits a loop when signed [S+0x84c] is positive. Each iteration dispatches
that object's table+0x20 with explicit pushes 1,[S+0x83c],item,object; the item
comes from [S+0x848]. A nonzero result returns 0. The count is reread, so this
does not establish an exact initial-count number of iterations. The admitted
completion path, including a nonpositive initial count, dispatches the currently
loaded [S+0x838]'s table+0x50 and returns whether that result was zero.

**Confidence.** High for these selected operands, guards and comparisons on
the identified image. The fixed 128-byte prefix has no undecoded tail. No
whole-function or transitive-effect census is claimed.

**Unknown.** The concrete receiver tables, called operations, changed shared
state and visible output. No API name or success convention is assigned.

**Evidence.** [EXP-0584](../experiments/EXP-0584-projectile-notifications/EXP-0584.md), [selected prefix](../experiments/EXP-0584-projectile-notifications/evidence/r04-dark-fixed-prefix.txt).

### ANIM-186

The four measured intervals establish the local frame callsites, clip setter
and selected guarded dispatches. This acquired population does not bind the
concrete targets of [S+0x83c] table+0x30 or [S+0x838] table+0x4c/+0x20/+0x50.
TERR-LIGHT-061's amended sentinel/fallback observations and SESS-COMPOSE-058's
surface routing do not by themselves close the whole R0541/R0355 effects.
Both reused cards retain their active status and original confidence limits.

**Confidence.** Unknown for those concrete bindings and display outcomes.
This is a boundary of the selected intervals and reused evidence, not a global
absence claim. The attached-mark lookup was not expanded to a lifecycle census;
no claim is made about independent published target-mark authority.

**Unknown.** Receiver construction, permitted table binding and discriminating
effects would settle these specific edges. Runtime order and final pixels
require separate evidence. The prior exclusion fence remains in force.

**Evidence.** [EXP-0584](../experiments/EXP-0584-projectile-notifications/EXP-0584.md), [open edges](../experiments/EXP-0584-projectile-notifications/final-unknowns.tsv);
TERR-LIGHT-061 and SESS-COMPOSE-058.

## The drawable of a unit loaded mid-step

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-194 | The state arm builds a new drawable with action `+0x84`, clock `+0x94`, `+0xa0` and stage `+0x15a` at 0; no mask bit stores the action, so it starts in action 0 when the entry message carries stage 0. | High / Medium | ✔ promoted (branch candidate) | [EXP-0629](../experiments/EXP-0629-mage-chase-cell/) |
| ANIM-195 | In `magesmoving.sav` four casting mages are mid-step with stage `+0x13c` 0; by `SAV-1119` and `ANIM-194` their drawables start in action 0 at the centres of their mover cells 21,38, 20,38, 22,39 and 19,38. | Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0629](../experiments/EXP-0629-mage-chase-cell/) |

### ANIM-194

Capstone 5.0.7 listings of the EN `rom.exe` (image SHA-256 `942e9b72…7d03`; the RU image is the
same file):

- The base constructor `R1652` sets `ebx` to 0 (`L16992`) and stores it at action byte
  `+0x84` (`L02485`), `+0x85`, clock `+0x94` (`L17125`), `+0xa0` (`L17126`), `+0x88`,
  `+0x8c`, `+0x98`, `+0x9c`, `+8`, `+0xc`, `+0x6c`; `+0x80` := -1.
- The constructor `R0593` calls it and stores stage `+0x15a` := 0 (`L10347`).
- The creation path of the state arm `L02530` (`L09186..L02769`) saves the old stage
  (`L02542`) and stores, per mask bit of message `+0x14`: 1 `+0xfc`, 2 `+0x13c`, 4 `+0x108`,
  8 stage `+0x15a`, 0x10 facing `+0x6c`, 0x20 point `+8`/`+0xc`, then cache `+0x28`/`+0x2c`
  and `+0x10` := 0, and bits 0x200 to 0x80000000 bytes and words in `+0x100..+0x158`, `+0x1c`,
  `+0x24`, `+0x18`, `+0x18c`. None of these stores is to `+0x84`, `+0x94` or `+0xa0`.
- The stage switch (`L02769`, table `L02543`, `ANIM-TELEPORT-171`): stage 0 stores
  action 0 only after a nonzero old stage (`L07732..L17127`); stage 1 stores action 6
  (`L17128`, `L17129`).
- The creation callees `R0590` and `R0551` (read to `L17130`) store none of
  `+0x84`, `+0x94`, `+0xa0`, `+8`, `+0xc`; `R0551` reads `+0x84` (`L17131`).

- The other allocation path (`L09187`) builds with `R0594`, which calls `R0593` and
  stores only the vtable and `+0x10` := 0x10 (`L02802..L17132`).
- The actor-state sender `R0059` sends, under mask bit 8, actor byte `+0x13c`
  (`L17133`), the decay stage that `ANIM-DEATH-007` reads as 0 until death; a stage of 1
  would start action 6 (`L16036..L17128`).

So a living actor whose entry message carries stage 0 is drawn in action 0 at the message
point until a later message changes the action. The loaded actor action `+0x54` reaches
the drawable through no store in this path.

**Confidence.** High for the listed stores and the absence of an action store in the
read windows. Medium that no other writer changes the action before the first frame: the
arm's other callees and the dispatcher's other arms were not read.

**Unknown.** The first later message that sets the action of a loaded mid-step or casting
actor.

### ANIM-195

- `MOVE-191` lists the four mid-step units of `magesmoving.sav` and their mover cells `+06`.
  `SAV-1119` reads that the entry sender names the mover cell, as `(cell << 8) + 0x80`, for a
  non-centred actor; the drawable takes that point.
- Predicted first frames, if no tick moves them before the entry send: unit 153 at the centre
  of 21,38 (Position sub-cell 0x70,0x70), 160 at 20,38 (0x60,0x60), 168 at 22,39 (Position
  23,38), 183 at 19,38 (Position 19,37); each in action 0 with the facing the message carries.
  Actor `+0x13c` is 0 for all four (`evidence/books.tsv`), so the entry message carries
  stage 0 (`ANIM-194`). The simulation keeps them at their Positions in a cast (pending 8,
  progress 2, `+0x54` = 0xd).
- 168 and 183 are drawn one cell from their Position cells; 153 and 160 are off-centre
  inside their own mover cells and are drawn at those cells' centres.
- No party unit of either save and no unit of `mage-anim.sav` is mid-step.

**Confidence.** Medium for the points and the action: the inputs are exact; the pre-entry tick
(`SAV-1118`) and later messages are not excluded. Unknown for what is shown.

**Unknown.** A native LOAD of `magesmoving.sav` that reads each mage drawable's `+8`, `+0xc`
and `+0x84` at the first frame settles it.

## The drawable action state around a move order (EXP-0715)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-199 | Through the draw step `R0548`, `+0x74` takes `+0x84` while `+0xa0` is non-zero and 0 otherwise; opcode `0x6b` stores `+0x84` = 1, heading `+0x85` and ticks `+0xa0` from message bytes `+0xc`/`+0xd` | High / Medium | ● active | [EXP-0715](../experiments/EXP-0715-div-research-1/EXP-0715.md) |

### ANIM-199

Listings `evidence/nav/p3/q2-arm6b-head.txt`, `evidence/nav/p2/q2-arm6b.txt`,
`evidence/nav/p1/q2-drawstep-R0548.txt`; census `evidence/nav/p3/q2-disp-a0.txt` (273 memory operands with
displacement `0xa0`). The write census of `+0x84` is `ANIM-STATE-002`'s.

- Arm `0x6b` of the client dispatcher `R0509`: `+0xa0` = message byte `+0xd` (`L13314..L02516`), `+0x84` = 1
  (`L22331`), `+0x85` = message byte `+0xc` (`L22332..L22333`), and the per-heading step deltas `+0x88` and
  `+0x8c` from the tables `L02525` and `L02526`, shifted by 8.
- Draw step `R0548`: with `+0xa0` = 0 it stores `+0x74` = 0 (`L02484`); otherwise `+0x74` takes `+0x84` and
  `+0xa0` is decremented (`ANIM-STATE-002`).
- In `R0509` the stores of `+0xa0` sit beside the `+0x84` stores of opcodes `0x6b`, `0x6d`, `0x71`, `0x72`, `0x86`,
  `0x8a`, `0x8b` and `0x8c`, and of the death stage sync (`L02515`, `L02544`).
- The move and swarm builders (`VIDEO-067`) send the order and test `+0x74` in the same call; none of the 20 byte
  writes of `+0x84` lies in a builder; `+0x74` writes in builders were not censused. At that test the state reflects the last step message: 0 for a unit at rest,
  1 for a unit inside a step.

**Confidence.** High for the stores and the reset. Medium that the draw step is the only writer of `+0x74`: a write
census of `+0x74` was not run here. Medium that opcode `0x6b` is the server's step of a walking unit:
its sender was not read here, and `0x86`, `0x8b`, `0x8c`, the spawn hook and `vt+0x5c` also store 1.

**Unknown.** Whether a walking unit's next step message arrives before `+0xa0` reaches 0, which decides whether the
state drops to 0 between two cells. Settle with a run logging `+0x74` and `+0xa0` of a walking unit per draw step.

## Writers of drawable action 6 and a loaded corpse's class (EXP-0716)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-209 | Only `L17128` and `L17129` (stage arms 0→1, 1→1) store immediate 6 at a byte `+0x84`; unless one of four untraced register stores writes 6 on LOAD, a hero loaded dead at stage 2 to 4 derives his class from his slots (Medium). | High / Medium | ● active (amended) | [EXP-0716](../experiments/EXP-0716-div-research-2/EXP-0716.md) |

### ANIM-209

Census `evidence/nav/p1/q13-disp84.txt` (every instruction of one linear decode of `.text` with a base register and
displacement `0x84`; 190 stores).

- Byte stores at `+0x84`: 20. Immediate 6: `L17128` and `L17129`, both in `R0509`, the old-stage-0 and old-stage-1
  branches of `HERO-191`. Other immediates: 0, 1, 3, 5, 7 and 8.
- Register stores: `L02485` (base constructor `R1652`), `L02486` (copy constructor `R2159`), `L02487` (SAV
  loader `R0099`) and `L02488` (footprint placement `R0050`).
- `HERO-191` gives the LOAD path: the drawable is built by the creation arm and passes the life-state switch with old
  stage 0; a stage 2 to 4 entry goes to `L02767`, which stores no `+0x84`. With no other immediate-6 writer, the loaded
  corpse keeps the action of its constructor and its class derives from its slots, while a body that died in the session
  keeps action 6 and class 1 or 24.

Unless one of those four register stores writes 6 on the load path, a hero loaded dead at stage 2 to 4 keeps his
constructor's action, and his class derives from his slots rather than the 1 or 24 kept in play (conclusion Medium).

**Confidence.** High for the census. Medium for the conclusion: the four register stores were not traced (the loader's
`L02487` writes an object `HERO-191` reads as a projectile record), and a dword or word store overlapping `+0x84` was
not classified.

**Unknown.** Settle with the original: kill a party hero holding a weapon, wait past stage 2, SAVE, LOAD, and compare
the body's drawn class before and after.

**Amends.** None. **Extends.** `HERO-191`, `HERO-190`.

**Amended.** The four register stores and the overlapping stores are traced in `UNIT-451`: none writes 6 to a loaded hero's drawable.

## First projected actor of a session entry; message-line wrap and paint order (EXP-0721)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-259 | ROM1 server sends a participant its primary hero `Player+0x34` first: `R0823` sends (hero, Player, -1) at creation, entry `R0131` at `L03739` and first again in `L03114`, before the world list; as client's first drawable: Medium. | High / Medium | ● active (amended) | [EXP-0721](../experiments/EXP-0721-rom1-ai-3/EXP-0721.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| ANIM-260 | ROM1 message post `R0588` wraps via `R0726`; each fit test of `R0727` compares the measure with W = right - left strictly, a word wider than W stays whole; by MENU-238, MENU-241 (not re-read) lines paint before map view children. | High / Medium | ● active | [EXP-0721](../experiments/EXP-0721-rom1-ai-3/EXP-0721.md) |

### ANIM-259

Windows `evidence/nav/r1-rom1/q1-win-R0131-0.txt`, `evidence/nav/r2-rom1/q1-win-L22465.txt`,
`q1-win-L22466.txt`, `evidence/nav/r1-rom1/q1-win-L03114.txt`; rel32 censuses `q1-callers-R0059.txt` (51 sites)
and `evidence/nav/r2-rom1/q1-callers-hero.txt`.

- Creation. On its construction arm `R0823` sets the hero's Position to cell (8, 8) through `R0289` when the grid
  `[L04624]` exists (`L22467`..`L18405`), stores the hero at `Player+0x34` (`L07350`) and calls
  `R0059(hero, Player, -1)` on `L00522` (`L03848`). Its callers are `L03847` and `L03851` in the request
  dispatcher `R0061` and `L03850` in `R0132`.
- Mission entry `R0131` (one caller, `L06672`): the join walk `R0065` (`L06675`), the 0x96 player records
  `R0081` (`L07241`) and the 0xb9 diplomacy row `R0127` (`L22468`); then, with `Player+0x34` nonzero, record
  0xab with the hero's cell x at `+0xa` and y at `+0xe` (`L06681`), `R0059(Player+0x34, Player, -1)` (`L03739`)
  and `L03114(Player)` (`L03115`).
- `L03114` projects `Player+0x34` first (`L03740`), then each element of `[L00240]+4` head to tail
  (`L03789`), then each dead-list actor of stage below 5 (`L03791`).
- No rel32 site of `R0059` lies in the type-6 spawner `R0151`, the join walk `R0065`, the placement
  `R1145` or the occupy `R0050`, so the map's own actors first reach the participant in the world-list loop.

**Confidence.** High for the order of projections in the routines read and for the census. Medium that the hero is
the first drawable on an empty client map: the client arm `L02530` drops a message by owner and class tests
(`SAV-1118`), and the client map load from tag 6 (`SAV-1644`) was not placed against the creation send.

**Extends.** `SAV-1118`, `ANIM-126`.

**Amended.** EXP-0810. The first drawable of a new game is the participant's own primary hero. The create arm `R0823` calls `R0059` with (hero, Player, -1) at `L03848`; the recipient argument is the Player who joins. The client loop `R0821` waits until `view+0x3f54` is not 0 (`L27899`) before it sends entry. The store `L03713` runs only when the map holds one drawable. After a clear (`R1301`) entry sends the hero first again (`R0131`, `L03114`). High for the chain, Medium in play.

### ANIM-260

Windows `evidence/nav/r1-rom1/q6-win-R0588.txt`, `q6-win-R0727.txt` (200 of the wrapper's instructions).

- `R0588` sets `+0x5c` = 1, selects the font object `[L03615]`, or `[L02677]` when field `+0x6bc` of the
  object the thread's `vt+0x7c` returns is 3, and passes the rectangle `this+0x4c` to `R0726` (`L22469`).
- `R0727` compares the measure `R0766` with `ebp` = W at `L21641` (`jl`), `L21643` (`jl`), `L21645`
  (`jge`), `L21647` (`jge`) and `L21649` (`jle`); W is the rectangle's right minus left (`TEXT-179`). Replayed on
  original instructions, a piece as wide as W does not fit, and a single word wider than W is kept whole on its own
  line without a glyph split (`DIALOGUE-060`).
- Paint. The map view frame routine draws the message lines after the damage numerals and before the F12 box and its
  child walk (`MENU-238`, `MENU-241`); lines start at (8, 8), 17 px apart (`MISSION-MSGLINE-056`).

**Confidence.** High for the post's call, the compare sites and the replayed fitting. Medium for the paint order,
cited from `MENU-238` and `MENU-241` (High / Medium) and not re-read here.

**Unknown.** Settle with the original: post a line holding one word wider than the map view and a line of exactly W
pixels; capture the frame and count the lines.

**Extends.** `TEXT-179`, `MISSION-MSGLINE-057`.

## Hero speaker backdrop, message-line tick, Teleport pair order and the bolt's first and last tick (EXP-0723)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-279 | A speaker ROM1 synthesises for `npc25` gets drawable flags 0x49, so the figure painter draws the male hero backdrop `[L04550]` behind it; mission 70 events 1, 2 and 5 name `npc25`. | High / Medium | ● active | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |
| ANIM-280 | ROM1 message lines expire on message 0x401, sent once per sub-tick of 1000/R ms (62 ms at the default speed) in `R0454`, once per queue pass in the network client, and not by the phase-3 loop `R0455`, taken only with a server object. | High / Medium | ● active | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |
| ANIM-281 | ROM1 reads the Teleport pair in store order, bucket `(id >> 4) mod 17` with the newest entry first: the destination object before the source, except when the source id ends in 0xF and the next id falls in a higher bucket. | High / Medium | ● active (amended) | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |
| ANIM-282 | A ROM1 bolt gets its first driver call in the map tick of its release and is first drawn by the next 0x402 (Medium); with 13 segments, calls 1 to 13 build its path and call 14, 13 ticks after the release, removes it. | High / Medium | ● active (amended) | [EXP-0723](../experiments/EXP-0723-rom1-ai-5/EXP-0723.md) |

### ANIM-279

Windows `evidence/nav/r2-rom1/q2-synth.txt`, `q2-compose.txt`; tables `evidence/data/tags-ru.tsv`, `tags-en.tsv`.

- Record. `npc25` in `npc.reg` carries `Flags` `Hero,Face,!Female,!Mage` and `Face` 1 in both installs
  (`evidence/data/npc25.csv`, from `tools/npcfields`).
- Flags. The synthesiser starts `+0x18c` at 0x48 (`DLG-SYNTH-042`) and ORs 1 for `Hero` (`L22513`), 0x10 for `Human`,
  4 for `Female` and 2 for `Mage`. `!Female` and `!Mage` have no arm. The result is 0x49.
- Painter. `L22514`..`L04555` draws a backdrop when bit 0 is set and bit 1 clear: `[L04552]` with bit 2 set, else
  `[L04550]`. For 0x49 it draws `[L04550]` through slot `+0x18`; `HERO-FIGURE-144` names the file `backm.256`.
- The painter tests no flag for a synthesised drawable, so a live Brian and a synthesised one take the same arm.
- Mission 70. `text/battle/m70/event01.txt`, `event02.txt` and `event05.txt` hold a part of `npc25` in both installs.

**Confidence.** High for the flags and the painter's branch. Medium that the synthesiser runs in the mission-70 opening
without Brian: a live male fighter hero with face 1 would answer first (`DLG-SPEAKER-023`), and no run was made.

**Unknown.** Run: start mission 70 from a save whose party lacks Brian, open event 1, break on `R0743` and capture
the speaker window.

**Extends.** `DLG-SYNTH-042`, `DLG-SPEAKER-022`, `HERO-FIGURE-144`.

### ANIM-280

Windows `evidence/nav/r1-rom1/q5-loop-a.txt`..`q5-loop-d.txt`, `q5-keys.txt`, `q5-rate.txt`, `r2-rom1/q5-idle.txt`,
`q5-mapkeys.txt`; tables `r7-rom1/q5-key-arms.txt` (`L00672`), `q5-key-bytes.txt` (`L00671`); census
`r1-rom1/q5-keys-callers.txt`.

- The expiry `R1281` has one direct caller, the map view's 0x401 arm (`L06534`). It adds elapsed `timeGetTime`
  milliseconds (`MISSION-MSGLINE-057`), so the 0x401 rate sets the granularity, not the lifetime.
- Loop choice (`R0560`). `+0x6bc` = 3 with a server object: `R0455`. Else, with `+0x3dc` bit 0 set: `+0x6b8` zero
  gives `R0640`; nonzero gives `R0260` when `+0x40c` is set, else `R0454`. With `+0x6b8` nonzero, `+0x6bc` = 2
  and `+0x3dc & 0x4008` nonzero no loop runs (`L03332`..`L03334`).
- `R0454` sends 0x401 once per sub-tick, when `(phase + 1) * [+0x3f0] + [+0x3ec]` has passed, and catches up in a
  loop. `+0x3f0` = 1000/R: 125, 100, 83, 71, 62, 50, 41, 35, 31 ms for speed index 0..8. Index 4, 62 ms, is the default
  (`SESS-CLOCK-005`).
- `R0260` (`+0x40c` set) sends one per idle call with no clock.
- `R0640` (network client) sends one per pass of the receive queue (`L20506`..`L22515`) and none while the queue
  is empty. The peer's packets pace it.
- `R0455` (phase 3 with a server object) runs the simulation step and sends no 0x401 and no client dispatch.
- Forwarded keys. The frame's key handler `R0231` forwards these keys to the root control `[+0xcc]` as message 0x100
  with no phase test: A..Z (`L06273`..`L06274`), and through the byte table `L00671` Backspace, Tab, Enter, Space,
  Page Up and Down, End, Home, the arrows, Insert, Delete, 0..9, F5..F8, F12 and 0xC0 (`L03620`). Numpad digits are
  forwarded as 0..9 (`L22516`).
- Speed keys. Numpad plus and minus change the speed index only when `+0x6bc` is 2 and `+0x3dc` is 1. With the Ctrl latch
  `[L00627]` set they set or clear `+0x40c` with no such test (`L06262`..`L22247`, `L06263`..`L22517`;
  `AI-KEY-125`).
- The map view's handler `R0819` tests `+0x3dc` = 1, not the phase. Which keys arrive there in phase 3 is not shown.

**Confidence.** High for the loops, the interval and the frame handler's tests. Medium for the keys in phase 3 and in a
networked session: which controls the root holds there was not read, so arrival at `R0819` is not shown.

**Unknown.** Run: host a network game and join it from a second copy; on each, break on `R1281` and `R0819`, post
a chat line and press a letter and an arrow key; read `+0x6bc`, `+0x6b8` and the time between the hits.

**Extends.** `MISSION-MSGLINE-057`, `SESS-CLOCK-005`, `ANIM-113`, `AI-KEY-125`.

### ANIM-281

Windows `evidence/nav/r1-rom1/q7-producer.txt`, `q7-geomloop.txt`, `r2-rom1/q7-nextiter.txt`, `r3-rom1/q7-drawloop.txt`,
`q7-ctor.txt`.

- Ids. The producer `R0620` gives the first (source) object the id at client view `+0xa0c` and advances it
  (`L22518`..`L13465`); the second (destination) takes the next id.
- Store. Both go to the head of bucket `(id >> 4) mod count` of the store at `+0x9d4` (`L22519`..`L22520`, and
  `L22521`..`L22522` for the second). The constructor sets the count to 17 (`L22523`).
- Readers. The geometry pass (`L22524`..`L22525`, then `R0614`) and the draw loop (`L22526`..`L22527`, slot
  `+0x28`) walk the buckets upward and each chain from its head.
- Order. Same bucket: destination, then source. Source id with low nibble 0xF: the destination falls in the next bucket
  and the source is read first, unless the source bucket is 16; then the destination is in bucket 0 and is read first.
- Points. Both objects get their first driver call in the 0x401 that creates them (`SAV-1255`), whose tail copies
  `+0x08`/`+0x0c` to `+0x28`/`+0x2c`. A frame drawn after that step reads each object's own point.

**Confidence.** High for the ids, the insertion and the two walks. Medium for the first displayed frame, which composes
`ANIM-113` and `SAV-1255`; no frame of the original was captured.

**Unknown.** Run: cast Teleport, break on `L02994` and log the record id and `+0x28`/`+0x2c` per hit in the first
frame, for a source id ending in 0xF and for another.

**Extends.** `MAGIC-TELEPORT-358`, `ANIM-TELEPORT-167`, `SAV-1255`.

**Amended.** `ANIM-324` observes two arms of the order; the exception for bucket 16 was not reached.

### ANIM-282

Windows `evidence/nav/r1-rom1/q8-castarm.txt`, `q8-driver-head.txt`, `q8-driver-tail.txt`, `q8-emit.txt`,
`q7-producer.txt`, `r2-rom1/q8-sweep.txt`, `q8-remove.txt`.

- Release. The unit driver `R0548` calls slot `+0x5c` when action phase `+0x94` equals class word `+0xfc`
  (`L05370`..`L02723`). The producer inserts the record with segment count `+0xa0` = 13 for the bolt pictures
  (`L05582`).
- Same tick. In one 0x401 the unit sweep comes before the record sweep (`ANIM-113`). The record sweep calls slot `+0x3c`
  of every record, the new one included (`L02474`). So the first driver call is at tick 0 after the release.
- Per call. `R0558` returns 0 when `+0xa0` is 0 (`L02817`..`L02818`); else, at action 1, it calls the
  emitter slot `+0x50` (`L05519`, `MAGIC-BOLTGATE-069`), decrements `+0xa0` (`L05583`) and returns 1. The path is rebuilt on calls 1..13; drawing is in
  message 0x402.
- Removal. A 0 return puts the id on a local list (`L22528`..`L22529`); the same 0x401 deletes the record through
  slot `+4` after the sweep (`L13423`). That is call 14, at tick 13.
- Frames. The draw loop runs in message 0x402. The figure shows from the first 0x402 after tick 0 to the last one before
  tick 13. When the pacer catches up, several ticks can pass between two frames.

**Confidence.** High for the tick of the first call, the 13 emitting calls and the removal call. Medium for the frame
bounds, which use the 0x401 and 0x402 order of the pacer loops and no captured frame.

**Unknown.** Run: cast Lightning, break on `L02723`, `L05519`, `L02994` and `L13423` for the record, and log the
sub-tick counter per hit.

**Extends.** `ANIM-113`, `ANIM-150`, `MAGIC-BOLTGATE-069`, `MAGIC-BOLTSTILL-072`.

**Amended.** `ANIM-325` confirms the counts and the removal tick.

## Structure drawables at the map-wide visibility clear (EXP-0724)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-289 | ROM1's map-wide clear `R0374` calls slot `+0x48` on every drawable of view `+0x9b8`, structures included, with no filter; the body `L02578` stamps when the owner row's bit 3 is set and sight `+0x102` is nonzero. | High / Medium | ● active | [EXP-0724](../experiments/EXP-0724-rom1-ai-6/EXP-0724.md) |

### ANIM-289

Windows `evidence/nav/r1-rom1/q1-win-R0374.txt`, `q1-win-R0334.txt`, `q1-win-L02578.txt`,
`evidence/nav/r4-rom1/q1-win-L16312.txt`, `evidence/nav/r5-rom1/q1-win-L22598.txt`,
`evidence/nav/r6-rom1/q1-win-R1402.txt`; census
`evidence/nav/r1-rom1/q1-callers-R0374.txt`.

- When. The clear has one rel32 site, `L01627`. Its caller runs it when the dword `[L01661]` is 0 and the view
  counter `+0xa70`, incremented on that call, has its low five bits 0 (`L02576..L10589`): every 32nd call.
- Loop. After clearing bit `0x4000` of every tile word the routine walks the whole map `+0x9b8` when its count
  `+0x9c4` is nonzero, and calls slot `+0x48` of each member (`L10956..L01658`). No class, owner, sight or
  position test stands in the loop.
- Membership. The building arm inserts each structure drawable in that map (`L16312..L22599`) and stores its sight
  word (`L16296`) and owner `+0x14` (`L10636`). The structure vtables hold `L02578` in slot `+0x48`
  (`TERR-FOG-276`; dwords `L22600`, `L22601` among seven).
- Guards in the body. Bit 3 of the row word `[[view+0x9b4]+0x38]`, indexed by `[drawable+0x14]+4`
  (`L22602..L22603`), and the sight word `+0x102` nonzero (`L10542..L22604`). The centring and moved-cell
  tests of slot `+0x44` (`L14409`) are absent. An admitted call ORs `0xc0` into the high byte of the four tile words
  around each positive cell of the 41 by 41 grid and stores the position in `+0xc0` and `+0xc4`.
- For a unit, slot `+0x48` is the wrapper `R0554` (`TERR-FOG-235`), which returns for a decay byte `+0x15a` of 3 or
  more before the body. The two guards alone hold for structures, not for every member.

So a structure with nonzero sight, owned by a player whose row has bit 3, is stamped again at each clear.

**Confidence.** High for the loop, the guards and the clear's period. Medium for the meaning of bit 3 as shared
vision, and for "every structure": the removal of a drawable from the map was not read.

**Extends.** `TERR-FOG-086`, `TERR-FOG-235`.

**Amends.** `TERR-FOG-276`: its Medium on the restamp of a structure at a clear becomes High for the visit and the
guards.

## Registration anchor during a walking step (EXP-0720)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-249 | Selectors 2, 3 and 4 of `R0613` anchor at column ((TileSize << 7) + `+0x28` - 0x80) sar 8 - view `+0x5c`, row likewise from `+0x2c`, `+0x60`; with `+0x28/+0x2c` the corner at sub-cell 0x80 (Medium) that is the footprint-centre cell. | High / Medium | ✔ promoted | [EXP-0720](../experiments/EXP-0720-draw-cell-mid-step/EXP-0720.md) |
| ANIM-250 | In a cell step the CUnit driver copies the stepped position into `+0x28/+0x2c` each tick; from sub-cell 0x80 with `+0x28` the corner, a TileSize 1/3 anchor moves at offset 128 (+) or 129 (-), TileSize 2 on the last (+) or first (-) tick. | High / Medium | ✔ promoted | [EXP-0720](../experiments/EXP-0720-draw-cell-mid-step/EXP-0720.md) |
| ANIM-251 | Each paint `R0379` clears the five planes and re-registers every drawable of view `+0x9b8` from `+0x28/+0x2c` before any cell sweep; the timer step sends 0x401 before 0x402 to `+0xcc` slot `+0x48` (delivery Medium). | High / Medium | ✔ promoted | [EXP-0720](../experiments/EXP-0720-draw-cell-mid-step/EXP-0720.md) |

### ANIM-249

- After the selector switch, `R0613` calls slot `+0x20`, computes `shl eax, 7`, `lea ebx, [eax + ecx - 0x80]`
  with `ecx = +0x28`, `sar ebx, 8`, subtracts view `+0x5c` (`L22441..L22442`); the row repeats it with slot
  `+0x24`, `+0x2c` and view `+0x60` (`L22443..L22444`). Bounds and index are those of `ANIM-REGISTER-083`.
- CUnit and CAirUnit slots `+0x20/+0x24` are `R0586/L10957`, both the class record's `+0xd0`, TileSize
  (`TERR-FOG-273`).
- For a position whose cell is the footprint's top-left cell and whose sub-cell is 0x80, adding
  `(TileSize - 1) * 128` gives the footprint centre, and `sar 8` floors it. Under that reading the anchor is the
  corner cell for TileSize 1; for TileSize 2 the centre lies on the grid line and the anchor is corner + 1 on both
  axes, the lower-right cell of the block; for TileSize 3 it is the middle cell, corner + 1.

**Confidence.** High for the arithmetic: the listing is complete, `sar` (not a signed divide) fixes rounding toward
minus infinity, and the `- 0x80` with `shl 7` excludes a pixel anchor and, given the corner reading, a corner anchor
for TileSize >= 2. Medium for the corner-cell reading of `+0x28` and so for the footprint-centre consequence; it rests
on the position path of `ANIM-250`.

**Extends.** `ANIM-REGISTER-083`.

### ANIM-250

- Step arm 0x6b (`L02516..L22445`): `+0xa0` = N (message `+0xd`), action 1, facing `+0x85`, remaining
  `+0x88/+0x8c` = tables `L02525/L02526` << 8. Facings 0, 2, .., 14 give (0,-1), (1,-1), (1,0), (1,1), (0,1),
  (-1,1), (-1,0), (-1,-1), so each moving axis gets 256 or -256. The arm writes no position.
- Driver `R0548` move arm: share = remaining `idiv` ticks left, remaining -= share, `+8/+0xc` += share
  (`L02706..L02494`); when `+0x20 >= 0` it stores the new `+8/+0xc` at `+0x28/+0x2c` (`L22446`, `L22447`).
  The tail decrements `+0xa0` (`L02481`). With no action (`+0xa0 = 0`) it copies `+8/+0xc` to `+0x28/+0x2c`
  (`L22448..L22449`). The last tick takes the whole remainder, so a step ends exactly 256 away.
- The truncated shares carry remainders to later ticks: N = 6 gives offsets 42, 84, 127, 170, 213, 256.
- Start: the state sync's bit 0x20 carries Position as `cell << 8 | sub` per axis (`L22450..L22451`,
  `R0165`, `R0166`), stored raw at `+8/+0xc` and copied to `+0x28/+0x2c` (`ANIM-TELEPORT-171`); 0x6b is sent
  only when both sub-cells read 0x80 (`ANIM-MSG-005`).
- `evidence/derived/summary.tsv` applies these rules for N 1..64, TileSize 1..3 and eight facings. TileSize 1 and 3:
  the column or row moves on the first tick with offset >= 128 moving + and >= 129 moving -. Both ticks are equal
  except for N in {2, 4, 8, 16, 31..34, 58..64}; N = 16 moves at tick 8 (+) and 9 (-). On a diagonal both axes share
  one offset; for those N a (+x,-y) or (-x,+y) step spends one tick with the anchor on the side cell (x moved, y not,
  or the reverse). TileSize 2 (IDs 26, 27, 66, 68, 72, `TERR-FOG-273`): + on tick N, - on tick 1, for every N.
- With `ANIM-251` and `ANIM-WALKORDER-088`: a walking hero changes its place in the selector 2 cell order against a
  standing unit at these ticks; the standing unit's anchor is its footprint-centre cell (`ANIM-249`).

**Confidence.** High for the per-tick copy and the share arithmetic (complete arm listings), and for the tabulated
anchor ticks as pure arithmetic on stated inputs. Medium for the in-game start at sub-cell 0x80 with `+0x28` the
footprint corner (needs the previous step to have ended, and the sync decode is cited) and for the place in the cell
order (pixel overlap is not read).

**Unknown.** N per unit and speed (mover `+0xaa`, not read here); a 0x6b arriving while `+0xa0` is nonzero replaces
the remainder; which drawables have `+0x20 < 0`: those arms add a facing-dependent offset to `+0x28`, and such
drawables are outside the headline.

**Extends.** `ANIM-PHASE-003`, `ANIM-REGISTER-083`, `MOVE-195`.

### ANIM-251

- `R0379` returns unless thread `+0x3dc` = 1 (`L16516..L22452`). Otherwise it calls `R1657` once
  (`L13409`). No jump before that call passes it except the exit to `L22453`, and no later jump returns before
  it; the cell sweeps of `ANIM-WALKORDER-088` (`L22454..L02996`) follow it in the same body, which ends at
  `L01621`.
- `R1657` memsets view `+0x8c, +0x90, +0x94, +0x98, +0x9c` (`+0x6c` bytes each, `L22455..L22456`), then walks
  every entry of the map at view `+0x9b8` and calls `R0614`, slot `+0x38` (registration) and slot `+0x40`
  (`L16517..L13407`).
- `R0379` is called by case 1 (message 0x402) of the view handler `R0333` (`L20558`; tables `L01231`,
  `L01230`) and by `L13751`, slot `+0x2c` of `L03067`, which first sets `+0x74` = 1. Case 0 (0x401) is the
  driver pass `R0334` (`ANIM-113`).
- Timer step `R0260` sends 0x401 to `+0xcc` slot `+0x48` (`L03064`) and later, when `+0xbc` is nonzero, 0x402 to
  the same slot (`L21684`), with no position write between.

On the timer path a painted frame anchors each drawable from the cache its driver wrote in the same timer step; the
`L13751` entry paints from the cache of the last driver pass, and when `+0xbc` is zero the timer step paints
nothing. No entry written before a paint is read by that paint.

**Confidence.** High for the paint body, the rebuild and the callers (complete listings, raw call and dword scans).
Medium for the delivery of 0x402 through `+0xcc` slot `+0x48` to `R0333` (as for 0x401 in `ANIM-113`) and for
other timer entries.

**Unknown.** The write order of two drawables that share an anchor cell (the map walk order); whether `R0390`
consumes 0x402 first; readers of the planes outside the paint were not searched.

**Extends.** `ANIM-REGISTER-083`, `ANIM-113`.

## Bar colour format, fire loop and shared light vertices (EXP-0746)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-447 | Unit and structure bars pack their colours with the primary surface's own channel masks, read at mode set by `R1242`; no option or constant selects 565 or 555. Which masks a machine reports is Unknown. | High / Unknown | ● active | [EXP-0746](../experiments/EXP-0746-rom1-client-8/) |
| ANIM-448 | The fire loop starts only inside a scan of the ambient owner `R0484`; no other direct request starts it (Medium). Origin movement, a passed deadline or message `0x484` opens the next scan. | High / Medium | ● active | [EXP-0746](../experiments/EXP-0746-rom1-client-8/) |
| ANIM-449 | On a shared vertex the structure visited last keeps its light: the higher bucket `(id >> 4) mod 17` (17: Medium), in one bucket the older insertion. Structure art takes the `+0xb0` byte of each footprint cell, the top row's also above it. | High / Medium / Unknown | ● active | [EXP-0746](../experiments/EXP-0746-rom1-client-8/) |

### ANIM-447

Listings `evidence/nav/r1-rom1/q1-*.txt`, `evidence/nav/r5-rom1/q1-*.txt`.

- The unit painter `R1106`, the structure painter `L23712` and their helper `R1824` pack a channel with the shift
  bytes `L10234`, `L10236`, `L06471` and the width bytes `L06281`, `L10235`, `L06282`. Halving uses the word
  `L07813`.
- `R1242` holds the one store of each of the six bytes. It asks the surface `[L01451]` for its pixel format
  (slot `+0x54`, structure size `0x20`), copies the red, green and blue mask words to `L23363`, `L23364` and
  `L23365`, and derives shift and width from the lowest and highest set bit (`R2333`, `R2334`).
- `R0788` builds the halving word from the same shifts and widths (`L10586`): 0x7bef for 5-6-5 masks, 0x3def for
  5-5-5 masks.
- The callers of `R1242` are the set-up routine `R1691`, two sites of the mode routine `R1692` and `L23713`.
  The mode asks for 16 bits a pixel; neither the request nor the routine names a mask.
- Start-up calls the mode routine at `L23360` unless the switch `-window` is given (`L23361..L23362`). The set-up
  itself asks for a mode only when `R1242` returned 0, that is when the current red mask is 0 in its low 16 bits
  (`L23714..L23359`). So under `-window` a nonzero red mask there leaves the desktop's mode and its masks
  (`SPR256-144`).
- So the format follows the display. Both 5-6-5 and 5-5-5 pass, and a bar has the format of every draw that packs with
  these bytes.

**Confidence.** High for the source of the format: the store census of the seven operands leaves no option and no constant.
The census covers absolute operands, not computed pointers.

**Unknown.** The masks on a given machine. Run: EN original, any mission; read the words `L23363`, `L23364` and
`L23365`. `f800/07e0/001f` is 5-6-5 and `7c00/03e0/001f` is 5-5-5.

**Amends.** `TERR-224` (its Unknown on the native format). **Extends.** `TERR-225`.

### ANIM-448

Listings `evidence/nav/r2-rom1/q5-*.txt`, `evidence/nav/r5-rom1/q5-*.txt`.

- The fire sample is slot `0x5a` of the table `[L01636]`, the river sample slot `0x32` (`L23715..L23716`). In the
  `sfx.reg` of both installs entry 90 is `magic\firewall` and entry 50 is `ambient\river`.
- The one start is `L13040`: `R0386` with repeat 1 and priority `0xdc`. It needs no playing channel for the sample
  (`L23717`) and a nonzero count of fire cells from this scan (`L23718`).
- The start lies behind the gate `L23719..L23720`. The owner runs in every frame of a map session (`L20544`), but a
  frame whose view origin equals the cached one and whose deadline has not passed leaves before the count.
- Message `0x484` (`L01240..L20545`) sets the cached origin to -1 and calls the owner, so it forces a scan. The
  effects slider of Sound Options posts it (`MENU-149`).
- The deadline `+0x3f74` has two stores: 0 when the view is built (`L23721`), and the clock plus 10000 or more after a
  request for a bird or crow (`L20556`). A scan that counts none of them leaves it (`L23722`).
- `L23723` is not a start: it resets the cached origin, stops both buffers and rewinds them. `L23724` is its one
  caller.
- No other direct request starts it (Medium). Of the seven requests with repeat 1 (`VIDEO-SFX-085`) only this one names slot `0x5a`. The
  class sounds in the `units.reg` of both installs do not name entry 90.
- Consequence: while a deadline set by a bird or crow request is pending and the view stands still, a new fire is silent
  until the deadline passes. Once it has passed and no bird or crow is counted, it is not set again (`VIDEO-SFX-091`), so
  every painted frame scans and a new fire starts at the next one. A loop whose buffer has stopped is requested again only
  by a scan.

**Confidence.** High for the gate, the start, the stop and the two deadline stores by displacement. Medium for the absence of any other start: it rests on the
finite direct-call population of `VIDEO-SFX-085`, not on computed calls.

**Extends.** `VIDEO-SFX-091`.

### ANIM-449

Listings `evidence/nav/r1-rom1/q7-*.txt`, `evidence/nav/r5-rom1/q7-cell-byte.txt`.

- The rebuild walks the map at view `+0x9b8` (`L17338..L17339`): buckets in ascending order, each chain from its head.
  For each object it calls `R0614` and the slots `+0x38` and `+0x40`; the light stamp is reached there (`TERR-LIGHT-286`).
- The bucket is the low 16 bits of the runtime id, shifted right by 4, modulo the table size, set to 17
  by the constructor (`L05558`, `L23725`).
  A new structure becomes the head of its chain (`L23726..L16313`).
- A stamp is a plain byte store (`TERR-LIGHT-288`). Of two lit structures that share a vertex, the one visited last wins.
  That is the higher bucket. In one bucket it is the older insertion. Brightness, class, distance and draw order do not
  enter.
- The structure painter `R1794` receives the `+0xb0` byte of the cell being painted (loaded at `L23727..L23728`,
  passed at `L10628` and `L02987`) and draws
  one tile column. Below the top footprint row a cell draws one image tile.
- The cell in the top footprint row also draws every image tile above the footprint (`L10621..L10622`) with its own
  level. So the high part of a tower takes the level of the top footprint row, column by column, not of the map cells
  behind it.
- The smoothing overlay takes the same level (`L08045`).

**Confidence.** High for the walk order, the head insertion, the plain store and the level argument. Medium that the bucket
count stays 17 (`DLG-ORDER-085`).

**Unknown.** How ids and insertion order in a shipped map follow from the map file: the sender of the structure messages was
not read. Native pixels of two overlapping lights. Run: EN original, a map with a Campfire beside a Tower, Dynamic
lighting on; record both runtime ids and the shared `+0xa8` byte over one Tower period.

**Amends.** `TERR-LIGHT-288` (its Unknown on the order of two structures). **Extends.** `DLG-ORDER-085`.

## A movie fade of zero length and a blit past mapped memory (EXP-0742)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-411 | A movie fade with equal start and end frames makes all 768 palette bytes 0 until another fade record starts, if the FPU masks its exceptions (Medium). A blit past mapped memory faults; that the process then ends is Medium. | High / Medium | ● active | [EXP-0742](../experiments/EXP-0742-rom1-client-6/) |

### ANIM-411

Listings `evidence/nav/r2-rom1/q8-*.txt` and `evidence/nav/r4-rom1/q8-filter.txt`; for the decoder,
`experiments/EXP-0447-cutscene-presentation/evidence/static/dll-presentation.txt`, range `D00074..D00075`.

- Arm. `R2092` stores the start factor in `+0x33c`, the step (end factor - start factor) / (end frame - start frame) in
  `+0x340`, and the frame difference in `+0x344`. At equal frames the divisor is 0. The step is plus or minus infinity,
  or not-a-number when both factors are equal.
- Apply. `R2094` adds the step to the factor and stores the 32-bit sum. Each palette byte times the factor goes
  through `R0279`, and the low byte of the result is kept (`L22903`).
- `R0279` stores a 64-bit integer. Infinity and not-a-number give the integer `0x8000000000000000`, whose low byte is
  0. A palette byte of 0 times infinity is not-a-number and gives 0 as well. So all 768 bytes are 0 from the arming
  frame.
- End. The count goes from 0 to -1 and is tested for 0 after the step, so the fade does not end by itself. A later fade
  record sets all fields again; otherwise the picture stays black to the end of the movie.
- FPU state. The start-up call `L03714` changes the precision bits only (value 0x10000, mask 0x30000), so the exception
  masks keep the process default, which is masked. That default was not read from the program.
- Blitter. `_SmackBlit@44` of `SMACKW32.DLL` (`D00074`..`D00075`) tests the width, the height and the mode, adds
  row times pitch and column to the base and calls an inner copier. It checks no address and holds no handler.
- So a source past the end of mapped memory raises an access violation inside the copier. The player's chain in the
  program has no try block (`VIDEO-083`), and the process filter `L22304` handles only the C++ throw code (`AI-1403`).
  The frames above the player's callers were not read, so that the process ends, with the screen surface locked, is
  Medium.

**Confidence.** High for the arithmetic, the kept low byte and the missing checks. Medium for the black palette, which needs the
FPU's masked state, and for the end of the process: neither was run, and the 16-bit inner copiers were not read.

**Unknown.** Both outcomes on a running original. Run: a copy of the EN install with one movie sidecar whose first fade
has equal `start` and `end`; play that movie from the cutscene list and note the picture after that frame.

**Amends.** `VIDEO-083`, `VIDEO-084`.

## Sample service refusals, a shot's geometry before its first draw, attack messages against a run, spell sound order (EXP-0726)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-311 | None of the five indirect calls `VIDEO-067` leaves open is read as a unit voice slot (Medium); a ROM1 sample request with no free buffer is dropped, one with no free channel displaces a lower priority or is dropped; nothing queues. | High / Medium | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |
| ANIM-312 | A ROM1 unit shot and a spell's first record start with raw equal to cached position; the same 0x401 makes the first driver call, before the next 0x402 draws (Medium): pictures 10 and 12 have moved a step, 34, 36 and 60 have not. | High / Medium | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |
| ANIM-313 | One ROM1 attack posts its attack message or the admission's 0x86, not both (Medium); a 0x72 or even 0x86 that meets drawable `+0xa0` nonzero is dropped; a weapon change leaves `+0xa0`; a fighter's weapon spell sends no admission. | High / Medium | ● active (amended) | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md), [EXP-0814](../experiments/EXP-0814-rom1-runs-7/EXP-0814.md) |
| ANIM-314 | In the ROM1 client arms of 0x86 (odd picture), 0x8b and 0x8c the transient object is built and inserted before the one sound request of the message; the request is skipped for picture 0x33 and for a null sample. | High | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |

### ANIM-311

Windows `evidence/nav/r1/q1-site-*.txt`, `q1-buffer.txt`, `q1-channel.txt`, `q1-steal.txt`; table `q1-vt-L06386.txt`.

- `L12855` calls slot `+0x78` of the receiver of `L22605`. The vtable `L06386` holds `L22605` at `+0x48` and
  `L06385` at `+0x78`: the call stays inside one page object.
- `L12856` (in `L22606`) calls slot `+0x70` of the thread object. `L12857` (in `L22607`) calls slot `+0x70` of the
  application object. `L12858` (in `L22608`) calls slot `+0x74` of its own receiver. `L12859` (in `L22609`) calls
  slot `+0x70` of the object at `[receiver+0x68]`. These four lie in the framework library's address band.
- Buffer. `R0386` returns when the device word `[L02703]` is 0, when the sample fails to load or when its buffer array
  is null. It clamps the volume at -10000 and takes the first of `[L12224]` buffers whose status bit 0 is clear
  (`L22610`); when all play, it returns (`L22611`).
- Channel. `R2047` returns the first free or finished channel. Otherwise it picks the channel with the lowest priority
  strictly below the request's, stops it through `R2046` and returns it. With none lower it returns 0 and `R0386`
  returns (`L22612`). No branch stores a refused request.

**Confidence.** High for the service's branches and for the receiver of `L12855`. Medium for the other four receivers:
they are named from the shape of the calling routine, not from a constructor.

**Unknown.** The class names of the four library receivers. Run: break on the four sites from start to exit and read the
receiver's vtable.

**Extends.** `VIDEO-067`, `TOWN-504`.

### ANIM-312

Windows `evidence/nav/r1/q2-*.txt`, `r5/q2-*.txt`; the picture switches `r5/q2-driver-bytes.txt`, `q2-driver-arms.txt`,
`q2-segment-bytes.txt`, `q2-segment-arms.txt`.

- Unit shot. `L02716` calls `R0603` when action 7 reaches phase `+0x94` equal to the class word `+0xfc`. The origin is
  the shooter's raw `+0x08`/`+0x0c` plus the shoot offset. The record gets the same pair as raw and cached position
  (`L16472`, `L16473`); `L16527` runs the geometry routine `R0614` once.
- Actor spell. `R0620` (called at `L02722` or `L02723`) takes the origin from the caster's derived centre
  `+0x58`/`+0x5c` plus the class shoot offset, or the Selection fallback (`MAGIC-261`), stores raw and cached equal (`L16483`, `L16484`) and takes the aim from the target's
  `+0x58`/`+0x5c`.
- Same 0x401. The record sweep (`L02474`, slot `+0x3c`) runs `R0558` after the unit sweep. With segments left it takes
  the aim from the target's `+0x58`/`+0x5c`, runs the arm of its picture, copies raw to cached (`L13400`, `L13401`) and
  lowers `+0xa0`.
- Default arm `L05578` (pictures 10 and 12, and a unit shot whose class picture has no arm of its own): it adds the
  truncated share of the remaining way to raw.
- Other arms of the cast producer's pictures. 34 and 36 (`L05580`) and 60 (`L02880`) store only the frame `+0x70`; raw
  stays. 20 and 30 (`L05684`) store the aim itself in raw when the target is found, else raw stays.
- Second Teleport record. For picture 60 the producer copies the first record and rewrites raw from the aim (`L13398`,
  `L13399`) after the cache was copied, so this record starts with raw different from cached. The first driver call makes
  them equal.
- Segment count at creation: distance over 200 for a unit shot and picture 10, over 384 for picture 12, 13 for 34 and 36, 1
  for 20 and 30, 21 for 60, 0 for every other picture of the cast producer. With a count of 0 the first driver call returns
  0 (`L22613`..`L22614`) and the same sweep deletes the record (`ANIM-282`): it is never drawn.
- 0x402. The paint calls the view rebuild `R1657` (`L13409`), whose record loop (`L16518`) derives `+0x50` and
  `+0x58` again, before the draw loop (`L02994`). Between the driver and that rebuild, raw and cached hold the new point
  and `+0x50`/`+0x58` the old one.
- So the first draw of a surviving record comes after at least one driver call; the point differs from the origin only where
  the arm moves raw.

**Confidence.** High for the stores and for the order inside each pass. Medium for "at least one": the interleaving of
0x401 and 0x402 is taken from older claims.

**Unknown.** The drawn point in play. Run: cast Fire Arrow (picture 10) at a standing target, break on `L02723`, `L13401` and
`L02994`, log `+0x08`, `+0x0c`, `+0x50`, `+0x58` and `+0xa0`.

**Extends.** `ANIM-113`, `ANIM-155`, `ANIM-156`, `ANIM-282`, `MAGIC-261`, `MAGIC-265`, `MAGIC-BOLTSTILL-072`,
`MAGIC-TELEPORT-358`.

### ANIM-313

Windows `evidence/nav/r2/q8-*.txt`, `r5/q8-*.txt`; censuses `r2/q8-senders.txt`, `r2/q8-a0-client.txt`.

- Server, phase 0 of action 3 (`L22615`..`L22616`). With a weapon whose `R0408` test holds and a caster that passes
  the mage test `R0442`, the action becomes 0xd and the weapon's spell goes through the admission `R0268`. Otherwise
  `R0245` posts the attack message; the 0x72 builder `R1064` has one caller, `R0549`.
- The admission's two 0x86 senders `R0617` and `R0618` have one caller each, the admission (`L03024`, `L03025`).
  Three other bodies store opcode 0x86: `R0638`, `R0635` (a spell effect with an odd picture, `ANIM-123`) and the
  constructor `R0626`. Their callers were not followed.
- Strike. At phase 5 a converted caster applies the spell through `R0002` (`L00007`); an unconverted attacker runs
  `R0001`. The strike body `R0246` applies a weapon spell through `R0002` (`L03045`) only when the
  attacker passes the test `R0859` (`L05093`), and then when the damage is above 0 and the target lives, or when the
  spell id is 2. That call is not an admission and reaches neither 0x86 sender by a
  direct call.
- Client guard. 0x72 tests `+0xa0` at `L02519`, an even 0x86 at `L05328`. Nonzero drops the message and leaves the run
  as it is. Zero loads `+0xa0` from the class record and starts action 7 or 8 at phase 0; the even 0x86 is also
  dropped when the class word `+0x1c` is 0 (`L05329`).
- Weapon change. The census of `+0xa0` has no hit in `R0509` between `L02544` and `L13313`, where the equipment arms
  0x76 and 0x9c lie, and none in the class derive `R0551`. A weapon change during a run changes the class and leaves the
  counter.

**Confidence.** High for the branches, the caller rows and the two guards. High for the two equipment arms and the derive
leaving `+0xa0`; no function the arms call directly has a `+0xa0` hit in the census, and virtual calls were not followed.
Medium for "not both": the census sees direct calls only, and the three other builders were not followed.

**Unknown.** Run: let a mage with a spell staff and a fighter with a spell weapon attack one target, log opcode and `+0xa0`
at `L02519` and `L05328`, then change the weapon during a swing.

**Extends.** `ANIM-135`, `ANIM-123`, `AI-412`, `MISSION-108`.

**Amended.** EXP-0813. The last Unknown is answered by reading (`ANIM-775`): the change is allowed during a swing, the counter `+0xa0` runs on, a blow still in action 3 and the client's shot follow the new weapon; a cast already begun keeps the old spell (`ANIM-775`).

**Amended.** EXP-0814: a player's drag is refused while the blow is drawn (Medium; the EXP-0814 paragraph of `ANIM-775`).

### ANIM-314

Windows `evidence/nav/r2/q12-*.txt`; dispatch table `q12-table.txt`.

- 0x86 with an odd picture. The arm `L03098` constructs the record at `L03002`, runs the geometry at `L16524` and
  inserts it by `L22617`. Then it reads the sample `L02755[picture + 0x1f4]`, takes volume and pan from `R0574` and
  calls the sample service at `L13021`.
- 0x8b (`L05320`): insertion at `L22618`, request at `L13022`. 0x8c (`L05321`): insertion at `L22619`, request at
  `L13023`.
- Each arm holds one request call and it is outside any loop, so there is one request per message, not one per cell.
- The request is skipped when the picture is 0x33 or the sample pointer is null. Its priority is
  `(10000 - |volume|) / 100`.
- An even picture in 0x86 (also an odd one outside the registry or with a null row) builds no record and requests no sound
  in the arm.

**Confidence.** High: three straight tails read in order.

**Unknown.** Whether an accepted request is audible: the service can refuse it (`ANIM-311`).

**Extends.** `ANIM-311`.

## Map view: what is presented, what takes the pointer, the sack plane and the marquee (EXP-0738)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-387 | The map view builds one damage rectangle, the whole view in four cases. The pointer hits registered unit and structure rectangles, last first. One routine asks for a minimap rebuild, every 320 ticks or forced (Medium: only it). | High / Medium | ● active (amended) | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |
| ANIM-388 | Map view plane `+0x98` holds one sack drawable pointer per cell. Children 2 and 3 are the pack strip and the spell book panel. The marquee draws once its width and height are both nonzero, at 1 px. | High / Medium | ● active (amended) | [EXP-0738](../experiments/EXP-0738-rom1-client-5/), [EXP-0806](../experiments/EXP-0806-families-b/), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |

### ANIM-387

Listings `evidence/nav/r3-rom1/q7-*.txt` and `evidence/nav/r6-rom1/q7-*.txt`.

- Damage. `R1657` empties the rectangle `view+0xf4` and unions the rectangles of what can change: seen cells when
  Animation is on or `view+0xdc` is set (`L22911`, `L22912`), sack cells, flying objects, the effect list
  `view+0x3f40` and drawables. Lighting widens one of these sets (`L22913`). Its one caller is the frame routine
  `R0379` (`L13409`), which clips it to the view.
- Whole view. The frame routine replaces the rectangle by the view when: the scroll position differs from the last
  frame (`L22914`); `view+0xe0` is set, for one frame (`L22915`); the sum of the child 2 and child 3 pointers and
  `view+0xa1c` differs from `view+0x104` (`L22916`); or child 2 is open with its field `+0x20a8` nonzero
  (`L22917`).
- Present. The order is `MENU-238`'s. With the child set unchanged the rectangle of children 2 and 3 is taken out of
  `view+0xf4` and presented by itself (`L21726`..`L09621`), then `view+0xf4` (`L09622`). F12 adds one more.
- Hit rectangles. The frame routine registers a rectangle and an id through `R1821` at four sites: two for
  structures (`L17453`, `L17454`), one for ordinary units (`L17455`) and one for air units (`L17456`), as
  `AI-768` reads them. Whether a sack gets a rectangle is Unknown (`MENU-206`); the hover finds it through plane
  `+0x98` (`ANIM-388`). The hover test `R0218` walks the list from the last entry to the first and intersects each
  rectangle with a 2x2 box at the pointer (`L22918`). It reads no picture pixel. The rectangles of children 2 and 3
  cover the map.
- Selection `R0212`: a box smaller than `screen width * 10 / 640` on both axes is a click. A larger box takes a
  registered object when the common area is more than half of its rectangle.
- Minimap rebuild. Message `0x404` is sent to `campaign+0xd8` at one place, `L22919` in `R0532`. Five more pushes
  of the value lie in library code (`L22920`, `L22921`, `L22922`, `L22923`, `L22924`): one calls slot
  `+0xa8`, four call `SendMessageA` on a window. The routine runs its body while bit 0 of `+0x3dc` is set and the tick
  `+0x3e0` is a multiple of 320, or its argument is nonzero. Its three callers are the `0x401` arm (`L22925`,
  argument 0), the Ctrl+N day/night key (`L22926`, 1; `MENU-057`) and the map load (`L10923`, 1).
- Message lines. Times are arguments of the posts: 2000 ms for key toggles and speed, 3000 for skill, pickup and gold,
  5000 for player notices, 10 000 for chat (`MISSION-MSGPOST-058`). The pitch is 17 px. `R1281` drops the oldest
  line when its time has passed and restarts the clock for the next one.

**Confidence.** High for the bodies, the callers and the one push to `campaign+0xd8`. Medium that no other rebuild is
sent with the number in a register: the other places are the five library pushes, stack sizes, masks, field offsets, a
returned constant, data, or parts of other instructions. Medium for the times of message lines: they are
`MISSION-MSGPOST-058`'s and were not read here; only the expiry `R1281` was.

**Unknown.** The presented area in play. Run: EN original, mission 1, party still, Animation on and off; record
`view+0xf4` for 60 frames.

**Extends.** `MENU-238`, `ANIM-280`, `AI-768`, `MENU-206`, `MENU-057`. **Amends.** `MISSION-087`: the sender of the
terrain rebuild.

**Amended.** `ANIM-482` answers the run line.

### ANIM-388

Listings `evidence/nav/r3-rom1/q11-*.txt`.

- Plane. `R1280` allocates it (`L22927`), one dword per cell of the padded map. `R1657` clears it every frame
  (`L22928`). Selector 0 of the registration `R0613` writes the drawable's pointer (`L22929`); by
  `ANIM-CATEGORY-084` only the sack class uses selector 0. The hover test reads it for mask bit 0x40 (`L22930`).
- Children. `R0375(id)` finds a child by id. `R0315` builds id 2, constructor `L09896`, in `campaign+0xe8`
  (`L09895`), and id 3, constructor `R0083`, in `campaign+0xec` (`L06303`). Id 2 is the pack strip and id 3 the
  spell book panel (`AI-CURSOR-234`). Both are 90 px high and end at the lower edge of the view.
- Marquee. The press `L22931` calls `L11142`, which sets both corners to the press point and `+0x9c` to 1. The
  poll moves the second corner through `L11141`. The painter `L22932` leaves when the width is 0 (`L22933`) or
  the height is 0 (`L22934`). So the outline appears at 1 px of travel on both axes; a level or upright drag draws
  none.
- This does not depend on the click limit of 10 px at 640 (`R0212`, `q7-select-1.txt`): a small drag shows an
  outline and still acts as a click.

**Confidence.** High for the plane, the ids and constructors of the children and the painter's test. The names are High by
EXP-0815, below. Medium for the first frame seen, since the outline follows the poll and not each pointer
message.

**Unknown.** Run: EN original, mission, press on open ground, move 1 px right and 1 px down, capture the screen.

**Extends.** `ANIM-REGISTER-083`, `AI-INPUT-121`. **Amends.** `AI-CURSOR-231`: the class held by the plane.

**Amended.** `ANIM-481` answers the run line.

**Amended.** ROM1 RU and EN, High for the listed instructions. The pointer at 599318 leads to the selector wrapper.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L26934` | Pass zero to R0613 with the same receiver. | pointer 599318 |

**Amended.** EXP-0815. The names are High: id 2 is built by `L09896` at `L09895` as the pack grid, id 3 by `R0083` at `L06303` as the spell book. In a mission `R0382` and `R0383` add them to the map view (the book goes to `campaign+0xf0` when bit 1 of `campaign+0x3dc` is set), `R0381` and `R0335` take them out.

## Runs of the original: message order, Teleport and Lightning records (EXP-0728)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-323 | EN run: in 1 525 of 1 543 sub-ticks all server sends preceded the client's dequeues; the unit driver, logged in 185, ran after both in 184; 2 016 of 2 025 matched messages were dequeued in their own sub-tick. | High / Medium | ✔ promoted | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md) |
| ANIM-324 | EN runs: of a Teleport pair the destination object was drawn first in 233 of 233 frames for source ids 0x51ac, 0x51ae and 0x51b0, and the source first in 50 of 50 frames for source id 0x519f. | High / Medium | ✔ promoted | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md) |
| ANIM-325 | EN run: 44 of 53 Lightning records had 13 emitter calls on ticks 0 to 12 after the release (segments 13 to 1); 52 were removed on tick 13; 39 were first drawn on tick 0 with segment count 12. | High / Medium | ✔ promoted | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md) |

### ANIM-323

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launch 5, map 141, sub-ticks 72182 to 73724.
Probes on the send `R0217`, the dequeue `L23729` and the driver `L05331`. Table `evidence/derived/order.tsv`.

- Shapes of a sub-tick, repeated kinds folded: send, dequeue 1 341; send, dequeue, driver 184 (the driver probe was on
  for these only); a further send after the dequeues 18.
- Of the messages matched by content, 2 016 were dequeued in the sub-tick of their send and 9 in a later one. 11 dequeues
  and 25 sends had no captured partner.
- 40 action changes of units were seen at the driver, over 15 action values: the first call after the change had phase
  0 in each.

**Confidence.** High for the order in this run. Medium for "every action": the driver was logged in 185 sub-ticks; the
sender of the 18 late sends was not read.

**Extends.** `ANIM-113`, `AI-1351`, `SAV-1153`.

### ANIM-324

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launches 4 and 5, map 141, probe `L02994` on
the drawn record and `L22518` on the creation of the pair. Table `evidence/derived/teleport.tsv`.

- Source id 0x51ac: 61 frames; 0x51ae: 87; 0x51b0: 85. The destination was drawn first in each.
- Source id 0x519f: 50 frames, the source first in each.
- Ten further casts were made with the draw probe off or its limit reached.

**Confidence.** High for the four casts. Medium for the exception of `ANIM-281` in the last bucket (16), not reached.

**Extends.** `ANIM-281`.

### ANIM-325

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launch 4, map 141, Ctrl+click casts on a party
unit. Probes `L02723` (release), `L22518` (creation), `L05519` (emitter), `L02994` (draw), `L13423` (removal).
Table `evidence/derived/lightning.tsv`.

- 53 records, each made in the sub-tick of its release. 44 have the complete series of 13 emitter calls, one per
  sub-tick; 8 have none and one has three, where the emitter probe was off or at its limit.
- Removal 13 sub-ticks after the release in 52; the removal of one was not logged.
- First draw on tick 0 with segment count 12 in 39; later or not logged in the others, where draw lines are missing
  (probe limit, slow frames).

**Confidence.** High for the call count and the removal tick. Medium for the first draw, whose lines are incomplete.

**Extends.** `ANIM-282`, `ANIM-150`.

## Runs of the original: town rooms, menu, mission 10 to its win (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-479 | EN run: 100 gold dragged from the pack to an empty cell three cells away sends one sack message 0x7a, and the sack lies in the HERO cell, not under the pointer. It is hidden behind him and seen at once when he walks off. | Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |
| ANIM-480 | EN run, mission 10: a hero facing west, ordered two cells east, cost one 0x6d and two 0x6b messages. The turn takes 7 driver calls in state 5, each cell 11 in state 1; the count renews at the border and `+0x94` runs on: no rest call. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |
| ANIM-481 | EN run: a press on open ground dragged 1 px right and 1 px down draws one white pixel at the press point, under the cursor tip. The release then counts as a click and the hero walks there. | Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### ANIM-479

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3, mission 10. The release was at three cells' distance on open
ground.

- The sender `L03104` was entered once. The pack's gold cell went from 100 to 0. The release cell stayed empty.
- The hero walked five cells off: the sack stood in the cell he had left, in sight all the time. No new entry into
  sight was needed.
- He walked back onto it: the pack showed 100 again and the sack was gone.

**Confidence.** Medium: one drop.

**Unknown.** A drop while the hero walks.

**Amends.** `ANIM-436`.

### ANIM-480

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3, game speed 4, a hero facing west, ordered two cells east and
then two cells west. Table `evidence/derived/walk.tsv`.

| driver calls | `+0x74` | `+0xa0` | `+0x94` |
|---|---|---|---|
| after 0x6d, 7 calls | 5 | 7 to 1 | 0 to 6 |
| after the first 0x6b, 11 calls | 1 | 11 to 1 | 7, 30, .. 239 |
| after the second 0x6b, 11 calls | 1 | 11 to 1 | 263 .. 495 |
| the next call | 1 | 0 | 519 |
| from then on | 0 | 0 | 0 |

- The words are those at `L05331`, before the call's own stores, so a new state shows one call after its message.
- The seven turn calls are those of a half turn, facing 12 to 4. The way back has the same counts with facing 12 in
  place of 4, also a half turn.
- From the logged step command to the turn message: 0.63 s east and 0.31 s west, the click's own 0.2 s included.

**Confidence.** High for the order of states, which the listings give. Medium for the delays: two orders.

**Amends.** `ANIM-327`.

### ANIM-481

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3: pictures before and during the hold. The arrow's tip has no
white pixel in two other pictures of the run.

**Confidence.** Medium: one drag.

**Unknown.** The size at which a release starts to select.

**Amends.** `ANIM-388`.

## The moving draw state, the damage message, the numeral and the registration phases (EXP-0730)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-327 | In ROM1 drawable `+0x74` becomes 1 on the first 0x401 driver call after message 0x6b of the first position step, not at order acceptance; it returns to 0 on the driver call that finds `+0xa0` zero, with no message sent. | High / Medium | ● active (amended) | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |
| ANIM-328 | ROM1 client arm 0x73 reads only a victim id and a new health: on a loss it adds a numeral, calls the victim's slot `+0x68` and stores the health. It tests no attacker or class; the arm itself builds no other object for a siege rider's hit. | High / Medium | ● active | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |
| ANIM-329 | The ROM1 damage numeral is font 2 text drawn from its left edge, shadow at (+1,+1) then face; the face uses the victim owner's 16-word ramp at `L02665`; TileSize scales only its start offset (16 and 48 px). | High / Medium | ● active (amended) | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |
| ANIM-330 | ROM1 plane-4 units (stage 2 or more, or `+0x18c` bit 0x80) are drawn in painter phase 3 with no registration record; an ordinary unit appends in phase 4 after its cell's structure, an air unit in phase 8 at any stage. | High | ● active | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |

### ANIM-327

Windows `evidence/nav/r1-rom1/q1-*.txt`, `evidence/nav/r3-rom1/q1-setter.txt`.

- Sender. `R0550` runs after the executor call inside the actor tick (`q1-tick-call.txt`). With the packed position
  changed and both sub-cell bytes of the sampled start equal to 0x80 it posts the step message with facing
  `2*mover+0xae` and count `mover+0xaa`. With the position unchanged and a turn pending it posts 0x6d instead.
- Client arm. The 0x6b arm stores the count at `+0xa0` (`L02516`), 1 at `+0x84` (`L22331`), the facing at `+0x85`
  and the deltas at `+0x88` and `+0x8c`. It writes no `+0x74`.
- Driver `R0548`. With `+0xa0` zero it stores 0 at `+0x74` (`L02484`). Otherwise its tail copies the signed byte
  `+0x84` to `+0x74` (`L02480`) and then decrements `+0xa0` (`L02481`).
- So one crossing keeps `+0x74` at 1 for `mover+0xaa` driver calls. The next crossing's 0x6b renews the count. At the
  goal or before an obstacle no further 0x6b comes, and the first driver call after the count reaches 0 stores 0.
- Order acceptance. The setter `R0301` stores order fields and posts nothing (`AI-375`). The first position step
  follows in the same server pass only for a centred unit already facing the step (`MOVE-090`, `AI-371`); otherwise the
  unit first turns, draw state 5 by 0x6d, and state 1 waits for the later step.

**Confidence.** High for the sender, the arm and both `+0x74` stores in the listings. Medium for the count of ticks
between acceptance and the state: it composes `AI-371`, `MOVE-090`, `AI-509` and the message and driver order of
`ANIM-251`; no run was made.

**Unknown.** The wall-clock delay from click to the first driver call. Run: EN mission 10, one hero at rest facing east,
order a walk two cells east and then two cells west; log `+0x74`, `+0x84` and `+0xa0` at each entry of `R0548` with
the arrival of messages 0x6b and 0x6d at `R0509`.

**Extends.** `ANIM-STATE-002`, `ANIM-MSG-005`, `ANIM-135`.

**Amended.** `ANIM-480` answers the run line.

### ANIM-328

Windows `evidence/nav/r1-rom1/q3-client-73.txt`, `q3-rider.txt`.

- The arm `L02661` reads the victim id at message `+0xa` and the new health at `+0xc`. No other message field is read.
- With `view+0xaa4` set and the stored health `+0xfc` above the new one it builds a numeral on the stack (`R0566`,
  value old - new) and hands it to the list at `view+0x3f3c` (`R0568`).
- It then calls the victim's slot `+0x68`: with 0 when the two healths are equal, with no other test; else with 1 or 2,
  unless the stored health is -10 or less (`L22904..L22905`). It stores the health and refreshes the panels when the
  victim is selected.
- Rider `R0246` calls `R0002` first (`L03045`), which builds the effect and its transport (`ANIM-115`), and
  then sends 0x73 for the direct hit through `R0561` (`L02654`). The burst's later damage sends its own 0x73.

**Confidence.** High for the arm's fields and calls and for the rider's order. Medium that the burst's blow shows as a
separate numeral: the merge key is the sub-tick (`ANIM-071`), and the two ticks come from `ANIM-115`.

**Unknown.** What slot `+0x68` builds: its callee was not read here.

**Extends.** `ANIM-095` (the values given to slot `+0x68`), `ANIM-124` (the arm's reads), `ANIM-115`, `ANIM-NUM-020`.

### ANIM-329

Windows `evidence/nav/r2-rom1/q7-*.txt`, `evidence/nav/r4-rom1/q7-ramp-refill.txt`; operand census `q7-refs-ramp.txt`.

- Palette. The constructor `R0566` takes a ramp argument; for 0 it uses `L02665 + (owner+8 << 5)` with the owner at
  victim `+0x14` (`L22906..L02667`). A row is 32 bytes, 16 colour words. The unit-class loader `R0395` fills the
  rows from palette words of the owner's picture (`q7-ramp-fill.txt`).
  A second routine, `R1368`, refills them from the same palette offsets (`L22907..L22908`).
- Scale. Slot `+0x20` of the victim returns class `+0xd0` (`R0586`), loaded under the key `TileSize` (`L05673`).
  Arm 0x73 multiplies it by 16 for the start x, negative when the victim's owner is not the local player, and by -48
  for the start y. The glyphs are not scaled.
- Origin. `L14584` draws at x = `rec+0xc` + victim `+0x60` and y = `rec+0x10` + victim `+0x64` - victim `+0x68`, with
  anchor flags 0, so the point is the text's left edge and the top row of its cell.
- Two passes. `R0571` with offset 1 draws at (x+1, y+1) with the ramp at `L03613`, the shadow ramp slot `+0x18`
  returns (`R1278`), then at (x, y) with the owner's ramp. The font is `[L02677]`, font 2.

**Confidence.** High for the ramp address, the scale source, the offsets and the two passes. Medium for the picture the
rows are filled from: the loader was read at the copy only.

**Unknown.** The colour words on screen; they depend on the surface format.

**Extends.** `ANIM-NUM-020`, `TEXT-078`.

**Amended.** By `ANIM-501`: the rows come from `human.pal`, entry 164 at eight brightness steps, two words each; the full level is the entry itself. That grade rises to High.

### ANIM-330

Windows `evidence/nav/r2-rom1/q10-*.txt`, `evidence/nav/r4-rom1/q10-phase3-head.txt`; caller census `q10-callers-append.txt`.

- Four direct calls reach the append routine `R1821`, all in the painter `R0379`: `L17453` (flat structures,
  phase 2), `L17454` (other structures, phase 4), `L17455` (plane 2 units, phase 4), `L17456` (plane 3, phase 8).
- Plane choice. The unit's registration slot `R1405` uses selector 2 only when the unsigned byte `+0x15a` is below 2
  and `+0x18c` bit 0x80 is clear; otherwise selector 4, plane `view+0x9c`.
- Phase 3 (`L22909..L22910`) reads plane `+0x9c` and then plane `+0x98`. For each cell object with `+0x78` zero it
  calls the shadow and body slots. It holds no call of `R1821`. So a plane-4 unit or corpse is drawn before every
  object of phase 4 on the whole map and leaves no record for the hover walk.
- Phase 4, per cell: the structure draws and appends, then the ordinary unit appends and draws. The unit needs `+0x78`
  zero. When its effect list at `+0x128` holds an entry with high word 0x26 (`R0615`), the owner row's bit 3 must
  also be set; otherwise it neither appends nor draws.
- Phase 8 appends an air unit when `+0x78` is zero. No stage or `+0x18c` test stands there, so a dead air unit on plane
  3 still appends.
- A unit with stage 0 or 1 stays on plane 2 and appends as a living one.

**Confidence.** High: the three phases, the plane choice and the caller census are read; the census sees direct calls,
and the append routine has no address in a data section.

**Unknown.** What `+0x18c` bit 0x80 means on a shipped map, and the meaning of effect 0x26.

**Amends.** `AI-768` (its Unknown on alternate units and corpses).

**Extends.** `ANIM-CATEGORY-084`, `ANIM-WALKORDER-088`.

## EXP-0745: view counter, sack records, picture 7, portrait rows, sound routes and precision

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-435 | LOAD and mission start keep the map view object and its tick counter `+0xa70`; it is 0 only when the program starts, so the phase of structure lights runs on. That no block write reaches it is Medium. | High / Medium | ● active | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |
| ANIM-436 | A sack's client record is made by message 0x7a under the sack's id; 0x6a deletes it at pick-up, a local sweep at map end (other routes Medium). A gold-only sack gets its 0x7a from a list walk at most 16 sub-ticks later (Medium in play). | High / Medium | ● active (amended) | [EXP-0745](../experiments/EXP-0745-rom1-client-7/), [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md) |
| ANIM-437 | Picture 7 runs once per drawn record and paint, between the fifth and the seventh cell sweep, on the locked back buffer: ground and earlier passes of this paint. Its rectangle is view `+0xf4`; it copies whole pixels and uses no colour mask. | High / Medium | ● active | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |
| ANIM-438 | The dialogue portrait's canvas is top-down on both arms. The pane shows picture rows 8..99, or from `PortraitY1` on, 72 wide; on screen the frame opening is rows 9..100 of the pane. The composed pixels were not observed. | High | ● active | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |
| ANIM-439 | The three open slot-15 sounds are a text line from a known player and two diplomacy changes; the three positional picture sounds are area-effect, spell-shot and spray messages. The slot table lives from start-up to exit. | High / Medium | ● active | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |
| ANIM-440 | Positional sound gives the same attenuation and pan at 53-bit and 64-bit x87 precision; 24-bit shifts some attenuations by 1. The program asks for 53-bit at start; that this is the word in play is Medium. | High / Medium / Unknown | ● active | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |

### ANIM-435

Windows and tables `evidence/nav/r1-rom1/q2-*.txt`.

- The view constructor `R0391` has one call, `L06468` in the start-up routine `R0315`, which has one call itself.
- The displacement census of `0xa70` has two stores: 0 in the constructor (`L02611`) and plus 1 in the step `R0334`
  (`L02476`), called for message 0x401.
- The census finds no store of the counter in the mission routines `R0098`, `R0099` and `R1284`.
- `evidence/scans/view-block-writes.tsv` lists the repeated stores (68), the calls of the runtime's fill `L02418` (79)
  and of its copy `R0544` (36) in `L08454`..`L23730`, with the eight instructions before each. One call has its own
  object as target: `L10551` clears `+0x17cc`..`+0x320f`. It does not reach `+0xa70`.

So a new mission or a LOAD does not restart the triangle wave of `TERR-LIGHT-287`; its phase depends on all the map ticks
since the program started.

**Confidence.** High for the constructor's calls and the two stores. Medium that no block write reaches
the field: targets held in locals were not all traced.

**Extends.** `TERR-LIGHT-287`, `SESS-VIEW-028`.

### ANIM-436

Windows and tables `evidence/nav/r1-rom1/q3-*.txt`, `evidence/nav/r4-rom1/q3-*.txt`.

- Creation. Server routine `R0562` builds 0x7a in its Sack arm (`L03104`). It is reached for every sack of the list
  when a player enters or resumes a mission (`R1016`), and for one sack through `R0944`, the wrapper of item drops
  (`L20744`, `L20745`) and of death and script drops.
- The gold arm of command 0x23 calls the create-or-merge routine `R0472` itself (`L20748`, `L20749`) and leaves
  without the wrapper.
- List walk. Once per 16 sub-ticks, at counter modulo 16 = 12 (`L04422`), `L18977` runs `R0948` on the sack list
  (`L19167`). It passes each sack to `R0811`, which calls `R0675` for every player. That routine leaves for a
  player whose byte `+0x3f` is 0 and for a sack whose word `+0x18` already has the player's bit (`R0676`). Slot
  `+0x2c` of a Sack returns 0 (`L04905`), so it calls `R0562` (`L23731`), whose Sack arm sends 0x7a and sets the
  bit.
- A new sack starts with `+0x18` = 0 (`R1624`). So a sack made by the gold arm is announced at the next walk. Gold
  added to a sack that is already announced sends nothing: the bit is set, and the client's picture frame stays.
- Three other callers of `R0472` make sacks at map load or by the random scatter: `L02084` (the map's own loot,
  `ITEM-SPAWN-026`), `L20717` (the `.ini` loot) and `L20716` (the scatter, `ITEM-SPAWN-027`). The last two routines
  hold no send. Their sacks are announced by the entry walk or by the list walk. Mission entry first clears the player's
  bit on every sack (`R1625`, called at `L23732`).
- Client arm `L04890`. A known id changes only the picture frame, at most 5. An unknown id makes a CBackPack
  (`R1014`, its one call) and puts it into the view's object map under that id.
- Removal. The server builds 0x6a in `L17218`, called once, in the pick-up routine `R0448` just before it deletes the
  sack. Client arm `L09208` unlinks the object of that id and calls its destructor (`L23733`). An unknown id changes
  nothing.
- Map end. `R0809` keeps only some units of the local player and deletes the other drawables (`L23734`), sacks among
  them.

**Confidence.** High for the message builders, their callers and the client arms. Medium that no other route makes or
deletes the record: for `L23735` no direct call of its routine `L20573` and no stored address was found, and indirect
calls are outside the census. Medium for the gold-only sack in play: the walk is composed from bodies.

**Unknown.** The picture in play. The run: EN original, drop gold on an empty cell, look for a sack picture within one
second, then drop more gold on it and compare the picture.

**Extends.** `ITEM-137`, `ITEM-SACK-011`, `ITEM-311`, `SAV-678`, `SAV-1457`.

**Amended.** `ANIM-479` observes one drop; the delay of the message and a second drop onto the sack stay open.

**Amended.** Runs of the EN original, table `sackmsg.tsv`. 5000 gold dropped in map 141, SAVE, LOAD: the sack stood in
the first picture after the LOAD. The same with the party 8 cells off and the sack on the dark edge of the seen ground:
it was drawn before the SAVE and after the LOAD. The server entered the Sack arm 40 times and the client arm ran 17
times at each of the two LOADs.

### ANIM-437

Windows and tables `evidence/nav/r2-rom1/q5-*.txt`, `evidence/nav/r4-rom1/q5-draw-tests.txt`.

- Buffer. The callback works on `[L01168]` with the row step `[L01169]`, which is the width in the locked
  description (`L01509` + 0x0c) and not its pitch `[L01511]`, which the ground copy uses. The two steps agree only
  when a row of the surface has no padding. The back surface lock `R0346` publishes both; the paint `R0379` holds
  that lock around its drawing.
- What is in it. Each paint first copies the prepared ground into the back buffer inside the clip (`R0356`, called at
  `L23736`), then runs five cell sweeps, then walks the record collection at view `+0x9d4` and calls slot `+0x28` of
  each record once with zeros (`L02994`). `ANIM-WALKORDER-088` calls this the sixth phase. So picture 7 bends ground,
  shadows, structures and units drawn before it, and records earlier in the walk. Later sweeps, bars, the shroud and the
  panels are drawn after it.
- No build-up. While bit 1 of `[L10964]` is clear (no direct writer sets it, `MAGIC-738`) the ground copy covers the
  clip in every paint, so the picture of the last frame is not an input there.
- Rectangle. The clip is view `+0xf4`, set again after the lock is retaken before the walk (`L10861`).
- Masks. `R1242` reads the three channel masks from the primary surface into `L23363`, `L23364` and `L23365`.
  The callback reads none of them. `SPR256-144` reads the display mode.
- Schedule. Each message 0x402 calls the paint (`ANIM-251`), and so does each whole-view paint `L13751`. The paint
  leaves at once unless campaign `+0x3dc` is 1 (`L16516`..`L22452`). The callback has one call.
- A record is drawn only when its picture passes the registry count and has a nonnull slot (`L02838`..`L02843`).

**Confidence.** High for the calls, their order, the clip and the ground copy. Medium for the list of what earlier sweeps
draw (`ANIM-WALKORDER-088`) and for the direct lock of the back surface being the only publisher during the walk.

**Unknown.** The mask values of a given display.

**Extends.** `ANIM-097`, `ANIM-099`, `ANIM-100`.

### ANIM-438

Windows and tables `evidence/nav/r3-rom1/q7-*.txt`.

- Picture arm. `L20570` reads the rows in file order; the shipped bitmaps store the bottom row first (`REG-NPC-091`).
  `R0740` then calls slot `+0x2c`, the row reversal `L03667`, on the canvas (`L23737`). The canvas is top-down.
- Doll arm. The compositor makes the canvas the draw target (`L23738`) and draws its sheets into it; it is not
  reversed afterwards: the compositor's own reversal call `L23739` is skipped, because its first argument is 0
  (`L03442`). This canvas is top-down too. The backdrop `[L07539]` is reversed before the use (`L23740`) and back
  after it (`L23741`).
- First copy. `R0797` and `R0798` go down the target and up the source from row `H-1-top`. So the window lies upside
  down in the 88 by 108 surface: surface row 7 + k holds canvas row 99 - k by default, or `PortraitY1` + 95 - k.
- Second copy. The paint `R0761` copies the surface to the pane with the same primitive (`L23742`), which turns it
  upright: surface row r is pane row 107 - r.
- Result, in pane rows (pane top T is 178 at 640 by 480):

| Case | Picture rows | Pane rows | Screen y at 640 by 480 |
|---|---|---|---|
| no `PortraitY1` | 8..99 | 9..100 | 187..278 |
| `PortraitY1` = Y | Y..Y+95 | 5..100 | 183..278 |

- Frame. The sheet is drawn at (0,0) of the surface, downwards (`R0796` adds the target step per row, `L23743`), and
  is turned by the second copy too. Its opening, surface rows 7..98
  (`DLG-PORTRAIT-036`), is pane rows 9..100. The four extra rows of the second case are its first four, Y..Y+3, under the
  frame's top edge. The black fill of the pane, rows 7..100, covers the turned opening.

**Confidence.** High: the loader, the reversal, both copies and the sheet draw were read, and each step fixes a row order.

**Unknown.** The composed pixels were not observed.

**Amends.** `REG-NPC-091`, `REG-NPC-089`, `DLG-PORTRAIT-036`. **Extends.** `DIALOGUE-064`.

### ANIM-439

Windows and tables `evidence/nav/r3-rom1/q10-*.txt`.

- `L13032`, message 0x91, a text line. The sound follows the line only when the sender id is a known nonzero player and
  the local player's diplomacy word for it has bit 2 (value 4) clear. A console line (sender 0) is silent.
- `L13033` and `L13034`, message 0xb9, a diplomacy row. The arm compares it with the local player's row from index
  16 on. For each known player there with Player `+0x30` bit 0 clear, a line and a sound follow when bit 3 of the word
  changed, and again when bit 0 changed. So one player can give two requests.
- All three use slot 15, pan 0, priority 100 and the effects volume. The diplomacy sounds come once per changed bit.
- Positional picture sounds. `L12960` serves message 0x86 with an odd picture (area effects, `ANIM-112`), `L12961`
  message 0x8b (a spell shot whose source has no client id) and `L12962` message 0x8c (spell 14 from such a source;
  `ANIM-110`, `MAGIC-287`). Each makes one request per message (`ANIM-314`).
- The 0x484 posted by the volume control (`L22679`) goes to the main window. Its table sends that number to the default
  arm `L03627` (`q10-484-*.txt`), which passes it to slot `+0x48` of the root at `+0xcc`. The map view's arm is
  `L01240` (`MISSION-171`); that the root hands it on to the view was not read (Medium).
- `L13060` is no registry slot: it plays the fixed voice object `[L14379]` (`MENU-150`).
- Lifetime. `R0585` builds the slot table `[L01636]` at start-up (`L23744`) and `L23745` frees it at teardown
  (`L23746`); each has one call. At map end two slots, 14 and 16, lose their device buffers (`L23747`, `L23748`)
  and stay in the table.

**Confidence.** High for the three arms, their tests and the table's two calls. Medium that these are all the routes:
computed receivers are outside the census of `VIDEO-SFX-085`.

**Unknown.** Routes through copied sample pointers.

**Extends.** `VIDEO-SFX-016`, `VIDEO-SFX-019`, `VIDEO-SFX-089`, `ANIM-314`, `MISSION-171`, `TEXT-206`.

### ANIM-440

Windows and tables `evidence/nav/r2-rom1/q6-*.txt`, `q11-*.txt`; replay `evidence/replay/sound-precision.tsv`
(`replay.py`, synthetic).

- Pan is a quotient of whole numbers below 2^53. A quotient that is not whole differs from the nearest whole number by at
  least 1/(256*width), far more than one rounding step, so 53-bit and 64-bit agree.
- Attenuation steps where `dx*dx + dy*dy` passes `(2048*ln(1+k/100))^2`. Over the 9999 steps the nearest whole number is
  1.8e-05 away, far above the rounding error of either precision. So no cell offset gives two values.
- Replay of `R0574` in a CPU emulator, 445 offsets by map widths 15 and 20: 400 offsets chosen next to a step, 41 on
  the x axis and 4 others. 64-bit differs from 53-bit in 0 of 890 cases, 24-bit in 276, each shown case by 1. The offsets
  were chosen at the steps, so 276 of 890 is not a rate in play.
- Setting. Start-up hook `L03697` asks for 53-bit once through `L03714`. The conversion `R0279` sets truncation and
  restores the word. The volume and pan reach the device as whole numbers. The runtime itself loads other words
  for short stretches (`FAME-027`); whether each caller restores the word was not read.
- Foreign code (`evidence/scans/libraries.tsv`). The installs' own `ddraw.dll` (26624 bytes, SHA-256
  `6be58418778c726be7a63e92faeebc34fd5b0256d5d32d92bbf0ed7c6eb29bc0`) holds no x87 instruction. Its strings name the
  system `\ddraw.dll` and `LoadLibraryA`; that it forwards there is an inference. `smackw32.dll` is packed and was not
  read.

**Confidence.** High for the equality of the two precisions, which rests on the arithmetic of the first two bullets, and
for the start-up request. The replay is a control: the emulator's own precision in the logarithm instructions was not
shown. Medium that 53-bit is the word in play.

**Unknown.** Whether system DirectDraw, DirectSound or the movie library leaves another word. The precision at the
ambient sound arithmetic, and what the conversions return for infinite or not-a-number input, were not read. The run: EN
original, read the x87 control word at `R0574` in the first mission, before and after a cutscene.

**Extends.** `VIDEO-SFX-088`, `VIDEO-SFX-090`.

## Runs of the original: graves, a sack of value 0, the damage rectangle and the tips at 800x600 (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-482 | EN run, party still: with object animation on, the damage rectangle was the same part of the view, 0,9 to 608,576 of 640x600, in 60 of 60 frames; with it off the rectangle was empty in 60 of 60 while view `+0xdc` was 0. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### ANIM-482

EN `rom.exe`, 800x600, run by `tools/origrun`; launch 7. Table `evidence/derived/damage.tsv`; probe at the entry of
`R1657`, which finds the rectangle `view+0xf4` of the frame before.

| Animation | view `+0xdc` | rectangle | frames |
|---|---|---|---|
| on | 0 | 0,9 to 608,576 | 60 |
| off | 0 | 0,0 to 0,0 | 60 |
| off | 1 | 64,9 to 576,576 | 60 |

- Mission 10, hero selected, pointer still, pack closed.
- In the last span the pointer had been moved shortly before. What set `+0xdc` was not read.

**Confidence.** High for the 180 frames. Medium for other scenes.

**Amends.** `ANIM-387`.

## EXP-0757: number ramp, town birds and town pictures

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-501 | ROM1 damage number ramp: words 2j and 2j+1 of an owner's row are both palette entry 164 (from 0) times (j+1)/8, dark to bright. Full level takes word 15, the entry itself; outside hours 6 to 17 the sky tint is added first. | High | ● active | [EXP-0757](../experiments/EXP-0757-rom1-client-9/EXP-0757.md) |
| ANIM-502 | ROM1 town birds: the wait for the next flight counts from the last active paint, the one that ends the flight, not from its start. The 1000 to 2999 ms length was drawn when that flight began. | High | ● active | [EXP-0757](../experiments/EXP-0757-rom1-client-9/EXP-0757.md) |
| ANIM-503 | ROM1 town entry sets all five picture frames: shop 0, tavern 0, door 8 (shut), and each school figure 0, or 1 when its kept direction or a 4 percent draw starts it. Nothing continues from the last visit's frame. | High / Medium | ● active | [EXP-0757](../experiments/EXP-0757-rom1-client-9/EXP-0757.md) |

### ANIM-501

Windows `evidence/nav/r1-rom1/q1-*.txt`. Entry numbers are 0-based indices of a 256-entry palette.

- Source. `graphics\units\humans\human.pal` holds 16 palettes of 0x400 bytes. The units loader `R0395` keeps them at
  `L10238` and builds one shade table per palette with `R1107(palette, 0x10, 2, 1)`. Palette k belongs to owner index k.
- Fill. For j = 0..7 the loader copies one table word, at byte offset `0x1f48 - j*0x200`, into words 2j and 2j+1 of the row
  `L02665 + k*32` (`L24097..L07207`). `0x1f48` is table row 15, entry 0x148/2 = 164; each step goes one row up. The
  relight `R1368` refills the rows from the same offsets (`L24098..L24099`).
- Brightness. In mode 2 table row L holds every entry times (16-L)*2/16, clamped (`L10378..L24100`). So the pairs hold:

  | Words | Table row | Entry 164 times |
  |---|---|---|
  | 0, 1 | 15 | 1/8 |
  | 2, 3 | 14 | 2/8 |
  | 4, 5 | 13 | 3/8 |
  | 6, 7 | 12 | 4/8 |
  | 8, 9 | 11 | 5/8 |
  | 10, 11 | 10 | 6/8 |
  | 12, 13 | 9 | 7/8 |
  | 14, 15 | 8 | 1 |

- Tint. The table adds the sky tint to the entry before the factor. It is 0 in hours 6 to 17 (`TERR-LIGHT-014`,
  `TERR-LIGHT-021`); then a full-level pixel is entry 164 itself.
- Row choice. `R0566` takes `[owner+8] << 5` (`L02666..L24101`).
- Pixel. `L14584` draws font `[L02677]` through `R0571`; the glyph loop `R1251` stores `ramp[level]` for each
  4-bit level (`L24102`, `L24103`, `L24104`, `L24105`). Level 15 is word 15, level 1 is word 1. Levels 2j and 2j+1
  give one colour.

**Confidence.** High: the refill, the table builder and the glyph loop are read whole; the loader's fill is read to its last
store, and its palette and table arguments come from `PAL-OWN-007`.

**Unknown.** The packed 16-bit word: it depends on the surface format (`ANIM-447`).

**Amends.** `ANIM-329`: the picture the rows come from is `human.pal`, entry 164. **Extends.** `PAL-OWN-007`.

### ANIM-502

Windows `evidence/nav/r1-rom1/q5-*.txt`.

- Clock. The bird painter `R1917` runs while bit 0x80 of `town+0x208` is set. At the end of every such paint it stores a
  fresh `timeGetTime` in `town+0xb8` (`L24106`). That includes the paint in which every bird is past its last frame: it clears
  bit 0x80 (`L11687..L11688`) and then stores the clock.
- Other stores of the clock in the town code: entry `L12154` and the armer `R1916` (`L24107`). While a flight runs the
  painter overwrites both.
- Test. The paint `R1489` arms the next flight when bit 0x80 is clear and its own start time minus `+0xb8` is above the
  delay `[L11526]` (`L11683..L23980`, unsigned, strict).
- Delay. The armer returns the value and the paint keeps it. So the delay after flight n was drawn at the start of flight n.
- The last active paint draws `Town_add.bmp` and no bird (`TOWN-416`). The wait starts there.

**Confidence.** High: the painter and the armer are read whole, and no exit of the painter skips the store.

**Extends.** `TOWN-157`, `TOWN-416`, `TOWN-732`.

### ANIM-503

Windows `evidence/nav/r1-rom1/q6-*.txt`. The sets are in the tail of the loader `R1906`, which entry `R1383` calls at
`L11570`. For each picture it stores a value and then runs the picture's step helper once.

| Picture | Frame | Stored | Helper | Frame after entry |
|---|---|---|---|---|
| tavern | `+0x168` | -1 (`L24108`) | `R1922` | 0 |
| door | `+0x1a0` | 9 (`L24109`) | `R1926` | 8, picture `T08` |
| fighter school | `+0x1cc` | 0 (`L24110`) | `R1924` | 0 or 1 |
| mage school | `+0x1d4` | 0 (`L24111`) | `R1925` | 0 or 1 |
| shop | `+0x1e0` | -1 (`L24112`) | `R1923` | 0 |

- Door. All arms of the helper give 8: no gate available stores 8, the pointer on the gate takes 9 to 8, any other place
  clamps 10 to 8.
- School figures. The directions are process statics (`L11559` fighter, `L11560` mage), and entry does not reset them. A
  direction +1 left from the last visit gives frame 1; -1 gives frame 0 and direction 0; 0 gives frame 1 when
  `rand()%100` is above 95, else 0. So an opening that ran at the last leave starts again from frame 1.
- After that entry clears the flag word `+0x208` (`L12151`) and the gate latch `+0x1a4` (`L12152`). The shop, the tavern and
  the school figures then stand until a pointer message or a draw arms them.
- The first paint of the visit can run the hub `R1908` once. With the pointer on an available gate the first door frame
  seen can be 7. A tavern, shop or school figure does not move in it.
- Leave `R1912` and the unloader `L11518` write none of the five frames.

**Confidence.** High for the stores, the helper results and the entry order. Medium for what the first paint shows, which
depends on the 67 ms hub test and on the pointer.

**Amends.** `TOWN-402`: the kept directions act at entry. `TOWN-477`: its Unknown on the door. **Extends.** `TOWN-401`,
`TOWN-403`: the door's start value at entry.

## Structures that cast: what the client is told (EXP-0756)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-491 | First game: a structure's Fire Arrow, Fire Ball or Lightning starts at the centre of the entry's cell with one spell sound; its other spells but 14 send no cast message. No structure animation is sent (Medium). | High / Medium | ● active (amended) | [EXP-0756](../experiments/EXP-0756-rom1-casters-1/EXP-0756.md) |

### ANIM-491

Windows `evidence/nav/r2-rom1/q4-admit.txt`, `q5-target.txt`, `q5-cell.txt`, `evidence/nav/r3-rom1/q5-send.txt`, `q5-arm.txt`, `q4-noid.txt`.

- Server. The caster's cell is the entry's cell (payload bytes 2 and 3). It is a cell of the structure's rectangle in the installed maps, in 158 of 206
  EN and 49 of 60 RU entries not the anchor cell (`ALM-361`). The caster has no client ID (word `+0xe` is 0), so both senders write message 0x8b with that
  cell instead of an ID (`L05307..L24075`).
- Which spells. The admission sends for a spell of Delivery 2. For any other Delivery it returns with no message, because the caster's `+0x3c` is 0
  (`L18656..L03035`). Of the installed structure spells Delivery 2 is 1, 2, 13 and 14. The rest show only what their effect shows: a cloud,
  a wall, a falling meteor, a mark or a number on the target.
- Client arm 0x8b, `L05320`. It builds one flying record at x = cell x * 256 + 128 and y = cell y * 256 + 128 with the third coordinate 0
  (`L24076..L24077`). The ground height comes from the record's cell (`ANIM-177`). The structure's middle, its Position and its height are not read.
- Fire Arrow and Lightning go to the target unit; Fire Ball goes to the target's cell at the moment of the cast (`MAGIC-288`).
- Sound. The arm asks once for the sample of slot picture + 500 at the start point (`L13638..L13022`): slots 510, 512 and 534. It plays by
  the usual volume and place rules (`ANIM-314`).
- Animation. The message holds a cell, a picture, a target and a segment count, and no structure ID. The arm looks up no structure.
- `R0646` sends to every connected Player and tests no sight.
- Spell 14 goes through `R0269` and message 0x8c (`MAGIC-287`); see `MAGIC-863` for its fault.
- Pass, stated alike in the eight cards of this set. It runs in the sub-tick whose counter modulo 16 is 6 and takes the casters in the order of
  their entries in the map file. Candidates are the units of the world list, in the order they joined it, for which three things hold: the larger
  of |dx| and |dy| from the entry's cell to the unit's Position cell is at most the range byte; bit 0 of the relation cell in the row of the
  structure's owner and the column of the unit's owner is 0 for a Defensive spell and 1 for any other; the unit is not invisible. Each caster
  makes one target draw r (0 to 32767) per pass, with an empty list too, and takes candidate floor(r * n / 32768), counted from 0. With n = 0 it
  casts nothing and the pass goes on to the next caster. A cast draws once more, for the facing of its temporary actor, before the next caster
  draws (`AI-1578`, `AI-1579`, `AI-1580`, with their grades). A caster with no candidate sends no message.

**Confidence.** High for the message, the start point and the sound request. Medium that no structure animation goes with a cast: the builder, the wrapper, the
admission and the sender were read; the rest of the actor tick was read only at its call sites.

**Unknown.** Whether a player who does not see the cell sees the shot. Run: EN original, mission 120, structure in fog and a unit in range; capture ten frames after
message 0x8b.

**Extends.** `ANIM-314`, `MAGIC-287`, `MAGIC-288`, `ALM-361`.

**Amended.** By `ANIM-525`: the Unknown is narrowed. The shot is drawn with no fog test and the shroud pass then covers it; the frame itself was not captured.

## Flying spell pictures and the fog (EXP-0759)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-525 | ROM1: a flying spell picture is drawn with no fog or dark test, on any cell; the shroud pass, last in the painter, then covers it cell by cell: black over a never seen cell, darkened over a fogged one (Medium). | High / Medium | ✔ promoted | [EXP-0759](../experiments/EXP-0759-rom1-orders-1/EXP-0759.md) |

### ANIM-525

Windows `evidence/nav/r1-rom1/q9-*.txt`; censuses `q9-disp78.txt`, `q9-disp4c.txt`; the collection walk from EXP-0504
`evidence/draw/painter-collection.txt`.

- Arrival. The client arm of 0x8b (`L05320..L24171`) builds the record and asks for the sound with no read of the fog bits. The server
  sends the message to every player and tests no sight (`ANIM-491`).
- Draw. Phase 6 of the painter `R0379` walks the records at view `+0x9d4` and calls slot `+0x28` of each (`L10896..L22527`). The loop has
  no condition but the end of the list. For a projectile, table `L02587`, the slot is `R0556`. It reads the picture number, the
  position and the frame, and no visibility word.
- The unused test. The same table holds a fog test in slot `+0x4c`: `R0378` joins the four corner words of the record's own cell (`+0x34`, `+0x38`)
  and stores `+0x78` = 1 unless both bits 0xc000 are set. The map view calls this slot for its units (`L03069`). For the projectile list it
  calls slot `+0x3c` only (`L02474`). Neither the walk nor `R0556` reads `+0x78`.
- Cover. The shroud is phase 10, after every sprite (`TERR-FOG-142`). It darkens by the cells under the pixels, not by the cell of the shot or the caster:
  level 16 is exactly black (`TERR-FOG-084`).

**Confidence.** High for the walk, the slot and the draw routine, each read whole. Medium for the visible result: it is composed with the shroud claims,
and no frame was captured.

**Unknown.** The run of `ANIM-491` would show the frame.

**Extends.** `TERR-SPR-137`, `ANIM-WALKORDER-088`, `TERR-FOG-086`. **Amends.** `ANIM-491`: its Unknown.

## Object loop, effect heights and the Meteor sound (EXP-0762)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-549 | ROM1 map painter: the loop that reads a cell's object byte runs view rows -4..spanRows+7, columns spanCols+3 down to -4, with no map-size test. With the camera band it reads x 4..W-5 and y 4..H-1 (Medium for the band). | High / Medium | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |
| ANIM-550 | ROM1 projectile and burst pictures sit on the ground height at their point: four signed corner bytes, bilinear in 1/32 cell, each step cut toward zero. Area effects take the middle of the cell's top and bottom corner rows, unweighted. | High | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |
| ANIM-551 | ROM1 Meteor piece: the driver raises the phase first and then tests it against 8, so with the start value -1 the sound comes on the ninth step, phase 8 counted from 0: the first impact frame. | High | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |

### ANIM-549

Windows `evidence/nav/r1-rom1/q2-*.txt`. Painter `R0379`; map object `view+0x80`, its object plane `+0x14` (`L24244`).

- Rows start at -4 (`L24245`) and rise while they are below `view+0x68` + 8. Columns start at `view+0x64` + 3
  (`L24246..L24247`) and fall to -4 (`L24248`).
- The cell index is (row + `view+0x60`) * width + column + `view+0x5c`, stored at `L10297`. The loop compares neither number with the map
  size.
- The object byte is read at `L24249..L24250`. A zero ends the object part of the cell (`L24251`).
- A nonzero byte then meets the shroud cull `R1401` (`L02992`) and the clipping of the sprite calls. The loop reads more cells than it
  shows.
- Bounds. `SESS-VIEW-030` holds the camera origin in 8..dim-8-span. The least cell read is 8-4 = 4 on both axes; the greatest are
  W-8-span+span+3 = W-5 and H-8-span+span+7 = H-1. An object on columns 0..3 or W-4..W-1, or on rows 0..3, is never read.

**Confidence.** High for the loop limits, the index and the read. Medium for the map numbers: they add the band of `SESS-VIEW-030`,
which a map narrower than the view plus 16 cells does not satisfy.

**Unknown.** A map smaller than the view plus the band.

**Extends.** `TERR-217` (terrain routines: columns 8 to W minus 9, rows to H minus 5), `TERR-EDGE-026`, `TERR-SPR-141`.

### ANIM-550

Windows `evidence/nav/r1-rom1/q6-*.txt`, `r2-rom1/q6-site2.txt`. One class (table `L02587`) draws projectiles, bursts and other
transient pictures.

- Height. `R0614` reads the signed bytes h00, h10, h01, h11 of the map's height plane (map object `+0x10`) at the cell of the point, the
  cell to the right, the cell below and the one below right (`L24252..L24253`). fx and fy are (x >> 3) & 31 and (y >> 3) & 31.
- Formula: a = h00 + (h10-h00)*fx/32, b = h01 + (h11-h01)*fx/32, height = a + (b-a)*fy/32. Every division cuts toward zero (`cdq`, `and 0x1f`,
  `add`, `sar 5`). The result goes to `+0x68` (`L10635`).
- Draw. `R0556` takes y = `+0x54` - pictureHeight/2 - `+0x10` - `+0x68` (`L21983..L02851`); `+0x10` is the flight height. The Meteor's falling
  stamps add the offset of `ANIM-046`. The trail points of
  pictures 10 and 12 subtract the same `+0x68` (`L24254`), not a height of their own.
- Area effects. The painter calls `R0607` at `L02991` and `L02995` with x = column*32 + 16 and y = (`view+0xb8`[cell] +
  `view+0xbc`[cell]) / 2, cut toward zero. `R1818` fills `+0xb8` with the smaller screen row of the two top corners and `+0xbc` with the
  larger of the two bottom corners; a corner's row is row*32 minus its signed height byte (`L10243..L10245`).
  `R0607` subtracts half the picture's size and reads no height.
- So an area effect has one place per cell, and it uses two of the four corners.

**Confidence.** High: the four bodies are read whole and the reads are named instructions.

**Extends.** `ANIM-177`, `TERR-SPR-039`.

### ANIM-551

Windows `evidence/nav/r1-rom1/q7-*.txt`.

- Creation. The client message arm stores -1 in `+0x94` (`L02568`), the lifetime in `+0xa0` (`L02924`) and 1 in `+0x84`.
- Step. The driver `R0558` loads `+0x94`, adds 1 and stores it back (`L02831..L02832`). `edx` keeps the new value.
- Arm. Picture `0x33` goes to `L13623` through the tables `L02879` and `L03000`. It stores the new value as the drawn phase `+0x70`
  (`L02883`) and compares it with 8 (`L24255`). When equal it takes the sample `[[L01636]+0x89c]` and plays it
  at the piece's place (`L12972`, `L13030`). A zero sample pointer plays nothing.
- Steps 1 to 9 give the phases 0 to 8. The falling stamps are phases 0..7 and the impact frames 8..15 (`ANIM-046`).

**Confidence.** High: the start value, the increment, the store and the test are in one chain of named instructions.

**Extends.** `ANIM-046`.

## Minimap light, shroud columns and graphics options (EXP-0765)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-573 | ROM1 minimap terrain is darkened per cell by 96 minus a quarter of the sum of the cell's four corner light bytes, the same at every scale. At half a pixel per cell only the first cell of each 2x2 block counts. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| ANIM-574 | ROM1 shroud and ground light are drawn in 32 columns per cell. Column k holds left + k/32 of the difference, so the right corner's value is never reached; down a column the first pixel takes the top value. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| ANIM-575 | ROM1 options off, at guards found (Medium that complete): Shadows drops all shadows; Lighting cell light, water glow; Animation holds water, scenery, buildings on frame 0; Smoothing drops overlays, not ghost's nor sack shadow's. | High / Medium | ✔ promoted (amended) | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |

### ANIM-573

Windows `evidence/nav/r1-rom1/q9-*.txt`. Builder `R2203`, sum at `L24379..L24380`.

- Bytes of the static light plane: (c,r), (c+1,r), (c,r+1), (c+1,r+1). The quotient is cut toward zero.
- Scales of 4, 2 and 1 pixel per cell read every cell. The half scale steps two cells and reads the four corners of the block's first cell, not of the block.

**Confidence.** High: the builder is read to its end.

**Extends.** `MISSION-083`.

### ANIM-574

Windows `evidence/nav/r1-rom1/q10-*.txt`. Shroud `R1509`, light `R1507`.

- Shroud: for each edge the value starts at left * `0x20000` and grows by (right - left) * `0x1000` per column, k = 0..31.
- Down the column the step is (bottom - top) / H, cut toward zero, with H the column height before clipping. The first pixel is the top value plus half a level, and the
  level is the whole part.
- The four corner levels are the arguments in the order top left, top right, bottom left, bottom right.
- Light: start left * `0x200`, step (right - left) * 16, then plus `0x100`, whole level by the mask `0xfffffe00`. The source row advances by `0x200000` / H.

**Confidence.** High: both loops are read to their ends.

**Extends.** `ANIM-549`.

### ANIM-575

Windows `evidence/nav/r2-rom1/q18-*.txt`.

- Shadows `[L06416]`, seven tests in the painter `R0379`: structures (`L10889`), sacks and ground objects (`L10891`, `L10892`), units (`L10893`), static
  objects (`L10833`) and their overlay (`L10894`), flyers (`L10895`). The bodies stay.
- Lighting `[L06417]`: no redraw of lit cells (`L24381`), no glow sprite over water (`L13429`), no light bytes (`R1095`), no structure light (`R2310`).
- Animation `[L05659]`: water classes 8..11 take phase 0, static objects and structures frame 0. Units and projectiles go on stepping.
- Smoothing `[L04367]`: no `b` sheet for structures, bridges, sacks, static objects and units. Class `0x45` (Ghost) keeps its overlay.
- The Game Options commit stores Lighting 0 when Animation is 0 (`L06432`).

**Confidence.** High for each guarded branch. Medium that the list of effects is complete: it rests on the absolute-operand census of `MENU-319`.

**Unknown.** Native pixels.

**Extends.** `MENU-319`, `TOWN-GRAPHICS-459`, `TERR-SPR-144`, `TERR-ANIM-009`, `TERR-LIGHT-285`.

**Amended.** EXP-0815. The b sheet of a sack's shadow is not under Smoothing. `R1796` draws both shadow sheets with no test of `[L04367]` (`ITEM-410`); the sack's picture `R1795` tests it (`L27982`). The shadow passes of structures (`L10834`), of units and fliers (`L04366`, `L10981`) and of static objects (`L27983`) test it. The shadow slots of bridges, the base class and shots are empty. So with Smoothing off only a sack's shadow keeps its second sheet. High: all nine drawable tables and the 19 uses of the word are read.

## Altitude of a projectile record (EXP-0763)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-561 | ROM1: z moves by (aim z - z) / steps left and lifts the picture. Start z is 0 but for picture 60's second record, aim z the target's or caster's height ("every producer": Medium). A flyer is made at 16; its state message sets 0 (High). | High / Medium | ✔ promoted (amended) | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md), [EXP-0808](../experiments/EXP-0808-gaps-town/), [EXP-0774](../experiments/EXP-0774-rom1-runs-5/EXP-0774.md), [EXP-0812](../experiments/EXP-0812-rom1-runs-6/EXP-0812.md) |

### ANIM-561

Windows `evidence/nav/r3/q13-*.txt`, `r3/q14-ctor.txt`, `r6/q13-draw.txt`.

- Step. The driver `R0558` divides the three differences by the steps left `+0xa0` and adds the parts in the travel arm (`L24382..L05579`) and in the arm
  of picture 0x33.
- Aim. When the target id is found, the driver copies the target's `+0x58`, `+0x5c` and `+0x10` into aim x, y and z (`L16519..L02826`).
- Arrival. The record ends when `+0xa0` is 0 (`L02817`). No compare of positions is made.
- Snap. Pictures 0x14 and 0x1e and the bolt pictures take aim x and y. They leave z alone.
- Picture. The draw `R0556` uses screen y minus half the picture minus z minus the ground height `+0x68` (`L02846..L02851`). The bolt builder `R1089` does
  the same. The dirty rectangle of the driver's start uses
  `+0x50`, `+0x54` and `+0x68` and no z.
- Producers. The three message arms store 0 in z and copy it to aim z (`L24383`, `L24077`, `L24384`). The shot and the cast maker store no z, so the constructor's 0
  stands. The cast maker takes aim z from the caster or the target. The second record of picture 60 takes z from its own aim z.
- So z is not 0 only when a drawable's height `+0x10` is not 0.

**Confidence.** High for the step, the aim, the end, the draw, the producers in the windows, the 16 of the flyer's constructor and the 0 of the state arm. Medium for "every producer" and for no message with a height above 0: a call or a record through a pointer is outside the search.

**Unknown.** A height above 0 given through an indirect call of slot `+0x54` of the tables `L02468` and `L02585`; none was found.

**Extends.** `MAGIC-713`, `ANIM-144`, `ANIM-149`, `SAV-1857`, `SAV-1823`.

**Amended.** EXP-0808 Q22. The flyer's constructor `R0594` stores height 16 (`L17132`); the state arm, which makes it, stores 0 for every unit whether or not the mask has a point (`L16034`). The placement call at `L04897`, also 0, is that of a sack. The two calls of slot `+0x54` for a unit (`HERO-329`: `L25199`, `L25200`) pass 0 as height. So no movement message was found that lifts a target, a flyer included.

**Amended.** EXP-0774. Seen in play (EN, launch 5, mission 100, six bats). Height `+0x10` is 16 when the constructor returns, in all six, and 0 in every later reading: the first later reading
was 17 s after the constructor, and more followed for some 100 s. All 157 other drawables have 0. In a picture two standing bats have the middle of the health bar 20 pixels above the ground point of their
cell, their highest pixel 13 above it and their lowest 3 to 4 below it. So a standing flyer is drawn at the ground, not 16 pixels above it. No shadow could be told from the ground in that picture.

**Unknown.** The same while a flyer moves, its shadow, and a shot that reaches it: the bats died before a picture in two attempts.

**Amended.** EXP-0812: `ANIM-770` answers this Unknown in part, for moving bats: height 0 in motion and in every logged call of the shot driver. The shadow was seen on standing bats only.

## When the place of an area effect is worked out (EXP-0773)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-591 | ROM1: the place of a cell's area-effect picture is worked out at every draw from the corner rows, and these are rebuilt before every paint of the view. The effect stores no place, so a changed ground height moves it at once. | High | ✔ promoted | [EXP-0773](../experiments/EXP-0773-left-rows-1/) |

### ANIM-591

Windows `evidence/nav/r1-rom1/q20-*.txt`.

- The painter `R0379` calls `R0607` at two sites, `L02991` and `L02995`. Each works out x = column*32 + 16 and y = half the sum of the
  cell's top and bottom corner rows just before the call. The two are the only calls (rel32 census).
- The corner rows come from `R1818`, which has one call, `L14410`, in the same painter. No test stands before it, so it runs in every paint.
- `R0607` subtracts half the picture's size and draws. It stores nothing in the cell or in the effect.
- The frame is worked out in the same call from the view's counter and the cell, as `ANIM-AREAPHASE-029` states.

**Confidence.** High: the two sites, the single call of the rebuild and the draw routine are read whole.

**Unknown.** Nothing the question asks.

**Extends.** `ANIM-550`, `ANIM-AREAOFFSET-030`.

## Runs of the original, set 4 (EXP-0768)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-586 | EN run: a man who fell cried once with kind 3; while he lay, the observed loss steps and the rises after a write of 60 called kind 2 (one man). A Heal that raised him at once gave no second cry. | High / Medium | ✔ promoted (amended) | [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md), [EXP-0820](../experiments/EXP-0820-rom1-runs-10/EXP-0820.md), [EXP-0824](../experiments/EXP-0824-rom1-runs-12/) |

### ANIM-586

Launch 9, mission 141, a companion of 380. The falls were writes of his health. Rows Q12 of `evidence/runs/readings-c.tsv`. Party from a save the original wrote
after loading a save of another program; party values are not facts of the original. This covers the mage and the companion of 380.

- Fall to -9 with a mage near: `R0575` with kind 3 (caller `L24819`), a Heal 0.6 s later, he stands with 55; six more heals, no call.
- Fall to -3 with no healer: kind 3; health -4 at 1.1 s and kind 2 (caller `L24820`); -1 written, no call; -2 and kind 2.
- Health written to 60 while he lies: he stays down, his health rises by 22 or 23 every 2 s (83, 106, 128, 151), and each step calls kind 2.
- A Heal too small to raise a man was not made.

**Confidence.** High that kind 2 is the hurt voice and 3 the death voice (`ANIM-094`). Medium for the rule: one man, one run.

**Unknown.** Whether each call is heard: the recordings were not separated from the music. A Heal too small to raise him, which the question asks for, was not
made. The source of the rises of 22 or 23 every 2 s was not logged, nor was it read what lets him stand (55 after a Heal stood; 151 after a write lay).

**Amended.** EXP-0820: a Heal whose gift was written to 0 was made. A standing wounded man (health written: 100 and -3): no movement of his figure and no voice; the blue sparks come. A man lying at -3: at each Heal the end of the fall is replayed and kind 2 is called; of Heals 0.8 s apart the second and third replay anew, and the voice sounds only when 1500 ms have passed since the last one (`ANIM-765`, `ANIM-095`). By the read, a wounded man who passes the arm's exits gets at least 1 (`MAGIC-1147`). The Unknown about a Heal too small to raise him is closed for a written gift of 0.

**Extends.** `ANIM-094`.

**Amended.** EXP-0824: a gift written to 2, four Heals 0.7 to 0.8 s apart on a man at -9. He rises by 2 a Heal, loses 1 in between, and lies. Each Heal and each loss sets the end of the fall again and calls kind 2; the fall itself called kind 3 once and it is not called again.
Kind 2 sounded at the first Heal and at the third, 1.51 s later; the four calls between and after were silent. The Heal's own sound (`L28095`) played at each of the four. Table `evidence/runs/q3-small.tsv` of the experiment.

## The point of a loaded walker; the order of an equipment change (EXP-0778)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-601 | ROM1: after a LOAD in mid-step the unit is drawn still at the centre of the cell the step ends in until its next step starts there. Each frame copies point +0x08/+0x0c; no message found corrects the rest of the step (Medium). | High / Medium | ● active (branch candidate) | [EXP-0778](../experiments/EXP-0778-last-reads-1/) |
| ANIM-602 | ROM1: equipment command, unit walk (a running strike or cast may release), flush and client class change run in this order in one step. A server release can fall between; a client shot on the local path cannot (Medium: delivery). | High / Medium / Unknown | ● active (branch candidate, amended) | [EXP-0778](../experiments/EXP-0778-last-reads-1/), [EXP-0820](../experiments/EXP-0820-rom1-runs-10/EXP-0820.md) |

### ANIM-601

Windows `q3-*` of `evidence/windows.tsv`.

- **First point.** The entry message gives a unit off its centre the centre of the cell in mover word `+0x06` (`L23229..L09197`, `SESSION-213`). The start of a step stores its destination
  there (`R0054`). So the point is the end of the step, ahead of the unit.
- **Each frame.** The driver `R0548` tests the run counter `+0xa0`. At 0 it copies `+0x08/+0x0c` to the drawn point `+0x28/+0x2c` and clears `+0x74`. Action `+0x84` stays 0; clock `+0x94` only
  turns the idle picture. Neither moves the point.
- **The simulation goes on.** The unit walks the rest of its step (`R0178`, `R0039`, `R0047`). The sender of the step message, `R0550`, is called after the executor. It sends 0x6b only when the
  position changed and both sub-cell bytes were 0x80 before the call, that is, for a step that starts at a centre. In the rest of a loaded step it sends nothing.
- **Arrival.** `R0039` sends nothing at the end of a step, except the full state of a unit of order type 0x1a that is moved to another place.
- **Then.** At the centre the unit stands where it is drawn. The next step sends 0x6b, and the drawable runs from the same point. A full state message in between gives the same centre.

So the player should see no jump (Medium): the unit waits at the end of its step until the simulation has caught up.

**Confidence.** High for the driver, the sender's test and the end of the step. Medium for "no message": other senders of a state with the position bit during these steps were not counted.

**Unknown.** The turn message 0x6d in that time: the sender sends it only when the position did not change.

**Amends.** `SESSION-213`: its Unknown on the later frames. **Extends.** `ANIM-194`, `ANIM-195`, `ANIM-327`, `SAV-1119`.

### ANIM-602

Windows `q4-*` of `evidence/windows.tsv`.

| Order in one timer step | What |
|---|---|
| 1 | command drain: the item moves, the weapon's fields change, the equipment message is queued |
| 2 | effect and structure pass |
| 3 | unit walk: a strike or cast already running can reach its release here |
| 4 | flush of the queue to the local client |
| 5 | client dispatcher: field message, then equipment message, then the new class |
| 6 | presentation tick 0x401: the client's own shot or cast picture |

- **No stop.** The item-move arm (`L24826..L03270`) and the weapon attach `R0850` store none of the unit's action words, and the arm does not call the cancel routine `R0014` that
  the group commands call. A wind-up goes on.
- **First release.** It can therefore come in the unit walk of the same step, with the new weapon's fields on the server, before the client has the new class. The client's picture of that release is made
  in part 6, so it has the new class.
- **Without the world step** (`R0192`, a paused session) the drain and the flush run and the walk does not.
- **Person placed by the map.** The entry of a player sends him every unit of the world list and the dead list with all mask bits (`L03114`). That is the field message and the equipment message in one
  call. So on the local path the drawable has the class of its equipment before the first presentation tick after the entry.

**Confidence.** High for the server order and the missing stop. Medium for the client's handling in the same step, and so for no client shot in between (`ANIM-121`). Medium for the placed person: a message sent before the entry with a smaller mask was not excluded; the full one follows it. The delivery is that of
`ANIM-121`.

**Unknown.** The socket path: the delay between 4 and 5 there. Run: two machines, a bow-armed hero on the second, put on a sword during the wind-up; log the message and the class at the shot.

**Amended.** EXP-0820: the placed person was seen in one entry of mission 100. At the first paint, sub-tick 1, the drawable has class 0x18, that of her staff, though it was built with 0x23 (`ANIM-797`).

**Amends.** `MISSION-108`: which server production can fall between. `MAGIC-426`: the first message of a person placed by the map. **Extends.** `HERO-189`, `ANIM-113`, `ANIM-121`, `MAGIC-938`.

## Network records, coder and confirmation (EXP-0780)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-607 | ROM1: the host takes 2 connections on serial and modem, 16 otherwise. Over DirectPlay without guaranteed delivery each packet is resent until confirmed; a peer whose oldest packet waits over 3 s (modem 10 s) is dropped. No count limit. | High / Medium | ● active (amended, branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |
| ANIM-608 | ROM1's byte coder, which play does not use (SESSION-373, Medium), gives every byte value a code. With equal tables on both sides a block of up to 2024 bytes comes back exact; codes longer than 32 bits were not examined. | High / Unknown | ● active (branch candidate, amended) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |
| ANIM-609 | ROM1: a text record holds its length in one byte: of 256 + k characters the first k + 1 arrive. The chat line is three rows wrapped by pixel width, no byte count; narrow letters give 465 at 640x480 (High), so it can lose its end (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md), [EXP-0808](../experiments/EXP-0808-gaps-town/) |
| ANIM-610 | ROM1: no network record carries its total length. The kind byte fixes it, 1 to 45 bytes, or names a record that counts its own list. An unknown kind is taken as one byte, and the bytes after it are read as the next record. | High | ● active (branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |

### ANIM-607

Windows `q11-*` of `evidence/windows.tsv`. A network answer in this ledger because the session range is used up.

- **Limit.** The opener `L24838` gets 2 from the serial and modem pages and 16 from the three other callers. When DirectPlay's driver allows fewer, the count kept beside it is lowered (`L02814`).
- **One too many over TCP.** The accept thread `L13593` closes the new socket at once. The joining player waits 15 s and gets "Server does not respond." (`SESSION-376`).
- **Confirmation.** It is used when the driver does not promise delivery. Each packet has a number. The sender keeps it until 8 bytes of confirmation come and sends it again after the driver's delay (1000 ms for a modem).
- **Drop.** The test is the age of the oldest unconfirmed packet: 3000 ms, for a modem at least 10000 ms. The number of unconfirmed packets has no limit.
- **Order.** A packet that comes too early waits in a list until the missing one arrives.
- **Busy driver.** A send that DirectPlay answers with "busy" is tried again every 10 ms without end.
- **Other drivers** and own TCP/IP send each packet once.

**Confidence.** High for the limits, the resend and the drop. Medium that the 2 and 16 count clients only and not the host himself: the count's first use was not read.

**Unknown.** Which DirectPlay drivers of a current Windows promise delivery.

**Extends.** `ANIM-121`, `MENU-556`.

**Amended.** `ANIM-705`: the driver's delay is the latency DirectPlay reports for it. The drop time stays at 10000 ms after a modem, and the option `-waitforever` switches the drop off for a joining client.

### ANIM-608

Windows `q2-*` of `evidence/windows.tsv`. A network answer in this ledger because the session range is used up.

- **Tables.** 256 counts, each raised by 1, so no byte is without a code.
- **Tree.** The bytes are sorted by falling count and put one by one into a binary tree, each time at the lighter side (`L24839`). This is not the usual optimal construction, so a coder built the usual way makes other codes.
- **Bits.** The first child is 1, the second 0; the first step goes to the lowest bit (`L24840`).
- **Block.** Bits fill 32-bit words from the lowest bit; the byte length is rounded up. The packet head carries the exact count of coded bits, and the decoder stops there, so the padding bits give no extra byte. It writes at most 2024 bytes.
- **Too much data.** A decoded count above 2024 makes the receiver drop the packet.
- The sender takes the coded form only when it is shorter than the plain one (`L02449`).

**Confidence.** High for the tables, the tree, the bit order and the round trip at codes of up to 32 bits: coder and decoder walk the same tree. The files that would hold the counts are not in the installs, so no real table was tried.

**Unknown.** Codes longer than 32 bits. They need very uneven counts.

**Extends.** `SESSION-373`.

**Amended.** `ANIM-700` settles the long codes: none passes 32 bits while the sums stay below 2^31, and a code of exactly 32 bits at the start of a word spoils the block. The round trip holds for codes of up to 31 bits.

### ANIM-609

Windows `q8-*` of `evidence/windows.tsv`. A network answer in this ledger because the session range is used up.

- **Sender** (`L24841`). It stores the text's length modulo 256 and sends that many bytes plus 7: kind, number (4 bytes), length byte, text, end mark.
- **Reader** (`L02440`). It reads 5 bytes, then length plus 1. It writes no end mark of its own.
- **Result.** With 255 characters the end mark is the last byte sent. With 256 the length byte is 0 and one character arrives. The rest of the string is what the receiver's one text buffer held before.
- **The stream stays in step**: sender and reader agree on the count, so the next record is read right.
- **Users.** The kinds are 0x06, 0x07, 0x08, 0x0c, 0x49, 0x91 (chat and notices), 0x96 (player), 0xae. The fillers read copy the text without a bound into 1024 bytes of space.

**Confidence.** High for both routines, the lengths and the width rule with the shipped font. Medium for a real chat line: nothing was run.

**Unknown.** Nothing the question asks.

**Extends.** `SESS-349`, `MENU-099`, `MENU-087`.

**Amended.** EXP-0808 Q25. The in-play edit takes a byte while the current row plus an underscore is narrower than the screen less 160 pixels. It holds two stored rows and a current row; Enter joins them. In font 1 of both installs a full stop is 3 pixels with its gap, an `e` 8, a `W` 16. Repeated, they fill 465, 174 and 87 bytes at 640x480 and 849, 318 and 159 at 1024x768 (`evidence/chatline.tsv`). So ordinary text can pass 255 bytes only on a wide screen. A single tilde before a different byte costs no width.

### ANIM-610

Windows `q15-*` of `evidence/windows.tsv`. A network answer in this ledger because the session range is used up. Lengths include the kind byte.

| Length | Kinds |
|---|---|
| 1 | 0x03, 0x05, 0x09, 0x0a, 0x4a, 0x83, 0xaf, 0xb7, 0xb8, 0xbf, 0xc0 |
| 3 | 0x32, 0x33, 0x34, 0x35, 0x36 |
| 4 | 0x88, 0x89 |
| 5 | 0x0e, 0x64, 0x6b, 0x6d, 0x71, 0x73 |
| 8 | 0x86, 0x8b |
| 9 | 0x04, 0x0b, 0x23, 0x37, 0x3d, 0x3e, 0x3f, 0x40, 0x46, 0x48, 0x65, 0x67, 0x6a, 0x72, 0x74, 0x7a, 0x84, 0x92, 0x97, 0xaa, 0xab, 0xac, 0xad, 0xb4, 0xb5, 0xb6 |
| 10 | 0x22 |
| 11 | 0x82 |
| 19 | 0x87 |
| 27 | 0x9c |
| 45 | 0x02 |
| 10 + 2 per unit | 0x14, 0x16, 0x17, 0x18, 0x19, 0x1a, 0x1b, 0x1c, 0x1d, 0x1e, 0x1f, 0x21, 0x24, 0x25, 0x26 |
| 7 + text length | 0x06, 0x07, 0x08, 0x0c, 0x49, 0x91, 0x96, 0xae |
| 5 + 2 per word | 0x38, 0x45, 0x8a, 0x8c, 0x9b, 0xb9, 0xba, 0xbe |
| 10 + byte length | 0x76, 0x77, 0x78 |
| 3 + mask bytes + fields | 0x6c, 0x6e, 0x6f, 0x70 (`UNIT-802`) |

- **Choice.** `L02428` takes the kind byte, picks one of 21 record objects and lets it read the rest. Kinds 0x02 to 0xc0 have a table entry.
- **Unknown kind.** The routine builds the line "Drv: unknown cmd type!" and hands out the one-byte record. Nothing is skipped, so the bytes that follow are read as kinds of their own.
- **Unused forms.** A record of 159 bytes and a record with a byte count have readers but no kind.

**Confidence.** High. The table is computed from the routine's jump table, the constructors and the length routine of each class.

**Unknown.** Nothing the question asks. Where the line "Drv: unknown cmd type!" goes was not read.

**Extends.** `SESS-248`, `ANIM-129`.

## Ten named questions about the first game (EXP-0784)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-631 | ROM1: a burst (projectile record with picture 13) passes no sight or fog test, for nobody: the server sends message 0x86 to every connected player, the client stores it as a record of the local player, and the draw reads no visibility word. | High / Medium | ● active (branch candidate) | [EXP-0784](../experiments/EXP-0784-last-rows-rom1/) |

### ANIM-631

Windows `q5-*` of `evidence/windows.tsv`.

- **Draw.** Slot `R0556` of the table `L02587` picks an arm by the picture. Picture 13 has the common arm `L13612`. The routine, read whole, tests no fog bit, no unit and no owner. The walk of the painter has no condition either (`ANIM-525`).
- **Sender.** `R0635` builds message 0x86 for an area effect; `R0646` sends it to each player whose byte `+0x3f` is not 0. No cell of the plane of sight is read.
- **Client.** The arm `L03098` tests bit 0 of the picture number, the count of the pictures and that the table has the entry. It writes `view+0x9b4`, the local player, as the record's owner and 1 at `+0x84`, and adds the record to `view+0x9d4`.
- **What a player sees.** The shroud is drawn last and covers the picture cell by cell (`ANIM-525`).

**Confidence.** High for the three routines. Medium for the frame a player sees. Other senders of 0x86 and other makers of a record with picture 13 were not searched (Medium).

**Unknown.** The meaning of the player's byte `+0x3f` was not read here; "connected" is Medium.

**Extends.** `ANIM-525`, `ANIM-491`.

## Unread routines of the client, third part (EXP-0785)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-635 | ROM1 damage numerals: no limit of number. They are drawn oldest first; each leaves 1000 ms of wall clock after its start, at a paint, even while the world stands. A map change or a LOAD drops all. One of a deleted unit runs on (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/) |

### ANIM-635

Windows `q2-*` of `evidence/windows.tsv` (plan r2).

- **Adding.** `R0568` adds to a live record of the same victim or puts a new record of 0x24 bytes at the end of the list `+0x3f3c`. The list grows by an eighth of its length, at least 4 and at most 0x400 records at a time. No
  compare bounds the count.
- **Order.** The paint (`L02674`) calls `R0570`, which goes from index 0 up. A later numeral is drawn over an earlier one. A removal closes the gap and keeps the order.
- **End.** The same walk removes a record when more than 1000 ms by `timeGetTime` have gone since its start (`L14584`). The movement is another routine, `R0569`, called from the 0x401 pass (`L02671`).
- **World stopped.** Without 0x401 passes a numeral stands in the air and still vanishes after its second, as long as the paint runs.
- **Map change and LOAD.** Both resets of the map view set the count to 0 (`L25096`, reached from `L25097` and `L25098`). None goes on to the next map.
- **Deleted victim.** The record keeps a pointer to its unit. No routine that removes the records of one unit was found.

**Confidence.** High for the growth, the order, the second and the two resets. Medium that a numeral of a deleted unit runs on: the sites of the list were searched by displacement and by immediate.

**Unknown.** What a record does whose unit was deleted within its second.

**Extends.** `ANIM-071`.

**Amended.** By `ANIM-725`: the number of a deleted unit goes on reading the unit's freed memory at each paint until its second is over.

## Unread routines of the client, fourth part (EXP-0788)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-650 | ROM1 picture kinds share one drawing table with empty slots: 16-colour sprites lack three draws, bitmaps lack two, sprites lack the row flip. The four flip calls found are for 64K bitmaps. Whether a draw call meets an empty slot: Unknown. | High / Unknown | ● active (branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/) |
| ANIM-651 | ROM1: deleting a picture frees its frame table, pixel buffer (with a palette held in it) and shade table. A copy of a 256-colour sprite keeps a palette address in the source buffer. Whether each screen deletes its pictures: not read. | High / Unknown | ● active (amended, branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/), [EXP-0805](../experiments/EXP-0805-families-a/) |

### ANIM-650

Windows `q3-*` of `evidence/windows.tsv` (plan r3). Class tables `L25099`, `L10048`, `L04339`, `L07521`, `L11667`, `L09601`.

| Slot | Base | 16-colour sprite | 256-colour and alpha sprite | 64K bitmap | 256-colour bitmap |
|---|---|---|---|---|---|
| `+0x14` | nothing | nothing | draws | nothing | nothing |
| `+0x18` | nothing | nothing | draws | draws | draws |
| `+0x1c` | nothing | nothing | draws | nothing | nothing |
| `+0x2c` row flip | nothing | nothing | nothing | flips | flips |
| `+0x30` bytes for a pixel | 2 | 2 | 2 | 2 | 1 |
| `+0x34` | no entry | draws | draws | draws | draws |
| `+0x38` | no entry | no entry | draws | draws | draws |
| `+0x3c` | no entry | no entry | draws | draws | no entry |

- An empty slot is a bare return. A request there shows nothing and raises nothing.
- The row flip is asked at `L23737`, `L23740`, `L23741` and `L23739`, each time for a picture made as a 64K bitmap.
- A 16-colour sprite can be drawn through `+0x34` only. The table of this class ends there; the next words belong to another table.

**Confidence.** High for the tables and the bodies.

**Unknown.** Whether one of the calls of `+0x14` (about 40 places) or of `+0x18` (about 130) reaches an empty slot. The class of the picture at each place was not read. Run: EN original under a debugger, breakpoints on `R2353`,
`R1857` and `L25100`; pass through all menus, one mission and the town; note the callers.

**Extends.** `TEXT-065`.

### ANIM-651

Windows `q4-*` of `evidence/windows.tsv` (plan r4).

- **One body.** The destructors of the base, the 16-colour, the 256-colour, the alpha sprite and both bitmaps all end in `R1690`. It frees the frame table `+0xc`, the pixels `+0x10` and the shade table `+0x1c`.
- **Loaders.** The readers `R0753`, `R1176`, `R1152` and the maker of an empty bitmap `R0744` store memory of their own in these three fields only.
- **Copies.** `L08013` allocates new frame, pixel and shade buffers. It copies the palette word `+0x20` as it is, so the copy's palette address points into the source's buffer. Its one caller is `R1829`.
- **Palette.** The field `+0x20` is an address and is never freed by itself. The readers `R0753` and `R1152` point it into the picture's own pixel buffer, so that palette goes with the pixels; `R1176` and `R0744` store 0.
  A palette of another owner is not freed here.
- **Windows bitmaps.** The four small wrappers at `L25101` to `L25102` give their Windows object back when they end.

**Confidence.** High: one body, its callers in the image and the stores of the loaders.

**Unknown.** Whether every screen deletes every picture it opened. Run: EN original, note the memory of the process; open and close the hall of fame and the credits 20 times each; compare.

**Extends.** `UNIT-831`, `TOWN-842`.

**Amended.** EXP-0805 adds the following ROM1 entry points. The five derived cleanup entries jump directly to R1690. Deleting wrappers run cleanup before testing their low flag bit.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L26935 | Run L26936, then delete self on bit 0 | 0 | 597378+0x4 |
| L26936 | 597378 calls R1817, restores L00575 | 3 (L26935) | - |
| L26937 | Run R1690, then delete self on bit 0 | 0 | 597390+0x4 |
| L26938 | Start with L00575, call R1364 on +0x14, install 597390 | 5 (R0753) | - |
| L26939 | Run L26940, then delete self on bit 0 | 0 | L10048+0x4 |
| L26940 | Forward to R1690 for CSprite16 | 1 (L26939) | - |
| L26941 | Forward to R1690 from R1830 | 1 (R1830) | - |
| L26942 | Run 429510, then delete self on bit 0 | 0 | 597460+0x4 |
| L26943 | Forward to R1690 for CBmp64k | 1 (L26942) | - |
| L26944 | Run L26945, then delete self on bit 0 | 0 | L09601+0x4 |
| L26945 | Forward to R1690 for table L09601 | 1 (L26944) | - |
| L26946 | Table L09601 returns first dword through +0x10, pops one argument | 0 | L09601+0x20 |
| L26947 | Run L26948, then delete self on bit 0 | 0 | L07521+0x4 |
| L26948 | Forward to R1690 for CA16 | 1 (L26947) | - |
| L26949 | Install L26950, call L26951, restore L00575 | 1 (L25101) | - |
| L26952 | Run L25102, then delete self on bit 0 | 0 | L26950+0x4 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The tail destinations match and the wrapper calls precede the flag tests. The common target does not identify the lifetime of every screen.

## Unread routines of the client, sixth part (EXP-0792)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-670 | ROM1: of bodies in one draw plane on one cell one is drawn, the last written: the higher group (id/16 modulo 17), in a group the older. A stage-1 body is in the living units' plane, not in that of later corpses (in play: Medium). | High / Medium | ● active (branch candidate) | [EXP-0792](../experiments/EXP-0792-unread-j/) |

### ANIM-670

Windows `q7-*` of `evidence/windows.tsv` (plan r7).

- **One place.** Each plane has one pointer per cell: units of stage below 2 without bit `+0x18c` 0x80 (the living, and a body of stage 1), units of stage 2 or more or with that bit (`ANIM-330`), flyers, sacks and structures. The writer `R0613` stores without a look at the former value.
- **Order.** The rebuild `R1657` goes through the table of things at each new picture: groups 0 to 16, each chain from its head (`L17338..L25103`). A new thing becomes the head (`ANIM-449`), so the oldest of a chain writes last.
- **Drawing.** The painter `R0379` takes units, corpses, sacks and structures from these planes alone (`L25104..L25105`, `L25106..L25107`). A thing whose pointer was replaced gets neither body nor shadow.
- **No lasting harm.** The planes are cleared and filled again for each picture. When the drawn one goes, the other appears.
- **Living and dead.** A body of stage 2 or more stands in another plane than a living unit and hides nothing by this rule. A body of stage 1 shares the living units' plane. A body of stage 1 and one of stage 2 on one cell are both drawn.

**Confidence.** High for the store, the order and the painter. Medium for corpses on one cell as a case of play: the server lets a cell go after the dying time (`HERO-DEATH-026`), and nothing was run. Medium for the group number 17 (`ANIM-449`).

**Unknown.** The sight. Run: EN original, kill two enemies one after the other on the same cell, wait until both bodies have left the first stage of death, look at the ground, then wait until one of them is gone.

**Amends.** `ANIM-REGISTER-083`: its Unknown on the last writer.

**Extends.** `ANIM-449`, `ANIM-330`.

## Unread routines at L06464 to L25849 (EXP-0798)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-700 | ROM1's byte coder: no code passes 32 bits while the sums of the counts stay below 2^31. A code of exactly 32 bits already spoils the block when it starts a new word, and it needs counts of about 2^31 bytes in all. | High | ● active (branch candidate) | [EXP-0798](../experiments/EXP-0798-unread-p/) |

### ANIM-700

Windows `q9-*` of `evidence/windows.tsv`; census `q9-callers`; model `coder.py`, which follows the sorted counts, the tree, the codes, the packer and the unpacker and prints the table below.

| Counts | Longest code | Blocks of 25 bytes that come back changed |
|---|---|---|
| all 0 | 8 | 0 of 256 |
| powers of two from 2^29 down | 30 | 0 of 256 |
| powers of two from 2^30 down | 31 | 0 of 256 |
| 232 times 2^23 down to 232, the rest 0 | 32 | 211 of 256 |
| 3000 drawn tables with sums past 2^31, the worst | 33 | 42 of 256 |

- **Tree.** The byte values go in by falling count, each to the side that is lighter so far (`L24839`). So a part of the tree weighs at least twice its own part below it, less the last value put in. From this a code of d bits needs a sum of at least 2^(d-2) + 1 on its side of the root and about twice that in all. That sum is a number of 32 bits
  with a sign: for 33 bits it would have to pass 2^31.
- **Codes.** `L24840` keeps the code in 32 bits. A code of 33 bits loses its first bit.
- **Packer.** `L25850` puts the part of a code that does not fit into the next word by shifting it right by 32 less the place. For a code of 32 bits at the start of a word that is a shift by 32, which the processor takes as 0. The next word then starts with the code again instead of 0, and the values after it are
  mixed with it.
- **Unpacker.** `L25851` walks the tree bit by bit and has no limit of its own.
- **In play** the coder is not used (`SESSION-373`), and neither install has a file of counts.

**Confidence.** High for the routines, the bound and the two faults.

**Unknown.** Nothing the question asks.

**Amends.** `ANIM-608`. **Extends.** `SESSION-373`.

## Unread routines at L15031 to L15278 (EXP-0799)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-705 | ROM1 over DirectPlay without guaranteed delivery: a packet is sent again after the latency the driver reports, 1 s for a modem; no answer time is measured. The option `-waitforever` turns the drop off for a joining client. | High | ● active (branch candidate) | [EXP-0799](../experiments/EXP-0799-unread-q/) |

### ANIM-705

Windows `q3-*` and `q2-R1323` of `evidence/windows.tsv`; censuses `q2-disp-c0`, `q2-disp-3c8`, `q3-abs-L17965`; text `q3-asc-L17963`. A network answer: it stands here beside `ANIM-607`, which it completes.

- **Delay.** `L25852` (client) and `L02814` (host) ask DirectPlay for its abilities, a structure of 0x28 bytes. The flag 0x40 in it means guaranteed delivery. The reported latency goes into the connection's `+0xc0`; for a modem 1000 is written instead.
- **First sending.** A new packet is due at once.
- **Again.** Each pump (`L25468`) walks the packets that wait for confirmation. It sends one when the time since its last sending (`L25853`, `L25854`) has reached the delay. With a reported latency of 0 that is at every pump.
- **Confirmed.** `L10206` takes a confirmed packet out of the list (`L25855`, `L25856`).
- **Drop.** `L10207` compares the age of the oldest packet (`L25857`, `L25858`) with the connection's `+0x3c8` without sign and ends the line when the age is above it.
- **`-waitforever`.** Both routines of a joining client, `R1323` and `R1664`, look for this text in the command line. When it is there they store 0xffffffff as the drop time, which no age passes. The host has no such test.
- **After a modem.** The 10000 ms stay for every later connection of the same run (`SESSION-471`).

**Confidence.** High: both openings, the resend pass, the drop and every named store of the two numbers were read.

**Unknown.** Which latency the drivers of a current Windows report.

**Amends.** `ANIM-607`: its "driver's delay" is the reported latency, and its drop time can be switched off. **Extends.** `ANIM-121`.

## Unread routines at L25859 to L25860 (EXP-0800)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-710 | ROM1 map view tables: no limit but the 16-bit number. A record for a unit number already there updates that thing. A shot takes the next number untested; after 65,536 shots a former one still there is replaced, not freed (Medium). | High / Medium | ● active (branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/) |

### ANIM-710

Windows `q10-*` of `evidence/windows.tsv` (plan r11).

- **Shape.** Units and structures (`+0x9b8`), shots (`+0x9d4`), cell overlays (`+0x9f0`) and burning cells (`+0xa7c`) are tables of 17 groups with a chain in each. Entries are taken from blocks of ten (`L16891`, `L25861`); a new block is asked for when none is free. No count is
  tested.
- **A known unit number.** The arms of a unit (`L24784`) and of a structure (`L25862`) look the number up first. When it stands there, no new thing is made: the record's values are written into the old one.
- **A shot.** The view gives the number itself from the counter `+0xa0c`, 16 bits, one more for each (`L09235`, `L22518`). It does not look whether the number is taken. A taken one gets the new shot as its value. The old shot leaves the table and is never deleted.
- **A missing number.** The cast record that names a unit not in the table is dropped. With the trace option the line "Invalid unit #%d. Command Cast spell." appears (`L25863`).
- **Emptied.** One entry at a time (`L25864`); the last one also frees the groups and all blocks. All at once by the resets of `MAGIC-972`, which leave the burning cells.

**Confidence.** High for the lookups, the insertions and the counter. Medium for the replaced shot: it needs a shot that lives through 65,536 others. Medium for a record that names an old number with another class: whether the server gives a number twice was not read.

**Unknown.** Nothing the question asks.

**Extends.** `MAGIC-972`, `ANIM-449`, `SAV-1189`.

## Unread routines at L25865 to L25866 (EXP-0803)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-725 | ROM1: a shot asks for its target by number and a deletion counts the selection anew, but a damage number keeps the unit's address and reads freed memory until its second ends (what is seen: Medium). Other holders were not read. | High / Medium | ● active (branch candidate) | [EXP-0803](../experiments/EXP-0803-unread-u/) |

### ANIM-725

Windows `q3-*` of `evidence/windows.tsv` (plan r2); census `q3-number`.

| What refers | How | After the deletion |
|---|---|---|
| shot `R0558` | 16-bit number, looked up at each step | keeps its last aim; a new thing under the same number gives it a new aim (`ANIM-164`) |
| selection `R0082` | table of the map view | counted anew by both deleting routes |
| armed command, view `+0x99c` | state of the view | cleared by the walk `R0334` when the deleted thing was selected; the message arm does not write `+0x99c` (`AI-1284`) |
| damage number, view `+0x3f3c` | address of the unit, record `+0x1c` | stays |

- **Damage number.** `L25867` stores the address. At each paint `R0570` calls `L14584` for each record, which reads a mark (`+0x78`) and the place (`+0x60`, `+0x64`, `+0x68`) from that address until 1000 ms have passed. It does not test whether the unit is still there. The step `L02672`
  only moves the number and does not read the unit.
- **Deleting routes.** The walk `R0334`, when a step returns 0, and the message arm `L02768` to `L25868`. Neither touches the list of numbers.
- **What can follow.** Freed memory mostly keeps its content for a while, so the number stands where the unit was; after a new use of the memory it can stand elsewhere or vanish. The words read are used as numbers only, so the program would end only if the
  system had taken the memory back (all Medium).
- **A new unit at the same address.** `R0568` merges a blow into a record only when the victim's address (`L02941`) and the sub-tick (`L02942`) both match (`ANIM-071`). A later blow to a unit at that address makes its own record. A merge
  would need the deletion, the new unit and its blow within one sub-tick (not read).

**Confidence.** High for the numbers, the addresses and the two routes. Medium for what is seen, since nothing was run.

**Unknown.** The thing under the pointer, orders that follow or attack a unit, and what refers to a deleted structure or sack were not read. Whether units are deleted within a second of a blow in ordinary play. Run: EN original under a debugger, a break at the deletion of a unit whose number still stands; read record `+0x1c` and the picture.

**Amends.** `ANIM-635`: its Unknown, what the record of a deleted unit does; `UNIT-847`: its Unknown, for shot, selection, armed command and damage number. **Extends.** `ANIM-071`, `ANIM-164`, `AI-1284`.

## Pointer resources

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-735 | In ROM1, table L06370 calls slot +0x4 with 1 on up to twelve pointers before releasing the member at +0x3c. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### ANIM-735

The cleanup visits +0x8, +0xc and +0x68, then eight pointers from +0x7c through +0x98, then +0x64. Each call skips a null pointer.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L26953 | Run L26954, then delete self on bit 0 | 0 | L06370+0x4 |
| L26954 | Install L06370, visit pointers in order, call R1687 on +0x3c and install L00575 | 1 (L26953) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The loop starts at eight and advances by four. Four conditional calls lie outside it.

**Unknown.** Which entries are populated on each screen.

## DIB palette creation

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-736 | In ROM1, a zero count skips palette replacement and a nonzero count leads to a return of 1 even for a null handle. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### ANIM-736

For a positive count at +0x24 the DIB routine deletes a nonnull old handle, allocates 4 + 4n bytes, writes version 0x300 and a word count and maps each quartet from the buffer at +0x4 to channels 2, 1, 0 and zero flags.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L26955 | Zero count returns 0. Otherwise store CreatePalette result at +0x34, free temporary, return 1 | 2 (L26221) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The import entries identify DeleteObject and CreatePalette. No branch tests the returned handle before the constant return.

**Unknown.** The displayed result after failure.

## Frames of a body that is struck, bleeds or is healed (EXP-0811)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-765 | ROM1: a blow at a body plays no frame. The message of bleeding or of healing replays the last two dying frames, two ticks each, and the last one stays. Two in one tick give one replay of 4 ticks; a later one starts it anew. | High / Medium | ✔ promoted | [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |

### ANIM-765

D is `DyingPhases` of the class that draws the corpse; the installed classes that set it hold 2 to 9.

| Event at health 0 to −9 | Message | Frames |
|---|---|---|
| struck | health `0x73` only | none; the running fall or replay goes on, else frame D−1 stays |
| bleeds | state, health bit | D−2, D−2, D−1, D−1, then D−1 stays |
| healed, still at 0 or below | state, health bit | the same 4 ticks |

- **Blow.** The arm `L02661` makes the number and the voice and writes no action, clock or count.
- **Bleeding** (`R0654`). Only below 0 health; a body at exactly 0 does not bleed. It loses 1 in every fourth full tick, 64 sub-ticks. The message goes to the owner alone.
- **Healing.** The message goes to every human player and to the owner.
- **State message at stage 1.** It sets action 6, the count to 4 and the clock to 2D−4 (`L27900`). The step `R0548` advances the clock once a tick; the drawn frame is half the clock (`R0552`).
- **Two at once.** Every state message sets the same three values again. Two taken before one step make one replay. One taken two ticks into a replay shows D−2 for 4 ticks in all. A blow with either
  adds nothing. A state message during the first fall cuts it to its last 4 ticks.
- The second voice within 1500 ms is silent (`ANIM-095`).

**Confidence.** High for the frames, counts and senders. Medium that a body of a computer player bleeds without any replay: the sender finds no connection for that player
(`L08057`), and the contents of the connection list were taken from its use.

**Amends.** `ANIM-DEATH-007`, `ANIM-095`, `ANIM-126`.

## Weapon change during a swing (EXP-0813)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-775 | ROM1: the server allows a weapon change in a swing: the blow takes the new reach and damage, a staff's swing casts by the staff worn at release. A player's drag is refused while the blow is drawn (Medium). The client shoots at the new tick. | High / Medium | ✔ promoted (amended) | [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md), [EXP-0814](../experiments/EXP-0814-rom1-runs-7/EXP-0814.md), [EXP-0817](../experiments/EXP-0817-rom1-runs-8/EXP-0817.md), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |

### ANIM-775

- **Server.** The item arm `L24826` to `L03270` tests no action and no phase. The countdown `actor+0x6c` was loaded from the old weapon's charge (`L02726`) and runs on.
  A mage who began the swing with a spell weapon is already in action 0xd (`L15298` to `L13664`). The change
  does not touch it: at the end he casts the spell stored in `actor+0x64`, the OLD weapon's (`L27984` to
  `L00007`), and its time is added to the recovery (`L27985` to `L04383`). A swing still in action 3 looks
  at the weapon worn now (`L27986`): a mage with a spell weapon casts its spell. Any other strike measures the
  distance against the reach `actor+0x12c` of now (`L02045`). Too far gives no damage and no message. The damage
  block `+0xa6`, the weapon's own spell and the recovery of such a strike are those of the new weapon.
- **Client.** The message of the attack loads the counter `+0xa0` from the run of the old class. Each tick `R0548` takes the record of the class of now (`L02636`).
  Arm 7 (`L02711`) builds the shot when the clock `+0x94` equals ShootDelay of that record and its Projectile is not 0. The change resets neither counter nor clock.
- **Installed numbers**, EN and RU alike:

| Class | Run | ShootDelay | Projectile |
|---|---|---|---|
| 14, archer | 25 | 21 | 1 |
| 15, crossbow | 24 | 9 | 2 |
| 24, mage | 12 | 8 | 10 |
| melee classes 1 to 24 | | | 0 |

| Change | Before the tick | Picture |
|---|---|---|
| bow to a melee weapon | 21 or earlier | none |
| bow to crossbow | 9 or earlier | bolt at 9 |
| bow to crossbow | 10 to 21 | none |
| crossbow to bow | 9 or earlier | arrow at 21 |
| crossbow to bow | 10 to 21 | bolt at 9 and an arrow at 21: no mark of a shot already made is kept |

- The blow and the picture are apart: a strike without an arrow still does its damage if the new reach allows it.

**Confidence.** High for the server arm, the release, the client tick and the table. Medium that the class change reaches the drawable inside the run: the order in one step is that of
`ANIM-602`, and the socket path was not read.

**Unknown.** The frames drawn when the old run is longer than the picture list of the new class.

**Amends.** `ANIM-313`. **Extends.** `ANIM-602`.

**Amended.** EXP-0814, seen in play, one unit, pike and crossbow. Drops made while the blow was drawn were put back into the pack; one drop at countdown 2 of the recovery was
taken (Medium; the test is that of `ITEM-WEAR-057`). The drawing state was written to 0 at five drops; four reached the server. The countdown ran on. Pike to crossbow at 1 cell: 27 and
28 damage, the crossbow's block, no bolt; this distance does not tell the two reaches apart. Crossbow to pike at 4 cells: no damage in two cases, no bolt in the one changed at
countdown 11. The health of the victim was written. A cast under way was not tried.

**Amended.** EXP-0818: a cast from the book ignores a staff changed under way (`ANIM-789`; the two changes in the wind-up were made with the drawing state written to 0, and a player's drop is refused then).

**Amended.** `ANIM-789`: a mage's staff was changed in the swing, six times. The clause that a mage who began with a spell weapon stays in action 0xd and releases the OLD weapon's spell does not hold for a
staff's swing: the action is 3 again one sub-tick after the install, and the release looks at the weapon worn then. The refusal of a drop while the swing is drawn was seen four times more.

## A flying unit in motion (EXP-0812)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-770 | ROM1: flyers use the walker draw routines. They never rise or land (Medium; bats, a dragon, a bee, a ghost): height 0 in flight and in logged shot calls. A standing bat casts its shadow on the ground beside it. | High / Medium | ● active (amended) | [EXP-0812](../experiments/EXP-0812-rom1-runs-6/EXP-0812.md), [EXP-0817](../experiments/EXP-0817-rom1-runs-8/EXP-0817.md), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md), [EXP-0823](../experiments/EXP-0823-rom1-runs-11/) |

### ANIM-770

Windows `f1-*` of `evidence/nav`; readings `evidence/runs/readings.md`, "Flyers".

- **One drawing.** The tables of walkers `L02468` and flyers `L02585` hold the same routine in the slots `+0x28` (picture, `R0552`), `+0x2c` (shadow, `R0553`) and `+0x30` (bar, `R1106`).
  Of the first 30 slots only `+0x0`, `+0x4`, `+0x10` and `+0x38` differ.
- **Height.** Picture and bar subtract the height `+0x10` and the ground height `+0x68` from the point's y (`L27987..L27988`, `L27989..L22285`). The shadow subtracts `+0x68` alone (`L27990..L10333`), so it would
  stay on the ground under a raised unit.
- **In play.** Six bats of mission 100, EN: 324 readings, height 0 in all, 90 of them while the bats followed a walking party. In two pictures taken between two cells the middle of the bat is at most 3 pixels above
  its ground point.
- **Shadow.** On standing bats it lies about 14 pixels to the left of the body and level with it.
- **Shots.** All 1734 logged calls of the shot driver `R0558` had height 0. 55 flights ended in one archer's cell; 54 were seen to start at the bats' cells, one was logged only at its end. An arrow flew level with the ground points.

**Confidence.** High for the shared slots and the three places. Medium for "never": it joins the readings with `ANIM-561`, where no message with a height above 0 was found.

**Unknown.** The health of the bats was written to 30000 to keep them alive, and the start cell was written.

**Extends.** `ANIM-561`.

**Amended.** EXP-0817: a dragon of mission 151 (type 71) flew over water from 49,77 to 47,79 and, in another start, to 51,79. Its height was 0 in every reading of eight series; the clock stood in at least four of them. One reading, with a picture, fell between two cells.
The body is drawn level with its ground point and no shadow was seen on the water. The order of the flight was written. Six dragons in the mission have the flyers' table `L02585`; eleven bees of mission 10 (type 73) have the
walkers' table `L02468`. A bee and a ghost in motion were not seen.

**Amended.** EXP-0818: a bee (class 0x49) and a ghost (0x45) called by a typed code walked 9 and 8 cells of mission 121. Both have the walkers' table `L02468`. Height and ground read 0 in 14 readings each, 2 and 4 of them between cells. In
two pictures no shadow is seen beside either.

**Amended.** EXP-0823, `ANIM-803`: with the light angle written to 1.0 and 1.2 the ghost casts a clear shadow; for the bee no clear shape was seen. In the pictures of EXP-0818 the men have a shadow and neither creature has a visible one; the cause stays Unknown.

## A mage's staff changed during his swing (EXP-0817)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-789 | ROM1 mage: in a staff's swing, the staff worn at release decides. Lightning to Stone Curse in the wind-up: both strike; the reverse: neither; no mana. A cast from the book ignores the change. A player's drop is refused in the wind-up. | High / Medium | ● active (amended) | [EXP-0817](../experiments/EXP-0817-rom1-runs-8/EXP-0817.md), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |

### ANIM-789

Table `evidence/runs/q6-staffs.tsv`, readings `evidence/runs/readings.md`, "A staff changed in the swing". EN, a save in mission 141, the mage ordered to attack a member of his own party; three staffs, two with spell 14 (Lightning)
and one with spell 20 (Stone Curse).

- The swing. `actor+0x54` is 0xd for the one sub-tick of the install and one of the release, else 3. `actor+0x64` holds the Spell from the install to the release.
- Two kinds of staff. Spell 14 is applied (`R0003`) in the sub-tick of the install; its damage falls 2 to 4 sub-ticks after the release. Spell 20 is applied at the release.

| Change, countdown | Seen | What was cast |
|---|---|---|
| spell 14 to 14, recovery | once | the bolt under way; the next swing casts from the new staff |
| spell 14 to 20 or back, recovery | twice | the same |
| spell 20 to 14, wind-up, 7 | twice | nothing at the release, no damage; the next swing casts Lightning |
| spell 14 to 20, wind-up, 6 | once | the Lightning laid at the install struck, and Stone Curse was applied at the release |

- Cost. The mana of the mage read 342 at every reading. A staff's spell takes none.
- Screen. The figure in the panel and on the map shows the new staff at the next reading. The mage does not stop his swing.
- The client. Four drops made while the swing was drawn (drawing state 8) were put back into the pack. In the recovery the drop is taken as soon as the drawing state is 0. For the three changes in the wind-up the drawing state was written to 0
  at the drop, so a player does not reach them with the mouse.
- Written by hand: that state, and the health of the victim, 380, at each reading. In EXP-0818 the drawing state at three drops (two in the wind-up, one in the recovery), and the health of the healed man, 3000.

**Confidence.** High for the casts and blows logged in these cases. Medium as the rule for other spells.

**Unknown.** A cast from the book of a spell other than Heal.

**Amended.** EXP-0818 ran the cast from the book: Heal, 5 mana, on a man of the party. Two staves changed in the wind-up (countdown 5 and 4; drawing state written to 0 at the drop) and three in the recovery. The book's spell was applied
at the release each time, by the same Spell object; no staff's spell was cast; the mana went down by 5 per cast. The figure shows the new staff at once. In the recovery the server takes the drop with no write; while the cast is drawn a drop
is refused (two drops).

**Amends.** `ANIM-775`. **Extends.** `ITEM-WEAR-057`.

## The first frames of a hero whom the map places with health 0 (EXP-0820)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-797 | ROM1, EN run, one entry of mission 100: the hero the map places with health 0 is drawn at the first two paints standing, in the class of her equipment, the ground still black; at sub-tick 2 her fall begins. | Medium | ● active (branch candidate) | [EXP-0820](../experiments/EXP-0820-rom1-runs-10/EXP-0820.md) |

### ANIM-797

Readings `evidence/runs/readings.md`, "The first frame of mission 100". The mission was entered with the start cell written beside her.

- The drawable is built with class 0x23, a person's class, at `L03117`. At the first paint it has class 0x18, the mage with a staff, and `+0x18c` 0x0b with bit 0 set: she is drawn as a hero of the party is, piece by piece from what she wears.
- At the first two paints, sub-tick 1: stage 1, action 6, clock 0, count 12, draw state 0, which is standing. At the third, sub-tick 2: draw state 6, clock 1, count 11. So the fall begins at its first frame at the entry of the mission; later frames were not read.
- The ground round her was still black in the pictures of the first two paints.

**Confidence.** Medium: one entry of one mission.

**Unknown.** What a player sees who starts at the mission's own start cell: she is out of sight there.

**Extends.** `ANIM-602`, `UNIT-140`, `ANIM-765`.

## Creature shadow gates

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-800 | ROM1 and ROM2 EN: Bee and Ghost reach the walkers' shadow draw. ROM2 EN pictures show a narrow edge at the Ghost (Medium); ROM1 showed the Ghost's clearly only at a written light angle. ROM2 draws none from stage 5. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0822](../experiments/EXP-0822-unknown-rows/EXP-0822.md), [EXP-2418](../experiments/EXP-2418-rom2-runs-7/EXP-2418.md) |

### ANIM-800

For an admitted visible creature, ordinary standing and walking frames in both games can reach the same shadow draw. Air class changes projection. ROM2 EN rejects stage 5 or above. No Bee or Ghost number test occurs at the inspected gates. Earlier corpse stages can still reach a shadow slot.

ROM1 L28053..16b tests +0x78 and invisible mark 0x26 with owner bit 8. L10893 gates slot +0x2c on Shadows. The other plane uses L28054..fc. In R0553 the +0x15a stage test at L24025 changes frame selection. The class query L11007 selects +0x1c or +0x3c (L10997, L10790). See ANIM-770 for Bee and Ghost sharing the walker table and TERR-191 for the invisible branch.

ROM2 EN L2.26638..70d checks +0x7c through L28055 and mark 0x20 with shared sight. Stage 2 and above skips registration at L28056 but rejoins the Shadows test L28057. The other plane tests L28058. L28059..a5 exits for byte +0x184 at least 5. The query L28060 chooses between main draws L28061 and L28062. The class record at L28063 affects corpse frame selection. See R2-ENGINE-6700, R2-ENGINE-7542.

The reading and the pictures of ANIM-770 disagree. Not excluded: empty or very thin shadow frames of these two sheets, and a silhouette hidden by the body. Height and ground read 0 in those readings.

**Confidence.** High for the listed tests. Medium for mapping both species in all stages to these paths.

**Unknown.** Occlusion, empty frames and pixel coverage. The observed absence of a separate silhouette does not identify a suppression test. Run: ROM1 mission 121 and a ROM2 test map with Bee and Ghost on bright ground; toggle Shadows at rest, walking and after death, and watch R0553, L28064, L10790 and L28062.

**Amended.** EXP-0823, `ANIM-803`: in ROM1 (EN) both reached the draw `L10790` in every logged entry. With the light angle written to 1.0 or 1.2 the Ghost's shadow is clear, the Bee's not (Medium). The Shadows option was not toggled, and the cause of the two older pictures stays Unknown.

**Amended.** [EXP-2418](../experiments/EXP-2418-rom2-runs-7/EXP-2418.md) question 3, EN, creatures called by a typed code on bare ground by day. The blit `L28062` ran for a Bee (class 73) and a Ghost (69) standing, and dead: stage 3 for both, stage 4 for the Ghost (health written to -40). Walking was not logged; a second after the death no body lies there.
Two pictures of one place, shadow setting 1 and written to 0, differ beside both: 28 darker pixels along the right edge of the ghost and 38 in and round the bee, against 142 for the hero and his staff. A box of open ground gives 17. The filter also marks the animated spell ring, so for the Bee the count does not separate shadow from animation; the Ghost's right edge is the better reading (Medium).
At the Ghost the shadow is a narrow edge that touches the body.
The cause of the two ROM1 pictures stays Unknown (ANIM-803). The death has no picture pair without shadow; walking stays Unknown. Table `evidence/runs/e2-shadow-pixels.tsv`.
The ROM2 run of the Unknown above was made for standing and death; walking, and a clear Bee reading, stay open. Run: ROM2 EN, a Bee and a Ghost ordered to walk; log `L28062` and take pictures with the shadow setting 1 and 0.


## The shadow of a Bee and a Ghost (EXP-0823)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ANIM-803 | ROM1: a Bee and a Ghost reach the walkers' shadow draw. With the light angle written to 1.0 or 1.2 the Ghost's shadow is clear, the Bee's not (Medium). At 0.087, near noon, no unit showed a shadow. | High / Medium | ● active (branch candidate) | [EXP-0823](../experiments/EXP-0823-rom1-runs-11/) |

### ANIM-803

Readings `evidence/runs/readings.md`, "Shadows".

- Routine. Both have the table `L02468` and so the shadow routine `R0553` of the walkers (`ANIM-770`). It ran for both at every paint read, standing and walking, and reached the draw `L10790`, the arm of a unit that is no flyer (`TERR-193`).
- Slant. The shift of the shadow is the tangent of an angle made from the double at `+0x20` of the client's landscape, `[view+0x80]` (`L28083..L28084`). It was 0.087 in the run, and the draw got a slant of 0.05: about 2 pixels at the top of a figure.
  No unit in the picture showed a shadow, the men included.
- With the angle written to 1.0 and 1.2 the men and the ghost show a clear shadow to the right. For the bee, which is three small thin figures, some ground beside it gets darker and no clear shape is seen.
- Dead. At health -3 and at -60 both had no drawable at the next reading, 1 to 3 s later. No body and no bones stood in the picture.

**Confidence.** High for the routine and the draw: read, and logged for both. Medium for the picture: the angle was written, and the light in play goes on from the clock of the day. Medium for the dead: one bee and one ghost each time, killed by a written health.

**Unknown.** The first second after the death. Run: read the drawable of a killed bee and ghost at every paint for 1 s after the health write.
Whether either shows a shadow at a low sun reached by the clock: the angle was written, and no natural low sun was seen. Why the pictures of EXP-0818 show the men's shadows and none for these two. The Shadows option was not toggled. Run: mission 121, a low sun reached by the clock, a bee, a ghost and a man on bright ground, pictures with Shadows on and off.

**Writes.** The angle, the health of both; both were called by a typed code.

**Amends.** `ANIM-770`. **Extends.** `TERR-191`, `TERR-193`, `ANIM-800`. It narrows `ANIM-800` in ROM1: the draw is reached, and the Ghost's shadow is seen at a written angle. The cause of the older pictures stays Unknown.
