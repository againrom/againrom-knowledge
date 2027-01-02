# Containers and equipment state

[Reference](format.md)

## Containers

`0x24` bytes: an MFC `CObList` (`+0x00..+0x1b`) plus two dwords.

| Off | Type | Meaning |
|-----|------|---------|
| +0x1c | u32 | the index the **next** `Add` inserts at; constructed to 10 000, i.e. "the end" |
| +0x20 | u32 | the **load** = `Σ (i16 weight × u16 count)` over the elements |

Homes: `actor+0x7c` (`R0185` at `L04604`), `sack+0x40`. There is **no slot count and
no capacity**: an insert appends whenever `index >= count`, and nothing in the class or in any
arm of the move command compares the count or the load against a maximum.

What the load does, and the only thing it does (`R0280`):

```
load = actor.ownWeight(+0x8e)
if actor.container:
    if container.load < 64000:  load += container.load / 2      (truncated toward zero)
    else:                       load  = 32000
capacity = body*10 + 1                                          (actor+0x92)
if load >= capacity:  speed -= load / capacity;  speed = max(speed, 6)
```

### Whole-object transfer and serialized state

Whole extraction (`qty >= count`) returns the existing Item pointer; only
`qty < count` reaches split. With count 1 and a non-merging destination, the
inspected take/add/list bodies do not store any serialized Item Token or
Position field. This is a bounded direct-body result, not a transitive callback
guarantee. Container draining takes one unit repeatedly, so a larger stack can
still be split. — ITEM-WHOLE-128

A merge requires equal codes and both objects stackable. It retains the
destination Item, adds the incoming count, ORs incoming flags into destination
Token `+0x08`, and deletes the incoming Item. It does not directly copy the
incoming Position or `+0x14` into the retained Item. — ITEM-MERGE-129

Pickup writes each incoming Item `+0x08 = 1` before the drain. A pickup merge
therefore produces `oldDestinationFlags OR 1`. GiveAll and XferItem direct
bodies do not perform that stamp. New-Sack adoption retains the supplied
container; an existing Sack instead drains/deletes it. Sack Position is its
own allocation, copied from the supplied drop Position, not a rewrite of the
contained Item Positions. — ITEM-GROUNDMOVE-130

## Equipment

Fourteen pointer fields, all outside the container.

```
slot 1  -> actor+0x74                       any actor
slot 2  -> actor+0x78                       any actor
slot 3..12 -> actor+0x198 + 4*slot          Humanoid only, gated on actor->vt+0x30()
                                            (false arm: "Error - Trying to takeoff armor
                                             from non humanoid")
```

The UI index in the command is `slot - 1`. **The array is thirteen dwords, `actor+0x198` through
`actor+0x1c8`, and element 0 is dead storage**: the constructor `R0876` clears `0..12`,
while `Humanoid::Serialize`, the death strip and the destructor all run `1..12`, and
`Armor::Equip` refuses a piece whose `Slot` is 0 outright. So no code path can fill index 0 and
none reads it.

**`Armor::Equip` indexes the array with the slot number and does not skip 1 or 2**, so
`actor+0x19c` and `actor+0x1a0` are ordinary slots — written by `Equip`, round-tripped by both
arms of the serializer, stripped on death and deleted by the destructor. The one thing that
cannot reach them is the **take-off command**, which spends those two numbers on `actor+0x74`
and `actor+0x78` instead. No shipped `Armors` row uses either.

**Which slot an item takes is a property of the item, never of the actor or of where the item
was named.**

```
Weapon::Equip  R0850  -> actor+0x74            no refusal arm exists
Shield::Equip  R0849  -> actor+0x78            refuses when shield+0x0c == 0
Armor::Equip   R0848  -> actor+0x198 + 4*part  refuses when armor+0x50 == 0, and when
                                                      actor->vt+0x30() is 0
armor+0x50 = param 4 of the piece's Armors row (R0890 L04716); shipped title "Slot",
             values 1..12; R0890 discards a row above 12 WITHOUT restoring +0x50 to 0
```

`Armors`, `Shields` and `Weapons` share one 18-title array. The equipment
and descriptor paths consume these two slots:

```
slot  4  "Slot"        armor+0x50; which of the twelve fields the piece takes
slot 15  "sutableFor"  a TWO-BIT MASK over consumer classes: bit 0 = fighter, bit 1 = mage.
                       R0984 (Armor), R1032 (Shield) and R1033 (Weapon)
                       each clear the item descriptor byte element+0x08 and copy bit 0 into
                       its bit 1 and bit 1 into its bit 2; the death gate tests the whole
                       value against 0. Shipped: Weapons 0 on three monster attacks (Boulder
                       Thrower, Flame Thrower, Sonic Beam), 1 on nineteen martial weapons,
                       2 on the two staves, 3 on BareHands and Plasma Sword, and -1 on rem,
                       whose 17 parameter cells are all -1, so both bits are set; Shields
                       all 1; Armors 1 on nineteen metal rows, 2 on nine cloth rows, 3 on
                       Amulet and Ring.
```

The `rem` row carries a parameter array. The descriptor arms `AND` a stored `-1` with 1 and 2
without a sign test, and its all-zero material mask builds no item from it (`ITEM-WEAR-056`,
whose former no-parameter-array `rem` clause is retracted; `ITEM-PICT-050`).

### Equipment transfer boundary

Armor, Shield and Weapon retain their Item allocation through the named
equip/unequip slot operations. The inspected item-class bodies write actor
slots/stats, not Item Token/Position fields. Effect apply/remove and actor
recompute callbacks are an unresolved transitive write frontier. Base Item
equip is instead consumption: positive actor HP permits changing zero Effect
mode to 8, Effect attachment, then Item deletion. — ITEM-EQUIPMOVE-131

Weapon equip finds the first kind 41 Effect and, if present, deletes any old
owned Spell and reconstructs one from the low byte of Effect `+0x40`. For a
valid nonzero id, the new Spell's serialized `+0x09`, `+0x0a` and `+0x0c` come
from Spells row parameter 6 low byte, parameter 18 == 1, and parameter 1 low word.
Unequip deletes a nonnull owned Spell and clears Weapon `+0x80`, while leaving
the source Effect in place. No Item split is needed for this nested identity
change. An allocator may reuse the old numerical address. — ITEM-SPELLMOVE-132

Among the routines read, only equip builds `weapon+0x80` from the Effect; copy builds from the
source Spell's id, or stores 0 when the source has none, and the Weapon constructors and fill
store 0. The original's resave keeps a worn `castSpell` Weapon's null reference after LOAD
(High), so such a Weapon keeps it until it is removed and worn again; that no other routine
writes `weapon+0x80` is Medium. Its holder then attacks without a cast: a mage with reach above 1
posts a physical ranged attack, and the unit shot would take the class Projectile, 10 for the
Human Mage row (Medium; Ferion's class is not read from the save).
The attack tests the reference and never looks for the `castSpell` effect.
— ITEM-187, MAGIC-379, ITEM-374

On a fighter's melee blow, when the strike's gates pass (`R0247` unread), the weapon's Spell is
applied after the health subtraction when the
damage is positive and the victim stays above 0 health, or always when the Spell is Fire Ball
(id 2); Prismatic Spray (id 14) is never applied there. — MAGIC-475

Over the 7646 registry bodies of the image, the stores to a Weapon's `+0x80` are the nine in
Weapon routines (two constructors, the fill, the destructor, two in the copy, removal, the Spell
builder under equip, and a by-name builder with no caller) and the archive read of Weapon
Serialize's load arm. Every Weapon comes from `new(0x84)` and one of the constructors; none lives
on the stack. That no other routine writes it is Medium. — ITEM-187, ITEM-242

Equip has one reference in the image, Weapon vtable slot `L16544`. Below it, `R1011` and
`R1012` each have one direct call and no `jmp` or dword reference. Weapon Serialize writes
the `+0x80` object or a null reference and LOAD restores it. On the routes between town, mission
and SAV, tavern hire, AddHero and the construction of a Human on mission entry build `+0x80`
through template equip; a script owner transfer, an archive map change, a town SAVE and a town
LOAD keep the stored Spell or null. ITEM-212's AddHero clause, which said AddHero keeps the
reference, is partially retracted. That no route calls equip through an indirect `vt+0x38` is
Medium. — ITEM-212, ITEM-241

AddHero (command `0x49`) constructs a new Human by `R0497(name, 1, 0)`. Its template equip
wears cell 0 of the Humans row: for rows 28 and 29, `PC_Fergard` and `PC_Reniesta`, an Uncommon
Wood Staff or a Wood Staff with `castSpell=Fire_Arrow:1`, so the joined Human holds a new Fire_Arrow Spell. If the
player does not equip or remove the weapon in town, the next mission's entry keeps it (Medium). — ITEM-241

When a mission `.ini` supplies a `Humans` list and a `Humans.Hero<n>` section, mission-entry
placement gives a unit named `name#n` the item lines of that section (`R0907`); without the
section the routine returns with no item. No install ships a mission `.ini` (TRIG-INI-012,
ITEM-SPAWN-026), so no shipped mission reaches this route; it is separate from the construction
of a Human on mission entry. In the section, `Armor`, `Weapon`, `Shield` and `Item` build an object
by name; a key prefixed `Bag.` puts it in the pack, any other key wears it. A worn Weapon runs
equip, so its `+0x80` comes from its first kind-41 Effect, and the Weapon worn before goes to the
pack with `+0x80 = 0`. A packed Weapon keeps the constructor's 0. For Units the effect is Unknown.
— ITEM-243, TRIG-INI-012, ITEM-SPAWN-026

In the census (Medium), at mission entry a carried member's worn Weapon `+0x80` changes only
through equip, removal or an archive load. The `0xbe` carry rebuilds each Weapon from the archive and restores the archived
Spell or null (High). On the campaign edge the actors are the same objects and the read routines
call none of these (Medium). — ITEM-244

### Weapon-borne spell state (`ITEM-CASTSTATE-056`, `+0x68`-only remap clause retracted)

New Human construction equips template cells only when its third argument is
zero, its name does not start with `Hero`, a Humans row matches, and the cell
string is nonempty. Mission join passes `(name,parsedMode,0)` or `(name,0,0)`;
the parsed second argument does not disable equip. The join itself requires
nonzero entry argument and Player `+3d == 0`. Tavern's Human arm passes
`(name,0,0)` for zero-based type indices at least 2. Cell 0 reaches Weapon
equip and its first-kind-41 Spell builder. Refusal or displacement can leave
an item in the pack. These conditions amend the earlier composed entry
result; later callbacks do not acquire a general carried-Weapon refresh rule.
An armour or shield name that no row holds gives an empty item of type 0, which is
refused when worn and goes to the pack.
— ITEM-203, ITEM-197, ITEM-HUMEQ-030, ITEM-546

Restoring an existing Human directly assigns the archived worn references
and raw-appends the archived pack elements. Human LOAD rebinds its Humans
row; its resolved lifecycle rebind does not equip those restored items.
Weapon LOAD restores the archived Spell reference, including null, rather
than constructing it from the Effect. The archive allocation shell is
distinct from the equipment being restored. This states the resolved
equipment restoration path, not every later callback. — ITEM-204

The admitted shipped script creation population contains seven class-14
Item grants; it does not witness a Weapon grant. Creation inserts a nonnull
factory result into the pack without equip. Script transfer detaches the
same pointer when count is at most 1, or splits one item through `vt+40`
when greater. A Weapon split builds its Spell from the source Spell id, or
keeps null, rather than equipping from its Effect. Pack insertion's `vt+50`
is stackability: equal codes and two stackable objects merge/delete the
incoming object; otherwise its pointer is inserted. Neither resolved pack
path invokes equip. The old global caller-count clauses of the script
authorities remain partially retracted; their local arms stand. — ITEM-205,
TRIG-ADDITEM-027, TRIG-XFERITEM-039

A `castSpell` record remains an ordinary ordered Effect of kind 41. General effect dispatch does
nothing for that kind beyond target recompute. A separate list finder returns the first kind-41
record; the equip helper uses its spell-id byte to create a distinct owned Spell at
`weapon+0x80`, and Weapon copy/split reconstruct it from id. The list record remains the source of
comparison and persistence while the derived object holds cast runtime state (`ITEM-CASTLINK-076`).

A weapon carrying `castSpell` keeps its constructed `Spell` at `weapon+0x80`. Both release routes
temporarily set `actor+0x64` to that `Spell` and `actor+0x68` to the weapon, then clear both after
the attempt. The non-null item field suppresses mana use and the immediate half-mana training
award. The item effect's `+0x40` is the byte spell id and `+0x42` is a raw signed-`i16` power. The
ordinary staff path decrements no charge and preserves the effect record, `weapon+0x80` pointer and
pointed-to object identity. It does rewrite that `Spell` on every apply: `+0x09` is reloaded from Max
Range and raised by `power/3` for Teleport or `power/30` otherwise, while `+0x0e`, `+0x0f` and
`+0x10` receive the damage base, spread and duration scratch. `+0x09` is serialized; the three
scratch fields are not.
Installed Data.bin castSpell weapons include Human staffs and Catapult/
Ballista Unit weapons. Authored powers are
`{1,5,10,15,25,30,34,35,40,50,60,63,65,70,82,90,98,99}` on each root; 10 and 20 are not an authored
boundary. Runtime stock is larger: the shop generates castSpell weapons with ids
`{1,11,13,14,20}` and price-derived random power capped at 100. The two siege Units can apply their rider, but their plain Unit vtable uses empty cast,
damage and kill award slots, so they gain no training.
`Unit::Serialize` stores `actor+0x68` as an archive object reference and `actor+0x64` as a raw
`u32`. The world LOAD lifecycle explicitly resolves both fields through the
saved-address map: hit replaces the value, miss clears it. This repairs the
raw Spell key as well as the item reference. Later pointer validity and native
resume remain untested. The+68 fixup looks up its then-current word; the
archive-resolved reference is not proved to survive this second lookup.
— SAV-908

A separate post-cast arm destroys an item of kind `0x0e` and its `Spell`; the shipped staff does not
have that kind. Prismatic Spray id 14 is route-dependent: caster admission applies the fan before
the common wrapper refuses the id, while the fighter rider reaches only that refusal. Training is
not stored on the item: the common sink first requires recipient type id in `[0x21,0x3f]`, after
which later damage awards enter the actor's school or current weapon slot.

The selected-inventory Cast UI cannot admit a Weapon despite accepting kind 2 into its vmethod. It
requires descriptor bits `0x10|0x01`. The `MAGIC-ITEMTRAIN-116` clause that a castSpell Weapon
has bit 4 from its effect is partially retracted: the Weapon packer clears bit 4 after the Effect
writer sets it, and its class descriptor supplies only suitability bits 1 and 2 (ITEM-211). Bit 0
is a MagicItems-class bit. The server arm
would accept a crafted weapon item order, but no Weapon row can make the shipped UI emit one.

### The wear rule (`ITEM-WEAR-055`, Human-constructor clause retracted; `ITEM-WEAR-057`)

The column decides whether a character may equip or use the item, and the whole rule is one
13-instruction predicate in the CLIENT. The simulation applies none of it.

```
R0882(member, element) =
      (element+0x08 & 2) && !(member+0x18c & 2)      item allows fighter, member is no mage
   || (element+0x08 & 4) &&  (member+0x18c & 2)      item allows mage,    member is a mage

member+0x18c bit 1 = mage. R0590 writes it from (typeID - 0x21) & 2 for a typeID in
   [0x20, 0x40). In non-zero player-character constructor mode, Human builds typeID =
   sex + 0x23 for a mage, sex + 0x21 otherwise (L13008 / L03519), and bit 2 of the
   same dword is sex. Zero-mode map Humans retain their Data.bin typeID; the classifier's
   low-type arm sets the mage bit independently for 0x17 and 0x18 (`PARTY-M20-031`).

element+0x08 = the item descriptor byte the simulation builds and the client reads
   bit 0  0x01  the item is a MagicItems-backed Item, not an equipment piece
   bit 1  0x02  sutableFor bit 0
   bit 2  0x04  sutableFor bit 1
   bit 4  0x10  the item carries an effect of kind 0x29 (castSpell)
   bit 5  0x20  the item has at least one effect; cleared again when item+0x44 == 3 (Potion)

Two call sites, whole image (EnumRefs callto:R0882, 2 hits / 2 owners / 0 orphan):
   R0994 L04836  shop cell background only: false -> backinvg.bmp, the empty-cell
                          background. The icon is drawn either way and the item is still sold.
   R0240 L04839  the equipment doll's drop handler. False sets the refusal flag; the
                          routine returns 0 without reaching this->vt+0x80, the only call that
                          turns the drop into a move. No command 0x22 is produced.

Command 0x22's handler R0061 and all seven routines its equip destination reaches read
no class field and not this column. Their Data.bin parameter reads are 5, 0xc, 0xd, 0xe.
```

A `MagicItems` item takes its restriction from its ROW NAME instead. `R0995` writes
`0x07` into the descriptor byte and clears bit 1 when `item+0x44 == 5`; `item+0x44` is a prefix
test on the row name at `record+0x4` through `R0996` (`strstr`, `-1` for no match):
`Potion` = 3, `Book` = 5, `Scroll` = 4, otherwise 0. Shipped, 49 rows, both roots: 13 Potion,
5 Scroll, 5 Book, 26 neither. The five `Book` rows are the only mage-only `MagicItems`, and
they are refused a second time by the `teachSpell` gate (`ITEM-WEAR-058`).

A refusal returns `this` rather than the displaced item, and every caller treats a non-null
return as "put this in the container" — so a refused piece lands in the backpack. **No slot
restricts by type**: the one runtime-class test on the path, `Humanoid`'s `vt+0x38`
(`R0933`, testing against `Armor`), branches between two byte-for-byte identical calls.

One cross-slot rule: `Shield::Equip` reads param `0x0e` of the already-worn weapon's row and,
when it is `2`, takes the weapon off through `actor->vt+0x40` and appends it to the container
itself. `Weapon::Equip` carries the mirror arm for an already-worn shield.

### Equipment named by a `Humans` row

The ten trailing strings of a `Humans` row are ten equipment cells, and the cell **position**
picks the C++ class with the string never consulted:

- Cell 0 builds a `Weapon`: in `R0656` at `L04699` it allocates `0x84` bytes and calls constructor `R0665`.
- Cell 1 builds a `Shield`: at `L04700`, `0x68` bytes, constructor `R0973`.
- Cells 2 to 9 each build an `Armor`: `0x68` bytes, constructor `R0974`.
- Each cell then calls `actor->vt+0x3c(item)`, which on a Human is `R0975`: it calls `actor->vt+0x38(item)` and appends to `actor+0x7c` only the return value.

This is not how the `Units` arm does it — there the class is chosen by searching the string for
the literal `"Shield"` (`UNIT-EQUIP-005`). A name resolves through
`R0991` (cut from `{`) → `R0956` (a Shapes word) → `R0957` (a Materials
word) → `R1858` → `R0666` (exact lookup, 0 = not found). `R1858` puts back
the shape word the **material** implies — `"Soft "` for a material containing `Leather`,
`"Wooden "` for one containing `Wood` — and the `Weapon` constructor is the one that does not
call it. The `Shield` constructor alone then cuts the literal `" Shield"` off the residue.

```
actor->vt+0x38  Equip(item)    -> item->vt+0x38(actor); returns the displaced item
actor->vt+0x40  Unequip(item)  -> item->vt+0x3c(actor); returns the item
Item::vt+0x38                  -> refuses if actor.health <= 0; else attaches every effect of
                                  the item to the actor and DELETES the item (a consumable)
Item::vt+0x3c                  -> prints "Unknown item takeoff"; only the three subclasses
                                  implement a real take-off
```

Only the Unit wrappers add a trailing `actor->vt+0x54()`: equip `R0931` and removal
`R0932` make that call, and its Unit target only returns `actor+0x1c`. The Humanoid/Human
wrappers `R0933`/`R0934` omit it. `vt+0x54` is Token value, not an equipment recompute
(`ITEM-EQUIP-006`, whose universal wrapper and recompute clauses are retracted;
`SAV-EQUIPCALL-554`).

### Ranged Weapon removal

After the Effect walker returns, Weapon removal reads signed definition
parameter 5. Physical range does not select its damage arm. Ordinary bows and
Crossbow have kind 5 and range parameters 4/5/6, so they enter the signed-kind
`<10` branch. It subtracts Weapon `+60/+61/+6a` from actor `+f4/+f5/+fe`
as byte/byte/word, and clears `+f9/+fa/+fb` as three bytes. — ITEM-161

Kinds 11/12 instead select these direct damage stores; all arms share the
to-hit and selector stores before actor derive:

| Actor field | Width | Operation |
|---|---:|---|
| `+f9` | 1 | Subtract current Weapon byte `+60`, modulo 256 |
| `+fa` | 1 | Subtract current Weapon byte `+61`, modulo 256 |
| `+fb` | 1 | Assign zero |
| `+e6` | 2 | Subtract current Weapon word `+52`, modulo 65536 |
| `+b6` | 1 | Assign zero |

The kind 11/12 direct stores preserve `+f4/+f5/+fe` and other Modifier members;
they do not clear or replace the whole block. Other parameter values at
least 10 bypass the damage-member stores and still reach the common
`+e6/+b6` operations. Kind 12 is a native branch; the established shipped
parameter set contains 11. Neither physical-ranged nor elemental removal
clears the whole Modifier. Full callback effects and ordinary kind 12 reach
remain Unknown. — ITEM-161, ITEM-WEAPCOL-021

The Unit/Human wrappers test the supplied Item for null. Their local paths
and the Weapon body do not compare its identity with actor `+74`, test that
slot for empty, or read opposite-hand `+78`. Every normally returning Weapon
body ends by clearing `+74` as a dword. Command22 supplies the current slot
pointer, so an empty ordinary weapon source passes null. Ordinary reach of
a nonnull mismatched-slot argument remains Unknown. The opposite-hand
guards belong to attach/eviction methods. — ITEM-162, SAV-EQUIPORDER-552

Weapons column `2 handed` (definition parameter 14) equal to 2 makes the shield and the weapon exclusive: equipping either moves the other to the pack, and neither is refused (Medium: the doll's tests and a full pack are not excluded; `ITEM-248`, `ITEM-CONT-004`). Two Handed Sword, War Hammer, Staff, Shaman Staff, Two Handed Axe, Short Bow, Long Bow and Crossbow carry it; Sonic Beam, Flame Thrower and Boulder Thrower do not. — ITEM-309

In an EN run a pickup put the item at the pack index the order carried (0 unscrolled, 1 after one scroll right), not at the tail (Medium: one run). — ITEM-342

The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

## Suitability bits of a shield and a weapon, and the quest documents

The Shield, Weapon and Armour descriptors take the fighter bit 0x2 and the mage bit 0x4 from bits 0 and 1 of parameter 15. (SHOP-344, High)

The figure's drop routine opens the page of the quest documents and refuses them in the same call, since an item that opens it has neither bit. It never puts them into an equipment slot; other routes to the slot were not censused. They return to the pack at their own index. (SHOP-346, High / Medium)

## A change of weapon in a blow

- First game: while the selected unit is drawn in a blow, a shot or a cast, his client takes no weapon out of the pack and no weapon or shield on or off the figure. The wish is dropped. A weapon or shield already in the hand goes to the pack, and so off the body if it was lifted off the figure before the blow. Armour is free. The server tests nothing and acts at once (ITEM-574, High; no key that swaps weapons: Medium).
- Second game: the same refusal holds while the unit is drawn in a blow, a shot or a cast, by the mouse and by the keys F4 to F12; a key pressed then does nothing and is not kept. A weapon or shield lifted off before and let go over the figure then does come off. A drop on the pack or the ground is not tested. The server tests nothing (R2-ENGINE-7963, High; not seen in play: Medium).
