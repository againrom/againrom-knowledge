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
| DAT-LOAD-032 | ROM1 reads no version in Data.bin. A library archive error, as from a short file (Medium), logs "Invalid or outdated ...Data.bin" and stops the load with no `.csv` fallback. One missing `.csv` stops the text load and no Data.bin is written. | High / Medium | ✔ promoted (amended) | [EXP-0770](../experiments/EXP-0770-start-files/) |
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

**Amended.** `DAT-106` raises to High that a short file causes the archive error, at whatever place it ends.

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

## Unread routines at L02478 to L15278 (EXP-0787)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-ROWCOUNT-066 | ROM1 takes the number of rows of each `Data.bin` table from the file and tests it against nothing. Rows the file leaves out are not in memory; row 0 of eight of the eleven tables is made empty and is never read from the file. | High / Medium | ● active (amended, branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/) |

### DAT-ROWCOUNT-066

Windows `q1-*` of `evidence/windows.tsv`; census `q1-callers`.

- **Reader.** `R0681`, load half: for each table it reads a 32-bit count (`R0686`), sets the table to that size and then calls the read slot `+8` of each row. Only the shipped file fixes the shipped numbers.
- **Resizers.** `L25108` (Shapes, Materials), `L16699` (Armors, Shields, Weapons), `L25109` (Magic Items), `L25110` (Magic), `L15495` (Units), `R0684` (Humans), `L25111` (Buildings), `L25112` (Spells). One pattern: the first time it
  takes count * row size bytes and builds each row empty (`L25113` and its seven siblings up to `L25114`, constructors `L25115`..`L25116`: no name, no numbers). A smaller size destroys the rows behind it; size 0 frees the table; a later growth
  keeps the old rows.
- **First row read.** 0 for Shapes, Materials and Magic; 1 for the other eight. The count includes row 0, so in those eight a count of 1 gives one empty row and no read.
- **No test.** No compare of the count with a limit stands in the reader or in a resizer. The loops compare signed, so a count below 0 reads no row.
- **Block readers.** `L25117`, `L25118`, `L25119`, `L25120`, `L25121`, `L25122`, `L25123` and `L25124` read or write a whole table as one block. They stand in class tables only; the reader above does not call them.

**Confidence.** High for the count, the resizers and the first rows. Medium for the effect of a count below 0 or of a very large one: the request for memory fails, and what the program then shows was not followed (`DAT-LOAD-032`).

**Unknown.** What a lookup by number does with a row that the shorter table does not have. A run settles it: a mod of `Data.bin` with fewer Weapons rows, a new game, the first shop; read the shelf and whether the program ends.

**Extends.** `DAT-LOAD-032`, `DAT-ROWLEN-050`.

**Amended.** `DAT-136` answers the Unknown: for the readers it names, which test the row number and which do not.

## Unread routines at L02478 to L15278, second part (EXP-0789)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-RUNTABLE-076 | ROM1 loads the `Data.bin` tables once per run of the program. A new game, map or session after a good load reads nothing again; the tables are freed only at the end of the program. After a failed load the next start tries again. | High | ● active (branch candidate) | [EXP-0789](../experiments/EXP-0789-unread-g/) |

### DAT-RUNTABLE-076

Windows `q1-*` of `evidence/windows.tsv`; censuses `q1-callers`, `q1-flag`, `q1-flag-word`; `evidence/census/shapes.tsv`.

- **Loader.** `R0679` returns 0 at once when the word `+0xf0` of the table object `L02110` is not 0. It has two callers: the opener of the main menu `R0816` and the start of a game `R0119`. It sets the word to 1 only after a good load.
- **The word.** The constructor `L23963` clears it. No other instruction names its address `L25125`, and no other write to `+0xf0` stands in a routine of this object.
- **The end.** `L25126` registers `L25127` for the end of the program. That is the only call of the object's destructor `L25128`. It ends the twelve arrays of the object: eight destructors of one shape, `L25129` to `L25130`, each walk the
  rows through their deleting slot (`L25131` and its siblings) and free the array.
- **After a failure.** Tables read before the error stay in memory (`DAT-LOAD-032`) and the word stays 0, so the next opening of the menu or the next start of a game runs the load again.
- **Changes in play.** A row changed in memory keeps the change for all later maps and sessions of the run. No routine that changes a row was searched for.

**Confidence.** High: one loader, two callers, one flag, one destructor, each with a full census.
**Extends.** `DAT-LOAD-032`, `DAT-LOC-001`.

## Unread routines of windows, Shop, network and archives (EXP-0790)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-081 | ROM1 looks for an archive in each registered folder in turn, not in the first alone. If none has it, the start goes on without music, video or speech; without graphics, main, patch, sfx, movies or scenario it does not (end: Medium). | High / Medium | ● active (branch candidate) | [EXP-0790](../experiments/EXP-0790-unread-h/) |

### DAT-081

Windows `q12-*`. The claim belongs to the archives; the experiment had no number of that ledger.

- **Loop.** `R1464` starts with folder 0 and ends at the count `+0x1c` (`L07686`). An error of the file class thrown while one file is opened is caught (`L25132`), and the opener goes on with the next folder (`L25133..L25134`). A file with a wrong mark counts as such an error. After the last folder it
  throws "file not found" itself (`L25135`).
- **Folders.** The order is that of `RES-DIR-037`: the folder at the start of the program, the installed folder, the temporary folder, the folder on the CD.
- **What the start catches.** The start routine has four guarded parts (`q12-ehstart`): 1 the search for the CD, 3 the music, 5 the video archives, 7 the speech.

| Archives, in order | Guard | When no folder has one |
|---|---|---|
| `graphics.res`, `main.res`, `patch.res` | none | the error leaves the start |
| `music.res` | part 3 | music is switched off (`L12817` = 0) |
| `video4.res`, `video8.res` | part 5, both together | without the first the second is not tried; the flag "no CD" is set |
| `sfx.res`, `movies.res`, `scenario.res` | none | the error leaves the start |
| `speech.res` | part 7 | nothing |

- In both installs `MUSIC.RES`, `VIDEO4.RES` and `VIDEO8.RES` lie in the inner folder `Allods`. The start adds the folder `Allods` under the registry value `CD` last, so they open when that value names the install or a disc (Medium: the value was not looked at).
- The main routine `L22607` has no guard. So the program should end at once with the runtime's own message (Medium: the runtime was not read).
- **How long open.** An archive is opened once, with sharing for all (0x40), and stays open to the end of the program (`L25136`, `L25137`).
- **Same name twice.** The first folder with a good file wins, and only that file is opened. Two archives with the same inner path: the first registered wins (`RES-ORDER-033`).

**Confidence.** High for the loop, the guards and the closing. Medium for the end of the program.

**Unknown.** What the player sees without `patch.res`. Run: a copy of the EN original with that one file moved away and no other folder registered; start it and note the box.

**Amends.** Partially retracted: `RES-DIR-037` (an archive beside the current folder only), `RES-SET-032` (every failed open is swallowed), `RES-COLL-038` (the three names that are never live). **Extends.** `RES-ORDER-033`, `RES-OPEN-026`.

## Unread routines at L06645 to L15278, and the rows of a mission text file (EXP-0791)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-TITLES-086 | ROM1: the column titles of `Data.bin` are read and written with it. The routines that later use a title have no direct call (Medium), so a changed title changes no text and no value in play; the order of the columns counts. | High / Medium | ● active (branch candidate) | [EXP-0791](../experiments/EXP-0791-unread-i/) |

### DAT-TITLES-086

Windows `q13-*`; censuses `q13-callers`, `q13-titles-1` to `q13-titles-8`.

- **Where from.** From the first line of each `.csv` (eight splitters, `L25138` to `L25139`), or from `Data.bin` (`R0681`). Eight arrays of texts, one per table class.
- **All uses by address** were listed for the 20 bytes of each array: constructor, end, the reader and writer of `Data.bin`, the splitter, for four of them (rows of gear, of materials and shapes, of buildings and of spells) a loader that finds a column by its title, and the
  loader of a named record for Humans.
- **That loader** (`L16861`, through `L25140`, `L25141`, `L25142`, `L25143`) looks up each title as a key of a `.reg` file. All its callers stand in `R1470`, which has no direct call and no stored address.
- **The titles of Humans** are also read by the loader of a named record `L24522`. Its one caller has no call (`DAT-PARENT-034`).
- **The list writer** `R2309` leaves at once (`ITEM-232`).
- The title arrays of Magic, Magic Items and Units have no reader at all.

**Confidence.** High for the list of uses and the direct calls. Medium that no later use runs: a computed call of `R1470` or a pointer into an array is outside the census.
**Extends.** `DAT-LIST-035`, `DAT-SCHEMA-004`, `DAT-PARENT-034`, `ITEM-232`.

## Unread routines of messages, connections and tables (EXP-0794)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-101 | ROM1: the column titles of the data tables are read, cut into lists and written back, but no rule of play was found to look at them (Medium). Only the loader of `.reg` tables, which nothing calls, finds a field by its title. | High / Medium | ● active (branch candidate, amended) | [EXP-0794](../experiments/EXP-0794-unread-l/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| DAT-102 | ROM1: 25 more routines of windows, network and tables are never reached in play (Medium). Six are handlers of two loaders of `.reg` tables that nothing calls; the five-table loader leaves a failed file out and goes on. | High / Medium | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |
| DAT-103 | ROM1: a missing registry file and a wrong first number each end in an exception with a text of its own. A file cut short is not noticed. Each opening makes a new object, so no old value stays. | High / Medium | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |
| DAT-104 | ROM1: after a damaged `Data.bin` the file is closed and the next start reads it again over the tables. A save is closed before its world is built, so a failed build leaves no save file open. A new start replaces the server's lists. | High / Medium | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |

### DAT-101

Windows `q7-*`; the users of each of the eight lists in the `abs` rows of plan `r1`.

- **Made.** Eight texts and eight lists are made at the program's start and freed at its end: `L25144`, `L25145`, `L25146`, `L25147`, `L25148`, `L25149`, `L25150`, `L25151`. The tables beside them: `L25152`, `L25153`, `L25154`, `L25155`, `L25156`,
  `L25157`, `L25158`, `L25159`.
- **Filled.** The first line of each `.csv` file is the title text (`R0682`). `L24532` cuts it at each `;` and takes the blanks off. `Data.bin` holds the lists; `R0681` reads and writes them.
- **Users.** Besides these the image names the lists only in the readers of a row from a registry (`L25140`, `L25141`, `L25142`, `L25143`) and in `L24522`. These are reached from `R1470` and `L24524` alone, which have no caller.
- **In play** a parameter is found by its place in the row (`DAT-SCHEMA-004`). Another title text in a `.csv` file changes nothing; another order of the columns does.

**Confidence.** High for the users of the list addresses. Medium for "never in play": a computed address would not be found.

**Unknown.** Nothing the question asks.

**Extends.** `DAT-SCHEMA-004`, `DAT-PARENT-034`.

**Overlaps.** DAT-TITLES-086: the same census of the title lists, read independently from the same image; it is one witness. New here: the lists are made and freed with the program, and the first line of a `.csv` file is cut into them.

**Amended.** ROM1 RU and EN, High for the listed instructions. Each row copies a title through 572881 and passes the copy and the indicated list to L24532. The common caller is R0682.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L26956` | Text L26957 to list L03287. | call L26958 |
| `L26959` | Text L26960 to list L03290. | call L26961 |
| `L26962` | Text L26963 to list L03288. | call L26964 |
| `L26965` | Text L25945 to list L03291. | call L26966 |
| `L26967` | Text L26968 to list L03292. | call L26969 |
| `L26970` | Text L26971 to list L03293. | call L26972 |

### DAT-102

Windows `q8-*`; table `evidence/census/refs.tsv`: no call, no jump and no stored address leads to them, or only a routine of the same kind does.

| Routine | What it is |
|---|---|
| `R1470` with the handlers `L25160`, `L25161`, `L25162`, `L25163`, `L25164` | reads five tables from registry files; a file that fails is left out and the next one is read; then it calls the export of `Data_updated.lst`, whose body is never run (`ITEM-232`) |
| `L24524` with the handler `L25165` | loader of records with a name (`DAT-PARENT-034`) |
| `L25166`, `L25167`, `L25168`, `L25169`, `L25170`, `L25171`, `L25172`, `L25173`, `L25174` | second constructors of a text line, a list, a slider, a picture and an arrow button; the game uses the others |
| `L25175`, `L25176` | one byte out of a packet; copy of a connection's buffers |
| `L25177` | the saving of the byte coder in per cent |
| `L25178`, `L25179` | the size of the line's send buffer |
| `L25180` | setter of a text record |
| `L25181`, `L25182`, `L25183`, `L25184` | an error box and three warnings of the network code |

The handlers are catch blocks: each frees the text of a registry error and lets the loader go on. They do not destroy a scheduler or a policy, as their registry names say.

**Confidence.** High for the bodies. Medium for "never reached": a computed call would not be found. The count of 25 leaves out `R1470` and `L24524`, known before. The warning `L25181` is called only from catch blocks of the byte coder
`L24981` and `L24982`, which themselves have no caller (`evidence/census/refs.tsv`).

**Unknown.** Nothing the question asks.

**Extends.** `SESSION-408`, `DAT-PARENT-034`.

### DAT-103

Windows `q9-*`.

- **Opening.** `R1452` is the constructor of a registry. It clears the pointers of the object itself, and `L25185` sets the root's place to 0. Nothing of an earlier file is in it.
- **Missing.** The opener throws a text that says the registry file could not be created, with the cause.
- **Wrong file.** `R1389` compares the first four bytes with 0x31415926 and throws "bad signature" when they differ.
- **Cut short.** The number of bytes each read gave is not looked at. The records and texts beyond the end keep what the new memory held (Medium: no run). The counts are taken from the file as they are.
- **Beside it.** `L25186` makes the root record anew; only a converter without a caller uses it (`R1398`).

**Confidence.** High for the tests that are there and for the one that is missing.

**Unknown.** What a registry cut short shows in play. A run settles it: a mod with one `.reg` file cut in the middle of its texts.

**Extends.** `SESS-339`.

### DAT-104

Windows `q10-*`.

- **`Data.bin`.** The handler `L24510` shows "Invalid or outdated ... Data.bin", closes the archive, deletes the file object and gives 2. The word "loaded" `+0xf0` stays 0. The next call of `R0679` reads the file from its start; each table's length is set anew and its rows
  are written over.
- **First opening.** `L25187` is the handler of the packed copy: it gives 1, and the `.csv` tables are read (`DAT-LOAD-032`).
- **LOAD.** `R1305` reads the save's block into memory and closes the file. Only then it decodes the block and builds the world (`R0414`). The handler `L25188` frees the error and the buffers and gives 1; the session starter then gives 4.
- **Next start.** `R0512` makes three new lists and puts them into the server before it reads the save or the map.
- **Archive files.** `L25189` takes an open file out of the list of its archive and frees it.

**Confidence.** High for the closing and the repeated read. Medium that nothing of the failed LOAD reaches the next game: other fields of the server were not followed.

**Unknown.** A failure while the save's block is being read was not followed. Which fields outside the three lists keep values of a failed LOAD. A run settles it: LOAD a save cut in its world block, then start a new game and compare it with one started at once.

**Extends.** `DAT-LOAD-032`.

## Unread routines at L13259 to L15278 (EXP-0795)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-106 | ROM1: the shipped `Data.bin` cut off at any place is refused. Blocks of numbers do not notice the end, but each later number or text does, and the last thing in the file is a text. The groups before the cut stay in memory. | High | ● active (branch candidate) | [EXP-0795](../experiments/EXP-0795-unread-m/) |

### DAT-106

Windows `q3-*` and `q2-*` of `evidence/windows.tsv`; census `q3-callers`.

- **Whole-table readers.** Eight routines read a table as one block of rows: `L25190`, `L25191`, `L25192`, `L25193`, `L25194`, `L25195`, `L25196`, `L25197`. Each is called by one routine only, a slot of its table's class (`L25118` for
  rows of 0x3c bytes). The reader of the file `R0681` does not call them; it reads row by row (`DAT-ROWCOUNT-066`).
- **A row.** `L08399` reads the name as a text and then the list of numbers, `L08400`: the count, room for it filled with 0 by `L24857`, and one block through `L25198`, whose length nobody tests.
- **The end.** A cut inside a block leaves zeros in that list and no error at once. The next read is a count or a text, and both raise the archive's error 3 (`SAV-2073`). The last table is Spells, and its row ends with a text at `+0x1c` (`L24862`). Even an empty
  text has a length byte. A cut inside that last text, or before its last byte, is noticed as well: `L16691` compares the bytes that came with the length. That nothing follows the text in the shipped file is `DAT-GRAM-003`.
- **After it.** The error is a `CArchiveException`, by the type record that `L08676` hands over, the type which `DAT-LOAD-032` catches. The program refuses the file and does not go on to the `.csv` files. The groups before the cut stay in memory. The group of the cut has its full number of
  rows, those after the cut empty.

**Confidence.** High: both kinds of read, the type and the last item were read.

**Unknown.** Nothing the question asks.

**Amends.** `DAT-LOAD-032`: that a short file raises the caught error was Medium and is High. **Extends.** `DAT-ROWCOUNT-066`, `DAT-ROWLEN-050`, `DAT-GRAM-003`.

## Unread routines at L06464 to L25849 (EXP-0798)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-121 | ROM1: units, humans, buildings, items and spells keep the address of their `Data.bin` row. Growth of a table would move the rows, but its length changes only while the tables are read, before any world exists (Medium: direct calls). | High / Medium | ● active (branch candidate) | [EXP-0798](../experiments/EXP-0798-unread-p/) |
| DAT-122 | ROM1 `.csv`: a line under 2 characters (12 in Materials and Shapes) or starting with `;` takes no row. Missing last cells are 0, empty ones -1 (0.0 in Materials and Shapes). Those two never grow: a 17th or 6th row runs past the end. | High / Medium | ● active (branch candidate) | [EXP-0798](../experiments/EXP-0798-unread-p/) |

### DAT-121

Windows `q6-*` of `evidence/windows.tsv`; censuses `q6-resize`, `q6-block`.

- **Kept address.** A unit, a human, a building and an item hold it at `+0x3c`, a spell at `+0x04`. A save keeps the row's number, not the address; LOAD takes the address again from the number (`SAV-2088`).
- **Growth.** The eight routines that give a table a length (`L25108`, `L16699`, `L25109`, `L25110`, `L15495`, `R0684`, `L25111`, `L25112`) take new memory, move the rows and free the old memory when the room is used up. An address taken before would then be wrong.
- **Callers.** The census finds the reader of the text tables `R0682`, the reader of `Data.bin` `R0681`, the eight block readers, which stand in class tables only, `L24524` with its helper `L25869`, and nothing else. `L24524` has no caller.
- **Time.** Both readers run from `R0679`, once per run after a good load (`DAT-RUNTABLE-076`). After a failed load they run again at the next start, and then no world was made.
- **Rows.** The makers and ends of rows (`L25870..L25871`, `L25872..L25873`, `L25874..L25875`) run inside these routines and at the end of the program.

**Confidence.** High for the kept addresses, the move and the direct callers. Medium for "only": a computed call of a block reader is outside the census.

**Unknown.** Nothing the question asks.

**Extends.** `DAT-RUNTABLE-076`, `DAT-104`, `DAT-ROWCOUNT-066`.

### DAT-122

Windows `q12-*` of `evidence/windows.tsv`; census `q12-callers`; words `q12-t0` to `q12-t3`.

| Table | Length at the start | First row filled | Shortest line | `rem` |
|---|---|---|---|---|
| Spells | 25 | 1 | 2 | leaves a row empty |
| Armors | 15 | 1 | 2 | an ordinary row |
| Materials | 16, never more | 0 | 12 | an ordinary row |
| Shapes | 5, never more | 0 | 12 | an ordinary row |
| Magic | 24 | 1 | 2 | an ordinary row |
| Weapons | 20 | 1 | 2 | an ordinary row |
| Shields | 4 | 1 | 2 | an ordinary row |
| Magic Items | 10 | 1 | 2 | an ordinary row |
| Units | 64 | 64, then 26 | 2 | leaves a row empty |
| Humans | 5 | 1 | 2 | leaves a row empty |
| Buildings | 20 | 1 | 2 | an ordinary row |

- **Line.** `R0682` reads the title line first and does not count it. It then takes the lines one by one. A line that is too short or begins with `;` changes no row number. The tables that can grow get one more row when the number passes the end.
- **`rem`.** In Spells, Units and Humans a line that begins with these three letters is skipped, but the row number goes up, so an empty row without numbers stays.
- **`goto`.** In Units a line that begins with this word sets the row number to 26, whatever follows. The first lines of the file fill rows 64 and up, the lines after `goto` rows 26 and up. More than 38 of them would write over row 64.
- **Cells.** `R0688` adds a `;` to the line, gives the row all its numbers as 0 and fills one for each cell. An empty cell gives -1 (0.0 in Materials and Shapes, `DAT-CELLTEXT-033`). Cells the line does not have stay 0. Cells past the last column are not read.
- **Overrun.** The loops of Materials and Shapes have no call that makes the table longer (`L25876..L25877`). A 17th or a 6th row is written behind the table's memory.
- **Fewer rows** than the length at the start leave the rest of the rows empty; the table is not made shorter.
- **Last line.** The line reader `L20468` gives back a last line without its end. Only when that line's length is a whole multiple of 128 characters is it lost: the reader asks for more, gets nothing and reports the end (Medium: the library routine under it was not read).

**Confidence.** High for the tests, the numbers and the loops. Medium for the lost line.

**Unknown.** What an overrun does: the memory behind the two tables was not followed.

**Extends.** `DAT-LOAD-032`, `DAT-CSVCELL-028`, `DAT-CELLTEXT-033`, `DAT-LIST-035`.

## Unread routines at L25878 to L15278 (EXP-0801)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-136 | ROM1: LOAD (units, persons, buildings, spells, armour, shields, weapons), a spell by number and the effect kinds use a `Data.bin` row number without a test against the count (effect in play: Medium). A name search and a new building test. | High / Medium | ● active (branch candidate) | [EXP-0801](../experiments/EXP-0801-unread-s/) |
| DAT-137 | ROM1 opens `World.res` once, at the first table load, and keeps it. A loose `Data.bin` leaves it unopened; `ai.reg` and `map.reg` then come from other archives or folders, else defaults apply (Medium). A second add is not refused. | High / Medium | ● active (branch candidate) | [EXP-0801](../experiments/EXP-0801-unread-s/) |

### DAT-136

Windows `q1-*` of `evidence/windows.tsv`.

- **Row address.** The address is the table's start plus number times row size, with no test: effect kinds `L25879`, units `L08214`, persons `L07761`, buildings `R2305`, spells `L16441`.
- **Not tested.** LOAD of a unit takes the row byte `+0x0c` (`L25880`). LOAD of a person takes the byte below 0x21, else row 5 (`L25881`). LOAD of a building (`R1585`) and a spell by its number (`R0624`) refuse only 0; LOAD of a spell (`R1013`)
  goes straight to the row. The effect kind byte `+0x3c` is used in the same way (`L09850`, `R1780`, `L09842`, `L16745`).
- **Made by number.** `R0432` makes units and persons from a list of entries. It hands the number of the entry to the unit and the person lookup with no test (`L25882`, `L25883`).
- **Tested.** A building made new takes a row only from 1 to the last one (`R0486`). A search by name runs to the count. A spell name that is not found gives number 0 and a warning in the message line (`R1040`).
- **Items.** LOAD of armour, shield and weapon takes the row with no test (`SAV-1088`). Class Item (`L04588`) and the class-14 initializer compare it with the count (`ITEM-MAGROW-177`).

**Confidence.** High for the addresses and for the tests that are there or not. High covers the readers named here; the other callers of the unit, person and spell lookups were not all read. Medium for the effect: the rows stand in one block, so the bytes behind it are read as a name and a list; a wrong list address then ends the program or gives chance numbers. No run was made.

**Unknown.** What a player sees. Run: `rom.exe`, a mod whose `Data.bin` lacks the last Units rows; LOAD a save of the unchanged game that holds such a unit; read whether the LOAD ends the program.

**Amends.** `DAT-ROWCOUNT-066`: its Unknown, the lookup of a missing row. **Extends.** `SAV-1088`, `ITEM-MAGROW-177`, `SAV-2088`, `DAT-121`.

### DAT-137

Windows `q7-*` of `evidence/windows.tsv`; census `q7-c-archive`; texts `q7-t-*`.

- **When.** The tables are read once per run (`DAT-RUNTABLE-076`). `R0680` first opens the loose file `World\Data\Data.bin`. Only when that fails does it add `World.res` (`L07637`) and open the file through the archives.
- **Contents.** `World.res` of both installs holds three files: `ai.reg`, `data.bin` and `map.reg`. Nothing else adds it, so after a loose `Data.bin` the other two are looked for in the other archives and then in the folders.
- **Twice.** The add `R1464` appends to the list and does not look for the name. The one way to a second add is a repeated load after a failed one: a damaged `Data.bin` in the archive (`DAT-LOAD-032`). The first copy then still answers first (`RES-ORDER-033`).
- **End.** No routine takes one archive out. The list is ended by `L25136`, which closes every archive; its only call is registered for the end of the program (`L07677`).
- **Without the two files.** The two readers catch the error (`L25884`, `L25885`) and go on with an empty registry, whose reads give the default handed over: 10 for `Scanning` of the computer players, 7 for `ScanShift`.

**Confidence.** High for the order, the single add, the missing test and the end. Medium for where `ai.reg` and `map.reg` then come from and for the defaults in play: composed from the routines, no run.

**Unknown.** How the game plays without the two files. Run: a copy of the install with only `Data.bin` loose, a new game; read whether the mission starts and how computer units search.

The claim stands here because the ledger of archives has no reserved ID.

**Extends.** `RES-SET-032`, `RES-ORDER-033`, `DAT-RUNTABLE-076`, `DAT-104`, `DAT-LOAD-032`.

## Unread routines at L06645 to L16114 (EXP-0802)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-141 | ROM1: an empty `Data.bin` row has no name and no numbers. Code makers given row 0 of weapons, armour, shields or magic items read near address 0 (crash: Medium); building, spell and by-name weapon, armour and shield makers refuse it. | High / Medium | ● active (branch candidate, amended) | [EXP-0802](../experiments/EXP-0802-unread-t/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |

### DAT-141

Windows `q6-*` of `evidence/windows.tsv`.

- **What it holds.** The table's block is set to 0 and each row is then constructed: an empty name and a number list of length 0 with address 0. The longer rows add empty parts: Magic Items one text, Units a list of 2 texts, Humans a list of 10. No value is made up.
- **Read of a number.** `R0476` gives list address plus 4 times the place, with no test. For an empty row that is the place itself times 4.

| Made from row 0 | What the maker does |
|---|---|
| Weapon (`R0887`) | tests only that the number is below the count, then reads the row's numbers |
| Armour (`R0890`), shield (`R0888`) | no test at all, reads the numbers |
| Magic item (`R0891`) | below the count is enough; the name fits none of the three kinds, then the price is read (`R1005`) |
| Building (`R0693`, `R0486`), spell (`R0624`) | row 0 refused |
| Unit, person | `UNIT-795`: a unit is skipped, a person reads address 0 |

- **How row 0 gets there.** The low 5 bits of an item code in a map's loot or script, 0 for classes 1 to 13; the low byte for class 14 (`ITEM-CODE-029`). The searches by name start at row 1.
- **Shapes, Materials and Magic** have a row 0 from the file (`DAT-ROWCOUNT-066`), so theirs is not empty.
- **Routines read for this.** Rows and tables, made and ended: `L25886`, `L25887`, `L25888`, `L25889`, `L25890`, `L25891`, `L25892`, `L25893`, `L25894`, `L25895`, `L25896`, `L25897`, `L25898`, `L25899`, `L25900`, `L25901`, `L25902`, `L25903`, `L25904`, `L25905`, `L25906`, `L25907`, `L25908`, `L25909`, `L25910`, `L25911`, `L25912`, `L25913`, `L25914`, `L25915`, `L25916`, `L25917`, `L25918`, `L25919`, `L25920`, `L25921`, `L25922`, `L25923`, `L25924`.

**Confidence.** High for the empty row, the address and the tests that are there or not. Medium for the crash: a read below 64 KiB ends a program under Windows; no run was made.

**Unknown.** What a player sees. Run: `rom.exe`, a copy of a map with the loot code 0x0100 (weapon, row 0) in a sack; start it.

**Extends.** `DAT-ROWCOUNT-066`, `DAT-ROWLEN-050`, `UNIT-795`, `ITEM-CODE-029`, `ITEM-222`.

**Amended.** `ITEM-546`: the table holds for the makers by code. The makers of weapons, armour and shields by name refuse index 0 and read no number.

## Unread routines at L25878 to L06030 (EXP-0804)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-151 | ROM1: an opened loose file stays in the file manager's list only while it is open: every routine that opens one closes it. The list of folders gets at most four entries a run, as the two other places that add one have no caller (Medium). | High / Medium | ● active (branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/) |

### DAT-151

Windows `q8-*` of `evidence/windows.tsv`; censuses `q8-callers-*`, `q8-dwr-*`, `evidence/census/stored.tsv`. The claim stands here because the ledger of archives has no reserved ID.

- **Opening.** `R0536` asks the archives first, then each folder. A loose file that opens is added at the end of the list at `+0x28` of the manager `L07608` (`L25925`). A second opening of the same name adds a second entry. A folder without the file costs a try and leaves nothing.
- **Closing.** `L10924` takes the file out of the list and deletes it (`L25189`). The end `L10925` of a file object and its deleting form `L25926` call it too. For a file from an archive the walk finds nothing and nothing is freed; the archive stays open.
- **Users.** 34 places make a file object with `L02299` and two with `L24615`. In all of them the object ends in the same routine, but for the music: it keeps one file, and `L24282` ends the old one before it opens the next.
- **Cost of an opening.** A block of 12 bytes tells where the file lies; `R0535` copies and frees it. An archive and a folder add one entry when registered and nothing when used.
- **Folders.** `R1465` appends a name without looking for it (`L25927`, `L25928`). The start adds the working folder and up to three more (`RES-DIR-037`). `R1471` and `R1470` would add one at each call; no call and no stored address of them exists.
- **Room.** The list's memory grows by blocks and is not made smaller at a closing.
- **At the end of the program** `L25136` ends the three lists: `L25929`, `L25930`, `L25931`, with the deleting forms `L25932`, `L25933`, `L25934`. `L25935` and `L25936` end the error object of a failed opening.
- **Small steps.** `L25937` goes to the start of the file. `L25938`, `L25939`, `L25940`, `L25941`, `L25942` and `L25943` are the refused steps (`SAV-2028`). `L25944` takes a caught file error, hands its cause to the caller, and the opening gives 0.

**Confidence.** High for the list, the openings and the closings. Medium that the two other adders never run: a computed call would not be seen.

**Unknown.** Nothing the question asks.

**Extends.** `RES-DIR-037`, `DAT-104`, `SAV-2028`, `RES-ORDER-033`, `TRIG-291`.

## Table reader text arguments

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-161 | Two ROM1 table reader wrappers pass a text copy, a global dword and zero to virtual slot +0x14. They differ in the source of the dword. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### DAT-161

Two ROM1 table reader wrappers pass a text copy, a global dword and zero to virtual slot +0x14. They differ in the source of the dword.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L26973` | Copy via 572881, pass [L26974], end incoming text via R1687. | call L26975 |
| `L26976` | Copy via 572881, pass [L26977], end incoming text via R1687. | call L26978 |

**Unknown.** The concrete virtual targets and the meaning of the two global values.

## Table entry addresses and values

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| DAT-162 | ROM1 distinguishes the address of a table element from the dword it contains. The listed address paths scale by 28 or four bytes. The embedded array path returns the value. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### DAT-162

ROM1 distinguishes the address of a table element from the dword it contains. The listed address paths scale by 28 or four bytes. The embedded array path returns the value.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L26979` | Forward to L25879. Return [+4] plus index times 1c. | call L26980 |
| `L26981` | Forward to L26982. | call L26983 |
| `L26982` | Return [+4] plus index times four. | call L26984 |
| `L26985` | Call L19119 at receiver+8. Read its +8, outer +10. | call L26986 |
| `L26987` | Forward index at receiver+8 to L26988. | call L26989 |
| `L26988` | Forward index to L26990 without adjusting receiver. | call L26991 |
| `L26990` | Return the dword at buffer [+4] indexed with stride four. | call L26992 |

**Unknown.** Bounds enforced by callers outside the selected paths.
