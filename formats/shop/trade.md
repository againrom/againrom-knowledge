# Trading and shop interface

[Reference](format.md)

## Campaign offer handoff

The reached shop show tail tests campaign offer count `+638`, reads the head
word through array header/data `+630/+634`, and builds `shop\npc31m<word>`.
After normal builder return it registers the word and removes array element 0,
count 1, without testing the return value. A failed first text part does not
supply a rejection result to this caller. Earlier room initialization, resource
exceptions, native entry and downstream registration effects remain Unknown.
(DIALOGUE-048)

## Trading

A customer opens the shop through `Shop::Open`, which creates a `CMultiShopInstance` (max 250
live). Items move between the shelves and the instance's tray at `+0x78`; the tray element's
`+0x14` is its current owner — `0` = the shop, otherwise the customer's `Player`.

```
buy   (R1628): for each tray element with owner == 0:
                        total = (u16)elem+0x42 * elem+0x1c
                        if (Player+0x38 < total) STOP THE WHOLE COMMIT
                        Player+0x38 -= total;  owner = Player;  -> customer+0x7c

sell  (R1572): for each tray element with owner != 0 and elem+0x1c != 0:
                        Player+0x38 += ftol(0.5 * ((u16)elem+0x42 * elem+0x1c) + 0.5)
                        owner = 0;  -> back onto a shelf
```

So **the shop pays exactly half of what it charges**, rounded half-up, and an unaffordable
item aborts the rest of the purchase rather than being skipped — **but see *The counter* below:
the shipped client never sends a basket that can reach the abort** (`SHOP-BUY-009`,
`SHOP-TRAY-026`).

The `ceil` is applied to `quantity × price` as a whole, not per unit. Selling `n` odd-priced
items as one stack pays `ceil(n·p/2)`; selling them one at a time pays `n·(p+1)/2`, up to
`⌊n/2⌋` more. **A consumer that halves per unit will disagree with the engine by up to one coin
per pair, on odd prices only** (`SHOP-SELL-010`).

The unit price `item+0x1c` is a property of the item. Neither commit path reads anything of
the customer except the money at `Player+0x38`, and the generator never sees a customer — so
two customers at one shop pay the same (`SHOP-PRICE-011`).

The sale body removes and shelves nothing for an owned element of price 0, so the element remains in the tray list until the clear (Medium for the screen); the clear returns it to the pack (`SHOP-161`). The clear sends each unowned element to a shelf computed from its own byte `+0x44` and `vt+0x50`; it reads no stored shelf (`SHOP-162`). No write of a shelf number is in the 11 windows read; a take, or a merge in either list the return goes through, is told to the template's other customers (`SHOP-164`).

### Where the price comes from, and every rounding

`__ftol` (`R0279`) rounds **toward zero**. The named base, non-cast,
cast and sell paths have these rounding boundaries. The former complete
site-count clause of SHOP-ROUND-017 is retracted (`SHOP-102`,
`SHOP-103`, `SHOP-ROUND-017`):

- Armor (`R0960`), Shield (`R0961`) and Weapon (`R0962`) all set `item+0x1c = ftol(base * material.+0x30 * tier.+0x30 + 0.5)`, which rounds half up. `base` is parameter slot 2 of the item's own `Data.bin` entry; `material` is `Materials[item+0x46]` (table `L02110`) and `tier` is the entry `[item+0x45]` (table `L04635`).
- Enchantment addend: `R1720(n) = ftol((1.5^(n/70.0) + 1.0) * n * 50.0)`, which truncates. `item+0x1c` grows by that amount and is then clamped to 9 999 999.
- Cast addend: `R1780 = ftol(10*S*2^log_1.2(1+power/30))`, which truncates. Only the Weapon prices a castSpell Effect this way; Armor and Shield put its power into `n` (`SHOP-158`).
- Map items: the map builder reprices through `vt+0x4c` after each linked Effect. A map scroll's price has no cap in the general-item body (ITEM-191; overflow and p <= -30 Unknown); a negative point total lowers an armour, shield or weapon price with no lower clamp in the bodies read (Medium for the shown price); a kind-1 Effect adds 0 points; no shipped map was checked for such an Effect (`SHOP-163`).
- Sell payout: `R1572 = ftol(0.5 * (qty * price) + 0.5)`, which rounds half up.
- Buy: `R1628` uses integer multiplication only, no floating point at all.

Weapon snapshots write stored `Item+0x1c` as dword tag 1. The selected quote
accessor reads tag 1. For quantity 1 and stored price `1 <= P <= 9,999,999`, the
selected quote and commit bodies calculate buy `P` and sell `ceil(P/2)`.
Neither commit body has a staff-specific price branch. The wire-record to
client-object ingestion and native displayed quote remain Unknown. The
odd-price quantity-2 controls retain the per-unit display versus per-stack
payout difference described above. Arbitrary loaded prices and overflowing
intermediates are outside this agreement claim (`SHOP-104`).

These consumers use the stored price. The named Token LOAD path restores it
from the archived dword, and the direct Item/Weapon archive bodies do not
reconcile it with the loaded effects. The reached Weapon price method
recomputes unconditionally when called; text effect attachment explicitly
calls it. The named paths establish no price-valid flag. A serialized price
can remain authoritative at the direct snapshot/merchant consumers even
when fresh recalculation would differ. Transitive archive callbacks and
post-load gameplay remain Unknown (`SHOP-105`).

For base Item Scrolls, LOAD restores the stored price before the Effect list
and scalar tail. Its final row-binding branch assigns only the definition
pointer and calls no general value method. These direct bodies preserve
per-item overrides; transitive callbacks and later gameplay remain Unknown.
— SHOP-142

The three named SAV witnesses for mission81's Protection from Fire Scroll
store 4,096 with count 1. The reached sale-commit expression therefore gives
2,048. The complete direct commit tests no placement origin and does not
recompute Scroll value. Native quote/client ingestion and the coin change
were not executed and remain Unknown. — SHOP-143

### Which shelf an item returns to

`R1717`, given the item's class code at `item+0x44`:

| condition | shelf | code |
|---|---|---|
| `item+0x44 ∈ {3, 4, 5}` | 3 | 3 |
| `item->vt+0x50()` is false | 2 | 4 |
| `item+0x44 == 2` | 1 | 2 |
| `item+0x44 == 1` | 0 | 1 |
| otherwise | 2 | 4 — with the log line `"Item of strange type is returned to shop - placed to Magic Items"` |

### The counter — the table, the two buttons, the move

The shop screen is one view (vtable `L03649`) with five children, each of a class built at
exactly one site image-wide. Three are item grids; each computes `cols`/`rows` from its own
rectangle at **80 px per cell**, allocates `cols·rows` CRects, and shares one hit test that walks
exactly those rectangles (`SHOP-TRAY-024`):

```
child   rect (l,t,r,b)   cols x rows   container code (vt+0xa8)   what it is
+0x68   0,0,164,303        2 x 3 = 6   parent+0x132 + 5 (5..8)    the shop's four shelves, scrolling
+0x70   0,303,480,390      5 x 1 = 5   4                          THE TABLE  (graphics\interface\ShopTable.bmp)
+0x6c   0,390,480,480      5 x 1 = 5   2                          the party backpack, scrolling
```

The entry paints the page in the order shelf, pack, table, merchant, buttons, hero
figure and shows it once. Each frame repaints and shows, one by one, merchant (with
the tip card), pack, shelf, table or open spell book, figure, buttons. A hover of a
button paints nothing: the next frame shows it. Only merchant and buttons share
pixels (x 464 to 479), and the buttons lie on top. — SHOP-517 (High)

The other two children and the whole layout are `SHOP-SCREEN-030`…`SHOP-SCREEN-039`,
whose claim rows carry every number with its citing address:

```
child   rect (l,t,r,b)      id     background art          measured
+0x68     0,  0,164,303   1002   ShopInv.bmp             164x303   cells (1+80c, 31+80r) 80x80, 2x3
+0x74   164,  0,480,303   1005   ShopFrame.256           316x303   the merchant's room
+0x70     0,303,480,390   1003   ShopTable.bmp           472x87    cells (32+80c, 303)   80x80, 5x1
+0x6c     0,390,480,480   1001   (none)                            cells (32+80c, 395)   80x80, 5x1
+0x78   464,  0,640,238   1006   ShopMenu.bmp            176x238   the four command buttons
+0x7c   480,238,640,480      7   (composed at run time)            THE CHARACTER PANEL, borrowed
```

**Every rect above is view-relative, and the view's own rect is
`((screenW-640)/2, (screenH-480)/2, screenW-(screenW-640)/2, screenH-(screenH-480)/2)` — four
globals with one writer each in `R0341`. The shop screen is a fixed 640x480 panel centred
on the display, so at the shipped 640x480 default the origin is `(0,0)` and every rect above is
also a screen coordinate** (`SHOP-VIEW-044`). Activation clears the whole screen to colour 0 first.

`ShopTable.bmp` is 472 px wide and the table's blit asks for 480 (`SHOP-SCREEN-032`).

These bitmaps skip the source word 0x0000: `costs`/`costm`, `InvFrame`, `InvArrow1..4`, `ShopTable`, `HumanBackL`, `TextBackL`,
`ShopMenu` and the pressed `ShopButton1..4`. The other shop bitmaps whose draw was read, among them `backinv`, `backinvg`, `backinvs`, `ShopInv`,
`ShopArrow1..4` and `ShopMain`, are copied whole. No draw of `myitem.256`, `shopitem.256` or `backinvb.bmp` was found. (`SHOP-227`)

The shelf grid carries two 72x32 arrow rects, `(46,0,118,32)` and `(46,271,118,303)`, each
scrolling by one row of two cells (`SHOP-SCREEN-033`). The four shelves are chosen by clicking the
room picture. The backpack strip has its own two 32 px edge rects with two arrows: the left is drawn
only while the scroll base is above 0, the right only while the element count minus the base exceeds
5, and at a bound no arrow bitmap is blitted (`SHOP-110`). A click steps the base by one cell,
left when the base is not 0 and right when the count exceeds base + 5, so a strip holding 5 or fewer
elements never scrolls (`SHOP-111`). A click inside an edge rect is consumed at every base, and the
cursor over it does not depend on the bound (`SHOP-112`). **The merchant panel holds two four-rect arrays and they are different**: the hit
loop reads `panel+0x60 + 0x10*i` and the draw loop reads `panel+0xa0 + 0x10*i`, and the art loader
names the folder as `4 - i` (`SHOP-SHELF-047`, correcting partially retracted `SHOP-SCREEN-034`;
its loop bound and rect stride stand):

```
i   hit rect                draw rect               size     folder
0   354,110,459,295         353,108,433,220         80x112   shopanim\04
1   169,110,274,295         197,108,277,220         80x112   shopanim\03
2   314,  5,454,105         313, 20,445,108        132x88    shopanim\02
3   172,  5,314,105         201, 20,313,108        112x88    shopanim\01
```

Each draw rect is exactly the size of its own eleven loaded frame files. Opening a shelf resets the rack
to its first item and stores the shelf index in `view+0x132`, which is `0x64` while none is open
(partially retracted `SHOP-SCREEN-034`; its scroll reset, shelf-index store and initial value stand).

No text drawn by the shop code `L09774..L14000` names the selected shelf. That code draws 18
text runs — the grid's quantity and price, the button panel's captions and numbers, and the
identify modal's four lines — and none reads `view+0x132` (`SHOP-124`). Three paths outside that
range were not read and stay open: the shop view's inherited paint `R1311`, the tip popup's
paint and hover getter, and the borrowed character panel's paint. Within the code read, a shelf is named only by
hover help: the
merchant panel's hover getter returns `main.txt` slot `62 + i` for the hit rect `i` under the
pointer, open or not, and slot 61 for the shopkeeper rect `(274,110,354,295)`; the shared hover box
draws it above the pointer in font2 (`SHOP-125`):

```
i   hit rect           main.txt   EN                         RU
0   354,110,459,295    62         Armor                      Броня
1   169,110,274,295    63         Weapons                    Оружие
2   314,  5,454,105    64         Magic items                Магические предметы
3   172,  5,314,105    65         Scrolls, books & potions   Свитки, книги и пузырьки
```

The identify modal draws slots 79 and 80 and the executable literals `Yes` and `No`, so the RU
install shows the English `Yes` and `No` there (`SHOP-126`).

The modal's stored rectangle is (220,20)-(455,115); the press adds the view origin, the paint adds the cursor (`SHOP-126`). Its two buttons are 18 wide, centred at 1/4 and 3/4 of the width, at y 34..46 from its top. A press
on either button does the same: it closes the modal and sends the held item back to its origin; the room gets no result. No
store that opens the modal was found, so it is not shown (Medium). (`SHOP-224`)

No message-strip widget was found in the shop. The merchant panel has one child, the tip popup; item and shelf names come from
the shared hover box. (`SHOP-230`, Medium)

In one EN run the shop hover box, for a shelf and for a goods cell, was drawn over the open tip popup; a pointer
resting on the popup brought no box for the shelf behind it (SHOP-272, Medium).

The merchant himself is drawn at `(277,112)`, 76x176, from
`movies\shopanim\Pose2-3\1.bmp` — two immediate offsets
`(+113, +112)` from the merchant panel's own top-left, not a rect. His Yes and No animations
replace him at the same anchor (`SHOP-MERCHANT-046`).

#### Drag gestures, the trading unit and the picker

A drag that moves over its target grid never goes directly between a shelf and the pack (Medium: a release without such a
move is open). The gesture is a left press on a cell, a move with the
button down, and a release. The pick-up takes 1 unit, or the whole stack with Shift down. A shelf item released over the
pack, or a pack item released over a shelf, returns to its origin with the refusal sample. From either side the same
gesture reaches the trade table, unless the table is full and holds no element to merge with, or the item's price is 0.
— SHOP-212

Shop moves and buys carry the unit selected on the client at that moment. The command ends unless the resolver gives a Shop
for that unit's position: always while the single-player flag is set, else only near a Shop. The server keeps one customer
record per Player and the command replaces its unit, so bought items go into the pack of the unit selected when Buy is
pressed, not of the unit that touched the shop. The purse is the Player's. The character panel's equip arm needs a
selection count of 1 and has no test of the shop page; that the count is 1 during a visit is unread (Medium). It takes the
unit's own item from the table; a shelf item is returned. Message `0x42a` opens the shop from a map only while the session
phase `+0x6bc` is at most 1; a campaign mission holds 2. — SHOP-213

The picker steps the Player's living units with flag bit 0, the heroes. Hired mercenaries are held in a second list and
are not shown (Medium: no visit was observed). The school steps the same list. — SHOP-214

The elements that the client builds with stamp 2 from the server's pack record, the gold element included, go to the unit's
own pack list; the item element only when its code passes the check `R0987`. — SHOP-215

#### Shop-interior progression

Field offsets and mode masks in this section are hexadecimal; counts and
milliseconds are decimal.

Native visual timing remains Unknown. Merchant-panel paint `R1539` is vtable
`L09658+2c`. When `view+148` is nonzero and unsigned
`timeGetTime()-L09660 >= 100`, it calls the sound hook, stores a new clock
sample, advances enabled racks, then advances at most one merchant mode. Drawing
follows that block even if the block was skipped. No elapsed-time catch-up loop
is present. Thus the local gate is 100 ms, not guaranteed visible10 fps. The
initial clock value is `now-100`; the two paint timestamps are static globals,
not one clock per series (`SHOP-ANIMATION-081`).

| series | start and normal progression | termination or replacement |
|---|---|---|
| Rack `i=0..3`, folder `4-i` | Selection loads files 1..11, sets bit`1<<i`, resets index 0. Eligible paint increments; reaching 9 rewrites the index to 3. The steady loop uses indices 3..8, files 4..9. | Switching sets the old rack index 9. A paint before the next eligible advance may draw file10. Advance 9→10 disables/frees it before drawing; file11 is not a normal draw. |
| Base merchant | `Pose2-3/1.bmp`, `panel+128`; drawn when no merchant mode bit is set. | Replaced by the highest-priority enabled mode below. |
| Idle, bit 10 | One bitmap at+12c is replaced per step; index+254 increments modulo30 and loads `Pose2-3/(index+1).bmp`. From 0, files 2..28 are drawn. | At index 28, file29 is loaded, the bit clears and the index resets before the draw. |
| Yes, bit 20 | Array+1e0 has base pose in slot 0 and Yes files 2..12 in slots 1..11. | Advance to 12 clears the bit, resets index 0 and frees the array before the draw. |
| No, bit 40 | Array+210 has base pose in slot 0 and No files 2..12 in slots 1..11. | Same twelve-step boundary and cleanup as Yes. |

The first rack/base reaction frame can be skipped if the first paint already
advances it. Selecting the current shelf does nothing. Entry selects rack 0,
folder 04; clicking a different rack also arms Yes. The four rack folders each
contain 11 files; Pose2-3 contains 29, Yes13 and No12, with equal corresponding
file hashes across roots. Yes/1, Yes/13 and No/1 are not loaded by these reaction
loaders. Counts describe inventory, not frames guaranteed visible
(`SHOP-ANIMATION-082`, `SHOP-ANIMATION-083`).

Idle is armed only when none of bits 10/20/40 is set and elapsed time since
`L09661` reaches a freshly computed `5000+1000*(rand()%5)` threshold. The
threshold is recomputed at every eligible pass, including passes whose mode
bits prevent arming. It is not a single uniformly sampled 5–9 second delay.
Completion of each merchant mode refreshes the idle timestamp
(`SHOP-ANIMATION-081`).

Both advance and draw prioritize idle, then Yes, then No. Sell-with-items and
affordable buy load Yes and OR20; unaffordable buy loads No and OR40. These
triggers and the rack-click Yes arm do not reset the shared index or clear other
mode bits. Repeated input therefore is not a proved fresh restart. The two
parameterized constructors zero the index. Exit clears flags and frees static
and animated resources; entry reloads resources and resets rack selection.
Neither named transition resets the merchant index or static timestamps.
Object reuse, inherited transition effects and actual mid-animation re-entry
remain Unknown (`SHOP-ANIMATION-084`).

The sound hook runs before frame advancement. While idle it requests view+b4
at index 1, view+94 at 10/14/18/22, and view+b8 at 24. With no merchant mode it can
request view+b0 after its separate redrawn 30-second-base threshold,
`L09665(view+70+20b0)==0`, and non-null/guard tests. The common request
helper requires a non-null sample and guard result 0. Its priority128 argument
is not a sound id (`SHOP-ANIMATION-085`, `VIDEO-SFX-013`).

The button panel's four rects, top to bottom, are `(494,15,614,67)` clear the table with the purse
printed on it, `(483,67,623,113)` **buy** with the buy total, `(483,114,623,160)` **sell** with the
sell total, and `(494,160,614,212)` clear and leave with the sum (`SHOP-SCREEN-035`).

One cell draws a background chosen from five (`backinvs.bmp` for a shelf item that is both
affordable and usable, `backinv.bmp` for a usable one elsewhere, `backinvg.bmp` otherwise), then the
item icon, then the quantity as `"%d"` at `(cell.left+10, cell.bottom-15)` when it exceeds 1, then a
price plaque right-aligned to the cell's right edge. The plaque is `costm(d+1).bmp` on the player's
side and `costs(d+1).bmp` on the shop's, `d = floor(log10(price))` clamped to 6, and the number on
it is `ceil(price/2)` on the player's side and `price` on the shop's (`SHOP-SCREEN-036`,
`SHOP-SCREEN-037`). The grids draw no item name and no characteristics panel
(`SHOP-SCREEN-039`).

The plaque's text is the number alone, with no label on either root: `"%d"`, grouped in threes
with commas (`1,250`, `9,999,999`, `-1,250`; `TOWN-469`), its right end 6 pixels inside the
cell's right edge and its top 1 pixel below the cell's top, in font2 with a 1-pixel shadow. Its
colour ramp `L03616` holds `(185k/15, 159k/15, 73k/15)` in entry `k` (`MISSION-MSGLINE-056`).
Every element except the money cell and a quantity of 0 draws it, whatever the price's sign. For
a price of 0 or less `log10` has no value, and the x87 integer-indefinite result selects the first
plaque; that is derived, Medium. Across every reader found, no item-information text composes a
price, and these grids alone draw an item's own price (`ITEM-PRICETAG-144`).

Of the 134 resources the screen names, 132 are byte-identical on the EN and RU installs; the two
that differ are `main\text\tips\shop1.txt` and `shop2.txt` (`SHOP-SCREEN-038`).
Both are shown in **one** widget of a different class (vtable `L06362`, ctor
`R1261(id, l, t, r, b, text)`), id 1011, at `(0,162,312,298)` inside the **merchant panel** —
view-relative `(164,162,476,298)`. It exists only when `[L03631]` is non-zero, and `shop2.txt`
replaces `shop1.txt` at most once per visit, behind the latch `view+0x8c` (`SHOP-TIP-045`).

The money cell — an element whose `+0x6` is `0xffff` — draws `backinv.bmp` and then
`graphics\interface\money\money.16a`, a single 80x80 `.16a` frame that
composites over it (`SHOP-MONEY-048`). It is the last element of the local
hero's pack list: pump message `0x76` appends the items first and the money
element after them, and an item dropped past the end goes in front of it. Other
units get no money element (`SHOP-236`). Its number is the purse as a signed value, and no number is drawn for 1 or less.
A drag of the mission pack's gold asks for 0 at a purse of 0 or less, and the server refuses a drop of 0 or less or of more
than the purse, all signed (`SHOP-250`, partially retracted).

### Shop sounds

The view binds 14 samples by name: `+0x90` nofit, `+0x94` step1, `+0x98` step2,
`+0x9c` breath, `+0xa0` depart, `+0xa4` buy, `+0xa8` sell, `+0xac` enter, `+0xb0`
start, `+0xb4` Povorot1, `+0xb8` Povorot2, `+0xbc` InShop, `+0xc0` Out, `+0xc4` Undo.
The shelf, backpack strip and trade table each bind Put_On, Put_Off and Scroll.
step2 and breath have no request site in the census (Medium) (`SHOP-SOUND-134`).

| event | sound |
|---|---|
| entering the shop | depart, enter, InShop (looping), start at speech volume |
| idle 30 to 60 s, merchant still | start at speech volume, unless the table's item speech plays |
| merchant animation frames 1; 10, 14, 18, 22; 24 | Povorot1; step1; Povorot2 |
| shelf tab changes the shelf | depart, restarted |
| shelf or backpack arrow, shelf Page Up/Down | Scroll, restarted per step |
| item into the trade table (drop, double click from a shelf, return to the table) | Put_On, restarted; then, on a 30 percent draw for a shelf-stamped item, the item speech at speech volume |
| item out of the trade table (drag or double click, clearing the table) | Put_Off, restarted, once per element |
| item between shelf, backpack and cursor | no request found in the read population |
| release refused | the item returns to its origin, then nofit |
| button 0 or 3 pressed | Undo or Out |
| buy | buy; nofit when the purse is short; no request found for an empty table |
| sell | sell when the sale value is nonzero; no request found otherwise |
| money total changes | no request found in the read population |
| party panel picker rects and message 0x412 | click00 |
| spellbook shown or hidden (panel button, leaving the shop) | ibook |

Every request uses pan 0 and frequency 0; shop samples use priority 128 and
click00 and ibook 220. Restarted samples are stopped and rewound before the
request; the others are skipped while playing; click00 and ibook are requested
every time. A row reading "no request found" is Medium: the population is the direct-call closure from the shop classes' methods, which does not follow posted messages, command execution or indirect calls (`SHOP-SOUND-135`, `SHOP-SOUND-136`, `SHOP-SOUND-137`,
`SHOP-SOUND-138`, `SHOP-SOUND-139`, `VIDEO-SFX-099`).

The item speech name is `effects/<tag>` for the first attribute tag in 2..11,
27..31 or 33..37, else `books/<value>` for tag 0x2a, else
`s<class>i<row>p<1..3>` from the packed item code (`ITEM-SOUND-183`). Over the
416 installed item keys the last form yields 276 names, 110 present on each
root; class 14 has none (`ITEM-SOUND-184`).

### The character panel, `+0x7c`

The sixth region is **not built by the shop**. It is `campaign+0xe0`, the third of four widgets the
main-frame builder stacks in the mission screen's 160-pixel right strip, at `(0,238,160,480)`. On
activation the shop takes it from `campaign+0xd4`, offsets its rect by the literal `640 - width`,
re-sets it and adopts it; on deactivation it offsets back and hands it over. One object, two parents
(`SHOP-FIGURE-041`).

The shop view's word `+0x144` starts at 1 (`SHOP-179`, partially retracted: its clause that no later store sets the word
nonzero is withdrawn). A pick-up and a move over a grid that accepts the held item set it back to 1; each dispatched
release sets it to 0 (`SHOP-212`, `SHOP-204`). A pointer move with an item held stores 0
and asks for `cantput` when the item cannot go where the pointer is: over the backpack or this panel with
stamp 5 to 8, over the shelf grid with stamp 1 or 2 (or below), outside the four regions, or elsewhere
when the item's price word is 0. Leave messages `0x445` and `0x446` with an item held also store 0 (`SHOP-194`, partially
retracted: only its clause that no store of 1 is known is withdrawn). The
selector `R0338`, called on the character panel (Medium), shows `cantput` for a held stamp 5 to 8 while the word
is 0 and the pointer is inside the panel's rectangle; the order of the selector against the store of 0 within one
pointer move is unread (`TOWN-613`).

In one EN run a slow drag from shelf to pack put the item back; a single pointer jump, or a bare release over the
pack, moved pack item 2 to the release cell when shelf index 2 was pressed, and left the shelf alone (SHOP-273, Medium:
one index tried).

A sold element goes back through the merging insert into the template's shelf first and, when it
was appended there, into the visit's own copy too; the shelf a move takes from is the visit's copy
(`SHOP-195`; Medium: the page's binding to the copy is unread).

It draws the shown character **composed in that character's own equipment**: virtual slot `+0x80` of
the member's drawable — the world figure compositor, which has no layer selector, so the head is
included — into a 160x240 canvas blitted whole at `(panel.left, panel.top + 2)`. The composition is
cached on a string key at `panel+0x7c` and redone when the key changes or when `member+0x18c` bit 3
is set. When `member+0x18c & 0x11` is zero the same routine draws a flat picture instead
(`SHOP-FIGURE-042`).

The **party picker** is the panel's own, not the shop's. Two 32x32 rects, panel-relative
`(1,205,33,237)` and `(119,205,151,237)` — `(481,443,513,475)` and `(599,443,631,475)` at 640x480 —
post messages `0x414` and `0x415`. The shop view's arms step `view+0x130`, a `u16` index into the
roster `CArray` at `view+0x108`, with wrap-around in both directions, and then in the same call:

```
view+0x6c . vt+0x90(member+0xc8)        bind the item strip's list
[view+0x6c] + 0x90 = member+0xdc        a POINTER to that member's own scroll base
R1767 ; R1768             rebuild and repaint the strip
member+0x18c |= 8                       recompose the figure
view+0x14c   |= 9                       invalidate
```

So one step changes the figure and the strip together, and **the strip at `(0,390,480,480)` is the
shown member's own container rather than a party-wide backpack** (partially retracted
`SHOP-PICKER-043`; rectangles, messages and rebinding mechanics stand, while the sound-id clause
is withdrawn).

**The table is one strip of five places, shared by both sides of the deal.** It does not scroll;
its display-list add refuses to append a sixth element; and the server-side container
(`instance+0x78`) has no capacity of its own. Which side an element is on is ownership, not
position — `elem+0x14` on the server, the container code on the screen — and it is drawn with
`myitem.256` + `costm1..7` (yours) versus `shopitem.256` + `costs1..7` (the shop's), seven price
plaques per side, one per digit of the `9 999 999` clamp.

Every move is command **`0x22`** — `R0238(srcCode, srcIdx, dstCode, dstPos, qty)`, packed at
`cmd+0x0c/0x0e/0x0d/0x10/0x12`. Container codes are shared with the inventory screen: `1`
equipment, `2` the party backpack, `4` the tray, `5..8` the four shelves; the shop arm requires both
codes in `4..8`. The shelf helper `R1718` retains its published split rule:
`stack -= (qty−1)`, detach one unit through the item's `vt+0x40`, give the detached object
`qty`. The list helper `R0095` splits only when count exceeds requested quantity.
Otherwise `L04880` branches to whole removal at `L04881`, bypassing the split virtual
and returning the same Item pointer; count one/request one follows that whole-item branch.
This correction does not remeasure the shelf helper or city-sale lifecycle. The destination-4
arm stamps `item+0x14 = Player` (partially retracted `SHOP-TRAY-025`; command layout,
shelf-specific split and ownership stamp stand, while its universal-split clause is withdrawn).

The screen keeps three running numbers over the table (`R1028`) and gates three commands on
them (`SHOP-TRAY-026`):

```
purse      = campaignScreen+0x9b4 -> +0x0c
buyTotal   = -SUM over elements whose code != 2 of  price * qty        (full price)
sellTotal  = +SUM over elements whose code == 2 of  ceil(price/2) * qty  (half, PER UNIT)

0x33 buy    only if buyTotal  != 0 and purse + buyTotal >= 0   (else the refusal animation)
0x34 sell   only if sellTotal != 0
0x35 clear the table
```

**Two consequences a consumer must reproduce.** (1) Because the client refuses an unaffordable
*total* and the server debits monotonically, the buy loop's abort is unreachable through the
shipped UI. (2) The screen halves **per unit** and the shop pays **per stack**, so on an odd price
the displayed sell total exceeds the coins received by `⌊qty/2⌋` (`SHOP-TRAY-027`) — the same delta
as splitting the stack. A consumer that makes them agree has removed a visible engine behaviour.

A negative purse is signed on both sides: with the purse -100 a buy of one item priced 10 gives
`purse + buyTotal` = -110, so the client sets the refusal bit, requests nofit and sends no `0x33`;
the server's signed test would refuse it as well (`TOWN-616`; High as instructions, Medium for the purse mirror at `view+0x150`).

### A held item released over the character panel

The held object `session+0x3cc` carries two separate tags. Its origin code `session+0x3d4` and index
`session+0x3d0` are written by the pick-up beside the slot; the origin code is the source
container's `vt+0xa8`: `1` equipment, `2` backpack, `4` tray, shelf index + 5 for a shelf
(`SHOP-096`). The element's own `+0x18` is a stamp written when it enters a container: shelf index
+ 5 for a shelf element, `2` for a backpack element, `2` or `5` for a tray element by flag bit
0x80 at contents load (a tray insert keeps any stamp other than 1), `1` for new party equipment,
`0` from a constructor, and carried unchanged by the grid take `R1264` and the base take (`SHOP-097`). The
stamp and the origin code agree for a shelf or backpack object and differ for a tray object. A shelf
pick-up writes the stamp itself (shown shelf index + 5, on the held copy) and a shelf insert writes it from
the object's own shelf index; a tray pick-up writes none (`SHOP-114`).

The panel's button-up slot routes by the stamp alone (`SHOP-098`; its cursor-sound clause is retracted, the routing stands):

```
stamp 1, 2        equip arm  panel vt+0x7c(slot = item class nibble - 1)
stamp 5 .. 8      return arm R1781 on the shop view
any other value   no release arm; replay left it held (Medium)
every path        returned 1 in replay (Medium)
```

The return arm routes by the origin code, not the stamp (`SHOP-099`): code 1 calls the equip arm
with the origin slot, 2, 4 and 5..8 call the origin container's drop slot `vt+0xa4(origin index)`;
codes 1, 2, 4 and 5..8 set a dirty bit on `shop+0x14c` (0x8 panel, 0x1 backpack, 0x4 tray only when
`shop+0x84` is 0, 0x2 shelves), and every code clears the cursor slot. The routine's own
instructions contain no call to the move command. The backpack and shelf drops insert the held object
into the shown member's pack list or the shelf list (merging equal id and stamp), issue command `0x22` (always for the backpack drop; for the shelf drop when the origin code differs from the shown shelf's), clear the cursor and post `0x46d`; a held coin element adds its quantity to the purse on
the backpack drop; no member equipment slot is written (`SHOP-115`). The tray arm calls the tray's
`vt+0xa4`, which requests Put_On and the item speech and then reinserts the tray-origin object at its
index, issues command `0x22` with source code 4, clears the cursor and posts `0x46d`; the earlier
reading that it stores the object in no list is retracted (`SHOP-116`, `SHOP-SOUND-135`). A tray object stamped 2 takes the equip arm with origin
code 4 and issues command `0x22` with source code 4 (acceptance Unknown).

For the shop's literal child rectangles, the shop view hands a release to the panel only when no
capture child is set and the point is in `(480,238)-(640,480)`; the six children are tested in order, the first containing the point
receives the message and the traversal stops. Focus does not affect a button-up (`SHOP-100`).

The equip arm (`SHOP-101`) rejects and drops the object through the session backpack grid unless
the panel host flag `+0x140` is 1, the member belongs to the host player, the usability test
passes, a member-state test passes for the first two slots, and an item attribute `0x2a` test passes.
On success it stores the element in the member slot, issues command `0x22` with the origin code and
index as source and container `1` position `slot+1` as destination, recomposes the figure and posts
`0x46d`. A stackable element equips one unit and returns the rest.

### Duplicates

Two items are "the same thing" iff `R0928` says so: equal item code, then **both** stackable →
yes without reading effects; one stackable → no; **neither** stackable → only if their ordered
effect lists at `+0x20` agree. Differing enchantment therefore separates equal-code non-stackable
items. Equal-code Potions are stackable even with effects and compare equal without examining them.

The 100/100/20/`rand(1..8)` random draws go through a merge of their own, `L13166`: a drawn piece
that stacks adds its count to an equal entry, a piece with effects is appended beside an equal one
(`SHOP-468`). The six literal Potions and items *returned* to a shelf use the merging insert
`R1743`; the family's other merge routine, `R1744`, has 0 callers. A fresh shelf can
therefore hold equal enchanted pieces as separate entries, but not equal plain ones. Two clauses of
the partially retracted `SHOP-DUP-028` are withdrawn: that random draws are only appended, and that
enchantment always separates two pieces.

## Shelf names, readout origin and caption colours

The merchant hover getter uses the hit shelf rectangle to read main-table
entry 62+i. It does not select the name from the open shelf or an item record.
Entries 62..65 are Armor, Weapons, Magic items and Scrolls, books & potions;
the RU resources are Броня, Оружие, Магические предметы and Свитки, книги и
пузырьки. Books share the fourth entry. A permanent selected-shelf label on
the complete screen remains Unknown: the bounded own-painter search leaves
inherited and foreign child painters open, and the tip child may intercept
lower-shelf hover. (`SHOP-128`, `TEXT-UI-039`, `SHOP-124`, `SHOP-125`, `SHOP-126`)

The campaign constructs the L06494 grid separately from the shop backpack.
Its mission-pack identity is Medium; delivered activation and paint remain
Unknown. For mapped rectangle `(L,T,R,B)`, cell i's icon origin is
`(L+pad+32+80*i,T+6)`, where
`pad=trunc(((screenWidth-240) remainder 80)/2)`. Purse and stack-count text
starts at icon-left plus 3 and mapped bottom minus 14. Final screen coordinates,
empty text and native visibility require the coordinate mapper and root
delivery. (`SHOP-129`, `SHOP-108`)

Shop and school use the same normal/hover colour objects and block 0.
Mode 4 builds 16 blocks of 256 packed words from 256 four-byte source records.
For source index k, normal RGB bytes are `floor(k*(185,159,73)/255)` and hover
bytes are `(k,k,floor(116*k/255))`. A block-b channel is
`floor(c*(b+1)/D)` before pixel-format packing, with D=18 when the divisor
switch is nonzero and 16 otherwise. The glyph word selects the block by its
level and the entry by its low bits. A fully inked caption pixel is therefore
RGB(185,159,73), or (255,255,116) on hover, before packing; captions have no
shadow. (`SHOP-248`)
The 16-source-entry clause of SHOP-107 is retracted; its pressed-pass and
offset clauses stand. (`SHOP-130`, `SHOP-107`)

## Shelf order

The client sorts each shelf with the C runtime `qsort`, unstable, by four
keys: flag byte `+8` bit `0x2` set first, kind nibble ascending, a row group
for kind 1, then price ascending. There is no tie-break; items equal on all
four keys take the order `qsort`'s partition gives over the arrival order.
The six literal potions arrive after the drawn stock, Health Regeneration,
Medium Healing, Big Healing, Mana Regeneration, Medium Mana, Big Mana; with
two drawn scrolls, if they arrive in ascending price, this gives Mana
Regeneration before Health Regeneration and Medium Healing before Medium
Mana, consistent with the capture, Medium. A stable sort or a code tie-break
would keep Health Regeneration first. (`SHOP-154`)

The row group of a kind-1 item comes from its row, bits 0..4 of the item word: 1 for rows 1..6, 2 for 18..19, 3 for 15..17, 5 for
7..12, 6 for 20..22, 7 for the rest; no row gives 4, and every other kind has group 1. Two rows of one group and price are equal.
A list of 2 to 8 items, all equal, leaves the sort with its first item at the end and the others in their order. In a list with
unequal items the order of a tie follows from the arrival order of the whole list. (`SHOP-260`)

The server sorts drawn stock first by a suitability bit for kinds 1, 2 and
7, larger first, then by row and price; for a second item of another kind it
compares an uninitialised key, so that order is not determined by the
items (`SHOP-155`). What each value of that key would do is in `SHOP-546`.

The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

## Drag, release and shop requests

The tray is the grid with code 4. A press stores the cell index and takes nothing; the first move with the button down takes
the item off; a release inside the tray's child rectangle puts it on unless the word `+0x144` is 0; a double click moves it at once. The cell rectangles
give only the insertion index. (`SHOP-204`, partially retracted)

A release over the figure panel ends in that panel. A held stamp 1 or 2 tries to equip, a stamp 5 to 8 returns the item to its
origin. A release over the button panel also returns it. Message `0x446` comes from the main window's root, which
offers it to its children in order until one takes it; no shop control is known to send it (`SHOP-200`, Medium).

The figure requests Povorot1 at frame 1, step1 at frames 10, 14, 18 and 22, and Povorot2 at frame 24. A sample that still
plays is not requested again. Without a sound device, a loaded file or a free buffer the request is silent.
(`SHOP-201`, Medium for audibility)

The mission page does not open in a campaign mission. In a hosted or joined session it binds the same kind of per-visit copy as
the town page, from the placed shop, or from the static shop when the map counts as single player. (`SHOP-203`)

A map counts as single player when dword `+0x70` of its type-0 section is 1 or less, signed. Of the installed loose maps only the Russian
`Horror.alm` holds 1, and it places no Shop; the others hold 4 to 16. All 28 campaign maps hold 1. The pointer and the readout over a Shop test no
session kind (Medium). (`SHOP-296`)

One shop view serves the whole process. Each entry loads the shop's own pictures and sounds again and each leave frees them. The
figure panel is borrowed from the right column, and the backpack back and the coin belong to the shared interface pictures.
(`SHOP-249`)

## Quantities, merging and the table command

A drag from a shop grid takes one unit, or the whole element while the keyboard latch is set; a double click takes one. The mission
pack does the same, but takes up to 1000 coins without the latch. Only the drop-gold dialog accepts a typed amount.
(`SHOP-225`; `SHOP-226`, partially retracted)

The shop grids and the mission pack both take on the first move with the button held; the press takes nothing. (`SHOP-204`, partially retracted; `MENU-460`). A pack item released on panel 5 or 6 comes back with the next change of the pack.

A refused release returns the item to its origin on every grid. With the view word `+0x144` at 0 nofit is requested; for a refusal by a shelf's
kind test no sound request was found (Medium), except Put_On when the item returns to the trade table. A shelf item released over the character panel returns to its shelf with no sound request found
(Medium). (`SHOP-308`, `SHOP-309`)

An insert merges two elements, and a take finds its element, when item code `+6` and stamp `+0x18` are equal and neither has flag bit 0x20. Effects and price
are not compared. A shelf insert goes back to its stored home index instead. The shelf display merges nothing. The count is
drawn only above 1, at cell left + 10 and cell bottom - 15. (`SHOP-229`)

A move out of the trade table is command `0x22` with source 4. The server takes the item from the Player's table; no shop or no item
ends the command. The figure panel needs a selection count of 1, which shop entry gives (Medium). (`SHOP-228`)

In one EN run the shop picker stepped two heroes and never the hired squad; the selection count stayed 1 and the
primary followed the shown hero (SHOP-274, Medium).

A returned or sold item goes to shelf index 3 for item byte `+0x44` of 3 to 5, else to 2 when it has an effect, else to 1 for a
weapon and 0 for armour. The class-use bits are not read, so a mage-only staff without effects lies with the other plain weapons.
(`SHOP-261`)

The sale adds the payout to the purse without comparing the purse or the sum with 0. A negative payout, or a sum past 2^31 - 1,
would take it below 0; whether installed goods give either is Unknown. The sell button tests the total for zero, not for its sign. (`SHOP-263`)

A whole item released over the pack cell it came from returns to that place: the cell's index now names the next item and the insert
goes in front of it; over the last cell it is appended, or goes before a last gold element. A shelf cell stays empty while its whole
item is held, and the item returns to it by the home index stored in the held copy, whatever shelf cell was hit. A part of a stack
merges into the stack. The pack route sends the move command with equal source and destination, the shelf route sends none.
(`SHOP-264`; Medium on screen)

## When the table is cleared

The clear runs for the Undo button (command 0x35) and for leaving the shop (command 0x36). No direct call on entry exists (SHOP-321, High / Medium).

On a multiplayer map a customer whose line ends inside the shop loses everything on his table, his own things too: the visit ends without the clear. The end of a mission does the same. A shop takes 250 customers at one time; the next one gets no
shelves (SHOP-392, High / Medium).

## A figure that refuses weapon and shield after a mission

No store between the mission's end and the shop clears the draw state `+0x74`. A hero whose last drawn state was 3, 7 or 8 is refused slots 0 and 1 until the next mission or a LOAD. (SHOP-345, High / Medium)
A blow's animation ends before the shop can open for every weapon but the crossbow; a crossbow kill within 4 cells leaves state 3 in 6, 3, 2 or 1 of 16 phases. After a town SAVE and LOAD the state is 0. (SHOP-345)

## Double click and right button on the three grids (first game)

A double click moves one piece at once: tray to its origin, shelf to the tray, pack to the figure. It equals neither one nor two presses; a press takes
nothing. With a full tray the piece from a shelf goes back at the release (Medium). The right button does nothing on tray, shelf and pack. (SHOP-356,
High / Medium)

- First game: flag 0x20 marks the first unit the client got, its own hero, for the whole map, whoever enters the Shop. The page selects him alone while he lives, and after it only the unit shown last stays selected (clicks under the page: Medium; seen in play when the hero, member 2 or member 4 was sent) (TOWN-827, High / Medium, partially retracted: only its clause on the page without him, see SHOP-376; amending SHOP-213).
  When the marked hero is dead and another enters, the pack strip gets the living hero's pack and the program then calls through a foreign word before the first paint: play stops (Medium). (TOWN-827)
  The far element is used before the paint flag is set, so no frame of the page is seen before the stop (Medium: the content of that word). (SHOP-376)

## Ten named questions about the first game

- First game, Map Shop page: with no living marked hero the index -1 is kept as a word and read back as 65535; the page calls through that far list element with no test (outcome: Medium). Without an answer to request 0x32 the shelves and the table stay empty, Buy and Sell do nothing, Undo and Exit work (SHOP-376, High / Medium, amending TOWN-827, partially retracted on that element).
- First game: a take from a shelf lowers the count of the shared piece at once for every open instance. The other customers are sent that shelf before the piece reaches the table; the taker is sent nothing. A request above the count takes the rest; from an empty piece he gets his shelf again. A return is told to the others only when it merges (SHOP-377, High).

- First game: the mission pack strip has (screen width - 160)/80 - 1 cells, a whole-number division, in one row: 5, 7 or 9 at 640, 800 or 1024. The Shop has 5 pack cells, 5 table cells and a shelf of 2 by 3 at every size. A unit's pack keeps its scroll place on the unit, not in the grid (INV-026, High / Medium).
- First game: each shelf is sent as one record, an empty one too. It has room for 16384 bytes, at most 2340 goods. Neither side tests the length; more goods would write over the server's data behind the record (Medium that play gets there). (SHOP-403, High / Medium)

- First game: another shelf stops and restarts the depart sound, reads eleven pictures and opens the list at its top; the old shelf's picture ends at the next step. The trade table stays and no request is sent. The same shelf again does nothing (SHOP-407, High).
- First game: Undo puts pack goods at the end of the pack in the order of the table, or on an equal stack. Shelf goods go by their old place number into the shelf shown now, even if from another; the lists the server sends then correct it (Medium) (SHOP-408, High / Medium).
- First game: the amount of an item move travels as one byte. A whole stack of more than 255 moves only its count modulo 256; 256 pieces count as 0. A failed test gets no answer. An unknown target code, or a trade with no Shop, loses the item (Medium in play) (ITEM-438, High / Medium).

- First game, Shop shelf: an arrow is drawn only if the list goes on that way; at a bound there is no arrow, only the background. With the pointer on it the upper arrow is `ShopArrow1` and the lower `ShopArrow2`, else `ShopArrow3` and `ShopArrow4` (SHOP-422, High).
- First game: the shelf frees its pieces with itself; the trade table frees its list but not the pieces in it; the strip of the pack has no list of its own. The Shop's Exit button and Esc give the table's entries back before the leave (Medium); other ways out were not followed (SHOP-423, High / Medium).

## Unread routines of the client, sixth part (first game)

- First game: without a capture a pointer event goes to the first child whose area holds the point and to no second one, even after 0. The owner's handler comes next, so the map scrolls under the pack while the right button is held (MENU-636, High).
- First game Shop: a double click moves a thing between the trade table and its shelf or pack at once, except from a shelf onto a full table (SHOP-204, High / Medium, amended by SHOP-443).
- First game Shop: the trade table takes five different things, with any count of each. A sixth is refused before it is put down; a double click leaves it in the hand (Medium for the release after it) (SHOP-443, High / Medium).

## Readings of routines without a claim, part s (first game)

- First game, map shop: without an open visit Buy and Sell do nothing and Undo logs a line. Leave on a network map seats the unit again though it never left, so that it stands in the list of units twice (Medium in play). A visit belongs to the Player, not to the unit (SHOP-462, High / Medium).
- First game, map shop: a good that another customer bought out stays as an empty cell without picture, number, price or hover text, and nothing can be taken from it (SHOP-463, High).

## Readings of routines without a claim, part t (first game)

- First game, map shop: the shop's own goods on the table of a customer whose line is lost are deleted with it. The shelf keeps the lowered counts for everybody until the shelves are filled anew (SHOP-467, High).
- First game: a shelf's draw can take one kind many times. Drawn pieces that stack share one entry; pieces with effects, potions apart, stay separate. Plain arms get a new count by shape, at most 8 (SHOP-468, High).
- First game: a pack joins two pieces when both stack and their codes are equal, without a look at effects. The shelf compares the effects of pieces that do not stack, in order. Counts are 16-bit and wrap at 65,536 (ITEM-499, High / Medium).

## ROM1 program paths

For release over the Escape menu, see the [related rule](../menu/format.md#rom1-program-paths) (MENU-460).

## Release in the pack strip off its cells

- A thing let go in the pack strip off its cells or on the gold joins an equal stack, else goes to the end, before gold if gold is last. The same for things of the pack and of the figure; a shop good returns to the table. — SHOP-522, High / Medium

## Items used in the town (first game)

- First game: a Book used in the town shop teaches its spell and is gone; a warrior or a known spell refuses it and it stays. A castable Scroll only arms a cast and stays. The next room or hero drops the cast; the pack then shows one Scroll less, the server keeps it. (SHOP-524, High / Medium)
