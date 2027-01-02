<a id="dat-databin--the-placeable-definition-database--specification"></a>

# Data.bin definition database

`world.res:data/data.bin` serializes eleven definition collections in eight
groups. A loose `World\Data\Data.bin` takes precedence. If both sources are
absent, the original loads eleven semicolon-separated CSV tables from that
directory and writes Data.bin, including their column titles. — DAT-LOC-001
(the clause on `rem` and `goto` rows is corrected by DAT-LIST-035)

All integer fields are little-endian. Arrays are counted; groups C–H reserve
collection index 0 and omit that entry from the stream. — DAT-GRAM-003

<a id="at-a-glance"></a>

## Structure

Eight class-groups, each `[column-title string array][1..3 collections]`; a
collection is `[u32 count][entries]`. Groups C–H write entries `1..count-1` — entry
0 is reserved in these C–H definition collections. Their serialized
definition indices begin at 1; this is not an indexing rule for A/B or
for every consuming lookup.

| Group | Collections | Serialized definitions in the installed file | Payload after name |
|---|---|---|---|
| A | Shapes, Materials | 5,16 | Nine binary64 values (72 bytes) |
| B | Magic | 50 | Parameter array |
| C | Armors, Shields, Weapons | 30,9,27 | Parameter array, ten raw bytes, CStringArray |
| D | MagicItems | 49 | Parameter array, one raw byte, CString |
| E | Units | 118 (56 parameterized) | Parameter array, two CStrings |
| F | Humans | 215 (210 parameterized) | Parameter array, ten CStrings |
| G | Buildings | 66 | Parameter array |
| H | Spells | 28 | Parameter array, CString |

For A/B the collection count equals the serialized definition count. For
C–H it includes the reserved entry 0, so it is one greater than the numbers
shown above. Read that stored count rather than using the installed numbers
as constants. Installed title counts for A–H are 11,30,18,4,57,28,9,24.
The ten group-C raw bytes are five u16 material masks, one per Shapes row.
— DAT-GRAM-003, DAT-MATMASK-020

| Primitive | Encoding |
|---|---|
| CString | u8 byte length;0xff selects a following u16 length; then the string bytes |
| Title array | u16 count followed by that many CStrings |
| Parameter array | u16 count followed by that many u32 values |
| Group-C second array | u16 count followed by that many CStrings |
| Collection count | u32 |

These are the established bounded primitive forms. Broader MFC length
escapes are outside this reference. Integers and binary64 values are
little-endian. DAT-OBJ-002's second-dword clause is retracted: the
embedded +0x28 object is a CStringArray whose serializer writes and reads
each element through the CString operations. All 27 Weapons rows per root
have zero such elements. — DAT-GRAM-003, DAT-OBJ-002, DAT-STRARRAY-022

## The schema law

Each group shares one title array among its collections. Shapes and Materials
have nine binary64 values per entry and no parameter array. Other named
parameter arrays carry explicit counts. The stored Units and Humans parameter
arrays contain 55 and 26 values respectively in their parameterized rows.
— DAT-SCHEMA-007

Param slot `i` is CSV column `i+1` (column 0 is the entry name); the trailing
"equipment" column, when the class has string slots, is `,`-separated with `{...}`
groups and fills the entry's extra strings instead. **An empty cell is stored as −1,
and the named parameter-streaming readers skip the store on −1**. In those
readers, −1 preserves the constructor default; other consumers can use −1
as a literal value, including the document-item price below.
— DAT-SCHEMA-004, DAT-ACT-006 (unconditional Humans typeID clause partially
retracted; −1 law retained)

A nonempty group-C cell is parsed by column: column 1 (Shape) and column 2
(Material) store 0 whatever the text, column 6 stores a keyword code from
`blade` = 1 to `astral` = 0xf (unknown keyword 0), and every other column
stores `atoi` of the text. The parser's binding to the Weapons rows is
Medium. — DAT-CSVCELL-028

## The placement-facing tables

- **Buildings** — index = `structures.reg` `ID` (1..66; `DAT-BLD-005`). Slots:
  `0 sizeX, 1 sizeY` (footprint in tiles — overridden by the ALM type-4 `kind==0x21`
  extension), `2 scanRange → obj+0x48`, `3 healthMax → obj+0x44`, `4 Passability`,
  `5 BuildingPresent` (the two sub-cell masks, `TERR-STRUCT-070` (amended, partially retracted) and
  `TERR-STRUCT-078`; a set Passability bit blocks). Resolved from an ALM type-4 `kind` by
  direct 1-based subscript (`ALM-CLS-036`/`ALM-CLS-053`), or by name
  (`R0694`, backwards, `"Invalid building %s created"`).
- **Humans** — searched on slot `0x10 typeID` for type-6 keys `< 0x40 ∉ {26,27}`,
  and on slot `0x18 serverID` for the type-6 `+0x10` override id. Streamed at spawn
  (`R0657`): stats/HP/mana/speed/skills, `0x15 TokenSize → actor+0x49`,
  `0x16 MovementType → actor+0x4a`; ten equipment strings resolved by name against
  Weapons/Shields/Armors; `0x19 knownSpells` a bitmask. Slot `0x10` streams to
  `actor+0x0e`. `R0656` overwrites it with `gender+0x21/+0x23` only when the
  constructor-mode argument is non-zero. ALM definition-id and explicit typeID arms
  pass zero; the npc arm passes the exact `Hero` flag result (`PARTY-M20-031`). A map
  Human can therefore retain its authored table typeID.
- **Units** — searched on slots `0x1d typeID` + `0x1e face` for all other type-6
  keys. Streamed at spawn (`R0180`): slots **0–37 only**, in order — stats,
  the two regeneration periods, the damage pair through the `attackKind` switch,
  protections, resists, `0x1f tokenSize → +0x49`, `0x20 movementType → +0x4a`
  (shipped values 2 = Ghost/Bee, 3 = Bat_Sonic/Dragon — the `0x44`/`0x82` block
  masks). The **treasure and spell slots (38–54) are not streamed**: the spell pairs
  are read by `R0184` into the spellbook and the order block
  (`UNIT-SPELL-007`) and the treasure columns by the kill payout (`HERO-KILL-027`).
  The experience that payout pays from `XPvalue` is refused on the victim's relation row
  (`HERO-XPCELL-202`) only while the victim's health is not below zero (`HERO-XPKILL-203`; for spells `AI-1916`).
  A mage's spell kill reads the `Spells` row whose id is the damage kind for its slot
  (`MAGIC-473`, amending `HERO-KILL-027`; High as code; Medium for the school paid in play). The kill pays `ftol(XPvalue × 0.5)` before the
  Mind scaling; the amount before the cap is the same for the first and the hundredth kill, and
  the cap reads the current level (`HERO-209`).
  Complete slot → actor-field map with widths and instruction addresses:
  [`formats/unit`](../unit/format.md), `UNIT-STREAM-001`. Such a blow pays min(chop(chop(0.5*V*d/M + 1) * (Mind/30 + 0.25)), one level step), d being the whole damage.

## Consumers beyond placement

Field consumers and their formulas are defined in the following references.

| Collection | Established use and authority |
|---|---|
| Shapes / Materials | The nine-double records feed item tier/material scaling and damage factors: `ITEM-LADDER-019`, `ITEM-DMGFACT-020`, [item specification](../item/format.md). The old ladder in `ITEM-SCALE-017` is retracted in favour of `ITEM-LADDER-019` |
| Weapons | Item scaling and equipped combat inputs: amended `ITEM-SCALE-017`, `HERO-EQUIP-017`; see [item](../item/format.md) with [hero](../hero/format.md) |
| Armors / Shields | Slot selection, armor/shield fields and the suitability mask: `ITEM-ARMSLOT-031`, `ITEM-ARMFILL-032`, partially retracted `ITEM-SUIT-035`. Its mask/title remain supported; its display-only consumer limit is superseded by `ITEM-WEAR-055`/`ITEM-WEAR-057`: the client refuses unsuitable equipment drops, while the raw equip path remains unrestricted. Group C's ten raw bytes are five u16 material masks, one per Shapes row, tested by the shop candidate loop (`DAT-MATMASK-020`) |
| Magic | The eligible enchantment pool and selection stages are `SHOP-EFFPOOL-061`, `SHOP-EFFWEIGHT-062`, `SHOP-EFFPAY-063`, `SHOP-EFFRANGE-064`, `SHOP-EFFCAST-065`, `SHOP-EFFPRICE-066`, `SHOP-EFFORDER-067`, `SHOP-EFFRETRY-068`, `SHOP-EFFCAP-069`, `SHOP-EFFBASE-070` and `SHOP-EFFALT-071`. `SHOP-EFFPRICE-066` is partially retracted for its nonlinear formulas; aggregation, retained-cast additivity, upper clamp and subsequent budget reads stand. See [shop](../shop/format.md) |
| Spells | Definition binding, cast inputs and effect construction are `MAGIC-SPELL-001`, `MAGIC-CAST-003`, `MAGIC-EFFECT-015`; individual spell consumers remain in the [magic specification](../magic/format.md)  (Delivery/timing clause narrowed by MAGIC-CASTCLOCK-171.) |
| MagicItems | Initial signed price assignment and Scroll/Book exceptions derived from the item's display string are amended `ITEM-MAGVAL-090` and `ITEM-VALUE-115`. Book uses the first Effect's spell id, not the last. The later -1 descriptor arm is `ITEM-WEAR-058`; the extra wire byte remains unnamed |

The equipment-cell parser is read: `ITEM-NAMEPARSE-040` specifies name/tier/material
parsing, with the enchantment grammar and effect construction refined by
`ITEM-EFFGRAM-070`, `ITEM-EFFPOP-071`, `ITEM-EFFOBJ-072` and `ITEM-EFFMODE-073`.

<a id="buildings-presence-mask-consumer"></a>

## Coverage boundaries

The semantic use of a nonempty group-C CStringArray element and group D's
extra raw byte remain Unknown. No shipped Weapons element exercises the
string-array consumer. Trace an element from its embedded-array accessor
to a decision to settle its use. Both payloads must be retained.
— DAT-STRARRAY-022

The Buildings
`Start ID`/`Tiles` titles have no stored numeric parameter (`DAT-SCHEMA-007`),
so they are not two missing numeric payload fields. Full server-to-client
creation-message semantics are a separate session contract. Human type-ID
streaming retains the conditional constructor overwrite described above
(`DAT-ACT-006` and `DAT-HUMANS-008`, each with its unconditional-overwrite
clause partially retracted; `PARTY-M20-030`, `PARTY-M20-031`).

EN and RU Data.bin payloads differ. Units entries match; Humans parameters
can differ. Preserve the values of the selected definition source.
— DAT-HUMANS-008 (unconditional slot-16 overwrite clause partially retracted;
23-slot map retained)

The whole difference between the two files is 16 bytes in nine Humans rows: `typeID` is 3 in EN and 4 in RU in rows 54, 67, 80, 93, 159, 162, 165
and 168; `face` is 1 and 29 in the last four; skill slots 11, 13, 14 and 15 of row 215 are 99 and 0.
— UNIT-772

The Buildings presence mask is consumed as `(row*width+col)&31`, with byte width/height and a
32-bit mask; it is not an arbitrary-size bitset. Registration visits only its set positions and
can stop at the first occupied Building slot. The declared rectangle therefore does not prove
that all selected cells attached (`UNIT-STRUCTCELL-070`). Both preserved Data.bin inputs yield
66 identical numeric Buildings rows, but the corresponding installed placement populations
differ (`UNIT-AREAPOP-075`).

## Campaign-start document item

`MagicItems[28]` is named `Quest Documents` on both roots. Its parameter array is `[-1,5]` under
the titles `Magic Items`, `Price`, `weight`, `Effects`; price is therefore -1. Its packed item code
is `0x0e1c`.

The `Humans` table cannot place this MagicItems row in starting equipment. Cell 0 constructs a
Weapon, cell 1 a Shield, and cells 2..9 Armor. The installed starting-equipment cells contain no `Quest` entry. — DAT-DOC-021

## Read and write sequence

1. Process groups A through H in the fixed order above.
2. For each group, read its u16 title count and length-prefixed strings.
3. Read each collection's u32 stored count. Read all entries for A/B and
   entries `1..count-1` for C–H; preserve the reserved null slot in memory.
4. Read the entry name and its group's exact payload. The group-C second
   array is counted CStrings; four-byte runtime CString slots are not
   four-byte wire elements.
5. Resolve parameters through the relevant definition consumer. A stored -1
   preserves the constructor default on the named streaming paths.

Emission uses the same order and count rules. Emit the shared titles once per
group, each collection count once, then its entries. Keep the ten-byte group-C
material-mask block, its second counted array, and the group-D extra byte even
when their interpretation is incomplete. No magic, section tags or per-entry
size fields are inserted by this grammar. Array and CString lengths must fit
the established primitive form; broader MFC encodings are not specified here.
— DAT-GRAM-003, DAT-SCHEMA-004, DAT-SCHEMA-007, DAT-MATMASK-020,
DAT-STRARRAY-022

## Selected Weapons cells

Both installed Weapons collections have stored count 28 and serialized rows
1..27. Every row has 17 numeric parameters. Selected value distributions,
identical per locale, are Shape[0] -1 on 2 rows and 0 on 25; Material[1] -1
on 5 and 0 on 22; Slot[4] -1 on 1 and 1 on 26; absorbtion[10] -1 on 5 and
0 on 22; Other Parameter[16] -1 on all 27. These are authored cell values,
not proof of operational use. — DAT-WEAPCELLS-023

## Installed usable Buildings parameters

The nine installed usable classes are 15, 16, 28, 29, 34, 35, 39, 40 and 66
in both ROM1 roots. Seven also have Indestructible; 28/29 use its absent-key
zero default. — UNIT-153

Buildings parameter 3's low word initializes both current +0x42 and maximum
+0x44 through the ID-based setup. Its installed value is 3 for 15/16, 1 for
28/29 and 0 for 34/35/39/40/66. These selected parameters agree between roots
even though the complete Data.bin payloads differ. A zero maximum can be
displayed as 1000/1000; that substitute belongs to the client projection.
— UNIT-154, UNIT-155

The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

## The CSV route in the original program

- Version. Data.bin carries no version and none is tested. A library archive error, as from a short file, ends the load without a
  CSV fallback; tables read before it stay in memory and the start of a game gives up. — DAT-LOAD-032
- Absent table. The CSV load stops at the first of the eleven files that is missing. No Data.bin is written then. — DAT-LOAD-032
- Titles. The first line of a file gives the titles. They are stored and the loader never compares them; cells count by position. Armors, Weapons
  and Shields share one title line, Materials and Shapes another; the last file read gives it. — DAT-LIST-035
- Rows. A line under 2 characters or starting with `;` takes no row number. In Spells, Units and Humans a `rem` line takes one and stays
  empty; in Units a `goto` line sets the next row number to 26. — DAT-LIST-035
- Equipment list. The text after the last `;` of a line, split at commas; `{...}` keeps its commas. Units keep 2 entries, Humans 10.
  — DAT-LIST-035
- Length of a row. The number list of a row in Data.bin has the length the file gives. The number accessor reads a number by its place without a test, so a longer row works and a shorter one gives the memory behind the list (effect Medium). The
  fields behind the list have a fixed form for each row class. — DAT-ROWLEN-050
- Number of rows. Each table of Data.bin has the number of rows the file gives, row 0 included; no limit is tested. A row the file leaves out is not in memory. Row 0 of Shapes, Materials and Magic is read from
  the file; in the other eight tables it is made empty and never read. — DAT-ROWCOUNT-066
- Materials and Shapes. Their cells are read as real numbers; an empty one is 0.0. — DAT-CELLTEXT-033
- Other tables. An empty cell is -1. The word columns of Units, Humans, Buildings and Spells are listed below, those of Weapons, Armors
  and Shields are DAT-CSVCELL-028; other text is read as a decimal integer, 0 for a word. Only `knownSpells` is trimmed.
  — DAT-CELLTEXT-033

| table, title | word and value | other text |
|---|---|---|
| Units `attackKind` | Poison 1, Cold 2, AP 3 | the cell keeps its value |
| Units `Spell 1..3` | name of a Spells row: its row number | 0 |
| Humans `knownSpells` | 20 characters or more; character k of 1..31 sets bit k when it is a capital letter | 0 when shorter |
| Buildings `Passability`, `BuildingPresent` | character i of 0..31 sets bit i when it is `1` | |
| Spells `Sphere` | first letter F 1, W 2, A 3, G 4, I 5 | 0 |
| Spells `Spell Target` | Unit 1 | 2 |
| Spells `Delivery System` | Spell Effect 2 | 1 |
| Spells `Distribution system` | Point 1; containing Round 3, Long 4, Phase 5, not at the start | 2 |
| Spells `Apply on Unit Method` | Hang On Unit 2 | 1 |

The table is DAT-CELLTEXT-033. Letter case counts except in `Spell Target`, `Delivery System` and `Apply on Unit Method`.

- Name lookups in Units and Humans compare exactly and return the last row of a name, or 0. The two constructors search upward
  instead and take the first; Units skip rows 1 to 25 and 28 to 62. — DAT-NAMEROW-036
- The loader of records with a `Parent` key has no direct caller or stored address (Medium: computed calls). It would store the parent's row number and copy no field. — DAT-PARENT-034
- First game: thirteen whole routines that were tested are reached by no call from live code and no stored address, among them a writer of `.ini` texts, a table writer and reader and a change of the display driver (DAT-044, High / Medium).
- First game: the tables are loaded once per run of the program and freed only at its end. A new game, map or session after a good load reads nothing again; after a failed load the next start tries again. — DAT-RUNTABLE-076

- First game: the column titles of `Data.bin` are read and written with it. The routines that later use a title have no direct call (Medium), so a changed title changes no text and no value in play; the order of the columns counts (DAT-TITLES-086, High / Medium).

- First game: the column titles are read and written back but no rule of play was found to look at them (Medium); a parameter is found by its place. Only a loader of `.reg` tables that nothing calls looks at titles (DAT-101, High / Medium).
- First game: the loader of Items, Shapes, Materials, Buildings and Spells from `.reg` files has no caller (Medium). It would leave a failed file out and read the next (DAT-102, High / Medium).
- First game: a damaged `Data.bin` is closed, and the next start reads it again over the tables. A save is closed before its world is built, so a failed build leaves no save file open (DAT-104, High / Medium).

- First game: the shipped `Data.bin` cut off at any place is refused, since the last thing in the file is a text and a text notices the end. The groups before the cut stay in memory (DAT-106, High).
- First game: units, humans, buildings, items and spells keep the address of their row. A table changes its length only while the tables are read, before any world exists (Medium: direct calls) (DAT-121, High / Medium).
- First game, `.csv` tables: a line under 2 characters (12 in Materials and Shapes) or starting with `;` takes no row; `rem` leaves an empty row in Spells, Units and Humans; `goto` in Units goes on at row 26. Missing last cells are 0, empty ones -1 (0.0 in Materials and Shapes). Materials and Shapes hold 16 and 5 rows; a longer file writes past the end (DAT-122, High / Medium).

## Unread routines of the client, seventh part (first game)

- First game multiplayer: a kill of a non-humanoid creature pays its whole XPvalue in gold to the killer's Player, if the killer is a humanoid or a hero. The creature's owner is not asked and loses nothing. A creature that kills pays nobody (HERO-349, High).

## Readings of routines without a claim, part s (first game)

- First game: LOAD of units, persons, buildings, spells, armour, shields and weapons, a spell by number and the effect kinds use a row number without comparing it with the count. A search by name, a new building and class Item compare it (DAT-136, High for the readers named; the effect of a missing row: Medium).
- First game: `World.res` is opened once, only when no loose `World\Data\Data.bin` stands, and stays open to the end of the program. After a loose `Data.bin`, `ai.reg` and `map.reg` come from another archive or a folder, else defaults apply (DAT-137, High; the last sentence: Medium).
- First game: the enchantment columns 4 to 27 of the Magic table hold running totals in `Data.bin`. Only the `.csv` loader makes them from plain chances, with a negative or empty cell as 0. With a column of zeros all 100 draws fail and the item is not made (SHOP-464, High).

## Readings of routines without a claim, part t (first game)

- First game: known spells -1 in a Humans row means all 28 spells, if the row gives maximum mana above 0: the word is used as a bit mask, and no skill, level, difficulty or map is read. At mana 0 or below no book is made (MAGIC-1163, High).
- First game: nine Humans rows hold -1 with mana 70, none of them on an installed map (MAGIC-1164, High). The inn can offer one, NPC05_3, at main mission 120: a mage with all 28 spells and skills of 0 (MAGIC-1164, Medium).
- First game: an empty `Data.bin` row has no name and no number list. Weapon, armour, shield and magic item makers by code do not refuse row 0 and read near address 0 (crash Medium); building and spell makers refuse it (DAT-141, High / Medium). The makers of armour, shields and weapons by name refuse an unknown name before they read a number (ITEM-546).

Six title wrappers supply separate text and list addresses to the same splitter (DAT-101).
