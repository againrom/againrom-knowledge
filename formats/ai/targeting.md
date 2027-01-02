# Target acquisition and sight

[Reference](format.md)

## Group members and nonadjacent damage

Engagement can use weapon reach, a class spell or a weapon spell when those
inputs exist. Point and area payloads and attached poison can damage after the
source separates; their admission, delivery and damage predicates are separate.
The identified paths are a bounded inventory: computed writes, other-width
stores and indirect callbacks remain unclassified. — AI-745

Both shipped mission-20 maps place ten `A_Brigand1` and one
`F_BrigandLeader1` in owner-3 group 5. Their initial weapons give reach 4
(Short Bow) and 1 (Two Handed Axe). Both definitions have no mana, known spells
or weapon `castSpell` property. Bow damage is therefore available without
adjacency; no initial spell path is supplied by those definitions. Later
equipment, script, save and external-effect changes are outside this statement.
— AI-744

## Target-selection sequence

1. **Population — sight.** Clear `world+0x82ef0` (`0x10000` bytes, one per cell). Stamp the
   deciding actor's line of sight into it (below). If the actor is AI-owned and remembers being
   attacked, mark that cell too — for 20 ticks. Then walk the global on-map actor list and keep
   every actor standing on a marked cell.
2. **Relation.** Drop every candidate `c` for which `matrix[me.Player+0x04][c.Player+0x04] & 1`
   is 0. Drop an invisible candidate (`c+0x144 & 0x8000`) unless some member of the decider's
   group is within that member's own `order+0x71` of it.
3. **The dead.** Move survivors with `health < 1` to a second list. If nothing living is left
   and that list is not empty, move it back: a unit with only corpses in view targets a corpse.
4. **Selection.** Minimise the footprint-aware edge distance `d` (1 = touching), with `d + 1`
   for a flying candidate when the decider does not fly; break ties on the 16-way turn cost from
   the mover's current facing. Seed the best distance at `reach + 1`, and **discard the winner
   if its distance exceeds `actor+0x12c`**. On a full tie — identical distance and identical turn
   cost — the **later**-scanned candidate replaces the earlier one, the opposite convention from
   the group-level scorer's own first-wins tie rule (`AI-340`).
   Scan and compare draw no random number. Only an AI mage left without a target, on guard or
   patrol too, can draw one or two, to pick a unit and a Defensive spell (`UNIT-476`, Medium).
5. **Outcome.** A winner sets `order+8 = 6`, `order+0xc = target`, `order+0x14 = reach`. No
   winner: a human participant's unit tries to heal; an AI-owned unit goes to the guard state,
   which walks it back to its post whenever it is farther from the post than `actor+0xa5`.
   The values left at `order+8` are 6 with a winner; with none, `0xb` for an AI-owned unit (a
   mage then 8 when its cast arm finds a target) and 0 or 8 from the heal arm for a human
   participant's unit (`AI-715`). The mage's cast arm targets itself when damaged, else the first
   kept unit below maximum health within Heal's range, else one drawn unit of its own Player for a
   buff (`AI-785`, `AI-786`); the heal arm targets the first listed damaged unit (`AI-789`). Callers,
   the null-target search and the per-spell routes: `AI-784`, `AI-787`, `AI-788`. No count of units on a spell's cells enters the choice (`AI-796`, Medium; each of the five `R0020` calls in the six chain windows centres on the actor's own cell, `AI-862`; the engage routine `R0009` and the heal routine `R0113` that use those gathers store `ord+8` = 5 with the victim and `ord+0x60` = 1 and, in their own instructions, no route field; Medium for the composition, `AI-886`); the session-list cast routine that picks a unit on a cell is `AI-797` (the list entries are not decoded; that it is not a computer unit's cast is Medium).

**Sight decides the population and reach decides the pick.** An engine that acquires on sight
alone starts fights the game does not; one that scans only within reach acquires through walls,
and acquires things it cannot see. Neither radius is a substitute for the other.

### Prismatic Spray is a distinct consumer of the group population (`AI-SPRAY-266`, `AI-SPRAY-267`)

`R0109` is the fifth direct caller of the group builder. It consumes shared list A head to
tail and then list B head to tail; it does not run a radius search. The ordinary secondary gates are
therefore the builder's group-wide visibility, first-member diplomacy and See-invisible rule, then
its living/corpse split. The primary spell target is separate: the selector alarms it and performs
the hostility flip before the builder call, appends it first, and skips an equal secondary later.
It can therefore survive conditions that would remove it as a secondary. The selector has one rel32
caller, Prismatic Spray's `R0269` (census of rel32 transfers in `.text` and aligned dwords; immediates and computed calls not searched; `MAGIC-474`). Entry 101 of the pointer array is the return address (AI-871).

Prismatic rank differs from ordinary acquisition. List A uses
`((edgeDistance<<8)+turnCost)&0xffff`; list B uses
`((((edgeDistance<<8)+turnCost)&0xffff)<<8)`. Repeated strict-minimum scans preserve source order on
equal stored scores. Selection first requires a score below 65530 and append later requires the
saved threshold below 65000. A B score below that bound needs an edge distance that is a multiple of 256; with
footprint sizes of at least 1 the distance is at most 255, so no B corpse is selected
beside living A (`AI-863`, Medium: the footprint getter is unread). If there are no living entries, the
builder has already moved B back into A and the only-corpses population uses the A formula. The
spell's capped byte limits the final output list after ranking; it is neither actor reach nor order
`+0x14`, and the primary consumes one position on the ranked path. When the builder returns empty A, the selector instead
appends the primary and returns before reading the cap. Its stack pointer region holds 100 entries
and its winner/threshold regions ten; neither population overflow nor a custom cap above ten is
checked. Candidate scores are scratch at `+0xd74` of the object at `[L00004]`, allocated with 0xc320 bytes, so at most 11627 dwords; the capacity itself is Unknown (`AI-871`). From 101 candidates on the cast hits nobody (AI-871). Candidate 101 is stored over the return address, so the cast applies nothing.

### The sight stamp, complete (`AI-GROUPSEE-068`, `AI-LOS-087`…`AI-LOS-091`, `AI-SIGHT-092`…`AI-SIGHT-094`; the writer count of `AI-SIGHT-092` is partially retracted)

The sight object is embedded at `world+0x58ee8`. Its init runs in each of the four world
constructors, **before the map is loaded**, and builds three tables that depend on
`k = [Scanning] ScanShift` of `World\Data\map.reg` (ships **7**) and on nothing else — no terrain,
no actor, no tick. Two of them serve the stamp: `step`, `+0x22000`, and `cost`, `+0x28000`, both
`u16`/`i16` over a 41×41 window inside a 64×64 grid, addressed as `base + (a<<7) + 2b` with `a`
the column offset and `b` the row offset, both `0..40` around a centre of `(20,20)`.

```
step[a][b]  = the cell one Bresenham step toward the centre, as (i8 dx, i8 dy) in {-1,0,+1}
              zone by slope:  j <  i>>1 -> column step | j > 2i -> row step | else diagonal
              the builder's four quadrant mirrors collide on the j==0 axis, so it repairs
              cells (+1,0) and (-1,0) with four literal stores at the end
cost[a][b]  = ftol( (1<<k) * sqrt(i*i + j*j) / max(i,j) )   -- the mean length of one step
              along that ray, in 1/(1<<k) cell.  k=7: 128 on the axes, 181 on the diagonals

stamp(actor at cell C, scanRange = actor+0xa5):
  acc[*][*] = 0 ; acc[20][20] = (1 << (k-1)) + (scanRange << k)      -- a budget in 1/128 cell
  vis[C] = 1 ; alt = (i8) height[C]                                  -- height = world+0x9451c
  for r = 1 .. 19:                            -- Chebyshev rings; ring 20 is unreachable
     allBlocked = true
     for each of the ring's four edges, 2r+1 cells each, in edge order:
        skip the cell unless 8 <= absCol <= W-9 and 8 <= absRow <= H-9   (world+0x58ee0..3)
        p = step[a][b]
        v = acc[a+p.dx][b+p.dy] - cost[a][b] - (i8) height[cell] + alt
        acc[a][b] = v                         -- stored EVEN when it blocks
        if v <= 0: continue                   -- blocked: NOT pruned, the ray is not cut
        vis[cell] = 1 ; allBlocked = false
     if allBlocked: stop
```

Second-game cross-reference, not evidence for this page: the second game's clamp (R2-ENGINE-2092 EN, R2-ENGINE-2093 RU; High for the bodies) uses limits written the same way as above, and EN map-load positioning ignores its return at both calls (R2-ENGINE-2094, EN, High that the return is ignored, Medium for the outcome); a returning member of a wiped type-10 group whose positioning returns 0 is not placed on the grid (R2-ENGINE-3552, Medium, composed); the same positioning places a hero leaving a Shop or an Inn on a hosted map (R2-ENGINE-2636, EN, Medium for the start cell). On the EN type-4 Building path the bodies read do not compare the cell with the band (R2-ENGINE-2096, EN, High for the bodies read, Medium for the outcome). In the EN client that path registers the building on every cell of an a by b rectangle, a and b the low bytes of the element's two extra dwords (R2-ENGINE-2137, EN, High for the bodies, Medium for the outcome); the RU server reads the same two dwords and passes their low bytes to its building init (R2-ENGINE-2136, RU server, init only; its cell registration is unread). In the second game (ROM2, EN `allods2.exe`), a kind-0x21 building placed over a cell another building holds keeps only the cells registered before that cell, and the init does not test the result (R2-ENGINE-2287, High for the bodies, Medium for the outcome); a kind-0x21 rectangle is drawn in nine pieces (R2-ENGINE-2291, EN, Medium). The map's text fields are read at fixed widths without recoding (R2-ENGINE-2288: widths High at the claims it names, readers and the zero-terminated reading Medium); the player builder copies the name raw, RU maps a byte above 0x7f onto the glyph range of a code page 866 letter, EN onto glyph b - 0x20 (R2-ENGINE-3535; the 866 reading is Medium; glyph shapes Unknown), and no installed map holds a byte above 0x7f in those fields (R2-ASSET-471, High). The a by b rectangle runs along +x and +y from the record's cell (x >> 8, y >> 8), and of the map element readers in EN and RU `allods2.exe` only the type-4 pass and the client map build read the element words; the RU server's pass reads them too (R2-ENGINE-2658, R2-ENGINE-2136, High / Medium); only kind 0x21 has nonzero ones. The drop list party placement reads is filled by the action-65538 compiler (R2-ENGINE-2650, High on the victory path, Medium for other writers), and map dword 0x84 is read as above 1 or not by the readers found (R2-ENGINE-2651, High / Medium). None of this describes the first game. RU positioning L18544 ignores the clamp's return at both calls (R2-ENGINE-2095, RU, High that the return is ignored, Medium for the outcome). The EN ground sack stage passes its position to L18545 without a comparison; new registration rejects plane two bit 0 set on the initial border (R2-ENGINE-2097, EN, High). The second game's refresh in EN and RU `allods2.exe` is the only routine besides the constructor, classifier and terrain build that touches the terrain-byte table (the server's refresh is not read), and the byte it writes into a refreshed building cell is the CostCracked value (R2-ENGINE-2151, EN and RU `allods2.exe` and RU `a2server.exe` census, High for the census, Medium that no other reader exists); the RU server's terrain build and classifier equal the EN ones instruction for instruction under an address mask (R2-ENGINE-2152, RU server, High for the masked equality). In the second game, the loader's type-4 branches (EN, RU) send the Shop, Inn and Pointer kinds to their own object types and every other kind to the plain Building path (R2-ENGINE-2156, Medium that no other kind reader exists). The second game's group programme 17 redraws its 20-cell step with no retry count, and with no step inside the band 8..W-9, 8..H-9 its loop has no exit (R2-ENGINE-2877, EN, High / Medium). In the second game's EN program, a kind-2 mover (mask 0x44) closes plane value 5 and building cells with the `+0x64` bit in both route planes, plane two resting on a copy (Medium), and a LOAD takes scenery cells from the scenario map and building cells from the saved bytes (R2-ENGINE-4390, High / Medium). The terrain step-cost bytes of EN and RU `allods2.exe` come from data/map.reg through ten getter reads with compiled per-key defaults, and no map field carries a cost in the readers found (Medium); `a2server.exe` is unread and tile groups 13..15 are Unknown (R2-ENGINE-4393, High / Medium / Unknown). The EN client's update `L21763`, besides the 32-tick refresh, calls slot `+0x44` each tick on its idle path (`+0xa8` 0, `+0x184` below 5), below 3 through the wrapper, stamping a unit centred on a cell not yet stamped (R2-ENGINE-4396, High / Medium / Unknown; amended). The update, EN `L21763` and RU `L21764`, calls slot `+0x44` on the idle path and at the stepping tail (EN `L21765`, RU `L21766`); no direct jump leaves the path, and that the nested switch's targets reach the tail is Medium (R2-ENGINE-4398, High / Medium / Unknown). The movement-mask setter, EN `L21767` and RU `L21768`, has 2 rel32 calls in EN and 3 in RU in a byte scan of every executable section, no jump and no dword; only RU calls it in the unit copy `L21769`, and RU `L21770` is undecoded (R2-ENGINE-4401, High / Medium / Unknown). In the second game's EN `allods2.exe`, a census of the executable sections finds six loads of the dword at `+0x144` followed by an `and` with 0x1000 in five routines; three list filters keep an invisible unit by a distance test against the group's byte `+0x71`, the support lists also keep one of relation 2, and the caster pick drops one of the other side with no distance (R2-ENGINE-4416, High / Medium; the byte's writers are not censused). In RU `allods2.exe` the blow resolver skips the hit hook at `L21771` when Session `+0x74` is set, the attacker's owner `+0x2c` is nonzero and the victim's is zero; EN has no such test (R2-ENGINE-4426, High for the RU block, Medium for the meaning of `+0x74` and `+0x2c`). In the second game's EN program, no bit-0x1000 test of that census lies in the attack-order handler, group setup, setter, selector, planner or strike check read, and a member whose score for the target is 0xffffff is stood down; the client side and `a2server.exe` are unread (R2-ENGINE-4417, Medium). The EN group sight `L21772` builds one list for the whole group from every member's marked cells and computer members' remembered attacker cells, moves the `+0xa88` units in when the list is empty, and tests relation against the first member (R2-ENGINE-4421, High / Medium). The EN re-pick after a failed route calls neither `L21773` nor `L21774` in its body or in the hostile filter, and its callees `L21775`, `L21776`, `L21777` and `L21778` are unread (R2-ENGINE-4423, High / Medium).

In the second game LOAD overwrites route planes one and two only at the cells of the saved key list; the route mask follows the movement kind and not the size, and larger units test the whole square (R2-ENGINE-5133, High / Medium). This does not describe the first game.

Second-game cross-reference, not evidence for this page: when the second game refuses to register a dead unit's new sack, the EN death path tries no other cell in the bodies read (R2-ENGINE-2910, EN, High for the bodies read); a unit's owned gold reaches neither the unit nor that sack in the readers found (R2-ENGINE-2912, Medium), and a cell record holds one ground unit, one movement-kind-3 unit and one building (R2-ENGINE-2921). In the bodies read, the EN death and script action-20 drop tries only the dead unit's own cell (R2-ENGINE-2979, composition, High for the path, Medium for which cells refuse), and an EN hand drop goes to one cell, the cell its message names when that cell lies within 2 cells of the unit on each axis, else the unit's own cell, with no search (R2-ENGINE-2981, High for the arm instructions, Medium for the outcome on a refusing cell; the client that sends it is unread); the EN hand gold drop compares the purse signed, so at a purse of -100 that drop is refused (R2-ENGINE-3573, EN, High for the compare; the purse readers listed are the ones found, others are known or unread), and the EN shop client refuses a buy whose price takes that purse below zero without sending it (R2-ENGINE-3574, EN, High for the compare, Medium that the client page holds the purse). A refused sack destroys the sack and its bag and adds no gold (R2-ENGINE-2910, amended); in RU and EN that gold is added nowhere else (R2-ENGINE-3043, High for the routines read, Medium for RU and for the gold callers); the RU death drop anchors the sack at the dying unit's own position, with no Player list walked (R2-ENGINE-3049, RU, High for the bodies read; the flag's effect is unread beyond the EN sack add's own use of it); an EN bag added to a sack listing 1024 or more entries is refused whole while its gold is still added (R2-ENGINE-3041, High for the compare, Medium for the outcome); and an RU Summon with the session flag at `+0x74` set takes no cell of rows 8..11, so for a caster on row 8 no creature stands on the grid (R2-ENGINE-3048, Medium for the composition). An EN dying hero's bag holds, in order, the carried items, item `+0x78` and item `+0x74` (with row parameter 15) when present, Human slots 1 to 12 and the rolled item when the roll applies, and that bag is refused whole by a sack of 1024 or more entries (R2-ENGINE-4104, EN, High for the body `L21585`, Medium for the order, which is the RU order carried by masked equality). The hand gold drop anchors on the head unit of the owner's list `[Player+0x24]+4` and tests no state `+0x54` or flag byte `+0x4c`; with an empty list nothing is dropped and the purse is not lowered (R2-ENGINE-4290, EN, High / Medium; amends R2-ENGINE-2981). The purse add at `L21761` and the sale credit at `L21762` are 32-bit adds with no compare, so the purse wraps and a script that takes more gold than the player holds leaves it negative (R2-ENGINE-4294, R2-ENGINE-4298, High). Script action 2 sends its message to every element of the list at `+0x18b8` (R2-ENGINE-4295, High / Medium).

Second-game cross-reference, not evidence for this page: in the second game's EN program, with Session +0x74 nonzero (Medium: multiplayer), the pass L21779 removes objects whose +0x44 is 0 while the list count is above trunc(W/2), W the type-0 limit, and adds one random sack with up to three items when L21780(0x14) is 0 and the count is below that limit (R2-ENGINE-4446, EN, High for the branches and constants, Medium for the multiplayer reading, the list and the call census; the cadence is Unknown). In the second game's RU server the matching pass divides its cull limit by 8 when [0x6d1648] is nonzero, and with game type 0 (cooperative: Medium) spawns through L21781, while other types reach L21261 past a compare that is unread (R2-ENGINE-4447, RU, High for the branches read, Medium for the helper bodies, Unknown for the unread compare and path).

Second-game cross-reference, not evidence for this page: in the second game's EN program, positioning L21259 has 12 direct call sites (one census), two of them in party placement L21260, which walks the owner list a hire joins; a hire that joins that list is placed by it when the join flag is set (Medium for a campaign hire; the campaign join flag and the routine of L21261 are unread) (R2-ENGINE-3706); the EN creator L21262 is called with 2 at both campaign starts, 0 at host start and restart and app +0x5d8 at L21263, while init's store of Session +0x74 = (mode < 2) and the map build's (dword 0x84 > 1) are older claims' (Medium) and the callers of L21264 are unread (R2-ENGINE-3708); positioning L21259 tests each candidate cell first for a row of 12 or more, skipping a lower row only while Session +0x74 is set, and then for a free footprint on plane flag 0 and then flag 1 (R2-ENGINE-4041, EN, High for the compares and jumps, Medium for the planes); the EN owner lookup L21586 returns the first owner whose name string +0x18 equals the key by strcmp, else 0, and on a hosted map Session +0x74 ends 0 for dword 0x84 of 1 and 1 for 2 (R2-ENGINE-4044, EN, High for the body, Medium for the host composition). In the EN program a one-map start places the joining hero party's squad on the drop-point list or a random cell, and a player with no hero-party squad receives none (R2-ENGINE-4156, Medium; R2-ENGINE-2289, Medium).

Second-game cross-reference, not evidence for this page: in the EN second game on a hosted map, when a Shop leave cannot place the hero at radius 0 and then 3, the placement logs a text sent only in app mode 3 and returns 0, and the leave ignores the return (R2-ENGINE-3733, EN, High for the failure tail and the ignored return; Medium that the hero then stays off the map, that the Shop selector is `L21265` and for what the change request does with the detached hero; amends R2-ENGINE-2636, Medium for the start cell); the same game's character-file writer is called at nine sites, seven with a 15000 ms gap on the owner's last write (item move, gold drop, Shop buy, Shop sell, join, item use with a name holding one of four short substrings, the experience award) and two with no time test (the owner hero's death and the phase-12 disconnect pass) (R2-ENGINE-3729, EN, High for the guards; Medium for the event names of arms 0x22 and 0x48, the award, the meaning of `+0xa50` and the naming of the disconnect pass as leave and tick); after a Shop buy or sell the writer stores the whole hero and stamps the owner's last-write time, which the other sites share (R2-ENGINE-3732, EN, High for the gate and the call; Medium that a write reaches the disk; R2-ENGINE-4132 reads no test of the deal's result between the buy call and the clock call in EN, so a refused deal calls the writer like a done one, High for the arm order); the same game's Inn ally chooser, in one EN and one RU `allods2.exe` and one RU `a2server.exe`, skips a Units row with ".5" in its name, an empty name, typeID outside 0x40..0x62, 0x52, 0x59, or 0x45 with face 1 (R2-ENGINE-4230, High for the typeID and face tests, Medium for the RU and server name tests), that chooser offers an ally only when the group holds no unsummoned unit above -10 health of a chooser type, and 70 Units rows can win at some R (R2-ENGINE-4231, High / Medium), and its shop selector (EN L21265, RU L21760), when `[this+0x5d8]` is not 2, sets trade page 1, 2, 3 for kinds 0x22..0x23, 0x5d..0x5f, 0x69..0x6b and stores no page for every other kind (R2-ENGINE-4236, High for the table, Unknown for the page opened on the other kinds). In the same game an Inn page on a hosted map also leaves the session tick running (R2-ENGINE-5011 [mode 3 name partially retracted, R2-ENGINE-5220], EN, High / Medium).

Second-game cross-reference, not evidence for this page: shop page (R2-ENGINE-5646, amending R2-ENGINE-4236): in campaign mode the page is the scenario library's current town ID, not the building kind.

Second-game cross-reference, not evidence for this page: items placed by a map (R2-ENGINE-5645, amending R2-ENGINE-4235): both `allods2.exe` leave the effects, the capacity word and the flag alone, also above capacity; the a2server map stage calls no lowering routine (Medium).

Second-game cross-reference, not evidence for this page: in the second game (EN `allods2.exe`) the computer Heal candidates come from an area list that reads cell record slot `+4` only (R2-ENGINE-2690), and the filter over that list has no kind test and only removes, so a movement-type-3 unit held at slot `+8` is not listed unless held at `+4` (R2-ENGINE-3688, Medium). In the router of both roots the player mage's selected Fire Ball, Wall of Fire, Poison Cloud and Blizzard pass the router's argument 2 to the cast (the attack target, Medium); the score decides only whether to cast (R2-ENGINE-4365, High / Medium). The difficulty scaling of a creature's maximum truncates through `__ftol` in the map actor builder, the client map build and an arm of the client dispatcher, and of 4 readers found by one scan form only the map actor builder tests Session `+0x74` (R2-ENGINE-3690, High for the bodies read, Medium for the readers and stores beyond that form); map dword 0x84 is read as above 1 or not by the readers found (R2-ENGINE-2651, High / Medium), and the stores to `+0x74` read are the server constructor, init and the map build, with no store census (R2-ENGINE-3690, Medium); the RU `a2server.exe` award cap divides the level gap by 5 when Session `+0x74` is set, as the client cap does (R2-ENGINE-4262, High for the cap, Medium for the mode names). A campaign hire is created without a cell, and the join's party placement, which positions the drop-list cells above, is the route read for it at the party radius after the hero; other placers are not excluded (R2-ENGINE-3692, Medium). None of this describes the first game.

The stamp uses a height-sensitive budget:
`acc(n) = seed − Σcost − Σh(cell) + n·h(observer)`.
The observer's height is added at every step; each traversed cell's height is
charged once. On flat ground the region is a disc of radius `scanRange`
(145 cells at 6). A single high cell is charged once and does not cast a
continuing shadow. A negative-budget cell is still written and the march
continues. The minimum step cost is `1<<k = 128`; installed altitude bytes
`0..127` cannot restore a negative budget, while an authored byte `>=0x80`
can. All three stamp sites center the window on the actor's own cell.

Drawn fog uses the same predecessor/cost tables and an algebraically equal
seed for whole-cell sight. The shared algorithm has two parameters:
— AI-SIGHT-093

- **the seed's width.** The fog reads the whole `u16` at `actor+0xa4` — sight in 1/256 cell — and
  shifts it right by `8 − k`; the sight stamp reads only its **high byte** `actor+0xa5`, the
  whole-cell radius. A monster's sight is whole cells and the two coincide; a hero's is
  `ftol(((mind + reaction)/25 + 4) × 256)` and is not, so **the AI grants a hero less sight than
  his own fog shows him** — 105 cells against 145 at `actor+0xa4 = 1535` (`AI-SIGHT-094`).
- **the playable rectangle.** `8 .. W−9` here against the view's `7 .. W−8`, and the byte-wide compares
  here against 32-bit ones there (`TERR-FOG-118`).

A guard group's base radius is the largest member distance to the centroid plus that
member's `actor+0xa5`, then the guard setter's floor or script argument (`AI-793`); the one
shipped Guard node passes 13 (`AI-902`).

`actor+0xa4` has at least twelve writers: the six `AI-SIGHT-092` names, whose count of six is
partially retracted, the four Light and Darkness apply and remove stores (`MAGIC-443`),
`L17538` in `R0840` (`HERO-MOD-016`) and `L17539` in `R0843`. A
`disp:a5` sweep sees two of the six; the seven `+0xa5` byte reads it lists include the stamp
seed (`MAGIC-444`). A Humanoid derive keeps Darkness's reduction through `+0xe4`
(`MAGIC-445`). The same fold adds modifier `+0xe0` to maximum mana in that derive (`HERO-264`). The Darkness tail that stores the caster has no comparison of caster and unit (`AI-829`). The three area loops pass their own area object, which carries the caster in `+0x3c` when the caster's own `+0x3c` is nonzero at the cast (`AI-867`; no loop compares a unit with him, `AI-829`); two of the three rel32 calls of the cast arm pass the actor that holds the spell object, the third its caller's argument (`AI-1264`, Medium). When the tail reaches the caster as a unit (Medium), the struck hook then replaces the caster's remembered cell with its own cell and count 0, which adds no candidate (`AI-984`). The standing scan's remembered cell adds one cell for 21 stamps and never widens `actor+0x12c` (`AI-983`). After an award without a level the maximum stays old; the next weapon change brings it to the formula's value for the new total.

A cell holds one ground actor, one flier, one structure and one sack; a cloud reaches only the ground actor, while the staged and blast area loops pass the ground actor, the flier and the structure of each covered cell (MAGIC-616).

**Light and Darkness shrink the stamp.** Light lowers a reached plain Unit's sight, and Darkness a
reached Humanoid's or Human's, by p/30 + 1 whole cells, so the stamp's seed and the candidate set
acquisition draws from shrink with it. The reach cap is unchanged: a reached unit whose lowered
sight is below its reach acquires only inside that sight (`MAGIC-446`).

**A unit only closes distance when it is given a pursuit order** — `order+8 = 5`,
`order+0xc = target`, `order+0x14 = reach` as the stop distance. Acquisition never produces one;
the guard and engage arms do.

**Two clauses suppress engagement entirely**, both requiring all three of `actor+0x4c & 4`,
`actor+0x12c < 2` and a human-participant owner (`Player+0x28 == 0`). Mask bit 4 is set at
construction on an actor with mana, and reach is the worn weapon's `@.range`, 1 for a melee weapon
or none (`AI-714`), so the clauses cover the human participant's mages and mana units holding a
melee weapon or nothing; no install-save record is such a unit (`AI-717`). The state-`0x17` arm
sets reach 5 for class word `0x18`, a Humans class carried by 57 mana rows; no writer of state
`0x17` was found (`AI-STATE-043`, Medium; `AI-716`).

## After the target is set

Once `order+0xc` holds a target, engage, the cast setter, the strike gate, the executor and the
cast admission call no sight-map routine directly or through two further levels of direct calls,
outside acquisition and reacquisition: engage, the cast setter and the executor reach those two,
and they were not entered. The invisibility filter `R0021`, called by engage and the cast
setter, applies a group detection range to invisible victims. A weapon carrier stops at its reach
and a book caster at the spell's stop distance with no sight-map test on these routines. The
cast setter given no target takes the first hostile of its mover-radius square, filtered for
relation and invisibility, with no sight map (`AI-718`, Medium). The executor body holds two timer-import calls and two table jumps, and the admission body and three direct callees of the admission hold one `vt+0x1c` size-getter call; engage, the cast setter and the gate hold none (`AI-868`, Medium: the getter's targets, the jump targets, the executor's direct callees and the callees of `R0269` are unread).

No target path filters at −10 health. A body below 1 health stays a fallback target until its
dying arm, the countdown spent, finds health at or below −10, tears it down and the world step
unlinks it in the same pass (`AI-719`).

## Which occupant the walk's wait verdict reads (first game)

The lookup `R0035`, which the block builder `R0020` and the wait verdict share, returns the ground slot `+4` of the cell's
record. The wait verdict reads that slot only, for walkers and flyers alike. — MOVE-220

## What a refused route does to a pursuit order

The route search sets one flag on failure, `mover+0x98`, with exactly three setters and one
consumer — the per-actor order machine's own epilogue, which clears it unconditionally the tick it
reads it (`AI-ROUTE-045`, `MOVE-GATE-039`). It is a plain one-shot boolean, not a counter: nothing
accumulates a refusal count and nothing times one out. For any actor state outside the three the
epilogue special-cases (teardown, patrol advance, one hard override), the response is the same on
every refusal: `order+8 = 0` and a fresh reacquisition scan, `R0004`.

That scan's candidate filter is a raw Chebyshev cell distance (`AI-327`) — the same kind of metric
the group scorers reach through their own routine (`AI-COST-071`), not the footprint-subtracted
edge distance this page's selection sequence above uses. So an actor's own footprint size, and the
footprint of whoever is blocking its route, play no part in *which* new victim the reacquisition
scan can pick. Four things narrow the list: the reach threshold `actor+0x12c`, a running-nearest
gate that drops any candidate farther than the nearest one seen so far, the living/dead partition
that holds corpses back unless nothing living survives, and the diplomacy filter. The previous
victim is not excluded by identity — only the pursuer's own self is. Footprint size re-enters
exactly once, after a winner is already chosen: the same in-position test ordinary pursuit uses
(above) decides whether the newly-acquired target is struck immediately or walked toward first.

The running gate precedes both later filters. A closer nonhostile or dead
candidate can lower it and prevent later living hostiles from entering the
list. Previously admitted farther candidates remain. Permuting identical
actors can therefore change the survivors, select a corpse through fallback,
or leave no winner (`AI-360`). The final score is only circular byte turn cost:
`min(abs(facing-direction), 256-abs(facing-direction))`. The selected direction
helper returns eight headings, multiples of 32. Equal scores replace the
winner, so the last surviving tied candidate wins; a farther admitted actor
can beat a nearer one on turn cost (`AI-361`).
The same claim retains all 81 replayed heading outputs for equal size-1
footprints at centred cells with target dx/dy from -4 through 4. Its
coincident-centre result is 224. The helper's law for every fraction, footprint
and 16-bit wrap, with no floating-point step, is `AI-444`. The same centre sum, less one fine unit,
places a spell cast at a target wider than one cell (`MAGIC-449`); `MAGIC-450` lists the spells that
read that point and `MAGIC-451` the units wider than one cell. For a creature of side 2 at rest the record is its anchor cell with fine 255 on both axes, and a SAVE in the flight holds it.

This scan follows the bound manager from head to tail. Selected creation and
return paths append, while unlink preserves survivor order (`AI-362`). The
selected load rebuild instead appends in player, group and member order,
skipping off-map members. It need not preserve the pre-load global sequence
(`AI-363`). Full-game creation chronology and arbitrary native post-load
reordering remain Unknown; local pointer relations do not establish them.

On total refusal — no candidate within reach survives the filters — the order kind still changes
(`order+8 = 0` for a human-owned actor, `0xb` for an AI-owned one), but the stale target pointer at
`order+0xc` is left exactly as it was: the scan's only write to that field sits inside the
candidate-found branch, and the no-candidate exit never touches it (`AI-328`). The same happens on
the found path when the engagement-suppression clause above fires: the target is written, then the
order kind is put back to `0` (`AI-GUARD-007`). The engage routine's refusal for that clause is a tail call of the acquire routine `R0022`, which acquires; it is not a no-op (`AI-GUARD-007`, `AI-886`). Inside the scan itself, the order kind and the flag
that triggered the re-scan are the only fields reset; the AI-owner exit then calls `R0205`, an idle turn that stores `actor+0x54`, `ord+0x54` and
the second facing byte and calls the turn routine `R0056` (`AI-864`). `R0056` and its one callee store the wanted facing, a turn counter, a turning flag, the current facing and `+0x9d` (meaning unread), and in the window `R0056..L18254` no order, route or position field (`AI-884`, High for the window, Medium for the call; `AI-395` records two stores past it); the divisor `[this]` of the idle turn's random step stays Medium. In one trace of a chasing Goblin_Pike group `ord+8` read 11 after near-search passes; the store was not observed live (`AI-1250`, Medium).

## What the group-level scorers call

Group orders 1, 2, 3 and 5 re-score every member's target on every AI tick rather than holding one
sticky (`AI-REISSUE-077`). Both scoring routines behind that re-score (`AI-COST-071`,
`AI-REACH-072`) use a plain Chebyshev cell distance, and their complete outgoing call inventory is
four direct targets and six virtual dispatches (`AI-329`). Neither body directly calls the route
search, the occupancy-block builder, or the dynamic-plane claim setters that record a moving unit's
reserved cell. That negative is an exhaustive read of both bodies, not an absence of search, but it
covers the direct calls only: the six dispatches go through `vt+0x1c` and `vt+0x20`, the two slots
`TERR-MOVE-055` reads out of the vtables as field getters, and no dispatch implementation was read
for `AI-329`. On the evidence available, the group layer's periodic re-evaluation has no direct way
to see whether a route to its chosen candidate exists or whether that candidate's cell is claimed
by another mover; that information exists in the per-actor layer's `mover+0x98` flag above, which
the group arms never consult.

In the routines `R0110`, `R0177`, `R0225`, `R0252` and the order-5 count readers (as read in `AI-GROUPSEE-068`, `AI-SCORE-069`, `AI-COST-071`, `AI-REACH-072`; their callees are named in those cards and not read here), the group target choice reads no spell range and no mana: the candidate list is the sight list of the whole group (the members' sight and, for a non-human member with a remembered attacker, that cell), and each member's cost compares the cell distance with its weapon reach byte, a caster's staff reach included; a book spell's distance enters only at the member's engage (AI-1220).

## Heal-list membership and a missed blow

The block builder the computer's Heal routine uses appends occupants centre cell first with no identity test (High), so its candidate list can hold the caster (Medium); at full health the caster is never the pick. — AI-800

A blow whose roll fails still records the attacker in the victim's `+0x40` when the attacker is set (High for the resolver body). A census of 246 `disp:0x40` stores finds no other store in the direct-call closure of the resolver to depth 8 or in the three callers above it; indirect calls and copies are unread, so the absence is Medium (AI-869). — AI-801

The same holds for a blow whose damage resolves to 0; no store at `+0x44` lies in the strike and resolver range (`UNIT-225`).

A staged area spell's first stage runs one world step after the applying step, then every 3 steps (Medium). The cast arm registers the area object through a list append with no drive call, and the DirectDamage `vt+0x3c` body subtracts health in the stage call (AI-870). — MAGIC-463

A refused flee walk under explicit Retreat hands the unit to the reacquisition above, which strikes a hostile at reach when the in-position gate passes (Medium: composed from listings; the gate tests facing and reach, AI-865; the stand-down of Move state 1 belongs to the Wimpy case, AI-929). — AI-798

The in-position gate passes when the direction helper's result equals the actor's facing byte and the edge distance is at most the reach byte. — AI-865

At impact the strike measures a target between tiles at the cell and sub-cell bytes of its Position record, which the step writes (High / Medium), not at its cell centre or reserved cell, and lands the blow when reach >= d, equality included; reach r admits `E` up to 256r+191 sub-cell steps (`E`: the larger axis difference of the centres minus `(sA + sT) * 128 - 256`; the centre gap for two actors of side 1). — AI-997

The block builder's cell lookup returns slot `+4` of the cell record, which names the actor of movement domain 1 or 2, so a domain-3 caster is not in the Heal list; a slot `+4` caster is, when registered in its cell's record (Medium). Whether domain 3 is the flier class is Medium (MOVE-DOM-024). — AI-866

A 2 by 2 unit's occupy enters its cells row-major up to the first taken slot; a cell without a record gets plane bit
0x20 from `R1351`, so the computer mage's Heal block (centre cell, then rings 1 to the spell's `+9` radius) lists the
unit once per entered cell in its square (Medium); whether a unit placed beside another shares a cell depends on the
placing routine (MOVE-087), not read. — AI-1298

## Defender ranking, distance, group ties and retreat detection (first game)

Cover engages the nearest flier when one remains, else the nearest unit, and removes fliers when the protected unit's reach is below 2 (AI-812). The block builder and the engage routine load none of the six health and state offsets searched, so a unit that is still in a cell record is a candidate whatever its health (AI-872; Medium: the other engage callees are unread). A dying unit keeps its slot until the teardown clears it, at health -10 or below after the dying countdown; a body at -1 to -9 decays to -10 (HERO-DECAY-069), one at exactly 0 stays (HERO-ZERO-070); Medium for the callers of `R0865` not read (AI-1260). The block builder lists slot `+4` only, so the flier branch is reached only by a slot `+4` unit whose `vt+0x20` returns 3 at the cover pass; placement puts an actor whose `vt+0x20` is 3 in slot `+8` (AI-866, AI-1260). Distance there and in the invisibility test is edge to edge in sub-cell steps (AI-813). A group scorer keeps the first of equal costs (AI-814). An invisible enemy stays a candidate of the retreat check when any groupmate's See-invisible byte reaches that distance (AI-815). The filter `R0021` stores list-node words through its list argument (read as candidate links, Medium), has no order-word store in its own instructions, and calls `R0036` and `R1355` (AI-849).

The group candidate list that the assignment loop scores is built by `R0110` from the shared sight map; entries with word `+0x94` below 1 come back only when the list would be empty (AI-913).
The list is appended in world actor list order, each actor tested at its own cell; in the body of `R0110` no
ring of cells is walked (Medium). The scorer keeps the strictly lowest `(d << 8) + turn` and the first of equal costs
(Medium for the nearer hostile winning) (AI-1287).
With capability `0x400` set by the hover, a player's click with a nonempty selection issues a move order `0x16`
instead of a cast; the click itself tests no corner (AI-1286).

An invisible attacker becomes a visible candidate one update after its swing starts: the swing start (on the path where the target test at `+0x74` fails or `R0408` or `R0442` returns zero (otherwise the cast admission, which does the same unless the target is the caster)) sets the counters of its invisibility effects (effect id 15, read as invisibility, Medium) to 1 and the next effect tick clears bit `0x8000`. — AI-998

The group arms assign each member the lowest-scoring candidate of that list by the loop `R0177` with scorer `R0225`, or `R0252` under order 3 (AI-909); the Guard arm runs it after the clip loop (AI-905). The dispatcher maps each group order to its arm routine (AI-908); the Guard arm reads `actor+0xa5` of every member in its geometry routine (AI-906) and the other store of that field is at `L00261` (AI-903). The arms 2, 4, 5 and 0x11 are read (AI-910); the follow, target-pick and heal helpers store `ord+0x08` = 4, 6, 0xb, 0 or, on the heal path, 8 (AI-911, AI-349); the one immediate store of 0x17 to a displacement-0x50 operand in `L06931..L07036` is in `L18326`, which has no direct caller (AI-912). The engagement setter `R0009` has 14 direct call sites (AI-907). In runs of one Guard group, every Guard pass that named a pursuing member called it from `L20804`, and on step-away lines the member's order kept the hero as its target while it walked to a held Mover `+0x76` (AI-1240, AI-1241, AI-1242, Medium for scope). The AI driver has two direct call sites, and the Guard counter `grpAI+0x34` counts Guard-arm passes since the last latch flip, not session ticks (AI-904).

The driver calls the dispatcher directly per Group at sub-tick 6 of 16, Players head to tail and Groups head to tail; `+0xb388`
of the session or the Group AI byte `+0x45` lets a Group through. — SESS-199

Spell-choice and cast-entry reads: AI-922, AI-923, AI-924, AI-925, AI-926, AI-927.

Withdrawal and retreat reads: the callee `R1362` (body unread) has no direct caller outside the occupy `R0458` (AI-942, Medium; a computed call is not excluded); within the routines read (AI-947, AI-950, Medium) 38 decoded routines that load the scratch record store neither occupant slot through the scratch base (AI-947) and the release `R0057` clears one (AI-950); the capped tails store nothing there (AI-949); the retreat tail's direct callees load no spell id in their own bodies (AI-948, Medium; the closure below the callees and the ordinary cast pick stay as AI-816 states, and the direct callee `R0009` calls the cast table; four of the callees, `L08089`, `R0027`, `R0028` and `R0029`, are read as the corpse-list iterator of the Control Spirit arm (MAGIC-539); a spell-weapon release does not test the application's result and every path enters recovery (MAGIC-540, High / Medium); a kind-8 cast at a dead or off-map target proceeds and a mana refusal retries (MAGIC-541, Medium); a draw during the creature's own cast writes only order fields, read after recovery (AI-1093, High / Medium)); the occupy calls the recompute that sets plane bit 5 (AI-943, AI-944); a corpse that is not torn down and is alone in the retreat square gives a zero positive-HP count, and whether this occurs in play is Unknown (AI-945), and the list count byte does not wrap for a radius byte of 7 or less (AI-946).

## Heal targets and the mana gate before them (first game)

The mage support arm reaches its Heal targets only past a mana-above-10 test (AI-963); the participant arm only past the floor-word test (AI-964); the defender's heal targets the protected unit past the cost test (AI-965). Which arm a unit takes and the routines that hold a Heal cast without a live route are AI-962 and AI-966; the route list is AI-788. A book with no Heal ends the first two arms and leaves the defender's heal reading a null record when the protected unit is damaged (AI-969).

Heal decision claims for this machine: AI-962, AI-963, AI-964, AI-965, AI-966, AI-967, AI-968, AI-969; the routes they extend were first listed in AI-788. The table is on [behavior.md](behavior.md).

Manual Retreat after a LOAD: `+0xb388` is 0 after the new-session constructor (`AI-1047`); the tail state under Retreat after LOAD (`AI-1050`).

Manual Retreat after a LOAD: the policy pass carries no actor test (`AI-1046`); on the counter route the first policy is at pre-increment counter 6 modulo 16 and the thread loop is not excluded (`AI-1048`). A human's retreating Group is saved with order 0 and enable 1; for a computer Group the enable byte is recounted before use.

## Retreat with no route

Under explicit Retreat a refused flee walk keeps state `0x16` and falls back to the strike-or-turn routine `R0004` (AI-1076, Medium).

A mage's weapon cast at a Building takes no mana and is applied through `R0003` except for spell id 14 (MAGIC-516, Medium). Ids 1 and 13 reach the Building rule (MAGIC-528, MAGIC-531); ids 14 and 20 load or write past a Building from the allocation at `L19151` (0x6c bytes) (MAGIC-529, MAGIC-530, Medium). The load's archive creators call no cast-time effect constructor; each has one caller, inside `R0003` (SAV-1459). A point-spell kill credited after the PointEffect tail pays the killing spell's own Sphere (MAGIC-517, Medium). The Building deletion slot starts at R1833. The Token base destructor is R1130 (UNIT-938). The queued Stone Curse child receives the Building itself on the second PointEffect branch (Medium). The cast takes no mana; whether it goes on depends on a word past the end of the Building.

An attack order on a Building by a mage whose weapon carries a Spell is not refused by the guard: reach above 1 reads matrix row 0, which has no zero, and the Building's `vt+0x20` is 0. Fire Arrow and Lightning then take max(B+r-5, 0) hit points with r drawn from 0..S; 11 of the 22 Fire Arrow cells of the Humans table with the mage bit can take 0 (the Generator table holds 4 more, 2 with minimum 0) (Medium, `MAGIC-617`). In a run of the EN original, at one Tower with one hero, a main-view click under the attack cursor built the move order `0x16` (High / Medium, `AI-1232`) and two minimap clicks built no order (Medium, `AI-1233`), so no attack order on a Building was received and the weapon Spell did not strike the Tower (Medium, `MAGIC-622`); group and script orders and other Buildings were not tried.

The group pass runs once per 16 counter values against one executor pass per actor tick (AI-1092 as amended, Medium); the executor tail can re-acquire after a failed search (AI-645 as amended; AI-649 is superseded and read here only for the tail route; a group pass between two refused row 5 passes can rewrite the order the next pass reads, AI-1091, Medium); a computer caster's selector re-entered through `R0393` leaves kind 5 with an inner pick's target and Spell fields kept (AI-1094, Medium).

A pickup order selects no target by distance: the sack is looked up at the clicked cell, and the one hero the arm sets walks there from wherever it stands (AI-1223).

An attack order's victim is engaged by `R0009` from the order 0 arm. For a human participant's member, a mage with reach below 2 goes to the acquisition `R0022`, which may replace the victim; a member with a kept cast slot goes to `R0209`; any other member stores pending 5 with the victim (AI-1111). A member refused a route with a hostile in reach strikes after a group-pass pick when latched, or on its next refusal through `R0004` when cycling (AI-1112). Under orders 3 and 5 a human participant's member with no group-assigned target heals itself or the first damaged ally in list order (AI-1113). With one hostile in sight, order 5 assigns it to such a member unless the member's domain row vetoes it (Medium for the composed outcome), and order 3 only when it lies within the member's reach; neither scorer loads an owner field (AI-1258). A heal target that is neither the healer nor in position is approached through `R0042` before the install (AI-1259; Medium). A victim killed at health -10 or less keeps owner `+0x14` until the reap, so the strike's owner tests still pass on it, and its attackers' executor passes keep acting on it until the next AI slot (AI-1114).

The group pass reads `ord+0x10` at member states 8 and 0x11, stands the member down when that actor's action word is 0x10 and passes it to `R0139`; on one path it rewrites `ord+0x68` with `ord+8` = 0xf (AI-1146). Both cast setters (`R0011` at a unit, `R0012` at a cell) move each member's parked Spell `actor+0x44` into `ord+0x30` and store `+0x44` = 0; in an order's cast the field is 0 from the setter on, through walk, wind-up and recovery; in play only a refused book order at a cell leaves it set, for the next cast order alone to read, and that order has already put its units into a new Group of order 0 (SAV-1545 as amended, High / Medium). A creature's cast and an automatic cast neither fill nor clear it (AI-1093 as amended). The kind-9 install copies `ord+0x3c`/`ord+0x3d` into `actor+0x60`/`+0x61`, which phase 0 passes to the admission (SAV-1546). Targeting by the cast chain: the scorer reads no book or weapon spell (AI-1161; Medium that no operand depends on the book), the nine callees that AI-862 lists as unread take no spell cell (AI-1162, Medium), the cast approach for kinds 8 and 9 carries the first-pass order and mover values (AI-1163, MAGIC-569), an empty kept list takes the id-28 lookup (MAGIC-568) and `mover+0x6c` has no reader found (Medium) (MOVE-250).

A Control Spirit raise from a corpse whose health maximum is 0 or 1 leaves the Ghost at health 0, with no test in the instructions read up to the jump to `L05879` (the arm's tail is unread, Medium; MAGIC-570). A weapon-borne area release is centred on a copy of the victim's Position record and faces from the caster's cell toward it; the wrapper's point bytes 0 and 0 reach only a null victim (MAGIC-571).

In one EN run four book Fire Ball casts by click reached `R0003` with a null target and the clicked cell; the area record was that cell with fine 128, and the stored facing matched the sector rule (`MAGIC-723`, High / Medium). A click on an ogre, a creature of size 2, also gave a cast on its anchor cell (seen once, MAGIC-245). A weapon-borne release was not observed. In one EN run a Fire Ball order on a cell beyond range gave on its first approach sub-tick `ord+8` 9, `ord+0x14` 13 and `ord+0x3c` the cell, with mover `+0x6c` 1 and `+9` 13 (`MAGIC-725`, High / Medium); the distant creature stays Unknown. For a two-cell creature the record is in MAGIC-449.

In the apply routine `R0003` the caster's `vt+0x68` call at `L02776` precedes the arm dispatch, so a refused Heal still reaches it when `[ebp-0x10]` and caster `+0x68` are both zero; the Heal arm calls no award (HERO-256, MAGIC-465).

## Occupy, claim and sack notes (first game)

A size-2 unit's placement tests its whole footprint in two planes and is refused only by a taken cell-record slot, which leaves the cells before the taken one filled (`MISSION-109`, `TERRAIN-315`, `SAV-CELLFAIL-583`, Medium for the composed case).

A Sack is registered on its cell by a pointer at cell-record payload `+0x10`, not through the unit slots (`ITEM-295`, High / Medium). No read route moves a refused Sack to another cell, and LOAD restores a Sack's cell slot from the saved key with no Dynamic bit 0 test (`SAV-1663`; Medium for no relocation and for LOAD).

After a LOAD the first pursuit pass counts the static route list (`SAV-1590`, Medium). In one EN run of an original mid-chase save, five pursuers' mover `+0x7c` held the victim's address after LOAD; for four it was read before their first pass, and that pass kept `+0x8a` (`SAV-1691`, High / Medium). The far-route read of `MOVE-283` covers the walk arm `R0178` only, not this pursuit pass.

The claim of the next cell is written in the first call that meets it, before the heading comparison (`MISSION-110`, High / Medium).

## Load, list order and launcher facts

The session override at `+0xb388` is zeroed with no jump between its zeroing and the store in the window `L19919..L19920`; the entry of `R0124` is unread. The two LOAD windows `L19925..L19926` and `L19927..L19928` contain no call of `R0033` or `R0826`; the callees of those windows are unread (`AI-1176`, Medium). The retreat filter walks the member list of the decider's Group as placed by `R0152` (`AI-1177`, Medium). The launcher of the server thread has no call, branch, immediate or `.rdata` dword reference; 854 register calls and 4 register jumps are unresolved (`AI-1179`, Medium).

Group members join the tail of their Group list through the calls of `R0152`; a new Group is added to its Player's group list at eleven sites through a node add that matches the tail add (shape match, `AI-1178`, Medium).

The defence byte `+0xce` that the strike reduction reads on a target is cleared at construction of a Units creature and not streamed, and the protection bytes `+0x10e..+0x113` are cleared with the modifier block; the creation fields are in `UNIT-196` and `UNIT-197` (Medium). In the attack modifier block, weapon removal of a class-10-and-up weapon leaves `+0xe6` = actor `+0xa8` minus the weapon's `+0x52`, while the damage pair `+0xf4`/`+0xf5` returns to its value before equip when the class and the weapon bytes `+0x60`/`+0x61` read the same at equip and removal; 44 dword stores below `L17286` are classed by address only (`UNIT-230`, High / Medium).

Kill credit per killing path for a hero mage: a Lightning kill credited after the PointEffect tail pays Air alone (MAGIC-637, High as code; Medium in play); an area kill pays the Sphere of the row whose id the area's inner effect holds at `+0xc`, stored by `L05470` after the occupant's damage, and the 28 Spells rows of the EN and RU tables name no Blizzard, and the raw bytes of 139 EN and 42 RU installed files hold no ASCII `blizzard` and no cp1251 буран, вьюга, метель or пурга (MAGIC-638, High / Medium).
A hero mage's strike kill (a mage whose weapon has no castSpell; a castSpell weapon casts instead) pays the attacker's live kind `+0xbb` as a Spells id: 0 with no worn element, which the sink refuses, and Fire for a worn kind 1..5 (MAGIC-639, High as code; Medium in play).

A second scroll read while the hero walks to a first scroll's target meets the pre-arm helper outside the guarded state; its compare reads the active Spell `+0x64` with no null test, so with `+0x64` 0 the read is at address 8, with a book Spell of another id the first scroll is lost and the pending Spell replaced, and with the same id that Spell is deleted and the first scroll returned (AI-1273, High as code; Medium in sequence).
With three scrolls, a second read during the first cast's wind-up and a third before the second install give two casts and no mana; a third read after that install and before its admission gives three casts and mana paid once, at the third admission, for a caster for whom the mage predicate holds (`L01998..L14736`) (AI-1274, High / Medium). The return after a matching book cast also deletes the Spell object of the book.

One Fire Ball blast applies to the ground unit and the flier of the target cell (slots `+4` then `+8`, no domain test before the damage), and to a two-cell-wide unit once per footprint cell inside the 3x3 square, each time with base and spread divided by 4 (MAGIC-640, High as code; Medium for shipped classes).

With a fire-key armour worn after a plain sword a blow carries kind 1 (Fire) with the armour's base and spread; taking the armour off keeps them, a plain dagger taken up sets kind 0 and no elemental part, a save and load keep the state, and no routine re-walks the worn items (ITEM-323, High as code; Medium composed).

## Mage slot draw and a computer group's return (first game)

The engage selector's slot draw and the Mind-gated pick `R0393` are reached, over rel32 and dword references, only from the AI pass, so they run only on AI-pass ticks (`AI-1267`, High / Medium). A computer actor with the mage bit, reach below 2 and filled slots draws its slots at each selector call of an AI pass (no known build makes such an actor); under group order 0 the draw stops at the pass that reads the victim dead, under group orders 1, 2, 3 and 5 it can continue at a corpse, and a miss runs `R0393` (`AI-1268`, Medium). The writers found are the class setup at construction, a LOAD and three block re-creations (the carry importer, the join walk and the repair replace the order block with a zeroed one); when the re-creations run, and on which actors, is not read here (`MAGIC-633`, High / Medium; it amends `AI-341`, partially retracted for two accesses of another structure).

When `[L00285]+0x0c` is nonzero (the map sets it: type-0 dword `+0x70` above 1), map load gives every nonempty group of a Player whose `+0x28` is nonzero (read as computer control, Medium) an Outpost at the truncated mean member cell, with one entry per member and a countdown of 120 (`MISSION-112`, High / Medium). A felled body is torn down `dyingTime` sub-ticks after death once its health is at or below -10, and then decays through stages 2..5 at one point per two full ticks (`UNIT-214`, High / Medium). When the last member of the group is torn down, the Outpost rebuilds every entry as a new actor at the 121st phase-12 step, seated by a random-then-raster search around its cell; a member whose search fails stays away until the next build (`MISSION-113`, High / Medium). The gate word comes from the map: 0 for every campaign map, 1 for a map made for more than one player.

With a Building victim the swing start runs as for a unit: an invisible attacker's id-15 counter is set to 1 at `L14864` when the Building has an owner, and left when its owner word is 0 (AI-1278, Medium).

At a cast release the stored target `actor+0x5c` is passed as is; the prelude of the apply tests the target only against null (MAGIC-644; arms of ids 20, 6, 11 read it further, MAGIC-482); what a deleted target does is Unknown.

Of the shipped weapon spells, Fire Arrow, Lightning and Stone Curse read the target's virtual predicates `vt+0x2c` and `vt+0x34`, its owner and, for Stone Curse, the word `+0xca` at application, and, in the bodies read, no distance or sight; Prismatic Spray's selector ranks by distance and gates by visibility; the transport flight of Fire Arrow and Lightning is unread (MAGIC-645, Medium).

No Effect-class token body read (poison token 8, sight tokens `0xc` and `0x11`, key slot `+0x48`) calls the struck hook, the resolver or DirectDamage directly, and their callees are partly unread; the hook's callers are the resolver, the PointEffect tick and the AreaEffect occupant tail (AI-1276, High / Medium).

PointEffect byte `+0x41` is 1 from both SpellEffect base constructors and `(Spell+0x0a == 0)` from the one builder store `L06026`, is saved and loaded with the effect, and when 0 skips the tick's credit stores and struck-hook call, for a Defensive point spell; the child's resolver path is separate (AI-650, MAGIC-637; MAGIC-643, High / Medium).

No read routine rewrites the attackers of a removed or deleted victim (their state, pending order, `ord+0x0c` or `actor+0x5c`); in three code zones no operand of displacement `0x4c` tests the victim's off-map bit 8 and rows 5, 6 and 8 read none, so the next executor pass acts on the raw pointer; seven register loads of that byte in the zones are not followed, and whether a paid scroll is returned is Unknown (AI-1291, Medium). Of the 19 operands of displacement `0xb94`, the four that read the veto matrix lie in the two group scorers; displacements `0xb95..0xba3` and 14 operands outside the AI module were not searched or read. The guard post and cover scans list a domain-3 actor only from cell slot `+4`, and the cover scan has its own `vt+0x20` = 3 rule; the standing scan adds 1 to the distance of a `vt+0x20` = 3 candidate in its first list; the reacquisition and the strike read no domain in their own bodies, so that a melee unit strikes a flier on them is an inference with their callees unread (AI-1292, Medium). The routines holding `L16823` and `L02055`, `R2211` (a copy of arm 3) and `L21342` (a score table fill), are named by no rel32 site, dword or immediate in the image and call no order-3 setter; a computed address is not excluded, so their reachability is Medium (AI-1290; AI-910, AI-1258). A manual cast leaves command state 0xc and pending 0 at its install pass and `ord+0x0c` keeps a held victim until a state-0xc pass; whether that pass runs inside the wind-up is Unknown (AI-1293, Medium). The near search aimed at a zeroed `mover+0x76` searches toward cell 0, 0 and, with no label within 7 rings of it, stores `mover+0x98` = 1 when `actor+0x184` is 0 and no `mover+0x90` (MOVE-292, High / Medium; AI-1112). Under the tail's tests (domain above 0, area id not 0xc or 0x13, nonzero `area+0x3c`, both owners nonzero) a Darkness tail reaching a unit of the caster's owner stores `+0x40`, `+0x48` and the hook fields; the flip writes nothing for a player loaded from the map and is Medium for a joined player; the group gets no hostile candidate; the per-tick cadence is Unknown (MAGIC-653, Medium).

## Group-pass, heal-key, Ghost and cast-approach findings

- Orders 1 and 2 store no command state for a human participant's member without a group target; order 4 stores state 0xc and zeroes `mover+0x7c` only on its arrival or latch pass; in `L06931..L18337` `mover+0x7c` changes only there (Medium for callees outside the arms) (`AI-1294`).
- Group LOAD (`L08194`) appends members after restoring the Group's AI block, so a Group saved at order 4 receives members at order 4 (High). Of the other 14 rel32 sites, `L10367`, `L16260` and `R0432`'s caller were read; the join walk `L10369` and the spawner's keyed Group add to an existing Group whose order was not read (Medium that no other site adds to a Group at order 4). The add writes `actor+0x70` alone (`AI-1295`).
- A refused kind-8 approach stores `ord+8` = 0 and reacquires with `actor+0x50` unchanged; the state arm re-stores kind 8 at the next AI-slot pass (`AI-1296`, Medium).
- Attack and cast paths keep the victim as an object pointer, not an id; no read body re-resolves or clears it, and the id-release routine is unread (`MAGIC-657`, Medium).
- A player's book cast zeroes `mover+0x7c` and stores none of the four words the first approach pass writes (`MAGIC-658`, Medium).
- A Teleport scroll used in melee stops the strike action at the use and leaves phase 7 after relocation (`MAGIC-659`, Medium).
- Ctrl+U sets the autoheal floor `Player+0x58` to 100, 50 or 0, with no direct call to the heal routines in the key handler or the record's arm; the heal comes from the group-pass heal arm, which at 100 does not heal while mana is at most its maximum; the escort heal `R0305` is not covered (`MENU-221`, Medium).
- In `R0037`, health 0 takes the wind-down arm: action and state 0; with `+0x13c` = 0 it sets stage 1 and a count, and at the count's end a movement byte above 1 sets health -1000 and, at -10 or below, action 0x10; no executor call lies on that path. Whether a raised Ghost starts with `+0x13c` = 0 and on which tick the routine first runs are unread (`UNIT-224`, Medium). For a Ghost born at health 0 the arm lasts 13 ticks and ends at stage 5.

A kind-8 target that dies or leaves the map stays an allocated object while the caster holds its pointer, in the bodies
read (Medium). `R1388` deletes an actor through its vtable slot `+4` with flag 1, which reaches `HeapFree` or an
internal small-block release (`L21484`, `L21486`); its two rel32 sites are the mission-end discard and the binder's Outpost conversion, and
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
MAGIC-736 adds the nearest-cell form). The precision matters only at 24 bits, and then by one cell in rare cases (MISSION-107). (MOVE-230)

## Relocation return, wait verdict, victim install and facing (first game)

After the kind-0x1a relocation the call `R0059(actor, 0, -1)` (the arguments as MOVE-129 reads the caller) walks the player list, recursing per accepted player (the walk SAV-1390 reads), and returns 0 at its only return; its own stores reach its frame and the record `L00126`; the relocation does not test it, and the unit ends on the payload's destination cell when both footprint checks pass (MOVE-304, High / Medium; amends MOVE-129).

The wait verdict `R0402` is nonzero only for an actor of footprint side 1 whose Player word `+0x28` is 0 (a participant made by the factory or a map-authored 0, AI-633 Medium) and whose `Mover+0x80` is not the cell, before a centred occupant with pending 1 or 4 or an off-centre listed actor leaving the cell; its fallback list is the bit-5 cells with a record of the 3x3 block at the cell, centre first; a refused walk waits for the Move reissue: the group pass runs once per 16 counter values (AI-1092 as amended); the actor's AI call is at its slot in that pass (AI-1114); both Medium (MOVE-305, Medium; amends MOVE-132). With the arrival latch clear the group arm reissues without counting waits.

The install `R0005` (progress 1, `ord+0x15` 0, action 3, `actor+0x5c` from `ord+0x0c`, no phase store) has one rel32 site, in `R0004`, whose one site is the executor tail; a cycle in progress reaches it, on the paths found, only with a nonzero entry `mover+0x98`, as after a LOAD (AI-1303, Medium).

`R0810`, the seven callees AI-646 and AI-637 left unread and 13 of their callees hold no `0x154` operand; the five writers of `ord+9 = 1` that call `R0041` pass the facing gate; `L06163` (pending order 2) stores `ord+9 = 1` without it (AI-405, which is partially retracted in its opposite gate clause and corrected by AI-455) and is not read here; so a read gated cycle ends with the facing it was installed with; the install at `L06163`, the virtual call at `L04468` and 32 unread callees stay open (AI-1304, Medium; amends AI-646 and AI-637).

After a pickup completes at command state 0xc, the actor acquires through `R0022` at the next group pass that reaches the actor, 1 to 16 ticks later (AI-1092 as amended, AI-1114, Medium): hostile candidates on its sight cells and the remembered cell, lowest score kept within reach, then pending 6 or 0xb; with no candidate `ord+0x0c` does not change (AI-642) (AI-1305, Medium).

Second-game cross-reference: R2-ENGINE-4545 (Medium, composition)

Second-game cross-reference: R2-ENGINE-4560..4573 (see the rom2 pages for levels): R2-ENGINE-4561, R2-ENGINE-4562, R2-ENGINE-4565, R2-ENGINE-4566, R2-ENGINE-4567, R2-ENGINE-4571, R2-ENGINE-4572, R2-ENGINE-4573, R2-ENGINE-4290, R2-ENGINE-4732, R2-ENGINE-4736, R2-ENGINE-4703.
Second-game cross-reference: R2-ENGINE-4585 (Medium)

Second-game cross-reference, not evidence for this page: in the second game the multiplayer-map flag is set from map dword 0x84 above 1 and compared only with 0 in the reads found (R2-ENGINE-5043, High / Medium). Idle and group candidates come from the world unit list (Medium that it is `[0x68d2dc]`), and the re-pick distance is the larger of the two cell differences, with no footprint (R2-ENGINE-5051, High / Medium; amends R2-ENGINE-4423). Near an invisible hostile the flee setting matters only at edge distance 1 of the unit or a groupmate (R2-ENGINE-5048, Medium). The collect search is equal in EN and RU (R2-ENGINE-5047, High).

Script cast actor fields: a script cast actor leaves its builder with `+0x1c` = 0
(High / Medium) and `+0x3c` = 0 at `L06151` (Medium: `R0185` is not read
here; the base register and the call come from `MAGIC-241`); the class setup
store of `+0x1c` is not on its path. — UNIT-236, AI-927

AI pass walk: in `L21782..L21783` per group only the word `+0xb388` (the
safe-mode word of `AI-378`) or the group AI byte `+0x45` gates the group walker,
and no side, owner or Player field is read there; over the rel32 paths that rise
to this pass or stop at an owner with no site or dword (`AI-1267`), an actor
reaches the slot draw as a walked group's member (Medium). — AI-1310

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

Trace output: the turn and script trace flags are read in the world tick and the script machine, and three readers format a line while the fourth passes a buffer built before its window, all sent through `R0443` (AI-1322, High / Medium; the `0x91` record and the reader census are Medium: AI-378, SAV-791). Placed heroes: no rel32 serializer call lies in the map loader and type-6 spawner zone (51 sites; calls through a register or a vtable slot and other senders of the equipment message are outside the census), so that a placed hero's first equipment message comes from another caller is Medium and its order against his first attack is Unknown (HERO-271; MAGIC-426 counts 27 of the 51 sites as -1 or a register mask against 43 here, left Unknown). The cast cue waits the AttackDelay of the drawn class record (MAGIC-693). A scroll Teleport sends its cell message in the admission's tick (MAGIC-695). — AI-1322, HERO-271, MAGIC-693, MAGIC-695

Trace console: the Alt+I reply prints last and average times and the active and scripted actor counts of the AI driver; Safe
mode and these sums end with the AI session at a mission end, while the trace flags stay with the server. — SESS-235, SESS-236

Cross-machine note: on the scheduler-tick path a Fire Sacrifice area object is first driven in the step after its applying step (MAGIC-702); a client caster casting with no target keeps its prior facing in the code read (UNIT-245, Medium). — MAGIC-702, UNIT-245

Cross-machine note: the kind-9 step cell of a slot-drawn Acid Stream or Teleport is two 8-bit adds to the caster cell, so cell 0 with step −1 gives 255; no compare sits between the adds and the order's store, and an Acid Stream whose step cell lies outside 8..size−9 applies no cell (MAGIC-714, High / Medium). — MAGIC-714

Cross-machine note: of the 8 Spellbook constructor sites, 3 allocate only when `+0x140` is 0, 3 allocate on another test (the dword `R0476` returns for slot `0x30`, a positive word `+0x9c`, a nonzero archive byte) and 2 on none (HERO-277, High / Medium; `L21950` is `AI-843`'s, not re-read here). — HERO-277

In one EN run the client caster kept `+0x6c` and `+0x85` from the 0x86 message to the end of action 8 in 2 Fire Ball and 6 Heal casts and for 204 logged frames of Lightning (probe limit reached); a turn before the message in one Fire Ball cast changed both (`UNIT-251`, High / Medium, amending `UNIT-245`).

In one EN chase run the pursuit pass `R0043` hit with return address `L13304` after a `R0042` hit, and `L00282` hit on 7 sub-ticks 16 apart, after the pursuit hits on the 5 that had them (`AI-1340`, Medium).

In EN runs of the original: a corpse's stored stage, health and run id came back at LOAD and its decay resumed from them (one health per fourth full tick to -10, one per second from -11); a pack drag made a Sack with a new container at index 10000; the index 0 at a death came from the loaded save, a unit of the map has 10000 (ITEM-387); a pickup order word was 0 or 1 by pack scroll; reloaded AreaEffects ticked with a null caster (Medium: one run each). — SAV-1695, HERO-283, HERO-DECAY-069, ITEM-341 (amended), ITEM-342, MAGIC-730. The spell pays nothing after LOAD; the kill award follows the credit saved in the victim (MAGIC-1099).

The dead-list word `[[L00285]+0x14]+0xc` that Control Spirit and the phase-12 pass `R0860` both test for zero before walking has one writer found in four zones, `L22079` in the game data load `R0119`, which stores the list built by `R0120` or 0 on the arm that skips the constructor (condition unread); that the stored-to object is the session object's `+0x14` target is not read; whether the word is 0 while a mission runs is Unknown (`UNIT-260`, Medium; it amends `MAGIC-539` and `MAGIC-657`).

Per published reads, one stepper call during a pursuit runs the AI pass at counter 6 mod 16 and the phase-12 pair at 12, then `R0193` every call, whose actor slot runs the executor, then `R0042`, `R0043`; the thread loop `R0075` is not excluded (`AI-1351`, Medium, composed from `AI-1094` and `AI-350`).

First-game simulation results that reach this machine: the passes of one pursuit sub-tick (`AI-1351`, Medium); a Building whose damage reaches its HP is not freed in the two bodies read and changes only `+0x42` in the strike body (`UNIT-258`, High / Medium); no play-time Building construction route was found in the sites censused (`UNIT-259`, Medium / Unknown); the dead-list container word has one writer found (`UNIT-260`, Medium); a placed unit with its own start cell is placed at radius 0 (`MISSION-115`, Medium); for Human units built from a Humans row, protection keys 20..25 add with a floor at 0 after each add in order weapon, shield, armor 2..9 (`ITEM-349`, Medium).

A map's building caster is made only for an entry whose cell is not 0,0. It takes its position from the Building, and the release at HP 0 (`UNIT-258`) removes it from the list. The AI pass searches and casts from the entry's cell, not from the Building (`ALM-362`, `SAV-1860`).

In one EN run the server sends came before the dequeues in 1 525 of 1 543 sub-ticks, and in 184 of 185 with the driver
logged the unit drivers came last; a new action's first driver phase was 0 in 40 of 40 changes (ANIM-323).
The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

Picker B's north/south arm divides dx by dy with no zero test, so coincident centres divide 0 by 0; only the east/west arm replaces a zero divisor (AI-1357).

First-game server-thread launcher: `R0456` has no rel8 entry and no fall-through, so with the whole-file scans no encoded reference reaches it; the group pass runs once per 16 counter values on `R0147` unless a computed address starts the thread (`AI-1380`, High / Medium).

First-game Stand Ground scorer distance: `R0252` takes max(abs dx, abs dy) of the two stored cell words `+2` (`R0167` on word `+2` of each Position object); no footprint term (`AI-1382`, High). That this word is the top-left anchor is the convention of `MOVE-196` (High / Medium), not read in `AI-1382`.

First-game Sack cell-record slot at SAVE: the cell-record serializer `R1521` writes the 52-byte payload raw, so slot `+0x10` is saved as the Sack live address for world-made and authored Sacks (`MOVE-338`, High / Medium).

In EN runs of mission 10 the Sack slot held the live address at mission start and after a drop; LOAD kept the Sack ids
and stored new addresses (MOVE-436).

First-game withdrawal list, for a unit with an invisible hero at ring 3 and groupmates of the same Player: the Withdraw test lists the 5 by 5 square around the unit, the hero lies outside it and the forced diagonal relation 2 drops the groupmates; no pursuit end named in the six sites of `AI-POST-097` re-anchors the post (`AI-1383`, High / Medium).

In one EN run two orc archers at or below their Withdraw threshold, with other actors in ring 2 and an Invisible mage
as target, had an empty Withdraw list after the filter in 59 of 59 tests, and stayed (AI-1535).

## Bodies, scroll orders, flee stores, near searches and the AI-pass route

- No direct call from the teardown `R0208..L22200` or the decay `R0867` unlinks a dead actor; the world step
  `R0427` unlinks an actor with `+0x54 = 0x10` at `L01926` (AI-719), and in the same pass appends it to
  the dead list at `L01927` (MISSION-185). A Load click over a live session (a live server and screen bit 0) empties the list
  in `R0826` before the file is read, and the LOAD arm refills it (AI-1361, AI-1176, AI-653).
- The direct calls of the teardown from `L04740` to its return include no cell, slot, claim, plane or on-map-list
  routine; callees and virtual targets are unread, so that the claim bits and later slots stay set after an early
  release is Medium (MOVE-332, MOVE-309).
- A Stand Ground setter that replaces pending row 8 or 9 leaves the scroll item in `actor+0x68` and its Spell in order `+0x30`; `actor+0x44` is already 0,
  since the cast setter emptied it (SAV-1545 as amended). On the player's path the dispatcher helper `R0014` runs first and may clear `+0x64` and `+0x68` (AI-1360 as amended, AI-351).
  One EN run read `+0x44` = 0 on the approach (AI-1360).
  In five ROM1 saves the same four mages of another Player hold nonzero `+0x44` keys. The local player's cast orders cannot select them. An earlier LOAD explains their keys (Medium, SAV-1545 as amended).
- The near search aimed at a cell whose dynamic plane byte meets the mover mask (the equivalence with terrain closure
  is Medium, AI-943) never labels it; picker A returns the least-labelled cell of the first ring 1..7 holding a label,
  else no route is built (AI-1362).
- The nine register-valued stores to `ord+0x50` left unresolved store 0 in the ten windows read, if callees keep `ebx`
  and `edi` (AI-1363, AI-851). The Wimpy and Withdraw flee routines hold no store with displacement 0x50 in the zones
  searched; their callees are unread (AI-1364).
- In EN runs a new single-player mission and a loaded one had mode word `+0x6bc` 2 and ticked through `R0454`; the
  other loops had 0 hits in the logged spans. Network sessions are Unknown (AI-1533).
- Every route found that runs the group tail is the counter route `R0147`; the nine stores of the session mode
  `+0x6bc` are listed, and the value is 2 in a new or loaded campaign, 0 for a network client,
  1 for a host that plays and 3 for a server (AI-1365, MENU-256; Medium for the session names).
  A save asked for in a mode other than 2 writes no local file: it goes to the server as message 0x07 with the file name (SESSION-391).
  By this value the mission menu disables Save in phases 0 and 1 and offers Load only in phase 2; its Game Options button
  works in every phase (MISSION-183). A mission start outside phase 2 sets speed position 4. (MENU-376)
  In phases 0 and 1 the game steps go on behind the open menu (MENU-390, Medium in play).
  Keypad plus and minus without Ctrl step the speed only when the value is 2; Ctrl with either switches the unlimited
  loop in any mode (SESS-556, High / Medium).

## Divergence set rom1-ai-3 findings (first game)

- The executor is entered from the actor tick only. In the rows read whole one pass makes one turn call through its
  pending row's callee and one more through the tail when `mover+0x98` is set; each call stores its own desired byte,
  so a later target overwrites the earlier one (AI-1450).
- In one EN run a hero's executor was entered exactly once per sub-tick and its turn at most once, also in the
  sub-ticks in which a command replaced the running order (AI-1531).
- Opcode 0x19 stores state 3 with a Building pointer as with an actor. State 3 compares Building `+0x54`, zero after
  construction (later writers not censused), with 0x10 and then stores pending 5 with the Building (AI-1451).
- In one EN run two heroes kept their attack order on a Building for 970 sub-ticks after its health word was poked to
  0; its `+0x54` stayed 0. The orders were set by pokes (AI-1532).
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
  In a new game the first drawable the client registers is the player's own primary hero. (ANIM-259)
- Message lines wrap strictly at the rectangle width and keep an over-wide word whole; by MENU-238 and MENU-241 they
  paint before the map view's children (ANIM-260). Their clip is the map view, (0, 0) to (W-160, H): a long line covers the 16-px strip and stops at the panel (MENU-238). In town the lines are kept but neither drawn nor aged
  (SESS-247, Medium).
- The spawner's authored defence, absorption and protection words stand until a Human's next derive resets them (for the Lord of mission 151 it ran within 11 sub-ticks, UNIT-389) (UNIT-321). The clause of UNIT-321 that skills lie outside that
  derive is retracted: it overwrites them (UNIT-352). `+0xbe` and `+0xc0` are stored as words, from nonzero bytes only
  (UNIT-323).
- In EN runs of mission 151 the scripted Lord (unit 205) had its authored absorption 240 and protections 100 up to the
  first effect applied to it, which ran the Human derive; by sub-tick 11 they read 0 and 8 (UNIT-389). A SAVE and its LOAD keep these (UNIT-997).
- The use and fountain arms take the first Building in list order within two cells, by max(abs dx, abs dy), of the
  actor's cell, shifted by (-1, -1) for the use arm (UNIT-322).

Second-game cross-reference, not evidence for this page: a dead hero gets a new empty bag after the old one is dropped as a sack in the death call, or lost where the cell refuses the sack (EN, R2-ENGINE-5075, High), and a companion that joins in an inn has no cell until the party placement at mission entry (EN, R2-ENGINE-5082 [+0x50 of a companion partially retracted, R2-ENGINE-5854], Medium).

## Divergence set rom1-ai-4 findings (first game)

- Ten call sites found add an actor to the world list, always at the tail: load, join, party record, map spawner,
  `.ini` groups, returns to the map, summons and side fill. No other add was found (Medium) (AI-1470).
- Group arms 1, 2, 3 and 5 reissue a pursuit through a branch that stores order fields only. The static route, its end
  cell and the remembered victim stay, and the next pass outside the stop distance goes on with that route; computer
  mages are Medium. Two other branches choose a target themselves and may release the claimed cell (AI-1471).
- In one EN run a group pass during a pursuit of an unchanged victim left the pursuer's route fields unchanged in 352
  of 352 member passes, 16 sub-ticks apart; in 9 of them pending kind 5 became 1 (AI-1530).
- Map load lists players in type-5 record order with the record ordinal as id, except that record 1 can reuse a sole
  existing player. The script group map is read only at four sites of the script binder (Medium) (AI-1472).
  In single player that reused player keeps its Diary across the town and into the next mission (Medium) (UNIT-417).
- The group Move arm does not test for an unwritten member cell: it is 0, cell (0,0), and the walk is reissued to it.
  Whether play reaches this is Unknown (AI-1473).
- Cell traps fire from the footprint occupy for ground domains, on crossings, placement, relocation and teleporter
  arrival; how often is Unknown (MOVE-404).
- In one EN run of mission 10 the entry trap was hit three times in 3 903 sub-ticks, each time by the walking hero on
  a trap cell; no other unit set one off (MOVE-434).
- A walk keys its stored route by goal cell and a pursuit by victim, both compared only at cell centres outside the
  stop distance. A crossing frees only the near list (MOVE-405).
- In one EN run a Guard member walked back to its post with a new route while its pursuit key still named the lost
  victim; on meeting him again the key was cleared for one sub-tick and a new route built (MOVE-435). If it meets him before the home list is empty, it goes on along the home list first (Medium: no reset between).
- A step claims the next footprint before the turn starts and without testing a rival. A reset at a cell centre clears
  the claim outside the current footprint and the turn (MOVE-406). Two claims on one cell end in an overlap (MOVE-618).
- In one EN run, with creatures moved by memory edits, each logged hit of the next-footprint test for a size-2 walker
  gave verdict 0 and a new search; in 475 of 600 the tested cell was 0, in 125 the next footprint overlapped the
  walker's own; no two units overlapped in 462 crossings of size-2 units (MOVE-438). Two units on one claimed cell: MOVE-618.
- Of two men ordered to one free next cell in one stop of the clock the first in the list gets it, also when he must turn (the second never faced the cell); the other stays and asks every 16 sub-ticks (MOVE-645, High / Medium).
- The constructors store 0 at the General resistance byte (UNIT-331). Attack types 6 to 9 would read past the six
  resistance bytes; no shipped weapon has one (UNIT-332).
- A hero built without its Humans row is shown as a fighter figure of the chosen sex, drawn from worn items; no store
  to actor `+0x0c` was found (Medium) (UNIT-333).
- A cell has one area layer slot per spell, so a repeated landing replaces its own slot; in the per-cell paint the
  conflict rule runs after the store (MAGIC-808).
- In one EN run a second Poison Cloud on the same cells replaced the first in its slot, the count stayed 1, and the
  cell ended with the second cloud (MAGIC-838).
- Protection from Fire on a plain creature leaves its Fire Arrow resistance unchanged, before a save and after a load
  (Medium) (MAGIC-809).
- In one EN run Protection from Fire on a plain creature left its Fire resistance word at 0 before a save and after a
  load; only the modifier word `+0x104` took the 50; damage was not measured (MAGIC-839).

## Structures at HP 0 (first game)

- No destruction at HP 0 was found on the paths read. The phase-12 walker itself tests no HP; it calls slot `+0x14` of
  every structure, whose bodies were not read for this. The container's one delete path is its teardown drain
  `L22541`, and only the Building destructor releases the footprint. No detach of an order's target was found; a
  delete through a computed slot is outside the census (UNIT-341).
- The same walk serves fountains. For Building and Tavern slot `+0x14` is `R0538`; a fountain regains one charge when the
  saved full-tick counter is a multiple of 60, once per 960 sub-ticks (UNIT-558).
- LOAD appends each saved Building without a placement call; the same walk then serves it, and its destructor takes its
  footprint off the map if there is one (Medium for further services) (UNIT-560).

## Command, step and shot timing (first game)

- A command drained in a sub-tick reaches the actor walk of the same sub-tick; the group pass sees it 1 to 16 sub-ticks
  later (SESS-283).
- At each cell centre the step empties the dynamic route. In the bodies read only a cell record of type 0x1a ends the walk
  (calls below them: Medium) (UNIT-557).
- Of the saved start fields the tail of the Guard arm reads only the post `ord+0x00`; a zero post orders an idle member to
  cell 0,0 (SAV-1843). Restored alone, only the post keeps the witch in place.
- A projectile whose target id is gone keeps its last aim and runs out its step count without a fault; 13 effect pictures
  stay in place. The server strike does nothing to a target with no owner (Medium, not run) (UNIT-559).

## Candidate order of the sight builder (first game)

- `R0114` walks the on-map actor list from head to tail and appends each actor whose own cell is seen, so candidates
  keep list order, not cell order. The filter `R0021` keeps that order (AI-1490).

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
  domain-1 transit started later in that sub-tick reads it, divided by 4 while a layer stands (MOVE-426). The
  cost under a layer is rebuilt from the value the cell record copied when it was made, so a later write into the plane
  does not last (SAV-1820).
- The map-wide visibility clear calls the stamp slot of every drawable, structures included; a structure is stamped
  under two guards, the owner row's bit 3 and a nonzero sight word (ANIM-289).
- A placed Human is derived again by load change, weapon change, revive, training, effects and list walks over its
  Player's units, and by skill gain only with a class word in 0x21..0x3f (UNIT-351). The derive replaces all five
  authored skill words with the base words; for that class an experience call before it does the same (UNIT-352).

## Campaign set rom1-campaign-1 findings (first game)

- The turn and script trace dwords of the server block `+0x118` start at 0. The debug console flips them, and a LOAD
  copies all 400 saved bytes over them, so a save can carry tracing on. No read of dwords 2 to 99 was found (Medium)
  (TRIG-216).
- In the reacquire pick `R0004` the relation, invisibility and dead-body tests follow the whole nearest pass. A nearer
  invisible, non-hostile or dead body has then already kept out every farther candidate met after it (UNIT-439, AI-360).

Second-game cross-reference, not evidence for this page: application mode 3 is a server-only process and mode 0 a joined client; the last-write time that the character writer's gate reads is 0 before the first write (R2-ENGINE-5220, EN, High / Medium; amends R2-ENGINE-3729 and corrects the partially retracted R2-ENGINE-5011). Its New Character file stores the chosen face at A +0x2d (R2-ENGINE-5226, High / Medium / Unknown).

Second-game cross-reference, not evidence for this page: in the second game a character write within 15000 ms of the last one is dropped and not made up later; the hero's death and the player's removal have no time test (R2-ENGINE-5285, High / Medium; amends R2-ENGINE-3729).

## Divergence set rom1-saves-2 findings (first game)

- An unfinished book cast keeps its Spell in `actor+0x64` through recovery, a new player order and a death. A scroll release and
  a death in a scroll's wind-up store 0. The cut routine `R1380` also stores 0 and completion 1 and leaves the order's
  progress byte; only two restore sequences call it. A scroll's Spell is lost by a SAVE (Medium) (SAV-1771).
  LOAD of a save made in a scroll's wind-up ends the program at the end of the countdown (Medium in play). (SAV-1771)
- The countdown byte `actor+0x6c` falls by 1 per actor tick, at one place in the wind-up and another in the recovery;
  completion becomes 1 when the recovery ends. LOAD tests neither byte (SAV-1773).
- LOAD restores action, phase, target, cell, Spell, countdown and order of a book cast. Saved in its wind-up it counts on to
  its release; saved earlier it starts from its order fields (both Medium) (SAV-1807).
- In one EN run a fireball saved with raised arms was released after LOAD at the counter of the unbroken run; one
  saved before the raise turned and raised at the same counters and ended one sub-tick earlier (SAV-1880, Medium).
- A Human record stores the four primary statistics after modifiers; the item and effect dispatcher keeps the lasting
  part of each change in the bytes `+0xd4..+0xd7` (SAV-1774).
- The Sack message sends the frame byte as the truncated decimal logarithm of the value: 0 for 0 to 9, then one more per
  power of ten, at most 5 at the client. Value 0 relies on a masked processor exception (Medium) (SESSION-211).
- In one EN run a sack whose value had been set to 0 in memory was sent with frame byte 0; values 14 to 1064 gave 1 to
  3 (SESS-311, High for the bytes). A document dropped alone made a sack of value -1 with byte 0 (SESS-319, ITEM-320).
- Roam redraws its direction with no count limit. A playable rectangle that holds none of the eight cells 20 away from
  the post makes the draw loop endless. No serializer read here writes the generator state; LOAD seeds it again when
  it builds a new manager (Medium) (SESSION-212, AI-ROAM-025).
- Light and Darkness areas attach a timed Effect (Medium) to each actor they reach; it lowers a plain Unit's sight for Light and
  a Humanoid's for Darkness. No saved or played witness is known (UNIT-404).
- A departed actor has no mover search while off the map and searches again after its return. A body healed above 0 before teardown gets the
  stand order and searches again; a torn-down body does not in a campaign (Medium) (UNIT-581). A network hero comes back with action 0 and full health and mana, and his ticks resume.
- The AI driver calls `R1139` once per pass. It walks the VirtualCaster list; each caster casts at one actor picked within its
  range byte of its payload cell X, Y. No other reference to a caster was found (Medium) (SAV-1860).
- An actor saved in Groups of two Players ends LOAD in the later Player's Group and stands twice in the world list, so its
  slot runs twice in one pass (Medium) (SAV-1855).

Second-game cross-reference, not evidence for this page: a party Group's number +0x1c is not set by the Group constructor (R2-ENGINE-5406,
High / Medium), the campaign save blocks are written in mode 2 only (R2-ENGINE-5401, High / Medium), and the RU inn gate runs the town
person producer in mode 2 only (R2-ENGINE-5403, High).

Second-game cross-reference, not evidence for this page: the second game does not save the cost plane, so a cell under a loaded
cloud holds the plain cost, without the factor 4, until its first refresh (Medium; R2-ENGINE-5341, High / Medium). The refresh works on
the cell that the entry's own key names, not on the key it is found by (R2-ENGINE-5343, High / Medium).

Second-game cross-reference, not evidence for this page: in the EN second game the word Session +0x74, stored by init from the mode, is
stored again by the map build of a fresh start as (map header dword 0x84 above 1), so after a fresh start the header decides it; a campaign LOAD
builds no map and keeps init's store (R2-ENGINE-5434, High in EN; amends R2-ENGINE-296 and R2-ENGINE-3708). In both second-game roots bytes 0..127 of a script trigger have no reader in the code found (R2-ENGINE-5437, High / Medium).

- Health, stage, timer and stamp of a dead body come from its record at LOAD; the first decay pass then sets the stage from
  health when health, after that pass's own drop, is below -10; a stored health below -10000 is left alone (SAV-1837).

## Client session word and map view hits (first game)

- Bit 9 of `+0x3dc` belongs to the statistics page: its opening sets the bit and its close clears it (MENU-341).
- The map view hits registered unit and structure rectangles, last registered first, and reads no picture pixel. A
  selection box takes an object when it covers more than half of its rectangle (ANIM-387).
- In one EN run with a still party the damage rectangle covered the seen part of the view with Animation on and was
  empty with it off (ANIM-482, Medium).
- The word wrapper of the message lines breaks a line only at a space; there is no discretionary hyphen (TEXT-231).

## Escort end, distances, swing counter and map rows (first game)

- An escort whose subject has action 0x10 is stood down on its first group pass: command state 0xc, post word = own cell, pending 0, subject pointer kept, then an acquisition in the same call (AI-1538, High / Medium). If the subject is not in the save, the first pass reads the stale address without a test; a killed subject is in the save.
- The strike distance `R0247` is called only by the strike; targeting, the gate, the pursuit walk and the score use the edge gap `R0036`; the 14 calls of the cell distance `R0162` lie in group and order routines (AI-1539, High / Medium).
- The death of a hostile does not end an explicit Retreat: each pass counts the living hostiles again, and with none it runs the acquisition (AI-1541, High / Medium; Medium in play).
- The unit builder adds rows in list order and skips a null row, an unknown owner, a computer owner while session `+0x11c` is set, a built word `+0xe` of 0 and a refused placement (AI-1542, High / Medium).
- An invisible attacker's swing ends its invisibility at the next effect tick for a Building with an owner and leaves it for one without; the building strike has no effect walk, and that the blow changes nothing is Medium (MAGIC-842, High / Medium).
- Structure use: order 0x24 tests no class of the target. The use arm ignores the ordered Building and takes the first of the list within 2 of the cell one left of and above the actor; only the fountain lookup measures from the actor. One use can toggle a switch and also draw on a fountain (Medium). Afterwards the command state is 0xc (UNIT-547, High / Medium).

## Second-game cross-reference (not evidence for this page)

- The type-10 pass runs only inside the map build, for non-empty groups of owners with +0x2c set, when map dword 0x84 exceeds 1; a root map takes that route at a host start and no LOAD was found to reach it (R2-ENGINE-5466, High / Medium; amends R2-ENGINE-509 and R2-ENGINE-1816).

## Divergence set rom1-saves-3 findings (first game)

- None of the pursuit callees `AI-350` left unread writes the order's stage, victim or progress (Medium, direct calls to
  depth 6); the approach stores progress 3 when the actor is off a cell centre. The pursuit pass is not reached while
  progress is nonzero (UNIT-427, AI-350).
- An effect's owner pointer survives its caster's death and names an object still allocated on the dead list; that no
  routine clears it is Medium (SAV-1787, MAGIC-454). The mission end ends every effect on the party, so a dismissed mage leaves none in force (MAGIC-1100).
- A saved order's dword `+0x60` arms nothing by itself; it makes a cast order of kind 8 or 9 repeat (Medium) (SAV-1786).
- No live reader of mover `+0x72` was found (Medium); the transit start reads speed and cost itself (UNIT-429, MOVE-240).
- The regeneration stamp is set by turns, steps, swing starts and cast starts and is not reset by a cancel; a cast stamps the
  clock alone, the others add a duration (UNIT-430, UNIT-535, AI-561). That clock is the number of the running sub-tick,
  raised before the actor pass (UNIT-661).
- The mission pack takes an item on the first mouse move with the left button held, not on the press (MENU-460). So gold comes into
  hand only after a mouse move over its cell (MENU-438). A pack item released on panel 5 or 6 comes back with the next change of the pack.
  The Ghost loses the gold on Water only when his id lies in the first hash bucket (2..15, 272..287); otherwise the hero stays primary and the second key returns the gold. (MENU-438)
- A worn item is lifted off the figure the same way, with no distance test, unless the lift refuses (TOWN-774).
- In a process that owns the simulation the first executor call after a LOAD comes from the first sub-tick's actor walk
  (SESSION-223).
- The occupy call runs at placement, teleport, script relocation and once per cell entry, not once per step
  (UNIT-428).
- A cell-record key that LOAD cannot map stays as the saved nonzero number (SAV-1788).

A city-hired ROM1 Human's first SAVE has constructor zeros in the mover's motion words, no Diary, and, at Medium, allocator residue in Token `+0x08`, Position `+0x06`, actor `+0x6c`, `+0xbc`, `+0x12a` (SAV-1785, High / Medium).

## Mage support casts, scrolls, sight below zero and the dead hero

- A computer mage's draw reads only the mana cost and the Defensive byte. Control Spirit drawn at a victim without a corpse of kind 2 on its cell does nothing, and Teleport drawn at an own ground unit normally fails on the occupied cell; the mana is spent (outcomes Medium) (MAGIC-852, High / Medium).
- A computer mage's support routine has no Shield arm. In it Shield comes only from the draw at full mana, one draw per idle member and full tick from the Group walk (Medium), and reaches the mage only when it is itself the drawn unit. A class spell slot can also aim Shield at the caster (AI-1558, High / Medium).
- A scroll leaves the pack at use and is destroyed at the wind-up's end. Death during the wind-up clears the action before the return helper runs, so the scroll goes back into the dead caster's pack, also after the rays of Prismatic Spray were applied (outcome in play Medium) (MAGIC-853, High / Medium).
- The book getter tests no receiver, so a null book reads address 0xC and faults (Medium for the unmapped page). Every live writer of the mage bit read also stores a book; only a failed allocation or a changed save separates them (MAGIC-854, High / Medium).
- A sight byte that wrapped below 0 gives the server stamp a budget for all 19 rings, while the owner's client reads the word as negative and uncovers nothing on level ground (Medium for the outcome in play) (AI-1560, High / Medium). The center gets no exception for a negative seed. A previously explored tile can keep bit 15.
- The Heal list never holds a Dragon (movement type 3), so of a wounded allied Dragon and a wounded allied ground unit in range the ground unit is healed. The list's filter keeps units of every Player that is not hostile, but drops an invisible one that no unit of the mage's group has within its detection byte (AI-1561, High / Medium).
- The Heal list never holds a Dragon (movement type 3), so of a wounded allied Dragon and a wounded allied ground unit in range the ground unit is healed. The list's filter drops an invisible ally that no unit of the mage's group has within its command byte `+0x71` (R2-ENGINE-5487, High / Medium).

A ROM2 EN item stack is stored whole: a session save writes quantity +0x42 as a 16-bit word; a character or network record writes 0..63 in the flag byte and more as 16 bits; 15 bounds only an enchanted item's effect units (R2-ENGINE-5287, High / Medium).

## Saved timer, player key and victims (first game)

- The session's 48 bytes at `+0x08` are the performance timer of the step, and `+0xa4c` counts timing passes. No unit, order or
  group field read here takes them. LOAD restores them; a saved divisor of 0 (session `+0x28`) would fault the order routine (SAV-1078). The head word after the player list is the
  highest Player key plus 1, the key given to a player registered when 1..31 are taken (SAV-1868, High / Medium).
- The queued victim (order `+0x0c`) and the active victim (`+0x5c`) are separate saved words; they differ in 80 of 1,274 actor records of 31
  original files. LOAD clears an active word that names no record, and a dead body keeps its saved queued word (SAV-1867, partially retracted;
  SAV-1837).
  In these files every active word names a record; 41 queued words of dead actors and 1 of a living one name none (SAV-1903).
- In 31 original-authored files 6 living actors are inside a strike (action 3, progress 1, phase 0, 5 or 7) and none is inside a cast. LOAD
  keeps these scalars as stored; that the strike goes on where it stood is Medium (SAV-1869).

Second game: the sell button sends nothing for a total of 0 (R2-ENGINE-5507); a Russian word in a script message picks its own glyphs only
as code page 866 bytes in the RU client (R2-ENGINE-5505, Medium).

First-game structures that cast (type-9 entries with a building id):

- Side. The pass reads bit 0 of the relation cell [structure owner][unit owner] at every cast. A spell row with Defensive 1 goes to units
  with the bit 0 (own, allied, neutral); every other spell goes to units with the bit 1. The hero's units have no rule of their own
  (AI-1578, which amends AI-797).
- Time. Each entry casts once in every pass that finds a target, one pass per 16 sub-ticks of the world step. The entries go in map-file
  order. Each makes one target draw per pass, with no candidate too; a cast draws once more before the next entry (AI-1579, High / Medium).
  In EN runs one, two and four entries cast in every pass, 16 sub-ticks apart, in file order, a body with health below 0 included
  (AI-1579, AI-1580).
- Candidates. Every actor of the right side within the range byte but the invisible: fliers, summoned units and bodies not yet torn down
  included. The larger axis distance from the entry's cell counts, the range included. They stand in world-list order. Fog, walls and
  height are not tested (AI-1580, High / Medium).
- Strength. Power is min(payload byte 1, 100). No mana is spent (MAGIC-862, High / Medium). Fire Sacrifice of such a caster
  deals 30 to 30 + power before resistance (MAGIC-873, High / Medium). The installed entries by spell and side are MAGIC-863;
  three EN entries hold Prismatic Spray, whose ownerless cast faults at the owner read (MAGIC-241, Medium; seen once on
  mission 120 with the spell written in memory). A living ground unit on the body refuses the raised unit, so nothing is raised and the null owner is not read. The structure casters of the EN Horror.alm take this path when a hostile unit enters their range. The three Prismatic Spray casters of the EN Horror.alm end the program when a hostile unit comes into range.
- End. A hit whose damage less 5 reaches the structure's health releases its casters. Health 0 stored by a script does not. No other end was
  found (Medium) (UNIT-616, High / Medium).
- LOAD builds no caster and the list is empty after it, so such a structure casts no more; two EN runs show it (UNIT-615, which amends
  SAV-1439, SAV-1458 (partially retracted) and ALM-362).
- The pass runs only in the process that owns the server. No script action was found that adds or removes a caster (Medium)
  (AI-1581). The client gets the cast message of ANIM-491 and draws the shot with no fog test, under the shroud
  (ANIM-525, High / Medium).

Second game, cross-reference and not evidence for this page:
The Drop Gold window reads its text as a decimal number with fraction and exponent, clamps it to 0..purse and drops the fraction; what a text without a digit gives is Unknown (R2-ENGINE-5550, High / Unknown).
A gold drag starts at a purse of 0 or below too, with 0 or the negative sum in the hand; the amount window opens only on a double click (Medium) with a purse above 0, never by Shift (R2-ENGINE-5557).
On a networked map the death call of a hero sends the sack, if one is made, and then the health; the two lines normally come with that health record (Medium). The return waits for Space, and the sack stays until a pickup (Medium) (R2-ENGINE-5559, High / Medium, amending R2-ENGINE-5075).
Second game: in the shop a gold drag takes 1, with Shift all, at any purse, and opens no amount window (R2-ENGINE-5586, amending R2-ENGINE-5557). Map-object value v draws row v - 1 of the object registry (R2-ENGINE-5587, amending R2-ENGINE-2291).
Second game: a drag on the mission strip has no distance test and takes one unit, with Shift all (R2-ENGINE-5670); the hero panel serves one selected human-class unit, hero or not (R2-ENGINE-5671, partially retracted: hired men have other classes). A double click on the strip (Medium) drinks a potion, starts the aiming of a scroll or uses up a book; no town test was read (R2-ENGINE-5672). The own minimap mark keeps the colour of the join until a LOAD or Restart (R2-ENGINE-5673, Medium for the order and for the field's writers).

Second game: list +0xa88 holds the candidates with health below 1, moved out of +0xa68 in its order (R2-ENGINE-5718, High / Medium).
Second game: casting buildings walk the world unit list from its head, in the order units were placed, and draw one of the units in range at random (R2-ENGINE-5720, High / Medium, amending R2-ENGINE-1560).

Second game, common set 2:

- Before its first stamp a loaded unit's +0xc8 and +0xcc hold what the heap left (Medium), so its first centred update after a projected frame stamps if the owner gate passes and +0x10a is not 0, as a rule before the 32nd tick; the refresh counter is not reset by a LOAD (EN) (R2-ENGINE-5731, Medium, amending R2-ENGINE-2832).
- Map objects are drawn from the view plus a margin with no map test: at most cells x 4..W-5 and y 4..H-1 while the scroll set the origin; a LOAD stores the saved origin without that limit (EN; reach after it Medium) (R2-ENGINE-5732, High / Medium).
- Shop shelf: a whole item taken leaves an empty record at its index and an empty cell; later items stay. The hero row and the deal table close the gap (R2-ENGINE-5740, High).
- Drop Gold sets only its text `0` at each opening; the caret stays where it was and focus moves on by one control. Held gold released on the map goes to the first selected unit's cell, or to that of a human-class unit under the pointer within 2 cells (R2-ENGINE-5742, High / Medium).
- When the first selected unit is deselected with an item in the hand, the item goes back into the mission strip at the first shown cell, or to an equal stack (R2-ENGINE-5743, High).
- The mission strip shows the pack of the one selected unit with the human bit (types 0x20..0x3f); otherwise it draws main.txt row 0x33. Hires 1..7 have other types and get the text, and the hero panel does not serve them (R2-ENGINE-5754, High / Medium, amending R2-ENGINE-5671, partially retracted: hired men have other classes).

## Queued victim, cast message and gold in hand (first game)

- The executor `R0016` copies the queued victim (order `+0x0c`) into the active one (`+0x5c`) only at progress 0, when the
  victim is in reach (pending 5 and 6; pending 2 tests nothing). So a swing ends on its old victim. After a failed route
  search the tail replaces the queued victim by its own pick and in reach installs that pick at once; in play that does not meet a
  running strike (AI-1600, Medium). LOAD keeps both words if both victims are in the file (UNIT-625, High / Unknown).
- A scroll, a mage's weapon spell and a book spell send the client cast message, once admitted, in the first update of the cast
  action, before the wind-up. A fighter's weapon spell reaches none of the three cast senders (UNIT-626, High).
- With gold in hand, clearing the selected flag of the primary unit returns the gold. Shift+digit and key E leave it set, so a raised
  Ghost that precedes the hero in the map walk can become the sole selected unit with the gold still in hand. The release then
  sends the Ghost's cell; on blocked ground the gold is lost (MENU-438, MENU-321, Medium: read statically, not seen). In an EN run
  with the hero's own cell made to refuse by a memory write the purse was debited and no sack came (MENU-438).
- In EN runs a 2x2 troll whose victim could not be reached went back to the unit beside it within 13 sub-ticks when the victim had
  been written in memory. With no unit in reach it kept the victim and stood, trying again in every pass of 16 sub-ticks (cells barred
  by memory writes). In one unwritten stretch of 480 sub-ticks it kept an unreached victim with two other units near (UNIT-637, Medium). Reacquisition tests raw distance before filtering and ranks survivors by facing. Reach alone does not ensure replacement.

## Attack orders, dead victims and bodies (first game)

- Pending order 2 (strike at once, no reach test) has one store, in a routine with no found caller. No player, script or computer action
  was found to give it, and no actor of 31 original-authored saves holds it. A loaded one would strike again after every strike
  (AI-1598, High / Medium).
- A structure victim. The queued victim (order `+0x0c`) and the active one (`+0x5c`) hold the Building's object address, as for a unit, with no
  mark of the kind. The strike asks the object's class through its virtual slots and lowers `Building+0x42`. SAVE writes both words; LOAD
  binds Buildings before it maps the words, so both should survive (UNIT-649, Medium). The use order 0x24 has its own word, order `+0x68`. After a LOAD both words name the Building, the swing goes on, and the first strike lands.
- A dead victim. No found routine clears the attackers' words at the death, at the teardown or when the body leaves the map. The active word
  keeps the address of the object, which stays on the dead list. The queued one lasts until the next order. At the attacker's next policy pass a queued
  victim with action 0x10 puts it in command state 0xc with pending 0 (AI-1599, High / Medium).
- The failure tail of a refused route does not meet a strike of the same unit in play: the mover flag `+0x98` is set only at progress 0 and
  cleared in the same pass. If a save holds it nonzero, the picker replaces the victim, and in reach the running swing lands on the new
  one with phase and countdown kept (AI-1600, High / Medium).
- Who reads which word. Queued: script check 9 (only at pending 5, else 0), the policy, the executor, the picker. Active: the action body,
  message 0x72. In the unit card and the pointer no read of either was found (Medium). The group's choice is order `+0x20` (AI-1601, High / Medium).
- A body. At health 0 or less stage 1 starts a countdown; below 0 health falls by 1 every 4th full tick. With the countdown out and health at -10 or
  less the body is torn down. Then it loses 1 per 2 full ticks (Medium): stage 2 below -10, 3 below -20, 4 below -40, 5 below -600 with health -10001 and id 0.
  Stage 5 deletes nothing. A loaded stage 1 at -601 to -10000 goes to stage 5 after its countdown (the primary hero first to stage 4,
  then on by the same decay), a loaded stage 4 at -601 to -10000 at the first dead-list walk (UNIT-650, High / Medium).
- A script or structure cast at a body acts as at a living unit (Medium). Heal needs health above -10, Drain Life takes no more than health + 10, and
  Control Spirit needs a stage 2 body on the cell (MAGIC-872, High / Medium).

- Second game: the RU hit hook and its server twin have five call sites with equal tests: resolver and area record need both owners and a session gate, point effect and Drain Life only owners, the Prismatic list nothing; the EN resolver site has no session gate (R2-ENGINE-5611, High / Medium).
- Second game: on the RU server in game types 1 and 2 a picked-up Protection, Bless, Shield, Haste or Invisibility scroll casts its spell at power 50 (SuperScroll 100) on the picker, and a scroll of another name stays an item; in type 2 the carrier of the enemy rune gets nothing, the enemy rune is taken by touch and the own one goes home (R2-ENGINE-5615, High / Medium, amending R2-ENGINE-4566).
- Second game: a walking client unit moves on every update and lands on the next cell's centre on the last; its projected offsets are those of the last projection, so the centre test passes one update after a frame that showed it there (Medium for the frame order) (R2-ENGINE-5619, High / Medium, amending R2-ENGINE-4398).
- Second game: the RU server's sack pass tries one SuperScroll sack for game types 1 to 3 below an eighth of half the map width, 1 pass in 21 (even draw: Medium), at a random cell 10 cells inside the map, and the cell can refuse it; type 0 tries a common sack below half the width (R2-ENGINE-5621, High / Medium, amending R2-ENGINE-4447).

## Heal range, order letters, scrolls and the diplomacy window (first game)

- Heal scans. Both scans gather units by covered cell in the square of the spell's Max Range around the caster's own cell, then drop hostile and unseen
  invisible ones. The edge gap of two footprints is not read. Fliers are not in the list (AI-1610, AI-1561, High / Medium).
- The starting hero is torn down by the same rule: 8 sub-ticks after the death sub-tick for a fighter, 12 for a mage, at health -10 or less. The full
  tick's reporter can set his health to -50 and send the loss message before that (UNIT-674, UNIT-214, High / Medium).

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
- Second game: no durability was found in items (Medium: byte +0x47 has no known use, copied pointers and worn armour were not followed): no field read is lowered in a fight or by a death (R2-ENGINE-5770, High / Medium, amending R2-ENGINE-5075, R2-ENGINE-2340, R2-ENGINE-1867; R2-ENGINE-5077).
- Second game: a network hero whose body was raised by a spell can still return (Medium: his object is never reused): the raise builds another unit and leaves the hero's health at -10001 (R2-ENGINE-5771, High / Medium).
- Second game: the session's sack pass goes from the oldest sack to the newest; SAVE and LOAD keep that order (R2-ENGINE-5773, High / Medium, amending R2-ENGINE-4446).
- Second game: a weapon spell of a fighter's strike sends no cast record and has no cast sound; as a spell only an area picture sounds (513 for Fire Ball; Medium) (R2-ENGINE-5774, High / Medium, amending R2-ENGINE-901).
- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).
- Second game: the client drops a strike record while the unit's picture still runs; nothing is queued (R2-ENGINE-5776, High / Medium).
- Second game: a local route search with no target, aimed at a cell closed by terrain, gives a route to the cheapest reached cell of the nearest ring of 1 to 7 cells round it, or none (R2-ENGINE-5791, High).
- Second game: for a unit larger than one cell the local search skips a neighbour when one cell of its square is closed in plane two, without a surcharge; a goal square held against the unit's mask stays unreached: a stand-in cell or no route (R2-ENGINE-5794, High / Medium).
- Second game: on the RU server a creature's blow gets no x4 of Bless in game types 1 and 2 (the x4 of a Bless caster's spell has no such test); Protections, Shield, Haste and Slow last power x 16 ticks there, and Teleport, Stone Curse and Invisibility spare a team's marked player in type 2 (R2-ENGINE-5799, High / Medium, amending R2-ENGINE-4263).
- Second game: when one press sends the book's record and then the scroll's, the unit casts once, from the scroll, without mana (Medium: both in one tick) (R2-ENGINE-5803, High / Medium, amending R2-ENGINE-4860).
- Second game: the shipped data gives an item at most 6 effect units, so the four bits of the record are never exceeded (Medium: sources taken to be complete) (R2-ENGINE-5805, High / Medium, amending R2-ENGINE-5287).
- Second game: the random sack of a network game holds 0 to 3 items of price 10 to 500 where the draw allows: weapon 40, armour 25, shield 15, scroll or book 20 per cent (Medium); only an empty one, 1 in 4, gets gold, 100 to 500; EN, the RU draws alike, its item constructor unread (R2-ENGINE-5809, High / Medium, amending R2-ENGINE-4446).
- Second game: the size-1 local search reads no word outside the band it clears; the ring search for a stand-in can meet words of an older search when the way is shorter than 24 cells (Medium) (R2-ENGINE-5797, High / Medium).
- Second game: a walk goal past the east or south edge is neither refused nor clamped: the route leads to the nearest reached cell or is empty, and the unit ends in order 0xc (Medium) (R2-ENGINE-5798, High / Medium).

- Second game: in the shop Shift is read at the first motion with the left button down, not at the press or the release: then the whole stack is taken, else one unit; a double click takes 1 (R2-ENGINE-5820, High).
- Second game: the mission pointer is chosen by screen edge, order mode, armed spell, Ctrl and Alt and the thing under it; orders 3, 7 and 8 act at once and set none (R2-ENGINE-5823, High / Medium, amending R2-ENGINE-1190, R2-ENGINE-1191, R2-ENGINE-4884; R2-ENGINE-5823 is partially retracted: not only a held item wins over the arrow).
- Second game: a spell lit in the open book shows the hand over a unit not at war when it is one of seven attack spells that need a unit; in the order mode Cast the spell's pointer shows over every unit and asks no key (R2-ENGINE-5823, High).
- Second game: a chosen unit that knows a spell or carries a scroll of one is enough for the pointer's spell branch; its two masks are gathered at each counting of the selection (R2-ENGINE-7719, High).

- Second game: the new campaign's hero holds 11 in +0x50 from his constructor until the entry into mission 10, where the party placement `L21260` leads to the store of 12 in `L24464`; Player +0x10 and +0x14 are the 64-bit performance counter read when the character is made (Medium) (R2-ENGINE-5850, High / Medium, amending R2-ENGINE-4103, R2-SESSION-599).
- Second game: after the map build a computer group's record holds the mean cell of all members in words +0 and +0x28 and the spread in bytes +0x2d and +0x38 (20 when it is below the AI limit, else as computed), +0x30 = 0; the admission's recount sets +0x45; the first group turn comes after the automatic save of the entry (R2-ENGINE-5851, High / Medium, amending R2-ENGINE-2393, R2-SESSION-343).
- Second game: a Building's word +0x0c is leftover memory: its read constructors and the map loader do not store it, SAVE writes it and LOAD reads it back; bytes 6 and 7 of the 12-byte position are leftover too and bytes 8 to 11 are the address of the map object of the process that wrote the file; no reader reached from a Building was found (Medium) (R2-ENGINE-5852, High / Medium, amending R2-ENGINE-4087, R2-ENGINE-674).
- Second game: a new campaign's hero before his first town save: position bytes 6 and 7 and unit byte +0x6c hold leftover memory, position dword 8 is 0, command +0x18 is 0, command +0xb4 to +0xb7 is a pointer to a list and the block ends there, word +0xa0 equals +0x9c (R2-ENGINE-5853, High / Medium, amending R2-ENGINE-2435).
- Second game: after a victory the kept party members hold 0 in +0x50, a companion newly made in a town 12, and only a hero who has entered no mission 11 (that no read routine stores 11 in a kept member after a victory is Medium); the next mission's placement stores 12 in all; the stamp +0x138 is kept while the session clock starts at 0 (R2-ENGINE-5854, High / Medium, amending R2-ENGINE-5082 [+0x50 of a companion partially retracted]).
- Second game: the multiplayer character page prints section E +0x10 as gold, +0 as Monsters Killed, +4 as Players Killed and +0xc as Died; nothing for the New Character row (R2-ENGINE-5858, High / Medium, amending R2-SESSION-517).
- Second game: Rename on the multiplayer character page edits the text after the bar in the row itself; the limit is the width (under 198 points), Enter stores, Escape drops, and an ending `:N` with N from 1 to 16 is cut and stored as a number (R2-ENGINE-5860, High / Medium, amending R2-ENGINE-3932).
- Second game: in the multiplayer character list the top and bottom pictures of the column do not move with the rows; they light only under the pointer when there is a row above or below; New Character is drawn in the common ink; when the pictures light is read in EN only (R2-ENGINE-5861, High).
- Second game: in teamplay of the RU server each team has a rune (Quest RuneF, Quest RuneA) that the server lays on the team's start cell; the enemy's one is no item for its carrier but a mark in the session: it refuses him the five scroll kinds, Teleport, Stone Curse and Invisibility, and scores `flagscore` for his team when the hero of the player in the carrier word, whichever unit took the rune (R2-ENGINE-6260), comes within 2 cells of his own start cell; the shipped `srv.cfg` leave `flagscore` unset, so 0 (Medium) (R2-ENGINE-5863, High / Medium, amending R2-ENGINE-5615, R2-ENGINE-4566).

## Commands and defence around a SAVE and a mission entry (first game)

- A SAVE writes no waiting command. The option values stand in the file at once, the actors' orders only after the next sub-tick. After a LOAD the three party commands come from the values the process already holds, not from the file: formation and retreat from the view, autohealing from the global `[L06258]` (SAV-1951, MENU-484, High / Medium, amended: MENU-693).
  After LOAD the units use the retreat level of before the LOAD, while Game Options shows the file's, until OK is pressed. (MENU-484)
- A town file holds the last mission's view options (SAV-1952, SAV-1470, High / Medium).
- First game: a town LOAD opens no map file for the stored map name and puts the saved view back untested. In town only the closing of an open spell book bounds the line, by the last loaded map; with none loaded it goes negative (SAV-2203, High / Medium).
- A mission entry sends the autohealing command, which derives every actor of the Player. Until then a hero who lay fallen at the victory keeps the halved defence unless an item, a load step, training or an effect derives him; Medium for no other derive (UNIT-709, High / Medium). The town save holds the halved value unless he carried an effect on a characteristic at the end. The settings panel confirmed in a town changes nothing: with no map running the server drops its commands (UNIT-709).
- The hire writes no Token `+0x08` of a Unit and the LOAD binder reads it as an id; that it holds allocator residue is Medium. The 24 saved units of row 26 agree with the hire constructor except in `+0x50`, read as the action clock (Medium); that they were hired is Medium (SAV-1953, SAV-1954, High / Medium).
  ROM1 EN and RU SAVE widens the hire byte `+0x14c` into `+0x148`. LOAD clears the byte for siege. Three mission 150 saves each hold 15 siege Units with type zero and 30 typed Humans, with both siege flags set (SAV-1954 as amended, SAV-2238).
  In three EN saves of mission 150 (original authorship Medium), 13 of the human Player's 15 siege units hold a nonzero number at Token `+0x08`, two of them 128, which a map unit holds too (SAV-1963, High / Medium).
- Gold held in the hand stays there through Escape and the F-keys, and the saved purse holds it (MENU-485, High / Medium).
  LOAD empties the hand: the message with the pack of an own hero deletes the held gold. (MENU-485)

## Domain byte, wide movers, unit numbers and lost scrolls (first game)

- The domain byte `+0x4a`. The constructor, the table row and LOAD set it. No writer in play was found, and no routine moves an actor between the ground and
  the air slot (AI-1622, High / Medium).
- A wide mover (side 2 and more). The near search tests the whole square at each neighbour and gives a blocked cell no label. The mover gets another step, or no
  route (Medium for the composed walk); then it stands, turns and searches again on the next pass (AI-1623, High / Medium).
- Script command 17, Roam. Its centre is the present cell of the first member in the list, with no test of health or map. A Group without members makes the arm
  read address 0x10. Actions and claims of the members are cleared, the pending order is kept (AI-1624, High / Medium).
- The unit number `+0x08`. The map spawner stores one; no store by another maker is known (Medium), so a made hero, a hired man and a summoned creature keep
  leftover memory (Medium): 0 in 33 saved records of made heroes. A person carried to the next map keeps his old number (UNIT-697, High / Medium).
  No trigger of a shipped campaign map names the number of a person carried to it (UNIT-735, High / Medium).
- The first minimap paint of a mission marks no object: no cell is in sight before the first map step (MENU-508, High / Medium).
- A dying body can come back above 0 health without a heal: poison with a protection above 100 adds health and does not reset the dying mark. Speed stays
  halved, and the kept order runs again (UNIT-699, High / Medium).
- A structure's drawable starts with animation phase 0 at mission start and after LOAD (UNIT-700, High / Medium).
- A scroll used in the wind-up of a mage's staff blow is lost when no further command or death comes before the release: the release puts the staff in `+0x68`. The scroll's Spell is cast after the blow and takes mana
  (MAGIC-896, High / Medium).
- Too little mana. The client sends the cast order all the same. The server refuses it before any message, so the player gets no sign (MAGIC-897, High / Medium).
- An effect in flight keeps its target pointer when the target dies (Medium; writers of the word were not counted). It is applied once to a body that still has an owner, and ends in any case
  (MAGIC-901, High / Medium). Ordinary retirement between effect passes moves the target to the dead list (Medium for survival).
- A Group deleted in play leaves its pointer in the script nodes (Medium; writers of the pointer were not counted); a node's order then uses freed memory.
  The actor removal and SAVE delete an empty Group only for a human Player (TRIG-276, High / Medium).
- Trace lines. The D flag prints the turn time and unknown instants, the T flag each fired trigger and instant. They go to the players as message 0x91
  (TRIG-275, High / Medium).

ROM2 EN shop spell book is the mission's: icons, covers, popup; a left press picks. A double click on ten cells sends 0x1e for a book spell and 0x25, spending a scroll, for a carried one (shop effect Medium). RU sender not read (R2-ENGINE-5837, High / Medium).

In EN runs of the original:

- After one cast at a cell (also his own) a mage with an attack order attacks his first victim again with no new order; by reading, only if that is the nearest visible enemy in reach (AI-1670). Without an attack order he stands until an enemy comes near; a cast at a unit was not made (AI-1638, Medium). After a cast at another unit the same holds: he does not pursue a first victim who is out of reach (AI-1670).
- One hero mage with his staff taken off took an attack order and stood; the attack began when the staff was put back on (AI-1639, Medium). State 3 passed scoring. Only the mage bit admits the later short-reach diversion (Medium for the run).
- A unit with a book and no Heal that defends a hurt unit ends the program at `L18495` (AI-1640, High / Medium). The state 8 setter itself does not require Heal. An ordinary source of the missing slot remains Unknown.
- A summoned bat over its ground target did not move: it turned to heading 0xE0 and struck from its place (AI-1641, Medium).
- One book order of an attack spell is one cast (a Heal order gave three casts); a target written dead on the walk gets one cast at its body (AI-1642, Medium). A target that is gone still takes one cast at its last cell (MAGIC-949).
- A Move whose member cell was written to 0 during the walk goes on past the ordered cell; the read aim is cell 0,0, not reached in the run (AI-1643, Medium).
- A Stand Ground on the way to the target of a scroll ended the program at `L21185`: the return of the scroll reads through `+0x64`, which was 0 (AI-1644,
  AI-1360 as amended, High / Medium). During the approach +0x64 is 0 or the Spell of the last book cast, and the parked Spell stands in the order. A scroll from a shop or a sack behaves the same; it comes back only after a book cast of the same spell.
- With a mage that can heal near, a Ghost of maximum 0 ends the program: the heal search divides by the maximum at `L00068` (MAGIC-916, MAGIC-570, High /
  Medium). A Ghost of health 0 is at stage 1 at once and at stage 5 when its wind-down count ends. With no healer near it enters stage 1, then 5; a blow can reach it, and an enemy chooses it only when he has no other victim in reach.
- A book Heal at a unit at -12 reached the apply and the training call and healed nothing; mana was seen to leave only at a cast whose apply was not reached
  (MAGIC-682, High / Medium).
- A click on a hired man with a thing in the hand drops the thing and selects nobody; his figure and card then show because he is under the pointer. The next click, also the second of a double click, selects him (MENU-772, High / Medium).
  The thing falls on the cell of a unit under the pointer only if that unit has bit 0 of `+0x18c`, which a hired man has not, and is within 2 cells of the primary; else on the primary's cell. (MENU-524)
- The lift of a worn item needs a move point on the picture of the item (TOWN-774, Medium for the run). A worn item released there stays worn on the server; the next change of worn items shows it again.

- Second game: the network New Character page changes the face by two 32 x 32 arrows of the hero panel at (481, 205) and (599, 205); each release steps one list per class and sex and wraps; before a click, with the record's face 0, the start row's face stands, the list's first (Medium) (R2-ENGINE-5900, High / Medium, amending R2-ENGINE-5226 as amended).
- Second game: the character list's arrows are 80 x 60 at (280, 0) and 80 x 52 at (280, 392); a press moves the selection one row and stops at the ends; RU lights them as EN does (R2-ENGINE-5901, High, amending R2-ENGINE-5861).
- Second game: in teamplay of the RU server the side of a player is dword +0x22 of the hat's record 0xdd, whose writer is outside the installs; at login the same side is allied both ways and the other hostile (names Medium), and `Red` and `Blue` follow (R2-ENGINE-5902, High / Medium, amending R2-ENGINE-4864, R2-ENGINE-5863).
- Second game: the pointers `sdefault`, `smove`, `sattack`, `sdefend`, `spatrol` and `scast` are the minimap's; wait shows while a page is opened; no routine was found to set dice (Medium); with an armed spell the sack of the own cell shows pickup where move would show (R2-ENGINE-5908, High / Medium, amending R2-ENGINE-5823; R2-ENGINE-5823 is partially retracted: not only a held item wins over the arrow).
- Second game: a dead unit leaves its owner's list for the corpse list at the next actor pass; a raised body is a new unit of the caster's player; a player who leaves takes the units of his list, not his bodies (EN) (R2-ENGINE-5905, High / Medium).
- Second game: record 0x8c builds picture 30 for a caster that is no unit, with counter -1 and lifetime 13; the chain goes to the listed victims, so with none it draws nothing (Medium); a mark's update without a target runs only its lifetime (R2-ENGINE-5907, High / Medium, amending R2-ENGINE-994).
- Second game: LOAD resolves script references by the same compiler as the build; a unit number below 10001 finds a body in the corpse list and, by the owner's list, a unit off the map (Medium), a companion name finds no body, and for a unit that is gone the check or action is dropped (R2-ENGINE-5903, High / Medium, amending R2-ENGINE-5801).
- Second game: the network character list shows 14 rows of 16 pixels; a held arrow does not repeat, a double click is one more press, a press on an empty place changes nothing (R2-ENGINE-6058, High, amending R2-ENGINE-5901).

## Victim on the pursuer's centre (first game)

The heading of the zero vector is 224 and the distance is 1, so the in-position test passes at every reach of 1 or more once the facing is 224. (AI-1635, High / Medium)

## Unit after a hand cast and a refused wide placement (first game)

- After a cast ordered by hand the unit is in state 0xc; its next target is the pick of the acquisition `R0022`, and the old ordered victim returns only as that pick. (AI-1636, High / Medium)
- A wide unit placed on a taken cell stands only in the slots of the cells before it in row order, until its next crossing or its removal. (UNIT-740, High / Medium). None of the six direct call sites rolls back the occupied prefix.
- Second game: message 0x3b asks the server for 4096 bytes of the map file from an offset and record 0xc0 answers; message 0x3e would add the return of LeaveLocation to the player's gold, but that return is always 0, so it is never sent (R2-ENGINE-143); message 5 has no sender found (EN) (R2-ENGINE-6115, High / Medium).

- Second game: health bars stand over selected units and, dimmed, over every visible unit while Ctrl+H is on; over a structure only when it is selected. Red is below max / 4, yellow below max / 2, the exact share takes the better colour; mana is a second bar 4 rows lower (R2-ENGINE-6020, High / Medium).
- Second game: the number at a unit is its lowest group and shows wherever the health bar shows. Ctrl+digit gives the selected own units that one number and takes it from all others; Ctrl+Shift+digit adds it to their older numbers (R2-ENGINE-6021, High / Medium).
- Second game: the selection frame is a white rectangle one pixel thick with its inside unchanged; nothing is drawn at zero width or height, and it cannot reach the panels (R2-ENGINE-6022, High).
- Second game: a sack stands with its middle on the middle of its cell, 4 pixels up, raised by the ground height. Its shadow leans by 2/3 of the map's angle (type-0 float +8: Medium), the same for units and buildings, for the whole mission (Medium) (R2-ENGINE-6023, High / Medium).
- Second game: the minimap's right button only centres the view, also while aiming. A held button repeats its press at every motion, so a held left button gives orders again; the scale is 4, 2, 1 or 1/2 pixels a cell for a longer side up to 48, 80, 144 or more (R2-ENGINE-6027, High / Medium).
- Second game: the order buttons read Attack, Move, Guard, Defend, Cast, Swarm, Stand Ground, Retreat. A button the selected units cannot use has no caption; shop, inn, a modal box and an item in the hand hide all (R2-ENGINE-6028, High / Medium, amending R2-ENGINE-5103).
- Second game: in the spell book a held left button moves the pick over the known spells and a held right button clears it at each motion (R2-ENGINE-6029, High).
- Second game: a left press on the map in play (view +0x80 set) confines the pointer to the map view, down to the top of an open spell book or pack; the release frees it, as does opening a shop, inn, documents or modal box. Nothing is done at the loss of the focus (Medium) (R2-ENGINE-6030, High / Medium).

## Outpost countdown by script, panels under the mouse and unused routines (first game)

- Script instant 31 sets the countdown of each Outpost of a named Group. The Group returns that many phase-12 steps plus one after its last member's teardown, once; later
  returns take 120 again (UNIT-759, High / Medium; it settles the Unknown of MISSION-113 on the store). No map among the 38 of the English install holds the instant.
- First game: a random sack of a multiplayer map that falls on a refused cell is deleted and not laid elsewhere; the cells are drawn from 10 to the map's size less 10 (ITEM-423, High / Medium).
- First game: an outpost's stock has no upper limit. Entries are added at the end only and none is taken out, so each return builds every entry again (MISSION-266, High / Medium).
- First game: on a multiplayer map a unit whose Player's line ends inside a shop is put back on the map by the shop's next pass; everything on the shop's table is deleted, the Player's own things too (SHOP-392, High / Medium).
- First game: the mission end deletes the script object with its registers, marks, counters, lists and tables, and the map loader makes a new one whose registers, marks, counters and lists start empty (TRIG-328, High).
- First game: at a mission end emptying the world's list of living units deletes no unit. A deleted Player's units are deleted as members of his groups (Medium: every unit is in one), a kept Player's units outside type words 0x21 to 0x3f one by one; dead units, sacks, effects, structures and casters are deleted with their lists (UNIT-841, High / Medium).

- First game: thirteen more routines are not reached in play (Medium). One of them is the stamp of every unit's sight on a grid; the direction routine `L25325` has no caller either (MOVE-511, High / Medium).
- First game: 21 write and read routines of lists, arrays and tables are not reached by a save or a load (Medium). Groups, players, effects and structures are saved by other routines, one element after another (SAV-2043, High / Medium).
- `L00518` is a fixed mission controller with its own Group index and four picked actors (`L24604`). No call of it was found (Medium), so no path that makes a Group follow it
  in play was found (MISSION-226, High / Medium).

## Second-game menu controls and shop refusals (additions)

- ROM2 text field (EN; RU also drops ~): a typed character or Delete removes the selected text first, Backspace takes only the character left of the caret. The caret turns over after more than 500 ms; press, motion or key restarts the time (R2-ENGINE-5964, High / Medium).
- Second game: a drag in a text field that passes back over its start does not keep the start as the fixed end; it keeps the last pointer position before the pointer reached or passed the start (R2-ENGINE-5964, High).
- ROM2 (EN, RU) server, shop request with no shop found or by a hero who is no customer: buy, sell and shelf moves change nothing and get no answer. An item moved from pack or body to the table is lost: unlinked first, then not inserted (R2-ENGINE-5971, High / Medium).
- ROM2 (EN) item record bit 0x40 means "just picked up": the client posts a "Picked up" line for it, with the count for a stack, and clears it. Items from a sack and quest rewards set it; place and look do not change (Medium: sweep) (R2-ENGINE-5972, High / Medium).

## Shop, square and inn rooms (additions, set 5)

- ROM2 (EN; RU equal but for offsets) a shortened strip shows its last full view at once, no empty cell after the last item while the list fills it (Medium that no path skips the clamp). Place is per unit; a new shelf category starts at 0. (R2-ENGINE-6080, High / Medium)
- ROM2 (EN; RU equal but for offsets) shop captions: rows 0x38 and 0x39 over the shelf's arrows, 0x36 and 0x37 over the row's, 0x3c, 0x3a and 0x3b over empty cells of shelf, row and deal table; same in three towns, also where nothing scrolls. (R2-ENGINE-6083, High)
- ROM2 (EN; RU equal but for offsets) shop drag: over hero's row and hero panel a shop item gets the cantput pointer, over the shelf an own item does. A release on keeper or buttons, or outside, returns the item to its source and index. (R2-ENGINE-6085, High / Medium)
- ROM2 (EN; RU equal but for offsets) the strip routine that takes a unit by item code uses the first stack with the code and leaves no empty stack; no call of it was found (Medium). Quick keys search the pack by the key's binding instead. (R2-ENGINE-6087, High / Medium)
- Second game: automatic Heal lists the units on the cells the caster's group sees, with health above 0 and not hostile, and takes the least health / maximum in range. Nothing there tests the kind of movement, so a flier can be chosen (that it is healed in play: Medium) (R2-ENGINE-6174, High / Medium).
- Second game: at a victory a scroll in a kept actor's hand, with its spell object, goes back to the bag; when its reading has begun (state 0xd or 0xe, +0x136 = 0), scroll and spell are deleted. One held with no spell is deleted or lost (occurrence Medium). All timed and continuous effects of the kept units end (R2-ENGINE-6178, High / Medium).
- Second game: a body past the last decay stage keeps its object. Script item actions and checks still reach its bag; Summon and the spell 22 arm reuse the first such body and delete what it holds (EN; other readers: Medium) (R2-ENGINE-6181, High / Medium).
- Second game: position bytes 6 and 7, token dword +8 and words +0xbc and +0x12a of a party member stay equal in 25 original saves, through missions 10 to 50 and each return to town; no writer was found for +0xbc and +0x12a. Byte +0x6c changes in missions (R2-ENGINE-6182, High / Medium).
- Second game: an effect counter above 9600 is not lowered (R2-ENGINE-695, R2-ENGINE-1165). No effect text of the database (at most 1920) holds one; a spell's counter is above it at powers 138 to 215 (Shield), 150 to 227 (Protections) and 166 to 243 (Bless, Curse, Haste, Slow), then the 16-bit word wraps (Medium) (R2-ENGINE-6183, High / Medium).

- Second game: the name field of the multiplayer character list is in font4, x 216 to 422 of the page, 20 high. In EN no routine tests the length: first part, bar and name of 32 bytes or more write over the flags of the character file, of 36 over the class too, of 40 over a saved pointer (the end of the program: Medium); RU cuts the typed name to 11 characters (R2-ENGINE-6140, High / Medium, amending R2-ENGINE-5860, R2-ENGINE-3932).
- Second game: after an arena round (reason 3) the RU client closes its connection as the window opens; after OK the mission ends and the connect window opens, where the player must press OK; no routine read joins the next map by itself (Medium) (R2-ENGINE-6141, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761, R2-ENGINE-5766).
- Second game: in teamplay (RU a2server) side 0 starts at the map's first start cell and side 1 at the second, with no test of the count; with one cell side 1 takes the word behind the list (Medium: heap), and a zero coordinate gives random ones from 30 to 100 (R2-ENGINE-6143, High / Medium, amending R2-ENGINE-5863, R2-ENGINE-5902).
- Second game: the RU client draws score record 0xc2 in a panel at (10,20) that key W toggles in a score game from the server list; in the arena F2 or control 5 of the game menu opens the full list (R2-ENGINE-6259; the older clause on a button of the panel is retracted) (R2-ENGINE-6144, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761).
- Second game: notices 0x100 to 0x107 of the runes are rows 0xc2 to 0xc9 of patch.txt; units of the map players `Red` and `Blue` count kills for the sides; who takes a sack with a rune gets the rest of the sack (RU) (R2-ENGINE-6145, High / Medium, amending R2-ENGINE-5615, R2-ENGINE-5863, R2-ENGINE-5760).
- Second game: unit word +0xa0 is the largest mana +0x9c while the unit has no owner, else +0x9c x Player +0xa5c (95) / 100, rounded down; a new hero's word is full until his first recompute after he has an owner, as at a change of gear in a mission (R2-ENGINE-6146, High / Medium, amending R2-ENGINE-5853).
- Second game: a numbered group is a bit of client unit +0x88. After a won campaign mission the party units (bit 0 of +0x1b8 as the party: Medium) stay with their numbers, and the town file lists their ids; after a loss or at the main menu the numbers are gone. Ctrl+digit takes a unit's other number away (R2-ENGINE-6149, High / Medium, amending R2-SESSION-577, R2-ENGINE-3087, R2-ENGINE-6021).
- Second game: a player who leaves by the menu and one who loses his link get the same mark, Player +0xa50; no leave record was found (Medium). The hero is gone 14 to 29 ticks after the server sees the end of the link (Medium); over Winsock the mark is the clock + 300, about 4800 ticks more (EN) (R2-ENGINE-6142, High / Medium, amending R2-ENGINE-5992, R2-ENGINE-3083, R2-ENGINE-5613).
- Second game: the 24-byte attack block uses 22 bytes: Human +0xbc and +0x12a and Weapon +0x6c, +0x6d are spare; a save holds leftover memory there (Medium), and nothing was found to use it except raw copies (R2-ENGINE-6147, High / Medium, amending R2-ENGINE-210; R2-ENGINE-2458).

## Cast distance, bodies, placed Humans and a leaving player (first game)

- An automatic cast ordered at a unit (every pick of a computer's mage, and a creature's drawn spell of ids 1, 11, 13, 14, 20, 27, 28) needs the gap between both footprint edges, in whole cells plus 1, within the spell's own range `Spell+9`, and the
  exact facing. The choice compares no distance. A creature's drawn point spell measures the larger of |dx| and |dy| from the Position cell to the target's;
  ids 9 and 26 aim at the cell next to the caster (AI-1646).
- A kill counts for a Player only when the killer has a type of 0x21..0x3f and health not below 0: `Player+0x4c` for a victim of that type range, `Player+0x48` for others.
  `Player+0x54` counts the deaths of the primary hero (HERO-286, High / Medium).
- A torn-down body keeps an empty pack at every decay stage. Script checks 12, 16 and 17 and the item actions still reach it; a weapon with parameter 15 of 0 stays in its
  weapon word (ITEM-386, High / Medium).
- A placed Human gets the stock record and its gear, a derive, then the map's nonzero defence, absorption, protection and skill bytes as stores, and last the map's bag. A weapon
  put on from the bag derives again and removes the authored words. Armour or a shield adds its block to them and takes the replaced piece's block off; it derives too when
  the load quotient changes, a piece carries an effect, or the shield takes a two-handed weapon off (UNIT-764).
- When a player leaves a network session every unit of his list goes off the map with owner 0 and health -50, raised Ghosts too (the raise gives a Ghost no timer), and none becomes a body. A fallen unit leaves
  the list at the pass after its teardown (UNIT-765, High / Medium).
- A client lost over own TCP/IP is removed the same way: the host closes him at its next pump, then removes the Player (SESSION-377, High / Medium).
  When the host's process ends, a client leaves the map for a menu page after about 1 second without a text; progress since the host's last snapshot is lost (Medium: read, not seen). (SESSION-377)
- A LOAD from the menu deletes the old session and builds a new one, also over a running mission (SAV-2007, AI-1047, High / Medium). The script lists are
  not in the save; the binder builds them from the map (SAV-2006, High / Medium).
- A unit that another unit's slot links into the world list (the raise of Control Spirit) stands at its tail. It gets its slot in the same pass, or in the next pass when the
  linking unit was the last of the list (MOVE-470, High / Medium).
- The walk takes the next unit before it runs a slot, and it unlinks a finished unit after its own slot, so no other unit is skipped or run twice (MOVE-471, High / Medium).
- At a mission start the party stands behind the map's units, in the order of its Player's list; a hire or a companion added in town only joins that list. After a LOAD the walk goes
  by Player, Group and member (MOVE-472, High / Medium).
- Between the area pass and the actor walk of a sub-tick nothing touches a unit's health or place (MOVE-473, High).
- One slot of a unit runs its attached effects, tests health, runs the order (a step moves the unit there), then one arm: a blow or a cast. A fallen unit gets no order;
  the kill award and the kill count follow its teardown in the walk, at the victim's place; the award for a blow is paid in the striker's slot (AI-1658, High / Medium).

- Second game: a unit linked into the actor list while the list is walked goes to the tail. It takes its first step in the same tick, unless the unit whose step links it is the last of the list when the walk takes it; then it steps in the next tick (R2-ENGINE-6230, High).
- Second game: a unit unlinked in its own step makes the walk skip nobody. Another unit is unlinked in a step only by the script of a Pointer (Medium). If that is the next unit of the list, it still steps, and units behind it can lose the step (R2-ENGINE-6231, High / Medium, amending R2-ENGINE-4870).
- Second game: the step of one unit makes the same calls in the same order in RU and EN. RU has extra tests in Summon and Control Spirit and one extra test in the weapon blow (R2-ENGINE-6232, High, amending R2-ENGINE-4980).
- Second game, one step of one unit: its effects; then its health, and at 0 or below only fall or death; else its order with the movement; then one arm by its state: movement report, sack, blow or cast, building. The blow's body lowers the target's health and stores no state, and the victim falls in its own next step. The kill award and the kill count follow the victim's step, in the walk (R2-ENGINE-6233, High / Medium, amending R2-ENGINE-4980).
- Second game: at a mission start the actor list holds the map's units in file order, then the party in the order of its player's unit list: the order of joining, or after a LOAD the order by group and member. After LOAD the order is by player, then by group, then by member; that the party's player is the first is Medium (R2-ENGINE-6234, High / Medium, amending R2-ENGINE-2176).
- Second game: a computer mage chooses a Heal or a protection for a friend in the group pass (that no other pass does: Medium) and casts it in his own step. Heal adds the health there. A protection reaches the friend in the effect pass of the next tick (R2-ENGINE-6250, High) (R2-ENGINE-6235, High / Medium, amending R2-ENGINE-1420).
- First game: a lasting effect laid on a unit in step R first runs in the effect pass of step R+1, before any unit of that step, and the target's property changes in that same call (MAGIC-938, High, amending MAGIC-435 and MAGIC-702).
- First game: a point, scroll or weapon spell released in step R changes its target in R+1, a projectile after its flight, a cloud at its first pulse, R+2 or later. A worn item or a potion acts in the step of its own command (Medium) (MAGIC-939, High / Medium).
- First game: two effects of one spell laid on one unit in one step both wait. In the next effect pass the first attaches its copy; the second gives that record its time and, unless the second is continuous, its amount, and links nothing (MAGIC-940, High).
- First game: a SAVE between the laying of an effect and its first run writes it as a PointEffect of the world list, with the child Effect and the target's old key and without the caster. The first effect pass after LOAD applies it (SAV-1989, High / Medium: no original file shows that interval).
- First game: the mission's end stores no Order or Mover byte of a kept member. A town SAVE carries his strike, cast or step under way in Order `+9`; the actor's own action words are cleared (SAV-1990, High / Medium, amending SAV-1353).
  A town SAVE after a cast cut by the mission end has Order `+9` 2 (wind-up) or 3 or 0 (walk), an old address in Order `+0x30` and no item in the cast slot. The clause that a waiting scroll always goes back to the pack is retracted: it holds only for a Spell of the same id. (SAV-1990)
- First game: the pending order and the queued target words of a kept member stay in his Order as old addresses, also of deleted objects. Only the actor's own target words become 0 (SAV-1991, High).
- Second game: a lasting effect laid on a unit in tick R first runs in the effect pass of tick R+1, before any unit of that tick, and changes the target in that same call; RU and EN agree (R2-ENGINE-6250, High, amending R2-ENGINE-6235, R2-ENGINE-5136, R2-ENGINE-1262 and R2-ENGINE-1568).
- Second game: a point spell released in tick R changes its target in R+1, a projectile after its flight, a cloud at its first pulse, R+2 or later. A potion or a worn item starts its effect in the item routine itself, in the tick that takes its order from the queue (Medium: no wait in the command) (R2-ENGINE-6251, High / Medium).
- Second game: of two effects of one spell laid on one unit in one tick the first attaches its copy in the next pass; the second raises that record to the larger amount and the larger time and links nothing (R2-ENGINE-6252, High).
- Second game: the victory routine stores no command or movement byte of a kept member. The town save carries his cast or step under way in command `+9`; the unit's own action words are cleared (R2-ENGINE-6253, High / Medium).
- Second game: the pending command and the queued target words of a kept member stay as old addresses that name no record of the town save; the unit's own target words are 0 (R2-ENGINE-6254, High, amending R2-ENGINE-2392; R2-ENGINE-5293).
- Second game: in 25 original saves only the root of the REG section is in name order, with header flags 0x11; no section is flagged as sorted, and three are out of name order. This agrees with the walk of R2-ENGINE-2480 (R2-SESSION-900, High / Medium).
- Second game: in 25 EN saves of the original the root block of the named-value store is in name order and flagged, and no other parent is flagged (R2-ENGINE-5930, High / Medium, amending R2-ENGINE-2480 and R2-ENGINE-2462). The files are those R2-SESSION-900 reads, so the two are not independent evidence.
- Second game: in a run of the EN original the dword `0x6cc4a8` that picks the arm of the name compare is 0 in the menu and in a mission (R2-ENGINE-5942, High, amending R2-ENGINE-2483).
- First game: a script stores defence or absorption in the live word only. A person loses it at his next derive, as at a protection's start and end; a creature keeps it through a derive. A SAVE writes the live word and LOAD restores it (UNIT-786, High / Medium).
- First game, mission 151: the script renews four Protections on four guards every 16 sub-ticks; the four Protection words read 95, also in a SAVE and after its LOAD; Astral reads 25. Its absorption of 200 stands for 2 sub-ticks of each 16 (UNIT-997, High / Medium).
- First game: no code read writes a creature's authored Shooting byte after placement (Medium: no block copy); a person loses it at his first derive. The two mission-110 files read that hold 0 have no recorded writer (UNIT-787, High / Medium / Unknown, amending UNIT-352). A fresh mission 110 saves 3 for units 7, 9, 16 and 47 to 54. A creature keeps its authored Shooting value (UNIT-787).
- First game: the step that sets action 0x10 ends each effect of the dying unit by one timer call and unlinks it at once. A SAVE of the body then holds an empty effect list and mask 0, unless a script casts on the body later (Medium) (MAGIC-942, High / Medium, amending MAGIC-464 and MAGIC-399).
- First game: both Group setters write a destination for every member. Script and command joins build a new Group and an Outpost rebuild ends in guard; no decoded shipped map is found to reach a member without a destination (Medium) (AI-1664, High / Medium, amending AI-1473). The join of the party into its first Group ends in Stand Ground, so it gives no such member either (AI-1664).
- First game: an equipment command does not stop a running strike or cast. Its release can fall in the unit walk of the same step, after the command and before the client changes the class; the picture of the shot already has the new class on the local path (Medium: delivery). A person placed by the map gets both messages at the entry (Medium) (ANIM-602, High / Medium / Unknown, amending MISSION-108 and MAGIC-426). A blow still under way ends with the reach and the damage of the new weapon; a cast already begun keeps the old weapon's spell. The client shoots at the tick of the new class or not at all. A player's drag is refused while the blow is drawn (seen in play: Medium); a drop at the end of the recovery is taken (ANIM-775, High / Medium).
- First game, seen: a mage whose staff is changed in the wind-up of a swing casts at the release what the staff worn then gives. Lightning to Stone Curse: both spells; the reverse: none. A cast from the book is not changed: the book's spell is applied and its mana paid (ANIM-789, High / Medium; ANIM-775).
- First game: while the selected unit is drawn in a blow, a shot or a cast, his client takes no weapon out of the pack and no weapon or shield on or off the figure. The wish is dropped. A weapon or shield already in the hand goes to the pack, and so off the body if it was lifted off the figure before the blow. Armour is free. The server tests nothing and acts at once (ITEM-574, High; no key that swaps weapons: Medium).
- Second game: the same refusal holds while the unit is drawn in a blow, a shot or a cast, by the mouse and by the keys F4 to F12; a key pressed then does nothing and is not kept. A weapon or shield lifted off before and let go over the figure then does come off. A drop on the pack or the ground is not tested. The server tests nothing (R2-ENGINE-7963, High; not seen in play: Medium).
- First game: what a worn thing adds to a fighter's weapon skill stands once in the live skill, held to 100 in all, after putting on, taking off, a gain of experience, a mission start and a LOAD (HERO-459, High; no other writer: Medium).
- First game: a person made from a Humans row whose own things add to a weapon skill has the addition twice, and one copy stays in the base when the thing is off (HERO-460, High; UNIT-352 as amended). One shipped row has such a thing; it stands on no campaign map, only on one EN network map (HERO-460, High; the number in play: Medium).
- Second game: a worn addition to a weapon skill also stands once in the live skill, but it is added after the limit of 100, so a skill of 100 with +4 is 104 (R2-ENGINE-7962, High; EN and RU).
- First game: the steps of a host stop neither for the pause key nor for an open window, with or without other players (SESSION-363, High).
- First game: a hand cast at a unit that dies, is torn down or leaves the map before the install goes on: the caster walks to its last cell, the cast installs and the order ends there. No found release path returns the mana (no run: Medium) (MAGIC-949, High / Medium, amending MAGIC-541). The target object is not freed (MAGIC-949).
- First game network: a hand cast aimed at the unit of a player who departs goes on to the unit's last cell. An area spell hits whoever stands there. Teleport moves the caster to the cell, Control Spirit raises another's body that lies on it, every other spell on the unit does nothing. A computer's mage with an attack order keeps casting there, one under a group order chooses anew among the units still on the map (Medium). A Prismatic Spray admitted after the unit was taken off reads a null owner (Medium: no run) (AI-1896, High / Medium, amending MAGIC-949 and UNIT-765). First game network: a direct-damage area spell goes on after its mage's player was removed. Its first hit that leaves a monster hostile to the players alive reads the missing owner, which should end the host's program (Medium: no run). Poison credits nobody (AI-1897, High / Medium, amending MAGIC-1100).
- First game: an errand of the tavern does not end when a network player leaves. The program's own campaign record keeps errands and the departure writes none. The leaver's units go; the map's own units, script and marks stay. No way for a network player to take an errand was found, at the town's inn or at a map's (SESS-572, High / Medium).
- First game, seen once each: when the target dies on the walk the caster goes on and casts at the body; when it teleports into reach he finishes his step, turns and casts at its new cell (MAGIC-1138, High / Medium).
- First game: on the way to a cast at a unit the caster asks in this order: own health, an idle group, a hold, the end of his step, a new order, facing and reach, the route; mana only when the cast begins. The order and the start of the cast ask neither the target's death or absence nor a wall in the line of sight; with no route the next group pass orders the cast again (AI-1910, High / Medium).
- First game: a second cast order on the way replaces spell and target at once, and the first spell costs no mana. It acts at the centre of a cell after the next group pass, 1 to 16 sub-ticks from the order; a step under way covers a part of that time or all of it (AI-1911, High / Medium). A Scroll as the first spell is excepted: it can be lost, or the program ends (AI-1273, AI-1644).
- First game: with the cast order armed the pointer is the cast sign over everybody whose square is seen, and no held key changes it. With the book open and no order armed Alt gives the move sign, Ctrl the weapon attack over a unit and the swarm sign elsewhere. With no key held a helping spell shows the cast sign over anyone; Fire Arrow, Lightning, Prismatic Spray and Stone Curse show the move sign over a unit not at war (AI-1917, AI-1918, High).
- First game, a spell at one's own side: cast, harm and war AI-1915 (amends AI-826); experience AI-1916 (High / Medium).
- First game: a hand cast over an ordered attack ends in state 0xc with pending 0 for both aims; a cell aim resets by its own copy of the code. The old victim is attacked again only if he is the nearest visible enemy in reach (AI-1670, High / Medium, amending AI-1636).
- First game, seen: after a cast on himself or on a cell the mage does not resume the ordered attack. He takes the nearest enemy, or stands if none is in reach (AI-1853, High / Medium).
- First game: `mover+0x98` is 0 at every SAVE: the executor tail clears it in the pass that set it. 31 original files hold 0 in all 1,274 mover records. SAVE and LOAD copy the word; no routine of theirs tests it (AI-1671, High / Medium).
- First game: a party member keeps the id of his making; no mission entry gives a new one. With ids below 272 Brian speaks before Danath, and Fergard before Rood Glaen, as the lower bucket (numbers: Medium; seen once in play, a woman fighter: the page of mission 70 shows Danath, and Brian if he is in the party) (SESSION-369, High / Medium, amending DLG-ORDER-085).
- First game: the damage number comes with message 0x73. The receiving machine makes it when it drains the packets of that server step; nothing waits for a tick of its own. It lives 1,000 ms of real time, through any pause (SESSION-370, High / Medium, amending ANIM-NUM-020).

- Second game: any unit that a player orders to pick up takes a rune, not only a hero, and loses its timed effects. The return is scored at the cell of that player's hero, whichever unit took it, and the refusals go by the player number. When any unit of that player dies, the rune falls into the sack on that unit's cell (RU a2server) (R2-ENGINE-6260, High / Medium, amending R2-ENGINE-5863 and R2-ENGINE-6145).
- Second game: an event text that comes while a Shop or Inn page is open is drawn at once above the darkened page and takes mouse and keys; its close gives both back to the page. Further texts wait until the page is left (R2-ENGINE-6261, High / Medium, amending R2-ENGINE-5138).
- Second game: a player alone on the map he hosts cannot pause: the Pause key and the stop under an open window need the campaign, and no routine of the tick chain tests the number of players (their callees: Medium) (R2-ENGINE-6262, High / Medium, amending R2-ENGINE-1181 and R2-ENGINE-5011, which is partially retracted in another clause).
- Second game: when a player connects to a running map the others read main.txt rows 0xcc, name, 0xcd (new) or 0xce, name, 0xcf (his name was still on the server) for 5000 ms, without a sound; one who returns reads rows 0xd0, name, 0xd1 (R2-ENGINE-6263, High / Medium).
- Second game: a pixel under a shadow keeps 12/16 of its colour by day, 10/16 from 18 to 21 and 2 to 5 o'clock, 8/16 at night; under the soft sheet 14/16, 13/16, 12/16; overlapping shadows darken again (EN; RU table equal; the RU unit routine differs and its rows were not compared) (R2-ENGINE-6350, High).
- Second game: a double click is a second plain press on the map, on the generator's statistics and on a check box; the pack strip and the spell book have their own act; a base button is not set down again (R2-ENGINE-6352, High).
- Second game: a held button of the inn, the generator sheet or the character list goes up when the pointer leaves it and down when it returns; outside the panel the press is forgotten (R2-ENGINE-6353, High / Medium).
- Second game: two path routines beside the random builder of a lightning have no direct call and no stored address (EN) (R2-ENGINE-6357, High / Medium).
- Second game: the Drop Gold window takes Enter as Ok and Escape as Cancel when the focused control refuses the key; of the other keys it acts only on Tab and the arrows, which move the focus; the amount field leaves Escape to the window (R2-ENGINE-6358, High).
- Second game: the number a player asks for at the next join is byte A +0x30 of his own `.a2c`; the server's loader does not read that byte and no client routine stores the given number (Medium: a server that keeps characters in the same folder overwrites the file) (R2-SESSION-910, High / Medium, amending R2-SESSION-514).
- First game: a press in a text line sets the caret and drops the selection, and a drag selects. A typed letter deletes the selection first, even if it then finds no room. A drag back over its start leaves letters selected (MENU-583, High). Shift with Left, Right, Home or End keeps the fixed end; Shift with a press, a double click and Ctrl with a letter mark nothing (MENU-730, High).
- First game: a cast ordered at a unit is measured edge to edge with fractions of a cell for a player, a computer player, an automatic heal and a creature. A cast at a cell and a cast of a building count whole cells; a script and the spell of a map cell measure nothing (MAGIC-1109, High).
- First game: at the start of a mission a ground unit that the map itself placed keeps its cell, its facing and the orders of the map load; only units carried over are set at the drop (MISSION-389, High).
- First game: the line "Turn %d. %d players online" is never shown. It belongs to the loop of a separate world thread whose launcher has no caller and no stored address (SESSION-380, High / Medium).
- First game: `Stats.lst` is never written. The writer has no direct caller, and no byte offset of the image holds its address (MISSION-244, High / Medium).

- Second game: in a shop the open spell book takes the place of the deal table; the goods stay on it, a double click still adds to it, and Buy and Sell work with it covered. An item let go over the book goes back. Leaving the shop closes the book first (R2-ENGINE-6413, High / Medium).
- Second game: on a drop an item joins the first equal stack of the strip, else it stands before the item under the pointer; past the end it stands before the money. On the deal table own goods and shop goods never join, goods of two shelves do; an item with flag 0x20 never joins. A full table with no equal stack refuses the drop (R2-ENGINE-6419, High / Medium).

- Second game: a DirectPlay client dropped by the server over a provider without guaranteed delivery is first sent what waits for him, in a loop with Sleep(10) under the transport lock that ends at the sender's limits (that the host stands still: Medium); a Winsock client is closed at once; received packets that are not decoded yet go back to the pool (EN) (R2-SESSION-925, High / Medium, amending R2-ENGINE-5992).
- Second game: an item takes 3 bytes in a bag message, 5 from a quantity of 64, and with effects 7 plus 2 or 4 per effect, except types 3 and 4 and quantity 0, which take the first form; the writer does not test the buffer of 0x8000 bytes, which 10,922 plain stacks fill (EN = RU). A second item form has no way in (Medium) (R2-SESSION-927, High / Medium).

- Second game: a SAVE between a cast and the first run of its effect holds the effect without its caster, a point effect on a unit and an area effect on cells. Not run is shown on a unit by base byte +0x40 = 0, on a cloud by +0x4c = 0 (+0x50 is as the apply set it, R2-ENGINE-1262), on a pulsed area by +0x4f = 0. LOAD changes nothing on the target; the next effect pass runs it, and a cloud's start does not store +0x50 (R2-ENGINE-6288, High / Medium, amending R2-ENGINE-1400).
- Second game: none of the eight other stores at +0x204 is a unit's: they write the character-creation screen, the town-square pages and a network ring. No store found by the displacement scan returns a living unit's middle flag byte to 0 (block copies and computed addresses are outside the scan); a member handed over by a script keeps 1 into the next mission (Medium) (R2-ENGINE-6289, High / Medium, amending R2-ENGINE-3750 and R2-ENGINE-5223).
- Second game: no route reaches cell 0: the border ring is blocked. With the whole route grid filled the first possible stand-in is cell (8, 8) (map up to 248 wide), and only for a member 20 or more cells away; nearer, the route is empty and the member re-picks where he stands (Medium) (R2-ENGINE-6293, High / Medium, amending R2-ENGINE-3006).
- Second game: the script of mission 96 casts Stone Curse at units 20, 21 and 22, creatures at (21, 65), (22, 70) and (22, 73), not at a peasant (the last two with power 32768, which lays no curse in EN: R2-ENGINE-6447). The grey palette of a cursed unit hangs on client mark 44 and state byte +0x184 of at most 2, the same for a curse by script and one cast in play (map records in both roots; draw EN, the RU body differs in one field offset); that it is seen on the screen is Medium (R2-ENGINE-6295, High / Medium, amending R2-ENGINE-5940 [the curse of the peasants partially retracted] and R2-ENGINE-5310).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. In EN, the victory and next placement paths leave it set. Roster lookup accepts the bit after redeployment (Medium given successful placement) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- Second game: one original save of the entry of mission 10 (`game9999.sav`, set 1) holds 13 group records: programme 3 for the hero's, 18 for the others, goal +0 = mean cell +0x28, radius +0x2d = +0x38 = the spread or 20, +0x30 = 0, and +0x45 = 1 in 9 of them (R2-SESSION-916, High / Medium).

- Second game (EN; RU in the order) normal end: program-long objects end in reverse of making: network, connections, shop, quests, archives last. No end read sends over the network; a waiting leave can log a line (Medium). After an error none runs (R2-ENGINE-6379, High / Medium).
- Second game (EN = RU) shop: customers share the stock, each has his own shelf lists and table; no turns. Goods on one's table are out of stock for all at once. A new kind sold is seen by others after re-entry. The shop's end destroys all tables (R2-ENGINE-6381, High / Medium).
- Second game (EN = RU) map objects: only units and buildings have the first step, only units and three effect classes the second. Items, sacks and plain effects have none; all but units answer size 1 and kind 0; four slots only tell the class (R2-ENGINE-6383, High / Medium, amending R2-ENGINE-2919).

## Readings of routines without a claim (first game)

- First game: saved arrays and lists come back in their old order. In a saved keyed table each chain comes back reversed (Medium that all 12 tables do so). A count is a word; 0xffff is followed by the count as a dword (SAV-2012, High / Medium).
- First game: a SAVE keeps the block bytes and the cell records, each with at most one entry for a cell. The world object's five other cell containers are not saved: four were found unused (Medium), the fifth is the scratch list of the search for a cast's cell (SAV-2013, High / Medium).

ROM1: a join without the CD mark needs 1, 2, 3 or 4 marked players for 0 to 2, 3 to 5, 6 to 9 or 10 and more human players; else "too few CDs". The panel and the text file print the human count; a computer player is never counted (SESSION-387, High / Medium). ROM1: when a line of the own TCP/IP mode ends, the units stay 300 full ticks more (Medium: the flag +0x3d is set), about 5 min. A return under the same name with the same character stops the time. In other modes they go at the next pass (SESSION-388, High / Medium).
- Second game: the RU server's sack pass removes, above its limit, only a sack whose dword +0x44 is 0, and tests no item. Sacks with a rune at its base or of a dying hero have 1 and stay; the sack of a rune that another unit drops at its death on a cell without a sack can be removed until the loss counter sends the rune home (R2-ENGINE-6438, High / Medium, amending R2-ENGINE-5621 and R2-ENGINE-6260).
- Second game (RU client): a row of the arena's full list is "place. name" at the left and the score at the right edge; the panel has one line, "own place/number of names own name", and the own score apart at its right edge, or before the start patch.txt row 0xb7 or 0xb6 (R2-ENGINE-6439, High, amending R2-ENGINE-6144 [a button of the panel and the unit under the flag partially retracted]).
- Second game: a cast adds one of three classes to the effect list, PointEffect, AreaEffect or SpellTransport with one of them inside, all made in the apply `L25094`. The source is always a unit; scripts, casting buildings and traps make a hidden one for the cast (EN) (R2-ENGINE-6441, High / Medium).
- Second game: the opening of a shop page and each step to another hero deselect all units and select the hero shown; with a pointer order armed, that order is cancelled instead and the hero is added. Closing stores nothing, so the hero shown last stays selected (Medium) (EN) (R2-ENGINE-6442, High / Medium, amending R2-ENGINE-6296 [the kept selection partially retracted]).
- Second game: with no Shop at the hero's cell the server sends no answer: shelves and deal table stay empty, Buy and Sell have no effect, and an item of the pack laid on the table is taken out of the server's pack and kept nowhere. With the hero fallen and another unit in the Shop the opening reads through an empty list (the end of the program: Medium) (EN) (R2-ENGINE-6443, High / Medium, amending R2-ENGINE-6296 [the kept selection partially retracted]).
- Second game: an order to attack, cast, use a scroll or pick up stores the order word and its target, no prepared or running order. The group pass 1 to 16 ticks later prepares it (Medium: for a group on programme 0), and the unit's step in that same tick starts it, unless a step, blow or cast is still under way. Under Stone Curse the order is stored and prepared but starts only in the step after the one in which the curse ends (EN) (R2-ENGINE-6445, High / Medium).
- Second game: after a blow that destroys a structure the unit has phase 7 and the usual recovery countdown from byte +0x135. No routine found clears its target (Medium), and the test for a dead target does not fire for a structure, so it strikes the ruin again until another order (EN) (R2-ENGINE-6446, High / Medium, amending R2-ENGINE-1925).
- Second game: the power word of a script's cast is kept as 16 bits and read signed: 1 to 255 stands, 256 to 32767 counts as 255, 0 and 32768 to 65535 as 0 (action 21 takes a word of 0 as 99). Stone Curse with power 0 lasts 0 and is not laid, so units 21 and 22 of map 96 get none (EN) (R2-ENGINE-6447, High, amending R2-ENGINE-1742 and R2-ENGINE-6295).

## Ten named questions about the first game

- First game, item held, one unit selected: a release after a press on the pack strip changes no selection. After a press on the map a click selects nobody; only a frame that covers more than half of an own unit does. The unit under the pointer is tested for the drop cell alone (MENU-592, High / Medium).
  The item goes to the cell of a unit under the pointer only if that unit has bit 0 of `+0x18c` and is within 2 cells of the primary, else to the primary's cell; the selection does not change. (MENU-592) In the run the pointer over a hired man was the sack or the thing itself, and no arm answers to these (MENU-592, MENU-772).
- First game: a burst (picture 13) is drawn with no test of sight or fog, on nobody's behalf. Message 0x86 goes to every connected player, and each client keeps it as a record of its own local player (other senders and other makers of such a record were not searched: Medium) (ANIM-631, High / Medium).
- First game: Drain Life works in the same call as its release, and in the same slot the caster's health was above 0. He can be at stage 1 then if something raised his dying body without the revive; one such way was found, an item or effect adding health (Medium). The stage stays 1 and the client calls sound event 2 (MAGIC-968, High / Medium, amending ANIM-130). Body armour above slot 1 bypasses the pack action checks. Continued selection at stage 1 is unverified.
- Second game: the right button does nothing on the Inn, the shop buttons, texts, main menu and documents page (Medium where controls overlap). On the pack and goods strips press and release are swallowed. Released on the order panel it sends 0x405 (cancels an armed pointer order, else deselects all), on the hero panel only while application +0x404 is 1. On the spell book press and release drop the picked spell (EN; RU bodies compared) (R2-ENGINE-6491, High / Medium).

- Second game (EN = RU) script numbers: of equal ones the last stored wins (units, players, buildings, checks, actions). Missing units, players, groups, buildings are logged. A trigger's unknown check reads register 0, unknown action runs action 0 (R2-ENGINE-6521, High / Medium).
- Second game (EN; RU but the weapon) map things go with what they carry (items: Medium). A sack frees its number at once; a unit of kind +0x4a above 1 when settled as fallen, kind 0 or 1 when his body is dust. The lowest free number is next (R2-ENGINE-6527, High / Medium).
- Second game EN, DirectPlay without guaranteed delivery: the game numbers packets, keeps each until its number returns, resends after a set wait or twice the mean delay, reorders early ones. Over 64 KB waiting or too old a packet drops the client (R2-SESSION-979, High / Medium).
- Second game EN, second network game in a run: a host gets new client records and tables, a joiner only new packet numbers and delay. Connection numbers go on. A joiner's unanswered DirectPlay packets are not cleared and meet the new host (Medium) (R2-SESSION-980, High / Medium).
ROM1: ending one of the lists, arrays or tables read here frees only its places; the caller must delete what they point to. Two kinds delete their elements: the spell book its spells, the Data.bin row arrays their rows (UNIT-851, High). The spell book clears each deleted spell’s slot before the array walks the pointers without reading them and releases the buffer (MAGIC-1077, INV-126).

ROM1: numbers of units, groups, players and structures in a script become pointers once, when the map or a save is loaded. The tables for it are locals and are gone after the load; later no number is looked up (Medium) (TRIG-340, High / Medium).

- Second game: lines are cut at the clip rectangle point by point; the shaded line darkens what lies under it; the light added to a dimmed bar cannot pass a channel's maximum (EN) (R2-ENGINE-6464, High / Medium).
- Second game: a right click on the map deselects all or cancels an armed order; with the button held each motion scrolls by an eighth of its pixels in cells, and motions under 8 pixels are lost and leave it a click (EN) (R2-ENGINE-6468, High / Medium, amending R2-ENGINE-5372).

- First game, network: shots, blows, steps, damage, effect marks, areas, sacks and buildings go to every player, wherever they happen (Medium: the callers were read for shots, blows and damage only). No sender tests sight; hiding is left to the player's own machine (SESSION-425, High / Medium).
  A blow out of sight is heard, in a mission played alone too: its volume depends on the distance to the centre of the view only, and from 37 cells it is silent. (SESSION-425)
- First game: a chosen scroll is dropped by a click or frame that selects, by an ordering click, by the right button, and by another armed mode while the book is open. A group digit, Alt with a digit, E, a frame over nothing and the owner's death keep it; the next click then orders the whole new group (MAGIC-886, High / Medium).
- First game: a mage above his maximum health heals himself, like a damaged one: the test is for a difference, for a computer's mage and a human's. An ally above his maximum is not picked (AI-785, AI-1113, MENU-221).
- First game: a unit felled in mid-step closes two cells: its own until its teardown, and its claim, the next cell before the border or the old cell after it, until the teardown or an earlier recompute of that cell. Raised past the border it leaves the claim closed (Medium) (MOVE-641, High / Medium).
- First game: with the right button held the map moves under an open pack or book, not under the figure. A pan let go over the pack or book makes the next right click on the map cancel nothing; a right click on the figure cancels the armed mode or the selection (MENU-544, MENU-636, MENU-749, High).
- First game: a worn thing let go over the pack strip of the shop goes in front of the item under the pointer, onto an equal stack, or else to the end before the gold (TOWN-774, High / Medium).
- First game: after a LOAD a mage hero dies in 8 sub-ticks, not 12 (SAV-2198, High / Medium, amending UNIT-674).

- Second game: at each end of a map the client empties units, damage numbers and area cells, drops waiting messages and stops all sounds. The burning cells are not emptied, so a tree's fire light can go on at the same cell of the next map (Medium); the message log is emptied only when the next map is entered (EN) (R2-ENGINE-6612, High / Medium).
- Second game: a layout that sets text to both margins and cuts it at its box, and a book of pictures, have no way in (Medium) (EN) (R2-ENGINE-6617, High / Medium).
- Second game: the generator's detail page and the network character list read their pictures and sounds anew at each opening; a missing picture ends the program with a message (Medium) (R2-ENGINE-6620, High / Medium).

- Second game: EN: each opening of the generator page shows the first figure and keeps the difficulty. A default name is replaced by line 20 of `npcnames`, always the same (R2-ENGINE-6791), an empty one stays. In a network game a return from the sheet loses the typed name, statistics, skill and face, not the clan line; a clan line without ":" leaves the old player number. The RU routines of the opening differ in field offsets only (R2-ENGINE-6552, High / Medium; its random name is withdrawn by R2-ENGINE-6791).
- Second game (EN = RU): every OK of the character page builds a new hero from the figure. So after a return from the sheet statistics, skill and face are the figure's first ones again; outside the campaign only the clan line and the difficulty stay (R2-ENGINE-6552, High).
- Second game: the spell book keeps its picked spell into the next mission and the next game of the same run; the right button clears it and a LOAD sets the saved one. The pack strip's first cell is kept per unit; the documents page opens at its first page (R2-ENGINE-6553, High / Medium).
- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).
- Second game: a second game in the same run finds the rule tables and the server settings of the first, and after a LOAD may find old quest entries of the server (Medium). The world's lists are emptied at the end of a session; the loading of a new map deletes all quest entries (R2-ENGINE-6558, High / Medium).
- Second game: seven client routines have no caller in EN (Medium; RU bodies equal): a box with a free text, a colour rule that rounds instead of cutting, the removal of an aimed scroll from the pack at the client, and four helpers. None holds a text, picture or sound that a player misses (R2-ENGINE-6560, High / Medium).

- Second game EN: a LOAD runs each class's usual maker, then its reader. The Unit apart (not compared), the reader fills what the maker leaves unset. A spell's caster is set to 0 and never saved, so a spell in flight comes back without one (R2-ENGINE-6642, High / Medium).
- Second game EN: a unit a script puts back (actions 17, 33) is told in full to each human player who does not know it, at once if he sees it, else later. One who knew it gets a short notice, even if it changed while away (Medium) (R2-ENGINE-6643, High / Medium).
- Second game EN: a move of goods by the deal table past the end is nothing, above the stack gives the stack. A count of 0 leaves the stack whole and still yields a piece with number 0; the shop's moves refuse it, the pack's do not (Medium: play) (R2-ENGINE-6644, High / Medium).
- Second game EN: a spell destroyed in flight takes the carried spell with it, unacted. An area's hit puts caster and spell on a unit, with exceptions: spells 14, 15, 17, a caster with no owner or data row, a unit failing a test not read (R2-ENGINE-6645, High / Medium).
- Second game EN Winsock host: an ended line keeps its place until the host's next pass finds nothing left to send to it; then the place is free for a new client. The new one has another number, so old packets never count as his (R2-SESSION-1015, High / Medium).
- Second game EN: another player's unit, unless of a hero's class number, has its clothes sent by 0x9c only while he does not know it; a later change is not told him (Medium). Marks 0xffb of the full state leave out worn slot 3 (+0x214) (R2-SESSION-1018, High / Medium).

- Second game (EN; RU blitters equal, RU unit shadow not read): a unit drawn mirrored has its shadow mirrored too, leaning to the same side. An air unit's (Medium: class) has no lean, only a side shift. Sack and structure shadows are not mirrored (R2-ENGINE-6700, High / Medium).

- Second game (EN; RU bodies equal): when part of the window is uncovered, its paint message copies just that rectangle from the last finished picture and draws the pointer; nothing is drawn anew. Without focus (Medium) it copies nothing (R2-ENGINE-6705, High / Medium).

- First game: a row of section `Outposts` in a mission's `<n>.ini` is `name;count;x;y;radius`. An absent number is 0, an empty one -1, a word 0. Every row makes one outpost of the computer Player `Outposts`; its first units come at the 121st step (MISSION-286, High).
- First game: at a LOAD the list of sacks and the lists of effects are emptied, then filled by the count in the save. An empty reference takes a place too (SAV-2054, High).
- First game: a new client's line number is a free place (low word) plus a serial number (high word) that starts at 0x3bef and grows by 1 with each join. A lost client's place is used again, his number is not. The new line starts with empty queues (SESSION-430, High).
- First game: a line that fails twice is closed once; its player ends once and its object is freed once (Medium for two threads at one moment) (SESSION-433, High / Medium).
- First game: a Shop that nobody sets has a value limit of 10,000,000. The filler reads a copy of the limit that a LOAD does not restore, so a loaded Shop of a network map fills its shelves with the limit 10,000,000 (Medium: whether play can load such a map is Unknown) (SHOP-412, High / Medium).
- First game: the arrays by number of the uncalled script loader and of the uncalled group filing grow to any number; the places between are zero and no large number is refused (TRIG-348, High / Medium).
- First game: the rows of a group section in a mission's `<n>.ini` are `name;count;x;y;radius` too. An `x` of -1 (empty) takes the place of the first row whose `x` is not 0, an absent `x` is 0; an unknown name makes no unit (MISSION-287, High).
- First game: for each line the server counts the bytes sent: this tick, last tick, sum, maximum and number of ticks. Nothing acts on the counters (Medium) (SESSION-431, High / Medium).
- First game: the script's number tables are not in a save. A LOAD fills them from the numbers of the loaded units, groups, players and structures; the last of equal numbers counts. A unit made in play is given no number (Medium) (SAV-2053, High / Medium).

- First game, own TCP/IP: a program that connects and stays silent holds one of the places as long as its line stands; no timer was found. It gets no message meant for all players (Medium). A player who stops reading may hold the host (Medium: no run; the send runs on the thread of his window) (SESSION-448, High / Medium, amended by SESSION-466).

- First game: the 8 by 8 cell block table that wakes computer groups has one spare block on each side. Marks of a human's unit in the playable rectangle never leave it, on a 256-cell map too, and marks in the spare blocks wake no unit inside it (Medium that no unit stands outside the rectangle) (AI-1743, High / Medium).
- First game: kills by kind are not kept for the unused `Stats.lst`. Each player's number of killed monsters is kept, saved and shown on the character page (MISSION-307, High).
- First game, map shop: each customer has his own list of the goods, copied at entry, so another's purchase shifts none of his rows. Taking a good that is gone only sends him the shelf again; a take is cut to the pieces left. Empty goods leave the shelf at the end of a visit (SHOP-432, High).
- First game: a map shop or an outpost at health 0 works on: entering, buying and sending out units test no health. A map inn has no use at any health. A map object is deleted only with the whole world (Medium: no other way found) (UNIT-881, High / Medium). A usable shop hit permits the Use cursor without a health test (Medium). Hit availability at zero health remains open.

- Second game (EN = RU) end of an effect, a group or a player: the thing is ended whether its list holds it or not, and only the first entry that names it goes. An effect held twice leaves a dead address in the unit's list (R2-ENGINE-6580, High / Medium).
- Second game (EN = RU) script checks 9, 11 and 13 to 17 with nothing to measure: 15 and 16 give 255; 9, 14 and 17 give 0; 11 and 13 write nothing. None of the seven asks whether its unit lives: the place and pack of the body count (R2-ENGINE-6581, High / Medium).
- Second game (EN = RU) script gifts and takings: a gift goes into the pack of a unit, living or dead. Actions 13 and 38 take one piece; 38 takes one from each carrier in the world's unit list (Medium: the list). A wrong item number does nothing (R2-ENGINE-6582, High / Medium).
- Second game (EN) copy of an item: all four item classes copy price, number, marks, shelf tag and each effect as an object of its own. A weapon's spell is made anew from its spell number alone. A split takes one piece and tests nothing (R2-ENGINE-6583, High).
- Second game (EN = RU) network-game shop: each shop step ends the deal of every customer whose player has byte +0x43 = 0 (read as gone: Medium). The customer behind one taken out is passed over until the next step (R2-ENGINE-6584, High / Medium).
- Second game (EN) computer's gatherers of units, around one unit and around a list, have no way in (Medium: no call or stored address found). The one around a unit, read here, would hold a large unit once for each of its cells (R2-ENGINE-6585, High / Medium).
- Second game (EN = RU) empty steps of sacks, items and effect records. In the kill route read, in a network game, only a humanoid killer is paid the gold; a plain creature's routine for it is empty (Medium: other ways of gold not looked for) (R2-ENGINE-6587, High / Medium).
- Second game (EN) shelf message: shelves and deal table go to the one player who owns the customer's unit. Without a player the program logs an error and sends the list to everyone in the game. An empty place is sent as a blank item (R2-ENGINE-6589, High / Medium).

- Second game: one sound stands for all water-kind cells near the view and one for all burning cells; the nearest cell gives the loudness, all cells weighted by their loudness the side. They change when the view moves or the animal timer is due, which with no animal near is at every scan, and stop with no such cell near (EN) (R2-ENGINE-6670, High / Medium, amending R2-ENGINE-2803).
- Second game: motion over plus and minus changes only the picture; the press and its repeat change the value. A question over the character list stops motion, press and release there (EN) (R2-ENGINE-6675, High).
- Second game: ten list readers of the client test no bound; a wrong number reads the memory beside the list (EN) (R2-ENGINE-6680, High).

- Second game EN: a person whom an Outpost brings back gets the pattern's values and things, but not the attack kind +0xb6. A weapon taken off at death leaves it 0: no weapon skill grows (Medium: nothing sets it again; such a person in play) (R2-ENGINE-6761, High / Medium).
- Second game EN: no routine at L13163..L25848 asks a map object whether it is an item (+0x28) or uses a unit's slot +0x60, so no rule rests on them (Medium: calls of the form register plus offset, receivers placed by routine) (R2-ENGINE-6764, High / Medium).
- Second game EN: LOAD makes a new server state before it compiles the script, so drop places (action 65538) are not added twice (Medium: a save holds none). A won mission empties the list. Its holder is the map loader (R2-ENGINE-6765, High / Medium).
- Second game EN: an armour that a save puts in a person's weapon place is used as a weapon: a strike reads its spell 24 bytes past its end. At his death it can go into the sack and stay in his hand, and the body's end destroys it (Medium) (R2-ENGINE-6766, High / Medium).
- Second game EN Winsock server: a join that comes before an accepted login is passed over without an answer or a log line. The connection keeps the login name at +0x2a0; games over DirectPlay hold -1 there and need no login (R2-SESSION-1045, High / Medium).

- Second game: the parts of a shop answer a number: 2 the hero's row, 4 the deal table, 5 to 8 the shelves, 100 the keeper, 101 the buttons; the order that moves an item carries the numbers of both places and is not sent when an item is put back on the shelf it came from; 100 and 101 move no goods; when the pointer comes to the keeper the lit button is taken back (R2-ENGINE-6734, High / Medium).
- Second game: a network connection has no packet records in store at its start, makes one whenever the store is empty and puts it back after use; the store is freed only with the connection object at the end of the program, so it never shrinks; a record holds 142 bytes of data and a longer message is parted (R2-SESSION-1037, High / Medium).
- Second game (EN; RU loaders equal) lists of unit kinds, structures and missiles have no fixed limit: a record stands at its ID, a gap holds nothing, the later of two equal IDs counts. Two readers do not test a gap (crash: Medium) (R2-ENGINE-6821, High / Medium).
- Second game (EN; RU ends equal) only a shot can ask to leave the client's list; unit, sack and structure never do. An object's end frees effects, marks and pictures and stops no sound (cry runs on: Medium); grids are cleared next frame (R2-ENGINE-6824, High / Medium).
- Second game (EN = RU) inn: the ends of page and parts run as the program closes, free pictures, sounds, offers and rewards and send nothing (Medium: child ends unread). The one key answered is Escape. The character panel takes no left press (R2-ENGINE-6829, High / Medium).
- Second game (EN; RU in part) a new light of day only frees unit kinds' colour rows; a variant's 16 rows are made anew at its next draw. In stone, a kind with own palettes takes its first. Pictures of worn things take no light of the hour (R2-ENGINE-6832, High / Medium, amending R2-ENGINE-6556).
- Second game EN: nine second makers of inn parts and picture records have no way in (Medium: computed calls). Those of the inn set no rectangle, and those of its four parts no page either; the picture ones leave fields unset (R2-ENGINE-6828, High / Medium).

## Unread routines of the client, fourth part (first game)

- First game dialogs of the tables L25232 to L12929 are made anew at each opening and deleted at the closing, so an unconfirmed entry is lost. Two objects stay: the Drop Gold box and the server console. No third was found (Medium) (MENU-614, High / Medium).

## Unread routines of the client, sixth part (first game)

- First game: of bodies in one draw plane on one cell one is drawn, the last written: the higher group (id/16 modulo 17), in a group the older. A stage-1 body is in the living units' plane, not in that of later corpses (in play: Medium) (ANIM-670, High / Medium).
- First game: a held mouse button repeats in 7 of 96 window classes: characteristics panel, pack, two item strips of the shop, spell book, text box, scroll bar. The panel acts on the button now under the pointer (MENU-635, High / Medium).
- First game: a group that a script turns into an outpost's stock is counted by class and by the low byte of the row: Units first, then Humans, by sixteens of the row number. Rows 256 apart would count as one kind (Medium that such rows are met) (MISSION-321, High / Medium).
- First game LOAD: every number of an armour or a shield comes from the save but two: the row address is made again from the row number, and the byte `+0x4c`, a map shop's count of customers, starts at 0 (SAV-2088, High).
- First game, own TCP/IP: the host sends on the thread of his window over a socket that waits. A client whose machine stops taking data should stop the host's game and the packets of all others (Medium: no run); the program has no packet queue and no send time limit (SESSION-466, High / Medium).
- First game: a return to the main menu deletes the server object with its lists, script, map and spells; the next game makes them anew. The emptied holder of the world lists and the `Data.bin` tables stay (SESSION-467, High / Medium).
- First game: script numbers of units, groups, players and structures are whole 32-bit numbers; 0, negative and large ones are ordinary, and two different ones never fall together. A unit numbered 10001 or more cannot be named by a script (TRIG-383, High).
- First game: units, humans, buildings, items and spells keep the address of their row. A table changes its length only while the tables are read, before any world exists (Medium: direct calls) (DAT-121, High / Medium).

- First game: no list or table of a running script goes into a save: the script's archive routine moves fixed fields, and no call of the containers' writers was found (Medium). They are built again from the map, and a running script does not change them (Medium). One keyed table class of the script is never made (TRIG-388, High / Medium, amending SAV-2006).
- First game: a freed place of a list goes to the head of the free chain, and the list's memory is given back when its last place is freed. This holds for 14 lists of one shape and for the keyed table that was read (MOVE-561, High, amending MOVE-522).
- First game: a second network game of one run starts with new lines, places and byte counters. Kept are the serial number of joins, the spare packets, the drop time of a modem (10 s) or of `-waitforever` (none) and, after an earlier local game, the old local line, for whose waiting records no reading path was found (Medium; Medium that they grow in number) (SESSION-471, High / Medium).
- First game: a campaign opens no network session. Its commands go over two line objects inside the program. Pump, send and close test the connection's state first and do nothing (Medium after a visit to the network pages) (SESSION-472, High / Medium).
- First game: the arrays of goods, customers, men for hire and map data grow by an eighth of their size, at least 4 and at most 1024 places. New places are zero, no limit is tested, and taking rows out moves the rows behind to the front (SHOP-452, High).
- First game: the extra records of cells stand in a table of 100 chains, found by the cell number, one record per cell at most and without a limit. A record that becomes empty is taken out (TERR-423, High).
- First game: class slots answer what an object is: item, unit, humanoid, building, and for buildings outpost. Spells, effects and the sack answer no. No routine found asks a world object the item question (Medium) (UNIT-901, High / Medium).
- First game, DirectPlay without guaranteed delivery: a packet is sent again after the latency the driver reports, 1 s for a modem; no answer time is measured. The command-line option `-waitforever` turns the drop off for a joining client (ANIM-705, High, amending ANIM-607).

- Second game EN shop: each opening starts anew: shelves refilled, deal table empty, first shelf chosen, first cell 0, no lit button. The hero row opens at the first member's place, not always the shown hero's; the keeper's counter is kept too (R2-ENGINE-6850, High / Medium).
- Second game (EN = RU): a shop always opens with its first shelf, fixed by the program: town 1 Armor, Kaarg Armors, the Druids Armors and weapons. Neither the last visit nor the goods decide (R2-ENGINE-6850, High).
- Second game EN first Inn: each visit starts lists, chosen person, buttons, candle and cauldron anew. The keeper's running gesture is kept and restarts from its first picture without the starting sound (as seen: Medium) (R2-ENGINE-6851, High / Medium).
- Second game EN: leaving a mission or a new map clears no armed order or lit button (in play: Medium); opening an Inn or shop does. The face turned by Tab is not reset between missions. Allowed buttons are recounted at a selection (R2-ENGINE-6853, High / Medium). The small map, and Guard, Stand Ground and Retreat with the book shut, leave the mark of an armed scroll (R2-ENGINE-6853, R2-ENGINE-7948, High).
- Second game EN strips and panels: constant slots +0x88 and +0x8c answer the cell at a point with -1, none (real strips answer for themselves); +0x80 of the hero panel is 1, taken as the source "worn" of a held thing (Medium) (R2-ENGINE-6854, High / Medium).
- Second game EN: main menu and documents page fill the screen black when they open, so black, not the last picture, surrounds them on a larger screen (Medium: no smaller clip). Closing documents repaints the map view and side panels (R2-ENGINE-6855, High / Medium).
- Second game EN: Load, Save and sound boxes are new at each opening, so typed text, chosen row and list place are gone (deletion of sound: Medium). Drop Gold and the generator are made once and keep what opening does not set (R2-ENGINE-6856, High / Medium, partially retracted: which maker is Load and which Save).
- Second game EN: the end of a session has no call that empties the server's quest entries; they go at a map's loading or when a running server drops the player. So a LOAD after leaving a game finds the old entries (Medium) (R2-ENGINE-6859, High / Medium).

- Second game: animal sounds near the view come from three groups by the cell's object: `DeadObject` and more than one phase, `DeadObject` and one phase, `FireObject` -2 without `DeadObject`. A draw over all such cells picks the group, the hour day or night. A draw can take the first sound of the next folder (1 in 7 to 1 in 11 by group and hour, never for the third group by night); the pause is 5 to 9.7 s (R2-ENGINE-6790, High).
- Second game: a default hero name is replaced at the opening of the character page by line 20 of `npcnames`, always the same; outside the campaign the field opens empty; a click on a figure writes its own line over a default name only (R2-ENGINE-6791, High).
- Second game: connection values are read from the registry without a test of type or result: a missing phone number repeats the one before it, any `phonebooksize` is obeyed, an over-long value is refused (Medium); the store copies texts unmeasured (R2-ENGINE-6792, High / Medium).
- Second game (EN): a damage number stays when its unit leaves the client's table; for the rest of its 1000 ms its place is read from the freed unit (what is seen: Medium) (R2-ENGINE-6793, High / Medium).
- Second game: a burning cell goes out only at its 22nd tick. Once the burnt bit is set, a second fire changes nothing; before a Fire Ball's step 8 it starts the count anew; ground of kind 8 to 11 without an object takes each new Fire Ball anew (R2-ENGINE-6799, High).

- Second game (EN = RU): a LOAD gives 0 to unsaved fields the maker sets: a summoned creature is saved but leaves its caster's count, a map unit loses Inn offer marks. +0x150 stays unset; no harmful use found (Medium) (R2-ENGINE-6881, High / Medium).
- Second game EN: shop stock, shop magic and the random sack can draw the last row of a list. The sack skips first rows of weapons and armour, not shields: no BareHands, Ring or Amulet (row names Medium) (R2-ENGINE-6882, High / Medium).
- Second game: EN and RU have equal archive bodies, names and schemas for 28 classes, one signature and one least version, so each should LOAD the other's save (a whole save Medium: not run) (R2-ENGINE-6884, High / Medium).
- Second game (EN; RU calls not listed): a spell on the ground can pass a question to the spell it carries (slot +0x38 to +0x3c), but no call was found that asks an area, so nothing in play depends on it (Medium) (R2-ENGINE-6885, High / Medium).
- Second game EN shop: a request names a shelf place, not the piece. A piece another sold out keeps its place with number 0, so the second buyer gets no wrong piece (Medium): he gets nothing and his shelf again (R2-ENGINE-6886, High / Medium).
- Second game: an EN and an RU program look for the same network games and no version test was found in the join (Medium). 96 of 106 message kinds have one length; the ten with a text do not, and the join holds one: the map's name (R2-SESSION-1075, High / Medium).
- Second game (EN; class equal in RU): the first 0x9c about clothes that a program which has sent none receives is read 22 bytes short: that person gets no clothes, the rest is taken as messages. The next ones are whole (Medium: play) (R2-SESSION-1076, High / Medium).
- Second game EN: a leave that still waits at the program's end does no harm. The ended message object keeps a full table of the base class, so one byte 0x97 goes into packets that nobody sends, and the log gets the line about the player (R2-SESSION-1078, High / Medium).
- Second game (EN = RU): the host's own player gets messages in the same packets as others, handed over in memory, not packed or sent by transport. With the other end gone the packet is dropped, unreported (Medium) (R2-SESSION-1079, High / Medium).

- First game, tables of the map view: no limit but the 16-bit number. A record for a unit number already there updates that thing. A shot takes the next number untested, so after 65,536 shots a former one still there is replaced and not freed (Medium) (ANIM-710, High / Medium).
- First game: the end of a dialog gives memory back; no message, setting or pointer call is in it. One end among 60 class tables, the school room's cell view, stops its sound; the end of the map dialog also closes the handle of its search thread (MENU-674, High / Medium).
- First game: neither the clean-up at a map end nor the reset of a LOAD disarms a pressed command. The armed command and the lit cell of the command panel stay until a click that selects or orders, the right button or a command without a target (in play: Medium) (MENU-676, High / Medium).
  After LOAD an armed attack still acts: the first ground click moves the units the file selects and then ends the mode. (MENU-676)
- First game screenshot: the whole visible screen in 24 bits, with the pointer (Medium). Rows are taken at the screen width, not at the row length the system reports. Ctrl and numpad plus store a picture in each frame until Ctrl and numpad minus (SESSION-477, High / Medium, amending SESSION-401).

- Second game EN, end of a won mission: no step takes a thing from a hero's pack or changes what he wears. Goods still on a shop's table are lost. A scroll being cast goes back to the pack. That the unread callees leave the pack alone is Medium (R2-ENGINE-6940, High / Medium).
- Second game EN shop: a sold-out piece reaches every customer's screen as an entry of number 0: its place shows bare ground, no picture, price or text, and nothing can be taken there. One with effects may move to another place (Medium) (R2-ENGINE-6941, High / Medium).
- Second game (EN = RU) film: while the main window has no focus the film stands: no frame, fade or pan goes on, and it resumes at the same frame. Alt or any key pressed before the switch has already ended it. Sound and a lost screen: Medium (R2-ENGINE-6942, High / Medium).
- Second game (EN = RU): no map or script marks a group to stay empty (Medium: other writers). A computer player's group stays when its last member dies, a human player's is deleted. The list made beside it holds the sacks on the ground (R2-ENGINE-6943, High / Medium).
- Second game (EN; RU but the join) network game: a newcomer who gets the number of a player who left takes over no quest, notice, friend or foe, unit or knowledge of things from him. That no other table goes by number is Medium (R2-ENGINE-6944, High / Medium).
- Second game EN network server: its next map, won or not, goes through the same leave as a campaign win. Script state and drop places are cleared and made anew, so no place stands twice. That no other way leads to the next map is Medium (R2-ENGINE-6946, High / Medium).
- Second game EN: wearing a weapon makes its spell from its effect (LOAD puts the saved one back); taking it off destroys it. Each use writes the power fields anew from the user, so a copy acts alike (Medium: other readers) (R2-ENGINE-6947, High / Medium).
- Second game (EN; RU but the leave): the killed drop worn things and pack as a sack, not the book; NPCs and +0x1a0 units drop neither. A hired man let go at a win is destroyed with all he has: no sack or gold, and no message (Medium) (R2-ENGINE-6948, High / Medium).
- Second game EN network game: a join under a name in use, a computer player's too, is refused; the same character (Medium: two identity words) whose connection is gone takes his old place. So joins give no name twice (R2-SESSION-1092, High / Medium).

- Second game EN quests: notices are marks per player, sent once in 16 session ticks. Two quests of one player that end alike in that time give one text; done and failed give two. For a number no player holds the marks are cleared unsent (R2-ENGINE-6945, High).

- Second game (EN): menu, question and settings boxes are made anew by their message and freed at the close, so a chosen row or a half typed name in one is gone (every one: Medium); twenty pages (squares, shops, inns, character pages, map, credits, Hall of Fame and others) are kept (R2-ENGINE-6910, High / Medium).
- Second game (EN; RU in part): the character sheet and the character list keep the lit mark of a button at the close: the button that closed the page is lit at the next opening until the pointer moves (as seen: Medium) (R2-ENGINE-6911, High / Medium).
- Second game: a tune missing in `music.res` raises a file exception; in a window message that gives a box without text, cuts the page's opening short, and the program goes on (both: Medium); in the step of the game loop it ends. A missing effect is silent and tried at each play (R2-ENGINE-6914, High / Medium).
- Second game: a second press of Sell or Buy before the answer sends a second order, which names the unit and no goods; the server finds the goods gone and pays or takes nothing twice (R2-ENGINE-6916, High).
- Second game (EN; RU in part): message 0x88 for a spell a unit has already sets the time of its one mark anew; other spells get marks of their own. The cast pictures of eleven spells would add a mark at each step without a look, but with the installed table they get life 0 and add none (R2-ENGINE-6918, High / Medium).
- Second game (EN; RU in part): a change of owner leaves the number of a unit; it is still drawn and its digit still chooses the unit (in play: Medium). Death takes it off (R2-ENGINE-6922, High / Medium).
- Second game (EN; RU in part): a box opens with the keys on its first enabled control that takes keys, by order of making. Enter at once says Yes to the deletion of a save or a character (as seen: Medium) (R2-ENGINE-6912, High / Medium).
- Second game: Alt+S with a file that cannot be made or written gives a box (as seen: Medium), the program goes on and the number is spent; a cut file stays when the disk is full. In the shots of each tick a file that cannot be made ends the program (R2-ENGINE-6915, High / Medium).
- Second game EN: an item number without a record is read as 3 bytes; only a counted piece in a list with no extra byte is that long, else the next item starts inside it (what shows: Medium). A shop drops the piece; a card has empty text (R2-ENGINE-6972, High / Medium).
- Second game EN: heropicture.txt gives no face. Its line, chosen by the weapon, names the map body folder of a hero, so a longer file adds nothing past line 30. The list L26921 holds not hero pictures but the 16 folders of the materials (R2-ENGINE-6973, High, amending R2-ENGINE-6820).
- Second game EN: the end of a mission frees the picture lists of map objects, structures and missiles; unit kinds keep the record and lose the pictures. A second load without that would double the map objects (no way to it found: Medium) (R2-ENGINE-6975, High / Medium).
- Second game EN: beside the view step and map ends, a client object goes by message 0x6a (its number), a body health below -600 (number under 0x6000), 0x97 (things of a player who left) and an inn end (no other way found: Medium) (R2-ENGINE-6976, High / Medium, amending R2-ENGINE-5139 and R2-ENGINE-6824).
- Second game EN: the class of a client object is asked for only as structure, unit or flier, 23 tests in 17 routines. A bridge passes as structure, a flier as unit. Nobody asks for sack, bridge or shot by class (other ways to tell them: Medium) (R2-ENGINE-6977, High / Medium).
- Second game EN hero row of shop and inn: people stand in the walk order of the client's table: of the numbers 1 to 15 the last put in is first. The fallen are left out, the petrified are not. The second list, of hires, is used by nothing (Medium) (R2-ENGINE-6979, High / Medium).
- Second game EN campaign texts: an empty failure text 2 to 4 is replaced by a common line. From 5 on, and for objectives from 0 on, the first gap ends the list; later sections are never loaded. A reason past the list is not tested (result: Medium) (R2-ENGINE-6974, High / Medium).

## Unread routines of the client, seventh part (first game)

- First game random sack of a multiplayer map: up to 3 things, each weapon 40%, armour 25%, shield 15%, potion 20%. No ring, amulet, staff, book, scroll, quest item or magic; price at most 500 except after 50 refused draws (potion 20) (ITEM-468, High / Medium).
- Map file unit on a border cell: moved into 8..size-9, then tested; only a taken or blocked cell removes it (ROM1, mission and multiplayer). ROM2 EN moves it too, but with Session +0x74 set a row under 12 is refused (R2-ENGINE-2094) (TERR-408, High / Medium).
- First game multiplayer: a kill of a non-humanoid creature pays its whole XPvalue in gold to the killer's Player, if the killer is a humanoid or a hero. The creature's owner is not asked and loses nothing. A creature that kills pays nobody (HERO-349, High).
- First game: the class slots for a turn, a step and a kill are empty in the four item classes, so no piece changes through them. The walks that call them go over units, buildings, temporary casters and effects (ITEM-508, High; no other call: Medium).
- First game: "Rating" in the unused statistics file is the hero's field for what a kill of a creature is worth. For a person it is 1% of his skill experience when he was made or last used an item, so "Best Rating" would have rows (MISSION-351, High / Medium, amended by HERO-453).

## Readings of routines without a claim, part s (first game)

- First game, DirectPlay host: a packet whose sender has left the table of lines is dropped with a warning. So a late packet of a gone player does not reach the one who took the place (Medium: it needs that DirectPlay gives no old number again). A program with one line does not look at the sender (SESSION-481, High / Medium).
- First game, map shop: a good that another customer bought out stays as an empty cell without picture, number, price or hover text, and nothing can be taken from it (SHOP-463, High).
- First game, key `Humans` of a mission's `.ini` file: no limit of rows. People are seated in file order after the party; one without a free cell is deleted without a message (MISSION-336, High; made again at a new seating of the party: Medium).
- First game: a player who enters a running game is told of units, bodies below stage 5, structures with durability, sacks, lasting spells on units and spells lying on cells; not of shots in flight (SESSION-482, High; shots: Medium).
- First game, map shop: without an open visit Buy and Sell do nothing and Undo logs a line. Leave on a network map seats the unit again though it never left, so that it stands in the list of units twice (Medium in play). A visit belongs to the Player, not to the unit (SHOP-462, High / Medium).

ROM1: LOAD (units, persons, buildings, spells, armour, shields, weapons), a spell by number and the effect kinds use a `Data.bin` row number without a test against the count (effect in play: Medium). A name search and a new building test (DAT-136, High / Medium).

## Readings of routines without a claim, part t (first game)

- First game: the sections of all missions' `.ini` files share one table without a limit. A replaced section stays in memory; the table ends with the session (MISSION-341, High).
- First game, network: a line's packets, the free packets, the new and closed lines and the table of connections each have a lock; all other lists are used by the main thread only. A line cannot be closed twice by two threads. A modem close or a failed thread start can stand still (SESSION-486, High; the standstills Medium).
- First game, map shop: the shop's own goods on the table of a customer whose line is lost are deleted with it. The shelf keeps the lowered counts for everybody until the shelves are filled anew (SHOP-467, High).
- First game, hire list: the 15 units shown are made for the visit and stand in no list of the world. The hire or the building's end deletes them; a repeated list request before that leaves them in memory. Their 15 thing numbers come back only with the next game or a LOAD (TAVERN-241, High).
- First game, LOAD: the script finds a dead unit still, because the list of dead is one source of its number table. A name that is gone drops the condition or instant, and later conditions move up a slot, off their saved values, which the next pass writes anew. The fired-once flags are kept by the trigger's place and do not move (TRIG-403, High / Medium). The join moves the actor into a new group. A shipped loss of the named group by transfer remains unverified.
- First game: when the world is emptied each thing leaves its list before it ends, and an end that reaches map or script tests a pointer that is 0 once these are gone. No double end was found (UNIT-916, High / Medium).
ROM1: no network record is kept whole through the copy routine of its class. Of 720 calls through slot +4 only 10 hand over no delete argument, none on a record. A slot address first put in a register would not be seen (Medium) (SESSION-496, High / Medium).

- Second game (EN): on the generator's second page, the character page and its list the second press of a fast pair is lost on the picture buttons and the skills; it stores nothing and its release does nothing. Plus, minus and the list take it (R2-ENGINE-7000, High).
- Second game (EN): the client numbers a cell of a lasting area x OR 256y and tests no edge; past the left edge the area marks columns 252 to 255 of its rows, and its cells inside the map on even rows go one row down. Not expected in play (Medium: border of 8 cells) (R2-ENGINE-7003, High / Medium). The client dispatchers at EN L27892 and RU L27893 correspond (R2-SESSION-530). The area calculation was checked in EN only.
- Second game (EN): the client's table of units is emptied at once at a join, at Back on the character page and at the opening of the main menu; that frees no unit, the one shown there is freed next. A number met again finds the same unit (R2-ENGINE-7004, High / Medium).
- Second game (EN): Stone Curse picks a unit's colours, invisibility the way it is drawn, apart from each other: a petrified unseen unit that is drawn at all (its owner shares sight) is grey and half through (as seen: Medium) (R2-ENGINE-7005, High / Medium).
- Second game (EN): a full deal table takes an item only beside one of the same item word and source without flag 0x20; effects and price are not compared. A worn item is refused beside the hero's own equal one (in play: Medium) (R2-ENGINE-7006, High / Medium).
- Second game (EN): no click, drawing or list asks an object for one of the eight picture classes or for CPlayer (Medium); units and structures are asked for (R2-ENGINE-7008, High / Medium).
- Second game (EN): the credits with an empty file close at once; a last row without a line end is not shown; a missing picture ends the program and too wide a row loses both ends (both: Medium) (R2-ENGINE-7009, High / Medium).
- Second game (EN): under a box over the generator's pages or the character page no ground is kept, and the next idle step paints the page again; no trace of the box and no motion under it (Medium: parts cover the page, every box uses one loop) (R2-ENGINE-7010, High / Medium).
- Second game (EN): the program's window keeps the label and the file name of the save last chosen, 256 bytes each, both empty at the start; no copy tests a length (a longer label in play: not reached, Medium) (R2-ENGINE-7012, High / Medium).
The statistics array cleanup walks backward from count minus one and releases each non-null row before ending the array (MISSION-307).

- ROM2 EN group readout scans bits 0 through 31 and returns −1 for an empty mask. (R2-ENGINE-6922)

- ROM2 EN save button L2.25646 requires slot +0x20 to accept 4 before the Enter handler can send the control message. (R2-ENGINE-6912)

- ROM2 EN bolt cleanup empties the two eight-byte arrays at +0x90 and +0xa4 before calling the helper on +0x7c. (R2-ENGINE-6918)

- ROM2 EN map and unit picture ends run distinct cleanup calls before releasing the +0xc string and ending the base. (R2-ENGINE-6975)

- ROM2 EN shop and inn hero insertion passes the previous count as the slot and returns that index. (R2-ENGINE-6979)

- ROM2 EN message ends here converge on table L27894. Their deleting wrappers free self only when argument bit 0 is set. (R2-SESSION-1078)

- ROM2 EN the eight individual strings and the eight text tables have separate end callbacks. The table end guards each call with its own bit. (R2-ENGINE-6558)

- In ROM2 EN the destructor of the holder of worn things (table L27891) deletes each item and zeroes its slot. The holder appears unused (Medium) because the EN section scan found no direct caller of its maker. (R2-ENGINE-6948)

- ROM2 EN three shop deleting wrappers run the type end before testing flag bit 0 for release of the receiver. (R2-ENGINE-6381)

- ROM2 EN wrapper L2.18632 forwards three arguments through +0x6c to the shop path that first searches for the customer. (R2-ENGINE-5971)

- ROM2 EN the send and release paths share an active-record test that requires transport +4 and the first record dword both equal to 1. (R2-SESSION-1015)

## Dialogs, pages and settings of the client, unread routines (first game)

- First game: options are read from the registry at the start and not tested. A number outside its button group marks no row, and Ok stores it again. Play takes a wrong retreat value as 0, a wrong formation as 1, an autohealing value of 3 to 100 as that per cent of mana, and keeps the old value for any other (MENU-693, High / Medium, amending MENU-484).
- First game, last line of the server console: "monsters" counts all living units on the map, heroes too; corpses and sacks have their own numbers, and a sack counts as one. "cpu" is the time spent in 16 world steps, in ms, divided by 10: a per cent only at 16 steps a second. It is painted once in 16 steps while the window has the focus (Medium) (SESSION-493, High / Medium).
- First game screenshot: all memory of a picture is given back when its file could be opened. If it cannot be opened, three bytes per pixel stay lost until the end of the program. If the memory is refused, the copy writes to address 0 and no file is made (as seen: Medium) (SESSION-492, High / Medium).

- Second game: in the 142 installed maps no two units, buildings, checks or actions share a number and no group has two owners, so "the last wins" decides nothing. Unit numbers over 10,000 aside, one is missing: a check in map 42 (R2-ASSET-681, High).
- Second game (EN; RU but one trigger of map 52): checks 15 and 16 stand in 51 campaign trigger conditions. 48 ask for nearness and are false with nobody there; three ask for distance and are then true (maps 21, 63, 85; in play: Medium) (R2-ASSET-682, High / Medium).
- Second game EN: asking a table for a number it does not hold leaves no entry (connections, quests, Inns, offers, rewards, script names). A store under a used number replaces the value. No count is a limit; a client who leaves is taken out (R2-ENGINE-7030, High).
- Second game EN: a LOAD does not enter a map's Inns in the quest table (High). In a fresh program that loads a hosted save, no bring, escort or unit quest could then be met at an Inn (Medium: that such a save loads was not followed; no run) (R2-ENGINE-7031, High / Medium).
- Second game (EN; RU in part): in a film the main thread serves only window messages: no session tick, no client message is taken in; network threads were not read. It waits without a pause (High). No film over a running map (Medium) (R2-ENGINE-7033, High / Medium).
- Second game (EN = RU) shop: Buy and Sell take a thing out of the table by the thing itself, not by kind or name. The search would pay for a thing it does not find, but both take each thing from the same list they search, so it is always there (R2-ENGINE-7034, High).
- Second game EN: 33 uncited routines from L26922 to L26923 that do nothing or give 0 have no rel32 call or jump and no stored address, so no order, event or question of the game ends in one of them (Medium: computed calls) (R2-ENGINE-7035, High / Medium).
- Second game EN: 18 deleting forms of page parts, lists and the shop free the memory only on a mark. A second end does no harm to lists and an item's effects, but frees an array twice. No second end in play was found (Medium) (R2-ENGINE-7038, High / Medium).
- ROM2: a caster can be hit by his own area spell: the hook applies the effect before any caster, owner or relation test. A lasting area reaches a walking caster, never a flying one; an instant or row area reaches both. EN = RU. (R2-ENGINE-7101, High).

- ROM2: units of movement kinds 1 and 2 cross a bridge laid over nonzero type-3 cells: the building's own start clears plane bits 1 and 4 and turns terrain byte 5 to 0x20. Medium that no cell entry exists before that pass. EN = RU. (R2-ENGINE-7102, High / Medium).

- ROM2 EN: only a server without a player (mode 3) writes character files, on a map with word 0x84 above 1 and with -saveonserver, -internetserver or its box set. Campaign (word 1 in its maps) and host never do. RU: Medium. (R2-ENGINE-7103, High / Medium).

- The selected spell at character section E +0x1c survives EN party placement and feeds the range test. (R2-SESSION-517)

- Second game, network play: a sight bit that a unit or a sack gains sends the update saved for that player and clears it; a lost bit sends nothing; the campaign does not compare the bits (R2-ENGINE-7140, High).
- Second game: of two buildings that overlap the second holds only its cells before the first common one; the end of the second frees cells of the first too (in play: Medium) (R2-ENGINE-7141, R2-ENGINE-2287, High / Medium).
- Second game: a unit in the fog, or an unseen one on the ground, has no box for the pointer and cannot be aimed at; an unseen flier has one (EN) (R2-ENGINE-7143, High / Medium).
- Second game: a campaign victory writes no movement word of a hero inside a shop or inn; a network game puts him back on the map and writes them (R2-ENGINE-7144, R2-ENGINE-6253, High).
- Second game: a talk takes the first unit with the speaker's number in the client's table; an Inn's NPCs are deleted when the Inn is left (R2-ENGINE-7145, High / Medium).
- Second game: the pointer's step runs the music, so a missing next tune ends the program in the game loop (no outer catcher: Medium); inside a window message a box comes and the program goes on (R2-ENGINE-7146, R2-ENGINE-6914, High / Medium).
- Second game: order modes 3 and 7 send at once and store mode 0 again, so no pointer picture belongs to them (R2-ENGINE-1190, High).
- Second game: Load opens with the save written last chosen, Save with the Empty Slot (EN; RU Load equal) (R2-ENGINE-7148, R2-ENGINE-6856, High, partially retracted: which maker is Load and which Save).
- Second game: a caster's cast record gets a life above 0 only for flying spells; no spell that marks a unit flies, so its cast picture adds no mark (R2-ENGINE-7150, R2-ENGINE-6918, High).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-929, High).
- Second game: the storm sound is that of Blizzard, entry 523, started by the cell picture 23 at its count 8; no weather sound was found (R2-ENGINE-6670, High / Medium).

## ROM1 program paths

For release over the Escape menu, see the [related rule](../menu/format.md#rom1-program-paths) (MENU-460).

For host connection limits, see the [related rule](../session/format.md#rom1-program-paths) (SESSION-451).

For panel state after town LOAD, see the [related rule](../sav/application.md#rom1-program-paths) (SAV-1486).

For map cleanup at mission end and shutdown, see [world teardown](../unit/format.md#rom1-program-paths) (UNIT-953).

## ROM2 static cases and limits

- RU dedicated server requests the next map automatically after both lists drain. EN server-only returns to menu on the traced message path (R2-ENGINE-5766). (Medium, R2-ENGINE-4581, R2-ENGINE-5616, R2-ENGINE-5766).

- EN CROSS2: after Space the original hero returns and the raised unit stays, given a separate raised object and a valid return request. (Medium, R2-ENGINE-5771).

- EN Quest Meta2 adds one then spends one with no skill change. RU cooperative pickup keeps it. RU deathmatch and teamplay pickup immediately adds ten to five skills up to 100 and keeps no item, assuming the mode mapping. (Medium, R2-ENGINE-4565).

- EN ordinary campaign entry places the party before either distance latch, assuming timely local join and successful placement near the drop. (Medium, R2-ASSET-682).

- EN own-file join after a crash can succeed after matching map-start cleanup. A readable surviving lock still blocks it. (Medium, R2-SESSION-776).

- EN and RU should fail to enter a common named map in either host order given normal message 06 delivery and different length fields (R2-SESSION-1075). (Medium, R2-SESSION-1075).

- EN guard saves its command post and prior stamp. A failed out-of-range pursuit can copy Session +0 to command +16. Return planning depends on saved phase and age. (Medium, R2-SESSION-343).

- EN default DirectPlay TCP/IP gives up above 16000 ms packet age or above 65536 waiting bytes. A positive stamp between ticks takes 15..30 further ticks to remove the player if the clock advances. (Medium / Unknown, R2-SESSION-925, R2-SESSION-979).

## ROM2 client conditions

- EN shop reopening needs a fresh notice on an eligible screen (Medium). (R2-ENGINE-6296 partially retracted on selection only)
- EN modem input fits 29 narrow digits by typing. (R2-ENGINE-6792)
- EN TCP/IP latency is the shortest wait before the same unacknowledged record is sent again; a first send is not held back. (R2-ENGINE-6555)
- EN frees the pointer on release by putting the saved system rectangle back. Focus loss depends on the system (Medium). (R2-ENGINE-6030)
- EN requests a capture error box. Fullscreen visibility depends on focus and display (Medium). (R2-ENGINE-6915)
- EN shop entry takes the pack offset from member zero before clamping. (R2-ENGINE-6850)
- EN shop repaint skips all deal cells with the book open. (R2-ENGINE-6413)
- EN first LOAD paint adds pending scroll to saved X unless an intervening operation changes it (Medium). (R2-ENGINE-5732)
- EN draws a Stone Cursed Human at death stage up to 2 grey. An invisible one whose owner shares sight is drawn half mixed with what is behind it (Medium for displayed colour). (R2-ENGINE-5310, R2-ENGINE-5940 partially retracted on the peasant identification)
- EN a program that has sent no 0x9c reads the first one it receives 22 bytes short (mask ffb). Later appearance depends on packet order. (R2-SESSION-1076, R2-SESSION-1018)


## ROM2 command and movement conditions

- RU server Human return with positive +13c restores five bases, clamps each to 0 through 100 and adds its modifier. Modes 1 and 2 give base 70, mode 3 uses retained XP, mode 0 uses reduced XP. (R2-ENGINE-1909, Medium).
- EN with the closest reachable ring at distance 2, the unlatched programme-4 branch prepares Move on each pass and skips the adjacent idle override. Execution can consume it between passes. (R2-ENGINE-6292, Medium).


## ROM2 EN static findings and limits

Second-game cross-reference, not evidence for this page. Each line is Medium for its effect in play
unless its card says otherwise.

More than 65536 queued bytes can end a TCP link. Hero removal waits for the clock mark. See R2-ENGINE-5992, R2-SESSION-925.

Action 26 alone sends no picture change. Delivered zero health chooses the final block subject to the first-pass exception. See R2-ENGINE-6582.

Burning cells persist until tick 22. Remaining light depends on phase and transition ticks. See R2-ENGINE-6612.

Return flag 0x10 alone cannot refresh a known observer’s weapon. See R2-ENGINE-6643.

Radius four fits at every whole visible centre. A forced corner can wrap. See R2-ENGINE-7003.

Fresh hotkeys start empty. File reads replace them and the current preview supplies worn items. See R2-SESSION-670 (partially retracted: the staff of a new mage).

Effect records lose stack count and stored price. Ordinary potion quantity survives. See R2-SESSION-671.

The writer puts Selection before nonempty groups in digit order. Final order depends on insertion. See R2-SESSION-900.

A retained packet aged 20 seconds exceeds the default TCP retry bound. Queue survival is uncertain. See R2-SESSION-980.

- Second game: Alt with a click on a numbered unit chooses all units with its lowest number and does not move the view; with own units already chosen it orders a move (R2-ENGINE-6922, High).
- Second game: a worn weapon or shield cannot be lifted or taken off by a double click while the last step drawn was a blow, a shot or a cast; armour can (R2-ENGINE-5671, High).
- Second game: the automatic heal tests neither the regeneration nor the kind of a wounded friend; one with a regeneration word of 0 is chosen again and again and gets nothing (R2-ENGINE-6235, High).
- Second game: on the order panel a held button in the margin puts the light out and leaves an armed order armed; over Guard, Stand Ground and Retreat each motion sends the order again (R2-ENGINE-1191, High).
- Second game (EN = RU): an attack spell ordered at a unit not at war is cast and paid for, and its harm, where the spell does harm, falls on him as on an enemy: a companion, an ally, a neutral and the caster himself. A companion, an ally and the caster keep their relation; a neutral and the caster's player are at war from the first hit, after Poison Cloud and Darkness the neutral's side only when he is below half health or was reported more than ten times. Wall of Earth turns nobody. Harm to a companion or himself pays no experience; harm to an ally pays none while his health is 0 or more (with Drain Life, asked before the hit). The death of a companion or an ally pays the one who hit him last; for a person the offer is a two-hundredth of his experience, before the usual cuts (R2-ENGINE-7937, High / Medium).
- Second game (EN = RU): a companion or the caster hit so does nothing about it. An ally led by the computer does not strike the caster; on Guard B, wounded and without a target, he may walk up to 10 cells away and come back, else he turns to a drawn side. A neutral's group goes at the caster and his player's units inside its circle from its next turn on (R2-ENGINE-7937, High for the routes, Medium which route a group follows).
- Second game (EN = RU): the first ray of Prismatic Spray strikes the unit aimed at, whoever he is; the next go to the nearest enemies in sight, never to a friend. An area spell hits everybody on its squares, the caster too (R2-ENGINE-7937, High).
- Second game (EN = RU): a mage who casts Stone Curse, Curse, Slow, Wall of Earth or Darkness from the book is paid for the cast itself: trunc(mana cost x 0.5 + 0.5) before the scale by Mind, into the school's skill and the same number into the total. The target does not matter: enemy, already cursed, immune, own, ally, himself or a building. For the three curses nothing more comes while the effect runs; for the two area spells only the cast is known (R2-ENGINE-7952, Medium for play). A later death of the cursed one, if nobody has hit him since, offers a mage trunc(V x 0.5), V the worth of the dead: to school 4 after Stone Curse, to school 5 after Curse and Slow (Medium, R2-ENGINE-7952).
- Second game (EN = RU): the cast of the same spells from a scroll or a staff takes no mana and gives no experience. The three curses are laid and pay nothing up to their end; Stone Curse lasts half as long as from the book (R2-ENGINE-7953, Medium for play).
- Second game (EN = RU): Shield and Summon are never cast at another unit: their range is 0 and the least distance is 1. The mage walks up to him and no mana goes (what he does beside him: Medium). At himself both are cast, by a click on him or a double click in the book. The other helping spells reach anyone; Heal heals nobody the caster's side is at war with (R2-ENGINE-7938, High / Medium).
- Second game (EN = RU): a scroll armed from the pack stays armed through a spell's hot key, a pick in the book and its removal, the Cast button, key C, the opening and shutting of book and pack, and the number keys. A click on the map that casts reads it, never the book's spell; of two scrolls the last one used counts. A click on a cell not wholly seen is a move order, and one on bare ground with a spell that needs a unit does nothing: both drop the scroll's order and leave it in the pack. A right click, a box over an own unit, another order with the book open, or the death of a chosen unit drops it (R2-ENGINE-7947, High).
- Second game (EN = RU): with several units chosen an armed scroll of spell 1, 2, 3, 4 or 11 reaches all who carry one: the first is sent the armed place, whatever he has there, each later one his own scroll. For the other spells the client asks for the carriers of another spell, as a rule nothing is sent and the order ends (R2-ENGINE-4315, R2-ENGINE-7947, High).
- Second game (EN = RU): with the book shut Guard, Stand Ground and Retreat, and at any time a click on the small map, end the order of an armed scroll but leave its mark. Cast, C, the opened book or the key of a spell the chosen person knows or carries then aims that scroll again, until a choice by click or box; a right click and the number keys leave the mark (R2-ENGINE-7948, High).
- Second game (EN = RU): Shift and a key F4 to F12 gives the key the thing under the pointer in the pack. The key then uses it as a double click does, with the pack shut too: a scroll is armed, a potion drunk, a weapon put on. Nothing but a scroll is aimed (R2-ENGINE-7949, High / Medium, amending R2-ENGINE-3088 and R2-ENGINE-5840).
- Second game (EN = RU): an armed scroll is a place in the pack. When the scroll has gone, the click takes one of what lies there now, from the pack of the person chosen now: another scroll is cast with its own spell, any other thing is lost without a cast, past the last thing the server does nothing. So it goes when a potion before the scroll, the last of its stack, is drunk by its key meanwhile. On the hero's gold row nothing is cast and no money goes; his running order stays (R2-ENGINE-7950, High / Medium; a place past the client's list, as in a companion's pack without a gold row: Unknown).
- Second game (EN = RU): with the spell book open the Cast button and key C do nothing, and the hot key of a spell only lights it in the book: picked, not armed. With the book shut the button and the key arm and open the book; a spell picked in it then is armed (R2-ENGINE-5941, R2-ENGINE-1191, High).
- Second game: with an open quest of the Inn its page has no offer: About quest opens nothing, sends nothing and makes no direct sound, the first plaque reads `Cancel quest` and the second is empty (EN) (R2-ENGINE-3930, R2-ENGINE-3931, High).
- Second game: a left release over the map is a click while the box is at most a 64th of the screen's width on both axes, 10 pixels at 640 and 16 at 1024; a straight drag counts 2 pixels more; a larger box goes to the choice of units, not to the pointer’s arms (R2-ENGINE-7420, R2-ENGINE-606, R2-ENGINE-1190, High).
- Second game: on an attack move a mage of a human player with mana below 5 and a reach below 2 stands while his group lists an enemy and walks on when the list is empty (R2-ENGINE-7422, High).
- Second game: a scroll clicked on free ground in sight casts at the cell for spells 2, 3, 6, 7, 9, 14, 15, 17, 22 and 23; with any other it casts nothing, orders no move and stays in the pack (R2-ENGINE-7424, R2-ENGINE-2809, High).
- Second game: after a LOAD the list of raised units is empty; the saved ones count against no caster, and a caster is counted only from his next Summon (R2-ENGINE-7494, R2-ENGINE-1255, R2-ENGINE-1256, R2-ENGINE-3109, R2-ENGINE-3749, R2-ENGINE-6881, R2-SESSION-326, High).
- Second game, Stand Ground: only enemies in reach count and distance within reach plays no part; the lowest score of turn and class weight is taken, and of two equal ones the first in the actor list (R2-ENGINE-7491, R2-ENGINE-2176, High).
- Second game: the Load and the Save page are made anew at each opening and deleted at the close (R2-ENGINE-6856, High, partially retracted: which maker is Load and which Save).
- Second game: the class byte of the Retreat setting is 0 for every hired man; he flees at the set 0, 10 or 30 percent of his full health and never backs off (R2-ENGINE-7492, High).
- Second game: the picture of a sack on the ground is the whole part of log10 of its gold plus the price of each piece in it, at most 5; a stack counts as one piece, and a sum of 0 or below gives 0 (EN) (R2-ENGINE-7490, High).
- Second game: in Game Options and Sound Options Enter is Ok, whether a check box, a radio row, a slider or nothing has the focus; only a button in focus takes it first (R2-ENGINE-7515, R2-ENGINE-5965, High).
- Second game: a computer caster at its post whose target has left the group's circle casts on it no more after the next group pass: it looks around, and a mage may help a friend instead; until then, up to 16 ticks, the drawn cast repeats (R2-ENGINE-7516, High).
- Second game: Alt+U counts the units of the world's list, standing and fallen; the dead, units off the map and buildings are not in it, and idle and group choices take their candidates from the same list (R2-ENGINE-5551, R2-ENGINE-5051, High).
- Second game: the screen edge is asked before an armed order or spell, so the pointer shows the arrow there; a click at the edge sends nothing and puts the armed mode out (R2-ENGINE-1190, R2-ENGINE-5823, High; R2-ENGINE-5823 is partially retracted: not only a held item wins over the arrow).
- Second game: a script's order to attack a dead unit is taken and withdrawn at the group's next turn: programme 0, each member with order 0xc at his own cell (R2-ENGINE-7518, High).
- Second game: the player's own hero is treated by the Retreat setting like a hired man: class byte 0, back-off 0, flight at 0, 10 or 30 percent, whatever he wields (R2-ENGINE-7492, R2-ENGINE-506, R2-ENGINE-1499, High).
- Second game: key E selects every unit of the player on the map, with fliers, summoned and fallen ones, and drops all else; an ally's units, the dead and those inside a shop are left out (R2-ENGINE-7517, R2-ENGINE-1180, High).
- Second game, arena: a living hero who gets the -50 of a round's end dies when his fall is over; with a monster as last attacker his player's score word is then -1 while the list still shows 0 (R2-ENGINE-5760, R2-ENGINE-5761, High; R2-ENGINE-5761 partially retracted: when he dies).

- Second game: a new network mage enters with the staff of the chosen skill: Fire Arrow, Ice Missile, Lightning, Diamond Dust or Drain Life with power 20, the man with an Uncommon Wood Staff, the woman with a Wood Staff (R2-SESSION-672, R2-SESSION-670, High, partially retracted: the staff of a new mage).
- Second game: the selected spell of a character file (section E +0x1c) is lost at a server load; the byte +0x78 of the unit's block is 0 afterwards (R2-SESSION-517, R2-ENGINE-2630, High).
- Second game: flag bit 0x40 of an item record is item +8, "just picked up"; a character file's reader drops it (R2-SESSION-516, R2-SESSION-671, R2-ENGINE-5972, High / Medium).
- Second game: 19 of the 20 quest things cost -1; such a thing can be laid on the deal table by a drag from the hero's row that crosses no shelf, merchant's picture or command button, or by a double click, counts 0 and alone cannot be sold (EN; RU but the server's message arm) (R2-ENGINE-7541, R2-ENGINE-5507, High).
- Second game (EN = RU): an invisible unit whose owner shares sight with the player keeps its shadow, in the paler shade; without shared sight neither is drawn (R2-ENGINE-7542, R2-ENGINE-7005, High).
- Second game: a unit summoned, raised or first handed to the player opens the fog at the first client step after its record, though it stands (Medium: its unset last cell is not by chance its own) (R2-ENGINE-7543, R2-ENGINE-5731, High / Medium).
- Second game: a worn thing let go over the pack, in a mission or in a shop, joins the first equal stack, else stands in front of the thing under the pointer; past the end it goes last, before the money (R2-ENGINE-5671, High).
- Second game: a character file is written without a word; no use asks for the text row for it by a fixed number (Medium: computed rows) (R2-ENGINE-7540, High / Medium).
- Second game: hired men 1 to 7 have class words 15, 5, 100, 102, 101, 23 and 26, so with one of them alone selected the pack stays shut, the figure gives nothing and he lifts no sack (EN) (R2-ENGINE-7567, R2-ENGINE-5671, R2-ENGINE-5754, High).
- Second game: a unit is drawn in shade row 3 by day and row 8 by night, less where a light falls on its cell, and row 0 under the pointer; the kind's palette number falls back to that of its parent kind, else 0 (R2-ENGINE-7568, R2-ENGINE-956, R2-ENGINE-957, R2-ENGINE-996, R2-ENGINE-5310, High; R2-ENGINE-7568, partially retracted on what sets the row).
- Second game: Fire Ball at a unit flies to the unit's own point, for a size of 2 or more to the middle of its cells, for a time of the distance / 384, and bursts over 3 by 3 cells (R2-ENGINE-7569, R2-ENGINE-1490, R2-ENGINE-6441, High).
- Second game: in the 25 saves that the original wrote in its own play the class byte of the Retreat setting is 0 in all 879 group members, 45 of them of the human player (R2-ENGINE-7492, R2-ENGINE-1795, High).

- Second game: seen in play, automatic Heal goes to a wounded flier of the player's own as to a walker, and automatic Bless and Haste too (EN) (R2-ENGINE-6174, Medium).
- Second game: seen in play, a Shield with a counter above 9600 does not run out: 10931 stood through 10540 timer calls and through SAVE and LOAD, while a Shield of 6043 fell by 1 at each call (EN) (R2-ENGINE-6183, Medium).
- Second game: seen in play, a `first|name` of 34 bytes is written cut to 32 and the character list still opens; one of 39 bytes is written with wrong flags and ends the program at the next opening of the list; one of 43 bytes ends it at Enter (EN) (R2-ENGINE-6140, Medium).
- Second game: seen in play, a new character always starts with the first face of the list for his class and sex; no face carries over from a listed or an earlier character (EN) (R2-ENGINE-5226 as amended, Medium).
- Second game: the face arrows of the New Character page stand at y 445 to 477 of the 640 x 480 page, the panel's 205 to 237 counted from its top at 240 (EN) (R2-ENGINE-5900, Medium).
- Second game: seen in play, taking the robe off in the town shop leaves +0xa0 at the full largest mana; the first recompute in the mission takes it to 95 percent (EN) (R2-ENGINE-6146, Medium).
- Second game: seen in play, a number set in mission 10 is still at the hero in missions 20 and 30, its key chooses him, and the saves of the town and of the mission entry hold `Group1` (EN) (R2-ENGINE-6149, Medium).
- Second game: an item held in the hand goes back to its cell of the hero's strip as soon as another unit is chosen, so it cannot be put on that unit; the release over the figure does nothing (EN) (R2-ENGINE-5671, Medium).
- Second game: seen in play, after LOAD of a save with a Darkness cloud its cells hold the plain cost; each step of a unit brings the factor 4 back to the cells around it, before it walks on them (EN) (R2-ENGINE-5341, Medium).
- Second game: seen in play, a group of six on programme 4 toward a held cell: each walks up, stops beside it and idles there with command +0x50 = 0; toward a free cell the first to arrive is released, the others stop beside him (EN) (R2-ENGINE-6292, Medium).
- Second game: seen in play, a person given by script action 19 is saved with middle flag byte 1 and has +0x204 = 1 again after LOAD (EN) (R2-ENGINE-5223, Medium).
- Second game: seen in play, a campaign mission whose dword 0x84 is 2 plays on, builds Outposts and writes a character file, but both loads tried of its saves ended the program (EN) (R2-ENGINE-2651, Medium).
- Second game: an item's key and +0x47 stay the same through SAVE and LOAD; a traded piece may hold a key other than 0 (EN) (R2-ENGINE-2458, High / Medium).
- Second game: seen in play, a guard struck from a place it cannot reach walks off to the far side, comes back to its post when the strikes end, and in the one case seen then stays there though the enemy it cannot reach is still 4 cells off (EN) (R2-ENGINE-3006, Medium).
- Second game: seen in play, the character file is also written in a campaign mission whose map has dword 0x84 above 1 (EN) (R2-ENGINE-1841, Medium).
- Second game: a campaign save of a map with dword 0x84 above 1 stands in the load list as "Server Multiplayer save file." and both loads tried of such a save ended the program (EN) (R2-SESSION-1223, High / Medium).
- Second game: a new hero stands at cell (0, 0) in the save of the first town; after a mission the town save keeps the last cell; byte +0x6c starts with whatever was in memory (EN) (R2-ENGINE-2457, Medium).
- Second game: a flier has no height in play: picture, bar, shadow and shots stand at the ground point, and no rise or landing was seen; one bat was seen (EN) (R2-ENGINE-7460, High / Medium).
- Second game: over the open pack or the open spell book the pointer is the default one, also at the edge of the window, where no arrow shows; a thing in the hand still replaces it; the view was seen to scroll at the bottom edge all the same (R2-ENGINE-7616, High; R2-ENGINE-5823, High / Medium, partially retracted: not only a held item wins over the arrow).
- Second game: with shared sight the soft-edge sheet is still drawn over an invisible unit, half mixed as on a visible one: a hero's only with Smoothing on, others' also for type 0x45 (R2-ENGINE-7617, R2-ENGINE-7005, High).
- First game: the start order of a mission computes every hero and man of the player anew with his whole experience (UNIT-1005, UNIT-351, High). Seen once: the maxima of health and mana stay old in the town and are new in the restart save of sub-tick 1, a point or two above the points he has (UNIT-1005). Second game: no recompute was found on the entry (Medium); the old maximum stays until the next recompute, which uses the whole experience (R2-ENGINE-7618, High / Medium).
- First game: a hired man becomes the one selected unit by a click, a frame, his digit key, key E when alone, the loss of the others selected, or a LOAD; the strip then shows No hero selected (PARTY-102, PARTY-072, High / Medium). Two ways keep a thing in the hand meanwhile (PARTY-103, Medium); the second, a hidden hero, was found in no play of a single game, and there a click without Shift on a hired man ends the program (PARTY-104, High / Medium). With him before the hero in the unit walk, a thing let go on his figure shows there if the place is empty, but the server leaves it with the hero and a LOAD shows it on him again (one LOAD); if the place is taken the program ends. With him after the hero, the plain digit ends it (PARTY-100, High / Medium).
- First game: a scroll for units clicked on empty ground sends nothing, yet leaves the strip while the server keeps it; the next drag then moves the wrong thing (the drag seen once, with made scrolls; ITEM-567, High / Medium).
- First game: a Heal gives a wounded man above -10 who passes the arm's exits (hostile bit, word `+0x98` = 0) at least 1 health; 0 only when he is full at its arrival. At or below -10 it gives nothing, yet the mana is gone and the mage's Water is trained; a mage who heals by himself began one in one of two tries (MAGIC-1147, MAGIC-682, High / Medium). The player's Heal clicked at once after a clubman's health is written to -10 or below is carried out; clicked 0.8 s or 2 s later it is a Move to his place (MAGIC-1154, High / Medium).
- First game, mission 100, seen once: the hero whom the map places with health 0 has the class of her staff at the first paint, stands for that sub-tick and then begins the fall (ANIM-797, Medium; ANIM-602).

RU Player +0x34 points to a separate 0x24-byte preference object: L28019 fills it with 0, sets +8, +9 = 0, +0x1f = 2, +0x20 = 0xff; byte stores L28020, L28021, L28022, L28023 and the archive follow; no return-to-town writer read (R2-ENGINE-2459, Medium / Unknown).
- Second game, seen in play: a petrified hero takes his greys from shared palette entry 16, row 3 by day and row 4 at dusk (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-5310, Medium).
- Second game, seen in play: Stone Curse makes the player's own hero grey; the coloured peasants of mission 96 were not cursed (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-5940 [the curse of the peasants partially retracted], Medium).
- Second game, seen in play: shade row 3 by day, row 4 at dusk, row 0 under the pointer (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-7568, Medium, partially retracted on what sets the row).
- Second game, seen in play: a death on a closed ground cell leaves no sack; its item and gold are lost (the drop forced by a memory write) (R2-ENGINE-2910, Medium).
- Second game, one run: a guard with the map's own sight of 4 took no target 4 cells from a hero he could not reach. With his sight raised to 9 by a memory write he walked off about 12 s, came back to his post and began again, a round in about 24 s (R2-ENGINE-3006, Medium).
- Second game, seen in play: the stand-in goal 8,8 of a failed way (R2-ENGINE-6293, Medium).
- Second game: Group dword +0x24 is x and y in 16 bits each, in 1/256 cell from the map build and in whole cells after the group's first turn; +0x26 is its upper half (R2-ENGINE-5851, Medium).
- Second game, one run: a hero's experience sum raised by a memory write moved his largest health and mana only at the next recompute; none was logged through a victory, the town and the next mission's entry (R2-ENGINE-7618, Medium).
- Second game: such a save loads when it is written without the server's label (EN, one file, a word written) (R2-SESSION-1223, Medium).
- Second game, seen in play: three guards who see an enemy they cannot reach each walk off and come back to the post by themselves, a round in 15 to 28 blocks of 16 ticks; of three members near cell 0, all first walked away; two then moved a cell or two once in 10 or 11 blocks, the third came back and stood (R2-ENGINE-3006, Medium).
- Second game, seen in play: a member less than 20 cells from cell 0 does not walk to the corner once the whole route grid is filled (R2-ENGINE-6293, Medium).
- Second game: a size-1 unit's local search fills only the rows near him; on a new map the other rows hold 0, and a guard's failed way before a hit then gets the goal (255, 254) (R2-ENGINE-7631, High / Medium).

In the first game the units of an order stand in the order of the client's walk: at a mission start of a party of numbers 1 to 15 never reordered by a LOAD the companion who joined last is first and the hero last (UNIT-1011). The new Group keeps that order, and a LOAD
sends the units by Group, so the walk after it can differ (UNIT-1012). A hidden unit keeps its place in the walk (UNIT-1013). See [input](input.md).

First game, a Fire Ball over a SAVE: the burnt cells are black from the first picture after the LOAD, also when the SAVE came before the ground turned black (SAV-2221, High / Medium).
No new flame starts; flames already lit go on after a LOAD only in the same run of the program (Medium). — SAV-2221, MAGIC-972

## Additional branch conditions

ROM1 order 2, normal centred arrival at the goal with mover +0x98 clear and an active group. In phases 0 through 15 the lift and stop precede idle acquisition. A centred walk to the same cell preserves +0x98. A failed search can set it before arrival. The earlier phase exception is withdrawn If the walk step is still prepared after the centre is reached at counter T, the group pass that prepares the lift comes (6 - T) mod 16 ticks later, 16 when that is 0. (AI-1092 as amended, AI-645 as amended, Medium).

The read gates let Bee and Ghost reach the walkers' shadow draw (Medium), yet two ROM1 pictures showed no shadow beside either (ANIM-770). Cause Unknown. ROM2 EN draws none from stage 5. (ANIM-800) With the light angle written, the Ghost's shadow is clear and the Bee's is not (ANIM-803, Medium).

Pack targeting requires both 0x01 and 0x10. A spell on a weapon alone does not arm a cast. (ITEM-570)

The unit draw uses the cell shade unless hover selects row zero. Invisibility can hide the body or blend the selected row. (MAGIC-1150)

ROM2 EN: a Fire Ball 13 loaded at phase 7 with segments left marks, on its next update, tiles round map (0,0), not its target, except bare kinds 8 to 11. In play Medium. (R2-ENGINE-7641)

ROM1, seen once (EN, a mage, one Fire Arrow staff): a double click in the pack on that staff wore it and aimed no spell; ROM2 was not run. — ITEM-570, ITEM-572 (Medium)
- Second game, seen in play: a Fire Ball saved at phase 1 burns its own cells after the LOAD; saved at phase 7 it marks the cells round (0,0) and four words before the map, in five of six LOADs (R2-ENGINE-7641, High / Medium).
- Second game: a mission saved while a Fire Ball bursts (phase 7) can end the program at the LOAD, by a read before the object plane; one of six LOADs did (R2-ENGINE-7664, High / Medium).
- Second game: the shadow draw ran for Bee and Ghost standing and dead (stage 3; stage 4 Ghost only); walking not logged. Standing, the Ghost shows a narrow edge that touches the body (ANIM-800, High / Medium).
- Second game, seen in play: a hero under Shield and a ghost beside him without it have the same palette row from day to dusk (MAGIC-1150, High / Medium).
- Second game, seen in play: a fighter with a move order strikes an enemy on the goal cell beside him; with a farther goal he struck none of the enemies beside him (one run) (R2-ENGINE-6292, High / Medium).
- Second game, seen in play: an attack click of a fighter on a casting tower gives a walk to a ground cell, never order 3 (R2-ENGINE-2980, High / Medium / Unknown).
- Second game, seen in play: a fighter sent onto an enemy cell walks up and strikes under the move order (one mission); beside a peaceful person he stops (R2-ENGINE-7675, High / Medium).
- Second game, seen in play: a casting tower casts once per 16 ticks at a unit in reach; after it falls to a blow, and after a LOAD without its element, it is silent (R2-ENGINE-7676, High / Medium).

## ROM2 order and session transitions

- The second accepted scroll occupies the hand while the first Spell runs. SAVE keeps the second Spell in the command as a key. (R2-ENGINE-7684)
- On a third or farther ring a clear latch prepares Move again unless released. A set latch selects idle planning. (R2-ENGINE-7686)
- After a refused escape the ordered caster marks the old victim before flight can override pursuit. (R2-ENGINE-7687)
- RU teamplay removal sends a still-carried rune home. In a ready match a lost connection or a menu exit (Medium) leaves the player pending instead. (R2-SESSION-1277, amended)
- RU arena admission sets the score flag with record 0x5c even for an empty list. (R2-SESSION-1278)

## Clauses amended beside these rows

- Second game, teamplay: the rune of a leaving carrier returns in the removal pass, not at the disconnect (Medium). (R2-ENGINE-5863, amended)
- Second game: after a refused escape by Teleport the same pass can replace the preparation; otherwise a distant victim is approached (Medium). (R2-ENGINE-6290)
- Second game, arena: the W panel shows a ready text only while the ready flag is 0; the admission record sets it (Medium). (R2-ENGINE-6439)
- First game: after a second scroll order in the first cast's wind-up, the first release destroys the second scroll item in the hand. (SAV-2226)

## A held victim after a fall

In ROM1 RU a positive fall count decrements and returns even at zero
after the decrement. Only a later spent-count visit tests for death.
The ordinary loop clears source +0x40 on owner loss and checks action
0x10 again after the step. It can unlink that victim in the same visit.
Persistence of active and queued references until the next decision
is Medium. A retained unit can lose HP after falling if both owners remain, the attacker lives, reach passes and the resolver returns positive damage.
LOAD reads a dword and clears +0x5c on a lookup miss. Pointer lifetime
through deletion or reuse remains Unknown. — AI-636

## Second game: a lost player, shop, orders, routes and fallen units

- Second game: the building pass that ends a lost customer's shop deal also puts his unit back on the map, before the removal pass (R2-ENGINE-5077, High / Medium).
- Second game, ready teamplay: a dropped carrier keeps the enemy rune until he is removed by force; he cannot join again (R2-ENGINE-5863, partially retracted, High / Medium).
- Second game: the way back from cell (255, 254) enters the map by two leftover stack bytes, not by the goal or the unit's facing (R2-ENGINE-7631, High / Medium).
- Second game: after a lost link the shop deal ends without undo; all goods on the table are destroyed and the shelf counts stay reduced (R2-ENGINE-7738, High / Unknown).
- Second game: a script attack order to a group is also stored in a member the script has taken off the map, and his return leaves it (R2-ENGINE-7739, High / Medium).
- Second game: a Bless or Curse mark with no effect behind it is cleared by the unit's next blow, which is then ordinary (R2-ENGINE-7742, High / Medium).
- Second game, ready teamplay: the dropped player's removal, and so the rune's return, waits for a forced removal (R2-SESSION-1277, partially retracted, High / Medium).
- Second game, ready teamplay: after a lost line (menu exit: Medium) a player cannot rejoin; a hub query about his character or the operator removes him (R2-SESSION-1283, High / Medium / Unknown).

## Second-game client questions: pointers, shade, shop and help (additions)

These lines are about the second game and are not evidence for this page.

- Second game: pictures in a row are saved only in the untimed tick that Ctrl+Numpad plus selects (High). (R2-ENGINE-6915)
- Second game: a Light cell gives shade row 0 and a Darkness cell row 12 before the light map, so Darkness can be darker than the hour (High). (R2-ENGINE-7568, partially retracted on what sets the row)
- Second game: Ctrl+Numpad plus runs one tick without the clock on each idle pass that would tick and, with the window in focus, saves a screenshot each; Ctrl+Numpad minus ends it (High; rate Medium). (R2-ENGINE-7708)
- Second game: a map object animates only while one of its cell and the right, lower and lower-right cells is in sight; else it shows its first picture (High; on screen Medium). (R2-ENGINE-7709)
- Second game: with Animation off every map object shows picture 0 of its sprite file, not its own Index (High; on screen Medium). (R2-ENGINE-7710)
- Second game: units, bodies, fliers, sacks, buildings and map objects take one shade byte per cell: 0 in Light, 12 in Darkness, then the light map; effect pictures and missiles are drawn with row 0 (High; on screen Medium). (R2-ENGINE-7711)
- Second game: Light and Darkness also set the ground shade to 0 or 80 at the corners of the cell (High; on screen Medium). (R2-ENGINE-7712)
- Second game: the table takes a thing anywhere unless full or its price is 0, the hero panel puts an own thing on, the keeper and buttons send it home (High). (R2-ENGINE-7714)
- Second game: help.txt is read whole as one string, so a zero byte ends it; the shipped EN and RU files hold none (High). (R2-ASSET-777)
- Second game: pointer periods are 100 ms (pickup 66) or none in effect; the frame count is the sprite's and the index wraps to 0 (High; turn time Medium). (R2-ENGINE-7715)
- Second game: a dragged box shows the default pointer except in the spell-book branch, which keeps its own picture (High; in play Medium). (R2-ENGINE-5823, partially retracted on the edge arrow only)
- Second game: with a spell picked in the open book the pointer stays the spell's while a box is dragged (High for the test; child 3 as the book and play Medium). (R2-ENGINE-7719)
- Second game: a shop on a map draws the next-hero arrow in the figure panel's menu corner; the menu message is ignored there (High; on screen Medium). (R2-ENGINE-7720)

## ROM2 mission rules

- Shift toggles the first resolved click hit if owned, or each qualifying own box hit, when the selection contains own units only. Other selected units stay selected. (R2-ENGINE-7854)
- Full relighting skips the outer ring. Interior shade truncates the mean of two separately clamped light values from the projected slopes north and south. (R2-ENGINE-7856)
- The pointer takes the first inclusive interval between interpolated height edges. A horizontal seam belongs to the earlier row and a vertical grid line starts the right column. (R2-ENGINE-7857)
- A mission gold drag reduces the visible purse. Escape and F1 through F3 appear to keep the sum in hand (Medium through dialog callbacks). SAVE writes the undebited World purse before a drop. (R2-ENGINE-1181, R2-ENGINE-5557, R2-ENGINE-7859)
- A fixed building presents the first cell centre for facing. A moving weapon picture counts raw distance in units of 200 and follows the resolved tile rectangle centre. (R2-ENGINE-7864)
- SAVE keeps unit +0x64 after book recovery. A weapon spell triggered by a blow can replace and clear it. Other clears occur on initialization, copy, rebuild, disposal, item release, cancellation, reset and victory under the listed conditions. (R2-ENGINE-7865)

## Named script units

With Session +0x74 zero, 11001 through 11008 match the prefixes PC_Danath, PC_Reniesta, PC_Fergard, PC_Naira, PC_Treyrak, PC_Brian, PC_Glaen and PC_Woman. First match wins in the first owner's list, then in the registry. Otherwise resolution fails (R2-ENGINE-5903).

## Ground overlays and selection

A ground unit enters grid +0x9c (selector 4) when state +0x184 is at least 2 or bit 0x80 of +0x1b8 is set in any state. The health bar pass skips this grid even with Ctrl+H. Plain clicks and boxes skip structures. Shift can toggle a visible owned structure with summary mask 4 clear. Indestructible blocks its bar (R2-ENGINE-6020, R2-ENGINE-7879).

## Party selection through town

Victory selects the hero. Inn and shop select the member displayed, adding when an order was armed. Medium for that choice surviving fresh entry with the same keys and no intervening selection change (R2-ENGINE-6442).

## Second game controls and display

- A step or turn can replace the cast picture at the next client update. (R2-ENGINE-929)
- F1 opens help only in mission mode. (R2-ENGINE-1181)
- Delivered order message 0x40c requests sound 8 even on a miss. (R2-ENGINE-1191)
- Hire requests Add on either dialogue outcome. Fire requests NoAdd. (R2-ENGINE-3930)
- At a shared light corner the last eligible structure in bucket and link order wins. (R2-ENGINE-5261)
- Strip end presses scroll by one without taking an item. (R2-ENGINE-5670)
- A second skill press delivered as a double click has no sound or tip step. (R2-ENGINE-7000)
- The three shop deal tables each hold five stacks. (R2-ENGINE-7714)

## Items used in the town (first game)

- First game: the gain of a stat from a Potion in the town goes into the town save and the next mission and stays. A timed effect waits in the town and starts to run in the mission with its whole time. Health and mana do not grow in the town by themselves; a recompute can raise their maxima above them. (TOWN-1014, High)
- First game: the inn, the school and the square give no way to take a carried thing in hand: no pack is shown and a worn thing cannot be lifted there. The figure panel never shows a hired man; his picture in the inn takes no click. A thing a map left in the hand goes to the own hero's pack at the first room; with a command armed it stays, and a figure there takes it. LOAD and the next mission empty the hand. (TOWN-1015, High / Medium)
- First game: a Book used in the town shop teaches its spell and is gone; a warrior or a known spell refuses it and it stays. A castable Scroll only arms a cast and stays. The next room or hero drops the cast; the pack then shows one Scroll less, the server keeps it. (SHOP-524, High / Medium)
- First game: a mouse release while the town or one of its rooms is up gives no order on the mission map. The page takes the pointer, and the map handler works only when the page word is 1. (MENU-774, High)
