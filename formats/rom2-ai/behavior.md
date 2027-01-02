# Group and member decisions

## Directed relation updates and admission

Script action 10 changes M[p0][p1] by mask-and-add and invokes the relation
producer for matching endpoint records. In the action and producer bodies
read, it directly changes neither the reciprocal cell nor a unit order. Packet word Q for receiving P carries
M[P][Q] in its low bits and reverse hostility as bit 0x40. Local stores and
packet arithmetic are High; iteration and delivery remain Medium or Unknown.
— R2-ENGINE-979, R2-ENGINE-980

The hit relation helper first ORs bit 0 into M[attacker][victim] only when
that cell's low two bits are zero. It treats the reverse cell separately,
also requiring low two bits zero. A zero third argument admits the reverse
write immediately (RU call sites read: two of three pass 0; which game
actions reach each is Medium). A nonzero argument additionally requires
victim command +0xac signed >10, health below half max, or state 0x10;
otherwise it only increments that counter. The complete bodies are High in
both roots; the hook-to-helper edge and its pushes are read in both roots
and equal after masking; complete combat entry and notification delivery
remain Medium. — R2-ENGINE-981, R2-ENGINE-987

The listed hover block tests a Player's indexed relation word &1 and derives
flag 4 (that Player as the local player is Medium, inherited). The selected
cursor fragment uses that flag for an attack cursor; upstream gates are
unread. An attack
cursor click sends 0x19 without another local relation test. The server
acquisition predicate tests M[querying owner][candidate owner]&1, not the
reverse cell. Local predicates are High, composed cursor/attack/acquisition
remain Medium. Mission 10 can therefore have M[7][1]=1 and M[1][7]=0 after
the ogre action, until an admitted hit (F=0, or the F nonzero gates)
or another writer changes it. The owner identity of the hero and ogre units
and the trigger's firing condition are Unknown. That case is Medium, with
observed cursor, delivery and next action Unknown. Two-root code
comparisons cover only the listed windows. — R2-ENGINE-982,
R2-ENGINE-983, R2-ENGINE-984

## Same-owner area blow

An area pulse stores the caster as area +0x3c when the caster's own +0x3c
is nonzero. Each occupant is then handled with no owner or relation test:
row 17 nothing; row 2 the damage copy, other rows the area object's attach;
row 15 nothing more; every other row a caster pointer in occupant +0x40 when
the caster has an owner (not for row 14) and the hit hook (caster,
occupant, 1). The RU body alone skips the hook when a session flag
and the caster owner's +0x2c are nonzero and the occupant owner's +0x2c is
zero; it cannot be met when caster and occupant share one owner object (an
equal owner index is Medium evidence for that). The occupant body is High in both roots; the caster
field at the apply is Medium. — R2-ENGINE-985

By the code read in both roots, the Effect attach keeps the old same-ID
object and kind, maximizes signed
magnitude and zero-extended duration independently, cancels Bless against
Curse, or adds a copy and its bit in unit +0x144. The direct body reads no
owner. Negative renewal keeps the less negative magnitude. Darkness's slots
add/subtract magnitude<<8 at A4/E4 only when virtual30 is nonzero; Darkness
changes sight only for objects whose virtual +0x30 returns nonzero, and for a
Unit-class object it attaches and changes no sight (Medium for the class of any
named creature; R2-ENGINE-1237, R2-ENGINE-1238); the target-drop consequence
stays Unknown. Direct stores are High, complete
list/callee composition Medium. — R2-ENGINE-986, R2-ENGINE-1164,
R2-ENGINE-1166, R2-ENGINE-1167, R2-ENGINE-1168

The hook writes hit memory, session +0xbd98/+0xbdc4/+0xbdc8 and one record
appended to session list +0xbbec, which the RU script tick clears (Medium:
Medium: RU navigation listing and the EN drain, R2-ENGINE-1451). The hook body writes no command +0x20,
+8 or +0x0c; its callees and the EN append are unread. For one owner index i the
relation helper reads M[i][i] in both directions: low bits set, nothing is
written and +0xac is not incremented; low bits clear, bit 0 is ORed into the
diagonal. Group sight marks the remembered attacker cell for a member
whose owner +0x2c is nonzero and lists units on it; the hostility filter
then decides. —
R2-ENGINE-987, R2-ENGINE-988

Composed, in the read bodies: with the diagonal's bit 0 clear and low bits
set, and the owner's +0x2c nonzero so that group sight marks the caster's
cell, the filter drops the same-owner caster, assignment keeps the
least-score hostile, and a
member with a target stays in Guard B's target case; a member without one
and below max health walks to command +0x9c while the hit clock is fresh.
This path is Medium, not observed; the Darkness Effect changes sight only for objects whose virtual +0x30 returns
nonzero (R2-ENGINE-1237, R2-ENGINE-1238), whether the lowered sight drops the old
target is Unknown, and so are the +0xbbec readers. In both roots the list is touched at nine sites (constructor, four appends, clear, three destructor calls), the record destructor is empty in RU, and no read of a record field is reached from them (Medium, R2-ENGINE-1942).
Mission 10's Troll.4 and the four
Bat_Sonic.4 share owner word 5, whose Player row stores diagonal 0x12 (High
fields, Medium names). — R2-ENGINE-989, R2-ENGINE-990

## Group tick

| Input/state | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| Ordinary session, session +0xbbe8 zero | Recount activity. Group tick L2.00504 calls L2.02456 only if session +0xbbe8 or programme +0x45 is nonzero. Inactive Group and command +9 = 0 makes the unit executor set state 27 and return. | R2-ENGINE-057 High for branches; R2-ENGINE-507 High RU gate | Owner classification and other session gate modes |
| Activity marking | Owner +0x2c = 0 actors mark owner masks over a 5 by 5 coarse-cell neighbourhood. Actors of the alternative owner branch (owner +0x2c nonzero) below max health can activate their Group. A nonzero cell mask or forced +0x48 marks active. | R2-ENGINE-057 High local stores, Medium producer population | All marking exceptions; GUI fog equivalence is not established |
| Empty Group | Tick sets programme byte +0x20 to 0xff before dispatch. | R2-ENGINE-507 High RU; R2-ENGINE-882 High both dispatch bodies | Whether a guard's no-member radius arm can be reached |
| Group list order and counter | RU pass L2.00502 walks the list at global L2.00293 from its head by link order and each entry's +0x28 group list the same way. The group pass is gated by the same session field +4 as a second branch (five calls, among them the per-actor virtual +0x14), at 6 and 12 of its low four bits; it keeps its own pass count at +0xa4c of its object, and the per-unit loop L2.01724 adds 2 to a +0xa4c as well. Actor state routine L2.00028 is slot +0x18 of at least two class tables; the world phase L2.08447 calls that slot after the group pass inside one session tick call. | R2-ENGINE-1980 High order, Medium list identity (R2-ENGINE-154, R2-ENGINE-510, R2-ENGINE-788 name the global); R2-ENGINE-1981 High branches (R2-ENGINE-778, R2-ENGINE-776, R2-ENGINE-1204), Medium diagnostics and slot meaning; R2-ENGINE-1982 High sites, Medium third dword and order composition (R2-ENGINE-1740, R2-ENGINE-778); R2-ENGINE-1988 High body; R2-ENGINE-1016 amended | Which end of the list a player is added at (first player); seconds per count of +4; whether the objects holding +0xa4c are one; EN twin |
| Programme dispatch | Byte table RU L2.02461 / EN L2.05245 maps 0..19 into jump table RU L2.02462 / EN L2.05246; 0xff has its own branch. Post-step follows the selected route or no route. | R2-ENGINE-882 High | Seconds per tick and relation to member executor calls |

## Programme routes

Order is preserved within the clauses each card reads. A named unread helper is
an explicit boundary; its internal decisions are not supplied here.

| Programme/state | Per-member rule in the read order | Claims and clause grades | Unknowns |
|---|---|---|---|
| 0 | Group route L2.02463 runs each member through L2.01726, the unit-order selector wrapper. | R2-ENGINE-507 High RU route; R2-ENGINE-882 High body; R2-ENGINE-558 High wrapper, Unknown rate | Planner scheduling |
| 1, Guard A, L2.02464 | Guard preparation below; per member with target command +0x20 the attack planner L2.01530; otherwise L2.01733(member, 1) when the member's cell equals the word at command +0 and L2.00490 is nonzero; in every other case the walk L2.02401 to that word (RU body read to its ret). R2-ENGINE-824 reads the EN mode-1 arm. | R2-ENGINE-841 High preparation; R2-ENGINE-1076 and R2-ENGINE-1983 High RU body; R2-ENGINE-844 Medium for Guard A (one sentence; the card's High is for Guard B); R2-ENGINE-824 Medium, EN mode-1 arm | Helper effects; final coordinate from a zero post word (the walk goes to cell 0, R2-ENGINE-1983) |
| 2, L2.02465 | Sight, assignment L2.02424; target: planner; no target: walk to Group point +0xa, or L2.01733(member, 1). | R2-ENGINE-882 High body order, Medium callees; R2-ENGINE-507 High RU route | Arrival condition read: member cell equals the argument word and L2.00490 nonzero gives L2.01733(member,1), else the walk to that word (R2-ENGINE-1985); argument source; no direct leash call does not exclude one in callees |
| 3, L2.02466 | Sight, assignment L2.05173 using scorer L2.05238; per member L2.01530(member, target) on a target, otherwise L2.01531; no call of the selector L2.01726 in the body. | R2-ENGINE-882 High body; R2-ENGINE-881 High assignment writes, Medium census; R2-ENGINE-1991 High RU body, Medium callees | Scorer decision is R2-ENGINE-1495 and R2-ENGINE-503 (helper windows in R2-ENGINE-1993); sight/support callees |
| 4, L2.02467 | Read body calls L2.04666, walk, L2.01576, L2.01733, L2.02114 and L2.01731. It does not access target +0x20. The reset chain can store unit order 0xc. | R2-ENGINE-882 High call/access body, Medium callees; R2-ENGINE-1076 High body; R2-ENGINE-884 Medium order composition | Branch conditions read per member (R2-ENGINE-1076, operands in R2-ENGINE-1986): release L2.01576 on arrival or +0x76 match, falling through to L2.01733(member,0) when +0x50 is set, else the walk L2.02401 and footprint test L2.02114 (+0x6c = 1 only when programme byte +0x44 is nonzero) and a distance-gated L2.01731 (R2-ENGINE-1987); L2.03520 is a byte AND (R2-ENGINE-789, R2-ENGINE-1968), and the release L2.01576 runs L2.01585 and L2.02636 then stores +0x50 = 1 (R2-ENGINE-880, R2-ENGINE-1020, R2-ENGINE-1199, R2-ENGINE-1925; stated again in R2-ENGINE-1995); callee effects Medium; argument word meaning |
| 5, L2.02468 | Sight; with enemies, assignment then planner on a target or L2.01733(member, 1); without enemies, programme 4. | R2-ENGINE-882 High body order, Medium callees | Sight, planner and move helper effects |
| 17, L2.02469 | Distance tests and L2.02421, then programme 5. | R2-ENGINE-882 High local sequence, Medium meanings; R2-ENGINE-507 High RU route | Wander destination and distance-branch semantics not specified by these cards |
| 18, Guard B, L2.02470 | Guard preparation, then the first matching numbered case below. | R2-ENGINE-841 High order; R2-ENGINE-844 High operands/order, Medium absolute value | Full path/clock composition; members are taken from the head node along the node links, every case of a member before the next member (R2-ENGINE-1984) |
| 19, L2.02471 | Each member takes L2.01531. | R2-ENGINE-882 High body, Medium callee meaning | Complete support choice |
| 0xff, L2.02472 | Each member takes L2.01733(member, 0). | R2-ENGINE-882 High body, Medium callees | Candidate/mage helper effects |
| 6..16, 20..254 | No programme route; post-step still runs. | R2-ENGINE-507 High RU; R2-ENGINE-882 High both tables | External setters and script meanings |

## Guard preparation and assignment

| Input/state | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| Nonempty Guard A/B Group | L2.02475 writes programme +0x24 = meanY << 16 or meanX; +0x28 = meanY << 8 or meanX, with truncated integer means. Then +0x2a = maximum member distance, +0x2b = maximum member +0xa5, +0x2c = maximum sum. | R2-ENGINE-841 High bodies, Medium count/list helpers | Readers of +0x2a..+0x2c; load-time centre writer |
| Fresh mean available | Group sight L2.02473, leash L2.02474(mean +0x28, radius +0x2d), assignment L2.02424, radius step, member loop. | R2-ENGINE-841 High call order; R2-ENGINE-507 High/Medium sight description | Complete group-sight inputs |
| Listed enemy farther than radius | Remove it when Chebyshev distance from the current mean exceeds +0x2d. The member's post is not the leash centre. | R2-ENGINE-842 High operands/body; R2-ENGINE-878 High distance body | List helpers; unseen enemies |
| Enemies survive | Score each for each member; strictly least score wins, first on a tie. Write command +0x20; with no enemy or all scores excluded write 0. | R2-ENGINE-503 High arithmetic; R2-ENGINE-881 High stores, Medium writer completeness | Untraced stores, LOAD/constructor effects |
| Group scorer L2.00057 | Score = d * 256 + turn. Ranged members use d-range+1 beyond range, else 1. A 16-byte table supplies preference; 0 excludes. For size below 2 and Mind at least 15, preference 1 adds half, preference 4 subtracts a quarter. Effect 0x40000 adds 0x7f, floor 1. | R2-ENGINE-503 High arithmetic/table, Medium kind names | Semantic kind labels; target eligibility outside this scorer |
| Preference-table input | Candidate kind 1 with its range above 1 becomes kind 0. Ranged member indexes T[k], melee T[k+4*ownKind]. T rows are 2,1,2,4 / 4,2,1,0 / 2,1,4,0 / 2,1,2,4. | R2-ENGINE-503 High values, Medium kind names | Full meaning of kind values |
| No assigned target after leash | Guard A/B take their no-target clauses. A pursuit ending at this point is a composition, not a universal write census. | R2-ENGINE-842 Medium composed end; R2-ENGINE-881 Medium coverage | 141 RU untraced +0x20 writes; helpers and later execution |

The centre of the group order, routine `L2.04666`, takes the mean of fine positions, not of cells (R2-ENGINE-2312, High;
R2-ENGINE-1621 and R2-ENGINE-788 are amended); the guard tick rewrites the same record words from cell bytes (R2-ENGINE-841).

## Radius latch

| Input/state after assignment | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| First member exists, +0x30 = 0 | +0x2d = +0x38 + draw(-1,1) + 4; +0x34 = 0; +0x30 = 1. | R2-ENGINE-843 High stores, Medium uniform {-1,0,1} interpretation | Draw is lo + random * (hi - lo + 1) / [machine]; random range 0 to 0x7fff (R2-ENGINE-1630), divisor unread (R2-ENGINE-1989, R2-ENGINE-1622); seconds per tick |
| First member exists, +0x30 nonzero | Increment +0x34, set +0x30 = 1; radius unchanged. | R2-ENGINE-843 High | Meanings beyond these writes |
| No first member, +0x30 nonzero | +0x2d = +0x38 + draw(-1,1); +0x34 = 0; +0x30 = 0. | R2-ENGINE-843 High stores, Medium draw | Reachability after empty Group becomes 0xff |
| No first member, +0x30 = 0 | Increment +0x34, set +0x30 = 0. | R2-ENGINE-843 High | Same reachability boundary |
| Mode-18 setter(group, r) | Set members' order 0xb, programme 18, run radius setup. Nonzero r above +0x2d raises +0x2d/+0x38 to r; r=0 and +0x2d below session +0xa8b8 writes 20 to both. Clear +0x39. | R2-ENGINE-843 High; R2-ENGINE-541 High setter body | Setter callers and r values; the arguments of the three Guard A setter callers per root (RU L2.07168, L2.07169, L2.07170; EN L2.07171, L2.07172, L2.07173) are unread |
| Guard-A setup in the Summon path | L2.04403 sets programme 1 and unit order 0xb; L2.04666 and setup copy +0x2c to +0x2d/+0x38 and raise both to session MinimalGuardRange when lower. | R2-ENGINE-788 High stores, Medium config role/value | Configuration source/value; not all creation paths |

## Guard B cases

Take the first matching row, in this order. Difference denotes the subtraction
followed by the presumed absolute-value helper; that interpretation remains
Medium. The word and dword clocks are distinct. R2-ENGINE-828, R2-ENGINE-844.

| Case/input | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| 1: HP differs from max; word difference(command +0x16, server +0) below 30 | Prepare walk to command +0x9c, even with an assigned target. | R2-ENGINE-828 High order/operands, Medium trajectory; R2-ENGINE-844 High stores, Medium absolute value | Clock restore, helper and route outcome |
| 2: same word difference below 10 | Prepare the same walk, with no HP or hit-memory test. | R2-ENGINE-844 High operands/stores, Medium absolute value | Same clock/path boundaries |
| 3: command +0x20 nonzero | Run attack planner L2.01530 on the assigned target. The EN planner L2.03461 reads target +0x4c before any null test; this case passes only a nonzero target, while EN unit order 3 (L2.05581) passes command +0xc unchecked. | R2-ENGINE-844 High branch; R2-ENGINE-505 High RU body, Medium range/step interpretation; R2-ENGINE-936 High EN read order; R2-ENGINE-937 High read order-3 writers store no target 0, Medium completeness; R2-ENGINE-1012 High exception, Medium composed chain: separate EN fault in the LOAD-driven session update, on the unit send path | Planner helpers; whether target remains eligible |
| 4: no target; HP differs from max; dword difference(command +0x98, server +4) below 10 | Prepare walk to command +0x9c. | R2-ENGINE-844 High branch/stores, Medium absolute value; R2-ENGINE-845 High hit stores, Medium away-cell geometry | Live clock and destination result |
| 5: command byte +0x9e nonzero | Increment counter, walk to +0xa0, clear counter past 10. The read path that would start it from zero always jumps over initialization. | R2-ENGINE-876 High body/path, Medium census; R2-ENGINE-844 High walk | Untraced writers, LOAD and outside/indirect entries |
| 6: off post +0 or not centred | Prepare +8 = 1, goal +0xa = post. Otherwise run L2.01733(member,1): owner +0x2c nonzero writes +8 = 0xb; otherwise L2.02911. | R2-ENGINE-844 High body/arrival test, Medium helper meanings | Full support/mage path; +8 = 0xb is an activity, not unit order 11 |
| Guard A subset | R2-ENGINE-844 states only cases 3 and 6. The EN mode-1 no-target arm passes a zero post unchanged to prepared movement. | R2-ENGINE-844 one sentence, Medium for Guard A; R2-ENGINE-824 Medium, EN only; R2-ENGINE-883 Medium search composition | RU Guard A body not read (R2-ENGINE-882); actual zero-goal movement; prior setters |
| Walking home on later Group tick | Sight, leash and assignment run again before these cases; no read body establishes an unconditional return-home lockout. | R2-ENGINE-847 Medium composition | All writer/helper effects and original observed case |

## Struck member and look-around flag

| Input/state | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| Hit hook L2.02074(attacker,victim,third) | Victim command +0x54=1, +0x58=attacker cell, +0x5a=0; call L2.02419, post copied event-1 record through L2.01727; +0x94=attacker, +0x98=server dword +4, +0x9c=away cell. No target +0x20, prepared +8 or +0x0c store in the hook body (callees and EN append unread). The record goes to the tail of session list +0xbbec, which the RU script tick clears. The area occupant routine is one caller, with third argument 1. | R2-ENGINE-845 High stores/calls, Medium geometry/caller roles; R2-ENGINE-981 High relation-helper body; R2-ENGINE-987 High EN/RU hook and RU append/tick, Medium list clear; R2-ENGINE-985 High occupant call | Posted-record readers before the clear; full caller coverage and notification delivery |
| Remembered cell | For a computer-owned actor, candidate builder marks it for runs 1..21, increments +0x5a and clears +0x58 after marking on run 21. Group sight also reads remembered cells: for a member whose owner +0x2c is nonzero it marks +0x58, increments +0x5a, clears +0x58 past 20 and lists units on marked cells before filter L2.02119. | R2-ENGINE-502 High local builder; R2-ENGINE-875 Medium group-sight census; R2-ENGINE-988 High group-sight body, Medium filter output list | Full group-sight predicates; builder-run cadence against the Group tick is Unknown |
| Candidate admission | Builder ray scan marks cells; hostility bit and visibility remove candidates; health below 1 separates dead candidates. | R2-ENGINE-502 High local arithmetic/filter, Medium creature scan range/table inputs | Complete group-sight population; shared builder does not prove identical pipelines |
| Remembered cell against the planner range | Every unit on the remembered cell joins the idle candidates, and the idle planner keeps one only within the range byte (the object byte +9 when command byte +0x78 is nonzero, the lookup returns an object and unit word +0x9a is at least its word +0xc; otherwise unit byte +0x12c) for owner +0x2c nonzero (read as the computer owner, Medium); no walk toward the cell is stored. In EN the Darkness hook stores the caster's own cell in +0x58 and +0x5a = 0 (Medium; the RU hook is not read here). | R2-ENGINE-2190 High builder and range bodies, Medium composition, Darkness clause and ungrouped driver | Driver of an ungrouped unit; caster as first occupant; caster against filter L2.02119 |
| Look-around flag | +0x54 requests a new heading and is cleared by look-around. The hit hook does not directly order every Group to attack the attacker. | R2-ENGINE-504 High RU look-around, Medium EN/helper meaning; R2-ENGINE-845 High no direct target write, Medium broader inference | Event consumers and untraced target writers |
| Stored attacker pointer | +0x94 has no reader in the census with traced command bases; +0x58 has builder/group-sight readers, +0x98/+0x9c have Guard B readers. | R2-ENGINE-875 Medium census; High for the Guard B readers of +0x98/+0x9c; Medium for the builder and group-sight readers of +0x58 | 268 RU +0x94 sites with untraced bases; aliases and bulk copies |

## Area hit numbers

Every row is one number of the struck unit's reaction. A hit rewrites the six command fields and posts a record; the
fields' readers and the repeat behaviour are the rows below.

| Number | Value | Claim and grade |
|---|---|---|
| Command +0x54 after a hit | 1; the one reader found in the census is the look-around, which clears it | R2-ENGINE-1491 High, readers Medium |
| Command +0x58 after a hit | the attacker's cell; five sight copies read it | R2-ENGINE-1491 High, readers Medium |
| Command +0x5a after a hit | 0, so each hit restarts the sight count | R2-ENGINE-1491 High |
| Command +0x94 after a hit | the attacker; no reader in the census | R2-ENGINE-1491 High, absence Medium |
| Command +0x98 after a hit | the session tick count; one reader found in the census, Guard B case 4 | R2-ENGINE-1491 High, reader Medium |
| Command +0x9c after a hit | a cell up to 10 cells from the victim, away from the attacker | R2-ENGINE-1491 High, sign Medium, truncation of L2.01309 Medium |
| Away vector scale | 10.0 divided by the larger absolute axis difference | R2-ENGINE-1491 High |
| Sight passes that mark the cell | 21 after the last hit (the mark clears when signed +0x5a exceeds 0x14) | R2-ENGINE-1492 High RU, EN Medium |
| Look-around new heading | heading byte + 0x21 + draw below 0xbe; taken when the flag is set or a 0..0x7fff draw is below 0xcd | R2-ENGINE-1491 High |
| Posted record per hit | 0x54 bytes (21 dwords), appended; the script tick destroys the list | R2-ENGINE-1492 High chain, no reader Medium |
| Hit counter | none: +0x5a counts sight passes and is reset by a hit | R2-ENGINE-1492 High |
| Session dword +4 | counts calls of the session tick; the tick returns at once when its object's +0x94 is 0 (R2-ENGINE-1016) | R2-ENGINE-1493 Medium; the tick's this is the global `[L2.01317]` at each of its four direct calls, R2-ENGINE-1940 High RU, Medium EN |
| Session word +0 | counts blocks of 16 calls of the session tick | R2-ENGINE-1493 Medium; tick object as above, R2-ENGINE-1940 |
| Group pass spacing | 16 session ticks; the turn routine runs when the tick count's low nibble is 6 | R2-ENGINE-1493 Medium; tick object as above, R2-ENGINE-1940; one direct caller (R2-ENGINE-1016, R2-ENGINE-778) |
| Guard B case 4 window | tick difference below 10 with health below maximum | R2-ENGINE-1493 High RU, EN Medium |
| Guard B cases 1 and 2 window | stamp difference below 30 blocks with health below maximum; below 10 blocks without the health test | R2-ENGINE-1493 High RU, EN Medium |
| Step-away passes per hit | case 4: at most 1 (for 10 of the 16 phases of the hit tick the next pass is within 9 ticks); cases 1 and 2: every pass walks to +0x9c while the stamp is under 30 or 10 blocks old, whatever the hit | R2-ENGINE-1493 Medium |
| Guard A with no target | walks to its post or idles; reads none of +0x16, +0x94, +0x98, +0x9c | R2-ENGINE-1494 High, absence Medium |
| Seconds per session tick | Unknown; 16.13 and 32.08 counter values per second were measured in two EN launches under a debugger and the difference is open | R2-ENGINE-1493 Unknown, R2-ENGINE-1073 |
| Area spell point | no body read chooses a point: the offensive choice casts at the victim unit and the special cast at the victim's cell; in the target-mode apply L2.00034 for a target whose virtual +0x1c result is 1 or less the cell object is a copy of the target's position, and for a larger result it is rebuilt from two 16-bit values (which targets: not read) and three read tests compare cell words for equality, their owners unread (RU, 1,280 instructions read; the routine continues past L2.04530, unread) | R2-ENGINE-1490 High for the bodies, Medium for the composition; R2-ENGINE-1941 Medium |
| Candidate score, scorer L2.00057 | preference 1: s + s/2; preference 4: s - s/4, only when the actor's vtable +0x1c result is below 2 and its word +0x88 is at least 15; effect bit 0x40000 of +0x144: +0x7f, floor 1 | R2-ENGINE-1495 High both roots (bodies); callers RU |
| Candidate score, scorer L2.05238 | adjusted distance above 1: 0xffffff; preference 1 doubles, preference 4 halves, no conditions, no effect test | R2-ENGINE-1495 High both roots (bodies); callers RU |
| Effect bit 0x40000 | bit of +0x144 is effect id 18; the +0x150 bit 0x40000 is the separate field-changed flag; the two scorers read no other effect word, and an effect that changes the Mind word, the range or the virtual kind is not excluded | R2-ENGINE-1496 High for the bodies, Medium for the rest |
| Group assignment target | every member of the group argument gets the lowest-scoring enemy of the list +0xa68, or 0; no idle test | R2-ENGINE-1497 High, completeness Medium |
| Writers of command +0x20 | 7 command-block stores in the assignment routines; two unclassified dword stores near the group code and four unclassified non-dword stores outside the group code range | R2-ENGINE-1497 High, Medium |
| Flee without Teleport, empty route | stop, then order 0xc at the own cell; the next Group pass decides again | R2-ENGINE-1498 High bodies, Medium composed; Medium that a flee walk reaches the order-1 branch (movement +0x98 nonzero and +0x50 = 1, R2-ENGINE-1020) |
| Withdraw v | message dword +0xe = 0, 1, 2 gives 0, 10, 30 (other 0); the owner is the object L2.01565 returns for message word +5 | R2-ENGINE-1499 High RU and EN; that +5 names a sender is Medium (R2-ENGINE-1179) |
| Withdraw thresholds | command +0x40 = HPmax x {0, 2v, 3v} / 100; command +0x44 = word +0x96 x v / 100 | R2-ENGINE-1499 High, R2-ENGINE-1421 |
| Withdraw outer message type, sender and control | Type 0x46, sub-id 1; sender EN L2.03116 and RU L2.09265; callers: key cycler, Game Options handler (control 9, titled Retreat Mode), mission-load tail; arm entry RU L2.09272 by jump table, type 0x46 selecting it Medium | R2-ENGINE-2020, R2-ENGINE-2021, R2-ENGINE-2022, R2-ENGINE-2023 Medium |

## Health and hostile post-step

The unit strike returns without a blow when a party or owner is missing, the attacker's health is not above 0, or its range byte +0x12c is below the distance; in RU it also returns when a non-mage Human-kind attacker whose attack type byte is not 5 meets a target of movementType 3 (Bat_Sonic, Dragon, Succubus rows); the EN strike body has no such test (the EN distance and callers are unread, so EN behaviour is Medium). The strike has no refusing test on the target's maximum-health word or health; it reads the target's health word to subtract the damage and to gate the notification (R2-ENGINE-1605, High for the body; the damage body is unread, Medium; Medium that a Human's byte +0xb6 is the weapon's attackType). In RU the Human threshold setter has one direct call site, in the template loader tail; a Unit takes nothing from it (R2-ENGINE-1606, amended by R2-ENGINE-1795: a Human built by `L2.00130` does not reach that loader and starts at 0, Medium; other writers of the command fields stay Unknown, R2-ENGINE-1001). The only immediate stores of 0x10 to dword +0x54 in the decoded code are two per root: the per-tick step, when health is -10 or less after the corpse timer, and death finish, which has two callers (High in RU for the two bodies, Medium in EN; 29 RU register stores and the copy method L2.00106 are unread, so how a unit enters state 0x10 is Medium; R2-ENGINE-1943).

| Input/state | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| Each member after programme route | Health <= command +0x44 and hostile within movement byte +8 + 5 (10 cells; the Teleport arm lists 5 cells): flee. Otherwise health <= +0x40 and hostile within 2: back-off helper L2.02451. | R2-ENGINE-506 High predicates, Medium helper destination; R2-ENGINE-877 Medium bounded route independence; R2-ENGINE-1440 radius | All threshold writers; units outside this Group post-step |
| Human-table threshold setup | Spellbook: class 2, +0x40=HPmax, +0x44=HPmax/4. Else range>1 and kind!=3: class 1, HPmax/2 and 0. Else class 0, both zero. | R2-ENGINE-506 High local stores | Further writer effects |
| Creature thresholds | Stat reader can supply Withdraw/Wimpy to command +0x40/+0x44, keeping defaults for -1. Human-only setup does not imply creature thresholds stay constructor values. | R2-ENGINE-777 High reader, Medium delivered row; R2-ENGINE-884 Medium creature composition | Creature row values and complete writer population |
| Flee chosen | Teleport (23) admitted by L2.01518 (in the book, mana at least its cost): cast at a cell scanRange + 1 from the hostiles' mean point; otherwise walk 3 cells away from that point. Each spell routine also holds an Invisibility (12) arm and a walk-to-cell arm behind a repeated Teleport admission; the callers' entry test makes them unreachable while the admission is pure (Medium). No living hostile: idle planner. Back-off is the same with radius 2 and scanRange - 1 (R2-ENGINE-1418). | R2-ENGINE-506 High flee body, Medium centre/away interpretation | Spell admission and concrete destination |
| RU creation arm with session word +0xd8=1 | Halve command +0x44. | R2-ENGINE-884 High stores, Medium selection meaning | Meaning of +0xd8 and complete EN counterpart |

## Area search, flight start, group range and guard engagement

The area list builder (EN L2.06596, RU L2.05939) feeds the flee test, the Teleport arm and the guard picker. It tests the centre cell, then for k = 1..r and j = -k..k the cells (+k,+j), (-k,+j) and, when |j| is not k, (+j,+k), (+j,-k), where +k and +j are added to the key's high and low bytes; each cell counts only when its flag byte has bit 0x20 and the lookup returns a unit; hits are appended at the list tail (R2-ENGINE-2694).

| Input/state | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| Unit stored at record +8 (kind 3) in the search | The lookup returns the record dword +4 only; placement stores kinds 1 and 2 at +4 and kind 3 at +8, so a unit of movement type 3 (flyer, Medium) alone is not listed. | R2-ENGINE-2690 High bodies, Medium no other writer of +4 | Play result |
| Flight start | Health <= command +0x44, a nonempty list after the relation filter; the walk arm needs a listed unit with health above 0, else the idle planner runs. | R2-ENGINE-2691 High EN, Medium relation table | Value of +0x44 in play; second test L2.07747 |
| Range for the group scorer | Spell object byte +9 when selected-spell byte +0x78 is set, the book returns the object and word +0x9a is not below its word +0xc; otherwise unit byte +0x12c. | R2-ENGINE-2692 High producer, Medium scorer use | |
| Sources of the range | RU message arm L2.07853 (EN twin unread) toggles +0x78; spell +9 comes from table column 6 at EN L2.12532 and from the fill L2.00045 (RU read); +0x12c from unit setters. | R2-ENGINE-2693 High stores and column name (R2-ENGINE-1247, R2-ENGINE-1249), Unknown computer-owned +0x78 | Run of the original |
| Posted guard engagement | The head of the filtered list around the post: smallest ring k, then smallest j, then the order above; no distance compare or tie test; walk-back does not stop the engagement (unit-level order 0xb; a player's guard: Medium); a wide unit is listed per cell (Medium). | R2-ENGINE-2695 High EN bodies, Medium unlink order and wide units | Run of the original |
| Flee position read | Fine coordinates 256 x cell byte + fraction byte of the unit's +0x10 record for the unit and each listed unit; no size term in the position arithmetic (anchor meaning: Medium, R2-ENGINE-1139; size does not enter the position arithmetic); the mean counts one node per cell found. | R2-ENGINE-2696 High reads, Medium anchor meaning | Run with a wide unit |
| Flee destination | dx, dy = own - mean (0 becomes 1); the axis of larger absolute difference (tie y) moves r x 256 away, the other follows the line, truncated; then >> 8 and clamped 8 .. extent - 9; r = 3 walking, scanRange + 1 for Teleport. | R2-ENGINE-2697 High EN | Run with a wide unit |

## Health thresholds, difficulty and attack order

Withdraw and Wimpy are Units columns (R2-ASSET-229). The stat reader stores them in command +0x40 and +0x44 for a unit whose template loads (Medium: loader condition, script-created creatures; R2-ENGINE-1001). The map arm scales a non-Human record by the difficulty word when Session +0x74 is 0 and the value is not 2 (R2-ENGINE-1002). In the bodies read, the only direct caller of the threshold post-step is the group tick (byte scan; indirect and jump routes unread, Medium; R2-ENGINE-1003). The order-3 arm passes command +0xc to the planner with no null test (R2-ENGINE-1004). In the bodies read, LOAD leaves the thresholds as saved (R2-ENGINE-1005).

## Reach of the per-unit selector and the event list

The record append L2.01727 copies a 0x54-byte record by value and the element destructors L2.06061 and L2.06283 read no record field in their windows (R2-ENGINE-1990, High as windowed; the RU record destructor L2.07817 is read empty in R2-ENGINE-1942); the group assignment L2.02424 posts a kind 4 record carrying the group pointer when L2.02502 returns nonzero for the group and for its machine list, read as the nonempty test from the branch shape (R2-ENGINE-1992). The programme 3 body calls L2.01530 or L2.01531 per member and not the selector (R2-ENGINE-1991, High body; callee reach Medium).

Selector L2.01725 is reached through L2.01726 from the programme-0 route; the per-unit loop L2.01724 has no reference found (R2-ENGINE-1017, Medium; its body runs L2.01726 on each unit of one list and was scanned again with the same result, R2-ENGINE-1988). The executor tail is bounded by R2-ENGINE-1020. Records appended to session list +0xbbec have no read operand found in a RU sweep; aliased readers stay open (R2-ENGINE-1021, Medium). Programme 3 route L2.02466 makes no direct call to the selector; in the census of R2-ENGINE-1017 (Medium) a hero in programme 3 reaches it only if loop L2.01724 runs, and an indirect or computed route is not excluded (R2-ENGINE-1041, Unknown composition). A member of a programme-0 group therefore reaches the selector once per Group pass, one in 16 counts of session +4, while the actor step runs on every count; the dedicated server holds seven of the RU routines at the RU address plus 0x31e90, matched by their first 20 to 40 masked instructions, with the same call sites in the forms scanned (E8 and E9 rel32, four-byte occurrences), no direct reference to its loop in those forms, and its tick gates the Group pass on the same low four bits equal to 6 (R2-ENGINE-2590, Medium; no per-unit timer is read, and what resets +4 is Unknown).
The Group pass runs only when session counter +4 mod 16 is 6 (R2-ENGINE-1016). The idle planner ranks list candidates by distance then turn (R2-ENGINE-1018) and the re-pick writes +0xc and +8 (R2-ENGINE-1019). The write census counts no unit-order writer at +0x50 (R2-ENGINE-1022).

Group methods write programme byte +0x20 (R2-ENGINE-1040, High bodies, Medium completeness). A found target stores +8=6, +0xc and +0x14 at L2.01525, with a mage branch for owner +0x2c zero (R2-ENGINE-1043). The switch L2.03275 has 27 arms, each one call. Routine L2.05852, called with ecx = session +0xbbec at L2.06082, walks a chain and passes each record pointer to unread L2.06061; whether any arm or that helper reads a record is Unknown (R2-ENGINE-1045, R2-ENGINE-1021).

Counted run (EN, one mission-10 launch, one hero): R2-ENGINE-1072 (loop L2.04213 and wrapper L2.02403 had 0 hits in the span; route serving the hero Unknown in launch 1), R2-ENGINE-1073 (actor step once per scheduler counter value per unit; the counter advanced 16.1 and 32.1 per second in the two launches), R2-ENGINE-1074 (a ground click wrote order 1 and moved the hero to another Group object).

Continuation reads: R2-ENGINE-1075 (EN return addresses L2.06121 and L2.06122 of L2.04984 lie in the idle planner's no-candidate arm and in the programme-3 route; which of the planner's six E8 callers served the hero is Unknown in launch 1), R2-ENGINE-1076 (RU programme 4 and Guard A bodies, including Guard A's arm L2.01733(member, 1), which does not call the idle planner; the empty-Group store of programme 0xff), R2-ENGINE-1078 (a second EN launch: with no attack order the hero read order 0xc and a strike state on another owner's unit, and the idle planner's entries by return address), R2-ENGINE-1077 (256-instruction masked comparison of RU and EN bodies; 16 pairs equal, seven differ at a later index, the EN twin of L2.05852 stays ambiguous).

## Target choice and continuation boundaries

Assignment L2.02424, called by Guard A, Guard B, programme 2 and programme 5 (R2-ENGINE-881), clears every member's target +0x20 when L2.02502 returns zero for the group or for the machine list at +0xa68 (read as the emptiness test from the branch shape). Otherwise it posts a kind 4 record and gives each member the first element with the strictly least score of L2.00057 below 0xffffff, or 0 when none scores below it; it applies no distance bound of its own (R2-ENGINE-1992, High body in RU; R2-ENGINE-503). The scorers combine L2.01522 (the larger of two values each passed through the unread L2.01523; a Chebyshev cell distance in R2-ENGINE-503), a kind byte, table bytes at machine +0xa54, a bearing helper and a byte turn difference; the final arithmetic is read in R2-ENGINE-503 and R2-ENGINE-1495 (R2-ENGINE-1993, High per helper).

Assignment L2.05173 rejects adjusted distance above 1 and selects the first
strictly least score; preference/kind meanings remain bounded
(R2-ENGINE-1111). Group sight gathers marked-cell world units before relation,
effect and health filtering; leash loss followed by assignment is only a
bounded pursuit-ending path (R2-ENGINE-1112). Programme setters are separate
from member-order setters (R2-ENGINE-1113, R2-ENGINE-1107). The direct writer
census and named target writers do not close all live stores
(R2-ENGINE-1104, R2-ENGINE-1105).

Strike admission and HP application use distinct tests (R2-ENGINE-1106), and
empty-route/arrival branches have separate signals (R2-ENGINE-1108). A hit
hook's local stores do not prove later order retention (R2-ENGINE-1109).
Darkness adjusts overlapping sight-coordinate words for the read predicate,
with complete target effects still open (R2-ENGINE-1110). Delivered cadence
and per-body EN coverage keep their limits (R2-ENGINE-1114,
R2-ENGINE-1115). Remaining readers, predicates and runs are named on the
[planner page](orders.md).

Light and Darkness lower the sight byte +0xa5 that the ray scans and the planner, movement
and group routines read: Darkness for a Human or Humanoid occupant, Light for a Unit occupant,
by 1+P/30 cells while the byte is at least that amount (below it the Effect arms wrap the byte
modulo 256 and no arm clamps; whether a reader clamps is not read except the ring walk's limit of
19 rings, R2-ENGINE-502), with no owner test (R2-ENGINE-1236, R2-ENGINE-1237, R2-ENGINE-1238,
R2-ENGINE-1239). The unit's own player receives the changed word (Medium; for Human and Humanoid
units with word +0xe in 0x21..0x3f another player may receive it, Unknown) (R2-ENGINE-1240), expiry
adds the shift back (R2-ENGINE-1241), and the per-class result is Medium (R2-ENGINE-1242)
(High for the arms, Medium for the reach, the delivery and the fog link).

Area reach of these Effects (Medium throughout): Light and Darkness pulse onto cell entry +4 only, so kind 1 or 2 units
(Units rows with movementType 1 or 2, which include Ghost and Bee; R2-ASSET-327, R2-ASSET-328, R2-ENGINE-1530) are
reached and kind 3 units (Bat_Sonic, Dragon, Succubus; a flier by name only) and buildings are not
(R2-ENGINE-1535); in EN sight is base once per 16 updates between the end of one pulse's Effect
and the next pulse (R2-ENGINE-1534). Blizzard passes the kind 1 or 2, kind 3 and building occupants of
its one sampled cell per pulse to a damage object that admits all three (R2-ENGINE-1533; cell validity band `8..W - 9`, `8..H - 9` confirmed High in both roots, R2-ENGINE-1668; cross-reference, not a statement about this page's subject: EN positioning L2.00312 ignores the clamp's return at both calls (R2-ENGINE-2094, EN, High), and a map unit whose cell lies in that band is tested at the clamped cell and skipped with a log line when that test fails or, with Session +0x74 nonzero and a clamped y below 12, because the test is skipped (R2-ENGINE-2094, EN, Medium for the outcome; R2-ENGINE-531); resolver rejection by
target flag +0x4c bit 8 is unread in EN); the cells and pulses of the other area spells
are in R2-ENGINE-1536; Fire Ball hits a multi-cell unit once per covered cell (R2-ENGINE-1537, Medium).

The orders page's static continuation adds bounded clauses. The selector calls
the stop chain for order 3 when the target's +0x54 is 0x10 (R2-ENGINE-1121; the
order-0xc ending of the chain is R2-ENGINE-1020; the meaning of 0x10 is Medium; orders 8 and 0x11 are tested alike and the cast orders 0xd and 0xe are not, R2-ENGINE-1548; the immediate stores of 0x10, mov with displacement 0x54, are two per root and on the death path, register and other store forms unread, R2-ENGINE-1547, amending R2-ENGINE-1121)
and stops order 1 on the +0x90 arrival flag at the destination
(R2-ENGINE-1121). The attack planner stores no order; with target +0x4c bit 8
set it runs the idle planner, and with a null or self target it first takes the
first unit of L2.02117 and runs the idle planner only when none is found
(R2-ENGINE-1120). Byte +0x4c bit 8 has a bounded census of byte stores
(R2-ENGINE-1122; its writers are one setter and three clearers, R2-ENGINE-1920, and the full write census is R2-ENGINE-1922). A script action switch reaches Group methods; the case
routines read store only into a result array
(R2-ENGINE-1123, R2-ENGINE-1124). The slot +0x34 blow and approach wrapper
(R2-ENGINE-1125), the constant preference bytes (R2-ENGINE-1126), the standing
helpers (R2-ENGINE-1127), the EN input cells and order-4/0x11 setters
(R2-ENGINE-1128) and the clock imports and RU mode selector (R2-ENGINE-1129)
keep the grades stated on the orders page. Root correspondence
remains bounded by R2-ENGINE-1115.

The orders page's staff section composes, by the code read, the attack with a
weapon that has a Spell (R2-ENGINE-1144, Medium; no run was made), unless an
earlier planner branch takes the unit elsewhere: admission by the Chebyshev
distance to the target's nearest body cell at a cell centre (R2-ENGINE-1139),
body sizes from byte +0x49 (R2-ENGINE-1140), no sight operand in the bodies
read and 92 direct callees unread (R2-ENGINE-1136), anchor-cell tests on the
marked-cell path of the sight lists, whose callers were not counted
(R2-ENGINE-1137), no distance re-test after admission in the bodies read
(R2-ENGINE-1138), command +0x78 read with its writer Unknown
(R2-ENGINE-1142), the book cast's spell +9 admission (R2-ENGINE-1143) and the
EN item kind of a staff (R2-ENGINE-1141). The weapon constructor L2.05910 is
called by the record loader L2.07611 and four other routines (R2-ENGINE-1367,
Medium). Its weapon setup L2.03904 stores type 2 and the ID with kind 1
(R2-ENGINE-2670). Bag message 0x76 with list id 2 (byte +0xc = 2, ORed with 0x80 for a part of the bag) carries a unit's bag from head to tail over a first and an end index; seven of the eight calls of its sender are in the script actions, and the bag message of actions 12, 13 and 38 is this list (R2-ENGINE-1747 amended). The client rebuilds the unit's list +0xd0 in that order and appends one gold entry last when unit +0x1b8 bit 0x20 is set; the shop's hero strip shows +0xd0 (R2-ENGINE-2671, High for the sender and Medium for the walk order, the client arm and the gold entry; which caller sends during a shop visit is Unknown). In EN the strip paints the gold entry as a back from a name ending backinv.bmp with a .16a picture from a name ending money\money.16a over it, and an item cell on that back or on backinvg.bmp by an item and unit flag test (R2-ENGINE-2673, Medium for the names and the flag test). In EN the modal push L2.03080, which sets application flag +0x404 bit 8 for any box but [app+0x3c8], has 27 rel32 call sites by byte scan and none in the shop code, and no shop child holds the money-cell setter L2.07528 (R2-ENGINE-2675). No installed data.bin item row and no itemname.pkt record has 12 as Slot or
kind except the boots (Medium that either is the engine's item type; the object
+0x44 type of a built item is read only through R2-ENGINE-711 and
R2-ENGINE-265); a Staff is kind 1, attackType 3, physical 0 to 0 (R2-ASSET-297, R2-ASSET-298; the kind of the item ID equals that Slot for all 395 equipment IDs, R2-ASSET-420, R2-ASSET-421),
and its cast pays no mana (R2-ENGINE-1441, Medium). A weapon's shop price adds its cast spell apart; an
armour's or shield's spell enters the effect size S of the surcharge trunc((1.5^(S/70) + 1) x S x 50)
(R2-ENGINE-1824, High for the order; Medium for the price).

Cross-reference (R2-ENGINE-2155): a map sack item (u32 id, u16 word, u32 binding) has no field that sets a use limit of its own: the id selects the item row, and the limit the equip test applies is parameter 15 of that row (EN `L2.08558`, RU `L2.01311`, equal under the address mask): Armor, Shield or Weapon needs bit 0 for a non-mage or bit 1 for a mage (Medium for the class names, the row identity and other limits; reached only for a nonzero item word, which is 0 in every installed item).

## Keyboard orders and the defend order

The mission letter keys G, T, R, P and L send input types 0x17, 0x18, 0x14,
0x13 and 0x12 to the selection; on the RU input chain these become orders
0xb, 0xc, 0x16, 0x1a and 0x17 (Medium for the order numbers: RU chain only,
conditional on the handler's admission, R2-ENGINE-1107), while A, M, D and S
only set a cursor mode (R2-ENGINE-1179). Order 0x1a searches square rings
around the unit for an accepted cell, stores it at command +0xa with
prepared +8 = 0xc, and with none calls the order-0xc setter
(R2-ENGINE-1183). Order 8 approaches the defended unit beyond range r,
command byte +0x70. Within r a defender with a book plans spell 0x18 on the
defended unit when (defender word +0xa0 is 0 and defended +0x94 < +0x96) or
(+0xa0 nonzero, below defender +0x9c + 3, and +0x94 < +0x96 / 2), the spell
is in its book and its word +0xc is at most defender +0x9a
(R2-ENGINE-1185); in every other case it runs the attack helper over an
area list around the defended unit (R2-ENGINE-1188). At distance below 2, when the prepared
byte left by the helpers is 7 or outside 5..9, it steps r cells away along
the line between the two cells, clamped to 8..size - 9; no read body reads a
facing field (R2-ENGINE-1184).

The application key routine handles Pause, Esc, F1, F2, F3, Num+ and Num-
(R2-ENGINE-1181); Num+ and Num- step the game speed index 0..8 through the
setter that R2-ENGINE-620 describes (R2-ENGINE-1182). The view key
routine and its three key tables are read in R2-ENGINE-1178 and
R2-ENGINE-1180 (the third table's arms); 39 of the 46 key
entries of the RU install text have an arm in the read routines
(R2-ENGINE-1186). In EN allods2.exe the Space arm calls builder L2.06508, the
one found sender of the multiplayer return request 0x4b, when application +0x404 = 1,
+0xc0 = 0 and view +0x3f6c word +0x104 is at most -40 (Medium that these hold in a
multiplayer game and that the word is the hero's HP; Medium that no other sender
exists). The client branch has no timer; the delay before the return is Unknown
(R2-ENGINE-1908).

## Cursor modes, the order panel and the Defend list

This path reads no list stored for the defended unit; it reads the map's
shared scratch list, rewritten by each call. Each call rebuilds it from the
units on the cells within r of the defended unit's cell, where r is byte +8 of the object
at defended +0x1c0 (5 for every unit read, R2-ENGINE-1440). The search takes the centre cell first, then square
rings. The list is then filtered with the defended unit as the reference
(R2-ENGINE-1188; the EN search body and the filter meanings are Medium).
With the list empty, order 8 reads as calling the idle planner for the
defender, which stores no order in its own body; the ordinary selected branch
prepares 6, and the default branch prepares 0xb or 0 or runs a mage helper.
The order 8 planner has one direct caller; the scan excludes only direct
references, not calls through computed addresses (R2-ENGINE-1189; the composed
path is Medium).

View mode +0x9b4 sets the cursor:

- modes 1, 2, 4, 5 and 6 set the attack-or-move, move, defend, cast and
  0x1a cursors through the mode setter;
- mode 8 maps to the 0x1d cursor in the table, but no setter path holds
  mode 8, so that cursor needs another source (Unknown);
- modes 3 and 7 set none.

A map click sends by cursor:

- type 0x19 on a hovered unit, or 0x16 at the point;
- 0x16;
- 0x1b on a hovered unit;
- the cast;
- 0x1a at the point;
- 0x1d at the point, only if another source sets the 0x1d cursor (Unknown).

A click with a nonzero mode stores mode 0 and, by the pushes in the window
(the call itself lies past the window end, Medium), posts 0x40b to the panel;
a click with mode 0 does neither (R2-ENGINE-1190).

The EN order panel has 8 buttons in two rows of four in its hit-test
geometry. Pressing an enabled button i (message 0x201, read as a left press)
asks the view for mode i + 1 through the mode setter (the wParam + 1 argument
is read in an older listing, Medium). The setter stores the mode when the
allowed-mode mask has its bit (Medium: L2.06497 as the allowed-mode set). For
arguments 3, 7 and 8 it reaches three immediate senders (types 0x17, 0x18 and
0x14), each followed by mode 0 (R2-ENGINE-1191, R2-ENGINE-1179). Which buttons are enabled, and the RU
panel, are Unknown.

Prepared 4 reads as approaching command +0x18. Prepared 0xc reads as walking
to cell +0xa, waiting one call there and clearing prepared. The order 0x1a
planner stores the cell its ring search added last, if the list append counts
the node (R2-ENGINE-1192, RU; Medium).

In EN, key release L2.06589 clears the Shift, Ctrl and Alt flags and sends
nothing to the application's +0xcc object in its own body; it calls unread
routines. The view key routine sits in view slot +0x6c. The key cell bytes are
the same in both roots; in EN the application routine forwards 0xc0 and drops
0xbc..0xbf (R2-ENGINE-1193). The RU E and Alt routines have the EN
instruction structure (the E routine's class handle and callee are Medium),
and the RU speed cells match EN (R2-ENGINE-1194).

The Ctrl+N, O, K, T and C toggles are process globals (section not read).
The census finds no direct writer of T except its key arm; a write through a
computed address is not excluded (R2-ENGINE-1195; persistence over a mission
change or restart is Medium).

## The L key order (0x17)

The L message (type 0x12) carries the sender in word +5 and the selected
ids. With message byte +4 of 1 or more (Unknown for L, which does not write
it) the dispatcher looks each id up in the sender's unit list and drops an
id it does not find or whose unit has +0x54 = 0x10. The found units leave
their Groups and join one new Group; the Group method then calls the order
0x17 setter on each member and sets programme 0x13. Both roots are read;
the sender's list and the stretch to the type switch are Medium. The path
for byte +4 below 1 is not read, and that L takes it is not excluded
(R2-ENGINE-1198).

The setter tests nothing. It runs the reset (the stop routine and command
+0x50 = 0), then stores order 0x17, command word +0 = the unit's own cell
and prepared +8 = 0. In the bodies read it writes no target, primary +9 or
+0xc; its unread callees are not excluded (R2-ENGINE-1199).

The reset's call RU L2.02822 is the footprint pass L2.02410(unit, 0, 1). It
moves no unit: it clears the unit's footprint reference from the ring of map
cells around its position, sets it on the position square and stores movement
+0x80 = the position cell (R2-ENGINE-1213). A unit that dies in the middle of
a step is cleared from both cells of the step (R2-ENGINE-1215). By a reference
scan of allods2.exe in both roots (Medium) the pass has one direct call site
outside the terrain code, in the idle planner tail (R2-ENGINE-1216).

The EN load calls the Players reader (the unit records, Medium), then the
Buildings reader, then makes a new terrain object and reads the per-cell
records into it (R2-ENGINE-1220). The EN Building Serialize calls neither
the building init nor the setter (R2-ENGINE-1221). By reference scans of the
EN executable (Medium), no call site of the ground place, the footprint pass
or the positioning routine lies in the read load bodies, and, in the bodies
read, the footprint fields of an entry after a load are the file's numbers,
replaced by objects on a key hit; the routines that make a unit from the file write no cell by direct calls (EN), those of a building are unread (R2-ENGINE-1222).

Cross-reference (R2-ENGINE-2154, R2-ENGINE-1681): the message sink EN `L2.06997` (RU `L2.05959`) that a failed check reaches formats its argument and logs it or sends it to chat, then returns after its calls; its body reads no node name or text field (Medium that the load goes on: its callees are unread).

On the Group tick, programme 0x13 calls the support routine on each member:

- a player unit that is not a mage gets prepared 0, which the executor maps
  to no handler: on this route it reads as standing, with no walk, turn or
  attack call (Medium); whether the per-unit loop `L2.01724`, whose caller
  is Unknown, reaches the selector and the idle planner is Unknown;
- a player mage with mana 5 or more and bit value 8 heals itself or the
  first wounded ally in list order with spell 0x18 and casts 0x1b on itself;
  buffs 0x14 and 0x15 need bit 0x10 and mana 10; buffs 0xd, 0x13, 4, 8 and
  0xc need bit 0x20 and mana 40; RU read to its end, EN for the first 256
  instructions;
- a computer member gets prepared 0xb, or 8 when its mage branch casts, and
  a computer mage heals with 0x18.

A primary action in progress, the low-health flight and the executor tail
on an empty route still act. No direct route from the group tick reaches the
selector under programme 0x13 (R2-ENGINE-1200; the readings "player" and
"computer" and the composed "reads as standing" are Medium; prepared 0xb
under this programme is Unknown).

The census finds no compare with 0x17. The order ends when another write to
unit +0x50 replaces it: another input order, a script action on the Group,
or a programme handler that stores order 0xc (R2-ENGINE-1201; the negatives
are Medium). The direct references give one route, the L key through the
input arm; no panel button reaches it by a direct reference, and other
builders of a type-0x12 message were not searched (R2-ENGINE-1202; computed
calls are not excluded). A save holds unit +0x50, Group record +0x20 and
command +8; command word +0 lies in the saved block but no save claim names
it, and whether a loaded unit resumes the route is Unknown (R2-ENGINE-1203).

## Health and mana restoration

These are readings of both executables; no run of the original measured a
restoration.

The refill's address stands at three dword sites per root, slot 5 of three
tables per root; two RU tables have a read store of their base and the other
bases are inferred from the entry offset (Medium). The world pass calls the
refill on each object of its list once per 16 session ticks, when Session
+4 is 12 mod 16. Session +4 is the counter the session tick advances by 1
per call in which its +0x94 is nonzero; Session +0 advances once between
two passes. At the scheduler periods of the Speed table one pass takes 496
to 2000 ms, 992 ms at Speed 4 (R2-ENGINE-1204; bodies and arithmetic High
in both roots, milliseconds Medium).

Mana is restored on every pass while below its maximum. Health is restored
on one pass in four, when the signed remainder of Session +0 by 4 equals
that of the unit id +4, and only when divisor +0x98 is not 0: 16 and 64
counter advances between two restorations (R2-ENGINE-1205; that neither
value is negative is Medium).

Each restoration adds hundredths: 2 * max * (+0xde + 100) * K / +0x98 to
health and max * (+0xe2 + 100) * K / +0x9e to mana, with C truncating
division. The remainders stay in bytes +0xa2 and +0xa3; the pool is capped
at its maximum after the remainder is stored. With the defaults 100 and 50
and modifiers 0 each restoration adds 2 % of the maximum. K is 3 when
Session +4 minus the unit's stamp +0x138 exceeds 80, else 1; the move step,
the strike senders and three further senders, called from the address range
of the cast routine, set the stamp; a cast through the unit sender stamps it, so K is 1 for 5 passes after a cast (Medium: 5 or 6 by tick order) and the restoration does not pause; a move or strike also stores a stamp, so K stays 1 while a unit keeps moving or striking (R2-ENGINE-1565). Effect tag 8 adds to +0xde without a
clamp; tag 11 adds to +0xe2 only for a unit with mask 4 of +0x4c (named the mage bit, Medium) (R2-ENGINE-1564, R2-ENGINE-1206;
formulas High, sender meanings and writer completeness Medium).

An item's tag 11 value M adds M percent to the mana rate of a mage: each pass restores max * (M + 100) * K / D hundredths, D being the Units row's MP regeneration when the reader stores it (114 of 180 rows hold 0, EN equal to RU, and all 114 have manaMax 0, so no division by 0 is reached for a Units-row unit; a hero's D is unread, R2-ENGINE-2006), so an item of M 50 turns 2 % of the maximum per pass (D 50, K 1) into 3 %; the interval is the world pass of 16 session ticks (R2-ENGINE-1566).

Prismatic Spray takes its extra victims from Group sight of the caster's
`+0x70` members. The candidates are hostiles (bodies only when no living hostile is in sight; Medium), ranked by
edge distance from the caster, then by the turn from the caster's facing, and
admitted up to the spell's range byte. The target comes first and the list is
cut to the cap (R2-ENGINE-1766, High / Medium). Drain Life stores the caster
as the victim's killer and stores its spell id. A unit at health 0 or below
falls and dies at -10 or below, and the kill route may credit the stored killer
(R2-ENGINE-1767, High / Medium; the credit is Medium). In RU a mage's spell hit stores its Sphere in victim
byte +0x48, which the kill reads as a spell id; an RU spell kill offers its experience to award index 1 for
Spheres 1 to 4 and index 2 for Sphere 5 (R2-ENGINE-1826, Medium for the credit in play). A non-mage's weapon
Spell fires only when the blow's damage and the target's health after it are above 0, except Spell id 2, which
fires on every strike that reaches the cast test (R2-ENGINE-1829, High / Medium).

A unit with +0x54 = 0x10 or with health 0 or below restores nothing; below 0
the refill takes 1 health on one pass in four, and corpse ageing lowers
health separately, so the total loss per pass is not this figure alone.
Corpse ageing takes 1 health on every second world pass (Medium for the Session counter identity; a third caller ages units outside the world pass); a corpse of a class other than 0x21..0x24 reaches
kind 5 below -600 and is released (R2-ENGINE-1765, High / Medium). The stage tests are strict: kind 2, 3, 4 and
5 below -10, -20, -40 and -600. In RU a corpse of class 0x21..0x24 is held at -61 with kind 4 and never gets kind 5
by ageing; in EN it stops losing health below -60 but gets kind 5 when its health is below -600 at an ageing call
(R2-ENGINE-1825, High / Medium). The
body tests no owner, side, player, order, combat or cast. Which classes the
list holds is Medium (R2-ENGINE-1207). A census of word stores to health and
mana finds no other restorer of a living unit over time among the stores it
classified; nine RU word stores are unclassified and are not excluded. A
per-player pass revives a hero at health -40 or below to full health and
mana, and no pass over time was found calling the remaining full sets
(R2-ENGINE-1208, Medium). The RU Unit serializer holds the pools, maxima,
divisors, remainders, stamp and the raw block that covers the modifiers;
Session +0 and +4 in a save are Unknown (R2-ENGINE-1209).

## Computer caster spell and target choice

A computer mage (mage bit, owner +0x2c nonzero; "computer" at Medium) chooses
book spells in three routines: the offensive choice, called by the attack
planner after its slot draws, and the heal routine with its support choice,
called by the idle wrapper. Each has one direct caller in each root; the
priority routine has no direct reference in any form searched
(R2-ENGINE-1244, R2-ENGINE-1250). The heal routine heals the caster when
hurt, else the first wounded unit of the Heal-radius area list around the
caster that the relation filter keeps (bit 2), else calls the support
choice: Shield on the caster when its effect bit 27 is clear, then one drawn
list member of the caster's owner, healed when hurt or given a drawn
Defensive book spell at full mana (R2-ENGINE-1245, R2-ENGINE-1246). The
offensive choice casts a drawn book spell of ids 1..28 whose Defensive value
is not 1 at the victim, unless Mind above 59 and a draw below 30 of 100 send
it back to the planner; the three routines never choose Slow (29) from the
book (the loops stop at 28); that no other routine chooses a book spell is
Medium (R2-ENGINE-1244, R2-ENGINE-1247; per-spell census R2-ENGINE-1248). The EN bodies equal RU
after masking (R2-ENGINE-1249). How often these routines run per simulation
tick outside the Group pass is Unknown.

Every direct path into the offensive choice, the heal routine and the support
choice passes the mage-bit test (byte +0x4c bit 4) in the attack planner or
the idle wrapper; on those routes mana is compared only inside the three routines. In RU a creature
with slot spells and no knownSpells mask lacks the bit (Medium: other writers of the byte are not censused), so the direct paths read do not reach
them; the path read that prepares a spell for it is the planner's slot draw, whose spell
comes from the slot id the template loader stored (R2-ENGINE-3551).

Heal decision paths of the RU image, with the mana comparison each carries
(RU read; EN at the grades of R2-ENGINE-1200 and R2-ENGINE-1249). The cast
preparer has 35 direct calls in 11 owners (nearest-prologue heuristic) in
each root and no other form of reference. The RU getter takes the constant
0x18 at three sites in two routines, and `L2.01512` admits it; operands of the
other call sites are not tabulated (R2-ENGINE-2040).

| Path | Mana test before the cast | Claim |
|---|---|---|
| Computer idle route, heal routine `L2.01513` | signed mana word above the constant 10; no cost compare | R2-ENGINE-2041 |
| Its support choice `L2.01533`, Heal arms | none of its own; the caller's mana above 10 stands | R2-ENGINE-2041 |
| Player-kind planner `L2.01512`, self and ally Heal | signed mana word at least 5, then admission `L2.01518`: mana at least the spell cost word | R2-ENGINE-2041 |
| Router `L2.01527` (selected byte `+0x78`; two of its eight byte stores are written by a client message) | admission `L2.01518` | R2-ENGINE-2041, R2-ENGINE-2042 |
| Slot cast `L2.02111` (no Units template books Heal in a slot) | none | R2-ENGINE-2041 |
| Cast routine `L2.00027`, reached by every cast (composed, Medium) | mage without item: cost above mana returns 0, else the cost is subtracted | R2-ENGINE-2041 |

The writers of the selected-spell byte are counted in R2-ENGINE-2008; two of
the eight stores are the message arm of R2-ENGINE-2042, the others are not
classified.

No heal path reads a percentage of health or mana, a map or a Group record;
target choice reads the owner and the relation matrix byte; the preference byte gates the player-kind steps only and the computer
routines read none (R2-ENGINE-2042, R2-ENGINE-2043). A null getter
result (Heal absent) returns without a cast in `L2.01513`, `L2.01533`,
`L2.02111` and `L2.01518`; a null book pointer is tested only in `L2.01513`,
and the getter's behaviour for a null `this` is Unknown (R2-ENGINE-2043).

The book getter returns 0 for an id at or beyond the stored count or for an empty slot (R2-ENGINE-2000, High RU, EN unread). In the target apply a unit of the three unit classes whose size byte is above 1 (Units tokenSize 2 or 3, 25 of 180 rows) takes the rebuilt cell object, any other unit of those classes a copy of its position (R2-ENGINE-2002, Medium for the set of targets). The support choice's helpers are read in RU: L2.02476 gates on cell flag 0x20, L2.01588 returns the Chebyshev distance to the nearest body cell (R2-ENGINE-1139) and L2.04531 finds then removes a list element (R2-ENGINE-2003, Medium; its callees L2.00322 and L2.04540 are unread).

The point apply routes each spell row by its damage columns and id (RU). Ids 1, 2, 3, 5, 7, 9, 10, 11 and 16 build a damage block and go to the common tail. Ids 4, 6, 8, 12 to 15, 17 to 21 and 27 to 29 take an effect arm and then the tail; the delete branches of ids 12 and 18 return without it. Ids 22 to 26 (Control Spirit, Teleport, Heal, Summon, Drain Life) act directly and return without the tail (R2-ENGINE-2004, R2-ENGINE-2005). The tail aims shape 1 (21 rows) at the target unit and shapes 3, 4 and 5 (ids 2, 3, 6, 7, 9, 14, 15, 17) at the cell object with the row's radius; Delivery 2 (ids 1, 2, 5, 10, 11, 16) adds a projectile object. The branches are High in RU; the join of table columns to the code is Medium; the effect-list add, the area constructor and the area step's cell loops are read (R2-ENGINE-2010, R2-ENGINE-2011, with the cast timing in R2-ENGINE-1262; the area step's cell loops are read (R2-ENGINE-2010); which cells an area hits is R2-ENGINE-793 and R2-ENGINE-795, and the occupant routine tests no owner or relation (R2-ENGINE-985)); the other callees of the arms are unread. The RU stores of the range byte +0x12c in the unit classes are the default 1, a copy, equip, unequip and one type-specific 5 (R2-ENGINE-2007, Medium). A census of RU `mov` stores with displacement 0x78 finds two byte stores through the command pointer at `L2.09176` and `L2.09177`; their routine is unread and the writer of the command byte is Unknown (R2-ENGINE-2008, R2-ENGINE-1142, Medium). The indexed dword store at `L2.09178` is the +0x78+0x14i slot copy of the type-4 pass into a Shop object, made at map load (R2-ENGINE-2009, R2-ENGINE-512, R2-ENGINE-033, Medium). The staff composition is R2-ENGINE-1144.

Cross-reference (R2-ENGINE-2156): in the second game, the loader's type-4 branches (EN, RU) send the Shop, Inn and Pointer kinds to their own object types and every other kind to the plain Building path, and kind 0x21 reads the size extension; the EN client map build gives kinds 0x21 and 0x25 nine-piece objects and every other kind a static object, and the EN state-15 arms branch on 29 placed kinds (Medium that no other kind reader exists).

Cross-reference (R2-ENGINE-2110): the Shop constructor bodies (RU `L2.02545`, EN `L2.01634`) store nothing in +0x70..+0xbf; the stock in that range is the first 11b entry whose dword 0 is the Shop's type-4 id.

Cross-reference (R2-ENGINE-2112): the client's map build copies the 64-byte type-0 field from map+0x98 into Session+0x1c8.

Cross-reference (R2-ENGINE-2139, R2-ENGINE-2140): the map build accepts a loaded map only with a type-2 record; in the windows read, the other direct callers of the map constructor do not test the load status.

Cross-reference (R2-ENGINE-2141, R2-ENGINE-2142, R2-ENGINE-2143): in mode 3 the client puts Session+0x1c8 as `mapname=` into an announcement text it passes to each entry of its announcement list; the EN map list keeps a map's 64-byte and 512-byte type-0 fields as an entry's name and description, and what shows them is Unknown; no text file named after a map is found (Medium).

Cross-reference (R2-ENGINE-2113): the EN register loader stores `Variable[i]` into register `Value[i]` through the count getter `L2.02664` and the element accessor `L2.02667`, which are read for other receivers; that its receivers are the same class is not shown (Medium).

From the Shield arm of the support choice to the end of the recovery draw, a Shield cast at the caster draws once on the
read path in RU, the recovery draw of the step that calls the apply; the bodies of the cast, the Shield arm and the
Effect constructor hold no draw call, and the single-target object skips the hit hook for a Defensive spell
(R2-ENGINE-1577, R2-ENGINE-1578, Medium; callers, list helpers, callees and virtual calls unread; the EN twins of
`L2.00031`, `L2.02072`, `L2.08110` and `L2.02074` are unread). A Poison Cloud Effect applied again to a unit that
carries it ends with remaining duration 128, the maximum of the standing value and 128, never a sum (R2-ENGINE-1575,
R2-ENGINE-1576, Medium; RU).

No body read chooses a point for an area spell. The offensive choice casts at the
victim unit; the special cast uses the victim's cell (for Acid Stream, a cell
beside the caster toward the victim). No body read tests the own or allied
units in the area. The centre is the own point of the unit
(R2-ENGINE-1490, Medium for the composition).

In a Group pass (once per 16 counter values, RU; EN Medium) programmes 1 and 2
(a member at its post, with L2.00490 nonzero) and 18 (the same, with two
further gates), 3 and 5 reach the heal routine for a member without a target,
programme 0xff when the idle planner finds no candidate, and programme 19 for
every member; runs outside the Group pass are Unknown (R2-ENGINE-1420). The
post-step then decides break-off for the same member: when Teleport is in the
book and mana covers its cost it casts Teleport at a cell scanRange + 1
(back-off: scanRange - 1) from the hostiles' mean point; otherwise it walks 3
cells away from that point. Each spell routine also holds an Invisibility arm
and a walk-to-cell arm behind a repeated Teleport admission; the callers' entry
test makes them unreachable while the admission is pure (Medium). With no
hostile it takes the idle planner (R2-ENGINE-1418). Break-off runs once per
Group pass per member from the post-step; flee also runs from selector cell
0x16 (cadence Unknown). The bodies read keep no flight state; each decision is
re-made (R2-ENGINE-1419). Withdraw and Wimpy are hit points; of 180 populated
Units template rows, 40 book Heal, all by knownSpells, and of them only
Succubus has a Wimpy (R2-ASSET-293; Medium: books of heroes, summons and loaded
units are not read). The player threshold rewrite
L2.02445 sets +0x40 to HPmax x {0, 2v, 3v}[class] / 100 (R2-ENGINE-1421). No
heal, break-off or Group arm body read reads the difficulty word
(R2-ENGINE-1422, Medium).

The flee test and the flee body use the radius of the movement block's byte +8
plus 5. The byte is the block constructor's constant 5 (R2-ENGINE-1438); the
traced loads read it at 11 sites and write it nowhere, and all 356 saved Unit
and Human records hold 5 (R2-ENGINE-1439, Medium). So the flee radius of R2-ENGINE-506 and
R2-ENGINE-1418 is 10 cells for the test and the walk arm; the Teleport arm lists 5 cells, the
back-off radius is the constant 2, and the guard list radius is 5
(R2-ENGINE-1440). A computer healer that meets both the break-off test and the
heal on one Group pass walks: the post-step's store replaces the prepared heal
with the walk (R2-ENGINE-1442, Medium). When the flee finds no living hostile
in its list it runs the idle planner instead, which may prepare a heal; the
Teleport arm's store is unread (Medium / Unknown). A heal cast during a walk
that is under way is Unknown (R2-ENGINE-1442).

## Guard radius source

The Guard A and Guard B setters (L2.04403 and L2.02519) store a radius argument at +0x2d and +0x38 only when it is nonzero and above the byte already at +0x2d; of the seven RU call sites in R2-ENGINE-1252 (three Guard A, four Guard B), L2.07168, L2.07169 and L2.07155 push 0 and L2.07170 is unread (R2-ENGINE-1994, High setter bodies, Medium argument order); L2.07163, L2.07164 and L2.07166 are read in R2-ENGINE-1252.

The installed Scanning/MinimalGuardRange value is 8 in both roots; the getter
fallback is 10. Guard A's zero-argument floor copies that value; Guard B's
zero-argument branch writes 20 when setup's radius is below it. These writes
are on the group controller. One raw Guard B caller in RU (L2.07155) and two in EN (L2.07156,
L2.07157) are not interpreted, the complete
source-loader chain and the other writer forms remain open. R2-ENGINE-1252
(High data and lookup bodies; Medium delivery, caller and writer completeness).

## Conditional guard distances

With the installed floor delivered as 8 and r=0, Guard A starts at max(b,8),
where b is setup's +0x2c byte. Guard B keeps b when b>=8 and otherwise writes
20. Under the Medium draw range -1..1, baselines 8 and 20 become 11..13 and
23..25 after the first-member latch, affecting the next leash. The no-+4 helper
can write 7..9 and 19..21 through R2-ENGINE-843's no-member arm (reachability
Unknown); the working radius on that path is not bounded below by the setup floor. A nonzero r,
LOAD, another writer or byte overflow prevents a universal minimum claim.
The same radius filters the listed enemy before engage and pursuit; it does
not establish sight detection distance. R2-ENGINE-1253 (High local stores and
conditional arithmetic; Medium delivered bounds; global minimum Unknown).

## Target ranking, detection and Teleport withdrawal (RU reads)

| Input/state | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| Group acquisition tie | Enemy list +0xa68 scanned from its head; a candidate replaces the best only on a strictly lower score; the first of equal scores stays; score 0xffffff gives target 0. The group sight appends at the tail, in world unit list order (the global actor collection held at terrain +0xa456c), the units on sight-marked cells, so of equal scores from the sight walk the unit earlier in the world list wins; when the fallback list +0xa88 fills +0xa68, its order is not read. | R2-ENGINE-1877 High loop; R2-ENGINE-2176 High build and both assignments, Medium world list order in play | Other appenders of the world list; order of the fallback list +0xa88; first term meaning |
| Defender ranking | Kind 3 first, then least footprint-aware edge distance, first listed on a tie, when the defended unit's L2.01728 is 2 or more; kind 3 is removed from the list otherwise. No life or consciousness test in the bodies read. | R2-ENGINE-1878 High bodies, Medium units | Whether kind 3 encodes living; L2.01728 |
| Invisible candidate in the hostile filter | Removed unless a listed unit is within its byte +0x71 by the same edge distance. | R2-ENGINE-1879 High body, Medium meanings | Meaning of bit 0x1000, byte +0x71 and list +0x70 |
| Teleport withdrawal | Flee and back-off cast it; admission is book and mana only. In the RU back-off body L2.07713 byte +0xa5 is not compared; no `cmp` names +0xa5 in either edition (26 sites each), and compares through a register are outside that census. Back-off: a nonempty radius-2 list, then command +0x60 = 1 and the cell cast at the caster's cell moved r = byte(+0xa5 - 1) cells away from the list's mean point, clamped to 8 .. size - 9 (r = 0 for +0xa5 = 1: the caster's own cell; 0xff for 0). | R2-ENGINE-1880 High bodies, Medium absence; R2-ENGINE-2178 High body, census and the call of L2.02454, Medium for the list meaning, the landing test and EN, Unknown in play; R2-ENGINE-1787, R2-ENGINE-1788 High for L2.02454; R2-ENGINE-1418 EN back-off L2.07714 masked-equal to RU; R2-ENGINE-2025, R2-ENGINE-2028, R2-ENGINE-2029, R2-ENGINE-2177 High bodies, Medium absence | Both admission owners read in RU: router L2.01527 and its arm for id 0x17 (returns 0, no cast); planner L2.01512 whole, 11 admission calls, none with id 0x17; EN L2.05315 compared over 512 instructions (R2-ENGINE-2029). The EN router has the same switch cells and its arm for id 0x17 also returns 0 (R2-ENGINE-2177). The landing cell in play for +0xa5 = 1 and 0 is not observed |
| Retreat Mode message | Type 0x46 reaches the withdraw arm through the byte table in both roots; the RU Game Options handler L2.09274 sends control 9 as sub-id 1 and control 7 as sub-id 2. | R2-ENGINE-2026, R2-ENGINE-2027 High bodies, Medium for byte +4 and the control meaning | Byte +4 below 1 at receipt; dialog captions of controls 7 and 9 |

In nine of ten RU/EN function pairs of the four rows (scorer, assignment, helper B, both filters, distance, admission, flee cast, caller L2.01512) the first 60 to 512 instructions are equal after normalisation; no window reaches a function end, callees, tables and globals are normalised away, and equal behaviour of the whole bodies is not shown (Medium). The cast router L2.01527 differs in EN by an extra block (R2-ENGINE-1944).

## Pursuit reference and return

The leash follows the current truncated member mean, so it does not give a
fixed maximum journey from the post. A listed enemy at distance exactly equal
to the radius survives that filter; other sight/score exclusions can still
clear assignment. Target-free Guard A prepares the post return; Guard B's
HP/time and case-5 goals can precede its post return. Visible turn timing and
arrival stay Medium through the planners and active action. R2-ENGINE-1254
(Medium composition in both roots; no new target-writer census).

## Summoned-unit count pass

The world pass counts nonzero caster keys and compares a 1..100 draw with
n, then kills the first linked-list unit of each marked key, at most one per
key per pass. For n=1 that test cannot fire; for n=2 its conditional chance
is 328/32768. It runs at Session +4 mod 16 = 12, with delivered time still
Medium. The read Summon arm supplies no admission-count test; a universal
absence of a cap is unproved. Count-map helpers, list population, death
callees and visible departure keep the composition Medium. R2-ENGINE-1255
(High new helper bodies and arithmetic, Medium composition, global cap Unknown).

The bounded summoned-unit departure census retains the count pass and the
selected transition cleanup; caster loss, timers, general defeat fate and
LOAD outcome remain Unknown. R2-ENGINE-1256 (Medium bounded composition).

## Cast wind-up and recovery

A cast whose routine try succeeds at actor step s runs the apply in step s + c
and returns to substate 0, with completion byte +0x136 = 1, in step s + c + r; a
count of 0 lasts 256 steps. c is caster byte +0x134. r = low byte(+0x135 + t + d
+ k): t = 0 unless a Human caster holds a weapon, else clamp((weapon word +0x4a +
(30 - Reaction) * 5) / 12, 0, 12); d is a 0..3 draw; k is the spell's
Complication byte on a book cast and 0 on an item or staff cast. In the arms and suffix read, neither count reads the target; the per-spell arms of the apply hold no direct operand of the count or completion bytes and their callees are unread (R2-ENGINE-2001, Medium). The defaults are 8 and 4; the Units and Humans readers and
weapon equip write the table values (its handling of -1 is unread), unequip restores 8 and 4, and one unit builder
writes 1 and 1; the writer census covers direct operands only. The apply's
common suffix builds the effect object and adds it, or its projectile, to a
world list; a Delivery 2 spell's effect object enters the effect list max(1, floor(distance / Effect Speed)) steps after the apply (Medium cadence; the effect object's own step is Unknown), a Delivery 1 spell's at the apply, and the walk to range is Unknown (R2-ENGINE-1567, R2-ENGINE-1568, R2-ENGINE-1569). R2-ENGINE-1260 (High
stores, Medium completeness), R2-ENGINE-1261 (High expression, Medium names),
R2-ENGINE-1262 (High step table, effect step Unknown), R2-ENGINE-1263 (High
terms, Medium column bindings).

The executor runs before the actor substate arm in each step. A strike started at step s counts down from s + 1 and
hits at s + c when it does not convert to state 13 (Medium), c being byte +0x134 plus a distance term; a held attack in range hits every c + r + 2 steps (Medium)
(R2-ENGINE-1763: High bodies, Medium time and period).

Across a mission LOAD the actor-step fields +0x58, +0x6c and +0x134..+0x136 are read back into place, so a caster saved in wind-up or recovery resumes its own count (R2-ENGINE-1401: High for the RU body, Medium for EN; that the count runs to its end is Medium, postload callees unread) and begins its next order no earlier than R2-ENGINE-1262's s + c + r (Medium). A loaded timed area effect with a nonzero stored +0x4c continues from the stored +0x50 (R2-ENGINE-1400: High for a stored +0x4c nonzero, Unknown for +0x4c 0), and the read effect serializers store no caster field (R2-ENGINE-1398, Medium for the values after construction; what the effect +0x14 owner key names is Unknown), so a loaded effect reaches its target with no stored caster link (R2-ENGINE-1399, Medium); the HP amount without a caster is Unknown.

The ordinary script action and check wrappers are read independently of this page: local stores and calls are High, delegated effects Medium, and the bodies of actions 33 and 34 are read (R2-ENGINE-1450), their delegated effects Medium. The 19 ordinary check bodies are read the same way, with Medium helper results (R2-ENGINE-1315), and the map-slot actions and check 19 have no local index guard, which proves no safe slot range (Medium; R2-ENGINE-1319). They change no rule above (R2-ENGINE-1313, R2-ENGINE-1314).

The final effects of the other read actions (R2-ENGINE-1314 amended): actions 21 and 24 build the caster Unit of a map building caster, which has no mage bit, casts once and is deleted (Medium) by the world phase when its recovery ends (R2-ENGINE-1740). Action 21 casts spell low8(p4) from cell (p0, p1) at cell (p2, p3) with power word p5, or 99 when p5 is 0 (R2-ENGINE-1741); action 24 casts spell low8(p2) from cell (p0, p1) at unit U with power word p3 (R2-ENGINE-1742); that the spell power equals the word up to 255 is Medium. Both roots ship five action 21 nodes and three action 24 nodes in the scenario maps (R2-ASSET-379). Actions 16 and 32 take a unit off the map and out of the unit registry (R2-ENGINE-1743); actions 17 and 33 put it back at the cell its stored position gives through unread getters (Medium) or within 3 cells, and action 18 takes U off and puts V within 3 cells of U's cell (R2-ENGINE-1744). Actions 19 and 22 give a unit to player P, each in a new group of its own (R2-ENGINE-1745). Action 23 adds p0 to player +0x3c, named gold (Medium) (R2-ENGINE-1746). Actions 12, 13 and 38 build or destroy an item in a bag (R2-ENGINE-1747). Action 20 drops a unit's bag as a sack at its cell (Medium); action 28 moves U's bag into V's, and when V's count is 1024 or more (Medium, unread count helper) U's items stay in its old bag, which nothing owns (Medium) (R2-ENGINE-1748). Actions 29, 30 and 34 set an area effect's remaining time, an effect's duration, or a unit's health, defence or absorption (Medium; R2-ENGINE-1749).

The bodies of the numbers no installed map uses are read in R2-ENGINE-1450 (amended), except action 37, whose cell is a message-formatting arm (Unknown): action 11 removes the item from U+0x7c into V+0x7c (R2-ENGINE-1699), action 27 runs cell move and Guard setter for nonzero owner+0x2c (R2-ENGINE-1700), and action 31 sets Outpost respawn countdown +0xb4 by group number +0xac (R2-ENGINE-1701, amended; p1 goes into +0xb4 of every Outpost whose group number equals p0, for every owner and with no loop exit; the filter passes only the Outpost in the classes with a record, EN Shop and Inn slot 14 unread, Medium: R2-ENGINE-1820; p1 counts container passes without the respawn scale, Medium: R2-ENGINE-1821). Unconscious units stay in their group list while dead units (+0x54 = 0x10, body or no body) leave on the kill walker; checks 1, 5 and 8 count every unit still in its group list (living and unconscious units, not dead units; EN High, RU Medium for checks 1 and 8), check 20 counts Buildings rather than units (R2-ENGINE-1452 amended, R2-ENGINE-1696), and the check loop skips a check whose copied IR+0x58 byte is nonzero (High; that the 8000..9999 mark reaches that byte is Medium; R2-ENGINE-1451 amended, R2-ENGINE-1697).

Script action 6 gives a group one of eleven method calls by its selector p0 (1, 2, 3, 4, 5, 10, 11, 14, 15, 17, 18); the method bodies are read in EN and RU, the other selectors do nothing, and the arms set member orders 0xb, 0xc, 1, 3, 8, 0xa and 0x11 and the group programme value; what these orders and programme values do in play is Medium (R2-ENGINE-1726, amending R2-ENGINE-1314).

The roles of the Session DWORDs that script actions 4 and 5 write are the win counter (+0xbe0c) and the failure reason (+0xbe14) that the result tick reads, sent as victory when the counter is nonzero and as defeat when the reason is above 0 (Medium as the player sees them; R2-ENGINE-1729, amending R2-ENGINE-1313).

Cross-reference (R2-ENGINE-2130, R2-ENGINE-2131): the win counter Session +0xbe0c has 8 raw-displacement hits per image (EN, RU client; RU server): init, instant 4, the detector, a serializer and the result tick; no check reads it (Medium that no other access exists). The RU server detector body adds 1 to it when no class-0x18 unit is listed and +0xbe08 is set; neither RU detector routine has an E8/E9 call or raw DWORD reference found (Medium that neither runs).
Cross-reference (R2-ENGINE-2133): a map with no action 4 node has no win-counter writer that the read code reaches, so no victory is sent (Medium).

EN `L2.03287`, `L2.00491`, `L2.07386` and `L2.07790`, the helpers of the position checks, are read in R2-ENGINE-2562 (High / Medium). None of the 27 script check bodies read in `allods2.exe` (EN and RU) tests that a unit has left a recorded cell (R2-ENGINE-2563, Medium, extending R2-ENGINE-1450); the `a2server.exe` checks are unread. Cross-reference, not statements about this page's subject, each claim giving its own root and grade: the second-game inn and shop shelves (R2-ENGINE-2560, R2-ENGINE-2561), the mission-save LOAD order and precedence (R2-SESSION-660, R2-SESSION-661), the caster list at LOAD (R2-ENGINE-2564, R2-ENGINE-2565), and the shortcut records, Hall pair rows and random state of a save (R2-SESSION-662, R2-SESSION-663, R2-SESSION-664). Further cross-reference, each claim giving its own root and grade: the EN caster consumer, the create path of a LOAD caster and the default constructors of loaded effects (R2-ENGINE-2615, R2-ENGINE-2616, R2-ENGINE-2617, narrowing R2-ENGINE-1562, R2-ENGINE-2564 and R2-ENGINE-1398), the Hall document adders and row routines (R2-ENGINE-2618, R2-ENGINE-2619, R2-ENGINE-2620) and the two compositions on casters after a mission-save LOAD and on the absence of a second Hall row (R2-SESSION-665, R2-SESSION-666; Medium).

Cross-reference, not statements about this page's subject, each claim giving its own root and grade: the second-game multiplayer New Character file (R2-SESSION-670), the join request, the server join arms and the character loader (R2-ENGINE-2630, R2-ENGINE-2631), the item records of the server character file (R2-SESSION-671), the equipment section of a new file (R2-SESSION-672 (partially retracted: the staff of a new mage)), the Multiplayer Church branch (R2-ENGINE-2632), the level bounds in the client's join request (R2-ENGINE-2633), the order and last row of the multiplayer character list (R2-ENGINE-2634), the multiplayer map view and the server map list (R2-ENGINE-2635), the hero's cell after a Shop or Inn leave (R2-ENGINE-2636).

Script check 2 reads x and y as bytes +0 and +1 of the object at unit +0x10 and is an inclusive rectangle test on them (High); checks 3 and 27 read the same getters (Medium) (R2-ENGINE-1730, amending R2-ENGINE-1450). The action dispatch compares the number minus 1 with 0x26 and sends operation 0 and every operation above 39 to the Bad instant arm that action 37's table cell also names, when such an operation reaches it (dispatch only, High; EN R2-ENGINE-2090, RU R2-ENGINE-2091); whether the compiler (R2-ENGINE-1316) admits such a number and the server partner are unread. Cross-reference to second-game map-load placement, not a statement about this page's subject: the cell clamp sets a coordinate into `8..W-9`, `8..H-9` and returns 0 when it moved one (R2-ENGINE-2092 EN, R2-ENGINE-2093 RU; High for the bodies); positioning ignores the return at both calls (R2-ENGINE-2094 EN, R2-ENGINE-2095 RU; High that it is ignored, Medium for the outcome; the test skip with Session +0x74 is R2-ENGINE-531); the EN Building path compares no cell with the band in the bodies read (R2-ENGINE-2096; High for the bodies, Medium for the outcome); new sack registration rejects plane two bit 0 set on the initial border (R2-ENGINE-2097, EN, High).

Script action 25 writes one cell event on the single cell (low8 p2, low8 p3), not a rectangle: event byte low8 p0, power low8 p1, and source and target pairs that are (p2, p3) twice when p4 is 0, else (p4, p5) and (p6, p7); the write replaces an earlier event of that cell (R2-ENGINE-1775, R2-ENGINE-1776, amending R2-ENGINE-1730 and R2-ENGINE-1314). With event 23, a unit whose step ends at the centre of that cell is passed to the cell move, which puts it at the centre of the target cell unless the move test refuses it (Medium for units outside the three step callers; nothing observed in the original), and occupant kinds 1 and 2 also keep the target in command word +0xb0 for one retry by the executor (R2-ENGINE-1778). The power byte and the source pair are unread for event 23 (Medium; R2-ENGINE-1779), and no store to a written event was found in the EN range of R2-ENGINE-1777 (Medium; whole-entry stores and RU bodies other than the empty test not searched). Mission 53 writes such an event from trigger 25 (R2-ASSET-386); both roots ship nine action 25 nodes, all with event 23 (R2-ASSET-387).

Cross-reference (R2-ENGINE-2134): of the 27 check bodies per root only checks 2 and 22 read the fourth scalar p3, and check 22 takes a cell and two bytes; check 2 is the one four-corner area test among the check bodies (High for 26 bodies and the read part of check 27; Medium for the rest; amending R2-ENGINE-1730).

EN `L2.06918` stores the speed, heading, the per-advance x and y bytes and the advance count into the block at unit `+0x1c0` (R2-ENGINE-1470). In EN `L2.03582..L2.06966` it has one call (the step start of R2-ENGINE-1213); that it is the only writer of the step values is Medium. The count is 256 divided by the larger axis byte rounded up (Medium: the absolute-value helper `L2.04968` is unread). For a unit whose kind (`L2.03577`) is 1 the speed comes from the base speed, the multiplier, the slope between the two cells (Medium: the byte read as a height, R2-ENGINE-1340) and the mean of two cell bytes (the sum kept in a byte); for any other kind it is the base speed. The result is clamped to 1..63 (R2-ENGINE-1471); no group term was read. The 18 path and terrain parameters are read from `World\Data\map.reg` with code defaults (R2-ENGINE-1472; tile classifier `L2.06958`/`L2.07473` indexes `+0x54146..+0x54150` and writes no height, R2-ENGINE-1665; client/server type-3 readers in R2-ENGINE-1667); the full tables are on the route page.

Cross-reference (R2-ENGINE-2135, amended): the client copy of the type-3 plane (client map +0x14) is read through the getter `L2.13499` by five callers, and the map draw tells the values apart (R2-ENGINE-5587).

Cross-reference (R2-ENGINE-2136, R2-ENGINE-2137, R2-ENGINE-2138): a type-4 element of kind 0x21 gives the low bytes of its two extra dwords to the Building init as its size in RU `a2server.exe` and in EN; in EN every cell of that rectangle is registered and a new cell entry loses the plane bit values 1 and 4 (bit positions 0 and 2; Medium for passability), and the client keeps both values for its kind-0x21 object.

Cross-reference (R2-ENGINE-2150, R2-ENGINE-2151, R2-ENGINE-2152, R2-ENGINE-1472): by the classifier's arithmetic, 632 of the 1024 `word & 0x3ff` values take classes 1 to 10, 224 take 0xff and 168 (groups 13 to 15) have no class pair; tiles of one class share a terrain byte only when their weight blends agree (with the shipped `map.reg` costs, Medium that the engine applies them, the byte differs within 6 classes), and class 8 and every value with `(tile & 0x300) == 0x200` set the cell's plane `+0x10000` byte to 1 in the terrain build (High; closed to kind 1 units only, open to kinds 2 and 3, Medium, R2-ENGINE-1805). A displacement census of EN and RU `allods2.exe` and RU `a2server.exe` finds the tables `+0x540a6..+0x54150` read only by the constructor's stores, the classifier, the terrain build (`T[0]`) and, in EN and RU `allods2.exe`, the refresh (`+0x5414b`, CostCracked); in `a2server.exe` the `+0x5414b` read lies in a routine not read (Medium that no other reader exists); no image holds a `Pass*` key string; the server's build and classifier equal EN's under an address mask.

Cross-reference (R2-ENGINE-2153): a type-6 record changes its unit's definition values only through 0x24 and 0x26, which, when not -1, replace health `+0x94` and healthMax `+0x96` after the row load and, in the Units arm when `+0xd8` is not 2 and `+0x74` is 0, after the difficulty factor (0.5 or 1.5 in EN and RU); the person arm drops an equal pair; the stores run only for an actor whose word `+0x0e` is nonzero (Medium for the composition; 0x0a and 0x20 have no reader in the census, Medium).

A step changes the cell on advance ceil(128/v) when its y vector component (x when it has none) is positive and floor(128/-v)+1 when negative, from fine bytes 0x80 and a heading that already matches, advance 1 being the step start tick in that case (R2-ENGINE-1760, Medium for the premises). The static route is rebuilt on a new goal or after 17 repaths, the local path when empty or after 33 walk calls, unless the wait decision of R2-ENGINE-1762 returns 1 or 2, and after a re-plan (R2-ENGINE-1761), with the shipped `map.reg` values of R2-ASSET-383. In RU the local search stores every cell from the unit's next cell to the local goal, none when its trace passes 1000 steps; a step takes the first cell, and the list is cleared at each cell centre; the search then runs again at the next walk call unless the wait decision holds the unit (R2-ENGINE-1827, Medium). At a held next cell a one-cell unit turns and waits for a walking occupant or a standing one about to leave, else it re-plans (R2-ENGINE-1762). In RU, in the bodies read, the Human speed word `+0x8c` that the step speed falls back on has a floor of 6 only when load reaches capacity and no upper bound, and an effect modifier may leave it at 0 or below; when the step takes that word it clamps it to 1..63 (R2-ENGINE-1830, Medium for the step).

A map building caster lists the units within its record radius of its cell, Chebyshev (Medium), 1 to 9 cells, with no range compare against the spell (R2-ENGINE-1560). It starts a cast once per 16 session ticks through a built Unit that casts from state 13 with wind-up 1 and recovery 1 (R2-ENGINE-1561 amended, R2-ENGINE-1562); the built Unit casts once and is deleted when its recovery ends (Medium; R2-ENGINE-1740). It stops when the resolver is called with lethal blow or area damage, including Fire Ball. RU action 26 bypasses that resolver (R2-ENGINE-1563). The Delivery 2 spell rows and Effect Speeds are in R2-ASSET-333.

## Computer-unit gaps

A struck ROM2 unit rewrites six command fields and posts a 0x54-byte record to the session list. The look-around is the one reader of command +0x54 found in the census (Medium), and no reader of a record was found in the chain that destroys the list (Medium) (R2-ENGINE-1491, R2-ENGINE-1492, R2-ENGINE-1262, R2-ENGINE-1451). Guard B reads the hit stamps in session ticks and in blocks of 16 ticks, and Guard A reads none of the hit fields (R2-ENGINE-1493, R2-ENGINE-1494). No body read chooses a point for an area spell: the aim is the victim unit or the victim's cell (R2-ENGINE-1490). Two scorers rank candidates, and of the effect words they read only bit 0x40000 of +0x144; an effect that changes the Mind word, the range or the virtual kind is not excluded (Medium) (R2-ENGINE-1495, R2-ENGINE-1496). The group assignment targets every member of the group with no idle test (R2-ENGINE-1497). A flee without Teleport walks, and an empty route ends in a stop and order 0xc at the unit's cell (R2-ENGINE-1498). A withdraw message sets v = 0, 10 or 30 for the owner object that message word +5 resolves to (that the word names a sender is Medium), and the outer message type, the sender and the control are Unknown (R2-ENGINE-1499, R2-ENGINE-1421). The numbers are in the area hit numbers table of the behavior page.

## Player orders in play

In the RU body, at Medium for play, a player's guard sets the group radius of R2-ENGINE-1621 on one path; whether that path or the unit-level order 0xb governs in play is Unknown (R2-ENGINE-1620, R2-ENGINE-1622). A pick-up order walks to a ring-searched cell; the unit's step in state 2 takes the sack (EN) (R2-ENGINE-1183, R2-ENGINE-1625, R2-ENGINE-1626). Orders 0xc and 0x17 stand until another write in the bodies read (R2-ENGINE-1627). An idle mage casts by the arm table (R2-ENGINE-1628, R2-ENGINE-1629) and the look-around draws a heading (R2-ENGINE-1630). A patrol unit stays and retries at an unreachable point (Medium composition; R2-ENGINE-1624). A Fire Ball is applied once per covered cell of its square (Medium; R2-ENGINE-1537).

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

The matrix holds 70 by 70 bytes. Registration gives a number from 1 to 31 when its search finds one. The join (read in EN `allods2.exe` and RU `a2server.exe`) stores presence at M[0][n] and the +0x2c byte at M[n][0] with n the Player's word +4; a Player left at 0 (+0x2c nonzero and no free number) is not excluded (Medium). The join loops columns 1..69 and does not compare the new Player's number with 70 or 32 (R2-ENGINE-1794, R2-ENGINE-2070, R2-ENGINE-2073). Each join with Session +0x74 set builds its own Player (R2-ENGINE-2072); no map or cfg field is copied to +4 in the bodies read (R2-ENGINE-2074).

For a Human built by `L2.00130`, a hire or a map Human, no direct call reaches the loader or the threshold setter: the Unit constructor's default name has length 0 and the setter would read the Unit slot +0x30; command +0x40, +0x44 and +0x4c are 0 after creation, with a book or a bow (R2-ENGINE-1795, amending R2-ENGINE-1606, R2-ENGINE-506, R2-ENGINE-1001, R2-ENGINE-1002 and R2-ENGINE-777; Medium). For the EN twins of the length helper and the matcher, the loader call is gated by a name length above 0 and the compare is exact and case-sensitive (R2-ENGINE-2790, amending R2-ENGINE-754 and R2-ENGINE-777; High for the EN bodies, Medium for the RU twins). The string compare that the matcher calls, L2.02024, is an exact byte compare and case-sensitive (R2-ENGINE-2805). The client tick that runs the effect updates runs once per tick message; the nominal interval is 125, 100, 83, 71, 62, 50, 41, 35 and 31 ms for Speed 0 to 8 (R2-ENGINE-2802; Medium for the link of message 0x401 to the tick arm). The EN cast routine `L2.03854` returns without a packet when the caster's dword +0x3c is zero, for a spell whose table column 5 is not 2; it then calls the point sender `L2.02154`, which writes 0x86 when the caster's word +0xe is nonzero and 0x8b otherwise. The point apply `L2.01692`, a later routine, takes the identifier switch when the spell's bytes +0xe plus +0xf sum to at most 0 (R2-ENGINE-2807, amending R2-ENGINE-705; the values of the first two tests for a hero are Medium or Unknown there, and the sum is Medium 0 for Teleport). In the first-send path of the EN client point sender `L2.03979` and in the click arm `L2.06615` no call takes the cell, so the client does not refuse a blocked cell there (R2-ENGINE-2809, Medium for the whole path; the second call site `L2.13644` and the callees `L2.06614`, `L2.04307`, `L2.02988` are unread). The refusal read is the cell test at the apply (R2-ENGINE-705, R2-ENGINE-706). The caster's +0x98, which the release copies into the images, is 0 (Medium, R2-ENGINE-2808, amending R2-ENGINE-703). The EN unit init stores an empty string as the unit's own name (+0x80) and no store of a name was found in the loader's first 256 instructions, so a unit has no own name unless another store writes it (Medium); the hero's store is unread (R2-ENGINE-2810). Second-game reads that adjoin this page: the RU speed routine stores `0x3e8 / divisor` at app `+0x430` (R2-ENGINE-2802, amending R2-ENGINE-1129); the EN effect constructor `L2.03141` stores no frame, counter, type or lifetime field (R2-ENGINE-2799); EN `L2.00060` lies in `L2.13446`, a routine of tests of `+0x5c4`, `+0x4e4` and `+0x260`, and is not the twin of the RU state sender (R2-ENGINE-2800); the main-menu release posts a message only when its state bit of byte `+0xf8` is clear (R2-ENGINE-2801), and the Load lock behind that bit tests `game*.sav` in the process current directory (R2-ENGINE-2791); the option globals `L2.02187` and `L2.02191` have no direct store beyond the one at `L2.13434` (R2-ENGINE-2798). The session close `L2.02060` opens the Hall of Fame file with mode argument 0x1001 and writes the record table of `app+0x598` through `L2.02062` (R2-ENGINE-2793, Medium).

## Cell planes in the route search

The route search (RU `L2.05174`, EN `L2.05175`) floods its word grid at +0x30000 + 2 × key from the unit's cell. With flag 1 (walk and approach) it tests plane +0x10000, with flag 0 (repath) plane +0x20000, and it skips a neighbour whose plane byte AND the unit's mask byte is nonzero; for unit kind 1 a step costs the terrain byte straight and one and a half times it diagonal, for other kinds 2 and 3 (R2-ENGINE-1804; the flag roles are Medium, R2-ENGINE-871). In the size-1 arm the loop tests the goal word, the frontier and the half-pass limit once per pair of one list-A and one list-B half-pass (R2-ENGINE-1876). The grid helpers are read: `L2.05185`(x, y) and `L2.05180`(key) address the same grid word for one `this`, `L2.05230` the terrain byte and `L2.02402` returns unit virtual +0x20 (R2-ENGINE-1804, amending R2-ENGINE-871, R2-ENGINE-878 and R2-ENGINE-879). With the plane values the terrain build stores (R2-ENGINE-1340), for flag 1 and a unit of size 1, value 1 closes kind 1, value 5 kinds 1 and 2, and the border ring's 0x1f all three kinds; in the route-search workers and helpers read, a terrain byte of 255 enters only kind 1's step sum and no test closes a cell on it (R2-ENGINE-1805, Medium; the outcome in play is Unknown). For a larger unit the footprint loop is RU `L2.08532` (EN `L2.08533`), which calls the AND of two bytes RU `L2.03520` (EN `L2.02720`) (R2-ENGINE-1804, narrowing the footprint tester naming of R2-ENGINE-1667). The EN location routine `L2.07308` keeps `(y << 8) + x`, which has the form of the plane key (R2-ENGINE-1802; EN body read, Medium that the word is the plane key, RU body unread).

The RU reads of the route search loop, the group target scan, the defender list, the hostile filter and the Teleport admission, and the older cards they amend, are cited here: R2-ENGINE-502, R2-ENGINE-1111, R2-ENGINE-1112, R2-ENGINE-1185, R2-ENGINE-1188, R2-ENGINE-1418, R2-ENGINE-1440, R2-ENGINE-1804, R2-ENGINE-1876.

## Drain Life without health and area-defence order

| Input/state | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| Drain Life with computed v of 0 or below | The arm exits before the hit hook, the relation call and the killer store; no hostility change from the arm and no attacker cell on the victim. | R2-ENGINE-1892 High EN arm, Medium RU and callers | Relation helper effect for F = 0; a run of the original |
| Script action 6 selector 1 or 18 with radius p1 | Members get order 0xb at their own cell; the group record takes centre = group cell and radius raised to p1 when p1 is nonzero (selector 1: else session byte +0xa8b8; selector 18: else 0x14 when +0x2d is below +0xa8b8); no member flag in the bodies read. | R2-ENGINE-1893 High EN, Medium RU and unread helpers | Flags set inside unread helpers |
| Member stores of action 6 selectors 1 and 18 | Group reset, then per member the reset: command +0x50 = 0, command +0x14 = range byte, command +0x60 = 0, movement +0x7c = 0, unit +0x54 = 0; then order 0xb, command word +0 = own cell, command +8 = 0. EN and RU bodies equal after masking of addresses and ebp/esp frame displacements. | R2-ENGINE-2191 High stores and alignment, Medium completeness; narrows the +0x14 = 0 wording of R2-ENGINE-1995 | L2.02410 under the re-centre call is unread |
| Group programme 17 point | One point and a tick counter for the group; the point moves 20 cells in a drawn step (8 directions if the divisor is 0x8000; unread) inside the map bounds when every member is within 9 cells or the counter exceeds 50; in the two bodies read sight only diverts to attack, and stores by the unread callees L2.02473, L2.02424, L2.01530, L2.01733 and L2.02467 are not excluded (Medium); the handler gives every member the shared point, member waypoints from other sources are not excluded (Medium); of the group programme bodies read in committed listings (5, 17 and those of R2-ENGINE-1983, 1985, 1991) it is the only one with a point and a counter, programmes 0, 4, 18, 19 not compared (Medium); action 6 p0 = 17 sets it (R2-ENGINE-1726), other setters are not excluded; no campaign node in EN or RU, EN loose maps none; narrows R2-ENGINE-1895. | R2-ENGINE-2192 |
| Smallest charge and first blow | Table minimum 1 (Units Sheep, MercenaryDruid90; the two world.res files are byte-identical; Units 180 rows with a value, 61 nameless rows with none, none -1; Weapons 21 with a value, 6 hold -1); +0x6c is decremented before the zero test, so c = 1 strikes on step s + 1; for a member whose route reaches the planner's prepared 5 store and whose unit is not mid-action a group pass stores prepared 5 before step s in one tick, otherwise step s is later (Medium); narrows R2-ENGINE-1763. | R2-ENGINE-2193 |
| Evacuation waypoints | Session init is the only instruction with displacement +0xbdee..+0xbdf3 that stores, in the linear-sweep census of EN, RU and the RU server (a block copy is not excluded): stage 1..3 waypoints x 75, 85, 95, y 65; the 0x18 and 0x19 setters and walker L2.08845 have no call or dword reference; narrows R2-ENGINE-1896. | R2-ENGINE-2194 |

The flee Teleport admission tests book and mana only (R2-ENGINE-1880).

The group programme byte stores are 17 byte sites per image with no immediate from 6 to 16 (High as a count, Medium as a complete cover; copies and loads of a group record are not covered; R2-ENGINE-1894); no body with the shape of a Druid patrol stage was found among the stores, the dispatch and six order handlers read (Medium; R2-ENGINE-1895); EN L2.08843 and L2.08844 are the only coordinate walkers the order dispatcher reaches, and EN L2.08845, with thresholds on x and a destination, has no reference in either image (High for the bodies, Medium for meaning, reachability Unknown; R2-ENGINE-1896); the position getter census is Medium and covers direct calls only (R2-ENGINE-1897); in EN a Darkness caster can be a hook target when it is the occupant picked (Medium; R2-ENGINE-1898).

Order machine readings that cite claims of this page: R2-ENGINE-1923, R2-ENGINE-1924, R2-ENGINE-1926, R2-ENGINE-1927, R2-ENGINE-1928, R2-ENGINE-541. They give the stores of the unit-order selector arms and prepared handlers, the callers of the order setters, one script case that sets order 0xb, and the L key order body; each holds at the grade the claim names.

Further order machine readings: R2-ENGINE-1929, R2-ENGINE-1930 and R2-ENGINE-1931 read the step cell of the Defend order and its executor handler, the EN order panel construction and enabled-button mask, and the walk start L2.02867; they refine R2-ENGINE-1184, R2-ENGINE-1191, R2-ENGINE-1623 and R2-ENGINE-1626 at the grades the claims name.


Order machine readings that amend or reproduce claims of this page: R2-ENGINE-1123, R2-ENGINE-1624, R2-ENGINE-1896, R2-ENGINE-1925, R2-ENGINE-883. They read the setter callers, the script table cells, the walk start and the L key order, and narrow the amended claims at the grades their Amended lines name.

A walk whose substitute is the unit's own cell ends with an empty route list (Medium; the RU push raises the list count by 1, R2-ENGINE-2024): the route builders push the end cell and pop the head, and the Russian-edition walk then stores the movement destination word as its own cell and sets the two movement flags +0x98 and +0x90 in the same call (R2-ENGINE-1960, R2-ENGINE-1961, R2-ENGINE-1962; this closes the open clause of R2-ENGINE-871 and R2-ENGINE-879).

The Russian-edition stand-in choosers are read to their returns: the substitute search around an unreachable goal probes square rings from 1 up to one below the limit and takes the strictly lowest grid word, returning 0 when every probed word is 0xffff (R2-ENGINE-1963), and the target stand-in takes the same rule over up to eight expanding rectangle rings around the target and returns 256 times the row plus the column or 0 (Medium for the rectangle bounds and the side order: four jump tables are unread; R2-ENGINE-1964).

The Russian-edition repath keeps a local byte that records the goal it aimed at (1 the static route's destination word, block +0x76; 2 the head word, the next cell of the static route; 3 the (dword +0x58594 + 1)th word from the list head, the fourth at the shipped value 3; Medium for the position of the third), and only the first case with an empty local list stores +0x98 = 1 (R2-ENGINE-1965). In the Russian edition the step start and the mid-step routine store in a fixed order (R2-ENGINE-1966); the test that both fine position bytes equal 0x80 is High, and that a step ends by it on every step is Medium (the advance's last store is unread; R2-ENGINE-1967); a zero-vector step is then read as standing after its first advance (Medium; this amends R2-ENGINE-1760 and R2-ENGINE-1470). In the Russian edition the cell test reads plane one for a nonzero flag and plane two for flag 0 over the unit's square and ANDs each byte with block byte +5 (R2-ENGINE-1968, which closes the unread RU body of R2-ENGINE-1762); the next cell is the list head word only when it is one cell away (R2-ENGINE-1969). An occupied goal cell is answered at Medium (R2-ENGINE-1970).

Cross-reference (R2-ENGINE-2172, R2-ENGINE-2173, R2-ENGINE-2174, R2-ENGINE-2175, R2-ENGINE-2176, R2-ENGINE-2177, R2-ENGINE-2178): the size-1 route search sums each orthogonal step as word plus terrain byte or word plus 2 and keeps a cell only on a strictly lower sum (R2-ENGINE-2172); it stops at the loop top when the goal word is set, list A is empty or the layer limit is reached, and larger units use 3x3 workers (R2-ENGINE-2173); both amend R2-ENGINE-1876. R2-ENGINE-2173 also amends R2-ENGINE-1787 (its plane-two variant starts at L2.08560; L2.08517 is the flag-1 arm for a size other than 1) and R2-ENGINE-1970 (the flag-0 arms are read; its flag-0 workers stay unread). A guard seeks hostiles within its block byte +8 of the post and walks back when the distance is at least unit byte +0xa5 (R2-ENGINE-2175, amending R2-ENGINE-1620 and R2-ENGINE-1994). Of the 7 direct calls of the Guard A and B group setters in each edition, 5 push radius 0 and 2 push record byte +0xc (R2-ENGINE-2174, amending R2-ENGINE-1252). Group target list +0xa68 holds the sight-marked units appended in world unit list order unless the fallback list +0xa88 fills it, and both assignments keep the first strictly least score (R2-ENGINE-2176, amending R2-ENGINE-1877). The cast router has the same switch cells in both editions and its arm for id 0x17 returns 0 (R2-ENGINE-2177, amending R2-ENGINE-2028). In the RU back-off body sight byte +0xa5 is not compared, and no cmp names it in either edition; the back-off spell casts Teleport at the caster's cell moved r = byte(+0xa5 - 1) cells away from the mean point of a nonempty radius-2 list, clamped (R2-ENGINE-2178, amending R2-ENGINE-1880, R2-ENGINE-1418, R2-ENGINE-1788 and R2-ENGINE-506).

## Strike reach, invisibility on attack, script defence, first-fall halving and hero corpse

The unit strike measures a target that stands between two cells at its fine coordinate: 256 x the cell byte plus the fine byte of the target's position object, which the step advance stores through the position setter at every advance. The blow goes on when the range byte is at least the distance (`jge`), so only a distance strictly above the range refuses it; for two units whose size bytes sum to 2, a range r of 1 or more admits an axis difference of the fine coordinates up to 256r + 191 (R2-ENGINE-2210, amending R2-ENGINE-1137 and R2-ENGINE-1605).

An invisible unit loses its Invisibility once its attack begins. The strike check runs in the actor step in which the executor starts the strike. For prepared order 5 that is after the range test admits the target; prepared order 2 has no range test. It sets the duration of the attacker's own Invisibility effect to 1, and the effect timer then ends the effect and clears mask bit 0x1000 at the start of the unit's next actor step. That is before the blow, so, on the order composed from the step table (Medium), the blow and its reach test find the attacker's id-12 Invisibility effect already ended, and the Invisibility is lost even when the blow is later refused. A set bit 0x1000 without an id-12 effect in the list is not shown to clear. The strike check never compares the distance, and it leaves the target's effects alone. A cast at another unit ends the caster's Invisibility in the same way; a cast at the caster itself keeps it. The RU server holds the same branch in two routines its actor step calls (R2-ENGINE-2211, amending R2-ENGINE-1763 and R2-ENGINE-454).

A script that stores a unit's defence or absorption (action 34) writes the low 16 bits of its parameter. The physical hit resolver reads both words as signed values and does not clamp them. A blow hits when attack + r (r from -100 to 100) is above the defence; otherwise it hits only for an attacker with flag 0x10 or for r of at least 90. So a negative defence turns every blow with attack - 100 above it into a hit. Absorption is subtracted only from a part above 0, and only when there is an attacker without flag 0x10; the part is then floored at 0 before the percentage cut. A negative absorption therefore adds its magnitude to each such part. In the census of the installed EN and RU scenario maps (operation-34 nodes with an immediate first parameter), the one action-34 node stores health and no node stores either word; scripts in saves and maps not installed are not covered (R2-ENGINE-2212, amending R2-ENGINE-478 and R2-ENGINE-1749).

When a unit first falls to health 0 or below, its actor step halves the signed defence word once. The result is rounded toward zero: -5 becomes -2, -3 becomes -1, -1 becomes 0, and 5 becomes 2. Byte `+0x13c` gates this halving, and the revival is the one reset of it read to run on a live unit; other zero stores of the byte are not classified, so the halving not recurring while the unit stays down holds for the gate as read. A heal that lifts health from 0 or below to above 0 runs the revival routine. That routine clears the byte and doubles the defence word as a 16-bit shift, so the next fall halves the word again. One fall and one revival return an even defence and move an odd one 1 toward zero: 5 to 2 to 4, -5 to -2 to -4. That is a creature's case. A person's derive rebuilds the word in full (R2-ENGINE-7100). The revival and a change of the weapon call it. Armour or a shield calls it only through a changed load / capacity or an effect of the piece; else the live word moves by the piece (R2-ENGINE-6324) (R2-ENGINE-2213, amending R2-ENGINE-1943; its sentence on a change of worn things is partially retracted).

The main character falls when its health reaches 0 or below. It then counts down a fall counter of actor steps, and it dies only when the counter is at 0 and its health is -10 or below. In EN and RU the death routine sets the main character's health to -50, whatever the blow, before the routine's corpse-ageing call; the RU server stores -50 before its ageing call in address order (Medium). That call makes the corpse kind 4 at once. Each world pass after that runs the ageing again, and the corpse loses 1 health on every pass whose session counter is even. A main-character body whose class word is 0x21..0x24 (Medium) loses health only while it is -60 or above, so it settles at -61, 19 to 22 world passes after the death, if no other caller ages the corpse (Medium). The RU client and the RU server also raise any lower health to -61. The corpse keeps kind 4 and is never released by ageing (R2-ENGINE-2214, amending R2-ENGINE-1825).

The fill stores the damage base as trunc(f x min) and the spread as trunc(f x max - base), with f = P/30 + 1; the Poison Cloud arm stores its health change as trunc(-2 x (P/45 + 1)), which is -(2 + floor(2P/45)) for the template -2, Medium. Each of these stored values passes through one truncation toward zero, and a hit then rounds again through the resolver's resistance cut (R2-ENGINE-2230, High / Medium; RU). Fire Ball clears a Poison Cloud from its blast cells only when its damage spread byte is above 0; at spread 0 it still hits the occupants and the cloud stays (R2-ENGINE-2231, High / Medium; RU).

Drain Life and Stone Curse read the target's Astral word `+0xcc` and Earth word `+0xca` as signed numbers and scale by (100 - word)/100 with a signed divide that truncates toward zero; neither arm bounds the word. A negative word therefore raises the Drain Life drain above its roll before the health + 10 cap, and raises the ceiling of the Stone Curse duration draw (draw per R2-ENGINE-025, Medium) above trunc(240 x P x m / 100). The Human recompute clamps these words to 0 or above after its fold (R2-ENGINE-029); whether another writer or class leaves one negative is not read (Medium) (R2-ENGINE-2232, High / Medium; EN and RU).

Fire Arrow, Ice Missile and Diamond Dust deliver their damage through the single-target spell object, whose step calls the damage object only when the target's owner pointer `+0x14` is nonzero. A living unit with no owner therefore takes no damage from these spells; the damage object has no target-owner branch that changes the amount, in either root, and the RU resolver's owner tests change none; the EN resolver stays Medium (R2-ENGINE-753). Fire Arrow reaches this step through the projectile of R2-ENGINE-452 (the vtable slot holding RU `L2.08110` was not read), and Ice Missile and Diamond Dust ride on R2-ENGINE-452 (R2-ENGINE-2233, High / Medium; RU, and EN for the step and the damage object).

A protection spell adds its magnitude to a protection word, `+0x102` to `+0x10c` (fire `+0x104` through astral `+0x10c`), on any unit, with no class test. The Human recompute, which the Human class and the class of the vtable `L2.06391` run as slot `+0x58`, rebuilds each resistance word from Spirit/2, adds the protection word to it through the modifier fold and then clamps it to 0..min(Spirit/2 + 70, 100). The Unit class (non-humanoid monsters, Medium) runs a slot `+0x58` that writes neither, so on the paths read its resistance words do not change (Medium: the readers of +0x102 to +0x10c were not censused; R2-ENGINE-2234, High / Medium; RU, EN for the fold and the add).

Heal tests only the caster's hostility bit toward the target's Player, health above -10 and the health restoration word `+0x98` nonzero; it does not test the target's class or whether it is wounded. A unit whose `+0x98` is 0 is not healed at all: the arm leaves before the roll. Otherwise the amount is base + U[1, spread], cut to maximum minus current health (R2-ENGINE-2235, High / Medium; EN and RU).

Prismatic Spray, from a book or an item, applies every victim at the cast step (step mapping Medium, R2-ENGINE-1262; scroll Medium, R2-ENGINE-1569): the cast routine calls the per-victim apply on the target and then each secondary victim before it returns, and the apply that other spells get when the wind-up `+0x134` has run is skipped for spell 11 by the target apply head (state 13); a point cast enters state 14 and calls the per-victim apply directly, and whether an order for spell 11 can enter state 14 is not read (R2-ENGINE-2236, High / Medium; EN equals RU; amends R2-ENGINE-1262 and R2-ENGINE-027). The step at which each victim's health changes is Unknown.

An item's Prismatic Spray count comes from the first modifier with tag 0x29 on the item: n = trunc(w / 20) + 2 for its signed word w, capped at 7 with no lower bound (w -59..-40 gives 0); an item without that modifier leaves n unset (R2-ENGINE-2237, High / Medium; EN equals RU).

In `allods2.exe` (EN and RU) a linear sweep finds 38 `fldcw` sites per image; no `fldcw` with a memory operand lies below the chop helper (`L2.01309` RU, `L2.02708` EN) in the executable sections of the two images, and the chop helper sets only the rounding bits to chop and restores the saved word. The image holds control-word loaders (RU `L2.10728`, `L2.10732`) whose bodies, callers' roles and time relative to the fill are unread, and `fninit`, `fldenv`, `frstor` and imported control-word functions were not searched. The precision control at the spell fill is not determined: the image's own control-word loaders were not read, and it stays Unknown (R2-ENGINE-2238, High / Medium; amends R2-ENGINE-2230).

## Book and item casts, potions, school experience and kill value

A cast subtracts mana only when the caster's byte +0x4c has bit 4 set and the cast uses no item (+0x68 is 0); it then subtracts the spell's cost word +0xc from mana +0x9a. In the cast routine of the EN client, the RU client and the RU server, a caster whose byte +0x4c lacks bit 4 has no cost compared or subtracted; a caster with bit 4 and no item pays the word +0xc. That no other path charges mana for a cast is Medium: only word stores to +0x9a were censused (R2-ENGINE-2255, amending R2-ENGINE-544 and R2-ENGINE-018).

In RU, the school experience of a cast takes its cost from parameter 1 of the row the spell ID selects in the table at L2.08633, and the slot body reads no spell word +0xc. That this table is the Spells table and parameter 1 the Mana Cost column is Medium (R2-ENGINE-2256).

In RU, the bodies read of a Stone Curse cast from a staff (cast routine, point apply, Stone Curse arm, common suffix) call no award slot: the point apply's +0x70 call needs caster +0x68 = 0. The callees listed in the card are unread, and the census attributes calls to the nearest prologue, so the whole path is Medium (R2-ENGINE-2257, amending R2-ENGINE-487).

In RU, a kill pays the killer trunc(0.5 x V), where V is the victim's stored value +0x1c. For a human, Human slot +0x5c stores V = trunc(0.01 x the sum of the five school experiences). Template load, the item routines and item use call that slot; the award, a skill raise and recompute do not in the RU bodies read (Medium for completeness). Experience gained since the last call therefore does not count in V in those bodies (R2-ENGINE-2258, amending R2-ENGINE-480).

In RU, the item cast takes one unit of the bag item at the message's bag position. The arm that takes the bag item reads no item class; whether the client sends the message for an item without a castSpell first effect is unread. It casts only when the item's first Effect has tag 0x29 (castSpell). An empty Effect list or another first tag ends the arm after the take; no code in the arm puts the item back (Medium that it is lost). On the cell path, a spell whose row parameter 4 is not 2 returns the item to the bag (R2-ENGINE-2259, amending R2-ENGINE-405).

Item use reads no charge count. A potion Effect with flags 0 becomes singleuse (8). An Effect with neither bit 1 nor bit 2 in its flags, such as singleuse or charges alone, fails the entry test of attach and starts directly, once. A health Effect raises health up to the maximum, and a mana Effect raises mana up to the maximum. A drinker at health 0 or below gets the item back unchanged. No installed MagicItems or Spells row uses the charges keyword (R2-ENGINE-2260, amending R2-ENGINE-1831).

Such an Effect starts without a record, so a repeat does not renew it. Its stat delta adds again: attribute words cap at 100, and modifier bytes add unless the singleuse flag is set. No maximum is taken and the Effect is never linked, so no timer ends it; whether recompute (slot +0x58, unread) drops the added value is Medium, and no installed row reaches the case. The same-ID renewal applies only to Effects that pass the entry test (R2-ENGINE-2261, amending R2-ENGINE-1164).

Potion Medium Mana holds mana=+30 and Potion Big Mana holds mana=+100; Potion Big Healing holds health=+100. A living fighter with a mana maximum gains up to the potion's amount, capped at the maximum. Neither item use nor the mana arm tests the caster's class; the Human slot +0x40 gate of R2-ENGINE-1831 tests the mage bit only for Armor, Shield and Weapon items, and that a potion passes it is Medium (R2-ENGINE-2262, amending R2-ENGINE-1695).

Group join at map load (R2-ENGINE-2280): the EN actor builder puts each placed unit in the group of its own owner whose number equals type-6 field 0x2c, else in a new group appended to that owner's list; a number used by two owners makes two groups, and a literal script group reference reaches the last visited of them (R2-ENGINE-085).

Definition row at map load (R2-ENGINE-2281): a placed unit takes statistics, attack, protections, resistances and spells (person arm: skills and equipped items) from its definition row; in the Units arm the difficulty block then scales health, toHit and defence; the type-6 record replaces only the health pair 0x24, 0x26 (Medium).

Unit record bits at map load (R2-ENGINE-2282): the EN and RU actor builders and row loops test type-6 field 0x0c only for bit 0x10 and field 0x10 only for bits 1, 2, 4 and 8; fields 0x0a and 0x20 are not read from the row there, and the server is unread.

New units at map load (R2-ENGINE-2283): the EN actor builder makes no test of a type-6 record's id against other map records; it skips a unit for a missing owner, the Session +0x174 / owner +0x2c gate, a built word +0x0e of 0, a failed placement or a null list entry at L2.10847 (not classified), and the builder returns at once when [L2.01839] is 0 (R2-ENGINE-1325).

Accepted operation IDs (R2-ENGINE-2284): the dispatch takes check IDs 1..27 and action IDs 1..39, each with its own case. Beyond the occurring IDs, the bodies of checks 2, 3, 11, 12, 13, 20, 22, 27 and actions 1, 7, 9, 11, 14, 15, 26, 27, 31 are read (R2-ENGINE-1450); no claim reads action 37's body (Unknown).

Check 1 and building word +0x42 (R2-ENGINE-2285): check 1 returns its group's count, which holds living and unconscious members (EN High, RU Medium; R2-ENGINE-1696). Building word +0x42 has several readers and writers that no claim ties to one kind: kinds 15 and 16 count potion charges, kinds 76 and 77 toggle it, a damage not below it removes the building's casters, check 20 counts it above 0, and action 26 stores a u16 there for the object at IR+0x70 (R2-ENGINE-1450; whether that object is a Building is not stated); it is 0 after load when type-4 word 0x0c is 0.

Drop places and the map mode word (R2-ENGINE-2286): party placement reads Session +0xc0, whose writer no claim finds, so no map record is shown to hold drop places; map header dword 0x84 above 1 sets Session +0x74, the one-map mode, and dword 0x88 is the join bound (Medium).

Map checks (R2-ENGINE-2287, EN): in the EN bodies read, none of seven editor conditions refuses the load (Medium; kind 0x21 only for the building overlap; the drop place Unknown). For a kind-0x21 building over a held cell the setter returns 0 at the first held cell, the init does not test the result and the building is kept with the cells registered before it (High); for other kinds the path through the init is Unknown. No read body refuses the map for a repeated sack item (Medium), a missing script object (Medium) or a missing dialogue key; no message record type exists (Medium). The EN map-name copy to Session +0x1c8 takes its length from lstrlenA over the source, so it does not stop at the 64-byte field end; the destination routine L2.06092 is unread (Medium).

Text fields (R2-ENGINE-2288): the player name is 32 bytes, a node name and each of ten node texts 64 bytes, a trigger prefix 128 bytes, the map name 64 and the description 512; the 48-byte unit record has no text field. The loader reads them raw at their widths and converts no code page; in EN the map name is copied as a zero-terminated string (Medium), so 63 bytes and a zero fit. The code page is Unknown (Medium for the 866 reading of R2-ENGINE-3535). The Player builder copies the player name to Player +0x18 with no conversion; RU maps a byte above 0x7f onto the glyph range of a code page 866 letter, EN onto glyph b - 0x20 (the 866 reading is Medium; glyph shapes Unknown); neither editor imports `CharToOemA`, `OemToCharA` or their buffer forms from USER32 (a scan of ten named imports in USER32 and KERNEL32; 24 conversion references, `GetOEMCP` and the wide-character calls, unread) (R2-ENGINE-3535). No such field of the installed maps holds a byte above 0x7f (R2-ASSET-471).

Player words and owner order (R2-ENGINE-3530, R2-ENGINE-3534): the type-4 owner word (file +0x0e) and the unit owner word (file 0x18) hold a type-5 ordinal and are the only words passed to the owner lookup by key from its two direct callers; the lookup by name is called with `Self` or run-time strings of unread origin (Medium that no other record word names a player; type-10 stage, compile and indirect calls unread); type-5 +0x00 is the player number and the relation words of the k-th type-5 record fill the row of the Player with registration word k. The map build appends one owner per type-5 record in file order, record 1 reusing the only owner when Session +0x74 is 0, and a LOAD restores the saved order; so a group number of R2-ENGINE-2502 used by two records acts on the later record's group.

Party at a one-map start (R2-ENGINE-2289): in EN the party is the joining hero's and is placed from the Session +0xc0 drop list or the random fallback; a Player with no hero gets none. No map field declares a party; the map's units stay their owner's actors (Medium).

Type-3 values and the bridge (R2-ENGINE-2291): the terrain build and the server act on a nonzero byte only; the client draws the registry row that the value names (R2-ENGINE-5587). A kind-0x21 type-4 element is a building of a by b cells from the low bytes of its two extra dwords, drawn in nine pieces per cell in EN.

The least map (R2-ENGINE-2292): before its record loop the loader sets W = H = 16; the loader sets status 5 without a type 1 and status 6 without a type 2; with no type-0 record the map name and description are empty and the two dwords after the name field are 1; a null +0x3c gets a default 0x4c-byte object. The map build accepts on the type-2 pointer alone; what follows a map without type 1 is Unknown. A start of such a map in play is Unknown.

Cross-reference (R2-ENGINE-2310, R2-ENGINE-2311, R2-ENGINE-2313, R2-ENGINE-2314, R2-ENGINE-2315, R2-ENGINE-2316, R2-ENGINE-2317, R2-ENGINE-2318): in the second game, a unit held by the effect mask bit 0x40000 stays in a group move in the bodies read, for message byte +4 of 1 or more; with offsets on it has its own formation destination and a share in the centre and the least speed, with offsets off it goes to the clicked cell (R2-ENGINE-2310); a formation destination is cut to its low byte, then clamped (R2-ENGINE-2311); a message with byte +4 = 3 (meaning unset) whose target id is in neither list ends after the regrouping and the release, with no order setter in the head and the release read (R2-ENGINE-2313; the item return is Medium and the client selection Unknown); a failing first id drops the whole group order, a failing later id is skipped (R2-ENGINE-2314); the route notice thresholds are more than 1 cell, or more than 2 with a goal entry +0xc object (R2-ENGINE-2315); the EN client arm of notice code 1 is gated by dword L2.01083, which `-trace` sets (R2-ENGINE-2316; Medium for the player, the RU arm Unknown); the step start stores the footprint reference on the next cell's square, not the occupant entry, before the heading comparison (R2-ENGINE-2317); the wait decision reads one field, dword +4 of the scratch object (Medium: the cell entry's +4), so a kind-3 occupant is not found (Medium; R2-ENGINE-2318). Grades as on the cards; Medium for play.

## Goods, inns and transfers

A map scroll's price is MagicItems column 0 of its row: the base item price slot reads the effect list only for type 5 (a book, Spells parameter 21 of the first effect, 0 with no effect). A type-9 element's spell power does not enter. High for the slot in EN and RU, Medium for every scroll in play (R2-ENGINE-2335, amending R2-ENGINE-267 and R2-ENGINE-941).

An enchanted weapon, from a map or a shop, costs its base product plus each castSpell (0x29) effect's own price, plus one surcharge on the sum S of the other effects' sizes; then a signed compare holds the total at 19999999. The spell price takes the type-9 power without the shop's level bound (R2-ENGINE-265); the word is 16 bits, signed. A tag-1 effect returns its own dword at once, with no cap. High for the slot, Medium for prices in play (R2-ENGINE-2336, amending R2-ENGINE-267).

Enchanted armour, of a town or of a map, is priced by one slot. The first tag-1 effect in list order ends the walk and its dword is the price, uncapped. A negative S adds the negative surcharge trunc((1.5^(S/70) + 1) x S x 50), and no lower-bound compare stands in the slot. High for the walk and the signed arithmetic, Medium for exact prices (R2-ENGINE-2337, amending R2-ENGINE-267 and R2-ENGINE-1824).

A pack move from entry s to entry d unlinks the entry and inserts it before entry d of the shortened list: it ends at d, and the entries between s and d shift one place. An index at or above the shortened count appends, a negative one inserts first. A stackable item joins the first stackable entry of equal ID, so a part of a stack returns to its entry. High for the bodies, Medium for the order seen in play (R2-ENGINE-2338, amending R2-ENGINE-402).

A sale skips a pending item of price 0: no credit, no unlink, owner kept, so it stays in the pending list. Undo returns it to the customer's pack; the EN leave message runs undo and then leave. A leave without undo (shop tick, transition) has an Unknown result for it. High for sale and undo, Medium for the shown table (R2-ENGINE-2339, amending R2-ENGINE-266, which is partially retracted for two other clauses).

In EN, an item taken from a shelf by a base-item or armour clone keeps tag byte +0x4d = the shelf number 1 to 4 that insert and fill stored. Undo places an item with a tag on shelf tag - 1 (0-based) before any type rule, so a cancel returns it to the shelf it came from. High in EN, and for undo and placement in RU; Medium for the weapon and shield copy constructors, the RU constructor, fill and pending insert, and a restored stock, all unread (R2-ENGINE-2340, amending R2-ENGINE-333 and R2-ENGINE-375).

After the entry exits of R2-ENGINE-536 (finished quest, open quest of this player and Inn, an existing offer list), a ROM2 map Inn adds an item-delivery offer when the quest helper holds more than one Inn and the Inn's 11a word +0xd4 is nonzero; the offer holds that word as item (Medium: the ID reading) and another Inn's ID. A message delivery needs another Inn that the building list holds. No test of owner, distance or item stands in the helper, block 10 or the item arm read. Taking an item delivery builds an item of kind 0xe with the word and puts it in the hero's pack. High for the gates, Medium for the message kind and the ID reading (R2-ENGINE-2341, amending R2-ENGINE-536 and R2-ASSET-132). RU periodic item and timed-arrival handlers are identified (R2-ENGINE-2365, R2-ENGINE-2367). Other completion paths, observed play and matching EN/server transitions remain Unknown.

An Inn's gold reward is trunc(R / 250) x 250, R being the finished quest's reward dword held to 250..16383000. The whole amount is paid at once when the reward is chosen. High for the arithmetic, Medium for the shown number (R2-ENGINE-2342, amending R2-ENGINE-536 and R2-ENGINE-1912). The clamp and payment apply if construction proceeds. A first matching entry with zero reward reaches the same owner-byte gate as no entry (R2-ENGINE-2369).

An Inn's skill training spreads A = 250 x trunc(R / 250) over skills 1 to 5 in order with a carry c: the main skill and skill 5 do c += trunc(A / 5), each other sets c = (c >> 3) + trunc(A / 40). Experience is held at T(100); the excess passes to the next skill and what remains after skill 5 is lost. The level is written only for a skill left below T(100). High for the arithmetic, Medium for the meaning in play (R2-ENGINE-2343, amending R2-ENGINE-489 and R2-ENGINE-536).

Script action 28 moves every item of U's pack to V's when V's pack holds fewer than 1024 entries; the count is tested once. At 1024 or more V's pack is unchanged, U gets a new empty pack, and U's items stay in an old pack that no field read holds (lost in play: Medium). High for the bodies (R2-ENGINE-2344, amending R2-ENGINE-1748 and R2-ENGINE-1828).

In EN, goods of a map sack with a unit owner go to the unit of the highest type-6 index placed with that identity: the builder registers the rows in index order, the stage fills its unit table in unit-list order and a later unit replaces an earlier one of equal key (the RU builder order is Medium). The earlier unit gets none of that stock. High for the table, Medium for the RU builder order, the file's row order and units registered by other callers (R2-ENGINE-2345, amending R2-ENGINE-1326 and R2-ENGINE-1818). The second registration site, `L2.05677`, is the Outpost respawn, which re-registers its members after the map load.

The EN armour copy constructor `L2.08833` is read; no copied byte was found to be a durability (Medium; R2-ENGINE-2340, amending R2-ENGINE-1867; R2-ENGINE-5770).

RU calls extract once per successful lookup. Event 7 uses the last player whose bag lookup succeeded, even when extraction returns zero (R2-ENGINE-2365, R2-ENGINE-2341).

On the RU offer-list or global helper receiver, entries selected by +8 (all for zero) reach the key call and deleting slot. Keyed-map removal is Medium. A separate RU request can fail an active entry for this player and giving inn. Its initiating action is Unknown (R2-ENGINE-2366, R2-ENGINE-521).

RU event 6 checks the unit, destination and state before comparing the unsigned clock with the wrapped threshold. Equality queues failure. Applying the queued outcome requires state zero (R2-ENGINE-2367, R2-ENGINE-2341).

The periodic RU position test uses the escort unit. A conditional RU kill tail queues event 4 with the victim key and can fail a matching active escort. The RU call at L2.06291 is in the escort owner-change routine (R2-ENGINE-2368, R2-ENGINE-1124).

RU requires a visitor-ID hit, then uses the requesting unit's owner and pack. An ordinary item goes to the pack for unsigned index < u32(getter − 1). The RU call at L2.06295 is in the reward request routine (R2-ENGINE-2369, R2-ENGINE-2342, R2-ENGINE-1124).

The last type-11a row per map/ID leaves 27 configured pairs on 9 EN root maps and 48 on 16 RU root maps (R2-ENGINE-2371).

Five RU archive slots resolve to the empty base method. Assignment of one table by block 9 is Medium. Building directly transfers scalar fields and the embedded block. Quest persistence is Unknown (R2-ENGINE-2372, R2-SESSION-502).

RU unit creation and recruit orders: R2-ENGINE-2435 (start fields), R2-ENGINE-2436 (order 0xc and the group record byte), R2-ENGINE-2437 (item and effect constructors), R2-ENGINE-2438 (own name), R2-ENGINE-2439 (call forms of slot +0x9c). All Medium.

Automatic-casting byte, EN: the three direct send sites are listed in R2-SESSION-596; no direct site lies in the three town routines R2-SESSION-600 names (EN, Medium); the town value is Unknown. EN Player +0x10 and +0x14: 0, 0 from the constructor; the join `L2.00197` stores the message dwords +0xa and +0xe (R2-SESSION-599, Medium). A mission LOAD of a SAV runs the mission start `R2.0026` (High / Medium, R2-SESSION-486, R2-SESSION-600).

## Save and restore of mission fields

EN command post-load L2.03452 tests seven pointers; on a lookup miss the branch keeps the saved dword, so this routine leaves a saved target with no registry entry as a stale value, neither nulled nor replaced (R2-ENGINE-2392, amends R2-ENGINE-937; High / Medium / Unknown). Unknown: which death or removal step clears command +0xc before a save can run.

RU Group constructor passes the record to helper L2.00342 with 0 and 0x50 (helper unread; a fill by argument convention, Medium), then stores +8, +9, +0x20 = 0 and +0x45 = 1; EN recount R2.0097 (+0xbbe8 = 0) clears and may set +0x45 (R2-ENGINE-2393, amends R2-ENGINE-1040; High / Medium / Unknown). The values after the mission-10 map build are in R2-ENGINE-5851. Unknown: the body of helper L2.00342.

Outpost slot 1 makes two direct calls in EN and RU, a destructor shape, and no direct archive call; the RU map Inn's slot +8 is Building Serialize itself, so neither class transfers own fields through these slots (R2-SESSION-563, amends R2-SESSION-502; High / Medium / Unknown). Unknown: which accepted quests survive a cold load.

EN LOAD calls L2.08622 (one call to unread L2.11226; R2-SESSION-503 calls it the clear), then reads objects with Building record L2.02573 and appends them; maker L2.05099 has no direct extent init call; saved extent not recomputed here (R2-ENGINE-2395, amends R2-ENGINE-1221; High / Medium / Unknown). Unknown: the body of L2.11226, whether an original save with a differing extent exists, and the extent and blocking after an original load.

RU Pointer +0x6c: both constructors store -1 (L2.11227, L2.11228), the type-4 builder stores a count of list entries with +0x40 below 0x10002 (L2.11229), and the archive reads the dword on LOAD (R2-ENGINE-2396; High / Medium / Unknown). Unknown: the action and +0x6c of a type-4 pointer before and after an original cold load, the unidentified sweep rows and the call sites of L2.11286.

EN terrain entry map: an absent key is linked at its bucket's head, a present key keeps its place, removal unlinks one node; an archive load inserts in file order, so absent keys of one bucket come out reversed on resave (R2-ENGINE-2391; High / Medium). Unknown: the key order inside each bucket of an original resave after a load; the lookup L2.08498 and the keys present before the archive read were not read.

ROM2 Session +0xa728..+0xa8b7, +0xa48 and +0xa49: the EN sweep's byte operands are zero stores and the archive transfer; the 400-byte block's three sites (RU too) are init and the archive (R2-SESSION-560; High / Medium / Unknown). Unknown: the meaning of the fields and the base objects of the dword rows.

Each pass of EN turn routine L2.00503 adds 1 to register 999 through the script tick and 1 to Session +0xa4c, with no test around either add (the tests are +0xbbe8 for the terrain recount and the group loop's end) (R2-SESSION-561; High / Medium). Unknown: whether a call form outside E8, E9 and the address as a dword reaches the second adder or divisor.

EN Player preference mask [+0x34]+0x20: one store through that load in the sweep, L2.08856, writing message byte +0xe; the RU constructor gives 0xff and the archive read replaces the 0x24-byte block (R2-SESSION-562; High / Medium / Unknown). Unknown: whether the client sends the preference message between LOAD and the first command.

RU and EN second-game save reads of the named store, the Outpost and the Shop, bearing on this page only through the store, Shop and Building classes it names: R2-ENGINE-2480, R2-ENGINE-2481, R2-ENGINE-2482, R2-ENGINE-2483, R2-ENGINE-2484, R2-ENGINE-2485 and R2-SESSION-635, read at High / Medium / Unknown. R2-ENGINE-2485 amends R2-ENGINE-2455 and R2-ENGINE-2456, and R2-ENGINE-2480 and R2-ENGINE-2483 amend R2-ENGINE-2462.

RU Shop class words (class creator, two constructors, Serialize, the +0xc0 setter and its absent references): R2-ENGINE-2455 and R2-ENGINE-2456, read at High / Medium / Unknown; they bear on this page only through the Shop and Building classes it names.

RU kill-count method `L2.02331` is slot +0x64 of the creature table `L2.02314`, not slot +0x9c; the creature slots +0x68 and +0x6c are empty bodies, and of the 48 RU `call [reg + 0x64]` and `call [reg + 0x68]` sites none classified reaches the method (R2-ENGINE-2461; Medium / Unknown). The other RU second-game save reads (hero producer, Item +0x47, preference block, unit-state name, REG leaves) are R2-ENGINE-2457, R2-ENGINE-2458, R2-ENGINE-2459, R2-ENGINE-2460 and R2-ENGINE-2462, read at Medium / Unknown; they bear on this page only through the Unit, Item, Player and creature classes it names.

The RU kill route R2-ENGINE-1158 is one of 48 RU `call [reg + 0x64]` and `call [reg + 0x68]` sites; the 5 sites at +0x5c4 or +0x370 receivers are read as interface calls, not Unit methods, and 40 sites stay unclassified (R2-ENGINE-2461; Medium / Unknown).

Map editor words (second game): the person class word (R2-ENGINE-2500), gold and drops (R2-ENGINE-2501), group numbers in orders (R2-ENGINE-2502), the dispatch bounds (R2-ENGINE-2503), the Session +0xc0 drop list (R2-ENGINE-2504), header word 0x84 (R2-ENGINE-2505), the relation byte masks (R2-ENGINE-2506), the name conversion calls (R2-ENGINE-2507), ground sack merging at load (R2-ENGINE-2508) and the pickup of a sack (R2-ENGINE-2509); the map record words themselves are in the map format page.

Second-game reads on Retreat order 0x16 with no route (R2-ENGINE-2530, which narrows the order 0xc result of R2-ENGINE-1498 to units on order 1), the weapon Spell cast from state 0xd (R2-ENGINE-2531; on a Building the apply skips the bit-8 test (High, RU) and a damaging Spell takes max(B + U[0,S] - 5, 0) from word +0x42 through the structure arm with no resistance (Medium, RU, composition of older claims), while order admission for a Building is Unknown, R2-ENGINE-2591), attack kind 4 and above (R2-ENGINE-2532; in RU the blow block is zero at construction (High), so the blow is 0 and carries no school (Medium); the EN constructor and default arm are unread, R2-ENGINE-2592), kill credit by damage kind (R2-ENGINE-2533, R2-ENGINE-2534), the experience total behind maximum HP and mana (R2-ENGINE-2535) and terrain step costs (R2-ENGINE-2536).

RU reads of the second game, Medium unless the claim gives High: selector callers and cadence (R2-ENGINE-2590, amending R2-ENGINE-558, R2-ENGINE-1419 and R2-ENGINE-2530), the weapon Spell on a Building (R2-ENGINE-2591, amending R2-ENGINE-2531), the blow kind switch default arm and the zero blow block (R2-ENGINE-2592, amending R2-ENGINE-1152 and R2-ENGINE-2532) and the terrain cost source (R2-ENGINE-2593, amending R2-ENGINE-2536).

Map record reads of the second game (EN and RU, High / Medium unless the claim gives otherwise), bearing on this page only through the Session, Player, Unit, Building and script classes it names: the drop list that script action 65538 fills (R2-ENGINE-2650; among the claims it amends are R2-ENGINE-2504, R2-ENGINE-2286, R2-ENGINE-2287 and R2-ENGINE-2289), header word 0x84 read as above 1 or not by the readers found (R2-ENGINE-2651, amending R2-ENGINE-2505 among others), relation bit 0x10 as vision (R2-ENGINE-2652, amending R2-ENGINE-2506, R2-ENGINE-1794, R2-ENGINE-1240 and R2-ENGINE-826), type-6 words 0x0a and 0x20 unread by the server's actor builder (R2-ENGINE-2653, amending R2-ENGINE-2282), the Humans row chosen by record word 0x14 (R2-ENGINE-2654, amending R2-ENGINE-2500 among others), two ground sacks on one cell loading as one (R2-ENGINE-2655, amending R2-ENGINE-2508), structure word +0x42 after load and check 21 (R2-ENGINE-2656, amending R2-ENGINE-2285 and R2-ENGINE-1802), actions 7, 14 and 15 and the compiler's operation range (R2-ENGINE-2657, amending R2-ENGINE-1450 and R2-ENGINE-2503) and the building rectangle from the element's cell (R2-ENGINE-2658).

Second-game EN reads paired with first-game functions, bearing on this page only through the helpers, globals and classes their cards name: the menu constructor L2.12658 with eight row construction sites, the rows with control ids 2 and 7 exclusive on application +0x5d8 == 2 (R2-ENGINE-2712; High / Medium); the text command L2.12665 with a disconnect arm and a curse arm that stores four words and calls vt+0x58 (R2-ENGINE-2716; High / Medium); the collection scan L2.12667 and the brace cut L2.12668 (R2-ENGINE-2717; High / Medium); the armor and shield equip bodies L2.12674 and L2.12675 (R2-ENGINE-2719; High / Medium).

Outpost respawn in EN: the member's own position at the positioning call is the template position copied by `L2.05385`; at radius 0 a free cell is taken and a taken cell makes the positioning return 0; R2-ENGINE-1867 reads the same copy. — R2-ENGINE-1867, R2-ENGINE-2834

The RU spell-book getter `L2.00040` reads address 0xc for a null book; `L2.02111` and `L2.01518` pass the book pointer to it untested. — R2-ENGINE-2835

The RU ground place calls the cell writer n by n for footprint size n, x fastest, stops at the first rejected cell and keeps the cells written before it (Medium); R2-ENGINE-789 left kind 0 unread and R2-ENGINE-2836 reads it. — R2-ENGINE-789, R2-ENGINE-2836

Second-game reads that touch this machine: a new CRT thread block starts the generator state at 1 (R2-ENGINE-2830, narrowing R2-SESSION-664); unit byte +0x13c is a stage code 0 to 5 in the 12 byte stores found (Medium for completeness) (R2-ENGINE-2831); the RU ground place stops at the first rejected cell and the RU book getter reads address 0xc for a null book, narrowing R2-ENGINE-1530 and R2-ENGINE-2043 (R2-ENGINE-2836, R2-ENGINE-2835); the stamp route L2.03328 may stamp before the 32nd refresh tick (R2-ENGINE-2832); the writer of bit 8 of the owner word is not reached (R2-ENGINE-2832). — R2-ENGINE-1530, R2-ENGINE-2043, R2-ENGINE-2830, R2-ENGINE-2831, R2-SESSION-664

The client pose byte +0x8c = 6 has two immediate byte stores, both in one message arm (R2-ENGINE-2833; two register byte stores are unread); the generator state of a new thread block is 1 (R2-ENGINE-2830, R2-SESSION-664); these reads, with R2-ENGINE-2831, R2-ENGINE-2832, R2-ENGINE-2835 and R2-ENGINE-2836, narrow R2-ENGINE-1530 and R2-ENGINE-2043. — R2-ENGINE-1530, R2-ENGINE-2043, R2-ENGINE-2830, R2-ENGINE-2831, R2-ENGINE-2832, R2-ENGINE-2833, R2-ENGINE-2835, R2-ENGINE-2836, R2-SESSION-664

Second-game reads on campaign entry and the Hall (EN, High / Medium unless the claim gives otherwise): the hire creator adds the hire to the owner list and no registrar read writes a position into the actor's position object or calls a placement routine, and `L2.02686` copies the cell word of that object to `+0x1c4` (R2-ENGINE-2837, Medium, narrowing R2-ENGINE-527); the join arm is packet type 4 from the client mission entry, which runs after the creator on the departure path (R2-ENGINE-2838, narrowing R2-ENGINE-532; the arguments at the four callers of mission entry are R2-SESSION-600's); client unit +0x110 is a sum of five skill-experience dwords, the Hall writer is L2.02062, and the RU 0x430 arm has the same instruction shape as the EN arm for 70 rows after a mask that hides call targets, field offsets and frame slots, and the callees and fields are not shown equal (R2-ENGINE-2839, narrowing R2-ENGINE-1067 and R2-ENGINE-422).

Loaded effects after LOAD (second game, EN unless stated, static reads): the default constructors of PointEffect and DirectDamage leave the words +0x3c and +0x44 at 0 (R2-ENGINE-2750; Medium for PointEffect); a transport queues its nested point on the c-th effect-list tick for a saved countdown c, both roots, and a timed area first visits its square on tick s mod 16, a hit needing registered cells that are unread after LOAD (R2-ENGINE-2752); a loaded point's damage runs the blow resolver with a null caster (R2-ENGINE-2753; RU +0x44 unread); Unit +0x204 and +0x1a0 writers are listed in R2-ENGINE-2755 (Medium).

Shop refill kind 0x3f has one immediate byte store through displacement 9 per root, and stores of a register at +9 are unread; the Shop word +8 is written by the Shop constructors, its tick and its pending refill in the code range L2.10542..L2.13123, and three sites in unread routines of that range are open; the alternate serializer L2.01660 is the Pointer class Serialize with no call site, and whether a SAV holds Pointer objects is Unknown (R2-ENGINE-2757); the MagicItems rows by first word, taken from a committed table and not re-read from the install, are Book 1..5, Scroll 6..34, SuperScroll 35..63, Potion 64..76 and Quest 77..96, and an EN shop book is built by the name path from five Book names (R2-ENGINE-2758). The archive lookup L2.03657 has one direct caller and the seat static L2.03662 has three stores and two reads among absolute operands (R2-ENGINE-2761, Medium).

## Retreat search, group range and guard engagement (additions)

The area search behind the flee test and the guard picker lists units found at cell record +4; a movement-type-3 unit stored at record +8 is not listed by the placement read (Medium for other writers) (R2-ENGINE-2690, R2-ENGINE-2691; R2-ENGINE-1440 and R2-ENGINE-2318 amended). The group scorer's range comes from the range producer (R2-ENGINE-2692, R2-ENGINE-2693; R2-ENGINE-1142 amended). The posted guard engages the first unit of the scan-ordered list (R2-ENGINE-2694, R2-ENGINE-2695; R2-ENGINE-505, R2-ENGINE-1620 and R2-ENGINE-2175 amended). The flee position and the escape cell are R2-ENGINE-2696 and R2-ENGINE-2697.

## Withdrawal under Poison and Stone Curse, flee weights and order edge cases

A continuing Poison tick lowers the victim's health, pays a source whose health is not below 0 and sends a state packet; no hit-hook call lies in the arm and its two helpers, and the award and the caller of the arm are unread (Medium) (R2-ENGINE-2870, amending R2-ENGINE-488; R2-ENGINE-986, R2-ENGINE-1164). The back-off and the flee average the filtered area list; a wide unit of kind 1 or 2 (stored at record +4 of every cell of its square) adds one node per footprint cell found in the square, and a kind 3 unit stands at +8 and is not listed (R2-ENGINE-2871, amending R2-ENGINE-2695 and R2-ENGINE-2696; R2-ENGINE-2690, R2-ENGINE-1530). Both read the stored position records of the mover and of each listed unit, with no footprint-centre term in the position arithmetic; the filter calls the size-aware distance for listed nodes with effect flag 0x1000 (R2-ENGINE-2878). Under Stone Curse a unit whose +9 is 0 when the bit is set gets +9 = 4 and the executor does not dispatch +8 while the bit holds; a unit whose +9 is nonzero first runs its own arm. The flee test, its flee arm and the back-off arm read no effect word of the acting unit, so the flee decision runs and its stores land in +8 while the bit holds; the back-off test is unread (Medium for the back-off decision under the curse). From the next executor step after the curse the +9 = 0 path runs; it reads word +0xb0 before the prepared byte, so when +0xb0 does not take the dispatch and the group is active, the last stored +8 and +0xa run after the curse; the order +0x50 is not written by the lines read (R2-ENGINE-2872, amending R2-ENGINE-454; R2-ENGINE-542, R2-ENGINE-663, R2-ENGINE-057, R2-ENGINE-1003). A mage whose owner +0x2c is zero (read as the player owner, Medium: R2-ENGINE-362, R2-ENGINE-501, R2-ENGINE-1043) with range below 2 does not melee on an attack order: the support planner replaces prepared 5 with a cast or 0 (EN planner Medium), and activity 6 refuses the standing attack on bit 4 of +0x4c, range below 2 and owner +0x2c zero (R2-ENGINE-2873, R2-ENGINE-2876, amending R2-ENGINE-1106). A saved Retreat (order 0x16) resumes with the saved command block (R2-ENGINE-2874, Medium). The post radius of a unit-level guard (order 0xb) is movement block byte +8, not ScanRange; whether a player's guard runs this arm or a Group programme is Medium (R2-ENGINE-2875, R2-ENGINE-1620, R2-ENGINE-1622). Programme 17 redraws its 20-cell step without a retry limit over eight neighbour offsets; the loop has no exit while no step is admissible, which with the draw in 0..7 (Medium) is every draw on a map of 36 cells or less on both axes (R2-ENGINE-2877, amending R2-ENGINE-2192; R2-ENGINE-1470, R2-ENGINE-810). The loop-control bound of the local route search is its layer budget d + max(d/4, DynamicScanAhead); its workers read no word outside the refill band (R2-ENGINE-5797; R2-ENGINE-2879, R2-ENGINE-2173). A loaded unit keeps its saved walk counters and route lists (R2-ENGINE-2880). An attack order whose target id is in neither lookup is dropped before any reset; a target that is found is not tested at the handler, and the selector stops order 3 when the target's state +0x54 is 0x10 (reading 0x10 as dead is Medium) (R2-ENGINE-2881, amending R2-ENGINE-937; R2-ENGINE-1121). A unit ordered to attack itself is stopped with order 0xc at its own cell (R2-ENGINE-2882).

## Death drop on a refusing cell, strikes, placement stores, ranged delay, damage kinds and area spells (additions)

When the cell refuses the new sack of a death or action-20 drop, EN destroys the sack together with the unit's old bag and does not add the gold; no other cell is tried in the bodies read (the callees `L2.03314`, `L2.06911`, `L2.11077`, `L2.07040`, `L2.07016` of the destroy are not read), and the unit already holds a new empty bag. After a lookup miss a cell refuses when its plane-two byte has bit 0; `L2.04148` would also refuse when the record holds an object at +0x10, but a lookup miss with a held +0x10 needs plane-one bit 0x20 clear, and no read shows that state. High for the EN bodies, Medium for what the destroy frees and for which cells refuse at a death, RU Unknown (R2-ENGINE-2910, amending R2-ENGINE-940 and R2-ENGINE-1748).

In EN a blow already counting down when another attacker takes the victim to -10 or below still lands on the body: from the strike arm to the unit strike nothing tests the target's health, the damage is subtracted again and no award is paid. The attack order then re-arms on the same body with no health test in prepared handler 5, the strike init or the range test (Medium for the helpers and order writers not read); when the striker stands down is Unknown (R2-ENGINE-2911). In an EN run a blow landed on a body at -10 or below (6 of 17 deaths; that it was already counting down is Medium). In one group kill (a druid whose `+0x96` was poked to 0 after the killing blow) the stand-down ran for every member 0.47 s after the death call; the same call occurs 18 more times without a kill, so the kill is the probable trigger (Medium, R2-ENGINE-3202, R2-ENGINE-1925).

In the readers found, the gold of a unit-owned type-8 sack record reaches neither its unit nor its death sack: the sack stage uses none of x, y and +0x10 for an owned sack, and the death body passes only the rolled gold (EN gold local written only with 0 and the roll). High for the bodies, Medium for the whole: readers of record +0x48 are not censused (R2-ENGINE-2912).

A weapon strike does not test the target's maximum health; the EN award caller divides V x 0.5 x D by the victim's maximum health word +0x96 in x87 with no guard, and runs only for a victim above 0 health after a blow of D > 0, so a zero or negative maximum reaches the division: a negative maximum gives an award of at most 1 for V >= 0 and D > 0 with no lower bound (what the attacker's virtual +0x64 does with a negative value is unread, Medium), and a zero maximum depends on the x87 control word, which is not read (R2-ENGINE-2913).

The Prismatic Spray ray cap 7 is a code immediate in the EN routine; configuration reaches only the count below it, trunc(P / 20) + 2 for a book cast and trunc(w / 20) + 2 for an item's tag-0x29 word (R2-ENGINE-2915). A spell cost word of -1 passes the EN mage cast gate, a signed word compare of cost with mana, and the charge then raises mana by 1 with no cap in the cast routine; whether the table loader refuses a Mana Cost of -1 is Unknown (R2-ENGINE-2914). The Heal apply arm refuses a target hostile to the caster by relation bit 0 when the session and both owners are nonzero (R2-ENGINE-2235).

A script health write of 0 (action 34, p0 6) stores the word and notifies; the fall and the first-fall halving of defence run in the unit's next actor step, not in the action call (Medium for the notify's callees) (R2-ENGINE-2916).

A placed creature's defence `+0xbe` and absorption `+0xc0` at placement come from its Units row; the EN builder reads no map record word for either field (the record replaces only the health pair `0x24`/`0x26`, R2-ENGINE-2153; words `0x0a` and `0x20` have no reader found, R2-ENGINE-2501, R2-ENGINE-1801; Medium). The EN stat reader stores each through the word cursor reader, which skips the store only when the row dword is -1 and otherwise keeps its low word, so a row value of 0 is stored. The Units-arm difficulty branch (Session `+0xd8` not 1 or 2, Session `+0x74` 0) then adds 50 to the defence word in 16 bits with no clamp and writes no absorption. High for the EN listings, Medium for later writers before play (later writers of `+0xbe` and `+0xc0` are the protection fold, R2-ENGINE-2234, equip, R2-ENGINE-2719 and R2-ENGINE-405, the Human recompute, R2-ENGINE-321, and action 34, R2-ENGINE-1450 and R2-ENGINE-2212); a row value of -1 leaves the constructor's 0 (R2-ENGINE-5792, amending R2-ENGINE-2917).

A strike's wind-up count is the charge byte `+0x134` plus the ranged distance term, added in 32 bits and stored as one byte at `+0x6c`, so a sum of 256 or more wraps modulo 256; casting states 13 and 14 store the charge byte alone. The countdown decrements that byte and strikes only when it is exactly 0, so a stored 0 waits 256 steps and a stored k waits k. High for the instructions in both roots; whether any unit reaches a sum of 256 is Unknown: the table census reads charge 1..21 for Units and 6..20 for Weapons (R2-ENGINE-2193), so the sum reaches 256 only at a distance of 184 or more, and the largest distance a strike admits is not read (R2-ENGINE-2918; R2-ENGINE-1763 already reads the byte and the 256-step wait).

The EN strike check leaves the ranged distance term at 0 when the target's owner `+0x14` is 0, so a ranged attack on an ownerless building winds up for the charge byte alone. Neither listed body (the strike check and its distance helper) tests a structure kind (the callees `L2.04640`, `L2.05662`, `L2.05663`, `L2.05664`, `L2.13812` and the virtual `+0x1c` are not read): in the listed bodies an owned building gets the distance term like a unit, from its position getters and its virtual `+0x1c` size byte, and any target gets 0 at a distance of 1 or less. High for the EN bodies; Medium that an ownerless building holds 0 at `+0x14` and for an owned building's distance (R2-ENGINE-2919).

A Units row of attack kind 1 puts the low bytes of min and max - min into the blow's second pair, which the resolver adds on every call with no hit test and cuts by the target word `+0xc6`, the resistance word of magic kind 2 (the water kind of Sphere 2 spells, Medium for the name). A row of kind 2 puts the negated low bytes into the magic part and leaves the magic kind 0 (the kind byte `+0xbb` is unwritten and the zero block is read in RU only, Medium), so the EN default arm adds the positive part uncut when `L2.01042` returns (unread; the RU twin is a diagnostic call under `+0x63c` = 3, R2-ENGINE-2592), with no school, resistance or absorption: min 10, max 20 gives 246..492 under those two premises. No installed Units row uses either kind. High for the EN stores and the default arm's add, Medium for the composed damage (R2-ENGINE-2920).

A cell record holds one occupant per entry: kinds 1 and 2 share entry `+4`, kind 3 (a movement type 3 unit, a flier by name only, R2-ENGINE-1530, R2-ENGINE-1533) has `+8` and a building `+0xc`; the EN placement and the building registration refuse a second occupant of a held entry and store nothing for kind 0; that no other path stores one is Medium (writers of `+4` and `+8` are placement `L2.03570` and removal `L2.04158`, R2-ENGINE-1214; the refused-placement path is R2-ENGINE-1215). Fire Ball, Acid Stream and Blizzard pass all three entries of a visited cell (R2-ENGINE-795, R2-ENGINE-1533 at Medium) and apply each once, a unit of several cells once per covered cell; the pulse areas (Wall of Fire, Poison Cloud, Light, Darkness) pass only the entry `+4` occupant (R2-ENGINE-793, R2-ENGINE-1535). High for the EN stores, Medium for the area part, read in RU by older claims (R2-ENGINE-2921).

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
- Shield and two-handed weapons: equipping either moves the other to the bag when the weapon's parameter 14 ("2 handed") is 2; neither equip refuses because of the opposite slot (a shield with word `+0xc` = 0 and the parameter 15 test still refuse); parameter 14 is the 15th value the row read stores after the row name, title 15 "2 handed" (R2-ENGINE-3200; the descriptor's row class and the column mapping Medium), so bows and the crossbow are never worn with a shield (R2-ENGINE-2973).

## Move onto a hostile, elemental damage, scrolls, pickup, kill cut and loot (additions)

- Move onto an adjacent hostile: a plain click sends the attack order (order 3, the hostile as target, when the scorer admits it); a click in Move mode gives order 1 to the hostile's cell with no target, and the walk ends in order 0xc at the cell reached (R2-ENGINE-2974).
- Elemental damage from items: one modifier slot (`+0xf9` min, `+0xfa` max, `+0xfb` kind) written by the Effect keys 44..48 at start and end (overwrite), the weapon equip of parameter 5 below 10 (overwrite), the weapon equip of parameter 5 equal to 11 or 12 (adds its base and spread and sets the kind) and the weapon removal (clears it or subtracts); the recompute zeroes the live bytes and adds the slot, so armour removal keeps the value and a weapon equip of parameter 5 below 10 replaces it (R2-ENGINE-2975).
- Second scroll during a running scroll cast: it leaves the bag and becomes order 0xe; the first cast ends with its own spell and its release destroys the second scroll; the first scroll does not return while the first cast is held in state 0xd or 0xe with byte `+0x136` = 0 or has not started; otherwise the dispatcher head deletes the first spell and returns the first scroll to the bag before the second is taken (the meaning of states 0xd and 0xe is not read) (R2-ENGINE-2976).
- Pickup with several heroes selected: the order reaches only the unit of the last listed id (when that id resolves to a unit; for a last id that is not found the setters get 0, and what they do with it is not read); a click gives order 2 to the clicked cell, key P gives order 0x1a, whose ring search failing gives order 0xc (R2-ENGINE-2977).
- Repeated kills: a five-kind list at Unit `+0x1a8` cuts the kill pay to 10/(n + 10); no read SAV body writes it and no read mission reset clears it, so a kept party unit keeps it (Composition, Medium) (R2-ENGINE-2978).
- Death drop on a cell that refuses a sack: one cell only, no search; the sack and bag are destroyed and the gold is not added (R2-ENGINE-2979).

## Attack click on a structure and hand drop (additions)

- Attack click on an object of class CStructure: the attack cursor sends the attack type 0x19 only for a hovered object of class CUnit or a class derived from it; CStructure is not one (its chain is CStructure, CGameObject, CObject), so the click sends the move type 0x16 and no attack order, whatever the selected unit's weapon; other structure kinds, script and computer routes are not read (R2-ENGINE-2980).
- Hand drop of an item or gold: one cell, the named cell when it lies within 2 cells of the unit on each axis, else the unit's cell; no search; on a cell that refuses a new sack the item is destroyed with its bag and the gold, already taken, is not added (R2-ENGINE-2981).

## Award quotient, attack kinds, summon deaths, recovery wrap, full sacks and the Mind scale (additions)

The weapon-hit award divides V x 0.5 x D by the victim's signed maximum-health word `+0x96` on the x87 stack with no test. A maximum of 0 gives X = 0 when the x87 zero-divide and invalid exceptions are masked; a negative maximum gives X of 1 or less, and a negative X lowers the skill's experience, or, for a victim kind already in the attacker's list, turns into a large positive value in the kind cut, which is an unsigned division in RU (EN is Medium), so the cap pays the whole level step (R2-ENGINE-3035, amending R2-ENGINE-480 and R2-ENGINE-2913). In an EN run the control word at the award's division was 0x027f in all 39 hits (two launches); one hit on a body whose `+0x96` was poked to 0 pushed X = 0, with the experience words unread (R2-ENGINE-3203). In EN the initializer `L2.14118` sets x87 precision control to 53 bits and keeps the exception masks; that it runs at start-up and that no library loader changes it later are Medium (R2-ENGINE-3036, amending R2-ENGINE-2238). The Mind scale is chop(X x ((Mind / 30.0) + 0.25)), divide, add and multiply on the x87 stack, each rounded to nearest at that precision (R2-ENGINE-3042).

A creature row of attack kind 2 gets a magic part of base 256 - min and spread 256 - spread, of kind byte 0 unless another writer sets it, which the resolver adds uncut after a debug-line call that returns; kind 1 gets the second pair, cut by the water protection word `+0xc6`; neither writes a school byte (R2-ENGINE-3037, amending R2-ENGINE-2920). The EN draw of the spread is (r x (s + 1)) >> 15, from 0 to s (R2-ENGINE-3201, R2-ENGINE-1150). In the linear decode of the EN image no byte store with displacement `0xbb` and a base register is found; the recompute `L2.00318` zeroes `+0xb9` and `+0xba` and its fold copies the elemental slot into `+0xb9..+0xbb`, so a unit of a class with that recompute rewrites the kind bytes (R2-ENGINE-3201, R2-ENGINE-2975). In an EN run with poked attack bytes a summoned unit dealt 352 and 273 (kind 2, bytes 246, 246) and 9 to 18 (kind 1, bytes 10, 10) to a target read with water word 12 (R2-ENGINE-3204).

A keyed summon that a blow takes to -10 or below gets, when its fall countdown ends, the same death stores as in the population cap pass: health -10000, key `+0x148` = 0, and kind 5 with health -10001 in the same death call; one left at -9..0 stays fallen with its key (R2-ENGINE-3038). In an EN run a summon whose health was poked to -4 (-5 later, cause not logged), struck by Fireball to -13, entered the death routine at its next actor step with key 1 and fall kind 1 (R2-ENGINE-3205). The cap pass kills, per caster and pass, the first keyed unit of its global list walk; the list's insertion order and the look of kind 5 are not read (R2-ENGINE-3039). Kind 5 reaching removal from play and the first unit of the walk are Medium (R2-ENGINE-776: callees of the death body, `L2.00060` and the iterators are unread); a blow reaches the death only through the actor step and the cap pass (R2-ENGINE-940).

The recovery countdown decrements byte `+0x6c` before testing it for exactly 0, so a recovery byte of 0 lasts 256 actor steps and a held attack with it strikes every c + 258 steps (R2-ENGINE-3040, amending R2-ENGINE-1763).

In EN a bag added to a ground sack whose list reports 1024 or more is refused whole (the count helper is unread): no item moves, the bag is not freed in the bodies read, and the gold is still added; below 1024 the whole bag moves with no bound (R2-ENGINE-3041, amending R2-ENGINE-402 and R2-ENGINE-2508).

## Refused sacks, attack-order stand-down, sight byte, potions, item cast, summon rows, drop anchor, books, reload scale, exploration bit, skill words and the spell table (additions)

When the cell refuses the new sack of a death drop, the gold argument is stored nowhere in RU as in EN: the add returns 0 before the gold add, the wrapper returns and the death ignores the result (R2-ENGINE-3043, amending R2-ENGINE-2910 and R2-ENGINE-940). Of the three direct calls of the wrapper `L2.08463`, only the death passes gold; the hand-drop gold arm calls `L2.09685` with the amount and loses it on a refused sack (R2-ENGINE-2981).

The RU death drop is anchored at the dying unit's own position `[unit + 0x10]`; the owner Player's `+0x38` enters only the flag, 1 when it is nonzero and equals the dying unit; the EN forwarder passes the same `[unit + 0x10]` (R2-ENGINE-2910); in EN the add sets sack `+0x44` to 1 for a nonzero flag (R2-ENGINE-2508 item 5) and what that means is unread (R2-ENGINE-3049).

In EN a member of an attack order that is itself the victim, or whose score is 0xffffff, is stopped by the stand-down: command `+0x50` = 0, order 0xc at its own cell, prepared byte 0 (R2-ENGINE-3044, amending R2-ENGINE-2882). In an EN run the member that was the victim reached the stand-down from the order-3 setter's equal arm with `+0x50` = 12 before and after; the hero's 100 logged blows on it each dealt 0, and the other members' blows are not logged (R2-ENGINE-3206). A victim missing from both lookups ends the record first.

The RU readers of the sight byte `+0xa5` load it as an unsigned byte and clamp nothing; the ring walk runs rings 1 to S with a byte counter, so S = 255 has no exit on the count (a call with argument 1 ends at the first accepted cell, R2-ENGINE-1183). Two Light clouds of different power leave one Effect at the larger magnitude (Medium: both clouds carry Effect ID 15 and flags & 3 nonzero, R2-ENGINE-1164, 2261) (R2-ENGINE-3045).

The RU stat potion arms add the delta (the modifier byte unless flags & 8) and cut only above 100, and the health arm stores min(health + d, maximum); neither arm has a floor (the value after the recompute is Medium, R2-ENGINE-2261), and the item is used up whatever the sign when the holder's health is above 0; a holder at 0 or below gets the item back (R2-ENGINE-2260); the deletion is Medium (R2-ENGINE-3046).

The EN item-cast order (the server arm; whether the client offers the control for a weapon is Medium) takes any bag item whose first effect has tag 0x29, an enchanted weapon included; the first-effect getter returns 0 for an empty list (R2-ENGINE-3047, amending R2-ENGINE-2259).

With Session `+0x74` set, Summon takes no cell of rows 8 to 11, so a caster on row 8 places nothing: the mana is paid and no creature stands on the grid (R2-ENGINE-3048, Medium for the composition); the record writer returns 0 for a creature of layer kind 0 (R2-ENGINE-2836 reads the same jump).

A book's teach effect (tag 42) adds the spell only when the reader's spellbook slot for it is empty; a known spell is not taught again; the book is used up through item use when the reader's health is above 0 (R2-ENGINE-2260; the deletion through slot `+4` and the book class's slot `+0x38` are Medium) (R2-ENGINE-3050).

The reload scale S is the `repopdelay` key (Medium), clamped to 20..500 in the parser that holds `L2.08595`; a `[Maps]` value v is stored as v x 60.0 and compared as v x 60 x 60000 with a server counter, and no read ties it to S (R2-ENGINE-3052).

The per-owner exploration bit is bit 0x8 of the viewer Player's relation word for the owner, The server forms the word: bit 0x8 is set when the owner's relation toward the viewer has the vision bit 0x10, or when the viewer's own stored word has 0x08 (R2-ENGINE-826); the client copies it from message 0xb9 (R2-ENGINE-3051).

In the RU Inn arm the skill word is min(base, 100) plus the signed modifier word, with no floor; other paths to the skill word and every user of a negative word are not read (R2-ENGINE-3053).

The 17 EN code references to the spell table `L2.05912` are followed by calls of two routines read as getters in RU only; the routine that fills it is not found by the scans, so the handling of a Mana Cost of -1 at load is Unknown (R2-ENGINE-3054).

The Summon search and its kind-0 record test are R2-ENGINE-789's; R2-ENGINE-3048 reads the kind-0 arm.

## Groups, wake-up, idle picks, steps and turns (additions)

In EN the four stores through the command pointer at `+0x78` are in a character-file loader, the party placement copy and the client message arm (R2-ENGINE-2995); the group scorer takes the weapon reach `+0x12c` of a member none of them touched, and no autocast spell range enters it (R2-ENGINE-2996). The activity producer tests only the owner's `+0x2c` and, for a computer owner, `+0x94` below `+0x96`; the marker wakes a group on any nonzero coarse cell or on a nonzero group `+0x48` (R2-ENGINE-2997). A computer group wakes when a member is within two coarse 8 x 8 cells of any actor of a `+0x2c` = 0 owner, when one member is below its `+0x96`, or when group `+0x48` is nonzero (a forced activity); an inactive member (while session `+0xbbe8` is 0) with command `+9` = 0 takes activity 0x1b and starts nothing (R2-ENGINE-2998). Group byte `+0x45` is read by the executor and group tick gates and by a second counter in the census of reads through a `+0x3c` load (Medium), and saves hold it (R2-ENGINE-2999). Defend, the idle planner and the assignment draw a member only to hostiles within the reaches each one tests (RU, R2-ENGINE-3000); a flee arm with no living hostile and a Teleport-ready unit with hostiles 6 to 10 cells away run the idle planner (R2-ENGINE-3001). The arrival calls the local-path clear and leaves the age `+0x78` (R2-ENGINE-3002); a zero-vector step (speed 1 diagonal, speed 0) leaves the unit standing and repeats at the next walk call (R2-ENGINE-3003); a turn over 32 facing units divides by RotationSpeed with no guard (R2-ENGINE-3004). Older claims amended: R2-ENGINE-057, R2-ENGINE-1967, R2-ENGINE-2008, R2-ENGINE-2693.

The re-pick after an empty route reads the distance, the two filters and the turn counter and, in its own body, never the old target or the route, and with no live candidate it takes a body (R2-ENGINE-3005). Guard B's stamp `+0x16` is the low word of a 16-tick block counter: a pursuit is kept 10 blocks (30 when hurt), and before the first hit the constructor's `+0x9c` = 0 sends the guard to cell 0 (R2-ENGINE-3006). MinimalGuardRange is read from `ai.reg` by the controller's loader and stored at `+0xa8b8`, which, in the EN census of `+0xa8b8`, only the Guard A and Guard B setters read, Guard A three times and Guard B once (R2-ENGINE-3007); the guard floor setters take max(b, r) for a nonzero r and, for r = 0 below that minimum, its low byte (Guard A) or 20 (Guard B); no universal minimum holds in the setters (R2-ENGINE-3008). A staffless computer healer with a target runs the attack planner, which never picks Heal; it heals without a target, in programme 19, and where the attack planner hands a target with `+0x4c` bit 8 or a null target to the idle planner (R2-ENGINE-3009). LOAD keeps a Retreat (RU serializer; EN selector cell unread): order 0x16 and the movement and command blocks are read raw and run as saved (R2-ENGINE-3010). The pick-up ring refuses a ring cell under a unit of the collector's movement class through plane two; the centre cell is tested by its record alone (RU read; EN by twin position, R2-ENGINE-3011). A walking unit's next cell keeps its footprint reference from the step start through the turn until an order setter's reset drops it, and in the bodies read a walker with a fresh local path is not refused a held cell (R2-ENGINE-3012). A cell event under a wide footprint fires per placed cell in row order up to and including the refused cell (R2-ENGINE-3013). A script-written health at or below 0 fells the unit at its next actor step and kills it after the countdown at -10 or below, or at any health at or below 0 when byte `+0x4a` is above 1; the units step runs that step for each unit not in state 0x10 and the step has no group or activity test, so an idle group's member falls and dies too (Medium; R2-ENGINE-3014). Older claims amended: R2-ENGINE-504, R2-ENGINE-883, R2-ENGINE-1215, R2-ENGINE-1252, R2-ENGINE-1253, R2-ENGINE-1625, R2-ENGINE-1762, R2-ENGINE-2317, R2-ENGINE-2874.

The script attack method (action 6, p0 10) and group sight call no class test; the per-member score ranks the object by its kind through a preference table, so whether a Building is refused or ranked is not read (R2-ENGINE-3150, R2-ENGINE-503). The EN load adds units to the list group sight walks (R2-ENGINE-616, R2-ENGINE-2176); whether another appender adds a Building, and whether the script unit can be one, is not read. The last advance of every step stores 0x80 in both offset bytes, so a finished step and a zero-vector step leave the same bytes (R2-ENGINE-3151). The EN programme-19 body hands each member to the wrapper `L2.04984` and calls no planner itself; the wrapper's body is not read (R2-ENGINE-3152). Older claims amended: R2-ENGINE-2980, R2-ENGINE-3003, R2-ENGINE-3009, R2-ENGINE-3044.

In an EN run of a mission-50 save every computer-owned caster read command `+0x78` = 0 at two scans (after LOAD and 275 s later), none of the four known `+0x78` stores ran, and no caster was seen fighting at either scan (R2-ENGINE-3153). With one member's health set below its maximum by a memory write, its computer group woke within 5.1 s though no player unit was within 70 cells, and full health put it back to `+0x45` = 0 and activity 0x1b (R2-ENGINE-3154). With RotationSpeed set to 0 by a memory write on three heroes, a move order raised the divide fault at `L2.14292` and the process ended (R2-ENGINE-3155); a turn within 32 facing units does not divide (R2-ENGINE-927). Older claims amended: R2-ENGINE-1142, R2-ENGINE-2693, R2-ENGINE-2971, R2-ENGINE-2996, R2-ENGINE-2998, R2-ENGINE-3004.

In EN runs of the same mission, after a LOAD a computer group's activity mark `+0x45` was what the first recount computed: a group with a wounded member (health set by a memory write) was awake, and a group whose byte was set to 1 by a memory write at full health, 18 s before the save, was asleep at its first producer and executor hits (R2-ENGINE-3156). For one hero on one two-cell move the route age `+0x78` rose by 1 per actor step to 5 before the first step, held during the step and was 0 for the second step with its new local list, while the goal `+0x76` stayed the clicked cell; whether the rise counts walk calls of a repeated step start while the unit turns (R2-ENGINE-1761, R2-ENGINE-3003) or steps since the list was built is not separated (R2-ENGINE-3157). A one-cell diagonal step of one hero whose straight rate was 23 to 24 per axis moved both offset bytes by -16 per actor step and crossed the cell in 16 actor steps against 11 or 12 for a straight cell, so its path speed was about the straight rate (R2-ENGINE-3158, R2-ENGINE-1470). In 37.5 s of play group sight appended only objects with the Unit and Human vtables to `+0xa64` (R2-ENGINE-3159, R2-ENGINE-1778); the span's buildings were not enumerated, and whether a Building can enter stays open. Older claims amended: R2-ENGINE-2999, R2-ENGINE-3002, R2-ENGINE-3003, R2-ENGINE-3150, R2-ENGINE-3154.

## Unit LOAD: movement block and route lists (additions)

In EN the unit serializer passes the 180-byte movement block to one raw transfer and each route list to its stream slot, and holds no other operand at the block or the lists up to its return (R2-ENGINE-2880, R2-ENGINE-3080). The `+0x1c8` list writes its count and each word from the head; LOAD appends each read word at the tail, so the saved order is kept (R2-ENGINE-3080). A loaded unit therefore carries the saved repath byte `+9`, goal `+0x74`, `+0x76`, walk-call count `+0x78`, `+0x90` and `+0x98`, and its next walk call refreshes routes by the counter rules of R2-ENGINE-1761 from those values; no body read forces a refresh at LOAD. The helper roles, the `+0x1e4` list's class, the empty lists before the read and the first tick after LOAD are Medium (R2-ENGINE-3080).

## Hero experience total across LOAD (additions)

In EN a SAV LOAD restores the hero's experience total `+0x130` as a raw dword and the main-skill and five school-experience dwords `+0x23c..+0x250` as one raw 24-byte run; the serializers call no sum (R2-ENGINE-3081). A total that differs from the sum of the school experiences therefore survives LOAD, and the HP and mana term of the next recompute reads it (R2-ENGINE-2535, R2-ENGINE-3081). The sum of school experiences 1..5 replaces the total in the callers of the sum routine found in the EN census (the map record constructor, the Human template load, `L2.01135` and the character-file builder); inline sums are outside it (Medium); that none of them runs between LOAD and the first recompute is Medium (R2-ENGINE-3081, R2-ENGINE-1711, R2-ENGINE-905).

## Distance from a centre: byte coordinates (additions)

In EN the two distance helpers, one on two cell words and one on four coordinate values, keep only the low byte of each coordinate (byte 1 of a cell word for y), subtract, pass the difference to `L2.04968` (read as an absolute value in R2-ENGINE-1969, Medium) and keep it as a byte, and return the larger; their 26 and 15 direct call sites pass registers, so a distance test through them measures unsigned byte coordinates 0..255 per axis, and a centre held as a cell word (the group record centre, a guard post) enters as its two bytes (R2-ENGINE-3082). That every distance test from a centre uses these helpers is Medium (R2-ENGINE-3082).

## Multiplayer Church: removal timing (additions)

In EN a use of a building of kind 0x42 (Multiplayer Church) under transport kind 4 hands the owner's connection entry to `L2.08898` (unread) and marks the owner with the session clock; the disconnect pass, run once per 16 session ticks at phase 12, removes a marked player once the clock, which advances once per 16 ticks, has passed the mark: 14 to 29 ticks after the use; about 0.9 to 1.8 seconds at a 62 ms tick, other game speeds 0.43 to 3.6 seconds (R2-ENGINE-1204, Medium) (R2-ENGINE-2632, R2-ENGINE-3083). The removal writes the hero's character file when the player is flagged for it, sends the leave record and logs the player's name (R2-ENGINE-2632; the text is not in the committed evidence); no other deadline is read for it (R2-ENGINE-3083).

## Cell events refused on blocked cells (additions)

In EN the cell-event writer that script action 25 and the type-9 map stage call drops the event when bit 0 of the cell's plane-two byte is set (R2-ENGINE-1776). The map build stores the values 1, 5 and the border value 0x1f in plane one, all with bit 0, and copies plane one to plane two (the copy routine is unread, Medium); refresh adds it for a building's blocking cells and an entry `+0x20`, and clears it for a building cell whose mask bit is clear; LOAD restores it from the saved key list (R2-ENGINE-3084). Bit 0x10, set by two area routines, is not tested by the writer (R2-ENGINE-3084). So a scripted cell event aimed at a cell whose plane-two bit 0 is set is not stored; that these cells are the ones units cannot enter is Medium (R2-ENGINE-1340, R2-ENGINE-1667).

## Script tracing (additions)

In EN the command-line switch `-trace` sets a client flag that gates client notices only; no instruction with that operand lies in the trigger runner, the action entry or another code-region routine of the EN `allods2.exe` (immediate and absolute operands; `a2server.exe` unread) (R2-ENGINE-3085). Script tracing is a separate flag that Alt+T toggles for an unlocked Player (R2-ENGINE-304). With it on, a trigger whose latch-skip flag is set, so that it runs once (R2-ENGINE-1316), posts a chat line with its index and two counts when it fires, before its actions; every action run posts one more chat line, for repeating triggers as well (R2-ENGINE-3085).

## Spellbook elements after LOAD (additions)

In EN the book LOAD stores the element read at position i in slot i and compares nothing with i; the Spell LOAD takes the element's row from its own ID byte, as the table address base + 0x20 x ID with no bound test (R2-ENGINE-602, R2-ENGINE-3086). The EN refill takes that row; the cast takes it in the RU read of R2-ENGINE-017 (the EN cast is unread, Medium), so a slot whose element carries another ID refills as that spell and by the RU read casts as it; IDs 1 to 29 name the 29 Spells records if the in-memory table keeps record order (Medium; the loader is unread), and the LOAD bodies refuse no larger ID (R2-ENGINE-3086). The book helpers' addresses in R2-ENGINE-017 are RU; their EN twins are listed in its amendment (R2-ENGINE-017).

## Saved selection with no live object (additions)

In EN the REG restore looks each saved `Objects/Selection` ID up in the client object table and selects only the objects it finds; an ID that matches no live object is skipped, is not kept, and LOAD goes on; `Group%d` IDs are handled the same way, and both read lists are freed at the end of the restore (R2-SESSION-577, R2-ENGINE-3087). The selection call and the order of the restore after the map build are those of R2-ENGINE-614 and R2-ENGINE-613.

## Hotkey cells after LOAD (additions)

In EN the nine hotkey cells of the save hold a book slot (kind 1) or a value copy of a list entry (kind 2), and LOAD restores them with no check (R2-SESSION-662). The kind-2 key message goes to the panel at app `+0xe8`, whose 0x417 routine recalls the first list entry equal to the cell in word, count and payload; when no entry is equal the recall arm does nothing (R2-ENGINE-768, R2-ENGINE-3088). The entries are things of the pack, and the recalled one is used as by a double click: a scroll is armed, a potion drunk, a weapon put on (R2-ENGINE-3088, High).

## Player kill totals (additions)

In EN the Player record keeps two kill totals: `+0xa48`, the kills of victims outside class 0x21..0x3f, written as a u32 XORed with 0x5c073f4d, and `+0xa4c`, the kills of class 0x21..0x3f victims, written as a u16 saturated at 0x7fff (R2-ENGINE-772, R2-ENGINE-3089). LOAD restores `+0xa48` exactly and `+0xa4c` sign-extended from its u16; the store census finds no store between LOAD and play that rebuilds or zeroes them (computed pointers and block copies are outside it, Medium) (R2-ENGINE-3089).

## Header difficulty outside 1 to 3 (additions)

In EN the SAV document head carries the difficulty from server `+0xd8` (R2-SESSION-284). LOAD stores it back only when it is 1 to 3; a 0, a negative value or a value above 3 is skipped, so a server built for the LOAD keeps its constructor value 2 (Medium that every LOAD builds one), the case the map arm leaves unscaled (R2-ENGINE-1002, R2-ENGINE-3090).

## Attack order targets in SAVE (additions)

In EN SAVE writes the unit's 0xb8-byte command block as it is in memory, with no test, and LOAD reads it back over the block (R2-ENGINE-662, R2-ENGINE-3091). The order writers read never leave order 3 aimed at the unit itself (it stands down to order 0xc at its own cell), at a target id that no lookup finds (the order record is dropped) or at a null target (the group path faults before the setter); a target removed after the order stays in the block as a stale number if nothing clears `+0xc` (no clear is cited; the removal paths are unread, Medium), and LOAD keeps it when no saved object matches it (R2-ENGINE-3091, R2-ENGINE-3044).

## Player preference block between town and mission (additions)

In EN the Player's 36-byte preference block has two live bytes: `+0x1f` is the formation mode, which the group move builders read (client option 0, 1, 2 arrives as 0, 2, 1; constructor value 2 by the RU reading (R2-ENGINE-2459; EN `L2.04510` unread, Medium)), and `+0x20` is the automatic-casting mask (R2-ENGINE-3092, R2-ENGINE-2459). Each mission entry that sends type 0x04 (application mode not 3, R2-SESSION-486, R2-SESSION-600) sends both from the client's option values, so they take those values once the server runs the receive arms; the map builder keeps the first Player for entry 1 with Session `+0x74` = 0 and does not touch the block; other entries construct a fresh block (R2-ENGINE-3092, R2-ENGINE-613). The other 34 bytes have no writer but the constructor (zero) and the SAV archive and no reader in the scans, so they carry zeros or the saved bytes; the return to town is Unknown (R2-ENGINE-3092, R2-SESSION-163).

## Companion names and identities 22 and 23 after LOAD (additions)

In EN SAV every unit keeps its name string and its identity word: SAVE writes the name length-prefixed and the identity word packed in one dword, and LOAD reads both back (R2-ENGINE-3093). The Player's LOAD appends every actor of its groups to its unit list again, so a companion held in a Player group is listed again by the code read, the producer's test finds it at the next inn entry and builds no second one (Medium; one original-written Kaarg save holds identity 23, R2-ENGINE-3247) (R2-ENGINE-3093, R2-SESSION-302, R2-SESSION-296). The identity is the client's name word; with an empty name the client shows lines 21 and 22 of the NPC name text, and a non-empty name is sent instead (R2-ENGINE-3093, R2-ENGINE-910). No writer found gives an existing companion a custom name: names come from the character record, the player character, "Hero" template keys, one unit-creating message, copy and LOAD (R2-ENGINE-3093, R2-ENGINE-910).

## Computer-unit spell byte, group gates, guards, steps and items: reads left open (additions)

In the code read, a computer-owned unit gets command `+0x78` from the fill (0), from the raw command block a LOAD restores, from sub-arm 4 of a type 0x46 record that names its owner and unit (an arm that tests no owner in its head) and from the character build's source byte; party placement copies the old byte, and the victory transition (R2-ENGINE-412) and the result tick place only owners with `+0x2c` = 0; the census is R2-ENGINE-2995's pointer census (Medium), so the group scorer compares the weapon reach of such a member unless one of these wrote it (R2-ENGINE-3100; the writers of R2-ENGINE-2995, the scorer range of R2-ENGINE-2996).

Group byte `+0x45` is set to 1 by the group record constructor after a zero fill; in EN the group tick entry skips a group whose byte is 0 while session `+0xbbe8` is 0, and the second counter that would recount it has no reference in the image (R2-ENGINE-3101; the census of R2-ENGINE-2999).

In EN Guard A a member with a target (written by the assignment `L2.04980`, which is unread, from the filtered group list within the leash radius, a Medium composition) runs the attack planner; one standing on its post with no target runs the idle support with flag 1, not the idle planner, and one away from the post walks back until a target is assigned (R2-ENGINE-3102; narrows R2-ENGINE-3000).

The Guard B walk-back window is the plain distance of the stamp and the block counter's low word (absolute value read in RU; the EN twin `L2.04968` is Medium, R2-ENGINE-828 and R2-ENGINE-2562), so it lasts under 10 blocks (30 when hurt) and ends early when the counter's low word wraps (R2-ENGINE-3103; narrows R2-ENGINE-3006).

In EN the order selector takes unit `+0x50` up to 0x1b through its table, and cell 0x16 calls the flee body, so a Retreat restored from a mission save runs the flee at the next selector run when the LOAD restores the order word raw (the EN restore is read through the RU serializer, Medium) (R2-ENGINE-3104; the EN cell R2-ENGINE-3010 left unread).

In EN plane two, which the pick-up ring test reads, bit 0x40 marks a cell whose entry `+0x2c` holds an occupant of a kind other than 3 and bit 0x80 one whose `+0x30` holds a kind-3 occupant: the footprint pass's set and clear store the unit there and refresh the plane; the object class at the pass's 14 call sites (units of kind 1 or 2 where read) and the four setters with no direct reference (`L2.06931`, `L2.06933`, `L2.06932`, `L2.06934`) are Medium (R2-ENGINE-3105; narrows R2-ENGINE-3011 and R2-ENGINE-1214).

In EN the step speed is clamped to 1..63 before the step vector is computed, so only a diagonal step at speed 1 has a zero vector; its fine bytes stay 0x80, the walk driver read does not call the arrival and repeats the step start on each walk call while the local path stands; the local path is re-planned after 33 walk calls (R2-ENGINE-1761), and what ends the repetition is unread (Medium; R2-ENGINE-3106; narrows R2-ENGINE-3003, R2-ENGINE-3002 and R2-ENGINE-1470).

In EN a Units row of attack kind 1 or 2 draws its spread with U[0, spread] and adds it to the base; for kind 2 with magic kind 0 the default arm's string and text-line callees return no value the arm reads, so the part is added after them; the text line acts only when application `+0x5d8` is 3 (library callees Medium) (R2-ENGINE-3107; narrows R2-ENGINE-3037 and R2-ENGINE-858).

In EN a felled unit gets no health or mana from the refill; a negative health loses 1 every fourth world pass, and, by composition (Medium: the `+0x94` census leaves seven stores unclassified), when the fall countdown has run out a unit of kind `+0x4a` above 1 dies at the countdown's end (health -1000) and any other unit dies at health -10 or below, so a felled keyed summon at -9..-1 bleeds toward -10 and dies after the countdown, while one at exactly 0 stays fallen (R2-ENGINE-3108; narrows R2-ENGINE-3038 and R2-ENGINE-3014).

In EN the summon cap pass walks the global unit list from its head; Summon reuses the first unit of kind 5 or more from the head in place and otherwise appends the new unit at the tail, so the caster's summon nearest the head, the older of two fresh summons, dies first; after a LOAD the list is new and empty (R2-ENGINE-7494) (R2-ENGINE-3109; narrows R2-ENGINE-3039 and R2-ENGINE-1255).

The installed Units rows (180 in `world.res`, EN and RU files equal by hash) hold recovery values 1..38, so with the draw 0..3 and a weapon term 0..12 no row stores a recovery byte of 0 (column match by order, Medium); the 256-step recovery needs an edited row or a cast's Complication byte (R2-ENGINE-3110; answers R2-ENGINE-3040's census).

The EN spell table loads from the binary data through the element-array transfer `L2.03916` on the table object L2.00811, whose spell array is at +0xdc (L2.05912). Rows 1 to count - 1 are transferred, and each row's cells are a dword array moved as raw bytes with no value test, so a Mana Cost cell of -1 is kept on the binary route; the route taken for the installed data and the text parser are unread (Medium) (R2-ENGINE-3111; amends R2-ENGINE-3054).

A book is an item of vtable L2.04818, whose slot +0x38 is item use; item use ends with slot +4(1), which tears the item down and, by the registry's reading of `L2.07016`, frees it, so direct use consumes even a known book if it reaches this slot (Medium: other book sources, the client offer of a known book) (R2-ENGINE-3112; amends R2-ENGINE-3050).

RU skill words are used signed: the readers `L2.14276` and `L2.14277` store a base plus the signed modifier with no floor, and of the 51 indexed operands at +0xa8 + 2s, 28 loads sign-extend, 3 load 16 bits for a store back, and none zero-extends; what the 28 sign-extending users do after the load, and the constant-offset forms, are unread, so a floor at 0 after a load is not excluded (Medium) (R2-ENGINE-3113; amends R2-ENGINE-3053).

The EN award scales experience by Mind in the RU order: X, then Mind / c1 + c2 and one multiply on the x87 stack with no store between, then the chop helper `L2.02708` (equal to the RU helper after masking, R2-ENGINE-2238) truncates and keeps the low dword; each step rounds at the 53-bit precision control the start-up initializer sets (R2-ENGINE-3036; Medium that it holds during play), and the EN constants are Medium (R2-ENGINE-3114; amends R2-ENGINE-3042).

The repopulation scale S (EN L2.02527) is set by the repop delay key at the start of a line in the settings section, clamped to 20..500 with 100 by default; RU a2server tests the same key and section strings. S is a percentage of the Outpost countdown 120 x S / 100, so its unit is a countdown step of one world pass (R2-ENGINE-1204, Medium) (R2-ENGINE-3115; amends R2-ENGINE-3052 and R2-ENGINE-1819).

The EN client's item cast sender `L2.03979` takes the selected bag index, or for a spell slot the first carried element with bit 0x10 in byte +8 whose castSpell value is the slot's spell, and tests no item class; a weapon in the bag is offered when its element carries bit 0x10, whose writer is not read (R2-ENGINE-3116; amends R2-ENGINE-3047).

On the EN client the local Player's relation array (+0x38) is written by the 0xb9 copy of the server's words, by the 0x96 join (own word 0x3a, a joining Player 1 or 0) and by a diplomacy loop that keeps the old bits 0x68; so, in the census read (the array addressed as `+0x38` after a `+0x9cc` load and the stores through its element getter; the store at `L2.15165` is unread), bit 0x8 for another owner comes only from the server's word (Medium) (R2-ENGINE-3117; amends R2-ENGINE-3051).

EN programme 19 (`L2.06780`) sends each member to the idle wrapper `L2.04984` with no attack planner call; a computer mage that knows Heal and has mana above 10 prepares a heal of itself when wounded, else of the first wounded unit of its list; that the heal is cast, and not replaced by the post-step walk of R2-ENGINE-1442, is Medium (R2-ENGINE-3118; amends R2-ENGINE-3009).

## Save-file questions settled in EN (additions)

Both route lists of a unit, `+0x1c8` and `+0x1e4`, are built by one list constructor at the same five unit constructor sites, and LOAD makes each saved object through the archive reader and runs its Serialize at once (R2-ENGINE-3240, R2-ENGINE-2616, R2-ENGINE-1222). In one run of the original (one LOAD of one hero, one route), a hero loaded from a save made in the middle of a route made no route request at the counted site `L2.15199` from the LOAD's return to its stop (about 16 s) and ended in the same movement record values after the same 5 walk calls as the 5 calls after the save point of the walk that was not loaded; another route-request site, route or save is not excluded and a rule for other heroes is Medium; the block at the first walk calls after LOAD is not read (R2-ENGINE-3240).

LOAD reads the hero's five words `+0x94`, `+0x96`, `+0x98`, `+0x9a`, `+0x9c` from the file (`+0x94` current HP, `+0x9a` and `+0x9c` mana by the older claims; `+0x96` maximum HP by the registry, Medium; `+0x98` unread); the body of the post-load slot `L2.03450` has no call through `+0x58`, and the two references to `L2.00318` are vtable dwords (Medium: the callees of the slot are unread, and the census is R2-ENGINE-2966's decode attributed by the registry's routine of each site); a raised saved total `+0x130` reaches the maxima at the first recompute (Medium: composition of R2-ENGINE-290, 2965 and 486, no run), which an experience award runs only on a level raise (R2-ENGINE-3241, R2-ENGINE-486).

Of the routines a Multiplayer Church use calls under transport kind 4, the send `L2.12186` returns at once, `L2.12184` moves queued joins in and `L2.12185` hands each queued value found in the list `+0x18b8` to the connection layer's slot `+4` (target unread) and then calls `L2.15196`(1) on it (role by the argument, Medium; a delete is likely); the client's view is not observed (R2-ENGINE-3242, R2-ENGINE-2632, R2-ENGINE-1913, R2-ENGINE-3083).

The map build calls a forward memmove of 0x10000 bytes from plane one to plane two, so the cell-event refusal bit 0 starts equal in both planes at the call; the code after the call in the build and the jump-table tails of the copy routine are unread (Medium) (R2-ENGINE-3243, R2-ENGINE-1340).

LOAD reads the 400-byte trailer into the trailer object of `[ebp-0x90]` at `L2.15200`, so, if that is the server whose block Alt+T toggles (Medium), the Alt+T tracing dword `+4` comes back as saved; the action line carries the instant index and type (Medium: the texts are read in a notes-only pass) (R2-ENGINE-3244, R2-ENGINE-3085).

The EN cast takes the book element's own cost `+0xc`, ID byte `+8` and row `+4` with no ID compare in the bodies of the cast and its predicate, so a slot whose element carries ID 3 casts spell 3 (Medium); an ID of 35 or more lies past the stored count 35 of `data/data.bin` (R2-ASSET-178) and, if the in-memory table keeps that count (Medium, R2-ENGINE-3086), reads past it, with an Unknown result (R2-ENGINE-3245, R2-ENGINE-3086).

Each of the three routines the registry names Session constructors runs the initialiser that stores 0 in the turn counter `+0xa4c` and clears the registers, so a new mission Session's counter starts at 0, and LOAD then overwrites it with the saved value (R2-ENGINE-3246, R2-ENGINE-760).

In one run of the original (one save, one LOAD, one inn entry) on an original-written Kaarg save holding identity 23, LOAD gave one unit of word 23 with an empty name, the inn entry ran the producer's found arm (the word it searched is not read) and not its build, and SAVE after the visit held the same three units; message 0x49, which makes and names one unit, showed no sender in the immediate scan of EN `allods2.exe` (the calls of its five `push 0x49` rows are unread) (R2-ENGINE-3247, R2-ENGINE-3093).

Runs of the EN original on the open questions give these results. In one launch with one caster, the summon cap pass killed the older of two fresh summons first, and then the summon that reused that kind-5 unit, before the other fresh summon; the list position is not read, and both killed units differ from the survivor in Mind word, maximum health and address (Medium that position decided them) (R2-ENGINE-3270, amending R2-ENGINE-3109 and R2-ENGINE-3108; the kill rule is read in R2-ENGINE-1255). A summon killed by the cap held health -10000 and key 0 after the death stores, and health -10001 with kind byte `+0x13c` 5 at the next ageing entry (R2-ENGINE-3271, amending R2-ENGINE-3205 and R2-ENGINE-3038). Return `L2.15194` lies inside the refresh hook `L2.06233` (R2-ENGINE-3272, amending R2-ENGINE-3202). With the recovery byte poked to 253 (no installed row reaches it, R2-ENGINE-3110), a stored recovery byte of 0 lasted 256 steps and strike to strike took c + 258 steps; the step counts are the lane's reading of a per-step log that is not committed (Medium; the wall-time intervals are) (R2-ENGINE-3273, amending R2-ENGINE-3040 and R2-ENGINE-3110). With the attackers' attack bytes and the hero's water word poked, kind-1 blows were cut by the target's water word to round-half-up(b(100 - w)/100) in 11 of 11 cells (Medium as a formula; amended below by R2-ENGINE-3474), and kind-2 blows of base 4 were not cut at water 0 to 50 (R2-ENGINE-3274, amending R2-ENGINE-3204 and R2-ENGINE-3107). With the hero's Agility poked to 1, a diagonal step at speed 1 kept the zero vector and the cell over 1388 logged steps; the log ends at its ceiling (R2-ENGINE-3275, amending R2-ENGINE-3106). With a living victim's maximum health poked to -5 (the poked case; whether an installed unit reaches the award at H at or below 0 is not censused, R2-ENGINE-3035), a hit pushed a negative X; for a victim kind already in the attacker's list the EN unsigned divide and the cap then paid one level step per hit (six hits), and with no matching entry the amount would subtract (read, Medium) (R2-ENGINE-3276, amending R2-ENGINE-3203 and R2-ENGINE-3035). With the hero's Mind poked from 43 to 10, an award of 12 scaled to 6 in play at control word 0x027f (R2-ENGINE-3277, amending R2-ENGINE-3114 and R2-ENGINE-3042). The data opener returned 0 at start-up once, in one run of one run root, and no later hit followed in that launch; whether a text table is read in another launch, install or edit, and what a cost of -1 on disk does, are Unknown. A cost of -1 poked into memory left mana one above the maximum after the charge; the next cast read mana at the maximum (75 of 75), and the step that lowers it is not probed (Medium) (R2-ENGINE-3278, amending R2-ENGINE-3111 and R2-ENGINE-2255). On a save written after pokes, LOAD gave a movement record equal to the values the lane read at the save (that read is not committed) and both route lists non-empty as saved (the node words were not compared, Medium) (R2-ENGINE-3279, amending R2-ENGINE-3240). With the total `+0x130` poked, LOAD gave the hero's maxima words as saved, and the first change seen, 0.53 s after the first step in rows sampled every 24th step, set them from the saved total (Medium that it is the recompute `L2.00318`) (R2-ENGINE-3280, amending R2-ENGINE-3241). A second EN run on another Kaarg save read the producer's first record word 23, equal to the found unit's `+0x14c`, with no build (consistent with R2-ENGINE-1229) and one unit of word 23 at the save after the visit; that the found arm searched that word is a reading (Medium) (R2-ENGINE-3281, amending R2-ENGINE-3247; R2-ENGINE-1228, R2-ENGINE-3093).

Calls of single EN routines in an oracle process, created suspended and held at the 32-bit loader breakpoint so that its entry point never runs, with no image byte written by the tool, give these results (R2-ENGINE-3470). On recorded inputs the oracle gave the recorded outputs: the award X in 174 of 174 hits (R2-ENGINE-3471), the Mind scale in 235 of 235 hits and the unsigned divide's six quotients with the entry's high word inferred (R2-ENGINE-3472), and the kind-1 cut in 147 of 147 blows (R2-ENGINE-3473). Over grids no run covered, the kind-1 cut is max(0, chop(x(100 - w)/100 + 0.75)), not round-half-up, which fails in the cells with a nonnegative product whose fraction lies in [0.25, 0.5); in the oracle base 10 at water 17 gives 9 (no run blow in such a cell) (R2-ENGINE-3474, amending R2-ENGINE-3274). A magic kind byte 1..5 cuts the kind-2 part by target word `+0xc4`, `+0xc6`, `+0xc8`, `+0xca` or `+0xcc`, and kind byte 0 adds it uncut (R2-ENGINE-3475, amending R2-ENGINE-2920). The first pair is cut by the target byte [`+0xce` + block byte `+0x10`] (R2-ENGINE-478; `+0x10` = 0 in the grid), not by the water word (R2-ENGINE-3476). The award quotient holds over 3224 cells, H = 0 giving 0 and H < 0 giving X <= 1 (R2-ENGINE-3477, amending R2-ENGINE-3035). At control word 0x027f the Mind scale equals the 53-bit model in 25064 of 25064 cells, 113 of which extended precision would change (R2-ENGINE-3478, amending R2-ENGINE-3277 and R2-ENGINE-3114). The divide is unsigned over 904 cells (R2-ENGINE-3479, amending R2-ENGINE-3276). The cap `L2.12321` and the two other routines of the population that dereference the global `L2.00805` fault in that state, and routines that need the C library's per-thread data leave the image (R2-ENGINE-3480). An oracle value is the routine's value in that state; it equals play where the recorded rows agree, and grid values off those rows are Medium for play.

In one run of the EN original on an original-written mission-50 save (one launch, one caster, one hero, one cell where each says so): after a menu LOAD and an in-game LOAD the first recount after the Ok click (return L2.15285, caller unread) ran before any logged hit of the two probed `+0x45` readers `L2.14289` and `L2.14290`; the groups the reset store visited (computer-owned, R2-ENGINE-2393) were reset before any logged reader hit, and the player's group was not separated (Medium; R2-ENGINE-3320); a Retreat saved by the original came back as order 0x16 and the flee body ran again after LOAD (a near hostile not verified; the flee body's choice not read; R2-ENGINE-3321); in one one-cell diagonal move of one hero the route age was cleared once at the re-plan after the order, raised by 1 per actor step and left by the arrival, with no turn probed (R2-ENGINE-3322); a sleeping group member whose health was written to -20 by a memory write standing in for the script action fell at its next actor step and died after the countdown, and its group stayed asleep at two reads within 3 s, a later wake not excluded (R2-ENGINE-3323); the hero poked to RotationSpeed 0 by a memory write faulted on its own first half turn (R2-ENGINE-3324); the range producer, called four times from the cast preparer for one computer caster, returned `+0x12c` with no `+0x78` store run, and whether the unit fought is not recorded (R2-ENGINE-3325); and the table byte of kind 0 (shared by Token, Building, Pointer and Effect) is nonzero for every member kind, with whether a Building reaches the score Unknown (R2-ENGINE-3326). The heal of a programme-19 member (R2-ENGINE-3118) and the other open runs were not made in that launch. These runs amend R2-ENGINE-2980, R2-ENGINE-2996, R2-ENGINE-2999, R2-ENGINE-3002, R2-ENGINE-3004, R2-ENGINE-3014 and R2-ENGINE-3104.

## Inn records, formation byte, mana bound, attack cuts and book IDs in runs (additions)

In runs of the EN original on original-written saves (a poke is a memory write standing in for a game event and is named where it bears on the answer): the Kaarg inn list held one companion word (22) and six words outside 21..30, which each took the arm at `L2.15403`; in the second visit the Human constructor ran six times (the first visit's builds were not counted) and none of the six was serialized, and no word 23 was held (R2-ENGINE-3370, amending R2-ENGINE-3281 and R2-ENGINE-1229). The Player block's `+0x1f` read 2, 2, 1, 2 in town, after mission entry, after the lane set Formation Mode On and after the abort load (the option names are the lane's reading of the dialog, Medium), `+0x20` read 25 and the other 34 bytes 0 (R2-ENGINE-3371, amending R2-ENGINE-3092). Mana raised above the maximum by a poked cost of -1 is lowered by the recompute's store `L2.10754` at its next run (the `new` column of the `rc9a` rows is byte-reversed), and 17 casts in one launch with the unit's `+0x68` nonzero were not charged (R2-ENGINE-3372, amending R2-ENGINE-3278 and R2-ENGINE-2914). With hostile attack bytes and the hero's water word poked, the water word cut attack kind 1 after the spread was drawn (the draw's distribution is Unknown) and kind 2 of element byte 2; kind 2 of element byte 0 and kind 0 were not cut (R2-ENGINE-3373, amending R2-ENGINE-3274). An element whose ID byte was written to 40 was cast and a fault at `L2.15402` followed; the saved file written after the write, loaded, gave an element with ID 40 that was cast and a fault at `L2.13578` followed (faults read from launch logs, not committed: Medium); an element whose ID byte was written to 3 was cast and charged its own cost word, and the spell it shows is not identified; no run reaches an element of ID 40 or 3 by play (R2-ENGINE-3374, amending R2-ENGINE-3245, R2-ENGINE-3280 and R2-ENGINE-3086).

A hired knight's first and second equips (a shield, a Long Bow) each read parameter 14 = 2 of the weapon in hand and the other item left the hands; after the third equip the hands and the bag are in the lane's notes only (Medium; R2-ENGINE-3375, amending R2-ENGINE-3200 and R2-ENGINE-2973). A potion Effect poked to tag 2 with value -5 lowered Body and its modifier byte by 5 for less than 82 s, and a potion whose list count was poked to 0 changed neither (R2-ENGINE-3376, amending R2-ENGINE-3046). With Agility poked to 1, a step with vector (-1, 0) ran its counter `+0xac` from 1 to 255 and cleared, while a walk record read at a zero-vector step re-planned every 33 actor steps until the next order; no committed row shows the hero's cell (R2-ENGINE-3377, amending R2-ENGINE-3275 and R2-ENGINE-3106). After LOAD a walk record read at a zero-vector step equalled the at-save read in nine fields and four `+0x1c8` list entries; the `+0x1e4` list is rebuilt at each re-plan (R2-ENGINE-3378, amending R2-ENGINE-3279). Both addresses where a cast of a written ID 40 faulted lie on the path of ordinary cost-10 casts, 0.25 s apart, nine of ten logged casts before any poke (R2-ENGINE-3379, amending R2-ENGINE-3374 and R2-ENGINE-2807).

In runs of the EN original on mission 50 (original-written saves; every poke is a memory write standing in for a game event and is named here where it bears on the answer): at the ten direct calls of the array reader `L2.03129` the third argument is a caller-held array or a field of `[ebp-0x88]` and none passes the local Player's relation array (Medium: the body of `L2.03129` and the object at `[ebp-0x88]` are unread, a computed call is not excluded), and a poked relation byte reached the local relation word only at the next LOAD (R2-ENGINE-3420, R2-ENGINE-3421; amends R2-ENGINE-3051, R2-ENGINE-3117); the first recount after LOAD is called by the join `L2.02723`, its reset store visits only groups of Players with `+0x2c` nonzero (Medium: the computer flag), and the player's hero groups read active at every inventory after four LOADs and at four reads within 10 s of a health write that read 182 again within 5 s (R2-ENGINE-3422, R2-ENGINE-3423; amends R2-ENGINE-3320; see also R2-ENGINE-3154, R2-ENGINE-3156); a two-cell straight move cleared the route age at the order and at the first cell's end (R2-ENGINE-3425; amends R2-ENGINE-3322); one click on the cell of a druid made hostile by a memory write called the order-3 setter once with (hero, druid), the cursor state not read (R2-ENGINE-3426; amends R2-ENGINE-2974); the range producer returned `+0x12c` at all 300 first logged calls of one launch (12 units, 1.9 s), the four `+0x78` stores had 0 hits in six launches, and a caster in a poked state (health 10, `+0x44` 50, slot 0x17, relation byte) prepared spell 5, not cast, on a hostile hero 6 cells away 18 times in 8.4 s, with `+0x78` not read during that fight (R2-ENGINE-3427; amends R2-ENGINE-3325); the first flee call per hero after a Retreat restored by LOAD took the walk arm for the hero with a hostile made by a poke 6 cells away and went idle for heroes 11 and 12 cells away, while another launch walked for a hero with no hostile within 13 cells, so the list's filter and radius are unread (R2-ENGINE-3428; amends R2-ENGINE-3321); a druid whose slot 0x17 held a poked Heal object of cost 5 (no Teleport booked), with health 10 below `+0x44` 50 by writes and one hostile hero 6 cells away, took the spell arm's idle exit with 0 hits at the Teleport, self-cast, walk and cell-cast sites, and a booked Teleport is not observed (R2-ENGINE-3424, R2-ENGINE-3429; amends R2-ENGINE-3001); a druid made Heal-only by a book write, its group's programme byte written to 2 and then 19, prepared Heal on itself with no target read, and the case with a target is not run (R2-ENGINE-3430; amends R2-ENGINE-3009, R2-ENGINE-3118); key G called Guard A, `+0x38` read 44 for 300 and 10 for 10 in a launch log (Medium, not a committed table) and `+0x2d` read 49 and 14, which fit the first-member tick of R2-ENGINE-3008 without showing that it wrote them (R2-ENGINE-3431; amends R2-ENGINE-3007, R2-ENGINE-3008); both members of a programme-18 pair took one target in one 0.56 s sample, and in a second LOAD with one member dead a member stood 19 cells from the post beyond the radius while the group cells read in the launch log (Medium, not a committed table) read the living members' mean cell, with the cell the leash test reads not read and both members' health written 32 to 1000 (R2-ENGINE-3432; amends R2-ENGINE-3000, R2-ENGINE-3102). Not run: a re-pick after a failed route in a pocket, a guard target no route reaches, a full pickup ring, a second scroll while casting, an attack on a building, a scripted Guard with radius 0.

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

## Support buff checks, books without the mage bit, wiped-group return

The player support planner, read whole in both roots and equal after masking (R2-ENGINE-3550; R2-ENGINE-1200,
R2-ENGINE-1944 and R2-ENGINE-2029 read its first 256, 512 and RU instructions), tests an ally's pending spell ID against 20
(Bless) and its clock gap against 20 only after the admission, range and effect tests, at every ally buff attempt
including the Maximum ones; the test stands after the same attempt's admission call (R2-ENGINE-3550). In RU every
direct path read into the computer offensive choice, heal routine and support choice passes the mage-bit test; a creature
with slot spells and no knownSpells mask prepares spells, on the paths read, only through the attack planner's slot draw
(Medium for the slot creature, R2-ENGINE-3551). In RU a wiped type-10 group returns, by composition (Medium), on the
(e1 x S / 100 + 1)-th container pass after every corpse reaches stage 3 (the 121st for e1 = 120 and S = 100), all members
in one call, each placed by the positioning routine or left unplaced when it returns 0; the EN return tick is Unknown
(R2-ENGINE-3552).

## Kill school, second scroll, cell hits, worn element, neutral area damage and a negative purse (additions)

Kill school (R2-ENGINE-3565, R2-ENGINE-3566, R2-ENGINE-3567, R2-ENGINE-3568): after the hit, the single-target carrier
(an owned caster, `L2.03453`(caster) zero, object byte +0x41 nonzero) and the area occupant (row not 14, the tests of
R2-ENGINE-985 steps 4 to 6 passed) store victim byte +0x48 = the spell id, overwriting the kind the resolver wrote
(amending R2-ENGINE-2533, R2-ENGINE-2534, R2-ENGINE-1826 and R2-ENGINE-1158); on the other branches the kind stays. A
mage's Lightning kill credits Sphere 3 (row 10) and a Blizzard kill Sphere 2 (row 7) (Medium in play); each hit's
payment is the damage object's call of slot +0x6c with the spell id, not the +0x48 store. A mage's blow pays skill 0,
which the award refuses; its kill reads Spells row k for the live element kind k, so kind 0 pays nothing, kinds 1 to 4
Sphere 1 and kind 5 Sphere 2. No instruction in the item code (L2.15650..L2.15651) and no base constructor stores
weapon bytes +0x69..+0x6b by displacement; eight other rows are unclassified, so a plain weapon's kind is what its
allocation leaves (Medium). RU L2.08633 and EN L2.05912 are each the immediate of 17 `mov ecx` instructions (14 before
the row getter); EN L2.08633 is not referenced. That it is the Spells table is Medium.

Second scroll (R2-ENGINE-3569, amending R2-ENGINE-2976): EN, the target form installs the order 0xd setter as the cell
form installs 0xe. EN, each scroll read takes one scroll out and none returns (with no earlier spell at +0x64). EN, a
second read while walking to an out-of-reach target replaces the first cast and loses the first scroll; mana is
unchanged. EN, a second read during the wind-up waits; a third read before the first release makes the third spell
follow the first with mana charged, after the release with no mana; the second spell does not take effect when a third
read replaces its order before it starts (Medium).

Cell hits (R2-ENGINE-3570): the three EN cell getters return record entries +4 (kinds 1 and 2), +8 (kind 3, the
flier) and +0xc (the building). RU, Fire Ball damages the walker and the flier of one cell (Medium; the Fire Ball stage
is RU); a unit two cells wide is in entry +4 of each covered cell and is hit once per covered cell inside the square, at
damage divided by the size byte squared, / 4 for width 2 (Medium; the Fire Ball stage is RU).

Worn element (R2-ENGINE-3571): EN, an armour's fire element survives the armour's removal (Medium); changing the sword
stores 0 in the element slot for a weapon of parameter 5 below 10 and the dagger's equip copies its own bytes. EN, Unit
SAVE and LOAD move the 64-byte block +0xd4 raw. No read routine re-applies the worn items after LOAD (Unknown).

Neutral area damage (R2-ENGINE-3572, reading the copy of R2-ENGINE-1399): EN, Fire Ball's local copy carries the caster
and the block to the resolver; its F = 0 hook sets bit 0 of both relation bytes, and the occupant's later F = 1 hook
changes neither byte and does not increment victim command +0xac (Medium).

Negative purse (R2-ENGINE-3573, R2-ENGINE-3574): EN, the purse adder has no bound. EN, the shop buy (`cmp`, `jge`), the
hand gold drop (`jle`, `jle`) and the client buy response (`test`, `jge`) compare signed; at a purse of -100 a buy
priced 10 is refused by the client and would be refused by the server, and the hand drop is refused. EN, the Undo plaque
(page +0x150, Medium that it holds the purse) is drawn through `%d`.

## Planner slots in combat and a low-health Teleport caster beside dead hostiles (additions)

Planner slots in combat (R2-ENGINE-3585, amending R2-ENGINE-651, R2-ENGINE-1244, R2-ENGINE-1246, R2-ENGINE-1120 and
R2-ENGINE-2695): EN, one computer druid whose Mind (100), slots 5 and 0x1b with thresholds 0x4000 and 0x2000 and
relation bytes were set by memory writes, 4 or 5 cells from its target. Its top-level planner calls, all from the call
site `L2.15708` (placed in the Group mode-18 arm by a registry entry, not read), came every 16 ticks; the druid's group
programme and the planner's other callers were not observed. In each planner level both slots were drawn and the last
slot drawn below its threshold went to the special cast and the preparer; no cast routine probe ran. With no pick, a
Mind draw below 30 called the planner again on the same target and the outer level stored `+8` = 5 (byte `+8` was 8
before the store in 24 of 28 outer levels, 5 in 4); what the druid did after `+8` = 5 is Unknown. A draw of 30 or more
reached the book draw. The path to the store reads no distance to the target, so the same holds in melee reach (Medium;
not run). Medium that a creature whose Mind and slots come from the game's data does the same.

Teleport beside dead hostiles (R2-ENGINE-3586, amending R2-ENGINE-1440, R2-ENGINE-3424, R2-ENGINE-3429, R2-ENGINE-2690,
R2-ENGINE-2691 and R2-ENGINE-3001): EN, a computer druid with a Teleport object made by writes in slot 0x17, health 10
and `+0x44` 50 written, and, by a reading of two scans whose unit rows are not committed, only dead hostile units within
the list radius (10 cells if the byte is 5, Medium). The flee test was called once in each dead-hostile phase and
returned 0; the cause of the few calls is not read. The flee body and its Teleport exit were not reached. The druid
cast Heal on itself once when Heal was booked; "otherwise stood" is read from 0 hits at every probe, not observed. So
the corpses were not in the list the flee test counts. In a control with units made hostile by a write (the planner's
target was the druid itself in 45 of 47 calls; no living enemy of another owner in range) the flee test returned 1 and
the Teleport exit cast Teleport at a cell away from the druid. Medium for a druid at low health by the game's own
`+0x44`.

## Scroll reads during a cast and a worn fire Effect across SAVE and LOAD (additions)

Scroll reads during a cast (R2-ENGINE-3587, amending R2-ENGINE-3569, R2-ENGINE-2976 and R2-ENGINE-1261): EN, a mage
hero reading Scrolls of Stone Missile (a short cast) at a party member; the stack's count was set to 3 by a memory
write before each case; one spell and one target. Each read took one scroll out of the bag; none returned to the
stack. A cast starts in substate 0 of state 0xd, holds substate 5 for 8 ticks and is released on the next tick
(substate 7); the release cleared `+0x64` and `+0x68` for a cast fed by a parked scroll and kept `+0x64` for a book
cast. A second read before the first cast starts left one cast, with the second spell; the first scroll left the bag and
its pointer was overwritten; what became of the item is Medium. A read at the last tick of substate 5 of a scroll-fed
cast did not stop that cast; its release removed the scroll the read parked, and the read's spell then started with
`+0x68` = 0 and was charged (one event). A read after a release started its own cast after the recovery, uncharged.
Reads at earlier ticks of substate 5, during a book cast, two reads inside one wind-up, a long-cast spell and a hostile
target were not run (Unknown).

Worn fire Effect across SAVE and LOAD (R2-ENGINE-3588, amending R2-ENGINE-3571 and R2-ENGINE-2975): EN, a warrior with
a plain sword and a helm whose Effect was set by writes to key 44 (bytes 5 and 10). The helm's equip and its removal
each ran the key-44 arm and wrote the modifier slot 5, 10, 1; blows then carried kind 1 with 5 and 10, with the helm on
and after it came off. After sword to axe (bytes 0) the slot read 0, 0, 0 and blows carried kind 0; the removal and the
equip are not separated. After a SAVE and a LOAD of each state the slot and the blows were unchanged. In five LOADs no
key-44 Effect arm, equip or child start ran on the three heroes (the armour equip was probed at three of them only);
each LOAD equipped items on two other units. A worn robe whose Effect had been set to key 44 while worn stayed
unapplied through a SAVE and a LOAD. Other Effect keys, shield and second hand stay Unknown.

## Key senders, posted list, LOAD join, compile slots, class thresholds and the Group record (additions)

Key P (R2-ENGINE-3605, amending R2-ENGINE-1179): EN, the P sender puts at most one unit id in its 0x13 message, the
first member of the view's list whose dword +0x80 is nonzero and whose +0x1b8 has bit 0 set; the picked speaker's slot
+0x84 then passes its voice field to the sound routine at most once per 3000 ms; its own body names no text routine
(callees unread).

Second fresh pass (EN unless named). The attack order (type 0x19, byte +4 = 3 per R2-ENGINE-3606; kind cell 7 of
L2.01872 is L2.13714, settling R2-ENGINE-2881's cell) moves the ordered units into a new Group from L2.06760, which
settles R2-ENGINE-1198's EN Medium for that routine; L2.04086, reached from L2.05607 per R2-ENGINE-2881, leaves the
programme byte [Group+0x3c]+0x20 at 0 (R2-ENGINE-3810). The Group allocator L2.04046 has 15 direct call sites in 13
routines by registry boundaries (14 if L2.16337 lies outside L2.00160; dword references not scanned); the group tick's
programme cells are 0..5, 17, 18 and 19, with 6..16 on the no-route cell (R2-ENGINE-3811). The dispatcher's one direct
caller takes its record from the receive loop and the decoder, so an L message that reaches the receive loop holds byte
+4 = 1 (R2-ENGINE-3812, narrowing R2-ENGINE-3606 and R2-ENGINE-1198; Medium: transport unread). Displacement 0x54 has
119 stores, widening R2-ENGINE-1943's 114 mov stores; the copy-assign L2.05385 is among the unit writers, and most rows
are not attributed to a routine or class (R2-ENGINE-3813). The P sender, EN and RU, puts at most one id, the first
accepted member with +0x1b8 bit 0 in bucket order (R2-ENGINE-3815, settling R2-ENGINE-3605's RU Unknown). The only
immediate mov of 3 to displacement 0x50 is the order-3 setter's (narrowing R2-ENGINE-937); the first 256 instructions of
the copy-assign copy +0x50, +0x54 and +0x58, and its whole body replaces +0x1c0 and +0x1c4 (R2-ENGINE-1174), so the
routine that left a saved order 3 with target 0 is Unknown (R2-ENGINE-3816). The x component of the away cell is
clamped to 8; for equal fraction bytes of the two units and a y step r (unread) below the remaining fraction, the cell is
the defender's own (R2-ENGINE-3817, Medium). The computer heal routine L2.05314 has no counter test and takes the first
listed wounded unit, as R2-ENGINE-3118 reads; it is called from programme arms at the Group pass cadence (R2-ENGINE-3818,
Medium: arms read in RU, EN by mask). Before its spell switch the apply L2.01692 reads no target life, owner or distance
operand in its first 256 instructions and the first 30 of each of five arms (callees unread, Medium); its only exit is
the slot +0x2c / +0x4c bit 8 test, and it allocates a 0x60-byte object at L2.16433 (R2-ENGINE-3819). Unit SAVE and LOAD
carry the own-weight word +0x8e; the item reference reader L2.14530 calls no equip routine (R2-ENGINE-3820).

Key L (R2-ENGINE-3606, amending R2-ENGINE-1198 and R2-ENGINE-2026): EN, no direct store to message byte +4 appears in
the 15 client senders or the first 120 instructions of the transport (callees and the L sender body unread, Medium); the
command decoder stores +4 = 1 for types 0x12 and 0x13 after the handler read, so the Group build applies to a message
that passes it; a type 0x12 message reaching the dispatcher with +4 below 1 ends at the common end with no action.

Posted list (R2-ENGINE-3607, amending R2-ENGINE-2950): EN, the list's base constructor keeps no pointer to it and no
caller of its slot +8 is found, so by the forms searched a SAVE taken before the next script tick writes no posted
record (Medium).

LOAD join (R2-ENGINE-3608, amending R2-SESSION-486): EN, by a static read (Medium: the mission-save test
`L2.01830` is read as a branch only) a mission save's LOAD calls mission entry with argument 1, which sends 0x04 with
+0xa = 1; the join then skips the party placement and, for a Player with a hero, sends 0xba with all 2,560 bytes of
Player +0x44, a send the join's flag does not test; that the bytes are the loaded ones is Medium (R2-SESSION-486).

Compile slots (R2-ENGINE-3609, amending R2-ENGINE-520): EN, the action compile loop raises its slot counter only after
a successful compile; a failed node is logged and keeps the counter, so the next compiled node takes its slot. When no earlier node failed, a
Pointer whose own node failed therefore holds the next compiled node's slot, or a slot no node filled (Medium:
R2-ENGINE-520 and R2-ENGINE-512 at their grades).

Class thresholds (R2-ENGINE-3610, amending R2-ENGINE-1606 and R2-ENGINE-1795): EN, the setter has one direct call, in
the template loader's tail, and no stored reference; the loader has one direct caller, unit initialisation, which has
nine direct call sites (the five before it and the four at L2.15773..L2.15774 are unread). That a Human hired or created after the mission has
started reaches the setter only while it is constructed is read in RU only (R2-ENGINE-1795, Medium).

Group record (R2-ENGINE-3611, amending R2-ENGINE-2393): EN, the record constructor fills its 0x50 bytes with 0, word
+0x0a included, then stores +8, +9, +0x20 = 0, +0x45 = 1 and +0x4c.

## Session counters, waypoint stage, map-build gate, counter +0xc710, withdraw message byte and Units word +0xe

- The EN server constructor stores Session `+0` = `+4` = 0; LOAD reads both from the save (a new server is Medium,
  R2-ENGINE-3090), so the world-pass and health phases continue from the saved values on that route (R2-ENGINE-3645;
  amends R2-ENGINE-1205 and R2-ENGINE-1209).
- EN displacement scan of `+0xbdea`..`+0xbdfd` (the census of R2-ENGINE-2194): session init and the unreferenced
  `L2.03210` have displacement stores of the stage byte `+0xbded` (a block copy and a pointer store without that
  displacement are not excluded); init and the order-0x18 planner store `+0xbdfc`. The setters of orders 0x18 and 0x19
  have no direct or dword reference in EN (Medium); whether a scene, a map record or a save gives a unit order 0x18 or
  0x19 is not read (Unknown) (R2-ENGINE-3646; amends R2-ENGINE-1896).
- Server `+0x174` is the constructor's 0 at a creator-built start, so the map-build gate skips no row there (Medium);
  LOAD restores the saved value (R2-ENGINE-3648; amends R2-ENGINE-2283 and R2-SESSION-068).
- Session `+0xc710`: base-register operands occur in three instructions per image, its only reader is its own increment;
  absolute, index and block-copy forms are not covered (Medium) (R2-ENGINE-3647).
- Byte `+4` of the type 0x46 withdraw message has no writer in the sender or the EN transport body; its value at receipt
  stays Unknown (R2-ENGINE-3649; amends R2-ENGINE-2026).
- The EN Units template loader clears word `+0xe` and fills the unit from the first matching row through the stat reader
  `L2.02669` (R2-ENGINE-777; R2-ENGINE-3650).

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

## Collect re-search, action 6 reach, HP application arms, invisible filter list, unit list, +0x204, cell event 0x17 bytes and the mana bit

- After a take under order 0x1a the prepared-0xc handler stores state 0 and prepared 0 one call after state 2 (RU read,
  EN masked-equal); the EN executor path with prepared 0 and block `+0x98` = 0 starts no search, and the next search is
  the selector's order-0x1a planner at its next run (group pass; the EN gate is not read; Medium) (R2-ENGINE-3745;
  amends R2-ENGINE-1931).
- Script action 6 calls group methods for p0 1, 2, 3, 4, 5, 10, 11, 14, 15, 17 and 18; the 46 campaign maps per root
  use 1, 3, 4, 5, 10, 11, 14 and 15, loose maps add 2 and 17, none uses 18; action 27 occurs in no campaign script
  (loose maps not counted) and has no switch (R2-ENGINE-3746).
- The EN HP application selects the unit strike by target virtual `+0x2c`, else the structure strike `L2.13737` by
  virtual `+0x34`, else a log; both call `L2.06211` (the unit strike's use is R2-ENGINE-2210's); the RU refusal's
  attacker test is `+0x4c` value 4 (R2-ENGINE-3747, R2-ENGINE-900; amends R2-ENGINE-1125).
- Unit `+0x70` is the list of the last owner attach (a Group for a group join), 0 after a release; the EN invisible
  filter passes it unchecked to the head read, which reads address 4 for 0 (a handler above is not excluded; Medium)
  (R2-ENGINE-3748; amends R2-ENGINE-1879).
- The world pass's slot-5 restoration walks the list at `this+4`, not `[L2.05006]`, the cap pass's list; the kill walker
  removes a unit at state 0x10 from the registry; the identity of `this+4` is Medium (R2-ENGINE-3749, R2-ENGINE-772,
  R2-ENGINE-830; amends R2-ENGINE-3109).
- Unit `+0x204` stores: 15 dword stores in the displacement scan, 4 the Unit's (constructor 0, transfer of actions 19
  and 22 1, LOAD, copy), 11 in routines not read as the Unit's; no store starts at `+0x201..+0x203` (R2-ENGINE-3750;
  amends R2-ENGINE-2755).
- For a cell event 0x17 no read in the 40 after-call windows or the terrain listing takes `+0x35` or `+0x36..+0x37`;
  the writer's direct callers are `L2.06973` and `L2.06981` (R2-ENGINE-3751; amends R2-ENGINE-1777).
- Value 4 of unit `+0x4c` is stored at `L2.05363` for a unit whose `+0x140` is 0 and whose mana word `+0x9c` is nonzero
  (stage `L2.02687`, extents Medium); LOAD restores the saved byte (R2-ENGINE-3752; amends R2-ENGINE-905).

## Trap cell of map 53 and other divergence answers (additions)

- The one action-25 node of `53.alm` (144 x 144, one file in both roots) writes its event on cell (15, 121). That cell is outside the 8-cell ring, its type-1 bit 0x2000 and 0x200 tests are clear, its type-3 byte is 0 and its tile class is 5, and no type-4 element lies within 8 cells, so the build's stores skip it and plane-two bit 0 is clear after the build (Medium: R2-ENGINE-3243 leaves the code after the copy unread and R2-ENGINE-1214 leaves 4 terrain routines unread); that it is still clear when the trigger fires is also Medium (R2-ENGINE-3705).

- A hire that joins the owner list is placed by party placement when the join flag is set (Medium for a campaign hire; the flag in a campaign is unread); Fire is from older claims (R2-ENGINE-3706).

- Command words +0x40 and +0x44 are written through +0x1c4 in 19 EN stores: the class table at template load, the two withdraw-message setters (v = 0, 10 or 30) and the map arm that halves +0x44; the stat reader fills both through a cursor call; no order setter is among them (EN setters unread; Medium) (R2-ENGINE-3707).

- Session +0x74: the creator is called with 2 at both campaign starts, 0 at host start and restart, and app +0x5d8 at one more site; init's store +0x74 = (mode < 2) and the map build's (type-0 dword 0x84 > 1) are older claims' (Medium); the callers of L2.00283 are unread (R2-ENGINE-3708).

- A unit raised by Animate Dead: the arm tail stores no timer, caster field or summon key (the calls are unread); the Unit class award slots +0x68 and +0x6c return at once, so a creature's kill of it pays no experience (Medium); of 27 calls through [reg+0x64], 3 are classified; the victory transition detaches it by class (older claims) (R2-ENGINE-3709).

- After Animate Dead places its unit the EN arm sets +0x1a0 = 1, then calls L2.04536 (id), sets the owner, lists, Group, recount and a send call L2.01056 with mask 0xa31fffff (bodies unread); the corpse's health -10001 and mask-1 send are older claims' (RU), not read in EN (R2-ENGINE-3710).

- A building caster leaves the caster list (Session +0x7c, +0x10) by the structure resolver (a blow or Blizzard on its building) or, among the direct calls found, when the whole list is drained: the victory world clear, and L2.15974 (whose callers are shutdown and the container destructor by registry name); its built Unit casts at most once, with mana 0 and no cooldown (R2-ENGINE-1561, 1740, 1562; Medium) (R2-ENGINE-3711).

- The two type-54 effects of a Teleport release take keys k and k + 1 of client +0xa24 in the 17-bucket effect map; the render draws all effects in bucket order, each chain newest first, after the grid +0x8c units, so, for a person of vtable L2.03340 in state below 2, they are drawn over it (Medium: slot +0x38 call unread, hero's vtable unread) (R2-ENGINE-3712).

- The executor step arm sets +9 = 0 and state 0 only when L2.00491 reports the position idle; the common tail returns at once unless the empty-route flag +0x98 is set, then acts on the order in +0x50; a new order is stored by its setter (Medium), and the step arm runs on until the advance routines store 0x80 in the offset bytes (R2-ENGINE-3713).

- The cast message 0x86 carries the caster id (type 0x8b with its cell in place of the id when the caster has class word 0), the spell ID 2n+8, the target id and the delay, and no power; a computer mage draws among the book slots 1..28 that its mana pays, with flag +0xa clear (uniform at divisor 0x8000, Medium) (R2-ENGINE-3714).

## Stone Curse on structures, empty book choice, strike term, Darkness on the client, character writer sites, New Character values, Shop and Inn records, failed Shop leave and the HP -50 return (additions)

- EN point apply of Stone Curse on a Building or a Pointer: the `+0x34` arm calls attach `L2.00481`; the bit-8 test is
  skipped because `+0x2c` is 0, and the recompute through vtable `+0x58` returns at once (R2-ENGINE-3725).
- EN offensive book choice `L2.04141` returns 0 when no non-defensive book spell of ids 1..28 is affordable, and the
  planner then stores prepared order 5 toward the target (R2-ENGINE-3726, restating R2-ENGINE-1490; the order's execution is not read, Medium; amends R2-ENGINE-902).
- EN wind-up: the strike term is 0 at distance d <= 1, else (d*256+128)/200, added to byte `+0x134` only outside
  states 13 and 14; a mage in state 3 with a weapon Spell turns to state 13 at substate 0 and casts it through `L2.05342` when the
  count ends (R2-ENGINE-3727; amends R2-ENGINE-1763).
- EN hosted game, Darkness: the expiry in the actor step of update t+15 resends sight word `+0xa4`; the pump of the same
  scheduler step stores it at client object `+0x10a` (Medium), the client holds the base value for one update in 16
  (inference: one client tick per update); the fog refresh re-stamps from it only on a 32nd client tick or after a cell change (R2-ENGINE-3728; amends
  R2-ENGINE-1534).
- EN character writer `L2.08323`: item move, hand gold drop, Shop buy, Shop sell, join and the use of an item whose name
  holds one of four short substrings write when GetTickCount minus owner `+0xa74` exceeds 15000, as does the
  experience award with a nonzero amount; the owner hero's death and the phase-12 disconnect pass write with no time
  test (R2-ENGINE-3729, High for the guards, Medium for the event names of arms 0x22 and 0x48, the award and +0xa50; amends R2-SESSION-671).
- EN New Character Accept in a fresh process: E `+0x18` = 0, E `+0x1c` = 0, A `+0x2d` = the chosen face (R2-ENGINE-5226), skill experience T(20) =
  5727 at the chosen skill and T(10) = 1593 at skill 5 (Medium), D bytes 0..2 = 0 by zero fill (R2-ENGINE-3730 [A +0x2d partially retracted, R2-ENGINE-5226]; amends
  R2-SESSION-670 and R2-SESSION-672).
- RU dedicated server: a Shop entry builds four 0x76 shelf records; an Inn entry builds a 0x76 record with argument 9 (the
  reward list) or a 0xbc offer record (the posting is not read); the client sends one 0x3a request when the Inn page closes, with dword `+0xe`
  the chosen entry, -1 or `0xaaaaaaaa` (R2-ENGINE-3731; amends R2-ENGINE-536 and R2-ENGINE-1912).
- EN Shop buy and sell: the writer runs after the deal (Medium that the deal precedes the write) when the 15000 ms gap on owner `+0xa74` has passed; it stores the
  whole hero and stamps `+0xa74`, one timer for all nine writer sites (R2-ENGINE-3732).
- EN Shop leave, hosted map: when the placement fails at radius 0 and 3, `L2.01848` returns 0 after a log line sent only in app
  mode 3; the leave ignores it (Medium: the hero then stays off the map); the shop selector (Medium that `L2.00602` is it) only sets bit 1 of app `+0x404`, so the
  session tick runs on while the page is open (R2-ENGINE-3733; amends R2-ENGINE-2636).
- EN owner hero at HP -50: no raise is read on the paths named (Medium: writers of `+0x94` acting at health 0 or below are not excluded); the request arm, the Space arm and the result tick accept HP <= -40;
  a phase-15 pass sets owner `+0x40` = 2 and a later phase-15 pass with the request stored returns the hero, 16 or more
  session ticks on (R2-ENGINE-3734; amends R2-ENGINE-1908).

## Defend step-away, Teleport stand-down, cast without a route, Heal slots, facing stores, generator, difficulty builders and hire placement (additions)

- Defend step-away: the clamped cell goes to the EN walk start `L2.05544`; for a unit centred in its cell, a cell at
  distance class 0 returns with no search or store, so a defender on the clamp line stays by the code read (Medium;
  no run of the original made); the executor runs from the actor step each count, the planner when the selector runs,
  for a member of an active programme-0 group (R2-ENGINE-2590, Medium; membership of a player-owned unit is not read)
  (R2-ENGINE-3685; amends R2-ENGINE-1929 and R2-ENGINE-1931).
- After a Teleport stand-down (order 0xc, prepared `+8` = 0, command `+0x50` = 0, `+0xc` still the old hostile), of the
  routes read the idle planner of selector cell 0xc gives the mage a hostile again; the selector is reached through
  the wrapper, which runs 1 to 16 counts later for a member of an active programme-0 group (Medium); for a player-owned
  mage no read route to the selector is shown, and two EN runs with a player hero show the idle planner entered
  without the wrapper (R2-ENGINE-3686; amends R2-ENGINE-2954).
- A prepared cast of byte 8 or 9 with no route: in the 256 instructions of the approach read, an empty route list
  stores `+0x98` = 1; the tail keeps order 0xd or 0xe, stores `+8` = 0 and re-picks; no cast initialiser is called in
  the window read; the cast is prepared again at a selector run for a member of an active programme-0 group (Medium)
  (R2-ENGINE-3687; amends R2-ENGINE-1962).
- The computer Heal candidates come from the area list, which reads cell record slot `+4` only (R2-ENGINE-2690); the EN
  filter `L2.07099` has no kind test and only removes, so a movement-type-3 unit (slot `+8`) is not listed unless held
  at `+4` (Medium) (R2-ENGINE-3688; amends R2-ENGINE-1245).
- The direct callers of the EN Unit constructor `L2.03160` (8) and the Human constructors `L2.00214` (22) and
  `L2.00233` (3) reach unit initialisation; the other constructors and the stores of the vtables are not censused; the
  apply routine calls it at four sites, after two default constructions in the same routine (the object at each site
  is not read); the 16 movement-block `+0`/`+1` stores lie in 11 routines, 9 outside initialisation and the step, and
  which runs before a unit's first step is Medium (R2-ENGINE-3689; amends R2-ENGINE-3610).
- Difficulty scaling truncates through `__ftol` in the map actor builder, the client map build and an arm of the
  client dispatcher; of 4 readers found by one scan form only the map actor builder tests Session `+0x74`; the
  stores to `+0x74` read are the server constructor, init and the map build, with no store census (R2-ENGINE-3690;
  amends R2-ENGINE-1002 and R2-ENGINE-2651).
- The generator's per-thread state starts at 1 (Medium); the three direct srand callers read in EN `allods2.exe` take
  a clock value (indirect calls, `a2server.exe` and `Scenario.dll` not searched); the EN draw forms are 0..n, 1..n and
  the `[this]`-divisor forms, and 39 direct core calls apply their own forms (R2-ENGINE-3691; amends R2-ENGINE-1989 and
  R2-ENGINE-2830).
- A campaign hire is created without a cell; the join's party placement at the party radius after the hero is the
  route read, and other placers are not excluded; the Fire bodies read delete no actor (Medium) (R2-ENGINE-3692).

## Map inn quest kinds and the server shop fill (additions)

This page cites R2-ENGINE-536, R2-ENGINE-2365 and R2-ENGINE-2368, which R2-ENGINE-3785 and R2-ENGINE-3786 narrow; no read in this experiment ties this machine to map inn offers. The twelve RU offer classes of the ten generator blocks return kinds 2, 1, 3, 11, 12, 4, 8/9/10, 13, 6 and 5; none of the twelve returns kind 7 (Medium as an absence in the program; no census of other classes; R2-ENGINE-3785). Their event slots queue finish on event 4 (kinds 1, 2, 11), event 5 (kinds 3, 12), events 8 to 10 or event 15 as tests on the arguments (High); the meanings kill, group's destruction and owner's last member lost are Medium; kind 11 queues failure under event 6 and kind 12 under event 11, whose meaning is unread (R2-ENGINE-3786). The RU dedicated server fills a Shop from [helper +0x94] +0x70 when Session +0x74 is set (the client's Shop 11b record, Medium for the server; R2-ENGINE-3788); the arguments of the fill body name no hero, player or level, and its callees `L2.16331`, `L2.16332`, `L2.16329` and the rest of `L2.16330` past 256 instructions are unread (Medium).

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

This page cites R2-ENGINE-536, R2-ENGINE-2341, R2-ENGINE-2342, R2-ENGINE-2368, R2-ENGINE-2369, R2-ENGINE-3731, R2-ENGINE-3785 and R2-ENGINE-3786, which R2-ENGINE-3850 to R2-ENGINE-3856 narrow; no read ties this machine to map inn offers. RU Inn blocks 3, 4, 5, 7, 8 and 9 store their targets, second fields, thresholds and rewards as R2-ENGINE-3850 and R2-ENGINE-3851 state; the Inn's periodic checks send events 8 to 11 (units of classes 0x52, 0x59, 0x45 brought within radius 4 get word +0x94 = -50 (hit points: Medium); a kind-12 group within the radius fails its quest; R2-ENGINE-3852); the kill tail sends event 5 for a group's last member and credits the owner of the dying unit's +0x40 object of class 0x21..0x3f (Medium as the killer; R2-ENGINE-3853). Rewards per block are tabulated in R2-ENGINE-3854; the EN reward box, the one-cell choice and the RU applier in R2-ENGINE-3855; offer pictures and quest.txt sections in R2-ENGINE-3856. R2-ENGINE-3838, the ledger card before these claims, is not narrowed by these reads.

This page cites R2-ENGINE-2342 and R2-ENGINE-2369, which R2-ENGINE-3890 to R2-ENGINE-3892 narrow. The Inn reward
list's last entry, when the builder makes it, is a copy of a worn weapon, shield or armour piece of unit `[P +0x38]`
with its first effect value raised (R2-ENGINE-3890). Taking it equips the copy on the requesting unit through item slot
+0x38; EN keeps it when a piece was displaced and the equip was accepted, RU only when the displaced piece carries
dword `+0x54`; slot +0x3c removes it on an empty slot (EN) or when nothing marked was displaced (RU), and a refused EN
equip returns the copy, which is deleted, leaving the unit as before (R2-ENGINE-3891). A unit change record with mask L2.11538 follows, and on the RU undo path
message 0x92 code 5 (R2-ENGINE-3892).

This page cites R2-ENGINE-536, R2-ENGINE-2634, R2-ENGINE-3005, R2-ENGINE-3850, R2-ENGINE-3851, R2-ENGINE-3854 and R2-ENGINE-3855,
which R2-ENGINE-3900 to R2-ENGINE-3904 narrow. Inn block 1 counts the units of every player with `+0x2c` set per class
word and level byte, with no owner, hostility or distance test, draws one key and then N by that key's count; N is never
bounded by the count, so the hunt can ask for more kills than the key's count at generation (R2-ENGINE-3900,
Medium on what follows). L, the Chebyshev cell
distance and block 8's structure of the candidate player, whose class must derive from the Inn class record, are read
(R2-ENGINE-3901); the conditions of blocks 1 to 10 are tabulated on the quest page (R2-ENGINE-3902). The reward box draws
frame 0 of the gold picture (`money.16a`, Medium) in a gold cell, entry 0x2e in an experience cell and entry 0x163 on the chosen cell
(R2-ENGINE-3903); text pool entry n is `main.txt` row n (Medium: the pool is empty before the
start-up load only if nothing earlier fills it) (R2-ENGINE-3904).

Second-game multiplayer screen controls. An enabled base button requests sound entry 2 at the mouse press and none at
the release or on Enter or its hotkey; a button with bit 1 clear requests no sound and posts nothing on press, release
or the Enter and hotkey arms; its painter calls the remap `L2.03082` with 3 over its rectangle (Medium that this darkens
it), and the caption takes the other colour in the arm where +0x64 is 0 (R2-ENGINE-3933). On the Inn right panel (EN;
RU Medium), pressing Exit requests `SFX\Out.wav`; outside campaign mode (Medium), releasing About quest requests
`SFX\Talk.wav` when offers or rewards are listed; Get has no direct call of the play routine (R2-ENGINE-3930). Once
drawn (page +0x110 nonzero), a plaque's picture and caption style change only with press and hover; the caption text
depends on the page state (R2-ENGINE-3931). On panel +0x78 of the EN character page (the multiplayer page: Medium),
the presses of Accept, Delete and Cancel request Click_Ok, Delete and Undo, Rename's release requests Rename, and its
painter compares no row (R2-ENGINE-3932). The EN builders `L2.16933`, `L2.16934` and `L2.16935` create base buttons
with the listed commands; child 0xa of view `L2.08707` is disabled while its +0x68 is 0, and which screens and buttons
the owner's names denote is Unknown (R2-ENGINE-3934). These claims amend R2-ENGINE-246, R2-ENGINE-1304,
R2-ENGINE-1306, R2-ENGINE-1844, R2-ENGINE-1845 [mode names partially retracted, R2-ENGINE-5220 and R2-ENGINE-5288], R2-ENGINE-1852 and R2-ENGINE-2759.

## Area spell cells, cell byte and route cost (additions)

An area register or unregister writes the cell record's kind slot, recounts the slots into record byte +2 and refreshes
the cell (R2-ENGINE-3950). The refresh sets the cell byte P0 to (b << 2n) & 0xff for terrain byte b and n slots, every
nonzero slot counting (the layer test returns 1), and a Wall of Earth slot ORs 5 into both planes (R2-ENGINE-3951; the
refresh of R2-ENGINE-1214 so narrowed). The kind-1 cell term of the step speed returns P0 >> 2 and stores it back for a
record whose byte +2 is nonzero (R2-ENGINE-3952; the cells R2-ENGINE-1471 left open, Medium for +2 as the slot count).
Plane bit 0x10 of Wall of Fire and Fire Ball cells: no rel32 or dword reference to its clearer or getter, and no route
mask holds it (R2-ENGINE-3953, Medium). No area row carries a `speed` Effect; if the step start has refreshed both cells
and each term is read once, one area keeps the kind-1 speed for b below 64 and two overlapping lower it (R2-ENGINE-3954,
Medium; the refresh order when another object holds the entry is unread; one unit's order: R2-ENGINE-3991). Wall of Earth closes
the cell to kinds 1 and 2, a later writer of the plane values of R2-ENGINE-1805; the other areas change only the cell
byte P0 in the route search read, raising kind 1's route cost while the shifted byte stands; readers of the plane bytes through the plane getters are read (R2-ENGINE-3994; direct readers are not in that scan), and there is no AI-only area test among the direct references of the slot
readers and the P0 helpers (R2-ENGINE-3955, Medium).

Inn reward list order and the writers of unit byte +0x4b. The builder (RU and EN) appends, in this order, one
element of each of the two generator bags, a named item, a spell item when the hero passes `L2.00044`, a potion,
gold, training, the ally when made and the enchant copy when made; the builder body reads no quest kind, so in the traversed listing the kind acts only
through the reward value (High for the order of the traversed listing, Medium for completeness and for the EN conditions; R2-ENGINE-3970; R2-ENGINE-943 amended: one element of each bag enters the list). By the page test read, entries
0x161 and 0x162 (`Upgrade`, `magic`) are drawn in an item cell after a 0xfffd..0xffff element, which in the builder's order is the enchant copy only; the cell as shown is not observed
(R2-ENGINE-3971, Medium: the list reaches the page in this order). Unit byte +0x4b, the byte the hunt key carries,
is 1 after the RU initializer; when the unit's name is nonempty the Units template loader's reader then stores the row's parameter there (Medium; the no-argument constructor keeps 1); map load gives Humans
the Humans face with bit 0x80 when row parameter 0x12 is set and clears bits 6..7 of units whose `+0x14c` is 21..23;
an Outpost respawn copies the template's byte (R2-ENGINE-3973). The store census over both roots is Medium
(R2-ENGINE-3972); the RU start entry store `L2.17141` is unread, and the EN side is R2-SESSION-514 (section A `+0x2d` to unit byte `+0x4b`, High).

Inn left panel target picture: for a quest of kind 3 or 12 the Inn left painter draws the picture of the first CUnit
of client +0x9d0, in walk order, whose +0x1e0 equals quest +0x14 (R2-ENGINE-4120; Medium that these carry the group
number); kinds 1, 4 and 11 draw the object keyed by +0x14, kind 2 a type picture, the other kinds none in this painter
(R2-ENGINE-4121). No read ties these pictures to this machine's state. This narrows R2-ENGINE-246's Unknown on the
left painter's portrait join for the non-campaign branch.

Runs of the EN original settle the walk and route statements for a kind-1 unit. One Poison Cloud or one Darkness
(cloud-shaped, from a poked element) left the cell terms, the step speed and the advances equal to the same cells'
plain walk (b 6 to 8); Poison Cloud with Darkness on one cell gave the term 4b (24 at b = 6, one cast); its one step
between two overlap cells took speed 4 and 128 advances, where plain steps of the run took speed 8 to 23 and 12 to 52
advances; no control walks those cells, so the speed effect is Medium (R2-ENGINE-3990). The step speed reads each cell
term once per call, and every read in the runs followed refreshes of its cell (R2-ENGINE-3991; an entry held by
another unit is not run). A walk ordered across a registered Poison Cloud or Wall of Earth went round its cells
where the same order without the area went straight (R2-ENGINE-3992, Medium). Wall of Earth registered 5 by 2 cells
of a 5 by 5 square; cast with the click on a standing hero's cell, its registered rows did not cover the hero's cell,
and the hero walked away (R2-ENGINE-3993, Medium). Through the plane getters only the two footprint tests read the bits
Wall of Earth sets; direct readers are not in that scan. A Wall of Earth cell refuses kinds 1 and 2 in the footprint
tests, and no 0x40 or 0x80 test changes (R2-ENGINE-3994; Medium for the callers' roles and for what they do with a
refusal). Each of 18 areas stayed registered 5.6 to 5.9 s (R2-ENGINE-3995). These runs amend R2-ENGINE-3954 and
R2-ENGINE-3955.

Divergence reads, fresh pass 3 (EN unless named). Order 0xb at its post with an empty picker list (5 cells, Medium)
runs the idle planner, which takes the nearest unit within range from two lists and otherwise calls the idle wrapper:
a mage with owner +0x2c nonzero prepares Heal (prepared 8, target, spell 0x18) on itself when below full health, else
the first wounded member of the area list in list order, and a mage with owner +0x2c zero runs the support choice
(R2-ENGINE-4080). The locators L2.01733 and L2.02842 read as EN addresses are an instruction interior and int3
padding; the published claims cite them as RU routines (R2-ENGINE-4081, Medium). 21 setters in the 23 windows read
store unit +0x50 through their argument, with orders 1, 2, 3, 4, 8, 0xa..0xf, 0x11 and 0x16..0x1b, 4 of them on one
branch; the table matches bases eax..edx only; the stop chain and the reset store command +0x50 (R2-ENGINE-4082). A
save holding order 0x17 under programme 0x13 resumes that route after LOAD by the bodies read (R2-ENGINE-4083,
Medium). An Outpost respawn runs its +0xb8 action once, after the member loop; the executor dispatches the action's
operation over 39 cells (R2-ENGINE-4084). Equip with parameter 5 of 10 or more copies word +0xa8 into +0xe6 and
clears +0xb6, and 11 and 12 also add to the elemental slot; +0xe6 has four writes, in the Effect apply, the equip and
the removal (R2-ENGINE-4085). Outpost and Inn slot 2 reaches Building Serialize only: their own words are not written
by these serializer bodies; the Outpost half repeats R2-SESSION-635 (R2-ENGINE-4086). Base word +0x18 holds player
bits, tested and set by three base methods and zeroed at LOAD (R2-ENGINE-4087). No access to the relation matrix
compares with 0x45, 0x46 or 70 within 8 instructions of each site (callers' bounds unread); a row index of 70 reaches
Session +0xbbe8 (R2-ENGINE-4088). A unit saved in recovery resumes its count after LOAD and ends it at the r-th actor
step (R2-ENGINE-4089, Medium). A lured group member walks back to the post its last order 0xb setter stored, if no
other write to command word +0 replaces it (R2-ENGINE-4090, Medium). Human 'Igles' of `game0057.sav` takes Humans
element 5 for +0x3c after LOAD (R2-ENGINE-4091, Medium).

## EN reads: Summon, placement, the caster key, building casters, the owner named Self, bit 8 and duration words

- The EN Summon arm names its creature `Squirrel`, `Turtle` or `Foot_Animated` by a 1..3 draw and appends `.` and
  the level digit for levels 2 to 4; init matches the Units row by that name, so the row is chosen by name.
  — R2-ENGINE-4040, narrowing R2-ENGINE-2790
- The EN placement search tests each cell for a row of 12 or more while Session +0x74 is set, then for a free
  footprint on plane flag 0 and then flag 1. — R2-ENGINE-4041
- Every unit built through the EN constructor `L2.03160` gets caster key +0x148 = 0 from init (High); that a
  LOAD-rebuilt summon is uncounted holds only if LOAD uses the factory and no later store sets the key (Medium).
  — R2-ENGINE-4042, narrowing R2-ENGINE-1256
- The EN resolver that removes a building's casters has two direct callers (byte scan of `E8`/`E9` and dwords), the structure strike and Blizzard's
  damage object; a script kill (action 26) leaves the records and lethal Fire Ball removes them (RU, Medium); hits per turn stay Unknown. — R2-ENGINE-4043
- The EN owner lookup returns the first owner whose name string equals the key through `L2.04058` (read as an
  exact strcmp, Medium), else 0. — R2-ENGINE-4044
- The setter sets bit 8 on a unit it is called on (five direct call sites); the clearers read are the three
  re-entry routines; that no other store clears the bit is Medium (R2-ENGINE-3836).
  — R2-ENGINE-4045
- The EN fill rules keep the low 16 bits of the 1.025-law duration, so a stored duration above 65535 wraps
  (Shield from P 216 with R2-ENGINE-032's RU duration value 20; the EN slot value was not read; P 216 is above
  the P 170 ceiling of the normal domain, R2-ENGINE-020); the consumer, and so a later clamp, stays unread.
  — R2-ENGINE-4046

## Cast router arms, killer fields, kill-list helpers and the support candidate list (additions)

- The EN and RU cast routers are equal arm by arm in the call/push/compare/add/return skeleton of the windows read; the
  RU arms of ids 2, 3, 6 and 7 add one call that passes the router's second argument to a list at `+0xa68`, which the EN
  arm bodies do not make (the EN builder they call clears and tests `+0xa68` itself); the arm of id 0x17 stores nothing
  in either root (R2-ENGINE-4020). The two largest non-equal blocks of R2-ENGINE-2177 are the bodies of the RU id-2 arm
  and the EN id-3 arm, and the router difference of R2-ENGINE-1944 is, in the call/push/compare/add/return skeleton,
  these RU-only calls.
- EN command `+0xac` has one store through a command-block load, the relation helper's count; unit `+0x54` = 0x10 is
  stored by the two immediate stores and the unit copy; two increments of an unidentified record and values computed
  more than 8 instructions before are not excluded (Medium) (R2-ENGINE-4021; amends R2-ENGINE-1943).
- EN unit `+0x40` and `+0x48` are written by zeroing, copy, LOAD, the resolver, the carrier, the area pass, Drain Life
  and the kill pass; a Drain Life hit that takes health stores the caster and the spell ID (R2-ENGINE-4022).
- EN slot `+0x68`: a non-mage killer with a nonzero spell ID leaves before the award and the kill-list update, which
  narrows R2-ENGINE-1157; no bound test on the row index; the row's content past the table is Unknown (R2-ENGINE-4023).
- The EN kill-list helpers start the list empty, free it, resize on a store past the count and move the tail on
  removal; the unit SAV transfer bodies read hold no explicit `+0x1a8` transfer (Medium) (R2-ENGINE-4024; amends
  R2-ENGINE-1172 and R2-ENGINE-3531).
- On a missed or absorbed EN unit strike, in the windows read, the resolver still sets the victim's killer field when
  the attacker has a row and an owner; no victim `+0x44` store in them (callees unread: Medium) (R2-ENGINE-4025).
- The EN support candidate passes test one cell per unit, its anchor, so a 2x2 unit enters the grid pass once; when
  `+0xa68` is empty the builder refills `+0xa64` from `+0xa88` with no cell test (R2-ENGINE-4026).

Guard setters, command +0x16 stores, effect children, order 12, death sack and shop leave (EN). The Guard A and
Guard B setters call `L2.00441` on each member and store programme 1 or 0x12, the centre and the radius bytes; the
constructors leave a scriptless map unit at programme 0 and post 0; the first later writer is Unknown, and saved
mission-10 files hold programme 18 and a nonzero post (R2-ENGINE-4100, Medium). Among the byte and word stores over
command word +0x16 the constructor's 0xffdc is the one command write read; `L2.17490` stays a candidate because it is
the same word-register store as the RU stamp and its routine is unread; `L2.17509`, `L2.17510`, `L2.17511` and
`L2.17512` are stores of an unidentified local object and are not excluded; `L2.17505` and `L2.17507` are
constructors of other objects; `L2.17513` and `L2.17514` change stack bytes; 605 dword rows at +0x14, 414 of them
stores, are not classified (R2-ENGINE-4101). When the decremented countdown is 0 or below, a loaded transport with a
null first child hands its second child to the effect list with no null test, and the point apply calls its payload
and target with no null test (R2-ENGINE-4102, Medium for play; whether a loaded nested reference can be null is
Unknown, `L2.03455` unread; amends R2-ENGINE-660). Unit +0x50 = 12 has one immediate store, in `L2.02686`, reached
from the stand-down, the programme-3 setter and the call site `L2.13067`; the party placement at the mission entry writes the 12 of the new game's
hero (R2-ENGINE-5850); Player +0x10 comes from the join (R2-ENGINE-4103). A dying EN hero's sack takes the
carried items, +0x78 and +0x74 when present, Human slots 1 to 12 and the rolled item when the roll applies, in that
order, and a sack of 1024 or more items takes no bag (R2-ENGINE-4104; Medium; the RU order carried to EN by masked
equality). A won mission's transition runs the shop's deal leave `L2.00830`, which removes the hero's deal from the
shop's list and calls its virtual +4 with 1, without the undo (Medium); what that call does to items is Unknown
(R2-ENGINE-4105; amends R2-ENGINE-1590 and R2-ENGINE-2339).

## Order 0x18 and 0x19 writers, the evacuation planner's return, selector callers, executor relocation and the pick-up cell (additions)

In EN a write census of displacements 0x4d..0x50 finds two immediate stores of 0x18 or 0x19 at unit +0x50, the
setters `L2.08871` and `L2.08872`, and neither setter has a rel32 or dword reference in EN or RU; 42 register stores
are not classified, so that no unit receives these orders in play is Medium (R2-ENGINE-4060, amending R2-ENGINE-1926).
The order 0x18 planner (EN `L2.08843`, RU `L2.02864`, equal after masking) clears command +9 from 0xff to 0 on the
alert path and when no waypoint walk is taken; both clears end in the call to `L2.08868`, whose eax the planner
returns, and the walk path returns 1 without a walk or a clear when +9 is 0xff (R2-ENGINE-4061, amending
R2-ENGINE-554). The footprint refresh `L2.03569` stores movement word +0x80 by mode (0 the key, 1 the own cell, 2
zero); the reset reaches it through a wrapper with mode 1, so action 6 selectors 1 and 18 leave each reset member's
+0x80 at its own cell and the routine's own stores include no member byte (callees unread) (R2-ENGINE-4062, amending R2-ENGINE-2191). Selector 1 has three
direct callers and selector 18 four; only the record dispatch passes a radius from a byte, the message, spell, respawn
and build callers pass 0 (R2-ENGINE-4063). With +9 = 0 the EN executor moves a centred unit to cell +0xb0, clears
+0xb0, then runs the prepared dispatch (R2-ENGINE-4064). The EN pick-up ring search tests the centre cell with the
record test alone (map flag 0x20, keyed record dword +0x10 nonzero) and the ring cells with the footprint test too
(R2-ENGINE-4065, amending R2-ENGINE-3011 and R2-ENGINE-2508).

## Fog gate, unfilled action slots, writer calls, skill lookup, join refusals, Curse attach, clone price and pack count (additions)

Fog stamp: an object stamps on viewer P's client only if P's word for the owner Q has 0x08, which the server sets when
M[Q][P] has 0x10 or M[P][Q] has 0x08; units also need +0x184 below 3 (R2-ENGINE-648). The walk's centre budget is
(sx(+0x10a) sar 1) + 64, so a sight byte that wrapped to 0x80..0xfe stamps no centre cell, and 0xff stamps at most the
centre block on level ground, only when the low byte is at least 130; ring cells of such a walk are positive only where
the ground falls by at least 193 height units on an axis (byte 0x80..0xfe) or 66 (byte 0xff) (R2-ENGINE-4130; Medium
that a wrapped byte reaches +0x10a and that +0x3f50 is 7 in play). This settles R2-ENGINE-3051's element indexing.

Compiled action slots: a new record of the action array has operation word 0, so a Pointer whose slot no node filled
runs the Bad instant arm when the array is fresh (Medium that the array is fresh); a reused array keeps the earlier
record, and a failed node's parameter writes stay in the first unfilled slot (R2-ENGINE-4131; RU sizer masked-equal,
RU record clears unread).

Shop deals: the EN buy and sell arms test no result and call the character writer only when more than 15000 ms passed
since owner +0xa74, which the Player constructor sets to 0 (Medium for the store census) (R2-ENGINE-4132; Medium that
a writer pass reaches the disk). Skill lookup: if no other store reaches the dword past the table (Medium: no indexed
store searched), experience at or above T(149) gives the value T(149) (R2-ENGINE-4133). The RU join's refusals 0xe and
0xf send the English join texts of R2-ENGINE-1842 (37 and 35 characters), and RU repeats the test in a second block
unless L2.17625 returns 4 (R2-ENGINE-4134; Medium that the second block serves a matched Player).

Curse: the row-28 Effect (mark 64) goes to PointEffect, whose tick calls the payload's +0x3c only under the target
tests of R2-ENGINE-4102, and that +0x3c is attach is Medium, so a 0x88 carries mark 64 when the tick reaches the
Effect; the RU helpers behind marks 56, 60 and 64 have the EN shape (Medium: RU `ftol`, call targets and the sine and
cosine constants unread) (R2-ENGINE-4135). Death items: a plain clone keeps its candidate's price and takes the
[min, max] test (R2-ENGINE-4136). Pack transfers: the 1024 limit counts list nodes, one per item object (RU read; the EN
getter is unread, Medium), and the giver's items stay in its old pack, which no field read holds (R2-ENGINE-4137).

## Editor readings of script operations and map contents

Checks 3, 6, 7, 15 and 16 measure the Chebyshev distance max(|dx|, |dy|) of two byte cells in EN and RU (255 for dead:
state +0x54 = 16); RU checks 6, 7, 15 and 16 rest on masked pairs (Medium). Check 27 needs both fraction bytes at 0x80,
read as a unit on the centre of the cell, and compares x and y on the low byte (Medium) (R2-ENGINE-4150, which amends
R2-ENGINE-2562, R2-ENGINE-2175 and R2-ENGINE-2194). When a unit's byte +8 is 5 from the attack planner `L2.03461`
(called by the order-3 stubs and other callers), its +0xc is the attack target and check 9 returns dword +8 of that
target, a unit's map id (High in EN, Medium in RU; Medium for other writers of 5) (R2-ENGINE-4151, which amends
R2-ENGINE-1315 and R2-ENGINE-1923). Check 14 is 1 when a ground sack lies on the cell (Medium) (R2-ENGINE-4152). Order
0x11 approaches its target above the range byte, steps to the away cell below distance 2 and runs the idle planner
between; order 0xc runs the idle planner (R2-ENGINE-4153, which amends R2-ENGINE-1923); the RU callees, the second
argument as U, the idle planner's effect and the programme 4 and 5 effects are Medium. Action 38 walks the global actor
collection's list: in an EN map load the units of each Player list whose byte +0x4c lacks bit 8; RU load and other
appenders unread (Medium) (R2-ENGINE-4154, which amends R2-ENGINE-1747). Building word +0x42 (also written by the
Outpost respawn), action 1's counters (no reader found in the forms searched, Medium), action 7's formation mode (EN
values) and action 31's Outpost countdown are named in R2-ENGINE-4155; the unit record's name, speaker, gold and drop
fields have no reader found (Medium), map talk by instant 2 and the EN one-map party are composed in R2-ENGINE-4156.

## Mission frame paint layers

One idle message 0x402 paints the mission frame in the stack order of app
+0xcc: the view's own children, the view render, then the minimap, order, hero
and information panels, each repainting only its own rectangle when the UI word
allows it; a window appended to the stack later paints over them
(R2-ENGINE-4175). A window paints its children in ascending list index (High); the
list helpers `L2.00797`, `L2.03558` and `L2.03557` are unread, so that a later
append paints on top and that no depth field exists hold for the body of
`L2.00579` only (Medium; R2-ENGINE-4177). After the
unit passes the render clears map spans per cell, fills beside two view
children, draws a 16-pixel strip at the view's right edge, updates a timed
list, draws the message log and two toggled boxes, paints the view's children
and presents (R2-ENGINE-4176, which amends R2-ENGINE-933). The message log is a
text list from (8,8) down, drawn before the view's children; Enter appends the
input line to the view, so it paints after the log (R2-ENGINE-4178, which
amends R2-ENGINE-1178). The tips popup is view child 0x10 at (10,20)-(370,188);
the objectives window is a box pushed on the stack; they share the paint
routine `L2.00578` and the box paints above. The render that would repaint the
tips panel does not run while the box is open; the panel's own 0x402 answer is
unread (Medium). What the multiplayer QUESTS panel is remains Unknown
(R2-ENGINE-4179). The in-game menu is a box pushed on the stack: the push
remaps the screen once, and while the UI word is not 1 (bit 8, or bit 0x8000
for the box [app+0x3c8]) the render and the four panel 0x402 cases do not
repaint; the view children's 0x402 answers are unread (R2-ENGINE-4180). Each present, when app +0xbc is
nonzero and `[L2.00624]` is 0, draws the pointer and its hover help into the
presented rectangle; among the windows read only boxes pushed after the panel
container paint above the panels, and other appenders to the stack are not
counted (Medium; R2-ENGINE-4181). Ten pairs
of EN and RU bodies are equal line by line after address masking except
displacements; the render is equal in call count and kind (call targets masked)
plus one RU import call. In the arms read the application mode changes the log
origin and one box, the hero panel's gate takes UI word 1, 3 or 5, and the
order does not change (R2-ENGINE-4182). The RU server imports
DirectDrawCreate; its idle sends 0x402 to the stack when +0x418 bit 0 is clear
and app +0xbc is nonzero, except in mode 3 with a connection global set, where
it calls the unread `L2.08733`. That these routines are the client's is Medium
(registry pairing, none read); its mode and what it paints are Unknown
(R2-ENGINE-4183).

## Group targeting, invisible detection and wake-up (additions)

In EN the distance `L2.06209` is the Chebyshev gap between two footprints' edges in whole cells, truncated, plus 1,
from fine positions and size bytes (R2-ENGINE-4415). Of six load-and-test sites of unit `+0x144` bit 0x1000 in five
routines, the hostile filter, the support filter and the support lists keep an invisible unit only when any unit of the
reference unit's group list is within that unit's own command byte `+0x71` by this distance (Medium that the list is
the group and the byte a detection range); the support lists also keep a unit of relation 2; the caster pick drops
every invisible unit of the other side with no distance; the mage chain's two tests are buff choices (R2-ENGINE-4416).
No such test lies in the EN `allods2.exe` attack-order path read: a member whose `L2.04954` score for the target is not
0xffffff keeps order 3 on it, one scoring 0xffffff is stood down; the planner's callees, `a2server.exe` and the client
hover are not read (Medium, R2-ENGINE-4417).

The guard and idle scorer `L2.04954` measures cells by `L2.03524`, takes the member's range r from the range producer
(the selected payable book spell's range byte when command `+0x78` is nonzero, else weapon reach `+0x12c`), ranks a
candidate beyond r at d - r + 1 without rejecting it (for r at most 1 the distance stays d), and adds 0x7f (floor 1)
for a candidate with bit 0x40000, effect id 18 (R2-ENGINE-4418). For a computer-owned member no writer of `+0x78` is
shown to run, so the weapon reach is the range used in the code and runs read (Medium, R2-ENGINE-4418). That effect id
18 is Stone Curse is Medium; a Stone-Cursed candidate then costs half a cell of distance in this scorer and nothing in
the programme-3 scorer (Medium, R2-ENGINE-4419). The EN assignment gives every member the first strictly least score
below 0xffffff; its body reads no old target, state or health, while the scorer it calls reads the member's range,
kind, size and Mind word (R2-ENGINE-4420). Group sight builds one list for the whole group from every member's sight, a
computer member's remembered attacker cell and the invisible rule above, with the relation test against the first
member; when no living hostile is listed, the bodies of list `+0xa88` are moved in (R2-ENGINE-4421). In the Guard A
and Guard B assignment path no other rule sends an unassigned member to its attacker (Medium, bounded by the census of
the writers of command `+0x20`; R2-ENGINE-4420, R2-ENGINE-4421); the guard-programme range clause of R2-ENGINE-3000
and R2-ENGINE-3102 is amended there.

The EN idle planner takes the least edge distance within its range r (a kind-3 candidate, a flier by name only, counts
one cell farther for a unit not of kind 3), then the least turn among equally near candidates (the later on a tie),
skips candidates the preference table excludes, and walks the bodies list only when the living walk leaves no choice,
so it takes bodies only when no living candidate is in range (R2-ENGINE-4422). The re-pick after a failed route calls
no `L2.04954` or `L2.06224`, and its two bodies read hold no preference-table operand or kind term; four callees are
unread (Medium); it takes bodies only when no live candidate remains (R2-ENGINE-4423). A Guard A member without a
target takes no away walk (it walks to its post when away from it); a hurt Guard B member without a target walks to the
away cell at the first group pass under 10 ticks after the hit, and the next pass re-decides (R2-ENGINE-4424).

The EN recount runs the activity producer over collection `+0x1610` and the `+0x38` actor of every owner with `+0x2c` =
0 whose `+0x38` is nonzero, with no state, health or class test in the recount; no store at displacement 0x1610 is
found, so the collection's members stay Unknown (R2-ENGINE-4425). In RU, with Session `+0x74` set (the one-map mode,
Medium), a computer-owned attacker's blow on a unit of a `+0x2c` = 0 owner skips the hit hook at call site `L2.05048`
(no hit memory, no relation change); on the 46 campaign maps and in EN the hook is called; other maps and the other RU
call sites are not read (R2-ENGINE-4426; the block R2-ENGINE-753 and R2-ENGINE-1148 left unread).

## Movement and path additions

Closed cells. For a kind-2 mover (mask 0x44), cells of plane value 5 (type-3 scenery) and building cells whose `+0x64`
bit is set are closed in both route planes; plane two rests on the copy of R2-ENGINE-3243 (Medium). A LOAD takes
scenery cells from the scenario map and building cells from the saved bytes; RU `R2.0171` equals EN after masking. A
standing Wall of Earth ORs 5 into both planes and is saved with them (R2-ENGINE-4390, High / Medium; R2-ENGINE-3955).

Mask setter. The mask byte is set from the unit by the setter EN `L2.04909` / RU `L2.04908`. A byte scan of every
executable section finds 2 rel32 calls in EN and 3 in RU, no jump and no dword. Only RU calls it in the unit copy
`L2.00106`. The EN copy replaces the block at `+0x1c0` (R2-ENGINE-1174), whose constructor stores 0x41
(R2-ENGINE-809), and no setter call follows in the copy. RU `L2.18396` is a byte-scan row with no listing
(R2-ENGINE-4401, High / Medium / Unknown; it narrows the setter of R2-ENGINE-809 and amends R2-ENGINE-1174).

Local route. When an unobstructed step arrives at the next cell's centre, the whole local list is emptied, so no
further cell of it is reused. A step that was not taken is reused while route age `+0x78` is at most 32
(R2-ENGINE-4391, High / Medium; the EN list clear is Medium).

Route notice. A failed full search sends code 1 (message 0x92, to every client) when the stand-in is 2 or more cells
from a goal cell without a building entry, or 3 or more from one with an entry (R2-ENGINE-4392, High / Medium / Unknown;
it narrows R2-ENGINE-2316). In both clients text 0x81 is shown only when the flag is nonzero; the flag's one store
follows the `-trace` substring test, and a store through a computed pointer is not excluded (R2-ENGINE-4399,
High / Medium). Whether the player sees or hears anything else is Unknown.

Terrain cost. In EN and RU `allods2.exe`, step-cost bytes come from `data/map.reg` through ten getter reads with
compiled per-key defaults. No map field carries a cost in the readers found (Medium). A missing key gives its default,
and tile class 0xff gives 255. `a2server.exe` is unread, and tile groups 13..15 are Unknown (R2-ENGINE-4393,
High / Medium / Unknown).

Waiting. EN wait decision `L2.08468`:
- An occupant with health 1 or more is tested for the cell centre (`L2.00491`).
- A centred occupant with command byte 1 or 4 holds the requester, unless the requester's command `+0xa` is that cell.
- An occupant off the centre holds the requester, unless the requester's block `+6` is that cell.

(R2-ENGINE-4394, High / Medium; it narrows R2-ENGINE-1762.)

Zero cost. Kind 1's step divisor is ((t + t') & 0xff) >> 1. A zero divisor (the byte sum t + t' is 0 or 1; terms 1
and 1 give divisor 1) is replaced by 8 before the signed division, and the speed is clamped to 1..63, so no zero
divisor reaches the division. The step takes at least 5 advances (Medium) (R2-ENGINE-4395, High / Medium).

Fog between refreshes. The unit update calls the stamp-if-moved slot `+0x44` on its idle path and at its stepping
tail. No direct branch leaves the path and no `ret` lies inside; the two switches' targets are not followed one by one
(Medium). A unit is stamped on a pass where both pixel offsets stand at a cell centre and its cell differs from that of
its last stamp; whether a walking unit's offsets equal 0x10 on a pass is Unknown (R2-ENGINE-4396,
High / Medium / Unknown; R2-ENGINE-4398, High / Medium / Unknown; they narrow R2-ENGINE-643).

Pickup. With several party members selected, the EN P arm `L2.14053` and click arm `L2.14050` give the order (0x1a
from P, order 2 from the click) only to the last listed id's unit. It searches rings around its own cell, and if it
finds no sack it stands (order 0xc). The other found units join the Group (`L2.04535`, `L2.01842` unread) and get no
order from these arms; other callers of the setter are not censused (R2-ENGINE-4397, High / Medium / Unknown;
R2-ENGINE-4400, High / Medium for RU).

## Script triggers, trace, purse, actions 2, 27 and 29, and price wrap (additions)

Trigger compile: the latch-skip flag is stored only inside a complete condition row, so a trigger whose first left ID
is nonzero and which has no complete row compiles with an empty condition list and flag 0; it passes and runs its
actions on every runner call (once per script tick: Medium) (R2-ENGINE-4292, amending R2-ENGINE-1316 and
R2-ENGINE-893). The trace line goes out only for a trigger with a nonzero compiled flag and carries the trigger index
and the dwords +0xc of its condition and action lists (R2-ENGINE-4293, amending R2-ENGINE-3085; Medium that +0xc is
the count).

Checks: the RU `a2server.exe` check switch and its 27 bodies equal the RU client's under the address mask, so no check
in either image tests that a unit left a recorded cell (R2-ENGINE-4291, amending R2-ENGINE-2563; Medium for the
negative).

Purse: Player +0x3c is a dword that the EN shop buy and hand gold drop compare signed. Action 23 adds its amount with a
32-bit add and no compare, so a take beyond the purse leaves it negative (R2-ENGINE-4294). A sale credit adds the low
dword of the truncated q x P x 0.5 + 0.5 with no compare, so a purse carried past 2^31 - 1 wraps negative
(R2-ENGINE-4298, amending R2-ENGINE-267). The EN hand gold drop anchors on the head unit of the sender Player's unit
list with no state or off-map test; an empty list drops nothing and keeps the purse (R2-ENGINE-4290, amending
R2-ENGINE-2981; EN only; Medium for when a dead unit leaves the list and for the owner's list after a unit leaves the
map).

Actions: action 2 sends one event record with key 0, which the EN queue applies to every element of its list (Medium
that they are the players; RU queue unread) (R2-ENGINE-4295). Action 29 sets the time word of every one of the six
slots (as effect layers: Medium) whose word +0xc equals p2, with no stop after the first (R2-ENGINE-4296, amending
R2-ENGINE-1749). Action 27 tests neither state +0x54 nor the off-map bit in the bodies read (callees unread: Medium);
an accepted move ends in the stand-down, which sets +0x54 to 0 and order 0xc, and a unit whose owner +0x2c is nonzero
then gets Guard 0xb (R2-ENGINE-4297, amending R2-ENGINE-1700).

Prices: the enchantment surcharge is narrowed to its low 32 bits and added in 32 bits before the signed cap at
19999999, so a total past 2^31 - 1 wraps and a wrapped negative total stays below the cap (R2-ENGINE-4299, amending
R2-ENGINE-2336 and R2-ENGINE-1366).

## Scroll orders, structure use, book use, weapon cast and Heal target (additions)

A scroll order given through the point and target senders to several selected units sends one record per selected
object whose dword +0x20 has the slot's bit, each listing that object alone with an index into its own carried list;
the server takes the scroll from that unit's own bag (Medium: +0xd0 as the copy of the unit's bag), so each such unit
reads one scroll and casts. With an item selected in the open inventory one record goes, for that unit alone; the
slot-release sender walks them too. With a scroll armed from the pack and several units chosen the bit asked for is that of the scroll's spell number,
not of its place in the book. They agree for spells 1, 2, 3, 4 and 11: the first chosen carrier is sent the armed place, whatever he has there, and
each later one his own scroll; for the others carriers of another spell are asked for (High) (R2-ENGINE-4315, amending R2-ENGINE-3116 and R2-ENGINE-2809; Medium
for the bit and list fields). The server arm tests no class, and the cast routine charges a mage only when no item is at +0x68 and
returns early for a non-mage only when that item is its worn weapon, so in the bodies read neither pays for a scroll;
whether a non-mage gets a scroll bit is Unknown (R2-ENGINE-4319). The item-cast order also takes a bag weapon whose
first Effect is castSpell; at the release the kind getter gives (word +0x40 >> 8) & 0xf, not 0xe for a weapon, so the
weapon is not destroyed, +0x68 is cleared and, in the bodies read, the weapon is not put back in the bag or the hands
(R2-ENGINE-4318, amending R2-ENGINE-1261, R2-ENGINE-3047 and R2-ENGINE-3727). Direct use of a one-spell book for a known spell teaches nothing. The book is
torn down and passed to L2.07040 by L2.07016 (R2-ENGINE-4317, amending R2-ENGINE-3112, R2-ENGINE-1229, R2-ENGINE-1230,
R2-ENGINE-3370 and R2-SESSION-563; Medium for L2.07040 as the heap release on the direct use path).

Structure use (order 0xf) walks to range 1, 2 or 3 of the footprint's least corner plus (0, 0), (1, 1) or (2, 2) by
byte +0x60. State 15 then uses the first building in list order whose least corner is within a larger axis difference
of 2 of (x - 1, y - 1) for switches and altars, and of the unit's own cell for wells; a unit that stops in the column
east or the row south of the 3 by 3 Magic Well 3 finds no well (R2-ENGINE-4316, amending R2-ENGINE-518 and
R2-ENGINE-1695; Medium for the cell where the approach stops, the list order and the least corner). A non-mage at a
charged Magic Well 3 spends a use and gets min(mana + 100, maximum) mana, nothing at a maximum of 0 (R2-ENGINE-4320;
Medium). Heal takes a target at health -9 or above when the relation row does not refuse it and only when its +0x98 is
nonzero; a mage's mana is taken when the cast starts, before the Heal arm can refuse, and no read body returns it
(R2-ENGINE-4321; Medium).

## Hit away cell, Guard escape goal, column walkers, held goal cell, Darkness and Fire Ball hostility, group patrol (additions)

Hit away cell: the EN hook takes the vector from attacker to victim in fine coordinates, scales it so its larger axis
is 10, adds it to the victim's whole cell bytes, truncates each sum toward zero and stores (y << 8) + x with no clamp:
a sum below 0 borrows from the y byte, one above 255 carries, and one between the map's extent and 255 is stored as it
is (R2-ENGINE-4340, amending R2-ENGINE-1491). The Guard's escape step hands that word unchanged to the walk setter; no
clamp stands in the instructions read; the route search does not clamp it either: a goal
past the east or south extent gives a route to a stand-in cell or none (R2-ENGINE-5798; R2-ENGINE-4341, amending R2-ENGINE-883 and R2-ENGINE-3006).

Column walkers: the EN routine `L2.08845`, which the scans of R2-ENGINE-2194 find no reference to, runs the guard
planner and, with nothing prepared, walks to its destination word, replaced by x 100 when the destination is west of
x 85 and the unit west of x 72, by x 70 when the destination is east of x 85 and the unit east of x 98, y drawn from 60
and 70 (R2-ENGINE-4342, amending R2-ENGINE-1896). The order 0x19 walker heads to (91, 79); past x 88 it takes order 4 to
(82, 47), whose arm attacks the head of the picker list around its own cell when the list is not empty and otherwise
walks on (R2-ENGINE-4343, amending R2-ENGINE-1923). High for the bodies; Medium that order 0x19 is the evacuation walk.
In EN runs over six saved states of missions 20 to 50 no unit held order 0x18 or 0x19 and neither setter, planner
nor `L2.08845` ran; the mission with the evacuation scene was not found (R2-ENGINE-4512, which amends R2-ENGINE-4343
and R2-ENGINE-4342). Five more EN launches over missions 10, 31, 41, 42, 43, 52 and 60 and the won 20 and 50 found
no order 0x18 or 0x19 in 10032 unit-record rows; mission 51, whose briefing describes an escape, was
played to its end later in one run, camps killed by code, and gave neither order (R2-ENGINE-4515, which amends R2-ENGINE-4512). Whether a unit receives order 0x19 in a mission not run is
Unknown.

Held goal cell: no read path stores the attack order for a move onto the cell of an adjacent hostile. A player's hero
strikes that hostile all the same: programme 4 calls the idle planner for him while order 1 stands (EN, one fighter). The walk ends in order
0xc when no hostile holds the goal (R2-ENGINE-4344, amending R2-ENGINE-2974; R2-ENGINE-3686).

Neutral hostility: a Darkness pulse turns the caster's side at once; the victim's side turns only on a pulse with the
victim's count `+0xac` above 10, health below the maximum halved and truncated, or state 0x10, and each such pulse adds
1 to the count (R2-ENGINE-4345). An attributed Fire Ball turns both sides at the first occupant it is applied to,
through the resolver's F = 0 hook, hit or miss, with no area gate, as R2-ENGINE-3572 reads it; the unattributed case is
open between two readings (R2-ENGINE-4346).

Group patrol: the only shared-point body found, programme 17, moves its point on when all members are within 9 cells
or after 50 ticks, by no enemy condition in the bodies read; members without waypoints walk to the shared point; no
Druid-specific body was found in the population of R2-ENGINE-1895 (R2-ENGINE-4347). In an EN run of mission 50
(the Druid mission by the owner's save labels, Medium) a Player-5 group of 14 stood under programme 18 until a script
trigger that follows the heroes' conversation, then took programme 5 toward a fixed point that did not change;
programme 17 had 0 hits in launches 1 and 2 (R2-ENGINE-4511, which amends R2-ENGINE-4347). A second run repeated it; the won state and the starts of missions 52
and 60 held programmes 0, 3, 4 and 18 only, a player's move order made a programme 4 group with the clicked cell as
its point after the lane's own move clicks, and programme 17 had 0 hits over 71.05 minutes wall clock in the mission states
run (R2-ENGINE-4514, which amends R2-ENGINE-4511). The Druid patrol in a later phase or another mission is Unknown.

## Hero maxima, refill divisor, award cap, server gametype, blow terms, skill LOAD, resistance ceiling, hero loss and skill 5

An EN hero's maximum HP takes its experience term from the stored total +0x130,
as maximum mana does and as both RU terms do (R2-ENGINE-4260). The mana refill
divides by the period word +0x9e with no test and no exception frame of its
own: a unit with health above 0, state not 0x10, mana below a positive maximum
and period 0 reaches the unguarded divide (R2-ENGINE-4261, which amends
R2-ENGINE-1207). In an EN run under the harness's debugger with the period set to 0 by a memory write the divide
faulted and the process ended with code 0xC0000094; no handler resumed under the
debugger (R2-ENGINE-4510, which amends R2-ENGINE-4261). No branch of the three filters read resumes after the divide
fault code: the C runtime filter has no entry for the divide code, and the top-level filters of both images act on a
C++ record; the fault is followed by a C++ throw whose source is unread, which `L2.18985` answers with a return of 1
after an unread callee and `D2.00321` with an unread callee; installation, load order and the frames above the fault
are unread, and so is the system's handling after that (R2-ENGINE-4513, which amends R2-ENGINE-4510). The dedicated server's
award cap equals the client's: at most the gap to the next level, divided by 5
when Session +0x74 is set (R2-ENGINE-4262, which amends R2-ENGINE-2170 on the
entry test and R2-ENGINE-1909 on the threshold routine). The server's `srv.cfg` key gametype sets the mode dword to 0,
1, 2 or 3, read as cooperative, deathmatch, teamplay and arena (Medium: compare
helper unread; R2-ENGINE-4270); with the dword nonzero the server award pays
nothing (R2-ENGINE-4262). In modes 1 and 2 the server resolver multiplies by 4
the first pair of an attacker with the Bless bit whose virtual +0x30 is
nonzero, before the Bless and Curse draws, and the apply case of the Bless and
Curse selectors stores word +0x40, the value those draws compare, as 0
(R2-ENGINE-4263; Medium for the names). In the same modes the spell apply
multiplies a blessed caster's Spell base and spread bytes by 4 in 8 bits
(R2-ENGINE-4264). In the bodies read this is on RU `a2server.exe` only: the
client resolvers, strikes and applies have no such test; an EN dedicated
server is unread (R2-ENGINE-4264, R2-ENGINE-5610). In the six weapon-blow bodies read
there is no owner `+0x2c` term and no target field read as a circle; absorption
+0xc0 is subtracted before the damage-kind cut (R2-ENGINE-4265; Medium over
other damage routes). The Unit serializer moves the skill and base words raw;
no call of the level-from-experience routine was found in the LOAD routines
(Medium; R2-ENGINE-4266). For equal Spirit every unit on the Human recompute
has one resistance ceiling, min(trunc(Spirit/2) + 70, 100), with no school,
class or sex term (R2-ENGINE-4267). The result tick sends failure reason 2 once
the main character's byte +0x13c is above 0, which the first actor step at
health 0 or below sets, so the hero is lost at the first tick after its fall,
during the fall countdown (Medium for the composition; R2-ENGINE-4268). A new
hero's skill 5 is half the trained level, 10, when another skill is trained
(R2-ENGINE-4269).

## Save tail, character-file server handling, Hall rows, casters, Selection scalars and hotkey cells (additions)

Document markers: LOAD reads both 0xBADFACE1 dwords into one local and compares neither, then reads the 400-byte
trailer, in the load arms of the three routines read (EN and RU `allods2.exe`, RU `a2server.exe`) (R2-SESSION-774,
amending R2-SESSION-018). Hall rows (EN): the row array's size setter leaves exactly the requested count, keeping the
rows below the old size, so, with R2-SESSION-663 (Medium), a LOAD leaves the file's rows; by direct references in EN and
RU `allods2.exe` no second adder caller is found (R2-SESSION-666, Medium); the RU `a2server.exe` adder-shaped entry has
an unread caller (R2-ENGINE-4200, amending R2-ENGINE-2567, R2-ENGINE-2620, R2-SESSION-663 and R2-SESSION-666). Casters
(EN): the third append site is the read arm of a dword-list serializer reached only through its table slot, and the
script compiler makes no direct call of the append, so an empty saved caster list stays empty on the paths read; which
list the serializer's class is stays Medium (R2-ENGINE-4201, amending R2-ENGINE-2565). Selection: a single REG scalar
gives one word, the low byte of its value, so a scalar v selects the object keyed v & 0xff; other types reach a throw
(R2-ENGINE-4202, amending R2-ENGINE-3420 and R2-ENGINE-614). Hotkey cells (EN): built by the list object constructor,
whose callers are not scanned; in the displacement census no New Game, mission start or town entry routine writes them;
that a binding persists across missions and towns until a LOAD, a section-C character load or a key assignment is
Medium (R2-SESSION-779, amending R2-SESSION-598 and R2-SESSION-662).

Server character files: the RU `a2server.exe` own-file loader, with no caller found, returns 0 above 0xffff bytes; the EN
in-process server reads the whole file into the record with no compare, and its loader copies a dword length
(R2-SESSION-775, amending R2-ENGINE-2631; the next object starts 65,538 bytes after the payload, R2-ENGINE-5612). EN `allods2.exe` keeps a lock file `chr\<name>\lockflag`; no lock field
is read in the loaders read. The EN own-file join refuses while the file exists and writes it after the load attempt,
even when the character file failed to open; the disconnect pass deletes it for each player it removes; the map-load
clear deletes it when its first line equals a string whose content is unread; the RU `a2server.exe` loader tests none
(R2-SESSION-776, amending R2-ENGINE-2630 and R2-SESSION-671). A+0x2f bit 0 (EN) has two readers in a bit-0 load census,
the join submit (set: statistics packet 0x48, which carries no file items; clear: upload) and the Esc write; the EN
server loader does not read it (R2-SESSION-777, amending R2-SESSION-514; Medium). The character list's owner key app
+0x3d8 (EN) is, by the store in the client handler (R2-ENGINE-5231), the dword of message 0xe, or 0 by two other stores; the
message's dword comes from a zero-fill global with no direct store (R2-SESSION-778, amending R2-ENGINE-1840 and
R2-ENGINE-2794; Medium for the value 0).

## Inn reward, quest and shop gates

- **Ally reward.** In one EN and one RU `allods2.exe` and one RU `a2server.exe` (chooser and gate bodies), the chooser
  walks the Units rows and skips an empty name, a name containing ".5", typeID outside 0x40..0x62, typeID 0x52 or 0x59,
  and typeID 0x45 with face 1. There is no other name test in the bodies read; the RU and a2server name helpers are
  unread (Medium) (R2-ENGINE-4230). The chooser keeps the first row with the highest XPvalue above 1 and at most its
  argument, which is R / 16 in the EN builder; 70 Units rows can win at some R. The ally entry is built only when the
  group holds no unsummoned unit above -10 health of a chooser type (R2-ENGINE-4231). Both amend R2-ENGINE-2369.
- **Quest class gates.** The kind 2 gate accepts typeID 0x52..0x62, the highest undead row type included; the two later
  gates accept 0x52..0x63, adding the necromancer rows (R2-ENGINE-4232).
- **Potion and privileged bypass.** The stat potion needs experience sum +0x130 above 18,000,000 and R at least
  1,000,000, or the owner-flag test (+0xa78 above 0x32). That test also passes the zero-R exit and the enchant gate
  (count at least 4 and R at least 1,000,000), not the per-candidate tests. Whether a multiplayer session can set the
  flag is Medium (R2-ENGINE-4233).
- **Enchant step near the maximum.** The RU cases with caps 0x14, 8, 8, 5 and 8 take L = M - value capped by the cap,
  negative above M. The RU cap-1 case and every EN case skip a piece at or above M, and an EN step can pass M by up to
  cap - 1. The effect of a negative step on the piece is Medium (R2-ENGINE-4234, which amends R2-ENGINE-3890).
- **Item capacity on read.** `allods2.exe` sets +0x50 when the effect sum exceeds 1.5 x capacity, MagicItems kind
  exempt, and its reader writes no effect value. `a2server.exe` lowers the first effect value while capacity is below
  0, except for items on which `L2.17845` returns 1; those items take the tag-2 cap of 3 instead. What `L2.17845`
  selects is Unknown (R2-ENGINE-4235).
- **Shop selector.** When [this+0x5d8] is not 2, building kinds 0x22..0x23, 0x5d..0x5f and 0x69..0x6b set trade pages
  1, 2 and 3. For kinds 0x24..0x5c and 0x60..0x68 the routine stores no page, so the page they open is Unknown
  (R2-ENGINE-4236).
- **Outpost respawn.** The unit assignment copies +0x194..+0x19c from its source, and the respawn sets group
  +0x48/+0x4c from the Outpost. The flag fields that the Inn kill and intercept blocks test are kept; the other tests of
  those blocks are unread for a respawned group (Medium, R2-ENGINE-4237).
- **Shop refresh.** While Session +0x74 is nonzero, at each Session +0 multiple of 180 the shop request count +8 rises.
  The fill runs only when +8 is above 0 and +4 is 0; otherwise the request waits (R2-ENGINE-4238).

## Session diplomacy, default relations, autosave, reseed, multiplayer sacks and update masks

The EN diplomacy page builds one row per non-null client Player in `+0x9b8`
whose `+0x34` bit 0 is clear; no instruction of the row builder compares the
slot with the local Player, so the own Player gets a row when it is listed and
its `+0x34` bit 0 is clear (its own bit 0 is unread; the dialog may drop rows
later in the unread `L2.18653`). What `+0x34` bit 0 marks is Unknown
(R2-ENGINE-4440, which amends R2-ENGINE-3117: the skip it calls bit 1 is the
test `and 1`; the 0x96 join of item 3 is not re-read and its bit number is
open). The EN in-process server's arm of message type 0x45 stores, for the
Player P named by message word +5 and each Player Q, word[Q +4] AND 0x17 into
M[P][Q] and updates the vision words; the arm's window loads neither
`[L2.00805]` (Session `+0x74`) nor `[L2.01089]`, while the dispatcher before it
and the page opener `L2.18652` are unread (Medium), and the RU `a2server.exe`
arm is unread (R2-ENGINE-4441).

Pairs the map roster does not fill start with the join's values from the
default bytes 1, 1, 0, 0: 1 both ways (bit 0, the hostility bit of R2-ENGINE-302
and R2-ENGINE-982) when exactly one of M[n][0] and M[i][0] is zero, else 0; no
decoded base-register store at Session `+0xa8bc`..`+0xa8bf` was found in EN
`allods2.exe` or RU `a2server.exe` (Medium: a store through the matrix object
pointer, an absolute store and a string or copy routine are outside the sweep;
R2-ENGINE-2652 item 4, R2-ENGINE-4441 and script action 10 name later writers;
R2-ENGINE-4442, which amends R2-ENGINE-2073). In the RU `a2server.exe`
admission `L2.18637`, when Session `+0x74` and the second argument are nonzero
and `[L2.01089]` is 0 or 3, the routine copies rows 2..15 and stores 0x12, and
in mode 0 sets to 0 the pairs with entries whose `+0x2c` is 0; mode 2 (reached
from both paths) stores 0x12 toward one named entry and 1 toward another; an
earlier mode 3 test at `L2.18638` is unread, and the window read ends before
the routine returns (R2-ENGINE-4443, which amends R2-ENGINE-2073).

On the EN client, in unit arm `L2.00138` when app `+0x5d8` is not 2 and unit
`+0x1b8` has 0x20, a record mask holding any of 0x1f00 (Medium: bits
0x100..0x1000 read as `+0x240`..`+0x250`) calls the timed check `L2.18636`,
which compares GetTickCount against `this+0x110` (stored from `timeGetTime`)
and calls the character writer `L2.06536` only when more than 15,000 ms passed;
under the same unit-arm conditions a mask with any of 0x22100000 calls
`L2.06536`, and message 0x67 calls `L2.06536` when `L2.04502` returns nonzero;
the writer is skipped in mode 2 (R2-ENGINE-1854). R2-ENGINE-2170 reads a second
timed save in the award tail (X nonzero, Session `+0x74` set, GetTickCount
above 15,000). Among the E8 rel32 candidates of `L2.06536` (byte scan, not
decoded; indirect calls not covered) none saves on time alone (Medium;
R2-ENGINE-4444, which amends R2-ENGINE-1854).

The RU `a2server.exe` routine `L2.18643` (registry pair of the EN map-load
method) calls `L2.18644` (which calls `srand`) as the first call after
`L2.18702` before its first compare, narrowing R2-ENGINE-2568; that `L2.18644`
reads `timeGetTime` and that every map load reaches `L2.18643` (callers unread)
are Medium (R2-ENGINE-4449, R2-ENGINE-2568).

With Session `+0x74` nonzero (Medium: multiplayer, R2-ENGINE-2286,
R2-ENGINE-1912), the EN pass `L2.07004` removes each object with `+0x44` = 0,
in list order, while the list count (`L2.18678`, calling unread `L2.18679`) is
above trunc(W/2), and after the pass adds one random sack when `L2.00939(0x14)`
is 0 (one of 21 values) and the count is below trunc(W/2), drawing gold
rand(0..400) + 100 when `L2.08465` returns 0. The caller `L2.18684` is unread
(list identity Medium, cadence Unknown), and the E8 rel32 call census (five
candidates for `L2.09685`, including the gold-drop arm `L2.13926` and
`L2.13927` of R2-ENGINE-2981; three for `L2.08463`) is a non-decoded byte scan
(Medium; R2-ENGINE-4446, which amends R2-ENGINE-2508 and R2-ENGINE-1230). In RU
`a2server.exe` `L2.18685`, with Session `+0x74` nonzero, the cull limit is
`L2.18641()` (W/2) divided by 8 when `[L2.01089]` is
nonzero; game type 0 (cooperative: Medium, R2-ENGINE-1909) compares the count
with `L2.18641()` and calls `L2.18642(1)`; nonzero types call `L2.06985`
(SuperScroll sacks) when the count is below W/2/8 (R2-ENGINE-4447,
R2-ENGINE-5621).

No hurt-self command is found among the 24 chat texts, the six Alt-key cases
and the searched case-sensitive ASCII substrings (`'hurt'` in EN `allods2.exe`
and RU `a2server.exe`, `'Hurt'` in EN `allods2.exe` only, `'uicide'` in EN
`allods2.exe` and RU `a2server.exe`; UTF-16, resource strings, RU `allods2.exe`
and commands chosen by number are not searched or censused; Medium;
R2-ENGINE-4448).

The EN unit update to a recipient that does not own the unit masks a Human
unit with `0xc0c000fb` (R2-ENGINE-1240 and R2-ENGINE-2652, High, EN and RU),
which clears among others the bits 0x4 and 0x100..0x1000 (field per bit
Medium, EN); a hero (type word 0x21..0x3f) is not masked when `[L2.01066]` is
zero or its owner's relation byte toward the recipient has 0x10, and the sender
tail past `L2.18635` is Unknown (R2-ENGINE-4445, which amends R2-ENGINE-1240,
R2-ENGINE-2652 and R2-ENGINE-817; the non-Human arm of R2-ENGINE-817 withholds
a maximum equal to parameter 4 after scaling except for classes 26 and 27 in
EN, Medium for the packet transport).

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

## Inn rewards on level-limited maps (additions)

The Inn reward list offers a stat potion only when the hero's experience sum `+0x130` exceeds 18000000 and the
clamped reward value is at least 1000000, or when the Player flag byte `+0xa78` is above 50. The thresholds 46 to 52,
chosen by the mage bit and by hero type 0x22 or 0x24 (type names Medium), are the derive's stat caps; a stat is
flagged when it is below its cap (RU: the word minus its modifier byte; EN: the word), and the potion is drawn evenly
among the flagged stats; with none flagged no potion is listed. Gate, thresholds, flags and draw are as R2-ENGINE-3970
and R2-ENGINE-021; new here are the caps named and the flag (R2-ENGINE-4465, amending R2-ENGINE-3970). The named-item
table holds 34 names, Scroll and SuperScroll of the same 17 spells, each built through the MagicItems name constructor
(R2-ENGINE-4466). The spell-item rows pair a Book of a school with a `teachSpell` text and a spell bit; a mage is
offered a row only when that bit of the book mask is clear, that is when the hero's book slot of the spell is empty
(bit j read as the spell of book slot j; Medium) (R2-ENGINE-4467). The bag entries keep generated items whose row
parameter 15 shares a bit with 2 for a mage or 1 otherwise, the bits the equip test reads as its class mask
(R2-ENGINE-4468). Map dword 0x88, stored in Session `+0x1cc`: of the 0x1cc-displacement operands swept in EN, RU and
the RU server, the join gate, the announcement and a server sender read the Session's; no Inn routine read here has
such an operand (Medium: no pointer-form or callee census), and no reader found changes the Inn quests or rewards
(R2-ENGINE-4469). The RU Inn generator holds no operand 0x1c8 or 0x1cc either (R2-ENGINE-4621); the add forms of 0x1cc lie outside the EN request method, the RU generator and the RU builder and the EN request method's callee bodies are unread (R2-ENGINE-4622). The potion entry's count word is set to 1 (Medium that it stays 1); its amount is row data (R2-ENGINE-4620). In EN `allods2.exe` the map constructors store 1, 0 and 60000000 at map `+0xdc`, `+0xe0`, `+0xe4`
(dwords 0x88, 0x8c, 0x90; the names of the last two Medium) and the clone copies them; the Inn routines' operands at
those displacements are Inn fields; RU was not swept (R2-ENGINE-4470). The Inn request method holds no direct or slot
`+0x58` call to the recompute in the bodies read in either root (callees and recompute callers unread, Medium); HP and
mana read `+0x130`, which the training arm leaves; no recompute call was found in the bodies read, and whether one
follows is unknown (R2-ENGINE-4471, amending R2-ENGINE-2343).

## Diplomacy rows, message 0x45 gates, action 27 callees and trace flags (additions)

The EN client sets bit 0 of a Player's `+0x34` from bit 0 of byte `+0xd` of each 0x96 record about that Player and
clears it otherwise (RU client arm unread). Every 0x96 sender read (the EN join, the EN per-Player sender and the RU
`a2server.exe` sender) writes that bit as the server Player's `+0x2c` != 0, so for the senders read the diplomacy page
lists the Players the server holds with `+0x2c` = 0 (census Medium, R2-ENGINE-4485, amending R2-ENGINE-4440 and
R2-ENGINE-3117). By composition, if the server `+0x2c` of the local Player is 0 when the 0x96 about it is sent, its
own row is listed, as for entry 1 of a single-player map; the join/builder order and a network Player's `+0x2c` are
unread (Medium / Unknown, R2-ENGINE-4486). The row append `L2.18653` has no test that drops a row (R2-ENGINE-4487).

The RU dedicated-server arm of message 0x45 acts only while the session object `[L2.09920]` is set and `[L2.01089]`
is 0 or 3 (cooperative and arena by R2-ENGINE-4270, Medium); for the values 1 and 2 of the gametype dword it stores
nothing (names Medium, R2-ENGINE-4270). Otherwise it stores as the EN arm does (R2-ENGINE-4488, amending
R2-ENGINE-4441). In EN, in the windows read the dispatcher tests only byte `+4` below 1 and the type bound before the
arm (no EN game-type dword is identified; callees unread), and the 0x43c case calls the row builder only when the
application value `+0x404` equals 1 (three other builder callers unread, R2-ENGINE-4489).

The 14 callees of action 27's move path that were unread, and the routines read with them, hold no operand of
displacement 0x54, 0x4c, 0x14 or 0x2c in the 18 windows read (R2-ENGINE-4490, amending R2-ENGINE-4297). A fallen, an
off-map or a computer-owned unit is refused by none of the 18 windows read; whether an unread callee, a vtable slot
target or the `[arg+0x5c]` preparation refuses it is Unknown (R2-ENGINE-4491).

The turn-tracing dword `+0` of the block at `[[L2.00805]+0x170]` (EN; names Medium, Alt+D by R2-ENGINE-304) is tested
by the turn routine, which then sends one formatted line per call of the turn routine, and by the Bad-instant arm,
which then sends its line (R2-ENGINE-4492, amending R2-ENGINE-058, R2-ENGINE-2090 and R2-SESSION-561); the
script-tracing dword `+4` (Alt+T) gates the trigger and action lines. The trigger line's two numbers after the index
are the `+0xc` counts of the condition and action lists, which rise by 1 per appended record (Medium for constructor
value and removals, R2-ENGINE-4493, amending R2-ENGINE-4293). Its format is a C string in the `.data` section of
`allods2.exe` (EN `L2.14594`, RU `L2.18794`, equal in both roots), not a resource row (R2-ENGINE-4494).

## Stone Curse from a staff: application and awards (additions)

A Stone Curse cast is applied by the PointEffect step (EN `L2.03442`, RU `L2.08110`): it calls the Effect's slot
`+0x3c`, which is the attach by the Effect table (EN `L2.00481`, RU `L2.00480`; R2-ENGINE-4500, amending
R2-ENGINE-4135). For spell id 18 the attach's slot `+0x40` passes the ids 6, 0xf and 0xe and calls the tag dispatch.
In the bodies read and walked by direct calls from the cast routine, the arm, the suffix and the application, a cast
from a staff calls no award routine: the only award call on the path is the cast award (Human slot `+0x70`) in the
apply head, which runs only when caster `+0x68` is 0, and a staff cast sets `+0x68` by the actor arm (R2-ENGINE-1138,
Medium for EN; R2-ENGINE-4500, amending R2-ENGINE-2257; Medium, indirect calls not followed there;
executed with them in both programs the chain reaches no award, R2-ENGINE-7953). A book cast (`+0x68` = 0)
calls that award when the first gate holds, for a caster with `+0x4c` bit 2 (R2-ENGINE-2256, read in RU; the EN slot
body was not read in R2-ENGINE-4500): trunc(40 x 0.5 + 0.5) = 20 offered to the Sphere 4 skill before the Mind scale,
the off-main cut and the cap.

A staff cast and a book cast leave the same kill mark: the step stores victim `+0x40` = caster and byte `+0x48` = 18
when the caster test passes, so a later kill read from that mark offers a mage trunc(V x 0.5) to row 18's Sphere skill
(Medium: later hits rewrite the mark; R2-ENGINE-4501). The award routines have no call or jump reference, only their
table dwords, and the `+0x68` calls of the record send (EN `L2.13446`, RU `L2.09436`) use the table of the object at `+0x5b4`
(RU `+0x5c4`), the table of an object whose class is not read (Medium: the call form and R2-ENGINE-2461's constant
compares read an interface; R2-ENGINE-4502, amending R2-ENGINE-1158 and R2-ENGINE-2461).

- Second game (EN): the death of a unit comes only at health -10 or less, where the award passes over owner and ally; so the kill of a companion or an ally pays the one noted last on him, that of a summoned creature nobody (R2-ENGINE-1158, High for this point).

## Outpost map action events and index tests (additions)

An Outpost runs its configured map action at two sites only by the direct-call and dword scans (Medium: a computed call is not excluded): at the end of the type-10 group function that builds it,
and after the member loop of each respawn. Each site calls the executor with `+0xb8` only when `+0xb8` >= 0
(`cmp`, `jl`). With e2 flag 1 set (mask dword 1 at EN `L2.02492`), `+0xb8` is the count of the first e3 list entries whose object has
dword `+0x40` below 0x10002 (unsigned i < e3, signed `+0x40` < 0x10002); it is not negative when the loop ends, so the
action runs, and an e3 above the list length is Unknown (no null test on the next pointer); without flag 1 it is -1 and
the action does not run. The EN executor head (first 256 instructions) and the fetch test nothing more: index i selects compiled record i with no bound test
(R2-ENGINE-4503, amending R2-ENGINE-510, R2-ENGINE-1670 and R2-ASSET-120). The executor's other two direct callers pass
dword `+0x6c` of another object and a trigger value, not an Outpost's `+0xb8`.

The action therefore runs once per Outpost at the map build and once per respawn call, however many members the respawn
places. A respawn that places no member leaves `+0xc0` and the countdown unchanged, so the next container pass can run
the respawn and the action again until a member is placed (Medium). A loaded Outpost has `+0xb8` = -1 and no
transferred field, so neither site runs the action after a load (Medium; R2-ENGINE-4504).

## Inn intercept and raid quests: order at take, no time limit, failure and notices (additions)

Taking a kind-11 (intercept) or kind-12 (raid) quest gives the target's group, in EN and RU, programme 2 with point +0xa = cell +0x10 of the request's receiver (the receiver is the Inn: Medium) and group record +0x48 = 1, through the group method of script action 6 p0 2 (R2-ENGINE-4520); what programme 2 does on the way is unread (R2-ENGINE-882: sight, planner on a target, else a walk to the point; its callees are unread). The request tail's kind table has nine words (kinds 4 to 12): the three-word
reading of R2-ENGINE-2341 and the statement of R2-ENGINE-3785 that the classes of blocks 4 and 5 have no taken arm are
amended. The quest bodies read give no order before a take (the only direct callers of `L2.08414` are the two take arms and script action 6; other order setters are not censused); whether a map's own AI or scripts move the target is not read.

| Situation | What the EN program does | Claim |
|---|---|---|
| Target not killed for a long time | No clock or step limit in the bodies read (the handlers, the Inn step, the Inn checks); in the bodies read an open entry ends by a kill, by arrival, by another's kill or by the Inn page's request 0xaaaaaaaa; the two take arms of the quest bodies read call `L2.08414`; script action 6 can too | R2-ENGINE-4521 (EN parity of R2-ENGINE-3786) |
| Target or group killed, credit to the quest's player | finish (queued; state 1 is set by slot +0x1c `L2.19038`, unread), notice code 0x20 | R2-ENGINE-4521, R2-ENGINE-4523 |
| Killed with another credit | per-player bit 0x80, entry removed with no state change, notice code 0x80 | R2-ENGINE-4521, R2-ENGINE-4523 |
| Target within radius +0x3c of the Inn (RU map build stores 4, R2-ENGINE-2365; the EN store is unread) (events 6 and 11 of R2-ENGINE-3852) | state 2, per-player bit 0x40, notice code 0x40; unit and group untouched; no payment | R2-ENGINE-4522 |
| Inn page closed with page +0x13c nonzero | request 0xaaaaaaaa: event 0x11 for the player and the Inn, then event 2 on the entry found: state 2, per-player bit 0x40 as above; the button that toggles +0x13c is unread | R2-ENGINE-4522 |
| Failed entry | kept with state 2 until its player enters the giving Inn, which deletes that player's state-2 entries of that Inn before it builds offers; whether it blocks a new offer of the same unit is read through event 0xc and `L2.02773` only in RU (R2-ENGINE-3850) and is Unknown in EN (R2-ENGINE-4522) | R2-ENGINE-4522 |
| What the client shows | notice rows 0x58 (code 0x10), 0x59 and 0x5a (0x20), 0x5b (0x40), 0x5c (0x80) for 5000 ms; panel rows of states 0, 1, 2 in grey, white and red colour tables with frames 0, 1, 2 | R2-ENGINE-4523 |

## Inn escort quest (kind 4): take, arrival handover, commands, owner 0 and death (additions)

Taking an escort offer hands the escorted unit, in EN and RU, to the owner of the unit that made the request (the hero's player: Medium) through the owner-change routine: the unit leaves its Group and its old owner's unit list, gets the new owner, joins a new Group in that owner's list, and the Group gets order 0xc in each member and programme 3 (R2-ENGINE-4530, amending R2-ENGINE-2341 and R2-ENGINE-4520). No quest routine read orders the unit after the hero; it may move by its new owner's commands, by programme 3 or by a routine not read (Medium).

At each Inn step with the unit within four cells of the Inn that holds the entry (the target Inn: Medium), the arrival check looks up, at the Inn's own location, the building with nonzero byte +0x40 at the smallest distance, the last of equals, and hands the unit to that building's owner; if the Inn is a member of the list `[[Session +0x7c]]` (Medium), the Inn itself is at distance 0 and nothing is nearer, so only a later building at the Inn's cell can take its place. Byte +0x40 is the Building constructor's first argument, the type-4 kind for an Inn. The handover runs again at every step inside the radius, whatever the quest's state (R2-ENGINE-4531, amending R2-ENGINE-3850 and R2-ENGINE-2368).

Unit commands find a unit only in the unit list of the player named by message word `+5`, the list the handover moves it into: after arrival, when the returned building's owner is not the taker's player, only the new owner's commands reach the unit (R2-ENGINE-4532, Medium; amending R2-ENGINE-1198).

When the returned building's owner pointer is 0, the routine stores 0 as the unit's owner and reads through it four instructions after the store (`L2.19083`, read at `L2.19084`), with no test before; what follows is Unknown (R2-ENGINE-4533). No installed map holds an Inn with owner word 0 or above the map's player count; whether every lower number has a Player was not read (R2-ASSET-237, R2-ENGINE-5864).

In RU the kill tail queues event 4 for a victim with `+0x148 = 0`, which fails a state-0 escort (state 2) when the death reaches that tail (Medium); the EN kill routine is not read; the EN slot `L2.19085` is equal. The arrival check reads no unit field other than `+0x10` and `+0x14`; the unit lookup tests no state, but the kill walker (R2-ENGINE-831, R2-ENGINE-1696) unlinks a unit of state 0x10 from the owner's unit list and the session unit list and moves it to the corpse list, so after the walker has run the lookup no longer finds it; the arrival check reaches the dead unit only through the cached pointer set earlier. Whether a unit that dies inside the radius gets the handover and event 6 depends on that cache and on the order of the kill walker and the Inn step (Unknown) and the corpse object's lifetime (Medium) (R2-ENGINE-4534).

## Scan shift, route ages and allowance, group wake, Shield support, building cells and rider speed (additions)

ScanShift is read in EN by `L2.06959`, run on the object at +0x58ec0 of the map object (Medium), which loads `World\Data\map.reg` and stores ScanShift (default 7) at `+0x2a004` and `1 << ScanShift` at `+0x2a000`. The ray pass `L2.08426` sets its budget to (S << s) + (1 << (s - 1)), the ring pass `L2.19133` to S << s, and `L2.19134` scales the distance word table at `+0x28000` by `1 << s`, so the sight passes use the value the file gives (High). In the displacement census of EN `allods2.exe` each dword has one store and no operand reads a map value, so no map file carries its own value in the code read (Medium; R2-ENGINE-4540, amending R2-ENGINE-1472).

In the displacement census of EN `allods2.exe` each of the six Path Finding dwords `+0x58584..+0x58598` has one store, in the `map.reg` reader `L2.03174`; StaticRefreshRate is compared by the walk driver `L2.05544` and DynamicRefreshRate by `L2.05544` and `L2.05532` (Medium). The static route lasts at most R + 1 replans and the local path at most D + 1 walk calls, R and D the StaticRefreshRate and DynamicRefreshRate values: at most 17 replans and 33 walk calls with the shipped or default values (16, 32), earlier on a new goal, an empty list or a re-plan at a held cell; a changed file changes both for every map (Medium; R2-ENGINE-4541, amending R2-ENGINE-1472). The EN static search of a unit larger than one cell exits at the compare `L2.19130`..`L2.19131` (High); it stops at d + StaticScanAhead layers with no d/4 term, where a one-cell unit gets d + max(d/4, StaticScanAhead) (Medium; R2-ENGINE-4542).

The recount `R2.0097` has four rel32 callers: the turn routine (once in 16 session ticks while session `+0xbbe8` is 0), the LOAD join and two spell-apply sites (High for the scan, the two sites are Summon's and Animate Dead's arms, R2-ENGINE-5778). Among the classified stores a computer group's activity byte `+0x45` changes only inside the recount, so a unit walking into cover or a member losing health wakes the group at the next recount, not at once (Medium: computed calls, block copies and 96 wider writes at `+0x44` are outside the scans; R2-ENGINE-4543).

The Shield arm of the EN support choice `L2.04142` compares no mana or cost (High): while the caster's book holds Shield and its Shield bit is clear, each call prepares Shield and returns without drawing another spell. Its one caller, the heal routine, returns at mana 10 or less before calling it, so a computer mage short of mana casts no support spell on that path. That the mage stops is Medium, since the preparer `L2.06363` is unread; whether it casts anything else on other passes is Unknown (R2-ENGINE-4544).

A passable building cell (its bit clear in building `+0x64`) gets, at its refresh, both planes ANDed with 0xfa and the terrain byte `+0x5414b` (CostCracked, 6 shipped): it is open to kinds 1 and 2, and kind 1 pays 6 per straight step and 9 per diagonal step onto it (composition, Medium; R2-ENGINE-4545).

The EN Human recompute adds 10 to the speed word `+0x8c` for class 0x13 or 0x15, as RU (High), so such a Human has a speed word 10 higher than another of equal Agility. 19 and 21 are the typeIDs of the ManHorse, NPC08, NPC09 and Knight rows of Humans; that these typeIDs give the class and that these riders are faster rest on that link and the row names (Medium; R2-ENGINE-4546).

## Save restore of campaign records, building casters, fog and the server character file (additions)

A LOAD of a save made in mission 10 or 20: ScenarioLoad re-adds only the saved records, restores the bank raw and sets
current by the saved index. In EN, EnterLocation, which clears bank slots 752..767, has no direct reference but four
scanned hits (its binding, the mission-end arm, two calls at the end of map travel); the LOAD callees are unread and
the RU hits are not classified. So, as far as read, the LOAD adds no available record and the saved slots, 754 among
them, stand until that mission ends (R2-SESSION-890, Medium).

A building caster's 6-byte block is allocated by its constructor and written by neither constructor body: the map arm
fills bytes 0 to 3 (spell, power, cell x, cell y), and no routine read writes bytes 4 and 5, the descriptor's target
pair; other writers were not searched (R2-ENGINE-4600, Medium; the values are Unknown). In the routines read the caster
picks its target unit at each cast and stores no target cell (Medium).

A mission LOAD ORs each `Fog/Data` run's state into consecutive fog grid words from cell 0 with no compare against the
grid size in this block (a bound elsewhere was not searched, Medium); `Fog/FirstState` defaults to 0, and cells past
the last run keep the words they held before, the client map build's copy (R2-ENGINE-4601, Medium for the copy). A save without `GameOptions/Speed` keeps the speed held before the load, clamped to 0..8
(R2-ENGINE-4602).

A server character file without section D, the 12 worn-item records that a new character's file carries
(R2-SESSION-672 (partially retracted: the staff of a new mage); the name is Medium), makes the loader return 0: the EN loader and the RU `a2server.exe` loader return 0
when the reader's result, A, E or D is 0, and the `a2server.exe` reader leaves an absent section's out-parameter 0
(R2-SESSION-891). Whether a hero is then built is Medium for EN in-process and Unknown for `a2server.exe`.

## Potions, ground sacks, pack limits, creature damage kinds, Quest Meta and gold drop (additions)

A stat potion with a negative delta lowers Body and its modifier byte with no floor and is used up (Medium); the EN recompute caps Body only from above (R2-ENGINE-4560, amending R2-ENGINE-2261 and building on R2-ENGINE-3046). What returned Body in the EN run is Unknown. In EN a potion whose effect text yields no Effect has an empty list and its child walk is skipped; that it is used up with no change is Medium (R2-ENGINE-4562, amending R2-ENGINE-3046).

Picking up a ground sack takes it whole in the RU and EN client and in the RU a2server: the gold goes to an unread adder (Medium), the bag merge refuses at 0x400 or more pack entries, and the sack is deleted with its bag detached, so its items are unreachable; whether they are freed is Medium (R2-ENGINE-4561, amending R2-ENGINE-2509). Taking one item from the ground panel reaches the same body in the code read (R2-ENGINE-4571, Medium).

The EN weapon strike has no operand at maximum HP +0x96 and the award divides by it untested; a payout of 0 under the x87 masks of play is Medium and RU is Unknown (R2-ENGINE-4563). A creature row of damage kind 2 stores the negated min and spread, which the resolver reads unsigned as a large magic part; kind 1 fills the second physical part (R2-ENGINE-4564).

The EN parser makes no Effect of a Quest Meta item; the absence of the text in the EN and RU client and the client's bagging and use with no change are Medium (R2-ENGINE-4565). The RU a2server pickup in game types 1 and 2 casts the spell of an item named with one of five Scroll names on the picker and deletes the item (R2-ENGINE-5615) and turns a Quest Meta item into a skill boost of 5 x its digit, capped at 100 (R2-ENGINE-4566). No ASCII solo name occurs in the three programs searched (R2-ENGINE-4567, Medium).

The EN stack merge adds quantities in 16 bits, so a sum past 65,535 wraps (R2-ENGINE-4568). No cmp with immediate 0x1fff, 0x2000 or 0x2001 tests a quantity in the three programs; that insert-at and the two buy bodies read compare no count or quantity is Medium (R2-ENGINE-4572). A map creature's stock shield lies in its bag by R2-ASSET-254's map census; a nonzero item word makes it worn with its block added (R2-ENGINE-4569). The Inn enchant entry for a hero with four skill words above 75 and R from 8,000,000 takes A = L while R x L < 2^31; the bound on L is Unknown (R2-ENGINE-4570, Medium).

In the read arms a hand gold drop lowers the purse before the sack add in the EN and RU client and the RU a2server, and a refused new sack takes no gold (R2-ENGINE-4573, amending R2-ENGINE-4290).

## Relation row 0, server map time and arena limit, hero return, purse, roster sweep and Church transport (additions)

- A registration writes, of row 0 and column 0 of the relation matrix, M[n][0] (the Player's +0x2c byte, 0 when it is
  2) and M[0][n] = 1; its loop writes row n and column n for each present i from 1 to 69, then M[n][n] = 0x12. A Player
  left at number 0 would have every store land in row 0 and column 0. RU `allods2.exe` is masked-equal to EN
  (R2-ENGINE-4580; amends R2-ENGINE-2073).
- RU `a2server.exe`, once in 16 frames: when the current `[Maps]` entry E has a value and E x 60000 minus the elapsed
  milliseconds is between 0 and one 16-frame step (unsigned) while the map is not marked ended, the index advances and
  wraps to the first entry, 0xc3 goes to every connection and the map is marked ended; the next map is the name at the
  new index. E is trunc(v x 60.0), so v counts hours (Medium) (R2-ENGINE-4581; amends R2-ENGINE-3052 and R2-SESSION-507).
- Before that change, gametypes 0 (cooperative) and 3 (arena) send message 0x92 code 0xc with the seconds left to every
  connection at each whole minute below 11 minutes and every 15 seconds in the last minute; gametypes 1 and 2 send
  none (R2-ENGINE-4582).
- Arena (gametype 3): when ArenaTimeLimit (minutes; below 1 means none) x 60000 is not above the arena's elapsed time,
  with the map not ended, the server sends 0x5c, writes and clears the score table, restarts the arena time and sets
  word +0x94 (health: Medium) to -50 on every unit of each human Player; it tests no flag of a started fight and does
  not change the `[Maps]` index (a map load from an unread part is not excluded) (R2-ENGINE-4583).
- At a fallen hero's return a Player that holds a unit gets that unit back; the RU server's producer reaches its
  new-character build only from a Player with no unit. Whether the returning Player still holds its unit is Medium
  (R2-ENGINE-4584; amends R2-ENGINE-1909).
- A Player made or reused with purse 0 gets 1000; a loaded character file then sets the stored purse, 0 included
  (load order: Medium). The RU server has one more, unconditional 1000 store in an unidentified arm (R2-ENGINE-4585;
  amends R2-SESSION-131).
- The multiplayer character list deletes no file; a "BlCh" file fails its magic test and stays unlisted. A sweep that
  deletes "BlCh" files whose dword at 0x4c has bit 0 set and bit 2 clear exists in EN and RU; neither holds a
  direct reference to it (R2-ENGINE-4586, R2-ENGINE-5614; amends R2-ENGINE-1852).
- Transport kind 4 is Winsock; the other kinds open COM objects. The Multiplayer Church acts only under kind 4, so under
  a COM provider a use does nothing after the kind test (R2-ENGINE-4587; amends R2-ENGINE-2632 and R2-ENGINE-3083).

Town-screen reads next to this machine's Inn and shop claims: the shop button anchors are immediates of the button
constructor, and the three builders found by the push 0x3e9 census pass the same button child in both roots, three read
and three carried (R2-ENGINE-4640, High / Medium, which compares the druid builder that R2-ENGINE-1385 left
uncompared); in block 7 the Inn offer generator reads the hero's spell book as the bit-22 gate, no loop walks the book
there, and it adds one offer of three classes (R2-ENGINE-4641, High / Medium), whose init stores +0x1c = 3 +
L2.00939(6), 3 to 9 (Medium), and L2.19480(3) sets +0x10 = 3 (Medium) (R2-ENGINE-4642, High / Medium); among the 11
classified EN +0xec add sites only the unit message step writes a non-hero unit (Medium), with eight EN add sites and
all RU sites unclassified (R2-ENGINE-4643, High / Medium).

Magic reads next to this machine's spell and support claims (EN): the key A handler reads [L2.02137 + 4i] when
[L2.02150 + 4i] is nonzero, i unbounded; no row 29 comes from the table (High); that no client route sends Slow and that a
loaded hero's book shows no Slow is Medium; L2.02136 and L2.02150 are read in R2-ENGINE-5674 (R2-ENGINE-4670, High / Medium; amends
R2-ENGINE-619); the apply head runs the cast award only for a caster with byte +0x4c bit 2 and +0x68 = 0, so a staff
Stone Curse pays no award at the cast (item at +0x68, Medium) and Earth is credited only through the kill mark
(R2-ENGINE-4671, High / Medium; amends R2-ENGINE-4500); slot +0x58 of the Unit table stores only +0xa0, the Human table
L2.00217 gives the recompute, so Protection from Fire raises +0x104 on any unit and +0xc4 moves by the recompute only
(Medium: no census of other +0xc4 writers, EN recompute by masking) (R2-ENGINE-4672, High / Medium; amends
R2-ENGINE-2234); in the EN linear base-plus-displacement census the unit-range readers of the +0x1a0 mark are the death
routine, the Human award, which exits for a marked victim, and the serializer (R2-ENGINE-4673, High / Medium; amends
R2-ENGINE-535); the stores covering mana byte 0x9a are 16 word stores, 14 of them classified, and 48 dword rows at +0x98,
byte +0x9b outside the sweep, so a non-mage's book cast pays no mana (Medium) (R2-ENGINE-4674, High / Medium; amends
R2-ENGINE-2255); and none of the 60 direct call sites of the routines holding the idle dispatch and idle support calls
lies in the executor or the actor step, the third level and register calls unread, the cadence being RU R2-ENGINE-2590's
(Medium) (R2-ENGINE-4675, High / Medium; amends R2-ENGINE-1244).

Magic reads next to this machine's spell claims (EN): the Poison Cloud arm and its first 256 suffix instructions write no
Effect +0x42, the suffix tail and helpers being unread, and the Effect holds the parser's 128 (Medium) (R2-ENGINE-4730, High
/ Medium; amends R2-ENGINE-1575); the spell table takes the binary route when either data file opens, and both failing
returns 1, which runs the text parser (no other case runs it, Medium); where the mana charge runs, a Mana Cost of -1 passes
the signed compare and adds 1 to mana (R2-ENGINE-4731, High / Medium; amends R2-ENGINE-3111); item use `L2.06444` itself
reads no charge and tests no class or mage bit, its callees and the Human slot +0x40 gate of R2-ENGINE-1831 being unread,
and a charges-only Effect fails the entry test only if the mask bytes exclude flag 4 (unread, Medium) (R2-ENGINE-4732,
High / Medium); the shop phase two picks MagicItems row i+5 when a 1..2 draw is 1 and row i+34 otherwise (R2-ENGINE-4733,
High / Medium); qsort writes neither stale comparator slot by the named stack stores before its first compare
(R2-ENGINE-4734, High / Unknown); the slot-5 restoration list is the kill walker's list, whose removal at state 0x10 is
R2-ENGINE-772's and 830's, other paths unread (R2-ENGINE-4735, High / Medium; amends R2-ENGINE-3749); and 7 unit-range
stores cover effect-mask byte 0x146 (R2-ENGINE-4736, High / Medium).

Magic reads, set 4 (EN unless RU is named): a book's release `L2.07040` calls `L2.19581`, whose null test jumps to
`L2.19583` (unread) and which hands a non-null block to the region routines (EN and RU equal; the no-region path
unread), so direct use releases even a known book (Medium). The body L2.01887 returns it before use (High; that it is the double click is Medium, R2-ENGINE-5672)
(R2-ENGINE-4760, High / Medium; amends R2-ENGINE-4317); the effect 28/30 light block stores frame x 10 at four map
entries per path point, the four corners of one cell and the writer's R 0 corners, and the unit light method `L2.19574`
(slot binding Medium) is empty (R2-ENGINE-4761, High / Medium; amends R2-ENGINE-448); the strike reaches the weapon
Spell test after every return of the resolver, so a Spell of id 2 (Fire Ball) reaches the cast call `L2.05342` after a
blow of 0, a miss included (miss: Medium) (R2-ENGINE-4762, High / Medium; amends R2-ENGINE-1829); the unit draw places
marks and the sprite on the same anchor fields +0x64, +0x68, +0x6c and +0x10 and reads no unit size field in this
routine (R2-ENGINE-4763, High / Medium); row 11's spray sender stores Session +4 in the first argument's +0x138 (the
caster, Medium) when its slot +0x2c is nonzero, in both roots (R2-ENGINE-4764, High / Medium; amends R2-ENGINE-1206 and
R2-ENGINE-1565); and the Poison Cloud arm rounds +0x40 x (P / 45.0 + 1.0) through the chop helper with no control-word
instruction in the fill or the arm (callees `L2.02353` unread), `L2.10730` and RU `L2.10728` being string searches, so
the precision is the start-up 53 bits unless an unread callee changes it (Medium) (R2-ENGINE-4765, High / Medium;
amends R2-ENGINE-2238 and R2-ENGINE-2230).

Second-game magic reads, as the claims state them: a cast at another unit leaves the Invisibility effect at duration 1 and the timer ends it at the next call (R2-ENGINE-4700, High / Medium; amends R2-ENGINE-2211, Medium, which keeps the strike-check form); EN Fire Ball calls the cell routine only when the class test passes and the spread byte +0x5c is nonzero, and the EN single-target step sends slot +0x2c = 0 targets to slot +0x34 with no owner test (R2-ENGINE-4701, High / Medium; amends R2-ENGINE-2231 and R2-ENGINE-2233); the EN spray builder cuts the list to the count byte by calls to `L2.19731` while the count `L2.02800` is above it (registry reading: pops the head, Medium), and a count of 0 leaves an empty list when candidates exist (R2-ENGINE-4702, High / Medium; amends R2-ENGINE-2237); the EN mode-18 arm tail adds 1 for a nonzero command byte +0x9e, and the only nonzero setter read is skipped by the always-true `xor/test/je` on the read path; entry from outside the window not excluded (R2-ENGINE-4704, High / Medium); the EN client 0x8b arm builds a 0x158-byte object from the cell bytes with counter byte +0x8c = 1 (R2-ENGINE-4705, High / Medium; amends R2-ENGINE-3714); the EN book painter L2.19577 covers each slot whose bit is clear in client +0x148 or +0x150 (R2-ENGINE-4706, High / Medium); the EN client castSpell value is the byte of the last tag-0x29 record, and parameter getter L2.02667(n) returns dword n of the row array (R2-ENGINE-4707, High / Medium; amends R2-ENGINE-2259); and the EN death routine stores -50 and ages the same corpse in the same call, kind 4, minus 1 on an even counter (R2-ENGINE-4708, High / Medium; amends R2-ENGINE-2214). The older claims R2-ENGINE-4587 and R2-ENGINE-2806 stand as published. Narrowed by these reads: R2-ENGINE-810 and R2-ENGINE-4703 (the id-9 heading offsets are constants written at map load in the swept store forms, High / Medium; amends R2-ENGINE-654), R2-ENGINE-876 (R2-ENGINE-4704), R2-ENGINE-3725 (R2-ENGINE-4701) and R2-ENGINE-1825 (R2-ENGINE-4708).

## Map 60 ogres: start programme and script patrol (additions)

Map 60 places six Ogre.2 units of owner 4: five in group 1 and one in group 2 (R2-ENGINE-4940, High). No placement field selects their behaviour; the script compile, when its argument 2 is nonzero and Session +0x74 is 0, gives every group of a player whose number is not 1 the Guard B setter with radius 0, programme 0x12 and member order 0xb (R2-ENGINE-4941, High bodies, Medium that a campaign start takes the branch; amends R2-ENGINE-1252). Trigger 0 of the map is true at every scan and latched, so at the first scan action 6 selector 14 gives group 2 the patrol order 0xa between the ogre's cell and (82, 83); selector 14 calls the patrol setter of R2-ENGINE-1623, and no node names group 1 or an ogre by slot (R2-ENGINE-4942, High / Medium; amends R2-ENGINE-1726). So the lone group-2 ogre is ordered to patrol and the five group-1 ogres keep Guard B (Medium premises above). One mission-60 save is consistent: the five stand on their placement cells with order 0xb and programme 0x12, the lone ogre is off its placement with order 0xa and the two-point list (R2-ENGINE-4943, High values, Medium reading).

## Second-game AI set 1: strike gate, routes, ranges, repop and occupants (additions)

RU weapon equip stores the Human's attack-type byte +0xb6 (axe 2, bow 5) and remove stores 0, so a non-mage hero's unit strike refuses a movementType-3 target with an axe and passes that test with a bow (R2-ENGINE-4950, High / Medium; amends R2-ENGINE-1605). The size-1 far route search adds each entered cell's cost byte for a walking unit and 2 or 3 per step otherwise; its layer limit is d + max(d/4, StaticScanAhead), or 1000 when the owner's +0x2c is 0 and the goal passes the footprint test (R2-ENGINE-4951, High / Medium; amends R2-ENGINE-1876). The local size-1 worker tests plane two where the static worker tests plane one, so a held goal gets a static route and no local cost (R2-ENGINE-4958, High / Medium; amends R2-ENGINE-1970). Collect over two sacks keeps order 0x1a and starts one search per selector run (R2-ENGINE-4952, Medium). The range producer is one non-virtual body: spell range byte +9 when mana covers the selected entry, else +0x12c (R2-ENGINE-4953, High / Medium; amends R2-ENGINE-1111). Admission and strike use different distances and range sources; range r admits axis differences to 256r+255 and strikes to 256r+191 (R2-ENGINE-4954, High / Medium; amends R2-ENGINE-1106). The Outpost countdown is trunc(120 x S / 100) container passes, S the repop delay clamped 20..500 with default 100 (R2-ENGINE-4955, High / Medium; amends R2-ENGINE-3052). The step advance commits the cell on the call whose fine sum crosses 256 and snaps the fine bytes at +0xac = +0xaa; the routes refresh at walk call 33 and repath 17 (R2-ENGINE-4956, High / Medium); a zero-vector step keeps both fine bytes at 0x80 and the same list head until a repath or a new goal (R2-ENGINE-4959, High / Medium; both amend R2-ENGINE-1967). A Human's kill value +0x1c is unchanged by skill gain and equip, recomputed by item use and restored raw by LOAD (R2-ENGINE-4957, High / Medium; amends R2-ENGINE-2258). The death routine clears the unit's cell occupant entries, so a defender's list holds a living enemy and not a fallen one (R2-ENGINE-4960, High / Medium; amends R2-ENGINE-1878). The third caller of corpse ageing is the Outpost's container-pass slot +0x14, and the re-creation it starts appends only at list tails (R2-ENGINE-4961, High / Medium; amends R2-ENGINE-1765 and R2-ENGINE-4871).

Second-game town set 2: inn actors and page state, seat clicks, dialogue box, hero panel toggle, delivery time, hero death and return, hire seat, shop cancel and leave, inn registry order, offer clean-up, the modal bit, the hero strip list and campaign mode (R2-ENGINE-5070, R2-ENGINE-5071, R2-ENGINE-5072, R2-ENGINE-5073, R2-ENGINE-5074, R2-ENGINE-5075, R2-ENGINE-5076, R2-ENGINE-5077, R2-ENGINE-5078, R2-ENGINE-5079, R2-ENGINE-5080, R2-ENGINE-5081, R2-ENGINE-5082 [+0x50 of a companion partially retracted, R2-ENGINE-5854]; grades on those claims; they amend R2-ENGINE-246, R2-ENGINE-247, R2-ENGINE-496, R2-ENGINE-1354, R2-ENGINE-2339, R2-ENGINE-2340, R2-ENGINE-2675, R2-ENGINE-3851, R2-ENGINE-497, R2-ENGINE-521, R2-ENGINE-1359, R2-ENGINE-1866, R2-ENGINE-2365, R2-ENGINE-2366, R2-ENGINE-2671, R2-ENGINE-4105, R2-ENGINE-4853, R2-ENGINE-4882).

Second-game town set 1, where it touches this page (EN `allods2.exe`). A town number becomes a unit by key 10000 + 10 x number in Humans, then Units, then by the raw number in Humans, then Units (R2-ENGINE-5017, High / Medium). Speakers 22 and 23 are the Humans rows `Fighter_Hero` (R2-ENGINE-5014, Medium) and `Mage_Hero` (R2-ENGINE-5010, High / Medium). The session tick keeps running while a Shop or an Inn is open on a hosted map (R2-ENGINE-5011 [mode 3 name partially retracted, R2-ENGINE-5220], High / Medium). Every campaign town entry finds 2 in application +0x5d8, and the two stores of 3 lie in routines that start a server-only process (R2-ENGINE-5220, High / Medium; the join name in R2-ENGINE-5016 is partially retracted). A learned book sends field 0x100000, which the client stores in unit +0x1c (R2-ENGINE-5013, High / Medium). The Kaarg inn page requests the absent `Kin1` and loops `Kvox5` (R2-ENGINE-5015, High / Medium / Unknown). In a death drop whose list holds no item of type 1, 2 or 7 the sort compares a stale stack value, so the dropped item is Unknown (R2-ENGINE-5019, High / Unknown). A shop enchant value is a roll from 1 to a maximum computed from the price budget, raised to the effect row's minimum for most effects, and two items with effects, kinds 3 and 4 aside, merge only when their effect lists are equal in the same order (R2-ENGINE-5020, High / Medium).


In one group-pass tick the session runs the activity recount, the script, then each active group's programme arm followed by that group's flee or back-off, then drains queued commands, then steps the actors (R2-ENGINE-4980, High / Medium; amends R2-ENGINE-1981 and R2-ENGINE-1016). At speed 1 a one-cell diagonal order leaves both fine bytes at 0x80 and the cell unchanged, with a local repath every 33 calls and no static rebuild after the first call (R2-ENGINE-4981, High / Medium; amends R2-ENGINE-4959). An attack order ends in the stop order when its target has +0x54 = 0x10, stored at health -10 or below or by the death routine, not at health 0; a target with bit 8 of +0x4c idles the attacker, which may take a new target; the planner and selector bodies test no sight, and pursuit of a lost target is Medium; a blocked pursuer re-picks, and a hit replaces the order's target (R2-ENGINE-4982, High / Medium; related to R2-ENGINE-1879). Group activity is recomputed only for owners with +0x2c nonzero: a hurt member, the forced field or a marked 5x5 block of 8-cell squares round a unit of an owner with +0x2c = 0 (the player, Medium); a duplicate group number takes the first match in the own list, in the script compiler the last over all owners (R2-ENGINE-4983, High / Medium; amends R2-ENGINE-2280). A loaded Outpost keeps empty lists and past its reload makes only an empty group 0, if the owner has none (R2-ENGINE-4984, High / Medium; amends R2-SESSION-503). The client action byte 6 is the dying stage, health 0 to -10 (R2-ENGINE-4985, High / Medium; amends R2-ENGINE-2833). A multiplayer return multiplies five skill experiences by 9/10; no timer is read, and the return comes at least 16 ticks after the owner state is set; Outpost members copy template health and mana (full: Medium) and at +0xbc = 0 return to the start cell (R2-ENGINE-4986, High / Medium; amends R2-ENGINE-1867, R2-ENGINE-2834 and R2-ENGINE-489). Draws made after the AI machine is built, inside map build and inside LOAD (RU LOAD Medium), start from srand(time(0)) (R2-ENGINE-4987, High / Medium; amends R2-ENGINE-2568, R2-SESSION-664, R2-ENGINE-790, R2-ENGINE-960, R2-ENGINE-3691 and R2-ENGINE-2830). No read in the info panel windows tests fresh or loaded; an equal panel is Medium (R2-ENGINE-4988, High / Medium; amends R2-ENGINE-682). Step speed is clamped to 1..63 for every kind and source, the group record's byte +0x44 included; a hero at overload floor 6 under Slow 6 or more steps at 1, and at a negative sum only until the next recompute, by arithmetic (Medium) (R2-ENGINE-4989, High / Medium; amends R2-ENGINE-1830 and R2-ENGINE-1471). Item effects add into unit base words and the +0xd4 block through one 50-entry kind table; kinds 26 to 31 (fighter) and 32 to 37 (mage) are the skill modifiers +0xe8 to +0xf2 (R2-ENGINE-4990, High / Medium; amends R2-ENGINE-4858). The look-around turn is facing + 33 + 0..189 with divisor 0x8000, behind one 205/32768 test draw per call at rest; at rest a set alarm byte skips the test; no later store of the divisor is found (Medium) (R2-ENGINE-4991, High / Medium; amends R2-ENGINE-1630).

## Second-game AI set 3: orders, casts, flee setting and candidate lists (additions)

In EN, RU and RU server images the census finds 28 stores to a unit's order dword +0x50 (complete: Medium): 21 setters, the message handler's store of 2 (EN L2.11884), and init, copy, defaults, actor step, item-use clear and death (R2-ENGINE-5040, High / Medium; amends R2-ENGINE-4082). ROM2 EN cast at another unit: range and facing are tested before the cast starts, a busy unit does not reach it, both before mana is subtracted; a self cast skips the test; the target tests read lie at the release, after it (order Medium) (R2-ENGINE-5041, High / Medium; amends R2-ENGINE-3819, R2-ENGINE-903). ROM2 Retreat Mode (type 0x46): message byte +4 is 0 for every position by construction (constructor 0, no store in the decoder arm; no later store found, Medium), so the withdraw arm runs; dword +0xe is 0, 1 or 2 (captions Medium) (R2-ENGINE-5042, High / Medium; amends R2-ENGINE-2026, R2-ENGINE-3606, R2-ENGINE-3649). ROM2 Session +0x74 is compared only with 0 in the reads found through the global and set by the map build to (map dword 0x84 above 1); a creature's slot +0x6c is an empty stub, so a creature gains no skill experience through it (R2-ENGINE-5043, High / Medium). ROM2 EN decoder stores byte +4 = 3 for types 0x19, 0x1b, 0x1e, 0x25; the scroll return creates no group programme, the new Group has 0; a target gone from both lists drops the message and leaves order +0x50 and the command block (Medium) (R2-ENGINE-5044, High / Medium; amends R2-ENGINE-1198, R2-ENGINE-2313). ROM2 EN, RU: the unit copy is the one register store to +0x54 traced to a unit, so no other register store found opens the restoration pass's 0x10 exit (Medium); the 0x10 stores of the actor step and of death still do (R2-ENGINE-5045, High / Medium; amends R2-ENGINE-1943, R2-ENGINE-4021). ROM2 EN: 54 stores to prepared +8 and 14 to primary +9 use a base loaded from unit +0x1c4; no setter is among the +9 stores; an order set during a primary action is stored at once, and when it acts stays Medium (R2-ENGINE-560) (R2-ENGINE-5046, High / Medium; amends R2-ENGINE-541). The ROM2 collect ring search and planner and all their direct callees are equal in EN and RU after address masking (runtime memmove: moved addresses only), so a multi-cell collector gets the same first accepted step and last appended cell (R2-ENGINE-5047, High; amends R2-ENGINE-1192, R2-ENGINE-1625). ROM2 EN: near an invisible hostile the flee setting changes the flee test only for HP between the thresholds (0, 10, 30 percent) and only if the enemy is in the area and under one cell from the unit's or a groupmate's footprint (Medium) (R2-ENGINE-5048, Medium; amends R2-ENGINE-1879). No shipped ROM2 Units or Humans row holds rotation speed 0 (least 8 and 12); a Human's byte is the low byte of its speed word, which a Slow equal to the speed makes 0; in EN a turn above 32 units then faults (play path Medium) (R2-ENGINE-5049, High / Medium; amends R2-ENGINE-1830, R2-ENGINE-3155). RU reads the six path keys at 15 places and SpeedMultiplier at one, as EN does; the map.reg lookup compares 15 characters without case, so long keys match; the shipped path values equal the code defaults (Medium that they apply in play) (R2-ENGINE-5050, High / Medium; amends R2-ASSET-383, R2-ENGINE-1472, R2-ENGINE-4541). ROM2 idle and group candidates come from the world unit list, read as [L2.00325] (Medium), ten traced tail appends in EN; the kind and size slots return +0x4a and +0x49 for units, 0 and 1 for buildings; the re-pick distance is Chebyshev (R2-ENGINE-5051, High / Medium; amends R2-ENGINE-1530, R2-ENGINE-3005, R2-ENGINE-4423).

A key in either start-up logo skips all that follows it (R2-ENGINE-5130). Every reachable removal of a unit's cell occupant clears its ground and air footprint marks first (R2-ENGINE-5131). All Groups of a participant are deleted together only with the Player object; the disconnect pass empties a joined player's Group list first and so deletes none; an attack order on the member itself stores no order 3 and keeps the present facing (R2-ENGINE-5132; amends R2-ENGINE-937). LOAD overwrites route planes one and two only at the saved cells; the route mask follows the movement kind, and larger units test the whole square (R2-ENGINE-5133). A walking unit repaths once per cell, and the static route is rebuilt after 17 repaths (limits 32 and 16, Medium); values round a given wall are Unknown (R2-ENGINE-5134, High / Medium / Unknown; amends R2-ENGINE-4956). A signpost is admitted by the client as a structure whose row has Usable set (R2-ENGINE-5135; row number as ID Medium). In a tick the extra actors run first, then the areas, then the ordinary actors, so an ordinary caster's Blizzard is first updated on the next tick (R2-ENGINE-5136; amends R2-ENGINE-4980). An escort's arrival gives the unit the building's owner and can only finish the quest; the unit's death can fail it, and so can the Inn page's request 0xaaaaaaaa; only EN lets a death after the finish change the state (R2-ENGINE-5137; amends R2-ENGINE-4534). Event IDs 255, 254, 253 and 250 are tested before the busy bit and never queued, an ordinary ID waits (R2-ENGINE-5138). A corpse leaves the view by the health sent at kind 5 (Medium: the mask carries it), not by the release of its ID (R2-ENGINE-5139; amends R2-ENGINE-1825). A cell event fires after the new position is stored and before the cell names the unit (R2-ENGINE-5140). After a Mind yield the outer planner always prepares an attack (R2-ENGINE-5141). Grades: High / Medium unless stated.

Second-game town set 3, where it touches this page (EN `allods2.exe`). The inn reward list has no entry beyond the bag items, the named item, the spell item, the potion, gold, training, the ally and the enchant copy; the enchant step is X x L / 8,000,000 with L from 1 to 20 by effect tag in EN, and the EN builder writes no worn piece (R2-ENGINE-5160, High / Medium; amends R2-ENGINE-3970). The client writes a unit's heading +0xec from `npcnames.txt` when the server sends no name; the town producer's units carry an empty name in EN and RU, and the eight EN sites left open read the field (R2-ENGINE-5168, High / Medium; amends R2-ENGINE-4643 and R2-ENGINE-910, whose RU sender is `L2.00060`). The painters choose the ink of a room button by the hover index only, and none tests whether the button can act (R2-ENGINE-5171, High / Medium; amends R2-ENGINE-3931). The enchant roll takes a named row by running sums and repeats a draw that falls in an unnamed one, and its RU level roll equals the EN one (R2-ENGINE-5161, High; amends R2-ENGINE-5020). A shop speech line follows only the drop of a held shelf item of nonzero price on the deal table (R2-ENGINE-5165, High / Medium). Town 3 has a square, an inn and a shop, and no services page was found (R2-ENGINE-5172, High / Medium).

## Second-game AI set 4: idle orders, held goals, group choice and draws (additions)

A unit without an order holds order 0xc: one setter stores it, called by the stop, by group method 3 and by the order-0x1a planner when it finds no cell (placement Medium); the strike start copies the command's target to unit +0x5c and leaves the order (R2-ENGINE-5100, High / Medium; amends R2-ENGINE-1078). Byte +0x4c bit 4 comes from knownSpells in the creature template and from maximum mana in the human template and the record, map and book builders; owner +0x2c = 0 marks a joined player or, single-player (Medium), the first map player (R2-ENGINE-5101, High / Medium; amends R2-ENGINE-2190). A patrol whose point is held walks to a neighbouring stand-in cell and, if within 2 cells, turns back (composed, Medium; R2-ENGINE-5103; amends R2-ENGINE-1931). Script action 6 is named by 76 triggers per root in 46 campaign maps, 19 of them under equal constants (at once, Medium) and 57 under runtime checks; the scorer admits an adjusted distance up to 1 and a nonzero preference (R2-ENGINE-5105, High / Medium / Unknown; amends R2-ENGINE-1111). Both cursors of the stand-in walk start in one cell, the clockwise one probes first, and a tie keeps the first cell (R2-ENGINE-5108, High / Medium; amends R2-ENGINE-1964). The order panel hangs under the container at application +0xd4: own units with a spell mask or a scroll (Medium) enable eight buttons, other own units all but button 4 (R2-ENGINE-5109, High / Medium; amends R2-ENGINE-1930). The draw divisor is 0x8000 (Medium after a LOAD), so the radius step is -1, 0 or 1, and a Guard group rolls it on its first pass with a member, not on every pass (R2-ENGINE-5110, High / Medium; amends R2-ENGINE-1989). StaticScanAhead moves only the static route's layer limit and refill band (R2-ENGINE-5111, High / Medium; amends R2-ENGINE-4873). Also read: the unit draw palette (R2-ENGINE-5102), the cell event readers (R2-ENGINE-5104), the area cells (R2-ENGINE-5106) and the serverID order (R2-ENGINE-5107).



Second-game town set 4, where it touches this page (EN `allods2.exe`). A save holds no map Inn offer and no quest entry, whether open, finished or failed (Medium: virtual calls in the serializers); changes a quest already made to a Player, a unit or a pack stay (Medium); what a LOAD does to the entries of the running program is Unknown; the session start `L2.00222` deletes every entry after a map build (R2-ENGINE-5193, High / Medium / Unknown). Fire Ball sends one cell effect of life 22 and Acid Stream one of life 18 per cell; Wall of Fire, Poison Cloud, Wall of Earth, Light and Darkness send a start at area update 1 and a stop at D + 2 or earlier, D = 16 x AreaDuration + floor(16P/10) (R2-ENGINE-5195, High / Medium). A shield has type byte 1 and ID kind 2 (R2-ENGINE-5196, High). One effect of size 70 adds exactly 8750 to an armour price (R2-ENGINE-5197, High / Medium). A Shop with no type-11b entry keeps an unset stock record; no installed map has one (R2-ENGINE-5198, High / Medium / Unknown). MagicItems rows are 1..5 books, 6..34 scrolls, 35..63 super scrolls, 64..76 potions; a shop book is built from its row by name and carries its spell as an effect, and its shelf copy has quantity 1 (R2-ENGINE-5199, High / Medium). The Inn mode word, the gate sounds, the square clocks and the shop keepers are R2-ENGINE-5190 (High / Medium), R2-ENGINE-5191 (High / Medium), R2-ENGINE-5192 (High / Medium / Unknown) and R2-ENGINE-5194 (High / Medium). Amended there: R2-ENGINE-265 (the source book gets quantity 2, the shelf copy 1), R2-ENGINE-1824 and R2-ENGINE-2337 (the power is exact at size 70, EN), R2-ENGINE-2110 (no default record on no match), R2-ENGINE-2372, R2-ENGINE-4086 and R2-SESSION-563 (no quest list is written), R2-ENGINE-2758 (the name compare is exact) and R2-ENGINE-4521 (`L2.03151` deletes by player index, or all for 0).
Second-game client set 1, where it touches this page (EN `allods2.exe`). The use arm of a Multiplayer Church does not heal: under Winsock it hands the player's connection entry to the release calls and marks the player for removal (Medium), under another transport kind it does nothing (R2-ENGINE-5252, High / Medium; amends R2-ENGINE-2632). Safe mode (Alt+Q, World +0xbbe8) makes the AI step every group and unit; with it off, groups and units marked inactive are skipped, and off is the start value; turn and script tracing only print chat lines (R2-ENGINE-5260, High / Medium; amends R2-ENGINE-304). A structure with LightRadius R lights the corners of its footprint box moved by R - 1, under the Lighting option and with health above 0 (R2-ENGINE-5261, High / Medium; amends R2-ENGINE-448 and R2-ENGINE-2798), and its pulse runs on a view counter that no mission resets (R2-ENGINE-5250, High / Medium). Message 0x451, which stops the music and shows the connection list, has seven senders: four connection windows, message 0x45c in mode 3 and two character pages (event names Medium) (R2-ENGINE-5253, High / Medium). A LOAD inside the same town plays the music on with no position store; from a menu or another town, and for a mission, the track starts at 0 (R2-ENGINE-5255, High / Medium).
Item cast on the wire: the server's item writer sends a casting item as the pairs (0x29, spell) and (0x32, low byte of the power word) and no duration; the client computes the Duration text (R2-ENGINE-5317, High / Medium). The client puts these pairs after the item's own template tags and a `Magic:` tag; the card prints in that order (R2-ENGINE-5315, R2-ENGINE-5318, High / Medium).

Item card and speaker 23 in the client: the spell lines of an item come from the pair (0x32, power) by fixed formulas, the Duration being a word divided by 16.0 (R2-ENGINE-5314, High / Medium). Dialogue speaker 23 is Dina, in mission 40 the map's own Mage_Hero (R2-ENGINE-5312, High / Medium).

A hovered ROM2 creature with dword +0x28 = 2 shows, with panel flag +0x70 = 0, the text sheet and no picture; nonzero, only infowindow\<InfoPicture>2.bmp (30 unit types ship one). EN read; RU equal but for field offsets and child ids (R2-ENGINE-5311, High / Medium).

Second-game saves set 3 (additions): party point of the global map, cloud cells after LOAD, unmatched building word, cell key and outcome detector, tick period and
counter after LOAD, session timer, load term of the speed, held marks after LOAD, row-loop thread and party facing, spell range byte, save folder and save
name compare (R2-ENGINE-5340, R2-ENGINE-5341, R2-ENGINE-5342, R2-ENGINE-5343, R2-ENGINE-5344, R2-ENGINE-5345, R2-ENGINE-5346, R2-ENGINE-5347, R2-ENGINE-5348, R2-ENGINE-5349, R2-ENGINE-5350, R2-ENGINE-5351; amending R2-SESSION-185, R2-SESSION-177, R2-ENGINE-433, R2-ENGINE-759, R2-ENGINE-2752, R2-ENGINE-676, R2-ENGINE-628, R2-ENGINE-2131, R2-ENGINE-673, R2-ENGINE-1114, R2-ENGINE-1182, R2-ENGINE-760, R2-ENGINE-1830, R2-SESSION-274, R2-ENGINE-693, R2-ENGINE-694, R2-SESSION-363, R2-ENGINE-4892, R2-ENGINE-961, R2-ENGINE-602, R2-ENGINE-3086, R2-ENGINE-2791, R2-ENGINE-2635, R2-ENGINE-2805, R2-ENGINE-440).

Second-game save set 1, where it touches this page (EN `allods2.exe` unless stated).
- The application mode word +0x5d8 is 0 for a joined client, 1 for a host with its own player, 2 for the campaign and 3 for a server-only process (R2-ENGINE-5220, High / Medium; the mode names in R2-ENGINE-1845, R2-ENGINE-5011 and R2-ENGINE-5016 are partially retracted). The experience award runs only where the server object is ticked: campaign, host or server-only process,
  not a joined client (Medium). A Player's last-write time +0xa74 is 0 before its first character write (amends R2-ENGINE-2170
  and R2-ENGINE-3729).
- The campaign map build gives each group its first order: stand for owner number 1, Guard B for the others. That order
  stores command +0x14, the reach byte. LOAD gives no first order. A map with Session +0x74 not 0 takes another call that
  reaches Guard B; the first store there was not followed (R2-ENGINE-5221, High / Medium; amends R2-ENGINE-4941). Command +0x71 is 1
  or the template row's byte.
- LOAD keeps a Building's saved footprint (R2-ENGINE-5222, High / Medium; amends R2-ENGINE-1221 and R2-ENGINE-2395).
- A unit given away by action 19 is saved with middle flag byte 1 and loads with +0x204 = 1 (R2-ENGINE-5223, High / Medium;
  amends R2-ENGINE-3750).
- A New Character's A +0x2d is the chosen face, not 1 (R2-ENGINE-5226, High / Medium / Unknown; R2-ENGINE-3730 is
  partially retracted; amends R2-SESSION-670).
- A queued nested point acts in the same effect-list tick as its transport when a later member follows the transport,
  otherwise on the next tick (R2-ENGINE-5228, High / Medium; amends R2-ENGINE-660 and R2-ENGINE-2752).
- A non-Human unit's +0xa0 is the template's value until a recompute stores +0x9c times owner +0xa5c / 100, 95 percent in play
  (Medium); its bag insert index is 0x7fff until a player-message arm stores another value (R2-ENGINE-5224, High / Medium).
- A join that loads a character file copies its section B to the Player's count array; that the counts reach the cards is
  Medium (R2-ENGINE-5225, High / Medium).
- The writers of the named Token, Unit and Player words of a save are listed in one table (R2-ENGINE-5227, High / Medium).
- The save's town tail holds Hall rows, open places and hotkey cells (R2-ENGINE-5230, High / Medium).
- No routine found uses session bytes 5048..5447 (R2-ENGINE-5229, High / Medium; amends R2-ENGINE-760 and R2-SESSION-560).
- The store of the character list key +0x3d8 has the application as its base (R2-ENGINE-5231, High / Medium; amends
  R2-ENGINE-2794 and R2-SESSION-778).

Second-game saves, set 4, where it touches this page (EN and RU `allods2.exe`). The reach byte +0x12c starts at 1 and holds the
last equipped weapon's reach byte; no installed Units row names two items (R2-ENGINE-5400, High; amends R2-ENGINE-1144). LOAD
reads a unit's whole effect list back with the saved remaining times; that no later step of LOAD drops one is Medium. By the code
a victory ends those effects (R2-ENGINE-5404, High / Medium). The Group constructor stores no group number +0x1c, and no store was
found after 12 of its 15 calls, those of the hero, placement and companion producers among them. So a group made in play has
whatever number the memory held, not 0, and the party's Groups carry such a value (Medium) from mission to town and through SAVE
and LOAD (R2-ENGINE-5406, High / Medium; amends R2-ENGINE-2280). A save can hold an unfinished area effect with its pulse count
and countdown: 30 of row 14 were found, 27 of them in saves of a game the engine had started, and no Blizzard. That a loaded
Blizzard goes on with its saved count, at new places, is Medium by the code (R2-ENGINE-5407, High / Medium / Unknown). No save
holds the random generator's state. A town LOAD leaves it seeded from timeGetTime, a mission LOAD seeds it again with time(0), in
whole seconds, when it makes the AI machine (Medium) (R2-ENGINE-5408, High / Medium). The other claims of the set amend or build
on claims cited here and change no rule of this page: the start value of a timed inn delivery (R2-ENGINE-5405, High / Medium /
Unknown; amends R2-ENGINE-2367); the order of the campaign save blocks (R2-ENGINE-5401, High / Medium); the client's animation
count, which is not saved (R2-ENGINE-5402, High / Medium); the mode test before EnterInn (R2-ENGINE-5403, High); the 22 raw bytes
of a Building (R2-ENGINE-5409, High / Medium).

Second-game saves set 2 (additions): preference bytes at LOAD and Formation Mode, campaign saves, a dead creature's strike fields, view and
clock at LOAD, Pointer +0x6c, character writes within 15 s, item stacks, file tails, map choice view, extra list, turn counter, town LOAD and references
to a removed target (R2-ENGINE-5280, R2-ENGINE-5281, R2-ENGINE-5282, R2-ENGINE-5283, R2-ENGINE-5284, R2-ENGINE-5285, R2-ENGINE-5286, R2-ENGINE-5287, R2-ENGINE-5288, R2-ENGINE-5289, R2-ENGINE-5290, R2-ENGINE-5291, R2-ENGINE-5292, R2-ENGINE-5293; amending R2-SESSION-164, R2-SESSION-341, R2-SESSION-562, R2-SESSION-600, R2-ENGINE-271, R2-ENGINE-621, R2-ENGINE-667, R2-ENGINE-668, R2-ENGINE-723, R2-ENGINE-760, R2-ENGINE-1846 [routine names partially retracted, R2-ENGINE-5220], R2-ENGINE-1988, R2-ENGINE-2022, R2-ENGINE-2392, R2-ENGINE-2394, R2-ENGINE-2396, R2-ENGINE-3729).

## Second-game client set 3: Alt letters and signpost names (additions)

Alt+S saves a screenshot and never reaches the server; the letters that send message 0x46 sub 0x80 are B..Y without S (R2-ENGINE-5378, High / Medium; amends R2-ENGINE-304). A signpost wholly out of sight stays drawn on explored ground but is not hovered and shows no name, unless its owner's relation bit 8 is set (R2-ENGINE-5376, High / Medium). A structure wider than one cell is judged by its last known column. An unseen unit is neither drawn nor named, unless its owner's relation bit 8 is set and its +0x1b8 bit 0x80 is clear. The minimap repaints only when the tick count differs by 11 or more from its stored one, which message 0x408 resets (R2-ENGINE-5375, High; the gate is R2-ENGINE-4175's). The item Quest Documents (0xe4d) put on a sheet slot opens the documents page; in the local phase 2 the idle routine then skips the local steps, so the mission stands still (R2-ENGINE-5377, High / Medium).

Second-game campaign set 1, where it touches this page. Party producer rows (R2-ENGINE-5430); check 5 reads the state word, and
a unit at health exactly 0 dies in the actor step only at the countdown end with kind +0x4a above 1, while the summon limit kills at
any health (R2-ENGINE-5431); the Hall multiplier counts deaths (R2-ENGINE-5432, amends R2-ENGINE-775 and R2-ENGINE-1067); the trap target of map 53 is open ground (R2-ENGINE-5433); the
map header decides the cheat gate Session +0x74 after a fresh start, not after a campaign LOAD (R2-ENGINE-5434, amends R2-ENGINE-296 and
R2-ENGINE-3708); the failure text list
(R2-ENGINE-5435, amends R2-ENGINE-629); the win flag's stores and the exits that test it (R2-ENGINE-5436, amends R2-ENGINE-422);
trigger bytes 0..127 have no reader found (R2-ENGINE-5437); the remap behind a report is 13/16 a channel (R2-ENGINE-5438, amends
R2-ENGINE-1301, R2-ENGINE-1302 and R2-ENGINE-5379); movie frame and codec (R2-ENGINE-5439, R2-ENGINE-5440, which amend R2-ENGINE-1307,
R2-ENGINE-095 and R2-ENGINE-096). The grades are on those claims.

## Mage support casts, scrolls, sight below zero and the dead hero

- Spells with no area, damage or effect value are drawn like any other: Control Spirit without a corpse on the victim's cell does nothing, Teleport at an own ground unit normally does not move the mage, Summon places a creature near the mage; the mana is spent (R2-ENGINE-5480, High / Medium, amending R2-ENGINE-1248).
- A computer mage has its own Shield arm: unhurt, Heal and Shield in the book, mana above 10, nobody wounded in the Heal list, no Shield on it; full mana is not needed. An idle Group pass tries it once per 16 ticks, and the post-step of the same pass can replace the prepared cast by a walk (both Medium) (R2-ENGINE-5481, High / Medium).
- A scroll leaves the bag at use and is destroyed at the wind-up's end. Death during the wind-up clears the state before the return head runs, so the scroll goes back into the dead caster's bag, also after the rays of Prismatic Spray were applied (outcome in play Medium) (R2-ENGINE-5482, High / Medium).
- The book getter tests no receiver, so a null book reads address 0xC and faults (Medium for the unmapped page). The writers of the mage bit read also store a book, but the Humans constructor sets the bit before the items and builds the book after them (R2-ENGINE-5483, High / Medium).
- Outside the campaign the client adds two message lines when the player's hero falls below -40 health, rows 0x44 and 0x45 of `patch.txt` (RU can drop the first), and deselects the body; no call seen moves the view (Medium). Space then only sends request 0x4b and leaves the panels alone (R2-ENGINE-5484, High / Medium, amending R2-ENGINE-1908).
- A sight byte that wrapped below 0 gives the server scan a budget for all 19 rings, while the owner's client reads the word as negative and uncovers nothing on level ground (Medium for the outcome in play). The ring loop stops after a ring with no marked cell (R2-ENGINE-5485, High / Medium, amending R2-ENGINE-502).
- Two Light clouds over one creature do not add up: the larger reduction holds while both pulse, without a gap when their phases differ, and at most 31 updates past the last strong pulse. The weaker cloud takes over only when it was laid later on that cell: when the cloud that holds a shared cell ends, the other no longer reaches that cell (R2-ENGINE-5486, Medium).
- The Heal list never holds a Dragon (movement type 3), so of a wounded allied Dragon and a wounded allied ground unit in range the ground unit is healed. The list's filter drops an invisible ally that no unit of the mage's group has within its command byte `+0x71` (R2-ENGINE-5487, High / Medium).

Joined questions of both games, where they touch this page (second game). A map-placed creature's owner is a registered Player, whose key is at least 1 while one of 1..31 is free, so its card grade is 0 before and 1 after two credited kills (R2-ENGINE-5500, High / Medium). The RU arm of message 0x92 code 1 shows text 0x81 for 3000 ms only with the `-trace` flag (R2-ENGINE-5501, High / Medium). Script action 24 passes its power to the caster's sphere skill unchanged; 0 stays 0 (R2-ENGINE-5504, High). A Russian word in a script message picks its own glyphs only as code page 866 bytes in the RU client (R2-ENGINE-5505, Medium: map text taken as unconverted, glyph shapes not seen). In 25 original saves, none known as RU, Player 0's automatic-casting byte `+0x20` is 0xff before the first mission and 0x19 from the first mission on (R2-ENGINE-5506, High / Medium; amends R2-SESSION-600). The sell button sends nothing for a total of 0; the server compares no sum with 0; whether installed goods give a negative total is Unknown (R2-ENGINE-5507, High). A release over the mission strip takes its cell from x; the sign of y decides the two ends (R2-ENGINE-5508, High).

## First-game cross-reference (not evidence for this page)

- Over a held adjacent attack `actor+0x6c` ends its updates as C, C-1 .. 1, r on the blow update, r-1 .. 0, then 0 and C again, the last two Medium; C is the charge byte `+0x134` (AI-1540, High / Medium).

## Escort end, building swing, tick order and map rows (second game)

- An escort (order 8 or 0x11) whose subject has action 0x10 is released on its first selector call: order 0xc, command +0 = own cell, +8 = 0, +0x50 = 1, subject pointer kept (R2-ENGINE-5460, High / Medium).
- An invisible attacker's swing start sets its id-12 counter to 1 for a Building with an owner and exits first for one without; the building strike has no effect walk (R2-ENGINE-5461, High / Medium).
- The strike distance has three direct callers, all in the strike; targeting, gate, walk and score use the edge gap, 13 sites a root (R2-ENGINE-5462, High / Medium).
- Programme 4 rewrites a walking member's +0xa with its own value and sets +8 to 1 each pass; +0x50 goes to 1 at the member's goal or route end; the planner that can follow stores +8 again; the picture of three passes is Medium (R2-ENGINE-5463, High / Medium; amends R2-ENGINE-1986).
- A new Player goes to the tail of the Player list, so the groups of the Player with the earlier type-5 record run first on every pass (Medium: builder order) (R2-ENGINE-5464, High / Medium; amends R2-ENGINE-1980).
- The RU unit builder adds type-6 rows to the registry in file order and has the five skips of the EN builder (R2-ENGINE-5465, High; amends R2-ENGINE-1325 and R2-ENGINE-2283).
- The type-10 pass runs only inside the map build, for non-empty groups of owners with +0x2c set, when map dword 0x84 exceeds 1; a root map takes that route at a host start and no LOAD was found to reach it (R2-ENGINE-5466, High / Medium; amends R2-ENGINE-509 and R2-ENGINE-1816).
- The RU character list compares file times as the EN one does (R2-ENGINE-2634): equal times stay in find order. App +0x5d8 (RU +0x63c) gets 2 in two routines, each with one direct caller: new campaign and menu LOAD (R2-ENGINE-5467, High / Medium; amends R2-ENGINE-2634).

Second-game runs of the original, set 1 (EN), where they touch this page.
Completing objective 2 of mission 20 starts sound entry 0xe once and adds no message line (R2-ENGINE-5520). A message line lasts its own duration, 30000 ms for event 250 (R2-ENGINE-5521).
The Hall death total grows by 1 per hostile death; a known corpse seen again adds nothing, and a LOAD ends at the saved total (R2-ENGINE-5522, High / Medium; amends R2-ENGINE-5432).
The message log keeps 14 entries and drops the oldest (R2-ENGINE-5523, High / Medium); Alt+H, Alt+I and Alt+U gave 6, 10 and 9 lines (R2-ENGINE-5260).
The tick counter of the view did not restart at a LOAD or at a second mission (R2-ENGINE-5250).
A held Shield shows after LOAD (R2-ENGINE-5347).
The first button of the End Quest page is dead before a win and live after it (R2-ENGINE-5436).
The failure page with two wrapped lines has 296 rows, and the screen behind it is at 13/16 (R2-ENGINE-5438).
In a run the newest shop purchase stood in front of the earlier ones; the bag's insert index +0x1c gives the place (R2-ENGINE-5524, High / Medium: a sort is not excluded).
In the inn one click selects a hire seat and a double click hires (R2-ENGINE-5071); the seat card and the mission unit show the same numbers (R2-ENGINE-5076); the hero panel swaps in the rectangle x from left + 0x80, 0x24 rows high, and on Tab (R2-ENGINE-5073); the companion seat is headed by a name, a hire seat by Mercenary (R2-ENGINE-5430).
Fire Wall and Fire Ball burn trees: an entry of 22 counts on tree cells only, then a burnt trunk, also after a LOAD in the same process (R2-ENGINE-5525, High / Medium; amends R2-ENGINE-5106). A Blizzard makes 32 pulses and goes on with its saved count after a LOAD in the same process (R2-ENGINE-5526, High / Medium; amends R2-ENGINE-5407).
The Kaarg gate requested one sound as the pointer came on and one as it left; the shut gate of town 1 requested none (R2-ENGINE-5191).
The group radius draw (-1, 1) came 7 times in the first pass of mission 30 and 4 times in that of mission 20, and later singly; the pairs followed memory writes (R2-ENGINE-5110).
With an attack spell lit in the open book, Ctrl and a click on a unit that is not at war give the weapon attack, not a cast; a plain click selects the unit (R2-ENGINE-5527, R2-ENGINE-5941).
No player input for a patrol was found: six of the eight order buttons and key P give none (R2-ENGINE-5103).
Structures of five classes light the ground at their footprint when Dynamic lighting is on (R2-ENGINE-5261).
At 1024x768 the movie picture is (192,204)-(832,564) on black (R2-ENGINE-5439).
In two missions run the objectives window shows a common caption line, the mission name, the text, objective rows if there are any, and OK (R2-ENGINE-4138).
The Drop Gold window reads its text as a decimal number with fraction and exponent, clamps it to 0..purse and drops the fraction; what a text without a digit gives is Unknown (R2-ENGINE-5550, High / Unknown).
Alt+U sums dword unit +0x1c: a creature's experience value, a hundredth of a human's skill experience; one of its rows is blank (R2-ENGINE-5551, amending R2-ENGINE-5260).
The title of the failure page starts at the left, (40,48), in light grey (R2-ENGINE-5552, amending R2-ENGINE-1303).
The first scan for a bird or another animal is due at once; the delay of 5000 to 9681 ms follows only a sound, and a LOAD does not reset it (R2-ENGINE-5553, High / Medium).
With Smoothing off, of the units only type 0x45, the Ghost (Medium), keeps its boundary picture. An effect can keep its boundary on the default arm (R2-ENGINE-5554 as amended).
Matrix bit 0x10 gives sight: the receiver sees with the owner's units, sees its invisible units, also on the minimap, and gets card grade 7; no order test of it was found, and no installed action 10 sets it (R2-ENGINE-5555, High / Medium).
Every well that is not full gains one charge per 960 session ticks, in sight or not (R2-ENGINE-5556, amending R2-ENGINE-1817).
A gold drag starts at a purse of 0 or below too, with 0 or the negative sum in the hand; the amount window opens only on a double click (Medium) with a purse above 0, never by Shift (R2-ENGINE-5557).
Variable 0x301, which the gate of town 1 needs, has one store of 1, the inn talk of topic 10; in play that is the stage-10 speaker in that town (Medium) (R2-ENGINE-5558).
On a networked map the death call of a hero sends the sack, if one is made, and then the health; the two lines normally come with that health record (Medium). The return waits for Space, and the sack stays until a pickup (Medium) (R2-ENGINE-5559, High / Medium, amending R2-ENGINE-5075).
The queued victim at command +0xc enters unit +0x5c at strike start. Planners can replace the queued value during a strike (Medium for callers). A fresh command block clears it. SAVE stores both. EN post-load checks both slots for any holder stage when the unit hook runs and mover fixup returns. A miss clears the active slot and preserves the queued number. Replacement before the order-3 read remains Unknown (R2-ENGINE-5580).
The RU arms of messages 0x42a and 0x42b have the English test at other offsets (R2-ENGINE-5581, amending R2-ENGINE-1910).
RU drops the first death line only in a game joined through its connect window, which the globe of its main menu opens, with `ishat` and `deathmatch` on (Medium) (R2-ENGINE-5582, amending R2-ENGINE-5484).
Alt+U prints the heading, a blank row, broken units, Humans, the types in ascending order, the monster total and the mission total (R2-ENGINE-5583, amending R2-ENGINE-5551).
The failure title is left aligned in both roots, with no stored offset (R2-ENGINE-5584, amending R2-ENGINE-5552).
The walk to a well is order 0xf with no count of its own; it ends after one use or by a new order, not by an empty route (R2-ENGINE-5585, High / Medium).
In the shop a gold drag takes 1, with Shift all, at any purse, and opens no amount window; the inn has no gold to drag (R2-ENGINE-5586, amending R2-ENGINE-5557).
Type-3 value v draws row v - 1 of the map-object registry, and no two rows share File and Index; the pass is the same for all (R2-ENGINE-5587, amending R2-ENGINE-2135).
The mission entry outside the campaign loads `quest.txt`, not in mode 2; there is no mission text and no objectives, and the texts of an earlier campaign mission stay in memory (R2-ENGINE-5588, High / Medium, amending R2-ENGINE-613 and R2-ENGINE-2141).
A type-9 record of mode 8 with dword +4 at 0 adds one spell to one unit's book and changes no mana, power, chance or reuse time (R2-ENGINE-5589, amending R2-ENGINE-1292).
Hall documents (R2-ENGINE-5640, amending R2-ENGINE-2619): after start-up only LOAD puts rows in the document list; the picture adder and the array archive have no direct caller (Medium: a computed call is not excluded).

Hotkey cells (R2-ENGINE-5641, amending R2-SESSION-779): a campaign New Game neither clears nor loads the nine cells, so they are zero in a fresh process and keep the old bindings after a campaign in the same process (Medium, no run).

A building as target (R2-ENGINE-5642, amending R2-ENGINE-2980): a click in the main view gives no attack order on it, but a minimap click in view mode 1 or 6 on its own cell does, with no class test. Structure kinds 0x21 and 0x25 behave the same.

A mage with a weapon Spell on a building (R2-ENGINE-5642, amending R2-ENGINE-2591): the order comes from the player's minimap click only (Medium), and the EN apply has the RU damage arm (damage Medium).

The attack score sees a building only after the player's minimap click; script operands name units (R2-ENGINE-5642, amending R2-ENGINE-3326; Medium).

Orders 0x18 and 0x19 (R2-ENGINE-5643, amending R2-ENGINE-4060): the two unreferenced setters are in EN the only stores found of these values, and the unit copy keeps a value it finds (Medium: linear decode).

Unit class 0x18 is typeID 24 of 15 Humans rows. The order 0x18 planner counts such a unit when it has found a target; the unit pointer it keeps has no reader (R2-ENGINE-5643, amending R2-ENGINE-1896; Medium).

Items placed by a map (R2-ENGINE-5645, amending R2-ENGINE-4235): both `allods2.exe` leave the effects, the capacity word and the flag alone, also above capacity; the a2server map stage calls no lowering routine (Medium).

Shop page (R2-ENGINE-5646, amending R2-ENGINE-4236): in campaign mode the page is the scenario library's current town ID, not the building kind.

Inn offers (R2-ENGINE-5644): a group that an Outpost re-created keeps the offer flags, the quest key, the owner and the template levels, and the two EN Inn blocks that test groups do not exclude it; its first member and that member's cell can differ (Medium).

- Second game: on the RU server Heal and Drain Life take their amount from the Spell's base and spread bytes after the x4 of game types 1 and 2, not from the power factor; the EN and RU client apply bodies hold no game type test (callees unread) (R2-ENGINE-5610, High / Medium, amending R2-ENGINE-4264).
- Second game: the RU hit hook and its server twin have five call sites with equal tests: resolver and area record need both owners and a session gate, point effect and Drain Life only owners, the Prismatic list nothing; the EN resolver site has no session gate (R2-ENGINE-5611, High / Medium, amending R2-ENGINE-845).
- Second game: a hosting client (EN; Medium for the RU record) reads its own character file with no length compare: past 65,538 bytes it overwrites a text array, past 66,082 the connection object; in play the EN server then ends by a fault (R2-ENGINE-5612, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).
- Second game: a client that is removed by record 0x97 or loses its link closes its windows, ends the mission and opens the session window of its transport; no page tells why (Medium). The RU server has the arm of the Multiplayer Church (R2-ENGINE-5613, High / Medium, amending R2-ENGINE-5436 and R2-ENGINE-1913).
- Second game: no relative branch, stored address or RVA reaches the sweep of flagged character files in RU or EN; that it never runs is Medium (R2-ENGINE-5614, High / Medium, amending R2-ENGINE-4586).
- Second game: on the RU server in game types 1 and 2 a picked-up Protection, Bless, Shield, Haste or Invisibility scroll casts its spell at power 50 (SuperScroll 100) on the picker, and a scroll of another name stays an item; in type 2 the carrier of the enemy rune gets nothing, the enemy rune is taken by touch and the own one goes home (R2-ENGINE-5615, High / Medium, amending R2-ENGINE-4566).
- Second game: in EN and RU the number of a `[maps]` entry limits a map's time in the server-only mode to number x 57600 session ticks; its parser has no key for a game type or another time limit (R2-ENGINE-5616, High / Medium).
- Second game: the RU client shows notice codes 0xc and 0xd as a countdown for 5000 ms, keeps the arena score through 0x5a, 0x5b and 0x5c and leaves the map on 0xc3; the EN client has no arm for them (R2-ENGINE-5617, High / Medium, amending R2-ENGINE-4582 and R2-ENGINE-4583).
- Second game: Message 0x46 writes no unit health in EN, RU or the RU server (Medium for deeper callees): sub-codes 1 to 4 set retreat thresholds, formation, a player byte and a unit byte, and 0x80 is a diagnostic in EN only (R2-ENGINE-5618, High / Medium, amending R2-ENGINE-1499).
- Second game: a walking client unit moves on every update and lands on the next cell's centre on the last; its projected offsets are those of the last projection, so the centre test passes one update after a frame that showed it there (Medium for the frame order) (R2-ENGINE-5619, High / Medium, amending R2-ENGINE-4398).
- Second game: no direct branch or stored address in the RU server reaches its own-file loader (that it never runs is Medium); a hero comes in the join record, and a bad one is refused with code 5 (R2-ENGINE-5620, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).
- Second game: the RU server's sack pass tries one SuperScroll sack for game types 1 to 3 below an eighth of half the map width, 1 pass in 21 (even draw: Medium), at a random cell 10 cells inside the map, and the cell can refuse it; type 0 tries a common sack below half the width (R2-ENGINE-5621, High / Medium, amending R2-ENGINE-4447).

On the mission strip a motion with the button down takes the cell under the pointer, one unit or with Shift all, with no distance test. A release on the strip sends 0x22, on the old cell too; a double click (Medium) uses or wears one unit (R2-ENGINE-5670, High / Medium).
The hero panel of a mission is the shop's class. Motion over a worn item lifts it; a release anywhere on the panel puts it on again. It serves the one selected human-class unit of the player, hero or not (R2-ENGINE-5671, High / Medium, partially retracted: hired men have other classes).
A double click (Medium) drinks a potion, returns a scroll to the strip and starts aiming, and uses up a book for a mage without that spell; `Quest Documents` goes back to the strip. No town test was read: the same use routine runs in a town (Medium for lasting effects), and a scroll there only sets the cast mode (R2-ENGINE-5672, High / Medium, amending R2-ENGINE-5377).
By the order read (Medium) the own minimap mark takes the number of the join in a new game (light blue) and the saved map colour after Restart or LOAD (green); no sweep of stores to the client field was made (R2-ENGINE-5673, High / Medium).
Key A reads 24 cells, of which EN allows 14 and RU 12 (R2-ENGINE-449), and the chosen row must be in the unit's mask. A known row 28 or 29 has no icon or key, and no player route read casts it (Medium) (R2-ENGINE-5674, amending R2-ENGINE-4670).
By the maps' own relations no placed static of an installed map opens fog for map player 1 at the start: his own statics are kind 33 with scanRange 0 (column Medium), and no owner that shares sight with him has one (R2-ENGINE-5675, High / Medium, amending R2-ENGINE-648).
The inn's offer counter is not saved and is 0 after LOAD (Medium for writes through an index or a block copy, R2-ENGINE-5772); the first building pass runs in the first session tick that finds the saved Session +4 mod 16 equal to 12 (R2-ENGINE-5676, High / Medium).
The EN program holds the connect settings too, `hatip` and `ishat` without a game type, and its connect window clears `ishat` (R2-ENGINE-5677, amending R2-ENGINE-5582).
A unit without a target whose owner dword +0x2c is 0 gets prepared 0, or 8 when it is a mage with a support spell to cast; the look-around (0xb) is only for owners with a nonzero +0x2c (R2-ENGINE-5700, High / Medium).
The cast message of a casting building's temporary unit is sent only for Delivery 2 spells, with the unit's cell: type 0x8b, or 0x8c for row 11 (R2-ENGINE-5701, High / Medium, amending R2-ENGINE-2807).
An action number whose node was not built is appended to the trigger as subscript 0, the first built action (R2-ENGINE-5702, High).
A unit placed at health 0 is in state 0 from its first step, counts N steps down and dies at step N + 1 when its kind is above 1 (R2-ENGINE-5703, High / Medium).
A closed next waypoint holds the unit when the wait test gives 1 or 2, and at 0 gets the local search that an open cell also gets; a new goal or 17 local searches (Medium) renew the far route (R2-ENGINE-5704, High / Medium).
The click pickup order carries the first shown cell of the hero's strip; the server stores it as the bag's insert index +0x1c and inserts picked-up items there, while equal stackables merge (R2-ENGINE-5705, High / Medium, amending R2-ENGINE-2977 and R2-ENGINE-5524).
A cast order clears the movement target +0x7c; the first approach step at a cell centre out of range stores the cast target there (R2-ENGINE-5706, High).
While the key resolves, the projectile updates its aim from the target's footprint centre. On a later miss the EN default moving picture uses the last valid aim (High). Aim on a weapon shot’s first lookup miss and the response of special pictures remain Unknown (R2-ENGINE-5707).
An attack order given during a strike stores its target in command +0xc; the strike under way still hits unit +0x5c, and the next strike start copies the new target (R2-ENGINE-5708, High / Medium, amending R2-ENGINE-556).
Equipping any weapon with a tag-41 effect, a hire's row weapon too, builds the Spell and stores it in Weapon +0x84 (R2-ENGINE-5709, High, amending R2-ENGINE-906).
The Teleport picture at the caster takes the caster's place at the first state 8 update, before the move message in normal play (Medium), and does not follow (R2-ENGINE-5710, High / Medium, amending R2-ENGINE-705).
Sfx 500 + ID of state 8 is played at the unit's live position (R2-ENGINE-5711, High / Medium).
A strike that casts the weapon's spell for a unit without bit 4 calls the spell's apply, not the cast routine; that no cast message is sent is Medium (R2-ENGINE-5712, High / Medium, amending R2-ENGINE-901).
A cell effect of ID 51 finds no picture type and plays no sound in the creation arm; only ID 23 is excepted by number (R2-ENGINE-5713, High / Medium).
After LOAD Weapon +0x84 holds the Spell that was saved, or 0 when none was; LOAD builds none from a tag-41 effect (R2-ENGINE-5714, High / Medium, amending R2-ENGINE-906).
The RU hire creator builds the Spell of a castSpell effect while it equips the row's weapon (R2-ENGINE-5715, High).
The marks of the four protections show frame c mod 6, where c starts at 0xffff and falls by 1 per overlay call (R2-ENGINE-5716, High / Medium).
A map creature's book comes from Units values 0x30, 0x32, 0x34 and, replacing it, the knownSpells mask 0x38 (R2-ENGINE-5717, High / Medium).
List +0xa88 holds the candidates with health below 1, moved out of +0xa68 in its order (R2-ENGINE-5718, High / Medium).
A following picture whose target is not found keeps its place and frame while counter and lifetime run on (R2-ENGINE-5719, High).
Casting buildings walk the world unit list from its head, in the order units were placed, and draw one of the units in range at random (R2-ENGINE-5720, High / Medium, amending R2-ENGINE-1560).
A follower measures the larger-axis distance between the anchor cells, approaches above R and steps R cells away below 2, for order 8 only with no attack or cast prepared (R2-ENGINE-5721, High / Medium).

No check box of Game Options has a hover text; the Speed slider and the three radios have one (R2-ENGINE-5730, High, amending R2-ENGINE-5286).
Before its first stamp a loaded unit's +0xc8 and +0xcc hold what the heap left (Medium), so its first centred update after a projected frame stamps if the owner gate passes and +0x10a is not 0, as a rule before the 32nd tick; the refresh counter is not reset by a LOAD (EN) (R2-ENGINE-5731, Medium, amending R2-ENGINE-2832).
Map objects are drawn from the view plus a margin with no map test: at most cells x 4..W-5 and y 4..H-1 while the scroll set the origin; a LOAD stores the saved origin without that limit (EN; reach after it Medium) (R2-ENGINE-5732, High / Medium).
Global map: a skip with no travel running writes nothing (R2-ENGINE-5733, High).
Global map: the first travel paint after the press draws up to 8 dots and leaves progress 16; only the page's entry clears the Cross counter (R2-ENGINE-5734, High, amending R2-ENGINE-5162).
Generator: a hero click replaces the name only for another hero than the last and only when the field holds a default name byte for byte; an empty name stays (R2-ENGINE-5735, High, amending R2-ENGINE-285).
Generator detail page: a held button steps a statistic again after more than 150 ms and then each time more than 66 ms have passed; the held second press of a double click does not repeat (R2-ENGINE-5736, High).
A LOAD into a town opens the square by its own entry, so the square's tip appears after each such LOAD while TipsMode is on (R2-ENGINE-5737, High).
The click on the gate of town 1 asks for variable 0x301 only: 0 opens the dialogue `plagatguard`, else it leaves for the global map; no places are counted (R2-ENGINE-5738, High, amending R2-ENGINE-5558).
Town 1 square: the pointer requests a sound at the shop, the inn, the gate and the menu, not at the school or the four figures; the first hover of a visit off a shut gate requests Guard2, wherever it is (R2-ENGINE-5739, High).
Shop shelf: a whole item taken leaves an empty record at its index and an empty cell; later items stay. The hero row and the deal table close the gap (R2-ENGINE-5740, High).
Fog: a cell with unequal corners is darkened per pixel by linear interpolation of the corner levels 0, 4, 8 and 16, rounded to one of 17 table rows, with no dither (R2-ENGINE-5741, High, amending R2-ENGINE-4176).
Drop Gold sets only its text `0` at each opening; the caret stays where it was and focus moves on by one control. Held gold released on the map goes to the first selected unit's cell, or to that of a human-class unit under the pointer within 2 cells (R2-ENGINE-5742, High / Medium).
When the first selected unit is deselected with an item in the hand, the item goes back into the mission strip at the first shown cell, or to an equal stack (R2-ENGINE-5743, High).
Documents page of a mission: Enter closes it through the focused button; Escape, Page Up, Up and Down do nothing (R2-ENGINE-5744, High).
Damage number: font2 in the unit owner's colour, 1000 ms, and damage of one tick adds up (R2-ENGINE-5745, High, partially retracted, amending R2-ENGINE-4176). It rises 2 pixels a tick and drifts 1 pixel sideways, right for the player's own unit, left for another; about 16 to 64 pixels up in all, by game speed (R2-ENGINE-6351, High / Medium, amending R2-ENGINE-5745).
Base button: the character after the first single tilde of the label, in lower case, replaces the hotkey passed by the caller (R2-ENGINE-5746, High).
Menu window shadow: 8 pixels right and down, through table row 6, so 10/16 of each colour channel stays (R2-ENGINE-5747, High / Medium, amending R2-ENGINE-1302).
Generator, first page: typed characters go to the focused name field wherever the pointer rests, and the second press of a double click does nothing (EN; RU slot table not listed) (R2-ENGINE-5748, High).
Mission LOAD: the light is set for the saved minute with the time flow option in force before the LOAD; the saved option first acts at a later 20-minute step (EN; RU join not read) (R2-ENGINE-5749, High / Medium).
The screenshot key Alt+S (Medium: 0x104 is WM_SYSKEYDOWN) is handled by the application window with no test of the screen (R2-ENGINE-5750, High / Medium, partially retracted on its second caller only).
Hall of Fame: its key slot has no arm for Escape and no other handler was found that acts on it (Medium); Enter closes it through its button (R2-ENGINE-5751, High / Medium).
Town square with the pointer at rest: the paint makes the first hover call once more than 67 ms have passed since the last one (R2-ENGINE-5752, High).
Mission tip window: Close and the next tip message (with TipsMode on) delete it; no deletion by a LOAD or a mission end was found, so an open tip stays (Medium: other routes not all read) (EN) (R2-ENGINE-5753, High / Medium, amending R2-ENGINE-310).
The mission strip shows the pack of the one selected unit with the human bit (types 0x20..0x3f); otherwise it draws main.txt row 0x33. Hires 1..7 have other types and get the text, and the hero panel does not serve them (R2-ENGINE-5754, High / Medium, amending R2-ENGINE-5671).

- Second game: in the arena of the RU server a kill of a person by a living person gives the killer 1, allies included; a death by a monster, or by a killer who has fallen, takes 1 from the dead. The key `fraglimit` of `[settings]` sets the limit; the shipped files have none (R2-ENGINE-5760, High / Medium, amending R2-ENGINE-5617).
- Second game: the arena's result window is centred, with a title by the reason (1 score, 2 time), the players by falling score, the own row in another colour. The -50 of the round's end does not reach a hero whose fall is over (state 0x10): he left the owner's unit list; his score is cleared and he asks for the return as usual (R2-ENGINE-5761, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4583, partially retracted: when a living hero dies).
- Second game: unit word +0x94 is the current health and +0x96 its maximum: the damage object subtracts the blow from it (R2-ENGINE-5762, High, amending R2-ENGINE-4583).
- Second game: the countdown line plays `Sfx15` "message" and has the common colour of message lines, white by default (R2-ENGINE-5763, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: on the RU server Slow in game types 1 and 2 takes power / 10 from the speed for power x 16 ticks; in types 0 and 3 the client's rule holds (R2-ENGINE-5764, High).
- Second game: a scroll of the kinds of R2-ENGINE-5615 acts at the pickup only in game types 1 and 2 of the RU server, once for a stack (Medium), which is then gone whole; in types 0 and 3 it goes to the bag (R2-ENGINE-5765, High / Medium, amending R2-ENGINE-5615).
- Second game: the RU server loads the next `[Maps]` entry by itself after the last human Player is gone, in a new session; the clients have to join again. The server-only mode of the EN `allods2.exe` goes to its main state (both Medium) (R2-ENGINE-5766, High / Medium, amending R2-ENGINE-5616, R2-ENGINE-4581).
- Second game: `allods2.exe` sends no countdown, in its server-only mode neither (R2-ENGINE-5767, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: the death call of `allods2.exe` makes a hero's sack before it reads a mode, in single player as on a network, without gold. The RU server keeps the worn items in game types 1 to 3; the bag falls in 1 and 2 and stays in 3 (R2-ENGINE-5768, High / Medium, amending R2-ENGINE-5075, R2-ENGINE-1864).
- Second game: a cell refuses a sack when bit 0 of plane two is set: blocking building cells, statics, impassable tiles and water, the map's border and a Wall of Earth (Medium: no other setter was found); a unit does not refuse it (R2-ENGINE-5769, High / Medium, amending R2-ENGINE-2910).
- Second game: no durability was found in items (Medium: byte +0x47 has no known use, copied pointers and worn armour were not followed): no field read is lowered in a fight or by a death (R2-ENGINE-5770, High / Medium, amending R2-ENGINE-5075, R2-ENGINE-2340, R2-ENGINE-1867).
- Second game: a network hero whose body was raised by a spell can still return (Medium: his object is never reused): the raise builds another unit and leaves the hero's health at -10001 (R2-ENGINE-5771, High / Medium).
- Second game: no step of a LOAD was found to write the inn's offer counter after the constructor's 0 (Medium) (R2-ENGINE-5772, High / Medium, amending R2-ENGINE-5676).
- Second game: the session's sack pass goes from the oldest sack to the newest; SAVE and LOAD keep that order (R2-ENGINE-5773, High / Medium, amending R2-ENGINE-4446).
- Second game: a weapon spell of a fighter's strike sends no cast record and has no cast sound; as a spell only an area picture sounds (513 for Fire Ball; Medium) (R2-ENGINE-5774, High / Medium, amending R2-ENGINE-901).
- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).
- Second game: the client drops a strike record while the unit's picture still runs; nothing is queued (R2-ENGINE-5776, High / Medium).
- Second game: the damage of every area spell with damage (Fire Ball, Wall of Fire, Blizzard, Acid Stream) reaches the blow resolver and its hook with the caster; the area routine then calls the hook a second time (R2-ENGINE-5777, High / Medium, amending R2-ENGINE-2534).
- Second game: the recount of group activity runs in the spell apply for Summon (25) and Animate Dead (22) only (R2-ENGINE-5778, High, amending R2-ENGINE-4543).
- Second game: an idle mage of the player asks for a support cast once per group pass, every 16 ticks, when no enemy is a candidate (R2-ENGINE-5790, High / Medium, amending R2-ENGINE-4675).
- Second game: a local route search with no target, aimed at a cell closed by terrain, gives a route to the cheapest reached cell of the nearest ring of 1 to 7 cells round it, or none (R2-ENGINE-5791, High).
- Second game: a new unit's defence and absorption are 0 before the template; a Units value of -1 leaves the 0 (R2-ENGINE-5792, High, amending R2-ENGINE-2917).
- Second game: the spell words +0x28 and +0x30 that a nested choice left in the order record are written anew before any cast reads them (Medium: census); a left +0x60 = 1 is cleared by a reset, other paths untraced (R2-ENGINE-5793, High / Medium, amending R2-ENGINE-5141).
- Second game: for a unit larger than one cell the local search skips a neighbour when one cell of its square is closed in plane two, without a surcharge; a goal square held against the unit's mask stays unreached: a stand-in cell or no route (R2-ENGINE-5794, High / Medium).
- Second game: no Units row has a spell mask with maximum mana 0; Urd alone has mana without a mask, and stands once per root on map 110 (R2-ENGINE-5795, High).
- Second game: a mage following (order 0x11) at 2 cells up to its distance, and a player's idle mage, with or without a staff, reach the same idle heal choice when no enemy is a candidate: himself first, then the ally with the least share of health below 1.0 (R2-ENGINE-5796, High / Medium, amending R2-ENGINE-3768).
- Second game: the size-1 local search reads no word outside the band it clears; the ring search for a stand-in can meet words of an older search when the way is shorter than 24 cells (Medium) (R2-ENGINE-5797, High / Medium, amending R2-ENGINE-2879).
- Second game: a walk goal past the east or south edge is neither refused nor clamped: the route leads to the nearest reached cell or is empty, and the unit ends in order 0xc (Medium) (R2-ENGINE-5798, High / Medium, amending R2-ENGINE-4341).
- Second game: on the RU server a creature's blow gets no x4 of Bless in game types 1 and 2 (the x4 of a Bless caster's spell has no such test); Protections, Shield, Haste and Slow last power x 16 ticks there, and Teleport, Stone Curse and Invisibility spare a team's marked player in type 2 (R2-ENGINE-5799, High / Medium, amending R2-ENGINE-4263).
- EN walk and non-self attack reset action. Progress 1 restores action 3 before dispatch. A retained unit can lose HP after falling if both owners remain, the attacker lives, reach passes and the resolver returns positive damage. EN scripted removal sets +4c mask 8 and forces zero damage. With uninterrupted admission and a quiet mover tail, recovery ends on T. If incremented age exceeds two, progress clears on T+1. A surviving prepared plan can first run on T+2 without a hold (Medium, R2-ENGINE-5800).
- Second game: a script reference 10002 or 10003 is resolved once, at the map build. When the companion is absent, a check that names him is not made and its triggers read register 0, and an action is dropped and its trigger runs action 0 (Medium) (R2-ENGINE-5801, High / Medium, amending R2-ENGINE-107).
- Second game: when one press sends the book's record and then the scroll's, the unit casts once, from the scroll, without mana (Medium: both in one tick) (R2-ENGINE-5803, High / Medium, amending R2-ENGINE-4860).
- Second game: Urd has no spell book: his row gives none, and no type-9 element of an installed map has the mode 8 that would (Medium: no other book maker for him) (R2-ENGINE-5804, High / Medium).
- Second game: the shipped data gives an item at most 6 effect units, so the four bits of the record are never exceeded (Medium: sources taken to be complete) (R2-ENGINE-5805, High / Medium, amending R2-ENGINE-5287).
- Second game: the installed maps place four units at health 0, all of kind 1: unit 7 on map 101, units 46 and 47 on map 30 and unit 44 on map 50; checks 5 and 6 name unit 7 only (Medium: the two persons' kind) (R2-ENGINE-5806, High / Medium, amending R2-ENGINE-5703).
- Second game: the action-25 cells of maps 93 to 96 lie under Teleport Pads whose blocking mask is 0, so the event writer accepts them (Medium: by reading) (R2-ENGINE-5807, High / Medium, amending R2-ENGINE-4852).
- Second game: the row accessor tests no bound; the Inn's two item bags hold no row of MagicItems, so its class filter meets no potion, scroll or book (R2-ENGINE-5808, High, amending R2-ENGINE-4468).
- Second game: the random sack of a network game holds 0 to 3 items of price 10 to 500 where the draw allows: weapon 40, armour 25, shield 15, scroll or book 20 per cent (Medium); only an empty one, 1 in 4, gets gold, 100 to 500; EN, the RU draws alike, its item constructor unread (R2-ENGINE-5809, High / Medium, amending R2-ENGINE-4446).
- Second game: no named word of the map records of type 9, 10, 11 and 12 names a player (R2-ENGINE-5810, Medium, amending R2-ENGINE-3530).

- Second game: in the shop Shift is read at the first motion with the left button down, not at the press or the release: then the whole stack is taken, else one unit; a double click takes 1 (R2-ENGINE-5820, High).
- Second game: the spell book's popup has up to five lines: name, description and mana cost, Damage, Range, Duration, one special line; a spell known by a scroll alone has none (R2-ENGINE-5821, High / Medium, amending R2-ENGINE-444).
- Second game: the mission pointer is chosen by screen edge, order mode, armed spell, Ctrl and Alt and the thing under it; orders 3, 7 and 8 act at once and set none (R2-ENGINE-5823, High / Medium, amending R2-ENGINE-1190, R2-ENGINE-1191, R2-ENGINE-4884; R2-ENGINE-5823 is partially retracted: not only a held item wins over the arrow).
- Second game: a spell lit in the open book shows the hand over a unit not at war when it is one of seven attack spells that need a unit; in the order mode Cast the spell's pointer shows over every unit and asks no key (R2-ENGINE-5823, High).
- Second game: a chosen unit that knows a spell or carries a scroll of one is enough for the pointer's spell branch; its two masks are gathered at each counting of the selection (R2-ENGINE-7719, High).
- Second game: in EN a defeat does not wait for an open dialogue: the failure report is put over it at once, and the dialogue and the queue stay (R2-ENGINE-5824, High / Medium).
- Second game: client messages 0x7a and 0x6a make, resize and remove sacks on the ground; units come and go by other messages (R2-ENGINE-5825, High / Medium, partially retracted: the picture follows gold and pieces, not gold alone).
- Second game: (EN = RU) scroll bar: the window frame is repainted, then arrow, track, thumb, arrow from scrlbars.256, each over a shadow at (+4,+4) (R2-ENGINE-5826, High).
- Second game: a road sign's panel shows the same name for kinds 70 to 75, health 1000 of 1000 and `infowindow/pointer.bmp` (R2-ENGINE-5827, High / Medium, amending R2-ENGINE-853, R2-ENGINE-5135).
- Second game: the objectives window takes its title from `dialogs.txt` row 0x44 (R2-ENGINE-5828, High / Medium, amending R2-ENGINE-4138).
- Second game: on a map of more than one player, with the names option on, persons show their name and the targets of open inn quests two marker lines; in the campaign nothing is written over a unit (R2-ENGINE-5829, High / Medium).
- Second game: the backpack and book icons of the portrait panel act on the left button's release; a selection box being dragged then ends as a map click (R2-ENGINE-5831, High / Medium, amending R2-ENGINE-869).
- Second game: the hurt cues follow weapon blows, spell and area damage, effect type 6 and key U; key U takes 1 health from the player's hero (R2-ENGINE-5832, High / Medium, amending R2-ENGINE-863, R2-ENGINE-3814, R2-ENGINE-4448).
- Second game: a message without a part 1 for the hero opens with "Nothing to say"; Ok goes on to part 2 when there is one (R2-ENGINE-5833, High / Medium, amending R2-ENGINE-2759).
- Second game: the item under the pointer on the inn's left portrait is found by a pixel map of slot numbers, not by rectangles (R2-ENGINE-5835, High / Medium, amending R2-ENGINE-5070).
- Second game: the shop's spell book is the mission's: icons with covers, a pick on a press, a popup under the pointer; a double click on ten cells sends 0x1e for a book spell and 0x25, spending a scroll, for a carried one, with no shop test before the send; the effect in a shop is Medium (R2-ENGINE-5837, High / Medium, amending R2-ENGINE-444, R2-ENGINE-767).
- Second game (EN): after a conversation the inn is repainted and its page's enter is not called, so the seats stay until the next entry; Medium: repaint callees not listed (R2-ENGINE-5838, High / Medium, amending R2-ENGINE-967).
- Second game: the map's quest panel draws `subobj.256`: an empty box, a check, a cross for states 0, 1, 2, depiction Medium (R2-ENGINE-5839, High / Medium, amending R2-ENGINE-4523).
- Second game: F10 is a quick key like F4 to F12, with and without Alt (R2-ENGINE-5840, High / Medium, amending R2-ENGINE-5378). Shift and the key binds the thing under the pointer in the pack (R2-ENGINE-5840, R2-ENGINE-7949, High).
- Second game: a duration of n + 0.25 s prints n.3 and n + 0.75 s prints n.8 (R2-ENGINE-5842, High, amending R2-ENGINE-5314).
- Second game: town 1 and mission 10 are no nodes of the great map's road graph; the travel between them runs on the picture of the allod (R2-ENGINE-5843, High / Medium, amending R2-ENGINE-433).

- Second game: the new campaign's hero holds 11 in +0x50 from his constructor until the entry into mission 10, where the party placement `L2.01851` leads to the store of 12 in `L2.02686`; Player +0x10 and +0x14 are the 64-bit performance counter read when the character is made (Medium) (R2-ENGINE-5850, High / Medium, amending R2-ENGINE-4103, R2-SESSION-599).
- Second game: after the map build a computer group's record holds the mean cell of all members in words +0 and +0x28 and the spread in bytes +0x2d and +0x38 (20 when it is below the AI limit, else as computed), +0x30 = 0; the admission's recount sets +0x45; the first group turn comes after the automatic save of the entry (R2-ENGINE-5851, High / Medium, amending R2-ENGINE-2393, R2-SESSION-343).
- Second game: a Building's word +0x0c is leftover memory: its read constructors and the map loader do not store it, SAVE writes it and LOAD reads it back; bytes 6 and 7 of the 12-byte position are leftover too and bytes 8 to 11 are the address of the map object of the process that wrote the file; no reader reached from a Building was found (Medium) (R2-ENGINE-5852, High / Medium, amending R2-ENGINE-4087, R2-ENGINE-674).
- Second game: a new campaign's hero before his first town save: position bytes 6 and 7 and unit byte +0x6c hold leftover memory, position dword 8 is 0, command +0x18 is 0, command +0xb4 to +0xb7 is a pointer to a list and the block ends there, word +0xa0 equals +0x9c (R2-ENGINE-5853, High / Medium, amending R2-ENGINE-2435).
- Second game: after a victory the kept party members hold 0 in +0x50, a companion newly made in a town 12, and only a hero who has entered no mission 11 (that no read routine stores 11 in a kept member after a victory is Medium); the next mission's placement stores 12 in all; the stamp +0x138 is kept while the session clock starts at 0 (R2-ENGINE-5854, High / Medium, amending R2-ENGINE-5082 [+0x50 of a companion partially retracted]).
- Second game: a shop enchant whose later pick repeats an effect tag of the item replaces that effect's value; nothing is added and no second entry is made (R2-ENGINE-5856, High, amending R2-ENGINE-711, R2-ENGINE-5020).
- Second game: Change Map in the menu of a multiplayer game shows a host the map choice with the first row selected and a joined client the window "Create or Join Game" (its list, where the connection kind has one, with the first row selected); Exit to Main Menu shows both the main menu (EN) (R2-ENGINE-5857, High / Medium, amending R2-ENGINE-5289).
- Second game: the multiplayer character page prints section E +0x10 as gold, +0 as Monsters Killed, +4 as Players Killed and +0xc as Died; nothing for the New Character row (R2-ENGINE-5858, High / Medium, amending R2-SESSION-517).
- Second game: a row of the map choice shows the map name, width and height less 16 and one of four level words (Easy, Medium, Hard, Horror!), in the dark table when the level is outside the character's bounds; the string also holds the player number, which is not drawn (R2-ENGINE-5859, High / Medium, amending R2-ENGINE-2143, R2-ENGINE-2635).
- Second game: Rename on the multiplayer character page edits the text after the bar in the row itself; the limit is the width (under 198 points), Enter stores, Escape drops, and an ending `:N` with N from 1 to 16 is cut and stored as a number (R2-ENGINE-5860, High / Medium, amending R2-ENGINE-3932).
- Second game: in the multiplayer character list the top and bottom pictures of the column do not move with the rows; they light only under the pointer when there is a row above or below; New Character is drawn in the common ink; when the pictures light is read in EN only (R2-ENGINE-5861, High).
- Second game: the map choice list marks the chosen map with `graphics\interface\server.bmp`, 20 x 18, at the start of the row; it is the same for host and joiner, and only a host's click moves it (R2-ENGINE-5862, High / Medium, amending R2-ENGINE-5289).
- Second game: in teamplay of the RU server each team has a rune (Quest RuneF, Quest RuneA) that the server lays on the team's start cell; the enemy's one is no item for its carrier but a mark in the session: it refuses him the five scroll kinds, Teleport, Stone Curse and Invisibility, and scores `flagscore` for his team when the hero of the player in the carrier word, whichever unit took the rune (R2-ENGINE-6260), comes within 2 cells of his own start cell; the shipped `srv.cfg` leave `flagscore` unset, so 0 (Medium) (R2-ENGINE-5863, High / Medium, amending R2-ENGINE-5615, R2-ENGINE-4566).
- Second game: no installed map holds an Inn whose owner word is 0 (EN 50, RU 132 Inns, owners 2 to 15); the loader would build one, if no Player has the number 0 (not read), with a null owner and a warning text (R2-ENGINE-5864, High, amending R2-ENGINE-4533).
- Second game: a creature's physical damage stays coded in unit bytes +0xb4 (base) and +0xb5 (spread). The resolver decodes it at each blow into locals: with bit 7 of the base set, base = (low 7 bits) x 15 and spread x 15. A kind-3 row of 128 or more is decoded too. No other server decoder was found (Medium) (R2-ENGINE-5880, High / Medium, amending R2-ENGINE-483).
- Second game: a creature's weapon of attack type below 10 from its Units row is added once, at the end of the template loader, as raw bytes modulo 256 onto the coded pair, and the sum is not coded again: each weapon point counts 15 for a coded pair. A_Skeleton.5 with its bow strikes 300 to 600 before armour, not 195 to 390 (R2-ENGINE-5881, High, amending R2-ASSET-343). Files the original wrote hold such sums (R2-ENGINE-5881).
- Second game: Units row F_Skeleton.5 has minimum 262 and maximum 197. Its spread wraps in one byte, the pair is 145, 252, and he strikes 255 to 4035 before armour (R2-ASSET-343, High; the sheet's 255-4035: Medium).
- Second game: a creature that takes off, changes or loses its weapon keeps the first weapon's damage in +0xb4 and +0xb5; only the modifier bytes +0xf4 and +0xf5 change, and the pair is not rebuilt from them (a creature never runs the fold again). No other writer that lowers the pair was found (Medium) (R2-ENGINE-5882, High / Medium).
- Second game: the Unit record holds the 24-byte live attack block +0xa6 raw, so its bytes 14 and 15 are the coded damage pair with the weapon's bytes already in it; the weapon's part alone stands in bytes 0x20 and 0x21 of the 64-byte block +0xd4. LOAD puts the same bytes back; for a creature nothing later changes them (Medium) (R2-ENGINE-5883, High / Medium, amending R2-SESSION-358).
- Second game: LOAD and SAVE of the original carry a damage pair its reader cannot make through unchanged; seen on a dead F_Skeleton.5 of another program's file (R2-ENGINE-5883).
- Second game: mission 77, units 180 and 181 (A_Skeleton.5): the damage bytes after the map build are 148, 20 by the code; not checked in a save (R2-ENGINE-5884, Medium).
- Second game: of a creature's record only the physical pair is scaled. Defence +0xbe, absorption +0xc0, to-hit +0xa6 and health +0x94, +0x96 are plain signed words; the second pair +0xb7, +0xb8 raw bytes; the elemental pair +0xb9, +0xba negated bytes read as unsigned. No other code was found (Medium) (R2-ENGINE-5885, High / Medium).
- First game, for comparison: no routine found that reads a unit's damage bytes tests bit 7 or multiplies by 15 (whole program: Medium); the bytes are the numbers (R2-ENGINE-5886, High / Medium).
- Second game: the server sends a creature's damage only to its owner, as two bytes: the coded pair plus the second and elemental parts. For another player's creature the panel decodes the client's own copy of the row pair, without the weapon: A_Skeleton.5 reads 195 to 390 (other senders: Medium) (R2-ENGINE-5887, High / Medium, amending R2-ENGINE-1607, R2-ASSET-343).
- Second game: the network New Character page changes the face by two 32 x 32 arrows of the hero panel at (481, 205) and (599, 205); each release steps one list per class and sex and wraps; before a click, with the record's face 0, the start row's face stands, the list's first (Medium) (R2-ENGINE-5900, High / Medium, amending R2-ENGINE-5226).
- Second game: the character list's arrows are 80 x 60 at (280, 0) and 80 x 52 at (280, 392); a press moves the selection one row and stops at the ends; RU lights them as EN does (R2-ENGINE-5901, High, amending R2-ENGINE-5861).
- Second game: in teamplay of the RU server the side of a player is dword +0x22 of the hat's record 0xdd, whose writer is outside the installs; at login the same side is allied both ways and the other hostile (names Medium), and `Red` and `Blue` follow (R2-ENGINE-5902, High / Medium, amending R2-ENGINE-4864, R2-ENGINE-5863).
- Second game: LOAD resolves script references by the same compiler as the build; a unit number below 10001 finds a body in the corpse list and, by the owner's list, a unit off the map (Medium), a companion name finds no body, and for a unit that is gone the check or action is dropped (R2-ENGINE-5903, High / Medium, amending R2-ENGINE-5801).
- Second game: a burning tree shows its own DeadObject picture from the first frame, under the effect type 15 for 22 counts (EN); tile kinds 8 to 11 are moving ground, water in all likelihood (Medium), and show effect type 8 (R2-ENGINE-5904, High / Medium, amending R2-ENGINE-5525).
- Second game: a dead unit leaves its owner's list for the corpse list at the next actor pass; a raised body is a new unit of the caster's player; a player who leaves takes the units of his list, not his bodies (EN) (R2-ENGINE-5905, High / Medium).
- Second game: with Safe mode off a turn in place stops when the unit's group goes inactive and goes on when it is active again; a begun step or blow goes on (R2-ENGINE-5906, High / Medium).
- Second game: record 0x8c builds picture 30 for a caster that is no unit, with counter -1 and lifetime 13; the chain goes to the listed victims, so with none it draws nothing (Medium); a mark's update without a target runs only its lifetime (R2-ENGINE-5907, High / Medium, amending R2-ENGINE-994).
- Second game: the pointers `sdefault`, `smove`, `sattack`, `sdefend`, `spatrol` and `scast` are the minimap's; wait shows while a page is opened; no routine was found to set dice (Medium); with an armed spell the sack of the own cell shows pickup where move would show (R2-ENGINE-5908, High / Medium, amending R2-ENGINE-5823; R2-ENGINE-5823 is partially retracted: not only a held item wins over the arrow).
- Second game: in a network game a hero below -10 health is deselected and the panel draws the two lines for an empty selection (Medium); with the picture panel a creature whose picture level is not shipped ends the program with a message (Medium) (R2-ENGINE-5909, High / Medium, amending R2-ENGINE-5484, R2-ENGINE-5311).
- Second game: the times of Alt+I are microseconds; no store of the fields behind Segment and Scripted was found; by the text and the divisor Segment is a time over a turn's ticks and Scripted a unit count (Medium) (R2-ENGINE-5910, High / Medium, amending R2-ENGINE-5260).
- Second game (EN): list of games: the window stays alive during the search; each game once by its identifier; a name equal to "-computer-" first, then byte order. A hosted game carries the hero's name, so the own game is normally not first (Medium) (R2-ENGINE-5990, High / Medium, amending R2-ENGINE-5857).
- Second game (EN): failed connection or refused join: a box names the reason, then "Create or Join Game" (main menu if DirectPlay cannot be made); a Winsock start ends the program. The Winsock port is fixed, 16415; none is split from the address text (R2-ENGINE-5991, High / Medium).
- Second game: slow link: the EN Winsock server drops a client whose send fails or takes over 500 ms; on DirectPlay TCP/IP the game drops at 65536 unacknowledged bytes or 16 s by default; RU's socket sender has no time test. No pause found (Medium; the drop of a DirectPlay client by the server has a waiting loop, R2-SESSION-925) (R2-ENGINE-5992, High / Medium).
- Second game (EN): MaxPlayers (1..16) bounds the connections of a session, 2 for serial and modem. A joiner without a disc needs discs in the game by the human players already listed: 1 for up to 2, 2 for 3..5, 3 for 6..9, 4 for 10 and more (R2-ENGINE-5993, High / Medium, amending R2-ENGINE-2072).
- Second game (EN): only the Winsock server checks a login, against `passbase.txt` in the start folder: four lines per record, exact match. No file, no login. Neither install ships it. In RU no direct call or stored address reaches the check (Medium) (R2-ENGINE-5994, High / Medium).
- Second game (EN): message 0xbf carries the host's map file name and a sum of its dwords. A client whose own file gives another sum, or that has none, fetches the map in 4096-byte parts, shows two lines while it loads, and replaces its file (R2-ENGINE-5995, High / Medium).
- Second game (EN): no window shows the computer's network addresses: no direct call or stored address leads one to the code that runs IPConfig (a computed call is not excluded, Medium). A TCP/IP host uses the typed address, or none (R2-ENGINE-5996, High / Medium).
- Second game (EN): the host's next map keeps every connection. Joined clients leave the mission on message 0xb8 and see the map view; on 0xb7 it goes on by itself if the hero fits the level of the row chosen in the client's own list, else closes with Cancel (the test's meaning: Medium) (R2-ENGINE-5997, High / Medium, partially retracted: whose level is tested).
- Second game (EN): `srv_send.txt` is not read: its reader has no direct call or stored address (a computed call: Medium). The server-only game reports to the `reporttowww` addresses at map start and end, join, loss, removal, every 300 s, and waits (R2-ENGINE-5998, High / Medium, amending R2-ENGINE-2142).
- Second game (EN): the routine of the text "can't Run server because Init was not successfull." has no direct call or stored address (Medium). When the data load fails, the campaign start aborts; the other four starts go on without a server (R2-ENGINE-5999, High / Medium).
- Second game (EN): an effect "a-b" splits at the first dash; stored are a and b-a, one byte each. For the key `damage` only a is added; the five elemental keys use both. "10-5" gives an element 10..261 (Medium); no dash gives nothing (R2-ENGINE-6000, High / Medium).
- Second game: `update.lst` in the start folder lists paths; each is marked in its archive and then opened from the disk only. Neither install ships it. Each archive holds only paths under its own name, so no two start archives compete for a path (R2-ENGINE-6001, High / Medium, amending R2-ENGINE-921 (partially retracted), R2-ENGINE-1094 (partially retracted)).
- Second game (EN): a missing needed .res, a bad .reg head or a number or list key of another type raises an exception, fatal at the start and in the game loop (its message: Medium); a missing key gives its default. In map.reg, ai.reg and scripts a bad head is caught (R2-ENGINE-6002, High / Medium, amending R2-ENGINE-921 (partially retracted)); inside a window message the library shows a box and the program goes on (R2-ENGINE-6914).
- Second game (EN): the table turned into running sums is the item effect table (Magic), columns 4..27, only when read as text; the installed data.bin never falls there, so holds the sums already (Medium). Weights by item kind; a negative cell is 0 (R2-ASSET-494, High / Medium).
- Second game (EN): eleven text tables in `World\Data\` are read only when data.bin is neither loose there nor in world.res; all eleven must exist, then a loose Data.bin is written. The .reg route has no direct caller or stored address (Medium) (R2-ASSET-495, High / Medium, amending R2-ENGINE-4731).

- Second game: the chat line holds three rows at most, grows upward from a fixed bottom, breaks after the last space at index 10 or later, else cuts, and drops a character for a full third row (R2-ENGINE-6050, High, amending R2-ENGINE-4178).
- Second game: the chat line keeps one sent message for Up, Ctrl+Backspace deletes a word, and in a mission Escape opens the game menu and leaves the line open (Medium that no other route closes it) (R2-ENGINE-6051, High / Medium).
- Second game: Tab in the chat line completes the last word to the first fitting name among the client's players, computer players excluded (R2-ENGINE-6052, High).
- Second game: plain chat text reaches players whose hero is within `SayRange`, `-` allies, `-name` one player, `=` everyone once per `ShoutDelay`; the received line names no receiver (R2-ENGINE-6053, High / Medium, amending R2-ENGINE-295).
- Second game: the network character list shows 14 rows of 16 pixels; a held arrow does not repeat, a double click is one more press, a press on an empty place changes nothing (R2-ENGINE-6058, High, amending R2-ENGINE-5901).
- Second game: the Hall of Fame's button closes the page on a release over it, wherever the press was (R2-ENGINE-6061, High).
- Second game: the series of still pictures at message 0x427 is never shown (Medium), and no archive holds its pictures (R2-ENGINE-6066, High / Medium).

- Second game: the search for network games lasts 1500 ms, 300 ms or 60 s by the connection kind, or the time-out of the connection's caps; the page works on, Escape or Cancel ends the search, and when the chosen game is gone row 0 is chosen (EN) (R2-ENGINE-6110, High / Medium).
- Second game: the hint of a map row shows the 512-byte description of the map file over the name column, "Map size" over the size and the level's explanation over the level, after 500 ms and for up to 25.5 s (R2-ENGINE-6111, High, amending R2-ENGINE-2143).
- Second game: talk on the map choice is record 0x91 with channel 4; the server sends it to all clients, the sender too, who sees it only then; the field's width limits it, and message 0xae moves a client's row to the host's map only when the client's search finds it (EN) (R2-ENGINE-6112, High, partially retracted: the move of the row).
- Second game: the server-only page shows a table of players, a line of counts and the log; a typed line reaches all players without a name, and `#disconnect N` and `#curse N` select the two arms of `L2.12665` (R2-ENGINE-6114, High, amending R2-ENGINE-2716).
- Second game: message 0x3b asks the server for 4096 bytes of the map file from an offset and record 0xc0 answers; message 0x3e would add the return of LeaveLocation to the player's gold, but that return is always 0, so it is never sent (R2-ENGINE-143); message 5 has no sender found (EN) (R2-ENGINE-6115, High / Medium).
- Second game: a film on a screen of another format than 555 or 565 shows "Unsupported pixel format." once for each file and goes on with mask 0 (at 8 bits mask 0 and no box); only `-window` on a 24- or 32-bit desktop leads there (Medium) (R2-ENGINE-6117, High / Medium).
- Second game: the second form of the main window, with a player list and speed buttons, hangs on a switch that is only compared, so it cannot appear (Medium) (R2-ENGINE-6118, High / Medium).
- Second game: `b.256` of a map object or structure is its soft edge, averaged with the ground after the first picture when Smoothing is on; both files load at the first draw, a missing one ends the program, and a frame past the end is not tested; the installs hold 135 object and 163 structure pairs with equal frame counts (R2-ENGINE-6120, High / Medium).
- Second game: a text record (kinds 0x91, 0x06, 0xbf) is kind, dword, length, text and zero. In EN the length is one byte, so a text of 256 or more characters arrives cut to its length modulo 256 plus 1, without the zero (what follows: Medium); in RU it is a word (R2-ENGINE-6121, High / Medium).
- Second game: the loader of Items.reg, Shapes.reg, Materials.reg, Buildings.reg and Spells.reg has no caller and the writer of `Data_updated.lst` jumps to its end, so no value comes from these files (R2-ENGINE-6124, High). In EN, only one of four row wrappers passes the member at +0x20.
- Second game: a save does not hold the compiled script (Medium: direct references); LOAD builds it from the map file, and the saved registers and latches return by number (the registers a 65538 check seeds are stored again from the file, R2-ENGINE-760), so with a changed map a latch may block another trigger (R2-ENGINE-6126, High / Medium).
- Second game: the six-byte entries of a type-9 element bound to a sack's item are extra effects of the item: u16 tag (41 is stored as 49) and u32 value; before them the element's mode gives an effect of tag mode + 43 and its spell word a castspell or, on a book, teachspell effect. The list is not saved or sent (Medium), the effects stay on the item (R2-ENGINE-6127, High / Medium, amending R2-ENGINE-1327).

- Second game: health bars stand over selected units and, dimmed, over every visible unit while Ctrl+H is on; over a structure only when it is selected. Red is below max / 4, yellow below max / 2, the exact share takes the better colour; mana is a second bar 4 rows lower (R2-ENGINE-6020, High / Medium).
- Second game: the number at a unit is its lowest group and shows wherever the health bar shows. Ctrl+digit gives the selected own units that one number and takes it from all others; Ctrl+Shift+digit adds it to their older numbers (R2-ENGINE-6021, High / Medium).
- Second game: the selection frame is a white rectangle one pixel thick with its inside unchanged; nothing is drawn at zero width or height, and it cannot reach the panels (R2-ENGINE-6022, High).
- Second game: a sack stands with its middle on the middle of its cell, 4 pixels up, raised by the ground height. Its shadow leans by 2/3 of the map's angle (type-0 float +8: Medium), the same for units and buildings, for the whole mission (Medium) (R2-ENGINE-6023, High / Medium).
- Second game: entry 0 of a unit type's `Sound` plays when the counter reaches `AttackDelay`, at the blow or shot. The volume loss is (exp(cells / 8) - 1) x 100 with the distance in both directions; (10000 - loss) / 100 is the slot priority (R2-ENGINE-6024, High / Medium, amending R2-ENGINE-446, R2-ENGINE-720).
- Second game: the worn-equipment picture is cached in `%TEMP%\allods-2-<unit id>.$$$`, 153,654 bytes with a mostly unset header, read back by the program and deleted at its exit (R2-ENGINE-6025, High / Medium).
- Second game: client cell bit 0x2000 comes in message 0x9b at the join, also after LOAD, as runs over columns 8 to W - 9 and rows 8 to H - 9; the border is not changed (R2-ENGINE-6026, High / Medium).
- Second game: the minimap's right button only centres the view, also while aiming. A held button repeats its press at every motion, so a held left button gives orders again; the scale is 4, 2, 1 or 1/2 pixels a cell for a longer side up to 48, 80, 144 or more (R2-ENGINE-6027, High / Medium).
- Second game: the order buttons read Attack, Move, Guard, Defend, Cast, Swarm, Stand Ground, Retreat. A button the selected units cannot use has no caption; shop, inn, a modal box and an item in the hand hide all (R2-ENGINE-6028, High / Medium, amending R2-ENGINE-5103).
- Second game: in the spell book a held left button moves the pick over the known spells and a held right button clears it at each motion (R2-ENGINE-6029, High).
- Second game: a left press on the map in play (view +0x80 set) confines the pointer to the map view, down to the top of an open spell book or pack; the release frees it, as does opening a shop, inn, documents or modal box. Nothing is done at the loss of the focus (Medium) (R2-ENGINE-6030, High / Medium).
- Second game: projectile 7, the shot of Sonic Bat and Succubus, is a lens: it enlarges what is drawn within 19 pixels, about 5 times at the middle, and copies whole pixels. Flying units are drawn after it (Medium); no spell uses it (R2-ENGINE-6031, High / Medium).
- Second game: the routine that would cut a route at the unit's own cell (EN L2.22044) is not reached by any walk, script move or teleport (Medium) (R2-ENGINE-6032, High / Medium).
- Second game: the pass over overlapping units that face each other (EN L2.22045) is not reached and changes no blocked unit (Medium: computed calls) (R2-ENGINE-6033, Medium).
- Second game: the ten area entries at Session +0xc554 are never filled or tested, and no map record leads to them (Medium); in the test itself both the box edge and the exact radius are outside (R2-ENGINE-6034, High / Medium).
- Second game: the script tables by player, group and unit number serve only `World\Mission\scr_*.reg`, whose loader has no caller (Medium). A map's script resolves by the map's own IDs, so more than 256 groups or units meets no limit there (R2-ENGINE-6035, High / Medium, amending R2-ENGINE-2113). In EN, all three lookups compare the full key after using a four-bit right shift for the bucket.
- Second game: the routine listing script actions of operation 0x25 as words has no caller (Medium), so no list gets them; the runner reports a bad instant and goes on (R2-ENGINE-6036, High / Medium).

## Second-game menu controls and shop refusals (additions)

- ROM2 (EN = RU) list keys: Up and Down move the choice by one row and scroll by one at an edge; Page Up and Page Down go to the first or last visible row, then a page on; no wrap. Page Up near the top leaves no row chosen (R2-ENGINE-5960, High / Medium).
- ROM2 (EN = RU) scroll bar: arrows move the choice one row, the track a page, the thumb drags. A still held button repeats after more than 150 ms, then after more than 66 ms. A drag ends over a bar's width outside (R2-ENGINE-5962, High).
- ROM2 (EN = RU) slider: the page gets every value of a drag (0x46e) and 0x474 at the release. Arrows and the Left and Right keys step by range/16, at least 1. The three sound volumes change at once, game speed only on Ok (R2-ENGINE-5963, High / Medium).
- ROM2 text field (EN; RU also drops ~): a typed character or Delete removes the selected text first, Backspace takes only the character left of the caret. The caret turns over after more than 500 ms; press, motion or key restarts the time (R2-ENGINE-5964, High / Medium).
- Second game: a drag in a text field that passes back over its start does not keep the start as the fixed end; it keeps the last pointer position before the pointer reached or passed the start (R2-ENGINE-5964, High).
- ROM2 check box: Space toggles, arrows only move an undrawn mark. Radio group: Up and Down change the choice itself; both stop at the ends. A press counts anywhere in the row. EN reports no 0x46e for a radio arrow, RU does (R2-ENGINE-5965, High / Medium).
- ROM2 (EN = RU) menu focus: moving the pointer over a list, field, box, radio group, slider or button gives it the focus; a scroll bar never takes it, a drop-down only by a press. Tab skips disabled controls, not hidden ones (R2-ENGINE-5966, High).
- ROM2 (EN = RU) drop-downs: only the serial-link page has them, five. The button or Down opens; a release in the list or Enter takes a row; a press outside closes without taking and also presses what lies there (Medium: read, not run) (R2-ENGINE-5967, High / Medium).
- ROM2 (EN = RU) open tips panel: it keeps only its button and box. In a mission and on the square a press beside them acts on what lies beneath. A held item let go over it is dropped through, on the map or in the shop (R2-ENGINE-5968, High / Medium).
- ROM2 (EN = RU) diplomacy page: only the first two boxes of a row (word bits 1 and 2) exclude each other; setting one clears the other at once on the page. Boxes three and four are free. Ok stores all four, none set stores zeros (R2-ENGINE-5969, High).
- ROM2 (EN = RU) diplomacy page with more players than rows: a scroll bar appears, boxes move with the names, rows outside are hidden. A hidden box still answers: a press just under the last row (Medium: font height), or Space, can change it (R2-ENGINE-5970, High / Medium).
- ROM2 (EN, RU) server, shop request with no shop found or by a hero who is no customer: buy, sell and shelf moves change nothing and get no answer. An item moved from pack or body to the table is lost: unlinked first, then not inserted (R2-ENGINE-5971, High / Medium). In EN, the three-argument wrapper uses the shop pointer at +0x6c.
- ROM2 (EN) item record bit 0x40 means "just picked up": the client posts a "Picked up" line for it, with the count for a stack, and clears it. Items from a sack and quest rewards set it; place and look do not change (Medium: sweep) (R2-ENGINE-5972, High / Medium).
- ROM2 (EN) never makes an item from a person's own value (Medium: call-site search): L2.22176 has no direct call and no call of its slot on a person was found. It would draw a price from value/10 (0 for a value up to 1000) to the value (R2-ENGINE-5973, High / Medium).
- ROM2 (EN) turns no price into an effect value by L2.22177 in play (Medium: call-site search): its one caller L2.22178 has none. Its formula is logarithmic, full by 10000 x weight; a cast spell gets price x 10 / spell cost, at most 100 (R2-ENGINE-5974, High / Medium).

## Shop, square and inn rooms (additions, set 5)

- ROM2 (EN; RU equal but for offsets) a shortened strip shows its last full view at once, no empty cell after the last item while the list fills it (Medium that no path skips the clamp). Place is per unit; a new shelf category starts at 0. (R2-ENGINE-6080, High / Medium)
- ROM2 (EN; RU equal but for offsets) shop: a press or a held button moves the shelf by two cells and the hero's row by one; Page Up and Page Down move only the shelf, by six. Near an end the step moves what is left. (R2-ENGINE-6081, High / Medium)
- ROM2 (EN; RU equal but for offsets) shop captions: rows 0x38 and 0x39 over the shelf's arrows, 0x36 and 0x37 over the row's, 0x3c, 0x3a and 0x3b over empty cells of shelf, row and deal table; same in three towns, also where nothing scrolls. (R2-ENGINE-6083, High)
- ROM2 (EN; RU equal but for offsets) shop strips: putting on the deal table requests Put_On, lifting from it Put_Off, every scroll input Scroll, even at the end; lifting from shelf or row, or putting there, none; a refused drop nofit. (R2-ENGINE-6084, High / Medium; amends R2-ENGINE-5165)
- ROM2 (EN; RU equal but for offsets) shop drag: over hero's row and hero panel a shop item gets the cantput pointer, over the shelf an own item does. A release on keeper or buttons, or outside, returns the item to its source and index. (R2-ENGINE-6085, High / Medium)
- ROM2 (EN; RU equal but for offsets) the 1,024 random pairs of a strip place the magenta sparkle on items with flag 0x20: up to seven dots per cell, one pair further for each two steps. They are drawn once per strip object. (R2-ENGINE-6086, High; amends R2-ENGINE-2673)
- ROM2 (EN; RU equal but for offsets) the strip routine that takes a unit by item code uses the first stack with the code and leaves no empty stack; no call of it was found (Medium). Quick keys search the pack by the key's binding instead. (R2-ENGINE-6087, High / Medium)
- ROM2 (EN, RU) shop sounds are fixed by town; chance picks Druids' and Kaarg's ambient files and the Druids' idle move (Ddruid5 or 6). There and in Kaarg a buy or sale also sounds the keeper. Town 1 never requests step2, breath (Medium). (R2-ENGINE-6090, High / Medium)
- ROM2 (EN = RU) inn: the two routines that step the shown person have no call and no stored address, so nothing reaches them (Medium). The person is chosen by a click on a seat; neither path touches the centre picture. (R2-ENGINE-6093, High / Medium)
- ROM2 (EN = RU) the 1,024-double table is a bell curve, 1/exp(x^2) for x from -1.6 to 1.6, in the generator of the shop stock. The only search in it serves a fill routine without a caller, so no goods are chosen by it (Medium). (R2-ENGINE-6094, High / Medium) In EN, the generator comparator returns zero for equal signed prices at +0x1c.

ROM2: chat name completion folds A-Z and, in RU, code page 866 capitals but Yo; button letters fold the same way. The other compares read fold A-Z only (Medium). Code page 1251 text is not folded; typed letters are first made 866 (R2-ENGINE-6119, High / Medium).
- Second game: a unit whose map gives it a two-handed weapon and a shield, both marked for the hand, holds the later one of the sack's list, when neither equip refuses; the other goes to its bag. The shipped maps mark no item, so there both lie in the bag (R2-ENGINE-6170, High / Medium).
- Second game: the 21 road signs of the shipped maps in each install all have health word 100, none 0. The info panel tests no health, so a sign with 0 would show the same name and picture and 0 / 1000 (Medium) (R2-ENGINE-6171, High / Medium, amending R2-ENGINE-5827).
- Second game: the dead cue of a unit comes only with the record that turns its state from 0 to 1. A blow that takes it from above 0 to below -10 in one step brings at most the hurt cue of message 0x73, chosen by the health before the blow (Medium; one run agrees: a Troll.4's blow from 20 to -99 started the hurt sound alone, a staff's from 5 to -3 the death sound) (EN) (R2-ENGINE-6172, High / Medium, amending R2-ENGINE-5832).
- Second game: the braces of a Units weapon text hold only castSpell, in 46 rows; the effect apply skips that tag and these weapons have pair 0, so the creature's damage pair stays that of its row (R2-ENGINE-6173, High, amending R2-ENGINE-5881).
- Second game: automatic Heal lists the units on the cells the caster's group sees, with health above 0 and not hostile, and takes the least health / maximum in range. Nothing there tests the kind of movement, so a flier can be chosen (that it is healed in play: Medium) (R2-ENGINE-6174, High / Medium).
- Second game: a blow already begun at a unit that a script then takes off the map takes no health. The strike still runs, but the target's slot +0x54 returns 0 when its byte +0x4c has bit 8 (R2-ENGINE-6175, High / Medium, amending R2-ENGINE-808).
- Second game: the place of a standing cell effect is computed at every paint: x is the middle of the cell, y the mean of the upper of its two upper corners and the lower of its two lower ones. It is stored nowhere (R2-ENGINE-6176, High).
- Second game: a road of the world map is traced from a node pixel (2) over unused pixels of value 1: the first of the 8 neighbours, columns left to right and each top to bottom, no way back, to another node or to no neighbour. The builder walks again from the node while the list holds more than its own point. PathMap.bmp gives 107 roads, UmoirPath.bmp 90 (Medium) (R2-ENGINE-6177, High / Medium, amending R2-ENGINE-433).
- Second game: at a victory a scroll in a kept actor's hand, with its spell object, goes back to the bag; when its reading has begun (state 0xd or 0xe, +0x136 = 0), scroll and spell are deleted. One held with no spell is deleted or lost (occurrence Medium). All timed and continuous effects of the kept units end (R2-ENGINE-6178, High / Medium).
- Second game: fire light has radius 1, 12 corners. A cell of Wall of Fire steps every 2 client ticks through 0, 12, 0, 12, 0; a burning tree runs through 36, 24, 12, 0, 12, 0, 12, 0, 20, 28, 36 with 2 ticks each. Where both meet the wall's value stays (R2-ENGINE-6179, High / Medium).
- Second game: the paint skips a map object only when every cell of a block, 4 columns wide and as high as its picture, was never explored; one explored cell draws the whole object with shadow, edge and fire (R2-ENGINE-6180, High / Medium).
- Second game: a body past the last decay stage keeps its object. Script item actions and checks still reach its bag; Summon and the spell 22 arm reuse the first such body and delete what it holds (EN; other readers: Medium) (R2-ENGINE-6181, High / Medium).
- Second game: position bytes 6 and 7, token dword +8 and words +0xbc and +0x12a of a party member stay equal in 25 original saves, through missions 10 to 50 and each return to town; no writer was found for +0xbc and +0x12a. Byte +0x6c changes in missions (R2-ENGINE-6182, High / Medium).
- Second game: an effect counter above 9600 is not lowered (R2-ENGINE-695, R2-ENGINE-1165). No effect text of the database (at most 1920) holds one; a spell's counter is above it at powers 138 to 215 (Shield), 150 to 227 (Protections) and 166 to 243 (Bless, Curse, Haste, Slow), then the 16-bit word wraps (Medium) (R2-ENGINE-6183, High / Medium).
- Second game: the script has no compiled limit for the pass count: a constant is stored as a whole dword and compared signed. Of the script operands censused, only check 19 with p = 999 reaches the count, and no campaign map uses it (R2-ENGINE-6184, High / Medium).
- Second game (EN): F2 and message 0x41a do not open the save page while the failure report of a mission stands. Escape or Load Game opens the load page; Cancel there leads to the main menu, so the lost mission is offered no save (Medium: F2, one click and Escape were tried). If a script event still waited at the defeat, Cancel gives the lost mission back; a save from there was not read (Medium that a shipped map does it) (R2-ENGINE-6200, High / Medium).
- Second game: in 25 original saves only the root of the REG section is in name order, with header flags 0x11; no section is flagged as sorted, and three are out of name order. This agrees with the walk of R2-ENGINE-2480 (R2-SESSION-900, High / Medium).

- Second game: the name field of the multiplayer character list is in font4, x 216 to 422 of the page, 20 high. In EN no routine tests the length: first part, bar and name of 32 bytes or more write over the flags of the character file, of 36 over the class too, of 40 over a saved pointer (the end of the program: Medium); RU cuts the typed name to 11 characters (R2-ENGINE-6140, High / Medium, amending R2-ENGINE-5860, R2-ENGINE-3932).
- Second game: after an arena round (reason 3) the RU client closes its connection as the window opens; after OK the mission ends and the connect window opens, where the player must press OK; no routine read joins the next map by itself (Medium) (R2-ENGINE-6141, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761, R2-ENGINE-5766).
- Second game: a player who leaves by the menu and one who loses his link get the same mark, Player +0xa50; no leave record was found (Medium). The hero is gone 14 to 29 ticks after the server sees the end of the link (Medium); over Winsock the mark is the clock + 300, about 4800 ticks more (EN) (R2-ENGINE-6142, High / Medium, amending R2-ENGINE-5992, R2-ENGINE-3083, R2-ENGINE-5613).
- Second game: in teamplay (RU a2server) side 0 starts at the map's first start cell and side 1 at the second, with no test of the count; with one cell side 1 takes the word behind the list (Medium: heap), and a zero coordinate gives random ones from 30 through 100 inclusive (R2-ENGINE-6143, High / Medium, amending R2-ENGINE-5863, R2-ENGINE-5902).
- Second game: the RU client draws score record 0xc2 in a panel at (10,20) that key W toggles in a score game from the server list; in the arena F2 or control 5 of the game menu opens the full list (R2-ENGINE-6259; the older clause on a button of the panel is retracted) (R2-ENGINE-6144, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761).
- Second game: notices 0x100 to 0x107 of the runes are rows 0xc2 to 0xc9 of patch.txt; units of the map players `Red` and `Blue` count kills for the sides; who takes a sack with a rune gets the rest of the sack (RU) (R2-ENGINE-6145, High / Medium, amending R2-ENGINE-5615, R2-ENGINE-5863, R2-ENGINE-5760).
- Second game: unit word +0xa0 is the largest mana +0x9c while the unit has no owner, else +0x9c x Player +0xa5c (95) / 100, rounded down; a new hero's word is full until his first recompute after he has an owner, as at a change of gear in a mission (R2-ENGINE-6146, High / Medium, amending R2-ENGINE-5853).
- Second game: the 24-byte attack block uses 22 bytes: Human +0xbc and +0x12a and Weapon +0x6c, +0x6d are spare; a save holds leftover memory there (Medium), and nothing was found to use it except raw copies (R2-ENGINE-6147, High / Medium, amending R2-ENGINE-210).
- Second game: a stopped unit keeps in its movement block the last goal +0x74, destination +0x76, counts +0x78 and +0x09, step direction +0xae and claimed cell +0x80; +0xa8, +0xaa, +0xac and +0x7c are 0. The prepared byte is command block +8, with 54 stores found; the walk itself stores 0xa when the unit at its goal has to turn (EN) (R2-ENGINE-6148, High / Medium, amending R2-ENGINE-1924, R2-ENGINE-3080).
- Second game: a numbered group is a bit of client unit +0x88. After a won campaign mission the party units (bit 0 of +0x1b8 as the party: Medium) stay with their numbers, and the town file lists their ids; after a loss or at the main menu the numbers are gone. Ctrl+digit takes a unit's other number away (R2-ENGINE-6149, High / Medium, amending R2-SESSION-577, R2-ENGINE-3087, R2-ENGINE-6021).
- Second game: units and structures of the map have id 0x6000 + their number; heroes, hired and later made units and every ground sack, of the map too, get the lowest free id from 1; items and effects get no number of their own, 0 when made and unset memory when copied (Medium); the units and structures of 14 original mission saves agree (R2-ENGINE-6150, High / Medium, amending R2-ENGINE-950, R2-ENGINE-857).
- Second game: all three constructors of a ground sack take the lowest free id for +4 and leave +8 unset; LOAD writes the saved id over it and marks it used; the one sack in 25 original saves holds id 7 and items with id 0 (R2-ENGINE-6151, High / Medium, amending R2-ENGINE-5227).
- Second game: Ctrl+C switches the message colours between standard (0) and alternative (1): the option `MessageColors`, read from the registry at start, 0 when missing, kept over missions, in no save, stored at exit (the store may fail, Medium) (R2-ENGINE-6152, High / Medium, amending R2-ENGINE-1195).
- Second game: the fourth picture list of the Druids' lizard has 47 entries: 2 to 7, 8 thirteen times, 9 to 18, 19 ten times, 20 to 27 (R2-ENGINE-6153, High, amending R2-ENGINE-5834).
- Second game: a unit linked into the actor list while the list is walked goes to the tail. It takes its first step in the same tick, unless the unit whose step links it is the last of the list when the walk takes it; then it steps in the next tick (R2-ENGINE-6230, High).
- Second game: a unit unlinked in its own step makes the walk skip nobody. Another unit is unlinked in a step only by the script of a Pointer (Medium). If that is the next unit of the list, it still steps, and units behind it can lose the step (R2-ENGINE-6231, High / Medium, amending R2-ENGINE-4870).
- Second game: the step of one unit makes the same calls in the same order in RU and EN. RU has extra tests in Summon and Control Spirit and one extra test in the weapon blow (R2-ENGINE-6232, High, amending R2-ENGINE-4980).
- Second game, one step of one unit: its effects; then its health, and at 0 or below only fall or death; else its order with the movement; then one arm by its state: movement report, sack, blow or cast, building. The blow's body lowers the target's health and stores no state, and the victim falls in its own next step. The kill award and the kill count follow the victim's step, in the walk (R2-ENGINE-6233, High / Medium, amending R2-ENGINE-4980).
- Second game: at a mission start the actor list holds the map's units in file order, then the party in the order of its player's unit list: the order of joining, or after a LOAD the order by group and member. After LOAD the order is by player, then by group, then by member; that the party's player is the first is Medium (R2-ENGINE-6234, High / Medium, amending R2-ENGINE-2176).
- Second game: a computer mage chooses a Heal or a protection for a friend in the group pass (that no other pass does: Medium) and casts it in his own step. Heal adds the health there. A protection reaches the friend in the effect pass of the next tick (R2-ENGINE-6250, High) (R2-ENGINE-6235, High / Medium, amending R2-ENGINE-1420).
- Second game: a lasting effect laid on a unit in tick R first runs in the effect pass of tick R+1, before any unit of that tick, and changes the target in that same call; RU and EN agree (R2-ENGINE-6250, High, amending R2-ENGINE-6235, R2-ENGINE-5136, R2-ENGINE-1262 and R2-ENGINE-1568).
- Second game: a point spell released in tick R changes its target in R+1, a projectile after its flight, a cloud at its first pulse, R+2 or later. A potion or a worn item starts its effect in the item routine itself, in the tick that takes its order from the queue (Medium: no wait in the command) (R2-ENGINE-6251, High / Medium).
- Second game: of two effects of one spell laid on one unit in one tick the first attaches its copy in the next pass; the second raises that record to the larger amount and the larger time and links nothing (R2-ENGINE-6252, High).
- Second game: the victory routine stores no command or movement byte of a kept member. The town save carries his cast or step under way in command `+9`; the unit's own action words are cleared (R2-ENGINE-6253, High / Medium).
- Second game: the pending command and the queued target words of a kept member stay as old addresses that name no record of the town save; the unit's own target words are 0 (R2-ENGINE-6254, High, amending R2-ENGINE-2392).
- Second game: in 25 EN saves of the original the root block of the named-value store is in name order and flagged, no other parent is flagged, and the header dword +0xc is 0x11; `GameOptions` is out of name order in all 25 (R2-ENGINE-5930, High / Medium, amending R2-ENGINE-2480 and R2-ENGINE-2481 and R2-ENGINE-2462). In EN, passing the store as parent after clearing +0x2c forces the relocation path.
- Second game: in a run of the EN original Teleport is heard from the cell of arrival, for book and scroll; pan and loudness use the view at the moment the sound starts (R2-ENGINE-5931, High / Medium, amending R2-ENGINE-5711).
- Second game: in a run of the EN original key P with no sack in reach ends the walk at the cell he stands on with order 0xc; with a sack four cells off he takes it and stands there (R2-ENGINE-5932, High / Medium).
- Second game: in a run of the EN original one Stone Curse cast from the book at a creature out of range is order 0x0d: he walks until the target is within range and then casts, with order 0xc again (R2-ENGINE-5933, High / Medium, amending R2-ENGINE-767).
- Second game: in five SAVEs of the EN original the command bytes +8, +9 are 0, 0 idle, 1, 3 on a walk, 0, 0 with a cast ordered; +9 is 2 in a cast and 1 in a blow; +0x20 is 0 and the pointer +0xb4 does not change (R2-ENGINE-5934, High / Medium).
- Second game: in runs of the EN original, one each: with no other enemy near, after a book cast at one creature the mage strikes on by staff until it is dead, then casts only support spells (14 s watched); if a companion kills it while he walks there, he walks on, casts once at the body, then shoots what is in reach (R2-ENGINE-5935, High / Medium).
- Second game: in a run of the EN original a death the client never showed adds 1 to the death total at once and nothing when the body comes into view; Player +0xa48 counts the hero's own kills, and +0xa58 stayed 0 through five kills of creatures; no hero death was read (R2-ENGINE-5936, High / Medium, amending R2-ENGINE-5522 and R2-ENGINE-5227).
- Second game: in a run of the EN original an open dialogue stops the session, so the hero's death takes effect after its last page; when both arrive together the report covers the dialogue and takes the click and Esc (R2-ENGINE-5937, High / Medium, amending R2-ENGINE-5824).
- Second game: in a run of the EN original event 8 of mission 43, raised by a chat code before mission 40, ends the program with a runtime error at the first Ok after part 1, where part 2 (speaker 23) is due (part 2 not seen; that speaker 23 is the cause: Medium); no trigger of the map raises it (R2-ENGINE-5938, High / Medium, amending R2-ENGINE-5312).
- Second game: in a run of the EN original mission 96 failed by reason 5 shows the title, an empty body and the two buttons, on two starts of the mission (R2-ENGINE-5939, High / Medium, amending R2-ENGINE-5435 and R2-ENGINE-629).
- Second game: in a run of the EN original three peasants of mission 96 stand still in state 27 in their own colours, none of them grey; the script casts its Stone Curse at three other units (R2-ENGINE-6295) (R2-ENGINE-5940 [the curse of the peasants partially retracted], Medium).
- Second game (EN = RU): an attack spell that needs a unit and is lit in the open book is not cast at a unit not at war. The pointer is the hand and the click selects him; with Ctrl it is the sword and the mage attacks with his weapon. These are Fire Arrow, Ice Missile, Lightning, Prismatic Spray, Diamond Dust, Drain Life and Stone Curse. With the book shut the Cast button, key C or the spell's hot key arms the spell, and a scroll does it too: then it is cast at any unit in sight, a companion or the mage himself included (R2-ENGINE-5941, High, amending R2-ENGINE-5527).
- Second game (EN = RU): an attack spell ordered at a unit not at war is cast and paid for, and its harm, where the spell does harm, falls on him as on an enemy: a companion, an ally, a neutral and the caster himself. A companion, an ally and the caster keep their relation; a neutral and the caster's player are at war from the first hit, after Poison Cloud and Darkness the neutral's side only when he is below half health or was reported more than ten times. Wall of Earth turns nobody. Harm to a companion or himself pays no experience; harm to an ally pays none while his health is 0 or more (with Drain Life, asked before the hit). The death of a companion or an ally pays the one who hit him last; for a person the offer is a two-hundredth of his experience, before the usual cuts (R2-ENGINE-7937, High / Medium).
- Second game (EN = RU): a companion or the caster hit so does nothing about it. An ally led by the computer does not strike the caster; on Guard B, wounded and without a target, he may walk up to 10 cells away and come back, else he turns to a drawn side. A neutral's group goes at the caster and his player's units inside its circle from its next turn on (R2-ENGINE-7937, High for the routes, Medium which route a group follows).
- Second game (EN = RU): the first ray of Prismatic Spray strikes the unit aimed at, whoever he is; the next go to the nearest enemies in sight, never to a friend. An area spell hits everybody on its squares, the caster too (R2-ENGINE-7937, High).
- Second game (EN = RU): a mage who casts Stone Curse, Curse, Slow, Wall of Earth or Darkness from the book is paid for the cast itself: trunc(mana cost x 0.5 + 0.5) before the scale by Mind, into the school's skill and the same number into the total. The target does not matter: enemy, already cursed, immune, own, ally, himself or a building. For the three curses nothing more comes while the effect runs; for the two area spells only the cast is known (R2-ENGINE-7952, Medium for play). A later death of the cursed one, if nobody has hit him since, offers a mage trunc(V x 0.5), V the worth of the dead: to school 4 after Stone Curse, to school 5 after Curse and Slow (Medium, R2-ENGINE-7952).
- Second game (EN = RU): the cast of the same spells from a scroll or a staff takes no mana and gives no experience. The three curses are laid and pay nothing up to their end; Stone Curse lasts half as long as from the book (R2-ENGINE-7953, Medium for play; it amends R2-ENGINE-2257, R2-ENGINE-4500 and R2-ENGINE-4671).
- Second game, mission 74: the talk with the shaman begins by itself for each hero within 4 cells of him once he is the last of his side. Talks begun in one script tick all raise register 70. The EN map wins at 1 or more, the RU map at exactly 1, so after two or three talks in one tick the RU mission has neither win nor failure by its script. A talk begun makes later ones impossible in both (R2-ENGINE-7951, Medium for play).
- Second game (EN = RU): Shield and Summon are never cast at another unit: their range is 0 and the least distance is 1. The mage walks up to him and no mana goes (what he does beside him: Medium). At himself both are cast, by a click on him or a double click in the book. The other helping spells reach anyone; Heal heals nobody the caster's side is at war with (R2-ENGINE-7938, High / Medium).
- Second game (EN = RU): a scroll armed from the pack stays armed through a spell's hot key, a pick in the book and its removal, the Cast button, key C, the opening and shutting of book and pack, and the number keys. A click on the map that casts reads it, never the book's spell; of two scrolls the last one used counts. A click on a cell not wholly seen is a move order, and one on bare ground with a spell that needs a unit does nothing: both drop the scroll's order and leave it in the pack. A right click, a box over an own unit, another order with the book open, or the death of a chosen unit drops it (R2-ENGINE-7947, High).
- Second game (EN = RU): with the book shut Guard, Stand Ground and Retreat, and at any time a click on the small map, end the order of an armed scroll but leave its mark. Cast, C, the opened book or the key of a spell the chosen person knows or carries then aims that scroll again, until a choice by click or box; a right click and the number keys leave the mark (R2-ENGINE-7948, High).
- Second game (EN = RU): Shift and a key F4 to F12 gives the key the thing under the pointer in the pack. The key then uses it as a double click does, with the pack shut too: a scroll is armed, a potion drunk, a weapon put on. Nothing but a scroll is aimed (R2-ENGINE-7949, High / Medium, amending R2-ENGINE-3088 and R2-ENGINE-5840).
- Second game (EN = RU): an armed scroll is a place in the pack. When the scroll has gone, the click takes one of what lies there now, from the pack of the person chosen now: another scroll is cast with its own spell, any other thing is lost without a cast, past the last thing the server does nothing. So it goes when a potion before the scroll, the last of its stack, is drunk by its key meanwhile. On the hero's gold row nothing is cast and no money goes; his running order stays (R2-ENGINE-7950, High / Medium; a place past the client's list, as in a companion's pack without a gold row: Unknown).
- Second game (EN = RU): with the spell book open the Cast button and key C do nothing, and the hot key of a spell only lights it in the book: picked, not armed. With the book shut the button and the key arm and open the book; a spell picked in it then is armed (R2-ENGINE-5941, R2-ENGINE-1191, High).
- Second game: in a run of the EN original the dword `L2.11694` that picks the arm of the name compare is 0 in the menu and in a mission (R2-ENGINE-5942, High, amending R2-ENGINE-2483).
- Second game: with the message colours at 1, chat lines of type 0 and 4 are yellow (255, 255, 64), 1 purple (174, 87, 228), 2 green (131, 228, 87), 3 blue (87, 120, 228), ordinary lines red (228, 87, 124); 0 sets back only the ordinary ink (white) and the second receiver ink (210, 210, 210), and a chat line then has the speaker's player ink (R2-ENGINE-6053). The option line's caption is patch.txt row 0x57 (R2-ENGINE-6258, High / Medium, amending R2-ENGINE-6152, R2-ENGINE-6053 and R2-ENGINE-1195).
- Second game: in RU teamplay every shown unit of a rune carrier's player carries `yourflag` (rune F) or `missionflag` (rune A), frame 0; the same pictures mark the rune on the ground. The score panel has no button; in the arena the list opens by F2 or by control 5 of the game menu, key C, which in teamplay opens the quest objectives (R2-ENGINE-6259, High / Medium, amending R2-ENGINE-5863, R2-ENGINE-6020 and R2-ENGINE-6144, whose clauses on the panel's button and on the unit under the flag are retracted).
- Second game: any unit that a player orders to pick up takes a rune, not only a hero, and loses its timed effects. The return is scored at the cell of that player's hero, whichever unit took it, and the refusals go by the player number. When any unit of that player dies, the rune falls into the sack on that unit's cell (RU a2server) (R2-ENGINE-6260, High / Medium, amending R2-ENGINE-5863 and R2-ENGINE-6145).
- Second game: an event text that comes while a Shop or Inn page is open is drawn at once above the darkened page and takes mouse and keys; its close gives both back to the page. Further texts wait until the page is left (R2-ENGINE-6261, High / Medium, amending R2-ENGINE-5138).
- Second game: a player alone on the map he hosts cannot pause: the Pause key and the stop under an open window need the campaign, and no routine of the tick chain tests the number of players (their callees: Medium) (R2-ENGINE-6262, High / Medium, amending R2-ENGINE-1181 and R2-ENGINE-5011, which is partially retracted in another clause).
- Second game: when a player connects to a running map the others read main.txt rows 0xcc, name, 0xcd (new) or 0xce, name, 0xcf (his name was still on the server) for 5000 ms, without a sound; one who returns reads rows 0xd0, name, 0xd1 (R2-ENGINE-6263, High / Medium).
- Second game: on the failure page reasons 1 and 0 read 4 and 8 bytes before the text array, memory outside the array; one above the last entry reads an unfilled slot of the array's own block. No mission text stands there for them (value: Unknown) (R2-ENGINE-6264, High / Unknown, amending R2-ENGINE-5435, R2-ENGINE-629 and R2-ENGINE-631).
- Second game: a tips panel sent by a town dialogue goes into the mission view, which stays the first child of the root but is not drawn while the town or a room is open; it would appear on the next map (Medium) (R2-ENGINE-6265, High / Medium, amending R2-ENGINE-309).
- Second game: the kill counts of a character file reach the unit card: the server copies section B to the Player and sends the block after the load and again at the entry to the map; a class with 2 or more opens at once (seen in play: Medium) (R2-ENGINE-6266, High / Medium, amending R2-ENGINE-5225).
- Second game: owner byte +0x42 sends only loss reason 0, right after a 2, so it never opens the page. Check 18 runs without a trigger and sends its count: on map 10 a 1, one cycle later a 2, then none (Medium for play) (R2-ENGINE-6267, High / Medium, amending R2-ENGINE-627, R2-ENGINE-631 and R2-ENGINE-3833).
- Second game: the connection windows offer the last kind, address, phone numbers, serial settings and `hatip` text of the registry; the store at exit uses a key opened for reading only, so they should not outlive the program (Medium) (R2-ENGINE-6348, High / Medium).
- Second game: a Shop, Inn, square, Hall, main menu or generator page stops and frees its own sounds when it closes, so the sound of the leaving button is cut (the Druids' and Kaarg inns Medium) (R2-ENGINE-6349, High / Medium).
- Second game: a pixel under a shadow keeps 12/16 of its colour by day, 10/16 from 18 to 21 and 2 to 5 o'clock, 8/16 at night; under the soft sheet 14/16, 13/16, 12/16; overlapping shadows darken again (EN; RU table equal; the RU unit routine differs and its rows were not compared) (R2-ENGINE-6350, High).
- Second game: a double click is a second plain press on the map, on the generator's statistics and on a check box; the pack strip and the spell book have their own act; a base button is not set down again (R2-ENGINE-6352, High).
- Second game: a held button of the inn, the generator sheet or the character list goes up when the pointer leaves it and down when it returns; outside the panel the press is forgotten (R2-ENGINE-6353, High / Medium).
- Second game: an arrow of the documents page acts on the release under the pointer, wherever the press was; an arrow with no page to go to does not light (R2-ENGINE-6354, High / Medium).
- Second game: a volume slider gives -50 dB times the square of the distance from its right end: -12.5 dB in the middle, -50 dB at the left end, 62.6 percent for the default -7 dB; a reopened slider can stand a little right of where it was left (R2-ENGINE-6355, High).
- Second game: two path routines beside the random builder of a lightning have no direct call and no stored address (EN) (R2-ENGINE-6357, High / Medium).
- Second game: the Drop Gold window takes Enter as Ok and Escape as Cancel when the focused control refuses the key; of the other keys it acts only on Tab and the arrows, which move the focus; the amount field leaves Escape to the window (R2-ENGINE-6358, High).
- Second game: the number a player asks for at the next join is byte A +0x30 of his own `.a2c`; the server's loader does not read that byte and no client routine stores the given number (Medium: a server that keeps characters in the same folder overwrites the file) (R2-SESSION-910, High / Medium, amending R2-SESSION-514).
- Second game: menu lists mark the chosen row with a dark bar (6/16 of each channel) whether or not the list has the focus; its text is gold only with the focus, except for rows of the server and map lists that fail a test of the list; the map list also marks one row by a picture (R2-ENGINE-5862). With no row chosen there is no bar. The two coloured lists of the map choice view keep one ink per row; the diplomacy list has no bar. A radio group marks by its button picture (R2-ENGINE-6408, High / Medium, amending R2-ENGINE-5960).
- Second game: a control taken off its page gives the key focus back to the control that had it before; when that earlier control is taken off instead, the page's key holder is emptied, though the present holder keeps its flag. Removal by number (generator, diplomacy page) does not touch the key focus (R2-ENGINE-6409, High / Medium).
- Second game: holding the left button on a long text scrolls it by one line at a time, down in the lower half and up in the upper half, with the times of the scroll bar; a single press does nothing. The bar is made only when the text does not fit, and then takes 26 pixels of its width (R2-ENGINE-6410, High / Medium).
- Second game: the chat line always opens empty: opening it deletes an unsent text of the last time. Only what the last Enter sent is kept, for Up, and an empty Enter clears it (R2-ENGINE-6411, High / Medium).
- Second game: the counter of the town 1 keeper's pictures outlives a visit: leaving while he turns and getting an answer at once in the next visit makes the counter pass its end, and the paint reads outside the answer's array, through an empty pointer from 12 to 23 (the end of the program: Medium). A Yes that comes during a No goes on from the picture reached, then the No plays whole (R2-ENGINE-6412, High / Medium, amending R2-ENGINE-269).
- Second game: in a shop the open spell book takes the place of the deal table; the goods stay on it, a double click still adds to it, and Buy and Sell work with it covered. An item let go over the book goes back. Leaving the shop closes the book first (R2-ENGINE-6413, High / Medium).
- Second game: the map choice view fills its list by a thread, one row per good map file in directory order, and chooses the first; OK, Cancel and, for a joiner, the host's start stop the thread and wait until it has ended the file in hand, so maps not yet read are never listed. How the list of servers is filled was not read (R2-ENGINE-6414, High / Medium).
- Second game: of the picture class's writers only the screenshot was seen in use. The class can also write through a file mapping, pack to RLE and read from a stream, but nothing found calls those routines; the name `game%04d.chr` is never made (EN; Medium) (R2-ENGINE-6415, High / Medium).
- Second game (EN; RU: part of the callees): the ground of the map is kept in a picture of its own that wraps round: a scroll draws only the strips that come into view, a step of half the view or more draws all, and each frame copies the picture in four parts. Water cells (tile classes 8 to 11) have four pictures, 4 ticks of the view's counter +0xa88 each; with the Lighting option off the water stands still (R2-ENGINE-6416, High / Medium).
- Second game: the client has a routine that sums the memory of its pictures, but no call of it was found, so no adapting by that number was found (EN; Medium) (R2-ENGINE-6417, High / Medium).
- Second game: unit pictures are read from their files when a unit of that kind is first drawn, and all are let go at the end of every mission; the tables of structures, map objects and missiles are read anew at every entry; the pictures of structures, map objects and missiles (smoke apart) are read when first drawn (R2-ENGINE-6120, R2-ENGINE-6702). No routine found reads the units' pictures ahead (R2-ENGINE-6418, High / Medium).
- Second game: on a drop an item joins the first equal stack of the strip, else it stands before the item under the pointer; past the end it stands before the money. On the deal table own goods and shop goods never join, goods of two shelves do; an item with flag 0x20 never joins. A full table with no equal stack refuses the drop (R2-ENGINE-6419, High / Medium).

- Second game: a DirectPlay client dropped by the server over a provider without guaranteed delivery is first sent what waits for him, in a loop with Sleep(10) under the transport lock that ends at the sender's limits (that the host stands still: Medium); a Winsock client is closed at once; received packets that are not decoded yet go back to the pool (EN) (R2-SESSION-925, High / Medium, amending R2-ENGINE-5992).
- Second game: an item takes 3 bytes in a bag message, 5 from a quantity of 64, and with effects 7 plus 2 or 4 per effect, except types 3 and 4 and quantity 0, which take the first form; the writer does not test the buffer of 0x8000 bytes, which 10,922 plain stacks fill (EN = RU). A second item form has no way in (Medium) (R2-SESSION-927, High / Medium).
- Second game: the sender word of a message is the player number, or before the join 0x4000 | (connection number & 0x3fff), the client's place in the transport table (Medium), so two connected clients do not answer to one number (EN = RU) (R2-SESSION-928, High / Medium).
- Second game: `dbg_grp.txt`, a registry file written as text and the error and warning boxes of the token module have no way in (Medium: direct references); "Unknown item takeoff" can only reach the log of the server-only program (EN = RU) (R2-ENGINE-6320, High / Medium).
- Second game: spare routines for a straight-line distance, a stock quantity set by item byte +0x45, dice sums and group centres have no way in (Medium: direct references); the distance in use takes the larger axis (EN = RU) (R2-ENGINE-6321, High / Medium).
- Second game: a file asked of the resource opener that no archive holds is looked for in the start folder, then in the Windows folder for temporary files, then in `Allods` on the drive of registry value `CD`; the test of the disc's volume name has no effect (EN) (R2-ENGINE-6322, High / Medium).
- Second game: two lists of names, six for women and nine for men with an empty first place, are read only by the template load for a template name that begins with "Hero"; no row of the installed tables has one (that `#summon` is the only way: Medium) (R2-ENGINE-6323, High / Medium). In EN, the two end callbacks walk seven and ten string slots backwards.
- Second game: taking off armour or a shield subtracts the item's block of 8 words and 6 bytes from both blocks of the person and its weight from +0x8e, with no floor and no limit, so the two cancel while the block is unchanged (Medium); effects of the item are apart (EN; RU by comparison) (R2-ENGINE-6324, High / Medium, amending R2-ENGINE-2719).

- Second game: a SAVE between a cast and the first run of its effect holds the effect without its caster, a point effect on a unit and an area effect on cells. Not run is shown on a unit by base byte +0x40 = 0, on a cloud by +0x4c = 0 (+0x50 is as the apply set it, R2-ENGINE-1262), on a pulsed area by +0x4f = 0. LOAD changes nothing on the target; the next effect pass runs it, and a cloud's start does not store +0x50 (R2-ENGINE-6288, High / Medium, amending R2-ENGINE-1400).
- Second game: none of the eight other stores at +0x204 is a unit's: they write the character-creation screen, the town-square pages and a network ring. No store found by the displacement scan returns a living unit's middle flag byte to 0 (block copies and computed addresses are outside the scan); a member handed over by a script keeps 1 into the next mission (Medium) (R2-ENGINE-6289, High / Medium, amending R2-ENGINE-3750 and R2-ENGINE-5223).
- Second game: a unit that flees by Teleport on its way to an ordered cast gets order 0xc at the landing and forgets the cast. After a refused landing order 0xd or 0xe stays, but its spell word +0x30 is Teleport (the chain over two passes: Medium) (R2-ENGINE-6290, High / Medium, amending R2-ENGINE-1419).
- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: programme 4 with its goal cell held by a standing unit: the far search returns a route to the held cell, the near one a stand-in on the nearest reached ring. With a free, reachable neighbour of the goal the member stops beside it and plans idle at each pass (Medium); at ring 2 the EN unlatched branch prepares Move again (Medium) (R2-ENGINE-6292, High / Medium, amending R2-ENGINE-5463 and R2-ENGINE-1986).
- Second game: no route reaches cell 0: the border ring is blocked. With the whole route grid filled the first possible stand-in is cell (8, 8) (map up to 248 wide), and only for a member 20 or more cells away; nearer, the route is empty and the member re-picks where he stands (Medium) (R2-ENGINE-6293, High / Medium, amending R2-ENGINE-3006).
- Second game: the stale word that the sort of a death list of books and potions compares was last in reach of the last enchant or weapon copy or, with neither, of the effect text of the last potion made (Medium: reach by a linear count over the text, abort branches left out). In EN the potion parser can store a local address there. The final word and item remain Unknown (R2-ENGINE-6294, High / Medium / Unknown, amending R2-ENGINE-5019).
- Second game: the script of mission 96 casts Stone Curse at units 20, 21 and 22, creatures at (21, 65), (22, 70) and (22, 73), not at a peasant (the last two with power 32768, which lays no curse in EN: R2-ENGINE-6447). The grey palette of a cursed unit hangs on client mark 44 and state byte +0x184 of at most 2, the same for a curse by script and one cast in play (map records in both roots; draw EN, the RU body differs in one field offset); that it is seen on the screen is Medium (R2-ENGINE-6295, High / Medium, amending R2-ENGINE-5940 [the curse of the peasants partially retracted] and R2-ENGINE-5310).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. In EN, the victory and next placement paths leave it set. Roster lookup accepts the bit after redeployment (Medium given successful placement) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- Second game: the page of a Shop on a map asks for the player's own hero, whichever unit came; the server answers only when a Shop is at the hero's cell. The message of a second unit is dropped while the page is open. The page changes the selection (EN, R2-ENGINE-6442) (R2-ENGINE-6296 [the kept selection partially retracted], High / Medium).
- Second game: after a tile, height or object record the map loader reads the next header where the last read stopped; no seek uses the record's size. A short tile or object record fills its missing cells with the next bytes of the file, a long one gives its rest as the next header. A short height record leaves the missing cells to the memory behind its block. Cells past the end of the file keep what the allocation held (R2-ENGINE-6298, High / Medium, amending R2-ENGINE-1338).
- Second game: one original save of the entry of mission 10 (`game9999.sav`, set 1) holds 13 group records: programme 3 for the hero's, 18 for the others, goal +0 = mean cell +0x28, radius +0x2d = +0x38 = the spread or 20, +0x30 = 0, and +0x45 = 1 in 9 of them (R2-SESSION-916, High / Medium).

- Second game (EN; RU box unread): a missing or foreign .reg file has its own text, but the box shows only "abnormal program termination" (Medium: no catcher above). A .reg file cut after its signature is not tested; the rest is what memory held (R2-ENGINE-6378, High / Medium, amending R2-ENGINE-6002).
- Second game (EN = RU) text tables: a short row leaves 0, an empty cell -1 (Shapes, Materials: 0 for both), extra columns and members drop. Keywords count in small letters only. A row over 2,560 bytes overruns (Medium) (R2-ASSET-554, High / Medium, amending R2-ASSET-495).
- Second game (EN = RU): the .reg string reader `L2.22409` cuts a text at 2,048 bytes and then leaves no end mark; lists have no limit; a list of numbers read as bytes keeps the low byte of each. In play it reads one text (Medium) (R2-ASSET-555, High / Medium).
- Second game (EN = RU) paths in an archive: both slashes part a path, only 15 characters of a name count, a doubled slash misses, a slash at the end is ignored. A folder's name opens as a false file, a root marked as sorted excepted (R2-ASSET-556, High / Medium).
- Second game (EN = RU) save: the unpacker stops only by the packed length. No run is held to the room its own head word gives, none to the end of the block, so a damaged save can write past its buffer (what follows: Unknown) (R2-SESSION-938, High / Medium, amending R2-ENGINE-723).
- Second game EN messages: 15 of 23 classes have a fixed length, 1 to 159 bytes with the number; the line carries no length. A copy made by the class loses the body in five classes; no copy was found in play (Medium) (R2-SESSION-939, High / Medium). In EN, the base copy takes only the byte at +9.
- Second game (EN; RU in part): one packet can close at most 29 batches, so its one-byte count of end marks cannot wrap; no limit on the waiting list was found (Medium). Bytes and marks are taken strictly in the order of the list (R2-SESSION-940, High / Medium).
- Second game (EN; RU in the order) normal end: program-long objects end in reverse of making: network, connections, shop, quests, archives last. No end read sends over the network; a waiting leave can log a line (Medium). After an error none runs (R2-ENGINE-6379, High / Medium).
- Second game (EN = RU) LOAD: at all 19 places read, the object behind a reference must be of the place's class or built on it, else archive error 6; a number past the list gives 5. An empty reference passes everywhere; a unit list then faults (R2-SESSION-941, High / Medium).
- Second game (EN; RU in part) Inn quests: the ID joins Inn, player and kind, so no two open quests share it (EN). Kill and escort events skip the ID: if one player's quests of two Inns name one target, one death counts in both (EN CROSS2 Inns 60 and 180 can share candidate 196 given skill and draws, Medium) (R2-ENGINE-6380, High / Medium).
- Second game (EN = RU) shop: customers share the stock, each has his own shelf lists and table; no turns. Goods on one's table are out of stock for all at once. A new kind sold is seen by others after re-entry. The shop's end destroys all tables (R2-ENGINE-6381, High / Medium). In EN, three deleting wrappers run the shop end before testing flag bit 0.
- Second game (EN = RU) Inn on the map: the object made for it hears no event. It asks each quest for a check number and acts on 6 to 11 only; 0 and all others pass. Its base class does nothing for any of them (R2-ENGINE-6382, High).
- Second game (EN = RU) map objects: only units and buildings have the first step, only units and three effect classes the second. Items, sacks and plain effects have none; all but units answer size 1 and kind 0; four slots only tell the class (R2-ENGINE-6383, High / Medium, amending R2-ENGINE-2919).
- Second game (EN = RU) unit record for other players: facing goes as one of 16 directions, rounded to the nearest; the place as a whole cell. A walking unit is given with the cell its step goes to; the place inside the cell is not in it (R2-ENGINE-6384, High / Medium). In EN, a turn finishes when the remaining distance equals the speed byte.
- Second game: the RU server's sack pass removes, above its limit, only a sack whose dword +0x44 is 0, and tests no item. Sacks with a rune at its base or of a dying hero have 1 and stay; the sack of a rune that another unit drops at its death on a cell without a sack can be removed until the loss counter sends the rune home (R2-ENGINE-6438, High / Medium, amending R2-ENGINE-5621 and R2-ENGINE-6260).
- Second game (RU client): a row of the arena's full list is "place. name" at the left and the score at the right edge; the panel has one line, "own place/number of names own name", and the own score apart at its right edge, or before the start patch.txt row 0xb7 or 0xb6 (R2-ENGINE-6439, High, amending R2-ENGINE-6144 [a button of the panel and the unit under the flag partially retracted]).
- Second game: Cancel in a connection window, a refused join and a character page closed without a choice always stop the music and open the list again: the address text +0x3d4 is always empty (Medium) and the page word +0x404 is 0 by then. The character list asks for no track (EN) (R2-ENGINE-6440, High / Medium, amending R2-ENGINE-919).
- Second game: a cast adds one of three classes to the effect list, PointEffect, AreaEffect or SpellTransport with one of them inside, all made in the apply `L2.01692`. The source is always a unit; scripts, casting buildings and traps make a hidden one for the cast (EN) (R2-ENGINE-6441, High / Medium).
- Second game: the opening of a shop page and each step to another hero deselect all units and select the hero shown; with a pointer order armed, that order is cancelled instead and the hero is added. Closing stores nothing, so the hero shown last stays selected (Medium) (EN) (R2-ENGINE-6442, High / Medium, amending R2-ENGINE-6296 [the kept selection partially retracted]).
- Second game: with no Shop at the hero's cell the server sends no answer: shelves and deal table stay empty, Buy and Sell have no effect, and an item of the pack laid on the table is taken out of the server's pack and kept nowhere. With the hero fallen and another unit in the Shop the opening reads through an empty list (the end of the program: Medium) (EN) (R2-ENGINE-6443, High / Medium, amending R2-ENGINE-6296 [the kept selection partially retracted]).
- Second game: the documents page and the methods of its records ask for no sound at opening, turning, painting and closing (EN) (R2-ENGINE-6444, High / Medium, amending R2-ENGINE-6354).
- Second game: an order to attack, cast, use a scroll or pick up stores the order word and its target, no prepared or running order. The group pass 1 to 16 ticks later prepares it (Medium: for a group on programme 0), and the unit's step in that same tick starts it, unless a step, blow or cast is still under way. Under Stone Curse the order is stored and prepared but starts only in the step after the one in which the curse ends (EN) (R2-ENGINE-6445, High / Medium).
- Second game: after a blow that destroys a structure the unit has phase 7 and the usual recovery countdown from byte +0x135. No routine found clears its target (Medium), and the test for a dead target does not fire for a structure, so it strikes the ruin again until another order (EN) (R2-ENGINE-6446, High / Medium, amending R2-ENGINE-1925).
- Second game: the power word of a script's cast is kept as 16 bits and read signed: 1 to 255 stands, 256 to 32767 counts as 255, 0 and 32768 to 65535 as 0 (action 21 takes a word of 0 as 99). Stone Curse with power 0 lasts 0 and is not laid, so units 21 and 22 of map 96 get none (EN) (R2-ENGINE-6447, High, amending R2-ENGINE-1742 and R2-ENGINE-6295).
- Second game: sixteen list classes of the client have a routine to save and load themselves, named only by slot +0x8 of their own tables. No call of it was found, so no save writes a list through it (Medium); other code can write the same data, as the file of the Hall of Fame shows (R2-ENGINE-1064) (EN; RU bodies equal) (R2-ENGINE-6490, High / Medium).
- Second game: the right button does nothing on the Inn, the shop buttons, texts, main menu and documents page (Medium where controls overlap). On the pack and goods strips press and release are swallowed. Released on the order panel it sends 0x405 (cancels an armed pointer order, else deselects all), on the hero panel only while application +0x404 is 1. On the spell book press and release drop the picked spell (EN; RU bodies compared) (R2-ENGINE-6491, High / Medium).
- Second game: the client's 144 start and exit routines of fixed objects make empty lists and texts. Only the options (+0x10, +0x18, +0x1c, +0x20, +0x34 = 1, +0x24 = 25), the sound settings (three pairs 5000 and -700, two flags 1) and "No Name" start with values. By direct calls no exit writes the registry, a file or a message; 27 indirect calls were not followed (Medium) (EN; RU bodies equal) (R2-ENGINE-6492, High / Medium).
- Second game: pages are made once at the start and ended only when the main window closes; leaving a page does not end it, but its close slot releases pictures and sounds. By direct calls none of the 165 ends writes the registry; files, messages and the network are reached only through the end of the server object; 147 indirect calls outside it were not followed (Medium) (EN; RU bodies compared) (R2-ENGINE-6493, High / Medium).
- Second game: the sound and voice tables of the client are filled once at the start and freed when the main window closes. The select, attack, move or swarm line of a unit is drawn from 1 to n, where n is the number of files found among 1 to 4; with a gap in the numbers the missing one is silent and the highest never sounds. All four share one stamp: attack, move and swarm are silent within 3000 ms of it, select within 2000 ms (EN; RU bodies equal) (R2-ENGINE-6494, High / Medium).
- Second game: the 54 class makers of the client without a direct call hide no page (Medium): 52 are further forms of makers in use, with no other picture and no number or rectangle of their own, and two copy an object; some set or leave out fields whose use was not read (EN; RU bodies compared) (R2-ENGINE-6495, High / Medium).
- Second game: the road net of the global map is made anew from its picture at each opening of the map and freed at the close. The table is N by N for the N nodes found, without a limit test. Each search resets the best path and empties the shown route before filling it (EN; RU bodies equal) (R2-ENGINE-6496, High / Medium).
- Second game: the pictures of the Inn's and the shops' panels, arrows, buttons and keeper are read at each visit and freed at the close. While a shop is open the ground of its page is filled black from y 388 down, before the controls are painted (what stays visible of it: Medium) (EN; RU bodies compared) (R2-ENGINE-6497, High / Medium).
- Second game: a page has routines that hand out and take in the values of all its controls, in the order of adding and with 4 bytes for a list, a text, a box or a radio group and 0 for controls without a value; a scroll bar or slider hands out 8 bytes and counts 0. No call of them was found (Medium); the pages read ask one control at a time. A text field copies its whole text without a limit (EN; RU bodies equal) (R2-ENGINE-6498, High / Medium).
- Second game: arrow keys move the focus along links that a page sets between its controls: save, load, options, sound panel, network list, serial link, connect window, map choice and the text box have them; no other page calls the link routines (direct stores into the fields were not searched). A link sets its way back, and a later link can replace it: on the save page Up leads from button 4 to the list, Down from the list to button 5 (Medium: the numbers) (EN) (R2-ENGINE-6499, High / Medium).
- Second game: a film that ends, is broken off or cannot be opened goes the same way out: buffer, film and blitter closed, sound off, fades and pans freed. Each film has its own object, so the next takes over no picture, palette or place; the screen is not cleared (EN; RU bodies equal) (R2-ENGINE-6500, High / Medium). In EN, the plan end releases blocks at offsets 0, 0xc and 0x18 in order.
- Second game: the main window has two menu commands (close; the options box with speed and kick), but their menu 101 is loaded only by the hidden second form, and the program has no accelerator table; in play neither can come (Medium). The application itself has only the message table of the library (EN; RU bodies compared) (R2-ENGINE-6501, High / Medium).

- Second game (EN; RU in part) data tables read from Data.bin: row 0 of weapons, armour and shields is empty. Getters test no bound: a weapon or building number past the end makes nothing, a spell's or armour's is read past it (R2-ASSET-578, High / Medium).
- Second game EN: a loaded map file is thrown away whole by each of its four users: mission build, LOAD, cell planes and client view. Nothing of it stays for a second start (Medium: no other holder); each reads the file from disk again (R2-ENGINE-6520, High / Medium).
- Second game (EN = RU) script numbers: of equal ones the last stored wins (units, players, buildings, checks, actions). Missing units, players, groups, buildings are logged. A trigger's unknown check reads register 0, unknown action runs action 0 (R2-ENGINE-6521, High / Medium).
- Second game (EN; RU bodies of both ends differ) script state is one object, deleted at both mission ends, made at each mission build and by LOAD if none lives, so none passes on (Medium: no other holder). Campaign variables lie outside it (R2-ENGINE-6522, High / Medium). In EN, the text script action store copies 0x74 bytes per row.
- Second game EN: a won mission and a shutdown empty the world by two routines. Both destroy each sack, building, effect, corpse, caster and script-cast unit; the win keeps human players and their heroes, the shutdown destroys all (R2-ENGINE-6523, High / Medium).
- Second game (EN; RU in part) groups: a group goes with its last member unless dword +0x2c at group +0x44 is set (a script mark: Medium). A save deletes the human players' empty groups, marked ones too. Its orders end with it (R2-ENGINE-6524, High / Medium).
- Second game EN: a unit's group goes into the list of the unit's owner, also when a script or an Inn's escort quest gives the unit away; no act found parts the two (Medium), and a group made without a unit names nobody. LOAD keeps a group's owner that stands earlier in the file and makes a later or unknown one null (R2-SESSION-1292, High / Medium).
- Second game (EN = RU) Inn quest events wait in one list without a limit and are used in order of arrival, once in 16 ticks. An event raised meanwhile is used in the same pass. No mission end empties the list (Medium: direct calls) (R2-ENGINE-6525, High / Medium, partially retracted: events left at a map change count for nothing).
- Second game (EN = RU): the end of an open quest or an Inn's offer frees the record and does nothing else, in every kind. An Inn's offers end when its last guest leaves; the Inn's own end drops reward lists unfreed and leaves open quests alone (R2-ENGINE-6526, High / Medium).
- Second game (EN; RU but the weapon) map things go with what they carry (items: Medium). A sack frees its number at once; a unit of kind +0x4a above 1 when settled as fallen, kind 0 or 1 when his body is dust. The lowest free number is next (R2-ENGINE-6527, High / Medium).
- Second game (EN = RU) cells: one record of 60 bytes holds one of each thing: a walker, a flier, a building, a sack, an event and six spell areas, one per kind. It goes when all are empty (a unit's or sack's leave: Medium); an event keeps it (R2-ENGINE-6528, High / Medium).
- Second game EN: of 16 routines that looked uncalled, one has two direct calls, two a stored address, 13 neither (Medium: computed calls). No rule of play was seen in 12 of the 13 (two compared with used ones); one is open (R2-ENGINE-6529, High / Medium).
- Second game EN, DirectPlay without guaranteed delivery: the game numbers packets, keeps each until its number returns, resends after a set wait or twice the mean delay, reorders early ones. Over 64 KB waiting or too old a packet drops the client (R2-SESSION-979, High / Medium).
- Second game EN, second network game in a run: a host gets new client records and tables, a joiner only new packet numbers and delay. Connection numbers go on. A joiner's unanswered DirectPlay packets are not cleared and meet the new host (Medium) (R2-SESSION-980, High / Medium).
- Second game messages: each served number has one object, EN 106 numbers, RU 136, over 22 objects. EN: an unserved number is logged and taken as one byte; its body is not skipped, so its bytes are read as next numbers (R2-SESSION-981, High / Medium). In EN, each of 21 startup pairs uses the same object for creation and the registered end.
- Second game: each frame a client object enters one of five cell grids: sack, structure, living ground unit, flier, or ground unit with state 2 or more. A sack is painted over a body on the same cell, both under living units, fliers above effects. Of one kind a cell shows one (EN) (R2-ENGINE-6460, High / Medium, amending R2-ENGINE-933).
- Second game: letters are copied opaque and cut pixel by pixel at the clip rectangle; the half mix halves the old and the new colour and adds them, for the soft edges of objects and structures, a marked unit and the second sheet of an effect (EN) (R2-ENGINE-6461, High / Medium, amending R2-ENGINE-5374).
- Second game: the add of a single picture sums whole 16-bit words, so a full channel runs into the next; no user was found (Medium). The fast copy of a 256-colour picture leans when 4 does not divide the drawn width (EN) (R2-ENGINE-6462, High / Medium).
- Second game: a lost screen surface is restored in the present, in a loop without a count and only with the focus, the ground surface once in its lock and unlock; map and working picture lie in system memory (EN) (R2-ENGINE-6463, High / Medium, amending R2-ENGINE-6002).
- Second game: lines are cut at the clip rectangle point by point; the shaded line darkens what lies under it; the light added to a dimmed bar cannot pass a channel's maximum (EN) (R2-ENGINE-6464, High / Medium).
- Second game: with no sound output the program runs silent, no message found (Medium); in the sound window Play, Stop and the music slider are disabled with the hint "Music is not available." (EN) (R2-ENGINE-6465, High / Medium, amending R2-ENGINE-339).
- Second game: the music clock counts in the timer step only, stands while the music is paused and is shown nowhere (R2-ENGINE-6466, High / Medium).
- Second game: the message log holds 14, 17 or 22 lines at 640x480, 800x600 or 1024x768 (Medium: the view is as high as the screen), in a network game 14, 24 or 38 (R2-ENGINE-6467, High / Medium, amending R2-ENGINE-5523).
- Second game: a right click on the map deselects all or cancels an armed order; with the button held each motion scrolls by an eighth of its pixels in cells, and motions under 8 pixels are lost and leave it a click (EN) (R2-ENGINE-6468, High / Medium, amending R2-ENGINE-5372).
- ROM2 EN motion with button bit 0 set selects the difficulty or hero under the pointer. The difficulty sound and tip dispatch remain on the press path. Motion alone neither replays the sound nor advances the tip. (R2-ENGINE-6469 as amended)
- Second game: on the second generator page plus costs F(v + 1) - F(v) and minus gives F(v) - F(v - 1); the steps 16 to 17 and 18 to 19 cost 0 and work with an empty pool (EN; the RU step routines are equal but for the form of one compare) (R2-ENGINE-6470, High / Medium).
- Second game: the results of the Hall of Fame are read at the program's start and written by its close routine, so a new row is lost if that never runs; an opening loads only pictures and the sound anew (EN) (R2-ENGINE-6471, High / Medium).
- Second game: Game Options, Drop Gold and the name window take their values at Ok only. In the sound window volumes act at once, the box Acknowledgments only at Ok, and Escape drops its change (EN) (R2-ENGINE-6472, High / Medium, amending R2-ENGINE-340).

- Second game: at each end of a map the client empties units, damage numbers and area cells, drops waiting messages and stops all sounds. The burning cells are not emptied, so a tree's fire light can go on at the same cell of the next map (Medium); the message log is emptied only when the next map is entered (EN) (R2-ENGINE-6612, High / Medium).
- Second game: a layout that sets text to both margins and cuts it at its box, and a book of pictures, have no way in (Medium) (EN) (R2-ENGINE-6617, High / Medium).
- Second game: the client keeps 0x24 bytes for a carried item with its own copy of the effects, at most 255 bytes; a part split off a stack is a full copy (R2-ENGINE-6618, High, amending R2-ENGINE-375).
- Second game: the client copies no unit, sack or structure (Medium); only an effect or shot is copied, for the second effect of Teleport (EN) (R2-ENGINE-6619, High / Medium).
- Second game: the generator's detail page and the network character list read their pictures and sounds anew at each opening; a missing picture ends the program with a message (Medium) (R2-ENGINE-6620, High / Medium).
- Second game: the ground under a hint is kept in a picture of 640 x 117 pixels, 8 lines. No test limits a hint; a ninth line, or a hint over 640 wide, writes outside the picture (damage Medium). The 50 shipped map texts stay far below (EN) (R2-ENGINE-6621, High / Medium, amending R2-ENGINE-385).
- Second game: a screenshot is a 24-bit .bmp of the whole screen. Its number starts at 0 with each start of the program, and an older file of that name is replaced without a question (EN) (R2-ENGINE-6623, High).

- Second game: five sounds of `sfx.res` hold no sample in EN and RU: the Druids' `Din1`, `Din2`, `Ddruid5`, `Ddruid6` and `dout`. The greeting of the Druids' Inn and shop and the shop's keeper are silent there (Medium as heard); Kaarg's `Kin2` is missing (R2-ASSET-584, High / Medium).
- Second game: the main menu reads its 27 pictures anew at each opening and frees them at the close. The picture at (480,360) has one frame, so it stands still. A second, larger set of button rectangles is used by nothing (Medium) (R2-ENGINE-6550, High / Medium).
- Second game: files read through the archive reader are read-only: copy, new length, write and lock raise file error 5, flush and abort do nothing. No use of these was found (Medium). A loose file that cannot be opened for another reason than being absent raises the error. The end of the archive list closes loose files still open; an object for an archived entry is not in that list and cannot be read after its archive is gone (Medium) (R2-ENGINE-6551, High / Medium).
- Second game: EN: each opening of the generator page shows the first figure and keeps the difficulty. A default name is replaced by line 20 of `npcnames`, always the same (R2-ENGINE-6791), an empty one stays. In a network game a return from the sheet loses the typed name, statistics, skill and face, not the clan line; a clan line without ":" leaves the old player number. The RU routines of the opening differ in field offsets only (R2-ENGINE-6552, High / Medium; its random name is withdrawn by R2-ENGINE-6791).
- Second game (EN = RU): every OK of the character page builds a new hero from the figure. So after a return from the sheet statistics, skill and face are the figure's first ones again; outside the campaign only the clan line and the difficulty stay (R2-ENGINE-6552, High).
- Second game: the spell book keeps its picked spell into the next mission and the next game of the same run; the right button clears it and a LOAD sets the saved one. The pack strip's first cell is kept per unit; the documents page opens at its first page (R2-ENGINE-6553, High / Medium).
- Second game: the arrow of a drop-down has two pictures, plain and pointed at, none for held or open. Its line is 24 high, the arrow 20 by 20, the list hangs below at full width. The page picks each list's row from a stored setting; an unknown speed gives the first row (R2-ENGINE-6554, High / Medium).
- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).
- Second game: the ground pictures are read again for each map and let go at its end (Medium). `graphics.res` holds rows 0 to 12 of the 32 a map can mark; a marked row without files ends the program, by the code's shape with a box (Medium). The lens table stays to the end of the program (R2-ENGINE-6556, High / Medium).
- Second game: the titles of the music list come from `main\text\tunes.txt`, lines key=value. The last of two equal keys counts, a line without "=" is kept under an empty key, a missing key gives an empty row (as seen: Medium) (R2-ENGINE-6557, High / Medium).
- Second game: a second game in the same run finds the rule tables and the server settings of the first, and after a LOAD may find old quest entries of the server (Medium). The world's lists are emptied at the end of a session; the loading of a new map deletes all quest entries (R2-ENGINE-6558, High / Medium). In EN, the eight strings and eight tables have separate end callbacks.
- Second game: the growing lists of the client have no limit but memory; by default they grow by an eighth of the count, 4 to 1024 entries. Refused memory raises an exception. Reads and plain stores test no number; only the growing store lengthens the list (R2-ENGINE-6559, High / Medium). In EN, the four-byte and eight-byte growth paths both zero new entries.
- Second game: seven client routines have no caller in EN (Medium; RU bodies equal): a box with a free text, a colour rule that rounds instead of cutting, the removal of an aimed scroll from the pack at the client, and four helpers. None holds a text, picture or sound that a player misses (R2-ENGINE-6560, High / Medium).

- Second game (EN = RU): each of the 28 game classes of schema 1 is written under its own name, none as its parent; eight kinds of table line go under TableLine. The Inn's quests and offers have no name and are not written (Medium) (R2-ENGINE-6640, High / Medium).
- Second game EN: a LOAD runs each class's usual maker, then its reader. The Unit apart (not compared), the reader fills what the maker leaves unset. A spell's caster is set to 0 and never saved, so a spell in flight comes back without one (R2-ENGINE-6642, High / Medium).
- Second game EN: a unit a script puts back (actions 17, 33) is told in full to each human player who does not know it, at once if he sees it, else later. One who knew it gets a short notice, even if it changed while away (Medium) (R2-ENGINE-6643, High / Medium).
- Second game EN: a move of goods by the deal table past the end is nothing, above the stack gives the stack. A count of 0 leaves the stack whole and still yields a piece with number 0; the shop's moves refuse it, the pack's do not (Medium: play) (R2-ENGINE-6644, High / Medium).
- Second game EN: a spell destroyed in flight takes the carried spell with it, unacted. An area's hit puts caster and spell on a unit, with exceptions: spells 14, 15, 17, a caster with no owner or data row, a unit failing a test not read (R2-ENGINE-6645, High / Medium).
- Second game EN: some messages go out with bytes left in their object by an earlier message, as the sender leaves a field unset. No receiver reads such a field (Medium), so play is the same; only the bytes on the line differ (R2-SESSION-1011, High / Medium).
- Second game EN: client and server share each program-long message object, and 13 server arms can refill the one they are handling. Each copies what it needs first and reads nothing of it afterwards, so no order is garbled (Medium) (R2-SESSION-1012, High / Medium).
- Second game EN: the lists of modems, connection kinds, found games and players grow by one record, with no limit and no test for lack of memory. A repeated search frees the list of games, and until it ends the program keeps the old address (R2-SESSION-1014, High / Medium).
- Second game EN Winsock host: an ended line keeps its place until the host's next pass finds nothing left to send to it; then the place is free for a new client. The new one has another number, so old packets never count as his (R2-SESSION-1015, High / Medium). In EN, the active test checks for 1 at transport +4 and at record offset zero.
- Second game EN: one sender serves four bare messages, given only a number: 0xb7 (map ready), 0xb8 (mission left), 0xaf (host shuts down) to all, 0xb7 and 3 to one joiner. Clients do nothing on 3; the host's own on none of them (Medium) (R2-SESSION-1017, High / Medium).
- Second game EN: another player's unit, unless of a hero's class number, has its clothes sent by 0x9c only while he does not know it; a later change is not told him (Medium). Marks 0xffb of the full state leave out worn slot 3 (+0x214) (R2-SESSION-1018, High / Medium).

- Second game (EN; RU blitters equal, RU unit shadow not read): a unit drawn mirrored has its shadow mirrored too, leaning to the same side. An air unit's (Medium: class) has no lean, only a side shift. Sack and structure shadows are not mirrored (R2-ENGINE-6700, High / Medium).
- Second game EN (RU frame differs): light spots and fog go on each frame after the kept ground is copied. The hour's relight, area cells, a new size, a whole paint, a far jump or an unread routine redraw that ground whole (list Medium) (R2-ENGINE-6701, High / Medium).
- Second game (EN; RU bodies equal): a missile's picture files, smoke apart, are read when it is first drawn in a mission. A missing file shows a fatal error and ends the program (Medium). A spell effect without a table entry draws nothing (R2-ENGINE-6702, High / Medium).
- Second game EN: the 5000 beside each of the three volumes is its slider's length on the sound page, not a volume (Medium: other uses not excluded). The start value -700, -7 dB, holds until the registry or the player gives another (R2-ENGINE-6704, High / Medium).
- Second game (EN; RU bodies equal): when part of the window is uncovered, its paint message copies just that rectangle from the last finished picture and draws the pointer; nothing is drawn anew. Without focus (Medium) it copies nothing (R2-ENGINE-6705, High / Medium).

- Second game (EN; RU bodies equal): a second map maker, L2.09813, has no direct call or stored address, so it never runs (Medium). It reads ground, heights, objects and structures but no units, and stores structure sight as the maker in use does (R2-ENGINE-6703, High / Medium).

- Second game (EN = RU) data.bin ending early gives "Invalid or outdated", result 2; a cut in the last row's values is silent. The program start ignores result 2, the server start reads again and gives up. Later bytes are not read (R2-ASSET-590, High / Medium).
- Second game (EN = RU) map file: units, buildings, sacks and script records have no limit but memory. With a count above the file, each missing building repeats the last; triggers are zeros, other records hold leftover memory (Medium) (R2-ASSET-591, High / Medium).
- Second game (EN = RU) end of an effect, a group or a player: the thing is ended whether its list holds it or not, and only the first entry that names it goes. An effect held twice leaves a dead address in the unit's list (R2-ENGINE-6580, High / Medium).
- Second game (EN = RU) script checks 9, 11 and 13 to 17 with nothing to measure: 15 and 16 give 255; 9, 14 and 17 give 0; 11 and 13 write nothing. None of the seven asks whether its unit lives: the place and pack of the body count (R2-ENGINE-6581, High / Medium).
- Second game (EN = RU) script gifts and takings: a gift goes into the pack of a unit, living or dead. Actions 13 and 38 take one piece; 38 takes one from each carrier in the world's unit list (Medium: the list). A wrong item number does nothing (R2-ENGINE-6582, High / Medium).
- Second game (EN) copy of an item: all four item classes copy price, number, marks, shelf tag and each effect as an object of its own. A weapon's spell is made anew from its spell number alone. A split takes one piece and tests nothing (R2-ENGINE-6583, High).
- Second game (EN = RU) network-game shop: each shop step ends the deal of every customer whose player has byte +0x43 = 0 (read as gone: Medium). The customer behind one taken out is passed over until the next step (R2-ENGINE-6584, High / Medium).
- Second game (EN) computer's gatherers of units, around one unit and around a list, have no way in (Medium: no call or stored address found). The one around a unit, read here, would hold a large unit once for each of its cells (R2-ENGINE-6585, High / Medium).
- Second game (EN = RU) empty steps of sacks, items and effect records. In the kill route read, in a network game, only a humanoid killer is paid the gold; a plain creature's routine for it is empty (Medium: other ways of gold not looked for) (R2-ENGINE-6587, High / Medium).
- Second game (EN) step along a way: the routine `L2.15849`, with turn, step and removal of the point reached, has no caller (Medium: computed calls). It would treat a far point as a direction, never as an error (R2-ENGINE-6588, High / Medium).
- Second game (EN) shelf message: shelves and deal table go to the one player who owns the customer's unit. Without a player the program logs an error and sends the list to everyone in the game. An empty place is sent as a blank item (R2-ENGINE-6589, High / Medium).
- Second game (EN) save: only units, groups and the cell planes hand lists to a list's own save slot, and those are other lists. None of 46 more list, table and array routines of that kind runs in a SAVE or LOAD (Medium: calls scanned) (R2-SESSION-995, High / Medium). In EN, the list method at L2.05978 appends dwords in 12-byte nodes on read.
- Second game (EN = RU) LOAD empties the lists of effects, casters, buildings, sacks and spell effects, then adds one entry per count: an empty reference or an object named twice becomes an entry, a count of 0 or below adds none (R2-SESSION-996, High / Medium).
- Second game (EN) `passbase.txt` is read again only when its time is later than at the last login; an older file is passed over. A login while it is missing shuts out all until the server restarts (Medium: no other setter of the name) (R2-SESSION-997, High / Medium).

- Second game (EN) `L2.24164` decides nothing: it makes five empty objects, reads the count of one, throws the number away and ends all five. No call or stored address leads to it (Medium: computed calls) (R2-ENGINE-6586, High / Medium).

- Second game: one sound stands for all water-kind cells near the view and one for all burning cells; the nearest cell gives the loudness, all cells weighted by their loudness the side. They change when the view moves or the animal timer is due, which with no animal near is at every scan, and stop with no such cell near (EN) (R2-ENGINE-6670, High / Medium, amending R2-ENGINE-2803).
- Second game: after a save is deleted the row that moved up is chosen; the row goes even when the file stays. With no save left the load page closes Ok and Delete (EN) (R2-ENGINE-6671, High).
- Second game: rows only come into the map list. A joined client looks for the host's map only if the host's row number is below its own count, and tests the level of its own row. OK with no row reads before the list (crash: Medium) (EN) (R2-ENGINE-6672, High / Medium, after which R2-ENGINE-5997 and R2-ENGINE-6112 are partially retracted).
- Second game: asking for the internet server list again puts the choice on row 0, so another server can be chosen; OK is tested anew for that row (EN) (R2-ENGINE-6673, High).
- Second game: motion over plus and minus changes only the picture; the press and its repeat change the value. A question over the character list stops motion, press and release there (EN) (R2-ENGINE-6675, High).
- Second game: the message log shows a line break as a blank and breaks a long text into rows at blanks, one word unsplit (the cut at its width is withdrawn, R2-ENGINE-6795); the way in used for the speed notices (Medium) drops a one-row text equal to the last row (EN) (R2-ENGINE-6676, High / Medium).
- Second game: ten list readers of the client test no bound; a wrong number reads the memory beside the list (EN) (R2-ENGINE-6680, High).
- Second game: a picture owns its data, frame table and palette copy, and its end frees all three; a frame number is not tested; the temporary equipment picture loses no bit while the screen format stays (EN) (R2-ENGINE-6682, High).

- Second game (EN = RU) Shapes.txt and Materials.txt: a missing column is 0. Lines under 12 characters are passed over. Room is made for 7 shapes and 16 materials and never grows: one line more is written past the table's end (R2-ASSET-626, High / Medium).
- Second game (EN = RU) text tables: the text of Spells, Magic Items, Units and Humans is what follows the line's last tab. A line ending in a number gives that number as the text; a line without a tab gives the whole line, name included (R2-ASSET-627, High).
- Second game (EN = RU) `#create N name`: N is 1 if absent. A number of 0 or below stays in the name, so the line is refused. Gold is a 32-bit sum that can wrap. An item keeps the low 16 bits of N: 65536 is a stack of 0. "gold" works (R2-ENGINE-6760, High).
- Second game EN: a person whom an Outpost brings back gets the pattern's values and things, but not the attack kind +0xb6. A weapon taken off at death leaves it 0: no weapon skill grows (Medium: nothing sets it again; such a person in play) (R2-ENGINE-6761, High / Medium).
- Second game (EN; RU in part) quest kinds: only the client makes a quest from a kind number in the server's list. Kinds 0, 7 and above 13 become a plain quest that calls itself kind 0, checks no number and that the Inn never checks (R2-ENGINE-6762, High / Medium).
- Second game EN Inn quests: slot +0x28 gives the kind, +0x30 the number checked. Neither was seen to refuse an offer equal to an open quest; one open quest per player and Inn bars doubles within one Inn (Medium), not across two Inns (R2-ENGINE-6763, High / Medium).
- Second game EN: no routine at L2.11305..L2.23045 asks a map object whether it is an item (+0x28) or uses a unit's slot +0x60, so no rule rests on them (Medium: calls of the form register plus offset, receivers placed by routine) (R2-ENGINE-6764, High / Medium).
- Second game EN: LOAD makes a new server state before it compiles the script, so drop places (action 65538) are not added twice (Medium: a save holds none). A won mission empties the list. Its holder is the map loader (R2-ENGINE-6765, High / Medium).
- Second game EN: an armour that a save puts in a person's weapon place is used as a weapon: a strike reads its spell 24 bytes past its end. At his death it can go into the sack and stay in his hand, and the body's end destroys it (Medium) (R2-ENGINE-6766, High / Medium).
- Second game EN: no routine was found to ask a message for a copy of itself, so the 18 copy routines of its classes never run (Medium: 726 calls of the form register plus 4 searched, 711 of them ends of objects) (R2-SESSION-1043, High / Medium).
- Second game EN Winsock server: a join that comes before an accepted login is passed over without an answer or a log line. The connection keeps the login name at +0x2a0; games over DirectPlay hold -1 there and need no login (R2-SESSION-1045, High / Medium).

- Second game: in the text tables of the rules a row is numbered by its place among the lines not passed over; Materials and Shapes have room for 16 and 7 rows and a longer file runs past it; the column titles are saved in data.bin, and only those of Humans are used afterwards (R2-ASSET-620, High / Medium).
- Second game: the lists of numbers in the client part of a save (selection, groups, projectile numbers, spell shortcuts, fog) are always written as lists of 4-byte numbers, also for one number or none, so they come back as saved; an empty group is left out and read as empty (R2-ENGINE-6730, High / Medium).
- Second game: a loose file is opened without sharing and closed before its reader returns, except the current tune and a map refused for its mark, version or number of records, which stays open and shut to everybody until the program ends; a loose file held by another program counts as missing; that a refused map breaks the next map choice is Medium (R2-ENGINE-6731, High / Medium).
- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
- Second game: the data of an effect or voice is read whole at its first play and kept until its page closes or, for the common effect and voice tables, until the program ends; neither volume 0 nor switching the music off gives it back; each first play leaves 4096 bytes unfreed (R2-ENGINE-6733, High / Medium).
- Second game: the parts of a shop answer a number: 2 the hero's row, 4 the deal table, 5 to 8 the shelves, 100 the keeper, 101 the buttons; the order that moves an item carries the numbers of both places and is not sent when an item is put back on the shelf it came from; 100 and 101 move no goods; when the pointer comes to the keeper the lit button is taken back (R2-ENGINE-6734, High / Medium).
- Second game: the objectives window makes its rows and marks once, when it opens; a change that comes while it is open, possible in a network game, is not shown until it is opened again (Medium), while the quest list on the map reads the quests at each paint (R2-ENGINE-6735, High / Medium).
- Second game: the record of an order cannot be overrun by its count; a map part, a word list and an item list longer than their room (65,536, 131,072 and 32,768 bytes) reach other data of the program 2, 2 and 1 bytes further on, for the item list also the object list, the unit registry and the rules; only bytes that wait on the line are written, and no sender with such a length was found (Medium) (R2-SESSION-1035, High / Medium).
- Second game: in seven classes with a counted body the sender writes as many bytes as the receiver takes, a count of 0 included, so an empty list leaves nothing on the line; the receiver of message 0x9c takes its length from the mask of the message before (effect in play Medium); the copy routines of map part, character file and word list copy by a length field that is not set yet, and no such copy was found in play (Medium) (R2-SESSION-1036, High / Medium). In EN, the text copy takes the count at +0xe plus one byte from +0xf.
- Second game: a network connection has no packet records in store at its start, makes one whenever the store is empty and puts it back after use; the store is freed only with the connection object at the end of the program, so it never shrinks; a record holds 142 bytes of data and a longer message is parted (R2-SESSION-1037, High / Medium).
- Second game: the login file is read at each server start, and nothing of an earlier hosting stays; missing lines of a record count as empty, and an empty line after a whole last record makes a record with an empty login and password (that a client can send them: Medium) (R2-SESSION-1038, High / Medium).
- Second game EN shop: each opening starts anew: shelves refilled, deal table empty, first shelf chosen, first cell 0, no lit button. The hero row opens at the first member's place, not always the shown hero's; the keeper's counter is kept too (R2-ENGINE-6850, High / Medium).
- Second game (EN = RU): a shop always opens with its first shelf, fixed by the program: town 1 Armor, Kaarg Armors, the Druids Armors and weapons. Neither the last visit nor the goods decide (R2-ENGINE-6850, High).
- Second game EN first Inn: each visit starts lists, chosen person, buttons, candle and cauldron anew. The keeper's running gesture is kept and restarts from its first picture without the starting sound (as seen: Medium) (R2-ENGINE-6851, High / Medium).
- Second game EN town squares: nothing of an episode survives leaving. Each entry clears all running marks, sets every episode to rest and draws new waiting times; a cut episode neither goes on nor sounds again. Only town 1 starts one at once (R2-ENGINE-6852, High / Medium).
- Second game EN: leaving a mission or a new map clears no armed order or lit button (in play: Medium); opening an Inn or shop does. The face turned by Tab is not reset between missions. Allowed buttons are recounted at a selection (R2-ENGINE-6853, High / Medium). The small map, and Guard, Stand Ground and Retreat with the book shut, leave the mark of an armed scroll (R2-ENGINE-6853, R2-ENGINE-7948, High).
- Second game EN strips and panels: constant slots +0x88 and +0x8c answer the cell at a point with -1, none (real strips answer for themselves); +0x80 of the hero panel is 1, taken as the source "worn" of a held thing (Medium) (R2-ENGINE-6854, High / Medium).
- Second game EN: main menu and documents page fill the screen black when they open, so black, not the last picture, surrounds them on a larger screen (Medium: no smaller clip). Closing documents repaints the map view and side panels (R2-ENGINE-6855, High / Medium).
- Second game EN: Load, Save and sound boxes are new at each opening, so typed text, chosen row and list place are gone (deletion of sound: Medium). Drop Gold and the generator are made once and keep what opening does not set (R2-ENGINE-6856, High / Medium, partially retracted: which maker is Load and which Save).
- Second game EN: a list given new texts by its value slot changes the texts only: chosen row, first shown row and scroll bar stay, nothing is painted. Setting the row puts all of them right. The found-games list is emptied and filled row by row (R2-ENGINE-6857, High / Medium).
- Second game EN: the list of folders for loose files does not grow in a long run (Medium: computed calls): two or three folders from the start on. No routine takes one out or looks for doubles; a double would change nothing (R2-ENGINE-6858, High / Medium).
- Second game EN: the end of a session has no call that empties the server's quest entries; they go at a map's loading or when a running server drops the player. So a LOAD after leaving a game finds the old entries (Medium) (R2-ENGINE-6859, High / Medium).
- Second game EN: with no sound device the tables are filled and every effect or voice is silent. With a device a missing or empty sfx.reg line leaves a null entry; a user that plays it without a test faults (Medium) (R2-ENGINE-6860, High / Medium).
- Second game EN famehall.dat is read untested. Empty or missing: built-in rows. Cut after a whole row: missing rows repeat the last name, score 0. Over ten rows stay and are rewritten. A name over 1,024 bytes overruns its buffer (R2-ENGINE-6861, High / Medium).
- Second game EN dialogue figure: made anew on each page whose header has npc=. A page without npc= leaves the figure of the page before. The place for it is made only when the first page has npc=; a later npc= without it is a fault (Medium) (R2-ENGINE-6862, High / Medium).

- Second game (EN; RU readers equal) 14 line tables and help.txt are read at the start; no read routine fills the map-hint table. A row number past a file's end reads the next file's lines. A missing file raises an exception (program ends: Medium) (R2-ASSET-638, High / Medium).
- Second game EN: outside the campaign a page or mission replaces only its own text; briefing, objectives and failure texts of the last campaign mission stay in memory. Item names, melody titles and the folder names of the materials are filled once, at the start (R2-ENGINE-6820, High / Medium, amended by R2-ENGINE-6973).
- Second game (EN; RU loaders equal) lists of unit kinds, structures and missiles have no fixed limit: a record stands at its ID, a gap holds nothing, the later of two equal IDs counts. Two readers do not test a gap (crash: Medium) (R2-ENGINE-6821, High / Medium).
- Second game EN: the main window's close routine writes the Hall of Fame and the settings, ends the server and stops the music; the end of the window object after it only frees windows, texts and lists (Medium: ends in slots unfollowed) (R2-ENGINE-6822, High / Medium, amending R2-ENGINE-6471).
- Second game (EN; RU ends equal) only a shot can ask to leave the client's list; unit, sack and structure never do. An object's end frees effects, marks and pictures and stops no sound (cry runs on: Medium); grids are cleared next frame (R2-ENGINE-6824, High / Medium).
- Second game EN global map: the list of scrolls is set to zero at every opening and nothing found adds one, so no scroll can be seen or clicked (Medium: computed calls). A scroll would have been a box with text that opens under the pointer (R2-ENGINE-6825, High / Medium).
- Second game (EN = RU) global map: of equally long routes the one whose places have the lowest numbers is taken; no place is passed twice; a place where two roads meet stands twice in the route. The two shipped maps hold no equal routes (R2-ENGINE-6826, High).
- Second game (EN = RU) global map: the way back is the way there turned round, point for point, for every two places of the two shipped maps. With a changed map it can differ where two routes are equally long (R2-ENGINE-6827, High).
- Second game EN: nine second makers of inn parts and picture records have no way in (Medium: computed calls). Those of the inn set no rectangle, and those of its four parts no page either; the picture ones leave fields unset (R2-ENGINE-6828, High / Medium).
- Second game (EN = RU) inn: the ends of page and parts run as the program closes, free pictures, sounds, offers and rewards and send nothing (Medium: child ends unread). The one key answered is Escape. The character panel takes no left press (R2-ENGINE-6829, High / Medium).
- Second game (EN; RU file routines equal) famehall.dat: the page draws every row, none or over ten, and the close writes all back. Only a new result cuts the list to ten. A missing or empty file gives the ten set rows (R2-ENGINE-6830, High, amending R2-ENGINE-6060).
- Second game (EN; RU but the opening) sound page: the first row is always marked, whatever plays; the mark never follows. Play on the first row resumes the playing melody, not the first; on another row it starts that one anew (Medium: list fill) (R2-ENGINE-6831, High / Medium, amending R2-ENGINE-340).
- Second game (EN; RU in part) a new light of day only frees unit kinds' colour rows; a variant's 16 rows are made anew at its next draw. In stone, a kind with own palettes takes its first. Pictures of worn things take no light of the hour (R2-ENGINE-6832, High / Medium, amending R2-ENGINE-6556).

- Second game: animal sounds near the view come from three groups by the cell's object: `DeadObject` and more than one phase, `DeadObject` and one phase, `FireObject` -2 without `DeadObject`. A draw over all such cells picks the group, the hour day or night. A draw can take the first sound of the next folder (1 in 7 to 1 in 11 by group and hour, never for the third group by night); the pause is 5 to 9.7 s (R2-ENGINE-6790, High).
- Second game: a default hero name is replaced at the opening of the character page by line 20 of `npcnames`, always the same; outside the campaign the field opens empty; a click on a figure writes its own line over a default name only (R2-ENGINE-6791, High).
- Second game: connection values are read from the registry without a test of type or result: a missing phone number repeats the one before it, any `phonebooksize` is obeyed, an over-long value is refused (Medium); the store copies texts unmeasured (R2-ENGINE-6792, High / Medium).
- Second game (EN): a damage number stays when its unit leaves the client's table; for the rest of its 1000 ms its place is read from the freed unit (what is seen: Medium) (R2-ENGINE-6793, High / Medium).
- Second game: a word wider than the message log is not cut; it takes a row of its own and is wider than its row (what is drawn past the edge: Medium). A last word exactly as wide as the log makes EN loop without end, RU takes it (R2-ENGINE-6795, High / Medium).
- Second game (EN): only a unit in state 0 or 1 can be found under the pointer, a flier too; a body from state 2 on is drawn without a box. A structure has one while its word +0x7c is 0, a sack none (R2-ENGINE-6796, High).
- Second game: the test of an internet server row says no for an empty list, yet an empty good answer leaves OK as it was (EN); a missing field reads the start of the last one that is there; the level is held to 1 to 4 and compared with the character's bounds; of the numbers only 16 refuses. RU has a way round the level (R2-ENGINE-6797, High).
- Second game (EN): no SAVE or LOAD goes through the save slot of a client list: numbers over units, burning cells, messages and sounds are in no save by that way (computed calls: Medium) (R2-ENGINE-6798, High / Medium).
- Second game: a burning cell goes out only at its 22nd tick. Once the burnt bit is set, a second fire changes nothing; before a Fire Ball's step 8 it starts the count anew; ground of kind 8 to 11 without an object takes each new Fire Ball anew (R2-ENGINE-6799, High).
- Second game: at the program's end the fixed objects are let go in the reverse order of their making, the spare unit after the pointer, before six earlier library entries; none of the ends read touches an object already gone (R2-ENGINE-6800, High / Medium).
- Second game: item cards are shown as hints, and no test holds them to the 8 lines the kept ground has room for. Shop items end at 8 (Medium); the ring of 86 people of map 82 needs 9 (that all its effects are sent: Medium) (R2-ENGINE-6801, High / Medium).
- Second game: a copy of a save, such as `game0000 - Copy.sav`, counts as a second number 0, and Empty Slot then takes the number after it even when that save exists, and replaces it without a question (Medium); a `game*.sav` without `Bsg&` can be replaced too (Medium) (R2-ENGINE-6802, High / Medium).

- Second game EN LOAD: a thing that gets no memory is not left out; the exception ends the LOAD. A broken archive is caught in the LOAD, the world stays half read, and the menu's way goes on to the join as if all were well (R2-ENGINE-6880, High / Medium).
- Second game (EN = RU): a LOAD gives 0 to unsaved fields the maker sets: a summoned creature is saved but leaves its caster's count, a map unit loses Inn offer marks. +0x150 stays unset; no harmful use found (Medium) (R2-ENGINE-6881, High / Medium).
- Second game EN: shop stock, shop magic and the random sack can draw the last row of a list. The sack skips first rows of weapons and armour, not shields: no BareHands, Ring or Amulet (row names Medium) (R2-ENGINE-6882, High / Medium).
- Second game (EN; RU bodies equal, calls not listed): nobody asks the Inn's map object for its x and y (Medium). Its checks read the Inn's cell themselves; near is at most 4 cells along each axis, a 9 by 9 square (R2-ENGINE-6883, High / Medium).
- Second game: EN and RU have equal archive bodies, names and schemas for 28 classes, one signature and one least version, so each should LOAD the other's save (a whole save Medium: not run) (R2-ENGINE-6884, High / Medium).
- Second game (EN; RU calls not listed): a spell on the ground can pass a question to the spell it carries (slot +0x38 to +0x3c), but no call was found that asks an area, so nothing in play depends on it (Medium) (R2-ENGINE-6885, High / Medium).
- Second game EN shop: a request names a shelf place, not the piece. A piece another sold out keeps its place with number 0, so the second buyer gets no wrong piece (Medium): he gets nothing and his shelf again (R2-ENGINE-6886, High / Medium).
- Second game: an EN and an RU program look for the same network games and no version test was found in the join (Medium). 96 of 106 message kinds have one length; the ten with a text do not, and the join holds one: the map's name (R2-SESSION-1075, High / Medium).
- Second game (EN; class equal in RU): the first 0x9c about clothes that a program which has sent none receives is read 22 bytes short: that person gets no clothes, the rest is taken as messages. The next ones are whole (Medium: play) (R2-SESSION-1076, High / Medium).
- Second game EN: the number that a message object is made with goes out in one case found, the talk (0x91, six sends). The other senders store the number. Records for the map's name and text 0xbf are never freed (1,039 bytes each) (R2-SESSION-1077, High / Medium).
- Second game EN: a leave that still waits at the program's end does no harm. The ended message object keeps a full table of the base class, so one byte 0x97 goes into packets that nobody sends, and the log gets the line about the player (R2-SESSION-1078, High / Medium). In EN, the ordinary ends converge on the base table before conditional release.
- Second game (EN = RU): the host's own player gets messages in the same packets as others, handed over in memory, not packed or sent by transport. With the other end gone the packet is dropped, unreported (Medium) (R2-SESSION-1079, High / Medium).

- Second game EN, end of a won mission: no step takes a thing from a hero's pack or changes what he wears. Goods still on a shop's table are lost. A scroll being cast goes back to the pack. That the unread callees leave the pack alone is Medium (R2-ENGINE-6940, High / Medium).
- Second game EN shop: a sold-out piece reaches every customer's screen as an entry of number 0: its place shows bare ground, no picture, price or text, and nothing can be taken there. One with effects may move to another place (Medium) (R2-ENGINE-6941, High / Medium).
- Second game (EN = RU) film: while the main window has no focus the film stands: no frame, fade or pan goes on, and it resumes at the same frame. Alt or any key pressed before the switch has already ended it. Sound and a lost screen: Medium (R2-ENGINE-6942, High / Medium). It adds to the film step of R2-ENGINE-5256. In EN, with tick bit 0 set the wait loop reloads the movie pointer on each attempt.
- Second game (EN = RU): no map or script marks a group to stay empty (Medium: other writers). A computer player's group stays when its last member dies, a human player's is deleted. The list made beside it holds the sacks on the ground (R2-ENGINE-6943, High / Medium).
- Second game (EN; RU but the join) network game: a newcomer who gets the number of a player who left takes over no quest, notice, friend or foe, unit or knowledge of things from him. That no other table goes by number is Medium (R2-ENGINE-6944, High / Medium).
- Second game EN quests: notices are marks per player, sent once in 16 session ticks. Two quests of one player that end alike in that time give one text; done and failed give two. For a number no player holds the marks are cleared unsent (R2-ENGINE-6945, High).
- Second game EN network server: its next map, won or not, goes through the same leave as a campaign win. Script state and drop places are cleared and made anew, so no place stands twice. That no other way leads to the next map is Medium (R2-ENGINE-6946, High / Medium).
- Second game EN: wearing a weapon makes its spell from its effect (LOAD puts the saved one back); taking it off destroys it. Each use writes the power fields anew from the user, so a copy acts alike (Medium: other readers) (R2-ENGINE-6947, High / Medium).
- Second game (EN; RU but the leave): the killed drop worn things and pack as a sack, not the book; NPCs and +0x1a0 units drop neither. A hired man let go at a win is destroyed with all he has: no sack or gold, and no message (Medium) (R2-ENGINE-6948, High / Medium).
- In ROM2 EN the destructor of the holder of worn things (table L2.24393) deletes each item and zeroes its slot. The holder appears unused (Medium) because the EN section scan found no direct caller of its maker. (R2-ENGINE-6948)
- Second game EN campaign SAVE: the slot's file is cut to nothing before any write, so a write that fails for lack of space loses the old save and leaves a broken part. A file not opened stays. An empty box, then the game goes on (both Medium) (R2-SESSION-1091, High / Medium).
- Second game EN network game: a join under a name in use, a computer player's too, is refused; the same character (Medium: two identity words) whose connection is gone takes his old place. So joins give no name twice (R2-SESSION-1092, High / Medium).

- Second game (EN): menu, question and settings boxes are made anew by their message and freed at the close, so a chosen row or a half typed name in one is gone (every one: Medium); twenty pages (squares, shops, inns, character pages, map, credits, Hall of Fame and others) are kept (R2-ENGINE-6910, High / Medium).
- Second game (EN; RU in part): the character sheet and the character list keep the lit mark of a button at the close: the button that closed the page is lit at the next opening until the pointer moves (as seen: Medium) (R2-ENGINE-6911, High / Medium).
- Second game (EN; RU in part): a box opens with the keys on its first enabled control that takes keys, by order of making. Enter at once says Yes to the deletion of a save or a character (as seen: Medium) (R2-ENGINE-6912, High / Medium). In EN, the save button requires a nonzero result from slot +0x20 with argument 4 before forwarding Enter.
- Second game (EN; RU in part): map choice page: the chat list starts empty at each opening, takes a row for each message and has no limit, a wrapped message gives its last piece; the players' list is the client's table from entry 16 up, in the order of the numbers (R2-ENGINE-6913, High).
- Second game: a tune missing in `music.res` raises a file exception; in a window message that gives a box without text, cuts the page's opening short, and the program goes on (both: Medium); in the step of the game loop it ends. A missing effect is silent and tried at each play (R2-ENGINE-6914, High / Medium).
- Second game: Alt+S with a file that cannot be made or written gives a box (as seen: Medium), the program goes on and the number is spent; a cut file stays when the disk is full. In the shots of each tick a file that cannot be made ends the program (R2-ENGINE-6915, High / Medium).
- Second game: a second press of Sell or Buy before the answer sends a second order, which names the unit and no goods; the server finds the goods gone and pays or takes nothing twice (R2-ENGINE-6916, High).
- Second game: fonts 1, 2 and 4 have 224 letters from 0x20 up, font 3 has 64; an empty letter other than the blank draws nothing and moves on 2 pixels; a code below 0x20 is not measured but drawn from outside the tables (outcome Unknown) (R2-ENGINE-6917, High / Medium).
- Second game (EN; RU in part): message 0x88 for a spell a unit has already sets the time of its one mark anew; other spells get marks of their own. The cast pictures of eleven spells would add a mark at each step without a look, but with the installed table they get life 0 and add none (R2-ENGINE-6918, High / Medium). In EN, bolt cleanup empties +0x90 before +0xa4.
- Second game: the sparkle dot is 13 pixels: share w in the middle, 3w/4 beside it, w/2 at the tips of the cross, w/4 on the diagonals; the colour is mixed, and only the drawing box cuts it (R2-ENGINE-6919, High). In EN, the pixel test excludes the right and bottom edges.
- Second game: a unit gets one damage number for each tick in which it is hurt, without a limit; each has its own 1000 ms, the newest lies on top (R2-ENGINE-6920, High / Medium). In EN, the damage list end releases the buffer before testing the flag for releasing the object.
- Second game (EN): the flash of the generator's first page jumps among five places, three levels, Cancel and OK; 3 of 32768 draws take a sixth record that is not there (outcome Unknown) (R2-ENGINE-6921, High / Medium).
- Second game (EN; RU in part): a change of owner leaves the number of a unit; it is still drawn and its digit still chooses the unit (in play: Medium). Death takes it off (R2-ENGINE-6922, High / Medium). In EN, the readout chooses the lowest set bit or returns −1.
- Second game EN: no routine catches the error of a text file missing at the start. The program ends with code 3 and the C library's box "Runtime Error!", which names no file (box seen: Medium); the routines registered for the exit do not run (R2-ENGINE-6970, High / Medium, amending R2-ASSET-638).
- Second game EN: with no registry values the first start runs on values set in the program: GameSpeed 4, FormationMode 1, WimpyMode 0, AutoCasting 0x19, three volumes -700, MusicEnabled 1, picture options on. A missing value keeps its start value (R2-ENGINE-6971, High / Medium).
- Second game EN: an item number without a record is read as 3 bytes; only a counted piece in a list with no extra byte is that long, else the next item starts inside it (what shows: Medium). A shop drops the piece; a card has empty text (R2-ENGINE-6972, High / Medium).
- Second game EN: heropicture.txt gives no face. Its line, chosen by the weapon, names the map body folder of a hero, so a longer file adds nothing past line 30. The list L2.19966 holds not hero pictures but the 16 folders of the materials (R2-ENGINE-6973, High, amending R2-ENGINE-6820).
- Second game EN campaign texts: an empty failure text 2 to 4 is replaced by a common line. From 5 on, and for objectives from 0 on, the first gap ends the list; later sections are never loaded. A reason past the list is not tested (result: Medium) (R2-ENGINE-6974, High / Medium).
- Second game EN: the end of a mission frees the picture lists of map objects, structures and missiles; unit kinds keep the record and lose the pictures. A second load without that would double the map objects (no way to it found: Medium) (R2-ENGINE-6975, High / Medium). In EN, both picture ends release the +0xc string after type-specific cleanup.
- Second game EN: beside the view step and map ends, a client object goes by message 0x6a (its number), a body health below -600 (number under 0x6000), 0x97 (things of a player who left) and an inn end (no other way found: Medium) (R2-ENGINE-6976, High / Medium, amending R2-ENGINE-5139 and R2-ENGINE-6824).
- Second game EN: the class of a client object is asked for only as structure, unit or flier, 23 tests in 17 routines. A bridge passes as structure, a flier as unit. Nobody asks for sack, bridge or shot by class (other ways to tell them: Medium) (R2-ENGINE-6977, High / Medium).
- Second game EN global map: a changed PathMap.bmp is taken without a test of size or depth. A road that forks, ends at no place, or is a second one between two places can make the road builder loop for ever (seen as a hang: Medium) (R2-ENGINE-6978, High / Medium, amending R2-ENGINE-6177). In EN, road table cleanup visits the square of pointers before freeing its rows.
- Second game EN hero row of shop and inn: people stand in the walk order of the client's table: of the numbers 1 to 15 the last put in is first. The fallen are left out, the petrified are not. The second list, of hires, is used by nothing (Medium) (R2-ENGINE-6979, High / Medium). In EN, insertion uses the old count as the index.
- Second game EN save rows show the last write time in local time; Windows takes today's offset, so rows move an hour at the clock change (Medium). Equal times, as a copy keeps (Medium), stand by a side effect of the sort, not by name (R2-ENGINE-6980, High / Medium). In EN, the file list uses a stride of 0x140 bytes.
- Second game EN diplomacy page left open: a player who comes or goes, or new relations from the server, make the list anew. Boxes changed and not yet confirmed are lost, the list goes back to its first row, and the row of the one who left is gone (R2-ENGINE-6981, High, amending R2-ENGINE-4489). In EN, the empty list object takes 20 bytes and its entries take four each.
- Second game EN "Create or Join Game": over modem or serial line a small box, "Dialing now. Please wait..." or "Connecting...", with Cancel; no game: "Game not started."; one found is joined unasked. Else the page, empty until games are found (R2-ENGINE-6982, High). In EN, the centered wait box measures 296 × 168 after rounding.
- Second game EN server page: the table shows 16 players and nothing scrolls it (Medium). Every key but Enter goes to the typed line, so Escape and Tab do not act. Enter sends even an empty line to all; an unknown # order is dropped without a word (R2-ENGINE-6983, High / Medium). In EN, the selection message takes the low then high word of a packed argument.
- Second game EN sound page: a moved volume counts at once, even mid-drag; stopped music takes it at its next start. Ok and Escape keep volumes, random mark and a melody started by Play, not one only marked. Only Ok stores the Acknowledgments box (R2-ENGINE-6984, High / Medium, amending R2-ENGINE-572 and R2-ENGINE-720). In EN, the player reads the music list count at +0x48.

## Unread routines of the client, seventh part (first game)

- Map file unit on a border cell: moved into 8..size-9, then tested; only a taken or blocked cell removes it (ROM1, mission and multiplayer). ROM2 EN moves it too, but with Session +0x74 set a row under 12 is refused (R2-ENGINE-2094) (TERR-408, High / Medium).
- Second game (EN): `.16` letters, `.256` and `.16a` sprites become three classes chosen by the caller, not by the file (endings: Medium); `.16a` is read like `.256`, and only its drawing differs, with a brightness in each pixel; flags, some missiles and town life use it (R2-ASSET-674, High / Medium). In EN, CSprite256 cleanup passes directly to the base end.
- Second game (EN): on the generator's second page, the character page and its list the second press of a fast pair is lost on the picture buttons and the skills; it stores nothing and its release does nothing. Plus, minus and the list take it (R2-ENGINE-7000, High).
- Second game (EN): the pointer is seen while its count +0x20 is not 0; its flag +0xa0 only allows hints. Fifteen openings switch hints off while they run; the credits, the Hall of Fame and the main menu have none for their whole stay (Medium) (R2-ENGINE-7001, High / Medium).
- Second game (EN): an empty 16-bit picture of the client holds what the memory held, an empty 8-bit one is all 0; no size and no refused memory is tested. No followed user shows one before it is painted whole (Medium) (R2-ENGINE-7002, High / Medium).
- Second game (EN): the client numbers a cell of a lasting area x OR 256y and tests no edge; past the left edge the area marks columns 252 to 255 of its rows, and its cells inside the map on even rows go one row down. Not expected in play (Medium: border of 8 cells) (R2-ENGINE-7003, High / Medium). The client dispatchers at EN L2.00466 and RU L2.00461 correspond (R2-SESSION-530). The area calculation was checked in EN only.
- Second game (EN): the client's table of units is emptied at once at a join, at Back on the character page and at the opening of the main menu; that frees no unit, the one shown there is freed next. A number met again finds the same unit (R2-ENGINE-7004, High / Medium).
- Second game (EN): Stone Curse picks a unit's colours, invisibility the way it is drawn, apart from each other: a petrified unseen unit that is drawn at all (its owner shares sight) is grey and half through (as seen: Medium) (R2-ENGINE-7005, High / Medium).
- Second game (EN): a full deal table takes an item only beside one of the same item word and source without flag 0x20; effects and price are not compared. A worn item is refused beside the hero's own equal one (in play: Medium) (R2-ENGINE-7006, High / Medium).
- Second game (EN): server texts with a number reach a log window and a log file in the server-only mode alone, never a player (Medium); eight other texts are thrown away in every mode (R2-ENGINE-7007, High / Medium).
- Second game (EN): no click, drawing or list asks an object for one of the eight picture classes or for CPlayer (Medium); units and structures are asked for (R2-ENGINE-7008, High / Medium).
- Second game (EN): the credits with an empty file close at once; a last row without a line end is not shown; a missing picture ends the program and too wide a row loses both ends (both: Medium) (R2-ENGINE-7009, High / Medium).
- Second game (EN): under a box over the generator's pages or the character page no ground is kept, and the next idle step paints the page again; no trace of the box and no motion under it (Medium: parts cover the page, every box uses one loop) (R2-ENGINE-7010, High / Medium).
- Second game (EN): on the save, load and delete pages the pointer resting on a row shows the label with date and time of the file as a hint; the row shows the label only, Empty Slot has no hint (R2-ENGINE-7011, High).
- Second game (EN): the program's window keeps the label and the file name of the save last chosen, 256 bytes each, both empty at the start; no copy tests a length (a longer label in play: not reached, Medium) (R2-ENGINE-7012, High / Medium).
- Second game (EN): the reader of the packed part of an `.a2c` file stops at the length of the part, not at the size the part states; more bytes run past the memory asked for, with fewer the rest is what the memory held (effects: Medium) (R2-SESSION-1107, High / Medium).

- Second game: in the 142 installed maps no two units, buildings, checks or actions share a number and no group has two owners, so "the last wins" decides nothing. Unit numbers over 10,000 aside, one is missing: a check in map 42 (R2-ASSET-681, High).
- Second game (EN; RU but one trigger of map 52): checks 15 and 16 stand in 51 campaign trigger conditions. 48 ask for nearness and are false with nobody there; three ask for distance and are then true (maps 21, 63, 85; in play: Medium) (R2-ASSET-682, High / Medium).
- Second game EN: asking a table for a number it does not hold leaves no entry (connections, quests, Inns, offers, rewards, script names). A store under a used number replaces the value. No count is a limit; a client who leaves is taken out (R2-ENGINE-7030, High).
- Second game EN: a LOAD does not enter a map's Inns in the quest table (High). In a fresh program that loads a hosted save, no bring, escort or unit quest could then be met at an Inn (Medium: that such a save loads was not followed; no run) (R2-ENGINE-7031, High / Medium).
- Second game (EN = RU) shop page: ground, shelf, heroes' row, deal table, keeper, buttons, painted so. Arrows come after the goods and beside them. Only the buttons lie over another part: 16 columns of the keeper's (repaints of one part: Medium) (R2-ENGINE-7032, High / Medium).
- Second game (EN; RU in part): in a film the main thread serves only window messages: no session tick, no client message is taken in; network threads were not read. It waits without a pause (High). No film over a running map (Medium) (R2-ENGINE-7033, High / Medium).
- Second game (EN = RU) shop: Buy and Sell take a thing out of the table by the thing itself, not by kind or name. The search would pay for a thing it does not find, but both take each thing from the same list they search, so it is always there (R2-ENGINE-7034, High).
- Second game EN: 33 uncited routines from L2.24902 to L2.24903 that do nothing or give 0 have no rel32 call or jump and no stored address, so no order, event or question of the game ends in one of them (Medium: computed calls) (R2-ENGINE-7035, High / Medium).
- Second game (EN; RU in part) units, objects, structures: time and picture lists are read side by side to the end of the shorter; the phase number is not asked. A unit's inherited idle pictures are read from the wrong key (R2-ENGINE-7036, High).
- Second game (EN = RU) quest list on the map: it has no largest number of rows. It grows by 32 lines a quest and runs over the lower edge of the screen, at 640 x 480 from the 13th quest on. A quest's text shows its first three lines (R2-ENGINE-7037, High / Medium).
- Second game EN: 18 deleting forms of page parts, lists and the shop free the memory only on a mark. A second end does no harm to lists and an item's effects, but frees an array twice. No second end in play was found (Medium) (R2-ENGINE-7038, High / Medium).
- Second game EN LOAD, damaged client part, opened after the world is in: a wrong signature, or a number or list key of another kind, ends the program (Medium: no catcher); a cut is not tested; no battle mark counts as a mission (R2-ENGINE-7039, High / Medium).
- Second game EN: a field that a sender leaves unset is 0 in the first message of its class in a run, sent or received; only later ones carry old bytes. Ends and copies of message objects do nothing in play (Medium: copies) (R2-SESSION-1115, High / Medium).

- Second game units.reg, objects.reg and structures.reg (the same files in EN and RU): every time list is as long as its picture list. One object, 7, names pictures past its phase number; its picture file is one of seven that the archive lacks (R2-ASSET-680, High).
- ROM2 `itemname.bin` has a record for each item in the sacks of the installed maps (139 in EN, 327 in RU) and for each thing the shop's pool can hold (R2-ASSET-419, High).

- ROM2 a casting building empties its list of candidates before each pick, so none stays from an earlier group sight (R2-ENGINE-1008, High for this point).

- ROM2 the step after LOAD changes no field of a saved caster but its keys, which become pointers (R2-ENGINE-1011, High for this point).

- ROM2: a script's defence or absorption (action 34) on a person or humanoid ends at the next derive, which rebuilds both words from Reaction and modifiers; a creature's derive writes only +0xa0 and leaves both. EN = RU. (R2-ENGINE-7100, High / Medium).
- Second game: in 55 different files the original wrote, all 435 person records hold defence = max(0, Reaction / 3 + the modifier word), or half of it after a first fall. The modifier word is shield, armour, weapon and defence effects. The original keeps a wrong word of a loaded file and builds the defence from it at the next derive (R2-ENGINE-7100, High).

- ROM2: a caster can be hit by his own area spell: the hook applies the effect before any caster, owner or relation test. A lasting area reaches a walking caster, never a flying one; an instant or row area reaches both. EN = RU. (R2-ENGINE-7101, High).

- ROM2: units of movement kinds 1 and 2 cross a bridge laid over nonzero type-3 cells: the building's own start clears plane bits 1 and 4 and turns terrain byte 5 to 0x20. Medium that no cell entry exists before that pass. EN = RU. (R2-ENGINE-7102, High / Medium).

- ROM2 EN: only a server without a player (mode 3) writes character files, on a map with word 0x84 above 1 and with -saveonserver, -internetserver or its box set. Campaign (word 1 in its maps) and host never do. RU: Medium. (R2-ENGINE-7103, High / Medium).

- ROM2 town tip window: only Space changes the tick box, and only while it has the focus. It gets that when the pointer moves over it and keeps it until another control takes it; no control has it at the opening. Arrival of keys: Medium. (R2-ENGINE-7105, High / Medium).

- ROM2: nine small routines: three destroy an object, two reach list elements, one returns a field, one is a start-up entry; L2.26345 decides whether two goods stack; L2.26346, 1 / e^(x^2), fills a table no draw reads. EN = RU. (R2-ENGINE-7106, High).

EN the offensive candidate loop admits a mode-8 addition without template membership if affordable, offensive and indexed 1..28. Actual selection is Medium. (R2-ENGINE-5589)

- Second game, network play: a sight bit that a unit or a sack gains sends the update saved for that player and clears it; a lost bit sends nothing; the campaign does not compare the bits (R2-ENGINE-7140, High).
- Second game: a point spell at a unit of size 2 uses its anchor cell, at one of size 3 the cell one further on both axes, for the centre of an area, the place of a made thing and the direction (EN) (R2-ENGINE-2002, High).
- Second game: book +0x18 is a note of the last index asked for; of the book's routines only the copy and the save read it, so a wrong value changes no spell (no outside reader: Medium) (R2-ENGINE-602, High / Medium).
- Second game: no server record replaces the key that the client gave a structure from the map (EN; a unit record with a structure's number: Medium) (R2-ENGINE-857, High / Medium).
- Second game: of two buildings that overlap the second holds only its cells before the first common one; the end of the second frees cells of the first too (in play: Medium) (R2-ENGINE-7141, R2-ENGINE-2287, High / Medium).
- Second game: RU raises only corpses of the plain Unit class by Summon and Control Spirit; EN also those of persons (R2-ENGINE-7142, High).
- Second game: a unit in the fog, or an unseen one on the ground, has no box for the pointer and cannot be aimed at; an unseen flier has one (EN) (R2-ENGINE-7143, R2-ENGINE-1136, R2-ENGINE-1144, R2-ENGINE-6796, High / Medium).
- Second game: making a unit at LOAD writes no cell of the map; the direct calls of the three makers reach no cell writer (EN; calls through slots Medium) (R2-ENGINE-1216, R2-ENGINE-1222, High / Medium).
- Second game: a campaign victory writes no movement word of a hero inside a shop or inn; a network game puts him back on the map and writes them (R2-ENGINE-7144, R2-ENGINE-6253, High).
- Second game: record 0x97 empties the name entry of a player who left, so Tab no longer offers his name (R2-ENGINE-6052, High).
- Second game: a talk takes the first unit with the speaker's number in the client's table; an Inn's NPCs are deleted when the Inn is left (R2-ENGINE-7145, R2-ENGINE-1230, R2-ENGINE-1231, High / Medium).
- Second game: the pointer's step runs the music, so a missing next tune ends the program in the game loop (no outer catcher: Medium); inside a window message a box comes and the program goes on (R2-ENGINE-7146, R2-ENGINE-6914, High / Medium).
- Second game: order modes 3 and 7 send at once and store mode 0 again, so no pointer picture belongs to them (R2-ENGINE-1190, High).
- Second game: the quest page has no text for a quest of kind 0; its row shows the state's mark and no words (R2-ENGINE-6762, High).
- Second game: Retreat Mode has the choices 0 "Never", 1 "Low Health", 2 "Medium Health"; the mission entry sends the value held before the LOAD and stores the saved one after that (R2-ENGINE-2021, R2-ENGINE-2022, High / Medium).
- Second game: notice 0x92 with code 1 adds a text line and plays no sound or voice (EN) (R2-ENGINE-2316, High).
- Second game: Load opens with the save written last chosen, Save with the Empty Slot (EN; RU Load equal) (R2-ENGINE-7148, R2-ENGINE-6856, High, partially retracted: which maker is Load and which Save).
- Second game: choosing units by a digit key or a portrait gives no voice; all 13 gesture calls of the order and selection code stand behind the speaker picker (R2-ENGINE-720, High / Medium).
- Second game, RU: the level test of a server row falls away for the page's kind of address, a game type other than the first and a web box closed with Ok (R2-ENGINE-7149, R2-ENGINE-6797, High / Medium).
- Second game: an empty line sent from the server page adds no row to the chat of a client (R2-ENGINE-6983, High).
- Second game: the wait between two shouts, `ShoutDelay`, falls by 1 once in 16 session ticks (R2-ENGINE-6053, High).
- Second game: RU searches loose files in the same order as EN; it enters a missing disc folder into the list without an error (R2-ENGINE-6322, High / Medium).
- Second game: a caster's cast record gets a life above 0 only for flying spells; no spell that marks a unit flies, so its cast picture adds no mark (R2-ENGINE-7150, R2-ENGINE-6918, High).
- Second game: Ctrl and A in the spell book makes Summon or Wall of Earth the automatic spell in EN only; RU ignores the key for these two (R2-ENGINE-449, High).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-927, R2-ENGINE-929, High).
- Second game: the storm sound is that of Blizzard, entry 523, started by the cell picture 23 at its count 8; no weather sound was found (R2-ENGINE-6670, High / Medium).

## ROM2 state and dispatch conditions

- EN initializes the eleven header dwords and trailer to zero. Later dependence on random draws remains Unknown. (R2-SESSION-284, R2-SESSION-664)
- A null terminates the current EN building, sack or caster traversal. (R2-SESSION-996)
- Six of eleven direct EN calls build the inventory picture path from the item ID, including a distinct name format for kind 14. Computed calls remain outside the census (R2-ENGINE-2061).
- The selected spell at character section E +0x1c survives EN party placement and feeds the range test. (R2-SESSION-517)
- All 139 EN and 327 RU sack item occurrences match the local item name index. (R2-ASSET-254, R2-ASSET-419)
- EN equipment checks use class bits 5 to 7 to choose one of seven material words. The loader join is Medium. (R2-ASSET-297, R2-ASSET-420)
- Orc_Sword.4 and .5 start with zero maximum mana in both roots. (R2-ASSET-293)
- In each root all 100 cells using the missing object files are outside the copied rectangle. (R2-ASSET-680)
- RU Valley2 trigger 0 requests Stone Curse once per uninterrupted zero interval starting with register 74 clear. (R2-ASSET-379)
- EN armour effects can dispatch +0x58 even with unchanged weight. (R2-ENGINE-2966)
- The RU paying branch debits mana before the null test. Earlier cancellation remains Unknown. (R2-ENGINE-1548)
- EN map book targeting requires CUnit for a target ID. Attachment presumes a resolved target. (R2-ENGINE-3725)
- EN Stone Curse has double click disabled. A targeted send to a companion needs the order mode Cast or a scroll. (R2-ENGINE-5527, R2-ENGINE-5941)
- EN programme 5 with no candidate gives a centred arrival with command +0x50 clear order 12 at its cell before idle logic. (R2-ENGINE-4511, R2-ENGINE-4514)
- RU inn block 1 pays requested count times parameter 0x25 (Units.XPvalue, Medium). (R2-ENGINE-3854, R2-ENGINE-3900)
- EN map close does not establish a return to town 1 without travel. (R2-ENGINE-5738)

## State across actions and saves

- EN (Medium) Fire Arrow can apply to the retained fallen target with owner intact. No retargeting on this path. Freed storage leaves the result Unknown. (R2-ENGINE-6645)
- EN (High) A planned pickup follows a cell. Reuse of the sack number elsewhere cannot redirect it. Replacement at that cell can be taken. (R2-ENGINE-6527)
- EN (Medium) Action 27 can move a still bound corpse or removed unit without restoring HP or clearing removal. On success state 0 and order 12 precede possible Guard 11 for nonzero owner +0x2c. This holds for a save before further ticks; that the unit is written to the save, and keeps state 0 through L2.00263, is not shown. (R2-ENGINE-4297, R2-ENGINE-4490, R2-ENGINE-4491)
- RU (Medium) On map 72 action 26 leaves two cast opportunities per active record in 32 ticks. Lethal Fire Ball and blow remove matching records, leaving zero. Starts require targets. (R2-ENGINE-1563, R2-ENGINE-4043)

See the save rules (R2-ENGINE-671, R2-ENGINE-4878, R2-ENGINE-4879).

See the effect rules (R2-ENGINE-783).

## ROM2 static cases and limits

- EN Light at powers 10 and 100, cast five updates apart on a stationary ordinary unit: if the strong one was second, sight returns to base 14 updates after the strong cloud expires. If the weak one was second, sight is already normal when the strong cloud expires, assuming one step per update. (Medium, R2-ENGINE-5486).

- EN Load with list focus: after selecting row two and pressing Page Up twice, Enter does nothing, assuming normal key routing. (Medium, R2-ENGINE-5960).

- EN isolated charged Magic Well 3 works from the west and misses from the east if the hero stops at the near edge. (Medium, R2-ENGINE-4316).

- RU dedicated server requests the next map automatically after both lists drain. EN server-only returns to menu on the traced message path (R2-ENGINE-5766). (Medium, R2-ENGINE-4581, R2-ENGINE-5616, R2-ENGINE-5766).

- EN CROSS2: after Space the original hero returns and the raised unit stays, given a separate raised object and a valid return request. (Medium, R2-ENGINE-5771).

- EN mission 60 orders a patrol. Guard diversion and early advance prevent an unconditional arrival or period prediction. (Medium, R2-ENGINE-4942).

- EN an attack order on a target already gone is dropped and the prior order stays; the drop spends no scroll itself. The earlier cancellation returns a held scroll to the bag, except with `+0x64` null (the walking order keeps `+0x68`) or during a running cast (state 0xd or 0xe, `+0x136` = 0), where the release decides. (Medium, R2-ENGINE-3493, R2-ENGINE-5044).

- EN reaches zero turn speed if Slow 75..89 applies to effective speed 6 without another modifier. The half-turn then divides by zero. (Medium, R2-ENGINE-5049).

- EN Quest Meta2 adds one then spends one with no skill change. RU cooperative pickup keeps it. RU deathmatch and teamplay pickup immediately adds ten to five skills up to 100 and keeps no item, assuming the mode mapping. (Medium, R2-ENGINE-4565).

- EN two accepted scroll reads during A's protected wind-up take two more items. A fires, then only the last new cell can fire on mana if valid. With just one further read that cell is B. (Medium, R2-ENGINE-2976, R2-ENGINE-3569, R2-ENGINE-3587).

- EN matching enabled scroll can send a cell request with spell second. The server takes one item before rejecting it if effect order is preserved. (Medium, R2-ENGINE-4707).

- RU one healthy summon stays through the next 32 ticks if the map continues and no other removal intervenes. (Medium, R2-ENGINE-1549).

- EN host Save appears disabled by the control flag. Message 7 can write but network LOAD is unsupported. A surviving EN or RU delivery still fails at or past its original deadline. (Medium, R2-ENGINE-5193, R2-ENGINE-5405).

- EN tower bytes 4 and 5 are allocation-dependent on the traced path. Their numeric values in a pair of saves require the heap contents. (Medium / Unknown, R2-ENGINE-4600).

- EN standing tower with a saved empty caster list produces zero starts on the next two eligible turns on the traced load path. (Medium, R2-ENGINE-4201).

- EN and RU town LOAD retains the saved mask on the paths read. Return keeps the current mask. Mission setup sends the application byte, which wins on delivery (EN R2-ENGINE-5280). (Medium, R2-SESSION-163, R2-SESSION-164, R2-SESSION-596, R2-SESSION-600).

- EN LOAD restores Session +4. One eligible building caster with a surviving target starts once per 16 running ticks. First opportunity is 1 + ((6 minus saved phase) modulo 16). (Medium, R2-SESSION-665).

- EN ordinary campaign entry places the party before either distance latch, assuming timely local join and successful placement near the drop. (Medium, R2-ASSET-682).

- EN hosted server normally supplies zero and New Character copies it (R2-ENGINE-5231), assuming no computed write to the server global. (Medium, R2-SESSION-778).

- EN own-file join after a crash can succeed after matching map-start cleanup. A readable surviving lock still blocks it. (Medium, R2-SESSION-776).

- EN and RU should fail to enter a common named map in either host order given normal message 06 delivery and different length fields (R2-SESSION-1075). (Medium, R2-SESSION-1075, R2-SESSION-981).

- EN guard saves its command post and prior stamp. A failed out-of-range pursuit can copy Session +0 to command +16. Return planning depends on saved phase and age. (Medium, R2-SESSION-343).

- EN cannot start a campaign if the loose file is selected and ends inside Humans, assuming the same file on retry. (Medium, R2-ASSET-590).

- RU map Inn contracts should not survive a fresh process. Even a written world lacks the accepted entry needed for payment on the paths read. (Medium, R2-SESSION-563).

- EN a partial slot can appear if its signature survives. Another intact slot remains independently loadable if page construction succeeds. (Medium / Unknown, R2-SESSION-1091).

- EN default DirectPlay TCP/IP gives up above 16000 ms packet age or above 65536 waiting bytes. A positive stamp between ticks takes 15..30 further ticks to remove the player if the clock advances. (Medium / Unknown, R2-SESSION-925, R2-SESSION-940, R2-SESSION-979).

- EN final type-4 section one ordinary building short appends the previous building twice on a successful map build. Duplicate rendering is unproved. (Medium, R2-ASSET-591).

## ROM2 client conditions

- EN map 82 starts without the sight needed for the worn ring hint (Medium). (R2-ENGINE-6801)
- EN shows damagefire=10-5 as 10-261 when the tag has a label. (R2-ENGINE-6000)
- EN shop reopening needs a fresh notice on an eligible screen (Medium). (R2-ENGINE-6296 partially retracted on selection only)
- EN reason 1 reads before the text array. The body depends on heap contents. (R2-ENGINE-6264)
- EN modem input fits 29 narrow digits by typing. (R2-ENGINE-6792)
- EN cannot save the changed protocol through its read handle under normal access checks (Medium). (R2-ENGINE-6348)
- EN TCP/IP latency is the shortest wait before the same unacknowledged record is sent again; a first send is not held back. (R2-ENGINE-6555)
- EN hands DirectPlay an empty TCP/IP host address; which adapter answers is Unknown. (R2-ENGINE-5996)
- EN multiple selection after LOAD shows a count absent an eligible hover (Medium). (R2-ENGINE-668)
- EN frees the pointer on release by putting the saved system rectangle back. Focus loss depends on the system (Medium). (R2-ENGINE-6030)
- EN row 13 fits at 640 by 480 if enough offers persist (Medium). (R2-ENGINE-7037)
- EN requests a capture error box. Fullscreen visibility depends on focus and display (Medium). (R2-ENGINE-6915)
- EN report calls block the tick for a network-dependent time. (R2-ENGINE-5998)
- EN shop entry takes the pack offset from member zero before clamping. (R2-ENGINE-6850)
- EN shop repaint skips all deal cells with the book open. (R2-ENGINE-6413)
- EN uncaught startup errors can request a termination box. Fullscreen visibility is unknown (Medium). (R2-ENGINE-6002, R2-ENGINE-6378)
- EN Hero_Unarmed.f1 shows Lady Moro given successful creation and name delivery (Medium). (R2-ENGINE-6323)
- EN can retain the dead first group match for the Inn portrait (Medium). (R2-ENGINE-4120)
- RU Talk skips a negative seat. EN reads before the array; a fault from that value was not seen (Medium). (R2-ENGINE-1386)
- EN first LOAD paint adds pending scroll to saved X unless an intervening operation changes it (Medium). (R2-ENGINE-5732)
- EN hosted play excludes the campaign failure page on message 431 hex. (R2-ENGINE-5937)
- EN shop transfer, scroll, refusal and exit request effects. Playback depends on the device. (R2-ENGINE-6084, R2-ENGINE-6090)
- EN draws a Stone Cursed Human at death stage up to 2 grey. An invisible one whose owner shares sight is drawn half mixed with what is behind it (Medium for displayed colour). (R2-ENGINE-5310, R2-ENGINE-5940 partially retracted on the peasant identification)
- EN U subtracts one health per accepted command. Easy and hard starts share a 1500 ms gate. (R2-ENGINE-5832)
- EN mission LOAD with a hero sends the saved kill grades. Hover timing depends on receipt. (R2-SESSION-486)
- EN Druid keeper motion samples contain no sound data. (R2-ASSET-584)
- EN a program that has sent no 0x9c reads the first one it receives 22 bytes short (mask ffb). Later appearance depends on packet order. (R2-SESSION-1076, R2-SESSION-1036, R2-SESSION-1018)
- EN inspected item and information paths show no separate class label (Medium). (R2-ASSET-421)
- RU Start Mission advances before posting the save. Restart posts none on this path (Medium). (R2-SESSION-363)
- EN Save and Load hints use six local calendar fields of the last write time. (R2-ENGINE-7011)


## ROM2 conditions in play

- EN removal retains the victim payload and redirects the cursor into the old free chain. Its contents depend on prior allocations. An empty chain loses the entire live suffix. (R2-ENGINE-6231, Medium).
- EN game0044 has four bats with all three command slots empty and flags 18 decimal. Both fallback book branches require mask 4, absent in 18, so neither route casts without a state change. (R2-ENGINE-832, Medium).
- EN with movement +98 clear skips the executor re-pick. The retained order 5 can strike the ruin again after recovery. A newly completed route can change the order. (R2-ENGINE-6446, R2-ENGINE-1925, Medium).
- EN the mission 10 controller should hold 8 with the shipped registry, 10 on getter fallback. Guard B replacement 20 is a group field. (R2-ENGINE-5851, Medium).
- EN a non-mage with reach 6 and Drain Life on the weapon can apply it on damaging strikes at distances 2 through 6. The particular game1200 file is not an original write. (R2-ENGINE-907, Medium).
- EN the dropped weapon leaves attack kind zero across the copy. A hit before re-equipping skips weapon skill XP. (R2-ENGINE-6761, Medium).


## Static findings and limits

EN unless specified. Each cited card states the assumptions for play.

Two mission 10 snapshots place ten of twenty tracked actors in different lists. No timed movement follows. See R2-SESSION-341.

Mission 20 departure adds town 2. Mission 21 needs a nonzero bank 772. See R2-SESSION-890.

Fresh hotkeys start empty. File reads replace them and the current preview supplies worn items. See R2-SESSION-670, R2-SESSION-672 (partially retracted: the staff of a new mage).

The writer puts Selection before nonempty groups in digit order. Final order depends on insertion. See R2-SESSION-900.

With no relink the restored empty Outpost lists yield no replacements even after 240 passes. See R2-SESSION-502, R2-SESSION-503, R2-SESSION-635.

A retained packet aged 20 seconds exceeds the default TCP retry bound. Queue survival is uncertain. See R2-SESSION-980.

A cold constructor clears the kill count. If the hero persists after three qualifying kills the fourth award uses factor 10/12. See R2-SESSION-410.

Effect records lose stack count and stored price. Ordinary potion quantity survives. See R2-SESSION-671.

A refresh can change the host represented by the same row before Join. See R2-SESSION-1014.

The unchecked spell index addresses a 32-byte row. The result depends on adjacent memory. See R2-ASSET-578.

A pad alone supplies no event or pending destination. See R2-ASSET-387.

Missing trailing cells stay zero. Keyword case matters. The eighth accepted Shapes row exceeds the allocation. See R2-ASSET-626, R2-ASSET-554, R2-ASSET-495.

An archive catch can leave partial state on the menu path into Join. See R2-SESSION-941.

The modifier block is restored before held items. No second equip in transfer or key repair. See R2-SESSION-358.

Action 26 alone sends no picture change. Delivered zero health chooses the final block subject to the first-pass exception. See R2-ENGINE-6582.

First-launch defaults cannot establish the absent installer’s writes. See R2-ENGINE-6971.

An ordinary menu round trip can preserve the draft if no chat close intervenes. See R2-ENGINE-6051, R2-ENGINE-6411.

Three rows and the byte length limit both matter. RU uses a word length. See R2-ENGINE-6121.

Radius four fits at every whole visible centre. A forced corner can wrap. See R2-ENGINE-7003.

An attack already on the client can sound under fog. Fresh network state depends on sight. See R2-ENGINE-6024.

With no matching unit, speaker 23 requests body -57. A failed open takes the fatal error path. See R2-ENGINE-5010.

More than 65536 queued bytes can end a TCP link. Hero removal waits for the clock mark. See R2-ENGINE-5992, R2-SESSION-925.

Film startup continues after the format warning. Output pixels depend on the decoder. See R2-ENGINE-6117.

Return flag 0x10 alone cannot refresh a known observer’s weapon. See R2-ENGINE-6643.

Burning cells persist until tick 22. Remaining light depends on phase and transition ticks. See R2-ENGINE-6612.

- Second game: with an open quest of the Inn its page has no offer: About quest opens nothing, sends nothing and makes no direct sound, the first plaque reads `Cancel quest` and the second is empty (EN) (R2-ENGINE-3930, R2-ENGINE-3931, High).
- Second game: an offer of kind 8 has no text section in EN: About quest opens a page with `Nothing to say` and one button (R2-ENGINE-3856, High; Medium that the dialog buffer still holds `quest.txt`).
- Second game: a left release over the map is a click while the box is at most a 64th of the screen's width on both axes, 10 pixels at 640 and 16 at 1024; a straight drag counts 2 pixels more; a larger box goes to the choice of units, not to the pointer’s arms (R2-ENGINE-7420, R2-ENGINE-606, R2-ENGINE-1190, High).
- Second game: Alt with a click on a numbered unit chooses all units with its lowest number and does not move the view; with own units already chosen it orders a move (R2-ENGINE-6922, High).
- Second game: a worn weapon or shield cannot be lifted or taken off by a double click while the last step drawn was a blow, a shot or a cast; armour can (R2-ENGINE-5671, High).
- Second game: the same refusal holds while the unit is drawn in a blow, a shot or a cast, by the mouse and by the keys F4 to F12; a key pressed then does nothing and is not kept. A weapon or shield lifted off before and let go over the figure then does come off. A drop on the pack or the ground is not tested. The server tests nothing (R2-ENGINE-7963, High; not seen in play: Medium).
- Second game: known spells -1 gives a person with mana all 29 spells and a creature no book. Five Humans rows hold it with mana, none of them on an installed map (R2-ENGINE-7961, High; that none is met: Medium).
- Second game: a player's mage with Heal selected, the spell in his book and mana for it, who is ordered to attack, does not attack. He heals a hurt friend; with nobody hurt he has no prepared order. With no spell selected, or without the mana, he attacks (R2-ENGINE-1629, High for the code in EN and RU, Medium in play; R2-ENGINE-902).
- Second game: on the world map the last step sound starts 9 to 40 points before the end of the route; a route of fewer than 18 points has none (R2-ENGINE-5162, High).
- Second game: of two item slots in one action or check the last is used (EN) (R2-ENGINE-1680, High).
- Second game: a script's structure number is compared as a dword with the signed word of the map; of equal numbers the last in the file is found (EN) (R2-ENGINE-7421, High).
- Second game: Guard and Stand Ground leave the old destination in the command block, and a SAVE writes it (R2-ENGINE-6148, High).
- Second game: on an attack move a mage of a human player with mana below 5 and a reach below 2 stands while his group lists an enemy and walks on when the list is empty (R2-ENGINE-7422, High).
- Second game: a group's order is written into the command block of a dying member too, but his order word is set back to 0 at each step and is saved as 0 (R2-ENGINE-1696, High).
- Second game: a worn armour takes its place and its code from its table row; the kind in the code it was made from has no effect (R2-ENGINE-7423, High).
- Second game: a unit whose turn speed is empty in the table turns with 8 (R2-ENGINE-5049, High).
- Second game: a fallen body plays its dying frames once; every later record of the unit replays the last two, for the owner at each point lost by bleeding and for all at a heal (EN) (R2-ENGINE-7425, R2-ENGINE-4914, High).
- Second game: the line under a key letter is one pixel longer than the letter and one shorter than the step to the next (R2-ENGINE-6917, High).
- Second game: a sloped ground cell stretches the 32 pattern rows over the height of each of its 32 columns and runs the light evenly from the top edge to the bottom edge (R2-ENGINE-7426, R2-ENGINE-996, R2-ENGINE-6416, High).
- Second game: the automatic heal tests neither the regeneration nor the kind of a wounded friend; one with a regeneration word of 0 is chosen again and again and gets nothing (R2-ENGINE-6235, High).
- Second game: the Defensive byte of a spell holds 0 or 1 and the four readers read test it against 0 (R2-ENGINE-1578, High).
- Second game (EN = RU): the report of a hit never runs for Shield, at any target: the carrier asks the Defensive mark of the spell's row alone (R2-ENGINE-1578, High).
- Second game: a sack of a value of 0x80000000 or more is drawn with the smallest picture (EN) (R2-ENGINE-5825, High, partially retracted: the picture follows gold and pieces, not gold alone).
- Second game: on the order panel a held button in the margin puts the light out and leaves an armed order armed; over Guard, Stand Ground and Retreat each motion sends the order again (R2-ENGINE-1191, High).
- Second game: in the main menu a press on a barred button that is let go over a live one does nothing (R2-ENGINE-6064, High).
- Second game: a scroll clicked on free ground in sight casts at the cell for spells 2, 3, 6, 7, 9, 14, 15, 17, 22 and 23; with any other it casts nothing, orders no move and stays in the pack (R2-ENGINE-7424, R2-ENGINE-2809, High).
- Second game: a quest event that waits when a hosted map changes survives, but the next map's loading deletes every quest first, so it is used without effect (R2-ENGINE-6525, High, partially retracted: events left at a map change count for nothing).
- Second game: after a LOAD the diplomacy record 0xb9 reaches the client before the first stamp of the fog; with diagonal 2 in the relation matrix the player's own units uncover nothing, with 0x12 they do (R2-ENGINE-826, High).
- Second game: Ctrl+T shows a joined client a box `Traffic (IN)` with the present, mean and highest rate in bps; it changes no pointer (EN) (R2-ENGINE-7493, R2-ENGINE-1180, R2-ENGINE-1195, R2-ENGINE-4176, High).
- Second game: the picture of a sack on the ground is the whole part of log10 of its gold plus the price of each piece in it, at most 5; a stack counts as one piece, and a sum of 0 or below gives 0 (EN) (R2-ENGINE-7490, R2-ENGINE-5825, High, partially retracted: the picture follows gold and pieces, not gold alone).
- Second game: after a LOAD the list of raised units is empty; the saved ones count against no caster, and a caster is counted only from his next Summon (R2-ENGINE-7494, R2-ENGINE-1255, R2-ENGINE-1256, R2-ENGINE-3109, R2-ENGINE-3749, R2-ENGINE-6881, R2-SESSION-326, High).
- Second game: the class byte of the Retreat setting is 0 for every hired man; he flees at the set 0, 10 or 30 percent of his full health and never backs off (R2-ENGINE-7492, R2-ENGINE-1606, R2-ENGINE-1795, R2-ENGINE-3610, High).
- Second game, Stand Ground: only enemies in reach count and distance within reach plays no part; the lowest score of turn and class weight is taken, and of two equal ones the first in the actor list (R2-ENGINE-7491, R2-ENGINE-2176, High).
- Second game: the middle panel of an Inn frees its pictures at the close of the page in all three Inns (R2-ENGINE-6497, High, partially retracted: the name of the release at the Druids).
- Second game: the Load and the Save page are made anew at each opening and deleted at the close (R2-ENGINE-6856, High, partially retracted: which maker is Load and which Save).
- Second game: in Game Options and Sound Options Enter is Ok, whether a check box, a radio row, a slider or nothing has the focus; only a button in focus takes it first (R2-ENGINE-7515, R2-ENGINE-5965, High).
- Second game: a computer caster at its post whose target has left the group's circle casts on it no more after the next group pass: it looks around, and a mage may help a friend instead; until then, up to 16 ticks, the drawn cast repeats (R2-ENGINE-7516, High).
- Second game: Alt+U counts the units of the world's list, standing and fallen; the dead, units off the map and buildings are not in it, and idle and group choices take their candidates from the same list (R2-ENGINE-5551, R2-ENGINE-5051, High).
- Second game: with nothing, a foreign unit or a building selected the keys of the order letters (Move, Swarm and the rest) arm nothing and send nothing; there is no key for a patrol (R2-ENGINE-1178, High).
- Second game: the screen edge is asked before an armed order or spell, so the pointer shows the arrow there; a click at the edge sends nothing and puts the armed mode out (R2-ENGINE-1190, R2-ENGINE-5823, High; R2-ENGINE-5823 is partially retracted: not only a held item wins over the arrow).
- Second game: the steam of a Fire Ball over water is painted only with the option Lighting on; the fire of a tree asks no option (R2-ENGINE-5904, High).
- Second game: a hero on his way to a sack holds order 2 in a new group with programme 0; a save keeps both, and after a LOAD he walks on and lifts the sack (R2-ENGINE-1626, High).
- Second game: a script's order to attack a dead unit is taken and withdrawn at the group's next turn: programme 0, each member with order 0xc at his own cell (R2-ENGINE-7518, High).
- Second game: the player's own hero is treated by the Retreat setting like a hired man: class byte 0, back-off 0, flight at 0, 10 or 30 percent, whatever he wields (R2-ENGINE-7492, R2-ENGINE-506, R2-ENGINE-1499, High).
- Second game: no poison heals with the installed tables, as protection from water is at most 100 (other writers: Medium); a heal gives a fallen man order 0xc (R2-ENGINE-7519, R2-ENGINE-1696, High / Medium).
- Second game: key E selects every unit of the player on the map, with fliers, summoned and fallen ones, and drops all else; an ally's units, the dead and those inside a shop are left out (R2-ENGINE-7517, R2-ENGINE-1180, High).
- Second game, arena: a living hero who gets the -50 of a round's end dies when his fall is over; with a monster as last attacker his player's score word is then -1 while the list still shows 0 (R2-ENGINE-5760, R2-ENGINE-5761, High; R2-ENGINE-5761 partially retracted: when he dies).
- Second game: of two building slots in one script action or check the last is kept (R2-ENGINE-1680, High).

- Second game: a new network mage enters with the staff of the chosen skill: Fire Arrow, Ice Missile, Lightning, Diamond Dust or Drain Life with power 20, the man with an Uncommon Wood Staff, the woman with a Wood Staff (R2-SESSION-672, R2-SESSION-670, High, partially retracted: the staff of a new mage).
- Second game: the selected spell of a character file (section E +0x1c) is lost at a server load; the byte +0x78 of the unit's block is 0 afterwards (R2-SESSION-517, R2-ENGINE-2630, High).
- Second game: flag bit 0x40 of an item record is item +8, "just picked up"; a character file's reader drops it (R2-SESSION-516, R2-SESSION-671, R2-ENGINE-5972, High / Medium).
- Second game: a character file is written without a word; no use asks for the text row for it by a fixed number (Medium: computed rows) (R2-ENGINE-7540, High / Medium).
- Second game: 19 of the 20 quest things cost -1; such a thing can be laid on the deal table by a drag from the hero's row that crosses no shelf, merchant's picture or command button, or by a double click, counts 0 and alone cannot be sold (EN; RU but the server's message arm) (R2-ENGINE-7541, R2-ENGINE-5507, High).
- Second game (EN = RU): a shop's shelf gets one copy of each admitted book, with quantity 1 (R2-ENGINE-265, R2-ENGINE-5199, High).
- Second game: a map record of type 9 with mode 12 looks for the unit first; when there is none the building is not looked for (R2-ENGINE-1292, High).
- Second game (EN = RU): an invisible unit whose owner shares sight with the player keeps its shadow, in the paler shade; without shared sight neither is drawn (R2-ENGINE-7542, R2-ENGINE-7005, High).
- Second game: a unit summoned, raised or first handed to the player opens the fog at the first client step after its record, though it stands (Medium: its unset last cell is not by chance its own) (R2-ENGINE-7543, R2-ENGINE-5731, High / Medium).
- Second game (EN = RU): goods laid on the deal table while the keeper's phrase on goods runs do not cut it; the new phrase is dropped, the sound of laying plays each time (R2-ENGINE-7544, R2-ENGINE-862, High).
- Second game: a worn thing let go over the pack, in a mission or in a shop, joins the first equal stack, else stands in front of the thing under the pointer; past the end it goes last, before the money (R2-ENGINE-5671, High).
- Second game: a slider and a scroll bar have no click of their own; the Close button of the tip window clicks at the press like every button (EN) (R2-ENGINE-5963, R2-ENGINE-3933, High).
- Second game: a table row is found by its name byte for byte; the makers by name take the first match and `#create` the last, and of the shipped tables only Buildings has equal names (rows 77 to 79). A person's name is made ready before the compare (R2-ENGINE-7565, R2-ENGINE-301, R2-ENGINE-739, R2-ENGINE-2670, High).
- Second game: the Load and Save lists show a save cut short; cut at or before the label, it has the label of the file read before it, or a mix (EN) (R2-SESSION-1250, R2-ENGINE-438, High).
- Second game: LOAD of a save cut short says nothing of the file; cut before the client's mark it ends the program (Medium: read, not run), cut after it the game opens in part (EN) (R2-SESSION-1251, R2-ENGINE-439, High / Medium).
- Second game: a campaign save that cannot be written gives a system box without text and the game goes on; only a file that opens loses its old content (EN) (R2-SESSION-1249, R2-SESSION-1091, High / Medium).
- Second game: a click order for a sack that is gone is dropped without a word to any player; the unit gets a new group and goes on with what it did (R2-ENGINE-7566, R2-ENGINE-2977, R2-ENGINE-7007, High).
- Second game: hired men 1 to 7 have class words 15, 5, 100, 102, 101, 23 and 26, so with one of them alone selected the pack stays shut, the figure gives nothing and he lifts no sack (EN) (R2-ENGINE-7567, R2-ENGINE-5671, R2-ENGINE-5754, High).
- Second game: a unit is drawn in shade row 3 by day and row 8 by night, less where a light falls on its cell, and row 0 under the pointer; the kind's palette number falls back to that of its parent kind, else 0 (R2-ENGINE-7568, R2-ENGINE-956, R2-ENGINE-957, R2-ENGINE-996, R2-ENGINE-5310, High; R2-ENGINE-7568, partially retracted on what sets the row).
- Second game: Fire Ball at a unit flies to the unit's own point, for a size of 2 or more to the middle of its cells, for a time of the distance / 384, and bursts over 3 by 3 cells (R2-ENGINE-7569, R2-ENGINE-1490, R2-ENGINE-6441, High).
- Second game: a unit felled in mid-step keeps both cells of the step closed until its death routine or a raise; death opens both, a raise the second one; at health 0 a walker's body keeps them. A SAVE holds the marks, the occupant and the walk record, and a LOAD closes the same cells again (R2-ENGINE-7570, R2-ENGINE-1213, R2-ENGINE-1215, R2-ENGINE-1222, High / Medium).
- Second game: in the 14 mission saves that the original wrote in its own play the diagonal of the relation matrix is 0x12 for each player (R2-ENGINE-826, High).
- Second game: in the 25 saves that the original wrote in its own play the class byte of the Retreat setting is 0 in all 879 group members, 45 of them of the human player (R2-ENGINE-7492, R2-ENGINE-1795, High).
- Second game: in the 25 saves that the original wrote in its own play a fallen member has order 0 and may keep a prepared order (1 or 11) (R2-ENGINE-7519, High).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play, automatic Heal goes to a wounded flier of the player's own as to a walker, and automatic Bless and Haste too (EN) (R2-ENGINE-6174, Medium).
- Second game: seen in play, a Shield with a counter above 9600 does not run out: 10931 stood through 10540 timer calls and through SAVE and LOAD, while a Shield of 6043 fell by 1 at each call (EN) (R2-ENGINE-6183, Medium).
- Second game: seen in play, a `first|name` of 34 bytes is written cut to 32 and the character list still opens; one of 39 bytes is written with wrong flags and ends the program at the next opening of the list; one of 43 bytes ends it at Enter (EN) (R2-ENGINE-6140, Medium).
- Second game: seen in play, a new character always starts with the first face of the list for his class and sex; no face carries over from a listed or an earlier character (EN) (R2-ENGINE-5226 as amended, Medium).
- Second game: the face arrows of the New Character page stand at y 445 to 477 of the 640 x 480 page, the panel's 205 to 237 counted from its top at 240 (EN) (R2-ENGINE-5900, Medium).
- Second game: seen in play, taking the robe off in the town shop leaves +0xa0 at the full largest mana; the first recompute in the mission takes it to 95 percent (EN) (R2-ENGINE-6146, Medium).
- Second game: seen in play, at the start of mission 10 nine of 13 groups have +0x45 = 1 and only these get a group pass, about one a second; the second pass writes centre, radius words and +0x30 = 1 (EN) (R2-ENGINE-507, Medium).
- Second game: seen in play, a number set in mission 10 is still at the hero in missions 20 and 30, its key chooses him, and the saves of the town and of the mission entry hold `Group1` (EN) (R2-ENGINE-6149, Medium).
- Second game: an item held in the hand goes back to its cell of the hero's strip as soon as another unit is chosen, so it cannot be put on that unit; the release over the figure does nothing (EN) (R2-ENGINE-5671, Medium).
- Second game: a saved mission keeps a cell event: the six bytes stand in the file and the cell moves units after LOAD (EN) (R2-ENGINE-1777, High).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game: seen in play, after LOAD of a save with a Darkness cloud its cells hold the plain cost; each step of a unit brings the factor 4 back to the cells around it, before it walks on them (EN) (R2-ENGINE-5341, Medium).
- Second game: seen in play at the Dragon's goods, the stale word that stands for the key of a book or potion is 0 or a positive address, never below 0 (EN) (R2-ENGINE-5019, Medium).
- Second game: seen in play, a group of six on programme 4 toward a held cell: each walks up, stops beside it and idles there with command +0x50 = 0; toward a free cell the first to arrive is released, the others stop beside him (EN) (R2-ENGINE-6292, Medium).
- Second game: seen in play, a member whose movement +0x90 is set and who stands on +0x76 is released where he stands, though the programme's goal is elsewhere; two people of the player sent to a held cell get goals of their own beside it (EN) (R2-ENGINE-5463, Medium).
- Second game: seen in play, a person given by script action 19 is saved with middle flag byte 1 and has +0x204 = 1 again after LOAD (EN) (R2-ENGINE-5223, Medium).
- Second game, RU: a server list read from a web page leads only to DirectPlay games over TCP/IP; the way to `a2server.exe`, over Winsock, goes through a hat (R2-ENGINE-7149, High).
- Second game: seen in play, a unit ordered to attack goes on after a target that leaves by Teleport beyond its sight: the goal becomes the target's new cell at once, and it keeps the order up to its arrival (EN) (R2-ENGINE-4982, Medium).
- Second game: seen in play, a mage ordered to cast at a unit keeps order, target and spell when the target leaves by Teleport out of sight, and walks to its new cell (EN) (R2-ENGINE-1923, Medium).
- Second game: seen in play, a campaign mission whose dword 0x84 is 2 plays on, builds Outposts and writes a character file, but both loads tried of its saves ended the program (EN) (R2-ENGINE-2651, Medium).
- Second game: in the campaign no Outpost is ever counted after a LOAD, because both loads tried of a save of a map with Outposts ended the program (EN) (R2-ENGINE-4984, High / Medium).
- Second game: the loaded Outpost is not reached in the campaign, as both loads tried of such a save ended the program (EN) (R2-SESSION-503, High / Medium).
- Second game: no save of the campaign holds a Shop, neither of a town nor of a mission; its fields matter in network games only (EN, 36 saves) (R2-ENGINE-2455, High).
- Second game: a new hero stands at cell (0, 0) in the save of the first town; after a mission the town save keeps the last cell; byte +0x6c starts with whatever was in memory (EN) (R2-ENGINE-2457, Medium).
- Second game: an item's key and +0x47 stay the same through SAVE and LOAD; a traded piece may hold a key other than 0 (EN) (R2-ENGINE-2458, High / Medium).
- Second game: 164 of 353 items of the players in 36 saves hold a key other than 0, and several share one (EN) (R2-ENGINE-6150, Medium).
- Second game: of the 36 preference bytes only +0x1f and +0x20 are set; +0x20 becomes 25 at the first mission and stays through town, SAVE and LOAD (EN) (R2-ENGINE-2459, High / Medium).
- Second game: only the hero has a name at +0x80 in the saves, hired persons have none (EN) (R2-ENGINE-2460, Medium).
- Second game: seen in play, programme 4 follows the listed branches for a held and a free target cell (EN) (R2-ENGINE-1986, Medium).
- Second game: after LOAD of a town the server sends the hero first, then every member of the player's groups, the hero once more among them, all with the full mask (EN) (R2-ENGINE-2460, High).
- Second game: seen in play, a guard struck from a place it cannot reach walks off to the far side, comes back to its post when the strikes end, and in the one case seen then stays there though the enemy it cannot reach is still 4 cells off (EN) (R2-ENGINE-3006, Medium).
- Second game: seen in play, an EN copy whose mode word +0x5d8 was written to 3 by memory shows a console with an empty player table and a map list (EN) (R2-ENGINE-6114, Medium).
- Second game: seen in play, the character file is also written in a campaign mission whose map has dword 0x84 above 1 (EN) (R2-ENGINE-1841, Medium).
- Second game: a campaign save of a map with dword 0x84 above 1 stands in the load list as "Server Multiplayer save file." and both loads tried of such a save ended the program (EN) (R2-SESSION-1223, High / Medium).
- Second game: a flier has no height in play: picture, bar, shadow and shots stand at the ground point, and no rise or landing was seen; one bat was seen (EN) (R2-ENGINE-7460, High / Medium).
- Second game, seen in play: a petrified hero takes his greys from shared palette entry 16, row 3 by day and row 4 at dusk (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-5310, Medium).
- Second game, seen in play: a petrified unit under the pointer is lit too and stays grey (row 0 of entry 16) (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-5374, Medium).
- Second game, seen in play: Stone Curse makes the player's own hero grey; the coloured peasants of mission 96 were not cursed (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-5940 [the curse of the peasants partially retracted], Medium).
- Second game, seen in play: shade row 3 by day, row 4 at dusk, row 0 under the pointer (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-7568, Medium, partially retracted on what sets the row).
- Second game: a failure page whose text address cannot be read has an empty body; the program does not fault (R2-ENGINE-5435, High for the length call, Medium for the outcome).
- Second game, mission 10: after the death of unit 32 the failure page has its title and an empty body, seen twice (R2-ENGINE-6264, Medium).
- Second game, seen in play: the death of unit 32 on map 10 opens the failure page with reason 1 (R2-ENGINE-6267, Medium).
- Second game, seen in play: the item of a death is the entry of the sorted list at the drawn index (the drop forced by a memory write) (R2-ENGINE-940, Medium).
- Second game, seen in play: the Dragon of mission 10, his drop forced by a memory write (as shipped he drops nothing), had lists with no book and no potion in the three read; the stale slot was 0 or above; all four draws gave a costly staff (R2-ENGINE-5019, Medium).
- Second game, seen in play: a death on a closed ground cell leaves no sack; its item and gold are lost (the drop forced by a memory write) (R2-ENGINE-2910, Medium).
- Second game, one run: a guard with the map's own sight of 4 took no target 4 cells from a hero he could not reach. With his sight raised to 9 by a memory write he walked off about 12 s, came back to his post and began again, a round in about 24 s (R2-ENGINE-3006, Medium).
- Second game, seen in play: the stand-in goal 8,8 of a failed way (R2-ENGINE-6293, Medium).
- Second game: Group dword +0x24 is x and y in 16 bits each, in 1/256 cell from the map build and in whole cells after the group's first turn; +0x26 is its upper half (R2-ENGINE-5851, Medium).
- Second game, seen in play: at a mission start every unit's command post is its own cell; none is zero (R2-ENGINE-824, Medium).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).
- Second game, seen in play: a won mission ends the hero's Shield, and that recomputes his largest health and mana (R2-ENGINE-5404, Medium).
- Second game: over the open pack or the open spell book the pointer is the default one, also at the edge of the window, where no arrow shows; a thing in the hand still replaces it; the view was seen to scroll at the bottom edge all the same (R2-ENGINE-7616, High; R2-ENGINE-5823, High / Medium, partially retracted: not only a held item wins over the arrow).
- Second game: with shared sight the soft-edge sheet is still drawn over an invisible unit, half mixed as on a visible one: a hero's only with Smoothing on, others' also for type 0x45 (R2-ENGINE-7617, R2-ENGINE-7005, High).
- Second game, Poison Cloud in deathmatch or teamplay (RU a2server.exe): the caster's bit is asked once, at the release of the cast, not at each poisoning (R2-ENGINE-7619, High; that the bit is Bless and that no other program holds the rule: Medium).
- Second game, seen in play: an Outpost's count after a LOAD is neither the saved one nor the reload; it is a left-over word, 0 in nine of eleven, and falls by 1 a pass from the first pass on (R2-ENGINE-4984, Medium).
- Second game, seen in play: a loaded Outpost has group 0, reload 120, no member and a count left to chance (R2-SESSION-503, Medium).
- Second game: such a save loads when it is written without the server's label (EN, one file, a word written) (R2-SESSION-1223, Medium).
- Second game, seen in play: a character file's kill counts open the unit cards at the start of a network map, before any kill (R2-ENGINE-6266, Medium).
- Second game, seen in play: section B of the character file stands in the client's block of counts at the start of the map (R2-ENGINE-5225, Medium).
- Second game, seen in play: a server alone (EN) whose own character file has 70,286 bytes ends by a fault when that player joins; with 527 bytes he joins (R2-ENGINE-5612, Medium).
- Second game, seen in play: with a `[Maps]` list in `server.cfg` the server alone (EN) starts the map and a client joins it (R2-ENGINE-6114, Medium).
- Second game, seen in play: a map-built Outpost starts with reload and count equal to the time of its entry, and +0xb8 equal to e3 less 1 when bit 0 of e2 is set, else -1 (R2-ENGINE-2484, Medium).
- Second game, seen in play: three guards who see an enemy they cannot reach each walk off and come back to the post by themselves, a round in 15 to 28 blocks of 16 ticks; of three members near cell 0, all first walked away; two then moved a cell or two once in 10 or 11 blocks, the third came back and stood (R2-ENGINE-3006, Medium).
- Second game, seen in play: a member less than 20 cells from cell 0 does not walk to the corner once the whole route grid is filled (R2-ENGINE-6293, Medium).
- Second game: a size-1 unit's local search fills only the rows near him; on a new map the other rows hold 0, and a guard's failed way before a hit then gets the goal (255, 254) (R2-ENGINE-7631, High / Medium).
- Second game: the page of a server alone (EN, DirectPlay) has no test for a missing connection; painted once with a player on the map, it ended the program (Medium: one start, the mode written) (R2-ENGINE-7630, High / Medium).

## Additional branch conditions

ROM2 EN draws only the base sheet on arms 28, 30, 23 and 54 and the three standing area paths. The base getter can itself load both sheets when +0x38 and +0x34 are zero. The default +0x28 nonzero path asks for and draws a present second sheet separately. (R2-ENGINE-5554 as amended)

ROM2 EN retries a missing human recording at the next play reaching the sound object with a device. A failed open leaves +0xc clear. The unit voice cooldown still applies. (R2-ENGINE-6860)

ROM2 EN sloped fog uses 17 fractional bits normally and 14 with the reduced table. The vertical step is signed division toward zero before clipping. It adds half a row before masking. (R2-ENGINE-5741)

ROM2 EN local play, type zero at L2.10883 sends a numbered invalid-unit loading warning. Its map line has a 10000 ms head-of-queue duration, subject to eviction and inherited elapsed time. The line is an English warning, in both programs read, that names the unit number as invalid during loading. (R2-ENGINE-2283)

ROM2 EN death lists of 2 to 8 reuse one comparator slot. B starts as the first entry of each remaining prefix. A positive comparison replaces B with A. A comparison with B of type 1, 2 or 7 initializes the slot for later comparisons too. An initial B of another type can expose pre-sort residue. When the first entry of the list is of type 1, 2 or 7, the first comparison writes the slot and the input alone fixes the order. When B has another type, A's key is 0 even if A is keyed. A result of 0 or below keeps B. (R2-ENGINE-5019, amended)

ROM2 EN with an admitted order 2, matching centre, no cell event and clear movement +0x98, the lift and stop precede idle targeting for every arrival phase. Failed routing can instead call the target search before completion. (R2-ENGINE-7566)

The read gates let Bee and Ghost reach the walkers' shadow draw (Medium), yet two ROM1 pictures showed no shadow beside either (ANIM-770). Cause Unknown. ROM2 EN draws none from stage 5. (ANIM-800)

Pack targeting requires both 0x01 and 0x10. A spell on a weapon alone does not arm a cast. (ITEM-570)

The unit draw uses the cell shade unless hover selects row zero. Invisibility can hide the body or blend the selected row. (MAGIC-1150)

The integer array reader clears the array for type zero lengths 0 or 1. Lengths 2 and 5 raise. (R2-ENGINE-7640)

ROM2 EN: a Fire Ball 13 loaded at phase 7 with segments left marks, on its next update, tiles round map (0,0), not its target, except bare kinds 8 to 11. In play Medium. (R2-ENGINE-7641)

The creation preview copies current and maximum health separately. A stat edit rebuilds the template and caps current at maximum. (R2-ENGINE-7643)

ROM1: with the light angle written, the Ghost's shadow is clear and the Bee's is not; why two older pictures showed neither is Unknown. — ANIM-770, ANIM-800, ANIM-803 (Medium)

ROM1, seen once (EN, a mage, one Fire Arrow staff): a double click in the pack on that staff wore it and aimed no spell; ROM2 was not run. — ITEM-570, ITEM-572 (Medium)
- Second game, seen in play: Body one lower shows 132/135, raised again 139/142; the page builds the hero anew at each change and nothing heals him there (R2-ENGINE-7643, High / Medium).
- Second game, seen in play: a Fire Ball saved at phase 1 burns its own cells after the LOAD; saved at phase 7 it marks the cells round (0,0) and four words before the map, in five of six LOADs (R2-ENGINE-7641, High / Medium).
- Second game: a mission saved while a Fire Ball bursts (phase 7) can end the program at the LOAD, by a read before the object plane; one of six LOADs did (R2-ENGINE-7664, High / Medium).
- Second game, seen in play: in five mixed drop lists of 86 to 110 entries no comparison read a word from before the sort; a stale word was the last key or a pointer, never negative (R2-ENGINE-5019, amended, High / Medium / Unknown).
- Second game: the shadow draw ran for Bee and Ghost standing and dead (stage 3; stage 4 Ghost only); walking not logged. Standing, the Ghost shows a narrow edge that touches the body (ANIM-800, High / Medium).
- Second game, seen in play: a hero under Shield and a ghost beside him without it have the same palette row from day to dusk (MAGIC-1150, High / Medium).
- Second game, seen in play: the walk onto a held cell ends in order 0xc only when no enemy holds it; before an enemy the hero keeps order 1 and strikes (one fighter) (R2-ENGINE-4344, Medium).
- Second game, seen in play: the two-column walker `L2.08845` had no call in mission 51 from its start to Mission Completed (R2-ENGINE-4342, High / Medium).
- Second game, seen in play: no unit took order 0x19 in mission 51 up to Mission Completed (R2-ENGINE-4343, High / Medium / Unknown).
- Second game, seen in play: mission 51 played to its end shows no order 0x18 or 0x19; mission 53 stays open (R2-ENGINE-4515, High / Medium).
- Second game, seen in play: no unit of mission 51 held order 0x18 (R2-ENGINE-5643, High / Medium).
- Second game: no campaign script action of selector 14 or 17 (patrol) names a group with a druid (R2-ENGINE-4347, Medium).
- Second game, seen in play: one casting tower in reach gave one cast in each of 217 consumer entries (R2-ENGINE-1562, High / Medium).
- Second game, seen in play: the blow that destroys a casting tower takes its element out of the caster list and its casts end (R2-ENGINE-1563, High / Medium).
- Second game, seen in play: a caster list saved empty was empty after the LOAD, and the standing towers did not cast (one run) (R2-ENGINE-2565, Medium).
- Second game, seen in play: the LOAD of a caster list calls the append once per saved element, 26 of 26 (R2-ENGINE-4201, High / Medium).
- Second game, seen in play: an attack click of a fighter on a casting tower gives a walk to a ground cell, never order 3 (R2-ENGINE-2980, High / Medium / Unknown).
- Second game, seen in play: a fighter with a move order strikes an enemy on the goal cell beside him; with a farther goal he struck none of the enemies beside him (one run) (R2-ENGINE-6292, High / Medium).
- Second game: the script of mission 51 orders only three enemy groups; in one run with the camps killed by a code the battalion stayed in its camp to Mission Completed (R2-ENGINE-7674, High / Medium).
- Second game, seen in play: a fighter sent onto an enemy cell walks up and strikes under the move order (one mission); beside a peaceful person he stops (R2-ENGINE-7675, High / Medium).
- Second game, seen in play: a casting tower casts once per 16 ticks at a unit in reach; after it falls to a blow, and after a LOAD without its element, it is silent (R2-ENGINE-7676, High / Medium).
- Second game: no campaign script action of selector 14 or 17 (patrol) names a group with a druid; the six druids of mission 70, the one mission watched, kept their posts (R2-ENGINE-7677, High / Medium).

## ROM2 order and session transitions

- The second accepted scroll occupies the hand while the first Spell runs. SAVE keeps the second Spell in the command as a key. (R2-ENGINE-7684)
- LOAD clears the sent mask. Zero completion can delay progress exit. Actions zero and 27 both skip the action arms. (R2-ENGINE-7685)
- On a third or farther ring a clear latch prepares Move again unless released. A set latch selects idle planning. (R2-ENGINE-7686)
- After a refused escape the ordered caster marks the old victim before flight can override pursuit. (R2-ENGINE-7687)
- RU teamplay removal sends a still-carried rune home. In a ready match a lost connection or a menu exit (Medium) leaves the player pending instead. (R2-SESSION-1277, amended)
- RU arena admission sets the score flag with record 0x5c even for an empty list. (R2-SESSION-1278)

## Clauses amended beside these rows

- Second game: before the next group pass a fallen man's SAVE holds zero order and action beside the new command block. (R2-ENGINE-1696)
- Second game: a caster list saved empty stays empty after the LOAD (Medium). (R2-ENGINE-2565)
- Second game, teamplay: the rune of a leaving carrier returns in the removal pass, not at the disconnect (Medium). (R2-ENGINE-5863, amended)
- Second game: after a refused escape by Teleport the same pass can replace the preparation; otherwise a distant victim is approached (Medium). (R2-ENGINE-6290)
- Second game, arena: the W panel shows a ready text only while the ready flag is 0; the admission record sets it (Medium). (R2-ENGINE-6439)

## EN target transitions

EN patrol sends the first scan winner to attack planning before the waypoint test. Only prepared 0 or 0xb permits that test. In RU, advance on arrival or an empty route at distance below 3 is Medium in play. The RU equality helper is unread. Retry duration is Unknown. — R2-ENGINE-1624

In EN the decrement to zero returns. On a later visit with nonpositive HP and spent count, HP at most -10 or movement type above 1 triggers death. The ordinary loop checks action 0x10 again after the step and can unlink in that visit. Script timing is Medium. — R2-ENGINE-3014

## Second game: a lost player, shop, orders, routes and fallen units

- Second game: a group's sight asks no member for health, so a fallen one (0 to -10) still adds to it; the head of the member list sets the side (R2-ENGINE-1112, High / Medium).
- Second game: at each cell centre the local route is dropped and the next static-route cell, when one cell away, is tested; a unit that walks or is about to leave it is waited for, else the walker plans round (R2-ENGINE-1827, High / Medium).
- Second game: the building pass that ends a lost customer's shop deal also puts his unit back on the map, before the removal pass (R2-ENGINE-5077, High / Medium).
- Second game: Retreat, Guard and Stand Ground store prepared 0, so a walk not yet begun is cancelled; a walk ordered during a cast waits prepared (R2-ENGINE-541, High / Medium).
- Second game, ready teamplay: a dropped carrier keeps the enemy rune until he is removed by force; he cannot join again (R2-ENGINE-5863, partially retracted, High / Medium).
- Second game: a weapon blow sends only the health record; a unit already down that a blow takes to -10 or less gets none from the strike (R2-ENGINE-7425, High).
- Second game: the way back from cell (255, 254) enters the map by two leftover stack bytes, not by the goal or the unit's facing (R2-ENGINE-7631, High / Medium).
- Second game: after a lost link the shop deal ends without undo; all goods on the table are destroyed and the shelf counts stay reduced (R2-ENGINE-7738, High / Unknown).
- Second game: a script attack order to a group is also stored in a member the script has taken off the map, and his return leaves it (R2-ENGINE-7739, High / Medium).
- Second game: a creature row's equipment string with "Shield" is built as a shield and worn without a class test; no shipped row has one (R2-ENGINE-7740, High / Medium).
- Second game: SAVE writes a unit's own weight word and LOAD reads it back; nothing sums it again (R2-ENGINE-7741, High / Medium).
- Second game: a Bless or Curse mark with no effect behind it is cleared by the unit's next blow, which is then ordinary (R2-ENGINE-7742, High / Medium).
- Second game: the route trace from a stand-in cell adds two unset stack bytes to the cell whenever no neighbour qualifies (R2-ENGINE-879, High / Medium).
- Second game, ready teamplay: the dropped player's removal, and so the rune's return, waits for a forced removal (R2-SESSION-1277, partially retracted, High / Medium).
- Second game, ready teamplay: after a lost line (menu exit: Medium) a player cannot rejoin; a hub query about his character or the operator removes him (R2-SESSION-1283, High / Medium / Unknown).
- Second game: the pass that sends a guard back to his post still looks for a hostile, and an attack can then replace the walk (R2-ENGINE-2175, High / Medium).

## Second-game client questions: pointers, shade, shop and help (additions)

- Second game: app +0x434, set by Ctrl+Numpad plus, takes the clock from the world tick (High). (R2-ENGINE-1182)
- Second game: the routine once read as the timed tick is the tick without a clock; the timed one saves no picture (High). (R2-ENGINE-5750, partially retracted on its second caller only)
- Second game: pictures in a row are saved only in the untimed tick that Ctrl+Numpad plus selects (High). (R2-ENGINE-6915)
- Second game: a Light cell gives shade row 0 and a Darkness cell row 12 before the light map, so Darkness can be darker than the hour (High). (R2-ENGINE-7568, partially retracted on what sets the row)
- Second game: Ctrl+Numpad plus runs one tick without the clock on each idle pass that would tick and, with the window in focus, saves a screenshot each; Ctrl+Numpad minus ends it (High; rate Medium). (R2-ENGINE-7708)
- Second game: a map object animates only while one of its cell and the right, lower and lower-right cells is in sight; else it shows its first picture (High; on screen Medium). (R2-ENGINE-7709)
- Second game: with Animation off every map object shows picture 0 of its sprite file, not its own Index (High; on screen Medium). (R2-ENGINE-7710)
- Second game: units, bodies, fliers, sacks, buildings and map objects take one shade byte per cell: 0 in Light, 12 in Darkness, then the light map; effect pictures and missiles are drawn with row 0 (High; on screen Medium). (R2-ENGINE-7711)
- Second game: Light and Darkness also set the ground shade to 0 or 80 at the corners of the cell (High; on screen Medium). (R2-ENGINE-7712)
- Second game: in a shop a released thing goes to the part under the pointer; the six rectangles are read (High; art edges Medium). (R2-ENGINE-7713)
- Second game: the table takes a thing anywhere unless full or its price is 0, the hero panel puts an own thing on, the keeper and buttons send it home (High). (R2-ENGINE-7714)
- Second game: the help text is one text that ends at its first zero byte (High). (R2-ASSET-638)
- Second game: help.txt is read whole as one string, so a zero byte ends it; the shipped EN and RU files hold none (High). (R2-ASSET-777)
- Second game: pointer periods are 100 ms (pickup 66) or none in effect; the frame count is the sprite's and the index wraps to 0 (High; turn time Medium). (R2-ENGINE-7715)
- Second game: a caster at 0 health or below casts nothing; Drain Life's arm sends two health records and no 0x73 (High; other sends Medium). (R2-ENGINE-7717)
- Second game: no test asks whether a unit or building type has a data record; its first use reads an empty slot or past the table (High; what is seen Medium). (R2-ENGINE-7718)
- Second game: a dragged box shows the default pointer except in the spell-book branch, which keeps its own picture (High; in play Medium). (R2-ENGINE-5823, partially retracted on the edge arrow only)
- Second game: with a spell picked in the open book the pointer stays the spell's while a box is dragged (High for the test; child 3 as the book and play Medium). (R2-ENGINE-7719)
- Second game: the generator flash shows frames 1 to 14 of 15, one a paint more than 63 ms apart; no generator page draws sparkle dots (High). (R2-ENGINE-6921)
- Second game: a shop on a map draws the next-hero arrow in the figure panel's menu corner; the menu message is ignored there (High; on screen Medium). (R2-ENGINE-7720)

## ROM2 mission rules

- Made armour and shields multiply item value 9 by the two +0x50 factors and add 0.5 before truncation for defence. Absorption truncates item value 10 times the two +0x58 factors. (R2-ENGINE-1367, R2-ENGINE-7853)
- Shift toggles the first resolved click hit if owned, or each qualifying own box hit, when the selection contains own units only. Other selected units stay selected. (R2-ENGINE-7854)
- Normal walking samples the move series by distance divided by 16. One straight cell from zero at speeds 24 and 27 gives 11 and 10 samples of eight distinct frames for picture 64. (R2-ENGINE-7855)
- Full relighting skips the outer ring. Interior shade truncates the mean of two separately clamped light values from the projected slopes north and south. (R2-ENGINE-7856)
- The pointer takes the first inclusive interval between interpolated height edges. A horizontal seam belongs to the earlier row and a vertical grid line starts the right column. (R2-ENGINE-7857)
- At zero table maximum a fixed building starts whole in the main pass unless map word +6 is zero and Indestructible is clear. Only SHALLOW type 120 in both editions and Forbland type 133 in RU meet both tests on installed maps. (R2-ENGINE-7858)
- A mission gold drag reduces the visible purse. Escape and F1 through F3 appear to keep the sum in hand (Medium through dialog callbacks). SAVE writes the undebited World purse before a drop. (R2-ENGINE-1181, R2-ENGINE-5557, R2-ENGINE-7859)
- An admitted manual book cast with insufficient mana and done set tries on steps 1 and 2 after setup. Step 3 clears the primary. With done clear the refusal itself has no limit. (R2-ENGINE-5041, R2-ENGINE-7860)
- Falling at health 0 through -9 and entering death state 0x10 both retain the owner. Point damage can still subtract health from either target while present and owned. (R2-ENGINE-2233, R2-ENGINE-7861)
- An active strike precedes the prepared flee walk. On an empty route a ready re-pick resets command age and preserves the strike substate. The ordinary completed strike leaves substate zero for a fresh charge. (R2-ENGINE-2530, R2-ENGINE-7862)
- For a ready walk ordered during a strike, one step clears the primary after recovery and the next runs the walk. This assumes ordinary phase progression without a byte wrap. (R2-ENGINE-7863)
- A fixed building presents the first cell centre for facing. A moving weapon picture counts raw distance in units of 200 and follows the resolved tile rectangle centre. (R2-ENGINE-5707, R2-ENGINE-7864)
- SAVE keeps unit +0x64 after book recovery. A weapon spell triggered by a blow can replace and clear it. Other clears occur on initialization, copy, rebuild, disposal, item release, cancellation, reset and victory under the listed conditions. (R2-ENGINE-7865)

## Party selection through town

Victory selects the hero. Inn and shop select the member displayed, adding when an order was armed. Medium for that choice surviving fresh entry with the same keys and no intervening selection change (R2-ENGINE-6442).

## ROM2 client rules

- With no viewed object, an empty selection shows main.txt rows 47 and 48. A multiple selection shows rows 49 and 50 and the count. (R2-ENGINE-4988)
- With animation enabled, intact buildings of types 12 and 13 start at phase 1. Other installed animated types start at phase 0. (R2-ENGINE-5402)
- Each pickup, gold gain or skill gain row gets 3000 ms at the head of the queue. Overflow can remove it earlier. (R2-ENGINE-5521)
- Script numbers 11001 through 11008 require Session +0x74 to be zero. The first matching name prefix wins in the first owner's list, then in the registry. (R2-ENGINE-5903)
- A ground unit enters grid +0x9c (selector 4) when state +0x184 is at least 2 or bit 0x80 of +0x1b8 is set in any state. The health bar pass skips this grid even with Ctrl+H. (R2-ENGINE-6020)
- The compact item reader clears bit 0x20 for counts 32 through 63. That count bit gives no sparkle. (R2-ENGINE-6086)

## Second game controls and display

- A step or turn can replace the cast picture at the next client update. (R2-ENGINE-929)
- Backspace outside chat clears the mission log. (R2-ENGINE-1178)
- F1 opens help only in mission mode. (R2-ENGINE-1181)
- Delivered order message 0x40c requests sound 8 even on a miss. (R2-ENGINE-1191)
- Save fits seven rows. The previous button positions are retracted. Buttons span y 287..311. (R2-ENGINE-2804)
- Hire requests Add on either dialogue outcome. Fire requests NoAdd. (R2-ENGINE-3930)
- The book frame description is retracted. Selection highlights all 36 by 36 pixels before clipping. (R2-ENGINE-4706)
- Dialogue shows up to seven lines at pitch 17. (R2-ENGINE-5072)
- At a shared light corner the last eligible structure in bucket and link order wins. (R2-ENGINE-5261)
- Strip end presses scroll by one without taking an item. (R2-ENGINE-5670)
- Named chat lines request sound 15. (R2-ENGINE-6053)
- The film list fits nine rows and shades the chosen row. (R2-ENGINE-6408)
- Bar calls visit structure, ground unit and flier in that order per cell. (R2-ENGINE-6460)
- A second skill press delivered as a double click has no sound or tip step. (R2-ENGINE-7000)
- The three shop deal tables each hold five stacks. (R2-ENGINE-7714)
- F12 uses the ninth quick slot. Both direct FPS flag references are reads. (R2-ENGINE-7901)
