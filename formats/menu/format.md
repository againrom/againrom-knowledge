<a id="menu--menu-surface-composition-contracts--specification"></a>

# Menu surfaces and input

The main menu composes bitmap overlays over a full-screen background and uses
a pixel hit mask. In-play Esc menus use text rows and a sprite nine-patch.
The command panel and Drop Gold modal have separate state and input rules.
BMP and sprite codecs are defined in their respective references.
— MENU-ASSET-001, MENU-ASSET-002, MENU-MASK-003, MENU-STATE-007,
MENU-ESC-010 (partially retracted), MENU-COMBAT-017

[Repeated interface widgets](widgets.md) specifies shared button, slider,
scroll/list, selection-control, edit, frame and hover contracts, including
their bounded Unknowns. The widget resource population is measured by frame
index and dimensions. — MENU-115, MENU-129

## Asset set (18 files under `graphics/mainmenu/`)

| Entry | Dims | Bpp | Role |
|-------|------|-----|------|
| `menu_.bmp` | 640×480 | 24 | base brooch background (drawn first) |
| `menumask.bmp` | 640×480 | 8 | hit mask — palette **indices**, not colour |
| `button1..8.bmp` | see below | 24 | per-button **hover/highlight** overlay |
| `button1..8p.bmp` | see below | 24 | per-button **pressed** overlay |

The engine (`rom.exe` `R1151`) loads them as
`main\graphics\MainMenu\{menu_.bmp, MenuMask.bmp, button%d.bmp, button%dp.bmp}`, with the
button loop running `n = 1..8` — so there are exactly **8 buttons**, each with a hover and
a pressed variant (MENU-ASSET-001/002). The mask is loaded by a distinct 8-bit loader
(`R1152`) that keeps raw indices; the colour bitmaps by `R1176`.

## Hit mask (`menumask.bmp`)

- 640×480, 8bpp. The palette is the **identity grayscale ramp** `palette[i]=(i,i,i)`, so
  the palette is decorative — the **8-bit index value** is the semantic (MENU-MASK-003).
- The hit-test `R1148` reads the index at the cursor as
  `idx = maskBuf[(y − top)·640 + (x − left)]` (menu origin `(left,top) = (0,0)`), then:

  | index | button | index | button |
  |------:|:------:|------:|:------:|
  | 0x80 | 1 | 0xc0 | 5 |
  | 0x90 | 2 | 0xd0 | 6 |
  | 0xa0 | 3 | 0xe0 | 7 |
  | 0xb0 | 4 | 0xf0 | 8 |

  Asset number = `idx/16 − 7`. Index 0 (background) and **every** other value — including
  the anti-alias edge ramp `0x10,0x12,…,0x1e` (= hot ≫ 3) and stray pixels — select **no
  button** (switch default) (MENU-MASK-004). Of the 43 index values present in the shipped
  mask, only these 8 are "hot".

## Overlay placement (static `rom.exe` tables)

Two contiguous tables, 8 entries × 16 B = `{x, y, w, h}` (int32 LE):

- **normal/hover** — the global at `L06179` (file offset `0x198ed8`)
- **pressed** — the global at `L06180` (immediately after, `+0x80`)

`R1153` places button *i* at screen rect `(x, y) … (x+w, y+h)`, offset by the menu
origin (0,0). Overlays draw **1:1** — each `(w,h)` equals the BMP's pixel dimensions,
each normal rectangle brackets its button's mask region
(MENU-GEOM-005/006).

| btn | hover (x,y,w,h) | pressed (x,y,w,h) |
|----:|-----------------|-------------------|
| 1 | 112, 64, 212, 136 | 116, 64, 208, 138 |
| 2 | 84, 88, 236, 148 | 88, 88, 236, 152 |
| 3 | 84, 236, 236, 152 | 88, 236, 236, 152 |
| 4 | 112, 276, 212, 136 | 116, 272, 208, 140 |
| 5 | 320, 60, 212, 140 | 320, 64, 212, 140 |
| 6 | 324, 88, 236, 148 | 324, 88, 232, 152 |
| 7 | 324, 236, 236, 152 | 324, 236, 236, 152 |
| 8 | 324, 276, 208, 136 | 320, 272, 212, 140 |

Layout: two columns of 4 (buttons 1–4 left, 5–8 right), each column top→bottom.

## Interaction / draw state

- Object fields (menu `this`): `+0x6c` hover-overlay ptr array, `+0x80` pressed-overlay
  ptr array, `+0x94` hover placement RECTs, `+0xa8` pressed placement RECTs, `+0xb8`
  background, `+0xbc` mask, `+0xd8` hovered index, `+0xdc` shown index, `+0xe0`
  pressed-latch index, `+0xe4` per-button disable bitfield.
- Selection (`R1148`): while not pressed, the **hover** overlay of the hovered
  button is composited over the base at its normal rect; on mouse-down over the latched
  button, its **pressed** overlay is composited at the pressed rect. A set bit in the
  `+0xe4` disable field suppresses the overlay for that button (MENU-STATE-007).
- Click (`R0820`): posts a per-button command message (MENU-168): buttons 1..8 post
  `0x425`, `0x426` (Multiplayer), `0x43b`, `0x428`, `0x418`, `0x422` (Server), `0x429` and
  `0x10` (WM_CLOSE, quit), each only when its bit in `+0xe4` is clear.

## Multiplayer route (MENU-168…MENU-172)

The frame handler `R0701` dispatches these messages. Phase is `frame+0x6bc`. Rows 1–2
are MENU-168 and MENU-169, rows 3–5 MENU-169, rows 6–8 MENU-170, row 9 MENU-172. Each row is
High for the dispatcher arm read. The chain from Select Connection through `0x45c` to the
start page is Medium: what posts `0x45c` after Select Connection's Ok was not read
(MENU-169), and the link from the start dialog `L17936` to the button builder `L06382`
was not read (MENU-170). Switch and file names are given by their string addresses; their
texts are Medium (MENU-169, MENU-170, MENU-172).

| step | message or result | effect |
|---|---|---|
| Multiplayer | `0x426` | phase 0; show the character page (network character files, wildcard `L17919`, of the current directory) |
| Play on the detailed creation page, phase not 2 | dialog close | write the network character file, post `0x451` |
| an existing character on the character page | dialog close | with `frame+0x490` bit 2 set, post `0x451` with no write; with it clear, call `R0909` (unread) |
| Select Connection | `0x451` | dialog `L17947`; five protocol switches (`L17948`..`L17949`) preset the provider |
| connection kind | `0x45c` | kind 0 → `0x454` (serial port and baud page), 1 → `0x455`, other → `0x452` |
| start page | `0x452` | dialog `L17936`; its rows accept `0x44d`, `0x44e` (phase 1 start `R1667`) and `0x44f` (phase 0 start `R1323`); `L06382` creates buttons `0x44f` and `0x44e` (link Medium) |
| map choice | `0x459` | map dialog (SESS-100), skipped by the map switch (`L17968`) |
| map entry | `0x457` | send the stored character (not in phase 3): `0x48` for flags bit 0 or phase 2, else `0xbe` when the payload count is nonzero, else none (HERO-243, MENU-170); then `R0099`; failure → `0x45c` |
| Server | `0x422` | phase 3, then `0x451`; in phase 3 `0x452` starts `R1666` directly |

Back and Cancel (MENU-171): the character page's Cancel posts `0x421`, or `WM_CLOSE` when
`frame+0x3b4` holds a string; Select Connection's Cancel returns to the character page, or to
the main menu (`0x421`) in phase 3; the map dialog's Cancel posts `0x45c`; any other close of
the start page posts `0x421`. Escape is in the section on the network pages (MENU-550, MENU-557); on the
creation pages it is Unknown. `0x44e` is "Create" and `0x44f` "Join" (MENU-556). The character send compares an elapsed value with 15000; the
unit is Medium (MENU-170).

## The in-mission command panel (`MENU-COMBAT-018`, `MENU-COMBAT-019`)

The mission root owns a map viewport and a fixed 160-pixel right column. The right column owns,
in draw and hit-test order, the minimap, command panel, character panel and a lower filler:

| surface | local rectangle | 640x480 screen rectangle | 800x600 | 1024x768 |
|---|---|---|---|---|
| minimap | `(0,0,160,158)` | `(480,0,640,158)` | `(640,0,800,158)` | `(864,0,1024,158)` |
| command | `(0,158,160,238)` | `(480,158,640,238)` | `(640,158,800,238)` | `(864,158,1024,238)` |
| character | `(0,238,160,480)` | `(480,238,640,480)` | `(640,238,800,480)` | `(864,238,1024,480)` |
| filler | `(0,480,160,H)` | empty | `(640,480,800,600)` | `(864,480,1024,768)` |

The command panel has no child controls. Its eight hit cells are 34x34, row-major, at
`left=8+34*(i&3)`, `top=7+34*(i>>2)`. Right and bottom are exclusive, as in `PtInRect`.
Inventory, spellbook, portrait and Esc controls are in the character-panel sibling and must not
be attached to this object. That sibling is not display-only: an admitted inventory-item release
can arm Cast mode 5, and its transfer branches can produce item orders `0x22/0x32`
(MENU-COMBAT-017, AI-PANEL-123). The measured inventory-open route appends the inventory grid to the map view, correcting the partially retracted parent clauses of MENU-COMBAT-017 and SESS-INPUT-037 (MENU-088). The grid also transfers the selected item on
physical left-up through vslot `+0xa4`. Destination code 2 accepts a valid hit as an insertion index
and uses merge/insert-before-gold/append fallback for `-1` or an out-of-range hit.
The grid also owns two left-down edge strips that scroll its viewport, and left-button move starts
an item or money drag before that release. Its three right-button edges are consumed no-ops. None
of these inventory controls is physically part of the command-panel object.

| i | rect | tooltip / key | action |
|---:|---|---|---|
| 0 | `(8,7)-(42,41)` | Attack / A | arm mode 1 |
| 1 | `(42,7)-(76,41)` | Move / M | arm mode 2 |
| 2 | `(76,7)-(110,41)` | Guard / G | immediate order `0x17` |
| 3 | `(110,7)-(144,41)` | Defend / D | arm mode 4 |
| 4 | `(8,41)-(42,75)` | Cast / C | arm mode 5; suppressed while cast UI is open |
| 5 | `(42,41)-(76,75)` | Swarm / S | arm mode 6 |
| 6 | `(76,41)-(110,75)` | Stand Ground / T | immediate order `0x18` |
| 7 | `(110,41)-(144,75)` | Retreat / R | immediate order `0x14` |

Tooltip source is `main.res::text/main.txt[i]`. Russian labels, in the same order, are
`Атаковать`, `Идти`, `Охранять`, `Защищать`, `Колдовать`,
`Идти в боевой готовности`, `Держать позицию`, `Отступить`; the accelerator letters remain
Latin. A tooltip appears only while the panel and cell are enabled, no special cursor or child
dialog is active, and screen-state bits `0x0a` are clear (MENU-COMBAT-019).

The draw is four 160x80, 24-bpp BMPs. Inactive: `HeadsR.bmp`. Active: draw `CommandBarR.bmp`,
copy the same 34x34 cell from `CommandEmpR.bmp` over every disabled cell, then copy the selected
cell from `CommandDnR.bmp`. Icons and borders are embedded in these full-panel images; there is
no separate hover image. Left down acts immediately, double-click aliases it, and left-drag
repeats it as the pointer crosses enabled cells. Right up sends map cancel `0x405`; the other
right edges are no-ops (MENU-COMBAT-018/019).

**Customisation boundary.** Geometry, cell order and action binding are executable constants.
Labels and every visible pixel are resource data. Enlarging the panel or adding a ninth cell
requires code and new art; replacing a label or embedded icon changes only resource bytes.

## The Drop Gold modal

The mission root always constructs a 296x168 dialog at `(100,height-200)-(396,height-32)` (height is the screen height) and stores it at
`campaign+0x10c`. It is attached only when physical `WM_LBUTTONDBLCLK` on the inventory
grid hits the sentinel gold cell (`item+6 == 0xffff`) while the local purse is positive.

Its children, in construction order, are an amount edit id `0x989685` at local
`(30,65)-(266,85)`, action button id `0x989681` at `(68,118)-(138,138)` posting `0x445`, cancel
id `0x989682` at `(158,118)-(228,138)` posting `0x446`, and two text rows at
`(20,20)-(276,40)` and `(20,40)-(276,60)`. Button labels are
`dialogs.txt[0..1]`: EN `Ok` / `Cancel`, RU `Принять` / `Отменить`; auxiliary strings
`[46..49]` supply its auxiliary strings. The modal input contract is `AI-PANEL-123`: buttons arm
on left down and post on an inside left up.
The modal own Enter aliases action; Esc aliases cancel. A focused cancel button
consumes Enter as cancel before the modal own slot (MENU-093).

Action parses the edit, resolves the entered amount, subtracts it from the purse and emits opcode
`0x23` at the current map cell before closing. Cancel closes without an order. Its screen placement
and child geometry are executable constants; all six strings are localised `main.res` data. The generic dialog-frame assets are outside this command-panel contract.

Every measured modal open sets text to `0`. The fresh edit constructor sets
caret and selection fields to zero; its open-time text setter does not reset
them. Opening tests the client purse, while selection/ownership admission
occurs later (MENU-090). MENU-088's explicit selection-reset clause is
partially retracted by MENU-091; its parent/focus and clear-suppression facts stand.

The generic edit maps Left/Right/Home/End and Backspace/Delete. Shift changes
selection endpoints. Backspace edits before the caret without a local endpoint
store; Delete first removes a positive selection, otherwise edits at the caret.
The admitted character/insertion bodies contain no digit-only test. Tab uses
generic focus traversal, reversed with Shift (MENU-091, MENU-093).

Action copies the text literally, scans it with `%f` and converts the float
to an integer without checking parse success (MENU-092, its formatting clause
partially retracted). A sign, digits, one point, digits and an `e` exponent
count; any other byte, a comma and `%` included, ends the number. Fractions
are cut. From 2^31 on the low 32 bits count: `3000000000` gives -1294967296,
`1e19` gives 0. An amount above the purse takes the whole purse; the server
refuses 0 and below. Text without digits converts an older stack value: the top
of the root view, 0, so a deleted 0 and Enter drop nothing (MENU-391, MENU-437)
(Medium: it rests on the system's rectangle test). The action button was not read. The number passes through a 32-bit float.
For a matched positive gold source with no arithmetic overflow, selection
below its quantity creates a copy holding the request and leaves the remainder;
selection at least its quantity creates a copy holding the old quantity and
retains a zero-quantity sentinel. Zero/negative requests are not rejected by
that helper. It stores campaign selected object/index/source, then modal action
debits client Player `+0c`, enqueues `0x23`, clears selection/cursor fields and
deletes the temporary object. A refused resolver has no null-result guard in
the action body. Cancel bypasses those operations (MENU-093).

Server `0x23` independently resolves the packet Player and its first actor,
requires a positive affordable amount, debits Player `+38` and creates or adds
to Sack `+3c`, using a per-axis distance limit of 2 and an actor-cell fallback.
Its local arm ignores the Sack wrapper's zero return after that debit. Pickup
credits positive Sack gold to the looter's owner Player. Runtime refusal/refund
and client reconciliation remain Unknown (MENU-094).

The Player/Sack serializer bodies write current server `+38/+3c`; Player gold
uses a reversible XOR and Sack gold a direct four-byte scalar. LOAD restores
those scalar sources for later consumers. Native round-trip, post-LOAD pickup
and SAVE-before-queue-execution remained Unknown there (MENU-095); such a SAVE holds the whole purse (SAV-1951).

## The in-play Esc menus (`MENU-ESC-010` (partially retracted)…`MENU-INPUT-016` (partially retracted))

Two surfaces, not one. `VK_ESCAPE` reaches the frame window's `WM_KEYDOWN` handler
`R0231`, which reads the UI state word `campaign+0x3dc`:

| state | meaning | posts | constructor | screen rect | rows |
|---|---|---|---|---|---|
| `== 1` | map session on screen | `0x416` | `R0362` | `(100,60)-(440,400)` requested, 296×296 at (172,92) drawn | 7 of 8 built |
| `== 0` | town | `0x41f` | `R0363` | `(100,100)-(440,340)` requested, 296×232 at (172,124) drawn | 5 |
| other | — | nothing | — | key forwarded to `campaign+0xcc` | — |

The drawn sizes are for a 640×480 screen; every such dialog snaps its request and centres it (MENU-516).

The town arm additionally requires the `campaign+0x3b4` CString to be empty. The
mission surface is also raised by a 32×32 button on the character-panel sibling at panel-local
`(0x7e,0xce)-(0x9e,0xee)`, whose tooltip is global string index 14 (MENU-ESC-010, partially
retracted: this row is the owning-panel correction).

Entries, in screen order. Labels come from `main.res::text/dialogs.txt` through the
descriptor at `L06197`; `R0668(table,i)` resolves to
`[L04369][table->+0xc + i]` (MENU-ITEM-011, MENU-ITEM-012, partially retracted for one confirmation row only):

| row | mission label (index) | msg | town label (index) | msg |
|----:|---|---|---|---|
| 1 | `~Save Game` (0x22) | `0x41a` | `~Save Game` (0x22) | `0x41a` |
| 2 | `~Load Game` (0x23) **or** `Diplomacy` (0x4c) | `0x418` / `0x43c` | `~Load Game` (0x23) | `0x418` |
| 3 | `Game ~Options` (0x24) | `0x41b` | `Sou~nd Options` (0x25) | `0x422` |
| 4 | `Sou~nd Options` (0x25) | `0x422` | `Abort Game` (0x4d) | `0x41c` |
| 5 | `~Quest Objectives` (0x26) | `0x420` | `~Return to Game` (0x28) | `0x446` |
| 6 | `~End Quest` (0x27) | `0x41c` | | |
| 7 | `~Return to Game` (0x28) | `0x446` | | |

Row 2 of the mission menu is `~Load Game` when `campaign+0x6bc == 2` and `Diplomacy`
otherwise; only one of the two is built. `0x446` is the family-wide close message,
not a distinct action. The first argument of the button constructor is a **control
id, not a row index**.

Disabled at construction — mission menu only; every town row is built enabled:

| row | disabled when |
|---|---|
| `~Save Game` | `campaign+0x6bc` is 0 or 1 |
| `~Load Game` | no file matches `game*.sav` in the game directory (`R1169`) |
| `Sou~nd Options` | `R1170()` returns 5, its `this+0x9c == 0` arm |
| `~Quest Objectives` | `campaign+0x6bc != 2` |

**Accelerator.** The constructor passes an immediate, then `R0700` overwrites
it with the character following a single `~` in the label, lowercased by
`R1173` (CP866-aware). `~~` is an escape. Labels without a `~` keep the
immediate, which on the English release is `Diplomacy` → `D` and `Abort Game` → `E`;
on the Russian release both labels carry a `~` and the accelerator is a different,
language-dependent letter. Hard-coding the accelerators reproduces one release only
(MENU-KEY-013).

**The shared message is not a shared action.** Both surfaces post `0x41c`, and
`R0701` branches on `campaign+0x3dc`: `== 1` raises the five-row confirmation
`R1171` (`Change Map` or `~Victory!` at `0x41d`, `~Exit to Main Menu` at
`0x41e`, `Exit to ~Windows` at `0x10`, `~Return to Game`), `== 0` raises the three-row
`R1172` (the same two exit rows and `~Return to Game`), both at
`(100,100)-(440,340)` (MENU-ITEM-012, partially retracted: the Windows row's message is MENU-318's).
The settings save opens its key for reading only: on Windows of the NT line nothing it saves outlives the program, on 95 and 98 all does (Medium: rule of the system). (MENU-318)

**Geometry.** Each row is a panel-local rect `(40, 40+30(n−1), width−48, 40+30n)`:
252 px wide, 30 px tall, the first starting 40 px below the panel top
(`R1168` with step `0x1e`, `R1177` forcing left `0x28` and right
`width − 0x30`).

**Art.** Neither surface loads a bitmap: the family's art-load slot is `RET`. The
frame is a nine-patch drawn by `R0760` out of `graphics.res::interface/lm.256`
(one writer of `[L03604]`, one reader). Frames 0..8: centre 96×64, corners 48×48,
top and bottom edges 96×48, left and right edges 48×64. Inset 48, horizontal step 96,
vertical step 64. Two passes: a drop shadow of the right column and bottom row offset
`+8,+8`, then the full nine-patch at the panel rect shrunk by 8 on right and bottom.
Frames 9..17 are a second nine-patch at 32/48 px, unused by this routine
(MENU-ART-014).

The tiles cover the frame: the base dialog `R0758` first snaps the panel to W = trunc((W-8)/96)*96+8 and H = trunc((H-104)/64)*64+104. A 340×340 request
becomes 296×296 and its frame 288×288. The objectives sheet (message `0x420`) and the Save window stand on the same base. The sheet is 488 wide; for r rows that fit its height is
trunc((108+17r)/64)*64+104. (MENU-516)

The Save window is 488×360 at (76,60). Relative to its corner: title (40,32)-(448,56), name field (40,68)-(448,92), label (40,104)-(448,128), file list
(40,128)-(424,263), scroll bar (424,128)-(448,263), and the buttons Save (73,287)-(170,311), Delete (195,287)-(292,311) and Cancel (317,287)-(414,311).
(MENU-516; list edge and button rows Medium)
The label is row 144 of `dialogs.txt` and the list's hint row 31, both "Saved Games" in EN; Load draws row 24 over its list. (MENU-516)

The first button reads "Ok" (id 4, message `0x478`, default), the second "Delete" (id 6, `0x474`), the third "Cancel" (id 5, `0x479`): rows 0, 157 and 1 of
`dialogs.txt`, with the tips of rows 32, 158 and 33. Delete alone asks, in a message box 296 wide and as high as its text needs: 232 for two to five rows, then at
(172,124). Its buttons are Yes (id 4, `0x447`, default) at (42,172)-(126,196) and No (id 5, `0x448`) at (169,172)-(253,196). (MENU-566; rows of the text Medium)

**Compositing and modality** are not part of this contract and are specified by the
claims: the whole screen is darkened once, destructively, at shade level 3
(`MENU-STOP-015`, `DLG-DIM-013`); the world stops on the `0x4008` idle gate
(`MENU-STOP-015`, `DLG-STOP-012`); Esc also closes, and the panel is the root's capture
object while it is up (`MENU-INPUT-016`, partially retracted).

## F1 help and the Cast key (`MENU-051`…`MENU-056`)

F1 is posted by the campaign frame's key handler whatever the state word (the F1 key identity
is `AI-KEY-125`), and the frame builds help only when the state word `campaign+0x3dc` is
exactly 1: a map session with no overlay bit set. It is ignored in the town and over panels
that set an overlay bit: the Esc menus, Pause, dialogue panels, the Drop Gold modal, the save
and load chooser panels and help itself. The chat entry and the spellbook popup were found to leave
the word at 1, so help should open over them (Medium: absence over the named routines and a
displacement census; `MENU-051`, `MENU-080`).

Help is the Pause panel's class and constructor call with `text/help.txt` as the text: a
modal panel of constructor rectangle 576x384 snapped to 488x360 and centred, one OK button
labelled from the first line of `dialogs.txt`, no title, and a font-1 text control that adds
a 24-pixel scroll bar when the wrapped text is taller than the body (`MENU-052`; layout in
`TEXT-088`). Both shipped files overflow, so help always scrolls. It stops the world through
the Esc menus' idle gate and closes on OK, Esc or the same close messages `0x445` and
`0x446` (`MENU-053`, `MENU-STOP-015`). The text control holds the initial focus, so Up, Down, Page
Up and Page Down scroll by one line or about one page while it holds focus and do nothing while
the OK button holds focus; the current line starts at -1, so the first Down and the first Page Up
move nothing visible, and Page Down's second branch cannot fire with 12 visible rows; Tab moves focus between the two, and Enter closes help from either (`MENU-078`). The
text control is 382x211 at (40,56) with 12 visible lines, the scroll bar 24x211 at (422,56) with
positions 0..lines minus 12 (range argument lines minus 11), the OK button 96x24 at (196,300); the text is grey with a
one-pixel shadow (`MENU-079`). The scroll bar takes arrow-end clicks, track clicks and thumb
drags, and no wheel route was found (Medium; `MENU-078`, `MENU-304`). A press held on an end arrow or on the track repeats its line or page step, first after more than 150 ms and then more than 66 ms apart; paging stops when the thumb reaches the pointer (`MENU-304`). The key reaches no other help channel in the
searched population (`MENU-056`, bounded).

The C key arms Cast only in a map session with no text entry open, a nonzero selection
count and `view+0x144 & 0x24` clear; a second press while the spellbook popup exists is
consumed (`MENU-054`). With no selection or `view+0x144 & 0x24` set, the key falls to a second
dispatch that returns 0; the frame handler discards that 0 and always calls the MFC default (`MENU-054`, `MENU-063`). Cast mode is
armed only when a selected object set capability bit `0x200`; for a nonempty selection with
the bit clear the key is consumed with no message, sound call or state change, and an armed
Cast posts `0x408` to the right column and chooses no spell (`MENU-055`, `AI-SPELLCAP-288`). The
`0x408` shows no popup: it resets one field in three right-column panels, and the spellbook popup is
the separate object `campaign+0xec`, opened by the key's own routine and never given a current spell
by the C path (`MENU-064`, `MENU-065`).

## Settings shortcut and speed notices (`MENU-057`…`MENU-059`)

In a map session, Ctrl plus W, F, H, U, L, N or O changes one setting and appends one line
to the map message line: retreat mode (W, three states), formation (F, three), show health
(H, two), autoheal (U, three), flying damage (L, two), day/night changes (N, two) and
smoothing (O, two). The line is slot `base + new state` of the shared text array, with bases
94, 97, 100, 218, 102, 104 and 106; the arm reads no table of state names (`MENU-057`).
Retreat, formation and autoheal also send a type `0x46` record before the post. The numpad
speed keys without Ctrl, in a campaign session on the map screen, step the speed index by
one within 0..8 and post slot 108 plus the clamped index through the post that drops a
duplicate of the newest line; the Ctrl variants post nothing (`MENU-058`).

Autoheal's states 0, 1 and 2 send `Player+0x58` = 100, 50 and 0, the percentage of maximum mana a human participant's mage must exceed before its group-pass heal arm casts Heal. There is no direct call to the heal routines in the key handler or the record's arm; the patient is the mage itself when its health differs from its maximum, else the first damaged ally of the block list, centre first, then rings 1..R. At 100 the arm does not heal while mana is at most its maximum. The escort heal `R0305` is not covered (`MENU-221`, Medium).

All of these lines are grey and live 2000 ms on the message line of `MISSION-MSGLINE-056`:
each is appended below the existing lines, the oldest is removed past the capacity of that
list, and the toggle posts never drop a duplicate. A toggle needs the map screen word equal
to 1, a closed text entry and the Ctrl latch, and the key handler tests no phase, player
count, selection or option; the speed step also needs phase 2 (`MENU-059`,
`MISSION-MSGLINE-057`). The frame forwards letter keys `A`..`Z` to the root as message `0x100` (`MENU-063`). The Pause panel's text is the separate modal-panel line, slot 119, and in the
searched population no message-line line (`TEXT-094`, Medium). Slots 94..116 and
218..220 have no other array reader in the searched population (`TEXT-095`, Medium).

## F12, Backspace and the Alt band (`MENU-060`...`MENU-065`, `AI-378`)

In a map session, with the state word 1 and the chat entry closed, F12 flips the static flag
`L06275`, which starts clear. While it is set the map view's frame routine draws a box in the
box at an offset from `[view+0x10]` and a `%3.1f fps` line from a double it recomputes
periodically; no other instruction references the flag (`MENU-060`). The box is 90x24 at
(width - 120, 0) and the text is right-aligned 38 pixels from the view's right edge at y 0; the
value is draw calls times 1000.0 over elapsed `timeGetTime` milliseconds, recomputed when more
than 1000 ms have accumulated (`MENU-081`). With the flag set the frame also presents the constant
rectangle (360,0)-(450,24), which is the box at 640x480. At 800 and 1024 the box lies outside it:
the frame routine then shows it through its damage rectangle, which is the whole view when the map
scrolls, or an overlay over it, and any whole-screen present shows it too (`MENU-305`; what a player
sees there is Medium). The constructor explicitly starts
the rate at double 0.0. The first draw primes its previous timestamp, and sampling
runs before the F12 flag test, so a later first activation can show an already
sampled value. The F12 toggle does not reset sampling (`MENU-083`). The selected
font is `graphics.res::font1/font1.16` with `font1.dat` advances; both complete
nodes match between the measured EN/RU roots (`MENU-084`).

Box and shadow use component 8 per channel; the glyph samples index a 16-entry
ink ramp with components `17*i`, `i=0..15`, and the shadow is offset (1,1).
Surface-derived masks determine the truncating channel shifts. With supplied
RGB565 masks the box and shadow word is `0x0841` and ink entry 15 `0xffff`;
RGB555 gives `0x0421` and `0x7fff`. Active native masks and displayed pixels
remain Unknown (`MENU-085`). The map view's own Backspace arm requires
screen word `1` and closed chat, clears the message line through three
SetSize-like calls on its text, colour and lifetime arrays, and returns `0`
(`MENU-061`). The mapped ordinary map objects' own Backspace slots add no
effect after that clear (`MENU-082`).

The GUI offers ordinary keys to focus, then children in insertion order,
then the own slot. A nonzero return stops that route; zero permits another
offer to the focus object if it also appears in the child list. The key walk
has no visibility/enabled filter. Map entry clears root focus; later dialog
opening can set immediate-parent focus (`MENU-063`, `MENU-086`).

Opened chat focuses its text child. Backspace returns `1`, takes the current
byte-string prefix of length minus one, trims a leading classified run,
and restores the last stored row when the result is empty. The classifier's
whitespace interpretation is Medium. This route suppresses message-line
clear (`MENU-087`). Drop Gold becomes root focus. Its edit requires focus
flag `4`, a parent and flag `1`; Backspace deletes before a positive caret
and returns `1`, or returns `0` at caret zero. Both admitted outcomes update
the edit time and notify the parent with `0x46d`. The modal's screen bit `8`
independently suppresses the clear (`MENU-088`, whose explicit selection-reset
clause is partially retracted by MENU-091).

These are conditional native handler facts. The 96-table common-GUI
signature and 42 keydown targets do not close every live map-session
descendant/focus route; further actions remain Unknown (`MENU-089`).
Alt+Backspace and Alt+F12 arrive as system key messages, which the frame
procedure leaves to its default arm, and reach neither arm (`MENU-082`).

Alt plus a letter B..Y except S broadcasts one type `0x46` record with sub-selector `0x80` and the
index letter minus `A`; Alt+S is the screenshot (`MENU-062`). The record's receiver arm is a debug
console that acts only for a Player whose privilege byte exceeds `0x32`. A fresh Player holds 0, and the chat line
`#Chicken` sets it to `0xff` (`MENU-102`, `MENU-103`). D toggles turn tracing, T script tracing, Q the AI admission override
and prints its state, H prints a help, I the last-turn and average-turn AI statistics, U the
mission unit experience; the other 17 keys do nothing (`AI-378`).

The I reply is ten lines: the heading `Last Turn Statistics:`, an empty line, a turn line, an AI line, an empty line, then
the same for `Average Turn Statistics:`. Times are milliseconds of the AI driver, the script pass, the activity recount, the
Group walk and one actor's order tick. Averages divide sums kept since the session was built by the count of driver runs. The
count is saved and the sums are not, so averages read low after a LOAD (Medium) (`SESS-236`).

The console tests no participant flag, and the byte can be raised only where `#Chicken` acts
(`AI-397`, Medium; a Player privileged earlier in the process is not excluded). A reply is a `0x91` record with addressee 0, which the send routine takes as all connections; the server object skips a connection whose word `+8` is 0 (read as its player id, Medium), and the client draws the text as a map message line for 10000 ms (`AI-398`, `TEXT-206`).

Chat lines that begin with `#` reach one typed-command parser of 13 literals and 12 commands (`MENU-099`), which returns at once on
a map whose participant flag is set (`MENU-100`). The privilege byte is checked by nine arms of the 12 commands
and not by `#modify`, `#event` or `#Chicken` (`MENU-101`); `#Chicken` raises it to `0xff`
(`MENU-102`). The byte is not saved and a LOAD leaves it at 0 by the constructor route (`MENU-103`, Medium). It stays through a
mission end, the town and the next mission start (Medium) for a Player with `+0x28` = 0 and a name other than `Self`, as the trace flags do; Safe mode ends with the mission (`SESS-235`). The commands:

| Command | Effect | Claim |
|---|---|---|
| `#create [N ]<name>` | N gold for `Gold`, else N of a named item in the hero's inventory | `MENU-104` |
| `#modify self\|army +god` | modifier protection and damage-kind bytes to 100 | `MENU-105` |
| `#modify self +spell <id>`, `+spells` | spell id, spells 1 to 28 into the spellbook | `MENU-105` |
| `#modify self\|army +knowledge` | Diary resend to the client | `MENU-105` |
| `#summon [hero ]<name>` | N creatures or one hero; with `hero` a Human in hero mode, class 0x21 to 0x24, with his row's equipment, who belongs to the caller and passes the end-of-mission cull (Medium for the next map). The words are read as count, hero, name; with `hero` the count is 1; without a name the program ends (Medium) | `MENU-106`, `UNIT-741` |
| `#killall`, `#kill all`, `#kill cheaters`, `#kill <name>` | kill the actors of the targets | `MENU-107` |
| `#pickup all` | every Sack picked up by the hero | `MENU-108` |
| `#show map`, `#hide map`, `#victory` | opcode `0xaa` selector 1, 0, 2; the last sets no saved win latch (`SAV-1825`) | `MENU-109` |
| revealed map and the book strip | none of the six absolute references to `L01661` lies in the selection fold, the book receiver or the spell bar | `AI-1358` |
| `#event <n>` | event text panel n | `MENU-110` |

Both commands compare a name byte by byte: case, underscore and blank count, only blanks in front are cut. `#create` searches each item table from the last row to row 1.
`#summon` takes the first equal row: creatures in rows 26, 27 and 63 upward of Units, heroes from row 1 of Humans. No installed name stands twice (`MENU-104`, `MENU-106`, amended, High).

`#summon` tries 6 random cells from -1 to +2 around the hero on each axis, then the 3 by 3 square in order. With no free cell the creature is
deleted without a message (Medium), and the next one follows (`UNIT-698`, High / Medium).

Three broadcast notices report a cheater, an ineffective use and a successful use (`MENU-111`). After
`#kill <name>` the third names the killed Player; a name no Player has gives no notice (`UNIT-721`). The
phase-3 host console adds `disconnect <id>` and `curse <id>` (`MENU-112`). No other cheat input was
found in the searched populations (`MENU-113`); the SAV consequence of each state change is
`MENU-114`, for `#victory` with `SAV-1825`: a later SAVE holds the earlier latch.
After Continue, SAVE and LOAD of a mission won by its trigger the panel appears again; see `SESS-307`. (SAV-1825)
Mission Failed after a second Continue in mission 10 is the script's guard on unit 21 (check 18): she was dying at the SAVE. It does not need the LOAD. (SESS-307)

The frame handler never reads the map key handler's return: it forwards the key, then always
calls the MFC default, so a return of 0 only lets the root offer the key to its other children
(`MENU-063`).

<a id="open--not-established"></a>

## Game Options and Sound Options dialogs

Both dialogs are modal children of the campaign window and share one dialog
base. The base snaps width to `96k+8` and height to `64k+104`, centres
the frame and paints an 8 px shadow. Esc sends `0x446`. — MENU-077

Game Options has 19 controls with local option copies. Only OK exports them,
in fixed order, with Animation 0 forcing Lighting 0 and three party commands.
Cancel and Esc export nothing. The speed maximum is 8; positions 0..8 select
rates `8,10,12,14,16,20,24,28,32` and integer sub-tick intervals
`125,100,83,71,62,50,41,35,31` ms. Native cadence is unmeasured.
The builder disables speed exactly for campaign phase 0 or 1. Named writes
place 0 on transport setup/shutdown and a shared menu tail, and 1 on a
transport-backed session-construction path. These are bounded interpretations,
not complete screen or network-role names. Opening Game Options requires
screen mask 1 and does not test the phase, so a joined or hosted session opens
it with speed disabled (Medium: composed, no run). The plus and minus keys
need phase 2. A town load takes the position from the save. A mission start in
any other phase than 2 sets position 4. In the paced loop sixteen sub-ticks
take at least 2000, 1600, 1328, 1136, 992, 800, 656, 560 and 496 ms at
positions 0..8. — MENU-376
In phases 0 and 1 the game steps go on behind the open menu; only phase 2 holds
them (Medium in play), and lateness up to step 0 of a round is not made up.
— MENU-390
— MENU-073 (amended), MENU-074 (amended), MENU-147 (amended), MENU-148 (amended)

Each of the eight check boxes, the speed slider and the three radio groups
carries a hover tip as its last constructor argument; captions and radio items
are set separately. Five check boxes use one text line as both tip and
caption. A tip that is null or empty raises no box (Medium). All named lines
are non-empty in EN and RU. — MENU-073 (amended)

On screen Game Options is 488x424 at (76,28) on 640x480, (156,88) on 800x600
and (268,172) on 1024x768. A control's screen rectangle is its dialog rectangle
plus that origin, and nothing scales: OK is 145,396,285,420 on 640x480. That no
later step moves a control is Medium. — MENU-400

Losing focus does not release a control. The focus handler clears the active
flag and three modifier latches; the container keeps its captured control. A
slider dragged when the player switches away follows the pointer again on the
return, with no button held, until the next button-up or until the pointer
leaves an end arrow. The case where the
system still delivers the outside button-up is not excluded (Medium).
— MENU-401

The mission menu opens only at state word 1 and builds the Game Options button enabled in every phase. Save is disabled in
phases 0 and 1; Load exists only in phase 2 and gives its place to Diplomacy elsewhere. The pressed button closes the menu first, which
leaves the state word at 1, and the dialog then opens. With another bit left in the word, such as the shop's, it does
not. The frame is 488 by 424, at (76,28) on 640 by 480; the control rectangles are relative to it (Medium). — MISSION-183

Sound Options has 15 controls and no Cancel button. Volumes and Random Order
change config immediately. Selecting a track changes only the dialog-local
row; Play separately applies playback selection. OK exports only Acknowledgments
and clears player flag `+0x68`. Esc discards Acknowledgments and local row
selection, retaining immediate config and issued player changes. MENU-076's
row-retention clause is partially retracted. — MENU-075 (amended), MENU-076 (amended), MENU-151, MENU-152

The Sound Options frame is 488 by 360, centred on the screen; its children have
fixed offsets from its corner. The track list ends on a whole row, at 158 with
a font height of 15 (Medium), and its scrollbar is (424,80)-(448,158). The
settings object lives from program start to exit: it is loaded once at start-up
and its save routine is called at teardown and before a cutscene; that the
values reach the registry is not shown. A missing picture bank stops the
program with an error box at start-up; a missing `dialogs.txt` throws there.
— MENU-389

After LOAD of a save taken past Continue, the server sends the success message
again when the win counter is 1 and the hero lives. The client then builds the
success panel again, except where it leaves the mission at once (Medium). No
stored Continue bit was found. — MENU-388, SAV-1825

In one EN run the server sent the success message again after a LOAD of a save made after Continue, and the panel was
on screen within 3 s (SESS-307, Medium).

Slider changes send `0x46d`; captured release sends `0x473`. Effects release
requests `units/sword` at effects attenuation and speech release requests the
fixed `sfx/mf_merc/select2.wav` at speech attenuation, through the DirectSound
sample service. Both use pan 0, repeat 0, priority 220 and frequency 0.
Music has no dialog-local release preview. No press, drag or release of a slider
asks for the shared click (High); a press on an end piece gives no test sound.
The map view answers the effects change's `0x484` with one ambient scan
(ANIM-448). Native audibility is Unknown. — MENU-149 (amended), MENU-150

Speech slider id 8 sets `[L02739]`, default -700, saved as `SoundSpeechPos`;
effects id 7 sets `[L02733]`. Voices add speech once to distance attenuation;
effects add effects attenuation. No read instruction combines them. — ANIM-128

The close follow-up `0x44c` reaches the campaign, clears modal bit 8 and
destroys the dialog. On the mission opening route the mask returns 9 to 1.
The read tail refreshes the underlying root without rebuilding the mission
menu. That menu closed before the options opened, so Esc leads to the mission
map (Medium for the picture on the screen). — MENU-151, MENU-368

In one EN run Escape in the mission Game Options showed the map, not the mission menu (MENU-430, Medium).

## Unknowns

- The `+0xe4` disable bits' source (which buttons start disabled) and the non-WM_CLOSE
  command-message meanings — needs further `rom.exe`/runtime.
- The DIB loader's row order (top-down vs flip) is inferred from the 8/8 placement bracket
  ; the screen y here is top-down. Its native row-order behavior remains Unknown.
- What each entry's raised panel then does. `MENU-ITEM-011` and `MENU-ITEM-012` name the constructor and rect each
  message raises and stops there; the two exit rows of both `0x41c` confirmations are read in MENU-318.
- Whether a click landing outside an Esc panel changes anything: the panel holds the root's mouse
  capture and the slots read drop the click (`MENU-INPUT-016`, partially retracted).
- The native pixel value of the help panel's grey text and of the readout box (`MENU-079`, `MENU-085`),
  what the three right-column panels' fields set by `0x408` mean and whether the Cast popup's
  sound call plays a sound (`MENU-064`).
- The first visible F12 rate after an entire native startup (`MENU-083`), whether a
  single-player session loops the Alt record back (`MENU-062`), the readers of the two console
  trace flags and where a client shows the console's chat lines (`AI-378`), arbitrary later
  root/descendant focus and further Backspace effects (`MENU-089`), and whether the save and load chooser panels embed a native
  child window that takes F1 (`MENU-080`).
- Whether a phase-3 or networked session delivers the settings keys, the interval of the tick
  message that expires message-line lines, and the receiver's use of the `0x46` records
  (`MENU-057`, `MENU-059`).
- Complete Game Options poster coverage;
  and the consumer of the
  music player flag set at build and cleared only on OK. MENU-073 and MENU-074
  are amended; MENU-076's row-retention clause is partially retracted.
  — MENU-147, MENU-151, MENU-075, MENU-076 (amended)

## Map cast cursor refusal

The armed-mode-5 and selected-cast hover paths replace cast with move when
capability 0x400 is set. A following click dispatches by its current cursor,
so the move arm calls the move builder; a silent refusal is not established.
Modifiers, panel/held-item overrides, cursor pixels, message/sound and delivery
remain bounded by unread helpers and runtime. — MENU-CAST-153

After such a replacement a click with a nonempty selection issues a move order `0x16` through `R0215` and the
click's tail clears a nonzero armed mode; the click casts nothing. An empty selection keeps the mode. — AI-1286

The sheet painter class `L14068` is not a child of the final stage; it is a child of a separate page object built
by the same frame constructor (child `0x462`, (0,0)-(160,480), of a class `L21316` page; "only" is Medium, from a
census of direct calls). Whether that page is shown with the generator's final page is Unknown. — MENU-215

The cursor manager's use-count routine R0323 has 12 direct call sites: the
cursor setter, the poll, and routines whose callers were read only in part (Medium).
The poll steps the frame index and draws it, so, where the poll runs with the use
count at 1, a cursor registered with more than one frame is drawn at index 1 and
above (Medium for the mission map). — MENU-176

The poll has no screen test; it returns at once while a surface is locked. The town, shop, inn and school openers set `wait` first and the one-frame `default` last, so
the cursor animates while a screen loads and stands still after it (Medium: a held item's cursor was not read).
— MENU-344

In one EN run the cursor of a weapon held in the shop had one frame and did not animate (MENU-424, Medium).

While an Esc panel is shown, the panel render calls the cursor forwarder with the
default cursor after its first present, and the map hover routine R0219
returns before any cursor call because the session word is not 1; other writers
were not excluded. — MENU-177, AI-CURSOR-193

The same order holds for every panel shown by the common opener: previous cursor
in the first present, default cursor after it. Drop Gold sets the default cursor
after the root's paint, which holds its first present. In a running mission no
later change by pointer position was found: the map and column selectors are gated
by the session word or by a message the idle routine does not send then (Medium).
In the town it does send that message; the selectors there were not read.
— MENU-177, MENU-208, MENU-307

The first frame with the mission Esc panel carries the cursor of the last
setter call before Esc; later frames carry slot 0 unless a setter call runs
(Medium). The cursor setter has no stored-pointer caller; three pointer
selectors need the session word equal to 1; the fourth runs on message `0x402`;
the idle branch and the pacer routines do not post it while the panel is up,
and four other `push 0x402` routines were not read. Medium that nothing else
sets the cursor while the panel is up. — MENU-208

The documents panel selects bitmap elements 1 on hover and 2 on press for the
two arrows, and 2 and 3 for OK; OK element 1 (Ok_on) is selected by no arm of the
routine R1160 that stores the arrow and OK states; other writers of the OK
state and the paint reads were not read. — MENU-178

An armed Cast posts 0x408 to three receivers that each store one field, passes
registry slot 7 to the sound routine, and its close routine stores no spell word
in its own body; the third field is read by the minimap paint gate R0310, and
any other reader was not searched (Unknown). — MENU-180

The slot-7 request is `ibook` at priority `0xdc` and sounds whenever a channel
is free or holds a lower priority. The popup close posts `0x408` again, so the
three fields get the same values as at the show, and it leaves the popup's
current spell slot; the popup's right-button slots set that slot to -1 (Medium: the message of the
two slots comes from TOWN-211, partially retracted, through MENU-195). — MENU-209

## Paint order of a mission frame

A mission frame is one message `0x402` to the root `campaign+0xcc`. Each idle pass sends it once, by a direct
call of the root's slot `+0x48`, when `campaign+0xbc` is nonzero: the normal pacer after its step loop and edge
scroll, and the paused path. The idle tail then sends `0x462` to the root in every branch. Medium that these are the
only senders: four `push 0x402` sites of an older census are in routines not read. — MENU-236

The root offers `0x402` to its children in list order. The map view first offers it to its own children and runs
its frame routine `R0379` only when they return 0 (`jne L01232`), so the right column receives it next and
passes it to its four children in list order. The jump table of the map view's switch is an older claim's. Each
widget paints into the back surface and presents its own rectangle; the cursor is composited at every present.
— MENU-237

| step | surface | builder | gate in the frame |
|---|---|---|---|
| 1 | map: terrain and the ten object phases | `R0379` (MENU-238) | — |
| 2 | black edge fills | `R0718` from `R0379` (MENU-238) | locals `[ebp-0x64]`, `[ebp-0x38]`, width 800 (meaning not read) |
| 3 | 16-px strip at the view's right edge (pieces 158, 80, 242 px high) | sprite slot `+0x38` from `R0379` (MENU-238) | always; the piece art depends on view and panel state |
| 4 | damage numerals | `R0570` (MENU-238) | — |
| 5 | message lines, clipped to the view (0, 0) to (W-160, H), so over the strip and never on the panel | `R1276` (MENU-238) | — |
| 6 | F12 rate box | `R0379` (MENU-238) | `[L06275]` set |
| 7 | the map view's children, in list order | each child's slot `+0x2c` through `R1991` (MENU-238) | `vt+0x20(this,0x20)` returns 0 |
| 8 | map view present (dirty rectangle, then the F12 box) | `R0351` (MENU-238) | — |
| 9 | minimap | `R0310` through slot `+0x34` (MENU-237) | the minimap's gate: `+0x3dc` = 1 (MENU-237) |
| 10 | command panel | `R0316` through slot `+0x34` (MENU-237) | word 1 and `+0x6c` |
| 11 | character panel | `R0389` through slot `+0x34` (MENU-237) | word 1 or 3 and `+0x60` |
| 12 | filler, widget 8 (its hover lines: MENU-071) | `R0349` through slot `+0x34` (MENU-237) | word 1, fit test, `+0x5c` |

Steps 9 to 12 each present their own rectangle. Medium: a map view child that returned nonzero for `0x402` would
skip steps 1 to 8 and 9 to 12; those child slots were not read. — MENU-237, MENU-238

The order of siblings is the order of their child list. The paint walk and the `0x402` walk go from the first child
to the last and read no position or z field (High, as older claims read the walks); the paint walk is skipped when
`vt+0x20(this,0x20)` is nonzero. If AddChild appends, a later-attached sibling paints over an earlier one (Medium:
the array insert behind AddChild was not read). The root and the column paint nothing of their own. At entry the root
holds the map view and the column; the map view later receives the inventory grid, the spellbook, the tip popup and
the chat entry in the order they open, and the root receives every shown panel. A root subtree paint repaints
everything in that order and presents once. Medium that no other routine inserts at a position. — MENU-239

The mission tip popup is child `0x10` of the map view at (10,20)-(370,188) in the map view's coordinates, and a
new tip deletes the older one. It is painted in step 7, after the message lines, in its list position among the
inventory grid, the spellbook and the chat entry. Its paint slot is held by 31 dword locations; four are identified
as a class slot (both Esc menus, the Drop Gold modal, the tip popup), and those three panels are root children that
paint after the right column. The other 27 locations were not classified. The mission event text is the dialogue
panel, shown like the Esc menus; whether its class uses the same paint slot was not read. A panel shown over a tip
darkens it with the rest of the screen, and the idle repaint does not reach the tip while the panel stops the idle
pacers. — MENU-240

The message lines are step 5, inside the frame routine, so every child of the map view covers them. The chat entry
is a child of the map view: opening it appends it, lays it out with its bottom edge at the owner's bottom minus the
heights of the open inventory and spellbook (at the owner's bottom when neither is open), and repaints the whole tree
once through the root's slot `+0x34`. Medium for its pixel position and for its place relative to the bands.
— MENU-241

The chat entry is three text rows high and as wide as the view; it wraps by pixel width and refuses
the letter that would start a fourth row. In town the message lines are neither drawn nor aged; they
stay in the list, and the first map pass afterwards removes at most the oldest (Medium). Alt+S writes the screen
to `Allods%04d.bmp`, a 24-bit bitmap in the current directory. The number starts at 0 in each run of the
program, so old files are overwritten. The key arm tests no screen (Medium that it works on every page).
— SESS-247

Showing an Esc menu or the event-text panel ORs 8 into the session word, appends the panel to the root, darkens the
whole screen once at level 3 (the right column included), presents it, then paints and presents the panel. With
that bit set the idle handler runs no pacer arm and sends no `0x402` or `0x401`, so the idle repaint does not reach
the map or the column; the darkened pixels stay. Medium: four `push 0x402` sites of an older census are in routines
not read, and the root's slot `+0x34` repaint is not halted. The idle tail still sends `0x462` to the root; no panel
class's handling of it was read. The Drop Gold modal sets the same bit by another route: its opener is appended to
the root and repaints the whole tree once with the modal last, with no remap in the opener (Medium: the modal's own
slot `+0x80` and paint slot were not read). The opener runs only when `cmp word [eax+6],0xffff` is equal and a count
is above zero. — MENU-242

The interface panels are the right column; on the route read there is no panel bar along the top edge, and the
minimap is the column's top child. On that route the column's children are the last widgets a frame paints. Only a
shown panel's darkening, the panel itself where it overlaps the column (the event-text panel does at 640x480, the Esc
menus do not, at 640x480) and the cursor cover the column on the route read. Along the top of the map view the order
is message lines, F12 box, tip popup, cursor. Medium for the negative: the population is the route read, not a
census; the clip of the map view's child walk, the rectangles of the inventory, spellbook, chat entry and tip, two
present sites, four unread `push 0x402` sites, other root children and other callers of the root's slot `+0x34` were
not read. — MENU-243

## Held item, unit sheet, documents panel and cursor slot 25 (first game)

- The first mouse move with the left button held over a pack cell takes the item, unless the primary is foreign or its draw state
  refuses an item of the two lowest classes: one unit, or the whole count while Shift is held. No distance is tested, and the press takes
  nothing. The item's picture becomes the cursor with hot spot (40,40). Button-up restores the default cursor and drops at the hit cell. —
  MENU-271 (partially retracted), MENU-460
- The release goes to the panel under the pointer. The pack inserts at the pointed cell; the character panel wears or uses the item; the book
  panel returns it to the pack; the map drops it. The minimap and button panels clear the hold with no command,
  and gold released there leaves the client's purse reduced. — MENU-460. A pack item released on panel 5 or 6 comes back with the next change of the pack.
- A worn item is lifted by the first move with the button held, unless the lift refuses: a foreign unit, or the two lowest slots in draw
  state 3, 7 or 8. Released on the panel it is worn again; if the panel refuses, it goes to the pack. The point of the move must lie on the picture of the item; a mage's staff comes off the same way (one EN run). — TOWN-774. A worn item released there stays worn on the server; the next change of worn items shows it again.
  In the shop, over the strip of the pack, it goes in front of the item under the pointer, onto an equal stack, or else to the end before the gold. — TOWN-774
- The experience row of the sheet prints the experience total, for hero and mage the sum of the six skill experiences, with no limit, at level 7 and for a drawable with flag bit 0.
  A hired unit has no such row (Medium). — UNIT-662
- The unit sheet uses level 7 for the local player's hero and 0 (name and side label) for another player's, except a player who holds the local
  one as an ally: his hero has level 7 too. The knowledge table acts on classes 0x40 and above only. Medium. — MENU-271 (partially retracted), UNIT-673
- While the documents panel is open, bit 0x4000 of `+0x3dc` keeps the idle routine from the simulation, 0x401 and 0x402
  passes in the local phase 2; the network client and phase 3 are not held. The close does not reset the pacer. That music
  goes on is Medium. — MENU-272
- No instruction found applies cursor slot 25 (`dice`), Medium. — MENU-269


## Session mode per menu route

The mode word `+0x6bc` is 2 for a new or loaded campaign, 0 from the network menu and for a joined client, 1 for a host that
plays and 3 for a server. The shop message over a mission passes only 0 and 1. — MENU-256 (Medium for the session names)

In the modes 0 and 1 the row Save Game is greyed. A save asked for in a mode other than 2 writes no local file: it sends the file name to the server, which writes a save of that name on its own disk. No way there was found for a
client (Medium). — SESSION-391

## Name comparison of the console commands (first game)

The name of `#kill <name>` is compared case-sensitively under every system code page. — MENU-107, TEXT-242

## Character panel halves, message 0x419 and a missing mission map (first game)

- The columns W - 16 to W - 1 beside the character panel show `HumanBackL.bmp` or `TextBackL.bmp` (16x242), chosen together
  with the panel's own 160x242 background. The 160x240 figure starts two rows below the panel's top; the 28x38 icon at the
  panel's (0,0) can cover part of those rows. — MENU-281, TOWN-628
- Message 0x419 has one sender, the close of the load panel, after bit 8 of the mask is cleared. The mask is then 1 from the
  in-game Esc menu and the failure panel, 0 from the town Esc menu and the main menu, 1 or 0 from the load key, all Medium. —
  MENU-282, MISSION-LOAD-060
- `frame+0x3b4` was found filled only from the third line of the file named by `-aslfile` (Medium that no other writer exists). With the mission map absent the start
  logs an error and the client waits 60,000 ms before it gives up; that nothing else reaches it is Medium. — MENU-283,
  MISSION-121, SESSION-121


## Session, screen words, options and Drop Gold (first game)

- The F12 toggle writes only its flag. The first box shows the last completed sample (Medium that no
  other store exists); after an interval without a draw
  each draw samples again until the residue is spent. — MENU-316
- In one EN run F12 showed a full rate in the first picture after the key and kept it over the mission menu (MENU-432,
  Medium).
- The music player starts in random mode. The stored SoundRandom sets the checkbox; no copy to the player at start-up was
  found (Medium), and a click applies it. — MENU-317
- "Exit to Main Menu" posts `0x41e`, "Exit to Windows" posts `0x10`. Both end the session through `R1283`. The
  settings save opens its registry key with read access; whether it writes is Unknown. — MENU-318
- In one EN run under the debugger on Windows 11, not as administrator, a changed music volume was not in the settings
  key after Exit to Windows; the process ended with an access violation, cause unread, and whether the save ran was not
  read (MENU-426, Medium).
  The unchanged key needs no fault to explain it: the save writes through a key opened for reading. (MENU-426)
- Readers of the option dwords by absolute operand: Shadows 1 routine, Lighting 4, Animation 12, Smoothing 8 and its key
  arm. Medium that the list is complete. — MENU-319
- At a wide frame the map view, the column, the two lower strips and the chat entry follow the frame; the 640x480 pages
  are centred; the column's widgets are literals, and Drop Gold is a literal box at x 100, y H-200. Rectangles of other
  builders are Unknown. At 1024x768 the document page was seen at x 192 to 831, y 144 to 623. — MENU-320
- In one EN run the first Drop Gold panel turned a typed 500 into 5000, a reopened one a typed 7 into 07; its corner
  was x 100, y H-200 (MENU-433, High for the pictures).
- Drop Gold reopens with "0", the old caret and selection, and focus on the next focusable child. The first open has the
  caret before the "0". Held gold released on the map sends the same command. The dialog sends the cell of
  the player's own drawable; the release sends the cell of the selected primary or of a hero under the pointer within 2
  cells, never the pointed ground cell. — MENU-321
- Gold comes into hand with a mouse move over its cell, not with the press. With gold in hand, clearing the flag of the primary puts the gold back. One way past that guard was found by
  static reading: a raised Ghost of the player on Water, added by Shift+digit or key E and then selected alone by the digit,
  when it precedes the hero in the map walk. The release then sends its cell and the gold is lost (Medium, not seen). A release with a selection count other than 1 deletes the
  held gold and sends no command. — MENU-438
  The Ghost loses the gold on Water only when his id lies in the first hash bucket (2..15, 272..287); otherwise the hero stays primary and the second key returns the gold. (MENU-438)
- In an EN run a release over open ground sent the selected hero's cell; with that cell made to refuse, the gold was lost (MENU-438).
- Bits of `+0x3dc`: 0 map, 1 shop, 2 inn, 3 and 15 a modal (bit 3 has other setters), 4 world map, 5 school, 6 credits, 7 main menu, 8 a timed
  sequence without a found sender, 9 statistics page, 10 character list, 11 hero creation, 12 hall of fame, 13 logos and
  films, 14 documents. The town has none. `inn_ssi.wav` plays over the credits. `tune=N` is a track
  index; an N outside the list leaves the current index. — MENU-322

Bit 9 of `+0x3dc` is set when the statistics page `+0x358` opens and cleared when it closes. — MENU-341

## Pre-create page, documents panel and music stop (first game)

- The pre-create page object is built once at start-up. Each opening reloads its art and resets its fields. While it is
  open the whole page is painted on every `0x402`, sent once per idle pass (Medium that nothing else slows it). Paints per
  second are Unknown. — MENU-342
- In one EN run the character page was painted whole about 2600 times a second under one breakpoint, a lower
  bound (MENU-429, Medium).
- `leftup.bmp` belongs to the statistic panel, `FullStatsL.bmp` to the name panel and to the character page, and one of
  the two `column.bmp` files, by class, to the skill panel (panel names Medium). — MENU-343
- The documents panel's backward arrow subtracts 21 lines, not below 0. At 0 it goes to the previous document at the
  offset that one was left with. The panel reads no key itself; a hidden button closes it on Enter (Medium in
  play). — MENU-346,
  MENU-DOC-009
- The documents panel opens at the first document and its first line each time. The left arrow is never lit at the first document nor the right one at the last, though they still turn pages there. A release on an arrow or on OK acts
  wherever the press was. — MENU-591
- In one EN run Enter closed the document panel, Escape and the arrow and page keys did nothing (MENU-434, High for
  these keys).
- A music fade ends when the player's `+0x14` is nonzero and the buffer volume is below minus its `+0x64`, tested on each due
  service pass. — MENU-345
- In one EN run with no stored SoundRandom the music player was in random mode while the Random Order box stood empty,
  and it stopped 0.68 and 0.74 s after Stop called the fade (MENU-425, Medium).

## Save dialog and music player (first game)

- The Save dialog's row 0, "<<< Empty Slot >>>", makes a new file `gameNNNN.sav` with the lowest free number, counted from 0. Save is
  disabled while the title is empty. A typed title equal to a listed one overwrites that file, and a changed title with a save's row
  selected overwrites that save; no question is asked. Delete asks first and does nothing on row 0. — MENU-472
- The music player's stop keeps the buffer and its position, and start plays on from there. A list replace opens a random track of the new list
  from its beginning. The main menu, the town and hero creation keep a list whose first entry is already theirs; every other screen
  replaces it. After a film from the cutscene list the menu music goes on where it stopped. — MENU-474
- Opening the Load dialog, the cutscene list or the hall of fame does not stop the music. — MENU-475
- The fade takes a duration argument of 2000 ms, cut to the stream time left, which sets its slope; the music stops when the volume is below -80 dB. Its two callers are the Sound Options Stop and the
  fixed-track routine. — MENU-476

- The player word `+0x10` means "a track is open". Stop and play do not write it. — MENU-499
- Each due pass of the fade lowers the volume by one computed step. With 2000 ms and the 100 ms period of the shipped tracks that takes 20 steps from start
  volumes 0, -700 and -1244; a much quieter start takes fewer. The due time advances from its old value, so a late service takes the steps faster (Medium in
  play). — MENU-500
- Hero creation, the main menu and the town compare the first name of the list and keep a running track. The campaign map, shop, tavern, school and
  credits always replace the list. — MENU-507

## Focus, pointer and graphics options (first game)

- Without the focus the program stops the paced and repaint-only map paint and stops following the pointer; the world goes on. Neither handler stops a sound. That the
  system mutes the buffers meanwhile is Medium. — MENU-496
- The drawn pointer takes its position from a poll of the system pointer. A move alone is copied to the visible surface at once, without a map
  paint. — MENU-497
- Shadows off removes the shadows of units, buildings, trees and sacks. Lighting off removes the cell light and the glow over water. Animation off holds
  water, scenery and buildings at the first frame and stores Lighting off. Smoothing off removes the overlay sheets found, not the ghost's and not the second sheet of a sack's shadow (Medium that the list is
  complete). — ANIM-575

## Serial Settings (first game)

The dialog of message `0x454` is "Serial Settings": port, baud rate, parity, flow control and stop bits. It follows OK in Select Connection
for the serial kind and belongs to the network game; no single-player route was found. — MENU-498

## Waiting options, held gold, the first generator page and the demo (first game)

After OK in Game Options the new values are in the view at once and their commands wait. A SAVE at that moment writes the values and not the effect of the commands. (MENU-484, High / Medium, amended: MENU-693)
After LOAD the units use the retreat level of before the LOAD, while Game Options shows the file's, until OK is pressed. (MENU-484)

A SAVE between the client debit of a gold drop and its command holds the whole purse. (SAV-1951, MENU-095, High / Medium)

Gold in the hand stays there through Escape and F1 to F3, and the saved purse holds it whole. (MENU-485, High / Medium, partially retracted: its clause on LOAD)
LOAD empties the hand: the message with the pack of an own hero deletes the held gold. (MENU-485)

On the first generator page Tab and the arrows move only the focus and Backspace deletes a letter. No key changes the portrait or the difficulty. (MENU-488, High / Medium)

The demo's arm for message 0x425, New Game in the release (MENU-168), shows no character page. It builds the male fighter "Danath" with 40, 36, 25 and 17 and starts mission 41. The demo's main menu was not read; that this arm is its New Game button is Medium. (MENU-486, High / Medium)

The two hand slots of the figure refuse both ways while the unit's draw state is 3, 7 or 8. In one EN run a sword went on 0.55 s after an arrow and no further
arrow flew; in the wind-up it was put back. (TOWN-350, High / Medium)

A click on a hired man with a scroll, a sword or a potion in the hand drops it at the holder's cell and selects nobody (ITEM-366, MENU-592). The next click, also the second of a double click, selects him, because the hand is empty. (MENU-772, High / Medium)
The thing falls on the cell of a unit under the pointer only if that unit has bit 0 of `+0x18c`, which a hired man has not, and is within 2 cells of the primary; else on the primary's cell. His figure and card then show because he is under the pointer. (MENU-524)

EN run: a click on a hired man with a scroll in the hand lets the scroll fall to the ground. Over him, within 2 cells of a holder with bit 0 of `+0x18c`, the pointer is a sack. The scroll stays in
the hand after a release over the statistics panel. — MENU-524 (High / Medium)

EN run: the mission tip is one box. An open one goes over from mission 10 to 20 with its last text; the next tip replaces the text; the town shows its own tip
instead. The mission's box is kept out of sight meanwhile: with no tip closed in the town it stands over mission 30 from the first picture. — MENU-525 (Medium)

First game: Close in a room of the town first deletes a mission tip still open out of sight; the room's own tip needs a second press. — MENU-770 (High / Medium)

EN run: the last page of New Game shows the figure of the chosen hero in a framed oval in the lower right, 466..640 by 238..480 of the 640 by 480 page. —
MENU-526 (Medium)

## Network character page, connection pages and chat line (first game)

Character page:

- Keys. Enter accepts, or stores the name when the name field is open. Up and Down step one row, stop at the ends and work under an open field. Escape only closes the field. Tab does
  nothing (Medium). — MENU-550
- Mouse. A press chooses the row. A double click is one more press. An arrow steps one row per press and does not repeat. 14 rows show (Medium). An open field blocks the list. An arrow
  picture shows only under the pointer and only while a row exists in that direction. — MENU-551
- Pointer moves. A row under the pointer gets the select pointer and the hover colour. With a name field open the list's row colour, pointer picture and arrow picture do not follow the pointer. An arrow entered with the button held shows its pressed picture and steps nothing. — MENU-589
- Rename. Only the button opens the field; it starts with the present name. Enter writes 32 bytes at 0x0c of the same `.chr` file. An empty name is accepted. The limit is the pixel width: 11 to
  49 characters (Medium). The file after a real rename was not seen. — MENU-552
- Buttons. Accept, Delete, Rename, Cancel; they act at the release over the pressed button and do nothing while the field is open. Delete removes the file without a question. On New Character
  Delete and Rename do nothing. — MENU-553
- Held button. A pressed button acts only on a release over it. Leaving the button area forgets the press. A release beside the button, inside the area, does not: the button looks pressed when next pointed at (Medium). The detailed
  page of hero creation does the same. — MENU-590
- Sounds. Accept, Delete and Cancel sound at the press, Rename at the release. Accept asks for its sound twice and gets it once. What is heard is Unknown. — MENU-554
- Rows and sheet. Files stand newest first by last write time, New Character last; row 0 is chosen at opening. A played character shows its figure, the unit card, gold, monsters killed, players killed and
  deaths; a new one the figure only; New Character no figure and an empty sheet. A shortened file is Unknown. — MENU-555


## Outcome pages and the words after a fall (first game)

- Loss page, box (76,156)-(564,324): title (116,188)-(308,212), Exit to Main Menu (137,228)-(503,252), Load Game (137,252)-(503,276). Win page, box
  (172,156)-(468,324): title (212,188)-(404,236), Victory (212,240)-(420,264), Continue (212,264)-(420,288). Places are for 640x480, after the snap. Esc sends Load
  or Continue, on the loss page even while Load Game is disabled. (MENU-565, High / Medium)
- On the loss page Down takes the focus from Exit to Main Menu and leaves no button with it until Tab or a pointer move over a button. No arrow key reaches Load Game. (MENU-588, High)
- On a network map no message names the fall of a player's hero (Medium). The server sends his character, and a joined client shows `main.txt` row 203,
  "Your character is saved", in grey for 30 seconds. (MENU-564)

Game list and connection pages:

- Rows of the game list hold the session name, in byte order. No server start read adds dashes to a name, so a game on the own computer has no place of its own (Medium). The second list holds the players of the chosen game. After a new
  search the same name stays chosen, else row 0. With nothing found the list is empty and Join is disabled. Of two games of one name the last
  row is chosen (SESSION-475). — MENU-556
- Escape stops a running search on the game list (Medium) and leaves the page open. On the serial, address and phone pages it returns to Select Connection; there and in the map dialog it is Cancel.
  — MENU-557
- Connection kind, address and serial settings are kept in memory at Ok, before the connection is tried. The registry write follows at exit or before a cutscene; whether it takes effect is
  Unknown. The kind is stored as a row number, and an address longer than 19 characters is not read back (Medium). — MENU-558
  On Windows of the NT line the connection settings do not outlive the program. (MENU-558)

Chat line:

- It opens empty; unsent text is lost. Up brings back the last message sent with all its rows. Enter on an empty line clears that memory. — MENU-559
- "Name: text" goes to one player. — SESS-349

## Selection frame, panels, book and lists under a held button (first game)

- With the left button held, each mouse move over the command panel is a press. Attack, Move, Defend, Cast, Swarm and Patrol arm once per entry. Guard, Stand Ground
  and Retreat order again at every move, since the order's answer clears the current cell. A right release cancels the armed mode, or the selection when none is armed. A
  right press does nothing (MENU-543, High / Medium).
  A repeated Guard, Stand Ground or Retreat clears the pending orders of its group; a record in every sub-tick keeps the units standing (Medium). Swarm only arms (MENU-731). Each Guard and Stand Ground takes the cells of now as home cells (AI-1838).
- With the left button held, each available cell of the spell book that the pointer crosses becomes the choice; with the right button held the choice is cleared. Only the
  moves go on to the map view, which pans on a held right button (the pan from a drag that begins on the book is Medium) (MENU-544, High / Medium).

## Main menu sound and the unused title (first game)

The main menu requests `Ok.wav` on a left press with no Shift, Ctrl or other button over any of the eight regions, disabled ones too. An accepted release closes the menu and stops the
sound. (MENU-532, High / Medium)

With Shift or Ctrl held the press gives no sound and no pressed picture, and the release posts the command of the button then under the pointer, even
after a press on another button. Alt changes nothing. (MENU-729, High)

The text "No Name" is copied once at start and no reader was found. No save gets it (Medium for a computed pointer). (SESS-331, High / Medium)

- First game: a drop list of the serial page opens by its arrow button or by Down with the focus. Up, Down, Page Up, Page Down or a press moves the row; only Enter or a mouse release on the list takes it. A press outside keeps the old value, and Escape leaves the page (MENU-580, High).
- First game: on the phone page Dial puts a new number first in the list before dialling, and a known one keeps its place. Delete drops the chosen row without a question, even with the focus on a button. A stored number over 63 characters would come back as the one before it (Medium) (MENU-581, High / Medium).
  On Windows of the NT line the phone list lasts only as long as the program (Medium: rule of the system). (MENU-581)
- First game: the Load and Save dialogs list the saves by the last write time of the file, newest first. Files of one time have no order of their own, and a file with another tag gets no row, but an empty file does (MENU-582, High, amended: MENU-677).
- First game: a press in a text line sets the caret and drops the selection, and a drag selects. A typed letter deletes the selection first, even if it then finds no room. A drag back over its start leaves letters selected (MENU-583, High). Shift with Left, Right, Home or End keeps the fixed end; Shift with a press, a double click and Ctrl with a letter mark nothing (MENU-730, High).
- First game: the music buffer holds 8 s, or 4 s with under 24,000,000 bytes of physical memory (times Medium), and the pointer poll refills it by halves. Concluded from this: a pause under about half of it is not heard, one of the whole buffer or more repeats old sound, and between the two it depends on the play position. Tracks join with no silence added (MENU-584, High / Medium).
- First game: the map search of the map dialog runs in a thread of its own while the list can be used. Ok, Cancel and the start by message 0x45e tell the thread to stop and wait for it without a limit; it asks once per file (MENU-585, High / Medium).
- First game: during the search for games the page answers, one waiting message per pass of about 10 ms. Cancel ends the search and leaves at once; Escape only ends it. A program close ends it too, but its quit message is lost (SESSION-381, High / Medium).

## Ten named questions about the first game

- First game, item held, one unit selected: a release after a press on the pack strip changes no selection. After a press on the map a click selects nobody; only a frame that covers more than half of an own unit does. The unit under the pointer is tested for the drop cell alone (MENU-592, High / Medium).
  The item goes to the cell of a unit under the pointer only if that unit has bit 0 of `+0x18c` and is within 2 cells of the primary, else to the primary's cell; the selection does not change. (MENU-592)
- First game, statistic panel: on the five rows of the right column (x 0x4a to 0x9e, y 0x7a to 0xab) the hover text is slot 176 + row from level 6 on, for every unit type; at level 7 the left column answers first for x below 0x50 (MENU-593, High, amending TEXT-209).
- First game: the documents panel asks for no sound: not on opening, on turning a page or a document, on OK or on closing (calls inside the system library: Medium) (MENU-594, High / Medium).
- First game: the end pieces and the knob of a scroll bar get their places from a message posted at the making. Before a value is set the knob stands at the start: the top of a vertical bar, the left of a horizontal one (MENU-606, High, amending MENU-078).
- First game: the main menu reads its 18 pictures and its sound from the archives each time it opens and frees them each time it closes. A missing picture ends the program, a missing sound is silent (Medium) (MENU-607, High / Medium).

- First game: message 0x427 opens the page of picture logos, and no found instruction sends it (Medium). It would show Buka, Nival, Allods and Intro, then the main menu; no route read shows `Web.bmp` or the four splash pictures. The hall of fame is another page: message 0x429, bit 0x1000 of the state word (MENU-624, High / Medium, amending SESS-337; MISSION-181 is partially retracted).
- First game: a window that is freed frees its inner windows first to last and does not tell its parent; the caller takes it out before. The 84 class tables found to reach the common teardown end there. No route to a freed window was seen (Medium) (MENU-625, High / Medium, amended: MENU-690).
- First game: in a mission a right press, release or double click on the pack strip does nothing and does not reach the map under it. The buttons and the roster of the Inn and the documents page have no hover text of their own (MENU-626, High).

## Unread routines of the client, third part (first game)

- First game detailed and network character pages are built once per run. Each opening loads pictures and sounds, reads hero or files anew and resets marks and row. Not reset: a button held while Enter closes the page (look: Medium) (MENU-599, High / Medium).
- First game detailed character page: Enter is Play, also with a tip open, and Escape does nothing (panels' own keys unread: Medium). Message 0x402 here, on the network page, credits and hall of fame is the draw step (MENU-600, High / Medium).
- First game message boxes and the objectives sheet: each button closes with its own code, which stays in the box for the caller (two callers read); Escape gives the code of Cancel, in a Yes/No box too. The sheet cannot open over itself or over another panel (MENU-601, High / Medium).
- First game Save and Load: the list answers Up and Down also at its ends, so no arrow leaves it; Tab does. In Save, Down on the last row writes its title over a typed one. The name field keeps editing keys; Up, Down, Tab and Enter pass on (MENU-602, High / Medium).
- First game map list of the host page: a map the search finds goes to the end; choice and view stay. With no choice the first row becomes chosen, without the message of a choice. Of the page's two lists only the chat list follows its last line (MENU-603, High / Medium).
- First game, Serial Settings: a drop field with the focus differs only in the colour of its text; its arrow has a second picture while pressed; the first row added is the value shown (MENU-644, High).

- First game, main menu: the picture and the lit button are painted only while the screen word is exactly 0x80. The press and release slots do not test the word (MENU-639, High).
- First game, documents page: made once per run. Each opening reads the picture or text of every document of the list again, closing frees them; a missing picture ends the program at the opening, whichever document is shown (MENU-640, High).
- First game: Alt+F4 in a mission closes without a question (Medium) and no save was found on that way (Medium); the mission is ended first. When the system ends its session, only the last step of the program runs: no end of the mission and no `famehall.dat` (Medium: what the system sends afterwards was not read) (SESSION-441, High / Medium).
- First game, Inn: its windows are made once per run; at each entry pictures, sounds and lists are made anew and the first cell is chosen. The last figure picture stays with its name (Medium) (TAVERN-197, High / Medium).

## Unread routines of the client, fourth part (first game)

- First game dialogs of the tables L25232 to L12929 are made anew at each opening and deleted at the closing, so an unconfirmed entry is lost. Two objects stay: the Drop Gold box and the server console. No third was found (Medium) (MENU-614, High / Medium).
- First game dialog controls each hand over 4 bytes: a number, a text address or a row list. A list's row test lets a number equal to or above the row count read one past the end; a damaged stored serial setting reaches it (effect: Unknown) (MENU-615, High / Medium / Unknown).
- First game credits and hall of fame read pictures and text anew at each opening and free them at the closing. A missing picture ends the program with a box; a missing Ok.wav is silent; a missing credits.txt raises a file error (its look: Medium) (MENU-616, High / Medium).
- First game Sound Options marks the first title at every opening, not the track that plays. Play then starts that title unless the player is on it. With an empty track list Play, Stop, Random Order and the music slider are off (MENU-617, High / Medium).
  After a change of Random Order, Play with the first title chosen starts that title from its beginning unless the new order holds it at the player's place; then nothing changes. (MENU-617)

## Unread routines of the client, sixth part (first game)

- First game Sound Options: after Esc the player goes on posting title and time; no arm that was read uses them, and the page's own is empty, so no time is shown. A seen effect of Esc against OK: none found (Medium) (MENU-634, High / Medium).
- First game: a held mouse button repeats in 7 of 96 window classes: characteristics panel, pack, two item strips of the shop, spell book, text box, scroll bar. The panel acts on the button now under the pointer (MENU-635, High / Medium).
- First game: without a capture a pointer event goes to the first child whose area holds the point and to no second one, even after 0. The owner's handler comes next, so the map should scroll under the pack while the right button is held (Medium) (MENU-636, High / Medium).
- First game: a press goes to the first inner window under the pointer and the walk ends there, so a change of the list by that press skips and repeats nothing. A key or notice walk reads length and address again at each step and can pass one window over after a removal (MENU-664, High / Medium).

- First game: the end of a dialog gives memory back; no message, setting or pointer call is in it. One end among 60 class tables, the school room's cell view, stops its sound; the end of the map dialog also closes the handle of its search thread (MENU-674, High / Medium).
- First game: the pages and panels under the root window are made in one routine at the start and deleted with the main window. Of 32 ends read eight stop sounds and none stores an entry (MENU-675, High / Medium).
- First game: neither the clean-up at a map end nor the reset of a LOAD disarms a pressed command. The armed command and the lit cell of the command panel stay until a click that selects or orders, the right button or a command without a target (in play: Medium) (MENU-676, High / Medium).
  After LOAD an armed attack still acts: the first ground click moves the units the file selects and then ends the mode. (MENU-676)
- First game, Load and Save: file name and title (256 bytes) are neither cut nor counted. An empty save shows the title of the file read before it; a file that cannot be opened faults (Medium) (MENU-677, High / Medium, amending MENU-582).
- First game, map page of the host: a map found just before Ok or Cancel still reaches the page (order of delivery: Medium), because the page waits for the search before it posts its closing message. All entries are freed with the page (MENU-678, High / Medium).

## Unread routines of the client, seventh part (first game)

- First game phone page: Dial is always on, even with an empty number. Answer is off if music.res was missing at start and the video archives were not. Without a modem neither is switched off (Medium) (MENU-654, High / Medium).
- First game Delete in Load and Save: afterwards the row that moved up is chosen, or the last one. A file that Windows does not delete gets no message: its row goes and is back at the next opening (MENU-655, High).
- First game host map search: an .alm whose first record claims a length past some 60 bytes and holds them ends the program, as does an empty one (Medium). A right head with no map record or under two records is passed over with no text (SESSION-456, High / Medium).
- First game outcome pages, EN letters: with no Alt, V (either case) presses Victory; only small e, l press Exit, Load Game; Continue has no working letter. At opening Enter presses Victory or Exit. RU letters: Medium (MENU-656, High / Medium).

## Readings of routines without a claim, part s (first game)

- First game: seven more routines of windows and text have no caller, and four that would write arrays to a file stand only in class tables (MENU-679, High; computed calls: Medium).
- First game: a pointer set again restarts at frame 0, unless the same picture is noticed before the call. The pointer of a held thing has one frame and does not animate (MENU-681, High).

On the Hall of Fame page the sound belongs to a separate holder at +0xc8. Destruction releases pictures before sound (MENU-616).

Three panel destructors go straight to child cleanup. The panel with table L01176 releases two held objects first (MENU-625).

Both sides of the cursor equality test use the dword at +4 (MENU-681).

The map browser initializes four numeric fields to zero before filling a file entry (SESS-100).

## Dialogs, pages and settings of the client, unread routines (first game)

- First game: a dialog closes once, at its first answer; a box or sheet would keep a later code. The main window never forgets the addresses of the loss page and of the film list, so a later window that gets such an address could act as they do (Medium) (MENU-689, High / Medium).
  The loss page and Game Options take equal places of 0x70 bytes in the program's own heap; the sizes allow an equal address, and whether it happens is Unknown. (MENU-689)
- First game: a parent window remembers one former holder of capture and one of focus. In the two routines read, of 35 that take a window out, no way was found for a freed window to come back as holder (Medium); after three windows one over the other the lowest has neither (MENU-690, High / Medium, amending MENU-625).
- First game, Sound Options during the two-second fade after Stop: a second Stop ends the music at once, Play ends the fade and sets the loudness of the slider, and a moved slider is stored but not heard until Play (MENU-691, High).
- First game, map page of the host: each opening reads the folder anew and chooses the first map found, not the map of the former game. A map whose file goes after that stays in the list and can be chosen; the start then fails (Medium) (MENU-692, High / Medium).
- First game: options are read from the registry at the start and not tested. A number outside its button group marks no row, and Ok stores it again. Play takes a wrong retreat value as 0, a wrong formation as 1, an autohealing value of 3 to 100 as that per cent of mana, and keeps the old value for any other (MENU-693, High / Medium, amending MENU-484).
- First game: Load opens the chosen save by name only after the mission in play is torn down. A file gone, or without the save mark or with an old version, loads nothing and the mission is lost (what is seen: Medium). Save keeps the free number found at its opening and empties a file that has got this number since (SAV-2113, High / Medium).

## Page messages and storage

One dispatch test requires the entire state at +0x3dc to equal one. Another tests bit 3 alone (MENU-322). The character list consumes message 0x402 after drawing. Credits forward it (MENU-600) and release their pictures before the embedded table on teardown (MENU-616). Page deletion tests the low flag bit after cleanup (MENU-700).

The chat painter adds the underscore to a temporary copy when the caret flag is set (MENU-559). The control size slots report four bytes (MENU-615). The file list copies 320 bytes per find record (MENU-677) and zeroes newly added storage on growth (MENU-582).

The phone book writer submits a count and then numbered strings including their terminators (MENU-581). Serial settings take 20 bytes and the protocol takes four. Registry acceptance remains unknown (MENU-558).

## ROM1 program paths

An item held on the pointer stays in hand when it is released over the Esc menu (Medium). The menu
holds the pointer messages, so the pack gets no release, and opening the menu does not touch the
hand. In a network game a server message can clear the hand while the menu is open (Medium).
(MENU-460)

A host who plays gets the same grey line "Your character is saved" as his guests when his hero
falls, and nothing that names the death (Medium). He takes the join path too: admission sets
Player+0x3e at L27914, only the making of a Player and the end of his line clear it, and the
export tests it before sending 0xbe. (MENU-564)

## Additional branch conditions

ROM1 keeps equal write times in Windows enumeration order. At L28082 CompareFileTime(new, kept) must return at least 1 to stop the scan. Both name arrays use the resulting index. (MENU-555)

## Items used in the town (first game)

- First game: a mouse release while the town or one of its rooms is up gives no order on the mission map. The page takes the pointer, and the map handler works only when the page word is 1. (MENU-774, High)
