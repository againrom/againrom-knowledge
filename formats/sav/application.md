# SAV label and application state

[Format reference](format.md) · [Campaign](campaign.md) · [REG encoding](../reg/format.md)

## Physical tail

Let `bodyEnd=16+blobBytes`, the first file byte after the compressed blob.
The tail is uncompressed and has three consecutive parts.

| File range | Contents | Endpoint rule |
|---|---|---|
| `[bodyEnd,bodyEnd+0x100)` | Label buffer | Exactly 256 bytes |
| `[bodyEnd+0x100,storeEnd)` | `&YA1` inline key/value store | `storeEnd=bodyEnd+0x100+0x18+32*R+4+poolLen` |
| `[storeEnd,EOF)` | Campaign record | Counted [campaign grammar](campaign.md#wire-programme) |

`R` is the store's record count. REG header, kind bits, records and pool
encoding apply directly; state entries have no CArchive tags. — SAV-EXT-009,
SAV-EMB-004 (its run-to-EOF extent clause is partially retracted by
SAV-TAILEXT-062), SAV-TAILEXT-062, SAV-CAMPTAIL-070, REG-FMT-017, REG-099

The label region, the state store and the campaign record are appended by the frontend driver through a second open of the save name after the document writer has closed it (`SAV-1628`, amended). That second open is not tested (`SAV-2201`).

Both located save dialogs read the label's fixed buffer, but the
selection-to-writer path passes only the NUL-terminated string. Bytes after
the first NUL can be stale destination-buffer residue on fresh SAVE; they
have no source-preservation guarantee. — SAV-LABELTAIL-236

At the one SAVE dialog construction site read, label buffer offset 0 is
explicitly reset to an empty string before construction; whether every
construction path does this was not enumerated. — SAV-SAVELABEL-1016

The SAVE dialog's in-memory staging area for this buffer is twice the
on-disk buffer's width; only the first half reaches disk, matching the
256-byte label in the physical tail above. — SAV-SAVELABEL-1017

A lawful save in the preserved owner corpus carries a byte above 0x7F as
live, pre-terminator label content; a reader must not assume the label
buffer holds only printable ASCII. — SAV-SAVELABEL-1018

## State roots and production

The baseline world producer has nine roots:
`Character`, `CurrentState`, `Fog`, `GameOptions`, `Inventory`, `Objects`,
`Projectiles`, `SpellBook`, `View`. It can additionally emit live
`Objects/Group0` through `Group9` and decimal top-level `Prj<id>` roots.
City/no-world records omit Fog and Projectiles on the located producer route.
Record/leaf counts therefore depend on state, not on one fixed schema count.
— SAV-EMB-004 (extent clause partially retracted; key names stand),
SAV-TAILEXT-062, SAV-PROJSTORE-428, SAV-915

The application consumers load stack-local registries, then read the campaign
from the same file, consume named state and destroy the registry. The longer
consumer additionally restores Fog and Projectiles. They do not enumerate
all unknown entries. Ordinary SAVE builds a fresh empty registry from current
application/UI/world values and writes it before the campaign; it does not
pass the loaded registry through. — SAV-914, SAV-915

Bytes of a leaf's 16-byte record name after its NUL are stale heap bytes, not data (Medium): the setter writes the name and
one NUL, and leaf records are copied whole when the table is rebuilt. Before the write the root's records are sorted by
unsigned name bytes and flagged `10`. Nested lists of leaves keep the order in which their keys were set (Medium); a rebuild
of a mixed list puts leaves before subdirectories. — SAV-1776

`Objects/Selection` is an int32 array (kind 6) of view-object ids. Its only
writer lists the objects whose `+7c` is nonzero, the flag the producer tests;
it runs only in the state the mission consumer also requires. The town consumer
calls the object's `vt+0x14` with 1 for each listed id at LOAD. That slot
stores its argument at `+7c`, so the list is the selection. The mission consumer reads the list only on resume, so
a mission started from the town ignores it. A town document from the install
holds `[1]`. — SAV-1360, SAV-1822

In one EN run the selection after LOAD was the saved one, from the town and from the mission menu, whatever was
selected before (SESS-310, Medium).

## SpellBook state

| Key | Wire kind / bytes | Meaning / runtime source |
|---|---|---|
| `SpellBook/Shortcuts` | Kind 6, 16-byte integer array | Four signed zero-based spell indices, F5/F6/F7/F8; controller `+64,+68,+6c,+70` |
| `SpellBook/Pressed` | Integer | Current spell, controller `+60` |
| `SpellBook/IsOpen` | Integer | Visibility |

The controller is reached through campaign `+ec`. Shortcut `-1` is unbound.
Restore copies four dwords without checking array count or individual indices.
Missing/empty returns can reach a null read; arrays shorter than four elements
do not cover the four reads. The canonical writer supplies exactly 16 bytes.
A fifth element covers the reads but is not the canonical writer shape.
— SAV-ORIGFAULT-335, AI-QUICKSAVE-281, SAV-916

The shortcut wire meanings are established. Original reload of populated
bindings and later malformed-index behavior remain Unknown; restore has no
local per-index check. — AI-QUICKSAVE-281, SAV-916. After LOAD the pressed spell is armed again: the first target click casts it.

The save arm of the writer has 36 setter call sites in a fixed order:
`CurrentState/InBattle`, `Character/Name`, six `GameOptions` entries, `View/X`
and `View/Y`, the three `SpellBook` entries, `Objects/Selection`,
`Objects/Group<n>`, `Inventory/IsOpen`, `Projectiles/FreeIndex`, sixteen
`Prj<id>` scalars, `Projectiles/IDs`, `Fog/FirstState` and `Fog/Data`. The
last 20 sites (`Projectiles/FreeIndex` to `Fog/Data`) run only when the low bit
of `CurrentState/InBattle` is nonzero, so the roots `Projectiles` and `Fog`
exist only then (SAV-1301).
`SpellBook/Shortcuts` is the four controller dwords `+64..+70`; each
`Objects/Group<n>` (n = 0 to 9) is written only when its list is nonempty.
The writer emits no group of nine shortcut records and no record that binds an
item; whether an object listed in `Objects/Selection` or `Objects/Group<n>`
can be an item is Unknown. — SAV-1437, SAV-1438, SAV-1301

A group digit lives through a won mission, the town and a town save: the clean-up keeps the drawables of the player's own living units and does not write
their digit `+0x80`, and both LOADs store it from the lists. The next mission finds the unit by its id; in a run the hero and a companion kept theirs (Medium for others). A lost mission, the main
menu and a LOAD delete every drawable. — SAV-1975

The other leaves of the save arm take current values at SAVE; none is an
immediate: each is read from a live field or a predicate at SAVE (the fields
may have been set from the loaded file earlier, AI-720). The writer runs only when campaign
`+6bc` is 2. `view` is the object at campaign `+d0` (the map view in a map
session; which object it is in a town save was not read).

| Key | Source |
|---|---|
| `Character/Name` | Campaign `+430` name string |
| `GameOptions/Wimpy` | `view+a9c` |
| `GameOptions/ShowHP` | `view+aa0` |
| `GameOptions/FlyingHP` | `view+aa4` |
| `GameOptions/Formation` | `view+a98` |
| `GameOptions/Speed` | Campaign `+3f4`, speed index 0..8 |
| `GameOptions/ShowTimeFlow` | Global dword `L06260` |
| `View/X`, `View/Y` | `view+5c`, `view+60`, the view's origin column and row |
| `SpellBook/IsOpen` | 1 when the view (or `session+f0` when `session+3dc & 2`) has child 3, else 0 |
| `Inventory/IsOpen` | 1 when the view has child 2, else 0 |

That children 2 and 3 are the pack and book panels is Medium. — SAV-1470

## LOAD destinations of the scalar keys

The scalar option, View and Pressed keys are read with the destination field's
current value as the third argument and the result is stored back. The panel
keys take a constant default (0, or the zero register on the town route), Name
takes the literal `No name`, and InBattle takes 1. The table names the store; T
is the town consumer, M the mission consumer's region `L08119..L19481`, read
for the flag-1 call. The branch at `L16816..L13473` that `SAV-1360` names and
the call with flag 0 were not read, so whether every M store runs on both calls
is Unknown.

| Key | LOAD store | Routes (M: flag-1 call) |
|---|---|---|
| `Character/Name` | Campaign `+430`, limit 32 bytes, byte `+44f` then set to 0 | T (M not read) |
| `GameOptions/Wimpy`, `ShowHP`, `FlyingHP`, `Formation` | `view+a9c`, `+aa0`, `+aa4`, `+a98` | T, M |
| `GameOptions/Speed` | Campaign `+3f4`, no clamp at the store | T, M |
| `GameOptions/ShowTimeFlow` | Global dword `L06260` | T, M |
| `View/X`, `View/Y` | `view+5c`, `view+60` | T, M |
| `SpellBook/Pressed` | Controller `+60` | T, M |
| `SpellBook/IsOpen` | T: read and discarded. M: compared with the writer's predicate; a mismatch calls the add or the remove routine | T, M |
| `Inventory/IsOpen` | M only, same compare-and-call shape | M |
| `Objects/Group0..9` | M: group number n stored at `+80` of each listed object found in the view hash; a missing id is skipped | M |

These keys round-trip to the field the writer reads. The getter result for
Speed is stored straight into campaign `+3f4` at `L19491` and `L19492` with
no clamp at the store. Whether a later call of the setter `R0559` re-applies
the `0..8` clamp to the loaded value is unread (the town window ends at
`L19480`, the mission window at `L19481`). A missing integer key returns the
destination field's value, so the field keeps it, and a key of kind 0, 4 or 6
reaches the exception-throw boundary (`REG-101`); the miss path of the string
getter for Name is unread. A nonzero saved SpellBook/IsOpen with the predicate
false calls the add routine, a zero one with the predicate true calls the
remove routine, and the same holds for Inventory/IsOpen (`AI-CURSOR-234`; its
sound-identity clause is retracted, the toggle mechanics stand).
— SAV-1485, SAV-1486, SAV-1487

## Fog

| Key | Type | Meaning |
|---|---|---|
| `Fog/FirstState` | int32 | State carried by the first run |
| `Fog/Data` | int32[] | Alternating-state run lengths over `W*H` tile words |

The serialized bit is tile-plane bit 15, explored at least once. Bit 14 is
not saved. The scan order is `index=col+row*W`; run lengths sum to `W*H`.
— SAV-FOG-061, TERR-TILE-079 (amended, superseded), ANIM-TICK-011, TERR-EDGE-024

Read sequence:

1. Construct the ALM tile plane, whose authored cells have bit 15 clear.
2. Start in `FirstState` and consume each run in row-major tile order.
3. Set bit 15 on cells in the set state and flip state at each run boundary.

Write runs where `tile[i] & 0x8000` changes, storing the first state separately.
The simulation document contains no full tile plane; the application tail
supplies explored state after terrain reconstruction. The renderer's OR of
four corner words can draw a different extent from the set cells;
that rendering extent is not established by SAV framing.
— SAV-FOG-061, TERR-FOG-087 (partially retracted), TERR-FOG-145, SAV-LOAD-057


The light-parser result is published at view `+0x80`; Fog restoration reads
its tile plane at `+0x0c`. Parse clears bit 13 only. Canonical Fog restoration
ORs bit 15 and preserves bits 13/14 already in the plane. This narrows the
parser/Fog field-ownership gap in SAV-1150 to the same field path with parse before
the Fog OR on the acquired path. A pointer replacement or another writer of view
`+0x80` through unread callbacks remains open. The wait loop hands message 6 to the landscape handler
`R0514`, which also forces a relight for the saved minute, with the
ShowTimeFlow value from before the LOAD (SAV-1809). Its bit-13 final-unmarked clause remains
Medium because messages and indirect callbacks can write later; exact marks
at LOAD completion and the first drawn frame remain Unknown. — SAV-1246, SAV-1150
For the cells of a Fire Ball that has burst the first drawn frame is known: they are black, because the server's plane bit `0x10` is saved in the cell block array and sent at the join. — SAV-2221 (High / Medium), SAV-1150

The SAVE root writes Fog from the live plane masked with `0x8000`; inside the
root no plane bit changes before the store, and its callees were not read.
For one document another program wrote, the SAVE the owner took at once after
a cold LOAD is not a copy of the loaded section: in one owner run, 372 of 372 loaded cells were kept and 34 cells on the party's sight
rim were added, read with Medium confidence as the first stamp; two SAVEs
about five seconds apart were identical. A cold LOAD of a document the original
wrote is not tested. — SAV-1307, SAV-1308

The head sub-tick, the saved Player and terrain pointers and the label
region's residue order SAVEs within one observed session. That session showed,
at Medium, the counter counting on from the loaded value, the saved objects
reallocated across one LOAD, and the label buffer keeping the previous label's
bytes past the new terminator. None of the head, label, hero-head,
Player-record or owner-reference fields read in eight documents counts LOADs or
names a process; no whole-document comparison was run. — SAV-1311

After a LOAD in a running process, the SAVE taken 4 sub-ticks later (Medium,
counted from the loaded head value, SAV-HEAD-025; later counter writers at LOAD
unread) held the same 406 cells as the cold resave: the loaded 372 plus the same 34. A mid-step
SAVE and a SAVE after loading it wrote those 406 unchanged. The plane the Fog
OR reaches is rebuilt from the map file at LOAD (Medium: no census of writers
of view `+0x80`; the dispatch to `R0514` is read in SAV-1809); on EN `150.alm` it carries no
bit 14 or 15 before the Fog OR. The files do not separate a rebuilt plane from
a kept one. — SAV-1312, SAV-1308, SAV-1246

In one EN run the light routine ran on LOAD with the Day/Night option held before it; 2.5 s later the option read as in
the save, and the game speed was that of the save (SAV-1884, High for the logged entries). At dusk the relight took the saved
minute, not the last 20-minute mark; a night save loaded with the option set to 0 in memory before it showed
daylight until the next mark (SAV-1809).

## Projectiles

The located SAVE producer emits the counter and IDs when the low bit of
`CurrentState/InBattle` is nonzero, even for an empty manager. Its zero-bit
branch bypasses both writes. One provenance-verified original town control
has explicit InBattle 0 and neither leaf; two original mission controls have
explicit InBattle 1 and counter values 28 and 29. This is a three-input result,
not a census of town saves. — SAV-1301, SAV-1299

The counter is not reset at every mission start: 8 and 288 stand at the first sub-tick of two missions (High). Both equal the
last save of the mission before (kept value: Medium); one start of mission 30 holds 0. Both original town saves lack the leaf, so a town LOAD leaves the process value (Medium); the next projectile
insertion takes it. — SAV-1756

| Key | Kind | Value source |
|---|---:|---|
| `Projectiles/FreeIndex` | 2 | Manager's u16 allocator field widened to integer |
| `Projectiles/IDs` | 6 | Every live node's u16 ID widened to a four-byte array element |

For every ID it also emits `Prj<decimal id>` with sixteen kind-2 leaves in
this order:

```text
x y z picture dir phase lastaction action actiondir actiontarget
actionx actiony actionz actionphase actionsegments actionspell
```

An empty manager still emits both leaves. No rule requires
`FreeIndex=max(ID)+1`; preserve the allocator field separately from the IDs.
— SAV-PROJSTORE-428, SAV-PROJCORP-430

The client has this one projectile store, `view+0x9d4`. The unit shot, the cast
producer and three message arms fill it, and SAVE writes it whole (Medium that no other
store exists). Four original files with a nonempty list are known besides one resave:
one with an authorship mark, three named by an older claim. In each the counter is one above the largest key.
— SAV-1845, SAV-1141, SAV-1321

The writer sources `x/y` from current projectile `+08/+0c`. It emits no
dedicated launch-point leaf from cached `+28/+2c`. A moving projectile can
therefore save a point different from its origin; SAVE does not freeze the
original cast point in a second field. Native in-flight SAVE/LOAD and
post-load cache restoration remain unobserved. — MAGIC-267
The first picture after LOAD shows neither path nor light of a bolt in flight; the first step draws a new random path. (MAGIC-267)

The ordinary Prj constructor/LOAD path initializes empty arrays at projectile
+0xa8, +0xc8, +0x110, +0x124 and +0x138. The sixteen scalar leaves do not
restore their data or counts. LOAD separately rebinds view, registry, ID and
map node, then derives cell/screen/terrain-height fields from zero cached
+0x28/+0x2c; the projectile size slots both return 1. The local path leaves
the owned-child count +0xd0 zero, so its destructor's child-dispatch loop
does not run before a later writer changes that count. Native frame order
and subsequent writers remain Unknown. — SAV-1202, SAV-1291, ANIM-177

A missing leaf keeps the constructed value. That is 0 for 14 of the 16 leaves; picture `+0x20` and target id `+0x86` keep leftover memory.
A leaf of the wrong type raises an exception. — SAV-1939 (High)

A Teleport cast stores two picture-60 `Prj` records whose actionphase and
actionsegments advance with the head sub-tick while x/y stay fixed. The save
holds no client drawable state of the caster and no Teleport effect record
(Medium). — SAV-1255, SAV-1257

The reached mission consumer is less restrictive than the producer. Missing FreeIndex defaults to 0;
missing IDs leaves the constructed vector empty. Kind 6 yields `size/4`
elements, taking each low u16; kind 2 has a one-element compatibility arm.
Other kinds reach the typed-getter error. Each listed ID causes allocation,
sixteen defaulted leaf reads, terrain/world/ID binding, insertion and a
post-load helper. The tree is producer-complete but not loader-mandatory.
— SAV-PROJLOAD-429

SAVE writes `action` and `actiondir` as sign-extended bytes and `actiontarget`
as a zero-extended u16; the other thirteen leaves are dwords. LOAD stores the
low byte or word back. LOAD builds one record per IDs element. A repeated ID
finds the existing map node, and LOAD stores the new record over that node's
value without freeing the earlier record. — SAV-1322

The client state arm's one `R0614` call is skipped while client world
`+0x80` is 0, which holds through the mission LOAD pump. A drawable it builds
there may keep an underived centre `+0x58/+0x5c` until the next view rebuild
(Medium): eight callers of `R0614`, two constructor callees and the
allocator were not read, and no store census was made. The projectile driver
copies the target's centre into its aim when segments are nonzero, the action
byte is 1, the target ID is nonzero and the ID is found; a miss keeps the aim.
The native order of the pump, the first frame and the first driver call is
Unknown. — SAV-1323

`game9609.sav`, an owner LOAD input written by another program, carries the
original `game0018.sav`'s projectile store, head and effect records unchanged
and resets runtime fields of 49 actor records. Its one record, Prj266
(picture 10, target 157, 3 segments left, aim at the target's cell centre),
sits beside a pending SpellTransport with counter 4. The original's SAVE after
loading it, at head `world+0x04` 3761 against 3452, holds FreeIndex 284, one
record Prj283 (picture 1, target 131) and no effect record; 17 IDs were taken
after LOAD (Medium). No stored field names a map corner. — SAV-1321, SAV-1324

In the original EN, each of three LOADs of `game9609.sav` starts with Prj266 alone in
the client projectile map and one SpellTransport in the effect list. Prj266
reaches target 157 in three driver steps and ends at sub-tick 3457. The record
that moves to map point (0, 0) is Prj267; that it is the flight seen on screen
is an inference (Medium), as no screenshot was matched to record positions. It
is built at sub-tick 3462 with target 0 and aim (0, 0, 0) and steps 167 times
to (0, 0). Its cast was read at sub-tick 3453 in LOAD 4 with the caster's
target `+0x5c` null; the send carried target 0 in LOADs 2 and 4. The input has no
target reference for that caster. LOAD turns the saved key into the object it names, or into 0, and no step of the cast tests
the target for 0, so the missing reference alone causes the null (High). LOADs of the original resave and of `game0018.sav` build no
such record. — SAV-1364, SAV-1365, SAV-1366, MAGIC-424
The original shows the stray shot of that file too: it flies 25 pixels a step toward the upper left corner and leaves the view. The cast was not aimed at a unit that had gone. (SAV-1365)

The reached mission consumer stores the low u16 of FreeIndex into the live counter before it builds
the records, and SAVE writes that counter back, so a round trip keeps it and
the next shot takes ID FreeIndex. The former unqualified LOAD/round-trip scope
is partially retracted; the reached-arm instructions stand. — SAV-1191, SAV-1300

The LOAD wrapper selects its route from `CurrentState/InBattle`, with default
1. Zero calls the town consumer; nonzero calls the mission loader with flag 1.
The mission loader separately requires campaign state 2 and a nonzero flag
before the counter arm. The original town control takes the zero route, so its
absent FreeIndex does not execute the counter arm's default-zero assignment.
The wrapper predicate does not use another Projectiles leaf. A different leaf
therefore cannot by its presence select the counter route. — SAV-1300, SAV-1299

The counter's other writers are the client-world constructor (0) and six
record insertions (old + 1, wrapping at 65536). No found writer resets it at
a mission entry or a collect-all clear; the client-world constructor is
reached only from one virtual method.
— SAV-1189, SAV-1190

Four searches over the whole `.text` decode, by any-base operand, derived
base, callee and bulk write, find no other writer; 1,909 bulk-write sites
with an unresolved destination or length remain unsearched. — SAV-1200

The client world is built once, from the application object's InitInstance
slot. The mission loader's two non-LOAD callers pass flag 0, which skips the
FreeIndex arm; the named mission LOAD path passes 1. Within the found writers
the counter is therefore 0 once per process and its replacement is the reached
mission counter consumer. This is Medium. The town route bypasses that consumer;
the counter's value after the whole town LOAD remains Unknown because transitive
calls and the unresolved writer population are not excluded. A native watch
across town LOAD and the next allocation would settle retention or another
writer. — SAV-1201, SAV-1300

The sixteen leaves are the whole saved record. The projectile trail, which the
driver fills for pictures 10 and 12, is not saved and starts empty after LOAD. The start point is not saved
either: `x/y` is the current point. A dead shooter's pending damage is not part
of the projectile and is never applied; the record itself keeps flying. —
SAV-1193, SAV-1192, SAV-1133
The first frames after LOAD show neither the shot nor its trail; both return with the first step (Medium). (SAV-1193)

## Unknown entries and extension survival

The raw registry loader copies framed records/pool bytes without name
validation. With correct ordering, noncolliding unrelated names do not alter
the selected known lookups. Flag bit 4 selects case-sensitive bsearch; without
it the 15-byte linear comparison folds ASCII case under the no-locale condition.
Duplicates, false sorted flags and incompatible kinds can change lookup.
— REG-099, REG-100, REG-101

A raw-registry write can preserve unrelated entries. Ordinary application
SAVE reconstructs its registry from named/live producers; loss of entries
that no producer requests is a Medium-confidence persistence inference.
A complete ordinary native LOAD/SAVE cycle and hidden helper effects remain
Unknown. — REG-102, SAV-914, SAV-915

| Candidate extension location | Located original read/write behavior |
|---|---|
| Label after first NUL | Read as buffer, forwarded as string; fresh buffer residue has no source provenance |
| After campaign endpoint | Located loaders perform no further read/EOF check; fresh writer truncates and has no suffix-copy path |
| Decoded alignment byte | Zero/one byte selected by parity; no source-pad copy |

The located paths supply no general preservation contract for extension data
in these three locations. Other load/save routes, ignored fields, internal
raw residue, runtime serializers and multiplayer shapes remain unspecified.
— SAV-LABELTAIL-236, SAV-PHYSUFFIX-237, SAV-DECPAD-238, SAV-EXTSURV-239

On a mission LOAD the program joins under the name `Self` and then overwrites it in the frame with the save's `Character`/`Name`, or
"No name" when the key is missing. — UNIT-686

## View fields of a town file (first game)

One map-view object serves the whole process. A town SAVE therefore writes the cell, the four display options and the pack state that the last mission left. Entering the shop or the inn closes the book. (SAV-1952, SAV-1470, High / Medium)

A LOAD posts the formation and retreat commands from the view's fields, and the autohealing command from the global `[L06258]`, which the save does not hold, before it reads the file's `GameOptions`. After a LOAD the three party commands come from the values the process already holds, not from the file. The file's values reach the view, not the commands. (MENU-484, High / Medium, amended: MENU-693)
After LOAD the units use the retreat level of before the LOAD, while Game Options shows the file's, until OK is pressed. (MENU-484)

## Readings of routines without a claim (first game)

- First game: a damaged `Data.bin` is closed, and the next start reads it again over the tables. A save is closed before its world is built, so a failed build leaves no save file open (DAT-104, High / Medium).

## Dialogs, pages and settings of the client, unread routines (first game)

- First game: options are read from the registry at the start and not tested. A number outside its button group marks no row, and Ok stores it again. Play takes a wrong retreat value as 0, a wrong formation as 1, an autohealing value of 3 to 100 as that per cent of mana, and keeps the old value for any other (MENU-693, High / Medium, amending MENU-484).
- First game: Load opens the chosen save by name only after the mission in play is torn down. A file gone, or without the save mark or with an old version, loads nothing and the mission is lost (what is seen: Medium). Save keeps the free number found at its opening and empties a file that has got this number since (SAV-2113, High / Medium).

## ROM1 program paths

Town LOAD opens neither the pack nor the book before the first input (Medium: indirect calls). The
routines that open them are called from input, from the mode setter and from the mission start; town
LOAD takes none of these. After L19480 it updates selection and timer, asks for the stock and
posts 0x42e. (SAV-1486)
