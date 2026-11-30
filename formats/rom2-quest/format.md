# ROM2 quest objective machine

<!-- machine-page -->

An objective's state is one `scenario.dll` bank slot, 752 + n, written by script
instant 36 and shown as row n of the briefing window: a 24x24 mark from
`interface/subobj.256` beside the text `#subobjective<n>`. EN and RU clients
read equal. R2-ENGINE-046 (amended; its frame and banner clauses are partially
retracted), R2-ENGINE-888, R2-ENGINE-889, R2-ENGINE-890.

## States and transitions

States are numbered by their writers. No read body names a state.

| State | Written by | Row shown | Mark (frame of `subobj.256`) and text style | Claims and clause grades | Unknowns |
|---|---|---|---|---|---|
| 0 | EnterLocation clear of 752..767; NewGame bank clear | No; the row takes no height | none | R2-ENGINE-046 High (amended); R2-ENGINE-045 High; R2-ENGINE-888 High | none for the row |
| 1 | instant 36 mode 1 from state 0 only | Yes | frame 0 (value 0xa); style global three | R2-ENGINE-046 High (amended); R2-ENGINE-888 High; R2-ENGINE-889 High selection, Medium frame drawing and depiction | The style colours; what frame 0 depicts in play |
| 3 | instant 36 mode 2 from any state but 4; event 253 when bit 2 was clear | Yes | frame 1 (value 0xb); style global one | R2-ENGINE-046 High (amended); R2-ENGINE-889 High selection, Medium frame drawing and depiction; R2-ENGINE-891 High arm, Medium sound | The sound entry 0xe; the colours; sprite method +0x18 body (R2-ENGINE-889) |
| 5 | instant 36 mode 4 from any state; event 254 on every write | Yes | frame 2 (value 0xc); style global two | R2-ENGINE-046 High (amended); R2-ENGINE-889 High selection, Medium frame drawing and depiction; R2-ENGINE-891 High arm, Medium sound | The sound entry 0x10; the colours; sprite method +0x18 body (R2-ENGINE-889) |
| other m | instant 36 mode m (not 1, 2, 4) stores m | Yes if m is nonzero | by bit: 2 before 4 before 1; with none of them no mark and the previous row's style | R2-ENGINE-046 High (amended); R2-ENGINE-888 High | Whether any installed node uses such a mode is outside the maps read |

## Window and text

| Part | Rule | Claims and clause grades | Unknowns |
|---|---|---|---|
| Text cache | Mission entry and LOAD rebuild it from `#subobjective0` up to the first empty text; row i pairs with slot 752 + i. `#subobjective0` is line breaks only in the 34 text members per root that carry subobjective tags; in maps 21 and 31 the objectives that are written are 1 and 2 (R2-ENGINE-890, R2-ENGINE-894, R2-ENGINE-895) | R2-ENGINE-890 High loop, Medium row 0 caching; R2-ENGINE-049 Medium | The emptiness test body |
| Window | Briefing window class, title text 0x44 and the cached briefing; slot 30 builds the rows; one creator call per root | R2-ENGINE-892 High constructor, Medium creator census and base layout | The player action that opens it; the text above the rows |
| Rows | In cache order, nonzero rows only; mark at x 48..72, text from x 80 to width - 48, wrapped; 10 between rows; the window grows, no scroll; button 0x445 closes | R2-ENGINE-888 High, Medium line height | The line-height and wrap helpers |
| Notifications | 254 and 253 play a sound when idle; 250 plays one and posts text 0x61 to the message line; none writes state | R2-ENGINE-891 High arms, Medium sounds; R2-ENGINE-047 High | Which sounds entries 0xe and 0x10 are; the status helper's meaning and 30000 as milliseconds (R2-ENGINE-891) |
| Writers | Direct references in `scenario.dll`: the EnterLocation clear (indexed, covering 752..767) holds the only direct reference to the 752..767 range; no other direct reference to 753..767 | R2-ENGINE-896 High census, Medium completeness | Computed-index writers; bodies receiving the three bank-base pushes at `D2.00223`, `D2.00225`, `D2.00224` (R2-ENGINE-896) |

## SAV and LOAD

SAV carries the bank raw and LOAD restores it (R2-SESSION-031). LOAD rebuilds
the text cache (R2-ENGINE-890) and the read route does not pass EnterLocation,
so slots 752..767 survive a load (R2-SESSION-348, High for the save values,
Medium for the route; Unknown: the callers of the three EnterLocation call sites). The 16 original-made saves hold slot 754 only.

The selected EN/RU SAVE and LOAD bodies request a 4096-byte bank transfer, including the
objective cells (R2-SESSION-368, High for the requests). This static read did not execute stream
restoration or later callbacks; the first cold-LOAD town frame remains Unknown.

## Maps 21 and 31

Both maps write objectives 1 and 2 with instant 36 modes 1 and 2 only (no mode
4, so no state 5) and have no check 24 or check 23, so no condition in these two
maps reads an objective slot (R2-ENGINE-894, R2-ENGINE-895: High wiring; the
condition and end labels Medium). A condition row with a zero check ID is not compiled (R2-ENGINE-893);
the others compare result registers as R2-ENGINE-059 states. A nonzero check ID absent from
the map inserts a new map node when compiled (R2-ENGINE-1453, amended); the node's value is zeroed, so the ID names register 0, the first check's register (Medium; R2-ENGINE-1728).

| Map | Objective | Opens | Completes | Claims and clause grades | Unknowns |
|---|---|---|---|---|---|
| 21 | 1 | first runner pass | Get sack (60,18) reads 0 | R2-ENGINE-894 High wiring, Medium condition meaning | Check arm bodies; whether T4 can pass after T9 |
| 21 | 2 | a controlled unit (reference 10001) within the check-6 distance (constant 4) of unit 46 | same distance, sack nonzero, register 70 nonzero | R2-ENGINE-894 High wiring, Medium condition meaning | as above |
| 31 | 1 | within 4 of unit 101 while player 4 has units | within 4 of unit 101 when player 4 has none; the mission ends complete | R2-ENGINE-895 High wiring, Medium condition meaning and same-pass end | Check arm bodies; runner order |
| 31 | 2 | within 4 of unit 102 while player 4 has units | register 75 = 1, set near unit 100 after register 76 | R2-ENGINE-895 High wiring, Medium condition meaning | as above |

The Opens and Completes cells give the first test of the trigger only, other tests omitted: map 21 objective 1 T0 and T9, objective 2 T1 and T4 (R2-ENGINE-894); map 31 objective 1 T2 and T5, objective 2 T3 and T13 (R2-ENGINE-895). Map 31 objective 1 opens also with register 71 = 0 and completes also with register 74 = 0 (set by its own T5). All condition names are catalog labels. Map names: R2-ASSET-215. Grades belong to the cited clauses; a row is no
stronger than the lowest clause it names. The frame and banner clauses of
R2-ENGINE-046 are partially retracted; R2-ENGINE-889 and R2-ENGINE-891 replace
them.

Script operation reads add these bounds. The zero-check-ID rule covers the first left ID of a trigger as well: a zero first left ID excludes the whole trigger from compilation (High as code; R2-ENGINE-1316). No installed campaign trigger has one, and one campaign trigger (map 42, index 16, both roots) names left check ID 0xFFFFFFFF, which is no check ID of its map (R2-ASSET-248). Every installed script node has a nonempty name and ten nonempty text fields and every trigger a nonempty prefix (R2-ASSET-364); the readers found are two compile-failure messages, a check and an action, that receive the node pointer, and no reader of the text fields or the trigger prefix was found (Medium; R2-ENGINE-1681). In the 46 campaign maps no script operand is a zone record by the bodies read; the type-9 operand of check 21 selects the structure whose type-4 id is its value, and check 21 reads that structure's word +0x42, whose meaning is Unknown (Medium; R2-ENGINE-1685, amended by R2-ENGINE-1725). Check 2 is an inclusive rectangle test on a unit's x and y, and no installed map uses it (R2-ENGINE-1730, amending R2-ENGINE-1450 and R2-ENGINE-1685). Action 36's body calls GetVar/SetVar on 752+p0 with the arms of R2-ENGINE-046 (partially retracted, amended grade; High for the instructions, Medium for delegated effects; R2-ENGINE-1313). The read action wrappers expose operand widths and delegated calls only; they add no objective-state claim (R2-ENGINE-1314). Action 6's selector arms give group orders and programme values; the method bodies read write no objective slot (R2-ENGINE-1726, amending R2-ENGINE-1314). Actions 4 and 5 write the win counter and the failure reason that the result tick turns into victory or defeat (R2-ENGINE-1729, amending R2-ENGINE-1313). Checks 23 and 24 read scenario GetVar(p0) or GetVar(752+p0) with Medium helper results (R2-ENGINE-1315). The map-slot actions and check 19 have no local index guard, which proves no safe slot range (Medium; R2-ENGINE-1319).

Bodies of the numbers no installed map uses (except action 37, Unknown), the order of one script tick and the bodies of checks 1, 5, 8 and 20 are in R2-ENGINE-1450 (amended), R2-ENGINE-1451 (amended) and R2-ENGINE-1452 (amended), extended by R2-ENGINE-1696 (group list membership by unit state; check 20 counts Buildings rather than units), R2-ENGINE-1697 (check loop skips a check whose copied IR+0x58 byte is nonzero; that the 8000..9999 mark reaches that byte is Medium; Session init passes Session+0xd724 to a fill routine with value 0, EN High, RU Medium), R2-ENGINE-1699 (action 11 transfers out of U+0x7c into V+0x7c), R2-ENGINE-1700 (action 27 cell move and Guard setter), R2-ENGINE-1701 (amended; action 31 Outpost respawn countdown +0xb4), R2-ENGINE-1820 (p1 goes into +0xb4 of every Outpost whose group number equals p0, for every owner and with no loop exit; the filter passes only the Outpost in the classes with a record, EN Shop and Inn slot 14 unread, Medium) and R2-ENGINE-1821 (p1 counts container passes without the respawn scale, Medium).

The final effects of the other read actions narrow the wrapper boundaries of R2-ENGINE-1314 (amended). Action 21 casts spell low8(p4) once from cell (p0, p1) at cell (p2, p3) with power word p5, or 99 when p5 is 0, through a caster Unit that the world phase deletes when its recovery ends (Medium; R2-ENGINE-1740, R2-ENGINE-1741). Action 24 casts spell low8(p2) once from cell (p0, p1) at unit U with power word p3 (R2-ENGINE-1742). That the spell power equals the word up to 255 is Medium. Both roots ship five action 21 nodes in the scenario maps, four of them in triggers of maps 60, 71 and 95, and three action 24 nodes in map 96; four of those five triggers fire once (R2-ASSET-379). Actions 16 and 32 take a unit off the map and out of the unit registry (R2-ENGINE-1743); actions 17 and 33 put it back at the cell its stored position gives through unread getters (Medium) or within 3 cells, and action 18 puts V within 3 cells of U's cell after taking U off (R2-ENGINE-1744). Actions 19 and 22 give a unit to player P in a new group of its own (R2-ENGINE-1745). Action 23 adds p0 to player P's +0x3c, named gold (Medium) (R2-ENGINE-1746). Actions 12, 13 and 38 build or destroy an item in a bag (R2-ENGINE-1747). Action 20 drops a unit's bag as a sack (Medium); action 28 moves U's bag into V's unless V's count is 1024 or more (Medium, unread count helper), when U's items stay in its old bag, which nothing owns (Medium) (R2-ENGINE-1748). Actions 29, 30 and 34 set an area effect's remaining time, an effect's duration, or a unit's health, defence or absorption (Medium; R2-ENGINE-1749).

Action 25 writes one cell event on cell (low8 p2, low8 p3): event byte low8 p0, power low8 p1, and source and target pairs that are (p2, p3) twice when p4 is 0, else (p4, p5) and (p6, p7); it replaces an earlier event of that cell and creates the cell's record when absent, and the write is refused when bit 0 of the cell's byte at map +0x20000 is set (R2-ENGINE-1775, R2-ENGINE-1776, amending R2-ENGINE-1314 and R2-ENGINE-1730). With event 23 the cell moves units: a unit whose step ends at its centre is passed to the cell move, which puts it at the centre of the target cell unless the move test refuses it (R2-ENGINE-1778; Medium for units outside the three step callers; nothing observed in the original); the power byte and the source pair are unread for event 23 (Medium; R2-ENGINE-1779). No store to a written event was found in the EN range of R2-ENGINE-1777 (Medium; whole-entry stores and RU bodies other than the empty test not searched). Mission 53 writes such an event on cell (15, 121) with target (13, 22) from trigger 25, once check 38 on unit 89 and that cell is at most 4 (Medium; check helper unread; R2-ASSET-386); both roots ship nine action 25 nodes, all with event 23, in maps 53 and 93 to 96 (R2-ASSET-387).

The point apply routes spell ids 1, 2, 3, 5, 7, 9, 10, 11 and 16 through a damage block, 15 ids take an effect arm and then the tail (the delete branches of ids 12 and 18 return without it) and ids 22 to 26 act directly, without the tail (R2-ENGINE-2004, R2-ENGINE-2005; RU; the tail's callees are read in R2-ENGINE-2010 and R2-ENGINE-2011, the cast timing is R2-ENGINE-1262, the arms' callees unread). The RU stores of the range byte +0x12c in the unit classes are the default 1, a copy, equip, unequip and one type-specific 5 (R2-ENGINE-2007, Medium). A census of RU `mov` stores with displacement 0x78 finds two byte stores through the command pointer at `L2.09176` and `L2.09177`; their routine is unread and the writer of the command byte is Unknown (R2-ENGINE-2008, R2-ENGINE-1142, Medium). The indexed dword store at `L2.09178` is the +0x78+0x14i slot copy of the type-4 pass into a Shop object, made at map load (R2-ENGINE-2009, R2-ENGINE-512, R2-ENGINE-033, Medium). All 114 Units rows with MP regeneration 0 have manaMax 0 (R2-ENGINE-2006, Medium; a hero's divisor is unread), so the mana division of R2-ENGINE-1566 is not reached for a Units-row unit.

The ROM2 computer-unit gaps read after these wrappers (area aim, hit orders, guard clocks, scores, group targets, flight, withdraw) are R2-ENGINE-1490 to R2-ENGINE-1499 and R2-ENGINE-1941. The script tick destroys the list of hit records; no reader of a record was found (Medium) (R2-ENGINE-1451, R2-ENGINE-1262, R2-ENGINE-1491, R2-ENGINE-1492), and Guard A reads no hit field (R2-ENGINE-1494). A Delivery 2 cast adds its effect object to the effect list max(1, floor(distance / Effect Speed)) steps after the apply of R2-ENGINE-1262 (Medium cadence; the effect object's own step is Unknown) (R2-ENGINE-1567, R2-ENGINE-1568, R2-ENGINE-1569); within one step the executor runs before the substate arm, so a held attack in range hits every c + r + 2 steps (Medium; R2-ENGINE-1763); and a map building caster's cast builds a Unit that casts from state 13 (R2-ENGINE-1561, amended) once and is then deleted (R2-ENGINE-1740). That caster lists units within its record radius (R2-ENGINE-1560, Chebyshev (Medium)) and starts a cast once per 16 session ticks (R2-ENGINE-1562); the Delivery 2 spell rows are in R2-ASSET-333, which also holds the Units MP regeneration that sets a mage's mana rate when the reader stores it; 114 of 180 EN rows hold 0 and the effect of a 0 is Unknown (R2-ENGINE-1566). The book getter returns 0 for an id at or beyond the stored count or for an empty slot (R2-ENGINE-2000, High RU, EN unread). A unit of the three unit classes whose size byte is above 1 (Units tokenSize 2 or 3) takes the rebuilt cell object in the target apply (R2-ENGINE-2002, Medium for the set of targets). The RU point apply holds no direct operand of the wind-up, recovery or completion bytes over its 2,024 decoded instructions (R2-ENGINE-2001, Medium), and the support choice's helpers are read in RU (R2-ENGINE-2003; L2.01588 is the Chebyshev distance to the nearest body cell, R2-ENGINE-1139).
Guard B reads the hit stamps in session ticks and blocks of 16 ticks (the tick's this is that global at each direct call, High RU, Medium EN; R2-ENGINE-1493, R2-ENGINE-1940), and of the effect words the two scorer bodies read only bit 0x40000 of +0x144, a candidate-score input (an effect that changes the Mind word, the range or the virtual kind is not excluded, Medium; R2-ENGINE-1496).

From the Shield arm of the support choice to the end of the recovery draw, a Shield cast at the caster draws once on the read path in RU, the recovery draw of the step that calls the apply (R2-ENGINE-1577, R2-ENGINE-1578, Medium; callers, list helpers, callees and virtual calls unread; the EN twins of `L2.00031`, `L2.02072`, `L2.08110` and `L2.02074` are unread). A Poison Cloud Effect applied again to a unit that carries it ends with remaining duration 128, the maximum of the standing value and 128, never a sum (R2-ENGINE-1575, R2-ENGINE-1576, Medium; RU).

## Threshold setup moment

In RU the Human threshold setter has one direct call site, in the template loader tail; a Unit takes nothing from it (R2-ENGINE-1606, amended by R2-ENGINE-1795: a Human built by `L2.00130` does not reach that loader and starts at 0, Medium; other writers of the command fields stay Unknown, R2-ENGINE-1001).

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

The matrix holds 70 by 70 bytes. Registration gives a number from 1 to 31 when its search finds one. The join (read in EN `allods2.exe` and RU `a2server.exe`) stores presence at M[0][n] and the +0x2c byte at M[n][0] with n the Player's word +4; a Player left at 0 (+0x2c nonzero and no free number) is not excluded (Medium). The join loops columns 1..69 and does not compare the new Player's number with 70 or 32 (R2-ENGINE-1794, R2-ENGINE-2073).

For a Human built by `L2.00130`, a hire or a map Human, no direct call reaches the loader or the threshold setter: the Unit constructor's default name has length 0 and the setter would read the Unit slot +0x30; command +0x40, +0x44 and +0x4c are 0 after creation, with a book or a bow (R2-ENGINE-1795, amending R2-ENGINE-1606, R2-ENGINE-506, R2-ENGINE-1001, R2-ENGINE-1002 and R2-ENGINE-777; Medium).

## Speed and resistance bounds

In RU, in the bodies read, the Human speed word +0x8c has a floor of 6 only when load reaches capacity and no upper
bound, and an effect modifier may leave it negative; when the step takes that word it clamps it to 1..63 (Medium).
The recompute clamps each resistance word after the fold to 0..min(Spirit/2 + 70, 100); the damage resolver bounds
no resistance word and raises its result to 0 (R2-ENGINE-1830).

## Cell planes in the route search

The route search (RU `L2.05174`, EN `L2.05175`) floods its word grid at +0x30000 + 2 × key from the unit's cell. With flag 1 (walk and approach) it tests plane +0x10000, with flag 0 (repath) plane +0x20000, and it skips a neighbour whose plane byte AND the unit's mask byte is nonzero; for unit kind 1 a step costs the terrain byte straight and one and a half times it diagonal, for other kinds 2 and 3 (R2-ENGINE-1804; the flag roles are Medium, R2-ENGINE-871). In the size-1 arm the loop tests the goal word, the frontier and the half-pass limit once per pair of one list-A and one list-B half-pass (R2-ENGINE-1876). The grid helpers are read: `L2.05185`(x, y) and `L2.05180`(key) address the same grid word for one `this`, `L2.05230` the terrain byte and `L2.02402` returns unit virtual +0x20 (R2-ENGINE-1804, amending R2-ENGINE-871, R2-ENGINE-878 and R2-ENGINE-879). With the plane values the terrain build stores (R2-ENGINE-1340), for flag 1 and a unit of size 1, value 1 closes kind 1, value 5 kinds 1 and 2, and the border ring's 0x1f all three kinds; in the route-search workers and helpers read, a terrain byte of 255 enters only kind 1's step sum and no test closes a cell on it (R2-ENGINE-1805, Medium; the outcome in play is Unknown). For a larger unit the footprint loop is RU `L2.08532` (EN `L2.08533`), which calls the AND of two bytes RU `L2.03520` (EN `L2.02720`) (R2-ENGINE-1804, narrowing the footprint tester naming of R2-ENGINE-1667). The EN location routine `L2.07308` keeps `(y << 8) + x`, which has the form of the plane key (R2-ENGINE-1802; EN body read, Medium that the word is the plane key, RU body unread).

The RU reads of the route search loop, the group target scan, the defender list, the hostile filter and the Teleport admission, and the older cards they amend, are cited here: R2-ENGINE-1418, R2-ENGINE-1440, R2-ENGINE-1804, R2-ENGINE-1880.

The flee Teleport admission tests book and mana only (R2-ENGINE-1880).

In EN, Drain Life with a computed v of 0 or below skips the hit hook and the killer store (R2-ENGINE-1892, High EN arm, Medium RU and callers); in EN, action 6 selectors 1 and 18 store order 0xb at the member's cell and a circle record whose radius is raised to p1 when p1 is nonzero (selector 1 else session byte +0xa8b8, selector 18 else 0x14), and no member flag in the bodies read (R2-ENGINE-1893, High EN, Medium RU and unread helpers).

The group programme byte stores are 17 byte sites per image with no immediate from 6 to 16 (High as a count, Medium as a complete cover; copies and loads of a group record are not covered; R2-ENGINE-1894); no body with the shape of a Druid patrol stage was found among the stores, the dispatch and six order handlers read (Medium; R2-ENGINE-1895); EN L2.08843 and L2.08844 are the only coordinate walkers the order dispatcher reaches, and EN L2.08845, with thresholds on x and a destination, has no reference in either image (High for the bodies, Medium for meaning, reachability Unknown; R2-ENGINE-1896); the position getter census is Medium and covers direct calls only (R2-ENGINE-1897); in EN a Darkness caster can be a hook target when it is the occupant picked (Medium; R2-ENGINE-1898).

Order machine readings that cite claims of this page: R2-ENGINE-1923, R2-ENGINE-1926. They give the stores of the unit-order selector arms and prepared handlers, the callers of the order setters, one script case that sets order 0xb, and the L key order body; each holds at the grade the claim names.

Further order machine readings citing claims of this page: R2-ENGINE-1924, R2-ENGINE-1927.

Order machine reading citing claims of this page: R2-ENGINE-1929 gives the RU Defend step cell consumers (prepared 1 and its handler).

Order machine reading citing claims of this page: R2-ENGINE-1931 gives the RU walk start L2.02867 called by the prepared 1 handler.

Order machine readings that amend or reproduce claims of this page: R2-ENGINE-1896. They read the setter callers, the script table cells, the walk start and the L key order, and narrow the amended claims at the grades their Amended lines name.

Also read in this machine: the list of hit records is touched at nine sites per root, the RU record destructor is empty and no reader was found (Medium; R2-ENGINE-1942); the only immediate stores of 0x10 to dword +0x54 in the decoded code are two per root, in the per-tick step and in death finish (High RU for the two bodies, Medium EN; 29 RU register stores and the copy method are unread, so how a unit enters state 0x10 is Medium; R2-ENGINE-1943); in nine of ten RU/EN function pairs of the target ranking, hostile filter and Teleport admission the first 60 to 512 instructions are equal after normalisation, no window reaches a function end, and equal behaviour of the whole bodies is not shown (Medium; R2-ENGINE-1944).

A walk whose substitute is the unit's own cell ends with an empty route list (Medium; the push's count increment is unread; Russian edition only): the route builders push the end cell and pop the head, and the Russian-edition walk then stores the movement destination word as its own cell and sets the two movement flags +0x98 and +0x90 in the same call (R2-ENGINE-1960, R2-ENGINE-1961, R2-ENGINE-1962; this closes the open clause of R2-ENGINE-871 and R2-ENGINE-879).

The Russian-edition stand-in choosers are read to their returns: the substitute search around an unreachable goal probes square rings from 1 up to one below the limit and takes the strictly lowest grid word, returning 0 when every probed word is 0xffff (R2-ENGINE-1963), and the target stand-in takes the same rule over up to eight expanding rectangle rings around the target and returns 256 times the row plus the column or 0 (Medium for the rectangle bounds and the side order: four jump tables are unread; R2-ENGINE-1964).

Also read in this machine for the RU group machine that the group scripts reach: the group pass walks its list from the head by link order (R2-ENGINE-1980) and is gated by session field +4 with the count-12 branch (R2-ENGINE-1981); actor state routine L2.00028 is slot +0x18 of at least two class tables that the world phase calls after the group pass (R2-ENGINE-1982). Members are taken from the head node along the node links (R2-ENGINE-1984); programme 2 is read in R2-ENGINE-1985. Programme 4 takes its branches in the order of R2-ENGINE-1986 with the helper bodies of R2-ENGINE-1987 and R2-ENGINE-1995, and the per-unit loop L2.01724 has no reference (R2-ENGINE-1988). The RU append of a hit record and its element destructors read no record field in their windows (R2-ENGINE-1990), and assignment L2.02424 posts the kind 4 record (R2-ENGINE-1992).

The Russian-edition repath keeps a local byte that records the goal it aimed at (1 the static route's destination word, block +0x76; 2 the head word, the next cell of the static route; 3 the (dword +0x58594 + 1)th word from the list head, the fourth at the shipped value 3; Medium for the position of the third), and only the first case with an empty local list stores +0x98 = 1 (R2-ENGINE-1965). In the Russian edition the step start and the mid-step routine store in a fixed order (R2-ENGINE-1966); the test that both fine position bytes equal 0x80 is High, and that a step ends by it on every step is Medium (the advance's last store is unread; R2-ENGINE-1967); a zero-vector step is then read as standing after its first advance (Medium; this amends R2-ENGINE-1760 and R2-ENGINE-1470). In the Russian edition the cell test reads plane one for a nonzero flag and plane two for flag 0 over the unit's square and ANDs each byte with block byte +5 (R2-ENGINE-1968, which closes the unread RU body of R2-ENGINE-1762); the next cell is the list head word only when it is one cell away (R2-ENGINE-1969). An occupied goal cell is answered at Medium (R2-ENGINE-1970).

Retreat Mode and admission reads (Russian edition for the admission owners). The Retreat Mode value is sent by the sender EN `L2.03116` and RU `L2.09265` in a message of type 0x46 with sub-id 1; the Game Options handler EN `L2.09266` passes the value of control 9 mod 3, and control 9 as the Retreat Mode radio is inferred (R2-ENGINE-2021, R2-ENGINE-2022); the RU handler `L2.09274` sends control 9 through `L2.09265` and control 7 through `L2.09275` (R2-ENGINE-2027). The receiver arm is entered at RU `L2.09272` and EN `L2.09273` through the second jump table of the message handler, and the byte table maps type 0x46 to it in both roots; that byte +4 is below 1 at receipt is Medium (R2-ENGINE-2023, R2-ENGINE-2026). A push on the route list node allocator RU `L2.06588` raises the list count by 1 (R2-ENGINE-2024). The admission owners RU `L2.01527` (read to `L2.09318`) and `L2.01512` (whole) are read: for the router, the tests between its entry and its table jump are the zero byte, the admission result and a range test of the id; its arm for id 0x17 returns 0 without a cast; the whole planner `L2.01512` names nine admission ids, none 0x17 (R2-ENGINE-2025, R2-ENGINE-2028, R2-ENGINE-2029).

Heal decision paths of the RU image, their mana comparisons and the fields they read are stated in R2-ENGINE-2040, R2-ENGINE-2041, R2-ENGINE-2042 and R2-ENGINE-2043.
The writers of the selected-spell byte are counted in R2-ENGINE-2008.
The multiplayer record layer is read in R2-SESSION-530, R2-SESSION-533 and R2-SESSION-534; whether the messages of this page pass through it is not read.
