<a id="rom2-alm-map-m7r0--identity-survey"></a>

# ROM2 ALM maps (`M7R\0`)

ROM2 ALM extends the typed ROM1 map container with record types 10–12 and
versioned metadata/placement fields. The preserved versions are 1300 and
1600. The primary loader accepts versions through 1600 and requires at least
three records. — R2-ASSET-002, R2-ASSET-003, R2-ASSET-020

<a id="result"></a>

## File and record headers

| Offset | File header (20 bytes) | Record header (20 bytes) |
|---:|---|---|
| 0x00 | Magic `M7R\0` | u32 tag |
| 0x04 | u32 header length, 20 | u32 header length, 20 |
| 0x08 | u32 dataSize | u32 declared payloadSize |
| 0x0c | u32 recordCount | u32 typeId |
| 0x10 | u32 formatVersion | f32 record scalar |

Integers are little-endian. Installed dataSize is `4*W*H+72`, with W/H at
type 0 payload `+0/+4`. Installed maps carry the types once each in order
`0,1,2,3,5,11,4,9,8,6,7,10,12`. This order and count are installed values;
the loader's switch has cases 0..12 and a non-rejecting default.
— R2-ASSET-002, R2-ASSET-003, R2-ASSET-017, R2-SESSION-010

Every installed map of both games has one tile, height and object record of 2, 1 and 1 bytes per cell (ALM-420, High).

## Payload extents

| Type | Extent at versions 1300/1600 | Count source or rule |
|---:|---|---|
| 0 | 660 actual bytes; declared size 644 | Fixed/versioned metadata programme |
| 1 | 2×W×H | u16 Tiles cells |
| 2, 3 | W×H each | Byte planes |
| 4 | 20 or 28 bytes per element | Type0 object count; 28 when `kind==0x21 \|\| (kind&0x1000000)!=0` |
| 5 | 76×nPlayers | Type0 player count |
| 6 | 48×nUnits | Type0 unit count |
| 7 | ROM1 three-counted-array grammar | Counts in this payload |
| 8 | ROM1 variable loot-record grammar | Count in type 0; modern head 20 bytes |
| 9 | Counted elements, grammar in [Type-9 records with mode mask 4](#type-9-records-with-mode-mask-4) | Count in this payload |
| 10 | 16×meta[+0x30] | Flat array at map+0x310 |
| 11 | 12×meta[+0x34]+84×meta[+0x38]+12×meta[+0x3c] | Arrays at map+0x338/+0x324/+0x34c respectively |
| 12 | 28+28×meta[+0x40] | Fixed head at map+0x374; array at map+0x360 |

Type4 `kind` is at element `+0x08`. Its bit-24 extension test is not
version-gated; do not replace it with a low-byte comparison. Type5 comprises
four leading fields of widths 4,4,4,32 and sixteen u16 diplomacy entries:
`4+4+4+32+16*2=76`.
— R2-ASSET-018, R2-ASSET-019, R2-ASSET-020, R2-ASSET-021,
R2-ASSET-022, R2-ASSET-023

The campaign type7 grammar is exactly consumed for all 46 maps per preserved
root. Full-word operation values, compilation and the supported added arms are
specified in [Campaign scripts](script.md). — R2-ENGINE-041

The installed script census covers 142 maps: EN 13 loose and 46 campaign,
RU 37 loose and 46 campaign. Campaign actions/checks agree at 1334/986 per
root; triggers differ, EN 715 / RU 714. Both campaigns use 29 ordinary action
IDs and 19 ordinary check IDs, plus full word 65538 in both lists.
— R2-ASSET-247, R2-ASSET-248

The script companion specifies all 184 trigger offsets: a 128-byte prefix
(label interpretation Medium), three check-ID pairs, four action IDs,
three comparison codes and the flag DWORD at+0xb4. Both loaders bulk-copy
the trigger; unlike nodes, it has no field permutation. Compiler use of the ID-map node,
prefix consumers and the flag of a zero-condition trigger remain open (no reader of the
prefix was found by a census of direct accessor calls, Medium); the miss path
of the ID map is read (find or insert, node value Unknown). — R2-ENGINE-1316, R2-ENGINE-1453, R2-ENGINE-1681

Every occurring ordinary ID is mapped through both dispatch tables.
Twenty-seven action and nineteen check bodies per root are read to RET;
the bodies of actions 33 and 34 are read (R2-ENGINE-1450); their delegated effects are Medium. Local map-slot/Session-DWORD/relation
stores, delegated action calls and check operands are specified at their
individual confidence boundaries. Unread helpers do not establish complete
player effects. — R2-ENGINE-1312, R2-ENGINE-1313, R2-ENGINE-1314,
R2-ENGINE-1315

Of the 27 check bodies per root (EN check 27 read to `L2.09860` only), only checks 2 and 22 read the fourth scalar p3,
and none hands its operand record on (High for 26 bodies and the read part of check 27; Medium for the rest); check 22
takes a cell and two bytes (R2-ENGINE-1450). Check 2 is the one four-corner area test among the check bodies (Medium
that no other record carries a rectangle; see [script.md](script.md)). — R2-ENGINE-2134

The final effects of actions 12, 13, 16 to 24, 28 to 30, 32 to 34 and 38 are read
at their own grades and listed in the action table of [script.md](script.md);
the shipped action 21 and 24 nodes and their triggers are tabulated there too.
— R2-ENGINE-1740, R2-ENGINE-1741, R2-ENGINE-1742, R2-ENGINE-1743,
R2-ENGINE-1744, R2-ENGINE-1745, R2-ENGINE-1746, R2-ENGINE-1747,
R2-ENGINE-1748, R2-ENGINE-1749, R2-ASSET-379; the bag message of actions 12,
13 and 38 is list id 2 of message 0x76 (R2-ENGINE-1747 amended, R2-ENGINE-2671)

The packed full-word action's downstream consumer remains Unknown.
No stored parameter among all 142 maps is 8000..9999, although the action
compiler and executor have a positive deferred-reference path. Its pointer
array producer and return meanings are unproved. Map-result safe limits
remain Unknown and differ from the separate scenario bank's initialized
span. The check compiler marks the same path and no check handler read addresses it
(Medium; R2-ENGINE-1684), and no vector-method consumer of the word-65538 collection was
found in the population named (Medium; R2-ENGINE-1683); the collection is the Session +0xc0
drop list that party placement reads (R2-ENGINE-2650). — R2-ENGINE-1317, R2-ASSET-249, R2-ENGINE-1318, R2-ENGINE-1319

<a id="byte-planes-and-the-client-fog"></a>

## Byte planes and the client fog

The client copies the type 2 plane, W×H signed bytes, as its height plane:
one byte per tile cell, index `y*W+x`, the same index as the u16 fog words.
The header reader (EN `L2.02735`, RU `R2.0003`) copies 20 bytes and puts `typeId`
at `[ebp-0x34]` unless its by-value header argument carries `0x3e8` at its fifth
dword; the skipped case is not read (Medium). Switch arm 2 (EN `L2.07463`, RU
`L2.07464`) fills `asset+0x14`, and client map builder EN `L2.01385` / RU
`L2.01386` copies `asset+0x14` to `client+0x10` (High in both roots). — R2-ENGINE-645, R2-ENGINE-1666

Every 32nd client tick, when `[L2.00989]` is zero, the client clears fog
bit 0x4000 in all W×H words and calls each client object's stamp slot (EN
census; the RU bodies are equal and the RU callers of the stamp are
unread). A unit whose cell word differs from its last stamped one is also
stamped from its per-tick update, so a stamp can come before the 32nd tick
(Medium; whether it does for the first frame is Unknown). The stamp slot
runs the stamp for the static class and, through a wrapper, the unit
class. The stamp walks rings 1..19 around the object's cell with a budget of
`(sight >> 1) + 64` at the centre. Each
cell's budget is its predecessor's (one step back along x, along y or
diagonally) minus the step cost `trunc(128*sqrt(i²+j²)/max(i,j))` (128 on
an axis, 181 on the diagonal) and minus the cell's type 2 height less the
centre's. Cells with x or y below 7 or above W−8 or H−8 are skipped. A ring
with no positive cell ends the walk. — R2-ENGINE-643, R2-ENGINE-644,
R2-ENGINE-645

Light and Darkness lower the sight word that seeds this walk through a Medium chain
(R2-ENGINE-1240, R2-ENGINE-644); the unit sender carries the changed word to the unit's own
player; for Human and Humanoid units with word +0xe in 0x21..0x3f another player may receive it
(Unknown) (High for the arms, Medium for the reach, the delivery and the fog link).

For each cell whose budget stays positive the stamp ORs 0xc000 into the 2×2
fog words at that cell and its +x, +y and +x+y neighbours. The figure is
offset by `trunc(size/2)` cells from the walk centre, so it lies on the walk
centre for one-cell bodies. An object is drawn only when the bitwise OR of
the top two bits of the four words of its 2×2 block is 0xc000 (the unit
routine also tests byte +0x184, +0x1b8 and the owner gate). —
R2-ENGINE-646

The stamp runs only for owners whose word in the client player table has
the value bit 0x8. No type 5 diplomacy entry of the first mission map has that bit;
the client gets it from the server's relation words. By the relations of the installed maps (EN 59, RU 83)
no placed static opens fog for map player 1 at the start: his own statics are kind 33
with scanRange 0 (column Medium), and no owner whose word toward him has 0x10 has a static. — R2-ENGINE-648, R2-ASSET-162,
R2-ENGINE-5675 (High / Medium)

For the first mission map (`10.alm`, 80×80, identical in EN and RU) and a
hero at 11/41 with sight 1648 (the unmodified Start_MF template), a stamp
uncovers 155 cells over x 7..18 and y 35..48; sight 1617 gives 154
(Medium). The refresh stamps no earlier than the 32nd tick; what the first
frame holds is Unknown. — R2-ENGINE-647,
R2-ASSET-162

<a id="cell-planes-bridges-and-plane-load"></a>

## Cell planes, bridges and the plane load

Types 1, 2 and 3 are 2×W×H, W×H and W×H bytes in all 59 EN and 83 RU installed
maps. Above the 10-bit tile index a type 1 word holds only bit 0x2000; type 2
holds 0..127 (no negative value); type 3 holds 0 or one of 191 values from 1 to
209. — R2-ASSET-261

The loader allocates and reads type 1 as W×H×2 bytes whatever its record
says. It reads type 2 by its own size field and type 3 by the size field of
the last type 2 record, so a writer gives type 3 the byte count of the type 2
record and places it after it; the type 3 size field is not read. The results
of the stream reads are not tested. EN and RU bodies are masked-equal
(R2-ASSET-129). — R2-ENGINE-1338

The loader stores codes at map +0x8c: 1 before the stream opens (the final value 1
does not tell a failed open from a load that ran), then bad magic 2, fewer than three
records 3, version above 0x640 4; after the record loop a missing type 1 gives
5 and a missing type 2 gives 6, and a missing type 3 becomes a zero buffer of
the type 2 size. No value of a plane is checked in the bodies read (Medium).
The client's map build accepts the map only when the type-2 pointer at
map+0x14 is nonzero. Otherwise it picks a message by the status, logs it, frees
the map and returns 1 (EN; the RU and server builds have the same test and switch; the logged text is shown only in
mode 3 by R2-ENGINE-858, Medium for the display gate and for the caller's exit 5, EN). In the 40 instructions read after
each of the other direct callers of the map constructor (three per root and the server) no instruction has a +0x8c or
+0x14 operand, and no row of the 0x8c scan within eight instructions follows any constructor call. The least map
the build accepts is the magic, at least three records, a version up to 0x640
and a type-2 record (Medium for the whole least-map sentence). — R2-ENGINE-1339, R2-ASSET-020, R2-ENGINE-2139,
R2-ENGINE-2140

The terrain build then reads each cell at y×W+x and writes the plane at
+0x10000 with stride 256: 1 for type 1 bit 0x2000, for tile class 8 and for
`(tile & 0x300) == 0x200`; 5 for a nonzero type 3 byte, stored last; the type 2
byte goes to +0x944f4. Only bytes are set, never cleared. The border routine
then writes 0x1f over the 8-cell ring of the plane, so a 5 stored there from
type 3 is overwritten; the type 3 buffer itself is unchanged. Server tile
classifier EN `L2.06958` / RU `L2.07473` (High in both roots; writes no height
plane) decodes `tile = word & 0x3ff`: for `(tile & 0x300) == 0x200` it returns
class `1` if `(tile & 0xf) == 4` and `((tile & 0x30) >> 4) == 1`, else `9` for
`low < 8` (terrain byte `8`) and `0xff` for `low >= 8`; otherwise for `low < 14`
it reads weight `w` (`1..5`) from `this+0x540a6 + mid*16 + low`, class pair
`(c0, c1)` from `this+0x54126 + grp*2`, and blends `T[c0]`/`T[c1]` from
`this+0x54146` (`T[0] = 255`; `T[1..10]` are the destinations of the 10 `[Terrain]`
reads of R2-ENGINE-1472, code defaults `8, 8, 9, 14, 6, 12, 11, 16, 8, 6`; their
values come from `map.reg` only if the config object is built from the file, Medium
there) by `w` (`w=1: T[c1]`;
`w=2: (T[c0]+3*T[c1])>>2`; `w=3: (T[c0]+T[c1])>>1`; `w=4: (3*T[c0]+T[c1])>>2`;
`w=5: T[c0]`), returning `c0` if `w > 2` else `c1` (per-map distinct `u16` sets:
530 EN and 589 RU values in groups `0..12`; EN equals RU in all 173 instructions of
the routine). — R2-ENGINE-1340, R2-ENGINE-1341, R2-ENGINE-1472, R2-ENGINE-1665

| `mid` | Offset | Weights `low = 0..13` | Claim |
|---:|---|---|---|
| 0 | `+0x540a6` | 2, 3, 2, 4, 3, 4, 2, 2, 2, 2, 4, 4, 4, 4 | R2-ENGINE-1665 |
| 1 | `+0x540b6` | 3, 5, 3, 3, 1, 3, 2, 4, 2, 2, 4, 2, 4, 4 | R2-ENGINE-1665 |
| 2 | `+0x540c6` | 2, 3, 2, 4, 3, 4, 2, 4, 2, 2, 4, 2, 4, 4 | R2-ENGINE-1665 |
| 3 | `+0x540d6` | 5, 5, 5, 5, 5, 5, 2, 2, 2, 2, 4, 4, 4, 4 | R2-ENGINE-1665 |

| `grp` | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 12 | Claim |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `(c0, c1)` at `+0x54126 + grp*2` | (2,1) | (5,1) | (4,1) | (7,1) | (6,1) | (5,6) | (3,7) | (8,6) | (10,1) | R2-ENGINE-1665 |

Tile classes per `word & 0x3ff` value, as the arithmetic above gives them (1024 values; "installed" counts values
present in an installed map of either root; bytes are the terrain bytes stored at `+key`, with the code defaults and
with the shipped `map.reg` costs of R2-ASSET-383, Medium that the engine applies them). Within a group the class is `c0` for weight above 2 and `c1`
otherwise, so tiles of one class share a terrain byte only when their weight blends agree. Every value of groups 8 to
11 (`(tile & 0x300) == 0x200`) and the 35 class-8 values set the cell's plane `+0x10000` byte to 1 in the terrain build
(R2-ENGINE-1340; R2-ENGINE-1805 composes that value as closed to kind 1 units and open to kinds 2 and 3, Medium); class 9
occurs only in groups 8 to 11. Groups 13 to 15 receive no class-pair store; their class is Unknown and no installed cell
uses them.

| Class (`[Terrain]` key) | Values | Installed | Bytes, defaults | Bytes, shipped | Plane `+0x10000` = 1 | Claim |
|---|---:|---:|---|---|---:|---|
| 1 Land | 130 | 80 | 7, 8, 9 | 7, 8, 9 | 4 | R2-ENGINE-2150 |
| 2 Grass | 35 | 34 | 8 | 8 | 0 | R2-ENGINE-2150 |
| 3 Flowers | 35 | 35 | 9, 10 | 8 | 0 | R2-ENGINE-2150 |
| 4 Sand | 35 | 25 | 11, 12, 14 | 11, 12, 14 | 0 | R2-ENGINE-2150 |
| 5 Cracked | 70 | 40 | 6, 7, 9 | 6, 7, 9 | 0 | R2-ENGINE-2150 |
| 6 Stones | 77 | 31 | 10, 11, 12, 13 | 10, 11, 12, 13 | 0 | R2-ENGINE-2150 |
| 7 Savanna | 56 | 43 | 9, 10, 11 | 8 | 0 | R2-ENGINE-2150 |
| 8 Mountain | 35 | 23 | 14, 15, 16 | 14, 15, 16 | 35 | R2-ENGINE-2150 |
| 9 Water | 124 | 84 | 8 | 8 | 124 | R2-ENGINE-2150 |
| 10 Road | 35 | 23 | 6, 7 | 6, 7 | 0 | R2-ENGINE-2150 |
| 0xff (`T[0]`) | 224 | 3 | 255 | 255 | 128 | R2-ENGINE-2150 |
| none (groups 13 to 15) | 168 | 0 | - | - | 0 | R2-ENGINE-2150 |

A displacement census (every instruction of the executable sections whose displacement or immediate is a start offset
`0x540a0..0x54150`) of EN and RU `allods2.exe` and RU `a2server.exe` finds 102 rows per image: the constructor's 85 table
stores, 12 classifier reads, the terrain build's read of `T[0]`, one read of `+0x5414b` (CostCracked, the byte a
refreshed building cell takes; the refresh in EN and RU `allods2.exe`, in RU `a2server.exe` the read at `L2.10251` in
the routine whose nearest prologue is `L2.10252`, not read) and three touches of the separate dword `+0x540a0`; no
other reader (Medium; a pointer formed without the displacement or a bulk copy is outside the census). A scan of
printable ASCII strings of 6 or more characters in every section, pattern `^(Cost|Pass)[A-Z][a-z]+$` case-insensitive,
finds the ten `Cost*` keys of R2-ENGINE-1472 in each image and no `Pass*` key, so the `Pass*` entries of the shipped
`map.reg` are named by no literal string (Medium that nothing reads them). — R2-ENGINE-2151, R2-ENGINE-1472

RU `a2server.exe` holds the terrain build `L2.10235` and the classifier `L2.10236`, masked-equal to EN `L2.03175` (214
of 214 instructions) and `L2.06958` (173 of 173) under an address mask (callee and jump-table identity not compared), with the constructor's 85 table
stores equal in order; the server's `map.reg` source is unread. — R2-ENGINE-2152

Type-3 plane readers: client map builder EN `L2.01385` / RU `L2.01386` zero-fills
`client+0x14` (`W×H` bytes) and copies only the interior rows `y = 8..H-5`,
columns `x = 8..W-9` from `asset+0x10` (High; the readers of `client+0x14` are
in R2-ENGINE-5587). On the server, byte `5` (`0x01 | 0x04`) in
`+0x10000`/`+0x20000` blocks footprint masks `0x41` (kind 1) and `0x44` (kind 2)
and admits `0x82` (kind 3) at `L2.02720`/`L2.03523` (Medium composition).
Blizzard cell validity EN `L2.02717` / RU `L2.01700` admits `(x, y)` iff
`8 <= x <= W-9` and `8 <= y <= H-9`, reading only type-0 `W` and `H`
(`+0x50000`, `+0x50004`) and clamping out-of-band coordinates (High in both
roots); that no other check gates Blizzard placement is Medium, because the routine
is shared with Summon positioning (R2-ENGINE-789) and its other callers are unread.
Other readers of the type-3 plane are not excluded. — R2-ENGINE-1667, R2-ENGINE-1668

The type-3 byte is the number of a map object. 0 is no object; v is row v - 1 of `graphics\objects\objects.reg`, whose File
and Index choose the picture. The registry has 192 rows, equal in both roots, and no two rows share File and Index. The client reads
the plane through the getter `L2.13499` (RU `L2.21256`) in the map draw, the sound scan, the cell marks and a projectile
effect. A row with a DeadObject is drawn as that object once the cell is marked as burnt. The pass does not depend on the
value: the terrain build tests the byte for nonzero only. The planes of the installed maps hold 191 values, 185 of them
inside the rectangle the client copies; 209 has no row and fills 11 cells of map 52, all outside the part the client copies, so nothing is
drawn there. — R2-ENGINE-5587, High / Medium, amending R2-ENGINE-2135

The route search (RU `L2.05174`, EN `L2.05175`) floods a word grid at +0x30000 + 2 × key from the unit's cell. With
its flag 1 (walk and approach, Medium) it tests plane +0x10000. With flag 0 (repath) it tests plane +0x20000, which
the terrain build fills through a copy call whose body is unread (R2-ENGINE-1340) and which R2-ENGINE-809 rebuilds
with occupancy bits and structure masks. A neighbour is skipped when its plane byte AND the unit's mask byte (0x41, 0x44
or 0x82 for unit kinds 1, 2 and 3; Medium for the live mask) is nonzero. A unit of size 1 tests the 8 neighbours; a
larger unit tests a 3 × 3 neighbourhood through the footprint test. A step costs, for kind 1, the terrain byte
at +key straight and one and a half times it diagonal (rounded down), and for other kinds 2 straight and 3
diagonal; a neighbour's word is replaced when the new cost is below it. No worker or helper read takes the type-2
byte (+0x944f4); `L2.03871`, `L2.05228`, `L2.05231`, `L2.05229`, `L2.02566`, the stand-in and the callers of the
search are unread (Medium; as of the cited claims, the RU bodies of `L2.05231`, `L2.05229` and `L2.05228` were read later). — R2-ENGINE-1804, R2-ENGINE-871, R2-ENGINE-809

What each value of plane +0x10000 as the terrain build stores it closes, for flag 1 (Medium composition; the flag-0
plane is not derived here):

| Cell content | +0x10000 | Kind 1 (0x41) | Kind 2 (0x44) | Kind 3 (0x82) | Claim |
|---|---:|---|---|---|---|
| type-1 bit 0x2000; tile class 8; `(tile & 0x300) == 0x200` | 1 | closed | open | open | R2-ENGINE-1805 |
| nonzero type-3 byte | 5 | closed | closed | open | R2-ENGINE-1805 |
| 8-cell border ring | 0x1f | closed | closed | closed | R2-ENGINE-1805 |
| a cell none of the three stores touches | 0 (initial value and other writers of +0x10000 not read here) | open | open | open | R2-ENGINE-1805 |

The table is the test of one cell. A unit of size 1 applies it to each of 8 neighbours; a larger unit applies it to
every cell of its size × size footprint from the neighbour's key (RU `L2.08532`), so a neighbour is closed when any
footprint cell is closed. A unit whose virtual +0x20 is not 1, 2 or 3 keeps mask 0x41 (R2-ENGINE-809) and takes the
step cost of the other kinds. — R2-ENGINE-1805, R2-ENGINE-1804

Tile class 8 is group 7 (`(tile & 0x3c0) >> 6 = 7`) with weight above 2: `low` in {1, 3, 4, 5, 10, 11, 12, 13} for
`mid` 0, {0, 1, 2, 3, 5, 7, 10, 12, 13} for `mid` 1, {1, 3, 4, 5, 7, 10, 12, 13} for `mid` 2 and {0..5, 10..13} for
`mid` 3. In the route-search workers and helpers read (RU eight workers and the footprint test, EN three workers) a terrain
byte of 255 (class 13 and above) enters only kind 1's step sum and no test closes a cell on it; `L2.03871`,
`L2.05228`, `L2.05231`, `L2.05229` and the stand-in are unread (Medium; as of the cited claims, the RU bodies of `L2.05231`, `L2.05229` and `L2.05228` were read later). What a unit of
each kind does on these cells in play is Unknown. — R2-ENGINE-1805, R2-ENGINE-1665

The loader and the build compare no plane size with W×H and no value with a
range (Medium). All 142 installed maps are square and none is wider than
256. What a short plane or a map wider than 256 columns does in play is
Unknown. — R2-ENGINE-1342

A type 4 element of kind 0x21 or 0x1000021 carries two extra dwords, an extent
rectangle (EN 41, RU 170; kind 0x25 never occurs). That such an element is a
bridge is the working label of this experiment (Medium; no string or caller was
read). Under the footprint the game reads (next paragraph; e0 columns by e1 rows
from the anchor cell, R2-ENGINE-2658) no type 1 bit marks its cells (Medium). The editor's
creator (EN, 256 instructions read) leaves through a jump outside the part read
for an x or y below 8 or an extent reaching W−8 or H−8, builds the object, and
writes no cell plane in the part read; whether the id it searches is the new
object's id is not read, and what the rest of the editor writes is Unknown.
— R2-ASSET-262, R2-ASSET-263

Cross-reference (R2-ENGINE-2156): in the second game, the loader's type-4 branches (EN, RU) send the Shop, Inn and Pointer kinds to their own object types and every other kind to the plain Building path, and kind 0x21 reads the size extension; the EN client map build gives kinds 0x21 and 0x25 nine-piece objects and every other kind a static object, and the EN state-15 arms branch on 29 placed kinds (Medium that no other kind reader exists).

The game reads the two extra dwords. The loader keeps their low words at element +0xa and +0xc, and RU
`a2server.exe` does the same and passes them to the init that kind 0x21 reaches, whose stores and order are those of the
EN Building init. The EN Building init takes their low bytes a and b as the size when a + b is above 0: a columns along
x and b rows along y from the anchor, every cell registered to the building (EN client; the RU server's cell
registration is unread). With +0x64 = 0 and +0x68 = -1 the rule tested by the setter does not exclude any cell of the
rectangle. In EN the map build allocates the terrain object before it calls the type-4 pass (Medium for the order: the
terrain build call is read from a committed claim, not from a listing), and a refresh of a cell entry the registration
creates clears the plane bit values 1 and 4 (bit positions 0 and 2), the two that make up the value 5 a nonzero type 3
byte gave the cell; whether a unit may enter such a cell is Medium (the refresh clears them only where it creates the
entry) and not run. The client keeps both values in its kind-0x21 object, and one of its methods
picks one of nine pieces per cell from them (Medium that it draws the bridge). — R2-ENGINE-2136, R2-ENGINE-2137,
R2-ENGINE-2138

Size origin and readers: the anchor is the element's cell (x >> 8, y >> 8), kept in the object's position, and the
rectangle runs a cells toward larger x and b cells toward larger y; RU `allods2.exe` registers through routines equal to
the EN ones (Medium for the RU type-4 pass arguments). Of the 22 uses of map list +0x390 per root of `allods2.exe`, only the type-4 pass
and the client map build read the element words +0xa and +0xc; the teardown frees each element unread; the RU server's own pass over the list (R2-ENGINE-2136) is not censused. The Building and
Pointer arms and the client's kind-0x21 and kind-0x25 builders take the two words, the Shop and Inn constructors take 0
and 0, and only kind 0x21 elements carry nonzero words, so every other kind takes its size from its row. Copies of the
two values (Building +0x60 and +0x61, the client object's +0x144 and +0x148) have readers not censused. — R2-ENGINE-2658

<a id="unit-record-type-6"></a>

## Unit record (type 6)

Each 48-byte record becomes a 0x54-byte row in the map's unit list. The
row slot is where the program keeps the field; readers are named where
the read bodies show one. The table holds for versions 1300 and 1600, the
two in the installed campaign maps; the block read below version 0x44c
uses other fields.

| Offset | Width | Row slot | Use |
|---:|---|---:|---|
| 0x00, 0x04 | i32 | +0x00, +0x04 | x, y; shifted right by 8 into the placement call (the 1/256 tile unit is Medium) |
| 0x08 | i16 | +0x08 | read by the mission-load row loop, as a lookup index into a collection whose record chooses the object build; no actor-builder read (Medium); not the person's class: in 95 installed Humans-arm records it differs from the typeID of the row 0x14 names (R2-ENGINE-2654) |
| 0x0a | u16 | +0x0c | no reader found in the census of 21 references and of the 7 direct calls of the row routines per root (Medium); the RU server's builder equals the EN builder and does not read it either (Medium that nothing else does), so the builder takes no branch on a 0 (R2-ENGINE-2653); 0..7, 0 only in the person arm (R2-ASSET-313, R2-ENGINE-1510, R2-ENGINE-1801) |
| 0x0c | u32 | +0x48 | flags; bit 0x10 selects the person arm; the builder and the row loop test no other bit, so bit 0x04 (root maps) has no reader there (R2-ENGINE-2282) |
| 0x10 | u32 | +0x50 | bits 1, 2, 4, 8 set actor +0x194, +0x19c, +0x198, +0x1a0; read at version 0x47e and above. Bits 1, 2 and 4 put the unit in Inn offer populations; bit 8 removes its death drop and the experience a human attacker is paid for it (Medium); no bit above 8 is tested in the builder, and the row loop tests none (R2-ENGINE-2282) |
| 0x14 | u32 | +0x10 | definition id; read at version 0x3db and above; names the Units row (flag 0x10 clear) or Humans row by serverID, see [the definition tables](map-definitions.md#type-6-definition-id-to-databin-row) (R2-ENGINE-1512, R2-ASSET-316) |
| 0x18 | u32 | +0x14 | owner, low word only |
| 0x1c | u32 | +0x44 | 1-based type-8 index; that type-8 element takes the record's 0x28 low word |
| 0x20 | u32 | +0x1c | no reader found in the census of 21 references and of the 7 direct calls of the row routines per root (Medium); the RU server's builder does not read it either (Medium that nothing else does), so the builder takes no branch on a 0 (R2-ENGINE-2653); 0..14, 10 in 6,255 of 6,395 EN Units-arm records (R2-ASSET-313, R2-ENGINE-1510, R2-ENGINE-1801) |
| 0x24, 0x26 | i16 | +0x20, +0x22 | actor words +0x94 and +0x96 in both arms, after the Units arm's scaling by object +0xd8 (difficulty, Medium, R2-ENGINE-1002); -1 keeps the default; an equal pair other than -1 is reset to -1 in the person arm only (R2-ENGINE-1511) |
| 0x28 | u32 | +0x3c | low word read; two bytes below version 0x456, four from 0x456 |
| 0x2c | u32 | +0x40 | group number; the map keeps the maximum. The EN builder joins the unit to the group in its own owner's list with this number, else appends a new one there, so one number in two owners makes two groups (R2-ENGINE-2280) |

"No reader found" is bounded to the actor builder, the mission-load
row loop and the direct calls of the row routines (R2-ENGINE-1801). Installed values in the campaign maps: 0x08 1..107, 0x0a 1..6,
0x0c {0, 16}, 0x10 {0, 8}, 0x1c 0..4, 0x20 0..14 (10 in nearly every
record), 0x2c 0..38. In the root `.alm` maps: 0x0a 0..7, 0x0c {0, 4, 16,
20}, 0x10 {0, 1, 2, 3, 4, 5, 8, 9, 11, 12} in EN and also 10 in RU (the builder tests each bit separately; R2-ENGINE-513), 0x18 2..15 with high
word 0, 0x1c 0..58, 0x20 0..14, 0x2c 0..555.
— R2-ASSET-119, R2-ASSET-122, R2-ASSET-132, R2-ENGINE-038, R2-ENGINE-513

The record carries no statistic, attack, protection, resistance, spell, skill or
equipment field. A Units-arm unit takes Units parameters 0..37, Spell 1..3 and
the knownSpells mask from its row; a person-arm unit takes attributes, skills,
equipped items and the spellbook from its Humans row. In the Units arm the
difficulty block then scales health, toHit and defence (R2-ENGINE-1002, Medium).
Only the health pair 0x24, 0x26 replaces a row value (Medium). — R2-ENGINE-2281

The EN builder does not compare a record's id (0x28) with any other map record:
a unit whose id appears nowhere else is built. Among the branches read, a unit is
skipped when its owner is missing, when Session +0x174 and owner +0x2c are both
nonzero, when its built word +0x0e is 0, when it cannot be placed at
(x >> 8, y >> 8) or on a null list entry at L2.10847 (not classified); the builder
returns at once when [L2.01839] is 0. Two records with
one id are both built (Medium). — R2-ENGINE-2283

The actor builder and the mission-load loop are the only bodies read that take fields from the row (the builder: x,
y, 0x14, 0x18, 0x24, 0x26, 0x28, 0x2c, 0x0c, 0x10; the loop: the same without 0x10, with 0x08); none of 21 direct
references to the list per root reads the slot of 0x0a or 0x20; a route that hands the list or a row to another body
is unread (Medium). — R2-ENGINE-1510

The two list routines the row loop calls on the list (EN `L2.08531`, `L2.07902`; RU `L2.02552`, `L2.02553`) have 7
direct call sites per root and no stored dword, all in the row loop, the map teardown and the actor builder. So no
body reaches a row through a direct call of them and reads the slot of 0x0a or 0x20; a computed call or a copy of a
row is outside that census (Medium). — R2-ENGINE-1801

Value sets in the installed maps (EN 59 maps, 7,461 records; RU 83, 15,482), flag 0x10 clear is the Units arm, set the
person (Humans) arm. 0x0a: EN Units arm 1..6, person arm 0..7; RU 1..7 and 0..7. 0x20: EN Units arm 0, 2, 4, 6, 8, 10,
12, 14 and the person arm only 10; RU has odd values and 532 person-arm zeros. 0x18 owner: 1..15, high word 0, never
above the map's player count. 0x0c is 0, 4, 16 or 20, with bit 0x10 set in EN 1,066 and RU 1,847 records. No field of
the record is read as a level or an experience value in the two bodies read (the actor builder and the mission-load loop); where the game takes a placed unit's level
is Unknown. — R2-ASSET-313, R2-ASSET-314

0x24 and 0x26: EN 6,301 records hold -1 in both, 1,155 an equal pair, 5 only 0x24; RU 12,965, 2,512 and 5. The equal
value is the row's healthMax in 917 of 935 EN Units-arm pairs (RU 1,934 of 2,168). In the person arm an equal pair is
reset to -1 by the builder and so has no effect (EN 220, RU 344 records). That the actor words are current and
maximum health is Medium. — R2-ASSET-315, R2-ENGINE-1511

Health a record pair leaves. The row load writes the definition's healthMax to `+0x96` and `+0x94`; in the Units arm
the difficulty block, when `+0xd8` is not 2 and `+0x74` is 0, multiplies `+0x96` by 0.5 or 1.5 (doubles read in EN and
RU) and sets `+0x94` to it; then the pair applies, only for an actor whose word `+0x0e` is nonzero. No other record field writes a field the row load writes (Medium; the builder and the mission-load
loop are the bodies read).

| 0x24 | 0x26 | Units arm `+0x94`, `+0x96` (scaled only under the difficulty condition above) | Person arm `+0x94`, `+0x96` | Claim |
|---|---|---|---|---|
| -1 | -1 | both the scaled row healthMax | both the row HealthMax | R2-ENGINE-2153 |
| h | m, m not h | h, m | h, m | R2-ENGINE-2153 |
| v | v (not -1) | v, v | both the row HealthMax | R2-ENGINE-2153 |
| h | -1 | h, the scaled row healthMax | h, the row HealthMax | R2-ENGINE-2153 |
| -1 | m | m, m | m, m | R2-ENGINE-2153 |

The EN factors are the doubles at `L2.07921` (0.5) and `L2.07922` (1.5). — R2-ENGINE-2153, R2-ENGINE-1511

In every installed map (EN 59, RU 83) the 0x28 high word equals the low word of x and the low word is never 0;
the game reads the low word only and keys its unit table by it. The id never repeats within a map and never
equals a type-4 id; types 4 and 6 are in ascending id order. 90 EN and 343 RU units name a sack through 0x1c,
and each named sack holds the unit's id at +0x04 and its x and y. A unit is skipped with a log line, and the map
is not rejected, when its owner is not found, when the built actor's word +0x0e is 0 (set by the object build; not a record field) or when it cannot be placed on its tile.
— R2-ASSET-253, R2-ENGINE-1325, R2-ENGINE-1326

A unit whose cell lies in the 8-cell border band is not refused for it: the placement clamp sets x below 8 to 8 and
above W-9 to W-9 (y likewise with H) and returns 0 when it moved a coordinate (R2-ENGINE-2092 in EN, R2-ENGINE-2093
in RU), and positioning ignores that return at both calls, so the unit is tested at the clamped cell and skipped
with the log line when that test fails, or, in EN with Session +0x74 nonzero and a clamped y below 12, because the test
is skipped and the search returns 0 (R2-ENGINE-2094, R2-ENGINE-531) (R2-ENGINE-2094 in EN, R2-ENGINE-2095 in RU; the
outcome is Medium).

**Type 8 (sack).** Head: item count (+0x00), owner id (+0x04), x (+0x08), y (+0x0c), +0x10; then per item a u32
id, a u16 word and a u32 binding. +0x04 is a unit id, which the game resolves through the unit table, or 0 for
a ground sack (25 per root, x low byte 128), which the game places at x>>8, y>>8 with +0x10. The packed cell key can find an existing sack. New registration
rejects bit 0 on plane two, set along both eight-cell edges of each axis at initialization
(R2-ENGINE-2097, EN). A unit-owned sack
uses none of x, y and +0x10 in the game. The item id's high word is 0; its low word splits into A (bits
8-11), B (12-15), C (5-7) and D (0-4), and an id the builder cannot build is skipped. A = 1 builds a weapon, A = 2 a
shield, A = 3..13 an armour, A = 0xe a magic item whose row is the low id byte (table names by use, Medium); A = 0 and A = 0xf build nothing. The
installed maps hold EN 139 and RU 327 items, all with a row in range, and for every weapon, shield and armour the
row's Slot parameter equals A; none has A of 0, 3, 11, 13 or 15 (rows in [the definition
tables](map-definitions.md#sack-item-to-databin-row)). — R2-ENGINE-1513, R2-ENGINE-1514, R2-ASSET-319. The item word is 0 in
the 139 EN and 327 RU items of the 59 EN and 83 RU `.alm` maps of the root folder and the `scenario.res` members
(`world.res`, saves and user maps are outside that census). The loader appends it to the sack's list +0x28; stage C
(EN only when Session +0x74 is 0, RU always; R2-ENGINE-1328) gives, for a unit-owned sack, an item whose word is
nonzero to the owner's slot +0x44 (equip, a displaced or refused item going to the bag; Medium), and an item
whose word is 0 to the owner's bag (Medium); the effect in play is Unknown (R2-ENGINE-1803). The binding is 0 or a 1-based type-9 position; that element
has cell (+8, +0xc) zero, +0x00 equal to the item's 0-based position and +4 nonzero, or the item is skipped.
A sack owner naming no unit is not tested before use; the result is Unknown.
EN `L2.08239` and RU `L2.08240` (113/113 masked-equal) share one version-gated
grammar (`>= 0x3dd`: the arm reads the `+0x10` dword when the version is not below
`0x3dd`; no installed map has version `0x3dd`), consuming every installed map's
type-8 payload with 0 bytes left over across all 59 EN and 83 RU maps.
— R2-ASSET-254, R2-ASSET-359, R2-ENGINE-1326, R2-ENGINE-1327, R2-ENGINE-1328

| Field | Width | Where the loader keeps it | Game use | Claim |
|---|---|---|---|---|
| head +0x00, item count | u32 | loop bound | one item read per count | R2-ENGINE-1803 |
| head +0x04, owner id | u32 | sack +0x3c | nonzero: the owner from the unit table; 0: a ground sack in a new bag | R2-ENGINE-1803 |
| head +0x08, +0x0c, x and y | u32 | sack +0x40, +0x44 | ground sack only: placed at x >> 8, y >> 8 | R2-ENGINE-1803, R2-ENGINE-1328 |
| head +0x10 | u32 | sack +0x48 from version 0x3dd, else 0 | ground sack only: passed on | R2-ENGINE-1803, R2-ENGINE-1328 |
| item id | u32 | appended to the sack | low word decoded to A, B, C, D; a null build skips the item | R2-ENGINE-1327, R2-ENGINE-1513 |
| item word | u16 | sack list +0x28 | unit-owned sack, stage C (EN only when Session +0x74 is 0, RU always): nonzero to slot +0x44 (equip, Medium), 0 to the bag (Medium) | R2-ENGINE-1803 |
| item binding | u32 | sack list +0x14 | type-9 test; a failed test skips the item | R2-ENGINE-1327, R2-ENGINE-1803 |

No item field sets a use limit of its own. Stage B reads the id as a word and the decode keeps its low 16 bits, so
the id's high word (0 in every installed item) is not read; the id's class bits 5-7 select the item's class, not its
user (Medium). The id selects the item row, and the limit the equip test applies is parameter 15 of that row: the
equip test, Human slot `+0x40` (EN `L2.08558`, RU `L2.01311`, equal under the address mask), returns an Armor, Shield
or Weapon unused when bit 0 is clear for a unit that is not a mage or bit 1 is clear for a mage (Medium for the class
names, the row identity and other limits). A nonzero item word reaches that test through the Human slot `+0x44`;
the other vtable's slot `+0x44` and a word of 0 (the bag) skip it; the word is 0 in every installed item. — R2-ENGINE-2155, R2-ENGINE-1803, R2-ENGINE-1327

Actor +0x1a0 also receives 1 from two unique-spell arms and, when
Session+0x74 is set, from the map build for the units of owners whose
diplomacy toward the owner named "Self" has bits 0..2 clear. An actor with
+0x1a0 set drops no bag or gold at death and pays no experience to a human
attacker (R2-ENGINE-480; Medium here; a creature attacker's award was not
read for the flag). By the code read, the flag is the second refusal of the
Human award, after the attacker class test (R2-ENGINE-1156); by the code read,
for a Human killer, a kill pays through the killer's repeated-victim list
(R2-ENGINE-1157, R2-ENGINE-1158). In RU a mage's spell hit stores its Sphere value in victim +0x48 and the kill
reads it as a spell id; an RU spell kill offers its experience to award index 1 for Spheres 1 to 4 and index 2 for
Sphere 5 (R2-ENGINE-1826, Medium for the credit in play; the damage payment of R2-ENGINE-488 is a separate call). The unit copy omits the flag (Medium; the complete
selected bodies are now read, but callee effects remain unclosed, R2-ENGINE-1174);
the save keeps it (Medium). Actor +0x194, +0x19c and +0x198 select
Inn offer blocks 2, 4 and 6 (Medium: the receiver of the offer generator is
the Inn by address inference); RU and EN agree in those blocks. A template
name holding "NPC" (Medium: the substring helper is unread) also empties
the bag at death; with +0x1a0 clear such a
unit still rolls gold and an item. — R2-ENGINE-535, R2-ENGINE-537, R2-ENGINE-943

The EN owner lookup the map build calls with `Self` returns the first owner in
list order whose name string (+0x18, the type-5 record +0x14) equals the key
through `L2.04058` (read as an exact strcmp, Medium), else 0. In a host game the map build leaves Session +0x74 at 0 for a
map dword 0x84 of 1 and at 1 for 2, so only the second runs the Self loop
(Medium composition). — R2-ENGINE-4044

The repeated-victim array at Unit +0x1a8 has a 20-byte header in RU:
buffer +4, size +8, capacity +0xc and growth +0x10. Its getter returns
buffer+4*i. Capacity is dynamic; five entries is the award's policy, not
inline storage. These local RU reads are High; the effects of the unread
allocation, copy and fill helpers L2.03271, L2.06284, L2.04512, L2.00342
and EN L2.03812, and the unread EN array bodies, remain Medium.
— R2-ENGINE-1172

Five selected constructors call the array initializer in both roots; RU
header fields start at zero. Complete creation paths remain Medium.
The site RU L2.06420 / EN L2.06447 is array cleanup in Unit destruction,
not unit copying. — R2-ENGINE-1173

The selected Unit assignment bodies have no explicit array copy or clear.
By the code read, with no run of the original, and subject to unread
callees, assignment keeps the destination's history;
an empty fresh destination and a reused destination differ (Medium).
Field and helper-reference sweeps leave unclassified bases, virtual calls
and bulk copies, so no complete lifecycle census is claimed.
— R2-ENGINE-1174, R2-ENGINE-1175

Each root's 46 campaign maps hold 34 type-6 records of the Humans row
`2U_PeasantLeader` on maps 20, 21, 30, 31, 40, 42, 43, 52, 61, 71, 73, 75, 85,
92, 93, 94, 95, 96, 102 and 103. All carry definition id 2112 and a zero 0x10
field; the row's parameter 16 (typeID) is 1. The census is High for the 46
`scenario.res` maps of each root; the row join is Medium. — R2-ASSET-219

Composed (Medium): these placements show `npcnames.txt` line 2111, `Elder` /
`Староста`; the type label `Peasant` / `Крестьянин` shows only with an empty
unit name and NPC word 0. — R2-ENGINE-912

<a id="group-and-object-records-types-10-and-11"></a>

## Group and object records (types 10 and 11)

Type 10 entries are four i32, keyed on a unit group number:

| Offset | Field |
|---:|---|
| 0x00 | group number (unit record 0x2c) |
| 0x04 | percent e1: the group object's countdown reload is e1 × S / 100 container passes; S is 100 unless a settings parser stores 20..500 (EN read; Medium) |
| 0x08 | flags 1, 2, 4, 8 |
| 0x0c | position in the type-7 first array; the count of nodes before it with dword +0x40 below 0x10002 is passed to the routine `L2.02490` (Medium) |

The program runs the type-10 pass when type-0 payload dword 0x84 exceeds 1
(gate body High; "only" Medium, other writers of the gate are open). Then
each unit group of an owner with a nonzero +0x2c whose dword +0xc is not 0
(read by `L2.02502`; that it is the member count is Medium) gets a group
object, with defaults when no entry matches; every matching entry applies
in file order. The 46 `scenario.res` campaign maps per root have dword
0x84 = 1 and no type-10 entry. The 13 EN and 37 RU root `.alm` maps have
dword 0x84 of 4..16, above 1, and type-10 entries. The map build has one
direct call site per root, in the map caller; that a root map reaches the pass
through it, and that a load does not, is Medium (the load routines and the callers
of the pass are unread). Type-0 payload dword 0x88 is
stored in the map and the session; the editor's map-properties routine computes it from the
largest unit level (the EN body read; Medium for when it runs; the save routine also sets map `+0xdc` to 1 and
rewrites it in its placed-item loop, and whether that loop gives the same value is not read), and its meaning in the
game beyond the join's level gate below is Unknown.
— R2-ASSET-120, R2-ASSET-122, R2-ASSET-130, R2-ASSET-255, R2-ENGINE-509, R2-ENGINE-510,
R2-ENGINE-538, R2-ENGINE-1816, R2-ENGINE-1819

Cross-reference (R2-ENGINE-2157): a mission started from one map constructs owners with `+0x38` cleared when Session `+0x74` is nonzero (set by mode below 2 or by map dword 0x84 above 1; Medium, R2-ENGINE-108, R2-ENGINE-334); the join refuses a character outside the bound read from map dword 0x88 (Medium for that identity, R2-ENGINE-1842); party placement draws from a drop list at Session `+0xc0` whose writer is not found; a Player without a hero joins with no party; a campaign mission is marked and targeted only for records on the `scenario.dll` available list (R2-ENGINE-430) and entered through the 0x468 case (R2-ENGINE-523), and IsMissionAvailable has no client caller (Medium, R2-ENGINE-421), so no further availability test is shown.

The EN join compares its receiver's +0x1cc with two bounds sent for the joining character: below
the lower bound it refuses the character as too strong for the map, above the upper bound as too
weak, and -1 skips the test (High for the comparison). That the receiver is the Session whose
+0x1cc holds dword 0x88 is Medium; that 0x88 is a map level is Medium; how the client computes
the bounds is Unknown. The loose root maps hold 0x88 = 1, 2, 3, 4 in EN 6, 3, 2, 2 and RU 10, 8,
7, 12 maps, and dword 0x84 = 4, 6, 8 or 16. At the EN owner-hero death call, the server character writer requires Session +0x1a8 zero and
+0x74 nonzero (R2-ENGINE-1868); the map build stores `0x84 > 1` there, the server init stores
`mode < 2`, other writers are unclassified, and whether a loose root map reaches the map build is
Unknown (Medium). The shipped `srv.cfg` sets RepopDelay 100. An EN config parser window (its
entry and its file name unread) clamps a key `repopdelay` to 20..500 and stores it at
`L2.02527`, the value the group re-creation countdown reads; that the file is `srv.cfg` is
Medium. — R2-ASSET-403, R2-ENGINE-1842, R2-ENGINE-1841, R2-SESSION-506, R2-SESSION-507,
R2-ENGINE-509, R2-ENGINE-510, R2-ASSET-255

Flag 4 and flag 8 also put the group in Inn offer blocks 3 and 5 through
group +0x48 and +0x4c. In block 3 RU skips groups of the Inn's own owner
and EN does not. `0xcc` slot 5 (EN `L2.08245`, RU `L2.02521`; first 17 of 152 instructions compared
here, masked-equal) and respawn method EN `L2.08237` / RU `L2.08238` (156
instructions, equal; the compared range of 234 includes later routines) re-create
members only when `L2.02502(group) <= 0`, pass `+0xbc` (flag 2; RU stores spread,
EN keeps 0) to `L2.00312`/`L2.00313`, copy `+0xc4`/`+0xc8` (flags 4 and 8) to
the recreated `group+0x48`/`+0x4c`, and call script action executor
`L2.07383`/`L2.02490` with `+0xb8` (flag 1 + position) when `>= 0` (High for the
read bodies; Medium for caller/reader completeness across 37 direct `.text`
`0x310` sites per root: 20 in map constructors, loader, teardown, the type-10 pass
and unwind thunks, 17 on other bases that were not read). Slot 5 runs once per container pass, which runs once per 16
session ticks in RU (Medium; EN tick unread), so the countdown counts container passes, and the check repeats on every
pass until the group is empty. Per member the respawn calls a template restore and the positioning routine, with the
object's position and radius `+0xbc` when `+0xbc` is nonzero, else with the member's own position and radius 0, which
is every EN member (where the member then stands is Unknown); a successful placement reloads `+0xb4` from `+0xb0`, and
no field read here bounds the cycles. — R2-ENGINE-510, R2-ENGINE-537, R2-ENGINE-538, R2-ENGINE-1670, R2-ENGINE-1817,
R2-ENGINE-1818

For a group whose members die at one tick, composed (Medium): each corpse is stage 2, 3 or 4 below -10, -20 or -40
health and loses 1 health per two world passes; the countdown starts on the first container pass at which every
member is stage 3 or more, and the (e1 x S / 100 + 1)-th pass from it (the 121st for e1 = 120 and S = 100) re-creates all members in one call, each body then usually at
stage 4; the EN return tick is Unknown because the EN container-pass cadence is unread. — R2-ENGINE-3552

On the EN direct Outpost restore path, L2.08831..L2.08832 copies template current and maximum HP and mana. Retention of template current HP after the rest of the base assignment and subsequent Outpost calls is Medium. For each slot 0..12 the direct restore clears any occupied destination slot. It constructs an item from a non-null template slot if allocation succeeds, and stores null for a null template slot. Item durability is Unknown. It also copies six dwords at +0x23c..+0x250. This path requires a nonzero template virtual +0x30 result. The other branch calls the member's virtual +0x3c. Which branch runs for each monster remains Unknown. — R2-ENGINE-1867

Script action 31 filters the Buildings collection by vtable slot +0x38 (RU: returns 0 for Pointer, Shop, Inn and, by
R2-ENGINE-517, Building, and 1 for Outpost; EN: returns 0 for Building and Pointer and 1 for Outpost; Building is the
base of four class records per root and Outpost of none). It writes p1 into +0xb4 of every Outpost whose group number
(+0xac) equals p0, for every owner and with no loop exit (the filter passes only the Outpost in the classes with a
record; EN Shop and Inn slot 14 unread, Medium). Outpost::slot5 decrements +0xb4 once +0xc0 is 1 and triggers respawn
when it reaches 0 or below. p1 counts container passes without S; while the countdown runs, the check fires on the
(p1 + 1)-th pass (Medium), and a re-formation reloads +0xb0. — R2-ENGINE-510, R2-ENGINE-537, R2-ENGINE-538,
R2-ENGINE-1450 (amended), R2-ENGINE-1701 (amended), R2-ENGINE-1820, R2-ENGINE-1821

Over all 142 installed maps (0 campaign entries; 674 EN and 1,696 RU root
entries), type-10 flags use only bits 1, 2, 4 and 8 (bit 1: 7 EN / 26 RU;
bit 2: 668 / 1,665; bit 4: 358 / 937; bit 8: 67 / 109) and position (`+0x0c`)
takes `-1` (666 EN / 1,668 RU) or `0..9` (`0`: 1/1, `1`: 3/7, `2`: 3/7,
`3`: 1/5, `4`: 0/2, `5`: 0/2, `6..9`: 0/1 each); every bit-1 entry has
`pos >= 0`, while 1 EN and 2 RU entries have `pos >= 0` with bit 1 clear.
— R2-ASSET-360

| Type-10 flag mask | Bits | EN | RU | Claim |
|---:|---|---:|---:|---|
| 0 | none | 6 | 26 | R2-ASSET-360 |
| 2 | 2 | 268 | 649 | R2-ASSET-360 |
| 3 | 1, 2 | 7 | 22 | R2-ASSET-360 |
| 4 | 4 | 0 | 5 | R2-ASSET-360 |
| 6 | 2, 4 | 326 | 881 | R2-ASSET-360 |
| 7 | 1, 2, 4 | 0 | 4 | R2-ASSET-360 |
| 10 | 2, 8 | 35 | 62 | R2-ASSET-360 |
| 14 | 2, 4, 8 | 32 | 47 | R2-ASSET-360 |

Percent e1 over the same entries: 120 in 494 EN and 1,009 RU entries, above 120 in 166 and 662, below 120 in 14 and
25; 22 EN and 72 RU distinct values, 5..7500 EN and 5..30000 RU. CROSS2.ALM holds 238 entries per root and
SHALLOW.ALM 108, the most. An entry that matches a group object sets its reload to e1 × S / 100; the counts are entries,
not group objects built. With S = 100 an e1 of 120 fires on the 121st container pass (Medium).
— R2-ASSET-397

| Group object field | Use in the read bodies | Claim |
|---:|---|---|
| +0x14 | owner, from group +0x44 | R2-ENGINE-510 |
| +0x6c | member list; the respawn walks it | R2-ENGINE-1818 |
| +0x8c | template list, one copy per member, walked in step with +0x6c | R2-ENGINE-1818 |
| +0xac | group number; slot 5 looks the group up by it, action 31 matches it against p0 | R2-ENGINE-1820 |
| +0xb0 | countdown reload: 120 × S / 100, or e1 × S / 100 from a matching entry | R2-ENGINE-1816 |
| +0xb4 | countdown in container passes; action 31 writes p1 into it | R2-ENGINE-1817, R2-ENGINE-1821 |
| +0xb8 | argument of `L2.02490` at build and after a re-formation when 0 or above (set under flag 1), else -1 | R2-ENGINE-510 |
| +0xbc | placement radius around the object; 0 places a member at its own position | R2-ENGINE-1818 |
| +0xc0 | 1 once no member has byte +0x13c below 3; the countdown runs only then | R2-ENGINE-1817 |
| +0xc4, +0xc8 | copied to group +0x48 and +0x4c after a re-formation | R2-ENGINE-1818 |

Type 11 entries key on a type-4 object id, the sign-extended type-4 file
word 0x12:

| Array | Width | Fields | Receiving type-4 kinds |
|---|---:|---|---|
| 11a | 12 | id, flags (2, 4, 0x10, 0x20, 0x40), word used under flag 2 | 0x43..0x45, 0x63..0x65, 0x6f..0x71; last match wins |
| 11b | 84 | id, then per category i (0..3): mask 0x04+4i, minimum price 0x14+4i, maximum price 0x24+4i, draws 0x34+4i, quantity bound 0x44+4i | 0x22, 0x23, 0x5d..0x5f, 0x69..0x6b; first match |
| 11c | 12 | id, nonzero gate, position in the type-7 first array | 0x46..0x4b; last nonzero match wins |

The 46 campaign maps per root carry no 11a or 11b entry and 40 11c
entries in 10 maps. The root `.alm` maps carry 376 EN and 477 RU 11a
entries, all on Inn kinds, and 452 EN and 555 RU 11b entries, all on Shop
kinds except five per root (entries 1, 4, 11, 16 and 19, all with id 265)
that name no type-4 record; their 11c entries
all have gate 0. 11a flag 1 occurs in 143 EN and 158 RU root entries (23 EN and 30 RU distinct
flag masks; bits `0x08` and `>= 0x80` never occur); in direct `.text` `0x338`
scans of EN and RU `allods2.exe`, all 17 hits per root lie in map ctors,
dispatcher case 11a, teardown, SEH unwinds and the type-4 pass (which stores
nothing from bit 1), so no reader of flag 1 was found in that population
(Medium; indirect and other-binary routes unread); under flag 2 the word is
3661..3680. — R2-ASSET-121, R2-ASSET-122, R2-ASSET-130, R2-ASSET-132,
R2-ASSET-361, R2-ENGINE-512, R2-ENGINE-1671

| 11a mask | EN | RU | 11a mask | EN | RU | 11a mask | EN | RU | Claim |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `0x00` | 0 | 2 | `0x31` | 7 | 7 | `0x61` | 16 | 22 | R2-ASSET-361 |
| `0x02` | 0 | 1 | `0x32` | 0 | 2 | `0x62` | 15 | 17 | R2-ASSET-361 |
| `0x14` | 26 | 26 | `0x33` | 17 | 21 | `0x63` | 11 | 11 | R2-ASSET-361 |
| `0x20` | 21 | 28 | `0x34` | 0 | 2 | `0x64` | 0 | 1 | R2-ASSET-361 |
| `0x21` | 2 | 2 | `0x35` | 6 | 6 | `0x70` | 11 | 36 | R2-ASSET-361 |
| `0x22` | 51 | 62 | `0x36` | 10 | 10 | `0x71` | 8 | 12 | R2-ASSET-361 |
| `0x23` | 26 | 26 | `0x37` | 18 | 18 | `0x72` | 55 | 60 | R2-ASSET-361 |
| `0x24` | 2 | 4 | `0x41` | 8 | 8 | `0x73` | 13 | 14 | R2-ASSET-361 |
| `0x25` | 4 | 4 | `0x43` | 7 | 7 | `0x74` | 0 | 3 | R2-ASSET-361 |
| `0x30` | 11 | 15 | `0x60` | 31 | 49 | `0x76` | 0 | 1 | R2-ASSET-361 |

An Inn uses its 11a fields to build a player's offer list: flags 0x20,
0x40 and 0x10 admit unit class ranges, flag 4 enables one block and the
flag-2 word is the argument of another (Medium: the receiver of the
offer generator is the Inn by address inference); what an offer is to the
player is Unknown, and so are other readers of Inn +0xc4..+0xd4 and Shop
+0x70..+0xbf, for which no displacement scan ran. When Session+0x74 is set, a Shop fill takes its four category
entries from the Shop's 11b fields, in the order of the Scenario.dll
ordinal-15 record; otherwise from that record. — R2-ENGINE-536,
R2-ASSET-131, R2-ENGINE-539

A stock record added to a map is an 11b entry whose dword 0 is the selling
Shop's type-4 id, with type-0 +0x38 raised by one; neither the loader nor the
type-4 pass compares a field value, and the pass reads 11b on Shop kinds only,
so no unit, Inn or Pointer takes one (Medium for units; Medium that no other
reader exists in EN). The Shop constructor bodies store nothing in +0x70..+0xbf; what a Shop
with no matching entry holds there is Unknown. — R2-ENGINE-2110

With Session+0x74 nonzero (Medium that this is multiplayer), the EN Inn and Shop entries call L2.04906
(takes the hero off the map, Medium: L2.03601 calls L2.03569 and L2.06913, whose bodies are not read); the Shop
leave method and the Inn method L2.01850 call L2.01848, which tries the hero's own cell at radius 0 and then 3.
Radius 0 tests that cell twice; radius 3 tests six random cells, y and x each drawn over -1..+2 of it, then the nine
cells x-1..x+1 (outer) by y-1..y+1 (inner). The hero stands on the first cell that passes; a candidate whose y is
below 12 (clamped y in the random tries, unclamped y in the scan) is skipped and cannot pass (R2-ENGINE-2094), and
when none passes the hero is not re-added to the registry. The second call takes the position the first left (the
clamped own cell). That the cell is the one the
hero entered from is Medium (R2-ENGINE-2636, amending R2-ENGINE-1912 and R2-ENGINE-1744).
Request 0x3a carries the Inn choice in dword +0xe: 0xaaaaaaaa leaves, and a value below 0x100 indexes the
player's list in Inn +0x88 (the XP and gold effect is by the RU item routine, Medium for the EN arms, which are
not read); which value takes an offer and the kind of offer are Unknown. The Shop buy and sell arms call the
character writer when more than 15000 ms have passed since its last write; the writer returns unless Session
+0x74 is nonzero and +0x1a8 is zero, and other call sites exist (R2-ENGINE-1841). By a direct-call census the
Shop and Inn entries and the Inn choice arm call no writer; indirect calls, the unread Inn reward arms and the
arm for values of 0x100 and above are outside it (Medium). — R2-ENGINE-1912, R2-ENGINE-1911, R2-ENGINE-1841
The time is KERNEL32 GetTickCount, and the experience award saves through the same 15000 ms test (EN and RU
`allods2.exe`, RU `a2server.exe` on owner +0xa7c). — R2-ENGINE-2170

The kinds that receive type-11 fields build structure classes: 0x46..0x4b
Pointer (0x70 bytes), 0x22, 0x23, 0x5d..0x5f, 0x69..0x6b Shop (0xc4) and
0x43..0x45, 0x63..0x65, 0x6f..0x71 Inn (0xec), each a subclass of the 0x6c
Building class. The Data.bin Buildings entry at the same index carries the
matching name, "Pointer 1".."Pointer 6", "Shop", "Shop 2" and the
Multiplayer shops and inns (that the kind indexes Buildings is Medium).
— R2-ENGINE-517, R2-ASSET-124

A Pointer stores the 11c count at +0x6c; its Serialize slot transfers the
dword (that this writes a save is Medium). An actor step with health above
0 and unit state 15 looks up the first building within distance 2 of the
point (x-1, y-1) of the unit position (the origin and "first" are Medium).
When that building is a Pointer with +0x6c above 0, the arm calls the
action executor with +0x6c on each such step and stores nothing; a latch
inside the executor is excluded only for operation 2. For a Shop and an Inn
the arm calls `L2.02566` with 0x83 and 0x84 (what the call does is unread).
One order handler sets state 15 when `L2.02567` returns nonzero (arrival in
range is Medium) and calls `L2.01576`, which sets [r+0x50] to 1, on its next
call in state 15. Compiled slots follow node order; that a slot advances
only on a successful compile is Medium, so +0x6c names the 11c node only if
no earlier node below 0x10002 failed. In the same state-15 arm, kinds 76
and 77 (0x4c, 0x4d, with kinds 28 and 29; first lookup) toggle signed building word +0x42 between
0 and 1 and call notify (unread, Medium) with no unit or inventory write;
kinds 15 and 16 (0x0f, 0x10; second lookup directly at unit +0x10) require
signed word +0x42 above 0, decrement it by 1, call notify, construct a named
Item from literal strings EN `L2.08314` / `L2.08316` (RU `L2.08315` /
`L2.08317`; the texts are "Potion Big Healing" and "Potion Big Mana"; the Data.bin MagicItems effects they name are Unknown)
and pass it to unit vtable +0x44 (EN and RU read), where Item vtable +0x38 attaches child
effects, recomputes, destroys the Item and returns 0 so it does not enter
unit +0x7c. In the RU arm read the use is spent before any benefit test (the
orders that send a unit to a well are unread); Unit +0x44
`L2.08556` has the EN order, and Human +0x44 `L2.01310` reaches item +0x38
through its own slot +0x40 `L2.01311`, which first returns an Armor, Shield or
Weapon item unused under the item's class bits (that the potion is none of
those classes is Medium). — R2-ENGINE-517, R2-ENGINE-518 (amended), R2-ENGINE-519,
R2-ENGINE-520, R2-ENGINE-1695 (amended), R2-ENGINE-1831

Kind 0x42 (Multiplayer Church, a name in the Buildings table) has its own branch after the Pointer test: when getter L2.08896 on
L2.08702 returns 4, it calls L2.08897 with the owner id, then L2.08898 and L2.08899, and stores Session
dword +0 in owner +0xa50. The value 4 is the transport kind the protocol choice stores at +0x4e0; the
first call finds the owner's connection entry, and the other two call routines whose bodies are unread (their effect
on the connection is Medium); +0xa50 is the mark the player walk
compares with Session dword +0 before it writes the hero's file and removes the player (that the mark leads to that
removal is Medium). The use arm does not heal: the branch reads no health (R2-ENGINE-5252, High / Medium). No health, mana or money store is in these bodies; with another transport kind the branch does
nothing. — R2-ENGINE-2632. In the EN client the Shop and Inn messages 0x83
and 0x84 reach selectors L2.00602 and L2.00425 through application messages 0x42a and 0x42b (High for
the tables and arms; the shop and inn identity of the selectors is Medium and the page a multiplayer game
shows is Unknown). The loose root maps place 172 building kinds: 29 have an EN state-15 arm and 143 have
none (RU columns classify RU elements by the EN arm; the RU client is unread; nine kinds have no EN
element), among them Church (11), Inn 1 and 2, Teleport Pad, Training School 1..3, the Kaarg Shops and
the Kaarg and Druid Inns (Medium that no other path gives them an entry action). — R2-ENGINE-1913,
R2-ENGINE-1910, R2-ASSET-415

The RU arms of messages 0x42a and 0x42b hold the same test as the EN ones, at app +0x41c and +0x63c. — R2-ENGINE-5581

Unit class 0x18 is typeID 24 of 15 Humans rows. The order 0x18 planner counts such a unit when it has found a target; the unit pointer it keeps has no reader (R2-ENGINE-5643, amending R2-ENGINE-1896; Medium).

Inn offers (R2-ENGINE-5644): a group that an Outpost re-created keeps the offer flags, the quest key, the owner and the template levels, and the two EN Inn blocks that test groups do not exclude it; its first member and that member's cell can differ (Medium).

A map started outside the campaign shows no text of its own in play: the client loads `quest.txt`, which has no briefing and no objective
sections, and the objectives button is off (Medium). The 512-byte description of record type 0 is for the map list. — R2-ENGINE-5588

A map click on cursor `L2.02987`, which EN chooses only on hover flag 0x800
(a structure whose record has +0x8c set), is an order, not a walk. The
hover routine walks its screen-rectangle list from the last entry down and
names the object of the first accepted rectangle meeting the cursor box
(x-1,y-1,x+1,y+1), coordinate span 2 per axis. The former 3x3 size label in
R2-ENGINE-605 is retracted; the read wrapper calls IntersectRect. List
store/index arithmetic is read, while allocation and complete indirect-route
coverage remain Medium (R2-ENGINE-849, R2-ENGINE-850). The test runs at the end
of each map render, with or without input, and not on pointer motion
(R2-ENGINE-5372). A structure wholly out of sight on explored ground stays
drawn but is not in the list, so it has no name, unless its owner's relation
bit 8 is set. A structure wider than one cell is judged by its last known
column. An unseen unit is neither drawn nor listed, unless its owner's
relation bit 8 is set and its +0x1b8 bit 0x80 is clear (R2-ENGINE-5376, amending R2-ENGINE-854). A structure whose kind record has +0x8c 0 and +0x64
set is skipped, and +0x8c set gives hover flag 0x800. The literal rectangle of a
Pointer kind and its +0x8c remain Unknown. The read map constructor uses
CStructure for ordinary structure kinds; linking Pointer through kind numbers
remains Medium (R2-ENGINE-853), so that a signpost click takes this path
is Medium. On cursor `L2.02987` a click sends message type 0x24
with the hovered object's ID and the IDs of the units that `L2.02988`
accepts (that these are the selected units is Medium). The server finds the
building whose dword +4 is that ID and sets order 0xf: command +0x68 = the
building, target +0xa = word +2 of its position object, range +0x14 = 1 for
building byte +0x60 of 1 or 2, 2 with target + 0x101 for 3 or 4, else 3 with
target + 0x202 (that +0x60 is the Buildings sizeX is Medium). Prepared 0xf
calls the state-15 handler with +0x68. Until the range test passes the
handler calls an approach step and sets state 1 (Medium that the unit walks
toward the target); when it passes, the unit enters state 15. — R2-ENGINE-605,
R2-ENGINE-606, R2-ENGINE-607, R2-ENGINE-519

The 46 campaign maps per root hold 13 Pointers and no Shop or Inn. The 35
gate-1 11c entries name 12 Pointers; for each, the action node at index
position exists and has operation 2. That the Pointer selects that node at
run time is Medium; the thirteenth Pointer has only a gate-0 entry. The
root `.alm` maps are censused: they hold 8 Pointers, 50 Shops and 50 Inns
(EN) and 8, 151, 132 (RU). Type-4 kinds 0x46..0x4b occur in the campaign
maps, so the two-value kind vocabulary of R2-ASSET-019 holds only for the
files it described. — R2-ASSET-123, R2-ENGINE-520, R2-ASSET-019, R2-ASSET-237

The Shop and Inn slot-5 bodies read in RU do not read the 11b or 11a
fields; slot 5 runs once per container pass (R2-ENGINE-1817), so the bodies run
once per 16 session ticks (Medium).
— R2-ENGINE-521, R2-ENGINE-1817

Wells (kinds 15 and 16) recharge in slot 5 of the building: +0x42 rises by 1 when Session +0 is a multiple of 60, once per 960 session ticks,
while it is not negative and below the maximum +0x44 (3 in the installed rows). All wells share that clock; sight and owner are not read.
— R2-ENGINE-5556, amending R2-ENGINE-1817

A type-5 diplomacy word with 0x10 gives the owner's sight to the column's player. Off the diagonal it stands in `cross2`, `shallow` and `73`, in
RU also in `wsdesert`, `wsenigma` and `wsordeal`. All 60 installed actions of operation 10 carry 0, 1 or 2, so no installed action 10 changes the bit.
— R2-ENGINE-5555

<a id="music-areas-type-12"></a>

## Music areas (type 12)

Type 12 is one head record and `meta[+0x40]` area records, each seven
little-endian i32:

| Offset | Field |
|---:|---|
| 0x00 | x, tiles |
| 0x04 | y, tiles |
| 0x08 | radius, tiles |
| 0x0c..0x18 | themes 0..3: index into the mission music list, -1 for none |

The loader admits the head only when its theme 0 is at least 0. A record
at (0,0) is the default for a position outside every area, so on a map
with an admitted head every mission track is an area or head theme; a
record with all four themes -1 is ignored. Area selection and the theme draw are in
[ROM2 music](../rom2-music/format.md). — R2-ASSET-084, R2-ENGINE-336

All 46 campaign maps per root have a (0,0,0) head with 1..4 themes and
2..33 areas (470 per root, equal in EN and RU). Two EN and six RU root
maps have areas and a head with themes -1; the other root maps have
neither. Theme values are -1..16, where `t` in `0..16` directly indexes entry `t`
(`music\B00.wav`..`music\B16.wav`, archive keys `b00.wav`..`b16.wav`) of the
mission music list in both roots (full table on the music page). — R2-ASSET-084, R2-ENGINE-1672

## Version conditions

| Case | Condition | Transfer |
|---:|---|---|
| 0 | version>0x47d | One extra u32 |
| 0 | version>0x4cd | Three extra u32 |
| 0 | version>0x513 | One extra u32 |
| 0 | version>0x487 | Two extra u32 |
| 6 | version at or above 0x47e | Extra u32; otherwise zero in memory |
| 6 | version at or above 0x3db | Extra u32; otherwise zero in memory |
| 6 | version<0x44c | Legacy block, including nested 0x3b6/0x3d8 gates; otherwise omitted |
| 6 | version at or above 0x456 | Four-byte final field instead of the two-byte form |
| 8, 9 | version>0x3dd | One extra field on each named case |

Type0's ordered width sum at the preserved versions is
`48+4+12+4+64+4+4+8+512=660`; when none of its gates fire it is 632.
Type6 is `36+4+4+0+4=48`; the ROM1 version-990 branch is
`36+0+4+28+2=70`. Whether the case 6 0x3db gate and ROM1's published 0x3da
gate refer to the same field remains Unknown. — R2-ASSET-024

## Decode sequence

1. Read the file header and its magic/count/version gates.
2. Walk record headers in file order. For type 0 at versions 1300/1600,
   consume the complete 660-byte programme even though payloadSize says 644.
   Advancing only by the declared size misplaces the next header by 16 bytes.
3. Retain metadata dimensions and all count fields before their dependent cases.
4. Use each record's own case grammar and version conditions. For the
   preserved versions, the other record payloads use their declared extents.
   The loader itself reads types 10, 11 and 12 by their type-0 counts in
   signed loops and never consults the payload size: a count of 0 or below
   reads nothing, and a count that disagrees with the size misframes the
   records after it (Medium). Below versions 0x47e, 0x4ce and 0x514 the
   respective counts are 0. — R2-ASSET-129
5. Check each payload and complete record-chain endpoint against the input.

The ROM1 version ceiling of 1001 rejects the preserved ROM2 versions. Shared
field shapes do not imply ROM1 load acceptance. — R2-ASSET-002,
R2-ASSET-003, R2-ASSET-024

<a id="editor-write-sequence"></a>

## Editor write sequence

`ROM2 Map Editor.exe` saves a full map with one routine (EN and RU bodies
masked-equal). It writes the file header `M7R\0`, 20, `4*W*H+72`, record count
and version 0x640, then the records in the order `0,1,2,3,5,11,4,9,8,6,7,10,12`.
The count is 13 when the map's placed-item container is non-empty (container
identity from loop shape, Medium). When it is empty the writer leaves out
types 4 and 6 and writes 11.

| Record header field | Value written |
|---|---|
| `+0x00` tag | One map field, the same on every record |
| `+0x04` header length | 20 |
| `+0x08` payloadSize | Type 0: the constant 644. Other types: the payload length: from W and H (1, 2, 3), from the type-0 counts (5, 6, 10, 11, 12), summed over the elements (4, 9, 8) or from map fields (7), per R2-ASSET-231 |
| `+0x0c` typeId | The type |
| `+0x10` scalar | Not stored by either writer (read); every installed map carries one value on all 13 of its records, which fits an unwritten stack slot (inference) |

The type-0 record is 660 bytes, in the loader's field order. `+0x18` is the
loaded value with `1<<((cell>>6)&15)` of every masked cell ORed in, then
`0xf00` ORed in when the value exceeds 0xff, then capped at 0x1fff. Both
writers do this. The routine does not clear it first; whether the loader or
`L2.07298` leaves it clear is not read. `+0x1c`, `+0x20`, `+0x24` and
`+0x30..+0x40` are the counts that size types 5, 4, 6, 10, 11 and 12. What the
type-10, 11 and 12 counts count was not read in the helpers that compute them
(Medium). `+0x20` counts the editor's CStructure objects, `+0x24` its CUnit objects
and `+0x2c` its sack list; in every installed map they equal the type-4, type-6 and
type-8 record counts, and `+0x28` equals the sum of the three type-7 counts
(R2-ASSET-255). The game bounds its type-4, type-6 and type-8 loops by them and
overwrites its copy of `+0x28`; it compares none with a payload size (Medium,
R2-ENGINE-1324). The editor removes entries from three
lists before it writes them (R2-ASSET-231). Before writing, the editor sets the
first `8*W` tile cells to the last cell's value and masks every cell with
0x23ff.

A second routine writes terrain only: records 0–3 with record count 4. Its
type-0 record is 644 bytes and declares 644; the full writer's type 0 carries
four more dwords, `+0x34` to `+0x40`. At version 0x640 the loader consumes 660,
so the next header is read 16 bytes late (Medium, not run). A global flag in
the save routine selects between the two routines (EN read; in RU only the two
call sites, `L2.07296` and `L2.07297`, are found).

Re-heading an installed map with these header values (payloads, tag and scalar
kept) gives the same file for 56 of the 142 installed maps (both roots; 87
distinct contents). The other 86 are the version-1300 maps; each differs only
in the version field. The census tests the file header, the record order and
the header lengths, not any payload, and sees only the loose `.alm` files of
the two root folders and the `scenario.res` members. Every installed map
carries one scalar and one tag on all its records, and the tile and count
fingerprints of the save. What `L2.15439`, `L2.15440` and the dialog run
`L2.15431` write after the fill, and whether the saved planes equal the fill, is
Unknown.
— R2-ASSET-231, R2-ASSET-232, R2-ASSET-233, R2-ASSET-234

**New map.** The EN and RU editors build a new map from dialog template 0x82
(`Create NEW Map`, the same in both) and fill every cell in one loop:

| Map field | Source in the dialog | Values | Default |
|---|---|---|---|
| W at +0, H at +4 | track bar 0x521 `Map Size`, position 1..5 | 16 + 32, 64, 128, 192 or 240 (any other position 64) | 80 × 80 |
| type-1 tile, word plane +0xc | combo box 0x3fe `Default Land`, item data of the selection | Land 0x14, Grass 0x11, Sand 0x91, Savanna 0xd1, Cracks 0x51, Flowers 0x191, Rocky 0x111, High Rocks 0x1d1, Water 0x211 | index 2 of a sorted list: Grass, 0x11 (Medium) |
| type-2 byte, plane +0x14 | track bar 0x3f8 `Default altitude`, position | 0..126 | 64 |
| type-3 byte, plane +0x10 | none | 0 | 0 |

Check box 0x430 `Randomize &alts` adds -6..+6 (a 15-bit random number divided
by 2730, minus 6) to every type-2 byte in 7..120. Check box 0x431
`Randomize &tiles` replaces every tile by a random word of the row that holds
it in the editor's table of seven-word rows (130 rows; contents not read),
keeping bit 0x2000. Both boxes are clear by default; the altitude pass runs
first. The shading block and its copy are computed after these passes. At
save the transforms above leave a uniform tile of 0x11 unchanged.
— R2-ASSET-469, R2-ASSET-470

**Placed elements.** The editor keeps structures, units and ground sacks in one id map. A new element takes the
lowest free id from 1, map `+0x8c` becomes id + 1 and the position is cell × 256 + 0x80
(R2-ASSET-256). These are EN reads; RU is read for the document creators only. A new unit copies the template unit with the current player as owner and, when the template
holds a sack, a copy of that sack with `+0x04` = the unit id and its bound type-9 elements. A new structure takes
the template's kind, x, y and word `+0x0c`, the current player when the template has none, and, for the Shop, Inn
and Pointer classes, a default type-11 entry with the structure's id (Medium: class-to-list link by list identity). A ground sack is created only with at
least one item; its `+0x04` is written as 0. Dialog fields, default record contents and the object tool are
unread (R2-ASSET-257). Deleting a unit (EN bodies read; RU removes only the sack at the unit's sack index; ground-sack delete and move are
read in EN only) removes its sacks and bound type-9 elements and renumbers the later
bindings and sack indices; deleting a structure removes its mode-4 type-9 elements and its type-11 entries.
No other id changes, map `+0x8c` is not lowered and type-7 and type-10 records are not touched, so a script
reference to a removed id stays (Medium: the bodies read). Moving changes x and y only; the unit's 0x28 high word
and its sack's coordinates follow at save (R2-ASSET-258). The editor's own reader refuses a structure within 8
cells of the map edge (R2-ASSET-259).

## Type-9 records with mode mask 4

An element is, in file order: u32 `+0x00` (only at version 0x3de and above), u32 `+8`, u32 `+0xc`, u16 mode at
`+0x10`, u32 key at `+0x12`, u32 at `+0x16` (bytes `+0x16` and `+0x18` used), u32 count, count × (u32, u16) entries.
Read from RU `L2.05946` and EN `L2.07314`, equal under the address mask. Mode values in the census are 0, 1, 2, 4 and
5. "Mode mask 4" is mode & 4. — R2-ASSET-230, R2-ENGINE-1292

The population of 142 maps (EN 59, RU 83) has 99 EN and 322 RU mask-4 records, on 9 EN and 29 RU map files. Maps 72
and 81 of `scenario.res` hold 27 and 3 in both roots. The 9 mode-5 records are at cell 0,0 and have a key above 32767,
and the 412 mode-4 records have a nonzero cell. — R2-ASSET-230, R2-ENGINE-1009

The mission-load stage builds one object for an element with mode & 4, a nonzero cell and `+4` zero, when the key
names a building by its `+8`; otherwise an error is reported and nothing is built. The object copies the building's
location and owner pointer, the element's `+0x00`, the spell byte `+0x16`, the power byte `+0x18` and the cell low
bytes. `+4` is set by the type-8 arm. Neither the mode-4 stage arm (EN `L2.07317..L2.08244`, RU `L2.05960..L2.05961`)
nor the caster constructor (`L2.05956`/`L2.05954`) reads the trailing count or `(u32, u16)` entries at `+0x1a`
(High for the read bodies, Medium that no other routine reads `+0x1a`); all 412 installed mode-4 elements (98 EN,
314 RU) have count 0; of the 9 mode-5 records the 1 EN record has count 0 and 7 of
the 8 RU records carry count 1..3 (the sack binding of 5 RU mode-5 elements is R2-ASSET-254). — R2-ENGINE-1006, R2-ENGINE-1669, R2-ASSET-230

Each element is bound to one building, by key `+0x12` against the building's `+8`, the type-4 id, and builds its own
caster: two elements with one key build two casters, and the stage arm and caster constructor read do not treat the
elements of one building as a set (Medium for other routines). A key that names no building reaches the message sink EN
`L2.06997` (RU `L2.05959`), which logs the message or sends it to chat and returns after its calls; the stage loop goes on to the next element (Medium that the load goes on: the sink's
callees are unread). The sink adds no reader of a script node's name or text fields. — R2-ENGINE-2154, R2-ENGINE-1006,
R2-ENGINE-1681

The turn routine, once per 16 session ticks (Medium), runs a consumer that walks the objects in the session list. For
each object the spell table at Session `+0xf8` gives T; a unit chosen by the relation bit against T `+0xa` is passed to
the call of `L2.05951`. The turn routine runs when Session `+4` mod 16 is 6, so a caster with a candidate casts once per 16
session ticks, with no mana, timer or cooldown test in the consumer, pick, fill and cast entry (the built unit has no mage bit, so its own cast pays no mana, and it casts once, Medium). Read in RU; the EN call site of the consumer and the
EN type-9 arm are Medium. — R2-ENGINE-1007, R2-ENGINE-1008, R2-ENGINE-1562, R2-ENGINE-1740

The candidates are the units of the map list whose cell is within `+0x00` cells (Chebyshev (Medium) distance, a square; the absolute value, the position-word encoding and the list builder are unread) of the record's
cell, then the relation filter; no Spell Max Range is compared in the bodies read. Map 72 holds radii 5 to 8 and spells
10, 2, 16, 6, 5 and 18, power 255 except two Stone Curse records. — R2-ENGINE-1560, R2-ASSET-334

The cast body builds a new Unit object in state 13 with the record's spell, the power byte as its skill in the spell's
sphere, wind-up 1 and recovery 1, aimed at the chosen unit, and the cast routine then applies as for any unit. The world phase deletes
that unit when its recovery ends, so it casts once (Medium). — R2-ENGINE-1561 (amended), R2-ENGINE-1740

Field ranges: spell 1..29; power 2..255; `+0x00` 1..9 on mode 4 and 0 or 2 on mode 5; cell low bytes up to 243 and
242. The consumer tests no range of the spell or power. `+0x00` is the radius in cells of the candidate fill; the power byte
is the skill of the built unit in the spell's sphere; with the unit's Mind of 30 it equals the spell power (Medium). — R2-ENGINE-1009,
R2-ENGINE-1560, R2-ENGINE-1561, R2-ENGINE-1740, R2-ENGINE-1741

Type-4 `+0x0e` is resolved at load into the building's `+0x14`. The built object copies that pointer, and the consumer
uses its word `+4` as the row of the relation matrix. A call of `L2.01703` whose computed value is not below its target's word `+0x42` removes the objects whose
location word `+2` equals the target's (the cell word only). That the target is the building class is Medium. In the RU
image the resolver has two direct callers: the blow HP application and Blizzard's damage object, so a building struck by a
blow or by Blizzard's object with a value not below its `+0x42` stops its casters; a script kill (action 26) leaves them and lethal Fire Ball removes them (RU, Medium; R2-ENGINE-4043); the
other spells' hits are not shown to remove them (other paths not shown). — R2-ENGINE-1010, R2-ENGINE-1563

In EN the resolver `L2.07738` has two direct call sites (`L2.17277`, `L2.17278`; byte scan of `E8`/`E9` and dwords),
so, as far as the direct-call scan sees, only those routes and the drain `L2.01867` (two sites) stop the casters
(Medium for "only"); a script kill (action 26) leaves the records and lethal Fire Ball removes them (RU,
Medium); the hits per turn are Unknown. — R2-ENGINE-4043

The objects are in the document's caster list and are saved and loaded with it; LOAD calls the list reader, whose bodies are unread (Medium that it rebuilds the list from the file).
— R2-ENGINE-1011

## Placement fields and catalog keys

What each placement names, per record type, in EN and RU unless stated.

**Type 4.** Element: x (+0x00) and y (+0x04), of which the loader keeps `x >> 8` and `y >> 8` (cell coordinates; the
EN location routine `L2.07308` keeps `(y << 8) + x`, which has the form of the plane key; EN body read, Medium that the
coordinates index the planes, R2-ENGINE-1802); kind
dword (+0x08); word +0x0c; owner word (+0x0e, low word of a dword); id (+0x12, i16). A kind of 0x21 or with bit
24 is stored as 0x21 and reads two more dwords; when the sum of their low bytes is above 0 they replace row
parameters 0 and 1 (the size, Medium; all 41 EN and 170 RU 28-byte elements of the census do, so the census
cannot show the other case). Shop, Inn and Pointer kinds select those classes; every other kind is a Building.
An unknown owner keeps the building and logs a warning. — R2-ENGINE-1288, R2-ENGINE-1289, R2-ASSET-237

A Building whose cell lies in the 8-cell border band is not moved or refused on the EN path read: the position
build and the constructor compare nothing; that it stays at its cell is Medium (base constructor unread).
— R2-ENGINE-2096

Readers of each element field in the type-4 pass, per arm (EN and RU masked-equal; every load of the element in the
pass is followed by a dereference, and an element copy held elsewhere is not followed, Medium; other readers of map
list +0x390 are not censused, Medium):

| File offset | Field | Shop | Inn | Pointer | Building | Claim |
|---:|---|---|---|---|---|---|
| 0x00, 0x04 | x, y | location | location | location | location | R2-ENGINE-1802 |
| 0x08 | kind | class tests, kind byte | class tests, kind byte | class tests, kind byte | class tests, constructor argument | R2-ENGINE-1802 |
| 0x0c | word | not read in this pass | not read in this pass | not read in this pass | zero test; a zero is copied to Building +0x42, a nonzero value is not read and +0x42 keeps row parameter 3 | R2-ENGINE-1802, R2-ENGINE-2656 |
| 0x0e | owner word | owner resolve | owner resolve | owner resolve | owner resolve | R2-ENGINE-1802 |
| 0x12 | id | list compare, object +8 | list compare, object +8 | compare over map list +0x34c, object +8 | object +8 | R2-ENGINE-1802 |
| 0x14, 0x18 | extension (kind 0x21) | not read in this pass | not read in this pass | passed on | constructor arguments | R2-ENGINE-1802 |

Shop kinds are 0x22, 0x23, 0x5d..0x5f and 0x69..0x6b; Inn kinds 0x43..0x45, 0x63..0x65 and 0x6f..0x71; Pointer kinds
0x46..0x4b; every other kind takes the Building arm. — R2-ENGINE-1802

The kind byte indexes by position the collection the building initialiser reads (the row is at the array
pointer held at collection +4, plus 0x1c × kind, with no bound test): kind 0, or a kind above the collection's
count minus one, gives a Building with no row and no registration. Row parameters 0..5 fill the size, a byte, two words and two
dwords of the Building; for a Building-arm kind, word +0x0c equal to 0 clears one of those words (+0x42). That the
collection is data.bin Buildings and which title each parameter is are Medium. — R2-ENGINE-1289, R2-ENGINE-1802

Structure word +0x42 after load: the Shop, Inn and Pointer constructors run the Building constructor, whose init
stores row parameter 3 at +0x44 and copies it to +0x42 for every class of a kind with a row (kinds 1..count − 1; every installed element) (EN and RU; RU Pointer Medium). The Building
arm's zero test then clears +0x42 when file word 0x0c is 0; any nonzero word, 100 in most elements, leaves parameter 3,
and Shop, Inn and Pointer kinds keep parameter 3 for a zero word too. Check 21 returns the signed word +0x42 of the
structure its operand names, unchanged. — R2-ENGINE-2656

In the installed maps (EN 59, RU 83: the `.alm` files of the root folder and the `.alm` members of `scenario.res`;
other archives including `world.res`, saves and user maps are not in the population) every kind lies in 1..179;
data.bin Buildings stores 180 rows, and that this is the collection the loader indexes is Medium. Every owner
word lies in 1..player count of its map, and no id repeats within a map. Word +0x0c is 100 in 3,056 of 3,270 EN
elements and in 5,744 of 6,081 RU elements, and 0 in 203 EN and 312 RU. — R2-ASSET-237, R2-ENGINE-1289

The kind's row is listed per kind in [the definition tables](map-definitions.md#type-4-kind-to-databin-buildings-row):
EN 176 distinct kinds in 3,270 elements, RU 178 in 6,081, every kind with a row. The 28-byte elements are all kind
0x21 (EN 41, RU 170); their two extension dwords are 2..11 in EN and 2..17 in RU, in the pairs the page lists, and they
replace the row's size: the cell setter registers a by b cells from the element's cell (R2-ENGINE-2658); Building +0x42, which a zero word +0x0c clears, otherwise holds row parameter 3
(R2-ENGINE-2656). — R2-ASSET-317, R2-ASSET-318

**Type 5.** File +0x00 plus one becomes Player byte +0xa44, the colour (R2-ENGINE-963); the client keeps the colour it had at the join until a LOAD or Restart (R2-ENGINE-5673, Medium for the order); +0x04 AND 0x2 (value 3) sets Player +0xa60 to 1; +0x08 is
not read by the Player builder; the name is 32 bytes; the low byte of each of the 16 diplomacy words fills the
session matrix, whose diagonal is forced to 0x12. No comparison of the player count with a constant was found in
the type-5 case, the Player builder or the diplomacy routine as read (the type-0 count reader was not read).
— R2-ENGINE-1291

The cast message of a casting building's temporary unit is sent only for Delivery 2 spells, with the unit's cell: type 0x8b, or 0x8c for row 11 (R2-ENGINE-5701, High / Medium, amending R2-ENGINE-2807).
Casting buildings walk the world unit list from its head, in the order units were placed, and draw one of the units in range at random (R2-ENGINE-5720, High / Medium, amending R2-ENGINE-1560).
A unit placed at health 0 is in state 0 from its first step, counts N steps down and dies at step N + 1 when its kind is above 1 (R2-ENGINE-5703, High / Medium).
An action number whose node was not built is appended to the trigger as subscript 0, the first built action (R2-ENGINE-5702, High).
A map creature's book comes from Units values 0x30, 0x32, 0x34 and, replacing it, the knownSpells mask 0x38 (R2-ENGINE-5717, High / Medium).

A pair of Players whose words the type-5 rows do not fill starts with the value the session join gave it from the
default bytes 1, 1, 0, 0: 1 both ways when exactly one of the two Players' kind bytes (M[n][0], M[i][0]) is zero, else
0 (no decoded base-register store at Session +0xa8bc..+0xa8bf found, Medium: other write forms not swept; R2-ENGINE-2652
item 4 and R2-ENGINE-4441 name later writers). — R2-ENGINE-4442

File +0x08 is 5000 or 0 in every installed record; the editor gives a new player 5000 in a field whose file
offset was not read. — R2-ASSET-238, R2-ENGINE-1293

**Type 6.** A record without flag 0x10 names a Units row by `serverID`, scanned from the last row down to
row 1; a miss builds the unit from row 0 (Medium). Installed definition ids are 600..999 without flag 0x10
and 1..10230 with it. — R2-ENGINE-1290, R2-ASSET-239

The lookup compares the full dword id with Units parameter 0x37 or, with flag 0x10, Humans parameter 0x18, from
count - 1 down to 1, and skips a row whose row-test result is zero (read as a row without a parameter array, Medium); its helpers are read in EN (High) and by shape in RU (Medium; the Humans lookup helpers are equal in RU under the mask, R2-ENGINE-742).
Every installed record resolves in the `world.res` Data.bin (Medium that this is the table the game loads; EN 241 and RU 250 distinct pairs, none matching two rows; table in [the definition
tables](map-definitions.md#type-6-definition-id-to-databin-row)). The Data.bin collections have the shapes in
R2-ASSET-320. — R2-ENGINE-1512, R2-ENGINE-1514, R2-ASSET-316, R2-ASSET-320

**Type 9.** Mode below 4 with a nonzero cell, mode & 8 (a unit's spellbook, keyed by unit) and mode & 4 take
separate arms. The grammar and the first two arm tests are read in the committed stage windows; the mode & 4
arm lies past their end and rests on R2-ENGINE-1006 at its grade. Installed maps have no mode 8; every mode-4 key equals a type-4 id of the same map.
A record with mode & 8 adds one spell to one placed unit: dword +0x12 of the element is the unit's key, word +0x16 the spell and its book
slot. A unit without a book gets one. The arm runs only when dword +4 is 0 and uses no other word, so the record sets no mana, power, chance or reuse time (R2-ENGINE-5589, High / Medium).
In mode below 4, the stage indexes point-list entries 0 (source +0x36/+0x37) and 1 (target +0x38/+0x39) through EN `L2.08347` with no bounds check and no trigger-cell substitution. At cell entry, the consumer passes record source bytes (+0x36, +0x37) unchanged through the cast wrappers and position setter without testing for zero, so zero source bytes place the temporary actor at cell (0, 0) with sub-cell (0x80, 0x80). The following application targets the entering unit on the unit-targeted path (state 0xd) or record target bytes (+0x38, +0x39) on the point-targeted path (state 0xe); projectile spells (`param5 == 2`, other than 0xa and 0xb) compute flight delay from the distance between actor position (0, 0) and the target position in EN `L2.03854` (RU parity of `L2.05953`/`L2.02599`/`L2.08352`/`L2.08354` and per-spell reads inside `L2.01692` Medium).
— R2-ENGINE-1292, R2-ASSET-240, R2-ENGINE-1698

**Cell events.** The stage hands bytes `+0x16`, `+0x18` and the low bytes of entries 0 and 1 as a six-byte event to
the writer `L2.03589`, which stores it at `+0x34..+0x39` of the cell's terrain record, creating the record when absent
and replacing an earlier event; script action 25 is the writer's only other direct caller. Event 23 (`0x17`) passes a unit
whose step ends at the cell centre to the cell move toward the target cell `(+0x38, +0x39)`, which refuses it when the
move test fails (Medium for units outside the three step callers; nothing observed in the original);
its power and source bytes are unread (Medium). Both roots ship 16 EN and 18 RU type-9 records (mode below 4, cell
nonzero) whose event byte is 23 and that the stage hands to the writer (Medium that a move follows), 5 EN and 6 RU of them with the target equal to their own cell; 18 event-23 cells per root lie one cell right and
down of a Teleport Pad's base cell. — R2-ENGINE-1776, R2-ENGINE-1778, R2-ENGINE-1779, R2-ASSET-387

**Editor catalogs.** The EN map editor reads `objects.reg`, `units.reg` and `structures.reg` under
`graphics\` and `templates.bin`. That it opens `world.res` was observed in an uncommitted scan and is Medium,
not reproduced. Which catalog index becomes a kind or a definition id,
and the dialog-set fields of a new placement, are Unknown; what the editor stores for a new element is in
[Editor write sequence](#editor-write-sequence). — R2-ENGINE-1293, R2-ASSET-257

<a id="not-yet-surveyed"></a>

## Authoring limits and Unknowns

Type 10 and 11 fields are decoded to the program fields that receive
them above. The 11c count reader is the state-15 arm (R2-ENGINE-518; that it
is the only reader is Medium). Order 0xf, from message type 0x24, reaches the
handler that sets state 15 (R2-ENGINE-607, R2-ENGINE-519; other producers of
order 0xf were not searched). A Pointer kind's literal registered bounds remain
Unknown (R2-ENGINE-605, amended by R2-ENGINE-849/850; the former 3x3 size label
is retracted). What an Inn offer is and which event builds the offer list also
remain Unknown (R2-ENGINE-536). So does the reader of unit-record
0x0a and 0x20 outside the two bodies read. EN and RU differ in one type-10 store: the
RU group object stores the group's spread at +0xbc, the EN object keeps 0
there (R2-ENGINE-511). With 0 the positioning routine gets the member's own position; which cell the member takes
after placement is Unknown. On the EN direct restore path, the position copy takes x and y from the template before positioning (Medium for the search origin). The virtual restore path for a given monster is unresolved (R2-ENGINE-1818, R2-ENGINE-1867). Seconds per container pass are Unknown (R2-ENGINE-1817). Type 12 is decoded above (R2-ASSET-084). The editor's
full-map writer declares type 0's 644 bytes as a constant while it writes 660
(R2-ASSET-231). Why the constant is 644 remains Unknown. See [Editor write sequence](#editor-write-sequence).
— R2-ASSET-023, R2-ASSET-024, R2-ASSET-231

Installed W/H maxima are 256, object-count maximum 324 and unit-count maximum
785; these are not format limits. The player record has sixteen diplomacy
slots, while the installed maximum player count is 15. R2-ASSET-027 is
partially retracted only on attribution of the ROM1 comparison maxima:
478 objects belong to EN Beast.ALM, and 1815 units to EN Horror.alm.
Those comparison values are not admission limits either.

Type 0 carries two byte fields beside its dwords: 64 bytes at payload
+0x44..+0x83, loaded to map+0x98, and the closing 512 bytes at
+0x94..+0x293, loaded to map+0xe8 (offsets at version 1600). Neither is
compared on load. Their content, encoding and any shorter limit are Unknown;
the EN map list keeps them as an entry's strings +4 and +8, which are its displayed name (R2-ENGINE-5859) and its description, shown as a hint
(R2-ENGINE-2143, R2-ENGINE-6111). — R2-ENGINE-2111, R2-ASSET-024

The client's map build copies the 64-byte field from map+0x98 into a Session
string at Session+0x1c8 and then frees the map object. No instruction of six
address and byte forms with displacement 0xe8 lies under the four direct
callers of the record-reading map constructor in either root, so no reader of
map+0xe8 through the map object in those callers is found (Medium); readers
that parse the file's type-0 bytes themselves, the callers of the two other map
constructors and the unclassified rows are not excluded. The two
readers of Session+0x1c8 that were read put it into the mode-3 announcement text (R2-ENGINE-2142); a
screen that shows it is not found (Medium: the other mov-form rows are unclassified and `L2.09858` is unread).
— R2-ENGINE-2112

The only formatted text-file names found in the client and server images are
`main\text\mission%d.txt` and `main\text\Docs\%d.txt`; no text file named after a
map is found (Medium: one EN loader call, `L2.10092`, and one RU call, `L2.10100`,
pass a local buffer whose fill is unread, the names at six RU sites are
undecoded, and a name assembled at run time is not excluded). — R2-ENGINE-2141

In mode 3 the client formats Session+0x1c8 into the announcement text
`servername=%s&version=1.01&mapname=%s&mapsize=%dx%d&difficultylevel=%d&players=%d&ip=%s`
and passes it, for each entry of its announcement list, to a routine whose three
imports match InternetOpenA, InternetOpenUrlA and InternetReadFile in argument
shape (Medium), with Session+0x1cc as the difficulty level; an empty name formats
`mapname=no map` (EN body; RU same shape). — R2-ENGINE-2142

The EN multiplayer map list reads type 0 straight from each map file. The
64-byte field is kept as the entry's string +4; the file name replaces it when no
character passes a character test whose body is not read. The 512-byte field,
with each newline turned into `#`, is kept as string +8; an empty one takes
the name. An entry is kept and posted with message 0x461 only when the dword after
the 64-byte field (map+0xd8 in the loader) is above 1; the map choice
shows them as the name and, in a hint, as the description (R2-ENGINE-5859, R2-ENGINE-6111). The
client map loader reads both fields into locals that no instruction of its windows
up to `L2.09857` names again (Medium for the tail). — R2-ENGINE-2143

The list reads `*.alm` in the folder current at program start and needs the header
string `M7R` with a count of at least 2. A host whose `maps` section names no map
(and no `-map"` argument) gets the map view that starts this list (the section-name
test `L2.08598` and the file the parser reads are Medium and Unknown in
R2-ENGINE-1819). The view's OK and enable tests compare only L <= v + 1 <= U, v from
the last character of the item text (R2-ENGINE-2633); what the predicate `L2.12217`
(field-6 number not 16) gates is Unknown. Medium that the view's items are built from
the posted entries and that the digit is dword 0x88. — R2-ENGINE-2635, R2-ENGINE-2143

Complete ROM2 field meanings, arbitrary malformed-map acceptance, a ROM1
hard player-count rejection above its installed maximum of nine, and the
type-ID-to-definition consumer link remain Unknown. See
[ROM2 Data.bin](../rom2-databin/format.md).

## Player records and native activity fields

Native activity is runtime state. Its recount rebuilds coverage before the
mark pass and includes zero-class owners' nonnull +0x38 actors as extra
producers. Authored Player type is not proved equivalent to that runtime
class; every list membership and +0x38 producer remains Unknown.
— R2-ENGINE-087

The selected EN/RU owner-record builder walks argument+0x28 records, copies
a name and other fields, and separately sets owner DWORD+0x2c. It becomes
zero for record ordinal 1 under Session+0x74==0; the observed condition is
not a direct copy of an authored type DWORD. Registration derives owner
u16+0x32 through +0x30 from a runtime owner key, and archive loading copies
loaded +0x30 to +0x32. Actor DWORD+0x14 supplies the owner receiver.
— R2-ENGINE-071, R2-ENGINE-072

The Player builder takes the type-5 records in file order. Record 1 reuses the
only owner when Session +0x74 is 0 and the owner count is 1; every other record
builds a Player, copies the name (record +0x14, file +0x0c) to Player +0x18
with no conversion, stores the 1-based ordinal at +8 and registers it at the
tail of the owner list. Every record then stores file +0x00 + 1 at Player
+0xa44 and file +4 bit 2 at +0xa60. A LOAD restores the saved list order. The
compile keeps the last group stored for a number while it walks owners in list
order, so a group number used by two type-5 records acts on the later
record's group. — R2-ENGINE-3534, R2-ENGINE-3535

Player words in the map: the type-4 owner word (file +0x0e) and the unit owner
word (file 0x18) hold a type-5 ordinal, the only two words passed to the owner
lookup by key from its two direct callers; the lookup by name is called with
`Self` or run-time strings of unread origin; type-5 +0x00 is the player number; the 16 relation words of the k-th
type-5 record fill the matrix row of the Player with registration word k,
column c + 1 for word c; script parameters of player type name players too.
No other record word reaches an owner lookup in the code read (Medium; type-10
stage, compile and indirect calls unread).
— R2-ENGINE-3530

The existing player-record grammar supplies no proved authored owner-type
or activity-mask default. Native table-to-Data.bin identity, NPC registry
joins, human/AI classification and complete control-record mappings remain
Unknown for the selected producer chains. — R2-ENGINE-072

On the selected native new-owner path, owner record DWORD+4 is copied to
runtime owner DWORD+8. Map actor lookup compares signed actor-row WORD+0x14
to that field; a global-head match selects the first owner used by the literal
consumer. This is a conditional native receiver join, not a complete stored
record-type mapping or an ordinary-start member population. — R2-ENGINE-155

Actual first accepted row, entering owner actor contents/order, uniqueness,
final numeric identity and ordinary-start literal success remain Unknown at
outer caller predicates, lookup-next/world results, receiver aliasing and
callback effects.
— R2-ENGINE-158

The selected initialization does not establish the numeric Session DWORD+0x174
used by the map-actor insertion predicate. Its local stores, pointer-mediated
write, unexpanded eligible callees and opaque/indirect calls leave field
production and runtime aliases Unknown. — R2-SESSION-068

## Blizzard placement eligibility

The .alm-named campaign archive population has 46 parsed maps per root, with
4212 EN and 4234 RU type-6 placements. Map hashes agree for 42 pairs; 110.alm,
42.alm, 52.alm and 74.alm differ. Only 110.alm differs in placement count,
259 versus 281. These structural counts do not establish Blizzard casters.
The placement spellbook offset/bit and creature/item joins remain Unknown;
loose maps and magic-based discovery were outside this population
(R2-SESSION-162).

## Book and item casts, potions, school experience and kill value

A cast subtracts mana only when the caster's byte +0x4c has bit 4 set and the cast uses no item (+0x68 is 0); it then subtracts the spell's cost word +0xc from mana +0x9a. In the cast routine of the EN client, the RU client and the RU server, a caster whose byte +0x4c lacks bit 4 has no cost compared or subtracted; a caster with bit 4 and no item pays the word +0xc. That no other path charges mana for a cast is Medium: only word stores to +0x9a were censused (R2-ENGINE-2255, amending R2-ENGINE-544 and R2-ENGINE-018).

In RU, the school experience of a cast takes its cost from parameter 1 of the row the spell ID selects in the table at L2.08633, and the slot body reads no spell word +0xc. That this table is the Spells table and parameter 1 the Mana Cost column is Medium (R2-ENGINE-2256).

In RU, the bodies read of a Stone Curse cast from a staff (cast routine, point apply, Stone Curse arm, common suffix) call no award slot: the point apply's +0x70 call needs caster +0x68 = 0. The callees listed in the card are unread, and the census attributes calls to the nearest prologue, so the whole path is Medium (R2-ENGINE-2257, amending R2-ENGINE-487).

In RU, a kill pays the killer trunc(0.5 x V), where V is the victim's stored value +0x1c. For a human, Human slot +0x5c stores V = trunc(0.01 x the sum of the five school experiences). Template load, the item routines and item use call that slot; the award, a skill raise and recompute do not in the RU bodies read (Medium for completeness). Experience gained since the last call therefore does not count in V in those bodies (R2-ENGINE-2258, amending R2-ENGINE-480).

In RU, the item cast takes one unit of the bag item at the message's bag position. The arm that takes the bag item reads no item class; whether the client sends the message for an item without a castSpell first effect is unread. It casts only when the item's first Effect has tag 0x29 (castSpell). An empty Effect list or another first tag ends the arm after the take; no code in the arm puts the item back (Medium that it is lost). On the cell path, a spell whose row parameter 4 is not 2 returns the item to the bag (R2-ENGINE-2259, amending R2-ENGINE-405).

Item use reads no charge count. A potion Effect with flags 0 becomes singleuse (8). An Effect with neither bit 1 nor bit 2 in its flags, such as singleuse or charges alone, fails the entry test of attach and starts directly, once. A health Effect raises health up to the maximum, and a mana Effect raises mana up to the maximum. A drinker at health 0 or below gets the item back unchanged. No installed MagicItems or Spells row uses the charges keyword (R2-ENGINE-2260, amending R2-ENGINE-1831).

Such an Effect starts without a record, so a repeat does not renew it. Its stat delta adds again: attribute words cap at 100, and modifier bytes add unless the singleuse flag is set. No maximum is taken and the Effect is never linked, so no timer ends it; whether recompute (slot +0x58, unread) drops the added value is Medium, and no installed row reaches the case. The same-ID renewal applies only to Effects that pass the entry test (R2-ENGINE-2261, amending R2-ENGINE-1164).

Potion Medium Mana holds mana=+30 and Potion Big Mana holds mana=+100; Potion Big Healing holds health=+100. A living fighter with a mana maximum gains up to the potion's amount, capped at the maximum. Neither item use nor the mana arm tests the caster's class; the Human slot +0x40 gate of R2-ENGINE-1831 tests the mage bit only for Armor, Shield and Weapon items, and that a potion passes it is Medium (R2-ENGINE-2262, amending R2-ENGINE-1695).

Drop places and the map mode word (R2-ENGINE-2286): party placement reads Session +0xc0, which the compiler fills with one word per script action 65538, x = low8(parameter 0) and y = low8(parameter 1) (R2-ENGINE-2650: High on the victory path, Medium for other writers); map header dword 0x84 above 1 sets Session +0x74, the one-map mode, and dword 0x88 is the join bound (Medium).

Map checks (R2-ENGINE-2287, EN): in the EN bodies read, none of seven editor conditions refuses the load (Medium; kind 0x21 only for the building overlap; the drop place is a script action 65538, R2-ENGINE-2650, and the compile appends it with no test of its cell). For a kind-0x21 building over a held cell the setter returns 0 at the first held cell, the init does not test the result and the building is kept with the cells registered before it (High); for other kinds the path through the init is Unknown. No read body refuses the map for a repeated sack item (Medium), a missing script object (Medium) or a missing dialogue key; no message record type exists (Medium). The EN map-name copy to Session +0x1c8 takes its length from lstrlenA over the source, so it does not stop at the 64-byte field end; the destination routine L2.06092 is unread (Medium).

Text fields (R2-ENGINE-2288): the player name is 32 bytes, a node name and each of ten node texts 64 bytes, a trigger prefix 128 bytes, the map name 64 and the description 512; the 48-byte unit record has no text field. The loader reads them raw at their widths and converts no code page; in EN the map name is copied as a zero-terminated string (Medium), so 63 bytes and a zero fit. The code page is Unknown (Medium for the 866 reading of R2-ENGINE-3535). The Player builder copies the player name to Player +0x18 with no conversion; RU maps a byte above 0x7f onto the glyph range of a code page 866 letter, EN onto glyph b - 0x20 (the 866 reading is Medium; glyph shapes Unknown); neither editor imports `CharToOemA`, `OemToCharA` or their buffer forms from USER32 (a scan of ten named imports in USER32 and KERNEL32; 24 conversion references, `GetOEMCP` and the wide-character calls, unread) (R2-ENGINE-3535). No such field of the installed maps holds a byte above 0x7f (R2-ASSET-471).

Party at a one-map start (R2-ENGINE-2289): in EN the party is the joining hero's and is placed from the Session +0xc0 drop list (filled from script actions 65538, R2-ENGINE-2650) or the random fallback; a Player with no hero gets none. No map field declares a party; the map's units stay their owner's actors (Medium).

Unknown record types (R2-ENGINE-2290): the EN and RU client loaders and the RU server loader compare the type with 12 unsigned; a larger type goes to stream slot +0x30 with the header's payload size and 1 (a seek, Medium) and back to the loop head. It counts toward the file's record count and sets no status on that path. Types 1, 2 and 3 do not seek to the record's end (R2-ENGINE-1338); the arms of the other known types were not read here for a seek, and the header reader's 0x3e8 case is unread (R2-ENGINE-1666). A type above 12 is passed over by its declared size: High for the compares and pushes in the three listings (RU client by R2-ENGINE-1338's masked equality), Medium for the seek (R2-ASSET-129).

Type-3 values and the bridge (R2-ENGINE-2291): the terrain build and the server act on a nonzero byte only; the client draws the registry row that the value names (R2-ENGINE-5587). A kind-0x21 type-4 element is a building of a by b cells from the low bytes of its two extra dwords, drawn in nine pieces per cell in EN.

The least map (R2-ENGINE-2292): before its record loop the loader sets W = H = 16; the loader sets status 5 without a type 1 and status 6 without a type 2; with no type-0 record the map name and description are empty and the two dwords after the name field are 1; a null +0x3c gets a default 0x4c-byte object. The map build accepts on the type-2 pointer alone; what follows a map without type 1 is Unknown. A start of such a map in play is Unknown.

Sack item word and recipes (R2-ENGINE-2293): the item word's one reader found is stage C, which equips an item whose word is nonzero and bags one whose word is 0. A scan of EN and RU allods2.exe and RU a2server.exe for ASCII strings of four or more bytes ending in a zero byte that match recipe|combin|craft|ingredient|alchem|mixtur finds one hit per image, the import name CombineRgn; Cyrillic, zero-less and wide strings were not searched (Medium). Stage C equips a nonzero word in EN only when Session +0x74 is 0, in RU always (R2-ENGINE-1328). No map record type 0..12 is a recipe record (Medium).

Person class word (R2-ENGINE-2500, Medium): a person's actor word +0xe is the typeID word the Humans row read leaves (row index unread), replaced with 0x21..0x24 when the template load gets its hero argument or the name equals `Hero`; the EN map builder passes the hero argument when `_Hero` occurs after the first character of the name. A zero +0xe leaves the construction message arm. The row is the Humans row whose serverID equals word 0x14, passed to the constructor by name; no two rows reached by installed records share a name, so +0xe is that row's typeID (slot 16) (R2-ENGINE-2654: High for the builder's calls, Medium for the template load's name resolution). Word 0x08 does not set it: it differs from that typeID in 95 of 1,066 EN and 95 of 1,847 RU Humans-arm records, in the rows `2F_Sword3_NPC`, `2F_Axe3_NPC`, `2F_Club3_NPC`, `2F_Pike3_NPC`, `2F_Bow3_NPC` (word 0x08 = 4), `CH_Ranger` (5) and `2U_PeasantFemale` (10 or 14). Gold and drops (R2-ENGINE-2501): no type-6 record holds gold or a drop table, and a ground sack's head +0x10 may reach the add routine as gold (Medium); the death roll uses the definition row's parameters 38 to 40 for a class word of 64 or more with +0x1a0 clear, and a map removes every drop with type-6 flag bit 8 or with relation words that leave bits 0..2 clear toward the self owner.

Header word 0x84 and relation words (R2-ENGINE-2505, R2-ENGINE-2506): dword 0x84 is compared with 1 in the world build (value above 1), which stores the result in Session +0x74; no other use was found (Medium). In the readers found the word is a switch, not a count (R2-ENGINE-2651, Medium for other readers): 0, 1 and negative values give the same store, every value above 1 the same store; a map above 1 sets Session +0x74, which 40 EN routines read (34 named by older claims, 6 unread). The world build also stores the negation in Session +0x178, which nothing reads through the server global. At a start of mode 2 or above server init leaves +0x74 at 0 and the map build's later store sets it from the word (High for the start through EN L2.12276). The +0x74 branches include the type-10 pass, no difficulty scaling, the multiplayer shop and Player rules and the unit sender's field cuts (effects at the cited claims' grades). The relation matrix byte of a type-5 word meets masks 1, 2, 3, 7 and 0x10 at 23 of the first and/cmp sites after 52 addresses per root (28 addresses unclassified), equal in EN and RU; a word of 0 passes none, 2 passes the mask-2 tests, 16 only the mask-0x10 tests, and 18 is the diagonal value. Bit 0x10 is vision (R2-ENGINE-2652): when a's byte toward b has it, b's client gets bit 8 in its word for a (the fog stamp and creature card gate), the unit sender keeps the full fields of a's class 0x21..0x3f units for b, and the server's diplomacy-change text ends with "+ Vision". So word 16 is neutrality with shared sight and 18 alliance with shared sight; 0 and 2 share none (Medium for the client effects). The Session +0xc0 drop list has four reading calls in the server-class code (R2-ENGINE-2504, Medium); its writer found is the compiler's append for action 65538 through compiler +0x28 (High on the victory path, Medium for other writers, R2-ENGINE-2650), and the call at EN L2.11736 is a clear-shaped call in the victory transition (R2-ENGINE-2650).

Name code page (R2-ENGINE-2507): the OEM-to-ANSI and ANSI-to-OEM conversion calls of the game range lie in text and dialogue loaders; none is shown to touch the map name or text bytes (Medium). Two ground sack records on one cell load as one sack in EN and RU (in EN only when Session +0x74 is 0: R2-ENGINE-1328; a map above 1 in dword 0x84 sets it) (R2-ENGINE-2655, High / Medium; R2-ENGINE-2508): the first add creates the cell's terrain record with plane-one bit 0x20 and the sack at +0x10, so the second add's lookup finds that sack; the second record's items join its bag and its gold adds to sack +0x3c. Medium that no other writer of record +0x10 runs between the two records. The pickup arm takes the sack its lookup finds whole (R2-ENGINE-2509, EN, Medium); its link to the pickup message is Unknown.

## Goods, inns and transfers

A map scroll's price is MagicItems column 0 of its row: the base item price slot reads the effect list only for type 5 (a book, Spells parameter 21 of the first effect, 0 with no effect). A type-9 element's spell power does not enter. High for the slot in EN and RU, Medium for every scroll in play (R2-ENGINE-2335, amending R2-ENGINE-267 and R2-ENGINE-941).

An enchanted weapon, from a map or a shop, costs its base product plus each castSpell (0x29) effect's own price, plus one surcharge on the sum S of the other effects' sizes; then a signed compare holds the total at 19999999. The spell price takes the type-9 power without the shop's level bound (R2-ENGINE-265); the word is 16 bits, signed. A tag-1 effect returns its own dword at once, with no cap. High for the slot, Medium for prices in play (R2-ENGINE-2336, amending R2-ENGINE-267).

Enchanted armour, of a town or of a map, is priced by one slot. The first tag-1 effect in list order ends the walk and its dword is the price, uncapped. A negative S adds the negative surcharge trunc((1.5^(S/70) + 1) x S x 50), and no lower-bound compare stands in the slot. High for the walk and the signed arithmetic, Medium for exact prices (R2-ENGINE-2337, amending R2-ENGINE-267 and R2-ENGINE-1824).

After the entry exits of R2-ENGINE-536 (finished quest, open quest of this player and Inn, an existing offer list), a ROM2 map Inn adds an item-delivery offer when the quest helper holds more than one Inn and the Inn's 11a word +0xd4 is nonzero; the offer holds that word as item (Medium: the ID reading) and another Inn's ID. A message delivery needs another Inn that the building list holds. No test of owner, distance or item stands in the helper, block 10 or the item arm read. Taking an item delivery builds an item of kind 0xe with the word and puts it in the hero's pack. High for the gates, Medium for the message kind and the ID reading (R2-ENGINE-2341, amending R2-ENGINE-536 and R2-ASSET-132). RU periodic item and timed-arrival handlers are identified (R2-ENGINE-2365, R2-ENGINE-2367). Other completion paths, observed play and matching EN/server transitions remain Unknown.

An Inn's gold reward is trunc(R / 250) x 250, R being the finished quest's reward dword held to 250..16383000. The whole amount is paid at once when the reward is chosen. High for the arithmetic, Medium for the shown number (R2-ENGINE-2342, amending R2-ENGINE-536 and R2-ENGINE-1912). The clamp and payment apply if construction proceeds. A first matching entry with zero reward reaches the same owner-byte gate as no entry (R2-ENGINE-2369).

An Inn's skill training spreads A = 250 x trunc(R / 250) over skills 1 to 5 in order with a carry c: the main skill and skill 5 do c += trunc(A / 5), each other sets c = (c >> 3) + trunc(A / 40). Experience is held at T(100); the excess passes to the next skill and what remains after skill 5 is lost. The level is written only for a skill left below T(100). High for the arithmetic, Medium for the meaning in play (R2-ENGINE-2343, amending R2-ENGINE-489 and R2-ENGINE-536).

Script action 28 moves every item of U's pack to V's when V's pack holds fewer than 1024 entries; the count is tested once. At 1024 or more V's pack is unchanged, U gets a new empty pack, and U's items stay in an old pack that no field read holds (lost in play: Medium). High for the bodies (R2-ENGINE-2344, amending R2-ENGINE-1748 and R2-ENGINE-1828).

In EN, goods of a map sack with a unit owner go to the unit of the highest type-6 index placed with that identity: the builder registers the rows in index order, the stage fills its unit table in unit-list order and a later unit replaces an earlier one of equal key (the RU builder order is Medium). The earlier unit gets none of that stock. High for the table, Medium for the RU builder order, the file's row order and units registered by other callers (R2-ENGINE-2345, amending R2-ENGINE-1326 and R2-ENGINE-1818). The second registration site, `L2.05677`, is the Outpost respawn, which re-registers its members after the map load.

The EN insert-at body `L2.08358` is read and equals RU (R2-ENGINE-2338, amending R2-ENGINE-1803). The EN armour copy constructor `L2.08833` is read; no copied byte was found to be a durability (Medium; R2-ENGINE-2340, amending R2-ENGINE-1867; R2-ENGINE-5770). The reward list builder `L2.00058` is read for its clamp 250..16383000, its gold entry and its skill entry; the RU ordinary-item and class-0xfffd selection arms are now identified by R2-ENGINE-2369 (R2-ENGINE-2342, amending R2-ENGINE-943).

| 11a field | Role in the delivery census | Claim |
|---|---|---|
| +0 (dword) | Object ID; last matching row within the map determines the inn fields | R2-ENGINE-2371 |
| +4 (dword) | Flag 2 retains the low word at +8; other bits do not supply this item word | R2-ENGINE-2371 |
| +8 (low word) | +8 low word is passed by block 10 when retained and nonzero. Its item-ID interpretation and the identification of the generator receiver as the placed inn are Medium (R2-ENGINE-2341 and R2-ENGINE-536). | R2-ENGINE-2371 |

Type-11a population: 376 entries on 12 of 13 EN root maps and 477 on 29 of 37 RU root maps. The 46 campaign maps per root contain zero. Before grouping, 223 EN and 250 RU entries have flag 2 and a nonzero low word. Using the last row for each map/ID leaves 27 configured pairs on 9 EN root maps and 48 on 16 RU root maps. Offer frequency is Unknown (R2-ENGINE-2371).

## Save and restore of mission fields

RU archive load of [Session+0x7c]+0x10 clears the list, reads a count and appends at the tail each object read with class record L2.11225; that record has no data reference, so no other class names it as base (R2-ENGINE-2394, amends R2-ENGINE-1011; High / Medium / Unknown). Unknown: the map-stage append in play, a list pointer held in a local, and the count and objects of the list after an original load.

EN LOAD empties the caster list and creates each element through the class record `L2.12040`; the routine at record +0xc, when nonzero, runs before the serializer reads +0x3c, the block and the owner key (value unread; R2-ENGINE-2616; High / Medium). The next session tick that passes the turn test starts one cast per caster with a pick survivor from the saved Q +0x14, +0x3c and block bytes, the session table `[Session+0xf8]` (fill unread) and the pick (R2-ENGINE-2615, R2-SESSION-665, R2-ENGINE-2506, R2-ENGINE-1008; Medium).

The RU `call [reg + 0x64]` and `call [reg + 0x68]` sites near the kill route R2-ENGINE-1158 number 27 and 21; 8 lie in the unit range and 5 sites at +0x5c4 or +0x370 receivers are read as interface calls, not Unit methods (R2-ENGINE-2461, amends R2-ENGINE-1158; Medium / Unknown).

Terrain step cost per type (second game, EN and RU allods2.exe): code defaults 8,8,9,14,6,12,11,16,8,6 for Land to Road, the world.res map.reg entry 8,8,8,14,6,12,8,16,8,6; no map field carries a cost in the readers found (R2-ENGINE-2536; High for the values, Medium for which set applies, Medium for the absence of a map field). The entry `data/map.reg` exists in `world.res` of EN and RU and `world_srv.res` of RU, three equal copies, among the `.res` archives at the top level of the two install roots; no loose-file listing is committed (R2-ENGINE-2593).

The slot +0x44 route `L2.03328` stamps a client unit when the owner gate (R2-ENGINE-648) passes and both screen offsets +0x54 and +0x58 have low five bits 0x10 and its cell differs from +0xc8 and +0xcc; a stamp before the 32nd refresh tick is not excluded for a fresh hero. — R2-ENGINE-648, R2-ENGINE-2832

Before its first stamp a loaded unit's +0xc8 and +0xcc hold what the heap left (Medium), so its first centred update after a projected frame stamps if the owner gate passes and +0x10a is not 0, as a rule before the 32nd tick; the refresh counter is not reset by a LOAD (EN, Medium). — R2-ENGINE-5731

Map objects are drawn from the view plus a margin with no map test: at most cells x 4..W-5 and y 4..H-1 while the scroll set the origin; a LOAD stores the saved origin without that limit (EN; reach after it Medium) (High / Medium). — R2-ENGINE-5732

## Placement defence and absorption (additions)

A placed creature's defence `+0xbe` and absorption `+0xc0` at placement come from its Units row; the EN builder reads no map record word for either field (the record replaces only the health pair `0x24`/`0x26`, R2-ENGINE-2153; words `0x0a` and `0x20` have no reader found, R2-ENGINE-2501, R2-ENGINE-1801; Medium). The EN stat reader stores each through the word cursor reader, which skips the store only when the row dword is -1 and otherwise keeps its low word, so a row value of 0 is stored. The Units-arm difficulty branch (Session `+0xd8` not 1 or 2, Session `+0x74` 0) then adds 50 to the defence word in 16 bits with no clamp and writes no absorption. High for the EN listings, Medium for later writers before play (later writers of `+0xbe` and `+0xc0` are the protection fold, R2-ENGINE-2234, equip, R2-ENGINE-2719 and R2-ENGINE-405, the Human recompute, R2-ENGINE-321, and action 34, R2-ENGINE-1450 and R2-ENGINE-2212); a row value of -1 leaves the constructor's 0 (R2-ENGINE-5792, amending R2-ENGINE-2917).

## Ranged delay against an ownerless building (additions)

The EN strike check leaves the ranged distance term at 0 when the target's owner `+0x14` is 0, so a ranged attack on an ownerless building winds up for the charge byte alone. Neither listed body (the strike check and its distance helper) tests a structure kind (the callees `L2.04640`, `L2.05662`, `L2.05663`, `L2.05664`, `L2.13812` and the virtual `+0x1c` are not read): in the listed bodies an owned building gets the distance term like a unit, from its position getters and its virtual `+0x1c` size byte, and any target gets 0 at a distance of 1 or less. High for the EN bodies; Medium that an ownerless building holds 0 at `+0x14` and for an owned building's distance (R2-ENGINE-2919).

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

In EN a Units row of attack kind 1 or 2 draws its spread with U[0, spread] and adds it to the base; for kind 2 with magic kind 0 the default arm's string and text-line callees return no value the arm reads, so the part is added after them; the text line acts only when application `+0x5d8` is 3 (library callees Medium) (R2-ENGINE-3107; narrows R2-ENGINE-3037 and R2-ENGINE-858). In EN play, with the attackers' attack bytes and the hero's water word poked, kind-1 blows were cut by the target's water word `+0xc6`, round-half-up(b(100 - w)/100) in 11 of 11 cells with spread 0 (four of them base 1; Medium as a formula, amended below by R2-ENGINE-3474), and kind-2 blows of base 4 were not cut at water 0 to 50 (146 blows) (R2-ENGINE-3274, amending R2-ENGINE-3107).

Calls of the EN hit resolver `L2.04116` in an oracle process whose entry point never runs give the recorded kind-1 amounts in 147 of 147 blows and the kind-2 base-4 amounts in 146 of 146 (text callees substituted) (R2-ENGINE-3473). Over 5184 cells (base 0..255, water -50..200) the kind-1 cut is max(0, chop(x(100 - w)/100 + 0.75)) with x = base + draw; round-half-up fails in the 1089 cells with a nonnegative product whose fraction lies in [0.25, 0.5), so in the oracle base 10 at water 17 gives 9 (no run blow in such a cell) (R2-ENGINE-3474, amending R2-ENGINE-3274). A magic kind byte 1..5 cuts the kind-2 part by target word `+0xc4`, `+0xc6`, `+0xc8`, `+0xca` or `+0xcc` with the same formula; kind byte 0 adds it uncut (a Units row is read to leave 0, Medium, R2-ENGINE-2920) (R2-ENGINE-3475). The first pair is cut by the target byte [`+0xce` + block byte `+0x10`] (R2-ENGINE-478; `+0x10` = 0 in the grid), not by the water word (R2-ENGINE-3476). These are values in the oracle's state; off the recorded cells they are Medium for play.

## Plane copy and the Multiplayer Church callees (additions)

The map build calls a forward memmove of 0x10000 bytes from plane one to plane two, so the cell-event refusal bit 0 starts equal in both planes at the call; the code after the call in the build and the jump-table tails of the copy routine are unread (Medium) (R2-ENGINE-3243, R2-ENGINE-1340).

Of the routines a Multiplayer Church use calls under transport kind 4, the send `L2.12186` returns at once, `L2.12184` moves queued joins in and `L2.12185` hands each queued value found in the list `+0x18b8` to the connection layer's slot `+4` (target unread) and then calls `L2.15196`(1) on it (role by the argument, Medium; a delete is likely); the client's view is not observed (R2-ENGINE-3242, R2-ENGINE-2632).

## Inn records, formation byte, mana bound, attack cuts and book IDs in runs (additions)

In runs of the EN original on original-written saves (a poke is a memory write standing in for a game event and is named where it bears on the answer): the Kaarg inn list held one companion word (22) and six words outside 21..30, which each took the arm at `L2.15403`; in the second visit the Human constructor ran six times (the first visit's builds were not counted) and none of the six was serialized, and no word 23 was held (R2-ENGINE-3370, amending R2-ENGINE-3281 and R2-ENGINE-1229). The Player block's `+0x1f` read 2, 2, 1, 2 in town, after mission entry, after the lane set Formation Mode On and after the abort load (the option names are the lane's reading of the dialog, Medium), `+0x20` read 25 and the other 34 bytes 0 (R2-ENGINE-3371, amending R2-ENGINE-3092). Mana raised above the maximum by a poked cost of -1 is lowered by the recompute's store `L2.10754` at its next run (the `new` column of the `rc9a` rows is byte-reversed), and 17 casts in one launch with the unit's `+0x68` nonzero were not charged (R2-ENGINE-3372, amending R2-ENGINE-3278 and R2-ENGINE-2914). With hostile attack bytes and the hero's water word poked, the water word cut attack kind 1 after the spread was drawn (the draw's distribution is Unknown) and kind 2 of element byte 2; kind 2 of element byte 0 and kind 0 were not cut (R2-ENGINE-3373, amending R2-ENGINE-3274). An element whose ID byte was written to 40 was cast and a fault at `L2.15402` followed; the saved file written after the write, loaded, gave an element with ID 40 that was cast and a fault at `L2.13578` followed (faults read from launch logs, not committed: Medium); an element whose ID byte was written to 3 was cast and charged its own cost word, and the spell it shows is not identified; no run reaches an element of ID 40 or 3 by play (R2-ENGINE-3374, amending R2-ENGINE-3245, R2-ENGINE-3280 and R2-ENGINE-3086).

A hired knight's first and second equips (a shield, a Long Bow) each read parameter 14 = 2 of the weapon in hand and the other item left the hands; after the third equip the hands and the bag are in the lane's notes only (Medium; R2-ENGINE-3375, amending R2-ENGINE-3200 and R2-ENGINE-2973). A potion Effect poked to tag 2 with value -5 lowered Body and its modifier byte by 5 for less than 82 s, and a potion whose list count was poked to 0 changed neither (R2-ENGINE-3376, amending R2-ENGINE-3046). With Agility poked to 1, a step with vector (-1, 0) ran its counter `+0xac` from 1 to 255 and cleared, while a walk record read at a zero-vector step re-planned every 33 actor steps until the next order; no committed row shows the hero's cell (R2-ENGINE-3377, amending R2-ENGINE-3275 and R2-ENGINE-3106). After LOAD a walk record read at a zero-vector step equalled the at-save read in nine fields and four `+0x1c8` list entries; the `+0x1e4` list is rebuilt at each re-plan (R2-ENGINE-3378, amending R2-ENGINE-3279). Both addresses where a cast of a written ID 40 faulted lie on the path of ordinary cost-10 casts, 0.25 s apart, nine of ten logged casts before any poke (R2-ENGINE-3379, amending R2-ENGINE-3374 and R2-ENGINE-2807).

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

Divergence reads, fresh pass 3 (EN unless named). An Outpost respawn runs its +0xb8 action once, after the member
loop; the executor dispatches the action's operation over 39 cells (R2-ENGINE-4084).

## Pick-up centre cell in EN (additions)

The EN pick-up ring search tests the centre cell with the record test alone and each ring cell with the footprint test
of R2-ENGINE-3011 as well (R2-ENGINE-4065, amending R2-ENGINE-3011 and R2-ENGINE-2508).

## Editor readings of script operations and map contents

Checks 3, 6, 7, 15 and 16 measure the Chebyshev distance max(|dx|, |dy|) of two byte cells in EN and RU (255 for dead:
state +0x54 = 16); RU checks 6, 7, 15 and 16 rest on masked pairs (Medium). Check 27 needs both fraction bytes at 0x80,
read as a unit on the centre of the cell, and compares x and y on the low byte (Medium) (R2-ENGINE-4150, which amends
R2-ENGINE-2562, R2-ENGINE-2175 and R2-ENGINE-2194). When a unit's byte +8 is 5 from the attack planner `L2.03461`
(called by the order-3 stubs and other callers), its +0xc is the attack target and check 9 returns dword +8 of that
target, a unit's map id (High in EN, Medium in RU; Medium for other writers of 5) (R2-ENGINE-4151, which amends
R2-ENGINE-1315 and R2-ENGINE-1923). Check 14 is 1 when a ground sack lies on the cell (Medium) (R2-ENGINE-4152). Order
0x11 approaches its target above the range byte, steps to the away cell below distance 2 and runs the idle planner
between; order 0xc runs the idle planner (R2-ENGINE-4153, which amends R2-ENGINE-1923); the RU callees, the second
argument as U, the idle planner's effect and the programme 4 and 5 effects are Medium. Action 38 walks the global actor
collection's list: in an EN map load the units of each Player list whose byte +0x4c lacks bit 8; RU load and other
appenders unread (Medium) (R2-ENGINE-4154, which amends R2-ENGINE-1747). Building word +0x42 (also written by the
Outpost respawn), action 1's counters (no reader found in the forms searched, Medium), action 7's formation mode (EN
values) and action 31's Outpost countdown are named in R2-ENGINE-4155; the unit record's name, speaker, gold and drop
fields have no reader found (Medium), map talk by instant 2 and the EN one-map party are composed in R2-ENGINE-4156.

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

Structure use: order 0xf walks to range 1, 2 or 3 of the footprint's least corner plus (0, 0), (1, 1) or (2, 2) by
byte +0x60. State 15 then uses the first building in list order whose least corner is within a larger axis difference
of 2 of (x - 1, y - 1) for Switch, Switch 2, Altar 1 and Altar 2, and of the unit's own cell for the Magic Wells; a unit
that stops in the column east or the row south of the 3 by 3 Magic Well 3 finds no well (R2-ENGINE-4316, amending
R2-ENGINE-518 and R2-ENGINE-1695; Medium for the cell where the approach stops, the list order and the least corner). A
non-mage at a charged Magic Well 3 spends a use and gets min(mana + 100, maximum) mana, nothing at a maximum of 0
(R2-ENGINE-4320; Medium).

## Readers of header dwords 0x88, 0x8c and 0x90 (additions)

Dword 0x88 reaches play through Session `+0x1cc`: of the 0x1cc-displacement operands swept in EN and RU `allods2.exe`
and RU `a2server.exe`, the join gate, the announcement and a server sender read the Session's; the Session constructor
stores -1 before the map build stores the dword. No Inn routine read here has such an operand (Medium: no pointer-form
or callee census); no reader found changes the Inn quests or rewards (R2-ENGINE-4469). In EN `allods2.exe` the map
constructors store 1, 0 and 60000000 at map `+0xdc`, `+0xe0` and `+0xe4` (dwords 0x88, 0x8c, 0x90; the names of the
last two Medium), the clone copies the three and the world build reads `+0xdc` only; the Inn routines' operands at
those displacements are fields of the Inn object. RU `allods2.exe` and the RU server were not swept for these
displacements, and readers through a computed pointer are not covered (R2-ENGINE-4470).

## Diplomacy rows, message 0x45 gates, action 27 callees and trace flags (additions)

The EN client sets bit 0 of a Player's `+0x34` from bit 0 of byte `+0xd` of each 0x96 record about that Player and
clears it otherwise (RU client arm unread). Every 0x96 sender read (the EN join, the EN per-Player sender and the RU
`a2server.exe` sender) writes that bit as the server Player's `+0x2c` != 0, so for the senders read the diplomacy page
lists the Players the server holds with `+0x2c` = 0 (census Medium, R2-ENGINE-4485, amending R2-ENGINE-4440 and
R2-ENGINE-3117). By composition, if the server `+0x2c` of the local Player is 0 when the 0x96 about it is sent, its
own row is listed, as for entry 1 of a single-player map; the join/builder order and a network Player's `+0x2c` are
unread (Medium / Unknown, R2-ENGINE-4486). The row append `L2.18653` has no test that drops a row (R2-ENGINE-4487).

The RU dedicated-server arm of message 0x45 acts only while the session object `[L2.09920]` is set and `[L2.01089]`
is 0 or 3 (cooperative and arena by R2-ENGINE-4270, Medium); for the values 1 and 2 of the gametype dword it stores
nothing (names Medium, R2-ENGINE-4270). Otherwise it stores as the EN arm does (R2-ENGINE-4488, amending
R2-ENGINE-4441). In EN, in the windows read the dispatcher tests only byte `+4` below 1 and the type bound before the
arm (no EN game-type dword is identified; callees unread), and the 0x43c case calls the row builder only when the
application value `+0x404` equals 1 (three other builder callers unread, R2-ENGINE-4489).

The 14 callees of action 27's move path that were unread, and the routines read with them, hold no operand of
displacement 0x54, 0x4c, 0x14 or 0x2c in the 18 windows read (R2-ENGINE-4490, amending R2-ENGINE-4297). A fallen, an
off-map or a computer-owned unit is refused by none of the 18 windows read; whether an unread callee, a vtable slot
target or the `[arg+0x5c]` preparation refuses it is Unknown (R2-ENGINE-4491).

The turn-tracing dword `+0` of the block at `[[L2.00805]+0x170]` (EN; names Medium, Alt+D by R2-ENGINE-304) is tested
by the turn routine, which then sends one formatted line per call of the turn routine, and by the Bad-instant arm,
which then sends its line (R2-ENGINE-4492, amending R2-ENGINE-058, R2-ENGINE-2090 and R2-SESSION-561); the
script-tracing dword `+4` (Alt+T) gates the trigger and action lines. The trigger line's two numbers after the index
are the `+0xc` counts of the condition and action lists, which rise by 1 per appended record (Medium for constructor
value and removals, R2-ENGINE-4493, amending R2-ENGINE-4293). Its format is a C string in the `.data` section of
`allods2.exe` (EN `L2.14594`, RU `L2.18794`, equal in both roots), not a resource row (R2-ENGINE-4494).

## Stone Curse from a staff: application and awards (additions)

A Stone Curse cast is applied by the PointEffect step (EN `L2.03442`, RU `L2.08110`): it calls the Effect's slot
`+0x3c`, which is the attach by the Effect table (EN `L2.00481`, RU `L2.00480`; R2-ENGINE-4500, amending
R2-ENGINE-4135). For spell id 18 the attach's slot `+0x40` passes the ids 6, 0xf and 0xe and calls the tag dispatch.
In the bodies read and walked by direct calls from the cast routine, the arm, the suffix and the application, a cast
from a staff calls no award routine: the only award call on the path is the cast award (Human slot `+0x70`) in the
apply head, which runs only when caster `+0x68` is 0, and a staff cast sets `+0x68` by the actor arm (R2-ENGINE-1138,
Medium for EN; R2-ENGINE-4500, amending R2-ENGINE-2257; Medium, indirect calls not followed there;
executed with them in both programs the chain reaches no award, R2-ENGINE-7953). A book cast (`+0x68` = 0)
calls that award when the first gate holds, for a caster with `+0x4c` bit 2 (R2-ENGINE-2256, read in RU; the EN slot
body was not read in R2-ENGINE-4500): trunc(40 x 0.5 + 0.5) = 20 offered to the Sphere 4 skill before the Mind scale,
the off-main cut and the cap.

A staff cast and a book cast leave the same kill mark: the step stores victim `+0x40` = caster and byte `+0x48` = 18
when the caster test passes, so a later kill read from that mark offers a mage trunc(V x 0.5) to row 18's Sphere skill
(Medium: later hits rewrite the mark; R2-ENGINE-4501). The award routines have no call or jump reference, only their
table dwords, and the `+0x68` calls of the record send (EN `L2.13446`, RU `L2.09436`) use the table of the object at `+0x5b4`
(RU `+0x5c4`), the table of an object whose class is not read (Medium: the call form and R2-ENGINE-2461's constant
compares read an interface; R2-ENGINE-4502, amending R2-ENGINE-1158 and R2-ENGINE-2461).

- Second game (EN): the death of a unit comes only at health -10 or less, where the award passes over owner and ally; so the kill of a companion or an ally pays the one noted last on him, that of a summoned creature nobody (R2-ENGINE-1158, High for this point).

## Outpost map action events and index tests (additions)

An Outpost runs its configured map action at two sites only by the direct-call and dword scans (Medium: a computed call is not excluded): at the end of the type-10 group function that builds it,
and after the member loop of each respawn. Each site calls the executor with `+0xb8` only when `+0xb8` >= 0
(`cmp`, `jl`). With e2 flag 1 set (mask dword 1 at EN `L2.02492`), `+0xb8` is the count of the first e3 list entries whose object has
dword `+0x40` below 0x10002 (unsigned i < e3, signed `+0x40` < 0x10002); it is not negative when the loop ends, so the
action runs, and an e3 above the list length is Unknown (no null test on the next pointer); without flag 1 it is -1 and
the action does not run. The EN executor head (first 256 instructions) and the fetch test nothing more: index i selects compiled record i with no bound test
(R2-ENGINE-4503, amending R2-ENGINE-510, R2-ENGINE-1670 and R2-ASSET-120). The executor's other two direct callers pass
dword `+0x6c` of another object and a trigger value, not an Outpost's `+0xb8`.

The action therefore runs once per Outpost at the map build and once per respawn call, however many members the respawn
places. A respawn that places no member leaves `+0xc0` and the countdown unchanged, so the next container pass can run
the respawn and the action again until a member is placed (Medium). A loaded Outpost has `+0xb8` = -1 and no
transferred field, so neither site runs the action after a load (Medium; R2-ENGINE-4504).

## Inn intercept and raid quests: order at take, no time limit, failure and notices (additions)

Taking a kind-11 (intercept) or kind-12 (raid) quest gives the target's group, in EN and RU, programme 2 with point +0xa = cell +0x10 of the request's receiver (the receiver is the Inn: Medium) and group record +0x48 = 1, through the group method of script action 6 p0 2 (R2-ENGINE-4520); what programme 2 does on the way is unread (R2-ENGINE-882: sight, planner on a target, else a walk to the point; its callees are unread). The request tail's kind table has nine words (kinds 4 to 12): the three-word
reading of R2-ENGINE-2341 and the statement of R2-ENGINE-3785 that the classes of blocks 4 and 5 have no taken arm are
amended. The quest bodies read give no order before a take (the only direct callers of `L2.08414` are the two take arms and script action 6; other order setters are not censused); whether a map's own AI or scripts move the target is not read.

| Situation | What the EN program does | Claim |
|---|---|---|
| Target not killed for a long time | No clock or step limit in the bodies read (the handlers, the Inn step, the Inn checks); in the bodies read an open entry ends by a kill, by arrival, by another's kill or by the Inn page's request 0xaaaaaaaa; the two take arms of the quest bodies read call `L2.08414`; script action 6 can too | R2-ENGINE-4521 (EN parity of R2-ENGINE-3786) |
| Target or group killed, credit to the quest's player | finish (queued; state 1 is set by slot +0x1c `L2.19038`, unread), notice code 0x20 | R2-ENGINE-4521, R2-ENGINE-4523 |
| Killed with another credit | per-player bit 0x80, entry removed with no state change, notice code 0x80 | R2-ENGINE-4521, R2-ENGINE-4523 |
| Target within radius +0x3c of the Inn (RU map build stores 4, R2-ENGINE-2365; the EN store is unread) (events 6 and 11 of R2-ENGINE-3852) | state 2, per-player bit 0x40, notice code 0x40; unit and group untouched; no payment | R2-ENGINE-4522 |
| Inn page closed with page +0x13c nonzero | request 0xaaaaaaaa: event 0x11 for the player and the Inn, then event 2 on the entry found: state 2, per-player bit 0x40 as above; the button that toggles +0x13c is unread | R2-ENGINE-4522 |
| Failed entry | kept with state 2 until its player enters the giving Inn, which deletes that player's state-2 entries of that Inn before it builds offers; whether it blocks a new offer of the same unit is read through event 0xc and `L2.02773` only in RU (R2-ENGINE-3850) and is Unknown in EN (R2-ENGINE-4522) | R2-ENGINE-4522 |
| What the client shows | notice rows 0x58 (code 0x10), 0x59 and 0x5a (0x20), 0x5b (0x40), 0x5c (0x80) for 5000 ms; panel rows of states 0, 1, 2 in grey, white and red colour tables with frames 0, 1, 2 | R2-ENGINE-4523 |

## Inn escort quest (kind 4): take, arrival handover, commands, owner 0 and death (additions)

Taking an escort offer hands the escorted unit, in EN and RU, to the owner of the unit that made the request (the hero's player: Medium) through the owner-change routine: the unit leaves its Group and its old owner's unit list, gets the new owner, joins a new Group in that owner's list, and the Group gets order 0xc in each member and programme 3 (R2-ENGINE-4530, amending R2-ENGINE-2341 and R2-ENGINE-4520). No quest routine read orders the unit after the hero; it may move by its new owner's commands, by programme 3 or by a routine not read (Medium).

At each Inn step with the unit within four cells of the Inn that holds the entry (the target Inn: Medium), the arrival check looks up, at the Inn's own location, the building with nonzero byte +0x40 at the smallest distance, the last of equals, and hands the unit to that building's owner; if the Inn is a member of the list `[[Session +0x7c]]` (Medium), the Inn itself is at distance 0 and nothing is nearer, so only a later building at the Inn's cell can take its place. Byte +0x40 is the Building constructor's first argument, the type-4 kind for an Inn. The handover runs again at every step inside the radius, whatever the quest's state (R2-ENGINE-4531, amending R2-ENGINE-3850 and R2-ENGINE-2368).

Unit commands find a unit only in the unit list of the player named by message word `+5`, the list the handover moves it into: after arrival, when the returned building's owner is not the taker's player, only the new owner's commands reach the unit (R2-ENGINE-4532, Medium; amending R2-ENGINE-1198).

When the returned building's owner pointer is 0, the routine stores 0 as the unit's owner and reads through it four instructions after the store (`L2.19083`, read at `L2.19084`), with no test before; what follows is Unknown (R2-ENGINE-4533). No installed map holds an Inn with owner word 0 or above the map's player count; whether every lower number has a Player was not read (R2-ASSET-237, R2-ENGINE-5864).

In RU the kill tail queues event 4 for a victim with `+0x148 = 0`, which fails a state-0 escort (state 2) when the death reaches that tail (Medium); the EN kill routine is not read; the EN slot `L2.19085` is equal. The arrival check reads no unit field other than `+0x10` and `+0x14`; the unit lookup tests no state, but the kill walker (R2-ENGINE-831, R2-ENGINE-1696) unlinks a unit of state 0x10 from the owner's unit list and the session unit list and moves it to the corpse list, so after the walker has run the lookup no longer finds it; the arrival check reaches the dead unit only through the cached pointer set earlier. Whether a unit that dies inside the radius gets the handover and event 6 depends on that cache and on the order of the kill walker and the Inn step (Unknown) and the corpse object's lifetime (Medium) (R2-ENGINE-4534).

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

A type-6 record's definition id at 0x14 is looked up in Units from count - 1 down to 1; rows whose row test is 0 are
skipped and the first match is returned, so of two rows with one serverID the last would win (R2-ENGINE-5107, High; amends R2-ENGINE-1512).

The character writer's 15000 ms gate compares with a last-write time that is 0 before the first write, and the award that calls it runs in the process that ticks the server object (R2-ENGINE-5220, High / Medium; amends R2-ENGINE-2170). The gate runs only when Session +0x74 is not 0, so not in the campaign. The campaign map build, not LOAD, gives each group its first order (R2-ENGINE-5221, High / Medium).

## Escort end, building swing, tick order and map rows (second game)

- The RU unit builder adds type-6 rows to the registry in file order and has the five skips of the EN builder (R2-ENGINE-5465, High; amends R2-ENGINE-1325 and R2-ENGINE-2283).
- The type-10 pass runs only inside the map build, for non-empty groups of owners with +0x2c set, when map dword 0x84 exceeds 1; a root map takes that route at a host start and no LOAD was found to reach it (R2-ENGINE-5466, High / Medium; amends R2-ENGINE-509 and R2-ENGINE-1816).

## Bridge extents of the editor and the power of script action 24 (additions)

The EN editor's bridge tool makes a 2 by 3 bridge on a click without a pointer move and never less than 2 by 2 on a drag; its creation routine and the client's piece
choice have no lower bound. The smallest installed bridge is 2 by 2 in both roots (R2-ENGINE-5502, High / Medium; amends R2-ASSET-263).

Script action 24, the cast at a unit, passes its power to the caster's sphere skill unchanged; 0 stays 0 (R2-ENGINE-5504, High).

- Second game: a client that is removed by record 0x97 or loses its link closes its windows, ends the mission and opens the session window of its transport; no page tells why (Medium). The RU server has the arm of the Multiplayer Church (R2-ENGINE-5613, High / Medium, amending R2-ENGINE-5436 and R2-ENGINE-1913).
- Second game: no relative branch, stored address or RVA reaches the sweep of flagged character files in RU or EN; that it never runs is Medium (R2-ENGINE-5614, High / Medium, amending R2-ENGINE-4586).
- Second game: in EN and RU the number of a `[maps]` entry limits a map's time in the server-only mode to number x 57600 session ticks; its parser has no key for a game type or another time limit (R2-ENGINE-5616, High / Medium).
- Second game: the RU client shows notice codes 0xc and 0xd as a countdown for 5000 ms, keeps the arena score through 0x5a, 0x5b and 0x5c and leaves the map on 0xc3; the EN client has no arm for them (R2-ENGINE-5617, High / Medium, amending R2-ENGINE-4582 and R2-ENGINE-4583).
- Second game: a walking client unit moves on every update and lands on the next cell's centre on the last; its projected offsets are those of the last projection, so the centre test passes one update after a frame that showed it there (Medium for the frame order) (R2-ENGINE-5619, High / Medium, amending R2-ENGINE-4398).
- Second game: in the arena of the RU server a kill of a person by a living person gives the killer 1, allies included; a death by a monster, or by a killer who has fallen, takes 1 from the dead. The key `fraglimit` of `[settings]` sets the limit; the shipped files have none (R2-ENGINE-5760, High / Medium, amending R2-ENGINE-5617).
- Second game: the arena's result window is centred, with a title by the reason (1 score, 2 time), the players by falling score, the own row in another colour. The -50 of the round's end does not reach a hero whose fall is over (state 0x10): he left the owner's unit list; his score is cleared and he asks for the return as usual (R2-ENGINE-5761, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4583, partially retracted: when a living hero dies).
- Second game: unit word +0x94 is the current health and +0x96 its maximum: the damage object subtracts the blow from it (R2-ENGINE-5762, High, amending R2-ENGINE-4583).
- Second game: the countdown line plays `Sfx15` "message" and has the common colour of message lines, white by default (R2-ENGINE-5763, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: the RU server loads the next `[Maps]` entry by itself after the last human Player is gone, in a new session; the clients have to join again. The server-only mode of the EN `allods2.exe` goes to its main state (both Medium) (R2-ENGINE-5766, High / Medium, amending R2-ENGINE-5616, R2-ENGINE-4581).
- Second game: `allods2.exe` sends no countdown, in its server-only mode neither (R2-ENGINE-5767, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: no durability was found in items (Medium: byte +0x47 has no known use, copied pointers and worn armour were not followed): no field read is lowered in a fight or by a death (R2-ENGINE-5770, High / Medium, amending R2-ENGINE-5075, R2-ENGINE-2340, R2-ENGINE-1867).
- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).
- Second game: a new unit's defence and absorption are 0 before the template; a Units value of -1 leaves the 0 (R2-ENGINE-5792, High, amending R2-ENGINE-2917).
- Second game: a mage following (order 0x11) at 2 cells up to its distance, and a player's idle mage, with or without a staff, reach the same idle heal choice when no enemy is a candidate: himself first, then the ally with the least share of health below 1.0 (R2-ENGINE-5796, High / Medium, amending R2-ENGINE-3768).
- Second game: a script reference 10002 or 10003 is resolved once, at the map build. When the companion is absent, a check that names him is not made and its triggers read register 0, and an action is dropped and its trigger runs action 0 (Medium) (R2-ENGINE-5801, High / Medium, amending R2-ENGINE-107).
- Second game: the installed maps place four units at health 0, all of kind 1: unit 7 on map 101, units 46 and 47 on map 30 and unit 44 on map 50; checks 5 and 6 name unit 7 only (Medium: the two persons' kind) (R2-ENGINE-5806, High / Medium, amending R2-ENGINE-5703).
- Second game: the action-25 cells of maps 93 to 96 lie under Teleport Pads whose blocking mask is 0, so the event writer accepts them (Medium: by reading) (R2-ENGINE-5807, High / Medium, amending R2-ENGINE-4852).
- Second game: no named word of the map records of type 9, 10, 11 and 12 names a player (R2-ENGINE-5810, Medium, amending R2-ENGINE-3530).

- Second game: a road sign's panel shows the same name for kinds 70 to 75, health 1000 of 1000 and `infowindow/pointer.bmp` (R2-ENGINE-5827, High / Medium, amending R2-ENGINE-853, R2-ENGINE-5135).
- Second game: the map's quest panel draws `subobj.256`: an empty box, a check, a cross for states 0, 1, 2, depiction Medium (R2-ENGINE-5839, High / Medium, amending R2-ENGINE-4523).

- Second game: a Building's word +0x0c is leftover memory: its read constructors and the map loader do not store it, SAVE writes it and LOAD reads it back; bytes 6 and 7 of the 12-byte position are leftover too and bytes 8 to 11 are the address of the map object of the process that wrote the file; no reader reached from a Building was found (Medium) (R2-ENGINE-5852, High / Medium, amending R2-ENGINE-4087, R2-ENGINE-674).
- Second game: a new campaign's hero before his first town save: position bytes 6 and 7 and unit byte +0x6c hold leftover memory, position dword 8 is 0, command +0x18 is 0, command +0xb4 to +0xb7 is a pointer to a list and the block ends there, word +0xa0 equals +0x9c (R2-ENGINE-5853, High / Medium, amending R2-ENGINE-2435).
- Second game: Change Map in the menu of a multiplayer game shows a host the map choice with the first row selected and a joined client the window "Create or Join Game" (its list, where the connection kind has one, with the first row selected); Exit to Main Menu shows both the main menu (EN) (R2-ENGINE-5857, High / Medium, amending R2-ENGINE-5289).
- Second game: a row of the map choice shows the map name, width and height less 16 and one of four level words (Easy, Medium, Hard, Horror!), in the dark table when the level is outside the character's bounds; the string also holds the player number, which is not drawn (R2-ENGINE-5859, High / Medium, amending R2-ENGINE-2143, R2-ENGINE-2635).
- Second game: the map choice list marks the chosen map with `graphics\interface\server.bmp`, 20 x 18, at the start of the row; it is the same for host and joiner, and only a host's click moves it (R2-ENGINE-5862, High / Medium, amending R2-ENGINE-5289).
- Second game: no installed map holds an Inn whose owner word is 0 (EN 50, RU 132 Inns, owners 2 to 15); the loader would build one, if no Player has the number 0 (not read), with a null owner and a warning text (R2-ENGINE-5864, High, amending R2-ENGINE-4533).
- Second game: LOAD resolves script references by the same compiler as the build; a unit number below 10001 finds a body in the corpse list and, by the owner's list, a unit off the map (Medium), a companion name finds no body, and for a unit that is gone the check or action is dropped (R2-ENGINE-5903, High / Medium, amending R2-ENGINE-5801).
- Second game: the map editor's Randomize tiles table has 130 rows, each a base tile and the other tiles of its row; the first row that holds the tile is taken, and a seventh word comes once in 32768 draws (R2-ASSET-490, High / Medium, amending R2-ASSET-470).
- Second game (EN): list of games: the window stays alive during the search; each game once by its identifier; a name equal to "-computer-" first, then byte order. A hosted game carries the hero's name, so the own game is normally not first (Medium) (R2-ENGINE-5990, High / Medium, amending R2-ENGINE-5857).
- Second game (EN): `srv_send.txt` is not read: its reader has no direct call or stored address (a computed call: Medium). The server-only game reports to the `reporttowww` addresses at map start and end, join, loss, removal, every 300 s, and waits (R2-ENGINE-5998, High / Medium, amending R2-ENGINE-2142).

- Second game: the hint of a map row shows the 512-byte description of the map file over the name column, "Map size" over the size and the level's explanation over the level, after 500 ms and for up to 25.5 s (R2-ENGINE-6111, High, amending R2-ENGINE-2143).
- Second game: a save does not hold the compiled script (Medium: direct references); LOAD builds it from the map file, and the saved registers and latches return by number (the registers a 65538 check seeds are stored again from the file, R2-ENGINE-760), so with a changed map a latch may block another trigger (R2-ENGINE-6126, High / Medium).
- Second game: the six-byte entries of a type-9 element bound to a sack's item are extra effects of the item: u16 tag (41 is stored as 49) and u32 value; before them the element's mode gives an effect of tag mode + 43 and its spell word a castspell or, on a book, teachspell effect. The list is not saved or sent (Medium), the effects stay on the item (R2-ENGINE-6127, High / Medium, amending R2-ENGINE-1327).

- Second game: health bars stand over selected units and, dimmed, over every visible unit while Ctrl+H is on; over a structure only when it is selected. Red is below max / 4, yellow below max / 2, the exact share takes the better colour; mana is a second bar 4 rows lower (R2-ENGINE-6020, High / Medium).
- Second game: a sack stands with its middle on the middle of its cell, 4 pixels up, raised by the ground height. Its shadow leans by 2/3 of the map's angle (type-0 float +8: Medium), the same for units and buildings, for the whole mission (Medium) (R2-ENGINE-6023, High / Medium).
- Second game: client cell bit 0x2000 comes in message 0x9b at the join, also after LOAD, as runs over columns 8 to W - 9 and rows 8 to H - 9; the border is not changed (R2-ENGINE-6026, High / Medium).
- Second game: the ten area entries at Session +0xc554 are never filled or tested, and no map record leads to them (Medium); in the test itself both the box edge and the exact radius are outside (R2-ENGINE-6034, High / Medium).
- Second game: the routine listing script actions of operation 0x25 as words has no caller (Medium), so no list gets them; the runner reports a bad instant and goes on (R2-ENGINE-6036, High / Medium).

## Shop, square and inn rooms (additions, set 5)

- ROM2 (EN; RU equal but for offsets) a shortened strip shows its last full view at once, no empty cell after the last item while the list fills it (Medium that no path skips the clamp). Place is per unit; a new shelf category starts at 0. (R2-ENGINE-6080, High / Medium)
- ROM2 (EN = RU) the 1,024-double table is a bell curve, 1/exp(x^2) for x from -1.6 to 1.6, in the generator of the shop stock. The only search in it serves a fill routine without a caller, so no goods are chosen by it (Medium). (R2-ENGINE-6094, High / Medium)
- Second game: a unit whose map gives it a two-handed weapon and a shield, both marked for the hand, holds the later one of the sack's list, when neither equip refuses; the other goes to its bag. The shipped maps mark no item, so there both lie in the bag (R2-ENGINE-6170, High / Medium).
- Second game: the 21 road signs of the shipped maps in each install all have health word 100, none 0. The info panel tests no health, so a sign with 0 would show the same name and picture and 0 / 1000 (Medium) (R2-ENGINE-6171, High / Medium, amending R2-ENGINE-5827).

- Second game: after an arena round (reason 3) the RU client closes its connection as the window opens; after OK the mission ends and the connect window opens, where the player must press OK; no routine read joins the next map by itself (Medium) (R2-ENGINE-6141, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761, R2-ENGINE-5766).
- Second game: a player who leaves by the menu and one who loses his link get the same mark, Player +0xa50; no leave record was found (Medium). The hero is gone 14 to 29 ticks after the server sees the end of the link (Medium); over Winsock the mark is the clock + 300, about 4800 ticks more (EN) (R2-ENGINE-6142, High / Medium, amending R2-ENGINE-5992, R2-ENGINE-3083, R2-ENGINE-5613).
- Second game: the RU client draws score record 0xc2 in a panel at (10,20) that key W toggles in a score game from the server list; in the arena F2 or control 5 of the game menu opens the full list (R2-ENGINE-6259; the older clause on a button of the panel is retracted) (R2-ENGINE-6144, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761).
- Second game: notices 0x100 to 0x107 of the runes are rows 0xc2 to 0xc9 of patch.txt; units of the map players `Red` and `Blue` count kills for the sides; who takes a sack with a rune gets the rest of the sack (RU) (R2-ENGINE-6145, High / Medium, amending R2-ENGINE-5615, R2-ENGINE-5863, R2-ENGINE-5760).
- Second game: unit word +0xa0 is the largest mana +0x9c while the unit has no owner, else +0x9c x Player +0xa5c (95) / 100, rounded down; a new hero's word is full until his first recompute after he has an owner, as at a change of gear in a mission (R2-ENGINE-6146, High / Medium, amending R2-ENGINE-5853).
- Second game: at a mission start the actor list holds the map's units in file order, then the party in the order of its player's unit list: the order of joining, or after a LOAD the order by group and member. After LOAD the order is by player, then by group, then by member; that the party's player is the first is Medium (R2-ENGINE-6234, High / Medium, amending R2-ENGINE-2176).
- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. In EN, the victory and next placement paths leave it set. Roster lookup accepts the bit after redeployment (Medium given successful placement) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- Second game: after a tile, height or object record the map loader reads the next header where the last read stopped; no seek uses the record's size. A short tile or object record fills its missing cells with the next bytes of the file, a long one gives its rest as the next header. A short height record leaves the missing cells to the memory behind its block. Cells past the end of the file keep what the allocation held (R2-ENGINE-6298, High / Medium, amending R2-ENGINE-1338).

- Second game (EN = RU) map objects: only units and buildings have the first step, only units and three effect classes the second. Items, sacks and plain effects have none; all but units answer size 1 and kind 0; four slots only tell the class (R2-ENGINE-6383, High / Medium, amending R2-ENGINE-2919).
- Second game (RU client): a row of the arena's full list is "place. name" at the left and the score at the right edge; the panel has one line, "own place/number of names own name", and the own score apart at its right edge, or before the start patch.txt row 0xb7 or 0xb6 (R2-ENGINE-6439, High, amending R2-ENGINE-6144 [a button of the panel and the unit under the flag partially retracted]).
- Second game: the power word of a script's cast is kept as 16 bits and read signed: 1 to 255 stands, 256 to 32767 counts as 255, 0 and 32768 to 65535 as 0 (action 21 takes a word of 0 as 99). Stone Curse with power 0 lasts 0 and is not laid, so units 21 and 22 of map 96 get none (EN) (R2-ENGINE-6447, High, amending R2-ENGINE-1742 and R2-ENGINE-6295).
- Second game EN: a loaded map file is thrown away whole by each of its four users: mission build, LOAD, cell planes and client view. Nothing of it stays for a second start (Medium: no other holder); each reads the file from disk again (R2-ENGINE-6520, High / Medium).
- Second game (EN = RU) script numbers: of equal ones the last stored wins (units, players, buildings, checks, actions). Missing units, players, groups, buildings are logged. A trigger's unknown check reads register 0, unknown action runs action 0 (R2-ENGINE-6521, High / Medium).
- Second game: a right click on the map deselects all or cancels an armed order; with the button held each motion scrolls by an eighth of its pixels in cells, and motions under 8 pixels are lost and leave it a click (EN) (R2-ENGINE-6468, High / Medium, amending R2-ENGINE-5372).

- Second game: the spell book keeps its picked spell into the next mission and the next game of the same run; the right button clears it and a LOAD sets the saved one. The pack strip's first cell is kept per unit; the documents page opens at its first page (R2-ENGINE-6553, High / Medium).
- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).
- Second game: seven client routines have no caller in EN (Medium; RU bodies equal): a box with a free text, a colour rule that rounds instead of cutting, the removal of an aimed scroll from the pack at the client, and four helpers. None holds a text, picture or sound that a player misses (R2-ENGINE-6560, High / Medium).

- Second game (EN = RU) map file: units, buildings, sacks and script records have no limit but memory. With a count above the file, each missing building repeats the last; triggers are zeros, other records hold leftover memory (Medium) (R2-ASSET-591, High / Medium).

- Second game: a loose file is opened without sharing and closed before its reader returns, except the current tune and a map refused for its mark, version or number of records, which stays open and shut to everybody until the program ends; a loose file held by another program counts as missing; that a refused map breaks the next map choice is Medium (R2-ENGINE-6731, High / Medium).
- Second game: the objectives window makes its rows and marks once, when it opens; a change that comes while it is open, possible in a network game, is not shown until it is opened again (Medium), while the quest list on the map reads the quests at each paint (R2-ENGINE-6735, High / Medium).

## Unread routines of the client, seventh part (first game)

- Map file unit on a border cell: moved into 8..size-9, then tested; only a taken or blocked cell removes it (ROM1, mission and multiplayer). ROM2 EN moves it too, but with Session +0x74 set a row under 12 is refused (R2-ENGINE-2094) (TERR-408, High / Medium).
- Second game: in the 142 installed maps no two units, buildings, checks or actions share a number and no group has two owners, so "the last wins" decides nothing. Unit numbers over 10,000 aside, one is missing: a check in map 42 (R2-ASSET-681, High).
- Second game (EN; RU but one trigger of map 52): checks 15 and 16 stand in 51 campaign trigger conditions. 48 ask for nearness and are false with nobody there; three ask for distance and are then true (maps 21, 63, 85; in play: Medium) (R2-ASSET-682, High / Medium).
- Second game: of two buildings that overlap the second holds only its cells before the first common one; the end of the second frees cells of the first too (in play: Medium) (R2-ENGINE-7141, R2-ENGINE-2287, High / Medium).
- Second game: notice 0x92 with code 1 adds a text line and plays no sound or voice (EN) (R2-ENGINE-2316, High).
- Second game: over a signpost the pointer is the `town` picture with exactly one hero chosen, `select` with nothing, with several units or with another unit (EN) (R2-ENGINE-606, High).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-929, High).

- ROM2 EN item generator comparator orders signed prices at +0x1c ascending and returns zero on a tie. Use in play remains unconfirmed. (R2-ENGINE-6094)

EN placement writes unit +4, +6, +0xa and structure +4, +6, +0xa, +0x102. Sack +0x48 starts at zero. The amount after OK remains Unknown. (R2-ASSET-257)

EN editor command 0x8064 sets L2.07295 around L2.26344, choosing terrain output. Command 0xe104 calls L2.26344 directly. Its identification as ordinary Save As is Medium. (R2-ASSET-232)

EN editor loads the type-0 group mask into map +0x94. The argument-zero pre-save transform clears tile bit 0x4000 and leaves that header field intact. (R2-ASSET-233)

EN type-6 bit index 4 (0x10) also suppresses equal non-default health overrides after construction. The mask 4 feeding actor +0x198 comes from file +0x10. Mask 4 of file +0x0c remains unresolved. (R2-ASSET-314)

Every type-8 item ID matches itemname.bin. There are zero misses among 139 EN and 327 RU occurrences. (R2-ASSET-254, R2-ASSET-419)

## State across actions and saves

- RU (Medium) On map 72 action 26 leaves two cast opportunities per active record in 32 ticks. Lethal Fire Ball and blow remove matching records, leaving zero. Starts require targets. (R2-ENGINE-1563, R2-ENGINE-4043)

## Static cases and limits


- EN isolated charged Magic Well 3 works from the west and misses from the east if the hero stops at the near edge. (Medium, R2-ENGINE-4316).

- EN final type-4 section one ordinary building short appends the previous building twice on a successful map build. Duplicate rendering is unproved. (Medium, R2-ASSET-591).


## ROM2 conditions in play

- EN after refusal at 1024 entries the archive follows the replacement empty source bag. LOAD restores no source items through that pointer. (R2-ENGINE-2344, Medium).
- EN types 1 to 3 can pass the reader, but default 16 by 16 leaves no interior for normal play. The final client screen remains unresolved. (R2-ENGINE-2292, Medium).
- EN mission 63 normally processes local admission before the first script phase. A grouped hero at (38,131) gives distance 4, so the greater-than-30 condition fails. (R2-ASSET-682, Medium).


## Static findings and limits

EN, Medium for standard slider replies and alphabetical combo order. The untouched 80 by 80 map predicts 6400 copies of tile 17, height 64 and object 0. Copying the last tile over the first eight rows and masking leave that tile unchanged. See R2-ASSET-469.

EN, Medium for the whole load. Changing file +0a or +20 alone predicts the same level, size and palette on these two construction paths. The expanded +20 health access does not read file +20. Aliases outside those bodies remain open. See R2-ASSET-313.

EN, Medium outside the traced step. A pad alone with no event and no pending command destination gives no teleport on arrival. The building centre supplies neither event 23 nor the target. An old pending ground move or a separate script can still move a unit. See R2-ASSET-387.

EN, Medium for other screens assuming continued rendering. No immediate in-mission removal on the traced path. The hero can remain through a blocked send or retry until removal with 0x97 after the clock passes the mark. Winsock adds 300 clock steps. DirectPlay TCP/IP stops a client over 65536 queued bytes; equality alone passes. Delay depends on link and scheduling. See R2-ENGINE-5992.


- Second game: of two item slots in one action or check the last is used (EN) (R2-ENGINE-1680, High).
- Second game: a group's order is written into the command block of a dying member too, but his order word is set back to 0 at each step and is saved as 0 (R2-ENGINE-1696, High).
- Second game: a worn armour takes its place from the row's Slot at run time, whatever kind its code holds (R2-ASSET-319, High).
- Second game, Stand Ground: only enemies in reach count and distance within reach plays no part; the lowest score of turn and class weight is taken, and of two equal ones the first in the actor list (R2-ENGINE-7491, R2-ENGINE-2176, High).
- Second game: no poison heals with the installed tables, as protection from water is at most 100 (other writers: Medium); a heal gives a fallen man order 0xc (R2-ENGINE-7519, R2-ENGINE-1696, High / Medium).
- Second game, arena: a living hero who gets the -50 of a round's end dies when his fall is over; with a monster as last attacker his player's score word is then -1 while the list still shows 0 (R2-ENGINE-5760, R2-ENGINE-5761, High; R2-ENGINE-5761 partially retracted: when he dies).
- Second game: of two building slots in one script action or check the last is kept (R2-ENGINE-1680, High).

- Second game (EN = RU): a shop's shelf gets one copy of each admitted book, with quantity 1 (R2-ENGINE-265, R2-ENGINE-5199, High).
- Second game: a map record of type 9 with mode 12 looks for the unit first; when there is none the building is not looked for (R2-ENGINE-1292, High).
- Second game: a unit summoned, raised or first handed to the player opens the fog at the first client step after its record, though it stands (Medium: its unset last cell is not by chance its own) (R2-ENGINE-7543, R2-ENGINE-5731, High / Medium).
- Second game: a unit felled in mid-step keeps both cells of the step closed until its death routine or a raise; death opens both, a raise the second one; at health 0 a walker's body keeps them. A SAVE holds the marks, the occupant and the walk record, and a LOAD closes the same cells again (R2-ENGINE-7570, R2-ENGINE-1213, R2-ENGINE-1215, R2-ENGINE-1222, High / Medium).
- Second game: in the 25 saves that the original wrote in its own play a fallen member has order 0 and may keep a prepared order (1 or 11) (R2-ENGINE-7519, High).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play, taking the robe off in the town shop leaves +0xa0 at the full largest mana; the first recompute in the mission takes it to 95 percent (EN) (R2-ENGINE-6146, Medium).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game: seen in play, a mage ordered to cast at a unit keeps order, target and spell when the target leaves by Teleport out of sight, and walks to its new cell (EN) (R2-ENGINE-1923, Medium).
- Second game: seen in play, a campaign mission whose dword 0x84 is 2 plays on, builds Outposts and writes a character file, but both loads tried of its saves ended the program (EN) (R2-ENGINE-2651, Medium).
- Second game: seen in play, the character file is also written in a campaign mission whose map has dword 0x84 above 1 (EN) (R2-ENGINE-1841, Medium).
- Second game: a campaign save of a map with dword 0x84 above 1 stands in the load list as "Server Multiplayer save file." and both loads tried of such a save ended the program (EN) (R2-SESSION-1223, High / Medium).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).
- Second game: such a save loads when it is written without the server's label (EN, one file, a word written) (R2-SESSION-1223, Medium).

## Additional branch conditions

ROM2 EN local play, type zero at L2.10883 sends a numbered invalid-unit loading warning. Its map line has a 10000 ms head-of-queue duration, subject to eviction and inherited elapsed time. The line is an English warning, in both programs read, that names the unit number as invalid during loading. (R2-ENGINE-2283)
- Second game, seen in play: no unit of mission 51 held order 0x18 (R2-ENGINE-5643, High / Medium).
- Second game, seen in play: one casting tower in reach gave one cast in each of 217 consumer entries (R2-ENGINE-1562, High / Medium).
- Second game, seen in play: the blow that destroys a casting tower takes its element out of the caster list and its casts end (R2-ENGINE-1563, High / Medium).
- Second game: the script of mission 51 orders only three enemy groups; in one run with the camps killed by a code the battalion stayed in its camp to Mission Completed (R2-ENGINE-7674, High / Medium).
- Second game, seen in play: a fighter sent onto an enemy cell walks up and strikes under the move order (one mission); beside a peaceful person he stops (R2-ENGINE-7675, High / Medium).
- Second game, seen in play: a casting tower casts once per 16 ticks at a unit in reach; after it falls to a blow, and after a LOAD without its element, it is silent (R2-ENGINE-7676, High / Medium).
- Second game: no campaign script action of selector 14 or 17 (patrol) names a group with a druid; the six druids of mission 70, the one mission watched, kept their posts (R2-ENGINE-7677, High / Medium).

## ROM2 mission rules

- Full relighting skips the outer ring. Interior shade truncates the mean of two separately clamped light values from the projected slopes north and south. (R2-ENGINE-7856)
- The pointer takes the first inclusive interval between interpolated height edges. A horizontal seam belongs to the earlier row and a vertical grid line starts the right column. (R2-ENGINE-7857)
- At zero table maximum a fixed building starts whole in the main pass unless map word +6 is zero and Indestructible is clear. Only SHALLOW type 120 in both editions and Forbland type 133 in RU meet both tests on installed maps. (R2-ENGINE-7858)
- A fixed building presents the first cell centre for facing. A moving weapon picture counts raw distance in units of 200 and follows the resolved tile rectangle centre. (R2-ENGINE-7864)

## Named script units

With Session +0x74 zero, 11001 through 11008 match the prefixes PC_Danath, PC_Reniesta, PC_Fergard, PC_Naira, PC_Treyrak, PC_Brian, PC_Glaen and PC_Woman. First match wins in the first owner's list, then in the registry. Otherwise resolution fails (R2-ENGINE-5903).

## Ground overlays and selection

A ground unit enters grid +0x9c (selector 4) when state +0x184 is at least 2 or bit 0x80 of +0x1b8 is set in any state. The health bar pass skips this grid even with Ctrl+H. Plain clicks and boxes skip structures. Shift can toggle a visible owned structure with summary mask 4 clear. Indestructible blocks its bar (R2-ENGINE-6020, R2-ENGINE-7879).
