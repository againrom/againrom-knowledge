# DAT — `Data.bin`, the placeable-definition database

Claims about `world.res:data/data.bin`, the database at runtime `L02110` that
resolves every ALM placement to its parameters (`ALM-CLS-036`, `ALM-CLS-038`).
Spec: [`formats/databin/format.md`](../formats/databin/format.md). Format of this
file: [registry.md](registry.md).

## Loading and wire grammar

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-LOC-001 | The placeable-definition database at `L02110` loads from `World\Data\Data.bin`, shipped as the archive node `world.res:data/data.bin` (88 327 B). | High | ● active (amended) | [EXP-0049](../experiments/EXP-0049-placeable-db/) |
| DAT-OBJ-002 | The database holds eleven by-value collections; every entry begins `{vptr, CString name, CDWordArray params}` and its size depends on the element class. | High | ● active (amended, partially retracted) | [EXP-0049](../experiments/EXP-0049-placeable-db/), [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| DAT-GRAM-003 | `Data.bin` is eight serialized groups of column titles and entries, and this grammar tiles the shipped file with 0 residue. | High | ● active | [EXP-0049](../experiments/EXP-0049-placeable-db/) |

### DAT-LOC-001

- `R0679(this=L02110, "World\Data\")`, called at `L03285` and
  `L03286` with that literal prefix, calls `R0680`. It opens a loose
  `<path>Data.bin`, else the RES node `"World\Data\Data.bin"`, prints
  `"Loading static data."`, wraps a load-mode `CArchive` and runs the database
  Serialize `R0681`.
- When neither exists it prints `"StaticData files not found"` and
  `"Parsing .csv files"`, and `R0682` parses eleven CSV tables:
  `Spells Armors Materials Shapes Magic Weapons Shields "Magic Items" Units Humans Buildings`
  (`.csv`, `;`-separated, `rem` rows and `goto` skipped). It then prints
  `"Writing new .bin file"` and `R0683` rewrites `Data.bin`. No CSV
  ships.
- No `.reg` file is read on the path: the database is not a registry
  projection.
- A guard at `this+0xf0` makes the load run once.

**Confidence.** High. Every hop is a named call next to its own string.
`EnumRefs refto:L02110` on the repaired function table returns 45 hits in 25
owners, 0 in orphan or undisassembled code; the two `World\Data\` callers are
the only owners that reach `R0679`.

**Amended.** By `DAT-LIST-035`: a `rem` line is skipped but takes a row number, and `goto` sets the next row number to 26. `rem` is a word of Spells, Units and Humans only, `goto` of Units only.

### DAT-OBJ-002

- Collections sit at `L02110 + {0x00 Materials, 0x14 Shapes, 0x28 Shields,
  0x3c Armors, 0x50 Weapons, 0x64 MagicItems, 0x78 Magic, 0x8c Units,
  0xa0 Humans, 0xc8 Buildings, 0xdc Spells}`. Each collection object is 0x14 B.
  The CSV parser's per-table advance of the collection pointer by that offset and the Serialize use the same
  displacements. There are eight element classes.
- Every entry begins `{vptr @+0x00, CString name @+0x04, CDWordArray params @+0x08}`.
  The array's `pData` sits at entry `+0x0c`: this is the u32 parameter array at
  `+0x0c` that EXP-0037 reported.
- Entry size by class: buildings and magic 0x1c (the bare base); spells 0x20
  (+1 CString); units and humans 0x30 (+ a CStringArray of 2 or 10 strings);
  armors, shields and weapons 0x3c (+10 raw bytes + a CStringArray at +0x28);
  magic items 0x40; materials and shapes 0x68 (name + 9 doubles, no params).
  The constructor, vtable and `vt+8` Serialize of each class are tabulated in
  the evidence excerpt §4.
- Elements are stored by value (`elementAt = base + i×size`), so a definition
  handle passed on is `entry+4`, the name field.

**Confidence.** High. Each size is the constructor's own stride
(`R0684`-family SetSize `×0x30/0x1c/0x20/0x3c/0x40/0x68`), and each
Serialize body was decompiled. The collection-to-offset map appears twice: in
`R0681`, and independently in `R0682`'s per-CSV arms.

**Amended.** EXP-0037's "each entry 0x30 bytes" described only the two
collections it saw; the building entries at `L02102` are 0x1c.

The second-array dword interpretation is retracted by DAT-STRARRAY-022.
The row size, first numeric array, masks and collection identities stand.

### DAT-GRAM-003

- Eight groups in fixed order, the serialize order of `DAT-OBJ-002`:
  A Shapes+Materials, B Magic, C Armors+Shields+Weapons, D MagicItems, E Units,
  F Humans, G Buildings, H Spells.
- Each group starts with a CStringArray of the CSV column titles: u16 count and
  length-prefixed CStrings, MFC `CStringArray::Serialize` on a per-group static
  (`L03287/L03288/L03289/L03290/L03291/L03292/L03293/L03294`).
- Then each collection writes a u32 entry count (`R0685`/`R0686`)
  and its entries through the element's virtual `vt+8`: `[CString name]` and a
  per-class payload. A param array is a u16 count followed by raw u32s.
- Groups C–H skip entry 0: it is allocated, never serialized and never matched,
  because the loops run from 1. Every consumer index is therefore 1-based, and
  `R0487` returns `count−1`.
- Shipped counts: 5 shapes, 16 materials, 50 magic, 30 armors, 9 shields,
  27 weapons, 49 magic items, 118 units (56 parameterised), 215 humans (210),
  66 buildings, 28 spells. The walk consumes 88 327 of 88 327 bytes with 0
  residue (`tools/placedb -mode parse`).

**Confidence.** High. The grammar is transcribed from `R0681` and the
eight Serialize bodies, and the tiling rejects the live rivals: u16 collection
counts break 0x66 bytes in, u32 param counts break in the first parameterised
entry, and serializing groups C–H from 0 over-reads. Exactly one width and base
assignment closes, and it is the one the instructions spell.

## Parameter slots and actor creation

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-SCHEMA-004 | Column titles name the parameter slots: parameter `i` is CSV column `i+1`, and an empty cell stores −1. | High / Medium | ● active | [EXP-0049](../experiments/EXP-0049-placeable-db/) |
| DAT-SCHEMA-007 | Every collection's titles map to slot numbers fixed by four instruments; `Data.bin` Units carries a unit's simulation numbers and `units.reg` its drawable. | High / Medium | ● active | [EXP-0072](../experiments/EXP-0072-unit-stats/) |
| DAT-HUMANS-008 | The Humans spawn streamer consumes 23 slots in order, and slot 16 reaches `actor+0x0e`. | High | ● active (amended, partially retracted) | [EXP-0104](../experiments/EXP-0104-combat-columns/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |
| DAT-HUMANS-009 | Humans rows carry no absorption, protection, resistance, physical-damage or attack-kind column; those exist only in Units. | High / Medium | ● active | [EXP-0104](../experiments/EXP-0104-combat-columns/) |
| DAT-ACT-006 | Actors are created from the database through a Humans arm and a Units arm, and a −1 parameter keeps the constructor default. | High | ● active (amended, partially retracted) | [EXP-0049](../experiments/EXP-0049-placeable-db/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |

### DAT-SCHEMA-004

- The extra string fields (equipment lists) are parsed from the row's last cell
  (`R0687`, `,`-split with `{...}` groups). Numeric cells go to
  `params[col−1]` (`R0688`). An empty cell stores −1.
- For the two tables the simulation consumes, the spawn streamers
  `R0657` (humans) and `R0180` (units) read the slots in order
  into named actor fields; the full maps are in the evidence excerpt §7.
  - Humans: `0x10 typeID` (the `ALM-CLS-038` search key), `0x18 serverID` (the
    type-6 `+0x10` id, `R0498`), `0x15 TokenSize → actor+0x49`,
    `0x16 MovementType → actor+0x4a`.
  - Units: `0x1d typeID` and `0x1e face` (the second search arm),
    `0x1f tokenSize → +0x49`, `0x20 movementType → +0x4a`.
  - Named actor fields also include HP → `+0x96`, speed → `+0x8c` and
    rotationSpeed → the mover's `+0xa`.
- Buildings: `0 sizeX`, `1 sizeY` (the `ALM-CLS-036` footprint pair),
  `2 scanRange → obj+0x48`, `3 healthMax → obj+0x44`, `4 Passability`,
  `5 BuildingPresent`. The two trailing titles (`Start ID`, `Tiles`) have no
  stored parameter: 6 params on 66/66 rows.

**Confidence.** High for the streamed slots and buildings params 0–3: ordered
reads into fields whose meaning other experiments pinned. Medium for the
title-only slots (`Passability`, `BuildingPresent` and the non-streamed tables):
the shipped schema names them, and their consumers are unread.

### DAT-SCHEMA-007

- `evidence/databin-slots.csv` (EXP-0072) lists each title of all eleven
  collections with its slot index under the `DAT-SCHEMA-004` law. For Units and
  Humans it adds the actor field, store width and instruction address the spawn
  streamer writes.
- A group's title array is one array shared by its sibling collections:
  `Armors + Shields + Weapons` share 18 titles and `Shapes + Materials` share 11.
  The `Shapes`/`Materials` element kind has no param array (its record is 9
  doubles, `R0689`), so those 11 are titles, not slots.
- The param arrays are full: all 56 parameterised Units rows carry exactly 55
  values and all 210 Humans rows exactly 26. Every title except the trailing
  string column has a stored cell on every row, in both shipped roots.
- Four instruments fix the slot numbering independently of the shipped titles:
  the two streamers' consumption order; `R0690`, which reads the same two
  slots as the displacements `+0x74`/`+0x78` (`0x1d·4`, `0x1e·4`);
  `R0691`/`R0692`, which fetch slot `0x21`/`0x17` on demand and
  land on each table's `dyingTime`; and `HERO-EQUIP-017`'s weapon fill, which
  reads slots 3/6/7/8/9 as `weight`/`@.physicalMin`/`@.physicalMax`/`@.toHit`/`#.deIrnce`.
- `units.reg` is the client drawable's record (`REG-UNITS-049`), and the
  simulation module never reads that class array (`REG-UNITS-061`); `Data.bin`
  Units is the simulation actor's. Three pairs that look like duplicates sit on
  different objects with different consumers:
  - `units.reg` `TileSize` is `CUnit`'s `vt+0x20`; `tokenSize` is the actor's
    `+0x49` footprint (`TERR-MOVE-054`).
  - `AttackDelay`/`ShootDelay` pace the drawable;
    `attackChargeTime`/`attackRelaxTime` are the simulation countdown
    (`HERO-CADENCE-023`).
  - `Dying`/`DyingPhases` name a corpse sheet (`REG-UNITS-050`); `dyingTime` is
    how long the corpse holds its cells.
- The join is `units.reg ID == Data.bin typeID` (`ALM-CLS-052`'s resolution
  rule, re-measured 33/34 by `tools/placedb -mode verify`). The tier `face`
  exists only on the `Data.bin` side.
- `gameversions/ru/WORLD.RES` is a different file (`8ba0d479…` vs `7b44c526…`)
  with a different `Data.bin`. Its Units collection agrees on every name, every
  equipment string and all 56×55 parameters: 0 differences. Humans differ on 16
  parameters over 6 slots: one row's skills, `typeID` on 8 rows and `face` on 4.

**Confidence.** High for the slot law, which is `DAT-SCHEMA-004`'s; this claim
adds two displacement-bearing instructions that carry the numbering without any
title. The `units.reg`/`Data.bin` division rests on `REG-UNITS-061`'s
enumeration of the class array's 99 references. Medium, unchanged from
`DAT-SCHEMA-004`, for the title-to-meaning reading of the eight tables whose
consumers are unread.

### DAT-HUMANS-008

- `R0657`, read whole, maps `0..3 → +0x84/+0x86/+0x88/+0x8a`;
  `4 → +0x96`; `5 → +0x9c`; `6 → +0x8c`; `7 → [+0x154]+0x0a`; `8 → +0xa5`;
  `9 → +0xbe`; `10..15 → +0xa8+2i`; `16 → +0x0e`; `17 → +0x4b`; `18 →` a dead
  local; `19/20 → +0x134/+0x135`; `21 → +0x49`; `22 → +0x4a`.
- Its second loop copies base skills for `i=1..5` only.
- Every helper skips a store on −1 and advances either way.
- The constructor later fetches gender slot `0x12`, but writes
  `gender+0x21/+0x23` only for a non-zero constructor-mode argument, so slot 16
  is not always overwritten. Mission 20's zero-mode actors keep the table values
  `0x17` and `0x0a` in original saves (`PARTY-M20-030`).

**Confidence.** High for the complete streamer map and the conditional
overwrite; the original-save words separate it from the unconditional reading.

**Amended.** The overwrite of slot 16 was first stated as unconditional; that
clause is retracted, and the 23-slot map and widths stand
([`retracted.md`](retracted.md), EXP-0192).

### DAT-HUMANS-009

- From `DAT-HUMANS-008`'s complete map, the Humans arm streams no
  `absorbtion`, no `prot Fire..Astral`, no `res.Blade..res.Shooting`, no
  `physicalMin`/`physicalMax` and no `attackKind`. These five column families
  exist only in `Units`; a consumer must not invent them for a Humans-arm
  placement.
- A human's damage comes from `HERO-COMBAT-011`'s derivation,
  `ftol(1.1^body / 20)` into both `+0xb4` and `+0xb5`, so the bare roll is
  `[d, 2d]`, plus whatever `Weapon::Equip` adds. Its absorption comes from
  armour alone.
- The one combat column the arm streams is `Defence`, slot 9 → `+0xbe`
  (`L03295`). `R0280`'s `memset(actor+0xbe, 0, 0x16)`
  (`HERO-ORDER-014`) overwrites it and the eleven bytes after it each time the
  recompute runs, replacing it with `reaction / 3`.
- `toHit` is not a column either: `+0xa6 ← +0xa8` makes it the `Skill.General`
  column until the same recompute replaces it with
  `ftol((1.1^body + 1.1^reaction) / 5)`.
- Corpus, both roots: 215 rows, 210 parameterised, 26 parameters each. Slots
  0…22 are streamed; 23…25 (`DyingTime`, `serverID`, `knownSpells`) are fetched
  on demand.
- Example, the row mission 1 needs: `serverID` 512, `M10_Brigands`, health 15,
  Body 5, Reaction 20, `Defence` 4, every skill 0, equipment `Wood Club` and
  `Leather Boots`, and no damage number anywhere in the row (`UNIT-M10-018`).

**Confidence.** High for the absences: the map is the whole routine, which has
no other store, so a column the streamer does not read is not stored. High for
the `memset`, a cited instruction in a routine read end to end. Medium that the
`Defence` column is dead in practice on an `.alm`-placed human.

**Unknown.** Whether `R0280` runs at spawn on the Humans arm. Every
equip path can reach it through `R0451`.

### DAT-ACT-006

- Humans: `R0497(new(0x1e8), entry+4=name, …)` calls `R0656`,
  which walks Humans from 1 by name, parks the definition at `actor+0x3c`,
  streams the params, resolves ten equipment strings and expands `knownSpells`.
- The stream writes slot 16 `typeID` to `actor+0x0e`. Only a non-zero
  constructor-mode argument makes `L03163` overwrite that word with
  `gender+0x21` or `gender+0x23`. Definition-id and explicit typeID placements
  pass zero; npc placements pass the exact `Hero` flag lookup (`PARTY-M20-031`).
- Units: the spawner's Units arm constructs through `R0501` and streams
  `entry+8`.
- Every stream helper reads `param[cursor++]` and skips its store when the value
  is −1, so an empty CSV cell keeps the constructor default.
- Buildings by name go through `R0693` → `R0694(L02102, name)`.

**Confidence.** High. The conditional, all three placement arguments, the
stream calls and the −1 gates are named instructions; mission 20 supplies saved
counterexamples to the unconditional wording.

**Amended.** The Humans `typeID` assignment was first stated as unconditional;
that clause is retracted, and the database lookup, equipment, spell and −1 laws
stand ([`retracted.md`](retracted.md), EXP-0192).

## Buildings, items and names

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-BLD-005 | The Buildings table is `structures.reg` re-keyed: entry index equals the `structures.reg` `ID`, 1..66. | High / Medium | ● active | [EXP-0049](../experiments/EXP-0049-placeable-db/) |
| DAT-MATMASK-020 | The ten raw bytes of a group-C entry are five `u16` material masks, one per `Shapes` row (tier). | High | ● active | [EXP-0144](../experiments/EXP-0144-item-pictures/) |
| DAT-ITEMNAME-010 | Item row names in `Data.bin` are identical on both roots, so the database neither localises nor stores an item's displayed name. | High | ● active | [EXP-0142](../experiments/EXP-0142-item-names/) |
| DAT-NAMES-016 | A `Data.bin` row name is an engine identifier, never display text, and is the same on both roots. | High | ● active | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| DAT-DOC-021 | `MagicItems[28]` is the document access item's data identity, but no Humans row can author it as starting equipment. | High | ✔ promoted | [EXP-0154](../experiments/EXP-0154-campaign-start/) |

### DAT-BLD-005

- The count is 67 with entry 0 skipped, which gives the `R0486` guard
  `kind ≤ count−1 = 66` and explains `ALM-CLS-036`'s 1-based rule.
- All 3141/3141 shipped type-4 `kind`s land on a named entry.
- `structures.reg`'s 66 IDs land on named entries in the same order. 44/66
  names are byte-identical case-insensitively; the other 22 paraphrase the same
  object (`"Goblin's Hut 1"`→`"Goblin Hut"`, `"Windmill 1"`→`"Mill"`,
  `"Saving Place"`→`"Multiplayer Church"`; full list in `evidence/verify.txt`).
  Two authored vocabularies name one roster.
- Values are committed in `evidence/databin-buildings.csv`, for example
  `Goblin Hut` 3×2, scan 4, HP 300, and `Church` 4×3, HP 30 000.

**Confidence.** High for the index law: the skip-0 grammar, the count guard,
3141/3141 and the ordered name agreement. The rival "ordered by something else"
has no surviving form when 66 ordered rosters agree name for name. Medium for
`Passability` and `BuildingPresent` as footprint cell masks: the value shapes
fit `sizeX×sizeY` bits, but the consumer was not read.

### DAT-MATMASK-020

- `DAT-OBJ-002` records the `Armors`/`Shields`/`Weapons` entry as
  `{vptr, name, params}` plus 10 raw bytes and a second dword array. The ten
  bytes sit at runtime `entry+0x1c`.
- The shop's candidate generator subscripts them by tier and tests one bit per
  material: at `L03296` it loads the 16-bit word at entry offset `0x1c` plus
  twice the tier, then (`L03297`..`L03298`) masks it with a single bit
  1 shifted left by the material index and skips the candidate when the
  result is zero.
- Ten bytes, five tiers, sixteen bits: every bit is addressable and none is
  spare. This is the only per-row constraint in the schema and was its last
  uninterpreted field.
- Corpus, both roots byte-identical: 367 bits set over the 66 parameterised
  rows; by tier `Common 79, Uncommon 97, Rare 80, Very Rare 73, Elven 38`; by
  material `Iron 24 … Bone 0 … None 41`. The five rows with no art, `BareHands`,
  `rem` and the three monster attacks, carry `0x0000` in all five words.
- The bits agree with the shipped `graphics.res` picture set on 5 280 of 5 280
  (row, tier, material) cells with 0 disagreements (`ITEM-PICT-050`).

**Confidence.** High. The six instructions are one read path with the stride,
the subscript and the bit test all named, and the reading is checked against an
independent artefact, the art tree, over the whole cross product.

### DAT-ITEMNAME-010

- All six name-bearing collections were walked on both roots under
  `DAT-GRAM-003`'s grammar: `Shapes` 5, `Materials` 16, `Weapons` 27,
  `Armors` 30, `Shields` 9, `MagicItems` 49. 0 of the 136 stored row names
  differ, and neither root has a high byte in them.
- The two `Data.bin` files do differ, on `Humans` parameters; the difference is
  not in these names.
- These names are the only strings a per-class definition carries. An item
  instance has three further degrees of freedom: its `+0x45` shape byte, its
  `+0x46` material byte and its class. The displayed name's source is
  `ITEM-DISPNAME-036`.

**Confidence.** High. A complete walk of both files with an exact string
comparison; the walk tiles both payloads with 0 residue.

### DAT-NAMES-016

- Measured over both installs (`evidence/databin-names.txt`): `Humans` has 215
  rows and `Units` 118. The name lists are identical `en` to `ru` row for row,
  and no name carries a byte >= 0x80 in either collection on either root. The
  longest name is 23 bytes in `Humans` and 15 in `Units`.
- 0 of 215 `Humans` names begin with `Hero`, and 0 of 215 contain a `.`: the two
  things `R0656` parses out of the name it is handed
  (`SESS-NAMEGATE-033`). The suffix grammar `SESS-HERO-014` reads therefore
  applies only to names the code composes, never to a shipped name.
- A display string would differ between the roots, as `TEXT-STRTAB-023`'s table
  does on 257 of 275 lines.

**Confidence.** High. Both roots, complete collections, name for name, on the
`DAT-GRAM-003` walk that closes with zero residue; the two absences are
exhaustive scans, not samples.

### DAT-DOC-021

- Both roots store row name `Quest Documents`, params `[-1,5]` and titles
  `Magic Items, Price, weight, Effects`, so the price is -1. The packed code is
  `0x0e1c`.
- All 215 stored `Humans` rows contain 909 non-empty equipment cells, with no
  exact or substring `Quest` match.
- The Humans equipment streamer constructs cell 0 as Weapon, cell 1 as Shield
  and cells 2..9 as Armor, so its positional grammar has no MagicItems arm.

**Confidence.** High. A complete both-root parse and the instruction-level
positional dispatcher.

## Weapon row payload

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-STRARRAY-022 | The group-C row's array at +0x28 is a CStringArray, not a second numeric array; all 27 shipped Weapons rows on each root have zero elements. | High | ✔ promoted | [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| DAT-WEAPCELLS-023 | EN and RU each store Weapons count 28, serialize rows 1..27 with 17 parameters each, and agree on the seven selected columns; Other Parameter is -1 on every row. | High | ✔ promoted | [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| DAT-CSVCELL-028 | Building Data.bin from CSV, the vtable-`L16852` row parser stores 0 for any nonempty Shape or Material cell, -1 for any empty cell when the third argument is 0, a keyword code for parameter 5 and atoi of other cells. | High / Medium | ✔ promoted | [EXP-0616](../experiments/EXP-0616-weapon-params/) |

### DAT-STRARRAY-022

`R2306` constructs the embedded object at row+0x28 through
`L12087`, which installs vtable `L16686`. Its Serialize slot +8 is
`L16687`. The row serializer `L16688` dispatches that slot at `L16689`.
The array serializer calls CString writer `L16690` once per element on
SAVE, and CString reader `L16691` once per element on LOAD. The writer
uses a stored string length and payload, rather than copying four raw bytes.
The four-byte stride at `L16692`/`L16693` is the runtime CString size.
Destructor `L16694` reaches `R2040`; its helper `R2041` destroys
each CString through `R1687` before releasing the array storage.

The complete EN/RU Data.bin walks measure zero elements on all 54 Weapons
rows. No shipped element value exists in that population. This corrects
DAT-OBJ-002's second-dword clause; the other clauses stand.

**Confidence.** High for the type and the empty Weapons population. The
constructor's own vtable store, the row's actual virtual slot, both string
archive operations and per-element string destruction exclude a raw-u32
wire array. The empty-file census alone cannot distinguish those types.
Evidence: native windows w03, w05, w07, w08, w09; the derived receipts,
observations and weapon cells of EXP-0606. No Ghidra census is claimed.

**Unknown.** Semantic use of a nonempty element, its interpretation by a
consumer and image-wide reader completeness. Settle by tracing every
embedded-array accessor to its owning group-C row and following a nonempty
element to a decision. The shipped empty population cannot settle that use.

### DAT-WEAPCELLS-023

`tools/weaponrow` consumes each root's complete 88,327-byte Data.bin with
zero residue. Both store Weapons count 28 and serialize 27 rows, each with
17 numeric parameters. The following distributions are identical per root:

| Slot and title | Values and row counts |
|---|---|
| 0 Shape | -1: 2; 0: 25 |
| 1 Material | -1: 5; 0: 22 |
| 4 Slot | -1: 1; 1: 26 |
| 10 absorbtion | -1: 5; 0: 22 |
| 16 Other Parameter | -1: 27 |
| 15 sutableFor | -1: 1; 0: 3; 1: 19; 2: 2; 3: 2 |
| 11 @.range | -1: 19; 4: 3; 5: 2; 6: 1; 8: 1; 20: 1 |

The per-row values and title measurements are `evidence/weapon-cells.tsv`
and `evidence/titles.tsv` in EXP-0606. Row 1 is BareHands, row 23 is rem,
and row 27 is Plasma Sword. A stored -1 is retained as a value; it is not
reported as an absent array or cell.

**Confidence.** High for this finite input population: established grammar
with DAT-STRARRAY-022's string-array correction, complete payload tiling,
explicit lengths, a synthetic nonempty-string boundary test and scratch
reproduction. EN/RU agreement is a locale comparison, not a second code
witness. These counts do not constrain modified tables.

### DAT-CSVCELL-028

The CSV line parser `R0688` is row vtable slot `+0x14`. For column
`c >= 1` it stores -1 into parameter `c-1` when the cell is empty
(`L16853..L16854`) when its third argument is 0; with a nonzero third
argument (`L16855..L16856`) it calls the row virtual for an empty cell
too. Otherwise it calls row virtual `+0x18`. The row class with constructor
`R2306` and vtable `L16852` binds `+0x18` to `R2308`:

- column 1 (parameter 0 Shape) or column 2 (parameter 1 Material),
  nonempty: stores 0 whatever the text;
- column 6 (parameter 5): keyword map from `blade` = 1 to `astral` = 0xf,
  an unknown keyword stores 0;
- every other column: the base parser `L16857`, which stores `atoi` of
  the text.

The path runs only when no Data.bin is present (DAT-LOC-001). The shipped
Weapons Shape and Material cells are only -1 and 0 (DAT-WEAPCELLS-023),
the two values this rule can produce.

The callers read push 0 as the third argument: `L16858`, `L16859`,
`L16860` and the `0051bb..0051bed` group. The variant `L16861`, called
by `L16862`, `L16863`, `L16864` and `L16865`, is neither read nor
excluded.

**Confidence.** High for the parser body, the vtable binding and the stores,
read on the single EN/RU image. Medium for the application to Weapons rows:
no cited claim and no evidence file ties the Weapons collection or its row
constructor to vtable `L16852` (DAT-STRARRAY-022 names the constructor
`R2306` for the group-C row, not the Weapons collection), and the -1 rule
holds only for the callers read with third argument 0. The equality of the shipped values is
consistent with the rule; it is not a second witness.

**Unknown.** The text the original authors had in those cells. The shipped
Data.bin keeps only the stored values.

## The `.csv` route: damaged files, cell words, lists and name lookups (EXP-0770)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-LOAD-032 | ROM1 reads no version in Data.bin. A library archive error, as from a short file (Medium), logs "Invalid or outdated ...Data.bin" and stops the load with no `.csv` fallback. One missing `.csv` stops the text load and no Data.bin is written. | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |
| DAT-CELLTEXT-033 | ROM1 reads `.csv` cells of Materials and Shapes with `atof`, an empty one as 0.0. Elsewhere an empty cell is -1 and text goes through `atoi`, save for word columns of Weapons, Armors, Shields, Units, Humans, Buildings and Spells. | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |
| DAT-PARENT-034 | ROM1's loader of named records with a "Parent" has no direct caller or stored address (Medium: computed calls). It copies no field from the parent: it stores the parent's row number, and finds only an earlier parent. | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |
| DAT-LIST-035 | In ROM1's `.csv` tables only Units and Humans have an equipment list, of 2 and 10 entries; entries past that are dropped. The titles are the file's first line and the loader never compares them, so another column order changes the values. | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |
| DAT-NAMEROW-036 | ROM1's lookups `L24508` (Humans) and `L24509` (Units) return the last row of that exact name, or 0. `.ini` outposts use the row; groups test it for 0, then search upward: Humans from row 1, Units rows 26, 27, then 63 up. | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |

### DAT-LOAD-032

Windows `evidence/nav/r12-rom1/q9-*.txt`, `r13-rom1/q9-*.txt`, `r14-rom1/q9-*.txt`, `r19-rom1/q9-trymap.txt`; handler types `evidence/census/exetables.txt`.

- Version. The reader `R0681` reads its eight groups by their counts. It compares no signature, version or size. A file of another version that still parses is used as it is.
- Archive error. `R0680` catches `CArchiveException*` at `L24510`, builds "Invalid or outdated " with the path and "Data.bin", and returns 2. `R0679` returns 2. The loaded-once word +0xf0 stays 0. Groups read before the error stay in memory.
- Another exception, such as one of memory, is not caught there.
- No Data.bin at all: result 1, the texts "StaticData files not found" and "Parsing .csv files", then `R0682`.
- A missing `.csv`. Each of the eleven opens tests its result (`L24511`). The first miss logs "Error - file <name> not found" and returns 1 at once. Tables already read stay in memory. "Error loading .csv files" follows, the word stays 0 and
  `R0683`, the writer of Data.bin, is not called.
- After it. The main menu opener `R0816` ignores the result. The start of a game calls the loader again (`L24512`), gets the same result and gives up: `R1304` clears the frame's word +0x6b8.
- Where the texts go. `R1347` posts message 0x471 to the window in `L06446`, the message line.

**Confidence.** High for the results, the texts and the type of the handler. Medium that a short file raises that type: the library's archive reader was not read whole.

**Unknown.** What is visible. Run: a copy of the EN install with a loose `World\Data\Data.bin` cut to half; start, New Game; read the screen after the start of the mission.

**Extends.** `DAT-LOC-001`.

### DAT-CELLTEXT-033

Windows `evidence/nav/r15-rom1/q10-*.txt`, `r16-rom1/q10-*.txt`, `r17-rom1/q10-strcmp.txt`, `r20-rom1/q10-*.txt`, `r26-rom1/q10-*.txt`, `r28-rom1/q10-mireader.txt`; classes, letters and words `evidence/census/exetables.txt`. Column n is title n of the table; the name is title 0.

| table, column | accepted | other nonempty text |
|---|---|---|
| Weapons 1 `Shape`, 2 `Material` (also Armors, Shields) | none | 0, whatever the text (`DAT-CSVCELL-028`) |
| Weapons 6 (also Armors, Shields) | the words of `DAT-CSVCELL-028`, exact | 0 |
| Units 14 `attackKind` | "Poison" 1, "Cold" 2, "AP" 3, exact | the cell keeps the value it had |
| Units 49, 51, 53 `Spell 1..3` | the name of a Spells row, exact: its row number, the last such row winning | 0 |
| Humans 26 `knownSpells` | a mask, below | 0 when shorter than 20 characters |
| Buildings 5 `Passability`, 6 `BuildingPresent` | a mask, below | |
| Spells 3 `Sphere` | first letter F 1, W 2, A 3, G 4, I 5, capitals only | 0 |
| Spells 5 `Spell Target` | "Unit" 1, any letter case | 2 |
| Spells 6 `Delivery System` | "Spell Effect" 2, any letter case | 1 |
| Spells 9 `Distribution system` | "Point" 1, exact; else a part "Round" 3, "Long" 4, "Phase" 5, exact case, not at the start of the text | 2 |
| Spells 14 `Apply on Unit Method` | "Hang On Unit" 2, any letter case | 1 |

- Empty. For every table but Materials and Shapes the line reader `R0688` stores -1 without calling the cell reader, because the row readers pass 0 as its third argument. The arms for empty text inside
  the cell readers are not used on that route.
- Materials and Shapes. Their row reader `L24513` passes the row's array of doubles (+0x20) there (`L24514`, `L24515`). Every cell after the name then goes through `L16857` (`L16855..L24516`), empty text
  included, which calls `R2339` (`atof`) and stores a double: an empty cell is 0.0 and "1.5" stays 1.5.
- `knownSpells`. The length test comes first. Then spaces are removed. Characters 1 to 31 count; character k sets bit k when it is a capital letter A to Z. Bit 0 is never set. A digit 1 sets nothing.
- Buildings masks. Characters 0 to 31 count; character i sets bit i when it is "1". Spaces are not removed and take a place.
- Spaces. Only `knownSpells` is trimmed; no other cell and no name is. "Poison " is not "Poison". `atoi` itself skips leading spaces and gives 0 for a word.
- Classes. `R0682` sizes each table through one routine, which ties it to its row class: Units `L24517`, Humans `L24518`, Buildings `L24519`, Spells `L24520`, Weapons, Armors and Shields `R2308`; Materials, Shapes and Magic use the plain reader `L16857`, and Magic Items reach it through `L24521`.

**Confidence.** High for the words, the masks and the classes. Medium for the titles of the columns: they are those of the shipped Data.bin, and no `.csv` ships.

**Extends.** `DAT-CSVCELL-028`, whose link to the Weapons table is read here, `DAT-SCHEMA-004`, and `MAGIC-SHAPE-008`, whose words were Unknown.

### DAT-PARENT-034

Windows `evidence/nav/r16-rom1/q11-*.txt`, `r21-rom1/q11-differs.txt`, `r23-rom1/q11-names.txt`; call lists `r16-rom1/q11-callers.txt`.

- Reach. `L24522` is called at `L24523`, in `L24524`. `L24524` and `L24525` have no call and no pointer in the image. The game reads the Humans table through `DAT-LOC-001`'s route.
- Parent. The text of the key "Parent" is looked up by name in the Humans table (`L24508` on `L02111`); the row number, or 0 when none matches, goes into the first number of the record. No parent field is read here.
- Order. `L24524` makes all rows first and names each when it reads it. A parent that stands later has no name yet, so the result is 0.
- "nothing", or an absent key: the number is left as the row constructor set it. The word is compared exactly.
- Weapon and Shield. "nothing" or an absent key adds an empty text to the equipment list. Armor is a list of texts; it is added when it holds any.

**Confidence.** High for the body. Medium that it is not reached: a computed call is not excluded.

### DAT-LIST-035

Windows `evidence/nav/r14-rom1/q17-*.txt`, `q9-load-*.txt`, `r12-rom1/q9-spells.txt`, `r20-rom1/q17-*.txt`, `r24-rom1/q17-strrchr.txt`, `r25-rom1/q17-strrchr2.txt`, `r26-rom1/q10-rows-b.txt`, `r28-rom1/q17-magicitems.txt`.

- Limit. `L24526`, Units, passes 2 and `L24527`, Humans, passes 10 to the splitter `R0687`. Each has one call (`L24528`, `L24529`).
- Text. The list is what follows the last `;` of the line. With no `;` in the line it is the whole line.
- Split. At commas. An entry with `{` ends at the next `}`, commas inside included, and the character after `}` is dropped. Spaces before an entry are removed, spaces after it are kept.
- Spells (`L24530`) and Magic Items (`L24531`) keep what follows the last `;` as one text. They do not split it.
- An empty entry is stored as an empty text and takes a place. Entries the line does not give are empty.
- Titles. `L24511` reads the first line of each file. Row 0 splits it at `;` (`L24532`) and that array goes into Data.bin. The loader stores cells by position.
- Shared titles. Armors, Weapons and Shields share one line and the last read, Shields, wins; Materials and Shapes share one, and Shapes wins.
- Rows. A line shorter than 2 characters or starting with `;` is skipped and takes no row number. In Spells, Units and Humans a line starting with `rem` is skipped but takes a row number, so that row stays empty. In Units a line
  starting with `goto` sets the next row number to 26. Both words are compared in exact case; no other table tests them.

**Confidence.** High for the bodies. Medium for the use: no `.csv` ships.

**Amends.** `DAT-LOC-001`: a `rem` line is not simply skipped, and `rem` and `goto` are not words of every table.

### DAT-NAMEROW-036

Windows `evidence/nav/r15-rom1/q18-*.txt`, `r16-rom1/q18-*.txt`, `r17-rom1/q18-*.txt`, `r23-rom1/q18-*.txt`.

- Comparison. `R0750` compares every byte: letter case and spaces count.
- Outposts, `R0474`. The name is looked up in Units, then in Humans; the row goes to the outpost's production (`L17038`). With 0 from both, the line "Invalid outpost production!" is written and the outpost is still made, without production.
- Groups, `R0062`. A Units row other than 0 makes a unit (`R0501`), 0 makes a human (`R0497`). Neither gets the row number; each searches again by name, upward.
- That second search. Units: rows 26, 27, then from 63 up (`R0184`); a name that stands only elsewhere gives the line "Invalid unit <name> created". Humans: from row 1 up (`R0656`); no row, no line.
- `L24522` also calls `L24508`, but is not reached (`DAT-PARENT-034`).
- Neither lookup serves item names or starting equipment.

**Confidence.** High for the lookups and their callers. Medium for what a unit without a row is in play: not followed.

**Unknown.** That unit. Run: a copy of the EN install with a mission `.ini` whose group names a unit "Nobody", that mission from New Game; read the message line and the map.

## Routines that nothing calls (EXP-0781)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-044 | Thirteen whole routines of ROM1 that were tested are reached by no call from live code and no stored address: among them a writer of .ini texts, a table writer and reader and a change of the display driver. Computed calls are Medium. | High / Medium | ● active (branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/) |

### DAT-044

Census `q13-*` of `evidence/windows.tsv`: direct calls and branches in the decoded code, and dwords at every byte offset of every section.

| Routine | What it would do |
|---|---|
| `L24842` | write a loaded table as an `.ini` text, with the message "could`t open ini file." |
| `L24843`, `L24844` | write and read a square table of dwords |
| `L24845` | load the pictures of every unit without a mark |
| `L24846` | spread a line of text to a width |
| `L24847` | test a text for a name with and without a prefix |
| `L24848` | make the text "All right" |
| `L24849` | open a message box with a given text |
| `L24850` | change the display driver and mode, with the message "Failed in ChangeDriver." |
| `L24851` | draw a frame of shaded edges; it is called only by itself |
| `L24852` | send record 0x05 |
| `L24853`, `L24854` | text helpers, called only from the body of the `Data_updated.lst` export, which no entry reaches (`ITEM-232`) |

The descriptions of `L24847`, `L24848`, `L24851`, `L24850`, `L24852`, `L24853` and `L24854` are finding aids from the registry listings; no committed window holds these bodies. The claim rests on them only for the census.

- So the `.ini` writer `L24842` does not run, and its copy of "could`t open ini file." is not shown by it. A second copy of the same text is used in `R1398`, whose reach this census did not test.
  "Failed in ChangeDriver." is not shown by `L24850`.
- Two routines asked for beside these are live: `L24855` has seven direct calls, `L24856` one.

**Confidence.** High for the census. Medium that no computed call reaches one of them.

**Unknown.** Nothing the question asks.

**Extends.** `ITEM-232`.

## Rows of another length (EXP-0783)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-ROWLEN-050 | ROM1 takes the length of a `Data.bin` row's number list from the file, and its number accessor does not test it. A longer row works; a shorter one gives memory behind the list, a row without numbers address 0 plus the place (effect Medium). | High / Medium | ● active (branch candidate) | [EXP-0783](../experiments/EXP-0783-unread-client-b/) |
| DAT-REGTEXT-051 | ROM1 reads a registry text into a 2048-byte buffer: one of 2048 bytes or more gets no zero and goes on with stack bytes. The text-to-registry converter, which refuses some duplicated or misplaced keys, is not called (Medium). | High / Medium | ● active (branch candidate) | [EXP-0783](../experiments/EXP-0783-unread-client-b/) |

### DAT-ROWLEN-050

Windows `q13-*` of `evidence/windows.tsv` (plans r34 to r37).

- Every row class writes the same head with `L08399`: the name, then the list by its own slot `+8` (`L08400`: a 16-bit count and that many dwords). At a read the list gets exactly that length (`L24857`); at 0 its pointer is 0.
- What follows the head has a fixed form for each class. No count stands in the file:

| Rows | Routine | After the head |
|---|---|---|
| Shapes, Materials | `R0689` | no list at all: the name and 72 bytes |
| Magic | `L08399` | nothing |
| Armors, Shields, Weapons | `L16688` | 10 bytes and a list of texts |
| Magic Items | `L24858` | 1 byte and a text |
| Units | `L24859` | two texts |
| Humans | `L24860` | ten texts |
| Buildings | `L24861` | nothing |
| Spells | `L24862` | a text |

- Reading a number. `R0476` with `L09150` returns base plus 4 times the place. It takes no length and makes no compare.
- So a table with one column more loads; a read by place does not reach the new column. A row with fewer numbers than the program asks for gives whatever lies behind the list. A row that ends inside a text field moves everything after it, and the load ends as in `DAT-LOAD-032` or
  takes wrong values.
- A row class can be made by the library from its name (`L24863`: 28 bytes, the base class). `L24864`, the read of such a reference, has no direct call and no stored address.

**Confidence.** High for the bodies, the table and the missing test. The rows of each class come from `DAT-GRAM-003`, `DAT-OBJ-002` and `DAT-LIST-035`. Medium for the effect: a reader that asks for the length itself first was not searched among the 190 calls of `ITEM-231`.

**Extends.** `DAT-GRAM-003`, `DAT-LOAD-032`, `DAT-LIST-035`.

### DAT-REGTEXT-051

Windows `q14-*` of `evidence/windows.tsv` (plans r37, r38, r39, r43).

- The reader `L24855` gives `R1396` a buffer of 0x800 bytes on the stack and makes the string from it up to the first zero. `R1396` copies the smaller of the field's stored size and the buffer (`L24865..L24866`, `L24308`) with the C library's bounded copy. That copy
  fills the rest with zeros when the text is shorter and writes no zero when it is not.
- Users found alive: `Picture` of `Scenario\GlobalMap.reg`, read by `R1529` and `R1325`, and `Path` of `Material0` to `Material15` in `graphics\units\material.reg` (default `heroes`, `L24867..L24868`). The other user, the record with a parent `L24522`, has no caller
  (`DAT-PARENT-034`).
- The other 17 callers of `R1396` were counted, not read; the copy adds no zero for any of them when the text fills the given size.
- An absent field gives the default, cut to the buffer in the same way.
- The converter from a text file to a registry, `R1398`, has no direct call and no stored address. Its three refusals are texts thrown by `L24869`: a key given twice whose value is not a string, the parts of a multi-string key of different types, and the parts of such a key not standing together. The converter's body was not read: what it does with another bad line is Unknown.
- `L24870` writes the names of a registry's first level into one buffer, each ended by a zero, and drops what does not fit. Its one caller is the second script loader `R1471` (`TRIG-292`).

**Confidence.** High for the copy, the size and the census. Medium that the converter never runs: a computed call was not excluded. No shipped text was measured against 2048.

**Unknown.** What a player sees with such a text. Run: a copy of the EN install with a `Picture` of 3000 characters in a loose `Scenario\GlobalMap.reg`; start, open the global map; note the text of the box that names the missing picture.

**Extends.** `REG-TEXT-036`, `REG-REC-032`, `RES-CODE-020`.
