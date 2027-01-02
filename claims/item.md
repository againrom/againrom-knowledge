# ITEM — the item, its container and the sack

Claims about the simulation's carrying layer, which is not a file format: what
an item is as an object, the container a unit and a sack both hold one of, and
the commands that move an item between them. Definitions come from
`world.res:data/data.bin` ([`databin.md`](databin.md)) and the stream from
[`sav.md`](sav.md). [`shop.md`](shop.md) owns the generation and pricing of the
same objects and published one of these commands (`SHOP-TRAY-025`). This ledger
is not [`inv.md`](inv.md), the install corpus and signatures ledger
(`INV-CORPUS-001`, `INV-SIG-002`, …) about files on disk; no game-item claim
belongs there. Format of this file: [registry.md](registry.md).

## Terms

The vocabulary is the engine's own.

- An item is any instance of the four `Item`-rooted classes.
- The container is the unnamed `CObList` subclass a unit holds at `actor+0x7c`
  and a sack at `sack+0x40`. Its `+0x20` field is the load.
- A sack is the `Sack` class.
- Equipped always means one of the fourteen pointer fields of `ITEM-EQUIP-006`,
  never a member of the container.

## Consumable use

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-USE-112 | Carried consumables enter the shared character-panel action from two physical inventory paths, not inventory right-click. | High | ✔ promoted (amended) | [EXP-0275](../experiments/EXP-0275-consumable-use/), [EXP-0829](../experiments/EXP-0829-first-town/EXP-0829.md) |
| ITEM-USE-113 | Potion use commits through `Item::Equip`; cast consumables reserve one carried object before release. | High / Unknown | ✔ promoted (amended) | [EXP-0275](../experiments/EXP-0275-consumable-use/) |
| ITEM-USE-114 | A cast item's reservation, cast-start and destruction are different boundaries; effect success is not the refund predicate. | High / Unknown | ✔ promoted | [EXP-0275](../experiments/EXP-0275-consumable-use/) |
| ITEM-VALUE-115 | Book's general value reader takes its first Effect, not its last; `Item+40` is not the shelf spell id. | High | ✔ promoted | [EXP-0275](../experiments/EXP-0275-consumable-use/) |

### ITEM-USE-112

- Mission-grid vtable `L06494+5c → R1243`: a double-click selects one hit item
  and calls `session+e0` slot `+7c`. Panel left-up `R0332` calls that slot for
  held source/place codes 1/2.
- Shop-backpack constructor `L13142` writes vtable `L09923`. Its
  `+5c → L09947` carried-source-2 branch calls the borrowed panel `view+7c`,
  again `+7c → R0240`. Activation `R0705` takes the panel from `session+e0`.
- The action requires one selected member, a held item, matching player
  ownership and `R0882` descriptor/class admission; ordinary Potion and Scroll
  admit both classes. The slot-0/1 member-type and teachSpell gates remain
  `ITEM-WEAR-057`.
- Without display bit `0x10`, usable bit 1 enters a one-unit `R0238` transfer
  to destination 1.
- With both bits, `L13143` stores slot and castSpell id-minus-one, and
  `R0097(10)` forces mode 5 without the ordinary learned-spell command-mask
  gate. This also arms from the shop; it is not evidence of a town target-map
  release.

**Confidence.** High for the complete physical handlers, the constructor/vtable
connection and the gates.

**Amended.** EXP-0829 closes the open question on a release while the town or the
shop covers the mission map: the map gets none, and an armed Scroll gives no order
there (`MENU-774`, `SHOP-524`). The arm of the figure works in the town (`TOWN-1013`).

### ITEM-USE-113

- Session `0x22` resolves the actor, removes the requested source quantity,
  calls actor slot `+38` for destination 1, and returns any non-null result to
  its container.
- Human `R0933` and base `R0931` forward to Item `R0935`. For signed HP
  `>0` it walks every Effect in order, changes mode 0 to singleuse 8,
  attaches/applies each, recomputes actor Token value through vt+54 and
  destroys the detached Item. HP `<=0` returns it unchanged.
- No test requires a stat increase, so full-health healing or a
  class-inapplicable effect can still consume one. The ordinary UI requests one
  even from a stack.
- In order `0x25/26`, `L00038` removes one via `R0095` and demands the first
  Effect kind 41. It sets actor+68 to the item, constructs a 0x14-byte Spell
  from the low byte of Effect+40 at actor+44, and builds initial values from
  the low byte of Effect+42.
- The cell arm restores at the original slot and deletes the temporary Spell if
  `L13144` finds Spells target parameter 4 !=2.
- A missing or wrong first Effect exits after detachment without that restore;
  ordinary descriptor arming does not make that malformed command reachable.

**Confidence.** High for the complete dispatcher, wrappers, leaf and return
branches.

**Unknown.** Whether the malformed command is reachable in ordinary play.

**Amended.** `ITEM-394`: a scroll whose spell effect is not the first is armed by the client and reaches the exit without a restore, so the malformed command is reachable by such an item.

### ITEM-USE-114

- Physical map-up `R0211` uses the item target table through `R0094`: a
  unit-like hit and a nonzero flag emit `0x25` through `R0091`; otherwise an
  admitted point emits `0x26` through `R0090`.
- Producers require selected members with +7c!=0, but item context bypasses
  their learned-spell bit.
- The order dispatcher requires a resolved actor and AI context and cancels
  earlier item context in its prologue; then `R0011/R0012` move the Spell
  into order+30.
- Progress `R0016` waits for range/approach before act `0x0d/0x0e`. `R0037`
  calls `R0268`, whose mana test is bypassed when actor+68 is non-null;
  acceptance sets actor+136=0.
- At completion it invokes apply and destroys the item and Spell for packed
  Item category 14, independently of effect damage/attachment success.
- Cancellation `R0014` restores non-Weapon context only when its first Effect
  is kind 41, act is outside `0x0d/0x0e` or +136!=0, and the active Spell id
  matches the Effect signed id.
- `R1380` first tries that refund, then destroys unrefunded category 14
  context when +136==0. Destructor `R1136` also destroys retained category 14
  context.
- UI mode reset `L00204` deletes a display copy, not the server Item.

**Confidence.** High for these branches and the direct caller census.

**Unknown.** Every pathfinding-failure and stale-target outcome, and wall-clock
timing.

### ITEM-VALUE-115

- `R1005` Book arm `L13145..L13146` gets the list head once, reads signed
  Effect+40, assigns Spells parameter 21 to Item+1c and exits. An empty list
  means zero. It neither loops nor checks kind 42 there.
- Scroll's separate branch loops kind 41 effects and sums its spell/power
  formula, falling back to MagicItems parameter 0 only on a zero sum.
- The live shelf overrides the stored price after construction
  (`SHOP-CONSUME-073`).
- `R0891 → R0667` builds Item+40 from category 14, shape, material and
  definition index. The newly allocated Effect owns spell id +40 and power +42.
- `R1003` copy preserves Item fields and each Effect without calling the value
  reader again.

**Confidence.** High. One head read and no Book back edge discriminate first
from last; connected constructors distinguish the two +40 owners.

## Item object, definition, stack, container and equipment

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-CLASS-001 | An item is a `Token`, in the same family as a unit and a building: four concrete classes, and the record is 0x50 bytes at its narrowest. | High | ● active | [EXP-0079](../experiments/EXP-0079-items-and-sacks/) |
| ITEM-DEF-002 | An item's definition is a row of `Data.bin`, and the C++ class picks the table. | High / Unknown | ● active (partially retracted) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/), [EXP-0287](../experiments/EXP-0287-actor-definition-binding/), [EXP-0396](../experiments/EXP-0396-generated-mission-load-crash/) |
| ITEM-STACK-003 | A stack is one object with a count, a per-unit weight, and a virtual that splits it. | High / Unknown | ● active (amended, partially retracted) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/), [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-CONT-004 | The thing that holds items is one class, a `CObList` with two dwords bolted on: no slot count, no capacity, and a unit and a sack hold the same one. | High / Medium | ● active | [EXP-0079](../experiments/EXP-0079-items-and-sacks/) |
| ITEM-LOAD-005 | Carried weight does one thing, a speed penalty, and never refuses: the derive adds half the container's load to the actor's own weight. | High | ● active | [EXP-0079](../experiments/EXP-0079-items-and-sacks/) |
| ITEM-EQUIP-006 | Equipped is a different place from carried: fourteen pointer fields, not a marker in the list. | High / Medium / Unknown | ● active (amended, partially retracted) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/) |

### ITEM-CLASS-001

- `EXP-0057`'s `CRuntimeClass` table names `Item 0x50 : Token`, with
  `Armor 0x68`, `Shield 0x68` and `Weapon 0x84` derived from `Item`. Each
  thunk's `PUSH <size>` is that size: `L04579` and the three sibling thunks
  `R0920` / `R0921` / `R0922`.
- `Item::Item` is `R0884`: `Token::Token` (`R0923`), vptr
  `L04580`, then the eight fields it writes:
  - `+0x3c = 0` (the definition pointer);
  - `+0x40 = 0` (u16);
  - `+0x42 = 1` (u16, the stack count);
  - `+0x44 = +0x45 = +0x46 = 0` (u8);
  - `+0x0c = 0` (u8, the definition row index);
  - `+0x4a = 1` (u16, the weight);
  - `+0x08 = 0` (dword, a flag word);
  - `+0x4c = 0`.
- Vtables and their extents, from `FindVtables L13147:L13148 6`:
  `Item L04580` has 27 slots. Three siblings follow in one run with no null
  between them: `Armor L04581`, `Shield L04582`, `Weapon L04583`. Each is
  identified by its own `GetRuntimeClass`
  (each returns one of the record addresses `L04584` / `L04585` / `L04586`), the three records `refto:` finds
  4 / 3 / 3 references to, 0 orphan.
- The vtable slots this ledger uses: `+0x08` Serialize, `+0x38` Equip, `+0x3c`
  Unequip, `+0x40` detach-one, `+0x50` IsStackable.
- `Item`'s own `+0x3c` is `R0924`, which prints
  `"Unknown item takeoff"` and does nothing. The base class cannot be taken
  off; only the three subclasses override it.

**Confidence.** High. The sizes are each an allocator immediate beside a
`CRuntimeClass` record that names them; the four vtable bases are the
constructors' own stores of the class-table address into the object's first field; the extents are a run scan whose
boundaries are confirmed by the three `GetRuntimeClass` bodies landing at slot
0 of each.

### ITEM-DEF-002

- Each class's `Serialize` load arm resolves `+0x3c` from the object's own
  `+0x0c` against a different collection base: `Item → L04587` (`L04588`),
  `Armor → L04589` (`L04590`), `Shield → L04591` (`L04592`),
  `Weapon → L04593` (`L04594`).
- Against `DAT-OBJ-002`'s map
  `L02110 + {0x28 Shields, 0x3c Armors, 0x50 Weapons, 0x64 MagicItems}` those
  are Magic Items, Armors, Shields and Weapons, the four collections EXP-0049
  framed and left uninterpreted.
- Only class `Item` compares the row against the collection size: `GetSize`
  (`R0925`), `CMP` against `+0x0c`, then `ElementAt(+0x0c) → +0x3c`, or
  `+0x3c = 0` when the index is out of range. `Armor`, `Shield` and `Weapon`
  call `R0926`, the unchecked `ElementAt`, not a `GetSize`, and never
  take a `+0x3c = 0` branch (`SAV-1088`).
- `item+0x0c` is a u8 row index and `item+0x3c` the resolved entry pointer,
  re-derived at every load rather than stored.
- Human is not the identical bounded lookup: its load selects the saved row
  only for `u16 +0x0e < 33`, otherwise literal row5, through unchecked stride48
  arithmetic (`SAV-ACTORBIND-544`).
- The class is the table: there is no kind field selecting it, and an `Armor`
  can never name a Weapons row.

**Confidence.** High for the four table identities: each base is a literal in
its class's load routine, and the collection→offset map is `DAT-OBJ-002`'s,
carried independently by the CSV parser and the DB Serialize. The distinct
Human exception is bounded by `SAV-ACTORBIND-544`. The grade first rested on
four instances of one instruction sequence; three of the four lack the compare.

**Unknown.** Which column of those rows means what: `claims/databin.md`'s open
item, untouched here.

**Amended.** Two clauses are withdrawn ([`retracted.md`](retracted.md)).
EXP-0287 (`SAV-ACTORBIND-544`) refuted the Human-as-identical-bounded-lookup
clause; the Human bullet above replaces it. EXP-0396 (`SAV-1088`) partially
retracted the shared size-checked lookup: the claim had stated that all four
arms end with `GetSize` (`R0925`/`R0926`), `CMP` and
`ElementAt(+0x0c) → +0x3c` or `+0x3c = 0`; only class `Item` does.

### ITEM-STACK-003

- `item+0x42` (u16) is the count, default 1; `item+0x4a` (s16) is the per-unit
  weight, default 1.
- The container's running load is `Σ (s16)+0x4a × (u16)+0x42`, signed times
  unsigned (`MOVSX` / `MOVZX` / `IMUL`), at `L04595`, `L04596`,
  `L04597`, `L04598` and `L04599`.
- Taking `qty` from a stack of `n > qty` is `count -= (qty−1)`, then `vt+0x40`
  detaches one unit, then the detached object's count is set to `qty`
  (`L04600`…`L04601`). `n <= qty` removes the whole element instead.
- Merging is the inverse and also ORs the two `+0x08` flag words together
  (`L04602`).
- Stackable is a virtual, `vt+0x50`. `R0927`, inherited by all four item
  classes, is `item+0x44 == 3 || effects.empty`.
- `R0891` writes literal 3 when a `MagicItems` row name begins `Potion`,
  4 for `Scroll` and 5 for `Book`, and otherwise leaves 0.
- `R0928` first compares item code. It returns equal immediately when
  both objects are stackable, unequal when exactly one is, and compares ordered
  effect lists only when neither is. A Potion therefore stays stackable with
  effects, and equal-code Potions compare equal without examining those
  effects.
- Enchantment separates equal-code items only when both are non-stackable.

**Confidence.** High: every arithmetic step is named; the four load-update sites
are complete within the container class; both stackability tests, the prefix
writer and the equality control flow are complete routines.

**Unknown.** Any `+0x44` producer beyond the bounded prefix family and the item
constructors.

**Amended.** EXP-0225 refuted the former final clause, "what separates two
otherwise identical items is their enchantment", which made enchantment a
universal separator; Potions are the explicit exception, and the last three
bullets replace it ([`retracted.md`](retracted.md)). Count, weight, split,
merge and the two `IsStackable` tests stand.

### ITEM-CONT-004

- `R0403` is the whole constructor: `CObList::CObList` on `this`
  (`L04603`), `+0x1c = 0x2710` (10 000), `+0x20 = 0`.
- The object is `0x24` bytes: the allocation size `0x24` passed at all fifteen construction sites,
  and `callto:R0403` = 15 hits / 14 owners / 0 orphan.
- The base actor constructor parks one at `actor+0x7c` (`L04604`), the
  `Sack` constructors at `sack+0x40` (`L04605`, `L04606`, `L04607`).
- `+0x1c` is not a capacity: it is the index the next `Add` inserts at.
  `R0929` pushes it straight into `R0930`, which `AddTail`s
  whenever the index is `>= GetCount`. Both the pick-up order (`L04608`) and
  the equip arm (`L04609`) rewrite it before an add.
- `+0x20` is the load.
- No routine in the class compares either field against a limit, and neither
  insert path (`R0930`, `R0929`) nor any arm of the move command
  reads a maximum. An inventory is unbounded in both count and weight.

**Confidence.** High for the class shape and the two fields' arithmetic: the
constructor is 6 instructions, and the insert, the take and the move-all were
read whole. Medium for "nothing refuses". The instrument is `EnumRefs callto:`
on the two inserts, 5 hits / 3 owners and 31 hits / 25 owners, 0 orphan; the
item-module and command-dispatcher owners were read and the rest classified by
owner, not read line by line. Its blind spot is a caller that tests the load
before calling.

### ITEM-LOAD-005

- In the derive `R0280`, `actor+0x90` (the load) is set to `actor+0x8e`
  (the actor's own weight) at `L03920`.
- If `actor+0x7c` is non-null, half the container's `+0x20` is then added
  (`CDQ / SUB / SAR 1` at `L04610`, truncating toward zero), unless
  `+0x20 >= 0xfa00` (64 000); then the load is assigned the flat `0x7d00`
  (32 000) at `L04611`.
- The only consumer is `HERO-SPEED-008`'s penalty: `L03928` compares the load
  against `actor+0x92` (capacity, `body×10+1`) and, only when
  `load >= capacity`, subtracts `load/capacity` from speed and floors the
  result at 6.
- `HERO-SIGHT-007` calls `[actor+0x7c]+0x20` "the carried money". It is the
  inventory container's running weight sum, maintained by the four
  `weight × count` sites of `ITEM-STACK-003`. Money is `Player+0x38` and is
  never an item (`ITEM-DROP-008`). That claim's arithmetic is untouched; its
  label is corrected here and in [`retracted.md`](retracted.md).

**Confidence.** High: the block is nine consecutive named instructions, and the
field it reads has its four writers enumerated inside one class.

### ITEM-EQUIP-006

- Two fields live on the base actor, `actor+0x74` and `actor+0x78`. Twelve more
  form an array `actor+0x198 + 4i` that only a `Humanoid` has (`Unit` is
  `0x198` bytes, `Humanoid`/`Human` `0x1e8`).
- The take-off arm of command `0x22` computes `slot = (s16)cmd+0x0e + 1` and
  dispatches: `slot == 1 → actor+0x74` (`L04612`),
  `slot == 2 → actor+0x78` (`L04613`),
  `3 <= slot <= 12 → [actor + slot*4 + 0x198]` (`L04614`).
- The last arm sits behind `actor->vt+0x30()`, whose false arm prints the
  engine's own `"Error - Trying to takeoff armor from non humanoid"`
  (`L04615`). The base actor's `vt+0x30` returns 0 (`R0182`, three
  instructions), which makes those ten slots humanoid-only.
- Unit equip/removal wrappers `R0931/R0932` forward to item
  `vt+0x38/+0x3c`, then call actor `vt+0x54`, whose Unit target only returns
  `actor+0x1c`. Humanoid/Human use `R0933/R0934` and omit that trailing
  call. The separate derive slot is `+0x50`; `+0x54` is Token-value
  computation, not equipment derive (`ITEM-ARMFOLD-033`, `SAV-EQUIPCALL-554`).
- For accepted Armor/Shield/Weapon equip, the returned pointer is the same-slot
  displaced item or null. The command reinserts a nonnull return at the source
  index (`L04616`), then calls load refresh with zero (`L04617`).
- `Item`'s own `vt+0x38` (`R0935`) is not a slot at all. It refuses when
  `actor+0x94 <= 0` (dead); otherwise it attaches every effect of the item to
  the actor and deletes the item: a consumable being drunk.

**Confidence.** High for the slot map and the gate: each is a named
instruction, and the engine supplies the string that names the array as
armour. Medium for "no per-slot type restriction": none is applied anywhere on
the take-off path, but the per-class `vt+0x38` bodies of
`Armor`/`Shield`/`Weapon` were not all read, and a restriction could live
there.

**Unknown.** `actor+0x19c` and `actor+0x1a0`, array indices 1 and 2, which
`Humanoid::Serialize` writes and the take-off arm never addresses.

**Amended.** EXP-0288 (`SAV-EQUIPCALL-554`) refuted the universal actor
wrapper and recompute clauses, "Actor equip is `R0931` followed by recompute
through `+54`; removal similarly recomputes" ([`retracted.md`](retracted.md)).
The wrapper bullet above states the correction. `ITEM-HUMEQ-030` reads the
three per-class `Equip` bodies the Medium clause left unread, and
`ITEM-ARMSLOT-031` addresses the Unknown through the `Armors` `Slot` column.

## Moving items, drops, sacks and pick-ups

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-CMD-007 | Moving an item is one command, `0x22`, with a source code and a destination code, and the ground is one of them. | High / Unknown | ● active (amended, partially retracted) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/), [EXP-0275](../experiments/EXP-0275-consumable-use/) |
| ITEM-DROP-008 | A drop lands where asked only within a Chebyshev distance of 2, otherwise at the dropper's own feet, and is never refused. | High | ● active (amended) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/) |
| ITEM-PICK-009 | A pick-up is all-or-nothing: the whole sack, every item and all the gold, in one act, and nothing refuses it. | High / Unknown | ● active (amended, superseded) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/) |
| ITEM-SACK-010 | A sack is a `Token`, not an actor, an item or a building, and there is one per cell. | High | ● active (amended) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/) |
| ITEM-SACK-011 | A sack does not tick and does not expire; the engine has no such mechanism. | High / Medium | ● active (amended) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/) |
| ITEM-DEATH-012 | Death passes the corpse's container to the sack merge/adopt wrapper, unless the template is an NPC, in which case the inventory is destroyed. | High / Unknown | ● active (amended, partially retracted) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/), [EXP-0134](../experiments/EXP-0134-corpse-worn-armour/), [EXP-0285](../experiments/EXP-0285-whole-item-transfer/) |
| ITEM-SPAWN-013 | Map load calls two further sack makers, a mission `.ini` `"Items"` reader and a random treasure scatter; the claim that no sack comes from the `.alm` is retracted. | High / Medium | ● active (partially retracted, amended) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/), [EXP-0787](../experiments/EXP-0787-unread-e/) |
| ITEM-SAVE-014 | `Item::Serialize` writes the 37-byte Token head, the effect list and a fixed scalar tail; one container per actor and one per sack is serialized. | High | ● active (amended) | [EXP-0079](../experiments/EXP-0079-items-and-sacks/), [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-CARRY-015 | A hero's equipment and backpack cross a mission boundary inside its carried object graph; nothing of a mercenary's crosses. | High | ● active | [EXP-0079](../experiments/EXP-0079-items-and-sacks/) |
| ITEM-PICK-016 | Picking up a sack is one execution path with two entry points: session source 3 for a sack underfoot and order opcode `0x21`, which walks to a named cell. | High | ● active | [EXP-0090](../experiments/EXP-0090-commands/) |

### ITEM-CMD-007

- The dispatcher `R0061` has two switch spaces:
  - orders (`cmd+0x04 >= 1`): opcode−0x14 over 19 direct dwords at
    `L00529`;
  - session commands (`cmd+0x04 == 0`): opcode−2 through a byte index at
    `L00564` into 29 dwords at `L03265`.
- `0x22` is in the second space, arm `L04618`. The decode is confirmed by
  four opcodes published elsewhere landing on their known arms:
  `0x33`/`0x34`/`0x35` the shop's buy/sell/clear, `0x3f` `Shop::SetCap`,
  `0x38` the mercenary hire, `0xbe` the carried-character import.
- Codes, extending `SHOP-TRAY-025`'s list with the one it did not have:
  - source `1` = an equipment slot, `2` = the actor's container, `3` = the
    ground, `4` = a shop;
  - destination `1` = equip, `2` = the container, `3` = the ground, `4` = a
    shop;
  - `4..8` on both sides selects a shop shelf.
- Source 3 does not move anything. It checks that a sack sits on the actor's
  own cell (`R0446`) and refuses with
  `"Invalid pickup order - no sack there."` if not. Otherwise it writes the
  destination index into `[actor+0x7c]+0x1c` and sets `actor+0x50 = 2`, a
  deferred order.
- Using a castSpell item takes order-space `0x25`/`0x26`; not every item use
  does. An ordinary potion reaches session `0x22` destination 1 and
  `Item::Equip`. The cast arm detaches one item, requires its first Effect kind
  `0x29`, and restores only the explicitly failed cell-target admission there;
  this is not a general failure refund. `ITEM-USE-113/114` separate
  reservation, release and cancellation.

**Confidence.** High: the two tables are dumped, the mapping is cross-checked
against four independently published opcodes, and every code test and every
store is a named instruction.

**Unknown.** How `actor+0x50 = 2` becomes the tick's state, on this claim's own
evidence (EXP-0079). EXP-0090 answers it (Amended).

**Amended.** EXP-0275 refuted the universal use and refund clauses, "Using an
item is a different opcode pair, 0x25/0x26" and "puts it back if the cast
fails"; the last bullet replaces them (`ITEM-USE-112/113/114`,
[`retracted.md`](retracted.md)). EXP-0090 (`ITEM-PICK-016`) answers the
Unknown: `R0008` arm 2 walks to `ord+0x0a` and writes `ord+0x08 = 7` on
arrival, `R0016` arm 7 turns that into `actor+0x54 = 2`, and the tick's
arm 2 loots. Contradiction C-6 with `AI-STATE-011` (`retracted.md`, AMBIGUOUS)
is resolved in favour of both claims: they describe one execution path, entered
from opposite ends, and this claim's "deferred order" and that claim's "AI
state" are the same store of the same value into the same field. The entry
point this claim did not have is order-space opcode `0x21`, which names a cell
and walks to it.

### ITEM-DROP-008

- Destination 3 of command `0x22` allocates a fresh container (`L04619`),
  puts the item in it, and unpacks `cmd+0x10` as `destX = low byte`,
  `destY = high byte`.
- Two independent tests follow: `abs(actorCol − destX)` and
  `abs(actorRow − destY)`, each compared against `2` and rejected when greater (`L04620`, `L04621`),
  with no addition between them. The window is a 5×5 square, not a radius.
- Inside it the drop goes to a position built at `(destX,destY)`; outside it
  the same call is made with `actor+0x10`, the actor's own cell.
- Money is dropped by a different opcode, `0x23`, through the same geometry. It
  resolves a `Player` by id (`"Order error: no such Player "` on failure), takes
  that player's first actor as the dropper, refuses an amount `<= 0` or greater
  than `Player+0x38`, debits `Player+0x38`, and calls the same sack routine
  with a null container and the amount as gold.
- Gold on the ground is a field of the sack, not an item, and there is no coin
  object anywhere in the family.

**Confidence.** High: both windows are four named instructions in two arms of
one routine, and the money arm's three refusals and the single debit are named.

**Amended.** `ITEM-311` (EXP-0686, Medium: the Sack deletion through `vt+4` and the meaning of dynamic bit 0 are Medium): the command is not refused, but when the drop cell has no sack and its dynamic plane has bit 0 set, the new Sack is not registered and is deleted with the dropped container, so the item, or the gold of a `0x23` drop, is destroyed. No other cell is searched in the routes read (death `R0871`, item drop, gold drop, script drop-all) and in `R0472`, `R0944`, `R0938`; the callers `L20715`, `L02084`, `L20716`, `L20717` are counted, not read.

**Amended.** `ITEM-315` (EXP-0687, High / Medium): the High reading that a drop lands where asked within 2 did not
hold for the two gold drags made in the EN original, toward a Water cell at distance 2 (L1) and 1 (L2); both Sacks
stood on the dropper's own cell. Either the client sent the dropper's own cell, or the cell it sent lay outside the 5x5
window or differs from the cell the capture shows and the own-cell fallback above applied; the command's cell bytes
were not read.

### ITEM-PICK-009

- `R0448(sack)` credits `sack+0x3c` to the owner's `Player` money
  (`R0449`) and stamps `+0x08 = 1` on every element. It pours the sack's
  entire container into `actor+0x7c` with `R0450`, which moves one unit
  at a time and then destroys the source container. It then nulls `sack+0x40`,
  notifies the clients and deletes the sack.
- The routine has no capacity test, no distance test, no ownership test and no
  per-item selection. The protocol has no "take item *i* from the sack" at all,
  only source code 3, which names a destination slot and takes everything.
- Its two call sites (`callto:` on the repaired table, 2 hits / 2 owners /
  0 orphan) are a command handler `R0430` and the actor tick
  `R0037`. The tick's arm at `L00009` first requires a sack at the
  actor's own cell, unregisters it and unlinks it before looting.
- That arm is selected by the tick's state dispatch on `actor+0x54 − 1`: state
  2 is the pick-up. The byte index at `L01775` has 15 entries
  (`L02934 CMP …,0xe`) over 6 dwords at `L01776`, so states `4..0xc` are on
  the default arm rather than out of range.

**Confidence.** High for the routine and the tick arm: both were read whole, and
the state→arm binding is the dumped table.

**Unknown.** The order writes `actor+0x50 = 2` but the tick dispatches on
`+0x54`; on this claim's own evidence, what carries `+0x50` into `+0x54` is not
established. `ITEM-PICK-016` closes it (Amended).

**Amended.** Superseded by EXP-0090 (`ITEM-PICK-016`, `AI-PROGRESS-034`;
[`retracted.md`](retracted.md)): the named discriminator, and the negative
behind it. The negative was a whole-image `EnumRefs re:` for
`dword ptr [reg + 0x54],<imm|reg>` that returned 198 hits over 99 owners with
9 in orphan or undisassembled code and no actor-module writer storing 2; it
enumerated one store form in one module and reported it as a fact about the
engine, the shape `PROCESS-LOG` names. The discriminator named was the write at
`L01985`, with reading that arm as the whole remaining step. `L01985` is
arm 0 of that table, which clears `+0x54`, and is adjacent to the `JMP` only
because it is the first arm.
The relay is two bytes wide and one routine away: `R0008` arm 2 writes
`ord+0x08 = 7` on arrival, and `R0016` (`AI-PROGRESS-034`), called by
this tick four instructions earlier at `L00086`, writes `actor+0x54 = 2` from
`EBX`. The 15-entry byte index in the last bullet corrects this claim's
narrower reading of the table.

### ITEM-SACK-010

- `Sack 0x44 : Token` (the `CRuntimeClass` at `L02472`), vtable `L04622`,
  19 slots, the shortest in the family: it overrides its destructor and
  `Serialize` and nothing else.
- Its own fields:
  - `+0x04`, a runtime id drawn from `MOVE-ID-016`'s bitmap (`R0936` at
    `L04623`);
  - `+0x3c`, gold;
  - `+0x40`, a container of the same class a unit holds;
  - `+0x1c`, the `Token` value slot that carries `XPvalue` on an actor and
    price on an item, recomputed by `R0937` as `gold + Σ item+0x1c`.
- Three constructors: no-argument (the `CArchive` `CreateObject` thunk), by
  cell, and by cell and an existing container. The last takes the caller's
  container object by pointer (`L04607`) instead of allocating.
- All creation goes through `R0472(pos, container, gold)`, which looks
  the cell up first (`R0446`). When a sack is already there it pours the
  incoming container into it and adds the incoming gold rather than building a
  second. A new sack that fails to register at its cell (`R0938`) is
  deleted and the call returns 0.
- A sack occupies a cell in the world's own sack registry `[L04624]`. It is
  not in the actor tick list `[L00240]`.

**Confidence.** High: the class record, the vtable extent, the three
constructors and the merge-or-create routine are all read at instruction level,
and the per-cell rule is the routine's own first act.

**Amended.** Contested by `MOVE-TICK-014` (contradiction C-2 in
`docs/REGISTRY-LOG.md`). That claim lists sack creation `R0003` among the
callers of the tick-list insert `R0411` and counts Sacks as members of
`[L00240]`. This claim reads sack registration as a direct id-allocator
call with no list insert (`ITEM-SACK-011`). Both readings stand.

**Amended (EXP-0624).** Contradiction C-2 is resolved for this claim's side on
the `R0003` insert path, High (`MOVE-187`): the insert `R0003` makes
at `L16998` adds a Unit built by `R0501` from `new(0x198)`, not a Sack, and
none of the six callers of the insert `R0411` adds a Sack. `R0941` gives
a Sack its id with no list insert; its three direct callers are listed, and the
`CreateObject` constructor `L16999` is read (`SAV-1368`). That no Sack is in
the list `[L00240]` by another append is Medium (`MOVE-187`).
`MOVE-TICK-014`'s Sack clause is partially retracted in
[`retracted.md`](retracted.md).

### ITEM-SACK-011

- `Sack vt+0x14` and `vt+0x18`, the two slots `SESS-TICK-004` shows the loop
  invoking on every actor, are `R0939` and `R0940`: seven bytes
  each, prologue and `RET`.
- A sack never enters the loop. `R0941` calls the id allocator
  `R0936` directly, without the `R0411` AddTail every actor
  creator uses (`MOVE-TICK-014`), and `R0942` appends it to the sack
  manager's own list instead.
- There is no timer field, no stage byte and no destroy-on-age path. A sack is
  created, merged into, and destroyed once, by a pick-up (`ITEM-PICK-009`).
- `SAV-OBJ-016`'s corpus progression "sacks 4/4/3/2" is therefore looting,
  which is how that claim's own Medium clause reads it; a gloss calling it
  decay is wrong.

**Confidence.** High that a sack does not tick: the two stubs are their whole
bodies, and the absence from the tick list is a positive reading of the sack's
own registration routine, not a failure to find something. Medium that no other
container ages it: the enumeration is `callto:` over the sack's destructor, its
registration and the create-or-merge routine (1, 1 and 6 hits, 0 orphan), which
cannot see a wholesale sweep of the manager's list that this experiment did not
identify.

**Amended.** Contested by `MOVE-TICK-014` (contradiction C-2 in
`docs/REGISTRY-LOG.md`), which names sack creation `R0003` as a tick-list
inserter and counts Sacks as members, while this claim reads `R0941`
calling the id allocator directly. `MOVE-TICK-014` itself also lists
`R0941` among the direct allocator callers with no list insert. Both
readings stand.

**Amended (EXP-0624).** Contradiction C-2 is resolved for this claim's side on
the `R0003` insert path, High (`MOVE-187`): none of the six callers of the
tick-list insert `R0411` inserts a Sack. That no Sack enters the actor tick
walk is Medium: other appends to `[L00240]` are not traced (`MOVE-187`).
A Sack's id is released by the Sack destructor `L17000` (`SAV-1370`).

### ITEM-DEATH-012

- `R0208` has one caller, the actor tick `R0037` at `L01924`.
  It sets `actor+0x50 = actor+0x54 = 0x10` and leaves the world.
- It unequips `actor+0x78` into the container unconditionally, and unequips
  `actor+0x74` only if the weapon's own `Data.bin` parameter 15 is non-zero
  (`L04625` passes parameter index `0xf` to `R0476` and tests the returned dword against zero).
- Four instructions, `L04626`…`L04627`, then dispatch `actor->vt+0x44`,
  which on both humanoid classes empties all twelve worn armour fields into the
  same container (`ITEM-CORPSE-034`). A person's corpse drops its armour too.
- It then computes a suppression flag: `CString::Find` of the literal `"NPC"`
  (`L04628`) in the template's name at `[actor+0x3c]+4` (`L04629`,
  `SETNZ`), OR'd with `Player+0x5c != 0` in multiplayer.
- When the flag is set, the whole container is deleted (`R0943` at
  `L04630`) and replaced by an empty one before anything is dropped. A dead
  mercenary, whose templates are `MERC-LEVEL-005`'s `NPC%02d_%d`, leaves
  nothing.
- Gold is rolled only for `typeID > 0x40`, from parameters
  `0x26`/`0x27`/`0x28` (`HERO-KILL-027`'s three treasure columns).
- A sack is built by `R0871` → `R0944(actor+0x10, container, gold)`
  iff the container is non-empty or gold is non-zero, and the corpse is then
  given a fresh empty container (`L04631`).
- Only a newly created Sack receives the same container object; an existing
  Sack drains it through `R0450` and deletes it (`ITEM-GROUNDMOVE-130`).
  Whole/split/merge Item identity depends on the helper predicates. Weapon
  unequip also changes its owned Spell (`ITEM-SPELLMOVE-132`).

**Confidence.** High for every clause stated here: each is a named instruction,
and the `"NPC"` literal is dumped from its own address. The "one routine read
whole" warrant that carried the grade is withdrawn: the routine held an unread
virtual call.

**Unknown.** The meaning of the weapon's parameter 15 was graded Unknown;
`ITEM-SUIT-035` closes it: its shipped title is `sutableFor`.

**Amended.** Two corrections ([`retracted.md`](retracted.md)). EXP-0134
(`ITEM-CORPSE-034`) refuted the completeness warrant "one routine read whole":
the published sequence stepped over `L04626`…`L04627`, the
`actor->vt+0x44` dispatch in the third bullet. EXP-0285 (`ITEM-GROUNDMOVE-130`)
refuted the unconditional container-identity sentence, "The sack receives the
same object the actor was carrying — identity, not a copy"; the last bullet
replaces it.

### ITEM-SPAWN-013

- `EnumRefs callto:R0472` on the repaired table: 6 hits, 5 distinct owners, 0
  in orphan or undisassembled code. This claim listed the owners as
  `R0944` (the wrapper both drop arms and death use), the two arms of
  command `0x23`, `R0945` and `R0946`; `ITEM-SPAWN-026` holds the
  corrected membership.
- `R0945` and `R0946` are both called by `R0512`, the
  map-load routine `SESS-LOAD-009` read whole, and neither is in the `.alm`
  walker.
- `R0946` reads a section the image names with the literal `"Items"`
  (`L04632`) through `R0475`, builds each entry out of `Data.bin`
  (`L02110`, `R0947`) and drops it as a sack at the coordinates the
  entry carries. What `R0512` is parsing at that point is
  `World\Mission\<n>.ini`, which `PARTY-SESSION-008` measured as not shipping
  in either root.
- `R0945` scatters random treasure: `n` sacks (default
  `max(10, (W·H/400)/2)`) at cells `10 + rand()%(dim−20)`, each holding
  `rand()%3` items drawn by the shop's own generator at a 500 ceiling, and
  `100 + rand()%400` gold if it came out empty.
- The scatter is called a second time from `R0948`, the sack manager's
  per-call pass, multiplayer only (`[L00285]+0x0c != 0`), on a
  `rand()%20 < 2` roll, topping the map up to `W·H/400` live sacks.

**Confidence.** High for the enumeration figures and each owner's reading: the
enumeration is complete on the repaired table with `.rdata` slots included,
each owner was read, and the `"Items"` literal is the routine's only string
operand, from `StrDump fnstr:`. Medium that the `"Items"` entries are items
rather than something else the same section can hold: the per-entry parameter
slots were read as a shape, not matched against a shipped file, because none
ships.

**Amended.** EXP-0128 (`ITEM-SPAWN-026`, `ITEM-SPAWN-027`;
[`retracted.md`](retracted.md)) refuted the headline "Five things in the image
make a sack, and none of them is the `.alm`", the exclusivity clause, and the
conclusion "map-authored loot exists, in the mission `.ini` and not in any
`.alm` record set". The same `callto:R0472` enumeration, re-run, returns the
same 6 hits / 5 owners / 0 orphan with a different membership: `R0461`,
reached only from the `.alm` loader `R0128` and ungated there, calls the
sack maker at `L02084` and is not in this claim's list; counting the two arms
of command `0x23` as two owners filled the fifth slot. Map-authored loot is in
the `.alm`, in the type-8 section (`ALM-SACK-065`). The reading of
`R0946` and of the `.ini` stands; that it is the only authored source
does not. The map-load call site of `R0945` is gated too, on
`server+0x120`, which makes the random scatter multiplayer-only at both sites
(`ITEM-SPAWN-027`).

**Amended.** `ITEM-423`: the random function includes its upper bound. So a random sack holds 0 to 3 items and not 0 to 2, gold is 100 to 500 and not 100 to 499,
the cells run from 10 to size - 10, and the top-up is drawn in 2 of 21 parts and not 2 of 20.

### ITEM-SAVE-014

- `Item::Serialize` (`R0949`) writes the shared 37-byte
  `Token::Serialize` head `R0950` (`SAV-TOKEN-034`), the effect list at
  `+0x20` (`R0951`), then `u16 +0x40`, `u16 +0x42`, `u8 +0x44`,
  `u8 +0x45`, `u8 +0x46`, `u16 +0x48`, `u16 +0x4a`, `u8 +0x47`, in that order,
  storing and loading. The load arm then resolves the definition
  (`ITEM-DEF-002`).
- The effect list writes a u32 count followed by archive object references in
  list order. It loads by clearing, then appending the same count in archive
  order.
- One `Effect` body is the 37-byte Token head, then u8 kind, u8 mode, u32
  operand and u8 Token `+0x0c`: 44 bytes total. Transient Effect `+0x44` is not
  stored.
- `Armor`/`Shield`/`Weapon` each call Item first and add their own tail; Weapon
  also writes its owned Spell reference.
- The container's serializer is `R0952`: the `CObList` elements
  (`R0953`), then `+0x1c`, then `+0x20`. Insert index and load are
  stored, not recomputed.
- `Sack::Serialize` writes the head, `+0x3c`, then the container.
- `Unit::Serialize` (`R0210`) writes `actor+0x74` and `actor+0x78` as
  object references and, guarded on non-null, the container.
  `Humanoid::Serialize` (`R0954`) adds a raw 24-byte block at `+0x1cc`,
  the twelve slots `actor+0x198+4i` for `i = 1..12`, and one more reference at
  `+0x1e4`.
- `callto:R0952` = 3 hits / 2 owners / 0 orphan: the actor's two arms and the
  sack's. Exactly one container per actor and one per sack is serialized.

**Confidence.** High: the serializer bodies and field orders are complete, and
the Effect and list store/load arms agree.

**Amended.** EXP-0225 (`ITEM-EFFSAVE-077`) narrowed the shared Item-head
extent. This claim had retained `SAV-OBJ-014`'s retracted 16-byte head extent
after `SAV-TOKEN-034` had established 37 bytes ([`retracted.md`](retracted.md));
the first 16 bytes are a prefix, not the head's extent. Every Item tail field,
container member and enclosing actor/sack relation stands.

### ITEM-CARRY-015

- `PARTY-CARRY-005` established that what crosses is a single `WriteObject` on
  one actor plus sixteen bytes of `Player` scalars.
- `WriteObject` invokes that actor's own `Serialize`. For a hero that is
  `Human::Serialize → Humanoid::Serialize → Unit::Serialize` (`ITEM-SAVE-014`),
  which writes both hand slots, all twelve armour slots and the entire
  container as nested objects of the same graph. Equipment and backpack ride
  inside the carried blob.
- `PARTY-LOSS-006`'s strip list (three sub-objects freed, five fields zeroed,
  two pools refilled) touches none of them: `+0x74`, `+0x78`, `+0x7c` and
  `+0x198…+0x1e4` are not in it.
- A mercenary is in the same C++ family and its `Serialize` would write the
  same fields, but it is never a root and never reachable from one
  (`PARTY-MERC-007`: the graph has one root, and the `Player` is not in the
  blob). Nothing of a mercenary crosses except `MERC-DEATH-006`'s fifteen pool
  integers.
- A mercenary that dies first leaves nothing on the ground either, because its
  template name matches `ITEM-DEATH-012`'s `"NPC"` test.
- One party therefore has two persistences: the hero as an object graph with
  its gear inside it, the squads as counts. A consumer that treats them alike
  gets the mercenaries wrong.

**Confidence.** High: the chain is three serializers read whole plus one
published single-root claim, and the non-membership of the item fields in the
strip list is a comparison of two enumerated field lists.

### ITEM-PICK-016

- Order-space opcode `0x21`, arm `L04633`, looks a sack up at an arbitrary
  cell `(cmd+0x0a, cmd+0x0c)` in the world sack registry `[L04624]` via
  `R0955`. It refuses with `"Sack not found at "` (`L04634`) when there
  is none, writes the destination slot `cmd+0x0e` into `[actor+0x7c]+0x1c` as
  `ITEM-CMD-007`'s source-code-3 arm does, and calls
  `R0010(actor, col, row)`.
- `R0010`'s whole body is seven stores, among them `actor+0x54 = 0`
  (`L00021`), `ord+0x50 = 0`, `actor+0x50 = 2` (`L00022`),
  `ord+0x0a = (row<<8)|col` (`L00023`) and `ord+0x08 = 0` (`L00024`).
- The relay then runs in four hops:
  1. `R0008` arm 2, the only consumer of `actor+0x50 == 2`, compares
     `ord+0x0a` against the actor's own cell (`R0019(actor+0x10)`). Not
     there: `ord+0x08 = 1`, walk. There: `ord+0x08 = 7` (`L00025`).
     the `re:` search for an 8-bit store of the immediate `0x7` to a `+0x8` field is 1 hit / 1 owner / 0 orphan, so
     nothing else writes that value.
  2. The actor tick calls `R0016` four instructions before it
     dispatches (`L00086` vs `L00538`).
  3. That routine's pending-order arm 7 (`L00549`) sets `actor+0x54 = 2`
     from `EBX`, live since `L00541`.
  4. The tick's own switch sends `actor+0x54 == 2` to `L00009`, the arm of
     `ITEM-PICK-009`: sack at the actor's cell, unregister, unlink,
     `R0448`.
- On the next tick arm 7 finds `+0x54` already 2 and completes:
  `actor+0x50 = 0xc`, `ord+0x08 = 0`, `ord+0x50 = 1`.
- Session-space source 3 and order-space `0x21` are the same mechanism with and
  without a walk. The "precondition" `grpAI+0x20 == 0` is what the dispatcher
  establishes for every commanded set (`AI-CMD-033`), not a state the player
  must contrive.
- Contradiction C-6 dissolves: `ITEM-CMD-007` and `AI-STATE-011` read the same
  path from opposite ends.

**Confidence.** High. Each of the seven stores, each of the four hops and both
range tests is a named instruction. The alternative is enumerated away: a
second path would need a second `actor+0x50 == 2` consumer, and
`callto:R0008` is 2 / 2 / 0 with one caller dead (`AI-DEAD-035`); or a second
`actor+0x54 = 2` writer, and the whole-image register-store sweep is 120 hits /
67 owners / 9 in orphan code, of which exactly one can carry a 2 because `EBX`
is 2 only between `L00541` and `L00115`.

## Weapon numbers and damage columns

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-SCALE-017 | A weapon's numbers are its `Data.bin` row's columns times one factor per attribute, each factor the product of a shape record and a material record. | High | ● active (partially retracted) | [EXP-0105](../experiments/EXP-0105-damage-fold/), [EXP-0106](../experiments/EXP-0106-weapon-columns/) |
| ITEM-DMGCOL-018 | An item's displayed damage and the pair it puts into the actor's combat block differ: the item holds `(base, spread)`, not the row's `(min, max)`. | High | ● active (partially retracted) | [EXP-0105](../experiments/EXP-0105-damage-fold/), [EXP-0106](../experiments/EXP-0106-weapon-columns/) |
| ITEM-LADDER-019 | The nine doubles of a shape or material record sit at `record + 0x20 + 8j`, fixed by the record stride `0x68`. | High | ● active | [EXP-0106](../experiments/EXP-0106-weapon-columns/) |
| ITEM-DMGFACT-020 | The weapon damage factor is the column the game names `@.damage`, at `record+0x40` = `f64[4]`, and a shape factor is never 1. | High | ● active | [EXP-0106](../experiments/EXP-0106-weapon-columns/) |
| ITEM-WEAPCOL-021 | The `Weapons` row's slot-to-title map is `slot i = title i+1`, anchored by four instruction-level uses; `Weapon::Equip` has three arms on slot 5. | High / Unknown | ✔ promoted (amended) | [EXP-0106](../experiments/EXP-0106-weapon-columns/), [EXP-0495](../experiments/EXP-0495-weapon-attack-tail/) |
| ITEM-PANEL-022 | The item panel draws a weapon's damage line from the weapon's own two bytes as `[base, base+spread]`, composed the way the character sheet does. | High / Unknown | ● active (partially retracted) | [EXP-0106](../experiments/EXP-0106-weapon-columns/) |

### ITEM-SCALE-017

- `R0856(this = weapon, arg = def row)` looks up the shape record
  `L04635[item+0x45]` and the material record `L02110[item+0x46]` and
  writes six values:
  - `w+0x60` from runtime column 6 and `w+0x61` from column 7, both through the
    `+0x40` double;
  - `w+0x52` from column 8 through `+0x48`;
  - `w+0x6a` from column 9 through `+0x50`;
  - `w+0x4a` from column 3 through `+0x38`;
  - `w+0x48` from `+0x60 x +0x60` with no column and no rounding addend;
  - `w+0x50` from column 0xb verbatim, or 1 when that column is -1, through no
    factor at all.
- Names are parsed by `R0665`: `R0956` writes `item+0x45` from
  the 5-row table, `R0957` writes `item+0x46` from the 16-row one, and
  `R0666(L04593, remainder)` writes the row index `item+0x0c`. The
  grammar is a leading shape word, then a leading material word, then the rest
  as the Weapons row.
- The ten chargen literals resolve 10/10 on both roots.
- The runtime ladder is `+0x20 + 8j` with `f64[j] = title[j+1]`
  (`ITEM-LADDER-019`). `Common`'s `@.damage` is 0.2000, not 1.0, so a name
  carrying no leading shape word yields one fifth of the row's columns rather
  than the row's own numbers (`ITEM-DMGFACT-020`).

**Confidence.** High for the fill, the name parse and the 10/10 resolution: the
routine is read whole, and each factor is a named `FMUL` at a fixed
displacement. The ladder and every factor value derived from it are refuted.

**Amended.** EXP-0106 refuted two clauses, corrected in place
([`retracted.md`](retracted.md)). The runtime ladder was published as
`+0x28 + 8 x (title - 2)`; the record is `0x68` bytes
(the stride multiply by `0x68` at `L04636`) and nine doubles at `+0x28` would end past it
(`ITEM-LADDER-019`). The two collection labels were swapped: `L02110` is
Materials and `L04635` the shape/tier table, which `DAT-OBJ-002` and
`SHOP-PRICE-011` had already published. The old rationale, pinned by five uses
landing on titles 4/5/6/7/9 in order, was the defect: ordering is invariant
under a uniform shift, so it fixes the ladder's spacing and never its origin.

### ITEM-DMGCOL-018

- The row ships `@.physicalMin` and `@.physicalMax` (runtime columns 6 and 7).
  After `R0856` the item carries `w+0x60 = round(min x f)` and
  `w+0x61 = round(max x f) - w+0x60`.
- The second byte subtracts the first: `L04003` reads the byte at `w+0x60`
  then `L04004` does a floating-point subtraction, with `w+0x60` re-read as an already-rounded unsigned
  byte. The item holds `(base, spread)`, not `(min, max)`.
- For a single equipped weapon the two encodings carry the same information and
  a consumer cannot tell them apart. They diverge once a second contributor
  exists, because `R0846` sums bases into `+0xb4` and spreads into
  `+0xb5` separately, so two sources' maxima never add (`HERO-FOLD-035`).
- Weapons row 0 is `BareHands` (`1..2`, attackType 3), and no instruction in the
  mapped image names it (`HERO-BARE-037`). It is a monster's `EquipItem` value
  and never a hero's default.
- Worked values: the factor is 0.2, so `Iron Short Sword` carries (5, 3), its
  `+0x52` is 5, and `Uncommon Steel Two Handed Sword` carries (13, 13)
  (`ITEM-DMGFACT-020`).

**Confidence.** High for the encoding: the subtraction is two named
instructions, the re-read's width is on the instruction itself, and
`ITEM-PANEL-022` adds a fourth independent kill of `(min, max)`. The worked
values first published are refuted. They were re-executed from both roots' own
`Data.bin` by a committed probe; the probe was faithful, the ladder it
re-executed was wrong, and reproducing an error on two roots looks like
corroboration.

**Amended.** EXP-0106 and owner measurement on the shipped game refuted the
worked values ([`retracted.md`](retracted.md), `ITEM-DMGFACT-020`): factor 1.0,
`Iron Short Sword` (23, 17), `+0x52` 1, and `Uncommon Steel Two Handed Sword`
(59, 58). The last bullet gives the corrected values. The encoding half stands.

### ITEM-LADDER-019

- `R0958` → `R0959` is the `GetAt` both scale collections use. It
  strides the record by `0x68` (the stride multiply by `0x68` at `L04636`, the same size
  `DAT-OBJ-002` publishes).
- The serialized record is a name plus `0x48` bytes = nine f64, so the head is
  `0x68 - 0x48 = 0x20` and `f64[j]` sits at `record + 0x20 + 8j`.
- The image reads seven of them, and the population is complete:
  - `+0x30` by the three price routines
    `R0960`/`R0961`/`R0962` and by the shop window
    `R0963`;
  - `+0x38`, `+0x50` and `+0x60` by all three item fills;
  - `+0x40` and `+0x48` by the weapon fill alone;
  - `+0x58` by the armor and shield fills alone.
- Group A ships 11 titles for one name and nine doubles, so one title has no
  slot. The six semantic uses fix the correspondence as `f64[j] = title[j+1]`.
  The two identically-zero doubles are then `Abbreviation` and `Materials`, two
  non-numeric CSV columns, and `Level` is left unserialized.
- Field-to-table pairing is a bound check, not a guess: the comparison with `0xf` at `L04637`
  is applied to `item+0x46`, and `L02110` is the 16-row table, so `+0x46` is
  the material. `+0x45`, written by `R0956`, which searches
  `this + 0x14` = `L04635`, is the shape.

**Confidence.** High. The origin is fixed by an immediate rather than by a fit,
and the rival is impossible rather than merely unsupported: `+0x28 + 8j` puts
`f64[8]` at `+0x68`, past the end of a `0x68`-byte record, while `+0x60` is
read by three routines. Two further discriminators agree. `+0x58` is read by
the two armour fills and never by the weapon, which only a correct ladder
explains. Under the rival the `Price` factor is `0.0000` on all 21 shipped
rows, so every item in the game would cost 0 against `SHOP-MISSION-020`'s
measured 4-of-367. The read population comes from `EnumRefs re:` over
`FMUL`/`FLD` with a record-shaped displacement on the repaired table: 101 hits,
0 in orphan or undisassembled code. It is blind only to a factor loaded through
a register-held address, which none of these is.

### ITEM-DMGFACT-020

- `Common` carries 0.2000 and `Iron` 1.0000. The shipped `Iron Short Sword`
  (shape `Common`, material `Iron`, row `Short Sword`, columns 6,7 = `23, 40`)
  resolves to factor 0.2 and carries:
  - `+0x60 = ftol(23 x 0.2 + 0.5)` = 5;
  - `+0x61 = ftol(40 x 0.2 - 5 + 0.5)` = 3;
  - `+0x52` = 5, `+0x6a` = 0, `+0x50` = 1, price 250.
- The values are identical on both roots, whose `Data.bin` files differ byte
  for byte.
- The other nine chargen literals: `Uncommon Bronze Axe` (5,6),
  `Uncommon Bronze Mace` (4,5), `Bronze Pike` (4,4),
  `Uncommon Wood Short Bow` (3,2), `Uncommon Steel Two Handed Sword` (13,13),
  `Uncommon Steel Axe` (10,11), `Uncommon Steel Mace` (8,9),
  `Uncommon Steel Pike` (9,9), `Uncommon Magic Wood Short Bow` (7,7).
- The `Weapons` columns are on a different scale from every quantity they
  meet: a row ships 23..40, the item carries 5..8, and a hero's own bare pair
  is 0..3 over the whole legal Body range. Only the scaled numbers are
  commensurable with a stat.
- `w+0x48 = ftol(MagCap_shape x MagCap_material)` is 0 for anything iron, which
  makes `SHOP-MAGIC-007`'s reject-and-redraw reachable. Under the superseded
  ladder every material read at least 1.0 and nothing was ever unenchantable.

**Confidence.** High. Each figure is a re-execution of `R0856` on
`ITEM-LADDER-019`'s ladder over both shipped roots, and the discriminating
evidence is `ITEM-LADDER-019`'s, not a fit. The clause this replaces was also
High and also re-executed by a committed probe; the difference is that the
ladder underneath this one is fixed by a record size rather than by an
ordering.

### ITEM-WEAPCOL-021

- Group C ships 18 titles for a name and 17 slots, with no spare, unlike group
  A, so `slot i = title i+1` exactly. Four independent uses land on it:
  - slot 5 `@.attackType`: `R0850` reads it at `L04005` and branches
    compares it with `0xa`, `0xb` and `0xc`; the shipped value set is
    `{1,2,3,4,5,11,-1}`;
  - slot 0xb `@.range`: the fill's `w+0x50`; `Weapon::Equip` does
    `actor+0x12c += w+0x50 - 1` at `L04638`, which is `UNIT-COMBAT-006`'s
    reach term;
  - slots 0xc/0xd `@.charge`/`@.relax`, assigned to `actor+0x134`/`+0x135` at
    `L04639`/`L04640`;
  - slot 0xe `2 handed`: the comparison of the dword with `2` at `L04641`, the
    shield-removal gate.
- So slots 6 and 7 are `@.physicalMin`/`@.physicalMax`, and slots 2/3/8/9 are
  `Price`/`weight`/`@.toHit`/`#.deIrnce`.
- `Weapon::Equip` has three arms on slot 5, not one:
  - `< 0xa` is melee and adds `w+0x60`/`w+0x61` into `actor+0xf4`/`+0xf5`;
  - `== 0xb` and `== 0xc` add the same two bytes into `actor+0xf9`/`+0xfa` and
    assign the kind byte `+0xfb` to 1 or 2.
- The shipped `Flame Thrower` (`@.attackType` 11) therefore feeds the second
  damage component, not the first, and its type is never written to
  `actor+0xb6`.
- The melee arm also assigns `actor+0xf9/+0xfa/+0xfb` from
  `w+0x65/+0x66/+0x67`.

**Confidence.** High for the slot map: four uses, each a different instruction
on a different field, and the title list has no spare entry to absorb a shift,
unlike group A's ladder. High for the three arms, read from one listing.

**Unknown.** The complete first-SAVE lifecycle of `w+0x65/+0x66/+0x67` outside
the bounded producers in ITEM-157 through ITEM-159.

**Amended.** ITEM-157 locates the embedded initializer that writes three zero
bytes in the name and direct-code Weapon constructors. ITEM-158 preserves the
local fill no-store result. ITEM-159 identifies the copy and archive carry
paths. These replace the unlocated-producer Unknown, not the slot map or
equipment arms (EXP-0495).

### ITEM-PANEL-022

- `R0808` reads the equipped weapon at `actor+0x74` and appends two
  attributes through `R0917`, a ten-instruction appender that stores a
  `(tag, value)` byte pair at `this+0x0c + 2 x this+0x09`:
  - `L04642` reads the byte at `+0x60` as tag 0x0d;
  - `L04643` reads the byte at `+0x61` as tag 0x0e.
- The whole block is gated on `L04644`/`L04645`: a weapon with zero spread
  draws no damage line at all.
- `R0964` formats the list through a byte index table at `L04646`
  into the jump table at `L04647` (index = tag - 1, bounded by a comparison with `0x32`).
- The `0x0d` arm at `L04648` consumes both pairs. It prints the base with the
  format at `L04649`, steps over the next tag byte, does
  adds the spread to the base at `L04650` and prints the one at `L04651`. The item shows
  `[base, base+spread]`, and tag `0x0e`'s own table entry is the default arm,
  unreachable.
- The shipped `Iron Short Sword` therefore draws `5-8` while its `Data.bin` row
  ships `23..40`.
- This is a fourth independent kill of the `(min, max)` reading, alongside the
  resolver's roll, the fill's `FSUBP` and the hero sheet's `ADD`
  (`HERO-SHEET-038`), and the first that involves no inference from the hero
  path.

**Confidence.** High. Every hop is read at instruction level, and the two
format strings are dumped from `.rdata`. The tag tables are read out of the PE
by `tools/weaponcols -mode tags` rather than from a disassembler, because the
bytes have no containing function. The `0x0e`-is-unreachable clause is the one
inference: it follows from the `0x0d` arm consuming two pairs and from
`R0808` being the only site that emits `0x0d`, on an `EnumRefs disp:61`
of 25 hits over 15 owners with 0 in orphan code.

**Unknown.** The label text, which comes from `[L04369]+0x1d8`. It is the
same string the character sheet's damage line uses, so the two surfaces are
labelled identically, but the string itself is a resource and was not
resolved.

**Amended.** The clause that `R0808` is the only site that emits `0x0d`
is partially retracted ([`retracted.md`](retracted.md), ITEM-211). The Weapon
packer `R1033` also writes `(0x0d, +0x60)` then `(0x0e, +0x61)` through
`R1030` when `sutableFor` bit 0 is set (`L16542..L16543`). Both writers
emit `0x0e` only after `0x0d` or after an elemental pair, so the unreachable
default-arm reading and the `[base, base+spread]` display stand.

## Appearance word

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-APPEAR-023 | `item+0x40` is the appearance word, assembled from three of the item's own bytes plus a kind rather than stored. | High / Unknown | ● active | [EXP-0115](../experiments/EXP-0115-held-item/) |
| ITEM-APPEAR-024 | A worn slot whose `graphics\inventory\` sheet is missing posts `"Invalid item weared "` to the map message line for five seconds, and only while the `-trace` switch is set. | High | ● active (amended) | [EXP-0115](../experiments/EXP-0115-held-item/), [EXP-0408](../experiments/EXP-0408-price-message-line/) |
| ITEM-APPEAR-025 | The appearance `u16` has a second reader, which consumes field D alone, so field C reaches the drawn figure only through the sheet name. | High / Medium | ● active | [EXP-0119](../experiments/EXP-0119-figure-compositor/) |

### ITEM-APPEAR-023

- `ITEM-CLASS-001` records `Item::Item` zeroing `+0x40`. Five routines then
  write it, all with the result of the same builder, `R0667`
  (`EnumRefs callto:R0667` = 5 hits / 5 owners / 0 orphan): `R0891`
  (`L04652`), `R0890` (`L04653`), `R0888` (`L04654`),
  `R0889` (`L04655`) and `R0887` (`L04656`).
- Every site pushes the same four things in the same order: `item+0x0c`,
  `item+0x46`, `item+0x45`, then a kind.
- The builder, twenty-one instructions, returns
  `((item+0x46) << 12) | (kind << 8) | ((item+0x45) << 5) | (item+0x0c)`, each
  input masked to a byte first.
- `item+0x0c`, which `ITEM-CLASS-001` names as the definition row index, is the
  low five bits that `HERO-APPEAR-052`'s list is indexed by. `item+0x46` is
  `HERO-APPEAR-043`'s `material.reg` index. The kind is the equipment slot
  (`HERO-APPEAR-050`). `item+0x45` is three bits nothing here names.
- Because the builder masks to a byte and `OR`s rather than shifting into
  disjoint fields, a `+0x0c` above 31 would corrupt the `+0x45` field.

**Confidence.** High: all five call sites and the builder are read at
instruction level, and the argument slots are fixed by five sites pushing
identically rather than by one.

**Unknown.** What `item+0x45` means, and whether any shipped definition row
index exceeds 31.

### ITEM-APPEAR-024

- `R0965` calls `R0886` for the slot's seven-digit name
  (`L04657`) and composes `graphics\inventory\` (`L04658`) + name + `.16a`
  (`L04659`). It tries to open it (`R0535` at `L04660`) and returns
  1 when it cannot (`L04661`).
- The `0x76` message arm reaches the check only while `[L04662]` is
  nonzero, and only the `-trace` switch sets it (`MISSION-MSGPOST-058`):
  `L04663` tests the dword at `L04662` against zero and jumps to `L04664` when it is zero, skipping the name,
  the check and the post. Under the switch it calls the check per slot
  (`L04665`). On a true result it formats `L04666`,
  `"Invalid item weared "`, into the map message line's post `R0588`
  (`MISSION-MSGLINE-056`) with the grey ramp `L03668` and a 5000 ms lifetime
  (`L04667`..`L04668`).
- Weared is the engine's own word for the twelve slots.
- `graphics.res` ships 416 `inventory/` nodes, all `.16a`, identical in count on
  both roots. That is a different tree and a different container from the 928
  `.256` figure sheets of `SPR256-EQUIP-042`, addressed by the same name.

**Confidence.** High: the composition, the open, the polarity of the return,
the trace gate and the message call are named instructions, and the node counts
are exact archive measurements on both roots.

**Amended.** EXP-0408 (`MISSION-MSGPOST-058`) narrowed the display clause
([`retracted.md`](retracted.md)). The headline read "makes the engine show
`"Invalid item weared "` on screen for five seconds". Without `-trace` a
missing sheet posts nothing.

### ITEM-APPEAR-025

- `ITEM-APPEAR-023` and `HERO-APPEAR-049` established the word's four fields
  and that `R0886` formats all sixteen bits into a sheet name.
- The second reader is `R0898` (`HERO-FIGURE-060`). Its first two
  instructions are `R0898`, which reads the byte at `+0x6`, and
  `L04669`, which masks it with `0x1f`: field D and nothing else. There is no shift, no
  second mask and no other read of `[ECX + 0x6]` in the routine, which is read
  end to end.
- It uses D to name a body and decides from that name which of the two held
  layers is painted last.
- On the whole figure path, field C (`item+0x45`) is consumed only by being
  spelled into the `%02d%02d%1d%02d` / `%02d%02d%03d` file name. A consumer that
  gets C wrong loses a sheet, not a behaviour.

**Confidence.** High for the second reader's field use: one routine read end to
end, both instructions verified against raw bytes on both roots. Medium, and
scoped, for "field C affects nothing else": the statement is about the figure
path (the compositor, the frame selector and this predicate), not the whole
image. `disp:45` is too common a displacement to carry an image-wide absence;
`docs/INSTRUMENT.md` rule 4 requires it be reduced by the field's width first,
which was not done.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

## Authored sacks and item codes

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-SPAWN-026 | A sack has a sixth origin, the `.alm`, and on a single-player campaign map it is the only one that runs at load. | High | ● active | [EXP-0128](../experiments/EXP-0128-alm-items-section/) |
| ITEM-SPAWN-027 | The random treasure scatter runs on multiplayer maps only, at both of its call sites, so a campaign map has authored sacks and no random ones. | High | ● active | [EXP-0128](../experiments/EXP-0128-alm-items-section/) |
| ITEM-OWNED-028 | A `.alm` type-8 record whose `+0x04` is non-zero is not a sack: it stocks an actor that already exists. | High / Medium | ● active (amended) | [EXP-0128](../experiments/EXP-0128-alm-items-section/) |
| ITEM-CODE-029 | An authored item is a packed `u16`, and its bits 8..11, the nibble below the top one, pick the C++ class. | High / Unknown | ● active (amended) | [EXP-0128](../experiments/EXP-0128-alm-items-section/) |

### ITEM-SPAWN-026

- `EnumRefs callto:R0472` on the repaired table with `.rdata` slots included
  returns 6 hits, 5 distinct owners, 0 in orphan or undisassembled code. The
  owner set is `R0945`, `R0461`, `R0946`, `R0944`
  and `R0061` (twice, the two arms of command `0x23`).
- `ITEM-SPAWN-013` published the same 6/5/0 figures with a different
  membership: it named the two arms of `0x23` as two owners and did not name
  `R0461` at all.
- `R0461` has one caller, `L02208` inside the `.alm` loader
  `R0128`, and there is no gate on it. It walks the type-8 record list
  at `map+0x2dc` and calls the sack maker at `L02084` (`ALM-SACK-065` has the
  grammar).
- Map-authored loot is in the `.alm`, in the section `ALM-TRIG-050` measured
  the shape of and EXP-0080 read as spellbook payload.
- The `.ini` path `ITEM-SPAWN-013` describes is real and correctly read.
  `R0475` is a text parser (`L04670` passes `0x3d` = `=`,
  `L04671` passes `0x7b` = `{`) filled by `R0966`, which is
  `CStdioFile::Open(path, 0x4020)` splitting on `[` and `;`. Its file does not
  ship (`PARTY-SESSION-008`), so it contributes nothing to a shipped campaign.
- The other three origins are unchanged: the drop/death wrapper, the two arms
  of command `0x23`, and the random scatter, which `ITEM-SPAWN-027` shows never
  runs on a campaign map.

**Confidence.** High: one call enumeration, complete on the repaired table with
0 orphan hits, and every owner read. The missing owner is a `CALL` immediate in
a routine whose own single call site is a `CALL` immediate in the map loader,
so no enumeration instrument is needed to see either.

### ITEM-SPAWN-027

- `ITEM-SPAWN-013` reads the map-load call site as ungated and only the second,
  in `R0948`, as multiplayer-gated. The map-load site is gated too:
  `L04672` tests the dword at `+0x120` against zero and `L04673` jumps to `L04674` when it is non-zero, skipping
  `R0945` whenever `server+0x120` is non-zero.
- `server+0x120` has two writers image-wide (`disp:120`, 34 hits / 25 owners /
  0 orphan, of which these two touch this object):
  - `L04675` stores zero into the dword at `+0x120` in the world reset
    `R0967`;
  - `L04676` in the map loader `R0128`, which computes it from the
    map.
- The loader's computation: `L02087`/`L02088` test the dword at `+0xd4` for greater than 1 (signed) and
  `L02089` stores the result into the dword at `+0xc`, setting the
  server's multiplayer flag; then `L04677`/`L04678` test that dword against zero and `L04676` sets `server+0x120` to its negation.
- `server+0x120 != 0` is exactly "this map is single-player", and the scatter
  is skipped exactly then.
- `ALM-REQ-056` records `map+0xd4` defaulting to 1 when the type-0 record is
  absent. `ALM-META-058` measures the related `+0x70` at 1 on 56/56 campaign
  maps against 4/8/12/16 on 15 of 16 loose ones: the same single-versus-multi
  split from the file side.
- A consumer that believed the old reading would give every campaign map
  `max(10, (W*H/400)/2)` sacks of random shop stock that the original never
  places: 10 on an 80x80 map, 25 on a 144x144 one, against the 4 or 5 the
  `.alm` authors.

**Confidence.** High: the gate is one `CMP`/`JNZ` pair at the call site, its
operand has a two-instruction derivation in the map loader, and the writer set
is an image-wide displacement enumeration with 0 orphan hits.

### ITEM-OWNED-028

- `R0461` opens by walking the actor registry `[L00240]` and filling
  a map keyed by each actor's own `+0x08` (`L02213` offsets to `+0x08`,
  `L04679` calls `R0968`, `L02214` stores the actor into the map slot).
- For each type-8 record it looks `+0x04` up in that map (`L04680`,
  `L04681`). The sack arm is guarded by
  `L02212` testing the dword at `+0x3c` against zero and branching when it is non-zero, so a non-zero `+0x04`
  never reaches `R0472`, and the record's coordinates and gold are never
  read.
- Each element goes to the resolved actor instead. When the element's `+0x04`
  is zero, `L04682` reads the carrier at `+0x7c` and
  `L04683` calls `R0929` to append it to the carrier `ITEM-CONT-004` places at
  `actor+0x7c`. When it is non-zero, `L04684` calls the vtable slot at `+0x3c`
  and routes it through the actor's own vtable.
- Corpus, both roots: 43 such records on each, carrying 25 elements, of which 5
  have a non-zero element `+0x04`; the largest is 20 records on one map.
- The `.alm` authors starting inventories as well as ground loot, through one
  record type. A consumer that reads every type-8 record as a sack would place
  43 sacks that the original does not.

**Confidence.** High for the arm and the two destinations: each is a named
instruction on a path read end to end, and the `actor+0x7c` destination is the
field `ITEM-CONT-004` independently identified as the carrier. Medium for what
the ids identify: the key is `actor+0x8` and the map is built from the
registry, but nothing here reads what writes `actor+0x8` or what the shipped
values 1..N correspond to in the `.alm`'s own record sets.

**Amended.** ITEM-LOAD-180 adds the missing-actor boundary: the selected nonempty stock path dereferences the lookup result without a local null branch. Empty element lists do not reach that operation. No native fault is asserted; existing destinations and corpus facts stand.

**Amended.** By `UNIT-392`: the tested value is the element's own 16-bit word, 1 in all five shipped cases; the equip call wears a weapon or armour piece, packs the displaced one, and consumes a potion of an actor with health above 0.

### ITEM-CODE-029

- `R0519` takes the code and cuts four fields out of it:
  - `L04685`/`L04686` shift right by 8 and mask with `0xf` (bits 8..11);
  - `L04687` shifts right by 12 and masks with `0xf` (bits 12..15);
  - `L04688` shifts right by 5 and masks with `0x7` (bits 5..7);
  - `L02226` masks with `0x1f` (bits 0..4).
- It hands them to `R0520`, which allocates by the first:
  - 1 → `L04689` requests `0x84` bytes, ctor `R0969`;
  - 2 → `L04690` requests `0x68` bytes, ctor `R0970`;
  - 3..13 → `L04691` requests `0x68` bytes, ctor `R0971`;
  - 14 → `L04692` requests `0x50` bytes, ctor `R0972`;
  - anything else → `L04693` returns zero, a null the map-load caller skips
    at `L04694`.
- Those four sizes are `ITEM-CLASS-001`'s `Weapon 0x84`, the two `0x68`
  siblings `Armor` and `Shield`, and `Item 0x50`.
- Class 14 differs twice: `L04695` routes it down a branch that passes 0, 0
  for the middle two fields, and `L02227` masks with `0xff` and takes the whole low
  byte, not five bits, as the index.
- Corpus, both roots, over the 181 / 177 authored elements: the classes used
  are {1, 2, 4, 5, 6, 7, 8, 9, 10, 12, 14}, 0 codes resolve to null, and 0
  elements have any bit set above the low `u16`.

**Confidence.** High: the four masks and the four allocation sizes are named
immediates on one path read end to end, and the sizes agree independently with
a class table read from `CRuntimeClass` records in another experiment.

**Unknown.** The meaning of the three ctor arguments: they are read here and
not followed into `Data.bin`.

**Amended.** `ITEM-MAGROW-177` reads the class-14 constructor `R0972`: its arguments are the kind 14 and the index byte, which the read instructions of `R0891` check against the MagicItems count. Completed row binding and code persistence remain Medium: `L15948`, `R0992`, `[vtable+0x4c]` and the initializer tail past `L15949` are unread. The constructors of classes 1 to 13 stay unread. EXP-0601 reads `R0992`, `[vtable+0x4c]` = `R1005` and the initializer `R0891` to its return, and the heads of the class 1..13 constructors `R0971`, `R0970`, `R0969`, each of which calls the Item constructor `R0884` first (`ITEM-GRANTLINE-215`). Their initializers `R0890`, `R0888`, `R0887` stay unread; the grades stand.

## Humans spawn equipment and armour slots

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-HUMEQ-030 | The ten item names on a `Humans` row are equipment cells whose position picks the C++ class; the container receives only what equipping refuses or displaces. | High / Medium | ● active (amended) | [EXP-0131](../experiments/EXP-0131-human-spawn-equipment/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| ITEM-ARMSLOT-031 | The armour field a piece takes is the `Slot` column of its own `Armors` row, not the actor or the cell; it reaches `actor+0x19c`/`+0x1a0`, which take-off cannot. | High / Medium | ● active | [EXP-0131](../experiments/EXP-0131-human-spawn-equipment/) |

### ITEM-HUMEQ-030

- `R0656`'s loop runs `i = 0..9` over `entry+0x1c`, skips an empty
  string (`L04696` calls `L04697` and `L04698` branches when the length is not above zero) and allocates by `i`
  alone:
  - `L04699` tests the loop-local index against zero → requests `0x84` bytes / `R0665`,
    a Weapon;
  - `L04700` tests the index against 1 → requests `0x68` bytes / `R0973`, a Shield;
  - otherwise requests `0x68` bytes / `R0974`, an Armor.
- No arm reads the string before it allocates. The `Units` arm is the
  opposite: `UNIT-EQUIP-005` found the class chosen by searching for the
  literal `"Shield"`.
- All three end with a call through the vtable slot at `+0x3c` on the actor (`L04701`,
  `L04702`, `L04703`). `R0497` installs the `Human` vptr `L00003`
  at `L00507` before calling the streamer at `L04704`, so that slot is
  `R0975` and not the base `R0976`.
- `R0975` calls `actor->vt+0x38(item)` (`L04705` pushes the item,
  `L04706` makes the actor the `this`) → `R0933`. Its runtime-class
  test against `Armor`'s `L04584` selects between two byte-for-byte identical
  calls to `item->vt+0x38(actor)`, so no per-class restriction is applied. It
  appends to `actor+0x7c` only the return value.
- `Weapon::Equip` → `actor+0x74` (`L04707`) and has no refusal arm at all.
- `Shield::Equip` → `actor+0x78` (`L04708`), refusing with `"Invalid shield"`
  when `shield+0x0c == 0` (`L04709`).
- `Armor::Equip` refuses with `"Illegal armor"` when `armor+0x50 == 0`
  (`L04710`) or `actor->vt+0x30()` is 0 (`L04711`). A refusal returns
  `this`, which is how an item reaches the backpack.
- One cross-cell arm exists. Cell 0 is equipped while `actor+0x78` is still
  empty, so `Weapon::Equip`'s two-hand arm cannot fire during a spawn.
  `Shield::Equip`'s mirror at `L04712` reads param `0x0e` of the already-worn
  weapon's row and, on `2`, takes the weapon off and pushes it into
  `actor+0x7c` itself (`L04713`).
- Corpus, both roots: 166 of 215 rows name an item; 909 cells → 908 worn, 1
  carried, 0 destination collisions. The one carried item is a shipped typo
  (`Gauntless`) that resolves to no row. 46 rows name both a weapon and a
  shield, and 0 of those weapons is two-handed, so the take-off arm never fires
  on shipped data.

**Confidence.** High for the dispatch and the three destinations. Every hop is
a named instruction in a routine read whole. The vtable slot is a raw pointer
read at a fixed address (`DecompAddrs vt:`, which consults no call graph and so
has none of `docs/INSTRUMENT.md` rule 7's blind spots), and the vptr install
precedes the call that uses it. Medium for the corpus figures, which are
agreement over two roots and rest on a name parse reproduced from four helpers
whose `CString` primitives are identified by use rather than by symbol.

**Amended.** `ITEM-546`: the carried item is empty. The maker by name stops before the filling routine; type word, row and flag stay 0.

### ITEM-ARMSLOT-031

- `R0890` zeroes `armor+0x50` (`L04714`) and resolves
  `armor+0x3c = ElementAt(armor+0x0c)` on `L04589`, the Armors collection of
  `ITEM-DEF-002` (`L04715`). Then `L04716` passes parameter index 4 and
  `L04717` copies param 4 of that row (as a byte) into
  `armor+0x50`. The shipped column title for param 4 is `Slot`.
- `Armor::Equip` indexes with it directly:
  `L04718` tests the occupant dword at `+0x198 + 4 x slot` against zero; the occupant is
  unequipped through its own `vt+0x3c` (`L04719`) and returned; then
  `L04720` stores the armor into that slot of the array at `+0x198`.
- The array `ITEM-EQUIP-006` found at `actor+0x198 + 4i` is addressed by the
  same slot namespace as the take-off arm. Indices 1 and 2, `actor+0x19c` and
  `actor+0x1a0` (`ITEM-EQUIP-006`'s Unknown), are writable here and not
  addressable there, because take-off maps its slots 1 and 2 to `actor+0x74` /
  `actor+0x78` instead.
- `L04721` compares the slot with `0xc` and the following branch (taken when it is not above 12) leads to the discard of a `Slot` above 12 with
  `"Invalid armor part "`, without restoring `armor+0x50` to zero first, so such
  a piece would carry an index past the twelve.
- Corpus, both roots, all 30 shipped `Armors` rows: `Slot` ∈
  {4,5,6,7,8,9,10,12} with counts 1/1/8/5/4/3/4/4. 0 rows use 1, 2, 3, 11 or
  anything above 12, and 0 of the 909 shipped equipment cells produces two
  pieces in one field.

**Confidence.** High for the column, the index arithmetic and the
two-namespace mismatch: each is a named instruction, and `Armors` is fixed by
the collection base `ITEM-DEF-002` already carries. Medium for "parts 1, 2, 3
and 11 are never used", which is a census over both roots and nothing stronger.

## Armour and shield fill, worn strip and suitability

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-ARMFILL-032 | An `Armors` or `Shields` row fills four scaled `u16` words: absorption truncates, defence and weight round, and the uncolumned `+0x48` word is magic capacity. | High / Medium | ● active | [EXP-0132](../experiments/EXP-0132-armour-fold/) |
| ITEM-ARMFOLD-033 | Equipping an armour or a shield adds two of fourteen block fields, so a breastplate moves defence and absorption and no protection or damage-kind byte. | High / Unknown | ● active (amended, partially retracted) | [EXP-0132](../experiments/EXP-0132-armour-fold/) |
| ITEM-CORPSE-034 | At death every worn piece reaches the sack through a virtual strip call, and the worn array is a 1-based thirteen-dword array whose element 0 nothing can fill. | High / Medium | ● active | [EXP-0134](../experiments/EXP-0134-corpse-worn-armour/) |
| ITEM-SUIT-035 | Parameter 15 of a group-C row is titled `sutableFor` and is a two-bit mask over consumer classes; a weapon suitable for nobody is not dropped at death. | High / Medium | ● active (partially retracted, superseded) | [EXP-0134](../experiments/EXP-0134-corpse-worn-armour/) |

### ITEM-ARMFILL-032

- `R0890` (Armor) and `R0888` (Shield) are the same routine
  twice, offset by two bytes because the armour spends `+0x50` on its `Slot`.
- Both resolve `mat = Materials[item+0x46]` (`L02110`) and
  `shp = Shapes[item+0x45]` (`L04635`), with `f64[j]` at `record+0x20 + 8j`
  (`ITEM-LADDER-019`). They then write:
  - runtime column 10 as `ftol(col × mat.f64[7] × shp.f64[7])` into
    `armor+0x54` / `shield+0x52`, u16 (`L04722`, `L04723`);
  - runtime column 9 as `ftol(col × mat.f64[6] × shp.f64[6] + 0.5)` into
    `armor+0x52` / `shield+0x50`, u16 (`L04724`, `L04725`);
  - an uncolumned `ftol(mat.f64[8] × shp.f64[8])` into `+0x48`, u16
    (`L04726`, `L04727`);
  - runtime column 3 as `ftol(col × mat.f64[3] × shp.f64[3] + 0.5)` into
    `+0x4a`, u16, the weight (`L04728`, `L04729`).
- The armour alone also copies column 4 verbatim into `armor+0x50`
  (`ITEM-ARMSLOT-031`). The shield fill passes no parameter index 4 and reads no `Slot`.
- The column-10 term is the only scaled term in any of the three item fills
  with no floating-point addition of the constant at `L02973`. That constant is `0.5`, read from the image, so
  defence and weight round to nearest while absorption truncates. Over the
  shipped tables 188 of 3 120 (row × shape × material) combinations differ
  under the two rules.
- The identification is not fitted. The fill joins two title lists in two
  `Data.bin` groups by numeric index alone, and under the published ladders all
  four pairings hold at once, in all three item classes: col 3 `weight` ×
  `weight`, col 9 `#.deIrnce` × `#.defence`, col 10 `#.absorbtion` ×
  `#.absorption`, uncolumned × `MagCap`. A one-slot error in either ladder
  breaks four pairings rather than one. So `ITEM-SCALE-017`'s uncolumned
  `+0x48` word is magic capacity.

**Confidence.** High for the arithmetic and the ladder pairing. Both routines
were read end to end, and all 69 load-bearing instruction sites were re-checked
literally against both roots' `rom.exe` bytes through the PE section table with
no disassembler in the path, 69/69; `rom.exe` is byte-identical across roots.
Medium for the name `MagCap`, which rests on the factor table's own title and
on no reader of `+0x48`.

### ITEM-ARMFOLD-033

- Both classes embed one 0x16-byte block, built by `R0977` →
  `R0839` = `memset(this, 0, 0x16)`, at `armor+0x52` (`L04730`) and
  `shield+0x50` (`L04731`). The two words `ITEM-ARMFILL-032` writes are its
  members `+0x00` and `+0x02`; nothing writes the other twelve.
- `Armor::Equip` stores the item at `actor[0x198 + 4·(armor+0x50)]`
  (`L04720`), evicting any occupant through its `vt+0x3c` at `L04719`.
  `Shield::Equip` stores it at `actor+0x78` (`L04708`).
- Both then pass the address of the whole block to `R0845` twice,
  `this = actor+0xfe` (`L04732`, `L04733`) and `this = actor+0xbe`
  (`L04734`, `L04735`), then pass `(s16)item+0x4a` to `R0451`.
- Armor sets `actor+0x150` bits `0x0c00` before the Effect walk; Shield sets
  them after it. Removal is class-specific: both refresh negative weight before
  subtracting the blocks, but Armor clears its slot and sets flags before
  removing Effects, while Shield removes Effects before flags and slot clear
  (`SAV-EQUIPORDER-552`).
- `R0845` folds fourteen members (`HERO-FOLD-033`), so the six
  protections `actor+0xc2…+0xcc` and the six damage-kind bytes
  `actor+0xce…+0xd3` receive zero from any armour or shield.
- There is no per-slot difference. The slot byte indexes the array and is read
  nowhere else, and neither block add sits under a branch on it. The shipped
  variation is data: `Slot ∈ {4,5,6,7,8,9,10,12}` on `Armors` and `2` on all
  nine `Shields` rows, a column the shield path never reads.
- `vt+0x54` is not the recompute it looks like. The `vt+0x54`
  `ITEM-EQUIP-006` records is `R0978` on both humanoid vtables
  (`[L00002 + 0x54]` and `[L00003 + 0x54]`, raw dwords). It sums
  `actor+0x1cc + 4i` for `i = 1..5` (`L04736`, `L04737`, `L04738`), the
  skill-experience caches of `HERO-XP-010`, five dwords past the twelve slots,
  and stores `ftol(sum × 0.01)` into `actor+0x1c` (`L04739`).
- It reads neither the slot array nor either block. The base class's slot is a
  bare `return actor+0x1c` (`R0979`), and `R0931` discards the
  result, so the call is a side effect and equipment is stored, never
  recomputed.

**Confidence.** High. Every routine was read end to end and every site was
re-checked byte for byte on both roots, 69/69, with the vtable slots read as
raw `.rdata` dwords rather than through a call graph.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Unknown.** Whether a later path writes a worn item's other twelve block
members. The effect and magic-item routines were not read, and this is two
routines read whole rather than a sweep.

**Amended.** The event-order clause is refuted ([`retracted.md`](retracted.md),
EXP-0288, `SAV-EQUIPORDER-552`). It stated a common flag/Effect order for both
classes and a removal sequence at "the same sites"; the per-class attach and
removal order above replaces it. The block layout, the fill population and the
`+54` Token-value meaning stand.

### ITEM-CORPSE-034

- `ITEM-DEATH-012`'s published sequence steps over a virtual call between the
  weapon arm at `L04625` and the `"NPC"` find at `L04629`:
  `L04626` loads the actor from the frame local at offset -0x3c, `L04740` reads its vtable, `L04741` reloads the actor and `L04627` calls the slot at `+0x44` with the actor as `this`. Two `rel8` in that listing pin
  `L04626` (`L04742 74 36`, `L04743 74 1e`).
- Slot `+0x44` is `R0980` on the base actor `L00001`:
  a bare frame setup, one store, frame teardown and return, no body. On both
  `L00002` and `L00003` it is `R0981`.
- `R0981` loops with the counter initialised to 1 at `L04744` …
  and tested against `0xd` at `L04745` (leaving when not below), i = 1..12 inclusive. Per
  slot it reads the array entry at `+0x198 + 4i` (`L04746`),
  calls the vtable slot at `+0x40` (`L04747`) and calls `R0929` (`L04748`) with
  `this = actor+0x7c`.
- Empty slots are free: humanoid `vt+0x40` `R0934` returns 0 for a null
  argument (`L04749`), and the append `R0930` returns before storing
  when its item is 0 (`L04750`/`L04751`). `Unit` is `0x198` bytes, so the
  empty base override keeps the loop off four bytes past the end of a monster.
- The strip runs before the `"NPC"` delete (`L04752`), before the emptiness
  test (`L04753`) and before the sack (`L04754`). A body that wore anything
  leaves a sack even if it carried nothing, and a suppressed template's armour
  is destroyed with the container rather than left on it.
- The array is thirteen dwords. The ctor `R0876` clears `i = 0..12`,
  while the strip, the destructor `R0982` and both arms of the serializer
  `R0954` run 1..12, and `Armor::Equip` refuses `Slot == 0` outright
  (`L04710` | `L04755`, `"Illegal armor"`). So `actor+0x198` is written by
  nothing and read by nothing. This closes `ITEM-EQUIP-006`'s
  `+0x19c`/`+0x1a0` Unknown: they are ordinary slots, stripped, serialized and
  destroyed like the other ten.
- Disposing is not dropping: `R0982` calls `worn[i]->vt+0x04(1)`, the
  deleting destructor, and names `actor+0x7c` nowhere.
- `R0983` is the same loop plus `+0x74`/`+0x78` into a container passed
  in, and it is unreachable: `callto:` 0 hits. A raw dword scan of the whole
  image finds its address 0 times on both roots, against 2 for `R0981`
  (`L04756`, `L04757`, each opening a 33-pointer `.rdata` run) and 1 for
  `R0980` (`L04758` = `L00001 + 0x44`).
- Corpus, both roots: all 30 shipped `Armors` rows carry `Slot` in 1..12, so
  every shipped armour piece is stripped. Boots are `Slot` 12, the last index
  the loop reaches.

**Confidence.** High for the path, the range and the class split. The dispatch
is a named instruction; its two possible targets are fixed by a raw dword scan
over the whole image rather than by a call graph, and both were read whole; the
loop bound is an immediate; and two `rel8` in its own listing pin the branch
target the sequence turns on. Medium for "the strip is the only route by which
a worn piece reaches a container", which rests on a `disp:198` sweep whose
stated blind spot is a structure-wide `REP MOVSD` carrying no displacement.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### ITEM-SUIT-035

- `DAT-SCHEMA-007`(a)'s shared title array is verified by identity: the walk
  returns the same 18 strings for `Armors`, `Shields` and `Weapons`, byte for
  byte, on both roots. Slot 15 is `sutableFor`. Slot 4 is `Slot`, agreeing with
  `ITEM-ARMSLOT-031`'s independent reading of the parameter-index-4 argument at `L04716`.
- `R0984`, the `Armor` display arm, fetches the same column
  (`L04759` passes parameter index `0xf` to `R0476`, `L04760` reads the returned dword)
  and tests it twice, independently: bit `0x1` (`L04761`) →
  sets `0x2` in the record's `+0x4` (`L04762`), and bit `0x2` (`L04763`) →
  sets `0x4` in the same byte (`L04764`). Two bits, two flags, no ordering.
- The death gate reads the value whole, `L04765` comparing the dword with zero, so
  its meaning is neither bit set. This closes `ITEM-DEATH-012`'s Unknown and
  makes its weapon gate readable.
- Corpus, both roots, identical:
  - Weapons, 27 rows: `0` on exactly three, `Boulder Thrower` /
    `Flame Thrower` / `Sonic Beam`; `1` on nineteen martial weapons; `2` on
    `Shaman Staff` and `Staff`; `3` on `BareHands` and `Plasma Sword`; one row
    (`rem`) carries no parameter array at all.
  - Shields, 9 rows, all `1`.
  - Armors, 30 rows: `1` on nineteen metal pieces, `2` on the nine cloth pieces
    (`Cap`, `Cape`, `Cloak`, `Dress`, `Gloves`, `Hat`, `Low Hat`, `Robe`,
    `Shoes`), `3` on `Amulet` and `Ring`.
- The three zero rows are the innate attacks of large monsters, which is what
  the gate is for.

**Confidence.** High for the title and for the mask. The title array's identity
across the three collections is a measurement made on both roots, and the two
bits are tested separately in one routine read whole. Medium for reading bit 0
and bit 1 as the two player classes: the partition is compelling and is corpus
agreement, and an ordinal reading is excluded only because nothing orders
`BareHands`, `Amulet` and `Plasma Sword`.

**Amended.** The consumer clause of the Medium grade is superseded
([`retracted.md`](retracted.md), EXP-0168, `ITEM-WEAR-055`, `ITEM-WEAR-057`).
It read: no routine was found that refuses an item on account of this column;
`ITEM-HUMEQ-030` establishes the equip path applies no such restriction, so two
display flags are the only consumers read. The two bits are the inputs to a
refusal enforced in the client (`ITEM-WEAR-057`); the equip path is still
restriction-free, so `ITEM-HUMEQ-030` is untouched. `retracted.md` records the
fighter/mage reading as confirmed, and the title, the two-bit mask, the two
independent tests and the corpus census as standing.

## Item pictures

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-PICT-046 | The picture-name formatter `R0886` is not an `Item` method: it reads a display record whose `+0x06` word is a copy of `item+0x40`. | High / Unknown | ● active | [EXP-0144](../experiments/EXP-0144-item-pictures/) |
| ITEM-PICT-047 | The picture map is partial over the 5 329 constructible items and total over what the data asks for; its inverse over the 416 `inventory/*.16a` nodes is exact. | High | ● active | [EXP-0144](../experiments/EXP-0144-item-pictures/) |
| ITEM-PICT-048 | The two name-word parsers return different not-found defaults, shape 0 `Common` and material 15 `None`, and that asymmetry makes every shipped item drawable. | High | ● active | [EXP-0144](../experiments/EXP-0144-item-pictures/) |
| ITEM-PICT-049 | The engine has two `-trace`-only self-check messages about missing item art, and the second, `Invalid item in inventory`, gates on a keyed lookup and opens no file. | High / Unknown | ● active (amended) | [EXP-0144](../experiments/EXP-0144-item-pictures/), [EXP-0408](../experiments/EXP-0408-price-message-line/) |
| ITEM-PICT-050 | A five-word material mask on each `Data.bin` row decides which (material, shape) pairs an item may take, and it predicts the picture set exactly: 416 legal items. | High | ● active | [EXP-0144](../experiments/EXP-0144-item-pictures/) |
| ITEM-PICT-051 | The authoring code and the picture word share a layout but are produced by different code; an armour draws by its row's `Slot`, not by the code's kind nibble. | High | ● active | [EXP-0144](../experiments/EXP-0144-item-pictures/) |
| ITEM-PICT-052 | The name table, picture tree and material masks, three files decoded three ways, each give exactly 416 items: 0 named-not-drawn, 0 drawn-not-named. | High | ● active | [EXP-0144](../experiments/EXP-0144-item-pictures/) |

### ITEM-PICT-046

- `ITEM-APPEAR-024`, `ITEM-APPEAR-025` and `HERO-APPEAR-049` all describe
  `R0886` reading `word[slot + 0x6]` without naming the object. It is a
  display record, and `item+0x40` reaches it by an ordinary copy.
- `L04766` and `L04767` each read the 16-bit value at `item+0x40` and are each followed at `L04768` /
  `L04769` by `CALL R0985`. Those are that record's only two
  constructor call sites.
- `R0985`'s body after the prologue is the 16-bit store of the first argument at `+6` (`L04770`, after the `this` copy at `L04771`) and the byte store of the second argument at `+0xa` (`L04772`/`L04773`).
- Its copy constructor `R0986` copies `+0x04` u16, `+0x06` u16, `+0x08`
  u8, `+0x09` u8, `+0x10` dword, `+0x14` dword.
- The nine call sites of `R0886` fetch their `this` from a `CObArray`
  (an indexed element read at `L04774`) or from a pointer array at
  `+0x15c + 4i` (`L04775`, `L03444`), never from an item minus `0x3a`.
- `item+0x40` and `record+0x06` are two fields, both correctly reported. A
  consumer that puts the appearance word on the item object alone has nothing
  to feed the panel with.

**Confidence.** High. Both copies are named instructions immediately before the
record's only two constructor calls, and the constructor and the copy
constructor were each read whole.

**Unknown.** Which class the record belongs to, and what its other five fields
are.

### ITEM-PICT-047

- `R0667` and `R0886` were re-executed over the whole
  constructible population: the 27 `Weapons`, 9 `Shields` and 30 `Armors` rows
  across 16 `Materials` and 5 `Shapes`, plus the 49 `MagicItems` rows, which
  take neither because `L04776` / `L04777` push 0, 0.
- That gives 5 329 addressable items. 416 have an `inventory/*.16a` node and
  4 913 do not: 7.8 %.
- The inverse is exact: all 416 nodes are claimed, 0 are claimed by no item, 0
  are claimed by more than one, and 0 carry a name no `u16` produces. Identical
  on both roots.
- The 4 913 are not a gap. `ITEM-PICT-050` finds the row's own five-word
  material mask, which admits exactly the 367 shape/material combinations that
  have art, so this figure measures the addressing space, not a hole in the
  game.
- The two `sprintf` arms cannot collide. Arm A runs only when the kind nibble is
  exactly 14 and prints it in fixed positions 2..3, while arm B's widths
  (2,2,1,2) consume all sixteen bits. The name space is a bijection onto 65 536
  `u16` values, and 416 of them are used.

**Confidence.** High. An exhaustive re-execution of two routines read at
instruction level over a closed population, inverted over the whole shipped
node set, reproduced on both roots.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration. The agreement between the per-root
data stands as corroboration: the `graphics.res` node sets are separate files in each root.

### ITEM-PICT-048

- `R0956` ends with a zero return at `L04778`: no `Shapes` word means index 0,
  `Common`. `R0957` ends with a return of `0x0f` at `L04779`: no `Materials` word
  means index 15, the row literally named `None`.
- Both scan their collection downwards from the last row (`L04780` fetches the
  count, then subtracts 1, and the loop decrements). That is why `Hard Leather`
  is matched before `Leather` and `Magic Wood` before `Wood`.
- With those two returns the census closes. Over the shipped corpus, 181 of 181
  `.alm` type-8 authored item codes on the root with ten loose maps and 177 of
  177 on the other resolve to a node that exists, and 908 of 908 resolvable
  `Humans` equipment name cells do, on both roots: 1 089 / 1 085 requests,
  0 misses.
- The one cell that fails, `F_KnightLeader1` row 143 cell 5,
  `Leather Gauntless`, fails one layer earlier at the collection lookup and is
  `ITEM-HUMEQ-030`'s known typo.
- With a material default of 0 instead, exactly 106 cells miss, all of them the
  nine cloth rows whose only art is material 15. The two defaults are not
  interchangeable, and the corpus discriminates between them.

**Confidence.** High. The two returns are named immediates at the tail of two
routines, and the census is an exhaustive re-derivation over both roots that a
wrong default visibly breaks.

### ITEM-PICT-049

- `ITEM-APPEAR-024` publishes `"Invalid item weared "`. Beside it, `L04781`
  is `"Invalid item in inventory "`, composed at `L04782` with the same
  seven-digit name `R0886` produced at `L04783`.
- It is posted by the same message-line routine `R0588` with the grey
  ramp `L03668` and a 10 000 ms lifetime (`0x2710` passed at `L04784`), against
  the other's 5 000.
- Both messages exist only under the `-trace` switch. This one's block starts
  `L04785` tests the dword at `L04662` against zero and jumps to `L04786` when it is zero
  (`MISSION-MSGPOST-058`).
- Its gate is the call to `R0987` at `L04787` followed by a test of its return value and a branch when it is non-zero (`L04788`),
  the opposite polarity to `R0965`'s.
- `R0987` is seven instructions that do no file I/O:
  it reads the 16-bit key at `+0x6` (`L04789`), selects the global map at `L04790` (`L04791`) and calls `L04792` (`L04793`), a keyed lookup in one global. It has three call
  sites (`L04787`, `L04794`, `L04795`); `R0965` has exactly one.
- The literal `graphics\inventory\` at `L04658` is composed at five sites:
  `L04796`, `L04797`, `L04798`, `L04799`, `L04800`. `L04798` is the
  open-and-close check; the other four are loads on separate surfaces.
- The archive's own node paths begin at `inventory/`, not
  `graphics/inventory/`: the composed path's first segment names the container.

**Confidence.** High for the message, the lifetime, the polarity and the site
counts. Each is a named instruction, or an exhaustive scan of the image for the
string's address and for `rel32` targets.

**Unknown.** Which panel each of the four load sites draws, and what the object
at `L04790` is keyed on beyond the word.

**Amended.** EXP-0408 (`MISSION-MSGPOST-058`) narrowed the display clause
([`retracted.md`](retracted.md)). The card read "It is shown by the same
routine `R0588` with a 10 000 ms lifetime" and named no switch; both
messages run only while `-trace` has set `[L04662]`.

### ITEM-PICT-050

- The shop's candidate loop tests the mask in six instructions:
  it reads the 16-bit mask at `row+0x1c + 2 x tier` (`L03296`), builds `1 << material` (`L03297`/`L04801`), ANDs the two (`L04802`) and skips when the result is zero (`L04803`/`L03298`). A material
  whose bit is clear is skipped before the price window is computed.
- `row+0x1c` is the ten raw bytes the group-C `Data.bin` grammar has carried
  uninterpreted since `DAT-OBJ-002` (`DAT-MATMASK-020`): five `u16`, one per
  `Shapes` row.
- Against the art, on both roots, 5 280 of 5 280 (row, tier, material) cells
  agree: the mask bit is set exactly where a picture exists, 0 disagreements.
  367 bits are set and there are 367 pictures; the 49 magic items outside the
  scheme make 416.
- Per material the bits run Iron 24, Bronze 48, Steel 32, Silver 5, Gold 4,
  Mithrill 40, Adamantium 60, Meteoric 29, Wood 16, Magic Wood 19, Leather 14,
  Hard Leather 15, Dragon Leather 7, Bone 0, Crystal 13, None 41.
  `Bone` is legal on no row at any tier, which is why it has no art and why no
  generator can offer it.
- `ITEM-PICT-047`'s 4 913 pictureless items are therefore not items the data
  permits; they are the arithmetic product of two tables the mask never joins.
- G2: the mask is the customisation seam. Widening what an item may be made of
  is ten bytes on one `Data.bin` row plus one new node in `graphics.res`, and
  changes no other shipped file. The mask is a `u16` and `R0667` `OR`s
  unmasked operands, so a customisation cannot exceed 16 materials, 8 shapes
  and 31 rows per class without changing the name scheme itself.

**Confidence.** High. The six instructions are one path read in sequence, and
the agreement is exhaustive over the whole cross product on both roots; a mask
off by one row, one tier or one bit would break it in dozens of cells at once.

### ITEM-PICT-051

- `ITEM-CODE-029`'s packed `u16` and `ITEM-APPEAR-023`'s `item+0x40` have the
  same four fields in the same bits, and on shipped data they are equal, but
  the picture word is rebuilt, not carried.
- `R0519` splits the code and `R0520` passes only three values to
  each constructor: `L04804` copies the first argument byte → `+0x45`,
  `L04805` the second → `+0x46`,
  `L04806` the third → `+0x0c`. The kind nibble is not
  passed.
- `R0889` and `R0888` then supply the literals 1 and 2. The
  armour fill `R0890` supplies `byte[item+0x50]`, which
  `ITEM-ARMSLOT-031` shows it has just written from the row's own `Slot` column.
- So an authored code whose kind nibble is 7 while its `Armors` row carries
  `Slot` 6 allocates by 7 and draws as 6.
- Corpus, both roots: on all 181 / 177 authored codes the nibble already equals
  the row's `Slot`, so the two encodings have never been observed to diverge. A
  consumer that stores the authored code as the appearance passes every shipped
  test and diverges on the first authored mismatch.

**Confidence.** High. The constructor's three stores and the three kind sources
are named instructions, and the corpus agreement is exhaustive on both roots.

### ITEM-PICT-052

- `ITEM-DISPNAME-036` reads `main.res:text/itemname.bin` as `filesize/2` `u16`
  keys into the name map and counts 416. `graphics.res:inventory/*.16a` read as
  leaf names counts 416. `ITEM-PICT-050`'s masks admit 367 shape/material
  forms, which with the 49 `MagicItems` rows is 416.
- Inverted through `R0886` and compared as sets of `u16`: 416 in both,
  0 named but not drawn, 0 drawn but not named, on both roots.
- An item's name and its picture are addressed by the same value and are
  provisioned for exactly the same population. `ITEM-NAMEMISS-039`'s admission
  list (a name miss drops the element from the inventory rather than showing a
  fallback) never fires on a legal item, because no legal item lacks a name.
- This is the discriminating check for the whole addressing model: the two file
  sets are produced by different tools from different data, and a single wrong
  bit anywhere in the four fields would show as a non-empty symmetric
  difference.
- Consequence for `ITEM-NAMEPOP-038`: its "416 of 6 064 expressible items have
  a line; the other 5 648 cannot be shown at all" counts a cross product the
  data never joins. Under the row's own mask those 5 648 are not expressible,
  and nothing that can exist lacks either a name or a picture.

**Confidence.** High. An exact set identity between two independently decoded
shipped files, reproduced on both roots, corroborated a third time by a mask
read out of a third file.

## Display names and the packed item key

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-DISPNAME-036 | The displayed item name is a stored `itemname.txt` line selected through a `CMap<u16,const char*>` at `L04790`, not composed and not the `Data.bin` row name. | High / Medium | ● active (amended) | [EXP-0142](../experiments/EXP-0142-item-names/), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |
| ITEM-NAMEKEY-037 | The name key is the packed item code: material `k>>12`, class `(k>>8)&0xf`, shape `(k>>5)&7`, row `k&0x1f`; class 14 spends the whole low byte on the row. | High | ● active | [EXP-0142](../experiments/EXP-0142-item-names/) |
| ITEM-NAMEPOP-038 | 416 items have a name; 5 648 further keys the same encoding can address do not, and the shipped name set is not a product of its fields. | High / Medium | ● active (amended) | [EXP-0142](../experiments/EXP-0142-item-names/) |
| ITEM-NAMEMISS-039 | An inventory element whose code is not in the name map is dropped, not shown under a fallback name, so the name table is the inventory's admission list. | Medium | ● active (amended) | [EXP-0142](../experiments/EXP-0142-item-names/), [EXP-0408](../experiments/EXP-0408-price-message-line/) |
| ITEM-NAMEPARSE-040 | `R0665` is `Weapon::Weapon(const char*)`, and the tier/material/shape name grammar is an authoring parser that no display path reaches. | High / Medium | ● active | [EXP-0142](../experiments/EXP-0142-item-names/) |
| ITEM-BRACE-041 | No item-collection row name carries a brace: the `{...}` suffix belongs to the equipment cell, and none of it reaches the display key. | High / Medium | ● active (amended) | [EXP-0142](../experiments/EXP-0142-item-names/), [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-NAMELIMIT-042 | The name decode implies customisation limits: a display name is a whole text line, the `u16` key's field widths are hard, and a `Data.bin` row name is a lookup key. | Medium | ● active | [EXP-0142](../experiments/EXP-0142-item-names/) |

### ITEM-DISPNAME-036

- `R0988` is the whole of the build, 206 bytes. It opens
  `main\text\itemname.bin` (path argument `L04807` passed at `L04808`), takes the length
  (`L04809` calls `R0721`), halves it (a shift right by 1 at `L04810`) for the
  entry count, `malloc`s `2 x count` and reads the node whole.
- It then loops `i = 0..count-1` doing two things.
  `L04811` selects the string array at `L04812` and calls `R0668` to fetch line `i` of the
  string array loaded from `main\text\itemname.txt`.
  `L04813` reads the 16-bit key, `L04814` selects the map at `L04790`, `L04815` is called to find the slot and `L04816` stores that pointer in
  the map under the `u16` at `bin[2i]`.
- `R0989` is the map's `InitHashTable(10)`.
- The reader is `R0987`, four instructions of body:
  `L04789` reads the 16-bit key at `+0x6`, `L04791` selects the map at `L04790` and `L04793` calls `L04792`.
- The key blob is freed at `L04817` and the strings are not, so the map holds
  pointers into the string array. Nothing bounds `i` against that array's
  length, so a `.bin` longer than the `.txt` reads past it.
- The path strings are reached at their first byte, `L04807`, ten bytes
  before the `itemname` a string search lands on. An `EnumRefs` aimed at the
  search hit returns 0 hits for both nodes, which is what an absence would look
  like.

**Confidence.** High for the build and the read: two short routines read whole
with every immediate quoted, and the model re-executed over the whole shipped
corpus with 0 unresolved keys and 0 duplicates. Medium for the onward path: the
returned pointer is handed to interface code and is a `char*`, but no listing
was followed from there to `claims/text.md`'s converter.

**Amended.** EXP-0813. An empty line counts. `R0661` stores the start of a line before it tests for the line end (`L03183`), so an empty line is an entry with an empty name and the next line has the next index. `R0988` gives line i to key i. A line blanked in place leaves that one item without a name and moves nothing. An empty line put in between moves every later name to the next key, and the names past the last key are lost. The installed files hold 416 keys and 416 lines, none empty, in both languages. The line entries are those of `ANIM-108`. High.

### ITEM-NAMEKEY-037

- `R0886` reads the same `+0x6` word and formats it with a `sprintf`.
  `if ((code & 0xf00) == 0xe00)` takes `%02d%02d%03d` of `code>>12`,
  `(code>>8)&0xf`, `code&0xff`; otherwise `%02d%02d%1d%02d` of `code>>12`,
  `(code>>8)&0xf`, `(code>>5)&7`, `code&0x1f`.
- Both literals are read from the raw section bytes (`L04287`,
  `L04288`) rather than from a decompiler symbol name. They carry no
  separator, so the diagnostic form is a bare seven-digit run.
- These are the same four cuts `R0519` makes to construct an item
  (`ITEM-CODE-029`). The encoding an authored `.alm` element carries and the
  encoding the interface looks a name up by are one encoding.
- The class field selects the collection by `R0520`'s allocation switch
  (1 `Weapons`, 2 `Shields`, 3..13 `Armors`, 14 `MagicItems`). For an armour it
  is also the equipment slot: over the 193 shipped armour keys the class field
  equals the row's own `Slot` column (`Armors` param 4, `ITEM-ARMSLOT-031`) 193
  times with 0 exceptions. Those two numbers live in two different files,
  `main.res:text/itemname.bin` and `world.res:data/data.bin`.

**Confidence.** High. The split is read off literals in one routine and is then
discriminated rather than merely agreed with: a wrong field boundary would have
to reproduce a 193/193 cross-file agreement by accident. All 416 keys resolve
to a real row with no duplicate.

### ITEM-NAMEPOP-038

- Both roots ship a 832-byte `text/itemname.bin`, byte-identical, sha256
  `adb09ccc7a210ead12812901f847e299747138030cdd085addb1a1895a7c1e24`, and a
  416-line `text/itemname.txt`.
- The 416 keys split `Weapons` 138, `Shields` 36, `MagicItems` 49 and `Armors`
  193. The armour keys use eight of the eleven armour slot values
  (4/5/6/7/8/9/10/12 to 11/14/52/25/26/20/22/23). The shape field takes all five
  shipped values (128/97/80/73/38 for
  `Common`/`Uncommon`/`Rare`/`Very Rare`/`Elven`).
- Re-executing the collections against the encoding gives 6 064 reachable
  (class, shape, material, row) keys, counting only armour rows whose own
  `Slot` matches the class, so 5 648 have no line.
- The set is not a product, and that refutes composition positively. Key
  `0x6582` is shape 4 `Elven`, material 6 `Adamantium`, `Armors` row 2
  `Amulet`: the EN line is `Adamantium Amulet` with the tier word absent, while
  the RU line for the same key carries a tier word. Key `0x1502` is Bronze /
  `Amulet` / `Common` and reads `Beard`, and `0x0502` (Iron) reads
  `Magic Beard`.

**Confidence.** High for the counts and the encoding: a complete re-execution
over both roots, 0 unresolved, 0 duplicate. Medium for `5 648` as a count of
reachable keys. It excludes armour rows whose `Slot` disagrees with the class
value, which is what the shipped data does, but nothing in the image forbids an
authored code from pairing any class value with any row.

**Amended.** EXP-0144: the `5 648` figure counts a cross product the data never
joins. Each `Data.bin` row carries a five-word material mask (`ITEM-PICT-050`)
that admits 367 shape/material forms, which with the 49 `MagicItems` rows is
the same 416 keys (`ITEM-PICT-052`). The Medium clause stands as written:
`5 648` counts the addressing space, not items the data permits.

### ITEM-NAMEMISS-039

- Each record first tests the `-trace` flag (`MISSION-MSGPOST-058`):
  `L04785` tests the dword at `L04662` against zero and jumps to `L04786` when it is zero.
- Under the switch, `R0509` calls `R0886` first (`L04783`),
  prefixes `L04781`, the literal `Invalid item in inventory ` (`L04818`,
  concatenated at `L04819`), and only then performs the lookup
  (`L04787` calls `R0987`).
- `L04788` tests the return value and `L04820` jumps to `L04821` when it is non-zero, taking a hit to the
  `CObArray` grow-and-store at `+0xc8`. The fall-through pushes `0x2710` and
  `L03668`, posts the text to the map message line through `R0588` on
  `[panel+0xa10]` (`MISSION-MSGLINE-056`) and jumps past the append.
- Without the switch the record takes `L04786`: `L04794` performs the same
  lookup, and a miss skips the append with no post (`L04822` jumps to `L04823` when the result is zero).
  Both paths join at `L04823`. A third site at `L04824` calls `Lookup`
  inline.
- `L04825` stores the 16-bit value `0xffff` at `+0x6` and writes the empty-slot sentinel
  that `R0990` tests with `if (*(short *)(elem + 6) == -1)` before it
  asks for a name at all.

**Confidence.** Medium. Both paths of the gate are quoted to their join, but
`R0509` is 7 327 instructions and only these surroundings were read.

**Amended.** EXP-0408 (`MISSION-MSGLINE-056`, `MISSION-MSGPOST-058`) corrected
the Confidence paragraph ([`retracted.md`](retracted.md)). It read "That
`R0588` is a diagnostic sink rather than a display call is inferred from
its two literal arguments and was not followed." `R0588` posts to the map
message line, and this post runs only under `-trace`. The lookup at `L04794`
is the same record's path without the switch.

### ITEM-NAMEPARSE-040

- It calls `Item::Item` (`L04826` calls `R0884`), installs the `Weapon`
  vtable (`L04827` stores `L04583` in the object's first dword, `ITEM-CLASS-001`'s third
  sibling) and returns, releasing `0x4` bytes of arguments. The sibling constructors are `R0974`
  (Armor), `R0973` (Shield) and `R0972` (Item).
- Its body, in order:
  1. `R0991` cuts the `{...}` tail and returns it.
  2. `R0956` strips a `Shapes` word into `+0x45`.
  3. `R0957` strips a `Materials` word into `+0x46`.
  4. `R0666` looks the residue up in `Weapons`
     (collection `L04593` passed at `L04828`) into `+0xc`; index 0 prints
     `Invalid weapon %s - no such ID` and abandons the fill.
  5. Only on success does `L04829` call `R0887` to fill the item and
     `L04830` call `R0992` to receive the tail.
- This confirms `MAGIC-SPELLHOP-023`'s reading independently, with the
  correction that the routine is one class's constructor and not a shared
  parse.
- The inverse also exists and is one routine: `R0947(const char*)` runs
  the same strips and then tries `Armors`, `Weapons`, ` Shield` plus `Shields`,
  and a `MagicItems` walk before `Invalid item %s`. It is the only routine in
  the image that references all five item globals `L02110` / `L04591` /
  `L04589` / `L04593` / `L04587`.

**Confidence.** High for the constructor: it is read whole with its vtable
store, its four helper calls and its two error arms, and the three sibling
constructors are identified by their own allocation sizes. Medium for the
clause that no display path reaches the parse. It rests on the display path
being the map lookup of `ITEM-DISPNAME-036` plus an owner sweep of the
collection accessor, whose 13 owners are all in the data, item and shop
modules. That accessor is one of several per-type `GetAt` thunks, so it bounds
one collection type rather than the question.

### ITEM-BRACE-041

- A complete walk of both databases returns 0 matching row names across
  `Weapons` (27), `Armors` (30), `Shields` (9) and `MagicItems` (49) per root.
- Equipment has 260 braced cells per root, `Humans` 258 and `Units` 2, hence
  520 combined. It has 261 opening-brace characters per root, 522 combined,
  because `Humans` runtime row 79 slot 4 contains a second opening brace before
  its first close.
- The first-open/first-close parser makes that cell one Gauntlets item with
  `defence=7` and rejects the swallowed `Rare Mithrill Chain Boots{defence=19`
  token as an unknown key. The separating space is optional.
- The display consequence: `ITEM-NAMEKEY-037` carries material, class, shape
  and row and no effect field, so an enchanted piece and a plain piece with the
  same four fields resolve to the same line.
- The `MagicItems` group-D extra string is distinct, unbraced input.

**Confidence.** High for framing and the display consequence, which follow from
complete parser control flow and the key's bit layout. Medium for every corpus
population, because the two roots' corresponding equipment text is identical.

**Amended.** EXP-0225: 520 is a combined count of matching cells, not brace
characters.

### ITEM-NAMELIMIT-042

- (a) A display name is a whole line of a text node. The shipped extremes are
  4..29 bytes on the EN root and 3..44 on the RU root; no length is compared
  anywhere on the path, and the only ceiling found is the drawing surface.
- (b) The key is a `u16` and its fields are hard. `Weapons` / `Armors` /
  `Shields` get 5 bits of row, so a 32nd row of any of those three cannot be
  named or authored at all (shipped 27/30/9). Material has 4 bits (shipped 16,
  full), shape 3 bits (shipped 5), and class 4 bits, of which 11 values are
  armour slots. `MagicItems` alone gets 8 bits of index (shipped 49).
- (c) A display name is not a lookup key: the key is numeric, so renaming a line
  renames the item and breaks nothing.
- (d) A `Data.bin` row name is a lookup key, in two directions, since the four
  constructors and `R0947` resolve authored text against `Shapes`,
  `Materials` and the row collections. Renaming a row silently breaks every
  `Units.EquipItem` cell, every `Humans` equipment cell and every mission
  `.ini` item line that named it; `ITEM-HUMEQ-030`'s one shipped `Gauntless` is
  that failure already present in the shipped data.
- (e) Adding a name changes `main.res` alone, two nodes whose lengths must stay
  paired; adding an item changes `world.res:data/data.bin` as well.
- (f) `REG-NAME-055`'s 15-character registry clamp does not carry across: no
  clamp was found on either a row name or a display line.

**Confidence.** Medium. (b) and (c) follow from bit widths and from the key
being numeric, and (d) and (f) from complete sweeps of the shipped data and of
the parse routines. (a) rests on the absence of a compare along a path of which
only the lookup sites were read, and no experiment has authored a file and
observed the result.

## The document access item

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-DOC-053 | One item raises the documents panel and has a name and a picture; no shipped map, script instant 12 or image immediate places it, within the families searched. | High / Medium | ● active (amended) | [EXP-0151](../experiments/EXP-0151-mission-documents/) |
| ITEM-DOC-054 | The measured start-path censuses do not decide whether mission 10 starts with the document access item. | High / Unknown | ✔ promoted (amended) | [EXP-0154](../experiments/EXP-0154-campaign-start/), [EXP-0221](../experiments/EXP-0221-valuable-documents/) |
| ITEM-DOC-069 | Player-hero construction calls a gated `Quest Documents` producer before assigning the hero's runtime id. | High / Unknown | ✔ promoted | [EXP-0221](../experiments/EXP-0221-valuable-documents/) |

### ITEM-DOC-053

- `R0240` is the only site in `rom.exe` that posts message `0x463` to a
  window. It does so under a three-part gate on the object at `app+0x3cc`:
  - the byte at `+0x8` has bits `0x6` clear (`L04831`);
  - the field masked with `0xf00` equals `0xe00` (`L04832`/`L04833`, class field 14);
  - the low five bits equal `0x1c` (`L04834`/`L04835`).
- `+0x06` is the packed item code of `ITEM-NAMEKEY-037`. The routine's other
  work is to store the same object into `[actor+0x15c + slot*4]`.
- Code `0x0e1c` resolves in `main.res::text/itemname.bin` to row 211:
  material 0 `Iron`, class 14 `MagicItems`, row 28, `Data.bin` row name
  `Quest Documents`, English display name `Valuable Documents`, key `0014028`.
- Class 14 spends the whole low byte on the row while the gate masks five bits,
  so every code with class 14 and row ≡ 28 (mod 32) passes: rows 28, 60, 92,
  124, 156, 188, 220, 252 for any material nibble.
- Corpus: 0 type-8 elements carry code `0x0e1c`, over every shipped map of
  either root, against 181 (EN) and 177 (RU) authored elements.
  `TRIG-ADDITEM-027`'s exhaustive instant-12 census gives 7 nodes with codes
  0xe1a, 0xe1d, 0xe1d, 0xe1e, 0xe23, 0xe24, 0xe25, none of them `0x0e1c`.
  `EnumRefs imm:e1c` finds no such immediate anywhere in the image.

**Confidence.** High for the gate: five named instructions on one path, and the
`PostMessageA` call is the message's only sender. High for the item's identity:
the key formatter and the name table are `ITEM-NAMEKEY-037`'s, and 211 is one
row of 416 with no duplicate. Medium for "nothing places it". Three producer
families were searched exhaustively: the `.alm` type-8 section, script
instant 12, and image immediates. Three were not: shop stock generation,
character generation, and any `Data.bin`-driven starting equipment. The absence
is scoped to what was searched, and the discriminator is a running original in
which the panel opens at all.

**Amended.** By `SHOP-346`: the routine's store into `[actor+0x15c + slot*4]` is not reached for this item; the item is refused and returns to the pack.

### ITEM-DOC-054

- The access item is `MagicItems[28]` `Quest Documents`, packed code `0x0e1c`,
  localized as `Valuable Documents` in EN and `Официальные Документы` in RU.
- `R0240` accepts an eligible class-14 item whose low five row bits equal
  28 and posts message `0x463`. The campaign arm opens the panel, and the panel
  binds separately to the campaign record at `campaign+0x548`.
- The searches found no `0x0e1c` in all 909 `Humans` equipment cells, the four
  selected character rows, direct weapons, mission 10's seven type-8 elements,
  all seven instant-12 grants, image immediates, campaign/session
  initialization, or live pre-town shop generation.
- `ITEM-DOC-069` identifies a conditional string producer called during hero
  construction.
- Runtime prediction: if `server+0x0c == 0` and `[L03937] != 2` at that
  call, the new hero holds the item before its runtime id is assigned.
  Observing both predicates pass without the item refutes the producer reading.

**Confidence.** High for identity, localization, UI route, collection
separation, and each scoped producer search.

**Unknown.** Actual fresh-campaign item presence, because `[L03937]` was
not measured at the call.

**Amended.** EXP-0221 withdraws the complete-negative headline and runtime
prediction ([`retracted.md`](retracted.md), `ITEM-DOC-069`). The headline read
"Mission 10 starts with document content but no document access item", and the
prediction stated that no item is visible or held and the panel does not open
at mission 10 start. The scoped censuses remain valid, but they did not cover a
string-based conditional producer. Identity, localization, UI route,
collection separation and each named census stand.

### ITEM-DOC-069

- `R0993` creates the item only when `server+0x0c == 0` and
  `[L03937] != 2`. It allocates an Item, constructs it from the exact row
  name, and appends it through `R0929` to the argument actor's container
  at `+0x7c`.
- The executable has exactly two instruction-validated direct `E8 rel32`
  callers and no absolute dword reference to the routine.
- The shipped-campaign caller `R0823` runs after starting-skill and
  derived-stat application and before the same hero pointer receives its
  runtime id, owner and actor-list membership.
- The other caller is `R0065`'s optional `Humans` builder, which shipped
  maps do not reach.
- The campaign construction path establishes the first gate, not the second.

**Confidence.** High for the conditional constructor, the destination, the two
encoded caller forms and the relative ordering.

**Unknown.** Actual fresh-campaign item presence; the semantic name and
fresh-campaign value of `[L03937] == 2`; and computed indirect entries
carrying no encoded producer address.

## Wear rule

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-WEAR-055 | Whether a character may use an item is one 13-instruction predicate over one bit of the character and two bits of the item's shipped `sutableFor` column. | High | ● active (amended, partially retracted) | [EXP-0168](../experiments/EXP-0168-wear-rule/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |
| ITEM-WEAR-056 | The shipped `sutableFor` distribution over `Armors`, `Shields`, `Weapons` and `MagicItems`, identical on both roots, and the descriptor byte each item therefore carries. | High / Medium | ● active (amended, partially retracted) | [EXP-0168](../experiments/EXP-0168-wear-rule/) |
| ITEM-WEAR-057 | The wear rule is enforced at exactly two sites, both in the client, a shop background and an equipment-doll drop refusal; the simulation applies none of it. | High / Medium | ● active | [EXP-0168](../experiments/EXP-0168-wear-rule/) |
| ITEM-WEAR-058 | A `MagicItems` item's class restriction comes from its row name, not a column: `Book` rows are mage-only, and the doll refuses a spellbook by a second gate. | High / Unknown | ● active | [EXP-0168](../experiments/EXP-0168-wear-rule/) |

### ITEM-WEAR-055

- `R0882(member, element)` accepts fighter-bit items when
  `member+0x18c & 2` is clear and mage-bit items when it is set.
- `R0590` derives that member bit from `(typeID-0x21)&2` inside
  `0x20..0x3f`. Its separate low-type arm also sets it for `typeID` `0x17` and
  `0x18`.
- A Human constructor reaches the `gender+0x21/+0x23` typeID overwrite only in
  non-zero player-character constructor mode; map Humans may retain a table
  typeID, as mission 20 does.
- The polarity still follows for player characters: sex is the addend and class
  the base, so descriptor bit 1 is fighter and bit 2 mage.
- On the item side, the Armor, Shield and Weapon descriptor builders copy
  Data.bin parameter 15 bits independently to `element+0x08`, and their
  four-entry virtual producer set is complete. The embedded descriptor offset
  is fixed by the effects, consume, effect-kind and packed-code
  correspondences.
- Value 0 is a real fourth state meaning usable by neither.

**Confidence.** High for the predicate, the producers, the column and the
corrected player-character polarity.

**Amended.** The universal Human-constructor sentence is refuted
([`retracted.md`](retracted.md), EXP-0192, `PARTY-M20-031`). It read
"`Human`'s constructor builds `typeID = sex + 0x23` … or `sex + 0x21`"; the
overwrite occurs only in non-zero player-character constructor mode, and the
client has a separate low-type arm for `0x17/0x18`. Mission 20 falsifies only
that former universal constructor wording, not the wear rule: the predicate,
the item producers and the player-character bit polarity stand.

### ITEM-WEAR-056

- `tools/wearrule` walks `world.res::data/data.bin` on both preserved roots. The
  group-C title array is 18 strings with the same sha256 on both roots, and
  slot 15 is `sutableFor`.
- Armors, 30 rows: 19 fighter-only, 9 mage-only (`Hat`, `Cap`, `Low Hat`,
  `Cloak`, `Cape`, `Robe`, `Dress`, `Gloves`, `Shoes`), 2 both (`Ring`,
  `Amulet`).
- Shields, 9 rows: all 9 fighter-only.
- Weapons, 27 rows: 19 fighter-only, 2 mage-only (`Staff`, `Shaman Staff`),
  2 both (`BareHands`, `Plasma Sword`), 3 neither (`Sonic Beam`,
  `Flame Thrower`, `Boulder Thrower`). One row (`rem`) has a 17-cell parameter
  array whose every cell is `-1` on both roots, so slot 15 reads `-1` and both
  bits are set, which makes three rows with both bits set.
- MagicItems, 49 rows: 44 usable by both, 5 mage-only (`ITEM-WEAR-058`).
- The two censuses are identical across roots row for row once the root label
  is removed.
- An ordinal reading of the column is excluded twice over. The producers test
  bit 0 and bit 1 independently in one routine with no ordering between them.
  Value 3 occurs on `BareHands`, `Amulet`, `Ring` and `Plasma Sword`, which no
  ordering of fighter below mage places above value 2.

**Confidence.** High for the column identity and the per-row values: the title
array is measured on both roots, and the values come from a walk that consumes
`data.bin` to its last byte. Medium for reading the partition as fighter/mage
from the data alone, which is corpus agreement; the discriminating evidence for
that reading is `ITEM-WEAR-055`'s instruction side, not this census.

**Amended.** The `rem` clause is corrected by a re-measurement dated 2026-08-15
with this experiment's own `data.bin` walker over `world.res::data/data.bin` on
both preserved roots, with no new experiment ([`retracted.md`](retracted.md)).
The clause had read: one row (`rem`) carries no parameter array at all, so the
slot is absent and both bits stay clear. `Weapons[23]` has 17 parameter cells
and every cell is `-1`, and rows 22 and 24 parse with correct names and values
on either side of it, so the array is present and consumed exactly. The
published `group-c-census.csv` value `-1` for the row is correct; its
`no parameter array` verdict is not, because `param()` returns `-1` both for an
absent slot and for a stored `-1`. The two descriptor arms `AND` the slot value
with 1 (`L04761`) and with 2 (`L04763`) without a sign test, so a stored
`-1` sets both bits. No item is built from the row: its five-word material mask
is `0000` for all five shapes, so no (material, shape) pair is legal
(`ITEM-PICT-050`).

### ITEM-WEAR-057

- `EnumRefs callto:R0882` returns 2 hits, 2 distinct owners, 0 in orphan or
  undisassembled code.
- Site 1, presentation only: the shop cell painter `R0994` calls it at
  `L04836` and uses the result only to pick a background. Usable draws
  `[L04837]` (`backinv.bmp`); not usable draws `view+0xc8`
  (`backinvg.bmp`, the same background an empty cell gets, `SHOP-SCREEN-036`
  arm b). The icon is blitted either way at `L04838`, and no other routine on
  the shop screen calls the predicate.
- Site 2, refusal: `R0240`, the equipment doll's drop handler, slot
  `+0x7c` of the widget vtable at `L00722`, the routine `ITEM-DOC-053`
  identifies by its store into `[member+0x15c + slot*4]`. It calls the
  predicate at `L04839` and sets its refusal accumulator `EBP` at `L04840`
  when the result is 0.
- Four further conditions set the same accumulator: no held element
  (`L04841`); `[[this+0x5c] + 0x140] != 1` (`L04842`); `member+0x74` in
  {3, 7, 8} for slot index 0 or 1 only (`L04843`..`L04844`); and
  `ITEM-WEAR-058`'s spellbook gate. A sixth condition returns 0 earlier and
  separately: `member+0x14 != campaign+0x9b4` (`L04845`).
- On refusal the routine calls `[screen+0xe8]->vt+0xa4([screen+0x3d0])` and
  returns 0 at `L04846`. It does not reach `this->vt+0x80` at `L04847`, the
  only call in the routine that turns a drop into a move; does not write
  `member+0x15c + slot*4` (`L04848`); and does not set `member+0x18c` bit 3
  (`L04849`).
- The simulation: command `0x22`'s handler `R0061` and every routine its
  equip destination `cmd+0x0d == 1` reaches (`R0931`, `R0933`,
  `R0975`, `R0935`, `R0848` `Armor::Equip`,
  `R0849` `Shield::Equip`, `R0850` `Weapon::Equip`) contain no
  read of `actor+0x4c`, no call to `R0442` or `R0859`, no read of
  `member+0x18c` and no read of parameter 15. The `Data.bin` parameters they
  read are 5, 0xc, 0xd and 0xe.

**Confidence.** High for the two sites and the refusal behaviour: each is a
named instruction in a routine read whole, and `callto:` on a routine reached
by direct `CALL` from both owners has none of `docs/INSTRUMENT.md` rule 7's
blind spots. High for the simulation's silence about class: four disjoint
searches over one handler read whole plus its seven callees. Medium for the
client being the only enforcer anywhere: the search covered the equip path and
the whole-image call site set, not every UI route that could reach the same
command.

### ITEM-WEAR-058

- The base `Item` descriptor arm `R0995` sets bits 0, 1 and 2 together
  (OR with `0x7` at `L04850`), then clears bit 1 when `item+0x44 == 5`
  (the comparison at `L04851` and the mask `0xfd` at `L04852`). When `item+0x1c` is `-1` it
  writes the byte as `1` instead (`L04853`, `L04854`), leaving an item
  usable by neither class.
- `item+0x44` is assigned by three tests on the resolved `MagicItems` record's
  name CString at `record+0x4`: `Potion` gives 3 (`L04855`, `L04856`),
  `Book` gives 5 (`L04857`, `L04858`), `Scroll` gives 4 (`L04859`,
  `L04860`); no match leaves the constructor's 0.
- `R0996` is `strstr` returning `-1` for no match, and each arm is taken
  only on an exact 0, so all three are prefix tests.
- Corpus, both roots, 49 rows: 13 `Potion`, 5 `Scroll`, 5 `Book`, 26 neither.
  The five spellbooks `Book Air|Water|Fire|Earth|Astral` are therefore
  mage-only, and the five same-school scrolls are not.
- The second gate: `R0240` also asks the descriptor for characteristic
  `0x2a` (`L04861` passes `0x2a` to `R0997`) and refuses unless
  `member+0x18c & 2` and `member+0x1c & (1 << value)` (`L04862`,
  the shift at `L04863` and the bit test at `L04864`).
- The characteristic namespace is the effect kind: `R0998` pushes
  `effect+0x3c` as the id (`L04865`). The shipped `Magic` collection's row
  `0x2a` is titled `teachSpell`; row `0x29` is `castSpell`, and that one sets
  descriptor bit 4 at `L04866`.
- Kind 3 additionally clears descriptor bit 5, the has-effects overlay
  (mask `0xdf` at `L04867`).

**Confidence.** High for the three prefix tests, the bit clear and the second
gate: each is a named instruction, and the string helper is read whole. High
for the effect-kind namespace, which is the shipped `Magic` collection read on
both roots against the ids the emitter pushes.

**Unknown.** What `member+0x1c` holds and who writes it: it is read here and no
writer was located.

## Effects and weapon-borne casts

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-CASTSTATE-056 | A weapon-borne cast borrows two actor fields and preserves the item objects, but it rewrites the weapon-owned `Spell`. | High / Medium / Unknown | ● active (amended, partially retracted) | [EXP-0191](../experiments/EXP-0191-itemcast-training/) |
| ITEM-EFFGRAM-070 | An equipment cell has one first-brace frame and an ordered, failure-isolated effect tail. | High / Unknown | ● active | [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-EFFPOP-071 | The complete shipped equipment-cell population is 2,386 cells and 260 braced cells per root, with one malformed nested brace. | Medium | ● active | [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-EFFOBJ-072 | An Effect is a 0x48-byte Token-derived value object whose equality is narrower than copy. | High | ● active | [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-EFFMODE-073 | The effect operand dword is four grammars, and malformed numeric text is not uniformly rejected. | High / Unknown | ● active | [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-EFFSPLIT-074 | Item copy and every split deep-copy the ordered Effect list, but omit one serialized item byte, `+0x47`. | High / Unknown | ● active | [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-EFFDISP-075 | All 49 accepted effect keys, their operand widths and their state-0 equip/remove consumers are enumerated. | High | ● active | [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-CASTLINK-076 | `castSpell` is both an ordered general-list Effect and the source of a separate Weapon-owned Spell. | High / Medium | ● active (amended) | [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-EFFSAVE-077 | Effect persistence preserves ordered values but omits transient `+0x44`. | High / Medium | ● active | [EXP-0225](../experiments/EXP-0225-item-effect-grammar/) |
| ITEM-EFFARM-146 | No instruction in the 46 arm bodies of `R0843` stores into or points at actor `+0x10e..+0x113`; each arm tail then recomputes live `+0xce..+0xd3` through `vt+0x50`. | High / Medium | ● active | [EXP-0433](../experiments/EXP-0433-effect-arms/) |
| ITEM-EFFKEY-147 | Each of the 49 accepted effect keys adds to one named live or modifier field; the complete key-to-field-and-offset table is published, including the word that kinds 16, 19 and 21..24 add to. | High | ● active (amended) | [EXP-0433](../experiments/EXP-0433-effect-arms/) |
| ITEM-EFFSYM-148 | Apply and remove are one add of the signed operand times +1 or -1; the exceptions are caps, floors, the singleuse skip, elemental assignment and `teachSpell`, listed per key. | High | ● active | [EXP-0433](../experiments/EXP-0433-effect-arms/) |
| ITEM-EFFSHIP-149 | The shipped equipment cells carry 266 accepted effects over 16 keys per root, identical in EN and RU; none belongs to an arm body that stores into the damage-kind block. | Medium | ● active | [EXP-0433](../experiments/EXP-0433-effect-arms/) |

### ITEM-CASTSTATE-056

- Both routes set `actor+0x64 = weapon+0x80` and `actor+0x68 = weapon`, and
  clear both after the attempt. The non-null item pointer suppresses mana use
  and the immediate cast-training call.
- `Unit::Serialize` writes `+0x68` as an archive object reference and `+0x64` as
  a raw `u32`; a live-interval save carries both bit patterns. The world LOAD
  lifecycle explicitly remaps `+0x64` through `L04868` and `+0x68` through
  `L04869`, each replacing a map hit and clearing a miss (`SAV-908`). Later
  pointer validity and native consumption are untested.
- The attached `castSpell` record supplies byte spell id at `effect+0x40` and
  raw signed-`i16` power at `+0x42`. Every apply passes that same `weapon+0x80`
  object to the common fill, which reloads and power-adjusts serialized
  `Spell+0x09` Max Range and rewrites `+0x0e` damage base, `+0x0f` spread and
  `+0x10` duration scratch.
- The effect record, pointer and object identity survive, and no charge is
  decremented; the four filled fields do not remain unchanged.
- A separate post-cast arm destroys an item of kind `0x0e` and its `Spell`; the
  shipped staff is not that kind.
- Prismatic Spray id 14 separates the routes. The caster admission path applies
  the fan while these fields are live, and its release wrapper prevents
  duplication; the fighter rider reaches only that refusing wrapper.
- G2: spell id width, signed power width, serialized range, raw-pointer
  persistence and the destructive-kind test are engine code. The authored
  Data.bin corpus has 48 weapon-borne cells, 46 Human staffs plus Catapult and
  Ballista, and 18 powers `{1,5,10,15,25,30,34,35,40,50,60,63,65,70,82,90,98,99}`
  per root. It does not impose a 10/20 bound or bound runtime stock: the shop
  additionally generates ids `{1,11,13,14,20}` with price-derived random power
  capped at 100.

**Confidence.** High for field lifetime, suppression, serialized representation
and mutation scope: the two setters, two clearers, common-fill call, all fill
stores, serializer arms, award gate and destroy arm are among 201 raw-byte
assertions, and both direct wrapper callers were enumerated. Medium for the
authored equipment population and kind, which are identical corpus
observations on both roots.

**Unknown.** Raw-pointer validity after load; no runtime load witness was
obtained.

**Amended.** The clause that only `+0x68` is remapped is withdrawn
([`retracted.md`](retracted.md), EXP-0336, `SAV-908`). The world LOAD lifecycle
repairs raw `+0x64` through `L04868` and `+0x68` through `L04869`, with the
same map-hit replacement and miss clear. Cast lifetime, wire widths, the
destructive-kind branch and the later runtime Unknowns stand.

**Amended.** EXP-0575 narrows the raw-pointer Unknown. After LOAD a weapon-borne cast at action 3 rewrites `+0x64` from weapon `+0x80` at phases 0 and 5 before any read (`MAGIC-377`, `MAGIC-378`); an order-borne cast reads the restored `+0x64`, which is 0 when its Spell has no record, and a null one faults (`MAGIC-376`, `SAV-1264`). Validity of a mapped pointer after later callbacks stays Unknown.

### ITEM-EFFGRAM-070

- `R0991` takes the right-trimmed text before the first `{` as the item
  head, then takes bytes after it through the first `}`. No close means
  end-of-string, and text after the first close is ignored.
- `R0999` appends a comma, splits left to right and appends every
  non-null `R1000` result to a dynamic `CObList`.
- Keys are case-folded and resolved against 50 entries, with index 0 a rejected
  sentinel.
- Missing `=`, unknown key and unknown spell reject only that comma element;
  later elements remain. Duplicate valid keys remain as independent ordered
  nodes.
- No sort, deduplication, count comparison or fixed list budget occurs; a
  synthetic 64-effect tail is accepted.

**Confidence.** High. The splitter and both parser routines are read end to
end; delimiter, lookup-bound and append anchors are asserted against both
executables; opaque-string, unordered-map and fixed-budget alternatives are
directly contradicted.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Unknown.** Close-before-open and allocator (resource) exhaustion, which are
outside the bounded result.

### ITEM-EFFPOP-071

- Per root: `Humans` 215 rows × 10 = 2,150 cells, 909 non-empty and 258
  braced; `Units` 118 × 2 = 236 cells, 26 non-empty and 2 braced. EN and RU
  corresponding raw cells mismatch 0/2,386.
- Each root parses 266 accepted effects and one rejected token, with zero
  authored indeterminate operands, duplicate-key cells or missing closes. The
  maximum list length is three, in two cells.
- Sixteen of 49 keys occur: mind 1, reaction 1, healthMax 2, toHit 9,
  defence 66, absorbtion 7, speed 5, scanRange 7, protectionFire 35,
  protectionWater 22, protectionAir 37, protectionEarth 20, protectionAstral 2,
  skillPike 1, castSpell 48, damageBonus 3.
- The combined count is 520 braced cells but 522 opening-brace characters: row
  79 slot 4 of `Humans` in each root swallows
  `Rare Mithrill Chain Boots{defence=19` into an unknown second token and builds
  only the Gauntlets with defence 7.
- `castSpell` divides into 46 Human and two Unit cells per root.

**Confidence.** Medium. A complete committed walk of both roots, whose
corresponding cell texts are identical; parity is not independent variation.

### ITEM-EFFOBJ-072

- Kind is u8 `+0x3c`, mode u8 `+0x3d`, and `+0x40..+0x43` is one operand union.
- Copy `R1001` creates a new identity and preserves the Token base,
  kind, mode, full operand dword, Token `+0x0c` and transient dword `+0x44`.
- Equality `R1002` compares only kind, full operand dword and mode.
  Identity, all other Token fields, Token `+0x0c` and Effect `+0x44` are
  ignored.
- Item equality compares two non-stackable lists in lockstep and requires both
  to end together, so element order, count and duplicates matter while copied
  identity does not.

**Confidence.** High. Constructor allocation, every explicit copy store, the
complete three-comparison predicate and the ordered caller are read directly;
identity and whole-Token alternatives are discriminated.

### ITEM-EFFMODE-073

- Kinds 1..40 and 49 parse a signed-decimal prefix: mode 0/8 uses i32, and
  modes 1/2/4 observe i16 magnitude plus u16 `count<<4` ticks.
- Kind 41 is u16 spell id plus observed i16 power. Its power prefix admits plus
  and digits but not minus, so `:-20` becomes zero.
- Kind 42 is u16 spell id plus optional ticks.
- Kinds 43..48 split at the first hyphen into u8 low and u8
  `(high-zeroExtend(low))`, wrapping both bytes; no hyphen leaves zero.
- Exact `permanent`/`singleuse` produce modes 0/8. Otherwise the searched
  substrings `charges`/`duration`/`continuous` produce 4/1/2, and unknown
  suffix text produces 0.
- Empty decimal is zero and `12junk` is 12. A non-empty prefix for which `%d`
  makes no assignment leaves an unwritten operand without rejecting the Effect.
- Out-of-range input is also accepted.

**Confidence.** High for delimiter priority, field widths, narrowing, mode
selection and a true no-assignment destination: the complete routines and all
load-bearing bytes are read.

**Unknown.** The concrete operand produced by out-of-range `%d` input: this
experiment does not establish whether the executable's CRT assigns a saturated,
wrapped or other value.

### ITEM-EFFSPLIT-074

- Base copy `R1003` walks source order, allocates a fresh 0x48-byte
  Effect per node and invokes `ITEM-EFFOBJ-072`'s copy.
- Armor, Shield and Weapon copies call it. Weapon additionally creates a fresh
  owned Spell from the source Spell id instead of sharing identity or copying
  filled scratch.
- The four split virtuals decrement source count, allocate their concrete
  class, invoke its copy and set clone count to one.
- `Item::Serialize` stores u8 `+0x47`, but base copy neither copies that byte
  nor runs the default Item constructor before its explicit stores. Clone/split
  `+0x47` is therefore indeterminate, and a later save persists it.

**Confidence.** High for the four split paths, deep-copy identity, Weapon
reconstruction and the copy omission: all named routines and vtables are
complete.

**Unknown.** `+0x47`'s semantic meaning, and its actual value in any particular
allocation.

### ITEM-EFFDISP-075

- Armor, Shield and Weapon equip walk list order through `R0855`;
  unequip does the same through `R0854`.
- A fresh grammar Effect has Token `+0x0c=0`, so `R0565` dispatches
  multiplier +1 and `R1004` multiplier -1.
- The 50-slot table at `L04018` has 46 distinct arms; every arm reaches
  target `vt+0x50` recompute.
- `effect-keys.tsv` gives each executable/Data.bin key, operand representation,
  jump arm, class gate/clamp, target field and both-root occurrence count.
- Kinds 38..40 diagnose not implemented; kind 41 is a general no-op; 42 teaches
  a missing Spell; 43/49 share damage-base; 44..48 install elemental
  base/spread.
- Token-state values 8, 12 and 17 divert apply/remove before this general rule
  and are not produced by the equipment grammar.

**Confidence.** High. All table slots are byte-asserted on both images, every
arm and the common tail are read, and both ordered walkers have complete
3-owner call populations.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### ITEM-CASTLINK-076

- General kind-41 dispatch is a no-op before recompute.
- `R0858` walks the list and returns the first kind-41 Effect. Its three
  direct owners are Weapon construction and the two cast consumers.
- Construction uses the low spell-id byte at Effect `+0x40` to allocate
  `weapon+0x80`; casting reads raw signed-i16 power at `+0x42`.
- Weapon price special-cases kind 41 through Effect `vt+0x4c`.
- Weapon copy/split deep-copy the source Effect and reconstruct a fresh Spell
  from id.
- The source record therefore stays ordered, comparable and serialized in the
  item list, while the derived object owns cast runtime state.

**Confidence.** High for the dual role: the general no-op arm, the finder, the
three-owner population, Weapon build/copy and the price split rule out
general-only and weapon-tail-only alternatives. Medium for the 46 Human plus
two Unit shipped cells per root, which are identical corpus observations.

**Amended.** `ITEM-187` narrows the construction and copy clauses. The Weapon constructors (`R0889`, `R0665`) and fill (`R0887`) store 0 at `weapon+0x80`; the owner that allocates from the Effect id is `R1011`, whose one direct caller is equip (`L05247`). Weapon copy (`L08717`) builds the new Spell from the source Spell's id byte `+8`, not from the Effect, and stores 0 when the source has none.

### ITEM-EFFSAVE-077

- `Effect::Serialize` writes/reads the 37-byte Token head, u8 kind, u8 mode,
  u32 operand and u8 Token `+0x0c`: 44 bytes of body in that order.
- `R0951` writes a u32 list count, then archive object references in list
  order; load clears and appends that count in archive order.
- Eight self-framed new-class first-instance witnesses, one in each of four
  saves per root, all decode as kind 8, mode 1, operand `0x03c00064`, Token
  state 0. They establish a real archived Effect body, not a census of later
  object references.
- Arbitrary high-bit words were rejected as unframed tags.

**Confidence.** High for static writer/reader order and the omitted `+0x44`.
Medium for the bounded eight-witness save population, whose EN/RU files are
byte-identical.

### ITEM-EFFARM-146

- `R0843` is the Effect `vt+0x48` dispatcher: `this` = Effect,
  argument 1 = actor, argument 2 = multiplier. `R0565` (`vt+0x40`,
  +1) and `R1004` (`vt+0x44`, -1) reach it. Its only references are
  the `.rdata` slots `L04015` and `L04016`, one in each Effect vtable
  (`L02981`, `L02980`); there is no direct caller.
- The jump table at `L04018` has 50 dwords and 46 distinct targets. The
  the bound comparison with `0x31` sends a larger index to a diagnostic arm that stores no
  actor field.
- Every arm was disassembled to its jump to the `L04870` tail. The extraction
  lists 43 distinct stored displacements: actor `+0x1c`, the live fields
  `+0x84..+0x8c`, `+0x94`, `+0x9a`, `+0xa4`, `+0xbe`, `+0xc0`, the modifier
  fields `+0xd4..+0x10c`, the dirty word `+0x150`, and mover `+0x0a`. None
  lies in `+0xce..+0xd3` or `+0x10e..+0x113`; these are arm-body stores. Kind 25 stores the u16 at
  `+0x10c..+0x10d`, which ends one byte before the damage-kind block.
- Calls from an arm: the class predicates `R0442` and `R0859`
  (actor as `this`, a test), `vt+0x30` (humanoid test), and for kind 42 the
  spellbook routines `R0017`, `R0464`, `R0463` and the
  allocator. Kind 42 passes the spellbook at `actor+0x140` or a new object,
  never the actor.
- No arm body contains `LEA`, `REP`, `MOVS`, `STOS`, `memcpy` or `memset`, so
  the arm bodies, read instruction by instruction, have no bulk or pointer
  form of such a store.
- Every arm tail is a call through the function pointer at `actor+0x50`. For a Human that is the derive
  `R0280` (`HERO-ORDER-014`, `HERO-CLASS-020`): it clears live `actor+0xbe`
  (0x16 bytes) and folds the modifier back in (`R0840`, `R0875`,
  `R0845`). So an apply or remove rewrites live `+0xce..+0xd3` from the
  modifier bytes, which no arm body changes.
- The prelude stores one value, `word [actor+0xd8] = 0` when that signed
  word exceeds `0x18`. The common tail is a `vt+0x50` call and the return.
- Table `effect-arm-table.tsv` column `stores_in_0x10e_0x113` reads `none`
  for all 50 kinds; `armtable.py` stops with exit 1 if an extraction differs
  from its per-arm model.

**Confidence.** High for the arm bodies, the prelude and the tail, read as
instructions on `rom.exe`, which is byte-identical in both roots: the live
alternative A2 (an arm adds an 8-bit value into the block) is excluded for
every arm body. Medium for the effect-level statement that no effect apply or
remove changes `+0x10e..+0x113`, callees included; it rests on the whole-image
sweep of `HERO-MODDK-161`.

**Unknown.** Token states 8, 12 and 17 divert in `R0565` and
`R1004` before this dispatcher. The equipment grammar does not
produce them (`ITEM-EFFDISP-075`); the whole-image sweep of
`HERO-MODDK-161` found no store into the block in those routines either.
The `vt+0x50` callees (the derive and its sub-routines) were not read whole for this claim, and the Unit-family callee was not read.

### ITEM-EFFKEY-147

- Operand `S` is defined in `ITEM-EFFSYM-148`. "Modifier" means the 0x40-byte
  object at `actor+0xd4`; "live" means the actor's own field. Complete table
  with key names, jump arms, gates and `+0x150` flag bits:
  `effect-arm-table.tsv`.
- 1 price: `actor+0x1c` i32. 2 body, 4 reaction, 3 mind, 5 spirit: live
  `+0x84`, `+0x86`, `+0x88`, `+0x8a` u16, and modifier byte `+0xd4`, `+0xd5`,
  `+0xd6`, `+0xd7`.
- 6 health: live `+0x94`. 9 mana: live `+0x9a`. 7 healthMax: live `+0x94` and
  modifier `+0xdc`. 10 manaMax: live `+0x9a` and modifier `+0xe0`, mage only.
  8 healthRegeneration: modifier `+0xde`. 11 manaRegeneration: modifier
  `+0xe2`, mage only. 12 toHit: modifier `+0xe6`.
- 13 damageMin, 43 damage and 49 damageBonus: modifier u8 `+0xf4` (damage
  base). 14 damageMax: modifier u8 `+0xf5` (spread). 44..48 damageFire,
  Water, Air, Earth, Astral: assign modifier `+0xf9` and `+0xfa` from
  operand bytes `effect+0x40`, `+0x41` and `+0xfb` = 1..5.
- Four keys choose by `vt+0x30` (humanoid, true on the `L00002` and
  `L00003` families). 15 defence: modifier u16 `+0xfe`, else live `+0xbe`.
  16 absorbtion: modifier `+0x100`, else live `+0xc0`. 17 speed: modifier
  `+0xd8`, else live `+0x8c`. 19 scanRange: modifier `+0xe4`, else live
  `+0xa4`, both with `S` shifted left 8 first.
- 20..25 protection0, Fire, Water, Air, Earth, Astral: modifier u16 `+0x102`,
  `+0x104`, `+0x106`, `+0x108`, `+0x10a`, `+0x10c`; no live store.
- 26 fighterSkill0 and 32 mageSkill0 write modifier `+0xe8`; 27..31 (Blade,
  Axe, Bludgeon, Pike, Shooting) and 33..37 (Fire, Water, Air, Earth,
  Astral) write `+0xea`, `+0xec`, `+0xee`, `+0xf0`, `+0xf2`. Kinds 26..31
  need the fighter gate (`R0859`), kinds 32..37 the mage gate
  (`R0442`). 18 rotationSpeed: mover (`actor+0x154`) `+0x0a` u8.
- 0, 38..41 change no actor state. 42 teachSpell adds a missing Spell to the
  spellbook.
- Answer to the DIV-1659 question: absorption (16) adds to modifier `+0x100`
  on a humanoid; sight (19) to modifier `+0xe4`; protections 21..24 to
  `+0x104`, `+0x106`, `+0x108`, `+0x10a`. The folds of `HERO-MOD-016` and
  `HERO-FOLD-033` add these modifier words into live `+0xc0`, `+0xa4` and
  `+0xc4..+0xca`.

**Confidence.** High. All 50 table slots were byte-asserted against the
extraction in `armtable.py`; each field offset is an instruction operand.

**Unknown.** What `vt+0x50` does for the `L00001` Unit family: kinds 20..25
write only the modifier on every class, and whether a non-humanoid actor
folds it into the live protections was not read.

**Amended.** `MAGIC-476`: the Unit family's `vt+0x50` is `R0836`, which writes only `+0xa0` and reads no modifier protection word; whether another routine folds those words for a non-humanoid actor is Medium.

### ITEM-EFFSYM-148

- `S = multiplier * operand`. The operand is the signed low word at
  `effect+0x40` when the mode byte `+0x3d` has bit 1, 2 or 4 (duration,
  continuous, charges; masks at `L04012`, `L04013`, `L04014`), else
  the signed dword (modes 0 and 8; singleuse mask `L03991`).
- Every add arm computes `field + S` at the field's own width, so a modifier
  byte wraps modulo 256 and a modifier word wraps modulo 65536, and remove is the exact inverse
  except where this card lists it. Kind 19 shifts `S`
  left 8 first (still an exact inverse). Kind 43 drops the spread byte of the
  operand range, so the stored base byte is not the inverse of the range.
- Caps, no floor: kinds 2..5 cap the live word at 100 after the add; kind 6
  caps health at `+0x96`; kind 9 caps mana at `+0x9c`. A remove after a cap
  does not restore the capped amount.
- Floors at 0 (signed below 0 becomes 0): kinds 20..25 on the modifier word;
  kind 15 on the live word (non-humanoid path only); kind 16 on the modifier
  word (humanoid path only). The other path of kinds 15 and 16 has no floor.
- Kinds 2..5 skip the modifier byte when the Effect mode has bit 8
  (singleuse); the live word always changes.
- Prelude: a signed modifier speed `+0xd8` above `0x18` is zeroed before
  every dispatch of any kind.
- Kinds 44..48 assign `+0xf9`, `+0xfa`, `+0xfb`; the multiplier is ignored,
  so remove writes the same bytes and restores nothing.
- Kind 42: apply adds a missing Spell; remove passes the negated id to the
  same lookup and is not an inverse.
- An arm with flag bits ORs them into `actor+0x150` (table column
  `dirty_flags_or_actor_0x150`). Every arm ends in the `vt+0x50` recompute.

**Confidence.** High for the arithmetic structure, read from the
instructions. No arm was executed.

**Unknown.** Whether any shipped operand reaches a cap or floor (the
population is `ITEM-EFFSHIP-149`; no operand was run through the caps).

### ITEM-EFFSHIP-149

- Input: the committed equipment-cell population of `ITEM-EFFPOP-071`
  (`tools/itemeffect`), 260 braced cells per root, joined to the arm table of
  `ITEM-EFFKEY-147`. Rows carry collection, runtime row, slot, position,
  key, mode and raw dword; the signed operand is the low word for modes 1, 2
  and 4 and the dword otherwise.
- 266 accepted effects per root, 16 keys; EN and RU rows are equal on
  (collection, row, slot, position, kind, key, mode, raw), 266 of 266.
- Per key (EN = RU): castSpell 48, defence 66, protectionAir 37,
  protectionFire 35, protectionWater 22, protectionEarth 20, toHit 9,
  absorbtion 7, scanRange 7, speed 5, damageBonus 3, healthMax 2,
  protectionAstral 2, mind 1, reaction 1, skillPike 1.
- 189 effects per root (defence, absorption, protections) target the defence
  half of the modifier, `+0xfe..+0x10d`. 0 per root belong to an arm whose
  body stores into `+0x10e..+0x113` (no arm body does, `ITEM-EFFARM-146`).
- Per-item keys, operands and modes: `effect-rows.tsv`.

**Confidence.** Medium: the join is exact, but the population inherits the
grade of `ITEM-EFFPOP-071`, including that claim's one malformed nested
brace, and the absence result inherits the arm-body scope of
`ITEM-EFFARM-146` (the effect-level statement is Medium).

**Unknown.** Items produced at run time (enchantments, drops, magic items)
are outside the committed cells.

## Authored enchantments, death drops and item producers

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-AUTHCAST-086 | The shipped Human `castSpell` authoring population is 46 slot-0 Weapon cells per root, not 46 loose Effects or actor instances. | Medium | ● active | [EXP-0227](../experiments/EXP-0227-authored-enchantments-death-drops/) |
| ITEM-AUTHDROP-087 | In a shipped single-player campaign map, a placed non-`NPC` Human's authored staff reaches its death sack as the same object; an `NPC`-named template's staff is destroyed. | High / Medium | ● active | [EXP-0227](../experiments/EXP-0227-authored-enchantments-death-drops/) |
| ITEM-DRAGON-088 | All four Dragon definitions author only an innate Flame Thrower, and death explicitly withholds it. | High / Medium | ● active | [EXP-0227](../experiments/EXP-0227-authored-enchantments-death-drops/) |
| ITEM-DRAGDROP-089 | The enumerated authored-equipment, type-8, script, direct/reference and shared-death populations contain no Dragon staff or enchanted-item death producer. | Medium | ● active | [EXP-0227](../experiments/EXP-0227-authored-enchantments-death-drops/) |
| ITEM-MAGVAL-090 | `R1005` initially copies an ordinary `MagicItems` row's parameter 0 to `item+0x1c` as signed `i32`, without a sign branch at assignment. | High / Medium | ● active (amended, partially retracted) | [EXP-0227](../experiments/EXP-0227-authored-enchantments-death-drops/), [EXP-0275](../experiments/EXP-0275-consumable-use/) |
| ITEM-PRODUCER-091 | The repaired `EnumRefs` reference-manager and `.rdata` populations contain three packed-item-factory owners. | Medium | ● active | [EXP-0227](../experiments/EXP-0227-authored-enchantments-death-drops/) |

### ITEM-AUTHCAST-086

- Suffix resolution against `Weapons` identifies every head as `Staff` or
  `Shaman Staff`; both rows carry `sutableFor = 2`.
- The cells belong to 36 Data.bin template names without uppercase `NPC` and
  ten with it.
- `human-staff-templates.tsv` retains all 46, including unplaced definitions,
  rather than selecting only a mission witness.

**Confidence.** Medium. A complete Data.bin walk on both roots, whose
corresponding cell strings are identical; parity is not independent variation.

### ITEM-AUTHDROP-087

- Slot 0 constructs a Weapon and equips it at actor `+0x74`. Death accepts its
  nonzero suitability, unequips it into actor `+0x7c`, then hands that
  container to the sack wrapper.
- The case-sensitive template-name search runs after worn equipment is moved
  and destroys the container on a match.
- The other suppression input is `Player+0x5c != 0` in multiplayer
  (`ITEM-DEATH-012`). All 28 campaign maps author the scalar that clears the
  multiplayer flag (`ALM-MODE-070`).
- Campaign corpus, per root: 76 staff-template placements, 49 eligible and 27
  `NPC`-suppressed.
- Loose-map rows retain their owner and placement joins; their non-`NPC`
  eligibility is unevaluated because player state is not in the map.

**Confidence.** High for the object route and the two suppression inputs,
reusing `ITEM-DEATH-012` and `ALM-MODE-070`. Medium for 76/49/27: a complete
two-root campaign corpus with identical relations.

### ITEM-DRAGON-088

- Data.bin `Units` rows 112..115 (`Dragon`, `.2`, `.3`, `.4`) each carry
  `Flame Thrower` in slot 0, an empty slot 1 and no `castSpell`.
- The matching `Weapons` row has `sutableFor = 0`. Death reads column 15 and
  skips the weapon-to-container move exactly on zero.
- The campaign placements resolve by the loader's `(param29,param30)` pair to
  the four rows, with counts 2/6/4/9 per root.

**Confidence.** High for the death gate and the row resolution. Medium for the
four-row and 21-placement populations, which are corpus measurements.

### ITEM-DRAGDROP-089

- The bounded negative covers all 21 campaign placements per root and every
  loose placement:
  - zero type-8 stock elements;
  - zero type-8 ground elements at the actor cell;
  - zero targets among all item/container instants (7 create, 43 remove,
    3 container-to-sack, 0 transfer);
  - no constructor in the shared death body or in the enumerated
    direct/reference producer population.
- The full roots contain 135 EN / 37 RU Dragon placements because their
  loose-map sets differ; all remain in `dragon-placements.tsv`.
- Flame Thrower is excluded by `ITEM-DRAGON-088`, not counted as item evidence.

**Confidence.** Medium, scoped to the named corpus and producer families:
complete joins plus routine reads and caller enumerations. A computed target
outside Ghidra's reference and `.rdata` populations remains a static blind
spot.

### ITEM-MAGVAL-090

- Scroll and Book are name-derived exceptions inside that routine:
  - Scroll resets, sums spell-derived kind-41 values and falls back to
    parameter 0 only on a zero sum;
  - Book reads only the first Effect's signed `+0x40` as a spell id, assigning
    Spells parameter 21, or zero when empty; there is no Book loop
    (`ITEM-VALUE-115`).
- `Quest Item31` therefore leaves construction at 10,000, and ordinary quest
  rows authored as -1 leave it at -1.
- This is not a global denial of sentinel semantics: the later descriptor path
  gives `item+0x1c == -1` a special arm (`ITEM-WEAR-058`).

**Confidence.** High for the narrow initial signed assignment, asserted on both
executables. Medium for the full Scroll/Book routine reading, whose semantic
listing is not committed.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Amended.** The Book list-traversal clause is refuted
([`retracted.md`](retracted.md), EXP-0275, `ITEM-VALUE-115`). It had read:
Book overwrites with each effect's spell value in order, ending at the last or
zero when empty. Book gets only the first Effect, prices its signed id through
Spells parameter 21 and exits with no back edge; empty is zero. The Scroll loop
and the initial signed assignment stand.

### ITEM-PRODUCER-091

- `callto:R0519` returns 3 hits / 3 owners / 0 orphan: `R0461`,
  `R0262` and `R0964`.
- The first two are type-8 map load and script instant 12.
- In the read portion of the third body the object formats a UI value and is
  immediately passed to its deleting destructor at `L04871..L04872`; no
  actor, container or sack sink was found.
- The same population method gives the sack maker 6 calls / 5 owners /
  0 orphan, and the death inventory routine one direct caller.

**Confidence.** Medium for the owner interpretation and bounded exclusivity:
the hit lists are committed, but the transient body listing is not, and
computed targets remain outside the instrument.

## Enchanted-item trail

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-STARFLAG-096 | The normal compact item-display route adds bit `0x20` for a nonzero-picture item with a nonempty Effect list, except that a Potion explicitly loses it. | High / Unknown | ● active | [EXP-0256](../experiments/EXP-0256-enchanted-item-star-animation/) |
| ITEM-STARSURF-097 | The extra item-cell pixels have two direct renderer calls: mission inventory, and one shared shop painter reached by shelf, shown-member backpack and trade-tray wrappers. | Medium | ● active | [EXP-0256](../experiments/EXP-0256-enchanted-item-star-animation/) |
| ITEM-STARPIX-098 | The extra layer is procedural RGB `(255,0,255)`, not archive frames. | High / Unknown | ● active (amended) | [EXP-0256](../experiments/EXP-0256-enchanted-item-star-animation/), [EXP-0806](../experiments/EXP-0806-families-b/) |

### ITEM-STARFLAG-096

- `R0883` requires nonzero `item+0x40`, then calls virtual `+0x54`. The
  Item, Armor, Shield and Weapon slots all reach `R0998`, whose nonempty
  `item+0x20` arm ORs `0x20` into compact-record byte `+4`.
- `R0883` itself also sets bit `0x40` from Item Token `+0x08` and clears that field (`L04873`..`L04874`, `SAV-1114`), and sets or clears bit `0x80` from `item+0x14`. This claim concerns bit `0x20` only; the two claims name different bits of one byte and do not conflict.
- Base Item then tests `item+0x44 == 3` and clears the bit. `ITEM-STACK-003`
  identifies 3 as the `Potion` prefix result.
- The incoming equipment, inventory and shop builders copy compact `+4` to
  display `+8`, and both cell painters gate the extra pixels on
  `display+8 & 0x20`.
- The writer has 10 direct calls across four owners, and the extension has
  four, one per concrete item class.

**Confidence.** High for the selector, the Potion counterexample and the three
copy paths: 44 exact raw anchors and complete named direct-call populations on
byte-identical EN/RU executables.

**Unknown.** An artificial client record, or a producer outside the normal
compact-record population.

### ITEM-STARSURF-097

- `callto:R1006` is exactly `L04875` and `L04876`; `.rdata` contains
  zero dwords equal to the entry.
- The shop painter has three direct wrappers, at `L04877`, `L04878` and
  `L04879`.
- Of the four non-check `graphics\inventory\` composers, `L04796` is the
  shared grid-icon loader, and `L04797`, `L04799`, `L04800` build the
  mission, character-pane and shop held-item cursors. Those cursors compose
  only the base `.16a`.
- Worn character/world equipment uses the separate `.256` figure path and has
  no call in the same bounded census.

**Confidence.** Medium for surface exclusivity. Exact direct-call,
initialized-pointer, vtable and repaired function populations account for the
named paths on both executable roots, but a runtime-computed target stored in
neither population remains possible.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### ITEM-STARPIX-098

- Every grid constructor builds 1,024 x/y pairs as `rand()/0x1ff+8` in instance
  tables, hence coordinates 8..72.
- The shared CRT source is the LCG `state=state*0x343fd+0x269ec3`, returning
  `(state>>16)&0x7fff`.
- Slot phase `q` selects `(q>>1-age)&0x3ff` and introduces one coordinate every
  two increments. After startup seven centres use alpha
  `63,127,191,255,191,127,63` and repeat coordinate selection after 2,048
  increments.
- Each centre is a 13-point plus/diamond kernel: centre `a`, axial distance one
  `floor(3a/4)`, axial distance two `floor(a/2)`, diagonals `floor(a/4)`.
- Its item-relative footprint is 6..74 inside the 80x80 icon.

**Confidence.** High. Exact constructor, RNG, renderer and kernel bytes, 3/7/13
complete direct-call populations and executable re-derivation agree on both
roots; stored-frame and static-frame alternatives are discriminated.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Unknown.** The exact seed, and the intervening CRT draws before a grid is
constructed.

**Amended.** ROM1 RU and EN, High for the listed instructions. The seven calls from R1006 share this kernel. For the stated alphas, the signed divisions truncate to the listed floors.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `R2373` | Call R2362 once at centre, four times each at axial distances 1 and 2 and on diagonals. | call L27051 |

## Enchanted-item trail: phase and placement

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-STARPHASE-099 | The trail phase belongs to a visible grid slot, not to an item, and the mission and the shop advance it on different clocks. | High / Unknown | ● active | [EXP-0256](../experiments/EXP-0256-enchanted-item-star-animation/) |
| ITEM-STARCOMP-100 | Trail geometry is common and icon-relative, but its placement and occlusion are surface-specific: the mission inventory and the shop differ. | High / Unknown | ● active | [EXP-0256](../experiments/EXP-0256-enchanted-item-star-animation/) |

### ITEM-STARPHASE-099

- `R1007` increments the phase of each eligible visible slot. It has
  two callers: the `0x401` message arm and shop paint.
- The mission advances the phase on `0x401`. Ordinary pause posts no `0x401`
  (`SESS-PAUSE-020`), so pause holds it.
- The shop advances it once per paint, with no pause-bit test.
- A selected singleton is omitted from the grid, and its held cursor has no
  trail. A remaining stack continues normally.
- Scroll-down shifts phases toward slot zero and clears the new final slot.
  Scroll-up shifts them upward but leaves phase zero unchanged. This
  asymmetry directly refutes a phase keyed by item identity.

**Confidence.** High for the two static clocks, the mission pause join, the
selected-singleton rule and the asymmetric slot shifts: exact bytes plus the
complete two-call population.

**Unknown.** Actual shop message and repaint scheduling, and presentation while
paused: the shop's repaint cadence and paused-shop coexistence remain runtime
Unknowns.

### ITEM-STARCOMP-100

- Mission origins are `x=left+32+((screenW-240)%80)/2+80*i`, `y=top+6`. The
  mission inventory rectangle is `(0,H-90,W-160,H)`, which gives
  `(32+80i,396)` at 640x480.
- Shop origins are `view.left+cell.left,view.top+cell.top+1`.
- The point blender clips to the renderer-global half-open rectangle
  `[L01503,L01505) x [L01504,L01506)`. The trail installs no per-cell
  clip; its 6..74 footprint stays inside the 80x80 icon.
- Layer order differs by surface. Mission: base icon, quantity, trail. Shop:
  background, base icon, trail, quantity, then later price layers. One
  universal layer order is therefore false.

**Confidence.** High for the arithmetic, the clip accesses and the instruction
order on the two positive paths, with exact raw anchors on both roots.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

**Unknown.** The active global clip values at every caller, and runtime pixel
occlusion.

## Whole-item movement

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-WHOLE-128 | A whole extraction and a non-merging insertion move the existing Item pointer; they are not a copy. | High / Medium / Unknown | ● active (amended) | [EXP-0285](../experiments/EXP-0285-whole-item-transfer/) |
| ITEM-MERGE-129 | A container merge retains the destination Item, not the incoming Item. | High / Medium | ● active | [EXP-0285](../experiments/EXP-0285-whole-item-transfer/) |
| ITEM-GROUNDMOVE-130 | New-Sack adoption, existing-Sack draining and pickup have different identity and flag outcomes. | High / Medium / Unknown | ● active | [EXP-0285](../experiments/EXP-0285-whole-item-transfer/) |
| ITEM-EQUIPMOVE-131 | Armor, Shield and Weapon equip move the existing Item pointer, but equipment pointer movement does not imply that all nested state is preserved. | High / Medium / Unknown | ● active | [EXP-0285](../experiments/EXP-0285-whole-item-transfer/) |
| ITEM-SPELLMOVE-132 | Weapon equip and unequip change the identity of the Weapon-owned Spell without an Item split. | High / Unknown | ● active | [EXP-0285](../experiments/EXP-0285-whole-item-transfer/) |

### ITEM-WHOLE-128

- `R0095` takes the whole pointer when the requested quantity is at least
  the Item's u16 count (`L04880 -> L04881`). Count one with request one
  never reaches split `vt+0x40`.
- Nonmerge `R0930` stores that pointer in a list node and updates the
  container load.
- The inspected take/add/list bodies contain no Item-receiver store to the
  serialized Token fields or to the Position reached through Item `+0x10`.
- `R0450` drains quantity one repeatedly, so a count above one can still
  split before insertion.
- This bounded helper result does not establish a complete transitive write set
  for command, equipment, sender or actor callbacks.

**Confidence.** High for the branch, the pointer flow and the node/count
stores, verified against the PE image. Medium for the bounded
no-store result.

**Unknown.** Transitive callbacks, and aliased or malformed graphs.

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the read take, add and list bodies.

### ITEM-MERGE-129

- `R0930` requires incoming stackability, equal item codes and candidate
  stackability.
- It then writes destination count = old destination count + incoming count
  (`L04882`), writes destination Token `+0x08` = old destination flags OR
  incoming flags (`L04883`), and deleting-dispatches the incoming object at
  `L04884`.
- Its direct merge body does not copy the incoming Position or `+0x14` into the
  retained Item.
- Same-pointer extraction is therefore insufficient to establish final Item
  identity, even with count one.
- The rule concerns the named valid-object branch, not pointer aliases or
  deletion side effects through other references.

**Confidence.** High for the predicate, the destination stores and the incoming
deletion. Medium for the bounded absence of other retained-head stores beyond
the inspected body.

### ITEM-GROUNDMOVE-130

- New Sack: `R1008` stores the supplied container at Sack `+0x40`
  (`L04607`).
- Existing Sack: `R0472` instead calls `R0450` when a Sack already exists
  (`L04885`), draining and deleting the supplied container. Death and DropAll
  reach that same branch.
- Pickup writes every incoming Item's Token `+0x08 = 1` at `L04886` before
  draining. A pickup merge therefore leaves the retained destination flags =
  old destination flags OR 1, not OR the incoming pre-pickup word.
- The new Sack allocates and copies its own Position through
  `R1009 -> R1010`; this does not set the contained Item Position.
- The GiveAll/XferItem direct bodies use drain or take/add without the pickup
  stamp.

**Confidence.** High for the branch, the adoption pointer, the Item flag source
and the Sack Position receiver. Medium for direct-body Item Position/reference
nonmutation.

**Unknown.** Registration/sender transitive effects, and actual runtime reach.

### ITEM-EQUIPMOVE-131

- Armor/Shield/Weapon equip and unequip use the existing Item pointer while
  writing actor slots and actor stats. Displaced pieces may merge on
  reinsertion.
- These direct item-class bodies contain no serialized Item Token/Position
  store, but call Effect `+0x40/+0x44` and the actor recompute.
- Base Item equip is different. With positive actor HP it changes zero Effect
  mode `+0x3d` to 8, dispatches Effect attach, then deletes the Item. Its
  unequip is an error path.
- Effect attach can copy into the actor list or change an existing actor
  Effect's operand.
- State8 apply has a referenced-actor callback. State0 dispatch and the actor
  callbacks prevent a universal nested/head no-write conclusion.

**Confidence.** High for the resolved virtual targets, the slot identity flow
and the explicit consume-mode/deletion stores. Medium for the direct-body
no-Item-head-store boundary.

**Unknown.** Complete transitive effects, and aliases.

### ITEM-SPELLMOVE-132

- Equip `R0850 -> R1011` finds the first kind41 Effect. If one is found,
  `R1012` deletes any old Spell and stores a new 0x14-byte Spell at Weapon
  `+0x80` (`L04887`), or null on allocation failure. With no matching
  Effect, that helper writes no Spell field.
- The id is the low byte of Effect `+0x40`. For a valid nonzero id,
  `R0463 -> R0624` writes:
  - Spell `+0x08` from that id;
  - `+0x09` from the low byte of Spells row parameter6, after the constructor
    default1;
  - `+0x0a` from parameter18 == 1, after default0;
  - `+0x0c` from the low word of parameter1.
- `R1013` serializes these four values plus `this`.
- Unequip deletes a nonnull Spell at `L04888` and zeroes Weapon `+0x80` at
  `L04889`, without removing the source Effect.
- The Item allocation survives, but its nested archive graph changes. Freed
  addresses may be reused, so numerical key inequality is not required.

**Confidence.** High for the constructor, delete and store paths and their
sources.

**Unknown.** Invalid database ids, allocator failure recovery, runtime
occurrence and transitive callback effects.

## Sack visual frame

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-136 | The client message dispatcher's opcode-`0x7a` case writes `CBackPack+0x20`, the ground-sack painter's frame field; that case is not shown to be the field's only writer. | High / Medium | ● active | [EXP-0379](../experiments/EXP-0379-sack-frame-ladder/) |
| ITEM-137 | The sole opcode-`0x7a` producer found in `.text` is `R0562`'s Sack branch, which writes the frame field from `Sack+0x1c` through `log10`, not from weight or item count. | High / Medium | ● active | [EXP-0379](../experiments/EXP-0379-sack-frame-ladder/) |
| ITEM-138 | For the producer `ITEM-137` found, the frame index ascends: `log10` is monotonic increasing over `Sack+0x1c`'s positive domain, so a larger recomputed value never yields a lower frame index. | High / Medium / Unknown | ● active (amended) | [EXP-0379](../experiments/EXP-0379-sack-frame-ladder/) |

### ITEM-136

- `CBackPack+0x20` is the field `SPR256-077` shows the ground-sack painter
  reads at both its draw calls. This write closes the
  server-Sack/client-CBackPack join `ANIM-CATEGORY-084` left unestablished.
- `ANIM-072`'s dispatcher `R0509` pops from `[L00625]` and dispatches
  on the popped message's `+0x9` byte. A replay of its own two-level table lands
  raw opcode `0x7a` on case index 16, block `L04890`..`L04891`. The table
  is:
  - a range check of opcode−3 against limit 187;
  - a byte remap table at `L02523`;
  - a dword jump table at `L02524`.
- The block's fall-through target (`L04891 -> L02770`) is `ANIM-072`'s own
  shared match tail.
- Both arms of the block write `CBackPack+0x20 = (byte)msg+0xd`, then clamp it
  to a signed maximum of 5 (`CMP …,5 / JLE`). No lower clamp is needed: the
  source is a zero-extended byte.
  - Existing-record arm: `L04892`..`L04893`.
  - Newly-constructed-record arm: `L04894`..`L04895`.
- The newly-constructed-record arm's CBackPack comes from `R1014`, whose
  sole direct caller anywhere in `.text` is this arm (`L04896`).
- The same arm calls a nine-argument helper, `R1015` (`L04897`), that
  stores its own second argument, a literal `1`, to `CBackPack+0x20` at
  `L04898`, eleven instructions before the clamped write overwrites it. This
  second, earlier write inside the same case is harmless to the drawn frame.
- A full-CFG scan of the dispatcher's whole 7325-instruction body finds nine
  stores of a value to a `+0x20` field of an arbitrary base: the four named above inside case
  `0x7a`, and five elsewhere, at `L02143`, `L03224`, `L03226`,
  `L03015` and `L03017`, whose object class EXP-0379 did not verify.
  - `L03224` falls inside the address range `UNIT-STRUCTCONT-078` (promoted)
    names as the client's own opcode-`0x82` Building arm
    (`L04899`..`L04900`), a different message tag entirely.
  - The other four are unchecked either way.
- The producer side of this join, what writes `msg+0xd`, is `ITEM-137`. This
  claim extends `ANIM-072` rather than restating it: that claim's own Unknown
  names `R0611`/`R0562` as unread for server-broadcast transport.

**Confidence.** High for the case resolution, a programmatic replay of the
dispatcher's own tables rather than a hardcoded case address; for the
write/clamp instructions in both arms; for the sole-caller fact for the
no-argument CBackPack constructor; and for the helper's own harmless write.
Medium for "the field's only writer": the full-CFG scan of the dispatcher's own
body finds five further `[reg+0x20]` stores outside case `0x7a`, one inside a
different, already-published message arm and four of unverified class. The
search is bounded to one function, not a proof over every path that can reach
a CBackPack instance.

### ITEM-137

- `R0562` is the generic notify routine, the one `ANIM-072` names as its
  own unread Unknown for server-broadcast transport.
- `go run ./tools/claim -k "R0562"` (`evidence/corpus-searches.txt`) returns
  16 rows. Excluding `ANIM-072` itself and EXP-0379's own three, three of the
  remaining twelve read inside this routine's body for other purposes:
  - `SAV-POSTLOAD-221`: its Sack- and Building-class arms' handling of the
    Position field;
  - `SAV-678`: its null-recipient broadcast publish step;
  - `UNIT-STRUCTCONT-078`: its Building-class arm's HP-field message write.
- The other nine (`ANIM-071`, `ANIM-BLOW-019`, `SAV-POSTLOAD-223`,
  `TRIG-DROPALL-024`, `TRIG-PROPERTY-036`, `TRIG-CHECK-053`,
  `UNIT-STRUCTUSE-090`, `UNIT-STRUCTUSE-091`, `UNIT-STRUCTZERO-080`) cite it
  only as a call target, without reading its internals. None of the twelve
  reaches its Sack branch or its opcode/`log10` computation.
- The Sack branch is reached only after, in order:
  1. a null/non-null recipient-argument split (`ebp+0xc`, `L04901`);
  2. a null-object early exit (`L04902`..`L04903`);
  3. a virtual call through the object's own vtable slot `+0x2c` (`L04904`),
     where only a zero return proceeds (`L03102`). Sack's own vtable
     (`L04622`, `ITEM-SACK-010`) has an eight-instruction stub at that slot
     (`L04905`) that always returns 0;
  4. the class test `R0214` (a virtual `GetRuntimeClass`-shaped call through the object's vtable, then a call to `R0216`, an
     `IsDerivedFrom`-shaped tail) against `L02472`, `ITEM-SACK-010`'s Sack
     `CRuntimeClass` (`L03104`..`L04906`).
- On a match it stamps `msg+9 = 0x7a` (`L04907`), then computes `msg+0xd`:
  1. a signed 32-bit integer read of `Sack+0x1c` (`L04908`);
  2. a call to `L03746` (`L03747`), the `fldlg2`/`fxch`/`fyl2x` log10
     idiom, confirmed by reading that callee's whole CFG: both error branches
     and both exit tails, not only the happy path;
  3. a call to `R0279` (`L04909`), the MSVC `_ftol` truncate-to-integer
     helper, confirmed by its save-control-word / set-truncation / load-control-word / integer-store / restore
     shape;
  4. a byte store of the result to `msg+0xd` (`L04910`).
- No weight field and no item-count field is read anywhere in this routine. The
  only Sack-owned input is `+0x1c`, `ITEM-SACK-010`'s recomputed total value.
  This refutes a weight-keyed or count-keyed selector.
- It also refutes a literal `CMP`/`JL` threshold cascade for the six frames:
  `ITEM-136`'s case handler clamps `_ftol(log10(Sack+0x1c))`, a smooth
  `log10` truncated, not a table of six literal breakpoints. The result is a
  six-band ladder at powers of ten, not a smooth curve
  ([`formats/item/sacks.md`](../formats/item/sacks.md)).
- A per-byte-offset decode of the whole `.text` section (1 660 928 offsets) for
  the direct-immediate form that stores the byte `0x7a` to memory, with any
  ModRM/SIB/displacement encoding rather than only the narrower `C6 /0`
  pattern, finds one hit, `L04907`. The same pass found 6 019
  register-byte-to-memory store sites. A further scan of each for a
  same-register-family `mov reg,0x7a` within the preceding 64 bytes flagged
  none.
- `log10`'s zero/subnormal-zero branch does not compute an ordinary logarithm:
  at `Sack+0x1c = 0` it discards the operand and returns the extended-precision
  negative-infinity bit pattern with an internal error code 2
  (`formats/item/sacks.md`'s domain note).

**Confidence.** High for the reached instructions: the full entry-to-gate chain
(recipient split, object-null exit, vtable `+0x2c` zero-return gate, class
test), the opcode stamp, the complete `log10` function (its whole CFG, both
error branches and both exit tails) and `ftol` are all read at instruction
level. Medium for "the only producer": the per-byte-offset scan supersedes the
narrower `C6 /0` pattern and still finds one site, and the register-mediated
lookback flags none of 6 019 candidates. Neither scan can catch a register
value arriving by arithmetic, by a table, or by a load further back than 64
bytes, so a register-mediated producer is narrowed, not excluded.

**Unknown.** Whether a zero-value Sack occurs in play (`log10`'s zero branch,
read in full) was not traced.

### ITEM-138

- No sign flip, table reversal or subtraction from a fixed frame count sits
  anywhere between the `fyl2x` result and the clamped store `ITEM-137` reads.
  The stored frame index only rises or holds as `Sack+0x1c` rises, in six
  bands at the powers of ten
  ([`formats/item/sacks.md`](../formats/item/sacks.md)).
- This claim establishes the index direction only. Whether a higher index draws
  a visibly bigger sack sprite depends on the backpack sheet's own frame
  ordering, which EXP-0379 did not read: the sheet's frame-to-appearance layout
  is asset-domain and out of the scope declared for EXP-0379.
- One concrete trigger path from a value change to this notifier call is read
  end to end. `R0944` (`ITEM-DEATH-012`'s wrapper, used by death and
  both drop arms) calls the shared create/merge `R0472`, whose own call
  census includes `ITEM-SACK-010`'s cell lookup (`R0446`) and value
  recompute (`R0937`). On success the wrapper repeats the cell lookup
  against the sack registry `[L04624]` and calls `R0562` directly
  (`L04911`).
- `TRIG-DROPALL-024` (active) independently publishes the same
  wrapper-through-create/merge-through-notify chain for its own drop-all
  purpose, which corroborates that this is a real, reached path rather than
  dead code.
- A full `.text` scan for `E8 rel32` sites targeting `R0562` finds 13 direct
  callers. `SAV-POSTLOAD-221` (promoted) separately reads one of the other
  twelve, `L04912` inside `R1016`, for a save-load Position-sync
  purpose unrelated to the frame field. So 2 of the 13 direct callers are
  addressed by some published claim (this one and `SAV-POSTLOAD-221`), and 11
  remain wholly untraced by any claim this search found.

**Confidence.** High for the monotonic direction on the traced path and for the
one complete trigger-path read. Medium overall. The finding inherits
`ITEM-137`'s Medium: it holds only for the producer `ITEM-137` found, and is
not established for a register-mediated producer of opcode `0x7a`, which that
scan narrowed but did not exclude. It is also conditioned on whether the
owner-reported visual size change follows the same direction as the decoded
index, which EXP-0379 did not measure.

**Unknown.** Whether the 11 untraced callers reach the notifier by the same
value-change path or a different one, and what `log10`'s error-handler
branches (read in full, see `ITEM-137`) produce as a stored byte when
`Sack+0x1c` is non-positive.

**Amended.** By `ITEM-320`: for `Sack+0x1c` of 0 or below the stored byte is 0 (frame 0) under a control word with the invalid mask set; `ITEM-321` reads the sheet: by literal-pixel count the sack grows with the index (Medium for the drawn size).

## Price display and pickup notices

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-PRICETAG-144 | Across every reader found, no item-information text composes a price and only the shop grids draw an item's own price, as a bare grouped number with no label, the same on both roots. | High / Medium | ● active | [EXP-0408](../experiments/EXP-0408-price-message-line/) |
| ITEM-PICKTEXT-145 | A pickup posts string 85, a space and the bare item name, plus ` (86 N 87)` when the stack holds more than one, white for 3 s and wrapped at the line's width; a map-session purse gain with message flag 0 posts `88 N 89` the same way. | High / Medium | ● active (amended) | [EXP-0408](../experiments/EXP-0408-price-message-line/) |

### ITEM-PRICETAG-144

- The item element keeps its attributes as a tagged stream at `+0x0c`,
  counted by the byte at `+0x09`: a tag byte, then a dword for tag 1 and one
  byte for any other tag (`R0997`, `L04913`..`L04914`). Tag 1 is
  the price. The server writes it with `R1017` (tag at `L04915`,
  dword at `L04916`), called 5 times from 4 owners, each pushing tag 1 and
  `Item+0x1c` (`SHOP-PRICE-011`): `L04917`, `L04918`, `L04919`,
  `L04920`, `L04921`. `R0995` alone sends 0 for the `-1` sentinel
  (`SHOP-MISSION-019`) and then no further attribute (`L04853`..`L04922`);
  the other three writers push `Item+0x1c` unchanged.
- The item formatter `R0964` (`TEXT-HOVERTEXT-052`) dispatches each tag
  through the tables at `L04646` and `L04647`. Tag 1 alone reaches
  `L04923` advancing the argument pointer by 4, then a jump to `L04924`: the dword is skipped and nothing
  is appended. The formatter has 4 direct calls from 4 owners, 0 in orphan
  code: the inventory bar `R0990` (`L04925`), the character screen
  `R0734` (`L04926`), the tavern `R1018` (`L04927`) and the
  shop cell getter `R1019` (`L04928`), which the shelf, table and
  pack getters `R1020`, `R1021` and `R1022` call
  (`TEXT-HOVERROOM-051`). The seven getters read installed labels 8..14,
  52..60, 74, 121 and 122; label 74 (`Money`) belongs to the money element.
- `R0997(tag)` has 12 calls from 8 owners, 0 in orphan code. Tag 1 is
  pushed by the grid painter `R0994` (`L04929`, `L04930`,
  `L04931`, `L04932`), at `L04933` and `L04934`, which only branch on
  zero and sign, and by the wrapper `R1023`. The wrapper's 7 calls are
  the stock comparator `R1024` (4), a zero test at `L04935` and the
  tray totals `L04936`/`L04937` (`SHOP-TRAY-027`). The other calls push
  tags `0x29`, `0x2a` and `0x32`. `R1025` returns only tags 2..`0x25`
  (`L04938`..`L04939`), `R0917` appends a two-byte attribute, and
  the copy `R0986` moves the stream without reading a tag.
- A census of `[R+0x9]` accesses within four instructions of `[R+0xc]`, over
  475 873 listing instructions, finds 6 pairs in 6 owners, 0 in orphan code:
  `R0997`, `R1025`, the formatter, the appender and the
  element's two constructors `R1026`/`R0894`.
- The grid number: `R0994` takes the price, or `(price+1)/2` on the
  party-backpack side (`SHOP-SCREEN-037`), formats it with `"%d"`
  (`L02664`, `L04940`), groups it with `R0807` (`TOWN-469`) and
  draws it with `R0571(x, y, text, 1, L03616, 1)` in font2
  `[L02677]` (`L04941`..`L04942`). Flag 1 right-aligns the text at
  `x = view.left + cell.right − 6`, with `y = view.top + cell.top + 1`, the
  colour ramp `L03616` and a 1-pixel shadow (`MISSION-MSGLINE-056`). The
  text is the number alone. The grid draws it for every element except the
  money element (`+0x6 == 0xffff`) and a quantity of 0 (`L04943`..`L04944`).
- Grid texts from that rule (`evidence/number-format.tsv`), shelf or table
  side then party-backpack side: 999 `999`/`500`; 1 250 `1,250`/`625`;
  99 999 `99,999`/`50,000`; 9 999 999 `9,999,999`/`5,000,000`; 0 `0`/`0`;
  −1 250 `-1,250`/`-624`.
- The shop's button panel `R1027` draws the purse and the deal totals
  of `R1028`, which multiplies the same value, or `(price+1)/2` for an
  element of container code 2, by the quantity `+0x10` (`L04936`..`L04945`,
  `SHOP-TRAY-026`, `SHOP-TRAY-027`). Each number stands beside a caption, and
  the buy and sell totals are joined to `Buy` and `Sell`, main strings 70 and
  71 (`SHOP-SCREEN-035`, `SHOP-050`). They are sums for the deal, not item
  information.
- Wording search (`evidence/price-wording.tsv`, `evidence/exe-strings.tsv`):
  13 words (`price`, `cost`, `value`, `worth`, `gold`, `coin`, `money`, `цен`,
  `стоим`, `золот`, `монет`, `денег`, `деньг`) over 16 installed tables per
  root (EN 1 568 lines, RU 1 527) and 5 092 printable executable strings.
  Table hits: main 74, 80, 81, 89 and 117, stats 0, dialogs 46, 48 and 131,
  four item names, and RU main 169 and 188 (`процент`). Of these, the
  formatter, the seven getters and the grid painter read only label 74.
  Label 80, `for %d gold coins?`, is the identify modal's raw line
  (`TEXT-UI-040`). The 23 executable-string hits are resource paths, key
  names, `Gold` and two runtime-library messages; none of their addresses is
  pushed in the listings of those routines.
- Derived: for a stored 0 or negative price, `FYL2X` and `__ftol` give the x87
  integer indefinite, whose low dword 0 selects the first plaque
  (`L04946`..`L04947`, `R0279`).

**Confidence.** High that the formatter appends nothing for the price, for its
four callers, and for the grid's format, grouping, font, colour argument and
position: each is a named instruction or a census with 0 orphan hits. Medium
that no other reader exists, since the population is direct calls, the tag
tables and one paired-access pattern, and Medium for the derived plaque.

**Unknown.** A computed call to the accessors, a reader in bytes never
disassembled, and a paired access farther apart than four instructions.

### ITEM-PICKTEXT-145

- The pickup post (`SAV-1114`) is `L04823`..`L04948` in `R0509`.
  Only when bit `0x40` of display `+8` is set (`L04949`, `L04950 JZ`) it
  clears the bit (`L04951`), looks the item code `+0x6` up in the name map
  `L04790` (`L04952`, `ITEM-DISPNAME-036`) without testing the result,
  and compares the quantity `+0x10` with 1, signed (`L04953`,
  `L04954 JLE`).
- Above 1 it formats `"%s %s (%s %d %s)"` (`L04955`) with string 85, the
  name, string 86, the quantity and string 87 (`L04956`..`L04957`);
  otherwise `"%s %s"` (`L04958`) with string 85 and the name
  (`L04959`..`L04960`). It posts the result to the map message line with
  the white ramp `L03614` and 3000 ms (`L04961`..`L04948`,
  `MISSION-MSGLINE-056`).
- The post wraps the text at the line's width (`MISSION-MSGLINE-057`): a text
  at least as wide as the list rectangle, 480 px at 640×480, shows as two or
  more lines, each with the same ramp and lifetime.
- So single spaces join the pieces, the name carries no quotes, the quantity is
  plain signed `%d` without grouping, and the count form is the one-item text
  extended by ` (` … `)`. Each flagged record posts once.
- The gold line is the client arm of message `0x67` (`L04962`..`L04963`).
  When `campaign+0x3dc == 1` (a map session, `SESS-SCREEN-003`), the stored
  purse `[[view+0x9b4]+0xc]` is less than the new total `msg+0xa` (signed)
  and the flag `msg+0xe` is 0, it formats `"%s %d %s"` (`L04964`) with
  string 88, the difference and string 89 and posts it white for 3000 ms
  (`L04965`). It stores the new total whether or not it posts (`L04963`).
- `R0449(amount, flag)` adds the amount to `Player+0x38` and sends the
  total and the flag as message `0x67` through `R0623`. It has 14 calls
  from 13 owners, 0 in orphan code. The sack pickup `R0448` passes the
  sack's gold `[sack+0x3c]` with flag 0 (`L04966`) before it stamps the
  sack's items for announcement (`L04886`). Flag 1 is passed at `L04967`,
  `L04968`, `L04969` and `L04970`. Flag 0 comes with an unnegated amount
  at `L04966`, `L04971` (after a compare with `"Gold"`, `L04972`),
  `L04973`, `L04974` and `L04975`, a negated one at `L04976` and
  `L04977`, and 0 at `L04978` and `L04979`. The fourteenth, `L04980`,
  is in the wrapper `R1029`, which negates the amount, passes the flag
  through and has no caller.
- Installed strings (`evidence/slots.tsv`): EN 85 `Picked up`, 86 `now`, 87
  `pieces`, 88 `Picked up`, 89 `gold`; RU 85 `Вы подняли:`, 86 `теперь`, 87
  `шт`, 88 `Вы подняли`, 89 `монет`.
- Texts built from them for item code `0x0e07` (`evidence/composed.tsv`):

  | root | one item | quantity 3 | gold 50 |
  |---|---|---|---|
  | EN | `Picked up Small Potion of Healing` | `Picked up Small Potion of Healing (now 3 pieces)` | `Picked up 50 gold` |
  | RU | `Вы подняли: Целебное Снадобье` | `Вы подняли: Целебное Снадобье (теперь 3 шт)` | `Вы подняли 50 монет` |

**Confidence.** High for both format literals, their arguments, the
separators, the colour, the lifetime and the gold arm's three conditions: each
is a named instruction, and both roots' strings are measured bytes. Medium that
the quantity is the whole carried stack after the pickup: a merge ORs the flag
into the stack it joins (`ITEM-MERGE-129`), and the record carries that
stack's quantity.

**Unknown.** The order of the gold line against the item lines of one sack
pickup. The text when an item code is missing from the name map, since the
lookup result is not tested. Whether a message `0x67` for another player
reaches this arm, which reads no player id.

**Amended.** By `ITEM-296` and `ITEM-297`: the name slot is read as `%s` without a test and its value after a miss is Unknown (the lookup body is unread); in one sack pickup the gold message `0x67` is sent before the item flags and the pack record (Medium for the client order).

## Item attribute stream writer

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-152 | The item-description writer `R0998` emits marker tag `0x33` first, then one `(kind, operand)` byte pair per effect, plus a second pair after kind 41 and the `+0x41` operand for kinds 44..48. | High / Medium | ● active | [EXP-0438](../experiments/EXP-0438-resolver-regen-card/) |

### ITEM-152

- `R1030(tag, value, header)` appends the two bytes to the stream at
  `this+0x13+len`, `len` being the word at `this+0x11`, then adds 1 to byte
  `+0x05` and 2 to byte `+0x06` of `header` (`R1030`..`L04981`). It has 15
  call sites over 4 owners (`EnumRefs callto:R1030`, 0 orphan hits);
  `R0998` is one of the four.
- `R0998` sets bit `0x20` of `header+0x04` (`L04982`) and writes the
  pair `(0x33, 0)` (`L04983`..`L04984`). For each effect record in the list
  at `item+0x20` it writes `(rec+0x3c, rec+0x40)`, the effect kind and its
  operand byte (`L04985`..`L04986`). When the kind is `0x29` (41) it sets
  bit `0x10` in `header+0x04` and adds `(0x32, rec+0x42)`
  (`L04987`..`L04988`). When the kind is `0x2c`..`0x30` it adds
  `(kind, rec+0x41)` (`L04989`..`L04990`). Kind 42 takes only the first
  pair, so its operand byte is the spell id (`ITEM-EFFKEY-147`,
  `ITEM-EFFSYM-148`).
- The formatter's byte table (`TEXT-090`) maps tags 1, 13, 38, 41, 42,
  44..48, 50 and 51 to arms and every other tag to the `L04991` default
  arm. Tag 51 is `0x33`, the marker.

**Confidence.** High for the pair layout and the tags `R0998` emits.
Medium that these pairs are the whole description: only `R0998` was read
among the four owners of `R1030`.

**Unknown.** What the other three owners of `R1030` write, and what the
consumer of the `header+0x04` bits `0x10` and `0x20` does with them.

## Equal-kind effect lines

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-154 | The item information formatter appends one line per stored stream pair into its output buffer and compares no pair with another; an Armor's base defence pair and a Defence Effect pair give two lines with one label. | High / Medium | ● active | [EXP-0439](../experiments/EXP-0439-equal-modifiers/) |
| ITEM-155 | The Armor and Shield packers write base defence as tag 15 and base absorption as tag 16 before the Effect pairs; among the direct-CALL appends enumerated, only the shop generator's merges an equal kind, by overwriting the operand. | High / Medium | ● active | [EXP-0439](../experiments/EXP-0439-equal-modifiers/) |
| ITEM-156 | Each Effect node adds its own operand to the modifier word, so two Defence Effects of +1 add +2 there; no campaign cell or linked map recipe repeats a kind, and the Magic Items route `R1031` cannot produce one. | High / Medium | ● active | [EXP-0439](../experiments/EXP-0439-equal-modifiers/) |

### ITEM-154

- `R0964` reads the pair count, the byte at `element+0x09`, at
  `L04992` and skips the loop when it is zero. The loop body
  `L04993`..`L04994` reads a tag byte, indexes the byte table `L04646`
  with `tag - 1` (limit `0x32`) and jumps through the nine-entry table
  `L04647`. The loop tail `L04924`..`L04994` adds 1 to a counter held
  at `[ESP+0x14]`, compares it with the byte at `element+0x09` and jumps back
  while it is below. The state that crosses iterations is that counter, the
  stream cursor `EBP` and the output buffer `L04995`; no arm reads the
  buffer, a previous tag or a previous operand.
- Tags 1, 13, 38, 41, 42, 44..48, 50 and 51 take arms 0..7. Every other tag,
  among them 15 (defence) and 16 (absorbtion), takes entry 8, the default arm
  `L04991`..`L04996`. That arm loads one operand byte (zero-extended, so 0..255), takes line `tag` of the table at `L04315`
  through `R0668` (`stats.txt`, `TEXT-UI-037`), skips the line when that
  label is empty (`L04997`), and otherwise formats `#%s %+d` (`L04998`)
  and appends the result to the buffer. For tags 8 and 11 it then appends the
  literal at `L04999`, `%`.
- Labels (`tools/equalkind`, `main.res` `text/stats.txt`, 50 lines on both
  roots): line 15 is `Defense` EN and `Защита` RU, line 16 `Absorption` EN and
  `Броня` RU. Lines 13, 14, 43 and 49 carry one label, `Damage` EN and `Урон`
  RU.
- Two Effect pairs of kind 15 therefore append two lines `#Защита +N` to the
  buffer, and so do a base pair of tag 15 and an Effect pair of kind 15
  (`ITEM-155`). The formatter sums, deduplicates and reorders nothing. Lines 13,
  14, 43 and 49 share one label, so a Weapon's base tag 13 or 14 pair and an
  Effect of kind 43 or 49 also give two lines with one label and different
  kinds (`ITEM-155` census).
- The other arms: tag 1 skips four operand bytes (`L04923`); tags 13 and
  44..48 read two pairs (`L04648`); tag 38 formats `#%s %d` (`L05000`);
  tags 41 and 42 and the marker 51 are `TEXT-090` and `TEXT-092`; tag 50, arm
  6 at `L05001`, composes spell data and was not read for this claim.

**Confidence.** High for the composition: the loop, the dispatch tables (raw
bytes in `rom-tables.txt`), the default arm and the loop tail are read as
instructions, and no arm touches another pair's data. Medium for what the
player sees: only the hover painter's treatment of `#` is established
(`TEXT-HOVERPAINT-053`), and the receiver that builds the element from the
packed stream was not read; the element offsets `+0x08` and `+0x09` match the
packer's header `+0x04` and `+0x05` by the fixed shift of `ITEM-WEAR-055`.

**Unknown.** The receiver that builds the element from the packed stream: a
merge there is not excluded. What the four formatter call sites (`L04927`,
`L04925`, `L04926`, `L04928`) and the painters other than the hover
painter do with the buffer `L04995`. Where the `#Магия:` header of
`TEXT-092` falls between the base lines and the Effect lines on screen.
Listings: `R0964` in `rom-fns-card.txt` of `EXP-0438` and
`d-formatter.txt` of `EXP-0408`.

### ITEM-155

- The four item classes each have a stream packer in virtual slot `+0x54`
  (`.rdata` `L05002`, `L05003`, `L05004`, `L05005`; `EnumRefs
  callto:` on each returns that one slot): `R0995` (the class that tests
  `item+0x44` against 3 and 5; price pair and descriptor flags), `R0984` (Armor), `R1032` (Shield) and
  `R1033` (Weapon). Each calls `R0998` last, which writes the
  Effect pairs (`ITEM-152`). `R0883` is the common entry that writes a
  seven-byte record head and calls the slot; it has 10 call sites over 4
  owners.
- `R0984` writes the price pair through `R1017`, then tag 15 with
  the low byte of the word at `armor+0x52` with no test (`L05006`..`L05007`),
  then tag 16 with the byte of the word at `armor+0x54` only when that word is
  above zero (`L05008`..`L05009`). `R1032` does the same with
  `shield+0x50` and `shield+0x52` (`L05010`..`L05011`). The two words are
  defence and absorption (`ITEM-ARMFILL-032`). `R1033` writes tags 13
  and 14 from `+0x60` and `+0x61`, tag 12 from the word `+0x52`, tag 15 from
  the word `+0x6a`, tag 38 from the byte `+0x50`, and an elemental pair from
  `+0x65`..`+0x67`, each under its own test.
- An Effect pair carries the Effect kind as its tag (`ITEM-152`). An Armor or
  Shield with a Defence Effect (kind 15) holds two tag-15 pairs, the base pair
  first; with an absorbtion Effect (kind 16) and a base absorption above zero
  it holds two tag-16 pairs.
- The shop generator `R1031` appends each drawn Effect through
  `R1034` (4 call sites, 1 owner). That routine reads the `UsableBy`
  parameter `p[3]` of the `Magic` row of the new kind (`L05012`, `R0476`
  index 3). When the new mask is not 3 it walks the item's list and discards the
  new Effect at the first existing Effect whose mask shares no bit with it
  (`L05013`..`L05014`). It then walks the list again; at the first node of
  an equal kind (`L05015`..`L05016`) it copies the new operand dword over
  the node (`L05017`..`L05018`), destroys the new Effect and returns
  (`L05019`..`L05020`). Only when no node has the kind does it append
  (`L05021`, `L05022`). The merge overwrites; it does not add.
- The selector that picks the kind, `R1035` (7 `cdecl` arguments), takes
  no item and no list, so a kind already present is not excluded before the
  merge. The weighted draw is `SHOP-EFFWEIGHT-062`.
- Appends that test nothing, from `EnumRefs callto:L05022` (11 hits, 8 owners,
  0 orphan): the map loader `R0461` at `L05023` (the damage-kind Effect
  of kind `A + 43`), `L05024` (the spell Effect) and `L05025` (each element
  in file order), the cell splitter `R0999` (`ITEM-EFFGRAM-070`), the
  item copy `R1003` (`ITEM-EFFSPLIT-074`), the book makers `R1036`
  (two sites) and `R1037`, which append one kind-42 Effect to an item with
  an empty list, and `R1038`, which has no direct caller (`SHOP-EFFALT-071`) and no
  dword occurrence (Open questions below). `R0612` appends to
  an actor's timed-effect list (`MAGIC-ATTACH-016`), not an item.
- Base-plus-Effect populations (`tools/equalkind`, EN = RU): the repeated
  labels come from these, not from repeated Effect kinds. Armor or Shield with
  an Effect of kind 15 or 16: 8 Armor and 1 Shield linked map elements per
  root, and 73 authored cells per root (class not split). Weapon: a linked
  Weapon element whose Effect kinds include one of 12, 13, 14, 15 or 44..48,
  the kinds the Weapon packer also writes as base tags, 8 of 19 per root, of
  which 2 carry kind 15 or 16. Labels 13, 14, 43 and 49 are one label
  (`ITEM-154`), so kind 43 and 49 Effects are a further source of equal
  labels that the 8 does not count.
- Census (`tools/equalkind`, Data.bin of both roots, EN = RU): the Magic Items
  shelf pool holds 193 Armors and 36 Shields triples; every one writes a tag-15
  pair with a nonzero byte, 20 Armors triples with the value 1, and 45 Armors
  and 20 Shields triples also write a tag-16 pair. Kinds 15 and 16 carry a
  positive selector weight for the class and slot of all 229. The 20 triples
  with base defence 1 are Ring, Amulet, Cap, Soft Helm, Soft Bracers, Soft
  Gauntlets and Soft Boots rows (the Soft Boots row, Leather tier 0, is
  `Кожаные Башмаки` in RU). The Plate Boots rows, `Полные Поножи` in RU,
  have base defence 5 to 36.
- Linked map elements, 74 per root (`ALM-EFFPOP-073`): 43 Armor, 2 Shield, 19
  Weapon and 10 MagicItems; 8 Armor and 1 Shield elements carry an Effect of
  kind 15 or 16.

**Confidence.** High for the packer bodies, the merge routine and the selector
signature, read as whole instructions on a `rom.exe` that is identical on both
roots. Medium for the claim that these are all the producers: the bound is
the direct-`CALL` population of `L05022` and of `R1034`, and
`R0998` was the only effect-pair writer read. Medium for the pool
counts: base defence is a `float64` evaluation of the `ITEM-ARMFILL-032` formula
and one product lies within `2e-6` of a rounding boundary.

**Unknown.** Other list insertion routines (head insert, insert-after), tail
`JMP` or indirect calls to the append, list copy beyond `R1003`, and
the save reader (`ITEM-SAVE-014`) were not enumerated for a kind test. The
probability that a generated Armor ends with a Defence Effect:
the per-draw weight is exact (kind 15 weighs 100 of 475 for fighter slot 12) but
the payload feasibility and the two opportunity gates were not combined. What
the weapon's tag 15 word `+0x6a` is. Whether another generator reaches an
item's list through a pointer or an indirect call.

### ITEM-156

- The Defence arm of the Effect dispatcher (listing `effect-arm-listing.txt`
  of `EXP-0433`), `L05026`..`L05027`, tests
  `vt+0x30` (humanoid); on a humanoid it adds the signed operand to the word at
  `actor+0xfe` (`L05028`..`L05029`), otherwise to live `actor+0xbe` with a
  floor at zero, and sets bit `0x400` of `actor+0x150`. Equip walks the item's
  list node by node (`ITEM-EFFDISP-075`), so each node adds once: two Defence
  nodes of +1 add 2 to the modifier word. This stops at the word: the
  `vt+0x50` recompute that folds it into displayed defence was not read. The base block of an Armor or Shield
  is added to `actor+0xfe` and `actor+0xbe` separately (`ITEM-ARMFOLD-033`).
- Authored equipment cells (`ITEM-EFFPOP-071` rows, `effect-rows.tsv` of
  `EXP-0433`, 532 rows = 266 per root): 260 cells per root hold accepted
  Effects, 0 repeat a kind, and the longest list has 3. 73 cells per root
  carry a kind 15 or 16 Effect, in Humans slots 1..9.
- Type-9 records (`type9-records.tsv` of `EXP-0227`): the 74 linked records
  per root, the only records whose Effects reach items (`ALM-EFFREC-071`),
  repeat no constructed kind. Of the 199 campaign records per root, 47 repeat a
  kind in the constructed list, all among the 125 records that are not linked.
  The loose-map rows of the input (593 EN, 135 RU) have no link.
- The Magic Items route `R1031` cannot leave two nodes of one kind
  (`ITEM-155`). Other stock builders and death drops were not enumerated.

**Confidence.** High for the apply arithmetic of the Defence arm and the
list walk (`ITEM-EFFSYM-148`, `ITEM-EFFDISP-075`; no arm was executed). Medium
for the censuses: they are derived tables committed by earlier experiments,
EN and RU rows are equal (parity, not independent variation), and the premise
that only linked records reach items rests on `ALM-EFFREC-071` and
`ALM-EFFPOP-073`, both Medium.

**Unknown.** Links of the loose-map type-9 records, which the input does not
evaluate: EN 593 records, 373 repeating a constructed kind; RU 135, 96. The
`vt+0x50` recompute from the modifier word into displayed defence. Whether a
save written by another producer carries a list with a
repeated kind: the serialized list is stored and reloaded in order
(`ITEM-SAVE-014`) and no save was read for this claim.

## Weapon attack-tail producers

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-157 | The name and direct-code Weapon constructors unconditionally initialize W52[19:22] to three zero bytes through the embedded attack initializer. | High | ✔ promoted | [EXP-0495](../experiments/EXP-0495-weapon-attack-tail/) |
| ITEM-158 | The named Weapon fill, Equip and removal bodies have no direct local store to W52[19:22]; melee Equip reads the three current bytes independently. | High / Unknown | ✔ promoted | [EXP-0495](../experiments/EXP-0495-weapon-attack-tail/) |
| ITEM-159 | Weapon copy carries the source W52[19:22] over its initialized zeros; the named SAVE and LOAD attack-block transfers use all 24 current bytes. | High / Unknown | ✔ promoted | [EXP-0495](../experiments/EXP-0495-weapon-attack-tail/) |

### ITEM-157

W52 is the 24-byte block at Weapon `+0x52`. Its indices 19, 20 and 21 are
Weapon `+0x65`, `+0x66` and `+0x67`. The name constructor `R0665`
passes Weapon `+0x52` to `R1044` at `L13273`. The direct-code
constructor `R0969` does the same at `L13274`.

The shared wrapper calls `R1577`. Three unconditional byte stores
at `L13275`, `L13276` and `L13277` assign zero to inner `+0x13`,
`+0x14` and `+0x15`. They run before shape/material/row selection and before
fill. The default Weapon constructor `R0889` also calls this wrapper.

The name allocation control is the cell-0 arm of `R0656`: successful
allocation of `0x84` bytes reaches `R0665`. The class-1 arm of
`R0520` allocates `0x84` bytes and passes shape, material and row to
`R0969`. Allocation failure has no new Weapon. No allocator-wide
initial-memory value is asserted.

**Confidence.** High for these constructor stores. Raw-image instructions
establish the pointer rebase and unconditional literals. Isolated execution
of the original initializer on 256 uniform byte patterns and two ordered
patterns yields three zero bytes in all 258 controls with exterior guards
intact. This discriminates prior allocation contents from explicit init.

**Unknown.** A first-SAVE lifetime after the constructor, exceptional paths
and other producer families. The controls execute no original process.

### ITEM-158

The complete named local bodies are `R0887` (admission/fill wrapper),
`R0856` (scalar fill), `R0962` (price), `R0992` (text
Effect attachment), `R0850` (Equip), `R0853` (removal) and
`R0854` (removal Effect walker). For valid, nonaliased receiver and
actor pointers, their own local stores do not overwrite Weapon `+0x65..+0x67`.
The fill writes one byte at each of `+0x60` and `+0x61` and two-byte words
at `+0x52` and `+0x6a`. These writes do not overlap the questioned interval.

On the signed parameter-5 branch below 10, Equip reads current Weapon bytes
`+0x65`, `+0x66` and `+0x67` at `L13278`, `L13279` and `L13280`.
It assigns them independently to actor `+0xf9`, `+0xfa` and `+0xfb`.
The removal branch clears those actor bytes and does not clear the Weapon
source bytes. ITEM-WEAPCOL-021 supplies the other parameter-5 branches.

**Confidence.** High for the direct local no-store result and three reads.
The raw-image instrument decodes the complete named bodies; its reduced
sweep retains non-stack outer/inner offsets, overlapping widths, address
rebases and indexed matches. Full listings separately expose calls and
bulk-copy boundaries. Table-factor qword reads at `L13281/L13282` use
factor-row pointers, not Weapon pointers. Unknown for transitive preservation:
actor derive, old-item removal, Effect dispatch and value callbacks are calls,
not locally proven pure operations.

**Unknown.** Complete callback mutation, other methods, subclass overrides,
arbitrary aliases and every action between construction and first SAVE.
No whole-image writer census or native runtime result is asserted.

### ITEM-159

Weapon copy `L08717` first runs the same attack initializer. At
`L13283..L13284` it copies `0x2e` bytes from source Weapon `+0x52`
to destination Weapon `+0x52`, overwriting the initialized tail with the
source's current three bytes. The split method `R2132` and copy
virtual `R2133` allocate `0x84` bytes and invoke this copy constructor
(ITEM-EFFSPLIT-074). Five isolated original-copy-interval controls preserve
distinct synthetic source triples, including nonzero values.

Weapon vtable `L04583` slot `+0x08` targets `R1639`. It passes
Weapon `+0x52` to `R1594`; that helper dispatches SAVE with length
`0x18` and the existing block pointer to `R0271`, or LOAD with the
same length and pointer to `R0272`. The SAVE transfer carries the
current tail; the LOAD transfer can overwrite constructor defaults. The
serializer has no local normalization of these three bytes (SAV-MEMBER-036).

**Confidence.** High for the named copy interval and raw archive-call
operands. The controls execute embedded init, defense memset and native
memcpy, ending before the owned-Spell arm. Unknown for first-SAVE values
after intervening callbacks and for a native archive run.

**Unknown.** The live origin of any nonzero copied or loaded tail, complete
first-SAVE reachability and transitive mutation. Zero initialization is not
a constraint that all serialized Weapons must carry three zeros.

## Quest items at a mission end

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-169 | Script opcode 13 reaches only the holder's pack `+0x7c`; a class-14 item has no worn-slot place to escape it, because its own Equip consumes it, so the pack and the cast slot `+0x68` are a holder's only class-14 containers. | High / Medium | ● active | [EXP-0511](../experiments/EXP-0511-m100-servant-amulet/) |
| ITEM-170 | In a depth-6 direct-call closure of the culls' arm nothing searches an item by code; only a kept actor's cast-slot item is tested by class. No known caller of a pack remover lies on the arm's rest or town entry (Medium). | Medium | ● active (amended) | [EXP-0511](../experiments/EXP-0511-m100-servant-amulet/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### ITEM-169

- Opcode 13 calls `R1522` on `unit+0x7c` with the item code and deletes the object it returns (`TRIG-TAKEITEM-038`). No other container is passed.
- Class 14 is the base `Item` class (`ITEM-CODE-029`). The worn fields are `actor+0x74`, `actor+0x78` and `actor+0x198 + 4i` (`ITEM-EQUIP-006`). `Item`'s own Equip `R0935` attaches the item's effects to the actor and deletes the item, so a class-14 item never occupies a worn field (`ITEM-EQUIP-006`).
- The kept-actor reset handles a class-14 item in the cast slot `+0x68` (`PARTY-M100-034`).

**Confidence.** **High** that opcode 13 reaches only the pack (cited arm, read whole by `TRIG-TAKEITEM-038`). **Medium** that the pack and the cast slot are the only class-14 containers on an actor: no image-wide sweep of stores into item-pointer fields was run.

### ITEM-170

- The closure roots are the seven direct callees of the window `L07928`..`L13769` of the mission-end arm of `R0701`: `R0809`, `R1302`, `R0826`, `R1660`, `R1658`, `R0802` and `R1301`. The window ends inside the arm. `R0802` and `R1301` run only when `[ebp+0x664]` is non-zero and `[ebp+0x660]` is a multiple of 10 (`L12196`..`L13770`); that path posts message `0x428` (`L13771`), which `TOWN-483` places before town entry, and its handler was not followed. On every other path the arm continues at `L08133` and calls `R1420`, `R1298`, `R1669`, `R1317`, `R1414`, `R0785`, `R1411` and `R1947` (navigation listing `L13772`..`L13773`). None of these is a closure root.
- The direct-call closure from the seven roots, to depth 6, walks 663 routine bodies, reaches 749 targets, leaves 84 targets unwalked at the depth cut, passes 511 indirect call sites without following them and fails to decode 0 bodies (`closure.tsv`). It does not reach the by-code container search `R1522`, the walk `R2057`, the quantity removal `R0095` or the unlink `R2068`. It reaches the pack append `R0929` only through `R0014` (`PARTY-M100-034`), and the actor destroy `R1388` through the server cull.
- Among the bodies read whole on that path (`R1380`, `R0014`), the only item test by class is `L13774`, class 14 in the cast slot.
- A holder destroyed by the client cull (`PARTY-CULL-004`) or the server cull (`PARTY-ENDCULL-026`) is destroyed through `vt+0x04(1)`; a carried item does not move to another actor on that path. A kept player character keeps its pack.

**Confidence.** **Medium** for the negative inside the closure as run. It follows direct calls only; virtual destructors, the 511 indirect sites and the 84 targets at the depth cut are outside it, and a by-code search inlined in a routine would not appear as a call. **Unknown** (narrowed, see Amended: removal through the three routines is excluded; conversion and a direct list edit are not) whether the `L08133` continuation, the `0x428` handler or town entry remove, convert or keep a carried class-14 item.

**Unknown.** What the actor destructors do with a pack's contents. Whether an item on the ground survives into town.

**Amended.** EXP-0809. The rest of the way is closed from the other side: the routines that take an item out of a pack (`R0095`, `R1522`, `R2068`) are called only by the script opcode, player commands, the shop, a dismissal and pack merges, so neither the arm's continuation nor town entry can take a carried class-14 item through them.

## Open questions

- Whether the interface ever emits the session-space source-3 form of the
  pick-up, the one of its two entry points that requires the sack already
  underfoot (`ITEM-PICK-016`). It is not established because who enqueues a
  command is not (`SESS-CMD-015`).
- Any producer of `item+0x44` outside the bounded item constructor family
  (`ITEM-STACK-003`), and the semantic meaning of serialized `item+0x47`.
  `ITEM-EFFSPLIT-074` establishes that copy omits `+0x47`, leaving its concrete
  clone/split value indeterminate; a running observation could measure one
  value but would not name the field.
- Whether any route other than `Armor::Equip` ever writes `actor+0x19c` or
  `actor+0x1a0`, armour parts 1 and 2 (`ITEM-ARMSLOT-031`).
- The names of the `Armors`/`Shields` columns other than column 4, `Slot`
  (`ITEM-HUMEQ-030`).
- A runtime session. Everything in this ledger is static. Three
  stopwatch-free observations would be independent witnesses: drop a stack two
  cells away and see where it lands, drop three cells away and see it land
  underfoot (`ITEM-DROP-008`), and overload a hero to watch the speed floor at
  6 (`ITEM-LOAD-005`).
- What `member+0x1c` holds on the client unit, and who writes it.
  `R0240` reads it as a 32-bit mask indexed by the value of a
  `teachSpell` effect (`L05030`, `L04863`), so a spellbook is refused
  unless the corresponding bit is set (`ITEM-WEAR-058`). No writer was located:
  the client unit range `L04318..L04319` contains no store to that
  displacement. The discriminator is the network opcode that carries it;
  `HERO-APPEAR-048`'s pair carry equipment, not this.
- Which actions the three codes that bar a weapon or shield swap stand for.
  `R0240` refuses slot indices 0 and 1 when `member+0x74` is 3, 7 or 8
  (`L05031`..`L05032`, `ITEM-WEAR-057`). `member+0x74` is written from the
  pending-action byte `member+0x84` (`L02480`) and zeroed at `L02484`; the
  code set itself is unenumerated. Armour slots are not gated this way.
- What `R0963`, `R1039` and `R1031` do with `sutableFor`
  (`ITEM-SUIT-035`). Nine instructions read parameter 15; three are the
  descriptor arms and one is the corpse-drop gate. These three test `AND 1`
  alone. `R1039` is passed as a function pointer at `L05033`, so it is
  a comparator; the other two are unread. A fifth reader, `R1038`, is
  unreachable: 0 dword occurrences in the whole file and 0 direct relative
  calls in `.text`, against a control that scores 1.
- What `[screen+0xe8]->vt+0xa4` does. It is the only call the refusal path
  makes before returning 0 (`ITEM-WEAR-057`). Identifying it would settle
  whether a refused drag is cancelled or continues.

## Ranged Weapon removal

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-161 | Weapon removal branches on signed attackType, not range; ordinary physical ranged kind 5 subtracts physical/defence members and clears elemental modifiers. | High / Unknown | ✔ promoted | [EXP-0496](../experiments/EXP-0496-ranged-unequip-modifier/) |
| ITEM-162 | Unit/Human removal wrappers guard the supplied null Item, while native Weapon removal has no local slot-identity or opposite-hand guard. | High / Unknown | ✔ promoted (amended) | [EXP-0496](../experiments/EXP-0496-ranged-unequip-modifier/) |

### ITEM-161

Weapon removal R0853 selects its damage arm from signed current definition
parameter 5, read after the Effect walker returns. It does not use physical
range for that selection. The promoted ITEM-WEAPCOL-021 slot map and primary
EXP-0106/EXP-0131 rows identify Short Bow, Long Bow and Crossbow as kind 5
with range parameters 4/5/6. They therefore enter the signed-kind <10 arm:

- actor +f4 u8 subtracts current Weapon +60 u8;
- actor +f5 u8 subtracts current Weapon +61 u8;
- actor +fe u16 subtracts current Weapon +6a u16;
- actor +f9/+fa/+fb are each assigned literal zero as bytes.

Kinds 11/12 instead subtract Weapon +60/+61 from actor +f9/+fa and assign
+fb zero. Values at least 10 other than 11/12 bypass these damage-member
writes. Every arm subtracts current Weapon +52 from actor +e6 as a word
and assigns active selector +b6 zero before actor virtual +50. Arithmetic
wraps. No arm directly clears or copies the whole Modifier.

SAV-EQUIPORDER-552 retains the later normal-return order: derive; current-byte
range delta; timing literals 8/4; negative signed weight refresh; flags;
optional owned-Spell deletion/clear; actor weapon slot clear.
SAV-HUMEQUIP-447's kind 11/12 to-hit rule is separate from physical-reach
classification; its exact operands stand.

The selected complete body and 41 isolated original-instruction controls
cover Unit/Human, branch boundaries, nonzero prior values, wrap, selected
base Effects and explicit callback cuts. With no Effects, prior physical
f4/f5/fe=250/247/65532 and Weapon +60/61/6a=10/7/13 give 240/240/65519 for
kind 5; elemental f9/fa/fb become 0/0/0. Kind 11 with the same Weapon range
instead preserves the physical members and changes initial elemental 3/2/4
to 249/251/0. Both take prior to-hit 5 minus Weapon +52=11 to 65530 before the
explicit actor-derive boundary. These are synthetic values, not defaults.

**Confidence.** High for complete selected local branches, exact widths,
source operands, arithmetic, branch-input distinction and normal-return order.
PE-mapped Capstone listings retain every local non-stack/non-FS write width,
all reads, rebases and calls. Isolated Unicorn controls distinguish physical
range from attackType and modular subtraction from clear/saturation/copy.
The input rows reuse primary promoted evidence; no new whole-table census
is claimed. Calls, arbitrary aliases outside these ranges and full runtime
chronology are not covered by the local block-clear exclusion.

**Unknown.** Transitive callback writes, faults, subclass overrides, ordinary
kind 12 reach and the full resulting vector at the following archive.

### ITEM-162

Original vtables select Unit wrapper `R0932`, Human/Humanoid wrapper
`R0934`, and Weapon removal `R0853`. Both wrappers return zero for a
null supplied Item. A nonnull Item is forwarded through its virtual `+3c`
and then returned. Unit adds actor virtual `+54`, whose selected target reads
`+1c`; Human/Humanoid adds no trailing call.

Neither wrapper nor the complete local Weapon removal body compares the
supplied Item against actor `+74`, tests that slot for empty, or reads
opposite-hand slot `+78`. The Weapon body's last local write is the dword
literal zero at actor `+74`. Nonnull arguments with same/different/empty
slots and shield present/absent have the same selected local removal path.
These are synthetic guard discriminators, not evidence of ordinary mismatch
reach. Command22's ordinary weapon-source arm obtains its argument from
current actor `+74`, so an empty ordinary source supplies null.

SAV-EQUIPORDER-552 supplies the real attach alternatives: old-Weapon eviction
calls Item `+3c` directly; Shield's two-handed-Weapon eviction calls actor
`+40` and reinserts its return. Weapon attach's mirror branch removes a
Shield. These guards belong to attach, not to the removed Weapon body.

**Confidence.** High for raw vtable bindings and complete local guard/store
population. Capstone decodes the full three named bodies, including all
branches, memory operands and calls; original-instruction controls
independently distinguish a null argument from an empty slot. This is not
an image-wide admission, alias or UI census.

**Unknown.** Ordinary reach of nonnull mismatched-slot arguments, callback
changes to slots, non-Weapon overrides and exceptional completion.

**Amended.** By `MOVE-309`: Shield removal `R0852`, a non-Weapon override, was read whole; it holds no compare of the shield with `actor+0x78` and no slot test, and stores 0 at `actor+0x78` (High). The other non-Weapon overrides stay Unknown.

## Class-14 item row binding

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-MAGROW-177 | The class-14 initializer checks the MagicItems row count and assigns an in-range code word; completed row binding and code persistence are Medium. Its invalid-row path posts an error; the composed row-less outcome is Medium. | High / Medium | ● active (amended) | [EXP-0565](../experiments/EXP-0565-trigger-item/) |

### ITEM-MAGROW-177

Population: EN `rom.exe` (SHA-256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`; RU `ROM.EXE` has the same SHA-256). Read: class-14 constructor `R0972` (`w08`), partial `R0891` through `L15949 MOV esp,ebp` (`w09`), `R0667`, `R0925`, `L09148`, `R1347` and program text `L15950` (`w10`), `R2275` (`w11`), import slot `L03535` and its name (`w12`, `w13`). The initializer's remaining epilogue and the factory `R0520` past `L15951 POP ebp` are unread.

1. `R0972(this, 0xe, row)` calls base constructor `R0923`, sets vtable `L04580`, `+0x3c` = 0, word `+0x40` = 0, word `+0x42` = 1, bytes `+0x44`, `+0x45`, `+0x46` = 0, byte `+0x0c` = row, word `+0x48` = 0, word `+0x4a` = 1, `+0x08` = 0 and byte `+0x4c` = 0, calls `R0891(0xe)` and has an object-return path. Completion of its callee is not established by that path.
2. `R0891` compares row byte `+0x0c` with `R0925` on collection `L04587` (MagicItems, `ITEM-DEF-002`), which returns the dword at collection `+8`.
3. Row at or past that count: `Error - creating invalid Item` (`L15950`, program text) goes to `R1347`, which calls `R2275`: the text is copied into a new buffer (`R0722`) and posted with `PostMessageA` (import slot `L03535`) to window `[L06446]` as message `0x471`. The branch skips the in-range stores and virtual `[vtable+0x4c]` and jumps to the partial tail. Before the unread tail, `+0x3c`, `+0x40` and `+0x44` retain the constructor's 0. A completed object retaining these zeros is Medium, conditional on completion of the unread tail.
4. Row below the count: `+0x3c` = `L09148(row)` (delegating to unread `L15948`); byte `+0x44` = 3, 5 or 4 by three compares on the row's `+4` text; at `L04652`, word `+0x40` = `R0667(0xe, +0x45, +0x46, row)` = `(material << 12) | (class << 8) | (shape << 5) | row`, each argument masked to 8 bits, giving the observed assignment `0x0e00 | row`. This precedes unread `R0992` when the row's count at `+0x3c` is positive, then unread virtual `[vtable+0x4c]`. Completed row binding and final code-word persistence are Medium.
5. With shipped count 49 (`ITEM-NAMELIMIT-042`, Medium), rows 49..255 take item 3's branch: V 25..231 in `TRIG-ITEMKEY-124`. The composed result that instant 12 hands an object with code 0 and no row to `R0929` is Medium; the add virtual and later behavior of that object are unread.

**Confidence.** **High** for the initial stores, comparison, message-post sequence, observed in-range code-word assignment and subsequent calls. **Medium** for the completed in-range object and row binding, the completed invalid-row object and item 5. The body extents do not establish the missing return instructions. Count 49 is reused at Medium; the downstream add path cannot raise the composed grade.

**Unknown.** `R0891` past `L15949`, `R0520` past `L15951`, row accessor `L15948`, `R0992`, virtual `[vtable+0x4c]`, base constructor `R0923`, the three kind strings, message `0x471`'s handler, and `R0930`'s virtual `[vtable+0x50]` and later readers on a row-less item. Complete these bodies to settle object completion and code persistence; no further acquisition is made here.

**Amended.** ITEM-LOAD-180 reads factory R0520 through its final return, closing only the factory-epilogue Unknown. Initializer R0891 past L15949 and all other listed callees remain unread here; neither completed-object grade is raised.

## Mission-load bounds

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-LOAD-180 | ROM1 loot build skips null factory results; its stock path locally dereferences the actor. | High / Medium | ● active (amended) | [EXP-0568](../experiments/EXP-0568-map-load-bounds/) |

### ITEM-LOAD-180

R0519 keeps the item's low16 bits: class bits8..11, material bits12..15, shape bits5..7 and row bits0..4, except class14 uses low8 as row. The complete factory R0520 returns null for class0/15 and calls constructors R0969,R0970,R0971,R0972 for classes1,2,3..13,14.

In complete consumer R0461, a null factory result skips only the element and continues the loot record. Nonzero owner looks up the actor; the selected stock path subsequently reads its vtable +0x3c or carrier +0x7c without a local null-result branch. An empty element list does not reach that dereference. Ground loot uses owner zero and forwards low-byte shifted coordinates to unread sack maker R0472. Type9 actor/building target misses, in contrast, are tested, reported and skipped. The cell arm (X or Y nonzero and unsigned A<4) requests tail entries0/1 without a local count test before calling R0227.

**Confidence.** High for masks, null factory returns and caller branches in whole bodies. Medium for missing stock/cell-entry bounds and possible faults: no section scans or runtime tests, and the lookup, item constructors, virtual calls and sack/cell helpers remain unread. ITEM-MAGROW-177's class14 initialization conclusions retain their published grades; reading the factory's final return does not close the initializer.

**Unknown.** Invalid rows/materials/shapes inside constructors, null lookup representation, effects of insufficient type9 tails, later item validity and native fault/display outcome.

**Amended.** `ITEM-498` answers one Unknown: the lookup of a missing unit makes an entry that holds 0 and gives a pointer 0.

## Shop speech selection

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-SOUND-183 | The shop item speech names an effects file by the first attribute tag in 2..11, 27..31 or 33..37, else a books file by the value of tag 0x2a, else `s<class>i<row>p<1..3>` from the packed item code; tags 12..26 and 32 never name a file. | High | ● active (branch candidate) | [EXP-0573](../experiments/EXP-0573-shop-sounds/) |
| ITEM-SOUND-184 | Over the 416 installed item keys the class-and-row speech forms 276 names, of which 110 exist on each root; the effects form finds 10 of its 20 tags and the books form 24 values; class 14 has no speech file. | High | ● active (branch candidate) | [EXP-0573](../experiments/EXP-0573-shop-sounds/) |

### ITEM-SOUND-183

The trade table's drop `L09858` builds the name in this order (`evidence/listing-L09858-tray-drop.txt`):

1. `R1025(item)` walks the attribute stream of `ITEM-PRICETAG-144` from the start and returns the first tag `t` with `2 <= t <= 0x25` whose byte `[L16040 + t - 2]` selects a returning case of the jump table `L16041`. The byte map returns for tags 2..11, 27..31 and 33..37 and skips 12..26 and 32 (`evidence/table-effect-tags-L16041.txt`). A nonzero result `t` gives `speech\shop\effects\%.2d.wav` with `t`.
2. Otherwise `R0997(item, 0x2a)` returns the value of the last tag 0x2a in the stream, a byte. A nonzero value `v` gives `speech\shop\books\%.2d.wav` with `v`.
3. Otherwise the packed code `w` = word `item+6` gives `speech\shop\s%.2di%.2dp%d.wav` with class `(w >> 8) & 0xf`, row `w & 0x1f` (`ITEM-NAMEKEY-037`) and variant `((rand() * 3) / 32767) % 3 + 1`.

The draw that gates the whole name (`SHOP-109`) and the stamp test 5..8 run first. A tag with value 0 is still returned by step 1, because `R1025` returns the tag, not its value. For class 14 the row field `w & 0x1f` keeps 5 of the 8 row bits `ITEM-NAMEKEY-037` assigns that class.

**Confidence.** High: the three routines and both tables are complete reads; the format strings are read from the image.

### ITEM-SOUND-184

Rule: `amendment-1.md`. Population: the 416 u16 keys of `main.res` `text/itemname.bin` on each root, read as packed item codes. Instrument: `corpus.py` over the `&YA1` archives `main.res`, `speech.res` and `sfx.res`, with the first path component naming the archive (`RES-SET-032`). Output: `evidence/corpus-shop-speech.txt`.

- The class-and-row form gives 92 distinct (class, row) pairs and 276 names. 110 exist under `speech.res` `shop/` on each root and 166 do not. 77 pairs are shared by more than one key, so many items speak the same lines. By class, present names over pairs: 1, 46 over 21; 2, 19 over 9; 4, 0 over 1; 5, 0 over 1; 6, 12 over 8; 7, 7 over 5; 8, 4 over 4; 9, 6 over 3; 10, 8 over 4; 12, 8 over 4; 14, 0 over 32.
- The effects form (20 tags of `ITEM-SOUND-183`) finds files for tags 2..11. The archive also holds `shop/effects/21.wav`..`25.wav`, which no tag forms. Tags 27..31 and 33..37 form names with no file.
- The books form (values 0..255) finds 24 files: 1..10, 12..16, 18..26.
- `speech.res` holds 158 nodes under `shop/` on EN and 157 on RU. The EN extra is `shop/s01i9p2.wav`, which the `%.2d` format never forms. Eight `shop/npc31m*` nodes belong to the dialogue `shop\npc31m%d`, not to the item speech.
- The 17 names the grid and view loaders bind exist in `sfx.res` on both roots with equal size and SHA-256 on EN and RU; click00 and ibook each exist once. The archives themselves differ: `speech.res` EN 100 243 020 bytes, RU 119 983 188; `sfx.res` EN 10 917 975, RU 10 192 111.

A missing name reaches the request service with a sample whose file does not exist; what the sample object does with it is not read (`VIDEO-SFX-100`).

**Confidence.** High for the counts: one run per root, reproduced byte for byte. The key population is the item name table, not the stock the shops carry.

**Unknown.** Which keys a shop shelf can hold in play; the audible result of a request for a missing file.

## Weapon Spell writers across LOAD

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-187 | Among the routines read, only equip builds `weapon+0x80` from the `castSpell` Effect (`R0850`); copy builds from the source Spell's id. The original's resave keeps a worn staff's null reference after LOAD; no other writer is Medium. | High / Medium | ● active (branch candidate, amended) | [EXP-0576](../experiments/EXP-0576-difficulty-weapon-spell/) |

### ITEM-187

Inputs: EN windows x06, x07, x08, x24 to x31 in `out/native/`; scans s01, s03 to
s09 in `out/scans/`; the inputs decoded in `out/fields/named-records.txt`.

| writer | routine | value |
|---|---|---|
| `L16107` | default constructor `R0889` | 0 |
| `L05249` | name constructor `R0665` | 0 |
| `L16108` | fill `R0887` | 0 |
| `L16109` | destructor `L09849` | 0 after deleting the Spell |
| `L16110` / `L16111` | copy `L08717` | a new Spell from the source Spell's id byte `+8`, or 0 when the source has none |
| `L04889` | removal `R0853` | 0 after deleting the Spell (`L04888`) |
| `L04887` | `R1012` (from `R1011`, from equip `R0850` at `L05247`) | a new Spell from Effect `+0x40`'s low byte |
| `L16112` | by-name builder `R1045` | a Spell by name; no caller (MAGIC-SPELLHOP-023) |
| `L16113` | Weapon::Serialize `R1639`, load arm | the archived reference through `L08325` |

- `R1011` takes the first Effect of kind 0x29 from `R0858` (x25) and
  calls `R1012` only when one exists.
- s01: 118 dword stores at `+0x80` (any base but esp); the ten in
  `L02478..L16114` are the eight stores above, `L16112` and `L16115`
  (a mover object, x24). 108 lie elsewhere and were not classified.
- Direct calls: `R1012` 1 (`L05246`), `R1011` 1 (`L05247`),
  `R0858` 3 (`L16116` in `R0808`, `L05096` in `R0003`,
  `L16117`), equip `R0850` 0. No raw dword equals `R1012`, `R1011` or
  `R0858`.
- Decoded inputs: Ferion (Human 53) wears Weapon 54. In `againrom-quick-save-2.sav`
  it is token 0x9e (Effect id 0x14) with Spell 56. In `againrom-quick-save-3.sav`
  and `game0031-original-resave.sav` it is token 0xb1 (Effect id 0x0e, power 0x14)
  with a null reference, and the carried token 0x9e (object 60) keeps Spell 62.

**Inference.** A worn `castSpell` Weapon loaded with a null reference keeps it
until the weapon is removed and worn again; the original's resave confirms the
null after LOAD and four ticks.

**Confidence.** High for the Weapon routines read, for the LOAD arm and for the
original's resave keeping a worn staff's null reference after LOAD
(`game0031-original-resave.sav`). Medium that no other routine writes a Weapon's
`+0x80`: 108 stores are unclassified, equip's indirect callers are not
enumerated, and the call scans cover `E8` calls only.

**Unknown.** Whether map or mission start calls equip for a worn weapon; item
generation beyond the constructors; `R0992` and `R0856`, called by
the name constructor and the fill. No dword scan for `R0850` was run. `E9`
jumps were not scanned, so a `jmp` thunk to `R1012` is not excluded. The store
scan cannot see the write through `L08325` (`L16118`, a store through
the passed pointer).

**Amended.** ITEM-212 closes two Unknown clauses: a dword scan over every
section finds `R0850` once, the Weapon vtable slot `L16544`, and an
`E8`/`E9` scan finds no `jmp` to `R1012` or `R1011`. It also states the
five town, mission and SAV routes. Equip's indirect callers and the
unclassified stores stay open, so the no-other-writer clause stays Medium.
ITEM-242 classifies every store of the image-wide census, adds no writer, and
names a third constructor, `R0969`, which reaches the fill (`L16108`,
0). Its address-arithmetic scan finds the write through `L08325` only
from Weapon Serialize (`L17231`). The no-other-writer clause stays Medium for
the census blind spots that card names.

## Scroll valuation and mission81

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-191 | ROM1 general Scroll value sums separately truncated kind-41 terms S*2^log_1.2(1+p/30)/50; spell and power are signed16, and a zero sum falls back to MagicItems parameter 0. | High / Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0577](../experiments/EXP-0577-scroll-value/) |
| ITEM-192 | EN/RU mission81 loot record 11 element 1 is Scroll Fire 0x0e10 at (8,8), linked to spell 5 with power 99; the linked spell append is followed by the general value virtual before destination selection. | High / Medium | ✔ promoted (branch candidate) | [EXP-0577](../experiments/EXP-0577-scroll-value/) |
| ITEM-193 | The three named supplemental SAVs each contain one 0x0e10 Scroll, count 1, stored price 4096 and one kind-41 Effect with spell 5 and power 99; two are carried by Human records and one belongs to a Sack. | High / Unknown | ✔ promoted (branch candidate) | [EXP-0577](../experiments/EXP-0577-scroll-value/) |

### ITEM-191

General Item value `R1005..L13146` copies MagicItems parameter 0 to Item+1c. For subtype 4 it clears +1c, walks the ordered Effects and admits only kind 41. It sign-extends spell id +40 and power +42. Spells parameter 20 supplies signed32 S. The reached ordinary term is `T(S*2^(log(1+p/30)/log(1.2))/50)`, with one truncating conversion per Effect and signed32 accumulation. Zero total selects the row-parameter fallback. The complete direct body has no power clamp or 9,999,999 cap.

Sites `L16129/L16130` scale power; `L16131/L16132` call the same logarithm helper; `L16133` forms their ratio; `L16134` supplies base 2 to the power helper; `L16135/L16136` multiply S and divide by 50; `L16137` truncates. The double constants are independently read as 30, 1 and 50. The retained CRT contracts are SHOP-102 and SHOP-ROUND-017. The generated-stock override is a separate producer, SHOP-CONSUME-073.

**Confidence.** High for the direct instructions, signed widths, helper argument order, constant values, loop/fallback and bounded absence of local clamps. Medium for numerical replays as predictions of native floating output. The 303 binary64/decimal80 controls agree on integer results; this is not a native floating-state proof. EN/RU executable identity is one code witness, not independent corroboration.

**Unknown.** Native entry x87 state and exact transcendental boundary results; invalid spell ids, p<=-30, exceptional helper branches, overflowing conversion and signed32 accumulation. No original runtime was executed. Initial import's fourteen unregistered library metadata lookups are disclosed acquisition debt and supply none of the arithmetic facts.

### ITEM-192

The two lawful mission81 inputs each parse as 12 type-8 records, 28 elements and 38 type-9 records. The only linked Scroll whose Spells row names Protection from Fire is type-8 record 11, element 1: code 0x0e10, MagicItems row 16, owner 0, cell (8,8), link 35. Its type-9 target has zero coordinates, A=0, spell 5, signed power 99 and no additional element recipe. MagicItems parameter 0 is 3000; Spells parameter 20 is 800.

Packed factory `R0519 -> R0520` selects base Item construction `R0972/R0891`. Item vtable L04580 has `R1005` at +4c (reference slot L16138). The map consumer stores the linked spell/power at `L16139/L16140`, appends it at `L05024`, then calls value virtual +4c at `L16141`. Ground/actor destination selection follows at `L16142`. The named local constructor/value bodies take item, recipe and row inputs; no mission-number price branch occurs in those bodies.

**Confidence.** High for the selected installed fields, direct stores, vtable binding and callback order. Medium for the complete fresh native object lifecycle because allocation, string and container framework callees are not proved transitively. ITEM-193 supplies separate saved-state witnesses, not a history of acquisition.

**Unknown.** Native fresh-load completion, later gameplay writers or another producer outside the read path. The negative clause covers the named direct bodies, not the entire image or every mission event.

### ITEM-193

The explicit supplementary population is game0033.sav (SHA-256 `0a2d2530c3c0ffcd0c07c743cfaf96964a2eb86ec44583a3518cd08978b12045`), game0032.sav (`1b0f4d5cc6c031bd0c70b8badc6e7cf47651ca2e2612a31eee977ad76706a7a6`) and game9999.sav (`3b88dd6b905dec13c28ec5610fe73de772364c0bcc8a97d94fb45b997da2a2c3`). Source/copy hashes were recorded before field decoding. The existing exact savfull reader accepts all three streams; no plausible-tag scan is used.

Each contains one base Item Scroll at code 0x0e10, row 16, subtype 4, count 1, stored price 4096 and one mode-0 kind-41 Effect whose spell/power words are 5/99. game0033 and game0032 contain Item object 71 in Human object 63. game9999 contains Item object 174 in Sack object 173. The indices identify these streams only. Archive price is Item's Token+1c; count is Item+42; spell and power occupy the Effect operand, not Item+40/+42.

**Confidence.** High for the exact-framed stored fields and enclosing archive-reference joins in these three named streams. Unknown for their producing program and item acquisition history: the source directory alone proves neither. The matching fields corroborate stored state without proving a fresh mission-load chronology or native merchant result.

## Weapon entry construction

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-197 | The read mission join and tavern Human arms call Human construction; template equip builds a worn Weapon's Spell, but a refresh of existing carried Weapons is unproved. | High / Medium / Unknown | ● active (branch candidate, amended) | [EXP-0579](../experiments/EXP-0579-weapon-entry-sav-edges/EXP-0579.md) |

### ITEM-197

Inputs: w03, w04 and w05 of EXP-0579, decoded from the single EN/RU
program identity recorded there. No new script or health acquisition.

- R0131 calls R0065 at L06675 only when its second argument
  is nonzero and Player byte +0x3d is zero. The join calls R0497 at
  L12808 with name, parsed mode and zero, or at L12809 with name and two
  zeros. A zero type word can discard the result and try Unit construction.
- R1142 uses Unit construction for zero-based type indices below 2.
  Its other arm allocates 0x1e8 bytes and calls R0497(name,0,0) at
  L03123, then assigns id, type and owner and registers/appends the actor.
- ITEM-HUMEQ-030 supplies the Human template equipment dispatch. Combined
  with ITEM-SPELLMOVE-132, a Weapon that reaches that equip dispatch rebuilds
  its owned Spell from its first kind-41 Effect. These new windows read the
  constructor call sites, not the constructor/equip bodies again.
- The read mission/hire bodies contain no direct pack traversal that
  refreshes carried Weapon Spell fields. This local negative does not cover
  their unread callees or virtual callbacks. ITEM-CARRY-015 and HERO-170
  retain their own archive-graph and loaded-equipment grades.
- Script creation opcode 12 and transfer opcode 11 remain the separate
  factory/add and take/add paths of TRIG-ADDITEM-027 and TRIG-XFERITEM-039.
  The shipped creation population is class 14, not a measured Weapon grant.

**Confidence.** High for the named call sites and guards. Medium for composing
an entry-to-worn-Spell result from those calls and prior template/equip
contracts, and for the local no-refresh negative. Unknown for an existing
carried Weapon after the complete entry and callbacks. No image-wide writer
or caller completeness is claimed.

**Unknown.** Inventory mutation by later entry, placement, registration,
script and virtual callbacks outside the resolved construction/archive/pack
operations; complete native entry/LOAD/SAVE.

**Amended.** ITEM-203 resolves the Human constructor's third-argument and
`Hero` prefix guards, including the mission join's parsed second argument.
ITEM-204 resolves restoration of worn and pack references without re-equipping
the restored items. ITEM-205 resolves the named script pack helpers and their
Item/Weapon stack virtual targets. These path results do not establish a
general future carried-Weapon refresh rule.

## Equip on named entry paths

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-203 | New Human mission-entry and tavern-hire construction equips nonempty template cells only for a matched Humans row, zero third argument and a name not starting with Hero. | High | ✔ promoted | [EXP-0581](../experiments/EXP-0581-entry-equip/) |
| ITEM-204 | Human archive restoration assigns worn and pack references, and the resolved lifecycle rebind does not equip those restored items; Weapon LOAD restores its archived Spell reference. | High | ✔ promoted | [EXP-0581](../experiments/EXP-0581-entry-equip/) |
| ITEM-205 | The shipped script creation population inserts class-14 Items without equip; resolved Item/Weapon transfer uses pointer detach or class-specific split, followed by pack insertion without equip. | High / Medium | ✔ promoted | [EXP-0581](../experiments/EXP-0581-entry-equip/) |

### ITEM-203

Inputs: complete Human constructor and initializer c01/c02, Human table t01,
wrappers c43, Weapon table t03 and equip c44/c45. Mission-entry and hire
call sites are the admitted EXP-0579 w03/w04/w05.

- `R0497` installs Human vptr `L00003` before `R0656`.
  `L12762..L12764` sets the template-equipment flag from third argument
  equal to zero. `Find("Hero") == 0` forces that flag to zero at
  `L16155`; a later occurrence of the substring does not select this arm.
- A matched Humans row binds `+0c/+3c`. Only a true equipment flag at
  `L03517` reaches the ten-cell loop, which skips empty strings. Cell 0
  constructs Weapon, 1 Shield, and 2..9 Armor. Human `vt+3c -> R0975`
  calls Human `vt+38 -> R0933`, then item `vt+38`. Weapon's target is
  `R0850`. Refused or displaced items go to the pack under ITEM-HUMEQ-030.
- Mission join is reached only for nonzero entry argument and Player
  `+3d == 0`. It passes `(name,parsedMode,0)` or `(name,0,0)`. The parsed
  second argument controls classification; it does not disable the cell loop.
  Tavern's Human arm, zero-based type index at least 2, passes `(name,0,0)`
  for each head. Lower type indices use Unit construction.
- A worn Weapon's equip invokes the existing ITEM-SPELLMOVE-132 first-kind-41
  builder. No matching Effect leaves `+80` unchanged through that helper;
  a match replaces it from the Effect id, with null on allocation failure.

**Confidence.** High for these normally returning static paths. Complete
constructor branches and raw pointer slots distinguish the live alternatives;
no call-graph absence or all-future-callback guarantee is used.

### ITEM-204

Inputs: complete c06..c14, c26..c32 and c40..c42, with Human/Weapon tables
t01/t03 and Human archive class record t04. This is the equipment restoration
cone, not a new whole-LOAD or all-derived-stats claim.

- Archive class creation uses runtime-class `+0c`; Human's target is factory
  `L16156`, whose default constructor uses `Man_Unarmed`. That allocation
  shell is distinct from the equipment objects later read from the archive.
- The generic reader calls object `vt+8`; Human's target `L08212` invokes
  Humanoid/Unit serialization. Worn `+74/+78` and the twelve Humanoid fields
  receive `R2291 -> L05928` reference results. Pack LOAD reads each
  element reference and raw-appends it with `L16157`; it does not call the
  stack/equip insertion path. Human LOAD rebinds the stored row without
  calling the template initializer on those restored items.
- Human lifecycle `vt+24 -> R1569` forwards only to Unit `R1482`.
  The read Token/map, Spell and item helpers remap saved keys. They do not
  pass restored equipment to `vt+38`. Weapon serializer `R1639` restores
  `+80` with `L08325`, an archived Spell reference including null.

**Confidence.** High for the resolved equipment-reference, pack and lifecycle
rebind operations. Raw virtual slots and complete named bodies support this
bounded negative. ITEM-187's runtime witness and HERO-170's broader indirect
callee limits retain their own grades. Later unrelated callbacks are outside
this clause.

### ITEM-205

Inputs: complete c03..c05, c15..c25 and c33..c39; Item/Weapon pointer tables
t02/t03. The local opcode arms and map corpus are the retained authorities
TRIG-ADDITEM-027 and TRIG-XFERITEM-039; their global caller-count clauses are
partially retracted and are not used.

- In the admitted seven-node creation population, `0xe18+V` with
  `V={2,5,5,6,11,12,13}` selects class 14. Complete factory and Item
  constructor/initializer lead to pack add `R0929 -> R0930` when the
  factory result is nonnull. This is not a witnessed Weapon hand-over.
- Pack insertion `vt+50` resolves for Item and Weapon to stack predicate
  `R0927`, based on kind/effect-list emptiness. Equal codes and two true
  predicates merge counts/flags and delete the incoming object. Otherwise
  pointer list append/insert runs. These paths do not invoke equip `vt+38`.
- Transfer finds the source code in the pack. No match returns null. Count
  at most 1 unlinks the same Item pointer; greater count calls `vt+40`:
  Item `R2069` or Weapon `R2132`. Split copies one item and reduces
  source count. Destination uses the same insertion helper without equip.
- Weapon split/copy `L08717` constructs a new Spell from the source
  Spell's id when source `+80` is nonnull, and stores null otherwise.
  This is a copy rule, not an equip from the Effect. Whole-pointer transfer
  retains the Weapon-owned Spell unless destination merge deletes that Item.

**Confidence.** High for the resolved static Item/Weapon factory/pack paths
and virtual targets. Medium for the reused authored corpus and its coverage
grade. No opcode-11 node is authored in that admitted map population. No
global factory caller census or future callback rule is claimed.

## Weapon Spell display and route builders

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-211 | A Weapon's information text reads its columns and its castSpell Effect's bytes; no body read has a Weapon +0x80 operand; base lines need sutableFor bit 0; the spell lines come from a Spell built from Effect +0x40 and +0x42. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-0600](../experiments/EXP-0600-weapon-spell-display/), [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| ITEM-212 | Weapon +0x80 on five routes: tavern hire, AddHero and mission-entry construction build it by template equip; script owner transfer, a carried party (Medium) and town SAVE and LOAD keep the Spell or null. Equip has one image reference. | High / Medium | ✔ promoted (partially retracted, amended, branch candidate) | [EXP-0600](../experiments/EXP-0600-weapon-spell-display/) |
| ITEM-241 | AddHero (0x49) constructs a Human by `R0497(name,1,0)`; template equip builds worn Weapon +0x80 from the first kind-41 Effect, a Fire_Arrow Spell for Humans rows 28 and 29; kept to the next mission without town equip or removal (Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-0631](../experiments/EXP-0631-spell-weapon-builders/) |
| ITEM-242 | Over the 7646 registry bodies, Weapon +0x80 is written only by nine stores in Weapon routines and by ReadObject `L08325` from Weapon Serialize; of 29 `push 0x84` sites, 25 precede a Weapon constructor call (Medium: blind spots). | High / Medium | ✔ promoted (branch candidate) | [EXP-0631](../experiments/EXP-0631-spell-weapon-builders/) |
| ITEM-243 | When a mission `.ini` has a `Humans` list and a `Humans.Hero<n>` section, placement gives a unit `name#n` its item lines (`R0907`) and a worn Weapon line runs equip; no `.ini` ships (TRIG-INI-012), so shipped data adds no item. | High / Unknown | ✔ promoted (branch candidate) | [EXP-0631](../experiments/EXP-0631-spell-weapon-builders/) |
| ITEM-244 | In the census (Medium), a carried member's worn Weapon +0x80 changes only through equip, removal or an archive load; the 0xbe carry restores the archived Spell or null (High); the campaign edge's read routines call none (Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-0631](../experiments/EXP-0631-spell-weapon-builders/) |

### ITEM-211

Inputs: EXP-0600 windows w01, t01, t02, w02, w04, w05 and e01 in `out/native/`.

- Packer `R1033` (Weapon vtable slot `+0x54`, ITEM-155), read whole, writes the price
  pair (tag 1, `+0x1c`), then reads Weapons parameter 15, `sutableFor` (`L09149..L16545`).
  With bit 0 set it sets descriptor bit `0x02` and writes `(13, +0x60)`, `(14, +0x61)`, then
  `(12, +0x52)` when that word is positive, `(15, +0x6a)` when positive, and `(38, +0x50)` when
  the byte exceeds 1 (`L16546..L16547`). With bit 1 set it sets bit `0x04`. The elemental
  pair follows when `+0x66` is positive, then the Effect pairs of `R0998` (ITEM-152), and
  last it clears descriptor bit `0x10` (`L16548..L16549`). The body has no `+0x80` operand
  and no worn test.
- Staff and Shaman Staff carry `sutableFor` 2 (ITEM-WEAR-056, ITEM-AUTHCAST-086), so a shipped
  spell staff gets no damage, tag 12, tag 15 or range base line.
- The Effect writer emits marker 51, then `(kind, +0x40)` per Effect in list order and
  `(50, +0x42)` after kind 41 (ITEM-152). Its body has no `+0x80` operand.
- The formatter (`R0964`) prints the name, then one entry per stream pair in order:
  tag 13 as `[base, base+spread]` (ITEM-PANEL-022), tags 12, 15 and 38 as single values
  (ITEM-154), the marker as `#` plus `main[189]` and tag 41 as `#` `main[92]` spell name
  `main[93]` for a packed class other than `0xe00` (TEXT-092). Tag 50 builds a local Spell from
  the tag-41 byte and fills it at the tag-50 byte (`L16550`, `L16147`; TEXT-127), then
  appends damage, range, duration and one caption (TEXT-129, TEXT-130, TEXT-132, TEXT-133).
- For a Weapon the range line takes the item made from the element's code by `R0519` on
  `L02110` (`L16551..L16552`), prints its byte `+0x50` under `main[123]` with no zero test
  and deletes it (`L04872`; TEXT-131), not the local Spell's range, which only the `0xe00` arm
  reads (`L16553`). ITEM-221 establishes that the newly constructed Weapon byte is Weapons parameter 11, with -1 replaced by 1; Staff is 5 and Shaman Staff 4 (MAGIC-411).
- Sources: spell id is Effect `+0x40` low byte; power is Effect `+0x42` low byte, unclamped;
  damage B to B+S, duration and caption are Spells row values filled at that power
  (TEXT-096); range is the Weapons row. `R0997` returns the last matching tag's operand
  (e01). No body read on this path has a Weapon `+0x80` operand, so a built and a null Spell
  give one text, and a worn and a carried Weapon give one stream, within the bound the unread
  callees below set.

**Confidence.** High for the packer, the Effect writer and the formatter arms: complete bodies
read as instructions, with no `+0x80` operand on any base. The `+0x80` negative covers those
bodies and the operands they pass. The remaining unread callees are: the packer's pair writers
`R1030` and `R1017`; the Effect writer's `R2233`, `L08206` and `L08207`; the formatter's `R0463`,
`R0625` and `R0668`. That none of them reads a Weapon `+0x80` is Medium: most take a
stream or a Spell rather than a Weapon, and the Weapon constructor stores 0 at `+0x80`
(ITEM-187), which is inference, not a read. Medium for the text a player sees: the
receiver that builds the client element from the stream is unread (ITEM-154), so whether it
adjusts the entry count for the two-pair entries (13 with 14, an elemental pair with 14) is open;
the painters other than the hover painter are unread (TEXT-090).

**Unknown.** The context in which global `L06743` is 4, which changes a Stone Curse
weapon's duration line (TEXT-132). The EN and RU strings of `main[118]`, `main[123]`,
`main[124]` and `main[182..187]`. Settled by an owner screenshot of the original's hover over a
shop Staff with Fire Arrow and over the same Staff worn after LOAD with a null `+0x80`.

**Amended.** ITEM-221 closes the constructed Weapon range-source clause at High.
The packer and formatter behavior stands. The receiver, other painters and
remaining unread-callee limits retain their grades. The parameter and list-count
accessors read in EXP-0606 take an embedded array or list, not a Weapon.

### ITEM-212

Inputs: EXP-0600 scans s01 and s02 in `out/scans/`, windows e02 and w08 in `out/native/`.

- s01, a dword scan over every section of the EN image: `R0850` (equip) occurs once, at
  `.rdata L16544`, slot `+0x38` of the Weapon vtable whose slot `+0x54` is the packer
  (ITEM-155); no dword equals `R1011` or `R1012`. s02, an `E8`/`E9` rel32 scan over
  `.text`: `R1011` has one call (`L05247`, in equip), `R1012` one (`L05246`), equip
  none, and no `E9` reaches any of them. The Effect builder is reached only through a virtual
  call of Weapon `vt+0x38`.
- Weapon Serialize `R1639` (e02), read whole: the store arm writes `+0x50` and the
  `+0x80` object through `R1110` (`L16554..L16555`); the load arm reads `+0x50` and the
  reference into `+0x80` through `L08325` (`L16556..L16113`). A SAVE writes the Spell or a
  null reference and a LOAD restores it.

| route | routine | `+0x80` |
|---|---|---|
| script hands a unit to the player | instants 19 and 22, `R0064` (PARTY-JOIN-025) | kept; the routine makes no item call, and its broadcast `R0059` (w08) has no `+0x80` operand |
| tavern hire | Human construction `(name,0,0)` with template equip (ITEM-203) | built from the first kind-41 Effect |
| AddHero in town | command `0x49`, `R0066` (PARTY-ADDHERO-017) | retracted, see ITEM-241 |
| new mission, carried party | surviving actors are the same objects (PARTY-PERSIST-028); no start routine read equips (PARTY-037, High / Medium / Unknown) | kept (Medium) |
| new mission, Human constructed on entry | Human construction for a nonzero entry argument with Player `+0x3d == 0`, with template equip (ITEM-203) | built from the first kind-41 Effect |
| map change by archive | one `WriteObject` graph (PARTY-CARRY-005) through Weapon Serialize | kept, null included |
| SAV written in town | Weapon Serialize store arm | written as held |
| town SAV loaded | Weapon Serialize load arm; no re-equip (ITEM-204) | restored, null included |

**Confidence.** High for the scan results, the Serialize arms and the routes whose routines are
read whole in the cited claims: script transfer, tavern hire, mission-entry
construction, archive carry, SAVE and LOAD. The AddHero row is retracted (ITEM-241). Medium for the carried party at mission start: its
source PARTY-037 is High / Medium / Unknown, with unread closure owners, an unread SAV-load path
and census blind spots, and a route composed from it takes its weakest grade. Medium that no
route calls equip indirectly: the targets of
indirect `vt+0x38` calls are not enumerated, the start closures of PARTY-037 do not follow
indirect calls, and HERO-170 leaves an indirect equip below Unit Serialize open.

**Unknown.** A native witness that a null `+0x80` survives a town SAVE, a LOAD and the next
mission's entry. Settled by an owner run: LOAD a town SAV whose mage wears a `castSpell` Weapon
with a null `+0x80`, enter a mission, SAVE, and decode that Weapon's `+0x80`.

**Amended.** ITEM-241 refutes the AddHero row: `R0066` constructs a new
Human with `R0497(name, 1, 0)`, whose template equip builds `+0x80`; there is
no earlier reference to keep ([retracted.md](retracted.md)). ITEM-243 describes a
separate route, the placement walk's item reader on a mission `.ini` that no install
ships; it leaves the row for a Human constructed on mission entry as it was.
ITEM-244 bounds the carried-party row by the writer census of ITEM-242; the row
stays Medium.

### ITEM-241

Inputs: EXP-0631 windows w01 to w04, w15, w18 and w19 in `out/native/`; Humans
rows 26 to 29 read on both roots with `tools/humanequip -mode rows -full`.

- The town walk `R1384` sends one command `0x49` per AddHero entry
  (PARTY-ADDHERO-017). The dispatcher's `0x49` arm (`L14434`) calls
  `R0066(name, hero, 1)` with the name of the Humans row that the client
  request `R1155` put in `cmd+0xa`.
- `R0066`, read whole: `new(0x198)` and the Units constructor
  `R0501(name)`. When that object's type word `+0xe` is 0 it is deleted, and
  `new(0x1e8)` with `R0497(name, 1, 0)` builds a Human; when the Human's type
  word is 0 too, it is deleted and the routine returns 0. Then come the owner,
  the owner's lists, a new Group and the broadcast `R0059`. The routine makes
  no other item call.
- `R0497` with a zero third argument, a matched Humans row and a name not
  starting with `Hero` equips the row's cells (ITEM-203). Cell 0 reaches Human
  `vt+0x3c` `R0975`, Human `vt+0x38` `R0933` and Weapon equip `R0850`,
  whose `R1011` and `R1012` store a new Spell from the first kind-41
  Effect's `+0x40` low byte at `L04887` (ITEM-187).
- Shipped rows, EN equal to RU: row 28 `PC_Fergard`, cell 0
  `Uncommon Wood Staff {castSpell=Fire_Arrow:1}`; row 29 `PC_Reniesta`, cell 0
  `Wood Staff {castSpell=Fire_Arrow:1}`. Mission 30's AddHero selects one of the
  two rows by the player character's sex (REG-SCN-098).

**Confidence.** High for the construction and for the build at the join:
`R0066` and the `0x49` arm are read whole, and an existing actor is
excluded by the listing. A Units-only build is excluded by the listing together
with the shipped Units collection, which has no row named `PC_Fergard` or
`PC_Reniesta` (118 rows, none named `PC_*`; Humans rows 28 and 29 are those two
names; both roots; the check is the EXP-0631 review report's and is not in the
committed evidence). Medium that the Spell built at the join is still the
reference at the next mission's first frame, if the player does not equip or
remove the weapon in town (out of frame, ITEM-SPELLMOVE-132): no read routine
writes it (ITEM-242, ITEM-244), but the campaign edge's persistence is Medium
(PARTY-037) and indirect equip calls are not enumerated. A re-equip in town
replaces the Spell with a new object and a removal leaves null.

**Unknown.** A native witness. Settled by an owner run: play mission 30 to the
AddHero join, enter the next mission, SAVE on its first frame, and decode the
joined Human's worn Weapon `+0x80` (a Spell reference, not null).

### ITEM-242

Inputs: EXP-0631 `out/census/` (s1 to s5), `out/classify/`, `verdicts.tsv`,
windows w08 to w14, w38 to w44 in `out/native/`.

- Population: the EN image (equal to RU) and its 7646 registry bodies, 455 883
  instructions in linear decode. s2 lists every memory write overlapping
  `[0x80,0x84)` at any width, `disp8` or `disp32`: 164. s1 decodes every dword
  `0x77..0x83` of the executable sections as a `disp32` at every start: 202
  writes, of which 38 are not in s2 (instruction interiors and absolute
  `[0x80]`); no s2 write is missing from s1. s3 lists 128 `LEA`/`ADD`/`SUB`
  forming `reg+0x80`; s5 lists 864 `REP MOVS` and `push 0x84` sites; s4 the
  references to 18 routines.
- Object bound: Weapon's runtime class `L04586` has size `0x84` and no class
  record names Weapon as base, so `+0x80` is a Weapon's last dword. The Weapon
  vptr `L04583` is installed only in the three constructors, the destructor
  and the copy: a dword scan of the EN image finds five occurrences,
  `L17232`, `L17233`, `L17234`, `L17235` and `L17236` (the scan is
  the EXP-0631 review report's; it is not in the committed evidence).

| store | routine | value | reached from |
|---|---|---|---|
| `L16107` | default constructor `R0889` | 0 | CreateObject `R0922` (archive load) |
| `L05249` | name constructor `R0665` | 0 | 18 calls: `R0823`, `R0907`, `R0184`, `R0656`, 14 in `R0837` |
| `L16108` | fill `R0887` | 0 | `R0665` and the constructor `R0969` (calls from `R0947`, `R0520`, `L09853`, `R0963`) |
| `L16109` | destructor `L09849` | 0 after deleting the Spell | deleting destructor `R2067`, Weapon `vt+4` |
| `L16110`, `L16111` | copy `L08717` | a new Spell from the source's id, or 0 | split `R2132` (`vt+0x40`), clone `R2133` (`vt+0x44`) |
| `L04889` | removal `R0853` | 0 after deleting the Spell | Weapon `vt+0x3c` |
| `L04887` | `R1012` | a new Spell from Effect `+0x40` | `R1011` from equip `R0850`, Weapon `vt+0x38` |
| `L16112` | `R1045` | a Spell by name | no caller (MAGIC-SPELLHOP-023) |
| `L16118` | `L08325`, `ReadObject` of class Spell | the archived reference | Serialize `R1639` load arm (`L17231`), Weapon `vt+8` |

- The other 155 s2 writes are not on a Weapon: 37 `esp` locals; 96 on a base
  its owner also uses at `+0x84` or above; 22 by owner (mover objects loaded
  from `actor+0x154`, methods and constructors of nine other vtables, the
  end-cull server object, three client view objects and `L13113`).
- s3: only `L17231` forms a Weapon's `+0x80` address. The others are index
  arithmetic, strides, sub-objects at `+0x80` of larger objects (the actor name
  CString among them), an 8-dword copy to `+0x80..+0xa0`, stack slots and the
  library block.
- s5: 29 `push 0x84` sites (`s5-copy.tsv`): 25 precede a Weapon constructor
  call, one for each of the 25 calls; 2 build UI objects (`L03299` to
  `R0696`, `L17237` to `R1246`) and 2 are not allocations (`L17238`, a
  text lookup, and `L17239`, a message id). The pairing of the 29 sites is the
  EXP-0631 review report's scan, not committed output. So no Weapon lives on the
  stack. No `REP MOVS` has a constant count of `0x21`.

**Confidence.** High for the nine stores, their routes and the s1 to s2 cross
check. Medium that no other routine writes a Weapon's `+0x80`: the co-base aid
follows straight-line register origins and ignores branches; five hand verdicts
are Medium (the client view objects of `R0098` and `R0099`, and
`L13113`); and a pointer formed without an immediate `+0x80`, a
variable-count copy and the library block are not covered.

**Unknown.** The indirect `vt+0x38`/`vt+0x3c` callers; a pointer formed without
an immediate `+0x80`; copies with a variable count; the library block. Settled by
an owner run that SAVEs a mage with a `castSpell` Weapon at each route and
decodes `+0x80`, or by enumerating those indirect calls.

### ITEM-243

Inputs: EXP-0631 windows w28, w45 and w48 in `out/native/`.

- The route reads sections of a mission `.ini`. The placement walk calls the
  line parser `R0475` on `this+0x44` with the key `Humans` (`L17240`; w28)
  and jumps to the exit on a nonzero result. `R0907` builds the key
  `Humans.Hero` (`L17241`; w45) plus the number n, looks the section up on the
  same object and returns at `L17242` when no section exists. `this+0x44` is
  the mission `.ini` sub-object (TRIG-INI-012), and no install ships that file
  (PARTY-SESSION-008, ITEM-SPAWN-026). On shipped data the route adds no item.
  It is a separate route from the mission-join construction of ITEM-203 and the
  Human-constructed-on-entry row of ITEM-212.
- The placement walk `R0065` splits a unit name at `#`; the number is
  the definition index n. It builds a Human by `R0497(name, n, 0)`, or
  `(name, 0, 0)` without `#`; when its type word is 0 it deletes it and builds a
  Unit by `R0501(name)`. When n is present it calls
  `R0907(unit, n)` at `L17243`.
- `R0907`, read whole, walks the key/value lines of definition n. `Name`
  sets the actor's name. `Armor`, `Weapon`, `Shield` and `Item` build an object
  by name (`R0974`, `R0665`, `R0973`, `R2076`). An unknown key is logged
  and skipped. When the object's word `+0x40` is nonzero, a key prefixed `Bag.`
  puts it in the pack (`R0929(actor+0x7c, item)`) and any other key passes it to
  `actor vt+0x3c`; otherwise it is deleted.
- When the section exists and the unit is a Human, `vt+0x3c` reaches Weapon equip, which builds the new Weapon's
  `+0x80` from its first kind-41 Effect. The Weapon worn before is removed (its
  Spell deleted, `+0x80 = 0`) and appended to the pack. A packed Weapon keeps
  the constructor's 0.

**Confidence.** High for the code once the section exists: the walk arm and
`R0907` are read whole; no shipped data reaches it. No definitions ship.

**Unknown.** Units: the Units `vt+0x3c` target is not read; settled by reading
that target. The content of a `Humans.Hero<n>` section, since no `.ini` ships.
Settled by an owner run: supply a mission `.ini` with a `Humans` list naming a
unit `name#n` and a `Humans.Hero<n>` section with a `Weapon` line for a
`castSpell` Weapon, enter that mission, SAVE on its first frame, and decode the
unit's worn Weapon `+0x80`.

### ITEM-244

Inputs: EXP-0631 windows w22 to w29 in `out/native/`; ITEM-242.

- For a Weapon that already exists, the writers of ITEM-242 reduce to equip
  (`vt+0x38`), removal (`vt+0x3c`), the destructor, which ends the object, and
  the Serialize load arm (`vt+8`). The constructors, the fill and the copy
  write only a new Weapon, and `R1045` has no caller.
- The `0xbe` carry arm (w25) has no indirect call and no `+0x80` operand. It
  calls the importer `R1378` twice. It calls character generation `R0823`
  (HERO-192) only after the importer returned 0 (`L17227`); a successful import
  stores its hero at `Player+0x34` (`L17244`). `R0823` returns the
  existing hero and builds nothing when `Player+0x34` is nonzero (`L07351`;
  PARTY-037). The importer (w26) reads one archive graph (PARTY-CARRY-005); each
  Weapon is a new object from CreateObject, and the Serialize load arm stores
  the archived Spell object or null. Its one indirect call is actor `vt+0x50`
  (`L17245`).
- On the campaign edge the surviving actors are the same objects
  (PARTY-PERSIST-028). The end cull `R0826` (w22) has one indirect call,
  `[edx+0x38]` at `L09066`, on `actor+0x20` timed-effect elements
  (MAGIC-ATTACH-016); its `+0x80` store is on the server object.
  Five direct callees of `R0826` are not in the evidence windows: `L17246`
  (`L17247`), `R1723` (`L17248`), `R0123` (`L13876`), `R1388`
  (`L17249`) and `R1380` (`L14705`). The EXP-0631 review report read them
  at depth 1: none calls equip, removal or an indirect
  `vt+0x38`/`vt+0x3c`/`vt+0x40`, and none reads or stores `+0x80` at depth 1
  (reviewer read; not in the evidence). Their callees, and the callees of
  `R0014`, which `R1380` reaches, are not read. The mission
  join (w27) has no indirect call. The placement walk (w28) builds new units
  only (ITEM-243). The type-5 player builder (w29) makes no item call.

**Confidence.** High for the `0xbe` import: the arm and the importer are read
whole. Medium for the campaign edge and for the reduction, so "changes only
through equip, removal or an archive load" is Medium: the census
completeness is Medium (ITEM-242), indirect `vt+0x38`/`vt+0x3c` targets are not
enumerated, and PARTY-037 leaves unread closure owners.

**Unknown.** A native witness. Settled by an owner run: carry a mage wearing a
`castSpell` Weapon with a nonnull `+0x80` from town into the next mission, SAVE
on its first frame, and decode that Weapon's `+0x80`; for the `0xbe` path, the
same across a multiplayer map change.

## Item grant announcement

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-GRANTLINE-215 | Every constructor the two item factories reach stores Token +0x08 = 0, so a created item posts no "Picked up" line; over the direct bodies of the 41 container-call sites only the pickup stamp sets the flag nonzero. | High / Medium | ● active (branch candidate) | [EXP-0601](../experiments/EXP-0601-item-grant-line/) |
| ITEM-PURSECALLER-216 | Of the flag-0 calls of the purse routine, L04976 charges the school training price and so never posts the gold line, and L04975 lies in a copy of instant 23 that no rel32 call or jump in .text reaches. | High / Medium | ● active (branch candidate) | [EXP-0601](../experiments/EXP-0601-item-grant-line/) |

### ITEM-GRANTLINE-215

Inputs: EXP-0601 `evidence/w01`..`w06`, `s01`..`s07`. EN and RU `rom.exe` share SHA-256 `942e9b72…`.

- Constructors. `R0884` (the plain Item) calls the Token constructor `R0923`, then stores
  `+0x08 = 0` at `L09175`. The Armor/Shield/Weapon constructors `R0971`, `R0970` and
  `R0969` call `R0884` first (`L16558`, `L16559`, `L16560`). The class-14
  constructor `R0972` stores 0 at `L09176`; the by-name constructor `R2076` at
  `L16561`. The code factory `R0520` (`TRIG-ITEMKEY-124`) and the name factory `R0947`
  (`MENU-CREATELINE-159`) call only these four code constructors.
- After that store. The class-14 initializer `R0891` and the routines it hands the item to
  as `this` (`R0667`, `R0992`, Item vtable `L04580` slot `+0x4c` = `R1005`) have no
  `+0x08` operand. `R1005` writes `+0x1c` only.
- `s01`, a `disp 8` pass over `L16562..L16563` (the item classes, the container and the
  publication): the stores to `[reg+8]` are `L09175`, `L09176`, `L16561`, `L04874` (all
  0) and the merge `L04883` (old OR incoming).
- The add. `R0929` passes the insert index `+0x1c` to `R0930`. That routine returns on a
  null item, merges into the first element with an equal code when both pass the stackability
  slot `+0x50` (count add, flags OR, incoming deleted; `ITEM-MERGE-129`), and otherwise appends
  at the tail when the index is at least the count (`L16157`) or steps to the index
  (`L16564`) and inserts there (`L16565`). It adds weight × count to `+0x20`. It tests no
  limit (`ITEM-CONT-004`).
- Publication. `R0883` sets record bit `0x40` only when `+0x08` is nonzero and then clears
  it (`L04873`..`L04874`, `SAV-1114`). Among the 45 `rel32` call sites of the two post
  routines (`MISSION-MSGPOST-058`), that bit drives the only item-naming post outside `-trace`
  (`L04948`, `ITEM-PICKTEXT-145`); code-pointer callers remain that card's Unknown. A newly created object therefore
  announces nothing. A merged one leaves the retained stack's flag unchanged.
- Container-call census (`s02`, rel32 over `.text`): 41 calls to `R0929`, `R0930` and
  `R0450`. Their owners from the function inventory: script instants 11 and 12 (`R0262`)
  and their unreferenced copies (`L16566`, `L16567`; `TRIG-ITEMREAD-123`), `Give All`
  `R0407`, `#create` `R0430`, the quest document `R0993` (`ITEM-DOC-069`), the shop
  buy commit `R1628`, the tray and return helpers `L08230` and `R1573`
  (`SAV-CITYRETURN-514`), the order dispatcher `R0061` (four calls), the pickup `R0448`,
  the cast-slot return `R0014`, the equip family `R0976`, `L08216`, `R0975`,
  `R0981`, `R0983`, `L16568`, `R0849`, `R0850`, the map and mission builders
  `R0907`, `R0461`, `R0945`, `R0946` (`ITEM-SPAWN-013`), the shop-stock routines
  `R1779` and `R1711`, the actor teardown `R0208`, the sack and container routines
  `R0472`, `L16569`, `R0450`, and `L13578`, which adds a generated item to its own
  actor's pack and has no rel32 caller (`s08`). Roles without a cited card come from other
  cards' text and were not read here; the scans below do not depend on them.
- `s03`..`s07`, `disp 8` over `L16570..L16571`, `L16572..L16573`,
  `L16574..L16575`, `L16576..L16577` and `R0262..L16578`: inside the owners above,
  the only store that can write nonzero to `[reg+8]` besides the merge is the pickup stamp
  `L04886` (`= 1`). The other `[reg+8]` stores lie in `R0423`, `R0489`, `R0151`,
  `R1725`, `R0398`, `R0207` (none a container-call owner) and in the Token copy
  constructor `R1134` (`L09178`), which copies `+0x08` (`SAV-1114`).

**Confidence.** High for the class-14 path: the constructor store `L09176`, the initializer
`R0891` and its item callees are read whole. High for the stores `L09175` and `L16561`,
the add, merge and insert body, and every listed scan hit. Medium for the Armor, Shield and
Weapon families: their constructors were read to their heads only. Their initializers
`R0890`, `R0888`, `R0887` and the member constructors `R0977` and `R1044` are
unread; the scan `s01` sweeps neither other store widths nor block copies (`docs/INSTRUMENT.md`
items 3 and 4). Medium that no route other than the pickup announces an item. The scans cover the
owners' own bodies, not their callees or vtable dispatch. `R0061` past `L16571` is outside
`s03`. Linear decode skipped 1 to 4 bytes per scan. A disp scan cannot see a field reached
through a computed offset.

**Unknown.** A split copy made by the take (`vt+0x40`, `TRIG-TAKEITEM-038`) copies the source
stack's flag, so instant 11 or `Give All` moving an item that still carries `+0x08 = 1` would
post the pickup line. A SAV can carry that flag (`SAV-1115`). No shipped or saved source item
with the flag was measured. An original run would settle it: a SAV whose map unit holds a flagged
item before the `Give All` trigger fires.

### ITEM-PURSECALLER-216

Inputs: EXP-0601 `evidence/w05-itemctor-faff7callers.txt`, `s08-call-copy.txt`.

- `L04976` lies in the session command arm at `L09390` (opcode `0x3d`, the school Train
  request, `TOWN-020`, `TOWN-GENERAL-108`, `HERO-GENERAL-088`). The arm resolves an actor with
  `R0195` from message `+5` and `+0xa`, accepts a slot `+0xe` in 0..5 and computes a price
  from the double 200.0, the double 1.1 and the actor's word at `+0x116 + 2·slot`
  (`L16579`..`L16580`). It returns when the price exceeds the owner's purse `[actor+0x14]+0x38`
  (`L16581`) or when actor `vt+0x30` returns 0. Otherwise it calls
  `R0449(owner, −price, 0)` (`L16582`..`L04976`), then `R0838(slot, 0)` and the state
  send `R0059` with mask `0x1f001304`.
- The gold line needs the new total above the stored purse (`ITEM-PICKTEXT-145`). A charge
  lowers the total, so this call never posts it.
- `L04975` lies in `L16583`..`L16584`, which calls `R0449(this = [rec+0x38], [rec+8], 0)`
  and returns 4: the call of instant 23 (`TRIG-MONEY-028`). `s08` finds no rel32 call or jump in
  `.text` to `L16583`. The neighbour `L16585` is a like copy that loops over the group list
  at `[rec+0x34]+4`, calling `R0064` with `rec+0x38`.
- The other flag-0 callers have roles in other cards: `L04966` the sack pickup,
  `L04971` `#create Gold` (`MENU-104`), `L04973` the roster refund in `R1555`
  (`SAV-1136`), `L04974` instant 23, `L04977` the tavern (`MERC-HIRE-003`), `L04978` the
  sale (`SAV-CITYSALE-513`) and `L04979` the buy (`SHOP-BUY-009`).

**Confidence.** High for both arms' instructions. Medium for the no-line result of the charge:
it needs a price that is not negative, and the price passes through `L09843` (taken as the
power routine) and the converter `R0279`, both unread. Medium that the copy at `L16583`
never runs: dword occurrences in `.rdata` and `.data` were not scanned (`TRIG-ITEMREAD-123`
found none for the item copies).

## Weapon row consumers and lookup boundaries

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-219 | No operational read of Weapons parameters 0, 1, 4, 10 or 16 is located in the named construction, fill, price, Equip and descriptor bodies; their image-wide uses remain unresolved. | Medium / Unknown | ✔ promoted (amended) | [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| ITEM-220 | Weapons sutableFor bits 0/1 feed fighter/mage descriptors; bit 0 also filters ordinary shelf candidates, while death tests the whole value against zero. | High / Unknown | ✔ promoted | [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| ITEM-221 | A Weapon reconstructed from its packed code gets +0x50 from Weapons parameter 11, or 1 for -1; both examined range-text arms use that item byte, with different emission gates. | High / Medium | ✔ promoted | [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| ITEM-222 | ROM1 Weapons rows have count-driven, 1-based identities, name lookup and packed-code forms; Weapon LOAD rebinds its archived row byte without a local size or mask check. | High / Unknown | ✔ promoted | [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| ITEM-223 | Weapon row identity reaches picture and hero-class keys, shop candidates, SAV and script codes; combat sound and physical projectile picture follow the drawn class on the examined paths. | High / Unknown | ✔ promoted | [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| ITEM-224 | Random item selection and the shop candidate walk enforce group-C masks; the examined direct Weapon constructor and LOAD bodies have no local mask test. | High / Medium | ✔ promoted | [EXP-0606](../experiments/EXP-0606-weapon-row/) |
| ITEM-225 | A missing inventory picture makes the diagnostic return failure; the examined sprite constructor instead calls error handling, with no alternate picture selected on that branch. | High / Unknown | ✔ promoted | [EXP-0606](../experiments/EXP-0606-weapon-row/) |

### ITEM-219

Population: `R0665` (name constructor, reused from ITEM-NAMEPARSE-040),
`R0969` (direct constructor), `R0887` (initializer), `R0856` (fill),
`R0962` (price), `R0850` (Equip), `R1033` (descriptor). The named
bodies use row parameters 2, 3, 5, 6, 7, 8, 9, 11, 12, 13, 14 and 15.
No operational read of 0 Shape, 1 Material, 4 Slot, 10 absorbtion or
16 Other Parameter was located there. The first array's generic archive
path `L08399` serializes all its cells through `L08400`; that does not
establish an operational meaning for one cell.

Instance Shape and Material are the supplied constructor bytes at +0x45
and +0x46, or the results of name parsers `R0956` and `R0957`.
The Weapon appearance builder uses literal class 1. Armor's separate
parameter-4 use does not establish a Weapons parameter-4 consumer.
DAT-WEAPCELLS-023 supplies every shipped selected value.

**Confidence.** Medium for the bounded non-location. New raw bodies and
prior name-parser evidence agree, but indirect callees and aliases can
reach the row. The raw `.text` rel32 scan finds 182 byte-pattern hits for
`R0476`; it is navigation, not 182 verified readers or a complete field
census. No repaired Ghidra, all-offset/width sweep or whole-image pointer
closure was performed. High is not assigned to reader absence.

**Unknown.** Whether any other routine operationally reads each of these
five slots. Settle with a row-typed data-flow census over both encoded
displacements and address arithmetic, overlapping widths, embedded arrays,
bulk copies and pointer dispatch; classify every unnamed hit.

**Amended.** ITEM-231 extends the searched population to every element
accessor call and every inline parameter-array access in `.text`, and finds
no live reader of the five slots; ITEM-232 classifies the only indexing
routine as an unreachable export. The bounded non-location here stands.

### ITEM-220

`R1033` reads parameter 15 at `L16545`. Bit 0 becomes descriptor
bit 0x02 and gates base damage, positive to-hit/defence and range above 1;
bit 1 becomes descriptor bit 0x04. `R0882` tests those descriptor bits
against member+0x18c bit 1, giving the fighter/mage predicate. Its shop
background and doll-refusal sites are ITEM-WEAR-055 and ITEM-WEAR-057.
This is not a server Equip restriction.

`R0963` tests parameter-15 bit 0 at `L16695`. A clear bit deletes
the candidate unless collector+0x50 is 6 (SHOP-118).
`R0208` compares the whole parameter dword with zero at `L04765`;
zero skips the weapon's transfer into the corpse container (ITEM-DEATH-012).
The latter is not a per-bit class predicate. Higher-only nonzero values
would pass that comparison but set neither of the two descriptor bits.
Shipped values are DAT-WEAPCELLS-023 and amended ITEM-WEAR-056.

**Confidence.** High for these named decisions: raw bit tests and branch
targets, plus the standing client refusal authority. No image-wide
completeness is asserted.

**Unknown.** Additional consumers, including individual tests of higher
bits. Settle by completing the row-typed field census of ITEM-219.

### ITEM-221

`R0519` decodes packed class 1 and low-five-bit row, then `R0520`
constructs `R0969(shape, material, row)`. It stores row at +0x0c and
calls initializer `R0887`, which binds the Weapons entry and calls
fill `R0856`. Parameter 11 becomes byte +0x50 at `L04086`; stored
-1 instead writes 1 at `L04087`. Shape/material factors do not scale it.

There are two examined text arms. `R1033` emits base tag 38 only with
sutableFor bit 0 and +0x50 above 1; `R0964` formats that byte under
stats[38] at `L05000`. The castSpell arm for a non-class-14 packed item
reconstructs the item at `L16696` and formats +0x50 under main[123] at
`L16552..L16697`, with no zero test there. It does not use the local
Spell's +9 byte. Staff and Shaman Staff therefore supply 5 and 4 on this
constructed-item path, despite receiving no base tag 38. This closes the
factory-source limit of ITEM-211; TEXT-131's class-14 arm remains separate.

**Confidence.** High for the static source chain, sentinel and two gates:
the factory, constructor and fill are read, and the formatter branch target
is verified inside its prior full listing. Medium for the player's final
text because ITEM-211/ITEM-154's stream receiver and other painters remain
outside the read population. A reconstructed value need not equal an
archived or modified live Weapon's range byte.

**Unknown.** Full receiver/painter behavior. Settle by tracing those paths,
or by a separately authorized original hover observation for a spell staff
and a fighter weapon with both base range and castSpell information.

### ITEM-222

`R0681` reads the Weapons u32 count at `L16698`, resizes through
`L16699`, and dispatches rows 1 through count-1. `L16700` returns
collection+8; `R0487` subtracts one. `L08026` computes
collection.data + row*0x3c without checking the count. Shipped count 28
and 27 serialized rows are DAT-WEAPCELLS-023, not program constants.

`R0666` searches names backwards down to row 1 and returns 0 on failure.
The name constructor reports invalid weapon and abandons fill on 0
(ITEM-NAMEPARSE-040). `R0887` checks material <=15 and row<count;
it does not exclude row 0 or check Shape against five. Packed codes use
material bits 12..15, class bits 8..11, Shape bits 5..7 and row bits 0..4.
Packing `R0667` does not mask every operand to those field widths
(ITEM-PICT-050), so extending the table does not extend that code format.

Weapon `R1639` LOAD reads archived Token+0x0c and binds through
`R0926` to Weapons at `L16701`. It does not rebuild that identity from
the separately archived packed +0x40, and it has no local row-bound or
material-mask test. Shape/Material bytes are archived separately by
`R0949` (ITEM-SAVE-014). Only SAV-1088's static helper clauses are used;
its old empty-rem clause is excluded by amended ITEM-WEAR-056.

**Confidence.** High for the named loader, helpers and local branches,
bounded to their bodies. The pointer arithmetic is not a missing-row
fallback; it supplies an unchecked address.

**Unknown.** All behavior following invalid rows or inconsistent archived
codes, including callbacks and later uses. Settle by tracing the complete
LOAD-to-first-use closure for a specific invalid key; no runtime fault is
predicted solely from this local read.

### ITEM-223

The identity joins on the examined paths are:

| Consumer | Routine and key | Missing-key behavior established |
|---|---|---|
| Pictures | R0667 and R0886: packed material/class/Shape/row; seven-digit inventory and equipment leaf | Diagnostic/open and selected icon error branch: ITEM-225. Full figure-layer result Unknown |
| Hero class and animation | R0551: heropicture[row-1], optional shield suffix, then drawn units.reg class | Unmatched name retains class 1. Getter R0668 has no file-local bound; row 27 reads into the next text table (ANIM-107/108) |
| Combat swing sound | R0573: drawn class -> units.reg Sound[0] -> buffer slot | Zero sound id or null buffer returns without requesting sound (ANIM-105) |
| Shop speech | L09858: first eligible effect tag, else book value, else packed class and low-five-bit row plus variant 1..3 | Missing-file audible result Unknown (ITEM-SOUND-183/184) |
| Physical projectile | R0603: drawn class record +0xd4 -> projectile+0x20 | Missing target returns without a shot. Missing class/projectile resource behavior Unknown |
| Shop candidate list | R1713 -> R1714 -> R0963: collection rows, Shape, material masks and price | Mask-clear candidate is skipped; no external per-weapon stock list is established (SHOP-118) |
| SAV | R1639: archived row byte; packed code and Shape/Material also stored | Unchecked local row rebinding: ITEM-222 |
| Scripts | R0433/R0262 -> R0519/R2057/R1522: low word of compiled item field | Search miss returns null; checks 12/17 give false, check 16 gives 255. Creation's unknown-class code returns null; invalid row behavior remains ITEM-222 |

**Confidence.** High for the named key arithmetic and observed branches,
using native windows and the cited ROM1 claims. Hero animation and sound
are class-mediated, not proof of a separate table keyed directly by every
Weapons row. No complete resource-dependency graph is claimed.

**Unknown.** Missing class, animation, projectile or equipment-layer nodes,
missing speech playback and additional tables keyed by the row. Settle each
by following its exact loader, lookup, request and consumer error path;
no single absent key is a global resource fallback test.

### ITEM-224

`L13570` selects a row and tests its five masks for any nonzero word;
an all-zero row retries. It selects a Shape until that mask is nonzero,
then retries material until the corresponding bit is set (`L16702`).
There is no retry cap in this body; an empty eligible population has no
local exit. `L09853`'s Weapon branch passes Weapons at `L16703`.

`R0963` walks all candidate rows/materials and skips a clear mask bit
at `L03298`, before price and suitability filtering (DAT-MATMASK-020,
SHOP-118). In contrast, the examined direct-code constructor `R0969`,
initializer `R0887`, fill `R0856` and Weapon archive `R1639` do
not themselves test row masks. Their bounds/lookup behavior is ITEM-222.
The icon open path keys by the packed code rather than reading a row mask.

**Confidence.** High for the two positive mask checks. Medium for composed
acceptance on direct creation/LOAD/drawing: these are local negative reads,
not complete callback or whole-image validation proofs. A clear mask bit
does not itself select a replacement material on the named direct path.

**Unknown.** Whether another reachable helper validates or changes a
particular mask-clear item before use. Settle by tracing all reachable
callbacks for that shape/material/row through creation or LOAD and drawing.

### ITEM-225

`R0886` builds the picture leaf from the packed code (ITEM-PICT-049).
Diagnostic `R0965` opens graphics/inventory/<leaf>.16a through
`R0535`; on failure it returns 1 (`L04661`), with no replacement
leaf. The -trace-only message boundary remains ITEM-PICT-049.

On the selected inventory load branch `L16704..L16705`, constructor
`R1771` reaches sprite loader `R0753`. Failed open at `L16706`
takes `L03528..L03529`: it constructs an error message, calls
`R0517` (application virtual slot +0x94), then `R0754`.
That helper calls `L12238` and transfers to `L16707`. No alternate
picture is selected in this observed branch. Generic archive read-open
miss returns zero at `L16708`; diagnostic failure and sprite failure
are distinct callers of that result.

**Confidence.** High for the local paths and return polarity: named
instruction anchors, the open's failure branch and the actual sprite
constructor call. This is not a runtime observation of termination.

**Unknown.** The full outcome through the application message virtual,
`L12238`, and `L16707`'s signal/termination callees; other icon loaders
and worn figure-layer failure paths. Settle by reading those reachable
dispatch/callee bodies and their installed bindings. A separately authorized
original observation could settle the visible outcome; none was run here.

## Weapon row parameters without a live reader

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-231 | Among all 190 element-accessor calls and 72 inline-pattern hits (none a parameter-array access) in `.text`, no live routine reads Weapons parameters 0, 1, 4, 10 or 16; absence beyond that population is Medium. | High / Medium | ✔ promoted | [EXP-0616](../experiments/EXP-0616-weapon-params/) |
| ITEM-232 | The only routine indexing those Weapons cells, the `Data_updated.lst` export `R2309`, is unreachable: its entry jumps to the epilogue, and its two callers never execute or have no reference. | High | ✔ promoted | [EXP-0616](../experiments/EXP-0616-weapon-params/) |

### ITEM-231

Population, on the single EN/RU `rom.exe` image (SHA-256 `942e9b72...`):

- every rel32 call to the row parameter-array accessors: 182 to operator[]
  `R0476` (the only caller of `L09150`) and 8 to GetAt `R0752`;
  190 sites in 64 functions, each owner fixed by its row getter, vtable
  slot or object field;
- every direct `[x+0xc]` load followed by a dereference, with a base other
  than the frame (48 hits), and every inline `+8`/`+4` array-object access
  (24 hits). Neither scan finds a parameter-array access: all 72 hits (48 + 24)
  are unrelated code.

Of the 74 accessor sites whose index is 0, 1, 4, 10, 16 or not a constant,
only the 7 in `R2309` index a Weapons row (ITEM-232). The other 67 belong
to Magic, Spells, Units, Humans, Buildings, MagicItems, text-section records,
the CSV parsers (DAT-CSVCELL-028), Armors `R0890` (parameters 4 and 10;
ITEM-ARMSLOT-031, ITEM-ARMFILL-032) and Shields `R0888` (parameter 10).
`R0890` and `R0888` are in no vtable. They are reached by direct
calls from Armor and Shield construction code (`L16866`, `L16867` and
`L16868`, `L16869`), while the Weapon fill `R0856` is called from
`L16870`, so those reads are not shared with Weapons. Weapon vtable
`L16871` also overrides the Armor and Shield price (`+0x48`), equip
(`+0x34`) and descriptor (`+0x50`) slots. The GetAt callers are stream-cursor
methods whose cursor is built only for Units (`L16872`) and Humans
(`L16873`). The 72 inline-pattern hits are vtable loads, rectangle arithmetic,
`hostent`, text, sprite and CRT/MFC code; none is a parameter-array access.

The preregistered Census C (every reference to the group-C collections
`L04591`, `L04589`, `L04593`, every row getter call and every stored row
pointer) was replaced by the inline `+8`/`+4` scan above and not run as
registered. Preregistered step 4 (further element accessors of the array at
row+8, added to Census A) was not run; SetAt-like, GetData-like and the const
`operator[]` methods are not searched.

Data.bin LOAD `L08399`/`L08400` moves every cell without a decision.
The shipped values are in DAT-WEAPCELLS-023.

**Confidence.** High for the classification of every accessor site and
inline hit. Medium for absence across the image: computed or indirect calls, a
pointer kept across a call, string-table driven access, other array-class
methods, MFC whole-array copies and an inline access shape outside the two
scans are not covered, and no Ghidra data-flow census was run.

**Unknown.** A reader through a computed or indirect call, a pointer kept
across a call, string-table driven access, another array-class method or an
unscanned access shape.
Settle with a Ghidra data-flow query over every load from a group-C row's
`pData`. The behaviour of a modded value other than -1 or 0 in these cells
is not observed; an authorized original run with a modified Data.bin
settles it.

### ITEM-232

`R2309` writes `Data_updated.lst`. Its dead body loops every parameter
of the Armors, Shields, Weapons, Units and Humans rows, and an Armors x
Materials table of parameters 0..3 against the material doubles at
`+0x28..+0x40`.

- The only control transfer in `R2309..L16874` is `L16875 jmp
  L16876`, the epilogue.
- No decoded operand outside the routine's own branches names an address
  in `L16874..L16876`. The one dword in any section that falls in the
  range, `.text:L16877`, is the interior of a call's rel32 operand.
- Caller `L16878` in `R0679` sits behind `xor ecx,ecx; test ecx,ecx;
  je`, so the call never executes. Caller `L16879` is in `R1470`,
  which has no rel32 reference and no dword reference in any section.

**Confidence.** High. The jump, the constant-zero branch and the reference
counts are each one decoded fact; even a call through `R1470` reaches
only the jump to the epilogue.

## One elemental pair on the actor: who writes it last, and what rebuilds it

Evidence is a static read of committed listings of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`, identical on the EN and RU installs) under `experiments/EXP-0649-rom1-magic-five/evidence/nav/`; no process was run. The actor's modifier block is the block `HERO-MOD-016` names: live word `+0xa6`, modifier `+0xe6`, base `+0x114`. The elemental base, spread and kind sit live at `+0xb9`, `+0xba`, `+0xbb` and as modifier at `+0xf9`, `+0xfa`, `+0xfb`. `ITEM-EFFSYM-148` already lists keys 44..48 as assignments and `ITEM-161` lists the removal clear; this section adds what follows from them when two writers meet.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-253 | Keys 44..48 and the weapon element share one pair and one kind: each arm assigns kind 1..5 to `actor+0xfb`, effect `+0x40` to `+0xf9` and `+0x41` to `+0xfa`, reading no old byte, so a later item overwrites all three. | High | ✔ promoted (branch candidate) | [EXP-0649](../experiments/EXP-0649-rom1-magic-five/) |
| ITEM-254 | `Weapon::Equip` `R0850` assigns `+0xf9..+0xfb` from the weapon's `+0x65..+0x67` for classes below 10, zeroing an earlier item's element; classes 11 and 12 add and set kind 1 or 2; class 10 and above 12 store nothing. | High | ✔ promoted (branch candidate) | [EXP-0649](../experiments/EXP-0649-rom1-magic-five/) |
| ITEM-255 | Human mission-entry and tavern-hire construction for a matched `Humans` row (`ITEM-203`) equips weapon, shield, armor 2..9, so armor keys 44..48 override the weapon's element; recompute does not re-walk items; load restores the block. | High / Medium | ✔ promoted (branch candidate) | [EXP-0649](../experiments/EXP-0649-rom1-magic-five/) |

### ITEM-253

The table at `L04018` is indexed by the effect's kind byte `+0x3c` (`evidence/nav/p1/efftab.txt`); its slots for keys 44..48 are `L17748`, `L17749`, `L17750`, `L17751`, `L17752`. Each arm (`evidence/nav/p2/arms44_48.txt`) does the same four steps with its own kind number:

- `mov byte [actor+0xfb], k` with k = 1, 2, 3, 4, 5 (`L17753` for key 44);
- `mov [actor+0xf9]` from the effect byte `+0x40` (`L17754..L17755`);
- `mov [actor+0xfa]` from the effect byte `+0x41` (`L17756..L17757`);
- `or ch, 2` on the dword `+0x150`, which sets bit 9 (`L17758..L17759`), then a jump to the shared tail `L04870`, which calls `vt+0x50` (`L06977`), the recompute `R0280`.

No arm reads the old bytes or tests the old kind. A second item of any of keys 44..48 therefore replaces the first item's pair and kind whole, also when the two keys differ: the kind of the second wins even if its base is zero. The default arm prints an error string (`L17760`, `L17761`). Removal (`ITEM-EFFSYM-148`, `ITEM-161`) is not read again.

**Confidence.** High: the five arms, their stores and the tail are decoded whole.

**Amends.** None. `ITEM-EFFSYM-148` states the assignment; this claim adds the overwrite across items and the bit and the tail.

### ITEM-254

`Weapon::Equip` (`evidence/nav/p4/weaponequip.txt`, `R0850`) compares the weapon's class dword with 10 at `L17762`.

- Class 11 (`L17763`): `+0xf9 += weapon+0x60` and `+0xfa += weapon+0x61` (`L17764..L17765`), then `+0xfb = 1` (`L17766`).
- Class 12 (`L17767`): the same two adds, then `+0xfb = 2` (`L17768`).
- Class 10 and classes above 12 reach `L17769` with no store to the three bytes; `L17769` then copies the word `+0xa8` into `+0xe6` and clears `+0xb6`.
- Classes below 10 (`L17770`): `+0xf4 += weapon+0x60`, `+0xf5 += weapon+0x61`, `+0xfe += word weapon+0x6a`, then three plain stores: `+0xf9 = weapon+0x65` (`L13278..L17771`), `+0xfa = weapon+0x66`, `+0xfb = weapon+0x67` (`L13280..L17772`).
- The call of the walker `R0855` is the last call of the body (`L17773`), after these stores.

So the class-11 and class-12 arms add to a pair another item may have set, and the below-10 arm replaces it, also with zeros. The writes agree with `ITEM-WEAPCOL-021` and the `Weapon::Equip` arms of the weapon-row claims; the weapon is the only equip method read here.

**Confidence.** High: the paths are read whole. The walker is read only as a call target in this window.

**Amends.** None.

### ITEM-255

- Order. `ITEM-HUMEQ-030` and `ITEM-203` give the order of Human mission-entry and tavern-hire construction for a matched `Humans` row: weapon in cell 0, shield in cell 1, armor in cells 2..9, each through the equip method of its class. The six equip and remove methods are the only rel32 callers of the walkers `R0855` and `R0854`, and no loop over the worn slots calls a walker (`evidence/nav/p1/cwalk.txt`). With `ITEM-253` and `ITEM-254`, the last equip call that writes the pair decides it: an armor of keys 44..48 equipped after the weapon replaces the weapon's own element, and a weapon of class below 10 equipped later in play replaces an armor's.
- Load. A saved hero restores its modifier block from the file and is not re-equipped (`ITEM-204`), so the loaded pair and kind are the saved bytes.
- Recompute. `R0280` (`vt+0x50`) builds the live defence block from the stats and stores zero to live `+0xb8`, `+0xb9`, `+0xba` (`evidence/nav/p5/derive0.txt`, `L17774..L17775`), then folds the modifier block at `L03969` (`evidence/nav/p1/fold.txt`, `R0846`): live `+0xb9` and `+0xba` receive the modifier bytes added and live `+0xbb` is assigned the modifier kind. The Human derive window (`evidence/nav/p4/derivehuman.txt`) contains no call of an equip method or a walker.

**Confidence.** High for the arms, the zeroing and the fold. The construction order is the grade of `ITEM-HUMEQ-030` (High / Medium); the writes are High. Medium for the absence of any other re-walk: the caller census is a rel32 and aligned-dword scan, so a call through a register is outside it, and the recompute body was read in windows.

**Unknown.** This read does not count how many shipped heroes or Humans-row units wear two items that both write the pair, so how often the order matters in play is open. Settle with the original: put one hero in a mission `Humans` row with a weapon of one element and an armor with a key from 44..48 of another kind, and compare the elemental kind and damage of its blow after construction and after taking the armor off.

**Amends.** None.

## Order and gold of a dead unit's sack

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in the windows of `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/` and in committed listings of earlier experiments. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-256 | When the container survives the suppression of `ITEM-DEATH-012`, death appends shield, weapon and worn cells 1..12 after the carried items or merges each into the first equal stack; an existing sack gains only these and the rolled gold. | High / Medium | ● active (amended) | [EXP-0651](../experiments/EXP-0651-rom1-fidelity-batch4/) |

### ITEM-256

Listings `evidence/nav/p1/q7-container-add-R0929.txt`, `q7-armour-drop-R0981.txt`, `q7-sack-make-R0871.txt`, `q7-sack-place-R0944.txt`, `evidence/nav/p2/q7-container-add-b-L17888.txt`, `q7-sack-ctor-R1008.txt`, `q7-sack-merge-R0472.txt`, `q7-sack-drain-R0450.txt`; EXP-0385 `evidence/teardown-R0208-body.txt`.

- Order. The teardown `R0208` adds to the actor's container `+0x7c`, which already holds the carried items: the shield `+0x78`, the weapon `+0x74` when its parameter 15 is non-zero, then `vt+0x44` (`R0981` on the humanoid classes) for worn cells i = 1..12 at `+0x198+4i` (`ITEM-DEATH-012`). Each item goes through `vt+0x40` and then `R0929`.
- Insertion. `R0929` calls `R0930(container+0x1c, item)`. A stackable item (`vt+0x50`) merges into the first held stackable item with the same code (`R0885`): count `+0x42` adds, flags `+8` OR, load `+0x20` grows by weight times count, and the incoming item is deleted. Otherwise the item is inserted at index `+0x1c`: appended (`L16157`) when the index is at least the count, else placed before that position (`L16565`). The constructor sets `+0x1c` to 10000 (`ITEM-CONT-004`).
- Sack. After the suppression of `ITEM-DEATH-012`, and only when the container is non-empty or gold is non-zero, `R0871` calls `R0944(cell, container, gold)`, which calls `R0472`. With no sack on the cell, a new 0x44-byte sack adopts the container itself (`R1008` stores it at `+0x40`), so the order above is the sack's order. With a sack on the cell, `R0450` removes the head item of the dead unit's container (`R0095(0,1)`) and adds it to the sack's container through `R0929` until none is left, then deletes the empty container. In both branches the sack's gold `+0x3c` grows by `gold`.
- Gold. `gold` is the teardown's local: 0, or the template draw for type above 0x40 (`ALM-OWNGOLD-341`). The teardown passes no other gold, and it creates no rolled item.

**Confidence.** High for the order, the merge, the two sack branches and the gold addition, read as instructions. Medium for tail insertion in play: a pick-up or equip arm rewrites `+0x1c` before its own add (`ITEM-CONT-004`), and whether a lower value can remain at death was not traced.

**Amends.** None. Scope: `ITEM-DEATH-012` (the suppression and the build condition apply first).

**Unknown.** Settle with the original: a hero carrying a stack of potions and an unstacked ring, wearing a shield, weapon and armour, dies on a cell that already holds a sack with gold; open the sack and record the item order and the gold.

**Amended.** By `UNIT-362`: an equip from pack cell i, or a pickup with index i, leaves the insert index at i, and no reset was found (Medium), so the pieces added at death can go in reverse before that cell instead of at the tail.

**Amended.** By `ITEM-387`: for a unit the map made the place at death is 10000, so the tail insertion holds for it. A lower place comes only from a player's own command or
from a loaded save (Medium: a census).

## A well's potion on the Human and Unit receivers

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in the windows of `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/` and in committed listings of earlier experiments. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-257 | A well spends its charge before any test of the drinker; Human and Unit receivers apply and destroy the potion when their health is above 0, even with nothing to gain, and keep it in the inventory only at health <= 0. | High / Medium | ● active | [EXP-0651](../experiments/EXP-0651-rom1-fidelity-batch4/) |

### ITEM-257

Listings `evidence/nav/p2/q10-base-use-R0931.txt`, `q10-unit-give-R0976.txt`, `q10-human-use-R0933.txt`, `q10-human-give-R0975.txt`, `q10-item-use-R0935.txt`; vtable slots `evidence/nav/p1/q10-unit-vt-38-L17889.txt`, `q10-human-vt-38-L17890.txt`, `q10-vt448-38-L17891.txt`; EXP-0325 `evidence/actor15-slice.txt`.

- Well. The action-15 arm finds the structure at the actor's Position; with selector `+0x40` 15 (Potion Big Healing) or 16 (Potion Big Mana) and a positive charge word `+0x42`, it decrements the charge, notifies, builds the potion (`R2076`) and calls the actor's `vt+0x3c(item)`. It tests no stat, class or need before the decrement (`UNIT-STRUCTUSE-091`).
- Human receiver. The vtables `L00003` and `L00002` hold `R0933` at `+0x38` and `R0975` at `+0x3c`. `R0975` calls `vt+0x38`, which calls the item's `vt+0x38(actor)` on both arms of a class test (`R0214` against `L04584`); a non-null result is added to container `+0x7c` (`R0929`).
- Unit receiver. The vtable `L00001` holds `R0931` at `+0x38` and `R0976` at `+0x3c`. `R0976` calls the item's `vt+0x38(actor)`, adds a non-null result to `+0x7c`, then calls the actor's `vt+0x54`.
- Item use `R0935`. With actor health at or below 0 it returns the item itself, which the receiver adds to its inventory. Otherwise it sets mode bit 8 on each Effect whose mode byte is 0, applies each Effect through its `vt+0x3c(actor)`, calls the actor's `vt+0x54`, deletes the item and returns 0 (`ITEM-USE-113`).
- Cannot benefit. The charge is spent and the potion destroyed for a receiver at full health or mana or without mana; the applied Effect is capped at the maximum and leaves no gain (`MAGIC-CONSUME-142`).

**Confidence.** High for the arm order, both receiver classes and the item use, read as instructions; that the built potion's `vt+0x38` is `R0935` is `ITEM-USE-113`'s read. Medium for the effect of Potion Big Mana on a receiver without mana: the cap value of such a receiver was not read.

**Amends.** None.

**Unknown.** Settle with the original: send a hero at full health to a healing well and a fighter to a mana well; record the well's charge, the receiver's health and mana and its inventory before and after.

## Sack pickup destination and refusal

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-246 | The client builds pickup order `0x21` only from a map click under the `pickup` cursor, with the hovered cell and, as `cmd+0x0e`, the low word of the selected unit's pack scroll base `+0xdc`. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0632](../experiments/EXP-0632-sack-pickup/) |
| ITEM-247 | Six of the seven calls of the session `0x22` builder push the held item's origin code as source; the seventh sits in a wrapper with no caller in these scans. The code is -1, 1, 2, 4 or shelf + 5 on the paths read, never 3. | High / Medium | ● active (branch candidate) | [EXP-0632](../experiments/EXP-0632-sack-pickup/) |
| ITEM-248 | A pickup by order `0x21` sets the hero's insertion index to `cmd+0x0e` and leaves it set; each unit merges into the first equal stackable stack, else goes before the element at that index, else to the tail; no body on the path refuses. | High / Medium | ✔ promoted (branch candidate) | [EXP-0632](../experiments/EXP-0632-sack-pickup/) |
| ITEM-249 | One pickup moves every item of the sack, one unit at a time from its head; a stack arrives whole, non-merging items end in reverse sack order when the index is below the count at the start, and the sack is destroyed. | High / Medium | ✔ promoted (branch candidate) | [EXP-0632](../experiments/EXP-0632-sack-pickup/) |
| ITEM-250 | Order `0x21` with no sack at the cell sets no action and sends nothing; its text shows in phase 3 only, not in a campaign (Medium). A walk or fight under way goes on (Medium). If a blocked route is told to the player is Unknown. | High / Medium / Unknown | ✔ promoted (amended, branch candidate) | [EXP-0632](../experiments/EXP-0632-sack-pickup/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |

### ITEM-246

Population: EN `rom.exe` and RU `ROM.EXE`, one image (SHA-256 `942e9b72...`).

- The `[reg+9]` opcode stores of `0x21` and `0x22` over `L08454..L06029`
  are two of 51 immediate hits: `L17187` in `R2088` (order `0x21`)
  and `L00720` in `R0238` (session `0x22`). The census sees
  immediate stores only; it does not see a store of the opcode from a
  register. A control scan in the confidence review report of EXP-0632 (the
  report is its source; it is not in this evidence) found over the same range
  57 `byte [reg+9]` stores, 8 of them from a register (`L17188`, `L17189`,
  `L17190`, `L17191`, `L17192`, `L17193`, `L17194`, `L17195`). It
  read five: three copy byte `+5` of a received record into `+9`, `L17191`
  zeroes fields of another structure and `L17194` is a record copy
  constructor; none is a builder with an opcode parameter. It did not read
  `L17192`, `L17193` and `L17195` beyond their addresses.
- `R2088(col, row)` fills the static record `L00621`: `+0x0a = col`,
  `+0x0c = row`, `+0x12 = 0`. For each object of the view map `view+0x9b8`
  (`AI-SELECT-065`) whose `+0x7c` is non-zero it stores the word `[obj+0xdc]`
  at `+0x0e` (`L17196`..`L17197`) and appends the object's id. It then
  enqueues (`R0217`) and calls `vt+0x7c` of the object `R2089` returns
  (`L17198`), the order reply (`VIDEO-070`).
- Its one `rel32` caller is `L17199` in the map-click handler
  (`AI-CLICK-050`), on the arm where the cursor is the `pickup` handle
  `[L01669]+4`; it passes the hovered cell `view+0x994`, `view+0x998`. The
  builder's address occurs as no dword in `.text` or `.rdata`.
- `+0xdc` is the pack scroll base: the grid bind `L09915` (slot `+0x94` of
  six grid vtables) stores `member+0xc8` as the grid's list (`+0x84`) and
  `member+0xdc` as its base pointer (`+0x90`); `R1272` clamps the base into
  `0..count-cols*rows`; `SHOP-110` and `SHOP-111` read and step it. The
  drawable constructor stores 0 at `L17200`.
- Inference: `cmd+0x0e` is the index of the first pack cell the unit's strip
  shows, 0 until the player scrolls that pack. The "0 until scrolled" part
  comes from the constructor store (`L17200`) and the steps of `SHOP-111`;
  no scrolled value was read. With several selected objects each overwrites
  `+0x0e`, so the last in the map walk supplies it.

**Confidence.** High for the builder, its single caller, the stored word and
the bind and clamp routines: each is an instruction or a scan with the
population named. Medium that a unit drawable's `+0xdc` holds only the scroll
base: the `.text` displacement census has 42 register-based stores to `+0xdc`,
8 of them classified (constructor, copy, view, actor modifier, map loader),
and 34 were not tied to an object class.

**Unknown.** A call through a computed pointer, or a command from a network
peer, that builds order `0x21` elsewhere. Settle with an original run: a host
session with a second client; perform each pack gesture and a map click and
record the opcode, source and destination of every `0x21` and `0x22` command
that reaches the dispatcher `R0061` (static alternative: enumerate the
indirect calls whose target can be `R2088` or `R0238`). The walk order
of `view+0x9b8` when several objects are selected. Settle with an original
run: select two heroes with different pack scrolls, pick up a sack and read
which scroll base the item used.

**Amended.** By `ITEM-342`: in an EN run with two Humans selected a click on a Sack read opcode 22 in the static record
with `+0x12` 770 and no pickup or insert row, not `0x21`; the one-scroll states fit the inference above.

### ITEM-247

- `R0238(src, srcIndex, dst, dstIndex, qty)` writes them to `+0x0c`,
  `+0x0e`, `+0x0d`, `+0x10`, `+0x12`. It has seven `rel32` callers and no dword
  reference in `.text` or `.rdata`. Six (`L17201`, `L00211`, `L17202`,
  `L17203`, `L17204`, `L17205`) push `session+0x3d4` as source. Five of
  them also push `session+0x3d0` as source index; `L17205` pushes a stack
  local as source index (`L17206` loads `[esp+0x18]`). `L17201` passes 3 as
  the destination with the packed cell `(row<<8)|col`, a drop on the map. The
  seventh, `L17207`, is inside `R0241` and takes its source from the
  wrapper's parameter; `R0241` has no `rel32` caller and no dword reference
  in `.text`, `.rdata` or the raw `.data` (the review report of this
  experiment also found none for the two builders and `R0241` in `.data`).
  "Live" in this card means "has a caller in these scans": a computed call of
  the wrapper `R0241` is not excluded.
- `session+0x3d4` has four stores: the setter `R0331` (its four callers
  pass `session+0x3d4` itself or a grid's `vt+0xa8`), the clear to -1
  (`L17208`), the grid pick (`L09864`, grid `vt+0xa8`) and the
  equipment-slot pick (`L09866`, panel `vt+0x80` = `R1782`, which returns
  1).
- The six vtables whose slot `+0x94` is the bind `L09915` (`L17209`,
  `L06494`, `L09925`, `L09867`, `L09923`, `L09938`) return -1, 2, -1,
  `[[this+0x20ac]+0x132] + 5`, 2 and 4 from slot `+0xa8`.
- So the server's source-3 arm (`ITEM-CMD-007`) and its refusal
  `"Invalid pickup order - no sack there."` are not reached from these client
  paths, and the client's pickup order is `0x21` (`ITEM-246`). The privileged
  text command `#pickup all` (`MENU-108`) reaches the same transfer `R0448`
  from `L17210` and was not read here.

**Confidence.** High for the seven call sites, the source pushed by the six
callers outside the wrapper and the four stores. Medium that the origin code is
never 3: the grid classes were found by
their bind slot, and a grid class with another bind, or a panel other than the
equipment panel reaching `L09866`, is outside the population.

**Unknown.** A session command built without `R0238`, for example by a
network peer, and a computed call of the wrapper `R0241`. Settle with an
original run: a host session with a second client; perform each pack gesture
and a map click and record the opcode, source and destination of every `0x21`
and `0x22` command that reaches the dispatcher `R0061` (static alternative:
enumerate the indirect calls whose target can be `R0238` or `R0241`).
Whether `#pickup all` is reachable from a campaign chat line. Settle by typing
it in a campaign and in a host session.

### ITEM-248

- Order `0x21` stores the word `cmd+0x0e`, zero-extended, at
  `[actor+0x7c]+0x1c` (`L17211`..`L17212`) before the walk
  (`ITEM-PICK-016`). Session source 3 stores the sign-extended `cmd+0x10`
  there instead (`L08615`..`L04608`).
- The drain `R0450` adds each unit through `R0929`, which reads `+0x1c`
  on every call and passes it to `R0930(index, item)`.
- `R0930`: when the incoming item and an element with an equal code both
  pass `vt+0x50`, the first such element in list order takes the count
  (`ITEM-GRANTLINE-215`); the index is not used. Otherwise, when the index is
  at least `GetCount` it appends (`L16157`); else it steps `GetNext` index
  times from the head and calls `L16565`, which links the item before that
  node (`L17213`..`L17214`). The item then sits at position `index`
  counted from 0, and the elements from there on move one place back.
- Neither `R0929` nor `R0930` stores `+0x1c`, and the pickup
  `R0448` does not restore it, so later adds to that pack use the same
  index until another writer changes it. The field is saved with the
  container (`SAV-670`, `SAV-671`).
- `#pickup all` (`MENU-108`) calls the same routine `R0448` from `L17210`
  without storing the index, so each sack pours at the index the pack already
  holds.
- The pack is a list with no empty cells and no capacity refusal was found on
  the path (`ITEM-CONT-004`, Medium): there is no first free slot and an
  occupied slot shifts its element back. After the drain the pickup calls
  `R0451` (`L17215`), which the confidence review of this experiment
  reports as updating `actor+0x90` from the pack load; its body is not in this
  evidence.

**Confidence.** High for the insertion rule and the index stores: every branch
named is an instruction in `R0930` or a list primitive read whole, and the
index comes from the two stores above. Medium that nothing refuses and that no
pack is full, as `ITEM-CONT-004` grades it. Bodies read: the order arm
(`L04633`..`L17216`), the tick arm head (`L00009`..`L17217`),
`R0448`, `R0929`, `R0930`, `R0450`, `R0095` and the list
primitives; none tests a count or a load limit. Bodies not read: `R0451`,
`R0449`, `L17218`, `R0059`, the split `vt+0x40`, the tick's state
dispatch before `L00009`, `R0010` beyond the seven stores of
`ITEM-PICK-016` and the dispatcher prologue (`AI-CMD-033`); a caller that
tests the load before calling is the blind spot.

**Unknown.** The effect of `R0451` on the pickup. Settle with an original
run: pick up a sack with a heavy load into a pack already heavy, and record the
pack after the pickup and the hero's speed and load display.

### ITEM-249

- `R0448` credits `sack+0x3c` when positive, stamps `+0x08 = 1` on every
  item (`ITEM-PICK-009`), then `R0450(actor+0x7c, sack+0x40)` calls
  `R0095(source, 0, 1)` until it returns 0: each call takes one unit of the
  head element, splitting it through `vt+0x40` while its count is above 1 and
  unlinking it at 1 (`ITEM-STACK-003`).
- Each unit goes through `ITEM-248`'s rule. The first unit of a stackable
  stack merges into an equal pack stack if one exists, else lands at the
  index; the rest of that stack merge into the first equal stack in list
  order, so the stack arrives whole.
- Items that do not merge are each inserted at the same index. While the index
  is below the count, each goes before the previous one, so they end in
  reverse of their sack order, starting at the index. An index at or above the
  count appends; the first item into an empty pack appends whatever the index
  is, and with index 0 the next goes before it. With an index at or above the
  count at the start, the first items append until the count passes the index
  and the rest go before the item at the index. After order `0x21` the index
  is the clamped scroll base (`ITEM-246`, Medium), below the count whenever the
  pack is non-empty, so the reverse order holds there. After `#pickup all`
  (`MENU-108`) the index is whatever the pack already holds, and a stale index
  at or above the count gives the mixed order.
- Nothing remains: the drain empties and deletes the sack's container, then
  the pickup nulls `sack+0x40`, deletes the sack and projects with mask
  `0xa08000` (`SAV-POSTLOAD-223`).

**Confidence.** High for the take order, the split and the deletion. Medium
for the reverse order as a play outcome: it follows from the insert rule for
non-merging items with the index below the count, and no original run or SAV
pair was compared.

**Unknown.** The order of a sack's container as the player could know it,
since a sack on the map shows no list. Settle with an original run: drop two
distinct items in order into one sack cell, pick the sack up with the pack
unscrolled and a non-empty pack, and read the pack order.

### ITEM-250

- Order `0x21` with no sack at the cell (`R0955` returns 0; a click on
  a cell without static bit `0x20` is refused, `SAV-1097`) builds the
  `TEXT-137` text, passes it to `R1347` and returns: no `R0010`, so the
  refusal starts no walk, and no store into the pack. The dispatcher's exit `L08617` only restores the
  frame and sends nothing.
- `R1347` -> `R2275` copies the text and posts it as message `0x471` to
  the main window `[L06446]` (stored once, `L09312`) through the import at
  `L03535`. Bounded negative: the confidence review's scan of `.text` for
  an immediate `0x471` found one, at `L17219` (in `w03`), and found no
  `.rdata` or `.data` dword equal to `0x471`; no other path that draws a
  refusal was found in that population, and a message sent with a computed id
  is not excluded.
- The frame's switch sends `0x471` (byte index `0x35`) to `L17220`, which
  returns unless `frame+0x6bc == 3`. In phase 3 it posts the text grey
  `L03668` for 30 000 ms on the message line (`MISSION-MSGPOST-058`). The
  code tests only `== 3`. Phase 3 is the host console panel (`MENU-112`);
  phase 2 as the campaign is a name from `SESS-PHASE-002` (Medium for the
  names). The stores of 3 and of 2 were not read as the campaign and host
  start flows. With those names, a campaign player sees no line (Medium).
- The reply `vt+0x7c` (`VIDEO-070`) is played by the client builder after
  enqueueing, before the server reads the order, so it is attempted for a
  refused pickup too; `VIDEO-070` puts it behind a 3000 ms stamp shared with
  every voice, so it can be refused.
- The prologue that rebuilds the group for every order (`AI-CMD-033`) runs
  before the arm; it moves the unit to a new group and touches no action.
  A walk or fight under way goes on (Medium, `AI-1018`, `AI-1223`).
- With the sack gone and no candidate in reach, the pickup ends without a
  transfer and without text; with a candidate the actor attacks (`AI-645`).
  The tick arm's no-sack branch (`L16207` `JE L17217`, then `L02936`; `w14`)
  shows no
  text. No capacity refusal was found on the path (`ITEM-248`). When
  `[L00004]` is 0 the arm does nothing.

**Confidence.** High for the refusal arm, the frame arm and its table entry, and the reply's place in the builder. Medium for the phase names, taken from `SESS-PHASE-002` and `MENU-112`, for "no line in the campaign", and for the walk or fight that goes on (`AI-1018`, `AI-1223`). Unknown for the unreachable cell.

**Unknown.** Whether a route that fails after an accepted order is told to the player: the route routines `R0037` and `R0178` were not read for it.

**Amended.** EXP-0808 Q6. A miss exits before the pick-up setter, so the current action stays. A hit clears actor `+0x54` and sets `+0x50` to 2 before any search for a way. The new group of the order is made before the test (`AI-1223`) and touches no action (`AI-1018`).

## Pack drag and map stock by unit id (EXP-0667)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-269 | A pack-to-pack move (command 0x22, codes 2 and 2) takes the item at the source index, then inserts it at the destination index counted in the list after the removal; between them items shift by one toward the gap, and a merge comes first. | High / Medium | ● active (amended) | [EXP-0667](../experiments/EXP-0667-rom1-goods-inns/) |
| ITEM-270 | The map stock routine keys its actor table by `actor+0x08` and stores each registry actor over the earlier one, so a repeated scenario id selects the last actor in the registry's head-to-tail order; the earlier ones get no goods from it. | High / Medium | ● active | [EXP-0667](../experiments/EXP-0667-rom1-goods-inns/) |
| ITEM-271 | The client sends as destination index the place the item takes in its own pack list, from which the held item is already removed: the cell under the pointer plus the scroll base, or the end of the list past the last item. | High / Medium | ● active (amended) | [EXP-0667](../experiments/EXP-0667-rom1-goods-inns/) |

### ITEM-269

Listings EXP-0667 `evidence/p1/listings/arm-L04618-multi.txt` (256 instructions, ends before the arm's last) and `evidence/p4/listings/arm-L18857-multi.txt`.

- Source 2: `L18858` compares the source byte `cmd+0x0c` with 2 and `jne` skips the arm; the arm calls `R0095(index = signed word cmd+0x0e, quantity = byte cmd+0x12)` on `[actor+0x7c]` (`L07775`). A zero result ends the command (`L18859`, `jne L18860`).
- Destination 2: `L18861` compares `cmd+0x0d` with 2; the arm calls `R0930(index = signed word cmd+0x10, item)` on the same container (`L08235`), then `R0451` and the mask `0xa08000`.
- So the removal precedes the insertion, and the destination index counts the list without the moved item. With the whole item moved from position `i` to index `j` of that list (`ITEM-248`): for `j > i` the items `i+1..j` move one place toward the head; for `j < i` the items `j..i-1` move one place toward the tail; `j` at or past the count puts the item last; all other items keep their place. A move to the same index leaves the order.
- A merge comes first: an equal stackable element takes the count and the moved item vanishes from its own place (`ITEM-248`), whatever the index.
- When the count exceeds the requested quantity, `R0095` splits a part off and the rest stays at its place (`ITEM-WHOLE-128`).

**Confidence.** High for the order and the operands of the two calls. Medium for the item order seen after a mouse drag: the client code that fills `cmd+0x10` from the cell under the cursor (`L00211`, `L17205`) is read in `ITEM-271` (mission grid; the shop grid's hit test stays unread), where the index counts the list without the held item.

**Amends.** None.

**Amended.** `ITEM-271` reads the client's index: it counts the list without the held item, so no correction is applied for a move toward the tail.

**Unknown.** Settle with the original: with five different items, drag the first onto the third cell, then the fifth onto the first cell; record the five items after each drop.

### ITEM-270

Listings EXP-0610 `evidence/probe-en/listings/alm-item-builder.txt` (`L02213..L16930`), EXP-0644 `evidence/listings/n1-windows.txt` (`R0968`) and EXP-0667 `evidence/p1/listings/w-R1335-none.txt` (the iterator start `R0028`).

- The loop starts at `R0028`, whose call `L08089` gives the first node and `R1334` the element, and steps by `R0029`. For each actor it calls `R0968(&actor->+0x08)` and stores the actor at the returned address (`L02214`).
- `R0968` returns the same value slot for a key that is already present (`L18862`, `jne L18863`, `L18864`); the new store overwrites the pointer. The later actor wins.
- Every type-8 record whose owner dword `+0x3c` is nonzero looks its owner up once (`L04681`) and stocks that one actor (`ITEM-OWNED-028`). No second match is tried and the earlier actors are not visited.
- `UNIT-BIND-131` states the same duplicate rule (the later actor wins) for the script binder's map, through the same helper `R0968`. The registry walk is head to tail and its insert appends at the tail (`MOVE-TICK-013`, High), so the last of the two placed units inserted into the registry receives the goods of both.

**Confidence.** High for the overwrite and the single lookup. Medium for "last placed": the key compare `L17587` and the order of the two insertions at load are taken from published claims, and no shipped map with a repeated id was searched.

**Amends.** None. `ITEM-OWNED-028` states the table; this card adds the result for a repeated key.

**Unknown.** Settle with the original: load a map with two units of one unit id and one owned type-8 record for it; kill both and compare the sacks.

### ITEM-271

Listings EXP-0573 `evidence/listing-R1271-base-take-pick-drop.txt` (`R1271`, `R1264`, `R0242`), EXP-0667 `evidence/p9/listings/w-L18865.txt`, `w-R1783.txt`, `w-L18866.txt`, `evidence/p10/listings/w-L18867.txt`; slots of the pack grid vtable `L06494` from EXP-0533 `evidence/initial/pack-vtable.tsv`.

- Pick `R1264` stores the picked element's index at `session+0x3d0` and takes the element through `vt+0x84` = `R1271`. When the count left is not greater than 0 the take removes the element from the client's list (`L18868..L18869`); otherwise it lowers the count and the element stays. It looks the element up by identity, or by equal word `+6`, equal dword `+0x18` and bit 0x20 of byte `+8` clear on both, first match.
- Hit test `vt+0x88` = `L18867`: with `m` = ((dword `[L00618]` - 240) mod 80) / 2, index = (x - m - 32) / 80 truncated, plus the scroll base `[this+0x90]`. An index not less than the list's count gives -1. Left of the first cell it gives the base; right of the last visible cell, the last index of the page when that is below the count, else the cell formula. With a negative second argument, left of the first cell and right of the last give -1.
- Button up `L18866` passes that index to `vt+0xa4` = `R0242` when something is held (`campaign+0x3cc` nonzero). The drop calls `vt+0x78` = `L18865`, which sets dword `+0x18` of the element to 2 and calls `R1783(element, index)`. Its result is the destination index of command 0x22 (`L18870..L00211`).
- `R1783` walks the list from index 0. An equal element (the same three tests) takes the count, the held element is deleted and the result is that element's index. Else, for `0 <= index < count`, the element is inserted before the one at `index` and the result is `index`. Else, when the last element's word `+6` is 0xffff, it is inserted before that last element and the result is the new count - 2. Else it is appended and the result is the new count - 1.
- With the server's order (`ITEM-269`), an item dropped on a cell holds that cell's index afterwards: of A B C D E, A dropped on the third cell gives B C A D E, E dropped on the first gives E A B C D, and a drop past the last item puts it last.

**Confidence.** High for the five bodies read whole and the operands. Medium for the order after a drag in play: the client list is taken to equal the server's order before the pick, and the redraw after the server's mask is not read. Medium for the shop's pack grid, whose `vt+0x78` `L18871` reaches the same insert but whose hit test `L18872` calls a slot that is not read.

**Amends.** `ITEM-269` (the client's index).

**Unknown.** Settle with the original: the drags of `ITEM-269`, in the mission and in the shop.

**Amended.** By `INV-016`: the shop pack grid's hit test `R1734` walks the rects at `this+0x20c4` and does not use the mission strip formula (read whole); the order after two drags in the shop stays Medium.

## Item entry of the long network character file

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-281 | A long network character file's item entry is the compact item record without the count: picture word, flags, attribute count, length L, L bytes of attributes (tag 1 with a dword, other tags a byte); the count reads back as 1. | High / Medium | ● active | [EXP-0674](../experiments/EXP-0674-rom1-mp-character/) |

### ITEM-281

- Inputs: `evidence/n9/listings/w-L17917.txt`, `w-L19202.txt`, `w-R1026.txt`,
  `evidence/n9/callers.tsv`; the reader windows `evidence/n2/listings/w-R0592-0.txt` and
  `w-R0592-1.txt`.
- The writer `L17917` (one direct caller, `L19294` in the file writer `R2314`) writes 5
  bytes from slot `+0x6` through file `vt+0x40` (`L19295..L19296`), then slot byte `+0xa`
  bytes from the pointer at slot `+0xc` (`L19297..L19298`).
- The reader `L19202` (one direct caller, `L19299` in `R0592`) frees the old block when
  byte `+0xa` is nonzero (`test` at `L19300`, `je` at `L19301`), reads 5 bytes into slot `+0x6` through `vt+0x3c`, allocates byte `+0xa`
  bytes, stores the pointer at `+0xc` and reads them (`L19302..L19303`).
- The file reader builds each slot by `new(0x24)` and `R1026` (`L19293..L19304`), which
  stores the slot vptr `L04317` (`HERO-APPEAR-054`), `+0x10 = 1`, `+0x1c = +0x20 = -1` and zeros
  (`R1026..L19305`). Slot `+0x10`, the stack count, is not in the entry, so it reads back
  as 1.
- Entry fields, by the slot mapping of the `0x76` arm (`HERO-APPEAR-048`):

  | entry | slot | compact record | meaning |
  |---|---|---|---|
  | `+0` | `+0x6` | `+0` | picture word, `item+0x40` (`HERO-APPEAR-049` fields) |
  | `+2` | `+0x8` | `+4` | flags: `0x80` `item+0x14` nonzero, `0x40` pickup pending (`SAV-1114`), `0x20` effects shown (`ITEM-STARFLAG-096`), `0x10` a kind-41 effect (`ITEM-152`) |
  | `+3` | `+0x9` | `+5` | attribute count (`ITEM-PRICETAG-144`) |
  | `+4` | `+0xa` | `+6` | stream length L in bytes |
  | `+5` | `+0xc` block | `+7` | L bytes of the element's attribute stream: a tag byte and a dword for tag 1 (price, `ITEM-PRICETAG-144`), a tag byte and a byte for the Armor, Shield, Weapon, marker and Effect attributes (`ITEM-152`, `ITEM-155`) |

- An entry follows each nonzero dword of the twelve slot dwords (`HERO-247`); slot k is
  equipment slot k + 1: `actor+0x74`, `actor+0x78`, then `actor+0x198 + 4 × slot` for slots 3
  to 12 (`HERO-APPEAR-047`).

**Confidence.** High for the sequence of pushed sizes and addresses, the reader matching the
writer and the count reset, as instruction reads of the two bodies and the constructor; Medium
that the file slots `+0x40`, `+0x3c` (and `R2316` for the rest of the file) write and read
the pushed number of bytes: the callees are unread and are taken from their argument shape, as in `HERO-213`. Callers: one
direct rel32 call site each in a linear decode of the EN image (554 587 instructions,
`evidence/n9/callers.tsv`); references through a stored address and register-indirect calls were
not searched, so another caller is not excluded (Medium). Medium for the meanings: they follow
the `0x76` arm's copy into the slot; a slot filled by the bare-word `0x9c` message was not
traced, and its bytes `+0x8..+0xc` may stay as constructed. Medium for the price wording of the
stream.

**Builds on.** `ITEM-PRICETAG-144` reads the element's stream as a tag byte, then a dword for tag
1 and one byte for any other tag, counted by the byte at `+0x09`; `ITEM-152` and `ITEM-155` name
the other attributes.

**Unknown.** A native witness. A run of the EN original that hosts a map, joins, wears a weapon,
a shield and one armour piece, leaves, and keeps the long `game*.chr` outside the repository
settles the entries against this table. Whether a worn item's stream carries tag 1: the writer of
a worn-slot record `R0883` was not read for it here.

**Amends.** `HERO-213`: row 13's records are these entries. `HERO-APPEAR-054`: besides the two
message arms, the file reader `R0592` replaces the twelve slots (`L19200..L19204`), and
`R1026` is the second of the two element constructors `ITEM-PRICETAG-144` names; it is
called from 10 direct sites (`evidence/n9/callers.tsv`), the file reader `L19304` being one.

## Item count in a city save (EXP-0676)

Composed from published claims; no window of this experiment is read for it. Evidence: the cards cited.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-286 | The SAV Item arm R0949 writes the live u16 count item+0x42 with no clamp; merge R0930 sums counts and a split leaves both parts' counts, so any stack above 1 is saved as that count. | High / Medium | ● active | [EXP-0676](../experiments/EXP-0676-rom1-city-save-orders/) |

### ITEM-286

- Field. The count is `item+0x42` (u16, constructor value 1: `ITEM-STACK-003`, `ITEM-MAGROW-177`). The Item serializer `R0949` writes the Token head, the Effect list, then `u16 +0x40`, `u16 +0x42`, `u8 +0x44`, `u8 +0x45`, `u8 +0x46`, `u16 +0x48`, `u16 +0x4a`, `u8 +0x47` (`ITEM-SAVE-014`, High). The count is the second u16 of the tail; `+0x40` is a different word (`ITEM-193`). A town SAVE transfers the container tails in their stored order (`SAV-CITYSTORE-516`); `ITEM-SAVE-014` names no test or clamp of `+0x42` before the store.
- Values above 1. The container merge `R0930` writes destination count = old destination count + incoming count at `L04882` and deletes the incoming Item (`ITEM-MERGE-129`). Taking `qty` from a stack of `n > qty` leaves `n - qty` in the source and sets the detached Item's count to `qty` (`L04600..L04601`, `ITEM-STACK-003`); `n <= qty` moves the whole Item (`ITEM-WHOLE-128`). A merge needs both Items stackable (`vt+0x50`: `item+0x44 == 3` or an empty Effect list) and equal codes (`ITEM-STACK-003`). A merge leaves a count of at least 2; writers of `item+0x42` other than merge and split (use, consumption) were not searched.
- Town reach. The shop and inventory move is command `0x22` with a quantity (`SHOP-TRAY-025`); a bought stack enters the pack through the same insert that merges into the first equal stackable stack (`ITEM-248`, `ITEM-249`).

**Confidence.** High for the stored field and its source: the serializer order and the merge and split arithmetic are High in the cited claims. Medium that a town save in play holds a count above 1: the composition runs through the shop move, the insert and the merge, each read separately, and no original save with a stack was compared here.

**Unknown.** The behaviour for a count that wraps past 65535 (the merge's store width is not stated by `ITEM-MERGE-129`). Settle with the original: buy three Potions of one kind in a town shop, save in the town and read the Item tail's second u16 (expected 3).

**Amends.** None. **Extends.** `ITEM-SAVE-014`, `ITEM-STACK-003`, `ITEM-MERGE-129`, `ITEM-WHOLE-128`, `ITEM-MAGROW-177`, `ITEM-193`, `SHOP-TRAY-025`, `ITEM-248`, `ITEM-249`, `SAV-CITYSTORE-516`.

## Sack registration on a cell (EXP-0683)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-295 | A Sack is registered on its cell by `R0938`, which stores the Sack pointer at cell-record payload `+0x10`, not by `R0458`. A new Sack takes its runtime id from the bitmap; mission-start and play Sacks share one path. | High / Medium | ● active | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |

### ITEM-295

Listings `w03-R0938.txt`, `w04-R0472.txt`, `w05-R1008.txt` of `evidence/n22/` and `w01-R0942.txt`, `w02-L20311.txt`, `w03-R0941.txt` of `evidence/n23/` under `experiments/EXP-0683-rom1-sav-sim/`. Instrument: capstone linear decode of the EN `rom.exe`; no Ghidra project.

- The only caller of `R0938` in a rel32 sweep of `.text` is `R0942` (`L20312`, `callers.tsv`; an indirect call is outside the sweep), the sack manager's insert (`SAV-SACKCALLER-593` reads the callers `R0942` and `R0472`), called by `R0472` at `L20313` after the sack is built. `R0472` looks the cell up first (`R0446`, `L12419`): an existing Sack takes the incoming container and gold (`L04885`, `ITEM-GROUNDMOVE-130`); otherwise it builds `R2063` (no container) or `R1008` (container supplied, `L04607` stores it at `+0x40`).
- The complete local branches of `R0938` (Dynamic bit 0 refusal, existing record, missing record, refetch-failure edge, no direct write of Position) are read by `SAV-SACKENTRY-590` (High / Unknown); the listing here agrees. `R0938` takes the Sack as its stack argument. When the cell's plane byte (`+0x20000`) has bit 0 set it returns 0 (`L20314`, `L20315`). With an existing record it copies the record to the scratch and, only if payload `+0x10` is 0, stores the Sack pointer there (`L07983`..`L07984`); with a new record it creates the node and stores the pointer at `+0x10` (`L18465`), then runs the recompute `R0453` and returns 1 (`L07174`, `L20316`). A nonzero `+0x10` returns 0, and `R0942` then deletes the Sack through its virtual destructor (`L20317`).
- The slot value is therefore a pointer to the Sack object. Slots `+4` and `+8` are the unit slots (`TERRAIN-315`) and `R0458` is not on this path.
- The Sack constructor tail `R0941` zeroes gold at `+0x3c`, stores the id returned by `R0936` at `+0x04` (`L04623`..`L20318`) and calls `R0290` with the results of the Position getters `R0299` and `R0300` when `R0040` is zero (body not read; the registration in `R0938` does not write Position, `SAV-SACKENTRY-590`).
- Identity in a SAVE: the Token head's `+0x0c` word is the actor's runtime id (`SAV-ID-015`, High / Medium; the lowest-free-bit bitmap is `MOVE-ID-016`, High, shared by non-ticking placeables as well), so a play-time Sack carries the lowest free bit of the bitmap at its creation. A Sack built at mission start from the `.alm` (`R0461`, call `L02084`, `ITEM-SPAWN-026`) reaches the same `R0472`, so the same constructor and allocation run; only the value differs, by the order in which the bits were taken. The corpus saves of `SAV-ID-015` hold ground Sacks at ids 55..58 after units 20..54.
- After LOAD the record's Sack pointers are repaired by the all-cell pass (`SAV-CELLLOAD-112`).

**Confidence.** High for the stores and branches listed. Medium for the serialized identity: `SAV-ID-015` was not re-read at the Sack Serialize body here, and the caller of `R0472` at `L02084` was read only through `ITEM-SPAWN-026`.

**Unknown.** Settle with the original: drop a Sack in play, save, and compare the head id word with a mission-start Sack's.

**Amends.** None. **Extends.** `ITEM-SACK-010`, `ITEM-SACK-011`, `ITEM-GROUNDMOVE-130`, `TERR-CELLREC-146`, `SAV-ID-015`, `SAV-SACKENTRY-590`, `SAV-SACKCALLER-593`, `MOVE-ID-016`.

## The pickup line and the weapon caption rows (EXP-0683)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-296 | The pickup line's name slot `[ebp-0x4b8]` goes to lookup `L04792` and is read as `%s`; no other instruction with that displacement lies in `R0509..L20319`. The slot's value after a miss is Unknown (body unread). | Medium / Unknown | ● active (amended) | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |
| ITEM-297 | In one sack pickup `R0448` sends the gold message `0x67` before it flags the items and sends the pack record; the gold line therefore precedes the item lines in queue order (Medium). | Medium | ● active | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |
| ITEM-298 | For a weapon with effect kind 41, spell id 11: rows 118 and 124 print only for a nonzero damage byte and duration word, row 123 from the range byte; no rows 182..187 caption (inferred from the accessor id sets). | Medium | ● active | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |

### ITEM-296

Listings `w01-L04823.txt` of `experiments/EXP-0683-rom1-sav-sim/evidence/n25/`; sweep `dispany.tsv` of `evidence/n26b/`. Instrument: capstone linear decode of the EN `rom.exe`; no Ghidra project.

- The lookup `L04952` is `call L04792` with `ecx = L04790`, arguments the item code word `+6` and the address `[ebp-0x4b8]` (`L20320`..`L04952`). Its result is not tested: the next instruction loads the quantity (`L04953`). What `L04792` writes through its output pointer on a miss is Unknown: its body (`L20321`) was not read here and no older claim reads it; a registry entry is a finding aid, not evidence.
- The pushes at `L20322` (count form) and `L04959` (single form) read `[ebp-0x4b8]` as the `%s` argument of the name. A displacement sweep for `-0x4b8` over `R0509..L20319` finds exactly three instructions touching it, `L20320`, `L20322`, `L04959`. No store to the slot exists in the zone before the lookup. The sweep is for the exact displacement `-0x4b8`; a partial write at a neighbouring displacement or a block store is not covered. The zone is not the routine: `R0509` is 7,327 instructions and reaches past `L20319` (`ITEM-NAMEMISS-039`).
- If the lookup leaves the slot unwritten on a miss, a code absent from the name map prints the slot's stale stack value in the line `"%s %s"` or `"%s %s (%s %d %s)"` with string 85. Whether the lookup leaves it unwritten is Unknown, and with it what the slot holds (a name pushed by an earlier pickup, a text pointer or garbage).
- `ITEM-NAMEMISS-039` (Medium) reads the lookup sites differently: an element whose code is absent from the map is dropped from the inventory, not shown under a fallback name; whether an item code reaches this pickup line with a missing name is not decided here.

**Confidence.** Medium for the first sentence of the row (the three sites and the absent store inside the zone). Unknown for the miss behaviour until `L20321` and `L04792` are read. Whether any shipped item code is missing from the map was not measured.

**Unknown.** Settle with the original: pick up an item whose code is absent from `L04790` and read the posted line.

**Amends.** `ITEM-PICKTEXT-145` (its Unknown on the missing code is narrowed: the slot is read without a test and the miss value is Unknown). **Extends.** `ITEM-NAMEMISS-039`.

**Amended.** By `ITEM-356`: `L04792` and `L20321` are read whole; on a miss the lookup returns 0 and stores nothing through its output pointer, so the slot keeps its value from before the call. What that value is stays Unknown.

### ITEM-297

Listings `w02-R0448.txt` and `w03-R0449.txt` of `evidence/n25/`. Older claims: `ITEM-PICKTEXT-145`, `ITEM-GROUNDMOVE-130`, `ANIM-113`.

- `R0448` (the sack pickup, `ret 4`): when sack gold `[sack+0x3c]` is positive it calls `R0449(gold, 0)` (`L20323`..`L04966`). `R0449` adds the amount to `Player+0x38` and calls `R0623` with code `0x67`, the total and the flag (`L20324`..`L20325`); `R0623` stores the request at `L02444` and runs the driver pass `R0217` (registry entry).
- Then, only after that call, it walks the Sack's items and stores `1` at each item's `+0x8` (`L04886`), drains the Sack's container into the pack through `R0450` (`L20326`..`L20327`), calls `R0451`, and calls `R0059(…, 0xa08000)` for the actor (`L20328`..`L12990`), the serializer that sends the pack record.
- The pickup line is posted from the display record's bit `0x40` (`ITEM-PICKTEXT-145`), the gold line from the arm of `0x67`. The two flag-0 gold callers of `R0449` named by `ITEM-PICKTEXT-145` for this case are `L04966` (this routine) and `L04971` (after the `"Gold"` compare); the other three unnegated flag-0 sites (`L04973`, `L04974`, `L04975`) were not read.

**Confidence.** High for the order of the sends in `R0448`. Medium for the client order: that the driver delivers records to the client queue in send order, and that the display pass posts lines in record order, are taken from `ANIM-113` and `ITEM-PICKTEXT-145`; `R0217` and `R0059` were not read here.

**Unknown.** Settle with the original: pick up a sack with gold and two items and read the message line's order.

**Amends.** `ITEM-PICKTEXT-145` (its Unknown on the order of the gold and item lines). **Extends.** `ITEM-GROUNDMOVE-130`, `ANIM-113`.

### ITEM-298

Older claims `ITEM-211`, `ITEM-152`, `TEXT-081`, `TEXT-129`, `TEXT-130`, `TEXT-131`; no new window.

- The Weapon's description stream carries `(41, spell id)` followed by `(50, power)` (`ITEM-152`, `ITEM-211`); the formatter `R0964` builds a local Spell from the tag-41 byte, fills it at the tag-50 byte and appends damage `main[118]`, range `main[123]`, duration `main[124]` and one caption (`ITEM-211`, `TEXT-129`). Damage is gated by spell byte `+0xf`, the range is the Weapon's byte `+0x50` printed without a zero test, duration by a nonzero word (`TEXT-129`, `TEXT-131`).
- The captions `main[182..187]` come from six accessors keyed by spell id: 24, 7, 28 for 182; 5, 16, 10, 22 for 183; 12, 17 for 184; 23 for 185; 14 for 186; 27 for 187 (`TEXT-081`, the item formatter calls six of the seven at `L11160`..`L11161`). Id 11 is in none.
- The text of the rows (RU): `main[118]`, `main[123]`, `main[124]` and the Spells row 11 values were not read in this experiment; `TEXT-130` gives a positive damage base for id 11, and the duration word's state is Unknown.

**Confidence.** Medium: composed from `ITEM-211` and `TEXT-129`; `TEXT-081` leaves unread what the item formatter shows for spell ids outside the book, so the absence of a caption for id 11 is an inference from the accessors' id sets, not a read of `L11160..L11161`. `TEXT-130` reports a positive damage base for id 11 in the selected Spells populations, so the damage line for id 11 depends on the filled byte `+0xf`; the duration word and the RU strings stay Unknown (`TEXT-HOVERTEXT-052`). The assumption that kind 41's operand is the spell id (`ITEM-211`) is theirs.

**Unknown.** Settle with a read of Spells row 11 and the RU `main` rows 118, 123, 124, or the original's hover over a weapon with the effect.

**Amends.** None. **Extends.** `ITEM-211`, `TEXT-081` (its Unknown on spell ids outside the book stays: inferred here, not read), `TEXT-129`, `TEXT-130`.

## Shield and a two-handed weapon (EXP-0686)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-309 | Weapons column `2 handed` (definition parameter 14) = 2 decides: equipping such a weapon moves a worn shield to the pack, and equipping a shield moves such a weapon there; neither is refused (Medium). Bows and Crossbow are two-handed. | High / Medium | ● active (branch candidate) | [EXP-0686](../experiments/EXP-0686-rom1-owner14/) |

### ITEM-309

Composed from published bodies, the committed EXP-0288 table `evidence/instructions.tsv` (bodies `shield-equip` and
`weapon-equip`) and the committed EXP-0106 table `evidence/weapon-columns.txt`; no new window. Census in
`evidence/derived/d7-twohanded.tsv`.

- Shield attach `R0849`. When the shield's byte `+0xc` is 0 it shows `"Invalid shield"` and returns
  (`L04709..L20718`). Otherwise it evicts an old shield through that item's `vt+0x3c` (`L20719..L17285`).
  Then, when the weapon slot `actor+0x74` is nonnull (`cmp`, `je L20720` at `L20721`/`L20722`), it reads
  parameter `0xe` of that weapon's definition through `R0476` (`L04712..L20723`) and, when it equals 2
  (`cmp dword ptr [eax], 2`, `jne L20720` at `L20724`/`L20725`), calls the actor's `vt+0x40` with the weapon
  (`L20726`) and passes the returned item to `R0929` on the pack `actor+0x7c` (`L20727`, `L04713`). It then
  stores the shield at `actor+0x78` (`L04708`).
- Weapon attach `R0850`. It reads parameter `0xe` of the new weapon (`L20728..L20729`); when it equals 2
  (`jne L20730` at `L20731`) and the shield slot `actor+0x78` is nonnull (`je L20730` at `L20732`), it calls
  `vt+0x40` with the shield (`L20733`) and passes the return to `R0929` on `actor+0x7c` (`L20734`), then stores
  the weapon at `actor+0x74` (`L04707`). The same pair of arms is `SAV-EQUIPORDER-552`'s opposite-hand eviction and
  `HERO-EQUIP-017`'s two-handed test.
- The column. Parameter `0xe` is the Weapons title `2 handed` (slot i = title i+1, `ITEM-WEAPCOL-021`). The simulation's
  equip path reads parameters 5, 0xc, 0xd and 0xe only and applies no class rule (`ITEM-WEAR-057`); no other
  shield-weapon test is in the two bodies.
- The census, EN = RU: `2 handed` is 2 on 8 of the 27 Weapons rows (Two Handed Sword, War Hammer, Staff, Shaman Staff,
  Two Handed Axe, Short Bow, Long Bow, Crossbow) and -1 on the others. Of the ranged rows (attackType 5 or 11), Short
  Bow, Long Bow and Crossbow are two-handed; Sonic Beam, Flame Thrower and Boulder Thrower are not.
- So a shield is never worn with a bow or a crossbow: the later of the two equips moves the other to the pack. A
  shield can be worn with Sonic Beam, Flame Thrower or Boulder Thrower, and with every one-handed melee row.
- The client. The doll's drop handler refuses a drop into slot 0 or 1 when `member+0x74` is 3, 7 or 8
  (`ITEM-WEAR-057`) and has a two-handed displacement arm between `member+0x15c` and `member+0x160` (`TOWN-350`); what
  `member+0x74` holds and the arm's test are not read here.

**Extends.** `ITEM-248` and `ITEM-CONT-004` (the pack insert `R0929` and `R0930`).

**Confidence.** High for both eviction arms, the parameter and the census (committed instructions and table). Medium
for the pack insert: `R0929` and `R0930` are read whole in `ITEM-248` and `ITEM-CONT-004` (not in this
experiment); no capacity refusal was found (Medium). Medium for the doll: its refusal and displacement tests are not
identified, so whether the doll refuses rather than displaces in some case stays open, and a full pack is not
excluded.

**Unknown.** The run that settles the doll: in the original, a hero wearing a shield drags a Long Bow onto the weapon
slot of the equipment doll; record whether the drop is refused, or the shield goes to the pack.

## Worn elemental damage on removal and on a plain weapon (EXP-0686)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-310 | Worn elemental damage is one modifier triple `+0xf9..+0xfb` that the last writing equip sets whole; no routine re-walks worn items. Taking armour off leaves its element; taking up a class-below-10 weapon replaces it. | High / Medium | ● active (branch candidate) | [EXP-0686](../experiments/EXP-0686-rom1-owner14/) |

### ITEM-310

Composed from published bodies; no new window.

- One triple. Effect keys 44..48 and the weapon element write the same three modifier bytes: base `+0xf9`, spread
  `+0xfa`, kind `+0xfb`. Each key arm assigns all three, reading no old byte (`ITEM-253`). `Weapon::Equip` `R0850`
  assigns them from the weapon's `+0x65..+0x67` for classes below 10, adds base and spread and sets kind 1 or 2 for
  classes 11 and 12, and stores nothing for class 10 or above 12 (`ITEM-254`). Inside `Weapon::Equip` the effect
  walker `R0855` is the last call, after those stores (`ITEM-254`), so the weapon's own key-44..48 Effect, if any,
  overrides its column element.
- Removal. The remove arms of keys 44..48 ignore the multiplier and write the same bytes again, so taking off an armour
  or shield with such a key restores nothing: its element stays (`ITEM-EFFSYM-148`). Weapon removal assigns 0 to all
  three for classes below 10 and subtracts for 11 and 12 (`ITEM-161`), so it also erases an element an armour wrote.
- Recompute. Every effect arm ends in the derive `vt+0x50` (`ITEM-EFFSYM-148`). The derive zeroes the live block and
  folds the modifier bytes: live `+0xb9` and `+0xba` receive them added and live `+0xbb` the kind (`L03969`,
  `R0846`); it calls no equip method and no walker, and the walkers' only rel32 callers are the six equip and remove
  methods (`ITEM-255`). So the live element is always the current modifier triple, and the triple is whatever the last
  writer left.
- Order of combination. There is no sum over items: the triple is assigned, not accumulated, except the class 11 and 12
  weapon arms, which add base and spread to the current pair. At mission entry and tavern hire a matched `Humans` row
  equips the weapon, then the shield, then armour cells 2..9, so an armour key overrides the weapon's element
  (`ITEM-255`). In play the order is the order of the equip and remove events.
- Consequences. Armour off: element unchanged until another writer. A plain weapon of class below 10 taken up: the
  triple becomes that weapon's `+0x65..+0x67`; for a weapon without an element those are taken to be 0, which erases an
  armour's element (the bytes of each shipped weapon are not counted here).

**Confidence.** High for the arms, the removal behaviour and the fold (bodies read whole in the cited claims). Medium
that no other routine re-walks worn items (`ITEM-255`: rel32 and aligned-dword caller census) and for the zero bytes
of a plain weapon.

**Unknown.** The run that settles it: in the original, a hero wears an armour with a key from 44..48 and a plain sword;
read `+0xf9..+0xfb` and the blow's elemental kind after taking the armour off, then after taking a plain dagger up.

## Loot on a cell that refuses a sack (EXP-0686)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-311 | Loot goes only to its one drop cell: a sack there absorbs it, else a new Sack is registered. A cell with dynamic bit 0 refuses it; the Sack is deleted with container and gold (Medium). No other cell is searched in the routes read. | High / Medium | ● active (amended, branch candidate) | [EXP-0686](../experiments/EXP-0686-rom1-owner14/), [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md) |

### ITEM-311

Composed from published bodies and the committed EXP-0651 listings `q7-sack-place-R0944.txt` and
`q7-sack-merge-R0472.txt`, with one new window and one census (`evidence/n4/listings/sackdtor.txt`, the Sack
destructor `L17000` whole; `evidence/n4/callers.tsv`).

- The drop cell. Death gives the sack routine the corpse's own position `actor+0x10` (`ITEM-DEATH-012`, `ITEM-256`);
  the script drop-all does the same through `R0871` (`TRIG-DROPALL-024`). An item drop (`0x22` destination 3) and a
  gold drop (`0x23`) use the clicked cell when both axis differences from the dropper are at most 2, else the
  dropper's own position (`ITEM-DROP-008`). No route computes another cell.
- Merge or create. `R0472` looks the cell up (`L12419`). With a sack there it drains the incoming container into
  it (`R0450` at `L04885`) and adds the gold (`L20735..L02221`). Without one it builds a 0x44-byte Sack at
  that position, adopting the container (`L20736`) or empty (`L20737`), and registers it through `R0942`
  (`L20313`).
- Refusal. The registration `R0938` returns 0 when the cell's dynamic plane has bit 0 set, before any lookup
  (`SAV-SACKENTRY-590`). Dynamic bit 0 blocks ground: the dynamic plane starts as a copy of the static plane (blocking
  terrain and the border) and the recompute adds it with bit 2 for a building or object cell (`TERR-PASS-073`). On 0,
  `R0942` calls the new Sack's `vt+4` with 1 (`L20738..L20317`) and returns 0 (`L20739`); `R0472`
  returns 0 at once (`L20740`), so the gold is not added; `R0944` sends no sack notice (`L20741`).
- What is lost. The Sack destructor (N4) releases the id (`L17021`) and, when `+0x40` holds a container, calls
  `R0943` on it with 1 (`L20742`), the container's deleting call that `ITEM-DEATH-012` names for the NPC case, and
  stores 0 there (`L20743`). So the items of the dropped container are deleted with the Sack, and the gold is never
  stored anywhere. Death then gives the corpse a fresh empty container (`ITEM-DEATH-012`); the gold arm has already
  debited the player (`MENU-094`).
- Routes (census N4, rel32 calls over `.text`): `R0944` is called at `L20744` and `L20745` (the item drop) and
  `L20746` (inside `R0871`); `R0871` at `L04754` (death), `L20747` (script drop-all) and `L20715`; and
  `R0472` at `L20748`, `L20749` (the gold drop), `L02084`, `L20716`, `L20717` and `L20750`. None of
  the routes read tests the return value or retries another cell.
- Population of the negative. No other cell is searched in the routes read (death `R0871`, item drop, gold drop,
  script drop-all) and in `R0472`, `R0944`, `R0938`; the callers `L20715`, `L02084`, `L20716`,
  `L20717` are counted, not read.
- Answer. Search order, radius and tie rule: none in those routes; the only cell is the drop cell. No-place outcome: the items and the
  gold are destroyed, with no message. A refusing cell is one ground cannot enter: a flier dying over blocking terrain
  or a building cell, or a drop clicked onto such a cell within 2.

**Amends.** `ITEM-DROP-008`: its "never refused" holds for the command; on a refusing cell the drop is destroyed.

**Confidence.** High for the cell choice, the merge, the refusal branch, the deletion and the ignored returns
(listed instructions; EN and RU are one image). Medium that `vt+4` of the Sack vtable runs `L17000` (the slot entry
is not read here; `ITEM-SACK-010` names an overridden destructor), and that dynamic bit 0 is set exactly on blocking
terrain, the border and building or object cells (`TERR-PASS-073` names both writer lists incomplete). The routes
through `L20715`, `L02084`, `L20716` and `L20717` are counted, not read.

**Unknown.** The run that settles it: in the original, a Dragon whose kill rolls gold dies over water; record
whether a sack appears on that cell or on any neighbour. Then a hero drops an item onto a water cell within 2 cells
and the pack and the map are read.

**Amended.** `ITEM-315` (EXP-0687, High / Medium): in two gold drags toward Water in the EN original (distance 2 and
1) the purse went into a Sack on the dropper's own cell and the refusal route was not reached. `ITEM-316` (EXP-0687,
High / Medium): four Water cells read dynamic bit 0 set; no item drop was produced by the gestures tried, so the
refusal on Water stays unobserved. By `MENU-321`: "the clicked cell" of a gold drop is the server's reading of the command's cell; the client's two gold senders never put a clicked ground cell there.

**Amended.** By `MENU-438`: the cell of a gold drop is the hero's (dialog), the primary's, or that of a human within 2 cells of the primary (map release). One way was found to make it a cell with bit 0 (Medium: static, not seen).

**Amended.** Run of the EN original, table `golddrop.tsv`, with bit 0 of the dynamic plane byte of the hero's cell
written in memory. 1000 gold released there: the purse was debited (`L18954`), `R0938` took its refusal way
(`L24138`), no sack message was sent and no sack was seen. With the byte put back the same drop made a sack in that
cell. So the gold of a refused drop is lost; seen once, on a cell made to refuse by the write. A cell that refuses by
itself (Water, a building) was not used and stays Unknown.

## A gold drop toward Water and the dynamic byte of Water cells in the original (EXP-0687)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-315 | In the EN original two gold drags from the pack toward a Water cell (distance 2 and 1) put the whole purse into a Sack on the dropper's own cell; the registration succeeded and no refusal ran. | High / Medium | ● active (amended, branch candidate) | [EXP-0687](../experiments/EXP-0687-rom1-runs/) |
| ITEM-316 | Four Water cells of map 10 read dynamic bit 0 set and three land cells read 0; the gestures tried (a staff drag from the portrait, drags of the pack's first cell) emitted no item drop, so an item's refusal on Water was not observed. | High / Medium | ● active (branch candidate) | [EXP-0687](../experiments/EXP-0687-rom1-runs/) |

### ITEM-315

Launches L1 and L2. Setups: the owner save `game0021.sav` (L1; the hero then walked to the shore, means 3) and the
save `game0022.sav` that the original wrote in L1 (L2), each loaded through Load Game (means 1); no poke, no table
change. Derived tables: `evidence/derived/counts.tsv`, `sacks.tsv`.

- The drags. A left-button drag started on the first cell of the pack strip and ended with the pointer on a Water
  cell: two cells east of the hero in L1, the cell `(34,64)` one cell from the hero at `(33,65)` in L2 (read from
  captures, not committed; the cell the client sent was not read). Both times the purse fell from 100 to 0 (captures,
  not committed). `ITEM-DROP-008` (High) sends the drop to the dropper's own cell when either axis difference exceeds
  2, and `AI-PANEL-123` names the inventory-grid transfer and Drop Gold arms; the two were not separated here.
- Counts per drag, as differences of consecutive dumps (`counts.tsv`). `R0472` once from `L20795`, the gold
  drop's call (`ITEM-311`); the registration `R0938` once from `L20796` with a new Sack; the success insert
  `L08163` once from `L20797`. The refusal arm `L20798`, the Sack destructor `L17000`, the container's
  deleting call `R0943` and `R0944` counted 0 during the drags. In all, L1 `counts-final` has `R0938` 2 (keys
  `k1` and `k2`) and `R0944` 1 (from `L20799`, before the first drag; `game0022.sav` holds a Sack at `(31,65)`
  besides the one at `(33,65)`, and a death or script drop as its source is an inference). The zeros run from the
  counter's installation (`counts2-00` in L1, `counts3-00` in L2) to `counts-final` and `counts3-final`; `counts.tsv`
  names the dump of each row and has no time column. They had no positive control other than the positive counts of
  the same routines in the drag.
- The cell. `savfull -chase` of the saves written after each drag (`game0022.sav` in L1, `game0023.sav` in L2) puts a
  Sack on `(33,65)`, the cell the hero stands on, and none on a Water cell.
- Between the drags of L2 the hero left the cell and came back. The Sack destructor counted once from `L20800` and
  `R0943` once from `L20801`, and the purse returned to 100.
- The first stack argument of `R0472` was a stack address, so the cell the client sent was not read.

**Confidence.** High for the outcome of the two drags (purse, counts, saved Sack cells). Medium for the cause: either
the client sent the dropper's own cell (`AI-PANEL-123` reads "current cell" for the Drop Gold modal), or the cell it
sent lay outside the 5x5 window or differs from the cell the capture shows and `ITEM-DROP-008`'s own-cell fallback
applied; the command's cell bytes were not read. The gold landed on the dropper's own cell in both drags; two drags
from one hero position do not show that it always does.

**Amends.** `ITEM-311`: in two gold drags toward Water (distance 2 and 1) the refusal route was not reached.
`ITEM-DROP-008`: its High "a drop lands where asked within 2" did not hold for the two gold drags made (distance 2
and 1); `AI-PANEL-123` names the grid transfer and Drop Gold arms that were not separated.

**Unknown.** The cell bytes of the `0x23` command a gold drag sends. The Drop Gold modal was not used.

**Amended.** By `MENU-321`: the client's release of held gold sends the cell of the selected primary, or of a hero under the pointer within 2 cells, and never the pointed ground cell. That answers the Unknown on the sent cell and is the cause of the landing on the dropper's own cell.

### ITEM-316

Launch L2. Setup: the save `game0022.sav` that the original wrote in L1, loaded through Load Game (means 1).
Derived tables: `evidence/derived/cells.tsv`, `counts.tsv`.

- Dynamic plane. After the load, `deref 1 L04624 <0x20000 + (Y<<8|X)>` (the plane and key of
  `SAV-SACKENTRY-590`) read `(34,63)` 1, `(34,64)` 1, `(35,64)` 0x31 and `(35,65)` 0x31, Water by the `10.alm` class
  grid (navigation) and on the capture; `(34,65)`, `(32,65)` and `(32,64)` 0, land; and `(33,65)` 0x60, the hero's
  cell. Bit 0 is set on all four Water cells and clear on the three land cells.
- Gestures. In L2, between `counts3-00` and `counts3-final`: a drag of the first pack cell with an empty purse (the
  gold cell, not an item) onto Water `(34,64)`; one click on the pack's scroll; one drag onto land `(32,64)` (the
  card's first reading is the first pack cell with an empty purse; the run record, not committed, reads "drag it"
  after the scroll click, so the dragged object is the scroll or the empty cell, not settled from a committed
  record); one drag of the worn
  staff from the side panel's portrait onto `(34,64)`. They counted `R0944`, `R0472` and `R0938` 0 times, and
  the pack strip kept its one item (captures, not committed).
- So the item drop the question names was not produced by these gestures, and the refusal of `R0938` on a Water
  cell was not observed. The population is one worn-staff drag, one scroll click and the drags above; it does not show
  that no gesture drops an item.
- Water identity of the four cells is by the `10.alm` class grid (`tools/terrpass`, navigation) and a capture; the
  class is not in a committed table.
- Older reads of the same cells: the dynamic plane and its bit 0 (`TERR-PASS-051`, `TERR-PASS-053`,
  `TERR-STRUCT-078`, `TERR-PASS-073`); `ITEM-311` names the refusal.

**Confidence.** High for the eight bytes read (one map, one run). Other maps were not read; `TERR-PASS-051` and
`TERR-PASS-073` give the static reading (Medium). The gesture that drops a pack item on the map was not found; why
the scroll did not move was not read.

**Amends.** `ITEM-311`: its Medium on the meaning of dynamic bit 0 now has four Water cells read with the bit set.

**Unknown.** The run `ITEM-311` names: an item dropped onto Water within 2, and a Dragon whose kill rolls gold dying
over water.

## The ground sack's frame for a non-positive value and the backpack sheet's frames (EXP-0691)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-320 | A Sack with `+0x1c` of 0 or below sends frame byte 0 if the x87 control word has the invalid mask set (not observed): log10 leaves infinity or NaN in st0, _ftol stores the integer indefinite (low byte 0), the client keeps 0. | High / Medium | ● active (amended) | [EXP-0691](../experiments/EXP-0691-rom1-magic-move-save/), [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md) |
| ITEM-321 | `backpack/sprites.256` holds six frames, all 32 x 32, whose literal pixels rise with the index (70, 89, 115, 155, 216, 317); frame 5, the clamp maximum, is the largest by that count (Medium that literal pixels are what is drawn). | High / Medium | ● active | [EXP-0691](../experiments/EXP-0691-rom1-magic-move-save/) |

### ITEM-320

Windows of passes `evidence/n8` (`w L20969-multi`, `w L03746-multi`, `w L18474`, `w L20970`, `w L18473-multi`,
`w R0279`, `w L20971-multi`, `w L20972-multi`), `evidence/n9` (`w L20973-multi`, `w L20974-a`, `w L20975-multi`),
`evidence/n10` (`w L20976-multi`) and `evidence/n11` (`w L20977-multi`).

- Producer, Sack arm of `R0562`: `fild dword ptr [edx + 0x1c]` (`L04908`, a signed 32-bit load), the double is
  passed to `L03746` (`L03747`), then `R0279` (`L04909`) and `mov byte ptr [ecx + 0xd], al` (`L04910`).
- `log10` `L03746`. `L20977` returns the exponent field in `eax` with ZF clear for a finite argument and loads it
  (`L20978..L20979`). The caller's control word is saved (`L20980`) and `[L03744]` is loaded when it differs
  from `0x27f` (`L20981..L03751`). With `eax` reloaded from the high dword (`L20982`):
  - zero: exponent field 0 (`L20983`, `L20984`) and both mantissa parts 0 (`L20985..L20986`) reach
    `fstp st(0)`, `fld xword ptr [L20987]`, `mov eax, 2` (`L20988..L20989`);
  - negative: exponent field nonzero and the sign bit set (`L20990`, `L20991`) reach `fstp st(0)`,
    `fld xword ptr [L20992]`, `mov eax, 1` (`L20993..L20994`);
  - both continue at `L20995`: with `[L20996]` nonzero to `L20975`, which only restores the saved word
    (`L20975..L20997`); otherwise `call L18474` (`L20998`) with `edx` 0x1b and the name in `ecx`.
- `L18474` stores `st0` as a double into the descriptor (`fstp qword ptr [ebp - 8]`, `L20999`), calls `L20973`
  with 0x1b, the descriptor and the saved word's address (`L21000..L21001`), loads the double back
  (`L21002`) and reloads the saved word when it is not 0x27f (`L20348..L20349`).
- `L20973` dispatches on the kind through a jump table at `L21003` (`L21004`; the table is not decoded here)
  to arms that pass the pending mask 8, 0x11, 0x12, 4 or 0x10 with the result's address `desc + 0x18` and the saved
  word to `L20974` (`L21005..L21006`). A nonzero return skips the raise `L21007` (`L21008`, `L21009`);
  then `L03753` is called with the saved word under mask 0xffff (`L21010..L21011`), the stub `L21012` and the
  errno setter `L21013` (`L21014`, `L21015`). No instruction of `L20973` stores to `desc + 0x18`. The cells of
  the jump table at `L21003` are not decoded, so which mask kinds 1 (domain) and 2 (singularity) pass is not read;
  `L20974`'s handling of the masks `0x11`, `0x12` and `0x10` is not stated here. The word bits needed are bit 0 for
  mask 8 and bit 2 for mask 4.
- `L20974`: pending bit 8 with bit 0 of the word set calls `L21016(1)` and clears the bit (`L21017..L21018`);
  bit 4 with bit 2 set calls `L21016(4)` and clears it (`L21019..L21020`); neither arm stores through the result
  pointer. The common tail returns 1 when no pending bit is left (`L21021..L21022`). So for a kind whose arm passes
  mask 8 or mask 4, a word with that mask's bit set (bit 0 or bit 2) returns the loaded constant unchanged; that kinds
  1 and 2 map to 8 and 4 is not read.
- `_ftol` `R0279`: saves the word, sets the rounding field to chop (`or ah, 0xc`), `fistp qword ptr [ebp - 0xc]`
  (`L21023`), restores the word and returns the low dword in `eax` (`L21024`) and the high dword in `edx`.
- Client, both arms of case `0x7a` (`L04892..L04893`, `L04894..L04895`): the byte `+0xd` is zero-extended
  (`xor` then `mov al`/`mov dl`), stored as a dword at `CBackPack+0x20`, compared as a signed dword with 5 (`jle`),
  and replaced by 5 when greater. The stored value is 0..5; 0 stays 0; no lower bound is applied.
- Values: per the x87 architecture (outside knowledge, not read from the program), `fistp` of an infinity or NaN is an
  invalid operation; with the invalid mask bit (bit 0) set it stores the integer indefinite, for a qword only bit 63
  set, so `eax` and `al` are 0. A value of 1..9 gives a logarithm in [0, 1) and also 0. So 0, every negative value and
  1..9 all draw frame 0.

**Confidence.** High for each instruction and branch cited. Medium for the constants: that `[L20987]` is negative
infinity and `[L20992]` a quiet NaN comes from `ITEM-137`'s read, not this experiment; any infinity, NaN or finite
value outside the 64-bit range gives the same stored byte. Medium that bit 0 of the word in force at `L04909` is
set: no game-code instruction writes the word; the startup setter merges only the precision field and leaves the other
bits as inherited (`MAGIC-572`, `MISSION-107`); the `0x27f` reloads inside `log10` are restored before `_ftol`; the
inherited word is Unknown, and 2 `fldenv`, 2 `frstor`, most other `fldcw` and 16 of the 20 merge-helper sites are
unread (`MAGIC-572`; `FAME-027`, `MOVE-230`). Medium that the word has the bit the kind's mask needs (below). With bit 0
clear, `L20974`
would leave the bit pending and `L20973` would raise through `L21007` instead. The writers of `[L20996]` were not
decoded; both of its branches leave the constant in `st0`.

**Unknown.** Settle with the original: drop a Sack whose recomputed value is 0 (and, if one can be made, negative),
break at `L04910` and record `eax` and the x87 control word, then the client's `CBackPack+0x20`. Whether a value of
exactly 10, 100, 1000, 10000 or 100000 truncates to its power or one below depends on the `fyl2x` result's last bit
and is not settled here.

**Amends.** `ITEM-138`: its Unknown on the stored byte for a non-positive `Sack+0x1c` is answered (0). `TOWN-595`:
its Unknown on the `_ftol` result is answered here and on the frame sizes by `ITEM-321`. **Extends.** `ITEM-136`,
`ITEM-137`, `MOVE-230`, `FAME-027`, `MISSION-107`, `MAGIC-572`.

**Amended.** `SESS-319`: seen in play for the value -1: byte 0 at `L04910`, no fault.

### ITEM-321

Stage `evidence/b1` (`sackframes` over the EN root; `frames-en.tsv`). Instrument: the container walk and RLE grammar
that `tools/spr256rle` states, re-implemented to print sizes and counts only (the table holds sizes, counts and a
payload hash, no pixel or byte).

- The EN root holds one member `backpack/sprites.256` (`graphics.res`). From offset 1024 the walk finds six frames and a
  4-byte trailer; every frame is 32 x 32 and decodes under the grammar to exactly 32 rows.
- Literal pixels per frame index 0..5: 70, 89, 115, 155, 216, 317. Their bounding boxes: 9 x 12, 10 x 14,
  12 x 17, 14 x 19, 16 x 22, 20 x 27. Both rise strictly with the index.
- So the six frame indices the client stores (0..5, `ITEM-320`, `ITEM-136`) address the six populated frames, and
  by literal-pixel count the sack grows with the index: frame 0 is the smallest and frame 5, the clamp maximum, the
  largest.

**Confidence.** High for the counts (whole payload decoded in both roots). Medium that the literal pixels are what the
painter draws: the painter `R1795` passes the frame index to the sheet's draw slot (`SPR256-077`, `TOWN-595`), and
that slot's decoder is not read here; that the literal-run code draws and the skip codes do not is the grammar
`tools/spr256rle` states.

**Unknown.** Settle with the original: drop sacks of values 5, 50, 500, 5000, 50000 and 500000 and compare the drawn
sizes on screen with frames 0..5.

**Amends.** `TOWN-595` (the frame sizes). **Extends.** `SPR256-077`, `ITEM-136`, `ITEM-138`.

## A blow's element across armour off, a dagger taken up and a save and load (EXP-0693)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-323 | With a fire-key armour worn after a plain sword, a blow carries kind 1 (Fire) and the armour's base and spread; armour off keeps them; a plain dagger sets kind 0 and no elemental part; a save and load keep that state; nothing re-walks. | High / Medium | ● active | [EXP-0693](../experiments/EXP-0693-rom1-combat-remainder/) |

### ITEM-323

Composed from published bodies; no new window.

- The blow's terms. The strike passes the live block `actor+0xa6` (`MAGIC-639`). `R0265` builds the elemental value
  from block `+0x13` and `+0x14` (live `+0xb9`, `+0xba`), base plus a draw over the spread (`MAGIC-453`, `MAGIC-301`),
  dispatches on block `+0x15` (live `+0xbb`): kind 1 reduces it by the target's word `+0xc4` (`prot Fire`) as
  `ftol(v*(100-p)/100 + 0.75)`, negative to 0 (`MAGIC-453`); it is skipped when base plus spread is not above 0, and
  entered only when to-hit plus roll exceeds the target's defence or the physical pair is zero (`MAGIC-455`). The
  physical pair and the second component are separate terms (`MAGIC-455`, `MAGIC-453`).
- The live bytes. The derive zeroes live `+0xb9`, `+0xba` and folds the modifier block: live `+0xb9`, `+0xba` = 0 +
  modifier `+0xf9`, `+0xfa`, live `+0xbb` = modifier `+0xfb` (`ITEM-255`, `SAV-HUMFOLD-446`). Every effect arm and
  `Weapon::Equip` end in that derive (`ITEM-EFFSYM-148`, `ITEM-254`).
- Before any change. A fire-damage armour carries key 44, whose arm assigns kind 1, base = effect `+0x40` and spread =
  effect `+0x41` (`ITEM-253`). Worn after the sword (as mission entry and tavern hire order them, weapon first,
  `ITEM-255`), its triple stands: the blow's elemental part is Fire with the armour's base and spread. Worn before the
  sword in play, the sword's equip (class below 10) assigns the sword's own `+0x65..+0x67` over it (`ITEM-254`), three
  zero bytes for a plain weapon (`ITEM-157`), and the blow has no elemental part.
- Armour off. The remove arm of keys 44..48 writes the same three bytes again (`ITEM-EFFSYM-148`), so the triple and
  the blow's Fire part are unchanged.
- A plain dagger taken up. Removing the sword assigns 0 to the three bytes (class below 10, `ITEM-161`), and the
  dagger's equip assigns its own zero bytes (`ITEM-254`, `ITEM-157`): kind 0, base 0, spread 0, so the elemental part is
  skipped.
- A save and a load. The load restores the modifier object from the file and calls no equip, remove or derive in the
  bodies read (`HERO-170`); the first later derive folds the stored triple (`HERO-171`). The state after the dagger
  (no element) is the state after the load.
- No re-walk. The effect walkers `R0855` and `R0854` have no rel32 or aligned-dword caller but the six equip and
  remove methods, and no loop over the worn slots calls them (`ITEM-255`); none of the four events re-walks the worn
  items.

**Confidence.** The armour-off and plain-dagger statements repeat `ITEM-310` (High / Medium); this card adds the save
and load event and the blow's terms. High for each arm, store and branch in the cited bodies. Medium for the composed
sequence: the no-re-walk clause rests on a rel32 and aligned-dword census (`ITEM-255`), the load clause on `HERO-170` (Medium), and
the fire key of the shipped armour (key 44 with nonzero operand bytes) is not counted here.

**Unknown.** Settle with the original: a hero wearing a key-44 armour put on after a plain sword strikes a target with
known `+0xc4`; save after each of: no change, armour off, plain dagger taken up; load the last save; compare
`+0xf9..+0xfb` and `+0xb9..+0xbb` in each save and the target's health after one blow.

**Extends.** `ITEM-310`, `ITEM-253`, `ITEM-254`, `ITEM-255`, `ITEM-EFFSYM-148`.

## An empty item in an item-cast order, charges-only potions and mana potions

Evidence is a static read of the EN `rom.exe` (SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`; the RU image was not read in this experiment): the windows of `experiments/EXP-0665-rom1-spell-items/evidence/p1/` and `evidence/p3/`, and committed listings of earlier experiments. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-259 | Getter `R2173` returns 0 for a list whose dword `+0xc` is zero; scroll arm `L00038` ends the order for 0 with no restore in its window; the unit staying out of the pack is Medium (`ITEM-USE-113`, `ITEM-WHOLE-128`, `ITEM-250`). | High / Medium | ● active (amended) | [EXP-0665](../experiments/EXP-0665-rom1-spell-items/), [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md) |
| ITEM-260 | Item use `R0935` at health above 0 deletes the potion; a charges-only (mode 4) Effect is applied once through `vt+0x40` by `R0612` and stored nowhere, and a health kind adds to health capped at `+0x96`. | High / Medium | ● active | [EXP-0665](../experiments/EXP-0665-rom1-spell-items/) |
| ITEM-261 | A mana potion drunk from the pack by a fighter with a mana pool is deleted at health above 0; kind 9 adds its operand to `+0x9a` capped at `+0x9c` with no mage gate. | High / Medium | ● active (amended) | [EXP-0665](../experiments/EXP-0665-rom1-spell-items/) |

### ITEM-259

Listings `experiments/EXP-0665-rom1-spell-items/evidence/p1/listings/w-R2173.txt` and `evidence/p3/listings/w-L18681.txt`, `w-L18682.txt` (derived: `evidence/p1/windows.tsv`, `evidence/p3/windows.tsv`); the arm is `experiments/EXP-0545-*/evidence/listings/b17-scroll-arm.txt` (`AI-617`). Composed with `ITEM-USE-113`, `ITEM-WHOLE-128` and `ITEM-250` for the unit taken from the pack and the exit.

- Getter. `R2173` (16 instructions, one window, ends at its return `L18683`) calls `L18681` on its `ecx` (`L18684`), tests the result (`test eax, eax` at `L18685`, `je L18686` at `L18687`). A nonzero result falls to `xor eax, eax` and `jmp L18688` (`L18689`, `L18690`): the return value is 0. A zero result calls `L18682` (`L18691`) and returns the dword it points at (`mov eax, dword ptr [eax]` at `L18692`).
- Test helper. `L18681` (12 instructions): `cmp dword ptr [eax + 0xc], 0` and `sete cl` (`L18693`, `L18694`); it returns 1 when the dword at `+0xc` of the list is zero.
- Address helper. `L18682` (10 instructions): `mov eax, dword ptr [eax + 4]` and `add eax, 8` (`L18695`, `L18696`); it returns the address at offset 8 of the node the list holds at `+4`.
- Arm. The scroll arm passes `item+0x20` (`add ecx, 0x20` at `L18697`) to the getter (`L18698`), stores the result (`L18699`), and `cmp dword ptr [ebp - 0x3c], 0` at `L18700` with `je L18701` at `L18702` reaches `jmp L08617` (`L18701`); a nonnull record whose byte `+0x3c` differs from 0x29 (`cmp edx, 0x29` at `L14737`, `je` at `L18703`) reaches the same exit. The item came from `R0095` at `L18704`; no instruction of the window `L00038..L18705` returns it to the pack. The exit `L08617` lies outside the window and is not read here; `ITEM-250` (High / Medium / Unknown, stated for order `0x21`) reads it as restoring the frame and sending nothing, and `ITEM-USE-113` and `ITEM-WHOLE-128` read `R0095` as removing one unit.

So an item whose list has dword `+0xc` zero gives a null record and the order ends at `L08617`, with no cast started and, by the older readings, the taken unit not returned to the pack (Medium).

**Confidence.** High for the three bodies and the arm's branches: each is read whole in a committed listing. Medium that "the effect list of an item is empty" is the zero case of dword `+0xc`: the list object's field is named only by the helper's compare, and no published claim reads that field as the element count of the item's list. Medium that `[list+4]` holds the first node rather than a sentinel: the node layout is not read. Medium for the callers other than `L00038`: the other call sites of `R2173` are not censused here. Medium that the taken unit is not returned: the window ends at `L18705`, the exit tail `L08617` is read only through `ITEM-250` for another order, and `R0095` is read only through `ITEM-WHOLE-128`.

**Amends.** `AI-617`: its Unknown on the body of `R2173` is read (EN image).

**Amended.** By `ITEM-329`: the Unknown on the exit `L08617` is answered; the exit restores the exception frame and
returns with no call. The unit's absence from the pack stays Medium.

**Unknown.** Settle with the original: order a hero to use, from its pack, an item whose effect list is empty (a hand-built save item); record the pack before and after the order and whether a cast starts.

**Amended.** By `MAGIC-917`: in one EN run a warrior's double click on an effectless scroll did not reach this arm. It sent the wear command 0x22 instead and
used the scroll up; no cast started.

### ITEM-260

Listings `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/p2/q10-item-use-R0935.txt` (`R0935`, read whole) and `experiments/EXP-0594-effect-lifetimes/evidence/generated/attachment.txt` (`R0612`); composed with `ITEM-257`, `ITEM-USE-113`, `MAGIC-309`, `MAGIC-ATTACH-016`, `MAGIC-CONSUME-144` and `ITEM-EFFSYM-148`.

- Item use. `movsx eax, word ptr [edx + 0x94]` and `jg L18706` (`L18707`, `L18708`): at health at or below 0 the routine returns the item (`L18709`). Above 0, each Effect of the list at `item+0x20` has byte `+0x3d` set to 8 only when it is 0 (`L18710..L18711`), so a nonzero mode such as 4 is kept; each goes through `call dword ptr [eax + 0x3c]` (`L18712`); then the actor's `call dword ptr [edx + 0x54]` (`L18679`); then the item is deleted through `call dword ptr [eax + 4]` with `push 1` (`L18713..L18714`) and the routine returns 0.
- Attachment. In `R0612`, `call R0674` at `L18715` and `je L18716` at `L18717` take the untimed branch for an Effect whose charges bit is the only usage bit (`MAGIC-ATTACH-016`); `L18718` calls `dword ptr [edx + 0x40]` and no copy of the Effect is stored.
- Health. The apply reads the signed low word `+0x40`; a health kind (6) adds it to health capped at `+0x96` (`MAGIC-309`, `ITEM-EFFSYM-148`).

So a potion whose only effect uses charges is removed and its health effect applies once.

**Confidence.** High for the item-use branches and the attachment branch (both read whole). Medium that a charges-only Potion Effect is an object whose `vt+0x3c` is `R0612`: the class of the Effect a potion carries is taken from `MAGIC-309` and `MAGIC-CONSUME-144`, not from a read of the item's own list. Medium for the health result of a kind other than 6. The shipped Potion rows read in `MAGIC-CONSUME-142` are modes 0 and 1, so no shipped Potion is read as charges-only; the claim is for an authored Potion Effect of that mode.

**Unknown.** Settle with the original: a hero below full health drinks a potion whose only effect is a health effect in mode 4; record the pack and health.

### ITEM-261

Listing `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/p2/q10-item-use-R0935.txt` (`R0935`); composed with `ITEM-USE-113`, `ITEM-257`, `ITEM-EFFARM-146`, `ITEM-EFFSYM-148`, `MAGIC-316` and `MAGIC-CONSUME-142`. The `ITEM-USE-113` wording "the actor's slot `+0x38`" is kept as that claim states it; in the committed listings both routines call the item's `vt+0x38` with the actor as argument.

- Route. Inventory use (session command `0x22`) reaches the actor's slot `+0x38` (`R0933` on a Human, `R0931` on a Unit), which forwards to `R0935` (`ITEM-USE-113`, `ITEM-257`); at health above 0 the item is deleted (`ITEM-260`).
- Arm. Effect kind 9 adds the operand to the word `+0x9a` and caps it at `+0x9c`; the table row carries no mage test, while kinds 10 and 11 do (`ITEM-EFFARM-146`, `ITEM-EFFSYM-148`).

So a fighter with a mana pool gains mana up to its maximum and loses the potion.

**Confidence.** High for the item fate. Medium for the mana arm and for the absence of a mage test: the arm summary of `ITEM-EFFARM-146` marks kinds 10 and 11 "mage only" and does not mark kind 9 (an absence in a table line, not a read of the arm); it rests on that table and the kind-9 reading of `ITEM-EFFSYM-148` at their grades, and the bodies of the two slot-`+0x38` forwarders are read only through `ITEM-USE-113`. Medium that no other writer of `+0x9a` changes the result (`MAGIC-316`).

**Unknown.** Settle with the original: a fighter with a mana pool below its maximum drinks a mana potion; record the pack and `+0x9a`.

**Amended.** `ITEM-354` reads the kind-9 arm (`L22139..L22140`): the sum is capped at `+0x9c` and the arm holds no class, mage-bit or `vt+0x30` test. The Medium that the arm applies to a potion's Effect (the two slot `+0x38` forwarders, the class of the potion's Effect objects), the Medium for the recompute `vt+0x50`, and the Medium for other writers of `+0x9a` stand.

## Scroll arm exit with an empty or foreign first effect (EXP-0706)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-329 | The exit `L08617` restores the exception frame and returns (`ret 4`) with no call; a scroll whose first effect is null or not kind 0x29 reaches it with the unit taken by `R0095` not returned (Medium: `ITEM-259`, `AI-1222`). | High / Medium | ● active | [EXP-0706](../experiments/EXP-0706-rom1-magic-3/) |

### ITEM-329

Listing `evidence/n2/listings/w-L08617.txt` (`L08617..L00529`, 7 instructions, to `ret 4`). Older claims:
`ITEM-259`, `AI-617`, `ITEM-250`, `AI-1018`, `AI-1222`, `ITEM-WHOLE-128` (`older-claims.tsv`).

- Exit. `mov ecx, [ebp-0xc]`, `mov fs:[0], ecx`, `pop esi`, `pop ebx`, `mov esp, ebp`, `pop ebp`, `ret 4`: it restores
  the exception frame and returns; it calls nothing and stores nothing else.
- Path. The scroll arm takes the item from the pack through `R0095` (`L18704`), passes `item+0x20` to `R2173`
  and jumps to `L08617` when the record is null or its byte `+0x3c` is not 0x29 (`L18700..L18701`, `ITEM-259`,
  `AI-617`). `R0095` unlinks an entry of the requested count or splits it (`AI-1222`, `ITEM-WHOLE-128`).
- So item-cast on a scroll with an empty effect list or a first effect other than kind 41 reaches an exit that calls
  nothing. That the unit taken by `R0095` is then out of the pack and not deleted rests on the older readings
  (`ITEM-259`, `AI-1222`, `ITEM-WHOLE-128`, Medium); this window shows only that the exit calls nothing.

**Confidence.** High for the exit body. Medium for the composed outcome, including "the pack loses that unit" and
"undeleted": the arm is `ITEM-259`'s and `AI-617`'s read, `R0095` is `AI-1222`'s, and an empty list is the zero
case of the list's `+0xc` (`ITEM-259`, Medium).

**Unknown.** Settle with the original: as `ITEM-259`, order a hero to use from the pack a scroll whose effect list is
empty, and compare the pack before and after.

**Amends.** `ITEM-259`: its Unknown on the unread exit `L08617` is answered (the exit calls nothing). **Extends.**
`ITEM-259`, `ITEM-250`, `AI-617`.
## Original Sack drop, death Sack and pickup index runs (EXP-0710)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-341 | EN run: a pack item dragged onto the map made a Sack with a new container at index 10000; a poked monster's death made a Sack at its cell with container index 0. | High / Medium | ● active (amended) | [EXP-0710](../experiments/EXP-0710-rom1-runs-stories/) |
| ITEM-342 | EN run: order `0x21` carried word `+0x0e` 0 with the pack strip unscrolled and 1 after one scroll right; the pack index `+0x1c` took that word and the picked item went to position 0, then 1. | High / Medium | ● active | [EXP-0710](../experiments/EXP-0710-rom1-runs-stories/) |

### ITEM-341

Setup as `SAV-1695` (launch 1) and the save C of that launch loaded from the main menu (launch 2); means 3, drags
from the pack strip to the map. Tables `evidence/derived/l1/sacks.tsv`, `l2/pickup.tsv`, `l1/saves.tsv`.

- Drag. Launch 1: the run-4 Human's staff dragged onto the map; the Sack registered (`R0942`, `R0938`) at cell
  (41, 33) (`sacks.tsv`). Its container (`sack+0x40`) was new: the insert at
  `R0930` passed index 10000 with count 0, and a read gave count 1, index 10000, load 8; the Sack words `+0x3c`
  and `+0x44` were 0. Launch 2: three drags by the run-1 Human each made a new container at index 10000 and a Sack.
- Death. Run 83 (health poked to -1) made a Sack at its cell (18, 11) after the poke. The insert passed index 0
  with count 0 into a container that a read then gave as count 1, index 0, load 3; the Sack word `+0x44` was 16 (its
  meaning was not read). Run 79 (poked to 0) made no Sack (the drop probe and the Sack counts of the saves of this run).
- Files. The saves list 16 Sacks before, 17 after the death and 18 after the drag; the LOAD and resave of each kept
  the count.
- Cell (Medium; read from the run log, no committed table). The Sack stood at the dragging Human's own cell, not at
  the cell under the pointer (about seven cells away in launch 1), and in launch 2 at the run-1 Human's cell.

**Confidence.** High for the values of this run. Medium as a rule: one run on EN; which object the death container
was before the death (the dead unit's own pack or another) was not read.

**Unknown.** The death Sack of a unit with several items and gold, and the order of its items; the meaning of `+0x44`;
per-field Sack equality across LOAD and resave (only the counts are in the committed tables). Settle with an original
run that kills an armed Human enemy and decodes the save and its resave field by field.

**Amends.** None. **Consistent with.** `ITEM-DROP-008`, `ITEM-315`. **Extends.** `ITEM-295`, `SAV-671`.

**Amended.** By `ITEM-387`: the place 0 at the death was the value of the loaded save. In that file 59 of 61 units store 0. A unit the map makes has 10000, and no routine
found stores a 0 by itself. The save loaded descends from a file the engine wrote.

### ITEM-342

Setup: launch 2, save C of launch 1 (`SAV-1695`) loaded from the main menu; means 3: the run-1 Human (Danath) drags an
item from its strip onto the map, steps off and clicks the Sack. Table `evidence/derived/l2/pickup.tsv` (reads of the
order record `L00621` after each click, probes `R0448` and `R0930`, container and node reads).

- Before (run trace, not in the committed tables): Danath's pack count 22, index `+0x1c` 2, load 422.
- Strip unscrolled. A helm dropped and picked up (its strip slot, 5, is from the run log, not the tables): the record
  read opcode 33 (`0x21`), cell (37, 34), word `+0x0e` 0; the pickup `R0448` ran on Danath; `R0930` got index 0
  with count 21; after it the pack read count 22, index 0, load 422, and the head node held the helm.
- Strip scrolled right once. A staff dropped and picked up: word `+0x0e` 1, insert index 1, pack index 1; the head node
  held the helm and the next node the staff.
- Two selected. The run-3 Human selected, Danath added with Shift+click: a click on a Sack read opcode 22 in the static
  record with `+0x12` 770 and no pickup or insert row; the opcode is the move order of `AI-1286`.

**Confidence.** High for the values of this run. Medium as a rule: one run on EN, one unit, one scroll step.

**Unknown.** A pickup by a unit whose pack the strip does not show (the multi-select gesture gave a move order), an
actor with no present container, and more than one scroll step. Settle with an original run that scrolls by several
steps and selects through the unit bar.

**Amends.** `ITEM-246`: with two Humans selected the click on a Sack read opcode 22, not `0x21`, in this run. **Extends.** `ITEM-248`, `ITEM-271`.

## Order and arithmetic of worn protections at a hit (EXP-0711)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-349 | For Human units built from a Humans row, protection keys 20..25 add to a modifier word and floor at 0 after each add, in order weapon, shield, armor 2..9; the elemental hit reads the derived live word | Medium | ● active | [EXP-0711](../experiments/EXP-0711-rom1-sim-static/EXP-0711.md) |

### ITEM-349

Composed from published bodies; no window of this experiment. Older claims used: `ITEM-EFFKEY-147`, `MAGIC-476`,
`MAGIC-484`, `ITEM-255`, `ITEM-HUMEQ-030`, `ITEM-203`, `MAGIC-453`, `MAGIC-455`, `HERO-DKIDX-162`, `HERO-MODDK-161`.

- At equip. Effect keys 20..25 (protection0, Fire, Water, Air, Earth, Astral) add the key's amount to modifier words
  `+0x102..+0x10c` and floor the word at 0 after each add, then call `vt+0x50` (`MAGIC-484`, `MAGIC-476`,
  `ITEM-EFFKEY-147`). A floor after each add makes the result depend on order when a negative amount precedes a
  positive one: -10 then +20 gives 20; +20 then -10 gives 10.
- Order. Human mission-entry and tavern-hire construction for a matched `Humans` row equips the weapon in cell 0,
  the shield in cell 1, then armor cells 2..9, each through its class's equip method (`ITEM-255`, `ITEM-HUMEQ-030`,
  `ITEM-203`). No loop over the worn slots re-walks the items; a recompute refolds the modifier block (`ITEM-255`).
- Derive. Only the Human derive bounds protection to 0..100; a Unit's `vt+0x50` (`R0836`) stores only `+0xa0`
  (`MAGIC-484`).
- At the hit. For a physical attacker the resolver's elemental component reads the live protection word of the
  attacker's element kind (words `+0xc4..+0xcc`, `MAGIC-453`) and computes `ftol(v * (100 - p) / 100 + 0.75)`,
  floored at 0; the mage arm only adds the store of `target+0x48` (`MAGIC-455`). Whether any routine on the hit
  path reads a worn item is not read here.

**Confidence.** Medium: a composition of `MAGIC-484` (High / Medium), `ITEM-255` (High / Medium) and the resolver
claims; the dispatcher arms and the derive were not re-read here.

**Unknown.** Whether any shipped item or Humans-row loadout carries a negative protection amount, so whether the order
changes a result in play. Settle by a census of the installed equipment cells' keys 20..25, then with the original:
equip a negative and a positive protection item on one hero in both orders and compare the hero's live protection.
`ITEM-EFFKEY-147` leaves Unknown whether a non-humanoid unit folds keys 20..25; this claim does not carry that fold
and covers Human units built from a Humans row only.

**Extends.** `ITEM-EFFKEY-147`, `MAGIC-484`, `ITEM-255`. **Amends.** None. Root: EN `rom.exe`; the RU image has the
same SHA-256.

## Reading a spell book: client gate, readers and a repeated read (EXP-0712)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-353 | The client lets a unit read a book only when it is the local player's, has mage bit `0x18c & 2` and lacks the id in `+0x1c` (gate `R0240`, one route); the read is command `0x22`, `R0935` deletes the book, a known id teaches nothing. | High / Medium | ● active (amended) | [EXP-0712](../experiments/EXP-0712-rom1-magic-6/EXP-0712.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### ITEM-353

Composed from published bodies and this experiment's tables: `evidence/n1/tables.tsv` (vtable `L04580`),
`evidence/n2/entries.tsv` (the routines that stamp it), `evidence/n3/listings/w-L22121-multi.txt` (the receiver of
the known-spell mask). Older claims used: `SHOP-101`, `ITEM-USE-112`, `ITEM-WEAR-055`, `ITEM-WEAR-058`,
`MAGIC-BOOK-002`, `ITEM-260`, `UNIT-231`, `ITEM-CLASS-001`, `MAGIC-530` (`older-claims.tsv`).

- Client gate. The panel arm `R0240` returns at once unless the member's owner `+0x14` equals the host player
  `+0x9b4`, and rejects (the held book drops back to the origin grid) when the panel host `+0x140` is not 1, for slot 0
  or 1 when the member state `+0x74` is 3, 7 or 8, when the usability test `R0882` fails, or when the item's
  characteristic `0x2a` (`teachSpell`) is nonzero and either member flag `0x18c & 2` is clear or member `+0x1c` has
  bit `1 << value` set (`SHOP-101`, High). `R0882` admits a mage-bit item only when `0x18c & 2` is set
  (`ITEM-WEAR-055`); a `Book` row clears the fighter bit and keeps the mage bit (`ITEM-WEAR-058`).
- Readers. So a reader is a unit of the local player whose client flag word has bit `0x2`, which `R0590`
  derives from the class type (`ITEM-WEAR-055`), and whose known-spell mask lacks the book's spell.
- Known-spell mask. The client stores drawable `+0x1c` from a record carrying bit `0x400000` (`UNIT-231`), the same
  record test `L22141` whose arm refills the strip mask from `+0x1c` (`w-L22121-multi`, `AI-1358`).
- The read. A Book row with `teachSpell` and no `castSpell` effect has the usable bit and not the cast bit `0x10`
  (`ITEM-WEAR-058`: `castSpell` sets that bit); that the five shipped Book rows carry no `castSpell` effect is not read
  here (Medium). An admitted drop then takes the stack arm: command `0x22` for one unit to position `slot+1` (`SHOP-101`, `ITEM-USE-112`). The server's use reaches the
  item's slot `+0x38` (`ITEM-260`); slot `+0x38` of vtable `L04580` is `R0935` (`t vt L04580`), and the five
  routines that stamp that vtable start at `R0884`, `R0972`, `R2076`, `R2256`, `R1003`. At health above
  0 `R0935` applies each Effect and deletes the item (`ITEM-260`); the `teachSpell` arm adds the spell only when the
  book slot is empty and does nothing when the spell is known (`MAGIC-BOOK-002`).
- Repeated read of the same book. A second copy is refused by the client once the server's book-mask update has set
  the bit in `+0x1c`; a copy that passes (for example before that update arrives) is consumed and teaches nothing.

**Confidence.** High for the client gate list and the use arm, each a published High read. Medium for the composed
repeated-read outcome: it rests on `UNIT-231` (Medium) for the mask writer set, on the value of characteristic `0x2a`
being the spell id, and on a Book item being an object of vtable `L04580`, which the stamp census places in five
constructors without reading which one a `MagicItems` Book row uses.

**Amends.** None. **Extends.** `SHOP-101`, `ITEM-WEAR-058` (the gate's `+0x1c` is the received known-spell mask),
`MAGIC-BOOK-002`, `ITEM-WEAR-057` (the gate list of `R0240`). Root: EN `rom.exe`; the RU image has the same SHA-256.

**Amended.** EXP-0810. The read is done in the server's next request drain; the teach arm sets the mask bit (`L27901`) and `L03270` sends the unit record in the same drain. The client has the new mask after at most one pacer step (62 ms at the default speed). So one book remains after two reads one second apart, and also after two in quick succession: the second is refused and goes back. Only two releases before the same step use up both books and teach the spell once. High for the chain, Medium for play.

## Charges-only potions, repeated charges-only stat spells and a fighter's mana potion (EXP-0712)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-354 | By `ITEM-260` and `MAGIC-502` (High / Medium), a charges-only Effect is applied once via slots `+0x3c`, `+0x40`, `+0x48` and stored nowhere; kind 9 adds capped at `+0x9c` with no class test in the arm (High). | High / Medium | ● active | [EXP-0712](../experiments/EXP-0712-rom1-magic-6/EXP-0712.md) |

### ITEM-354

Listing `evidence/n2/listings/w-L22139-multi.txt` (`L22139..L22140`, 24 instructions); tables
`evidence/n1/tables.tsv` (`vt L02981`, `t L04018`); entries `evidence/n2/entries.tsv`. Older claims used: `ITEM-260`,
`ITEM-261`, `MAGIC-502`, `ANIM-074`, `HERO-EFFECT-019`, `MAGIC-316`, `ITEM-EFFSYM-148`, `SAV-775`, `SAV-776`
(`older-claims.tsv`).

- Effect slots. In vtable `L02981` slot `+0x3c` is `R0612` (attach), `+0x40` is `R0565` (apply), `+0x48`
  is `R0843` (apply with multiplier) (`t vt L02981`). The default Effect constructor that the item builders use
  (`SAV-776`) is taken to be `R1049`, the nearest call target below the vtable stamp `L22142` (inference).
- Charges-only. The untimed branch of `R0612` calls slot `+0x40` once and stores no copy (`MAGIC-502`,
  `ITEM-260`); `R0565` sends a Token-0 Effect to slot `+0x48` with multiplier 1 (`ANIM-074`); `R0843` applies
  the kind (`HERO-EFFECT-019`). So a charges-only potion acts once and is deleted by `R0935` (`ITEM-260`), and a
  charges-only stat spell, nothing being stored, adds its operand again at every cast, bounded by the recompute
  (`MAGIC-502`).
- Mana, kind 9 (`t L04018` entry 9 = `L22139`). `L22143..L22144`: the signed mana word `+0x9a` plus the scaled
  operand `[ebp-0x10]` compared with the signed maximum `+0x9c`; `JGE L22145` at `L22146` takes the maximum,
  otherwise the sum (`L22147..L22148`); `L14722` stores the word at `+0x9a`; `L22149..L22150` OR 2 into
  `+0x150`; `JMP L04870` to the common tail, which calls `vt+0x50` (`HERO-EFFECT-019`). No class, mage-bit or
  `vt+0x30` test lies in the arm. A fighter with a maximum above 0 gains mana up to its maximum in the arm; with a maximum of 0
  the store is `min(mana + v, 0)`; the following recompute `vt+0x50` is unread.

**Confidence.** High for the kind-9 arm (whole arm listed) and the three vtable slots (table read). Medium that a
potion's Effects are objects of vtable `L02981`: the item builders use the default constructor (`SAV-776`) and
the item lists hold `Effect` or `Effect_DirectDamage` (`SAV-775`, Medium). Medium that a cast stat spell's Effect is
attached through slot `+0x3c` (`MAGIC-502`'s Unknown; the cast route is not read here).

**Unknown.** Settle with the original: a fighter with mana below its maximum and one with a maximum of 0 each drink a
mana potion; record `+0x9a` and the pack. A charges-only stat spell cast three times on one target; record the stat
and its modifier byte.

**Amends.** `ITEM-261` (the kind-9 arm is read: no mage test, cap at `+0x9c`; its Mediums for the forwarders, the Effect class and the recompute stand).
**Extends.** `ITEM-260`, `MAGIC-502`, `MAGIC-316` (store `L14722` is the kind-9 store, the capped one).
Root: EN `rom.exe`; the RU image has the same SHA-256.

## Pickup name lookup on a missing code (EXP-0713)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-356 | On a code the name map lacks, lookup `L04792` returns 0 and stores nothing through its output, so the pickup line prints the `[ebp-0x4b8]` slot as it was before the call; that prior value is Unknown. | High / Unknown | ● active | [EXP-0713](../experiments/EXP-0713-rom1-ai-1/EXP-0713.md) |

### ITEM-356

Listings `evidence/n1/listings/w-L04792.txt` (`L04792..L22249`, 15 instructions) and `w-L20321.txt`
(`L20321..L22250`, 21 instructions), each whole to its `ret 8`. Older claims used: `ITEM-296`, `ITEM-297`,
`ITEM-PICKTEXT-145`, `ITEM-NAMEMISS-039`, `ITEM-DISPNAME-036` (`older-claims.tsv`).

- `L20321(key, out)` (`ecx` the map): bucket = `(key >> 4) mod [map+8]` (`shr eax, 4`, `div dword ptr [ecx + 8]`,
  `L22251`, `L22252`); it stores the bucket through its second argument (`L22253`); with `[map+4]` zero it
  returns 0 (`test ecx, ecx` / `je L22254`, `L22255`, `L22256`); else it walks the chain from
  `[[map+4] + 4*bucket]` comparing word `node+4` with the key (`cmp word ptr [eax + 4], si` / `je L22257`,
  `L22258`, `L22259`), follows `[node]`, and returns 0 at the chain end (`xor eax, eax`, `L22254`).
- `L04792(key, out)` passes the address of its own first argument as the bucket output (`lea eax, [ebp + 8]`,
  `L22260`), so the bucket store lands in its own frame. On a zero node (`test eax, eax` / `je L22261`, `L22262`,
  `L22263`) it returns with `eax` = 0 and no store; on a found node it stores `[node+8]` through `out`
  (`L22264`) and returns 1.
- The pickup line passes `[ebp-0x4b8]` as `out` and does not test the result (`ITEM-296`). A code absent from the map
  therefore leaves the slot as it was before the call, and the `%s` argument is that prior value.

For the order of the lines of one pickup, `ITEM-297` (Medium: the gold line before the item lines) and
`ITEM-PICKTEXT-145` stand; the order of several item lines among themselves was not read here.

Whether any item code reaches this line with a missing name is unmeasured (`ITEM-296`) and `ITEM-NAMEMISS-039` reads
such an element as dropped (Medium).

**Confidence.** High for the miss path of both bodies (read whole). Unknown for the text shown: `ITEM-296`'s sweep finds
no store to the slot in `R0509..L20319` before the lookup, but the routine reaches past `L20319` and a pickup
line posted earlier in the same call would leave its own name pointer there; which value the slot holds is not read.

**Unknown.** Settle with the original: pick up an item whose code is absent from `L04790`, once as the first line of
a message pass and once after a named pickup, and read the posted lines; for the order, pick up a sack with gold and
two items (`ITEM-297`).

**Amends.** `ITEM-296`: its Unknown on the miss behaviour of `L04792` is answered (an Amended line there); the
slot's prior value stays Unknown. **Extends.** `ITEM-NAMEMISS-039`. Root: EN `rom.exe`; the RU image has the same
SHA-256.

## Gold drop, pack merge, shield, scroll and held item (EXP-0761)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-362 | ROM1: the gold-drop command 0x23 tests no field of the player's first unit before it takes the gold, only that the unit exists. After the purse is lowered it reads the unit's cell, to place the sack. | High | ✔ promoted | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md) |
| ITEM-363 | ROM1: the merge called by script action 28 has no test of the receiving pack's entry count as a limit. The count is read once, to choose append or insert, after the search for an equal item; the wanted place is 10000, so it appends. | High | ✔ promoted | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md) |
| ITEM-364 | ROM1: an actor of the Units table puts a shield on. Its equip slot calls the shield's own equip, which refuses only a shield of row number 0 and tests nothing of the wearer; the old shield, or a two-handed weapon, goes to the pack. | High | ✔ promoted | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md) |
| ITEM-365 | ROM1: the scroll arm does not test the kind of the item. It tests that the item exists, that it has a first effect, and that the effect's kind equals 0x29; any item with such a first effect passes. | High | ✔ promoted | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md) |
| ITEM-366 | ROM1: a held item returns to the pack when a group key deselects its holder. Released over a hired man it drops at the holder's cell and selects nobody; his figure and card then show as the unit under the pointer (Medium). | High / Medium | ✔ promoted (amended) | [EXP-0761](../experiments/EXP-0761-rom1-orders-2/EXP-0761.md), [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md), [EXP-0819](../experiments/EXP-0819-last-readings/EXP-0819.md), [EXP-0824](../experiments/EXP-0824-rom1-runs-12/) |

### ITEM-362

Window `evidence/nav/r1-rom1/q2-goldarm.txt` (whole arm), `q2-front.txt`.

- Before the store: the Player is found by the command's id (`L24256`), his list `+0x20` has a first element (`L24257..L24258`), and the amount
  is above 0 and not above the purse `Player+0x38` (`L23794..L24259`, signed). The first element is taken as it stands: no health, stage, type or action
  test.
- The purse is lowered at `L18954`.
- After it: the unit's Position `+0x10` against the command's cell. With both differences 2 or less the sack goes to the command's cell, else to the
  unit's own (`L24260..L20749`). The gold is gone from the purse in both cases.

**Confidence.** High: the arm is read whole.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-094`.

### ITEM-363

Windows `evidence/nav/r2-rom1/q4-*.txt`.

- `R0450` first tests that the source pack is not null (`L24261`). Then it takes entry 0 of the source, one unit at a time, until none is left.
- Each unit goes to `R0929` and `R0930` with the place in the receiver's `+0x1c`; the constructor sets 10000 there (`L08609`).
- `R0930` looks for an equal item first and adds the counts. Only without one it compares the place with the entry count (`L24262`): place
  at or above the count appends, below it inserts. No branch refuses.
- A merge adds the counts as 16-bit words with no limit test (`L22570..L04882`), so a stack above 65535 wraps.

**Confidence.** High: the four bodies are read.

**Unknown.** Nothing the question asks.

**Extends.** `TRIG-GIVEALL-025`, `ITEM-MERGE-129`.

### ITEM-364

Windows `evidence/nav/r2-rom1/q18-*.txt`.

- Unit slot `+0x3c`, `R0976`: it calls the item's `+0x38` with the actor. A returned item is packed and the actor's `+0x54` runs; with nothing
  returned it ends.
- Shield `+0x38`, `R0849`. Row byte `+0xc` of 0 returns the shield itself, unworn (`L04709..L20718`). Else: the old shield is taken off through its
  `+0x3c` and is the value returned; a weapon whose parameter 14 is 2 is taken off through actor slot `+0x40` and packed; the shield is stored in
  `actor+0x78` and its numbers are added.
- No class, size or type of the wearer is read. The same body serves a Human.
- A Human reaches it by one step more: `R0975` calls the actor's own `+0x38`, `R0933`, and that calls the item's.

**Confidence.** High: the three bodies and the two table entries are read.

**Unknown.** Whether the shield is drawn on such a unit.

**Amends.** `UNIT-392`: the call order of the Human slot.

### ITEM-365

Window `evidence/nav/r2-rom1/q20-arm.txt`, `q20-first.txt`.

- After the take `R0095` the arm tests null (`L24263`), calls the first-effect getter on the list at item `+0x20` (`L18698`), tests null
  (`L18700`) and compares the effect's kind byte `+0x3c` with 0x29 for equality (`L14737`). Only then it stores the item in the actor.
- No byte of the item itself is read: not its class, its code or its slot. A staff with a cast effect first in its list would pass.
- An item that fails is not put back (`ITEM-329`).

**Confidence.** High: every instruction from the take to the store is in the window.

**Unknown.** Nothing the question asks.

### ITEM-366

Windows `evidence/nav/r2-rom1/q24-*.txt`, `r3-rom1/q24-*.txt`, `r4-rom1/q24-pack-*.txt`, `r5-rom1/q24-*.txt`.

- Selection change. `L13346` clears the flag of a unit. If it is the primary and an item is held (`campaign+0x3cc`), it calls slot `+0xa4` of the pack
  `campaign+0xe8` with the pack's first visible index `[[pack+0x90]]`. The grid body `R0242` puts the item in front of that cell or into an equal stack, tells
  the server (command 0x22) and clears the held item.
- Ways there: a group key (`UNIT-603`, seen). A selection box also clears the flags (`L23553`), but a box with an item in hand was not shown.
- Plain click. The pointer holds the item while the button is down, so the click's end is the release `R0239`. It runs the click dispatcher `R0211`
  only when the button went down on the map (`[L00210]`). The dispatcher compares the
  cursor with its order cursors; the held item has its own cursor, so nothing is selected. It selects at a point only when no unit is selected.
- With one unit selected the release then drops the item by command 0x22 to the ground; with another count it only empties the pointer. The cell is the holder's own, or that of the unit under the pointer if that one has bit
  0 of `+0x18c` and is within 2 cells. A hired man has not (Medium, `PARTY-FLAG-003`).
- `UNIT-603` saw the return by the key; no run shows the drop.

**Confidence.** High for the setter, the grid body and the release. Medium for the cell at a release over a hired man: the writer
of the bit for a hired man was not read here.

**Unknown.** A book and gold released over a hired man within 2 cells. Run: EN, one hero selected, the thing dragged from the pack and released over him; read the command and look for a sack at the
hero's feet.

**Extends.** `UNIT-603`, `UNIT-440`.

**Amended.** By `MENU-524`: the run asked for was made with a scroll. The item fell to the ground and the hand was empty. The hired man was selected by the same
click, which the reading here does not give. (The selection is withdrawn by the `EXP-0824` amendment below.)

**Amended.** [EXP-0819](../experiments/EXP-0819-last-readings/EXP-0819.md), `PARTY-103`: a held item does not return at the group key when Shift and a digit first put a unit into the selection that comes earlier in the walk than the holder (Medium, read).

**Amended.** EXP-0824, `MENU-772`: a scroll, a sword and a potion released over a hired man 2 cells away went to the cell of the hero, 11,11, not to that of the hired man; the bit 0 of his word `+0x18c` is 0. Nobody was selected by that click.
The older run selected nobody too: the figure and card it saw are those of the man under the pointer (`MENU-070`, `MENU-207`, `UNIT-1010`). The sentences that the EN click also selected him are withdrawn.

## Item byte 0x47 and a staff without its Spell (EXP-0763)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-374 | ROM1: only the item serializer reads and writes byte Item `+0x47`; no rule uses it (Medium). A staff with a castSpell effect and an empty Spell reference `+0x80` strikes as a plain weapon: the attack tests the reference, not the effect. | High / Medium | ✔ promoted | [EXP-0763](../experiments/EXP-0763-rom1-orders-3/EXP-0763.md) |

### ITEM-374

Windows `evidence/nav/r4/q19-*.txt`, `r1/q3-spellweapon.txt`; census `r4/c-q19-47.txt`.

- Byte `+0x47`. The census finds one operand in a function: the load for SAVE at `L24385`. LOAD passes the field's address in the same routine `R0949`. The other
  hits are bytes of data decoded as code. No constructor stores it, so a new item saves leftover memory (`ITEM-EFFSPLIT-074`).
- Attack. The start and the release of a blow ask `R0408`, which returns whether weapon `+0x80` is not 0. The release needs a mage as well
  (`L13484..L05242`). With 0 the blow goes to the physical strike `R0001`.
- The effect search `R0858` has three callers: the character record, the cast release and the build of the weapon's Spell at equip. The attack is not one.
- So such a staff gives no spell until it is taken off and put on again (`ITEM-187`).

**Confidence.** High for the attack's test. Medium for the byte: a word or dword access at a lower offset or a computed address is outside the census.

**Unknown.** Nothing the question asks.

**Extends.** `ITEM-187`, `SAV-1834`, `ITEM-EFFSPLIT-074`.

## The pack of a body and the insert place (EXP-0773)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-386 | ROM1: a torn-down body holds an empty pack; no routine looks in it by decay stage. Readers found (Medium): script checks 12, 16, 17, script item actions, SAVE, the destructor. Only a script was found to put an item in it (Medium). | High / Medium | ✔ promoted | [EXP-0773](../experiments/EXP-0773-left-rows-1/) |
| ITEM-387 | ROM1: the pack of a unit the map made has insert place 10000 up to its death, so death appends. Only client commands 0x21 and 0x22 store another place (Medium: a census); LOAD brings back the saved one. | High / Medium | ✔ promoted | [EXP-0773](../experiments/EXP-0773-left-rows-1/) |

### ITEM-386

Windows `evidence/nav/r3-rom1/q13-*.txt`.

- What is left. The teardown `R0208` moves the worn things into the pack `+0x7c`. For an NPC record, or a Player with `+0x5c` on a network map,
  it deletes that pack and stores a new one (`L04752..L17577`). Else, with an item in it or gold drawn, it gives the pack to the sack and
  stores a new one (`L24749..L22273`). With neither, the empty pack stays. So the body has a pack and the pack is empty.
- A weapon whose parameter 15 is 0 is not moved (`ITEM-SUIT-035`). It stays in the weapon word `+0x74` of the body, not in the pack.
- The decay `R0867` reads and writes no pack at any stage (`UNIT-650`). Stage 5 releases the id only.

| Reader of `+0x7c` | Site | Can it meet a body |
|---|---|---|
| check 12, check 17 (item held) | `L24750`, `L24751` | yes, the binder also finds dead units (`TRIG-229`) |
| check 16 (item and distance) | `L24752` | yes |
| actions that move, add or take one item | `L24753`, `L24754`, `L24755`, `L24756` | yes |
| action that drops the whole pack as a sack | `L24757` | yes, and it stores a new pack |
| action 28 (all items to another unit) | `L12426`, `L24758` | yes, as giver and as receiver |
| SAVE and LOAD of the unit | `L17058`, `L19450` | yes |
| return of a network player's hero | `L24759` | yes, below health -53; it makes a pack only if there is none |
| destructor | `L24760` | yes |

- Control Spirit takes the body's numbers and sets its health (`L06173`); its arm has no read of the pack.
- The other readers are client commands, the shop, orders and derived numbers of living units.

**Confidence.** High for the teardown and each reader named. Medium that the list is full: it is a displacement census of the listed routines, and a pointer
passed on in a register would not show.

**Unknown.** Readers of the weapon word `+0x74` of a body, which keeps a weapon whose parameter 15 is 0, were not listed.

**Extends.** `ITEM-DEATH-012`, `ITEM-CORPSE-034`, `TRIG-229`, `ITEM-363`.

### ITEM-387

Windows `evidence/nav/r3-rom1/q16-*.txt`; saves `evidence/saves/pack-index.tsv`.

- The place is the dword `+0x1c` of the pack. The constructor stores 10000 (`L08609`), and every unit gets its pack from it (`L24761`).
- The map's loot adds with `R0929`, which reads the place and does not write it (`L24762`).
- Other stores found: order 0x21 (`L17212`), the pick-up of command 0x22 (`L04608`) and its equip arm (`L04609`). All three take the number from a
  client's message. LOAD reads the dword back (`L24763..L24764`). No constant 0 is stored in a pack.
- Death inserts at the place. 10000 is above the number of items, so the shield, the weapon and the worn pieces go to the tail (`ITEM-256`).
- Saves. The authorship table calls 31 files original-authored. They hold 1274 units. 1250 have the place 10000, dead ones among them. The other 24
  have 0 to 8, one in each of 24 files, and each is a hero of the player (class word 0x21 or 0x22).
- The place 0 of the run in `ITEM-341`. That run loaded a save (hash `face65bb…`) in which 59 of 61 units have 0 already, 51 creatures among them. So the 0
  came from the file. No original-authored file has this pattern. That file is the original's resave of the file `02c2fe86…`, by the note kept with both. The older file
  was written by the engine, which its text marks show, and already stores 0 for the same 59 actors. So the 0 is no value of the original program.

**Confidence.** High for the constructor, the insert, LOAD and the saves. Medium that no other store exists: the census of `+0x1c` stores was read for the
routines that hold a pack, and a store through another base would be missed.

**Unknown.** Nothing the question asks.

**Amends.** `ITEM-341` (the 0 is the loaded file's value), `ITEM-256` (its open point for units of the map). **Extends.** `UNIT-362`.

## A scroll without a spell in its first effect (EXP-0779)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-394 | ROM1: a scroll with no spell effect goes by command 0x22 and is used up, warrior and mage alike. One whose spell is not its first effect arms a cast; the server then takes the scroll and casts nothing (seen with made scrolls: Medium). | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-0779](../experiments/EXP-0779-last-reads-3/), [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |

### ITEM-394

Windows `q4-*` of `evidence/windows.tsv`.

- **What the client knows.** The item record is written by `R0995`: with a price in `+0x1c` it sets the flags 7 (usable, for a mage, for a warrior); prefix 5, the book, loses the warrior bit. `R0998` then writes one tag pair per effect
  and sets flag 0x10 for **any** effect of kind 0x29, wherever it stands. The class test `R0882` reads the two class bits only, so a scroll passes for both.
- **Use.** The panel routine `R0240` is reached by a double click in the pack and by a drop on the figure. Its gates are owner, one selected unit, action states for slots 0 and 1, and the class test.

  | Effects of the scroll | Client | Command | Server | Result |
  |---|---|---|---|---|
  | none | flag 0x10 clear | 0x22 | `L18860`: slot `+0x38`, `R0935` | nothing happens, the scroll is deleted |
  | some, no kind 0x29 | flag 0x10 clear | 0x22 | the same | each effect of mode 0 becomes a single use (8) and is attached to the user; the scroll is deleted |
  | kind 0x29, but not the first | flag 0x10 set, spell of the **last** such effect armed (`R0997`) | 0x25 or 0x26 at the click on the map | `L18700..L18701`: the first effect is not 0x29 | nothing is cast, no order starts, the unit of the scroll is gone |
  | kind 0x29 first | the same | the same | the cast | the usual scroll cast |

- **The lost unit.** The server takes one unit out of the pack (`R0095`) before it looks at the effects. The refusing jump goes to the exit `L08617`, which gives nothing back (`ITEM-329`), so the item object is neither in the pack nor
  deleted.
- **Health.** `R0935` returns the item to the pack when the user's health is not positive.
- **A price of -1** gives the flags 1 alone; both class bits are clear, the class test refuses, and the item goes back to its place.

**Confidence.** High for the record, the panel routine, the two server arms and the class bits. Medium for the outcome in play of the third row: one mage and one warrior, a squirrel of their own side, command 0x25.

**Unknown.** The third row with a click on a cell (0x26). Whether any scroll that the shipped game gives, drops or sells has its spell behind another effect: not surveyed.

**Amends.** `MAGIC-917`, `ITEM-USE-113`. **Extends.** `ITEM-259`, `ITEM-329`, `AI-617`, `ITEM-USE-112`, `AI-1625`.

**Amended.** EXP-0818: the third row was seen in play, once with a mage and once with a warrior (body effect first, Fire Arrow second); the scrolls were made by a typed `#create`, and the squirrel's health was written to 3000. The pointer became the cast sign and the scroll stayed in the pack. The click on a unit sent
0x25; the server took the scroll and stopped at `L18701`. No cast was admitted and the user stood. With the spell first the same scroll was cast (one control).

## Item lists on the network (EXP-0780)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-398 | ROM1: an item list goes to a client as 7 bytes or more per item in a field of 16384 bytes. Neither writer nor reader compares the length with the field, so a longer list writes over the memory behind it. If play reaches it is Unknown. | High / Unknown | ● active (branch candidate) | [EXP-0780](../experiments/EXP-0780-unread-world/EXP-0780.md) |

### ITEM-398

Windows `q10-*` of `evidence/windows.tsv`.

- **Record** of kind 0x76 (pack, shop table, shop stock): a count word, a length word, then the items. The same kind carries the twelve equipment slots (`HERO-APPEAR-048`). The object has 0x4000 bytes for them.
- **Writer** (`R2232`, `R0883`). Each item adds 7 bytes at the running length, plus what the item's own routine adds. The length is a word and is not tested.
- **Size.** 2340 plain items fill 16380 bytes; the 2341st passes the end. The pointer to the list of Players stands 25 bytes behind the field.
- **Reader** (`L24871`). It reads 9 bytes after the kind byte and then, when the count word is not 0, the length that the record names, up to 65535.
- **Zero.** With a count word of 0 the reader takes no item bytes, whatever the length word says. The word and byte lists read nothing for a count of 0 or below.
- **Word lists** (relation row, diary levels, cast targets and five more) have a 32-bit count and room for 65536 words. Reader and writer do not test it. The two senders read send 17 words and one word per Player.
- **Byte lists** of the same form (object `L24872`) have no user but their constructor and destructor.
- **Copies.** The copy routines of the three forms take the length from the new object before it is filled in.

**Confidence.** High for the missing tests and the sizes.

**Unknown.** Whether a pack can reach 2340 separate items. Run: none is proposed; equal items stack, so the case needs a made save.

**Extends.** `ITEM-155`, `ITEM-STARFLAG-096`, `ANIM-610`.

## Unread routines of the world, second part (EXP-0782)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-404 | ROM1: the information record of an item has no limit of lines. Count and byte length are single bytes and wrap at 256; the writers add a line without a test. No census of items was made; 256 bytes need about 120 effects. | High / Medium | ● active (branch candidate) | [EXP-0782](../experiments/EXP-0782-unread-world-b/) |
| ITEM-405 | ROM1: a second kind of item container, an array, exists in the program but nothing makes one (Medium). Its merge adds two 16-bit counts without a limit. Play uses the list container only. | High / Medium | ● active (branch candidate, amended) | [EXP-0782](../experiments/EXP-0782-unread-world-b/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| ITEM-406 | ROM1: a piece taken from a stack of armour or shields, or a copy of an armour, shield or plain item, has all its source's properties and own effect copies; a piece gets count 1. A weapon's spell object is made anew (`ITEM-187`). | High / Medium | ● active (branch candidate) | [EXP-0782](../experiments/EXP-0782-unread-world-b/) |

### ITEM-404

Windows `q4-*`; census `q4-append-callers`.

- **Record.** Seven bytes: code word, count word, flags at `+4`, number of lines at `+5`, bytes of lines at `+6` (`R2232`). Then the lines, a kind and its value: 2 bytes from `R1030`, 5 from `R1017`. The
  whole message holds many items; its length is a word.
- **No test.** Each writer puts its bytes at the end of the message and adds 1 to the number and its size to the length. None compares either with a limit. The 256th line, or the 256th byte, starts the byte at 0
  again. The bytes themselves are all sent.
- **Client.** The item object keeps both bytes at `+9` and `+0xa`. It takes a block of `+0xa` bytes and copies that many (`R0986`). The text builder `R0964` runs `+9` times over the block. After a wrap of the
  length alone it would read past the block. After a wrap of the number lines would be missing.
- **Two dead writers.** `L24873` (3 bytes) and `L24874` (4 bytes) have no caller. A line with a 16-bit value is never sent.
- **Reach.** An item sends its base values, one line for each effect, and two for some kinds (`ITEM-152`, `ITEM-155`). 256 bytes need about 120 effects.

**Confidence.** High for the writers, the copy and the loop. Medium for the reach: no census of the longest item was made, and the arm that takes the seven bytes from the message into the client's item was not read.

**Unknown.** Nothing the question asks.

**Extends.** `ITEM-152`, `ITEM-155`, `TEXT-090`.

### ITEM-405

Windows `q5-*`; census `q5-list-callers`.

- **Class.** An object with an array at `+4`, table of slots `L24875`. The constructor `L24876`, the add `L24877`, the take `L24878` and the remove `L24879` have no direct call and no address in any
  section. The clear `L24880` is called only by the destructor, and that only by the class's own deleting slot.
- **What it would do.** Add merges with the first entry of equal code when the item says it can stack, and adds the counts as 16-bit numbers with no test. Take of a part splits one piece off and sets both counts.
  Take of all empties the place.
- **Live container.** The pack is the list of `ITEM-STACK-003`.

**Confidence.** High for the bodies and the census. Medium for "not made": a call through a computed address is outside the census.

**Unknown.** Nothing the question asks.

**Extends.** `ITEM-STACK-003`.

**Amended.** ROM1 RU and EN, High for the listed instructions. The table store and +4 receiver distinguish this array from the list.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27052` | Install L24875, call L24880, end +4 via L26506, finish via 401940. | call L27053 |

### ITEM-406

Windows `q6-*`; census `q6-copy-callers`.

- **Taking one.** Armour `L24881` and shield `L24882` lower the source's 16-bit count by 1, without a test for 0, make a new object by the copy constructor and set its count to 1. The slot `+0x44` of each
  class makes a full copy with the count as it is.
- **Copied.** All item fields: code, count, slot, the bytes and words from `+0x3c` to `+0x4c`, price and weight. The fields of the common head, with owner and with an own copy of the position record. Each effect as a
  new object with kind, mode, both values and time. The defence block of armour (`+0x50`, 22 bytes from `+0x52`) and of a shield (22 bytes from `+0x50`).
- **Not copied.** The head's word `+4`, the running number: the copy constructor does not write it.
- **Weapon.** The weapon's copy follows `ITEM-187`: its spell object is made from the number of the source's spell. `R2132` and `R2069` take one weapon or plain item in the same way (count less 1, class copy
  constructor, count 1). `L08717` calls the item copy, copies byte `+0x50` and 46 bytes from `+0x52`, and builds the spell from the source spell's number.

**Confidence.** High for the fields and the count. Medium for the running number: its later store was not looked for.

**Unknown.** Nothing the question asks.

**Extends.** `ITEM-STACK-003`, `ITEM-187`, `ITEM-EFFSPLIT-074`.

## Ten named questions about the first game (EXP-0784)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-410 | ROM1: a sack of size 32 x 32 on the centre of cell (cx, cy) is drawn at x = 32(cx - view), y = 32(cy - view) - ground height - 4. Its shadow: same y, x less by trunc(16 tan a): left for a light angle above 0, right below 0 (centre: Medium). | High / Medium | ● active (branch candidate) | [EXP-0784](../experiments/EXP-0784-last-rows-rom1/) |

### ITEM-410

Windows `q4-*` of `evidence/windows.tsv`. Class of `R1014`: table `L10100`, picture slot `+0x28` = `R1795`, shadow slot `+0x2c` = `R1796`.

- **Place.** `R0614` makes px = (X >> 3) - 32 vx and py = (Y >> 3) - 32 vy from the point X, Y in 1/256 cell and the first cell of the view (vx, vy). The ground height g is the bilinear mix of the four signed corner bytes at the point (`ANIM-550`).
- **Picture.** x = px - trunc(w / 2). y = py - g - trunc(h / 2) - 4. The 4 is the only constant. w and h come from slots `+0x20` and `+0x24` of the sheet `[L10109]`; every frame is 32 x 32 (`ITEM-321`).
- **Centre of a cell.** With X = 256 cx + 128: x = 32(cx - vx) + 16 - trunc(w / 2), y = 32(cy - vy) + 16 - g - trunc(h / 2) - 4.
- **Second sheet.** With `[L04367]` not 0 the smoothing sheet `[L12102]` is drawn at the same place.
- **Shadow.** The same y. x is that of the picture minus trunc(trunc(h / 2) * tan a). a is the light's angle after `R1820`: -0.05 for an angle between -0.05 and 0, +0.05 for one between 0 and +0.05, else two thirds of the angle (`TERR-LIGHT-112`). A positive angle moves the shadow to the left, a negative one to the right. The rows are sheared by
  trunc(65536 tan a) in 1/65536 pixel. The routine draws both sheets, the first at level `[L04368]` and the second at `[L04335]`, and tests no option; the Shadows option gates the call (`ANIM-575`). The last argument is 0.
- **Frame.** The number of the message, at most 5.

**Confidence.** High for both slots and the place routine. Medium that a sack stands on the centre: the client takes the point from message 0x7a as it is, and the writer of the server's point was not read.

**Extends.** `ITEM-321`, `ANIM-550`, `TERR-LIGHT-112`.

## Unread routines at L02478 to L15278 (EXP-0787)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-423 | ROM1, random sacks of a multiplayer map: a sack holds 0 to 3 items, or 100 to 500 gold when it has none; cells run from 10 to size - 10. A top-up lays one in 2 of 21 draws while fewer than W * H / 400 lie. One on a blocked cell is lost. | High / Medium | ● active (branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/) |

### ITEM-423

Windows `q13-*` and `q3-sacks` of `evidence/windows.tsv`; census `q13-callers`.

- **Random function.** `R0861(n)` gives 0 to n, n included (`MAGIC-284`). The numbers of `ITEM-SPAWN-013` read it as n excluded.
- **Start.** `L25205` = W * H / 400, whole number (`L25206`, `L25207` read the map's size). The start lays half of it, at least 10: 10 sacks up to a map of 8,799 cells, 81 on 256 x 256.
- **Later.** Once in 16 sub-ticks, in the pass over the sacks (`R0948`), a draw of 0 to 20 below 2 lays one sack while the number of sacks is below W * H / 400: 3,121 of 32,768 random numbers, 9.5 %. All sacks count, also those players drop.
- **Content.** 0 to 3 items by a draw of 4 even parts, each of the shop's kind with a limit of 500. A sack without items gets 100 to 500 gold.
- **Cell.** x = 10 + (0 to W - 20), y = 10 + (0 to H - 20). A cell that has a sack takes the content into it (`R0472`). A cell the map refuses (`R0938`) loses the sack: it is deleted and not laid elsewhere, so fewer than the number can lie.
- **Small maps.** W - 20 and H - 20 are used as bytes and not tested. At 20 every sack has the coordinate 10. Below 20 the byte wraps to 236 to 255 and most cells lie outside the map (Medium).

**Confidence.** High for the counts, the bounds and the content. Medium for maps below 20: no such map was sought and the map's answer for a cell outside was not read.

**Unknown.** Nothing else the question asks.

**Amends.** `ITEM-SPAWN-013` (the bounds of four draws).

**Extends.** `ITEM-SPAWN-027`, `SAV-1663`.

## Unread routines of windows, Shop, network and archives (EXP-0790)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-438 | ROM1 item move 0x22: the amount travels as one byte, so a stack above 255 moves only its count modulo 256 (300: 44; 256: 0). A failed test gets no answer. An unknown target code, or a trade with no Shop, loses the item (Medium in play). | High / Medium | ● active (branch candidate) | [EXP-0790](../experiments/EXP-0790-unread-h/) |

### ITEM-438

Windows `q5-*`: the client's sender `R0238` and the server's arm `L25208..L25209`.

- **Fields.** Player, unit, source code and place, target code and place, amount. The client passes the count of the held stack (`R0242`); the sender stores its low byte at `+0x12`.
- **Taking** (`R0095`). An amount at or above the count takes the whole stack. A smaller one leaves the rest. With amount 0 the stack keeps its count and a new piece with the count 0 goes to the target.

| Tested by the server | If it fails |
|---|---|
| the unit is in the list of the named player (`R0195`) | nothing happens |
| the pack place is below the number of entries; a worn place is 1 to 12 (`R0095`, `L25210`) | nothing happens |
| from the ground: a sack lies on the unit's own cell | a line for the log, nothing else |
| from or to the trade table: a Shop is found for the unit (`R1707`) | see below |

- **Not tested.** The amount, the target place and the target code. Codes 1, 2, 3 and 4 are known. With another one, when the source is the pack or the body, the item is already taken and put nowhere.
- **Trade table without a Shop.** The item is taken from the pack first and the Shop is looked for after. If none is found, the arm ends and the item is in no list: it is lost.
- **No answer.** An order that fails a test sends nothing back. One that reaches the end sends the unit's record (`R0059`).

**Confidence.** High for the fields, the byte, the tests and their order. Medium for the loss in play: no route of the client was found that sends an unknown code or trades without a Shop, and a stack above 255 was not moved in a run. One client call of the builder was read for the amount (`L00211`, in `R0242`).

**Unknown.** What the player sees after the move. Run: EN original, single player, a hero with 300 equal potions by the typed command; drag the stack with Shift to another cell of the pack and then to the ground; read both counts.

**Extends.** `ITEM-CMD-007`, `SHOP-TRAY-025`, `ITEM-269`, `ITEM-DROP-008`, `SHOP-228`, `SHOP-377`.

## Unread routines of the client, seventh part (EXP-0796)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-468 | ROM1 random sack of a multiplayer map: up to 3 things, each weapon 40%, armour 25%, shield 15%, potion 20%. No ring, amulet, staff, book, scroll, quest item or magic; price at most 500 except after 50 refused draws (potion 20). | High / Medium | ● active (branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/) |
| ITEM-469 | ROM1: a star of light on an item's picture is mixed point by point and cut at the edge of the drawing area; no colour runs into another. The bar over an unselected unit cannot run over either. | High | ● active (branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/) |

### ITEM-468

Windows `q1-*` of `evidence/windows.tsv` (plan r1); shares in `evidence/census/sackpool.tsv`, made by `sackpool.py` from the committed tables of EXP-0226 and EXP-0227.

- **Number.** The scatter `R0945` draws 0 to 3 things for a sack, each with `L13569(0, 500)`. The gold of 100 to 500 comes only with no thing (`ITEM-423`).
- **Kind.** One draw u: below 0.4 a weapon, below 0.65 an armour, below 0.8 a shield, else a potion (constants of `MAGIC-285`).
- **Row and make** (`L13570`). The row is drawn evenly from the start row to the last: weapons from 2, armours from 3, shields from 1. So the ring and amulet rows never come. The two staff rows 13 and 14 are drawn again. A row with no tier is drawn again.
  The tier and the material are drawn evenly and drawn again until the row allows them.
- **Potion.** Row 1 to 13 of the magic items, evenly.
- **Price.** The thing's price must lie within 0 to 500, else it is thrown away and all is drawn anew for the same kind. The thing of the 51st try, for a potion of the 21st, stays at any price.
- **What passes.** Weapons: 19 rows pass, 36.6% of the single tries. Armour: 28 rows, 36.1%. Shields: 9 rows, 42.6%. Potions: four, a quarter each: Health Regeneration (50), Medium Healing (500), Mana Regeneration (50), Medium Mana (500). A dearer potion stays
  about once in 2,257 potions; a dearer thing of the other kinds less than once in 10^9.
- **No magic.** The routines read add no effect to the thing.
- **The map.** Its size sets the number of tries, and the multiplayer gate opens the scatter (`ITEM-SPAWN-027`). No list or field of the map file names a thing.

**Confidence.** High for the draws, the limits and the kinds. Medium for the tier index 5: the draw reaches a sixth word behind the five tiers, taken as 0 here. The shares of single tries that pass (36.6%, 36.1%, 42.6%) and the chances of a dearer thing rest on that and on an even draw. The kind shares 40, 25, 15 and 20 do not.

**Unknown.** Nothing the question asks.

**Extends.** `ITEM-423`, `ITEM-SPAWN-013`, `ITEM-SPAWN-027`, `MAGIC-285`.

### ITEM-469

Windows and tables `q12-*` of `evidence/windows.tsv` (plan r12).

- **Edge.** Each of a star's 13 points goes through `R2362`, which drops a point outside the clip rectangle (`L01503..L01506`). The star's own places keep it within 6 to 74 of the 80 by 80 picture (`ITEM-STARPIX-098`).
- **Colour.** Per channel the result is colour * a / 255 + ground * (255 - a) / 255, with a from 0 to 255. The sum of the two parts is at most 255, so nothing carries over, on white ground either. The channel is then cut to the bits of the screen.
- **Bar.** `L25950` adds two pixel words and tests no overflow. The caller `R1824`, the only one, has halved the ground before, and the colour comes halved (`TERR-225`). Two halves are at most 15 + 15 of 31, or 31 + 31 of 63 for green. It cuts at the same rectangle on
  all four sides.

**Confidence.** High: the pixel routines and all their callers are read to their ends.

**Unknown.** Nothing the question asks.

**Extends.** `ITEM-STARPIX-098`, `TERR-225`.

## Unread routines at L06645 to L16114 (EXP-0802)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-498 | ROM1: loot whose unit number belongs to no unit on the map makes the loader read near address 0 when it holds a valid item (crash: Medium). The lookup makes an empty entry instead of failing. Unit number 0 means a sack on the ground. | High / Medium | ● active (branch candidate) | [EXP-0802](../experiments/EXP-0802-unread-t/) |
| ITEM-499 | ROM1: a pack joins stacking pieces of equal code and never compares effects, so a potion takes the effects of the entry it joins (that play has such pairs: Medium). The count is 16 bits: at 65,536 it starts again from 0, with no test. | High / Medium | ● active (branch candidate) | [EXP-0802](../experiments/EXP-0802-unread-t/) |

### ITEM-498

Windows `q4-*` of `evidence/windows.tsv`.

- **Two tables.** `R0461` makes a table of the units on the map (`[L00240]`) and one of the structures, each by the number `+8` of the map file. Both live only during this routine.
- **Two with one number.** Each store writes over the entry of that number, so the last one in the list counts (`ITEM-270`).
- **Lookup.** `R0968` looks a number up and, when it is missing, makes an entry that holds 0 and gives that. So a missing unit is a pointer 0, not a refusal.
- **Loot of a unit.** With a number other than 0 the item is made, then the unit's pack `+0x7c` or its slot `+0x3c` is used with no test. For a missing unit this reads near address 0. A record without items, or with items the factory refuses only, never gets there.
- **Its gold** is not used (`ALM-OWNGOLD-339`): only a record with number 0 makes a sack.
- **Casters.** A missing unit or structure is tested, reported and skipped (`ITEM-LOAD-180`).
- **Who counts as missing.** The table is filled from the world list, so a unit of the file that got no free cell and was deleted is missing too.
- **Routines read for this.** The two tables, their nodes and lists: `L25951`, `L25952`, `L25953`, `L25954`, `L25955`, `L25956`, `L25957`, `L25958`, `L25959`, `L25960`, `L25961`, `L25962`, `L25963`, `L25964`, `L25965`, `L25966`.

**Confidence.** High for the tables, the made entry and the missing test. Medium for the crash and for the unit without a cell: composed from the routines, no run.

**Unknown.** What a player sees. Run: `rom.exe`, a copy of a map whose loot record with one valid item names unit 9999; start it and read whether the mission opens.

**Amends.** `ITEM-LOAD-180`: its Unknown, what the lookup gives for a missing number. **Extends.** `ITEM-OWNED-028`, `ITEM-270`, `ALM-OWNGOLD-339`, `ALM-T9BIND-334`.

### ITEM-499

Windows `q10-*` of `evidence/windows.tsv`; census `q8-callers`.

- **Stacks.** `R0927`: a potion (kind 3) always, any other piece only when it has no effects.
- **Pack** (`R0930`). Both pieces must stack and have the same code word `+0x40`. Nothing else is compared. The new piece is deleted after its count is added; its effects go with it. Its flag word `+8` is joined to the entry's.
- **Shelf and table** (`R0928`). Equal codes first. Two pieces that stack are equal. One that stacks and one that does not are different. Two that do not stack must have the same effects in the same order: kind, mode and value of each (`R1002`), and lists of one length.
- **Joining on the shelf** (`R1743`). A piece with effects joins only an entry whose count is 0, so it goes back to the place it was taken from. It never makes a stack.
- **Limit.** Both add 16-bit counts with no test, so 65,535 and 1 give 0. The pack's weight is a separate 32-bit sum and is not corrected. The same width is saved (`ITEM-286`).
- **Copies.** `L25967`, `L25968` and `L25969` copy a plain item, an armour and a shield with all effects in their order, so a copy is equal to its source.
- **Routines read for this.** Compare, copies and parts of the pack: `L25970`, `L25967`, `L25968`, `L25969`, `L25971`, `L25972`, `L25973`, `L25974`, `L25975`, `L25976`.

**Confidence.** High for the two rules, the order of effects and the width. Medium that play has two potions of one code with other effects: the shipped rows give one code one effect list, and no way to change a potion was looked for.

**Unknown.** What an entry with count 0 shows. Run: `rom.exe`, single player with cheats, `#create 65535` of one potion and then one more; read the pack.

**Extends.** `ITEM-STACK-003`, `ITEM-EFFOBJ-072`, `ITEM-248`, `ITEM-286`, `SHOP-DUP-028`.

## Unread routines at L25878 to L06030 (EXP-0804)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-508 | ROM1: the class slots for a turn, a step and a kill are empty in all four item classes, so no piece changes through them. The walks that call them go over units, buildings, temporary casters and effects only (Medium: other calls). | High / Medium | ● active (branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/) |

### ITEM-508

Windows `q9-*` of `evidence/windows.tsv`; census `evidence/census/itemslots.tsv`, made by `itemslots.py`.

| Slot | Items | What other classes do there | Who calls it |
|---|---|---|---|
| `+0x14` | `L25977`: nothing | unit: health and mana grow back (`R0654`); building: a well fills (`R0538`); map shop: customers and new goods (`R1724`) | `R0860` for units, `L18971` for buildings |
| `+0x18` | `L25978`: nothing | unit: the step of its action (`R0037`); effect: its step | `R0427`, `R0426`, `R0641` |
| `+0x48` | `L25979`: 0 | a person who kills: gold (`L08088`); effect: puts its change on a unit | `R0427` on the killer; `R0565`, `R1004` on an effect |

- The item tables are `L04580`, `L04581`, `L04582` and `L04583`.
- **So** through these slots a thing in a pack, on a shelf or on the ground does not wear, mend, spoil or load. Other ways of change were not searched.
- **Other calls** of these slots in the program part `L23800` to `L25980`: rows of the text tables, streams and DirectPlay. A list class whose walk would call `+0x14` of any element is never made (`UNIT-842`).
- **Ends and copies.** An armour ends by `L25981`, a shield by `L25982`; both only call the end of a plain item. `L25983` copies an armour (`ITEM-406`). `L25984` has no caller and no stored address (`evidence/census/stored.tsv`).

**Confidence.** High for the slots and the walks. Medium that no other call reaches a piece: the census finds a call through a table loaded in the same routine.

**Unknown.** Nothing the question asks.

**Extends.** `UNIT-901`, `UNIT-842`, `ITEM-406`, `HERO-349`.

## Counted item storage

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-518 | The ROM1 object with table L27054 embeds a dword array at +8. The clear loop over a separate array at +0x20 dispatches on each non-null entry before dropping storage. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### ITEM-518

The ROM1 object with table L27054 embeds a dword array at +8. The clear loop over a separate array at +0x20 dispatches on each non-null entry before dropping storage.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27055` | Call L08171 and construct +8 via L27056 with table L27057. Set L27054 and +4 to -1. | call 506046 |
| `L27058` | Restore L27054, end +8 via L26506 then call 401940. | call L27059 |
| `L27060` | For +20 compare index with count through L19119. Use 525250 to fetch slots, call virtual +4(1) on non-null elements. Resize to zero via 525350. | call L27061 |

**Unknown.** Concrete element destructors in the +20 array.

## Pooled list append and clear

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-519 | The ROM1 list with table L27062 appends a dword at node +8, updates both ends when empty and releases pool storage when cleared. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### ITEM-519

The ROM1 list with table L27062 appends a dword at node +8, updates both ends when empty and releases pool storage when cleared.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27063` | Call L08171, install L27062, clear +4 through +14, set +18 to block count. | call L27064 |
| `L27065` | L26165 calls L27066 then 401940. Wrapper calls 401960 on bit 0. | pointer L27067 |
| `L27068` | Get node via L25338 with old tail and null successor. Set payload. Link from old tail or set head +4, then set tail +8. Return node. | call L27069 |
| `L27066` | Walk +4 via node links. 518040 only advances locally over payload. Zero +4,+8,+c,+10, pass +14 to R1355 then clear it. | call L27070 |

## An armour name that no row holds (EXP-0811)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-546 | ROM1: a Humans cell that names no row of Armors or Shields gives an empty item. The maker stops before it reads a number; the item is refused when worn and lies in the pack with type word 0. The installed tables have one: row 143, cell 5. | High / Medium | ✔ promoted | [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |

### ITEM-546

- The search `R0666` compares the names from the last row down to row 1 and returns 0 for no match. Row 0 is not compared.
- The armour maker by name `R0974` tests that index (`L27902`). For 0 it reports `Invalid armor '...' created - discarded` and returns. The filling routine `R0890` is not
  called, so nothing is read from row 0. The shield maker `R0973` has the same test (`L27903`), the weapon maker `R0665` one at `L27904`.
- The object keeps the values of the base constructor `R0884`: type word `+0x40` 0, row `+0x3c` 0, count `+0x42` 1, `+0x50` 0.
- The spawn hands it to be worn (`R0656`). `R0848` refuses it because `+0x50` is 0 (`Illegal armor`), and it goes to the pack `actor+0x7c`.
- The writer `R0883` sends it as type 0 and skips the part that would read the missing row.
- **Installed case.** Row 143 `F_KnightLeader1`, cell 5 `Leather Gauntless`, is the only such cell in the RU and in the EN `Data.bin`. No unit of an installed map uses the row
  (`serverID` 1045), and the program does not name it.

**Confidence.** High for the makers, the refusal and the tables. Medium that the client shows no such item in the pack: `ITEM-NAMEMISS-039` drops a type without a name.

**Amends.** `ITEM-HUMEQ-030`. **Extends.** `DAT-141`, `ITEM-NAMEMISS-039`.

## A scroll for units clicked on the ground (EXP-0818)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-567 | ROM1: an armed scroll of a spell for units, clicked on empty ground, sends nothing but leaves the strip; the server keeps it. The next drag of a later cell then moves the wrong thing (seen once: Medium). | High / Medium | ● active | [EXP-0818](../experiments/EXP-0818-rom1-runs-9/EXP-0818.md) |

### ITEM-567

Readings `evidence/runs/readings.md`, "An armed scroll of a spell for units, clicked on the ground". EN; `rom.exe` is one file in EN and RU.

- **Read.** The click arm `L28026..L28027`: with no unit under the pointer the cell order `R0090` is sent only when `R0094` returns 0. For a spell that needs a unit it returns 1 and no order is made. The arm then goes on
  to `L28028`, which calls `L00204` in every case. That routine takes one of the armed scroll out of the client's pack list (slot `+0x84` of the strip) and clears the arming.
- **Seen.** Four clicks, two with a mage and two with a warrior; the scroll held Fire Arrow, three times behind another effect and once alone. Each time the strip showed one scroll less, no command 0x25 or 0x26 left the client, and the server's list was unchanged (24 things
  before and after in one case, 2 in another).
- **The next drag.** The strip is now one place short after the lost cell. The player dragged strip cell 2, a Teleport scroll, to the ground. Command 0x22 carries the index, and the server put its own thing 2, the scroll the strip had lost, on the
  ground. The strip then showed the Teleport scroll again.
- **What repairs it.** Choosing another man and then the hero again does not bring the scroll back. A SAVE and its LOAD do; so did the record that the server sent after the drag. The scrolls were made by a typed `#create`. A scroll of the game with such a spell was not used; the click arm asks only the spell.

**Confidence.** High for the two calls in the click arm. Medium for the shift and the repair: one drag, one LOAD, stacks of one.

**Unknown.** The same with a stack of several scrolls.

**Extends.** `ITEM-394`, `AI-1286`, `MENU-CAST-153`.

## Mission pack double click

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-570 | ROM1 and ROM2 EN pack actions require both usable and spell flags to aim. Ordinary spell weapons equip. A ROM2 scroll template can arm even with no cast tag, leaving the book index to choose the target test. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0822](../experiments/EXP-0822-unknown-rows/EXP-0822.md) |

### ITEM-570

In both games an admitted double click checks the client's flags at +8. Bits 1 and 0x10 together arm aiming. Bit 1 alone among those two sends one use by 0x22. With bit 1 clear the panel takes the equipment path, also 0x22. A spell first on a weapon does not by itself enable casting.

ROM1 R1033 starts flags at zero, sets class bits, then clears 0x10 at L16557 after the effect append. The panel L28065..9d selects aim, use (L17202) or equip (L17203). A priced ordinary scroll without cast follows ITEM-394. With neither usable bit nor class permission the class gate rejects it. A class-admitted custom record with bit 1 clear takes the equip branch even if it is a scroll. No server result is inferred for an invalid slot.

ROM2 L2.04805 masks a long packet by 0x60 before merging the template at L28066. EN itemname.pkt has 154 weapons (141 flag 2, 13 flag 4) and 58 kind-14 rows with 0x17. Thus a cast pair alone does not give a weapon either use bit. L28067..ad selects aim, use (L28068) or equip (L28069) after owner, class, action, quest and lesson gates. An admitted 0x17 scroll with no cast tag stores index +0x68 and −1 at +0x64 (L28070..97, R2-ENGINE-4707). Then L28071 reads the book table at L28072 using +0x60. At −1 the preceding mapped dword is zero. In sight a zero result sends 0x26 at the cell, nonzero sends 0x25 at a unit or nothing on empty ground (L28073..L28074, R2-ENGINE-7424). With a selected index the senders test +0x68 independently. The reset at L28075 skips clearing it when +0x64 is negative.

**Confidence.** High for these flags and branches. Medium for the click on a synthetic scroll.

**Unknown.** Which book index survives and the outcome of an invalid equipment slot. Run: both games, double-click a spell weapon, a non-spell scroll and a class-admitted scroll with bit 1 clear; watch +8 at L28065 or L28067, the outbound +9 and, for ROM2, panel +0x60.

**Amended.** EXP-0823, `ITEM-572`: the spell weapon part of this run was done once in ROM1 (EN, one Fire Arrow staff; Medium): it went on the hand and no spell was aimed. Not run: a non-spell scroll, a class-admitted scroll with bit 1 clear, ROM2.

## A weapon that carries a spell, used in the pack (EXP-0823)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-572 | ROM1: with flag bit 1 clear a double click in the pack goes the way of wearing. Seen once (EN, a mage, one Fire Arrow staff; Medium): it went on the hand, the old staff took its pack place, no spell was aimed. | High / Medium | ● active (branch candidate) | [EXP-0823](../experiments/EXP-0823-rom1-runs-11/) |

### ITEM-572

Readings `evidence/runs/readings.md`, "The staff".

- Client. The panel routine `R0240` tests bit 0x10 of the thing's flags and then bit 1 (`L28065`, `L28085`). With bit 1 clear it goes to `L28031`, the way of the equipment, whether bit 0x10 is set or not. A weapon has bit 1 clear
  (Medium: the flag was not read, the way taken shows it).
- Seen, EN, mission 10, a mage: a double click on a made staff with Fire Arrow as its first effect sent command 0x22. The figure held the staff, the old one lay in the same place of the pack, and the armed-spell words of the view were unchanged.

**Confidence.** High for the branch. Medium for the rest: one run, one staff, one mage.

**Unknown.** A weapon the unit's class may not use, a non-spell scroll, a class-admitted scroll with bit 1 clear, ROM2. Run: both games, double-click each of these in the pack; watch `+8` at `L28065` or `L28067` and the outbound `+9`.

**Extends.** `ITEM-394`, `ITEM-365`, `ITEM-570`: of the run that claim asks for, the spell weapon was done once in ROM1.

## A change of weapon in a blow (EXP-0837)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| ITEM-574 | ROM1: while the unit is drawn in a blow, shot or cast his client takes no weapon from the pack, lifts no weapon or shield off and puts none on. The wish is dropped. One lifted off before and let go over the figure comes off. No server test. | High / Medium | ✔ promoted (branch candidate) | [EXP-0837](../experiments/EXP-0837-mage-skill-swap/) |

### ITEM-574

The test reads the drawing state `+0x74` of the selected unit: 3 a blow, 7 a shot, 8 a cast. It stands at three places, and a census finds no fourth (`statecensus.txt`).

| Act | Routine | When refused |
|---|---|---|
| take a weapon out of the pack, by a drag or a double click | `R1264` (`L28205`) | nothing is taken, nothing is sent |
| lift off the figure, by a drag or a double click | `R0339` (`L11912`), places 0 and 1 | the same |
| let go over the figure, a thing already in the hand | `R0240` (`L28206`), places 0 and 1 | it goes to the pack by `R0242` |

- Place 0 is the weapon, place 1 the shield. Armour and jewels are free at any time.
- Shield. The first test asks for a class nibble of the item word below 2, and the place on the figure is that nibble less 1 (`L28207..L28208`): it holds for a weapon only. A shield can be taken into the hand in a blow; the figure then refuses it and it goes back to the pack.
- The double click in the pack (`L09947`) runs the first row and, if it got the thing, the third.
- No stored wish. The refusing branches write no field; the player must do it again.
- The third row still sends message 0x22, from the thing's old place to the pack (`L00211`). A weapon lifted off the figure before the blow and let go over it during the blow therefore comes off the body at once.
- Letting a held thing go over the pack or the ground (`L17201`) has no such test.
- How long. The message of a blow, a shot and a cast loads the counter `+0xa0` with the length of the drawn run of his class (record `+0x68`) and the action 3, 7 or 8 (`L02509`, `L02511`, `L05324`). The draw step copies the action to `+0x74` while the
  counter is above 0 and writes 0 after it (`L02484`, `L02480`). So the time is the run on the screen (12 to 25 for the classes of `ANIM-775`), not the server's countdown. In the rest of the recovery the change is taken.
- Server arm `L24826..L03270`: no test of action, phase or countdown. What it gets it does in the same step; the running blow then ends with the new weapon (`ANIM-775`, `ANIM-789`).
- Keys. The key routine `R0819` calls neither of the three. F5 to F8 choose spells (`AI-1282`).

**Confidence.** High for the three tests, the branches, the counter and the server arm, each read whole; drops refused in play are in `ANIM-775` and `ANIM-789`. Medium that no key changes a weapon: the key routine was read through the function registry and its senders of 0x22, not every window's own keys.

**Unknown.** A class whose server wind-up is longer than its drawn run, where a change before the release would be taken. Run: compare `+0xa0` with the actor's `+0x6c` at each message of a blow.

**Extends.** `ANIM-775`, `ANIM-789`, `ITEM-WEAR-057`. **Builds on.** `ANIM-STATE-002`, `AI-1282`, `MENU-460`.
