# Buildings, interaction and cell casters

## Building-associated type9 object

`UNIT-T9CTOR-110` describes the selected VirtualCaster construction. The
0x44-byte object has vtable L09291, a distinct Position at+10 and a6-byte
payload at+40. The caller copies the building Position and owner, writes
caster+3c from the low byte of the unlinked record tag, and writes payload0..3
from low8(spellRaw), byte2(spellRaw), low8(X), low8(Y). It appends the object
to the collection at builder.this+24 pointee+10. Neither authored A nor a
continuing building object pointer is stored by this construction chain.

Payload constructorL12555 supplies no initializer. Payload4..5 retain
allocation contents through this caller; no zero default or tail-coordinate
meaning is established there. This differs from the fully assigned cell-entry
payload described below. Later writers and native allocator contents remain
Unknown.

`UNIT-T9LIFE-111` supplies a local deletion relation. A nonnull candidate at
L12560 receives virtual+4(1) after the unlink helper, whose return is ignored.
On this caster table the call reaches its destructor, releases payload and
Position, zeroes their pointers and can delete the object allocation. The
selected caster virtual+14/+18 methods are empty; they establish no activation.

The session publishes global L05906 to+14 and+68; its cleanup reaches member+10.
The Building damage resolver has the conditional position-key cleanup already
bounded by `UNIT-STRUCTSTOP-066`. The builder's collection pointer is that global
instance (SAV-1429), and the first list consumer is the AI pass below. Actual unlink,
native callback/removal order remain Unknown. A LOAD builds no caster and leaves the list
empty; the type-9 builder runs only on a map start (UNIT-615; seen in two EN runs). A class serializer's presence is not a SAV parent.
The caster's constructor has two rel32 callers and its vtable two stores; no
routine read ticks it or calls a slot of it (Medium; SAV-1458 (partially retracted)). The AI pass
`R1139` walks the list, picks a target within the caster's range byte of its
payload cell X, Y and casts at it from that cell, not from the Building. The
list is the one reference to a caster found: the Building, the actor built for the
cast and its effect hold none (Medium; SAV-1860). A hit whose damage less 5 reaches the
structure's health releases all its casters; health 0 stored by a script leaves them
casting. No other end and no later writer of the casters' owner, that of the map start,
was found (both Medium; UNIT-616).

The sight gate of a structure reads the tile words at the four corners of each
cell of the lowest `FullHeight` rows, bottom row included, column by column.
0xc000 ends a column as seen, 0x8000 marks it explored, and the last column that
is not black decides. — UNIT-579

[Reference](format.md)

## Clickable structures

AI-STRUCTUSE-306 schedules approach before the local use action. In that action,
selectors 28/29 toggle word+42 between zero and one, treating every nonzero
input as the zero-producing arm (UNIT-STRUCTUSE-090). Notification uses the
same client projection boundary as UNIT-STRUCTCONT-078.

Selectors15/16 spend one positive word+42 charge and construct, respectively,
Potion Big Healing or Potion Big Mana. For Human receivers the item goes
through the ordinary potion-use virtual before any unconsumed item is returned
to the container (UNIT-STRUCTUSE-091). ITEM-USE-113 and MAGIC-CONSUME-142 give
the existing application and clamped +100 effects. A full stat does not prevent
charge consumption. A Unit receiver takes the same item use and returns an unconsumed item to
its container too; the potion stays in an inventory only when the receiver's health is at or
below 0 (ITEM-257). UNIT-STRUCTZERO-080 describes the separate local recharge
callback. It runs once per full tick for each Building and adds a charge when the
server's full-tick counter is a multiple of 60 (the charge is the word that holds hit points on other Buildings): one charge per 960 sub-ticks, all fountains
at the same moment. The counter is saved, so the phase survives a LOAD (UNIT-558).

The action performs nearby-object lookups rather than using the retained order
pointer for the effect. Ambiguous neighbors, non-Human receivers, complete
scheduling and original-runtime completion remain outside these local claims.


### Building subclass slots

Tavern, Shop and Outpost add their own dwords in Serialize; Shop and Outpost have their own tick; Outpost alone returns 1
from slot `+0x38`. The other slots read are shared with the base class. — UNIT-376

The destructor returns the id, removes the Building from the records of its
footprint cells when the map object still exists, and ends with the base
destructor. Shutdown deletes the map object first, so there the cell step is skipped. — UNIT-560

## Scope and interaction

### Physical orders against a Building

The received object-target attack route can resolve a Building id and retain its pointer
through the shared order and approach machine; there is no separate structure action in
the read route. The scorer, caster alternatives and normal approach predicates still
apply. Successful eligibility of every structure class is not established
(`UNIT-STRUCTORDER-062`).

An attack order on a Building by a mage whose weapon carries a Spell is not refused by the guard: reach above 1 reads matrix row 0, which has no zero, and the Building's `vt+0x20` is 0. Fire Arrow and Lightning then take max(B+r-5, 0) hit points with r drawn from 0..S; 11 of the 22 Fire Arrow cells of the Humans table with the mage bit can take 0 (the Generator table holds 4 more, 2 with minimum 0) (Medium, `MAGIC-617`).

In a run of the EN original, at one Tower with one hero, with attack armed the cursor on the Tower was the attack
cursor, a main-view click built the move order and the hero stood beside the Tower (High / Medium, `AI-1232`), and two
minimap clicks built no order (Medium, `AI-1233`). No attack order on a Building was received and the weapon Spell did
not strike the Tower, whose `+0x42` stayed 30000; group and script orders and other Buildings were not tried (Medium,
`MAGIC-622`). The weapon wrapper counted 3 releases elsewhere, and the mana word read 145 before and after
(`MAGIC-622`).

The base Building vtable returns token size 1, independently of its registered rectangle.
Approach checks facing and edge distance, while application uses the separately rounded
strike distance. Start computes range-dependent delay without rejecting range; application
does reject it (`UNIT-STRUCTREACH-063`).

For live combat block `A=attacker+0xa6`, Building damage is zero when the block is null,
maximum HP is zero, or `u8(A+0x14)==0`. Otherwise it is
`max(u8(A+0x13) + U[0,u8(A+0x14)] - 5, 0)`. Ordinary physical damage, to-hit, defence,
absorption and elemental-kind selection are not read by this resolver. Consequently an
accepted physical attack need not damage a structure (`UNIT-STRUCTDAMAGE-064`).

Both short- and long-reach physical presentation remain in the actor's countdown, with
distance extra at start. Physical application subtracts from word HP without a zero clamp;
the separate effect consumer clamps to zero. Retained unredirected orders inherit the
shared two boundary ticks as well as charge/recovery and their modifiers
(`UNIT-STRUCTDELIVERY-065`).

Target HP zero does not cancel the named strike. The resolver cleans
up matching caster entries. Mission LOAD can bind both attack references
(UNIT-649). The time of actual removal and obstruction release remain Unknown
(`UNIT-STRUCTSTOP-066`).

The reached notification builds a Building state message (`0x82`) containing HP,
not a death-specific message. Its admitted client arm updates drawable HP; neither
local arm branches on HP sign. Packet virtuals, send and flush descendants remain
an unresolved execution boundary (`UNIT-STRUCTCONT-078`).

A separate `+0x14` callback increments HP for selector byte 15 or 16 when the
session counter is divisible by 60 and `0 <= HP < maximum`. Zero is admitted;
negative HP is not. The structure walker calls it for every element of the Building list
at sub-tick phase 12 (`UNIT-STRUCTZERO-080`, `UNIT-558`). A retained cell reference and mask keep the same lookup
and movement interpretation regardless of HP (`UNIT-STRUCTNEXT-079`). The bounded
caller search does not establish whether those inputs survive an actual lethal
application; synchronous/deferred removal and permanent registration remain
alternatives (`UNIT-STRUCTBOUND-081`).

| | owner |
|---|---|
| the `Data.bin` file, its grammar and its schema law | [`formats/databin`](../databin/format.md) |
| the **human** arm — chargen, the derive `R0280`, the damage resolver | [`claims/hero.md`](../../claims/hero.md) |
| the client drawable's frame, phases and corpse stage | [`formats/anim`](../anim/format.md) |
| movement, pathing, tick order | [`formats/move`](../move/format.md) |
| **this file** — everything between a Units row and a monster that can hit you | — |


## Multi-cell Building area targets

The simulation object is Building, not the interface CStructure (`UNIT-CLASS-023`). Its presence
mask registers the same pointer in multiple cell records, in y-then-x order. A collision can leave
an attached prefix; the geometry alone is not the accepted-cell set (`UNIT-STRUCTCELL-070`).

Ring and blast visit cell slots, not unique objects. The ordinary cloud pulse omits the Building
slot. For a direct-damage inner effect, each successful lookup can therefore reach a fresh HP
application (`UNIT-AREAVISIT-071`, `UNIT-AREADIRECT-072`). Building's token-size getter returns 1,
so fireball's size-squared divide does not normalize its rectangle. Direct effect application
clamps negative post-subtraction HP to zero and does not reject current HP zero
(`UNIT-AREAHP-073`).

Destructor cleanup walks the mask again, not the accepted prefix, and clears a found `+0xc`
without an identity check. HP-to-destructor timing, live partial-registration teardown and alias
lifetime across real damage calls remain Unknown (`UNIT-STRUCTDETACH-074`). Installed EN/RU
payload and replay populations are explicitly separate (`UNIT-AREAPOP-075`).


## Mission-10 cell-entry caster

`UNIT-M10CELL-054` identifies the two original authored cells, (22,64) and
(21,63), with spell 13 and power 1. They contain source coordinates, not tower
references. Their type-9 source binding is in the ALM format page.

`UNIT-M10ENTRY-055` establishes the admission event: the square-footprint
attachment loop calls the cell helper for each cell. Movement domains 1/2 can
cast from an existing record with spell byte neither zero nor 26; domain 3
does not. The cast request precedes the occupied-ground-slot rejection. The
indexed spell predicate returns literal 1 in this image, so the target is the
entering actor, not the fallback current-cell target. This local arm checks no
allegiance, range, visibility or tower state.

The helper creates a runtime-id-zero actor at the source coordinate, with
Mind=30, skill[Sphere]=power, charge/recovery=1, order 13 and the entering actor
as target. It follows the ordinary spell-13 damage and direct-client effect
routes (`UNIT-M10CAST-056`). The visual flight value 5 is not a repeat timer.

The cell tail is not consumed or time-gated by admission. Another qualifying
attachment attempt may create another caster; standing still is not itself
this event. Zero spell disables this arm and 26 selects another operation.
The persisted cell tail and transient casting actor have different save
lifetimes. No tower-health dependency is present in this local path, but
post-destruction cleanup elsewhere and mission-10 runtime/save-load outcomes
remain Unknown (`UNIT-M10LIFE-057`).

## Installed usable population and pool

Both installed ROM1 registries mark classes 15, 16, 28, 29, 34, 35, 39, 40
and 66 usable. All except 28/29 also carry Indestructible; those two omit
the key and use default zero. Buildings parameter 3 initializes both current
word +0x42 and maximum +0x44. It is 3 for 15/16, 1 for 28/29 and 0 for
34/35/39/40/66 in both roots. These flags and values are independent.
— UNIT-153, UNIT-154, UNIT-155

Once the geometry and visibility gates admit a usable CStructure, it
contributes hit bits 0x800 and 0x20 independently of Indestructible. Classes 39
and 40 (King's Grave) never reach that test: their registry rectangle is
0,0,0,0 and the pointer box cannot intersect it (Medium). The other seven usable classes
hold non-empty rectangles, and no rectangle is derived from art or footprint
(`UNIT-523`). Cursor
interpretation keeps its existing bound; the order builder has one direct caller, and a computed or
tail-call reference to it was not searched.
— UNIT-STRUCTHIT-138 (amended), TAVERN-047

In one EN run none of seven points on two King's Graves gave a hovered id; a well and three units did (UNIT-605, High
for these points).

Non-Shop placement zero can replace current with zero; nonzero placement
leaves the table value. Shop construction shares setup but has a separate
placement cap. LOAD restores current and maximum without running setup.
The five zero-maximum classes project 1000/1000 through the structure
notification/readout route. This substitute is not their simulation pool.
Wells project current/3 and switches current/1. — UNIT-154, UNIT-155

Local fountain and switch use changes +0x42. It is serialized at decoded
Building body bytes 60..61, with maximum at 62..63, excluding archive tags.
Native use/SAVE/cold-LOAD replay and first client publication remain Unknown.
— UNIT-156

Setup copies class byte +0x40 to selector word +0x0e. Selector 66 branches
on configuration +0xb8 equal to 4. That arm calls
collection helpers and writes receiver +0x50; the other arm gates on receiver
+0x28/+0x34 and can write +0x1c and call a request routine. The value is the
connection mode: 0 serial, 1 modem, 2 IPX, 3 TCP/IP of DirectPlay, 4 the own
TCP/IP code. With 4 the action closes the player's connection, and a later
server pass takes the actors off the map and removes the Player if its byte
+0x3d is set. With any other
value the action exports the character, and the client can post string 203,
"Your character is saved." A character file is written only in network mode with
`server+0x150` = 0. No arm read writes a SAVE document; what the player sees
at the disconnect was not run (SESS-248). Classes 39/40 have no dedicated test in
the bounded local use action. If both nearby lookups resolve that Building,
the action performs no selector-specific mutation or notification. Mission
scripts, other receivers and visible native behavior remain Unknown.
— UNIT-154, UNIT-STRUCTUSE-137, AI-484, AI-485

In the use arm the path for inn kinds 43..45 and school kinds 49..51 holds no store, message, purse, item or
experience call of its own (High); the lookup helpers' effects, a nearby second receiver and mission scripts are
not excluded (Medium). — TAVERN-047, AI-485

With a Building victim the swing start runs as for a unit: an invisible attacker's id-15 counter is set to 1 at `L14864` when the Building has an owner, and left when its owner word is 0 (AI-1278, Medium).

When a Building's computed damage reaches its HP, `R0653` releases the entries of the world list `+0x10` whose Position word `+2` matches (`R1146`) before it returns, and the strike `R0563` then stores only HP minus damage at `+0x42` before its conditional notify; no other field store is in either body (`UNIT-258`, High / Medium; the release loop of `SAV-1458` (partially retracted) is read whole there).

The Building constructors have rel32 callers among the sites the census found, which lie under four load-time start routines (`TERR-240`; entries `R0128`, `R1603`, `R0067`, `R0512`); the rel32 sites of three allocating wrappers were not censused, and no play-time route was found; the wrappers occur as image dwords only in `.data` (`UNIT-259`, Medium / Unknown; it extends `TERR-240`).

## Escort end, distances, swing counter and map rows (first game)

- Structure use: order 0x24 tests no class of the target. The use arm ignores the ordered Building and takes the first of the list within 2 of the cell one left of and above the actor; only the fountain lookup measures from the actor. One use can toggle a switch and also draw on a fountain (Medium). Afterwards the command state is 0xc (UNIT-547, High / Medium).
- Amended by these: AI-STRUCTUSE-306, UNIT-STRUCTUSE-137.

## Animation phase of a structure (first game)

The client builds each structure from a server message, at mission start and after LOAD. Its phase starts at 0. The step adds 1 modulo the class's timeline
length while `+0x78` is 0 (UNIT-700, High / Medium).

## The Outpost question (first game)

- Script instant 31 sets the countdown of each Outpost of a named Group. The Group returns that many phase-12 steps plus one after its last member's teardown, once; later
  returns take 120 again (UNIT-759, High / Medium; it settles the Unknown of MISSION-113 on the store). No map among the 38 of the English install holds the instant.

- First game: an outpost's stock has no upper limit. Entries are added at the end only and none is taken out, so each return builds every entry again; when no cell is found for a unit, the rest of its entry is left out (MISSION-266, High / Medium).

- First game: a scroll with no spell effect goes by command 0x22 and is used up, for warrior and mage alike. One whose spell is not its first effect arms a cast; the server then drops the scroll and nothing is cast, seen in play for both with made scrolls (ITEM-394, High / Medium, amending MAGIC-917 and ITEM-USE-113). A scroll for units clicked on empty ground sends nothing, yet leaves the strip while the server keeps it; the next drag then moves the wrong thing (the drag seen once, with made scrolls; ITEM-567, High / Medium).

## Readings of routines without a claim (first game)

- First game: when a line of the own TCP/IP mode ends, the units of the player stay 300 full ticks (Medium: the flag `+0x3d` is set), about 298 s at the default speed; a return under the same name with the same character stops the time. In the other modes they go at the next pass (SESSION-388, High / Medium, amending SAV-1359).
- First game: ending one of the lists, arrays or tables read frees only its places; the caller must delete what they point to. Two kinds delete their elements: the spell book its spells, the Data.bin row arrays their rows. (UNIT-851, High) The spell book clears each deleted spell’s slot before the array releases its pointer storage (MAGIC-1077).

- First game: a map shop or an outpost at health 0 works on: entering, buying and sending out units test no health. A map inn has no use at any health. A map object is deleted only with the whole world (Medium: no other way found) (UNIT-881, High / Medium). A usable shop hit permits the Use cursor without a health test (Medium). Hit availability at zero health remains open.
- First game: class slots answer what an object is: item, unit, humanoid, building, and for buildings outpost. Spells, effects and the sack answer no. No routine found asks a world object the item question (Medium) (UNIT-901, High / Medium).

The six-byte payload constructor returns its receiver without initializing a field (UNIT-T9CTOR-110).

For the virtual caster the outer deletion flag and the release of the payload at +0x40 are separate (UNIT-T9LIFE-111).

## Physical strike on a ruin

The physical strike stores HP before skipping notification when old HP
was nonpositive and new HP is at most -10. A repeat is Medium with
the plan and reference retained. Destruction overrides and the next
choice after removal remain Unknown. — UNIT-STRUCTSTOP-066
