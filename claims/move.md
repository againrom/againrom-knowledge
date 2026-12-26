# Claim registry — MOVE (unit movement and path selection)

Level 2 ledger. Index: [registry.md](registry.md) · spec: [`formats/move/format.md`](../formats/move/format.md). Legend: `✔ promoted` (also in the spec) · `● active` · `✖ retracted`. IDs are permanent.

Not a file format — the **simulation area** that moves a unit from A to B. It sits on top of the
planes `TERR-PASS-049…053` derived, the mover block `TERR-MOVE-054…058` identified, and the
`data/map.reg` reader `RES-CODE-020` names. Opened by
[EXP-0054](../experiments/EXP-0054-unit-movement/), which read the routines at instruction level;
the tick-order half — what fixes the walk order that *is* the contention priority — closed by
[EXP-0055](../experiments/EXP-0055-tick-order/) (`MOVE-TICK-013…017`); the fallback half — which
cell a failed search settles for, and whether anything distributes destinations across a group — by
[EXP-0068](../experiments/EXP-0068-alt-goal/) (`MOVE-ALT-018…022`, `MOVE-ORDER-023`); and the
**movement domain** itself — what the mover's one dispatch byte selects, and what each domain is
permitted to enter — by [EXP-0078](../experiments/EXP-0078-movement-domains/)
(`MOVE-DOM-024…028`); and the **rate** — what makes one unit faster than another, and against which
clock — by [EXP-0093](../experiments/EXP-0093-move-rate/) (`MOVE-RATE-029…034`), which also closes
`TERR-MOVE-058`'s Unknown and corrects a clause of `MOVE-STEP-010`. **When** that group term applies — the two gates
`MOVE-GROUP-030` located and could not identify — by [EXP-0094](../experiments/EXP-0094-group-rate/)
(`MOVE-GATE-035…037`), which also finds that a group move **does** distribute destinations and that nothing clears
the term.

Vocabulary used below is the **engine's own**, taken from its `data/map.reg` key names: a *static*
search reads the block plane without occupancy and cannot see units; a *dynamic* search reads the
plane that carries occupancy. Each produces its own route list on the actor.

| ID | Claim | Confidence | Status | Evidence |
|----|-------|-----------|--------|----------|
| MOVE-216 | A formation destination is the 8-bit sum of target and offset per axis, then clamped to the playable rectangle; a sum below 0 becomes the byte 256 + sum and goes to the far bound only when that byte exceeds the bound, else it is kept. | High / Medium | ● active | [EXP-0666](../experiments/EXP-0666-rom1-group-moves/) |
| MOVE-217 | The formation centre is the high byte of each axis's unsigned mean of member positions cell*256+sub, so a member between tiles counts at its fraction; offsets use Position bytes `+0`, `+1`, the spread test word `+2` (equal at Medium). | High / Medium | ● active | [EXP-0666](../experiments/EXP-0666-rom1-group-moves/) |
| MOVE-218 | A static search of an unlabelled goal with the substitute over 1 cell (2 on a structure) away builds notice 0x92 subtype 1 addressed by the player's word `+4`; the client arm posts `No way` only under `-trace` (delivery Medium). | High / Medium | ● active | [EXP-0666](../experiments/EXP-0666-rom1-group-moves/) |
| MOVE-219 | A walker that must turn reserves its next tile first: the stepper claims the next route cell before it compares facings, on the first turning call; the wait turn and the in-range turn of the walk claim nothing in their own instructions. | High / Medium | ● active | [EXP-0666](../experiments/EXP-0666-rom1-group-moves/) |
| MOVE-220 | The wait verdict has no movement-class branch and reads the ground slot `+4` of the next tile's record, never the air slot `+8`: a single-cell flyer does not wait for another flyer there, but a ground unit under the tile can make it wait. | High / Medium | ● active | [EXP-0666](../experiments/EXP-0666-rom1-group-moves/) |
| MOVE-SEARCH-001 | The route search is `R0053`, and it is a double-buffered label-correcting wave — not Dijkstra, not A\*. | High | ● active | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-COST-002 | The step costs, read out of the image, and there is no distance estimate at all. | High | ● active | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-TERM-003 | Termination: three exits, one of them a generation budget — and no node budget, no frontier bound, no closed-set limit. | High / Medium | ● active (amended, partially retracted) | [EXP-0054](../experiments/EXP-0054-unit-movement/), [EXP-0068](../experiments/EXP-0068-alt-goal/) |
| MOVE-ROUTE-004 | The route is extracted by walking the label field downhill from the goal, and its tie-break is asymmetric and favours the last straight step. | High | ● active | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-PLANE-005 | Two searches over two planes, two routes on the actor — and the static search is structurally unit-blind. | High / Medium | ● active | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-PARAM-006 | The six `[Path Finding]` scalars — the engine's own names, and the shipped file agrees with the code defaults 7/7. | High | ● active | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-CLAIM-007 | There IS a reservation: a unit marks the cell it intends to enter, before it enters it. | High / Unknown | ● active | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-WAIT-008 | When the next cell is occupied the unit waits, facing it — and it neither pushes, swaps, nor steps aside. At step time there is no collision test at all. | High / Medium | ● active | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-TICK-009 | The per-tick update imposes no priority, so insertion order decides which actor gets a contested cell. | High | ● active (amended, partially retracted) | [EXP-0054](../experiments/EXP-0054-unit-movement/), [EXP-0055](../experiments/EXP-0055-tick-order/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |
| MOVE-STEP-010 | Movement is sub-cell, 1/256 of a cell per axis, and the position is a byte pair per axis. | High | ● active (amended, partially retracted) | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-SPEED-011 | Speed does not feed the search. | High | ● active | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-REFRESH-012 | When a route is recomputed — per cell for the dynamic one, per target change for the static one, and nothing is staggered. | High / Medium | ● active (amended) | [EXP-0054](../experiments/EXP-0054-unit-movement/) |
| MOVE-TICK-013 | The tick loop's container is a pooled doubly-linked list embedded in a 0x20-byte manager at `[L00240]`, its walk is head→tail, and its order is pure insertion history — the only insert operation that exists for it is AddTail. | High | ● active | [EXP-0055](../experiments/EXP-0055-tick-order/) |
| MOVE-TICK-014 | What fixes the order at map load: the creators' call sequence — campaign party first, then the map's type-6 records in ascending record order — and the list is per-*ticking-thing*, not total. | High / Medium | ● active (amended, contested, partially retracted) | [EXP-0055](../experiments/EXP-0055-tick-order/) |
| MOVE-TICK-015 | How the order changes during play — and death leaves no hole. | High | ● active | [EXP-0055](../experiments/EXP-0055-tick-order/) |
| MOVE-ID-016 | The runtime id (`actor+0x04`, `SAV-ID-015`'s) is a lowest-free-bit bitmap allocation — creation-ordered only until the first death decays, and never the walk order. | High | ● active | [EXP-0055](../experiments/EXP-0055-tick-order/) |
| MOVE-TICK-017 | The walk order is NOT preserved across save/load — the saved stream never carries it, and the loader rebuilds it grouped by player. | High / Medium | ● active | [EXP-0055](../experiments/EXP-0055-tick-order/) |
| MOVE-ALT-018 | The substitution is not the caller's — `R0053` does it itself, in three branches, and `altTarget` is a target *actor*, not a cell. | High | ● active | [EXP-0068](../experiments/EXP-0068-alt-goal/) |
| MOVE-ALT-019 | Picker A (`R0392`): expanding square rings around the requested cell, and the whole ring is scanned before the best in it is taken. | High | ● active | [EXP-0068](../experiments/EXP-0068-alt-goal/) |
| MOVE-ALT-020 | Picker B (`R0435`): the contact ring around the target actor, entered where the line between the two actors crosses it and walked in both directions. | High / Medium | ● active (amended) | [EXP-0068](../experiments/EXP-0068-alt-goal/), [EXP-0494](../experiments/EXP-0494-pursuit-search-cadence/EXP-0494.md) |
| MOVE-ALT-021 | What a candidate is tested against, and what the choice is measured from — and the answer to both is the label plane, so the substitute is the cell cheapest to reach *from the mover*, not the cell nearest the click. | High | ● active | [EXP-0068](../experiments/EXP-0068-alt-goal/) |
| MOVE-ALT-022 | The substitute is never written back — it is consumed by one route extraction and forgotten. | High / Medium | ● active | [EXP-0068](../experiments/EXP-0068-alt-goal/) |
| MOVE-ORDER-023 | There is no multi-unit destination distribution anywhere: no formation, no offset table, no spread. A group move writes the same cell into every member's order block. | Medium | ● active (partially retracted) | [EXP-0068](../experiments/EXP-0068-alt-goal/), **[EXP-0094](../experiments/EXP-0094-group-rate/)** |
| MOVE-DOM-024 | The movement domain is one byte with six consumers, and passability is only one of them. | High / Medium | ● active | [EXP-0078](../experiments/EXP-0078-movement-domains/) |
| MOVE-DOM-025 | The mask is installed once, at spawn, is the mover's only passability state, and survives a save because the mover is serialized whole. | High / Medium | ● active | [EXP-0078](../experiments/EXP-0078-movement-domains/) |
| MOVE-DOM-026 | What each domain is permitted to enter, terrain and non-terrain counted apart — and the axis is not terrain, it is which of the three block bits the mask carries. | High / Medium | ● active | [EXP-0078](../experiments/EXP-0078-movement-domains/) |
| MOVE-DOM-027 | Nothing narrows a mover's verdict after the mask: no height term, no corner rule, no order-time check, no step-time check. | High / Medium | ● active | [EXP-0078](../experiments/EXP-0078-movement-domains/) |
| MOVE-DOM-028 | Which shipped classes can be non-ground — and that a player can never command one. | Medium / Unknown | ● active | [EXP-0078](../experiments/EXP-0078-movement-domains/) |
| MOVE-RATE-029 | The whole rate law, composed, with the instruction for every term — and the composition is five terms, not one. | High | ● active | [EXP-0093](../experiments/EXP-0093-move-rate/) |
| MOVE-GROUP-030 | The speed override `TERR-MOVE-058` left Unknown is a GROUP term, and it is the minimum `Speed` over the group's members. | High / Medium | ● active (amended, partially retracted) | [EXP-0093](../experiments/EXP-0093-move-rate/), **[EXP-0094](../experiments/EXP-0094-group-rate/)** |
| MOVE-TURN-031 | Stepping requires matching facing; route destruction and final default0x10 were false interpretations. | High | ● active (partially retracted) | [EXP-0093](../experiments/EXP-0093-move-rate/), [EXP-0324](../experiments/EXP-0324-turn-continuation/), [EXP-0329](../experiments/EXP-0329-mover-rate-binding/); [retraction](retracted.md) |
| MOVE-CLOCK-032 | The displacement is one step per actor per SUB-TICK, it is counted in ticks and never measured in milliseconds, and the presentation tick that drives animation is issued from the same loop iteration. | High / Medium | ● active | [EXP-0093](../experiments/EXP-0093-move-rate/) |
| MOVE-LIMIT-033 | The customisation limits of the rate (goal G2), by complete enumeration of the law's input domain rather than by sample. | High / Medium | ● active | [EXP-0093](../experiments/EXP-0093-move-rate/) |
| MOVE-DIR-034 | The eight directions, the diagonal constant, and the per-axis step — the last three things a consumer needs to compute the next position. | High | ● active | [EXP-0093](../experiments/EXP-0093-move-rate/) |
| MOVE-GATE-035 | The group rate term applies exactly when the group moves in FORMATION — one local flag decides both, and it is governed by two gates neither of which is data. | High | ● active | [EXP-0094](../experiments/EXP-0094-group-rate/) |
| MOVE-FORM-036 | A group move DOES distribute destinations: there is a formation, there is a per-member offset table, and there is a spread test — `MOVE-ORDER-023`'s headline is refuted, through the blind spot that row's own confidence cell named. | High | ● active (amended) | [EXP-0094](../experiments/EXP-0094-group-rate/) |
| MOVE-GROUP-037 | The complete writer set of `grpAI+0x44`, and the finding that NOTHING clears it — so a group keeps a rate it can no longer justify. | High / Medium | ● active | [EXP-0094](../experiments/EXP-0094-group-rate/) |
| MOVE-AREA-038 | The complete movement-side reader set for both block planes, and the one channel through which an area effect reaches it. | High / Medium | ● active | [EXP-0174](../experiments/EXP-0174-area-movement/) |
| MOVE-GATE-039 | (rom.exe) No actor is displaced except from inside one call of the order machine, so an actor the machine refuses cannot move at all. | High / Medium | ● active (amended) | [EXP-0179](../experiments/EXP-0179-effect-action/) |
| MOVE-STEP-040 | (rom.exe) The refusal begins on a cell centre, so a step already in flight completes. | High | ● active | [EXP-0179](../experiments/EXP-0179-effect-action/) |
| MOVE-EFFLIST-041 | (rom.exe) No routine in the movement path reads the drawable's effect list, so the list is not a second immobilisation mechanism. | High | ● active | [EXP-0182](../experiments/EXP-0182-effect-at-actor/) |
| MOVE-072 | Movement rule recorded under MOVE-072. | High / Medium | ● active (amended) | [EXP-0386](../experiments/EXP-0386-engagement-under-occupancy/EXP-0386.md) |
| MOVE-073 | ROM1 pursuit can step toward a labeled intermediate goal with a surrounded victim (Medium). On a static route of at most 5 nodes (shipped), no goal or contact label and an empty dynamic list raise refusal. | High / Medium / Unknown | ● active (amended) | [EXP-0386](../experiments/EXP-0386-engagement-under-occupancy/EXP-0386.md), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |

### MOVE-216

Committed listings `EXP-0544` `w12-move-group.txt` (`R0108`) and `w11-move-member.txt` (`R0301`); no native window. Derived table `evidence/derived/clamp-cases.tsv` (arithmetic).

- Offset. Per member, x: `R0299` returns Position byte `+0`, zero-extended in `dx` (`L18783..L18784`), minus the centre cell x (`sub edx, eax` at `L18785`), stored as the word `ord+0x24` (`L01031`). y: Position byte `+1` minus the centre cell y (`L18786`), stored as `ord+0x26` (`L06924`).
- Sum. The low byte of each word is added to the command's byte: y `mov cl, [eax+0x26]` (`L06926`), `add cl, dl` (`L18787`); x `mov dl, [eax+0x24]` (`L18788`), `add dl, bl` (`L18789`). Both adds are 8-bit, so the sum is taken modulo 256.
- Clamp. `R0301` reads each argument as a byte. x: `cmp dl, cl` with world byte `+0x58ee0` (`L18790`), `jae` (`L18791`), below takes the minimum; then `cmp dl, cl` with `+0x58ee2` (`L18792`), `jbe` (`L18793`), above takes the maximum. y: the same against `+0x58ee1` (`L18794`, `jae` `L18795`) and `+0x58ee3` (`L18796`, `jbe` `L18797`). The two axes are independent. The clamped pair is stored as `ord+0x0a` = (y << 8) + x (`L18798`).
- Bounds. `TERR-SIGHT-116`: minimum 8 and maximum width - 9 or height - 9.
- Consequence. A sum from 0 to 7 goes to the near minimum 8. A sum below 0 becomes 256 + sum: above the maximum it goes to the maximum, the opposite edge, which needs 256 + sum above the bound, that is a sum above `W - 265` (above -201 on width 64, above -9 on width 256); below that the far cell is kept (on a map of width 256 a byte from 8 to 247 is kept as it is). A sum above 255 wraps to a small byte. Table rows: width 64, target 10, offset -11: byte 255, stored 55; offset -10: byte 0, stored 8; width 256, target 247, offset 20: byte 11, stored 11.
- Not bounded. The words `ord+0x24` and `ord+0x26` keep the unclamped offset, and the group cell `[grp+0x3c]+0x0a` keeps the command's cell (`L18799`). No member is refused. The out-of-formation arm passes the command's cell to the same clamp (`L18800..L14839`).
- Swarm. `R0157` differs from `R0108` only in the group order byte (`AI-CMDSET45-108`), so the same holds for order `0x1a`.

**Amends.** `MOVE-FORM-036`: "issues `R0301(member, X + dx, Y + dy)`" is a sum modulo 256 per axis, and "clamps the destination into the playable rectangle" is an unsigned byte clamp of that sum. Its other facts stand.

**Extends.** `AI-SPREAD-038` (the threshold 2 that bounds a mode 2 offset), `MOVE-217` (word `+2` against bytes `+0`, `+1`).

**Confidence.** High for the sums, compares and stores (listed instructions, whole bodies). High / Medium for the edge values: the four world bytes are `TERR-SIGHT-116`'s read. Medium for how often play reaches a wrapped sum: in mode 2 the spread threshold is 2 (`AI-SPREAD-038`, High / Medium), which bounds an offset to at most 2 cells only when Position word `+2` equals bytes `+0`, `+1` (`MOVE-217`, Medium), so a sum below 0 needs a target below 2; modes 0 and 2 do not give larger offsets, mode 1 and any other nonzero mode do.

**Unknown.** Settle with the original: `rom.exe` EN on a map of width 64, formation mode 1 (always), two units more than 22 cells apart along x; order a Move to a cell at x = 9 and save. The unit on the low-x side should hold `ord+0x0a` with x = 55.

### MOVE-217

Committed listings `EXP-0550` `b04-R0140.txt`, `EXP-0544` `w12-move-group.txt` and `EXP-0235` `raw-listings.txt` (`R0165..L18801`); no native window. Derived table `evidence/derived/centre-cases.tsv` (arithmetic).

- Positions. `R0140` walks the member list head to tail. For each member it adds `R0165` (Position byte `+0` shifted left 8, plus byte `+4`) to the x sum and `R0166` (byte `+1` shifted left 8, plus byte `+5`) to the y sum, each masked to 16 bits (`L18802..L18803`). No footprint term, destination, next cell or mover field is added.
- Division. The divisor is the low byte of the group count (`and ecx, 0xff` at `L18804`); a zero low byte returns 0 without a store (`test cl, cl` at `L18805`, `jne` at `L18806`). Both divisions are unsigned `div` (`L00352`, `L18807`), so they round down.
- Cell. The setter takes the high byte of each half of the returned dword: x `mov cl, ah` (`L18808`), y after `shr eax, 0x10` (`L18809`); the fraction is dropped, which rounds down again. Mode 2 uses the call at `L14962`; any other nonzero mode repeats it at `L14963` with the same extraction. Mode 0 does not call it (`je L18810` at `L06914`).
- Centred members. A centred member has sub-cell `0x80` (`MOVE-STEP-010`), so the mean of n centred members is the mean of the cells plus one half, rounded down: cells 10 and 11 give 11, cells 10, 10 and 11 give 10. A member one 256th short of the centre moves the result: 11.127 in place of 11.128 gives 10 (`centre-cases.tsv`).
- Members. The offset subtracts the centre cell from Position bytes `+0` and `+1` (`R0299`, `R0300`; `L18811`, `L18812`): the current cell, not the fine point. The spread test of mode 2 compares the Position word `+2` (`R0019`, `L18813`) with the centre cell through the Chebyshev distance `R0167`; `cmp al, [ecx+0xa824]` at `L01033` with `jbe` at `L06917`: a distance above the threshold clears the flag.
- Order. The centre is computed after the first reset walk and before any member's order is written, from the Positions at that moment; `R0007` stores no Position.

**Extends.** `MOVE-GATE-035` (the centroid as mean of 1/256-cell positions), `MOVE-STEP-010` (the Position layout: `+0x02` packed cell, `+0x04`, `+0x05` fractions, `0x80` centred; word `+2` rewritten at `L02039`, High), `MOVE-174` (`cell * 256 + sub`; between cells the sub bytes hold the stride-advanced value), `AI-SPREAD-038` (the threshold), `AI-559` (the body), `AI-450` and `AI-739` (the fine mean of the guard setter and the whole-cell mean of the live Guard centroid, a different routine).

**Confidence.** High for the sums, the divisions, the byte extraction and the two field reads (listed instructions, whole bodies; EN and RU are one image). Medium that Position word `+2` equals bytes `+0` and `+1` whenever the setter runs: the writer at `L02039` is `MOVE-STEP-010`'s, and the other writers of word `+2` are not read here.

**Unknown.** Whether every writer of word `+2` keeps it equal to bytes `+0`, `+1`. Settle with the original: `rom.exe` EN, two units, one standing at a cell, the other ordered along the same row; give the pair a formation Move while the second is between cells and save at once. The two `ord+0x24` words should equal the current cell minus the floor of the mean fine position.

### MOVE-218

Committed listings `EXP-0549` `b01-pathsearch.txt` (`R0053`), `EXP-0550` `b02-R0167.txt`, `f06-R0217.txt`, `EXP-0492` `rom-parser.txt` (`R1343`, `R0623`) and `rom-enum.txt`, `EXP-0198` `disasm-strtab-candidate-loaders.txt` (`L18814..L18815`), `EXP-0386` `walk-arm-R0178-body.txt`. Own decode: `evidence/p2/outcalls.tsv`, `evidence/p3/dispany.tsv`, `evidence/p4/callers.tsv`, `evidence/p4/tables.tsv`. Derived table `evidence/derived/counts.tsv`.

- Entry. At the end of the search the goal's label word is compared with `0xffff` (`L06796`); `je L06798` (`L06797`) takes the unlabelled goal. There the static flag decides: `test eax, eax` at `L06798`, `je` at `L18816`; zero, the dynamic search, sends nothing.
- Distance. The substitute is picker `R0392`'s answer (`L01913`, `bx`). `R0167(substitute, goal)` is the larger of the two absolute cell differences. The compared cells are the substitute and the requested cell, not the last node of the built list.
- Threshold. With the goal's static-plane bit 5 set (`test ..., 0x20` at `L06841`, `je` at `L18817`), a record found by `R1342` (`test` at `L18818`, `je` at `L18819`) and its dword `+0x0c` nonzero (`L18820`, `je` at `L18821`): `cmp al, 2` at `L18822`, `jbe` at `L18823`. Otherwise: `cmp al, 1` at `L18824`, `jbe` at `L18825`. Both compares are unsigned bytes and `jbe` skips the send. So a route that ends 1 cell short (2 for a goal with a structure slot) sends nothing, 2 (3) sends.
- Answer of 0, which the caller treats as no substitute (`test bx, bx` at `L01952`; picker `R0392` is not read here). The compare stands before that test. An answer of 0 is measured as cell (0,0): the distance is the larger goal coordinate, at least 8 inside the playable rectangle of `TERR-SIGHT-116`, so the notice is sent, and then the empty list is freed (`L01944`).
- Send. `R1343(1, 0, player)` with player = `actor+0x14` (`L18826`, `L18827`) builds record `0x92` with subtype 1 and the player's word `+4` as addressee (`R0623`) and passes it to `R0217`: an addressee word of 0 goes to every session, a nonzero one to the session `L08057` finds, or nowhere. The result is not tested and the route is built as before.
- Cadence. One send per static search with that outcome. The walk runs it when the target differs from `mover+0x74` or byte `mover+9` is above `ctx+0x585bc` (`cmp` at `L02023`, `jne` `L15400`; `cmp` at `L18828`, `jle` `L02024`), so a standing order repeats it at that refresh. `R0053` has four direct sites: the walk `L06802`, the pursuit `L01894`, the near search `L01908` and `L18829`.
- Client. Subtype 1 is entry 0 of the table `L13238` = `L18830` (subtype minus 1, `evidence/p4/tables.tsv`); it posts string 129 (`No way`) for 3000 ms only when `[L04662]` is nonzero (`cmp` at `L18830`, `jz` at `L18831`), the `-trace` switch (`MISSION-MSGPOST-058`).
- Population. Of the 1110 direct calls and jumps that leave `L06931..L00612`, one targets `R1343`: `L14988`. The other 24 sites of `R1343` lie in two cheat routines and one hero routine (`EXP-0492` census). The route's last node `actor+0x164` has 9 operands in `R0053..L01111`; the two outside the search's own clears that feed a compare path, `L07001` and `L13296`, copy its cell into `mover+0x76`.

**Extends.** `MOVE-ALT-022` (tolerance 1 or 2 and the message call, High): the compare and jump of each, the zero answer, the addressee, the cadence and the client arm are added. `AI-544`, `AI-394` (the message call's site), `MISSION-MSGPOST-058` (the `-trace` gate), `MOVE-181`, `AI-658`, `AI-659`, `AI-519` (what follows a refused route).

**Confidence.** Medium for delivery between the two arms: the path from `R0217` to the client in a single-player session is not read, and `MISSION-MSGPOST-058` leaves the producers in a single-player session Unknown; the display needs the record to reach the client arm. High for the search tail, the compares, the arguments and the client arm (listed instructions, whole bodies of `R0167`, `R1343`, `R0623`; EN and RU are one image). Medium that this is the only sender of subtype 1: the census covers direct calls, the other 18 sites of `R0623` were counted and their arguments not read, and indirect calls are outside it. Medium for `R1342` (`MOVE-194`'s read) and for the meaning of `+0x0c` (a structure, `TERR-CELLREC-146`).

**Unknown.** Whether the pursuit's search call passes the static flag on every path is `AI-414`'s read. Settle the display with the original: `rom.exe -trace`, order a unit onto a cell inside a lake more than 1 cell from shore and one adjacent to shore; `No way` should show for the first only.

### MOVE-219

Committed listings `EXP-0324` `next-cell.txt` (`R0054..L18832`) and `EXP-0386` `walk-arm-R0178-body.txt` (`R0178`); no native window.

- Order inside `R0054`, for a nonempty dynamic list (`test eax, eax` at `L18833`, `jne` at `L16398`): store the head node's cell in `mover+6` (`L00957`) and the current cell in `mover+0x70` (`L18317`); compare `mover+0x80` with `mover+6` (`L18834`); equal (`je` at `L18835`) skips to the heading; different releases a nonzero old claim (`R0046` at `L07005`), claims `mover+6` (`R0257` at `L07007`) and stores it in `mover+0x80` (`L16394`). Only then: heading `R1356` (`L07008`), desired facing (`L14206`), `cmp cl, al` at `L07009`, `jne L16395` at `L18836`. Unequal calls the turn `R0056` (`L07010`) and returns.
- So the claim is made on the first call that meets the cell, before any turn, and a later turning call with the same head node finds `mover+0x80` equal to `mover+6` and claims nothing again. The translation step `R0047` (`L06896`) starts on a later call, with the claim held.
- No plane test precedes the claim in `R0054`.
- Empty dynamic list: `R0054` calls only the turn leaf `R0249` (`L06979`) and claims nothing.
- The other two turns of the walk `R0178` are `R0056` at `L01933` (the target is within a nonzero stop distance: `cmp al, cl` at `L18837`, `ja` at `L18838`; `test cl, cl` at `L18839`, `je` at `L07003`) and at `L01934` (the wait verdict is nonzero). Neither path contains a call of `R0257` or a store to `mover+0x80`. A walker that waits before a tile held by another therefore turns without reserving it.
- A claim made before the turn is given up when the route's next cell changes (release at `L07005`), and by the resets that call `R0045` for a centred unit whose claim differs from its cell (`AI-658`, `AI-888`).

**Extends.** `MOVE-125`, `MOVE-TURN-044`, `MOVE-199`, `AI-888`, `AI-658` (each states the claim before the turn or a part of it), `MOVE-CLAIM-007`, `MOVE-WAIT-008`.

**Confidence.** High for the order of the instructions and the three turn sites (whole committed bodies; EN and RU are one image). Medium for the bodies called between (`R1356`, `R0089`, `R0056`), whose lack of a claim is other claims' reads.

**Unknown.** Settle with the original: `rom.exe` EN, a standing unit facing north ordered south, saved on the first updates; `mover+0x80` should hold the south cell while the facing byte still changes.

### MOVE-220

Committed listings `EXP-0549` `e03-fn-R0402.txt` (`R0402`, whole), `EXP-0386` `cellrec-lookup-R0035-body.txt` (`R0035`, whole) and `walk-arm-R0178-body.txt` (`R0178`); no native window.

- Entry. The walk tests the next static waypoint, at Chebyshev distance 1, on the dynamic plane; for a waypoint not at distance 1 it tests cell 0 and calls `R0402` for it (`MOVE-WAIT-008`, same listing `L07177..L18840`): `test byte [ebx+edi], cl` at `L07177` with `cl` = `mover+5`, `jne` at `L18841`; a set bit calls `R0402(unit, cell)` (`L18840`). For a flyer another flyer's occupancy and its claim of the tile are the same bit `0x80` (`AI-888`), so holding and claiming are not told apart here.
- Occupant. `R0402` calls `R0035(cell)` (`L18842`). That lookup tests the static-plane bit `0x20` (`L16729`, `je` at `L18843`), copies the 13-dword payload to the scratch and returns its dword `+4` (`L05431`); without a record it returns 0. `+4` is the slot of an actor of movement class 1 or 2; a class 3 actor is in `+8` (`TERR-CELLREC-146`). No instruction of `R0402` reads the scratch or a `+8` slot.
- Gates on the unit itself, before the occupant is used: footprint side `vt+0x1c` equal to 1 (`cmp al, 1` at `L18844`, `je` at `L18845`; unequal returns 0), `Player+0x28` zero (`test` at `L18846`, `je` at `L18847`; nonzero returns 0), own claim `mover+0x80` different from the cell (`cmp` at `L18848`, `jne` at `L18849`; equal returns 0). None reads the movement class.
- Air blocker over no ground unit. The lookup returns 0 (`test ebx, ebx` at `L18850`, `jne` at `L18851` not taken). The fallback lists the 3 by 3 block through `R0020(cell, 1)` (`L18852`), which appends the objects `R0035` returns (`AI-571`), ground slots again, and returns 2 only for one whose `mover+0x70` equals the cell (`cmp` at `L18853`, `jne` at `L18854`) and which is off centre (`test` at `L18855`, `je` at `L18856`). A moving flyer is not in that list. With no such ground unit the verdict is 0 (High) and the walk continues to the near search `R0055` (`L01717`); that search plans around the bit is Medium (`MOVE-PLANE-005`'s read of its use of the air bit; no run).
- Ground unit under the tile. The verdict is that of `MOVE-132`: health word `+0x94` at least 1, and either off centre with the asker's `mover+6` different from the cell (1), or centred with pending 1 or 4 and the asker's `ord+0x0a` different from the cell (2). The flyer then turns and returns without a step although the bit that blocked it is an air unit's.
- Claim word. The other mover's claim `mover+0x80` is not read; `mover+0x80`, `mover+6` and `ord+0x0a` are read from the asker, `mover+0x70` only from listed ground-slot units.

**Extends.** `MOVE-132` (the verdict's comparisons, High; its Unknown on the fallback list: `AI-571` reads `R0020` whole), `MOVE-130`, `MOVE-WAIT-008`, `TERR-CELLREC-146`, `MOVE-DOM-024`, `AI-888`, `MOVE-181`.

**Confidence.** High for the two bodies' reads and branches (whole committed listings; EN and RU are one image). High / Medium that slot `+4` never holds a class 3 actor: `TERR-CELLREC-146`'s read of the occupy `R0458`. Medium for the composition (a flyer plans around a flyer): the near search's use of the air bit is `MOVE-PLANE-005`'s read and no original run was made.

**Unknown.** Settle with the original: `rom.exe` EN, two human-owned flyers (single-cell, for example after summoning) crossing on one line over open ground, saved each update; the second should change its route without a stop. With a walking ground unit under the contested tile it should stop and turn.

### MOVE-SEARCH-001

**The route search is `R0053`, and it is a double-buffered label-correcting wave — not Dijkstra, not A\*.** `__thiscall(world, actor, srcX, srcY, dstX, dstY, staticFlag, altTarget)`. State: a **u16 label plane at `world+0x30000`** (65 536 cells, 256-stride, cleared to `0xffff` by `REP STOSD` of `0x8000` dwords at `L01912`), `label[src] = 0` at `L01965`; and **two frontier lists** used alternately — each generation relaxes every cell of the current list and appends every cell whose label **improved** to the other list, then swaps. Two list shapes for the same two slots: parallel **byte** arrays x`world+0x50008` / y`+0x51008` and x`+0x52008` / y`+0x53008` (4096 entries each, the `0x1000` stride being the x→y offset) when the mover's footprint side is > 1, and **u16 packed-cell** arrays `+0x545b4` / `+0x565b4` when it is 1; both shapes share the u16 fill counts `+0x54008` / `+0x5400a`. There is **no priority queue, no ordering of any kind, and no closed set** — a cell is re-expanded every time its label improves, and the relaxation is the same nine-cell scan (centre included) in five places: `R1326` (static plane, n×n), `R1327` / `R1328` (dynamic, n×n), `R1329` / `R1330` (dynamic, 1×1, 8 neighbours unrolled), plus two copies inlined in the driver itself — the static 1×1 pair, one half-pass per list (pushes at `L06754…L06755` and `L06756…L06757`, eight neighbours each), and the static n×n half-pass built on the predicate `R1331` (push at `L06758`/`L06759`)

**Confidence.** High (the plane's clear, its stride, the seed, both list shapes, both counters and the improve-then-append form are named instructions, `evidence/rom-move-excerpt.md` §2–3. The live rivals are excluded by *absent* instructions, which is why they are listed: a priority queue needs an extract-min — there is none; A\* needs `h` added to the label — the only distance term computed is compared against the generation counter, never added; a "seeded at the goal" reading is excluded by the callers, which pass the unit's own `pos+0`/`pos+1` as `src` and the ordered cell as `dst`)

**Original status.** ● active

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

### MOVE-COST-002

**The step costs, read out of the image, and there is no distance estimate at all.** For a mover whose `vt+0x20()` returns **1** (movementType 1, the ordinary ground domain): a **straight** step adds `cost[dst]`, a **diagonal** step adds `cost[dst] + (cost[dst]>>1)`. For **every other** mover: flat **2** straight and **3** diagonal, the cost plane not read. `cost[]` is the byte plane at `world+0` (`TERR-COST-052`), indexed at the **destination** cell, read **inline** (the byte load at `L06760`). The diagonal is the straight cost `× 3/2` **truncated** (the shift right by 1 at `L06761`), so with the shipped cost bytes (6…16, `TERR-COST-052`) a diagonal is 9…24, and on a cost byte of 1 the two would be equal; in the flat arm the ratio is exactly 3:2. All arithmetic is 16-bit (the 16-bit add) and the improvement test is unsigned strictly-less (the 16-bit compare at `L06762` with the skip on not-below at `L06763`), which is what makes `0xffff` the unlabelled marker. **No heuristic term exists**: the Chebyshev distance `D = max(\|Δx\|,\|Δy\|)` is computed once (`L06764…L06765`) and used **only** to size the iteration budget (`MOVE-TERM-003`). The same four arms appear in seven further places (`MOVE-SEARCH-001`, `MOVE-ROUTE-004`) with identical constants

**Confidence.** High (each of the four arms, the `SHR`, the operand widths and the compare are transcribed instructions; the rivals are excluded by the listing rather than by ratio-fitting — a table lookup or an FPU √2 would need instructions the arm does not contain, and "no straight/diagonal distinction" is refuted by the two separate arms)

**Original status.** ● active

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

### MOVE-TERM-003

**Termination: three exits, one of them a generation budget — and no node budget, no frontier bound, no closed-set limit.** Tested once per generation, *before* the generation runs (`L06766`, `L06767`, `L06768`): (a) `label[goal] != 0xffff`; (b) the current frontier is empty; (c) the generation counter (`+2` per iteration, one iteration = both half-passes) reaches the budget. Budget = `scalar + D` for the n×n arms and `max(scalar, D>>2) + D` for the 1×1 arms, `scalar` being `StaticScanAhead` (5) or `DynamicScanAhead` (3) per `MOVE-PARAM-006`; the static 1×1 arm substitutes a flat **1000** when `actor[5]->[0x28] == 0` *and* the goal's own footprint is free on the static plane (`L06769`). *(Amended 2026-07-31 by EXP-0072, which named the term: `actor[5]` is `actor+0x14`, **the owning `Player`**, and `Player+0x28` is **0 exactly when a human participant owns the unit** — 1 or 2 for every scenario-authored owner, the constructor's own default being 1 (`UNIT-OWNER-009`). **So the flat 1000 is the NORMAL budget for a player-ordered move, not a rare case**, and an engine that implements only the two computed forms gives a human player's units `max(scalar, D>>2)` rings of slack where the game gives them a thousand generations — a long land detour round an obstacle fails and the unit does not move. Read at instruction level: `L06770`…`L06771` load the actor's field at `+0x14` (the owning `Player`), then that `Player`'s field at `+0x28`, and jump to `L06772` when that is non-zero — the same block uses the actor's field `+0x154` for the mover and calls the actor's `vt+0x1c`, the footprint getter. The second half is an `n×n` scan of the **goal** footprint against the mover's own domain mask `mover+0x5` on the static plane `world+0x10000` (`L06773`…`L06774`), `n` being `tokenSize`; any masked cell jumps past the override, and `n <= 0` skips straight to it. The store is the 32-bit write of 0x3e8 at `L06775`, into the same slot the two computed forms write at `L06776`/`L02029`.)* Since one generation advances the wave by one ring, the slack over the straight-line distance is only `max(scalar, D>>2)` rings — a detour costing more than that fails, and **the search itself** then substitutes a nearby goal and extracts to it (`R0392` / `R0435`, `MOVE-ALT-018`…`022`). *(Amended 2026-07-31 by EXP-0068: this clause said "the **caller** then substitutes". It does not — both pickers are called from inside `R0053`'s own tail and from nowhere else in the image, and no caller ever sees a substitute; `claims/retracted.md`.)* **The frontier arrays are unguarded**: the push loads the count, stores into the x and y arrays at that index and increments the count, with no comparison (`L06777…L06778`), the count is a u16, and each array is 4096 bytes — the four `0x1000` immediates in the whole driver are all the x→y stride, not a bound. Exit (a) also means the route is taken from the **first** generation in which the goal acquires any label, so with unequal step costs the label is not necessarily minimal when the search stops

**Confidence.** High (the three tests, both budget forms, the 1000 override and the unguarded push are named instructions; "no capacity test" is an immediate scan of the driver and of all five relaxation routines) / Medium (that a >4096-cell generation is therefore reachable on a shipped map: the overflow follows from the code, but no shipped-map census of generation widths was run)

**Original status.** ● active (amended)

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/), [EXP-0068](../experiments/EXP-0068-alt-goal/)

**Amended.** The caller-substitution clause is partially retracted. Search selects its own substitute; MOVE-ALT-018 through MOVE-ALT-022 and retracted.md record the correction. Budget arithmetic stands.

### MOVE-ROUTE-004

**The route is extracted by walking the label field downhill from the goal, and its tie-break is asymmetric and favours the last straight step.** `R0438` (dynamic list) and `R0437` (static list) are the same code: start at the cell the search terminated on, and repeatedly choose the 3×3 neighbour minimising `label[nb] + stepcost(current cell)` — the *same* four cost arms as `MOVE-COST-002` — until the seed cell is reached. The **straight** arm accepts on `<=` (the compare at `L06779` and the above-skip at `L06780`) and the **diagonal** arm only on `<` (`L06781` / the not-below skip at `L06782`), over the scan order Δx = −1,0,+1 (outer) × Δy = −1,0,+1 (inner), **the centre included** — so among equal candidates the *last straight one in scan order* wins, a diagonal never displaces an equal straight, and the walk is not stable under a relabelling that only permutes equal costs. Guards: a candidate must be labelled (a compare with `0xffff`) and inside `8 ≤ x ≤ W+8`, `8 ≤ y ≤ H+8` (`world+0x50000` = W, `+0x50004` = H) — **the only rectangle test in the whole search**; passability is *not* re-tested and there is **no corner rule**, so a diagonal step between two blocked cells is legal. Output: a doubly-linked list of 12-byte pooled nodes (`+0x00` toward the goal, `+0x04` toward the unit, `+0x08` the packed cell `(y<<8)\|x`), built goal-first, with the unit's own cell unlinked before returning; a walk longer than **1000** steps discards the whole list (`L06783`) — reachable, because the centre is a candidate

**Confidence.** High (both compares, the scan order, the bounds, the node layout and the 1000 cap are named instructions)

**Original status.** ● active

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

### MOVE-PLANE-005

**Two searches over two planes, two routes on the actor — and the static search is structurally unit-blind.** `staticFlag != 0` reads the **static** block plane `world+0x10000` and writes the static list at `actor+0x160/0x164/0x168/0x16c/0x170` (tail/head/count/free/pool); `staticFlag == 0` reads the **dynamic** plane `world+0x20000` and writes the dynamic list at `actor+0x17c/0x180/0x184/0x188/0x18c`. Both use the same mask byte `mover+0x05`, and the reason the split works is the mask's own bits: `0x41` = terrain bit 0 **+ ground-occupancy bit 6**, `0x44` = static-object bit 2 + bit 6, `0x82` = border bit 1 **+ air-occupancy bit 7** (`TERR-PASS-051`) — the occupancy half of every mask is inert on the static plane, because bits 6/7 are never set there. Writers of those two bits, image-wide: `R0453`, `R0058`, `R1332`, `R0257`, `R0046` — **every one writing `world+0x20000`**

**Confidence.** High (the two plane displacements are in the relaxation routines' `TEST` operands; the mask bit meanings are `TERR-PASS-051`'s, re-derived here from the same three constants) / Medium (the writer list as an *enumeration*: two instruments, each with a blind spot the other covers only partly — `EnumRefs disp:10000`/`disp:20000` (60 hits, 19 owners, 0 orphan) cannot see a write whose address was folded into a register first, which is exactly how `R0257` writes; and `EnumRefs re:` over the four read-modify-write forms (`OR …,0x40/0x80`, `AND …,0xbf/0x7f`) **misses `R0046` entirely**, which clears with a load/AND/store pair. Both routines are in the list because they were read, not because a scan found them)

**Original status.** ● active

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

### MOVE-PARAM-006

**The six `[Path Finding]` scalars — the engine's own names, and the shipped file agrees with the code defaults 7/7.** `R0116` reads them through the `.reg` int getter `R0452(section, key, default)` (`RES-CODE-020`) into `world+0x585b4` `StaticScanAhead` (default **5**), `+0x585b8` `DynamicScanAhead` (**3**), `+0x585bc` `StaticRefreshRate` (**16**), `+0x585c0` `DynamicRefreshRate` (**32**), `+0x585c4` `DynamicByStaticLookup` (**3**), `+0x585c8` `StaticIsntNeeded` (**5**); `SpeedMultiplier` → `+0x58db4` (**8**) is the same section and is `TERR-MOVE-056`'s. `world.res:data/map.reg` `[Path Finding]` ships **all seven equal to those defaults, identically in the EN and RU roots** (`evidence/pathfinding-params.md`; `[Scanning] ScanShift = 7` beside them). Names are clamped to 15 characters in the file, matching the 15-char compare `TERR-COST-052` names

**Confidence.** High (the seven immediates and their store addresses are in one function's listing; the file values are the file's own bytes under EXP-0032's framing, and the 7/7 agreement is an independent check on the name→default pairing — a mis-attributed default would disagree with the file. The reading is from `tools/regcorpus`. It was **not** taken from `tools/regdump`, which until 2026-07-30 walked the pre-EXP-0032 framing — an 8-byte-shifted window pairing each key with the *next* record's value — and read this very section as `StaticScanAhead = 3`. That tool now carries the corrected framing and reads 5, agreeing with `regcorpus` and with the code default; the hazard is recorded because the figure was chosen to avoid it, not because it still exists)

**Original status.** ● active

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

### MOVE-CLAIM-007

**There IS a reservation: a unit marks the cell it intends to enter, before it enters it.** `R0054` reads the next route cell from the dynamic list's tail into `mover+0x06`, and when that differs from `mover+0x80` it calls `R0046(mover+0x80)` to drop the previous claim and **`R0257(mover+0x06)` to OR the mover's own occupancy bit over the n×n footprint of a cell the unit has not yet reached**, then stores it in `mover+0x80`. Every other unit's *dynamic* search therefore treats that cell as blocked (`MOVE-PLANE-005`), and the static search does not. The claim is released together with the vacated cell when the unit lands centred on the new one (`R0039`: `mover+0xaa/0xac/0xa8 = 0`, `R0046(mover+0x70)`, `mover+0x80 = 0`, `mover+0xa6 = 0`). The set/clear pair is **asymmetric**: `R0257` ORs unconditionally, while `R0046` skips any cell inside the unit's *current* footprint — so releasing a claim never un-occupies the ground the unit is standing on. So the answer to "is there any structure recording a unit's intended position" is **yes, `mover+0x80`**, and the shared dynamic plane is the channel; `mover+0xa6` records the cell whose footprint currently carries the bits

**Confidence.** High (each call, its argument, the guard forms and the two mover fields are named instructions, `evidence/rom-move-excerpt.md` §6) / **Unknown** (whether a unit's own outstanding claim can block its own next dynamic search: the search lifts only its *current*-cell occupancy — `R1332` at `L06784`, restored at `L01945` — and never touches `mover+0x80`, but no reachability argument was built for the case where the claimed cell is not on the new route)

**Original status.** ● active

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

### MOVE-WAIT-008

**When the next cell is occupied the unit waits, facing it — and it neither pushes, swaps, nor steps aside. At step time there is no collision test at all.** In `R0178`, on a tick where a dynamic route is needed (list empty, or the per-tick counter `mover+0x78` over `DynamicRefreshRate`) *and* the next static waypoint is **exactly Chebyshev-1 away** *and* its n×n footprint is blocked on the dynamic plane, `R0402` decides: nonzero ⇒ the unit turns toward the cell (`R0089` → `R0056`), sets `actor[0x56]+8 = 10`, and **returns — no step, no re-search**; zero ⇒ fall through to the dynamic re-search `R0055`. When the waypoint is farther than 1 the test degenerates to cell 0 (a border cell, always blocked) and `R0402` answers for that cell instead, so the wait is reachable only in the adjacent case. Nothing anywhere in the movement path displaces another unit. And `R0054` — the routine that actually steps — **tests no plane**: it claims the next cell and moves regardless of what is in it, so two units whose dynamic routes were both computed before either claimed can walk into the same cell

**Confidence.** High (the caller's control flow: the Chebyshev-1 gate, the footprint test's plane, the turn-and-return, and the absence of any plane test in `R0054`) / Medium (**which** blocker yields wait vs re-search: `R0402`'s arms were decompiled — the cell-record lookup `R0035`, the actor list at the cell, the match on the other mover's `+0x70`, the `1`/`4` state byte — but its two helpers `R0040` and `R0019` were not read, so the verdict table is not pinned)

**Original status.** ● active

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

### MOVE-TICK-009

**The per-tick update imposes no priority, so insertion order decides which actor gets a contested cell.** Simulation actors share `vt+0x18 = R0037`, which reaches the order state machine. `R0427` walks one pooled linked list, invokes that virtual on each active element, and contains no sort, priority key or reordering. Its `[0x21,0x3f]` typeID test lies only in the `+0x54==0x10` teardown arm; it is not what proves the update elements' class, and it does not contain every Human because zero-mode map Humans can retain lower table typeIDs (`PARTY-M20-031`). A movement claim is written immediately, so the first actor visited claims the cell and later searches see it. The list is AddTail-only: map load inserts party then type-6 record order, death unlinks, spawns append, and save/load regroups by Player (`MOVE-TICK-013`..`017`)

**Confidence.** High for the virtual, whole loop and insertion-order writers; the corrected typeID scope is independently witnessed by original saves

**Original status.** ● active (corrected)

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/), [EXP-0055](../experiments/EXP-0055-tick-order/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/)

**Amended.** The teardown typeID range as proof of every list member being Human is partially retracted. Update order and list mechanics stand; PARTY-M20-031 and retracted.md record the correction. EXP-0515 also refutes "map load inserts party then type-6 record order" for the members the join walk places on the new-mission path: the type-6 records are inserted first and those members after the binder (High, `MOVE-114`, [`retracted.md`](retracted.md)). A companion inserted by AddHero between missions stays open (Medium).

**Amended.** `MOVE-472` closes the open case of a companion added by AddHero between missions (Medium): he enters the list with the join walk, behind the type-6 records.

### MOVE-STEP-010

**Movement is sub-cell, 1/256 of a cell per axis, and the position is a byte pair per axis.** The unit's position object is `actor[4]` = `*(actor+0x10)`: `+0x00` x cell, `+0x01` y cell, `+0x02` the packed cell `(y<<8)\|x`, `+0x04` x fraction, `+0x05` y fraction, **`0x80` = centred**. `R0047` treats `(cell<<8)\|fraction` as one 16-bit value per axis and adds the signed per-axis step `mover+0xb0` / `mover+0xb1` (`TERR-MOVE-056` derives their magnitudes) to it, increments `mover+0xac`, and when the *cell* byte changes calls `R0058` on the ~~new~~ **old** cell (`L06785` loads `word[pos+2]` before `L02039` rewrites it; **corrected by [EXP-0093]**, `claims/retracted.md`) plus `R0050` after the write; when `mover+0xac >= mover+0xaa` it snaps both fractions back to `0x80`. So a cell transit takes `mover+0xaa = ceil(256 / max\|step\|)` ticks and ends exactly at the cell centre, and a unit is *between* cells for most of its life — the packed cell is the near cell, not a rounded one. `R0178` refuses to do anything but continue the transit while either fraction is not `0x80`. The steps are **signed** bytes (`L06786`/`L06787`, sign-extending loads), and one direction-keyed special case (`L06788`/`L06789`, comparisons of `mover+0xae` with 0x1 / 0x5) subtracts 1 from the combined x at `L06790` when both fractions land on 0

**Confidence.** High (the 16-bit add, the snap condition, the boundary-crossing test and the field offsets are named instructions; the argument of `R0058` was a name, not a read, and fell)

**Original status.** ● active (amended)

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

**Amended.** The boundary hook receives the old cell, not the new cell. That argument clause is partially retracted; MOVE-CLOCK-032 and retracted.md record the correction. The other step relations stand.

### MOVE-SPEED-011

**Speed does not feed the search.** The search reads exactly two things about the mover — the footprint side `vt+0x1c()` and the mask `mover+0x05` — plus the cost plane; no speed term enters any label. Speed enters only *after* a route exists: `R1088` computes the per-step duration (`TERR-MOVE-056`: `SpeedMultiplier × unitSpeed`, height-tilted, divided by the two cells' mean cost), and `R0039` recomputes `mover+0x72 = (actor+0x8c << 3) / cost[cell]` on each cell entry for a movementType-1 mover (0 for types outside 1..3, the raw class speed for 2 and 3). So two units of different speed choose the **same** route and traverse it at different rates, and the per-class speed source is `Data.bin` (`TERR-MOVE-057`/`058`) — **except under a group order **issued in formation**, where the rate is the group's slowest member's `Speed` and the two units traverse it at the SAME rate** ([EXP-0093], `MOVE-GROUP-030`; the *when* is `MOVE-GATE-035`, and because nothing clears the term the exception outlives the order that set it — `MOVE-GROUP-037`). The full composition is `MOVE-RATE-029`

**Confidence.** High (the search's whole mover interface is two virtual calls and one byte; the speed sites are named instructions)

**Original status.** ● active

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

### MOVE-REFRESH-012

**When a route is recomputed — per cell for the dynamic one, per target change for the static one, and nothing is staggered.** (a) The **dynamic** route is destroyed on **every completed cell transit** — `R0039` frees the whole list the moment the unit lands centred — so a dynamic search runs at least once per cell stepped. (b) It is also recomputed when `mover+0x78`, incremented once per `R0178` tick and zeroed on re-search, exceeds `DynamicRefreshRate` (32) — the path that matters while a unit is waiting or turning rather than stepping. (c) The **static** route is recomputed only when the ordered target differs from `mover+0x74`, or when `mover+0x09` — the number of dynamic re-searches since the last static one — exceeds `StaticRefreshRate` (16); a static recompute frees the dynamic list. (d) The dynamic search does **not** aim at the final goal: `R0055` takes the static list's tail waypoint when it is more than `DynamicByStaticLookup` (3) cells away, else the node `DynamicByStaticLookup+1` further along, and uses the final goal `mover+0x76` only when the static list holds `StaticIsntNeeded` (5) nodes or fewer; a static waypoint is popped once the unit is within `DynamicByStaticLookup` of it. Every counter is per-unit and reset on use, so **there is no stagger and no shared phase** — two units ordered in the same tick re-search in the same ticks. Nothing invalidates a stored route on terrain change or on target *movement*: only a new target cell (c), a completed step (a), the tick counter (b), and a blocked adjacent waypoint via `MOVE-WAIT-008`

**Confidence.** High (each counter, its threshold, its increment and its reset are named instructions, and the target-selection arms are `R0055`'s own three branches) / Medium (calling `mover+0x78` a *stuck* counter: it increments on every tick of an unfinished move order, stepping or not, so it is a re-search period that a stalled unit reaches sooner — no separate give-up counter was found, and `mover+0x98`/`mover+0x90`, set on "no static route" and "arrived", are read but not traced to an effect -- *`mover+0x98` traced by [EXP-0099]: it is set on an empty route by `R0043` at `L00161` and consumed only by `R0016`'s epilogue, which cancels the pending order and re-acquires within reach; see `AI-ROUTE-045`. `mover+0x90` traced by [EXP-0386]: it is a plain boolean, "actor already stands on the route's own resolved endpoint", not a route-list-emptiness test; see `MOVE-072`*)

**Original status.** ● active

**Evidence.** [EXP-0054](../experiments/EXP-0054-unit-movement/)

**Amended.** Clause (d) names the static list's "tail waypoint". `MOVE-208` reads `R0055` again: the far branch takes the node at the list pointer `+0x160` (the head), and the near branch takes the node at index `DynamicByStaticLookup` counted from that head (head identity Medium, `MOVE-208`). The other clauses stand.

**Amended.** Clause (b) and the Confidence sentence "it increments on every tick of an unfinished move order, stepping or not" are narrowed by `MOVE-282`: `R0178` increments `mover+0x78` only on a centred call whose gap exceeds the allowance (`L19392`); an off-centre call returns through `R0039` without touching it, so the count rises on every tick only while the unit is centred (waiting, turning or restarting a transit), not while it steps.

### MOVE-TICK-013

**The tick loop's container is a pooled doubly-linked list embedded in a 0x20-byte manager at `[L00240]`, its walk is head→tail, and its order is pure insertion history — the only insert operation that exists for it is AddTail.** Layout (ctors `R0120` → `R1333`): vptr `L06791` @+0, then an MFC-shaped CObList @+4 — head @+8, tail @+0xc, count @+0x10, node free-list @+0x14, CPlex block chain @+0x18, blockSize 10 @+0x1c. Nodes are 12 bytes (`next`@+0, `prev`@+4, `element`@+8), pooled in CPlex blocks of 10 (`R0302` → `R0540(…,10,0xc)`), freed nodes pushed LIFO on the free list. The iterator (`R0028`/`R1334`) advances **before** the element is processed, which is what makes the teardown's self-removal safe. The same class serves three more populations: the **dead list** at `*(world+0xc)`, a **per-player list** at `*(player+0x20)`, and the 0x48-byte **group** objects on `player+0x24`. Mutation surface, complete: insert = `R0412` (AddTail; NewNode has exactly two callers, the other an inlined tail-append on a caller-local list in `R0109`); remove = unlink (`R0413`/`R1335`) via the by-value wrappers; RemoveAll; the serialize pair. **No AddHead, no InsertBefore/After, no sort and no compare-driven reorder exists in the family**

**Confidence.** High (every field offset, both ctors, the node functions and the iterator are named instructions, `evidence/rom-tick-excerpt.md` §2–3; the array rival is killed by the pointer walk and the unlink, the AddHead rival by `callto:R0302` = 2 callers, the id-keyed rival by the iterator never reading `actor+4`. Enumeration instrument: `EnumRefs callto:` on every family function — 0 hits in orphan/undisassembled code)

**Original status.** ● active

**Evidence.** [EXP-0055](../experiments/EXP-0055-tick-order/)

### MOVE-TICK-014

**What fixes the order at map load: the creators' call sequence — campaign party first, then the map's type-6 records in ascending record order — and the list is per-*ticking-thing*, not total.** Every creator inserts through one routine, `R0411([L00240], actor)` (AddTail + id, six callers, each loading the global immediately before the call): the party placement `R0065`, the map type-6 walk `R0151` (index ascends 1..count over the map's record array; the record's own unit id is stored to `actor+8` at `L06792`), a trigger-parameter spawner `R0062`, a roster walk `R0432`, spawn-by-name `R0066`, and sack creation `R0003` — one of whose callers is `R0037`, the actor tick itself, so a mid-tick death-drop appends to the very list being walked. Humans, Units and Sacks are members; **no Building insert into this list was found**, though buildings draw ids from the same allocator (direct `R0936` callers with no list insert: `R0941`, `R1336`, `R1337`) — which is how `SAV-ID-015`'s ids interleave buildings 2..19 between the hero and the units while the tick walk carries no buildings

**Confidence.** High (the six-caller enumeration: `callto:R0411`, 0 orphan, each site's `ECX=[L00240]` shown by `refto:L00240` adjacency; the unit walk's ascending index and the `actor+8` store are named instructions) / Medium (that the record array the walk indexes = the `.alm` type-6 **file** order: the accessor `R1338` was not chased into the map loader — `SAV-ID-015`'s 35/35 file-order ids corroborate on one map) / Medium ("buildings never enter this list" — an absence over the enumerated insert surface, blind to an insert through a wrapper this experiment did not identify; whether buildings tick from another container — `world+0x2c`, `*(world+0)/(+4)/(+8)` — is open)

**Original status.** ● active (contested)

**Evidence.** [EXP-0055](../experiments/EXP-0055-tick-order/)

**Amended.** Building membership remains contested: no Building insert was found over the named insert surface, but untraced wrappers and other tick containers remain open. The record-array to file-order link also remains Medium. The party-first clause is contested by EXP-0514 (`TRIG-MAPORD-105`): the session start `R0512` loads the map, spawns the type-6 records and runs the binder without calling the placement walk `R0065`, whose session-path caller is the join arm of the command executor. Two readings stand: the party is inserted first (this card), or after the map's records, when the join command executes. Neither experiment read when the join command executes relative to the session start, and the walk's caller `L13863` is unclassified. EXP-0515 refutes the party-first clause for the members the join walk places on the new-mission path, High ([`retracted.md`](retracted.md)): the join command is sent after the session start has run the spawner and the binder, and `L13863` is the watchdog arm (`MOVE-114`). A companion that an AddHero command inserted between missions, through the drain caller `R0192` whose callers are not enumerated, would still precede the type-6 records; that case stays contested at Medium. Building membership stays contested; `SAV-1409` reads a second list, walked at the same sub-tick phase, that `R1337` appends to at the Outpost construction sites; whether that list is the one `L18971` walks is Medium. This gives the open Building container a Medium candidate, and `L14620`, the type-4 Shop or Building arm, calls the same append (`ALM-STRUCTREAD-228`).

**Amended (EXP-0624).** The Sack clause is refuted, High (`MOVE-187`, [`retracted.md`](retracted.md)): the insert `R0003` makes at `L16998` adds a Unit named "Ghost" built from `new(0x198)` by `R0501`, not a Sack, so none of the six callers of `R0411` inserts a Sack. That no Sack is a member of the list by another append is Medium (`MOVE-187`). Contradiction C-2 is resolved on the side of `ITEM-SACK-010` and `ITEM-SACK-011` for the `R0003` insert path. The six-caller enumeration stands.

**Amended.** `MOVE-472` closes the case left open for an AddHero command between missions (Medium): it makes no insert into this list, so no member of the party precedes the type-6 records.

### MOVE-TICK-015

**How the order changes during play — and death leaves no hole.** (a) The teardown arm (`actor+0x54 == 0x10`) removes the actor's node by **unlink** (`L01926`) — nothing is compacted, swapped from the tail, or replaced; every survivor keeps its relative position — then AddTails the actor to the **dead list** `*(world+0xc)` (`L01927`), where `R0860` runs corpse decay per tick. (b) New spawns/summons append at the **tail**. (c) **Leaving the map** (into a building/transport, `R0121`) unlinks from the tick list and sets `actor+0x4c` bit 3; **returning** (`R0122`/`R0123`, "Unit can't return to map — no free place") re-AddTails — the returning unit moves to the **back** of the walk, losing its old contention position. (d) An **owner change** (`R0064`) moves the actor between the players' own lists and groups but never touches the tick list — its walk position survives a conversion. So mid-game, the walk order = spawn order, minus the dead and the garrisoned, plus returners and newcomers at the tail

**Confidence.** High (each arm is a raw listing with the `ECX` chain shown, `evidence/rom-tick-excerpt.md` §3, §5, §6; the replace-in-place and periodic-resort rivals are excluded by the complete mutation surface of `MOVE-TICK-013`)

**Original status.** ● active

**Evidence.** [EXP-0055](../experiments/EXP-0055-tick-order/)

### MOVE-ID-016

**The runtime id (`actor+0x04`, `SAV-ID-015`'s) is a lowest-free-bit bitmap allocation — creation-ordered only until the first death decays, and never the walk order.** `R0936` scans the bitmap `L06793` for the first clear bit (id 0 pre-marked by `R1339`, which runs at world construction and again at save-load start), marks it, and `R0411` stores it at insert time. `R0868` clears a bit; its actor-side caller is the **corpse decay**: at stage 5 (`actor+0x94` reaching −600) `R0867` frees the id and zeroes `actor+4` (`L06794`/`L04100`) — which is why long-dead units serialize with id 0, and why the **next** spawn after a decay reuses the lowest freed id while still appending at the tail. The id space is shared with non-ticking placeables (three direct allocator callers with no tick-list insert). On load the id is read back from each actor's head and **re-marked** (`R0950` at `SetAt`… listing §7), so ids round-trip exactly

**Confidence.** High (allocator, set, clear, reset, the insert-time store, the decay-time free and the load-time re-mark are named instructions; `refto:L06793` = exactly 4 touching functions)

**Original status.** ● active

**Evidence.** [EXP-0055](../experiments/EXP-0055-tick-order/)

### MOVE-TICK-017

**The walk order is NOT preserved across save/load — the saved stream never carries it, and the loader rebuilds it grouped by player.** The world Serialize (`R0414`) stores: the players (each Player storing its groups inline, each group WriteObject-ing **its own actor list head→tail** — `R0415` → `R1340` → `R1143` → `R1341`), then the dead list; the tick list appears nowhere in the store arm's exhaustively-walked call sequence, and EXP-0048's byte-level tiling of four saves corroborates (393/393 objects under players/groups/dead, ≤ 70 bytes unattributed — no room for a 400-word reference list). On load, Player::Serialize rebuilds `*(player+0x20)` from its groups (groups in list order, actors in group order, `L01794`), and the world's load arm then rebuilds the tick list: **for each player in players-manager order, append `*(player+0x20)` head→tail, skipping off-map (`+0x4c` bit 3) actors** (`L06795…L01793`). Consequence, joint with `MOVE-TICK-009`: a fresh map walks global creation order (players interleaved as the records interleave); a loaded game walks player-by-player, group-by-group — relative order within one group survives, the cross-player interleave does not — so **which of two contending units of different players moves first can change across one save/load cycle**

**Confidence.** High (both rebuild loops and the store sequence are raw listings, §7–§8; the round-trip rival is killed by the absence of the list from the store arm *and* by the rebuild's existence) / Medium (the regrouping's *observable* consequence on a real contention: derived from the loops, not yet demonstrated in a live session — the named follow-up)

**Original status.** ● active

**Evidence.** [EXP-0055](../experiments/EXP-0055-tick-order/)

### MOVE-ALT-018

**The substitution is not the caller's — `R0053` does it itself, in three branches, and `altTarget` is a target *actor*, not a cell.** The two pickers have **two and one call sites, all three inside `R0053`** (`L01913`, `L01915`, `L01914`) and are reached from nowhere else in the image. They run in the tail entered when the goal is still unlabelled (`L06796` compares the 16-bit label with `0xffff`, `L06797` branches on equal). Which one runs is decided by the `staticFlag` argument at `L06798` and the `altTarget` argument at `L06799`: **static** → picker A around the requested cell with bound `(D>>2) + 4` (a shift right by 2 at `L01963` and an add of 4 at `L01964`), `altTarget` **ignored**; **dynamic** → `altTarget != 0` ? picker B(`mover`, `altTarget`) : picker A with bound **8** (the literal 8 pushed at `L06800`). The answer is fed straight to the ordinary route extraction with the substitute as `(dstX, dstY)` — `R0437` at `L01941`, `R0438` at `L01943` (`MOVE-ROUTE-004`) — and a zero answer means no route (`L06801…L01944` frees the static list through `R0439(actor+0x15c)`; the dynamic branch simply returns). **`altTarget` is an object**: picker B reads `arg2+0x10` as the position record (`MOVE-STEP-010`) and calls `arg2->vt+0x1c()` for its footprint side. The only caller that passes a non-zero value is `R0043`, the go-to-actor order, via `R0055(mover, targetActor)` at `L01901`; `R0178` passes 0 at both `L06802` and `L01717`, and `R0043`'s own **static** call at `L01894` passes the actor into an argument the branch above discards

**Confidence.** High (the two `EnumRefs callto:` sweeps — 2 hits / 1 owner and 1 hit / 1 owner, 0 in orphan or undisassembled code — bound the surface; the three branch tests, both bounds and the two extraction calls are named instructions, `evidence/rom-altgoal-excerpt.md` §3. The rival "a caller substitutes" is excluded by the absent call sites, not by plausibility; the rival "`altTarget` is a cell" by the two dereferences)

**Original status.** ● active

**Evidence.** [EXP-0068](../experiments/EXP-0068-alt-goal/)

### MOVE-ALT-019

**Picker A (`R0392`): expanding square rings around the requested cell, and the whole ring is scanned before the best in it is taken.** `__thiscall(world, mover, unused, cell, limit)` — the second argument is `0` at both call sites and is never read. Rings `r = 1, 2, 3, …`; for each `i = -r..r` it probes the four cells `(x+i, y+r)`, `(x+i, y-r)`, `(x+r, y+i)`, `(x-r, y+i)` — the four `LEA`/`ADD` forms at `L06803`, `L06804`, `L06805`, `L06806` over the packed cell `(y<<8)\|x`, with `i` incremented at `L06807` and compared with `r+1` at `L06808`, and `i`'s start decremented once per ring at `L06809`. Each probe is **one instruction**, a 16-bit load from the label plane at offset 0x30000, and the keep test is an unsigned compare against the running minimum that keeps only a strictly smaller value — the **strict** minimum. The ring is scanned to the end; if it produced any labelled cell at all the loop exits (`L06810` compares with `0xffff`, `L06811` branches on carry), otherwise `r` grows while `r+1 < limit` (the signed compare at `L06812`, branch below at `L06813`), and `limit <= 1` skips everything (`L06814`). The **centre is never probed** (`r` starts at 1), and correctly so — the branch is only entered when the goal is unlabelled. Return: the packed cell, or **0** if no ring had one (`L06815`: a branch-free select of the packed cell unless it is the `0xffff` sentinel). **The mover's footprint does not change the scan**: `L06816`, a compare of `mover->vt+0x1c()` with 0x2, selects between two copies of the same code whose 199-byte inner bodies differ in exactly **4 bytes**, the operands of a swapped register-restore pair, with no jump displacement among them (`evidence/image.txt`)

**Confidence.** High (every instruction above is transcribed from a full listing of a 595-byte routine, not from an enumeration, and the routine's bytes are hashed in `evidence/image.txt`. Check **D1** (`evidence/ring.txt`) re-executes the four side formulas and confirms they cover the Chebyshev ring of radius `r` exactly for `r = 1..8`, corners twice and nothing else duplicated — a sign error would break it. The rivals die on absent instructions: a spiral or a raster needs a different index recurrence than `±r`/`±(r<<8)`; a distance-sorted list needs a sort, and there is none; "stop at the first labelled cell" is excluded because the exit test sits **after** the inner loop, not inside it)

**Original status.** ● active

**Evidence.** [EXP-0068](../experiments/EXP-0068-alt-goal/)

### MOVE-ALT-020

**Picker B (`R0435`): the contact ring around the target actor, entered where the line between the two actors crosses it and walked in both directions.** `__thiscall(world, mover, target)`. The box is `x ∈ [tx - nM, tx + nT]`, `y ∈ [ty - nM, ty + nT]`, built from four `vt+0x1c` calls — two on the **target** (`L06817`, `L06818`, giving `nT`) and two on the **mover** (`L06819`, `L06820`, giving `nM`) — and it grows by one in each direction per ring, for **8 rings** (`L01916`, the ring count compared with 0x8 with a greater-or-equal exit, expansion at `L06821…L06822`), the loop continuing only while nothing has been found (`L06823`, a compare with `0xffff` and a branch on equal). The entry cell is where the straight line between the two actors' **fine footprint centres** meets that box: `R0436` returns a 16-way direction code, folded to a quadrant by `(dir + 2) >> 2 & 3` (`L06824…L06825`), which selects one of four edges through the inline jump table at `L06826`; the crossing is `slope × fine_edge + intercept` → `__ftol` → `SAR 8`, with `slope` = `dy/dx` or `dx/dy` per quadrant (table `L06827`, two distinct arms) and a divide-by-zero guard that turns `dx == 0` into `1` (`L06828 FCOM float ptr [L06829]` = `0.0` / `L06830 FSUB float ptr [L06831]` = `-1.0`). Two walkers then run the perimeter from that cell in opposite directions, stepping by the 12-entry `(dx,dy)` byte table at `world+0x54186` — `(+1,0) (0,+1) (-1,0) (0,-1)` **three times**, written only by the world constructor (`EnumRefs disp:54186/54187/54188` → 2 / 2 / 1 hits, 0 orphan; the loop register is zeroed from `L06832`, the only write to it (full, 16-bit or 8-bit) before its epilogue) — turning at a corner through the two 12-entry jump tables at `L06833` / `L06834`, each of which is four handlers repeated three times. Each probe is again **one** label-plane read (`L06835`, `L06836`) kept by a signed compare against the running minimum with a greater-or-equal skip, the strict minimum. Return: the packed cell `(y<<8)\|x` (`L06837`), or **0** (`L06838`, zeroing the result)

**Confidence.** High (the box, the 8-ring bound, the two walkers, the direction table, the four jump tables and both label probes are named instructions over a full listing of a 1559-byte routine whose bytes are hashed; the jump tables are read out of the image, not off the decompiler, in `evidence/image.txt`. Check **D2** (`evidence/box.txt`): at ring 0 the box perimeter is exactly the set of mover origins whose `nM × nM` footprint touches the target's `nT × nT` footprint without overlapping it, for every `(nM,nT)` in `1..4` — so "contact ring" is measured, not asserted) / Medium (the entry-cell arithmetic: the four FPU arms were read and their *shape* — line, slope, intercept, truncate — is transcribed, but the quadrant→edge mapping was not checked cell by cell against a worked example, and no consumer of the entry cell's exact value was tested. What would lift it: re-execute the four arms over a grid of `(dx,dy)` and confirm the entry cell always lies on the box)

**Original status.** ● active (amended)

**Amended.** The entry clause is narrowed: for a mover footprint of 2 to 4 with bearing codes 0, 1, 10 or 11 the entry cell can lie outside the box and one walker then leaves the ring (`MOVE-098`); the edge selection and the entry arithmetic are measured in `MOVE-097` and `MOVE-098`. `retracted.md` records the narrowing.

**Evidence.** [EXP-0068](../experiments/EXP-0068-alt-goal/)

### MOVE-ALT-021

**What a candidate is tested against, and what the choice is measured from — and the answer to both is the label plane, so the substitute is the cell cheapest to reach *from the mover*, not the cell nearest the click.** Across **both** pickers read in full, the only world displacements are `+0x30000` (the u16 label plane, `MOVE-SEARCH-001`) — eight sites in `R0392`, two in `R0435` — and `+0x54186/7` (picker B's direction table). Neither routine contains a passability predicate, a cost read or an occupancy test, and neither calls one: the complete callee set is the footprint virtual `vt+0x1c`, `R0862`/`R0863` (which read `pos+0/1` and `pos+4/5` and add `(side-1)<<7`, reaching only `R0165`/`R0166`), `R0436` (which calls only those two) and `__ftol`. So **the test is "this cell carries a label"** — the verdict of the wave that has just failed, which already folded in the plane it ran on, the mover's footprint and its mask (`MOVE-PLANE-005`, `TERR-PASS-051`) — and **the metric is the label itself**, the accumulated step cost from the mover's own start cell under `MOVE-COST-002`. Two consequences a consumer must implement. (a) The rival "the nearest free cell to the clicked cell, by Chebyshev, scanning outward" is **half right and half wrong**: the ring order *is* Chebyshev outward from the requested cell, but within a ring the whole ring is scanned and the cheapest-from-the-mover cell wins, and "free" is *not* passability — a perfectly passable cell that the wave's generation budget never reached carries no label and is invisible to the picker. (b) Substitution is **per-mover**, on that mover's own failed wave: on the dynamic branch the labels were laid over `world+0x20000`, which carries other movers' claims (`MOVE-CLAIM-007`), so a claimed cell is never labelled and can never be returned; on the static branch `world+0x10000` carries no occupancy, so a static substitute is chosen as if the mover were alone on the map

**Confidence.** High (an **exhaustive** read of two hashed byte ranges, which is a stronger instrument than any enumeration and has no orphan-code blind spot: the claim is not "no other reader was found" but "these are all the instructions". The three rivals are excluded by absent instructions — a distance-to-click metric needs a subtraction of the two cells and there is none; a distance-to-mover metric needs the mover's position, which picker A never loads; a fresh passability test needs the block plane, whose displacement appears nowhere in either routine)

**Original status.** ● active

**Evidence.** [EXP-0068](../experiments/EXP-0068-alt-goal/)

### MOVE-ALT-022

**The substitute is never written back — it is consumed by one route extraction and forgotten.** Over the whole tail `L06839…L06840` the only stores reaching the actor are the route list the extraction builds (`actor+0x160…` / `actor+0x17c…`, `MOVE-PLANE-005`) and `R0439(actor+0x15c)` freeing the static list when no substitute was found. `mover+0x74` (the last ordered static target) and `mover+0x76` (the final goal) are **not** touched, the order block `actor+0x158` is not touched, and the picker's return value never leaves `R0053` — it is pushed to the extraction call and to nothing else. The static branch does *measure* the substitute against the request — `R0167(substitute, requested)`, the Chebyshev distance of two packed cells — with a tolerance of **1**, raised to **2** when the requested cell has static-plane **bit 5** set (`L06841`, a byte test of the static plane at offset 0x10000 against 0x20, one of `TERR-PASS-051`'s 13 bit-5 sites) *and* the cell-record lookup `R1342(world+0x540b4, cell)` returns a record whose `+0x0c` is non-zero; exceeding the tolerance queues a UI message (`R1343` on the object `L00522`) and **does not cancel the move** (`L01952`, a zero test of the substitute, gates the extraction on the substitute existing, not on the tolerance)

**Confidence.** High (the tail is listed in full and hashed, so "no store" is an exhaustive read rather than an enumeration; the tolerance test, both constants and the message call are named instructions) / Medium (the run-time consequence — that the order still points at the original cell, so the unit re-runs the same failing search whenever `MOVE-REFRESH-012`'s counters fire, and substitutes again from wherever it now stands: this follows from the two rows but was not observed. `R1342`'s record and its `+0x0c` are named, not read)

**Original status.** ● active

**Evidence.** [EXP-0068](../experiments/EXP-0068-alt-goal/)

### MOVE-ORDER-023

**There is no multi-unit destination distribution anywhere: no formation, no offset table, no spread. A group move writes the same cell into every member's order block.** Every site that sets the move opcode is a byte store of the immediate 1 at offset 0x8 of an order block loaded from `actor+0x158` — **16 sites over 12 owners, 0 in orphan or undisassembled code**. Nine owners write one actor's order per call. The three that walk a container of actors are the group orders `R0024`, `R0025` and `R0154`, and only `R0025` takes a cell: `__thiscall(issuer, group, cell)`, reached from the group order machine `R0023` case 2 with the group order's own `+0x0a`. Its cell is loaded **once**, `L06842` loads it from the frame at offset 0x18 into a register, *before* the loop head at `L06843`; that is the **only** write to that register in the routine; the loop body contains no counter, no index and no arithmetic on it; and the store is the 16-bit write of that register into offset 0xa of the member's order block at `L00448` for every member the list walk reaches. The other two re-issue each actor's *own* already-stored cell (`order+0x00` at `L06844`, `order+0x0a` at `L06845`). So the spread a player sees when several units are sent to one tile is produced entirely by `MOVE-ALT-019`/`021` — each mover substituting independently against a plane that already carries the earlier movers' claims — and not by anything at order time

**Confidence.** Medium (the enumeration is over **one instruction form**: a move order set with the opcode in a register, through a store wide enough to span `+0x8` and its neighbour, or by copying a whole order block, is invisible to it — `EnumRefs re:` sees orphan code, so that half of the blind spot is closed, but the encoding half is not. What is High inside the row is `R0025` itself: the single `BP` load, its position before the loop head, and the absence of any other `BP` write are a full listing of a 226-byte routine, hashed in `evidence/image.txt`. What would lift the row: a `disp:158` sweep classified owner by owner, or locating the order block's class and enumerating its writers through the vtable)

**Original status.** ● partially retracted — **the headline is refuted by [EXP-0094]**, through this cell's own named blind spot: the per-member issue routine `R0301` sets the move opcode from a **register** (the byte store at `L01930` into offset 0x8 of the order block, the value 1 loaded into it at `L00604`), and on the formation arm of `R0108`/`R0157` it is called once per member with `target + (memberCell − centroidCell)`. Formation, offset table and spread test all exist (`MOVE-FORM-036`, `MOVE-GATE-035`, retracted.md). What survives untouched: the three routines this row read are still right about themselves

**Evidence.** [EXP-0068](../experiments/EXP-0068-alt-goal/), **[EXP-0094](../experiments/EXP-0094-group-rate/)**

**Amended.** The no-formation headline is partially retracted. MOVE-FORM-036 and MOVE-GATE-035 establish the counterexample; retracted.md records its scope. The three selected routines retain their bounded local conclusions.

### MOVE-DOM-024

**The movement domain is one byte with six consumers, and passability is only one of them.** `actor+0x4a`, read through slot **`+0x20`** of all three simulation-actor vtables (`L00001`/`L00002`/`L00003`, whose `+0x20` all hold `R1344` = a byte load of `+0x4a` and return; `TERR-MOVE-055`). What the code branches on it for: (a) the **block mask** — `R0471`, `MOVE-DOM-025`; (b) **which occupancy bit** the mover sets and tests on the dynamic plane — `R0058`/`R1332`/`R0257`/`R0046`, `< 3 → 0x40`, `== 3 → 0x80`; (c) the **step-cost arm** — `== 1` reads the cost plane, every other value takes flat 2/3 (`MOVE-COST-002`), at nine sites across the driver, the three relaxation routines and the two route extractions; (d) the **speed** — `R1088` skips the height tilt and the cost divide for `!= 1`, and `R1345` (read whole) returns `(class speed << 3)/cost[cell]` for 1, the **raw class speed** for 2 and 3, and **0** for 0 and for anything above 3; (e) the **AI's target choice** — a candidate whose domain is 3 counts one cell farther away when the decider's is not (`L00225…L00226`, `AI-ACQUIRE-002`), which is the image's own word for *flier* and the only attestation of that name that does not come from the mask; (f) the **corpse** — the actor tick reads the byte directly at `L04425` and, for `> 1`, stores `0xfc18` (−1000) into the decay counter `actor+0x94` (`L04398`), which the next test at `L01925` turns into `actor+0x54 = 0x10`, teardown — so a non-ground mover leaves no corpse, which is the other half of `ANIM-DEATH-007`'s “the four `movementType > 1` classes leave no corpse at all”

**Confidence.** High (the getter and its three vtable slots, the mask arms, the two occupancy immediates, `R1345`'s four arms and the corpse slam are named instructions, `evidence/rom-domain-excerpt.md` §1, §2, §6; the getter's identity comes from a `.rdata` slot read, the instrument that *can* see a virtual-only target) / Medium (that the consumer list is **complete**: two instruments, `EnumRefs disp:4a` (32 hits / 0 orphan — the direct reads) and an instruction-pattern census of indirect calls through offset +0x20 (229 hits / 128 owners / 0 orphan, of which the actor-family receivers are listed in §6). Neither sees a call through a computed pointer, and six of the listed owners — `R0460`, `R0306`, `R0225`, `R0252`, `R0181`, `R0267` — were located and **not read**)

**Original status.** ● active

**Evidence.** [EXP-0078](../experiments/EXP-0078-movement-domains/)

### MOVE-DOM-025

**The mask is installed once, at spawn, is the mover's only passability state, and survives a save because the mover is serialized whole.** `R0471` is `__thiscall(mover, actor)`: it calls `actor->vt+0x20()`, then decrements the result and tests for zero three times — `1 →` a byte store of 0x41 at `mover+0x5` (`L06846`), `2 → 0x44` (`L06847`), `3 → 0x82` (`L06848`) — and a value outside `{1,2,3}` falls through to `L06849` and **stores nothing**, leaving whatever was there. It has **2 call sites** (`EnumRefs callto:R0471`, 2 owners, 0 orphan): `R0184` @`L06850`, the Units-table spawn constructor's tail, and `R0876` @`L06851`, the Humans-table defaults routine — both inside object construction, neither reachable afterwards. The byte's **complete direct-write population** is four instructions: the mover constructor `R0206` @`L06852` (`0x41`, after a `REP STOSD` of `0x2d` dwords = the mover's `0xb4` bytes) and `R0471`'s three (`EnumRefs re:` on the store form — 33 hits / 25 owners / 0 orphan, every other hit on a different object, most of them `MOVE-STEP-010`'s `pos+0x04`/`+0x05` fraction pair written as a `[+0x4]`/`[+0x5]` couple). **So the mask is a cache with no refresh** — and the rival that follows from that, *a deserialized actor keeps the constructor's `0x41`*, is real all the way to its last step and then false: `Unit::CreateObject` (`R1346`) runs the **default** ctor `R0901`, which pushes the literal `"null"` (`L06853`, `StrDump`) into the `Data.bin` name search; no shipped Units row is named `null`; and the search's failure arm reports through `R1347` and the jump to `L06854` at `L06855` — **past** the mask install. It dies because `Unit::Serialize` `R0210` calls `R1348` at `L06856`, *before* its own `CArchive::IsStoring` test at `L06857`, and `R1348` is eleven instructions that push `0xb4` and the mover and call `CArchive::Read` (`R0271`) or `Write` (`R0272`) — the mask is byte 5 of that block and round-trips verbatim

**Confidence.** High (every instruction above is transcribed from full listings of five routines, `evidence/rom-domain-excerpt.md` §2 and §7; the `"null"` literal is `StrDump`'s and the three `CRuntimeClass` records are read out of the PE section table with no disassembler in the loop; the save rival is refuted by a **present** instruction, not by an absent one) / Medium (the write enumeration's blind spot, which is exactly what the rival tripped on: a `re:` sweep over one store form cannot see a **wholesale copy** of the mover, and `R1348` is such a copy)

**Original status.** ● active

**Evidence.** [EXP-0078](../experiments/EXP-0078-movement-domains/)

### MOVE-DOM-026

**What each domain is permitted to enter, terrain and non-terrain counted apart — and the axis is not terrain, it is which of the three block bits the mask carries.** Over the 38 shipped maps' static block plane, rebuilt as the ingest (`TERR-PASS-049`/`050`) and the structure pass (`TERR-STRUCT-068`/`070`/`071`) build it and classified by the arm that set each byte (`tools/domainstop -mode stops`, `evidence/stops.txt`): domain **1** (`0x41`) is stopped by **199 361** terrain cells (Mountain 117 572, water 77 845, tile-word bit 13 3 944) **and** 242 179 non-terrain (type-3 object 69 676, structure 13 527, border 158 976) = **441 540** of 880 704 (50.13 %); domain **2** (`0x44`) by **0** terrain and the same 242 179 non-terrain (27.50 %); domain **3** (`0x82`) by **0** terrain and **158 976** — the border alone — (18.05 %). So **domain 2 passes water and mountain and is stopped by every object, building and ground occupant, while domain 3 is stopped by nothing on shipped terrain except the 8-cell border and another domain-3 occupant**: they are not two grades of one thing, and they disagree on **83 203** cells. Runtime occupancy (bits 6/7) is by construction invisible to a static census and is stated separately: the same masks make bit 6 block domains 1 and 2 and bit 7 block domain 3 (`MOVE-DOM-024`(b), `TERR-PASS-051`). Consequence a route consumer must reproduce: the 8-connected free set — the search steps 8 neighbours and applies **no** corner rule (`MOVE-ROUTE-004`) — falls into **more than one piece on 23 of 38 maps for domain 1 and on 0 of 38 for domain 3**, whose largest piece is the whole interior on every map (`evidence/cross.txt`)

**Confidence.** High (the rule is `TERR-PASS-051`'s named instructions and the arm attribution is the ingest's own four assignments plus the structure pass's OR with 5 and AND with 0xfa; the discriminator is that **bit 1 is set on 158 976 cells and 0 of them by any arm but the border stamp** — an exhaustive re-execution, not a sample — so domain 3's stop set is measured rather than inferred, and the `==`-comparison rival scores **0 / 0 / 0** blocked cells) / Medium (the figures are one corpus on one root; and the attribution reports the arm that wrote a byte **last**, which the ingest's four assignments make well defined but which cannot separate two arms that agree on a cell)

**Original status.** ● active

**Evidence.** [EXP-0078](../experiments/EXP-0078-movement-domains/)

### MOVE-DOM-027

**Nothing narrows a mover's verdict after the mask: no height term, no corner rule, no order-time check, no step-time check.** (a) Both passability predicates were read **end to end** — `R1331` (static plane) and `R0144` (dynamic) are instruction-for-instruction identical apart from the plane displacement: `n = actor->vt+0x1c()`, `n <= 0` returns free, and the `n × n` walk's only memory operand is a byte bit test of the cell's plane byte against a mask **re-loaded from `mover[0x154]+5` on every cell**. No cost read, no height read, no edge or adjacency term, no reachability seed. (b) The **height plane has six references image-wide** (`EnumRefs disp:9451c`, 5 owners, 0 orphan): the line-of-sight pair `R0136`/`R0134` (`AI-SIGHT-006`), the constructor's memset, the ingest's write, and the two reads in `R1088` (`TERR-MOVE-056`) — **none in the search**, so height gates sight and speed and never passability. (c) The two block planes have **no reader below `R1349`** over `EnumRefs disp:10000` (78 hits / 33 owners) + `disp:20000` (60 / 19), 0 orphan — every other owner lies in `R0144…R0227` — so no interface, input, campaign or view routine can consult passability, and there is **no click-time or order-time refusal of a destination anywhere in the image**; a group move writes one loop-invariant cell into every member's order block with no test at all (`MOVE-ORDER-023`). (d) The step routine `R0054` tests no plane (`MOVE-WAIT-008`), and the mask's only other consumer at step time is the claim, which *writes* (`MOVE-CLAIM-007`)

**Confidence.** High for (a) and (d) — full listings, and “no other operand” is an exhaustive read rather than an enumeration / Medium for (b) and (c) as **enumerations**: a `disp:` sweep cannot see an access through a pointer the routine `LEA`'d first (the height plane's one `LEA` is the memset, whose destination never leaves the constructor; both block planes' `LEA` hits are followed to their stores in `TERR-PASS-073`) nor a wholesale copy of the containing structure

**Original status.** ● active

**Evidence.** [EXP-0078](../experiments/EXP-0078-movement-domains/)

### MOVE-DOM-028

**Which shipped classes can be non-ground — and that a player can never command one.** `Data.bin` **Humans**: 210 parameterised rows, `movementType` (slot `0x16`) is **−1 on all 210**, so the base constructor's `1` stands and every human, hero included, is a ground mover. `Data.bin` **Units**: 57 named rows, `movementType` (slot `0x20`) is 1 on 40 and non-1 on **16** — the four difficulty variants each of **Ghost** and **Bee** (2) and **Bat_Sonic** and **Dragon** (3); no row anywhere carries a value outside `{−1,1,2,3}`. The two domain-3 classes are exactly the two with `units.reg` `Z != 0`, i.e. exactly the two allocated as `CAirUnit` and drawn in layer 3 (`REG-UNITS-061`) — an independent second witness for the name *air*, the third being `AI-ACQUIRE-002`'s distance penalty (`MOVE-DOM-024`(e)). The player's own roster contains none of them: the hero is a Human, and the tavern's fifteen hireable types are `Catapult` and `Ballista` (Units, `movementType` 1) plus thirteen `NPC%02d_%d` **Humans** (`MERC-TYPE-001`). Over the 38 maps, all **1739** non-ground type-6 placements (1024 domain-2, 715 domain-3, resolved by `ALM-CLS-038`'s key rule; 4 of 8094 records unresolved) belong to scenario-authored groups — `Monsters`, `Nocturnal`, `Beasts`, `Enemy`, `Ghosts`, `Wild`, `Evil-Creatures`, … — whose `Player+0x28` is 1 or 2, never a human participant's 0 (`UNIT-OWNER-009`). **The corroboration that would fail if the domain assignment were wrong:** scored against its own mask, **0 of 1739** non-ground placements stands on a cell that blocks it, while **258** of them (213 domain-2, 45 domain-3) stand on cells the **ground** mask blocks — against 4 of 6351 for ground placements on either scoring (`evidence/who.txt`)

**Confidence.** Medium (the value tables and the placement scoring are a corpus census on one root, which caps here by rule even though the null model fails hard — a wrong domain assignment cannot make 258 in-terrain placements come out 0/1739 — and the hireable roster is `MERC-TYPE-001`'s reading rather than this experiment's) / **Unknown** (whether a *trigger* can hand a non-ground actor to a human participant mid-mission: the spawners `R0062` and `R0066` and the owner-change `R0064` exist and were not walked over the shipped trigger set, and `Control Spirit` spawns a `Ghost` owned by the caster — `MAGIC-SING-019` — which is a domain-**2** mover a player *can* end up owning)

**Original status.** ● active

**Evidence.** [EXP-0078](../experiments/EXP-0078-movement-domains/)

### MOVE-RATE-029

**The whole rate law, composed, with the instruction for every term — and the composition is five terms, not one.** `R1088(world; actor, u16 srcCell, u8 facing)` is called from **one site image-wide** (`EnumRefs callto:R1088` → 1 hit / 1 owner / 0 orphan, `R0054` @`L06858`), at the **start of a cell transit**, so the rate is frozen for the whole transit and re-derived at the next cell. `dir = ((facing + 0x10) >> 5) & 7` (`L06859`…`L06860`); `dst = src + (i16)world[0x58ec0 + 4·dir]` (`L06861`). Then `domain = actor->vt+0x20()` (`L06862`) forks. **Ground (`domain == 1`)**: `speed` = `[[actor+0x70]+0x3c]+0x44` **zero-extended** when that byte is nonzero (`L06863`…`L06864`, the group term, `MOVE-GROUP-030`), else `(i16)actor+0x8c` (`L06865`, the class `Speed` column); `d = clamp((i8)(height[src] − height[dst]), −32, +32)` over `world+0x9451c` (`L06866`…`L06867`); `v = SpeedMultiplier · speed` with `SpeedMultiplier = world+0x58db4` (`L06868`/`L06869`, `MOVE-PARAM-006`, ships 8 in **both** roots); `v += (v·d) >> 6` **arithmetic** shift, uphill (`d < 0`) reducing (`L06870`…`L06871`); `c = ((u8)(cost[src] + cost[dst])) >> 1`, a **byte** add that wraps at 256, and `if c == 0 then c = 8` (`L06872`…`L05504`); `v = v / c` **signed** (`L06873`); `v = clamp(v, 1, 63)` (`L06874`…`L06875`). **Non-ground (`domain != 1`)**: `v = (speed·8)/8` — the identity — from the **same two sources in the same order** (`L06876`…`L06877`), with **no** multiplier, **no** slope, **no** cost lookup, then the same clamp. Consequence a consumer must carry: the two arms **agree exactly** when `SpeedMultiplier == 8` and mean cost is 8, which is what ships, so no corpus can separate them; move either and only the ground movers change. Then `mover+0xa8 = v`, `mover+0xae = dir` (`L06878`/`L06879`), the per-axis steps by `MOVE-DIR-034`, and `mover+0xaa = ceil(256 / step)` (`L06880`…`L06881`). `cost(cell)` is `R1087`, reading the plane at **`world+0x00000`** and **not a pure read** — with `block[cell] & 0x20` and a nonzero byte at the cell's `world+0x540b4` record `+0xe` it shifts the stored byte right by 2 and writes it back (`L05498`/`L05499`)

**Confidence.** High (every term, its address and its arithmetic form — `SAR` against `SHR`, the byte-width add, the signed `IDIV`, the zero- against sign-extension of the two speed sources — is transcribed from the raw listing in `evidence/listings.md` §1–2, and the single call site is an `EnumRefs callto:` with 0 orphan)

**Original status.** ● active

**Evidence.** [EXP-0093](../experiments/EXP-0093-move-rate/)

### MOVE-GROUP-030

**The speed override `TERR-MOVE-058` left Unknown is a GROUP term, and it is the minimum `Speed` over the group's members.** `actor+0x70` is the AI **group** (`AI-GROUP-009`) and `grp+0x3c` its `0x50`-byte AI record, so `R1088`'s `[[actor+0x70]+0x3c]+0x44` is `grpAI+0x44` — the byte `AI-MOVE-023` already reads as a flag at `L06882`. Both group-order setters compute it the same way: a local initialised to **`0xfa`** (`L06883`, `L06884`), then a per-member loop that compares the member's 16-bit speed at `+0x8c` with the running minimum and, unless greater-or-equal, copies the low byte of that speed into the local (`L06885`…`L06886`, and `L06887`…`L06888`), then `grpAI+0x44 = min` (`L06889`, `L06890`) beside `grpAI+0x20 = 4`, the Move order. It is cleared to **0** together with the order code when the group's per-member pass ends (`R0200` @`L06891`/`L06892`). So **a unit under a group order moves at its slowest companion's rate and reverts to its own class `Speed` when the order clears**, and because the store masks to 8 bits while the class fallback is a sign-extending load, the group term is **unsigned** where the class term is signed. Instrument for the writer set: `EnumRefs disp:44`, 74 byte-wide hits image-wide, of which exactly four in the AI module code-region touch `[reg+0x44]` as a byte — two writes, one clear, one compare; blind, as every `disp:` sweep is, to a wholesale structure copy

**Confidence.** High (the initialisation, the comparison, the store, the clear and the two call sites are named instructions, and the `min` shape is the loop's own arithmetic) / **Medium** (that a *running* game reaches this store on any particular order: the gate at `[ESP+0x18]` is derived from `[[grp+0x44]+0x30]+0x1f == 2` and a spread test against `world+0xa824`, neither identified — see the write-up's open questions) / ~~**Unknown** (whether any path writes `grpAI+0x44` while `grpAI+0x20` is not a move order)~~ — **both close, and one clause of this row falls, by [EXP-0094]**. The gate is a single formation flag: the two-indirection comparison is the owning `Player`'s formation mode `[[grp+0x44]+0x30]+0x1f`, default **2** (`AI-FORM-037`), and the spread test is a **Chebyshev distance in whole cells to the group centroid** against `AImanager+0xa824` — a compile-time **2** on the **AI manager**, not `world+0xa824`, which is the wrong object (`AI-SPREAD-038`, retracted.md). The store fires **iff** the group moves in formation (`MOVE-GATE-035`), and no path writes the byte outside a group Move/Swarm-2 order except the record's own constructor and its raw `CArchive` (de)serialization (`MOVE-GROUP-037`). **And the clear is retracted**: `R0200` has no caller by any of four instruments (`AI-DEAD-036`), so a unit does **not** revert to its own `Speed` when the order ends

**Original status.** ● active (amended)

**Evidence.** [EXP-0093](../experiments/EXP-0093-move-rate/), **[EXP-0094](../experiments/EXP-0094-group-rate/)**

**Amended.** The group-rate clear and world-field ownership clauses are partially retracted. MOVE-GROUP-037 and the correction in retracted.md state the retained field and AI-manager owner.

### MOVE-TURN-031

**Stepping requires matching facing; route destruction and final default0x10 were false interpretations.** `R0054` derives next-cell facing in 32-unit steps and tests current against desired before its rate/step branch. `L06893 CALL R0249` advances current facing without touching a route; the short-arc snap requires the full mover+a0 dword to be zero. MOVE-TURN-044 gives the local turn update. The table destination binding stands: Units slot9 atL06894 and Humans slot7 atL06895 address mover+a. The old clause that67 unparameterized rows keep0x10 as the resulting actor rate is partially retracted. The mover constructor writes 16, then Unit defaults write8 to the same allocated object; Human derive later copies low8(actor+8c). MOVE-RATE-052 and MOVE-RATE-053 distinguish these producers. Earlier raw table statistics were not remeasured by these corrections and do not establish final live rates.

**Confidence.** **High** for the named local instructions and table destinations. Whole-action elapsed time, final corpus-wide actor rates and first post-LOAD scheduling are not established.

**Original status.** ● partially retracted

**Evidence.** [EXP-0093](../experiments/EXP-0093-move-rate/), [EXP-0324](../experiments/EXP-0324-turn-continuation/), [EXP-0329](../experiments/EXP-0329-mover-rate-binding/); [retraction](retracted.md)

**Amended.** Route destruction, unconditional snap, elapsed-time and final-default-rate clauses are partially retracted. MOVE-TURN-044 and MOVE-RATE-052/MOVE-RATE-053 state the narrower relations; retracted.md records their scope.

### MOVE-CLOCK-032

**The displacement is one step per actor per SUB-TICK, it is counted in ticks and never measured in milliseconds, and the presentation tick that drives animation is issued from the same loop iteration.** `R0047` has **2 call sites image-wide** (`EnumRefs callto:R0047`, 0 orphan): `R0039` @`L02036` and `R0054` @`L06896`. Every path through the actor update reaches exactly one of them — `R0178` calls `R0039` and **returns immediately** when either fraction is not `0x80` (`L06897`…`L06898`), and otherwise reaches `R0054` once at its tail (`L06899`); `R0016`'s arms are a jump table. Above that the chain is single-caller at every step: `R0427` ← `R0193` (1 hit) ← `R0147` (`L01863`, unconditional), and `R0193` increments `server+0x04`, the sub-tick counter. **So one actor advances by `mover+0xb0`/`+0xb1` exactly once per sub-tick**, and the arrival test is `mover+0xac >= mover+0xaa` — a tick count against a tick count (`L06900`…`L06901`), with **no elapsed-time term anywhere in the routine that writes the position**. Three consequences, all of which a consumer gets wrong by modelling seconds: cells **per tick** is invariant; cells **per second** is `1000 / (T · campaign+0x3f0)` and therefore moves with the `[GameOptions] Speed` index; frame rate cannot enter, because `R0454` is a **deadline loop that repeats** rather than a scaler (`L02630 JBE`); and `campaign+0x3dc & 1` clear stops **both** the simulation and the `0x401` presentation tick (`L03387`/`L06902`), so a paused unit does not drift and its animation does not either. On the normal play arm the simulation sub-tick (`L02626`) and the `0x401` tick (`L02627`) are two calls of **one** iteration in a fixed order, simulation first — they are not two clocks but two consumers of one pacer (`SESS-PACE-018` bounds where that stops being true)

**Confidence.** High (the two call sites, the single-caller chain, the tick-against-tick arrival test and the two calls' adjacency in one loop body are named instructions and `callto:` enumerations with 0 orphan) / **Medium** (that no *other* arm of the engine advances an actor twice in one pacer iteration: `R0193`'s second caller `R0075` does run it sixteen times in a loop, and is a profiler reached from `R0261`, not from the idle handler — read, but its own caller set was not enumerated)

**Original status.** ● active

**Evidence.** [EXP-0093](../experiments/EXP-0093-move-rate/)

### MOVE-LIMIT-033

**The customisation limits of the rate (goal G2), by complete enumeration of the law's input domain rather than by sample.** (a) **The clamp `[1,63]`** (`L06903`, `L06875`) is a hard-coded pair of immediates; at `SpeedMultiplier` 8 and mean cost 8 the ceiling first bites at `Speed = 63`, against a shipped maximum of 35, so it is a guard on shipped data and a wall on authored data. (b) **The transit quantisation is the severe one.** `mover+0xaa` is a whole number of sub-ticks and the fractions are snapped to the cell centre when it is reached, so the surplus travel is discarded and every `v` in a class crosses a cell in the same time: `v ∈ [1,63]` yields only **27** distinct transit times and the largest class is **12** values wide (`v` 52..63 all take 5 ticks). Against the shipped `Speed` column that is **22 distinct values → 15 distinct transit times at cost 8, 13 at cost 6, 11 at cost 16**. (c) **The slope term is a `>>6`**, so a height delta under 4 changes nothing at `Speed` 16. (d) **A diagonal is not `√2`**: the `0.707` truncation and the round-up together leave the diagonal transit between **0.97×** and **1.15×** of `√2 ×` the straight one over the shipped speeds. Which of these move a shipped file's bytes if lifted: `Speed` and `RotationSpeed` **yes** (`world.res:data/data.bin`), `SpeedMultiplier` and the `Cost*` alphabet **yes** (`world.res:data/map.reg`); the clamp, the `>>6`, the `256` grid, the `0.707` and the nine-arm tick ladder **no** — none of them is carried by any shipped file. Shipped alphabets, identical in the EN and RU roots (0 differing rows over 333): `Speed` 22 distinct values in 8..35 (mode 19), `RotationSpeed` 16 distinct in 8..23 (mode 19), 67 rows unparameterised in both, `movementType` `−1:277 1:40 2:8 3:8`

**Confidence.** High (the collapse classes are a **complete enumeration** of the law's domain by a re-implementation whose every step cites its instruction, `tools/movespeed -mode limits`; the byte-moves-or-not column is a statement about which file carries each value, and each is named) / **Medium** (the shipped alphabets: two roots, one version of each, under EXP-0049's `data.bin` grammar and EXP-0032's `.reg` framing)

**Original status.** ● active

**Evidence.** [EXP-0093](../experiments/EXP-0093-move-rate/)

### MOVE-DIR-034

**The eight directions, the diagonal constant, and the per-axis step — the last three things a consumer needs to compute the next position.** `world+0x58eb0` and `world+0x58eb8` are two 8-byte tables written once by the world init `R0116` (`L00472`…`L00473`; `EnumRefs disp:58eb0` 4 hits / 1 write, `disp:58eb8` 5 hits / 1 write, 0 orphan): `dx = [0,+1,+1,+1,0,−1,−1,−1]`, `dy = [−1,−1,0,+1,+1,+1,0,−1]` — clockwise from north, all in `{−1,0,+1}`. The packed-cell delta table at `world+0x58ec0` is built from those two in an 8-iteration loop as `(dy << 8) + dx` (`L06904`…`L06905`), matching `MOVE-STEP-010`'s `(y<<8)\|x` packing. The step stores: **straight** (`dx·dy == 0`) is an 8-bit `IMUL` of `v` by the component (`L06906`/`L06907`), so the step is `±v`; **diagonal** is `trunc(v · component · K)` through `FILD` / `FMUL double ptr [L06908]` / the CRT `ftol` at `R0279` (`L06909`…`L06910`). **`K` is `0.707` exactly, not `√2/2`** — the eight bytes at `L06908`, read out of `rom.exe` through the PE section table without a disassembler, are `39 b4 c8 76 be 9f e6 3f` = `0.70699999999999996` (`evidence/diag-constant.txt`)

**Confidence.** High (the sixteen immediate stores, the delta loop, both step forms and the `FMUL` operand are named instructions; the constant's value is the shipped file's own bytes)

**Original status.** ● active

**Evidence.** [EXP-0093](../experiments/EXP-0093-move-rate/)

### MOVE-GATE-035

**The group rate term applies exactly when the group moves in FORMATION — one local flag decides both, and it is governed by two gates neither of which is data.** `R0108`/`R0157` seed `[stack+0x18] = 1` (`L06911`, `L06912`) and then run **gate 2**, the per-player formation mode `[[grp+0x44]+0x30]+0x1f` (`AI-FORM-037`): `== 2` takes the conditional arm, `!= 2` sets the flag **to the mode byte itself** and skips the spread test entirely (`L06913`…`L06914`, `L06915`…`L06916`), so `0` disables formation and any other nonzero value forces it. On the conditional arm the routine computes the group centroid with `R0140` — the members' 1/256-cell positions summed, divided **unsigned** by `grp+0x0c`, high byte of each taken — and per member runs **gate 1**: `R0167(memberCell, centreCell)` is `max(\|dx\|,\|dy\|)`, Chebyshev in whole cells, and the unsigned compare of the distance with the byte at `[table + 0xa824]` (the below-or-equal branch keeps the flag) clears the flag for the whole group the moment one member exceeds the threshold (`L01033`/`L06917`, `L01034`/`L06918`; the threshold is `AI-SPREAD-038`). The **same** flag is then tested twice: at `L06919` it forks the per-member loop (`MOVE-FORM-036`) and at `L06920` it gates the rate store `L06889` — and the running minimum is updated **only inside the formation arm**, because the plain arm jumps over it (`L06921` → `L06922` → `L06923`). Consequence for a consumer: `MOVE-RATE-029`'s group speed source is live iff the last group Move/Swarm-2 order this group received was issued in formation

**Confidence.** High (both gates, the fork and the store gate are cited instructions in two routines read end to end; the mode byte's identity rests on an `EnumRefs "re:.*\+ 0x1f\].*"` sweep of **8 hits / 8 owners / 0 orphan** image-wide, four of them stack, and the threshold on a `disp:a824` sweep of **3 hits / 3 owners / 0 orphan**)

**Original status.** ● active

**Evidence.** [EXP-0094](../experiments/EXP-0094-group-rate/)

### MOVE-FORM-036

**A group move DOES distribute destinations: there is a formation, there is a per-member offset table, and there is a spread test — `MOVE-ORDER-023`'s headline is refuted, through the blind spot that row's own confidence cell named.** On the formation arm each member's order block records `ord+0x24 = memberCellX − centroidCellX` (`L01031`, `L01032`) and `ord+0x26 = memberCellY − centroidCellY` (`L06924`, `L06925`) as `i16`, then the routine reads them back **as bytes** and issues `R0301(member, X + dx, Y + dy)` (`L06926`…`L06927`, `L06928`…`L06929`); on the plain arm every member gets the unmodified `(X, Y)` (`L06921`, `L06930`). `R0301` clamps the destination into the playable rectangle `world+0x58ee0..+0x58ee3`, writes `ord+0x0a = (y<<8)\|x`, `actor+0x50 = 1` and `ord+0x08 = 1` — **and that last store is the byte store of a register value at `L01930`, the register loaded `1` at `L00604`**, i.e. the move opcode arrives in a register, which is exactly the encoding `MOVE-ORDER-023`'s immediate-store enumeration states it cannot see. The offsets are scratch: `EnumRefs disp:26` is 11 hits image-wide and exactly **4** lie in `L06931..L06932`, the two stores and the two byte reads inside these two routines, so nothing re-forms a group later

**Confidence.** High (both arms and the clamp are full listings of routines read end to end; the refutation is an instruction the earlier row's instrument is documented as excluding, not a disagreement about what a listing says)

**Original status.** ● active

**Evidence.** [EXP-0094](../experiments/EXP-0094-group-rate/)

**Amended.** `MOVE-216` narrows two wordings: `X + dx`, `Y + dy` is an 8-bit sum modulo 256 per axis, and the clamp into the playable rectangle is an unsigned byte clamp of that sum, so a sum below 0 does not go to the near edge. The other facts stand.

### MOVE-GROUP-037

**The complete writer set of `grpAI+0x44`, and the finding that NOTHING clears it — so a group keeps a rate it can no longer justify.** Instruction-level writers, from `EnumRefs disp:44` over the whole image (**630 hits / 270 owners / 1 orphan**, of which 48 are byte-wide on a register base and exactly **6** have a `[grp+0x3c]` base): `L06889` and `L06890`, the two gated stores (`MOVE-GATE-035`); `L06891`, the only clear — **and its routine `R0200` is unreachable** (`AI-DEAD-036`). The remaining two hits are reads: `L06882` in the group order-4 arm and `L06933`/`L06863` in the rate routine. Two further writers exist that **no displacement sweep can see**, and they are named rather than left to the blind spot: the record's constructor `R0150` zeroes the whole `0x50` bytes (`L06934`…`L06935`, `REP STOSD` × `0x14`), and `R1350`, the record's `Serialize`, is a **raw `CArchive::Write`/`::Read` of `this` for `0x50` bytes** (`L06936`/`L06937`) — so the group rate is in every save carrying a group, and a load writes it wholesale. Lifecycle, each hop a cited routine: a **player** order always allocates a new group (`R0196` → `new(0x48)` → `R0149` → `R0150`), so it starts at 0; a **scenario** group is the authored one and persists, and guard / aggressive / stand-ground / patrol / roam write only `grpAI+0x20`; a member dying or being re-ordered goes through `R1140`, which unlinks it and zeroes `actor+0x70` and touches nothing else, **so the group keeps the departed member's `Speed`**. The order ending does not clear it either — `R0154`'s only use of the byte is as a boolean guarding `ord+0x6c = 1`, and over the image `disp:6c` (496 hits / 248 owners) puts **three** hits in the simulation modules, all of them stores

**Confidence.** High (the writer and reader sets are printed enumerations with their instrument and both of that instrument's blind spots discharged by name; the unreachability is `AI-DEAD-036`) / **Medium** (that a *running* game ever leaves a stale value in play: the persistence argument is a reading of which routines write the byte, not an observation of a session)

**Original status.** ● active

**Evidence.** [EXP-0094](../experiments/EXP-0094-group-rate/)

### MOVE-AREA-038

**The complete movement-side reader set for both block planes, and the one channel through which an area effect reaches it.** Instrument: `EnumRefs disp:10000` (78 hits / 33 owners) and `disp:20000` (60 / 19), 0 hits in orphan or undisassembled code, re-run here and agreeing with `MOVE-DOM-027`'s counts. Every plane read in the movement path is a byte bit test of the cell's plane byte against the mask `mover+0x5` reloaded per cell, in six routines: `R1326` and `R1331` on the static plane, `R1327`, `R1328`, `R1329`, `R1330` and `R0144` on the dynamic plane, plus the copies inlined in the driver `R0053` (`MOVE-SEARCH-001`). **No movement routine reads an area-effect layer slot, a cell-record occupant slot, or a plane bit by immediate.** The mask population is `R0471`'s three stores `0x41`, `0x44`, `0x82` (`MOVE-DOM-025`), so the only plane bits that can ever block are 0, 1, 2, 6 and 7. An area effect therefore reaches the search through exactly two channels, both of them writes performed by `R0453` when it recomputes a cell from its record (`MAGIC-WALLBLOCK-045`, `MAGIC-AREACOST-046`): the `wall_of_earth` layer slot `payload+0x20` sets bits 0 and 2 on **both** planes, and any occupied layer slot multiplies the cell's cost byte by 4, which `MOVE-COST-002`'s `movementType == 1` arm reads inline at the destination cell. The area module's own two plane writes reach neither: bit 5 (`L05450`) and bit 4 (`L05456`, `L05457`) are in no mask, and bit 4's only consuming reader is a serializer (`TERR-PASS-148`). **`R0144` is a standalone footprint query on the dynamic plane** — instruction-for-instruction `R1331` apart from the displacement, per `MOVE-DOM-027` — with 5 call sites in 2 owners, `R0209` and `R0142`; it is not part of the search

**Confidence.** High for the reader set as an exhaustive read of six listings, and for the two channels, each a named instruction in `R0453` / Medium for the enumeration's completeness, whose blind spot is the one `TERR-PASS-073` names: a `disp:` sweep cannot see an access through a pointer the routine `LEA`'d first, and the two address-of-cell getters `R1349` and `R1351` had their callers enumerated (1 and 2, neither a mover) rather than being covered by the sweep

**Original status.** ● active

**Evidence.** [EXP-0174](../experiments/EXP-0174-area-movement/)

### MOVE-GATE-039

**(rom.exe) No actor is displaced except from inside one call of the order machine, so an actor the machine refuses cannot move at all.** `MOVE-CLOCK-032` names `R0047` as the routine that writes the position. Closing the call graph above it with `EnumRefs callto:`, whole image, 0 orphan at every step: `callto:R0047` → 2 hits, `R0039` @`L02036` and `R0054` @`L06896`; `callto:R0039` → 3, `R0016` @`L06938`, `R0178` @`L02035`, `R0043` @`L06114`; `callto:R0054` → 2, `R0178` @`L06899`, `R0043` @`L01907`; `callto:R0178` → 2, `R0016` @`L01932`, `R0087` @`L06117`; `callto:R0043` → 2, `R0042` @`L06113`, `R0016` @`L06939`; `callto:R0087` → 1 and `callto:R0042` → 2, all of them inside `R0016`. `callto:R0016` → 2, `R0037` @`L00086` and `R0038` @`L00087`. `R0038` is a loop that calls the machine for every element of a list and its own `callto:` is **0 hits**, which `INSTRUMENT.md` rule 7 says is a tell rather than an answer — so every section of the image was scanned for the stored little-endian dword (`tools/effectgate -mode refs`): `R0038` appears **0** times, so nothing reaches it; `R0016` appears 0 times, consistent with one direct `CALL`; and `R0037` appears **3** times, at `L03030`, `L03031` and `L03032`, offset `0x18` in the three actor vtables, which reproduces `MOVE-TICK-009`'s slot 6 from a different instrument. Inside the machine, only one arm above the order switch reaches a displacement — progress arm 3 at `L00096`, which calls `R0039`. Progress arm 4, the refusal `MAGIC-ACTGATE-079` describes, calls nothing. **So a refused actor is not slowed and does not drift: no instruction that writes its position can execute.** The same closure bounds the refusal's one escape (`MAGIC-ACTGATE-079`): `mover+0x98`, the flag that admits the machine's un-gated tail, has exactly three setters — `L01720` in `R0178`, `L00161` in `R0043` and `L00162` in `R0055`, whose two callers are those same two routines (`EnumRefs disp:98`, 215 hits / 140 owners / 4 orphan; `disp:99`, 0 hits) — and all three sit inside executors the closure puts behind an order arm. So while an actor is refused the flag can never be raised again, and the tail's own `L05750` clears it

**Confidence.** **High** (six `callto:` enumerations with 0 orphan hits at every step, and the two results that a `callto:` cannot settle — a zero and an all-`RDATA-SLOT` set — settled by a raw scan of every section for the stored dword, which is the instrument that can see a pointer table) / **Medium** that no *other* routine writes an actor's position without going through `R0047`: that identification is `MOVE-CLOCK-032`'s and was cited rather than re-derived

**Original status.** ● active

**Evidence.** [EXP-0179](../experiments/EXP-0179-effect-action/)

**Amended.** `EXP-0546` (`AI-510`): a rel32 scan finds 5 call sites of `R0178` and 4 of
`R0043`, not the 2 and 2 listed above; `L14756`, `L14757`, `L14758`, `L14182` and
`L14183` lie in six state functions with no rel32 caller found (`AI-516`). The three setters of
`mover+0x98` stand (census family `m98`); "all three sit inside executors the closure puts behind
an order arm" is Medium until those callers are found.

### MOVE-STEP-040

**(rom.exe) The refusal begins on a cell centre, so a step already in flight completes.** `R0016` writes the parking value only when the order object's progress byte is already 0: `L05744` loads the byte at `+0x9`, `L06940` tests it and `L05745` jumps to `L06941` when it is non-zero (rel8 `0x03`). `AI-ORDER-039` establishes that progress 0 is the tick the actor stands on a cell centre, `R0040` testing `pos+0x4 == pos+0x5 == 0x80`. An actor in transit is in progress state 3, whose arm at `L00096` calls `R0039` — the one arm above the order switch that still advances a step — sets `actor+0x54 = 1`, and clears the progress byte when `R0040` reports arrival (`L06942`…`L04569`). The state is entered by the walk arm itself at `L06943` and by `L06944`, `L06945` and `L00107`, each immediately after the same `R0040` test fails. So the sequence is: the effect attaches, the actor finishes the cell it is entering, the progress byte returns to 0, and the gate fires on the following tick. **The observable is a stop aligned to the grid, never a stop between cells**

**Confidence.** **High** (the order of the two tests inside one routine, the arm's own call and its clearing condition are named instructions, byte-asserted at their own addresses; the cell-centre meaning of progress 0 is `AI-ORDER-039`'s, cited)

**Original status.** ● active

**Evidence.** [EXP-0179](../experiments/EXP-0179-effect-action/)

### MOVE-EFFLIST-041

**(rom.exe) No routine in the movement path reads the drawable's effect list, so the list is not a second immobilisation mechanism.** `MOVE-GATE-039` and `MAGIC-ACTGATE-079` place the only refusal in the order machine, on `actor+0x144`. The effect list at `drawable+0x124`/`+0x128`/`+0x12c` was checked separately. It has one reader, `R0615`, whose complete call-site set is fourteen addresses over six routines, every one of them between `L05789` and `L05801` in presentation code (`MAGIC-EFFLOOK-083`). A displacement sweep of the list's own three fields over the whole image, `EnumRefs disp:124 disp:128 disp:12c imm:124`, returns 71, 78, 130 and 10 hits. Every hit in the code-region and code-region family -- the order machine, the movers, the AI -- is a **byte** access at `+0x12c` on the simulation actor, which is the reach field `R0004` compares a distance against at `L06946`, while `R0615` reads `drawable+0x12c` as a **dword**. The `imm:124` hits are three stack frames, two address computations at `+0x1244` and `+0x124c`, and five additions of the constant 0x124 to a base, of which two are `R0509`'s own message arms. No simulation-family access to the list was found.

**Confidence.** **High**, scoped to what was searched: two instruments with different blind spots for the reader's call sites (a reference index on the repaired function table, and a raw `E8 rel32` scan of every executable section) agreeing address for address, and a displacement sweep over the whole image reduced by access width and by base class rather than by address family alone. Blind spot: a read of the list through a pointer held in a register with no displacement, or through a computed call, is invisible to both

**Original status.** ● active

**Evidence.** [EXP-0182](../experiments/EXP-0182-effect-at-actor/)

### MOVE-072

**`mover+0x90` is not "route list non-empty" — it is a boolean "actor already stands on the route's own resolved endpoint" flag. Image-wide, `1` is written only at `L00457`, inside `R0178`'s own walk-arm tail; `0` is written at eight further sites across seven routines, `R0178` itself included — not "only in `R0178`," as this row first had it.** A whole-image write-site census (`evidence/mover90-write-census.json`, this round) finds every store to `[reg+0x90]` with no index register across the whole `.text` section by linear-sweep capstone decode — sequential decode with no control-flow following, whose own blind spot is a byte sequence that is really embedded data, or a misaligned instruction tail, decoding as a spurious hit — then keeps the sites whose base register was loaded from `[x+0x154]` (the mover-pointer fetch) within the 25 preceding decoded instructions. It finds 150 raw `disp+0x90` stores and nine through a mover pointer: `L00457` (value 1) and `L06947` (value 0), both inside `R0178`, read whole this experiment; `L00458` and `L01715` (both value 0), inside `R0154`, the Move arm's own per-member routine, also read whole this experiment; and five sites outside this experiment's nine-routine scope, each storing 0 — `L06948` (`R0301`), `L06949` (`R1352`), `L06950` (`R0010`), `L06951` (`R1353`), `L06952` (`R1354`). Attribution for those five follows `Image.body()` recursive descent seeded from those five entries, which independently confirms each site falls inside that routine's own reachable body; this experiment did not read any of the five whole, so nothing beyond "this routine writes 0 here" is claimed for them. `R0178`'s own two writers work as before: the 32-bit store of zero to `+0x90` at `L06947` clears it unconditionally right after the static search `R0053` returns (`L06802`), regardless of that search's own result; the 32-bit store of 1 to `+0x90` at `L00457` sets it, later in the same tail, only when the actor's own current cell (`[actor+0x10]+2`) equals `mover+0x76` (`L06953` compares the 16-bit cell with `+0x76`, `L06954` branches on unequal) — and only on that branch does the routine return immediately (`L06955`..`L06956`), skipping the rest of the tail, including the call into the stepper `R0054`. `mover+0x76` itself, set earlier in the same tail (`L06957`/`L01721`), takes the cell word from the search result node at `[actor+0x164]+8` when the static search's own count field `[actor+0x168]` is nonzero, or collapses to the actor's own current cell when it is zero — the same branch that sets `mover+0x98` (`AI-ROUTE-045`'s route-search-failure flag) to 1 (`L01720`). So `mover+0x90 = 1` fires in exactly two circumstances, both inside `R0178`: a genuine "already there," or the degenerate case where a total search failure collapsed `mover+0x76` onto the actor's own cell. The gloss `AI-MOVE-023` gives the same flag, at its own read of `R0154`'s `L06958` branch comparing `+0x90` with zero, is corrected the same way — see `claims/retracted.md`, whose row is extended this round to also cover that routine's own arrival-branch gloss, "route list `pth+0x90` cleared": the two 0-writes this census finds inside `R0154` (`L00458`, `L01715`) clear `mover+0x90`, not a route list, either

**Confidence.** High for the two `R0178` writers and their conditions (cited instructions inside one routine read whole this round) and for the census's own site-and-value findings (a deterministic scan, independently reproduced from `regen.sh`) / Medium for the routine attribution of the five sites outside this experiment's own nine-routine scope, which rests on recursive descent from entries the census script did not itself discover, not on a fresh whole-body read of those five routines

**Original status.** ● active

**Evidence.** [EXP-0386](../experiments/EXP-0386-engagement-under-occupancy/EXP-0386.md)

**Amended.** `AI-588` reads `R1352` whole and finds the `mover+0x90` := 0 store at `L06949` in its body, so the routine attribution of that one site, Medium above, is read in the body. The other four sites' attribution stays Medium.

### MOVE-073

**`R0043`, the pursuit order's own walk/search routine, has no `MOVE-WAIT-008`-style wait-and-turn branch anywhere in its 247 instructions — but it is not a universal "every path reaches the stepper" either: three named exits return without calling it, and one of the routines it calls can raise `mover+0x98` against an occupied approach through a mechanism this row did not previously read.** The three exits: not centred (`L06959`/`L06960` false, `L06961` calls `R0039` and returns at `L01891`); already within stop distance (`L00583 ja L06116` taken, turns via `R0051`/`R0056` and returns at `L06962`); and the routine's own reused-route match, where the current cell already equals both `mover+0x76` and `mover+0x8c` (`L06963`/`L06964`, both `jne` not taken), which increments the progress counter `mover+0x09`, clears `mover+0x7c`, and returns at `L06965` without calling the stepper. Every other path — a refreshed dynamic route, or the static search running at all — does reach the stepper `R0054` unconditionally, at `L01907`. The static search this routine runs is at `L01894`, not `L06802` as this row first had it (`L06802` is `R0178`'s own call to the same search); `MOVE-PLANE-005`'s own unit-blind static plane means a destination cell occupied only by another actor does not fail that search — it still returns a route ending at the literal requested cell — and this routine's own direct setter (`L00161`) fires only on a **total** static-search failure (`[esi+0x168] == 0` after the call at `L01894`). But this routine also calls `R0055` at `L01901`, passing the target actor as `altTarget` — Picker B's own contact-ring search (`MOVE-ALT-018`/`MOVE-ALT-020`), read whole this round for `AI-335`'s own correction — and that routine's own `mover+0x98 = 1` store at `L00162` (`MOVE-GATE-039`'s third setter) is reachable from here too, under the same two-part gate `AI-335` names: the inner dynamic-plane search against the goal comes back empty, and the branch that picked that goal aimed straight at the final destination. **So "never on mere occupancy" is unsupported**, and what an every-approach-occupied pursuit actually produces is Unknown — narrower than either "always waits like an ordinary walk" or a flat "fails" — because the occupied cells' labels depend on the relaxation path. `R0042`, the out-of-position wrapper `AI-PURSUE-040` already reads, confirms the wait-and-turn absence at its own call site: it calls `R0043` once (`L06113`), tests only whether the actor ended up centered (`R0040`, `L06966`), and on failure writes `ord+0x09 = 3` at `L00107` — entry into progress state 3, the in-transit step-along-the-path arm `MOVE-STEP-040`/`AI-ORDER-039` already name, not a retry marker — before unconditionally setting `actor+0x54 = 1` on every path

**Confidence.** High for the structural exit enumeration (both routines read whole this round — 247 and 21 instructions, 0 unresolved — every exit from `R0043`'s tail traced by hand) and for the corrected static-call address and progress-state gloss / Medium for what an occupied-but-passable approach ordinarily produces through the unconditional stepper call, which composes `MOVE-PLANE-005`/`TERR-PASS-051`'s already-published occupancy-blindness with this round's caller rather than re-deriving the passability test itself / Unknown, explicitly, for the every-approach-occupied scenario specifically: the distribution of labels on occupied cells remains open

**Original status.** ● active

**Evidence.** [EXP-0386](../experiments/EXP-0386-engagement-under-occupancy/EXP-0386.md)

**Amended.** EXP-0807. A labeled intermediate near goal bypasses the contact picker and can give a step with refusal clear (Medium for a surrounded victim). At an unlabeled final goal with no ring label below 65535, the picker returns zero. An empty dynamic list in mode 1 then raises refusal. Occupancy alone does not specify the labels.


## Near-search sub-goal on a static route

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-208 | `R0055` aims the local search at the final goal when the static route has at most `StaticIsntNeeded` (shipped 5) nodes; else at the head if over `DynamicByStaticLookup` (shipped 3) cells away; else at index `DynamicByStaticLookup`. | High / Medium | ● active | [EXP-0653](../experiments/EXP-0653-rom1-ai-seven/) |

### MOVE-208

Listing `evidence/code-en/listings/near-search.txt` (EXP-0653, `R0055..L18070`, 131 instructions, read whole). The static route is the actor's list at `actor+0x160` (head), `+0x164`, with its count at `+0x168`; a node's cell word sits at node `+8` and its next pointer at node `+0`.

- Count N is `actor+0x168` (`L18071`). When N is nonzero, `edi` becomes the larger of the two absolute axis differences between the actor's cell word and the head node's cell word, a Chebyshev cell distance (`L18072..L18073`).
- N at most `world+0x585c8` (`L16396..L18074`): the goal is `mover+0x76`, the final destination, kind 1 (`L16407..L16397`).
- Otherwise, when the head distance exceeds `world+0x585c4` (`L18075..L15403`): the goal is the head node's cell, kind 2 (`L18076..L18077`).
- Otherwise the code walks `world+0x585c4 + 1` nodes from the head pointer with the next pointer, taking the cell of the last node reached (`L18078..L18079`): the node of index `world+0x585c4` when the head is index 0. This is kind 3. A non-positive walk count takes the head.
- `R0053` then runs with flag 0 from the actor's own cell to that goal (`L01908`). When the dynamic list at `actor+0x184` is empty and the kind is 1, `mover+0x98` becomes 1 (`L01909..L00162`). When N was nonzero and the head distance is at most `world+0x585c4`, the head node is unlinked and freed (`L18080..L01911`).
- The two thresholds are `StaticIsntNeeded` 5 and `DynamicByStaticLookup` 3 in both roots (`MOVE-PARAM-006`). With those values: N of 5 or fewer goes to the final cell; N of 6 or more goes to the head when it is 4 or more cells away, else to the fourth node, which exists because N is at least 6.

**Confidence.** High for the branches, comparisons and walk, read in one routine. Medium that the head pointer `+0x160` is the node nearest the actor: the static extractor was not read in this experiment, and `MOVE-205` reads the dynamic one.

**Amends.** `MOVE-REFRESH-012` clause (d): it names the static list's tail waypoint; the far branch reads the head pointer. Thresholds and the 5-node rule stand.

**Unknown.** Settle with the original: `rom.exe` EN, a mission map from the install, a ground unit ordered over 20 cells round an obstacle; record the unit's cell each tick and compare the turning cells with the static route's fourth node.

## Centered turn continuation

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-TURN-044 | The turn call advances orientation; its byte estimate is recomputed, not consumed as a countdown. | High | ✔ promoted | [EXP-0324](../experiments/EXP-0324-turn-continuation/), complete instruction listings and labelled derived transition examples |
| MOVE-RATE-052 | Mover construction, actor defaults and table binding are separate producers. | High | ✔ promoted | [EXP-0329](../experiments/EXP-0329-mover-rate-binding/), instruction, binding and vector measurements |
| MOVE-RATE-053 | Human derive replaces the mover byte with the low byte of the current actor speed word. | High | ✔ promoted | [EXP-0329](../experiments/EXP-0329-mover-rate-binding/), complete derive listing and discriminating transfer vectors |
| MOVE-RATE-054 | Effect selector18 adjusts the target's mover byte before invoking that same target's derive. | High | ✔ promoted | [EXP-0329](../experiments/EXP-0329-mover-rate-binding/), original table values and effect-to-call vectors |
| MOVE-RATE-055 | The reached byte consumer changes facing and an estimate; its actor comes from an argument, not incoming ECX. | High | ✔ promoted | [EXP-0329](../experiments/EXP-0329-mover-rate-binding/), all-file-backed-section references and bounded instruction vectors |

### MOVE-TURN-044

**The turn call advances orientation; its byte estimate is recomputed, not consumed as a countdown.** `R0056..L06967` writes desired facing to mover+1 and computes the pre-step shorter arc. When the DWORD at+a0 is zero it clears BYTE+9d; only that inactive arm snaps an arc<=32, writing current=desired and BYTE+a4=1. Otherwise it calls the complete leaf `R0249..L06968`, which reads BYTE current+0, desired+1 and RotationSpeed+a. The leaf snaps if the shorter arc is strictly less than the rate; otherwise it adds or subtracts the rate modulo256 in the direction reaching desired, taking addition for the exact128 tie. It contains no call or route/list access. The caller writes BYTE+a4=ceil(pre-step shorter arc/rate), sets DWORD+a0=1, increments BYTE+9d modulo256, then clears DWORD+a0 if the updated facings match. Nonzero rate is required on the division arm; zero-rate gameplay validity is Unknown. `R0054..L06969` tests facing equality before the rate/position step; its mismatch arm callsR0056 and returns, even when that turn finishes. The ordinary move caller reachesR0054 atL06899; the selected order arm calls that move routine atL01932. This establishes local repeatable progression and a later-call step boundary, not an unconditional next-server-tick promise for every order.

**Confidence.** **High** for the complete local turn/update and next-cell branch; **Medium** for the bounded ordinary-caller interpretation. Full route replanning, callback effects, all order scheduling, malformed/zero-rate lifecycle and post-LOAD first dispatch remain **Unknown**.

**Original status.** ✔ promoted

**Evidence.** [EXP-0324](../experiments/EXP-0324-turn-continuation/), complete instruction listings and labelled derived transition examples

### MOVE-RATE-052

**Mover construction, actor defaults and table binding are separate producers.** Unit initializeR0185 requests 180 bytes atL00963, passes the nonnull allocation toR0206, then stores that constructor's returned pointer in actor+154 atL06970. The mover constructor clears180 bytes and sets BYTE+a=16. The same initializer callsR0160 atL06971; itsL06972 loads actor+154 andL06973 writes BYTE+a=8. Unit tableR0180 passes that allocated byte address toR0281 atL06894 after nine sequential slot advances; Human tableR0657 does so atL06895 after seven. HelperR0281 reads the selected dword, skips a -1 assignment, otherwise stores low8, and always advances the cursor. A missing table value therefore preserves the incoming byte, not an independently chosen16.

**Confidence.** **High** for these complete helpers and selected caller prefixes: both images and 12 table vectors distinguish sentinel, zero, truncation and receiver aliases. Allocation-vector return is synthetic; allocation failure, all construction paths and final spawned rates remain **Unknown**.

**Original status.** ✔ promoted

**Evidence.** [EXP-0329](../experiments/EXP-0329-mover-rate-binding/), instruction, binding and vector measurements

### MOVE-RATE-053

**Human derive replaces the mover byte with the low byte of the current actor speed word.** Derive entryR0280 stores its actor receiver atEBP-14. AtL06974..L06975 it loads ECX=[actor+154], AL=BYTE[actor+8c], then writes [ECX+a]=AL. This follows its Reaction-based speed stores, type19/21 addition, carried-load penalty andR0840 fold of the speed modifier at actor+d8 into WORD+8c. The fold's signed-negative branch clears the modifier, not the already stored negative speed word. A complete derive listing and bounded original-instruction slices distinguish low-byte copy from an independent retained RotationSpeed, saturation or pointer alias. Unit vt+50=R0836 has no such store; Humanoid/Human vt+50=R0280.

**Confidence.** **High** for the stated local sources, widths and selected vtable slots. The eight composed speed-slice vectors do not execute intervening derive code; arbitrary inputs, final spellbook callback effects, all event reachability and first post-LOAD recomputation remain **Unknown**.

**Original status.** ✔ promoted

**Evidence.** [EXP-0329](../experiments/EXP-0329-mover-rate-binding/), complete derive listing and discriminating transfer vectors

### MOVE-RATE-054

**Effect selector18 adjusts the target's mover byte before invoking that same target's derive.** Original dispatch tableL04018 slot18 selectsL06976. Target is argument1 atEBP+8; the arm loads [target+154], adds low8 of the computed effect value to BYTE+a, and stores modulo256. The value is magnitude times signed16(effect+40) when mode+3d meets the original masks1/2/4, otherwise magnitude times DWORD(effect+40), with wrapped32-bit product. AtL06977 ECX is the same target and the call is [target.vtable+50]. For the measured Unit slot this selectsR0836; Humanoid/Human selectR0280, whose later store is MOVE-RATE-053. The direct effect adjustment is therefore an intermediate store, not proof of a surviving Human rate bonus.

**Confidence.** **High** for selector, arithmetic, exact target and outgoing virtual call; five original-instruction vectors per image end immediately before that call. Item application scheduling, duration/removal, intervening callbacks and full post-effect values remain **Unknown**.

**Original status.** ✔ promoted

**Evidence.** [EXP-0329](../experiments/EXP-0329-mover-rate-binding/), original table values and effect-to-call vectors

### MOVE-RATE-055

**The reached byte consumer changes facing and an estimate; its actor comes from an argument, not incoming ECX.** LeafR0249 reads actor fromESP+4 and loads its+154 intoESI before reading BYTE+a atL06978. It updates only current facing BYTE+0. All three raw E8 callers of this leaf decode in selected windows:L06979 when actor+184 is zero,L06980 after a requested-facing comparison, andL06893 in the turn caller. The first path returns directly after the leaf. The turn caller also reads the same allocated byte atL06981/L06982 as quotient/remainder divisor for BYTE+a4. Selected translation-rate bodyR1088 reads actor+8c or the formation override and does not directly read mover+a. Separate rate values7/19 change facing with Position unchanged in the selected no-route-count path.

**Confidence.** **High** for exact receiver and local consumer actions. Thirty-four selected instruction/data windows do not close the whole mover graph: the turn caller has 11 raw direct callers, eight outside the selection; rebased/indirect accesses, complete scheduling and elapsed gameplay time remain **Unknown**.

**Original status.** ✔ promoted

**Evidence.** [EXP-0329](../experiments/EXP-0329-mover-rate-binding/), all-file-backed-section references and bounded instruction vectors


## Restored actor event ordering

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-EVENT-060 | The common actor tick admits the selected turn consumer after effects and explicit actor/order gates. | High | ✔ promoted | [EXP-0330](../experiments/EXP-0330-first-mover-event/), selected complete bodies, original class/order tables and relative-transfer checks |
| MOVE-EVENT-061 | A selected attached-effect route can invoke derive on the very actor whose order consumer follows; the derive target is class-specific. | High | ✔ promoted | [EXP-0330](../experiments/EXP-0330-first-mover-event/), Effect/actor slots, constructor assignments and complete selected tick/apply/derive listings |

### MOVE-EVENT-060

**The common actor tick admits the selected turn consumer after effects and explicit actor/order gates.** Original Unit, Humanoid and Human tables all holdR0037 at+18. ManagerR0427 passes its current actor as ECX atL01868 only when actor+54!=16. That actor's tick first dispatches its attached entries through+38 with the same actor as argument1; only afterward does signed WORD(actor+94)>0 reach the order path. PredicateR0416 returns whether actor+3c is zero, so only a nonzero+3c admitsL00086 ->R0016(actor). With the order-machine prefix admitted, order+9=0 and the status hold not installed, its selected table maps order+8=10 toL06983. Unequal mover+0/+1 passes this same actor toR0056 atL00752; equality clears the pending byte instead. The turn's inactive short-arc arm snaps without reading+a; its other arm callsR0249 and reads the same actor's allocated mover+a for the estimate.

**Confidence.** **High** for the named original slots, receiver aliases, branch table and local control order. The prefix's imported critical-section call, position helpers, earlier effect/dispatcher calls and mutable receiver state remain explicit boundaries. This is conditional reachability, not an assertion that order10 or either turn arm is first after a real LOAD.

**Original status.** ✔ promoted

**Evidence.** [EXP-0330](../experiments/EXP-0330-first-mover-event/), selected complete bodies, original class/order tables and relative-transfer checks

### MOVE-EVENT-061

**A selected attached-effect route can invoke derive on the very actor whose order consumer follows; the derive target is class-specific.** The two measured Effect tablesL02981/L02980 holdR0673 at+38,R0565 at+40 andR0843 at+48. If an attached receiver has one of these tables, mode+3d includes mask0x02 and its incoming unsigned WORD+42 is a multiple of 8, the tick calls+40 before decrementing duration. For identities other than 8,12,17,R0565 forwards the unchanged actor argument and multiplier1 through+48; genericR0843 calls that actor's+50 atL06977. Selector0's measured table arm jumps directly to this tail, demonstrating that a direct magnitude store is not required to reach derive. Original archive constructors install Unit/Humanoid/Human tablesL00001/L00002/L00003; their+50 entries areR0836/R0280/R0280. Thus, if both this generic call and the later order consumer are reached in one actor tick, the same actor's derive call precedes that consumer. The Human/Humanoid derive's reachedL03932 stores low8(actor+8c) into mover+a; the selected Unit derive body has no such store.

**Confidence.** **High** for the conditional selected-table chain, exact actor and class distinction. An empty effect list, an ineligible pulse, a special identity or another virtual receiver need not take that chain. Actual restored effect population, intervening derive/notification callbacks, normal completion and the first global mover access remain **Unknown**; no native event was observed.

**Original status.** ✔ promoted

**Evidence.** [EXP-0330](../experiments/EXP-0330-first-mover-event/), Effect/actor slots, constructor assignments and complete selected tick/apply/derive listings


`EXP-0386` was allocated ids `72`..`73` of `claims/move.md` (2 ids) and spent both,
`MOVE-072`..`MOVE-073`. **No id is returned unused.** The next free `move.md` id is
therefore `MOVE-074`.

## Seed-cell route boundary

Member offsets, addresses and packed cells below are hexadecimal. Counts,
pool sizes and flag values are decimal.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-080 | Both selected original extractors leave an initially empty list empty when endpoint equals seed; one node is allocated and removed, with count 0 to 1 to 0. | High | ● active | [EXP-0422](../experiments/EXP-0422-seed-route/) |
| MOVE-081 | R0053 clears the static list before its seed shortcut; the dynamic entry and both extractors require an explicit input-list premise. | High / Medium | ● active | [EXP-0422](../experiments/EXP-0422-seed-route/) |
| MOVE-082 | In the selected zero-radius R0178 static-search tail, substitute=seed and no substitute both take zero count: resolved=current cell, mover+90=1 and mover+98=1. | High / Medium / Unknown | ● active | [EXP-0422](../experiments/EXP-0422-seed-route/) |
| MOVE-083 | A centred zero-radius R0178 request equal to the current cell returns before search and preserves route lists and prior mover flags. | High / Unknown | ● active | [EXP-0422](../experiments/EXP-0422-seed-route/) |

### MOVE-080

+4/+8/+c of the static embedded list at actor+15c are first/last/count;
the dynamic list starts at actor+178. Traversal follows node+0 toward the
resolved endpoint. Older movement prose calls these first/last ends tail/head.
The offset and direction relations stand; this card states its naming.

Static R0437 calls real NewNode at L06984, stores the endpoint word
at L06985, and links it at L06986..L06987. Its seed test at L06988 and
L06989 reaches L01955, then L06990. That tail removes the first node,
updates both end pointers, decrements count at L06991 and stores it at
L06992. Zero count reaches full pool teardown at L01958..L06993.
Dynamic R0438 has the corresponding operations shifted by 310 hex.
NewNode R0052 increments the original embedded count at L06994/L06995;
the pool helpers R0540 and R1355 execute, with only heap malloc/free cut.

Private replay crosses both extractors, empty/old input lists, zero through
three transitions and two memory placements: 32 rows. Initially empty seed
extraction yields first=last=0, count=0, and no stored cells. The ordinary
controls retain exactly the one, two or three non-seed cells. A pre-existing
one-node list retains that old node after seed extraction; extraction does
not clear its input. Allocations are A5-filled, not silently zeroed nodes.

**Confidence.** High for the conditional instruction/list relation. Complete
byte binding, real count/link operations, independent memory walks and
retained-seed/omitted-decrement/backlink loss controls exclude a sentinel
node, a retained seed and count-only normalization. The input list and heap
services are explicit.

**Unknown.** Native allocation failure, corrupt list inputs, and actor
reachability are unmeasured. No universal route result is claimed without
the input-list premise.

### MOVE-081

R0053's static arm clears actor+160/+164/+168/+16c/+170 at
L06996..L01947, before coordinate equality at L06997..L01950. Equality
returns at L01951 without calling either extractor. The dynamic arm skips
that static teardown. Its requested-seed shortcut preserves an old dynamic
list. Picker A's nonzero seed answer instead reaches the relevant extractor
through L01941 static orL01943 dynamic. A picker miss clears the static
list through L01944 but returns directly on the dynamic arm.

The actual driver/picker/search replay crosses both paths, empty/old lists,
four topologies and two placements: 32 rows. Requested seed, substitute=seed
and no substitute all yield zero nodes from empty input. An ordinary admitted
endpoint 1013 retains 1011,1012,1013 from seed 1010. With an old dynamic cell
1414, those three boundary cases retain 1414; the ordinary route has that
old suffix. Static search clears the old cell in all four cases.

**Confidence.** High for the named local teardown/shortcut/extraction relations.
Medium for reaching the selected topologies under footprint 1, domain 2,
synthetic owner/geometry and declared allocation/notification services. The
code images are identical, one population. Actual helper execution and the
old-list control discriminate an unconditional dynamic-clear model.

**Unknown.** Native caller input-list invariants, notification side effects,
other footprint/domain branches and picker B are unmeasured.

### MOVE-082

R0178 calls actual static search at L06802. It clears mover+90 at
L06947, writes the requested cell to+74 at L06998, and tests count at
L06999..L07000. Zero count loads the current Position cell into+76 at
L06957 and sets+98=1 at L01720. Nonzero count takes the resolved cell
from actor+164's node+8 at L07001..L01721; it does not clear+98.
The following local teardown clears the dynamic list. The comparison at
L06953 then sets+90=1 at L00457 and returns when+76 equals current cell.

Eight full-entry caller replay rows cross four topologies and two placements.
Both substitute=seed for blocked goal 1011 and no substitute for blocked
goal 3030 leave empty static/dynamic lists, requested goal in+74, seed 1010
in+76, and+90/+98 both 1. Ordinary goal 1013 leaves three static cells,
+76=1013,+90=0 and unchanged prior+98. Its next dynamic-refresh call is
the stopping boundary, not a witnessed downstream action.

**Confidence.** High for local branch use given the count and Position inputs.
Medium for topology reach under the declared private services. The
three-node control and wrong-end loss exclude selection from the first node.
Unknown for native actor/order continuation.

**Unknown.** A zero-count admitted endpoint and true search failure fit the
same caller outputs. The flags alone do not identify semantic search success.
Native reachability, notification effects and the subsequent order result
remain open. AI-335's nonempty-substitute clause is partially retracted.

### MOVE-083

R0178 samples current Position cell and the requested cell, then tests
Position fractions for 128/128 at L06897..L07002. With equal cells the
computed distance is 0. Range argument 0 reaches L07003's branch directly
toL07004, before the search call and all selected route/flag writes.

The requested-seed full-entry controls preserve supplied static/dynamic old
lists, mover+74=5555,+76=6666,+90=7 and+98=0. The deliberate late-shortcut
loss instead enters search and produces+90/+98 both 1. This distinguishes
a caller-entry shortcut from extraction of a seed endpoint.

**Confidence.** High for the centred zero-radius local entry branch and its
skipped stores. Unknown for native invocation of that input and later order
behaviour. No nonzero-range or mid-transit arm is generalized.

**Unknown.** Native reachability, actor/order cadence, callback effects and
final actor behaviour remain unobserved. A reachable original breakpoint
trace of the same centred zero-radius entry that reaches search or rewrites
these fields refutes this local prediction.

`EXP-0434` was allocated ids `84`..`86` of `claims/move.md` (3 ids) and spent all three,
`MOVE-084`..`MOVE-086`. Its `MAGIC-229`..`MAGIC-234` ids are returned unused because
`claims/magic.md` is still in the table format. The next free `move.md` id is `MOVE-087`.

## Area layers and the cost byte

Addresses, offsets and cell values below are hexadecimal unless a count or a cost is named. Every
quoted instruction is asserted byte for byte on both editions' `rom.exe`, which are identical.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-084 | A selected transit start reads cell costs before crossing recompute; the former every-actor-before-every-area-effect clause is retracted. | High / Medium / Unknown | ● active (partially retracted) | [EXP-0434](../experiments/EXP-0434-area-cost-order/); [EXP-0528](../experiments/EXP-0528-death-lifecycle/) |
| MOVE-085 | R1087 divides a layered cell's cost byte by four once per read, whatever the layer count, Wall of Earth included; two reads with no recompute between them divide twice, and no call-graph edge forbids that. | High / Medium / Unknown | ● active (amended) | [EXP-0434](../experiments/EXP-0434-area-cost-order/), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |
| MOVE-086 | The cost byte is restored from payload+0 or the CostCracked constant and no cost plane is saved, so a loaded layered cell keeps its ingest value until a recompute; two inline readers divide by it with no zero guard, and decay can zero it. | High / Medium / Unknown | ● active (amended, partially retracted) | [EXP-0434](../experiments/EXP-0434-area-cost-order/) |

### MOVE-084

R0054 (transit start) runs in this order. When the word at movement-record `+0x80` differs from
the target-cell word at `+6`, it calls R0046 at `L07005` (claim clear, skipped when `+0x80`
is 0, `L07006`) and R0257 at `L07007` (claim set), then R1356 at `L07008` (heading
for the target cell, stored at record `+1`). When record byte `+0` equals `+1` (`L07009`) it calls
R1088 at `L06858` and then R0047 (the step) at `L06896`. Otherwise it calls
R0056 at `L07010` and reads no cost.

The claim routines write the dynamic plane, not the cost plane: set bit 0x80 (`L07011`)
and bit 0x40 (`L07012`); clear bit 0x80 (`L07013`, mask 0x7f) and bit 0x40 (`L07014`, mask 0xbf). No
direct-call chain from R0046, R0257 or R1356 reaches R0453, R1087,
R1088, R1075 or R1078 (`callgraph.txt`). R0046 and R0257 each make
two indirect calls on the actor; vtable `+0x1c` and `+0x20` of the three actor vtables are
R0256 and R1344, which return actor bytes `+0x49` and `+0x4a` (`L07015`, `L07016`).

R1088 divides by the mean of two R1087 reads (`L05500` source cell, `L05501`
destination cell). The mean is `(a+b)>>1` in 8 bits and a result of 0 becomes 8 (`L05502`..`L05504`),
so this divide cannot see a zero. The speed term is clamped to 63 (`L07017`) and the per-tick step
is that term times a table value, times the double `0.707` at `L06908` when both table values are
non-zero (`TERR-MOVE-056`). R0047 adds the step
bytes (record `+0xb0`, `+0xb1`) to the position and compares the cell bytes (`L07018`). Equal cells
jump past every recompute (`L07019`); a changed cell runs R0057 (`L07020`, release),
R0058 (`L02037`) and R0050 (`L02042`, occupy); the release and the occupy reach
R0453 (`L07021`, `L07022`, `L07023`). R0054 is called only by R0178
(`L06899`) and R0043 (`L01907`), and R0043 sends any position whose sub-cell bytes
`+4` and `+5` are not both `0x80` to R0039 instead (`L01890`..`L06960`); R0178's
equal test is `MOVE-083`'s. A transit start therefore begins at sub-cell `0x80/0x80`. A step is
the speed term, at most 63, times a direction factor, so it is at most 63 units on an axis (44 on a
diagonal with the `0.707` factor) and cannot change the cell from `0x80`. The crossing recompute follows the cost
read by at least one tick.

R0193 calls R0426 once per tick (`L01866`). That routine calls vtable `+0x18` of
each element of the list at `this+0x2c` (`L07024`), tests byte `+0x136` after each call
(`L07025`), and only after the list is exhausted calls R0641 (`L03066`), which calls
vtable `+0x18` of each area effect (`L03082`). The direct-caller closure of R1088,
R1087 and R0047 has one root, R0037, in `+0x18` of the vtables at `L00001`,
`L00002` and `L00003` (`L03030`, `L03031`, `L03032`). The closure of R1075 and
R1078, the layer add and removal, has one root, R0629, in `+0x18` of the vtable at
`L05352` (`L05390`). Within it the layers are laid when effect byte `+0x48` is 0 (`L05625`,
`L05598 CALL R1086`; `+0x48` is set to 1 at `L05626` and `L05627`) and removed by
R0637 when the word at `+0x4c` reaches 0 (`L05599`, `L03058`).

**Confidence.** High for the call order inside R0054, the dynamic-plane stores of the claim
routines, the getter bodies and the transient-list-before-effect call order, each a quoted instruction. Medium for the absence of
a direct-call chain from the claim routines to R0453, since each makes two indirect calls
that are not followed, and for the closures
and the cell-crossing bound: the instrument is direct `CALL rel32` plus aligned data dwords, so
indirect calls, other `vtable+0x18` call sites, the identity of the `this+0x2c` list's elements with
the actor vtables' objects and the direction tables at `world+0x58eb0` and `world+0x58eb8`, which `TERR-MOVE-056` records as
immediates written by the world constructor, are not re-read here. The sub-cell bound assumes their
entries have magnitude at most 1.

**Unknown.** Observed ticks. An effect added to the area list during the quoted manager+0x2c walk of the same
tick. On which tick of a transit the crossing falls, which depends on the speed.

**Amended.** The every-actor-before-every-area-effect clause is partially retracted. AI-474 (amended) supports global effects before the normal actor walk as a composed inference at Medium, joining two High procedure-local orders; full-frame and paint order remain Unknown. The `this+0x2c` walk quoted here is a separate transient population. Transit-start cost, dynamic-plane stores and crossing/recompute facts and their grades stand. See [retracted.md](retracted.md#exp-0528-normal-actor-order).

### MOVE-085

R1087 returns the plane byte unchanged unless static bit 5 (`L05496`, a bit test of 0x20) is set.
For a cell with a record it zero-fills 13 dwords at `ESP+0xc` (`L07026`), copies the 13 dwords of the
record there (`L07027`), reads the byte at `ESP+0xe` (`L05497`) and, when it is non-zero, runs
a shift right by 2 and stores the result to the cost plane (`L05498`). Scratch `+2` is payload `+2` (the
copy is the record itself). The divide runs once per read and does not use the count's value.

Payload `+2` is written at six sites (`payload2.txt`): zeroed then incremented once per non-null
slot of the six in R1075 (`L07028`, `L07029`, second arm `L07030`, `L07031`) and
R1078 (`L07032`, `L07033`); a seventh store, `L07034`, rewrites the byte read at
`L07035`. The one-byte displacement-2 operands over `L07036..L07037` also read it at `L07038`,
`L07039`, `L07040`, `L07041`, `L07042` and `L07043`.

Wall of Earth is spell 19, layer index 3 at payload `+0x20` (`MAGIC-MAPLAYER-040`, `TERR-CELLREC-146`).
R0453 walks the six slots from `+0x14` and runs the shift left by 2 of the byte at `L05495` once per
non-null one (`L05493`..`L07044`), so the Wall of Earth slot takes the multiply like any other,
and R1087 reads only the count, so it takes the divide the same way. A separate test of that
slot at `L05481` ORs bits into the static and dynamic planes and does not touch the cost byte. The recompute first resets
the byte from payload `+0` (`L05491`), or from the `CostCracked` constant at `world+0x5417b` on the
footprint-clearing arm (`L07045`, `L07046`; `TERR-STRUCT-071`), so a recompute gives that source
`<< 2` per layer, in 8 bits, whatever was read before. The shipped `CostCracked` value is 6, inside
the range of the table below.

`costbyte.tsv` applies both routines to the shipped range 6..16 (`TERR-COST-052`). One layer: read 1
returns the baseline, read 2 returns `c >> 2` (1..4 for 6..16), read 3 returns 0 except for 16 (1).
Two layers: read 1 returns `c << 2` in 8 bits, so 16 gives 0. Three layers give 0 for 8, 12 and 16.

R1088 calls R1087 for the two cells only on its domain-1 arm (`L07047`). The
recompute call sites are 16 direct calls in the map module (`xref-recompute.txt`): the crossing
release and occupy (R0057, R0458), the area module (R1075, R1078), the
building routines (R1357, R1358), the sack routines (R0938, R0447,
R0227) and R1359. R0057 skips the recompute when the actor's slot is empty (`L07048`,
`L07049`); R0458 skips it when the slot is taken (`L02040`, `L02041`). From a transit
start the call graph reaches a recompute of its two cells only through R0047, at the crossing.
No edge orders another actor's transit start between the read and that recompute, and none forbids
it.

**Confidence.** High for the scratch identity, the writers within the instrument, the one divide
per read, the slot-blind divide and multiply, and the table, all quoted instructions and arithmetic.
Medium for the absence of a forbidding edge: its population is the bodies of R0054,
R1088, R0047 and the closures of `MOVE-084`; the guards in R0178 and
R0043 on a destination another actor has claimed were not read. The writer sweep misses word
plus dword stores that overlap the byte and repeated-move record copies.

**Unknown.** Concurrent admission of those steps in play.

**Amended.** EXP-0807. MOVE-354 distinguishes the reservation bit from the crossing refresh. Two admitted steps without refresh compound the shift (Medium).

### MOVE-086

The cost byte is written from payload `+0` by R0453 (`L05491`), from the `CostCracked`
constant at `world+0x5417b` by the same routine's footprint-clearing arm (`L07045` loads the byte at `world+0x5417b`, `L07046` stores it to the cell; `TERR-STRUCT-071`), and by `L05851` in
R1078 (from the byte load at `L07050`), and the sweep of byte operands of the
form `[reg+reg]` over `L07036..L07037` (`byteidx-map-module.txt`) shows further stores at
`L07051`, `L07052`, `L07053`, `L07054`, `L07055`, `L07056`, `L07057`, `L07058`,
`L07059`, `L07060` and `L07061`, left unclassified here. The sweep does not match the write of
the ingest R0469 (`TERR-COST-052`), which uses another operand form. Baselines are read from
the plane when a record is made (`L07062`, `L07063`, `L07064`, `L07065`). A cell whose static
bit 5 is clear has no record and no divide (`L05496`).

No cost plane is saved. The sweep finds no displacement-0 byte operand between `L07066` and `L07062`, a span that holds
R1360, and `SAV-BLOCK-011` and `SAV-CELLREC-017` describe only the two flag planes and the
52-byte records with baseline, count and slots. LOAD in R0414 builds the terrain first
(`L07067 CALL R0118`, ingest), then runs R1360 (`L07068`). After it the direct-call
chains to R0453 are `L07069` R0270 > R0428 > R0262 > R0227
and `L01841` R0067 > R0865 > R0057 (`callgraph-load.txt`): the sack cells
and an actor release. A tick lays layers only for an effect whose `+0x48` is 0 (`MOVE-084`). A saved
layered cell therefore keeps the ingest byte, with a non-zero count, until a recompute; its first
R1087 read returns `c >> 2` and stores it.

Two inline readers divide by the byte with no zero test. R0039 runs after R0047 and
reads the cost of the cell word (`L07070` loads the cost byte, `L07071` divides by it as a signed division; the arm is
selected by `L07072` and `L07073`). R1345, called at `L07074` before the occupy
recompute, does the same (`L07075`, `L07076`). `IDIV` by 0 raises a divide error. The byte is 0
after a recompute for two layers at cost 16 and three layers at 8, 12 and 16, and by decay with a
non-zero count after read 3 of a one-layer cell at cost 6..15 and after read 4 of a two-layer cell
at cost 6..15 (`costbyte.tsv`), so a layer count of one or two reaches the zero divisor if
two or three reads of the cell occur with no recompute (`MOVE-085`).

**Confidence.** High for the two divide sites and their missing guards and for the load sequence.
Medium for the restore sources, the absence of a cost plane in the serializer and the population of
readers and writers: the instrument is the `[reg+reg]` sweep over the map module, classified by
hand, with no original run, no corpus read and whole-image writes outside `L07036..L07037`
unclassified. The `[reg]` displacement-0 store form (about 85 byte stores and read-modify-writes in
`L07036..L07037`, among them `L05492`, `L07046`, `L05499` and `L05852`) was not swept or
classified; only the sites quoted here are named. Other index forms are not seen.

**Unknown.** Whether LOAD restores the area effects with `+0x48` set, so that no layer is laid again; the effect save routine was not read. What the process does on a zero divisor, since no exception handler was read.
Whether a decayed byte, 0 after read 3 or 4, reaches an inline reader; that needs the double read of
`MOVE-085` and a mover starting or crossing in that cell. Whether a
shipped or generated save holds a layered cell. Whether two or three layers meet on a cost-8 or
cost-16 cell in play; `MAGIC-MAPLAYER-040`'s conflict rules do not forbid it.

**Amended.** The zero divide is read in `SESS-238`: no frame read resumes it (program end Medium). The LOAD chain through `R0428` is withdrawn: the body of `R0270` calls no such routine. The chain through `R0865` and `R0057` stands, and a further one runs through the Building build (`L14269`).

## Footprint position and cell transit

Addresses are hexadecimal. Every quoted instruction is asserted byte for byte on both editions' `rom.exe`,
which are identical (162 rows, 0 mismatches). The instrument is capstone disassembly of address ranges plus
direct `CALL rel32` cross-references and a linear byte-store sweep; indirect calls are not followed.

`EXP-0443` was allocated ids `87`..`89` of `claims/move.md` (3 ids) and spent all three, `MOVE-087`..`MOVE-089`.
The next free `move.md` id is `MOVE-090`.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-087 | Mover Position anchors the footprint corner; range and bearing use its size-adjusted centre. | High / Medium / Unknown | ● active (amended) | [EXP-0443](../experiments/EXP-0443-footprint-slot/EXP-0443.md) |
| MOVE-088 | A cell crossing releases the old footprint, claims, rewrites the position and occupies the new one in one R0047 call; an empty release slot or a taken occupy slot skips that cell's recompute, and no deferral exists in those bodies. | High / Medium / Unknown | ● active (amended) | [EXP-0443](../experiments/EXP-0443-footprint-slot/EXP-0443.md) |
| MOVE-089 | Actor removal through R0865 releases the footprint at the stored position, recomputing each held cell, and clears the claim bits only after every release succeeds; release is blind to which actor holds the slot. | High / Medium / Unknown | ● active | [EXP-0443](../experiments/EXP-0443-footprint-slot/EXP-0443.md) |

### MOVE-087

The position record at `actor+0x10` holds byte `+0` cell x, `+1` cell y, word `+2` the packed cell, plus bytes `+4`
and `+5` the sub-cell x and y. `R0165` returns `(cell x << 8) + sub x` and `R0166` the same for y
(`L07077`..`L07078`). Call that 16-bit value P. The footprint side n is actor byte `+0x49`, read through
vtable `+0x1c` (`MOVE-084`).

The stored cell is the origin of the occupied cells. The occupy routine `R0050` reads n once
(`L05505`), then calls `R0458` for every offset pair 0..n-1 added to the cell bytes from
`R0299` and `R0300` (`L07079` and `L07080` add the frame-local offsets). The step
release loop in `R0047` adds the same offsets to the stored cell bytes (`L07081`, `L07082`), and the
claim loops of `R0058` run 0..n-1 from the packed cell (`L07083`..`L07084`). The footprint is
therefore the n by n block whose top-left cell is the stored cell. A centre-cell anchor and a stored footprint
centre are both excluded in these bodies: the step, occupy, release and claim loops read here add offsets 0..n-1 to
the stored cell and none subtracts one.

`R0862` returns the x centre and `R0863` the y centre: P, plus `(n-1) << 7`
(the virtual call through vtable slot `0x1c` at `L07085`, the subtraction of 1 at `L07086`, the shift left by 7 at `L06157`, and the add at `L06158`), in 16 bits.
Three consumers read it:

- `R0247`, the range test, takes the absolute difference of the two x centres and of the two y centres
  (`R0376` is `NEG` on a negative argument), keeps the larger, subtracts `((n1+n2) << 7) - 0x100`
  (`L04080`, `L04081`), and returns 1 when the result is at most `0x180`, else `(v + 0x40) >> 8`
  (`L04082`, `L07087`, `L04083`).
- `R0036`, the edge gap, builds each centre as `(2*cell + n + 0x1ff) << 7` plus the sub-cell, masked to
  16 bits (`L07088`, `L07089`, `L07090`, `L07091`). Since `0x1ff*128 = 0x10000 - 128`, that value is
  P + (n-1)*128 modulo 65536, the same centre. It subtracts the axes, takes the absolute value, subtracts
  `(n1+n2) << 7` (`L07092`), clamps at 0, keeps the larger axis, and returns `(v >> 8) + 1` (`L02064`,
  `L02065`).
- `R0051`, the bearing, subtracts the centres from the same two routines (`L06155`..`L06156`).

The direct-call readers of these routines are `R0247` at `L07093`, `L02044`, `L07094`;
`R0036` in `R0021`, `R0022`, `R0306`, `R0126`, `R0109`, `R0041`
and `R0043`; and `R0051` in 11 owners (`xref-position.txt`).

A step adds the signed step bytes to P itself (the adds at `L07095` and `L07096`) and stores the
resulting cell bytes, sub-cell bytes and packed word back (`L07097`..`L07098` when the cell is unchanged,
`L02038`..`L02039` at a crossing). The same offset moves the corner and the centre whatever n is. At arrival
both sub-cell bytes return to `0x80` (`L07099`..`L07100`), as they do in the constructor and in the placement
and portal writers (`L00968`, `L00973`, `L00974`). A resting mover therefore has centre
cell*256 + 0x80 + (n-1)*128: for n = 2 that is the grid line shared by its two cell columns, and for n = 3 the
middle of its middle cell, which is the geometric centre of the block in both cases.

Fourteen routines store the four position bytes within 24 instructions of one another (`posstores.txt`):
`L07101`, `R0287`, `R0288`, `R0289`, `L07102`, `R0255`, `L06144`, `R0290`, `R1010`,
`L05872`, `R0469`, `R0047`, `R0039` and `R1055`.

**Confidence.** High for the centre formulas, the footprint origin and the step arithmetic, each an asserted
instruction sequence read whole, and for excluding a centre-cell anchor and a stored centre in the step, occupy, release and claim loops read. Medium for the
writer list and the reader lists: the instrument is a linear sweep with a 24-instruction window and direct
calls only, and it misses stores split over longer windows, changed base registers, `REP MOVS` copies of the
record, computed indices and indirect callers.

**Unknown.** Which authored actors have n above 1; no census of authored actors was run. Observed positions of a size
above 1 in play. The full bodies of the 13 writers other than `R0047`, which were located and only their quoted stores asserted.

**Amended.** MAGIC-TELEPORT-356 reads R1055 whole and distinguishes its mask veto, old-cell release, centred Position stores and nontransactional entry failure. The other located writer bodies remain outside that new reading.

**Amended.** `MAGIC-451` lists the shipped Units rows with n above 1 (Medium for the rows with no value).

### MOVE-088

`R0047` (the step) runs, when the cell bytes differ after the step is added (`L07018`, a byte compare):

1. a release loop over the n by n footprint at the old position, one `R0057` call per cell
   (`L07020`), which stops at the first call that returns 0 (`L07103`, a zero test, then the equal branch to `L07104`);
2. `R0058` with the old packed cell (`L02037`), which stores the claim cell at `mover+0xa6`
   (`L07105`) and ORs the dynamic bits over the n by n footprint (`MOVE-084`);
3. the new cell bytes, sub-cell bytes and packed word (`L02038`..`L02039`);
4. `R0050`, the occupy (`L02042`). Its return value is not tested before the arrival recentre at
   `L02043`..`L07100`.

All four are in one call of the step, and the loop never yields. The two release outcomes decide the recompute
of one cell. `R0057` selects the slot from the actor's movement domain (the virtual call through vtable slot `0x20` at `L07106`):
domain 1 or 2 uses record `+0x04`, domain 3 uses `+0x08`. A missing cell record returns 0 at `L07107`, before any
slot test. A domain of 0 or above 3 takes neither arm (`L07108`, `L07109`): it skips the slot test and runs the
recompute at `L07021` unconditionally. A slot that is empty returns 0 at `L07110` or `L07111`, before the
clear and before the recompute. A slot that holds any
non-zero value is cleared (`L07112`, `L07113`) and `R0453` runs at `L07021`; the routine then returns
1. The slot test is a non-zero test and does not compare the held pointer with the actor, so the release clears
a slot another actor holds.

The occupy `R0050` calls `R0458` for each cell in row-major order and continues only on a
return of 1 (`L07114`, a zero test, then the unequal branch to `L07115` at `L07116`); the first return of 0 ends it with 0 and the
later cells are not entered (`MOVE-087` gives the order). In the domain 1 and 2 arm of `R0458`, a cell record whose byte `+0x2c` is non-zero and not `0x1a`
(`L07117`, `L07118`) first builds a temporary caster through `R1137` or `R1138`
(`L06049`, `L06050`; `MAGIC-235`); the builder appends a new object to the list at `this+0x2c` (`L06032`).
That happens before the slot test, whether or not the slot is taken. The domain 3 arm (`L07119`..`L07120`)
contains no such call. A slot that is already taken (`L02040` compares the slot at `+4` with zero, `L02041` the slot at `+8`) calls
`R0459` and returns 0 with no slot store and no recompute. `R0459` and `R1361` are each one return popping 4 argument bytes (`R1361`, `R0459`). An empty slot is
written with the actor (`L07121`, `L07122`) and `R0453` runs at `L07022` or `L07023`.

A deferred recompute needs a stored mark or a queue entry that a later routine reads. The release, the occupy,
the per-cell routine, the stubs and the step contain no store of that kind. Their stores are the slot, the
write-back of the record copy through `R1362`, the position, the claim cell, the cached bytes at
`mover+0x86`..`+0x89` (`L07123`..`L07124`) and, in the per-cell occupy, the trigger caster's construction and
list append. None is read here as a recompute mark; the consumers of that list were not read. The recompute therefore runs in the tick of the crossing, in the same call, for every
cell whose release found a held slot and every cell whose occupy found an empty one. A cell whose release found
an empty slot, or whose occupy found a taken one, gets no recompute from that call, and the first such
release or occupy skips the cells after it in that footprint. The mover's `+0x76` word and `R0469`, which
has its own release, claim and occupy call sites (`L07125`, `L07126`, `L07127`), were not read.

**Confidence.** High for the order inside the step, the two slot branches of the release and of the per-cell
occupy, the no-op stubs, the loop exits and the untested occupy return, each an asserted instruction. Medium
for the absence of deferral: the population is the bodies named above and the two stubs; stores outside
them, the consumers of the trigger caster list, indirect callers, and any routine that reads the bytes at `mover+0x86`..`+0x89` were not enumerated.

**Unknown.** An observed tick. Which tick of a transit holds the crossing, which depends on speed
(`MOVE-084`). Whether `R0469` follows the same order.

**Amended.** The unread `R0469` clause is closed by `MOVE-093`: Ghidra's `R0469` is an unrelated cost helper, and the second release, claim and occupy call sites (`L07125`, `L07126`, `L07127`) belong to an unreferenced run at `L07128`..`L07129` that follows the same order. `MOVE-094` gives the crossing tick for the Unknown above. The rest of the claim stands.

### MOVE-089

`R0865` is the removal of an actor from the cell records. It reads n through vtable `+0x1c`
(`L07130`) and runs the same row-major release loop as the step, at the stored position, one
`R0057` call per cell (`L07131`). A return of 0 ends the routine with 0 (`L07132`, the equal branch to `L07133`), so
the claim state below is skipped. After every release has returned 1 it reads the word at `mover+0xa6`
(`L07134`). A zero word, or a word equal to the packed cell at position `+2` (`L07135`), ends the routine
with 1. Any other word is passed to `R0046` (`L07136`), which clears the dynamic bit (`0x80` for
domain 3, `0x40` for domain 1 or 2) over the n by n cells at that claim cell except those inside the current
footprint (`L07013`, `L07014`, `MOVE-084`); `+0xa6`, `+0x80` and `+0x76` are then zeroed
(`L07137`, `L07138`, `L07139`).

The four direct callers are `L07140` in `R0067`, `L07141` in `R0121`, `L07142` in the
teardown `R0208`, and `L07143` in `R1132`. The teardown then calls `R0866` at `L07144`,
which sets both sub-cell bytes to `0x80`. When every footprint cell's release finds a held slot, each is cleared with its recompute, so a removed mover
leaves no occupancy in those cells and no cost contribution: the alternative that the mover's contribution stays
in the plane after removal is rejected for that all-cells-held case, and a mover removed after a completed
crossing is fully released by this call. A release that finds an empty slot ends the routine early and leaves the
later cells' slots and the claim bits `0x40` or `0x80` as they were. A crossing is not a state that can be cut short between ticks, since release, position rewrite and
occupy are one call (`MOVE-088`).

A footprint that was refused part-way keeps its row-major prefix (`SAV-CELLFAIL-583`). The release at removal
walks the whole footprint at the new corner. Where a refused cell is held by another actor, the non-zero slot
is cleared and recomputed, since the release tests no identity; the walk then reaches a never-entered cell,
finds it empty, and returns 0, leaving the claim state in place. That consequence is read from the bytes and
not run.

**Confidence.** High for the loop, the exit on an empty slot, the claim clear and its conditions and the
teardown recentre, each an asserted instruction. Medium for the consequences on a refused footprint, which
combine these bytes with `SAV-CELLFAIL-583` and `MOVE-088` without a run, and for the four callers, a direct
`CALL rel32` list that misses indirect callers.

**Unknown.** Whether any caller tests the return of 0. Whether each caller removes the actor in the tick in which
it leaves the world. Whether two actors reach one cell in play and one of
them is then removed. Native behaviour of the claim bits after the early return.

## Walk step at order recovery

Evidence is a static read of `rom.exe` (one image on both lawful installs) in Ghidra 12.1.2 headless; no process
was run. `EXP-0451` was allocated ids `90`..`92` of `claims/move.md` and spent `MOVE-090`.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-090 | A fresh walk call of R0178 writes a sub-cell step in that call only when the facing byte already equals the direction to the first path node; otherwise it turns and the step comes at the next call. | High / Medium / Unknown | ● active | [EXP-0451](../experiments/EXP-0451-attack-cycle/EXP-0451.md) |

### MOVE-090

- Entry: executor row 1 at `L07145` calls `R0178(actor, ord+0x0a, 0)` at `L01932`. `R0040` is the centred test (both sub-offsets 0x80); a mover that is not centred stores progress 3.
- A fresh walk forces a full search; the dynamic list is empty, so the near search `R0055` runs and then the stepper `R0054`.
- The stepper computes the facing to the head node with `R1356` into `mover+1`. When `mover+0` equals `mover+1` it calls `R1088` (step vector `mover+0xb0` and `mover+0xb1`, count `mover+0xaa`) and `R0047`, which writes the sub-cell position at `+4` and `+5` in that call. Otherwise `R0056` turns only; it snaps the facing at once when the difference is under 0x21, and the step is written by the next call. An empty dynamic list calls `R0249`, a turn only.

**Confidence.** High for the control flow, each branch read from `rom-walk.txt`. Medium for the composed outcome at the recovery tick, since the facing at that tick is a run-time value.

**Unknown.** The facing byte's usual value when a recovered actor was last stopped; whether the turn path has a second step in the same call under any condition not shown in the listed routines.

**Evidence.** [EXP-0451](../experiments/EXP-0451-attack-cycle/EXP-0451.md), `evidence/listings/rom-walk.txt`, `evidence/listings/rom-row-callees.txt`

## Second step routine, transit ticks and teardown claim state

Evidence is a static read of `rom.exe` (one image on both lawful installs) with a capstone sweep; no process was run. `EXP-0452` was allocated ids `93`..`96` of `claims/move.md` and spent all four.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-093 | The step routine at L07128..L07129, with no direct reference found, releases the old footprint, sets the claim at the old cell, rewrites the position, then occupies, with no arrival compare and no test of the occupy return. | High / Medium / Unknown | ● active (amended) | [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md) |
| MOVE-094 | In the live step a transit from the centre crosses on tick ceil(128/s) on a positive axis and floor(128/s)+1 on a negative one, start tick 1; the step calls release and occupy on that tick only, whatever the slots hold. | High / Medium | ● active | [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md) |
| MOVE-095 | A removal whose release ends early on an empty slot returns before the claim clear: the transit's claim bits and the later cells' slots stay as they were; no store of the claim bits follows in the teardown body or R0866. | Medium / Unknown | ● active (amended) | [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md) |
| MOVE-096 | A unit with health at or below 0 is not stepped; its slot, claim bits and +0xa6 stay frozen through the death countdown, and the teardown releases at the stored cell and clears the claim when +0xa6 is not the current packed cell. | High / Medium / Unknown | ● active (amended) | [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |

### MOVE-093

`MOVE-088` left `R0469` unread. Ghidra's `R0469` ends at `L07146` and is an unrelated cost helper; the second step routine is the code after it, `L07128`..`L07129`, which has no function entry. Its order, from `evidence/listings/rom-step.txt`:

1. the move computation, reading record `+0x72` (`L07147`, `L07148`); a crossing is a flip of bit 0x80 of the moving axis's sub-cell byte together with a cell change (`L07149`..`L07150`);
2. on a crossing, a release loop over the n by n footprint, one `R0057` call per cell (`L07125`, row-major), stopping at the first return of 0 (`L07151`, `L07152`);
3. `R0058` with the old packed cell (`L07126`);
4. the position rewrite: cell bytes, sub-cell bytes, packed word (`L07153`..`L07154`);
5. `R0050`, the occupy (`L07127`), then a return popping 4 argument bytes. The return is not tested.

The stride `+0x72` is recomputed at the crossing (`L07155`..`L07156`). A branch with no crossing writes the position only (`L07157`); a same-cell half-flip from an off-centre start sets both sub-cell bytes to 0x80 (`L07158`..`L07159`). The routine has no `+0xaa` arrival compare.

The order matches the live step of `MOVE-088` (release `L07020`, claim `L02037`, position, occupy `L02042`). References: `evidence/listings/orphanrefs.txt` finds no `E8`, `E9` or `0F 8x` rel32 into the range from outside it and one dword in the whole file with a value in the range (file offset `0x174d83`, inside a `CALL` operand). `xref.txt` and the displacement scan `scan.txt` (value 0x72) find no other reader of record `+0x72` in `L06029..L07160`; stores to it are at `L07161`, `L07156`, `L07162`, `L07163`, `L07164`.

**Confidence.** High for the order and the untested occupy return, each an asserted instruction (`asserts-en.txt`, `asserts-ru.txt`). Medium for "unreferenced": the population is direct relative transfers and literal dwords over the file; a computed jump into the range was not excluded.

**Unknown.** Whether the range is ever executed. Whether a pre-release build called it.

**Evidence.** [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md), `evidence/listings/rom-step.txt`, `evidence/listings/orphanrefs.txt`, `evidence/listings/xref.txt`

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the asserted instructions.

### MOVE-094

The live step `R0047` runs once per tick: `R0054` on the start tick (`+0xac` reset to 0, then the step) and `R0178` then `R0039` on later ticks while the sub-cell bytes are not both 0x80 (`L02035`, `L02036`). It calls release, claim and occupy only on the call whose cell bytes differ after the step is added (`L07018`); otherwise it writes the position and jumps to `L02043`.

Starting from sub 0x80 with signed axis step s (`R1088`, clamp 1..63, `TERR-MOVE-056` gives the shipped range 4..32), the crossing tick counted with the start tick as 1 is ceil(128/s) for a positive axis and floor(128/s)+1 for a negative one; the transit length is N = ceil(256/s), where the `+0xaa` compare recentres to 0x80 (`evidence/listings/crossing.txt`, v = 1..63). At v = 16: N = 16, positive tick 8, negative tick 9. Anti-diagonal directions 1 and 5 add 0xffff to the fine X when both sub-cell bytes are 0 (`L07165`..`L07166`); diagonal steps are `R1088`'s truncated v*0.707, so the table is exact for the four axis directions only.

The slot outcomes are those of `MOVE-088`: an empty release slot returns 0 and skips that cell's recompute; a taken occupy slot returns 0 with no slot store and no recompute. Neither defers: the step calls them on no other tick (`MOVE-088`). The scope is the step `R0047`, not every caller of the occupy or the claim clear.

**Confidence.** High for the tick rule given the start state and the step bytes: the compare and the add are asserted instructions and the table is arithmetic over them. Medium for the diagonal and tie-break paths, read but not tabulated.

**Unknown.** The arrival path of `R0039`, which the walk calls on later ticks: it calls the claim clear `R0046` at `L07167` and `L07168` and the occupy `R0050` at `L07169` (the occupy when the cell byte is `0x1a`, `L00160`, `L00973`). These sites are in `rom-transit.txt` and `xref.txt`, were read but not traced, and are not reached through a crossing.

**Evidence.** [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md), `evidence/listings/rom-step.txt`, `evidence/listings/rom-transit.txt`, `evidence/listings/crossing.txt`

### MOVE-095

`R0865` (the removal) runs the release loop over the footprint and returns 0 at the first release that returns 0 (`L07132`, the equal branch to `L07133`), before the claim clear. The clear (`R0046`, `L07136`) is reached only after the whole loop and only when `+0xa6` is non-zero and not the current packed cell. `R0866`, which follows the removal in the teardown, sets both sub-cell bytes to 0x80 and writes no plane byte.

The plane byte at `world+0x20000 + packed cell` carries the claim bits 0x40 and 0x80 (`MOVE-084`). It is rewritten whole by `R0453` (callers `L07022`, `L07170`, `L07023`, `L07171`, `L07021`, `L07172`, `L07173`, `L07174`, `L07175`, `L07176`) or cleared by `R0046` and `R1332`. None of these is called in the teardown body or in `R0866` after the early return. The claim bits at the `+0xa6` footprint therefore read as set. Slots of the cells after the empty one keep what they held: zero, or a pointer to another unit, or a stale pointer to the removed unit.

Plane readers found by displacement sweeps (`scan.txt`, values 0x20000 and 0x200): `R0144`, `R1327`, `R1328`, `R1329`, `R1330`, `R0142`, `R0178` (`L07177`), `R0048`, `R0055`, `R1287`, `R1080`, `R1081`, `R1055`, `R0409`, `R0410`.

**Confidence.** Medium: the stores and the early return are asserted; the claim bits reading composes them without a run, and no reader of the stale bits was traced to an effect.

**Unknown.** Four teardown callees after `L07142` were not read: the two virtual calls through `[edx+0x40]` (`L07178`, `L07179`), `R0929` (called twice) and `R0476`. What each plane reader does with a stale claim bit. Slot-pointer dereferencers were not enumerated. Observed play.

**Amended.** By `MOVE-309`: the four teardown callees between `L07144` and `L04740` are read at depth 1; they are passed the shield or weapon item and the container `[actor+0x7c]`, Shield removal receives the actor, and none is passed the cell, a cell-record slot or the claim directly; an empty hand slot skips its pair. The callees from `L04627` on are not read. The other Unknowns stand.

**Evidence.** [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md), `evidence/listings/rom-removal.txt`, `evidence/listings/rom-claim.txt`, `evidence/listings/rom-slots.txt`, `evidence/listings/scan.txt`

### MOVE-096

The actor tick `R0037` does nothing when action `+0x54` is 0x10. When health `+0x94` is at or below 0 it takes the dying branch, which does not call the executor `R0016` (its direct rel32 plus dword references are `L00086`, in the health above 0 branch, and `L00087` in `R0401`; `xref.txt`), so no walk and no step runs. The first dying tick sets `+0x13c` to 1, calls `R0014`, halves `+0xbe` and sets `+0x6c`; later ticks count `+0x6c` down. At zero, if `+0x4a` is above 1 health is set to 0xfc18; when health is at or below -10 the actor sets `+0x54` to 0x10 and calls the teardown `R0208`.

Through the countdown the occupancy slot, the claim bits, `+0xa6`, `+0x80` and `+0xac` are unchanged. The teardown calls `R0865` (`L07142`, return not tested): it releases at the stored position (the new cell if the transit had crossed), then clears the claim at `+0xa6` (the target cell before the crossing, the old cell after it) unless it equals the current packed cell (`L07135`, a compare with the packed cell at `+2`; for a footprint wider than 1 a `+0xa6` cell inside the footprint but not the packed cell is cleared), zeroes `+0xa6`, `+0x80` and `+0x76`, and `R0866` recentres. When the release ends early, `MOVE-095` applies. Other callers of `R0865` (`L07140`, `L07141`, `L07143`) were not covered.

**Confidence.** High for the dying branch's exclusion of the executor and the teardown order, asserted instructions. Medium for the stored position at death: it composes the step's store order with the freeze and no run was observed.

**Unknown.** Other writers of `+0x54`. Observed play. Whether a unit dies in the tick it crosses.

**Evidence.** [EXP-0452](../experiments/EXP-0452-area-cost/EXP-0452.md), `evidence/listings/rom-death.txt`, `evidence/listings/rom-removal.txt`

**Amended.** EXP-0815. Which cells stay closed, what opens them and what a SAVE carries: `MOVE-641`. The cell crossing itself stores the old cell at `+0xa6` (`L02037`), so a unit felled after the border holds the old cell, before it the next one.

## Contact-ring picker geometry and dynamic labels

Evidence is a static read of `rom.exe` (one image on both lawful installs) and CPU emulation (unicorn) of the image's own bytes for `R0436`, `R0435` and their leaves `R0862`, `R0863` and `R0279`, over fake actors whose footprint side and movement class come from stubbed vtable slots `+0x1c` and `+0x20`; no process of the game was run. `EXP-0494` was allocated ids `97`..`104` of `claims/move.md` and spent `97`..`100`. Fine coordinates are `cell * 256 + sub-cell + (side - 1) * 128` per axis, the footprint centre as `R0862` and `R0863` return it; `dx`, `dy` are mover minus target.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-097 | `R0436` returns the bearing of the mover's fine centre from the target's as a 16-way code, 0 just east of north, clockwise, with sector edges at the axes, the diagonals and the 2:1 slopes. | High | ● active | [EXP-0494](../experiments/EXP-0494-pursuit-search-cadence/EXP-0494.md) |
| MOVE-098 | Picker B enters each ring on the edge facing the mover's bearing quadrant where the centre-to-centre line meets that edge's row or column; for a mover footprint of 2 to 4 near NNE or WSW the entry falls outside the ring. | High / Medium | ● active (amended) | [EXP-0494](../experiments/EXP-0494-pursuit-search-cadence/EXP-0494.md) |
| MOVE-099 | Picker B keeps the first strictly lowest label over its executed probes, walker 1 before walker 2 per step; the first ring iteration whose probes find a label ends the scan. An off-ring entry can skip ring cells and return an outer cell. | High | ● active | [EXP-0494](../experiments/EXP-0494-pursuit-search-cadence/EXP-0494.md) |
| MOVE-100 | In the dynamic search a non-seed cell whose occupancy bits meet the mover mask is not labelled by relaxation, so picker B skips it; the start cell keeps its seed label 0 and can be picked. Own bits are cleared for the wave, then reset. | High / Medium | ● active | [EXP-0494](../experiments/EXP-0494-pursuit-search-cadence/EXP-0494.md) |

### MOVE-097

- With `a = |dx|` and `b = |dy|`: for `dx > 0, dy <= 0` the code is 0 when `b > 2a`, 1 when `a <= b <= 2a`, 2 when `b < a <= 2b`, 3 when `a > 2b`. For `dx > 0, dy > 0`: 4 when `a > 2b`, 5 when `b < a <= 2b`, 6 when `a <= b <= 2a`, 7 when `b > 2a`. For `dx <= 0, dy > 0`: 8 when `b > 2a`, 9 when `a <= b <= 2a`, 10 when `b < a <= 2b`, 11 when `a > 2b`. For `dx <= 0, dy <= 0`: 12 when `a > 2b`, 13 when `b < a <= 2b`, 14 when `a <= b <= 2a`, 15 when `b > 2a`.
- The routine is integer only (`R0436`..`L13318`): two calls to each centre leaf, absolute values, and compares of one magnitude with the other and with its double.
- Emulation of the routine bytes against this rule: 107201 cases (every `|dx|, |dy| <= 40`; the lines `|dx| = 2|dy|` and `|dx| = |dy|` with offsets -2..2 up to 8000; 60000 random up to 20000), 0 mismatches. The byte range hash is in `q4-r0436-verify.txt`.

**Confidence.** High: closed form and emulation agree on every case, including each sector edge.

### MOVE-098

- Picker B folds the code to an edge `q = ((code + 2) >> 2 & 3) + 4` (`L06824`..`L06825`): codes 14, 15, 0, 1 give the north edge (row `ty - nM - r + 1` on ring r), 2..5 the east edge (column `tx + nT + r - 1`), 6..9 the south edge, 10..13 the west edge (`MOVE-ALT-020` gives the box).
- North and south: `slope = (Xt - Xm) / (Yt - Ym)` in single precision, `c = trunc(Xt - Yt * slope)`, entry x `= trunc((row * 256 + 0x80) * slope + c) >> 8`. East and west: `slope = (Yt - Ym) / (Xt - Xm)` with a zero `Xt - Xm` replaced by 1, `c = trunc(Yt - Xt * slope)`, entry y `= trunc((column * 256 + 0x80) * slope + c) >> 8`. `trunc` is `R0279` (toward zero); `>> 8` is an arithmetic shift.
- Emulation at FPU control word 0x27f: the first probe cell equals this rule in all 29992 grid runs (mover offsets -12..12 per axis, every `(nM, nT)` in 1..4, three target sub-cell choices; `q4-entry-grid.tsv` lists the 9992 centred-target runs) and in 20000 random runs (`q4-fpu-precision.txt`; also at 0x37f). At 0x07f (24-bit mantissa) 7 of the 20000 random runs enter one cell away (`q4-fpu-precision.txt`).
- Off the ring: with `nM = 1` every entry of the centred-target grid (2498 runs, offsets -12..12) lies on the ring. With `nM` of 2 to 4, codes 0 and 1 can place the north entry up to `nM - 1` columns east of the east edge, and codes 10 and 11 the west entry up to `nM - 1` rows south of the south edge (`q4-entry-grid.tsv`). Then one walker never meets its corner and runs straight outward. For `nM = 2, nT = 1` and a mover at offset (9, -12), ring 1 probes 7 cells east of the box on its north row and leaves 6 of its 12 ring cells unprobed (`q4-offbox.txt`); for `(4, 4)` 18 cells off the ring and 17 ring cells unprobed.

**Confidence.** High for the edge selection, the entry rule at 0x27f and 0x37f and the off-ring cases, all from emulation of the bytes. Medium for the entry in play: the FPU precision the original runs at was not observed, and at 24-bit precision boundary cases move.

**Unknown.** The FPU control word in a running session. Which units have a footprint of 2 or more and pursue.

**Amended.** `MOVE-230`: the Unknown on the control word is bounded by the image census; the word stays Unknown.

### MOVE-099

- Each step probes walker 1's cell (`L06835`) and then walker 2's (`L06836`); each replaces the kept cell only when its label is strictly lower (`L13319`, `L13320`, `jge`). Walker 1 starts in the edge's direction (`world+0x54186` table index q: north edge eastward, east edge southward) and turns at each box corner with an increasing index; walker 2 runs the opposite way. The table bytes are stored by the world constructor (`L13321`..`L13322`, `ebx` zeroed at `L13323`).
- A ring iteration runs `half its cell count + 1` steps (both walkers probe the meeting cell), capped at 0x64 (`L13324`). The ring loop continues only while the kept label is 0xffff (`L06823`), up to 8 rings; no label returns 0. The minimum and the stop are over the executed probes, not the ring's cells. Walker 1 runs clockwise on screen only when the entry lies on the perimeter. With an off-ring entry (`MOVE-098`, the `MOVE-ALT-020` narrowing) one walker leaves the ring: for target (100,100) side 1 and a side-2 mover at (109,88), a lone label at (108,98) outside ring 1 is returned in the first ring iteration, and a lone label at ring-1 cell (101,100) is never probed and the routine returns 0 after 336 probes.
- Emulation (`q4-tie.txt`, target side 1, mover side 1 north or east): equal labels on the whole ring return the entry cell; equal labels at the two cells one step from the entry return walker 1's; a later cell with a lower label beats an earlier higher one; a ring-1 label 9 beats a ring-2 label 1; with no label the routine probes 304 cells and returns 0.

**Confidence.** High for the strict comparison, walker-1 priority and the stop over executed probes: the compares are cited instructions and every case was run on the bytes.

### MOVE-100

- The flag-0 search calls `R1332(world, actor, cell)` at `L06784` before the wave and `R0058` at `L01945` after it, before the picker tail. Both read the movement class through vtable `+0x20`: class 1 or 2 clears or sets bit 0x40, class 3 bit 0x80, class 0 neither, over the side-by-side footprint (`L13325`..`L13326`, `L13327`, `L13328`).
- The four dynamic relaxers `R1327`, `R1328`, `R1329`, `R1330` test the occupancy byte `world+0x20000` against the mask before any label store (`L13329`, `L13330`, `L13331` and its seven siblings, `L13332` and its seven siblings) and skip the cell when a bit meets it. The label plane is reset to 0xffff (`L01912`) in every search that passes the start-equals-goal return (`L01950`); that return leaves earlier labels in place. The start cell is seeded with label 0 (`L01965`) before the occupancy clear at `L06784`.
- Picker B reads only the label plane (`L06835`, `L06836`), so an occupied or claimed cell other than the seed is not returned. The mover's own bits are restored at `L01945` before the picker, but the seed keeps label 0: for target (100,100) and a side-1 class-1 mover at (101,100), the flag-0 search reaches picker B with the start cell occupied (0x40) and labelled 0, picker B returns the start cell, and the dynamic count is 0. The goal cell of a near search at an occupied victim cell is unlabelled, and the search goes to picker B (`AI-373`).
- Writers of bits 0x40 and 0x80: `R0058` and `R0257` set them by class, `R1332` and `R0046` clear them, and `R0453` rebuilds a cell's byte from its cell record and sets 0x40 or 0x80 when the record's `+0x04` or `+0x08` is nonzero (`L10529`, `L10530`). `MOVE-PLANE-005` names the same five and the claim protocol is the reservation `MOVE-PLANE-005` cites.

**Confidence.** High for the seed, the clear-wave-set order, the bit selection and the relaxer tests, cited instructions; the start-cell pick was run on the bytes. Medium for the mask meaning (bit 0x40 ground, 0x80 air) taken from `MOVE-PLANE-005`.

**Unknown.** What `R0453`'s record fields `+0x04` and `+0x08` hold in play.

## Turn schedule by unit kind

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-105 | A fresh turn of at most two sixteenths sets the facing byte in the calling sub-tick; a larger turn advances it by the mover rate byte per actor sub-tick and ends after ceil(arc/rate) sub-ticks. | High / Medium | ✔ promoted | [EXP-0498](../experiments/EXP-0498-hero-turn-rate/EXP-0498.md) |
| MOVE-106 | The turn rate is mover byte +0x0a; each Human derive copies the low byte of the speed word into it, and Units-table RotationSpeed is 8..23; whether a Human holds the derived value at every turn is Medium, its first turn Unknown. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0498](../experiments/EXP-0498-hero-turn-rate/EXP-0498.md) |
| MOVE-107 | A turning unit does not step; the non-self unit and point act gates need the current facing on the heading; a self-target cast skips them; a new target continues from the current byte; a stop reset leaves the active flag. | High / Medium | ✔ promoted (amended) | [EXP-0498](../experiments/EXP-0498-hero-turn-rate/EXP-0498.md), [EXP-0824](../experiments/EXP-0824-rom1-runs-12/) |

### MOVE-105

- The facing byte `mover+0` holds 256 steps per circle; one sixteenth is 16. `R0056` writes the desired byte `mover+1`. When the active dword `mover+0xa0` is 0 and the shortest arc is at most 32 (`L00749`, `L00750`), it writes current := desired and `mover+0xa4` = 1 in that call. Otherwise it calls the leaf `R0249`, which snaps when the arc is below the rate byte `mover+0x0a` and else moves the byte by the rate along the shorter arc, addition on the 128 tie (`MOVE-TURN-044`). The call then writes `mover+0xa4` = ceil(arc/rate) from the arc before the step and clears `mover+0xa0` when the facings match.
- Counted from the first call, a fresh turn reaches the desired byte on call ceil(arc/rate), or on call 1 for an arc up to 32. Ported arithmetic over rates 1..40 (`evidence/turnsim.txt`) gives:

  | rate | 1/16 | 4/16 | 8/16 |
  |---|---|---|---|
  | 8 | 1 | 8 | 16 |
  | 12 | 1 | 6 | 11 |
  | 16 | 1 | 4 | 8 |
  | 19, 20, 21 | 1 | 4 | 7 |
  | 23 | 1 | 3 | 6 |

  A 2/16 arc also ends on call 1 at every rate.
- One call per actor sub-tick: the actor tick `R0037` runs once per sub-tick (`HERO-DYETICK-067`) and calls the executor `R0016` at `L00086` when `actor+0x3c` is nonzero (`R0416`). The executor's turning paths call `R0056` at most once per invocation: the walk stepper's mismatch arm (`MOVE-090`), the approach `R0043` through `R0042`, pending order 0xa (`L06983`), the face helper `L13333`, the idle turn `R0205` and the face-and-mark routines at `L13334` and `R0250` (the latter from pending arm 6 at `L13335`). A sub-tick is 1/16 of a full tick: 62 ms at the default speed index (`MOVE-CLOCK-032`). At rate 16 a half turn takes 8 sub-ticks, about 0.5 s; a quarter turn 4 sub-ticks.

**Confidence.** High for the routine arithmetic, read end to end, and the ported table. Medium that every order path issues exactly one call in each sub-tick of a turn: the eleven direct call sites are named (`evidence/callers.txt`), but the scheduling of every executor arm across sub-ticks was read per arm, not enumerated.

**Unknown.** Sub-ticks in which `actor+0x3c` is 0 and the executor is skipped; what `actor+0x3c` holds. Observed timing in a run.

### MOVE-106

- Producers of `mover+0x0a`: the mover constructor, actor defaults and the table binding at spawn (`MOVE-RATE-052`); for Humanoid and Human actors, every derive `R0280` copies the low byte of the speed word `actor+0x8c` (`MOVE-RATE-053`), computed from Reaction, the type-word +10 arm, carried load and the speed modifier `+0xd8` (`SAV-1116`, `HERO-SPEED-008`). Effect selector 18 adds into the byte before calling that target's derive (`MOVE-RATE-054`), so a Human ends at the derived value. The Unit derive `R0836` does not write the byte. The turn routines only read it (`L06981`, `L06982`, `L06978`); no per-sub-tick producer exists in them. Serialized movers carry the byte (`SAV-1116`).
- Shipped `world.res:data/data.bin` (`tools/movespeed -mode classes`, `evidence/rates/class-rates.csv`; EN and RU, 0 differing rows over 333): the Humans table has Speed equal to RotationSpeed on 210 of 210 populated rows. Its named classes include `Man_*`, the mounted `ManHorse_*`, `ManMage_*` and the heroes; `PC_Reniesta` is 16, `PC_Reniesta_3` 17. The Units table has 56 populated rows with RotationSpeed 8..23, equal to Speed on 15; `Goblin_Pike` is Speed 24 RotationSpeed 16, `Dragon` 24 and 12, `Troll` 8 and 8.
- The local turn arithmetic of `MOVE-105` is one routine for every actor with a mover, and it reads only this byte for the rate. Scheduling across unit kinds is not established. A mounted rider is a Humans-table class, so its derive is the Human derive. A monster's table rate is independent of its walking speed, and an effect-18 change stays in its byte until another producer writes it.

**Confidence.** High for the derive's store and the shipped table values. Medium that a Human holds its derived value when it turns: table equality does not show when derive ran, and neither the derive trigger set nor post-LOAD recomputation is closed (`SAV-1116`).

**Unknown.** Whether derive runs at Human spawn before the first turn, so whether a fresh Human turns once at its table value. The derived value of a given hero in play, which depends on that hero's Reaction, load and modifiers.

**Amended.** `MOVE-120` narrows the spawn-derive question for a type-6 Human placement only: the spawner calls vtable `+0x50` before placing the actor, so such a Human holds its derived rate from the spawn on, Medium over the unread Human constructor. For the carried party the derive time is Unknown (`SAV-1213`, `MOVE-122`), and the first-turn question is unread.

### MOVE-107

- The stepper's mismatch arm turns and returns without a position change; the step comes at the next call after the facings match (`MOVE-TURN-044`, `MOVE-090`).
- The attack and unit-target cast gate `R0041` requires `mover+0` equal to the 8-way heading of `R0051` and edge distance within reach (`AI-405`); cast arm 8 tests it at `L00742` and otherwise calls the approach `R0042`. The point-target gate `R0086` requires `mover+0` equal to the 8-way direction of `R0089` and the larger cell-axis distance within reach; pending arms 9 (`L06108`) and 0xf (`L13336`) call it. Both gates compare the current facing `mover+0` with the requested heading (`L00577`, `L06109`) and test reach; neither reads `mover+1` or `mover+0xa0`, so a current facing off the heading blocks them, and that test alone does not show that every turn has ended. A self-target cast skips the gate: `L06104` compares actor and target and `L05041` jumps to `L06105`, which sets cast action 0xd at `L13337`.
- A later call with another desired byte replaces `mover+1`. While `mover+0xa0` is 1 that call goes to the leaf from the current byte, with no short-arc snap.
- The stop reset `R0007` (64 direct call sites) writes `mover+1` := `mover+0` when they differ and `actor+0x54` = 0 (`L13338`, `L00017`). It does not write `mover+0xa0`. The turn stops at the current byte, and the next fresh short turn steps by rate: a 2/16 arc takes 2 calls at rates 16..20 instead of 1 (`evidence/turnsim.txt`).
- Pending order 0xa turns until `mover+0` equals `mover+1` and then clears the pending byte (`L06983`..`L13339`); the only byte-immediate store of 0xa to `ord+8` in `.text` is in the walk at `L13340`, after a turn toward an occupied cell.

**Confidence.** High for each branch and store named. Medium for the composed sequences: other writers of `mover+0xa0` in register form were not enumerated, and no run shows whether an act and a turn overlap.

**Unknown.** How often a reset lands during a turn in play.

**Amended.** EXP-0824, `SAV-2223`: the reset during a turn is seen in play, by Stand Ground and Guard given in mid-turn after a LOAD. The man stays at the byte reached, 173 or 166, and `+0xa0` stays 1.

## Registry at a campaign binder

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-113 | The mission-end server cull empties the actor registry unconditionally and the stepper does not run before the next binder, so that binder sees the new map's type-6 placements and no previous-map actor, bar out-of-tick inserts. | High / Medium | ● active (amended) | [EXP-0515](../experiments/EXP-0515-map-load-registry/) |
| MOVE-114 | On the new-mission path the members the join walk places enter the registry after the map's type-6 records; a companion an AddHero command inserts between missions does not precede them (Medium, `MOVE-472`). | High / Medium | ● active (amended) | [EXP-0515](../experiments/EXP-0515-map-load-registry/) |

### MOVE-113

- `R0826` (called at `L07384` on the campaign mission-end arm, `PARTY-M100-033`) empties the tick list `[L00240]+4` (`PARTY-ENDCULL-026`). In `w09` it has no early exit: after its player loop, which calls `R0123` at `L13876`, it deletes `[L00004]` and the map grid `[L04624]`, then calls RemoveAll (`R0033` to `R0251`) on `[L00240]+4` (`L13877`..`L13878`) with no test between.
- It also clears the run flag `server+0x2c` (`MISSION-STOP-016`). The stepper `R0147` returns while the flag is 0. The thread loop `R0075`, the only other caller of the sub-tick and of the revive chain, is created by a launcher that tests the same flag and has no found caller or stored address (`AI-385`, `SESS-DEFEAT-065`). `R0512` sets the flag at `L06208`, after the map load and the binder.
- All 40 references to `[L00240]` (linear and raw scans agree) are classified. Inserts: through `R0411` at `L13879` (walk), `L13880` (`R0066`), `L13881` (type-6 spawner), `L13882` (trigger spawner), `L13883` (`R0003`), `L13884` (`R0432`); through `R0032` at `L12539` (SAV restore), `L13885` (walk), `L12785`, `L13886`. Removals: `L13887`, `L12779`, `L13888` through `R1133`, and the RemoveAll. `L00241` and `L13889` pass the registry to the grid constructor `R0118`, which keeps a copy.
- Of the classified inserts, the map load reaches the spawner's; the map-load routines were not read whole for another. `R0066` (AddHero `0x49`, summon) is called only from the command executor `R0061`, which the drain `R0191` calls; the drain runs from the sub-tick (`L09146`) and from `R0192` (`L09418`), whose callers were not enumerated.

**Confidence.** **High** that the cull empties the registry (`PARTY-ENDCULL-026`; the `w09` read agrees) and that the stepper does not run before the next binder. **Medium** for the cull's order of deletions and the absence of a test before the RemoveAll as read here: `w09` lies past the fourteenth range of the preregistered window budget. **Medium** that nothing else inserts between the cull and the binder: the thread loop's launcher is Unknown (`AI-385`); the callers of `R0192`, of the routines holding `L12785` and `L13886`, and of `R0432` were not enumerated; the grid's stored copy of the registry pointer is not traced.

**Unknown.** Whether a command drained through `R0192`, such as AddHero `0x49`, can execute between the cull and the binder. An actor inserted then would also sit in its owner's flat list. Enumerating the callers of `R0192`, or a save written in town after a hire that shows the hired actor in the registry, settles it.

**Amended.** `MOVE-472` closes the Unknown (Medium): an AddHero command run between the cull and the binder gives the actor an id and a place in the Player's list, and no
registry node, because the run flag `server+0x2c` is 0. `R0066` has a second direct caller, `L19732` in the chat handler `R0430`, which the executor calls
(`L13196`). The flag test covers both.

### MOVE-114

- `R0099`, on the new-mission arm, writes `server+0x154` = 0, calls the session start `R0512` at `L06688`, then the opcode-`0x04` sender `R0545` at `L03843` (its only caller), then the stepper at `L03780`. `R0512` has one other caller, `L09338` in `R1662`, which has no caller.
- The placement walk `R0065` has three direct callers. `L06675` in `R0131` is called from the executor's opcode-`0x04` arm (`L06672`); the executor's only caller is the drain `R0191`, whose callers are the sub-tick `R0193` (`L09146`) and `R0192` (`L09418`, callers not enumerated). `L06590` in the revive is reached from `R1576`, which the stepper calls on subclock 15 (`L13890`) and the thread loop at `L13891`. `L13863` in the watchdog `R1290` is taken only when `server+0x148` is nonzero (`L13892`); the constructor writes 0 and a restore copies the saved word (`SESS-DEFEAT-065`, `SAV-WHEADWATCH-524`). A raw dword scan of every section finds none of these routine addresses, so no pointer table reaches them.
- The join command of this mission is sent at `L03843`, after `R0512` has run the spawner and the binder, so the walk it triggers runs after the binder, whichever drain executes it. Every registry insert is an AddTail (`MOVE-TICK-013`), so the members the walk places (the primary and the carried members, whose registry nodes the cull removed, `MOVE-113`) follow the type-6 records.
- As read in `w08`, the walk appends each member, seated or not, with `R0032` at `L13885`, and skips a member the new grid already holds at its position (`L13893`..`L13894`).
- The open alternative: AddHero (`R0066`, insert at `L13880`) is reached only from the executor. If a hire executes through `R0192` or the thread loop in town, between the cull and the next map's spawner, the hired companion is in the registry before the type-6 records.

**Confidence.** **High** that the members the join walk places enter after the type-6 records on the new-mission path: the session start, the sender's position and the walk's callers are read at instruction level, the raw scans exclude table dispatch, and the order does not depend on whether `R0545` queues the command or runs it. **Medium** for the whole party's order, open to the AddHero alternative above. **Medium** for the insert site and the grid-held skip of the walk: `w08` lies past the fourteenth range of the preregistered window budget.

**Unknown.** The callers of `R0192`, and so whether a companion hired in town enters the registry before the next map's type-6 records; enumerating them, or a save written in town after a hire, settles it. The order on the SAV restore path, which inserts through `L12539` (`MOVE-TICK-017`).

**Amended.** EXP-0684 (`HERO-255`): `L13863` is a retry of the placement walk inside the watchdog `R1290`, called when `R0070` returns no record for the node, once per three firings that reach the branch after the countdown has reloaded to 2.

**Amended.** `MOVE-472` closes the open alternative (Medium): AddHero `R0066` links into the registry only while the run flag `server+0x2c` is nonzero, and the flag is 0 from the
mission-end cull to the end of the next map load. The callers of `R0192` are listed in its census. The order on LOAD is there too.

## Step heading and turn sources

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-115 | Before a step the stepper turns to `R1356(actor, next cell)`: eight bytes from the signs alone of the cell centre minus the actor's fine point; the zero vector returns `(facing << 5) & 0xff`. | High / Medium | ✔ promoted | [EXP-0522](../experiments/EXP-0522-target-heading/) |
| MOVE-116 | Each of the 11 direct calls of the turn `R0056` takes its desired byte from `R0051`, `R0089`, `R1356`, the stored `mover+1`, a caller's argument or the idle draw. | High / Medium | ✔ promoted | [EXP-0522](../experiments/EXP-0522-target-heading/) |

### MOVE-115

- The stepper `R0054` copies the route head node's cell word to `mover+6` (`L14205`..`L00957`), calls `R1356(actor, mover+6)` at `L07008` and stores the low byte at `mover+1` (`L14206`). When `mover+0` equals it, it takes the rate and steps (`L06858`, `L06896`); otherwise it calls the turn at `L07010` (`MOVE-090`, `MOVE-084`).
- `R1356` (`w05`, 70 instructions, no call): `dx = (cell low byte << 8) - ((pos[0] << 8) + pos[4]) + 0x80` (`L14207`..`L14208`), `dy` likewise from the cell's bits 8..15, `pos[1]` and `pos[5]` (`L14209`..`L14210`). The result:

  | | `dy < 0` | `dy = 0` | `dy > 0` |
  |---|---|---|---|
  | `dx > 0` | 32 | 64 | 96 |
  | `dx = 0` | 0 | see below | 128 |
  | `dx < 0` | 224 | 192 | 160 |

- There is no magnitude test: any vector strictly inside a quadrant gives the diagonal, so a cell two right and one down gives 96 where `AI-444` gives 64.
- Zero vector: the routine loads the current facing `mover+0` into AL at `L14211`; the arm `L14212`..`L14213` keeps it and shifts left by 5, returning `(facing & 7) * 32`, so 0 for every facing that is a multiple of 8 (`s4300-zero-vector.tsv`, all 256 facings).
- The actor's anchor fine point is used, with no footprint term.
- A transit starts at sub-cell 0x80/0x80 (`MOVE-084`). From there an adjacent cell gives `dx`, `dy` in {-256, 0, 256}, and the result equals `AI-444`'s for the same vector.
- Replay: 24,760 inputs equal the table: cell offsets in [-2,2]^2 with own sub bytes {0, 1, 0x7f, 0x80, 0x81, 0xff}^2 and five facings (4,500), the zero vector at every facing (256), 20,000 seeded draws and 4 map-corner extremes (the committed `summary.tsv` set label says 8). EN and RU `rom.exe` have one SHA-256.

**Confidence.** **High** for the law (complete body and instruction replay) and for the stepper's call site and store. **Medium** that every step turns through this site: `R1356` has 11 direct callers (`s01`), and the ten besides `L07008` (`L14214`, `L14215`, `L14216`, `L14217`, `L14218`, `L14219`, `L14220`, `L14221`, `L14222`, `L14223`) were not read.

**Unknown.** Whether a route head node can be the centred actor's own cell, which would reach the zero-vector arm.

### MOVE-116

The 11 direct calls (`s01`; no dword in any section holds `R0056`) and the source of the desired byte at each:

| call | routine | desired byte |
|---|---|---|
| `L00752` | pending order 0xa | `mover+1`, the last stored desired byte; the wait arm sets pending 0xa at `L13340` after its turn |
| `L13266` | `L13333` | its stack argument; no direct caller and no dword reference (`s02`) |
| `L00751` | idle turn `R0205` | `mover+1` when it differs from `mover+0`, else a rand-based byte (`L14224`..`L00997`) |
| `L13267` | face-and-mark arm | `R0051(actor, ord+0x0c)` at `L14175` |
| `L00753` | `R0250` | its argument; callers `L13335` (`R0051` at `L14168`) and `L14174` |
| `L01933` | walk stop arm | `R0089(actor, cell)` at `L14194` |
| `L01934` | walk wait arm | `R0089(actor, next cell)` at `L14202` |
| `L00754` | approach `R0043` | `R0051(actor, target)` at `L06115` |
| `L07010` | stepper | `R1356(actor, mover+6)` at `L07008` |
| `L13268` | wrapper `R2199` | `R0051`; no direct caller and no dword reference |
| `L13269` | wrapper `R2200` | `R0089`; no direct caller and no dword reference |

So a turn before an act or a step aims at one of three heading routines (`AI-444`, `AI-446`, `MOVE-115`), a byte one of them stored earlier, or a byte a caller supplies.

**Confidence.** **High** for the enumeration of direct calls and for the source at each site read (`w07`..`w16`). **Medium** for `L14174`, placed by the adjacent `R0051` call at `L14173` without a read of its body, and for the argument of `L13333`, whose caller is unknown. A computed call of `R0056` is outside the instrument.

## Mover state at mission start

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-119 | The actor base constructor sets Mover facing `+0x00` and wanted facing `+0x01` to 0x40 plus one rand() draw over 0..0x80; of the image's four Mover constructor calls only this one stores a facing. | High | ✔ promoted | [EXP-0523](../experiments/EXP-0523-start-motion/) |
| MOVE-120 | The type-6 spawner has no Mover access of its own; it runs the class derive at `L04446`, so a placed Human holds its derived rate, then places the actor through `R1145` at radius 0, which draws no random value. | High / Medium | ✔ promoted (amended) | [EXP-0523](../experiments/EXP-0523-start-motion/); [EXP-0568](../experiments/EXP-0568-map-load-bounds/) |
| MOVE-121 | The occupy `R0050` writes Mover `+0x72` (a step-cost word), `+0x82`/`+0x83` (cell) and `+0x84`/`+0x85` (sub-cell) before it enters the footprint's cell-record slots; its own body writes no other Mover byte. | High / Medium | ✔ promoted (amended) | [EXP-0523](../experiments/EXP-0523-start-motion/) |
| MOVE-122 | The join walk places each carried member, then deletes its Mover and order block and installs constructor-state ones (facing 0, mask 0x41, rate 0x10); all 22 saved carried members hold the derived rate instead, its writer Unknown. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0523](../experiments/EXP-0523-start-motion/) |

### MOVE-119

- `R0185`, the actor base constructor (`w02`): `new(0xb4)` at `L00963`, `R0206` at `L00964`, the store into `actor+0x154` at `L06970`. It then calls `R0861(0x80)` (`L14121`, `L14122`), adds 0x40 (`L14123`), stores the low byte at Mover `+0x00` (`L14124`) and copies that byte to `+0x01` (`L14125`, `L14126`). It calls the stat defaults `R0160` at `L06971`, which writes Mover `+0x0a` = 8 (`L06973`), and the Units-table spawn `R0184` at `L00493` when `L04697` returns a positive value.
- `R0206` (`w01`, whole): `REP STOSD` of 0x2d zero dwords (`L14127`), then `+0x05` = 0x41, `+0x0a` = 0x10, `+0x09` = 0xff, `+0x08` = 5 (`L06852`..`L00587`).
- `R0861(n)` (`w12`, whole): 0 without a call when n is 0, otherwise `(rand() * (n + 1)) >> 15` with the signed rounding at `L14128`..`L06614` (`MAGIC-284`). With n = 0x80 the draw is 0..0x80, so the facing is 0x40..0xC0, and 0xC0 needs a `rand()` of at least 32514. Each actor construction consumes one value of the shared `rand()` stream here.
- Callers of `R0206` (`s01`, a capstone operand sweep of `.text` plus a raw dword scan of every section): four direct calls and no stored address. `L00964` is this constructor. `L14119` is the join walk (`MOVE-122`). `L14120` is the carry importer (`PARTY-LOSS-006`). `L13291` is in `R0825` (`w09`), which deletes the actor's Mover and installs a constructor-state one (`L14129`..`L13292`) and a new order block (`L14130`..`L14131`); `PARTY-037` names it as the revive repair arm's call. The other three install the constructor's facing 0 and rate 0x10 and write no facing.
- `R0471`, the mask install (`MOVE-DOM-025`), has two direct calls, `L06850` in `R0184` and `L06851` in `R0876`, and no stored address (`s01`).
- This enumeration answers the open item of `AI-413`, which named only the call at `L13291`.
- EN and RU `rom.exe` are one image (SHA-256 `942e9b72…7d03`, `image-hashes.txt`).

**Confidence.** High. The stores are named instructions in whole listings. The caller set rests on two instruments: the operand sweep misses a call from bytes the linear decode does not reach, and the raw dword scan covers every table, callback array and stored address; an indirect call needs the address as data, which the scan finds nowhere.

### MOVE-120

- `R0151`, the type-6 spawner (`w04`, read whole to its return at `L14132`), contains no access to `actor+0x154`. Per record it resolves the owner and class, constructs the actor (Human constructor `R0497` at `L02316`, `L02314`, `L02315`; Unit `new(0x198)` and `R0501` at `L02317`), applies the Units-arm difficulty changes, destroys the actor when `actor+0x0e` is 0 (`L12640`..`L14133`), writes the authored overrides, calls vtable `+0x50` (`L04446`), then calls `R1145(rec+0x00 >> 8, rec+0x04 >> 8, 0)` (`L12752`..`L11042`). A zero return logs and destroys the actor through vtable `+0x04` (`L13866`..`L14134`); otherwise the actor enters the registry (`L01792`), its owner and its group.
- Vtable `+0x50` is `R0836` for Unit and `R0280` for Humanoid and Human (`t01`). `R0280` stores the low byte of `actor+0x8c` into Mover `+0x0a` (`MOVE-RATE-053`); `R0836` has no such store. A placed Human therefore holds its derived rate from the spawn on, and a placed Unit holds the Units-table byte or the default 8 (`MOVE-RATE-052`). This settles `MOVE-106`'s open question for type-6 Human placements: derive runs at spawn, before the first turn.
- `R1145(x, y, r)` (`w05`, read to `L14135`): the position store `R0289(x, y, grid)` (`L14136`), then attempts at `x - r/2 + R0861(r)`, `y - r/2 + R0861(r)` through `R0290` and the test `R1287` (`L14137`..`L06650`), `(r*r)/2 + 2` attempts. With r = 0 `R0861(0)` returns without a draw, so both attempts test the placement cell, and a refusal returns 0 (`L14138`..`L14139`, `L14140`). An admitted cell calls the occupy `R0050` (`L06653`, `MOVE-121`). With r above 0 a refusal goes on to a scan of the square (`L14141`..`L14142`).
- `R1287` (`w06`, whole) only reads: for each of the n by n footprint cells it tests the bytes at `grid + 0x20000` and `grid + 0x10000` against Mover byte `+0x05` and returns 0 on any common bit.

**Confidence.** High for the spawner's lack of Mover access, its call order and the radius-0 path of `R1145`, each read in whole listings. Medium for the occupy result's meaning and completed placement: the complete caller epilogue now returns the EAX left by `R0050`, but this does not close the occupy-callee boundary. Medium for the Units-table rate source (table byte or default 8): `MOVE-RATE-052` leaves final spawned rates Unknown, and the census (`SAV-1213`) holds 312 Unit rates, none equal to 8, and compares none to the table.

**Unknown.** The Human constructor `R0497`, the Unit constructor `R0501`, the Humanoid defaults `R0876` (caller of the second `R0471` call) and the vtable `+0x50` bodies other than the rate store were not read. The first `R0471` call at `L06850` follows a test of `L04697`'s result (`w02`, `L14143`..`L00493`), also unread. `MOVE-119` bounds who builds the Mover (no other Mover constructor call), not who stores into it afterwards.

**Amended.** `MOVE-141` narrows the radius-0 clause: the placement's own attempts draw nothing at radius 0, but its occupy constructs a temporary caster, with one facing draw, for a footprint cell that carries a cell-entry tail. At the spawner no tail is expected before `R0461` runs (Medium).

**Amended.** EXP-0568's complete `unit-seat.asm` closes the epilogue after
`L14135`: the admitted arm calls `R0050` at `L06653`, then returns at
`L16005` without another EAX write. This settles the caller's propagation of
the callee's EAX, not its meaning or native placement completion. The earlier
RNG amendment, the occupy-callee boundary and all other clauses and grades remain.
See [EXP-0568](../experiments/EXP-0568-map-load-bounds/).


### MOVE-121

- `R0050` (`w07`, whole) reads the footprint side through vtable `+0x1c` and the domain through `R1851`, takes the cell bytes from the Position object (`R0299`, `R0300`), and stores, in order: Mover word `+0x72` = `R1345(actor, x, y)` (`L07074`, `L07161`); `+0x82` and `+0x83` = cell x and y (`L02490`, `L02491`); `+0x84` and `+0x85` = the low bytes of `R0165` and `R0166`, the sub-cell (`L02488`, `L09282`). When `R1287` refuses the cell and Mover word `+0x80` differs from the packed cell it calls the two one-return stubs `R1361` and `R0459` (`MOVE-088`). It then calls `R0458` for each footprint cell in row-major order and stops at the first refusal.
- `R0458` (`w07`, whole) contains no Mover access. It writes the actor into cell-record slot `+0x04` (domains 1 and 2, `L07121`, `L14144`) or `+0x08` (domain 3, `L07122`, `L14145`), creating a missing record through `R1351`, and runs the recompute `R0453` (`TERR-CELLREC-146`, `MOVE-088`).
- `R1345` (`w08`, whole): for domain 1, `(signed word actor+0x8c * 8)` divided by the byte at `grid[y * 256 + x]` (`L14146`..`L07076`); for domains 2 and 3, the word `actor+0x8c`; otherwise 0.
- A placement through `R1145` therefore leaves the Mover with these five fields set from the placement cell, the speed word and the cost byte, and the cell-record slots of its footprint holding the actor.

**Confidence.** High for the stores and their sources, read whole. Medium that the occupy writes no other Mover byte: its callees `R0453`, `R1342`, `R1362`, `R1351` and the trigger builders `R1137`/`R1138` were not read here. The census in `SAV-1213` finds no other nonzero Mover byte in 421 placed records.

**Amended.** By `AI-923`: the occupy `R0050` calls `R0458` for each footprint cell, the base cell included; a placed ground caster is stored at slot `+4` of its base cell.

### MOVE-122

- `R0065`, the join walk (`w10`; the member loop `L14147`..`L14148` read whole): for each actor of `player+0x20` it skips the actor when the grid's slot accessor `R1826` already returns it at its cell (`L14149`..`L14150`); otherwise it stores the start cell through `R0289` (`L14151`), places `player+0x34` first with `R1145(x, y, 0)` (`L06656`) and any member still unplaced with `R1145(x, y, r)` (`L06655`), r computed from the member count (`L14152`..`L06586`); a failure only logs (`L14153`..`L14154`).
- After the registry AddTail (`L14155`) it deletes the Mover (`R0525` at `L14156`), constructs a new one (`new(0xb4)`, `R0206` at `L14119`) and stores it in `actor+0x154` (`L14157`); it releases the order block (`R1379(1)` at `L14158`) and installs a new one (`R0286` at `L14159`, `actor+0x158` at `L14160`); it calls `R0063` on `actor+0x70` (`L14161`).
- The occupy's Mover stores (`MOVE-121`) go into the deleted Mover. The new Mover holds the constructor's values only: `+0x00`/`+0x01` 0, `+0x05` 0x41 whatever the member's domain, `+0x08` 5, `+0x09` 0xff, `+0x0a` 0x10, every other byte 0. The walk contains no facing store and no `R0471` call.
- The walk body has no access to `actor+0x15c` or `+0x178`, the two embedded route lists (`SAV-630`).
- The start cell is `player+0x60` when `server+0x0c` and that word are nonzero, else a random entry of the list at `this+0x6c`, else `0x1e + R0861(0x46)` per axis with a log line (`L14162`..`L14163`). A placement with r above 0 draws two `rand()` values per attempt.
- The walk runs from the join command the mission start sends at `L03843` (`MOVE-114`); in the census the carried members' Movers already hold the walk's values at the restart save (`SAV-1213`).

**Confidence.** High for the walk's own stores and calls, read whole, and for the walk's installation of rate 0x10. Medium that the route lists survive the walk (the walk body has no access to them): the callees `R0289`, `R0063` and `R1379` were not read; one census record agrees (`SAV-1214`). A member the grid already holds at its cell keeps its old Mover (`L14150`); whether that occurs at a mission start is Unknown. The rate clause is Medium as a statement about the saved carried member: the census contradicts rate 0x10 on 16 of 22 carried records, which hold the derived value (15..20, `SAV-1213`), so the walk's rate is not the value a carried member holds at the save.

**Unknown.** The first writer of Mover `+0x0a` after `L14157`. The census shows the derived value before the restart save (`SAV-1213`); the call that runs Human derive on a carried member between the walk and that save was not identified. Read without finding it: the join entry `L14164`..`L14165` (it calls the walk at `L06675` and goes on to `L14166`, `R1626`, `R1625`, `R0081`, `R0127`, `R0299`, `R0300`, `R0217`, `R0059`) and `R1626`..`L14167`; both hold no derive call and no Mover store, and their callees are unread. The settling read is outside that range (the actor tick `R0037`, the order executor `R0016`, or a watchpoint on Mover `+0x0a`).

**Amended.** `MOVE-142` names a writer for the Unknown above: the start's `0x46` subtype-3 command, executed after the join, runs `vt+0x50` on every actor of `player+0x20`, and the Human derive stores the low byte of `+0x8c` at Mover `+0x0a`. That it is the first write after `L14157` is Medium.

## Motion executor relations

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-125 | The listed turn driver uses a rate-scaled shortest arc, with an inactive snap for gaps at most 32 and positive rotation at the 128 tie. | High | ✔ promoted (amended) | [EXP-0526](../experiments/EXP-0526-motion-executor/), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |
| MOVE-126 | The listed crossing routine increments elapsed, adds signed fine-position strides, applies the direction-1/5 tie adjustment and recentres at duration. | High | ✔ promoted | [EXP-0526](../experiments/EXP-0526-motion-executor/) |
| MOVE-127 | Successful crossing boundaries move actor slots to the new footprint and retain a source-plane reservation until centred cleanup; release and entry failures are partial. | High / Medium | ✔ promoted | [EXP-0526](../experiments/EXP-0526-motion-executor/) |
| MOVE-128 | A centred crossing arrival clears duration, elapsed, magnitude, source claim and dynamic route while retaining next cell, source cell, direction and strides locally. | High | ✔ promoted | [EXP-0526](../experiments/EXP-0526-motion-executor/) |
| MOVE-129 | After centred arrival, cell payload kind 0x1a can relocate to its stored destination and reset the order; notification and callback effects remain unresolved. | High / Medium | ✔ promoted (amended) | [EXP-0526](../experiments/EXP-0526-motion-executor/) |
| MOVE-130 | The ordinary walk continues an off-centre crossing before search and conditionally waits or searches at a blocked next cell using byte refresh counters. | High / Medium | ✔ promoted | [EXP-0526](../experiments/EXP-0526-motion-executor/) |
| MOVE-131 | The listed pursuit path finishes an off-centre crossing and uses target identity, route count and wrapping refresh counters for centred search admission. | High / Medium | ✔ promoted | [EXP-0526](../experiments/EXP-0526-motion-executor/) |
| MOVE-132 | The blocked-verdict body distinguishes centred and moving occupants and reads the requesting actor's target/step fields; its fallback lookup is only partly read. | High / Medium | ✔ promoted (amended) | [EXP-0526](../experiments/EXP-0526-motion-executor/) |
| MOVE-133 | The reached dying branch bypasses the motion executor, preserves its direct motion fields and delays teardown until a later nonpositive-countdown invocation. | High / Medium | ✔ promoted | [EXP-0526](../experiments/EXP-0526-motion-executor/) |
| MOVE-134 | Death teardown recentres Position on its stored cell; motion removal clears claims only through a successful-release and differing-source-claim guard. | High / Medium / Unknown | ✔ promoted (amended, partially retracted) | [EXP-0526](../experiments/EXP-0526-motion-executor/) |

### MOVE-125

`R0056` stores the target in BYTE Mover+1. Facing is BYTE+0, rate BYTE+0x0a,
turn activity DWORD+0xa0, call counter BYTE+0x9d and estimate BYTE+0xa4.
Let d=min(abs(facing-target),256-abs(facing-target)). An inactive driver call
with d<=32 snaps to target and stores estimate 1. Otherwise `R0249` takes
one rate-sized step on the shortest arc modulo 256, snapping when d<rate.
The addition test comes first, so d=128 increases facing. The driver stores
ceil(pre-step d/rate), not a countdown after the step. It increments the call
counter, resetting it first only when the activity dword was zero, and clears
activity when facing equals target. An active equal-facing call stores estimate
0. Under a fixed positive rate/target, completion needs one admitted call for
the inactive snap, otherwise ceil(d/rate) calls. The next-cell stepper returns
after a finishing turn; it starts translation on a later call. Its empty-route
arm calls only the leaf and does not update the driver fields.

**Confidence.** High for the complete listed driver/leaf and stepper return
relation. A synthetic original-instruction replay checks 33,792 one-call cases:
four initial facings, every relative heading, eleven positive rates and activity
dwords 0, 1 and 256. Six completion traces also match. No callee is stubbed.
The formula extends by the read integer branches, not by a runtime witness.

**Unknown.** Ordinary equipment or speed effects producing that byte through the next large turn. Calendar duration and interruption remain open.

**Amended.** EXP-0807. High for the conditional hazard. The Human derive copies the low speed byte after the modifier fold. An exact zero sum survives it and gives a zero divisor on a nonsnap turn.

### MOVE-126

Position is the object at actor DWORD+0x10: BYTE+0/+1 cell, WORD+2 packed cell,
BYTE+4/+5 fractions. `R0047` increments WORD Mover+0xac, then adds signed
BYTE+0xb0/+0xb1 to the low 16-bit fine axes. WORD+0xae is direction. For direction
1 or 5, when both resulting fractions are zero it subtracts one from fine X.
It writes the cell and fractions, then forces both fractions to 0x80 when
elapsed>=WORD duration+0xaa. Magnitude WORD+0xa8 and the stride/duration producer
remain the separately established rate contract.

For a centred straight crossing with positive stride magnitude s and duration
ceil(256/s), the positive axis changes cell on call ceil(128/s); the negative
axis changes on floor(128/s)+1. For equal-magnitude diagonals dividing 128,
direction 1 (+s,-s) changes both axes on 128/s+1, direction 5 (-s,+s) on 128/s.
Directions 3 and 7 use the positive and negative thresholds respectively.

**Confidence.** High for the listed Position/progress law. A synthetic replay
checks all eight directions and magnitudes 1..127: 1,016 crossings and 11,648
position ticks, zero mismatches. The footprint getter returns 1 and three
occupancy services are explicit stubs. That replay establishes Position stores
and boundary call order, not occupancy mutation or native stride reachability.

**Unknown.** External Position writers, native occurrence of the synthetic
stride population and interrupted/malformed starting fractions are not measured.

### MOVE-127

Before a route step, `R0054` installs the next cell at WORD Mover+6, records
the source at WORD+0x70, and updates the reserved target at WORD+0x80. It can
reserve before turning. The first half keeps the source cell-record slots.
When `R0047` changes a cell byte it calls `R0057` for the old footprint,
calls `R0058` with the old packed cell, writes new Position, then calls
`R0050`. `R0058` records WORD+0xa6 and ORs source-plane bit 0x40 for domains
1/2 or 0x80 for domain 3. With successful services, the second half therefore
has new cell-record slots and an old-plane reservation. Centred cleanup clears
the source-only footprint difference (`MOVE-128`). Wide overlapping footprints
and later plane recomputation must be treated separately.

The release prefix refuses a missing record or empty selected slot. A nonempty
slot is cleared without comparing its actor pointer with the requesting actor.
A false release ends the release loop only: Position still changes and entry
is still called. Entry can succeed on earlier footprint cells then fail on a
taken slot. Neither failure rolls Position back. Domain 1/2 entry reaches a
trigger-building path before its slot test.

**Confidence.** High for the listed branch/call sequence and partial-failure
control flow, composed with prior cell-record/claim contracts. Medium for the
whole slot/plane phase relation: the release body after `L14300` and reached
trigger callbacks were not read, and later recomputation can replace plane bits.

**Unknown.** Atomicity under trigger callbacks and complete release-after-recompute
effects. A census cannot settle the exact boundary tick.

### MOVE-128

`R0039` calls the live step once. If the packed cell changed, it refreshes
WORD Mover+0x72 from new-cell cost for domain 1, speed for domains 2/3, zero
otherwise. It does not replace the frozen stride bytes. When both Position
fractions are 0x80 it clears WORD+0xa8/+0xaa/+0xac, calls `R0046` with source
WORD+0x70, clears WORD+0x80/+0xa6, and frees the dynamic list embedded at actor+0x178.
These ordinary cleanup instructions retain WORD+6/+0x70/+0xae and BYTE+0xb0/+0xb1.
Claim clearing skips cells inside the current footprint. No ordinary cleanup
instruction returns Position to the source. Progress/pending timing is `AI-459`.

**Confidence.** High for the listed stores, exact source-claim argument and
local retained fields. This is the ordinary branch before `MOVE-129` and does
not enumerate every external writer of these fields.

### MOVE-129

After `MOVE-128`, `R0039` reads the completed cell record. Payload kind at
+0x2c equal to 0x1a selects destination bytes+0x30/+0x31. Both footprint checks
`R0048`, first dynamic then static, must pass. It calls footprint release
`R0049`; irrespective of that return it rewrites Position to the destination
cell with fractions 0x80 and calls `R0050`, `R0044` and `R0059(actor,0,-1)`.
The occupy return is untested. Ordinary cleanup has already zeroed+0xa6, so
the extra conditional differing-source-claim release normally skips.

The complete reset `R0044` sets desired facing=current, reach=actor BYTE+0x12c,
clears order DWORD+0x60/+0x50, Mover DWORD+0x7c and actor action+0x54, then sets
policy+0x50=0x0c, post=current cell and pending BYTE+8=0. Its direct body leaves
progress BYTE+9 and turn DWORD+0xa0 unchanged.

**Confidence.** High for the reached checks, direct stores and untested return
relations; Medium for the final player-visible relocation/reset because entry
callbacks and `R0059` are untraced. No shipped-map occurrence is asserted.

**Unknown.** Trigger meaning, destination entry failure and notification effects.

**Amended.** `MOVE-304` reads `R0059` on the zero-recipient path of this call: it walks the player list
(`SAV-1390`) and returns 0; the callees on the recipient path stay unread. Grades are unchanged.

### MOVE-130

`R0178` finishes an off-centre crossing and returns before route admission.
At centre outside the stop radius it increments BYTE Mover+0x78 modulo 256.
A changed requested target versus WORD+0x74, or BYTE+9>StaticRefreshRate, runs
static search, stores target+0x74/resolved+0x76, resets+9 and frees dynamic route.
An empty result stores the current cell to+0x76 and sets DWORD+0x98=1; equality
with that resolved cell sets DWORD+0x90=1 and returns.

Empty dynamic count or+0x78>DynamicRefreshRate selects dynamic admission. The
next static waypoint is tested only when exactly Chebyshev distance 1 away;
otherwise the blocked test uses packed cell 0. A blocked footprint with nonzero
`R0402` result takes a wait/turn branch: unequal facing turns and stores
pending 0x0a, equal facing stores pending 0. Zero verdict allows near search.
The read body does not push or swap an occupant. The prior configured refresh
values are 16/32, strict comparisons, not elapsed seconds (`MOVE-PARAM-006`).

**Confidence.** High for local branch and counter relations. Medium for whole
waiting/retry behavior through policy reissue, search services and `MOVE-132`'s
partly read fallback. Empty routes raise an outcome, not a measured timeout.

**Unknown.** Reissue duration, every reached search failure and a whole-order
abandonment threshold. No global absence of such a threshold is claimed.

### MOVE-131

`R0043` finishes an off-centre crossing before stop/search logic. At centre
outside stop distance it increments BYTE+0x78. A changed target pointer versus
DWORD+0x7c sets BYTE+9=0xff, WORD+0x8a=0x00ff and clears static route. A strict
+9>signed(static count/3)+1 selects full search when cached+0x8a>StaticIsntNeeded,
otherwise a one-node rebuild, then resets+9. Empty static count raises DWORD+0x98.
Matching current/resolved+0x76 and target/cached+0x8c increments+9, clears+0x7c
and returns. Empty dynamic count or+0x78>DynamicRefreshRate allows near search
only when current facing equals desired. Near search increments+9, clears+0x78,
stores victim/actor cells+0x94/+0x96, then the stepper is called. Byte counters
wrap; thresholds count admitted passes/searches. Unlike the ordinary walk, this
complete approach body does not call `R0402`.

**Confidence.** High for this complete local control flow; Medium for search
result and future policy/tail continuation, reused from the prior search claims.

**Unknown.** A fixed wait duration or native whole-order give-up schedule.

### MOVE-132

`R0402(A,C)` returns zero unless A's virtual footprint side is 1, its
Player DWORD+0x28 is zero, and A's reserved WORD Mover+0x80 differs from C.
For a nonzero direct ground occupant B it returns zero when signed HP<1.
A centred B with pending other than 1/4 also returns zero. A centred B with
pending 1/4 returns 2 exactly when A's queued WORD order+0x0a differs from C.
An off-centre B returns 1 exactly when A's next-step WORD Mover+6 differs from C.
The two comparisons read A, not B. The reached ordinary walk treats both
nonzero results alike (`MOVE-130`).

With no direct occupant it obtains a list from `R0020(world,C,1)` and returns
2 when a listed actor is off centre with source WORD Mover+0x70=C, zero otherwise.
Position helper `R0019` is the pure packed-word getter.

**Confidence.** High for the complete verdict body's conditional comparisons
and return values. Medium for their complete occupancy population: `R0020`
was read only to `L14301`, and the direct-slot getter and virtual footprint
contract are reused from prior research, not freshly enumerated.

**Unknown.** Every list admitted by the unread fallback tail and runtime retry
cadence. Reading the rest of `R0020` would settle that static frontier.

**Amended.** `MOVE-305`: `AI-336` and `AI-571` read `R0020` whole; the list admitted for `(world, C, 1)` is the
bit-5 cells with a record of the 3x3 block at C, centre first. The retry cadence stays Medium there. Grades are unchanged.

### MOVE-133

The reached `R0037` signed-HP<=0 branch sets actor DWORD+0x50/+0x54=0 and
bypasses `R0016`. Its direct instructions leave Position, Mover, order
progress/pending, active target and actor phase+0x58 untouched. Thus the motion
executor itself makes no further turn or crossing step there. Position can be
on either crossing cell according to the boundary call already executed.

On the first death pass T0 it calls `R0014`, copies the low byte D-1 of actor
dyingTime+0x12e to countdown BYTE+0x6c and exits. Each later positive signed-byte
countdown pass decrements and exits, including 1->0. The guard is first reached
at T0+max(s8(low8(D-1)),0)+1; for 1<=D<=128 this is T0+D. A health guard can
continue delaying teardown. Corpse/animation timing is separate (`AI-460`,
`AI-461`, `ANIM-DEATH-007`). This clarifies, rather than retracts, the older
approximate dwell lower bound.

**Confidence.** High for the direct branch, executor bypass and byte arithmetic.
Medium for unchanged motion/order state across the whole dying tick because
effects precede the HP test and the cast-interrupt/helper frontier can affect
other actor state. No whole-image absence of a motion writer is asserted.

**Unknown.** Death-time state across external damage/effect callbacks, exact
body coordinates before presentation handles its stage message, and teardown
delay under every guard. No original runtime was observed.

### MOVE-134

`R0208` sets actor DWORD+0x50/+0x54=0x10 and calls motion removal `R0865`.
After removal, regardless of its result, it calls `R0866` on Position,
setting fractions+4/+5 to 0x80 without changing cell bytes. A crossing therefore
recentres on the currently stored cell, not unconditionally its departure or
destination; a turn keeps its stored cell.

Removal releases the current footprint. A release
refusal returns before claim cleanup. After success, a nonzero source claim
WORD Mover+0xa6 differing from Position packed cell selects claim clear and
zeroes WORD+0xa6/+0x80/+0x76. Equality/zero skips these stores. It does not
directly clear the turn activity dword or translation vector. These are local
stores, not a guarantee that every teardown callee preserves those fields.

**Confidence.** High for the complete removal guard, teardown's direct recentre
order and untested return. Medium for complete cell/plane/drop aftermath:
per-cell release after `L14300`, actor virtual teardown slots and notification
effects remain unread. Prior `MOVE-095`, `MOVE-096` bound the composition.
Route-list cleanup across unexpanded callees is Unknown.

**Unknown.** Complete virtual teardown effects and occupancy under partial
release failure; a corpse snapshot alone cannot identify its death-time cell.
Route-list cleanup is not established by the committed `R0865` body.
Its reached release/claim-clear callees and the teardown's virtual/effect
calls remain unexpanded. The settling probe is to trace these reached callees
from `R0865` and `R0208`, resolve virtual teardown targets, and follow
downstream cleanup for resets/frees of the embedded static/dynamic route
headers at actor+0x15c/+0x178. That probe has not been run.

**Amended.** The clause "Removal frees the route lists" is withdrawn in
[`retracted.md`](retracted.md). The supported release guard, conditional
claim-field clears and local recentre facts stand. Complete death aftermath
remains Medium; route-list cleanup across unexpanded callees remains Unknown.

## Death and departure lifecycle

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-135 | The selected footprint removal caches Position before death recenter and clears reservation words only after successful cell releases and a nonzero different reservation cell. | High | ● active (branch candidate) | [EXP-0528](../experiments/EXP-0528-death-lifecycle/) |
| MOVE-136 | Death teardown sets terminal action and centers the retained cell; map departure instead sets off-map bit8 and unlinks the normal actor without directly resetting its pending order or strike fields. | High / Medium | ● active (branch candidate) | [EXP-0528](../experiments/EXP-0528-death-lifecycle/) |

### MOVE-135

`R0865` visits the current footprint through `R0057`. A zero return exits before reservation cleanup. A nonzero Mover word `+a6` different from Position word `+2` calls `R0046`, then zeros Mover words `+a6/+80/+76`; equal or zero skips these stores. `R0046` clears domain bits 0x40/0x80 only outside the current footprint. The caller `R0208` ignores release failure and then calls `R0866`.

The complete cell-release body clears its selected nonempty occupancy slot without comparing it with the actor pointer. It recomputes planes through `R0453`, optionally restores base planes/hash state, and caches Position bytes into Mover `+86..+89` before the later recenter. This does not guarantee that a released slot was owned by the supplied actor.

**Confidence.** High for the named local stores, branch predicates and call order. The weakest new dependency is aligned x86 decoding and the selected branch/table identity; the committed windows preserve those boundaries.

**Unknown.** Partial-release repair and callback effects outside these bodies. Close reached virtual/container callbacks and trace a failed footprint release to settle whole-map behavior.

**Evidence.** [EXP-0528](../experiments/EXP-0528-death-lifecycle/EXP-0528.md), [w03-cell-release.txt](../experiments/EXP-0528-death-lifecycle/evidence/w03-cell-release.txt), [w04-remove-motion.txt](../experiments/EXP-0528-death-lifecycle/evidence/w04-remove-motion.txt), [w12-claim-clear.txt](../experiments/EXP-0528-death-lifecycle/evidence/w12-claim-clear.txt), [w13-cell-recompute.txt](../experiments/EXP-0528-death-lifecycle/evidence/w13-cell-recompute.txt), [w02-death-teardown.txt](../experiments/EXP-0528-death-lifecycle/evidence/w02-death-teardown.txt), [w61-recenter.txt](../experiments/EXP-0528-death-lifecycle/evidence/w61-recenter.txt)

### MOVE-136

`R0208` writes actor policy `+50` and action `+54` to 0x10, removes the footprint through `R0865`, then centers Position through `R0866`. Base Unit virtual death cleanup `+44` is `R0980`, a RET. Human `R0981` strips equipment indexes 1..12. Neither virtual body directly resets Orders or frees routes.

`R0121` first tests actor `+4c` bit8, calls footprint removal, sets bit8, unlinks the actor through `R1133`, and emits two0x74 updates. Its direct stores retain identity `+4`, HP, policy, strike phase `+58`, target `+5c`, countdown `+6c` and Orders. Return entries `R0122/R0123` place, append and clear bit8 without calling the allocator. MOVE-133 supplies the selected dead-HP executor exclusion and countdown replacement. On the measured normal actor walker, an unlinked actor no longer advances its retained strike.

**Confidence.** High for the named local stores, branch predicates and call order. The weakest new dependency is aligned x86 decoding and the selected branch/table identity; the committed windows preserve those boundaries. Medium for the composed lifecycle or eligible-evaluation result across callbacks; native occurrence is not measured.

**Unknown.** All tick callers, list-helper callbacks, return-time execution and complete death/departure order retention. Follow those callbacks and remaining actor-tick callers. MOVE-134 route-free clause remains retracted.

**Evidence.** [EXP-0528](../experiments/EXP-0528-death-lifecycle/EXP-0528.md), [w02-death-teardown.txt](../experiments/EXP-0528-death-lifecycle/evidence/w02-death-teardown.txt), [w05-leave-return.txt](../experiments/EXP-0528-death-lifecycle/evidence/w05-leave-return.txt), [w08-actor-vtables.txt](../experiments/EXP-0528-death-lifecycle/evidence/w08-actor-vtables.txt), [w10-unit-virtual-cleanup.txt](../experiments/EXP-0528-death-lifecycle/evidence/w10-unit-virtual-cleanup.txt), [w36-human-death-strip.txt](../experiments/EXP-0528-death-lifecycle/evidence/w36-human-death-strip.txt), [w14-actor-manager.txt](../experiments/EXP-0528-death-lifecycle/evidence/w14-actor-manager.txt), [w33-actor-death-tick.txt](../experiments/EXP-0528-death-lifecycle/evidence/w33-actor-death-tick.txt), [w61-recenter.txt](../experiments/EXP-0528-death-lifecycle/evidence/w61-recenter.txt)

## Actor destruction boundary

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-137 | The measured Unit destructor passes its Mover and Orders to separate cleanup callees and zeros both actor pointers; internal route-node disposal remains Unknown. | High / Unknown | ● active (amended, branch candidate) | [EXP-0528](../experiments/EXP-0528-death-lifecycle/) |

### MOVE-137

Scalar destructor `R2201` calls the complete Unit body `R1136`, then
conditionally frees the actor on argument bit 1. Unit `R1136` passes nonzero
Mover `+154` to `R0525` at `L14306`, then zeros `+154` at `L14307`.
It passes nonzero Orders `+158` to `R1379` with argument 1 at `L14308`,
then zeros `+158` at `L14309`. These steps occur after special object cleanup
and before remaining owned-object and embedded-container cleanup.

This is object destruction, separate from the death virtual slot and footprint
removal in MOVE-136. The generic list clear `R0251` resets its own list
fields, but the measured destructor/footprint bodies do not establish a route
path into it. MOVE-134's route-free clause remains retracted. No internal
static/dynamic route-node disposal is inferred from the cleanup call names.

**Confidence.** High for complete local destructor call order and pointer stores.
The weakest dependency is the scalar-destructor-to-Unit-body link and the known
Mover/Orders field identity. Unknown for the unexpanded cleanup callees.

**Unknown.** The `R0525` and `R1379` closure, static/dynamic route node
ownership and when destruction follows corpse/departure. Follow these exact
callees through route headers and frees, plus all destruction callers, to settle it.

**Evidence.** [EXP-0528](../experiments/EXP-0528-death-lifecycle/EXP-0528.md),
[w45](../experiments/EXP-0528-death-lifecycle/evidence/w45-unit-scalar-destructor.txt),
[w60](../experiments/EXP-0528-death-lifecycle/evidence/w60-unit-destructor.txt),
[w67](../experiments/EXP-0528-death-lifecycle/evidence/w67-route-list-clear.txt).

**Amended.** `MOVE-562`: the inner callees are read. Both route lists and the list of the order block are freed with the unit.

## Mission-start construction order and the carried rate

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-141 | A fresh-map start constructs the type-6 actors in record order, one facing draw each, and constructs no carried member; a placement onto a cell-entry tail also constructs a temporary caster, with its own facing draw. | High / Medium | ✔ promoted | [EXP-0540](../experiments/EXP-0540-start-draws/) |
| MOVE-142 | The start's `0x46` subtype-3 command runs `vt+0x50` on every actor of the sending player's list after the join; for a carried Human that derive writes Mover `+0x0a` from the speed word before the restart save. | High / Medium | ✔ promoted | [EXP-0540](../experiments/EXP-0540-start-draws/) |

### MOVE-141

- Construction sites on the fresh-map path whose closure reaches the base constructor `R0185` (`EXP-0540` `s02`): the spawner's Human constructor `R0497` (`L02316`, `L02314`, `L02315`) and Unit constructor `R0501` (`L02317`) (`MOVE-120`); the per-cell occupy `R0458`, which calls `R1137` (`L06049`) or `R1138` (`L06050`), both reaching `R0914` → `new(0x198)` + `R0901` → `R0185` (`TRIG-CASTACTOR-044`); the walk's `Humans` tail (`L12808`, `L12809` Human, `L09220` Unit; `AI-453`); `R1575` → `R0429` → `R0062`; and the multiplayer-only `R1603`. Each constructor closure has one draw site, the facing `L14122` (`MOVE-119`).
- The join walk constructs no carried member: it replaces the member's Mover with `R0206`, whose closure has no draw site, and its order block (`MOVE-122`).
- On a shipped single-player map the order is: the type-6 records ascending (`MOVE-TICK-014`, `TRIG-MAPORD-105`), each construction drawing its facing before the next construction starts; then, inside the first stepper call, the carried members' placements. The occupy builds a caster for a footprint cell whose record byte `+0x2c` is nonzero and not 0x1a, in the domain 1 and 2 arm, before the slot test (`MOVE-088`); that construction draws one facing between two placements. The type-9 tails are written by `R0461` after the spawner (`TERR-228`), so the spawner's placements meet none unless an earlier writer exists.
- No routine of `R0512` or `R0099` constructs on a map without a mission `.ini`: `R1575` reaches `R0429` only for a name whose section lookup returns nonzero (`b1`, `L14415`..`L14416`; `TRIG-INI-012`).

**Confidence.** High for the construction sites, their callers and the single draw site of each constructor closure: named call sites in a linear decode and in committed listings. Medium for the absence of any other construction on the path (computed calls are not followed), for the absence of cell-entry tails before the spawner (writers outside `R0461` were not enumerated), for the absent `Humans` key (`AI-453`) and for the per-construction count of one (constructor bodies `R0497`, `R0902`, `R0901` not read for a loop).

**Unknown.** Which shipped maps place a carried member on a cell-entry tail.

### MOVE-142

- `R0099` (`EXP-0521` `w07`) calls, with no branch between them, the join sender `R0545` at `L03843`, then `R1191(view+0xa9c)` at `L14417`, `R0078(view+0xa98)` at `L14418`, `R1192([L06258])` at `L14419`, then the stepper at `L03780`. Each of the three builds record `0x46` with one of the subtypes 1, 2 and 3, the state at `+0x0e` and the sending player's word, and hands it to `R0217` on `L00625` (`MENU-057`); the sender-to-subtype mapping is `R1191` = 1, `R0078` = 2, `R1192` = 3 (`MENU-074`), so the start sends subtype 3 once.
- Executor opcode `0x46` is arm `L00565` (`b1`). The arm returns when `[L00004]` is 0, resolves the player from word `+5` through `R0079`, and dispatches dword `+0x0a` − 1 over 0x80 subtypes (`b3`): 1 → `L07739`, 2 → `L00172`, 3 → `L07740`, 5 → `L09405`, every other value → the log arm `L09401`.
- Subtype 3 (`b2`, `L07740`..`L14420`): a state of 0..2 stores `(2 − state) × 50` at `player+0x58`, otherwise a state of 0..100 stores the state; then the loop `L08635`..`L14421` walks `player+0x20` and calls each element's `vt+0x50` at `L08636`. For Humanoids and Humans that slot is the derive `R0280` (`UNIT-DERIVE-003`, `EXP-0523` `t01`), which stores the low byte of `actor+0x8c` at Mover `+0x0a` (`MOVE-RATE-053`); the Unit slot `R0836` stores no Mover byte. The derive's closure (17 routines) has no draw site and no computed call (`s02`).
- The join walk iterates the same list `player+0x20` (`MOVE-122`), so every carried member is in it when the subtype-3 command executes after the join, and its replaced Mover then receives the derived rate.
- Fit: all 22 carried records of the restart-slot census hold the low byte of `+0x8c` in `+0x0a` (`SAV-1213`).
- Other `vt+0x50` call sites (`s02` `root-computed.tsv`): the sub-tick's direct-call closure holds 19; `L08636` is the only one in the `0x46` arm, and the others lie under the arms of other opcodes, under constructors or under item generation. The actor tick `R0037` reaches three: `L08234` in the load routine `R0451`, which calls derive only when load over capacity changes (`b1`), through the pickup `R0448` (`AI-382`); `L14422` through the sack routine `R0003`; `L14423` and `L14424` in `R0930` through `R0014` on the death arm.

**Confidence.** High for the senders' order in `R0099`, the opcode and subtype maps, and the subtype-3 store and loop with its `vt+0x50` call. Medium that this derive is the first write after `L14157`: the delivery of the `0x46` records into the server queue (`R0217`, 10 computed calls not followed), the queue's first-in first-out order, the subtype-1 and subtype-2 arms' callees (`R0186`, `R0187`, `R0080`) and the join entry's callees after the walk were not read for a derive. Medium for its time: inside the first stepper call's drain, where commands execute (`SESS-TICK-006`), or earlier if delivery is synchronous; in both cases before the restart save, which is requested after the stepper (`SESS-086`).

**Unknown.** What `player+0x58` governs and what the `[L06258]` setting is called.

## The position bytes of the step

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-144 | The census of byte stores to the position bytes `+4` and `+5` finds the stepper, the arrival block, a routine before the stepper and two other routines in the movement module; two are read, the others are receipts (Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-0546](../experiments/EXP-0546-order-machine-step/) |
| MOVE-148 | The step bodies `R0039` and `R0047` read mover `+0x70`, `+0x80`, `+0xa6`, `+0xaa`, `+0xac`, `+0xae`, `+0xb0`, `+0xb1` and write `+0x72`, `+0x76`, `+0x80`, `+0xa6`, `+0xa8`, `+0xaa`, `+0xac`; no order-record operand (High). | High | ✔ promoted (branch candidate, amended) | [EXP-0548](../experiments/EXP-0548-order-machine-branches/) |
| MOVE-149 | The step's arrival block calls the relocation routine `R0044` at `L00117` when the cell record copied from the hash table at manager `+0x540b8` has type 0x1a and two `R0048` checks pass (High for the site). | High / Medium | ✔ promoted (branch candidate) | [EXP-0548](../experiments/EXP-0548-order-machine-branches/) |
| MOVE-156 | `R0058`, `R1332`, `R0057`, `R0049`, `R0048`, `R1544` read whole store mover `+0xa6`, `+0x86`..`+0x89`, `+1`, `actor+0x17c`, `+0x180`, claim bits and cell-record slots; `R0048` none. | High / Medium | ● active (amended) | [EXP-0551](../experiments/EXP-0551-order-machine-dark-functions/) |
| MOVE-157 | `R0392` and `R0435`, read whole in `MOVE-ALT-019` and `MOVE-ALT-020`, store nothing outside their stack frames; both read the label word array at manager `+0x30000` and return the cell of the least word or 0. | High / Medium | ● active | [EXP-0551](../experiments/EXP-0551-order-machine-dark-functions/) |
| MOVE-158 | The cell-record hash at manager `+0x540b4` has the helpers `L14473` (find or create, 13 zeroed dwords), `R2259` (remove) and `L14472` (set buckets); `L07102` builds a position record (bytes `+0`..`+5`, `+8`). | High / Medium | ● active (amended) | [EXP-0551](../experiments/EXP-0551-order-machine-dark-functions/) |
| MOVE-171 | `mover+0x98` := 1 is stored in the step starts `R0178`, `R0043`, `R0055`; the executor tail clears it; 68 other exact stores unread (Medium). | High / Medium | ● active (amended) | EXP-0559 |

### MOVE-144

The census of byte stores to the position record's sub-cell bytes `+4` and `+5` finds the
stepper, the arrival block, a routine before the stepper, and two other routines in the movement
module; the stepper and the arrival block are read, the others are receipts (Medium).

**Observation.** One linear pass over EN `.text` (`evidence/census.tsv`, family `posb`; rule in
`preregistration.md`) lists writes overlapping `+4..+5` in segments with an actor operand, three
mover displacements or a call of a movement routine: 319 rows. In the movement module (the
segments at `L07101`, `L07128`, `R0043`, `R1055`) the byte stores are: `L14794`,
`L14795`, `L14796`, `L14797`; `L14798`, `L14799`, `L14800`, `L14801`, `L14802`,
`L07159` (stores of 0x80 at `L14802` and `L07159`); the stepper `L07097`, `L14803`,
`L14804`, `L14746`, `L14805`, `L07100`; the recentre leaf `L14806`, `L14807`; the
arrival block `L00973`, `L00974`; and `L14808`, `L14809`. The stepper's stores and the
arrival stores are read in windows `a04` and `a03`. The census does not list the placement
routines of `AI-CENTRE-101` (`R0287`, `R0288`, `R0289`, `R0290`): their segments hold
none of the three flags.

**Confidence.** High for the stores in `a03` and `a04`. Medium for the list of routines in the
movement module: the segment flags and the displacement census have the blind spots in the
preregistration, and the stores at `L07101`, `L14798..L07159`, `L14806` and `L14808`
are receipts classified from context, not read.

**Unknown.** The callers of the recentre leaf `R0866`, and the bodies at `L07101`,
`L07128` and `R1055`. The card lists byte stores only: of the 319 rows, 23 are byte stores,
13 word and 283 dword, and the 296 word and dword rows are not classified here, among them two
dword stores in the movement segment `R0043` (`L14810`, `L14811`).

### MOVE-148

The step `R0039` and its stepper `R0047` touch these mover (`actor+0x154`) words: reads `+0x70`,
`+0x80`, `+0xa6`, `+0xaa`, `+0xac` (incremented), `+0xae`, `+0xb0`, `+0xb1`; writes `+0x72`, `+0x76`,
`+0x80`, `+0xa6`, `+0xa8`, `+0xaa`, `+0xac`. They read and write the position record bytes `0`, `1`,
`2` (word), `4` and `5`, and the actor words `+0x8c`, `+0x17c..+0x18c`. Neither has an operand at
`actor+0x158`.

**Observation.** `R0039L14743` (`z01`, 187 instructions) and `R0047L14745` (`z02`, 139
instructions), both whole, EN image. `R0039` calls `R0047` (`L02036`), recomputes the stride
word `+0x72` when the cell word changed, and when the position bytes `4` and `5` are both 0x80
zeroes `+0xaa`, `+0xac`, `+0xa8`, calls `R0046`, zeroes `+0x80` and `+0xa6`, frees the list at
`actor+0x17c`, and looks up the cell record (hash of the cell word at manager `+0x540b8`).
`R0047` increments `+0xac`, adds the signed bytes `+0xb0` and `+0xb1` to the sub-cell bytes,
tests the target cell with `R0057` and stores the position bytes and calls `R0050` when the
cell changes, and stores 0x80 to both sub-cell bytes when `+0xac` is not below `+0xaa`.

**Confidence.** High for the two bodies (one image, one witness). The callees `R0057`,
`R0058`, `R0050`, `R0049`, `R0048` are not part of the set (`AI-528`). Mover `+0x76`
is in the written set only; the bodies do not read it.

**Unknown.** The mover words the unread callees touch.

**Amended.** `EXP-0551` reads the callees `R0057`, `R0049`, `R0048`, `R0050` and `R0058` whole (`MOVE-156`, `MOVE-158`): they store mover `+0x86`..`+0x89`, `+0xa6`, `+0x72` and `+0x82`..`+0x85`, and `R0048` stores nothing. The step set of this claim is the step bodies' own words; the callees add those words.

### MOVE-149

At arrival at a cell centre (position bytes `4` and `5` both 0x80) `R0039` looks up the cell
record in the hash table at manager `+0x540b8`, copies 13 dwords to manager `+0x5402c`, and, when
the type byte at manager `+0x54058` is 0x1a and two calls of `R0048` (second with flag 1) are
nonzero, drops a stale claim (`R0046`, words `+0xa6`, `+0x80`, `+0x76` := 0), stores the
destination cell bytes (`L14928..L00974`, sub-cell 0x80 both), calls `R0050` and `R0044`
(`L00117`). The body stores the reset words and, in the body, no progress or position byte (`AI-535`, High); through its calls (`R0045`, `R0046` and its two virtuals) that absence is Medium.

**Observation.** `z01` (`L14929..L14930`), `w03` (`R0048`, first window only).

**Confidence.** High for the call site and its guards in `R0039`. Medium for the meaning of
the record type 0x1a as the relocation kind (reused from `MOVE-129`), for the guard bodies
(`R0048`, `R0049` read in first windows only) and for the absence of progress and position
stores through the calls of `R0044` (`AI-535`).

**Unknown.** The remainder of `R0048` and `R0049`.

**Amended.** `EXP-0551` reads `R0048` and `R0049` whole (`MOVE-156`): `R0048` tests the footprint's plane bytes against mover byte `+5` and stores nothing; `R0049` runs `R0057` over the footprint and returns 0 at the first 0. The Unknown and the Medium for these two guard bodies are settled for their own instructions; the callees named in `MOVE-156` stay unread.

### MOVE-156

Bodies read whole (EN, windows `q-<entry>`; the RU image is the same file). `mover` is `actor+0x154`, `pos` the position record at `actor+0x10`. `n` is the low byte of the actor virtual `[vt+0x1c]` and `kind` the low byte of `[vt+0x20]`; both virtuals resolve to bodies without stores for the 20 vtables of `AI-557`.

**Observation.**
- `R0058(cell)`: mover word `+0xa6` := `cell`, then for the `n` by `n` cells `cell + col + (row << 8)` (wrapped to 16 bits) the byte `[map+cell+0x20000]` |= 0x80 for kind 3, |= 0x40 for kinds 1 and 2, nothing for other kinds. Callers: `R0053`, `R0047`, and one site in a gap range (`L07126`).
- `R1332(cell)`: the same cells, the same byte, `&= 0x7f` for kind 3, `&= 0xbf` for kinds 1 and 2; no mover store. Caller: `R0053` (unread).
- `R0057(x, y)`: key = `y * 256 + x`; `R1537` looks the key up in the hash at manager `+0x540b4`; absent returns 0. It copies the 13-dword record to manager `+0x5402c`; kind 3 returns 0 when record dword `+8` is zero and clears it, kinds 1 and 2 do the same with dword `+4`; it writes the record back through `L14473`, calls `R0453(key)`, and when record dwords `+4`, `+8`, `+0xc`, `+0x10` and bytes `+2`, `+0x2c` are all zero it looks the record up again, stores `[map+key]` := record byte `+0`, `[map+key+0x10000]` := record byte `+1`, calls `R2259(key)` and, when bit 0x10 of the old `[map+key+0x10000]` was set, sets 0x10 in `[map+key+0x10000]` and `[map+key+0x20000]`. It ends with mover `+0x86` := `pos+0`, `+0x87` := `pos+1`, `+0x88` := `pos+4`, `+0x89` := `pos+5` and returns 1. Callers: `L07101`, `R0049`, `R0865`, `R0047`, `R1055`, and a gap site (`L07125`).
- `R0049`: calls `R0057(actor, x + j, y + i)` over `n` by `n` and returns 0 at the first 0 (no rollback), else 1. Caller: `R0039`.
- `R0048(cellword, flag)`: for the `n` by `n` cells it tests the byte at `[map + cell + 0x10000]` (flag nonzero) or `[map + cell + 0x20000]` (flag zero), with the row added to the high byte and the column to the low byte of the cell word, against mover byte `+5`; returns 0 at the first nonzero test, else 1. No store. Callers: `R0039`, `R1055`.
- `R1544`: returns 0 at once when `actor+0x168` is zero. Otherwise, when `pos` bytes `+4`, `+5` are not both 0x80 and mover word `+6` is nonzero, it calls `R0052` on the list object `actor+0x178` with the old `actor+0x17c`, stores the cell (mover word `+6` when `pos` is off centre) in word `+8` of the node it returns and links the node: when `actor+0x17c` is nonzero the node goes to `[actor+0x17c]+4`, otherwise to `actor+0x180`, and `actor+0x17c` := the node (`+0x17c` the tail and `+0x180` the head, as the dynamic list of `MOVE-PLANE-005`); when `actor+0x184` is zero it calls `R1356` and, when mover byte `+0` differs from the answer, stores mover byte `+1` := the answer; it returns 1. Caller: `R2223` only, which has no caller in the registry's edges (`calls.tsv`).
- `R0050` (`MOVE-121`) is re-read whole: mover `+0x72` := the answer of `R1345`, `+0x82` and `+0x83` := the `pos` cell bytes, `+0x84` and `+0x85` := the `pos` sub-cell bytes; when `R1287` answers 0 and mover word `+0x80` differs from the cell word it calls `R1361` and `R0459`; then it calls `R0458(actor, x, y)` over `n` by `n`; on a 0 answer it stores 0 in the frame local `[ebp-0x20]` and returns 0, else 1. The compiled assertion branch after a 0 answer (`mov edx, 1; test edx, edx; je L15047`, `L15048..L15049`) is not taken, so the stub call of `R2255` at `L15050` is not reached.

**Prior readings.** `MOVE-DOM-024` and `MOVE-100` (High) give the plane byte at `world+0x20000`, the bit rule (class 1 or 2 bit 0x40, class 3 bit 0x80, class 0 neither) and the writers: `R0058` and `R0257` set, `R1332` and `R0046` clear. `TERR-PASS-073` (amended and partially retracted; its writer lists are incomplete) lists the writers of the two block planes. `TERR-STRUCT-069` (High / Unknown) reads the cell record as an MFC map of `0x34`-byte payloads at `world+0x540b4` keyed by the `u16` cell index (`R1537` the find), and `TERR-CELLREC-146` (High / Medium) the payload slots (`+4` the ground occupant, `+8` the air occupant). This card adds the store lists of each body, the mover stores and the callers.

**Inference.** Added to the step set of `MOVE-148` through the step callees of `AI-528`: mover `+0x86`..`+0x89` (`R0057`), `+0xa6` (`R0058`), plus `+0x72`, `+0x82`..`+0x85` (`R0050`). `R1332` is a callee of `R0053`, which is unread. `R1544` (mover `+1`, `actor+0x17c`, `+0x180`) has one caller, `R2223`, and the inventory has no caller of that; the closure connects it to no step body, so `+1` is not added to the step set. The setters of `AI-527` touch `+1`, `+0x7c`, `+0x80`, `+0xa6`, `+0x76`; the shared word with the step callees is `+0xa6`.

**Confidence.** High for the stores of the bodies. Medium for the whole: the path search `R0053` (the only caller of `R1332`) is unread, and so are the callees `R1537`, `R0453`, `R0052`, `R1356`, `R1345`, `R1287`, `R1361`, `R0459`, `R0458`, `R0540` and the virtuals outside the 20 vtables are not read.

**Unknown.** The bodies named; the gap-range sites of `R0058`, `R0057`, `R0050` are read by `MOVE-093` only as a step body.

**Amended.** By `AI-943`: `R0453`, unread here, is read whole; it sets plane bit 5 of a cell whose record is found (confirmed; `TERR-PASS-073` and `TERR-STRUCT-071` read the same routine).
**Amended.** `SAV-1577` (`EXP-0681`) calls the node at `list+4` (`+0x17c`) the head, where this card calls `+0x17c` the tail and `+0x180` the head; `SAV-1577` and its Amended line on `SAV-631` keep the phrase "the node at `list+4`" and do not use "head" for it.

### MOVE-157

`R0392` and `R0435` are read whole in `MOVE-ALT-019` (High: rings, strict minimum, the `0xffff` sentinel, return 0) and `MOVE-ALT-020` (High / Medium, narrowed by `MOVE-098`: box, 8 rings, two walkers, the 12-entry byte table at `world+0x54186`, the four jump tables read out of the image); `MOVE-097` reads `R0436` (High) and `MOVE-098` the entry arithmetic with `R0279` as truncation. This card re-reads both bodies for stores and adds one fact: neither stores outside its stack frame.

`R0392` (`q-R0392`, `R0392..L15051`, 174 instructions) takes the actor (virtual `[vt+0x1c]`), a centre cell and a limit, scans expanding square rings of cells around the centre, reads the word at `[map + 0x30000 + 2 * (cell & 0xffff)]` for the four mirrored cells of each ring step, keeps the least word and its cell, stops after the first ring whose least word is below 0xffff, and returns that cell, or 0 when the least stays 0xffff. The two halves of its body (footprint 2 and other) are instruction-identical. `R0435` (`q-R0435`, `R0435..L15052`, 429 instructions) takes two actors, reads `pos` bytes `+0`, `+1` and the sizes `[vt+0x1c]` of both, computes the direction code with `R0436` and floating-point offsets (`R0862`, `R0863`, `R0279`), walks up to eight rectangles around the target while reading the same word array (index `((y + 0x180) << 8) + x`, doubled) and the signed byte pairs at manager `+0x54186` and `+0x54187` by direction code, and returns the cell word `y * 256 + x` of the least word found or 0. Neither stores outside its stack frame; callers: `R0053` only (registry and scan agree).

**Confidence.** High for the instructions of both bodies, the four jump tables of `R0435` (`MOVE-ALT-020`), `R0436` (`MOVE-097`) and `R0279` (`MOVE-098`). Medium for `R0862` and `R0863` (cited by `AI-445`; not read here). The entry cell of picker B is narrowed by `MOVE-098`.

**Unknown.** The bodies of `R0862` and `R0863`.

### MOVE-158

`TERR-STRUCT-069` (High / Unknown) reads the cell record as an MFC map at manager `+0x540b4` of `0x34`-byte payloads keyed by the `u16` cell index, `R1537` the find and `R1596` the new node; `TERR-CELLREC-146` (High / Medium) gives the payload slots. This card reads the helpers below.

`L14473` (`q-L14473`, 109 instructions; this = the hash, key word): bucket = `(key & 0xffff) >> 4` modulo `[this+8]`; returns `node+0xc` of the node whose word `+8` equals the key; when absent it allocates the bucket array (`R0747`, zeroed) if `[this+4]` is null, takes a node from the free list `[this+0x10]` (or allocates a block of `[this+0x18]` nodes of 0x40 bytes through `R0540`), increments `[this+0xc]`, zeroes the node, builds 13 zeroed dwords with `L14471`, stores the bucket index at `+4`, the key at `+8` and links it at the bucket head. `R2259` (`q-R2259`, 102 instructions): the same bucket, unlinks the node, calls `L08162` (a `ret`) on the 13-dword value, pushes the node on the free list, decrements `[this+0xc]`; when the count reaches zero it frees every block (`R0525`, `R1355`) and clears `[this+4]`, `+0xc`, `+0x10`, `+0x14`; returns 1, or 0 for an absent key. `L14472` frees `[this+4]`, allocates `n * 4` zeroed bytes when its second argument is nonzero and stores `n` at `[this+8]`. `L14471` zeroes 13 dwords; `R2250` zeroes `n * 0x34` bytes and runs `L14471` per element. `L07102(cellword, tail)` stores the position record: `+0` := low byte, `+1` := high byte, word `+2` := `high * 256 + low`, `+4` := 0x80, `+5` := 0x80, dword `+8` := `tail`; caller `R0923` only.

**Confidence.** High for the bodies. Medium for `R0540`, `R1355`, `R0747`, `R0525` (`AI-573`) The roles of record dwords `+4` (ground occupant) and `+8` (air occupant) are those of `TERR-CELLREC-146`; the bodies here show only the stores.

**Unknown.** The callers of `L14472` and `R2250`; the body of `R1537`.

**Amended.** By `AI-942`: the rel32 callers of `L14473` (seven sites) and `R2259` (one site, `L18439`) are enumerated; the callers of `L14472` are counted (14 sites), their bodies unread.

### MOVE-171

Population: EN `rom.exe`, scan S1 (555089 instructions): 72 exact stores with displacement 0x98, 0 overlapping; 4 carry a preceding load of displacement 0x154 within 16 instructions (`via154` 1: `L05750`, `L01720`, `L00161`, `L00162`); windows `L15400..L15401`, `L01898..L15402`, `L15403..L15404`, `L15405..L15406`.

**Observation.** In `R0178` (`L01720`) and `R0043` (`L00161`), after `R0053` and the mover fields `+0x90`, `+0x74`, `+0x76` (or `+0x8a`, `+0x8c`), a zero `actor+0x168` stores `mover+0x98` := 1. In `R0055` (`L00162`) the store follows when `actor+0x184` is zero and the mode byte is 1. In `R0016` (`L14272..L05750`) a nonzero `mover+0x98` is cleared and, for command state 1, the member is reset (`R0007`); the later command-state 0x17 store is `MAGIC-341`. Rel32 callers: `R0178` from `R0016` (`L01932`), `R0087` (`L06117`) and gap sites `L14756`, `L14757`, `L14758`; `R0043` from `R0016` (`L06939`), `R0042` and gap `L14182`, `L14183`; `R0055` from the other two.

**Inference.** A step start by these passes sets the flag the executor tail consumes, so a cast in progress (progress 2) ends through the tail only if one of these passes runs for that actor while the cast runs. The executor's own calls lie in its progress-0 arms; the gap callers (`AI-619`) are not reached by rel32 from outside.

**Confidence.** High for the four stores and their windows. Medium for the claim that no other path sets the flag: 68 exact stores with `via154` 0 were not read, `rep movs` copies and register-based stores through other bases are open.

**Unknown.** The 68 unread stores; the meaning of `actor+0x168` and `+0x184`; the branch at `L15407..` of the tail.

**Amended.** `MOVE-177` classifies the stores at `+0x98` by the provenance of their base over 40 instructions: in `L13163..L14887` only the four named stores have a base from `+0x154`, and the other rows there are word, indexed or stack operands. Rows outside that range are not classified.

## Retreat fine position and the two direction helpers

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-174 | The flee picker reads the raw position record, `cell * 256 + sub` per axis; between cells the sub bytes hold the stride-advanced value until the step count snaps them to `0x80`. | High / Medium | ● active | [EXP-0586](../experiments/EXP-0586-loaded-cycle-remainders/) |
| MOVE-175 | The centre-bearing helper `R0051` returns one of eight facings for every centre delta: 2:1 boundaries and equal axes go to the diagonal, and a zero delta returns `0xe0`. | High | ● active | [EXP-0586](../experiments/EXP-0586-loaded-cycle-remainders/) |
| MOVE-176 | The step-facing helper `R1356` classifies only the signs of the delta to the node centre; a zero delta returns `(facing & 7) << 5` from the current facing byte. | High | ● active | [EXP-0586](../experiments/EXP-0586-loaded-cycle-remainders/) |

### MOVE-174

`R0165` returns `(byte +0 << 8) + byte +4` and `R0166`
`(byte +1 << 8) + byte +5` of the position record (`MOVE-087`). The flee
picker `R0104` (`AI-WITHDRAW-028`) reads the same four bytes of
`[actor+0x10]` directly (`L16216`..`L16217`), without the size centre
of `R0862`, and reads nothing from the mover.

The step `R0047` increments `mover+0xac`, adds the signed bytes
`mover+0xb0` and `mover+0xb1` to the 16-bit x and y values, and, when the
octant word `mover+0xae` is 1 or 5 and both new low bytes are 0, subtracts
one from x (`L06788`..`L07166`). If the cell bytes are unchanged it
stores the new sub bytes and cell; otherwise it runs the release loop,
claims the new cell (`R0058`), stores and occupies
(`R0050`). When `mover+0xac` reaches `mover+0xaa` it stores `0x80`
in both sub bytes (`L16218`..`L07100`).

`R1088` sets the step record: the speed clamped to 1..`0x3f` in
`mover+0xa8`, an octant `(byte + 0x10) >> 5` of a direction argument in
`mover+0xae`, the stride bytes `mover+0xb0` and `+0xb1` as speed times the
signed units of two tables at `world+0x58eb0` and `world+0x58eb8` (scaled
by the double at `L06908` through `R0279` when both units are
nonzero), and `mover+0xaa = ceil(0x100 / |b|)`, where `b` is the x stride,
the y stride when x is 0, and 1 when both are 0.

So a mover between cells holds sub bytes equal to the start value plus
`k` strides (with carry into the cell) after `k` steps, and `0x80` only
after the snap. The readers take that stored value; they consult no stride
record.

**Confidence.** High for the getters, the picker's reads and the step and
set-up bodies. Medium for the between-cells value as a sequence: the writer
that resets `mover+0xac` and the double at `L06908` were not read.

**Unknown.** The reset of `mover+0xac`, the diagonal scale and what LOAD
restores in the step record.

### MOVE-175

`R0051(a, b)` takes `dx = cx(b) - cx(a)` and `dy = cy(b) - cy(a)`
from the 16-bit size centres (`R0862`, `R0863`). With
`X = |dx|`, `Y = |dy|` it picks a half-sector `s`:

| Signs | `X > Y` | otherwise |
|---|---|---|
| `dx > 0`, `dy > 0` | `4 + (X <= 2Y)` | `6 + (Y > 2X)` |
| `dx > 0`, `dy <= 0` | `2 + (X > 2Y)` | `(Y <= 2X)` |
| `dx <= 0`, `dy > 0` | `0xa + (X > 2Y)` | `8 + (Y <= 2X)` |
| `dx <= 0`, `dy <= 0` | `0xc + (X <= 2Y)` | `0xe + (Y > 2X)` |

It returns the byte `(((s + (s != 0)) & 0xfe) << 4)`, so `s = 0xf` folds
to 0. The facings are 0 for `-y`, `0x40` for `+x`, `0x80` for `+y`, `0xc0`
for `-x` and the odd multiples of `0x20` for the diagonals. Equal axes and
an exact 2:1 ratio return the diagonal. `dx = 0, dy > 0` returns `0x80`;
`dx = 0, dy < 0` returns 0; `dy = 0` returns `0x40` or `0xc0`; `dx = dy = 0`
returns `0xe0`. The first comparison is 16-bit unsigned and the 2:1 tests
are 32-bit after masking to 16 bits, so every delta of two 16-bit centres
is classified by this table.

**Confidence.** High: the whole body is read, every branch is enumerated
and the fold is the routine's own `INC`/`AND`/`SHL`.

### MOVE-176

`R1356(actor, cellword)` takes `dx = (node.x << 8) - Px + 0x80`
and `dy = (node.y << 8) - Py + 0x80` from the position record and the
packed node cell. It classifies signs only:

| `dx` | `dy > 0` | `dy = 0` | `dy < 0` |
|---|---|---|---|
| `> 0` | `0x60` | `0x40` | `0x20` |
| `= 0` | `0x80` | `(mover+0 & 7) << 5` | 0 |
| `< 0` | `0xa0` | `0xc0` | `0xe0` |

At a zero delta the routine keeps the current facing byte in AL
(`L14211`) and shifts it left by 5 (`L14213`), so it returns the low
three bits of the facing times `0x20`, not the facing.

**Confidence.** High: the whole body is read and every branch enumerated.

## Readers and writers of the route-failure flag

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-177 | `.text` reads and writes of `+0x98..+0x9b` on a base loaded from `+0x154`: one read, the executor tail; four writes, its clear and the three step-start sets; SAVE and LOAD copy the flag raw with the mover. | High / Medium | ● active | [EXP-0590](../experiments/EXP-0590-pursuit-remainders/) |

### MOVE-177

Instrument: one linear Capstone pass over `.text` (`run4/text-hits.tsv`,
reproducing the run-2 rows) that lists every memory operand overlapping
`+0x98..+0x9b` with the instruction that last set its base register within 40
instructions, following register moves, stopping at a `ret`.

- Class `mover` (base from `+0x154`): read `L14272` (executor tail); writes
  `L05750` (clear), `L01720`, `L00161`, `L00162` (value 1).
- In the simulation range `L13163..L14887` the other rows are word
  accesses to actor `+0x98`/`+0x9a`, indexed or stack operands, the `lea` of
  manager and timing structures at `L16385` and `L16386`, and three dword
  reads on a base loaded from offset 0 (`L16387`, `L16388`, `L16389`).
  Rows outside that range are not classified.
- The Mover Serialize `R1348` writes or reads the mover as 0xb4 raw bytes
  (`CArchive` write or read by the storing bit); its caller is `L06856`. The
  post-load `L08765` (caller `L16390`) rewrites only `+0x7c`.

Inference: no routine outside the tail tests the flag; a LOAD restores the
value the save held, and that value is 0 when the save falls between executor
passes (`AI-510`).

**Confidence.** High for the five mover-class rows and the two serializer
bodies. Medium for completeness: a base defined more than 40 instructions
earlier, through a call return or by a bulk copy, and the three offset-0 reads,
are not classified.

**Unknown.** The objects behind `L16387`, `L16388` and `L16389`; a read
of their routines would settle them.

## Walk refusal, occupied destination and the resolved endpoint

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-181 | A walk to an occupied open destination is never refused by the static search; near the route's end the near search substitutes the cheapest labelled ring cell, and on that cell its own, so `mover+0x98` is raised there. | High / Medium | ● active | [EXP-0591](../experiments/EXP-0591-refused-move-passes/) |
| MOVE-182 | On every centred walk call beyond its range, `R0178` sets `mover+0x90` = 1 and returns before the dynamic search and the step when the cell equals `mover+0x76`, with no refusal. | High | ● active | [EXP-0591](../experiments/EXP-0591-refused-move-passes/) |
| MOVE-183 | One `.text` pass finds mover-based writes of `+0x90` at nine sites, value 1 only at `L00457`, and of `+0x76` at nine sites: walk, pursuit, claim release, two relocation blocks and `L07139`. | High / Medium | ● active | [EXP-0591](../experiments/EXP-0591-refused-move-passes/) |

### MOVE-181

Listings `run1/gate-and-walk.txt`, `run1/stepper-and-near-search.txt`,
`run1/landing-step.txt`, `run1/wait-verdict.txt`, `run2/path-search.txt`,
`run2/dynamic-extractor.txt`, `run2/picker-a.txt`.

- The static search reads the unit-blind static plane (`MOVE-PLANE-005`), so an
  open destination held by a unit is labelled and the static route ends on it;
  `mover+0x76` is that destination (`L01721`).
- Near the end (static count at most `ctx+0x585c8`) the near search aims at
  `mover+0x76` (`L16407`..`L16397`) with no target actor (`L16408`). On the
  dynamic plane the held cell stays unlabelled, so the search calls picker A
  with bound 8 around it (`L16409`..`L01915`) and extracts to the answer
  (`L01943`). Picker A returns the least label of the first ring that has one
  (`MOVE-ALT-019`). The start cell is labelled 0 (`L01965`).
- While the member is outside that ring, the answer is a ring cell and the
  member walks there; landing frees the dynamic list (`L00156`..`L16410`).
  Standing in the ring, the member's own cell is the least label, the
  extractor adds and removes that one node (`L16411`..`L16412`,
  `L14987`..`L16413`), the dynamic count stays 0 and `mover+0x98` = 1
  (`L01909`..`L00162`). For a footprint of 1 and an open ring this is a
  cell adjacent to the destination, and the refusal comes on the first centred
  walk pass there with an empty dynamic list.
- The wait branch (`L16414`..`L16415`) tests the next static waypoint only
  at Chebyshev distance 1; the verdict `R0402` is 0 for a unit held by a
  centred occupant with pending other than 1 or 4, and for a centred walker
  when the cell is the asking member's own `ord+0xa` (`MOVE-132`). So it does not
  stop the member at the destination; an off-centre occupant can still make it
  wait (pending 0xa or 0, `L16416`..`L13496`).
- After the refusal the Move cycle of `AI-659` follows. When the occupant
  leaves, a later near search finds the destination labelled, the member steps
  onto it, and order 4 path (a) latches it (`AI-519`). After 17 near searches
  the static search runs again (`L02023`..`L02024`, `L02021`); the
  destination is labelled there, so it does not refuse.

**Confidence.** High for every branch and store cited (one image, one witness).
Medium for the composition, the occupancy labels being `MOVE-PLANE-005`'s and
`MOVE-CLAIM-007`'s, and for a footprint above 1 (the ring is footprint-blind,
`MOVE-ALT-019`; the occupancy test over a larger footprint is not read here).

**Unknown.** An owner run of the original with a Move onto a cell held by a
standing unit would show the member stopping beside it and re-trying each group
pass.

### MOVE-182

Listing `run1/gate-and-walk.txt`.

`R0178(actor, target, range)` first finishes an off-centre crossing through
`R0039` and returns (`L06897`..`L06898`). At a centre within `range` it
returns (range 0) or turns (`L14193`..`L16417`). Otherwise it increments
`mover+0x78`, runs the static search when needed, and then compares the cell
with `mover+0x76` (`L16418`..`L16419`): equal stores `mover+0x90` = 1 and
returns (`L00457`..`L06956`), before the dynamic admission, the near search
and the stepper. This runs whether or not the static search ran in that call.
So a member that reaches a static substitute endpoint, or whose static search
just collapsed `mover+0x76` onto its cell (`AI-658`), has `mover+0x90` = 1; the
order 4 arm's path (b) reads it (`L06958`..`L01714`).

**Confidence.** High: the routine is read whole and every exit is listed.

### MOVE-183

Instrument: one linear Capstone pass over `.text` (`run2/text-hits.tsv`, 645
rows; reproduced byte for byte) listing every memory operand written whose bytes
overlap `+0x76..+0x77`, `+0x90..+0x93` or `+0x50..+0x53`, with the instruction
that last set its base register within 40 instructions (register moves
followed, stopping at a `ret`).

- `+0x90`, class `mover`: `L06948`, `L06949`, `L06950`, `L06951`,
  `L06952` (setters, 0), `L00458`, `L01715` (order 4 arm, 0), `L06947`
  (walk, 0), `L00457` (walk, 1).
- `+0x76`, class `mover`: `L06957`, `L01721` (walk), `L16420`, `L16421`,
  `L13297` (pursuit `R0043`), `L14893` (claim release, 0), `L14902`
  (landing relocation), `L16422` (relocation, with `+0x80` and `+0xa6`), and
  `L07139`, which stores 0 with `+0x80` and `+0xa6` in a routine not read.
- 127 rows of class `ord` write `+0x50..+0x53` (as `AI-652`).

**Confidence.** High for the rows and their classes. Medium for completeness: a
base set more than 40 instructions earlier, through a call return or by a bulk
copy is not classified; 225 rows are unresolved, most outside the simulation
code.

**Unknown.** The routine holding `L07139` and its callers.

## Fresh structure attack anchor

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-184 | The read fresh-map structure factory gives all 66 valid Buildings IDs an anchor-cell-centred Position and heading token size 1; IDs 34/35 construct Shop, the rest Building. | High / Medium | ● active | [EXP-0596](../experiments/EXP-0596-attack-facing/) |

### MOVE-184

Placement R0489 chooses Shop for IDs 34/35 and Building otherwise.
Both arms pass placement x/y low bytes to R0288. It stores Position+0=x,
+1=y, word+2=x+(y<<8), and sub-cell bytes +4/+5=128. Base constructor
R1009 copies that record through R1010 and stores the pointer at
obj+0x10 (L02083). Building installs table R0492; Shop calls the
same constructor then installs R0491. Slots +0x1c at
L16486/L16487 both name R1827, literal byte 1.
The installed Buildings collection contains 66 named IDs on both roots.
This route therefore gives 34/35 the Shop token and the other 64 IDs the
Building token, all size 1, including bridge definitions represented there.
Drawable CBridge classes are a separate object family (UNIT-RTTI-024).

The footprint attachment loop R0488 adds column/row offsets beginning
at zero to Position+0/+1. Its rectangle anchor is therefore the upper-left
cell, even when the attachment mask omits it. The AI-444 heading consumes
(256*x+128,256*y+128) for these targets, with no rectangle-centre term
from width+0x60 or height+0x61. AI-445 and UNIT-STRUCTREACH-063 retain their
existing positive bounds; this result supplies the fresh Position chain and
Shop size previously left open.

**Confidence.** High for the complete named constructor, copy, factory,
attachment and size bodies, raw table slots and bounded 66-row population.
Positive local flow excludes a rectangle-centre Position and width-derived
token on this factory route. Medium for the composition with attack heading
in play. Capstone 5.0.7 has no repaired class/writer database; other factories,
external writes, aliases and LOAD are not enumerated.

**Unknown.** Loaded Position, every other constructor/copy route and art
alignment. Trace a saved multi-cell Building and Shop through Position
restoration and their first heading call; an EN mission-90 owner capture
with anchor and art coordinates settles the visible alignment separately.

## Tick-list insert targets

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-187 | The tick-list insert `R0411` that `R0003` makes at `L16998` adds a Unit named "Ghost", built from `new(0x198)` by `R0501` and copied from a source actor; the insert `R0411` adds no Sack (its six callers read). | High / Medium | ● active | [EXP-0624](../experiments/EXP-0624-runtime-ids/) |

### MOVE-187

- `R0003` calls `new(0x198)` (`L17001`/`L17002`), pushes the string at `L05127`,
  "Ghost" (`L17003`), and calls `R0501` on the block (`L03125`). `R0501` stores the
  vtable `L00001` (`L00496`), whose runtime class is `Unit : Token : CObject`, size `0x198`.
- The constructed object reaches `[ebp-0x70]`; `R0003` copies fields from the source actor
  `[ebp-0x68]` into it (`+0x86`/`+0x96` halved, `+0x88`, `+0x8a`, `+0xa6`, `+0xbe`) and sets its
  `+0x14` from the source (`L06023`), then passes it to `R0411` at `L16998`.
- `R0411` has six direct callers: `L17004`, `L17005`, `L01792`, `L17006`, `L16998`
  and `L17007`, the six `MOVE-TICK-014` names. The other five are that claim's actor creators.
- No Sack `CreateObject` reaches `R0411` within four direct-call levels. `R0941`, which
  gives a Sack its id, has no list insert; its caller `L16999`, the `CreateObject`
  constructor, is read, and the other two callers are Sack constructors by `ITEM-SACK-010`
  (`SAV-1368`).

**Confidence.** High that the insert `R0411` adds no Sack: the allocation size, the string,
the constructor's vtable store, the runtime class and the call at `L16998` are listed, the
six-caller census lists every direct call of `R0411`, and the raw scan of every section
finds the address `R0411` as no dword, so no pointer table names it. Medium that no Sack is
a member of `[L00240]` or of the actor tick walk: only this insert is read. The linear `.text` decode
holds 40 instructions with `L00240` as an operand (listed in the census), none classified
here, and `SAV-LOADREG-878` registers
actors on LOAD through another append helper.

**Unknown.** When `R0003` runs and what the Ghost does in play; the callers of `R0003`
were not read. Whether another append to `[L00240]` reaches a Sack: the 40
instructions that name `L00240`, `SAV-LOADREG-878`'s append helper, untraced wrappers and other tick
containers (`MOVE-TICK-014`) are not traced.

## EXP-0689 claims

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-278 | In one EN owner save each of 262 completed steps of the hero and five Goblin_Pike took exactly Mover `+0xaa` sub-ticks (both ends counted); `+0xa8`, `+0xaa` recompute from the logged speed, multiplier, heights and costs in 262 of 262. | High / Medium | ● active (branch candidate) | [EXP-0689](../experiments/EXP-0689-rom1-pike-chase/) |

### MOVE-278

The one EN launch of EXP-0689 (owner save `runforyourlife`, menu LOAD, no input after it). Table `evidence/steptime.tsv`;
listing `evidence/p1-windows-listing.txt` (`R1088`, `R0047`, `R0054`).

- Read: `R0054` calls `R1088` (`L06858`) only when the facing equals the wanted facing, stores `+0xac` = 0
  and calls the stepper `R0047`, which increments `+0xac` (`L17633`) and centres the sub-cell bytes when `+0xac`
  is not below `+0xaa` (`L06900..L07100`). `R1088` computes, in the arm taken when `[actor+vt+0x20]` returns 1 (`L06862..L20813`; the other arm reads the speed
  alone), in all 262 steps, the value it stores in `+0xa8` from the speed
  (group AI byte `+0x44` when nonzero, else `actor+0x8c`, `L06933..L06865`), the multiplier `world+0x58db4`
  (`L06868`), the height bytes of the two cells at `world+0x9451c` (`L06866..L10363`, clamped to 32), the two cost
  bytes `R1087` returns (`L05500`, `L05501`; their byte sum halved, 0 read as 8) and the clamp 1..63; the
  strides `+0xb0`, `+0xb1` from the direction tables (`world+0x58eb0`, `+0x58eb8`), times the double at `L06908`
  when both are nonzero; `+0xaa` = 256 divided by the first nonzero stride, rounded up (`L06880..L06881`).
- Run: a transit start is a `R1088` hit; the inputs were logged at `L20814`, `L06868` (with `world+0x58db4`),
  `L20815`, `L06872`, `L20816`. 263 transit starts of the six units, 262 completed (one open at the trace's end);
  transit sub-ticks (arrival line minus start line, plus one: the start line is the first stepper call) equal `+0xaa` in 262
  of 262. With the double taken as 0.707 (`MOVE-200`) and truncation, the recomputed value and duration equal the logged ones in 262 of 262.
- Speed used (`L06868`): 24 for each Goblin_Pike (group byte `+0x44` 0, so `actor+0x8c`); 15 for the hero in all 30 steps
  with the group byte 15 (the group term of `MOVE-GROUP-030`); `actor+0x8c` is 15 too, so the run does not separate the two
  sources for him; multiplier 8.
- Per unit and cost bytes 8/8 (the common case), transit sub-ticks min / median / max: goblins straight 8..10 /
  11 to 13 / 13..18, diagonal 11 / 16 / 26..29; hero straight 16 / 20 / 20 (9 steps), diagonal 20 / 26 / 43 (13 steps).
  Cost 6/6: goblins straight 8, diagonal 12 or 13; hero straight 13 (6 steps). The spread inside one cost class is the height
  term. Counts per row are in the table.

**Confidence.** High for the equality with `+0xaa` and the recomputation over the 262 steps, which confirm the read
instructions. Medium for the per-class figures as a description of other maps or units: one save, one chase.

**Extends.** `MOVE-RATE-029`, `MOVE-199`, `MOVE-200` (live check: the Goblin_Pike row of `MOVE-200`, straight 11 and diagonal 16
on flat cost-8 ground, is the median here), `MOVE-GROUP-030`.

**Unknown.** Other saves, maps and groups; which of the group byte and `actor+0x8c` gives the hero's speed.

## Loaded occupancy in two foreign-written saves

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-191 | In `magesmoving.sav` units 168 and 183 are mid-step with mover cell `+06` and claim `+0x80` one cell away; the ground slot and dynamic bit 0x40 sit at that next cell, and their Position cells carry neither. | High | ● active (branch candidate) | [EXP-0629](../experiments/EXP-0629-mage-chase-cell/) |
| MOVE-192 | Both saves carry dynamic ground bit 0x40 at 64,65 with no cell record and no unit there; every other 0x40 bit of the two block planes matches a living unit's ground slot. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0629](../experiments/EXP-0629-mage-chase-cell/) |

### MOVE-191

`tools/savfull -chase` on `magesmoving.sav` (SHA-256 `241ead79…10c9`), exact decode.

| unit | Position cell | sub-cell | mover `+06` | claim `+0x80` | ground slot | Position row dyn |
|---|---|---|---|---|---|---|
| 153 | 21,38 | 0x70,0x70 | 21,38 | 21,38 | 21,38 | 0x60 |
| 160 | 20,38 | 0x60,0x60 | 20,38 | 20,38 | 20,38 | 0x60 |
| 168 | 23,38 | 0x60,0xa0 | 22,39 | 22,39 | 22,39 | 0x20 |
| 183 | 19,37 | 0x80,0xb0 | 19,38 | 19,38 | 19,38 | 0x20 |

All four hold pending 8 and progress 2 (a cast). `mover+0xaa`/`+0xac` are 0x10/0xf, 0x10/0xe,
0x10/2 and 0xb/2. No other Unit or Human of either save is off-centre. In
`mage-anim.sav` every unit is centred and every ground slot sits at its Position cell.

`MOVE-088` reads the crossing as one call that releases the old cell, claims, rewrites
Position and occupies the new cell; under it the Position cell and the ground slot change
together. Units 168 and 183 depart from that.

**Confidence.** High for the decoded fields.

**Unknown.** What the original does on the crossing tick of such a unit: whether the release
of a Position cell that holds no slot changes another unit's occupancy.

### MOVE-192

- Block rows (`SAV-1098`): 2,216 in `mage-anim.sav`. 13 rows carry dynamic bit 0x40; 12 of
  them are the Position cells of the 12 living Humans, each with a cell record whose ground
  slot names that unit. The 13th is 64,65: dynamic 0x60, static 0x00, no cell record, and no
  living unit there. In `magesmoving.sav` (2,239 rows) the 13 rows with 0x40 are 10 Position
  cells, the two next cells of `MOVE-191` and the same row at 64,65.
- Party units 22, 84 and 132 of `mage-anim.sav` and 22, 69 and 91 of `magesmoving.sav` stand 45
  or more cells from 64,65; party unit 4 stands at 67,52, 13 cells from it, in both saves.
- LOAD leaves the bit in place (`SAV-1098`, Medium), and the recompute `R0453` does not
  visit a cell without a record (`TERR-STRUCT-069`). While the bit stays, a ground mover mask
  (0x41, 0x44) is blocked there (`TERR-PASS-051`).

**Confidence.** High for the rows. Medium that LOAD leaves the bit, the grade of `SAV-1098`.

**Unknown.** Whether a later tick clears the bit: no other writer of the dynamic plane was
enumerated. Whether a route of the owner's run reaches 64,65.

**Amended.** The writers of the dynamic plane are listed in `SAV-1811`: no tick routine found clears the bit without an event at the cell (Medium), and no mover of the two saves claims it.

## Cell trap admission within a step

Evidence is a static read of `rom.exe` (one image on both lawful installs; EN and RU byte-equal) and a census of the installed maps; no process was run. `EXP-0639` was allocated `MOVE-194`..`MOVE-198` and spent `MOVE-194`..`MOVE-197`; `MOVE-198` is unused. A cell trap is a cell record whose payload byte `+0x2c` is a spell id other than 0 and 0x1a; call 1 of a step is its start call (`MOVE-094`).

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-194 | Within step body `R0047` the occupy is reached only on the call whose cell byte changes, after Position is rewritten; the start call and a finished step's centring admit none; the other occupy is the 0x1a relocation block (`MOVE-197`). | High / Medium | ✔ promoted (branch candidate) | [EXP-0639](../experiments/EXP-0639-rom1-trap-order/) |
| MOVE-195 | At trap call c the client has made c-1 of its N driver calls started by call 1's 0x6b, whose arm does not copy Position: at stride 16, from rest, it is drawn 112/256 (positive, c=8) or 128/256 (negative, c=9) from the source centre. | High / Medium | ✔ promoted (branch candidate) | [EXP-0639](../experiments/EXP-0639-rom1-trap-order/) |
| MOVE-196 | Each crossing enters every cell of the new n x n footprint, so a unit wider than one cell fires again the traps under cells it already covered; standing makes no entry call and leaving calls the release, not the attach. | High / Medium | ✔ promoted (branch candidate) | [EXP-0639](../experiments/EXP-0639-rom1-trap-order/) |
| MOVE-197 | Placement `R1145`, relocation `R1055`, the 0x1a arrival and setter `L07101` reach the occupy, which enters every footprint cell; a cell with `+0x2c` nonzero and not 0x1a builds a caster, subject to `MOVE-194`'s gate helpers. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0639](../experiments/EXP-0639-rom1-trap-order/) |

### MOVE-194

- Step `R0047` (`w07`): it increments `mover+0xac`, adds the signed strides `mover+0xb0`/`+0xb1` to fine X/Y, applies the direction 1/5 zero-fraction correction (`L06788..L07166`), then compares the old and new cell X byte (`L07018`) and Y byte (`L17466`). Equal: it writes Position and jumps to `L02043`. Different: release loop `R0057` (`L07020`), claim `R0058` (`L02037`), Position rewrite with the new cell and fraction bytes (`L02038..L02039`), then occupy `R0050` (`L02042`).
- Occupy (`w08`) calls `R0458` once per footprint cell (`L05508`) with no earlier exit. The attach (`w09`) takes domain 1/2, calls the unread fetch `R1342` for the cell record, tests byte `+0x2c` nonzero and not 0x1a (`L17467..L07118`), and, because predicate `R2078` returns the literal 1 (`w10`), calls the caster wrapper `R1137` with the source bytes `+0x2e`/`+0x2f`, the entering actor, spell `+0x2c` and power `+0x2d` (`L06049`), before its slot test (`MOVE-088`).
- `R1851` (domain, `L10901`) and `R1342` (cell fetch, `L17468`) were not read; the caster is built only when the domain is 1 or 2 and the fetch returns nonzero; a domain-3 unit or a zero fetch takes a path with no caster call.
- Start call: `R0054` (`w05`) runs the step once (`L06896`); with the stride clamp 1..63 the cell byte first changes on call 3 or later (`MOVE-094`). Arrival: live step `R0039` (`w06`) calls the occupy only at `L07169`, inside the 0x1a relocation block (`MOVE-129`, `MOVE-149`). Walk `R0178` (`w04`) calls the live step while a fraction is not 0x80 and the start otherwise.
- Diagonals: with equal per-axis magnitude (`MOVE-094`) both cell bytes change on one call; where `s` divides 128 the direction 1/5 correction moves the X crossing onto the Y crossing call. A step therefore has one crossing call.
- Census (`evidence/scans`): `R0050` has six rel32 call sites (`L06653`, `L17469`, `L07127`, `L02042`, `L07169`, `L17470`) and `R0458` one (`L05508`); neither address occurs as a literal dword in any section.

**Confidence.** High for the crossing test, the rewrite-before-occupy order and the arrival's 0x1a-only occupy: listed instructions of whole bodies. Medium that no other route reaches the attach: the census is a rel32 byte scan of the occupy's and attach's callers, not of the step's, and indirect and jump-table routes were not read. Medium for the two unread gate helpers `R1851` and `R1342`.

**Unknown.** An original run that steps a ground unit onto a mission-10 trap cell while recording `server+4`, Position and the receiver list `+0x2c` per sub-tick would show the caster's creation tick against the crossing call.

### MOVE-195

- Sender `R0550` (`w29`), called from the actor tick's action-1 arm: when the words sampled before the executor had both fractions 0x80 and Position moved, it sends 0x6b through `R0622` with facing `2*mover+0xae` and duration byte `mover+0xaa`; the per-direction table values it computes are not pushed, so the message carries no position.
- Client arm 0x6b (`w32`, `L09200..L17471`, dispatcher tables `w30`/`w31`): it looks the actor up in `+0x9b8`, logs only when `+0xa0` is still nonzero, then stores `+0xa0` = duration, action `+0x84` = 1, facing `+0x85`, and remaining `+0x88`/`+0x8c` = table X/Y (`L02525`, `L02526`, `w35`) << 8. It does not write the drawn position `+8`/`+0xc` from Position; the driver advances it. Other client paths that write `+8`/`+0xc` were not read.
- Driver `R0548` (`w33`, action 1 at `L02706`): share = remaining / `+0xa0` per axis (`idiv`), remaining -= share, drawn `+8`/`+0xc` += share; the tail decrements `+0xa0`.
- One timer step runs the sub-tick, the client dispatcher, then the 0x401 pass (`ANIM-113`), and a packet flushed in the sub-tick is dispatched in that timer step (`ANIM-121`). The 0x6b of call 1 is driven first in timer step 1, so when call k's simulation runs, k-1 driver calls have run.
- `evidence/order.tsv` (from `order.py`) lists, for every stride 1..63 and both axis signs, c, N = ceil(256/s), the drawn offset when the trap fires and the driver calls left. Stride 16: positive c=8, drawn 112, 9 calls left; negative c=9, drawn 128, 8 calls left. Position is then already in the destination cell.

**Confidence.** High for the message fields, the arm's stores, the driver arithmetic and the table. Medium for the composed drawn offset: it assumes a unit at rest at its centre with drawn position equal to Position before call 1, the timer entries `R0260`/`R0454` and the local delivery path (`ANIM-113`, `ANIM-121`); diagonal strides and their duration (`R1088`) are not tabulated; the paint of `+8`/`+0xc` within the frame was not read.

**Unknown.** A timed original run with a per-frame capture of a stepping unit against a per-tick dump of Position would settle the drawn offset on the screen.

### MOVE-196

- The crossing's release loop (`L07905..L07906`) visits the old n x n footprint; the occupy loop (`w08`, `L17472..L17473`) visits every cell of the new n x n footprint, row by row, with n = vt+0x1c. The attach runs the cast before the slot test, so the first refused cell still fires its trap and the cells after it are not entered (`MOVE-088`).
- A footprint cell covered both before and after the step is released and entered again on the crossing call, so its trap fires once per step that keeps it covered.
- Standing makes no attach call (`UNIT-M10LIFE-057`); the release `R0057` is a different routine; the attach has one direct call site, inside the occupy.

**Confidence.** High for the two loops and the cast-before-slot order. Medium that the release reaches no attach and that no other route enters the attach: the census is rel32 only and the release body was not read here.

**Unknown.** Which shipped actors have a footprint above 1 and step onto trap cells; an original run with such a unit on a trap row would show the repeat.

### MOVE-197

- Placement `R1145` (`w36`) writes the requested cell through `R0289`, searches outward with `R0290` and the fit test `R1287`, and on success calls the occupy at `L06653`. Its body sends no message. 13 direct callers (`evidence/scans`) were not read.
- Relocation `R1055` (`w37`) tests the destination footprint and `R0048`, releases the old footprint, clears the claim, writes the destination cell with fractions 0x80/0x80 (`L17474..L05857`), calls the occupy (`L17470`), then order reset `R0044` (`AI-535`) and the actor-state projection `R0059` (`FAME-023`) in the same sub-tick. Callers: `L16009` (the Teleport arm, `MAGIC-TELEPORT-356`), `L17475`, `L17476`.
- Each of these enters every footprint cell; a cell whose `+0x2c` is nonzero and not 0x1a builds a caster, subject to the two unread gate helpers of `MOVE-194`.
- The 0x1a arrival (`L07169`, `MOVE-129`) has the same order. Setter `L07101` (`w38`) writes the given fine position and, when the cell word changes, releases the old footprint and calls the occupy (`L17469`); its one rel32 caller `L17477` lies outside the published inventory. `L07127` is in the unreferenced run of `MOVE-093`.

**Confidence.** High for each body's order of Position write, occupy and message. Medium for which play events reach placement and relocation, because their callers were not read. Unknown where the client draws a placed unit when its trap fires.

**Unknown.** An original run that teleports a unit onto a trap cell and one that loads a map with a unit record on a trap cell would show whether these entries fire and what the client draws then.

## Cells the near route stores

Evidence is the committed listing of an earlier experiment of `rom.exe` (EN and RU one image) and the claims it supports. No native window was run for this claim and no original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-205 | The near-route extractor stores every cell from the step after the start to the near goal (walk-back capped at 1000 steps), and landing on the first cell frees the whole list, so each near search drives one step. | High / Medium | ● active | [EXP-0651](../experiments/EXP-0651-rom1-fidelity-batch4/) |

### MOVE-205

Listing EXP-0591 `evidence/generated/run2/dynamic-extractor.txt` (`R0438..L17904`).

- Extraction. The extractor allocates the goal node and adds it at the head of the list (`L17905..L17906`: new node becomes `+4` head; the old head becomes its next). The loop `L16411..L17907` walks back to the neighbour with the lower label and adds each cell at the head (`L17908..L17909`), until the cell equals the start (`L17910..L16412`). The step counter is tested against 1000 (`L06783`, `L14987`); above it the loop leaves to `L17911`.
- At the start the extractor removes the head node, which is the start cell (`L17912..L16413`). The stored list therefore runs in walking order from the first step to the near goal.
- Refresh. Landing centred on a cell frees the whole near list (`R0039`), and the walk also re-searches when `mover+0x78` exceeds DynamicRefreshRate 32. The static route is searched again on a new target cell or when `mover+0x09` exceeds StaticRefreshRate 16. The near goal is the static waypoint at most DynamicByStaticLookup 3 cells ahead, or one further, or the final goal when the static route holds 5 nodes or fewer (`MOVE-REFRESH-012`).
- So the extractor may store several cells, and a unit walks only the first before the next near search.

**Confidence.** High for the extractor and the refresh rules, read as instructions in the cited listings. Medium for the per-step behaviour in play (no original run) and for a walk-back over 1000 steps: the exit path past `L17913` is not decoded.

**Amends.** None.

**Unknown.** Settle with the original: order a unit around a moving obstacle and record its cell each tick; each step should follow a fresh near search.

## Step count, diagonal stride and the flee read after LOAD

Evidence is a static read of `rom.exe` (one image on both lawful installs; EN and RU byte-equal, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`) and listings committed by earlier experiments; no process was run and no save was read. `EXP-0646` was allocated `MOVE-199`..`MOVE-204` and `SAV-1406`..`SAV-1408` and spent `MOVE-199`..`MOVE-201` and `SAV-1406`; `MOVE-202`..`MOVE-204`, `SAV-1407` and `SAV-1408` are unused. Mover offsets are relative to the mover at actor `+0x154`; Position is the 12-byte record at actor `+0x10`, sub bytes `+4`/`+5`, 0x80 the cell centre.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-199 | In the walk's step, mover word `+0xac` is set to 0 at a transit start once facing is reached (`L17632`), +1 per step call (`L17633`) and 0 when the step ends centred (`L17634`); the census found no order or stop writer (Medium). | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-0646](../experiments/EXP-0646-rom1-flee-step/) |
| MOVE-200 | A diagonal step adds `trunc(0.707 v)` per axis (double `L06908`, truncating `R0279`) for `ceil(256 / trunc(0.707 v))` calls, a straight one `v` for `ceil(256 / v)`: at v = 16, 24 calls against 16. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0646](../experiments/EXP-0646-rom1-flee-step/) |
| MOVE-201 | After LOAD the flee picker reads Position as restored, the saved `cell * 256 + sub` plus the steps walked since; when both runs run the same ticks first, it reads what the unsaved run reads. The tick count after LOAD is Unknown. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0646](../experiments/EXP-0646-rom1-flee-step/) |

### MOVE-199

- Transit start `R0054` calls set-up `R1088` (`L06858`) and, only when facing `+00` equals wanted facing `+01` (`L07009`), stores word `+0xac` = 0 (`L17632`) and calls the step (`L06896`), which makes the count 1. Unequal facing jumps to the turn `R0056` (`L07010`) without a store (`EXP-0494` listing `disasm-step-R0039-R0054.txt`).
- Step `R0047` increments word `+0xac` on every call (`L17633`). At `L06900..L07100` it compares `+0xac` with duration word `+0xaa`; when the count is not below the duration, both sub bytes become 0x80 (`EXP-0586` listing `q8.txt`).
- Live step `R0039` stores `+0xac` = 0 (`L17634`) when both sub bytes are 0x80 after its step call, beside its stores to `+0xaa` (`L17635`), `+0xa8` (`L17636`), `+0x80` (`L17637`) and `+0xa6` (`L14900`) and its call to `R0046` (`L07167`); the stored register is 0 on every path into the block.
- The other step routine `L07128..L07129` increments it at `L17638` (`MOVE-093`, `EXP-0553` listing `fL17639.txt`).
- Bulk writers: the mover constructor `R0206` zeroes 0x2d dwords (`L16717..L14127`); its four callers are `MOVE-119`'s. Serializer `R1348` transfers 0xb4 bytes (`w09`, `SAV-1406`).
- Walk `R0178` calls `R0039` and returns while either sub byte differs from 0x80 (`L17640..L06898`, `EXP-0386` listing `walk-arm-R0178-body.txt`), so a unit whose order runs through the walk arm `R0178` finishes the uncentred step before a new transit start resets the count; other order consumers were not read.
- Census (`evidence/table/census-ac.tsv`): a raw byte scan of the executable sections for the 32-bit displacements `0xa5..0xad`, each hit decoded at every candidate start (107 write decodes overlapping `+0xac..+0xad`, 50 LEA decodes of those displacements). Word writes: the three above, `L17638`, and four in `004f6xxx` whose base `[ebp-0x124]` is an actor. Byte writes: 31 ESP-based and one absolute (`L17641`). Dword writes: 16 alternative decodes sharing a hit with a word decode; 43 register-based, three EBP-as-register and one ESP-based in `0040..004e`; two ESP-based in `0053e`; absolute `L17642`; `L17643`. LEAs: the Humans streamer `L17644` (actor fields, `w08`), EBP-based `L17645`, six in `0058` and 42 in `0040..004e`. Bulk forms (`evidence/en/bulk.tsv`): the constructor, the serializer, four `new(0xb4)` sites, three 0xb4-byte messages (`MISSION-098`), and six other forms (`L17646`, `L17254`, `L09677` and three misaligned decodes in `004eexxx`/`004efxxx`).

**Confidence.** High for the stores and the compare in the read bodies. Medium for "no writer in an order or stop routine was found": the census is a byte scan whose completeness is bounded by its method; a write through a pointer computed elsewhere, a copy without a size literal, writes wider than 8 bytes at a displacement below `0xa5`, and the owners of the `0040..004e`, `0053e`, `L17642`, `L17643`, `L17641`, `L17645` rows and the LEAs in `0058` were not read; the order consumers other than the walk arm `R0178` and the turn `R0056` were not read.

**Unknown.** A debugger watch on mover `+0xac` while a unit is ordered away and stopped between cells would show every runtime writer.

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the read bodies.

### MOVE-200

- The double at `L06908` is 0.70699999999999996 on both roots (`evidence/en/bytes.tsv`, `evidence/ru/bytes.tsv`).
- `R0279` (`w01`, 16 instructions) saves the FPU control word, ORs rounding control `0x0c00` (toward zero), stores the top of stack with `FISTP` qword, restores the control word and returns `EDX:EAX`.
- Set-up `R1088` (`EXP-0586` listing `q8.txt`) computes the strides `+0xb0`/`+0xb1` from rate v and the octant's unit components: an 8-bit product `v * component` in the four straight octants, `R0279(v * component * K)` per axis in the four diagonal ones. Duration `+0xaa` is `ceil(256 / b)`, b the absolute x stride, the y stride when x is 0, and 1 when both are 0.
- Derived table (`evidence/table/step-table.tsv`): v 1..63 by 8 octants under the per-call rule of `MOVE-199` and the octant 1/5 x-1 correction at `L06788..L06790`. Per-axis travel `N * s` lies in 256..256+s-1 before the snap. For v 2..63 the x and y cell bytes change on the same call in all 248 diagonal rows. Where the diagonal stride divides 128 (v 2, 3, 4, 6, 7, 12, 23, 24, 46) the correction fires and octants 1 and 7 change cell one call after octants 3 and 5 (v 24: call 9 against 8). Straight from the centre a positive axis changes cell on call `ceil(128 / v)` and a negative one on `ceil(129 / v)` (v 16: 8 against 9).
- At v = 1 the diagonal stride is 0 on both axes: the sub bytes stay 0x80, and the duration is 256.
- Shipped rows (`evidence/table/rows-table.tsv`, Speed from the committed `EXP-0093` `class-rates.csv`, 333 rows, 67 of them absent-parameter rows taken at the constructor default 16), on flat cost-8 ground with no group speed term, where v = Speed (`MOVE-RATE-029`, `MOVE-GROUP-030`), straight stride/calls and diagonal stride/calls:

| Row | Speed | Straight | Diagonal |
|---|---|---|---|
| Units `Catapult` | 8 | 8 / 32 | 5 / 52 |
| Units `Ogre` | 15 | 15 / 18 | 10 / 26 |
| Units `Orc_Sword` | 16 | 16 / 16 | 11 / 24 |
| Units `Orc_Sword.4` | 19 | 19 / 14 | 13 / 20 |
| Units `Goblin_Pike` | 24 | 24 / 11 | 16 / 16 |

**Confidence.** High for the constant, the rounding mode, the stride and duration terms and the table as their arithmetic. Medium for the in-play values of a named row off flat cost-8 ground or with a group speed term, where v follows `MOVE-RATE-029`'s terrain and slope terms, and for what follows a zero-stride diagonal call, whose next walk call was not traced.

**Unknown.** A run of the original with a Speed-16 unit moving one diagonal cell on flat ground, Position recorded per call, would show 24 calls of stride 11.

**Amended.** By `MOVE-282`: after a zero-stride diagonal call the walk `R0178` finds the unit centred, adds 1 to `+0x78` and restarts the transit (`+0xac` 0, then 1) with position and sub bytes unchanged; the 256-call duration is not reached through the walk arm's own instructions (Medium in play).

**Amends.** `MOVE-RATE-029`, `MOVE-DIR-034`, `MOVE-126`, `MOVE-174` (their laws stand; the card adds the rounding-mode read, the per-v call counts and the all-v same-call result).

### MOVE-201

- The flee picker `R0104` reads the raw Position record, `cell * 256 + sub` per axis (`MOVE-174`).
- LOAD transfers the Position bytes and the mover's step record raw; the post-load hooks rewrite only mover `+0x7c` and Position `+0x08` (`SAV-1406`). Neither is an operand of the picker's coordinate read.
- Each walk call after LOAD advances the restored sub bytes by the restored strides, counts on from the restored `+0xac` and centres at the restored `+0xaa` (`MOVE-199`, `MOVE-200`), as in the run that was not saved.
- So the picker's first read after LOAD equals the unsaved run's read at the same tick when the same number of walk calls precede it in both runs.
- The calls between LOAD and that read are not established: a pre-entry tick when campaign `+0x6b8` is nonzero (`SAV-1119`) and the tick count before the first actor tick (`SAV-1118`) are open there.

**Confidence.** High for the picker's operand (`MOVE-174`'s High clause). Medium for the equality, which composes `SAV-1406`'s Medium restored-as-saved clause. Unknown for the number of walk calls and ticks between LOAD and the first read.

**Unknown.** Save a withdrawing unit between cells, record Position and the picked cell over the following calls, LOAD the save, record the same, and compare.

**Amends.** `MOVE-174` (High / Medium): its raw-Position read holds for a read after LOAD, on the restored bytes plus the walk calls since; which tick that read falls on is Unknown. Its facts stand.

## Mover bytes outside the pursuit and step fields (EXP-0678)

Windows of EXP-0678 pass `n2` (EN `rom.exe`) and the typed census `n1` (`evidence/n1/census.tsv`,
`census-counts.tsv`: one linear `.text` sweep of 554,587 instructions; a base is mover-typed when its register was last
loaded from `[X+0x154]`, or is ECX at the entry of a routine whose rel32 callers load ECX so, or a copy of either).

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-240 | R0050 stores mover +0x72 from R1345 and +0x82..+0x85 from four Position getters; R0057 stores +0x86..+0x89 from Position bytes +0, +1, +4, +5; the n1 census holds no typed load of +0x82..+0x89. | High / Medium | ✔ promoted (amended) | [EXP-0678](../experiments/EXP-0678-rom1-action-mover-words/) |
| MOVE-241 | R0054 stores mover +0x06 from the word at [actor+0x17c]+8, +0x70 from Position +2 and +0x9c = 0; R0043 stores +0x94 from a local cell word and +0x96 from Position +2 before it increments +0x09. | High | ✔ promoted | [EXP-0678](../experiments/EXP-0678-rom1-action-mover-words/) |
| MOVE-242 | Code at L27921..L27922, holding L19530, keeps a 16-entry mover table. No relative call or jump and no stored address in the image aims into it: no use of it by the program was found. | High | ✔ promoted (amended) | [EXP-0678](../experiments/EXP-0678-rom1-action-mover-words/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |
| MOVE-243 | The n1 census finds no operand on a mover-typed base starting at or covering mover bytes +0x03, +0x0c..+0x2b, +0x2e..+0x4b, +0x4e..+0x6b, +0x79..+0x7b, +0x8e, +0x8f, +0x9e, +0x9f, +0xa5, +0xb2, +0xb3. | Medium | ✔ promoted | [EXP-0678](../experiments/EXP-0678-rom1-action-mover-words/) |

### MOVE-240

Listings `w13-R0050.txt`, `w14-R0057.txt`.

- `R0050` (actor in its argument): `+0x72` := the word `R1345` returns (`L07161`); `+0x82` := `R0299` result,
  `+0x83` := `R0300` result, `+0x84` := `R0165` result, `+0x85` := `R0166` result, each called on the Position
  `[actor+0x10]` (`L02490..L09282`); then it compares mover `+0x80` with `R0019`'s cell word.
- `R0057`: `+0x86..+0x89` := Position bytes `+0`, `+1`, `+4`, `+5` (`L07123..L07124`), then returns 1.
- Census: mover `+0x82..+0x89` have one store each and no load; `+0x72` has 2 loads (`R0469`) and 5 stores.

**Confidence.** High for the stores. Medium for the reader negative: the four getters were not read, and a reader
through an untyped base, a pointer or a block copy (the SAVE transfer is one) is outside the census.

**Unknown.** Readers of `+0x82..+0x89`; the bodies of `R1345`, `R0299`, `R0300`, `R0165`, `R0166`.

**Amends.** None. **Extends.** `AI-528`, `MOVE-093`.

**Amended.** `UNIT-429`: the two loads of `+0x72` (`L07147`, `L07148`) lie in the body at `L07128`, not in `R0469`; no call or reference to that body was found, so no live load of the word was found (Medium).

### MOVE-241

Listings `w15-R0054.txt`, `w16-R0043.txt`.

- `R0054`: `+0x06` := word `[[actor+0x17c]+8]` (`L14205..L00957`), `+0x70` := word Position `+2`
  (`L19535..L18317`), `+0x9c` := 0 (`L15020`), then compares `+0x80` with `+0x06` (`L18834`).
- `R0043`, after `R0055` (`L01901`): `+0x94` := the word at `[esp+0x10]` (`L01905`), `+0x96` := word Position
  `+2` (`L19339`), then loads `+0x09` and increments it (`L19536`, `L19537`).

**Confidence.** High for the stores cited. The `+0x06` and `+0x70` stores and the `+0x80` compare restate
`MOVE-219`; this pass adds `+0x9c` := 0 (`L15020`) and the `R0043` stores of `+0x94` and `+0x96`.

**Unknown.** Readers of `+0x94`/`+0x96` (the census holds none on a typed base); the meaning of the local word stored
at `+0x94`.

**Amends.** None. **Extends.** `MOVE-219`, `AI-885`, `AI-416`, `AI-417`, `SAV-1406`.

### MOVE-242

Listing `w23-L19530-multi.txt`; the routine at the nearest rel32 call target below, `L19538`, returns at
`L19539` (`w22-L19538.txt`), so the code belongs to another routine.

- `L19540`: byte `[mover + k + 0xc]` := 2, `L19541`: word `[mover + 2k + 0x2c]` := `bx`, then word
  `[mover + 2k + 0x4c]`; before them `cmp byte ptr [esp+0x10], 0x10` with `jae L19542` (`L19543..L19544`) bounds
  k; `bx`/`cx` are advanced by two quotients per entry (`L19545`, `L19546`). A byte `+0x1c+k` is stored from the
  argument at `[esp+0x38]` (`L19547`, `L19548`). `+0x0b` is stored at `L19530`, loaded, incremented and stored
  at `L19549..L19550`, and incremented by `inc byte ptr [esi+0xb]` at `L19531`.
- The committed listing `w23` starts at `L19530`; the census lists the same stores at `L19532` (`+0x0b`),
  `L19533` and `L19534` (word stores), not windowed.
- No ROM1 claim names an address in `L19551..L19552`.

**Confidence.** High for the stores and the bound, and for the census. Unknown: the table's readers, and an entry by an address computed from outside the range.

**Amends.** None. **Extends.** `SAV-TURNLOAD-822` (bytes of its raw block).

**Amended.** EXP-0809. The routine starts at `L27921` and returns at `L27923` with 0x18 bytes of arguments. No relative call, relative jump, conditional jump or stored dword of the whole image aims into `L27921..L27922`. The same holds for its neighbours `L19551`, `L27924` and `L27925`. No entry was found; an address computed from another base is not covered by the census.

### MOVE-243

- Population: census `n1`, mover-typed operands at displacements `0..0xb3` (723 operands; `census-counts.tsv`). An
  offset counts as covered when an operand starts there or a wider operand starting up to three bytes below reaches it.
- Uncovered: `+0x03`, `+0x0c..+0x2b`, `+0x2e..+0x4b`, `+0x4e..+0x6b`, `+0x79..+0x7b`, `+0x8e`, `+0x8f`, `+0x9e`,
  `+0x9f`, `+0xa5`, `+0xb2`, `+0xb3`.
- The census lists the word stores of `MOVE-242` with their index register and counts each at its base displacement
  (`+0x2c`, `+0x4c`); its byte stores use a base that is not mover-typed. The uncovered ranges `+0x0c..+0x2b`,
  `+0x2e..+0x4b`, `+0x4e..+0x6b` are therefore the table of `MOVE-242`, written in play.

**Confidence.** Medium: a negative of one typed sweep. An operand with an index register covers only its base
displacement and width. It misses untyped bases, mover methods called with another ECX form, computed offsets and
block copies.

**Unknown.** Whether `+0x03`, `+0x79..+0x7b`, `+0x8e`, `+0x8f`, `+0x9e`, `+0x9f`, `+0xa5`, `+0xb2`, `+0xb3` are padding.

**Amends.** None. **Extends.** `SAV-TURNLOAD-822`.

## EXP-0675 claims

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in committed listings of earlier experiments and in the windows of `experiments/EXP-0675-rom1-magic-revisits/evidence/`. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-230 | Picker B reads a moving victim's live fine centre (cell and sub-cell bytes plus (n-1)*128); the slope is spilled to single precision and both truncations chop; the image requests 53-bit and 64-bit precision. | High / Medium / Unknown | ● active (amended) | [EXP-0675](../experiments/EXP-0675-rom1-magic-revisits/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### MOVE-230

Committed listing `EXP-0494` `disasm-pickerB-R0435.txt` (`R0435`..`L19356`). No window of this experiment.

- Operands. Picker B takes the mover as its first argument (`edi`, loaded at `L19357`) and the target as its second (`esi`, `L19358`). It reads the target's cell bytes `+0` and `+1` of the Position record `+0x10` and the footprint through vtable `+0x1c` for the ring box (`L19359`..`L06820`), then both actors' centres through `R0862` (x) and `R0863` (y) (`L19360`..`L19361`). Those return `P + (n-1) << 7` in 16 bits, P being `(cell << 8)` plus the sub-cell byte `+4` or `+5` (`MOVE-087`). A victim between cells has sub-cell bytes other than 0x80 after its step adds (`MOVE-087`), so the read is its live fine position and not its cell centre.
- Arithmetic, in listing order. `dx` = target x centre minus mover x centre and `dy` likewise (`L19362`, `L19363`), each masked to 16 bits before the subtraction, so exact integers; each goes `FILD` then `FSTP dword` (`L19364`/`L19365`, `L19366`/`L19367`), exact in single precision for these magnitudes. The edge code from `R0436` selects one of four arms through the table at `L06827` (`L19368`..`L19369`). In the arm at `L19370` the divisor is tested by `FCOM dword [L06829]`, `FNSTSW ax`, `test ah, 0x40` / `je L19371` and adjusted by `FSUB dword [L06831]` when equal (the two constants are cited from `MOVE-098`'s replacement of a zero by 1, not read here). The quotient (`FDIV`) is stored as a single at `[esp+0x20]` (`L19372`, `L19373`), so the slope is rounded to a 24-bit significand at that store under the rounding field in effect. The intercept is `FILD` centre times the single slope, reverse-subtracted from the other centre stored as a single (`L19374`..`L19375`, `L19376`..`L19377`), and converted by `R0279` (`L19378`). Each ring entry is `FILD` of an integer, times the single slope, `FIADD` of the intercept, then `R0279` (`L19379`..`L19380`). These register results carry the precision field of the control word in effect.
- Truncation. `R0279` saves the control word, ORs the rounding field to 0b11 (toward zero), converts and reloads the saved word (`FAME-027`), so both conversions chop whatever the inherited rounding field is.
- Control word. No game-code instruction below `R0544` writes the x87 control word; the persistent setter reached from the startup initializer `L03697` requests precision 53-bit under mask 0x30000 and leaves rounding inherited, and three runtime entries reload the constant 0x27f (`FAME-027`). The listing of `R0435..R0392` holds no control-word load, store, environment or initialise instruction (a count of 0 over the file), and its callees `R0862`, `R0863` and `R0436` lie below `R0544`, inside `FAME-027`'s census; `R0279` restores the word it saved. So the image requests precision 53-bit (persistent setter `L03714`, mask 0x30000; three runtime entries reload 0x27f) and, at four of the 20 call sites of the merge helper `L03753`, 64-bit precision (0x133f; the other 16 push a saved word, `FAME-027`); the native word stays Unknown. The inherited rounding field is as the setter leaves it; 0x27f is the 53-bit value with nearest rounding. `MOVE-098`'s emulation gives the same first probe cell at 0x27f and 0x37f and 7 of 20000 random runs one cell away at 0x07f.
- The edge gap `R0036` and the bearing `R0436` read the same centres in integer arithmetic only (`MOVE-087`, `MOVE-097`); `R0043` reads the victim's packed cell word `+2` for its route bookkeeping (`L19381`).

**Confidence.** High for the operands, the order of operations, the single-precision spills and the chopping conversions, all cited listing lines. Medium that the image requests precision 53-bit (persistent setter `L03714`, mask 0x30000; three runtime entries reload 0x27f) and, at four of the 20 call sites of the merge helper `L03753`, 64-bit precision (0x133f; the other 16 push a saved word, `FAME-027`); the native word stays Unknown. It rests on `FAME-027`'s census of the image, while code of the loader and the 14 imported DLLs runs outside it. Unknown for the native word and for the rounding field at the slope's single-precision store.

**Unknown.** Settle with the original: in a running session break at `R0435` during a pursuit of a moving victim and record the x87 control word, both actors' Position bytes and footprint, the single at `[esp+0x20]` and the intercept returned at `L19378`.

**Amends.** `MOVE-098`: its Unknown on the control word is bounded by the image census; the word stays Unknown. **Extends.** `MOVE-098`, `MOVE-087`, `MOVE-097`, `FAME-027`, `AI-373`.

**Amended.** EXP-0809. The effect of the precision on the first cell is bounded in `MISSION-107`: none between 53 and 64 bits, one cell in rare cases at 24 bits.

## Zero-stride diagonal transit under the walk arm (EXP-0691)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-282 | In the walk `R0178`'s own instructions a zero-stride diagonal transit never runs 256 calls: the step leaves cell and sub bytes unchanged, each later call is centred, adds 1 to `+0x78` and restarts the transit (Medium in play). | High / Medium | ● active | [EXP-0691](../experiments/EXP-0691-rom1-magic-move-save/) |

### MOVE-282

No window of this experiment: the bodies are read in committed listings (`older-claims.tsv`): `EXP-0386`
`walk-arm-R0178-body.txt` (`R0178..L19333`, whole), `EXP-0494` `disasm-poswrite-R0047.txt` (`R0047..L14745`,
whole) and `disasm-step-R0039-R0054.txt` (`R0054..L21049`, whole; `R0039..L21050`), `EXP-0586`
`listings/q8.txt` (`R1088`). Mover fields are at `[unit+0x154]`; the position record is at `[unit+0x10]`.

- Transit start `R0054`. With a nonempty near list (`[unit+0x184]`, `test eax, eax` / `jne L14205`, `L18833`,
  `L16398`) it stores mover `+6` (the next cell), `+0x70` (the current cell word) and `+0x9c` 0, computes the wanted
  facing into `+1` (`R1356`, `L07008`), and when facing `+0` equals it (`cmp cl, al` / `jne L16395`, `L07009`,
  `L18836`) calls the set-up `R1088` (`L06858`), stores word `+0xac` = 0 (`L17632`) and calls the step
  `R0047` (`L06896`).
- Set-up `R1088` stores on the mover only `+0xa8`, `+0xae`, `+0xb0`, `+0xb1` and `+0xaa` (`L06878..L21051`); it
  writes no position or sub byte. For a diagonal at v = 1 the strides are 0 and the duration 256 (`MOVE-200`).
- Step `R0047`. It forms `cell * 256 + sub` per axis (`L21052..L21053`), increments word `+0xac` (`L17633`)
  and adds the signed stride bytes `+0xb0` and `+0xb1` (`L06786..L07096`). The octant 1/5 correction needs both new
  low bytes 0 (`test al, al` / `jne`, `L21054`, `L21055`; `test bl, bl` / `jne`, `L21056`, `L21057`); with
  stride 0 they stay `0x80`, so it does not fire. Both cell bytes equal the old ones (`cmp dl, cl` / `jne L21058`,
  `L07018`, `L21059`, `L17466`, `L21060`, not taken), so the same-cell branch stores sub x `+4` (`L07097`),
  cell y `+1` (`L21061`), cell x `+0` (`L21062`), sub y `+5` (`L14803`) and the word `+2` (`L07098`) with their
  old values, and the cell-change branch (`L21058..L02042`) is skipped. Then `cmp cx, word ptr [eax+0xaa]` /
  `jb L21063` (`L14747`, `L06901`): a count below the duration skips the centring stores.
- Next walk call. Both sub bytes are `0x80` (`cmp byte ptr [edx+4], cl` / `jne L21064`, `L06897`, `L21065`;
  `cmp byte ptr [edx+5], cl` / `je L14193`, `L21066`, `L07002`), so `R0039` is not called. With the
  Chebyshev gap above the allowance (`cmp al, cl` / `ja L19392`, `L18837`, `L18838`) the byte `+0x78` is
  incremented (`L21067..L02022`); the static search `R0053` runs when the target differs from `+0x74` or byte
  `+9` exceeds `[world+0x585bc]` (16, `MOVE-PARAM-006`) (`L02023..L06802`); when the cell word equals `+0x76` the
  walk stores `+0x90` = 1 and returns (`L21068..L06956`). Otherwise, with the near list nonempty and `+0x78` not
  above `[world+0x585c0]` (32) (`cmp edx, eax` / `jle L21069`, `L21070`, `L02026`), it calls the transit start
  again (`L06899`); else it calls the route step `R0055` (`L01717`), adds 1 to `+9`, stores `+0x78` = 0 and then
  calls the transit start.
- So each later call stores cell bytes `+0`, `+1`, word `+2` and sub bytes `+4`, `+5` with unchanged values, sets
  `+0xac` to 0 and then 1, and adds 1 to `+0x78` (or zeroes it at a dynamic re-search). In these instructions the unit
  stays in its cell while the stride is 0; that it does so in play is Medium (rate recomputed at each restart, the
  route step `R0055` and search `R0053` between restarts, other order consumers; not read). The 256 calls of
  `MOVE-200`'s duration are not reached in the walk arm's own instructions. The arrival block of
  `R0039` (`L14744..L00157`: `+0xaa`, `+0xac`, `+0xa8`, `+0x80`, `+0xa6` zeroed, `R0046`, the near list
  freed) is reached only through `R0039`, which the walk calls only off centre.
- With the gap within the allowance the walk turns through `R0089` and `R0056` (`L21071..L16417`) and starts
  no transit.

**Confidence.** High for the instructions and branches (whole bodies in committed listings). Medium that the rate
stays at 1 on every call (the set-up recomputes the strides from the rate, `MOVE-RATE-029`), that no other routine
(an order consumer, the pursue walk `R0043`, the other step `L07128`) drives the unit between walk calls, and
for what the route step `R0055` and the search `R0053` change between restarts (not read here).

**Unknown.** Settle with the original: a unit whose computed rate is 1 ordered one diagonal cell on flat ground;
record the Position record and mover `+0xac` and `+0x78` on each walk call.

**Amends.** `MOVE-200`: its Medium for what follows a zero-stride diagonal call is narrowed: the walk's next call is
centred and restarts the transit in the instructions read; the in-play result stays Medium. `MOVE-REFRESH-012`: clause
(b) is narrowed: `+0x78` is incremented only on a centred walk call whose gap exceeds the allowance (`L19392`,
reached by `ja` at `L18838` after the centred `je` at `L07002`); an off-centre call returns through `R0039` at
`L06898` without touching it, so the count rises on every tick only while the unit is centred. Its Confidence
sentence "it increments on every tick of an unfinished move order, stepping or not" is replaced for `R0178`: the
count rises only on centred calls whose gap exceeds the allowance.

## A saved route whose first cell is far (EXP-0691)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-283 | Walk R0178, with the search R0053 (list fields touched only by its static clears; no distance test in its span): a far static head is the near goal above 5 nodes; a far near node gets one step, then its list is freed. | High / Medium | ● active | [EXP-0691](../experiments/EXP-0691-rom1-magic-move-save/) |

### MOVE-283

Pass `evidence/n6` (census of list-field operands in `R0053..R0437`, callers), `evidence/n7` (window
`w L21072-multi`). Committed listings read: `EXP-0386`
`walk-arm-R0178-body.txt` (`R0178`, whole), `EXP-0494` `disasm-step-R0039-R0054.txt` (`R0054`, whole;
`R0039..L21050`). The static list object is at `unit+0x15c` (count `+0x168`), the near list object at
`unit+0x178` (count `+0x184`).

- Driver. Inside `R0053..R0437` the only operands at `+0x15c..+0x170` or `+0x178..+0x18c` are the static clears
  `L06996..L01947` and `lea ecx, [eax+0x15c]` at `L08041` before the picker-miss clear, both read by `MOVE-081`,
  and four `lea [edi+0x180]` (`L21073`, `L21074`, `L21075`, `L21076`). The window shows each of these four
  shifted left by 8, added to `ebp` and used as a word index from `esi` (`L21077..L21078`,
  `L21079..L21080`, `L21081..L21082`, `L21083..L21084`): a cost-table row, not a list field. The same census
  shows reads of `+0x160` at `L06996` and `+0x170` at `L21085` (the static clear that frees the nodes). So in its
  own span the driver's list-field operands are the static clears (which read `+0x160` and `+0x170` to free the nodes)
  and four cost-table indexes, and no distance is compared with a list node; its callees and the extractors `R0437`,
  `R0438` were not read (no call list of the span was produced). Its rel32 callers are `L18829`, `L06802` (the
  walk's static search), `L01894` (the pursue walk) and `L01908` (the near search, flag 0, `MOVE-208`).
- Walk. On a centred call with the gap above the allowance the static search runs only when the target differs from
  `+0x74` or `+9` exceeds `[world+0x585bc]` (16) (`cmp word ptr [eax+0x74], di` / `jne L21086`, `L02023`,
  `L15400`; `cmp ecx, eax` / `jle L19396`, `L18828`, `L02024`), and that arm clears the static list at entry
  (`MOVE-081`). Then a nonempty near list with `+0x78` not above 32 goes to the transit start; otherwise the near search
  `R0055` runs, `+9` rises by 1 and `+0x78` becomes 0 before the transit start (`MOVE-282`).
- Far static head. With more than `StaticIsntNeeded` (5) static nodes, `R0055` takes the head's cell as the near
  goal when its Chebyshev distance exceeds `DynamicByStaticLookup` (3), and unlinks the head only within 3 cells
  (`MOVE-208`). With 5 or fewer nodes the goal is `+0x76` and the far head is neither the goal nor unlinked. The static
  list is replaced under the walk only by the static search above: on a new target, or when `+9` exceeds 16 (17 near
  searches since the last static search).
- Far near node. The transit start takes the cell of the node at `[unit+0x17c]` (`L14205..L00957`) as mover `+6`,
  reserves it when `+0x80` differs (`L07007`), faces it by the signs of the centre differences (`R1356`,
  `SAV-1577`) and steps. When a step leaves both sub bytes `0x80` (`L21087..L21088`), `R0039` stores 0 at
  `+0x184`, `+0x188`, `+0x180`, `+0x17c`, passes the old `+0x18c` to `R1355` and stores 0 there
  (`L21089..L00157`): the near list ends with every cell step. The next centred walk call finds it empty and runs
  the near search.
- Answer to the alternatives, walk arm `R0178` only: a far static head is followed through near searches only with
  more than 5 static nodes; with 5 or fewer it is bypassed and not removed; a far near node gets one cell step, after
  which the near list is freed and the near search builds a new one. In its own span the driver has no distance test
  (callees unread). The pursuit walk `R0043` is not covered (`SAV-1590`, `AI-885`).

**Confidence.** High for the census rows in the span, the window and the branches cited from whole committed
listings. Medium for the absence of any other list read in the driver: the census is a linear decode that can
misdecode data, the span's end at `R0437` is the static extractor's entry, and the extractors `R0437` and
`R0438`, which append to a list (`MOVE-081`), were not read here. Medium for the route after a load: it assumes the
mover block restores `+0x74`, `+9` and `+0x78` with the saved values (`SAV-1406`) and that the walk arm is the order
consumer; the pursue walk `R0043` has its own branches (`AI-885`).

**Unknown.** Settle with the original: write a save whose route list starts 5 cells from the unit (once with 6 or
more static nodes, once with 5 or fewer), load it and record the unit's cell and the list counts `+0x168`, `+0x184`
per tick.

**Amends.** `SAV-1577`: its Unknown on the driver is narrowed: in its own span `R0053` holds no read of a route-list
node and no distance test (callees unread); the walk arm's result is as above. **Extends.** `MOVE-081`, `MOVE-208`,
`MOVE-282`, `MOVE-REFRESH-012`. Read but not extended: `SAV-1590` (pursuit pass, Medium), `AI-885`.

## EXP-0680 Q3 claims

Evidence is a static read of the EN `rom.exe` (the RU image has the same SHA-256, `evidence/images.tsv`) in the census and windows of EXP-0680 passes N6, N7, N8 and N9 (`evidence/n6` to `evidence/n9`), with published bodies cited at their grades.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-250 | mover+0x6c has five dword stores of 1, bulk writers (constructor, 0xb4-byte serializer) and no class-A reader in a census of 554587 decoded instructions; 318 of the 351 class-B loads lie outside the two classified ranges. | High / Medium | ● active | [EXP-0680](../experiments/EXP-0680-rom1-ai-magic-reads/) |

### MOVE-250

Instrument: `probe.py --movertrack`, a linear decode of the code section (`.text` `L08454`, size `0x195720`; 554587 decoded instructions on both N6 and N9, the count `AI-1111` reports for the same section), every memory operand with a base register and displacement `0x6c`, classed A when its base register was last written by a load of a `[x+0x154]` operand in the same linear run (the actor-to-mover load) and B otherwise (`evidence/n6/movertrack.tsv`: 5 rows of class A, 510 of class B). The overlapping starts `0x69`, `0x6a`, `0x6b`, `0x6d`, `0x6e`, `0x6f` were swept separately (`evidence/n9/movertrack.tsv`, 13 rows, all class B). Windows `evidence/n7/listings/w-L07145.txt`, `evidence/n8/listings/w-L13263-0.txt`, `w-L13263-1.txt`, `w-R0154.txt`, `evidence/n5/listings/w-R0087.txt`; the entry table `evidence/n7/entries.tsv`.

- Writers, class A (dword stores, width 4, value 1):

| site | instruction | value source | routine (nearest rel32 call target below) |
|---|---|---|---|
| `L20248` | `mov dword ptr [ecx + 0x6c], ebx` | `ebx` = 1 (`L20249`) | executor row 1, inside `R0016` (`R0016`) |
| `L19330` | `mov dword ptr [eax + 0x6c], 1` | immediate | `R0087` |
| `L20250` | `mov dword ptr [ecx + 0x6c], 1` | immediate | code after `R0042` (`R0042`, 0x152 below) |
| `L20251` | `mov dword ptr [edx + 0x6c], ebx` | `ebx` = 1 (`L20252`) | the same code (`R0042`, 0x484 below) |
| `L20253` | `mov dword ptr [ecx + 0x6c], ebx` | `ebx` = 1 (`L20254`) | the same code (`R0042`, 0x671 below) |

  The last three each load the mover from `[esi+0x154]` (`L20255`, `L14790`, `L20256`), compare `mover+0x74` with the cell word, store `mover+9` = 0xff on a difference (`L14685`, `L14686`, `L14687`) and call `R0178(actor, cell, reach)` (`L14756`, `L14757`, `L14758`). They have the shape of executor row 1's move arm (`L20248`) and of the kind-9 wrapper (`L19330`); they lie in code at `L14788`, `L14790` and `L14792` whose entry is not a rel32 call target. Their routine entry and callers are not read.
- Class B in the AI zone. The class-B dword store at `L14831` (`mov dword ptr [eax + 0x6c], 1`) has `eax` = the order block: the instruction before it compares `[eax+0x50]` (`L00455`) and the arm reloads `[esi+0x158]` (`L16315`), so it is `ord+0x6c`, not a mover field (`w-R0154.txt`, group order 4 move arm, `AI-MOVE-023`). The other class-B dword rows in `L15031..L13260` are stack locals (`[esp+0x6c]` at `L20257`, `L20258`, `L20259`, `L20260`, `L20261`, `L20262`, `L20263`, `L20264`, `L20265`, `L06837`), a vtable call (`L20266`) and loads and stores through `eax` in `L20267..L20268`. Byte-width class-B rows at `L12853..L18322` are read as the actor countdown `actor+0x6c` (`MAGIC-540`); the dword rows at `L20269..L20270` lie near the Shop constructor `R0490` (`UNIT-154`) and were not read. None of these was identified as a mover access; the 0055b rows were not read.
- Bulk writers. The mover constructor `R0206` zeroes `0x2d` dwords (`MOVE-199`), which includes `+0x6c`, and the serializer `R1348` transfers `0xb4` bytes in both directions through the archive (`SAV-1406`, `SAV-TURNLOAD-822`); neither encodes the displacement. The post-load repair `L08765` rewrites only `+0x7c` (`SAV-1406`).
- Class-B load count. `evidence/n6/class-b-loads.tsv` (generator `regen.sh`, stage `derived3`, from `evidence/n6/movertrack.tsv`): 351 class-B loads, 33 inside `L15031..L15278` or `L12853..L20270` and 318 outside. The 318 were not classified.
- Readers. No class-A row is a load, and the class-B rows listed above hold no mover load by the base checked. The neighbouring starts `0x69`, `0x6a`, `0x6b`, `0x6d`, `0x6e`, `0x6f` give 13 class-B rows (items, a building, a CRT string form and stack locals) and no class-A row. By this instrument no class-A reader of `mover+0x6c` was found (Medium: the 318 class-B loads outside the classified ranges were not classified).
- Width. All five writers store a dword; no byte or word store overlaps `+0x6c..+0x6f` in the census.

**Confidence.** High for the five stores (instruction text, listed windows), the width and the absence of class-A loads in the 554587 instructions decoded. Medium for the absence of any reader: a mover method that receives the mover as `ecx` and reads `[ecx+0x6c]` is class B and could sit among the 510 class-B rows, of which only those in `L15031..L13260` and `L12853..L20270` were classified; `rep movs` copies of the mover, register-form displacement arithmetic and indirect calls are outside the instrument.

**Unknown.** Settle with the original: break on writes to `[mover+0x6c]` while a unit moves and casts; or save a moving unit and compare the saved block's dword at `+0x6c` with the value in the same unit after LOAD.

**Amends.** None. **Extends.** `MAGIC-538` (the stores of the four bodies; this adds the three stores of the code after `R0042` and the census), `AI-509`, `AI-776`, `MOVE-199`, `SAV-1406`.

## Near search aimed at a zeroed destination (EXP-0697)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-292 | The near search aimed at `mover+0x76` = 0 runs the path search to cell 0, 0; unlabelled there, picker A (bound 8) scans rings 1..7 around it; with no label it returns 0, no route; `mover+0x98` = 1 when `actor+0x184` is 0; `+0x90` unwritten. | High / Medium | ● active | [EXP-0697](../experiments/EXP-0697-rom1-div-fresh2-b/) |

### MOVE-292

Composed from committed listings; no new window. Listings: EXP-0591
`evidence/generated/run1/stepper-and-near-search.txt` (the near search `R0055` to its `ret 8` at `L21389`) and
EXP-0680 `evidence/n5/listings/w-R0053-0.txt` to `w-R0053-4.txt` (the path search `R0053..L21390`). Older
claims used (`older-claims.tsv`): `AI-373`, `AI-394`, `AI-544`, `AI-659`, `AI-1112`, `MOVE-ALT-018`, `MOVE-ALT-019`,
`MOVE-157`, `MOVE-182`, `MOVE-208` (the aim rule the first bullet re-derives), `AI-384`, `MOVE-171` (the `+0x98`
setter sites), `AI-1163`, `AI-882` (the relaxers that decide which cells are labelled).

- Aim. With the static count `actor+0x168` at most `ctx+0x585c8` (`cmp eax, ecx` at `L21391`, `jg L18075` at
  `L18074`) the near search loads the word `mover+0x76` (`L16397`) and kind `bl` = 1 (`L01719`). It calls
  `R0053(actor, cell x, cell y, goal word, goal high byte, 0, arg2)` (pushes `L21392..L21393`, call
  `L01908`): the static flag is 0 and the last argument is the near search's second argument, 0 from the walk
  `R0178` (`MOVE-ALT-018`). A zeroed `mover+0x76` makes the goal x 0 and goal y 0.
- Path search with goal 0, 0. It packs the goal as `(goal y << 8) + goal x` into `[esp+0x2c]` (`L21394..L21395`,
  after the fourth push at `L21396`), which is 0 here. Start equal to goal (`cmp dl, al` at `L06997`, `cmp al, cl`
  at `L21397`, `je L01951` at `L01950`) holds only for a member standing on cell 0, 0, and returns with no
  route. Otherwise, after the wave, the goal's label word is tested (`cmp word ptr [esi + ecx*2], 0xffff` at
  `L06796`, index `((0 + 0x180) << 8) + 0`). Labelled: with the static flag 0 (`test eax, eax` at `L21398`, `je
  L21399`) it extracts a route to cell 0, 0 through `R0438` (`L01942`). Unlabelled (`je L06798` at
  `L06797`): with no second actor (`L21400`, `je L16409`) it calls picker A `R0392(mover, 0, [esp+0x2c],
  8)` (`L16409..L01915`), the centre being cell 0; a zero answer (`test ax, ax` at `L21401`, `je L01951`)
  returns with no route; a nonzero answer extracts a route to it (`L01943`).
- Picker A with centre 0 and bound 8 scans rings 1 to 7 and returns the least-labelled cell of the first ring holding a
  label, else 0 (`MOVE-ALT-019`, `MOVE-157`). With no bounds test and the 0xffff mask (`AI-394`), its probes around
  cell 0 are the in-map cells with x and y in 0..7 and aliased cells: x = 256 - r reads row y + i - 1 (row 255 for
  y + i = 0), and y - r reads rows 249 to 255.
- Flags on return. After the call the near search stores `mover+0x98` = 1 when the dynamic count `actor+0x184` is 0
  and the kind is 1 (`cmp eax, edx` at `L01718`, `jne L18080`; `cmp bl, 1` at `L21402`, `jne L18080`; store at
  `L00162`). Its body up to `ret 8` has no other store to `mover+0x98` and none to `mover+0x90` or `mover+0x76`, so
  `mover+0x90` keeps its entry value, 0 on the passes `AI-659` and `AI-1112` describe.

Outcome. For a member whose path-search wave labels no cell within Chebyshev distance 7 of cell 0, 0 (and no aliased
cell), picker A returns 0 and no route is built; on return `mover+0x98` = 1 when `actor+0x184` is 0 (the dynamic list
empty on entry is the walk's first entry condition, `AI-373`), and `+0x90` is not written by the near search or the
path-search listing, so it keeps its entry value 0. When the wave labels cell 0, 0 or a cell of rings 1..7,
the member gets a route to that cell, near the map corner, and `mover+0x98` stays unwritten by this call.

**Confidence.** High for the instructions, branches and stores cited, read from committed listings. Medium for the
outcome: which cells near 0, 0 and which aliased cells carry a label in a given map and wave (the plane's state outside
the map is not read here), and the dynamic list's count on entry when the walk enters through its `mover+0x78` bound.

**Unknown.** Settle with the original: on map 1, refuse a Move for a member centred on a claimed cell as in
`AI-1112`; after the claim release, log `mover+0x76`, `mover+0x98`, `mover+0x90`, `actor+0x184` and the cell the
route ends at on the next two near searches.

**Amends.** `AI-1112`: its Unknown "the near search aimed at `mover+0x76` = 0" is answered statically above (an
Amended line there). **Extends.** `AI-373`, `AI-394`, `MOVE-ALT-018`, `MOVE-208`.

## Spell-26 relocation return and the blocked-cell verdict's inputs (EXP-0701)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-304 | `R0059` (R0059) called as (actor, 0, -1) after the kind-0x1a relocation walks the player list, recursing per accepted player, and returns 0; its own stores reach only its frame and the record `L00126`. | High / Medium | ● active | [EXP-0701](../experiments/EXP-0701-rom1-div-fresh3-d/) |
| MOVE-305 | `R0402` waits only for an A of footprint side 1, Player word `+0x28` 0 and `Mover+0x80` not C, before a B with pending 1 or 4; its fallback list is the 3x3 block's bit-5 cells with a record; a refused walk waits for the Move reissue. | Medium | ● active (amended) | [EXP-0701](../experiments/EXP-0701-rom1-div-fresh3-d/), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |

### MOVE-304

Listings `experiments/EXP-0701-rom1-div-fresh3-d/evidence/n1/listings/w-R0059-0.txt` to `w-R0059-2.txt` (the chain
`R0059..L20573`), `evidence/n1/rets.tsv`, `evidence/n3/listings/w-R2131-0.txt`; counts in
`evidence/derived/d1-counts.tsv`. Root: EN `rom.exe`, SHA-256
`942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` (`evidence/n1/input.json`); the RU `rom.exe` is
the same image (`rom_exe_ru_equals_en` 1), so EN/RU agreement is not a second witness. Older claims used
(`older-claims.tsv`): `MOVE-129`; `SAV-1390` (an older read of the same zero-recipient walk of `[L00380]` and the
recursion per accepted player, `L17295..L17296`); `VIDEO-104`, `FAME-023` and `HERO-215`, which name the same
routine in other uses (`VIDEO-104` counts 51 call sites and does not exclude computed callers).

- Argument vector. The arguments (actor, 0, -1) are `MOVE-129`'s read of the caller `R0039`; the caller is not in
  this experiment's committed listings.
- Target zero. `cmp dword ptr [ebp + 0xc], 0` at `L21499` and `jne L16252` at `L21500`: with a zero second
  argument the routine takes the list walk and never reaches the code at `L16252` that stages the record `L00126`.
- The walk. It loads the list head through `R2075` on `[L00380]` (`L17295..L21501`) and stops when the node
  word is zero (`cmp dword ptr [ebp - 8], 0` at `L21502`, `je L21503` at `L21504`). A node passes when
  `L09285(node)` is nonzero (`L03229`, `jne L21505` at `L03230`) or the node equals `[arg1 + 0x14]`
  (`cmp ecx, dword ptr [eax + 0x14]` at `L03840`, `jne L21506` at `L03232`); a passing node gets the recursive
  call `R0059(arg1, node, arg3)` at `L03228`. The next node comes from `R2216` (`L21507`, stored at
  `L21508`).
- Return. The exit `jmp L21509` at `L21503` reaches `mov esp, ebp`, `pop ebp`, `ret 0xc` (`L21509..L21510`),
  the only return in `R0059..L20573` (`n1_rets_R0059_L20573` 1). No instruction between the zero test and
  the return writes eax, so eax holds the zero node word that ended the walk: the call returns 0.
- Stores. In the three windows every store through a general register goes through `[ebp - 4]`, which holds
  `L00126` from `L16252`; the target-zero path writes only its frame (`[ebp - 8]`, `[ebp - 0x20]`). The mover
  pointer is loaded three times, on the target path: at `L21456` it is passed to `R2131`, which reads one byte and
  returns (`R2131..L21511`); at `L21457` and `L21458` the byte and word at mover `+6` are read.
- Relocation outcome, composed with `MOVE-129`. The caller `R0039` does not test this return (`MOVE-129`), so the
  kind-0x1a relocation's result does not depend on it: after a centred arrival on a cell whose payload kind at `+0x2c`
  is 0x1a, and when both `R0048` checks pass, the unit's Position is the destination cell from bytes `+0x30`/`+0x31`
  with both fractions 0x80, then `R0050`, the reset `R0044` and this call run (`MOVE-129`).

**Confidence.** High for the target-zero path, the single return and its value 0, and for the stores of the routine's
own instructions. Medium that the call leaves the actor unchanged: the recursive target-path calls reach callees not
read here (`R0217`, `R0669`, `R0670`, `R0627`, `R0623`, `R0881`, `R2231`, `L03694`,
`R0676`, `L08644` and others). Medium for the end cell, at `MOVE-129`'s grade for the player-visible relocation.

**Unknown.** Whether `Cross.ALM` holds a cell of payload kind 0x1a and its destination bytes: no map data is read here.
Settle with the original: EN `rom.exe`, load `Cross.ALM`, walk a unit onto such a cell and log Position, the cell word
and `ord+0x08` before and after the centred arrival; or decode the cell payloads of `Cross.ALM` statically.

**Amends.** `MOVE-129`: its untraced `R0059` is read on the zero-recipient path of the call; it walks the player
list (`SAV-1390`) and returns 0 (an Amended line there). **Extends.** `SAV-1390`.

### MOVE-305

Composed from published bodies; no new window. Older claims used: `MOVE-132` (the verdict body), `AI-336` and
`AI-571` (`R0020` read whole), `MOVE-130` (the walk's wait branch), `AI-911`, `AI-529` and `AI-645` (the setters of
pending 1 and 4), `AI-383`, `AI-1113` and `AI-633` (the Player word `+0x28`), `AI-1221`, `AI-1092`, `AI-1114` (the
reissue and its cadence).

- The participant word. `R0402(A, C)` returns 0 unless A's virtual footprint side is 1, A's Player word `+0x28` is
  0 and A's `Mover+0x80` differs from C (`MOVE-132`). The word is 0 for a participant made by the factory and for a
  map-authored Player holding 0 (`AI-633`, Medium per origin); the page reading 'human' rests on `AI-1113` and
  `AI-633` at Medium. So only a unit whose Player word `+0x28` is 0 (a participant made by the factory or a
  map-authored 0, `AI-633` Medium) can wait; for a unit of a Player with the word set the verdict is 0 and the walk
  takes the near search (`MOVE-130`). The meaning is taken from those cards, not re-read.
- Pending codes. For a centred direct ground occupant B the verdict is 2 only when B's pending order is 1 or 4 and A's queued cell `ord+0x0a` differs from C (`MOVE-132`). Pending 1 is a walk to the cell in `ord+0x0a` (the
  state 2 arm, `AI-645`; the patrol arm, `AI-530`); pending 4 is the approach to a target beyond `ord+0x70`, stored by
  `R0138` and `R0139` with the target in `ord+0x18` (`AI-911`, `AI-529`). A centred B about to walk blocks; a
  centred B with any other pending order does not.
- The fallback list. With no direct occupant, `R0020(world, C, 1)` clears the list at manager `+0x5400c`, tests the
  centre C, then the eight cells of ring 1 in the order `(+1,-1)`, `(-1,-1)`, `(+1,0)`, `(-1,0)`, `(0,+1)`, `(0,-1)`,
  `(+1,+1)`, `(-1,+1)`; a cell enters when `R0034` finds bit 5 (`0x20`) of the static plane byte, through
  `R0035` and the append `R0032` (`AI-336`, `AI-571`, both read whole), so the list is the bit-5 cells with a
  record. The verdict is 2 when a listed actor is
  off centre with source cell Mover `+0x70` equal to C (`MOVE-132`): an actor still leaving C blocks it.
- Retry. A nonzero verdict takes the wait branch: unequal facing turns and stores pending 0x0a, equal facing stores
  pending 0 (`MOVE-130`). The read bodies retry nothing themselves; the Move is reissued by the AI call of the
  command state (`AI-1221`): the group pass runs once per 16 counter values (`AI-1092`); the actor's AI call is at its
  slot in that pass (`AI-1114`); both Medium. No abandonment count is read (`MOVE-130`).

**Confidence.** Medium: a composition of High / Medium cards. The bit-5 meaning rests on `R0034`, not read whole
(`AI-336`); the Player word's meaning is taken from other cards; the reissue cadence is `AI-1092`'s Medium.

**Unknown.** Other changes to the latch or group order during a prolonged block. Q2 specifies the trace.

**Amends.** `MOVE-132`: its Unknown "every list admitted by the unread fallback tail" is answered by `AI-336` and
`AI-571`, which read `R0020` whole (an Amended line there). **Extends.** `MOVE-130`.

**Amended.** EXP-0807. Medium. No fixed wait count in the examined order-4 loop. With no arrival latch and the same order, R0154 writes pending 1 and the same goal again after the wait clears pending or requests a turn.

## Teardown callees after the footprint release (EXP-0704)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-309 | Of the four teardown callees `MOVE-095` names (`L07144..L04740`) none is passed the cell, a cell-record slot or the claim directly (item and container; Shield removal gets the actor); an empty hand slot skips its pair. | High / Medium | ● active (amended) | [EXP-0704](../experiments/EXP-0704-rom1-magic-1/) |

### MOVE-309

Listings `experiments/EXP-0704-rom1-magic-1/evidence/n1/listings/w-R0852.txt` (Shield removal `R0852` to its
`ret 4` at `L21806`) and the committed teardown listing `experiments/EXP-0385-dying-and-crossing-tick/evidence/teardown-R0208-body.txt`
(`L21807..L04740`). Root: EN `rom.exe`, SHA-256
`942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` (`evidence/n1/input.json`); EN and RU are one image,
so EN/RU agreement is not a second witness. Older claims used: `MOVE-095`, `MOVE-096`, `ITEM-162`, `ITEM-CORPSE-034`,
`ITEM-256`, `ITEM-CONT-004`, `AI-559`, `ITEM-EQUIP-006`, `HERO-251`, `HERO-EQUIP-017`, `HERO-170`, `HERO-171`,
`ITEM-EFFDISP-075`.

- Arguments. After the release call `L07142` and the recentre `R0866` (`L07144`), the teardown tests
  `cmp dword ptr [actor+0x78], 0` / `je L21808` (`L17184`, `L21809`); a non-zero shield goes to the actor's
  `vt+0x40` (`L07178`) and its return to `R0929` with `this` = `[actor+0x7c]` (`L21810`). Then
  `cmp dword ptr [actor+0x74], 0` / `je L04626` (`L21811`, `L04742`); `R0476(0xf)` on `[[actor+0x74]+0x3c]+8`
  (`L21812`) and `cmp dword ptr [eax], 0` / `je L04626` (`L04765`, `L04743`); a non-zero entry sends the weapon
  to `vt+0x40` (`L07179`) and its return to `R0929` on `[actor+0x7c]` (`L17185`). No argument of the four calls
  is the packed cell, a cell-record pointer or the plane; the four calls pass the shield or weapon item, the container
  `[actor+0x7c]` (to `R0929`) and, to Shield removal, the actor (below), which holds `+0xa6`.
- Empty hand slot. A zero `+0x78` skips the shield pair and a zero `+0x74` skips the weapon pair; the callees are not
  entered.
- `vt+0x40`. The Unit wrapper `R0932` and the Human/Humanoid wrapper `R0934` return 0 for a null item and
  forward a non-null item to its `vt+0x3c`; the Unit wrapper then calls the actor's `vt+0x54` (`ITEM-162`), whose Unit
  target only returns (`ITEM-EQUIP-006`). Weapon removal `R0853` has no slot-identity test and stores 0 at
  `actor+0x74` (`ITEM-162`).
- Shield removal `R0852` (`this` = the shield, stack argument = the actor) calls `R0451(actor, -shield word +0x4a)`
  (`L17280`), `R0847` on `actor+0xfe` and on `actor+0xbe` with `shield+0x50` (`L21813`, `L21814`) and
  `R0854(actor)` on the shield (`L21815`), ORs `0x0c00` into `actor+0x150` (`L21816`, `L17169`) and stores
  0 at `actor+0x78` (`L21817`). It holds no compare of the shield with `actor+0x78` and no test of the slot: a shield
  that is not the one in `+0x78` takes the same path. The removal reads its actor from its stack argument (`[ebp+8]`,
  `L21818`, `L21819`) and reads and writes `actor+0xfe`, `+0xbe`, `+0x150` and `+0x78`; it is not passed the cell,
  a cell-record slot or the claim directly.
- `R0929` forwards to `R0930`, which returns before storing for item 0 and otherwise merges or inserts into the
  container (`ITEM-CORPSE-034`, `ITEM-256`, `ITEM-CONT-004`). `R0476(i)` returns `[this+4] + 4*i` through
  `L09150` with no bound test and stores nothing (`AI-559`).

So the cell state `MOVE-095` leaves after an early release (a slot empty or holding another unit, the claim bits set)
is not an input of these four calls at depth 1.

**Confidence.** High for the teardown's arguments, guards and branches (named instructions of a committed listing) and
for the Shield removal body (read whole). Medium for "not an input" beyond depth 1: the callees `R0451` (read by `HERO-251`, not here), `R0847` (named by `HERO-EQUIP-017`, `HERO-171`) and
`R0854` (`HERO-251`, `ITEM-EFFDISP-075`; `HERO-170`: no LOAD body calls the removal), the item's other `vt+0x3c` targets and the per-class actor `vt+0x40` targets beyond the two wrappers
`ITEM-162` binds are not read here, nor the teardown's callees from `L04627` on (`vt+0x44`, `R0996`, `R0943`,
`R0747`, `R0403`, three `R0476`, `R0861`).

**Unknown.** Whether a removal callee reaches the cell record or the plane. Settle with the original: kill a unit whose
footprint release ends early (`MOVE-095`) while it wears a shield and a weapon, and record its cell's slots, the plane
byte and the container `+0x7c` before and after the teardown.

**Amends.** `MOVE-095`: its Unknown on the four teardown callees is answered at depth 1 (an Amended line there);
`ITEM-162`: its Unknown on non-Weapon overrides is answered for Shield removal, which has no slot-identity test either
(an Amended line there). **Extends.** `MOVE-096`.

**Amended.** By `MOVE-332`: the teardown from `L04740` to its return is read; none of its direct calls is a cell,
slot, claim or plane writer named here, and its unread-callee clause narrows to depth 1 of those calls.

## World-map click during travel and route progress (EXP-0707)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-318 | During a click-started route a click on any scroll, the destination's too, gets −1 from the hit test and calls R1948 (Medium outside L13700..L13701); progress ≠ 0 sets +0x120 = +0xdc+1 and +0x128 = Cross count+1; no route write. | High / Medium | ● active | [EXP-0707](../experiments/EXP-0707-rom1-magic-4/) |
| MOVE-319 | Route progress `+0x120`: init `L13702` stores 0; paint adds 8 and stores 0 at arrival; the miss routine stores count+1. The click `R1945` and enter store none in `L13700..L13701`. | High / Medium | ● active | [EXP-0707](../experiments/EXP-0707-rom1-magic-4/) |

### MOVE-318

Listings `evidence/n3/listings/w-R1945.txt`, `w-R1948.txt`; table `evidence/n2/tables.tsv` (`vt L11605` slot 21,
`+0x54` = `R1945`). Older claims: `TOWN-528`, `TOWN-121`, `TOWN-120` (`older-claims.tsv`).

- Click. `R1945`, the handler in slot `+0x54` (it tests no mouse button), calls the hit test `R1946` with the click point (`L13711`). `L21986 cmp eax, -1` /
  `je L21987`: on −1 it calls `R1948` (`L21604`) and returns 1. Otherwise it sets the entry's `+0x48` to 1
  (`L13712`), dispatches the entry id through `R0785`, stores the destination `+0x100/+0x104` from the MapPoint
  table `+0xc4` and calls the route builder `R1947` (`L11604`).
- Hit test. `TOWN-528` (High) reads `R1946`: it returns −1 at once, writing no field, when any entry's `+0x48` is
  nonzero. A click that starts a route sets that word (`L13712`), so every later click before enter misses in the swept window `L13700..L13701` (Medium outside it), inside the destination's scroll as elsewhere.
- Miss routine. `R1948`: `L21988 test eax, eax` on `+0x120` / `je L21989` returns with no write when progress
  is 0; otherwise `+0x120` = `+0xdc` + 1 (`L21990`) and `+0x128` = `[[+0x7c]+4]` + 1 (`L13737`). The next paint's
  arrival test then passes (`MOVE-319`): it copies the destination to the current point and clears the route.

**Confidence.** High for the click branches, the miss routine and the hit test's early return: listed instructions
and `TOWN-528`'s read. Medium for "every later click": writers of entry `+0x48` outside `L13700..L13701` are
`TOWN-528`'s Unknown. A click before the first paint of the route, while progress is still 0, does nothing. Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`, `rom_exe_ru_equals_en`), which is not a second witness.

**Unknown.** Settle with the original: start travel to a mission, click inside that mission's scroll during travel,
and record `+0x120`, `+0x128`, `+0x100/+0x104` and the arrival paint.

**Amends.** None. **Extends.** `TOWN-528`, `TOWN-121`.

### MOVE-319

Listings `evidence/n3/listings/w-L13702.txt`, `w-R1530-0.txt`, `w-R1948.txt`, `w-R1945.txt`; stores
`evidence/n2/dispstores.tsv`; counts `evidence/derived/d1-counts.tsv`. Older claims: `TOWN-120`, `TOWN-121`,
`TOWN-528` (`older-claims.tsv`).

- Stores. Displacement-0x120 stores in `L13700..L13701` are four (`d1-counts.tsv`): `L21991` in the init
  `L13702` stores `edi`, zeroed at `L21992` (`xor edi, edi`); paint `L21993` stores `+0x120` + 8
  (`L21994..L21993`); paint `L21995` stores 0; `L21990` in the miss routine stores `+0xdc` + 1. The click
  `R1945` holds none (read whole), nor does the enter routine `R1409` or the route builder `R1947`, which lie
  in the zone.
- Paint. With route count `+0xdc` zero the route block is skipped (`L13729 je L21996`). Arrival needs
  `+0x120 > +0xdc` (`L21997 cmp`, `jle L21996`) and `+0x128 > [[+0x7c]+4] + 1` (`L21998 cmp`, `jle`); then the
  destination is copied to the current point (`L13718`, `L13719`), `+0x120` = 0 (`L21995`) and the route is
  cleared through `R1961` on `+0xd4`.
- So progress is 0 after construction and after every arrival; world-map entry does not write it, and a click that
  starts a route does not zero it: a route started at progress 0 advances from 0.

**Confidence.** High for the four stores and the paint tests: listed instructions. Medium that no other code writes
`+0x120` of this view: 19 displacement-0x120 stores outside the zone are not classified, and the sweep does not see a
bulk copy. Medium for the value at entry when a route was left mid-way: the view is then entered with the old
progress, which needs a leave during travel that was not read. Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`, `rom_exe_ru_equals_en`), which is not a second witness.

**Unknown.** Settle with the original: enter the world map, read `+0x120` before the first click, after the click and
after arrival.

**Amends.** None. **Extends.** `TOWN-120`, `TOWN-121`, `TOWN-528`.

## Mover turn byte from a negative derived speed (EXP-0708)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-321 | From fold call `L03969` to mover-byte copy `L03931` the Human derive stores only `+0x94`, `+0x9a`, `+0xa0` and calls nothing; byte copied is low 8 bits of the signed speed word (speed −n, 1 ≤ n ≤ 256, gives 256 − n), wrap, no clamp. | High / Medium | ● active | [EXP-0708](../experiments/EXP-0708-rom1-magic-5/) |

### MOVE-321

Listing `evidence/n2/listings/w-L03969.txt` (78 instructions, `L03969..L06975`; the window ends before the derive
returns, so its stores are the window's list); counts `evidence/derived/d1-counts.tsv`. Older claims: `MOVE-RATE-053`,
`SAV-1116`, `MAGIC-476`, `MOVE-106`, `HERO-SPEED-008` (`older-claims.tsv`).

- Window stores, all on the receiver `[ebp-0x14]`: `+0x94` = min(`+0x94`, `+0x96`) (`cmp ecx, eax` at `L22044`,
  `jge L22045` at `L22046`, store `L22047`); `+0x9a` = min(`+0x9a`, `+0x9c`), or 0 when that minimum is negative
  (`test eax, eax` at `L22048`, `jge L22049` at `L22050`, store `L14721`); `+0xa0` = `+0x9c` × `[[+0x14]+0x58]`
  / 100 when `+0x14` is nonzero (`cmp dword ptr [eax + 0x14], 0` at `L22051`, `je L22052` at `L22053`, store
  `L03907`), else `+0x9c` (`L18533`).
- Copy: `ecx` = `[actor+0x154]` (`L12999`), `al` = byte `[actor+0x8c]` (`L03931`), byte `[ecx+0xa]` = `al`
  (`L03932`). Between the fold call and `L03931` the window holds no store to `+0x8c` and no call
  (`d1-counts.tsv`: 0 and 0).
- Composed with `MOVE-RATE-053` (High) and `SAV-1116`: the fold `R0840` adds modifier `+0xd8` into the speed word
  `+0x8c` and, when the sum is negative, zeroes `+0xd8` and leaves the negative word. The byte copied is therefore the
  low 8 bits of the signed word: speed −n gives 256 − n for n from 1 to 256 and the low byte of the signed word for
  other n (n = 257 gives 1). No clamp to 0 or to
  the table rate runs between the fold and the copy. The next derive starts from a zero modifier.

**Confidence.** High for the window's stores, branches and the copy, read as instructions. The negative branch is
`MOVE-RATE-053`'s (High). Medium that a Human reaches a negative sum in play (the inputs are Reaction, load and the
kind-17 speed effects of `MAGIC-476`; their in-play ranges are not read). Stores after `L06975` are not in this
window; `MOVE-RATE-053` read the whole derive. Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256
(`d1-counts.tsv`, `rom_exe_ru_equals_en`), which is not a second witness.

**Unknown.** Settle with the original: give a hero speed effects whose sum is below minus the derived speed, then
record `+0x8c`, `+0xd8` and the mover byte `+0xa` after the next derive.

**Amends.** None. **Extends.** `MOVE-RATE-053`, `SAV-1116`, `MAGIC-476`, `MOVE-106`, `HERO-SPEED-008`.

## Sack cell-record slot and identity at the first SAVE (EXP-0714)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-338 | SAVE writes each cell record key and 52-byte payload raw (`R1521`): a Sack slot `+0x10` is saved as its live address, world-made or authored; id `+0x04` is the lowest free bitmap bit at the Sack creation, if not loaded from a save. | High / Medium | ● active (amended) | [EXP-0714](../experiments/EXP-0714-rom1-ai-2/EXP-0714.md) |

### MOVE-338

Listing `evidence/n3/listings/w-R1521.txt` (`R1521..L22265`, 148 instructions, whole), `evidence/n3/windows.tsv`;
rel32 sites of `R1521` in `evidence/n3/callers.tsv` (0: the serializer is a virtual slot, `SAV-CELLREC-017`).
Older claims used: `SAV-CELLREC-017`, `ITEM-295`, `SAV-SACKENTRY-590`, `SAV-CELLLOAD-112`, `SAV-1371`
(`older-claims.tsv`).

- Store arm. `L22266..L22267` tests bit 0 of the archive's `+0x14` (`not eax`, `test al, 1`, `je L22268`: the
  set bit goes to the load arm). The store arm writes the map count `[ebp + 0xc]` (`L08324`, `L22269`), then for
  each bucket `[ebp + 4][edi * 4]` (`edi` < `[ebp + 8]`) and each node along `[esi]`: `push 2`, `push esi + 8`,
  `call R0271` (`L08338..L22270`), then `push 0x34`, `push esi + 0xc`, `call R0271`
  (`L08339..L22271`). No instruction between the node load and the two calls reads or changes the payload.
- Slot. Registration `R0938` stores the Sack pointer at payload `+0x10` (`ITEM-295`, `SAV-SACKENTRY-590`), the
  node's bytes `+0x1c..+0x1f`, so the saved slot is the Sack's address in the saving process. LOAD reads the payload
  back the same width and a later all-cell pass repairs the live pointers (`SAV-CELLLOAD-112`).
- Origins. A Sack made in play and a Sack built from the map at mission start reach the same constructor and the same
  registration (`ITEM-295`); the slot rule is the same for both.
- Identity. The Sack constructor stores the id `R0936` returns at `+0x04` (`L04623..L20318`, `ITEM-295`), the
  lowest clear bit of the runtime-id bitmap at creation; LOAD marks saved ids and a Sack's `CreateObject` first takes the
  lowest clear bit before its `Serialize` replaces it (`SAV-1371`). At the first SAVE an authored Sack therefore
  carries the bit free when the map built it, a world-made Sack the bit free when play built it.

**Confidence.** Medium for the store arm's raw writes: `R0271` is taken to be the archive write from the arm's
direction test, its body is not read. High for the registration store (`SAV-SACKENTRY-590`). Medium for the
composition: the Sack's serialized id is `ITEM-295`'s Medium; the numeric address and id of a given Sack depend on the run.

**Unknown.** Settle with the original: SAVE once after a mission start with an authored Sack, drop a Sack in play,
SAVE again, and compare each cell record's slot `+0x10` with the Sack's address in a memory dump and each Sack's
head id word.

**Amends.** None. **Extends.** `SAV-CELLREC-017` (the store arm writes the payload unchanged), `ITEM-295`. Root: EN
`rom.exe`; RU/EN identity in `evidence/derived/d1-counts.tsv`.

**Amended.** `MOVE-436` gives the slot and ids before a SAVE and after a LOAD.

## Teardown tail and an early release (EXP-0713)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-332 | Direct calls of the teardown from `L04740` to its `ret` include no cell, slot, claim, plane or list routine; no instruction names either manager global; callees unread, so claim bits and later slots staying set is Medium. | High / Medium | ● active | [EXP-0713](../experiments/EXP-0713-rom1-ai-1/EXP-0713.md) |

### MOVE-332

Listing `evidence/n1/listings/w-L04740.txt` (`L04740..L22200`, 225 instructions, ends at `ret`; `evidence/n1/windows.tsv`);
rel32 census `evidence/n1/callers.tsv`. Older claims used: `MOVE-095`, `MOVE-309`, `MOVE-089`, `MOVE-096`, `MAGIC-251`
(`older-claims.tsv`).

- Direct calls of the tail, in order: `vt+0x44` of the actor (`L04627`), `R0996`, `R0943`, `R0747`, `R0403`,
  `R0476` (three), `R0861` (two), `R2237`, `R0871`, `R0747`, `R0403`, `R2233`, `L08206`,
  `R0674`, `vt+0x38` of a list entry (`L22272`), `R2312`, `R2265`, `L08207`, `R0059`, `L12802`,
  `R0623`, and the timed decay `R0867` (`L04404`). None is the release `R0865`, the cell release `R0057`,
  the occupy `R0458`, the claim clears `R0046` and `R1332`, the plane rewrite `R0453`, the on-map removal
  `R0121` or the list unlink `R1133`.
- No instruction of the tail names the cell manager global `L04624`, the on-map list global `L00240`, `+0xa6` or
  `0x20000`. Its stores outside its own frame are `+0x7c` of the actor (`L17577`, `L22273`), word `+0x42` = 1 of
  a list entry (`L18600`), `+0x54` of the owner (`L22274`), word `+0x94` = -50 (`L16827`) and byte `+0x3c` = 2
  of the owner (`L17252`).
- The decay `R0867` holds no call to `R1133` (`MAGIC-251`); its body was not read here.

The direct calls of the teardown from `L04740` to its `ret` include no cell, slot, claim, plane or on-map-list
routine and no instruction names either manager global; callees and virtual targets unread, so that the claim bits
and later slots stay set is Medium. Composed with `MOVE-095` (the release returns before the claim clear when a slot
is empty) and `MOVE-309` (the calls from `L07144` to `L04740`), the slots of the cells after the empty one keep
what they held, a stale pointer to the body among the possible values (`MOVE-095`), at that Medium.

**Confidence.** High for the call list and the absent globals and fields in the tail (the listed window to its `ret`).
Medium for "no later writer": the callees above were not read at depth 1, a virtual target may reach the cell
manager through a pointer, and the claim-bit reading composes `MOVE-095` (Medium).

**Unknown.** Whether a callee at depth 1 or later reaches the cell record. Settle with the original: kill a unit whose
release ends early on an empty slot (`MOVE-095`), then record its cells' slot words and plane bytes after the
teardown and after the decay reaches -600.

**Amends.** `MOVE-309`: its unread-callee clause for the calls from `L04627` on is narrowed to depth 1 (an Amended
line there). **Extends.** `MOVE-095`, `MOVE-096`. Root: EN `rom.exe`; the RU image has the same SHA-256.

## Radius-zero fit test, the Ghost's mask and a size-2 walker's blocked next cell (EXP-0721)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-394 | ROM1 radius-0 placement `R1145` admits a cell only when `R1287` finds no footprint cell whose dynamic (`+0x20000`) or static (`+0x10000`) byte shares a bit with mover mask `+5`; a Ghost (domain 2) gets 0x44, missing flyer bit 0x80. | High / Medium | ● active | [EXP-0721](../experiments/EXP-0721-rom1-ai-3/EXP-0721.md) |
| MOVE-395 | ROM1 walk `R0178` tests each n by n footprint cell at an adjacent next waypoint on the dynamic plane; for a size-2 walker `R0402` returns 0 at once, so a hit anywhere, far corner included, re-runs search `R0055` (not read here). | High / Medium | ● active (amended) | [EXP-0721](../experiments/EXP-0721-rom1-ai-3/EXP-0721.md) |

### MOVE-394

Windows `evidence/nav/r1-rom1/q3-win-R1145.txt`, `q3-win-R1287.txt`, `q3-win-R0471.txt`; Data.bin rows
`evidence/data/class-rates-ru.csv` (`tools/movespeed -mode classes`, RU with EN compared: 0 differing rows of 333).

- `R1145` calls `R1287(actor)` on the grid `[L04624]` for each attempt (`L22471`); with radius 0 both
  attempts test the placement cell (`MOVE-120`).
- `R1287` takes the footprint side from `vt+0x1c` and the cell from Position word `+2`. Loop one tests
  `test byte [grid + 0x20000 + (y+j)*256 + (x+i)], mask` (`L20368`), loop two the same at `+0x10000` (`L20370`),
  with `mask = byte [[actor+0x154]+5]`; any nonzero result jumps to `L20375`, a clear square returns 1
  (`L20377`). No layer, slot or occupant identity is read.
- `R0471` stores the mask from the domain `vt+0x20`: 1 → 0x41, 2 → 0x44, 3 → 0x82 (`L06846`, `L06847`,
  `L06848`); another value leaves it.
- The four Ghost rows and the four Bee rows carry movementType 2 on both roots; Bat_Sonic and Dragon carry 3.
- Bit meanings are `TERR-CELLREC-146`'s: dynamic bit 6 is set by an occupant in slot `+0x04` (domains 1 and 2), bit 7
  by one in slot `+0x08` (domain 3); static bit 2 marks a structure and bit 0 ground blocking. So a Ghost's fit fails on
  a cell holding a ground or domain-2 occupant (bit 6) or a structure (bit 2) and passes over a flyer (bit 7) and
  ground-only blocking (bit 0).

**Confidence.** High for the test, the planes, the mask values and the data rows. Medium for the bit meanings, which
are cited from `TERR-CELLREC-146` (High / Medium) and not re-read in the recompute `R0453`.

**Unknown.** Settle with the original: cast Control Spirit on a corpse under a flying unit and on one beside a tree,
and record whether the Ghost appears.

**Extends.** `MOVE-120`, `MAGIC-539`.

### MOVE-395

Windows `evidence/nav/r1-rom1/q5-win-R0178.txt` (to `L02021`), `evidence/nav/r4-rom1/q2-win-L02021.txt`,
`evidence/nav/r1-rom1/q5-win-R0402.txt`.

- The test runs when a dynamic route is due (`MOVE-WAIT-008`). The waypoint cell word is node `+8` of
  `[actor+0x160]`; when its Chebyshev distance from the current cell is not 1 the cell becomes 0 (`L22472`..
  `L22473`).
- Footprint test `L22474`..`L22475`: side n from `vt+0x1c`, each of the n by n cells
  `[grid + 0x20000 + (y+j)*256 + (x+i)]` against mover mask `+5`; the first hit calls `R0402(actor, cell)`
  (`L18840`).
- `R0402` returns 0 when `vt+0x1c` is not 1 (`L18844 cmp al, 1`, `L22476 xor al, al`), when the owner's `+0x28`
  is nonzero, and when `mover+0x80` equals the cell.
- A nonzero verdict turns toward the cell and stores pending 0xa (`L01934`, `L13340`), then returns
  (`L16415 jne L07004`). A zero verdict, or no hit, calls `R0055` (`L01717`) and then the transit start
  `R0054` (`L06899`).
- The step's occupy refusal is ignored (`AI-387`) and the occupy stops at the first taken cell (`MOVE-121`), so no
  retry, turn, wait or detour follows from it.

**Confidence.** High for the test, the size gate and the branches, read as instructions. Medium that no other route
re-tests the far corner before the step: the transit start tests no plane (`MOVE-WAIT-008`), and `R0055` was not
read here.

**Unknown.** Settle with the original: route a size-2 unit past a unit standing on its next footprint's far corner;
log each `R0178` pass, `R0402`'s return and the cells entered.

**Extends.** `MOVE-WAIT-008`, `AI-887`.

**Amended.** `MOVE-438` observes the footprint test on size-2 walkers.

## Own-cell walk goal, script removal and placement, area costs in a sub-tick (EXP-0724)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-424 | ROM1 centred actor, walk goal its own cell, failure flag clear: neither search runs, both route lists and `ord+0x08` = 1 stay, action becomes 1, and `mover+9` becomes 0xff when `mover+0x74` holds another goal. | High | ● active | [EXP-0724](../experiments/EXP-0724-rom1-ai-6/EXP-0724.md) |
| MOVE-425 | ROM1 script off-map and placement arms both walk the covered cells and write each occupant slot up to the first refusing cell: `R0121` zeroes through `R0865`; `R0123` and `R0122` store the actor through `R1145`. | High / Medium | ● active | [EXP-0724](../experiments/EXP-0724-rom1-ai-6/EXP-0724.md) |
| MOVE-426 | ROM1 sub-tick `R0193` runs the area-effect step before the actor walk; laying or removing a layer re-derives the cost byte at once, and a domain-1 transit started later in that sub-tick reads it, divided by 4 while a layer stands. | High / Medium | ● active | [EXP-0724](../experiments/EXP-0724-rom1-ai-6/EXP-0724.md) |

### MOVE-424

Windows `evidence/nav/r2-rom1/q2-win-L00548.txt`, `q2-win-L22692.txt`, `evidence/nav/r1-rom1/q3-win-R0178.txt`,
`evidence/nav/r3-rom1/q2-win-R0040.txt`, `evidence/nav/r6-rom1/q3-win-L00010.txt`; table
`evidence/nav/r3-rom1/q2-dw-L00099.txt`.

- Row 1 `L07145` stores `mover+0x6c` = 1. It stores `mover+0x09` = 0xff when the word `mover+0x74` differs from the
  goal (`L22693..L05753`). It calls `R0178` with stop 0.
- With the goal equal to the word `Position+2`, `R0178` returns through `je L07004` (`AI-1510`) before its first store: `mover+0x78`, `+0x74`, `+0x76`, `+0x90`
  and `+0x98`, the static list (`actor+0x160..+0x170`) and the dynamic list (`actor+0x17c..+0x18c`) keep their values.
- Back in the row, `R0040` returns 1 for sub-cell bytes 0x80, 0x80, so the arm goes to `L17458`, stores
  `actor+0x54` = 1 and leaves by the tail. `ord+0x08` and `ord+0x09` are not stored; the next executor pass repeats the
  row while no other writer changes `ord+0x08`.
- With `mover+0x98` nonzero at entry the tail of the same pass acts (`L00010..L00011`). It clears the flag. It stores
  `ord+0x08` = 0 for policy 1 (`L00112`), 0xa (`L00113`) and every other policy but 0x17 (`L00114`), and for those
  others calls `R0004`. Policy 0x17 stores `ord+0x09` = 0xff.
- An actor between centres takes the stepper `R0039` first (`L06897..L02035`).

**Confidence.** High for the named case, `mover+0x98` = 0 at entry: each branch is read.

**Extends.** `MOVE-083`, `AI-365`, `AI-373`, `MOVE-395`.

### MOVE-425

Windows `evidence/nav/r2-rom1/q8-win-R0121.txt`, `q8-win-R0865.txt`, `q8-win-R0057.txt`,
`q8-win-R1145.txt`, `q8-win-R0050.txt`, `q8-win-R2073.txt`, `evidence/nav/r3-rom1/q8-win-L22694.txt`,
`q8-win-L04373.txt`, `evidence/nav/r6-rom1/q8-win-L22695.txt`; census `evidence/nav/r2-rom1/q8-callers.txt`.

- Executor arms in `R0262`: `L19939` calls the removal `R0121`; `L22696` calls the return `R0123`;
  `L19940` and `L22697` remove one actor and then enter a second one (`R0122`) at the first one's Position with
  radius 3. The group forms `R2073` and `R2074` call the removal and the return for every member.
- Removal. When `actor+0x4c` bit 3 is clear, `R0865` calls `R0057` for each of the n by n cells, row by row
  (`L22698..L22699`), then the bit is set and the actor unlinked. `R0057` zeroes payload `+4` for domain 1 or 2
  (`L07113`) and `+8` for domain 3 (`L07112`), whoever holds the slot, and re-derives the cell (`L07021`).
  An empty slot returns 0 (`L22695..L22700`) and ends the walk (`MOVE-089`), so the later cells keep their slots.
- Placement. `R1145` seeks a cell that passes the footprint test `R1287` and calls `R0050` (`L06653`), which
  calls `R0458` for each cell. That stores the actor in payload `+4` (`L07121`, `L14144`) or `+8`
  (`L07122`, `L14145`) and re-derives the cell. A taken slot returns 0 and ends the walk (`L02040..L22694`,
  `L02041..L22701`); cells already written keep the actor.

**Confidence.** High for the calls, the loops and the stores. Medium for "every covered cell" in play: it needs no
refusal on the way, and `MOVE-095` describes the early end.

**Extends.** `MOVE-089`, `MOVE-095`, `UNIT-REGEN-130`.

### MOVE-426

Windows `evidence/nav/r1-rom1/q12-win-R0193.txt`, `q12-win-R0426.txt`, `q12-win-R0427.txt`,
`evidence/nav/r2-rom1/q12-win-R0641.txt`, `q12-win-R0629.txt`, `q12-win-R1075.txt`, `q12-win-R1088.txt`,
`q12-win-R1087.txt`, `evidence/nav/r5-rom1/q12-win-R0453.txt`, `q12-win-R1084.txt`, `q12-win-R1077.txt`;
censuses `evidence/nav/r4-rom1/q12-callers-R1075.txt`, `evidence/nav/r5-rom1/q12-callers-R1084.txt`.

- Order in `R0193`: request drain `R0191` (`L09146`), area pass `R0426` (`L01866`), actor walk `R0427`
  (`L01867`), flush `R0611` (`L09336`). The area pass ends with `R0641` (`L03066`), which calls slot
  `+0x18` of each listed effect (`L03082`); the area vtable holds `R0629` there (`L05390`).
- Write. `R0629` lays through `R1086` when byte `+0x48` is 0 (`L05598`) and removes through `R0637` when the
  word `+0x4c` has run out (`L03058`). The helpers reach `R1075` and `R1078`, and each of those calls
  `R0453` in the same call (`L05479`, `L05480`, `L05490`). `R0453` stores the baseline in the cost byte
  and shifts it left by 2 per occupied layer slot (`L05492`, `L05493..L07044`). The bodies of `R1079`,
  `R0637` and `R1078` were not read; the call census supplies their edges.
- Read. A transit start `R0054` calls `R1088` (`L06858`), which for an actor of domain 1 reads source and
  destination cells through `R1087` (`L05500`, `L05501`); other domains read no cost (`L06862..L20813`, jumps
  `L22702` and `L06877`). With a nonzero layer count that routine divides the byte by 4, stores it back
  and returns it (`L05497..L05499`). With one layer the first read returns the baseline.
- An actor already in a transit reads no cost. An effect added in the actor walk is first stepped in the next sub-tick
  (`MAGIC-702`).

**Confidence.** High for the call order, the lay path from `R1075` on, the re-derive and the read. Medium for the
removal path (census edges) and for the composition: that the area objects are elements of the list `R0641` walks
is `MAGIC-435`'s and `MOVE-084`'s reading, and the search's own cost reads
were not followed.

**Extends.** `MOVE-084`, `MOVE-085`, `MAGIC-435`, `MAGIC-AREACOST-046`, `AI-474`, `TERR-MOVE-056`.

## Layered cost reads per step and the teardown's removal callees (EXP-0716)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-354 | The quartering cost read `R1087` has two call sites by the rel32 census, both in step-speed routine `R1088`: one reads the step's start cell, one its neighbour; `R1088`'s one caller is `L06858` in `R0054`. | High / Medium | ● active (amended) | [EXP-0716](../experiments/EXP-0716-div-research-2/EXP-0716.md), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |
| MOVE-355 | At depth 1, removal callees `R0451`, `R0847` and `R0854` hold no cell, slot, claim or plane access: the first writes `this+0x8e`/`+0x90` and may call `this` vt+0x50, the second has no call, the third calls vt+0x44 per list entry. | High / Medium | ● active (amended) | [EXP-0716](../experiments/EXP-0716-div-research-2/EXP-0716.md), [EXP-0807](../experiments/EXP-0807-gaps-fight/EXP-0807.md) |

### MOVE-354

Census `evidence/nav/p1/q4-callers-R1087.txt`, `evidence/nav/p2/q4-callers-R1088.txt`; windows
`evidence/nav/p3/q4-step-head-R1088.txt`, `evidence/nav/p2/q4-step-L22361.txt`,
`evidence/nav/p3/q4-step-tail-L22362.txt`, `evidence/nav/p4/q4-caller-L22363.txt`.

- `L05500` calls `R1087` with the cell argument `[esp+0x20]`; `L05501` calls it with `ebx`, the word
  `[world+0x58ec0+dir*4]` added to the same cell (`L06861`, `L22364`), the neighbour in the step's direction. The two
  results are averaged (`L05502`, `L05503`) into the step divisor; the result is clamped to 1..63 and stored at
  `[unit+0x154]+0xa8` (`L06878`).
- The rel32 census over `.text` finds no other call of `R1087` and one call of `R1088` (`L06858`), taken in
  `R0054` when state bytes `+0` and `+1` of `[unit+0x154]` agree after a target refresh (`L22365..L06858`).
- `MOVE-085` gives that each read of a layered cell stores the quartered byte. So one call quarters two cells, and a
  cell is quartered again by every later call that names it, as start or neighbour, before a recompute.

**Confidence.** High for the two sites, the two cells and the single caller. Medium for how often `R0054` reaches
the call per tick and per mover: its callers were not read. Medium for the absence of other callers: the census does not
search immediate operands naming `R1087` or `R1088`.

**Unknown.** Whether two such steps are admitted before the first crossing. See the cloud trace in Q1.

**Amends.** None. **Extends.** `MOVE-085`.

**Amended.** EXP-0807. The claim and release of a reserved bit alone do not refresh cost. Two admitted same-cell reads before crossing would compound (Medium). A real cell change can refresh the layer through slot release or occupation.

### MOVE-355

Windows `evidence/nav/p1/q5-r0451-R0451.txt`, `evidence/nav/p5/q5-r0451-tail-L22366.txt`,
`evidence/nav/p6/q5-r0451-end-L22367.txt`, `evidence/nav/p1/q5-r0847-R0847.txt`, `evidence/nav/p1/q5-r0854-R0854.txt`.

- `R0451` (to `ret 4` at `L22368`): adds the signed argument to word `this+0x8e`, copies it to `+0x90`, adds half of
  `[this+0x7c]+0x20` (or stores 0x7d00 when that is 0xfa00 or more), then calls `this` virtual `+0x50` when
  `+0x90 / +0x92` changed (`L08234`). No other call; every store goes through `this`.
- `R0847` (to `ret 4` at `L22369`): subtracts the argument record from `this` field by field; no call.
- `R0854` (to `ret 4` at `L22370`): walks the list at `this+0x20` with `R2233`, `L08206` and `L08207` and calls
  each entry's virtual `+0x44` with the argument (`L22371`).
- None of the three bodies names the cell manager or plane globals or a cell-record displacement.

**Confidence.** High for the three bodies. Medium for nested callbacks. The list helpers remain unread.

**Unknown.** Indirect inventory and list callees, other effect classes and the final slot state.

**Amended.** EXP-0807. The three actor tables in Q6 dispatch +0x50 to stat derives and +0x44 to a stub or inventory walk. The L02981 effect dispatches +0x44 to unapply. No direct release retry in these bodies. Medium for persistence past callbacks.

## Cell-entry callers, stored routes and the claim before a turn (rom1-ai-4)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-404 | ROM1 fires an entry trap in `R0458`, for movement domains 1 and 2, from the footprint occupy `R0050`: crossings, placement, relocation and teleporter arrival reach it whatever the order; frequency in play is Unknown. | High / Medium / Unknown | ● active (amended) | [EXP-0722](../experiments/EXP-0722-rom1-ai-4/EXP-0722.md) |
| MOVE-405 | ROM1 keeps a static route keyed by goal cell `mover+0x74` in the walk and by victim `mover+0x7c` in the pursuit, compared only when centred outside the stop distance; a crossing frees only the near list; the walk never sets `mover+0x7c`. | High / Medium | ● active (amended) | [EXP-0722](../experiments/EXP-0722-rom1-ai-4/EXP-0722.md) |
| MOVE-406 | ROM1 stepper `R0054` stores the next cell in `mover+6` and claims its footprint (0x40 domains 1 and 2, 0x80 domain 3) before the turn, testing no rival; a reset at a cell centre clears the turn and the bit outside the current footprint. | High / Medium | ● active (amended) | [EXP-0722](../experiments/EXP-0722-rom1-ai-4/EXP-0722.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### MOVE-404

Censuses `evidence/nav/r1-rom1/q5-occupy.txt`, `evidence/nav/r3-rom1/q5-steps.txt`; windows
`evidence/nav/r3-rom1/q5-R0458.txt`, `q5-548b.txt`, `q5-5441.txt`, `evidence/nav/r4-rom1/q5-R1055.txt`,
`evidence/nav/r1-rom1/q11-R0039.txt`; scan `evidence/nav/scan.txt`.

- Trigger. `R0458` takes the actor's domain. Domains 1 and 2 look up the cell record. A record byte `+0x2c` that is
  nonzero and not 0x1a builds a caster through `R1137` (`L06049`) or `R1138` (`L06050`), before the slot test.
  Domain 3 leaves for `L07119`, which holds no cast (`MOVE-088`). No order field is read.
- `R0458` has one rel32 caller, `R0050`. `R0050` has six:

  | site | routine | when |
  |---|---|---|
  | `L02042` | step `R0047` | the cell bytes change on a walk crossing |
  | `L07169` | `R0039` | arrival centred on a record of kind 0x1a moves the actor to the record's target cell |
  | `L06653` | placement `R1145` | spawn, join, party record, `.ini` group, summon, side fill, return to the map (13 call sites) |
  | `L17470` | relocation `R1055` | cast body `L16009`; script routines `L17475`, `L17476` |
  | `L17469` | `L07101` | one caller, `L17477`, in a body with no label |
  | `L07127` | unlabelled body | a second step form; no direct call into `L22539..L22540` was found |

- Orders. Crossings run from the executor: the walk `R0178` for pending rows 1 and 0xf, the pursuit `R0043` for
  rows 4, 5 and 8, and `R0039` for a step in progress (`L06938`); row names from `AI-1450`.
- LOAD: `R0414` is not among the callers found.

**Confidence.** High for the test in `R0458` and the callers listed. Medium that no other entry exists (rel32 census)
and for the row assignment, which is `AI-1450`'s.

**Unknown.** How often it happens. Run: on mission 10 break on `L06049` and `L06050` over 2 000 sub-ticks and log the
return address chain, the actor id, `ord+0x08` and the cell.

**Extends.** `MOVE-088`, `MOVE-196`.

**Amended.** `MOVE-434` gives the hits of one run of mission 10.

### MOVE-405

Windows `evidence/nav/r1-rom1/q9-R0178.txt`, `evidence/nav/r2-rom1/q9-548f70b.txt` (both `R0178` whole),
`q6-R0043.txt` (`R0043` whole), `evidence/nav/r1-rom1/q11-R0039.txt`, `q6-R0007.txt`, `q6-R0209.txt`.

- Store. The static list is at `actor+0x15c` (head `+0x160`, tail `+0x164`, count `+0x168`); its end cell is
  `mover+0x76`. The near list is at `actor+0x178` (head `+0x17c`, count `+0x184`).
- Walk. A centred pass compares `mover+0x74` with the ordered cell (`L02023`). A difference, or `mover+0x09` above
  StaticRefreshRate, runs the static search, stores `+0x74` and `+0x76` and frees the near list.
- Stop distance. Both routines return at or below the stop distance before the compare (`L18838`, `L00583`).
- Pursuit. A centred pass compares `mover+0x7c` with the victim (`L13286`). A difference frees the static list and
  forces the full search. For the same victim the list is also replaced when `mover+0x09` exceeds N/3 + 1, N the static
  count: by a full search when `mover+0x8a` is above 5, else by one node at the old `mover+0x76`
  (`L13289..L01898`, `AI-415`). A pass at the route end with the victim still on the cached cell stores
  `mover+0x7c` = 0 (`L06963..L18283`).
- Crossing. Off the cell centre both routines call `R0039` and return, so a new destination waits for the centre.
  Arrival frees the near list and the claim (`L07167..L00157`) and leaves the static list.
- Cast. The spell draw `R0209` stores order fields only. The reset `R0007`, which the player setters call
  (`MAGIC-658`), stores `mover+0x7c` = 0, so a pursuit after it searches again. It frees no list.
- Gap. `R0178` holds no access to `mover+0x7c`. A walk between two pursuits of one victim, with no reset, replaces
  the static list and `+0x76` while `+0x7c` still names the victim. The pursuit then follows the walk's list until
  `mover+0x09` exceeds N/3 + 1; if the last pursuit count `mover+0x8a` is 5 or less, that pass rebuilds one node at the
  walk's end cell and does not search.

**Confidence.** High for the keys, the compares and the lists freed, read whole. Medium for the gap in play: which
order sequences walk without a reset was not traced; and for the setter population.

**Unknown.** Run: log `mover+0x74`, `+0x76`, `+0x7c` and `actor+0x168` of a Guard member that walks to its post and then
re-engages the same victim, per sub-tick.

**Extends.** `AI-384`, `AI-413`, `AI-415`, `MOVE-205`.

**Amended.** `MOVE-435` observes the return walk and the second meeting.

### MOVE-406

Windows `evidence/nav/r1-rom1/q11-R0054.txt`, `q6-R0007.txt`, `q6-R0045.txt`, `evidence/nav/r2-rom1/q11-R0257.txt`,
`q9-R0051.txt` (the turn `R0056`), `q11-R0040.txt`, `q11-R0046.txt`, `evidence/nav/r4-rom1/q11-54af40t.txt`,
`evidence/nav/r3-rom1/q10-R0301.txt`.

- Admission. With a near node, `R0054` stores `mover+0x06` = the node's cell and `mover+0x70` = the current cell. When
  `mover+0x80` differs from `+0x06` it releases a nonzero `+0x80`, claims `+0x06` through `R0257` (which stores
  `mover+0xa6`) and copies it to `+0x80` (`L07007..L16394`).
- Turn. Only then does it compute the heading, store it in `mover+0x01` and compare it with `mover+0x00`: equal steps
  (`L06896`), different calls the turn `R0056` (`L07010`). So during the turn `+0x06`, `+0x80` and `+0xa6` all
  hold the next cell and the actor's Position is still the old cell. Later passes with the same node claim nothing.
- Size and class. `R0257` ORs the bit over the n by n square, n from `vt+0x1c`: 0x40 on four cells for a 2 by 2
  ground unit, 0x80 for a flyer. A ground unit and a flyer set different bits.
- Rivals. `R0257` has no refusing branch and returns nothing. A rival is kept off by the tests before it: the
  plane test of `R0178` and the near search. A rival that already holds a near list naming the cell sets the same
  bit again.
- Cancellation. `R0007` and the Move setter `R0301` store desired = current heading. When the actor is centred
  and `+0x80` is neither 0 nor the current cell, `R0045` clears the bit through `R0046` outside the current
  footprint and zeroes `+0x80`, `+0xa6` and `+0x76`. `+0x06` and `+0x70` keep their values. The clear does not test
  whether a rival shares the bit.

**Confidence.** High for the order of stores, the bits and the cancellation, read as instructions. Medium for the rival
case, a composition with `AI-882` and `MOVE-395`, and for domain values per class.

**Extends.** `AI-888`, `MOVE-395`.

**Amended.** `MOVE-438` observes the claim during the turn; two claims on one cell did not occur.

EXP-0809. The rival case is read to the end in `MOVE-618`: both units enter.

## Labels of an earlier near search (EXP-0749)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-440 | First game: a near search never uses earlier labels. Each search clears the whole label plane first; the step takes the first cell of the new route list, and that list is emptied at every cell centre. | High / Medium | ● active (branch candidate) | [EXP-0749](../experiments/EXP-0749-both-ai-1/EXP-0749.md) |

### MOVE-440

RU `rom.exe`. The path search `R0053` serves both the full search (argument 7 = 1) and the near search (0, from `R0055` at `L01908`).

1. **Labels.** Before the flag is tested (`L23796`), it fills all 65,536 words of the plane at world `+0x30000` with 0xffff (`L23797..L23798`) and stores 0 at the start cell. Only then does it branch to the near arm `L18122`. The one earlier exit,
   start equal to goal (`L06997..L01950`), leaves without a route extraction.
2. **Route.** The near arm extracts the route with `R0438` (`L01942`, or `L01943` for a stand-in goal) from the labels of this search into the list `actor+0x17c`, count `+0x184`.
3. **Step.** `R0054` takes the head cell of that list as the next cell `mover+6` (`L14205..L00957`). It does not read the label plane. With an empty list it only turns.
4. **Drop.** When the unit reaches a cell centre, `R0039` empties the list (`L00156..L00157`). The move pass `R0178` then finds the count 0 and calls the near search again (`L19397`, `L01717`).

So a unit near a repath walks, cell by cell, the first cell of a route computed at that cell. A cell that an earlier search labelled gets no preference and no penalty. The unit can enter such a cell only because the new route
leads there.

**Confidence.** High for the clear, the list, the step and the drop. Medium for "every cell": the move pass skips the near search in the cases it tests before it (arrival, a wait behind another unit), and those were not listed here.

**Unknown.** None for the labels.

**Builds on.** MOVE-SEARCH-001, MOVE-ROUTE-004, MOVE-208, MOVE-ALT-019, AI-416, AI-882, AI-885.

**Evidence.** `experiments/EXP-0749-both-ai-1/evidence/native/q07-rom1/`.

## Runs of the original: traps, a guard's return, Sack ids, start cells, size-2 steps (EXP-0728)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-434 | EN run, mission 10: in 3 903 sub-ticks the entry trap site `L06049` was hit 3 times, each by the hero walking (pending 1) onto trap cells (21,63) or (22,64), from `L02043`; `L06050` had 0 hits. | High / Medium | ✔ promoted | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md) |
| MOVE-435 | EN run: a Guard member walking back to its post got a new static list and `mover+0x76` while `mover+0x7c` still named the lost victim; when it met him again one pass cleared `+0x7c` and the next set it with a new list. | High / Medium | ✔ promoted (amended) | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |
| MOVE-436 | EN runs, mission 10: each authored Sack's cell slot `+0x10` held its live address, ids 0x37 to 0x3a; gold dropped in play got id 0x3b; a save holds the old addresses and LOAD keeps the ids and stores new addresses. | High / Medium | ✔ promoted | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md) |
| MOVE-437 | No two placed units of one map name one start cell in the 28 maps of the EN `scenario.res` (2 333 type-6 records); in EN runs of missions 10, 60 and 151 no two units had one Position at sub-ticks 5 to 7. | High / Medium | ✔ promoted | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md) |
| MOVE-438 | EN run, creatures moved by pokes: in the first 600 logged footprint hits of `R0178` for size-2 units (475 with tested cell 0) `R0402` returned 0 and the search `R0055` was called; 462 size-2 crossings gave no overlap. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0728](../experiments/EXP-0728-rom1-runs-ai-1/EXP-0728.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### MOVE-434

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launch 3, New Game, mission 10. Table
`evidence/derived/trap.tsv`.

- The 3 903 sub-ticks are the hits of `R0193` in the whole launch and include its LOADs.
- Hits: sub-tick 128 cell (21,63), 345 cell (22,64), 1805 cell (21,63). Trap kind byte `+0x2c` 13 on each. Return
  addresses `L07114`, then `L02043` (the step's occupy).
- Exactly two of the 185 cell records read had a nonzero byte `+0x2c`, these two (`evidence/derived/trapcells.tsv`). The hero was led onto them.
- A LOAD of a save made with the hero on (22,64) gave no hit.

**Confidence.** High for the hits of this run. Medium as a frequency: the hero was sent to the cells, and one mission
was run.

**Extends.** `MOVE-404`.

### MOVE-435

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launch 5, map 141, one unit of a guard group
(post (56,12)). A mage drew it off and teleported away, twice. Table `evidence/derived/guard.tsv` (cell, `ord+8`,
`ord+0x0c`, mover fields and static count per change).

- First pursuit: pending 5 at sub-tick 73110; at 73111 `+0x74` and `+0x76` = the victim's cell (55,15), `+0x7c` = the
  victim, count 2.
- Return: pending 1 at 73158. At 73168 `+0x74` and `+0x76` = the post, count 1, `+0x7c` still the victim, `ord+0x0c`
  still the victim. At 73222 it stood on its post with pending 11 and both pointers unchanged.
- Second meeting: pending 5 at 73846. At 73847 `+0x74` = the victim's cell, `+0x7c` = 0, count 1. At 73848 `+0x76` = the
  victim's cell, `+0x7c` = the victim, count 2. The walk's list, already used up (count 0), was not followed.

**Confidence.** High for the values of this run. Medium as a rule: one unit, one return, and the walk's list was empty
at the second meeting; with entries left the case `MOVE-405` describes was not seen.

**Extends.** `MOVE-405`, `AI-POST-097`.

**Amended.** EXP-0809. A second meeting before the walk's list is used up follows from `R0043`: the cached victim is the same, so the home list stays. The guard enters the next cell of the near list, or, when that is empty, the first step of a near search that still aims along the home list. The home list goes only when `mover+0x09` exceeds N/3 + 1; a last pursuit count `+0x8a` of 5 or less then gives one node at the post, and above 5 a full search to the victim.

### MOVE-436

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launch 3, mission 10: the four authored Sacks,
then 50 gold dropped by the hero, SAVE and LOAD. Table `evidence/derived/sacks.tsv`.

- Mission start: four cell records with a nonzero slot `+0x10`, each equal to the address of a Sack object; ids 0x37,
  0x38, 0x39 and 0x3a at `+0x04`.
- The dropped Sack: id 0x3b, slot = its address.
- The save file holds in these cell records the addresses of the session that wrote it. After the LOAD the ids are the
  same and each slot holds the address of the rebuilt Sack.

**Confidence.** High for the values of this run. Medium for "lowest free bit" (`MOVE-338`): the ids fit it, and no freed
lower id was present to test it.

**Extends.** `MOVE-338`, `ITEM-295`.

### MOVE-437

Static count over the type-6 records of the EN `scenario.res` (`evidence/derived/cells.tsv`): 28 maps, 2 333 records,
0 cells named by two records of one map. Cell = the words `+0x00` and `+0x04` divided by 256.

Runs (EXP-0728, EN): mission 10 at sub-tick 7, 36 units and 36 ground slots; mission 60 at sub-tick 5, 85 units; mission
151 at sub-tick 6, 238 units (`evidence/derived/start.tsv`). No Position was shared. The start placement had no shared
authored cell to resolve in these maps.

**Confidence.** High for the count over the named file and for the three missions. Medium for footprints: anchors were
compared, not the cells of units of size 2 and 3; and for the party, which has no record in the map.

**Unknown.** The RU archive; the standalone maps of the EN install, ten by `UNIT-342`, which this count leaves out; units a
script brings in later.

**Extends.** `ALM-UNIT-048`.

### MOVE-438

Run: EXP-0728, the EN `rom.exe` under `tools/origrun` live mode, launch 7, mission 151 (entered through a poke
of `session+0x660`), 24 creatures of type 66 (size byte `actor+0x49` = 2). Pokes made them walk: guard post `ord+0`, cell
`ord+0x0a`, pending `ord+8` = 1, the group AI byte `+0x45` 0 to 1, and the session dword `+0xb388` 0 to 1, which opens
the gate at the head of `R0016`. Clusters were sent to swapped, mirrored and common cells. Table
`evidence/derived/size2.tsv`.

- Probes with the condition size 2: `L18840` (a plane hit), `L02352` (verdict, `al` = 0 in all) and `L01717` (call
  of the search `R0055`; the transit start `L06899` follows on the same path for a zero verdict, `MOVE-395`, and was
  not logged) came in turn, 600 times each, the probe limit. A pass without a hit reaches none of the three. In 475 the
  tested cell was 0, the value for "no adjacent waypoint". In 125 it was adjacent, and its 2 by 2 square shares cells
  with the unit's own.
- Plane bytes read around one cluster held 0x60 on the cells of standing size-2 units, and mover byte `+5` was 0x41.
- 462 crossings of size-2 units and 182 of one-cell units over 7 884 traced sub-ticks: no two footprints shared a cell,
  no two claims shared a cell, and no claim covered a cell another traced unit held.
- In 3 906 unit-sub-ticks a size-2 unit was turning with `mover+0x80` = `+0x06` = the next cell and its Position
  unchanged. In each of the 146 traced turns with a claim (one cell, one desired facing) the claim was present in every
  sub-tick, as `MOVE-406` reads.

**Confidence.** High for the logged values. Unit movement came from pokes, partly outside the plan. Medium that the own
footprint is what hits: the hit cell of the square was not logged. Unknown for a foreign unit on the far corner alone: it did not occur.

**Unknown.** A run with a foreign unit on the far corner alone and with a stop order during the turn.

**Extends.** `MOVE-395`, `MOVE-406`, `MOVE-WAIT-008`.

**Amended.** EXP-0809. Two units that claim one cell are read in `MOVE-618`. For the far corner: `R0178` tests every cell of the next footprint against the mask, so a foreign unit there counts like any other.

## One pass of the actor walk: units linked, units unlinked, the party's place (EXP-0775)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-470 | ROM1: a unit linked by the slot of another unit joins at the tail of the world list. It gets its slot in the same pass, or in the next pass when the linking unit was the last. Only a raise was found to link there (Medium). | High / Medium | ● active | [EXP-0775](../experiments/EXP-0775-unit-walk/) |
| MOVE-471 | ROM1: the walk takes the next unit before it runs a slot, and unlinks a finished unit after its own slot, so no other unit is skipped or run twice. No slot was found that unlinks another unit (Medium). | High / Medium | ● active | [EXP-0775](../experiments/EXP-0775-unit-walk/) |
| MOVE-472 | ROM1: at a mission start the party stands behind the map's units, in the order of its Player's list `+0x20`. A hire or an AddHero in town only joins that list (run flag 0 there: Medium). A LOAD in a mission orders by Player, Group, member. | High / Medium | ● active | [EXP-0775](../experiments/EXP-0775-unit-walk/) |
| MOVE-473 | ROM1: in a sub-tick the area pass returns before the actor walk is called, and only one register load stands between the two calls, so nothing there touches a unit's health or place. | High | ● active | [EXP-0775](../experiments/EXP-0775-unit-walk/) |

### MOVE-470

Windows `evidence/nav/r1-rom1/q1-*.txt`; census `q1-c-add.txt`, `q1-c-cast.txt`.

- Walk `R0427`, called once per sub-tick on `[L00240]` (`L01867`). The cursor is a pair on its stack: the list and the next node.
- Start `R0028`: the head goes into the cursor and `R1334` steps once. A step reads the node, stores its next link `+0` in the cursor and returns its
  payload `+8` (`L24798..L20044`). So the cursor stands on the next node before the slot is called (`L01868`).
- After the slot `R0029` tests the cursor (`L24799`). At 0 it returns 0 and the walk ends (`L24800..L24801`); nothing reads the head or the tail again.
- Insert. `R0411` and `R0032` go through `R0292` to `R0412`: the new node gets next 0 and previous = the old tail (`L24802..L19958`), the old
  tail's next link gets the new node (`L24803..L19960`), and the tail word gets it (`L19962`).

| Place of the linking unit | Cursor while its slot runs | The new unit |
|---|---|---|
| middle | a unit behind it | same pass, after all others |
| next to last | the last unit, whose next link becomes the new node | same pass, after the last |
| last | 0, and it stays 0 | next pass |

- A unit linked before the walk of a sub-tick gets its slot in that walk, wherever it was linked from: the command drain and the area pass run earlier in
  `R0193`, the scripts and the structures' step in `R0147` before that call (`MOVE-473`).
- The link found inside a slot is the raise of Control Spirit in `R0003`: it takes a body from the dead list (`L24804..L23750`), builds the Ghost, places it and
  links it at `L16998` (`MAGIC-249`, `MAGIC-251`). The slot reaches `R0003` at `L00008`, through `R0002` (`L00007`, `L03045`) and through `R0269`
  (`L03043`). No other spell was found to link a unit: the add census has one world-list add in the cast body `R0003`. The AddHero command also summons, but it runs
  in the command drain, before the walk.

**Confidence.** High for the cursor, its end and the insert, each routine read to its return, and so for the three places. Medium that the raise is the only
link a slot reaches: the ten adds of `AI-1470` were followed up by direct callers, and computed calls were not.

**Unknown.** Nothing the question asks.

**Extends.** `MOVE-TICK-013`, `AI-474`, `AI-1470`, `MAGIC-251`.

### MOVE-471

Windows `evidence/nav/r1-rom1/q1-walk.txt`, `q2-*.txt`, `r6-rom1/q2-shopvisit.txt`, `r7-rom1/q2-gap.txt`; censuses `r1-rom1/q2-c-*.txt`, `r2-rom1/q2-c-group.txt`,
`r7-rom1/q2-c-gap.txt`, `q2-d-gap.txt`.

- The unit's own end. The walk calls the slot, then tests action 0x10 (`L17681`) and only then unlinks the unit (`L01926`). The cursor already holds the next
  node (`MOVE-470`), and the unlink `R0413` rewrites the links of the two neighbours only. So every other unit runs once, in the old order. The finished unit has
  had its slot.
- A kill is not an unlink. A blow or a spell lowers the victim's health. Action 0x10 is stored in the victim's own slot (`L01710`) and by the teardown, whose one caller
  is that slot (`L01924`): the list of writers is that of `SESS-283` (Medium). A victim behind the killer meets its health test in the same pass, a victim before the
  killer in the next one. It stays in the list, with a slot each pass, until a slot of its own finds the countdown ended and health at -10 or less (`AI-1658`).
- Other unlinks of the world list, by direct callers:

  | Unlink | Reached from | Time |
  |---|---|---|
  | leave routine `R0121` | shop visit `L19938`, script actions `L19939`, `L19940`, `L19941` | command drain; script pass, map load, structures' step |
  | `R1132` | `L06009`, `L06008` | before the sub-tick |
  | `R0067` | map load, LOAD | no walk |
  | RemoveAll `R0033` at `L13878` | mission-end cull `R0826` | no walk |

  Two more calls of the leave routine, `L21365` and `L21366`, lie in small routines with no call and no pointer to them. None of these runs inside the walk. A unit
  unlinked there has no slot in the walk of that sub-tick, and the others keep theirs.
- What the walk does not guard. The unlink puts the node on the free list and overwrites its next link (`L24805`) but not its payload (`R2249` stores nothing).
  If a slot unlinked the unit that comes next, the walk would still run that unit and then follow the free list, so the units behind it would lose the pass. An
  unlinked unit further behind would lose only its own slot; one before the cursor changes nothing. No path to this was found.

**Confidence.** High for the walk's own unlink, the cursor and the unlink body. Medium that no slot unlinks another unit: the callers are direct ones, and computed calls
were not followed. Medium for the unguarded case, which is composed from the bodies. Medium that only the unit's own slot ends it: no census of the stores of 0x10 was
made here.

**Unknown.** Nothing the question asks.

**Extends.** `MOVE-TICK-015`, `MOVE-113`, `AI-470`, `AI-1114`, `SAV-1855`.

### MOVE-472

Windows `evidence/nav/r2-rom1/q3-*.txt`, `r4-rom1/q3-walk2.txt`, `r5-rom1/q3-*.txt`, `r6-rom1/q3-flagload.txt`; census `r2-rom1/q3-c-party.txt`.

- Mission start. `R0099` calls the session start `R0512` (`L06688`), which loads the map and links its type-6 units, and sends the join command after it
  (`L03843`). The join walk `R0065` then goes through the Player's list `[Player+0x20]` from its head and links each member at the tail (`L23202..L14148`). The
  hero `Player+0x34` gets another start cell, not another place. A member already on the map is passed over (`L24806`).
- Behind them come the actors of the mission text's `Humans` key, in the order of its entries (`L17004`, `AI-453`).
- Among themselves. The order is the order in which they joined `Player+0x20`; every add found is at its tail:

  | Event | Routine | World list |
  |---|---|---|
  | new hero | `L07338`, `L22494` | no |
  | hire in the inn, by type, then by man | `L07344` | no |
  | AddHero `R0066` | `L24807` | only while the run flag `server+0x2c` is not 0 (`L24808..L17005`); else it takes an id alone (`L17009`) |
  | joins by script | `L07377` | keeps its place |
  | fallen hero brought back | `L07337`, then the join walk `L06590` | at the tail |
  | actor of the `Humans` key | `L22492` | at the tail (`L17004`) |

- The run flag. The constructor stores 0 (`L24809`), the session start 1 after the map load (`L06208`), the end of a mission 0 (`L06209`), a LOAD 1 with a
  world in the file and 0 without (`L19018`, `L24810`). So an AddHero between missions puts nobody into the world list, and nobody of the party stands before the
  map's units.
- After a town. The end of a mission empties the world list and drops the actors whose type word is outside 0x21 to 0x3f from the Player's list; the kept ones stay in
  their order (`L24811..L24812`). The next join walk uses it.
- LOAD in a mission. For each Player in list order, each actor of `Player+0x20` from the head, off-map ones left out (`L06795..L08761`). That list was refilled
  from the Groups in file order, members in Group order (`SAV-1777`). The Player of the party is the first in a campaign (`SAV-1955`), so after a LOAD the party stands
  before the units of all other Players (Medium).
- LOAD in a town gives the same refill, so the next mission starts in Group order. A regroup before the SAVE changes it (`SAV-1758`).

**Confidence.** High for the join walk, the two adds of a hire and of AddHero, the flag test and the LOAD loop. Medium that the flag is 0 in town: the writers are those
of `MISSION-STOP-016`, no census of whole-object copies. Medium for the place of the party after a LOAD, composed with older cards.

**Unknown.** Nothing the question asks.

**Amends.** `MOVE-114`, `MOVE-TICK-014`, `MOVE-TICK-009`, `MOVE-113`, `TRIG-MAPORD-105`: the open case of a companion added between missions. **Extends.** `MOVE-TICK-017`,
`SAV-1777`, `PARTY-ORIGIN-010`, `PARTY-ENDCULL-026`, `UNIT-741`.

### MOVE-473

Windows `evidence/nav/r1-rom1/q4-*.txt`, `r5-rom1/q4-stepper.txt`.

- `R0193`, read whole: counter + 1, command drain (`L09146`), area pass `R0426` (`L01866`), load of `[L00240]` into `ecx` (`L13489`), actor walk `R0427`
  (`L01867`), flush (`L09336`). The order is that of `MOVE-426` and `MAGIC-435`; the empty gap is what this card adds.
- The area pass has two parts, one after the other: the slots `+0x18` of the list `+0x2c`, then the effect list `R0641` (`L03066`). Its effects can change health
  before any unit of the walk runs.
- The list `+0x2c` holds the temporary casters that `R0914` builds and appends (`L06032`, `AI-618`). A caster built during the walk, as by a trap a unit steps on,
  waits for the area pass of the next sub-tick (`MAGIC-435`).
- Before the sub-tick, at old counter 6 mod 16 the group and script pass runs, at 12 mod 16 the regeneration, structure and leaving-player passes (`L00848..L14432`).

**Confidence.** High: both routines and the stepper up to the call are read.

**Unknown.** Nothing the question asks.

**Extends.** `MOVE-426`, `MAGIC-435`, `AI-474`, `SESS-283`.

## Unread routines at L02478 to L15278 (EXP-0787)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-501 | ROM1: a world pass reads the next element before it runs the present one, so an element may take itself off. If it took off the next one, the pass would skip the rest; no routine found does (Medium). One added in a pass gets its turn in it. | High / Medium | ● active (branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/) |

### MOVE-501

Windows `q3-*` of `evidence/windows.tsv`; census `q3-callers`.

- **Walk.** The cursors over units, effects, sacks, structures and structure casters (`R0028`/`R0029`, `R0648`/`R0649`, `L25317`/`L25318`, `L14621`/`L14622`, `L19180`/`L19181`) take element and next node together. The next node is held
  while the element's slot runs.
- **Itself.** The unit pass `R0427` takes off a unit in state 16 after its slot `+0x18`; the effect pass `R0641` takes off an effect with byte `+0x40` set. Both have the next node by then.
- **The next one.** A freed node goes to the head of the free chain: its first dword becomes the old free head, its element stays (`L25319`, `R0072`). A pass that held this node would run the removed element once more and then follow the free chain, so
  the rest of the list would get no turn. The list itself stays whole.
- **Who takes a unit off.** Of the callers of `R1133` on the world list: the unit pass itself; the shop's entry (`R0121`) and the join and leave routines, which run on commands or at phase 12, outside the pass; script instants `R0262`, called from
  the script pass, the map loader and the outpost's fill. A hit on a structure (`R0653`) takes that structure's casters off with a cursor of its own.
- **Added.** New elements go to the tail (`R0412`). One added while an earlier element runs is reached in the same pass; one added while the last element runs is not, since the next node was 0 when that turn began.

**Confidence.** High for the cursors, the free chain and the two self-removals. Medium that no element's turn takes off its neighbour: the direct callers were counted and placed; calls through slots inside a unit's turn were not all followed.

**Unknown.** Nothing the question asks beyond that limit.

**Extends.** `MOVE-TICK-013`.

## Unread routines at L02478 to L15278, second part (EXP-0789)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-511 | ROM1: seven more routines have no call and no stored address, and six are named only by dead code or a class record; play reaches none (Medium). One would take a spell out of a spell book. | High / Medium | ● active (branch candidate) | [EXP-0789](../experiments/EXP-0789-unread-g/) |

### MOVE-511

Windows `q10-*`; census `q10-callers`. The routines are of several subjects; the claim stands in this ledger because of the reserved range.

- **Spell book.** `L25320` deletes the spell of one place and empties the place.
- **Loot.** `L25321` copies a loot record, `L25322` adds a good to one. The map reader fills the records without them.
- **World.** `L25323` and `L25324` are constructors of the script object without a map.
- **Direction.** `L25325` gives a direction in 16 parts, like the live `R0051`.
- **Mission.** `L25294` passes its arguments to the reader of the mission's players.
- **Sight.** `L24701` and the dead body before it (`L24704`) are the only callers of `L25326` (`UNIT-760`).
- **Text stream.** `L25327` is called twice, both times inside the body of `R2309` that stands behind an unconditional jump. `R2309` itself is live and does nothing but free its text (`ITEM-232`).
- **Array pack.** `L25328` stands only in the class table of the container that nothing makes (`ITEM-405`).
- **By name only.** `L25329` (a customer) and `L25330` (a shop's stock) stand only in class records, as makers by class name. A LOAD would use them for an object of that name; the save routine of a shop writes no such object (`SAV-2043`).

**Confidence.** High for the bodies and for the absence of direct calls and stored addresses in the whole image. Medium for "not reached": a computed call is outside the census.
**Extends.** `UNIT-760`, `ITEM-405`, `ITEM-232`.

## Unread routines at L06645 to L15278, and the rows of a mission text file (EXP-0791)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-521 | ROM1: taking a thing off a list of the world leaves the list as it is when the thing does not stand there. When it stands twice only the first place goes; the second one stays. | High | ● active (branch candidate) | [EXP-0791](../experiments/EXP-0791-unread-i/) |
| MOVE-522 | ROM1: the world's lists have no limit of length. Places come in blocks of ten. A freed place is used next and memory goes back when the list is empty or ends (release read in one list class; Medium for the others). | High / Medium | ● active (amended, branch candidate) | [EXP-0791](../experiments/EXP-0791-unread-i/) |

### MOVE-521

Windows `q9-*`; census `q9-callers`.

- **Removers.** Six routines of one code shape: `L02016`, `L22543`, `L12561`, `R1133`, `L25331`, `R2068`. Each searches from the head for the first place that holds the same pointer (five searchers of one shape,
  `L25332`, `L25333`, `L25334`, `L25335`, `L25336`). Found: that place is taken out and the count falls by 1. Not found: links and count stay.
- **With deletion.** `L22542`, `L25337` and `L12560` also delete the thing. They do so whether or not it stood in the list. A second place would then point to freed memory.
- No doubled entry was found in this read; whether play can make one was not asked.

**Confidence.** High: all removers, searchers and comparisons are read, with their callers.
**Extends.** `MOVE-501`.

### MOVE-522

Windows `q11-*`; census `q11-callers`.

- **Taking a place.** `L25338`, `L25339`, `L25340`, `L25341`, `L25342` and `L25343` have one code shape of 75 instructions. When the free chain `+0x10` is empty they take a block of as many places as the word `+0x18` says
  (ten by default), 12 bytes each, and chain it. The count `+0xc` grows and is compared with nothing.
- **Reuse.** `L25344` puts a freed place at the head of the free chain, so the next one added gets it. The new place is cleared first.
- **Giving back.** Only when the count reaches 0 does `L25345` free all blocks. A list that once held a thousand things keeps the memory of a thousand until it is empty.
- What happens when the system has no memory left was not read.

**Confidence.** High for the taking (six routines of equal shape) and for the list whose release was read. Medium that the other lists release and reuse in the same way.
**Extends.** `MOVE-521`.

**Amended.** `MOVE-561`: the release was read in 14 list classes of one shape, so its Medium is lifted for them.

## Unread routines at L13259 to L15278 (EXP-0795)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-541 | ROM1: units, structures and other things share 65,535 numbers. An order finds a target only up to 32,767, since its 16-bit field is read with a sign. With none free the search runs past its table. Whether play gets that far is Unknown. | High / Unknown | ● active (amended, branch candidate) | [EXP-0795](../experiments/EXP-0795-unread-m/) |

### MOVE-541

Windows `q4-*` of `evidence/windows.tsv`.

- **Table.** `L06793` holds 0x2000 bytes, 65,536 bits. `R1339` clears them and marks 0, so 1 to 65,535 can be given.
- **None free.** `R0936` looks for the lowest clear bit and tests no end. With all bits set it goes on into the memory behind the table; the number found there is cut to 16 bits and can repeat one in use.
- **Look-up.** The number of a unit is kept as an unsigned value (`R0411`). `R1571` finds a unit and `R2077` a structure. Both extend the 16-bit field of the order with its sign and compare 32 bits. A number from 32,768 on becomes negative and equals none.
  `R2077` walks the list of structures with `L25346`, `L25347`, `L25348`, `L25349` and `L25350`.
- **Effect.** An order at such a unit or structure ends as for a target that is gone (`AI-1018`). The units an order names go through the same look-up, so such a unit takes no orders.
- **Reach.** The lowest free number is always given next, so 32,768 things must have numbers at one time. The numbers of items and effects are never freed (`SAV-1370`), so a long session comes nearer to it.

**Confidence.** High for the table, the allocator and both look-ups. The reach in play is Unknown: the numbers a long session uses were not counted.

**Unknown.** Whether a real session reaches 32,768 numbers.

**Extends.** `MOVE-ID-016`, `SAV-1370`, `AI-1018`, `AI-1019`.

**Amended.** `TAVERN-241`: each opening of a hire list also uses 15 numbers that are not freed before the next game or LOAD, so at most about 2,180 openings in one session would reach 32,768.

## Unread routines at L15031 to L15278 (EXP-0799)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-561 | ROM1: 14 linked lists give memory back alike: a freed place goes to the head of the free chain, and when the last one is taken out all blocks are freed. The one keyed table read does the same. | High | ● active (branch candidate) | [EXP-0799](../experiments/EXP-0799-unread-q/) |
| MOVE-562 | ROM1: when a unit object ends, its routes and patrol points end with it. Both route lists are emptied and their memory is freed, and the order block frees its own list. No route place is left behind. | High | ● active (branch candidate) | [EXP-0799](../experiments/EXP-0799-unread-q/) |

### MOVE-561

Windows `q4-*`; table `evidence/census/shapes.tsv`, groups `q4-*`. The subject is general; the claim stands beside `MOVE-522`.

- **Giving back.** `R2280`, `L25319`, `L23162`, `R0303`, `L26151`, `L26152`, `L05983`, `L25344`, `L26153`, `L25856`, `L26154`, `L26155`, `L26156` and `L26157` have one shape of 29 instructions. The place goes to the head of the chain at `+0x10`, the count `+0x0c` falls by 1, and at 0 the list's clear runs.
- **Clearing.** 16 clears have one shape of 35 instructions, among them `L26158`, `L26159`, `L26160`, `L26161` and `L26162`. Each sets the pointers to 0 and frees the chain of blocks (`R1355`).
- **Taking.** 19 routines of 75 instructions, `L25338` to `R2187`. 17 are equal; `L26163` and `L26164` differ in the shape of one operand. The new place is the last one given back.
- **Ending.** 14 ends (`L26165` to `L26166`) set the class table and run the clear.
- **Tables by key.** `L26167` gives a place back in the same way and calls the clear `L26168`. Seven table clears have one shape.
- So a list keeps its largest memory until it is empty once. It never frees a single block earlier.

**Confidence.** High: equal shape means the same instructions but for the addresses they name, and one routine of each shape was read whole.

**Unknown.** Nothing the question asks.

**Amends.** `MOVE-522`: its Medium for the lists it did not read is lifted for these 14. **Extends.** `UNIT-851`.

### MOVE-562

Windows `q10-*`; censuses `q10-callers`, `q10-abs-wordlist`.

- **Routes.** The two route lists stand inside the unit at `+0x15c` (static) and `+0x178` (dynamic). The end of the unit `R1136` calls `L08741` for each. That sets the class table `L08172` and runs the clear `R0439`, which frees all blocks of places.
- **Mover.** The block at `+0x154` is 0xb4 bytes. Its constructor `R0206` makes no other object, and `R1136` frees it as plain memory.
- **Orders.** The block at `+0x158` holds a list of the same class at `+0x90`, made by `R0286` and filled with the patrol points of the map (`R0163`). `R1379` calls `L26169`, which deletes the list through its deleting routine `L26170`, and then frees the block.
- **Group.** The order block of a group (`R0150`) has such a list too. The end of a group `R2061` deletes the block with its list (`L16020`, `L21371`) and ends the group'+"'"+'s own word list at `+0x20`.
- **New level data.** `R0825` deletes both blocks of a living unit by the same routines and makes new ones; the patrol points in the old order block are gone then.
- **During the search** `R0053` also empties the static list by the clear `R0439` when no route is kept.

**Confidence.** High: the end of the unit and each routine it calls for these fields were read whole, and the census shows every place that stores the class table.

**Unknown.** At which moment after death the unit object ends; that was not asked here.

**Amends.** `MOVE-137`: its Unknown on the inner callees is answered. **Extends.** `SAV-WLIST-040`.

## Questions that waited for a run (first game)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-618 | First game: two ground units can claim one cell, and both enter it. The one that needs no turn enters first. The later one steps in without a test, gets no cell slot there, and the two stand on the same cell. | High | ✔ promoted (amended) | [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md), [EXP-0817](../experiments/EXP-0817-rom1-runs-8/EXP-0817.md), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |

### MOVE-618

- Who claims. `R0054` claims the next cell of its near list without a test (`MOVE-406`). The plane test of `R0178` runs only when the near list is empty or `mover+0x78` is above DynamicRefreshRate (`map+0x585c0`, 32 in code and in the installed file, `MOVE-PARAM-006`). Two units whose lists were built before either claimed the cell therefore both claim it.
- Who is first. The step begins in the pass in which `mover+0x00` equals `mover+0x01` (`L06896`). A unit that faces the cell starts in the pass of its claim; a turning one starts when its turn is done.
- The later unit. Each pass of a turn raises `mover+0x78` by 1. While it is 32 or less the unit takes the same node again and steps with no look at the plane. Above 32 a new near search runs and avoids the cell.
- The crossing. `R0047` frees the old cells, writes the new Position, then calls `R0050`. The footprint test there calls two empty routines when it fails. `R0458` returns 0 for a cell whose ground slot is taken, and `R0050` stops at that cell. The Position is not taken back.
- State of an overlap. The later unit holds no slot in the shared cell, nor in the cells of its square that come after it in the walk (row by row from its anchor).
- Leaving. `R0057` clears the slot of a cell without comparing the unit in it. The later unit, when it leaves, clears the slot of the first; the first, when it leaves then, stops its release at the empty cell.

**Confidence.** High: the claim, the test, the step, the crossing, the occupy and the release are read whole. No run has shown the case; 462 crossings of `MOVE-438` did not contain it.

**Unknown.** How often play leads there.

**Amended.** `MOVE-645`: two orders to one cell given in one stop of the clock did not lead there in four cases; the second search met the first claim.

**Amended.** EXP-0818: two groups of the player were ordered through each other on a bridge and a road, 34 rounds. The arm of a taken slot `L21425` was not reached. In the last 14 rounds 395 cells were entered.

**Amends.** `MOVE-406`, `MOVE-438`, `UNIT-452`.

## Questions left open by cited claims, third part (EXP-0815)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-641 | ROM1: a unit felled in mid-step closes two cells to the dynamic search: its own and its claim (next cell before the border, old after), until teardown or an earlier recompute. Raised past the border it leaves the claim closed (Medium). | High / Medium | ✔ promoted | [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |

### MOVE-641

| Part of the step | Slot of the cell record | Claim bit alone (0x40, flier 0x80) | `mover+0xa6` | `mover+0x80` |
|---|---|---|---|---|
| start to border (`R0054`, `R0257`) | the old cell | the next cell | next | next |
| border to centre (`R0047`, `R0058`) | the new cell | the old cell | old | new |

- **Who sees it.** The dynamic search tests the plane that holds these bits. The static search reads the other plane and does not see them (`MOVE-PLANE-005`). A larger unit closes its whole footprint in both places.
- **Until when.** The teardown `R0208` opens both: `R0865` frees the slots, recomputes the cells and clears the claim. It comes after the dying time and at health -10 or lower. From -1 to -9 one point goes every 4 full ticks (`HERO-DECAY-069`); at exactly 0 it never comes (`HERO-ZERO-070`).
- **Earlier.** Anything that recomputes the claimed cell from its record (`R0453`: a unit that enters, a sack, an area effect) wipes the bare bit.
- **Raised.** `R0672` centres the unit where it stands, and `R0044` releases the claim only if `mover+0x80` is not the cell under it. Before the border it is released. After the border the two are equal: the old cell keeps its bit with no owner (Medium), like the cell of `SAV-1811`.
- **SAVE carries it.** The mover's 180 bytes and the Position's 12 go raw, with `+0x06`, `+0x70`, `+0x80` and `+0xa6`; so do the dying time `+0x6c`, the health `+0x94`, the cell records and the block rows (`SAV-1406`, `SAV-1098`).

**Confidence.** High for the stores, the clears and the saved fields. Medium for the cell left closed after a raise: the raise and the start of the next step were read and drop only the cell at `mover+0x80`, other writers were not searched, and nothing was run.

**Extends.** `MOVE-096`, `HERO-DWELL-065`.

## Two men ordered to one next cell (EXP-0817)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MOVE-645 | ROM1, four cases, the same two men, ordered to one free cell in one stop of the clock: the first in the list claims it, also when he must turn. The second never faced it. He stays and asks every 16 sub-ticks. | High / Medium | ● active | [EXP-0817](../experiments/EXP-0817-rom1-runs-8/EXP-0817.md) |

### MOVE-645

Table `evidence/runs/q7-onecell.tsv`; readings `evidence/runs/readings.md`, "Two men and one cell". EN, a save in mission 141. The men stand on both sides of the cell 36,38; a snapshot of the cell's byte in the claim plane, of both Positions and
of the movement words each sub-tick.

| Case | Man 1 | Man 2 | Who enters |
|---|---|---|---|
| 1 | faces the cell, clicked first | faces away from it | man 1 |
| 2 | must turn 128 of 256, clicked first | does not face it | man 1, after 8 sub-ticks of turning |
| 3 | must turn, clicked second | does not face it | man 1, after 8 sub-ticks of turning |
| 4 | must turn, clicked second | does not face it | man 1, after 8 sub-ticks of turning |

- The claim. In the pass that gives both men the order the byte of the cell goes from 0x20 to 0x60 and `mover+0x80` of man 1 to the cell. It holds through the turn and the step.
- The step. Man 1's fraction leaves 128 in the sub-tick of the claim, or 1 sub-tick after the end of the turn; he is centred in the cell 11 sub-ticks after the step began.
- The other man. His `mover+0x80` stays 0 and his Position does not change. His state is 0xc with the ordered cell in `ord+0xa`. In each later pass, 16 sub-ticks apart, pending 1 stands for one sub-tick and a move action for one more; he does not turn. This went
  on for the 230 sub-ticks watched in case 1.
- Man 1 comes before man 2 in the unit list. The order of the clicks did not change who got the cell.
- No overlap. The state in which two units both claim the cell, `MOVE-618`, needs route lists built before the first claim; here the search of man 2 already met it.

**Confidence.** High for the four cases. Medium that the list order decides and not the facing: the same two men in all, and in no case did man 2 face the cell while man 1 had to turn.

**Unknown.** The case of `MOVE-618`, two men whose routes are older than the claim. The second man facing the cell while the first must turn. Run: that pair of orders in one stop of the clock.

**Extends.** `MOVE-618`, `MOVE-406`, `MOVE-STEP-010`, `MOVE-CLOCK-032`, `SAV-UNITPROG-156`.
