<a id="rom2-databin-database--identity-survey"></a>

# ROM2 Data.bin definition database

Client `world.res:data/data.bin` and server `world_srv.res:data/data.bin`
use eight ordered groups. Their grammar matches [ROM1 Data.bin](../databin/format.md)
with a 14-byte group-C raw block replacing ROM1's ten-byte block.
The root `templates.bin` has no established complete grammar.
— R2-ASSET-029, R2-ASSET-032

<a id="positive-control"></a><a id="worldres--world_srvres-result-the-grammar-corpus-wide"></a><a id="per-group-ghidra-identity"></a><a id="per-group-result"></a>

## Primitives and group order

Integers are little-endian. CString uses the established u8 length form
(0xff selects u16 length), followed by bytes. A title array has a u16 count;
a parameter array has a u16 count and u32 values; a collection has a u32
stored count. Groups C–H reserve null entry 0 and serialize entries
`1..count-1`. — R2-ASSET-029; shared primitive reference: DAT-GRAM-003

| Group | Collections | Entry after CString name | Stored counts, client/server | Title count |
|---|---|---|---|---:|
| A | Shapes, Materials | Nine binary64 values | 7/7, 16/16 | 11 |
| B | Magic | Parameter array | 50/50 | 30 |
| C | Armors, Shields, Weapons | Parameter array, raw14, second dword array | 31,10,28 on both | 18 |
| D | MagicItems | Parameter array, raw1, CString | 97/97 | 4 |
| E | Units | Parameter array, two CStrings | 242/242 | 64 |
| F | Humans | Parameter array, ten CStrings | 290/299 | 28 |
| G | Buildings | Parameter array | 180/180 | 9 |
| H | Spells | Parameter array, CString | 35/35 | 24 |

Write each group's title array once, followed by its collections in table
order. B and G have the same record shape; collection position identifies
their distinct roles. Group C's constructor initializes seven u16 values in
its raw block; wider field meanings are not supplied by that initialization.
— R2-ASSET-029

The Buildings entry at the index of a map structure kind carries the
entry name and the six-value parameter array below, read in EN and RU
(`world.res` is byte-identical). The names line up with the structure
classes of R2-ENGINE-512 at all 24 indices; that a type-4 kind indexes
Buildings is Medium, because no read body was followed from the kind to the
collection.

Cross-reference (R2-ENGINE-2156): in the second game, the loader's type-4 branches (EN, RU) send the Shop, Inn and Pointer kinds to their own object types and every other kind to the plain Building path, and kind 0x21 reads the size extension; the EN client map build gives kinds 0x21 and 0x25 nine-piece objects and every other kind a static object, and the EN state-15 arms branch on 29 placed kinds (Medium that no other kind reader exists).

| Index | Name | Parameters |
|---|---|---|
| 0x22, 0x23 | Shop, Shop 2 | 3,3,4,0,447,511 |
| 0x43..0x45 | Multiplayer Inn 1..3 | 3,3,3,0; 191, 511, 447; 511 |
| 0x46..0x4b | Pointer 1..6 | 1,1,0,0,1,1 |
| 0x5d..0x5f | Multiplayer Kaarg Shop 1..3 | 4,4,5,0; 61439, 28671, 65535; 65535 |
| 0x63..0x65 | Multiplayer Kaarg Inn 1..3 | 3,3,3,0; 447, 191, 511; 511 |
| 0x69..0x6b | Multiplayer Druid Shop 1..3 | 4,3,7,0; 3839, 4095, 4095; 4095 |
| 0x6f..0x71 | Multiplayer Druid Inn 1..3 | 4,3,7,0; 1791, 1791, 2047; 4095 |

Where the values differ across a range, the fifth value is listed per entry.
The meaning of the parameter values beyond the titles is Unknown.
— R2-ASSET-124

<a id="column-title-schema-vs-dat-schema-007"></a>

## Parameter and title schema

| Collection | Numeric parameter width |
|---|---:|
| Magic | 28 |
| Armors / Shields / Weapons | 17 |
| MagicItems | 2 |
| Units | 62 |
| Humans | 26 |
| Buildings | 6 |
| Spells | 22 |

These are installed parameterized-row widths, not replacement values for the
stored counts. Slot i is title i+1 because title 0 names the entry. Units has
63 titles after the name title: a shared 44-title prefix and one-title suffix
surround an 18-title block replacing ROM1's eleven-title treasure/spell block.
The additional titles include serverID, knownSpells and the five school skills.
Other title arrays retain their ROM1 forms; the Spells radius title differs
only by literal quote characters. — R2-ASSET-031

Item rows hold the value 12 only as the Slot of four Armors rows (27 to 30,
the boots) and the Price of one Shields row, in no Weapons field and no
MagicItems byte; the two staves are Slot 1, attackType 3, physical 0 to 0, range
6 and 5, identical in EN and RU (R2-ASSET-297). The kind nibble of an item-name
record ID equals the Slot of its data.bin row for all 395 equipment records
(R2-ASSET-298, Medium: one generation run). Slot is Medium as the engine's
item type; the object +0x44 type of a built item is not read here. The
itemname.pkt kind 14 join to MagicItems rows uses the low byte of the ID, and
the committed kind-14 row counts of the generated table do not state it.

## Units treasure parameters

Units parameters 38..44 are titled treasure.1 Gold, treasureMin.1,
treasureMax.1, treasure.2 Item, treasureMin.2, treasureMax.2 and
treasureMask.2 in both roots. Ogre rows hold parameter 41 (treasure.2
Item) 40, parameters 42..43 300..1500 up to 308700..1353434 and mask
0x21c7ffff; Dragon rows hold parameter 41 100, parameters 42..43
1500..4500 up to 1543500..4060301 and mask 0x2c0fffff.
— R2-ASSET-224

The unit death reads them (Medium: +0xe as typeID and the template as the
data.bin row) for typeID 64 or more with +0x1a0 clear: gold is parameter
39 + rand(parameter 40) when rand(100) lies below parameter 38; then, when
rand(100) lies below parameter 41, one entry of the shop category draw for
{parameter 42, parameter 43, 100 draws, quantity bound 1, mask parameter
44}, when that draw returns any; it drops with the gold in the sack of the
unit's cell. — R2-ENGINE-940, R2-ENGINE-941

In RU the rolled item enters the bag after the unit's +0x78, +0x74 and slot items, and in the death body read the gold passed to
the sack is the rolled gold; a sack already on the cell whose bag reports 1024 or more (count routine taken as the item count,
Medium) takes nothing. — R2-ENGINE-1828

Of the 180 Units rows with values, 66 reach the roll (Medium: the same
template binding): orcs, undead and necromancers at chance 30, ogres at
40, dragons and Urd at 100. A magic
mask (dragons, M_Skeleton, necromancers) always yields an item when the
roll passes (Medium). Whether an ogre or an orc shaman, whose kept draws
are all enchanted, ever yields one is Unknown. Urd and Orc_ShamanLeader
yield none. Which enchanted draws survive the price test, so the item mix
of every bit-29 category, and whether weapons and armour stack are
Unknown. — R2-ENGINE-942

<a id="the-2556-byte-clientserver-delta-located"></a>

## Client/server values

The client payload is 149971 bytes and server payload 152527 bytes.
The 2556-byte size difference is Units +10 and Humans +2546. Units retains
the same stored count; Humans increases from 290 to 299. Other group spans
are equal; span equality alone is not a general value-equality statement.
— R2-ASSET-012, R2-ASSET-030

<a id="allods2exes-own-loading-code-q5-which-file-does-the-map-readers"></a><a id="type-id-resolution-consult"></a>

## Read and write sequence

1. Process groups A–H in order, reading each shared title array.
2. Read each collection count and the correct all-entry or reserved-zero loop.
3. Parse each exact entry programme, including group C's raw14 and second
   counted dword array.
4. Check the final endpoint against the input extent. Do not use the
   installed collection counts as parsing constants.

Structural emission uses the same order and primitive lengths. Preserve
opaque raw fields and array values; no complete semantic default set is
established. The binary loader has a once-only guard and tries loose Data.bin,
then its relative path inside World.res. Failure of both loads eleven named
`.txt` source tables and rewrites Data.bin. The actual ALM type-ID resolver
link to this table remains Unknown. — R2-ASSET-026, R2-ASSET-029

<a id="templatesbin-result"></a><a id="a2serverexe-classification-q5"></a><a id="not-yet-surveyed"></a>

## templates.bin and Unknowns

The 61802-byte root templates.bin is a distinct input. Applying either known
Data.bin group-C width does not complete it: the walk diverges in Shapes
entry 112 at byte 35004. Its competing head interpretations and data past
entry 111 remain Unknown. — R2-ASSET-005, R2-ASSET-032

No literal templates.bin reference is established in allods2.exe or
a2server.exe under the named ASCII/case/UTF-16 forms. ROM2 Map Editor.exe
contains the literal filename, but its consumer is untraced. Computed paths
remain possible. The broader absence wording of R2-ASSET-025 is narrowed to
the actual client/server literal-search scope. — R2-ASSET-025, R2-ASSET-032

The client's substantive Data.bin serializer bodies have no established
matching server functions. Generic shared helper shapes do not identify a
server consumer or disprove a separately compiled one. Complete runtime
server/classification relationships, entry semantics beyond the mapped
schema, editor consumption and original-compatible arbitrary-value writing
remain Unknown. — R2-ASSET-033

## Native NPC key source frontier

Selected EN/RU name parsers read native parameter slots 55 and 24, transfer
the low WORD to server-unit+0x14c, and the client update can copy it to the
NPC lookup word+0x1dc. The second parser replaces a WORD above 10000 by
(word/10)%1000. These positions match Units/Humans `serverID`, but the native
tables' load-time identity with these Data.bin groups remains unclosed.
This schema association is Medium. — R2-ENGINE-072

Stored serverID, transformed NPC WORD, ALM definition ID and NPC registry
section ID are distinct identities until a source join proves equivalence.
Authored key constraints, collisions after truncation/transformation and
original-compatible arbitrary-value binding remain Unknown.
— R2-ENGINE-072

Units census (EN and RU equal counts): 180 of 241 rows carry typeID, face and serverID; 13
typeID/face pairs are shared by 64 rows, each row with its own serverID; no raw serverID
repeats, none is 0 and 23 lie outside 1..0x9ff.
— R2-ENGINE-1273

The 180 rows have distinct names; the 61 rows without parameters share the empty name. Each
serverID is its own low WORD except Human's (-1, low WORD 0xffff), and no low WORD repeats: 157
lie in 600..999, 22 in 10030..10079 (CatapultBase, MercenaryCatapult and the MercenaryDruid,
MercenaryTroll and MercenaryOrc rows), and Human's is -1. — R2-ASSET-371

| typeID | face | Rows | Rows outside 1..0x9ff | Claim |
|---:|---:|---:|---:|---|
| 26 | 1 | 3 | 2 | R2-ASSET-371 |
| 81 | 3 | 2 | 0 | R2-ASSET-371 |
| 99 | 1 | 13 | 0 | R2-ASSET-371 |
| 99 | 2 | 5 | 0 | R2-ASSET-371 |
| 99 | 3 | 5 | 0 | R2-ASSET-371 |
| 100 | 2 | 2 | 0 | R2-ASSET-371 |
| 100 | 3 | 4 | 0 | R2-ASSET-371 |
| 100 | 4 | 8 | 7 | R2-ASSET-371 |
| 100 | 5 | 2 | 0 | R2-ASSET-371 |
| 100 | 6 | 4 | 0 | R2-ASSET-371 |
| 100 | 7 | 2 | 0 | R2-ASSET-371 |
| 101 | 1 | 8 | 7 | R2-ASSET-371 |
| 102 | 3 | 6 | 6 | R2-ASSET-371 |

A unit placed from a Units row counts kills and reads its card grade under its own row's
serverID low WORD, because the unit loader's name walk finds every named row first at itself,
given the table's index alignment; the 22 shared-pair rows outside 1..0x9ff are never counted
(High for the walk in EN, Medium for the placement chain to the loader and for RU).
— R2-ENGINE-1712

## Selected construction input records

Measured character input stems Start_MF, Start_FF, Start_MM and Start_FM each
match one stored Humans name in the two byte-identical client payloads and
the distinct preserved RU server payload. Their parameter24 values are
10210..10213, respectively. The known low-WORD and greater-than-10000
transformation would yield 21 for each, conditional on the unclosed native
table load-time join and name normalization. Stored parameter values and
runtime object words remain distinct identities. No EN server payload or
complete constructor acceptance was measured. — R2-ENGINE-126

The four rows store Body/Reaction/Mind/Spirit 40/36/25/17 (Start_MF),
37/39/21/25 (Start_FF), 28/20/41/32 (Start_MM) and 19/23/30/42
(Start_FM), Skill.General 0, school skill 1 at 20 and −1 for skills 2..5,
with equal values in the three payloads. Fighter rows list six iron and
leather items; mage rows a Fire_Arrow wood staff, a robe and a cloak.
Humans parameter n carries title n+1; the last title, `EquipItem`, names
the ten strings. — R2-ASSET-076

## Campaign-key template population

The equal installed EN/RU client payloads contain289 Humans and 241 Units
rows. A full-u32 selection of Humans parameter24 and Units parameter55
in 10000..10399 selects 33 and 22 rows respectively. The internal hire
families cover keys for identities1..7: XBowman, Knight, Druid, Troll,
Orc, Mage and Catapult. Controlled families include the four Start rows,
Fighter_Hero and Mage_Hero, with derived identities21,22,23. Row presence
does not prove admission; displayed names, native lookup-table joins,
overrides and complete live statistics remain Unknown. — R2-ENGINE-378

Composed (Medium; IDs 1..7): a hire with an empty server name displays `npcnames.txt` line
ID - 1, `Mercenary` in EN and `Наемник` in RU (`Катапульта` for ID 7).
— R2-ENGINE-915

## Blizzard stored row

Independent EN and RU client data.bin walks give the same 22 parameters for
row 7, Blizzard: Distribution 5, Radius 4, area-duration value 8, Spell
Duration 0 and damage bounds 10..30. The complete selected payload hashes agree.
These are stored values; they do not establish runtime lifetime or extent.
world_srv.res was not read (R2-ENGINE-395).

Zero exact Blizzard-name matches in the 241 Units templates and nine Weapons
numeric-7 candidates per root do not bind creature or weapon spells. The
placement/template/item joins needed to count Blizzard casters remain Unknown
(R2-SESSION-162).

## Units movementType and the occupant kind

The Units table of `data.bin` in `world.res` (the same file in EN and RU) has 241 entries, 61 empty and
180 rows of 62 values. Value index 32 (movementType) and index 31 (tokenSize) give these counts, equal in
both locales (R2-ASSET-327):

| movementType | Rows | Names, five rows each | tokenSize | Claim |
|---|---|---|---|---|
| 1 | 155 | every other row | 1 in 135 rows, 2 in 20 rows | R2-ASSET-327 |
| 2 | 10 | Ghost, Bee | 1 | R2-ASSET-327 |
| 3 | 15 | Bat_Sonic, Dragon, Succubus | 1, 3 (Dragon), 1 | R2-ASSET-327 |

The Humans table has MovementType -1 in all 284 populated rows (R2-ASSET-328). The engine's occupant kind
is byte +0x4a, read through virtual slot +0x20 of Unit, Human and Humanoid and 0 for the other classes;
the kinds 1 and 2 are written at cell entry +4, kind 3 at +8 and a building at +0xc (R2-ENGINE-1530,
R2-ENGINE-1532). Medium for the link from the column to the byte and for kind 3 meaning flight. The movementType 3 rows are the targets of the RU strike refusal (R2-ENGINE-1605, Medium for the column-to-byte tie); attackKind is -1 on 165 rows and 3 on 15, equal in EN and RU (R2-ASSET-343).

Cross-reference (R2-ENGINE-2137): a kind-0x21 Building whose extent bytes sum above 0 ends its init with +0x64 = 0 and +0x68 = -1, so the rule tested by the setter does not exclude any cell of the rectangle; whether a unit may enter such a cell is Medium (the refresh clears plane values 1 and 4 only where it creates the entry) and not run.

Cross-reference (R2-ENGINE-2151): a refreshed building cell whose bit is clear takes its terrain byte from terrain `+0x5414b`, the CostCracked value (EN and RU `allods2.exe`); that read, the classifier's and the terrain build's are the only reads of the terrain tables `+0x540a6..+0x54150` a displacement census finds in EN and RU `allods2.exe` and RU `a2server.exe` (Medium that no other reader exists; the server's `+0x5414b` read lies in a routine not read).

Cross-reference (R2-ENGINE-2153, R2-ENGINE-1712): the EN named Unit constructor `L2.01063` passes its argument to init `L2.01793` (committed listing; the chain's grade is unchanged), and a type-6 record changes its unit's definition values only through 0x24 and 0x26, which, when not -1, replace health `+0x94` and healthMax `+0x96` after the row load and, in the Units arm when `+0xd8` is not 2 and `+0x74` is 0, after the difficulty factor (0.5 or 1.5); the person arm drops an equal pair; the stores run only for an actor whose word `+0x0e` is nonzero (Medium for the composition).

## Blizzard reach and rate

Per target cell inside the 6 by 6 window of one pulse, at the two update rates read under a debugger in one
launch each in EN (16.1 and 32.1 per second, R2-ENGINE-1073; the rate outside a debugger and the Speed setting
behind it are Unknown), Medium (R2-ENGINE-1533):

| Quantity | 16.1 updates/s | 32.1 updates/s | Claim |
|---|---|---|---|
| Pulses per second (one per 3 updates) | 5.4 | 10.7 | R2-ENGINE-1533 |
| Hits per second per target cell | 0.149 | 0.297 | R2-ENGINE-1533 |
| Cast of 32 pulses | 5.8 s | 2.9 s | R2-ENGINE-1533 |
| Hits per target cell per cast | 0.889 | 0.889 | R2-ENGINE-1533 |

| Target | Entry queried | Hit | Arm | Claim |
|---|---|---|---|---|
| Kind 1 or 2 unit (movementType 1 or 2, which include Ghost and Bee) | +4 | yes (damage object admits; resolver rejection by +0x4c bit 8 unread in EN) | actor, water resistance | R2-ENGINE-393, R2-ENGINE-1531 |
| Kind 3 unit (Bat_Sonic, Dragon, Succubus; a flier by name only) | +8 | yes (same) | actor | R2-ENGINE-1530, R2-ENGINE-1531 |
| Building | +0xc | yes (same) | structure, B+U[0,S]-5 on word +0x42 | R2-ENGINE-1532, R2-ENGINE-1531 |
| Token, Effect | none | no | none | R2-ENGINE-1531 |

A target covering a cells inside the window and the map band `8..W-9`, `8..H-9` is hit with probability a/36 per
pulse; cell validity EN `L2.02717` equals RU `L2.01700` (61 of 61 masked-equal) and reads only ALM type-0 `W` and `H`
(the cell rule is High in both roots, R2-ENGINE-1668, amending R2-ENGINE-391 and R2-ENGINE-1533; the probability a/36
is Medium, R2-ENGINE-1533). The damage object has
no filter by caster, ally or class beyond the two slots. The rate is not measured in RU; RU is not claimed.

## Item identifier, groups and inventory picture

A ROM2 item is named by one u16 identifier. The 491 identifiers of `world.res` `data/itemname.bin` equal, in order, the identifiers of the
491 `data/itemname.pkt` records, and `main.res` `text/itemname.txt` has one line per identifier; EN and RU `world.res` are byte-equal
(R2-ASSET-419, R2-ASSET-423). The identifier splits into bit fields, which the program's field getters read (R2-ENGINE-2061,
R2-ENGINE-1513, R2-ENGINE-1327):

| Field | Bits | Meaning in the shipped data | Claim |
|---|---|---|---|
| kind | 8-11 | Slot (parameter index 4) of the Data.bin row: 1 Weapons, 2 Shields, 4 to 10 and 12 Armors, 14 MagicItems | R2-ASSET-420 |
| class | 5-7 | index of the seven class-mask words of the row; read as the Shapes row by position (Medium) | R2-ASSET-420, R2-ASSET-421 |
| material | 12-15 | bit set in that mask word (data match); read as the Materials row by position (Medium); 15 is None | R2-ASSET-420, R2-ASSET-421 |
| row | 0-4 | 1-based row of the kind's collection; for kind 14 the whole low byte, 1 to 96 | R2-ASSET-420 |

Kind counts over the 491 identifiers are 154 Weapons, 37 Shields, 204 Armors (kinds 4 to 10 and 12) and 96 MagicItems; class and
material counts are in R2-ASSET-421. For all 395 equipment identifiers the row's Slot equals the kind and the row's class-mask word
has the material bit set, a data match whose program fill is unread (R2-ASSET-420).

Cross-reference (R2-ENGINE-2155): a map sack item (u32 id, u16 word, u32 binding) has no field that sets a use limit of its own: the id selects the item row, and the limit the equip test applies is parameter 15 of that row (EN `L2.08558`, RU `L2.01311`, equal under the address mask): Armor, Shield or Weapon needs bit 0 for a non-mage or bit 1 for a mage (Medium for the class names, the row identity and other limits; reached only for a nonzero item word, which is 0 in every installed item).

The display name is line i of `itemname.txt` for the i-th identifier of `itemname.bin`; at Medium, the client loader inserts the pairs into one name map keyed by
the identifier (R2-ENGINE-2060; R2-ENGINE-267 states the same join). EN also ships `text/itemname.pat`, which no ASCII string of `allods2.exe` names (R2-ASSET-423).

In the data, the inventory picture of an identifier is `graphics.res` `inventory/<name>.16a`, with the name formatted from the identifier: material
(2 digits), kind (2 digits), class (1 digit) and row (2 digits), except that kind 14 uses material, kind and the low byte (3 digits). The
491 identifiers name the 491 members one to one, byte-equal in EN and RU (R2-ASSET-422). The EN name routine reads the identifier alone
(R2-ENGINE-2061, High). Six direct EN sites, including the shop loader (R2-ENGINE-2062), join the inventory prefix and `.16a` suffix (High).
Coverage of all displayed item pictures remains Medium because the scan excludes computed calls.

A protection spell adds its magnitude to a protection word, `+0x102` to `+0x10c` (fire `+0x104` through astral `+0x10c`), on any unit, with no class test. The Human recompute, which the Human class and the class of the vtable  x L2.06391 run as slot `+0x58`, rebuilds each resistance word from Spirit/2, adds the protection word to it through the modifier fold and then clamps it to 0..min(Spirit/2 + 70, 100). The Unit class (non-humanoid monsters, Medium) runs a slot `+0x58` that writes neither, so on the paths read its resistance words do not change (Medium: the readers of +0x102 to +0x10c were not censused; R2-ENGINE-2234, High / Medium; RU, EN for the fold and the add).

Fire Arrow, Ice Missile and Diamond Dust deliver their damage through the single-target spell object, whose step calls the damage object only when the target's owner pointer `+0x14` is nonzero. A living unit with no owner therefore takes no damage from these spells; the damage object has no target-owner branch that changes the amount, in either root, and the RU resolver's owner tests change none; the EN resolver stays Medium (R2-ENGINE-753). Fire Arrow reaches this step through the projectile of R2-ENGINE-452 (the vtable slot holding RU  x L2.08110 was not read), and Ice Missile and Diamond Dust ride on R2-ENGINE-452 (R2-ENGINE-2233, High / Medium; RU, and EN for the step and the damage object).

## Book and item casts, potions, school experience and kill value

A cast subtracts mana only when the caster's byte +0x4c has bit 4 set and the cast uses no item (+0x68 is 0); it then subtracts the spell's cost word +0xc from mana +0x9a. In the cast routine of the EN client, the RU client and the RU server, a caster whose byte +0x4c lacks bit 4 has no cost compared or subtracted; a caster with bit 4 and no item pays the word +0xc. That no other path charges mana for a cast is Medium: only word stores to +0x9a were censused (R2-ENGINE-2255, amending R2-ENGINE-544 and R2-ENGINE-018).

In RU, the school experience of a cast takes its cost from parameter 1 of the row the spell ID selects in the table at L2.08633, and the slot body reads no spell word +0xc. That this table is the Spells table and parameter 1 the Mana Cost column is Medium (R2-ENGINE-2256).

In RU, the bodies read of a Stone Curse cast from a staff (cast routine, point apply, Stone Curse arm, common suffix) call no award slot: the point apply's +0x70 call needs caster +0x68 = 0. The callees listed in the card are unread, and the census attributes calls to the nearest prologue, so the whole path is Medium (R2-ENGINE-2257, amending R2-ENGINE-487).

In RU, a kill pays the killer trunc(0.5 x V), where V is the victim's stored value +0x1c. For a human, Human slot +0x5c stores V = trunc(0.01 x the sum of the five school experiences). Template load, the item routines and item use call that slot; the award, a skill raise and recompute do not in the RU bodies read (Medium for completeness). Experience gained since the last call therefore does not count in V in those bodies (R2-ENGINE-2258, amending R2-ENGINE-480).

In RU, the item cast takes one unit of the bag item at the message's bag position. The arm that takes the bag item reads no item class; whether the client sends the message for an item without a castSpell first effect is unread. It casts only when the item's first Effect has tag 0x29 (castSpell). An empty Effect list or another first tag ends the arm after the take; no code in the arm puts the item back (Medium that it is lost). On the cell path, a spell whose row parameter 4 is not 2 returns the item to the bag (R2-ENGINE-2259, amending R2-ENGINE-405).

Item use reads no charge count. A potion Effect with flags 0 becomes singleuse (8). An Effect with neither bit 1 nor bit 2 in its flags, such as singleuse or charges alone, fails the entry test of attach and starts directly, once. A health Effect raises health up to the maximum, and a mana Effect raises mana up to the maximum. A drinker at health 0 or below gets the item back unchanged. No installed MagicItems or Spells row uses the charges keyword (R2-ENGINE-2260, amending R2-ENGINE-1831).

Such an Effect starts without a record, so a repeat does not renew it. Its stat delta adds again: attribute words cap at 100, and modifier bytes add unless the singleuse flag is set. No maximum is taken and the Effect is never linked, so no timer ends it; whether recompute (slot +0x58, unread) drops the added value is Medium, and no installed row reaches the case. The same-ID renewal applies only to Effects that pass the entry test (R2-ENGINE-2261, amending R2-ENGINE-1164).

Potion Medium Mana holds mana=+30 and Potion Big Mana holds mana=+100; Potion Big Healing holds health=+100. A living fighter with a mana maximum gains up to the potion's amount, capped at the maximum. Neither item use nor the mana arm tests the caster's class; the Human slot +0x40 gate of R2-ENGINE-1831 tests the mage bit only for Armor, Shield and Weapon items, and that a potion passes it is Medium (R2-ENGINE-2262, amending R2-ENGINE-1695).

## Goods, inns and transfers

A map scroll's price is MagicItems column 0 of its row: the base item price slot reads the effect list only for type 5 (a book, Spells parameter 21 of the first effect, 0 with no effect). A type-9 element's spell power does not enter. High for the slot in EN and RU, Medium for every scroll in play (R2-ENGINE-2335, amending R2-ENGINE-267 and R2-ENGINE-941).

An enchanted weapon, from a map or a shop, costs its base product plus each castSpell (0x29) effect's own price, plus one surcharge on the sum S of the other effects' sizes; then a signed compare holds the total at 19999999. The spell price takes the type-9 power without the shop's level bound (R2-ENGINE-265); the word is 16 bits, signed. A tag-1 effect returns its own dword at once, with no cap. High for the slot, Medium for prices in play (R2-ENGINE-2336, amending R2-ENGINE-267).

Enchanted armour, of a town or of a map, is priced by one slot. The first tag-1 effect in list order ends the walk and its dword is the price, uncapped. A negative S adds the negative surcharge trunc((1.5^(S/70) + 1) x S x 50), and no lower-bound compare stands in the slot. High for the walk and the signed arithmetic, Medium for exact prices (R2-ENGINE-2337, amending R2-ENGINE-267 and R2-ENGINE-1824).

Script action 28 moves every item of U's pack to V's when V's pack holds fewer than 1024 entries; the count is tested once. At 1024 or more V's pack is unchanged, U gets a new empty pack, and U's items stay in an old pack that no field read holds (lost in play: Medium). High for the bodies (R2-ENGINE-2344, amending R2-ENGINE-1748 and R2-ENGINE-1828).

## Death drop on a refusing cell, strikes, placement stores, ranged delay, damage kinds and area spells (additions)

When the cell refuses the new sack of a death or action-20 drop, EN destroys the sack together with the unit's old bag and does not add the gold; no other cell is tried in the bodies read (the callees `L2.03314`, `L2.06911`, `L2.11077`, `L2.07040`, `L2.07016` of the destroy are not read), and the unit already holds a new empty bag. After a lookup miss a cell refuses when its plane-two byte has bit 0; `L2.04148` would also refuse when the record holds an object at +0x10, but a lookup miss with a held +0x10 needs plane-one bit 0x20 clear, and no read shows that state. High for the EN bodies, Medium for what the destroy frees and for which cells refuse at a death, RU Unknown (R2-ENGINE-2910, amending R2-ENGINE-940 and R2-ENGINE-1748).

## Ranged delay against an ownerless building (additions)

The EN strike check leaves the ranged distance term at 0 when the target's owner `+0x14` is 0, so a ranged attack on an ownerless building winds up for the charge byte alone. Neither listed body (the strike check and its distance helper) tests a structure kind (the callees `L2.04640`, `L2.05662`, `L2.05663`, `L2.05664`, `L2.13812` and the virtual `+0x1c` are not read): in the listed bodies an owned building gets the distance term like a unit, from its position getters and its virtual `+0x1c` size byte, and any target gets 0 at a distance of 1 or less. High for the EN bodies; Medium that an ownerless building holds 0 at `+0x14` and for an owned building's distance (R2-ENGINE-2919).

## Creature attack kinds 1 and 2 (additions)

A Units row of attack kind 1 puts the low bytes of min and max - min into the blow's second pair, which the resolver adds on every call with no hit test and cuts by the target word `+0xc6`, the resistance word of magic kind 2 (the water kind of Sphere 2 spells, Medium for the name). A row of kind 2 puts the negated low bytes into the magic part and leaves the magic kind 0 (the kind byte `+0xbb` is unwritten and the zero block is read in RU only, Medium), so the EN default arm adds the positive part uncut when `L2.01042` returns (unread; the RU twin is a diagnostic call under `+0x63c` = 3, R2-ENGINE-2592), with no school, resistance or absorption: min 10, max 20 gives 246..492 under those two premises. No installed Units row uses either kind. High for the EN stores and the default arm's add, Medium for the composed damage (R2-ENGINE-2920).

## Cell occupants and area targets (additions)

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
- Shield and two-handed weapons: equipping either moves the other to the bag when the weapon's parameter 14 ("2 handed") is 2; neither equip refuses because of the opposite slot (a shield with word `+0xc` = 0 and the parameter 15 test still refuse); parameter 14 as the 2 handed column is Medium, so bows and the crossbow are never worn with a shield (R2-ENGINE-2973).

In EN plane two, which the pick-up ring test reads, bit 0x40 marks a cell whose entry `+0x2c` holds an occupant of a kind other than 3 and bit 0x80 one whose `+0x30` holds a kind-3 occupant: the footprint pass's set and clear store the unit there and refresh the plane; the object class at the pass's 14 call sites (units of kind 1 or 2 where read) and the four setters with no direct reference (`L2.06931`, `L2.06933`, `L2.06932`, `L2.06934`) are Medium (R2-ENGINE-3105; narrows R2-ENGINE-3011 and R2-ENGINE-1214).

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

## Trap cell of map 53 and other divergence answers (additions)

- The one action-25 node of `53.alm` (144 x 144, one file in both roots) writes its event on cell (15, 121). That cell is outside the 8-cell ring, its type-1 bit 0x2000 and 0x200 tests are clear, its type-3 byte is 0 and its tile class is 5, and no type-4 element lies within 8 cells, so the build's stores skip it and plane-two bit 0 is clear after the build (Medium: R2-ENGINE-3243 leaves the code after the copy unread and R2-ENGINE-1214 leaves 4 terrain routines unread); that it is still clear when the trigger fires is also Medium (R2-ENGINE-3705).

- A unit raised by Animate Dead: the arm tail stores no timer, caster field or summon key (the calls are unread); the Unit class award slots +0x68 and +0x6c return at once, so a creature's kill of it pays no experience (Medium); of 27 calls through [reg+0x64], 3 are classified; the victory transition detaches it by class (older claims) (R2-ENGINE-3709).

- A building caster leaves the caster list (Session +0x7c, +0x10) by the structure resolver (a blow or Blizzard on its building) or, among the direct calls found, when the whole list is drained: the victory world clear, and L2.15974 (whose callers are shutdown and the container destructor by registry name); its built Unit casts at most once, with mana 0 and no cooldown (R2-ENGINE-1561, 1740, 1562; Medium) (R2-ENGINE-3711).

- The executor step arm sets +9 = 0 and state 0 only when L2.00491 reports the position idle; the common tail returns at once unless the empty-route flag +0x98 is set, then acts on the order in +0x50; a new order is stored by its setter (Medium), and the step arm runs on until the advance routines store 0x80 in the offset bytes (R2-ENGINE-3713).

- The cast message 0x86 carries the caster id (type 0x8b with its cell in place of the id when the caster has class word 0), the spell ID 2n+8, the target id and the delay, and no power; a computer mage draws among the book slots 1..28 that its mana pays, with flag +0xa clear (uniform at divisor 0x8000, Medium) (R2-ENGINE-3714).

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

## Pick-up centre cell in EN (additions)

The EN pick-up ring search tests the centre cell with the record test alone and each ring cell with the footprint test
of R2-ENGINE-3011 as well (R2-ENGINE-4065).

## Price of a plain death-item clone (additions)

With bits 28 and 29 set, a clone that draws no enchantment (rand(100) at most 50) keeps the price +0x1c of its
candidate, copied by the base copy, and still takes the [min, max] price test (R2-ENGINE-4136).

- Second game: a cell refuses a sack when bit 0 of plane two is set: blocking building cells, statics, impassable tiles and water, the map's border and a Wall of Earth (Medium: no other setter was found); a unit does not refuse it (R2-ENGINE-5769, High / Medium, amending R2-ENGINE-2910).

- Second game: no Units row has a spell mask with maximum mana 0; Urd alone has mana without a mask, and stands once per root on map 110 (R2-ENGINE-5795, High).
- Second game: a mage following (order 0x11) at 2 cells up to its distance, and a player's idle mage, with or without a staff, reach the same idle heal choice when no enemy is a candidate: himself first, then the ally with the least share of health below 1.0 (R2-ENGINE-5796, High / Medium, amending R2-ENGINE-3768).
- Second game: the shipped data gives an item at most 6 effect units, so the four bits of the record are never exceeded (Medium: sources taken to be complete) (R2-ENGINE-5805, High / Medium, amending R2-ENGINE-5287).
- Second game: the row accessor tests no bound; the Inn's two item bags hold no row of MagicItems, so its class filter meets no potion, scroll or book (R2-ENGINE-5808, High, amending R2-ENGINE-4468).
- Second game: a creature's physical damage stays coded in unit bytes +0xb4 (base) and +0xb5 (spread). The resolver decodes it at each blow into locals: with bit 7 of the base set, base = (low 7 bits) x 15 and spread x 15. A kind-3 row of 128 or more is decoded too. No other server decoder was found (Medium) (R2-ENGINE-5880, High / Medium, amending R2-ENGINE-483).
- Second game: a creature's weapon of attack type below 10 from its Units row is added once, at the end of the template loader, as raw bytes modulo 256 onto the coded pair, and the sum is not coded again: each weapon point counts 15 for a coded pair. A_Skeleton.5 with its bow strikes 300 to 600 before armour, not 195 to 390 (R2-ENGINE-5881, High, amending R2-ASSET-343). Files the original wrote hold such sums (R2-ENGINE-5881).
- Second game: Units row F_Skeleton.5 has minimum 262 and maximum 197. Its spread wraps in one byte, the pair is 145, 252, and he strikes 255 to 4035 before armour (R2-ASSET-343, High; the sheet's 255-4035: Medium).
- Second game: of a creature's record only the physical pair is scaled. Defence +0xbe, absorption +0xc0, to-hit +0xa6 and health +0x94, +0x96 are plain signed words; the second pair +0xb7, +0xb8 raw bytes; the elemental pair +0xb9, +0xba negated bytes read as unsigned. No other code was found (Medium) (R2-ENGINE-5885, High / Medium).
- Second game: the server sends a creature's damage only to its owner, as two bytes: the coded pair plus the second and elemental parts. For another player's creature the panel decodes the client's own copy of the row pair, without the weapon: A_Skeleton.5 reads 195 to 390 (other senders: Medium) (R2-ENGINE-5887, High / Medium, amending R2-ENGINE-1607, R2-ASSET-343).
- Second game (EN): an effect "a-b" splits at the first dash; stored are a and b-a, one byte each. For the key `damage` only a is added; the five elemental keys use both. "10-5" gives an element 10..261 (Medium); no dash gives nothing (R2-ENGINE-6000, High / Medium).
- Second game (EN): the table turned into running sums is the item effect table (Magic), columns 4..27, only when read as text; the installed data.bin never falls there, so holds the sums already (Medium). Weights by item kind; a negative cell is 0 (R2-ASSET-494, High / Medium).
- Second game (EN): eleven text tables in `World\Data\` are read only when data.bin is neither loose there nor in world.res; all eleven must exist, then a loose Data.bin is written. The .reg route has no direct caller or stored address (Medium) (R2-ASSET-495, High / Medium, amending R2-ENGINE-4731).

- Second game: the loader of Items.reg, Shapes.reg, Materials.reg, Buildings.reg and Spells.reg has no caller and the writer of `Data_updated.lst` jumps to its end, so no value comes from these files (R2-ENGINE-6124, High). In EN, only one of four row wrappers passes the member at +0x20.

## Shop, square and inn rooms (additions, set 5)

- ROM2 (EN = RU) the 1,024-double table is a bell curve, 1/exp(x^2) for x from -1.6 to 1.6, in the generator of the shop stock. The only search in it serves a fill routine without a caller, so no goods are chosen by it (Medium). (R2-ENGINE-6094, High / Medium) In EN, the generator comparator returns zero for equal signed prices at +0x1c.
- Second game: the braces of a Units weapon text hold only castSpell, in 46 rows; the effect apply skips that tag and these weapons have pair 0, so the creature's damage pair stays that of its row (R2-ENGINE-6173, High, amending R2-ENGINE-5881).
- Second game: an effect counter above 9600 is not lowered (R2-ENGINE-695, R2-ENGINE-1165). No effect text of the database (at most 1920) holds one; a spell's counter is above it at powers 138 to 215 (Shield), 150 to 227 (Protections) and 166 to 243 (Bless, Curse, Haste, Slow), then the 16-bit word wraps (Medium) (R2-ENGINE-6183, High / Medium).
- Second game: spare routines for a straight-line distance, a stock quantity set by item byte +0x45, dice sums and group centres have no way in (Medium: direct references); the distance in use takes the larger axis (EN = RU) (R2-ENGINE-6321, High / Medium).
- Second game: two lists of names, six for women and nine for men with an empty first place, are read only by the template load for a template name that begins with "Hero"; no row of the installed tables has one (that `#summon` is the only way: Medium) (R2-ENGINE-6323, High / Medium). In EN, the two end callbacks walk seven and ten string slots backwards.
- Second game: taking off armour or a shield subtracts the item's block of 8 words and 6 bytes from both blocks of the person and its weight from +0x8e, with no floor and no limit, so the two cancel while the block is unchanged (Medium); effects of the item are apart (EN; RU by comparison) (R2-ENGINE-6324, High / Medium, amending R2-ENGINE-2719).

- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. Neither the victory routine nor the party placement of the next mission clears it (no such town save was found: Medium) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).

- Second game (EN = RU) text tables: a short row leaves 0, an empty cell -1 (Shapes, Materials: 0 for both), extra columns and members drop. Keywords count in small letters only. A row over 2,560 bytes overruns (Medium) (R2-ASSET-554, High / Medium, amending R2-ASSET-495).

- Second game (EN; RU in part) data tables read from Data.bin: row 0 of weapons, armour and shields is empty. Getters test no bound: a weapon or building number past the end makes nothing, a spell's or armour's is read past it (R2-ASSET-578, High / Medium).
- Second game (EN = RU) data.bin ending early gives "Invalid or outdated", result 2; a cut in the last row's values is silent. The program start ignores result 2, the server start reads again and gives up. Later bytes are not read (R2-ASSET-590, High / Medium).

- Second game (EN = RU) Shapes.txt and Materials.txt: a missing column is 0. Lines under 12 characters are passed over. Room is made for 7 shapes and 16 materials and never grows: one line more is written past the table's end (R2-ASSET-626, High / Medium).
- Second game (EN = RU) text tables: the text of Spells, Magic Items, Units and Humans is what follows the line's last tab. A line ending in a number gives that number as the text; a line without a tab gives the whole line, name included (R2-ASSET-627, High).

- Second game: in the text tables of the rules a row is numbered by its place among the lines not passed over; Materials and Shapes have room for 16 and 7 rows and a longer file runs past it; the column titles are saved in data.bin, and only those of Humans are used afterwards (R2-ASSET-620, High / Medium).
- Second game EN: an item number without a record is read as 3 bytes; only a counted piece in a list with no extra byte is that long, else the next item starts inside it (what shows: Medium). A shop drops the piece; a card has empty text (R2-ENGINE-6972, High / Medium).

Equipment class comes from ID bits 5..7. EN L2.01054 tests material in descriptor word +0x1c + 2 times class. The seven raw mask offsets 0 through 12 by twos match the data. Direct loader provenance remains Unknown. (R2-ASSET-297, R2-ASSET-420)

Orc_Sword.4 and Orc_Sword.5 both start with manaMax 0 in EN and RU. Neither can pay the Teleport cost of 60 at that maximum. (R2-ASSET-293)

Six of eleven direct EN calls to L2.03708 build `graphics/inventory/<name>.16a`. Kind 14 changes the name, with the same directory and suffix as other kinds at these sites. (R2-ASSET-422)

The EN item lookup reads the ID map built from BIN and TXT (R2-ENGINE-2060). Neither mapped client contains a literal itemname.pat in ASCII or UTF-16LE. Constructed paths remain Unknown. (R2-ASSET-423)

Every type-8 item ID matches itemname.bin. There are zero misses among 139 EN and 327 RU occurrences. (R2-ASSET-254, R2-ASSET-419)

## Static cases and limits


- EN cannot start a campaign if the loose file is selected and ends inside Humans, assuming the same file on retry. (Medium, R2-ASSET-590).

## Client observations

EN shows Lady Moro if the host creates Hero_Unarmed.f1 with that spelling and sends the name field. (Medium, R2-ENGINE-6323)

EN shows no separate Shapes class label in the inspected information panel and ordinary item card paths for classes 0 through 6. (Medium, R2-ASSET-421)


## Static findings and limits

EN, High for unchecked address base + 32 times the spell byte. No bounds fallback at that getter. Fault versus displayed text is Unknown for an unspecified number and heap contents. A readable adjacent row and an invalid value pointer are different outcomes. See R2-ASSET-578.

EN, High for parsing. With both binary sources absent, missing trailing cells stay zero. Shapes lines shorter than 12 or starting with a tab are skipped. Blade in place of blade in weapon column 6 gives 0. Accepted Shapes row eight writes past seven rows. Completion after that write is Unknown because adjacent memory matters. See R2-ASSET-626, R2-ASSET-554, R2-ASSET-495.


- Second game: of two item slots in one action or check the last is used (EN) (R2-ENGINE-1680, High).
- Second game: of two building slots in one script action or check the last is kept (R2-ENGINE-1680, High).

- Second game (EN = RU): a shop's shelf gets one copy of each admitted book, with quantity 1 (R2-ENGINE-265, R2-ENGINE-5199, High).
- Second game: a unit felled in mid-step keeps both cells of the step closed until its death routine or a raise; death opens both, a raise the second one; at health 0 a walker's body keeps them. A SAVE holds the marks, the occupant and the walk record, and a LOAD closes the same cells again (R2-ENGINE-7570, R2-ENGINE-1213, R2-ENGINE-1215, R2-ENGINE-1222, High / Medium).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play, a Shield with a counter above 9600 does not run out: 10931 stood through 10540 timer calls and through SAVE and LOAD, while a Shield of 6043 fell by 1 at each call (EN) (R2-ENGINE-6183, Medium).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game, seen in play: the item of a death is the entry of the sorted list at the drawn index (the drop forced by a memory write) (R2-ENGINE-940, Medium).
- Second game, seen in play: a death on a closed ground cell leaves no sack; its item and gold are lost (the drop forced by a memory write) (R2-ENGINE-2910, Medium).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).

## ROM2 mission rules

- Made armour and shields multiply item value 9 by the two +0x50 factors and add 0.5 before truncation for defence. Absorption truncates item value 10 times the two +0x58 factors. (R2-ENGINE-1367, R2-ENGINE-7853)
- At zero table maximum a fixed building starts whole in the main pass unless map word +6 is zero and Indestructible is clear. Only SHALLOW type 120 in both editions and Forbland type 133 in RU meet both tests on installed maps. (R2-ENGINE-7858)
