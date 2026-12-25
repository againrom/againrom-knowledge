<a id="move--unit-movement-and-path-selection--specification-partial"></a>

# Movement, path search and cell transitions

A mover combines its domain, footprint, terrain/cell state and order target.
Search produces a route; reservation, step and refresh rules execute it on
the sub-tick clock. Group movement supplies a separately gated speed term.
— MOVE-SEARCH-001, MOVE-REFRESH-012, MOVE-TICK-013, MOVE-TICK-017,
MOVE-RATE-029, MOVE-GROUP-037

Movement does not inspect Building HP. If lethal damage leaves the Building
cell reference and masks unchanged, the next predicate has the same inputs.
The actual lifetime of those inputs to that next consumer remains Unknown;
ruin appearance alone does not establish passage release.
— UNIT-STRUCTNEXT-079, UNIT-STRUCTBOUND-081

Unknowns include R0058's cell-boundary effect, the complete blocked-cell
verdict table, exact contact-ring entry cell, complete order-layer producers
and Building tick-container ownership.

## Movement inputs and sequence

| Input/state | Use |
|---|---|
| Domain and footprint | Candidate-cell admission |
| Terrain costs and cell masks | Search labels and blocked-cell tests |
| Target, route and reservation | Next-cell selection and ownership |
| Speed and group/formation gates | Whole-number step duration |

Search labels the allowed cells, extracts the route and selects its next
step. Execution reserves and enters cells, advances within-cell position on
sub-ticks and refreshes or releases state through the named transition
helpers. Diagonal and straight costs, stopping conditions and failure paths
are explicit in the linked procedures. — MOVE-SEARCH-001, MOVE-REFRESH-012,
MOVE-TICK-013, MOVE-RATE-029

A world pass reads the next unit before it runs the present one, so a unit may leave the list in its own turn. A unit added during
the pass goes to the end and gets its turn in it, unless the last unit added it. No routine was found that takes off the next unit
(Medium). — MOVE-501

The near (dynamic) route stores every cell from the step after the start to its goal, but the
landing on the first cell frees the whole list, so one search drives one step (read as
instructions; not observed). — MOVE-205

The near search is aimed at the final destination when the static route holds shipped 5 nodes or fewer
(`StaticIsntNeeded`), at the head node when it is over shipped 3 cells away (`DynamicByStaticLookup`),
and otherwise at the node of index `DynamicByStaticLookup` (shipped 3) counted from the head; the head is dropped once it is
within that distance (High for the branches; Medium that the head is the nearest node). — MOVE-208

Effects bound speed only through the modifier reset above 24 and the humanoid derive; the step
rate clamp is the movement bound (readers not censused). — MAGIC-476

A diagonal step lasts `ceil(256 / trunc(0.707 v))` calls and a straight one
`ceil(256 / v)`: at v = 16, 24 against 16. — MOVE-200

At a zero diagonal stride (v = 1) the walk restarts the transit on every centred call and the unit stays in its
cell in the walk arm's own instructions (Medium in play); the re-search counter `+0x78` rises only on centred calls. — MOVE-282, MOVE-REFRESH-012

## Reference map

| Reference | Contents |
|---|---|
| <a id="at-a-glance"></a><a id="the-movement-domain-move-dom-024028"></a><a id="the-search--R0053"></a><a id="the-substitute-goal-move-alt-018022"></a><a id="the-route--R0438-dynamic--R0437-static"></a><a id="structure"></a><a id="movement-domain-move-dom-024028"></a><a id="path-search--R0053"></a><a id="substitute-goals-move-alt-018022"></a><a id="route-extraction--R0438-dynamic--R0437-static"></a><a id="parameters--datamapreg-path-finding"></a> [Domains, path search and route extraction](search.md) | Admission, costs, search, termination and reconstruction |
| <a id="the-tick-order--what-first-means-move-tick-013017-move-id-016"></a><a id="the-step"></a><a id="coordination-between-units"></a><a id="tick-ordering-move-tick-013017-move-id-016"></a><a id="movement-step"></a><a id="what-the-cell-boundary-calls-do-terr-cellrec-146-terr-footprint-147"></a><a id="restored-actor-registration-and-the-reached-turn"></a> [Coordination, ticks and cell transitions](execution.md) | Reservations, refresh and cell entry/exit |
| <a id="the-rate-and-the-clock-it-runs-against-move-rate-029034"></a><a id="what-an-area-effect-can-do-to-movement-move-area-038"></a><a id="what-stops-a-mover-before-the-search-runs-move-gate-039-move-step-040"></a><a id="movement-rate-and-clock-move-rate-029034"></a><a id="when-the-group-term-is-set-and-when-it-is-not-move-gate-035037"></a><a id="area-effects-move-area-038"></a><a id="refresh-policy"></a><a id="pre-search-gates-move-gate-039-move-step-040"></a> [Movement rate and formation gates](rate.md) | Speed formula, timing quantization and group gates |

Runtime member offsets identify original in-memory fields. Wire offsets and
byte order are stated separately in the relevant layouts.

## Escort end, distances, swing counter and map rows (first game)

- A near search clears all labels before it writes its own, and the unit takes the first cell of the new route at each cell centre; labels of an earlier search steer nothing (MOVE-440, High / Medium).
- A unit that another unit's slot links into the world list (the raise of Control Spirit) stands at its tail. It gets its slot in the same pass, or in the next pass when the
  linking unit was the last of the list (MOVE-470, High / Medium).
- The walk takes the next unit before it runs a slot, and it unlinks a finished unit after its own slot, so no other unit is skipped or run twice (MOVE-471, High / Medium).
- At a mission start the party stands behind the map's units, in the order of its Player's list; a hire or a companion added in town only joins that list. After a LOAD the walk goes
  by Player, Group and member (MOVE-472, High / Medium).
- First game: thirteen more routines are not reached in play (Medium), among them one that would take a spell out of a spell book and one that adds a good to a map's loot record. (MOVE-511, High / Medium)

- First game: taking a thing off a list of the world where it does not stand leaves the list as it is. When it stands twice only the first place goes (MOVE-521, High).
- First game: the world's lists have no limit of length. Places come in blocks of ten. A freed place is used next and memory goes back when the list is empty or ends (release read in one list class; Medium for the others) (MOVE-522, High / Medium).

- First game: 65,535 numbers exist for units, structures and other things, given lowest first. An order finds a target or a unit only by a number up to 32,767. With no number free the search leaves its table (whether play reaches either is Unknown) (MOVE-541, High / Unknown).
- First game: a freed place of a list goes to the head of the free chain, and the list's memory is given back when its last place is freed. This holds for 14 lists of one shape and for the keyed table that was read (MOVE-561, High, amending MOVE-522).
- First game: when a unit object ends, both route lists and the patrol points of its order block end with it and their memory is freed (MOVE-562, High, amending MOVE-137).

## Readings of routines without a claim, part t (first game)

- First game, hire list: the 15 units shown are made for the visit and stand in no list of the world. The hire or the building's end deletes them; a repeated list request before that leaves them in memory. Their 15 thing numbers come back only with the next game or a LOAD (TAVERN-241, High).
