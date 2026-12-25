# Item fields and definitions

[Reference](format.md)

## Structure

Carried source-code 2 transfer to the city table subtracts signed16 unit weight
times unsigned16 detached count from the inventory load, then inserts into the
tray container. A partial quantity invokes the Item split virtual; insertion's
`vt+50` is Item stackability, not actor derive. The carrying actor has no
direct stat recompute in this dispatcher arm. This protocol result does not
close the ordinary UI partial-pickup gesture or notification callback effects
(`SAV-CITYMOVE-512`).

```
Item      0x50 : Token          vtable L04580 (27 slots)   defs <- Data.bin "Magic Items"
  Armor   0x68 : Item           vtable L04581              defs <- Data.bin "Armors"
  Shield  0x68 : Item           vtable L04582              defs <- Data.bin "Shields"
  Weapon  0x84 : Item           vtable L04583              defs <- Data.bin "Weapons"
Sack      0x44 : Token          vtable L04622 (19 slots)
container 0x24 : CObList        no vtable of its own; one per actor and one per sack
```


## Item fields

Only class Item bounds its definition lookup by the collection size; Armor,
Shield and Weapon index their collection unchecked. The shared bounded lookup
that ITEM-DEF-002 described is partially retracted for those three classes.
Neither item lookup extends unchanged to actors. Unit uses its saved Units row
without a bounds check; exact Humanoid leaves a null definition; Human uses
its saved Humans row only below type 33, otherwise row 5. Its saved row byte
is not rewritten. Two rules are known to change with row 5, the dying time of a mage hero
and the pack of a person from an NPC row. — SAV-1088, ITEM-DEF-002, SAV-ACTORBIND-544, SAV-2198

Only the fields this specification pins. `+0x00..+0x3b` is the `Token` base, whose head
`R0950` serializes as `SAV-TOKEN-034`'s 37 bytes.

| Off | Type | Meaning |
|-----|------|---------|
| +0x08 | u32 | flag word; ORed together when two stacks merge |
| +0x0c | u8 | index of this item's row in its class's `Data.bin` collection |
| +0x14 | ptr | owning `Player` — stamped by the shop tray's destination-4 arm (`SHOP-TRAY-025`, partially retracted for universal splitting; the ownership stamp stands) |
| +0x1c | i32 | price (`SHOP-PRICE-011`); the `Token` "value" slot |
| +0x20 | — | ordered `CObList` of 0x48-byte Effects (`ITEM-EFFOBJ-072`) |
| +0x3c | ptr | the resolved definition row; re-derived on every load, never stored |
| +0x40 | u16 | packed item code; shelf spell id belongs to Effect+0x40, not this field (`ITEM-VALUE-115`) |
| +0x42 | u16 | **stack count**, default 1 |
| +0x44 | u8 | item kind; MagicItems prefix classification writes `3` Potion, `4` Scroll, `5` Book, otherwise 0. Literal 3 forces stackable |
| +0x45 | u8 | **Shapes row index** (the quality tier) — `R0956`, looked up by the tier string, the **5**-row table; entry 0 is `Common`, whose `@.damage` is 0.2 |
| +0x46 | u8 | **Materials row index** — `R0957(name)`, the **16**-row table; entry 0 is `Iron`. The `Armor` constructor bounds this one, not `+0x45`: the byte at object offset `+0x46` is read at `L13009` and compared with `0xf` at `L13010` |
| +0x47 | u8 | serialized, unread |
| +0x48 | u16 | `ftol(shape.MagCap × material.MagCap)` — the only fill value taking no column |
| +0x4a | i16 | **per-unit weight**, default 1; `ftol(col3 × shape.weight × material.weight + 0.5)`; the sign of col3 is not tested, so -1 stores 0 or a negative word (`UNIT-487`) |
| +0x50 | u8 | slot (`Armor`/`Shield`) or runtime column 11, else the literal 1 (`L04087`) |
| +0x52 | u16 | **to-hit bonus** — `Weapon::Equip` adds it to the actor's to-hit modifier `+0xe6` |
| +0x60,+0x61 | u8 | damage `(base, spread)`; see [item formulas](effects.md) |
| +0x6a | u16 | defence bonus (`#.deIrnce`) — added to the actor's `+0xfe` |

`IsStackable` = `vt+0x50` = `R0927`, inherited unchanged by all three subclasses:

```
stackable(item) = (item.kind == 3) || (item.effects.count == 0)
```

Splitting `qty` off a stack of `n` (`R0095`):

```
if n <= qty:  the whole element leaves the container
else:         n -= (qty - 1); detached = item->vt+0x40(); detached.count = qty
```

The four detach-one virtuals invoke their concrete copy constructor. Copy walks the source effect
list in order and allocates a fresh Effect for every node. Weapon copy also reconstructs a fresh
owned Spell from the source Spell id. One exception matters to persistence: base Item copy omits
serialized byte `+0x47` without first running the default Item constructor, so a clone/split leaves
that byte indeterminate (`ITEM-EFFSPLIT-074`). No constructor stores it either, and only the serializer reads or writes it (`ITEM-374`, High / Medium).


## Magic-item value

`R1005` initially copies an ordinary `MagicItems` row's parameter 0 to `item+0x1c` as a
signed `i32`, without a sign branch at assignment. Scroll and Book are name-derived exceptions:
Scroll sums spell-derived kind-41 values and falls back to parameter 0 only when the sum is zero,
while Book reads only the first Effect's spell value, or zero when empty (`ITEM-VALUE-115`). Mission
40's `Quest Item31` therefore leaves construction at 10,000 from its row, not from an enchantment.
The later descriptor path does treat `item+0x1c == -1` specially; the assignment rule is not a
global denial of sentinel semantics (`ITEM-MAGVAL-090`, whose Book list-traversal clause is
retracted; `ITEM-WEAR-058`, `ALM-M40-074`).

For an ordinary Scroll, each kind-41 Effect contributes
`trunc(S*2^(log(1+p/30)/log(1.2))/50)`, where S is Spells parameter 20
and p is the signed16 word at Effect+42. The spell id is also signed16.
Each term is truncated before signed32 accumulation; a zero total selects
the MagicItems parameter-0 fallback. The named complete value body has no
power clamp or upper-price cap. Invalid ids, exceptional logarithm inputs,
integer overflow and exact native floating boundaries remain Unknown.
The generated-stock price override is separate. — ITEM-191. A map scroll takes the power word of its
type-9 record; its price has no cap in the general-item body (overflow and p <= -30 Unknown, `SHOP-163`).

EN and RU mission81 place one matching Protection from Fire Scroll in loot
record 11 element 1: code 0x0e10, row 16, owner 0, cell (8,8), link 35,
spell 5, power 99. Its Spells scalar is 800. The linked Effect is appended
before the general value virtual runs and before ground/actor destination
selection. The named local price path has no mission-number condition;
the complete fresh native lifecycle remains Medium. — ITEM-192

Three named exact-framed SAV witnesses carry the same code, count 1 and
single kind-41 spell/power pair 5/99, with stored price 4,096. Two Items
are held by Human records and one by a Sack. Their producing program and
acquisition history remain Unknown. — ITEM-193

Base Item LOAD restores stored price first through Token, then loads the
Effect list and scalar tail, then binds its definition pointer. The complete
direct archive bodies call no general value method and preserve a stored
override at that boundary. Transitive callbacks and later gameplay remain
Unknown. — SHOP-142

The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)
