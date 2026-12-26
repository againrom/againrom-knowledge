# Placements and mission records

[Reference](format.md)

## Content sections type 4–9 — `ALM-CNT-017`, `ALM-UNIT-018`, `ALM-OBJ-019`,
`ALM-GRP-020`, `ALM-TRIG-021`, `ALM-CODE-023`; payload framing is
`ALM-FRAME-031`. The type 8 geometry interpretation in `ALM-TRIG-022` is retracted.

Like the grids, the content payloads are pure: the first record starts at payload+0.
`X`/`Y` fields are `u32` fixed-point `/256` (integer part = tile, low byte usually
`0x80` = tile centre).

**Placement anchor → terrain cell is a bare `>>8`** (`ALM-PLACE-033`): no origin is
subtracted, no border inset added, no rounding applied. The engine shifts the object
anchors in the loader itself (`SAR ,8`) and the unit anchors when it walks the loaded
unit list. Combined with the grid base above, a placement at `(X,Y)` stands on tile
`(X>>8, Y>>8)` of every grid layer.

### type 4 — placed structures/buildings (`ALM-OBJ-019`, `ALM-OBJ-034` (amended), `ALM-CLS-036/037`)

`count = meta+0x20` is the loader's case-4 loop bound. Each record is 20
bytes, plus an eight-byte extension when `kind == 0x21`.

| Off | Type | Field | Notes |
|-----|------|-------|-------|
| +0x00 | u32 | **X** | `/256`, `0x80`-centred. **This is the axis the tile grid strides by 1** and the block plane's **low** byte — the same axis as `meta+0x00` and as the Buildings column `sizeX` (`ALM-OBJ-061`) |
| +0x04 | u32 | **Y** | `/256`. The other axis: the grid's row index and the plane key's high byte |
| +0x08 | u32 | **kind** | Installed values are `1..66` (65 distinct, none zero). Full u32 equality to `0x21` selects the eight-byte extension; the loader stores low16, the walker tests that word for `0x22`/`0x23`, and either constructor receives low8. These are three different width boundaries (`ALM-127`) |
| +0x0c | two raw bytes | **placement word** | Preserved at placement-record+0x06 on complete input transfer. Shop interprets signed i16 ×1000 as its stock price cap; Building only tests zero versus nonzero here. The universal durability label is retracted (`ALM-127`, `ALM-128`, `SHOP-CAP-004`) |
| +0x0e | u32 | **owner** | low u16 used: a **1-based physical slot** in the type-5 array; the loader drops the high word, which is 0 on every installed record (`ALM-STRUCTREAD-228`) |
| +0x12 | u16 | **trigger target id** | sign-extended into placement-record `+0x10`, which the walker stores at the live object's `+0x08`; `obj+0x10` is the position-object pointer (`ALM-STRUCTREAD-228`; `TERR-STRUCT-075`, whose axis clause is superseded). It is the id a type-7 `Target_Structure` parameter names (`ALM-TRIG-046`); the binder `R0067` keys the structure map on `obj+0x08` and the `Target_Structure` arm resolves against it (Medium; `ALM-STRUCTREAD-228`) |
| +0x14 | u32 | *ext, low axis* | present iff `kind == 0x21`. **Low byte only** → `obj+0x60`, the extent along the `+0x00` axis (`ALM-OBJ-062`). Bytes `+0x16`/`+0x17` are not consumed |
| +0x18 | u32 | *ext, high axis* | **low byte only** → `obj+0x61`, the extent along the `+0x04` axis; overrides the definition's own footprint — `structures.reg`'s `VariableSize`. Bytes `+0x1a`/`+0x1b` are not consumed |

The override is selected by `(w & 0xff) + (h & 0xff) > 0` at `L07853`…`L07854`, **not**
by the kind (`TERR-STRUCT-090`): an extension record with two zero bytes would take the
table arm. Installed extensions use class 33 and two nonzero extent bytes.

**Which C++ class a record becomes** (`ALM-CLS-037`, read from `R0489` at
`L02105`…`L12973`; the names are the MFC runtime-class table's own, `SHOP-CLS-001`):

```
stored kind word == 0x22 or 0x23 -> Shop, 0x74 bytes (R0490, vtableR0491)
any other stored kind word     -> Building, 0x6c bytes (R0485, vtableR0492)
```

`0x22`/`0x23` are `structures.reg` `ID` 34/35 = **`Shop 1` / `Shop 2`**, the two `Usable`
shops. `kind == 0x21` — the
*extension* discriminator — is an **object**: the two discriminators are different
questions with adjacent immediates. **`Shop` derives from `Building` and its constructor
opens by calling `Building`'s at `L02198`**, so a shop resolves and attaches a footprint
like any other placement — with the two extent bytes pushed as literal `0`, i.e. always
from the table (`ALM-CLS-063`).

**How `kind` reaches a class.** The engine does not subscript `structures.reg` with it
directly: `R0486` uses the byte as a **1-based** index into a placeable-definition
table (`L02102`, guarded `kind != 0 && kind <= count − 1`), and that definition supplies
the footprint (`sizeX × sizeY` in tiles + the two per-cell masks), the HP pair and one
further byte. That table is the **Buildings collection of `world.res:data/data.bin`**
(`DAT-LOC-001`, `DAT-BLD-005`); the 1-based law is the file's own entry-0 skip.

#### Placement-word consumers and production

| Reached runtime class | Read and transform | Result before later simulation |
|---|---|---|
| Building, including the kind33 extension arm | Setup copies definition column3 into words +0x44 and +0x42. The walker tests signed placement-record+0x06 for zero; only zero is stored into object+0x42 | Zero overrides the initialized current field. Every nonzero word leaves it at the definition value; there is no proportional nonzero assignment. +0x44 remains the definition value (`ALM-128`) |
| Shop, stored kinds34/35 | Sign-extend placement-record+0x06; multiply by 1000; setter writes object+0x70 and forwards to template+0x90 | The template's price maximum receives the signed product. This operation does not clear the inherited +0x42 field. The campaign town has a separate producer (`ALM-128`, `SHOP-CAP-004`, `SHOP-MISSION-018`) |

The loader stores a placement pointer in map+0x304. After constructing and
registering the runtime object, the walker frees that placement and clears
its array slot. The original nonzero Building word is not passed to its
constructor or registration. Only the selected state above survives this
walker; this is not an image-wide no-alias claim. Building's +0x14 virtual
can later increment +0x42 for selectors15/16 under its existing counter and
range predicates, so zero is not established as an irreversible state.
No other runtime subclass is selected by this type4 walker. — ALM-127,
ALM-128, UNIT-STRUCTZERO-080

| Editor operation | Placement-word rule |
|---|---|
| Complete type4 read | Read2 bytes, sign-extend for the factory argument, then retain low16 at CStructure+0xf6 and +0xfa. Both ordinary and kind33 factories call the same initializer; the latter constructs an extent-capable editor object (`ALM-129`) |
| Selected type4 write | For each object admitted as an editor CStructure, emit2 bytes directly from +0xf6. No per-word scaling, zero normalization or signed-range check occurs at this write site (`ALM-129`) |
| Confirm existing-structure property | The selected handler opens dialog226 with +0xf6 sign-extended into its integer control1041. If accepted and the selected class remains nonzero, clamp the integer only above 3000 at this local store, then retain low16 in +0xf6/+0xfa. A successful property confirmation can therefore change32767 to 3000 before saving; an unchanged direct write retains0x7fff (`ALM-130`) |

Full input transfer and successful factory admission are preconditions of
the editor preservation rule. UI input validation, delivery of the selected
property command, other editor producers, short-read recovery, archive
backing-stream identity, and native behavior after the first field consumer
remain Unknown. No shared health, charge or level interpretation follows
for all structure definitions. — ALM-127, ALM-128, ALM-129, ALM-130

### type 5 — player/group roster (`ALM-GRP-020`)

`count = meta+0x1c`. **76-byte** fixed records. Every field below is a read
boundary in the loader's case-5 sequence (`4+4+4+32+16×2 = 76`).
This field map retains ALM-GRP-041, partially retracted for the
inherited universal owner interpretation; the control field has the
separate predicates below.

| Off | Type | Field | Notes |
|-----|------|-------|-------|
| +0x00 | u32 | **colour slot** | → `player+0x08`, carried `+1` to `Player+0x44`; the unit body draw indexes the 17 shade objects with it (`ALM-PLAYER-069` (amended), `PAL-SHADE-012`, `PAL-SHADE-013`). Sparse and unordered, e.g. `Cross.ALM` `8 2 3 5 1 6 4 13`. The owner lookup `R0425` compares the record's own 1-based ordinal (below), **not** this word |
| +0x04 | u32 | **control word** | Four-byte Read destination `CPlayer+0x30`; complete copies reach `Player+0x28`. No Boolean validation occurs in these local transfers. The old 0/1 inventory is a corpus result; `UNIT-OWNER-009` is partially retracted for treating it as a general value/authorship bound. `ALM-139`, `SESS-072`, retained corpus/ordinal chain in `ALM-PLAYER-069` |
| +0x08 | u32 | **scalar; gameplay effect Unknown** | Loaded into CPlayer+0x0c. The loaded map's holders read CPlayer `+0x04`, `+0x08`, `+0x10`, `+0x30` and `+0x34`, not `+0x0c` (`ALM-ROSTERREAD-231`, `ALM-CPLAYERC-314`). Preserve all four bytes. The installed 0/5000 values are a corpus observation, not a two-value schema. — ALM-SCALAR-087 (partially retracted), ALM-SCALAR-089 |
| +0x0c | char[32] | **name** | NUL-terminated ASCII: `Self, Monsters, Villagers, Neutral, Enemy, Beasts, Guards, Peasants, Orcs, Trolls, …` |
| +0x2c | u16[16] | **relations** | one per editor player slot (the editor caps at 16) — the diplomacy row |

The game loads each record into the map-owned `CPlayer`, object size `0x48`.
Its vtable at `L02273` has five function entries and a null; the EN editor
has a separate four-function-plus-null table at `L02281`. These are not the
session `Player` type. The game destinations are `+0x08` colour, `+0x30`
control word, `+0x0c` scalar, `+0x10` name, `+0x34` diplomacy array and
`+0x04` loader ordinal. Non-copy constructors initialize the scalar to zero;
the loader supplies the authored word or its absent-section default. —
ALM-CPLAYER-090, ALM-SCALAR-087 (partially retracted), ALM-EDITOR-152, UNIT-VPLAYER-022

The game map-copy constructor can allocate independent scalar-bearing
CPlayers in a second map. Destroying the original roster does not destroy
those copies. Native reach of that constructor and any later gameplay
consumer remain Unknown. A world field also retains an address after map
destruction; the address does not establish a live object. The earlier
selected direct-displacement absence is not a whole-image exclusion. —
ALM-COPY-151, ALM-ALIAS-154, ALM-SCALAR-088 (partially retracted)

The EN editor copies this scalar and writes its current four-byte value.
Roster dialog control `0x407` is bound to a signed integer with a requested
validation range of `0..2147483647`; selected handlers transfer that value
to the roster scalar. Adding an entry initializes its scalar to `5000`.
The dialog edits the live roster while retaining a map copy for restoration
after a modal result other than `1`. Actual accept/cancel, validation and
file round-trips remain unobserved. These producer facts establish no game
currency or gameplay interpretation. — ALM-EDITOR-152, ALM-EDITOR-153

The editor's Players dialog requests the colour word in 0..15, the scalar in 0..2147483647, the control word from a radio
(0 or 1) and a name of at most 32 characters; the validation result is not tested before OK writes all four for the current player and sets each player's loader ordinal to
its index plus 1. Add appends a player with control word 1, scalar 5000, colour word and name number equal to the new
count, and a relation row of 2 at its own slot and 1 elsewhere; the body has no 16-player test. Delete (never the first
player) drops the pointer without destroying the object, renumbers the ordinals and changes no other player's colour word,
relation row or any unit or structure owner. An object writes the ordinal of the player object it points to, so the
objects of a deleted player write its old ordinal and, at reload, bind to whichever player then holds that ordinal
(Medium; the type-4 structure arm of the reader is unread). The Diplomacy dialog edits the current player's own 16-word row only, through 0->1, 1->0, 2->2 and any other
value->0 in both directions, mirrors nothing into other rows, and writes word 0 for a row at or beyond the roster count.
The reader and writer copy the 16 words without normalising them; the installed 357 records hold only 0, 1 and 2.
— ALM-DLGPLAYERS-286, ALM-DLGPLAYERS-287, ALM-DLGPLAYERS-288, ALM-DLGPLAYERS-289, ALM-ROSTERIO-292

A record's **physical slot + 1** is what type-4 `+0x0e` and type-6 `+0x14` store
(`ALM-OWN-039`); the loader itself writes `slot+1` to `player+0x04`. The
`+0x00` color slot is a separate value.

Both non-copy constructors initialize `CPlayer+0x30` to zero; its copy
constructor preserves all four bytes. Type5 requests four bytes into it
without testing the read result before the next field. A full transfer is
conditional on the stream supplying four bytes; the wrapper's short-read
boundary remains as stated by `ALM-STREAM-100`. — ALM-139

Roster transfer reuses the manager's first Player only for roster slot1,
server mode zero and manager count1. This reuse preserves `Player+0x08`;
the new-object arm copies the authored ordinal before registration. Both
arms copy the full control word. Participant join instead conditionally
looks up `Self` and writes control zero on either its reused or new object.
These local rules do not determine the native order of the two operations.
— SESS-072

| Consumer | Operation on the session word | Scope |
|---|---|---|
| Actor clauses | Whole-dword zero tests, including route-budget eligibility and victim experience exclusion | 27 catalogued owner reads include 26 predicate sites and one read whose flags/value die before the shared call; the set is bounded — ALM-140 |
| Matrix join | Store low byte, then replace it with zero only for full word `2` | `0x100` maps to zero; `0x102` maps to two. Template selection tests the stored byte for zero — SESS-073 |
| Interface message | Emit full-word `!=0`, then change only destination `CPlayer+0x30` bit0 | This message-derived CPlayer has a different origin from the authored record — SESS-074 |
| Player persistence | Write/read the full dword through four-byte buffer operations | Full native save/reload is a separate observation — SESS-074 |

The alias search does not cover every advanced pointer or whole-object
copy. Native arbitrary-map admission, transfer/join identity, later UI and
editor property authoring remain Unknown. The separate wire+0x08 scalar
lifetime is unchanged by these control-word results. — SESS-075

### type 6 — placed units (`ALM-UNIT-018` (partially retracted))

`count = meta+0x24`. Version 990 uses 70-byte records. File offsets differ
from runtime offsets: file+0x2c..+0x40 maps with displacement−4, so file+0x35
is runtime+0x31 and file+0x3b is runtime+0x37 (`ALM-TAILMAP-079`). The
four u16 values at+0x20..+0x27 use sentinel 0xffff (`ALM-TAILU16-082`).
The inventory-sentinel interpretation of the byte runs is retracted: those
runs are stat overrides, and installed bytes+0x2c..+0x3f do not use 0xff.
— ALM-TAILRUN-083

| Off | Type | Field | Notes |
|-----|------|-------|-------|
| +0x00 | u32 | X | `/256`, `0x80`-centred |
| +0x04 | u32 | Y | `/256` |
| +0x08 | i16 | **class** | a units.reg ID; installed IDs lie in 1..80 and are not section indices |
| +0x0a | u16 | **class (2nd key)** | only consulted when `+0x08 ∈ {0x1a,0x1b}` or `≥ 0x40`; also the `npc.reg` index on the NPC path |
| +0x0c | u32 | flags | arm-specific: bit 0 selects NPC inside the Human band; ordinary Human bit 2 controls actor+0x4b high bit behind the secondary-key rule below; bit 7 supplies a constructor equipment gate (`ALM-FLAGPATH-109`, `UNIT-PLACEGEAR-098`) |
| +0x10 | u32 | **definition id** | present only when `formatVersion > 0x3da`; when nonzero and `!= 0xcdcdcdcd` it **overrides** `+0x08`/`+0x0a` (matched on the definition's parameter `0x18`). **But it is read only when `+0x0c` bit 0 is clear** — `R0151` tests the NPC flag *outside* the definition-id test, so a record carrying both takes the npc arm and this field is never read (`MISSION-ARM-006`) |
| +0x14 | u32 | **owner** | low u16 used: 1-based physical slot in the type-5 array |
| +0x18 | u32 | **type-8 link** | Subtract one modulo 2^32, then reject -1 or signed index >= signed `meta+0x2c`; high-bit wire values can pass. `0` = none (ALM-LINK-321; ALM-UNIT-040 guard clause partially retracted). The loader writes this record's `+0x40` word into entry `[value−1]` of `mapObj+0x2dc`. The EN map editor stores the value minus 1 on load and writes it plus 1, so it round-trips (`ALM-SAVE-239`) |
| +0x1c | u32 | — | installed values 0..14; not a field-width limit. No direct reader in the established game record-holder family; stream escape remains bounded. The editor's unit dialog writes its `Direction` there: 0, 2 .. 14 clockwise from the top button, or a random value (`ALM-367`). Game use Unknown (`ALM-TAILDIR-081`, `ALM-PLACESTREAM-111`, `ALM-PLACEEDITOR-112`) |
| +0x20 | u16 | **current health** | absent value `0xFFFF`; applied to `actor+0x94` (`UNIT-PLACE-034`), signed and unclamped, with no skip for 0 (`UNIT-144`). Optional in installed maps (`ALM-TAILU16-082`): 30 records authored, 21 at 0 and 9 at -10 (`UNIT-143`). A 0 enters the death arm of `HERO-DEATH-026` (amended); a body past the teardown decays on the strict ladder of `HERO-207`; the frame-0 draw is Unknown |
| +0x22 | u16 | — | absent value `0xFFFF`; authored on exactly the records `+0x20` is and with a different value set, and **no reader** (`ALM-TAILU16-082`) |
| +0x24 | u16 | **current mana** | absent value `0xFFFF`; applied to `actor+0x9a` (`UNIT-PLACE-034`). Installed value 0xffff; the consumer exists but installed maps leave it absent (`UNIT-PLACEIDLE-088`) |
| +0x26 | u16 | — | Installed value 0xffff, with **no reader** (`ALM-TAILU16-082`) |
| +0x28 | u16 ×2 | — | present only when `formatVersion > 0x3b6`; they land at `rec+0x4c`/`rec+0x4e` and **nothing reads either** — `disp:4e` is empty image-wide. `+0x28` is `0` on every record; `+0x2a` has multiple installed values (`ALM-TAILVER-084`) |
| +0x2c | u8 ×4 | **stat overrides** | Body, Mind, Spirit, Reaction in that file order → `actor+0x84`/`+0x88`/`+0x8a`/`+0x86`, zero = absent (`UNIT-PLACE-034`, file order fixed by `ALM-TAILMAP-079`) |
| +0x30 | u8 | — | lands at `rec+0x2c`; **no reader**, and `0` on every record of both roots (`ALM-TAILRUN-083`) |
| +0x31 | u8 ×2 | — | → `actor+0xbe` and `actor+0xc0`; `+0x32` present only when `formatVersion > 0x3d8`. Installed+0x31 is 0; +0x32 can be nonzero (`UNIT-PLACE-034`, `UNIT-PLACEIDLE-088`) |
| +0x33 | u8 ×2 | — | land at `rec+0x2f`/`rec+0x30`; **no reader**, and `0` on every record of both roots (`ALM-TAILRUN-083`) |
| +0x35 | u8 ×6 | **skill overrides** | → `actor+0xa8 + 2i`, zero = absent — but the loop's index starts at **1**, so only `+0x36`…`+0x3a` are applied and `+0x35`, the `Skill.General` slot, is stored and never read (`UNIT-PLACESKILL-086`) |
| +0x3b | u8 ×5 | **elemental resistances** | all five applied to `actor+0xc4 + 2i`, zero = absent, after the spawner's re-derivation call (`UNIT-PLACERESIST-087`) |
| +0x40 | u16 | **unit id** | what a type-7 `Target_Unit` parameter names (`ALM-TRIG-046`). Also copied into the linked type-8 entry's `+0x3c` |
| +0x42 | u32 | **group id** | what a type-7 `Target_Group` parameter names (`ALM-TRIG-046`); shared by group members. The map keeps its running maximum at `mapObj+0x90`, i.e. the next free **group** id (`ALM-UNIT-048`; the unit/group-label clause of `ALM-UNIT-040` is retracted) |

The record is **70 bytes only at `formatVersion == 990`**: three of the reads above are
version-gated (`> 0x3b6`, `> 0x3d8`, `> 0x3da`), so a different version yields a different
stride (`ALM-UNIT-040` (amended)).

**Values the editor writes for a new unit.** A unit placed from the editor's start-up
template has class 1, second key 0, flags 0, definition 0, link 0, direction 0, `0xffff` in
the four words `+0x20..+0x26`, 0 in `+0x28..+0x34`, group 0, the current player as owner and the
smallest free id. No store of the 11 bytes `+0x35..+0x3f` was found (Medium), so their
value in a fresh record is Unknown (`ALM-366`). The unit dialog edits class, owner, group,
second key, direction, flags and definition; for class 0x40 and above it keeps the second
key in 1..4. The id is shown read-only and the position is not in the dialog. With the unit tool a left
drag moves the unit under the pressed cell to the cursor's cell, with the structure tool a
structure. Neither tests bounds or other objects; id and owner stay, and a kind-4 caster entry
of a moved building keeps its old cell (`ALM-367`).
The map view shows a unit's id and group, never its name in the texts read (Medium, `ALM-365`). Two units on one cell both survive a save and a reopening with that cell.

**Who ever reads a placed-unit record.** The loader stores the record's *pointer* into a
4-byte-element `CObArray` at `mapObj+0x318`, and exactly three routines can hold one: the
loader itself, the placement spawner `R0151`, and the map object's destructor,
which frees the record without reading a field. Between them they read `+0x00`, `+0x04`,
`+0x08`, `+0x0c`, `+0x10`, `+0x14`, `+0x20`, `+0x24`, `+0x28`…`+0x2b`, `+0x2d`, `+0x2e`,
`+0x31+i` (`i=1..5`), `+0x37+i` (`i=0..4`), `+0x3c`, `+0x40`, `+0x44` and `+0x48` of the
runtime record — nothing else (`ALM-TAILHOLD-080`). The stream read slot those reads go through keeps no record pointer (`ALM-UNITREAD-227`), so file `+0x1c`, `+0x22`, `+0x26`, `+0x28`, `+0x2a`, `+0x30`, `+0x33`, `+0x34` and `+0x35` have no reader among the holders; the array append that receives each record pointer and its accessors store, return or count a pointer and dereference no record, except the unread grow routine `L15875` (`ALM-UNITREAD-313`). The map object that owns the array is created, read and destroyed by the routines `ALM-MAPLIFE-226` lists. The no-reader statements are limited to this placed-record holder family.

Installed placements leave the current-mana and actor+0xbe overrides
absent. Other tail overrides are active, so the full field program is
required when those values are authored. — UNIT-PLACEIDLE-088

**Which shipped file a placement reads** (`MISSION-ARM-006`, `R0151`). The outer
discriminator is the class key, not a flag, and the four arms are ordered:

```
+0x08 >= 0x1a                          -> data.bin Units,  matched on params 0x1d/0x1e
+0x08 <  0x1a and +0x0c bit 0          -> npc.reg [npc<+0x0a>] -> its DataBinID
                                          -> data.bin Humans on param 0x18 (serverID)
+0x08 <  0x1a, bit0 clear, +0x10 != 0  -> data.bin Humans on param 0x18, +0x10 being the id
+0x08 <  0x1a, bit0 clear, +0x10 == 0  -> data.bin Humans on param 0x10 (typeID)
```

### Placement flag consumers and initialization boundary

The local flags consumers preserve the resolution order above. Constructor
arguments and actor stores are distinct operations (`ALM-FLAGPATH-109`):

| Selected arm | Constructor third argument | Secondary key and bit 2 |
|---|---|---|
| Human type key | exactly `flags & 0x80` | copy low byte to actor+0x4b, then replace its high bit from bit 2 |
| Human definition ID | exactly `flags & 0x80` | same stores only when the secondary low word is nonzero; 0x100 passes despite its zero low byte |
| NPC in Human band | literal zero; separate Hero mode is another argument | neither store above |
| Units | different constructor, without this argument | neither store above |

The Human initializer tests that third argument for zero. On the ordinary
matched-definition path, nonzero skips the ten definition-equipment cells;
zero allows their nonempty entries to construct/equip. A special identifier
prefix can also suppress this loop, so zero alone does not promise equipment.
This local gate does not establish native inventory or lifetime behavior
(`UNIT-PLACEGEAR-098`). No purpose is assigned to the other 29 bits.

The installed version-990 census has flags 0/1/4/5 on both roots. Counts are
7297/14/782/1 across 8094 EN placements and 3913/14/63/1 across 3991 RU
placements. Bit 7 is absent from this population; corpus absence does not
make it invalid (`ALM-FLAGCORP-110`).

The game stream wrapper forwards the interior record destination unchanged
after clamping length. Its loose-file receiver forwards it to ReadFile;
neither selected read body stores the destination durably. The archive
receiver construction, imported service behavior and other aliases remain
open. The holder-family negatives above are not global lifetime exclusions
(`ALM-PLACESTREAM-111`).

At version 990 the EN editor's paired reader and writer each transfer 28
fields totaling 70 bytes. Wire+0x1c uses editor object+0x66; a reached copy
constructor also copies that dword. The questioned tail members are
wire+0x22/+0x26/+0x28/+0x2a to editor+0xfa/+0x10c/+0xf8/+0x10e,
wire+0x30/+0x33/+0x34 to editor+0x112/+0x113/+0x114, and the six-byte
wire+0x35 run to editor+0x118. Their field meanings and GUI property
producers remain Unknown. Paired operations on a supplied object do not
establish a native editor round trip (`ALM-PLACEEDITOR-112`).

Spawner-return overrides are conditional state. The direct initialization
caller later processes loot; its actor equip dispatch can reach Weapon
equip and another Human derive. Actual first-tick survival, the complete
actor lifetime and later save persistence remain Unknown
(`UNIT-PLACEFRONTIER-099`).

The definition lookup `R0498` searches backwards, skips index 0,
and returns 0 on a miss. A miss therefore returns a valid index rather than
an error sentinel. — MISSION-DEF-007

Those four arms also select the Humans constructor mode. Both direct Humans arms pass zero. The
npc arm queries the literal flag `Hero` on its `npc.reg` section and passes that Boolean. The
constructor always streams the Humans row's slot-16 `typeID` to `actor+0x0e`, then replaces it with
the player-character `gender+0x21/+0x23` value only when this mode is non-zero. Consequently a
Humans placement is not by itself a persistent party actor: mission 20's npc without `Hero` and its
three definition-id Humans retain table types outside the mission-end keep band
(`PARTY-M20-030`, `PARTY-M20-031`).

### type 7 — the trigger script: three counted arrays (`ALM-TRIG-044`…`047`)

The primary loader reads each internal count into EBP-0x50 before that array's
own comparison. Each complete Read4 replaces metadata+0x28 or the previous
internal count; the resulting populations are A/C/T and the consumed size is
`12 + 796*A + 796*C + 184*T`. Metadata+0x28 is not an additional loop bound.
EOF or short lower reads may preserve old local bytes, including a prior count,
which describes malformed-input execution rather than an alternative grammar.
— ALM-COUNT-195, ALM-STALE-196

The payload is **not** one list of nodes. It is three arrays, back to back, each preceded
by its own `u32` count:

```
[u32 nAct ][ nAct  x 796-byte node    ]   the "THEN" vocabulary, Description Instants.ini
[u32 nCond][ nCond x 796-byte node    ]   the "IF"  vocabulary, Description Checks.ini
[u32 nTrg ][ nTrg  x 184-byte trigger ]   binds conditions to actions
```

`ALM-TRIG-021`'s `entryCount` is `nAct`; the previously reported "8-byte trailer" is
`[u32 nCond = 0][u32 nTrg = 0]`, which is what a skirmish map with no script looks like.

**Node — 796 bytes, identical for an action and a condition:**

| Off | Type | Field | Notes |
|-----|------|-------|-------|
| +0x000 | `char[64]` | editor label | the map author's own name; NUL-terminated inside a fixed buffer whose tail is uninitialised editor memory |
| +0x040 | `u32` | **opcode** | Numeric runtime vocabulary and catalogue declarations differ: condition 11/12/13 and action 9/14/15 are undeclared in the EN catalogues; action 6 has eleven variants (`EDITOR-023`, `TRIG-ARMCENSUS-134`). |
| +0x044 | `u32` | **id** | unique within each installed list; what a trigger references |
| +0x048 | `u32` | — | installed value 0; loaded to runtime `+0x318` and read for conditions only, into the compiled check's `+0x48` (`ALM-NODEREAD-232`) |
| +0x04c | `u32[10]` | `value[Par0..Par9]` | **indexed by slot, not packed** |
| +0x074 | `u32[10]` | `type[Par0..Par9]` | `0` = slot unused |
| +0x09c | `char[64][10]` | `pname[Par0..Par9]` | the `.ini`'s `Par<i>_NAME`; `"<None>"` when unused |

At runtime the node is `0x31c` bytes: the label, opcode and id keep their file offsets, file `+0x048` moves to `+0x318`, and the values, types and names move to `+0x048`, `+0x070` and `+0x098`. After load only the binder reads nodes: opcode, id, values and types, and runtime `+0x318` for conditions. The label is read only as text in two failure logs, and the parameter names are never read (`ALM-NODEREAD-232`).

Parameter **type codes** (`ALM-TRIG-046`), and what a value of that type names:

| Code | `.ini` type | The value is |
|---|---|---|
| 1 | `int`, `Enum` | a literal |
| 2 | `Target_Group` | the type-6 record's `+0x42` group id |
| 3 | `Target_Player` | 1..8 |
| 4 | `Target_Unit` | below 10001 the type-6 record's `+0x40` unit id; 10001..11000 a hero ordinal; 11001..11008 a person by name (`TRIG-456`); no installed map goes above 10006 (`ALM-TRIG-046`) |
| 5 / 6 | `X` / `Y` | a plain tile coordinate in `[0,W)×[0,H)` for installed records |
| 7 | `Const` | the literal the `.ini` declares for this variant; it is what selects among the eleven signatures sharing opcode 6 |
| 8 | `Target_Item` | the binder stores the low word of `V + 0xe18` (High, `TRIG-ITEMBIND-121`); V 0..231 decodes to class 14, row 24 + V; completed creation, pack traversal, first-match order and whole-pack absence are Medium (`TRIG-ITEMKEY-124`); installed values 2..36, rows 26..60 (`TRIG-ITEMCORPUS-125`) |
| 9 | `Target_Structure` | the type-4 record's `+0x12` word |

`Target_Building` is declared by the editor and placed by no shipped map.

**Trigger — 184 bytes:**

| Off | Type | Field |
|-----|------|-------|
| +0x00 | `char[64]` | name |
| +0x40 | 64 B | opaque bytes; typed role and native producer Unknown (ALM-TRIGSTORAGE-163). No holder of the loaded map reads them or the name (ALM-TRIGREAD-233) |
| +0x80 | `u32[3][2]` | three `(left, right)` **condition ids** — complete pairs in installed records |
| +0x98 | `u32[4]` | up to four **action ids** |
| +0xa8 | `u32[3]` | one **comparison code** per pair — `0 ==`, `1 !=`, `2 >`, `3 <`, `4 >=`, `5 <=`, dispatched through a 6-entry table; the three pairs are **ANDed with short-circuit** and a code above 5 is permanently false (`TRIG-CMP-006`) |
| +0xb4 | `u32` | the **once flag**: `1` = fire at most once per session (the byte latch at `session+0xbec4+index` gates re-entry), `0` = re-evaluate and re-fire every full tick (`TRIG-FIRE-007`) |

### Script vocabulary and compiled readers

The installed source-entry census counts all authored nodes, including those
no trigger names: EN has 38 maps, 797 actions and 680 conditions; RU has
34 maps, 792 actions and 678 conditions. The EN catalogues declare 22 check
variants and 44 action variants. Group constants 17 and 18 each have one
catalogue variant and no installed node. These are installed-file counts,
not predictions about a live editor session (`TRIG-ARMCENSUS-134`).

The consulted claim coverage retains 39 initially mixed or open effect rows.
A campaign reachability census does not close every editor-declared effect
(`TRIG-ARMCOVER-129`, `TRIG-CLOSURE-037`). The primary dispatch tables retain
22 check and 34 action arms (`TRIG-COND-003`, `TRIG-ACT-004`). TRIG-CLOSURE-037
is superseded for vocabulary-wide closure. TRIG-COND-003 is partially retracted
for its check-22 completed-movement implication.

| Compiled reader | Parameter width and result |
|---|---|
| Check 2 | Signed dword p0..p3 bound the unit's byte coordinates inclusively; writes 0 or 1 (`TRIG-CHECKGEOM-130`). |
| Checks 3/6/7 | Coordinate inputs to the distance helper truncate to bytes. Check 3 compares against signed dword p2; check 6 uses 255 for state 0x10 on either unit (`TRIG-CHECKGEOM-130`). |
| Check 5 | Dword state 0x10 gives 0; every other value gives 1 (`TRIG-CHECKGEOM-130`). |
| Check 8 | Player pointer +0x38 selects nested lists; counts returned payloads, with zero for empty lists (`TRIG-LISTREAD-131`, `AI-351`). |
| Check 20 | Counts matching payload +0x14 dwords whose signed word +0x42 is positive; payload class remains Unknown (`TRIG-CHECKCOUNT-132`). |
| Check 22 | Source key is 16-bit shifted addition of p0/p1; destination p2/p3 are bytes. Result 1 means a found object, including relocation refusal (`TRIG-CELLRESULT-133`). |
| Action 1 | Increments two session dwords. `+0xbcb0` is not saved and has no reader that runs (Medium). `+0xbe9c` is the result of check 90, which no installed map has (`TRIG-ACTIONWRITE-135`). |
| Action 27 | Unit pointer +0x30 and byte p0/p1 feed relocation; owner-gated order writes follow without checking its result (`AI-SCRIPTGUARD-625`, `AI-STANCE-098`). |
| Action 31 | Each Outpost whose Group number +0x80 equals p0 gets dword p1 as its countdown +0x88 (`TRIG-ACTIONWRITE-135`, `UNIT-759`). The former Mind-word classification is partially retracted (`AI-341`). |
| Action 6 | Dword p0 selects a subcommand; coordinate/range arguments are bytes. The empty-group path of subcommand 17 has no null guard (`TRIG-GROUPBOUNDS-136`, `TRIG-GROUP-005`). Subcommand 3 retains a Medium transitive setter-exclusion clause (`AI-370`). |

Compiled scalar p0 starts at +0x08 and follows the builder's packing rule;
these offsets do not replace the authored value-array layout above.
Unresolved binding and pointer lifetime retain their earlier bounds
(`TRIG-PARAM-030`, `TRIG-BIND-010`). TRIG-BIND-010 is partially retracted;
only its surviving binding clauses apply. The item value domain is not changed.

Trigger references contain node IDs, not array indices. Resolve action
IDs within the action list and condition IDs within the condition list.
— ALM-TRIG-045, ALM-TRIG-046, ALM-TRIG-047 (amended: heap/non-text gloss withdrawn)

The game and the editor readers each transfer the complete184-byte record when
the lower read completes. The game initializer and the editor no-buffer arm
zero-fill all requested records. Editor growth preserves the old records and
zero-fills only the newly added records; unused capacity is outside that span. Existing-record dialog initialization
and apply copy46 dwords through dialog+0x338; the second64 bytes are at
dialog+0x378..0x3b7. The writer submits one184-byte item per record. Native
creation, UI/name-copy behavior and a durable editor round trip remain Unknown.
— ALM-TRIGSTORAGE-163, ALM-TRIGEDITOR-164, ALM-TRIGZERO-165

### type 8 — authored loot, and type 9 — caster payload (`ALM-SACK-065`, `ALM-TRIG-049` (partially retracted))

Neither is a named-node tree, and **type 8 has no count word at all**. Both walks consume
the complete payload.

Type8 is authored loot. Type9 is caster data. The box/circle interpretation
of type 8 in retracted `ALM-TRIG-022` is invalid: trigger geometry reads the
trigger's own parameters. `R0461` consumes two distinct lists: case 9
fills `mapObj+0x2f0` for spellbook/building-caster processing; case 8 fills
`mapObj+0x2dc` for container creation and sack placement through
`R0472`. On installed single-player campaign maps, the type 8 path is
the only load-time sack source. — ALM-SACK-065, ALM-SACK-066,
ALM-LIM-067, ALM-ORD-068

```
type9: [u32 count] then count records of 26 + 6*n bytes
       +0x00 u32 tag   (runtime: ALM-T9TAG-312, partially retracted)
       +0x04 u32 X · +0x08 u32 Y
       +0x0c u16 A · +0x0e u16 B · +0x10 u16 C
       +0x12 u32 spellRaw · +0x16 u32 n
       then n elements of 6 B = (u16 kind, u16 low, u16 high)

type8: no count word - the record count is meta+0x2c (the loader's case-8 bound).
       Records of 20 + 10*n bytes; the head is 20 B only at formatVersion >= 0x3dd,
       16 B below it (L02137), and every shipped map is 0x3de.

       +0x00 u32 n      element count. A LOCAL: the arm never stores it (L02139)
       +0x04 u32 owner  -> obj+0x3c. 0 = a sack on the ground; non-zero = the id of an
                          actor that already exists, looked up in a map R0461
                          builds from the registry L00240 keyed by actor+0x8.
                          OVERWRITTEN at load by case 6 for any record a type-6
                          placement's +0x18 links to (L02127) -- 43 of 43 agree
       +0x08 u32 X      -> obj+0x40. L02140 shifts the fixed-point value down by 8 bits -> position byte 0
       +0x0c u32 Y      -> obj+0x44. L02141 shifts the fixed-point value down by 8 bits -> position byte 1
       +0x10 u32 gold   -> obj+0x48. R0472 arg 3; L02142 adds it to sack+0x3c
                          (version-gated: 0 below 0x3dd). Read on the owner==0 arm
                          only; an owned record's gold reaches no object
       then n elements of 10 B:
       +0x00 u32 item   low u16 is a PACKED code -- R0519 cuts bits 8..11 (class),
                        12..15, 5..7, 0..4 and R0520 allocates 0x84 Weapon (1),
                        0x68 (2), 0x68 (3..13), 0x50 Item (14), null otherwise. Class 14
                        takes the whole low BYTE as its index instead of bits 0..4
       +0x04 u16        read ONLY on the owner!=0 arm (L02223): 0 -> append to the
                        actor's carrier at actor+0x7c, non-zero -> actor vt+0x3c
       +0x06 u32 link   1-based index into the type-9 list, 0 = none (L02224)

       A record with owner==0 and a non-empty container becomes a Sack (new 0x44) at the
       cell; if a sack is already there R0472 merges the container and adds the gold,
       so two records on one cell become one sack.
```

`ALM-EFFLINK-072` and `ALM-EFFPOP-073` read the link operation and type 9 consumer end to end. The loader and consumer each
subtract one from a positive file link before indexing the type 9 list; zero means none and file
value one reaches zero-based record zero. Case 8 writes the referring element ordinal and owning
type 8 pointer to the target type 9 object's runtime `+0x00/+0x04` (`ALM-T9TAG-312`, its building-lookup clause partially retracted); these are runtime fields, not
wire offsets.
The consumer accepts a linked recipe only when its file X/Y are both zero and the backlink exists.
It then appends Effects in this order:

1. non-zero A becomes kind `low8(A + 43)`, with B/C as its operands (`ALM-T9CONTROL-175`);
2. non-zero low word of `spellRaw` becomes kind 41, or kind 42 for a Book;
3. every tail element becomes `(kind, low, high)` in file order, with input kind 41 remapped to
   runtime kind 49.

This construction finishes before the owner-zero branch. A ground sack and actor stock therefore
receive the same enchanted item operation; the link is not a ground-only or owner-only field.

The gold word of an owned record reaches no object. `R0461` reads `obj+0x48` once, at
`L02219`, on the owner-zero arm and only when the container exists; for a non-zero owner the
word stays in the record, and no helper the owner arm calls reads it (`ALM-OWNGOLD-339`, High for the consumer's own data flow; the callees of its four indirect calls are unread). The
map object's destructor deletes every record before mission load returns, so the owning unit
carries no record gold to its death (`ALM-OWNGOLD-340`: the bodies of the deleter and destructor read no field of the word; their callees are unread, so Medium that nothing reads the word
before the delete). One shipped record is in this state, the same on both roots: `111.alm`
record 2, owner unit 91, gold 10000, two items (`ALM-OWNGOLD-343`).

The element's 16-bit word at `+0x04` decides where an owned item goes: 0 packs it, any other value calls the actor's equip
slot. Five of the 25 owned elements hold 1, on `110.alm` (unit 46) and `111.alm` (unit 91), the same on both roots; the rest
and all ownerless elements hold 0 (`UNIT-392`, `ITEM-OWNED-028`). The potion of unit 91 is so consumed at load (Medium).

### `rom.exe` cross-reference (`ALM-CODE-023`)

The separate type-9 cell-entry arm is `UNIT-M10CELL-054`. On version-990
records, X or Y nonzero and unsigned A below 4 select it. The target key is
`u8(X) | (u8(Y)<<8)`. Its six-byte payload is:

| Byte | File source | Role |
|---|---|---|
| 0 | low byte of spellRaw | spell/operation |
| 1 | byte 2 of spellRaw | power |
| 2,3 | low bytes of tail entry 0 words 0,1 | caster source x,y |
| 4,5 | low bytes of tail entry 1 words 0,1 | operation-26 relocation x,y |

This arm reads two tail entries without a length guard. Their third words do
not feed this payload. These coordinate roles do not replace the linked-item
Effect interpretation: X=Y=0 is that other arm's eligibility condition. A bit 2
selects a separate building-caster branch with a building-key lookup; the cell
arm performs no such lookup. Mission 10 has exactly two cell selections,
(22,64) and (21,63), both spell 13 / power 1, and no building-caster selection.
The remaining nine records have zero X/Y. Runtime admission and lifetime are
`UNIT-M10ENTRY-055` through `UNIT-M10LIFE-057`.

### Type9 control predicates

`ALM-T9CONTROL-175` bounds the complete builder's use of A. Let N mean X or Y
is nonzero, and L mean the runtime backlink at+4 is nonzero. The first loop
executes these tests in order:

| Predicate | Operation |
|---|---|
| N and zero-extended A<4 | Cell write; L does not gate it |
| not L and A&8 | Actor lookup and Spellbook insertion |
| N and not L and A&4 | Building lookup and VirtualCaster construction |

Failed actor lookup skips the rest of that record. Thus A=12 reaches both
searches only when the actor lookup succeeds; it is not a pair of independent
operations. A=8 needs no nonzero coordinate. A=0x8000 does not pass A<4.
The later linked-item arm requires not N and L and treats nonzero A as
arithmetic data: kind low8(A+43). The local store maps 212/213/65535 to 255/0/42;
this does not establish that every resulting kind is valid at later consumers.

`ALM-T9ACTOR-176` fixes the inputs. The key is full32 B|(C<<16) for both
lookups. The actor path creates actor+140 storage only if absent, constructs
an entry from low8(spellRaw) and inserts it at low16(spellRaw), deleting a
previous occupied slot through its own virtual+4. The building constructor
receives no A argument. Its copied fields and bounded lifetime are in
[Buildings and casters](../unit/structures.md). Native admission and additional
record aliases remain Unknown.

`%d.alm` is built + loaded in `R0099`→`R0473` (`CMap` family).
`R0065` reads groups (type 5, `"…no groups"`) + the drop location (type 7, `"…no
drop location in .alm…"`); `R0474` reads Outpost/repopper effects (type 7). All
via a generic named-node accessor family (`R0475` find-by-name, `R0476`
get-param, `R0477`/`IsEmpty` iterate). This historical cross-reference
does not classify types 8/9 as named-node trees: their distinct record consumers
are `ALM-SACK-065`, `ALM-EFFREC-071` and `UNIT-M10CELL-054`.

### Classes offered by the editor

The map editor's objects list shows the 75 `objects.reg` classes with a nonzero
`InMapEditor`, inserted in section order (shown order Medium), and writes ID + 1
into the cell. The other seven
of the 82 classes, IDs 1, 4, 7, 10, 13, 16 and 19, have no name and no row. The EN
and RU registries give the same list. — ALM-391

### Element word 2, caster bytes and object binding

Element word 2 is read only on the linked zero-cell arm, where words 1 and 2
form the Effect operand. The cell arm reads the low bytes of words 0 and 1 of
elements 0 and 1; the actor and building arms read no element. A cell-entry
record's word 2 therefore has no read effect. A census of the list's holders and
of the element getter found no reader outside the builder (Medium for copied
pointers); the map editor copies the word and writes it back. — ALM-T9WORD-331,
ALM-392

All 438 EN and 154 RU installed cell-entry records have two elements whose
word 2 is 9078 or 9396, equal in both elements; every element of a zero-cell
record holds 0 there. — ALM-T9WORD-330

The building arm keeps low 8 bits: the tag `+0x00` goes to caster `+0x3c`, spell
and power to payload bytes 0 and 1, low8(X) and low8(Y) to bytes 2 and 3. A power
or tag of 256 reaches the caster as 0. The editor names `+0x00` scan range after
its control 1219. The AI pass takes `+0x3c` as the search radius around the cell in
bytes 2 and 3, on the larger axis, and casts from that cell. — ALM-T9CAST-333, SAV-1860

| Arm | Object lookup | Cell use | Miss |
|---|---|---|---|
| actor (not L, A bit 3) | dword B or C<<16 against actor `+0x08` (unit id) | none; no nonzero cell needed | `Can't resolve unit %d for spellbook.`, record skipped |
| building (N, not L, A bit 2) | same dword against structure `+0x08` (sign-extended type-4 `+0x12`) | payload bytes 2, 3 only | `Can't resolve building %d for building - caster`, record skipped |

The arms of `R0461` look the object up by the dword at `+0x12` and compare no
cell. That no other routine binds a type-9 entry, by cell or otherwise, is
Medium: the holders of the type-9 list are a rel32 census of the loader,
`R0461` and the destructor. — ALM-T9BIND-334

Installed maps: every one of 206 EN and 60 RU building entries names exactly
one structure id; 48 EN and 11 RU sit on that structure's anchor cell, and 158
EN and 49 RU lie off it by at most (7,2). The 20 EN actor entries, all in
`Cross.ALM`, each name one unit, 18 on its cell and 2 one cell off. No entry cell
is the anchor of two objects (footprints not measured, Medium). — ALM-T9BIND-335

## Missing Player admission

The installed ROM1 EN/RU map population contains 8094/3991 existing unit
records in 38/34 maps. Every owner selector matches its map roster; values
are 1 through 9. This is a bounded population result. RU Horror has no
Player, unit or script record despite nonzero metadata declarations
(`AI-475`).

The selected type-6 start path looks up the owner among existing Players.
A miss skips the record before actor construction, placement, Group lookup
or any actor/order stores. It creates no Player and assigns no substitute
owner (`AI-476`). The owner/group-id membership rule applies after that
admission check (`AI-449`, `AI-GROUP-009`).
 The unconditional map admission reading of `AI-449` and `AI-GROUP-009` is superseded by `AI-476`; constructor facts and matched-record membership stand.

## Mission-load invalid-value boundary

[Mission-load bounds](load-bounds.md) distinguishes local skip, continuation,
truncation and pointer-index arithmetic from completed native behavior.
Building setup can skip a definition without refusing the map; a missing
structure owner continues registration, while a missing unit owner skips
construction. A unit class that no Units row has, 200 for one, gives a unit
with id 0, which is reported and deleted (UNIT-773). Item classes0/15 skip an element. Nonzero loot-to-caster links
use unchecked local slot arithmetic, and missing stock actors reach local
dereferences. These are bounded code paths, not observed faults.
— ALM-STRUCT-324, ALM-127 (amended), ALM-CLS-036 (amended),
ALM-OWN-039 (amended), UNIT-LOAD-159, ITEM-LOAD-180,
ITEM-OWNED-028 (amended), ALM-LINK-321, ALM-LINK-322,
ALM-EFFLINK-072 (amended)

An owned type-8 record whose unit id two placed units share stocks only the last such actor of the
registry's head-to-tail order (`ITEM-270`, Medium for the load order).

Type8 record and element counts are u32 on wire but signed loop operands;
the 2^32-1 execution-limit clauses of ALM-LIM-067 are partially retracted.
The selected corpus reaches seven elements per loot record. Arbitrary
numeric text/script reference bounds remain Unknown at the unread binder.
— ALM-LOAD-320, ALM-CORP-326, ALM-SCRIPT-327

With a Building victim the swing start runs as for a unit: an invisible attacker's id-15 counter is set to 1 at `L14864` when the Building has an owner, and left when its owner word is 0 (AI-1278, Medium).

First-game Humanoid order bytes at mission start: `+0x40` 0, `+0x44` 0 and `+0x71` 1, from the order constructor, unless a start script issues Wimpy; the Humans streamer writes none of the three, and a save census of 131 Humans agrees (`AI-1381`, High / Medium).

In EN runs all Humans of missions 10, 60 and 151 had the order bytes `+0x40`, `+0x44` and `+0x71` at 0, 0 and 1 at
sub-ticks 5 to 7 (AI-1534).

## Escort end, distances, swing counter and map rows (first game)

- The unit builder adds rows in list order and skips a null row, an unknown owner, a computer owner while session `+0x11c` is set, a built word `+0xe` of 0 and a refused placement (AI-1542, High / Medium).
- The map loader reads record types 0 to 9 and seeks past any other type, so a type-10 record has no effect in the first game (AI-1543, High / Medium).

## Player list of a running map and units of player 1 (first game)

In a campaign mission the human's Player takes record 1 and `Player+0x28` = 0; records 2 to n make new Players with 1. All 28 campaign maps of each root author 0 for record 1 and 1 for the others. (ALM-408, High)

On a hosted map every record makes its own Player and a joined human gets another one. The 16 installed loose maps hold no type-6 record of owner 1. By the code such a unit goes to the first Player in the list with ordinal 1. (ALM-410, High / Medium). With a playing host an owner-1 unit is the host's; on a server without a player it is the map player's.

- First game: row 0 is an empty row that no file fills. A creature with an unknown class is logged and skipped. A person with an unknown class or definition id makes the loader read a null array, which ends the program (Medium) (UNIT-795, High / Medium, amending UNIT-LOAD-159).
- First game: the tile record's own size is ignored, the object record takes the height record's size, and the next header is read where the last read stopped. Missing tiles hold the bytes of the next record (TERR-337, High / Medium, amending ALM-TILEMAIN-121 and ALM-LOAD-320).
- First game: the map file object is freed whole right after the mission is built. The world keeps a pointer to it that nothing was found to read (Medium). (TERR-373, High / Medium)

## Readings of routines without a claim, part t (first game)

- First game, map file with two records of one kind: the size record and the planes are replaced by the second; structures, players, units, loot, casters, conditions and instants add up; the trigger list is replaced (TERR-438, High).
- First game: loot that names a unit by a number no unit on the map has makes the loader read near address 0 when the record holds a valid item (crash Medium). Number 0 means a sack on the ground (ITEM-498, High / Medium).

The building lookup uses the shifted key for bucket selection and the complete dword for equality. The spell deletion slot tests its flag after base cleanup (ALM-T9ACTOR-176).

## Additional branch conditions

ROM1 single-player unit with zero type at L23587 sends a numbered invalid-unit loading warning. Its map entry expires after more than 10000 ms at the head of the queue or can be displaced by overflow. The line is an English warning, in both programs read, that names the unit number as invalid during loading. (UNIT-773)
