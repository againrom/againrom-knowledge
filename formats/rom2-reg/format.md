<a id="rom2-inline-registry-ya1-nested--identity-survey"></a>

# ROM2 inline REG store (`&YA1`)

Nested ROM2 registries use the inline REG envelope. It is distinct from the
tail-registry RES envelope despite the shared magic. Resource context and
record geometry select the parser. — R2-ASSET-006

<a id="result"></a>

## Layout

| Position | Width | Data |
|---|---:|---|
| 0 | 24 bytes | Six-dword header; magic `&YA1`, root fields, record count at 0x10 |
| 0x18 | 32×R bytes | Record array |
| 0x18+32×R | 4 bytes | Pool byte length |
| 0x1c+32×R | poolLen bytes | Pool |

`registryEnd = 24 + 32*R + 4 + poolLen`. This framing covers the preserved
nested registries. The installed `data/ai.reg` and `data/map.reg` lengths are
156 and 1020 bytes in both world archives; equal lengths do not prove equal
values. — R2-ASSET-006

## Read and write order

Read the six header dwords, R records, u32 pool length and pool bytes.
The corresponding structural emitter writes those same regions in order.
Raw record and pool values must remain opaque where ROM2 type/lookup semantics
have not been established. [ROM1 REG](../reg/format.md) supplies a layout
cross-reference, not an authority for unverified ROM2 value behavior.
REG-REC-032's ROM1 record layout is retained; its lookup clause is partially
retracted and cannot be imported as an unconditional ROM2 rule.
— R2-ASSET-006, REG-FMT-031, REG-REC-032

<a id="not-yet-surveyed"></a>

## Unknowns

General ROM2 record kinds, value interpretation, key-set differences, native
lookup, sort and application/writer acceptance are unspecified. Recognition by a
nested `&YA1` payload is broader than a `.reg` extension filter.

## Save-tail keys on the mission branch

The int getter returns record +4 for value type 1, where type is
(flags & 0xe) >> 1, and the default for a missing key. The int-array
getter returns +8/4 DWORDs at pool offset +4 for type 3, one element for
type 1 and none for type 0. Lookup branches on flag bit 0x10 and compares
names over 15 characters. Mission setup requests CurrentState/InBattle,
Character/Name, GameOptions Wimpy, ShowHP, FlyingHP, Formation, Speed and
ShowTimeFlow, View X and Y, SpellBook IsOpen and Pressed, Objects Selection
and Group0..9, Inventory IsOpen, Projectiles FreeIndex and IDs with one
root directory Prj%d per ID, then Fog FirstState and Data when InBattle is
nonzero. SpellBook/Shortcuts is stored but not requested there.
— R2-ENGINE-614

In the five mission-like saves the stores hold 28 records (45 in
game0006). InBattle is 1, View 8/29 and Selection [1] in all five.
— R2-SESSION-244

## Selected movie companion consumer

The selected native movie-open path replaces the SMK suffix with `.reg` and
loads an inline store. Common requests startx, starty, nFadings and
nPanaramings, with zero defaults. Fading1..N requests startframe/endframe
and floating startfade/endfade; Panaraming1..N requests startframe/endframe
and stepx/stepy. Preserve the native spelling Panaraming. — R2-ENGINE-077

The first selected teleport companion in both installs has 14 records and
a zero-byte pool, totaling 476 bytes under the envelope above. The native
lower open path then supplies the SMK resource to its named SmackOpen import.
General lookup/type semantics, malformed companion acceptance, full frame-plan
application, rendering and audio behavior remain Unknown. — R2-ENGINE-077

## Selected numeric branches and frame plan

The movie's selected getters mask kind with 0xe and shift right one.
Result 1 loads integer DWORD +4; result 2 loads double QWORD +4/+8.
Missing records return the caller's default. These branches do not establish
a general ROM2 lookup/comparator or acceptance grammar. The movie stores
double fade endpoints as float values in 16-byte segment records.
— R2-ENGINE-097

The measured first companion has Common/startx=0, starty=0 and nFadings=2;
nPanaramings is absent. Fading1 stores start/end 0/5 and doubles 0/1;
Fading2 stores 161/166 and 1/0. There are no Panaraming records in this
companion. Fading triggers at exact descriptor start equality and advances
the plan index; Panaraming sets/clears stored steps at start/end equality
and updates destination coordinates after the next-frame call. Missed
equality, visual interpolation, malformed lookup and timing remain Unknown.
— R2-ENGINE-097

## Effect type and sound registries

`graphics.res` `projectiles/projectiles.reg` (9584 bytes) and `sfx.res`
`sfx.reg` (9864 bytes) are byte-equal in EN and RU. The effect registry
holds `Global/Count` = 31 and sections `Projectile0..30`; the native loader
reads `File`, `A16`, `ID` (default -1), `Phases` (-1), `RotationPhases`
(16), `Width` (64), `Height` (64), `Palette`, `Homing`, `Flip` and `SFX`
(0 each) and keys the type by `ID`. — R2-ASSET-101

The sound registry holds `Global/SfxCount` = 660 and 200 `Sfx<N>` string
entries; each names a `sfx.res` path without `.wav`. Spell sounds are
`Sfx(500+ID)` for the effect identifiers of R2-ENGINE-445; the magic
entries are Sfx90 and 30 slots from Sfx508 to Sfx566, and an absent slot
gives no sound at the play sites read; no census of other sound sites was
made (Medium), and no read site places Sfx90. — R2-ASSET-102, R2-ENGINE-446

## Restored projectile continuation

The selected EN mission reader restores each Prj%d into client +0x9ec.
Object fields are x/y/z +8/+0xc/+0x10, picture +0x24, dir +0x70,
phase +0x74, lastaction +0x78, action byte +0x8c, actiondir byte +0x8d,
target word +0x8e, destination +0x90/+0x94/+0x98, actionphase +0x9c,
remaining segments +0xa8 and actionspell +0xac. Its update returns zero
before movement when +0xa8 is zero. The read client loop removes zero-return
objects. game0006 Prj16 stores zero segments, so unchanged entry fields
request removal on its first call. With nonzero segments, action1 can
refresh the destination from a found client target; the default movement
arm divides remaining distance by remaining segments. Picture-specific
presentation arms do not establish server damage or a SpellTransport link.
Actual first update state, visible timing and RU parity remain Unknown.
— R2-ENGINE-661

A unit caster's release gives the cast object of identifiers 16, 24, 34,
46, 48 and 62 zero remaining segments +0xa8 at creation, so that object
ends at its first update; the held image of these spells is a unit overlay,
not a projectile. The client marks +0x130 and the overlay list +0x11c are no
REG keys of the EN restore; the 38 EN sites that add the mark list's offset
were censused, four of them in functions of an unread class. —
R2-ENGINE-691, R2-SESSION-274, R2-ENGINE-701

A unit caster's Teleport (identifier 54) release puts two objects into
client +0x9ec, each with picture 54 and remaining segments +0xa8 = 21: one
at the caster's position shifted up-left by its unit type's Center minus half
Selection size, and a copy at destination +0x90/+0x94 shifted the same way.
Neither moves; phase +0x74 runs 0 to 20 and the object ends at its 22nd
update. — R2-ENGINE-703

A cast picture is not part of the caster's sprite. A caster in state 8
shows the attack frames of its current direction through the draw arm of a
strike (state 3) and state 7: sprite (MovePhases + MoveBeginPhases) × 8 +
16 + direction × AttackPhases + the per-update attack frame, or × 5 + 9 for
a Flip type. Neither the cast packet's caster arm nor the state 8 update
stores the direction in its own body. Step and turn records set +0x8d. State 5
eases the turn. Either record, if accepted before release, replaces the
cast action and cancels the pending client release. Item casts and creature
casts reach the client through this arm too (R2-ENGINE-5775). — R2-ENGINE-929, R2-ENGINE-704

The release of an identifier other than 54 creates one effect object at the
caster's +0x5c/+0x60 plus 8 × (ShootOffset point of the draw direction
minus Center): the sprite point, in pixels from the sprite's Center. The
meaning of the caster's +0x5c/+0x60 is Medium and the screen direction of
the draw direction is Unknown. A type
without ShootOffset uses the Center/Selection anchor of Teleport. The
release sets no height; the draw lifts by +0x6c and +0x10, whose values are
Unknown; the formula of +0x6c is read in EN and the unit of its byte stays
Medium. The release direction clause of R2-ENGINE-930 is partially retracted.
For a found key the caster supplies both the origin and the stored point
for +0x8d. The shot aims at the unit on a successful movement lookup.
A point shot retains the caster heading. The launch position rule stands
(R2-ENGINE-930, R2-ENGINE-703, R2-ENGINE-1518).

The lift +0x6c is the bilinear sample, at the object's point, of a signed-byte
grid that the client's dword +0x80 supplies, the ground height (Medium); the
formula is read in EN (R2-ENGINE-1518) and its unit stays Medium; its
bytes at a given cell are Unknown. The teleport objects' slot +0x40 is the
effect light method, whose default arm stores no light for them; other
light writers are not excluded (Medium). —
R2-ENGINE-993, R2-ENGINE-703

For a type 23 or 24 caster a Fire Arrow (identifier 10) is created at state
8 counter 8, on attack frame 4 (Medium, through Parent), with remaining
segments distance / 200; a distance below about 25 px gives no picture. Each update moves it by the remaining distance over the
remaining segments toward its homing target and shows frame (counter / 2)
mod 4, from frame 0 one step from the start. A first draw in the release
tick and the seconds are Medium. — R2-ENGINE-931

An area cell picture (odd identifier, such as 23) is created by the packet
handler itself at the cell centre, height 0, with no caster animation; its
first update shows frame 0, in the next client tick (Medium). —
R2-ENGINE-932

The render draws per cell, rows top-down and columns right to left, the
structure and then the unit of grid +0x8c; then a sweep of grid +0x90 by a
call whose drawing is Unknown; then every effect in one pass; then the units
of grid +0x90. The order is High for these listed loops and Medium for the absence of
another pass in the middle ranges, whose calls are listed and whose callee
bodies are unread. An effect covers every
grid +0x8c unit in the units' +0x28 draws;
whether a missile covers its caster depends on the caster's grid, which is
Unknown. The order among effects is Medium. — R2-ENGINE-933, R2-ENGINE-703

The whole EN render is listed. After these passes it clears map spans per
cell, fills beside two view children, draws a 16-pixel strip at the view's
right edge, updates a timed list, draws the message log and two toggled boxes,
paints the view's children and presents (High for the call order; Medium for
what the strip and the boxes show). — R2-ENGINE-4176, R2-ENGINE-933

The span clears are the fog. A corner of a cell has level 0 (seen), 4, 8 or 16
(black). Four equal corners leave, halve or clear the cell; otherwise the level
is interpolated linearly over the cell and rounded to one of 17 rows, each
channel times (16 - level)/16, with no dither (High). — R2-ENGINE-5741

The timed list is the damage numbers: font2 in the owner's colour, 1000 ms
(High). They start above the unit, rise 2 pixels a tick and drift 1 pixel
sideways (High; the way in all Medium). — R2-ENGINE-5745
(partially retracted: it held that the number does not rise), R2-ENGINE-6351

## Mission View and Selection consumers

The EN mission entry stores View/X and View/Y to the client origin
inputs. Constructor, resize, panel layout and draw store to the same
fields and can change them whenever they run; their order against the
REG stores is unread. The last writer at presentation and any followed
unit remain Unknown.
— R2-ENGINE-667

Objects/Selection word lookups call slot +0x14(1) of the object found
at client +0x9d0, whose class is not read; two acquired EN unit classes
bind that slot to L2.03528, which calls L2.03529 to store +0x80=1 and
+0x114=1. The entry opens or closes the book and inventory from the REG
SpellBook and Inventory IsOpen values through controls that are separate
from the Selection restore. Delivered client identity, membership and first-frame
state remain Medium/Unknown. — R2-ENGINE-670, R2-ENGINE-614

## Unit type attack timing keys

`graphics.res` `units/units.reg` is one file in EN and RU. Each unit type
section carries `ID` (61 of the 63 sections of the installed file; `Global`
and `Files` carry none); 16 of the 61 carry `Parent`. The loader reads `Parent`
with a default of -1 and takes a missing scalar from the parent's loaded type
only when `Parent` is not -1, else -1, except `ShootDelay` and `AttackDelay`,
which default to 0. `AttackPhases` (type +0x1c) of 0 means
the type shows no cast; the attack frame list built from `AttackAnimTime`
and `AttackAnimFrame` sets the cast animation length +0x68; `AttackDelay`
(+0x120) is the counter of the cast sound and `ShootDelay` (+0x11c) the
release counter for every cast identifier except Teleport's 54, which
releases at counter 0. `CenterX`/`CenterY` (+0x34/+0x38) and
`SelectionX1`, `SelectionY1`, `SelectionX2`, `SelectionY2` (+0x84..+0x90)
place a Teleport image. Mage types 23 and 24 carry AttackPhases 6,
AttackAnimTime 2 x 6, AttackDelay 8, ShootDelay 8, Center 64/78 and
Selection 48, 48, 80, 90. A type with a `Parent` and no `AttackAnimTime` of its own takes the list
and `AttackAnimFrame` from the parent's section; a type with neither
a list nor a `Parent` gets no list of its own: a missing key leaves the reader's list as it was
(R2-ENGINE-7036). — R2-ASSET-180, R2-ENGINE-704

`ShootOffset` (type +0x108) is 8 (x, y) sprite points, one per draw
direction, in 25 of the 61 types; types 23 and 24 carry their own, within
28 px across and 45 px up of Center (64, 78; Center through Parent).
`MovePhases` (+0x14),
`MoveBeginPhases` (+0x18) and `Flip` (+0x128) place the attack frames in the
unit sheet. — R2-ASSET-222, R2-ENGINE-929

## Dialogue picture keys and bounded crop search

The read EN/RU `scenario.res:npc.reg` contains one Multiplayer directory
and the four arrays FacesMF, FacesMM, FacesFF and FacesFM; there is no
individual speaker section in that payload. The read `units/units.reg`
contains 63 directories (61 Unit sections, Global and Files) and 60
InfoPicture leaves. No key name in those two payloads contains rect, crop
or portrait, case-insensitively. This does not exclude another field name
or reader route supplying portrait coordinates: that conclusion is Medium.
All 185 read infowindow BMP headers per root measure 160 by 240, 24 bpp.
— R2-ENGINE-820

Mission script registry: the EN client names a per-mission registry `World\Mission\scr_` + its
argument up to a `.` + `.reg` (argument provenance unread). Its register loader reads two arrays of section
`Variables`, keys `Variable` (register number) and `Value` (value), requires
equal counts and stores each value into its register. No `scr_` REG member is in
`scenario.res` or `world.res` of the EN and RU roots (committed lists): `world.res`
holds only `data` with `ai.reg`, `data.bin`, `itemname.bin`, `itemname.pkt` and
`map.reg`; a loose-file check was made and is not committed (Medium); seven other
archives and RU `world_srv.res` are unlisted. Two array helpers are unread
(Medium); whether the loading body runs is Unknown. — R2-ENGINE-2113

The selected dialogue builder uses the type's InfoPicture string and the
client unit's variant to form its bitmap path. The source-box operands in
the selected route come from constants and a program table indexed by type;
full registry lookup and variant conversion remain open. The child painter
draws the finished surface whole, with no clip of its own (High / Medium).
— R2-ENGINE-818, R2-ENGINE-819, R2-ENGINE-5319

## Book and item casts, potions, school experience and kill value

A cast subtracts mana only when the caster's byte +0x4c has bit 4 set and the cast uses no item (+0x68 is 0); it then subtracts the spell's cost word +0xc from mana +0x9a. In the cast routine of the EN client, the RU client and the RU server, a caster whose byte +0x4c lacks bit 4 has no cost compared or subtracted; a caster with bit 4 and no item pays the word +0xc. That no other path charges mana for a cast is Medium: only word stores to +0x9a were censused (R2-ENGINE-2255, amending R2-ENGINE-544 and R2-ENGINE-018).

In RU, the school experience of a cast takes its cost from parameter 1 of the row the spell ID selects in the table at L2.08633, and the slot body reads no spell word +0xc. That this table is the Spells table and parameter 1 the Mana Cost column is Medium (R2-ENGINE-2256).

In RU, the bodies read of a Stone Curse cast from a staff (cast routine, point apply, Stone Curse arm, common suffix) call no award slot: the point apply's +0x70 call needs caster +0x68 = 0. The callees listed in the card are unread, and the census attributes calls to the nearest prologue, so the whole path is Medium (R2-ENGINE-2257, amending R2-ENGINE-487).

In RU, a kill pays the killer trunc(0.5 x V), where V is the victim's stored value +0x1c. For a human, Human slot +0x5c stores V = trunc(0.01 x the sum of the five school experiences). Template load, the item routines and item use call that slot; the award, a skill raise and recompute do not in the RU bodies read (Medium for completeness). Experience gained since the last call therefore does not count in V in those bodies (R2-ENGINE-2258, amending R2-ENGINE-480).

In RU, the item cast takes one unit of the bag item at the message's bag position. The arm that takes the bag item reads no item class; whether the client sends the message for an item without a castSpell first effect is unread. It casts only when the item's first Effect has tag 0x29 (castSpell). An empty Effect list or another first tag ends the arm after the take; no code in the arm puts the item back (Medium that it is lost). On the cell path, a spell whose row parameter 4 is not 2 returns the item to the bag (R2-ENGINE-2259, amending R2-ENGINE-405).

Item use reads no charge count. A potion Effect with flags 0 becomes singleuse (8). An Effect with neither bit 1 nor bit 2 in its flags, such as singleuse or charges alone, fails the entry test of attach and starts directly, once. A health Effect raises health up to the maximum, and a mana Effect raises mana up to the maximum. A drinker at health 0 or below gets the item back unchanged. No installed MagicItems or Spells row uses the charges keyword (R2-ENGINE-2260, amending R2-ENGINE-1831).

Such an Effect starts without a record, so a repeat does not renew it. Its stat delta adds again: attribute words cap at 100, and modifier bytes add unless the singleuse flag is set. No maximum is taken and the Effect is never linked, so no timer ends it; whether recompute (slot +0x58, unread) drops the added value is Medium, and no installed row reaches the case. The same-ID renewal applies only to Effects that pass the entry test (R2-ENGINE-2261, amending R2-ENGINE-1164).

Potion Medium Mana holds mana=+30 and Potion Big Mana holds mana=+100; Potion Big Healing holds health=+100. A living fighter with a mana maximum gains up to the potion's amount, capped at the maximum. Neither item use nor the mana arm tests the caster's class; the Human slot +0x40 gate of R2-ENGINE-1831 tests the mage bit only for Armor, Shield and Weapon items, and that a potion passes it is Medium (R2-ENGINE-2262, amending R2-ENGINE-1695).

## Teleport scroll in melee (additions)

In EN the item-cast arm parks a scroll's spell at unit `+0x44` and the scroll at `+0x68`; on the cell form the group method `L2.04337` gives every listed unit that holds a parked spell the order 0xe setter and every other listed unit the stand-down `L2.03312`, then clears `+0x44` (R2-ENGINE-2952). The relocation `L2.03593` that the Teleport arm calls ends, after a passed cell test, with the stand-down `L2.03312`: order 0xc at the new cell and pending kind 0; a refused cell leaves the unit untouched (R2-ENGINE-2953). So a mage in melee that uses a Teleport scroll at a cell loses its attack order at the use (order 0xe, pending kind 0) and stands with order 0xc after the arrival; command `+0xc` keeps the hostile; no body read re-arms the attack order, and a unit at order 0xc can still take a hostile through the idle planner (R2-ENGINE-1078, R2-ENGINE-1018, R2-ENGINE-1120), so whether the mage strikes again without a new order is Unknown (Medium) (R2-ENGINE-2954).

## Divergence answers: hire placement, thresholds, raised unit (additions)

- A unit raised by Animate Dead: the arm tail stores no timer, caster field or summon key (the calls are unread); the Unit class award slots +0x68 and +0x6c return at once, so a creature's kill of it pays no experience (Medium); of 27 calls through [reg+0x64], 3 are classified; the victory transition detaches it by class (older claims) (R2-ENGINE-3709).

- The two type-54 effects of a Teleport release take keys k and k + 1 of client +0xa24 in the 17-bucket effect map; the render draws all effects in bucket order, each chain newest first, after the grid +0x8c units, so, for a person of vtable L2.03340 in state below 2, they are drawn over it (Medium: slot +0x38 call unread, hero's vtable unread) (R2-ENGINE-3712).

- The cast message 0x86 carries the caster id (type 0x8b with its cell in place of the id when the caster has class word 0), the spell ID 2n+8, the target id and the delay, and no power; a computer mage draws among the book slots 1..28 that its mana pays, with flag +0xa clear (uniform at divisor 0x8000, Medium) (R2-ENGINE-3714).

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

Second-game saves set 3 (EN, RU): the held marks are no REG keys, and they return after a mission LOAD all the same. LOAD clears unit `+0x18`, so the entry sends
0x88 for each held Effect and the client starts its mark anew (R2-ENGINE-5347, amending R2-SESSION-274). An EN run shows the Shield ring 7 to 8 s after three LOADs (R2-ENGINE-5347).

Second-game saves set 2 (EN): at a mission LOAD the View X/Y stores come first; opening the book or the inventory after them can only lower Y to its
bound, and the draw adds the scroll steps (R2-ENGINE-5283, amending R2-ENGINE-667). Only saves of application mode 2 have a REG tail
(R2-ENGINE-5288).

- Second game: a hosting client (EN; Medium for the RU record) reads its own character file with no length compare: past 65,538 bytes it overwrites a text array, past 66,082 the connection object; in play the EN server then ends by a fault (R2-ENGINE-5612, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).
- Second game: no direct branch or stored address in the RU server reaches its own-file loader (that it never runs is Medium); a hero comes in the join record, and a bad one is refused with code 5 (R2-ENGINE-5620, High / Medium, amending R2-SESSION-775 and R2-ENGINE-2631).

Sfx 500 + ID of state 8 is played at the unit's live position (R2-ENGINE-5711, High / Medium).
A cell effect of ID 51 finds no picture type and plays no sound in the creation arm; only ID 23 is excepted by number (R2-ENGINE-5713, High / Medium).

- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).
- Second game: the client drops a strike record while the unit's picture still runs; nothing is queued (R2-ENGINE-5776, High / Medium).
- Second game (EN): a missing needed .res, a bad .reg head or a number or list key of another type raises an exception, fatal at the start and in the game loop (its message: Medium); a missing key gives its default. In map.reg, ai.reg and scripts a bad head is caught (R2-ENGINE-6002, High / Medium, amending R2-ENGINE-921 (partially retracted)); inside a window message the library shows a box and the program goes on (R2-ENGINE-6914).

- Second game: the loader of Items.reg, Shapes.reg, Materials.reg, Buildings.reg and Spells.reg has no caller and the writer of `Data_updated.lst` jumps to its end, so no value comes from these files (R2-ENGINE-6124, High).
- Second game: at server start `BaseDir` of section `Allods Server` is read from win.ini; the `.ini` reader object is built with empty names, its eight read routines and the reader of `c:\structures.ini` have no caller (R2-ENGINE-6125, High / Medium).

- Second game: entry 0 of a unit type's `Sound` plays when the counter reaches `AttackDelay`, at the blow or shot. The volume loss is (exp(cells / 8) - 1) x 100 with the distance in both directions; (10000 - loss) / 100 is the slot priority (R2-ENGINE-6024, High / Medium, amending R2-ENGINE-446, R2-ENGINE-720).
- Second game: projectile 7, the shot of Sonic Bat and Succubus, is a lens: it enlarges what is drawn within 19 pixels, about 5 times at the middle, and copies whole pixels. Flying units are drawn after it (Medium); no spell uses it (R2-ENGINE-6031, High / Medium).
- Second game: the script tables by player, group and unit number serve only `World\Mission\scr_*.reg`, whose loader has no caller (Medium). A map's script resolves by the map's own IDs, so more than 256 groups or units meets no limit there (R2-ENGINE-6035, High / Medium, amending R2-ENGINE-2113).
- Second game: in 25 EN saves of the original the root block of the named-value store is in name order and flagged, no other parent is flagged, and the header dword +0xc is 0x11; `GameOptions` is out of name order in all 25 (R2-ENGINE-5930, High / Medium).
- Second game: in a run of the EN original Teleport is heard from the cell of arrival, for book and scroll; pan and loudness use the view at the moment the sound starts (R2-ENGINE-5931, High / Medium, amending R2-ENGINE-5711).
- Second game: in a run of the EN original the dword `L2.11694` that picks the arm of the name compare is 0 in the menu and in a mission (R2-ENGINE-5942, High).
- Second game: `dbg_grp.txt`, a registry file written as text and the error and warning boxes of the token module have no way in (Medium: direct references); "Unknown item takeoff" can only reach the log of the server-only program (EN = RU) (R2-ENGINE-6320, High / Medium).

- Second game (EN; RU box unread): a missing or foreign .reg file has its own text, but the box shows only "abnormal program termination" (Medium: no catcher above). A .reg file cut after its signature is not tested; the rest is what memory held (R2-ENGINE-6378, High / Medium, amending R2-ENGINE-6002).
- Second game (EN = RU): the .reg string reader `L2.22409` cuts a text at 2,048 bytes and then leaves no end mark; lists have no limit; a list of numbers read as bytes keeps the low byte of each. In play it reads one text (Medium) (R2-ASSET-555, High / Medium).
- Second game: the client's 144 start and exit routines of fixed objects make empty lists and texts. Only the options (+0x10, +0x18, +0x1c, +0x20, +0x34 = 1, +0x24 = 25), the sound settings (three pairs 5000 and -700, two flags 1) and "No Name" start with values. By direct calls no exit writes the registry, a file or a message; 27 indirect calls were not followed (Medium) (EN; RU bodies equal) (R2-ENGINE-6492, High / Medium).
- Second game: each frame a client object enters one of five cell grids: sack, structure, living ground unit, flier, or ground unit with state 2 or more. A sack is painted over a body on the same cell, both under living units, fliers above effects. Of one kind a cell shows one (EN) (R2-ENGINE-6460, High / Medium, amending R2-ENGINE-933).
- Second game: a lost screen surface is restored in the present, in a loop without a count and only with the focus, the ground surface once in its lock and unlock; map and working picture lie in system memory (EN) (R2-ENGINE-6463, High / Medium, amending R2-ENGINE-6002).

- Second game: files read through the archive reader are read-only: copy, new length, write and lock raise file error 5, flush and abort do nothing. No use of these was found (Medium). A loose file that cannot be opened for another reason than being absent raises the error. The end of the archive list closes loose files still open; an object for an archived entry is not in that list and cannot be read after its archive is gone (Medium) (R2-ENGINE-6551, High / Medium).
- Second game: the ground pictures are read again for each map and let go at its end (Medium). `graphics.res` holds rows 0 to 12 of the 32 a map can mark; a marked row without files ends the program, by the code's shape with a box (Medium). The lens table stays to the end of the program (R2-ENGINE-6556, High / Medium).

- Second game: in the text tables of the rules a row is numbered by its place among the lines not passed over; Materials and Shapes have room for 16 and 7 rows and a longer file runs past it; the column titles are saved in data.bin, and only those of Humans are used afterwards (R2-ASSET-620, High / Medium).
- Second game: the lists of numbers in the client part of a save (selection, groups, projectile numbers, spell shortcuts, fog) are always written as lists of 4-byte numbers, also for one number or none, so they come back as saved; an empty group is left out and read as empty (R2-ENGINE-6730, High / Medium).
- Second game: a loose file is opened without sharing and closed before its reader returns, except the current tune and a map refused for its mark, version or number of records, which stays open and shut to everybody until the program ends; a loose file held by another program counts as missing; that a refused map breaks the next map choice is Medium (R2-ENGINE-6731, High / Medium).
- Second game: the record of an order cannot be overrun by its count; a map part, a word list and an item list longer than their room (65,536, 131,072 and 32,768 bytes) reach other data of the program 2, 2 and 1 bytes further on, for the item list also the object list, the unit registry and the rules; only bytes that wait on the line are written, and no sender with such a length was found (Medium) (R2-SESSION-1035, High / Medium).
- Second game (EN; RU loaders equal) lists of unit kinds, structures and missiles have no fixed limit: a record stands at its ID, a gap holds nothing, the later of two equal IDs counts. Two readers do not test a gap (crash: Medium) (R2-ENGINE-6821, High / Medium).

- Second game: animal sounds near the view come from three groups by the cell's object: `DeadObject` and more than one phase, `DeadObject` and one phase, `FireObject` -2 without `DeadObject`. A draw over all such cells picks the group, the hour day or night. A draw can take the first sound of the next folder (1 in 7 to 1 in 11 by group and hour, never for the third group by night); the pause is 5 to 9.7 s (R2-ENGINE-6790, High).
- Second game EN: with no registry values the first start runs on values set in the program: GameSpeed 4, FormationMode 1, WimpyMode 0, AutoCasting 0x19, three volumes -700, MusicEnabled 1, picture options on. A missing value keeps its start value (R2-ENGINE-6971, High / Medium).
- Second game units.reg, objects.reg and structures.reg (the same files in EN and RU): every time list is as long as its picture list. One object, 7, names pictures past its phase number; its picture file is one of seven that the archive lacks (R2-ASSET-680, High).
- Second game (EN; RU in part) units, objects, structures: time and picture lists are read side by side to the end of the shorter; the phase number is not asked. A unit's inherited idle pictures are read from the wrong key (R2-ENGINE-7036, High).
- Second game: the pointer's step runs the music, so a missing next tune ends the program in the game loop (no outer catcher: Medium); inside a window message a box comes and the program goes on (R2-ENGINE-7146, R2-ENGINE-6914, High / Medium).
- Second game: choosing units by a digit key or a portrait gives no voice; all 13 gesture calls of the order and selection code stand behind the speaker picker (R2-ENGINE-720, High / Medium).
- Second game: `BaseDir` of win.ini is read into the server's state and used by nothing (EN; an indirect use Medium) (R2-ENGINE-6125, High / Medium).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-929, High).

- ROM2 EN registry row wrappers pass two strings and a table to L2.22009. Of the four here only L2.26020 supplies the member at +0x20. (R2-ENGINE-6124)

- ROM2 EN forces relocation by clearing the cached parent before passing the store itself as parent. (R2-ENGINE-2481)

- ROM2 EN registry cleanup: one path releases both buffers unconditionally before the exception call, another checks each pointer separately. (R2-ENGINE-7061)

- ROM2 EN three script lookups choose a bucket with the key shifted right four bits, then compare the entire key at node +8. (R2-ENGINE-6035)

Per edition 100 installed type-3 cells select five of the seven missing files outside the copied rectangle. No copied cell selects any of the seven (R2-ENGINE-5587). Other effect producers remain Unknown. (R2-ASSET-680)

## Client observations

EN Teleport message 86 skips the cast while the walking countdown is positive. At zero the attack phase gate still applies. (High, R2-ENGINE-704)


## Static findings and limits

EN, High for the record distinction. Ordinary potion counts survive, including 64. Effect records restore quantity one and skip the stored price. Tag 1 is omitted. Medium for the final loadout because worn items are equipped again. An unchanged round trip for all fields is ruled out. See R2-SESSION-671.

EN and RU setup writes remain Unknown because the installed scripts delegate to an absent executable. EN starts with GameSpeed 4, FormationMode 1, WimpyMode 0 and AutoCasting 25 when values are absent. Those defaults do not identify setup writes. Run: on a clean system, export the registry before and after the external installer that the setup script names (the file is in neither installed tree), before the first launch. See R2-ENGINE-6971.

EN, Medium assuming an attack reaches or remains on the client. A nonzero blow can sound under fog. The event has no sight gate. This network sender withholds fresh unseen state. Single player bypasses that gate. Actual audibility depends on channel availability and mixer output. See R2-ENGINE-6024.

- Second game: Ctrl+T shows a joined client a box `Traffic (IN)` with the present, mean and highest rate in bps; it changes no pointer (EN) (R2-ENGINE-7493, R2-ENGINE-1180, R2-ENGINE-1195, R2-ENGINE-4176, High).
- Second game: key E selects every unit of the player on the map, with fliers, summoned and fallen ones, and drops all else; an ally's units, the dead and those inside a shop are left out (R2-ENGINE-7517, R2-ENGINE-1180, High).

- Second game: the selected spell of a character file (section E +0x1c) is lost at a server load; the byte +0x78 of the unit's block is 0 afterwards (R2-SESSION-517, R2-ENGINE-2630, High).
- Second game: flag bit 0x40 of an item record is item +8, "just picked up"; a character file's reader drops it (R2-SESSION-516, R2-SESSION-671, R2-ENGINE-5972, High / Medium).
- Second game, seen in play: a server alone (EN) whose own character file has 70,286 bytes ends by a fault when that player joins; with 527 bytes he joins (R2-ENGINE-5612, Medium).

## Additional branch conditions

ROM2 EN L2.03128 accepts type 0 sizes 0 and 1, empties the destination and returns 1. Sizes 2 and 5 raise an exception. Both attack lists of Unit33 and Unit60 use type 0 size 1 in graphics.res. (R2-ENGINE-7640)

ROM2 EN sloped fog uses 17 fractional bits normally and 14 with the reduced table. The vertical step is signed division toward zero before clipping. It adds half a row before masking. (R2-ENGINE-5741)

ROM2 EN local play, type zero at L2.10883 sends a numbered invalid-unit loading warning. Its map line has a 10000 ms head-of-queue duration, subject to eviction and inherited elapsed time. The line is an English warning, in both programs read, that names the unit number as invalid during loading. (R2-ENGINE-2283)
- Second game, seen in play: a caster list saved empty was empty after the LOAD, and the standing towers did not cast (one run) (R2-ENGINE-2565, Medium).
- Second game, seen in play: the LOAD of a caster list calls the append once per saved element, 26 of 26 (R2-ENGINE-4201, High / Medium).

## ROM2 mission rules

- Normal walking samples the move series by distance divided by 16. One straight cell from zero at speeds 24 and 27 gives 11 and 10 samples of eight distinct frames for picture 64. (R2-ENGINE-7855)
- At zero table maximum a fixed building starts whole in the main pass unless map word +6 is zero and Indestructible is clear. Only SHALLOW type 120 in both editions and Forbland type 133 in RU meet both tests on installed maps. (R2-ENGINE-7858)
- A fixed building presents the first cell centre for facing. A moving weapon picture counts raw distance in units of 200 and follows the resolved tile rectangle centre. (R2-ENGINE-7864)

## Structure and shot pictures

An intact animated building starts at phase 1 for IDs 12 and 13 and 0 otherwise. Its own visible ticks advance it. The ground offset samples the footprint centre with horizontal then vertical signed difference truncation. Shot direction uses 16 codes with absolute slope boundaries 1/4, 3/4, 4/3 and 4. Equal points give code 4 (R2-ENGINE-5402, R2-ENGINE-7880, R2-ENGINE-931).

## Fresh entry through town

Fresh entry skips saved panel flags. The pack can stay open and a shop or inn closes the mission book. Continuity assumes no other child changes. The initial camera request subtracts half the current span from the hero cell and clamps first to 8 below and then to extent minus span minus 8 above (R2-ENGINE-670, R2-ENGINE-7881).
