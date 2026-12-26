<a id="item--the-item-its-container-and-the-sack--specification-partial"></a>

# Items, equipment and sacks

Items bind definition rows to instance fields and optional Effects. Containers
and equipment slots retain object identity; movement commands transfer those
objects. Sacks attach containers to map cells. — ITEM-CLASS-001,
ITEM-CARRY-015, ITEM-EFFGRAM-070, ITEM-EFFSAVE-077

The double-factor ladder and damage column in ITEM-SCALE-017 and
ITEM-DMGCOL-018 are retracted; use ITEM-LADDER-019 through ITEM-WEAPCOL-021.
No live reader of Weapons Shape, Material, Slot, absorbtion or Other
Parameter was located in the scanned population (every call of the two
element accessors and the two inline scans, on `rom.exe`); absence beyond it
is Medium and the Unknown of ITEM-231 remains (ITEM-219, ITEM-231). The meaning of item+0x47, producers of item+0x44
outside the specified constructors, and the transition to actor tick state 2
remain Unknown. Stock generation and pricing are in [SHOP](../shop/format.md).

## Object and transfer model

| Object | Runtime size | Definition source |
|---|---:|---|
| Item | 0x50 | Magic Items |
| Armor / Shield | 0x68 each | Armors / Shields |
| Weapon | 0x84 | Weapons |
| Sack / container | 0x44 / 0x24 | Container ownership and map-cell attachment |

Construction binds a row, tier and material, computes item fields and parses
Effects. Equip/unequip applies the per-class and per-Effect rules. Transfers
move whole objects or split quantities while preserving the specified owner,
container and load updates; death and authored loot feed sack creation.
Archive field order is linked through each object's persistence contract.
— ITEM-CLASS-001, ITEM-CARRY-015, ITEM-EFFGRAM-070, ITEM-EFFSAVE-077

## Reference map

| Reference | Contents |
|---|---|
| [Weapon rows and identity lookups](weapon-row.md) | Authored cells, columns without a live reader, resource keys and mask checks; ITEM-219, ITEM-231 |
| <a id="at-a-glance"></a><a id="the-item-record"></a><a id="structure"></a><a id="item-fields"></a><a id="magic-item-value"></a> [Item fields and definitions](fields.md) | Class sizes, row binding, instance fields and price |
| <a id="equipment-cell-effects-item-effgram-070item-effsave-077"></a><a id="a-weapons-numbers--R0856"></a><a id="an-armours-and-a-shields-numbers--R0890-R0888-item-armfill-032"></a><a id="what-equipping-an-armour-or-a-shield-does-item-armfold-033"></a><a id="the-weapons-rows-columns"></a><a id="a-weapons-own-damage-line"></a> [Equipment grammar and item formulas](effects.md) | Effect syntax, scalar targets and item formulas |
| <a id="the-container"></a><a id="containers"></a><a id="whole-object-transfer-and-serialized-state"></a><a id="equipment"></a><a id="equipment-transfer-boundary"></a><a id="weapon-borne-spell-state-item-caststate-056"></a><a id="the-wear-rule-item-wear-055-item-wear-057"></a><a id="equipment-named-by-a-humans-row"></a> [Containers and equipment state](equipment.md) | Containers, slots, suitability and weapon-spell state |
| <a id="what-an-item-is-called--the-display-name-item-dispname-036item-namelimit-042"></a><a id="what-an-item-looks-like--item0x40-item-appear-023-item-appear-024"></a><a id="display-names-item-dispname-036item-namelimit-042"></a><a id="appearance-field-item0x40-item-appear-023-item-appear-024"></a><a id="the-registry--which-items-have-a-picture-item-pict-046item-pict-052"></a> [Names and pictures](appearance.md) | Name construction and resource lookup |
| <a id="moving-an-item--command-0x22"></a><a id="what-crosses-a-mission-boundary"></a><a id="move-command-0x22"></a><a id="carried-potion-and-scroll-activation"></a><a id="persistence"></a><a id="mission-boundary-transfers"></a><a id="document-access-item"></a> [Transfers, activation and persistence](transfer.md) | Move/use commands and save/mission transitions |
| <a id="the-sack"></a><a id="where-a-sack-comes-from"></a><a id="sacks"></a><a id="death"></a><a id="sack-producers"></a><a id="authored-staffs-dragons-and-death"></a> [Sacks, death and loot](sacks.md) | Map loot, corpse drops and sack lifecycle |

Runtime member offsets identify original in-memory fields. Wire offsets and
byte order are stated separately in the relevant layouts.

The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

## Readings of routines without a claim, part t (first game)

- First game: loot that names a unit by a number no unit on the map has makes the loader read near address 0 when the record holds a valid item (crash Medium). Number 0 means a sack on the ground (ITEM-498, High / Medium).
- First game: an empty `Data.bin` row has no name and no number list. Weapon, armour, shield and magic item makers by code do not refuse row 0 and read near address 0 (crash Medium); building and spell makers refuse it (DAT-141, High / Medium). The makers of armour, shields and weapons by name refuse an unknown name before they read a number (ITEM-546).
- First game: a pack joins two pieces when both stack and their codes are equal, without a look at effects. The shelf compares the effects of pieces that do not stack, in order. Counts are 16-bit and wrap at 65,536 (ITEM-499, High / Medium).

## Additional branch conditions

In both games an admitted double click checks the client's flags at +8. Bits 1 and 0x10 together arm aiming. Bit 1 alone among those two sends one use by 0x22. With bit 1 clear the panel takes the equipment path, also 0x22. A spell first on a weapon does not by itself enable casting. (ITEM-570)
