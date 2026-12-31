# Stock and generation

[Reference](format.md)

## Structure

### Actor state across trade boundaries

The carried-to-table arm changes containers and Item ownership without calling
the actor load helper (`SAV-CITYMOVE-512`). Sale completion calls that helper
on the requested actor after purse/tray updates. It compares truncating signed
quotients of stored old and refreshed load over stored capacity; only a changed
quotient dispatches Human derive. Zero capacity is not guarded in the helper
(`SAV-CITYSALE-513`). Individual return calls the same helper, while bulk
clear/leave uses a separate return loop without that call in its direct path.
Notification/destructor aliases remain outside the bounded no-call observation
(`SAV-CITYRETURN-514`).

```
placement (ALM type-4, kind 34 or 35)
  |
  |  R0489:  new Shop(0x74)                       ; Shop : Building : Token
  |                 cap = (i16)rec+0x06 * 1000  -> Shop::SetCap
  v
Shop                             +0x6c -> CMultiShopTemplate (0x98)
                                 +0x70 =  the value cap (ctor default 10 000 000)
CMultiShopTemplate               +0x04 =  OPEN CUSTOMER count  (the generator's gate)
                                 +0x08 =  pending-restock counter
                                 +0x0c =  4 x CMultiShopShelf(0x1c), codes 1, 2, 4, 3
                                 +0x7c =  CObArray of open CMultiShopInstance (count at +0x84)
                                 +0x90 =  the value cap, copied from Shop+0x70
                                 +0x94 =  the owning object the per-instance tick passes on
CMultiShopShelf                  +0x00 vptr  +0x04 code  +0x08 CArray of items
CMultiShopInstance (0xa0)        one per customer: +0x04 the same 4 shelves,
                                 +0x74 customer, +0x78 the tray list; max 250 open
```


## Where a shop comes from

`Shop` is instantiated at exactly three sites in the image:

| site | provider |
|---|---|
| `R0489`, the ALM type-4 walker | one `Shop` per placement whose `kind` is `0x22`/`0x23` |
| `R1705` | a placement-new into the **static** object at `L09667` |
| `R1702` | the MFC `CreateObject` thunk — no direct caller; reached through `CArchive` |

The shop-by-id resolver `R1707` returns the static object when `server+0x14c != 0` and
otherwise takes the first building within distance 2 of the actor's position less one
cell on each axis, behind an `IsKindOf(&Shop)` guard (`SHOP-202`). **Both
providers yield the same class and the same state block**, so everything below is shared
(`SHOP-ENTRY-003`).

**`server+0x14c` is the single-player condition**, and it decides which of the two you get
(`SHOP-ENTRY-016`, partially retracted: only its count of the flag's writers):

```
map type-0 +0x70  (participants; 1 on 56/56 campaign maps, 4/8/12/16 on loose ones)
   -> map+0xd4
   -> server+0x0c  = (participants > 1)          ; "multiplayer"
   -> server+0x14c = (server+0x0c == 0)          ; "single player"
   -> R1707: if (server+0x14c) return &static shop, WITHOUT reading the id
```

Consequence a consumer must reproduce: **on a campaign map, a shop placed on the map is
built by the ALM walker and can never be opened.** Exactly one shipped campaign map has such a
placement (`scn:120.alm`, id 35, cap 100 000). The map arm of the resolver is the multiplayer
path and nothing else.


## The one per-shop parameter

A shop takes exactly **one** number from outside — the **upper bound on the value of an item
the generator may stock**, `Shop+0x70` → `CMultiShopTemplate+0x90`. Each provider fills it its
own way, and the two are **not** the same arithmetic:

| provider | source | arithmetic |
|---|---|---|
| map placement (multiplayer) | type-4 word at file `+0x0c` (in-memory `rec+0x06`) | `(i16)rec+0x06 × 1000` (`SHOP-CAP-004`) |
| the static town shop (campaign) | `scenario.reg` `[Mission<n>] ShopMaxPrice` | **verbatim, no multiplier** (`SHOP-MISSION-018`) |

Shipped map range, EN root, 50 placements: 23 distinct words, caps **4 000 … 10 000 000**. The
constructor default (10 000 000) is also the largest shipped value; it is not the typical one.

### The campaign chain

1. The key `ShopMaxPrice` in `[Mission<n>]` of `scenario.reg` inside `scenario.res`; when absent the getter's default is 0.
2. `R1297` stores it into the mission record at offset `+0x14` (store at `L09696`). The record is embedded at `campaignScreen+0x548`.
3. Its only two readers, at `L09712` and `L13019`, read it through `obj+0x55c`; nothing writes it.
4. `R1670` builds the staging command at `L02444`: `cmd+0x09 = 0x3f` (`L09697`), `cmd+0x0e = ShopMaxPrice` (`L09698`), and `cmd+0x0a = ShopMinPrice` (`L09702`), which is packed and never read.
5. `R0061` case `0x3f` runs only when `server+0x0c == 0`, so single player only. It reads `cmd+0x0e` (`L09699`), applies `Shop::SetCap` on the static town shop at `L09667` (`L09668`) and then `Shop::Generate` (`L09669`).
6. `L06070` stores the value in `shop+0x70`; `L09700` copies it to `template+0x90`; it becomes the generator's maximum.

The shipped ladder is strictly increasing and **two missions ship no key at all**, so their
ceiling is the loader's own default, 0. No sub-mission section carries either shop key. **Those
two missions are also the two during which the town cannot be entered, so ceiling 0 never
reaches a shop the player can open** — see *When the ceiling is applied*.

```
Mission10  Mission20      (no ShopMaxPrice)          ceiling 0
Mission30 …150            1000  3000  7000  10000  30000  70000  100000
                          300000  700000  1000000  3000000  7000000  10000000
ShopMinPrice, same order  0 0 0 0 0 300 400 500 500 600 800 1000 2000 3500 5000   ; never read
```

**`ShopMinPrice` has no consumer.** The window's lower bound is the literal `0` at every site
that sets it, so a consumer must not implement a rising floor: the campaign raises a ceiling,
it does not move a band (`SHOP-MISSION-019`). What the constant 0 does do is exclude
`Data.bin`'s negative-price sentinels — the deleted `rem` weapon row and 25 `"Quest …"` magic
items, all `-1`.


## When the ceiling is applied

Command `0x3f` is sent from **exactly two** places, and neither is a mission's start
(`SHOP-TOWN-022`).

A sale on a mission's shop page puts the item into the same template the town page copies, so it
is on the shelves until the next generator run; the homecoming command `0x3f` is one (Medium for other routes
into the town) (`SHOP-195`).

```
(a) end of a mission -- R0701, message 0x41d, campaignScreen+0x6bc == 2
      R1317                 switch to the global-map view
      L07487 R1411        record+0x110 (AutoGetMission) != -1 ?
                                     yes -> load THAT mission's record, travel to its map
                                            object, SEND NOTHING
                                     no  -> fall through
      L09711 R1414        the finished mission was main -> advance record+0x04 by 10
                                   and LOAD the next mission's record; else delete the
                                   completed sub-mission
      L07503                     travel to global-map object 0 (the city)
      L09712 / L09713          read record+0x14 / +0x10 -- of the record as it is NOW
      L13020 R1670        build command 0x3f

(b) load game -- R1284, one caller (message 0x419)
      R1578                 the save's [CurrentState] InBattle
        != 0 -> R0099(1), resume the battle, SEND NOTHING
        == 0 -> L09714 R1670, then PostMessage 0x42e (enter town)
```

Three consequences a consumer must implement:

1. **The ceiling is the *upcoming* mission's.** Finishing main mission *N* caps the town shop at
   `[Mission(N+10)] ShopMaxPrice`, because `R1414` has already loaded that record.
   Finishing a *side* mission leaves the record alone and re-sends the same value.
2. **Every homecoming re-rolls the stock**, because the `0x3f` arm does `Shop::SetCap` **and**
   `Shop::Generate` unconditionally in single player (`SHOP-LIFE-013`).
3. **Before the first homecoming there is no stock.** Single-player `Shop::Generate` has no other
   caller, and a new campaign goes hero creation → `0x42f` → mission 10 without a town.

The campaign's own routing, from `scenario.reg` and `rom.exe`. Before the last
mission only the end of mission 10 skips the town. (`REG-SCN-063`, partially retracted: its clause on
mission 20; see `TAVERN-106`)

```
new campaign      R0757 -> R0755(10); hero creation; PostMessage 0x42f (battle)
Mission10 ends    [Mission10] AutoGetMission = 20  -> straight to mission 20, no town
Mission20 ends    no AutoGetMission                -> town; record advances to Mission30
                                                      SetCap 1000 + Generate  <- the first ever
Mission30..150    13 town visits, ceilings 1000 ... 10 000 000
Mission150        LastMission = 1
```

`AutoGetMission` (default **-1**, `L07483`/`L07484`) ships **once** in the whole campaign, and
`LastMission` (default 0) once. Values identical in the live, EN and RU roots.

A fourth, owner-supplied pre-release data root ships `LastMission=1` **twice** — `[Mission90]`
and `[Mission150]`, against EN/RU's `[Mission150]` alone — while keeping the same 24-section
chapter structure (`REG-INNSTAGE-117`). `record+0x11c`'s reader was never located on any root, so
no runtime consequence is claimed for the second occurrence.


## The stock lifecycle

The generator `R1500` is the only one in the image, and it **clears before it fills**:
after its gate it calls `R1501`, four passes of `R1502`, each of which destroys
every element of a shelf and then `RemoveAll`s the array. It is never an append.

Its gate is `template+0x04 < 1` — **"no customer currently has the shop open"**, not "the
shelves are empty". `+0x04` is incremented by `CMultiShopTemplate::CreateInstance`
(`R1498`) and decremented by the instance destructor (`R1499`).

```
single player   city-screen command -> Shop::SetCap(cmd+0x0e) ; Shop::Generate   (unconditional)
                => the stock is rebuilt every time that command runs

multiplayer     Shop vt+0x14 -> R1725, gated on server+0x0c != 0:
                    if (server+0x00 % 180 == 0) { template+0x08 += 1; TryRestock(); }
                TryRestock (R1709):
                    if (template+0x08 > 0 && template+0x04 == 0) { Generate(); template+0x08 = 0; }
                and the customer-leaves path R1723 calls TryRestock as its last act
                => a request raised while someone is inside is held, and fires when the shop empties

either way      Shop::Open -> if the shelves are empty, Generate() first, then create the instance
```

Reached from `Shop::Open` (`R1708`), `Shop::Generate` (`R1710`) and
`R1709` — three callers, 0 in orphan code (`SHOP-GEN-005` (partially retracted), `SHOP-LIFE-013`,
`SHOP-LIFE-014`).

Opening the shop calls the generator only when the first shelf is empty
(`R1708` tests the size of the array of the first shelf, `this+0xc`) and
nobody is inside. A direct-call and code-pointer census over the decoded image
finds no other route to the generator than the three sites above. No Sleep
action was found in the tavern handlers read, and the use arm of a map inn
Building has no branch that reaches a store or message; no inn action is read
to reach the generator, and the senders of the caller at `L19123` are
unsearched. — SHOP-173, TAVERN-LINES-022, TAVERN-047, TAVERN-049

### Persistence

**Nothing of the stock is saved.** `Shop::Serialize` (`R1726`, MFC vtable slot `+0x08`,
whose only reference is that slot) writes `Building::Serialize` plus one `int` — `shop+0x70`,
the value cap — and never touches `shop+0x6c`. `CMultiShopTemplate` does not override
`Serialize` at all: its slot `+0x08` is the `CObject` no-op stub `R0530`. A loaded game
therefore starts with an empty shop (`SHOP-SAVE-015`).

| shelf | code | drawn | source | second stage |
|---|---|---|---|---|
| 0 | 1 | 100 | `Data.bin` Shields (`L04591`) + Armors (`L04589`) whose class field is not 3..5 | — |
| 1 | 2 | 100 | `Data.bin` Weapons (`L04593`) whose `sutableFor` has bit 0 | — |
| 2 | 4 | 20 | Shields + Armors + Weapons, without the two class tests | **enchantment required** |
| 3 | 3 | `rand(1..8)` | `Data.bin` **Spells** (`L05046`), via `R1036` — two subtypes `0x2a`/`0x29` priced from param slots `0x15`/`0x14` | — |

Then six literal potions are appended by name — `Potion Health Regeneration`,
`Potion Medium Healing`, `Potion Big Healing`, `Potion Mana Regeneration`,
`Potion Medium Mana`, `Potion Big Mana` — each at quantity `rand(1..50) + 50`.

### The candidate pool

For a collection and a tier, `R0963` walks the entries (index from 1) and, per entry,
the 16 bits of the `u16` mask at `entry+0x1c + 2·tier`. Each set bit is a candidate
`(tier, materialBit, shapeIndex)`, admitted iff

```
v = ftol( param[2] * Materials[m].+0x30 * Shapes[t].+0x30 )      ; L07835..L07838
min <= v <= max          ; min = 0 at every site that sets it, max = template+0x90
```

`param[2]` is the entry's `Price` column; `Materials` is `L02110` (16 entries, indexed by the
mask bit) and `Shapes` is `L04635` (5 entries, indexed by the tier); `+0x30` is double #2 of
the 0x48-byte block those entries carry at `element+0x20` (`R0689`). **So the window
bounds the item's own price** — the same product `item+0x1c` is built from, minus its `+0.5`
(`SHOP-POOL-021`; `SHOP-POOL-006`'s base-only reading is retracted). The five masks × 16 bits
are `DAT-OBJ-002`'s "+10 raw bytes" on an armor/shield/weapon entry. The item stores the triple
at `+0x45` (tier), `+0x46` (material), `+0x0c` (shape).

Every generator call asks for tier `5`, which `R1714` reads as **all five**, `0..4`.

Measured over the EN `Data.bin` (`tools/placedb -mode shopwindow`): **367** mask-admitted
triples, values `[0 … 768 000]`; six entries are masked out at every tier (`BareHands`, `rem`,
`Sonic Beam`, `Flame Thrower`, `Boulder Thrower`, `Plasma Sword`). Admitted per campaign
ceiling: `0 → 4`, `1000 → 142`, `3000 → 172`, `7000 → 214`, `10 000 → 236`, `30 000 → 286`,
`70 000 → 318`, `100 000 → 330`, `300 000 → 354`, `700 000 → 365`, **`≥ 1 000 000 → 367`** —
i.e. the ceiling stops discriminating from `Mission120` on (`SHOP-MISSION-020`, partially retracted).
The equipment-window census stands; its consumable stack law and ceiling-0 campaign picture are
withdrawn. **The `0 -> 4`
row is arithmetic about a state no player reaches** (`SHOP-TOWN-023`): the campaign never opens
the town while the ceiling is 0, and until the first homecoming the static town shop has been
neither capped nor generated, so it is empty rather than four-item.

These are window counts. The armour and weapons shelves apply one more test, below.

### Shelf tests after the window

After the window `R0963` constructs the item and, on the armour and weapons shelves only
(collector mode 1 or 2, not 6), deletes it instead of adding it when (`SHOP-118`):

- it is a Weapon whose `sutableFor` (parameter 15) has bit 0 clear: Staff and Shaman Staff;
- it is an Armor whose packed class field, which is the row's `Slot`, is 3, 4 or 5: Ring and
  Amulet.

Shields have no test. The order per candidate is: shape (outer, 0..4), row from 1, material bit
0..15, mask bit, window floor, window ceiling, construction, class test, add. Of the later
stages, those read remove no code: the draw is `rand(0..count-1)`, the add merges equal stackable
items, the two sorts are `qsort`, and `R2111` only sets the stack size. The Magic Items
shelf alone rejects a drawn item, when no first effect is possible. Three callees of the draw were
not read: the clone `vt+0x40`, the transfer `R2184` that moves the drawn list into the
shelf, and `R1721`, which empties the drawn list afterwards.

Staff, Shaman Staff, Ring and Amulet therefore reach only the Magic Items shelf. Two of their codes
cannot take a first effect there either: `0x0502` (Common Iron Amulet, MagCap 0, named
`Magic Beard`) and `0x1502` (Common Bronze Amulet, MagCap 3, named `Beard`). MagCap 0 fails the
selector's positive-MagCap gate; MagCap 3 is below cost × minimum for every kind of the fighter
slot-5 column, whose smallest is 10. Neither test reads the ceiling, so the generator never shelves
either code, on EN or RU, at any ceiling (`SHOP-119`).

Over the 416 legal codes of each root (367 equipment triples and 49 `MagicItems` rows), at any
ceiling of at least 1 000 000 the read stages can hand the shelf transfer 128 weapon, 204 armour,
245 Magic Items and 16 consumable codes; the unread transfer is the only place a shelf could
differ. 365 of the 367 equipment codes reach some shelf. 33 `MagicItems` rows never do:
seven potions and the 26 `Quest` items. EN and RU agree row for row. The Magic Items figure models
first-effect feasibility and is graded lower than the others (`SHOP-120`).

| shelf test input | installed field or constant (`SHOP-121`) |
|---|---|
| rows, mask, `Price`, `Materials`/`Shapes` price double | installed, `Data.bin` |
| shapes 0..4, materials 0..15, floor 0, counts 100/100/20/`rand(1..8)` | constant |
| ceiling | installed, `scenario.reg` `ShopMaxPrice` or the map shop's cap |
| Weapon test | installed `sutableFor`, constant bit 0 |
| Armor test | installed `Slot` (read for 0..12; above 12 the class field is not written), constant range 3..5 |
| first effect | installed MagCap doubles, `Magic` columns, `Spells` parameter 20; constant cast spell ids |
| Book / Scroll | installed `Spells` parameters 21 / 20; constant id ranges and names |

`R1713`'s kinds **3, 4 and 5** — the Magic-Items pools filtered by the names `Potion`,
`Scroll`, `Book` — are reachable only from `R1712`, which has **0 callers**. The four
wrappers the generator uses pass kinds 1 and 2 only.

### The draw

`R1711(n, k, dest)` picks `n` candidates uniformly with replacement (retry budget
`10 n`), clones each, and sets a stack size: `1` if the item's `vt+0x50` is false, else
`rand(1..k)`. For the armour and weapon shelves `R2111` then overrides it **from the
tier**: `rand(1..8)`, `rand(1..4)`, `rand(1..2)`, `1`, `1` for tiers 0..4.

The **consumables** pool is different (`SHOP-CONSUME-073`, `SHOP-CONSUME-074`). `R1036`
constructs named Book templates with a kind-42 Effect and named Scroll templates
with a kind-41 Effect. The spell id is Effect+0x40; Item+0x40 remains its packed
item identity. Books use Spells parameter 21; Scrolls use parameter 20 as base
price. Both test that unscaled price against the inclusive window.

For Scrolls, `n = min(100, 10·floor(max/base))` and `power = rand(1..n)` go to
**Effect+0x42**, not the Item count. Stored Item price becomes
`base*(floor(power/10)+1)`, with no second ceiling test. Both loops consider
ids1..27; only ids2..5,7..10,13..16,19..26 construct Books. Slow28 is excluded.

The later draw copies each admitted Book once, then draws 1..8 additional
candidates. These effect-bearing Books/Scrolls are non-stackable and each copy
has count 1; copy preserves stored price without recalculation. Finally the
caller adds six explicit Potions (health/mana regeneration, medium and big
health/mana restoration), each with a separate count 51..100. These six additions
have no price-window test. The Scroll-power law and Potion-count law are not
interchangeable.

### The enchantment stage

Only the Magic Items shelf demands this second stage. Its complete base pool is 367 mask-admitted
triples on each preserved root: 193 Armor, 36 Shield, and 138 Weapon. The two listings are
row-identical. Tier and material choose the base triple, base price, and MagCap; they do not choose
an effect tier.

The 50-row `Magic` collection holds 24 cumulative endpoint columns: fighter slots 1..12 followed
by mage slots 1..12. For fighter flag `C` and equipment slot `s`, the endpoint parameter is
`s+3+(1-C)*12`. The selector draws inclusive `1..finalEndpoint`; kind `k` wins when
`endpoint[k-1] < draw <= endpoint[k]`. Positive endpoint differences are weights. The complete
table has 331 positive class/slot rows; the shipped shelf pool reaches 273 of them and 36 distinct
kinds. Weapon is slot 1, Shield slot 2, and Armor uses the definition's own slot. `UsableBy` does
not filter this selector (`SHOP-EFFPOOL-061`, `SHOP-EFFWEIGHT-062`).

For a non-cast kind with cost `c`, declared range `a..z`, budget `B`, and remaining MagCap `M`:

```text
capMax     = trunc(M/c)
budgetMax  = trunc((70/c) * log base 1.5 (B/(50*M) - 1))
payloadMax = min(capMax, budgetMax, z)
```

Non-positive `B` or `M`, or `payloadMax<a`, returns null without selecting another kind. Otherwise
the payload is `max(rand(1..payloadMax),a)`, worth `payload*c` points. Damage kinds 44..48 first
consume and discard that common draw, cap the maximum at 255, then draw byte base `1..max` and
byte spread `1..floor(max/2)`; their point value is `(base+spread)*c` (`SHOP-EFFPAY-063`,
`SHOP-EFFRANGE-064`).

`castSpell` draws Stone Curse or Drain Life for a fighter, and Fire Arrow, Lightning, Prismatic
Spray, Stone Curse, or Drain Life for a mage. With spell scalar `S`, it requires
`r=log base 2(B/(10*S)) > 0`; the power maximum is
`min(100,trunc(30*(1.2^r-1)))`. Fighter cast uses `currentPrice*10` as `B`. All ten mage-only
weapon triples take the forced-cast arm with
`B=min(2*ceiling-currentPrice,currentPrice*100)` (`SHOP-EFFCAST-065`).
A weighted draw that lands on `castSpell` for a mage item (class flag 0) replaces the offered budget by
`currentPrice*100` before the payload routine, and for a fighter item by `currentPrice*10` (`SHOP-156`).
Only a mage item whose byte `+0x44` is 2 goes to the forced loop; every other mage item takes up to three
weighted draws, the second behind a 50 gate and the third behind a 25 gate (`SHOP-157`).

For summed non-cast points `N`, the price addition is
`trunc((1.5^(N/70)+1)*N*50)`. Each retained cast adds
`trunc(10*S*2^log_1.2(1+power/30))`. The nonlinear helper receives the
constant base first and the computed exponent second. After every append the stored price is clamped to
9,999,999, and the next call recalculates `2*ceiling-currentStoredPrice`. The final ordinary path
debits MagCap by `N` (`SHOP-102`, `SHOP-EFFPRICE-066`, `SHOP-EFFCAP-069`). The former nonlinear
formulas in `SHOP-EFFPRICE-066` are partially retracted; aggregation, retained-cast additivity,
upper clamp and subsequent budget reads stand. The separate cast addition is the Weapon's; Armor and
Shield test no kind and add a castSpell Effect's power to `N` (`SHOP-158`). A map item's kind-1 Effect adds 0 points and its price takes the same bodies, with no lower clamp read in the armour, shield and weapon bodies (Medium for the shown price; no shipped map was checked for such an Effect) (`SHOP-163`).

For a text-authored cast, the suffix's leading plus/digit run supplies a
decimal i32 that narrows to the power word, then pricing sign-extends it.
Valid powers 0..100 are preserved; missing suffix yields zero. This parser
has no 1..100 clamp. The generator's random power bound above is a separate
route. Malformed conversion and out-of-i32 input remain Unknown (`SHOP-102`).

The installed Staff and Shaman Staff masks admit ten tier/material triples.
Recomputation rounds the base before effects, adds each cast integer and one
aggregate non-cast addition, then applies the upper clamp. Common Wood Staff
has a pool admission value of 166 and an effect-free stored base of 167;
the admission calculation omits the base round-up term. A particular price
window can exclude a mask-admitted variant. Exact native x87 results remain
Unknown (`SHOP-103`).

One effect is required. The second gate is `rand(0..100)<50`, passing for 8111/16384 of CRT
outputs; the third is an independent `rand(0..100)<25`, passing for 8111/32768, and is drawn even
when the second gate is false
unless an earlier return has ended the routine. A required null rejects the item. An optional null
retains earlier effects and returns success; an optional cast is randomized then freed and also
returns success. Those early returns skip the final MagCap debit. Selector attempt 100 cannot
survive, so only attempts 1..99 succeed. The outer item loop tests `attempt<=10*n`, allowing 201
rejections for the Magic Items request of 20 (`SHOP-EFFORDER-067`, `SHOP-EFFRETRY-068`). The
former exact values `50/101` and `25/101` in `SHOP-EFFORDER-067` are amended by `SHOP-148`.

The selector does not see the item, so a later opportunity can draw a kind the item already holds.
The append then discards a kind whose `UsableBy` is 1 or 2 and shares no bit with a held entry's;
otherwise it overwrites the held entry's payload with the new one and frees the new Effect, so the
list keeps one entry per kind (`ITEM-155`). Either outcome consumes the same draws as a new kind,
starts no redraw or retry, and the routine continues to the next gate (`SHOP-144`). The reprice
after each append and the final MagCap debit count only the later payload; that payload was
admitted against capacity that still included the earlier one and can be lower or higher than it
(`SHOP-145`). No other routine found calls the selector or this append; the book and wand shelves
and the map loader append fixed or stored kinds without the rule (`SHOP-146`). With every payload
feasible and no outer item re-roll, an item draws a held kind with probability 0.2028 for a
fighter Weapon, 0.1884 for a Shield and 0.0329 to 0.1425 by Armor column. These are model rates;
the rate among stocked items is Unknown (`SHOP-147`).

### Randomness

`R0179` is the CRT `rand()`: `seed = seed·0x343fd + 0x269ec3`, result `(seed>>16)&0x7fff`.
`R0861(n)` = `(rand()*(n+1))>>15` on `0..n`, so each value takes `floor` or `ceil` of
`32768/(n+1)` outputs; `R1715(n)` = `R0861(n-1)+1` on `1..n` (`SHOP-148`).

**Every seed in the image is a clock.** The only writer of the seed slot is `srand`
(`R0291`), with three call sites: `R0576` and `R1716` seed with
`timeGetTime()`, `R0124` (the server constructor) with `time(0)`. Nothing derives a seed
from a mission id, a map name, or saved stock. The shop generator does not reseed. The mission/save
map loader reaches `R1716`; ordinary homecoming which does not cross that loader continues
the existing stream (`SHOP-RNG-008`, `SHOP-EFFSEED-072`). The LOAD of a town save seeds from
`timeGetTime` and takes one draw for each saved unit before the shop is filled (`SHOP-547`).

## Cast effects of negative power

Armour and Shield add the power of a kind 0x29 effect to the points as a signed number. A Weapon adds a term from 0 up to that of power 0, for -1 to -29.
Nothing is skipped or clamped from below. At -30 and lower the term is Unknown (SHOP-320, High / Medium).

## The sort before the draw and the unused curve (first game)

The candidates of armour, weapons and magic are sorted by price alone before the draw; books and wands are not. The draw takes a uniform index, so this
order changes no chance and not the shelf. The drawn stock gets its own sort. Neither sort keeps the order of equal items. (SHOP-357, High / Medium)

Each stock run fills 1024 doubles with exp(-x*x) for x from -1.6 to 1.6. Their only reader has no caller, so the curve changes no goods, chances or prices
(Medium). (SHOP-358, High / Medium)
- First game: a shelf whose price window passes no goods gets none from the draw; the filler reads nothing outside the empty list. The books shelf still gets the six fixed potions. With one candidate, only that one is drawn. (SHOP-402, High)

- First game: a Shop that nobody sets has a value limit of 10,000,000. The filler reads a copy of the limit that a LOAD does not restore, so a loaded Shop of a network map fills its shelves with the limit 10,000,000 (Medium: whether play can load such a map is Unknown) (SHOP-412, High / Medium).

- First game, map shop: each customer has his own list of the goods, copied at entry, so another's purchase shifts none of his rows. Taking a good that is gone only sends him the shelf again; a take is cut to the pieces left. Empty goods leave the shelf at the end of a visit (SHOP-432, High).
- First game: the arrays of goods, customers, men for hire and map data grow by an eighth of their size, at least 4 and at most 1024 places. New places are zero, no limit is tested, and taking rows out moves the rows behind to the front (SHOP-452, High).

## Readings of routines without a claim, part s (first game)

- First game, map shop: a good that another customer bought out stays as an empty cell without picture, number, price or hover text, and nothing can be taken from it (SHOP-463, High).
- First game: the enchantment columns 4 to 27 of the Magic table hold running totals in `Data.bin`. Only the `.csv` loader makes them from plain chances, with a negative or empty cell as 0. With a column of zeros all 100 draws fail and the item is not made (SHOP-464, High).

## Readings of routines without a claim, part t (first game)

- First game: a shelf's draw can take one kind many times. Drawn pieces that stack share one entry; pieces with effects, potions apart, stay separate. Plain arms get a new count by shape, at most 8 (SHOP-468, High).

A separate wrapper tests the stock pointer at +0x6c before calling the four-shelf clear (SHOP-LIFE-013).

## Draws of one filling (first game)

- First game: a plain shelf takes 100 draws for the place, 100 for a first count that is lost and one for each entry of shape 0, 1 or 2 after joining, all from the C library stream. Shapes 3 and 4, magic things, Books and Scrolls take no draw for a count. The armour shelf's number of draws follows from the program's sort (SHOP-525, SHOP-546, High)

### The whole filling

One state of the generator, the price ceiling and the installed tables fix the goods of all four shelves (SHOP-546, High). The arms run in this order: weapons, armour, magic things, books and scrolls, six potions.

- **Candidates.** Shape 0 to 4, in it the rows from 1, in it material 0 to 15 by the row's mask. Value is Price * material factor * shape factor, cut to a whole number, and must lie in 0 to the ceiling. Weapons, armour and magic candidates are then sorted by price with the C library's `qsort`, which does not keep the order of equal prices
- **Weapons and armour.** 100 times a place and a first count of 1 to 3; join; sort by fighter's piece, row, price; then a count by shape, in shelf order
- **Magic.** A place, then the effect, until 20 pieces stand or 201 tries have failed
- **Effect.** A mage's weapon draws one of five spells, up to 100 times until one fits; a fit on the 100th try is refused too. Another piece draws a number of 1 to the running total of its column, and for castSpell a spell. Then the strength is drawn
- **Strength.** One draw of 1 to the greatest strength. For castSpell the budget gives it, at most 100, without regard to the capacity (SHOP-546; the 53-bit reckoning is Medium, ANIM-440). For another effect the budget, the free capacity and the row's maximum give it, and a lower draw is raised to the row's minimum. The five damage effects take two draws more
- **More effects.** A mage's weapon and a first effect castSpell take neither draw. Any other first effect takes a draw of 0 to 100: below 50 asks for a second effect. A second effect that is castSpell or does not fit ends the piece without another draw. Else a second draw is taken, also when no second effect was asked for: below 25 asks for a third
- **Books and scrolls.** One power for each Scroll that passes the price test, 1 to min(100, 10 * (ceiling div base price)). Then N of 1 to 8; each Book goes in once; then N places
- **Potions.** Health Regeneration, Medium Healing, Big Healing, Mana Regeneration, Medium Mana, Big Mana: 1 to 50 each, plus 50

The order of the drawn scrolls and books in the server's list is Unknown: its comparator reads a local that it never sets. In a list parted twice the later partitions find a value above 0 that the sort left there; the rest find a word from before the sort (SHOP-546, SHOP-155).

### What moves the generator between two fillings

- A purchase, a move, a sale, SAVE and, in single player, a visit that finds armour on the shelf take no draw in the server (SHOP-547, Medium: calls through pointers are not followed). An opening with an empty armour shelf and nobody inside fills the shop. SAVE writes no goods and no state (SHOP-547, High)
- The shop page draws in its frames, the inn's figures draw their waits, and a piece dropped in the shop may draw a remark. All use the same state (SHOP-547, High for the draws, Medium that the pages and the server run on one thread: SESS-082, MAGIC-283)
- A mission start and every LOAD seed the state from a clock, so the draws made in the town do not reach the goods of the next homecoming. Two LOADs of one town save give different goods (SHOP-547, High)
