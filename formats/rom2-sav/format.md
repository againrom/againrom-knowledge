<a id="rom2-single-player-save-bsg"></a>

# ROM2 single-player save (`Bsg&`)

A ROM2 `game*.sav` has the ROM1 [`Asg&` envelope](../sav/format.md) with a
different magic word. The simulation document shares its head, Player-list
position, world-present byte and trailer with ROM1; the world half, the
Player body and the physical tail differ. This page lists the differences
only; where it says "as ROM1", the [ROM1 SAV references](../sav/format.md)
apply. Nine frozen EN saves now have complete structural document and physical
partitions under the selected successful-transfer grammar. Four omit the world
half; five include it. Numeric controlled/owner-key matches find one
Player-1 Group Human per file; which Human is the active party member stays
Unknown. Native LOAD completion and first-frame party state remain Unknown.
The earlier four-point measurements below retain their
own population and grades.
— R2-SESSION-017, R2-SESSION-018, R2-SESSION-075, R2-SESSION-078,
R2-SESSION-099

The [nine-save LOAD contract](#nine-save-load-contract) gives the complete
partitions, Human fields, book populations and remaining restoration Unknowns.
— R2-SESSION-233, R2-SESSION-234, R2-SESSION-235, R2-SESSION-236,
R2-SESSION-237, R2-SESSION-238

## Envelope

| File offset | Width | Field | Rule |
|---:|---:|---|---|
| `0x00` | 4 | magic | `42 73 67 26` = `Bsg&` (0x26677342); ROM1 is `Asg&` |
| `0x04` | 4 | `blobEnd` | Writer patches the first offset after the blob; the reader discards it, the slot list seeks to it |
| `0x08` | 4 | version | Writer emits `0x0BAD0002`; reader rejects values of `0x0BAD0001` and below |
| `0x0c` | 4 | `blobBytes` | Length of the blob |

The blob is `u32 outWords` plus word-codec packets, as ROM1
[Encoding](../sav/encoding.md#word-codec). A 256-byte label follows the blob.
The slot list reads the label at `blobEnd`. — R2-SESSION-017

## Decoded document

```text
head                  u32, u32, CString, 11 x u32, mission u32, difficulty u32
Players               u32 metadata, then list of Player (below)
dead actors           list
worldPresent          u8
if worldPresent != 0:
    list              first world list
    list              second world list
    terrain           sparse key list, sub-object, u32 identity key
    session           10,374 raw bytes
    list              third world list
    list              ROM2-only object list
u32 0xBADFACE1, u32 0xBADFACE1
trailer state         400 bytes
```

The earlier positional identification of Buildings, SpellEffects and Sacks
was Medium. Selected native programmes and five complete mission-buffer walks
now give Building/Pointer and SpellEffect-derived instances; observed Sack
and extra-list counts are zero. — R2-SESSION-235, R2-ENGINE-603

The ROM2
reader reads both trailer words unconditionally and compares neither. ROM1 reads
the second only when the first equals 0xBADFACE1. The ROM2 world-half load builds the map from the named scenario before
reading terrain. — R2-SESSION-018

### Terrain and session

Terrain stores one `u32` per cell whose byte in plane two is above 0x0f, over
cell indices `0x807` up to `0xedee` (exclusive). The key is
`(index << 16) | (plane-two byte << 8) | plane-one byte`. The key list is
followed by one sub-object written through its own virtual slot and a `u32`
identity key. The ROM1 cell rows do not appear. The key count is u16, or
0xffff then u32, followed by four bytes per key. Under the selected
constructor, the sub-object has the same escaped count followed by u16 key
and raw 60 bytes per entry. — R2-ENGINE-603

The sub-object writes every entry it holds, with no cell test: the count,
then buckets 0..99 by `(key >> 4) mod 100`, chain order within a bucket (the
buckets of the nine files do not decrease; the order inside a bucket is not
tested, and the slot value that binds the map to this body is Medium). An
entry is created at the first field set on its cell, which gives plane one
bit 0x20, and deleted when a clear leaves it empty, at 8 create and 6 delete
sites among the direct calls in EN code (Medium that no other path creates or
deletes one). Refresh sets the cell's plane-two byte to its plane-one byte
with bit 0x20, so a refreshed entry cell is in the key list (Medium that every
entry cell is refreshed). The key list also holds cells without an entry. In
the nine mission saves of the two owner directories
every entry key is in the key list with plane-two bit 0x20:

| Mission | Files | Keys | Entries |
|---|---|---|---|
| 10 | 5 | 1,782..1,830 | 125..126 |
| 20 | 2 | 2,131..2,282 | 474..475 |
| 30 | 2 | 3,623..3,638 | 427..430 |

— R2-SESSION-310, R2-ENGINE-758

A raw60 entry, at stored entry offsets (field names from read uses are
Medium):

| Bytes | Field |
|---|---|
| +0x00, +0x01 | plane bytes copied from the cell at create and written back by refresh |
| +0x02 | layer count |
| +0x03 | zero at create; no access in the routines read (Medium) |
| +0x04, +0x08 | occupant of kind 1..2, occupant of kind 3 |
| +0x0c | building |
| +0x10 | object |
| +0x14..+0x2b | six effect-layer pointers |
| +0x2c, +0x30 | footprint occupants, kind other than 3 and kind 3 |
| +0x34..+0x39 | cell event: +0x34 kind; +0x35..+0x39 arguments passed to `L2.03574` / `L2.03575`; for kind 0x17, +0x38 and +0x39 are read as a destination cell |
| +0x3a | the entry's own cell key, u16 |

In the five EN mission-10 saves every +0x3a equals the entry key, bytes
+0x34..+0x39 are zero, and every nonzero DWORD at +0x04, +0x08, +0x0c, +0x2c
and +0x30 is a saved self key of the same save. — R2-SESSION-266

Each byte group comes from its own setter at SAVE: the plane bytes from the
cell at create, +0x02 from the effect-layer routine, +0x04/+0x08 from
placement, +0x0c from the building setter, +0x10 from the object setter,
+0x14..+0x2b from the effect setter, +0x2c/+0x30 from the footprint
routines, +0x34..+0x39 from the event writer and +0x3a from create. In the
nine mission saves (2,432 entries) bytes +0x02, +0x03, +0x10..+0x2b and
+0x34..+0x39 are zero in every entry, +0x00 is nonzero in every entry (6..16
in the mission 10 files, 6..8 or 6..9 in the others), +0x01 is 0 or 1 in the
mission 10 files and 0, 1 or 5 in the others, and +0x3a equals the key.
— R2-SESSION-311

The footprint pass clears a unit's +0x2c (kind 3: +0x30) from the ring around
its position and sets it on the position square and, at a step start, on the
target square — R2-ENGINE-673, R2-ENGINE-1213

A nonzero event kind acts when an occupant is placed on the cell (kind 0x17
stores the target pair into the unit's command word) or arrives there;
refresh reads +0x3a as the cell to write back. — R2-ENGINE-673

The event bytes +0x34..+0x39 are written by L2.03589, whose direct callers
are the type-9 stage and script action 25; it replaces them. No delete site
read passes a record with a nonzero +0x34, so a written event stays in the
saved entry (Medium; other writers Medium). Kind
0x17 passes a unit at the cell centre to the cell move toward the cell (+0x38, +0x39) (Medium for units outside the three step callers).
— R2-ENGINE-1776, R2-ENGINE-1777, R2-ENGINE-1778

A building is stored in +0x0c of each cell of its width (+0x60) by height
(+0x61) rectangle whose bit, row x width + column, is set in the building's
+0x68 mask; the cells whose bit is set in the +0x64 mask get mask 5 in both
plane bytes at refresh, the others have masks 1 and 4 cleared. The Building
destructor zeroes +0x0c over the same cells without comparing it with the
building. — R2-ENGINE-1212

For a walking unit of one cell, in the bodies read, +0x04 (kind 3: +0x08) is
on the cell named by the unit's position bytes (Medium as an invariant) and
moves to the next cell when the fine coordinate crosses into it; +0x2c (kind
3: +0x30) is on both cells of a step from its start until the unit reaches
the centre of the target cell, and on the one cell of a standing unit (the
stage table is Medium; the direction of the step vector written by `L2.06918`
is read in R2-ENGINE-1470, the stage table's Medium for the occupancy premise
stands). — R2-ENGINE-1213

Plane two is rebuilt from the entry at each refresh: 0x20 for an entry, 0x40
for +0x2c, 0x80 for +0x30, 5 for a blocking building cell or a nonzero +0x20;
bit 0x10 of both planes survives refresh and delete and has its own setter
and clearer. +0x04 and +0x08 set no plane bit. Four other plane writers are
unread. — R2-ENGINE-1214

Removal zeroes +0x04 or +0x08 without comparing it with the unit; the
footprint clear compares. Death (EN body; the RU call site is a scan hit)
clears the unit from its position square and from the ring around it, which
holds both cells of a step in progress. For an entry whose +0x04 names a
unit positioned on another cell: in the bodies read a load keeps such an
entry as read (R2-ENGINE-1222, Medium); what the original then does with it
is Unknown. — R2-ENGINE-1215

By a reference scan of `allods2.exe` in both roots (direct call, jump and
address forms; Medium), the placement, the removal and the refresh have no
caller outside the terrain code; the makers of a unit reach none of them by direct calls
(EN); whether a building made at LOAD does is Unknown. — R2-ENGINE-1221,
R2-ENGINE-1222, R2-ENGINE-1216

The EN load calls the Players reader (the unit records, Medium), then the
Buildings reader, then makes a new terrain object and reads the per-cell
records into it; the post-load calls follow. The terrain constructor's two
passes make no direct call to one of the 36 scanned entry writers (call lines
read; their callees `L2.06926`, `L2.06958`, `L2.06957` and `L2.06956` are
unread; Medium). The RU order is unread. — R2-ENGINE-1220

The EN Building Serialize reads the footprint size and both masks from the
file and calls neither the building init nor the setter; the routine that
makes each Building object from the file is unread. In the bodies read
(Medium), an entry's +0x0c after a load is the file's number, replaced by the
object on a key hit. — R2-ENGINE-1221

An Outpost, the type-10 group object, is a Building in the Buildings list. Its Serialize calls Building Serialize and
nothing else in both roots (R2-SESSION-502). The RU Building body directly transfers the fields listed in R2-ENGINE-2372. Outpost slot 1 and indirect persistence remain open.

A load builds an Outpost through its class record ("Outpost", size 0xcc, schema 1, base Building): the default
constructor and init leave empty member and template lists, group number 0, reload 120 without S, and no countdown
store (Medium: the archive reader and Building Serialize are unread here). In the bodies read such an Outpost has no
member to re-create; whether it appends an empty group 0 to its owner is Medium, and whether a loaded game re-forms
Outpost groups, and the countdown after a load, are Unknown. — R2-SESSION-503
Outpost SAV and LOAD, RU and EN: Building Serialize transfers the Building words only (+0x40, +0x42, +0x44, +0x46, +0x48, +0x60, +0x61, +0x64, +0x68 and the 0x16-byte embedded block at +0x4a) after the base words; no word at +0x6c..+0xc8 is transferred. A map-built Outpost before any event holds the Building constructor words, +0x14, +0xac, the init words and +0xbc from the pass (RU only); +0xb0 = +0xb4 = 120 * S / 100 holds when no type-10 entry matches the group's +0x1c, and a matching entry overwrites +0xb0 and +0xb4 with e1 * S / 100 and sets +0xb8, +0xc4, +0xc8 and +0xbc by its flags (R2-ENGINE-2484, R2-ASSET-120, R2-ENGINE-1670; Medium for the complete list, the flag tests lie beyond the rows read). Slot 14 of the Outpost vtable is unread (R2-SESSION-635, R2-ENGINE-2484; High / Medium).

By two reference scans of the EN executable (Medium), no call site of a cell
writer or of the positioning routine lies in the read load bodies. In the
bodies read (Medium), entry +0x04, +0x08, +0x0c, +0x2c and +0x30 after a load
are the file's numbers, replaced by objects on a key hit; no read body
compares one with the position of the object it names or writes it again from
a loaded unit or building. The routines that make a Unit from the file and
their constructors are unread, and no save was counted against the building
and unit records. — R2-ENGINE-1222

Cross-reference (R2-ENGINE-2154): the message sink EN `L2.06997` (RU `L2.05959`), called by the actor builder, the script compiler and the mission-load stage, formats its argument and logs it or sends it to chat, then returns after its calls (Medium that the load goes on: its callees are unread).

These are readings of both executables; no run of the original observed a step, a death or a load.

Session is 4,000, 1,000, 48, 400 and 4,908 raw bytes, then `u8`, `u8`, `u32` and
three `u32`: 10,374 bytes against ROM1's 4,374. Only the first and fifth
widths differ from ROM1. — R2-SESSION-019

| Session bytes | Part | Written by | At LOAD |
|---|---|---|---|
| 0..3999 | 1,000 DWORD registers | session init, the script compile, the script tick, script nodes | kept; the script compile stores each 65538 check's parameter 0 again |
| 4000..4999 | trigger latches | the trigger runner | kept |
| 5000..5047 | performance timer: counter start 0..7, stop 8..15, frequency 16..23, ticks 24..27, milliseconds 28..31, frequency / 1000 at 32..35 | the session constructor and the turn routine | kept; the next turn rewrites start and stop |
| 5048..5447 | 400 bytes cleared by init; no other user found in EN, RU or the RU server (R2-ENGINE-5229) | session init | kept |
| 5448..10355 | diplomacy: bytes 1, 1, 0, 0, owner DWORD, 70 x 70 matrix | the diplomacy constructor and methods | kept; the owner DWORD is replaced at post-load |
| 10356, 10357 | two bytes with zero stores only | session init | kept |
| 10358..10361 | a counter, a divisor of the debug statistics; equal to register 999 in the nine files (Medium that it is a turn count) | the turn routine and, twice per call, a routine with no direct caller | kept |
| 10362..10373 | the result-tick DWORDs of R2-ENGINE-623 and R2-ENGINE-624 | script nodes | kept |

In the nine mission saves the frequency is 10,000,000, bytes 5048..5447 and
10356..10357 are zero, bytes 10358..10361 equal register 999, the diplomacy
bytes 0..3 are 1 1 0 0 and the matrix diagonal holds 0x12 at 8, 7 and 6
cells in missions 10, 20 and 30. The meaning and readers of bytes
5048..5447 and 10356..10357 beyond the transfer are Unknown; a sweep of every displacement in 5048..5447 in both clients and
the RU server finds the clear and the two transfers only (Medium that no computed index reaches them). — R2-ENGINE-760,
R2-SESSION-312, R2-ENGINE-5229

Cross-reference (R2-ENGINE-2130, R2-ENGINE-2132, R2-ENGINE-2133): the win counter Session +0xbe0c is written by the
init, instant 4 and a detector with no E8/E9 call or raw DWORD reference found (Medium that it never runs), and read by the client and server result ticks (the server tick has the client tick's three branches in this order, R2-ENGINE-2132); the serializer passes its
value and address, so whether a LOAD restores a nonzero counter is Unknown; a map with no action 4 node sends no
victory (Medium).

Eight Againrom-written mission-10 files and their original resaves store the
diagonal as 2 with no cell holding bit 0x10. The EN server sets a Player's
own relation bit 8, which the fog stamp needs, only from the diagonal's bit
0x10; see "EN mission-10 sight, map reveal and command timing". —
R2-SESSION-339, R2-ENGINE-826

The first 4,000 bytes are 1,000 DWORD registers, register n at bytes
4n..4n+3. Session init sets register 901 (bytes 3604..3607) to 1 and
register 999 (bytes 3996..3999) to 0; one routine adds 1 to 999 before it
runs the triggers. No other reader of either was found in the scanned code
and in the 209 + 48 + 197 map operands of check 19 and instants 3 and 8.
The five EN
mission-10 saves hold 901 = 1 and 999 = 1, 1, 17, 141 and 0.
— R2-SESSION-265

Cross-reference (R2-ENGINE-2113): the REG register loader reads section
`Variables` of `World\Mission\scr_<name>.reg`, register number from key
`Variable` and value from key `Value`; no such member is in `scenario.res` or
`world.res` of the two roots (Medium; whether the body runs is Unknown).

The six register compares of the trigger runner `L2.00517` read registers
named by check slots for check ids present in the map, below 54 in both
46-map corpora; a trigger naming an absent id is unread. Registers 100..999
have direct writers only in session init, the script tick (999) and
instant 1 (902). In the nine mission saves they are nonzero only at 901 (1)
and 999 (1, 1, 17, 141, 0; 1, 91, 5, 0). — R2-SESSION-313

On LOAD the terrain post-load pass replaces each nonzero pointer DWORD by
its saved-key lookup and keeps the saved number on a miss; bytes
+0x00..+0x03 and +0x34..+0x3b, the session block, the Player raw blocks and
the Building base word +0x0c pass without a value test. — R2-ENGINE-676

LOAD inserts each stored entry without a key, plane or count test; a
repeated key replaces the earlier entry. Plane one and plane two of a listed
cell come from its key, not from the entry; a cell outside the key list
keeps the planes the map construction gives; plane zero is not stored. No
LOAD step read re-runs create or refresh (Medium for later steps).
— R2-ENGINE-759

## Building casters

The list `[Session+0x7c]+0x10` holds the building casters built from type-9 records. The document serializer carries it
in both directions through `R2.0173`: count, then each object; LOAD clears the list and reads each object back and
appends it (the clear, count and object reader bodies are unread; Medium that LOAD rebuilds the list from the file).
Whether the map build that LOAD runs also runs the caster stage is Unknown. The caster stores, after its base, byte
`+0x3c` and the 6-byte block that `+0x40` points to. The list sites are read in RU; the EN site is Medium. This list
is the "extra" list of the paragraphs above; its observed counts in five saves are zero (R2-SESSION-235, R2-ENGINE-601).
The layout row "ROM2-only object list" and the Unknown "Nonempty Sack/extra restoration" name the same list. — R2-ENGINE-1011

Bytes 0 to 3 of the block are the spell, power and cell bytes of the map record; bytes 4 and 5 are not written by the
arm. At run time the caster's target is chosen among the units within the record's radius and the cast entry `L2.05951` called
on the chosen unit, which builds a transient Unit for the cast. The world phase deletes that Unit when its recovery
ends (Medium); whether a save written during those few steps stores it is not read. — R2-ENGINE-1008, R2-ENGINE-1560,
R2-ENGINE-1561, R2-ENGINE-1740

The caster constructor (EN `L2.05956`, RU `L2.05954`) allocates the block and writes none of its bytes; the block
constructor only returns its object. Bytes 4 and 5, the target pair of the six-byte descriptor, are therefore written by
neither constructor body nor the map arm as read, and a save carries what the allocation left in them unless an
unsearched routine writes them (Medium); their values are Unknown. In the routines read the caster stores no target
cell: its consumer reads bytes 0 to 3 and picks a unit (Medium). — R2-ENGINE-4600

## Player number

A Player's number is the signed word at Player +4. Registration gives the smallest number below 32 that no listed
Player holds, from 1 or, under three tests, from 16; with none free and +0x2c equal to 0 it takes a counter, of which
the stored word keeps the low 16 bits, and logs a warning. No compare in the three registration bodies bounds the
counter value. — R2-ENGINE-2070

The constructor stores 0; a stack-frame Player holds 9999 and is reset to 0 before the routine read as its destructor
(Medium); LOAD reads the number from the save word (Medium); the client message arm passes the message byte as the
number (Medium; the store is not read). — R2-ENGINE-2071

Each join with Session +0x74 set builds its own Player; a freed number is free again once its Player is no longer
listed, which ends at the removal pass; +0xa44 is stored apart from +4. `MaxPlayers` bounds the connections of the session. — R2-ENGINE-2072, R2-ENGINE-5993

No map or cfg field is copied to +4 in the bodies read; the largest number in a save is Unknown. — R2-ENGINE-2074

## Player body

The scalar prefix has the same 51 bytes and type order as the ROM1 Player,
with different runtime offsets and the same XOR key on the two obfuscated
fields. After it, ROM2 writes 2,560 raw bytes, then the group list, then 36 raw
bytes. ROM1 has the group list, 32 raw bytes and a Diary; ROM2 has no Diary.
— R2-SESSION-020

The 2,560 raw bytes are Player +0x44; among the seven EN `push 0xa00` sites the
readers are SAVE `L2.03617` and the 0xba arm of the builder `L2.01061`
(R2-ENGINE-675, amended by R2-ENGINE-1270). They are zero
in the five EN mission-10 saves except one byte of Player 0 in game0006. A
census of loaded +0x1c0 pointers in the terrain routines hits 27 offsets
read (heuristic; the base is not shown to be a Unit); LOAD remaps the
DWORD +0x7c of that block by saved key.
— R2-ENGINE-675

In EN, the unit-list routine of the tick adds 1 to the byte at Player +0x44
plus the victim's identity word +0x14c (identities 1..0x9ff) while that byte
is below 14, after it adds 1 to +0xa4c (victim class 0x21..0x3f) or +0xa48
(any other victim); a character-file load copies 0xa00 bytes to +0x44, LOAD
reads the 2,560 bytes from the save, and the constructor clears them. That the
routine counts kills is Medium: the meaning is taken from its conditions (a
unit in state 0x10 with a live killer), not from a run. — R2-ENGINE-772

The 2,560 bytes are one byte per unit identity word +0x14c (1..0x9ff); byte 0 is never counted.
The found server writers are the constructor clear, the kill count, the character-file copy and
LOAD; the found readers are the kill test, SAVE and one message builder whose two arms send one
byte (0xb3, after a kill) or the run-coded block (0xba).
— R2-ENGINE-1272

EN builder `L2.01061` sends 0xb3 for a nonzero index and 0xba for index 0; its four direct calls
are the join handler, one arm at `L2.07220` and `#modify +knowledge` (index 0), and the kill count.
— R2-ENGINE-1270

The RU builder `L2.08373` is the same body under the address mask. The arm at `L2.07220` serves
client message 0xbe, which the EN client always sends and to which it attaches the named file only
when it opens and is shorter than 0x8000 bytes: for a Player without a hero the server loads the
file, copies the file's section B (High in EN; the RU server loader is not read, Medium) into +0x44 and sends 0xba. What the arm does with an empty
message is Unknown. So the values written into +0x44 during play are 0 at construction, one more
per counted kill up to 14, the uploaded file's section B, and the saved bytes at LOAD (Medium for
the completeness of that list). — R2-ENGINE-1711, R2-SESSION-512

Across SAVE and LOAD the kill grades travel only in this raw block (Medium), and LOAD writes it
back raw. The client copy that the unit card reads is in no SAV transfer that the `0x3f70`
displacement scan finds (Medium). It shows the loaded grades only after a 0xba send. The found
0xba sends are the join handler, an arm at `L2.07220` and `#modify +knowledge`.
— R2-SESSION-417

The kill-derived state of a mission or town file is this Player body record: the 2,560 bytes and
the counters +0xa48 and +0xa4c. In EN every mission start (application mode not 3) sends client
message 0x04 (Medium for the completeness of the four call sites); its server arm runs the join
handler, which sends 0xba to a Player with a hero. Whether loading a save runs that mission start is not read (Unknown).
— R2-SESSION-486

Cross-reference (R2-ENGINE-2157): a mission started from one map constructs owners with `+0x38` cleared when Session `+0x74` is nonzero (set by mode below 2 or by map dword 0x84 above 1; Medium, R2-ENGINE-108, R2-ENGINE-334); the join refuses a character outside the bound read from map dword 0x88 (Medium for that identity, R2-ENGINE-1842); party placement draws from a drop list at Session `+0xc0` whose writer is not found; a Player without a hero joins with no party; a campaign mission is marked and targeted only for records on the `scenario.dll` available list (R2-ENGINE-430) and entered through the 0x468 case (R2-ENGINE-523), and IsMissionAvailable has no client caller (Medium, R2-ENGINE-421), so no further availability test is shown.

By the bodies read (Medium for the order a player sees; no run): main-menu button 1 (0x426),
whose name Multiplayer is inferred (Medium), shows a character list view; its OK leads through a
protocol list and a join, host or local popup to a map choice, which sets the map name that the
mission start takes. On an eligible EN result tick, a return request is consumed before party placement starts at the recorded cell, a map drop, or the coordinate fallback. The actual cell is Unknown. The EN client sends the return request from the Space key arm when its branch conditions hold (Medium in multiplayer; the one found sender; the delay before the return is Unknown).
— R2-ENGINE-1844, R2-ENGINE-1846 [routine names partially retracted, R2-ENGINE-5220], R2-ENGINE-1843, R2-ENGINE-1865, R2-ENGINE-1908

Cross-reference (R2-ENGINE-2143): besides app +0x5d0, the EN multiplayer map list keeps each map's type-0 64-byte field as the entry's string +4, or the file name when that field fails a character test; the map choice shows it as the name (R2-ENGINE-5859) and the 512-byte field as a hint (R2-ENGINE-6111).

Pointer +0x6c is 24 in the five EN saves. No reader of a Building's base
byte +0x0d and no constructor store to its word +0x0c was found in the read
EN bodies (terrain module listing, serializers and constructor chain);
seven of 16 structures hold a nonzero high byte in four of the
saves. — R2-ENGINE-674

The body does not write the cheat flag (Player +0xa78); the constructor
sets it to 0. That a loaded Player therefore starts with cheats locked is
Medium: the load-time construction path was not read. — R2-SESSION-135

Gold is prefix field +0x3c, stored XOR 0x5c073f4d like +0xa48. The prefix
ends with Player +0x38, the controlled hero's saved address, and the
Player's own saved address. Load passes the latter to a map insert and
+0x38 to a map lookup after the groups are read; that these register and
resolve saved addresses is Medium, since the two map callees were not
read. — R2-ENGINE-323

The four frozen saves store gold at decoded offset 113 (A/C) and 114 (B/D)
as 1543978149, which unmasks to 1000. — R2-SESSION-146

### Automatic-casting preferences

The selected EN Player call passes its `+0x34` pointer to preferences
serializer `L2.01536`, which transfers 36 raw bytes. This interval includes
the support preference byte `+0x20` read through the owning Player in the
selected RU support policy. The local transfer width is High; ordinary SAV
reach and the autocast field join are Medium. Mission and town preservation,
per-Player initialization and later overrides remain Unknown.
— R2-SESSION-150

The retained High local-width and Medium field-join grades use first support
before the 160-window limit. Acquisition later reached a conservative minimum
of 169 windows; the completed late comparison is excluded from those grades.
— R2-SESSION-150

## Selected RU Group boundary

The selected RU Player list calls each Group body directly. Group first
invokes embedded +0x20, then a helper on its +0x3c pointer; the helper invokes
its own +0x4c pointer before the Group member path. — R2-ENGINE-191

Under the selected construction paths, both embedded virtual +8 calls bind
to one counted two-byte-element programme. Other runtime classes/vptr
mutations and complete ordinary-save reachability remain unproved.
— R2-ENGINE-199

The count prefix c(n) is 2 bytes for n<65535, otherwise 6 bytes: u16 65535
then u32 n. With complete successful archive transfers and normal helper
returns, embedded load consumes c(n)+2*n. Store writes declared count n but
traverses L linked nodes, giving c(n)+2*L; no local n==L check is shown.
The intervening raw request is 80 bytes. Its reader can return short and the
caller ignores that return; transport/refill targets remain unread.
The reached local embedded CFG shows no explicit reference/alias transfer.
Unread append, lifecycle and transport/refill callees can still affect archive
or global state. A caller that passes no archive operand does not rule out
those effects.
These conditions prevent unconditional native LOAD authority.
— R2-ENGINE-200

Walking the published first-Player prefix gives Group starts 2707 in A/C
and 2708 in B/D. Record order and same-offset coincidence establish no
current-player identity. — R2-SESSION-083

With the selected constructor target and complete successful transfer,
both embedded counts are 0 in each frozen revision. Member count 1 then
lies at 2791 in A/C and 2792 in B/D; the first member operation starts at
2795/2796. Short-read, transport/refill and other-class alternatives remain
Unknown beside this conditional boundary. The walk stops before members;
complete Group extent, member identity and native LOAD remain unproved.
— R2-SESSION-091

The member writer calls the published u32 helper for its count, then repeats
a call with the archive and selected item pointer. Group load reads count
and items in its own inline loop; the writer body's separate reader branch
is not reached by this Group path. Reference/body helpers, native class,
alias and membership grammar, actual hero/party and complete LOAD remain
Unknown. — R2-ENGINE-192

### First Group member

Every archive object reference is a u16 tag, or 0x7fff and a u32 tag. A
clear top bit is an earlier object index, 0 for null, with no payload.
0xffff introduces a class: u16 schema, u16 name length (below 64) and the
name. Other tags name an earlier class. A new class and then the new object
take the next two indices of one shared counter, before the object's own
payload. Load matches the name against registered class records and checks
the caller's expected class. — R2-ENGINE-207

Human adds no bytes to Humanoid. Humanoid is the Unit programme, 24 raw
bytes, then twelve Item references for slots 1..12. — R2-ENGINE-208

| Unit part | Bytes |
|---|---|
| base | raw 12, u32, u16, u16, u32, u16, u32, u32 saved address, u32 (38) |
| references +0x20 | u32 count, then references |
| two word lists | count (u16, or 0xffff then u32), 2 bytes per element, each |
| raw blocks | 24, 22, 24, 64, 180, 184, then a third word list |
| scalars | 4 x u8, 3 x raw 4, 3 x u8 |
| references | +0x74, +0x78 |
| name | counted string |
| scalars | 14 x u16, 2 x u8, 2 x u16, u8, u32, 3 x u8, u32, u8 |
| packed | u32 (u16 +0x14c, two flags), u32 |
| reference | +0x68 |
| gate +0x7c | u8; if set: u32 count, references, u32, u32 |
| gate +0x140 | u8; if set: u32, u32 n, references for 1..n-1 |
| tail | 4 x u32, u8 |

The gate +0x140 list with n > 0 is Medium; the rest is High.
— R2-ENGINE-209

### Repeated-victim history

The read RU and EN Unit SAVE/LOAD bodies have no explicit transfer or reset
of the repeated-victim array at Unit +0x1a8. The Unit save loads the
dwords at +0x1c0 and +0x1c4 as receivers of helper calls; the widths 180
and 184 and the raw-block reading are R2-ENGINE-209's, and the helpers were
not re-read. On that basis the two blocks are separate pointees (Medium)
and do not cover that embedded header. No file
offset or width for history is established. Omission is Medium: helper,
global-alias and archive-construction effects remain unclosed. Under a
fresh constructor (R2-ENGINE-1173) and unchanged helper behavior, the code
read in both roots, with no run of the original, has LOAD start with an
empty list; a reused destination can keep its prior history. Native LOAD
and the next award remain Unknown. — R2-SESSION-410, R2-ENGINE-1173, R2-ENGINE-209

Recursive `.sav` pathname enumeration found no file in the two named ROM2
EN/RU install trees (pathname match only; archives and other extensions
not searched). That bounded directory result is High; the original saves
read by earlier claims were not re-examined for list bytes, so a byte
witness from these two roots and runtime persistence remain Unknown.
— R2-SESSION-411

The raw 180 block is the movement block at Unit +0x1c0. Byte 0 is the
facing and byte 1 the heading; LOAD reads the block back over the one the
constructor filled. In five original saves 355 of 356 Unit and Human
records hold the two bytes equal. High for the RU transfer and the
values; Medium for EN and for a loaded unit keeping them. — R2-SESSION-362

The class a summoned creature belongs to (vtable `L2.02314` in RU) has this
programme in slot +8, read from the class and not from a file. Its owner
+0x14 and +0x1a0 are stored; no step covers +0x148, the caster key that the
world pass counts (R2-ENGINE-776, R2-ENGINE-1255; a probabilistic cull, not an
established admission cap). Which units a mission save writes, and what
+0x148 holds after LOAD, are Unknown. — R2-SESSION-326

In EN the Summon arm names the creature `Squirrel`, `Turtle` or `Foot_Animated`
by a 1..3 draw, appends `.` and the level digit for levels 2 to 4 (level =
caster word +0xb2 / 25 + 1, clamped to 1..4), lets init match that name to a
Units row, places it within radius 6 and stores key +0x148 = caster dword +4.
— R2-ENGINE-4040. The EN placement tests each cell for a row of 12 or more
(only while Session +0x74 is set) and then for a free footprint on both planes.
— R2-ENGINE-4041. Every unit built through the EN constructor `L2.03160`,
which the factory `L2.17276` calls, gets +0x148 = 0 from init: the key is 0
after construction by this factory (High); that a LOAD-rebuilt summon is
uncounted holds only if LOAD uses it and no later store sets the key (Medium).
— R2-ENGINE-4042

A unit that spell row 22 builds from a corpse with the constructor has the
same class and programme. Once the unit is placed, owner +0x14 is the
caster's, +0x1a0 is 1 and +0x148 is 0. The packed u16 +0x14c holds the
template serverID (657, 664 or 628) when the template loader runs, which
is inferred from a string layout. A unit the arm reuses from the dead-unit pool keeps its own class,
whose programme was not read. Which units a mission save writes is
Unknown. — R2-SESSION-327

A unit that Summon builds gets +0x1a0 = 1 before its placement. Placed,
it gets a new id at +4, owner +0x14 and key +0x148 from the caster
(+0x14 and +4), a new Group at +0x70 in the owner's group list with order
code +0x50 = 0xb, and the coverage word +0x1a4 from the recount. The
state sender ORs a field mask into the dword +0x114 + 4 * id for a player
id 16..31 that does not cover the unit while Session +0x74 is nonzero, and
clears that dword when it sends. The cell test reads footprint mask byte
`[+0x1c0]+5` (0x41 from the block constructor) and tokenSize +0x49. A
placement that fails leaves +0x1a0 = 1, no id, owner or Group store, and
the unit off the grid. The cast's recovery byte +0x6c on the caster
includes a draw of 0..3, taken in the actor step that runs the apply;
the weapon term is 0 without a weapon and at most 12 (R2-ENGINE-1261).
Session +0x74 has two known stores: server init's and the map build's.
Which of these a mission save writes is
Unknown. — R2-ENGINE-788, R2-ENGINE-789, R2-ENGINE-790, R2-ENGINE-791,
R2-SESSION-329

An Item writes the 38-byte base programme that Unit also calls first,
then u32-counted references and
u16, u16, u8, u8, u8, u16, u16, u8. Weapon adds raw 24, raw 22, u8 and a
reference; Armor adds raw 22 and u8. — R2-ENGINE-210 (amended)

The Weapon reference is the weapon's Spell: LOAD reads it with class record
RU L2.01180 / EN L2.05316, named Spell (size 0x14, schema 1). The EN LOAD bodies read (Weapon
`L2.05355`, Spell `L2.02975`) test nothing on it; the object reader `L2.03455`
and the RU Spell bodies are unread. — R2-ENGINE-904, R2-ENGINE-210

In all four saves the first member is a new Human (class index 3, object
index 4). Its payload runs 2806..4024 in A/C and 2807..4025 in B/D,
1218 bytes. The byte fit is High; reading it as the native LOAD result
inherits the conditional Group framing above. — R2-SESSION-099

Unit +0x74 holds a new Weapon (103 bytes). Humanoid slot 7 holds a new
Armor (77 bytes); slots 8, 9, 10 and 12 hold Armor by earlier class.
All other references are null; no earlier-object alias occurs.
— R2-SESSION-100

A/C and B/D member bytes are equal. A and B differ only in the raw 12,
raw 180, raw 184 and +0x50 raw 4 Unit blocks. — R2-SESSION-101

#### Hero fields

The producer builds the hero from a Humans row: template load copies the
row's parameters in order into Body, Reaction, Mind, Spirit (+0x84..+0x8a),
HealthMax (+0x96), ManaMax (+0x9c), speed (+0x8c), the six skills
(+0xa8+2i), typeID and face (+0xe, +0x4b), timing and token fields. The
producer then writes the chosen attributes, the name (+0x80), the owner
Player (+0x14) and +0x14c. Binding each read to its parameter title is
Medium. — R2-ENGINE-319

School skills sit at +0xa8+2i, their base at +0x116+2i, the main skill at
+0x23c, each school skill's experience at +0x23c+4i (i = 1..5) and the sum
at +0x130. — R2-ENGINE-320

A hero taken from a character record or through the reuse path derives each
school skill from its experience E through the threshold table
T(L) = trunc((1.1^L - 1) x 1000), and the loaders and the reuse path
rebuild the sum from E; at template load E = T(skill). The level from E is
the largest L with T(L) <= E for E below the dword past the table, which was
not read. That dword is the first of an object a separate routine constructs
(Medium: the constructor body and the object's other readers are unread), and
the skill-from-experience loop reaches it only for E at or above T(149)
(R2-ENGINE-1159). — R2-ENGINE-485 (High for the law, Medium for the exact values and
for the set of readers), R2-ENGINE-489 (High for the arithmetic of the
bodies read, Medium for the roles)

Recompute derives HP and mana maxima, speed, sight (+0xa4), defence
(+0xbe) and resistances (+0xc2+2i) from the attributes, then adds the item
modifier totals held at +0xd8..+0x113. — R2-ENGINE-321

The hand weapon is reference +0x74, an Armor sits in the Humanoid slot its
own +0x58 names, the bag is gate +0x7c and the spellbook gate +0x140 is set
only when ManaMax is positive. — R2-ENGINE-322

The four frozen saves hold one Start_MF hero: attributes 41/34/24/17, Axe
20 and Shooting 10, experience 7320, HP 149/149, mana 0/0, speed 18. Face
+0x4b = 32 disagrees with the static template load, which writes 5.
— R2-SESSION-144

Hero +0x14 and Group +0x44 hold the Player's saved address; Player +0x38
holds the hero's. That load maps them back to the Player and the hero is
Medium for the hero's two words and High for the Group's, read in EN.
— R2-SESSION-145, R2-SESSION-1292

Each of the five Armor objects carries +0x58 equal to its slot; the item
identities are Unknown. — R2-SESSION-148

Twenty-nine positions have no direct store in the selected writer
bodies, among them +0x8, +0x18, +0x78, +0x8e, +0x98, +0x9e, +0xd4..+0xd7,
the raw 12 and 184 blocks and the raw 180 block except +0xa. Unread
callees of the Unit constructor (the base constructor and the
constructors of the embedded objects at +0xa6, +0x114 and +0xd4) are
candidate writers of the base fields, +0xbb..+0xbd, +0x114..+0x12b and
+0xd4..+0xd7. The main skill +0x23c is set from the row only when the
template name contains `_Hero` or `Start_`. — R2-ENGINE-319

A run measured the hero field the Hall score reads as 62653614; that dword occurs once each in two saves at file
offsets 0x2010 and 0x200f. Its block is not established (Medium). — R2-SESSION-390

#### Hero inventory

The bag at gate +0x7c is an item list: u32 count, Item references head to
tail, u32 insert index (+0x1c, 0x7fff appends) and u32 weight sum (+0x20).
LOAD empties the existing list and appends the references in saved order
(Medium: the clear and append helpers were not read); +0x1c and +0x20 are
read back, not recomputed. Worn items are the
references +0x74, +0x78 and slots 1..12, never bag entries. — R2-SESSION-165,
R2-ENGINE-402

| Record | Bytes in order |
|---|---|
| Item | base 38 (u32 +0x1c price, u32 +0x14 owner); u32 count and Effect references; u16 ID +0x40, u16 quantity +0x42, u8 type +0x44, u8 class +0x45, u8 material +0x46, u16 +0x48, u16 weight +0x4a, u8 +0x47 |
| Effect | base 38; u8 tag +0x3c, u8 flags +0x3d, u32 +0x40 (two u16 values), u16 +0xc |

An Item without effects is 54 bytes after its reference tag; each Effect
adds its reference tag and 46 bytes. Item +0x3c, +0x4c, +0x4d and +0x50
are not stored; LOAD rebuilds +0x3c from +0xc. The order and widths are
High; constructor values for the unstored fields are Medium; no save with
a nonempty bag was read. — R2-SESSION-165, R2-ENGINE-403

Cross-reference (R2-ENGINE-2155): a map sack item (u32 id, u16 word, u32 binding) has no field that sets a use limit of its own: the id selects the item row, and the limit the equip test applies is parameter 15 of that row (EN `L2.08558`, RU `L2.01311`, equal under the address mask): Armor, Shield or Weapon needs bit 0 for a non-mage or bit 1 for a mage (Medium for the class names, the row identity and other limits; reached only for a nonzero item word, which is 0 in every installed item).

Unit initialization builds the bag. An empty bag stores count 0, +0x1c
32767 and +0x20 0, the constructor values; the four frozen saves hold
exactly this for their one hero. No first-Player Group member of the four
frozen saves holds a nonempty bag; the bag of S01 was not reached and
other Players were not walked (138 files examined by magic). In the
bodies read, unit death, a character file load and two script instants
replace the bag with a new empty list; respawn and the victory transition
create a bag only when the pointer is null.
— R2-ENGINE-410, R2-SESSION-169

At death the bag first takes unit +0x78, +0x74 when its row parameter 15
is not 0, and the slots; a template name holding "NPC" (Medium) or +0x1a0
empties it. The item roll then adds at most one generated item with
quantity 1, and a nonempty bag or nonzero gold drops in the sack of the
unit's cell. Whether the death's walk of unit list +0x20 and its virtual
call +0x38 drop anything else is Unknown. — R2-ENGINE-943, R2-ENGINE-940

In RU the bag keeps its carried items and then takes, in order, unit +0x78, +0x74 (row parameter 15 set), the Human
slots 1..12 (virtual +0x4c; the Unit body adds nothing) and the rolled item. A stackable item joins an equal stack
already in the bag; another item goes to bag position +0x1c when that is below the count, else to the end (Medium).
In the RU death body the gold passed to the sack is the rolled gold; no read of a unit gold field was found in that body
(callees and other writers of the sack gold word not searched). A sack already on the cell takes the bag's items one
unit at a time, unless its bag reports 1024 or more (count routine taken as the item count, Medium), when it takes
none. — R2-ENGINE-1828

EN and RU write the same bytes at Medium: the EN serializer bodies were
read, their list and reference callees were not. RU items carry one more runtime dword
(+0x54, not stored), so RU Weapon and Armor fields sit 4 bytes above EN's.
— R2-ENGINE-407

### After the first member

After its members the Group writes u32 +0x1c, +0x40 and +0x44 (a saved
Player address) and ends; the Player then writes 36 raw bytes and ends.
— R2-ENGINE-324

+0x44 names the owner; the Group stands in a Player's list. In saves the two agree:
in 141 distinct saves read, 104 of them by the original, all 3581 Groups name the
Player whose list holds them (High for the count, Medium for the writers). EN play
puts a unit's Group into the list of the unit's owner; a Group made without a unit
names nobody until one goes in. No act that parts the two was found (Medium). A file that parts them loads like this in EN: an owner earlier
in the file stays, a later or unknown one becomes null, and the members get the
holder as owner (High). RU was not read for this, and what play then does is
Unknown. — R2-SESSION-1291, R2-SESSION-1292

In the four frozen saves these are 0, 0 and 254852752 from 4024 (A/C) and
4025 (B/D); the first Player ends at 4072 and 4073. B/D continue with
0x8001, an earlier-class tag; what follows is Unknown. — R2-SESSION-147

## Physical tail

The [native campaign and selected client tail](campaign.md) gives the paired
record contracts, catalog membership restoration, current-index limits and
buffer transfer rules. Field meanings and complete live-state coverage remain
Unknown. — R2-SESSION-031, R2-SESSION-032, R2-SESSION-033, R2-SESSION-034,
R2-SESSION-035, R2-SESSION-036, R2-SESSION-037. The two final u32 of the pair
record are the Hall +4 and Hall +8 fields the Hall of Fame score reads. — R2-SESSION-384
By direct E8 or E9 references and dwords in the EN and RU `allods2.exe` images, no routine adds a second document row after the startup row (1, 1); a save written with a second row would carry both rows (R2-SESSION-666, R2-ENGINE-2618, R2-ENGINE-2619; Medium). The callers of the array growth and insert methods are not scanned and could add default rows (R2-SESSION-663). `a2server.exe` holds an adder-shaped window whose roles are inferred by order and whose callers are not scanned (R2-ENGINE-2620).

After the label ROM2 writes the [`&YA1` store](../rom2-reg/format.md) with the
ROM1 root names (`Character`, `GameOptions`, `SpellBook`, `Objects`,
`Inventory`, `Projectiles`, `Fog`). It then writes in order:

| Block | Layout |
|---|---|
| Pair list | `u32 count`, `count` pairs of `u32`, then two `u32` |
| Scenario record | 4,096 raw, 320 raw (4 by 4 cells of 20 bytes), `u32 count`, per node `u32`, `u32`, raw 16, then `u32` current index |
| Nine blocks | each `u16`, `u16`, `u32 length`, `length` raw bytes |

No ROM1 campaign record is found in this position; no ROM1 campaign routine was
compared byte for byte, so that the three blocks replace it is Medium. Field
meanings outside the campaign bank and selected location fields below remain
Unknown. — R2-SESSION-021

### Scenario campaign state

Bank slot 770 is at bytes 0xC08..0xC0B of the Scenario record's first
4096-byte bank, not at an absolute SAV-file offset. Selected ScenarioLoad
reads its saved raw bytes before catalog reconstruction. Native cold-LOAD
delivery and later client writes remain Unknown (`R2-SESSION-154`,
High for transfer and offset).

Town-3 availability records store u32 ID 3, u32 kind 2, then raw 16 bytes.
The final current index is a list ordinal with default zero, not a fixed
town-3 value. Reconstruction uses catalog kind/ID matching; complete
membership and accepted visits remain open (`R2-SESSION-155`, High for
identity and representation, Medium for full membership).

The 4,096-byte bank holds 1,024 DWORD slots. At DLL NewGame return all are
zero except slot 768=10. The initial current/available record has raw type 2
and ID 1. Later client character choice writes slots 776/781 from its flag
bits 0x40/0x80; the DLL return is not the complete client initialization state.
— R2-SESSION-023 (the initial TALK clause is partially retracted; the
NewGame-return contract stands)

Ordinary Leave normalizes nonzero slots 532+i to 1 or 2 according to incoming
512+i, then clears 512+i for i=0..19. It sets completed slot 896+ID and clears
current. The selected mission-10 case adds record type 1, ID 20 availability and movie
output 1. The common divisible-by-ten rule advances stage slot 768 by ten.
Slot 773 is cleared; nonzero incoming slot 775 invokes an availability
restoration branch. These are conditional native transitions, not a general
linear mission sequence. — R2-SESSION-023 (the initial TALK clause is
partially retracted; these Leave clauses stand)

The [departure transition](campaign.md#departure-transition) gives the per-ID
additions, output values, bank stores and the slot 768 stage rule of the
ordinary Leave routine. Catalog identities behind the restoration branch, the
output consumer and the array after the bank remain Unknown. — R2-ENGINE-145,
R2-ENGINE-146, R2-ENGINE-148, R2-ENGINE-149, R2-SESSION-047, R2-SESSION-048,
R2-SESSION-049, R2-SESSION-050, R2-SESSION-052

The [inn contract](campaign.md#inn-stage-options-and-town-2-talk) separates
catalog identity, bank stage and returned options. EnterInn reads bank768;
its client ABI passes an option array and count pointer. The named fresh
ordinary departures10/20/30 yield stages20/30/40, so town2 is first admitted
at 30 and an admitted revisit after mission30 uses 40. Arbitrary bank
writers, restored state and runtime scheduling remain Unknown.
— R2-ENGINE-159, R2-ENGINE-215, R2-SESSION-107

Stage30 returns NPC22/topic30 kind3, NPC2108/topic31 kind3 only at 927=0,
and NPC2110/topic39 kind0. Stores fill the option buffer; kind3 TALK admits
catalog type1/ID-topic pointers to availability. NPC22/topic30 also
sets533=1,553=2. The selected client lists kinds0/3 as talk actors and
passes the complete word after dispatching npc%dtalk%d text.
— R2-ENGINE-216, R2-ENGINE-219, R2-ENGINE-220

The fifteen fixed continuation predicates require current-record ID and
bank values; NPC2022 families have no stage gate. The named early writer
path enables none at stages20/30, but all live bank states remain open.
A separate dynamic tail can emit kind1/ID1 immediately after Leave20.
The initial topic10 TALK also writes 769=1, correcting the partially
retracted availability-only clause of R2-SESSION-023.
— R2-ENGINE-161, R2-ENGINE-217, R2-ENGINE-221, R2-SESSION-109,
R2-SESSION-110

The [remaining inn bodies](campaign.md#remaining-inn-bodies-and-pre-50-visits)
give all 25 additional stores and their gates: stages40/50, shared60/70/80,
90,100,110. Kind3 chooses type1/ID-topic admission through TalkTo; the two
kind0 topics48/49 have no selected bank or catalog effect. Native contracts
are High, while composed presentation remains Medium.
— R2-ENGINE-223, R2-ENGINE-224, R2-ENGINE-225, R2-ENGINE-226,
R2-ENGINE-227, R2-ENGINE-228, R2-ENGINE-229, R2-ENGINE-230

With incoming DWORD stage s, Leave31/32 preserve s and Leave30 gives s+10
modulo 2^32; this local algebra is High. With no intervening stage writer,
Leave31/32 would retain 40 after the named Leave30 path; the generated
postponed-side-mission path retains 70. Postponing mission50 after Leave40
permits named town2 visits at 60/70 through Leave60/80. Leave50 unconditionally
calls add-town(3); the nonzero 775 restoration also adds town3.
The full 46-map authored35/36 population targets neither 768 nor775.
Positive composed routes are Medium; an exhaustive live stage/town set
remains Unknown because indexed writers and raw restoration are unclosed.
— R2-SESSION-111, R2-SESSION-112, R2-SESSION-113, R2-SESSION-114

The selected type-1 entry filter takes additional ID i+1 only when both
512+i and 532+i are nonzero. The native creation gateway uses ID and stage
to choose a template. Intervening bank writes and complete entering-party
membership remain Unknown. The selected producers below extend the bounded
construction and map-population paths.
— R2-ENGINE-076

### Selected controlled actor construction

The selected native character producer reuses owner DWORD(+0x38) when it is
nonnull. Otherwise it constructs an actor from flag-selected native template
names, assigns a separate entity key and owner pointer, registers owner actor
and group collections, then stores owner +0x38=actor. Session +0x74==0 selects
actor WORD(+0x14c)=21. The measured EN command uses opcode 0x48; indirect
delivery, template contents and the complete initial roster remain Unknown.
— R2-ENGINE-105

After the character generator, a town-1 save carries scenario slots 776
(mage) and 781 (female) at bank offsets 0xC20 and 0xC34. The Player's
gold 1000 at +0x3c is Medium: the order of the setting call before the
first save was not traced. The template contents are recorded on the
data.bin page; the hero record's SAV bytes remain Unknown.
— R2-SESSION-131

The selected EN location-leave arm passes nonzero scenario slot 773 and stage
slot 768 to an addition producer. Its EN/RU branch for IDs 21..30 skips new
creation when the selected owner's actor list already contains the same
WORD(+0x14c). A missing match constructs and registers a human with that word.
The mission-ID40 departure arm supplies slot773=23; the selected consumer
can construct identity23 or reuse its existing match. Leaving mission 40
through the leave arm is the request; runtime acceptance remains Unknown.
— R2-ENGINE-379, R2-ENGINE-106, R2-ENGINE-744

Selected EN/RU map owner construction can reuse the existing owner for its
first row under a Session +0x74 and count-wrapper condition. A fresh owner
constructor clears +0x38. Map actors are assigned by authored owner DWORD(+8)
and grouped by an actor-row key. These conditional reuse mechanisms do not
establish complete campaign carryover or SAV restoration. — R2-ENGINE-108

## Four original save points

All four measured files satisfy `Bsg&`, version `0x0bad0002`,
`blobEnd=16+blobBytes` and exact declared codec output. Symbols identify the
four frozen inputs within this corpus and imply no filename role or ordering.
— R2-SESSION-075

| Symbol | Physical bytes | Decoded bytes | Published first-Player prefix | Remainder after that prefix | Player-list count |
|---|---:|---:|---:|---:|---:|
| A | 6348 | 4486 | 2707 | 1779 | 1 |
| B | 26886 | 72178 | 2708 | 69470 | 8 |
| C | 6372 | 4486 | 2707 | 1779 | 1 |
| D | 26503 | 72178 | 2708 | 69470 | 8 |

The first reference introduces schema 1 class `Player`, shared class index 1
and object index 2 under shared archive-index framing; those indices are
inferred protocol state. Its admitted prefix and raw2560 block lead to Group count 1
in all four. The selected construction/full-transfer model extends the
conditional Group walk to its first member operation, and the first member
is walked to its payload end. The rest of the Group and the remaining
document are opaque. Subsequent Players, world-present flag and progression
are unparsed; first-member field meanings are Unknown. Player-list counts
and equal saved-address words do not establish active-party roles.
— R2-SESSION-078, R2-SESSION-091, R2-SESSION-099

A/C decoded documents compare byte-for-byte equal. B/D have equal parsed
first Player state but different first head DWORDs and opaque document bytes.
The equal name length/hash and raw2560 hash across all four establish no hero
or actor identity. Opaque differences have no assigned field meaning.
— R2-SESSION-079

## Save and load screens

Both pages enumerate `\game*.sav` in the directory an unread call returns
(read as the current directory, Medium) and list a file only when its first
four bytes are `Bsg&`; the row shows the 256-byte label read at `blobEnd`.
In EN, rows run newest last-write time first; the RU order is Medium, since
its comparator is unread. A file without `Bsg&` is not listed and cannot be
loaded from the page. The load page lists `game9998.sav` and `game9999.sav`;
the save page does not (Medium: the name compare is an unread call).
— R2-SESSION-179, R2-ENGINE-438, R2-ENGINE-439

The save page's first row is `<<< Empty Slot >>>`. For distinct nonnegative slot numbers it uses
the smallest unused number. A duplicate or negative number can cause a collision
(R2-ENGINE-6802). A matching label takes precedence over the selected row.
The first byte-for-byte match wins (R2-ENGINE-5351). In application mode 2 the save driver
appends the typed label after the blob (Medium); in other modes the name
travels in a type-7 record and no label is appended. The save page runs in
any mode. Delete asks for confirmation and removes the file. The main menu
disables Load Game when no `game*.sav` exists in that directory.
— R2-SESSION-179, R2-ENGINE-440, R2-ENGINE-437

In EN F2 and message 0x41a do not open the save page while the failure report
of a mission stands. Load Game and Escape lead to the load page. Cancel
there leads to the main menu, because a defeat stores 255 as the number of the
last event. So a lost mission is offered no save (Medium: one run tried F2, one
click and Escape). If a script event still waited at the defeat, Cancel gives the
lost mission back; a save from there was not read (Medium that a shipped map does
it).
— R2-ENGINE-6200

Over the immediate stores of the displacement in the EN and RU `.text` (22
forms), the mode word is stored 2 at two sites only (the new campaign and a
load path); the other immediate stores are 0, 1 and 3. That the label is
appended only for a save after those two paths is Medium (R2-ENGINE-440 rests
on R2-ENGINE-271 at Medium; the driver was not read). — R2-ENGINE-1652

## Town SAVE writer

With the application mode word 2 the save driver first has the server write the whole
envelope and closes the file: header, encoded document, then blobEnd patched
at offset 4. It then reopens the file and appends the 256-byte label from the
application, the REG store, the pairs, the Scenario record and the nine
cells. An odd document length gets one byte, the low byte of the rounded
length. Callees of the writer (the pre-save list walk, the archive, the
encoder, the REG writer) are unread, so their effects are Medium.
— R2-SESSION-283

| Document field | Written from |
|---|---|
| head u32, u32 | server `+4`, `+0` |
| head CString | server `+0x90` |
| head 11 x u32 | server `+0x174`, `+0x17c`, `+0x180`, `+0x184`, `+0x188`, `+0x18c`, `+0x190`, `+0x194`, `+0x1a0`, `+0x19c`, `+0x198` |
| mission, difficulty | server `+0xd4`, `+0xd8` |
| Players metadata | Player map `+0x20` |
| worldPresent | literal 1 when server `+0x94` is nonzero, else 0 |
| sentinels | literal `0xBADFACE1` twice |
| trailer | 400 bytes of the server's `+0x170` object |

The dead list is written by an unread virtual slot (Medium), and the Player
list writer is unread (Medium). Field meanings of the head members and the
trailer remain Unknown. — R2-SESSION-284

In 25 original saves the REG store starts 256 bytes after `blobEnd`. Its root
is in name order with header flags 0x11; no section is sorted, and
`GameOptions` keeps the order Wimpy, ShowHP, FlyingHP, Formation, Speed,
ShowTimeFlow. A town save holds 22 records, a mission save 28, or 45 in one
file with a `Prj16`. The place of `Objects/Group0..9` was not seen.
— R2-SESSION-900

The REG store of a town SAVE holds `CurrentState/InBattle` (application
`+0x404` bit 0; 0 in the four town files, the writers of the bit are
Unknown), `Character/Name`, six `GameOptions`, `View/X` and `View/Y`,
`SpellBook` `IsOpen`, `Pressed` and an always empty `Shortcuts`,
`Objects/Selection`, `Objects/Group0..9` written when the selection groups
are nonempty (not present in the four files) and `Inventory/IsOpen`.
`Projectiles` and `Fog` are written only when InBattle is set. The values of
the unread getters and the record layout are Medium. — R2-SESSION-285

In the four EN town files every byte of the decoded document and of the
whole physical file has a writer source; the inherited groups (class
programmes, REG, pairs, Scenario, cells) are Medium, a source and not a
meaning. All four store InBattle 0 and 22 REG records; the town branch is
reached from the load entry only through the unread `L2.01829` and the
InBattle getter (Medium). — R2-SESSION-286

Two town files, game0003 and game9998, have equal documents and REG values;
the bytes after the NUL of REG record names differ (Medium that they are
uncleared memory), so they are not stable between saves. Label bytes after
the NUL are zero. — R2-SESSION-287

The LOAD body returns 1 on open failure, a magic other than `0x26677342`,
a version below `0x0BAD0002` and a caught archive exception (R2-ENGINE-6880),
and tests no length or sum itself. The load entry does not test
the result. The town tail seeks past the label by blobEnd. The town branch
does not request `SpellBook/Shortcuts`, `Inventory/IsOpen`, `Projectiles` or
`Fog`; that holds for the body read, not for the image. What the player sees
after a refused file is Medium to Unknown. — R2-ENGINE-723 (partially
retracted: its word "only" and its count of three returns)

The REG getter returns the stored integer, throws on a non-integer record and
returns its default on a missing key. The town branch stores Character/Name
in app +0x460 through an unread string reader (Medium; default `No name`), the four GameOptions flags in client
+0xab0..+0xabc, Speed in app +0x41c, ShowTimeFlow in a global, View X/Y in
client +0x5c/+0x60 and SpellBook/Pressed in [app +0xec] +0x60; nine of these
getters default to the current value, so a missing key leaves the value
unchanged. InBattle and SpellBook/IsOpen are read into locals the branch does
not read again. Then app +0x43c = -1, +0x3e4 = +0x3e8 = 0, and Speed is
clamped to 0..8 and sets the tick length. — R2-ENGINE-1402

A mission LOAD reads `GameOptions/Speed` with the current app +0x41c as the default, so a save without the key keeps the
speed held before the load; in mode 2 that value is then clamped to 0..8 (EN; RU by the masked comparison).
— R2-ENGINE-4602

A mission LOAD with InBattle set ORs each `Fog/Data` run's state into consecutive words of the client fog grid from
cell 0, toggling the state by 0x8000 after each run, with no compare against the grid size in this block; a bound
elsewhere was not searched (Medium). `Fog/FirstState` defaults to 0, so the first run then leaves its cells as they
were. Cells past the last run keep the words they held before the block, the client map build's copy (Medium).
— R2-ENGINE-4601

The pairs go to app +0x598, the Scenario record is read through a function
pointer stored at run time (its target is Medium), and the nine 12-byte cells
go to app +0x4dc, each old buffer freed first. — R2-ENGINE-1403

Nine EN and RU writer and town-LOAD bodies are equal in instruction sequence
after masking every operand of 0x1000 and above, apart from application field
offsets; callees are not compared. — R2-ENGINE-724

In a town LOAD the Player load arm and the base and Unit fields with a
visible reader call are read into their own runtime offsets (`+0xa48`
through the XOR, `+0xa4c` and `+0xa54` sign-extended, `+0x30` also copied to
`+0x32`). The hero's raw blocks, the Unit sub-objects `+0x1c8` and `+0x1e4`
and the base's raw 12 bytes go to serializers that were not read (Medium).
Two stored values are discarded: the base `+0x18` word, which the load arm
sets to 0 after reading it, and Unit `+0x40`, `+0x44` and `+0x5c`, which the
document's zero-worldPresent arm sets to 0 for each Player's list; the arm
restates R2-ENGINE-616 and R2-ENGINE-664, and the four town-like documents
of R2-SESSION-234 hold world byte 0 (Medium that every town SAVE does).
Saved addresses serve as map keys and lookup inputs, and the Player's `+0x38`
is replaced in place. Whether a later step overwrites a field read into
place is Medium: the embedded serializers of the hero's raw blocks, the town
branch past the tail readers and the town entry's callees are unread. The
record order is, as a composition of the serializers' programs, the order of
first references (Medium). — R2-SESSION-314

In RU, the bodies behind the base's raw 12 bytes and the hero's raw blocks
request 0xc, 0x18, 0x16, 0x40, 0xb4 and 0xb8 raw bytes through two unread
helpers and also call routines that were not read; the 0xb8 body also rebuilds
its sub-object through two unread routines, and one more body sets one bit of a
global table. The raw blocks are restored as stored (Medium; RU only), except
that sub-object, which is Unknown.
— R2-SESSION-325

The Player prefix fields `+0xa44..+0xa5c` are stored as 0, `+0xa5c` as 0x5f,
at one site of an unread construction body; a character-file load sets
`+0xa48`, `+0xa4c`, `+0xa54` and the unsaved `+0xa58`; play-time sites
change `+0xa48` and `+0xa54`. The census covers memory operands with a
displacement only (309 rows per root); address formation by `add` or `lea`,
the other Player prefix fields and the groups H, B and T were not censused.
The construction, the sources and the events are Medium. — R2-ENGINE-762

### Stored values of the original town files

Three owner save copies hold 25 files; 11 are town files: their current
Scenario record has kind 2, worldPresent is 0 and mission is 0. Each of the 14
files with a kind 1 current record has worldPresent 1. The 11 stand at five
stages: town1/10 (five files), town2/30 (two), town2/40 (one), town2/50 (two)
and town3/60 (one). That every original town SAVE has worldPresent 0 is
Medium. — R2-SESSION-320

Fields equal in every one of the 11 town files that holds them (High for these
files; Medium as a rule of town files of copies 1 and 2 (EN) and copy 3, whose
root is not established; no RU file; fields are named by offset, no meaning is
assigned). Party Human rows hold for every Human present (the hero in 11 files,
identity 22 in 5, identity 23 in 3):

| Group | Field | Stored value |
|---|---|---|
| Player prefix | `+4`, `+8` | 1, 1 |
| Player prefix | `+0x2c`, `+0x41` | 0 |
| Player prefix | `+0x30` | 2 |
| Player prefix | `+0xa4c`, `+0xa50`, `+0xa54` | 0 |
| Player prefix | `+0xa5c` | 0x5f |
| Party Human | `+0x18` | 2 |
| Party Human | `+0x40`, `+0x44`, `+0x5c` | 0 |
| Party Human | `+0x78` | null reference |
| Party Human | `+0x98`, `+0x9e` | 100, 50 |
| Party Human | `+0xd4..+0xd7` | zero |
| Base, Armor, Weapon, Shield, Item | `+8`, `+0x18` | 0 |
| Base, Effect | `+0xc`, `+0xe`, `+0x14`, `+0x18` | 0 |
| Base, Item | `+0x1c` | 0xFFFFFFFF (one item in 6 files; no other kind holds it; Medium as a rule of Items) |
| Keys | Player `+0x38` | the hero's saved address |
| Keys | Human `+0x14`, Group `+0x44`, nonzero Armor or Weapon `+0x14` | the Player's saved address |
| Keys | Group `+0x40` | 0 |
| Tail | pair count, row | 1, (1, 1) |
| Tail | nine client cells | words 0, length 0 |

Base rows hold per record kind, in the files that hold the kind: Shield 1
record in 1 file, Item 6 records of one item in 6 files, Armor 64 records of 25
items in 7 files, Effect 57 records of 17 roles in 10 files, Weapon 34 records
of 10 items in 11 files. Saved addresses are distinct multiples of 8 in each
file. A copy's town files of one Player name share some saved addresses, across
stages too (copy1 game0002 and game0003 share 7 of 9); no saved address occurs
in two copies. — R2-SESSION-321

Every comparison of town2/30 with a later stage, and of copy1 with copy3, also
differs in copy: town2/30 occurs in copy2 only and town2/40 to town3/60 in copy3
only. The within-copy stage transitions are copy2 town1/10 to town2/30 and copy3
town2/40 to town2/50 to town3/60. Fields that differ between stages and are
equal within the stages tested (town1/10, five files in two copies, and
town2/30, two files; the two town2/50 files are identical, so that stage adds no
independent test): Player `+0x40` (0 at town1/10 and town2/40, 1 at the other
three), `+0xa44` (1 at town1/10, then 2: town1/10 against every later stage),
`+0xa48` (0, 6, 6, 23, 46 by stage), the raw 2,560 bytes (zero at town1/10,
nonzero at 1 to 13 byte positions later), byte 32 of the raw 36 bytes (town1/10
against every later stage), the two DWORDs after the pair rows (0/0, 184/6,
350/6, 781/24, 1487/60), the current index, `Objects/Selection` and the hero's
Group `+0x1c`. The availability entries (kind/id) are equal per list index
within a stage; the lists differ in count. `Objects/Selection` is `[2]` in
copy3 game0024 only (one file; it equals the hero's base `+4` in ten files that
do not discriminate and identity 22's in game0024, Medium, a matching number).
The rows of members 22 and 23 (`+0x8e`, raw blocks), Group(id22) and places 1,
2, 5, 6 differ between the stages that hold them and were tested within a stage
on the identical town2/50 pair only; member 22's `+0x8e` (400 at town2/30, 314
at town2/40 to town3/60) is a copy2 against copy3 difference, not a change
between copy3 stages. The stored `+0xa4c`, `+0xa50`, `+0xa54` and `+0xa5c` equal
the construction stores of R2-ENGINE-762 (Medium; the three zeros are not
specific, `+0xa5c` 0x5f is). No tie of a stage difference to one write event
is established: the writers below are read, the events between two saved points
are not. R2-SESSION-314's LOAD discards the stored Human `+0x40`, `+0x44`,
`+0x5c` and base `+0x18`. A stage difference may be a copy difference (Medium).
— R2-SESSION-322

Gold, the hero's `+0x8e` and raw 184 block, the group count, the availability
count and the keys also differ between town files of one stage (gold is also
about 99.9 million in copy3 against 44, or 1000 in one file, in copies 1 and 2:
a visible copy difference); one of the 12 same-stage pairs
(copy3 town2/50) is equal in the 400 compared fields and the listed raw blocks,
while the physical files differ in 100 of 8,633 bytes. Whether EN and RU town
files differ is Unknown: no file of the population is established as RU.
— R2-SESSION-323

### Play-time writers of the town file fields

EN addresses; the events are named from the conditions of the read bodies
(Medium), and completeness is Medium: stores through computed pointers and
whole-object copies were not searched.

The unit-list routine `L2.04418`, called from the tick method `L2.04407`,
takes each unit in state 0x10 (tested again after a virtual call) whose killer
is live with class 0x21..0x3f. A victim of class 0x21..0x3f adds 1 to the
killer's owner `+0xa4c`; any other adds 1 to `+0xa48`; after either, the
`+0x44` byte of the victim's identity gains 1. A unit method (vtable
`L2.04420`, slot `+0x9c`; no direct call in EN `.text`, and 11 of 13
`call [reg + 0x9c]` sites unread; in RU the same method is slot +0x64 of table `L2.02314`, R2-ENGINE-2461) also adds 1 to `+0xa48`. The unit death adds
1 to `+0xa54` when the dying unit is the owner's hero. A character-file load
copies 0xa00 bytes to `+0x44` and sets `+0xa48`; LOAD restores both; the
constructor stores 0. — R2-ENGINE-772

The join routine stores `+0xa44` as the requested number or, for a new Player,
the smallest of 1..15 that no Player with `+0x2c` 0 holds (16 when none is
free); the map Player builder stores map player entry `+0xc` + 1.
— R2-ENGINE-773

Of 24 byte stores at displacement 0x40 in EN `.text`, the Player `+0x40`
stores are the constructor (0), the result tick per Player (0, 2, the low byte
of `+0xbe14` of the object at `L2.01066`, or 1), the unit death (identity −
19, when Session `+0x74` is zero), a dispatcher handler (0 when the Player has
a hero) and the transition loop (0, when Session `+0x74` is nonzero). 13 rows
on unidentified objects are not excluded. — R2-ENGINE-774

The two DWORDs after the pair rows are `+4` and `+8` of the pair object at
application `+0x598`: `+4` grows by Session `+4` / 16 at `L2.04422`, the one
site found that calls its adder (Medium: no call scan of the adder), `+8` by 1
at `L2.04425`, the one direct call of its adder; three sites clear both.
— R2-ENGINE-775

The writers are consistent with the stored values of the 11 town files and do
not explain them. For a counter (`+0xa48`, the tail DWORDs, the `+0x44` bytes)
any non-negative value lies in the writer's set. `+0xa48` (0, 6, 6, 23, 46)
and both tail DWORDs do not decrease within a copy; the nonzero `+0x44`
positions are below 0xa00, a bound the unit list, the character-file copy and
LOAD all give; the zero `+0xa4c` and `+0xa54` fit no counted event; `+0x40` 1
is a result-tick value. `+0xa44` 1 lies in the join's set (the smallest free
number) and in the builder's (entry `+0xc` = 0); 2 lies in the builder's set
only if a map entry `+0xc` is 1, which was not read, and the order of the two
writers is unread. Tail `+8` differs from `+0xa48` at town2/50 and town3/60,
so they are not equal counts of one event over the same span; resets are not
excluded. No writer of the hero's Group `+0x1c` was found in the RU Group
constructor chain. The number of events between two saved points was not read
(Medium). — R2-SESSION-324

## Related

The character file is a separate format: [ROM2 character file](../rom2-a2c/format.md).

## Automatic-casting value sources

The acquired RU Player preferences constructor sets byte+0x20 to 0xff.
The Player serializer passes pointer+0x34 to a 36-byte transfer, which includes
that byte. Paired EN/RU preference serializers request 36 bytes in both
archive directions. Complete successful preference-block LOAD restores its
saved byte+0x20 over the constructor byte. Short transfer handling, later
application refresh and final ordinary-SAV cold-LOAD precedence remain Unknown.
The separate application constructor's DWORD 0x19 is not the Player constructor
value. — R2-SESSION-152, R2-SESSION-164

A selected RU mission-setup excerpt resends the application's AutoCasting
DWORD. Its complete transition/receiver schedule was not established.
Constructor, saved value, registry/application input and later resend remain
distinct carriers; final new-game, mission, town and cold-LOAD bytes are Unknown.
— R2-SESSION-153

### Shop parameters and current stock

Town-2 shop parameters occupy relative Scenario-prefix bytes
0x10a0..0x10ef and town-3 parameters occupy 0x10f0..0x113f. Each row holds
four 20-byte category cells after the 4096-byte bank. The selected paired
EN/RU transfer and offset arithmetic are High; these are not absolute
SAV-file offsets (`R2-SESSION-156`).

Current stock persistence, rebuilding and cold LOAD remain Unknown. The
selected owner/base serializers do not directly access the shop pointer,
but another serializer does access the same field offset and raw client
payload producers remain unclosed. No SAV byte range has been identified
as current stock (`R2-SESSION-157`).

A load through the load entry (`L2.00826` / `L2.00119`, reached from the
load page) does not keep the stock. In a town the load entry sends shop
refill 0x3f before the town entry, so all four categories are drawn again
from the restored current location's restored record; in a mission the next
town arrival draws. The `.text` references to the static shop owner are
four per root. EN `L2.01660` transfers `+0x6c` for Pointer (R2-ENGINE-2757).
Whether the static shop owner is saved remains Unknown. The shop vtable's slots 2..4 are no-op stubs, read as
serialize slots by analogy to the owner table, so no SAV byte is expected to
hold the lists (`R2-SESSION-187`, High for the load order, Medium for the
absence). Callers of the session load that bypass the load entry were not
scanned.

## Campaign membership and serialized state

The scenario bank carries availability and selection flags, not the actor
objects. Slot773 occupies bytes0xC14..0xC17 of the 4096-byte bank. Hire
selection slots512..531 occupy0x800..0x84F, availability532..551 occupies
0x850..0x89F, and town gates552..571 occupy0x8A0..0x8EF. The selected
scenario SAVE/LOAD pair transfers these bytes; the actors and controlled
pointer use the Player/Group/Unit programs. Cold LOAD preserving the same
roster and literal binding remains Unknown. — R2-SESSION-158

By the code read, a file written at stage 50 before the next mission exit is
expected to hold 773 = 23 at 0xC14 and to keep identity 23 as a companion in
a Player Group (Medium); no file read holds identity 23 or a nonzero 773.
— R2-SESSION-302

The selected EN transition tests actor class WORD+0x0e, retaining the
reset branch for 33..63 and calling the detach/destroy route otherwise.
It does not test identity WORD+0x14c here. Earlier cleanup callees and
combat-death removal remain unclosed; this branch alone cannot identify
all surviving campaign members. — R2-ENGINE-382

In the owner's EN Kaarg town file written, by the owner's account, by the
automatic save of the abort-and-return from mission 30, Player 0's group
list holds two Groups of one Human each: the hero (+0x14c low word 21,
class +0xe 35, +0xc 28) and identity 22 (33, 30). No hire Human is stored
although selection 512 = 1 and availability 532 = 1 stay in the bank; the
mission-30 files of the same run (`game0012`, `game9999`) hold the hire as
a third Group (+0x14c 1, class 15, +0xc 264). Every member's owner key is
the Player's. No town file written after a victory was read.
— R2-SESSION-295

The EN group list equals the RU one after masking; LOAD rebuilds each Group
and appends it to the list (High for the sequence; Medium that it is the
Player's list). — R2-ENGINE-732

A companion is kept in a town file as a Human in a Player Group, with its
identity word in the low word of the packed +0x14c field and its class in
+0xe. In the one town file read, an abort-and-return save, no hire Human is
stored while bank cells 512+i, 532+i and 552+i stay, and the hire is built
at the next mission entry; whether a victory save keeps a hire Human is
Unknown (Medium for the rule). — R2-SESSION-296

## AreaEffect local scalar suffix

Both inspected AreaEffect serializers write four bytes for object fields
+0x4c..+0x4f, then a little-endian countdown word +0x50, after the base prefix
and before the owned effect +0x48. Pulse counter +0x4f and countdown +0x50
are local state needed by a running Blizzard. The RU base locally writes
completion +0x40 and +0x41 as two bytes after the ancestor prefix.
These are object-relative fields, not absolute SAV offsets. Saves reach this
body (row 14, R2-ENGINE-5407), the generator state is not saved (R2-ENGINE-5408),
and the resume of a Blizzard after LOAD is Medium by the code. The nested damage
encoding is Unknown (R2-SESSION-161, amended).

The ancestor prefix, in both roots, writes the position object +0x10, dword
+4, word +0xc (spell row), word +0xe (2*row+9), dword +8 (area mode 0, 1 or
2), word +0x18 (zeroed at LOAD), dword +0x1c, the object's own save key and
the owner key +0x14. The programme is the same for every mode. The three
bodies read do not write the area's caster +0x3c, the words +0x42, +0x44
(zeroed at construction) and +0x46, or the map cell registrations of a mode-1
area. The owned effect's +0x44 holds a copy of the caster; the payload serializer
does not write it. The map saves the cell records in a separate transfer
(Medium for the dword width of the writer). — R2-SESSION-330

## Nine-save LOAD contract

The selected EN Ok message 0x419 reaches the load entry after clearing the old
session. It creates a mode-2 server, decodes the document, then reopens the
physical tail. Document order is head, Players with all Groups and nested
actors, dead actors, worldPresent, optional world half, two sentinel DWORDs
and raw400 trailer. Zero worldPresent skips the world half. Nonzero reads
Buildings, SpellEffects, constructs the map from the saved scenario name,
then reads terrain, session, Sacks and the extra Token list. Session reading
is conditional on its global pointer being null. — R2-ENGINE-601

The client reads inline REG at blobEnd+256 and requests
CurrentState/InBattle. Nonzero selects mission setup; zero selects the town
continuation and posts 0x42e, whose measured entry reaches the town-display
routine L2.00266; view dispatch is Unknown. Both selected tail paths
read REG, pairs, Scenario and nine buffers in order. The label is skipped as
state. Incoming catalog raw16 is consumed without being copied into catalog
objects. Transport failure, later overrides and first-frame delivery remain
Unknown. The listing also contains a 0x421 arm and a zero-worldPresent
field-reset loop whose effects are unexamined. — R2-ENGINE-601,
R2-SESSION-033

The five mission-like files store CurrentState/InBattle 1 and take the
mission branch; the four town-like values are unread. — R2-SESSION-244,
R2-ENGINE-601

### Complete measured documents

All nine frozen EN revisions have exact structural document and physical
partitions under the selected programmes and complete successful transfers.
This framing result proves no native LOAD acceptance. — R2-SESSION-233

| Save | Decoded bytes | Players | worldPresent | Mission | Incoming current kind/ID |
|---|---:|---:|---:|---:|---|
| game0000 | 4486 | 1 | 0 | 0 | 2/1 |
| game0001 | 72178 | 8 | 1 | 10 | 1/10 |
| game0002 | 4418 | 1 | 0 | 0 | 2/1 |
| game0003 | 4408 | 1 | 0 | 0 | 2/1 |
| game0004 | 72188 | 8 | 1 | 10 | 1/10 |
| game0005 | 72482 | 8 | 1 | 10 | 1/10 |
| game0006 | 72936 | 8 | 1 | 10 | 1/10 |
| game9998 | 4408 | 1 | 0 | 0 | 2/1 |
| game9999 | 72092 | 8 | 1 | 10 | 1/10 |

The four world-absent documents have one Player and an empty dead list. The
five world-present documents each have 15 Building objects and one Pointer.
Only game0006 has one dead Unit and two world-effect records, SpellTransport
and PointEffect, with a nested Effect_DirectDamage. Sack and extra counts
are zero throughout the five mission documents. — R2-SESSION-234,
R2-SESSION-235

Building payload is base38, raw22 and scalar widths 1,2,2,2,1,1,1,4,4:
78 bytes. Pointer adds a DWORD: 82. Selected Sack is base38, a DWORD and
the bag programme; these files exercise no Sack body. — R2-ENGINE-603

Game0000, game0004 and game9999 each have one codec word-suffix byte after
the document. It equals the low byte of the even decoded length. The
selected RU writer rounds an odd archive length up and appends one byte from
that rounded-length variable before compression. The EN writer was not read,
so the cause in the EN saves is an inference from the byte match. The
document reader reads no record there. — R2-SESSION-233

### Measured Human and book state

All 14 Humans are walked separately. Each Player-1 record has one Group Human
whose self key equals Player +0x38 and whose owner key equals Player's self
key. Five other Humans belong to Player 8. These numeric matches do not
establish final active-client membership. — R2-SESSION-236

Name is Unit +0x80's CString. Attributes are +0x84..+0x8a, current/max HP
+0x94/+0x96 and mana +0x9a/+0x9c. Skills are +0xa8+2i, bases +0x116+2i,
main skill and five experience DWORDs are the Humanoid raw24 at +0x23c,
and the sum is +0x130. Parameter-title joins retain their existing Medium
grade. Worn items and ordered bag entries are separate. — R2-SESSION-236,
R2-ENGINE-319

In the 16 original-made saves of 2026-10-30, all 150 non-hero Humans store an
empty +0x80 name, including 6 saved headman records (+0x14c 2112; 3 map placements, maps 20
and 30) and 2 saved records of a word-1 hire (+0x14c 1, probably one hire);
no other hire ID is saved. Each of the 16 heroes (+0x14c 21) stores 5 or 9
bytes. — R2-SESSION-352

Human LOAD stores base words +0xc (Humans row index) and +0xe (type), Unit
bytes +0x49..+0x4c (face +0x4b, gender in bit 7 for a non-hero) and the low
word of the u32 that also carries +0x204 and +0x1a0 (+0x14c). The u8
transfers of +0x49..+0x4c and the packed +0x14c rest on unread archive
helpers (`L2.03712` and `L2.03713` for the bytes), so their widths are
Medium. The client takes its type from +0xe and its face from +0x4b; that the
client look after LOAD is rebuilt from them and the stored item references is
an inference (Medium). — R2-ENGINE-682

A Human's definition is the unsigned u16 pair +0xc, +0xe at Human payload
bytes 16 and 18 (base bytes 16 and 18). SAVE writes the stored words as they
are; the template load sets them at creation (Medium that nothing else changes
them). It sets +0xc to the first Humans row whose name it finds equal to the
template name (byte for byte, R2-ENGINE-7565) and +0xe from that row, or to 0x21 or
more for a hero (the exact hero value is Medium). — R2-ENGINE-739 (R2-ENGINE-739 is partially retracted: the name is cut at its last dot.)

| +0xe | LOAD sets row pointer +0x3c to | Note |
|---|---|---|
| below 0x21 | Humans element +0xc | +0xe is not checked against the row |
| 0x21 or more | Humans element 5 (`Man_Sword2Handed` if the collection is the `data.bin` Humans table, Medium) | +0xc is not used to select the row |

The Human LOAD bodies read make no bound check, serverID lookup or name
search; +0x14c is not used for the row. — R2-ENGINE-740

The Humans table stores 290 elements in both roots; elements 1..289 are
loaded rows and element 0 is never loaded. In the Human LOAD bodies read a
+0xc of 0 or above 289 is not rejected; what it yields is Unknown.
— R2-ENGINE-741

In the 22 owner saves all 216 Humans store +0xc in 1..289 (highest 274) and a
+0x14c word equal to that row's serverID word; 29 store a hero type (33 or
35) and so load element 5. — R2-SESSION-298

A record for which slot +0x30 is false loads template row pointer +0x3c as
Units element +0xc, with no bound check (that slot +0x30 separates Humans is
Medium; its body is unread). Units element 0 is built with an array base of 0
and is not loaded by the Units load loop, so a saved +0xc of 0 gives a row
whose array base stays 0 unless another route writes it (Medium).
— R2-ENGINE-1013

One save written by another program stores Unit +0xc 0 in 22 of its 260 Unit
records. In the 16 original-made saves of 2026-10-30 (7 of them hold no Unit
record; the 330 Units lie in 9 files of missions 10, 20 and 30), 0 of 330 Units and 0 of
166 Humans store it, and each stored row has values. — R2-SESSION-374

The base raw12 block stores tile X/Y in bytes 0/1 and fractions in bytes 4/5.
Player-1 positions are 0/0 in the four town-like files, 11/41 in
game0001/0004/0005/9999 and 21/41 in game0006; fractions are 128/128.
Selected RU base LOAD copies this block and registers saved keys. Its
measured map helpers compare complete DWORD keys and return the stored
object, separately from archive indices. Later placement remains Unknown.
— R2-SESSION-236, R2-ENGINE-604

A present book at Unit gate +0x140 has DWORD +0x18, DWORD size n and references
for slots 1..n-1; slot 0 is omitted. Each new Spell payload is nine bytes:
u8 ID, u8 range, u8 defensive, u16 cost and u32 self key. LOAD rebuilds the
row pointer from ID. Damage/duration are outside this payload. Book DWORD +0x18 is a note of the last index asked for; later cache precedence remains Unknown. — R2-ENGINE-602

| Player-1 saves | Book | Size | Nonnull book IDs |
|---|---|---:|---|
| game0000, game0001 | absent | 0 | none |
| game0002, game0003, game0004, game9998, game9999 | present | 28 | 24,27 |
| game0005, game0006 | present | 30 | 1..29 |

The full books occupy 327 bytes after the gate; sparse Player-1 books occupy
80. IDs 1..29 equal the published spell domain. Weapon-attached spells and
Player-8 books are separate. Native book delivery and castability remain
Unknown. — R2-SESSION-237, R2-ENGINE-019

Book index i holds the Spell whose ID is i: in the 25 owner files of the three 2026-10-30/31
copies, all 176 nonnull elements of the 38 present book records (11 positions repeated across
consecutive saves) have ID equal to index (854 null). The server book getter stores the last
fetched nonnull index in book DWORD +0x18. In 34 of the 38 books +0x18 is 0 or one of the book's
own IDs, which fits that store (Medium); in 4 books it holds other values and its meaning there is
Unknown. The slot masks (client +0x148, +0x150, object +0x18, +0x1c) are not book fields and the
SAVE body serializes no mask (Medium). On a unit update whose flags hold 0x100000 the server passes
the book's row mask to a writer that was not read, and the client converts a stored mask to slot
bits. REG `SpellBook/Pressed` holds panel +0x60: the engine writes a slot index 0..23 or -1 there,
not a spell ID (High for the writes); LOAD restores the saved value through an unread getter with
no range test (Medium), and no owner save's `Pressed` value was read. — R2-SESSION-318,
R2-ENGINE-766, R2-ENGINE-768

In a mission F4..F12 (0x73..0x7b) with none of Ctrl or Shift, with Ctrl, and with Shift reach the
view key routine's arm `L2.04354` through its first key table (F10 through the Alt routine
`L2.01073`); the Alt forms of F4..F9, F11 and F12 are not forwarded by the bodies read.
— R2-ENGINE-1178, R2-ENGINE-1181

### Mission-like continuation

Mission setup with argument 1 skips the map caller and the autosave, sends
packet type 4, runs one server tick when app +0x5d4 is set and pumps client
messages until a type 0x64 message returns after a type 6 message built the
client map; then it restores REG state, sends 0x408 through slot +0x48 of
app +0xd4 and stores the tick period and time stamps at app
+0x418/+0x414/+0x424. The messages before the 0x64, whether the clock runs
and what receives 0x408 are Unknown. — R2-ENGINE-613

Cross-reference (R2-ENGINE-2141): the only formatted text-file names in the client and server images are `main\text\mission%d.txt` and `main\text\Docs\%d.txt`; no text file named after a map is found (Medium).

The world half names the map asset by session +0x90, prefixed `Scenario\`
when session +0xd4 is nonzero. The asset gives terrain size and tiles
through the terrain constructor, is passed to the script compiler and is
freed; the document reader feeds the Units, Buildings, SpellEffects and
Sacks readers. What the terrain-layer reader, the second world object and
the script compiler take from the asset is Unknown. The client constructor
builds two families of objects from the asset named in message 6: static
objects from list +0x390, keyed entry +0x10 + 0x6000, and unit objects
from list +0x3a4: a 0x254 or 0x208 byte object (what it is, Medium) and then
a 0x1e4 byte object keyed word entry +0x3c + 0x6000. The 0x1e4 object is the client object of
the map-built unit with that +4. The constructor beyond these loops is
unread. — R2-ENGINE-616, R2-ENGINE-615, R2-ENGINE-951

Cross-reference (R2-ENGINE-2156): in the second game, the loader's type-4 branches (EN, RU) send the Shop, Inn and Pointer kinds to their own object types and every other kind to the plain Building path, and kind 0x21 reads the size extension; the EN client map build gives kinds 0x21 and 0x25 nine-piece objects and every other kind a static object, and the EN state-15 arms branch on 29 placed kinds (Medium that no other kind reader exists).

Cross-reference (R2-ENGINE-2135): the client map object built from the ALM holds the type-3 copy at +0x14; the map draw reads it as an object number (R2-ENGINE-5587, amending R2-ENGINE-2135).
SAVE writes the queued victim inside the raw 0xb8-byte order record (+0xc) and the active victim, unit +0x5c, separately. EN post-load checks both slots for any holder stage when the unit hook runs and mover fixup returns. A miss clears the active slot and preserves the queued number (High). Whole-save coverage is Medium. Replacement before the order-3 read remains Unknown (R2-ENGINE-5580).

Cross-reference (R2-ENGINE-2136, R2-ENGINE-2137, R2-ENGINE-2138): a type-4 element of kind 0x21 gives the low bytes of its two extra dwords to the Building init as its size in RU `a2server.exe` and in EN; in EN every cell of that rectangle is registered and a new cell entry loses the plane bit values 1 and 4 (bit positions 0 and 2; Medium for passability), and the client keeps both values for its kind-0x21 object.

Cross-reference (R2-ENGINE-2151): a refreshed building cell whose bit is clear takes its terrain byte from terrain `+0x5414b`, the CostCracked value (EN and RU `allods2.exe`); that read, the classifier's and the terrain build's are the only reads of the terrain tables `+0x540a6..+0x54150` a displacement census finds in EN and RU `allods2.exe` and RU `a2server.exe` (Medium that no other reader exists; the server's `+0x5414b` read lies in a routine not read).

Cross-reference (R2-ENGINE-2153): a type-6 record changes its unit's definition values only through 0x24 and 0x26, which, when not -1, replace health `+0x94` and healthMax `+0x96` after the row load and, in the Units arm when `+0xd8` is not 2 and `+0x74` is 0, after the difficulty factor (0.5 or 1.5 in EN and RU); the person arm drops an equal pair; the stores run only for an actor whose word `+0x0e` is nonzero (Medium for the composition; 0x0a and 0x20 have no reader in the census, Medium).

LOAD rebuilds rather than reads: Building +0x3c from byte +0x40, base
+0x18 cleared, each base self key entered in session +0xdc, the base link
key and (RU Human) the DWORD keys at +0x40, +0x44, +0x5c, +0x64 and +0x68
replaced by objects or 0 through the unit-registry walk of slot +0x24.
Consumers of the loaded Building and Pointer fields after LOAD are not
searched. — R2-ENGINE-617, R2-ENGINE-618

| Building offset | Width | Note |
|---|---:|---|
| base (position +0x10, +4, +0xc, +0xe, +8, +0x18, +0x1c, self key, owner +0x14) | 38 | +0x18 cleared on LOAD |
| +0x4a | 22 | raw |
| +0x40 | 1 | selects +0x3c on LOAD |
| +0x42, +0x44, +0x46 | 2 each | |
| +0x48, +0x60, +0x61 | 1 each | |
| +0x64, +0x68 | 4 each | |

— R2-ENGINE-618

In ROM2 EN (RU bodies unread), base +4 is the structure key. The map build
stores +8 = type-4 ID and +4 = +8 + 0x6000; the client's static object holds
the same sum from the map. LOAD reads +4 from the save with no value test;
no recompute was found (Medium: the object builder is unread). Of the fields
named above, LOAD rebuilds Building +0x3c, base +0x18 and the link keys and
enters the self key in the session; it keeps +4 as stored. Message 0x24
finds the clicked structure by +4. — R2-ENGINE-857, R2-ENGINE-617,
R2-ENGINE-618

Base +4 is also the unit key, in both roots. The map build stores +8 = ALM
unit word +0x3c and +4 = +8 + 0x6000. A unit created later takes the lowest
clear ID of a 0x6000-bit map whose ID 0 is reserved, so 1..0x5fff. LOAD keeps
the saved +4 (Medium). LOAD marks a nonzero loaded +4 below 0x6000 in that
map through the base serializer (R2-ENGINE-857; Medium that every loaded unit
reaches it). — R2-ENGINE-950, R2-ENGINE-953, R2-ENGINE-857

After LOAD the join (Medium that it serves LOAD) sends message 6 and then
every registry unit. Message 6
gives each ALM unit entry a client object under key +0x3c + 0x6000 with
object bit +0x1b8 0x80 set, also for an entry the server skipped. A unit
message carries +4 at word +0x12 and the client looks it up. For keys of
0x6000 or more the send-all mask holds no create bit, so the unit binds to its
map object: field 1 sets object +0x104 from unit +0x94 (the shown health,
Medium) and field 0x10 clears bit 0x80. Such a key with no map object gets no
client object from send-all (whether it is drawn is Unknown). A key below
0x6000 creates its object. — R2-ENGINE-951, R2-ENGINE-953

The inn's addition producer gives an actor for a low word outside 21..30 a
new key, sends it with mask -1 (field 0x80, so the client object gets
+0x1dc = WORD+0x14c, Medium), then releases the key and deletes the actor
before it returns. No read body sends the delete message 0x6a for it; the
client object goes when the Inn is left; while it is present, a later unit with
the released key updates it instead of creating one. Party members carry their speaker number in the same
WORD+0x14c (Medium). — R2-ENGINE-1229, R2-ENGINE-1230, R2-ENGINE-1232

Sight messages carry +4 at word +0xa: 0x74 sets and 0x69 clears object bit
0x80 (read as hidden, Medium). With Session +0x74 nonzero a player whose
WORD +0x30 bit is clear in unit +0x1a4 (read as cannot see, Medium) receives
0x74 and the unit's other fields wait in unit +0x114. Message 0x6a removes the object by +4. A campaign keeps Session +0x74
zero (Medium), so sight does not gate these messages there. The body that
detects a sight change is Unknown. The delete sender has two direct callers
per root; register and table calls are not covered. — R2-ENGINE-952,
R2-ENGINE-953

In the 16 original-made saves every unit outside players.0 and in the dead
list stores +4 = +8 + 0x6000; the 21 units of players.0, the hero's player,
store 1, 2 or 3, the hero 1. No unit of the hero's player carries a map key.
— R2-SESSION-360

The five original mission-10 files store +4 = +8 + 0x6000 in all 16
structures (Pointer 24618). game1000 and game1236 store 2..17, and the
original's resaves game0049 and game0048 write 2..17 back. With such a file
loaded, a sign click's lookup returns 0 and no order, action or text box
follows; that composed path is Medium. — R2-SESSION-344, R2-ENGINE-858

Cross-reference (R2-ENGINE-2139): a refused map load passes its "Map error :" text to the logger `L2.01042`, which by R2-ENGINE-858 shows it only in mode 3 (Medium for the display gate; EN).

REG restore destinations: GameOptions to client +0xab0..+0xabc, app
+0x41c and global ShowTimeFlow; View X/Y to client +0x5c/+0x60; SpellBook
IsOpen and Pressed; Objects Selection and Group0..9 by object ID;
Inventory IsOpen; Projectiles FreeIndex and Prj%d objects; Fog runs into
bit 0x8000 of the client map words, read only when InBattle is nonzero.
Speed 0..8 selects a divisor 8..32 and app +0x418 = 1000/divisor.
— R2-ENGINE-614, R2-ENGINE-620

In the five files View is 8/29, Selection is [1], the Player-1 Human's
base +4 and that of no other object in the Players and Buildings field
table, and the book is open only in game0005 and game0006; game0006 alone
restores a projectile. The restore asks for object 1 to be selected if the
client object list holds it; that list is keyed by unit +4, which LOAD keeps
from the save (Medium). Pause state and the camera meaning of View
are Unknown. — R2-SESSION-244, R2-SESSION-245, R2-ENGINE-621,
R2-ENGINE-951

Spell 29 (Slow) has data, an apply arm and cast ID 66, and the EN table
L2.02137 has no row for it: the table omits rows 9, 14, 15, 28 and 29, and
the client reads 24 bits of the slot mask. Row 29 is equal in the client
`world.res` (identical in both roots) and the RU server `world_srv.res`; the
EN install has no server data file. The game0005 and game0006 books hold
it. — R2-ENGINE-619, R2-SESSION-237

### Semantic limits

All nine physical tails end exactly after inline REG, one pair, Scenario and
nine zero-length buffers. Current indices are zero; only game9998 has two
availability records. Incoming keys support the four town-like and five
mission-like classifications. Current-pointer delivery remains Unknown.
— R2-SESSION-238

Complete framing leaves most head/raw-Player fields, embedded Group state,
position bytes outside the coordinates, portions of Unit raw blocks, terrain
raw60, session raw10374, trailer400 and most REG/bank/grid/raw16 meanings
unassigned. Nonempty Sack/extra restoration and live effect continuation are
unobserved. Cold LOAD with saved-key, field, effect/target-tick and first-frame
witnesses would settle delivered state. — R2-SESSION-233, R2-SESSION-235,
R2-SESSION-236, R2-SESSION-238, R2-ENGINE-601, R2-ENGINE-603,
R2-ENGINE-604

The sources and LOAD handling of terrain raw60 and session raw10374 are
assigned under Terrain and session. Still open there: plane zero of an
entry cell after LOAD, +0x03 users through a record pointer, effect and
event bytes (zero in all nine mission saves), readers of session bytes
5048..5447 and 10356..10357, and computed-index register writes.
— R2-ENGINE-759, R2-SESSION-311, R2-ENGINE-760, R2-SESSION-313

## Restored effects and command continuation

Selected EN LOAD readers restore SpellEffect bytes +0x40/+0x41;
SpellTransport adds nested +0x48/+0x4c and countdown word +0x50;
PointEffect adds nested Effect +0x4c and saved target DWORD +0x48;
AreaEffect adds bytes +0x4c..+0x4f, word +0x50 and nested Effect +0x48.
These are object-relative offsets. The list is rebuilt, then postload
walks its members and nested records. Some saved-key misses become zero;
position-link misses preserve their number. The bounded reader census
does not close computed callers or bulk copies. — R2-ENGINE-659

The selected EN world tick decrements the restored transport countdown,
queues a nested effect at expiry and marks the transport complete. Point
application dispatches its payload to an eligible target and completes.
Same-tick versus next-tick execution, live target delivery and exact HP
change remain Unknown. game0006 has one top-level transport, countdown 1,
with a nested point and DirectDamage; it is the two world-effect records
already counted, not two top-level members.
— R2-ENGINE-660, R2-SESSION-260, R2-SESSION-235

The Unit +0x1c4 command object stores raw184 then a word list. LOAD replaces
the saved list pointer with a newly allocated list. Unit +0x50/+0x54/+0x58
are separate raw DWORDs. EN postload remaps seven nonzero command keys at
+0x0c,+0x10,+0x18,+0x20,+0x28,+0x30,+0x68 only on lookup hits; misses
retain their number. This narrows the earlier unread-subobject Unknown.
— R2-ENGINE-662, R2-ENGINE-617

The read command consumer uses bytes +8/+9 and optional word +0xb0.
Zero selectors and zero +0xb0 enter no selector arm; movement state and
earlier gates can still act. All five measured EN heroes have Unit +0x50=12;
game0001/0005/9999 have zero selectors, game0004 has 8/2 and game0006 has
6/1. The saved DWORD alone does not prove an active order or idle state.
— R2-ENGINE-663, R2-SESSION-259

A unit under Stone Curse holds an Effect in its +0x20 references: base u16
+0xc and u16 +0xe, u8 tag +0x3c, u8 flags +0x3d, u32 +0x40 holding the u16
values +0x40 and +0x42, and a trailing u16 +0xc. Its u32 +0x144 and the raw
184 command block, whose +9 is 4 once the hold is installed, are stored with
it. The field list is High. The values are predicted from code, not read in
a save (Medium): +0xc 18, +0xe 44, tag 0, the timed flag, bit 18 (0x40000)
of +0x144, and the remaining duration in the high word +0x42 of the u32.
LOAD restores these bytes. That the countdown resumes from the stored
duration and that the client mark returns is Medium; no save holding the
effect was read. — R2-SESSION-328

The bounded read gate set includes worldPresent, archive class/index checks,
saved-key lookup outcomes, completion/countdown, projectile remaining
segments, Unit HP/condition and manager/group flags. It is not a complete
LOAD failure census. Fifteen selected EN/RU programmes have equal instruction
shape after masking operands >=0x400000; callees, complete scheduling and
RU projectile continuation are outside that comparison. Save values are EN-only.
— R2-ENGINE-664, R2-ENGINE-665

The separate REG projectile has its own continuation contract: a stored
object with zero segments requests removal on its first read update path,
conditional on unchanged entry state. Actual first-frame behavior remains
Unknown. — R2-ENGINE-661

The shared base LOAD reads +4, +8, +0xc, +0xe, +0x18 (then set to 0), +0x1c,
the self key and the +0x14 owner key, in both roots. DirectDamage (EN) adds
the unit Effect fields +0x3c, +0x3d, +0x40, +0xc and 0x18 raw bytes at +0x48.
No read serializer stores the SpellEffect caster +0x3c or the DirectDamage
caster +0x44; their values after the factory's constructor are Medium. The
+0x14 owner key is restored by lookup; what it names is Unknown.
— R2-ENGINE-1398

A loaded point or area effect reaches its target with no stored caster link
(Medium); the HP amount without a caster is Unknown. The
attacker memory (target +0x40, +0x48), the L2.04120 hostility call and the
caster's credit slot need the caster fields and are skipped when they are 0
(Medium). The damage amount comes from target slot +0x54 of the stored
descriptor and the caster; whether a zero caster changes it is Unknown.
— R2-ENGINE-1399

A timed AreaEffect (+8 bit 1) decrements +0x50 each tick, pulses when +0x50
mod 16 is 0 over the square of radius +0x4d, and at +0x50 <= 0 clears its cells,
resets +0x4c and completes; +0x4c 0 takes the start arm. A loaded area with
+0x4c nonzero continues from the stored +0x50 (High, EN tick read). With +0x4c
0 the start arm runs first; whether it rewrites +0x50 is Unknown (Medium for
the arm, helpers unread). — R2-ENGINE-1400

The caster is not tied to the effect: Unit LOAD restores its substate +0x58,
count byte +0x6c and +0x134..+0x136, so a caster saved in wind-up or recovery
resumes its own count and begins its next order no earlier than
R2-ENGINE-1262's s + c + r (Medium; RU body read, EN by masked equality,
Medium; that the count runs to its end is Medium, postload callees unread).
— R2-ENGINE-1401

### Unit Effect marks

A unit Effect's base +0xe holds the mark identifier 2*(+0xc)+8 that the
0x88 message carries; u16 +0x42 is the remaining duration. Apply gives the
Effect a timed flag in byte +0x3d (1 duration, 2 continuous) for spell rows
4, 6, 8, 12..15, 18..21 and 27..29, so, of the arms read, only these
Effects carry a mark to attach; the Heal and Drain Life arms build no
Effect, and their marks 56 and 60 are set on the client by the cast object.
The server expiry decrements +0x42 unless it is above 9600 and sends
0x89 at 0; for a continuous Effect it also calls slot +0x40 at every eighth
step. Poison Cloud
holds 128 in the RU arm (R2-ENGINE-1575, Medium); whether the single-target delivery object attaches its Effect
is Unknown. A Light or Darkness Effect holds duration 16 at cast (R2-ENGINE-1236; in EN the Effect ends before the next pulse, R2-ENGINE-1534, Medium; renewal holds only for several cells of one unit within one pulse). In the
EN saves game0004..0006 the hero holds Shield (+0xc 27, +0xe 62, durations
563, 302 and 50) and, in game0005, Haste (21, 50, duration 196); a player-7
unit holds Shield. Its u16 +0x40 is 5 for the hero's Shield, 14 for player 7's
and 2 for Haste; its meaning was not read. Each holder's unit base +0x18 is 2
and Player 0 +0x30 is 2. The client marks and overlay list are not stored. After
LOAD a held mark returns, of the writers read, only through a new 0x88 (the
effect update arms also write marks, but only for a live effect object, and
none is restored; of the 38 EN sites that add the mark list's offset, the
others, with four in functions of an unread class, build, free, look up or
read the list, and the opcode 0x6c arm passes it to an unread routine);
with the saved +0x18 and +0x30 the notify resend test fails for player 0 unless LOAD clears it; LOAD clears it, so the overlay reappears at a new phase (R2-ENGINE-5347). — R2-SESSION-273, R2-SESSION-274, R2-ENGINE-695,
R2-ENGINE-697, R2-ENGINE-700, R2-ENGINE-701

A Light or Darkness Effect lowers unit word +0xa4 (R2-ENGINE-1236, R2-ENGINE-1238). The Unit
serializer writes that word, so a save taken under the spell stores the lowered sight; whether
LOAD restores the Effect so that its end restores the word is Unknown (R2-ENGINE-1241).

## Mission LOAD view and idle gates

The EN REG restore writes View/X and View/Y to client +0x5c/+0x60.
Selected constructor, resize, panel-layout and draw writers store to
the same fields and can change the origin whenever they run; their order
against the REG stores is unread. The bounded writer population does not
close the last writer at first presentation or identify a followed unit.
— R2-ENGINE-667

The app +0xd4 root slot +0x48 is L2.03545 in EN. Its forwarding path
conditionally reaches four direct children, and a store runs only when
the child's own base call (L2.00913) returns zero for message 0x408 and
the forwarder delivers the message to that child. Their mapped 0x408
branches store +0x6c=-100, +0x60=1 and +0x5c=1 in three distinct child
objects; the fourth takes its local default. Full child delivery and the later
visible effects remain Medium/Unknown. — R2-ENGINE-668, R2-ENGINE-613

Acquired EN unit slots select through L2.03528/L2.03529, storing +0x80
and +0x114. The entry opens or closes the book and inventory from REG
SpellBook and Inventory IsOpen through controls that are separate from
the Selection restore. Client key-1 identity/membership and actual first-frame panels remain
Medium/Unknown. — R2-ENGINE-670, R2-ENGINE-614, R2-ENGINE-621

EN schedulers read app +0x418 in a millisecond deadline compared with
timeGetTime. Campaign idle dispatch bypasses its local mission tick
helpers on UI mask 0x4008; otherwise +0x434 selects an immediate or
timed helper. Actual clock advance before the first input remains
Unknown. The modal-bit simulation Unknown is narrowed at that caller:
in app mode 2 the dispatcher skips the local tick helpers when
+0x404 & 0x4008 is set; whether the modal box stops the simulation in a
loaded mission stays Unknown.
— R2-ENGINE-669, R2-ENGINE-671, R2-ENGINE-620, R2-ENGINE-609

The acquired EN/RU mission entries have 1002 instructions each and
24 app-field differences after address masking. Room-bind bodies have
55 each and one UI offset pair, +0x404/+0x41c. After those substitutions
their instruction shapes agree. No other newly read body or referenced
data is covered by that equality. — R2-ENGINE-672

## Template keys and the original client health divisor

A saved HPmax word alone does not establish the original client maximum
after LOAD. The EN Unit serializer writes current word +0x14c OR
(DWORD +0x204 shifted 16) OR (DWORD +0x1a0 shifted 24) as one u32.
LOAD restores the low word and Boolean byte bands; this local path does
not derive the template key from saved +0xc. The Unit template initializer
takes +0x14c from Units parameter 55. Complete archive transfer remains a
condition of the composed restoration. — R2-ENGINE-816

The client may reconstruct its maximum through an incoming template key.
The EN sender can omit an explicit maximum when it equals template
parameter 4, while sending +0x14c separately. For the supplied row-92
record, the Medium omitted-maximum explanation requires owner to differ
from recipient, no scaling at the loaded difficulty, and class neither 26
nor 27. When flag 0x20 is clear and 0x80 is set, client reconstruction looks
up that key and copies temporary Unit +0x96 to client +0x108; a separately
received maximum can overwrite it. Key 0 occurs in none of the 180
nonempty installed EN Units rows (61 other serialized rows are empty).
The table at L2.00811 being that Data.bin Units array is inherited, not
read here. The live default-row and packet delivery composition is Medium.
— R2-ENGINE-815, R2-ENGINE-817

For a Human unit the same sender masks the update to a recipient that does
not own the unit with `0xc0c000fb` (R2-ENGINE-1240 and R2-ENGINE-2652, High,
EN and RU), which clears among others the bits 0x4 and 0x100..0x1000 (fields
+0x240..+0x250; field per bit Medium, EN); a hero (type word 0x21..0x3f) is
not masked when `[L2.01066]` is zero or its owner's relation byte toward the
recipient has 0x10, and the sender tail past `L2.18635` is Unknown.
— R2-ENGINE-1240, R2-ENGINE-2652, R2-ENGINE-4445

One supplied mission-10 document has thirty zero packed actor states.
Five original-made mission-10 documents have 150 actor records, each
with a nonzero low-word key; every saved HPmax in both populations is
nonzero. Twenty-eight supplied records are Units: twelve have positive
HP and sixteen are in the dead list. This is a bounded key census, not
a claim that all twenty-eight reach the same draw. — R2-SESSION-335

The corresponding EN dump shows a signed division by zero at IDIV
L2.04928 with client divisor +0x108 equal to zero (High). The stack words
and installed code place it inside LOAD entry L2.00826 after server reader
L2.00289 returned (Medium: the module list holds no MD5). The inferred
current HP 1229 matches one of the thirty Human/Unit records of the
supplied save: Player 4/Group 0/member 0, Unit archive object 26, ID 32,
row 92. Its packed state at decoded 18166 is 0; the matching original
records have low key 623. The fault object's identity is an inference from
the number 1229, Medium. It assumes saved +0x94 was copied through
R2.0075 into client +0x104 and still held that value at the first draw;
regeneration or a later writer is not excluded. The causal reconstruction
remains Medium because its heap bytes and actual packet flags are absent.
— R2-ENGINE-814, R2-SESSION-336

## Saved attack order without a target

A saved unit order +0x50 = 3 with command +0xc = 0 stops the EN original.
LOAD keeps both values (EN transfer R2-ENGINE-662, Medium): +0x50
is a raw dword, the command block is raw, and the command postload looks up
only nonzero dwords +0xc, +0x10, +0x18, +0x20, +0x28, +0x30 and +0x68. The
read order-3 writers never store order 3 with target 0: the setter itself
stores nothing for a self target (L2.03312 unread), and its one direct
caller reads the target before it. Writer completeness is Medium: disp32,
register, byte and copy stores, indirect calls, stored setter addresses and
writers of +0xc alone were not searched. — R2-ENGINE-937

When the unit's group is dispatched (session +0xbbe8 = 0 needs group
[+0x3c]+0x45 nonzero; mode 0 runs the member loop; either arm of L2.02403
reaches the dispatch), the order-3 arm passes command +0xc to attack
planner L2.03461, which reads target byte +0x4c at L2.05580 before any null
test. A target of 0 reads address 0x4c and the client stops with exception
0xc0000005. The stop is in the session turn after LOAD, not in LOAD
(Medium: the module row holds no MD5; the routines holding L2.05596 and
L2.05598 were not read from their starts). — R2-ENGINE-936

The order-3 arm passes the saved target to the planner with no null test in EN and RU (R2-ENGINE-1004).

The dragonout `game0057.sav` (mission 30) holds exactly one such record
among 107 Unit and Human records: the Human "Igles" of player 0, group 176
(mode 0, +0x45 = 1). Order 3 is at decoded offset 22342; the command block
at decoded 22152 holds +8, +9, +0xc and +0x14 all 0. None of the 496 Unit
and Human records of the 16 original-made saves holds order 3; the
original mission-30 records of the same row and type hold order 12. The
join of the dump's unit to this record is by elimination over the order-3
route only, Medium. — R2-SESSION-356

Unknown: whether the stop was on the first turn after LOAD; RU (planner
L2.01530 not reread); the other ten callers of L2.03461.

## EN mission-10 command inputs and resave preservation

The listed EN command path sends selected client-unit IDs with a local
Player ID. Server lookup uses the Player roster and rejects a found Unit
whose DWORD +0x54 is 16. This is a local admission predicate, Medium for
the composed selection, delivery and attack path; client controlled-set
restoration and additional target gates remain unclosed. — R2-ENGINE-822

The listed SAV programmes transfer Player prefix fields, Unit ID/owner
keys and DWORD +0x50/+0x54/+0x58, raw position 12, command 184 and Group
programme 80 bytes. Player LOAD attaches group members to its roster and
sets their owner; later key fixups and client projection remain Medium or
Unknown. These widths do not establish whole LOAD success. — R2-ENGINE-823

The listed EN mode-1 no-target arm passes the Unit command word +0 as
its prepared move goal when position differs or arrival is incomplete.
A zero post is therefore a conditional zero-goal explanation, Medium;
actual target choice, pathing and the complete mode-18 route remain
unclosed. — R2-ENGINE-824

In the supplied mission-10 game0029 and original resaves game0038/game0039,
Gildarius Unit state50/state54/state58 is 0/0/0 and a saved owner-key
match with Player 1 holds, equal at the same parser path in all three files.
The shown state54 check does not explain lost hero
control. Its specific saved-byte cause remains Unknown. Seven other live
groups have mode 1 and all 13 members have command post 0, equal at the
same parser path in game0029, game0038 and game0039. Five
original-made mission-10 comparisons use mode 18 for the corresponding
nonhero groups. Exact measured values are High; restored-state and
behavioural joins are Medium. — R2-SESSION-337

Eight complete mission-10 walks partition 11 decoded sections each.
Both resaves change head, players, dead, buildings, terrain and session;
spellEffects, sacks, extra, worldPresent and sentinels-and-trailer remain
byte-equal to game0029. The census covers every parsed field and archive
record kind, including opaque blocks by hash. Parser-path equality is
High for bytes, Medium for semantic state equivalence after reference,
group or list changes. — R2-SESSION-338

## EN mission-10 sight, map reveal and command timing

The listed EN server builds each client's relation words from the session
matrix and sets bit 8 of word Q from M[Q][P] bit 0x10 and copies any bit 8 already in M[P][Q]; for the own word the stored diagonal 2 has none. The
client replaces its whole relation array with these words. A saved
diagonal of 0x12 gives a Player's own word 0x3a; a saved diagonal of 2
gives 0x22, without the bit 8 that the fog stamp needs. Which server call
delivers the words after LOAD is unread, so the composed post-LOAD state
is Medium. — R2-ENGINE-826

Client message 0xaa value 1 marks every fog cell explored and visible,
borders included, and stops the fog refresh; value 0 clears the flag. The
senders found are the "#show map", "#hide map" and "#victory" chat
commands behind the unsaved cheat flag. The sender set rests on byte
scans and is Medium. — R2-ENGINE-827

The listed routine L2.03404, the units' minimap mark (R2-ENGINE-5408), needs the OR of the four fog cells under the object to hold both fog bits and, for
one list tag, owner relation bit 8. The world sprite renderer is not
identified. The draw at `L2.03404` is the unit's minimap mark. — R2-ENGINE-829, R2-ENGINE-5375

The listed EN Group mode-18 arm sends a member to its command word +0x9c
while command word +0x16 lies within 10 of the server word +0 restored
from the SAV head second DWORD (30 when its HP differs from max; the absolute value is assumed because L2.04968 is unread). Otherwise it
attacks, patrols or returns to its command post. The trajectory and the
LOAD restore are Medium. — R2-ENGINE-828, R2-SESSION-284

In 13 mission-10 files the five original-made store the diagonal 0x12,
eight cells with bit 0x10 and command +0x16 65500 in every Unit and Human
record. The eight Againrom-written files and their original resaves store
the diagonal 2, no bit 0x10 and command +0x16 0. Head second is 1 in
game1040 and 444 in game1041. — R2-SESSION-339

The original resaves keep the matrix and command +0x16 as read. The fog REG
of the original resaves game0040 and game0039 holds all 6400 cells
explored. Over
game1040 to game0040, 13 of 30 live units move, 11 nearer to cell (0,0);
over game1041 to game0041 none of 14 moves. Both resaves empty the
selection. No stored byte is shown to refuse command of game1040's hero.
— R2-SESSION-340

## EN mission-10 creatures, dead list and resaves

The mission-10 bats, squirrels and Foot_Animated are Units rows 97, 109
and 114 (typeIDs 70, 74 and 75), with 4, 6 and 10 records in each file;
the owner's creature names are tied to them by name (the bats also by the
Darkness spell, R2-ASSET-179): Medium. Of the three original-written files of
the sight run game0044 stores all of them alive, game0045 six
squirrels and four Foot_Animated in the dead list, game0046 all sixteen
there. Why one centipede appears and vanishes after a LOAD is Unknown.
— R2-SESSION-341

A killed unit leaves its Group, its owner's +0x24 list and the walked list
(the unit registry, through R2-ENGINE-772) and enters the corpse list, which the document writes and reads
through that list's slot 0 as a count and objects. In the bodies read,
LOAD keeps those units in the corpse list only; the list's class and the
Player and Group LOAD readers are Medium. — R2-ENGINE-830, R2-ENGINE-831

A bat record stored with command spell slot +0x7c = 0 keeps it through
original resaves (game0038..game0041 are the original's resaves by the
owners' statements), and the listed Unit LOAD body calls no template loader
directly (35 direct targets, 5 indirect calls; callees and the object factory
unread), so the attack planner finds no Darkness slot (Medium). — R2-ENGINE-832

Two of the inputs of the L2.03404 test (SpellEffects records, relation
cells 1,5 and 5,1) hold no tag 0x20 and no bit 0x10 for the bats in 18 files
(cell 5,1 is 1 in eight files, 0 in ten); +0x184, +0x1b8 and fog were not
compared; L2.03404 is the units' minimap mark (R2-ENGINE-829, amended by
R2-ENGINE-5408). Which value keeps the bats undrawn is Unknown.
— R2-ENGINE-833

Original resaves keep the Againrom-written creature values: +0x136 0, the
name, bag +0x1c 0 and, for dead records, +0x58 0 and +0x48 10; for the
bats, spell slots 0. — R2-SESSION-342

## Mission-10 group leash and command fields

The Group programme record holds the leash state of a guard group. Each
guard tick first writes +0x24 and +0x28 with the members' truncated mean
cell; +0x2a, +0x2b and +0x2c take the largest member distance from it, the
largest member byte +0xa5 and the largest sum of the two. The leash bound is
byte +0x2d, measured from +0x28. — R2-ENGINE-841

| Offset | Width | Field |
|---|---|---|
| +0x20 | u8 | programme mode; 18 for every nonhero group of the five original mission-10 saves |
| +0x24 | u32 | mean cell, y << 16 \| x |
| +0x28 | u16 | mean cell, y << 8 \| x |
| +0x2d | u8 | leash bound: +0x38 + U{-1, 0, 1} + 4 once +0x30 is 1 |
| +0x30 | u32 | 1 after the first guard tick with a member; 0 before it, and again after a tick with no member |
| +0x34 | u32 | guard ticks since +0x30 last changed |
| +0x38 | u8 | base radius: 10, 11, 12, 15 or 20 in mission 10 |
| +0x45 | u8 | active byte |

The mode-18 setter raises +0x2d and +0x38 together to its argument, or to
20 when the argument is 0 and +0x2d is below a session value; the jitter
draw's divisor is unread, so U{-1, 0, 1} is Medium. In the five original
mission-10 saves, 33 records store +0x30 1 with +0x2d - +0x38 of 3, 4 or 5
and 27 store +0x30 0 with +0x2d = +0x38, every group of the restart save
among them. +0x28 equals the stored members' truncated mean in 52 of 65
records (all 33 with +0x30 = 1). — R2-ENGINE-843, R2-SESSION-343

The Unit command block fields of the walk back and the hit memory:

| Offset | Width | Field |
|---|---|---|
| +0x0 | u16 | post cell |
| +0x8 | u8 | activity: 1 walk, 5 attack, 0xb at the post |
| +0xa | u16 | walk goal cell |
| +0x16 | u16 | stamp: server word +0 when a mode-18 attacker's route search finds no route and its substitute cell is farther from the goal than `L2.01728` (RU and EN); 65500 from the constructor |
| +0x20 | u32 | target; 0 when the leash leaves no enemy |
| +0x54 | u32 | 1 after a hit |
| +0x58 | u16 | the attacker's cell at the hit |
| +0x5a | u8 | 0 at the hit |
| +0x94 | u32 | the attacker |
| +0x98 | u32 | server dword +4 at the hit |
| +0x9c | u16 | the step-away cell beyond the victim |
| +0x9e | u8 | guard B case-5 counter; among the census-traced sites only in case 5, and no read body starts it from 0 |
| +0xa0 | u16 | guard B case-5 walk cell; among the census-traced sites only in case 5 |

A hit writes no target. All 150 unit records of the five original mission-10
saves store +0x16 = 65500, so none holds a stamp; game0006 stores
a group of two that reads as in pursuit, with the hit memory toward the hero's cell.
— R2-ENGINE-845, R2-ENGINE-846, R2-SESSION-343

The same 150 records store +0x9e = 0 and +0xa0 = 0, in the five saves of R2-SESSION-346.
— R2-ENGINE-873, R2-ENGINE-876, R2-SESSION-346

## Weapon Spell, book and the mage bit across LOAD

Unit byte +0x4c bit 4 is the mage bit: EN L2.01136 / RU L2.00044 return it,
EN L2.05310 / RU L2.01517 its negation (High in both clients). A unit with the
bit and a weapon Spell enters actor state 0xd from state 3; a unit without it
casts the weapon Spell only from the strike, after a blow with damage above 0
to a living target (or the Spell id is 2). The tests are High in both clients;
what state 0xd does is Unknown (the handler was not read). — R2-ENGINE-900,
R2-ENGINE-901

In RU a non-mage's weapon Spell fires only when the blow's damage and the target's health after it are above 0
(living means the signed health word after the blow is above 0), except Spell id 2, which fires on every strike that
reaches the cast test (High / Medium; Medium that id 2 is Fire Ball). — R2-ENGINE-1829

In EN only, the attack-order routine and idle support call the book choices and
support only for a mage (High for the gates; Medium for what the choices do,
since the bodies of L2.04141, L2.04143, L2.05314 and L2.05315 are unread). The
EN cast charges mana only to a mage casting without an item. The EN book order
and the server book-mask update contain no bit 4 test (the call L2.03061 in the
book order is unread). Unknown: whether three other mask callers and the
panel's item spells depend on bit 4; what the cast body L2.05342 does and what
a returned 1 at L2.05347 leads to; RU, where these routines are unread.
— R2-ENGINE-902, R2-ENGINE-903, R2-ENGINE-901

In an EN linear-sweep census of +0x4c byte writes, 7 sites in 6 routines set
bit 4: the creature template (reached from unit init only with a name), two
ensure-book routines that act only on a unit with no book, and three that act
when mana max +0x9c is above 0; none is in the Unit LOAD body (LOAD stores the
byte through a helper, so a displacement census would not show it either way).
In an EN linear-sweep census of 88 +0x84 store candidates, the classified
Weapon writers are the Weapon constructors, destructor, copy constructor (a new
Spell from the stored id) and two setters; none is in a LOAD body, and the
Weapon LOAD stores the Spell reference through the reference reader L2.05317,
which that census cannot see. Both censuses are Medium for completeness.
Unknown: the callers of L2.00201, R2.0088, L2.01818 and L2.01385; the 58 word
and dword +0x4c candidates and writes through L2.03713 and memcpy; the RU
censuses. — R2-ENGINE-905, R2-ENGINE-906

| game1200 record | Units row | +0x4c | Weapon Spell | Book size | Book IDs |
|---|---|---:|---|---:|---|
| players.3.group.0.members.0 | 178 Necro_Male1 | 2 | 26, range 7, cost 20 | 28 | 1, 26, 27 |
| players.3.group.0.members.1 | 178 Necro_Male1 | 2 | 26, range 7, cost 20 | 28 | 1, 26, 27 |
| players.3.group.5.members.0 | 180 Necro_Leader1 | 2 | 26, range 7, cost 20 | 28 | 1, 10, 26, 27 |

The table is the Againrom-written game1200: three living necromancers of
computer-owned Player 3, typeID +0xe 99 (Medium: a necromancer is identified
by +0xe 99 and the +0xc row; the 8 records with +0xe 99 include dead.33). The
four original-made row-178 records, two in each of game0012 and game9999, store the same Spell and book IDs with +0x4c
14 or 6 (bit 4 set), mana 150/150 and book +0x18 263 or 3. — R2-SESSION-350

In four original resaves of mission 10, all 64 squirrel and Foot_Animated
records keep the Againrom-written size-1 book and +0x4c 0; all store mana max
0 (Medium that LOAD and play keep a stored book in general: one map, one
creature set; none of these units stores +0x9c above 0, so the bit-4 setters
gated on it were not tested). — R2-SESSION-351

So, in the EN census and routes (RU not censused), after LOAD of game1200 the
original keeps each necromancer's Drain Life staff Spell and book, but with bit
4 clear the necromancer takes no state-0xd route and no book choice. The only
read route that reaches its weapon Spell is the strike; what the cast does
after its return is unread. The stored +0x4c decides it (Medium: three
mana-gated bit-4 routines have unread callers, L2.00201 is bypassed by a unit
with a book, and state 0xd and the four book-choice callees are unread). A cold
LOAD of game1200 in the original, watching for ranged casts and resaving to
compare +0x4c, would settle it and has not been run. — R2-ENGINE-907

### Human modifier to-hit and damage with held effects

The Human raw64 block at object +0xd4 (UD4) contains modifier to-hit word
at block +0x12/+0x13 (object +0xe6), damage base byte +0x20 (+0xf4) and
spread byte +0x21 (+0xf5). These differ from live attack +0xa6/+0xb4/+0xb5.
The read Unit transfer writes or reads the block before held-item references.
RU transfer and local order are High; the composed equipment-to-SAV result
and EN helper semantics are Medium. Whole-session last-writer and post-LOAD
order are Unknown. The coordinates are arithmetic on the raw 64-byte transfer.
— R2-SESSION-358

For descriptor parameter 5 below 10, the read equip bodies add Weapon
to-hit/base/spread to those modifier fields, modulo 65536/256/256. Sources
are RU +0x5a/+0x68/+0x69 and EN +0x56/+0x64/+0x65. Equip calls recompute,
then child start; removal calls child end before subtracting the Weapon
fields and recomputing. Call order is High in RU; in EN the slot +0x58
recompute and Weapon slots are bound by RU correspondence (Medium).
Complete child traversal, the parameter binding and all-event coverage are
Medium; map construction and initial modifier values are Unknown.
— R2-ENGINE-947

The EN weapon fill (L2.05911) and its RU twin (L2.02311) are read whole and
equal after masking apart from seven displacements, RU +4. They store base
and spread (+0x64, +0x65), to-hit (+0x56), defence (+0x6e), weight (+0x4a),
range (+0x54) and word +0x48 from one Weapons row and two factor rows; the
routine at L2.00844 / L2.07612 sets dword +0x1c from a factor product and
the entries of the list at +0x20. The roles of word +0x48 and dword +0x1c
are Unknown. High for the listed stores. — R2-ENGINE-1366

In both read Effect apply bodies, tag 49 shares the arm of tags 13 and 43
and adds the scaled operand to modifier base modulo 256. That arm writes
neither modifier to-hit nor spread. Flags 1/2/4 select signed16 +0x40, otherwise dword +0x40;
the generic start/end route supplies multiplier +1/-1 and excludes Effect
+0xc values 6, 14 and 15. The local branches are High. Other consumers of
tag 49 are Unknown. — R2-ENGINE-946

Recompute builds live attack from attributes and skills, then folds the
modifier block into it; it does not store the derived live base at the
modifier-base store listed above. Local fold stores are High; formulas
containing unread power/conversion helpers remain Medium. The earlier
weapon formula is amended for child and pre-existing modifier terms.
R2-ENGINE-479's formula stays Medium / Unknown.
— R2-ENGINE-948, R2-ENGINE-479 (amended)

The complete apply bodies are not identical: EN has six extra instructions
that clear signed Human word +0xd8 when greater than 24. The other 870
instructions match RU after absolute-address masking. This local difference
is High; callee equivalence is Medium and its full scheduling/player effect
is Unknown. — R2-ENGINE-949

### Effect renewal and construction boundary

By the code read in both roots, attach keeps the old same-ID object, tag,
flags and pointer44,
then independently maximizes signed magnitude and zero-extended remaining
duration between old end/start. A new copy transfers the two words with one
dword store. Direct bodies are High; base-copy, traversal and notification
composition remain Medium. — R2-ENGINE-1164

By the code read in both roots, entry is flags&3. Timer duration0 wraps to
65535 before a later >9600 return;
continuous start runs before that limit check and continuous expiry omits
end. The timer marks an ended record; cleanup/unlink is unread. These direct
operations are High in both roots. — R2-ENGINE-1165

A parsed timed item child retaining constructor ID0 meets another ID0 even
with a different tag; renewal uses the old tag. This source composition is
Medium: blank and item-use bodies are complete, parser prefixes and helpers
are incomplete, and shipped timed-potion rows were not read. — R2-ENGINE-1169

One EN run shows it with shipped potions: Health Regeneration and Fighter Bonus
(tag 8, values 100 and 250) and Mana Regeneration and Mage Bonus (tag 0x0b,
same values) share one record. The running one keeps its tag, so Mage Bonus
drunk over Health Regeneration raises health regeneration to 250 and mana
regeneration not at all. Body and Mind are not timed, flags 8. — R2-ENGINE-1169

Item child-start/end call slots40/44 directly. Additive item/spell modifier
algebra is conditional; complete recomputation and independence are Unknown.
The read construction/renewal/timer stores do not form a complete writer
census, and no new save/load or message-writer proof is supplied.
— R2-ENGINE-1170, R2-ENGINE-1171

## Health and mana restoration state

The RU Unit serializer's fourteen u16 at +0x84..+0x9e cover health +0x94,
its maximum +0x96, the health divisor +0x98, mana +0x9a, its maximum +0x9c
and the mana divisor +0x9e. Its u8 +0xa2 and +0xa3 are the two remainders
in hundredths, its u32 +0x138 is the stamp that sets the factor K, and its
64 raw bytes from +0xd4 cover the modifier words +0xde and +0xe2 without
naming them. Whether a save holds Session +0 and +4, which set the health
phase and K, is Unknown. — R2-ENGINE-1209

## Guard radius source

The installed Scanning/MinimalGuardRange value is 8 in both roots; the getter
fallback is 10. Guard A's zero-argument floor copies that value; Guard B's
zero-argument branch writes 20 when setup's radius is below it. These writes
are on the group controller. One raw Guard B caller in RU (L2.07155) and two in EN (L2.07156,
L2.07157) are not interpreted, the complete
source-loader chain and the other writer forms remain open. R2-ENGINE-1252
(High data and lookup bodies; Medium delivery, caller and writer completeness).

## Conditional guard distances

With the installed floor delivered as 8 and r=0, Guard A starts at max(b,8),
where b is setup's +0x2c byte. Guard B keeps b when b>=8 and otherwise writes
20. Under the Medium draw range -1..1, baselines 8 and 20 become 11..13 and
23..25 after the first-member latch, affecting the next leash. The no-+4 helper
can write 7..9 and 19..21 through R2-ENGINE-843's no-member arm (reachability
Unknown); the working radius on that path is not bounded below by the setup floor. A nonzero r,
LOAD, another writer or byte overflow prevents a universal minimum claim.
The same radius filters the listed enemy before engage and pursuit; it does
not establish sight detection distance. R2-ENGINE-1253 (High local stores and
conditional arithmetic; Medium delivered bounds; global minimum Unknown).

## Departure and LOAD boundary for summoned units

The bounded departure census retains the count-pass death and the selected
mission-transition detach/destroy path. An independent timer, caster-dependent
cleanup and general defeat fate remain Unknown. The Unit serializer omits
+0x148 at its cited grade; this alone proves neither disappearance nor immunity
after LOAD. Field candidates, indirect routes and saved-unit selection remain
unclosed. R2-ENGINE-1256 (Medium bounded composition, completeness and runtime
outcome Unknown).

The EN retained-hero return scales the five skill XP values separately and fills HP and mana when the corpse-stage byte is positive. — R2-ENGINE-1866

The RU dedicated return applies the same scaling in mode 0 and any unlisted mode value, keeps XP in mode 3 and, in modes 1 and 2, the helper stores skill 70 with the final skill Unknown (the mode names and the return caller are Medium; only when actor byte +0x13c is above 0). — R2-ENGINE-1909

The fill stores the damage base as trunc(f x min) and the spread as trunc(f x max - base), with f = P/30 + 1; the Poison Cloud arm stores its health change as trunc(-2 x (P/45 + 1)), which is -(2 + floor(2P/45)) for the template -2, Medium. Each of these stored values passes through one truncation toward zero, and a hit then rounds again through the resolver's resistance cut (R2-ENGINE-2230, High / Medium; RU). Fire Ball clears a Poison Cloud from its blast cells only when its damage spread byte is above 0; at spread 0 it still hits the occupants and the cloud stays (R2-ENGINE-2231, High / Medium; RU).

A protection spell adds its magnitude to a protection word, `+0x102` to `+0x10c` (fire `+0x104` through astral `+0x10c`), on any unit, with no class test. The Human recompute, which the Human class and the class of the vtable  x L2.06391 run as slot `+0x58`, rebuilds each resistance word from Spirit/2, adds the protection word to it through the modifier fold and then clamps it to 0..min(Spirit/2 + 70, 100). The Unit class (non-humanoid monsters, Medium) runs a slot `+0x58` that writes neither, so on the paths read its resistance words do not change (Medium: the readers of +0x102 to +0x10c were not censused; R2-ENGINE-2234, High / Medium; RU, EN for the fold and the add).

Fire Arrow, Ice Missile and Diamond Dust deliver their damage through the single-target spell object, whose step calls the damage object only when the target's owner pointer `+0x14` is nonzero. A living unit with no owner therefore takes no damage from these spells; the damage object has no target-owner branch that changes the amount, in either root, and the RU resolver's owner tests change none; the EN resolver stays Medium (R2-ENGINE-753). Fire Arrow reaches this step through the projectile of R2-ENGINE-452 (the vtable slot holding RU  x L2.08110 was not read), and Ice Missile and Diamond Dust ride on R2-ENGINE-452 (R2-ENGINE-2233, High / Medium; RU, and EN for the step and the damage object).

Prismatic Spray, from a book or an item, applies every victim at the cast step (step mapping Medium, R2-ENGINE-1262; scroll Medium, R2-ENGINE-1569): the cast routine calls the per-victim apply on the target and then each secondary victim before it returns, and the apply that other spells get when the wind-up `+0x134` has run is skipped for spell 11 by the target apply head (state 13); a point cast enters state 14 and calls the per-victim apply directly, and whether an order for spell 11 can enter state 14 is not read (R2-ENGINE-2236, High / Medium; EN equals RU; amends R2-ENGINE-1262 and R2-ENGINE-027). The step at which each victim's health changes is Unknown.

In `allods2.exe` (EN and RU) a linear sweep finds 38 `fldcw` sites per image; no `fldcw` with a memory operand lies below the chop helper (`L2.01309` RU, `L2.02708` EN) in the executable sections of the two images, and the chop helper sets only the rounding bits to chop and restores the saved word. The image holds control-word loaders (RU `L2.10728`, `L2.10732`) whose bodies, callers' roles and time relative to the fill are unread, and `fninit`, `fldenv`, `frstor` and imported control-word functions were not searched. The precision control at the spell fill is not determined: the image's own control-word loaders were not read, and it stays Unknown (R2-ENGINE-2238, High / Medium; amends R2-ENGINE-2230).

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

A pack move from entry s to entry d unlinks the entry and inserts it before entry d of the shortened list: it ends at d, and the entries between s and d shift one place. An index at or above the shortened count appends, a negative one inserts first. A stackable item joins the first stackable entry of equal ID, so a part of a stack returns to its entry. High for the bodies, Medium for the order seen in play (R2-ENGINE-2338, amending R2-ENGINE-402).

An Inn's skill training spreads A = 250 x trunc(R / 250) over skills 1 to 5 in order with a carry c: the main skill and skill 5 do c += trunc(A / 5), each other sets c = (c >> 3) + trunc(A / 40). Experience is held at T(100); the excess passes to the next skill and what remains after skill 5 is lost. The level is written only for a skill left below T(100). High for the arithmetic, Medium for the meaning in play (R2-ENGINE-2343, amending R2-ENGINE-489 and R2-ENGINE-536).

Script action 28 moves every item of U's pack to V's when V's pack holds fewer than 1024 entries; the count is tested once. At 1024 or more V's pack is unchanged, U gets a new empty pack, and U's items stay in an old pack that no field read holds (lost in play: Medium). High for the bodies (R2-ENGINE-2344, amending R2-ENGINE-1748 and R2-ENGINE-1828).

The reward list builder `L2.00058` is read for its clamp 250..16383000, its gold entry and its skill entry; the RU ordinary-item and class-0xfffd selection arms are now identified by R2-ENGINE-2369 (R2-ENGINE-2342, amending R2-ENGINE-943).

The five RU +8 slots point to L2.00543 (High). The earlier archive read measured zero local archive operations in that body (R2-ENGINE-200). R2-SESSION-330 identifies a call to it. Building Serialize calls the base and the embedded +0x4a transfer. The latter requests 0x16 bytes (R2-SESSION-325). The slot value at L2.11191 is High. Its assignment by block 9 remains Medium. Which inn quests and lists survive a separate session save/load is Unknown. Building's direct fields exclude the offer and reward lists at +0x6c and +0x88 (R2-ENGINE-2372, R2-SESSION-502).

## Save and restore of mission fields

ROM2 Session +0xa728..+0xa8b7, +0xa48 and +0xa49: the EN sweep's byte operands are zero stores and the archive transfer; the 400-byte block's three sites (RU too) are init and the archive (R2-SESSION-560, amends R2-ENGINE-760; High / Medium / Unknown). Unknown: the meaning of the fields and the base objects of the dword rows.

Each pass of EN turn routine L2.00503 adds 1 to register 999 through the script tick and 1 to Session +0xa4c, with no test around either add (the tests are +0xbbe8 for the terrain recount and the group loop's end) (R2-SESSION-561, amends R2-ENGINE-760; High / Medium). Unknown: whether a call form outside E8, E9 and the address as a dword reaches the second adder or divisor.

EN L2.11223..L2.11224: no byte access with displacement 3 (base not ebp or esp); word operands at 2 listed, dword operands at 0 or 1 not swept; among swept forms entry +0x03 moves only by the 60-byte copy and raw archive bytes (Medium) (R2-ENGINE-2390, amends R2-SESSION-311; High / Medium). Unknown: a dword access at displacement 0 or 1 of an entry, an entry pointer held outside the range, and the body of the 60-byte copy.

EN terrain entry map: an absent key is linked at its bucket's head, a present key keeps its place, removal unlinks one node; an archive load inserts in file order, so absent keys of one bucket come out reversed on resave (R2-ENGINE-2391, amends R2-SESSION-310, R2-ENGINE-759; High / Medium). Unknown: the key order inside each bucket of an original resave after a load; the lookup L2.08498 and the keys present before the archive read were not read.

EN command post-load L2.03452 tests seven pointers; on a lookup miss the branch keeps the saved dword, so this routine leaves a saved target with no registry entry as a stale value, neither nulled nor replaced (R2-ENGINE-2392, amends R2-ENGINE-937; High / Medium / Unknown). Unknown: which death or removal step clears command +0xc before a save can run.

RU Group constructor passes the record to helper L2.00342 with 0 and 0x50 (helper unread; a fill by argument convention, Medium), then stores +8, +9, +0x20 = 0 and +0x45 = 1; EN recount R2.0097 (+0xbbe8 = 0) clears and may set +0x45 (R2-ENGINE-2393; High / Medium / Unknown). The values after the mission-10 map build are in R2-ENGINE-5851. Unknown: the body of helper L2.00342.

EN Player preference mask [+0x34]+0x20: one store through that load in the sweep, L2.08856, writing message byte +0xe; the RU constructor gives 0xff and the archive read replaces the 0x24-byte block (R2-SESSION-562, amends R2-SESSION-152; High / Medium / Unknown). A mission LOAD sends it before the first command, a town LOAD has no direct send (Medium) (R2-ENGINE-5280).

RU archive load of [Session+0x7c]+0x10 clears the list, reads a count and appends at the tail each object read with class record L2.11225; that record has no data reference, so no other class names it as base (R2-ENGINE-2394, amends R2-ENGINE-1011; High / Medium / Unknown). Unknown: the map-stage append in play, a list pointer held in a local, and the count and objects of the list after an original load.

EN LOAD empties the caster list, creates each element through the class record `L2.12040`; the routine at record +0xc, when nonzero, runs before the serializer reads +0x3c, the block and the owner key (value unread; that it is the caster constructor is an inference; R2-ENGINE-2616; High / Medium). No call that builds an effect object is found in the caster create path read or in the caster constructor read in R2-ENGINE-1006; the record's factory is not read (R2-SESSION-665). Effects loaded by the default constructors take their constants for the fields no serializer reads: +0x3c and +0x44 are 0 for AreaEffect; DirectDamage +0x44 is 0 and its Effect bytes +0x3c, +0x3d are 0 (Medium; R2-ENGINE-2617, amending R2-ENGINE-1398). The next session tick that passes the turn test starts one cast per caster with a pick survivor from the saved Q +0x14, +0x3c and block bytes, the session table `[Session+0xf8]` (fill unread) and the pick (R2-ENGINE-2615, R2-SESSION-665, R2-ENGINE-2506, R2-ENGINE-1008; Medium).

Outpost slot 1 makes two direct calls in EN and RU, a destructor shape, and no direct archive call; the RU map Inn's slot +8 is Building Serialize itself, so neither class transfers own fields through these slots (R2-SESSION-563, amends R2-SESSION-502; High / Medium / Unknown). Unknown: which accepted quests survive a cold load.

EN LOAD calls L2.08622 (one call to unread L2.11226; R2-SESSION-503 calls it the clear), then reads objects with Building record L2.02573 and appends them; maker L2.05099 has no direct extent init call; saved extent not recomputed here (R2-ENGINE-2395, amends R2-ENGINE-1221; High / Medium / Unknown). Unknown: the body of L2.11226, whether an original save with a differing extent exists, and the extent and blocking after an original load.

RU Pointer +0x6c: both constructors store -1 (L2.11227, L2.11228), the type-4 builder stores a count of list entries with +0x40 below 0x10002 (L2.11229), and the archive reads the dword on LOAD (R2-ENGINE-2396; High / Medium / Unknown). Unknown: the action and +0x6c of a type-4 pointer before and after an original cold load, the unidentified sweep rows and the call sites of L2.11286.

RU Shop (class record L2.02584, size 0xc4): the type-4 pass builds it with L2.02545 (stores +0xc0 = 0x989680 and the helper at +0x6c, nothing in +0x70..+0xbf), the class creator L2.11456 runs the default constructor L2.11457 (also +0x70 = 0xf4240, +0x74 = 0x989680, +0x78 = +0x7c = 1, +0x80 = 0x2fffffff), and Serialize writes the Building words and +0xc0 only (R2-ENGINE-2455; High / Medium / Unknown; the map constructor's stores are R2-ENGINE-2110's reading, the Serialize list is that of the window read, and the Outpost class was not read there). The EN default constructor and Serialize equal the RU ones after masking; the EN class creator equals RU in the 25 rows the RU listing holds. The three `L2.04512` calls pass n = 0x14, source +0x70 and destinations +0x84, +0x98 and +0xac to a helper that is memmove-shaped (its forward path and jump tables are unread, so the copy is Medium) (R2-ENGINE-2485; High / Medium). Unknown: the content of +0x70..+0xbf of a map-built Shop with no matching 11b entry.

Shop +0xc0: among the rows of the displacement scan classified in RU and EN, the writers are the three constructors and the setter RU L2.11458 / EN L2.11459, which has no rel32 call or data dword reference; 32 further dword store rows per root are unclassified by object. In RU a LOAD fills +0xc0 without the setter, so the helper's +0x90, set from +0xc0 at construction, keeps 0x989680; the EN Serialize equals RU after masking (R2-ENGINE-2485; R2-ENGINE-2456; High / Medium / Unknown).

RU generated hero, Item +0x47 and unit allocation: the hero producer tail sets the Position bytes (8, 12 with 0x80 in +4 and +5) only when the world global is nonzero and stores no command byte or +0x6c within the window `L2.11314..L2.11460`; the object allocator chain `L2.03294` to `L2.11506` shows no fill on the two paths read; Item +0x47 has one scan row and no byte store, a LOAD arm fills it last through the archive byte reader, and 183 dword +0x44 rows are not classified by object (R2-ENGINE-2457, R2-ENGINE-2458; Medium / Unknown). The hired members and the equip route are Unknown.

RU Player preference object (Player +0x34 points to a separately allocated 0x24-byte object): the constructor fills it with 0 and sets +8 = +9 = 0, +0x1f = 2, +0x20 = 0xff; the byte stores found by the pair scan are the type 0x46 selector arms (L2.06073, L2.11461, L2.11462, L2.11463), and the archive writes it; L2.05243 is a Group record routine, not a preference writer; no return-to-town writer was read (R2-ENGINE-2459; Medium / Unknown). The unit-state builder sends the unit +0x80 name when it is nonempty and mask bit 31 is set; the first update after a cold LOAD is not located (R2-ENGINE-2460; Medium / Unknown).

REG store, RU and EN: 32-byte records with a 16-byte name and flags at +0xc (bit 0 section, bits 1 to 3 type, bit 4 sorted, bit 28 long name, bit 30 deleted). The saver walk sorts the root's children and follows only the record at index first+count of each parent it reaches with flags & 0x40000001 equal to 1, so it sorts the root and one chain, not every section (R2-ENGINE-2480). Relocation writes leaves before sections and drops deleted records, and a re-added key moves to the end (R2-ENGINE-2481). The sort is the unsigned byte compare of the names, ascending; not stable by the partition's swaps (the swap body is unread, Medium) (R2-ENGINE-2482). The 15-character compare, when `[L2.11455]+8` is nonzero, compares each byte pair through a per-character helper (`L2.11666`, body unread; that it folds case is Medium); that value's initial setting and callers are unread (R2-ENGINE-2483). Older reading, RU: the saver sorts the children of each flagged container by name and sets flag 0x10, the loader reads the records without checking order or counts, and lookup is a 15-character scan in file order, case-insensitive while the global `[L2.11455]+8` is zero (the other arm is unread), unless flag 0x10 holds, and then a sorted search with a byte-wise compare (R2-ENGINE-2462; Medium / Unknown).

RU kill-count method `L2.02331` is slot +0x64 of the creature table `L2.02314` (the same dword that R2-ENGINE-772 and R2-ENGINE-2439 count as +0x9c); its slots +0x68 and +0x6c are empty bodies, and of 48 RU `call [reg + 0x64]` and `call [reg + 0x68]` sites 8 were read and none reaches it; 40 are unclassified (R2-ENGINE-2461; Medium / Unknown).

## Town save: catalogue rebuild, selection keys and signature check

`ScenarioLoad` rebuilds the available-place list from the saved ids (R2-SESSION-033, High): an id with no catalogue
entry adds nothing (R2-SESSION-575; EN helpers read, RU helper bodies unread). The saved current index then walks that
list with no range or null test (R2-SESSION-034, High). An index equal to the rebuilt length reads address 8 and an
index above it reads address 0 (R2-SESSION-576; EN helpers read, RU helper bodies unread). The EN writer and reader of
the selection use the directory `Objects` with the keys `Selection` and `Group%d` (R2-SESSION-285 for the writer keys,
High; R2-SESSION-577, EN): the writer skips an empty group. In the EN REG load the compare of the first dword with
0x31415926 raises on a mismatch (R2-SESSION-578); the RU mismatch arm calls an unread routine and the catching frame is
not read in either. Questions 1, 2, 4 to 9, 11 and 14 of the town-save survey stay Unknown.

## Town save: start bytes, place rectangle and send sites

| Subject | Result | Claim |
|---|---|---|
| RU new Unit base fields, Position, movement block, +0x6c | base +4, +0x14, +0x18, +0x1c are 0; Position is built from (0, a global); no read constructor stores +0x6c, so its first value is leftover memory (Medium, R2-ENGINE-5853) | R2-ENGINE-2435 |
| RU recruit command bytes | order 0xc, command word +0 from the Position, command +0x50, +8 and +0x38 = 0, group record byte +0x20 = 3 (Medium) | R2-ENGINE-2436 |
| RU Item and Effect constructors | the Item constructor stores no byte +0x47; the Effect constructor stores dword +0x44 = 0, which spans its +0x47; the seven call sites of the key allocator lie outside these constructors (Medium); the 183 dword +0x44 scan rows are not classified by object and the Item load arm that fills +0x47 by address is located | R2-ENGINE-2437, R2-ENGINE-2458 |
| RU own name of a recruit | template load replaces +0x80 only for a template name starting with "Hero" (Medium); the hire creator's send passes mask -1, so bit 31 is set and the name is sent when +0x80 is nonempty; the first update after a cold LOAD is Unknown | R2-ENGINE-2438, R2-ENGINE-2460 |
| Call forms of vtable slot +0x9c (any class) | 13 per root, none in L2.11305..L2.11306; whether the unit method `L2.04419` / `L2.02331` is called is Unknown; in RU `L2.02331` is slot +0x64 of table `L2.02314`, and none of the sites read reaches it | R2-ENGINE-2439, R2-ENGINE-2461 |
| Place rectangle | `SetRect` on record +8 with left, top, left + argument 5, top + argument 6; the 52 constant tuples of R2-ENGINE-418 pass 0, 0 there (Medium) | R2-SESSION-595 |
| Automatic-casting byte | three direct send sites per root; the last writer per route is Unknown | R2-SESSION-596 |

The events of Hall rows, of client cells and of the two dwords at Player +0x10, and the effect of additional named
leaves, stay Unknown. A reader that meets a stored +0x6c or Item +0x47 has no read constructor value to compare with.

Town save, second reading (EN): of the two Hall row adders only L2.11410 has a reference, one call at application start with id 1; other appends are unsearched (R2-SESSION-597, EN, Medium; totals R2-ENGINE-772); a client cell holds a spell panel slot or an object's word +6, byte +0xa and bytes (R2-SESSION-598, R2-ENGINE-768); EN Player +0x10 and +0x14: 0, 0 from the constructor; the join `L2.00197` stores the message dwords +0xa and +0xe (R2-SESSION-599); the three direct send sites of the preference byte +0x20 are listed in R2-SESSION-596; no direct site lies in the three town routines R2-SESSION-600 names (EN, Medium; R2-SESSION-153, R2-SESSION-163). All Medium.

Hero experience total (second game, RU): the experience term of maximum HP and mana reads the stored total at +0x130, not the school skill values; `L2.01285` and the loader loop sum school experiences 1 to 5 at +0x240..+0x250 (not the main word +0x23c), other writers add to the total, ten scan rows are unclassified, and the load of the total from a save is unread (R2-ENGINE-2535, High for the recompute's reads, Medium for the writer list).

The per-thread block that holds the generator state stores 1 at +0x14 when the block is created (EN `L2.11985`, RU `L2.12873`); the server constructor and the map-load method then seed it from `timeGetTime` (Medium for the order against the first block creation). The srand caller EN `L2.11981` (RU `L2.11984`) is a this-call routine whose argument is the helper's result (`time(0)` by R2-ENGINE-1246), and whether any draw runs before the first seed is Unknown. — R2-ENGINE-1246, R2-ENGINE-2830

Loaded effects, projectiles and Unit words (second game, EN unless stated, static reads): the PointEffect and DirectDamage default constructors leave the words +0x3c and +0x44 at 0 (Medium for PointEffect) and `L2.00336` sets one bitmap bit for a nonzero base +4 below 0x6000 (R2-ENGINE-2750); the Unit load arm restores the identity word +0x14c (Medium for a mission Human) and the death block, for class +0xe 0x21..0x3f with [L2.00805]+0x74 and owner +0x2c zero, turns it into failure reason 3..11, while which of identities 22..30 meet the class is Unknown (R2-ENGINE-2751); a transport saved at countdown c queues its nested point on the c-th effect-list tick after LOAD, both roots, and a timed AreaEffect with +0x4c nonzero first visits its square on tick s mod 16, a hit needing registered cells, which a loaded area has (R2-ENGINE-2752, R2-ENGINE-5341); a loaded point's DirectDamage runs the blow resolver with a null caster (R2-ENGINE-2753; RU +0x44 unread); a zero-segment projectile returns 0 from its first update in both roots, the EN client loop removes it in that pass and the RU loop is unread (R2-ENGINE-2754); Unit +0x204 and +0x1a0 writers, with the +0x1a0 diplomacy test read in R2-ENGINE-535 (R2-ENGINE-2755, Medium).

## Death drop on a refusing cell, strikes, placement stores, ranged delay, damage kinds and area spells (additions)

When the cell refuses the new sack of a death or action-20 drop, EN destroys the sack together with the unit's old bag and does not add the gold; no other cell is tried in the bodies read (the callees `L2.03314`, `L2.06911`, `L2.11077`, `L2.07040`, `L2.07016` of the destroy are not read), and the unit already holds a new empty bag. After a lookup miss a cell refuses when its plane-two byte has bit 0; `L2.04148` would also refuse when the record holds an object at +0x10, but a lookup miss with a held +0x10 needs plane-one bit 0x20 clear, and no read shows that state. High for the EN bodies, Medium for what the destroy frees and for which cells refuse at a death, RU Unknown (R2-ENGINE-2910, amending R2-ENGINE-940 and R2-ENGINE-1748).

## Placement defence and absorption (additions)

A placed creature's defence `+0xbe` and absorption `+0xc0` at placement come from its Units row; the EN builder reads no map record word for either field (the record replaces only the health pair `0x24`/`0x26`, R2-ENGINE-2153; words `0x0a` and `0x20` have no reader found, R2-ENGINE-2501, R2-ENGINE-1801; Medium). The EN stat reader stores each through the word cursor reader, which skips the store only when the row dword is -1 and otherwise keeps its low word, so a row value of 0 is stored. The Units-arm difficulty branch (Session `+0xd8` not 1 or 2, Session `+0x74` 0) then adds 50 to the defence word in 16 bits with no clamp and writes no absorption. High for the EN listings, Medium for later writers before play (later writers of `+0xbe` and `+0xc0` are the protection fold, R2-ENGINE-2234, equip, R2-ENGINE-2719 and R2-ENGINE-405, the Human recompute, R2-ENGINE-321, and action 34, R2-ENGINE-1450 and R2-ENGINE-2212); a row value of -1 leaves the constructor's 0 (R2-ENGINE-5792, amending R2-ENGINE-2917).

## Attack countdown width (additions)

A strike's wind-up count is the charge byte `+0x134` plus the ranged distance term, added in 32 bits and stored as one byte at `+0x6c`, so a sum of 256 or more wraps modulo 256; casting states 13 and 14 store the charge byte alone. The countdown decrements that byte and strikes only when it is exactly 0, so a stored 0 waits 256 steps and a stored k waits k. High for the instructions in both roots; whether any unit reaches a sum of 256 is Unknown: the table census reads charge 1..21 for Units and 6..20 for Weapons (R2-ENGINE-2193), so the sum reaches 256 only at a distance of 184 or more, and the largest distance a strike admits is not read (R2-ENGINE-2918; R2-ENGINE-1763 already reads the byte and the 256-step wait).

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

## Unit LOAD: movement block and route lists (additions)

In EN the unit serializer passes the 180-byte movement block to one raw transfer and each route list to its stream slot, and holds no other operand at the block or the lists up to its return (R2-ENGINE-2880, R2-ENGINE-3080). The `+0x1c8` list writes its count and each word from the head; LOAD appends each read word at the tail, so the saved order is kept (R2-ENGINE-3080). A loaded unit therefore carries the saved repath byte `+9`, goal `+0x74`, `+0x76`, walk-call count `+0x78`, `+0x90` and `+0x98`, and its next walk call refreshes routes by the counter rules of R2-ENGINE-1761 from those values; no body read forces a refresh at LOAD. The helper roles, the `+0x1e4` list's class, the empty lists before the read and the first tick after LOAD are Medium (R2-ENGINE-3080).

## Hero experience total across LOAD (additions)

In EN a SAV LOAD restores the hero's experience total `+0x130` as a raw dword and the main-skill and five school-experience dwords `+0x23c..+0x250` as one raw 24-byte run; the serializers call no sum (R2-ENGINE-3081). A total that differs from the sum of the school experiences therefore survives LOAD, and the HP and mana term of the next recompute reads it (R2-ENGINE-2535, R2-ENGINE-3081). The sum of school experiences 1..5 replaces the total in the callers of the sum routine found in the EN census (the map record constructor, the Human template load, `L2.01135` and the character-file builder); inline sums are outside it (Medium); that none of them runs between LOAD and the first recompute is Medium (R2-ENGINE-3081, R2-ENGINE-1711, R2-ENGINE-905).

## Spellbook elements after LOAD (additions)

In EN the book LOAD stores the element read at position i in slot i and compares nothing with i; the Spell LOAD takes the element's row from its own ID byte, as the table address base + 0x20 x ID with no bound test (R2-ENGINE-602, R2-ENGINE-3086). The EN refill takes that row; the cast takes it in the RU read of R2-ENGINE-017 (the EN cast is unread, Medium), so a slot whose element carries another ID refills as that spell and by the RU read casts as it; IDs 1 to 29 name the 29 Spells records if the in-memory table keeps record order (Medium; the loader is unread), and the LOAD bodies refuse no larger ID (R2-ENGINE-3086). The book helpers' addresses in R2-ENGINE-017 are RU; their EN twins are listed in its amendment (R2-ENGINE-017).

## Saved selection with no live object (additions)

In EN the REG restore looks each saved `Objects/Selection` ID up in the client object table and selects only the objects it finds; an ID that matches no live object is skipped, is not kept, and LOAD goes on; `Group%d` IDs are handled the same way, and both read lists are freed at the end of the restore (R2-SESSION-577, R2-ENGINE-3087). The selection call and the order of the restore after the map build are those of R2-ENGINE-614 and R2-ENGINE-613.

## Hotkey cells after LOAD (additions)

In EN the nine hotkey cells of the save hold a book slot (kind 1) or a value copy of a list entry (kind 2), and LOAD restores them with no check (R2-SESSION-662). The kind-2 key message goes to the panel at app `+0xe8`, whose 0x417 routine recalls the first list entry equal to the cell in word, count and payload; when no entry is equal the recall arm does nothing (R2-ENGINE-768, R2-ENGINE-3088). The entries are things of the pack, and the recalled one is used as by a double click: a scroll is armed, a potion drunk, a weapon put on (R2-ENGINE-3088, High).

## Player kill totals (additions)

In EN the Player record keeps two kill totals: `+0xa48`, the kills of victims outside class 0x21..0x3f, written as a u32 XORed with 0x5c073f4d, and `+0xa4c`, the kills of class 0x21..0x3f victims, written as a u16 saturated at 0x7fff (R2-ENGINE-772, R2-ENGINE-3089). LOAD restores `+0xa48` exactly and `+0xa4c` sign-extended from its u16; the store census finds no store between LOAD and play that rebuilds or zeroes them (computed pointers and block copies are outside it, Medium) (R2-ENGINE-3089).

## Header difficulty outside 1 to 3 (additions)

In EN the SAV document head carries the difficulty from server `+0xd8` (R2-SESSION-284). LOAD stores it back only when it is 1 to 3; a 0, a negative value or a value above 3 is skipped, so a server built for the LOAD keeps its constructor value 2 (Medium that every LOAD builds one), the case the map arm leaves unscaled (R2-ENGINE-1002, R2-ENGINE-3090).

## Attack order targets in SAVE (additions)

In EN SAVE writes the unit's 0xb8-byte command block as it is in memory, with no test, and LOAD reads it back over the block (R2-ENGINE-662, R2-ENGINE-3091). The order writers read never leave order 3 aimed at the unit itself (it stands down to order 0xc at its own cell), at a target id that no lookup finds (the order record is dropped) or at a null target (the group path faults before the setter); a target removed after the order stays in the block as a stale number if nothing clears `+0xc` (no clear is cited; the removal paths are unread, Medium), and LOAD keeps it when no saved object matches it (R2-ENGINE-3091, R2-ENGINE-3044).

## Player preference block between town and mission (additions)

In EN the Player's 36-byte preference block has two live bytes: `+0x1f` is the formation mode, which the group move builders read (client option 0, 1, 2 arrives as 0, 2, 1; constructor value 2 by the RU reading (R2-ENGINE-2459; EN `L2.04510` unread, Medium)), and `+0x20` is the automatic-casting mask (R2-ENGINE-3092, R2-ENGINE-2459). Each mission entry that sends type 0x04 (application mode not 3, R2-SESSION-486, R2-SESSION-600) sends both from the client's option values, so they take those values once the server runs the receive arms; the map builder keeps the first Player for entry 1 with Session `+0x74` = 0 and does not touch the block; other entries construct a fresh block (R2-ENGINE-3092, R2-ENGINE-613). The other 34 bytes have no writer but the constructor (zero) and the SAV archive and no reader in the scans, so they carry zeros or the saved bytes; the return to town is Unknown (R2-ENGINE-3092, R2-SESSION-163).

## Companion names and identities 22 and 23 after LOAD (additions)

In EN SAV every unit keeps its name string and its identity word: SAVE writes the name length-prefixed and the identity word packed in one dword, and LOAD reads both back (R2-ENGINE-3093). The Player's LOAD appends every actor of its groups to its unit list again, so a companion held in a Player group is listed again by the code read, the producer's test finds it at the next inn entry and builds no second one (Medium; one original-written Kaarg save holds identity 23, R2-ENGINE-3247) (R2-ENGINE-3093, R2-SESSION-302, R2-SESSION-296). The identity is the client's name word; with an empty name the client shows lines 21 and 22 of the NPC name text, and a non-empty name is sent instead (R2-ENGINE-3093, R2-ENGINE-910). No writer found gives an existing companion a custom name: names come from the character record, the player character, "Hero" template keys, one unit-creating message, copy and LOAD (R2-ENGINE-3093, R2-ENGINE-910).

In EN plane two, which the pick-up ring test reads, bit 0x40 marks a cell whose entry `+0x2c` holds an occupant of a kind other than 3 and bit 0x80 one whose `+0x30` holds a kind-3 occupant: the footprint pass's set and clear store the unit there and refresh the plane; the object class at the pass's 14 call sites (units of kind 1 or 2 where read) and the four setters with no direct reference (`L2.06931`, `L2.06933`, `L2.06932`, `L2.06934`) are Medium (R2-ENGINE-3105; narrows R2-ENGINE-3011 and R2-ENGINE-1214).

In EN the step speed is clamped to 1..63 before the step vector is computed, so only a diagonal step at speed 1 has a zero vector; its fine bytes stay 0x80, the walk driver read does not call the arrival and repeats the step start on each walk call while the local path stands; the local path is re-planned after 33 walk calls (R2-ENGINE-1761), and what ends the repetition is unread (Medium; R2-ENGINE-3106; narrows R2-ENGINE-3003, R2-ENGINE-3002 and R2-ENGINE-1470). In one run of the EN original a hero at speed 1 (Agility poked to 1) ordered one cell diagonally kept the vector (0, 0) and its cell over 1388 logged steps while the local path was re-planned every 33 walk calls (the log ends at its ceiling), and a creature with speed word 0 read record speed 1 (R2-ENGINE-3275, amending R2-ENGINE-3106).

In EN a Units row of attack kind 1 or 2 draws its spread with U[0, spread] and adds it to the base; for kind 2 with magic kind 0 the default arm's string and text-line callees return no value the arm reads, so the part is added after them; the text line acts only when application `+0x5d8` is 3 (library callees Medium) (R2-ENGINE-3107; narrows R2-ENGINE-3037 and R2-ENGINE-858). In EN play, with the attackers' attack bytes and the hero's water word poked, kind-1 blows were cut by the target's water word `+0xc6`, round-half-up(b(100 - w)/100) in 11 of 11 cells with spread 0 (four of them base 1; Medium as a formula, amended below by R2-ENGINE-3474), and kind-2 blows of base 4 were not cut at water 0 to 50 (146 blows) (R2-ENGINE-3274, amending R2-ENGINE-3107).

Calls of the EN hit resolver `L2.04116` in an oracle process whose entry point never runs give the recorded kind-1 amounts in 147 of 147 blows and the kind-2 base-4 amounts in 146 of 146 (text callees substituted) (R2-ENGINE-3473). Over 5184 cells (base 0..255, water -50..200) the kind-1 cut is max(0, chop(x(100 - w)/100 + 0.75)) with x = base + draw; round-half-up fails in the 1089 cells with a nonnegative product whose fraction lies in [0.25, 0.5), so in the oracle base 10 at water 17 gives 9 (no run blow in such a cell) (R2-ENGINE-3474, amending R2-ENGINE-3274). A magic kind byte 1..5 cuts the kind-2 part by target word `+0xc4`, `+0xc6`, `+0xc8`, `+0xca` or `+0xcc` with the same formula; kind byte 0 adds it uncut (a Units row is read to leave 0, Medium, R2-ENGINE-2920) (R2-ENGINE-3475). The first pair is cut by the target byte [`+0xce` + block byte `+0x10`] (R2-ENGINE-478; `+0x10` = 0 in the grid), not by the water word (R2-ENGINE-3476). These are values in the oracle's state; off the recorded cells they are Medium for play.

In EN the summon cap pass walks the global unit list from its head; Summon reuses the first unit of kind 5 or more from the head in place and otherwise appends the new unit at the tail, so the caster's summon nearest the head, the older of two fresh summons, dies first; after a LOAD the list is new and empty (R2-ENGINE-7494) (R2-ENGINE-3109; narrows R2-ENGINE-3039 and R2-ENGINE-1255). One EN run (one caster, one launch) observed: of two fresh summons the cap pass killed the first cast, and a third Summon that reused that kind-5 unit died next, before the other fresh summon; the list position is not read, and both killed units differ from the survivor in Mind word, maximum health and address (Medium that position decided them) (R2-ENGINE-3270, amending R2-ENGINE-3109).

## Save-file questions settled in EN (additions)

Both route lists of a unit, `+0x1c8` and `+0x1e4`, are built by one list constructor at the same five unit constructor sites, and LOAD makes each saved object through the archive reader and runs its Serialize at once (R2-ENGINE-3240, R2-ENGINE-2616, R2-ENGINE-1222). In one run of the original (one LOAD of one hero, one route), a hero loaded from a save made in the middle of a route made no route request at the counted site `L2.15199` from the LOAD's return to its stop (about 16 s) and ended in the same movement record values after the same 5 walk calls as the 5 calls after the save point of the walk that was not loaded; another route-request site, route or save is not excluded and a rule for other heroes is Medium; the block at the first walk calls after LOAD is not read (R2-ENGINE-3240). In one EN run with a save the original wrote in the middle of a step after pokes, the record words at the first step after LOAD equalled the values the lane read at the save (that read is not committed) and both lists were non-empty (the node words were not compared, Medium); the saved step went on, and the first walk call at its end requested a route through `L2.15295` (R2-ENGINE-3279, amending R2-ENGINE-3240).

LOAD reads the hero's five words `+0x94`, `+0x96`, `+0x98`, `+0x9a`, `+0x9c` from the file (`+0x94` current HP, `+0x9a` and `+0x9c` mana by the older claims; `+0x96` maximum HP by the registry, Medium; `+0x98` unread); the body of the post-load slot `L2.03450` has no call through `+0x58`, and the two references to `L2.00318` are vtable dwords (Medium: the callees of the slot are unread, and the census is R2-ENGINE-2966's decode attributed by the registry's routine of each site); a raised saved total `+0x130` reaches the maxima at the first recompute (Medium: composition of R2-ENGINE-290, 2965 and 486, no run), which an experience award runs only on a level raise (R2-ENGINE-3241, R2-ENGINE-486). In one EN run with `+0x130` poked and raised in the save, the first step after LOAD showed the saved maxima words and the first change seen, 0.53 s later in rows sampled every 24th step, set them from the saved total (Medium that it is the recompute) (R2-ENGINE-3280, amending R2-ENGINE-3241).

Of the routines a Multiplayer Church use calls under transport kind 4, the send `L2.12186` returns at once, `L2.12184` moves queued joins in and `L2.12185` hands each queued value found in the list `+0x18b8` to the connection layer's slot `+4` (target unread) and then calls `L2.15196`(1) on it (role by the argument, Medium; a delete is likely); the client's view is not observed (R2-ENGINE-3242, R2-ENGINE-2632, R2-ENGINE-1913, R2-ENGINE-3083).

The map build calls a forward memmove of 0x10000 bytes from plane one to plane two, so the cell-event refusal bit 0 starts equal in both planes at the call; the code after the call in the build and the jump-table tails of the copy routine are unread (Medium) (R2-ENGINE-3243, R2-ENGINE-1340).

LOAD reads the 400-byte trailer into the trailer object of `[ebp-0x90]` at `L2.15200`, so, if that is the server whose block Alt+T toggles (Medium), the Alt+T tracing dword `+4` comes back as saved; the action line carries the instant index and type (Medium: the texts are read in a notes-only pass) (R2-ENGINE-3244, R2-ENGINE-3085).

The EN cast takes the book element's own cost `+0xc`, ID byte `+8` and row `+4` with no ID compare in the bodies of the cast and its predicate, so a slot whose element carries ID 3 casts spell 3 (Medium); an ID of 35 or more lies past the stored count 35 of `data/data.bin` (R2-ASSET-178) and, if the in-memory table keeps that count (Medium, R2-ENGINE-3086), reads past it, with an Unknown result (R2-ENGINE-3245, R2-ENGINE-3086).

Each of the three routines the registry names Session constructors runs the initialiser that stores 0 in the turn counter `+0xa4c` and clears the registers, so a new mission Session's counter starts at 0, and LOAD then overwrites it with the saved value (R2-ENGINE-3246, R2-ENGINE-760).

In one run of the original (one save, one LOAD, one inn entry) on an original-written Kaarg save holding identity 23, LOAD gave one unit of word 23 with an empty name, the inn entry ran the producer's found arm (the word it searched is not read) and not its build, and SAVE after the visit held the same three units; message 0x49, which makes and names one unit, showed no sender in the immediate scan of EN `allods2.exe` (the calls of its five `push 0x49` rows are unread) (R2-ENGINE-3247, R2-ENGINE-3093). A second EN run on another Kaarg save read the producer's first record word 23, equal to the found unit's `+0x14c`, with no build (consistent with R2-ENGINE-1229) and one unit of word 23 at the save after the visit; that the found arm searched that word is a reading (Medium) (R2-ENGINE-3281, amending R2-ENGINE-3247; R2-ENGINE-1228, R2-ENGINE-3093).

In one run of the EN original on an original-written mission-50 save (one launch, one caster, one hero, one cell where each says so): after a menu LOAD and an in-game LOAD the first recount after the Ok click (return L2.15285, caller unread) ran before any logged hit of the two probed `+0x45` readers `L2.14289` and `L2.14290`; the groups the reset store visited (computer-owned, R2-ENGINE-2393) were reset before any logged reader hit, and the player's group was not separated (Medium; R2-ENGINE-3320); a Retreat saved by the original came back as order 0x16 and the flee body ran again after LOAD (a near hostile not verified; the flee body's choice not read; R2-ENGINE-3321); in one one-cell diagonal move of one hero the route age was cleared once at the re-plan after the order, raised by 1 per actor step and left by the arrival, with no turn probed (R2-ENGINE-3322); a sleeping group member whose health was written to -20 by a memory write standing in for the script action fell at its next actor step and died after the countdown, and its group stayed asleep at two reads within 3 s, a later wake not excluded (R2-ENGINE-3323); the hero poked to RotationSpeed 0 by a memory write faulted on its own first half turn (R2-ENGINE-3324); the range producer, called four times from the cast preparer for one computer caster, returned `+0x12c` with no `+0x78` store run, and whether the unit fought is not recorded (R2-ENGINE-3325); and the table byte of kind 0 (shared by Token, Building, Pointer and Effect) is nonzero for every member kind, with whether a Building reaches the score Unknown (R2-ENGINE-3326). The heal of a programme-19 member (R2-ENGINE-3118) and the other open runs were not made in that launch. These runs amend R2-ENGINE-2980, R2-ENGINE-2996, R2-ENGINE-2999, R2-ENGINE-3002, R2-ENGINE-3004, R2-ENGINE-3014 and R2-ENGINE-3104.

## Inn records, formation byte, mana bound, attack cuts and book IDs in runs (additions)

In runs of the EN original on original-written saves (a poke is a memory write standing in for a game event and is named where it bears on the answer): the Kaarg inn list held one companion word (22) and six words outside 21..30, which each took the arm at `L2.15403`; in the second visit the Human constructor ran six times (the first visit's builds were not counted) and none of the six was serialized, and no word 23 was held (R2-ENGINE-3370, amending R2-ENGINE-3281 and R2-ENGINE-1229). The Player block's `+0x1f` read 2, 2, 1, 2 in town, after mission entry, after the lane set Formation Mode On and after the abort load (the option names are the lane's reading of the dialog, Medium), `+0x20` read 25 and the other 34 bytes 0 (R2-ENGINE-3371, amending R2-ENGINE-3092). Mana raised above the maximum by a poked cost of -1 is lowered by the recompute's store `L2.10754` at its next run (the `new` column of the `rc9a` rows is byte-reversed), and 17 casts in one launch with the unit's `+0x68` nonzero were not charged (R2-ENGINE-3372, amending R2-ENGINE-3278 and R2-ENGINE-2914). With hostile attack bytes and the hero's water word poked, the water word cut attack kind 1 after the spread was drawn (the draw's distribution is Unknown) and kind 2 of element byte 2; kind 2 of element byte 0 and kind 0 were not cut (R2-ENGINE-3373, amending R2-ENGINE-3274). An element whose ID byte was written to 40 was cast and a fault at `L2.15402` followed; the saved file written after the write, loaded, gave an element with ID 40 that was cast and a fault at `L2.13578` followed (faults read from launch logs, not committed: Medium); an element whose ID byte was written to 3 was cast and charged its own cost word, and the spell it shows is not identified; no run reaches an element of ID 40 or 3 by play (R2-ENGINE-3374, amending R2-ENGINE-3245, R2-ENGINE-3280 and R2-ENGINE-3086).

A hired knight's first and second equips (a shield, a Long Bow) each read parameter 14 = 2 of the weapon in hand and the other item left the hands; after the third equip the hands and the bag are in the lane's notes only (Medium; R2-ENGINE-3375, amending R2-ENGINE-3200 and R2-ENGINE-2973). A potion Effect poked to tag 2 with value -5 lowered Body and its modifier byte by 5 for less than 82 s, and a potion whose list count was poked to 0 changed neither (R2-ENGINE-3376, amending R2-ENGINE-3046). With Agility poked to 1, a step with vector (-1, 0) ran its counter `+0xac` from 1 to 255 and cleared, while a walk record read at a zero-vector step re-planned every 33 actor steps until the next order; no committed row shows the hero's cell (R2-ENGINE-3377, amending R2-ENGINE-3275 and R2-ENGINE-3106). After LOAD a walk record read at a zero-vector step equalled the at-save read in nine fields and four `+0x1c8` list entries; the `+0x1e4` list is rebuilt at each re-plan (R2-ENGINE-3378, amending R2-ENGINE-3279). Both addresses where a cast of a written ID 40 faulted lie on the path of ordinary cost-10 casts, 0.25 s apart, nine of ten logged casts before any poke (R2-ENGINE-3379, amending R2-ENGINE-3374 and R2-ENGINE-2807).

In runs of the EN original on mission 50 (original-written saves; every poke is a memory write standing in for a game event and is named here where it bears on the answer): at the ten direct calls of the array reader `L2.03129` the third argument is a caller-held array or a field of `[ebp-0x88]` and none passes the local Player's relation array (Medium: the body of `L2.03129` and the object at `[ebp-0x88]` are unread, a computed call is not excluded), and a poked relation byte reached the local relation word only at the next LOAD (R2-ENGINE-3420, R2-ENGINE-3421; amends R2-ENGINE-3051, R2-ENGINE-3117); the first recount after LOAD is called by the join `L2.02723`, its reset store visits only groups of Players with `+0x2c` nonzero (Medium: the computer flag), and the player's hero groups read active at every inventory after four LOADs and at four reads within 10 s of a health write that read 182 again within 5 s (R2-ENGINE-3422, R2-ENGINE-3423; amends R2-ENGINE-3320; see also R2-ENGINE-3154, R2-ENGINE-3156); a two-cell straight move cleared the route age at the order and at the first cell's end (R2-ENGINE-3425; amends R2-ENGINE-3322); one click on the cell of a druid made hostile by a memory write called the order-3 setter once with (hero, druid), the cursor state not read (R2-ENGINE-3426; amends R2-ENGINE-2974); the range producer returned `+0x12c` at all 300 first logged calls of one launch (12 units, 1.9 s), the four `+0x78` stores had 0 hits in six launches, and a caster in a poked state (health 10, `+0x44` 50, slot 0x17, relation byte) prepared spell 5, not cast, on a hostile hero 6 cells away 18 times in 8.4 s, with `+0x78` not read during that fight (R2-ENGINE-3427; amends R2-ENGINE-3325); the first flee call per hero after a Retreat restored by LOAD took the walk arm for the hero with a hostile made by a poke 6 cells away and went idle for heroes 11 and 12 cells away, while another launch walked for a hero with no hostile within 13 cells, so the list's filter and radius are unread (R2-ENGINE-3428; amends R2-ENGINE-3321); a druid whose slot 0x17 held a poked Heal object of cost 5 (no Teleport booked), with health 10 below `+0x44` 50 by writes and one hostile hero 6 cells away, took the spell arm's idle exit with 0 hits at the Teleport, self-cast, walk and cell-cast sites, and a booked Teleport is not observed (R2-ENGINE-3424, R2-ENGINE-3429; amends R2-ENGINE-3001); a druid made Heal-only by a book write, its group's programme byte written to 2 and then 19, prepared Heal on itself with no target read, and the case with a target is not run (R2-ENGINE-3430; amends R2-ENGINE-3009, R2-ENGINE-3118); key G called Guard A, `+0x38` read 44 for 300 and 10 for 10 in a launch log (Medium, not a committed table) and `+0x2d` read 49 and 14, which fit the first-member tick of R2-ENGINE-3008 without showing that it wrote them (R2-ENGINE-3431; amends R2-ENGINE-3007, R2-ENGINE-3008); both members of a programme-18 pair took one target in one 0.56 s sample, and in a second LOAD with one member dead a member stood 19 cells from the post beyond the radius while the group cells read in the launch log (Medium, not a committed table) read the living members' mean cell, with the cell the leash test reads not read and both members' health written 32 to 1000 (R2-ENGINE-3432; amends R2-ENGINE-3000, R2-ENGINE-3102). Not run: a re-pick after a failed route in a pocket, a guard target no route reaches, a full pickup ring, a second scroll while casting, an attack on a building, a scripted Guard with radius 0.

## Book element IDs, step cells, death at health 0 and teach scrolls in runs (additions, second set)

In runs of the EN original on original-written saves with memory writes: an element whose ID byte was poked to 3 was
cast on the target its own row picks and attached an Effect object of ID word 3, and an element of ID 16 poked to ID 21
was cast at hostiles (R2-ENGINE-3490, amending R2-ENGINE-3374 and R2-ENGINE-3245). `L2.15402` reads a dword through the
record that the table at L2.05912 gives for the cast ID and `L2.13578` a dword of the element's row (R2-ENGINE-3491,
amending R2-ENGINE-3379); the process ended at `L2.15410` after an ID byte was poked to 40. With the Agility poked to 1 a
click left the step counter at 1 of 256 for 56 s (the zero-vector state of R2-ENGINE-3106); at speed word 15 a one-cell
step changed the cell byte between counter 9 and 10 of 19 (R2-ENGINE-3492, amending R2-ENGINE-3377). A health word
poked to 0 ran no death in the 10 s before a cast reached it (R2-ENGINE-3493, amending R2-ENGINE-3206). A bag scroll
poked to a teach first Effect ran no item use when dropped on the mage's portrait (R2-ENGINE-3494, amending
R2-ENGINE-3112).

## Kill school, second scroll, cell hits, worn element, neutral area damage and a negative purse (additions)

Kill school (R2-ENGINE-3565, R2-ENGINE-3566, R2-ENGINE-3567, R2-ENGINE-3568): after the hit, the single-target carrier
(an owned caster, `L2.03453`(caster) zero, object byte +0x41 nonzero) and the area occupant (row not 14, the tests of
R2-ENGINE-985 steps 4 to 6 passed) store victim byte +0x48 = the spell id, overwriting the kind the resolver wrote
(amending R2-ENGINE-2533, R2-ENGINE-2534, R2-ENGINE-1826 and R2-ENGINE-1158); on the other branches the kind stays. A
mage's Lightning kill credits Sphere 3 (row 10) and a Blizzard kill Sphere 2 (row 7) (Medium in play); each hit's
payment is the damage object's call of slot +0x6c with the spell id, not the +0x48 store. A mage's blow pays skill 0,
which the award refuses; its kill reads Spells row k for the live element kind k, so kind 0 pays nothing, kinds 1 to 4
Sphere 1 and kind 5 Sphere 2. No instruction in the item code (L2.15650..L2.15651) and no base constructor stores
weapon bytes +0x69..+0x6b by displacement; eight other rows are unclassified, so a plain weapon's kind is what its
allocation leaves (Medium). RU L2.08633 and EN L2.05912 are each the immediate of 17 `mov ecx` instructions (14 before
the row getter); EN L2.08633 is not referenced. That it is the Spells table is Medium.

- Second game (EN): the death of a unit comes only at health -10 or less, where the award passes over owner and ally; so the kill of a companion or an ally pays the one noted last on him, that of a summoned creature nobody (R2-ENGINE-1158, High for this point).

Second scroll (R2-ENGINE-3569, amending R2-ENGINE-2976): EN, the target form installs the order 0xd setter as the cell
form installs 0xe. EN, each scroll read takes one scroll out and none returns (with no earlier spell at +0x64). EN, a
second read while walking to an out-of-reach target replaces the first cast and loses the first scroll; mana is
unchanged. EN, a second read during the wind-up waits; a third read before the first release makes the third spell
follow the first with mana charged, after the release with no mana; the second spell does not take effect when a third
read replaces its order before it starts (Medium).

Cell hits (R2-ENGINE-3570): the three EN cell getters return record entries +4 (kinds 1 and 2), +8 (kind 3, the
flier) and +0xc (the building). RU, Fire Ball damages the walker and the flier of one cell (Medium; the Fire Ball stage
is RU); a unit two cells wide is in entry +4 of each covered cell and is hit once per covered cell inside the square, at
damage divided by the size byte squared, / 4 for width 2 (Medium; the Fire Ball stage is RU).

Worn element (R2-ENGINE-3571): EN, an armour's fire element survives the armour's removal (Medium); changing the sword
stores 0 in the element slot for a weapon of parameter 5 below 10 and the dagger's equip copies its own bytes. EN, Unit
SAVE and LOAD move the 64-byte block +0xd4 raw. No read routine re-applies the worn items after LOAD (Unknown).

Neutral area damage (R2-ENGINE-3572, reading the copy of R2-ENGINE-1399): EN, Fire Ball's local copy carries the caster
and the block to the resolver; its F = 0 hook sets bit 0 of both relation bytes, and the occupant's later F = 1 hook
changes neither byte and does not increment victim command +0xac (Medium).

Negative purse (R2-ENGINE-3573, R2-ENGINE-3574): EN, the purse adder has no bound. EN, the shop buy (`cmp`, `jge`), the
hand gold drop (`jle`, `jle`) and the client buy response (`test`, `jge`) compare signed; at a purse of -100 a buy
priced 10 is refused by the client and would be refused by the server, and the hand drop is refused. EN, the Undo plaque
(page +0x150, Medium that it holds the purse) is drawn through `%d`.

## Planner slots in combat and a low-health Teleport caster beside dead hostiles (additions)

Planner slots in combat (R2-ENGINE-3585, amending R2-ENGINE-651, R2-ENGINE-1244, R2-ENGINE-1246, R2-ENGINE-1120 and
R2-ENGINE-2695): EN, one computer druid whose Mind (100), slots 5 and 0x1b with thresholds 0x4000 and 0x2000 and
relation bytes were set by memory writes, 4 or 5 cells from its target. Its top-level planner calls, all from the call
site `L2.15708` (placed in the Group mode-18 arm by a registry entry, not read), came every 16 ticks; the druid's group
programme and the planner's other callers were not observed. In each planner level both slots were drawn and the last
slot drawn below its threshold went to the special cast and the preparer; no cast routine probe ran. With no pick, a
Mind draw below 30 called the planner again on the same target and the outer level stored `+8` = 5 (byte `+8` was 8
before the store in 24 of 28 outer levels, 5 in 4); what the druid did after `+8` = 5 is Unknown. A draw of 30 or more
reached the book draw. The path to the store reads no distance to the target, so the same holds in melee reach (Medium;
not run). Medium that a creature whose Mind and slots come from the game's data does the same.

Teleport beside dead hostiles (R2-ENGINE-3586, amending R2-ENGINE-1440, R2-ENGINE-3424, R2-ENGINE-3429, R2-ENGINE-2690,
R2-ENGINE-2691 and R2-ENGINE-3001): EN, a computer druid with a Teleport object made by writes in slot 0x17, health 10
and `+0x44` 50 written, and, by a reading of two scans whose unit rows are not committed, only dead hostile units within
the list radius (10 cells if the byte is 5, Medium). The flee test was called once in each dead-hostile phase and
returned 0; the cause of the few calls is not read. The flee body and its Teleport exit were not reached. The druid
cast Heal on itself once when Heal was booked; "otherwise stood" is read from 0 hits at every probe, not observed. So
the corpses were not in the list the flee test counts. In a control with units made hostile by a write (the planner's
target was the druid itself in 45 of 47 calls; no living enemy of another owner in range) the flee test returned 1 and
the Teleport exit cast Teleport at a cell away from the druid. Medium for a druid at low health by the game's own
`+0x44`.

## Scroll reads during a cast and a worn fire Effect across SAVE and LOAD (additions)

Scroll reads during a cast (R2-ENGINE-3587, amending R2-ENGINE-3569, R2-ENGINE-2976 and R2-ENGINE-1261): EN, a mage
hero reading Scrolls of Stone Missile (a short cast) at a party member; the stack's count was set to 3 by a memory
write before each case; one spell and one target. Each read took one scroll out of the bag; none returned to the
stack. A cast starts in substate 0 of state 0xd, holds substate 5 for 8 ticks and is released on the next tick
(substate 7); the release cleared `+0x64` and `+0x68` for a cast fed by a parked scroll and kept `+0x64` for a book
cast. A second read before the first cast starts left one cast, with the second spell; the first scroll left the bag and
its pointer was overwritten; what became of the item is Medium. A read at the last tick of substate 5 of a scroll-fed
cast did not stop that cast; its release removed the scroll the read parked, and the read's spell then started with
`+0x68` = 0 and was charged (one event). A read after a release started its own cast after the recovery, uncharged.
Reads at earlier ticks of substate 5, during a book cast, two reads inside one wind-up, a long-cast spell and a hostile
target were not run (Unknown).

Worn fire Effect across SAVE and LOAD (R2-ENGINE-3588, amending R2-ENGINE-3571 and R2-ENGINE-2975): EN, a warrior with
a plain sword and a helm whose Effect was set by writes to key 44 (bytes 5 and 10). The helm's equip and its removal
each ran the key-44 arm and wrote the modifier slot 5, 10, 1; blows then carried kind 1 with 5 and 10, with the helm on
and after it came off. After sword to axe (bytes 0) the slot read 0, 0, 0 and blows carried kind 0; the removal and the
equip are not separated. After a SAVE and a LOAD of each state the slot and the blows were unchanged. In five LOADs no
key-44 Effect arm, equip or child start ran on the three heroes (the armour equip was probed at three of them only);
each LOAD equipped items on two other units. A worn robe whose Effect had been set to key 44 while worn stayed
unapplied through a SAVE and a LOAD. Other Effect keys, shield and second hand stay Unknown.

## Session counters, waypoint stage, map-build gate, counter +0xc710, withdraw message byte and Units word +0xe

- The EN server constructor stores Session `+0` = `+4` = 0; LOAD reads both from the save (a new server is Medium,
  R2-ENGINE-3090), so the world-pass and health phases continue from the saved values on that route (R2-ENGINE-3645;
  amends R2-ENGINE-1205 and R2-ENGINE-1209).
- EN displacement scan of `+0xbdea`..`+0xbdfd` (the census of R2-ENGINE-2194): session init and the unreferenced
  `L2.03210` have displacement stores of the stage byte `+0xbded` (a block copy and a pointer store without that
  displacement are not excluded); init and the order-0x18 planner store `+0xbdfc`. The setters of orders 0x18 and 0x19
  have no direct or dword reference in EN (Medium); whether a scene, a map record or a save gives a unit order 0x18 or
  0x19 is not read (Unknown) (R2-ENGINE-3646; amends R2-ENGINE-1896).
- Server `+0x174` is the constructor's 0 at a creator-built start, so the map-build gate skips no row there (Medium);
  LOAD restores the saved value (R2-ENGINE-3648; amends R2-ENGINE-2283 and R2-SESSION-068).
- Session `+0xc710`: base-register operands occur in three instructions per image, its only reader is its own increment;
  absolute, index and block-copy forms are not covered (Medium) (R2-ENGINE-3647).
- Byte `+4` of the type 0x46 withdraw message has no writer in the sender or the EN transport body; its value at receipt
  stays Unknown (R2-ENGINE-3649; amends R2-ENGINE-2026).
- The EN Units template loader clears word `+0xe` and fills the unit from the first matching row through the stat reader
  `L2.02669` (R2-ENGINE-777; R2-ENGINE-3650).

Hall documents (R2-ENGINE-5640, amending R2-ENGINE-2619): after start-up only LOAD puts rows in the document list; the picture adder and the array archive have no direct caller (Medium: a computed call is not excluded).

Hotkey cells (R2-ENGINE-5641, amending R2-SESSION-779): a campaign New Game neither clears nor loads the nine cells, so they are zero in a fresh process and keep the old bindings after a campaign in the same process (Medium, no run).

A building as target (R2-ENGINE-5642, amending R2-ENGINE-2980): a click in the main view gives no attack order on it, but a minimap click in view mode 1 or 6 on its own cell does, with no class test. Structure kinds 0x21 and 0x25 behave the same.

The attack score sees a building only after the player's minimap click; script operands name units (R2-ENGINE-5642, amending R2-ENGINE-3326; Medium).

Unit class 0x18 is typeID 24 of 15 Humans rows. The order 0x18 planner counts such a unit when it has found a target; the unit pointer it keeps has no reader (R2-ENGINE-5643, amending R2-ENGINE-1896; Medium).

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

## Collect re-search, action 6 reach, HP application arms, invisible filter list, unit list, +0x204, cell event 0x17 bytes and the mana bit

- After a take under order 0x1a the prepared-0xc handler stores state 0 and prepared 0 one call after state 2 (RU read,
  EN masked-equal); the EN executor path with prepared 0 and block `+0x98` = 0 starts no search, and the next search is
  the selector's order-0x1a planner at its next run (group pass; the EN gate is not read; Medium) (R2-ENGINE-3745;
  amends R2-ENGINE-1931).
- Script action 6 calls group methods for p0 1, 2, 3, 4, 5, 10, 11, 14, 15, 17 and 18; the 46 campaign maps per root
  use 1, 3, 4, 5, 10, 11, 14 and 15, loose maps add 2 and 17, none uses 18; action 27 occurs in no campaign script
  (loose maps not counted) and has no switch (R2-ENGINE-3746).
- The EN HP application selects the unit strike by target virtual `+0x2c`, else the structure strike `L2.13737` by
  virtual `+0x34`, else a log; both call `L2.06211` (the unit strike's use is R2-ENGINE-2210's); the RU refusal's
  attacker test is `+0x4c` value 4 (R2-ENGINE-3747, R2-ENGINE-900; amends R2-ENGINE-1125).
- Unit `+0x70` is the list of the last owner attach (a Group for a group join), 0 after a release; the EN invisible
  filter passes it unchecked to the head read, which reads address 4 for 0 (a handler above is not excluded; Medium)
  (R2-ENGINE-3748; amends R2-ENGINE-1879).
- The world pass's slot-5 restoration walks the list at `this+4`, not `[L2.05006]`, the cap pass's list; the kill walker
  removes a unit at state 0x10 from the registry; the identity of `this+4` is Medium (R2-ENGINE-3749, R2-ENGINE-772,
  R2-ENGINE-830; amends R2-ENGINE-3109).
- Unit `+0x204` stores: 15 dword stores in the displacement scan, 4 the Unit's (constructor 0, transfer of actions 19
  and 22 1, LOAD, copy), 11 in routines not read as the Unit's; no store starts at `+0x201..+0x203` (R2-ENGINE-3750;
  amends R2-ENGINE-2755).
- For a cell event 0x17 no read in the 40 after-call windows or the terrain listing takes `+0x35` or `+0x36..+0x37`;
  the writer's direct callers are `L2.06973` and `L2.06981` (R2-ENGINE-3751; amends R2-ENGINE-1777).
- Value 4 of unit `+0x4c` is stored at `L2.05363` for a unit whose `+0x140` is 0 and whose mana word `+0x9c` is nonzero
  (stage `L2.02687`, extents Medium); LOAD restores the saved byte (R2-ENGINE-3752; amends R2-ENGINE-905).

## Trap cell of map 53 and other divergence answers (additions)

- The one action-25 node of `53.alm` (144 x 144, one file in both roots) writes its event on cell (15, 121). That cell is outside the 8-cell ring, its type-1 bit 0x2000 and 0x200 tests are clear, its type-3 byte is 0 and its tile class is 5, and no type-4 element lies within 8 cells, so the build's stores skip it and plane-two bit 0 is clear after the build (Medium: R2-ENGINE-3243 leaves the code after the copy unread and R2-ENGINE-1214 leaves 4 terrain routines unread); that it is still clear when the trigger fires is also Medium (R2-ENGINE-3705).

- A hire that joins the owner list is placed by party placement when the join flag is set (Medium for a campaign hire; the flag in a campaign is unread); Fire is from older claims (R2-ENGINE-3706).

- Command words +0x40 and +0x44 are written through +0x1c4 in 19 EN stores: the class table at template load, the two withdraw-message setters (v = 0, 10 or 30) and the map arm that halves +0x44; the stat reader fills both through a cursor call; no order setter is among them (EN setters unread; Medium) (R2-ENGINE-3707).

- Session +0x74: the creator is called with 2 at both campaign starts, 0 at host start and restart, and app +0x5d8 at one more site; init's store +0x74 = (mode < 2) and the map build's (type-0 dword 0x84 > 1) are older claims' (Medium); the callers of L2.00283 are unread (R2-ENGINE-3708).

- A unit raised by Animate Dead: the arm tail stores no timer, caster field or summon key (the calls are unread); the Unit class award slots +0x68 and +0x6c return at once, so a creature's kill of it pays no experience (Medium); of 27 calls through [reg+0x64], 3 are classified; the victory transition detaches it by class (older claims) (R2-ENGINE-3709).

- After Animate Dead places its unit the EN arm sets +0x1a0 = 1, then calls L2.04536 (id), sets the owner, lists, Group, recount and a send call L2.01056 with mask 0xa31fffff (bodies unread); the corpse's health -10001 and mask-1 send are older claims' (RU), not read in EN (R2-ENGINE-3710).

- A building caster leaves the caster list (Session +0x7c, +0x10) by the structure resolver (a blow or Blizzard on its building) or, among the direct calls found, when the whole list is drained: the victory world clear, and L2.15974 (whose callers are shutdown and the container destructor by registry name); its built Unit casts at most once, with mana 0 and no cooldown (R2-ENGINE-1561, 1740, 1562; Medium) (R2-ENGINE-3711).

- The two type-54 effects of a Teleport release take keys k and k + 1 of client +0xa24 in the 17-bucket effect map; the render draws all effects in bucket order, each chain newest first, after the grid +0x8c units, so, for a person of vtable L2.03340 in state below 2, they are drawn over it (Medium: slot +0x38 call unread, hero's vtable unread) (R2-ENGINE-3712).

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

Second-game multiplayer screen controls. An enabled base button requests sound entry 2 at the mouse press and none at
the release or on Enter or its hotkey; a button with bit 1 clear requests no sound and posts nothing on press, release
or the Enter and hotkey arms; its painter calls the remap `L2.03082` with 3 over its rectangle (Medium that this darkens
it), and the caption takes the other colour in the arm where +0x64 is 0 (R2-ENGINE-3933). On the Inn right panel (EN;
RU Medium), pressing Exit requests `SFX\Out.wav`; outside campaign mode (Medium), releasing About quest requests
`SFX\Talk.wav` when offers or rewards are listed; Get has no direct call of the play routine (R2-ENGINE-3930). Once
drawn (page +0x110 nonzero), a plaque's picture and caption style change only with press and hover; the caption text
depends on the page state (R2-ENGINE-3931). On panel +0x78 of the EN character page (the multiplayer page: Medium),
the presses of Accept, Delete and Cancel request Click_Ok, Delete and Undo, Rename's release requests Rename, and its
painter compares no row (R2-ENGINE-3932). The EN builders `L2.16933`, `L2.16934` and `L2.16935` create base buttons
with the listed commands; child 0xa of view `L2.08707` is disabled while its +0x68 is 0, and which screens and buttons
the owner's names denote is Unknown (R2-ENGINE-3934). These claims amend R2-ENGINE-246, R2-ENGINE-1304,
R2-ENGINE-1306, R2-ENGINE-1844, R2-ENGINE-1845 [mode names partially retracted, R2-ENGINE-5220 and R2-ENGINE-5288], R2-ENGINE-1852 and R2-ENGINE-2759.

Divergence reads, fresh pass 3 (EN unless named). A save holding order 0x17 under programme 0x13 resumes that route
after LOAD by the bodies read (R2-ENGINE-4083, Medium). Outpost and Inn slot 2 reaches Building Serialize only: their
own words are not written by these serializer bodies; the Outpost half repeats R2-SESSION-635 (R2-ENGINE-4086). Base
word +0x18 holds player bits, tested and set by three base methods and zeroed at LOAD (R2-ENGINE-4087). A unit saved
in recovery resumes its count after LOAD and ends it at the r-th actor step (R2-ENGINE-4089, Medium). Human 'Igles' of
`game0057.sav` takes Humans element 5 for +0x3c after LOAD (R2-ENGINE-4091, Medium).

Guard setters, command +0x16 stores, effect children, order 12, death sack and shop leave (EN). The Guard A and
Guard B setters call `L2.00441` on each member and store programme 1 or 0x12, the centre and the radius bytes; the
constructors leave a scriptless map unit at programme 0 and post 0; the first later writer is Unknown, and saved
mission-10 files hold programme 18 and a nonzero post (R2-ENGINE-4100, Medium). Among the byte and word stores over
command word +0x16 the constructor's 0xffdc is the one command write read; `L2.17490` stays a candidate because it is
the same word-register store as the RU stamp and its routine is unread; `L2.17509`, `L2.17510`, `L2.17511` and
`L2.17512` are stores of an unidentified local object and are not excluded; `L2.17505` and `L2.17507` are
constructors of other objects; `L2.17513` and `L2.17514` change stack bytes; 605 dword rows at +0x14, 414 of them
stores, are not classified (R2-ENGINE-4101). When the decremented countdown is 0 or below, a loaded transport with a
null first child hands its second child to the effect list with no null test, and the point apply calls its payload
and target with no null test (R2-ENGINE-4102, Medium for play; whether a loaded nested reference can be null is
Unknown, `L2.03455` unread; amends R2-ENGINE-660). Unit +0x50 = 12 has one immediate store, in `L2.02686`, reached
from the stand-down, the programme-3 setter and the call site `L2.13067`; the party placement at the mission entry writes the 12 of the new game's
hero (R2-ENGINE-5850); Player +0x10 comes from the join (R2-ENGINE-4103). A dying EN hero's sack takes the
carried items, +0x78 and +0x74 when present, Human slots 1 to 12 and the rolled item when the roll applies, in that
order, and a sack of 1024 or more items takes no bag (R2-ENGINE-4104; Medium; the RU order carried to EN by masked
equality). A won mission's transition runs the shop's deal leave `L2.00830`, which removes the hero's deal from the
shop's list and calls its virtual +4 with 1, without the undo (Medium); what that call does to items is Unknown
(R2-ENGINE-4105; amends R2-ENGINE-1590 and R2-ENGINE-2339).

## Pick-up centre cell in EN (additions)

The EN pick-up ring search tests the centre cell with the record test alone and each ring cell with the footprint test
of R2-ENGINE-3011 as well (R2-ENGINE-4065).

## Skill lookup past the table, Curse mark 64 and the pack count (additions)

The skill lookup reads T(1..149) and then the dword past the table, which no store in the absolute-reference census
writes and which lies in zero-filled `.data`: experience at or above T(149) gives the value T(149) (R2-ENGINE-4133;
Medium: no indexed store searched). A Curse Effect (mark 64, flag 1) reaches attach through PointEffect when the tick
reaches it, so the 0x88 message carries mark 64; the RU helpers of marks 56, 60 and 64 have the EN shape (R2-ENGINE-4135;
Medium that slot +0x3c is attach and for the RU figures). The pack's 1024 limit counts list nodes, one per item object
(RU read, EN getter Medium); at the limit the giver's items stay in its old pack, which no field read holds
(R2-ENGINE-4137).

## Movement and path additions

Closed cells. For a kind-2 mover (mask 0x44), cells of plane value 5 (type-3 scenery) and building cells whose `+0x64`
bit is set are closed in both route planes; plane two rests on the copy of R2-ENGINE-3243 (Medium). A LOAD takes
scenery cells from the scenario map and building cells from the saved bytes; RU `R2.0171` equals EN after masking. A
standing Wall of Earth ORs 5 into both planes and is saved with them (R2-ENGINE-4390, High / Medium; R2-ENGINE-3955).

Mask setter. The mask byte is set from the unit by the setter EN `L2.04909` / RU `L2.04908`. A byte scan of every
executable section finds 2 rel32 calls in EN and 3 in RU, no jump and no dword. Only RU calls it in the unit copy
`L2.00106`. The EN copy replaces the block at `+0x1c0` (R2-ENGINE-1174), whose constructor stores 0x41
(R2-ENGINE-809), and no setter call follows in the copy. RU `L2.18396` is a byte-scan row with no listing
(R2-ENGINE-4401, High / Medium / Unknown; it narrows the setter of R2-ENGINE-809 and amends R2-ENGINE-1174).

Local route. When an unobstructed step arrives at the next cell's centre, the whole local list is emptied, so no
further cell of it is reused. A step that was not taken is reused while route age `+0x78` is at most 32
(R2-ENGINE-4391, High / Medium; the EN list clear is Medium).

Route notice. A failed full search sends code 1 (message 0x92, to every client) when the stand-in is 2 or more cells
from a goal cell without a building entry, or 3 or more from one with an entry (R2-ENGINE-4392, High / Medium / Unknown;
it narrows R2-ENGINE-2316). In both clients text 0x81 is shown only when the flag is nonzero; the flag's one store
follows the `-trace` substring test, and a store through a computed pointer is not excluded (R2-ENGINE-4399,
High / Medium). Whether the player sees or hears anything else is Unknown.

Terrain cost. In EN and RU `allods2.exe`, step-cost bytes come from `data/map.reg` through ten getter reads with
compiled per-key defaults. No map field carries a cost in the readers found (Medium). A missing key gives its default,
and tile class 0xff gives 255. `a2server.exe` is unread, and tile groups 13..15 are Unknown (R2-ENGINE-4393,
High / Medium / Unknown).

Waiting. EN wait decision `L2.08468`:
- An occupant with health 1 or more is tested for the cell centre (`L2.00491`).
- A centred occupant with command byte 1 or 4 holds the requester, unless the requester's command `+0xa` is that cell.
- An occupant off the centre holds the requester, unless the requester's block `+6` is that cell.

(R2-ENGINE-4394, High / Medium; it narrows R2-ENGINE-1762.)

Zero cost. Kind 1's step divisor is ((t + t') & 0xff) >> 1. A zero divisor (the byte sum t + t' is 0 or 1; terms 1
and 1 give divisor 1) is replaced by 8 before the signed division, and the speed is clamped to 1..63, so no zero
divisor reaches the division. The step takes at least 5 advances (Medium) (R2-ENGINE-4395, High / Medium).

Fog between refreshes. The unit update calls the stamp-if-moved slot `+0x44` on its idle path and at its stepping
tail. No direct branch leaves the path and no `ret` lies inside; the two switches' targets are not followed one by one
(Medium). A unit is stamped on a pass where both pixel offsets stand at a cell centre and its cell differs from that of
its last stamp; whether a walking unit's offsets equal 0x10 on a pass is Unknown (R2-ENGINE-4396,
High / Medium / Unknown; R2-ENGINE-4398, High / Medium / Unknown; they narrow R2-ENGINE-643).

Pickup. With several party members selected, the EN P arm `L2.14053` and click arm `L2.14050` give the order (0x1a
from P, order 2 from the click) only to the last listed id's unit. It searches rings around its own cell, and if it
finds no sack it stands (order 0xc). The other found units join the Group (`L2.04535`, `L2.01842` unread) and get no
order from these arms; other callers of the setter are not censused (R2-ENGINE-4397, High / Medium / Unknown;
R2-ENGINE-4400, High / Medium for RU).

## Save tail, character-file server handling, Hall rows, casters, Selection scalars and hotkey cells (additions)

Document markers: LOAD reads both 0xBADFACE1 dwords into one local and compares neither, then reads the 400-byte
trailer, in the load arms of the three routines read (EN and RU `allods2.exe`, RU `a2server.exe`) (R2-SESSION-774,
amending R2-SESSION-018). Hall rows (EN): the row array's size setter leaves exactly the requested count, keeping the
rows below the old size, so, with R2-SESSION-663 (Medium), a LOAD leaves the file's rows; by direct references in EN and
RU `allods2.exe` no second adder caller is found (R2-SESSION-666, Medium); the RU `a2server.exe` adder-shaped entry has
an unread caller (R2-ENGINE-4200, amending R2-ENGINE-2567, R2-ENGINE-2620, R2-SESSION-663 and R2-SESSION-666). Casters
(EN): the third append site is the read arm of a dword-list serializer reached only through its table slot, and the
script compiler makes no direct call of the append, so an empty saved caster list stays empty on the paths read; which
list the serializer's class is stays Medium (R2-ENGINE-4201, amending R2-ENGINE-2565). Selection: a single REG scalar
gives one word, the low byte of its value, so a scalar v selects the object keyed v & 0xff; other types reach a throw
(R2-ENGINE-4202, amending R2-ENGINE-3420 and R2-ENGINE-614). Hotkey cells (EN): built by the list object constructor,
whose callers are not scanned; in the displacement census no New Game, mission start or town entry routine writes them;
that a binding persists across missions and towns until a LOAD, a section-C character load or a key assignment is
Medium (R2-SESSION-779, amending R2-SESSION-598 and R2-SESSION-662).

Server character files: the RU `a2server.exe` own-file loader, with no caller found, returns 0 above 0xffff bytes; the EN
in-process server reads the whole file into the record with no compare, and its loader copies a dword length
(R2-SESSION-775, amending R2-ENGINE-2631; the next object starts 65,538 bytes after the payload, R2-ENGINE-5612). EN `allods2.exe` keeps a lock file `chr\<name>\lockflag`; no lock field
is read in the loaders read. The EN own-file join refuses while the file exists and writes it after the load attempt,
even when the character file failed to open; the disconnect pass deletes it for each player it removes; the map-load
clear deletes it when its first line equals a string whose content is unread; the RU `a2server.exe` loader tests none
(R2-SESSION-776, amending R2-ENGINE-2630 and R2-SESSION-671). A+0x2f bit 0 (EN) has two readers in a bit-0 load census,
the join submit (set: statistics packet 0x48, which carries no file items; clear: upload) and the Esc write; the EN
server loader does not read it (R2-SESSION-777, amending R2-SESSION-514; Medium). The character list's owner key app
+0x3d8 (EN) is, by the store in the client handler (R2-ENGINE-5231), the dword of message 0xe, or 0 by two other stores; the
message's dword comes from a zero-fill global with no direct store (R2-SESSION-778, amending R2-ENGINE-1840 and
R2-ENGINE-2794; Medium for the value 0).

Each entry of the cell record table is saved as its key and 60 raw bytes, so the cell event at record +0x34..+0x39 is
saved and loaded with it (R2-ENGINE-5104, High / Medium; amends R2-ENGINE-3751).

## Map Inn quests are not saved (additions)

No quest entry is written, whether open, finished or failed, and no Inn offer. The quest classes keep the empty Serialize, the
Inn writes only the Building fields, and the document serializer names no quest helper (virtual calls Medium). A paid reward is
part of the saved Player and units (Medium). What a LOAD does to the entries of the running program is Unknown. A hosted world can
be written by the type-7 record; its quests are not in the file (R2-ENGINE-5193, High / Medium / Unknown).

Hall fields (EN and RU). Hall +8, the multiplier of the final score, counts deaths: the client adds 1 when a unit whose owner
has relation bit 0 (hostile, Medium) goes from corpse kind below 2 to 2..4; the killer is not tested. Hall +4 adds the session ticks / 16 of each won
mission. New Game, startup and the main menu clear both and a LOAD stores the saved pair; Hall +0 takes the argument of its own setter (R2-ENGINE-5432,
High / Medium; amends R2-ENGINE-775 and R2-ENGINE-1067). In an EN run the total grew by 1 per kill, SAVE
stored it, and a LOAD with corpses ended at the saved total (R2-ENGINE-5522, High / Medium). Session +0x74, the gate of the cheat words, is stored by init from
the mode and then by the map build of a fresh start from the map header (dword 0x84 above 1), so after a fresh start the
header decides it; a campaign LOAD builds no map and keeps init's store (R2-ENGINE-5434, High / Medium; amends
R2-ENGINE-296 and R2-ENGINE-3708).

## Field writers, first orders and the tail (additions)

EN `allods2.exe`, static reads; save values are from 25 files the original wrote, in three sets.

| Subject | Result | Claim |
|---|---|---|
| Command +0x14 and +0x71 at a campaign's first mission save | +0x14 is stored by the group's first order in the map build: unit byte +0x12c, or the range of a payable chosen spell. +0x71 is 1 or the template row's byte. Town saves can hold +0x14 = 0 (High / Medium) | R2-ENGINE-5221 |
| Building footprint | LOAD keeps the file's footprint and calls no map pass (High / Medium; amends R2-ENGINE-1221 and R2-ENGINE-2395) | R2-ENGINE-5222 |
| Inn offer counter +0xd8 | not saved, 0 after LOAD (Medium for writes through an index or a block copy, R2-ENGINE-5772); Session +4, saved, sets the tick of the first building pass (High / Medium) | R2-ENGINE-5676 |
| Middle flag byte of the packed unit dword | 1 for a unit given away by action 19; LOAD stores +0x204 = 1 (High / Medium; amends R2-ENGINE-3750) | R2-ENGINE-5223 |
| Non-Human +0xa0 | the template's value, then +0x9c times owner +0xa5c / 100 at a recompute: 300 becomes 285 (High for the code, Medium for 95 percent in play) | R2-ENGINE-5224 |
| Non-Human bag insert index | 0x7fff; three player-message arms can store another value (Medium that no other store exists) | R2-ENGINE-5224 |
| Named Token, Unit and Player words | writer table; the constructor's 95 is the only Player +0xa5c value a found writer gives, Token +0x18 is 0 after LOAD, and a map unit's id is its map number plus 0x6000 (High / Medium) | R2-ENGINE-5227 |
| Queued nested point | acts in the transport's tick when a later member follows the transport, else on the next tick (High / Medium; amends R2-ENGINE-660 and R2-ENGINE-2752) | R2-ENGINE-5228 |
| Session bytes 5048..5447 | clear and archive only in three programs; zero in the 14 mission saves of the three sets (High / Medium; amends R2-ENGINE-760 and R2-SESSION-560) | R2-ENGINE-5229 |
| Town tail | Hall rows and two score totals; open places with a map rectangle and the current index; hotkey cells F4..F12 (High / Medium) | R2-ENGINE-5230 |

The application mode word +0x5d8 is 0 for a joined client, 1 for a host, 2 for the campaign and 3 for a server-only
process. — R2-ENGINE-5220, correcting the partially retracted R2-ENGINE-1845 and R2-ENGINE-1846


## Second-game saves set 3 (additions)

- Global map (EN, RU). No party point was found in the file (Medium). An opening through arm 0x41d, or through 0x42d with a type-2
  record, sets it from the current record; a 0x42d opening with another record type shows the point the process already held. Between openings the end
  of a travel changes it. A start point on no node leaves the route search with an unset index (R2-ENGINE-5340, amending R2-SESSION-177,
  R2-SESSION-185 and R2-ENGINE-433).
- Area cells (EN, RU). LOAD points every area slot of a cell entry to the loaded area. In game0026 63 cells hold a Darkness slot: 52 and 11 for two
  areas, none for the third. The cost plane is not saved; LOAD leaves the map build's value, without the factor 4 of a cloud cell, until
  the cell's first refresh (Medium) (R2-ENGINE-5341, amending R2-ENGINE-759 and R2-ENGINE-2752).
- Building word (EN, RU). Entry `+0xc` that matches no saved object stays and is used as an object at the cell's first refresh (R2-ENGINE-5342,
  amending R2-ENGINE-676).
- Cell key (EN, RU). The refresh works on the cell that entry `+0x3a` names. No path to the outcome detector was found in either client
  (R2-ENGINE-5343, amending R2-ENGINE-628, R2-ENGINE-673 and R2-ENGINE-2131).
- Clock (EN, RU). Session `+4` is saved and restored. The scheduler's own counter is 0 after LOAD, and the period is 1000/v ms by Speed, 125 to 31
  (R2-ENGINE-5344, amending R2-ENGINE-1114 and R2-ENGINE-1182).
- Session timer (EN, RU). Each turn divides by the saved divisor (Session `+0x28`); the saved frequency (Session `+0x18`) is not read. The result is
  statistics only (R2-ENGINE-5345, amending R2-ENGINE-760).
- Load and speed (EN, RU). Load is `+0x8e` plus half the bag value, or 0x7d00 from 0xfa00 up; capacity is 10 x Strength + 1 (R2-ENGINE-5346, amending
  R2-ENGINE-1830).
- Held marks (EN, RU). LOAD clears unit `+0x18` and the entry sends the held Effects again, so the marks return at a new phase, Shield 15 of 90 and Bless
  0 of 5 (Medium) (R2-ENGINE-5347, amending R2-SESSION-274, R2-ENGINE-693 and R2-ENGINE-694).
- Facings (EN, RU). The party's saved facing 0 comes from the movement block that placement builds (R2-ENGINE-5348, amending R2-SESSION-363, R2-ENGINE-961 and
  R2-ENGINE-4892).
- Spell range (EN, RU). The saved range byte stands until the next recompute, skill raise or cast of that spell (R2-ENGINE-5349, amending R2-ENGINE-602 and
  R2-ENGINE-3086).
- Save folder (EN, RU). The folder is the registry value INSTALLDIR if it reads and exists, else the start directory (R2-ENGINE-5350, amending
  R2-ENGINE-2791 and R2-ENGINE-2635).
- Save page (EN, RU). A name equal to a listed label, byte for byte, overwrites the first such save; another name overwrites the selected row's file, or makes a
  new one on the Empty Slot row (R2-ENGINE-5351, amending R2-ENGINE-440 and R2-ENGINE-2805).

## Blocks, clocks and marks across LOAD

**Tail.** In mode 2, the campaign, the save driver writes after the document the 256-byte label, the REG store, the pairs, the
scenario block and nine cells. The scenario block is the 4096-byte bank, the 320-byte shop table, the place count, the place
records and the index of the current place in that list. The town reader skips the label and reads the rest. The town reader
takes no action on the saved `InBattle` (it was used earlier to choose the town path) and `SpellBook/IsOpen`, and does not ask for
`Inventory/IsOpen` and `SpellBook/Shortcuts` (R2-ENGINE-5401, High / Medium).

**Animation.** No block holds an ambient animation clock. The map view's count +0xa88 starts at 0 when the program starts
(Medium) and grows by 1 per client tick, so the first frame after LOAD continues the running count (Medium). An animated structure
built after LOAD starts at step 0 (R2-ENGINE-5402, High / Medium).

**Unit effects.** The unit's list at +0x20 is stored and read back whole, with the remaining time of each Effect; that no later
step of LOAD drops one is Medium. Eight original mission saves hold Effects of rows 27, 21 and 14 on the party's Humans. By the
code the transition after a victory ends all of them, and none of the 11 town saves read holds one (R2-ENGINE-5404, High / Medium).

**Area effects.** Three saves hold 30 unfinished AreaEffect records, all of row 14: 3 in an owner's save, 27 in two saves of a game that
the engine had started. No save read here holds a Blizzard. By the code a loaded Blizzard with countdown c pulses on tick c + 1,
then on every third tick for the pulses left, at newly drawn places (Medium) (R2-ENGINE-5407, High / Medium / Unknown; amends
R2-SESSION-161).
An EN run saved a Blizzard after 7 of its 32 pulses; the one loaded in the same process went on with count 7 and made the other 25; a new process was not run (R2-ENGINE-5526, High / Medium).

**Groups.** Group +0x1c is stored and read back. The constructor does not set it, and no store was found after 12 of its 15 calls,
those that make the party's Groups among them. Its value in a party Group is leftover memory (Medium) and stays with the object from
mission to town (R2-ENGINE-5406, High / Medium; amends R2-SESSION-322).

**Generator and minimap.** No block holds the random generator's state. A town LOAD leaves it seeded from timeGetTime; a mission LOAD
seeds it again with time(0), in whole seconds, when it makes the AI machine (Medium). The minimap painter draws no mark for a ground
sack (R2-ENGINE-5408, High / Medium).

**Building raw block.** The 22 bytes are object +0x4a..+0x5f. The constructors clear them, and every Building and Pointer record read here
holds zeros. No other store was found in the vtable-slot routines, constructors and destructors of the five Building classes; stores
elsewhere are not typed (R2-ENGINE-5409, High / Medium).

**Timed deliveries.** The start value of a timed inn delivery is not saved (Medium) (R2-ENGINE-5405, High / Medium / Unknown).

## Second-game saves set 2 (additions)

- Preference block at LOAD (EN). A mission LOAD ends with the application's automatic-casting value in `+0x20`: the mission entry
  sends it after the archive is read and one session tick drains the queue (delivery Medium). A town LOAD has no direct send
  (Medium), so the saved byte stays (R2-ENGINE-5280, amending R2-SESSION-164, R2-SESSION-562 and R2-SESSION-600). `+0x1f` is written by the Game Options radio
  "Formation Mode": Off, Auto, On give 0, 2, 1. The entry sends it before it restores the saved Formation, so the server byte follows the
  client's older value (R2-ENGINE-5286, amending R2-ENGINE-2022). The radio's title is `dialogs.txt` row 0x3a, its hover text row 0x3b (R2-ENGINE-5730).
- Light after a mission LOAD (EN). The map message sets the light for the saved minute with the time flow option in force before the LOAD.
  The saved option is read afterwards and first acts at a later 20-minute step (R2-ENGINE-5749, High / Medium).
- Campaign saves (EN). Mission entry not made by a LOAD saves `game9999.sav` in the mission; each town screen saves `game9998.sav` in
  the town before it leaves (R2-ENGINE-5281, amending R2-ENGINE-271).
- File tail by mode word (EN). Mode 2 has label, REG, pairs, Scenario and nine cells, in a mission and in a town. A multiplayer
  server's file has only a 256-byte label "Server Multiplayer save file." after the document. Modes 1 and 3 start such a server, mode 0 starts none; whether
  the save message reaches the server in mode 3 is Unknown (R2-ENGINE-5288).
- Unit record (EN). `+0x58` is the strike substate, `+0x5c` the strike or cast target, `+0x48` the credited spell; death leaves all three
  (R2-ENGINE-5282, amending R2-SESSION-341).
- References (EN). A killed target is kept in the dead list and resolves at LOAD. With no record in the file, unit `+0x40`, `+0x44`, `+0x5c`,
  `+0x64`, `+0x68` become 0 and the seven command references keep the old address; in play the group target routines store 0 in command `+0x20` (R2-ENGINE-5293, amending R2-ENGINE-2392).
- Item quantity (EN). The document stores it as a 16-bit word with no limit at 15 (R2-ENGINE-5287).
- Extra list (EN, RU). Every element must be a VirtualCaster; another class ends in an archive error (R2-ENGINE-5290, amending R2-ENGINE-2394).
- Session `+0xa4c` (EN, RU). It rises by 1 per 16 session ticks, at tick counter mod 16 = 6 (R2-ENGINE-5291, amending R2-ENGINE-760 and
  R2-ENGINE-1988).
- Pointer `+0x6c` (EN, RU). No writer was found after the type-4 pass and the archive read (R2-ENGINE-5284, amending R2-ENGINE-2396).
- View and clock at a mission LOAD (EN). The view starts at the saved View X/Y, Y lowered to its bound by an open panel's layout; the
  clock restarts at sub-tick 0 (first frame Medium). Message 0x408 forces a redraw of three child views (R2-ENGINE-5283, amending
  R2-ENGINE-621, R2-ENGINE-667 and R2-ENGINE-668).
- Town LOAD and identity (EN). A town file runs the town restore, then the routine that shows the town the scenario DLL names. A refused magic
  or version is ignored by the caller; the gate after it is the client's join (R2-ENGINE-5292, amending R2-ENGINE-723).
- Neighbours (EN). The map choice view has 13 children (R2-ENGINE-5289, amending R2-ENGINE-1846 [routine names partially retracted, R2-ENGINE-5220]). The character file's timed writes are dropped
  within 15 s of the last write and not made up later; the writer returns unless Session `+0x74` is not 0 and `+0x1a8` is 0 (R2-ENGINE-5285, amending R2-ENGINE-3729).

## Preference block in original saves (additions)

All 25 distinct original saves read (none known as RU, R2-SESSION-320) carry the 36-byte block of each Player. For Player 0 byte `+0x1f` is 2; byte `+0x20` is 0xff in the 5 town saves
before the first mission and 0x19 in the 14 mission saves and the 6 later town saves (R2-ENGINE-5506, High / Medium; amends R2-SESSION-600).

- Second game: the RU hit hook and its server twin have five call sites with equal tests: resolver and area record need both owners and a session gate, point effect and Drain Life only owners, the Prismatic list nothing; the EN resolver site has no session gate (R2-ENGINE-5611, High / Medium, amending R2-ENGINE-845).
- Second game: a hosting client (EN; Medium for the RU record) reads its own character file with no length compare: past 65,538 bytes it overwrites a text array, past 66,082 the connection object; in play the EN server then ends by a fault (R2-ENGINE-5612, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).
- Second game: a client that is removed by record 0x97 or loses its link closes its windows, ends the mission and opens the session window of its transport; no page tells why (Medium). The RU server has the arm of the Multiplayer Church (R2-ENGINE-5613, High / Medium, amending R2-ENGINE-5436 and R2-ENGINE-1913).
- Second game: Message 0x46 writes no unit health in EN, RU or the RU server (Medium for deeper callees): sub-codes 1 to 4 set retreat thresholds, formation, a player byte and a unit byte, and 0x80 is a diagnostic in EN only (R2-ENGINE-5618, High / Medium, amending R2-ENGINE-1499).
- Second game: a walking client unit moves on every update and lands on the next cell's centre on the last; its projected offsets are those of the last projection, so the centre test passes one update after a frame that showed it there (Medium for the frame order) (R2-ENGINE-5619, High / Medium, amending R2-ENGINE-4398).
- Second game: no direct branch or stored address in the RU server reaches its own-file loader (that it never runs is Medium); a hero comes in the join record, and a bad one is refused with code 5 (R2-ENGINE-5620, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).

A strike that casts the weapon's spell for a unit without bit 4 calls the spell's apply, not the cast routine; that no cast message is sent is Medium (R2-ENGINE-5712, High / Medium, amending R2-ENGINE-901).
Equipping any weapon with a tag-41 effect, a hire's row weapon too, builds the Spell and stores it in Weapon +0x84 (R2-ENGINE-5709, High, amending R2-ENGINE-906).
After LOAD Weapon +0x84 holds the Spell that was saved, or 0 when none was; LOAD builds none from a tag-41 effect (R2-ENGINE-5714, High / Medium, amending R2-ENGINE-906).
Casting buildings walk the world unit list from its head, in the order units were placed, and draw one of the units in range at random (R2-ENGINE-5720, High / Medium, amending R2-ENGINE-1560).
The click pickup order carries the first shown cell of the hero's strip; the server stores it as the bag's insert index +0x1c and inserts picked-up items there, while equal stackables merge (R2-ENGINE-5705, High / Medium, amending R2-ENGINE-2977 and R2-ENGINE-5524).

- Second game: a cell refuses a sack when bit 0 of plane two is set: blocking building cells, statics, impassable tiles and water, the map's border and a Wall of Earth (Medium: no other setter was found); a unit does not refuse it (R2-ENGINE-5769, High / Medium, amending R2-ENGINE-2910).
- Second game: no step of a LOAD was found to write the inn's offer counter after the constructor's 0 (Medium) (R2-ENGINE-5772, High / Medium, amending R2-ENGINE-5676).
- Second game: a weapon spell of a fighter's strike sends no cast record and has no cast sound; as a spell only an area picture sounds (513 for Fire Ball; Medium) (R2-ENGINE-5774, High / Medium, amending R2-ENGINE-901).
- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).
- Second game: the damage of every area spell with damage (Fire Ball, Wall of Fire, Blizzard, Acid Stream) reaches the blow resolver and its hook with the caster; the area routine then calls the hook a second time (R2-ENGINE-5777, High / Medium, amending R2-ENGINE-2534).
- Second game: a message without a part 1 for the hero opens with "Nothing to say"; Ok goes on to part 2 when there is one (R2-ENGINE-5833, High / Medium, amending R2-ENGINE-2759).
- Second game: town 1 and mission 10 are no nodes of the great map's road graph; the travel between them runs on the picture of the allod (R2-ENGINE-5843, High / Medium, amending R2-ENGINE-433).

- Second game: the new campaign's hero holds 11 in +0x50 from his constructor until the entry into mission 10, where the party placement `L2.01851` leads to the store of 12 in `L2.02686`; Player +0x10 and +0x14 are the 64-bit performance counter read when the character is made (Medium) (R2-ENGINE-5850, High / Medium, amending R2-ENGINE-4103, R2-SESSION-599).
- Second game: after the map build a computer group's record holds the mean cell of all members in words +0 and +0x28 and the spread in bytes +0x2d and +0x38 (20 when it is below the AI limit, else as computed), +0x30 = 0; the admission's recount sets +0x45; the first group turn comes after the automatic save of the entry (R2-ENGINE-5851, High / Medium, amending R2-ENGINE-2393, R2-SESSION-343).
- Second game: a Building's word +0x0c is leftover memory: its read constructors and the map loader do not store it, SAVE writes it and LOAD reads it back; bytes 6 and 7 of the 12-byte position are leftover too and bytes 8 to 11 are the address of the map object of the process that wrote the file; no reader reached from a Building was found (Medium) (R2-ENGINE-5852, High / Medium, amending R2-ENGINE-4087, R2-ENGINE-674).
- Second game: a new campaign's hero before his first town save: position bytes 6 and 7 and unit byte +0x6c hold leftover memory, position dword 8 is 0, command +0x18 is 0, command +0xb4 to +0xb7 is a pointer to a list and the block ends there, word +0xa0 equals +0x9c (R2-ENGINE-5853, High / Medium, amending R2-ENGINE-2435).
- Second game: after a victory the kept party members hold 0 in +0x50, a companion newly made in a town 12, and only a hero who has entered no mission 11 (that no read routine stores 11 in a kept member after a victory is Medium); the next mission's placement stores 12 in all; the stamp +0x138 is kept while the session clock starts at 0 (R2-ENGINE-5854, High / Medium, amending R2-ENGINE-5082 [+0x50 of a companion partially retracted]).
- Second game: a creature's physical damage stays coded in unit bytes +0xb4 (base) and +0xb5 (spread). The resolver decodes it at each blow into locals: with bit 7 of the base set, base = (low 7 bits) x 15 and spread x 15. A kind-3 row of 128 or more is decoded too. No other server decoder was found (Medium) (R2-ENGINE-5880, High / Medium, amending R2-ENGINE-483).
- Second game: a creature's weapon of attack type below 10 from its Units row is added once, at the end of the template loader, as raw bytes modulo 256 onto the coded pair, and the sum is not coded again: each weapon point counts 15 for a coded pair. A_Skeleton.5 with its bow strikes 300 to 600 before armour, not 195 to 390 (R2-ENGINE-5881, High, amending R2-ASSET-343). Files the original wrote hold such sums (R2-ENGINE-5881).
- Second game: Units row F_Skeleton.5 has minimum 262 and maximum 197. Its spread wraps in one byte, the pair is 145, 252, and he strikes 255 to 4035 before armour (R2-ASSET-343, High; the sheet's 255-4035: Medium).
- Second game: a creature that takes off, changes or loses its weapon keeps the first weapon's damage in +0xb4 and +0xb5; only the modifier bytes +0xf4 and +0xf5 change, and the pair is not rebuilt from them (a creature never runs the fold again). No other writer that lowers the pair was found (Medium) (R2-ENGINE-5882, High / Medium).
- Second game: the Unit record holds the 24-byte live attack block +0xa6 raw, so its bytes 14 and 15 are the coded damage pair with the weapon's bytes already in it; the weapon's part alone stands in bytes 0x20 and 0x21 of the 64-byte block +0xd4. LOAD puts the same bytes back; for a creature nothing later changes them (Medium) (R2-ENGINE-5883, High / Medium, amending R2-SESSION-358).
- Second game: LOAD and SAVE of the original carry a damage pair its reader cannot make through unchanged; seen on a dead F_Skeleton.5 of another program's file (R2-ENGINE-5883).
- Second game: mission 77, units 180 and 181 (A_Skeleton.5): the damage bytes after the map build are 148, 20 by the code; not checked in a save (R2-ENGINE-5884, Medium).
- Second game (EN): MaxPlayers (1..16) bounds the connections of a session, 2 for serial and modem. A joiner without a disc needs discs in the game by the human players already listed: 1 for up to 2, 2 for 3..5, 3 for 6..9, 4 for 10 and more (R2-ENGINE-5993, High / Medium, amending R2-ENGINE-2072).

- Second game: a save does not hold the compiled script (Medium: direct references); LOAD builds it from the map file, and the saved registers and latches return by number (the registers a 65538 check seeds are stored again from the file, R2-ENGINE-760), so with a changed map a latch may block another trigger (R2-ENGINE-6126, High / Medium).

- Second game: the number at a unit is its lowest group and shows wherever the health bar shows. Ctrl+digit gives the selected own units that one number and takes it from all others; Ctrl+Shift+digit adds it to their older numbers (R2-ENGINE-6021, High / Medium).
- Second game: client cell bit 0x2000 comes in message 0x9b at the join, also after LOAD, as runs over columns 8 to W - 9 and rows 8 to H - 9; the border is not changed (R2-ENGINE-6026, High / Medium).
- Second game: the script tables by player, group and unit number serve only `World\Mission\scr_*.reg`, whose loader has no caller (Medium). A map's script resolves by the map's own IDs, so more than 256 groups or units meets no limit there (R2-ENGINE-6035, High / Medium, amending R2-ENGINE-2113). In EN, all three lookups compare the full key after using a four-bit right shift for the bucket.

## Shop, square and inn rooms (additions, set 5)

- ROM2 (EN; RU equal but for offsets) a shortened strip shows its last full view at once, no empty cell after the last item while the list fills it (Medium that no path skips the clamp). Place is per unit; a new shelf category starts at 0. (R2-ENGINE-6080, High / Medium)
- ROM2 (EN = RU) the 1,024-double table is a bell curve, 1/exp(x^2) for x from -1.6 to 1.6, in the generator of the shop stock. The only search in it serves a fill routine without a caller, so no goods are chosen by it (Medium). (R2-ENGINE-6094, High / Medium) In EN, the generator comparator returns zero for equal signed prices at +0x1c.
- Second game: the braces of a Units weapon text hold only castSpell, in 46 rows; the effect apply skips that tag and these weapons have pair 0, so the creature's damage pair stays that of its row (R2-ENGINE-6173, High, amending R2-ENGINE-5881).
- Second game: a road of the world map is traced from a node pixel (2) over unused pixels of value 1: the first of the 8 neighbours, columns left to right and each top to bottom, no way back, to another node or to no neighbour. The builder walks again from the node while the list holds more than its own point. PathMap.bmp gives 107 roads, UmoirPath.bmp 90 (Medium) (R2-ENGINE-6177, High / Medium, amending R2-ENGINE-433).
- Second game: at a victory a scroll in a kept actor's hand, with its spell object, goes back to the bag; when its reading has begun (state 0xd or 0xe, +0x136 = 0), scroll and spell are deleted. One held with no spell is deleted or lost (occurrence Medium). All timed and continuous effects of the kept units end (R2-ENGINE-6178, High / Medium).
- Second game: a body past the last decay stage keeps its object. Script item actions and checks still reach its bag; Summon and the spell 22 arm reuse the first such body and delete what it holds (EN; other readers: Medium) (R2-ENGINE-6181, High / Medium).
- Second game: position bytes 6 and 7, token dword +8 and words +0xbc and +0x12a of a party member stay equal in 25 original saves, through missions 10 to 50 and each return to town; no writer was found for +0xbc and +0x12a. Byte +0x6c changes in missions (R2-ENGINE-6182, High / Medium).
- Second game: an effect counter above 9600 is not lowered (R2-ENGINE-695, R2-ENGINE-1165). No effect text of the database (at most 1920) holds one; a spell's counter is above it at powers 138 to 215 (Shield), 150 to 227 (Protections) and 166 to 243 (Bless, Curse, Haste, Slow), then the 16-bit word wraps (Medium) (R2-ENGINE-6183, High / Medium).

- Second game: the name field of the multiplayer character list is in font4, x 216 to 422 of the page, 20 high. In EN no routine tests the length: first part, bar and name of 32 bytes or more write over the flags of the character file, of 36 over the class too, of 40 over a saved pointer (the end of the program: Medium); RU cuts the typed name to 11 characters (R2-ENGINE-6140, High / Medium, amending R2-ENGINE-5860, R2-ENGINE-3932).
- Second game: a player who leaves by the menu and one who loses his link get the same mark, Player +0xa50; no leave record was found (Medium). The hero is gone 14 to 29 ticks after the server sees the end of the link (Medium); over Winsock the mark is the clock + 300, about 4800 ticks more (EN) (R2-ENGINE-6142, High / Medium, amending R2-ENGINE-5992, R2-ENGINE-3083, R2-ENGINE-5613).
- Second game: unit word +0xa0 is the largest mana +0x9c while the unit has no owner, else +0x9c x Player +0xa5c (95) / 100, rounded down; a new hero's word is full until his first recompute after he has an owner, as at a change of gear in a mission (R2-ENGINE-6146, High / Medium, amending R2-ENGINE-5853).
- Second game: the 24-byte attack block uses 22 bytes: Human +0xbc and +0x12a and Weapon +0x6c, +0x6d are spare; a save holds leftover memory there (Medium), and nothing was found to use it except raw copies (R2-ENGINE-6147, High / Medium, amending R2-ENGINE-210).
- Second game: a stopped unit keeps in its movement block the last goal +0x74, destination +0x76, counts +0x78 and +0x09, step direction +0xae and claimed cell +0x80; +0xa8, +0xaa, +0xac and +0x7c are 0. The prepared byte is command block +8, with 54 stores found; the walk itself stores 0xa when the unit at its goal has to turn (EN) (R2-ENGINE-6148, High / Medium, amending R2-ENGINE-1924, R2-ENGINE-3080).
- Second game: a numbered group is a bit of client unit +0x88. After a won campaign mission the party units (bit 0 of +0x1b8 as the party: Medium) stay with their numbers, and the town file lists their ids; after a loss or at the main menu the numbers are gone. Ctrl+digit takes a unit's other number away (R2-ENGINE-6149, High / Medium, amending R2-SESSION-577, R2-ENGINE-3087, R2-ENGINE-6021).
- Second game: units and structures of the map have id 0x6000 + their number; heroes, hired and later made units and every ground sack, of the map too, get the lowest free id from 1; items and effects get no number of their own, 0 when made and unset memory when copied (Medium); the units and structures of 14 original mission saves agree (R2-ENGINE-6150, High / Medium, amending R2-ENGINE-950, R2-ENGINE-857).
- Second game: all three constructors of a ground sack take the lowest free id for +4 and leave +8 unset; LOAD writes the saved id over it and marks it used; the one sack in 25 original saves holds id 7 and items with id 0 (R2-ENGINE-6151, High / Medium, amending R2-ENGINE-5227).
- Second game: at a mission start the actor list holds the map's units in file order, then the party in the order of its player's unit list: the order of joining, or after a LOAD the order by group and member. After LOAD the order is by player, then by group, then by member; that the party's player is the first is Medium (R2-ENGINE-6234, High / Medium, amending R2-ENGINE-2176).
- Second game: the victory routine stores no command or movement byte of a kept member. The town save carries his cast or step under way in command `+9`; the unit's own action words are cleared (R2-ENGINE-6253, High / Medium).
- Second game: the pending command and the queued target words of a kept member stay as old addresses that name no record of the town save; the unit's own target words are 0 (R2-ENGINE-6254, High, amending R2-ENGINE-2392).
- Second game: in 25 EN saves of the original the root block of the named-value store is in name order and flagged, no other parent is flagged, and the header dword +0xc is 0x11; `GameOptions` is out of name order in all 25 (R2-ENGINE-5930, High / Medium, amending R2-ENGINE-2480 and R2-ENGINE-2481 and R2-ENGINE-2462). In EN, passing the store as parent after clearing +0x2c forces the relocation path.
- Second game: in five SAVEs of the EN original the command bytes +8, +9 are 0, 0 idle, 1, 3 on a walk, 0, 0 with a cast ordered; +9 is 2 in a cast and 1 in a blow; +0x20 is 0 and the pointer +0xb4 does not change (R2-ENGINE-5934, High / Medium).
- Second game: in a run of the EN original a death the client never showed adds 1 to the death total at once and nothing when the body comes into view; Player +0xa48 counts the hero's own kills, and +0xa58 stayed 0 through five kills of creatures; no hero death was read (R2-ENGINE-5936, High / Medium, amending R2-ENGINE-5522 and R2-ENGINE-5227).
- Second game: in a run of the EN original the dword `L2.11694` that picks the arm of the name compare is 0 in the menu and in a mission (R2-ENGINE-5942, High, amending R2-ENGINE-2483).
- Second game: the program registers 35 classes for its archives with equal names, parents and schema numbers in EN and RU (own classes schema 1, CDib and the six library classes 0); an unknown name or a wrong class gives archive error 6, another schema 7. Readers in use take 22 of them; Token, TableLine, Spellbook, CDib and the three CMultiShop classes have a reader without a call (Medium) (R2-ENGINE-6318, High / Medium).
- Second game: of 56 transfer routines of container templates one (`L2.22430`, the list of sacks) is called directly; 55 stand only in slot +8 of their own method tables, and none of these containers has a registered class name (that they do not run: Medium) (EN) (R2-ENGINE-6319, High / Medium).

- Second game: a SAVE between a cast and the first run of its effect holds the effect without its caster, a point effect on a unit and an area effect on cells. Not run is shown on a unit by base byte +0x40 = 0, on a cloud by +0x4c = 0 (+0x50 is as the apply set it, R2-ENGINE-1262), on a pulsed area by +0x4f = 0. LOAD changes nothing on the target; the next effect pass runs it, and a cloud's start does not store +0x50 (R2-ENGINE-6288, High / Medium, amending R2-ENGINE-1400).
- Second game: none of the eight other stores at +0x204 is a unit's: they write the character-creation screen, the town-square pages and a network ring. No store found by the displacement scan returns a living unit's middle flag byte to 0 (block copies and computed addresses are outside the scan); a member handed over by a script keeps 1 into the next mission (Medium) (R2-ENGINE-6289, High / Medium, amending R2-ENGINE-3750 and R2-ENGINE-5223).
- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. In EN, the victory and next placement paths leave it set. Roster lookup accepts the bit after redeployment (Medium given successful placement) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- Second game: one original save of the entry of mission 10 (`game9999.sav`, set 1) holds 13 group records: programme 3 for the hero's, 18 for the others, goal +0 = mean cell +0x28, radius +0x2d = +0x38 = the spread or 20, +0x30 = 0, and +0x45 = 1 in 9 of them (R2-SESSION-916, High / Medium).

- Second game (EN = RU) save: the unpacker stops only by the packed length. No run is held to the room its own head word gives, none to the end of the block, so a damaged save can write past its buffer (what follows: Unknown) (R2-SESSION-938, High / Medium, amending R2-ENGINE-723, which is partially retracted).
- Second game (EN = RU) LOAD: at all 19 places read, the object behind a reference must be of the place's class or built on it, else archive error 6; a number past the list gives 5. An empty reference passes everywhere; a unit list then faults (R2-SESSION-941, High / Medium).
- Second game: sixteen list classes of the client have a routine to save and load themselves, named only by slot +0x8 of their own tables. No call of it was found, so no save writes a list through it (Medium); other code can write the same data, as the file of the Hall of Fame shows (R2-ENGINE-1064) (EN; RU bodies equal) (R2-ENGINE-6490, High / Medium).
- Second game: the road net of the global map is made anew from its picture at each opening of the map and freed at the close. The table is N by N for the N nodes found, without a limit test. Each search resets the best path and empties the shown route before filling it (EN; RU bodies equal) (R2-ENGINE-6496, High / Medium).
- Second game: the pictures of the Inn's and the shops' panels, arrows, buttons and keeper are read at each visit and freed at the close. While a shop is open the ground of its page is filled black from y 388 down, before the controls are painted (what stays visible of it: Medium) (EN; RU bodies compared) (R2-ENGINE-6497, High / Medium).
- Second game: the main window has two menu commands (close; the options box with speed and kick), but their menu 101 is loaded only by the hidden second form, and the program has no accelerator table; in play neither can come (Medium). The application itself has only the message table of the library (EN; RU bodies compared) (R2-ENGINE-6501, High / Medium).

- Second game (EN; RU bodies of both ends differ) script state is one object, deleted at both mission ends, made at each mission build and by LOAD if none lives, so none passes on (Medium: no other holder). Campaign variables lie outside it (R2-ENGINE-6522, High / Medium). In EN, the text script action store copies 0x74 bytes per row.
- Second game: 14 save-and-load routines of the client's lists have no direct call and stand only in slot +8 of their tables; if that slot is never called (Medium), no SAVE or LOAD carries these lists through them (EN) (R2-ENGINE-6610, High / Medium).

- Second game: the main menu reads its 27 pictures anew at each opening and frees them at the close. The picture at (480,360) has one frame, so it stands still. A second, larger set of button rectangles is used by nothing (Medium) (R2-ENGINE-6550, High / Medium).
- Second game: the spell book keeps its picked spell into the next mission and the next game of the same run; the right button clears it and a LOAD sets the saved one. The pack strip's first cell is kept per unit; the documents page opens at its first page (R2-ENGINE-6553, High / Medium).
- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).
- Second game: a second game in the same run finds the rule tables and the server settings of the first, and after a LOAD may find old quest entries of the server (Medium). The world's lists are emptied at the end of a session; the loading of a new map deletes all quest entries (R2-ENGINE-6558, High / Medium). In EN, the eight strings and eight tables have separate end callbacks.

- Second game (EN = RU): each of the 28 game classes of schema 1 is written under its own name, none as its parent; eight kinds of table line go under TableLine. The Inn's quests and offers have no name and are not written (Medium) (R2-ENGINE-6640, High / Medium).
- Second game EN: every class name a LOAD can make is entered before the main routine runs. The search goes from the last name entered to the first, capitals count, the first match wins. The program itself takes no name out (Medium) (R2-ENGINE-6641, High / Medium).
- Second game EN: a LOAD runs each class's usual maker, then its reader. The Unit apart (not compared), the reader fills what the maker leaves unset. A spell's caster is set to 0 and never saved, so a spell in flight comes back without one (R2-ENGINE-6642, High / Medium).

- Second game (EN) save: only units, groups and the cell planes hand lists to a list's own save slot, and those are other lists. None of 46 more list, table and array routines of that kind runs in a SAVE or LOAD (Medium: calls scanned) (R2-SESSION-995, High / Medium).
- Second game (EN = RU) LOAD empties the lists of effects, casters, buildings, sacks and spell effects, then adds one entry per count: an empty reference or an object named twice becomes an entry, a count of 0 or below adds none (R2-SESSION-996, High / Medium).

- Second game: after a save is deleted the row that moved up is chosen; the row goes even when the file stays. With no save left the load page closes Ok and Delete (EN) (R2-ENGINE-6671, High).

- Second game: the lists of numbers in the client part of a save (selection, groups, projectile numbers, spell shortcuts, fog) are always written as lists of 4-byte numbers, also for one number or none, so they come back as saved; an empty group is left out and read as empty (R2-ENGINE-6730, High / Medium).
- Second game: a loose file is opened without sharing and closed before its reader returns, except the current tune and a map refused for its mark, version or number of records, which stays open and shut to everybody until the program ends; a loose file held by another program counts as missing; that a refused map breaks the next map choice is Medium (R2-ENGINE-6731, High / Medium).
- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
- Second game: the parts of a shop answer a number: 2 the hero's row, 4 the deal table, 5 to 8 the shelves, 100 the keeper, 101 the buttons; the order that moves an item carries the numbers of both places and is not sent when an item is put back on the shelf it came from; 100 and 101 move no goods; when the pointer comes to the keeper the lit button is taken back (R2-ENGINE-6734, High / Medium).
- Second game: the objectives window makes its rows and marks once, when it opens; a change that comes while it is open, possible in a network game, is not shown until it is opened again (Medium), while the quest list on the map reads the quests at each paint (R2-ENGINE-6735, High / Medium).
- Second game: the record of an order cannot be overrun by its count; a map part, a word list and an item list longer than their room (65,536, 131,072 and 32,768 bytes) reach other data of the program 2, 2 and 1 bytes further on, for the item list also the object list, the unit registry and the rules; only bytes that wait on the line are written, and no sender with such a length was found (Medium) (R2-SESSION-1035, High / Medium).

## Readings of routines without a claim (first game)

- First game: the lists of connection kinds, modems and found games grow without a limit; a refused memory request is not tested. Without DirectPlay only the own TCP/IP kind is listed (SESSION-447, High / Medium).
- Second game (EN): no SAVE or LOAD goes through the save slot of a client list: numbers over units, burning cells, messages and sounds are in no save by that way (computed calls: Medium) (R2-ENGINE-6798, High / Medium).
- Second game: a copy of a save, such as `game0000 - Copy.sav`, counts as a second number 0, and Empty Slot then takes the number after it even when that save exists, and replaces it without a question (Medium); a `game*.sav` without `Bsg&` can be replaced too (Medium) (R2-ENGINE-6802, High / Medium).

- Second game EN LOAD: a thing that gets no memory is not left out; the exception ends the LOAD. A broken archive is caught in the LOAD, the world stays half read, and the menu's way goes on to the join as if all were well (R2-ENGINE-6880, High / Medium).
- Second game (EN = RU): a LOAD gives 0 to unsaved fields the maker sets: a summoned creature is saved but leaves its caster's count, a map unit loses Inn offer marks. +0x150 stays unset; no harmful use found (Medium) (R2-ENGINE-6881, High / Medium).
- Second game: EN and RU have equal archive bodies, names and schemas for 28 classes, one signature and one least version, so each should LOAD the other's save (a whole save Medium: not run) (R2-ENGINE-6884, High / Medium).

- Second game EN campaign SAVE: the slot's file is cut to nothing before any write, so a write that fails for lack of space loses the old save and leaves a broken part. A file not opened stays. An empty box, then the game goes on (both Medium) (R2-SESSION-1091, High / Medium).
- Second game EN save rows show the last write time in local time; Windows takes today's offset, so rows move an hour at the clock change (Medium). Equal times, as a copy keeps (Medium), stand by a side effect of the sort, not by name (R2-ENGINE-6980, High / Medium). In EN, the file list uses a stride of 0x140 bytes.

- Second game (EN): on the save, load and delete pages the pointer resting on a row shows the label with date and time of the file as a hint; the row shows the label only, Empty Slot has no hint (R2-ENGINE-7011, High).
- Second game (EN): the program's window keeps the label and the file name of the save last chosen, 256 bytes each, both empty at the start; no copy tests a length (a longer label in play: not reached, Medium) (R2-ENGINE-7012, High / Medium).
- Second game EN: a LOAD does not enter a map's Inns in the quest table (High). In a fresh program that loads a hosted save, no bring, escort or unit quest could then be met at an Inn (Medium: that such a save loads was not followed; no run) (R2-ENGINE-7031, High / Medium).
- Second game EN LOAD, damaged client part, opened after the world is in: a wrong signature, or a number or list key of another kind, ends the program (Medium: no catcher); a cut is not tested; no battle mark counts as a mission (R2-ENGINE-7039, High / Medium).
- Second game, network play: a sight bit that a unit or a sack gains sends the update saved for that player and clears it; a lost bit sends nothing; the campaign does not compare the bits (R2-ENGINE-7140, R2-ENGINE-951, R2-ENGINE-952, High).
- Second game: book +0x18 is a note of the last index asked for; of the book's routines only the copy and the save read it, so a wrong value changes no spell (no outside reader: Medium) (R2-ENGINE-602, High / Medium).
- Second game: no server record replaces the key that the client gave a structure from the map (EN; a unit record with a structure's number: Medium) (R2-ENGINE-857, High / Medium).
- Second game: making a unit at LOAD writes no cell of the map; the direct calls of the three makers reach no cell writer (EN; calls through slots Medium) (R2-ENGINE-1216, R2-ENGINE-1222, High / Medium).
- Second game: the reader of a `data.bin` row fills the number list from element 0 on; a table's row 0 stays unread (R2-ENGINE-1013, High).
- Second game: a campaign victory writes no movement word of a hero inside a shop or inn; a network game puts him back on the map and writes them (R2-ENGINE-7144, R2-ENGINE-6253, High).
- Second game: a talk takes the first unit with the speaker's number in the client's table; an Inn's NPCs are deleted when the Inn is left (R2-ENGINE-7145, R2-ENGINE-1230, R2-ENGINE-1232, High / Medium).
- Second game: Retreat Mode has the choices 0 "Never", 1 "Low Health", 2 "Medium Health"; the mission entry sends the value held before the LOAD and stores the saved one after that (R2-ENGINE-2022, High / Medium).
- Second game: notice 0x92 with code 1 adds a text line and plays no sound or voice (EN) (R2-ENGINE-2316, High).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-929, High).

- ROM2 EN archive arrays: two handlers transfer a count followed by one block, with four bytes or one byte per entry according to the handler. (R2-SESSION-1123)

- ROM2 EN list method L2.05978 transfers a count and one dword per node. The read arm appends at the tail using 12-byte nodes. (R2-SESSION-995)

EN L2.14603 reads book +0x18 and L2.26486 copies it. Getter L2.04377 cannot generate either positive outlier from these book sizes. The first writer and survival across live resave remain Unknown. (R2-SESSION-237, R2-SESSION-318)

EN LOAD of a new Player record follows class +0xc to L2.00193 and constructor R2.0079. Store L2.01039 clears +0xa78 before deserialization. Existing references reuse their object. (R2-SESSION-135)

Missions 10, 20 and 30 in both editions have 29, 41 and 124 type-6 entries, and none has owner 1 (High). Identifying the hero's player as owner 1 by campaign numbering is Medium. On that premise no placement passes as that player. Later spawns are outside the count. (R2-SESSION-360)

The EN server constructor zeros all eleven saved header dwords and the 400-byte trailer. Later draw-dependent writes remain Unknown. (R2-SESSION-284, R2-SESSION-664)

EN nonnumeric game*.sav names can enter the signed sort after the normal file filters. The new slot is the first index differing from its sorted value, else last + 1, or zero for an empty list. With `game0000.sav` and `game000-.sav` the Empty Slot is named `game0000.sav` again. Saving there with a new label would replace that file (Medium, inferred from code without a run, R2-ENGINE-6802 and R2-ENGINE-5351). (R2-SESSION-179)

In EN the building, sack and caster update loops each end traversal at a null element. Later elements wait even if the iterator has another node. (R2-SESSION-996)

RU command +0xb4 is rebuilt as a list. Slot +8 restores the encoded count of 16-bit values in order at node +8. List +0xc counts them. Constructor argument 10 is the allocation step. (R2-SESSION-314, R2-SESSION-325)

EN the +0x6c transfer in L2.01660 belongs to Pointer (R2-ENGINE-2757). Membership of the static shop owner in the saved graph remains Unknown. (R2-SESSION-157, R2-SESSION-187)

## State across actions and saves

- EN (Unknown) LOAD can call a tick before input. Five seconds fixes neither the idle schedule nor the number of advances. (R2-ENGINE-671)
- EN (Medium) State 15 dispatches the saved positive Pointer number on a successful lookup with unchanged script order. Zero and negative numbers skip. (R2-ENGINE-5284, R2-ENGINE-2396)
- EN (High) Enter with the initial focus after Delete confirms the request immediately. Filesystem success is Unknown. (R2-ENGINE-6912)
- EN (Medium) LOAD passes the unterminated 256 bytes to a length scan. Later rows remain possible with a readable suffix. Display depends on memory. (R2-ENGINE-7012)
- EN (High) Empty Slot with a fresh label and duplicate 0 among 0, 1, 2 selects game0001.sav without asking. Duplicates 1 and 2 give slots 2 and 3. (R2-ENGINE-6802)
- EN (Medium) And RU should transfer the same party, pack and gear with matching resources. Ten field offsets differ across three gear bodies with equal archive widths. (R2-ENGINE-6884)
- EN (High) Saved latch bytes follow compiler indices. After successful compilation an inserted one-shot inherits its index's latch and the displaced original can fire again. (R2-ENGINE-6126)
- EN (High) The normal in-mission campaign LOAD clears the script global before the reader tests it. It restores the saved register block before compilation. (R2-ENGINE-6522)
- EN (High) Expiry reverses one saved Darkness shift exactly modulo 65536 when the sight word and modifier receive no other change. (R2-ENGINE-1241)
- EN (Medium) A save between ordinary Bless release and the next pass can hold a bare pending point. A valid restored point attempts attachment once before removal. (R2-ENGINE-6288)
- EN (Medium) Neither freshly loaded summon contributes to the caster limit while both omitted keys remain zero on the sixteenth-tick passes. (R2-ENGINE-6881, R2-ENGINE-1256)
- EN (High) Replanning attack order 3 first reads the stale target's dword +0x54 (L2.26492); 0x10 there replaces the order with a stand-down (order 12). Otherwise byte +0x4c is read at L2.05580. The memory held there, and so the order run, is Unknown; an unreadable address would fault (Medium). (R2-ENGINE-5293, R2-ENGINE-2392)
- EN (High) Ground placement tests saved cell +4 even when coordinates disagree. Separate footprint flags may also block movement. (R2-ENGINE-1215)
- EN (Medium) Interrupted scroll preparation can leave the old spell address in command +0x30 at town serialization if no intervening command rewrites it. (R2-ENGINE-6254)
- EN (Medium) Action 27 can move a still bound corpse or removed unit without restoring HP or clearing removal. On success state 0 and order 12 precede possible Guard 11 for nonzero owner +0x2c. This holds for a save before further ticks; that the unit is written to the save, and keeps state 0 through L2.00263, is not shown. (R2-ENGINE-4297, R2-ENGINE-4490, R2-ENGINE-4491)
- EN (Medium) Continue can reopen F2 saving. With restored win count, a valid hero and result reset before evaluation, LOAD posts the victory report again. (R2-ENGINE-4878, R2-ENGINE-4879)
- EN (Medium) Immediate resave keeps the file's one by one bridge and both masks unless an intervening hook rebuilds the footprint. (R2-ENGINE-5222)
- EN (High) Normal campaign LOAD restores the saved win count before the result check. The live-script shortcut is bypassed. (R2-ENGINE-2130)
- EN (Medium) Game0026 has 63 Darkness cells. The cost read preserves both flag bytes and gives 1, 1, 2 for assumed bases 6, 7, 8 or 6, 7, 8 after refresh. (R2-ENGINE-5341)
- EN (Medium) An offer is outside the saved pack. On a persistent server an older file can restore it only if still current. A successful write during absence excludes it (R2-ENGINE-7103, R2-ENGINE-5285). (R2-ENGINE-4105, R2-ENGINE-5077)
- RU (Medium) For the same unmerged piece expect the same key and +0x47 in pack, equipped and reloaded. Made key zero, copied key and initial +0x47 depend on memory (R2-ENGINE-6150). (R2-ENGINE-2437, R2-ENGINE-2458)
- EN (Medium) After three kills from empty the fourth award before further gates is X on cold LOAD or trunc(10X/12) on ordinary transition with the same member. (R2-ENGINE-2978, R2-ENGINE-4024)
- EN (Medium) Mission LOAD keeps the transferred levels through direct repair. The next eligible award starts from base and gains at most one level before modifiers. (R2-ENGINE-4266)
- EN (Medium) Training omits the total feeding maximum health and mana. Equipment uses that old total. Character reconstruction sums the trained values before recomputing maxima. (R2-ENGINE-4471)

## Static cases and limits


- EN tower bytes 4 and 5 are allocation-dependent on the traced path. Their numeric values in a pair of saves require the heap contents. (Medium / Unknown, R2-ENGINE-4600).

- EN standing tower with a saved empty caster list produces zero starts on the next two eligible turns on the traced load path. (Medium, R2-ENGINE-4201).

- RU spell 22 should retain the caster's player on LOAD for either successful placement, assuming a reused body has the ordinary unit serializer. (Medium, R2-SESSION-327).

- EN and RU Blizzard should resume after restart with 32 minus saved count pulses, next on update c+1 for saved countdown c in 0..2. (Medium, R2-SESSION-161).

- EN LOAD restores Session +4. One eligible building caster with a surviving target starts once per 16 running ticks. First opportunity is 1 + ((6 minus saved phase) modulo 16). (Medium, R2-SESSION-665).

- EN a live teleport event and ground effect occupy separate saved fields. LOAD keeps the six event bytes and resolves live effect keys. (Medium, R2-SESSION-311, R2-SESSION-266).

- EN order 12 produces no first movement through either tested selector path, assuming no intervening order or gate change. (Medium, R2-SESSION-259).

- EN guard saves its command post and prior stamp. A failed out-of-range pursuit can copy Session +0 to command +16. Return planning depends on saved phase and age. (Medium, R2-SESSION-343).

- EN and RU two distinct purchases in an empty default bag give two entries in deal order, index 32767 and weight equal to summed quantity times unit weight, assuming both succeed. (Medium, R2-SESSION-165, R2-SESSION-169).

- RU map Inn contracts should not survive a fresh process. Even a written world lacks the accepted entry needed for payment on the paths read. (Medium, R2-SESSION-563).

- EN a partial slot can appear if its signature survives. Another intact slot remains independently loadable if page construction succeeds. (Medium / Unknown, R2-SESSION-1091).

- EN k credited hostile monster kills of one valid kind add k to Player +a48 and saturate the kind byte at 14. Hall +8 counts qualifying deaths independently. (Medium, R2-SESSION-324, R2-SESSION-322).

- EN and RU Knight rows 253..257 store identities 2144..2148 respectively if placed and saved unchanged. Mission 86 uses only 256 of these five. (Medium, R2-SESSION-297).

## Client observations

EN unit visibility uses the four fog cells and flags of R2-ENGINE-5376. The distance at which the bats first appear was not found. (High / Unknown, R2-ENGINE-829, R2-ENGINE-833)

EN first eligible LOAD paint uses saved X plus pending scroll. A new layout or recenter between restore and paint can clamp it. (Medium, R2-ENGINE-5732)

EN mission LOAD with a hero restores grade 1 for two saved kills of the same server ID, exposing health and mana once the grade block arrives. (High / Medium, R2-SESSION-417, R2-SESSION-486)

EN restores matching selections and saved book and inventory flags separately. With multiple restored units and no eligible hover the panel shows a count, no portrait. (Medium, R2-ENGINE-668, R2-ENGINE-670)

RU Start Mission takes a local tick before posting the entry save. Idle states predict unchanged headings. Restart loads the prior save and posts no new entry save. (Medium, R2-SESSION-363)

EN L2.13527, L2.13528, L2.13529, L2.13526, L2.13525 and L2.13524 return year, month (from 1), day, hour, minute and second of the time object they are called on, here the file's last write time in local time; each has two direct calls, in the Load and Save page builders (computed calls not excluded). The hint displays the label and last write time as DD.MM.year HH:MM:SS. (High, R2-ENGINE-7011)


## ROM2 conditions in play

- EN game0044 has four bats with all three command slots empty and flags 18 decimal. Both fallback book branches require mask 4, absent in 18, so neither route casts without a state change. (R2-ENGINE-832, Medium).
- EN the archive restores +be14 as a dword. A positive reason saved between script and result can therefore cause defeat on LOAD if the owner and outcome gates still pass. (R2-ENGINE-623, Medium).
- EN campaign join skips the diagonal rewrite at +74 zero. Delivered B9 replaces the temporary 0x3a with 0x22 for diagonal 2 unless another update intervenes. (R2-ENGINE-826, Medium).
- EN LOAD queues the previous Off before restoring On in the control. With ordered delivery the first move uses server preference 0 until another send. (R2-ENGINE-5286, Medium).
- EN the receiver is absent from the dump. Neither the object ID nor the first packet flags can be reconstructed from the zero divisor. Unit 32 remains a candidate. (R2-ENGINE-814, R2-ENGINE-815, R2-ENGINE-817, Unknown).
- EN a missing selected ID, a failed roster lookup and state 16 are distinct possible gates. The specified file lacks original-writer provenance and cannot identify the first rejection. (R2-ENGINE-822, R2-ENGINE-823, R2-ENGINE-824, Unknown).
- EN after refusal at 1024 entries the archive follows the replacement empty source bag. LOAD restores no source items through that pointer. (R2-ENGINE-2344, Medium).
- EN a separate zero stack can be saved and extracted whole on a request for one. Potion use requires a selectable row and living user. A merge adds zero. (R2-ENGINE-6760, Medium).
- EN a non-mage with reach 6 and Drain Life on the weapon can apply it on damaging strikes at distances 2 through 6. The particular game1200 file is not an original write. (R2-ENGINE-907, Medium).
- EN game0006 has strike continuation ahead of prepared 6. The other three hero rows have no selected command. Earlier group or command processing can change the first actor step. (R2-ENGINE-663, Medium).
- EN victory and town serialization preserve the bit 8 set by actions 16 or 32. After redeployment it alone does not reject the roster lookup. Actions 17 and 33 restore units on successful placement. (R2-ENGINE-6297, Medium).


## Static findings and limits

EN, Medium. In game0038 and game0039 hero 1 passes the state test (0), stays put and fog changes from 99 runs to one of 6400. No selected destination or chat history follows from that pair. Delivery and the first goal require the actual selection and click. See R2-SESSION-337, R2-SESSION-338, R2-SESSION-340.

EN, Medium for continued list membership. In game0045 IDs 23–28 and 39–42 occupy the three queried clusters as corpses. IDs 29–31, 35–37 and 43–46 remain in groups. All twenty are group members in game0044. Neither snapshot specifies two minutes of movement or camera visibility. See R2-SESSION-341.

EN, High for the failing client maximum 0 and current HP 63908 / (446 − 386 − 8) = 1229. Medium for ID 32, row 92. Its candidate saved maximum 1229 would survive an unchanged copy, so that copy alone cannot explain the fault. The dump lacks the receiver. See R2-SESSION-335, R2-SESSION-336.

EN, Medium for Units row 0 under the ordinary initializer (R2-ENGINE-1013). The fault proves a null inner array for a non-owner update. It does not encode the row number or choose one of the 22 candidates. Counts 242 and 290 cannot resolve the missing heap. See R2-SESSION-374, R2-SESSION-375.

EN, High for order 3 and a null target in the captured planner call at L2.05580. Medium for the unit identity (Igles, row 30) by the unique matching candidate. The captured unit address has no heap record and a changed order before dispatch is possible. See R2-SESSION-356.

EN, High for writer order under Objects. Selection comes first, then nonempty Group0 through Group9 in digit order. Medium for the same order on disk because the observed sort stops outside Objects and insertion order is assumed. See R2-SESSION-900.

EN, Medium assuming no separate relink. No replacements after 240 passes even if the countdown expires. A surviving group can block respawn and its later death supplies no template to the empty lists. RU agrees on the latch, countdown and constant slot 14. The initial countdown is unspecified. See R2-SESSION-502, R2-SESSION-503, R2-SESSION-635.

EN, Medium. For unadjusted award X, a fresh cold LOAD predicts X. A hero continuing in the same instance across missions predicts integer 10X / 12 since the three calls leave count 2. A replacement hero with a new list gets X. The identity at next entry and indirect resets are unproved. See R2-SESSION-410.

EN, High on the ordinary successful catalogue path. A change to the saved place rectangle alone is discarded. The next save writes the selected catalogue object's rectangle. This test concerns the counted list, separate from the sixteen grid cells. See R2-SESSION-595.

EN, High for the record distinction. Ordinary potion counts survive, including 64. Effect records restore quantity one and skip the stored price. Tag 1 is omitted. Medium for the final loadout because worn items are equipped again. An unchanged round trip for all fields is ruled out. See R2-SESSION-671.

EN, Medium assuming no intervening append. The first effect pass queues the point and does zero damage from it. The earliest hit is pass two, conditional on target eligibility. The saved target key does not establish HP loss then. See R2-SESSION-235, R2-SESSION-260.

EN, Medium for resumed scheduling. SAVE retains the remaining +42 word in the high half of effect +40, mask 0x40000 in unit +144 and the actual command. The hold sets byte +9 to 4 only from idle. After that many admitted actor steps expiry clears the bit. A held command clears at the next hold test and a later dispatch can act. Exact remaining time needs the draw and save tick. See R2-SESSION-328.

EN, Medium for a living group member returning alive. Its owner link can survive but the saved summon no longer counts for the old caster. With one new summon that caster has one counted creature even if several old ones remain. This gives no immunity from unrelated deaths. See R2-SESSION-326.

EN, High for the compared pairs. No saved address differs within either equal document pair. Medium for unchanged live addresses on immediate saves. After LOAD self and owner keys follow the new allocations. The exact changed fields are Unknown without that allocator trace. See R2-SESSION-287.

EN, Medium for termination. On a normally unmapped low page the equal index gives an access violation reading address 8. There is no normal resume or chooser result at the read. The archive exception handler cannot recover this as error 5, 6 or 7. A process-wide handler remains unverified. See R2-SESSION-576.

EN, High for the menu caller. Errors 5 to 7 return 1 into a path that proceeds to join with partially read state. No chooser, rollback or exit is selected by that catch. Medium for later play because failure depends on what was read before the error. See R2-SESSION-941.

EN, Medium for a restored active Wall of Fire with valid links. Each pulse tests the radius-two square for nonzero kind-0 slots at cell +14 and applies to the walking occupant at +4, without restored caster credit. With s positive ticks saved, decrement first and pulse at multiples of 16 including zero. End on pass s+1. Exact cells and s require a particular save. The wall's payload serializer is EN L2.07730 (L2.00356 is RU, a reference writer): it calls L2.07731 and writes 24 bytes at +0x48, not the caster copy +0x44, which the constructor leaves 0. Cell records are saved in a separate map transfer (L2.03176, L2.04173, L2.04172, L2.04222), whose slots L2.03627 turns back. See R2-SESSION-330.

EN, Medium for the first update. LOAD and key repair restore the already modified block without another equip. A later recompute can fold those modifiers into live statistics. It does not by itself add a second weapon to the modifier block. The ordinary tick has no demonstrated unconditional re-equip. See R2-SESSION-358.

EN, Medium for other screens assuming continued rendering. No immediate in-mission removal on the traced path. The hero can remain through a blocked send or retry until removal with 0x97 after the clock passes the mark. Winsock adds 300 clock steps. DirectPlay TCP/IP stops a client over 65536 queued bytes; equality alone passes. Delay depends on link and scheduling. See R2-ENGINE-5992.


- Second game: with an open quest of the Inn its page has no offer: About quest opens nothing, sends nothing and makes no direct sound, the first plaque reads `Cancel quest` and the second is empty (EN) (R2-ENGINE-3930, R2-ENGINE-3931, High).
- Second game: of two item slots in one action or check the last is used (EN) (R2-ENGINE-1680, High).
- Second game: Guard and Stand Ground leave the old destination in the command block, and a SAVE writes it (R2-ENGINE-6148, High).
- Second game: after a LOAD the diplomacy record 0xb9 reaches the client before the first stamp of the fog; with diagonal 2 in the relation matrix the player's own units uncover nothing, with 0x12 they do (R2-ENGINE-826, High).
- Second game: after a LOAD the list of raised units is empty; the saved ones count against no caster, and a caster is counted only from his next Summon (R2-ENGINE-7494, R2-ENGINE-1255, R2-ENGINE-1256, R2-ENGINE-3109, R2-ENGINE-6881, R2-SESSION-326, High).
- Second game, Stand Ground: only enemies in reach count and distance within reach plays no part; the lowest score of turn and class weight is taken, and of two equal ones the first in the actor list (R2-ENGINE-7491, R2-ENGINE-2176, High).
- Second game: the middle panel of an Inn frees its pictures at the close of the page in all three Inns (R2-ENGINE-6497, High, partially retracted: the name of the release at the Druids).
- Second game: with nothing, a foreign unit or a building selected the keys of the order letters (Move, Swarm and the rest) arm nothing and send nothing; there is no key for a patrol (R2-ENGINE-1178, High).
- Second game: the player's own hero is treated by the Retreat setting like a hired man: class byte 0, back-off 0, flight at 0, 10 or 30 percent, whatever he wields (R2-ENGINE-7492, R2-ENGINE-506, R2-ENGINE-1499, High).
- Second game: of two building slots in one script action or check the last is kept (R2-ENGINE-1680, High).

- Second game: the selected spell of a character file (section E +0x1c) is lost at a server load; the byte +0x78 of the unit's block is 0 afterwards (R2-SESSION-517, R2-ENGINE-2630, High).
- Second game: flag bit 0x40 of an item record is item +8, "just picked up"; a character file's reader drops it (R2-SESSION-516, R2-SESSION-671, R2-ENGINE-5972, High / Medium).
- Second game: a slider and a scroll bar have no click of their own; the Close button of the tip window clicks at the press like every button (EN) (R2-ENGINE-5963, R2-ENGINE-3933, High).
- Second game: a table row is found by its name byte for byte; the makers by name take the first match and `#create` the last, and of the shipped tables only Buildings has equal names (rows 77 to 79). A person's name is made ready before the compare (R2-ENGINE-7565, R2-ENGINE-301, R2-ENGINE-739, R2-ENGINE-2670, High; R2-ENGINE-739 partially retracted: the name is cut at its last dot).
- Second game: the Load and Save lists show a save cut short; cut at or before the label, it has the label of the file read before it, or a mix (EN) (R2-SESSION-1250, R2-ENGINE-438, High).
- Second game: LOAD of a save cut short says nothing of the file; cut before the client's mark it ends the program (Medium: read, not run), cut after it the game opens in part (EN) (R2-SESSION-1251, R2-ENGINE-439, High / Medium).
- Second game: a campaign save that cannot be written gives a system box without text and the game goes on; only a file that opens loses its old content (EN) (R2-SESSION-1249, R2-SESSION-1091, High / Medium).
- Second game: a click order for a sack that is gone is dropped without a word to any player; the unit gets a new group and goes on with what it did (R2-ENGINE-7566, R2-ENGINE-2977, R2-ENGINE-7007, High).
- Second game: a unit felled in mid-step keeps both cells of the step closed until its death routine or a raise; death opens both, a raise the second one; at health 0 a walker's body keeps them. A SAVE holds the marks, the occupant and the walk record, and a LOAD closes the same cells again (R2-ENGINE-7570, R2-ENGINE-1213, R2-ENGINE-1215, R2-ENGINE-1222, High / Medium).
- Second game: in the 14 mission saves that the original wrote in its own play the diagonal of the relation matrix is 0x12 for each player (R2-ENGINE-826, High).
- Second game: in the 25 saves that the original wrote in its own play the class byte of the Retreat setting is 0 in all 879 group members, 45 of them of the human player (R2-ENGINE-7492, High).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play, a Shield with a counter above 9600 does not run out: 10931 stood through 10540 timer calls and through SAVE and LOAD, while a Shield of 6043 fell by 1 at each call (EN) (R2-ENGINE-6183, Medium).
- Second game: seen in play, a `first|name` of 34 bytes is written cut to 32 and the character list still opens; one of 39 bytes is written with wrong flags and ends the program at the next opening of the list; one of 43 bytes ends it at Enter (EN) (R2-ENGINE-6140, Medium).
- Second game: seen in play, taking the robe off in the town shop leaves +0xa0 at the full largest mana; the first recompute in the mission takes it to 95 percent (EN) (R2-ENGINE-6146, Medium).
- Second game: seen in play, a number set in mission 10 is still at the hero in missions 20 and 30, its key chooses him, and the saves of the town and of the mission entry hold `Group1` (EN) (R2-ENGINE-6149, Medium).
- Second game: a saved mission keeps a cell event: the six bytes stand in the file and the cell moves units after LOAD (EN) (R2-ENGINE-1777, High).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game: seen in play, after LOAD of a save with a Darkness cloud its cells hold the plain cost; each step of a unit brings the factor 4 back to the cells around it, before it walks on them (EN) (R2-ENGINE-5341, Medium).
- Second game: seen in play, a person given by script action 19 is saved with middle flag byte 1 and has +0x204 = 1 again after LOAD (EN) (R2-ENGINE-5223, Medium).
- Second game: the loaded Outpost is not reached in the campaign, as both loads tried of such a save ended the program (EN) (R2-SESSION-503, High / Medium).
- Second game: a campaign save made on a map with dword 0x84 above 1 holds two texts of 256 bytes at the blob end, the server's first (EN) (R2-SESSION-017, High / Medium).
- Second game: no save of the campaign holds a Shop, neither of a town nor of a mission; its fields matter in network games only (EN, 36 saves) (R2-ENGINE-2455, High).
- Second game: a new hero stands at cell (0, 0) in the save of the first town; after a mission the town save keeps the last cell; byte +0x6c starts with whatever was in memory (EN) (R2-ENGINE-2457, Medium).
- Second game: an item's key and +0x47 stay the same through SAVE and LOAD; a traded piece may hold a key other than 0 (EN) (R2-ENGINE-2458, High / Medium).
- Second game: 164 of 353 items of the players in 36 saves hold a key other than 0, and several share one (EN) (R2-ENGINE-6150, Medium).
- Second game: of the 36 preference bytes only +0x1f and +0x20 are set; +0x20 becomes 25 at the first mission and stays through town, SAVE and LOAD (EN) (R2-ENGINE-2459, High / Medium).
- Second game: only the hero has a name at +0x80 in the saves, hired persons have none (EN) (R2-ENGINE-2460, Medium).
- Second game: a campaign save of a map with dword 0x84 above 1 stands in the load list as "Server Multiplayer save file." and both loads tried of such a save ended the program (EN) (R2-SESSION-1223, High / Medium).
- Second game: after LOAD of a town the server sends the hero first, then every member of the player's groups, the hero once more among them, all with the full mask (EN) (R2-ENGINE-2460, High).
- Second game, seen in play: the item of a death is the entry of the sorted list at the drawn index (the drop forced by a memory write) (R2-ENGINE-940, Medium).
- Second game, seen in play: a death on a closed ground cell leaves no sack; its item and gold are lost (the drop forced by a memory write) (R2-ENGINE-2910, Medium).
- Second game: Group dword +0x24 is x and y in 16 bits each, in 1/256 cell from the map build and in whole cells after the group's first turn; +0x26 is its upper half (R2-ENGINE-5851, Medium).
- Second game, seen in play: Group words +0, +0x24 to +0x28 and every unit's command post are the same after a SAVE and its LOAD (R2-ENGINE-823, Medium).
- Second game, seen in play: at a mission start every unit's command post is its own cell; none is zero (R2-ENGINE-824, Medium).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).
- Second game, seen in play: a won mission ends the hero's Shield, and that recomputes his largest health and mana (R2-ENGINE-5404, Medium).
- Second game, seen in play: a loaded Outpost has group 0, reload 120, no member and a count left to chance (R2-SESSION-503, Medium).
- Second game: such a save loads when it is written without the server's label (EN, one file, a word written) (R2-SESSION-1223, Medium).
- Second game, seen in play: a server alone (EN) whose own character file has 70,286 bytes ends by a fault when that player joins; with 527 bytes he joins (R2-ENGINE-5612, Medium).
- Second game, seen in play: a map-built Outpost starts with reload and count equal to the time of its entry, and +0xb8 equal to e3 less 1 when bit 0 of e2 is set, else -1 (R2-ENGINE-2484, Medium).

## Additional branch conditions

ROM2 EN local play, type zero at L2.10883 sends a numbered invalid-unit loading warning. Its map line has a 10000 ms head-of-queue duration, subject to eviction and inherited elapsed time. The line is an English warning, in both programs read, that names the unit number as invalid during loading. (R2-ENGINE-2283)

ROM2 EN with an admitted order 2, matching centre, no cell event and clear movement +0x98, the lift and stop precede idle targeting for every arrival phase. Failed routing can instead call the target search before completion. (R2-ENGINE-7566)
- Second game: a mission saved while a Fire Ball bursts (phase 7) can end the program at the LOAD, by a read before the object plane; one of six LOADs did (R2-ENGINE-7664, High / Medium).
- Second game, seen in play: no unit of mission 51 held order 0x18 (R2-ENGINE-5643, High / Medium).
- Second game, seen in play: a caster list saved empty was empty after the LOAD, and the standing towers did not cast (one run) (R2-ENGINE-2565, Medium).
- Second game, seen in play: the LOAD of a caster list calls the append once per saved element, 26 of 26 (R2-ENGINE-4201, High / Medium).
- Second game, seen in play: an attack click of a fighter on a casting tower gives a walk to a ground cell, never order 3 (R2-ENGINE-2980, High / Medium / Unknown).
- Second game: the script of mission 51 orders only three enemy groups; in one run with the camps killed by a code the battalion stayed in its camp to Mission Completed (R2-ENGINE-7674, High / Medium).
- Second game, seen in play: a fighter sent onto an enemy cell walks up and strikes under the move order (one mission); beside a peaceful person he stops (R2-ENGINE-7675, High / Medium).
- Second game, seen in play: a casting tower casts once per 16 ticks at a unit in reach; after it falls to a blow, and after a LOAD without its element, it is silent (R2-ENGINE-7676, High / Medium).
- Second game: no campaign script action of selector 14 or 17 (patrol) names a group with a druid; the six druids of mission 70, the one mission watched, kept their posts (R2-ENGINE-7677, High / Medium).

## Four actor fields before the first blow

LOAD restores completion +0x136, action +0x54 and mover +0x72. Token +0x18 becomes zero even if saved set. Zero completion blocks the progress exit test. Action zero and 27 both skip the actor arms. A live read of mover +0x72 remains uncertain. (R2-ENGINE-7685)

## Order words of a fallen unit

Before the next group pass SAVE holds zero +0x50 and +0x54 beside the 0xb8-byte command: attack victim at +0xc, escort subject at +0x10 with byte +0x70, or the own cell at +0 for self or veto. Unit words are old addresses. (R2-ENGINE-1696)

## EN target transitions

In EN the decrement to zero returns. On a later visit with nonpositive HP and spent count, HP at most -10 or movement type above 1 triggers death. The ordinary loop checks action 0x10 again after the step and can unlink in that visit. Script timing is Medium. — R2-ENGINE-3014

## Second game: a lost player, shop, orders, routes and fallen units

- Second game: SAVE writes a unit's own weight word and LOAD reads it back; nothing sums it again (R2-ENGINE-7741, High / Medium).

## ROM2 mission rules

- A mission gold drag reduces the visible purse. Escape and F1 through F3 appear to keep the sum in hand (Medium through dialog callbacks). SAVE writes the undebited World purse before a drop. (R2-ENGINE-7859)
- SAVE keeps unit +0x64 after book recovery. A weapon spell triggered by a blow can replace and clear it. Other clears occur on initialization, copy, rebuild, disposal, item release, cancellation, reset and victory under the listed conditions. (R2-ENGINE-7865)

## Fresh entry and saved controls

Fresh entry skips saved Selection and both IsOpen values. The mission view can retain an open pack through town if its children are unchanged (R2-ENGINE-670).
