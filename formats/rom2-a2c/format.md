<a id="rom2-character-file-a2c"></a>

# ROM2 character file (`.a2c`)

Every statement about a loader, writer or field below is read in EN `allods2.exe` unless it names RU; the RU loaders
are compared in the Loaders section.

A ROM2 character is a standalone file named `<decimal id0><decimal id1>.a2c`.
It is a magic dword and six sections, each with a 16-byte header, a per-section
scramble and a doubling checksum. Section A is the identity, name and unit
choice; B the client's copy of the Player kill-grade block; C the nine client
hotkey entries; D the worn items; E the stats, money, spells and skill
experience; F the bag (names Medium). — R2-SESSION-022, R2-SESSION-416, R2-SESSION-514,
R2-SESSION-515, R2-SESSION-516, R2-SESSION-517

## File

```text
u32 0x04507989
A  tag 0xAAAAAAAA  52 bytes
B  tag 0x55555555  byte-run coded, decodes to 2,560 bytes
C  tag 0x40A40A40  nine hotkey entries
D  tag 0xDE0DE0DE  worn-item list (name Medium)
E  tag 0x41392521  0x34 field bytes plus pad bytes
F  tag 0x3A5A3A5A  bag item list (name Medium)
```

The name is the two identity dwords from section A in decimal; the
character-creation routine fills them from a performance counter value.
— R2-SESSION-022

## Reader and writer

The EN reader accepts the sections in any order. It returns 0 on a wrong magic,
an unknown tag or a checksum mismatch, and 1 at the end of the file; a section
the file lacks is returned as null, and a repeated tag replaces the earlier one.
Each section lands in one static buffer. B is run-decoded with no bound on its
decoded length. The reader tests no stream read result and compares no section
length with its static buffer (A, C and B's decoded length are all unbounded).
— R2-SESSION-512

The EN writer first reads an existing non-empty file; if that read fails it
writes nothing. It then replaces each section its caller passes, keeps the
others, and needs an A from one of the two. It writes A, B, C, D, E and F in
that order, each only when present, with a fresh random 15-bit key per section
and random E pad bytes. Opening for writing happens before the A test, so a call
with no A on a missing file may leave an empty file (Medium). — R2-SESSION-513

## Section header

| Offset | Width | Field |
|---:|---:|---|
| 0 | 4 | tag |
| 4 | 4 | length of the stored body; for E the writer stores `0x34 +` the key's bit count, one less than the bytes written when key bit 13 is set, and the reader ignores it |
| 8 | 2 | zero |
| 10 | 2 | key, 15 bits |
| 12 | 4 | checksum |

— R2-SESSION-022, R2-SESSION-513

## Scramble and checksum

For every section except E, each stored byte `i` is XORed with bits 16 to 23
of a 32-bit register that starts as `key | key << 16`, shifts left one bit per
byte and has `key` ORed back in after every 16th byte. The checksum is
`c = c * 2 + byte`, 32-bit, over the plain bytes; for B the writer takes it over
the run-coded bytes. Only the last 32 bytes affect the result, so a verifying
checksum excludes error only there. — R2-SESSION-022, R2-SESSION-512,
R2-SESSION-513

## Section A

| Offset | Width | Field | Claim |
|---:|---:|---|---|
| 0 | 8 | identity pair `id0`, `id1`; the file name | R2-SESSION-022 |
| 8 | 4 | list key: the client list keeps a file whose value matches the application's; creation stores the application value; the server writer stores 0 | R2-ENGINE-1840, R2-SESSION-514 |
| 0x0c | 32 | name, NUL-terminated; the client splits it at a bar character into two strings | R2-SESSION-514 |
| 0x2c | 1 | flag; bits 6 and 7 pick the unit row `Start_MF` (0), `Start_MM` (0x40), `Start_FF` (0x80), `Start_FM` (0xc0) in the client loader, the creation template and the server loader | R2-SESSION-514, R2-ENGINE-2630 |
| 0x2d | 1 | unit byte +0x4b | R2-SESSION-514 |
| 0x2e | 1 | unit byte +0x23c | R2-SESSION-514 |
| 0x2f | 1 | client field; a new character's first file holds 5 (creation stores 1, the Detail Accept ORs 4); the server writer stores 4; the Esc write clears bit 0 | R2-SESSION-514, R2-SESSION-670 (partially retracted: the staff of a new mage) |
| 0x30 | 1 | client field; the rename stores N of a `:N` name suffix (1..16, else 0); the server writer stores owner byte +0xa44; the next join asks for this number, and the server loader does not read it | R2-SESSION-514, R2-SESSION-910 |
| 0x31..0x33 | 3 | not read by the client or server loader bodies read; Unknown | R2-SESSION-514 |

Cross-reference (R2-ENGINE-2157): a mission started from one map constructs owners with `+0x38` cleared when Session `+0x74` is nonzero (set by mode below 2 or by map dword 0x84 above 1; Medium, R2-ENGINE-108, R2-ENGINE-334); the join refuses a character outside the bound read from map dword 0x88 (Medium for that identity, R2-ENGINE-1842); party placement draws from a drop list at Session `+0xc0` whose writer is not found; a Player without a hero joins with no party; a campaign mission is marked and targeted only for records on the `scenario.dll` available list (R2-ENGINE-430) and entered through the 0x468 case (R2-ENGINE-523), and IsMissionAvailable has no client caller (Medium, R2-ENGINE-421), so no further availability test is shown.

The server loader reads only +0x2c, +0x2d and +0x2e of A (Medium). After a client load
the join submit reads +0x2f bit 0: set sends the statistics packet 0x48, clear uploads the file. Byte +0x30 is the player
number that the next join asks for (0: any). — R2-SESSION-514, R2-ENGINE-2630, R2-SESSION-910

## Section B

`u32 outBytes`, then packets. Opcode below 0x80 copies that many literal bytes;
0x80 and above repeats the next byte `n & 0x7f` times. — R2-SESSION-022

## Section C

Nine entries, each `u16 kind`, `u16 value`, `u32 n` and `n` bytes: the client's
nine hotkey entries, written by the client and read back by the client loader.
Nine entries with `n` = 0 make the 72 bytes both measured files hold. The
server loader ignores C. Medium that the entries are the hotkey entries at every
load. — R2-SESSION-515

## Sections D and F

A 9-byte header with the payload length as `u16` at offset 7, then records:

| Part | Width | Field | Claim |
|---|---:|---|---|
| item word | 2 | item word +0x40; zero is an empty item; `(word >> 8) & 0xf` is the class that picks the item constructor | R2-SESSION-516 |
| flags | 1 | bit 0x80: low six bits are the count; else bit 0x20: count 1, low four bits are an effect-unit count n; else a `u16` count follows | R2-SESSION-516 |
| skipped | 4 | only with bit 0x20 | R2-SESSION-516 |
| effects | 2 per unit | type byte and value byte; types 0x29 and 0x2c..0x30 take two units and two more bytes | R2-SESSION-516 |

D holds 12 records (unit +0x74, +0x78 and slots 3..12 on the server writer), each
passed to unit slot +0x44 by both loaders; that they are the worn items, and that
F is the bag, is Medium. Only the server loader reads F. Both measured files hold 12 D records and no F
record. — R2-SESSION-516

Which form the EN serializer writes for each item:

| Item | Flags | After the flags | Bytes |
|---|---|---|---|
| empty slot (word 0, quantity 1) | 0x81 | nothing | 3 |
| no effects, or type 3 or 4, or quantity 0; quantity below 0x40 | 0x80 \| quantity | nothing | 3 |
| the same, quantity 0x40 or more | 0 | u16 quantity | 5 |
| any other item | 0x20 \| n | u32 price (item +0x1c), n units | 7 + 2n |

An effect of tag 1 gives no unit; tag 0x29 adds the unit 0x32 and the effect's byte +0x42 and sets flags bit 0x10;
tags 0x2c..0x30 add the tag again and byte +0x41. The 0x20 form stores no quantity, so a stack of such an item loads as
one. A nonzero item +8 sets flags bit 0x40, and the serializer then clears item +8. The server writer writes no
+0x4d byte. A player removal that writes the hero with no time test is inferred to be the leave (Medium); no write to
disk by the server writer has been observed. — R2-SESSION-671

## Section E

16 fields; a pad byte precedes a field when its key bit is set. The reader's
chain undoes the stored form in this order, each step using the already decoded
earlier fields; the writer applies the exact inverse. The checksum covers the
decoded 0x34 bytes.

| Offset | Width | Pad bit | Decode | Holds | Claim |
|---:|---:|---:|---|---|---|
| 0 | 4 | 0 | `^ 0x1529251` | Player +0xa48 | R2-SESSION-517 |
| 4 | 4 | 1 | `+ f0*5 + 0x13141516` | Player +0xa4c | R2-SESSION-517 |
| 8 | 4 | 2 | `+ f1*7 + 0xabcdef` | Player +0xa58 | R2-SESSION-517 |
| 12 | 4 | 3 | `^ 0x17ff12aa` | Player +0xa54 | R2-SESSION-517 |
| 16 | 4 | 4 | `+ f0*3 - 0x21524542` | Player +0x3c, money (Medium); 1000 in a new file only if that file is a new character's first (Medium) | R2-SESSION-517, R2-ENGINE-1853 |
| 20..23 | 1 each | 5..8 | b5 `+ low byte of (f4*0x11 + f0*0x13)`; b6 `+ b5*3`; b7 `+ b5 + b6*5`; b8 `+ b5*7 + b7*9` | writer: unit word less its bonus byte (+0xd4..+0xd7 on the server writer); loaders: the word; unit words +0x84..+0x8a, the four base stats (names Medium) | R2-SESSION-517 |
| 24 | 4 | 14 | `- 0x10121974` | spell mask: bit s for each filled book slot s >= 1 | R2-SESSION-517 |
| 28 | 4 | 13 | none | byte +0x78 of unit +0x1c4, the selected spell; a server load loses it | R2-SESSION-517 |
| 32..48 | 4 each | 9..13 | g0 `^ 0xdadedade`; g(i) `- g(i-1)*0x771` | unit +0x240..+0x250, skill experience | R2-SESSION-517 |

The client loader reads every field except +24 and +28. The meanings of Player
+0xa48..+0xa58 and of the unit +0x1c4 byte are Unknown. — R2-SESSION-517

## Loaders

Section use read in the two loader bodies:

| Section | EN client loader | EN server loader |
|---|---|---|
| A | required | required |
| B | never read | copied into Player +0x44 when present |
| C | read when present | never read |
| D | read when present | required |
| E | required | required |
| F | never read | read into the bag when present |

In the EN client loader body the local for B is only passed to the reader. A
read of the static buffer `L2.08755` by other code was not searched; that no
other path fills client +0x3f70 from a file is Medium (census of displacement
and immediate forms). The 0xba and 0xb3 receipts change the copy. — R2-ENGINE-1852, R2-SESSION-416, R2-ENGINE-1271

A missing A, E or D makes the EN server loader return 0 and the join is refused. The loader sets no bound on the
statistics, skills or money; it drops the Start unit's items, fills a slot for each D record with a nonzero word, puts
F into the bag and sets health and mana to their maxima. When the server keeps its own files (Session +0x1a8 = 0,
+0x74 nonzero) it reads `chr\<player name>\<id0><id1>.a2c`, or `<id0><id1>.a2c` for an empty name, and ignores the
upload. — R2-ENGINE-2630

RU `a2server.exe` does the same for a file without D: its reader `L2.19422` stores 0 in every out-parameter and fills
D only in the `0xde0de0de` arm, and its loader `L2.12154` returns 0 when the reader's result, A, E or D is 0, before it
reads any field. What the joining player then gets from `a2server.exe` is Unknown. — R2-SESSION-891

The RU `allods2.exe` loader `L2.01819` matches the EN loader in all 712 instructions after masking hexadecimal values
of five or more digits. RU `a2server.exe`: 645 of the 712 EN instructions equal; the RU window has 755. It names the
hero from A+0xc, and its one direct caller loads the server's own file; no upload path to it is found by direct
references (Medium). — R2-ENGINE-2631

The EN client loader also sets the character's map-level bounds from E. It derives the five skills from the skill
experience at E +32 to +48 and takes the largest, m. The lower bound L is 1 for m up to 50, 2 up to 75, 3 up to 95,
else 4; the upper bound U is 1 for m up to 25, 2 up to 50, 3 below 90, else 4. The client's join request carries L
and U in bytes 2 and 3 of its packed dword. The EN join refuses with code 0xe ("too strong") when +0x1cc (Medium: map
dword 0x88) is below L and with 0xf ("too weak") when it is above U, after the Player loop left `[ebp-0x14]` at 0 and
when +0x1cc is not -1. Medium that the request reads the bounds of the loaded file: the two objects are matched by
their fields, not by a read store; New Character creation stores L = U = 1 in the list object. — R2-ENGINE-2633,
R2-ENGINE-1842, R2-SESSION-670 (partially retracted: the staff of a new mage)

## Client writes

Each write passes only the sections below; an existing file keeps the others.
Events are Medium: the bodies and their section sets are read; which player
step reaches them, and the reading of the arguments of `L2.08764` and
`L2.06472` as key codes, are not.

| Event | Sections passed | Claim |
|---|---|---|
| result of the app +0x36c screen other than 0x446 (Accept 0x445 by R2-ENGINE-283 on the New Game route; on the multiplayer route the Detail Accept, R2-SESSION-670), mode not 2 | A, B, C, D, E | R2-ENGINE-1854, R2-SESSION-670 (partially retracted: the staff of a new mage) |
| rename | A | R2-ENGINE-1854 |
| key 0x1b of `L2.06472` when app +0x404 is 1 and the mode is not 2 | A, E | R2-ENGINE-1854 |
| hotkey assignment | C | R2-ENGINE-1854 |
| 0xb3 or 0xba receipt outside mode 2 | B | R2-SESSION-416 |
| two pump arms of the application object (client by inference, Medium; message types Unknown) | D; F | R2-ENGINE-1854 |
| unit update arm `L2.00138` (app +0x5d8 not 2, unit +0x1b8 has 0x20, mode not 2) with a record mask holding any of 0x22100000 | A, E | R2-ENGINE-1854, R2-ENGINE-4444 |
| the same arm (app +0x5d8 not 2, unit +0x1b8 has 0x20, mode not 2) with a mask holding any of 0x1f00 (Medium: fields +0x240..+0x250), only when GetTickCount minus `this+0x110` (stored from `timeGetTime`) exceeds 15,000 ms | A, E | R2-ENGINE-1854, R2-ENGINE-4444 |
| message 0x67 when `L2.04502` returns nonzero (mode not 2) | A, E | R2-ENGINE-1854, R2-ENGINE-4444 |

Among the E8 rel32 candidates of `L2.06536` (byte scan, not decoded; indirect calls not covered) none saves on time
alone (Medium; R2-ENGINE-4444); R2-ENGINE-2170 reads a second timed save in the award tail (X nonzero, Session +0x74
set, GetTickCount above 15,000).

Neither the creation routine nor its template contains a call of the writer or
of any routine that calls it; their callees were not followed, so that creation
writes no file is Medium. A new character's first file is the Detail-screen
write, holding A, B, C, D and E and no F. — R2-ENGINE-1853

## New multiplayer character

The EN Detail Accept ORs 4 into list object +0x30 and, when the mode is not 2,
runs the full write. The new file holds (Medium where marked):

| Field | Value |
|---|---|
| A +0 | the creation identity pair |
| A +8 | the application list key |
| A +0xc | text 1 of the pre-create screen, or text 1, a separator string (unread, Medium) and text 2 before its `:` |
| A +0x2c | the pre-create code shifted left by 6: 0, 0x40, 0x80 or 0xc0 |
| A +0x2d | client object +0x28: the chosen face (R2-ENGINE-5226 as amended) |
| A +0x2e | the chosen skill, else the Start unit's +0x23c |
| A +0x2f | 5 |
| A +0x30 | N of a `:N` suffix of text 2 when 1..16, else 0 |
| E +0..+0xc | 0 |
| E +0x10 | 1000 |
| E +0x14..+0x17 | the preview unit's four statistics after the template |
| E +0x18 | client object +0x1c: 0 (R2-ENGINE-5226 as amended) |
| E +0x1c | client object byte +0x118: 0 (R2-ENGINE-5226 as amended) |
| E +0x20..+0x30 | the preview unit's skill experience +0x240..+0x250 |
| B | the client copy +0x3f70, which creation zeroes |
| D | from the static buffer: three header bytes the template's copy does not write, two zero words, the records' length, then the preview unit's 12 worn records (unit +0x74, +0x78, slots 3..12) |
| C | the nine entries the list object holds: the last loaded file's, or its initial entries (Medium) |
| F | none |

The preview unit is the creation template's Start unit after the chosen
statistics and the chosen skill at 20. That no other writer of the static
buffer runs between the template and Accept is Medium. — R2-SESSION-670 (partially retracted: the staff of a new mage)

The full write reads no application field for D: it passes the address of the static buffer, which the template's
copy fills (in the branch where unit virtual +0x30 returns nonzero, Medium). The buffer's constructors write offsets
+4..+9 and the three words, not the three header bytes at buffer +0xa..+0xc; a 0x76 bag message built earlier in the
process leaves a unit word at +0xa and 1 or 2 at +0xc there. Each record follows the serializer forms of the Sections D
and F table. The preview hero wears what the Humans template load equips (Medium: R2-ENGINE-2281) from its Start
row: Iron Long Sword, Iron Plate Cuirass, Iron Plate Boots, Iron Plate Bracers, Iron Scale Gauntlets and Hard Leather
Mail for a fighter; Uncommon Robe and Uncommon Cloak for a mage, whose staff is that of the chosen skill (Medium:
R2-ENGINE-2281). The slot of each item, and so which of
the 12 records hold one, is Unknown. — R2-SESSION-672 (partially retracted: the staff of a new mage)

A `BlCh` (`0x68436c42`) first dword marks a different variant whose flags at
offset 0x4c drive a cleanup scan; its writer was not found. — R2-SESSION-022

## Multiplayer list and server copy

The EN multiplayer character list reads every `*.a2c` of the current directory, checks the magic
and the checksum, takes the name from section A +0xc and keeps the file only when A +8 equals an
application value (+0x3d8, the dword of message 0xe, R2-ENGINE-5231; an A +8 of 0x529c0291 or 0xbaadf00d is first replaced
by +0x3d8). It orders the kept files by file time and appends one text entry; OK on that entry
runs the creation routine, which creates a new character in memory and writes no file (callees unread, Medium).
Medium that the entry means "new character". — R2-ENGINE-1840, R2-ENGINE-1853

The kept files are listed newest first by the last-write time of the find record (Medium for the field's identity);
a file with a time equal to a kept one goes after it. The appended last row is `main.txt` line 120, `New Character`
in EN (Medium that the text table entry is that line). RU: line 120 of the RU `main.txt` is `Новый персонаж`; that the
RU list appends entry 0x78 is unread (Medium). In application mode 2 the list
holds that row alone. — R2-ENGINE-2634, R2-ENGINE-1840

The EN in-process server character writer requires Session +0x1a8 zero and +0x74 nonzero; the map build
stores `0x84 > 1` there, the server init stores `mode < 2`, other writers are unclassified, and
whether a loose root map reaches the map build is Unknown (Medium). It writes to
`<base>chr\<owner +0xa70>\<id0><id1>.a2c` when the owner's +0xa70 string is non-empty, else to
`<id0><id1>.a2c`, through the same file writer. It passes sections A, B (owner +0x44), D, E and
F and no C, so an existing file keeps its C; the A and E fields are in the tables above. Medium that `<base>` is ChrBase. Which
other events call the writer is unresolved. At EN death, the checked unit must equal its owner's hero. Its post-bag state and the incremented owner counter reach the writer before HP is set to -50. On the EN return path the XP penalty runs later (Medium for the order in play).
The RU dedicated death block increments owner +0xa54 and passes the victim to L2.08813 before setting HP to -50. That routine reads owner +0x3c and +0xa54, unit +0x240..+0x250, equipment slots and the bag. Field meanings and the RU write interpretation are Medium. The committed RU death excerpts omit L2.08820..L2.08821. The RU return XP step depends on the server mode (mode names Medium; which caller is the return tick is Medium; the arm runs only when actor byte +0x13c is above 0): the 9/10 scaling for mode 0 and unlisted values as in EN, XP kept for mode 3, and in modes 1 and 2 the helper stores skill 70 with the final skill Unknown (R2-ENGINE-1909). EN Shop buy and sell call the server writer when more than 15000 ms have passed since owner +0xa74, the last write time; the writer returns unless Session +0x74 is nonzero and +0x1a8 is zero, and other call sites exist (R2-ENGINE-1911, R2-ENGINE-1841). Successful writes and the next write after return are Unknown. — R2-ENGINE-1868, R2-ENGINE-1841, R2-SESSION-514,
R2-SESSION-516, R2-SESSION-517

The experience award ends with an automatic save: when the award is not returned early, the amount is nonzero and
Session +0x74 is nonzero, it reads
KERNEL32 GetTickCount, subtracts the owner's last-save time (client owner +0xa74, RU `a2server.exe` owner +0xa7c) and
calls the character writer only when the unsigned difference is above 15000 ms (`cmp 0x3a98`, `jbe` skips). The raise
branch and the no-raise branch both reach the test, so a skill rise is not a condition. Read in EN and RU
`allods2.exe` and in the RU `a2server.exe` copy of the award, which also returns at entry when a global dword is
nonzero (meaning unread). — R2-ENGINE-2170

The writer resets that time first: RU `allods2.exe` past its Session +0x1a8/+0x74 guard, RU `a2server.exe` with no
guard, each stores GetTickCount in the owner's last-save field before any other call (RU windows not read to the
writer's return). Which process runs the award in a network game is Unknown. — R2-ENGINE-2171

## Relation to the save

The save's Player body carries a 2,560-byte raw block of the same size as
section B. The identity is inference (Medium for the object identity). — R2-SESSION-020

Section B is the client's copy of that block (client +0x3f70). Both receive arms that
update the copy (0xba: the whole run-coded block; 0xb3: one byte) rewrite section B alone
unless application +0x5d8 is 2, and character creation clears the copy. — R2-SESSION-416,
R2-ENGINE-1271

When a client uploads a character file (message 0xbe) for a Player without a hero, the EN server
copies the file's section B into Player +0x44 and sends 0xba, which rewrites the client copy.
— R2-ENGINE-1711, R2-SESSION-512

## Placement defence and absorption (additions)

A placed creature's defence `+0xbe` and absorption `+0xc0` at placement come from its Units row; the EN builder reads no map record word for either field (the record replaces only the health pair `0x24`/`0x26`, R2-ENGINE-2153; words `0x0a` and `0x20` have no reader found, R2-ENGINE-2501, R2-ENGINE-1801; Medium). The EN stat reader stores each through the word cursor reader, which skips the store only when the row dword is -1 and otherwise keeps its low word, so a row value of 0 is stored. The Units-arm difficulty branch (Session `+0xd8` not 1 or 2, Session `+0x74` 0) then adds 50 to the defence word in 16 bits with no clamp and writes no absorption. High for the EN listings, Medium for later writers before play (later writers of `+0xbe` and `+0xc0` are the protection fold, R2-ENGINE-2234, equip, R2-ENGINE-2719 and R2-ENGINE-405, the Human recompute, R2-ENGINE-321, and action 34, R2-ENGINE-1450 and R2-ENGINE-2212); a row value of -1 leaves the constructor's 0 (R2-ENGINE-5792, amending R2-ENGINE-2917).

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

## Divergence answers: hire placement, thresholds, raised unit (additions)

- A hire that joins the owner list is placed by party placement when the join flag is set (Medium for a campaign hire; the flag in a campaign is unread); Fire is from older claims (R2-ENGINE-3706).

- Session +0x74: the creator is called with 2 at both campaign starts, 0 at host start and restart, and app +0x5d8 at one more site; init's store +0x74 = (mode < 2) and the map build's (type-0 dword 0x84 > 1) are older claims' (Medium); the callers of L2.00283 are unread (R2-ENGINE-3708).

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

## Shop deal writer calls and the RU strength refusals (additions)

The EN Shop buy and sell arms do not test the deal's result: they call the character writer only when more than
15000 ms passed since owner +0xa74, refused deals included, and a new Player's +0xa74 is 0 (R2-ENGINE-4132; Medium
for the store census and that a writer pass reaches the disk). The RU join sends the English join texts of
R2-ENGINE-1842 for code 0xe (37 characters) and 0xf (35 characters); their log tails and the two RU a2server strings
(23 and 21 characters) are English too. The RU join repeats the test in a second block unless L2.17625 returns 4
(R2-ENGINE-4134; Medium that the second block serves a matched Player and for the server's codes).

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

Hotkey cells (R2-ENGINE-5641, amending R2-SESSION-779): a campaign New Game neither clears nor loads the nine cells, so they are zero in a fresh process and keep the old bindings after a campaign in the same process (Medium, no run).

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

## Relation row 0, server map time and arena limit, hero return, purse, roster sweep and Church transport (additions)

- A registration writes, of row 0 and column 0 of the relation matrix, M[n][0] (the Player's +0x2c byte, 0 when it is
  2) and M[0][n] = 1; its loop writes row n and column n for each present i from 1 to 69, then M[n][n] = 0x12. A Player
  left at number 0 would have every store land in row 0 and column 0. RU `allods2.exe` is masked-equal to EN
  (R2-ENGINE-4580; amends R2-ENGINE-2073).
- RU `a2server.exe`, once in 16 frames: when the current `[Maps]` entry E has a value and E x 60000 minus the elapsed
  milliseconds is between 0 and one 16-frame step (unsigned) while the map is not marked ended, the index advances and
  wraps to the first entry, 0xc3 goes to every connection and the map is marked ended; the next map is the name at the
  new index. E is trunc(v x 60.0), so v counts hours (Medium) (R2-ENGINE-4581; amends R2-ENGINE-3052 and R2-SESSION-507).
- Before that change, gametypes 0 (cooperative) and 3 (arena) send message 0x92 code 0xc with the seconds left to every
  connection at each whole minute below 11 minutes and every 15 seconds in the last minute; gametypes 1 and 2 send
  none (R2-ENGINE-4582).
- Arena (gametype 3): when ArenaTimeLimit (minutes; below 1 means none) x 60000 is not above the arena's elapsed time,
  with the map not ended, the server sends 0x5c, writes and clears the score table, restarts the arena time and sets
  word +0x94 (health: Medium) to -50 on every unit of each human Player; it tests no flag of a started fight and does
  not change the `[Maps]` index (a map load from an unread part is not excluded) (R2-ENGINE-4583).
- At a fallen hero's return a Player that holds a unit gets that unit back; the RU server's producer reaches its
  new-character build only from a Player with no unit. Whether the returning Player still holds its unit is Medium
  (R2-ENGINE-4584; amends R2-ENGINE-1909).
- A Player made or reused with purse 0 gets 1000; a loaded character file then sets the stored purse, 0 included
  (load order: Medium). The RU server has one more, unconditional 1000 store in an unidentified arm (R2-ENGINE-4585;
  amends R2-SESSION-131).
- The multiplayer character list deletes no file; a "BlCh" file fails its magic test and stays unlisted. A sweep that
  deletes "BlCh" files whose dword at 0x4c has bit 0 set and bit 2 clear exists in EN and RU; neither holds a
  direct reference to it (R2-ENGINE-4586, R2-ENGINE-5614; amends R2-ENGINE-1852).
- Transport kind 4 is Winsock; the other kinds open COM objects. The Multiplayer Church acts only under kind 4, so under
  a COM provider a use does nothing after the kind test (R2-ENGINE-4587; amends R2-ENGINE-2632 and R2-ENGINE-3083).

Second-game saves set 2 (EN): a stack of 0 to 63 is stored in the flag byte and a larger one as 16 bits; the bound 15 applies only to the effect units of an
enchanted item, and a count above it would alter the flags (R2-ENGINE-5287). A timed event within 15000 ms of the last write is dropped, with no
later write of its own; the writer returns unless Session `+0x74` is not 0 and `+0x1a8` is 0 (R2-ENGINE-5285).

## New character after a game, section B and the server key (additions)

EN `allods2.exe`, static reads.

- **After a joined game.** Leaving deletes the client's unit object. A New Character then gets a new one, so E +0x18 and E
  +0x1c are 0. A +0x2d is the chosen face. Without a click it is the face of the character loaded or played last (Medium).
  D bytes 0..2 stay 0 in a process that has hosted nothing (Medium). — R2-ENGINE-5226, amending R2-SESSION-670
  and R2-ENGINE-3730, which is partially retracted
- **Section B.** A join that loads the file copies its 0xa00 bytes to Player +0x44, the count array the unit cards read. A new
  character joins by its statistics and brings zeros; the campaign takes the counts from the SAV only. That the counts of a
  file reach that mission's cards is Medium (no run). — R2-ENGINE-5225
- **First write.** A Player's last-write time is 0 until the first write, so the award's 15000 ms gate, which runs only when
  Session +0x74 is not 0, passes on a machine up for more than 15 s. The award that writes the file runs in the process that ticks the server, not in a joined client (Medium).
  Mode 0 is a joined client and mode 3 a server-only process, which corrects the partially retracted R2-ENGINE-1845. — R2-ENGINE-5220, amending
  R2-ENGINE-2170
- **Server key.** +0x3d8 filters `*.a2c` files only. Displacement 0x3b8 has no non-stack operand in EN and RU `allods2.exe`
  and RU `a2server.exe`; it is the first game's offset. — R2-ENGINE-5231, amending R2-ENGINE-2794 and R2-SESSION-778

## Escort end, building swing, tick order and map rows (second game)

- The RU character list compares file times as the EN one does (R2-ENGINE-2634): equal times stay in find order. App +0x5d8 (RU +0x63c) gets 2 in two routines, each with one direct caller: new campaign and menu LOAD (R2-ENGINE-5467, High / Medium; amends R2-ENGINE-2634).

- Second game: a hosting client (EN; Medium for the RU record) reads its own character file with no length compare: past 65,538 bytes it overwrites a text array, past 66,082 the connection object; in play the EN server then ends by a fault (R2-ENGINE-5612, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).
- Second game: no relative branch, stored address or RVA reaches the sweep of flagged character files in RU or EN; that it never runs is Medium (R2-ENGINE-5614, High / Medium, amending R2-ENGINE-4586).
- Second game: in EN and RU the number of a `[maps]` entry limits a map's time in the server-only mode to number x 57600 session ticks; its parser has no key for a game type or another time limit (R2-ENGINE-5616, High / Medium).
- Second game: the RU client shows notice codes 0xc and 0xd as a countdown for 5000 ms, keeps the arena score through 0x5a, 0x5b and 0x5c and leaves the map on 0xc3; the EN client has no arm for them (R2-ENGINE-5617, High / Medium, amending R2-ENGINE-4582 and R2-ENGINE-4583).
- Second game: no direct branch or stored address in the RU server reaches its own-file loader (that it never runs is Medium); a hero comes in the join record, and a bad one is refused with code 5 (R2-ENGINE-5620, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).
- Second game: a client that is removed by record 0x97 or loses its link closes its windows, ends the mission and opens the session window of its transport; no page tells why (Medium). The RU server has the arm of the Multiplayer Church (R2-ENGINE-5613, High / Medium, amending R2-ENGINE-5436 and R2-ENGINE-1913).
- Second game: in the arena of the RU server a kill of a person by a living person gives the killer 1, allies included; a death by a monster, or by a killer who has fallen, takes 1 from the dead. The key `fraglimit` of `[settings]` sets the limit; the shipped files have none (R2-ENGINE-5760, High / Medium, amending R2-ENGINE-5617).
- Second game: the arena's result window is centred, with a title by the reason (1 score, 2 time), the players by falling score, the own row in another colour. The -50 of the round's end does not reach a hero whose fall is over (state 0x10): he left the owner's unit list; his score is cleared and he asks for the return as usual (R2-ENGINE-5761, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4583, partially retracted: when a living hero dies).
- Second game: unit word +0x94 is the current health and +0x96 its maximum: the damage object subtracts the blow from it (R2-ENGINE-5762, High, amending R2-ENGINE-4583).
- Second game: the countdown line plays `Sfx15` "message" and has the common colour of message lines, white by default (R2-ENGINE-5763, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: the RU server loads the next `[Maps]` entry by itself after the last human Player is gone, in a new session; the clients have to join again. The server-only mode of the EN `allods2.exe` goes to its main state (both Medium) (R2-ENGINE-5766, High / Medium, amending R2-ENGINE-5616, R2-ENGINE-4581).
- Second game: `allods2.exe` sends no countdown, in its server-only mode neither (R2-ENGINE-5767, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: a message without a part 1 for the hero opens with "Nothing to say"; Ok goes on to part 2 when there is one (R2-ENGINE-5833, High / Medium, amending R2-ENGINE-2759).

- Second game: the new campaign's hero holds 11 in +0x50 from his constructor until the entry into mission 10, where the party placement `L2.01851` leads to the store of 12 in `L2.02686`; Player +0x10 and +0x14 are the 64-bit performance counter read when the character is made (Medium) (R2-ENGINE-5850, High / Medium, amending R2-ENGINE-4103, R2-SESSION-599).
- Second game: the multiplayer character page prints section E +0x10 as gold, +0 as Monsters Killed, +4 as Players Killed and +0xc as Died; nothing for the New Character row (R2-ENGINE-5858, High / Medium, amending R2-SESSION-517).
- Second game: Rename on the multiplayer character page edits the text after the bar in the row itself; the limit is the width (under 198 points), Enter stores, Escape drops, and an ending `:N` with N from 1 to 16 is cut and stored as a number (R2-ENGINE-5860, High / Medium, amending R2-ENGINE-3932).
- Second game: in the multiplayer character list the top and bottom pictures of the column do not move with the rows; they light only under the pointer when there is a row above or below; New Character is drawn in the common ink; when the pictures light is read in EN only (R2-ENGINE-5861, High).
- Second game: the network New Character page changes the face by two 32 x 32 arrows of the hero panel at (481, 205) and (599, 205); each release steps one list per class and sex and wraps; before a click, with the record's face 0, the start row's face stands, the list's first (Medium) (R2-ENGINE-5900, High / Medium, amending R2-ENGINE-5226).
- Second game: the character list's arrows are 80 x 60 at (280, 0) and 80 x 52 at (280, 392); a press moves the selection one row and stops at the ends; RU lights them as EN does (R2-ENGINE-5901, High, amending R2-ENGINE-5861).
- Second game: the name field of the multiplayer character list is in font4, x 216 to 422 of the page, 20 high. In EN no routine tests the length: first part, bar and name of 32 bytes or more write over the flags of the character file, of 36 over the class too, of 40 over a saved pointer (the end of the program: Medium); RU cuts the typed name to 11 characters (R2-ENGINE-6140, High / Medium, amending R2-ENGINE-5860, R2-ENGINE-3932).
- Second game: after an arena round (reason 3) the RU client closes its connection as the window opens; after OK the mission ends and the connect window opens, where the player must press OK; no routine read joins the next map by itself (Medium) (R2-ENGINE-6141, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761, R2-ENGINE-5766).
- Second game: a player who leaves by the menu and one who loses his link get the same mark, Player +0xa50; no leave record was found (Medium). The hero is gone 14 to 29 ticks after the server sees the end of the link (Medium); over Winsock the mark is the clock + 300, about 4800 ticks more (EN) (R2-ENGINE-6142, High / Medium, amending R2-ENGINE-5992, R2-ENGINE-3083, R2-ENGINE-5613).
- Second game: the RU client draws score record 0xc2 in a panel at (10,20) that key W toggles in a score game from the server list; in the arena F2 or control 5 of the game menu opens the full list (R2-ENGINE-6259; the older clause on a button of the panel is retracted) (R2-ENGINE-6144, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761).
- Second game: notices 0x100 to 0x107 of the runes are rows 0xc2 to 0xc9 of patch.txt; units of the map players `Red` and `Blue` count kills for the sides; who takes a sack with a rune gets the rest of the sack (RU) (R2-ENGINE-6145, High / Medium, amending R2-ENGINE-5615, R2-ENGINE-5863, R2-ENGINE-5760).
- Second game: the kill counts of a character file reach the unit card: the server copies section B to the Player and sends the block after the load and again at the entry to the map; a class with 2 or more opens at once (seen in play: Medium) (R2-ENGINE-6266, High / Medium, amending R2-ENGINE-5225).
- Second game: the number a player asks for at the next join is byte A +0x30 of his own `.a2c`; the server's loader does not read that byte and no client routine stores the given number (Medium: a server that keeps characters in the same folder overwrites the file) (R2-SESSION-910, High / Medium, amending R2-SESSION-514).
- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. In EN, the victory and next placement paths leave it set. Roster lookup accepts the bit after redeployment (Medium given successful placement) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- Second game (RU client): a row of the arena's full list is "place. name" at the left and the score at the right edge; the panel has one line, "own place/number of names own name", and the own score apart at its right edge, or before the start patch.txt row 0xb7 or 0xb6 (R2-ENGINE-6439, High, amending R2-ENGINE-6144 [a button of the panel and the unit under the flag partially retracted]).
- Second game: the pictures of the Inn's and the shops' panels, arrows, buttons and keeper are read at each visit and freed at the close. While a shop is open the ground of its page is filled black from y 388 down, before the controls are painted (what stays visible of it: Medium) (EN; RU bodies compared) (R2-ENGINE-6497, High / Medium).
- Second game: EN: each opening of the generator page shows the first figure and keeps the difficulty. A default name is replaced by line 20 of `npcnames`, always the same (R2-ENGINE-6791), an empty one stays. In a network game a return from the sheet loses the typed name, statistics, skill and face, not the clan line; a clan line without ":" leaves the old player number. The RU routines of the opening differ in field offsets only (R2-ENGINE-6552, High / Medium; its random name is withdrawn by R2-ENGINE-6791).
- Second game (EN = RU): every OK of the character page builds a new hero from the figure. So after a return from the sheet statistics, skill and face are the figure's first ones again; outside the campaign only the clan line and the difficulty stay (R2-ENGINE-6552, High).
- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).
- Second game: a second game in the same run finds the rule tables and the server settings of the first, and after a LOAD may find old quest entries of the server (Medium). The world's lists are emptied at the end of a session; the loading of a new map deletes all quest entries (R2-ENGINE-6558, High / Medium).

- Second game: the lists of numbers in the client part of a save (selection, groups, projectile numbers, spell shortcuts, fog) are always written as lists of 4-byte numbers, also for one number or none, so they come back as saved; an empty group is left out and read as empty (R2-ENGINE-6730, High / Medium).
- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
- Second game: the parts of a shop answer a number: 2 the hero's row, 4 the deal table, 5 to 8 the shelves, 100 the keeper, 101 the buttons; the order that moves an item carries the numbers of both places and is not sent when an item is put back on the shelf it came from; 100 and 101 move no goods; when the pointer comes to the keeper the lit button is taken back (R2-ENGINE-6734, High / Medium).
- Second game: the record of an order cannot be overrun by its count; a map part, a word list and an item list longer than their room (65,536, 131,072 and 32,768 bytes) reach other data of the program 2, 2 and 1 bytes further on, for the item list also the object list, the unit registry and the rules; only bytes that wait on the line are written, and no sender with such a length was found (Medium) (R2-SESSION-1035, High / Medium).
- Second game (EN): the reader of the packed part of an `.a2c` file stops at the length of the part, not at the size the part states; more bytes run past the memory asked for, with fewer the rest is what the memory held (effects: Medium) (R2-SESSION-1107, High / Medium).

- ROM2 EN the eight individual strings and the eight text tables have separate end callbacks. The table end guards each call with its own bit. (R2-ENGINE-6558)

Section E +0x1c is the selected spell. A server load loses it. Message 0x46 selector 4 toggles it. Party placement preserves it and the range routine reads it (R2-ENGINE-2042, R2-ENGINE-2995, R2-ENGINE-2692). (R2-SESSION-517)

EN equip and removal can both reach Human +58 via generic effect children independently of a weight quotient change. An individual armour taking this path is Medium. (R2-ENGINE-2966)

## Static cases and limits


- EN hosted server normally supplies zero and New Character copies it (R2-ENGINE-5231), assuming no computed write to the server global. (Medium, R2-SESSION-778).

- EN own-file join after a crash can succeed after matching map-start cleanup. A readable surviving lock still blocks it. (Medium, R2-SESSION-776).


## ROM2 conditions in play

- EN accepts 39 narrow i letters, but a nonempty suffix can safely use only 30 bytes minus the prefix length. At combined lengths 32 and 36 the terminator overwrites flags and class respectively. RU truncates the suffix to 11. The saved file and its reopening were not read. (R2-ENGINE-6140, R2-ENGINE-5860, Medium).
- RU server Human return with positive +13c restores five bases, clamps each to 0 through 100 and adds its modifier. Modes 1 and 2 give base 70, mode 3 uses retained XP, mode 0 uses reduced XP. (R2-ENGINE-1909, Medium).


## Static findings and limits

EN, Medium for successful template item resolution. Fresh C has nine empty keys. A previous file read supplies its keys until edited. D is rebuilt for each preview. Fighter slots 1/7/8/9/10/12 predict Iron Long Sword, Hard Leather Mail, Iron Plate Cuirass, Iron Plate Bracers, Iron Scale Gauntlets and Iron Plate Boots. Mage 1/7/8 predict the staff of the chosen skill with power 20, Uncommon Robe and Uncommon Cloak. Other slots carry word 0 and flag 0x81. See R2-SESSION-670, R2-SESSION-672 (partially retracted: the staff of a new mage).

EN, High for the record distinction. Ordinary potion counts survive, including 64. Effect records restore quantity one and skip the stored price. Tag 1 is omitted. Medium for the final loadout because worn items are equipped again. An unchanged round trip for all fields is ruled out. See R2-SESSION-671.

EN, Medium for other screens assuming continued rendering. No immediate in-mission removal on the traced path. The hero can remain through a blocked send or retry until removal with 0x97 after the clock passes the mark. Winsock adds 300 clock steps. DirectPlay TCP/IP stops a client over 65536 queued bytes; equality alone passes. Delay depends on link and scheduling. See R2-ENGINE-5992.


- Second game: with an open quest of the Inn its page has no offer: About quest opens nothing, sends nothing and makes no direct sound, the first plaque reads `Cancel quest` and the second is empty (EN) (R2-ENGINE-3930, R2-ENGINE-3931, High).
- Second game: the middle panel of an Inn frees its pictures at the close of the page in all three Inns (R2-ENGINE-6497, High, partially retracted: the name of the release at the Druids).
- Second game, arena: a living hero who gets the -50 of a round's end dies when his fall is over; with a monster as last attacker his player's score word is then -1 while the list still shows 0 (R2-ENGINE-5760, R2-ENGINE-5761, High; R2-ENGINE-5761 partially retracted: when he dies).

- Second game: a new network mage enters with the staff of the chosen skill: Fire Arrow, Ice Missile, Lightning, Diamond Dust or Drain Life with power 20, the man with an Uncommon Wood Staff, the woman with a Wood Staff (R2-SESSION-672, R2-SESSION-670, High, partially retracted: the staff of a new mage).
- Second game: the selected spell of a character file (section E +0x1c) is lost at a server load; the byte +0x78 of the unit's block is 0 afterwards (R2-SESSION-517, R2-ENGINE-2630, High).
- Second game: flag bit 0x40 of an item record is item +8, "just picked up"; a character file's reader drops it (R2-SESSION-516, R2-SESSION-671, R2-ENGINE-5972, High / Medium).
- Second game: a character file is written without a word; no use asks for the text row for it by a fixed number (Medium: computed rows) (R2-ENGINE-7540, High / Medium).
- Second game: a slider and a scroll bar have no click of their own; the Close button of the tip window clicks at the press like every button (EN) (R2-ENGINE-5963, R2-ENGINE-3933, High).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play, a `first|name` of 34 bytes is written cut to 32 and the character list still opens; one of 39 bytes is written with wrong flags and ends the program at the next opening of the list; one of 43 bytes ends it at Enter (EN) (R2-ENGINE-6140, Medium).
- Second game: seen in play, a new character always starts with the first face of the list for his class and sex; no face carries over from a listed or an earlier character (EN) (R2-ENGINE-5226 as amended, Medium).
- Second game: the face arrows of the New Character page stand at y 445 to 477 of the 640 x 480 page, the panel's 205 to 237 counted from its top at 240 (EN) (R2-ENGINE-5900, Medium).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game: seen in play, the character file is also written in a campaign mission whose map has dword 0x84 above 1 (EN) (R2-ENGINE-1841, Medium).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).
- Second game, seen in play: a character file's kill counts open the unit cards at the start of a network map, before any kill (R2-ENGINE-6266, Medium).
- Second game, seen in play: section B of the character file stands in the client's block of counts at the start of the map (R2-ENGINE-5225, Medium).
- Second game, seen in play: a server alone (EN) whose own character file has 70,286 bytes ends by a fault when that player joins; with 527 bytes he joins (R2-ENGINE-5612, Medium).
- Second game, seen in play: a caster list saved empty was empty after the LOAD, and the standing towers did not cast (one run) (R2-ENGINE-2565, Medium).
- Second game, seen in play: the LOAD of a caster list calls the append once per saved element, 26 of 26 (R2-ENGINE-4201, High / Medium).
