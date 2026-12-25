# ROM2 automatic casting

The selected RU human support routine reads the owning Player's preference
byte. Three cumulative masks select Minimum, Average and Maximum; the
command's selected offensive spell is separate. Local order routes, attack
range and primary dispatch have static evidence. The cycle modifier is Ctrl. Update cadence, final lifecycle values and whole-policy EN/RU parity remain
Unknown.
— R2-ENGINE-345, R2-ENGINE-350, R2-ENGINE-361, R2-ENGINE-366,
R2-SESSION-152, R2-SESSION-153, R2-ENGINE-396, R2-ENGINE-397,
R2-ENGINE-400, R2-ENGINE-401, R2-SESSION-163, R2-SESSION-164

## Controls and feedback

| Level | Level mask | EN label | RU source view |
|---|---|---|---|
| Minimum | 0x08 | Minimum | Минимальный |
| Average | 0x18 | Average | Средний |
| Maximum | 0x38 | Maximum | Максимальный |

The selected RU options combo 0x8d uses dialogs source indices 171..173 and
applies selected indices 0/1/2 as these masks. Controls 0x83/0x84/0x85 use
indices 167/168/169, named Own/Allies/Neutral in EN and Своих персонажей /
Союзников / Нейтральных in a CP1251 RU view. Apply independently adds target
masks 1/2/4 to the selected level mask. The selected loader binds the dialogs
receiver to main/text/dialogs.txt; complete native encoding and rendered RU
glyphs remain Unknown. — R2-ENGINE-345, R2-ENGINE-360, R2-ASSET-085,
R2-ASSET-088

The selected EN/RU third key maps route input 0x55 (U) to the cycle arm.
That arm cycles only while Ctrl is held
(R2-ENGINE-1181).
The local cycle
preserves target bits 0..2 and changes 8 -> 24 -> 56 -> 8. This is a bounded
numeric input route, with Medium physical-control confidence. The separate
object+0x54 storage clause of R2-ENGINE-359 is partially retracted.
— R2-ENGINE-345, R2-ENGINE-359, R2-ENGINE-366, R2-ENGINE-400

The acquired EN/RU key bodies require application DWORD+0x404 (EN) or
+0x41c (RU) to equal 1 and view+0x80 to be nonnull. Nonzero application+0xc0
forwards input through another object's virtual+0x6c before the key arms.
Paired options fragments form the same level masks 8/24/56 and add target
choices 1/2/4. These local tests and writes are High; complete physical input
and transport composition remain Medium. The flag that gates the cycle is the state of Ctrl (R2-ENGINE-1181).
— R2-ENGINE-400

After cycling, the selected RU arm requests patch-pool indices 115..117
and passes the text with argument 2000 to the view's text-state helper.
The receiver loads patch/patch.txt, separate from main.txt. The text helper
loads its third argument and forwards it with receiver+0x2c to L2.01545,
outside the acquired ranges. The final field holding the value, its units,
actual feedback strings, persistent panel state and sound remain Unknown;
main.txt autohealing labels do not supply this binding. The object+0x54
storage clause of R2-ENGINE-359 is partially retracted.
— R2-ENGINE-359, R2-ASSET-088

## Owner scope and lifetime sources

The sender carries a Player identity and application preference DWORD.
Compatible local EN/RU receive arms use packet word +5 to look up a Player,
then copy packet byte +0xe to that Player's preferences+0x20. No actor or
Group identity occurs in the sender payload. This supports owner scope at
Medium; complete subtype dispatch, selection/Group interaction and ownership
changes remain Unknown. — R2-ENGINE-345, R2-ENGINE-361

Application constructors set DWORD+0x24 to 0x19 (Average plus own target),
and registry AutoCasting transfers four bytes there. The acquired RU Player
preferences constructor instead sets byte+0x20 to 0xff. Paired EN/RU
serializers request a 36-byte raw block in both directions. Complete successful
preference-block LOAD restores the saved byte; later refresh and the final
cold-LOAD byte remain Unknown. Aligned EN/RU setup excerpts both resend the
application policy, but complete delivery and transition precedence are
unjoined. New-game, mission-entry, town and postmission winning values remain
Unknown. No complete town/departure parent chain was acquired.
— R2-ENGINE-345, R2-SESSION-150, R2-SESSION-152, R2-SESSION-153,
R2-ENGINE-401, R2-SESSION-163, R2-SESSION-164

## Casters and support attempts

The acquired RU idle and attack callers test mage flag actor+0x4c &4 and
owner Player kind+0x2c == 0 before human support. The attack route can attempt
support after ordinary attack preparation when command range+0x14 is below 2.
Nonzero owner kind reaches separate computer policy. These routes do not
establish admission for every class, hire, summon, converted unit or current
order. Support in all moving, holding and retreating states and attempts per
simulation tick remain Unknown. — R2-ENGINE-351, R2-ENGINE-362,
R2-ENGINE-396, R2-ENGINE-398

The attack helper chooses the selected spell's range when the spell exists
and current mana covers its cost; otherwise it uses actor attack range+0x12c.
The attack planner writes this range to command+0x14 before its conditional
support call. The unsigned byte below 2 is a range gate. Support execution
relative to the actor's strike in one parent update remains Unknown.
— R2-ENGINE-397

## Scheduling, orders and actor states

The acquired RU scheduler traverses the reached actor collection and calls
its order selector. The qualifying idle human mage path has one support call
per wrapper invocation. The scheduler's parent and interval are unjoined.
The wrapper and support body do not test primary+9; primary dispatch still
takes priority over prepared+8. Local calls do not establish attempts per
tick or a universal busy/cooldown contract. — R2-ENGINE-396

The acquired numeric order table routes order 2 to coordinate movement,
3 to attack, 12 to idle, 13 to targeted cast and 14 to another cast helper.
Order 27 sets actor state 27 without a planner; default routes through the
idle wrapper. The order-2 branch prepares movement while destination differs
and an arrival order when equal. It does not directly call human support.
Named hold and retreat input bindings and other support events while visibly
walking remain Unknown. — R2-ENGINE-398
Among the RU input cells read no order is a hold (Medium; EN not read). — R2-ENGINE-1627

Actor state 16 exits the acquired actor step. Its living branch requires
positive health; actor+0x3c = 0 makes the acquired command-skip predicate true.
The dispatcher tests effect mask 0x40000, then installs primary 4 only when
primary+9 is zero. Its primary-4 branch sets actor state 27 and tests the mask
again, retaining the command while present and clearing it when absent.
Named stun mapping, Slow timing and invisible-caster admission remain Unknown.
The proposed Invisibility effect's absence gate is not a universal caster
suppression rule. — R2-ENGINE-399

RU support stops after the first prepared order. Every attempt needs the
spell in actor book+0x140 and current mana at least its spell cost. Each stage
has an independent threshold on the same current mana; thresholds are not
additional deductions. — R2-ENGINE-346, R2-ENGINE-347, R2-ENGINE-348

| Stage | Additional gate | Ordered attempts |
|---|---|---|
| Minimum | bit 0x08; mana >=5 | self Heal 24 if HP differs from maximum; self Shield 27 if absent; listed Heal target |
| Average | bit 0x10; mana >=10 | for each candidate, Bless 20 then Haste 21 |
| Maximum | bit 0x20; mana >=40 | for each candidate, Air protection 13, Earth 19, Fire 4, Water 8, Invisibility 12; fallback self Invisibility 12 |

Candidate Heal requires list count greater than one. It retains the first
strict minimum of signed integer HP/maximumHP and requires that quotient
below 1. Equal scores preserve the first candidate. Average/Maximum are
target-major. Effect absence and spell range also constrain each attempt;
Bless has an additional unread predicate and candidate Invisibility excludes
self with its recorded relation condition. — R2-ENGINE-346, R2-ENGINE-347

## Candidates, relation and range

The selected support body feeds caster+0x70 to a spatial candidate builder,
then filters that result with a second builder. The population at +0x70 is
not proved to be the UI selection or Group. The spatial marker's callees
prevent a complete sight, occlusion or physical-radius contract.
— R2-ENGINE-364

The second builder excludes candidate state 0x10, separates relation bit 1
into a different list, and conditionally filters effect 0x1000. With that
effect, relation byte exactly 2 passes; otherwise a member of caster+0x70
must pass an unread helper comparison against its command byte+0x71.
Support consumes the relation-bit-1-clear list. These are local predicates,
with Medium complete membership confidence. — R2-ENGINE-364

The selected second-stage list appends at its tail and iterates next nodes,
so it preserves that builder's input order among admitted support candidates.
Heal ties and target-major buffs inherit this order. Upstream creation,
selection, distance, ID and LOAD priority remain Unknown. — R2-ENGINE-365

Later affinity accepts self unconditionally. Other observed branches accept
same owner with preference bit 1, relation bit 2 with preference bit 2, or
relation&3 == 0 with preference bit 4. The named self attempts bypass these
target toggles. Other consumers and the full relation grammar remain Unknown.
— R2-ENGINE-348, R2-ENGINE-360

Range uses the word returned by the position getter and compares a packed-byte
Chebyshev metric to spell byte+9. The getter reads its object's word+2; the
metric returns the maximum absolute difference between the unsigned low-byte
pairs. Physical coordinate units and complete sight semantics remain Unknown.
Self Heal, self Shield and fallback self Invisibility bypass this wrapper.
— R2-ENGINE-348, R2-ENGINE-364

The metric compares the packed bytes of its two arguments, so it has no
body-size term. Whether the packed word is the unit's anchor cell is read for
one RU writer only (R2-ENGINE-1137, Medium for other writers). Its eight RU
scan hits lie in L2.06342..L2.06343, after support entry L2.01512; they are
not read as call sites, and computed calls are outside the scan. In the bodies
read, a book cast at a unit (order 0xd) does not call it: the prepared-8
handler admits by edge distance to the target's nearest body cell against spell
byte+9, except for a self target.
— R2-ENGINE-1143

## Prepared support and player orders

Support marks command+0x60 = 1 and prepares byte+8 = 8, target+0x28,
spell+0x30 and spell range+0x14. It records target pending spell ID and tick.
Successful preparation is not an applied effect. Buff attempts suppress
literal pending ID 20 within absolute tick difference 20; this is not a
universal per-spell cooldown. — R2-ENGINE-349, R2-ENGINE-363

At every ally buff attempt, the Maximum ones (Protection from Air, Earth, Fire
and Water, Invisibility) included, the pending-ID test follows the admission,
range and effect-bit tests and compares the ally's pending ID with 20 (Bless),
not with the attempt's own ID; by the code read, a pending Bless prepared 20 or fewer clock units ago skips the attempt (Medium: other writers of the pending ID and the time the effect bit appears are not read). The self Invisibility attempt has no pending-ID test.
EN and RU bodies are equal after masking. — R2-ENGINE-3550

The dispatcher handles a nonzero primary byte+9 before a prepared byte+8.
Prepared byte 8 indexes slot 7 and reaches RU L2.01552. The local self/pass
branch initializes primary cast byte 2, phase 0, actor state 13, target and
spell. The other branch prepares an approach and actor state 1. The approach
helpers and successful movement remain unread. The acquired primary branch
increments phase and calls an unread cast-delivery helper at phase 3.
Nonzero actor completion byte+0x136 clears primary+9. Complete effect
application and parent timing remain Unknown. — R2-ENGINE-363, R2-ENGINE-396

Several sampled setters clear pending byte+8 and the support flag; the two
order-1 setters store byte+8 = 1. Interruption after primary cast
initialization is read in R2-ENGINE-545. Whether the former order resumes and
how often support tries remain Unknown. — R2-ENGINE-362, R2-ENGINE-363,
R2-ENGINE-541, R2-ENGINE-545

## Selected offense, computer policy and locales

RU selected-spell policy reads command byte+0x78 and dispatches IDs 1..28;
it does not iterate the book to choose a replacement spell in that body.
The selected owner-kind branches use different computer offensive and
support routines. Admission of every computer unit remains Unknown.
— R2-ENGINE-350, R2-ENGINE-351

A computer mage chooses book spells only through the offensive choice
(attack planner) and the heal routine with its support choice (idle
wrapper); each has one direct caller per root, and the priority routine has
no direct reference in any form searched (R2-ENGINE-1244, R2-ENGINE-1250;
"only" and "computer" at Medium; cadence Unknown). Heal goes to the caster
when hurt, else to the first wounded unit of the Heal-radius area list that
the relation filter keeps (bit 2, any owner; bit 2 as allied is Medium); Shield to the caster when its
effect bit 27 is clear; at full mana one drawn Defensive book spell to one
drawn list member of the caster's owner, the caster included (Medium)
(R2-ENGINE-1245). Heal needs mana above 10; the spell and member draws are
uniform over the candidates if the divisor stays 0x8000 (R2-ENGINE-1246,
Medium for the divisor at each draw). The offensive choice draws one book spell of ids
1..28 whose Defensive value is not 1, cost at most mana, and casts it at the
victim; at Mind above 59 a draw below 30 of 100 casts no book spell and
sends it back to the planner (R2-ENGINE-1246, R2-ENGINE-1247). The three routines never choose Slow (29) from the book (the loops stop at 28);
that no other routine chooses a book spell is Medium (R2-ENGINE-1244).
The per-spell census of the 29 spells is R2-ENGINE-1248; the EN bodies equal
RU after masking (R2-ENGINE-1249).

In a Group pass (counter test read in RU; EN Medium) the heal routine runs for a computer mage member without a
target, or for every member under programme 19; runs outside the Group pass
are Unknown (R2-ENGINE-1420; R2-ENGINE-1244 for the routines).

EN/RU acquired third maps, cycles, receiving byte widths, options masks and
36-byte preference widths agree. Their key-mode field offsets differ:
EN+0x404 and RU+0x41c; both test literal 1. Both aligned setup excerpts resend
application policy. The earlier paired constructors and registry transfers
remain bounded local evidence. Full support, order/status admission, cadence,
SAV precedence, feedback and lifecycle equivalence was not measured.
— R2-ENGINE-345, R2-SESSION-150, R2-ENGINE-366, R2-ASSET-085,
R2-ENGINE-400, R2-ENGINE-401, R2-SESSION-164

## Blizzard candidate boundary

The inspected RU offensive candidate loop tests IDs 1..28, a nonnull spell,
sufficient mana and cached spell flag +0x0a=0. Row 7 has no explicit exclusion.
The stored Defensive value -1 is not bound to that cached flag in the read
population. Actual Blizzard admission, selected choice, caller reachability
and EN choice parity remain Unknown. The local conditional test is Medium;
no original cast was observed (R2-SESSION-162).

## Player order machine

The acquired setters store unit order code +0x50 and command-object parameters
at once. They reset unit state and prepared byte +8 (0, except the two order-1
setters store 1), without directly writing primary byte +9. Unit +0x50 and
command-object +0x50 are distinct. The inherited L2.01576 reset chain stores
unit order 0xc through L2.02637, then command-object +0x50 = 1; that last write
does not set unit order 1. — R2-ENGINE-541, R2-ENGINE-555

The 255-cell primary table maps +9 of 1..4 to strike, cast, step and hold;
5..254 reaches the local clear arm (+9 = 0, state 27), and 255 reaches an arm
that retains +9 with state 27. All primary arms reach a common tail. EN/RU
tables agree. The acquired RU writer sites include executor and action
initializers, plus two 0xff-to-0 clears in the single planner L2.02864.
The encoded-store census is bounded; called and bulk-copy effects are not
excluded. — R2-ENGINE-542, R2-ENGINE-553, R2-ENGINE-554

The acquired RU planners store prepared +8 constants and can call setters:
L2.02872 calls L2.02878; L2.02865 calls L2.02637. The table and individual
stores are High; per-order closure and inherited reset effects are Medium.
The helper containing L2.02866 calls the cast initializer, but its order
reachability is Unknown. — R2-ENGINE-555

Before L2.02865 branches, its ring search fills the collection; an empty
one leads to L2.02637 (R2-ENGINE-1183). Order 8's planner stores prepared 4
when it approaches and returns for prepared 5, 6, 8 and 9 (R2-ENGINE-1184).
Its helper plans spell 0x18 through cast planner L2.01524 when the spell's
word +0xc is at most the defender's word +0x9a (R2-ENGINE-1185).

Order 0xf is the structure order. Its setter (RU L2.02809) stores unit +0x50
= 0xf and, on the command object, +0x68 = the building, +0x14 = range 1, 2
or 3 by building byte +0x60, and +0xa = the building's cell word, plus 0x101
or 0x202 for ranges 2 and 3. Planner L2.02875 stores prepared 0xf; prepared
cell 14 calls the state-15 handler with +0x68. Message type 0x24 reaches the
setter through a lookup of the building by ID; other producers of order 0xf
were not searched. — R2-ENGINE-607

The primary strike, cast, step and hold arms do not dispatch prepared +8.
Strike clears +9 when phase > 2 and +0x136 is nonzero; hold clears it when
mask bit 0x40000 is absent. A cast passes init, routine try, wind-up and
recovery; mana subtraction is once per call that reaches delivery, with
zero-return reachability still open. Wind-up lasts byte +0x134 actor steps
with the apply in its last step, and recovery the count of R2-ENGINE-1261;
a Delivery 2 spell's effect object enters the effect list max(1, floor(distance / Effect Speed)) steps after the apply (steps counted until the effect object enters the effect list, Medium, one step per session tick assumed; the effect object's own step is Unknown) and a Delivery 1 spell's at the apply
(R2-ENGINE-1262, R2-ENGINE-1567, R2-ENGINE-1568, R2-ENGINE-1569). Movement local flow in L2.02848 and
L2.01578 is acquired; unread callees still prevent guaranteed movement.
— R2-ENGINE-543, R2-ENGINE-544, R2-ENGINE-545, R2-ENGINE-546,
R2-ENGINE-556, R2-ENGINE-1261, R2-ENGINE-1262

Delivery 2 flight steps, floor(distance / Effect Speed) with a minimum of 1, at 256 position units per cell, counted until the effect object enters the effect list (Medium). The rows 10 and 11 are Medium: the delay word 5 sent for these rows has unread receivers, and the figure holds if the word does not act:

| Spell row | Effect Speed | Adjacent (256) | Adjacent diagonal (362) | 7 cells (1792) | Claims |
|---|---|---|---|---|---|
| 1 Fire Arrow, 5 Ice Missile, 16 Diamond Dust | 200 | 1 | 1 | 8 | R2-ENGINE-1568, R2-ASSET-333 |
| 2 Fire Ball | 384 | 1 | 1 | 4 | R2-ENGINE-1568, R2-ASSET-333 |
| 10 Lightning, 11 Prismatic Spray (Medium) | 60 | 4 | 6 | 29 | R2-ENGINE-1568, R2-ASSET-333 |

A zero +9 alone does not guarantee new-order dispatch. The executor entry
must admit the unit, the effect-mask test must not reinstall hold, and +8
must select a valid prepared handler. Order 1 is prepared by its setter;
other setters clear +8 and depend on a planner pass. A handler may still
fail its helper test. The common tail can overwrite +9 with 0xff for block
+0x98 nonzero and unit order 0x18, clear +8 or call reset/replanning helpers.
Complete interruption, flag coexistence and eventual execution remain Medium;
there is no next-call guarantee for the 5..254 clear arm. — R2-ENGINE-556,
R2-ENGINE-560

RU command word +0xb0 carries a cell copied from record kind 0x17, not an
order. With +9 zero and the position test admitting, the executor calls
L2.00093 with its two bytes and then clears the word. Guaranteed relocation
and writer completeness remain Medium. — R2-ENGINE-557

Record kind 0x17 is the cell move event: placement of an occupant of kind 1 or
2 stores the record's target pair in +0xb0. — R2-ENGINE-1778

Acquired scheduler wrappers and E8 hit counts do not establish planner
cadence. The actor-step executor call is conditional in standing evidence;
the other site's containing loop, L2.02880, is inherited. Raw pointer
occurrences do not identify vtables. Cadence and pointer dispatch remain
Unknown. States and locale comparisons retain their listed bounds; acquired
RU planner and movement flow is distinguished from unread branch selection,
callees, tail composition and EN counterparts. — R2-ENGINE-547,
R2-ENGINE-548, R2-ENGINE-549, R2-ENGINE-558, R2-ENGINE-559, R2-ENGINE-561

## Pocket flight, Teleport flight, staged areas, fallen units, hostile Heal, support relations, hired thresholds

In RU a refused flight in a pocket closed by terrain walks toward a cell at most 3 cells away for a unit inside the 8 .. size - 9 band; the route is not emptied when the route search's stand-in is another pocket cell, and then the order-1 branch is not entered and each Group pass stores the walk order again (R2-ENGINE-1787, amending R2-ENGINE-1498, R2-ENGINE-879 and R2-ENGINE-871; Medium); the own-cell stand-in case is open, and the outcome in play is Unknown. A computer mage that can pay Teleport casts it at a cell scanRange + 1 cells from its own cell, away from the hostiles' mean point along the major axis, clamped to the map band; the move happens when the landing test accepts the cell (Medium for the arguments; High for the arithmetic of `L2.02454`); with the hostile outside the flee list the idle planner gives prepared 6 on a hostile in range, else 0xb and, for a damaged mage with Heal, a self-Heal, and no walk (R2-ENGINE-1788, amending R2-ENGINE-1418 and R2-ENGINE-506; the caster's cell 40 ticks after the cast is Unknown).

Acid Stream and Blizzard accepted at one wind-up both attempt on area update 1; a first cell outside the band or rejected moves the first paint to update 4 or later (R2-ENGINE-1789, amending R2-ENGINE-812; Medium).

A fallen unit keeps running its Effect timers in each actor step before the health test; the fall sets the counter +0x6c to virtual +0x74 - 1 (the row value at index 33; for a Human the value at index 23 or the constant 8; counted in actor steps), and the death loop ends Poison with no further start (R2-ENGINE-1790, Medium; amending R2-ENGINE-1576 and R2-ENGINE-1534). From -3, a Poison Cloud of power P takes m = 2 + floor(2P/45) on each eighth timer call, and the unit dies on the first step after the counter at which health is -10 or below; the refill's loss below 0 comes on top (R2-ENGINE-1791, Medium):

| m (power P) | Start that first brings health from -3 to -10 or below, for word `+0xc6` = 0, ignoring the refill's loss (Medium) | Claim |
|---|---|---|
| 2 (P 0..22) | 4th | R2-ENGINE-1791 |
| 3 (P 23..44) | 3rd | R2-ENGINE-1791 |
| 4..6 (P 45..112) | 2nd | R2-ENGINE-1791 |
| 7 and above (P 113 and above) | 1st | R2-ENGINE-1791 |

The RU Heal arm refuses a target whose Player the caster's Player row marks hostile (bit 0), before its health tests; a refused Heal runs none of the arm's callees, while the apply head's cast award has run under its gates (bit 2, no item, mage, row parameter 2 nonzero) and the mana was paid at the cast (R2-ENGINE-1792, Medium for the argument roles; it amends R2-ENGINE-487 and the partially retracted R2-ENGINE-026).

The player support sweep heals only members of the builder's list +0xaa8 (the caster's bit 0 toward them clear) that pass the affinity; with Neutral alone the diagonal 0x12 refuses own units other than the caster, and a Player at relation 3 is not in the list the Heal walk reads (builder `L2.01515`) (R2-ENGINE-1793, amending R2-ENGINE-360 and R2-ENGINE-1200; Medium in play: the diagonal can be rewritten by script action 10, and `L2.01514` and `L2.01520` are unread). The relation matrix holds one byte per ordered pair of Player numbers at Session + 0xa8c4 + 70a + b; bit n is value 2^n:

| Bit or value | Use | Claim |
|---|---|---|
| bit 0 | the row's Player holds the column's hostile: hostility predicate, support builder, Heal arm | R2-ENGINE-1794 |
| bit 1 | ally: support filter, affinity Allies test | R2-ENGINE-1794 |
| low two bits 0 | affinity Neutral test | R2-ENGINE-1794 |
| bit 4 (0x10) | copied in reverse into the client word by the EN server routine `L2.01852` (EN read, RU not read) | R2-ENGINE-1794, R2-ENGINE-826 |
| 0x12 on the diagonal | map build and the original's saves | R2-ENGINE-1794 |
| (old & 0xfc) + low8(p2) | script action 10, which can store 3 | R2-ENGINE-1794 |

For a Human built by `L2.00130`, a hire or a map Human, no direct call reaches the loader or the threshold setter: the Unit constructor's default name has length 0 and the setter would read the Unit slot +0x30; command +0x40, +0x44 and +0x4c are 0 after creation, with a book or a bow (R2-ENGINE-1795, amending R2-ENGINE-1606, R2-ENGINE-506, R2-ENGINE-1001, R2-ENGINE-1002 and R2-ENGINE-777; Medium).

Cross-reference (R2-ENGINE-2153): a type-6 record changes its unit's definition values only through 0x24 and 0x26, which, when not -1, replace health `+0x94` and healthMax `+0x96` after the row load and, in the Units arm when `+0xd8` is not 2 and `+0x74` is 0, after the difficulty factor (0.5 or 1.5 in EN and RU); the person arm drops an equal pair; the stores run only for an actor whose word `+0x0e` is nonzero (Medium for the composition; 0x0a and 0x20 have no reader in the census, Medium).

The step cell the Defend order stores (R2-ENGINE-1184) goes to command +0xa with prepared 1 and to the walk start L2.02867 (RU, Medium; R2-ENGINE-1929).

Drain Life and Stone Curse read the target's Astral word `+0xcc` and Earth word `+0xca` as signed numbers and scale by (100 - word)/100 with a signed divide that truncates toward zero; neither arm bounds the word. A negative word therefore raises the Drain Life drain above its roll before the health + 10 cap, and raises the ceiling of the Stone Curse duration draw (draw per R2-ENGINE-025, Medium) above trunc(240 x P x m / 100). The Human recompute clamps these words to 0 or above after its fold (R2-ENGINE-029); whether another writer or class leaves one negative is not read (Medium) (R2-ENGINE-2232, High / Medium; EN and RU).

Fire Arrow, Ice Missile and Diamond Dust deliver their damage through the single-target spell object, whose step calls the damage object only when the target's owner pointer `+0x14` is nonzero. A living unit with no owner therefore takes no damage from these spells; the damage object has no target-owner branch that changes the amount, in either root, and the RU resolver's owner tests change none; the EN resolver stays Medium (R2-ENGINE-753). Fire Arrow reaches this step through the projectile of R2-ENGINE-452 (the vtable slot holding RU  x L2.08110 was not read), and Ice Missile and Diamond Dust ride on R2-ENGINE-452 (R2-ENGINE-2233, High / Medium; RU, and EN for the step and the damage object).

Heal tests only the caster's hostility bit toward the target's Player, health above -10 and the health restoration word `+0x98` nonzero; it does not test the target's class or whether it is wounded. A unit whose `+0x98` is 0 is not healed at all: the arm leaves before the roll. Otherwise the amount is base + U[1, spread], cut to maximum minus current health (R2-ENGINE-2235, High / Medium; EN and RU).

Prismatic Spray, from a book or an item, applies every victim at the cast step (step mapping Medium, R2-ENGINE-1262; scroll Medium, R2-ENGINE-1569): the cast routine calls the per-victim apply on the target and then each secondary victim before it returns, and the apply that other spells get when the wind-up `+0x134` has run is skipped for spell 11 by the target apply head (state 13); a point cast enters state 14 and calls the per-victim apply directly, and whether an order for spell 11 can enter state 14 is not read (R2-ENGINE-2236, High / Medium; EN equals RU; amends R2-ENGINE-1262 and R2-ENGINE-027). The step at which each victim's health changes is Unknown.

## Book and item casts, potions, school experience and kill value

A cast subtracts mana only when the caster's byte +0x4c has bit 4 set and the cast uses no item (+0x68 is 0); it then subtracts the spell's cost word +0xc from mana +0x9a. In the cast routine of the EN client, the RU client and the RU server, a caster whose byte +0x4c lacks bit 4 has no cost compared or subtracted; a caster with bit 4 and no item pays the word +0xc. That no other path charges mana for a cast is Medium: only word stores to +0x9a were censused (R2-ENGINE-2255, amending R2-ENGINE-544 and R2-ENGINE-018).

In RU, the school experience of a cast takes its cost from parameter 1 of the row the spell ID selects in the table at L2.08633, and the slot body reads no spell word +0xc. That this table is the Spells table and parameter 1 the Mana Cost column is Medium (R2-ENGINE-2256).

In RU, the bodies read of a Stone Curse cast from a staff (cast routine, point apply, Stone Curse arm, common suffix) call no award slot: the point apply's +0x70 call needs caster +0x68 = 0. The callees listed in the card are unread, and the census attributes calls to the nearest prologue, so the whole path is Medium (R2-ENGINE-2257, amending R2-ENGINE-487).

In RU, a kill pays the killer trunc(0.5 x V), where V is the victim's stored value +0x1c. For a human, Human slot +0x5c stores V = trunc(0.01 x the sum of the five school experiences). Template load, the item routines and item use call that slot; the award, a skill raise and recompute do not in the RU bodies read (Medium for completeness). Experience gained since the last call therefore does not count in V in those bodies (R2-ENGINE-2258, amending R2-ENGINE-480).

In RU, the item cast takes one unit of the bag item at the message's bag position. The arm that takes the bag item reads no item class; whether the client sends the message for an item without a castSpell first effect is unread. It casts only when the item's first Effect has tag 0x29 (castSpell). An empty Effect list or another first tag ends the arm after the take; no code in the arm puts the item back (Medium that it is lost). On the cell path, a spell whose row parameter 4 is not 2 returns the item to the bag (R2-ENGINE-2259, amending R2-ENGINE-405).

Item use reads no charge count. A potion Effect with flags 0 becomes singleuse (8). An Effect with neither bit 1 nor bit 2 in its flags, such as singleuse or charges alone, fails the entry test of attach and starts directly, once. A health Effect raises health up to the maximum, and a mana Effect raises mana up to the maximum. A drinker at health 0 or below gets the item back unchanged. No installed MagicItems or Spells row uses the charges keyword (R2-ENGINE-2260, amending R2-ENGINE-1831).

Such an Effect starts without a record, so a repeat does not renew it. Its stat delta adds again: attribute words cap at 100, and modifier bytes add unless the singleuse flag is set. No maximum is taken and the Effect is never linked, so no timer ends it; whether recompute (slot +0x58, unread) drops the added value is Medium, and no installed row reaches the case. The same-ID renewal applies only to Effects that pass the entry test (R2-ENGINE-2261, amending R2-ENGINE-1164).

Potion Medium Mana holds mana=+30 and Potion Big Mana holds mana=+100; Potion Big Healing holds health=+100. A living fighter with a mana maximum gains up to the potion's amount, capped at the maximum. Neither item use nor the mana arm tests the caster's class; the Human slot +0x40 gate of R2-ENGINE-1831 tests the mage bit only for Armor, Shield and Weapon items, and that a potion passes it is Medium (R2-ENGINE-2262, amending R2-ENGINE-1695).

## Save and restore of mission fields

EN Player preference mask [+0x34]+0x20: one store through that load in the sweep, L2.08856, writing message byte +0xe; the RU constructor gives 0xff and the archive read replaces the 0x24-byte block (R2-SESSION-562, amends R2-SESSION-152; High / Medium / Unknown). A mission LOAD sends it before the first command, a town LOAD has no direct send (Medium) (R2-ENGINE-5280).

The RU Player +0x34 is a pointer to a separate 0x24-byte object; its byte stores found by the pair scan are L2.06073, L2.11461, L2.11462 and L2.11463 besides the archive, and no return-to-town writer is read (R2-ENGINE-2459, amends R2-SESSION-152; Medium / Unknown).

## Placement defence and absorption (additions)

A placed creature's defence `+0xbe` and absorption `+0xc0` at placement come from its Units row; the EN builder reads no map record word for either field (the record replaces only the health pair `0x24`/`0x26`, R2-ENGINE-2153; words `0x0a` and `0x20` have no reader found, R2-ENGINE-2501, R2-ENGINE-1801; Medium). The EN stat reader stores each through the word cursor reader, which skips the store only when the row dword is -1 and otherwise keeps its low word, so a row value of 0 is stored. The Units-arm difficulty branch (Session `+0xd8` not 1 or 2, Session `+0x74` 0) then adds 50 to the defence word in 16 bits with no clamp and writes no absorption. High for the EN listings, Medium for later writers before play (later writers of `+0xbe` and `+0xc0` are the protection fold, R2-ENGINE-2234, equip, R2-ENGINE-2719 and R2-ENGINE-405, the Human recompute, R2-ENGINE-321, and action 34, R2-ENGINE-1450 and R2-ENGINE-2212); a row value of -1 leaves the constructor's 0 (R2-ENGINE-5792, amending R2-ENGINE-2917).

## Attack countdown width (additions)

A strike's wind-up count is the charge byte `+0x134` plus the ranged distance term, added in 32 bits and stored as one byte at `+0x6c`, so a sum of 256 or more wraps modulo 256; casting states 13 and 14 store the charge byte alone. The countdown decrements that byte and strikes only when it is exactly 0, so a stored 0 waits 256 steps and a stored k waits k. High for the instructions in both roots; whether any unit reaches a sum of 256 is Unknown: the table census reads charge 1..21 for Units and 6..20 for Weapons (R2-ENGINE-2193), so the sum reaches 256 only at a distance of 184 or more, and the largest distance a strike admits is not read (R2-ENGINE-2918; R2-ENGINE-1763 already reads the byte and the 256-step wait).

## Creature attack kinds 1 and 2 (additions)

A Units row of attack kind 1 puts the low bytes of min and max - min into the blow's second pair, which the resolver adds on every call with no hit test and cuts by the target word `+0xc6`, the resistance word of magic kind 2 (the water kind of Sphere 2 spells, Medium for the name). A row of kind 2 puts the negated low bytes into the magic part and leaves the magic kind 0 (the kind byte `+0xbb` is unwritten and the zero block is read in RU only, Medium), so the EN default arm adds the positive part uncut when `L2.01042` returns (unread; the RU twin is a diagnostic call under `+0x63c` = 3, R2-ENGINE-2592), with no school, resistance or absorption: min 10, max 20 gives 246..492 under those two premises. No installed Units row uses either kind. High for the EN stores and the default arm's add, Medium for the composed damage (R2-ENGINE-2920).

## Darkness on the caster's own side (additions)

A Darkness pulse on a unit of the caster's own owner attaches the Effect and writes the unit's hit memory (command `+0x54`, `+0x58`, `+0x5a`, `+0x94`, `+0x98`, `+0x9c`) and no order or target. When the owner's own relation cell has its low two bits set nothing else changes: the unit keeps its order and target, the hostility filter drops the caster as a candidate when the owner's `+0x2c` is nonzero for the group sight mark (Unknown for owner 5, R2-ENGINE-989, R2-ENGINE-990), and a Guard B member without a target and below its maximum health walks up to 10 cells away from the caster (case 4; cases 1 and 2 also walk a wounded member there under their own conditions, R2-ENGINE-844, R2-ENGINE-1491); when those bits are 0 the first pulse sets bit 0 of that cell, after which units of the same owner pass the hostility filter as candidates; whether the target scorer assigns one is not read (Medium) (R2-ENGINE-2951). In EN the posted record's destructor `L2.07827` is empty, and no body read reads a field of a posted record except slot +8 `L2.13848` of the list's vtable `L2.13851`, which passes each record to `L2.13849` (not read); the dword `0xbbec` occurs only at the nine known sites, and a reader that forms the list pointer another way, the other vtable slots and the callees of slot +8 are not read (Medium) (R2-ENGINE-2950).

## Teleport scroll in melee (additions)

In EN the item-cast arm parks a scroll's spell at unit `+0x44` and the scroll at `+0x68`; on the cell form the group method `L2.04337` gives every listed unit that holds a parked spell the order 0xe setter and every other listed unit the stand-down `L2.03312`, then clears `+0x44` (R2-ENGINE-2952). The relocation `L2.03593` that the Teleport arm calls ends, after a passed cell test, with the stand-down `L2.03312`: order 0xc at the new cell and pending kind 0; a refused cell leaves the unit untouched (R2-ENGINE-2953). So a mage in melee that uses a Teleport scroll at a cell loses its attack order at the use (order 0xe, pending kind 0) and stands with order 0xc after the arrival; command `+0xc` keeps the hostile; no body read re-arms the attack order, and a unit at order 0xc can still take a hostile through the idle planner (R2-ENGINE-1078, R2-ENGINE-1018, R2-ENGINE-1120), so whether the mage strikes again without a new order is Unknown (Medium) (R2-ENGINE-2954).

## Own weight of a placed Human (additions)

In EN a Human placed from a map is built by a constructor chain whose base runs the unit defaults, which store the own-weight word `+0x8e` = 0; the template's item arm then builds the row's weapon, shield and armour by slot index and passes each to Human slot `+0x44`; the item classes' slot `+0x38` is the equip (R2-ENGINE-2955). The Weapon vtable and the template's equipment binding read there narrow R2-ENGINE-947; the armour and shield equips are reached through their vtables' slot `+0x38`, which narrows R2-ENGINE-2719. An equip body that does not return early calls the weight helper `L2.01766` once with the item's word, which adds it to `+0x8e`; the armour equip returns before it when its slot byte is 0 or the actor test `[vt + 0x30]` gives 0, and the shield equip when its word `+0xc` is 0 (R2-ENGINE-2719); the Human equip test returns an item unused to the bag on parameter 15 (R2-ENGINE-2155); an equip that displaces an item first runs the old item's slot `+0x3c`, which subtracts its word (R2-ENGINE-1260 for the weapon). In unit code the only word stores of `+0x8e` are the defaults, the helper and one site in an unread routine; dword stores at `+0x8c` are not tied to an object (R2-ENGINE-2956). So the own weight of a placed Human whose name is not `Hero` (the template's name test; a row named with `_Hero` passes hero flag 1 and still runs the item arm, R2-ENGINE-2500) starts at 0 and grows by one helper call per admitted equipped item during the template load; no store of the worn sum was found in the census of R2-ENGINE-2956, where 69 dword stores at `+0x8c` and the routine at `L2.13852` are not classified (Medium) (R2-ENGINE-2957).

## Mana, relations, retreat, targets, cells and shields (additions)

- Maximum mana (EN recompute): when the maximum is nonzero it is rebuilt as 2·Spirit, plus k·log1.1(experience sum/5000 + 1) with k 2 for a mage and 1 otherwise, truncated, then multiplied by 1.1^Spirit/100 + 1 and truncated; a zero maximum stays and sets current mana 0; the item mana total is added after, and current mana is bounded by the maximum (R2-ENGINE-2965). The recompute is reached through slot `+0x58`; the census finds 42 indirect calls of that form (Medium: direct and register-form calls were not searched), which older claims place in the creation, equip, weight, effect, skill-raise and cheat paths (R2-ENGINE-2966).
- Relations on a direct blow: the EN blow resolver calls the hit hook with F = 0, hit or miss (R2-ENGINE-2967); between owners neutral both ways both directions turn hostile at once, and a direction whose low bits are already set, war or alliance, is left (R2-ENGINE-2968).
- Retreat against a flyer: the back-off test lists the radius-2 area list after the relation filter (R2-ENGINE-2969); a lone hostile of movement type 3 starts neither flight nor back-off, because both tests list only cell entry `+4` (R2-ENGINE-2970).
- Group target range of a caster: the selected spell's range while the caster can pay for it, else the weapon reach, when a group member holds a nonzero command byte `+0x78` (a computer-side writer of that byte is Unknown, and without one every group member uses its weapon reach); within range the distance counts as 1 (R2-ENGINE-2971).
- Cell occupants: one walking unit at entry `+4`, one flyer at `+8`, one building at `+0xc`; an instant area hits all three, a lasting area only entry `+4` (R2-ENGINE-2972).
- Shield and two-handed weapons: equipping either moves the other to the bag when the weapon's parameter 14 ("2 handed") is 2; neither equip refuses because of the opposite slot (a shield with word `+0xc` = 0 and the parameter 15 test still refuse); parameter 14 as the 2 handed column is Medium, so bows and the crossbow are never worn with a shield (R2-ENGINE-2973).

## Player preference block between town and mission (additions)

In EN the Player's 36-byte preference block has two live bytes: `+0x1f` is the formation mode, which the group move builders read (client option 0, 1, 2 arrives as 0, 2, 1; constructor value 2 by the RU reading (R2-ENGINE-2459; EN `L2.04510` unread, Medium)), and `+0x20` is the automatic-casting mask (R2-ENGINE-3092, R2-ENGINE-2459). Each mission entry that sends type 0x04 (application mode not 3, R2-SESSION-486, R2-SESSION-600) sends both from the client's option values, so they take those values once the server runs the receive arms; the map builder keeps the first Player for entry 1 with Session `+0x74` = 0 and does not touch the block; other entries construct a fresh block (R2-ENGINE-3092, R2-ENGINE-613). The other 34 bytes have no writer but the constructor (zero) and the SAV archive and no reader in the scans, so they carry zeros or the saved bytes; the return to town is Unknown (R2-ENGINE-3092, R2-SESSION-163).

## Inn records, formation byte, mana bound, attack cuts and book IDs in runs (additions)

In runs of the EN original on original-written saves (a poke is a memory write standing in for a game event and is named where it bears on the answer): the Kaarg inn list held one companion word (22) and six words outside 21..30, which each took the arm at `L2.15403`; in the second visit the Human constructor ran six times (the first visit's builds were not counted) and none of the six was serialized, and no word 23 was held (R2-ENGINE-3370, amending R2-ENGINE-3281 and R2-ENGINE-1229). The Player block's `+0x1f` read 2, 2, 1, 2 in town, after mission entry, after the lane set Formation Mode On and after the abort load (the option names are the lane's reading of the dialog, Medium), `+0x20` read 25 and the other 34 bytes 0 (R2-ENGINE-3371, amending R2-ENGINE-3092). Mana raised above the maximum by a poked cost of -1 is lowered by the recompute's store `L2.10754` at its next run (the `new` column of the `rc9a` rows is byte-reversed), and 17 casts in one launch with the unit's `+0x68` nonzero were not charged (R2-ENGINE-3372, amending R2-ENGINE-3278 and R2-ENGINE-2914). With hostile attack bytes and the hero's water word poked, the water word cut attack kind 1 after the spread was drawn (the draw's distribution is Unknown) and kind 2 of element byte 2; kind 2 of element byte 0 and kind 0 were not cut (R2-ENGINE-3373, amending R2-ENGINE-3274). An element whose ID byte was written to 40 was cast and a fault at `L2.15402` followed; the saved file written after the write, loaded, gave an element with ID 40 that was cast and a fault at `L2.13578` followed (faults read from launch logs, not committed: Medium); an element whose ID byte was written to 3 was cast and charged its own cost word, and the spell it shows is not identified; no run reaches an element of ID 40 or 3 by play (R2-ENGINE-3374, amending R2-ENGINE-3245, R2-ENGINE-3280 and R2-ENGINE-3086).

A hired knight's first and second equips (a shield, a Long Bow) each read parameter 14 = 2 of the weapon in hand and the other item left the hands; after the third equip the hands and the bag are in the lane's notes only (Medium; R2-ENGINE-3375, amending R2-ENGINE-3200 and R2-ENGINE-2973). A potion Effect poked to tag 2 with value -5 lowered Body and its modifier byte by 5 for less than 82 s, and a potion whose list count was poked to 0 changed neither (R2-ENGINE-3376, amending R2-ENGINE-3046). With Agility poked to 1, a step with vector (-1, 0) ran its counter `+0xac` from 1 to 255 and cleared, while a walk record read at a zero-vector step re-planned every 33 actor steps until the next order; no committed row shows the hero's cell (R2-ENGINE-3377, amending R2-ENGINE-3275 and R2-ENGINE-3106). After LOAD a walk record read at a zero-vector step equalled the at-save read in nine fields and four `+0x1c8` list entries; the `+0x1e4` list is rebuilt at each re-plan (R2-ENGINE-3378, amending R2-ENGINE-3279). Both addresses where a cast of a written ID 40 faulted lie on the path of ordinary cost-10 casts, 0.25 s apart, nine of ten logged casts before any poke (R2-ENGINE-3379, amending R2-ENGINE-3374 and R2-ENGINE-2807).

## Book element IDs, step cells, death at health 0 and teach scrolls in runs (additions, second set)

In runs of the EN original on original-written saves with memory writes: an element whose ID byte was poked to 3 was
cast on the target its own row picks and attached an Effect object of ID word 3, and an element of ID 16 poked to ID 21
was cast at hostiles (R2-ENGINE-3490, amending R2-ENGINE-3374 and R2-ENGINE-3245). `L2.15402` reads a dword through the
record that the table at L2.05912 gives for the cast ID and `L2.13578` a dword of the element's row (R2-ENGINE-3491,
amending R2-ENGINE-3379); the process ended at `L2.15410` after an ID byte was poked to 40. With the Agility poked to 1 a
click left the step counter at 1 of 256 for 56 s (the zero-vector state of R2-ENGINE-3106); at speed word 15 a one-cell
step changed the cell byte between counter 9 and 10 of 19 (R2-ENGINE-3492, amending R2-ENGINE-3377). A health word
poked to 0 ran no death in the 10 s before a cast reached it (R2-ENGINE-3493, amending R2-ENGINE-3206). A bag scroll
poked to a teach first Effect ran no item use when dropped on the mage's portrait (R2-ENGINE-3494, amending
R2-ENGINE-3112).

## Grid hit test, range call for 0, script player key, book getter and swing start on a Building (additions)

- The EN grid hit test (slot `+0x8c` of six grid tables; the RU body is equal) returns, for the first cell i in row-major
  order whose rectangle holds the point less the view origin (`PtInRect`), i plus the scroll base, when that sum is not
  above list size - 1 and the entry's word `+6` is not 0xffff; otherwise -1. The 80 by 80 size is read in two EN
  builders; which table is the shop page's pack grid is Medium (R2-ENGINE-3765; amends R2-ENGINE-2338).
- The EN range helper returns 0 for an argument of 0 without calling the generator, as R2-ENGINE-959 states, and the RU
  helper is equal; a death pick over one entry then draws nothing (Medium, composed); the sort keys and the stack test stay
  as read before (R2-ENGINE-3766; confirms R2-ENGINE-959; the formula of R2-ENGINE-1150 holds unchanged).
- The EN script compile resolves a type-3 value v to the Player whose `+8` equals v, for the first owner element read;
  none of its four direct EN calls is a type 9..12 arm; the RU calls and indirect calls are unread (Medium)
  (R2-ENGINE-3767; amends R2-ENGINE-1680 and R2-ENGINE-3530).
- The book getter indexes the book by spell id; order 8 (Defend) asks it for id 0x18 and casts when the cost is at most
  the defender's mana; a mage following at 2 cells up to its distance reaches the idle heal choice (R2-ENGINE-5796); an escort is Unknown (R2-ENGINE-3768).
- The EN actor-step arm calls the strike check for a state-3 target with no class test in the arm: the attacker's
  Invisibility counter is set only when the target `+0x14` is nonzero and the attacker passes its tests and the id-12 mask,
  and an ownerless Building exits first; whether an attack order on a Building reaches state 3 is Medium
  (R2-ENGINE-3769; amends R2-ENGINE-2919).

## Divergence answers: hire placement, thresholds, raised unit (additions)

- A hire that joins the owner list is placed by party placement when the join flag is set (Medium for a campaign hire; the flag in a campaign is unread); Fire is from older claims (R2-ENGINE-3706).

- Command words +0x40 and +0x44 are written through +0x1c4 in 19 EN stores: the class table at template load, the two withdraw-message setters (v = 0, 10 or 30) and the map arm that halves +0x44; the stat reader fills both through a cursor call; no order setter is among them (EN setters unread; Medium) (R2-ENGINE-3707).

- A unit raised by Animate Dead: the arm tail stores no timer, caster field or summon key (the calls are unread); the Unit class award slots +0x68 and +0x6c return at once, so a creature's kill of it pays no experience (Medium); of 27 calls through [reg+0x64], 3 are classified; the victory transition detaches it by class (older claims) (R2-ENGINE-3709).

- The executor step arm sets +9 = 0 and state 0 only when L2.00491 reports the position idle; the common tail returns at once unless the empty-route flag +0x98 is set, then acts on the order in +0x50; a new order is stored by its setter (Medium), and the step arm runs on until the advance routines store 0x80 in the offset bytes (R2-ENGINE-3713).

- The cast message 0x86 carries the caster id (type 0x8b with its cell in place of the id when the caster has class word 0), the spell ID 2n+8, the target id and the delay, and no power; a computer mage draws among the book slots 1..28 that its mana pays, with flag +0xa clear (uniform at divisor 0x8000, Medium) (R2-ENGINE-3714).

## Session tick phases, Guard B arm in EN, walk driver, resolver presence test and RU chat names (additions)

- The EN session tick runs the turn routine, and so the script tick, when its counter is 6 mod 16 at entry, and the
  result chain for each Player after storing a counter of 15 mod 16: the two are not in one call of this tick, the
  result tick eight ticks after the script tick; that no other caller runs them is Medium (R2-ENGINE-3832; amends
  R2-ENGINE-624 and R2-ENGINE-627). On map 10, after unit 32 reaches state 0x10, the next script tick adds 1 and the
  result tick eight ticks later sends reason 1, a cycle later reason 2; a death after a cycle's script tick adds one
  cycle with no send (Medium, composed; R2-ENGINE-3833; amends R2-ENGINE-627 and R2-ENGINE-631).
- The EN Guard B arm walks a stamped member to word `+0x9c` while the stamp distance is below 0x1e (hurt) or 0xa, before
  the attack case; its calls are 16 ticks apart for one member (R2-ENGINE-3831; amends R2-ENGINE-3585 and
  R2-ENGINE-828). The EN grid accessor paired with RU `L2.05180` and the range byte store nothing into the command
  (R2-ENGINE-3830).
- The EN walk driver's own instructions read no occupant kind before it calls the step (its callees unread); a flier
  walked by this driver reaches the event-23 centre branch (Medium); only kinds 1 and 2 store command `+0xb0` at entry
  (R2-ENGINE-3834; amends R2-ENGINE-1778).
- In the EN resolver a zero sum of block bytes `+0x13` and `+0x14` skips the magic part; entry also needs the roll or
  the physical flag; kind bytes 0 and 6..255 take the default arm (R2-ENGINE-3835; amends R2-ENGINE-3475 and
  R2-ENGINE-2920). 99 EN writes can overlap unit byte `+0x4c` (33 indirect calls at 0x4c are not writes); beyond the
  four bit-0x08 stores of R2-ENGINE-1920 they are not classified (Medium; R2-ENGINE-3836; amends R2-ENGINE-1122).
- RU `L2.16442`, through the registry pair with the EN `#create` resolver, matches an item name in three tables, then
  the item entry table, from the last entry down to index 1 (R2-ENGINE-3837; amends R2-ENGINE-781); the RU name compare
  is R2-ENGINE-781's byte compare (Medium). RU `L2.05721`, the pair of the EN `#summon` builder, keeps a Unit by name
  when its word `+0xe` is nonzero, else a Human; RU byte `+0x13c` has the EN value set 0 to 5; 30 E8 rel32 byte matches
  reach the RU fog word-buffer accessor (R2-ENGINE-3838).

## Order 0x18 planner clears (additions)

The two clears of command +9 from 0xff to 0 in the order 0x18 planner (R2-ENGINE-554) lie on the alert path and on the
path with no waypoint walk; both end in the call to `L2.08868`, whose eax the planner returns (R2-ENGINE-4061).

## Automatic area casts and Prismatic Spray reach (additions)

In both roots a player owner's mage with Fire Ball, Wall of Fire, Poison Cloud or Blizzard selected passes the router's
argument 2 to the cast (the attack target, Medium) only when one candidate's square scores above 0. For each candidate
cell (for Fire Ball and Wall of Fire, a candidate in mid-step is moved by the dx and dy table entry at its facing byte
shifted right by 5), units on cell record `+4` for which the relation test is set count 1, and every other unit -1, or
-100 for the caster, in the square of radius 1 for Fire Ball and 2 for the other three; a best of 0 or less casts
nothing, and the best cell is not the cast's centre. The caster's -100 holds only while the relation diagonal is clear
(not read). RU also appends the target to the candidates; whether EN's candidates hold an unseen target is Unknown
(R2-ENGINE-4365, amending R2-ENGINE-458 and R2-ENGINE-4020). A book cast of Prismatic Spray refills its range byte from
the caster before the spray: Max Range plus P / 30, P the caster's sphere skill plus Mind minus 30 clamped to 0..255, so
row 11 reaches 7 to 15 cells; a scroll cast takes the same reach if it reaches that branch with the scroll's spell object
(Medium) (R2-ENGINE-4366, amending R2-ENGINE-020 and R2-ENGINE-2915).

Second-game saves set 2 (EN): after a mission LOAD the application's automatic-casting value replaces the saved byte (delivery Medium); after a town LOAD the saved
byte stays until OK in Game Options, the key cycle or a mission entry (R2-ENGINE-5280, amending R2-SESSION-164, R2-SESSION-562 and
R2-SESSION-600). Byte `+0x1f` beside it is written by the radio "Formation Mode": Off, Auto, On give 0, 2, 1 (R2-ENGINE-5286). Its drawn title is `dialogs.txt` row 0x3a and its hover text row 0x3b; the automatic-casting radio has the hover text of row 0xae (R2-ENGINE-5730, High).

## Mage support casts, scrolls, sight below zero and the dead hero

- Spells with no area, damage or effect value are drawn like any other: Control Spirit without a corpse on the victim's cell does nothing, Teleport at an own ground unit normally does not move the mage, Summon places a creature near the mage; the mana is spent (R2-ENGINE-5480, High / Medium, amending R2-ENGINE-1248).
- A computer mage has its own Shield arm: unhurt, Heal and Shield in the book, mana above 10, nobody wounded in the Heal list, no Shield on it; full mana is not needed. An idle Group pass tries it once per 16 ticks, and the post-step of the same pass can replace the prepared cast by a walk (both Medium) (R2-ENGINE-5481, High / Medium).
- The Heal list never holds a Dragon (movement type 3), so of a wounded allied Dragon and a wounded allied ground unit in range the ground unit is healed. The list's filter drops an invisible ally that no unit of the mage's group has within its command byte `+0x71` (R2-ENGINE-5487, High / Medium).

An attack order given during a strike stores its target in command +0xc; the strike under way still hits unit +0x5c, and the next strike start copies the new target (R2-ENGINE-5708, High / Medium, amending R2-ENGINE-556).
The cast message of a casting building's temporary unit is sent only for Delivery 2 spells, with the unit's cell: type 0x8b, or 0x8c for row 11 (R2-ENGINE-5701, High / Medium, amending R2-ENGINE-2807).

- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).
- Second game: automatic Heal lists the units on the cells the caster's group sees, with health above 0 and not hostile, and takes the least health / maximum in range. Nothing there tests the kind of movement, so a flier can be chosen (that it is healed in play: Medium) (R2-ENGINE-6174, High / Medium).
- Second game: a computer mage chooses a Heal or a protection for a friend in the group pass (that no other pass does: Medium) and casts it in his own step. Heal adds the health there. A protection reaches the friend in the effect pass of the next tick (Medium) (R2-ENGINE-6235, High / Medium, amending R2-ENGINE-1420).
- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. Neither the victory routine nor the party placement of the next mission clears it (no such town save was found: Medium) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- Second game: the client's 144 start and exit routines of fixed objects make empty lists and texts. Only the options (+0x10, +0x18, +0x1c, +0x20, +0x34 = 1, +0x24 = 25), the sound settings (three pairs 5000 and -700, two flags 1) and "No Name" start with values. By direct calls no exit writes the registry, a file or a message; 27 indirect calls were not followed (Medium) (EN; RU bodies equal) (R2-ENGINE-6492, High / Medium).
Blizzard is eligible for offensive book choice at mana 100 or above (R2-ENGINE-1247, R2-ENGINE-1248). Campaign counts including weapon sources remain Unknown. (R2-SESSION-162)

- Second game: the level cycle on key U needs Ctrl held: the flag `L2.01559` (RU `L2.01558`) is the state of key 0x11 (R2-ENGINE-359, partially retracted in its storage clause only; R2-ENGINE-400; High).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-929, High).

## Static cases and limits


- EN and RU town LOAD retains the saved mask on the paths read. Return keeps the current mask. Mission setup sends the application byte, which wins on delivery (EN R2-ENGINE-5280). (Medium, R2-SESSION-163, R2-SESSION-596, R2-SESSION-600, R2-SESSION-164, R2-SESSION-150, R2-SESSION-152, R2-SESSION-153).

- Second game: of two item slots in one action or check the last is used (EN) (R2-ENGINE-1680, High).
- Second game: the automatic heal tests neither the regeneration nor the kind of a wounded friend; one with a regeneration word of 0 is chosen again and again and gets nothing (R2-ENGINE-6235, High).
- Second game: after a LOAD the diplomacy record 0xb9 reaches the client before the first stamp of the fog; with diagonal 2 in the relation matrix the player's own units uncover nothing, with 0x12 they do (R2-ENGINE-826, High).
- Second game: the class byte of the Retreat setting is 0 for every hired man; he flees at the set 0, 10 or 30 percent of his full health and never backs off (R2-ENGINE-7492, R2-ENGINE-1606, R2-ENGINE-1795, R2-ENGINE-3610, High).
- Second game: the player's own hero is treated by the Retreat setting like a hired man: class byte 0, back-off 0, flight at 0, 10 or 30 percent, whatever he wields (R2-ENGINE-7492, R2-ENGINE-506, R2-ENGINE-1499, High).
- Second game: of two building slots in one script action or check the last is kept (R2-ENGINE-1680, High).
- Second game: in the 14 mission saves that the original wrote in its own play the diagonal of the relation matrix is 0x12 for each player (R2-ENGINE-826, High).
- Second game: in the 25 saves that the original wrote in its own play the class byte of the Retreat setting is 0 in all 879 group members, 45 of them of the human player (R2-ENGINE-7492, R2-ENGINE-1795, High).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play, automatic Heal goes to a wounded flier of the player's own as to a walker, and automatic Bless and Haste too (EN) (R2-ENGINE-6174, Medium).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game: of the 36 preference bytes only +0x1f and +0x20 are set; +0x20 becomes 25 at the first mission and stays through town, SAVE and LOAD (EN) (R2-ENGINE-2459, High / Medium).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).
