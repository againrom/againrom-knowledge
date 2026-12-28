<a id="rom2-sprite--palette-containers--identity-survey"></a>

# ROM2 sprite and palette containers

The preserved `.16a`, `.256`, `.16` and `.pal` resources have the container
shapes below. This reference establishes frame geometry and residual regions;
the survey rows do not establish general ROM2 RLE, pixel, color or runtime
draw semantics. The named town-1 ShopFrame reader below is a separate,
bounded native contract.
— R2-ASSET-007, R2-ASSET-008, R2-ASSET-009

<a id="16a--256-result"></a><a id="16-result"></a>

## Sprite envelope

| Family | Prefix | Frame | Final trailer |
|---|---|---|---|
| `.16a` / `.256` | Optional 1024-byte palette selected by trailer bit 31 | u32 width, u32 height, u32 dataSize, dataSize bytes | Low 31 bits = count; bit 31 = palette |
| `.16` | No palette | Same three-u32 frame header and counted data | Plain u32 frame count |

Read the trailer, select the origin, then walk the counted records using
`12+dataSize`. Bound every frame against its containing resource. A zero-byte
archive entry is a stub, not a zero-frame instance of this envelope.
The same region order defines a structural emitter, but original ROM2 pixel
encoding and writer acceptance remain unspecified. — R2-ASSET-007, R2-ASSET-009

## Residual regions

Five `.256` entries contain bytes between their indexed frames and final
trailer. They are identical to the corresponding ROM1 RU resources with
appended secondary sections. `.16` font1 and font2 likewise retain 17716 and
32 residual bytes; their corresponding ROM1 RU resources have in-place
overwrite layers. Font3 has 64 frames and ends at its trailer; font1/font2
have 224 indexed frames. — R2-ASSET-007, R2-ASSET-009

The ROM1 residual interpretations are cross-referenced by SPR256-EXC-017,
SPR256-EXC-020, SPR16A-FONT-014 (partially retracted for ROM1 tail reachability)
and SPR16A-FONT-021. Their native ROM2
consumer behavior is not independently specified here.

<a id="pal-result"></a>

## Palette layouts

| Shape | Layout |
|---|---|
| BMP palette | 8-bpp BMP, `bfOffBits=0x436`; 1024-byte color table at byte 0x36 |
| Raw owner tables | 16 consecutive 1024-byte tables, total 16384 bytes |

The preserved resources use 156 BMP-shaped and three raw palettes. The
shape determines where to read/write the table bytes. The ordinary-unit
consumer below adds a bounded native interpretation; other palette
consumers and preparation modes 0, 1, 3 and 4 remain unspecified.
— R2-ASSET-008, R2-ASSET-226

## Ordinary mission unit palettes

The client draw reads the unit type's DWORD +0x98. Zero selects the shared
palette collection by the owner getter's DWORD +0x0c; one selects type
palette 0; other values select type palette `unit DWORD +0x28 - 1`
(High for the read branches; Medium that the record is the unit's type
and that unit +0x14 is the owner object).
The owner getter returns that field directly. The type-loader local
stores the `Palette` integer getter's return in +0x98. Its default is
that of the kind's parent kind, else 0. The bounded producer paths below do not
close event ordering on START MISSION, Restart or LOAD; mission 42's
runtime values follow below. — R2-ENGINE-955,
R2-ENGINE-956

The read map-player path takes the first file DWORD as row +0x0c. Its
server builder stores row +0x0c + 1 at Player byte +0xa44; message 0x96
sends that byte minus one. A missing EN client owner receives the message
colour at +0x0c. For map owner ordinals 1..6 of mission 42 the conditional
client values are 1,1,2,3,4,5 in both maps. The join gives a new player the
number he asks for, else the smallest from 1 to 15 that no player with
+0x2c = 0 holds. A client owner that is present keeps its colour (High for
the stores read, Medium for the composition and that nothing else writes
client +0x0c). — R2-ENGINE-963, R2-ENGINE-5673

The client copier stores server WORD +0x0e as DWORD +0x24 and passes server
BYTE +0x4b to the +0x28 setter. For types below 0x1a that setter removes
bit 0x80; types 0x20..0x3f become client type 1 with separate flags. The
EN map loop's binding of these inputs to successive template parameter slots
16 and 17 is Medium, with a conditional bit-0x80 addition from slot 18.
The retained WORD-reader prefix EN L2.02668 / RU L2.01281 computes index + 1
but ends before its writeback and return; its tail is unread. The parameter
getter and complete constructor/write population remain open. The EN
sender transmits type then variant under mask 0x20. One conditional
existing-unit client arm writes +0x28 directly, bypassing the creation
setter (High for the paired copier/setter stores, observed reader-prefix
instructions and EN transfer stores; Medium for numeric parameter binding,
including the unread WORD-reader tail and getter, and full composition).
— R2-ENGINE-964, R2-ENGINE-965

Mission 42's retained numeric map/template join identifies four type-24
person records owned by 4: records 1,2,86,87 at raw positions
14720/17792, 27776/32128, 30336/32128 and 27520/33920 (Medium for
identity). R2-ENGINE-966's composed clause that the Unit24 registry
Palette value 5 selects a type palette for them is partially retracted.
— R2-ENGINE-966, R2-ENGINE-955, R2-ENGINE-956

In the running EN original, after START MISSION, after Restart and after
LOAD of a save written in mission 42, these four client units hold type
24, variant 16 and an owner whose +0x0c is 3. Type record 24 holds
+0x98 = 0 and no type palette, so the selector takes shared collection
entry 3. The party takes entry 1 and Peasants entry 2. Dragon and
Monster types take type palettes: +0x98 = 5 selects index `+0x28 - 1`,
+0x98 = 1 selects palette 0. Wherever read, all 92 units keep these
values across the four reads; the scan after the dialogue read the fields
of all 92 units but two owners and one type record. High for the read values; Medium that the draw call
itself resolved them, since no breakpoint trapped it. In a frame drawn
through the cnc-ddraw wrapper, a head pixel of mage record 1 has word
0xec28, entry 3 row 3 index 109, which only table 3 produces (Medium for
the index and the hood). Not read: why the registry Palette = 5 does not
reach type record 24 (the directory bound to type 24); shared entries 0, 2
and 4..16; the hood's own sprite index; units created later in the
mission; the draw's own palette argument. The RU original was not run.
— R2-ENGINE-975, R2-ENGINE-977, R2-ENGINE-978

`graphics/units/humans/human.pal` has 16 tables of 256 B,G,R,X entries,
1024 bytes per table, and is byte-equal in EN and RU. The EN shared builder
passes that path and a 16384-byte read to unread resource helpers (Medium
that they read this entry) and prepares source tables 0..15 with
16 rows, mode 2 and channel additions enabled. Both builders append, in
the last iteration, a mode-5 palette from table 0 with (16,5,0).
The insert helper appends at the current count, so source table i is
shared collection index i and the mode-5 palette is index 16; Medium only
for the collection being empty before the loop. In the running EN original,
entries 1 and 3 equal prepared tables 1 and 3 in all 4096 row WORDs with
zero channel additions (High for those two entries). EN type palettes are
loaded from BMP colour-table offset 0x36 into 1024-byte source slots;
their full path composition remains Medium. — R2-ASSET-226, R2-ENGINE-956,
R2-ENGINE-957, R2-ENGINE-976, R2-ENGINE-5310

Mode 5 makes the grey palette of a petrified unit. For row r, level
L = 16 - r, every channel is
`min(255, trunc(trunc((B+G+R)*L*2/3)/16))`; channel additions are not used.
Row 8 is the truncated mean of the three source bytes, rows below 8 are
brighter and saturate, rows above 8 darker (greatest value 127 at row 12,
31 at row 15). The device masks come from the surface pixel format: shift is
the lowest set bit, width the highest minus the shift plus 1. On a mission
the cell of the unit picks the row (High / Medium). — R2-ENGINE-5310, R2-ENGINE-7568 (R2-ENGINE-7568, partially retracted on what sets the row)

Mode 2 writes rows for L=16 down to 1. Each channel is
`clamp(trunc((source + current channel byte)*2*L/16),0,255)`, then packed
using the device's current channel widths and shifts. The normal byte
sprite wrapper addresses row `palette base + 512*shade`. Its literal
commands overwrite destination WORDs with that row's indexed colour;
skips preserve destination pixels. The read normal EN/RU blitters use
no destination-colour blend. With mark 32 the call goes to slot +0x34
when unread L2.02954 on view +0x9cc accepts the owner's +4, and the draw
leaves without a sprite call otherwise; the slot +0x34 blitters were not
read. The channel bytes are written by the time-of-day routine (R2-ENGINE-5310).
The upstream light calculation, special blitters and final screen colour
remain Unknown. — R2-ENGINE-957, R2-ENGINE-958

A hovered unit is drawn by the same normal blitter with shade row 0 of the
palette already chosen: twice the sum of source colour and channel addition,
clamped
(Medium for the colours). Structures have no hover light. — R2-ENGINE-851, R2-ENGINE-5374

### Minimap colours

The minimap paints `interface/crystalr.bmp` (160x158), the terrain, the fog,
the marks and a white view frame. A terrain cell takes the pixel
(t >> 4, t & 15) of `interface/minimapdata.bmp` (52x14) for tile word
t & 0x1fff, times 96 less a quarter of four light bytes, over 32. Explored
cells out of sight are the half sum of background and terrain, unseen cells
the background. A mark is one colour: entry 164 of row 8 of the owner's
palette, a structure in its size in cells, a unit as one cell. The scale is
4, 2, 1 or one half pixel a cell for a larger side up to 48, 80, 144 or
more. A repaint needs a tick difference of 11 or more. — R2-ENGINE-5375

The local player's mark is light blue (row 0) in a new game and green
(row 1) after Restart or LOAD of a mission save, because his client owner is
built again only there (Medium for the order). — R2-ENGINE-5673

The marks of the four protections show frame c mod 6, where c starts at 0xffff and falls by 1 per overlay call (R2-ENGINE-5716, High / Medium).
A following picture whose target is not found keeps its place and frame while counter and lifetime run on (R2-ENGINE-5719, High).
While the key resolves, the projectile updates its aim from the target's footprint centre. On a later miss the EN default moving picture uses the last valid aim (High). Aim on a weapon shot’s first lookup miss and the response of special pictures remain Unknown (R2-ENGINE-5707).

## Town-1 ShopFrame reader

The EN shop loader builds `interface/ShopFrame.256` as a byte sprite with
one palette row, palette mode 1 and zero colour adjustment. Mode 1 reads
B, G and R from each four-byte palette entry and packs a WORD with the
active output channel widths and shifts. Paint slot +0x18 calls normal
reader `L2.00798` (`R2-ENGINE-270`, High).

Each command is one byte. The low six bits are a count. Top bits 00 copy
that many following palette indexes, 01 skip that many rows keeping the
column, and 10 or 11 skip that many pixels. A row ends when the column
reaches the width. The reader stops after the frame height, not at
dataSize (`R2-ENGINE-270`, High).

| Offset | Bytes | Content |
|---|---|---|
| 0 | 1024 | palette, 256 four-byte entries |
| 1024 | 12 | width 316, height 303, dataSize 11015 |
| 1036 | 11015 | 651 literal and 1743 pixel-skip commands; 8621 pixels, 87127 skipped cells |
| 12051 | 1743 | residual, starting with a copy of the trailer |
| 13794 | 4 | trailer `0x80000001` |

EN and RU resources are the same 13798 bytes. The selected reader ends at
12051 and never reads the residual. Only `graphics.res` holds .256 keys:
1929 per locale, eight empty. Of the 1921 non-empty entries, five
single-frame entries carry residual bytes between the frame and the
trailer, and in each the residual length equals the frame's
skip-command count. Their purpose remains Unknown (`R2-ASSET-070`,
High / Unknown).

<a id="not-yet-surveyed"></a>

## Unknowns

Consumers outside the named byte reader, the residual purpose, malformed
resources and device output are outside the established contract. A
residual consumer or the producing tool's contract would settle the tail.
RU reader bodies were not decoded separately (`R2-ENGINE-270`,
`R2-ASSET-070`).
Related ROM1 references: [SPR16A](../spr16a/format.md),
[SPR256](../spr256/format.md), [PAL](../pal/format.md).

## Spell effect sprites

`graphics.res` `projectiles/projectiles.reg` names 31 effect types by `ID`,
`File`, `Phases`, `RotationPhases`, `Width`, `Height`, `Palette`, `Homing`,
`Flip`, `A16` and `SFX`. An `A16` type loads `<File>.16a`; others load
`<File>.256` and `<File>b.256`. A type with RotationPhases 16 and Flip
stores Phases frames for each of nine directions; directions above 8 are
drawn mirrored. A type with RotationPhases 1 stores Phases frames. The
installed `healing` sprite has one frame more than its Phases; `diamonddust`,
`freeze`, `smallxpl`, `smoke0` and `smoke1` have no type. EN and RU sprites
and registry are byte-equal. — R2-ASSET-101, R2-ENGINE-447, R2-ENGINE-449

A spell row selects type 2*row+8 when cast; Prismatic chains use type 30.
An area cell uses 2*row+9: that value is read for row 7 only, and for the
other rows, including the bindings of identifiers 13, 15, 21, 27 and 43 to
their rows, it is the formula (Medium). The client draws the type with the
identifier in its cell and non-unit arms; the type drawn by the flying
object of a unit caster's even identifier is unread. An identifier without
a type draws nothing. Frame choice is per identifier: (update/2) mod Phases
by default, the lightning and chain swing 4..0..4, and the teleport
counter. — R2-ENGINE-445, R2-ENGINE-447

The lightning and chain objects (28, 30) show frames 4, 3, 2, 1, 0, 1, 2,
1, 0, 1, 2, 3, 4 at update counters 1..13 and keep their last frame at any
other counter; a unit caster's object lives 13 updates, so no later update
runs (Medium). Heal (56) and Drain Life (60) objects take the target unit's
position and frame = counter only when the target is a client unit; the
effect draw method draws nothing for 56, and draws `Drain` for 60 by the
default rule. Both update arms also append a unit mark that feeds the unit
overlay generators of R2-ENGINE-692, whose result was not read. A unit
caster's one-update object, found as a client unit, shows frame 1
(Medium). — R2-ENGINE-992, R2-ENGINE-994, R2-ENGINE-692

Effect pictures drawn through the common draw head are centred on the
object's point, raised by its height and by a bilinear sample of a
signed-byte grid of the client at that point, which is the ground height
(Medium; the formula is read in EN in the next paragraph but one,
R2-ENGINE-1518, and its unit stays Medium); the Blizzard object (23) adds its fall lift. The Blizzard cell
object (23) and the teleport object (54) never move in the update arms
read; the other area cell identifiers (13, 21, 27, 43) were not traced for
movement. — R2-ENGINE-993

## Blizzard presentation

The Blizzard cell effect, identifier 23 with argument 16, is the type
`Meteor\sprites`, 9 frames of 64x64. The client effect lives 16 updates:
frame 8 falls for 8 updates, then frames 0..7 play and Sfx 523 sounds once.
R2-ENGINE-394 is amended by these facts. The update period in seconds
remains Unknown. — R2-ENGINE-394, R2-ENGINE-446, R2-ENGINE-447

Opcode 0x86 reaches the client's cell arm through the dispatcher's tables in
both roots; RU skips the arm when the client's dword +0x80 is 0. The piece
stays at the cell centre and falls from 28 px to 0 px above it, 4 px per
update, then shatters in place. The effect light method's default arm,
which this identifier reaches, stores no light; the cell routine, the list
writer and the lightning block are other writers and no census of the light
writers exists (Medium). In the cell arm window read, the packet argument
is stored only as the lifetime. — R2-ENGINE-991

## Effect light

The client keeps one light byte per corner of each view cell. Each render
fills the first +0x70 / 4 bytes of the map with 0xff, unlit; that this
length is the whole map was not read (Medium). Then units, cells and
effects store values; a store replaces the byte, so among the stores read
(units, the cell routine, effects, the list) the last store wins (the order
among objects is Medium, and the census of map writers is Unknown). An effect stores one value at the corners within
radius R of its cell, the corners with i² + j² < R(R + 1): 4, 12, 32 or 52
corners for R 0, 1, 2 or 3. The values per identifier and the lightning and
chain blocks of frame × 10 at each path point are R2-ENGINE-448. The
Lighting option switches the stores off. —
R2-ENGINE-448, R2-ENGINE-995

A structure with LightRadius R above 0 and health above 0 stores one value at the corners of its footprint
box moved by R - 1 in x and y (not widened): 32, or with LightPulse P a value that rises and falls by P about
32 over 2P view ticks. Option words: `L2.02187` Lighting, `L2.02191` Animation, `L2.05572` Shadows, each 1
by default; Animation off also turns Lighting off (R2-ENGINE-5261, High / Medium). Five classes ship with a radius, each 1: IDs 12, 13, 15, 16, 53; an EN run
saw the ground beside two of them up to 14 of 255 grey levels brighter with the option on (R2-ENGINE-5261). The tick counter is not
reset at a mission start (R2-ENGINE-5250, High / Medium). One EN run saw it grow from mission 10 into mission 20 and stand still under a dialogue (R2-ENGINE-5250).

The terrain draw skips a cell whose four corners are unlit. Otherwise each
corner takes the lower of its light byte and the terrain's own corner shade,
and the tile is shaded bilinearly between its corners. A lower value selects
a brighter shade row: row 0 triples each channel, row 64 keeps the colour and
row 95 is the darkest (Medium). Effect light values 0..46 therefore brighten
the ground (Medium). — R2-ENGINE-996

## Effect paths, cell light flags, ground height and held-mark lifetimes

Lightning (28) and Prismatic Spray chains (30) rebuild their drawn path at every update. The builder cuts a bolt into 2 to 5
random kinks (a walk of steps 0.16 to 0.49 of the length until 0.7 is passed, offsets within ±3 times 0.03 of the length), fits
a quadratic through each triple of points, samples it every 6.0 units along the axis, rotates the samples onto the line from
the effect to the target and rejects a bolt that strays more than 0.15 of the length. The sample count therefore follows the
distance and random draws, from the length over 6 up to that plus the kink count. Each point holds X, Y and a type byte: 28
for Lightning, the target index mod 7 for a chain. A chain clears its list and builds one path per target. No saved key of
the projectile record lists the path (Medium: the save writer was not searched); a loaded effect builds a new path at its
first update. — R2-ENGINE-1515, R2-ENGINE-1516

The client cell set written by the 0x87 packet is read in two places found: a light writer (bit 15 writes light 0, bit 14 writes
0xc, bit 3 flickers between 0xc and 0) and a redraw rectangle queue. Neither draws a picture, so Wall of Fire, Poison Cloud and
Wall of Earth show no picture from that set (Medium; no image-wide census). — R2-ENGINE-1517 (R2-ENGINE-1517, partially retracted on its count of readers)

An effect point inside a cell stands at the bilinear blend of the four corner bytes of the ground plane (32 steps per cell, EN
read), and is drawn at its y minus that sample minus its raise. — R2-ENGINE-1518

In the EN base constructor a new effect object starts with raise, frame, counter and lifetime 0 (EN only; the RU twin is not
read). — R2-ENGINE-1519

A held Poison Cloud (20) or Curse (64) mark starts at 65535 and falls by one per call of the unit consumer (a unit update with
byte +0x184 below 5), so it lives 65535 such calls unless a 0x89 removes it; a held Drain (60) mark starts at 32 (Medium: no 0x88
is expected for it). The update period is Unknown. — R2-ENGINE-1520

Client unit byte +0x8c = 6 (the pose that selects the `mage_st` staff sprite) has its only immediate byte stores of 6 at EN `L2.12870` and `L2.12871` (two register byte stores are unread), in the message arm for unit byte +0x184 = 1; the message type and the unit classes are Unknown. — R2-ENGINE-2833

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

- The two type-54 effects of a Teleport release take keys k and k + 1 of client +0xa24 in the 17-bucket effect map; the render draws all effects in bucket order, each chain newest first, after the grid +0x8c units, so, for a person of vtable L2.03340 in state below 2, they are drawn over it (Medium: slot +0x38 call unread, hero's vtable unread) (R2-ENGINE-3712).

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

Magic reads, set 4 (EN unless RU is named): a book's release `L2.07040` calls `L2.19581`, whose null test jumps to
`L2.19583` (unread) and which hands a non-null block to the region routines (EN and RU equal; the no-region path
unread), so direct use releases even a known book (Medium). The body L2.01887 returns it before use (High; that it is the double click is Medium, R2-ENGINE-5672)
(R2-ENGINE-4760, High / Medium; amends R2-ENGINE-4317); the effect 28/30 light block stores frame x 10 at four map
entries per path point, the four corners of one cell and the writer's R 0 corners, and the unit light method `L2.19574`
(slot binding Medium) is empty (R2-ENGINE-4761, High / Medium; amends R2-ENGINE-448); the strike reaches the weapon
Spell test after every return of the resolver, so a Spell of id 2 (Fire Ball) reaches the cast call `L2.05342` after a
blow of 0, a miss included (miss: Medium) (R2-ENGINE-4762, High / Medium; amends R2-ENGINE-1829); the unit draw places
marks and the sprite on the same anchor fields +0x64, +0x68, +0x6c and +0x10 and reads no unit size field in this
routine (R2-ENGINE-4763, High / Medium); row 11's spray sender stores Session +4 in the first argument's +0x138 (the
caster, Medium) when its slot +0x2c is nonzero, in both roots (R2-ENGINE-4764, High / Medium; amends R2-ENGINE-1206 and
R2-ENGINE-1565); and the Poison Cloud arm rounds +0x40 x (P / 45.0 + 1.0) through the chop helper with no control-word
instruction in the fill or the arm (callees `L2.02353` unread), `L2.10730` and RU `L2.10728` being string searches, so
the precision is the start-up 53 bits unless an unread callee changes it (Medium) (R2-ENGINE-4765, High / Medium;
amends R2-ENGINE-2238 and R2-ENGINE-2230).

## Hero body sheets

`graphics.res` ships 64 nodes under `units/heroes*`, with ROM1's SHA-256 in EN and RU: 16 bodies in `heroes`
(`unarmed`, `unarmed_`, `swordsman`, `swordsman_`, `swordsman2h`, `axeman`, `axeman_`, `axeman2h`, `clubman`,
`clubman_`, `pikeman`, `pikeman_`, `archer`, `xbowman`, `mage`, `mage_st`), the same 14 less the two mage bodies in
`heroes_l`, each as `sprites.256` and `spritesb.256`, and `human.pal` and `palette.pal` in each directory. No file lists
them; the path is `graphics\units\` + directory + `\` + body + `\sprites.256` (and `\spritesb.256`). — R2-ENGINE-4910

The hero selector takes the body name from `text/heropicture.txt` line (w - 1), w the low five bits of the weapon
slot's item word (line 0 with no weapon), appends `_` for an occupied shield slot, and turns `unarmed` into `mage` for a
mage; action 6 forces `unarmed` (`mage_st` for a mage). The directory is `heroes` for a mage, `heroes_l` with slot 7
empty, else the `units/material.reg` `Path` of material m, the top four bits of slot 7's item word (`heroes` for 0 to 7
and 14, `heroes_l` for 8 to 13 and 15). Seventeen name tests store the drawn type: `unarmed` 1, `unarmed_` 2,
`swordsman` 3, `swordsman_` 4, `swordsman2h` 5, `axeman` 7, `axeman_` 8, `axeman2h` 9, `clubman` 10, `clubman_` 11,
`pikeman` 12, `pikeman_` 13, `archer` and `bowman` 14, `xbowman` 15, `mage_st` 24, `mage` 23. This is ROM1's selector
except the reload test: ROM2 reloads on a new name or a change of slot-7 presence, not on a material change alone
(High; slot 7 as armour and the in-play effect Medium). — R2-ENGINE-4911

The 27 Weapons rows are ROM1's names in ROM1's order, so a row draws ROM1's body (the row as the item word's low five
bits: Medium): 1 `unarmed`; 2 to 5 and 26
`swordsman`; 6 `swordsman2h`; 7 to 10 `clubman`; 11 and 18 `axeman`; 12 and 19 `axeman2h`; 13 and 14 `mage_st`; 15 to
17 `pikeman`; 20 and 21 `archer`; 22 `xbowman`. Rows 23 to 25, and rows 6, 12 to 14 and 19 to 22 with a shield,
name no shipped sheet, and row 27's line is Unknown; the sheet loader reports `FATAL ERROR: can't load` on a failed open (the end of the program
Medium). By the rows' sutableFor bits, Plasma Sword, whose sheet is not established, is the one such row both classes
may hold, and no fighter holds a staff (Medium). — R2-ENGINE-4912

Layout and colour come from the `units.reg` record of the stored type: the sheet holds S stand frames, then D x
(MoveBegin + Move), D x Attack, D x Dying and D x max(Bone, Idle) frames (S = 16 and D = 8, or 9 and 5 with Flip),
anchored at the record's centre less half its width and height plus half the drawn frame's size, under palette mode 0,
the owner's row of the shared human palette, the value of key Palette=0 (mapping Medium). The 18 records with ID 1 to 24 equal ROM1's, and the formula gives the
frame count of 14 of 16 bodies; `unarmed_` and `swordsman_` ship 56 fewer, their dying and bone blocks, which the stage 1 reselect never asks for; a direct step past stage 1 was
not read (key offsets +0x20 to +0x38 Medium). — R2-ENGINE-4913

A hero at 0 to -10 health keeps its body sheet. The client stage byte follows health: 0 above 0, 1 at 0 to -10, then 2, 3, 4 down
to -600 and 5 below, where the draw stops. The step from 0 to 1 sets action 6 for 2 x DyingPhases and reselects, so the
dying and bone frames come from `unarmed` (type 1) or `mage_st` (type 24) in the slot-7 directory, laid out by the
Dying record. `spritesb.256` is drawn at the same frame, palette and mirror when the Smoothing option is on; unlike
ROM1, the hero branch tests no unit key first (slot semantics Medium). — R2-ENGINE-4914

The option is dword L2.06474. The non-hero arm of the unit draw takes the boundary sheet when the option is set or the unit's type is 0x45,
the Ghost (Medium). The hero arm, the second unit draw, sacks, structures and map objects have no such exception (EN). The effect draw has no test of
the option. The equipment pictures of a hero are unread. — R2-ENGINE-5554 as amended

The unit draw passes shared palette entry = owner's client +0x0c for a type whose +0x98 is 0, with no test of the unit's
creation time or the owner's ordinal; the draw call was not trapped (R2-ENGINE-5102, High / Medium; amends R2-ENGINE-955).

- Second game: record 0x8c builds picture 30 for a caster that is no unit, with counter -1 and lifetime 13; the chain goes to the listed victims, so with none it draws nothing (Medium); a mark's update without a target runs only its lifetime (R2-ENGINE-5907, High / Medium, amending R2-ENGINE-994).
- Second game: `b.256` of a map object or structure is its soft edge, averaged with the ground after the first picture when Smoothing is on; both files load at the first draw, a missing one ends the program, and a frame past the end is not tested; the installs hold 135 object and 163 structure pairs with equal frame counts (R2-ENGINE-6120, High / Medium).

- Second game: health bars stand over selected units and, dimmed, over every visible unit while Ctrl+H is on; over a structure only when it is selected. Red is below max / 4, yellow below max / 2, the exact share takes the better colour; mana is a second bar 4 rows lower (R2-ENGINE-6020, High / Medium).
- Second game: a sack stands with its middle on the middle of its cell, 4 pixels up, raised by the ground height. Its shadow leans by 2/3 of the map's angle (type-0 float +8: Medium), the same for units and buildings, for the whole mission (Medium) (R2-ENGINE-6023, High / Medium).
- Second game: entry 0 of a unit type's `Sound` plays when the counter reaches `AttackDelay`, at the blow or shot. The volume loss is (exp(cells / 8) - 1) x 100 with the distance in both directions; (10000 - loss) / 100 is the slot priority (R2-ENGINE-6024, High / Medium, amending R2-ENGINE-446, R2-ENGINE-720).
- Second game: projectile 7, the shot of Sonic Bat and Succubus, is a lens: it enlarges what is drawn within 19 pixels, about 5 times at the middle, and copies whole pixels. Flying units are drawn after it (Medium); no spell uses it (R2-ENGINE-6031, High / Medium).
- Second game: the place of a standing cell effect is computed at every paint: x is the middle of the cell, y the mean of the upper of its two upper corners and the lower of its two lower ones. It is stored nowhere (R2-ENGINE-6176, High).
- Second game: fire light has radius 1, 12 corners. A cell of Wall of Fire steps every 2 client ticks through 0, 12, 0, 12, 0; a burning tree runs through 36, 24, 12, 0, 12, 0, 12, 0, 20, 28, 36 with 2 ticks each. Where both meet the wall's value stays (R2-ENGINE-6179, High / Medium).
- Second game: the paint skips a map object only when every cell of a block, 4 columns wide and as high as its picture, was never explored; one explored cell draws the whole object with shadow, edge and fire (R2-ENGINE-6180, High / Medium).
- Second game: in a run of the EN original three peasants of mission 96 stand still in state 27 in their own colours, none of them grey; the script casts its Stone Curse at three other units (R2-ENGINE-6295) (R2-ENGINE-5940 [the curse of the peasants partially retracted], Medium, amending R2-ENGINE-5310).
- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: the script of mission 96 casts Stone Curse at units 20, 21 and 22, creatures at (21, 65), (22, 70) and (22, 73), not at a peasant (the last two with power 32768, which lays no curse in EN: R2-ENGINE-6447). The grey palette of a cursed unit hangs on client mark 44 and state byte +0x184 of at most 2, the same for a curse by script and one cast in play (map records in both roots; draw EN, the RU body differs in one field offset); that it is seen on the screen is Medium (R2-ENGINE-6295, High / Medium, amending R2-ENGINE-5940 [the curse of the peasants partially retracted] and R2-ENGINE-5310).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. Neither the victory routine nor the party placement of the next mission clears it (no such town save was found: Medium) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- Second game: the power word of a script's cast is kept as 16 bits and read signed: 1 to 255 stands, 256 to 32767 counts as 255, 0 and 32768 to 65535 as 0 (action 21 takes a word of 0 as 99). Stone Curse with power 0 lasts 0 and is not laid, so units 21 and 22 of map 96 get none (EN) (R2-ENGINE-6447, High, amending R2-ENGINE-1742 and R2-ENGINE-6295).
- Second game: the client's 144 start and exit routines of fixed objects make empty lists and texts. Only the options (+0x10, +0x18, +0x1c, +0x20, +0x34 = 1, +0x24 = 25), the sound settings (three pairs 5000 and -700, two flags 1) and "No Name" start with values. By direct calls no exit writes the registry, a file or a message; 27 indirect calls were not followed (Medium) (EN; RU bodies equal) (R2-ENGINE-6492, High / Medium).
- Second game: pages are made once at the start and ended only when the main window closes; leaving a page does not end it, but its close slot releases pictures and sounds. By direct calls none of the 165 ends writes the registry; files, messages and the network are reached only through the end of the server object; 147 indirect calls outside it were not followed (Medium) (EN; RU bodies compared) (R2-ENGINE-6493, High / Medium).
- Second game: each frame a client object enters one of five cell grids: sack, structure, living ground unit, flier, or ground unit with state 2 or more. A sack is painted over a body on the same cell, both under living units, fliers above effects. Of one kind a cell shows one (EN) (R2-ENGINE-6460, High / Medium, amending R2-ENGINE-933).
- Second game: letters are copied opaque and cut pixel by pixel at the clip rectangle; the half mix halves the old and the new colour and adds them, for the soft edges of objects and structures, a marked unit and the second sheet of an effect (EN) (R2-ENGINE-6461, High / Medium, amending R2-ENGINE-5374).
- Second game: the add of a single picture sums whole 16-bit words, so a full channel runs into the next; no user was found (Medium). The fast copy of a 256-colour picture leans when 4 does not divide the drawn width (EN) (R2-ENGINE-6462, High / Medium).

- Second game: a screenshot is a 24-bit .bmp of the whole screen. Its number starts at 0 with each start of the program, and an older file of that name is replaced without a question (EN) (R2-ENGINE-6623, High).

- Second game: the ground pictures are read again for each map and let go at its end (Medium). `graphics.res` holds rows 0 to 12 of the 32 a map can mark; a marked row without files ends the program, by the code's shape with a box (Medium). The lens table stays to the end of the program (R2-ENGINE-6556, High / Medium).
- Second game: seven client routines have no caller in EN (Medium; RU bodies equal): a box with a free text, a colour rule that rounds instead of cutting, the removal of an aimed scroll from the pack at the client, and four helpers. None holds a text, picture or sound that a player misses (R2-ENGINE-6560, High / Medium).

- Second game: the nine classes named at L2.22956 to L2.22957 carry a name record; none can be made from a file and their save step is empty (EN) (R2-ENGINE-6681, High / Medium).
- Second game: a picture owns its data, frame table and palette copy, and its end frees all three; a frame number is not tested; the temporary equipment picture loses no bit while the screen format stays (EN) (R2-ENGINE-6682, High).
- Second game: the one routine that makes a client picture as a Windows bitmap has no way in (Medium) (EN) (R2-ENGINE-6683, High / Medium).

- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
- Second game EN: the nine classes of map objects and CMainWindow cannot be made from a file, and their save step is empty; CDib can be. The names six of them print go to the debugger, not to screen or file (Medium) (R2-ENGINE-6823, High / Medium, amending R2-ENGINE-6681).
- Second game (EN; RU ends equal) only a shot can ask to leave the client's list; unit, sack and structure never do. An object's end frees effects, marks and pictures and stops no sound (cry runs on: Medium); grids are cleared next frame (R2-ENGINE-6824, High / Medium).
- Second game (EN; RU in part) a new light of day only frees unit kinds' colour rows; a variant's 16 rows are made anew at its next draw. In stone, a kind with own palettes takes its first. Pictures of worn things take no light of the hour (R2-ENGINE-6832, High / Medium, amending R2-ENGINE-6556).

- Second game (EN): debug texts of the program's classes, picture counts among them, reach no screen, file or debugger: the routine that asks for them has no way in (computed calls: Medium) (R2-ENGINE-6794, High / Medium).
- Second game EN: the end of a mission frees the picture lists of map objects, structures and missiles; unit kinds keep the record and lose the pictures. A second load without that would double the map objects (no way to it found: Medium) (R2-ENGINE-6975, High / Medium).
- Second game EN: beside the view step and map ends, a client object goes by message 0x6a (its number), a body health below -600 (number under 0x6000), 0x97 (things of a player who left) and an inn end (no other way found: Medium) (R2-ENGINE-6976, High / Medium, amending R2-ENGINE-5139 and R2-ENGINE-6824).
- Second game EN: the class of a client object is asked for only as structure, unit or flier, 23 tests in 17 routines. A bridge passes as structure, a flier as unit. Nobody asks for sack, bridge or shot by class (other ways to tell them: Medium) (R2-ENGINE-6977, High / Medium).

- Second game (EN): `.16` letters, `.256` and `.16a` sprites become three classes chosen by the caller, not by the file (endings: Medium); `.16a` is read like `.256`, and only its drawing differs, with a brightness in each pixel; flags, some missiles and town life use it (R2-ASSET-674, High / Medium).
- Second game (EN): an empty 16-bit picture of the client holds what the memory held, an empty 8-bit one is all 0; no size and no refused memory is tested. No followed user shows one before it is painted whole (Medium) (R2-ENGINE-7002, High / Medium).
- Second game (EN): no click, drawing or list asks an object for one of the eight picture classes or for CPlayer (Medium); units and structures are asked for (R2-ENGINE-7008, High / Medium).
- Second game: choosing units by a digit key or a portrait gives no voice; all 13 gesture calls of the order and selection code stand behind the speaker picker (R2-ENGINE-720, High / Medium).
- Second game: Ctrl and A in the spell book makes Summon or Wall of Earth the automatic spell in EN only; RU ignores the key for these two (R2-ENGINE-449, High).

- ROM2 EN CSprite256 cleanup passes directly to the base end, which processes +0xc and +0x10 before +0x14. (R2-ASSET-674)

- ROM2 EN map and unit picture ends run distinct cleanup calls before releasing the +0xc string and ending the base. (R2-ENGINE-6975)

EN weapon row 27 reads unused_value_0 from stats.txt (R2-ENGINE-6973, R2-ASSET-638). Neither graphics archive has this folder. RU selector join Medium. (R2-ENGINE-4912)

## State across actions and saves

- EN (High for the body L2.01887, Medium that it is the double click) Normal double click returns the Fire Arrow book to both a fighter and a mage who knows it (R2-ENGINE-5672). Teardown requires reaching item use. (R2-ENGINE-3050, R2-ENGINE-3112, R2-ENGINE-3494, R2-ENGINE-4317, R2-ENGINE-4760)

## Client observations

RU direct death into stages 2 to 4 skips the action 6 sheet reset. A draw before another change uses the current body and a corpse frame. Stage 5 skips drawing. (Medium, R2-ENGINE-4914)

EN a Stone Cursed Human (mark 44) at death stage up to 2 is drawn grey. An invisible one (mark 32) whose owner shares sight is drawn half mixed with what is behind it. Daylight alone fixes no RGB. (High / Medium, R2-ENGINE-5310, R2-ENGINE-5940 partially retracted on the peasant identification)


## Static findings and limits

EN, Medium assuming an attack reaches or remains on the client. A nonzero blow can sound under fog. The event has no sight gate. This network sender withholds fresh unseen state. Single player bypasses that gate. Actual audibility depends on channel availability and mixer output. See R2-ENGINE-6024.


- Second game: a fallen body plays its dying frames once; every later record of the unit replays the last two, for the owner at each point lost by bleeding and for all at a heal (EN) (R2-ENGINE-7425, R2-ENGINE-4914, High).
- Second game: a sloped ground cell stretches the 32 pattern rows over the height of each of its 32 columns and runs the light evenly from the top edge to the bottom edge (R2-ENGINE-7426, R2-ENGINE-996, R2-ENGINE-6416, High).
- Second game: a unit is drawn in shade row 3 by day and row 8 by night, less where a light falls on its cell, and row 0 under the pointer; the kind's palette number falls back to that of its parent kind, else 0 (R2-ENGINE-7568, R2-ENGINE-956, R2-ENGINE-957, R2-ENGINE-996, R2-ENGINE-5310, High; R2-ENGINE-7568, partially retracted on what sets the row).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game: a flier has no height in play: picture, bar, shadow and shots stand at the ground point, and no rise or landing was seen; one bat was seen (EN) (R2-ENGINE-7460, High / Medium).
- Second game, seen in play: a petrified hero takes his greys from shared palette entry 16, row 3 by day and row 4 at dusk (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-5310, Medium).
- Second game, seen in play: a petrified unit under the pointer is lit too and stays grey (row 0 of entry 16) (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-5374, Medium).
- Second game, seen in play: Stone Curse makes the player's own hero grey; the coloured peasants of mission 96 were not cursed (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-5940 [the curse of the peasants partially retracted], Medium).
- Second game, seen in play: shade row 3 by day, row 4 at dusk, row 0 under the pointer (the curse laid on himself by a memory write; no input does that) (R2-ENGINE-7568, Medium, partially retracted on what sets the row).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).
- A smoke stamp behind a shot keeps its own map place and takes the shot's present ground height and flight height. — R2-ENGINE-7615, High
- An invisible unit is not drawn without shared sight. With it the body is half through and the soft-edge sheet is still drawn over it, half mixed as on a visible unit: a hero's only with Smoothing on, others' also for type 0x45. — R2-ENGINE-7617, R2-ENGINE-7005, High

## Additional branch conditions

ROM2 EN draws only the base sheet on arms 28, 30, 23 and 54 and the three standing area paths. The base getter can itself load both sheets when +0x38 and +0x34 are zero. The default +0x28 nonzero path asks for and draws a present second sheet separately. (R2-ENGINE-5554 as amended)

ROM2 EN retries a missing human recording at the next play reaching the sound object with a device. A failed open leaves +0xc clear. The unit voice cooldown still applies. (R2-ENGINE-6860)

ROM2 EN sloped fog uses 17 fractional bits normally and 14 with the reduced table. The vertical step is signed division toward zero before clipping. It adds half a row before masking. (R2-ENGINE-5741)

In ROM1 and ROM2 EN start at floor(G/4), 3 by day and 8 by night. Light sets 0 then Darkness 12. A cell with any stamped corner replaces that result with min(floor(G/4), floor(sum/16)). Each corner contributes G at 255, otherwise max(0, byte−32). Stone at stage 0..2 selects a grey table. Hover without a held item then sets row 0. Invisibility can hide the body or select a blended draw using that row. Shield has a separate overlay. A corner is stamped when its byte is not 255. A cell is left alone only when all four bytes are 255; a stamped cell whose corners are all 32 or less gets row 0. G/4 is an arithmetic shift with no clamp. A unit takes the byte of the cell it stands in (R2-ENGINE-7568, partially retracted on what sets the row). (MAGIC-1150)

For an admitted visible creature, ordinary standing and walking frames in both games can reach the same shadow draw. Air class changes projection. ROM2 EN rejects stage 5 or above. No Bee or Ghost number test occurs at the inspected gates. Earlier corpse stages can still reach a shadow slot. The reading and the pictures of ANIM-770 disagree. Not excluded: empty or very thin shadow frames of these two sheets, and a silhouette hidden by the body. Height and ground read 0 in those readings. (ANIM-800) In ROM1: with the light angle written, the Ghost's shadow is clear and the Bee's is not (ANIM-803, Medium).
- Second game: the shadow draw ran for Bee and Ghost standing and dead (stage 3; stage 4 Ghost only); walking not logged. Standing, the Ghost shows a narrow edge that touches the body (ANIM-800, High / Medium).
- Second game, seen in play: a hero under Shield and a ghost beside him without it have the same palette row from day to dusk (MAGIC-1150, High / Medium).

## Second-game client questions: pointers, shade, shop and help (additions)

- Second game: a map object animates only while one of its cell and the right, lower and lower-right cells is in sight; else it shows its first picture (High; on screen Medium). (R2-ENGINE-7709)
- Second game: with Animation off every map object shows picture 0 of its sprite file, not its own Index (High; on screen Medium). (R2-ENGINE-7710)
- Second game: units, bodies, fliers, sacks, buildings and map objects take one shade byte per cell: 0 in Light, 12 in Darkness, then the light map; effect pictures and missiles are drawn with row 0 (High; on screen Medium). (R2-ENGINE-7711)

## ROM2 mission rules

- Normal walking samples the move series by distance divided by 16. One straight cell from zero at speeds 24 and 27 gives 11 and 10 samples of eight distinct frames for picture 64. (R2-ENGINE-7855)
- At zero table maximum a fixed building starts whole in the main pass unless map word +6 is zero and Indestructible is clear. Only SHALLOW type 120 in both editions and Forbland type 133 in RU meet both tests on installed maps. (R2-ENGINE-7858)
- A fixed building presents the first cell centre for facing. A moving weapon picture counts raw distance in units of 200 and follows the resolved tile rectangle centre. (R2-ENGINE-7864)

## Ground overlays and selection

A ground unit enters grid +0x9c (selector 4) when state +0x184 is at least 2 or bit 0x80 of +0x1b8 is set in any state. The health bar pass skips this grid even with Ctrl+H. Plain clicks and boxes skip structures. Shift can toggle a visible owned structure with summary mask 4 clear. Indestructible blocks its bar (R2-ENGINE-6020, R2-ENGINE-7879).

Structure masks cover TileWidth by FullHeight. A dash retains the base sprite. At a common light corner the last eligible structure in bucket and link order writes its value. Bar calls proceed top to bottom and right to left, structure then ground unit then flier. The tile pass visits four extra rows below the view (R2-ENGINE-5261, R2-ENGINE-7904, R2-ENGINE-6460).

An accepted step or turn replaces the cast picture at the next active update and cancels a pending client release. A shot already released continues (R2-ENGINE-929).

The old release direction in R2-ENGINE-930 is retracted. In both clients the shot inherits caster +0x70. For a found unit the release computes +0x8d from the caster's position to the caster's retained coordinate pair. A cast record with a unit target leaves that pair unchanged. A point cast keeps the caster heading in both fields. The tick updates units before effects. Movement recomputes +0x8d from the shot to the unit only if the key still resolves, then copies +0x8d to +0x70 even on a miss or without a key (High).

The first visible direction depends on paint timing (Medium). After one update a surviving directional shot faces the unit on a successful lookup, retains the release direction on a miss and shows the caster heading for a point cast. A zero initial lifetime removes the shot during that tick (R2-ENGINE-930, amended).

The effect pass supplies row zero, with per-pixel levels for .16a. The frame description is retracted. Book selection changes the entire 36 by 36 interior (R2-ENGINE-447, R2-ENGINE-4706).
