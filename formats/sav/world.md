# SAV world, terrain and session

[Format reference](format.md) · [Document](document.md) · [Token](token.md)

These records exist only in the document's nonzero world-present arm.
The external ALM supplies the baseline map; SAV supplies overlays, state and
file-local relations. — SAV-SHAPE-023, SAV-LOAD-057

## Load order

A Load click in a running session first tears that session down: the
session teardown `R0826`, then the server destructor `R1540`, then the
Players and Groups. Between them they delete the dead-actor list, world
`+0x2c` and each Group's member list element by element through `L09224`,
whose read of the element's vtable at `L17260` can fault when an element
was freed while still linked. The target file is opened after these calls.
Group deletion in play and the per-tick reap of world `+0x2c` also reach
`L09224` and were not excluded as sources of the observed fault. That the
observed fault was in the teardown is an inference (Medium), as is the
explanation of a fresh process loading the same file by having no session to
tear down. Which list held the faulting element is Unknown. — SAV-1387

1. Deserialize live Player/Group/actor graphs.
2. Deserialize dead actors.
3. Rebuild the global actor list.
4. Deserialize Buildings, then SpellEffects.
5. Construct the named map and ALM terrain; publish terrain.
6. Restore saved block rows, cell rows and terrain identity.
7. Restore session, then Sacks.
8. Rebuild triggers.
9. Run live-actor, then dead-actor post-load hooks.
10. Rebind object keys in every cell record.
11. Run session, then SpellEffect post-load hooks.

The Building and SpellEffect lists each load a count and then read and insert
that many elements; a count of zero builds nothing. The SpellEffect post-load
walk calls an element's slot `+0x24` only for a nonzero iterator result; the
iterator gives 0 for an empty list (SESS-239). LOAD adds a node per reference
without a test for a duplicate. The caster of a SpellEffect is
not saved. A standing Building keeps its saved body fields and has no effect
object created by the load; the factory that picks the SpellEffect constructor
on LOAD is not identified. A structure that cast from type-9 entries has no
caster after the load and casts nothing (seen in two EN runs; UNIT-615). Whether a
standing Building creates effects by another route is Unknown. — SAV-1439, SAV-1011

In an EN run reloaded AreaEffects ticked with a null caster after LOAD (Medium: one run). — MAGIC-730, SAV-1011. The spell pays nothing after LOAD; the kill award follows the credit saved in the victim and pays only a character (type 0x21..0x3f) (MAGIC-1099).

Saved cell rows overlay ALM-created rows before Sacks load. Cell identity
repair waits until Sacks and triggers exist. Actor/Building/SpellEffect keys
are already bound before terrain construction. — SAV-CELLLOAD-108,
SAV-CELLLOAD-109

The shared map builder's actor-key index takes existing pointers from the
global actor manager, dead manager and each Player's actor collection. Its
three local passes use actor `+8` as the key and do not filter by health or
death stage. This index is distinct from the ALM placement records; fresh
mission entry separately reaches the placement spawner. The selected
world-present LOAD route establishes no actor addition from a placement
missing from archived memberships. External
callbacks and the first ordinary tick remain open, so neither archive-only
population nor additive ALM spawning is an all-path rule. — SAV-1074

A key that is not in the index reads as 0. The binding after a LOAD cannot tell an actor gone from all three from an id
that never had a record; an actor still on one of the three populations resolves, dead or alive. — TRIG-229

## Block array

```text
u16 count
count * u32: (packedCell << 16) | (dynamic << 8) | static
```

| Part | Rule |
|---|---|
| packedCell | 256-stride index `(row<<8)\|col` |
| Store order | Strictly increasing, sweep window `[0x0807,0xedee)` |
| Inclusion | Only cells with `dynamic > 0x0f` |
| static byte | Terrain `+0x10000` plane |
| dynamic byte | Terrain `+0x20000` plane |

Bits 0..3 are map block bits, bits 4/5 runtime flags and bits 6/7 occupancy
bits, appearing in the dynamic plane in the observed records. This is a delta:
map-only low block bits and cells outside the sweep are omitted. Construct
ALM planes first, then apply the saved rows. A zero baseline loses terrain
blocking. — SAV-BLOCK-011, SAV-BLOCK-012, TERR-PASS-049, TERR-PASS-053

Dynamic bit 0x10 on a cell inside the border is the mark of a damaging area or
blast. It is saved and restored, has no timer and closes no cell. The border
rows `1f/1f` hold the same bit and are no mark. — SAV-1838

Of the shipped spells only Wall of Fire (area) and Fire Ball (blast) set it. — MAGIC-900 (High / Medium)

At mission start the array is consistent with the placed objects. In 9
distinct restart-slot files (5 maps; 5 original-authored by class, 1 resave of
project input, 3 unclassified), saved at sub-tick 1, full tick 0, every row
equals the row predicted from the ingest plus the saved Buildings, the saved
live actors' footprints, the type-9 cell casters and the saved Sacks: the
8-cell border (`0x1f`, 16,449 of 18,102 rows, a constant) and one row per cell
record (1,653), nothing else. Independent of the save: the border, the ingest
base bytes, the type-9 casters and the Building and Sack anchors (checked
against the map). Taken from the save: Building sizes and masks, actor cells,
masks and footprint side. The record set and bits 5, 6 and 7 therefore show
the save agreeing with its own objects, not a prediction from the map. Bit 5
marks the record and dynamic bits 6/7 the occupant. Bits 0 and 2 off the
border come from the ingest or the structure `|5` arm; a row clears an ingest
low bit only on a structure cell the `&0xfa` arm opens. The cell table holds
the same record set: baselines equal the ingest bytes, with cost from the
map.reg `Cost` values (376 baselines discriminate the cost source), layer
counts are 0, and the tail `+2c..+33` is a type-9 caster's six bytes or zero.
EN and RU give identical results. — SAV-1223, SAV-1224, SAV-1225, SAV-1226

Against the install alone (the map, `map.reg` and the `Data.bin` Buildings
rows, nothing from the save), the 9 restart slots match (High for the 6 streams of classified
authorship on maps 20, 10, 41, 30; Medium for the 3 streams without class, map 141
twice and map 30) on every row and
record that no live actor occupies: 17,607 rows equal, 0 predicted rows
missing, and the 487 saved-only rows and records plus 8 differing rows all on
actor cells. 421 of the 443 live actors stand on their type-6 record's cell; the other 22 are
domain 1, origin Medium.
Over 62 decoded documents with a world half, every saved Building has its
type-4 anchor and its install size and Present mask; Pass equals the install
in all but 8 files without an authorship class, where Pass equals Present on
every Building. 23 documents at head (0,0) carry no world half. — SAV-1248,
SAV-1249, SAV-1250

Water (terrain class 8) is blocked at ingest by a hardcoded test, never from
the registry `Pass*` values — but not independent of this array: LOAD applies
every saved row's static/dynamic byte raw over both planes after ingest, so a
saved row covering a water cell with static bit 0 clear would make that cell
passable at runtime, the same way a generated document's rows are already
shown overwriting the ingested border. One substituted mission-10 document,
already correct on every other block-array rule above, was reported
impassable by a native check; two other substituted documents in the same kit
carried rows over the same range and were not checked for water. Whether the
array's own sparse override ever locally clears a water cell in a shipped or
generated document is not cross-checked against that map's own water cells.
— SAV-1103

The original writer has a fixed u16 count here, unlike the following table.
No wide-count arm is specified for this array. The fixed sweep window does
not expand for a wider map. — SAV-BLOCK-011, TERR-PASS-053

A written mission document needs these rows. One original resave of a
generated document carried neither the record bit at its sack cells nor the
occupancy bit at the cells of actors that had not moved. On that contrast
(Medium), the original's LOAD does not derive either bit from a loaded cell
record. — SAV-1097, SAV-1098

Three consequences were observed on the original with generated mission-10
documents:

| Missing rows | Observed effect |
|---|---|
| border rows `1f/1f` and footprint rows `25/25` (static/dynamic; a 6,400-row zero-based array written instead) | buildings not drawn, together with a zero Building publication mask and type word; which field drives it is not separated — SAV-1093 |
| static bit 0x20 at the four sack cells (originals `20/20`) | the sack lookup fails: trigger `Get sack` sees no sack and fires at LOAD, and a click on a sack is refused. With the rows present, a click walks the hero to the sack and completes the pick-up, and the trigger fires on that pick-up. A pick-up issued while the hero already stands on the sack's cell can still succeed; occupation can restore the bit, though the timing in this case is Unknown — SAV-1097 |
| a row at every cell record (static `payload+1 \| 0x20`, dynamic `\| 0x40` with a ground occupant) | no unit collision; the rows restore it. Static 0x20 and dynamic 0x40 were not separated by any run. Dynamic 0x40 composes movement mask `0x41` directly; bit 5 (static 0x20) is in none of the three constructor-set masks, but it gates the cell-record lookup that dynamic bit 6/7 is recomputed from, so an indirect bit-5-to-collision path is not excluded — SAV-1098, SAV-1102 |

A dynamic 0x40 bit with no cell record is not visited by the recompute. Two foreign-written
mission-91 documents carry one at a cell with no unit; LOAD leaves it (Medium), and while it
stays a ground mover mask is blocked there. No tick routine found clears it without an
event at the cell: a mover that claims it, an occupant, a sack or an area effect (Medium). In 27
saves the original wrote, 19 cells look the same, and each is the claimed next cell of a live
mover; the cell of the two documents has no such mover (SAV-1811). The
mask predicate of TERR-PASS-051 stands; its domain naming was amended and its cell counts
superseded.
— MOVE-192, SAV-1098, TERR-STRUCT-069, TERR-PASS-051

A late corpse (stage 3 to 5) holds no occupant slot and no block bit, before the SAVE and after
the LOAD. The teardown empties the slot, LOAD copies records and rows as they are, and no slot of
27 saves labelled as the original's names one of their 113 dead-list entries. — SAV-1808, SAV-DEADLOAD-132

A click whose sack lookup fails (a cell with no sack, or one without static bit 0x20) sends
nothing to the client and starts no walk. The refusal text reaches the message line only when
the frame's phase field is 3, the host console panel (Medium); with phase 2 read as the
campaign (Medium), a campaign player sees no line (Medium). The refusal does not stop a walk
or fight under way (Medium), and the unit's reply plays at the click unless the
3000 ms voice stamp refuses it. The text is `Sack not found at ` with the decimal column, a
comma and the decimal row, the same in EN and RU.
— ITEM-250, TEXT-137, SAV-1097, MENU-112, SESS-PHASE-002 (partially retracted: one read is a range test, MENU-256)

## Cell table

```text
Count(n)
n * { u16 packedCell; raw payload[52]; }
u32 terrainIdentityKey
```

The hash at terrain `+0x540b4`, serializer `R1521`, writes two bytes from
node `+8` and 52 from node `+c` per record. The table itself has no additional
tail; the following dword belongs to the enclosing terrain serializer.
Cell keys match the block rows whose **static** byte has bit 5 in the promoted
relation. A writer must preserve that relation. — SAV-CELLREC-017,
SAV-TERRKEY-056, SAV-WRITERAUDIT-380

Payload offsets in the following table are hexadecimal.

| Payload offset | Width | Meaning / later rule |
|---:|---:|---|
| `+00` | 1 | Cost-plane baseline captured at creation; recomputation reads it |
| `+01` | 1 | Static-plane baseline captured at creation; recomputation reads it |
| `+02` | 1 | Occupied area-layer count; attach/detach recounts six slots |
| `+03` | 1 | Constructor zero; semantic consumer Unknown |
| `+04` | 4 | Movement-domain-1/2 actor key |
| `+08` | 4 | Movement-domain-3 actor key |
| `+0c` | 4 | Building key |
| `+10` | 4 | Sack key |
| `+14..+28` | 6 × 4 | SpellEffect keys indexed by map layer |
| `+2c` | 1 | Operation: nonzero except 26 arms entry casting; 26 arms relocation |
| `+2d` | 1 | Trigger power |
| `+2e..+2f` | 2 | Temporary-caster source X/Y |
| `+30..+31` | 2 | Relocation X/Y, read for operation 26 |
| `+32..+33` | 2 | Constructor zero; semantic consumer Unknown |

LOAD reads a zero-initialized 13-dword scratch, finds/allocates the node and
copies all 13 dwords. It does not clear the constructed hash: saved nodes
overwrite, saved-only nodes insert, construction-only nodes survive.
— SAV-CELLLOAD-109, SAV-CELLLOAD-110

After Sacks/triggers exist, `R1597 -> R1598` repairs all ten object dwords
in every node of that union. A hit replaces the key; zero/miss retains the
saved word. Other payload bytes remain unchanged. Entry operation/power/source
feed the temporary unit/cell caster; operation 26 reads relocation coordinates.
Residue meanings and aliased/computed consumers remain Unknown. `TRIG-CELLTAIL-035` is amended: its
sole-reader and shipped no-effect clauses are retracted.
— SAV-CELLLOAD-111, SAV-CELLLOAD-112,
SAV-CELLLOAD-113, TRIG-CELLTAIL-035. After a LOAD of mission 10 each of the two trap cells casts one Lightning per entry, and the trap stays.

The ground-actor key `+04` is bound like the other nine keys, by saved address
only. LOAD does not look at actor positions, so a record saved without the key
has no ground actor. — SAV-1835

LOAD attaches no Building footprint (Medium: indirect calls were not followed).
A cell names a Building only when the saved table does, and a key is accepted at any value. Building health is not
read by the recompute: health 0 opens nothing. At map load the attach adds
column and row without a bounds test and keeps 16 bits, so column 256 is column
0 of the next row; no shipped placement of known size reaches that case.
— SAV-1832

A record made for a Building alone has `+00` and `+01` from the planes, `+0c`,
and zero everywhere else. A resave copies the 52 bytes. A nonzero `+2c..+31`
comes from a type-9 map record or a script (Medium: direct calls). The original writes the Building
into a new record first and recomputes the cell after it; a record that already exists gets the Building without a recompute.
— SAV-1836

## Session block

After the cell table, terrain `R1360` writes its own u32 identity key and
LOAD binds it to the fresh terrain. Session then transfers exactly 4,374 bytes.
— SAV-TERRKEY-056, SAV-CELLREC-032 (its "unattributed" label is superseded by
SAV-TERRKEY-056; the `2 + 54 × count + 4` measurement stands), SAV-SESS-031

| Session-wire offset | Bytes | Runtime source | Meaning |
|---:|---:|---|---|
| 0 | 400 | `+bd34` | 100 signed trigger-result slots |
| 400 | 1000 | `+bec4` | Fire-once trigger latches |
| 1400 | 48 | `+08` | Performance timer of the step: start, end, frequency, elapsed, milliseconds, divisor, scaled time |
| 1448 | 400 | `+a828` | Zero in all 91 preserved world saves; 0 outside LOAD, from the setup; no reader but Serialize found |
| 1848 | 2508 | `+a9bc` | Template 1, 1, 0, 0 at block+0..3; self-pointer at block+4; 50×50 diplomacy matrix starts at block+8 |
| 4356 | 1 | `+a48` | Outside LOAD only stores of 0 found; no reader but Serialize found |
| 4357 | 1 | `+a49` | Outside LOAD only stores of 0 found; no reader but Serialize found |
| 4358 | 4 | `+a4c` | Count of timing passes, the divisor of the report's averages |
| 4362 | 4 | `+b3ac` | Win counter |
| 4366 | 4 | `+b3b0` | Outside LOAD 0 from the setup; its one store of 1 lies in a routine with no caller found |
| 4370 | 4 | `+b3b4` | Lose counter |

The timer, the count, the array and the bytes are stored into no unit, order or map cell in the code read. LOAD restores them, and a saved
divisor of 0 in the timer (session `+28`) would fault the order routine (SAV-1078). Each "only" is
Medium: it rests on a displacement census. — SAV-1868, SAV-SESS-031

The no-world branch has no session/trigger block. Outcome nevertheless survives
in Player `+3c`. — SAV-SESS-031, SAV-FLAG-027

A town save holds none of the 4,374 bytes: after the byte 0 comes the trailer.
— SAV-1831

The self-pointer is the session's address in the program that saved. LOAD
overwrites it, so any value is accepted. — SESS-272. The 400 bytes from `+a828`
are zeroed at setup and only the serializer names them (Medium for other
access). — SESS-273

In 29 labelled campaign saves of six maps matrix row 0 and column 0 are zero, and the block of the
Players holds the map's type-5 rows with 2 on the diagonal. Script action 10
and blows change single cells of that block, and the SAVE holds them (Medium for
the saved witness; no labelled file has a changed cell).
— SESS-271

### Timer fields in the 48-byte head

| Session-wire offset | Width | Session offset | Located use |
|---:|---:|---:|---|
| 1416 | 8 | `+18` | Constructor destination of the performance-frequency query |
| 1432 | 4 | `+28` | Unsigned divisor for the order routine's elapsed-counter calculation |

The retained order routine `R0016` fixes its timer base at session `+08`.
At `L09088` it divides the low 32-bit counter difference by session `+28`,
after clearing EDX. A nonzero divisor cannot overflow that unsigned quotient;
zero causes the local divide fault regardless of the counter difference.
SAVE and LOAD carry the field directly inside the raw head. This identifies
a local compatibility invariant, not a completed native LOAD trace or a
proof that LOAD leaves the field unchanged until this instruction. — SAV-1078

The retained constructor calls `R0124`, which queries the frequency into
session `+18` and stores helper `L09092`'s low return into `+28`. Its arguments
are that frequency and 1000. Interpreting the helper as unsigned division is
Medium: its body is outside the retained audit. All 26 session-bearing files
in the measured 23-EN/four-RU preserved-save population contain 10,000,000 and
10,000 at these two fields; the remaining EN file has no world/session.
These values are a bounded corpus observation, not a universal Windows or
cross-host SAV constant. Other head fields and later writers remain open.
— SAV-SESS-031, SAV-1079

## Session repair and trigger constants

LOAD restores every trigger slot before rebuilding the map's trigger programme.
Located literal slot writes cover 90..93: 90..92 at construction, 93 there and
at two runtime sites followed by check/pattern evaluation. Other established
slot accesses use script-selected indices; other literal slot writes remain
Unknown. Script action 1 also adds 1 to slot 90; the second such site is
reached by nothing found, and the clause of partially retracted `SAV-658` that
it runs is withdrawn. — SAV-650, SAV-658

During rebuild, check opcode `0x10002` writes node `+48` into the compiled
slot and advances it; `0x10003` does neither on the selected arm. Successful
normal checks/constants advance the slot; rejected normal checks do not.
Later `R1485` repairs session `+a9c0` (wire bytes 1852..1855) to the live
session address. It contains no register-array access and is not a call to
the adjacent register writer. Whole-LOAD execution, arbitrary indices and
unexpanded helpers remain separate boundaries. — SAV-710, SAV-711

After a complete mission LOAD on a fresh process, a firing check or pattern
reads this array in a state built from (1) the wholesale wire restore above,
run only while the global session pointer is still null, then (2) one slot
written at the binder's own advancing cursor for every check in the map's own
compiled data that uses opcode `0x10002`. A LOAD from the menu deletes the
old session first, so step (1) runs on a LOAD over a running mission too
(SAV-2007, Medium). Which slot(s) a specific map's own
triggers read, and whether that map's check data invokes the `0x10002` arm at
all, are per-map facts this composition does not supply. — SAV-1106
(partially retracted: the skip of the restore on a LOAD from the menu)

The session's archive routine reads fixed fields only. The script lists, tables
and arrays are not in the save; the binder builds them from the map in the new
session. No caller of the eleven container readers was found (Medium).
— SAV-2006

## Reconstruction inputs

| Source | Examples | Required treatment |
|---|---|---|
| Direct SAV state | Clocks, actors, dead state, session latches, campaign collections | Restore until a named consumer replaces it |
| SAV identity | Archive graph, terrain and cell keys | Bind after target objects exist |
| SAV overlay | Block/cell rows, Fog | Construct external baseline first |
| External definitions | ALM terrain, compiled triggers, Data pointers, MapPoint objects | Select by stored map/index/relation or class-specific branch |

The located positive routes require both SAV and external state. Joint
sufficiency for arbitrary reconstruction remains Unknown: constructor outputs,
opaque direct fields and the first computed ticks are unresolved. A different
route input independent of shape is not established by a fixed-bytes crossing;
the loader can select resume/fresh construction from SAV shape itself.
— SAV-RECON-268 (its universal Human saved-row clause is partially retracted;
Human binding follows SAV-ACTORBIND-544, its effects SAV-2198), SAV-RECON-269, SAV-RECON-270,
SAV-SUFF-302, SAV-SUFF-303

## Actor crossing and local cell refusal

Stage-zero reference repair does not center Position or reset the mover's
crossing bytes. Mover `+7c` uses hit-only identity replacement; the progress-3
arm can continue its saved step. First actual loaded scheduling remains
Unknown. — SAV-ACTORINPUT-547, SAV-HUMRESUME-460 (reference-repair shorthand
superseded by the field-specific rule), MOVE-STEP-040

| Operation | Located local behavior |
|---|---|
| Existing domain-1/2 entry | May dispatch its trigger before refusing occupied payload `+04` |
| New cell entry | Zero 52 bytes, capture current Cost/Static baselines, then take post-creation store path |
| Existing domain-3 entry | No corresponding entry-trigger dispatch |
| Footprint refusal | Stop iteration; retain earlier cell writes and mover caches already written |
| Detach | Clear any nonzero domain slot, even a different actor; missing node/zero slot refuses |
| Delete after successful clear | Requires four occupant slots, layer count and operation byte all zero; remaining tail does not retain the node |

Reusing a cell preserves its saved baseline/tail. These local operations do
not roll back earlier work. — SAV-CELLENTRY-582, SAV-CELLFAIL-583,
SAV-CELLLEAVE-584

The following cache offsets are relative to the mover at actor `+154`;
Position is addressed by actor `+10`.

| Coordinate | Entry cache / accessor | Successful-detach cache / direct source |
|---|---|---|
| Cell X | `+82`, cached low byte of `R0299(Position)` | `+86`, Position byte `+00` |
| Cell Y | `+83`, cached low byte of `R0300(Position)` | `+87`, Position byte `+01` |
| Sub-cell X | `+84`, low byte of `R0165(Position)` | `+88`, Position byte `+04` |
| Sub-cell Y | `+85`, low byte of `R0166(Position)` | `+89`, Position byte `+05` |

Entry caches Position cell X/Y in caller locals before `R1345`; its domain-1
inline read uses those argument low bytes, not mover `+82/+83`. After normal
return, the caller writes that call's AX to mover word `+72`, then writes
`+82/+83` and obtains full-coordinate low bytes for `+84/+85`. All five explicit
mover stores follow the call on every local normal-return CFG path. Virtual
callback effects and pointer stability remain Unknown. Those reads need not be
one atomic snapshot. Detach reloads Position after
recompute/optional removal and directly stores its four bytes in table order
at `L07123/L08168/L08169/L07124`.
— SAV-TOKENPOS-074, SAV-CELLFAIL-583, SAV-CELLLEAVE-584, SAV-1161

The step ignores detach/entry refusal before its centered cleanup. It can
empty the dynamic route at actor `+178` and clear progress/claim fields even
when the destination refused entry; the static route at `+15c` survives the
named instructions. SAVE then emits current Position12, both lists, mover180
and cell payload52 without reconciling the discrepancy. The lists precede the
mover on the wire. This is a conditional local result, not a safe authored
state or an original-resave observation. — SAV-CROSSNEXT-585

## Sack cell transitions

Sack uses Position `+02` as its cell key.

| Operation | Located local behavior |
|---|---|
| Register | Refuse Dynamic bit0; refuse an existing nonzero payload `+10`, even the same pointer |
| Reuse empty slot | Write Sack pointer without recompute |
| Create record | Zero52, capture current Cost/Static, set present flag, write Sack, recompute |
| Remove missing record | Return 0 |
| Remove existing record | Clear `+10` without zero/equality check, recompute, evaluate deletion |
| Delete empty record | Require four occupant slots, count `+02` and operation `+2c` zero |

Saved baselines must survive reuse. Other residue and individual layer pointers
are not separate deletion retainers. Successful deletion restores Cost/Static
baselines while preserving current Static bit4; it does not restore Dynamic
or clear Dynamic bit5 after recomputation.
— SAV-SACKENTRY-590, SAV-SACKREMOVE-591, SAV-SACKPLANES-592

The merge/create accessor also gates on Static bit5. Two named caller slices
ignore cell-removal return before later merge/append/transfer/destructor work.
A local cell result therefore does not establish a complete item transfer or
next SAVE. — SAV-SACKCALLER-593

First-game Sack cell-record slot at SAVE: the cell-record serializer `R1521` writes the 52-byte payload raw, so slot `+0x10` is saved as the Sack live address for world-made and authored Sacks (`MOVE-338`, High / Medium).

In EN runs of mission 10 the Sack slot held the live address at mission start and after a drop; LOAD kept the Sack ids
and stored new addresses (MOVE-436).

## Cell-record misses and the first pass after LOAD (first game)

- A cell-record key the identity map does not hold stays in place as the saved nonzero number: neither 0 nor a fault. A saved
  Sack id is marked used again in the id bitmap (SAV-1788).
- A mid-crossing actor is first scheduled by the actor walk of the first sub-tick after the LOAD, in
  a process that owns the simulation (SESSION-223,
  SAV-CROSSNEXT-585).

## An effect laid and not yet run

- First game: a SAVE between the laying of an effect and its first run writes it as a PointEffect of the world list, with the child Effect and the target's old key and without the caster. The first effect pass after LOAD applies it (SAV-1989, High / Medium: no original file shows that interval).
- First game: saved arrays and lists come back in their old order. In a saved keyed table each chain comes back reversed (Medium that all 12 tables do so). A count is a word; 0xffff is followed by the count as a dword (SAV-2012, High / Medium).
- First game: a SAVE keeps the block bytes and the cell records, each with at most one entry for a cell. The world object's five other cell containers are not saved: four were found unused (Medium), the fifth is the scratch list of the search for a cast's cell (SAV-2013, High / Medium).

## Ten named questions about the first game

- First game, start files of missions 10, 20, 30 and 41 as the original writes them: 29 fields have no origin found; many Unit and Human fields are tied to the map and `Data.bin` only by repeating for one map record and row (Medium). Free for a writer, for no constructor read stores them (Medium): position `+06` of every object; Unit `+bc`, `+bd`, `+12a`, `+12b`, `+6c`; Building Token `+0c` and `+46`; Sack Token `+08`, `+0c`, `+0e`. In the Groups of player 1, `+1c` and AI `+0a`, `+0b`, `+24`..`+2c`, `+44`, `+48` are left from before (writer Unknown). The cost and height planes are not in the file (SAV-2017, High / Medium).
- First game: no list or table of a running script goes into a save: the script's archive routine moves fixed fields, and no call of the containers' writers was found (Medium). They are built again from the map, and a running script does not change them (Medium). One keyed table class of the script is never made (TRIG-388, High / Medium, amending SAV-2006).

## Readings of routines without a claim, part t (first game)

- First game, LOAD: the script finds a dead unit still, because the list of dead is one source of its number table. A name that is gone drops the condition or instant, and later conditions move up a slot, off their saved values, which the next pass writes anew. The fired-once flags are kept by the trigger's place and do not move (TRIG-403, High / Medium). The join moves the actor into a new group. A shipped loss of the named group by transfer remains unverified.

## ROM1 program paths

Privileged pickup takes the sack from the list and asks no bit (MENU-108). Ordinary lookups test bit
5 even at the actor’s cell. Occupation can restore it through the found-record refresh of AI-943.
Why the quick pick-up in a generated document worked is Unknown. (SAV-1097)

A miss exits before the pickup setter, so a walk or fight under way goes on (Medium; AI-1018,
AI-1223). A hit clears actor +0x54 and sets +0x50 to 2 before later pathfinding. Whether a blocked
route is told to the player is Unknown. (ITEM-250)
