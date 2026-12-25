# Sacks, death and loot

[Reference](format.md)

## Sacks

| Off | Type | Meaning |
|-----|------|---------|
| +0x04 | u32 | runtime id, from `MOVE-ID-016`'s bitmap |
| +0x10 | ptr | position |
| +0x1c | i32 | total value = gold + `Σ item+0x1c`; recomputed by `R0937` |
| +0x3c | i32 | gold |
| +0x40 | ptr | a container of the same class an actor holds |

**One sack per cell.** `R0472(pos, container, gold)` looks the cell up first; when a
sack is already there it pours the incoming container into it and adds the gold. A new sack
that fails to register at its cell is deleted and the call returns 0.

The local registration key is `Sack+10 -> Position+02`, not Position's other
cell word. Dynamic bit 0 rejects before lookup. An existing nonzero Sack slot
rejects even when it already holds the supplied Sack. An existing empty slot
is written without plane recomputation; creation instead zeroes 52 bytes,
captures current Cost/Static, sets the record-present flag, stores the Sack
and recomputes. — SAV-SACKENTRY-590

Loot has one cell. Death and the script drop-all use the dropper's own cell; an item or gold drop uses the clicked cell when both axis differences are at most 2, else the dropper's cell. A sack there absorbs the loot. Otherwise a new Sack is registered there, and a cell whose dynamic plane has bit 0 (blocking terrain, the border, a building or object cell) refuses it (Medium: the meaning of dynamic bit 0 and the Sack deletion through `vt+4`): the Sack is deleted with its container, the gold is not stored, and no other cell is searched in the routes read (death `R0871`, item drop, gold drop, script drop-all) and in `R0472`, `R0944`, `R0938`; the callers `L20715`, `L02084`, `L20716`, `L20717` are counted, not read. The drop command itself is not refused. — ITEM-311, ITEM-DROP-008

The random treasure scatter, the mission `.ini` Items reader and the script drop-all routine at `L21531` also
ignore the Sack maker's return (High for the three returns; the scatter runs in multiplayer only), so no read route
draws another cell for a refused Sack; the `.alm` loot walker is counted, not read (Medium). The registration with its
Dynamic bit 0 test has one caller chain, none in the save loader; a saved cell record that carries a Sack key on such a
cell gets its payload slot restored from the saved key with no bit test, and what the Sack list loader does with the
node is not read (Medium). — SAV-1663

Random sacks lie on multiplayer maps only (first game). The start lays W * H / 800 of them, at least 10. Later, once in 16 sub-ticks,
one more is laid in 2 of 21 draws while fewer than W * H / 400 sacks lie. A sack holds 0 to 3 items, or 100 to 500 gold when it has
none. The cell is drawn from 10 to the size less 10; a sack drawn on a refused cell is lost. — ITEM-423

In runs of the EN original two gold drags from the pack, with the pointer placed on a Water cell (two cells away in L1,
one in L2, read from captures; the cell the client sent was not read), put the whole purse into a Sack on the
dropper's own cell; the registration succeeded and the refusal arm did not run (High / Medium). They did not hold
"a drop lands where asked within 2" for gold (`ITEM-DROP-008`, amended). Four Water cells of map 10 read dynamic bit 0
set and three land cells read 0; the gestures tried (a staff drag from the portrait, drags of the pack's first cell)
emitted no item drop, so the refusal on Water was not observed (High / Medium). — ITEM-315, ITEM-316

Local removal refuses only a missing record before its write path. It clears
payload+10 without an occupied-slot or pointer-equality test, recomputes, and
tests the four occupant slots, layer count+02 and operation+2c for deletion.
Other residue and the layer pointers themselves do not retain the record.
— SAV-SACKREMOVE-591

Deletion restores Cost and Static baselines, preserving Static bit 4, but does
not replace Dynamic with restored Static or clear Dynamic bit 5. Dynamic keeps
the preceding recompute result, with the conditional bit 4 OR. This is a local
write-set, not proof that allocator or higher-level callbacks preserve every
other field. — SAV-SACKPLANES-592

The lookup used by merge/create first requires Static bit 5 and then a matching
node. Registration success dispatches the collection append; refusal dispatches
the deleting-destructor slot. Two known removal-caller slices ignore the local
return before subsequent collection/transfer calls. Complete merge, destructor,
transfer and exceptional effects are separate from these established cell
transitions. — SAV-SACKCALLER-593

**A sack does not tick and does not expire.** Its `vt+0x14` and `vt+0x18` are empty stubs and
it is never inserted into the actor tick list — it is created, merged into, and destroyed by a
pick-up. Nothing ages it.

A pick-up takes **everything**: the gold is credited to the looter's `Player`, the sack's whole
container is poured into `actor+0x7c` one unit at a time, the sack is unregistered and deleted.
There is no per-item take from a sack in the protocol, and no capacity, distance or ownership
test at execution.

A pickup order given to several selected heroes sends one: the dispatcher's member variable after the last id (the last id's resolution; 0 when it does not resolve) walks to the sack (which selected hero is last: Medium, the client walk order is Unknown, `ITEM-246`); the others receive no order, and no distance is tested (`AI-1223`).

In an EN run the pickup word was 0 with the strip unscrolled and 1 after one scroll right, and the picked item went to that pack position; a click on a Sack with two Humans selected read opcode 22 in the static record and no pickup or insert row, not a pickup order (Medium: one run). A dragged item made a Sack with a new container at index 10000. — ITEM-342, ITEM-246, ITEM-341

The measured gold command `0x23` requires a resolved Player, its first actor
and positive amount not above that Player's purse. It debits Player `+38`
before calling the Sack merge/create wrapper with a null container. The local
arm ignores a zero wrapper return and contains no refund on it; external
rollback and client reconciliation remain Unknown. A gold-only new Sack has
a fresh empty container; an existing Sack adds to `+3c` and recomputes `+1c`.
Pickup credits positive `+3c` to the looter's owner Player (MENU-094).

## Ground-sack drawn frame

The [backpack sheet](../spr256/format.md#backpack-sheet-frame-selection-spr256-077) has a
client-side frame field, `CBackPack+0x20`, separate from the Sack's own `+0x1c`. A client
message dispatcher's opcode `0x7a` case writes it: it copies a message byte into
`CBackPack+0x20` and clamps it to 0..5. A dispatcher-wide scan finds five further
stores of a register value into a `+0x20` field outside this case, one already published as a different
message's Building field and four of unverified object class, so this case is shown to write
the field, not shown to be its only writer. — `ITEM-136`

The producer found for that opcode is a generic notify routine's Sack branch, reached only
after a null/non-null recipient split, a null-object exit, and a virtual call through a
vtable slot where only a zero return proceeds (Sack's own slot there always returns zero) —
this is not a direct `IsKindOf` gate at entry, the class test comes after that vtable check.
Past the gate it reads the recomputed `Sack+0x1c` (the same field the Sacks table above
lists) and writes `_ftol(log10(Sack+0x1c))` — not a literal threshold table — into the
message byte the dispatcher copies. Neither weight nor a contained-item count is read
anywhere in that routine. A per-byte-offset scan of the whole `.text` section for both a
direct-immediate and a register-mediated write of that opcode found one direct site (this
routine's own) and no register-mediated candidate; neither scan can catch a value computed by
arithmetic or loaded from a table, so this is the sole producer found, not a proof there is
only one. — `ITEM-137`

Frames by value: 0 for 0..9, 1 for 10..99, 2 for 100..999, 3 for 1000..9999, 4 for 10,000..99,999 and 5 from 100,000.
Each power of ten starts its own frame. The sender has no test for 0; the value 0 is treated below. — `SESSION-211`

In one EN run a sack whose value had been set to 0 in memory was sent with frame byte 0; values 14 to 1064 gave 1 to 3
(SESS-311, High for the bytes). A document, price -1, dropped alone made a sack of value -1; byte 0, the small frame, and the
same after SAVE and LOAD (SESS-319).

Because `_ftol` truncates toward zero rather than flooring, and `log10(x)` for `x` on
`[1, ∞)` is non-negative, truncation and flooring agree over that whole range — but "the
input is non-negative" does not by itself exclude zero, and `Sack+0x1c = 0` is a real point in
the domain. `log10`'s own zero-input branch does not compute an ordinary logarithm: it
discards the operand and returns the extended-precision negative-infinity bit pattern with an
internal error code 2; a negative-input branch returns a quiet-NaN pattern with error code 1.
That branch is reachable at the instruction level rather than excluded by type: the load is
a signed 32-bit integer read, so a negative operand is representable. Whether the
recomputed field can ever hold one is bounded by `ITEM-SACK-010`'s own recompute and was not
verified here. The error path leaves either value in place, and `_ftol`'s 64-bit integer store of an infinity or
NaN under a control word with the invalid mask set gives the integer indefinite, whose low byte is 0: a Sack of
value 0 or below sends frame byte 0, the same frame as values 1..9 (High for the instructions; Medium for the mask
bit of the word in force, which every request read keeps; `MAGIC-572` leaves part of the requests unread). — `ITEM-320`

The mapping ascends in six bands at the powers of ten — `Sack+0x1c` in `[1, 10)` gives index
0, `[10, 100)` gives 1, `[100, 1000)` gives 2, `[1000, 10000)` gives 3, `[10000, 100000)`
gives 4, and `100000` and above clamp to 5 — a ladder at fixed decimal thresholds, not a
smooth curve, and the same `fldlg2`/`fxch`/`fyl2x`/`_ftol` idiom the shop screen's price
plaque selector uses for its own digit-count index (`SHOP-SCREEN-037`). No sign flip, table
reversal or subtraction from a fixed frame count sits anywhere between the `fyl2x` result and
the clamped store, so within this ladder a larger recomputed value never yields a lower frame
index. The backpack sheet holds six frames, all 32 x 32, whose literal pixels rise with the index
(70, 89, 115, 155, 216, 317), so by literal-pixel count a higher index is a bigger sack and frame 5, the clamp
maximum, is the largest (`ITEM-321`; Medium that literal pixels are what is drawn). This
mapping's reach is also bounded by `ITEM-137`'s own scope: it describes the producer that scan
found, not every path that could write the opcode. One concrete trigger path from a value
change to this notifier call is read end to end: the death/drop wrapper `R0944`
through the shared create/merge routine and the sack registry lookup to that notify call
(`TRIG-DROPALL-024` independently reaches the same wrapper chain for its own purpose); whether
every value change reaches the notifier by some other path was not traced. — `ITEM-138`

## Death

`R0208`, in order:

```
1. state := 16; leave the world
2. unequip actor+0x78 into the container
3. unequip actor+0x74 into the container ONLY IF the weapon's Data.bin parameter 15
   ("sutableFor") != 0 -- i.e. unless the weapon suits no class at all
4. actor->vt+0x44()  -- the STRIP. Empty body on the base actor; on both humanoid
   classes R0981: for i = 1..12 inclusive, unequip actor+0x198+4i into the
   container. A null slot costs nothing: vt+0x40 returns 0 and the append returns
   before storing. This is step 4 and everything below it sees the result.
5. suppress := templateName contains "NPC"   OR   (multiplayer AND Player+0x5c != 0)
6. if suppress:  DELETE the container outright -- with the armour already in it --
                 and install an empty one
7. gold := 0; if typeID > 0x40 and rand()%100 < param[0x26]:
               gold := param[0x27] + rand()%param[0x28]
8. if container is non-empty OR gold != 0:
       no existing Sack: the new Sack ADOPTS the container object itself
       existing Sack: DRAIN into its container, deleting the source container
9. the corpse is given a fresh empty container
```

The container identity is retained only by the new-Sack adoption branch.
Strip/reinsertion and an existing-Sack drain apply the whole/split/merge rules;
Weapon unequip also changes its owned Spell. `ITEM-DEATH-012` (its unconditional
container-identity sentence is retracted), `ITEM-GROUNDMOVE-130` and
`ITEM-SPELLMOVE-132` distinguish these outcomes. A mercenary (`NPC%02d_%d`)
leaves nothing at all. Because the strip precedes the
emptiness test, a body that wore anything leaves a sack even if it carried nothing.

When the container survives the suppression of `ITEM-DEATH-012` (partially retracted; its
suppression inputs stand), each unequipped item joins the
carried items through the container's add: it merges into the first
held stack of the same code, or else is inserted at the container's index `+0x1c` (10 000 from the
constructor, so after the last item). A drain into an existing Sack moves the dead unit's items head
first, each through the same add, and the Sack's gold grows by the routine's gold; nothing else
reaches it (`ITEM-256`).

The gold of steps 7 and 8 is the routine's own local: it is written only as 0 and as the template
draw, and the suppression of step 6 replaces only the container, so a suppressed unit still
reaches the draw (`ALM-OWNGOLD-341`). A unit that a map's type-8 loot record names as its owner
drops only this template gold; the record's own gold word does not reach the player at load, at
the owner's death or at a pick-up (High); that it never does is Medium (`ALM-OWNGOLD-342`).

**Death is not overridden per class.** `vt+0x18`, the tick that reaches `R0208`, is
`R0037` on all three actor vtables. Only `vt+0x44` differs, and its empty base body is
structural rather than stylistic: `Unit` is `0x198` bytes, so the loop's first read on a base
actor would be four bytes past the end of the object.

**Disposal is a different path from dropping.** `Humanoid::~Humanoid` (`R0982`) also
walks `1..12`, but calls `worn[i]->vt+0x04(1)` -- the deleting destructor -- and never touches
the container. On a normal death it finds twelve nulls, because the strip ran first.

## Sack producers

Five owners, complete on the repaired function table:

```
R0944   the wrapper used by death and by both drop arms
R0061   command 0x23, at the requested cell and at the hero's cell
R0946   the mission .ini's "Items" list, at map load  (no .ini ships)
R0945   random treasure at map load, and a multiplayer top-up to W*H/400
R0461   .alm type-8 authored loot, at map load
```

The repaired `EnumRefs` reference-manager and `.rdata` populations contain three direct
packed-item-factory owners: `.alm` type-8 load, script instant 12 and a transient UI formatter that
immediately destroys its object. The sack maker has six direct calls in five owners; the death
inventory routine has one caller. Computed targets remain the bounded blind spot of those image
reference populations (`ITEM-PRODUCER-091`).

## Authored staffs, Dragons and death

Every Human equipment cell containing `castSpell` is a slot-0 Weapon cell: 46 per root, belonging
to 36 ordinary template names and ten with the exact uppercase substring `NPC`. Every underlying
weapon is `Staff` or `Shaman Staff`, both `sutableFor = 2`. Across the 28 campaign maps, 76 Human
placements resolve to those definitions per root. Death moves the same worn Weapon into the actor's
container before producing a sack for 49 non-`NPC` placements; it destroys that container for the
27 `NPC` placements. This split is for the shipped single-player campaign maps. In multiplayer,
`Player+0x5c != 0` is a second suppression input; loose-map non-`NPC` rows therefore leave death
eligibility unevaluated (`ITEM-AUTHCAST-086`, `ITEM-AUTHDROP-087`, `ALM-MODE-070`;
`ITEM-DEATH-012`, whose container-identity sentence is retracted; its suppression inputs stand).

Dragon rows 112–115 author `Flame Thrower` in slot 0, leave slot 1 empty and
have no castSpell. `Flame Thrower` has `sutableFor=0`, so the death gate does
not move it into the container. No Dragon staff or enchanted-item death
producer is established in type 8 stock, same-cell ground elements,
item/container script targets, the shared death body, or its enumerated
direct/reference callers. This negative is limited to those families.
Flame Thrower is innate-weapon state. — ITEM-DRAGON-088, ITEM-DRAGDROP-089

First-game Sack cell-record slot at SAVE: the cell-record serializer `R1521` writes the 52-byte payload raw, so slot `+0x10` is saved as the Sack live address for world-made and authored Sacks (`MOVE-338`, High / Medium).

In EN runs of mission 10 the Sack slot held the live address at mission start and after a drop; LOAD kept the Sack ids
and stored new addresses (MOVE-436).

In one EN run gold dragged from the pack onto the ground fell in the hero's own cell, with one message 0x7a, and was
drawn as soon as he left it (ANIM-479, Medium). After SAVE and LOAD a gold sack was drawn in the first picture, also with the
party 8 cells away and the sack on the dark edge of the seen ground (ANIM-436).

First-game order of a dead hero's items: with the pack's insert index at the constructor's 10000 the shield, weapon and worn
cells 1..12 follow the carried items; after an equip from pack cell i, or a pickup with index i, they stand in reverse (worn 12..1, weapon, shield)
before the item then at i, since no reset of the index was found (Medium). A sack that already holds gold keeps its amount:
a hero adds none (`UNIT-362`).

A unit the map made has the insert index 10000 up to its death, so its pieces go to the tail. Only a client's order 0x21 or 0x22 stores another one (Medium);
LOAD brings back the saved one. In 31 original saves 1250 of 1274 units have 10000, the other 24 are heroes of the player. (`ITEM-387`)

A torn-down body keeps an empty pack at every decay stage, and no routine looks in it by the stage. The script checks 12, 16 and 17 and the item actions still
reach it, SAVE writes it, and only a script was found to put an item in it (Medium). A weapon with parameter 15 of 0 stays in the body's weapon word. (`ITEM-386`, High / Medium)


First-game timing: command drops run in the command drain before the actor pass, a death drop runs inside another actor's
slot call, and the random scatter runs at phase 12 of a multiplayer map. So a sack can reach a cell between two slot calls of
an actor standing there. — TOWN-681

The client's gold release sends the selected primary's cell, or that of a hero under the pointer within 2 cells; the Drop
Gold dialog sends the cell of the player's own drawable. Neither sends a clicked ground cell. — MENU-321, ITEM-311,
ITEM-315

A sent cell that refuses the sack needs a primary that stands on blocked ground. The one way found is a raised Ghost selected
alone while gold is in hand (Medium: read statically, not seen). — MENU-438
The Ghost loses the gold on Water only when his id lies in the first hash bucket (2..15, 272..287); otherwise the hero stays primary and the second key returns the gold. (MENU-438)

In one EN run bit 0 was written into the plane byte of the hero's cell: 1000 gold released there left the purse and made no
sack; with the byte put back the same drop made one (ITEM-311, MENU-438). A cell that refuses by itself was not used.

In one EN run the first Drop Gold panel turned a typed 500 into 5000, a reopened one a typed 7 into 07; its corner was
x 100, y H-200 (MENU-433, High for the pictures).

The client's sack record is made by message 0x7a under the sack's id; a known id changes only the picture frame. Message
0x6a, sent once at pick-up, deletes it; the end of the map deletes it locally, with no message. Every sack is announced
when a player enters or resumes a mission, and one sack at once by an item, death or script drop. A walk of the sack list
once per 16 sub-ticks announces each sack to every player not yet told. So a gold-only sack, for which the gold drop sends
nothing, is announced at the next walk; gold added to an announced sack sends nothing and leaves the picture (Medium in
play). — `ANIM-436`

## Dropped gold

Command 0x23 needs the Player, a first unit in his list and an amount above 0 and within the purse. It tests nothing else of the unit. The sack goes to the
wanted cell when that is within 2 cells of the unit on both axes, else to the unit's own cell (ITEM-362, High).

## Ten named questions about the first game

- First game: a sack on the centre of cell (cx, cy) has its 32 x 32 picture at x = 32(cx - view), y = 32(cy - view) - ground height - 4. The shadow has the same y and its x is less by trunc(16 tan a), a the reduced angle of the light: left for a positive angle, right for a negative one (the centre as its place: Medium) (ITEM-410, High / Medium).

## Unread routines of the client, seventh part (first game)

- First game random sack of a multiplayer map: up to 3 things, each weapon 40%, armour 25%, shield 15%, potion 20%. No ring, amulet, staff, book, scroll, quest item or magic; price at most 500 except after 50 refused draws (potion 20) (ITEM-468, High / Medium).
