# Projectiles and effect presentation

[Reference](format.md)

## Projectile state

`ANIM-PROJ-025` (its picture-60 phase clause is partially retracted), `ANIM-PROJ-026` (its trail-array field clause is retracted;
`ANIM-140` gives count `+0x140` and data `+0x13c`). `CProjectile` overrides body draw, shadow and driver,
so nothing above this heading applies to it. The engine's own field names come from its savegame
section `[Prj%d]`:

```
+0x08 x        +0x6c dir          +0x84 action (b)       +0x88 actionx
+0x0c y        +0x70 phase        +0x85 actiondir (b)    +0x8c actiony
+0x10 z        +0x74 lastaction   +0x86 actiontarget (w) +0x90 actionz
+0x20 picture                                            +0x94 actionphase
                                                         +0xa0 actionsegments
                                                         +0xa4 actionspell
object size 0x14c; the save also carries [Projectiles] Count / FreeIndex / IDs
```

`picture` is a `projectiles.reg` `ID`. The driver runs once per tick:

```
if actionsegments == 0            -> the object is finished
if action == 1 and actiontarget is found
                                  -> actionx/y/z := the target's CURRENT centre
                                  -> actiondir := direction(x/y -> actionx/y)
step                              := (actionx - x) / actionsegments, per axis
dir                               := actiondir
actionphase                       += 1
lastaction := action ; actionsegments -= 1
```

So **the life is a countdown the spawner sets, not a property of the art**, and **tracking is a
property of having a target, not of the `Homing` key** — which nothing in the driver or the draw
reads. The behaviour is a `switch` on `picture` (biased by 13, spanning 13..64): the default arm
travels with `phase = (actionphase / 2) % Phases`; eleven ids snap to the target and notify it; two
more do that into the target's own slot array; two take `phase` from a fixed 13-step ramp; one plays
once with `phase = actionphase`. Caster-attached, target-attached, travelling and area are therefore
**one mechanism**.

The draw is a second `switch` on the same field with a different bias (7) and span (7..60):

```
picture out of range, or its slot empty  -> nothing is drawn
x -= Width/2 ; y -= Height/2 - z - <view offset>
facing = (dir - 8) & 15 ; if Flip and facing > 8 { facing = 16 - facing ; mirror }
frame  = Phases * facing + phase          (frame = phase when RotationPhases == 1)
Palette == 0 -> the shared projectiles.pal, otherwise the sheet's own
the sheet is loaded on FIRST DRAW, not at start-up
picture 10 and 12 also blit a smoke sheet once per point of the object's trail array
```

## Unit-shot origin

The read unit-shot producer starts from shooter raw `+08/+0c` plus
`8*(ShootOffset[i:i+2]-Center)`, where `i=(facing-8)&14`. It copies that
origin to projectile raw `+08/+0c` and cached `+28/+2c`. There is no
empty-array fallback in this body. A successful driver target lookup writes
aim `+88/+8c/+90` from target cached centre `+58/+5c` and height `+10`.
The cached centre contains `128*(virtualSize-1)` relative to cached position;
it is a different input from raw shooter x/y. First-frame cache freshness
and the visible impact pixel remain Unknown. — AI-674
The first picture of a shot is one step from its release point: d / n with n = d / 200, for d of 200 or more, 25 to 30 pixels at 4 cells and more; the last step ends on the target's centre. (AI-674)

## Moving targets and independent application

On the default travel arm, each axis advances by signed
`trunc((currentAim-currentPosition)/remainingSegments)`. A resolved target
refreshes its current centre/height and actiondir before that step. The last
positive-count call reaches that call's aim; the next zero-count call finishes.
The initial count is set at release and is not extended when a target moves,
so movement changes the path and per-call distance. No successful lookup
means the last aim/direction is kept, including initial zero aim.
— ANIM-155, ANIM-157

Unit shots of pictures 1 through 7, 10 and 12 retain a client target word.
Their count uses shooter/target current x/y distance divided by 200; the
ShootOffset changes the start point, not that distance calculation. A Fire
Ball spell of picture 12 instead has target zero and a fixed cell-centre aim.
Fire Arrow spell picture 10 has an actor target. Homing selects message
interpretation at construction, not a per-tick movement mode. — ANIM-156

The client endpoint does not select physical damage. At actor countdown
expiry, the ordinary Unit strike rereads actor+0x5c and current footprint-aware
reach, computes damage from the live combat block/current target and subtracts
HP. It refuses a dead shooter but does not refuse a dead/off-map target solely
for that state while its pointer and Player owner remain valid. Bystanders
along the client path are not replacement targets in this route. — AI-463, AI-464

Prepared spell effects have their own delivery. PointEffect retains the
actor pointer; Fire Ball AreaEffect retains a point and visits current
occupants of the radius-1 square at that point. The stationary SpellTransport
only counts down and enqueues the child. Damage base/spread/school are prepared
before the wait. The shared caller overrides Lightning/Spray's transport
counter to 10, independently of their visual count. RNG, current victim
resistance and HP subtraction occur at application. The transport-flight/
default-entry clauses of MAGIC-289 are partially retracted. — MAGIC-293, MAGIC-294

Opcode 0x74 changes the target's client visibility flag, not a projectile.
Later hash deletion, corpse/ID-reuse lifetime and retained simulation-pointer
validity remain Unknown. The pre-zero-test import is USER32!UnionRect.
ANIM-149 and ANIM-157 retain their target-lifetime limits; the local
prologue and destructor bindings are specified below. — ANIM-149, ANIM-157

The measured executable, unit/projectile registries and numeric parameters of
all 28 Spells rows are equal between EN and RU. That is one code witness and
equal route inputs, not a native locale/scheduling comparison. — MAGIC-295

## Records in flight and their saved form

Seven call sites build a record: client arms 0x86, 0x8b and 0x8c, the unit
shot, the cast producer (twice, for picture 60's copy) and LOAD. Unit-shot
pictures are the class Projectile values 1 to 7, 10 and 12. A cast by a
caster with a client ID sends 0x86 with picture 2 × spell + 8 (0x8a for
spell 14, picture 36); the caster then takes the cast action, and the cast
producer builds the record with segments from its own picture switch:

```
picture 10 dist/200   12 dist/384   20, 30 -> 1   34, 36 -> 13   60 -> 21 (two records)
every other picture   0: the record returns finished on its first call and
                      is destroyed in the 0x401 pass that built it, after taking a counter ID
```

21 of the 28 cast pictures get 0. No record is built when the caster is busy
or has class word `+0x1c` 0 when 0x86 arrives, or when the caster's target is
missing from the unit hash at the cast frame. The producer runs in the
pass's actor sweep, before its record sweep. A 0-segment 0x8b record dies in
the timer step that dispatched it for the two timer entries read; elsewhere
that is Medium. — ANIM-147, SAV-1204

Spell apply picks the target sender when Spell Target is 1 and the cell
sender otherwise. Both rewrite 0x86 to 0x8b for a source without a client ID;
that arm builds the record itself with the message's segment word (dist/Speed
for spells 1 and 2, 5 for spell 13, else 0). Prismatic Spray sends 0x8a, or
0x8c for a source without a client ID, and never 0x8b. — MAGIC-287

The `Homing` key is read by client arms 0x86 and 0x8b, not by the driver:
non-zero takes the message word as the target ID, zero takes the message
bytes as an aim cell. Shield's cell sender meets picture 44's Homing 1, so
its cell bytes are read as a unit ID. A 0x8b of a picture with no row reads
the registry slot without a bound or null test: a null slot below the array
count, past the array for picture 64 unless the array is larger; the count
was not measured. — MAGIC-288. An unmatched nonzero Shield ID produces no caster mark on the first projectile pass.

Odd pictures come only from Fire Ball's blast (13, 22 segments) and the
staged arm of spells 4, 9 and 21 (17, 27, 51; 16, 18, 16 segments). The
bursts of spells 3, 7, 8, 12, 17 and 19 build no record; their cast still
builds a 0-segment record. Rows 15, 23, 25 and 47 have no shipped
producer. — ANIM-148

At picture 13 or above only pictures 13, 17, 20, 27, 30, 34, 36, 51 and 60
receive non-zero segments, so the mark arm of the eleven pictures 18, 24,
28, 40, 44, 48, 52, 54, 56, 62 and 64 runs only for a 0x8b record whose
segment word is non-zero. After its zero test a finished call builds and
sends nothing, and only picture 13's sets a view redraw request; every call first merges its rectangle with the view through USER32!UnionRect.
The local prologue and destructor bindings are specified below.
— ANIM-149, ANIM-157

The picture-13 record starts at actionphase -1 with 22 segments. Driver
calls 1 to 22 return 1; call 9 (actionphase 8) burns the 3 × 3 tiles. Call 23
finds 0 segments, sets view `+0x74` and returns 0, and the same step's
sweep destroys the record. A SAVE between calls 22 and 23 holds it with 0
segments and actionphase 21; after LOAD its first call removes it. — ANIM-150

Fire Ball's burst record sits at the cell centre of the child AreaEffect's point,
without the fine byte. For a size-2 target at fine 128 that is the anchor
cell, while a homing record aims at the footprint centre. No stage stores the
target's size: the Position has no size byte, AreaEffect `+0x49` holds the
Radius, and the record has no size field. MAGIC-289's transport-flight/default-entry clauses are partially retracted;
the stationary wrapper and fixed child destination are specified by MAGIC-293. The point the AreaEffect
retains is the application's adjusted Position (MAGIC-449, MAGIC-450). For a creature of side 2 at rest the record is its anchor cell with fine 255 on both axes, and a SAVE in the flight holds it.

SAVE writes the 16 leaves of every record. LOAD reads them, rebinds the view,
the ID and the map node, and loses the word list `+0xa8` (a loaded picture
36 draws no segment), the point array, the trail and the cached x/y
`+0x28/+0x2c`. — SAV-1202

The cached x/y stays 0 after LOAD until the first driver call writes it,
and the derived cell stays (0,0) until the derivation routine next runs
after that, for example in a view rebuild. The first call after LOAD always
works with cell (0,0), the second too when no rebuild ran between them. A
loaded picture-13 record at saved actionphase 7 burns the 3 × 3 around map
cell (0,0), four of those words before the tile plane, instead of its own
cell; at actionphase 3 it registers the cells around (0,0). Saved at 6 or 2
it does so on its second call when no rebuild intervened. No other picture marks
a map cell on that call: with a target it adds an entry to the target's list, and
every call adds a redraw area around the screen point derived from (0,0). That
nothing else writes the cached point first is Medium: a store through a computed
address is outside the census. The order is read: every frame rebuilds the view
before it draws, and frames can precede the first driver pass. Two calls have no
rebuild between them when one pass of the idle loop catches up two or more
sub-ticks or draws no frame; whether that happens right after a LOAD is Unknown.
— SAV-1203, SAV-1857, SAV-1812, ANIM-PACE-017
After LOAD one driver call precedes the first rebuild with the right cell; a picture-13 record saved at phase 2 or 6 marks its own cell unless a pass comes a full period late. (SAV-1203)
Saved phases 2 and 6 mark the right cell in the ordinary case, because a frame lies between the first two steps. (SAV-1857)
The two scroll routines keep the view 8 cells or more from the corner, so a loaded projectile is missing in the first frames instead of shown at map point 0,0 (Medium: LOAD stores the saved view origin directly). (SAV-1812)

After LOAD the frame rebuilds the view and can draw before the first driver pass. A
loaded projectile is therefore drawn at map point 0,0 until its first driver
call and the next rebuild. Its picture, frame, heading and height come from the
save. Pictures 34 and 36 draw nothing at first: their point list is empty
(Medium for the picture on screen). — SAV-1812

In one EN run a restored fireball and a restored explosion had map point 0,0 after LOAD, the right point 0.2 to 1.0 s
later under breakpoints, and the right cell one derive after that (SAV-1881, High for the words).
Map point 0,0 lies outside the view, so the misplaced record is not seen (Medium). (SAV-1881)

## Prologue, destructor and cached geometry

The selected prologue resolves the current thread/application and calls its
slot +0x7c. On the measured application binding this is a window getter:
return thread +0x20 when nonzero, otherwise +0x1c when nonzero. With both
zero, a GetActiveWindow fallback may create a thread handle map or temporary
window wrapper and alter framework links. The driver discards the returned
pointer. Runtime receiver variants and the full helper effects remain
Unknown. — ANIM-175

Every call next merges a rectangle into view +0xf4 through UnionRect, before
testing the segment count. From screen x, screen y and terrain height, the
rectangle is left `(x-64)&~31`, right `((x+64)&~31)+32`, top `y-height-64`,
bottom `y-height+64`. A zero-count finishing call also reaches this merge.
— ANIM-175

The projectile scalar destructor calls its body and conditionally submits
the whole object to R0525 when flag bit 0 is set. The body submits the
own trail buffer through its embedded destructor, then calls the base.
While the base owned-pointer count +0xd0 is nonzero, the first nonnull
pointer in data +0xcc receives slot +4 with argument 1; the base shifts the
remaining dwords and decrements count. It then submits own +0x124, +0x110,
+0xc8 and +0xa8 buffers to R0525. Dynamic child identity and the lower
heap primitive remain Unknown. No complete target-mark removal rule follows
from these bodies. — ANIM-176 Five selected map object slots reach this loop. One path first checks 14 other pointers for deletion (TERR-458).

The geometry routine derives cell and screen fields from cached +0x28/+0x2c,
using projectile size slots that both return 1, then interpolates terrain
height into +0x68. Its stores target projectile fields and stack locals.
It does not itself write the view or register a map node. This is the
selected body's scope, not a global writer census. — ANIM-177

Ordinary Prj LOAD constructs empty owned arrays, including +0xc8, +0x124
and +0x138, and does not fill them in its local reconstruction. It derives
geometry from zero cached x/y while separately restoring the sixteen source
scalars, the view, ID and map node. The empty child count skips the base's
child-dispatch loop until a later path changes it. Native rebuild/driver
ordering and later writers remain Unknown. — SAV-1202, SAV-1291

## Direction, unit-shot origin and trail

The direction helper takes `dx = targetX - x`, `dy = targetY - y`, `a = |dx|`,
`b = |dy|`, all signed 32-bit, and picks q in this order:

```text
a >= 4*b     -> q = 0
3*a >= 4*b   -> q = 1
b >= 4*a     -> q = 4
otherwise    -> q = 2 + (3*b >= 4*a)
dy > 0       -> dx > 0 ? 4+q : 12-q
dy <= 0      -> dx < 0 ? 12+q : 4-q        (result & 15; zero vector -> 4)
```

N, E, S and W are 0, 4, 8 and 12 with y growing downward. Quadrant boundaries
are the slopes 1/4, 3/4, 4/3 and 4, not equal angles. — ANIM-138

The driver recomputes actiondir on every action-1 call that finds its target,
from the current x/y, not from the launch point; a lost target keeps the last
actiondir and aim point. dir follows actiondir on every action-1 call with
non-zero actionsegments; the finished return and the non-action-1 arm leave
dir unchanged. — ANIM-139

That recompute is the driver's only actiondir write, and its dir writes only
copy actiondir: before the picture switch, in arm 51 and in the travel arm.
No arm for pictures 13 and above writes actiondir or stores into dir anything
other than actiondir; arm 51 and the travel arm repeat the copy made before
the switch on the same call. A call with actionsegments 0 writes neither. The
statement is bounded to direct stores in the driver, the direction helper and
the record's slot `+0x50`, whose callees are unread. — ANIM-143

Producers give the starting values. The projectile constructor sets both to
0. The cast producer copies the caster's dir into both; with a caster target
it then sets actiondir from the caster's x/y toward the caster's actionx/y.
The picture-60 second record copies both from the first. Client arms 0x86,
0x8b and 0x8c leave both 0, so such a record without a found target keeps
dir 0. — ANIM-144

The draw reads dir only, through facing = (dir - 8) & 15, and only the default
arm uses it, for the frame and, with Flip, a mirror. All 21 shipped rows at
picture 13 or above have RotationPhases 1 and Flip 0, so their frame is the
phase and dir selects nothing; a customised row with RotationPhases other than
1 or Flip set would select by dir. — ANIM-145

A unit shot starts at `shooter.x/y + 8 * (ShootOffset[pair] - Center)`, where
the class array holds eight XY pairs and `pair = ((dir - 8) & 14) / 2`, so
S, SW, W, NW, N, NE, E and SE use pairs 0..7. Its base is the shooter's current
x/y; a cast uses the cached centre and has a fallback. — SAV-1188

An empty ShootOffset re-reads the key from the parent's own section, one
level only. A class still without dwords has data pointer 0, and the unit
shot's start window reads address 0x00..0x38 after it built the record. On
Win32 that null region is never mapped, so the read faults; what follows the
fault is Unknown. Every class in EN and RU `units/units.reg` with a resolved
Projectile, nine classes, holds its own 16 dwords. — SAV-1196

The unit shot admits any target the client hash holds. A structure is in that
hash, so a ranged attack at a structure builds an ordinary record whose
segments come from the structure's `+08/+0c` and whose driver homes on its
`+0x58/+0x5c`; whether that is the same anchor as a unit's is Unknown, and
that play sends such an attack is Medium. — SAV-1197

The release test checks only that the class Projectile is non-zero and copies
it into the picture unbounded, so a class picture of 13 or above builds a
record that the driver and draw arms for that picture then govern; no shipped
class has one. — SAV-1198

Client arms 0x8b and 0x8c build records themselves, not through the unit
shot. The spell senders emit 0x8b, picture 2 × spell + 8, when the source has
no client ID, from actor states 0xd (target) and 0xe (cell); 0x8c builds
picture 36. The record starts at the cell centre with actionphase -1, action
1, the message's segments and the next counter ID. — SAV-1199

The driver appends trail points for pictures 10 and 12 only: at most six
pre-move points, packed `(y << 16) | x`, appended after each travel step with
the oldest dropped. The draw visits the trail oldest first at x/8, y/8 and the
shot's current height. The driver appends none for pictures 1, 2 and 5 (arrow,
bolt, rock); other trail writers were not searched. — ANIM-140

Trail point i draws frame i of smoke0 for picture 10 or smoke1 for picture
12, so the oldest point draws frame 0 and the newest frame count - 1; each
sheet holds 6 frames (12x12 and 24x24). The receiver reads the frame without a
bound, and every point is centred on frame 0's size. The trail loop runs only
for a row with Palette non-zero; rows 10 and 12 have Palette 1. — ANIM-142

The trail sheet is `[L02869 + 4k]` with k 0 for code 10, 1 for code 12 and the draw's third stack argument for any other code. The draw picks its arm by `+0x20` alone. The path rebuild (slot `+0x50`) pushes the bolt tag i mod 7 for victim i of a code-0x24 record and 0x22 for a code-0x22 record; which record a weapon-borne release builds is Medium. — MAGIC-703

SAVE does not write the trail; a loaded record starts with an empty one, and
the driver refills it for pictures 10 and 12. — SAV-1193
The first frames after LOAD show neither the shot nor its trail; both return with the first step (Medium). (SAV-1193)


## Picture-7 coordinate callback

The reached picture-7 arm transforms existing buffer pixels instead of drawing
its sprite. It passes the shared map at L02998 and centre
`cx=P[+50]`, `cy=P[+54]-P[+10]-P[+68]`. The registry count and nonnull-slot
guards still apply. The arm bypasses the computed frame, facing, registry
width/height halves and draw-entry arguments. It supplies no phase.
— ANIM-100

The visited initializer constructs the shared map with A=20, B=16 and
N=trunc(sqrt(A*A-(A-B)*(A-B)))=19. For i,j in 0..18:

```
f[0] = 1
f[k] = k / (20*sin(atan(k/4)))       k=1..18
k = trunc(sqrt(i*i+j*j)+0.5)
if k < 19:
    sx = trunc(i*f[k]+0.5)
    sy = trunc(j*f[k]+0.5)
else:
    sx = i
    sy = j
```

The original conversion truncates toward zero. For these positive inputs the
real-arithmetic simplification is `f[k]=sqrt(16+k*k)/20`; x87 rounding may
matter when reproducing other parameter sets. The callback's write support is
the square of offsets -18..18 in both axes. The outer corners copy themselves.
On a synthetic unique-word background, 1084 pixels change within the 1369
written addresses; constant backgrounds have no changed pixels. — ANIM-098

For i from N-1 down to 0, then j from N-1 down to 0, the source pair produces
copies in order:

1. destination(+i,+j), source(+sx,+sy).
2. destination(+i,-j), source(+sx,-sy).
3. destination(-i,+j), source(-sx,+sy).
4. destination(-i,-j), source(-sx,-sy).

Each operation copies the entire 16-bit word from the current buffer into the
same buffer. With stride S in words, destination(cx+dx,cy+dy) receives the
word at source(cx+sourceX,cy+sourceY), indexed as y*S+x. There is no blending
or channel conversion in this body. Axis/centre duplicates and in-place order
are part of the contract; an arbitrary map can differ from snapshot sourcing.
The buffer's RGB masks and native previous-frame retention remain Unknown.
— ANIM-097

At entry the callback captures the active rectangle. Every reflected copy
checks destination and source against that rectangle. Left/top are included;
right/bottom are excluded. A rejected point skips its copy and preserves the
destination. It does not clamp a source or reject a whole straddling effect.
— ANIM-099

The inspected callback reads no clock and writes no map entry. Equal map,
rectangle and freshly drawn buffer inputs reproduce the same output at the
same centre. Repeated application to previous output can change it again.
Indirect changes to the shared map and observed frame appearance remain
Unknown. — ANIM-098, ANIM-100

Each paint draws each record once, after the fifth cell sweep and before the
seventh, when its picture passes the registry count and has a loaded slot. The
paint runs only while the state word `+0x3dc` is 1. The buffer is the locked back surface: this paint's ground, copied in
first, and everything the earlier sweeps drew (their contents Medium). The
rectangle is the paint's clip, view `+0xf4`. No colour mask is used, and
the row step is the surface width, not its pitch. Later
sweeps, bars, the shroud and the panels go on top. — ANIM-437

## Projectile clock

`ANIM-PHASECLOCK-028`; its constant enumeration of the picture 34/36 ramp is amended by
`ANIM-BOLTRAMP-035`. A projectile's driver computes its sheet frame as

```
phase = (|actionphase| / 2) % Phases          Phases from projectiles.reg
phase = 0                                     when the picture has no registry row
```

so **effect art advances one sheet frame every two game ticks**, against one frame per tick for a
unit action. Four picture ids replace the rule:

| picture | rule |
|---|---|
| 34, 36 | a 13-entry constant ramp indexed by `actionphase - 1` (below) |
| 51 | `phase = actionphase`, raw |
| 60 | `phase = actionphase - 1`, no modulus |

`ANIM-BOLTRAMP-035` reads the 13-entry table out of the image. In order, for
`actionphase` 1 to 13, it yields

```
4, 3, 2, 1, 0, 1, 2, 1, 0, 1, 2, 3, 4
```

which is one value per successful call on the normal caster route. That
route supplies 13 calls; ANIM-BOLTRAMP-035's universal lifetime clause is
narrowed. MAGIC-281 gives the other initial phase/countdown pairs; outside
actionphase 1..13 the old phase is retained. The range
0 to 4 is exactly `lightnin`'s 5 phases. Picture 36 adds `5 * (link index mod 7)` to the same ramp
(below), giving 0 to 34 against `chain`'s 35 phases.

Corroboration from shipped data: the only two burst lifetimes that are not the default 16 ticks are
18 and 22, against `acid`'s 9 phases and `fireexpl`'s 11 — `2 * Phases` in both cases, one full pass
under this clock and under no other divisor.


## Picture 34/36 polylines

`ANIM-BOLTDRAW-034` is partially retracted for its same-frame headline
scope and tag ownership; MAGIC-280 fixes link scope and the exact receiver.
The two picture ids that draw a path do not draw the projectile's
own sprite at all. Their draw arms iterate a list of 8-byte records held on the object (the list
itself, and the geometry that fills it, are [MAGIC projectile geometry](../magic/projectiles.md)):

```
for i in 0 .. count-1:            count = object+0x118, records at object+0x114, stride 8
    x = i16 record[0] - 8
    y = i16 record[2] - 8
    frame = phase                             picture 34
    frame = phase + 5 * u8 record[6]          picture 36
    blit(sheet, frame, x, y)
```

Three properties a consumer must reproduce:

- **The sheet is a constant per arm**, `projectiles.reg` record 34 and record 36, not the
  projectile's own picture field. Re-pointing either spell's art at another row moves nothing.
- **No facing is folded.** Neither arm reads the direction, and both shipped records carry
  `RotationPhases = 1`, which already disables the `Phases * facing` term. A bolt's apparent
  bend is geometry, never rotation.
- **The 8-pixel centring is an immediate**, not the record's `Width`/`Height` halves the routine
  computed for the ordinary path. A replacement sheet of any size other than 16 by 16 draws
  off-centre.

Every point of one figure carries the same frame for picture 34, so the whole bolt flickers as one.
For picture 36 the per-record byte is the chain-link index modulo 7, so each branch is drawn from a
five-frame block of the 35-frame sheet; the seven blocks repeat by index — the byte is a branch identifier, not an age.


## Bolt stamp blending and clipping

The fixed lightnin/chain sheets contain 5/35 frames, each 16x16. The two
arms call own-table .16a vt+18 with tableOverride=0 and mirror=0; receiver
R1785 selects sprite+1c and forward decoder R1518. Each stored point
causes one stamp, including duplicates. — MAGIC-280

Each literal W reads current old destination and writes the u16 sum of
sourceTable+W and a destination-table word. Normal destination offset is
2*entries+2*old+((W<<8)&0x1e0000). Selector 1 instead uses
2*(old>>3)+((W<<5)&0x3c000). For installed even words, L=(W>>9)&15.
Normal palette source scales by (L+1)/16 and old destination by (15-L)/16,
each separately quantized/packed. Low-memory source uses /18 and destination
row L, without the normal extra row. This is ordered table blending over
current output. — MAGIC-280

The active rectangle is [left,right) x [top,bottom). Each stamp is either
contained, wholly rejected or forward-clipped by literal run. Excluded
source words are skipped without framebuffer writes; point records are
unchanged. Normal insertion joins the projectile collection's ascending
bucket/node traversal before selector-3 bodies, markers/bars and shroud;
inside a bolt, indices ascend. Native buffer, packing masks, clip, stride,
tables and current collection were not captured. — MAGIC-280

Normal caster construction gives the full ramp. Direct 0x8b, spell 13 only
(MAGIC-281's spell-14 clause is retracted; MAGIC-287), starts phase -1 and
supplies five successful calls, giving 0,4,3,2,1. Source-cell 0x8c
picture 36 starts -1 with thirteen calls, giving
0,4,3,2,1,0,1,2,1,0,1,2,3. Loaded Prj state uses its saved phase/counter.
Geometry is invoked on each live action-1 call after phase selection and
before countdown decrement. Visible-frame scheduling remains Unknown.
— MAGIC-281

## Spell-effect presentation (`ANIM-044`…`ANIM-047`, late-pass scope amended)

The paced `0x401` tick drives both actor marks and projectiles. CUnit and CAirUnit invoke vtable
`+0x50` once before their action branch, and both bind it to the effect-list rebuild. A mark is
centred at

```
x = unit[+0x60] - Width/2 + dx
y = unit[+0x64] - unit[+0x68] - unit[+0x10] - Height/2 + dy - depth
```

Positive-depth marks draw before their actor body and non-positive marks after it, preserving array
order inside each pass (`ANIM-044`). Shield preserves the midpoint source order and appends every
Component A record before Component B; duplicate alpha stamps therefore remain visible
(`ANIM-045`).

Picture 51, Meteor, starts `actionphase=-1`. The driver increments before the draw, giving sixteen
phases:

```
phase 0..7   frame 8        y offset = 4*phase - 28
phase 8..15  frame phase-8  y offset = 0
```

It ends on frame 7 and never returns to frame 8. The world position stays at the accepted cell; only
the draw offset moves (`ANIM-046`).

The projectile registration slot is a no-op. The relevant map composition uses
the actual selector/storage join; the earlier universal unit-body wording of
`ANIM-047` is retracted (`ANIM-CATEGORY-084`, `ANIM-AIRPASS-086`):

```
earlier cell phases: alternate CUnit and CBackPack, then ordinary CUnit/static objects
within the main cell phase: area selector 1, wall_of_fire/wall_of_earth
complete registration-selector-3 (CAirUnit) shadow sweep
separate collection walk; projectile type interpretation remains Medium
area selector 0, freezing_cloud/poison_cloud
complete registration-selector-3 (CAirUnit) body sweep
later: marker/bar calls, then shroud
```

The complete projectile insertion/type population and native pixel overlap in
that collection remain Unknown. A dispatch order does not promise a particular
Meteor-over-unit pixel result (`ANIM-047`, amended).

## Target and source lifetime

Client aim uses only the target word key. A miss keeps the last aim; a later
hit on a replacement under that key supplies its point. Corpse stage5 releases
the numeric ID without freeing the simulation actor in that body. Native
same-key replacement before flight expiry and heap reuse remain Unknown.
— ANIM-164

Physical expiry uses the current simulation target. A selected new attack
retains that latch locally; executor acquisition can change it. Prepared spell
source cleanup uses owner loss rather than caster HP, and PointEffect retains
its victim pointer. — AI-471, MAGIC-297

The complete client sweep establishes actor drivers, deferred hash deletion,
surviving actor postpass and then projectile drivers at High. Full-frame,
dispatch-to-sweep and pixel-paint timing remain Unknown. Installed EN/RU
executables are byte-identical; unsearched lifecycle data and runtime locale
outcomes remain Unknown. — AI-474 (amended), ANIM-166

The selected client stage 5 branch unlinks and deletes its actor drawable;
stages 2..4 use a shared arm. The selected creation/update path
writes its supplied drawable on key hit as well as miss. Upstream allocation,
the complete sender/decoder link and native timing remain Unknown. — ANIM-163

The server stage 5 begins when a body's health falls below -600, with no class or hero
exception. — HERO-207

## Teleport cached origin and phase

Picture 60 increments actionphase, then assigns phase = actionphase - 1.
Its special drawer passes that phase directly, bypassing folded-direction
frame arithmetic. Normal construction starts remaining at 21 and actionphase
at 0; the bounded countdown model gives phases 0..20 and a later zero-count
return. This is Medium as a complete lifetime, with scheduling and the
unexpanded virtual callee remaining bounded. — ANIM-TELEPORT-168

The second record's destination-derived raw point coexists with the copied
source cache. Shared geometry reads that cache; the driver tail later copies
current raw coordinates into it. Actual first draw and external geometry/paint
order remain Unknown. — ANIM-TELEPORT-167

The draw reads only screen `+0x50/+0x54`: x = `+0x50` − trunc(width/2), y = `+0x54` − trunc(height/2) − `+0x10` − `+0x68`. Screen `+0x50` is the cache x shifted right by 3 minus 32 times the view x, so 8 fine units make one map pixel (ANIM-177); which call of `R0614` precedes the first drawn frame is not read (SAV-1203, SAV-1323). — MAGIC-704

In one EN run the first drawn frame of each of two Fire Ball projectiles read the `+0x50` stored by the `R0614` call of the same frame, equal to sar(`+0x28`, 3) - 32 * view x; the store made at creation was not drawn (`MAGIC-726`, High / Medium, amending `MAGIC-704`).

ANIM-PROJ-025's former decompiled picture-60 phase=actionphase clause is
partially retracted; the remaining driver clauses stand. — ANIM-TELEPORT-168

In one owner series both picture-60 records keep their stored points across the
caster's relocation, and actionphase plus remaining equals 21 in every stored
record. — SAV-1255, ANIM-TELEPORT-172

At a cast release the stored target `actor+0x5c` is passed as is; the prelude of the apply tests the target only against null (MAGIC-644; arms of ids 20, 6, 11 read it further, MAGIC-482); what a deleted target does is Unknown.

Of the shipped weapon spells, Fire Arrow, Lightning and Stone Curse read the target's virtual predicates `vt+0x2c` and `vt+0x34`, its owner and, for Stone Curse, the word `+0xca` at application, and, in the bodies read, no distance or sight; Prismatic Spray's selector ranks by distance and gates by visibility; the transport flight of Fire Arrow and Lightning is unread (MAGIC-645, Medium).

## Cast record segment distance

The cast producer `R0620` measures from the caster's raw point `+8`, `+0xc` to the target's footprint centre
`+0x58`, `+0x5c` (or, with no target word, to the caster's own `+0x88`, `+0x8c`): the 32-bit squares of the two
differences are summed and rooted in floating point, truncated toward zero by `__ftol`, and divided by 200 (picture
10) or 384 (picture 12) with truncation toward zero, into record `+0xa0`; the divisions apply to pictures 10 and 12 only, and the other arms store 13, 1, 21 or 0
(MAGIC-692, High / Medium; ANIM-147).
— MAGIC-692

The light-path selector word `L10964` has 12 direct references, all instruction operands; its two direct writes store 0 and OR 1, so no direct write sets bit 1. Three base loads of `L01509` (that address plus 0x80 is the word) and its pushed callees are unread, so the claim is Medium; the bolt draw's native framebuffer words are Unknown (`MAGIC-738`).

First-game unit shot and structures: the unit shot `R0603` is slot `+0x58` of the two unit vtables only; no structure vtable of the client has a slot `+0x58`; 24 of 25 `+0x58` call sites were not classified, so no structure drawable of the client reaches `R0603` is Medium (`UNIT-269`).

First-game unit shot creation phase: arm 7 of `R0548` builds the shot when phase `+0x94` equals the class record `+0xfc` and `+0xd4` is nonzero, with no class-identity test, so a class whose `+0x100` is not below its ShootDelay has its shot created at swing start plus its ShootDelay; the five classes `SAV-1157` leaves unobserved are not read for these values (`UNIT-270`, High / Medium).

In one EN run a class whose `+0x100` is below its ShootDelay still built each shot at the ShootDelay phase: class 65
at phase 22, class 79 at phase 10 (UNIT-388).

First-game geometry before the first draw: a unit shot and a spell's first record are created with raw equal to cached
position. The record sweep of the same 0x401 makes the first driver call, and the view rebuild of the next 0x402 derives
`+0x50` and `+0x58` before the draw. The driver's default arm (pictures 10 and 12) adds a step; pictures 34, 36 and 60 keep
raw; pictures 20 and 30 put raw at the aim when the target is found. A record created with segment count 0 is deleted by
that call and never drawn. A default-arm record is first drawn at least one step past its origin (Medium); the raw point of a
bolt or Teleport record is not moved by the driver (`ANIM-312`).

In one EN run the server sends came before the dequeues in 1 525 of 1 543 sub-ticks, and in 184 of 185 with the driver
logged the unit drivers came last; a new action's first driver phase was 0 in 40 of 40 changes (ANIM-323).

In EN runs the Teleport destination was drawn before the source, except for a source id ending in 0xF, where the
source came first (ANIM-324).

In one EN run a Lightning record was made in the sub-tick of the release, drawn in the same one in 39 of 53 records,
built its path in 13 calls and was removed 13 sub-ticks after the release (ANIM-325).

A cast of a map structure reaches the client only for spells 1, 2 and 13 (message 0x8b) and 14 (0x8c). For 0x8b the record starts at the
centre of the entry's cell, third coordinate 0, and the arm asks once for the sound of slot picture + 500. The other spells show their effect only.
The message names no structure, and no structure animation was found with a cast (Medium) (ANIM-491).

The painter draws every flying record with no fog or dark test, whatever cell it is over. The shroud is painted last and covers the picture
cell by cell: black over a never seen cell, darkened over a fogged one (ANIM-525, High / Medium).

A projectile, burst or transient picture stands on the ground height at its point: a bilinear mix of the four signed corner bytes in steps of
1/32 cell, each division cut toward zero. An area effect stands once per cell, at the middle between the smaller screen row of the two top corners
and the larger of the two bottom corners, with no weight for the place inside the cell (ANIM-550).

The place of that picture is worked out at every draw from the corner rows, and these are rebuilt before every paint. The effect stores no place, so a
changed ground height moves it at once (ANIM-591).

The Meteor piece starts at phase -1. The driver raises the phase and then tests it against 8, so the sound comes on the ninth step, with the first
impact frame (ANIM-551).

When record word `+0x28` is nonzero, the default draw shows the boundary sheet if the picture has one, without a read of Smoothing. With the word zero it draws the base
sheet alone. Pictures 34, 36, 51 and 60 and area effects draw the base sheet only (SPR256-191).

A flying record is drawn at shade row 0 whatever cell it is over. Row 0 is twice the palette colour, limited to 255. Sheets with their own palette use the global
tint in it; the others share `projectiles.pal` without the tint (SPR256-205).

## Altitude of a record

z moves like x and y, by (aim z - z) / steps left, and lifts the picture by z pixels. The end counts steps and does not test z. The producers read start z at 0,
except the second record of picture 60, which takes its aim z. Aim z is a drawable's height `+0x10`: the target's, or the caster's in the cast maker (Medium for
"every producer"). Pictures 0x14 and 0x1e and the bolts leave z alone (ANIM-561, High / Medium).
A standing flyer has height 0 and is drawn at the ground point of its cell; the 16 of its constructor was never seen after the start (ANIM-561, seen for six bats).
A flying unit is drawn by the routines of a walking unit. It never rises when it moves or lands when it stops (Medium; bats and one dragon): its height is 0 in flight and in every logged call of the shot driver. A standing bat casts its shadow on the ground beside it (ANIM-770, High / Medium). A dragon in flight reads height 0 too (one reading between cells). So do a bee and a ghost (ANIM-770). Both reach the walkers' shadow draw. With the light angle written to 1.0 or 1.2 the Ghost's shadow is clear, the Bee's not (Medium). At 0.087, near noon, no unit showed a shadow. Dead, they leave no picture. (ANIM-803, High / Medium)

## The burst of picture 13 after a LOAD

The burst enters its 3x3 cells into the view's table at action phase 4 and marks their tile words at phase 8. The cell comes from the cached point, which a SAVE does not
carry. At the first driver call after a LOAD the cell is (0,0), so a burst saved at phase 3 or 7 acts on the map corner. A paint after that call restores the cell.
(MAGIC-909, High / Medium). The marks go to the cells (0,0), (1,0), (W-1,0), (0,1), (1,1) and to four words before the plane; no SAVE keeps them (SAV-1203, SAV-1150).

The burst's own cells are not lost: the server marks them at the burst, the SAVE keeps that mark, and the LOAD shows them black from the first picture, also when the SAVE came before phase 8. No new flame starts after the LOAD (Medium) (SAV-2221, High / Medium; it amends MAGIC-909).
Flames already lit go on only in the same run of the program (MAGIC-972, seen).

- First game: the burst record of a catapult shot over 1448 units exists four steps after the release. The transport is first visited one step after the release, fires on the third and its inner effect, behind the last node, runs on the fourth (Medium) (SAV-1154 and SAV-1149, amended by the order of MAGIC-435).
- First game: a burst's fifth driver call (phase 4) marks cells of its 3x3 block in a view table wall_of_fire also fills. An entry lives 22 passes of 0x401, a repeat restarts it; it draws a flame and light (no other remover found: Medium); an entry outlives a map change and a LOAD in the same run (MAGIC-972) (MAGIC-948, High / Medium, amending SAV-1151 and MAGIC-WALLFIRE-058).

## Ten named questions about the first game

- First game: a burst (picture 13) is drawn with no test of sight or fog, on nobody's behalf. Message 0x86 goes to every connected player, and each client keeps it as a record of its own local player (other senders and other makers of such a record were not searched: Medium) (ANIM-631, High / Medium).

## Unread routines of the client, third part (first game)

- First game: no reset of the map view empties its table of burning cells. Entries left when a map ends keep their cells and run out the rest of their 22 passes on the next map or after a LOAD in the same run (picture and light only, and no other emptying: Medium; seen after a LOAD in the same run, the next map not run) (MAGIC-972, High / Medium).
- First game, tables of the map view: no limit but the 16-bit number. A record for a unit number already there updates that thing. A shot takes the next number untested, so after 65,536 shots a former one still there is replaced and not freed (Medium) (ANIM-710, High / Medium).

## ROM1 program paths

A flyer's drawable is made at height 16. The state arm at L16034 stores 0 for every unit. The
placement call at L04897, also 0, belongs to a sack. The two calls of slot +0x54 for a unit pass
height 0 (HERO-329). No movement message was found that lifts a target, a flyer included (Medium).
(ANIM-561)

## Picture and target lifetime

In ROM1 RU the point effect uses the retained victim even after movement. Loss of the victim's owner skips application. Loss of the source's owner clears the child's source. A missing picture key does not determine the simulation pointer.
The target is dereferenced before the null check. Whether LOAD or deletion
supplies an invalid pointer and what happens then are Unknown. — MAGIC-293
