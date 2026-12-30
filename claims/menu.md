# Claim registry — MENU (menu surfaces: the main menu, the documents panel, the in-play Esc menus)

Level 2 ledger. Index: [registry.md](registry.md) · spec: [`formats/menu/format.md`](../formats/menu/format.md). Legend: `✔ promoted` (also in the spec) · `● active` · `✖ retracted`. IDs are permanent.

This ledger covers the **composition contract** of a menu surface — which archive nodes form it,
what its hit regions mean, and where the engine places each element. It began with the main menu
(`MENU-ASSET-001`…`MENU-STATE-007`) and was extended on 2026-08-13 to a second full-screen bitmap
surface, the campaign documents panel (`MENU-DOC-009`), which is built the same way out of
`graphics.res` rather than `main.res`. On 2026-08-14 it was extended again, to the two in-play
menus Esc raises (`MENU-ESC-010`…`MENU-INPUT-016`). Those two are not bitmap surfaces: they carry
no art of their own and are drawn as a sprite nine-patch over a darkened frame, so the ledger's
subject is now the menu surface rather than the full-screen bitmap. The BMP *encoding* itself is
standard Windows BMP (out of scope to re-derive).

| ID | Claim | Confidence | Status | Evidence |
|----|-------|-----------|--------|----------|
| MENU-COMBAT-017 | The mission right column is one fixed 160-pixel container with four ordered children; the command panel is the second child and not the minimap or character panel. | High | ● active (partially retracted) | [EXP-0190](../experiments/EXP-0190-combat-controls/), [EXP-0476](../experiments/EXP-0476-backspace-descendants/) |
| MENU-COMBAT-018 | The eight command cells are 34x34 at panel-local `(8+34c,7+34r)`, row-major, and all visible states come from four full-panel BMPs. | High | ● active | [EXP-0190](../experiments/EXP-0190-combat-controls/) |
| MENU-COMBAT-019 | The eight cells and tooltip indices are one exact table: | High | ● active | [EXP-0190](../experiments/EXP-0190-combat-controls/) |
| MENU-ASSET-001 | The main menu is the 18-file `graphics/mainmenu/` subtree of `main.res`: a 640x480 24bpp base, a 640x480 8bpp hit mask, and two 24bpp overlay sets for buttons 1..8. | High | ✔ promoted | [EXP-0026](../experiments/EXP-0026-mainmenu-assets/) |
| MENU-ASSET-002 | There are **exactly 8 buttons**. | High | ✔ promoted | [EXP-0026](../experiments/EXP-0026-mainmenu-assets/) |
| MENU-MASK-003 | `menumask.bmp`'s 256-entry palette is the **identity grayscale ramp** `palette[i]=(i,i,i)` (all 256 entries) — it carries no colour meaning; the raw **8-bit index** is the semantic marker. | High | ✔ promoted | [EXP-0027](../experiments/EXP-0027-menu-hitmask/) |
| MENU-MASK-004 | The hit-test `R1148` reads the mask byte under the cursor and maps eight index values, 0x80 to 0xf0 in steps of 0x10, to buttons 1..8; every other index is no button. | High | ✔ promoted | [EXP-0027](../experiments/EXP-0027-menu-hitmask/) |
| MENU-GEOM-005 | Overlay placement is **two static `rom.exe` tables**: normal/hover at the global `L06179` (VA; file `0x198ed8`) and pressed at the global `L06180`, contiguous, 8 entries × 16 B = `{x,y,w,h}` int32 LE. | High / Medium | ✔ promoted | [EXP-0028](../experiments/EXP-0028-menu-overlay-geometry/) |
| MENU-GEOM-006 | Overlays draw **1:1** (no scale): each table entry's `(w,h)` equals the corresponding BMP's pixel dimensions — **16/16** exact (normal + pressed). | High | ✔ promoted | [EXP-0028](../experiments/EXP-0028-menu-overlay-geometry/) |
| MENU-STATE-007 | `button%d.bmp` is the **hover/highlight** overlay, `button%dp.bmp` the **pressed** overlay. | Medium | ● active | [EXP-0027](../experiments/EXP-0027-menu-hitmask/) |
| MENU-STRTAB-008 | Which surfaces the one global string index space names, from the sites read this round — the map a consumer needs before it can renumber anything. | Medium | ● active | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| MENU-DOC-009 | The documents panel, whole: eleven bitmaps, three hit rectangles that equal their bitmaps, 21-line pages, and one entry point. | High / Medium | ● active (amended) | [EXP-0151](../experiments/EXP-0151-mission-documents/) |
| MENU-ESC-010 | Esc during play raises two different surfaces, one per UI state, and both are panels of one family rather than the main menu. | High | ✔ promoted (partially retracted, amended) | [EXP-0162](../experiments/EXP-0162-ingame-menu/) |
| MENU-ITEM-011 | The mission menu constructs eight entries and shows seven; two of them are exclusive. | High / Medium | ✔ promoted | [EXP-0162](../experiments/EXP-0162-ingame-menu/) |
| MENU-ITEM-012 | The town menu is a different class with five entries, and one of them is a different action with a different word. | High / Unknown | ✔ promoted (amended, partially retracted) | [EXP-0162](../experiments/EXP-0162-ingame-menu/) |
| MENU-KEY-013 | The effective accelerator is the letter after `~` in the label, not the constructor's immediate, and the difference is visible in the shipped English text. | High | ✔ promoted | [EXP-0162](../experiments/EXP-0162-ingame-menu/) |
| MENU-ART-014 | Both Esc menus load no art of their own; the frame is a nine-patch out of one sprite bank, `graphics\interface\lm.256`, plus an 8-px drop shadow. | High / Unknown | ✔ promoted (amended) | [EXP-0162](../experiments/EXP-0162-ingame-menu/) |
| MENU-STOP-015 | Both Esc menus stop the world, and the mechanism is the idle-handler gate, not `MISSION-STOP-016`'s `server+0x2c`. | High | ● active (amended) | [EXP-0162](../experiments/EXP-0162-ingame-menu/) |
| MENU-INPUT-016 | Esc opens and Esc closes; the panel takes keyboard focus among its own rows and, as the root's capture object, receives every mouse message while it is up. | High / Unknown | ● active (partially retracted) | [EXP-0162](../experiments/EXP-0162-ingame-menu/) |
| MENU-CURSOR-046 | The main-menu transition is the one surface transition that ends on `select` rather than `default`. | High / Medium | ● active | [EXP-0214](../experiments/EXP-0214-cursor-surfaces/) |

### MENU-COMBAT-017

**The mission right column is one fixed 160-pixel container with four ordered children; the command panel is the second child and not the minimap or character panel.** `R0315` constructs root `campaign+0xcc`, map `+d0`, right column `+d4`, minimap `+d8`, command panel `+dc`, character panel `+e0` and filler `+e4`; `R1149` appends `d8,dc,e0,e4` under `d4`, then `d0,d4` under the root. Command-panel screen rectangles are `(480,158)-(640,238)`, `(640,158)-(800,238)` and `(864,158)-(1024,238)` at the three shipped resolutions. The command-panel class is `R1150`, vtable `L01177`, id 6, 160x80, with no children. Inventory, spellbook and Esc hit regions belong to the separate character-panel sibling. The inventory-grid double-click can enter the same item Cast/transfer vmethod as character-panel left-up. The measured inventory-open route appends that grid to the map view, not the character panel (MENU-088). Its physical left-up separately transfers the selected item through grid vslot `+0xa4` to destination code 2 and emits `0x22/0x32`, including when the hit-test returns `-1`. A gold-sentinel cell with a positive purse instead attaches the always-created Drop Gold modal at `campaign+0x10c`, rect `(100,H-200)-(396,H-32)`: edit id `0x989685`, action `0x989681`/`0x445`, cancel `0x989682`/`0x446`; Enter/Esc alias those buttons

**Confidence.** High (construction arguments, append order, inventory/dialog/button vtables, physical handlers and all child constructors are read end to end; the rectangles are exact evaluation of hard-coded arguments)

**Amended.** The former nested-owner clause is partially retracted. MENU-088 establishes the map-view parent on the measured opening route; geometry, item/money handlers and command-panel ownership stand.

### MENU-COMBAT-018

**The eight command cells are 34x34 at panel-local `(8+34c,7+34r)`, row-major, and all visible states come from four full-panel BMPs.** Inactive draws `HeadsR.bmp`; active draws `CommandBarR.bmp`, then each disabled cell's same source rectangle from `CommandEmpR.bmp`, then the selected cell from `CommandDnR.bmp`. There is no hover bitmap, separate border or separate icon, and no child button object. All four assets are 160x80x24 uncompressed BMPs, byte-identical across EN/RU. Active, enable-mask, selected-index and dirty state are panel fields `+0x68,+0x64,+0x60,+0x6c`. A margin or disabled left-down clears only the selected overlay and sends index -1, leaving a previously armed map mode intact

**Confidence.** High (one draw routine and one left-down handler read whole, plus BMP-header and hash measurements on both roots)

### MENU-COMBAT-019

**The eight cells and tooltip indices are one exact table:** Attack/A, Move/M, Guard/G, Defend/D, Cast/C, Swarm/S, Stand Ground/T, Retreat/R. Cell 0..7 returns `main.txt[0..7]` only when active, enabled, no modal/special cursor is present and frame-state bits `0x0a` are clear. The RU file carries the corresponding CP866 strings `Атаковать`, `Идти`, `Охранять`, `Защищать`, `Колдовать`, `Идти в боевой готовности`, `Держать позицию`, `Отступить`, with the same Latin accelerators. Left down acts; double-click aliases it; left-drag re-enters it on every delivered move; right up cancels through map message `0x405`; the other right edges are no-ops. **G2:** cell geometry and index order are `.text`; changing them requires executable edits. Text and the four full-panel images are data, so changing a label or any embedded icon changes only its shipped resource bytes

**Confidence.** High for the event routes, predicates, indices and EN/RU bytes (handlers read whole and both resource roots measured)

### MENU-ASSET-001

The main menu is the **18-file** `graphics/mainmenu/` subtree of `main.res`: `menu_.bmp` (640×480, 24bpp base brooch background), `menumask.bmp` (640×480, **8bpp** hit mask), `button1..8.bmp` (24bpp hover overlays) and `button1..8p.bmp` (24bpp pressed overlays). All 18 sha256 distinct; overlay dims per `inventory.csv`. `rom.exe` requests them as `main\graphics\MainMenu\{menu_.bmp, MenuMask.bmp, button%d.bmp, button%dp.bmp}` (referenced only by the loader `R1151`)

**Confidence.** High (the asset set is not inferred from the directory listing but from the **only** referrer of those path strings; "18 files" is then a listing)

### MENU-ASSET-002

There are **exactly 8 buttons**. The loader `R1151` `sprintf`s `button%d.bmp`/`button%dp.bmp` in a loop `n = 1..8` (`do{…}while(n<8)`, start 1), storing hover overlays into the array at `this+0x6c` and pressed overlays at `this+0x80`, mask at `this+0xbc`, background at `this+0xb8`

**Confidence.** High (the count is the loop bound itself — `do{…}while(n<8)` from 1 — not a count of files that happen to exist)

### MENU-MASK-003

`menumask.bmp`'s 256-entry palette is the **identity grayscale ramp** `palette[i]=(i,i,i)` (all 256 entries) — it carries no colour meaning; the raw **8-bit index** is the semantic marker. The mask is loaded by `R1152` as raw indices (buffer at maskObj+0x10, `w·h` bytes, never rendered to colour)

**Confidence.** High (the identity ramp is a measurement over all 256 entries; "the index is the semantic marker" is carried by the loader, which keeps the buffer as raw indices — an absence of any colour conversion on that path)

### MENU-MASK-004

The hit-test `R1148` reads `idx = maskBuf[(y−top)·640 + (x−left)]` (640 = mask width) and maps eight index values to buttons: **0x80→button1, 0x90→button2, 0xa0→button3, 0xb0→button4, 0xc0→button5, 0xd0→button6, 0xe0→button7, 0xf0→button8** (asset number = idx/16 − 7). Index 0 (background) and every other value (incl. the edge ramp 0x10..0x1e = hot>>3 and stray AA pixels) fall to the switch default = **no button**. Verified: only these 8 of the 43 present indices are "hot", and each region is bracketed by its button's placement rect 8/8

**Confidence.** High (the eight mappings are `switch` cases read off the hit-test, and the *default* — every other index, including the edge ramp — is read too, which is what makes "no button" a fact rather than an assumption)

### MENU-GEOM-005

Overlay placement is **two static `rom.exe` tables**: normal/hover at the global `L06179` (VA; file `0x198ed8`) and pressed at the global `L06180`, contiguous, 8 entries × 16 B = `{x,y,w,h}` int32 LE. `R1153` `SetRect`s each button at `(x,y)`→`(x+w,y+h)` offset by the menu origin. Origin = (0,0) (full-screen 640×480 mask; hit-test indexes it from (0,0)). Values listed in `placement-tables.csv` / `rom-layout-excerpt.md`

**Confidence.** High (static tables read at named addresses and the `SetRect` that consumes them) / Medium (the origin `(0,0)` — deduced from the mask being full-screen and indexed from `(0,0)`, not from an instruction that sets it)

### MENU-GEOM-006

Overlays draw **1:1** (no scale): each table entry's `(w,h)` equals the corresponding BMP's pixel dimensions — **16/16** exact (normal + pressed). Each normal rect **brackets** its button's mask region — **8/8**. These two discriminating checks jointly bind BMP dims ↔ hit-test index ↔ placement table into one consistent geometry

**Confidence.** High (16/16 exact and 8/8 bracketing across three independently-derived sources — dims from the files, indices from the mask, rects from the binary; a wrong pairing anywhere breaks one of the two. This row is the shape the confidence scale asks for and states its own discriminator without prompting)

### MENU-STATE-007

`button%d.bmp` is the **hover/highlight** overlay, `button%dp.bmp` the **pressed** overlay. In `R1148`: not-pressed & hovering button i → draw `this+0x6c[i]` at normal rect `this+0x94[i]`; mouse-down while still hovering the latched button i → draw `this+0x80[i]` at pressed rect `this+0xa8[i]`. `this+0xe4` is a per-button **disable bitfield** — bit i set suppresses the overlay. The click dispatcher `R0820` posts a per-button command message (button 8 → WM_CLOSE 0x10); message-id meanings beyond WM_CLOSE are undecoded

**Confidence.** Medium

### MENU-STRTAB-008

**Which surfaces the one global string index space names, from the sites read this round — the map a consumer needs before it can renumber anything.** Every entry loads the string-table pointer at `L04369` and then subscripts it by `4 × index` (`TEXT-STRTAB-023`). Index **77** is the dialogue panel's button (`L06181`, `R0695`). Indices **140/141** are the mission-outcome panels (`L06182`, `L06183`). Indices **47..50** are the multi-selection panel, `R0389` reading `+0xbc/+0xc0/+0xc4/+0xc8` — a selected-unit **count**, not names — and the same routine reads `class+0xd8` (`InfoPicture`) off the `units.reg` class array. Index **256** is the text-entry field's tooltip, returned by `R1154` when its owner's `+0x1e0` is non-zero, and that class is `TEXT-NAMEIN-024`'s ten-character name field. The in-mission message layer `R0509` resolves **26** distinct indices — 85..89, 129, 142..149, 204..209, 221..226 — a contiguous-block pattern that matches item-pickup, alliance, join/rejoin and cheat messages, all of which concatenate a **player** name. `EnumRefs refto:L04369` returns 230 hits over **47** owners, so this map covers a minority of the consumers: the remaining sites fold the index into a memory displacement and were not resolved to an index this round. The *other* fifteen tables are not reached this way at all — they are read through `R0668(table, i)` with a table-local index, 302 hits over 57 owners — and the two surfaces this round followed there are the unit information panel reading `unitname.txt` (`UNIT-NAME-039`) and the character screen reading `npcnames.txt` at `R1155` `L06184`/`L06185` under an index built from the mage bit `+0x18c & 4`

**Confidence.** **Medium.** Each named index is a cited instruction and each agrees with the EN text at that line of `text/main.txt`, which is corroboration across two artefacts rather than a read of the drawing call; and the coverage is explicitly partial — 5 of 47 owners mapped. The three name-validation messages at 193/194/195 have **no** located consumer

### MENU-DOC-009

**The documents panel, whole: eleven bitmaps, three hit rectangles that equal their bitmaps, 21-line pages, and one entry point.** `R1156` is the only referrer of any of the six document art path literals and loads them all: `+0x6c` = `graphics\interface\Docs\sheet.bmp`, a 3-element array at `+0x74` = `Arrows\{00_l,01_l,11_l}`, a 3-element array at `+0x88` = `Arrows\{00_r,01_r,11_r}`, a 4-element array at `+0x9c` = `OK\{Ok_off,Ok_on,Ok_l_off,Ok_l_on}`. Geometry is `R1157`, in screen pixels: left arrow `(0,200,56,240)`, right arrow `(576,200,636,240)`, OK `(560,416,604,448)` — each **equal to its bitmap's pixel size**, 56×40 / 60×40 / 44×32, measured from the BMP headers on both roots, which checks the two readings against each other. `sheet.bmp` is 640×480×24 and `1.bmp` 464×344×24. `R1158` draws sheet, left arrow, right arrow, OK, then the current document at the panel origin. A picture is blitted at the document RECT's top-left `(92,72)` at natural size, **8 px wider than the 456-px RECT**; text is drawn by `R1159` with `ECX = [L06186]`, `TEXT-API-007`'s font4, from line `+0x38` to `+0x38+0x15` with the pitch taken from the glyph sprite because the caller passes 0. `R1160` selects array element 1 on hover and 2 on press (3 for OK) and 0 on leave, so the arrow file names read as `00` idle / `01` hover / `11` pressed; `Ok_on` is selected by no arm read here. Paging is `R1161`/`R1162`, a step of **`0x15` = 21 lines** on `+0x38` bounded by the line count at `+0x18`, and `R1163`/`R1164` change **document** only when the page step returns 0, so one arrow pair walks pages first and documents second. OK posts `0x445`. The panel is 248 bytes, window id `0x4ba`, constructed at `L06187` into `app+0x3a4`; `R1165` is its only shower, called once, from the campaign state machine `R0701` at `L06188` under `campaign+0x3dc == 1`, on the arm of **message `0x463`** — one of 112, read out of the PE's own index and jump tables on both roots

**Confidence.** High for the asset set (the only referrer of the literals), the geometry (immediates, cross-checked against BMP headers on both roots) and the page step / High for "one message raises it": the switch is read from the image's own tables rather than a listing / **Medium** for "one entry point in the image": a control with the numerically equal id `0x463` exists in `R1166`'s own id space and whether its notification can reach this handler was not ruled out

**Amended.** The element indices stored by `R1160` for the OK rectangle only: hover stores element 2 and press element 3, and element 1 (`Ok_on`) is stored by no arm (`MENU-178`).

**Amended.** By `MENU-346`: the backward step subtracts 21 and stores 0 for a negative result; at 0 it goes to the previous document. The panel takes every key and does nothing; a hidden child button closes on Enter.

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the switch tables of the image, the literals' referrers and the BMP headers of the archives.

### MENU-ESC-010

**Esc during play raises two different surfaces, one per UI state, and both are panels of one family rather than the main menu.** `R0231` is the frame window's `WM_KEYDOWN` handler — read off the MFC message map at `L06189`, whose six dwords are `{0x100, 0, 0, 0, 0x10, R0231}` and which reproduces on both roots. Its `VK_ESCAPE` arm loads the UI state word (`L03621`) and branches: `== 1` posts **`0x416`** (compare at `L06190`, message constant pushed at `L06191`), `== 0` **and** the `campaign+0x3b4` CString empty posts **`0x41f`** (state compared with zero at `L06192`, the CString length field at offset -8 compared with zero at `L06193`, message constant pushed at `L06194`), anything else falls to `L03620`, which forwards `WM_KEYDOWN` to the root container `campaign+0xcc`. `SESS-SCREEN-003` fixes `campaign+0x3dc == 1` as a map session on screen and `SHOP-TOWN-023` fixes `== 0` as the town. `R0701` case `0x416` re-checks `== 1` and builds `R0362` at `(100,60)-(440,400)` = **340×340** (the four rectangle arguments 0x190, 0x1b8, 0x3c and 0x64 are pushed at `L01477`); case `0x41f` is ungated and builds `R0363` at `(100,100)-(440,340)` = **340×240** (the four rectangle arguments 0x154, 0x1b8, 0x64 and 0x64 are pushed at `L01479`). Both then take the shared tail at `L01471` that calls `R0361`. The same `0x416` is posted by the ~~command panel's own~~ *character-panel sibling's* 32×32 button at panel-local `(0x7e,0xce)-(0x9e,0xee)` (`L06195`, in `R0332`, gated `campaign+0x3dc & 1`), whose tooltip `R0734` resolves to global string index 14 — `text/main.txt` line 15, `Main Menu <ESC>` on the EN root and the same line in Russian on the RU root. Neither path reaches the main-menu window: `callto:L03833` is **1 hit / 1 owner / 0 orphan** (`L06196`), and the routine that shows that window, `R0816`, first frees the session's object lists and plays `music\menu.wav` — it is the exit path, not a pause

**Confidence.** High for the handler identity (the message map is data, not a decompiler rendering), the two branch conditions, both rects (immediates verified through the PE section table, `evidence/anchors.txt`) and the single main-menu construction (enumeration instrument named, 0 orphan) / the *meaning* of `campaign+0x3dc == 1` and `== 0` is taken from `SESS-SCREEN-003` and `SHOP-TOWN-023`, not re-derived here

**Amended.** The owning-panel noun is partially retracted; the button rectangle, tooltip and posted message stand. The correction is in `retracted.md` and `MENU-COMBAT-017`.

**Amended.** By `MENU-516`: (100,60)-(440,400) and (100,100)-(440,340) are the requested rectangles. The base dialog snaps them: at 640x480 the panels are 296x296 at (172,92) and 296x232 at (172,124).

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the message map as data, the cited immediates and the enumeration of the constructor.

### MENU-ITEM-011

**The mission menu constructs eight entries and shows seven; two of them are exclusive.** `R0362` builds each row as `R1167(id, R0668(index), font [L03615], 0, message, accelerator, colourPtr)` and stacks it with `R1168(button, 0x1e)`. In screen order, with `text/dialogs.txt` line and posted message: `~Save Game` `0x41a`; then either `~Load Game` `0x418` when `campaign+0x6bc == 2` **or** `Diplomacy` `0x43c` otherwise — the two write the same local and only one `R1168` follows; then `Game ~Options` `0x41b`, `Sou~nd Options` `0x422`, `~Quest Objectives` `0x420`, `~End Quest` `0x41c`, `~Return to Game` `0x446`. Label indices are `0x22 0x23 0x4c 0x24 0x25 0x26 0x27 0x28` on the descriptor `L06197`, which the loader at `L06198`/`L06199` fills from `main\text\dialogs.txt` (path string `L06200`, descriptor object `L06197`), and `R0668(table,i)` resolves as `[L04369][table->+0xc + i]`. Four rows carry a disable: `~Save Game` when `campaign+0x6bc` is 0 or 1; `~Load Game` when `R1169()` is 0, and that routine is a `FindFirstFileA` on `<game dir>\game*.sav`; `Sou~nd Options` when `R1170()` returns 5, its `this+0x9c == 0` arm; `~Quest Objectives` when `campaign+0x6bc != 2`. The **first argument** to `R1167` is a control id, **not** the row: it runs 1,2,3,4,5,6,8 with 7 taken by `Diplomacy`, while the row order is the `R1168` call order above. `0x446` is the family-wide close, not a distinct action: `R0716` turns `0x445`/`0x446` into the standard `0x44c` teardown, and 39 owners in the image post it

**Confidence.** High for the entry list, its order, the messages, the label file binding and the exclusive pair (one routine read whole, the loader binding two adjacent instructions, and the labels re-read out of both roots' `main.res` where the RU strings are the same menu in different bytes) / **Medium** for the four disable rules: each is one cited call whose predicate was read, but whether any other site re-enables a row later was not swept

### MENU-ITEM-012

**The town menu is a different class with five entries, and one of them is a different action with a different word.** `R0363`, vtable `L06201` against the mission menu's `L06202`, same button and row helpers. In screen order: `~Save Game` `0x41a`, `~Load Game` `0x418`, `Sou~nd Options` `0x422`, **`Abort Game`** (label index `0x4d`) `0x41c`, `~Return to Game` `0x446`. No `Game Options`, no `Quest Objectives`, no `Diplomacy`, and Save precedes Load where the constructor's control ids are 2 and 1 — another instance of `MENU-ITEM-011`'s id-is-not-row point. A search of the constructor for the disable call `(*button)vt+0x1c(1,0)` returns **0**: every row is built enabled. `0x41c` is the same message the mission menu's `~End Quest` posts; `R0701`'s `0x41c` arm branches on `campaign+0x3dc`, and the two surfaces take **different** branches of it: `== 1` raises the five-row confirmation `R1171` (`Change Map` or `~Victory!` at `0x41d`, `~Exit to Main Menu` and `Exit to ~Windows` both at `0x41e`, `~Return to Game` at `0x446`), `== 0` raises the three-row `R1172` (the same two exit rows and `~Return to Game`), both at `(100,100)-(440,340)`. So one message, two panels, and the mission row's own word for it is `~End Quest` while the town's is `Abort Game`

**Confidence.** High for the entry list, its order, the messages, the absence of disables and the two confirmation panels' own rows (three routines read whole, labels re-read on both roots) / **Unknown** for what the two exit rows do: both post `0x41e` and differ only in control id, and how the exit target is distinguished was not established

**Amended.** By `MENU-318`: the clause that both exit rows post `0x41e` is REFUTED in retracted.md. `Exit to ~Windows` posts `0x10` in both confirmation panels, which also answers how the exit target is distinguished. The entry list, the panels and the other messages stand.

### MENU-KEY-013

**The effective accelerator is the letter after `~` in the label, not the constructor's immediate, and the difference is visible in the shipped English text.** `R0700` stores the passed accelerator, then walks the label from index 1: `~~` is an escape and skips two, otherwise the first character preceded by a single `~` replaces it via `R1173(ch) & 0xff`. `R1173` lowercases — `R1174` normally, and when `[L06203] == 1` it lowercases CP866 Cyrillic instead (`+0x20` over `0x80..0x8f`, `+0x50` over `0x90..0x9f`). Consequences measured on both roots (`evidence/labels.txt`): on the EN root eleven of thirteen labels carry a `~` and take it, and the two that do not — `Diplomacy` and `Abort Game` — keep the constructor's `D` and `E`; on the RU root **all thirteen** carry a `~`, including the rows those two correspond to, so those two entries have a language-dependent accelerator while the code has not changed. The RU labels also place the `~` away from the first letter where the first letters would collide — mission rows 5, 6 and 7 mark bytes `0xa0`, `0xaa` and `0xad` at label offsets 1, 2 and 3 — which the immediate model cannot produce at all. One residue: mission row 5 passes `0x4d` = `M` and its EN label is `~Quest Objectives`, so the shipped accelerator is `Q` and the immediate is inert. A reimplementation that hard-codes the accelerators reproduces the English release and diverges on the Russian one

**Confidence.** High. The scan is one routine read whole, and the discriminator is not corpus agreement: the two roots carry disjoint label bytes and disagree about which entries carry a `~` at all, which no single-root reading could have separated from *the immediate is the accelerator*

### MENU-ART-014

**Both Esc menus load no art of their own; the frame is a nine-patch out of one sprite bank, `graphics\interface\lm.256`, plus an 8-px drop shadow.** The family's art-load slot `vt+0x78` is `R1175`, whose whole body is `RET`. Painting is `R0760` through the global `[L03604]`, which has exactly **one writer and one reader**: `refto:L03604` = 29 hits / 2 owners / 0 orphan, the write at `L06204` (the constructed object stored into `L03604`) in the interface loader `R1057` and 28 reads all inside `R0760`. The store pairs with the construct that precedes it, the path string `L06205` (`graphics\interface\lm.256`) pushed at `L06206` into the `.256` constructor `R0753` (its two neighbours use the `.bmp` constructor `R1176`). Frames 0..8 are the nine-patch and their measured sizes match the placement arithmetic exactly: centre `96×64`, corners `48×48`, top and bottom edges `96×48`, left and right edges `48×64`, against an inset of `0x30` = 48, a horizontal step of `0x60` = 96 and a vertical step of `0x40` = 64. Frames 9..17 are a second nine-patch of the same shape at 32/48 px and are not referenced by `R0760`. The file is 39 943 bytes with the same sha256 on both roots. Two passes: `vt+0x1c` draws frames 3,6,8,7,5 — the right column and bottom row only — over a rect offset `+8,+8`, then `vt+0x18` draws all nine at the panel rect shrunk by 8 on right and bottom. Rows are laid out by `R1168`: `panel+0x70 = panel+0x78`, `panel+0x78 = top + 0x1e`, then `button->SetRect(&panel+0x6c)` and `panel->AddChild(button)`, with `R1177` forcing `panel+0x6c = 0x28` and `panel+0x74 = width − 0x30` and seeding top/bottom from `(0,0,0xf0,0x28)` — so each row is panel-local `(40, 40+30(n−1), width−48, 40+30n)`

**Confidence.** High for the bank's identity, its exclusivity, the frame sizes and the row layout (the enumeration names its instrument and returns one writer with 0 orphan; the frame sizes are read from the `.256` structure on both roots and agree independently with the code's immediates; the row helper is nine instructions read raw) / **Unknown** for how the tiling covers a frame width that is not `96 + 96k`: the counts are `(w−96)/96` and `(h−96)/64` with truncating division (`L06207`: signed division of the extent minus 0x60 by the tile size 0x60), which for this panel's 332×332 frame leaves a 44-px band inside the right edge and one inside the bottom edge that no placed tile accounts for. EXP-0162 states this as a prediction with its refutation rather than as a claim

**Amended.** By `MENU-516`: the 332x332 frame with a 44-pixel band does not occur. The base dialog snaps the panel to 296x296 first, so its frame is 288x288 = 96+2*96 by 96+3*64 and the tiles cover it.

### MENU-STOP-015

**Both Esc menus stop the world, and the mechanism is the idle-handler gate, not `MISSION-STOP-016`'s `server+0x2c`.** Both `R0701` arms end at `R0361`, which sets bit 3 of `campaign+0x3dc` (the OR with 0x8 at `L03329`) — or bit 15 for the one panel stored at `campaign+0x3a8`, which is not either of these — and the MFC idle handler tests it once in the whole image: `L03333` (a test of the word against the mask 0x4008), `EnumRefs imm:4008` = **1 hit / 1 owner / 0 orphan**, verified byte-for-byte on both roots. `DLG-STOP-012` measured that branch: it runs no pacer arm at all, which is stricter than the pause, and the timer rival is closed by an import-table absence (`SESS-TIMER-022`). Neither Esc path writes, reads or reaches `server+0x2c`; `MISSION-STOP-016`'s two writers are `L06208` and `L06209`, in the session-start and mission-teardown routines, and neither is on this path. Neither panel is stored in a `campaign+…` slot, so its close takes `R0709`'s default arm, and `DLG-CLOCK-014` fixes what that does: clear bit 3, and if the word is then exactly 1 and the pacer phase is 2, zero the phase so the stopped time is **discarded** rather than caught up. In the town the word returns to 0 and the restart correctly does nothing. Compositing is `DLG-DIM-013` unchanged: between a DirectDraw Lock and Unlock, the level argument 3 pushed at `L03337` and the call to `R0732` at `L03338` remap **the whole screen** in place through the shroud table `[L03341]` at level 3, a per-channel gain of 13/16 by `TERR-FOG-084`'s law — one destructive pass, not a per-frame blend and not a translucent draw, and it survives only because this gate stops everything that would repaint

**Confidence.** High for the gate, its single-hit enumeration, the shade level and the absence of `server+0x2c` from this path (each a named instruction, the immediates re-read through the PE section table) / the *consequences* of the gate and of the close arm are `DLG-STOP-012` and `DLG-CLOCK-014`, both High, applied here rather than re-derived; this row establishes that the Esc menus take that path, not that the path behaves as those rows say

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the named instructions and the single-hit enumeration.

### MENU-INPUT-016

**Esc opens and Esc closes; the panel takes keyboard focus among its own rows and, as the root's capture object, receives every mouse message while it is up.** With the panel up `campaign+0x3dc` is 9, so neither arm of `R0231`'s `VK_ESCAPE` case matches and the key is forwarded to the root container, reaching the panel's key slot `R1178` — `0x26`/`0x28` move the focused row, everything else falls to `R0818`, which on `0x1b` posts `0x446`, the same message `~Return to Game` posts. The same word being 9 also makes the character panel's Main Menu button inert while the panel is up, because `R0701`'s `0x416` arm requires exactly 1. `R0361` adds the panel as the **last child of `campaign+0xcc`** (`L06210` loads that parent from offset 0xcc), the same parent the map view and the side panels have, and `R0385` only appends and sets the parent pointer. `R0390`, the base dispatcher, sends a mouse message to the capture object at `this+0x34` when one is set and otherwise walks the children, delivering to the first whose rect contains the point and stopping there; ~~`R0775`, the panel's show, sets `this+0x5c = 1` and calls `R0787(1,0)`, which moves focus among the panel's **own** children and sets no capture. A click outside the panel is therefore delivered to the window under the cursor~~ *`R0775`, the panel's show, sets `this+0x5c = 1`, calls `vt+0x24(1)` (`L06211`), which is `R0776` in both class tables and stores the panel in `root+0x34`, then `vt+0x28(1)` and `R0787(1,0)`. `R0390` gives a mouse message to `root+0x34` before any child, the root's own mouse slots are stubs, and the panel's children do not contain a point outside it, so a click outside the panel reaches no other child of the root.*

**Confidence.** High for the open/close path and for the routing rule (three routines read whole, and the forwarding target `L03620` is fixed by the `JNZ rel32` in the same listing) / **Unknown** for ~~what a click outside then *does*: the map view's and side panels' own handlers were not read this round, so this row claims delivery and not effect. EXP-0162 carries that as an open question~~ *what the panel's own handlers do beyond the slots read*

**Amended.** The mouse-capture clause of the headline and the last two body sentences are partially retracted; the open and close path, key forwarding, the `campaign+0x3dc` value 9, the append as last child of `campaign+0xcc` and the dispatcher rule stand. The correction is in `retracted.md`.

### MENU-CURSOR-046

**The main-menu transition is the one surface transition that ends on `select` rather than `default`.** `R0816` is identified as the main-menu routine by its own push of the string `L06212` at `L06213`, which is `music\menu.wav`; the push site was found by a whole-image dword scan of the string block rather than by a literal heuristic. It sets `campaign+0x3dc` bit 7 (an OR with 0x80 at `L06214`, `TOWN-373`), loads `wait` (slot 26) at `L06215` and calls the set-cursor adapter at `L06216`, and at its tail loads **`select`** (slot 5, `L06217`) at `L06218` and calls the adapter at `L06219`. The other eleven routines of the same family end on `default` (slot 0) instead (`TOWN-372`). The same routine also pushes `World\Data\` at `L06220`, `-serverid` at `L06221`, `.srv` at `L06222` and `default.srv` at `L06223`, so its range extends to at least `L06223`

**Confidence.** High for the two cursor sets and the bit, all named instructions in the complete 69-caller population (`AI-CURSOR-175`), and for the slot identities, which come from `SPR16A-CURSOR-067`. **Medium** for the surface identification: it rests on the routine pushing the menu music path, and the alternative that `music\menu.wav` is loaded by some other screen is not excluded by the literal alone


`EXP-0214` was allocated `MENU-CURSOR-046`..`MENU-CURSOR-050` (5 ids) and spent
`MENU-CURSOR-046`, 1 id. **`MENU-CURSOR-047`..`MENU-CURSOR-050` (4 ids) are returned
unused**, none ever reissued. The next free `menu.md` id is therefore `MENU-CURSOR-051`.


## Help panel and Cast key

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-051 | The campaign frame's key handler posts help message `0x434` on F1 in any state; the frame builds the help panel only when `campaign+0x3dc` equals exactly 1, so F1 is ignored in the town and over any panel that sets an overlay bit. | High | ● active (amended) | [EXP-0437](../experiments/EXP-0437-f1-help/) |
| MENU-052 | Help is the Pause panel's class and constructor call with the help text in place of the pause line: id 1, rectangle 576x384 snapped to 488x360 and centred, one OK button, no title, scrolling body in font 1. | High / Medium | ● active (amended) | [EXP-0437](../experiments/EXP-0437-f1-help/) |
| MENU-053 | Help stops the world through the Esc menus' idle gate and closes on the OK button or Esc; F1 over help is ignored; the scroll keys act while the text control holds focus (`MENU-078`). | High / Medium | ● active (amended) | [EXP-0437](../experiments/EXP-0437-f1-help/) |
| MENU-054 | The C key reaches the Cast arm only in a map session with no text entry open, a nonzero selection count and `view+0x144 & 0x24` clear; otherwise it falls to a second dispatch whose C entry returns 0. It reaches nothing in the town. | High | ● active (amended) | [EXP-0437](../experiments/EXP-0437-f1-help/) |
| MENU-055 | C arms Cast mode 5 only when a selected object set `view+0x144` bit `0x200`; for a nonempty selection with the bit clear the key is consumed with no message, sound call or state change. An armed Cast posts `0x408` and chooses no spell. | High / Medium / Unknown | ● active (amended) | [EXP-0437](../experiments/EXP-0437-f1-help/) |
| MENU-056 | F1 in the campaign frame reaches no accelerator, help file or WinHelp call; its only path is the `text/help.txt` panel. The library `ID_HELP` machinery is in the image and untraced. Bounded to the population named. | Medium | ● active (amended) | [EXP-0437](../experiments/EXP-0437-f1-help/) |

### MENU-051

- The F1 arm of the frame's `WM_KEYDOWN` handler `R0231` is a `PostMessageA` call (`L06224`, import slot `L03535`) of message `0x434` (`L06225`) to the frame window handle at frame+0x1c (loaded at `L06226`), whose two remaining arguments are the same value, then a jump to `L06227`. No compare on `campaign+0x3dc` or `campaign+0x6bc` precedes it. Pause (key `0x13`) tests `+0x6bc == 2` and `+0x3dc == 1` before it acts, and F2 tests `+0x6bc == 2` and `+0x3dc` in {0, 1}, so the absence is a property of this arm.
- The frame procedure `R0701` case `0x434` is guarded at `L06228` by a compare of the word at offset 0x3dc with the constant 1 (set at `L06229`), branching to `L06230` when they differ. A different word leaves the case without building a panel or posting a message.
- Accepted: word 1, the map-session-only state of `SESS-SCREEN-003`. Ignored: word 0, the town (`SHOP-TOWN-023`), and every word with an overlay bit, which includes the Esc menu and Pause panel (exactly 9, `MENU-STOP-015`), any dialogue panel (`DLG-CLOCK-014`) and the help panel itself (`MENU-053`).
- The identity of the F1 key with this arm (the virtual-key compare and its dispatch) rests on `AI-KEY-125` and its `keyboard.tsv`; the committed listing of `R0231` holds the arm.
- `rom.exe` is byte-identical on both roots (SHA-256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`), so EN and RU share the rule.

**Confidence.** High for both arms: each is a named instruction and the compare operand is fixed by the listing's raw bytes. The live alternatives named by the question (accepted in every state, accepted only in a map session, accepted in a map session and the town) are excluded by the missing compare in the key arm and the exact-equality compare in the frame case.

**Unknown.** Every value `campaign+0x3dc` can take: `SESS-SCREEN-003` leaves bits 1, 2, 9, 10 and 13 individually Unknown, so the ignored set is stated by the one accepted value. Frame states in which `R0231` is not the key handler (the main menu surface) were not examined. Whether the Drop Gold modal (`MENU-COMBAT-017`), the chat text entry (`campaign+0xc0`) and the spellbook popup change the word: none is shown to, so F1 may open help over any of them.

**Amended.** The Unknown on the Drop Gold modal, the chat entry and the spellbook popup is answered by `MENU-080`: the modal sets bit 3 and blocks F1 (High); the entry and the popup were found to leave the word at 1, so F1 should open help over them (Medium: absence over the named routines and the displacement census, indirect and register-indexed stores and bulk copies not excluded). The save and load chooser panels also set bit 3, so F1 is ignored there. The accepted and ignored sets above stand.

### MENU-052

- Construction: from `L06231` the global `L06232` is the receiver, the arguments are `0`, `0`, the text pointer, `0x1b0`, `0x260`, `0x30`, `0x20` and `1`, and the call goes to `R1179`. The Pause arm of `R0231` makes the same call with `[[L04369]+0x1dc]` as the text (line 119 of the shared string index space, `TEXT-STRTAB-023`). Both panels then go through `R0361` (`MENU-STOP-015`). The class vtable is `L06233`, over the modal panel base `R1180`, which stores the text pointer, a null second string and button case 0.
- Size and position: `R0707` replaces the rectangle with `w = ((cw-8)/0x60)*0x60+8`, `h = ((ch-0x68)/0x40)*0x40+0x68` and centres it (`DLG-PANEL-035`). The constructor rectangle `(left, top, right, bottom)` is `(0x20, 0x30, 0x260, 0x1b0)`, 576x384, which snaps to 488x360. Origins are (76,60) at 640x480, (156,120) at 800x600 and (268,204) at 1024x768.
- Build routine `R1181`: no title or footer string, one OK button of case 0 (control id 4, message `0x445`) whose label is the first line of `dialogs.txt` read through `R0668(0)`, and a body created through vtable slot `+0x88`, which builds `R1182` (a text control, vtable `L06234`) over body rectangle `(40,56,448,272)` in font 1 `[L03615]` with colour pointer `[L06235]`.
- Text control: the base constructor `R1183` shrinks the bottom to whole rows of font height plus 4 (11 rows, bottom 267, height 211); `R1182` then sets the line pitch to font height plus 2 (17 for font 1's 15) and the visible count to height divided by pitch (12). `R1184` adds a scroll bar (width 24, control id `0xdf23`, class `R1185`) and narrows the text width by `0x1a` when the wrapped line count times the line height exceeds the body height, then rewraps at the narrower width. `R0763` paints through `R0764` (`DLG-LINE-038`).
- `text/help.txt` gives a scroll bar on both roots (`TEXT-088`).

**Confidence.** High for the construction call, the shared class, the rectangle snap and the widget sequence (each routine read, operands traced to immediates). Medium for the body height 211 and the 12-line figure: they combine immediates read from `R1183`, `R1182` and `R1184` by arithmetic, and no frame was observed.

**Unknown.** Native pixels. The colour pointer is read in `MENU-079`.

**Amended.** The colour `[L06235]` points to is read in `MENU-079`: ramp `L03668`, grey with 14 per channel per entry, over a shadow from ramp `L03613`. The body, scroll bar and OK rectangles are given there. The construction, the snap and the widget sequence above stand.

### MENU-053

- Stop: the help panel is shown by `R0361`, which ORs `8` into `campaign+0x3dc` (`MENU-STOP-015`), darkens the screen once (`DLG-DIM-013`) and is stored in no `campaign+…` slot, so its close takes `R0709`'s default arm (`DLG-CLOCK-014`): bit 3 is cleared and the stopped time is discarded. The word while help is open is 9, so F1 over help meets `MENU-051`'s compare and is ignored.
- Close: the panel's message handler `R0716` treats `0x445` and `0x446` alike, hiding the panel through vtable slot `+0x84` and posting `0x44c`. The panel's key handler `R0818` turns Esc (`0x1b`) into `0x446`. With help open the frame handler's Esc arm does not open the Esc menu: the word is neither 1 nor 0, so the arm falls through to the forwarder that delivers the key to the root and so to the panel (`MENU-INPUT-016`). The OK button's key handler `R0713` posts its own message on Enter (`0xd`).
- Focus and navigation: `R1181` calls vtable slot `+0x1c(0x10, 1)` on the OK button; `R0717` moves focus by Tab and the four arrow keys over the neighbour links at `+0x48..+0x54`.
- Scroll: the scroll bar's key handler `R0731` acts on Page Up, Page Down, Up and Down (`0x21`, `0x22`, `0x26`, `0x28`) by calling its set-position slot `+0x80` with a one-line or one-page step and then posts `0x46d`; it acts only when its own flag test `vtable+0x20(4)` succeeds and otherwise defers to the base handler. The frame handler forwards those four keys to the root.
- No key pages the text and no markup paginates it in the routines read: the body scrolls through the scroll bar.

**Confidence.** High for the stop mechanism, the close messages and the Esc routing (instruction reads, callee behaviour cited from the named claims). Medium for the scroll key set and its one-line or one-page steps (the handler's four arms are read whole, the step operands from `R0781`, `R0782`, `R0783` and `R0784`).

**Unknown.** Resolved in `MENU-078`: the flag test belongs to the text control, which holds the initial focus; mouse handling and the wheel search are read there.

**Amended.** The scroll key arms belong to the text control, not the scroll bar: `R0731` is reached through the text control's `vt+0x6c` `R1186`; the scroll bar class has its own key routine `R1187`, which acts on Left and Right only (`claims/retracted.md`). The focus rule is resolved in `MENU-078`: the text control holds the initial focus, so the four keys scroll at once, and they do nothing while the OK button holds focus. The scroll bar's mouse handling is read there and there is no wheel route. The stop mechanism, the close messages and the Esc routing stand.

### MENU-054

- The map view's key handler `R0819` first requires `campaign+0x3dc == 1` (`L06236`) and, when `campaign+0xc0` is nonzero (the chat text entry of `AI-KEY-125`), forwards the key to that object and returns. Digits take a separate arm.
- The letter group is dispatched through a byte table at `L06237` and a target table at `L06238` (an indirect jump through that 4-byte-entry table). Its guard: at `L06239` the word at offset 0x3dc must equal 1; at `L06240` the selection count at offset 0x140 must be nonzero (zero skips the group); at `L06241`/`L06242` the word at offset 0x144 is masked with 0x24 and a nonzero result jumps to `L06243`. Key `C` (`0x43`, index 2 from base `0x41`) maps to table entry 1, the block at `L06244`.
- A zero selection count (`JZ` at `L06245`) or a set `0x24` bit (`JNZ` at `L06246`) jumps to `L06243`, which starts a second dispatch: key minus `0x20` indexes the byte table at `L02680` and the target table at `L06247`. For C the index is `0x23`, the byte is 13 and entry 13 is `L06248`, which jumps to the epilogue with `EAX = 0`. Only the block at `L06244` ends with `EAX = 1`. When the text entry is open the handler forwards the key and returns 0 as well.
- That block calls `R0317` (does a spellbook popup exist) and jumps to `L06249` when the result is nonzero, otherwise calls `R0097` with argument 5; it then sets the arm's return value to 1. A second C press while the popup exists is consumed with no further call.
- Bit `0x4` of `view+0x144` is ownership by another player and bit `0x20` the structure flag (`AI-PANEL-061`). The town has no map view and no state word of 1, so the key reaches nothing there.
- The other Cast controls route to the same arm and are cited, not re-derived: the command-panel Cast cell (`MENU-COMBAT-018`, `MENU-COMBAT-019`), the quick-spell keys F5 to F8 (`AI-QUICKINVOKE-279`, `AI-KEY-125`) and the item Cast action through `R0097(0x0a)` (`AI-PANEL-123`).

**Confidence.** High: `R0819`'s compares are read in the listing, the entry for `C` is read from the PE's table bytes (byte table `00 08 01 02 …`, `C` at index 2 yields 1, target table entry 1 is `L06244`; the second dispatch's tables are committed beside it), and `R0317` and `R0097` are read whole.

**Unknown.** What the caller does with the returned 0 (whether the key is passed on and who consumes it). How the selection count and ownership bit behave for selections that mix owners: `AI-SPELLCAP-288` bounds the capability side only.

**Amended.** `MENU-063` answers the Unknown about the caller of the returned 0: the frame handler never reads it and always calls the MFC default, so 0 only lets the root offer the key to its other children and its own key routine. The mixed-owner selection question stays Unknown.

### MENU-055

- `R0097(5)` computes the enable mask with `R0093`: `view+0x144 & 4` returns 0, otherwise `0xef`, plus `0x10` when `view+0x144 & 0x200` (`AI-PANEL-060`). Cast is mode 5, tested as `mask & (1 << 4)`, so it passes only when `0x200` is set. `0x200` is set when any accepted selected object is a `CUnit` whose `+0x20` is `0x17` or `0x18` and whose `+0x18` is nonzero (`AI-SPELLCAP-288`).
- Refused: for a nonempty selection with `view+0x144 & 0x24` clear and the bit clear (no spell-capable object, that is no valid caster), `R0097` does nothing after the mask test. Before the test it only calls `AfxGetThread` and `R0093` and, when the stored mode is already 5 and the request is not, closes the popup (not reached for a request of 5). It posts no message line, plays no sound and leaves `view+0x99c` unchanged. `R0819` still returns 1, so the key is consumed. An empty selection or a set `0x24` bit does not reach this routine (`MENU-054`).
- Armed: with the bit set, `view+0x99c` becomes 5 and the command panel receives `0x40d` with index 4. If no spellbook popup exists, `R0383` runs: it sizes the popup region (`R0388`), posts `0x408` to the right-column container `campaign+0xd4` and calls `R0387`, which records the popup's row count and sets `view+0x74 = 1`. No spell is chosen here: the order built on the next map click reads the stored current spell or item (`AI-SPELLGUARD-289`, `AI-PANEL-123`), and a negative result emits no cast.
- The no-spell case is not a separate refusal: the capability bit tests the selection, not the book.

**Confidence.** High for the mask test, the refusal path having no message or sound call and the armed-mode writes (`R0093` and `R0097` read whole). Medium for the spellbook opening through `0x408`: the post is read but the receiver of `0x408` was not traced.

**Unknown.** Whether anything preselects a spell after C when none was chosen earlier in the session (the initial value of the controller's current spell was not traced), what `0x408` shows in the right column, and whether `R0386`, called inside `R0383`, plays a sound.

**Amended.** `MENU-064` and `MENU-065` answer the Unknown: `0x408` is a refresh posted to the right-column container (three child panels write one field each) and shows no popup; the popup is `campaign+0xec`, and no code in the C path writes its current spell. Whether `R0386` plays a sound stays Unknown.

### MENU-056

- Population searched: the PE resource directory of `rom.exe` (type ids 1, 3, 5, 12 and 14 only: no accelerator table, type 9); the image bytes for `.htm`, `.chm` and `winhlp` (no hit) and for `.hlp` and `winhelp` (one hit each, at file offsets `0x0019d52c` and `0x001cd86c`); and the references to every symbol or string containing `Help` (`EnumRefs sym:Help`).
- The path literal `main\text\help.txt` has one reference, the startup routine `R0326` at `L06250` (`TEXT-086`). The `WinHelpA` import has two call sites: `R1188`, the frame-destroy routine, which calls `WinHelpA(hwnd, 0, 2, 0)` (null file, command 2) and is reached from `R0805` at `L06251`; and `R1189`, a library virtual method held in 27 vtable slots with no direct caller.
- Other strings containing `help` belong to other surfaces: three `*_help_context` literals (`R1190`) and `<Alt-h> This help` (`R0440`). Neither is on the F1 path; their surfaces were not examined.
- Each root's `main.res` holds exactly one entry named `text/help.txt`.

**Confidence.** Medium: absence over the named population only. The library's standard `ID_HELP` command (`0xE145`) has dword hits at file offsets `0x0019c650` and `0x0019c654` and in code immediates; its producers and the virtual `WinHelp` method's callers were not traced, so a help route through an MFC modal-dialog hook is not excluded.

**Unknown.** Whether F1 inside a native modal dialog (the save and load chooser) reaches the library's `ID_HELP` handling, and what the `.hlp` literal at `0x0019d52c` is consumed by.

**Amended.** The save and load chooser is not a Windows common dialog: the image holds no `GetOpenFileNameA` or `GetSaveFileNameA` name, and its panels go through the opener that sets bit 3 of `campaign+0x3dc`, so the frame ignores F1 there (`MENU-080`). Whether a library `ID_HELP` route exists for a native child window of those panels stays Unknown; the `.hlp` literal's consumer is not read.

## Settings shortcut and speed notices

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-057 | In a map session Ctrl+W, F, H, U, L, N and O each change one setting and post its new state's line, slot = base + state value, bases 94, 97, 100, 218, 102, 104, 106; W is retreat, F formation, L flying damage, O smoothing. | High | ● active | [EXP-0446](../experiments/EXP-0446-toggle-notice/) |
| MENU-058 | Numpad plus and minus without Ctrl, in a campaign session on the map screen, step the speed index by one, clamped to 0..8, and post slot 108 plus the clamped index through the duplicate-dropping post; Ctrl variants post nothing. | High | ● active | [EXP-0446](../experiments/EXP-0446-toggle-notice/) |
| MENU-059 | These notices are grey lines of 2000 ms appended below the existing lines of the map message line, the oldest removed past the capacity. Toggles are gated by the map screen word, the text entry and the Ctrl latch; speed also needs phase 2. | High / Medium | ● active | [EXP-0446](../experiments/EXP-0446-toggle-notice/) |

### MENU-057

- Dispatch: `R0819` is the map view's key-down handler (vtable slot at `L06252`). A key outside its first jump table reaches `L06253`. With a nonempty selection and `view+0x144 & 0x24` clear, letters `A..T` go through the letter table at `L06238`, where `F`, `H`, `L`, `N` and `O` reach `L06243`; `W` lies outside that table and also reaches `L06243`. A zero selection or a set `0x24` bit jumps straight to `L06243`. The second dispatch there (key minus `0x20`, byte table `L02680`, target table `L06247`, all read from the PE by `tools/togglenotice`) sends vkeys `0x57`, `0x46`, `0x48`, `0x55`, `0x4c`, `0x4e` and `0x4f` to seven distinct arms. Selection state does not change which arm runs.
- Each arm opens by comparing the global `L00627` with zero (the Ctrl latch, `AI-KEYMOD-059`) and skips everything when it is clear.

  | vkey | arm | state | change | slot | other call |
  |---|---|---|---|---|---|
  | `0x57` W | `L06254` | `view+0xa9c` | +1 mod 3 | 94 + state | `R1191(state)` before the post |
  | `0x46` F | `L06255` | `view+0xa98` | +1 mod 3 | 97 + state | `R0078(state)` before the post |
  | `0x48` H | `L06256` | `view+0xaa0` | 0 or 1 | 100 + state | none |
  | `0x55` U | `L06257` | `[L06258]` | +1 mod 3 | 218 + state | `R1192(state)` before the post |
  | `0x4c` L | `L02679` | `view+0xaa4` | 0 or 1 | 102 + state | none |
  | `0x4e` N | `L06259` | `[L06260]` | new = (old == 0) | 104 + state | `R0532(1)` after the post |
  | `0x4f` O | `L06261` | `[L04367]` | new = (old == 0) | 106 + state | none |

- Index: the post pushes `[[L04369] + 4 * (base + state)]`, a line of the shared line array (`TEXT-STRTAB-023`), as `[array + state*4 + disp]` with `disp` `0x178`, `0x184`, `0x190`, `0x368`, `0x198`, `0x1a0` and `0x1a8`. The state read is the value just stored, so the line names the new state. Three-state settings run 0, 1, 2, 0. The arms hold no table of state names.
- `R1191`, `R0078` and `R1192` build record type `0x46` with subtype 1, 2 or 3 and the state at `+0xe`, with the word at `[view+0x9b4]+4` as player, and hand it to `R0217` on object `L00625`. The post is issued whatever that call does.
- The `keyboard.tsv` rows of `AI-KEY-125` for Ctrl+F, Ctrl+L, Ctrl+O and Ctrl+W name F retreat, W formation, L smoothing and O flying damage. The arms read the other way round. The arms agree with `ANIM-NUM-020`: `view+0xaa4` is flying damage and L toggles it. The H, N and U rows agree, and `MISSION-MSGPOST-058` and `ANIM-NUM-020` already carried the correct map; the cause of the `keyboard.tsv` error is not identified. `TERR-LIGHT-108` reads `[L06260]` as the ShowTimeFlow option, which agrees with N as day/night.

**Confidence.** High: the vkey-to-arm mapping is read from the PE's index and target bytes (`key-arms.tsv`, with a test), and every arm, state field, displacement and call is a named instruction in the complete listing of `R0819` (624 instructions, 0 not disassembled). The setting names come from the text each slot holds, not from the state fields' other readers, which were not traced.

**Unknown.** What the receiver does with record `0x46` subtypes 1..3, and what `R0532(1)` redraws.

### MENU-058

- Arms: the plus key (`0x6b`) at `L06262` and the minus key (`0x6d`) at `L06263` of `R0231`, the frame's key-down handler. With the Ctrl latch set the arm writes `campaign+0x40c` only (plus: 1; minus: 0 with a fresh stamp and cleared counters, `AI-KEY-125`) and posts nothing.
- Without Ctrl, `campaign+0x6bc == 2` (`L06264`, `L06265`) and `campaign+0x3dc == 1` (`L06266`, `L06267`) are both required, else the key ends there. Then `R0559(campaign+0x3f4 ± 1)` runs.
- `R0559` clamps its argument to 0..8 with a signed compare, stores it in `+0x3f4` and sets the rate from the ladder 8, 10, 12, 14, 16, 20, 24, 28, 32 (jump table `L02620`).
- The post reads `+0x3f4` again, so at either end of the range the index is the clamped one. It pushes `[[L04369] + 4 * (108 + index)]` (displacement `0x1b0`), ramp `L03668` and lifetime `0x7d0`, and calls `R1193` on `[campaign+0xd0] + 0xa10`, the map view's list (`SESS-VIEW-028`).
- `R1193` drops a one-piece post equal to the newest line (`MISSION-MSGLINE-057`; compare re-read at `L06268`..`L06269`). A second press at the end of the range, while the same line is still the newest, adds nothing; once the line has expired it is posted again.
- Slots 108..116 are the nine speeds in index order.

**Confidence.** High: both arms, the gates, the clamp and the index are named instructions in complete listings (`r-gates.txt`, `d-fns.txt`).

- Text entry: `R0231` from `R0231` to `L06270` and the arms `L06262`..`L06271` hold no `campaign+0xc0` test. `AI-KEY-125` states that an open text entry consumes map shortcuts; no test for it was found in these bounds.

**Unknown.** Whether an earlier handler in the frame's message map consumes the key while a text entry is open.

### MENU-059

- Surface: the seven toggle arms call `R0588` and the speed arms `R1193` on `view+0xa10`, the list `MISSION-MSGLINE-056` describes: in a campaign session drawn from (8, 8) in font 1 with a 1-pixel shadow, 17 pixels per line. The ramp `L03668` is the grey one and the lifetime `0x7d0` is 2000 ms. The line is not a modal panel and has no rectangle of its own.
- Several notices: a post appends below the existing lines, a post past the capacity (14, 16 or 22 lines at 640, 800 or 1024 wide) removes the oldest, and lines expire oldest first, one per tick message, each lifetime counted from the removal of the line above it (`MISSION-MSGLINE-057`). Two toggles in a row therefore show two lines at once. `R0588` never drops a duplicate; only the speed post does.
- Toggle gate: `campaign+0x3dc == 1` (`L06236`, `L06239`), the text entry `campaign+0xc0` closed (`L06272`; an open one takes the key) and the Ctrl latch. On these arms `R0819` reads no `campaign+0x6bc`, player count, selection, ownership bit or option: the 624 instructions hold no `0x6bc` operand.
- Speed gate: phase `campaign+0x6bc == 2`, word `+0x3dc == 1` and no Ctrl (`MENU-058`).
- The frame arm `L06273`..`L06274` forwards letter keys `A..Z` to `campaign+0xcc` with message `0x100`; where that route ends was not read, so the absence of other gates is bounded to `R0819` and the two speed arms.
- In phase 3 the same list is drawn at (0, 220) in font 2 (`MISSION-MSGLINE-056`); the toggle arms add no phase test.

**Confidence.** High for the surface, the lifetime, the ramp and the gates read from the listing. Medium for the dwell as wall-clock time and for the stacking timing: they inherit `MISSION-MSGLINE-057`'s Medium, since the interval of the `0x401` tick message was not measured.

**Unknown.** The `0x401` interval. Whether a phase-3 or networked session delivers these keys to `R0819` at run time: no original was run.

## F12, Backspace, Alt band and the Cast popup

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-060 | In a map session F12 flips the static dword `L06275`; while it is set `R0379` draws a box and a `%3.1f fps` line. No other instruction references the address. | High / Medium / Unknown | ● active (amended) | [EXP-0450](../experiments/EXP-0450-keyboard-remainder/) |
| MENU-061 | The map view's own Backspace arm requires screen word 1 and closed chat, clears the message line's text, colour and lifetime arrays through SetSize-like calls, and returns 0. | High / Medium | ● active (amended) | [EXP-0450](../experiments/EXP-0450-keyboard-remainder/), [EXP-0476](../experiments/EXP-0476-backspace-descendants/) |
| MENU-062 | In a map session Alt plus a letter B..Y except S broadcasts a type `0x46` record with sub-selector `0x80` and index letter minus `A`; Alt+S is the screenshot. No local effect found in the handler. | High / Unknown | ● active (amended) | [EXP-0450](../experiments/EXP-0450-keyboard-remainder/) |
| MENU-063 | The frame discards the root's key return and always calls its library default; within the GUI, zero continues to later children and the own slot, while a nonzero descendant return can suppress the map shortcut. | High / Unknown | ● active (amended) | [EXP-0450](../experiments/EXP-0450-keyboard-remainder/), [EXP-0476](../experiments/EXP-0476-backspace-descendants/) |
| MENU-064 | The Cast arm's `0x408` goes to the container `campaign+0xd4` and shows no popup; three child panels (Medium that they are all) write one field each. The spellbook popup is `campaign+0xec`, shown by `R0383`. | High / Medium / Unknown | ● active | [EXP-0450](../experiments/EXP-0450-keyboard-remainder/) |
| MENU-065 | In the spell-bar class the current slot `[+0x60]` is written by constructors, the `0x411`/`0x417` arms, the click routine and `-1` stores in `R1194`/`R1195`; `0x417` is pushed only by F5..F8; `R0097(5)` is unread. | High / Medium / Unknown | ● active | [EXP-0450](../experiments/EXP-0450-keyboard-remainder/) |

### MENU-060

- Route: the frame key handler `R0231` sends F12 (`0x7b`, byte `0x12` at `L00671 + 0x73`, entry 18 of the 21-dword table at `L00672`) to `L03620`, which forwards message `0x100` to the root `campaign+0xcc` through `vt+0x48`. The map view's key handler `R0819` reaches its F12 arm only after `campaign+0x3dc == 1` (`L06236`) and with the chat entry `campaign+0xc0` closed (`L06272`; an open entry takes the key, `MENU-054`).
- Toggle: at `L06276` the global `L06275` becomes 1 when it was zero and 0 otherwise, then the arm's return value is set to 1. The cell lies past the raw `.data` bytes (image `.bss`), so it starts 0: the readout is off at load.
- Readers: `EnumRefs refto:L06275` gives 4 hits, 2 owners, 0 orphan: the toggle (`L06277`, `L06278`) and two reads in `R0379`, the map view's `0x402` frame routine of `MISSION-MSGLINE-056` (`L06279`, `L06280`). Among direct references the F12 arm is the only writer (a computed or indirect access is not excluded). The cell is in no save record found in this population.
- Effect (listing `rom-fps-draw.txt`): at `L06279` a set cell runs `R0718` with five arguments (`[view+0x10]-0x78`, `0`, `[view+0x10]-0x1e`, `0x18`, a colour built from the pixel-format shifts at `L06281..L06282`), then `R1196` (a `sprintf`) with the format `%3.1f fps` (`L06283`) and the double at `view+0xd0`, then `R0571` in font1 `[L03615]`. At `L06280` a set cell also calls `R0351` on a local rectangle. A clear cell skips both.
- The double: `view+0xd0` is stored by `FSTP` after `FILD` / `FDIVP` at `L06284`..`L06285`, `view+0xc8` is reduced by `0x3e8` and `view+0xc4` cleared (`L06286`..`L06287`): a recomputation once per 1000 view-tick units; the unit of `view+0xc8` and `view+0xc4` is unread, so wall-clock time is not claimed.
- Rejected: a gameplay switch (no direct reader outside the draw routine), a store with no reader, a grid or overlay (the only draw found is the number).

**Confidence.** High for the route, the toggle, the reader set and the format string (arm and tables read whole, string dumped from its own address). Medium for the box geometry (`[view+0x10]` is taken as the view width, not confirmed) and for the value being a frame rate: the label says so, the numerator and denominator of the divide were not read.

**Unknown.** Where the text lands inside the box, the unit of `view+0xc8` and `view+0xc4`, and the `R0351` rectangle's role. Whether a native run draws the box: no original was run.

**Amended.** The box and the text position, the width, the numerator and the unit are read in `MENU-081`: `[view+0x10]` is the view's right edge, equal to the width with left 0; the box is 90x24 at (width - 120, 0); the text is right-aligned at width - 38 and y 0; the rate is draw calls times 1000.0 over elapsed `timeGetTime` milliseconds, in frames per second. `R0351` presents the box rectangle. The route, the toggle and the reader set stand.

### MENU-061

- Route: the frame handler's byte table sends Backspace (`0x08`, index 0) to `L03620`, the same forward as F12. In `R0819` the arm at `L06288` calls `R1197` on the address 0xa10 past the saved object pointer in the stack frame and then jumps to `L06248`, the exit of `MENU-054` with return value 0. Gate: `campaign+0x3dc == 1` and a closed chat entry.
- Routine: `R1197` pushes `-1`, `0` and calls `R0728` on `this+0x04`, `L06289` on `this+0x18` and `R1198` on `this+0x2c`: the arguments of an MFC `CArray::SetSize(0, -1)` (count 0, default grow) on each array. It writes no other field: the redraw flag `+0x5c`, the tick times `+0x40`, `+0x44` and the capacity `+0x48` are untouched.
- Contents: the three arrays are the message line's text (`+0x04`), colour ramp (`+0x18`) and lifetime (`+0x2c`) of `MISSION-MSGLINE-056`, appended by `R0588` and `R1193` (`MENU-059`). The next draw loops over count 0 and shows no line.
- Other callers (`EnumRefs callto:R1197`: 3 hits, 3 owners, 0 orphan): the message line's destructor `R1199` (`L06290`) and `R1149` (`L06291`, not read).
- Rejected: the chat text entry, the selection set, the order queue and the session record queue: the routine's only operand is `view+0xa10`.

**Confidence.** High for the route, the three operands and the absence of other writes (routine read whole). Medium for the three callees being `SetSize` of the three array classes: their bodies were not read, the argument pair and the layout of `MISSION-MSGLINE-056` carry the identification.

**Unknown.** Further live-session descendant effects outside the mapped routes remain Unknown (MENU-089).

**Amended.** MENU-086 establishes entry order, root-focus clearing and repeat offers. MENU-087 and MENU-088 establish text descendants and transient focus that can consume Backspace or suppress the clear. The clear-arm operands and return stand; the bounded ordinary own-handler result is MENU-082.

### MENU-062

- Route: `R0232` (the frame's `WM_SYSKEYDOWN` handler) tests the Alt context bit `lParam & 0x2000`, then in order: Alt+digit and Alt+numpad digit forward to the root (`AI-KEY-125`), `0x53` calls the screenshot routine `R1200`, and a key in `0x42..0x59` with `campaign+0x3dc` bit 0 set calls `R1201(key - 0x41)` (`L06292`..`L06293`). Alt+A and Alt+Z fall out of the range test. After every path the handler calls the MFC default `L01210`. `EnumRefs callto:R1201`: 1 hit.
- Record: `R1201` fills the static record `L02444`: `+9 = 0x46`, `+5` = the word at `[[view+0x9b4]+4]` (the local player's id), `+7 = 0`, `+0xa = 0x80` (a dword), `+0xe` = the index; then `R0217` on `L00625` sends it. A zero word at `+7` is the broadcast addressee of `SESS-CMD-015`.
- Population: 23 keys (B..Y except S) post the same record shape; the index is the only difference. Receiver and effect: `AI-378`.
- Sender-side effect: none found in the handler, which does not touch the state word, the latches or the message line. `R0217` and the trailing call `R1202` (`L06294`) are unread.

**Confidence.** High for the gate, the record fields and the single call site (handler and builder read whole, tables dumped).

**Unknown.** Whether a single-player session loops the record back to `R0061`: the path from `R0217` to the drain loop was not re-read here (`SESS-CMD-015`).

**Amended.** Alt+Backspace and Alt+F12 are not in the band and reach neither the Backspace nor the F12 arm: both arrive as `WM_SYSKEYDOWN`, which `R0232` leaves to the MFC default (`MENU-082`).

### MENU-063

- Frame: `R0231` forwards the key by calling the virtual slot at offset 0x48 of `campaign+0xcc` with the key and message `0x100` (`L03620`..`L06274`) and never reads the call's return value: the next code at `L06227` passes the object on to `L01210` (the MFC default). It returns popping 0xc argument bytes and sets no return value. Every arm of its table ends at `L06227`. A C key (`0x43`) takes byte `0x14` at `L00671 + 0x3b`, entry 20, `L06273`, which forwards letters `0x41..0x5a`: the letter route `MENU-059` left unread.
- Dispatcher: `R0390` (root `vt+0x48`) for `0x100..0x102` calls the focus child `[this+0x38]` first when set, then the child walk `R0642`, then, when both returned 0, the object's own `vt+0x6c`, `+0x70` or `+0x74` (`L06295`..`L06296`); a nonzero result is returned at once. `R0642` stops on a nonzero child result and, for non-mouse messages, continues to the next child on 0 (`L06297`..`L06298`).
- Map view: `R0819` is the own `vt+0x6c` of the map view `campaign+0xd0`. Its return 0 reaches the root's walk as that child's result, so the root offers the key to its remaining children and then to its own routine before returning 0 to the frame, which discards it. For C this is the fall-through of `MENU-054`: no selection, a set `0x24` bit, a state word other than 1 or an open chat entry.
- Character stub: the mapped root's own `vt+0x74` is `R1203`. Its complete five-byte body zeroes the return value and returns popping 4 argument bytes; it returns 0 without a memory write.
- The frame drops the GUI return. Inside the GUI, the chat text and focused modal edit have concrete Backspace effects (MENU-087, MENU-088); their nonzero return can stop traversal before the map clear.

**Confidence.** High for the frame/default route, the GUI dispatch order and the measured root character stub. Global later-session routing remains Unknown.

**Unknown.** Arbitrary later focus/list contents, pre-dispatch hooks and native translated-character delivery (MENU-089). This amendment does not close every descendant's C-key behavior.

**Amended.** MENU-086 establishes insertion order, an initially null root focus and possible repeat offers. MENU-087 and MENU-088 establish chat/map focus and the Drop Gold root focus. MENU-082's ordinary own-slot results stand; they do not cover all later descendants.

### MENU-064

- Posting: `R0383` loads `campaign+0xec`, sizes it with `R0388` (a `R0375` child-3 test picks the height variant, and the overlay bit `0x2` adds a fixed `0x131,0x1e0,0x186` placement), attaches it with `R0385`, calls the sound routine `R0386`, then calls the virtual slot at offset 0x48 of `campaign+0xd4` with the arguments 0, 0 and 0x408 (`L01646`..`L01647`) and `R0387`. The close routine `R0335` posts the same `0x408` (`L01644`).
- Receivers: `R0390` on the container walks its children on 0. Three child routines act on `0x408` (jump entries of message minus `0x402`, read from the PE): `R1204` sets `[this+0x6c] = -100` (`L06299`); `R1205` sets `[this+0x60] = 1` (`L06300`); `R0350` sets `[this+0x5c] = 1` (`L06301`). `R1206` has no `0x408` entry (`L06302`, its default).
- Popup: `campaign+0xec` is built once by `R0083` (`R0315`, `L06303`); it paints 24 cells from bits of `view+0x148` (`L05259`, `L06304`), labels slots `F%d` (`L06305`) and highlights the cell equal to `[this+0x60]` (`R1059`); `R1207` is its tooltip.
- `0x408` is a general refresh: 29 immediates in 20 routines (`EnumRefs imm:408`, `rom-enum-imm.txt`); the Cast open and close are two of them.
- Rejected: a `0x408` handler that creates or shows the popup (the three handlers write one field each).

**Confidence.** High for the posting chain, the three field writes and the popup's identity as the spell bar (listings read whole; tables read from the PE). Medium for the container's children being exactly these routines: the child slots were taken from the construction in `R0315` read earlier, and are not committed beside this card.

**Unknown.** What `+0x6c`, `+0x60` and `+0x5c` of the three panels mean (cursor, mode or redraw state). Whether `R0386` plays a sound: it tests `[L02703]`, walks an object list at `this+0x10`, and its arguments are `[L02733]`, `0`, `0`, `0xdc`; the buffer chosen was not followed.

### MENU-065

- Writers of `[this+0x60]` in the spell-bar routines `R1208`..`R1195` (`EnumRefs disp:60`, `rom-enum-disp.txt`; a store through a pointer to `campaign+0xec` from another routine is outside this search): both constructors `R1208` and `R0083` store `-1` (`L06306`, `L06307`); `R0096` stores `-1` for message `0x411` (`L06308`) and a slot value for `0x417` (`L06309`); `R1209`, the click routine, stores the hit cell when its bit in `view+0x148` is set (`L06310`); `R1194` and `R1195` store `-1` (`R1194`, `R1195`).
- Senders: `EnumRefs imm:411` finds one push, `R0315` at `L06311` (construction); `imm:417` finds four, the F5..F8 arms of `R0819` (`L06312`, `L06313`, `L06314`, `L06315`; census `rom-enum-imm.txt`). The C path's own routines `R0819` (arm `L06244`), `R0383` and `R0387` contain neither. `R0097(5)` is not re-read in this experiment (`MENU-055` read it).
- `R0387` writes `view+0x68`, clamps `view+0x60` (the view's field, not the popup's) and sets `view+0x74 = 1`.
- So C leaves the popup's current spell as it was: `-1` until a quick-slot key, a click or an earlier assignment sets it (`AI-SPELLGUARD-289`, `AI-PANEL-123`).

**Confidence.** High that the C path's routines read here select nothing (bounded to immediate pushes of `0x411` and `0x417` and to displacement stores to `+0x60` in the class's routines; `R0097` is not re-read). Medium that no computed message id reaches `R0096`.

**Unknown.** Whether closing the popup resets the current spell: `R0335` contains no `0x411` push. The message arms of `R1194` and `R1195`. Whether the item-Cast route of `AI-PANEL-123` assigns a slot before the popup shows.

## Hover help bindings and rectangles

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-066 | Attribute-row hover rectangles are panel-relative: value x 82..102, cost 107..127, refund 132..152, y 54+32i..74+32i for rows i 0..3; one shared pool rectangle (46,181,123,203); the gate dword is 1 only while the owner screen runs. | High / Medium | ● active (amended) | [EXP-0454](../experiments/EXP-0454-hover-help/) |
| MENU-067 | In a map-list record `+0x14` and `+0x18` are the map file's first two header dwords, its width and height; the list row prints each minus 16 and the `.alm` loader seeks 0x28 bytes after reading them. | High / Medium | ● active | [EXP-0454](../experiments/EXP-0454-hover-help/) |
| MENU-068 | `dialogs.txt` 23 and 75 reach four Sound Options controls through the vslot 6 setter, `dialogs.txt` 117 reaches a text edit box through its constructor, and `patch.txt` 52..54 reach three Game Options controls as hint and caption. | High / Medium | ● active (amended) | [EXP-0454](../experiments/EXP-0454-hover-help/) |
| MENU-069 | Of the 52 inherited-getter widget tables not reached by the traced hint sites, 46 are built with a null hint text and 6 differ; of the 9 of 252 vslot-6 receivers that resolve, none is one of the 52. | High / Unknown | ● active | [EXP-0454](../experiments/EXP-0454-hover-help/) |
| MENU-096 | The 55 constructor sites that read a text table (52 `dialogs.txt` entries at 51 indices, 3 `patch.txt`) sit in 12 builder routines; of 172 hint-forwarding constructor sites 114 pass no hint at construction and 58 pass text. | High / Medium | ● active (partially retracted) | [EXP-0489](../experiments/EXP-0489-troll-hints/), [EXP-0831](../experiments/EXP-0831-options-tips/) |

### MENU-066

The initialiser `R1210` writes the rectangles into the panel (vtable `L06316`) in panel coordinates; the getter `R1211` copies each, offsets it by the panel origin (`R1212`: the panel's `(+8, +0xc)` plus the same pair of every ancestor on the `+0x30` chain, added by `R1213`) and tests it with `PtInRect`, which is half-open: left <= x < right and top <= y < bottom. Tests run per row in the order label, pool, value, cost, refund (TEXT-082): five tests per row over 17 distinct rectangles (4 label, 12 value, cost and refund, 1 pool).

| Rectangle | Panel offset | left | top | right | bottom |
|---|---|---|---|---|---|
| value, row i | `+0xb4 + 0x30 i` | 82 | 54 + 32 i | 102 | 74 + 32 i |
| cost, row i | `+0xc4 + 0x30 i` | 107 | 54 + 32 i | 127 | 74 + 32 i |
| refund, row i | `+0xd4 + 0x30 i` | 132 | 54 + 32 i | 152 | 74 + 32 i |
| label, row i | `+0x64 + 0x10 i` | 16 | 57 + 33 i | 16 + W | 57 + 33 i + H |
| pool | `+0xa4` | 46 | 181 | 123 | 203 |

Rows i are 0..3. `W` is the glyph-advance sum of the row label on the font object `[L06186]` (`R0766`) and `H` the vslot `+0x24` result of that object, both runtime values. The pool rectangle is one record tested on every row, so TEXT-082's second rectangle is the same on all rows; its y range lies below the value, cost and refund rectangles (last bottom 170).

The gate `[[view+0x5c]+0x104]` is a dword of the panel's owner object `A`, which the panel constructor `R1214` receives as its last stack argument from `A`'s build routine `R1215`. Within `A`'s methods three stores write it: 0 in the build routine (`L06317`), 1 at the end of the start routine (`L06318`), 0 in the teardown routine (`L06319`). Readers through `[this+0x5c]` are `R1211`, `R1216` and `L06320`. By these stores the hover answers only between the start and teardown of that screen.

**Confidence.** **High** for the rectangle immediates, strides, order and the three stores (instruction rows reproduced from the image). **Medium** for the owner role and for "only between start and teardown": a whole-image scan for operands `0x104` (`scan104.txt`, 131 rows, displacement or immediate) was matched to `A`'s methods by owner routine, and stores in routines of other classes were taken to be other objects, not traced.

**Unknown.** `W` and `H` in pixels (font data not read), and so whether a label rectangle (bottom 156 + H for the last row) reaches the pool's top 181. The screen `A` implements, and whether anything besides start and teardown changes the dword. The panel origin's absolute value.

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the instruction rows of the constructor.

### MENU-067

The loader `R0479` reads 4 bytes into record `+0x14` (`L06321`, `L06322`) and 4 bytes into `+0x18` (`L06323`, `L06324`), then seeks 0x28 (`L06325`). These are the type-0 payload `+0` and `+4` dwords that ALM-META-091 stores as `M+0` and `M+4`. The row text routine pushes `+0x18 - 0x10` and `+0x14 - 0x10` (`L06326`, `L06327`) for the `%dx%d` columns of TEXT-083, so the shown size is the raw size minus 16. The record constructor `L06328` initialises only the three CStrings at `+0`, `+4` and `+8` (allocation 0x1c); the loader fills the numbers. The shown size equals the playable rectangle `(8, 8, W-9, H-9)` of TERR-SIGHT-116, which has width `W - 16`.

**Confidence.** **High** that the two fields are the raw dwords and that the display subtracts 16 (named instructions). **Medium** that the 16 is the 8-cell border on each side: the match with TERR-SIGHT-116 is arithmetic, and no instruction ties the two.

**Unknown.** Whether the first two header dwords are width and height in every shipped map (the loader does not name them).

### MENU-068

- `dialogs.txt` 23 and 75, builder `L06329` (the Sound Options dialog, VIDEO-SFX-053): four setter pairs, each a call of the virtual slot at offset 0x18 with argument 0x17 followed by a call of the same slot with argument 0x4b (`L06330`/`L06331`, `L06332`/`L06333`, `L06334`/`L06335`, `L06336`/`L06337`). The receivers, by the construction before each pair: a control of constructor `L06338` (`L06339`, class `L06340`), two of `R0700` (`L06341`, `L06342`; class `L03644`) and one of `R1185` (`L06343`; class `L06344`). All three classes carry the inherited getter `L06345` and their constructors take a hint at construction (`dialogs.txt` 10, 13, 15 and 19 respectively for the four controls, the first-pushed argument), so the setter replaces it later.
- `dialogs.txt` 117: pushed at `L06346` as the last argument of constructor `L06347` (`L06348`, class `L06349`, a text edit box), in the routine at `L06350`. It is a constructor hint.
- `patch.txt` 52, 53 and 54 (object `L06351`), builder `R1217` (the Game Options dialog, TOWN-OPTIONS-457): each is pushed as the last constructor argument of a `L06338` control (`L06352`/`L06353`, `L06354`/`L06355`, `L06356`/`L06357`) and again to caption setter `L06358` of the same control (`L06359`..`L06360` and the two following ones), which forwards to `this+0x64`. The same dialog also reads `dialogs.txt` 52, 53 and 54 for other controls.

**Confidence.** **High** for the push, constructor and setter addresses. **Medium** that the setter receivers are exactly those four controls: they come from the nearest constructor call before each pair, not a data-flow proof (superseded by `MENU-280`: High); **Medium** that the last constructor argument of `L06338`, `R0700` and `L06347` is the hint text, which follows the TEXT-085 trace.

**Unknown.** The other 243 vslot-6 receivers (a backward trace resolves 9 of 252; one resolved site is a constructor, `R0028`, with no widget table). What `L06358`'s `this+0x64` object draws.

**Amended.** By `MENU-280`: the four setter receivers are read by data flow, control ids 2, 4, 5 and 6 (High); the Game Options ids are 0x1f, 0x20 and 0x21.

**Amended.** By `TEXT-219`: the four receivers are read from constructor to setter as one local pointer each, so that Medium is settled as High; the text of line 75 replaces line 23 when both conditions hold.

### MENU-069

The `L06361`..`L06362` population is the 69 widget tables whose `+0x14` getter is `L06345` (TEXT-HOVERSET-049); TEXT-085 reaches 17 by the hint-forwarding sites and the other 52 are classified here from the constructor that stores each table's vtable address, followed through its base-constructor chain to the text parameter of `R0773`, `R1218` or `R1219`.

| Traced text of the 52 | Tables |
|---|---|
| null constant | 46 |
| no constructor in the code map | 2 (`L06363`, `L06364`) |
| forwards a parameter, base of a reached class | 2 (`L06365`, `L06366`) |
| static address plus a parameter | 1 (`L06367`, base of two reached classes) |
| null and static in different constructors | 1 (`L06368`) |

Null text means the base constructor assigns no hint and the hint is empty until a setter writes it; hover raises only a nonempty string (TEXT-HOVER-048). By direct callers of the storing constructors, 44 of the 52 have a builder caller, 5 only a derived constructor and 3 none in the code map. Of the 9 vslot-6 sites whose receiver resolves (of 252), 8 target reached classes (MENU-068) and 1 is a constructor with no widget table (`R0028`); none is one of the 52. The other 243 are unresolved.

**Confidence.** **High** for the table classification under the stated trace and for the 9 resolved receivers. **Unknown** whether any of the 52 shows a hint: a hint can arrive through any of the 243 unresolved vslot-6 receivers or a derived constructor passing text the trace read as null.

**Unknown.** Which of the 52 controls appear in play, and which of the 243 unresolved vslot-6 sites are widget setters. The three `+0x3c` writers outside the base constructors: `L06369` constructs class `L06370` (not one of the 96 tables) and `L06371` class `L06372`; the receiver class of the one in `L06373` is unresolved.

### MENU-096

The sites are those `TEXT-085` traces; the eight setter calls of `MENU-068` are additional. Where a class is named, the builder is its vtable slot `0x78` function; `L06329` is the Sound Options dialog and `R1217` the Game Options dialog (`MENU-068`).

| Builder | Dialog class vtable | Text sites | Sources |
|---|---|---|---|
| `L06329` | `L06374` | 9 | `dialogs.txt` 8, 10, 165, 11, 13, 15, 19, 20, 21 |
| `R1220` | `L06375` | 4 | `dialogs.txt` 25, 26, 158, 27 |
| `R1221` | `L06376` | 5 | `dialogs.txt` 30, 31, 32, 158, 33 |
| `R1222` | `L01485` | 2 | `dialogs.txt` 46, 47 |
| `R1217` | `L06377` | 12 | `dialogs.txt` 51, 54, 52, 56, 78, 164, 156, 59, 64; `patch.txt` 52, 53, 54 |
| `L06379` | `L06380` | 2 | `dialogs.txt` 69, 71 |
| `R1223` | `L06381` | 1 | `dialogs.txt` 81 |
| `L06382` | not found | 2 | `dialogs.txt` 82, 84 |
| `L06383` | `L06384` | 5 | `dialogs.txt` 90, 91, 93, 126, 127 |
| `L06385` | `L06386` | 8 | `dialogs.txt` 111, 112, 113, 114, 115, 128, 129, 131 |
| `L06350` | `L06388` | 1 | `dialogs.txt` 117 |
| `L06389` | `L06390` | 4 | `dialogs.txt` 118, 132, 133, 137 |

The other 117 sites hold no text-table hint: 63 pass null, 51 pass a zero cell (50 at `L06391`..`L06392`, one at `L06393`) and 3 pass the executable literals of `R1190` (`TEXT-085`). The 114 null and zero-cell sites pass no hint at construction; a later setter can still write one (`MENU-068`, `MENU-069`). The text shown for a table entry is the installed line at that index in each locale; line lengths and separator counts for both roots are in the evidence, the lines are not.

**Confidence.** High for the builders, indices and counts, reproduced from both roots over one executable. Medium that a site's text is that control's hint: it follows the argument trace of `TEXT-085` and not a data-flow proof, and the last constructor argument of each base constructor is taken as the hint as in `MENU-068`.

**Unknown.** The class table of the one builder marked not found. Which of these dialogs are reachable in single-player play. The 243 unresolved vslot 6 receivers of `MENU-069`.

**Amended.** By EXP-0831: `L06378` and `L06387` are not builders but addresses inside `R1217` and `L06385`. Counted: the 55 text sites among the 172 rows of the site table, grouped by the routine that holds each. That table names 14 routines; 12 start with a frame prologue after a return and are slot or direct routines. No return lies between `R1217` and `L06378` (first return `L28149`), or between `L06385`, the slot `0x78` of `L06386`, and `L06387` (first return `L28150`). So `R1217` holds 12 sites, `L06385` holds 8, the 55 sit in 12 builder routines, and one builder, `L06382`, has no class table found.

## Mission-screen readout widget

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-070 | Widget 8 shows the hovered object when a hover id resolves and no item is held, else the single selected object, and draws its readout only for a `CStructure` (or a class derived from it); other classes go to `R0877`. | High / Medium / Unknown | ● active | [EXP-0455](../experiments/EXP-0455-mission-screen/) |
| MENU-071 | Widget 8's three structure lines are the `building.txt` text line of class id minus one, string 19 (`Health`) and `%d/%d`, in font `[L02677]` at right edge minus 88; the first two use ramp `L03616`, the ratio `L06394`. | High / Medium / Unknown | ● active | [EXP-0455](../experiments/EXP-0455-mission-screen/) |
| MENU-072 | The ratio is the drawable's current health `+0xfc` over `+0x100`: the first is message word `+0x12`, the second a signed word of a class table, replaced by 1000 when zero; neither store reads the object's class record. | High / Medium / Unknown | ● active (amended) | [EXP-0455](../experiments/EXP-0455-mission-screen/), [EXP-0537](../experiments/EXP-0537-usable-structures/) |

### MENU-070

- `R0349` (`R0349`..`L01381`, `evidence/disasm-widget8-paint-R0349.txt`) draws only when `[sess+0x3dc] == 1` (`L01386`); the height gate and the resolution limit are `TOWN-093`'s.
- Hover: when the word `view+0x990` is non-zero (`L06395`) and the session dword `+0x3cc` is zero (`L06396`), the routine looks the id up in the object map `view+0x9b8` (`L06397`..`L06398`): bucket `(id >> 4) mod [view+0x9c0]` in the array `[view+0x9bc]`, chain compared on the word at node `+8`, value at node `+0xc` (the layout is `AI-SELECT-065`'s). A found value is taken at `L06399`.
- Selected: without a found hover value the routine tests `view+0x140 == 1` (`L06400`) and takes `view+0x138`. The hovered object therefore wins whenever it resolves; the selection is read only when no hover id resolves or an item is held.
- Class: the object is tested with `R0214` against the runtime-class record `L06401` (name `CStructure`, `evidence/dwords-crtc-gameobject-family-L10352.txt`). A match selects the structure arm; a miss passes the object and the screen rect to `R0877` (`L06402`). The records of `CBridge`, `CVerticalWoodenBridge` and `CHorisontalWoodenBridge` name `CStructure` or `CBridge` as base, so they take the structure arm; `CBackPack`, `CUnit` and `CProjectile` name `CGameObject` and `CAirUnit` names `CUnit`; none of the four derives from `CStructure`, so none takes the structure arm.

**Confidence.** High for the gate, the two object sources, their precedence and the class record (all instructions read). Medium that `IsKindOf` on this record admits exactly the four structure classes: the base chain is read from the five records, not from `R0214`'s body. Population: EN `rom.exe`; the RU image has the same SHA-256 (`evidence/image-hashes.txt`).

**Unknown.** What `R0877` draws and for which classes; it is read only to its call here.

### MENU-071

- The screen rect comes from `R1224` applied to the widget rect at `esi+8` (`L06403`); right and top below are its fields `+8` and `+4` of the output (`[esp+0x28]`, `[esp+0x24]`).
- Each line is one call of `R0571(x, y, text, 2, ramp, 1)` on the font object `[L02677]`: flag 2 and shadow offset 1 (`L06404`, `L06405`, `L06406`).
- Line 1: x = right − 0x58, y = top + 0x1c, text `R0668(L06407, objectClassId − 1)`: `[L04369][[L06407+0xc] + id − 1]`. The object `L06407` is the `building.txt` text object (`evidence/disasm-building-text-load-L13153.txt`); with base 649 (`TEXT-STRTAB-023`) EN gives `Shop` for ids 34 and 35, `Grave` for 39 and 40 and `Church` for 66, RU `Лавка`, `Могила` and `Ратуша`. The six rows are in `evidence/uitext-targets.txt`, read from both installs.
- Line 2: x = right − 0x58, y = top + 0x2c, text `[L04369][0x4c / 4]`, global string 19: `Health` (EN), `Жизнь` (RU), `main.txt` line 19.
- Line 3: x = right − 0x58, y = top + 0x36, `sprintf("%d/%d", (i16)obj+0xfc, (i16)obj+0x100)` with format `L04526`.
- Ramps (`evidence/ramps.txt`, `R0572` run on the emulator over synthetic memory, 8-bit channels at shift 0): line 1 and line 2 use `L03616`, whose entry 15 is (185,159,73); line 3 uses `L06394`, entry 15 (107,154,120). The shadow pass of `R0571` uses the flat ramp `L03613` (`MISSION-MSGLINE-056`).
- The routine contains no owner text and no player-name read, so `TOWN-093`'s "name/owner label" is a name and the word `Health`.

**Confidence.** High for the arguments, offsets, text objects and ramp values. Medium for which ramp entry draws the glyph body: `R0571` was not re-read, the entry-15 reading follows `MISSION-MSGLINE-056`. Medium for the base 649, carried from `TEXT-STRTAB-023` rather than measured here.

**Unknown.** The font object's glyph cell height and whether the three lines overlap at 1024x768; the colours after the display's quantisation.


### MENU-072

**Amended.** UNIT-154 identifies the parameter-3 read as the Buildings
maximum and the initialization stores at High. UNIT-153 and UNIT-155 measure
both installed ROM1 roots: parameter 3 is 3 for classes 15/16, 1 for 28/29,
and 0 for 34/35/39/40/66. UNIT-155 composes the conditional current/3,
current/1 and 1000/1000 readouts at High under the existing message/widget
gates. This settles the table identity, five zero values and cross-root
comparison left open here. The statement that EXP-0455 did not compare the
RU registry/table remains that experiment's historical scope. First-frame
visibility, native layout, timing and later runtime publication remain
Unknown; the original click and cursor boundaries are unchanged.

- `+0xfc` is written at `L06408` from message word `+0x12` in the client arm `0x82` (`evidence/disasm-client-arm-0x82-hp-store-L13154.txt`); `TERR-STRUCT-102` already reads it as the current health.
- `+0x100` is written at `L06409` from the signed word at byte `+0xc` of the array behind `[L06410] + messageByte+0x11 × 0x1c + 0xc`, index 3, and replaced by `0x3e8` (1000) when that word is zero (`L06411`..`L06412`). Neither value is read from the object class record `[L01425][obj+0x20]`.
- The simulation side of message `0x82` is `UNIT-STRUCTCONT-078`: it sends the object's HP word, or the literal 1000 when its own maximum is zero.
- `Indestructible` classes 15, 16, 34, 35, 39, 40 and 66 are all `Usable` (`EXP-0037`'s `structures.reg` rows). A readout for them shows the message value over the table word or 1000.

**Confidence.** High for the two stores, their sources and the 1000 fallback (instructions read). Medium that table index 3 is the class maximum health: the table identity at `L06410` is not named in this experiment.

**Unknown.** The value the table holds for classes 34, 35, 39, 40 and 66 and so the exact readout (`1000/1000` if both sources fall back); the table was not read from the install here. The RU `structures.reg` rows and the RU copy of that table were not compared; RU coverage of this claim is the image hash (the code) and, for `MENU-071`, the RU text rows.


## Settings dialogs

Both dialogs are modal children of the campaign window. Rectangles are dialog-local pixels at the snapped width `W = 488`, read by hand from the constructor argument pushes of each control in its builder listing; they are not post-layout rectangles. `d<N>` and `p<N>` name local rows of `dialogs.txt` and `patch.txt` (TEXT-099). The options object at `L06413`, its stored values and their persistence are in VIDEO-077; the sound configuration at `L03126` is in MENU-076 and VIDEO-076.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-073 | The Game Options dialog holds 19 controls: 5 labels, a 0..8 speed slider, 8 checkboxes, 3 radio groups, OK and Cancel; each non-label control id imports and exports one stored option. | High / Medium | ● active (amended) | [EXP-0457](../experiments/EXP-0457-settings/), [EXP-0534](../experiments/EXP-0534-settings-remainder/), [EXP-0831](../experiments/EXP-0831-options-tips/) |
| MENU-074 | Game Options writes its options only on OK, in a fixed order with Animation 0 forcing Lighting 0, then sends three party commands; Cancel and Esc forward the close with no export; the dialog's own code restores nothing. | High / Medium | ● active (amended) | [EXP-0457](../experiments/EXP-0457-settings/), [EXP-0534](../experiments/EXP-0534-settings-remainder/) |
| MENU-075 | The Sound Options dialog holds 15 controls (track list with scrollbar, Play, Stop, Random Order, Acknowledgments, three volume sliders, OK, 5 labels) and has no Cancel button. | High / Medium | ● active (amended) | [EXP-0457](../experiments/EXP-0457-settings/) |
| MENU-076 | In Sound Options volumes, Random Order and playback commands apply immediately; row selection is local; OK alone exports Acknowledgments; Esc closes without rolling back config/player changes. | High / Medium | ● active (partially retracted, amended) | [EXP-0457](../experiments/EXP-0457-settings/), [EXP-0534](../experiments/EXP-0534-settings-remainder/) |
| MENU-077 | Game Options, Sound Options and the cutscene list share the dialog base: size snaps to `96k+8` by `64k+104`, centred, drawn as the `lm.256` nine-piece frame with an 8 px shadow; title and buttons are builder controls. | High / Medium | ● active | [EXP-0457](../experiments/EXP-0457-settings/) |

### MENU-073

Class vtable `L06377`, constructor `R1225`, builder (vtable `+0x78`) `R1217`, message handler (vtable `+0x48`) `R1226`. The campaign arm `L06414` creates it for message `0x41b`, only when campaign `+0x3dc` equals 1 (a map session). The Esc menu button of id 3 posts that message (`L06415`). The town Esc menu `R0363` posts neither Game Options nor Sound Options (MENU-ESC-010 covers the menus). Constructor arguments are `(1, 40, 0, 600, 480, 0)`, a 560 by 480 rectangle that the base snaps to 488 by 424 at (76,28) on a 640 by 480 screen (MENU-077).

All controls are built with `(id, left, top, right, bottom, ...)`. Text is `d<N>` hint then caption unless noted.

| id | kind | rect | text | bound storage |
|---|---|---|---|---|
| -1 | title label, centred | 40,20,W-40,40 | d150 | none |
| 1 | label | 40,56,232,80 | d50 | none |
| 2 | slider, max 8 | 40,84,232,108 | hint d51 | campaign `+0x3f4` (speed level) |
| 0xc | checkbox | 40,120,232,144 | d54, d55 | `L06260` |
| 3 | checkbox | 40,148,232,172 | d52, d53 | `L04367` |
| 0x1f | checkbox | 40,176,232,200 | p52, p52 | `L06416` |
| 0x20 | checkbox | 40,204,232,228 | p53, p53 | `L06417` |
| 0x21 | checkbox | 40,232,232,256 | p54, p54 | `L05659` |
| 4 | checkbox | 256,56,472,80 | d56, d57 | `[L06418]` |
| 5 | checkbox | 256,84,472,108 | d78, d78 | `[L06419]` |
| 0xd | checkbox | 256,112,472,136 | d156, d156 | `L03631` |
| 0xf | label | 256,152,448,176 | d159 | none |
| 0xe | 3-item radio | 256,180,448,252 | items d160..d162, hint d164 | `L06258` |
| 6 | label | 40,264,232,288 | d58 | none |
| 7 | 3-item radio | 40,288,232,360 | items d60..d62, hint d59 | `[L06420]` |
| 8 | label | 256,264,424,288 | d63 | none |
| 9 | 3-item radio | 256,288,424,360 | items d65..d67, hint d64 | `[L06421]` |
| 0xa | OK button, message `0x445` | W/7,368,3W/7,392 | d0 | none |
| 0xb | Cancel button, message `0x446` | 4W/7,368,6W/7,392 | d1 | none |

At `W = 488` the buttons span x 69..209 and 278..418 (integer division). The values bound by the pointer cells `[L06420]`, `[L06421]`, `[L06418]` and `[L06419]` live in the party object `[campaign+0xd0]` at `+0xa98`, `+0xa9c`, `+0xaa0` and `+0xaa4` (options constructor `R1227`, `L06422`..`L06423`); the meanings are formation mode, retreat (wimpy) mode, show-all-hit-points and flying damage numbers. Id 0xe is the autohealing mode (TOWN-AUTOHEAL-458). Ids 0x1f, 0x20 and 0x21 are Shadows, Dynamic lighting and Object animations (TOWN-GRAPHICS-459); id 3 is Smoothing (TOWN-SMOOTH-460); id 0xc is the Day/Night change flag; id 0xd is TipsMode (TOWN-186).

A checkbox control (vtable `L06340`) holds its value or bitmask at `+0x80`. Import (vtable `+0x44`, `L06424`) copies the bound dword into `+0x80` when the dialog is built; export (vtable `+0x3c`, `L06425`) writes `+0x80` back. A left click (`L06426`) toggles the bit and posts `0x46d` to the dialog (`L06427`). None of these stores a pointer to the bound dword; the class code is in `rom-control-classes.txt`. The speed slider (vtable `L06344`; import `L06428`, export `L06429`) holds `{position, max}` at `+0xc4`, `+0xc8` and has flag 1 (enabled) cleared when campaign `+0x6bc` is 0 or 1 (`L06430`..`L06431`; SESS-PHASE-002 names phases 2 and 3).

**Confidence.** **High** for the control ids, kinds, slot indices and bound addresses (instructions read; the EN and RU roots run one `rom.exe`). **Medium** for the pixel rectangles: they were read by hand from the constructor argument pushes of the builder in the committed listing, not computed, and a control constructor or the base could adjust a rectangle after construction.

**Unknown.** The meaning of campaign `+0x6bc` values 0 and 1. Whether the Esc menu is the only poster of `0x41b`: the arm's posters were not swept image-wide.

**Amended.** MENU-147 bounds phase 0/1 writer meaning and poster coverage; MENU-148 resolves the speed position/rate table. Complete playable-screen reachability remains Unknown.

**Amended.** By `MENU-400`: the 19 rectangles are computed from the builder's instructions and agree with this table, so their grade rises to High. They are relative to the snapped dialog.

**Amended.** By EXP-0831: the rows of ids 5, 0xd, 0x1f, 0x20 and 0x21 are corrected. Each of the five builds one line twice, as the tip and again as the caption. All eight check boxes take the tip as the eighth, last argument of constructor `L06338` (the first push) and the caption through setter `L06358`, which adds it to the list at `+0x64`. The slider and the three radio groups take the tip as their last constructor argument, and each radio item goes through the same setter. The rows of those four were right.

| id | tip | caption or items |
|---|---|---|
| 0xc | d54 | d55 |
| 3 | d52 | d53 |
| 0x1f, 0x20, 0x21 | p52, p53, p54 | the same line |
| 4 | d56 | d57 |
| 5 | d78 | d78 |
| 0xd | d156 | d156 |
| 2 (slider) | d51 | none |
| 0xe, 7, 9 (radio) | d164, d59, d64 | d160..d162, d60..d62, d65..d67 |

The base constructor `R0773` copies a non-null tip to the string at `+0x3c`. The cursor poll (TEXT-HOVER-048) asks the control under the pointer through slot `+0x14`; the check box and slider classes hold `L06345` there, which returns the string unless flag `0x20` is set. The builder sets that flag on no control. The poll raises no box when the string compares equal to the one at `L12095`, in the zero-filled part of `.data`. So a null or empty tip shows nothing. A disabled control still shows its tip (TEXT-219). The line reader `R0668` tests no bound (`HERO-FIGURE-063`): for an index that a table file does not hold, it returns the dword of the shared line table at the file's base plus the index, whatever that holds. It may be a line of a file loaded later, empty or not (`ANIM-108`); nothing read here makes it null or empty.

All 28 `dialogs.txt` lines and the three `patch.txt` lines of this dialog are non-empty in EN and in RU. In each edition the two lines of each pair 50 and 51, 52 and 53, 54 and 55, 56 and 57, 58 and 59, and 63 and 64 are byte-identical. The four text sites that MENU-096 lists under a builder `L06378` (lines 164, 156, 59, 64) lie inside the body of `R1217`, before its return at `L28149`. So `L06378` is no builder, and `MENU-096` is corrected: `R1217` holds twelve of the text sites, and the 55 sites sit in 12 builder routines. **Amends.** `MENU-096`.

**Confidence.** High for the arguments, the lines, the copy to `+0x3c`, the class slots of the check box and slider, the missing bound test and the line contents. Medium that an empty tip shows no box (the 28 places that hold the address of `L12095` were not all read for a write), that flag `0x20` stays clear (writers after the build were not searched) and for the radio class's getter, which follows TEXT-085.

**Unknown.** What a line beyond a table file holds. No original was run.

### MENU-074

The handler `R1226` acts only on message `0x445` (OK). Every message, including `0x445` after the exports, is then forwarded to the base handler `R0716`, which for `0x445` and `0x446` closes the dialog with the message as result code (`R1228`).

On OK the handler exports, in this order:

1. Slider id 2: `{position, max}`, then the campaign speed setter `R0559(position)`. It clamps to 0..8, stores campaign `+0x3f4`, sets the frame interval `+0x3f0` to 1000 divided by a rate that rises from 8 at level 0 to 32 at level 8, and re-reads the clock into two timer fields.
2. Id 0xd to `L03631`, id 0xc to `L06260`, id 3 to `L04367`.
3. Ids 0x1f, 0x20, 0x21 to `L06416`, `L06417`, `L05659`. If Animation (`L05659`) is then 0, Lighting (`L06417`) is set to 0 (`L06432`, `L06433`).
4. Ids 4, 5, 7, 9 through the party pointer cells to the party object, then id 0xe to `L06258`.
5. Three party commands through `[campaign+0xd0]`: `R0078(formation % 3)`, `R1191(retreat % 3)` and `R1192(autocasting % 3)`, each a type-0x46 record posted to `R0217` with subtypes 2, 1 and 3 (MENU-057).

The commands are sent on every OK, whether or not the value changed. A checkbox or radio click only changes the control's own copy: the handler does not act on `0x46d`, so no option is written before OK. Cancel (button message `0x446`) and Esc (`R0818` sends `0x446` to vtable `+0x48`) reach the base handler without any export, so every stored option keeps the value it had when the dialog opened and no restore code exists. A speed change takes effect inside the OK arm; the Smoothing, Shadows, Lighting and Animation flags take effect at their consumers (TOWN-GRAPHICS-459, TOWN-SMOOTH-460).

**Confidence.** **High** for the export order, the Animation to Lighting coupling, the clamp and the absence of an export on `0x446` (instructions read; TOWN-OPTIONS-457 bounds the same arm by measurement). **Medium** that nothing outside the dialog restores a value on Cancel: the dialog and the now-read generic `0x44c` close tail do not, but other writers and the visible opening-menu lifetime remain unclosed (MENU-151).

**Unknown.** The visible mission-menu destination after the generic close tail (MENU-151). Which key a control uses for Enter: the base key handler `R0717` does not handle it.

**Amended.** MENU-151 traces follow-up 0x44c through the campaign close tail. It clears modal bit 8 and destroys the dialog; exact visible mission-menu destination remains Unknown.

### MENU-075

Class vtable `L06374`, constructor `R1229` (the extra field `+0x70` holds the sound configuration `L03126`), builder `L06329`, handler `L03131`. The campaign arm `L06434` creates it for message `0x422` when campaign `+0x3dc` equals 1, or equals 0 with `[L00285]` nonzero. Posting sites of `0x422` are `L06435` (the mission Esc menu button of id 4), `L06436`, `L06437`, `L06438`, `L06439`, `L06440` and `L06441`. Constructor arguments are `(1, 100, 30, 640, 450, 0)`, a 540 by 420 rectangle snapped to 488 by 360 at (76,60) (MENU-077). The dialog keeps the music player (campaign `+0xc8`) at `+0x68`, the selected row at `+0x6c` (initially 0) and the configuration at `+0x70`.

| id | kind | rect | text | bound value |
|---|---|---|---|---|
| 0x22b | title label, centred | 40,20,W-40,45 | d7 | none |
| 0x22d | label (Tracks) | 40,60,W-40,78 | d143 | none |
| 3 | list box | 40,80,W-64,170 | hint d11 | selected row to dialog `+0x6c` |
| 0xa | scrollbar on the list, 24 wide | right of the list | none | none |
| 2 | checkbox (Random Order) | 40,190,252,214 | hint d10, caption d9 | `config+0` |
| 0x28 | checkbox (Acknowledgments) | 40,223,252,247 | caption d165 | `L06442` |
| 4 | Play button, message `0x476` | 40,256,140,280 | d12, d13 | none |
| 5 | Stop button, message `0x477` | 150,256,252,280 | d14, d15 | none |
| 1 | OK button, message `0x475` | 40,290,252,314 | d0, hint d8 | none |
| 0x1a | label (music volume) | 258,175,W-40,190 | d16 | none |
| 6 | slider | 258,190,W-40,214 | hint d19 | `config+8`, range `config+0xc` |
| 0x1b | label (sound effects volume) | 258,224,W-40,239 | d17 | none |
| 7 | slider | 258,240,W-40,264 | hint d20 | `config+0x10`, range `config+0x14` |
| 0x1c | label (speech volume) | 258,275,W-40,290 | d18 | none |
| 8 | slider | 258,290,W-40,314 | hint d21 | `config+0x18`, range `config+0x1c` |

The list shows the titles of the player's current candidate bank (VIDEO-OPTIONS-057, VIDEO-076). Ids 2, 4, 5 and 6 get flag 1 (enabled) cleared with hint d23 when `config+0x20` is 0 (`-nomusic`, VIDEO-077), and hint d75 when the candidate bank is empty. The builder ends by setting player `+0x68` to 1 (`L06443`). There is no Cancel button.

**Confidence.** **High** for ids, kinds, text slots, bound values and the gate rules. **Medium** for the pixel rectangles (constructor arguments, as in MENU-073) and for the scrollbar geometry, which is read from one constructor call.

**Unknown.** The consumer of player `+0x68` (set to 1 at build, 0 only by the OK arm). The poster identity of `L06436`.

**Amended.** By `MENU-389`: the list constructor moves the bottom edge to a whole row, 158 with a font height of 15
(Medium), and the scrollbar takes that bottom: (424,80)-(448,158).

### MENU-076

Handler `L03131` indexes messages `0x466..0x477` through the byte table at `L06444`; messages outside that range, including `0x445` and `0x446`, go to the base handler `R0716` (`L06445`).

| message | effect |
|---|---|
| `0x46d`, id 2 | store `config+0` and call the player's shuffle setter `R1230(value)` (VIDEO-MUSIC-056) |
| `0x46d`, id 3 | store the selected row at dialog `+0x6c` only |
| `0x46d`, id 6 | volume `= R0659(position, config+0xc)`; if it differs from the player's gain, store `config+8` and, unless the player state is 2, apply it as gain through `R1231` |
| `0x46d`, id 7 / 8 | volume to `L02733` / `L02739`; id 7 also posts `0x484` to `[L06446]` |
| `0x46d`, ids 4, 5, 0x28 | none |
| `0x473` (slider release), wParam 7 / 8 | play a test sound at `L02733` / `L02739` through `R0386` |
| `0x476` Play | `[L06447] = 1`; if the selected row equals the player's current row, set gain and start; otherwise stop, select the row (`R1232`), set gain and start |
| `0x477` Stop | player state 2: stop (`R1233`); state 1: fade (`L06448(0x7d0, 0x1f40)`); then `[L06447] = 0` |
| `0x475` OK | player `+0x68 = 0`, export Acknowledgments to `L06442`, forward `0x445` (close) |

The gain setter `R1231` clamps to -10000..0. Slider positions map to volumes by `volume = trunc(-max * ((position - max) / max)^2)`; the inverse, used when the dialog is built, is `max - trunc(max * sqrt(-volume / max))` (`L06449`, `R0659`; truncation by `R0279`).

Volumes and Random Order are applied at the control event, and Esc has no rollback for them. Row selection changes only dialog+0x6c; it is not retained after the dialog is destroyed (MENU-151). Acknowledgments is the only control written by OK alone, so Esc discards its change. Esc and OK both close; only OK clears player `+0x68`.

**Confidence.** **High** for the per-message arms, the slider formula and the closing paths (instructions read). **Medium** that the Play and Stop calls reach the music player as VIDEO-OPTIONS-057 states: the receivers are the dialog's player field, not an independent trace.

**Unknown.** Whether Esc leaving player `+0x68` at 1 changes player behaviour. Complete indirect save timing after a slider move; VIDEO-093 traces the named later saves.

**Amended.** The row-selection retention clause is REFUTED in retracted.md: id 3 changes only dialog+0x6c, which dies on close. MENU-151 corrects that clause. MENU-149 and MENU-150 extend event/request coverage; VIDEO-093 bounds deferred registry saving. `MENU-634` answers the Unknown on player `+0x68` after Esc: title and time are posted on, and no arm that was read uses them.

### MENU-077

Base constructor `R0758` calls the panel constructor `R0759` (vtable `L03623`) and then the snap routine `R0707`: width `W' = ((W - 8) / 96) * 96 + 8`, height `H' = ((H - 104) / 64) * 64 + 104` with truncation toward zero, centred on the screen words `[L00618]` and `[L01259]`. At 640 by 480:

| dialog | argument rectangle | frame size | origin |
|---|---|---|---|
| Game Options | 560 by 480 | 488 by 424 | (76,28) |
| Sound Options | 540 by 420 | 488 by 360 | (76,60) |
| cutscene list (VIDEO-075) | 440 by 420 | 392 by 360 | (124,60) |

The painter `R0760` draws the frame from the nine-piece `interface/lm.256` sprite (DLG-PANEL-035) with an 8 px shadow band; the body is `(W' - 8)` by `(H' - 8)`, tiles are 96 by 64, and the background-bitmap argument is 0 in all three. The frame draws no title and no button: the title label, OK and Cancel are controls added by each builder at the coordinates in MENU-073 and MENU-075. Esc is handled by the base (`R0818`, message `0x446`), so every dialog of the base closes on Esc.

**Confidence.** **High** for the snap arithmetic, the painter and the Esc path; **Medium** for the 640 by 480 sizes, which assume the screen words hold 640 and 480 (other screen modes change the origin but not the snapped size).

**Unknown.** Which screen-mode values `[L00618]` and `[L01259]` take in the 800 by 600 and 1024 by 768 modes.

## Help panel keys, layout and colour, the F1 gate, the fps readout and the key remainder

The help panel is the Pause panel's class (`MENU-052`). Rectangles are panel-local pixels at the snapped 488x360 size; screen positions add the panel origin (76,60) at 640x480, (156,120) at 800x600 and (268,204) at 1024x768. Every fact is a static read of `rom.exe`, one image on both roots.

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-078 | In help, the arrow and page keys scroll the text only while the text control holds focus, which it does on opening; with the OK button focused they do nothing. Enter closes from either focus; no wheel route found. | High / Medium | ● active (amended) | [EXP-0465](../experiments/EXP-0465-keyboard-help-remainder/) |
| MENU-079 | Help's text control is 382x211 at (40,56) with 12 lines; its scroll bar is 24x211 at (422,56), positions 0..lines minus 12 (range argument lines minus 11); the OK button is 96x24 at (196,300); text is grey ramp entry 15 with a 1 px shadow. | High / Medium | ● active | [EXP-0465](../experiments/EXP-0465-keyboard-help-remainder/) |
| MENU-080 | The Drop Gold modal and the save and load chooser panels set bit 3 of `campaign+0x3dc` and so block F1; the chat entry and the spellbook popup were found to leave it at 1 (Medium), so F1 should open help over them. | High / Medium | ● active | [EXP-0465](../experiments/EXP-0465-keyboard-help-remainder/) |
| MENU-081 | The F12 readout is a 90x24 box at (width-120, 0) with `%3.1f fps` right-aligned at width-38 in font 1; the value is draw calls x 1000.0 over elapsed `timeGetTime` ms, recomputed above 1000 ms. | High / Medium | ● active (amended) | [EXP-0465](../experiments/EXP-0465-keyboard-help-remainder/), [EXP-0472](../experiments/EXP-0472-fps-readout/) |
| MENU-082 | The mapped ordinary map objects' own Backspace slots add no effect after the clear; Alt+Backspace and Alt+F12 take the system-key default and reach neither own shortcut arm. | High | ● active (amended) | [EXP-0465](../experiments/EXP-0465-keyboard-help-remainder/), [EXP-0476](../experiments/EXP-0476-backspace-descendants/) |
| MENU-083 | The map-view constructor initializes the rate to double 0.0; the draw path primes time on its first call and samples above 1000 ms even when F12 is hidden. | High / Medium | ● active | [EXP-0472](../experiments/EXP-0472-fps-readout/) |
| MENU-084 | F12 uses font1's installed `.16` glyphs and `.dat` advances from `graphics.res`; both complete nodes match between the measured EN/RU roots. | High | ● active | [EXP-0472](../experiments/EXP-0472-fps-readout/) |
| MENU-085 | F12 packs box and shadow from component 8 and ink from a 16-entry 17*i ramp using surface-derived channel shifts; RGB565 and RGB555 give conditional dark words 0x0841 and 0x0421. | High / Unknown | ● active | [EXP-0472](../experiments/EXP-0472-fps-readout/) |

### MENU-078

- Child order and flags: the panel's children are the text control, the scroll bar and the OK button, appended in that order by `R0385`. The text control's base constructor ORs flag `2` (tab stop) into `+0x18`, giving 3; the scroll bar constructor leaves 1; the OK button holds 1 and 2. The panel show routine `R0775` runs `vt+0x24(1)` and `vt+0x28(1)` on itself, then `R0787(1, 0)` (Tab forward), which selects the first child whose flags & 3 is 3: the text control. The OK button takes focus only after a Tab.
- Key route: the panel's own key routine `R0818` turns Esc into `0x446` and passes other keys to `R0717`: Tab moves focus (backward while the shift latch `L00670` is set), and the arrows follow the neighbour links `+0x48` (Up), `+0x4c` (Down), `+0x50` (Left), `+0x54` (Right). `R1234` links the body and the OK button, so Up from the button moves focus to the text control without scrolling; the other arrows do nothing.
- Scroll keys: the text control's own key routine `vt+0x6c` is `R1186`, which calls `R0731`. It acts only when `vt+0x20(4)` (the focus flag) is set; otherwise it defers to the base stub, which returns 0. Page Up (`0x21`), Page Down (`0x22`), Up (`0x26`) and Down (`0x28`) call `R0781`, `R0782`, `R0783` and `R0784`, post `0x46d` to the parent and return 1. End, Home, Left and Right (`0x23`, `0x24`, `0x25`, `0x27`) do nothing. The scroll bar's own key routine `R1187` acts only on Left and Right when its width exceeds its height, so it does nothing on the vertical help bar.
- Steps: the control starts with top line `+0x84` = 0 and current line `+0x88` = -1. The set-position routine `R0730` clamps to 0..(lines - visible) and stores the result in both fields, so after any scroll command they are equal. Up (`R0783`) does nothing while `+0x88` is 0 or below, so the first Up does nothing. Down sets position `+0x88` + 1, so the first Down sets position 0 and moves nothing visible. Page Up (`R0781`) sets top minus visible rows when `+0x88` equals `+0x84` and otherwise sets position `+0x84`, so the first Page Up (-1 against 0) resyncs to 0 and moves nothing. Page Down (`R0782`) sets top plus visible rows minus 1 (11 lines for 12 visible) unless `+0x88` already equals that value, in which case it sets top plus twice visible minus 1; with `+0x88` equal to `+0x84` after every command, the second branch cannot fire while 12 rows are visible. Positions run 0..lines minus 12 (range argument lines minus 11).
- Enter: the OK button's key routine `R0713` acts on Enter (`0xd`) when its parent is set and flag 1 is set; it needs no focus and posts `0x445`, which closes help. The dispatcher `R0390` offers a key to the focus child, then to every child until one returns nonzero, so Enter reaches the button from either focus.
- Mouse: the scroll bar class is `R1185` (vtable `L06344`); its `vt+0x54` `R1235` is the left-button-down handler, `vt+0x4c` `R1236` mouse move and `vt+0x58` `R1237` left-button-up. On a vertical bar (width below height) the press posts `0x469` (line up) within one bar width of the top, `0x46a` (line down) within the bar width minus 4 of the bottom, `0x46b` (page up) above the thumb and `0x46c` (page down) below it; a press on the thumb starts a drag. A drag posts `0x468` with position (range - 1) x (y - top - 0x18) / (height - 3 x (width - 4)), clamped. Left-button-up posts `0x473` and ends the drag. The text control's message routine `R1238` turns `0x468`..`0x46c` from control id `0xdf23` into set-position, line up, line down, page up and page down.
- Wheel: a plain 4-byte search of the file finds seven `0x20a` hits (file offsets in the raw-search listing): the library scroll-view class's message-map entry at `L06450` (a dword followed by three zero dwords; the class map `R1239` is referenced only by a vtable whose constructor has no caller); two instruction-operand coincidences (`L06451`, inside a store of 2 to `+0xa`, and `L06452`, inside a jump displacement); one data-section coincidence (`L06453`); one hit in resource data; and two library pushes of `0x20a` for `SendMessageA` at `L00212` and `L00213` in `R1240`, whose callers and reachability were not traced. The frame procedure `R0701` has no `0x20a` arm and forwards to the root only `0x101`, `0x200`..`0x206` and `0x400` (`MENU-082`); no game message map holds `0x20a`; `R0390` routes only `0x100`..`0x102`, `0x200`..`0x206` and `0x400`. `AI-KEY-125`'s "no wheel route" is narrowed to this population.

**Confidence.** High for the key arms, the focus gate, the Enter route and the scroll bar's message codes (each routine read whole). Medium for the initial focus (the Tab selection and the flag values are read; no run observed the focus), for the step sizes (instruction reads of the four step routines) and for the drag formula (arithmetic read from the listing). The wheel result is Medium: no route found over the game message maps, the frame procedure and the dispatcher's message set, with the two library send sites untraced.

**Unknown.** What a native run draws for the thumb before the first scroll command: the bar's position and range fields are 0 until the first set-position (`MENU-079`). Whether a window message outside the dispatcher's set reaches the scroll bar, and whether `R1240` is reachable from a game window.

**Amended.** By `MENU-606`: before the first scroll command the knob stands at the top, because the paint uses offset 0 for a range below 2.

### MENU-079

- Geometry: `R0361` adds the panel; `R1181` builds it. The text control rectangle is (40,56)-(422,267), 382x211, after `R1184` narrows the right edge by `0x1a` from 448 and adds the scroll bar `R1185(0xdf23, 422, 56, 446, 267)`, 24x211. The visible count `+0x8c` is height 211 divided by pitch 17: 12. The OK rectangle is computed at `L06454`..`L06455` as left W/2 - 0x30 = 196, top H - 0x3c = 300, right W/2 + 0x30 = 292, bottom H - 0x24 = 324 with W = 488 and H = 360: 96x24. On screen at 640x480 the OK button is (272,360)-(368,384) and the scroll bar (498,116)-(522,327); at 800x600 the OK button is (352,420)-(448,444); at 1024x768 it is (464,504)-(560,528).
- Scroll range and position: `R0730` calls the scroll bar's `R1241(position, lines - visible + 1)`, the only routine reached from the text control that sets the bar's range or position. Positions run 0..lines - visible. With the wrapped line counts of `TEXT-088` that is 0..23 for EN (35 lines) and 0..36 for RU (48 lines). The text control starts at top line 0. The scroll bar constructor zeroes its position `+0xc4` and range `+0xc8`; they change at the first set-position.
- Ink: the control is created with the colour pointer `[L06235]`. The cell's initial `.data` value is `L03668`; a plain 4-byte search finds 75 hits in code, every one a load form (`8b /r` or `a1`), and none is a store form (`89`, `a3`, `c7 05`); indirect writes are not excluded. `R0572`, called once by `R1242`, fills 16-entry ramps; `L03668` is grey with a step of 14 per channel, so entry 15 is 210, and `L03614` is white with a step of 17. The glyph body takes ramp entry 15 (`TEXT-079`, `MISSION-MSGLINE-056`), narrowed to the pixel format by the shifts at `L06281`..`L06282`.
- Shadow: `R0571` draws the shadow first at (x + 1, y + 1) with the font's own ramp, `L03613`, which holds 8 per channel in every entry, then the ink at (x, y). Justified lines (`R0765`) call it per word; other lines call it from `R0764`.

**Confidence.** High for the rectangles (constructor immediates and the snap arithmetic, `MENU-052`), the range formula and the shadow offset and ramp. Medium for the displayed colour: the ramp selection of entry 15 comes from `TEXT-079`, and the narrowed pixel value depends on the format words.

**Unknown.** Whether an indirect write replaces `[L06235]` after load. The pixel value a native run draws.

### MENU-080

- Opener: the inventory-grid routine `R1243` ORs 8 into the word and stores it (`L06456`..`L06457`, the store to offset 0x3dc) before adding the Drop Gold modal `campaign+0x10c` (class vtable `L01485`) to the root and showing it. Its close arm in `R0709` is a compare of the closing object with `campaign+0x10c` at `L06458`, with the bit-3 clear (AND with 0xf7) at `L03313`. The word is 9 while the modal is open, so the F1 case's compare (`MENU-051`) fails.
- Chat entry: `R1244`, called once from `L06459` in `R0819`, attaches `campaign+0x124` under the map view, shows it, and writes `campaign+0xc0` = 1. It stores nothing to `+0x3dc`, and the entry's close arm at `L06460`..`L06461` stores nothing to it. The word stays 1, so F1 opens help over the open entry.
- Spellbook popup: `R0383` (the object `campaign+0xec`) reads the word (a test of bit 1 at `L06462`, choosing the attach parent) and writes none; no store to the displacement `0x3dc` lies in `L06463`..`L06462` or `L06464`..`L06465`, and `R0709` has no compare on `+0xec`. The word stays 1, so F1 opens help over the popup.
- Chooser: the frame key handler posts `0x41a` for F2 and, for F3 while `+0x6bc` is 2, `0x418` (`L06466`, `L06467`). The frame cases for `0x41a` and `0x418` construct the panels `R1245` (the SAVE dialog constructor of `SAV-SAVELABEL-1016`) and `R1246`, over the modal panel base constructor `R0758`, and add them through `R0361`, which ORs 8 into the word. F1 in a chooser therefore reaches the frame case `0x434`, which ignores it.
- Not a common dialog: the image holds no `GetOpenFileNameA` or `GetSaveFileNameA` name and imports one comdlg32 function, `GetFileTitleA`. Census of the word: `EnumRefs disp:3dc`, about 56 store sites in about 33 routines; the store forms of the openers and closers named above are read.

**Confidence.** High for the Drop Gold bit and the chooser panels' use of the common opener (instructions named). Medium for the chat entry and the spellbook popup leaving the word unchanged: absence over the named routines and the displacement census, with indirect and register-indexed stores and bulk copies not excluded.

**Unknown.** Whether the chooser panels embed a native child window that takes F1 before the frame; the library `ID_HELP` entry (`0xE145`, `R1247`) has no path found from a game key. The main menu's own chooser is not read.

### MENU-081

- Geometry: `R0391` builds the map view through the base constructor with rectangle (0, 0, `[L00618]` - 0xa0, `[L01259]`) (`L06468`); its stored rectangle at `view+8`..`view+0x14` is (left, top, right, bottom). `[view+0x10]` is the right edge, so with left 0 it is the width, 480 at 640x480. The root `campaign+0xcc` is built with rectangle (0, 0, `[L00618]`, `[L01259]`) (`L06469`..`L06470`), so its left and top are 0 and screen and view coordinates agree.
- Box: `R0379` calls `R0718(right - 0x78, 0, right - 0x1e, 0x18, colour)`, a clipped solid fill of 16-bit pixels with arguments (x0, y0, x1, y1, colour): 90x24 from (width - 120, 0) to (width - 30, 24). The colour is the value 8 narrowed per channel by the format shifts at `L06281`..`L06282` and `L06471`.
- Text: `R1196` formats `%3.1f fps` with the double at `view+0xd0`; `R0571` draws it in font 1 `[L03615]` with the white ramp `L03614`, flag 1 and shadow offset 1, at x = right - 0x26 and y = top. Flag 1 of `R0767` right-aligns, so the text's right edge is at width - 38, 8 pixels inside the box's right edge, and its top is at y = 0 inside the 24-pixel box (font 1 is 15 pixels tall, `MENU-052`).
- Rate: after the screen draw `R0379` adds 1 to `view+0xc4` (`L06472`..`L06473`) on each call with the state word 1, before the F12 test. It reads `timeGetTime` (import `L00849`) and adds the difference from the previous reading `view+0xcc` to `view+0xc8` (`L06474`..`L06475`). When `view+0xc8` exceeds `0x3e8` (unsigned, `L06476`) it stores `view+0xc4` x 1000.0 (`L06477`) divided by `view+0xc8` at `view+0xd0`, reduces `view+0xc8` by 1000 and clears `view+0xc4`. The numerator is draw calls, the denominator elapsed milliseconds, the unit frames per second.
- Present: a set flag also calls `R0351` on a local rectangle built from the constants (360, 0, 450, 24) at `L06478`..`L06479`; they equal the box only at width 480. `R0351` clips to the screen words and drives DirectDraw surface calls (it tests a surface-lost result); it presents the rectangle.

**Confidence.** High for the arithmetic, the units, the box rectangle and the text position (immediates and the right-align flag read). Medium that `R0351` presents the rectangle (the first half of its body read) and for 480 as the width, which assumes `[L00618]` holds 640.

**Unknown.** The native active pixel format and displayed pixels. What is presented at widths other than 480, where the constant present rectangle no longer equals the box.

**Amended.** `MENU-083` reads the explicit constructor stores of double 0.0 and the first-call timer priming. Sampling precedes the F12 test; enabling it need not show the constructor value. `MENU-084` resolves font 1 to the installed `.16`/`.dat` pair. `MENU-085` reads mask-derived colour packing and conditional RGB565/RGB555 words; no native pixel was observed. `MENU-305` reads the present at other widths: the constant rectangle is presented unchanged, and at 800 and 1024 the frame routine shows the box through the damage rectangle `view+0xf4` or an overlay over it.

### MENU-082

- Clear caller: `R1149` (called once, from `R0099` at `L06480`) detaches the container's children, re-adds `campaign+0xd8`, `+0xdc`, `+0xe0` and `+0xe4` to the container `campaign+0xd4`, calls `R1197` on `view+0xa10` (`L06291`), adds the map view `campaign+0xd0` and the container to the root `campaign+0xcc`, and sets the word to 1 (`L06481`). The other caller is the message line's destructor `R1199` (`MENU-061`).
- Root children: the map view's own key routine `R0819` ends the Backspace arm at `L06248` with `EAX` = 0. The container's vtable `L06482` and its four children (`L01176`, `L01177`, `L00722`, `L06483`) each override `vt+0x48` with a routine that calls `R0390` first and then tests only message numbers from `0x402` up (and `0x200` in one), none of `0x100`..`0x102`. Their `vt+0x6c` is the stub `R1248` (returns 0), except `campaign+0xe0` (`R1249`), which acts only on Tab (`0x9`). The root's own `vt+0x6c` is the same stub. These mapped ordinary own slots add no Backspace effect after the clear. Population read: the root, the map view, the container and its four children; the descendants of those children were not read.
- Alt keys: the frame message map (read whole, `L06484`.., entries of six dwords) sends `WM_KEYDOWN` (`0x100`) to `R0231` and `WM_SYSKEYDOWN` (`0x104`) to `R0232`; it holds no entry for `WM_SYSCHAR` (`0x106`). The frame procedure `R0701` (read whole) forwards to the root only `0x101`, `0x200`..`0x206` and `0x400` (`L06485`..`L06486`); `0x100` reaches its tail unforwarded, because `R0231` forwards the key itself, and `0x104` and `0x105` take its default arm. `R0232` tests the Alt context bit, then handles `0x31`..`0x39`, `0x60`..`0x69`, `0x53` and `0x42`..`0x59`; Backspace (`0x08`) and F12 (`0x7b`) match none and reach only the MFC default `L01210`. The Backspace and F12 arms (`MENU-060`, `MENU-061`) sit behind `WM_KEYDOWN`, so Alt+Backspace and Alt+F12 reach neither. Population: the frame message map, `R0701`, `R0232` and the arms of `R0231`.

**Confidence.** High for the named ordinary own slots, clear callers and Alt-key population. This is an own-handler bound, not a global descendant result.

**Unknown.** Further later-session descendant effects, retained map-view lists, native hooks and the library system-key default (MENU-089).

**Amended.** MENU-086 identifies root focus immediately after map entry; MENU-087 and MENU-088 identify reachable chat and modal focus plus concrete descendant Backspace effects. The ordinary own-slot and Alt-band facts stand.

### MENU-083

The map-view constructor `R0391` explicitly clears the draw count
`view+0xc4`, elapsed milliseconds `+0xc8`, previous timestamp `+0xcc` and both
dwords of the double at `+0xd0/+0xd4`. The double therefore starts at positive
0.0, independent of allocation contents. `R0315` calls this constructor
and stores its return as `campaign+0xd0`.

The bounded sampling block of `R0379` increments the draw count, reads
`timeGetTime`, and replaces a zero previous timestamp with that reading before
subtracting it. The first call contributes zero elapsed time and one draw.
An unsigned `elapsed <= 1000` skips sampling. Above 1000 it stores
`draw_count * 1000.0 / elapsed_ms`, subtracts 1000 once and clears the count.
This block precedes the F12 flag test. The F12 toggle arm changes only the
flag, so it does not start or reset this sampling block.

Before the first sample, if no other path has changed the constructor state,
`%3.1f fps` formats the stored zero as `0.0 fps`. A readout enabled after
sampling can begin with the already sampled value.

**Confidence.** High for the explicit initialization and the named sampling
and toggle blocks. Raw stores, unsigned branch and block order discriminate
uninitialized memory, elapsed time since system zero, a `>=1000` threshold
and an F12-driven sample reset. Medium for that zero surviving an entire
startup: the constructor, its two own helpers, its caller slice and the map
entry body were read, not every called or indirect mutation path.

**Unknown.** The first visible rate in a native run and complete startup
mutation coverage. No native frame was observed.

### MENU-084

The readout's font pointer is loaded from `L03615`. Its constructor call
passes `graphics\font1\font1` and letter spacing 2 to the `.16` font class,
whose loader appends `.16` and `.dat` and stores them at font `+4` and `+8`.
The font draw slot selects `R0767`; its glyph-ramp slot selects
`R1250` and `R1251`.

Under the archive identity rule `RES-IDENT-034`, the installed resources are
`graphics.res::font1/font1.16` and `font1/font1.dat`. On both measured EN/RU
roots the glyph node contains 32932 bytes, 224 indexed glyphs and a 16x15
frame 0; the advance node contains 896 bytes, 224 dwords. Complete node hashes
are identical across roots, discriminating a per-edition font1 payload.
The proportional advance remains that of `SPR16A-FONT-018`. The ordinary
frame-table limit is retained in partially retracted `SPR16A-FONT-014`;
it establishes no global tail-unreachability claim.

**Confidence.** High for static font selection and installed metadata. The
constructor argument, store and draw load identify font1 independently of
its appearance; resource names and hashes corroborate that result.

**Unknown.** Native CWD/resource selection and indirect replacement of the
font pointer. Neither input root contains `update.lst`; the override
mechanism of `RES-MASK-035` is outside the measured resource selection.

### MENU-085

The F12 box packs the component value 8 per channel at draw time.
`R0572` constructs all 16 shadow-ramp entries with the same component
8 and ink-ramp entry `i` with component `17*i`, `i=0..15`.
`R0571` draws shadow first at (x+1,y+1), then ink at (x,y).
The glyph literal writer indexes the supplied ramp with four-bit samples;
full white is entry 15 rather than every literal pixel's value.

`R1242` obtains a 32-byte format structure from the surface, narrows
the masks at offsets `+0x10/+0x14/+0x18` to words, and derives each channel's
shift from its lowest set bit and span width from highest minus lowest plus
one. The channel identities are established by `TERR-LIGHT-124`.
For nonzero contiguous masks with widths at most 8, component `c` contributes
`(c >> (8-width)) << shift`; contributions are ORed and stored as 16-bit
words. The shifts truncate. Format setup rebuilds the ramps.

| Supplied R/G/B masks | Box and every shadow entry | Ink entry 15 |
|---|---|---|
| RGB565 `f800/07e0/001f` | `0x0841` | `0xffff` |
| RGB555 `7c00/03e0/001f` | `0x0421` | `0x7fff` |

**Confidence.** High for the static formula, ramp selection and conditional
words. Instruction-level mask queries, bit scans, shifts and ramp-index
loads distinguish a fixed packed colour, rounding and solid-white glyphs.
The examples are arithmetic derived from the read blocks with supplied
masks; no original instruction was executed for these measurements.

**Unknown.** The native returned masks and active layout, output pixels and
display conversion. Sparse, zero or wider channel masks are outside the
numeric examples. Packed words do not establish displayed brightness.

## Backspace descendants and focus

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-086 | Ordinary GUI keys go to focus, then children in insertion order, then the own slot; a zero focus return permits re-offer through the list, whose key walk has no visibility/enabled filter. | High | ✔ promoted (branch candidate) | [EXP-0476](../experiments/EXP-0476-backspace-descendants/) |
| MENU-087 | The opened chat's text child consumes Backspace with return 1, requests the current byte-string prefix of length minus one, trims a leading classified run and restores the last stored row when the result is empty. | High / Medium | ✔ promoted (branch candidate) | [EXP-0476](../experiments/EXP-0476-backspace-descendants/) |
| MENU-088 | The measured inventory-open route appends the grid to the map view; its gold modal takes root focus, and its edit's Backspace deletes before a positive caret or returns 0 at caret zero while still notifying its parent. | High | ✔ promoted (amended, partially retracted, branch candidate) | [EXP-0476](../experiments/EXP-0476-backspace-descendants/), [EXP-0477](../experiments/EXP-0477-inventory-gold/) |
| MENU-089 | The measured common-GUI signature has 96 tables and 42 keydown targets; global map-session Backspace effects remain Unknown beyond the mapped construction, handler and focus routes. | High / Unknown | ✔ promoted (branch candidate) | [EXP-0476](../experiments/EXP-0476-backspace-descendants/) |

### MENU-086

`R0390` for `0x100..0x102` calls `[this+0x38]` through `vt+0x48`,
then `R0642`, then the own keydown/up/char slots `+0x6c/+0x70/+0x74`.
It returns the first nonzero result. The child walk increments index from
zero; it does not exclude focus from the list or test visibility/enabled
flags for ordinary keys. Its capture/point gates apply to mouse messages.
Individual handlers can have their own flag gates.

`R1149` detaches the root and right-column lists, clears their
focus/saved-focus through `R1252`, then appends map view and column
to root and minimap, command, character, filler to column in that order.
Root focus is null immediately after this routine. `R0385` sets
the appended child's parent and does not set focus.

The common focus setter `R0777` toggles flag `4`, saves the immediate
parent's `+38` at `+44`, and stores itself at parent `+38`. Clearing restores
the saved pointer when it is still the current focus. It does not propagate
focus to ancestors. `R0787` tests child flags `1|2` to select focus;
these tests do not filter the key walk. Generic dialog open
`R0775` focuses the dialog and its first eligible child.

**Confidence.** High within these whole-body raw dispatcher, append,
clear and focus routines. The distinct branch predicates and focus stores
exclude reverse traversal, automatic ancestor focus and focus-child exclusion.

**Unknown.** A later arbitrary session's focus/list contents, retained
map-view children on re-entry, native hooks and translated character delivery.

### MENU-087

`R1244` appends campaign `+124` to the map view and opens chat.
`R1253` constructs and appends exactly one text child. Its flags
allow generic focus selection. `R1254` sets campaign `+c0` and
opens through `R0775`: map-view focus becomes chat, chat focus its
text child. The setter does not change root focus on this route.

The raw key switch of `R1255` maps `8` to `L06487`, calls
`R1256`, and returns `1`, including an already empty entry. The
routine replaces current string `+84` with its prefix of length minus one;
`R1257` clamps negative length to zero. It calls `R0799`,
which advances past leading bytes accepted by `R0800` and compacts
the retained suffix. If the current result is empty and row count `+78`
is positive, it restores the last array string at `+70`, removes that
array entry and repeats the trim. It does not submit chat text through
the Enter arm.

A child return of `1` stops GUI traversal before the map's own keydown.
The map's chat-open branch also forwards to the chat panel and returns
before the clear, if it is reached. The text char slot `R1258`
returns `0` for char `8`; no second deletion exists in that char handler.

**Confidence.** High for the constructors, pointer stores, native switch,
prefix/restore operations, returns and clear suppression. Medium for the
classifier's bit-8 locale path being whitespace. Therefore a universal
one-displayed-character deletion is not claimed.

**Unknown.** Native display, locale/classification state, and delivery of a
translated `WM_CHAR(8)` beyond the read GUI handler.

### MENU-088

The map-view dispatcher `R0333` calls `R0382` with its own
object. At `L06488` the latter appends inventory grid campaign `+e8` to
that map view. This measured route refutes the character-panel parent
clause of SESS-INPUT-037 and the nested-owner clause of MENU-COMBAT-017.
The grid's own keydown is the zero stub. Its dispatcher `R1259`
adds a `0x401` arm and uses the base keyboard route for `0x100`.
The popup campaign `+ec` also has a zero own keydown; `R0383`
attaches it to campaign `+f0` with screen bit `2`, or the map view otherwise.
These own-slot facts do not close arbitrary descendant mutations.

The gold-sentinel positive-purse branch of `R1243` sets screen bit
`8`, appends Drop Gold campaign `+10c` to root, and invokes its generic open.
It becomes root focus; first eligible child is edit `0x989685`, whose
constructor sets flags `1|2`. The full `R1222` builder appends
exactly edit, action button, cancel button and two labels in that order.

Generic edit keydown `R1260` requires focus flag `4`, a parent and
its own flag `1`; failure returns `0` before updating state. Admission
writes `timeGetTime` to `+78`. Its raw key-8 table target `L06489`
decrements positive caret `+70`, replaces text with `Left(newCaret) +
Right(length-newCaret-1)`,
redraws and returns `1`. It does not call the selection-range deletion
helper of the Delete arm. At caret zero it leaves text/caret unchanged
and returns `0`. Both admitted outcomes dispatch parent message `0x46d`
with edit id and zero. A zero return permits a later offer through the
child list. The Drop Gold own slot falls through to zero for Backspace;
its buttons answer Enter only and its labels use the zero stub.

The modal's screen bit independently defeats the map's exact word-equals-1
clear gate. Backspace does not select the modal's `0x445` action branch.
If generic edit char `8` is independently delivered and admitted, it
inserts nothing but updates time, redraws, notifies `0x46d` and returns `1`.

**Confidence.** High for the measured parent, constructor population,
focus stores, raw switch, deletion operands, gates and returns. The raw
string routines distinguish deletion before caret from selection deletion.

**Unknown.** Runtime offer multiplicity, native translated-character
delivery, and attachment/focus routes outside the measured ones.

**Amended.** MENU-091 (EXP-0477) partially retracts the explicit selection-reset
clause. The whole Backspace arm contains no `+68/+6c` store, and its timer
helper writes only `+78/+74`. The other bounded facts and grades stand.

**Amended.** By `MENU-321`: the edit is the first focused child on the first open only. A later open starts from the focus pointer the last use left and takes the next focusable child.

### MENU-089

The identical 1977344-byte lawful EN/RU images have SHA256
`942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`.
The owned Ghidra program digest matches them. Dry repair owns all 6204
distinct `.rdata` code-pointer targets, with zero remaining repairs.

A raw aligned scan of actual `.rdata`, `L06490..L06491`, selects
signature `+8=R0530`, `+c=R0531`, `+10=L06492`: 96 tables,
42 distinct own keydown targets, all 96 focus slots `+28=R0777`.
The bounded map/chat/Drop Gold study enumerates 15 complete selected
table surfaces and both chat's one-child and Drop Gold's five-child
builders. Other signature classes' relation to a live map is not established.

`disp:38` has 889 hits/367 owners/one orphan; `imm:38` has
1039 hits/312 owners/no orphan. Width-overlap and direct/table caller
sweeps are retained. The one orphan at `L06493` is in game-state context;
this does not classify the hundreds of other owners as GUI focus routes.
The full-file pointer scan finds the same 96 focus-setter table addresses
and no stored address for append, focus selection or focus cycling.
Computed/register pointers, bulk copies, native child windows and hooks
are outside what those searches exclude.

**Confidence.** High for this explicit signature/table and named-builder
population. Unknown for global live-session closure. A class with an
overridden signature, an arbitrary later mutation or an unclosed reachable
focus route can fit the same bytes.

**Unknown.** Further Backspace actions, including a zero-return effect
after the clear, across all possible map-session descendants. The frame can
append child id `0x10` through `R1261`; its full focus/lifetime route
is not closed. The alternate `+ec` parent and retained map-view list also
prevent a universal no-action result. Native hooks/message-pump behavior
and actual display remain unwitnessed.

## Inventory gold input and transaction

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-090 | The measured gold double-click opens on a positive client purse; every open sets edit text to 0, while the later selection resolver separately tests selection and current-actor ownership. | High | ✔ promoted (amended, branch candidate) | [EXP-0477](../experiments/EXP-0477-inventory-gold/) |
| MENU-091 | The measured generic edit handles caret and selection keys; its Backspace arm changes text and caret but contains no selection-endpoint store, and its admitted character route has no digit-only filter. | High | ✔ promoted (branch candidate) | [EXP-0477](../experiments/EXP-0477-inventory-gold/) |
| MENU-092 | Drop Gold action formats the edit text, parses through %f and converts the float to an integer without checking parse success; malformed, locale-dependent and out-of-range results remain Unknown. | High / Unknown | ✔ promoted (amended, partially retracted, branch candidate) | [EXP-0477](../experiments/EXP-0477-inventory-gold/) |
| MENU-093 | On the measured successful gold-selection path, modal action changes client object/purse state and queues 0x23; cancel bypasses that transaction, and a focused cancel button consumes Enter as cancel. | High / Unknown | ✔ promoted (branch candidate) | [EXP-0477](../experiments/EXP-0477-inventory-gold/) |
| MENU-094 | Server 0x23 independently requires a Player, first actor and positive affordable amount, debits Player+38 before Sack creation/merge, and ignores that wrapper's zero return; pickup credits Sack+3c to the looter's Player. | High / Unknown | ✔ promoted (branch candidate) | [EXP-0477](../experiments/EXP-0477-inventory-gold/) |
| MENU-095 | The named Player and Sack serializers persist current server gold at +38 and +3c; LOAD restores the same scalar sources later used by gold and pickup consumers, but native round-trip and queue-time SAVE results remain Unknown. | High / Unknown | ✔ promoted (amended, branch candidate) | [EXP-0477](../experiments/EXP-0477-inventory-gold/) |

### MENU-090

Inventory grid vtable `L06494+5c` selects `R1243`. It requires live
content, hit index other than `-1`, sentinel `word[item+6]==0xffff` and positive
client Player `+0c`. It sets screen bit `8`, attaches campaign `+10c` to root,
stores hit index in modal `+68`, opens it and clears campaign `+41c`.

`R1262` sets text to literal `0` on each open. Its edit setter
`R1263` replaces the CString at `+5c`; it contains no caret/selection
reset. The fresh constructor initializes `+68/+6c/+70=0`. MENU-086 and
MENU-088 supply the immediate-parent focus route. Selection/ownership gates
occur later in `R1264`, not in this opening body.

**Confidence.** High for the whole opening, setter and constructor bodies and
their raw slots. Separate predicates distinguish opening from final admission.

**Unknown.** Native reopening display and current caret/selection/focus state.

**Amended.** By `MENU-321`: caret and selection keep the values of the last use, and focus moves to the next focusable child; the native display stays Unknown.

### MENU-091

The raw `R1260` table binds Left/Right/Home/End/Backspace/Delete to
`L06495/L06496/L06497/L06498/L06489/L06499`. Admission requires
focus flag `4`, a parent and flag `1`. Left/Right move one byte within the
tested bounds; Home/End move to zero/length. The Shift-latch branches adjust
the selection endpoints. Without Shift those movement arms copy selection
start `+68` to end `+6c`; caret `+70` is a separate store.

The whole Backspace arm tests `+70!=0`, decrements it and replaces the string
with `Left(caret)+Right(length-caret-1)`; it contains no `+68/+6c` store.
The called `R1265` writes only time `+78` and flag `+74`. Delete first
calls selection deletion when `end-start>0`; otherwise it removes at the
caret. The character route `R1266 -> R1267` admits codes at
least `0x20`, replaces a positive selection and inserts a converted byte.
Neither complete body tests for digits. These are local handler statements,
not whole-image absence claims.

**Confidence.** High for the raw switch, whole local bodies and distinct
Backspace/Delete operations. The complete Backspace branch and timer helper
exclude their formerly stated explicit selection reset.

**Unknown.** Native translated-character delivery, byte/display character
correspondence, reopened state and effects outside these named bodies.

### MENU-092

The action's edit getter `R1268` obtains the CString pointer and calls
the formatter with that text as its format argument. `R1269` next
calls the scan wrapper `R1270` with literal `%f`, then loads its local
float and calls `_ftol` at `R0279`. It neither initializes that local float
before the scan nor tests the scan return before converting it.

For ordinary successfully parsed finite text whose integer conversion is in
range, the converted request reaches the grid resolver. The getter's format
operation means percent text is not a demonstrated literal copy. No clean
empty/non-number/percent/NaN/infinity/overflow rejection is established.

**Confidence.** High for argument order, literal identity, raw calls and the
missing local initialization/return branch. Unknown for failed and
environment-dependent conversion results; no native parser corpus was run.

**Amended.** By `MENU-391`: the clauses on a formatting getter are withdrawn; `R1604` is a plain string copy. The scan
results for malformed, exponent, percent, comma and out-of-range text are listed there; only the value after a text
without digits stays Unknown.

### MENU-093

`R1264` requires no campaign `+3cc` selection, an index below count
and equality between current actor owner pointer and active client Player.
It calls `R1271` through grid `+84`, then writes selected object,
index and source at campaign `+3cc/+3d0/+3d4` and refreshes the grid.
The refresh aliases grid `+84/+90` to actor
`+c8/+dc`, clears its cell-pointer array and clamps the actor scroll field
through `R1272`; it contains no source-quantity store.

For a matched gold sentinel with positive source quantity and no arithmetic
overflow, a request below the source quantity leaves the remainder and
creates a copied object with the request. A request at least the quantity
copies the old quantity and retains the sentinel with quantity zero. Zero
and negative requests have no rejection branch here. Fourteen distinct
small-integer substitutions are derived controls for these two branches.

The successful `0x445` body debits client Player `+0c` by selected `+10`,
queues `0x23` with active client Player ID and current map cell, clears
campaign `+3cc/+3d8=0` and `+3d0/+3d4=-1`, and deletes the cursor and
temporary selected object.
There is no null-result guard before its selected-quantity dereference.
`0x446` bypasses this body. A focused cancel button posts its own `0x446`
on Enter before the modal own-slot Enter alias for `0x445`; Tab uses common
focus traversal, reversed by the Shift latch. Generic close clears open
state, capture and focus and stores its result; the dialog dispatcher then
posts `0x44c` panel removal.

Grid move independently requests 1000 gold or the Shift-selected source
quantity and debits the client purse when its money cursor is built.

**Confidence.** High for the local predicates, pointer/scalar stores and
message convergence. Unknown for exceptional pointers, native transaction
reach and complete drag cancellation/refund chronology.

### MENU-094

The session opcode table binds `0x23` to `L06500`. It resolves packet
Player ID, obtains that Player's first actor, requires amount `>0` and
`<=Player+38`, then subtracts amount from `+38`. Independent column/row
distance tests allow `2`; a farther request uses the first actor's cell.
It calls `R0472(position,null,amount)` and ignores its return.

The wrapper creates a Sack with a fresh empty container when none exists,
or adds to existing Sack `+3c`; it recomputes Sack `+1c`. Registration refusal
deletes the new Sack and returns zero after the command's Player debit.
The local command arm contains no refund call on that return.

Pickup `R0448` credits positive Sack `+3c` to the looter's owner Player
through `R0449`, which writes Player `+38` and sends its new purse
value. It transfers Items and deletes the Sack. The selected client money
object and server Sack are different objects with different field layouts.

**Confidence.** High for the raw opcode table, complete command arm and named
wrapper/pickup bodies. These predicates exclude unconditional server debit
and selection of an arbitrary current client actor as the server's actor.

**Unknown.** Whole-runtime registration-refusal reach, external rollback,
client reconciliation and exceptional allocation/pointer paths.

### MENU-095

The four-byte archive primitives are established by SAV-PLAYER-028.
`R0415` writes current Player `+38` as a four-byte scalar through
`R1273` XOR `0x5c073f4d`; its LOAD arm reads into `+38` and applies
the same transform. `R1274` calls Token serialization, writes/reads
Sack `+3c` as four bytes and serializes its existing container at `+40`.
MENU-094's drop and pickup bodies consume those same server fields.

The modal's client Player `+0c`, temporary selected object's `+10` and queued
command amount are separate sources. The named server scalar operations
do not substitute the client preview value or reconstruct Sack gold from
an item count. This is a local serializer join, not a complete client
archive/call-graph absence claim.

**Confidence.** High for scalar source, width, symmetric transform and direct
consumer join. Unknown for native SAVE/LOAD/pickup continuation and for the
state a SAVE observes between client debit and command execution.

**Amended.** By `SAV-1951`: a SAVE between the client debit and command 0x23 does not run or write the command, so the file holds the whole server purse; the command runs in the continued game.

## Typed chat commands, the privilege byte and host-console input

Population: the `rom.exe` image (one image for the EN and RU installs), the chat opcode `0x91` arm of `R0061`, the typed-command parser `R0430` and its 24-literal block at `L13195`. All command words are ASCII bytes in the image, so EN and RU accept the same words. Instrument: `tools/ghidra` `DisasmFn`, `DisasmRange` and `EnumRefs`; listings in `experiments/EXP-0492-cheat-commands/evidence/listings/`. Nothing was run.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-099 | The chat line reaches one typed-command parser, `R0430`, through one call (`L13196`) taken when the first character is `#`; its chain tests 13 literals (12 commands) in a fixed order with a case-sensitive prefix match. | High | ✔ promoted (branch candidate, amended) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-100 | The parser's first test is `server+0x0c != 0`, which returns silently, so no `#` command, `#Chicken` included, acts on a map whose participant flag is set; the notice and privilege tests below come after it. | High / Medium | ✔ promoted (branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-101 | Nine arms of the 12 commands test the privilege byte through `R0444` (10 direct call sites, all in the parser); `#modify`, `#event` and `#Chicken` call no such test, so `#modify +knowledge` is not privilege-gated. | High | ✔ promoted (branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-102 | `#Chicken` is a prefix match that sets the sender's privilege byte to `0xff`, logs one line naming the Player and sends notice 5; it has no gate besides MENU-100. | High | ✔ promoted (branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-103 | The privilege byte `Player+0x68` is 0 from the constructor, 0xff after `#Chicken`, 0 after `#kill cheaters`, and is not written by `Player::Serialize`, so SAVE does not carry it and a LOAD restores 0 by the constructor (Medium). | High / Medium / Unknown | ✔ promoted (branch candidate, amended) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-104 | `#create [N ]<name>` credits N gold for the name `Gold` and otherwise adds a named item of count N to the hero's inventory, under the participant flag, the single-player flag, the privilege byte and a hero test. | High / Unknown | ✔ promoted (amended, branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/), [EXP-0816](../experiments/EXP-0816-last-unknowns-1/EXP-0816.md) |
| MENU-105 | `#modify <self\|army>` has four arms with no privilege test: `+god` (self or whole army), `+spell <id>` and `+spells` (self only) and `+knowledge` (either); each ends in notice 7. | High | ✔ promoted (branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-106 | `#summon [hero ]<name>` spawns N creatures or one hero by type name at the caller's hero, under the privilege byte, owned by the caller. | High / Unknown | ✔ promoted (branch candidate, amended) | [EXP-0492](../experiments/EXP-0492-cheat-commands/), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md), [EXP-0816](../experiments/EXP-0816-last-unknowns-1/EXP-0816.md) |
| MENU-107 | The four kill commands require the privilege byte and set every actor of the target Players to a health word of `0xffce` (death on the next tick is Medium); `#kill cheaters` also clears the targets' privilege byte and sends no notice. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-108 | `#pickup all` moves every Sack on the server's list into the caller's hero through the ordinary pickup routine, crediting its gold and inventory, under the privilege byte. | High | ✔ promoted (branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-109 | `#show map`, `#hide map` and `#victory` send opcode `0xaa` with selector 1, 0 and 2 to the caller; the client reveals the whole map and sets a runtime flag, clears the flag, or runs the mission-win arm; no server state is written. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-110 | `#event <n>` has no privilege test and sends packet `0xb6` with n to the caller, which opens the mission event text panel n; it sends no notice. | High / Unknown | ✔ promoted (branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-111 | Three broadcast notices (`0x92` subtypes 5, 6 and 7) tell every client that a Player became a cheater, used a command ineffectively, or used a command successfully. | High | ✔ promoted (amended, branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-112 | The phase-3 host console panel accepts two further `#` commands with no privilege test: `disconnect <id>` and `curse <id>`. | High / Unknown | ✔ promoted (branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-113 | Outside the parser and the Alt console, no further cheat-like key or text input was found in four bounded populations; 28 command-line switch literals are named and only `-trace` was read. | Medium / Unknown | ✔ promoted (branch candidate) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |
| MENU-114 | Each command's state change reaches the SAV only through the ordinary records it edits; the three non-saved effects are the privilege byte, the map reveal flag and the `+knowledge` Diary resend. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0492](../experiments/EXP-0492-cheat-commands/) |

### MENU-099

The chat producer `R2123(text, recipient)` builds a record with `+9 = 0x91` and the text at `+0xf`; it is called by the Enter handler `R2124` and by the frame handler `R0709`. The server arm `L09396` of `R0061` formats `"%d|%s: %s"` for display and, when the first character is `#` (`L13197`), calls `R0430(msg, Player)` at `L13196`. That is the only caller of `R0430` (`rom-enum.txt`, `callto:R0430`: 1 hit).

The parser tests each literal with `CString::Find` (`R0996`, which calls `strstr`) and takes a match only at index 0, so every test is a case-sensitive prefix test: `#Chicken123` matches `#Chicken`. The chain order, by address of the test: `#create ` `L13198`, `#modify ` `L13199`, `#summon ` `L13200`, `#killall` `L13201` or `#kill all` `L13202`, `#kill cheaters` `L13203`, `#kill ` `L13204`, `#pickup all` `L13205`, `#show map` `L13206`, `#hide map` `L13207`, `#victory` `L13208`, `#event ` `L13209`, and `#Chicken` `L13210` as the last test. An earlier test shadows a later one, so `#kill cheaters` must precede `#kill `, which it does.

The literal block at `L13195` holds 24 strings: the 13 command literals above (12 commands: `#killall` and `#kill all` share one arm), the argument words `Gold`, `self`, `army`, `+god`, `+spell `, `+spells`, `+knowledge`, `hero`, the log strings `All sacks picked up`, ` enable cheating.` and `Player `. The 89 call sites of `R0996` in 30 owner routines are enumerated in `rom-enum.txt` (`callto:R0996`, 0 in orphan code). Their classification from string operands, as CSV, INI, registry or dialogue-script parsers rather than chat input, is a lane note not in the committed evidence (Medium).

**Confidence.** High: the parser is read whole and the literal block is dumped (`rom-tables.txt`). Medium for the classification of the other 29 owners of `R0996`.

**Unknown.** Whether another code path posts a `0x91` record that begins with `#` without the producer above: the opcode `0x91` senders enumerated here are the chat producer and the console reply `R0443`, which writes `+7 = 0` (`AI-398`). The `:` arm of the same chat arm (`L13211` to `L13212`, `rom-chat-arm.txt`) relays by team bit or plainly and parses nothing.

**Amended.** `SESS-349`: the ":" arm sends to the players toward whom the sender's relation byte has bit 2, and only while `[L00004]` is not 0; a line with a receiver number goes to two players.

### MENU-100

`R0430` is a server method. Its first instruction sequence tests `[this+0xc]` and returns when it is nonzero. `server+0x0c` is "more than one participant": `L02087` stores `(map+0xd4 > 1)`, and the server constructor stores `arg0 < 2`. The single-player flag `server+0x14c` is recomputed as `(+0x0c == 0)` by its two writers (`SHOP-ENTRY-016`). `#create` additionally tests `server+0x14c`.

A map whose participant count `map+0xd4` exceeds 1 therefore ignores every typed command, `#Chicken` included. The lane read `map+0xd4` as 1 on all 56 embedded campaign maps and as 4, 8, 12 or 16 on 15 of 16 loose maps; that census is a lane note and is not in the committed evidence.

**Confidence.** High for the gate and the stores. Medium for which shipped maps pass it, because the per-map values are not committed.

**Unknown.** Whether a map can be played with `map+0xd4 > 1` in a session whose server constructor argument is below 2.

### MENU-101

`R0444` is the test `Player+0x68 > 0x32` (unsigned byte). `EnumRefs callto:R0444` (direct calls; `rom-enum.txt`: 10 hits, 1 owner, 0 in orphan code) finds exactly 10 call sites, all inside `R0430`; an inline `+0x68 > 0x32` test is excluded only through the `disp:68` census (`MENU-103` bounds it): `L13213` (`#create`), `L13214` (`#summon`), `L13215` (`#killall` and `#kill all`), `L13216` (`#kill cheaters`, the sender), `L13217` (`#kill cheaters`, each other Player in its loop) and `L13218` (`#kill <name>`), `L13219` (`#pickup all`), `L13220` (`#show map`), `L13221` (`#hide map`) and `L13222` (`#victory`). A refused command sends notice 6 (MENU-111).

`#modify` (every arm), `#event` and `#Chicken` have no call to it. The `#modify +knowledge` arm re-sends the Diary; it tests the separate threshold `Player+0x68 > 10` (`R2125`, sole caller `L13223` in `L08064`) only to choose the count it sends: `0xffff` for every nibble when the byte exceeds 10, the Player's real counts otherwise (`UNIT-147`, `SAV-845`). This answers the `UNIT-147` Unknown on whether `#modify +knowledge` is gated: it is not.

**Confidence.** High: the 10 sites come from the call enumeration and each arm is read whole.

### MENU-102

After the earlier tests fail, `L13210` tests the line against `#Chicken` (`L02012`). A match does three things and has no other gate: it formats `"Player <name> enable cheating."` and posts it as a frame message (`R1347`), stores `0xff` in `Player+0x68` through `L13224` calling `R0445`, and sends notice 5 (MENU-111). Since the test is a prefix match, any line that begins with `#Chicken` qualifies.

**Confidence.** High; this replaces the Medium prefix-versus-whole-line statement of `AI-378`.

### MENU-103

`Player+0x68` is a byte. Byte-width accesses in the image: the constructor store `L02014` (value 0, `R0201`, vtable `L07944`), the test at `L13225`, the setter at `L13226`, the `>10` test at `L13227` and the console test at `L02001`. The setter `R0445` has two call sites, both in the parser: `0xff` at `L13224` and `0` at `L02013` for each other Player whose byte exceeds `0x32` (MENU-107).

`Player::Serialize` (`R0415`) reads and writes no `+0x68` (`rom-player.txt`). A Player rebuilt from the archive is made by the class factory `R0203`, which calls the constructor, so after LOAD the byte is 0 by that route.

Bounds. "Byte-width accesses" means the `disp:68` enumeration (`[reg+0x68]` operand form, `rom-enum-disp.txt`: 750 hits, 325 owners) plus the call enumeration of the setter; it excludes other operand forms, address-of forms and bulk copies. "Reads and writes no `+0x68`" is true of the body of `R0415`; its base call `R0530` and the callees that take the archive were not read. Wider-width stores at displacement `0x68` belong to many classes; those sampled are other objects and the classification of all of them is partial.

Lifetime across mission entry, mission end and the town: the Player object persists in memory across the campaign path (`PARTY-PERSIST-014`, `-028`), which suggests the byte survives them in one process, but the five other constructor callers (`L13228`, `L13229`, `L13230`, `L13231`, `L13232`) were not read for a mission-entry rebuild. Whether the town has a chat entry is Unknown: the construction site of the chat edit control was not read.

**Confidence.** High for the constructor value, the two writers and the absence from `Player::Serialize`. Medium for the LOAD value, because the other archive-side writers of the byte are classified only by sampling. Unknown for survival across mission entry, mission end and town entry within one process.

**Amended.** Survival inside one process is read in `SESS-235`: the Player object and its `+0x68` stay through mission end, town and the next mission start (Medium), when `+0x28` is 0 and the name is not `Self`.

### MENU-104

The arm tests, in order: `server+0x0c == 0` (MENU-100), `[L00285]+0x14c != 0`, the privilege byte (refusal: notice 6), and, when the hero actor's byte `[Player+0x34]+0x13c` is above 0, sends notice 6 and returns (`L13233` to `L13234`). The count is the token before the first space: `L13235` parses it with `atoi`; a positive value is the count and the rest of the line is the name, otherwise the count is 1 and the whole text is the name.

For the name `Gold` the arm calls `R0449(Player, count, 0)`, which adds to `Player+0x38` and sends opcode `0x67` with the new balance, then notice 7. For any other name it calls the item factory `R0947(L02110, name)`; a null result, or a failure of the validity test `L09852`, gives notice 6. Success stores the count at `item+0x42`, adds the item to the hero's inventory (`Player+0x34`, container `+0x7c`, `R0929`), runs `R0451`, projects the actor with `R0059` mask `-1` and sends notice 7.

**Confidence.** High for the gates, the count syntax and the gold arm. Unknown for the item-name grammar of `R0947`: its families go through sub-databases at `L04589`, `L04593`, `L04591` and `L04587`, and the name set it accepts was not decoded.

**Amended.** EXP-0601 reads `R0947` whole (`MENU-CREATELINE-159`): it tries `L04589` with `R0971`, `L04593` with `R0969`, the name without a ` Shield` suffix in `L04591` with `R0970`, then the `L04587` rows from the last down to index 1 with `R0972`; row 0 is never compared. This narrows the Unknown to the names those tables hold; the accepted name set stays undecoded, and the other grades stand.

**Amended.** EXP-0816. High. Names are compared byte by byte (`R0750`, `R0751`): case, underscore and blank all count. Weapons, armours and shields (`R0666`) and magic items (`R0947`) are each searched from the last row down to row 1, and the first equal one wins. Blanks before the name are cut (`R0799`), blanks after it are not and spoil the match. In both languages no name stands twice in one table, not even once case and underscore are folded.

### MENU-105

`#modify ` is followed by `self` or `army` and then one of the `+` words, tested in this order: `+god`, `+spell `, `+spells`, `+knowledge`. The arms:

- `+god`: `R1562` on the hero (`self`) or on every actor of `[Player+0x20]` (`army`). It writes the six modifier protection words and six damage-kind bytes to 100 and recomputes (`HERO-MODDK-161`), then projects with mask `0xbf7fff7f`.
- `+spell <id>`: `self` only; needs the hero's spellbook `actor+0x140` and `0 < id < size(L05046)`. It builds `Spell(id)` (`R0463`) and inserts it (`R0464`). An out-of-range id still projects and sends notice 7.
- `+spells`: inserts ids 1 to 28.
- `+knowledge`: `L08064` re-sends the Diary (MENU-101, MENU-114); `self` and `army` behave alike.

None tests the privilege byte; each ends with notice 7.

**Confidence.** High for the arms as read whole. The 28 of `+spells` is the loop bound read from the code, not the shipped spell count.

### MENU-106

After the privilege test and a non-null `Player+0x34`, `#summon ` takes an optional `hero ` word. With `hero` the count is forced to 1 and the hero flag is set. Otherwise the token before the first space is the count as in MENU-104. The arm loops `R0066(server, &name, actor, heroflag)`, which tries `R0501(name)` and, when the type word is 0, falls back to `R0497(name, flag, 0)`. The owner is the owner of the actor passed in, which is the caller's hero.

**Confidence.** High for the gates and the loop. Unknown for the accepted name set and for the placement cell of each spawn: `R0501` and `R0497` were not read.

**Amended.** EXP-0815. The words are read in the order count, hero, name (`UNIT-282`): with "hero" the count is always 1. A bare `#summon hero` most likely ends the program (`UNIT-741`).

**Amended.** EXP-0816. The search of the name is closed, High; the cell of each spawn is not part of it (`UNIT-698`). The compare is that of `MENU-104`: exact, no folding, only blanks in front are cut.

- **Creature** (`R0184`). Rows of Units 26, 27, then 63 upward; the first equal one wins. All 56 named creatures stand there.
- **Hero** (`R0656`). The word `hero` must stand first, in small letters. Rows of Humans from 1 upward; the first equal one wins. The name given ends at its first `.`; what follows is a mark or a number. A name that begins with `Hero` goes another way.
- **Data.** In both languages no name stands twice in either table, also not once case and underscore are folded, and none is in both. Most names of Humans hold an underscore, so one typed with a blank finds nothing.
- **Bare `#summon hero`.** The empty name skips the creature search (`R0185`). Row 2 of Humans has no name either and is the first that matches. What then happens: `UNIT-741`.

### MENU-107

All four arms test the privilege byte first (MENU-101). The kill is the helper `L06591`, which writes the health word `+0x94 = 0xffce` (-50) on every actor of `[Player+0x20]`, which is a health at or below the death threshold of the tick routine; the death arm was not read here, so "dies on the next tick" is Medium. Whether `#killall` includes the caller is Unknown: the matrix test on `[caller][caller]` bit 0 does not exclude it.

- `#killall` and `#kill all` (prefix match, so `#killall` also takes any suffix): every Player whose relation bit 0 toward the caller is set in the matrix `[L00004]+0xa9c4 + 0x32*P.id + caller.id`; then notice 7.
- `#kill cheaters`: every other Player whose privilege byte exceeds `0x32` has the byte set to 0 (`L02013`) and its actors killed. No notice.
- `#kill <name>`: the Player found by name through `L13236` (`R2126`, `R1387`, `R0751`); its actors are killed; notice 7.

The name compare `R0751` is a byte compare (a multibyte-aware compare when the locale flag `[L03507]` is set); it is not a case-insensitive compare, in contrast to `R0911` (`_stricmp`).

**Confidence.** High for the arms and the helper. Medium for the name compare being case-sensitive: the locale-flag branch (lead-byte table `L13237`) was read only to its first lines.

**Amended.** By `TEXT-242`: the locale branch of `R0751` is read whole. It pairs a lead byte with the next byte and folds no case, so the name comparison is case-sensitive in both branches.

### MENU-108

After the privilege test and a non-null `Player+0x34`, the arm walks every Sack in the list at `[server+0x14]+8`. Per Sack it removes it from the grid (`R0447`) and from the list (`L02016`) and calls `R0448` with the caller's hero. That is the ordinary pickup (`MENU-094`): credit `Sack+0x3c` gold through `R0449`, pour the container into the hero's inventory (`R0450`), destroy the Sack and project with mask `0xa08000`. Then notice 7 and the frame log line `All sacks picked up`.

**Confidence.** High for the arm and the pickup routine.

### MENU-109

All three arms test the privilege byte, then send opcode `0xaa` through the session with the caller as addressee and the selector at `+0xa`: 1 for `#show map`, 0 for `#hide map`, 2 for `#victory`. The first two also send notice 7; `#victory` sends none. No server state is written.

The client arm is `L10592` (byte table `L02523`, dword table `L02524`, `rom-tables.txt`):

- Selector 0 stores `[L01661] = 0`.
- Selector 1 stores `[L01661] = 1` and ORs `0xc000` into every word of the view's map array (`[view+0x80]`, data at `+0xc`, width `+4`, height `+8`). The flag freezes the periodic fog clear (`TERR-FOG-085`) and forces the enemy-card level to 7 (`UNIT-146`).
- Selector 2 posts frame message `0x430`, the win arm that packet `0xb5` also reaches: it sets `campaign+0x3bc = 1` and either posts `0x41d` (side missions) or builds the Victory and Continue panel.

**Confidence.** High for the sends and the three client arms. Medium for the effect of `0x430` on any SAV-carried flag: the arm was read to `campaign+0x3bc` only.

**Amended.** The effect of `0x430` on the saved latch is read in `SAV-1825`: none.

### MENU-110

`#event ` takes the rest of the line as a number n and calls `R0188(mgr, Player, n, 0)`, which sends packet `0xb6` (client message `0x433`, event text n; `DLG-PATH-002`) to the sender. There is no privilege test, no notice and no check that n names an event of the loaded map.

**Confidence.** High for the send. Unknown for the display of an n without text, which depends on the client panel.

### MENU-111

`R1343(code, playerword, 0)` calls `R0623(0x92, code, playerword, 0)`: a broadcast record with subtype = code and the Player index at `+0xe`. The client arm in `R0509` (jump table `L13238`) formats a three-part line from the string table entries 221 to 226:

- Subtype 5 (entries 221, 222): the Player has decided to become a cheater. Sent by `#Chicken`.
- Subtype 6 (223, 224): the Player used cheats ineffectively. Sent by a refused privilege test and by a failed `#create`.
- Subtype 7 (225, 226): the Player used cheats successfully. Sent by the arms that end in notice 7.

**Confidence.** High for the send sites and the subtype arms.

**Amended.** By `UNIT-721`: after `#kill <name>` notice 7 carries the number of the killed Player, not of the Player who typed the command.

### MENU-112

`R2127` is a key handler of the class built by `R2128`, constructed by `R0099` at `L13239` only when `campaign+0x6bc == 3`, the phase-3 host console panel. On Enter, text that begins with `#` is lowercased (`R0723`) and passed to `R2129`; other text is sent as an ordinary `0x91` chat record to `L00522`.

- `disconnect <id>`: finds the connection by id (`L08057`) and the Player (`L00171`), then `L12801` disconnects the client.
- `curse <id>`: for a Player with a hero, sets, on the hero actor reached through `Player+0x34`, `+0x130 = 0` (total experience), the stat words `+0x84`, `+0x86` and `+0x88` to 10 and `+0x8a` to 1, runs `vt+0x50`, projects with `R0059(hero, 0, -1)` and `L12802(mgr, Player)`.

There is no privilege test. These commands act on remote Players in a multiplayer host session and are lowercase only, because the lowercasing precedes the compare.

**Confidence.** High for the dispatch, the two literals and the `curse` stores. Unknown for what `L12801` and `L12802` do beyond their names and for the meaning of the four stat words (`HERO-STAT-001` names the offsets).

### MENU-113

Searched: (a) the 24-literal command block and the 89 `R0996` call sites; (b) the command-line switch strings in `.data` and `.rdata`; (c) the mission key table (`AI-KEY-125`, `keyboard.tsv`) and the Alt console; (d) the two `#` consumers MENU-099 and MENU-112. Found no further typed command or cheat key.

The 28 switch literals are `-saveonserver`, `-internetserver`, `-aslfile`, `-startserver`, `-window`, `-safevideo`, `-detail0`, `-detail1`, `-detail2`, `-noanimation`, `-noshadows`, `-nodynamiclighting`, `-trace`, `-nomusic`, `-protocol0` to `-protocol4`, `-protocol`, `-serverid`, `-name`, `-mage`, `-female`, `-waitforever`, `-emulation`, `-systemmemory`, `-map"`, `-session"` and `-ip"`. `-trace` is read at `L06538` into `[L04662]` and gates 22 diagnostic message-line posts (`MISSION-MSGPOST-058`). The effects of the others were not read.

**Confidence.** Medium: a bounded string and key search, not a read of every input route.

**Unknown.** The effects of the 27 other switches; registry and INI values that unlock behaviour; any input handled by data (a script command) rather than code.

### MENU-114

By command, what SAV carries (`SAV-1172`, `HERO-MODDK-161`, `SAV-PLAYER-028`):

- `#create` gold and items, `#pickup all`, `#summon`, kills, `#modify +spell` and `+spells`: ordinary saved state (`Player+0x38`, inventory, actors, Spellbook).
- `#modify +god`: the modifier damage-kind bytes the actor archive carries.
- `#modify +knowledge`: the Diary counts are unchanged and saved as before; the effect is a client table resend only.
- `#show map` and `#hide map`: `[L01661]` is a global outside the SAV; the revealed map words are client state.
- `#victory`: writes none of the SAV-carried state itself. The `Player+0x3c` win latch is written by the reporter `R0132` (`SAV-FLAG-027`); the effect of the `0x430` arm on it was not read.
- `#event`, the notices and `#Chicken`: no SAV state.

A LOAD restores the saved records and, by the constructor route, leaves the privilege byte at 0 (MENU-103, Medium: the other archive-side writers were sampled), so a cheat effect that lives in a saved record survives SAVE and LOAD while the privilege to repeat it does not.

**Confidence.** High for the serializer joins named. Medium for the three non-saved effects, which rest on the absence of a store in the serializers read. Unknown for the win latch.

**Amended.** The win latch is read in `SAV-1825`: the `0x430` arm does not touch `Player+0x3c`, so a SAVE after `#victory` holds the earlier value.

## Repeated push buttons, sliders and lists

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-115 | Selected menu and dialogue buttons share a procedural painter; the menu highlights an enabled hovered or focused label, while the dialogue pager supplies different color ramps. | High / Medium | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-116 | The selected menu button keeps the generic down latch but overrides release, key and character slots: inside release, Enter and the caption accelerator send `0x47a` with the command field; the key slot declines every key. | High | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-117 | The selected slider and scroll bar painter uses scrlbars.256 with orientation-specific endcaps and fixed 24x24 thumb art. | High / Medium | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-118 | The selected horizontal slider maps 0..N to a 16-pixel knob hit rectangle; track press and drag map pointer x, while endcaps and focused arrows step by max(trunc(N/16),1). | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-119 | The selected vertical bar has fixed thumb art, position travel over N-1 and separate line, page and drag requests to its parent. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-120 | The selected shared list keeps its selected row visible and binds the bar position to that selected index; four navigation keys act with focus. | High / Medium | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-121 | SAVE/LOAD, Sound Options and the cutscene chooser construct the same in-image list and scroll bar classes through two list constructors. | High / Medium | ✔ promoted (amended, branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-122 | The selected SAVE/LOAD builder appends saved title bytes to the shared list, whose virtual row painter reaches font1 and its byte converter. | High | ✔ promoted (amended, branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |

### MENU-115

The menu wrapper `R1167` calls generic constructor `R0700`
and installs table `L13371`. Its paint slot `+2c` (`R2135`) and
move slot `+4c` (`R2136`) only forward to generic painter
`R0768` and move body `R0771` of button table `L03644`; its
up, key and character slots are overridden (MENU-116).
Painter `R0768` reads color argument `+64`,
hover `+68`, pressed latch `+6c`, font `+60` and enabled/focus flags.

The measured mission menu passes color argument zero. With that argument,
an enabled hover or focus selects cell `L13372`; otherwise it selects
`L06235`. Their initial pointers are `L03616` and `L03668`. Existing
color measurements identify gold RGB `(185,159,73)` and grey `(210,210,210)`.
The dialogue pager's nonzero argument selects gold idle and brown hover
RGB `(150,90,0)` instead. DLG-BUTTON-039 and DIALOGUE-065 supply its prior
pixel controls. Focus has no separate outline in this selected painter.

The painter repaints its parent and draws no button sprite or interior
fill. The bevel uses lines and points, light RGB `(41,69,63)` and dark
`(7,12,9)`. A pressed latch while the pointer is inside swaps the bevel and
changes the label shadow offset from 2 to 4. The label anchor stays fixed.
For half-open rectangle `(L,T,R,B)`, it is
`(L+trunc((R-1-L)/2)+1,T+trunc((B-1-T)/2))`, anchor flags 10. Disabled
presentation requests level-3 remapping after painting. MENU-ART-014
supplies the menu's 30-pixel row geometry.

**Confidence.** High for the selected branch instructions, table binding,
bevel requests and anchor. Medium for initial pointer cells interpreted as
native label colors; the fresh probe does not observe their runtime values.

**Unknown.** Arbitrary later cell replacement, native format and pixels,
hover/focus delivery and controls with a different table or color argument.

### MENU-116

Menu table `L13371` binds down `+54` to `R2137`, up `+58` to
`R2138`, key `+6c` to `R2139` and character `+74` to
`R1852`. Generic table `L03644` binds the same slots to
`R0778`, `R0779`, `R0713` and `R0780`.

- Down: `R2137` only forwards to generic `R0778`. With a
  parent `+30` and enabled flag 1, and no latch, it sets latch `+6c`,
  requests capture and repaints. Down sends no activation message.
- Up: `R2138` builds the half-open screen rectangle. With latch `+6c`
  set it clears the latch, restores capture and returns 1; release inside
  then sends message `0x47a` with command field `+70` as its first
  argument, through `R1989` and `R1990`. Without a latch it
  returns 0. Unlike generic `R0779`, this body reads neither parent
  `+30` nor the enabled flag.
- Character: `R1852` requires parent `+30` and enabled flag 1. It
  converts the byte with `R1517`, then lowercases it with
  `R1173`. Byte 13 or a match with accelerator `+74` sends `0x47a`
  with `+70` and returns 1. MENU-KEY-013 defines the first unescaped `~`
  marker that sets `+74`.
- Key: `R2139` returns 0 without reading the key. Enter therefore
  acts only through the character slot; the generic key route of
  MENU-086 and MENU-093 does not apply to this subclass.

The generic handlers send command field `+70` itself as the message, with
zero arguments. The menu handlers send `0x47a` and carry `+70` as an
argument. MISSION-VICTORY-030 reads one parent handler of `0x47a`; the
mission menu's own handler of it is not read here. The release-inside test
uses the same rectangle helper `L03643` as DIALOGUE-045's generic
release. Space has no arm in either menu body.

**Confidence.** High for the table targets and the five complete local
bodies; the release-inside test excludes activation on down or on outside
release.

**Unknown.** Native delivery of Enter as a character, character dispatch
order among sibling controls, capture replacement, disable or deletion
between down and up, and the mission menu's handling of `0x47a`.

### MENU-117

Constructor `R1185` installs table `L06344`; painter is
`R2140`. The interface loader constructs `scrlbars.256` and stores
it at `L13373` at `L13374`. MENU-129 measures every frame as 24x24.

For width less than height, frame selectors are top 18, track 19, bottom
20 and thumb 22; endcap state fields `+64/+68` select 21/23 instead. For
the horizontal arm they are left 0, track 7, right 8 and knob 10, with
state variants 3/11. Mouse move writes endcap states from pointer
membership: these variants are not established as press-only art.
Each part requests sprite shadow slot `+1c` at offset `(4,4)`, mode 4,
then body slot `+18`, mode 0. Disabled painting requests level-3 remapping.

**Confidence.** High for the loader binding, frame selectors and fixed
thumb frame. Medium for composition under supplied geometry; the final
native shadow/remap pixels are unobserved.

**Unknown.** Native shading, arbitrary geometry and additional classes.

### MENU-118

For width `W`, height `H`, left `L`, maximum `N` at `+c8` and position `p`,
`R2141` computes hit-left
`K=L+H-4+trunc(p*(W-2H-4)/N)` for nonzero `N`, otherwise `L+H-4`.
Hit rectangle is `(K,T,K+16,B)`. The 24x24 knob body is requested at
`(K+1,T)` and its shadow at `(K+5,T+4)`.

`R2142` maps x to
`clamp(trunc(N*(x-L-H-2)/(W-2H-4)),0,N)`.
Horizontal down `R1235` steps endcaps by `max(trunc(N/16),1)`.
Track down maps x directly, recomputes the knob hit rectangle and arms
drag if the point is inside that new rectangle. Drag move
`R1236` maps x and posts `0x46d` with the position. Release
`R1237` posts `0x473`, releases capture and clears drag.

Focused `R1187` handles Left/Right only when `W>H`, using the same
step and clamps. Game-speed `N=8` therefore steps one level. Volume
position units follow the same formula; MENU-076 supplies their separate
quadratic attenuation conversion. Initializer R0658 receives the
configuration at L03126 through L03127 and stores all three maxima
as 5000 and attenuations as -700 at L13375..L13376. Their default
arrow/endcap step is therefore 312 position units. Later arbitrary range
writers were not swept. Speed applies at OK (MENU-074).

**Confidence.** High for message/key literals and selected handler calls.
Medium for manually interpreted coordinate arithmetic and drag flow.

**Unknown.** Degenerate dimensions, negative ranges, native drag delivery
and held-repeat cadence.

**Amended.** `MENU-304` reads the held repeat: an endcap held down repeats its step after more than 150 ms, then more than 66 ms apart; a held track does not repeat.

### MENU-119

For vertical width `W`, height `H`, top `T`, position `p` and count `N`,
the painter uses `q=trunc(p*(H-3W+8)/(N-1))` when `N>=2`, otherwise zero.
Thumb body is `(L,T+W+q-4)` and shadow `(L+4,T+W+q)`. Its size is the
fixed frame from MENU-117, not a visible/total-row fraction.

Down requests `0x469` at the top, `0x46a` at the bottom, `0x46b` above
the thumb and `0x46c` below it. Thumb down captures. The nondegenerate
drag arm sends `0x468` with
`clamp(trunc((N-1)*(y-T-24)/(H-3*(W-4))),0,N-1)`.
Draw and input denominators differ by four pixels. Release sends `0x473`
and clears capture. A held-left move can be offered to down again.
The bar's own key routine has no vertical arrow/page arms; those belong
to the associated list or text control (MENU-078, MENU-120).

**Confidence.** High for the local request literals. Medium for thumb
position and pointer arithmetic interpreted without native execution.

**Unknown.** Zero-range first paint, degenerate geometry, capture replacement,
repeat cadence and wheel delivery outside MENU-078's named dispatcher scope.

**Amended.** `MENU-304` reads the repeat cadence: a press held on an arrow or the track of the vertical bar repeats after more than 150 ms, then more than 66 ms apart; on the track the paging ends when the thumb reaches the pointer.

### MENU-120

The shared list stores font height at `+5c`, pitch `font-height+4` at
`+60`, strings `+64`, font `+78`, top `+84`, selection `+88`, visible count
`+8c` and bar id `+90`. Both constructors round bottom to
`top+floor(height/pitch)*pitch+2`.

For a nonnegative selection, `R2143` clamps it to `count-1` and
moves top to the selection, or to `selection-visible+1`, if it lies
outside the visible rows. The associated bar receives `(selection,count)`
through `R1241`, not `(top,count-visible)`. A negative selection
resets top to zero and retains a negative selected index.

Up/Down change selection by one. Page Up first selects top, then on a
second press targets `top-visible`; Page Down first selects the last
visible row, then targets `top+2*visible-1`. Shared clamping follows.
Focused `R0731` has only these four key arms. Home, End, Left and
Right return zero in this key table. List down selects and posts `0x46d`,
up sends `0x472`, and double-click sends `0x444`.
The help-derived text control has its own top-line setter and range
(MENU-078, MENU-079); this selection-index rule is not its contract.

**Confidence.** High for field stores, table/key selectors and messages.
Medium for interpreted scrolling arithmetic and empty/negative states.

**Unknown.** Native event cadence, malformed list geometry and other callers.

### MENU-121

Both `R0762` and `R1183` install list table `L13377`.
The following three selected builders pass font1 and attach bars constructed
by `R1185`:

| Builder | List call | Id | Initial list rectangle | Bar call / id |
|---|---|---|---|---|
| SAVE/LOAD `R1221` | `L13378` | 3 | `(40,128,W-64,272)` | `L13379` / 10 |
| Sound `L06329` | `L13380` | 3 | `(40,80,W-64,170)` | `L13381` / 10 |
| Cutscene `L12940` | `L13382` | 2 | builder rectangle, right reduced by 24 | `L13383` / `0x29b` |

The SAVE/LOAD and Sound constructors adjust bottom by MENU-120's pitch
rule. Bars are 24 pixels wide at the list's right edge, using the adjusted
bottom. VIDEO-OPTIONS-057 and VIDEO-075 supply the music/cutscene populations.

**Confidence.** High for the three positive constructor/table links.
Medium for initial rectangles interpreted from constructor arguments.

**Unknown.** An image-wide list/caller count and final native layout.

**Amended.** By `SESS-296`: the row "SAVE/LOAD" is the Save dialog `R1221` alone. The Load dialog has its own builder, `R1220`; its list, also id 3,
starts from (40, 92, W-64, 284) and has bar 10.

### MENU-122

The selected SAVE/LOAD builder reads the 256-byte header title at
`L13384` and appends its buffer to the list at `L13385` through
`R2144` and `R2145`. The separate filenames live at dialog
`+6c`. Both constructors install list table `L13377`: paint slot `+2c`
is `R2146`, which calls row slot `+7c`, `R2147`.

The row painter retrieves the CString from list `+64` through
`R2148`, clips the row, and calls `R0571` at `L13386`
with font `+78`. SAVE/LOAD, Sound and cutscene constructors pass font1
`[L03615]`. The wrapper calls font slot `+14` for shadow and ink.
Fresh table `L11080` binds that slot to `R0767`, whose glyph
path calls `R0793` at `L07922` and `L10051`.

**Confidence.** High for this positive instruction/table chain: the saved
title input and both virtual receiver tables are identified. This excludes
the former inference that the field needs an outside-image native painter.
TEXT-SAVELABEL-054's bounded direct-caller facts stand; the renderer-reach
clause and the all-fixed-caption classification of TEXT-SAVELABEL-058 are
partially retracted and TEXT-SAVELABEL-061 is retracted. The NUL-copy and GDI-wrapper facts are separate.

**Unknown.** Native glyph pixels, malformed-label clipping, active locale,
arbitrary vtable replacement and save round-trip behavior.

**Amended.** By `SESS-296`: "the selected SAVE/LOAD builder" is the Save dialog's, `R1221`. The Load builder `R1220` appends its titles at `L23754`.

## Selection controls, edits, frames and hover boxes

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-123 | The selected radio group draws radiob.256 frames 0/1 at 24-pixel pitch; down selects and notifies, focused arrows change the local index and Space notifies. | High | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-124 | The selected standard checkbox group draws radiob.256 frames 2/3; down and focused Space toggle a bit and notify, while focused arrows move only the keyboard row. | High | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-125 | The selected tip checkbox retains standard checkbox input but draws radiob.256 frames 4/5 at 16-pixel pitch with per-row pointer-dependent label ramps. | High | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-126 | Save Game constructs the generic in-image edit: its painter requests a procedural bevel, level-12 selection remap and a focused two-pixel white caret. | High / Medium | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-127 | The bounded 96-table base-widget population has two concrete lm frame painters, using frames 0..8 and 9..17; normal dialogs snap dimensions, while room tips bypass that snap. | High / Medium | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |
| MENU-128 | The selected normal hover box uses a procedural green fill and gold bevel with Ball.bmp corners, preserves authored # line breaks and positions above the pointer with right/top correction. | High | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |

### MENU-123

Wrapper `R2149` installs table `L13387`; painter
`R2150` selects `radiob.256` frame 0 for unselected and 1 for
selected index `+80`. Both are 24x24. For absolute rectangle `(L,T,R,B)`
and row `i`, body requests are `(L+1,T+24*i)`, mode 0; shadow requests
are `(L+5,T+24*i+4)`, mode 4. Label uses supplied font `+78` at
`(L+30,T+24*i+5)`. A selected focused row chooses cell `L13372`;
other rows choose `L06235`. Disabled drawing remaps level 3 over
`(L-1,T-1,R+1,B+1)`. No separate pressed/hover sprite is selected locally.

Enabled down `R2151` uses `R2152` to select a row by signed
truncation of `(pointerY-T)/24`. It sets `+80/+88`, repaints and notifies
the parent with `0x46d`. Release is no-op `R1812`; held-left move
can invoke down again. Focused Up/Down change the local selected index
and repaint without a local `0x46d`. Space copies keyboard row `+88`
to selection `+80`, repaints and notifies. MENU-073 supplies option owners.

**Confidence.** High for the hash-pinned complete local branches, literal
resource binding and draw requests. The two state frames exclude a local
pressed/hover frame alternative in this painter.

**Unknown.** Runtime ramp RGB, final placement after sprite wrappers,
native delivery and parent persistence after key-only changes.

### MENU-124

Wrapper `L06338` installs table `L06340`; painter
`R2153` selects `radiob.256` frames 2/3 for a clear/set bit of
mask `+80`. Both are 24x24, using MENU-123's body, shadow and label
coordinates. Focus chooses `L13372` for the whole group; idle uses
`L06235`. Disabled painting remaps level 3. Mouse field `+5c` does
not select a sprite frame in this complete local painter.

Enabled down `L06426` toggles `1<<row`, stores keyboard row `+88`,
repaints and notifies `0x46d` with the mask. Release is a no-op. Focused
Space toggles the keyboard-row bit and notifies. Focused Up/Down move
only `+88` and repaint. Move tests right/bottom enlarged by 4, assigns
parent focus/capture state and stores `+5c` through `R2154`.
MENU-073 and MENU-075 supply the settings owners.

**Confidence.** High for the selected table, complete draw/input branches
and frame dimensions. Toggle-on-down excludes waiting for release locally.

**Unknown.** Runtime focus ramp and native placement/delivery.

### MENU-125

Tip checkbox table `L12175` keeps standard checkbox input slots and
substitutes painter `R2155` and selector `R2156`. It uses
`radiob.256` frame 4 clear and 5 checked, both 16x16. Row requests are
body `(L+1,T+16*i)`, shadow `(L+5,T+16*i+4)`, label
`(L+22,T+16*i+3)`. Row hit selection divides `(pointerY-T)` by 16.

The painter obtains cursor position and tests each row: inside label
ramp is `L03617`, outside `L03616`. Disabled drawing remaps level 3.
The two-index state branch has no separate pressed frame. TOWN-480
supplies the four room-tip owners and immediate TipsMode writes.

**Confidence.** High for the complete local branch, inherited input slots,
resource binding and 16-pixel dimensions.

**Unknown.** Runtime ramp colors and native pixel appearance.

### MENU-126

Constructor `L06347` installs generic edit table `L06349`, CString
`+5c`, supplied font `+60` and ramp `+64`. Painter `R2157` asks
the parent to repaint its background. It loads no frame art and issues
no own uniform background fill. Its four line requests are:

| Side | Endpoints | RGB |
|---|---|---|
| Top | `(L+1,T)` to `(R-1,T)` | `(8,8,8)` |
| Left | `(L,T+1)` to `(L,B-1)` | `(8,8,8)` |
| Right | `(R,T+1)` to `(R,B-1)` | `(94,115,101)` |
| Bottom | `(L+1,B)` to `(R-1,B)` | `(94,115,101)` |

Text requests `(L+4,T+trunc((B-T)/2))`, flag 8. Unequal selection
endpoints `+68/+6c` request level-12 remapping over
`(L+4+width(prefix(start)),T+2,L+4+width(prefix(end)),B-2)` before text,
without a local focus gate. Focus flag 4 plus phase `+74` requests a
two-pixel white RGB `(255,255,255)` caret from
`(L+4+width(prefix(caret)),T+2)` to `(L+6+width(prefix(caret)),B-2)`.

Message `0x462` reaches `R2158`; unsigned `now-last>500` toggles
phase and stores timestamp `+78`. Enabled state gates repaint. Reset
`R1265` sets time and phase 1. Mouse down sets caret and both
selection endpoints by prefix-width hit testing; held-left move updates
ordered endpoints and caret. MENU-091 supplies generic edit keys/admission.

Save builder `R1221` calls this constructor at `L13388`, id 1,
requested rectangle `(40,68,W-40,92)`, font1 and cell `L06235`.
Gold uses the same generic class (MENU-088, MENU-090). Character-generation
name table `L07729` is separate, with its own glyph caret and ten-byte
limit (TEXT-075, TEXT-076, TEXT-NAMEIN-024).

**Confidence.** High for local drawing/input and the positive Save-class
binding. Medium for the requested Save rectangle as final geometry; the
generic base rectangle constructor was not traversed.

**Unknown.** Overflow clipping/scroll, runtime glyph/ramp pixels, final
Save geometry, native blink interval and reopen/post-load state.

### MENU-127

Normal frame `R0760` uses `lm.256` frames 0..8. A nonzero panel
`+64` instead requests the supplied bitmap at `(L,T)`, with no local
stretch arithmetic. MENU-ART-014 and DLG-PANEL-035 supply normal tile
and shadow details. Base `R0758` calls snap `R0707`:
`W'=trunc((W-8)/96)*96+8`, `H'=trunc((H-104)/64)*64+104`, then centers.
Save/Load constructors, options and cutscene tables bind this frame;
MENU-077 supplies the selected options sizes.

Room-tip table `L06362` uses `R1975`, frames 9..17. Constructor
`R1261` bypasses that snap. Body right/bottom are reduced by 8;
corners are 32x32, horizontal edges/fill 48x32, vertical edges 32x32.
Interior tile counts truncate `(bodyW-64)/48` and `(bodyH-64)/32`.
Right/bottom shadows are requested first, offset `(8,8)`, mode 6.
TOWN-480 supplies the four room-tip owners.

A raw aligned 30-pointer-table scan in `.rdata/.data`, filtered to prefix
slots `+08/+0c/+10` equal `R0530/R0531/L06492`, returns 96 tables
and 19 distinct frame-slot `+30` targets. All 19 local bodies were read:
14 no-op, one parent delegate, two black-fill routines and two lm painters.
The lm painters occupy 28 and one tables. The probe records every table,
target and local body, including unnamed addresses. Its raw table scan
avoids Ghidra function-creation/vtable-repair omissions.

**Confidence.** High for this explicit raw population, local frame selectors,
resource identity and sizing arithmetic. Medium for extending the two
families to the question's broader window population: nonmatching/computed
tables, slot `+2c` drawing and nonzero-bitmap callers remain unexamined.

**Unknown.** Global frame-kind count, owner mapping for all 96 tables,
all nonzero-bitmap callers and native cropping/remap pixels. A wider
preregistered caller/owner census would settle the static population gap.

### MENU-128

Normal hover painter `R0371` requests fill RGB `(36,44,39)` over
`(L+1,T+1,R-1,B-2)`. Loader binding identifies its 4x4, 24-bit
`graphics.res::interface/Ball.bmp` at `L13389`. Keyed source `(0,0,4,4)`
corner requests are `(L,T)`, `(R-3,T)`, `(L,B-4)`, `(R-3,B-4)`.

Two border colors are RGB `(160,120,50)` and `(80,60,24)`. Horizontal
lines span `L+3` to `R-3` at `T+1/T+2` and `B-3/B-2`; vertical lines
span `T+3` to `B-4` at `L+1/L+2` and `R-2/R-1`, in that color order.
Packing uses the display shift globals; these are requests, not native pixels.

Split `L11146` uses `#` breaks. Layout `L11147` sets
`width=maxLineWidth+11`, `height=14*lineCount+5`; the initial rectangle is
above the pointer, with its left at pointer x and bottom at pointer y.
Right overflow shifts left, top overflow shifts down. These local bodies
have no further left/bottom clamp or word-wrap pass. Font2 labels use
`(L+5,T+4+14*i)` and ramp `L13390`. TEXT-HOVERPAINT-053 and
TEXT-HOVER-048 supply prior layout and stationary-pointer timing.

**Confidence.** High for complete local branches, literal Ball binding,
explicit requested colors and placement; wrapping alternatives are excluded
only within these three routines.

**Unknown.** Native corner keying/pixels, eventual label ramp, other hover
paths and oversized authored-text population.

## Direct interface sprite population

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-129 | The measured EN/RU direct interface population has seven byte-identical .256 banks and 54 indexed frames per root; lm has 18 frames, radiob 6 and scrlbars 26. | High | ✔ promoted (branch candidate) | [EXP-0500](../experiments/EXP-0500-ui-widgets/) |

### MENU-129

`assets_probe.py` reads only direct `graphics.res::interface/` entries:
87 EN and 85 RU. It excludes all subdirectories. The seven `.256` bank
path/hash maps agree between roots. Their 54 indexed frames per root
all close under the strict RLE decoder; counts refer to indexed records,
not appended data. `myitem`, `shopitem` and `shopframe` have appended data
outside their indexed frame walks, recorded separately in `sprites.tsv`.

| Resource | Indexed frames | Dimensions |
|---|---:|---|
| `lm.256` | 18 | frames 0..8: 96x64 fill, 48x48 corners, 96x48 horizontal and 48x64 vertical edges; frames 9..17: 48x32 fill/horizontal and 32x32 corners/vertical edges |
| `radiob.256` | 6 | 0..3: 24x24; 4..5: 16x16 |
| `scrlbars.256` | 26 | every frame 24x24 |
| `t_border.256` | 1 | 88x108 |

`Ball.bmp` measures 4x4, 24-bit; `t_back.bmp` 160x240, 24-bit. The
sprite header has no origin field; literal-pixel bounds measured by the
decoder are not a widget origin. The probe records resource/frame hashes,
dimensions, offsets, literal bounds and independent skipped/literal counts,
without committing pixel or asset bytes.

**Confidence.** High for this measured archive population and well-formed
indexed streams. Synthetic controls distinguish drawable palette index zero
from RLE skips, cover the `0xc0` alias, blank rows and malformed closure.
SHA-256 identity excludes locale-specific payload differences in these seven
banks, not in every interface resource.

**Unknown.** Native composition, draw-state selectors outside the separate
instruction probes and malformed-stream native thresholds.

## Tips option, tip popup class and detailed-page buttons

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-135 | `TipsMode` is one word `[L03631]`, default 1, read from `HKLM\SOFTWARE\1C\Allods` at startup; popup checkbox and Game Options OK write it; SAV lacks it. On Windows NT the registry save is refused (Medium). | High | ✔ promoted (amended, branch candidate) | [EXP-0506](../experiments/EXP-0506-tips-state-machine/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-136 | `TipsMode` gates every tip construction, every tip step and the pre-create cycle; it does not gate the `shop2` retext or the detailed-page skill cycle, and clearing it deletes no open popup. | High | ✔ promoted (branch candidate) | [EXP-0506](../experiments/EXP-0506-tips-state-machine/) |
| MENU-137 | Seven call sites construct the tip popup class `L06362` through `R1261`, each with a literal rectangle; its two other constructors have no caller; Close posts `0x45a`, which the mission arm or the owner turns into deletion. | High / Medium / Unknown | ✔ promoted (branch candidate, amended) | [EXP-0506](../experiments/EXP-0506-tips-state-machine/) |
| MENU-138 | The detailed-page stat `+` and `-` buttons draw rest, hover, pressed or disabled art; `+` is disabled when the pool is below the cost or the stat is 45 or more, `-` when the stat is 15 or less; `pnlon` and `mnlon` are never drawn. | High | ✔ promoted (branch candidate) | [EXP-0506](../experiments/EXP-0506-tips-state-machine/) |
| MENU-139 | Detailed-page Accept, Reset and Back are three art buttons `Inn\button{1,2,3}{on,off}.bmp` at x 484..624 with `main.txt` labels; `on` shows only while pressed and hovered; they have no disabled state. | High | ✔ promoted (amended, branch candidate) | [EXP-0506](../experiments/EXP-0506-tips-state-machine/) |

### MENU-135

The word is options object `L06413` field `+0x1c`. Four sites store it: the default `L09828`, the registry load whose data pointer is pushed at `L11766`, the popup checkbox `L07706` and the Game Options OK export; after the startup load only the last two write it.

| role | site |
|---|---|
| static initializer | `R1846` sets the object's defaults through `R1269`; `L09828` stores 1 |
| startup load | `R1469` calls `R1985`, which calls `R1983`; `RegQueryValueExA` leaves the default 1 when the value is absent |
| save | `R1984` calls `R1982` (`RegSetValueExA`); callers are `L12953`, in a shutdown path next to the `famehall.dat` save, and `L12943` |
| writer: popup checkbox | `L07706`, on message `0x46d` with wParam `0xf` (`TOWN-480`) |
| writer: Game Options OK | export of checkbox `0xd` at `L13506`; import at `L13507` (`MENU-073`, `MENU-074`) |

The raw scan finds 16 occurrences of `L03631` in the image. All 16 are classified:

- 3 registry and default sites;
- 2 Game Options sites;
- 1 popup writer;
- 10 gates (`MENU-136`).

The 6 occurrences of `L06413` are the initializer, load, save and the Game Options builder. No SAV writer or reader cites either address. The value is per machine, not per profile or campaign.

**Confidence.** High: complete raw dword census with every hit read in its instruction.

**Amended.** By `MENU-318`: the save opens its key with KEY_READ (0x20019); that the value reaches the registry is Unknown.
EXP-0810. On Windows of the NT line the value does not survive the program (`MENU-318`) (Medium: rule of the system).

### MENU-136

Gates on `[L03631]`:

- the four room enters (`TOWN-516`);
- the pre-create enter, step and paint call of the cycle (`TOWN-518`, `TOWN-519`);
- the detailed enter and step (`TOWN-522`);
- the mission arm `L03630` (`TRIG-TIPS-087`).

Two tip routines read no flag:

- `R1760` retexts `shop2` into an existing popup (`TOWN-517`);
- the skill cycle `R2004` runs while popup `+0x80` exists and step `+0x100` is 0.

Neither writer deletes a popup, and no routine read deletes a popup when the word becomes 0. An open popup therefore stays until Close, leave or the next enter with the flag clear. The pre-create cycle stops at the next paint. The detailed skill cycle continues, and a skill click no longer advances its step.

**Confidence.** High: every gate is one of the 16 classified references, and the two ungated routines are read whole.

### MENU-137

The 7 rel32 calls to `R1261(id,left,top,right,bottom,text)`:

| owner | site | rectangle | id | parent |
|---|---|---|---|---|
| detailed page | `L11836` | (0,280)-(312,480) | `0x467` | skill panel `+0x7c` |
| pre-create | `L11820` | (232,0)-(640,136) | `0x467` | the page |
| mission | `L11819` | (10,20)-(370,188) | `0x10` | `[campaign+0xd0]` |
| tavern | `L10197` | (0,0)-(312,200) | `0x467` | roster |
| shop | `L12174` | (0,162)-(312,298) | `0x3f3` | merchant panel |
| town | `L12114` | (328,0)-(640,200) | `0x467` | town view |
| school | `L12169` | (0,0)-(456,200) | `0x467` | school view |

The literal coordinates are parent-relative. The absolute rectangles are in TOWN-480 and TOWN-516, and (160,280)-(472,480) for the detailed page. The pre-create popup is at (232,0)-(640,136) when the page origin is (0,0). The default 640x480 resolution gives that origin.

The image holds the vtable `L06362` at three stores: `L11755` in `R1261`, and `L13508` and `L13509` in the default constructor `L13510` and the rectangle-object constructor `L13511`. Neither of the last two has a rel32 call or a raw pointer, and the recursive map does not reach them.

Retext `R1987(text)` sets list child `0xd`'s text. It has 4 callers: `L11839`, `L13512`, `L13513`, and `L13514` inside `R1770`.

The controls are built by `R1974` from the panel size W x H:

- list `0xd` at (`0x14`,`0x18`)-(W−`0x1c`,H−`0x24`), font2 `[L02677]`, ramp `[L03616]`;
- Close `0xe` at (W−`0x78`,H−`0x28`)-(W−`0x28`,H−`0x16`);
- checkbox `0xf` at (`0x28`,H−`0x28`)-(W−`0x7c`,H−`0x18`).

Captions are `main.txt` 127 and 128, and the checkbox art is MENU-125. The frame is lm frames 9..17 without the dialog snap (`MENU-127`). The panel does not resize to its text. The list wraps at its own width (`TOWN-314`).

Close release posts `0x45a` to the campaign window (`TOWN-480`). Its arm `L12180` deletes child `0x10` of `[campaign+0xd0]` when present, which is the mission tip popup (`TRIG-TIPS-087`). Otherwise it forwards to the root view `[campaign+0xcc]`. Each owner's message slot then deletes its own popup: the rooms per TOWN-480, pre-create `R2162` and the detailed page `R1960`.

**Confidence.** High for the census, layout and Close routing. Medium for the pre-create absolute origin and for the font and ramp roles.

**Unknown.** Placement at 800x600 and 1024x768. Whether an open popup survives SAVE and LOAD: no serializer read cites the class. Settled by native observation.

**Amended.** By `MENU-370`: at 800x600 and 1024x768 the tips keep their size and shift by the page origin, (80,60) or (192,144); the mission tip does not move. Rows past the list height are not drawn.

**Amended.** Survival is read in `SESS-259`: mission end and LOAD leave the mission popup in the map view (Medium: virtual calls were not followed); SAVE too (Medium).

### MENU-138

Stat panel `+0x70` (vtable `L06316`). The hit-test `L13515` returns `(row<<8)|kind`, where kind 1 is `+` (x 107..127) and kind 2 is `-` (x 132..152). The state setter `R0835(flags,x,y)` runs from move `R2163`, down `R2164` and up `R2165`. For each of the four stats `+0x1d0[k]`, with the pool at `+0x1f0`:

| button | field | rest | hovered | hovered with button held | disabled |
|---|---|---|---|---|---|
| `+` | `+0x174+8k` | `+0x1a0` `pnloff` | `+0x198` `ploff` | `+0x194` `plon` | `+0x1a4` `pdisable`: pool < cost, or stat ≥ 45 |
| `-` | `+0x178+8k` | `+0x1b4` `mnloff` | `+0x1ac` `mloff` | `+0x1a8` `mlon` | `+0x1b8` `mdisable`: stat ≤ 15 |

The cost `R0828` is C(v+1)−C(v) and the refund `R0829` is C(v)−C(v−1), with C = `R0824`. The clicks `R0830` and `R0831` change the stat under the same bounds, play a sound and update campaign `+0x420`. The loader also fills `+0x19c` `pnlon` and `+0x1b0` `mnlon`. Over the class's methods in `L13516..L13517`, those fields are read only by the loader and release. The tooltip is MENU-066 and TEXT-098.

**Confidence.** High: the setter is read whole and the field-to-file binding comes from the loader.

### MENU-139

Command panel `+0x78` (vtable `L11782`). The background is `Inn\ButtonsArea.bmp` at (480,0). The buttons are:

| button | rectangle | label |
|---|---|---|
| Accept | (484,44)-(624,90) | `main.txt` 238 |
| Reset | (484,91)-(624,137) | `main.txt` 239 |
| Back | (484,138)-(624,184) | `main.txt` 260 |

Labels use font4 `[L06186]`, with ramp `[L09922]` when hovered and `[L09928]` otherwise. Button i draws `Inn\button{i}on.bmp`, with the label 1 px lower, when pressed `+0xc0` and hovered `+0xc4` both equal i. Otherwise it draws `button{i}off.bmp`.

Input:

- Down `R2113` stores the press and plays a sound.
- Up `R2166` acts only when released on the pressed button: Accept sends `0x445`, Reset runs `R0834` (pool 100, every stat 25; `HERO-CHARGEN-082`), and Back sends `0x446`.
- Move `L13518` stores the hover.

**Confidence.** High: draw and input slots read at instruction level.

**Amended.** By `MENU-590`: a release beside the pressed button keeps the press stored; leaving the button area clears it.

## Double-click source and four double-click slots

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-143 | A double click is the operating system's `0x203`: the frame's window class carries `CS_DBLCLKS` and the frame forwards `0x203` to the control tree; no routine read compares press times to form a double click. | High / Medium | ✔ promoted (branch candidate) | [EXP-0517](../experiments/EXP-0517-double-click/) |
| MENU-144 | Load dialog: a double click sends 0x444 with the stored selection and loads the pressed row. On the strip of up to 2 px under the last row it stores the pointer y; no listed file loads and the game likely stops (Medium). | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0517](../experiments/EXP-0517-double-click/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-145 | In the shop a backpack double click selects the hit item and, for a carried item, runs the borrowed character panel's item action; the press slot only scrolls on an arrow or enters the grid's base press. | High / Unknown | ✔ promoted (branch candidate) | [EXP-0517](../experiments/EXP-0517-double-click/) |
| MENU-146 | The tavern roster's and the chargen statistic panel's double-click slots run their own press slot first at the `0x203` point: the roster selects again, the statistic panel attempts a second step within the step's own bounds. | High / Medium | ✔ promoted (branch candidate) | [EXP-0517](../experiments/EXP-0517-double-click/) |

### MENU-143

- The frame registers its class at `L13897`: style `0xb` is the first
  argument of the class helper `R2191`, which registers through `L13898`
  (`RegisterClassA` at `L13899`); the frame is created with that class at
  `L13900`. `0xb` is `CS_VREDRAW | CS_HREDRAW | CS_DBLCLKS`.
- The frame's window procedure `R0701` switches mouse messages through the
  table at `L13901`: `0x201` to `L13902`, `0x202` to `L13903`,
  `0x203`..`0x206` to `L13904`. The `0x203` arm passes the message, `wParam`
  and `lParam` to the root control's `vt+0x48`, calls `R2192` and calls
  `R1202`. It writes no left-button flag `[L12191]`; the `0x201` arm sets
  that flag to 1 and the `0x202` arm writes it from `EDI`.
- `R2192` is the game's press timer: it stores the `timeGetTime` value and a
  150 ms delay, and the cursor tick compares elapsed `timeGetTime` with that
  delay to post the held-button repeat (`VIDEO-SFX-059`). The `0x201`, `0x202`
  and `0x203` arms all restart it. It serves the held repeat; no routine read
  compares the times of two presses.
- The base router `R0390` sends `0x203` to slot `+0x5c` (`TOWN-211`,
  `TOWN-406`).
- The import directory, 472 entries and identical on both roots, has no
  `GetDoubleClickTime`, no `SetDoubleClickTime` and no DirectInput import.
  `SystemParametersInfoA` is called at `L13905` with action `0x30` and at
  `L13906` with `0x68`; its thunk `L13907` has no direct call and no dword
  reference. `GetSystemMetrics` is called with indices `0xb`, `0xc`, `2`, `3`
  (twice) and `0x2a` (twice); no call passes `0x24` or `0x25`, the double-click
  rectangle.
- The image holds 14 occurrences of the dword `0x203` in `.text`: the router's
  compare `L13908`, an MFC message-filter compare `L13909`, four rectangle
  coordinates pushed to `R1525` (`L13910`, `L13911`, `L13912`,
  `L13913`) and eight instruction interiors: five `rel32` displacements and
  three `imm 2` operands (`L13914`, `L13915`, `L13916`). None builds a
  `0x203` message.
- The list, shop backpack and statistic panel double-click slots (`MENU-144`,
  `MENU-145`, `MENU-146`) read no clock and keep no press time; the roster
  slot as `TAVERN-CLICK-019` reads it calls no clock either.

Under the documented Win32 contract of `CS_DBLCLKS`, the system replaces a
second left press inside its double-click time and rectangle with `0x203`, so
the sequence is press, release, `0x203`, release. That order is the contract,
not read from the game or observed. Interval and distance are the system's
settings.

**Confidence.** High for the class style, the frame's `0x203` arm, the press
timer's role and the import set: each is a direct read; the import set does not
see a USER32 entry resolved by name through `GetProcAddress`. Medium that the
game builds no `0x203` itself, since the immediate scan sees only a literal
message id and the frame's own switch shows that an id can be computed. Medium
that no game routine recognises a double click from press times: the readers of
`timeGetTime` and `GetTickCount`, the one `GetMessageTime` call `L13917`
(beside `GetMessagePos` `L13918`) and the shop's base press `R1753` were
not read. Medium for the `GetSystemMetrics` index list: three of its reads fall
past the preregistered window budget.

**Unknown.** The double-click time and rectangle on a given machine. Whether
the install's DirectDraw wrapper changes message delivery; it was not read.

### MENU-144

- Shared list class `L13377` (`MENU-120`): `+0x4c` `L13919`, `+0x50` stub,
  press `+0x54` `L13920`, release `+0x58` `L12177`, double click `+0x5c`
  `L13921`, `+0x60` stub.
- The Load dialog builder `R1220` (class `L06375`, `MENU-096`)
  constructs it through `R0762` with id 3 (`L13922`).
- Press: `L11167` turns y into a visible row; a row below the visible count
  `+0x8c` sets selection `+0x88` to `min(top + row, count - 1)`, repaints and
  sends `0x46d` (id, selection) through the parent's `vt+0x48` at `+0x30`. On
  an empty list that selection is -1.
- Release sends `0x472`. Double click sends `0x444` with the id and the stored
  selection `+0x88`; it reads no point.
- The dialog's handler `R0737` runs `0x444` through its Load arm
  (`MISSION-067`): a selection of 0 or more copies the label and file name and
  ends the dialog with `0x445`; a negative selection ends it with `0x446`.
- A double click therefore loads the row the first press selected, and on an
  empty list ends the dialog with `0x446`. The save dialog builds the same list
  (`MENU-121`) and gives `0x444` its own arm (`SAV-SAVELABEL-1017`).
- On a row at or beyond the visible count the press stores a stack local
  (`[ebp-4]`) that this path does not write (`L13923` to `L13924`).

**Confidence.** High for the slots, sends and Load arm. Medium that the
parent at `+0x30` is the dialog: shown by the construction call, the store was
not read.

**Amended.** EXP-0810. The unwritten local is `[ebp-4]` of `L13920`: the stack word that `R0642` left there, the pointer's window y in pixels. A press on the strip of up to 2 pixels below the last row stores that y as the selection and sends it by 0x46d to the dialog's `+0x80`. A double click then sends 0x444; `R0737` reads list element y with no bound test and copies text through that foreign word. No file of the list is loaded; the likely end is a stop of the program. High for the value, Medium for the outcome.

### MENU-145

- Shop backpack class `L09923` (constructor `L13142`, `ITEM-USE-112`):
  `+0x4c` `L13925`, `+0x50` `L13926`, press `+0x54` `L10005`, release
  `+0x58` `L13927`, double click `+0x5c` `L09947`, `+0x60` `L13928`.
- Press: `PtInRect` on the rectangle at `+0x20cc` scrolls through `R1751`,
  on `+0x20dc` through `R1752`, each with a sound request; any other point
  goes to the base press `R1753`.
- Double click: the hit index comes from `vt+0x8c` with the point. When it lies
  in `0 .. count-1` the slot calls `vt+0xa0(hit, 1)`, which selects it
  (`ITEM-USE-112`; `vt+0xa0` was not read here). When the session's selected
  item `+0x3cc` is set, source code `+0x3d4` decides: 2 calls the borrowed
  character panel's `vt+0x7c` (`[shop+0x20ac]+0x7c`) with
  `((item+6 >> 8) & 0xf) - 1`, the carried-item action of `ITEM-USE-112`;
  4 dispatches on `item+0x18` through an 8-way table; any other code tests
  `L01290` and moves the item to the grid at `[shop+0x20ac]+0x70`. Every path
  returns 1. No clock is read.

**Confidence.** High for the slot words and both bodies, read to their returns.

**Unknown.** What the base press `R1753` does on the first press, and the
meaning of the source-4 and other-source arms.

### MENU-146

- Roster `+0x5c` `R1437` runs the roster press `+0x54` first at the `0x203`
  point and acts only on its hit (`TAVERN-CLICK-019`): the cell is selected
  again and its sound `+0xa8` requested again, then the hire, dismiss or talk
  routine runs.
- Statistic panel `+0x5c` `R2193` calls its own `vt+0x54` with the same
  three arguments, so the press hit-tests the `0x203` point through `R0835`.
  It then attempts an increase `R0830` or a decrease `R0831`. Each obeys
  the step's own bounds (`VIDEO-SFX-059`): an increase applies only when its
  cost fits the free points and the value is below 45, a decrease only above
  15, and a refused step requests no sound. A double click on `+` or `-` is a
  second step attempt: two steps and two sounds when both fit, one of each when
  the first step reaches a bound.
- The other character-generation panels and pages hold a stub at `+0x5c`, so a
  double click there acts only through its first press and its releases.
- The double click leaves the left-button flag clear (`MENU-143`), so a button
  held after it posts no held-button repeat until the next press.

**Confidence.** High for both slots, the forwarding and the step bounds. Medium
for the held repeat: the writers of `[L12191]` outside the frame's mouse arms
were not enumerated.

## Settings remainder

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-147 | In the read Game Options builder, phase 0 or 1 disables speed; the named writers are transport setup/shutdown and session construction paths, while playable-screen reachability remains unresolved. | High / Medium / Unknown | ● active (branch candidate, amended) | [EXP-0534](../experiments/EXP-0534-settings-remainder/) |
| MENU-148 | The read speed setter clamps positions to 0..8 and selects rates 8,10,12,14,16,20,24,28,32 with integer 1000/rate sub-tick intervals; actual native cadence is unmeasured. | High / Unknown | ● active (amended, branch candidate) | [EXP-0534](../experiments/EXP-0534-settings-remainder/) |
| MENU-149 | ROM1: no press, drag or release of an option slider asks for the shared click. A move posts 0x46d, the release 0x473. Only the effects and speech sliders answer the release, each with its test sound. | High | ● active (amended, branch candidate) | [EXP-0534](../experiments/EXP-0534-settings-remainder/), [EXP-0816](../experiments/EXP-0816-last-unknowns-1/EXP-0816.md) |
| MENU-150 | Captured effects/speech release requests units/sword or the fixed mf_merc select2 recording through the DirectSound sample service at effects/speech attenuation; music has no dialog-local release preview. | High / Medium / Unknown | ● active (branch candidate) | [EXP-0534](../experiments/EXP-0534-settings-remainder/) |
| MENU-151 | Esc exports no Game Options control and discards Sound Acknowledgments and local row selection; immediate sound/player changes remain, while the read close path clears modal state without proving the visible destination. | High / Medium / Unknown | ● active (amended, branch candidate) | [EXP-0534](../experiments/EXP-0534-settings-remainder/) |
| MENU-152 | Random Order clicks copy the checkbox value to config and call the player setter: with a buffer it rebuilds sequential order or performs n random swaps; without a buffer config changes but the setter leaves player state unchanged. | High / Unknown | ● active (amended, branch candidate) | [EXP-0534](../experiments/EXP-0534-settings-remainder/) |

### MENU-147

Builder R1217 loads campaign +0x6bc at L06430. Comparisons at
L14369 and L14370 select exactly 0 and 1 for the enabled-flag clear
at L06431. Other values bypass this clear. MENU-073 supplies the control
binding. This predicate does not enumerate other possible disable writers.

The read writes of 0 are literal store L09317 in transport shutdown
R1323, L09318 in transport acquisition R1664, and L09315 in
the shared menu/modal tail. The acquisition path has a message loop, a
15000 time-unit bound and a successful 0x426 post. Writer L09321 sets
1, selects transport object L00522, calls session constructor R1304
with 1 and tests party method R0912. Success posts 0x459; failure
forwards 0x446 to the root and posts 0x45c. SESS-PHASE-002 supplies the
previous phase-2 and phase-3 scope. Neither 0 nor 1 is proved to name one
player-visible screen or one network role.

The Game Options 0x41b arm at L06414 requires +0x3dc == 1, without
testing +0x6bc. Attachment R0361 adds modal bit 8. The linear .text
scan records one immediate 0x41b poster, L06415, the mission-menu
button in MENU-073. Indirect/computed messages are outside that census.

**Confidence.** High for the local predicate and named writes. Medium
for setup/shutdown/session interpretation and the decoded writer/poster
population. The linear decoder is not a repaired function graph.

**Unknown.** Phase-0/1 mission-menu reachability and the exact role of
phase 1. Live alternatives include a playable network session and a
transitional setup/shutdown state. An owner run of Host and Join, then
mission menu -> Game Options, recording +0x6bc at each write/open, would
settle the named route. No original was run.

**Amended.** By `MENU-256`: phase 0 is the network menu and the joined client, phase 1 the host that plays (Medium).
The label "transport shutdown" for `R1323` does not hold: `R1323` is the join: it selects the client transport,
takes `-waitforever` as an option (`L22624`), calls the party step `R0912` (`L22625`) and closes the transport
only when that fails (`L22626`).
`MISSION-183`: the mission menu builds the Game Options button enabled in every phase, and only the state word 1 gates
the dialog. Whether a network session shows that menu with word 1 stays Unknown.

**Amended.** By `MENU-376`: no test of the mode lies on the route, so the page opens in modes 0 and 1 with the speed slider disabled
(Medium: composed).

### MENU-148

The slider maximum is 8 (MENU-073). Setter R0559 clamps signed input
below 0 to 0 and above 8 to 8, then stores +0x3f4. The nine dwords at
L02620 select the literal rates below. At L02621..L02623 the
setter computes signed integer 1000/rate and stores +0x3f0.

| Position | Selected rate | Sub-tick interval, ms |
|---|---:|---:|
| 0 | 8 | 125 |
| 1 | 10 | 100 |
| 2 | 12 | 83 |
| 3 | 14 | 71 |
| 4 | 16 | 62 |
| 5 | 20 | 50 |
| 6 | 24 | 41 |
| 7 | 28 | 35 |
| 8 | 32 | 31 |

It clears +0x3e4, +0x400 and +0x404 and refreshes the clock fields
+0x3fc/+0x3ec. Game Options calls it only on OK (MENU-074). Slider
Left/Right and endcap steps are one for maximum 8 (MENU-118).

**Confidence.** High: both clamping branches, all nine table targets,
rate literals and division are in committed bounded listings.

**Unknown.** The selected rate is not a measured frame rate or wall-clock
simulation cadence. An owner run at each position with elapsed-time and
simulation-tick measurements would settle cadence and pacing effects.

**Amended.** By `MENU-390`, with the times of `MENU-376`: 16 steps take at least 16 intervals and are not evenly spaced.
Step 1 comes two intervals after step 0, and step 0 of the next round follows step 15 at once.

### MENU-149

Sound sliders 6, 7 and 8 use constructor R1185 and table L06344.
The input bodies are press R1235, move R1236, held move L14371
and release R1237. Press/drag post 0x46d when position changes.
Release posts 0x473 only with capture field +0x60 nonzero, then releases
capture. Keyboard Left/Right posts 0x46d without a local release preview.

The selected bodies, flag/capture R0772/R0776, focus R0777
and base routing R0390 contain no direct call to shared click
L03645 or terminal request R0386. Base routing invokes slider
virtual slots +0x4c/+0x50/+0x54/+0x58; the slider table binds those to
the four input bodies. The routing switch table was not read as dwords,
so its exact Windows-message arm mapping is not asserted here.

Focus R0777 can call associated control +0x58 through unread
L14372 at L14373/L14374. The slider constructor initializes
+0x58 to zero; later rebinding is not excluded. Shared click L03645,
when invoked with a nonzero argument, falls through to registry selector
2, click01, and requests effects volume, pan 0, repeat 0, priority 220,
frequency 0 at L12956. Its presence is not proof that a slider invokes it.

Dialog L03131 maps 0x46d to L14375 and 0x473 to L14376.
Music updates config+8 and player gain except when player state is 2.
Effects posts 0x484 to the main-window HWND before storing L02733;
speech stores L02739. MENU-076 supplies attenuation arithmetic.

**Confidence.** High for event instructions and dialog stores. Medium
for absence of a direct sound call in the named bodies. This excludes
neither virtual callees nor posted-message effects.

**Unknown.** Native audibility of the two test sounds.

**Amended.** By `ANIM-448`: the map view's arm of message `0x484` forces one scan of the ambient owner. It requests river, fire, bird or crow sounds and no click.

**Amended.** EXP-0816 closes the Unknown and replaces the headline, which had left the inherited arms open. This replaces the Medium of the Confidence paragraph and the open points of the text above (`L14372`, later rebinding). High: direct calls from the listed slots; a virtual call inside a followed routine is not followed by the probe. `0x484` is `ANIM-448`.

- **Slider.** The mouse slots of its table `L06344` are move `R1236`, held button `L14371`, press `R1235`, release `R1237` and double click `L25229`; capture, focus, paint and repaint are `L23762`, `R0777`, `R2140`, `L09648`. All direct calls from these and from the message slot make 73 routines. Neither the sound request `R0386` nor the shared click `L03645` is among them.
- **Virtual calls.** Every control class the two windows make was followed the same way, in ten slots each. Only the push button (`L03644`) reaches a sound, by its press and by the click routine its release calls with 0.
- **Label.** `L14372` changes the colour of the text by the focus and repaints; `L14377` stores a text pointer. No request.
- **Windows with a slider.** Game Options has one (speed), Sound Options three (music, effects, speech). There is no separate Graphics Options window: the picture switches are check boxes of Game Options.
- **Release.** `0x473` goes out only when the knob was held. Effects answers with `units/sword`, speech with the fixed mercenary recording (`MENU-150`); music and speed answer with nothing. A press on an end piece holds no knob, so it gives no test sound.

### MENU-150

Release arm L14376 tests slider id. Id 7 resolves registry selector
100 via L14378 and requests R0386 at L12955 with [L02733].
Id 8 requests the fixed object [L14379] at L13060 with [L02739].
Both use pan 0, repeat 0, priority 220 and frequency 0. Id 6 has no
dialog-local preview arm. This does not assert global silence (MENU-149).

The named recording recipes are units/sword and sfx/mf_merc/select2.wav
from VIDEO-SFX-085. The read initialization R0585 constructs mf_merc
from descriptor f_merc and prefix m, passes bank L02748 to R0583,
and that helper stores its second select object at bank+8. It is a fixed
bank field, not random class selection.

Service R0386 checks device [L02703], sample loaded flag +0xc and
buffer array +0x10, selects an idle duplicate, clamps attenuation below
-10000, applies volume/pan and requests R1919. VIDEO-SFX-086 and
VIDEO-SFX-087 identify the DirectSound device/buffer route. Request recipe
identity is reused evidence, not an audio playback observation.

**Confidence.** High for local release ids, pointers, tuple values and
volume sources. Medium for recording/device binding reused from the named
SFX claims and confirmed bank route. Successful playback is not proved.

**Unknown.** Native audibility, lazy-load/device failure effects and EN/RU
payload-byte or recording differences. A lawful owner request trace plus
recording/payload comparison would settle them without confusing identical
code with identical media.

### MENU-151

Base key handler R0818 maps Esc to 0x446. Handler R0716 stores
the close result, hides the dialog and posts 0x44c with its pointer.
The custom table at L12998/L12997 maps 0x44c to L03311, which
calls campaign close R0709.

Game Options exports all controls only on 0x445; Cancel and Esc export
none (MENU-074). Sound OK 0x475 exports only Acknowledgments, clears
player+0x68 and forwards 0x445. Esc forwards 0x446 without that export
or flag clear. Immediate volumes, config Random Order, and issued Play/Stop
changes remain. Selecting row id 3 changes only dialog+0x6c, not playback;
that local selection dies with the dialog. Sound has no Cancel button.

For either options dialog the generic close tail L03359 clears bit 8
of campaign+0x3dc and destroys the dialog at L14380..L14381.
The mission opening arm required +0x3dc == 1, so that bit operation
returns 9 to 1. The read tail to L03639 sends 0x408 to campaign+0xd4
and conditionally redraws the root. It does not post 0x416 to rebuild
the mission menu in that tail.

**Confidence.** High for export, local-selection lifetime, close mapping
and modal-bit operations. Medium for interpreting state 1 as return to the
underlying map-session root. No native screen was observed.

**Unknown.** Whether the opening mission menu remains beneath the options
dialog: its callback R1167/upstream destruction was not read. Thus the
exact visible menu/map destination is Unknown. Owner action: mission menu
-> each options dialog -> change controls -> Esc, compared with Game
Options Cancel/OK and Sound OK, recording screen and stored/player state.
The consumer of player+0x68 is also unread; its Esc effect remains Unknown.

**Amended.** By `MENU-368`: the Esc menu closes before the options message is posted, so Esc in the options leaves the map. The picture itself is Medium.

### MENU-152

Builder L06329 imports config+0 into checkbox id 2 through slot +0x44
at L14382. MENU-073 supplies checkbox import/toggle behavior. It does
not call the shuffle setter in the read builder. Changed id 2 reaches
L14383: store config+0, then call player setter R1230 with the value.

Setter R1230 first tests buffer+0x9c. Null returns without changing
player mode+0x20, flag+0x18 or permutation. With a buffer it stores the
value to +0x20, clears +0x18 and initializes entries 0..n-1. Zero stops
there. Nonzero performs n swaps using two CRT rand()%n indices per swap.
It does not replace the currently playing buffer in this body. Row setter
R1232 calls it again with player+0x20, not config+0 (VIDEO-MUSIC-056).

The checkbox is imported from the same config field for fresh and stored
profiles; VIDEO-093 distinguishes their initial values and save timing.
Clicking applies the new control value in either case. OK is not a shuffle
trigger and Esc does not roll back the already-written config.

**Confidence.** High for these conditional branches and writes in the
read handler/setter. The reused checkbox contract is a separate authority.

**Unknown.** Immediate audible sequence, permutation distribution across
runs, and automatic stored-value application through unexamined aliases.
An owner run with a fresh profile and stored 0/1, tracing config+0,
player+0x20 and permutation at build/click/next-track, would settle timing.

**Amended.** By `MENU-317`: the start-up path stores random mode 1 in the player and does not read the stored SoundRandom, so the stored value first applies at a checkbox click.

## Map cast cursor refusal

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-CAST-153 | The read armed and selected-cast hover arms replace cast with move for capability 0x400; a later click dispatches by the current cursor and can call the move builder. | High / Medium | ● active (branch candidate) | [EXP-0571](../experiments/EXP-0571-teleport-admission/) |

### MENU-CAST-153

In R0219's decoded armed-mode table, mode 5 selects the cast pointer at L16028. Its 0x400 guard changes that pointer to move at L16029. The separate selected-cast path sets cast at L01556 and replaces it at L01561 for the same capability. It can also replace cast when mask&3 is zero and R0094 is nonzero. Modifiers, eligibility, child rectangles and held-item state can override the selected-cast result. Changed nonzero pointers call unread R0320.

The complete R0211 reads the current cursor handle. The move-handle arm calls R0215 with +0x994/+0x998. Its cast arm selects the point/unit builder. Drag-size and empty-selection branches call the selection helper. The cast tail can clear armed mode and invoke panel/reset helpers. There is no repeated own fog test in this click body; zero displacement, rel32 and dword scans were run.

**Confidence.** High for the literal cursor replacements and branch/call targets. Medium for visible refusal feedback or another order: the cursor adapter, move builder, panel helpers, preceding input dispatcher and runtime timing are unread. A fog refusal is not established as a silent no-op.

**Unknown.** Message, sound, actual cursor pixels and native order delivery. Read R0320, R0215, R0317, R0335, L00204 and the input dispatcher to settle those effects.

## Cheat item line

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-CREATELINE-159 | `#create` of an item posts no "Picked up" line; each client the broadcast reaches (in single player the local one) shows "Player <name> has succesfully used cheats!" white for 5 s; the item, count N, goes into the hero's pack. | High / Medium | ● active (branch candidate) | [EXP-0601](../experiments/EXP-0601-item-grant-line/) |

### MENU-CREATELINE-159

Inputs: EXP-0601 `evidence/w03-vt4c-create-namefactory.txt`; `MENU-104`, `MENU-111`,
`MISSION-MSGPOST-058`, `ITEM-GRANTLINE-215`.

- The item branch `L16586`..`L16587` calls the name factory `R0947(L02110, name)`.
  A null result jumps to `L16588`, the notice-6 exit of `MENU-104`. A failed validity test
  `L09852` deletes the item through vtable slot `+4` with argument 1 and sends notice 6
  (`L16589`..`L16590`). Success stores the count word at `item+0x42` (`L16591`), adds the
  item to `[Player+0x34]+0x7c` (`L16592`), calls `R0451(0)` on the hero (`L16593`) and
  `R0059(hero, Player, -1)` (`L03266`), then sends notice 7 (`MENU-104`).
- `R0947` tries, in order, `L04589` with constructor `R0971`, `L04593` with
  `R0969` (`0x84` bytes), the name without its ` Shield` suffix in `L04591` with
  `R0970`, and the `L04587` rows from the last down to index 1 with `R0972(14, i)`
  (`L16594`..`L16595`). Row 0 of `L04587` is never compared. A name that matches nothing
  is logged with the literal at `L16596` and gives null.
- Each of those constructors stores Token `+0x08 = 0` (`ITEM-GRANTLINE-215`). The windows read
  here show no write of `+0x08` between the constructor and `R0059`; that the publication
  reaches `R0883` and sends the record without bit `0x40` is cited (`SAV-1114`), not read.
- Notice 7 is message `0x92` subtype 7, broadcast (`MENU-111`). Each client formats
  `"%s %s %s"` from string 225, the player's name and string 226 and posts it white for 5000 ms
  (`MISSION-MSGPOST-058`). EN: `Player <name> has succesfully used cheats!` (the shipped
  spelling). RU: `Игрок <name> успешно применил код!`. Notice 6 uses strings 223 and 224: EN
  `Player <name> has used cheats ineffectively.`, RU `Игрок <name> неумело использовал код.`
  (EXP-0408 `evidence/slots.tsv`).
- The item merges into an equal-code stack or goes at the pack's insert index, and the pack has
  no capacity (`ITEM-GRANTLINE-215`, `ITEM-CONT-004`).
- The cheat runs only under `MENU-104`'s gates, one of which is a single-player flag. That the
  broadcast then reaches the local client alone is Medium.

**Confidence.** High for the branch order, the four family lookups and their constructors'
heads, the row-0 exclusion, the count store and the notice strings. Medium for "no pickup
line": for the `L04587` (class 14) path it inherits `ITEM-GRANTLINE-215`'s bounded writer
search; the projector `R0059`, the load refresh `R0451` and `L05967`, which the
`L04587` arm calls on `item+0x20`, are unread. For the Armor, Shield and Weapon families it
is Medium as in `ITEM-GRANTLINE-215`: the initializers `R0890`, `R0888`, `R0887` and
the member constructors `R0977`, `R1044` are unread. Place and no capacity: High for the
add routine body; Medium for the container primitives `L16157`, `L16564`, `L16565`,
`R2238`, `R2240` (unread) and for `ITEM-CONT-004`'s absence of a limit.

**Unknown.** The text of `L16596` and which `L04587` row 0 names were not read. An owner run
of `#create` with a `L04587` row name would show the line set directly.

## Route observation: the main menu and its side screens

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-ROUTE-162 | In the EN original started with `-1024`, the 640x480 main menu page is drawn at (192,144) in a 1024x768 window, black around it; hovering a button draws its glow and shows no tooltip. | High | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |
| MENU-ROUTE-163 | From the EN main menu, Load Game, Cutscenes and Server open dialogs closed by Cancel, Multiplayer opens a character list closed by Cancel, Hall of Fame closes on Ok, and the credits roll until Esc. | High | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |

### MENU-ROUTE-162

One run of the EN `rom.exe` (SHA-256 `942e9b72…`), started as the distributor's play task
starts it (`-1024`), window client 1024x768. Catalogue steps `L00`, `M01`..`M09` in the
experiment's receipt.

- The page's 640x480 art spans window (192,144)-(832,624); everything outside it is black.
- Labels, button 1..8 in `MENU-MASK-004` order: NEW GAME, MULTIPLAYER, CUTSCENES, CREDITS,
  LOAD GAME, SERVER, HALL OF FAME, QUIT. Buttons 1..4 are the left column, 5..8 the right,
  top to bottom.
- A hover at the centre of each label draws that button's glow overlay (`MENU-STATE-007`)
  and no text box (`M01`..`M08`).
- With the pointer moved off the page to (960,700), the last hovered button keeps its glow
  (`M09`).

**Unknown.** The screens between launch and the menu: the first capture came about three
minutes after launch. A run that captures from the first frame settles them. Quit was not
clicked.

### MENU-ROUTE-163

Catalogue steps `H01`..`H03`, `C01`..`C04`, `V01`..`V06`, `P01`..`P04`, `S01`..`S03`,
`G01`..`G03`.

- Hall of Fame (button 7): a parchment with ten numbered rows of name and score, read from
  the install's hall file, and an Ok seal at the lower right; Ok returns to the menu.
- Credits (button 4): a black screen with a logo and centred lines rising; Esc returns to the
  menu.
- Cutscenes (button 3): a dialog titled View Cutscenes with a three-row list, a scroll bar, Ok
  and Cancel; the first row is selected on opening. Ok plays the selected movie letterboxed on
  black; Esc ends it and the dialog is drawn again on black, without the menu art around it;
  Cancel returns to the menu.
- Multiplayer (button 2): a full page with a character list holding one row, New Character,
  the buttons Accept, Delete, Rename and Cancel, and an empty portrait oval reading NO UNITS
  SELECTED. Hovering Accept brightens its caption. Cancel returns to the menu.
- Server (button 6): a dialog titled Select Connection for Multiplayer Game with one row, the
  host's DirectPlay TCP/IP provider name, whose non-Latin letters are drawn with substitute
  glyphs. With the pointer over the list a tooltip reads AVAILABLE PROTOCOLS. Cancel returns.
- Load Game (button 5): a dialog titled Load Saved Game listing the install's saves by their
  labels, first row selected, with Ok, Delete and Cancel. Hovering Delete shows the tooltip
  DELETE SELECTED SAVED GAME. Cancel returns.

**Confidence.** High for what was shown: each screen was captured once on opening and once on
leaving, in one run.

**Unknown.** The Hall of Fame and Load lists depend on the install's files; their order rule
was not tested. Ok in the Server and Multiplayer screens was not pressed.

## Route observation: start screens, the save list and Quit

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-ROUTE-164 | In one EN launch with `-1024`, captures 10.5 s apart showed a partial frame, black, the Buka logo, the Nival logo, then the intro movie; Esc during the movie showed the main menu within 2.5 s. | High / Unknown | ● active (amended) | [EXP-0625](../experiments/EXP-0625-rom1-route/) |
| MENU-ROUTE-165 | The EN Load Saved Game list orders saves by file write time, newest first; its arrow buttons moved the highlight and the view in three captures after 4, 10 and 12 clicks; it reopens with row 1 highlighted. | High / Medium | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |
| MENU-ROUTE-166 | ROM1 main-menu Quit asks no question (read). In one EN run under a debugger the process ended 0.92 s after the click with an access violation outside the game image (Medium). | Medium | ● active (amended) | [EXP-0625](../experiments/EXP-0625-rom1-route/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### MENU-ROUTE-164

Run-02 of the EN `rom.exe`, catalogue steps `L11`..`L21`, the first command appended 1 s after
start, one capture every 10.5 s with no input.

- `L11` (about 11 s): a partial picture on black. `L12`: black, one colour.
- `L13`: the Buka logo (red, Cyrillic) on black. `L14`: the Nival Entertainment logo.
- `L15`..`L19`: frames of the intro movie, letterboxed on black.
- `L20`: Esc sent during the movie; 2.5 s later the main menu (`MENU-ROUTE-162`) is shown.
- The step at 1 s after start is void: the window was foreground but not yet drawn, and the
  capture held other screen content. It is not part of the record.

**Confidence.** High for the order of the captured frames and for the main menu being drawn
within 2.5 s of the Esc. Unknown whether it appeared at once. Unknown for anything shorter than
the 10.5 s interval between captures, for whether Esc also skips the logos, and for whether the
movie ends by itself.

**Unknown.** The movie's length and its end without input. A run with denser captures and no
Esc settles them.

**Amended.** The Unknown on Esc and the logos is answered by `SESS-337`: a key ends the logo shown and skips the rest and the intro.

### MENU-ROUTE-165

Population: run-02 and run-03, a copy holding 22 install saves, `game9999.sav` and 14 added
files copied in name order (`game9711`..`game9724`) about an hour after `game9999.sav` was last
written.

- Run-02 (`T001`): the list began with the file copied last, then the other added files in the
  reverse of copy order. `game9999.sav` was not first, so a descending file-name order is
  excluded.
- Run-03 (`W004`): after the original rewrote `game9999.sav` in run-02 (at the mission start,
  `V012`), its row, labelled Restart last mission, was first and every other row moved down one.
- Hovering a row shows the tooltip SELECT QUEST TO LOAD (`T002`).
- Down arrow clicks (`U145`..`U154`): after 4 clicks the highlight was on row 5 (`U148`);
  after 10 the first visible row was one lower (`U154`). The clicks between were sent with no
  capture, so "one row per click" and "the view scrolls only from the last visible row" are
  read from these counts, not seen.
- Opened again from the town menu, the dialog showed the list from the top with row 1
  highlighted (`U170`..`U181`, 12 clicks reached the 13th row).

**Confidence.** High for the order observed in `T001` and `W004`. Medium for the arrow
behaviour: three captures after 4, 10 and 12 clicks; the steps between were not captured.
Medium for write time
as the key: the copy gave each added file one time for creation and write, so creation time is
not excluded; only `game9999.sav` separates write time from file name.

**Unknown.** The order of files with equal times; the scroll bar and the up arrow.

### MENU-ROUTE-166

Run-03, steps `W032` (hover Quit: the glow, no tooltip) and `W033` (click Quit). The process
ended 0.9 s after the click; no capture could be taken. The debugger log shows exception
`c0000005` at `7482432e`, outside the game image, then exit code `0xc0000005`.

**Confidence.** Medium for "no confirmation" and "within 1 s": one click, one run, under the
debugger; the process ended 0.92 s after the click through an unhandled access violation (a
fault exit, not a clean close); no capture was possible after the click. Runs 01 and 02 ended
by the tool's quit command, not by Quit, and add nothing. Medium for the exit fault: the
debugger may change the exit path.

**Unknown.** The module of the fault and the exit code without a debugger. No fault was found by reading the routines from Quit to the end of the window (`R1322`, `R0805`); Medium (`EXP-0810`). Run: EN original without a debugger, Quit, read the exit code.

**Amended.** EXP-0810. No confirmation is drawn: button 8 posts WM_CLOSE (`MENU-168`), and its handler `R1322` tears the mission down, clears the screen word and closes the window; the destroy handler `R0805` writes `famehall.dat` and the settings and frees the views. Neither asks a question. High.

## Selection summary bits and the tail of the rectangle notify (EXP-0681)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-191 | In `R0082`, `view+0x144` bit `0x1` is set by an accepted object named `CUnit`, bit `0x4` by a primary object of another owner whatever its class; a `CStructure` sets `0x20`, not `0x1`; no item class name is tested. | High / Medium | ● active | [EXP-0681](../experiments/EXP-0681-rom1-town-save-reads/) |
| MENU-192 | `R0212` reaches its tail (the call of `R0082` at `L12882`) for every input except a drag box in the normal mode that covers no unit of the local participant that is not a structure; a click and every drag in the other mode reach it. | High / Medium | ● active | [EXP-0681](../experiments/EXP-0681-rom1-town-save-reads/) |

### MENU-191

Listing `evidence/listings/pass14/functions.txt` (`R0082`, 885 instructions), `pass14/strings.txt`.

- Class test. For each accepted object the loop calls the object's virtual slot 0 (`CALL [EDX]`, `L19746`), pushes `"CUnit"` (`L19747`, `L19748`) and calls the string compare `R2080` (`L19749`); equal (`TEST EAX,EAX`, `JNZ L19750` at `L19751`) falls into the block that sets `0x1` (`L00692`) and the capability test; any other name jumps to `L19750`. There `"CAirUnit"` (`L00699`) sets `0x2` (`L00698`) and `"CStructure"` (`L00701`) sets `0x20` (`L00700`). The tests are on the class name string, so a derived class with another name matches none of them.
- Owner bit. After the loop `L00703` compares `view+0x140` (the accepted count) with 0 (`JLE L01341`), loads the primary object `view+0x138`, its owner `[+0x14]` and compares it with `[view+0x9b4]` (`L00706`); unequal (`JZ L01341` not taken) sets `0x4` (`L00707`). It tests no class.
- For the three cases: a structure selected alone has the name `CStructure`: `0x20`, plus `0x4` when it belongs to another owner, and `0x1` only if its name were `CUnit`, which it is not; a unit named `CUnit` of another owner: `0x1` and `0x4`; an item: no item class name appears among the three literals, so an item object would set neither `0x1`, `0x2` nor `0x20`, and `0x4` when it is the primary object with a different `+0x14`. Whether an item object can be an accepted object is not read.
- Then `0x24` blanks the command panel with message `0x40a` (`L01344..L19752`, `AI-CURSOR-203`). Older claims cited: `AI-PANEL-061`, `AI-SPELLPOP-287`, `AI-SPELLCAP-288`, `UNIT-VPLAYER-022`, `AI-CURSOR-202`, `AI-CURSOR-203`, `AI-RETREAT-270`. The set sites of `0x1`, `0x2`, `0x20` and `0x4` are re-read here, not new.

**Confidence.** High for the comparisons and jumps named. Medium for the three object kinds: the classes of the objects that reach the loop (selection list at `view+0x110`) were not enumerated.

**Unknown.** Whether an item can be a selection node. `SHOP-180` shows an element appended to a growable array followed by `R0082` (`L19753`, `L19754`); whether that array is the selection list is not read. The run that settles it: click an item, a structure and a foreign unit and read the panel state.

**Extends.** `AI-PANEL-061`, `AI-CURSOR-202`, `AI-CURSOR-203`, `AI-RETREAT-270`.

### MENU-192

Listing `pass14/functions.txt` (`R0212`, 465 instructions); callers by census `callto:R0212` (3 sites, all in `R0211`).

- `[ebp-0x14]` is the click flag: it is 1 when the box is narrower and lower than `[L00618]*10/0x280` (`L19755..L19756`), else 0 (`L19757`). `[ebp-0x10]` starts as `1` when `[L00670]` is zero (`SETZ`, `L00681..L19758`).
- A drag in the normal mode (`[ebp-0x14]==0` and `[L00670]==0`, `L19759`, `L19760`) clears `[ebp-0x10]` and scans the unit rectangles; it sets it to 1 for each covered unit whose owner `[+0x14]` equals `view+0x9b4` (`L01780`) and whose class test `R0214` against `L06401` (the structure class) is zero (`L19761..L06728`). If it stayed 0 the routine jumps to `L19762` (`L19763..L19764`) and returns without the tail.
- Every other branch continues: a click (`JNZ L19765` at `L19766`) and a drag in the other mode (`JNZ L19765` at `L19767`) go to the second scan, and a normal drag with a flagged unit passes `L19768`. The second scan leaves through `JL L19769` at `L19770` when the index is exhausted, or through `JNZ`/`JMP L19769` at `L19771..L19772` after the first hit of a click. `L19769` loads the view and `L12882` calls `R0082`; the optional steps after it test `[L00632]` and `view+0x140` (`L19773..L12846`).
- Older claims cited: `AI-SELECT-065`, `AI-CLICK-050`, `AI-KEYMOD-059`, `VIDEO-069`, `UNIT-VPLAYER-021`.

**Confidence.** High for the flags and jumps named; Medium that no earlier return exists before `L19774`: the listing shows none, the first 20 instructions are the thread-object lookup.

**Unknown.** The meaning of `[L00670]` in play. The run that settles it: drag a box with and without the mode and compare the panel.

**Extends.** `AI-SELECT-065`.

## Multiplayer route

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-168 | Main-menu buttons 1..8 post `0x425`, `0x426`, `0x43b`, `0x428`, `0x418`, `0x422`, `0x429`, `0x10`, each only when its `+0xe4` bit is clear; `0x426` sets phase 0 and shows page `+0x35c` (Medium: the character page). | High / Medium | ● active (branch candidate, amended) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |
| MENU-169 | Outside phase 2, Play on the detailed creation page calls the character-file writer `R2314` and posts `0x451`; `0x45c` routes by kind to `0x454`, `0x455` or `0x452`; what posts `0x45c` after Ok is Medium. | High / Medium | ● active (branch candidate) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |
| MENU-170 | Rows for `frame+0x338` accept results `0x44d`, `0x44e`, `0x44f`; `L06382` creates buttons `0x44f` and `0x44e` (link from dialog `L17936` to `L06382` unread, Medium; `L17937` also pushes `0x44f`). | High / Medium | ● active (branch candidate, amended) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |
| MENU-171 | Cancel in Select Connection returns to the character page outside phase 3 and to the main menu in phase 3; Cancel in the map dialog posts `0x45c`; the character page's Cancel posts `0x421` or closes. | High / Medium / Unknown | ● active (branch candidate, amended) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |
| MENU-172 | Server (`0x422`) sets phase 3 and posts `0x451`; in phase 3 `0x452` calls `R1666` without page `0x452`, and `0x457` skips the character send `R0821`. | High / Medium | ● active (branch candidate) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |

### MENU-168

- The click `R0820` switches on the button index through the table at `L14391`
  (`listings/jt.tsv`, rows `button`); arms 1..8 load the message ids above
  (`listings/functions.txt`, `R0820`). Arm n loads its id only when bit `1 << (n-1)`
  of `+0xe4` is clear (`L17938`..`L17939`). Button 2 is Multiplayer and button 6 is Server
  by `MENU-ROUTE-163`'s run.
- The frame handler `R0701` dispatches `message - 0x416` through the byte table `L12997`
  and the target table `L12998` (`listings/jt.tsv`, rows `message`). `0x426` reaches
  `L17940`.
- Arm `0x426` (`listings/ranges.txt`, range `L17940..L17941`) stores 0 into
  `frame+0x3e0` and into phase `frame+0x6bc`, then calls `R1316`. `R1316` sets
  `[frame+0xe0]+0x70 = 1`, shows `frame+0x35c` through `R0385` and its `vt+0x80`, and sets
  bit `0x400` of `frame+0x3dc` (`listings/functions.txt`).
- The character-list page init `L14910` stores `frame+0x420` at `this+0x68` and calls
  `L16632` on it. Outside phase 2, `L16632` enumerates the network character files (the
  wildcard at `L17919`, pushed at `L17942`), accepts a file
  whose first dword is `0x68436c41` (`AlCh`), takes the 32-byte name at file `+0xc`, and
  sorts files whose dword at `+0x6c` equals `frame+0x3b8` by `CompareFileTime` into the lists
  `+0xe4`/`+0xcc`, others into `+0xf8`. `L14910` also calls `R2317`, the owner of the
  Delete and Rename sound names.

**Confidence.** High for the ids, the dispatch and the arm. Medium that `frame+0x35c` is the
`L14910` page: the store of `+0x35c` and the page's vtable were not read; the link rests on
`MENU-ROUTE-163`'s capture (a list with Delete and Rename) and on `R1316` being the return
target of every Back named in `MENU-171`. The pattern has no directory, so the list reads the
process's current directory (Medium: the launcher's working directory was not read). The text
at `L17919` was read from the string table in an uncommitted pass; the committed listings
hold its address and the site that pushes it (Medium for the text).

**Unknown.** What the list shows per row beyond the name. A run of the EN original that
creates one character and opens Multiplayer again, with a listing of the root before and
after, settles it.

**Amends.** `MENU-ROUTE-163`'s Unknown ("Ok in the Server and Multiplayer screens was not
pressed") is narrowed by a static read: `MENU-169`..`MENU-172` give the messages that follow.
The menu page's "other message ids are not decoded" is replaced by the ids above.

**Amended.** `MENU-555`: a row shows the name only; the files stand newest first by last write time and New Character is the last row.

### MENU-169

- The dialog-closed dispatcher `R0709` (`listings/functions.txt`): for the detailed
  creation page `frame+0x358`, Play in phase 2 calls `R0821` and posts `0x42f`; in any
  other phase it calls `R2314(0)` on `frame+0x420` and posts `0x451`. `R2314` writes
  the network character file unless its registry check fails (`HERO-213`).
- The character page's own non-Cancel close (`L17943`..`L17944`) posts `0x451` directly
  when `frame+0x490` bit 2 is set, with no `R2314` call; with the bit clear it calls
  `R0909` (unread).
- The pre-create page `frame+0x360`: Back posts `0x421` in phase 2 and calls `R1316`
  otherwise; Forward copies name, difficulty and class and calls `R0591` and `R1321`.
  `R1321` shows `frame+0x358`. Both phases use the same two pages.
- Arm `0x451` (`L17941..L17945`): a non-empty `frame+0x3b4` calls `L17946`; otherwise
  it builds `L17947` (Select Connection, `MENU-ROUTE-163`) into `frame+0x33c`. Five
  numbered protocol switches (`L17948`..`L17949`, pushed at `L17950`..`L17951`) on
  the command line preset `frame+0x88` to 0..4, and the bare protocol switch posts `0x445` to
  the new dialog.
- Arm `0x45c` (`L17952..L13683`): a non-empty `frame+0x3b4` posts `WM_CLOSE`. In phase
  0 or 1 it calls `R1301(1)` and `R1303`, then switches on `[L06743]`: 0 posts
  `0x454` (dialog `L17953`, whose page `L06385` owns the serial-port and baud strings),
  1 posts `0x455` (dialog `L17954`), any other value posts `0x452`. In phase 3 it posts
  `0x453` when `[L06743] == 3`, else `0x451`.

**Confidence.** High for the arms and the dispatcher rows read. Medium for the path from
Select Connection's Ok to `0x45c`: the `frame+0x33c` Ok row only frees the dialog, and the
producer of `0x45c` on that path (the dialog's own code, or the network object) was not read.
Medium that `[L06743]` is the chosen provider's kind: its writer was not read. Medium that
each switch address holds the switch named: the texts were read from the string table in an
uncommitted pass, and the committed listings hold only the addresses and the pushes.

**Unknown.** Which provider gives which kind. A run of the EN original that picks the
TCP/IP row in Select Connection and captures the next screen settles it. The path of an
existing character: the character page posts `0x451` at `L17955` when `frame+0x490` bit 2
is set, and no write on that path was read. A run of the EN original that picks an existing
character, presses Play, and lists the file's write time before and after settles it.

**Amends.** None.

### MENU-170

- Arm `0x452` builds dialog `L17936` into `frame+0x338` (`listings/ranges.txt`,
  `L17956`); `L17936` is in no listing.
- Page builder `L06382` (`L17957..L17958`) creates two buttons: `0x44f` with text
  index `0x57` and `0x44e` with text index `0x56` of the string table at `L06197`. Its only
  caller is `L17959@L17960` (`listings/refs.txt`, `callto:L06382`); nothing committed
  links `L17936` to `L17959` or `L06382`. `L17937` also pushes `0x44f` twice
  (`L17961`, `L17962`; `imm:44f`), unread.
- Dispatcher rows for `frame+0x338`: `0x44e` calls `R1667` (phase 1, the world allocator's
  argument is the phase; posts `0x459` or `0x45c`); `0x44f` calls `R1323` with
  `frame+0x6b8 = 0`; `0x44d` calls `R1666` (phase 3, posts `0x459`). The only other
  producer of `0x44d` and `0x44e` is `R1939`, a different class.
- `R1323` (`listings/functions.txt`) stores phase 0, the wait switch (`L17963`, pushed
  at `L17964`) stores -1 into `[L17965]`, a failed `R0912` posts `0x41d`, a message
  box can post `0x41d`, and the end posts `0x457` when `frame+0x418` is nonzero and `0x459`
  otherwise.
- Arm `0x459` (`L17966..L17967`): the map switch (`L17968`, pushed at `L17969`) on
  the command line copies the map name into `frame+0x6b4` and posts `0x457`. Otherwise it
  builds `L15881` (the map dialog, `SESS-100`) with `&frame+0x6b4` into `frame+0x364`. The
  dispatcher's `frame+0x364` row posts `0x457` for any result but `0x446`.
- Arm `0x457` (`L17966..L17970`): outside phase 3 it calls `R0821` on `frame+0x420`;
  `R0821` sends the stored character through `R1377` when the file's flag bit 0 is
  clear (else `R0822`), and compares an elapsed value with 15000 (`0x3a98` at `L17971`,
  after a call through `EDI`); on failure it stores `0x1008` in `[L06740]`. A failure shows
  a message box and posts `0x45c`. Then `R0099(0)`; zero shows a box and posts `0x45c`.

**Confidence.** High for the arms, the message rows and the two button ids of `L06382`.
Medium that `L06382` builds the page `0x452` shows: the link from `L17936` is unread.
Medium for which button the player sees as "create" and "join": the text table's source was
not read. Medium that the 15000 is milliseconds: the clock `EDI` holds was not read. Medium
that each switch address holds the switch named (texts read in an uncommitted pass).

**Unknown.** The captions of `0x44e` and `0x44f`. A run of the EN original that reaches page
`0x452` and captures it settles them.

**Amends.** `SESS-PHASE-002` names the phase-1 and phase-3 starts; this card adds the controls
that reach them and the phase-0 start `R1323`.

**Amended.** `HERO-243`: its arm `0x457` text sends the stored character through `R1377`
when flags bit 0 is clear and else through `R0822`; `R0821` sends `0x48` also in phase 2
and sends no character message when bit 0 is clear and the count `+0x118` is 0.

**Amended.** By `UNIT-440`: the string table is `dialogs.txt`; text 0x56 is "Create" (`0x44e`) and 0x57 "Join" (`0x44f`).

### MENU-171

- Dispatcher rows (`listings/functions.txt`, `R0709`): `frame+0x33c` result `0x446`
  posts `0x421` in phase 3 and calls `R1316` otherwise; `frame+0x364` result `0x446` sends
  `0x446` to `frame+0xcc` and posts `0x45c`; `frame+0x338` results other than `0x44d`,
  `0x44e` and `0x44f` post `0x421`; `frame+0x39c` result `0x445` posts `0x421`; `frame+0x360`
  Back calls `R1316` outside phase 2.
- The `frame+0x35c` row (the character page, Medium by `MENU-168`), result `0x446`
  (`L17972`, `L17973`): when the string at `frame+0x3b4` is empty it posts `0x421`,
  otherwise it posts `WM_CLOSE` (`0x10`).
- Arm `0x421` (`L17966..L17967`) calls `R0816` when `frame+0x3dc == 0`.

**Confidence.** High for the rows. High that `0x421` reaches the main menu in phase 3:
`MENU-ROUTE-163` saw Server's Select Connection Cancel return to the main menu. Medium that
`0x446` is the Cancel result of each dialog: the dialogs' own key and button code was not read.

**Unknown.** What Esc does on each screen. A run of the EN original that presses Esc once on
the character page, the creation pages, Select Connection, page `0x452` and the map dialog,
with a capture after each, settles it.

**Amends.** None.

**Amended.** `MENU-550` and `MENU-557` settle Escape on the character page, the connection pages, the game list and the map dialog. The creation pages stay Unknown.

### MENU-172

- Arm `0x422` (`listings/ranges.txt`, `L17974..L14387`): with `frame+0x3dc == 0` and no
  server running it takes the session name from the session switch (`L17975`, pushed at
  `L17976`) or a 0x20-byte default into
  `frame+0x430`, stores phase 3 and posts `0x451`. With `frame+0x3dc == 1` it builds dialog
  `R1229` instead.
- Arm `0x452` calls `R1666` in phase 3; otherwise it builds `L17936` into `frame+0x338`.
- Arm `0x457` tests phase 3 before `R0821` and jumps past it.
- Arm `0x440` calls `R1665`: phase 3, protocol 4, the address from the address switch
  (`L17977`, pushed at `L17978`).

**Confidence.** High for the arms. Medium that phase 3 runs no local character: the world and
join paths of phase 3 were not read past the start. Medium that each switch address holds the
switch named (texts read in an uncommitted pass).

**Unknown.** None beyond `MENU-171`'s Esc.

**Amends.** None.

## Selection summary reset and the hit-rectangle append (EXP-0685)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-205 | `R0082` zeroes `view+0x144` at `L00691` on every call, so no bit survives from the last selection; per accepted object it ORs `0x1` only for the name `CUnit` when session `+0x3dc` is 1 or has mask 2; otherwise the word is 8 or `0xc`. | High | ● active (branch candidate) | [EXP-0685](../experiments/EXP-0685-rom1-div-ready/) |
| MENU-206 | The hit-rectangle append `R1821` has 4 rel32 call sites and no dword reference, all four in the painter AI-768 reads. Whether a ground sack's draw path reaches one of them is not read, so whether a click can accept a sack is Unknown. | High / Unknown | ● active (branch candidate) | [EXP-0685](../experiments/EXP-0685-rom1-div-ready/) |

### MENU-205

Listings `evidence/n1/listings/selhead-0.txt` (`R0082..L20586`, 226 instructions) and `seltail-0.txt`
(`L19750..L20587`, 73 instructions); counts in `evidence/derived/d1-counts.tsv`.

- Reset. The one branch before the reset (`JE L20588` at `L20589`, on the thread lookup) rejoins at `L20590`;
  `L01331` stores 0 at `view+0x140` and `L00691` stores 0 at `view+0x144`. No exit lies between the entry and that
  store, so every call starts the word from 0.
- Acceptance. The walk loads the node object `[node+0xc]` (`L20591`) and its word `+0x7c` (`L11192`); zero
  (`CMP ..., 0`, `JE L01338` at `L11194`) skips the object. An accepted object increments `+0x140`; the first one
  becomes the primary `+0x138` (`L20592..L07750`, guarded by `CMP [ebp-0x20], 0`, `JNE L20593`).
- Mode gate, per accepted object. `L11196` compares the session word `+0x3dc` with 1 (`JE L20594`); otherwise
  `L20595` tests bit 2 (`JE L11198`). On that jump `L00702` stores 8 into the whole word and the loop continues
  (`JMP L20596` at `L01338`), so in other modes each accepted object rewrites the word to 8.
- Class name, per accepted object. `"CUnit"` equal (`TEST EAX,EAX`, `JNE L19750` at `L20597` not taken) ORs `0x1`
  (`L00692`); `"CAirUnit"` ORs `0x2` (`L00698`); `"CStructure"` ORs `0x20` (`L00700`). No other store of the
  word lies in the two windows.
- Owner bit, once after the loop. `L00703` compares `+0x140` with 0 (`JLE L01341`), then `L00706` compares the
  primary's `[+0x14]` with `[view+0x9b4]` (`JE L01341`); unequal ORs `0x4` (`L00707`).
- The three cases, from the branches above, hold when session `+0x3dc` equals 1 or has mask 2 (`L20598`,
  `L20599..L11197`); otherwise each accepted object rewrites the word to 8 at `L00702` and the owner test after the
  loop (`L00703..L00707`) can still add `0x4`, so the word is 8 or `0xc`. While the Esc panel is up (mask 8 added,
  `MENU-208`) the cases do not apply. A selection whose accepted objects are one structure named `CStructure`: `0x1`
  clear, `0x20` set, `0x4` set exactly when the structure's `+0x14` differs from `view+0x9b4`. A selection of a unit
  named `CUnit` of another player: `0x1` set and `0x4` set when that unit is the primary (the first accepted object of
  the table walk). An item: see `MENU-206`.

**Confidence.** High: each store and its guarding compare and jump are in the committed windows, and the reset has no
bypass. The windows end at `L20586` and `L20587`; the capability block `L20586..L19750` between them is
`MENU-191`'s and `AI-SPELLCAP-288`'s read (the `0x200` set site); this experiment did not decode it.

**Extends.** `MENU-191`, `AI-PANEL-061` (the force-8 arm is a per-object store inside the loop), `AI-CURSOR-202`.

### MENU-206

Census of pass N1 (`evidence/n1/callers.tsv`, `dwordrefs.tsv`; counts in `evidence/derived/d1-counts.tsv`).

- The append `R1821` writes the hit-rectangle list `view+0x110` and the id array `view+0x124` (`AI-768`). Its rel32
  call sites over the decoded `.text` are 4: `L17453`, `L17454`, `L17455`, `L17456`, the four registration
  sites `AI-768` reads in the painter `R0379..L01621` (two structure, one ordinary unit, one air unit). No dword
  in the image equals the entry.
- An object is accepted by `R0082` only when its `+0x7c` is nonzero (`MENU-205`), which the notify slot `R1306`
  stores (`MISSION-065` names CBackPack among the classes whose select slot is `R1306`).
- `ANIM-CATEGORY-084` and `TERR-SPR-137` place CBackPack in painter phase 3 with the selector 4 units. The census does
  not show that a sack's draw path misses the four sites.

**Confidence.** High for the census of rel32 calls and dword references (a rel32 jump to the entry and a call through a
register are not censused). Unknown for the sack: `AI-768` lists the sack's registered rectangle as Unknown;
`ANIM-CATEGORY-084` and `TERR-SPR-137` place CBackPack in painter phase 3 with the selector 4 units; `MISSION-065`
names CBackPack among the classes whose select slot `R1306` stores `+0x7c`.

**Unknown.** Whether a ground sack's draw path reaches one of the four sites, whether another registration site exists,
and whether a click or box selection accepts a sack. The run that settles it: the EN original, a mission with a ground
sack beside an own unit; click the sack, then box-select across it, and record whether the command panel and selection
voice react.

**Extends.** `AI-768` (the call-site and dword census), `MISSION-065`, `ANIM-CATEGORY-084`, `TERR-SPR-137`,
`AI-SELECT-122`.

## Widget 8 object choice and the unit card call (EXP-0685)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-207 | Widget 8 (`R0349`) skips the hover lookup when session `+0x3cc` is nonzero and then reads the primary selected object only when exactly one is selected; a non-structure object goes to the unit card `R0877`, which draws text. | High | ● active (branch candidate) | [EXP-0685](../experiments/EXP-0685-rom1-div-ready/) |

### MENU-207

Listings `evidence/n2/listings/w8-0.txt` (`R0349..L01382`, 225 instructions, to its `RET` at `L01381` and the
found-value block after it) and `cardhead.txt` (`R0877`, 256 instructions, capped).

- Hover. `L06395` loads the hover id word `view+0x990`; zero (`TEST CX,CX`, `JE L20600` at `L20601`) skips the
  lookup; `L06396` loads session `+0x3cc` and nonzero (`JNE L20600` at `L20602`) also skips it with `EAX` = 0
  (cleared at `L20603`). A found node sends control to `L06399`, which loads the node value `[node+0xc]` into `EBX`,
  sets `EAX` = 1 and jumps to `L20604`.
- Choice. At `L20604` a nonzero id with a found value (`JE L06400` at `L20605` and `L20606` not taken) takes the
  hovered object; otherwise `L06400` compares `view+0x140` with 1 (`JNE L20607`) and only then takes
  `view+0x138`. With session `+0x3cc` nonzero the hovered object is therefore never read, whatever the id.
- Class. Each path tests the object with `R0214` against the record `L06401` (`CStructure`, `MENU-070`); a match
  goes to `ESI` (the three lines of `MENU-071`, the first indexed by `[ESI+0x20] - 1`), a miss to `EBP`.
  `L20608` tests `EBP` (`JE L20609`) and calls `R0877` at `L06402` with the object and the widget's screen
  rectangle. With neither register set (no resolved hover and a selection count other than 1) no readout and no card
  is drawn; the two background blits through `[L11976]` (`L20610`) and `[L11600]` or `[L11598]` by screen
  width (`L20611`) run in every case that passes the `+0x3dc == 1` gate (`JNE L01385` at `L20612`).
- Card. `R0877` computes the detail level in `[ESP+0x14]` (`L17088..L17091`) and draws its first text through
  `R0571` at `L20613`; its first 256 instructions hold no `RET`. So a non-structure object gets the unit card
  text, not nothing and not the three structure lines; its rows are `UNIT-145`, `SAV-1126`, `HERO-254` and `TEXT-135`.
- `+0x100`. The ratio's second word is the Buildings table word chosen by the message's class byte (`MENU-072`):
  parameter 3 of the structure class, 3 for classes 15/16, 1 for 28/29 and 0 (shown as 1000) for 34/35/39/40/66
  (`UNIT-155`). The runtime class (`CStructure`, `CBridge` or a wooden bridge) does not select the word.

**Confidence.** High for the branches, the two object sources and the call, all in the committed windows. The card
window is capped at 256 instructions; the statement is only that it draws before any return in that window.

**Unknown.** Parameter 3 of the structure classes that are not usable (including the bridge classes) was not read from
the installed `structures.reg`; the read that settles it is the Buildings rows of both roots.

**Extends.** `MENU-070` (the `+0x3cc` and count branches), `MENU-071`, `MENU-072`.

## Cursor under the mission Esc panel (EXP-0685)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-208 | Under the Esc panel the first present shows the last setter call's cursor; later ones show slot 0 unless a setter call runs (Medium). No stored-pointer caller. Three selectors need the word 1; the fourth (`R1205`) runs on `0x402`. | High / Medium | ● active (branch candidate) | [EXP-0685](../experiments/EXP-0685-rom1-div-ready/) |

### MENU-208

Census of passes N4 and N5 (`evidence/n4/callers.tsv`, `dwordrefs.tsv`, `imm.tsv`; `evidence/n5/entries.tsv`) and the
four handler windows of pass N6 (`evidence/n6/listings/h R1204.txt`, `h R1206.txt`, `h R1205.txt`, `h R0350.txt`);
counts in `evidence/derived/d4-counts.tsv`.

- Setter population. The cursor setter `R0320` has 69 rel32 call sites (51 distinct entry candidates); no dword in
  the image and no immediate operand in the code equals `R0320` or the manager initialiser `R0321`, so neither is
  called through a stored pointer that holds its address. `R0321` has 2 rel32 sites: `L19573` (the setter) and
  `L19572`, whose routine was not decoded here (`MENU-177` places it in `R2032`).
- Order at the panel. `R0361` presents at `L01482` before the panel's own draw and only then calls the setter with
  `[L01211]`, slot 0 `default`, at `L19601` (`MENU-177`, `AI-CURSOR-221`). The first frame with the panel therefore
  carries the cursor set by the last setter call before the Esc key; every later present carries slot 0 unless another
  setter call runs.
- The four pointer selectors. `R1204` calls `R0319` at `L20614` only after `CMP [session+0x3dc],1` and
  `JNE L20615` (`L20616`); `R1206` calls `R0336` at `L01346` after `CMP [EDX+0x3dc],1`, `JNE L06302`
  (`L20617`); `R0350` calls `R0337` at `L01380` after `CMP [EDI+0x3dc],EBX` with `EBX` = 1 (`L20618`,
  `L20619`, `JNE L20620`). `R1205` calls `R0338` at `L01363` after `TEST byte [EBP+0x3dc],3`,
  `JE L11924` (`L20621`), which a mission word with bit 3 added still passes; that call is in the `0x402` arm
  (`MENU-180`). The panel adds bit 3 (`R0361`), so the first three selectors never run while it is up; the fourth
  runs on message `0x402`, and the idle branch and the pacer routines do not post it while the panel is up (four other
  `push 0x402` routines were not read).
- Message `0x402`. The code holds 8 `push 0x402` sites: the idle handler `L02963`, which the bit-3 branch skips
  (`DLG-STOP-012`), three in the pacer routines `R0454` and `R0640` (`L13537`, `L20622`, `L20623`), which
  that branch also does not run (`DLG-STOP-012`), and four at `L20624`, `L20625`, `L20626`, `L20627`, whose
  routines were not read (the N6 windows from the nearest call targets ended at a return before them).
- The map hover selector `R0219` leaves before any setter call unless the word is 1 (`MENU-177`). The panel receives
  every mouse message as the root's capture object (`MENU-INPUT-016`); its button bodies hold no setter call
  (`MENU-177`).

**Confidence.** High for the census counts, the four gates and their jumps, and the order at the panel. Medium that
the cursor stays at slot 0 under any pointer movement: 45 of the 51 entry candidates (all but the four selectors,
`R0219` and `R0361`) were not read for reachability while the panel is up (one, `R0701` at `L20628`, is the main window procedure, arm unread), the four `push 0x402`
sites near `L20624` are unclassified, and stores to the manager's `+0x4` through a register base other than in
`R0321` were not searched.

**Unknown.** The run that settles it: the EN original, hover a hostile unit (attack cursor), press Esc, record the
cursor sprite on the first frames and while moving the pointer over the panel's buttons and off the panel.

**Unread selectors.** Three selectors `MENU-177` names (`R0343`, `L01289`, `L01290`) were not read in any
window here.

**Amends.** `MENU-177` (its Unknown on stored-pointer callers and on four of its seven named selectors).
**Extends.** `AI-CURSOR-221`.

## The second sheet painter's owner (EXP-0696)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-215 | In the instructions censused, the sheet painter class `L14068` is constructed only as child `0x462`, (0,0)-(160,480), of a `L21316` page built by the main screen constructor `R0315`; it is not a child of the final stage. | High / Medium | ● active (amended, branch candidate) | [EXP-0696](../experiments/EXP-0696-rom1-div-fresh2-a/), [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md) |

### MENU-215

Population: the `.text` immediate census of `L14068` and of `L21316` and their dword forms
(`evidence/n1/imm.tsv`, `evidence/n1/dwordrefs.tsv`, `evidence/n2/imm.tsv`, `evidence/n2/dwordrefs.tsv`), the rel32
census of `L21317`, `R1166`, `L21318`, `L21319` (`evidence/n2/callers.tsv`) and windows `w-R1166`
(`R1166..L21320`, 150 instructions, to its `ret`) and `w-430140` (37 instructions), passes N1 and N2; the rel32
and dword census of the default constructors `L21321` and `L21319` (`evidence/n3/callers.tsv`,
`evidence/n3/dwordrefs.tsv`), pass N3.

The sheet painter class `L14068` is constructed, in the instructions censused, only as child `0x462`, rectangle
(0,0)-(160,480), of a page object of class `L21316`; the argument constructor of that page has one rel32 caller, in
the main screen constructor `R0315`. Callers of the default constructors `L21321` and the page's `L21319`
side were not found by the census (Medium); an indirect route is not excluded.

- Vtable stores. `L14068` occurs as an immediate at three sites, `L21322`, `L21323` and `L21324`, each
  `mov dword ptr [esi], L14068`, and as a dword only inside those three instructions; no data section holds it.
  The registry places the sites in a default constructor `L21321`, an argument constructor `L21317` and a
  destructor `L21325` (names only).
- Default constructors. Pass N3 finds no rel32 call or jump site of `L21321` or of `L21319` and no dword equal to
  either address in any section.
- Creation. `L21317` has one rel32 caller, `L21326` in `R1166`. There the pushes are the parent `esi`, `0x1e0`,
  `0xa0`, `edi`, `edi`, `0x462`, with `edi` zeroed at `L21327`: id `0x462`, rectangle (0,0)-(160,480), stored at
  `this+0x74` (`L21328`). The same routine builds `0x461` through `L21329` with (480,0)-(640,238) at `+0x78`,
  `0x463` through `L21330` with (160,0)-(480,480) at `+0x7c`, and `0x464` through `L21331` at `+0x80` from a
  rectangle derived from the `+0x7c` child's extent; it adds `+0x74`, `+0x78` and `+0x7c` to its list (`L21332`,
  `L21333`, `L21334`).
- Owner. `R1166` has two rel32 callers, `L21335` and `L21336`; `L21316` is stored at `L21337`, `L21338`
  and `L21339` only. The argument constructor `L21318` has one rel32 caller, `L21340`, inside the main screen
  constructor `R0315`, which also builds the final stage `R1314` at `L06735` (`TOWN-242`).

So `L14068` is not a child of the final stage built by `R1215`; the `L21316` page is a separate child of the
same frame constructor, and whether that page is shown with the generator's final page is Unknown, so alternative
(a) of `TOWN-539` stays open for the page the player sees. The final stage's own fourth child stays the `+0x7c` child
`0x45a`, (160,0)-(480,480) (`TOWN-232`).

**Confidence.** High for the census hits, the push order and the rectangles in the windows. Medium for "only": the
default constructors `L21321` and `L21319` have no rel32 caller and no dword form in the census, and an indirect
or computed route to them is not excluded; the identity of the `L21316` page on screen is not read.

**Unknown.** Which screen shows the `L21316` page, and what the final stage shows at x [0,160) and x [480,640)
below y 238 beyond the `+0x74` child's rows (`TOWN-539`). Run: the EN original, open the character generator's
final page and a hero detail page; compare the two left columns.

**Amends.** `TOWN-539`: the class is not a child of the final stage; alternative (a) stays open for the page shown.
`TOWN-245`: its placement of `R2017` as a slot of the `+0x7c` child's vtable at `+0xb4` is contradicted by the
class `L14068` vtable placement read in `TOWN-539` W12; the sibling page's own `+0x7c` child `0x463` at
(160,0)-(480,480) shares the final stage's geometry; not resolved here. **Builds on.** `TOWN-232`, `TOWN-242`.

**Amended.** By `MENU-526`: in the EN run the final stage shows the figure of the chosen hero in an oval whose frame lies at x [466,640), y [238,480).

## Armed Cast sound and the spellbook close (EXP-0685)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-209 | The Cast popup's slot-7 request is `ibook` at priority `0xdc`; the close re-posts `0x408` (`+0x6c`, `+0x60`, `+0x5c` get -100, 1, 1) and leaves the current slot; right-button slots set it to -1 (Medium: `TOWN-211` via `MENU-195`). | High / Medium | ● active (branch candidate) | [EXP-0685](../experiments/EXP-0685-rom1-div-ready/) |

### MENU-209

Window `evidence/n7/listings/rm R0384.txt` (`R0384..L20629`, 55 instructions, to its `RET 4`); census
`evidence/n7/callers.tsv`, `dwordrefs.tsv`; counts in `evidence/derived/d5-counts.tsv`.

- The request. `R0383` passes registry slot 7 (`[[L01636] + 7*4]`), the effects volume `[L02733]` and `0xdc`
  to `R0386` (`MENU-180`); slot 7 is `ibook` and `0xdc` is its priority, with pan 0, frequency 0 and no test of a
  playing copy (`VIDEO-SFX-099`, `SHOP-SOUND-134`). The request takes the sample's first duplicate without the playing
  bit, then the first empty or nonplaying global channel, else the first channel at the lowest priority strictly below
  `0xdc`; with none it ends silently (`VIDEO-SFX-086`). So it sounds whenever a sound device exists and fewer than all
  channels hold priority `0xdc` or above.
- The close `R0335` stores only stack locals (`MENU-180`). Its removal call `R0384` walks the owner's list at
  `+0x1c` and, on the matching entry, removes it (`L20630`), stores 0 at the removed object's `+0x30` (`L20631`)
  and changes only the owner's `+0x34` and `+0x38` (`L20632`, `L20633`, `L20634`). No store reaches the popup's
  current slot `+0x60`, which therefore keeps its value (`MENU-065`: written by the constructors, the `0x411` and
  `0x417` arms, the click routine and two `-1` stores).
- The three fields. The close posts `0x408` to `campaign+0xd4` like the show, so the three receivers store `-100` at
  `+0x6c`, 1 at `+0x60` and 1 at `+0x5c` again (`MENU-180`); the close sets them, it does not clear them.
- The `-1` stores. `R1194` sits at `L20635` and `R1195` at `L20636` (`.rdata`), slots `+0x60` and
  `+0x64` of the spellbook popup's vtable `L16050` (`SHOP-SOUND-134` names that vtable). By the slot order of
  `TOWN-211` as `MENU-195` states it, these are messages `0x204` and `0x205`, the right button.
- Callers. The close has 8 rel32 sites (`L01634`, `L20637`, `L20638`, `L20639`, `L20640`, `L20641`,
  `L01649`, `L09755`) and no dword reference; the show has 3 (`L01635`, `L20642`, `L01648`).

**Confidence.** High for the window, the census and the slot positions. Medium for "it sounds": it composes
`VIDEO-SFX-086` and `VIDEO-SFX-099` (High) with runtime channel occupancy, and the three callees of `R0384`
(`R1868`, `R1869`, `L20643`) were not read. Medium for the right-button identity of the two slots, taken from
`TOWN-211` (partially retracted) through `MENU-195`.

**Unknown.** The run that settles the sound: the EN original, select a mage, press C with no other sound playing and
again during combat noise, and record the audio channel.

**Amends.** `MENU-064` (its Unknown on whether `R0386` plays).
**Extends.** `MENU-180` (its Unknown on the buffer choice), `MENU-065` (its Unknown on the close).

## Double-click slot of push buttons and school cells

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-195 | In the vtables of the push button, the school cell and a second button class, slot `+0x5c` (message `0x203`) is `L12103`, which returns 0 and does nothing; the press slot `+0x54` is the class's own press routine. | High / Unknown | ● active (amended, branch candidate) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/) |

### MENU-195

Instrument: dword table dumps of three vtables (pass N25) and the stub body (pass N26); counts in `evidence/derived/b5-b14-counts.tsv`.

- Slots. `TOWN-211` maps the mouse messages `0x201..0x206` to the final slots `+0x54`, `+0x58`, `+0x5c`, `+0x60`, `+0x64`, `+0x68`. The tables at `L16067`, `R2020` and `L03644` (44 slots each, `evidence/n25/tables.tsv`) hold at `+0x54` the routine `R0778` (first and third tables) or `L12172` (school cell), at `+0x58` `R0779` or `R1548`, and at `+0x5c` the same routine `L12103` in all three; `+0x60` and `+0x64` hold `L12104` and `R1889`. `TOWN-473` records the same shared stubs (`R1812`, `L12103`, `L12104`, `R1889`) in the town view's vtable at `+0x58..+0x64`.
- The stub. `L12103` is two instructions: `xor eax,eax` and `ret 0xc` (window `w L12103`). A double-click message that reaches this slot of these classes does nothing and returns 0. The slots `+0x60` and `+0x64` stubs were not read.
- Not read. Whether the frame delivers a second press as `0x201` or as `0x203`; the main and game menus' classes; the source-4 and other-source arms of the base press; the first-press body `R0778` was not re-read (older claims name it).

**Confidence.** High for the table contents and the stub body. Unknown for the second press as the player sees it, and for the menus.

**Unknown.** What the second press does. The run that settles it: the EN original, two fast presses on a push button and on a school cell, logging the messages that reach the control (`0x201` against `0x203`) and the press routine's calls.

**Amended.** By `MENU-340`: the press and release bodies are read. The second press does nothing, and the release after it does nothing because the first release cleared the pressed state.

## First-game cursor manager, panel input and documents panel

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-176 | The 12 call sites of R0323 are the cursor setter, the poll and routines whose callers were read only in part (Medium); the poll draws frame index 1+ when the use count is 1 (Medium for the mission map; Unknown for town). | High / Medium / Unknown | ● active (amended) | [EXP-0679](../experiments/EXP-0679-rom1-client-ui/) |
| MENU-177 | No instruction with the absolute operand L00619 stores to it (23 references, all loads); stores through the manager pointer L01181 were not searched; pointer position's effect on the cursor under an Esc panel is Unknown. | High / Medium / Unknown | ● active (amended) | [EXP-0679](../experiments/EXP-0679-rom1-client-ui/) |
| MENU-178 | R1160: arrows take element 1 on hover and 2 on press, OK 2 on hover and 3 on press, all 0 on leave; OK element 1 (Ok_on) is selected by no arm of this routine; other writers and the paint reads were not read. | High | ● active | [EXP-0679](../experiments/EXP-0679-rom1-client-ui/) |
| MENU-179 | A typed character reaches menu rows through R0774, R0390 and a child walk that stops at the first nonzero result; equal accelerators go to the earlier row in append order (Medium), unless the focus child answers first (Medium). | High / Medium | ● active | [EXP-0679](../experiments/EXP-0679-rom1-client-ui/) |
| MENU-180 | Armed Cast: 0x408 reaches three handlers that write +0x6c, +0x60 and +0x5c; slot 7 goes to R0386; R0335 stores no spell word in its body; R0310 reads +0x6c (MISSION-087), other readers Unknown. | High / Medium / Unknown | ● active | [EXP-0679](../experiments/EXP-0679-rom1-client-ui/) |

### MENU-176

- Direct call sites of `R0323` (the 12 of `AI-CURSOR-172`), the containing routine and that routine's direct callers (`evidence/pass1-fns.txt`, `evidence/pass4.txt`): `L01183` in `R0321` (callers `L19572`, `L19573`); `L01184` in `L11141` (one caller, `L19574` in `R0370`); `L01185` in `R0370` (260 callers); `L01186` in `L11142` (one caller, `L19575`); `L01187` in `R0367` (10 callers, one of them `L01490` in `R0361`); `L01188` in `L11147` (one caller, `L19576` in `R0370`); `L01189` in `R2321` (callers `L19577`, `L19578`, `L19579`); `L01190` in the routine that starts at `L19580` (the window shows returns at `L19581` and `L19582` before it); its callers were not read; the 2 callers of `L19583` do not apply; `L01191` in `R2048` (3); `L01192` in `R2036` (1); `L01193` in `R1658` (5); `L01194` in `R2035` (1).
- `R0370` read to its `RET` (185 instructions, `evidence/pass2-wins.txt`). `L19584`/`L19585` compare elapsed time with the period at `+0x2c` and jump to `L19586` when not above; `L19587`/`L19588` jump to `L19586` when the frame count at `+0x28` is not above 1. Otherwise `+0x24` is incremented (`L19589`/`L19590`), reset to 0 at `L19591` when it reaches the count (`L19592` `JL`), then `L19593` calls `R0322` and `L01185` calls `R0323`.
- `R0322` decrements `+0x20` and, at zero with `+0x4` set, jumps to `R0325`; `R0323` calls `R0324` only when `+0x20` is 0 and `+0x4` is set, then increments (`evidence/pass4.txt`, 309-instruction window `R0321`-`L11141`). `R0324` pushes `[ESI+0x24]` as the third argument of its vtable `+0x18` blit. So the sequence in `R0370` ends in a primary-surface blit of frame index `+0x24` when the count was 1 on entry.
- The present's own cursor block draws `mgr+0x24` as well (`AI-CURSOR-218`). Registered counts above 1 exist for move 5, swarm 5, attack 10, defend 8, patrol 8, cast 14, pickup 15, dice 15 and wait 10 (`SPR16A-CURSOR-046`). A path that reads the counter at 1 or higher and draws that index therefore exists in the program for those cursors.
- Per-frame sites: `R0370` is called with `ECX = L01181` at `L19594` and `L19595`, each between the unlock `R0312` and the lock `R0346` (`evidence/pass5.txt`); `-fns` attributes them to `L01620` inside the map-view frame routine (`AI-CURSOR-205` names that attribution an artefact; the routine is `AI-CURSOR-233`'s map-view frame routine). The trip counts of the loops around them were not read. The other callers read are the modal loops `R2036` (message pump bounded by `CMP EAX,0x1388`), `R1658`, `R2035`, and the event routines in the list above. `R0455` (62 instructions to its `ret`) calls the poll at `L11135`, `L19596` and `L19597` around a loop paced by `timeGetTime` against `[this+0x3ec] + (idx+1)*[this+0x3f0]`; its caller is `L09411`; `TOWN-481` reads that caller as the idle routine and `TEXT-HOVER-048` reads the poll. Whether the idle routine runs once per frame in town was not read (Unknown). No call site of `R0323` was shown to run once per frame by a read caller; the poll `R0370` is called from the map-view routine at `L19594` and `L19595` (`TERR-SPR-137` gives the span of that routine) and from `R0455`, and the loops around those sites were not read (Medium). In `R0323` the "count was 1 on entry" test is the use count at `+0x20`.

**Confidence.** High for the call-site list, the gates, the increment and the blit argument (instruction windows). Medium that `L01185` runs on mission frames: it rests on the two map-view call sites with unread loops. Unknown for town play: the 260 callers of `R0370` were classified only by containing routine (`R1486` 37, `R0133` 37, `R1672` 26, `R1906` 15 are the largest) and none was read. The callers named above are direct `E8` calls; stored-pointer and indirect calls to `R0370` and `R0323` were not enumerated. The 12 sites are the cursor setter, the poll, and routines whose callers were read only for `L11141`, `L11147` and `R2321` and the modal loops `R2036`, `R1658`, `R2035`; the callers of `L11142`, `R0367`, `L19580` and `R2048` were not read (Medium). Where the poll runs with the use count at 1, a cursor registered with more than one frame is drawn at index 1 and above (Medium for the mission map; Unknown for town).

**Unknown.** Whether the idle cursor animates in town. A run of the original at the town screen with a cursor of 5 or more frames (move), with a capture sequence of the pointer, settles it.

**Amends.** `AI-CURSOR-172` and `AI-CURSOR-222`: their Medium clause (cadence of the 11 untraced callers) is narrowed here for the poll site; the grades of those cards are unchanged. Cites `TEXT-HOVER-048`, `TOWN-481` and `TERR-SPR-137`.

**Amended.** By `MENU-344`: the poll has no screen test, so it advances a multi-frame cursor in the town too. The open town screens are left with a one-frame cursor; `wait` animates while a screen loads.

### MENU-177

- A scan of every section for the dword `L00619` returns 23 hits, all in `.text`, all `MOV reg,[d32]` loads; none is a store (`evidence/pass4.txt`). No instruction with the absolute operand `L00619` stores to it (23 references in the whole image, all loads); `AI-CURSOR-172` reads `R0320` to `R0321` as the routine that writes it. Stores through the manager pointer `L01181` in other routines were not searched. The word is `+0x4` of the manager at `L01181`, stored by `R0321` (`AI-CURSOR-172`). `R0321` has 2 direct callers: `L19572` in `R2032` and `L19573` in `R0320`. `R0320` has 69 direct call sites in `.text`; none lies in a routine of the Esc panel constructors `R0362` and `R0363` (`MENU-ITEM-011`, `MENU-ITEM-012`) or in the button-class bodies `MENU-116` read (`R1852`, `R2139`, `R0780`).
- `R0361` (window `R0361`-`L19598`, read to its `RET` at `L19599`): ORs `0x8` into the session word `+0x3dc` (`L03329`), or `0x8000` when the panel is the one at `+0x3a8` (`L03406`); appends the panel to the list of the object at `+0xcc` through `R0385`; locks, draws (`R0732`), unlocks (`L01481`) and presents through `R0364` (`L01482`); calls the panel's vtable `+0x34` (`L01483`); then loads `[L01211]` (`L19600`) and calls `R0320` (`L19601`); then, when `[L00210]` is nonzero, calls `R0367` on `L01181` (`L01490`) and `R0111`.
- `[L01211]` has one store, at `L10072` inside `R0220`, and is registry slot 0 `default` (`SPR16A-CURSOR-067`).
- `R0219` starts with `L01297 CMP [ECX+0x3dc],1`, `L19602 JZ L01303`, `L01615 JMP L01298` (its single exit, `AI-CURSOR-233`). With a bit set by `R0361`, the word is not 1 and the routine leaves before any call to `R0320`.
- Values: the present inside `R0361` at `L01482` composites the cursor left by the last earlier write (the map hover routine or another `R0320` caller); every present after `L19601` composites the default cursor. The pointer position is not an input to the present's cursor block (`AI-CURSOR-218`), Whether the pointer position changes the cursor while the panel is shown is Unknown: only `R0219` was read as gated off by the session word; the other pointer-driven selectors among the 69 call sites of `R0320` (`R0319`, `R0336`, `R0338`, `R0337`, `R0343`, `L01289`, `L01290`; `AI-CURSOR-191`, `204`, `206`) were not read for that gate.

**Confidence.** High for the 23-hit scan, the `R0361` order and the gate. Medium for the runtime values: calls to `R0320` through a stored pointer were not enumerated (no scan for the dword `R0320` was run), the callees of the panel's buttons were not read, and which routine wrote the pre-panel value is not identified. Unknown for the effect of pointer position while the panel is shown (the Unknown below). The store negative is bounded to instructions with the absolute operand.

**Unknown.** The pre-panel value at the first present and whether the pointer position changes the cursor while the panel is shown. A run of the original that hovers a unit, opens the mission Esc panel and captures the first frame settles it.

**Amends.** None. It extends `AI-CURSOR-221` (panel order) and `AI-CURSOR-233` (entry gate). Cites `AI-CURSOR-172`, `AI-CURSOR-193` and `AI-CURSOR-233`; the 23-reference scan restates `AI-CURSOR-193` at the same count.

**Amended.** `MENU-208` and `MENU-307` read the other pointer selectors: three column children need the session word equal to 1, the fourth runs only in a 0x402 arm, and in a running mission the idle routine sends no 0x402 under the panel. No pointer position was found to change the cursor (Medium).

### MENU-178

- `R1160` (window `R1160`-`L19603`, 244 instructions, read to its `RET 0xc` at `L19604`): the point arguments are reduced by the panel origin (`this+0x8`, `this+0xc`, `L19605`-`L19606`) and tested with `PtInRect` (`[L01178]`) against `this+0xc0`, `this+0xd0` and `this+0xe0`. The third stack argument (`[ESP+0x1c]` after four pushes; the fourth argument if `this` is counted; nonzero for a press per `MENU-DOC-009`, whose callers were not read here) is tested at `L19607`, `L19608` and `L19609`.
- Rectangle `this+0xc0` (array `+0x74`, state `+0xac`): third argument nonzero stores element 2 (`[ECX+0x8]`, `L19610`/`L19611`), zero stores element 1 (`[EAX+0x4]`, `L19612`/`L19613`); returns 1. Rectangle `this+0xd0` (array `+0x88`, state `+0xb0`): nonzero element 2 (`L19614`/`L19615`), zero element 1 (`L19616`/`L19617`); returns 2. Rectangle `this+0xe0` (array `+0x9c`, state `+0xb4`): nonzero element 3 (`[EAX+0xc]`, `L19618`), zero element 2 (`[EDX+0x8]`, `L19619`/`L19620`); returns 3.
- When no rectangle contains the point, `L19621`-`L19622` store element 0 into all three states and redraw (`call [EAX+0x34]`, `L19623`) when any state changed; it returns -1.
- The OK array holds `Ok_off`, `Ok_on`, `Ok_l_off`, `Ok_l_on` (`MENU-DOC-009`). Element 1, `Ok_on`, is selected by no arm of the routine `R1160` that stores the arrow and OK states; other writers of the OK state and the paint reads were not read.

**Confidence.** High: one routine read whole, each store paired with its branch.

**Amends.** `MENU-DOC-009` (hover and press indices for OK only; the "3 for OK" clause stands for press).

### MENU-179

- Route: the frame window's `WM_CHAR` entry is `R0774` (`TOWN-487` reads the message map; the focus-child, child and own-slot order is read in `TOWN-487` and `DLG-KEYS-040`, and this card adds the stop rule at `L19624` and the matcher): it pushes `0`, the character and `0x102` and calls vtable `+0x48` of the object at `this+0xcc` (window `R0774`, 24 instructions). `R0390` sends `0x100`-`0x102` first to the focus child at `+0x38`, then to the children through `R0642`, then to its own slot (`+0x74` for `0x102`, `L06296`) (`evidence/pass6.txt`).
- `R0642` (107 instructions, read whole): the index starts at 0 (`L19625`), grows by 1 per pass (`L19626`) and the loop ends when it reaches the child count from `R1868` (`L19627` `CMP`, `L19628` `JGE`). For a message outside `0x200`-`0x206` and `0x400` the local flag is 0 (`L19629`), so each child is offered the message through its vtable `+0x48` (`L19630`); a nonzero result leaves the loop (`L06297`/`L19624`).
- Rows are children appended by `R1168` through `R0385`, which calls `L19631` with the current count as the index (`L19632`, `L19633` to `L19634`, not read); the order is `MENU-ITEM-011`'s and `MENU-ITEM-012`'s call order.
- The row's own matcher is `R1852`: it needs `this+0x30` and vtable `+0x20(1)` nonzero, maps the byte with `R1517` then `R1173`, masks to a byte, and posts `0x47a` with `this+0x70` and returns 1 when the byte is `0x0d` (`L19635`) or equals `this+0x74` (`L19636`); otherwise returns 0. It stores no state.
- Two rows with the same accelerator: the first row in child order whose gate passes takes the byte; no cycle and no memory. The shipped panels have no such pair (`MENU-KEY-013`, `MENU-ITEM-011`, `MENU-ITEM-012`). A byte `0x0d` matches every row, so it goes to the first row that passes the gate, unless the focus child answers first.

**Confidence.** High for the walk, the matcher and the stop rule. Medium for "append order": `L19634` was not read. Medium that the focus child is empty in these panels: the writer of `+0x38` was not traced.

**Amends.** None. It answers the Unknown of `MENU-116` on character dispatch order among sibling controls.

### MENU-180

- `R0383` (window `R0383`-`R0335`, 101 instructions, read whole): sizes the popup at `campaign+0xec` through `R0388`, appends it (`R0385`), calls `R0386` with `ECX = [[L01636] + 7*4]` (`L19637`-`L19638`) and pushes `[L02733]`, 0, 0, `0xdc`, 0, then posts `0x408` to the object at `+0xd4` through vtable `+0x48` (`L01647`) and calls `R0387`. The sample passed is registry slot 7; `AI-CURSOR-234` (amended) and its retraction entry name it `ibook`. Whether `R0386` returns without a sound on `[L02703]` was not read.
- Receivers of `0x408` (windows `R1204`, `R1205`, `R0350`): `R1204` stores `-100` (`0xffffff9c`) at `+0x6c` (`L06299`); `R1205` stores the register holding 1 at `+0x60` (`L06300`); `R0350` stores 1 at `+0x5c` (`L06301`).
- Readers inside the same handlers: `R1205` reads `+0x60` in its `0x402` arm (`L19639`) and calls vtable `+0x34` when it is nonzero and the session word `+0x3dc` is 1 or 3; `R0350` reads `+0x5c` at `L19640` and calls vtable `+0x34` in its `0x402` arm. `+0x6c` is read by the minimap paint gate `R0310` (`MISSION-087`), where the stored `-100` makes the next paint pass its counter gate; any other reader of `+0x6c` was not searched (Unknown). The same three receivers and stores are read in `MENU-064`; the `0x402` arm and `+0x60` of `R1205` in `TOWN-351`; `R0387` in `MENU-065`.
- Close path `R0335` (60 instructions, read to its `RET`): removes the popup through `R0384` (from `+0xf0` when the word `+0x3dc` has bit `0x2`, else from the object in ECX), plays a sound through `R0386`, posts `0x408` to `+0xd4` and calls `R0387`. Its stores are to stack locals only. `R0387` is read in `MENU-065`.

**Confidence.** High for the three stores, the call order and the sound argument. High for the `+0x60` read in the `0x402` arm of `R1205` (source: `TOWN-351`, High). Medium that the readers of `+0x60` and `+0x5c` are redraw triggers (the `0x402` arms were read in part). Unknown: any reader of `+0x6c` other than `R0310` and `R0386`'s buffer choice.

**Unknown.** Whether a sound is heard on C. A run of the original that arms Cast with a caster selected and records the audio settles it.

**Amends.** None. It repeats the receivers and stores of `MENU-064` and answers its Unknown on `+0x6c` with `MISSION-087`'s read; it narrows `MENU-065`'s Unknown on `R0335` (no spell word is stored in its own body).

## Autoheal key and the heal it governs (EXP-0698)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-221 | Ctrl+U sends `Player+0x58` 100, 50 or 0; no direct call to the heal routines in the key handler or the record's arm; a human's mage heals above that floor: itself, else the first damaged ally of the block list, centre first then rings 1..R. | Medium | ● active (amended) | [EXP-0698](../experiments/EXP-0698-rom1-div-fresh3-a/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |

### MENU-221

Composed from published bodies and the rel32 census `evidence/n1/callers.tsv` (counts
`evidence/derived/d1-callers.tsv`). Older claims used: `MENU-057`, `SAV-726`, `AI-968`, `AI-964`, `AI-1259`, `AI-1113`,
`AI-694`, `MENU-073`.

- The key. With the Ctrl latch set, U (`L06257`) steps `[L06258]` by 1 mod 3 and calls `R1192(state)`, which
  sends a type `0x46` record, subtype 3, with the state (`MENU-057`). Its arm `L07740` stores `Player+0x58` = (2 -
  state) x 50: state 0 gives 100, 1 gives 50, 2 gives 0, and then runs each member's derive (`SAV-726`). The derive sets
  the floor word `actor+0xa0` = maximum mana x `Player+0x58` / 100 (`AI-968`). The options radio for `[L06258]` has
  three items (`MENU-073`).
- No direct heal. The 29 rel32 sites of the heal routines lie in `L14884..L17534`: 13 of the pending store
  `R0018`, 8 of the participant arm `R0015` and 8 of the computer arm `R0113`; there is no direct call to the
  heal routines in the key handler or the record's arm. The escort heal `R0305` is not covered.
- The patient. At a group pass a human participant's member (`Player+0x28` = 0) runs `R0015` (`AI-1113`). It
  stores `ord+8` = 0 without a book, with mana 0, with mana not above the floor (signed 16-bit `cmp`, `jle` at
  `L00056`) or without Heal (`AI-964`, `AI-1259`). Otherwise it heals itself when its health differs from its maximum
  (`L00061`); else it takes the first candidate of the block around its cell, radius the spell's byte `+9`, centre
  first then rings 1..R (`AI-694`), with integer quotient `+0x94 / +0x96` = 0 and `+0x98` nonzero (`AI-1113`).
- The delivery. `R0018` stores pending 8, the patient at `ord+0x28` and the Spell; executor row 8 installs the cast and
  the admission pays the cost or refuses (`AI-1259`).
- Per mode. At 100 the floor equals maximum mana, so `R0015` does not heal while mana is at most its maximum. At 50 it
  heals when mana exceeds half the maximum (integer division). At 0 it heals with any mana above 0. The patient rule is
  the same in all three.

**Confidence.** Medium for the composed statement. High for the key arm and the store law only (older claims at High or
High / Medium); the rel32 census is High for its rows. Medium for the composition: indirect calls are outside the census, the derive
targets beyond the unit and human families are open (`SAV-726`), mana above its maximum is not excluded, and which radio
label names each state is not read here.

**Unknown.** Settle with the original: a hero mage with Heal and a damaged ally; press Ctrl+U to each state and record
`Player+0x58`, the mage's `actor+0xa0`, mana, `ord+8` and `ord+0x28` across two group passes.

**Amends.** None. **Extends.** `MENU-057`, `SAV-726`, `AI-1113`, `AI-789`, `AI-969`.

**Amended.** `MAGIC-485`: `+0x98` is 0 for Catapult and Ballista alone, and no store by a fixed offset in `L17286`..`L27909` changes it after the constructor, the Units row and LOAD.

**Amended.** EXP-0815. "Differs from its maximum" is the right wording for both arms, `R0015` and the computer mage's `R0113` (`L17510`); health above the maximum is admitted. High.

## World-map keys and the world-map paint gate (EXP-0702)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-233 | The campaign key-down arm forwards Return, Up and Down to the root alike; at the world map each runs the progress helper: idle changes nothing, a reveal or Cross animation jumps past its end; no wheel route found. | High / Medium | ● active (amended) | [EXP-0702](../experiments/EXP-0702-rom1-misc-1/) |
| MENU-234 | World-map slot `R1949` calls slot `+0x34` (`TOWN-121`: it gates and calls the own paint) on message 0x402 only when unsigned `timeGetTime()` minus a static stamp is at least 100 ms, and restamps after the paint returns. | High | ● active | [EXP-0702](../experiments/EXP-0702-rom1-misc-1/) |

### MENU-233

Population: `rom.exe` (SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`), window
`evidence/n1/listings/w-R0231-0.txt` and the composed switch `evidence/n2/switches.tsv`; count
`evidence/derived/d1-counts.tsv`. Older claims used: `TOWN-485`, `TOWN-486`, `TOWN-487`, `TOWN-121`, `MENU-078`.

- Campaign key-down `R0231`: `lea ecx, [eax - 8]`, `cmp ecx, 0xb8`, `ja L06273` (`L21601`..`L21602`), then
  the selector byte `[ecx + L00671]` and `jmp dword ptr [edx*4 + L00672]` (`L21603`, `L06270`). Selector 5
  (Return, 0x0d) takes case 1; selectors 0x1e (Up, 0x26) and 0x20 (Down, 0x28) take case 6, as do Left and Right.
  Both cases target `L03620`, which pushes 0, the key code and `0x100` and calls slot `+0x48` of
  `[campaign+0xcc]` (`L03620`..`L06274`). 30 of the 185 selectors reach `L03620`: Return, the four arrows and 25
  other key values (`evidence/n2/switches.tsv`); the arm forwards each of them.
- Root to world map: `TOWN-487` (High for the dispatch predicates, Medium for the composed route): focus first, then
  the ordered children, then the own slot; the world-map message slot `R1949` passes key messages through
  `R0716` to the dispatcher `R0390` (`MENU-234`'s window shows the pass-through for every code).
- World map: key-down slot `+0x6c` and character slot `+0x74` call `R1948` and return 1 without reading the key
  (`TOWN-485`). `R1948` stores nothing at progress `+0x120` = 0; otherwise `+0x120` = route count `+0xdc` + 1 and
  `+0x128` = Cross frame count + 1 (`TOWN-486`). Its rel32 call sites are `L12203`, `L12202` and `L21604`
  (`evidence/n1/callers.tsv`).
- Per state, for Return, Up and Down alike: idle (progress 0) changes nothing; during the route reveal and during
  the Cross animation (progress nonzero) both counters move past their ends, and the next paint completes the travel:
  destination to current, route cleared, message `0x467` posted (`TOWN-121`). The key value selects nothing on the
  world map.
- Wheel: `MENU-078`'s plain four-byte search of the image for `0x20a` finds seven hits, none a game handler (two are
  library `SendMessageA` pushes at `L00212` and `L00213` whose callers were not traced); no `0x20a` arm in the
  frame procedure `R0701`; `R0390` routes only `0x100`..`0x102`, `0x200`..`0x206` and `0x400`; no world-map wheel effect
  was found.

**Confidence.** High for the switch rows, the arm and its forwarded arguments (listing and composed table) and for
the helper (`TOWN-485`, `TOWN-486`). Medium for the composed route from the root to the world-map slot: native focus
and the world map's child population are not observed (`TOWN-487`). Medium for the wheel clause (`MENU-078`: two
library send sites untraced).

**Unknown.** Settle with the original: open the world map; idle, during a route reveal and during the Cross
animation press Return, then Up, then Down, then turn the wheel; record `+0x120`, `+0x128`, campaign `+0x660` and
whether the travel completes at the next paint.

**Amends.** None. **Extends.** `TOWN-487` (Up and Down take the Return arm's target), `TOWN-485`.

**Amended.** By `MENU-473`: Esc (`0x1b`) is not among the 30 plain selectors. Its own arm posts a menu message at screen mask 1 or 0 and forwards the key otherwise, the world map included.

### MENU-234

Population: window `evidence/n1/listings/w-R1949-0.txt` (38 instructions, entry to `ret 0xc`) and the import name
`evidence/n1/iat.tsv`. Older claims used: `TOWN-121`, `TOWN-487`.

- First call: with bit 0 of byte `[L21605]` clear (`test al, cl`, `jne L21606` at `L21607`, `L21608`) it
  sets the bit and stores `timeGetTime() - 0x64` at `[L21609]` (`L21610`..`L21611`), so the first 0x402 passes.
- Message 0x402 (`cmp ebx, 0x402`, `jne L21612` at `L21613`, `L21614`): `timeGetTime() - [L21609]`,
  `cmp eax, 0x64`, `jb L21612` (`L21615`..`L21616`). A difference below 100 (unsigned) skips; otherwise it calls
  slot `+0x34` of the object (`L21617`; `TOWN-121`: it gates and calls the own paint) and then stores a fresh `timeGetTime()` at `[L21609]` (`L21618`,
  `L21619`).
- Every message, 0x402 included, then goes to `R0716` with the code and both arguments (`L21612`..`L21620`).
- The clock is `WINMM.dll` `timeGetTime` (import slot `L00849`): milliseconds of system time, not a game tick.
  The interval runs from the end of the previous paint call, the unsigned compare passes a wrapped difference, and
  the stamp is one static shared by every object of this slot.

**Confidence.** High: the whole routine is read and the import is named from the import directory. `TOWN-121`'s
"more than 99 ms" is the same integer set as "at least 100 ms".

**Unknown.** Who posts 0x402 and how often; the timer resolution of `timeGetTime` on a given system. Settle with the
original under a message trace: record each 0x402 arrival and each slot `+0x34` call with its `timeGetTime()`.

**Amends.** None. **Extends.** `TOWN-121` (the clock, the restamp point and the compare).

## Held scroll arrows, the F12 present, a missing tip, modal cursors and volume units (EXP-0733)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-304 | A button held on the help bar's arrow or track repeats the line or page step by posted 0x400: after more than 150 ms, then more than 66 ms apart; paging ends in a drag under the pointer. No wheel route found (Medium). | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |
| MENU-305 | With F12 on, the frame presents the constant rectangle (360,0)-(450,24) at every width. At 800 and 1024 the readout box lies outside it; inside the frame routine only the damage rectangle `view+0xf4` or an overlay over it presents the box. | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |
| MENU-306 | The mission tips arm reads `tips<NN>.txt` before it touches popup 0x10: a missing file throws from `R0533`, so an open popup stays and no empty one is built. That the library's catch `L12198` takes it is Medium. | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |
| MENU-307 | Every panel shown through `R0361` (19 call sites) has the previous cursor in its first whole-screen present, then `default`; Drop Gold also sets `default` after its paint. In a mission no later change was found (Medium). | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |
| MENU-308 | The Sound Options dialog stores music, effects and speech volumes as signed 32-bit whole hundredths of a decibel, truncated, 0 down to -5000 at the default range (Medium: range writers not searched); it stores no float and no position. | High / Medium | ● active | [EXP-0733](../experiments/EXP-0733-rom1-client-3/) |

### MENU-304

Windows `evidence/nav/r1-rom1/q1-win-*.txt`, `r2-rom1/q1-win-*.txt`, `r3-rom1/q1-win-L22936.txt`,
`r5-rom1/q1-win-*.txt`; censuses `r1-rom1/q1-abs-L12191.txt`, `r2-rom1/q1-dwr-20a.txt`. Bar class vtable `L06344`
(`MENU-078`, `MENU-119`): down `R1235`, move `R1236`, message 0x400 `L14371`, up `R1237`.

- Timer: the poll `R0370` posts 0x400 with wParam 1 and the packed pointer to the frame window when the left-down
  flag `[L12191]` is set and more than `[mgr+0x38]` ms have passed since `[mgr+0x34]`; it then stores 0x42 (66) as the
  period. It returns at once while `[L09586]` is nonzero (`L22937`..`L22938`). `R2192` stores 0x96 (150); the frame procedure calls it after every message 0x200..0x206, so each mouse
  message restarts the 150 ms. The flag has three references: set at `L22939` (0x201), cleared at `L22940` (0x202),
  read by the poll. The idle routine's tail calls the poll in every branch (`L22941`), so it runs under a panel. The
  steps are therefore spaced by the first poll after the period, not by exactly 150 and 66 ms.
- Vertical bar (height above width): 0x400 with wParam 1 calls the move handler with the pointer and button bit 1
  (`L22942`..`L22943`). Without a drag the move handler ends by calling the down handler again (`L22944`..
  `L22945`). So each 0x400 repeats the press at the pointer's place, and so does each mouse move with the button down.
- End arrows: each call sends 0x469 (y-T < W) or 0x46a (B-y < W-4): one line.
- Track: a call sends one page message, 0x46b above the thumb or 0x46c below it, and stores the direction in `+0x70`. The
  opposite direction is refused until button-up clears the word, so paging stops at the pointer and does not swing back.
- Thumb: the down handler sets capture and the drag flag `+0x60` (`L22946`). A held page press reaches this arm too, once
  the thumb lies under the pointer: it becomes a drag. In a drag each move and each 0x400 sends 0x468 with the position
  computed from y (`MENU-119`): the first can bring the thumb to the pointer, a still hold then repeats it. The drag ends when
  the pointer leaves the bar by more than its width on any side, or at button-up, which sends 0x473.
- Horizontal bar: 0x400 calls the down handler only with flag 8 set and the pointer in an end rectangle (`L22947`..
  `L22948`), so a held endcap repeats on the same timer and a held track does not. `L22936` builds the rectangles.
- Wheel: the dword 0x20a occurs six times in the mapped sections: two operand interiors, two library pushes, one library
  message map and one data word. Neither the frame procedure nor the dispatcher `R0390` has an arm for it.

**Confidence.** High for the timer and the press cases (bodies read whole except the frame procedure). Medium for the
wheel: a dword census does not exclude a computed message number.

**Unknown.** The repeat interval a run shows. Run: open help on the EN original, hold the down arrow, then the track, for
3 s each with the pointer still; log the text control's top line `+0x84` with a timestamp.

**Amends.** `MENU-119` (repeat cadence), `MENU-118` (held endcap). **Extends.** `MENU-078`, `MENU-079`, `MENU-143`,
`VIDEO-SFX-059` (the 150 ms and 66 ms timer).

### MENU-305

Windows `evidence/nav/r1-rom1/q6-win-*.txt`, `r2-rom1/q6-win-*.txt`, `r3-rom1/q6-*.txt`, `r4-rom1/q6-win-*.txt`; routine
`R0379`.

- The box is filled at (right-120, 0)-(right-30, 24), `right = [view+0x10]` = screen width - 160 (`MENU-081`): x 360..450
  at 640, 520..610 at 800, 744..834 at 1024. The constant rectangle at `L06478`..`L09623` equals the first and does
  not meet the other two.
- The frame routine has three calls of the present `R0351`: the overlay rectangle, when the overlay value equals
  `view+0x104` and the rectangle is not empty (`L09621`; it is first subtracted from the damage rectangle,
  `SubtractRect`, `L21726`); the damage rectangle `view+0xf4` (`L09622`); and, with `[L06275]` set, the constant one
  (`L09623`).
- Damage rectangle: `R1657` empties it (`SetRectEmpty`) and accumulates it, then it is intersected with the view
  (`IntersectRect`, `L13368`). It becomes the whole view when the scroll origin changed (`L13369`), when `view+0xe0`
  is set (`L22949`), when an overlay value differs from `view+0x104` (`L22950`) and when the word `+0x20a8` of an
  overlay object is set (`L22951`).
- A whole-screen present, such as the panel opener's (`MENU-307`; `R0364` hands the screen rectangle `L03339` to the
  same `R0351`), also shows the box.
- So at 800 and 1024 the new number is in the back surface each frame, and on screen after a whole-view or whole-screen
  present, or when the damage rectangle or an overlay covers the box. The rectangle (360,0)-(450,24) then shows map pixels, already current.
- Pixel masks: nothing in this path depends on the width. The box word is 8 >> (8 - width) << shift per channel, with
  shifts and widths that `R1242` derives from the surface's own R, G and B masks (`MENU-085`).

**Confidence.** High for the three presents, their rectangles and the four whole-view cases (instructions read, imports
resolved). Medium for what a player sees at 800 and 1024: the arms of `R1657` that add to the rectangle were
not read. The present clips only to the screen.

**Unknown.** How often the damage rectangle covers the box in play, and the native masks. Run: EN original at 800x600,
F12 on, no scrolling, 10 s of capture of (520,0)-(610,24); log the surface's masks at `R1242`.

**Amends.** `MENU-081` (its Unknown at widths other than 480). **Extends.** `MENU-085`.

### MENU-306

Windows `evidence/nav/r2-rom1/q9-win-*.txt`, `r1-rom1/q9-win-L03630.txt`, `r6-rom1/q9-*.txt`, `r7-rom1/q9-win-R0701.txt`,
`r8-rom1/q9-win-L22952.txt`, `r9-rom1/q9-win-L22953.txt`.

- Arm `L03630`: tests `[L03631]`, formats the name, calls the reader `R1293` at `L13525`, and only then finds
  child 0x10 of `[campaign+0xd0]` and deletes it (`L22954`..`L22955`) and builds the popup (`L11819`). No test of
  the reader's result stands between them.
- `R1293` opens through `R0535`. For a missing name that call returns 0 and leaves the stream's word `+4` at -1; the
  reader does not test the result. It takes the length through `R0721`, allocates, and reads through `R0533`, which
  calls `R1455(6, -1, 0)` when `+4` is -1. That is the file-exception throw.
- The throw leaves the arm at `L13525`. The popup operations are after it, so they do not run: an older popup keeps its
  text, and with none open nothing appears.

- The frame procedure `R0701` itself catches nothing: its exception record `L22956` has 0 try blocks. The library's
  window-procedure wrapper `L12198` enters try state 0 (`L22957`), calls the window's slot `+0xa0` (`L22958`) and
  holds a catch body at `L16165`, which hands the exception to slot `+0x74` of the object `R0347` returns.

**Confidence.** High for the order and the throw. Medium for what follows: that the library's window-procedure catch
`L12198` receives it and reports it is `TOWN-484`'s read on another route.

**Unknown.** The text and form of the report on screen. Run: a scratch copy of the EN install whose `main.res` lacks one
`m10\tips<NN>.txt`; finish the mission 10 dialogue that names it with an older tip open.

**Extends.** `TRIG-TIPS-087`, `MENU-137`, `TOWN-484`.

### MENU-307

Windows `evidence/nav/r1-rom1/q10-win-R0361.txt`, `r2-rom1/q10-*.txt`, `r3-rom1/q10-win-*.txt`,
`r6-rom1/q10-win-L22959.txt`; censuses
`q10-callers-R0361.txt` (19 call sites) and `r2-rom1/q10-callers-R0320.txt` (69).

- `R0361` is one body for all its panels: the event dialogue (`L03358`), both Esc menus
  (`L01476`) and the other panels the frame procedure opens. Order: word `+0x3dc` gets bit 3 (0x8000 for the
  panel at `campaign+0x3a8`), the screen is darkened and presented whole (`L01482`), the panel paints itself
  (`L01483`), then the cursor setter runs with `[L01211]`, `default` (`L19601`). A set selection-frame flag
  `[L00210]` is cancelled after that.
- So the first present of any of these panels carries the cursor the map or column last chose. `L01483` comes before
  the setter, so a present made by the panel's own paint also carries it.
- Drop Gold (`R1243`) does not use `R0361`: bit 3, append, slot `+0x80`, the root's tree paint (`L21758`), then
  the same setter call (`L21759`). Its first present is the one inside the root's paint (`MENU-242`), not a separate one.
- The mission tips popup (`MENU-306`) is not shown this way: its arm sets no bit 3 and calls no cursor setter, so the map
  and column selectors keep choosing the cursor.
- Pointer-driven selectors while bit 3 is set: the map hover `R0219` and the map view's `R0239` need the word equal
  to 1. The column children choose inside their 0x402 arms; three need the word equal to 1 (`L20616`, `L20617`,
  `L20619`), the fourth tests mask 3 (`L20621`) and passes with the word 9 (the same four gates: `MENU-208`).
- The idle routine `R0560` sends no 0x402 while bit 3 is set only with bit 0 set, `+0x6b8` nonzero and `+0x6bc` = 2
  (`L03387`..`L03334`, `SESS-IDLE-019` branch 4): a local mission, the Pause panel included (word 9, `MENU-051`). With
  bit 0 clear, as in the town, it sends 0x402 without a test of bit 3 (`L09412`..`L02964`); in the other states a pacer
  runs. The selectors of those states were not read.
- `L12022` sets `default` again when a held item is withdrawn.

**Confidence.** High for the order in both openers and for the gates read. Medium that nothing changes the cursor later:
the 69 sites were sorted by their owner routine, and other senders of 0x402 (`MENU-242`) were not read. Outside a running
mission the pointer selectors were not read.

**Unknown.** The pixels of the first present. Run: EN original, hover an enemy with a hero selected (attack cursor), press
F1, capture the first two presents.

**Amends.** `MENU-177` (pointer selectors not read for the gate). **Extends.** `AI-CURSOR-193`, `MENU-208`, `MENU-242`.

### MENU-308

Windows `evidence/nav/r1-rom1/q12-win-*.txt`, `r2-rom1/q12-win-*.txt`, `r6-rom1/q12-win-R0658.txt`.

- Store: config object `L03126`, dwords `+8` music (`[L22960]`), `+0x10` effects (`[L02733]`), `+0x18` speech
  (`[L02739]`); their ranges are the dwords `+0xc`, `+0x14`, `+0x1c`. The initialiser
  `R0658` stores 5000 (0x1388) in the three range dwords and -700 in the three volumes (`L13375`..`L13376`,
  `MENU-118`).
- Conversion `R0659(position, range)`: `q = (position - range) / range` in binary64, then `trunc(-q*q*range)` through
  the C runtime's float-to-integer routine. The result is an integer in -range..0; one position step is less than one
  unit near the top, so neighbouring positions share a value there.
- Inverse `L06449(volume, range)`: `range + trunc(-sqrt(-volume/range)*range)`, used when the dialog is built. The
  round trip can return a neighbouring position.
- Three arms of the dialog (`L22961` music, `L22962` effects, `L22963` speech) store the converted dword and
  nothing else about the position.
- Use: the dword goes to `SetVolume` (slot `+0x3c`) of a DirectSound buffer, effects and speech through `R0386` with
  a lower clamp of -10000, music through `R1231` with a clamp to -10000..0. DirectSound defines that unit as 1/100 dB.
  At the default range the slider's lowest position therefore gives -50 dB, not silence.

**Confidence.** High for the width, sign, conversion and use. Medium for the range: it assumes the default 5000, and
later writers of the range dwords were not searched. The unit is the DirectSound interface's own definition.

**Extends.** `MENU-076`, `MENU-118`.

## School strip, cursor slot 25, selection word, held item and sheet level, documents panel, pre-create page (EXP-0726)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-268 | The ROM1 school room's painter draws x 464..479 beside its class widget: `inn\RUOver.bmp` at (464,0) and `HumanBackL.bmp` or `TextBackL.bmp` at (464,238); the tavern's centre child draws `RUOver.bmp` there (`TOWN-605`). | High / Medium | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |
| MENU-269 | No ROM1 instruction found applies cursor slot 25 (`dice`): its global has one store and two loads, neither load passes it to the setter, and the cursor constructor stores no global. | Medium | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |
| MENU-270 | On the ROM1 map view selection bit 0x20 is read inside mask 0x24, at five sites that treat a structure like a foreign primary, and bit 0x8 at one site, which hands a lone primary to the pack strip; no other reader was found (Medium). | High / Medium | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |
| MENU-271 | A ROM1 drag from a pack cell takes the item at once unless the take refuses, and its picture becomes the cursor; a foreign primary at a ground sack gives no order; the sheet level is 7 for the own hero, 0 for another player's (Medium). | High / Medium | ● active (amended, partially retracted) | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |
| MENU-272 | The open ROM1 documents panel sets `+0x3dc` bit 0x4000, which holds the simulation, 0x401 and 0x402 in local phase 2; no modal loop runs and closing does not reset the pacer. That music goes on is Medium. | High / Medium | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |
| MENU-273 | The ROM1 pre-create page is a child of the root with origin ((W-640)/2, (H-480)/2), and its tip popup is the page's child with rectangle (232,0)-(640,136) relative to it. | High | ● active | [EXP-0726](../experiments/EXP-0726-rom1-client-1/EXP-0726.md) |

### MENU-268

Windows `evidence/nav/r1/q3-school-tail.txt`, `q3-selector.txt`, `q3-school-load-*.txt`; strings `evidence/nav/r3/q3-name-*.txt`,
`r4/q3-backl-load.txt`;
sizes `evidence/data/strip-dims.txt`.

- The painter `R1487` ends with two keyed blits (slot `+0x38`) at x `X + 0x1d0`. The first runs only when
  `[room+0x68]` is nonzero (`L22627`..`L22628`); the second always runs. The first is 16x242 at `Y + 0xee`, from
  `[L11832]` when `L20656` returns nonzero, else from `[L11982]` (`L22629`..`L22630`). The second is 16x238 at
  `Y`, from `[room+0x74]` (`L22631`..`L22632`). Then `R1311` walks the children (`L22633`).
- `R1057` loads `[L11832]` from `HumanBackL.bmp` (`L22634`, `L11835`) and `[L11982]` from `TextBackL.bmp`
  (`L22635`, `L22636`).
- `[room+0x74]` is loaded from the string at `L11830`, `graphics\interface\inn\RUOver.bmp` (`L22637`..`L22638`).
- The class widget draws its own 160-wide picture from x 480 (`TOWN-259`), so columns 464..479 keep the room's strip.
- The tavern's button widget is 160 wide at x 480; its centre child draws the same picture at x 464 (`TOWN-605`).

**Confidence.** High for the blits, the strings and the sizes. Medium for the tavern half, which is `TOWN-605` plus a width.

**Unknown.** How many pixels of the strip are key-coloured and show the background.

**Amends.** `TOWN-259` (its report that no node covering the strip was found), `TOWN-061` (the names of steps 7 and 8) and
`TOWN-281` (the two unpublished entries and destinations; step 8 has no gate). **Extends.** `TOWN-605`.

### MENU-269

Windows `evidence/nav/r1/q4-*.txt`.

- `[L06731]` has three absolute references: the store in the loader (`L06732`), the compare in the paint (`L06734`)
  and the teardown (`L06733`).
- `R1310` compares the current cursor with slots 0 and 25 and then calls the setter `R0320` with slot 0.
- The constructor `R0330` stores its vtable, picture, hot spot and period in the object and no global. It has 29 direct
  callers: 28 in the loader and `L01226`, the held-item cursor.

**Confidence.** Medium: a load through a base register plus an index is outside the census, and the constructor's callees
were not read.

**Unknown.** Run: break on `R0320` through a new-character session and compare the receiver with `[L06731]`.

**Extends.** `MISSION-120`, `TOWN-598`.

### MENU-270

Census `evidence/nav/r1/q5-word-144.txt` (125 hits of displacement 0x144); windows `q5-*.txt`,
`r5/q5-setter-gate.txt`, `r5/q5-setter-bits.txt`.

- 0x24 (0x20 or 0x4): `L22639` draws the 16x80 cover `[L21717]` over the command panel, as it does for an empty
  selection; `L01525` limits the hover cursor to `select` or `default`; `L06242` leaves the key arm; `L00708` sends the
  panel 0x40a in place of 0x409; `L01275` forces `sdefault`.
- 0x8: only `L22640`. With a count of 1 it passes the primary to slot `+0x94` of `[campaign+0xe8]`, the pack strip;
  otherwise it passes 0. In a mission the bit means an accepted `CUnit` with flag bit 0x1 (`L00697`); in the other modes the
  setter stores 8 for any accepted object (`L00702`, `MENU-205`).
- 0x4 alone is read at `L01522`, `L22641`, `L00685`, `L22642`, `L12886`; 0x1 at `L22643`, `L01406`,
  `L12885`; 0x200 at `L01520`, `L00689`. No reader of 0x2 was found. `L19863` reads another object.

**Confidence.** High for the named reads. Medium for "only": the census is by displacement, and the receiver of the other
hits was judged from the containing routine.

**Amends.** `AI-PANEL-061` (its open question on what 0x8 and 0x20 are for). **Extends.** `MENU-205`, `MENU-191`.

### MENU-271

Windows `evidence/nav/r2/q6-press.txt`, `q6-take.txt`, `q6-release.txt`, `q6-double.txt`, `q6-hold.txt`, `q6-hover-held.txt`,
`q6-pickup-gate.txt`, `q6-click-*.txt`, `q6-sheet-*.txt`; table `q6-packgrid-vt.txt`; `r1/q5-hover.txt`.

- Press. The pack grid's button-down `L22586` hits a cell and, with nothing held, calls the take `R1264` in the same
  handler: there is no drag threshold. The take refuses when the primary is not the local
  player's (`L22644`). It also refuses when the item word `+6` masked with 0xf00 is below 0x200 and the primary's draw
  state `+0x74` is 3, 7 or 8 (`L22645`..`L22646`).
- Quantity. One unit, or the whole count when `[L00670]` is nonzero. For the gold element (code 0xffff) 1000, or the
  whole amount.
- Cursor. The handler builds the item's picture path and calls `R0331`, which makes a cursor with hot spot (40,40) and
  stores it at `+0x3d8`. The map hover then selects it while `+0x3cc` is nonzero (`L01296`..`L01543`). So the held item
  is drawn as the cursor. Button-up `L18866` restores slot 0 and drops at the hit index.
- Foreign primary. Selection bit 0x4 sends the hover cascade to `select` over an object and to `default` elsewhere
  (`L01525`..`L07920`), before the sack test. The click handler `R0211` has no arm for `default` when the selection
  is not empty, so a click on the sack gives no order and no voice. The pickup cursor needs exactly one selected object of
  class `CUnit` with flag bit 0x1 (`L01682`..`L01683`).
- Mixed selection. A rectangle takes owned units only and Shift does not add to a foreign primary (`AI-SELECT-122`).
- Sheet level. `R0877` starts at 0 and stores 7 when the owner id is 0 or the owner's row in the participant table has
  bit 0x8 (`L22647`..`L17089`). The knowledge table replaces it only for class 0x40 and above (`L22648`), so not for a
  hero. A nonzero `[L01661]` gives 7.
- At 7 the sheet draws every group, with the skills and the hero's load line (`L22649`, `L19739`). At 0 it draws the
  name and the side label.

**Confidence.** High for the handlers and the level code. Medium for the own and other player's level, which rests on
`UNIT-VISBIT-044`; the rows after a LOAD were not read.

**Unknown.** Run: load a multiplayer save with two heroes, select the other player's hero, read `[esp+0x14]` at `L10593`
and capture the sheet.

**Extends.** `ITEM-271`, `MENU-093`, `AI-CURSOR-192`, `AI-CURSOR-242`, `AI-SELECT-122`, `UNIT-145`.

**Amended.** By `MENU-460`, with an entry in `retracted.md`: `L22586` is the handler of the mouse move with the button held, not of the button-down. The press takes nothing. "Press" above means that move; the refusals, the quantity and the cursor stand.

**Amended.** By `UNIT-673`: bit 3 also stands for a player who holds the local one as an ally.

### MENU-272

Windows `evidence/nav/r1/q9-*.txt`.

- Entry. The arm of message 0x463 (`L22650`) requires `+0x3dc` equal to 1 and calls `R1165`. That attaches
  `[+0x3a4]` to the root, shows it, sets bit 0x4000 of `+0x3dc` and returns. It holds no message loop.
- Gate. The idle routine `R0560`, with bit 0 of `+0x3dc` set, `+0x6b8` nonzero, `+0x6bc` equal to 2 and
  `+0x3dc & 0x4008` nonzero, jumps past `R0260`, `R0454` and `R0640` (`L03332`..`L03335`). Those routines run
  the simulation step and send 0x401 and 0x402.
- Not gated: phase 3 with a server object (`R0455`) and `+0x6b8` equal to 0 (`R0640`, the network client).
- Close. `L22651`..`L22652` clears bit 0x4000 and leaves. The dialogue panel's close resets the pacer's phase
  (`DLG-CLOCK-014`); this arm does not, so the first pacer call after the close can run catch-up sub-ticks.
- Music. No call in the entry, the gate or the close stops it, and the refill is a separate worker (`VIDEO-MUSIC-011`).

**Confidence.** High for the gate, the entry and the close. Medium for the music, which rests on calls not found in three
windows, and for the catch-up, whose size was not measured.

**Unknown.** Run: open the documents in a mission for 30 s with music on and a unit walking, close them, and record the
unit's position and the count of `R0509` calls in the first second.

**Extends.** `MENU-DOC-009`, `SESS-IDLE-019`, `DLG-CLOCK-014`.

### MENU-273

Windows `evidence/nav/r1/q10-*.txt`, `r3/q10-attach.txt`, `r5/q10-parent-walk.txt`.

- The page. `L07694` calls the constructor `R1473` with id 0x466 and the rectangle `[L09808]`..`[L09811]`, whose
  origin is ((W-640)/2, (H-480)/2) (`TOWN-222`, `TOWN-606`): (0,0) at 640x480, (80,60) at 800x600, (192,144) at 1024x768.
  `L22653` attaches it to the root `[+0xcc]`, which is (0,0,W,H).
- The popup. `L11820` builds it with (232, 0, 640, 136) and `L22654` attaches it with the page as receiver.
- `R1224` resolves each corner through `R1212`, which follows the parent link `+0x30` to the root and adds each
  parent's `+0x8` and `+0xc` (`L22655`..`L19899`). So the popup lies at the page origin plus (232,0).

**Confidence.** High: both attachments, both rectangles and the resolver are instructions.

**Unknown.** None for the origin.

**Extends.** `MENU-137`, `TOWN-606`.

## The session mode word

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-256 | ROM1 main window `+0x6bc` is 2 in a new or loaded campaign, 0 for a network client, 1 for a host that plays, 3 for a server (session names Medium); the shop message `0x42a` over a mission passes only 0 or 1, by a range test. | High / Medium | ● active | [EXP-0725](../experiments/EXP-0725-rom1-town-1/EXP-0725.md) |

### MENU-256

Census `evidence/nav/r1-rom1/q10-6bc.txt`; windows `q10-*.txt` in `evidence/nav/r1-rom1/`, `evidence/nav/r3-rom1/` and `evidence/nav/r7-rom1/`,
`evidence/nav/r1-rom1/q08-new.txt`, `q06-load.txt`, `evidence/nav/r4-rom1/q08-gate-b.txt`.

| value | store | routine |
|---|---|---|
| 2 | `L09316` | new campaign `R1382` |
| 2 | `L06706` | load `R1284` |
| 0 | `L09315` | arm of `0x426`, which opens the network menu (the register is 0, `L11306`) |
| 0 | `L09317`, `L09318` | join `R1323` and the startup join `R1664` (the register is 0, `L22656`) |
| 1 | `L09321` | host and play `R1667` |
| 3 | `L09314`, `L09319`, `L09320` | server arm, command line and server start `R1666` |

- Nine stores are the whole displacement census. None lies on a mission-start or mission-end routine. That a campaign
  mission keeps 2 from its start to its end follows from this census (Medium).
- The arm of `0x42a` reads the word at `L19842` against 1 and leaves on `jg` (`L19843`). It enters the page over a
  mission for 0 and 1 and refuses 2 and 3. A server in phase 3 also takes the route `R0455` in the idle routine.

**Confidence.** High for the stores and the test. Medium for the session names, which rest on the calls and messages of
the routines and not on a run, and for the value kept through
a mission: the census cannot see a store through a block copy.

**Unknown.** The value seen by an open network session on both sides. The run: host and join one map in the original and
read `+0x6bc` in each process at the first tick.

**Amends.** `SESS-PHASE-002`: the read at `L19842` is a range test. `AI-1365`, `MENU-147`: the session that sets
each value; `R1323` is the join, not a shutdown.

## Game Options on screen, and capture without focus (EXP-0746)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-400 | Game Options snaps to 488x424 at (76,28), (156,88) or (268,172) for 640x480, 800x600 or 1024x768 before its 19 controls are built. A control's screen position is that origin plus its `MENU-073` rectangle; nothing scales. | High / Medium | ● active | [EXP-0746](../experiments/EXP-0746-rom1-client-8/) |
| MENU-401 | Losing focus releases no control capture: `R0230` clears only the active flag and three modifier latches. If the system does not deliver the outside button-up, a dragged slider still follows the pointer after the return. | High / Medium | ● active | [EXP-0746](../experiments/EXP-0746-rom1-client-8/) |

### MENU-400

Listings `evidence/nav/r2-rom1/q3-*.txt`, `evidence/nav/r4-rom1/q3-*.txt` and `evidence/nav/r5-rom1/q3-*.txt`; computed table `evidence/layout.txt`.

- The message arm passes the rectangle 40,0,600,480 (`L23755..L23756`). The dialog constructor `R0758` calls the snap
  `R0707`, which writes the snapped, centred rectangle to dialog `+8..+0x14`. The builder `R1217` runs later through
  slot `+0x78` and reads the snapped width.
- `layout.py` evaluates the instructions of the snap and the builder. All 19 rectangles agree with the `MENU-073` table,
  and they are the same at the three screen sizes.
- Labels, slider, checkboxes and radio groups store their rectangle unchanged (`R0773`, `R0388`, `SetRect`); the two
  buttons copy theirs (`L18595`, `R1218`, `L11586`). `R0385` appends the child and sets its
  parent. Screen coordinates add the parents' left and top (`R1224`, `R1212`).
- The dialog's parent is the root view at frame `+0xcc` (`L07717`), built as 0,0,W,H (`L06469..L23757`), so it adds
  nothing.
- The show `R0775` calls slots `+0x24` and `+0x28` of `L06377`: `R0776` and `R0777`. They set flags and the
  parent's links to the captured and focused child; neither stores a rectangle.

| Control | 640x480 | 800x600 | 1024x768 |
|---|---|---|---|
| Speed slider | 116,112,308,136 | 196,172,388,196 | 308,256,500,280 |
| First checkbox, left column | 116,148,308,172 | 196,208,388,232 | 308,292,500,316 |
| First checkbox, right column | 332,84,548,108 | 412,144,628,168 | 524,228,740,252 |
| OK | 145,396,285,420 | 225,456,365,480 | 337,540,477,564 |
| Cancel | 354,396,494,420 | 434,456,574,480 | 546,540,686,564 |

**Confidence.** High for the origin and the 19 rectangles. Medium that nothing moves a control between the build and the paint: the constructors, the add routine, the show `R0775`
and its slots `R0776` and `R0777` hold no rectangle store, but later writers were not searched.

**Amends.** `MENU-073` (its Medium on the rectangles). **Extends.** `MENU-077`.

### MENU-401

Listings `evidence/nav/r2-rom1/q4-*.txt`, `evidence/nav/r5-rom1/q4-*.txt`.

- The main window's message map `L03699` holds handlers for focus loss (`R0230`) and focus gain (`R0221`). It has no
  entry for activation, application activation, cancel mode or capture change.
- `R0230` calls the default handler, stores 0 at window `+0xbc`, which the idle routine tests, and clears the latches
  `L00627`, `L00670` and `L00632`. `R0221` stores 1 at `+0xbc` and clears `L00632`. Neither touches a control.
- Capture is internal: the container's `+0x34` names the control, set and cleared by `R0776` on the control's side. The
  removal of a child (`R0384`) and the emptying of a view (`R1252`) also clear it. While it is set,
  `R0390` sends messages `0x200..0x206` and `0x400` to that control. The image holds no `SetCapture` import name; the
  uses of `GetCapture` and `ReleaseCapture` lie in library code (`L23758`, `L23759`, `L23760`).
- The speed slider is horizontal. A press on its thumb (`R1235`) sets `+0x6c` and calls slot `+0x24` (`L23761`), whose
  body `L23762` takes capture and sets `+0x60`. The drag arm of the move `R1236` runs while flag 8 and `+0x60` are set,
  follows the pointer if `+0x6c` is set, and reads no button state (`L23763..L23764`). The arm without a drag tests
  bit 0 of the message flags (`L23765`). The release `R1237` posts `0x473` and gives capture back.
- Before the drag arm, a move that leaves an end arrow gives capture back (`L23766`, `L23767`).
- A slider higher than wide differs: its drag arm does not read `+0x6c`, and it gives capture back when the pointer is
  farther outside than the slider's width (`L23768..L23769`).
- So if the button goes up outside the window, the slider still holds capture when the player returns. The next move
  drags it with no button held, unless that move leaves an end arrow: this gives capture back earlier, without `0x473`. The
  next button-up over the window posts `0x473` and ends the drag.

**Confidence.** High for the handlers, the map and the slider. Medium for the outcome in play: it assumes that the
system does not deliver the outside button-up to the window, which no instruction here decides.

**Unknown.** Run: EN original in a window, Game Options, hold the speed slider, switch away with Alt+Tab, release the
button, return and move the pointer; read the container's `+0x34` before and after.

**Extends.** `MENU-149`.

## Game speed by session kind (EXP-0744)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-376 | ROM1: no test keeps Game Options shut in a joined or hosted session (Medium), but speed is off there; plus and minus need mode 2. Such a mission starts at position 4. In the paced loop 16 sub-ticks take at least 2000 to 496 ms by position. | High / Medium / Unknown | ● active | [EXP-0744](../experiments/EXP-0744-rom1-town-5/EXP-0744.md) |

### MENU-376

Windows `q4-*.txt` in `evidence/nav/r1-rom1/`, `evidence/nav/r3-rom1/`, `evidence/nav/r4-rom1/` and `evidence/nav/r5-rom1/`.

- Reach. Escape in a mission opens the menu when the screen word `+0x3dc` is 1 (`L03621`..`L06191`), its arm (`L23104`) and
  the Game Options arm (`L06414`) test the same word, and none of the three reads the mode `+0x6bc`. No test of the mode lies on
  this route, and the menu button has none either (`MISSION-183`). So the page opens in modes 0 and 1 when the word is 1 there
  (Medium: composed, no run). Its builder then disables the speed slider for them (`L14369`..`L06431`).
- Other controls. The speed setter `R0559` has five calls. The two keys test mode 2 and screen 1 first
  (`L06264`..`L23770`, `L06265`..`L23771`). OK in Game Options stores the slider's value, which a disabled slider leaves
  as it was (`L23772`).
- Load and start. A town load takes the position from the save's `Speed` key (`L23773`..`L19491`, `SAV-1485`) and passes it
  to the setter, which clamps it (`L23774`..`L23775`). A mission start passes the current position in mode 2, which a resumed
  mission has read from the save (`SAV-1485`), and 4 in every other mode (`L23776`..`L23777`).
- Time. In the paced loop `R0454` sub-tick k, for k from 1 to 15, runs at `base + (k+1)*R`, and `base` is the time at which
  sub-tick 0 ran. So 16 sub-ticks take 16 intervals R when the machine keeps up:

| position | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| R, ms | 125 | 100 | 83 | 71 | 62 | 50 | 41 | 35 | 31 |
| 16 sub-ticks, ms | 2000 | 1600 | 1328 | 1136 | 992 | 800 | 656 | 560 | 496 |

- Inside one round the gap from sub-tick 0 to 1 is 2R, and sub-tick 0 of the next round follows sub-tick 15 at once. A late
  loop runs the missed sub-ticks in one call; lateness up to sub-tick 0 is not made up.
- The arm `R0260`, taken when `+0x40c` is nonzero, has no deadline: one sub-tick per idle call (`SESS-CLOCK-005`).
- A joined client without a server object runs `R0640`: one step per message group from the host, with no read of R. Its
  speed is the host's.

**Confidence.** High for the tests, the five calls and the arithmetic. Medium that the page opens in modes 0 and 1: the route is
composed. Medium that mode 0 is a joined client and mode 1 a host that plays (`MENU-256`). Unknown for the times on a machine.

**Unknown.** Whether the word is 1 in a network mission. The measured time. The run: one mission from a new campaign, each speed position in turn, log the time at
`R0147` for 160 calls; then the same map hosted and joined, logging `+0x6bc`, `+0x3f4` and the state of the slider.

**Amends.** `MENU-147`: the reach of the page in modes 0 and 1. **Extends.** `MENU-148`, `SESS-CLOCK-005`, `SESS-CLOCK-021`,
`MENU-256`, `MISSION-183`, `SAV-1485`.

## Buttons, session word, chargen pictures, cursor, music stop and documents (EXP-0738)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-340 | The `0x203` slot of push buttons, list rows, school cells and the main menu is a stub. The next release does nothing on a button, row or cell. The main menu's release tests no latch; whether a second one reaches it is Unknown. | High / Unknown | ● active (amended) | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |
| MENU-341 | `campaign+0x6bc` has nine stores: 2 new or loaded campaign, 0 network client, 1 host, 3 server (session names Medium). Bit 9 of `+0x3dc` has one setter, the opening of page `+0x358`, and one masked clear, that page's close. | High / Medium | ● active | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |
| MENU-342 | The pre-create page object is built once at start-up; each opening refills it. While it is open each `0x402`, one per idle pass, paints it whole (Medium that nothing else slows it). Paints per second are Unknown. | High / Medium / Unknown | ● active (amended) | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |
| MENU-343 | Four chargen pictures have a loader and a paint site each: `leftup` `R1995`/`R0833`, `FullStatsL` `R2013`/`R1992`, and the fighter and mage `column` `R0133`/`R1871`. | High / Medium | ● active | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |
| MENU-344 | The cursor poll advances any cursor of more than one frame, in town too. The town, shop, inn and school openers set `wait`, then leave the one-frame `default`, so only loading animates (Medium: a held item's cursor is unread). | High / Medium | ● active (amended) | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |
| MENU-345 | A fade ends the music on two player fields: `+0x14`, the fade flag, is nonzero and the buffer volume is below minus `+0x64`, the fade depth. Each due service pass tests both; a call before its time returns first. | High / Medium | ● active (amended) | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |
| MENU-346 | The backward arrow stores offset minus 21, or 0 if negative; at 0 it goes to the previous document at its own offset. The panel's key slot takes every key and does nothing; a hidden button closes on Enter (Medium in play). | High / Medium | ● active (amended) | [EXP-0738](../experiments/EXP-0738-rom1-client-5/) |

### MENU-340

Listings `evidence/nav/r1-rom1/q1-*.txt`.

| Class (vtable) | Press `+0x54` | Release `+0x58` | `0x203` `+0x5c` |
|---|---|---|---|
| push button `L16067`, `L03644` | `R0778` | `R0779` | `L12103` |
| list row and Esc-panel button `L13371` | `R2137` | `R2138` | `L12103` |
| school cell `R2020` | `L12172` | `R1548` | `L12103` |
| main menu `L22964` | `R2119` | `R0820` | `L12103` |

- `L12103` returns 0 and changes no field.
- Push button and list row. The press sets `+0x6c` through `L03645(1)` (`L22965`). The release returns 0 when
  `+0x6c` is 0; otherwise it clears it and posts the command when the point is inside. The messages press, release,
  `0x203`, release therefore give one command. The second press shows no down picture and plays no sound.
- School cell. The press stores the cell in `+0xac`. The release acts on 0 and 1 (2 passes the test and does nothing,
  `L22966`) only when the pointer is on the same cell, and always stores -1 at its end (`L22967`). The release
  after `0x203` finds -1 and acts on nothing.
- Main menu. The press calls the hit routine `R1148`, which sets the latch `+0xe0` and the state `+0xdc`, and plays
  the sound. The release reads `+0xdc` and does not test the latch: it posts the item's message when the item is not
  masked in `+0xe4` (`L14390`). `+0xdc` still follows the press: when the held point leaves the latched item, the
  hit routine stores -1 there (`L22968`) and the release posts nothing. After a release the latch is -1 (`L22969`)
  and `+0xdc` takes the item under the pointer, so the body would post again if a second release reached it. Slots
  `+0x34` and `+0x84` run only after a post (`L22970`).

**Confidence.** High for the slots and the bodies, each read whole.

**Unknown.** Whether the second release still reaches a main menu that its first release closed. Run: EN original,
main menu, double click on "New Game"; count the calls of `R0820` and the `0x425` messages.

**Extends.** `MENU-143`, `MENU-146`, `MENU-116`. **Amends.** `MENU-195`: by the slots, a second press is a no-op.

**Amended.** `MENU-428` answers the run line.

### MENU-341

Listings `evidence/nav/r1-rom1/q2-*.txt` and `evidence/nav/r5-rom1/`.

- Stores of `+0x6bc`: 2 at `L09316` (new campaign) and `L06706` (load); 0 at `L09315`, `L09317` and
  `L09318`; 1 at `L09321`; 3 at `L09314`, `L09319` and `L09320`. `MENU-256` gives the routes.
- Setter of bit 9. `R1321` executes `or ah, 2` at `L22971` and stores at `L12069`. It has one direct caller,
  `L19231` (`q2-open-callers.txt`), in the close handler `R0709`: the accept of the pre-create page `+0x360`. The
  routine shows the child `+0x358`, the statistics page.
- Masked clear. The same handler executes `and ch, 0xfd` at `L22972` when the closing child is `+0x358`, and stores
  at `L22973`.
- Whole-word stores also remove the bit: 1 at `L06481`; 0 at `L11955`, `L11952`, `L11957` and `L11953`.
- Every other store of the field ors or ands a mask without bit 9. No instruction addresses the byte `+0x3dd`.

**Confidence.** High for the stores and masks. Medium for the session names (`MENU-256`). Medium that no pointer to
the field is passed to another writer: the census is by displacement.

**Extends.** `MENU-256`, `TOWN-373`.

### MENU-342

Listings `evidence/nav/r1-rom1/q3-*.txt` and `evidence/nav/r6-rom1/q3-*.txt`.

- Build. The screen builder `R0315` has one caller, `L13470` at start-up. It constructs the page (`L07694`,
  constructor `R1473`) and stores it in `campaign+0x360` (`L22974`). The constructor has no other caller.
- Opening. `R0909` has two callers: the new-campaign arm (`L11284`) and the accept of the character page
  (`L11285`). It writes the name, difficulty and class fields and calls slot `+0x80`, `R1475`. That routine
  reloads the art, resets the groups and the default name, builds the tip box, blacks the screen and presents it.
- Repaint. The page's message slot `R2162` paints through `R1474` on message `0x402`. The idle routine
  `R0560` sends `0x402` once per pass on the path where bit 0 of `+0x3dc` is clear and `campaign+0xbc` is set
  (`L02964`). There is no clock test on that path, so the whole page is painted and presented once per idle pass.
- Inside the paint two pictures have a clock: the spark, whose frame advances after more than 63 ms, and with the tips
  popup open the guided highlight `R1999` (`L13541`): it waits 500 ms after a hover and steps after more than 300
  ms (`TOWN-519`). Neither gates the paint.

**Confidence.** High for the build, the opening and the sender. Medium that no other pacer slows the idle passes: the
present and the framework's message loop were not read here.

**Unknown.** Paints per second. Run: EN original, main menu, New Game; count calls of `R1474` for 10 s with the
pointer still and for 10 s with it moving.

**Extends.** `MENU-236`, `TEXT-073`, `TOWN-519`.

**Amended.** `MENU-429` answers the run line; the rate is a lower bound.

### MENU-343

Listings `evidence/nav/r2-rom1/q5-*.txt`. Each of the four strings has the references named here and no other.

| Picture | Loaded | Field | Painted |
|---|---|---|---|
| `main\graphics\chrgen\leftup.bmp` | `L11269` in `R1995` | statistic panel `+0x60` (`L22975`) | `L22976` in `R0833` |
| `graphics\Interface\chrgen\FullStatsL.bmp` | `L22977` in `R2013` | name panel `+0x60` (`L22978`) | `L22979` in `R1992` |
| the same file | `L22980` in `R2329` | `+0x60` (`L22981`) | `R2017` |
| `chrgen\fighter\column.bmp` | `L22982` in `R0133` | skill panel `+0x60` (`L22983`) | `L22984` in `R1871` |
| `chrgen\mag\column.bmp` | `L22985` in `R0133` | the same field (`L22986`) | the same site |

- `R0133` loads one column by its class argument, so one skill panel holds one of the two pictures.
- The character page has its own `loader\LeftUp.bmp` (`L22987`), drawn by `R2017` with its `FullStatsL`.

**Confidence.** High for the loads, the fields and the paint calls. Medium for the panel names, which are descriptive.

**Extends.** `MENU-146`.

### MENU-344

Listings `evidence/nav/r2-rom1/q6-*.txt` and `evidence/nav/r6-rom1/q6-*.txt`; frame counts from `EXP-0190`
(`cursor-construction.tsv`).

- Fields of the cursor manager `L01181`: `+0x24` frame index, `+0x30` time of the last step, `+0x28` frame count,
  `+0x2c` period. Besides the constructor `L22988`, which stores 0 in `+0x24` (`L22989`), three routines were
  found that write the first two (Medium: no displacement census): the reset `R0321`, called by the setter
  `R0320` (both to 0), the draw `R0324` (`L22990`, `L22991`, `L22992`) and the poll `R0370`
  (`L22993`, `L19590`, `L19591`).
- The poll returns at once while the surface lock counter `[L09586]`, read by `L22994`, is nonzero (`L22938`).
  It has no test of the screen. It steps a cursor when the count exceeds 1 and the period has passed.
- Between the poll's store and the next blit on the primary: `R0322` lowers the use count and `R0325` restores
  the pixels saved under the cursor; then `R0323` calls `R0324`, which reads the clock and may step again, saves
  the pixels under the new place and blits frame `+0x24` (`L01495`).
- After a setter call the time is 0, so the next draw of a multi-frame cursor steps at once and shows frame 1.
- The town, shop, inn and school openers set `wait` (10 frames, period 100 ms) first and `default` (one frame) last
  (`L22995`, `L22996`, `L22997`, `L22998`). Of the shop's five later calls through `L09894` four pass
  `default` and one (`L22999`) passes `cantput`, one frame each. No multi-frame cursor is set in an open town screen
  by these sites.

**Confidence.** High for the fields, the poll and the openers. Medium for the list of writers. Medium for the open
town: the cursor of a held item was not read, and its frame count is not known here.

**Unknown.** The frame count of a held item's cursor. Run: EN original, shop, hold a weapon 3 s with the pointer
still; read `L23000` and `L23001`.

**Amends.** `MENU-176`: its Unknown on the town.

**Amended.** `MENU-424` answers the run line.

**Amended.** `MENU-681` reads the held item's cursor: one frame in every shipped picture, so it does not animate.

### MENU-345

Listings `evidence/nav/r2-rom1/q10-*.txt`.

- The player's service `L13584` compares its time argument with `+0x8`; a call before that time returns at once
  (`L23002`). The end of a due pass (`L23003`..`L23004`): when `+0x14` is 0 nothing more is done. Otherwise it
  reads the buffer volume. When the volume is less than `-(+0x64)` it calls the stop `R1233` (`L13585`); when
  not, it sets a lower volume computed by `L23005`.
- `L06448(duration, depth)` starts the fade: `+0x64` = depth (`L23006`), `+0x60` = the duration, not above the
  stream time left (`L23007`), `+0x14` = 1. Its Sound Options call passes 2000 and 8000.
- `L23005` uses `+0x60` for the slope only.
- The stop `R1233` and the play `R2086` both return at once unless `+0x9c` (the buffer) and `+0x10` are nonzero.
  With `+0x18` set the stop starts track `+0x1c` again instead of going silent.

**Confidence.** High: the bodies are read whole. Medium that the question meant the fade: the two gate fields `+0x9c`
and `+0x10` are the other pair in the same routine.

**Unknown.** The real length of a fade. Run: EN original, Sound Options, press Stop; time until the buffer stops.

**Extends.** `MAGIC-286`, `MENU-152`.

**Amended.** `MENU-425` answers the run line.

### MENU-346

Listings `evidence/nav/r4-rom1/q12-*.txt`.

- The panel's release `L23008` turns hit result 1 into `R1164`, which calls `R1162` on the current document.
- `R1162`: with `+0x38` at 0 it returns 0. Otherwise it stores `+0x38 - 21`, replaces a negative result by 0, and
  returns 1.
- On a 0 the panel lowers its document index `+0xb8` by one, not below 0. It does not write the offset of the document
  it goes to, so that document opens at the page last shown since the panel was built: `R1292` stores 0 for each
  document (`L23009`).
- Forward for comparison: `R1161` adds 21 only when the sum is below the line count `+0x18`.
- Keys. The panel's key-down slot `L23010` returns 1 and does nothing. The panel also owns a push button with an
  empty rectangle and an empty text, id 4, message `0x445` (built by `R0700` in `R1157`). Its key slot
  `R0713` takes Enter only and posts `0x445`, which `R0716` turns into a close. The button is a child, so it is
  asked first (`MENU-086`).
- No arm reads Escape, Page Up, Page Down or an arrow key.

**Confidence.** High for the bodies. Medium that Enter works in play: it also needs the button's visible and enabled
flags, whose value was not observed.

**Unknown.** Run: EN original, mission with two documents, open the panel; press Escape, Page Up, Up, then Enter, and
note which one closes it.

**Amends.** `MENU-DOC-009`: the backward step and the keys.

**Amended.** `MENU-434` answers the run line.

## Main menu cutscene item, spark, command labels, room texts, options close, save name, tip place (EXP-0742)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-364 | The cutscene list opens on a left release over menu region 2 (byte `0xa0`) if the held button touched 2 first, or with Shift or Ctrl held throughout; it posts `0x43b`, as does the list OK. Five direct calls reach the movie routine. | High / Medium | ● active (amended) | [EXP-0742](../experiments/EXP-0742-rom1-client-6/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| MENU-365 | The pre-create page's paint `R1474` picks the spark's place, a random point in one of five rectangles, and holds its clock: a frame step at the first paint after more than 63 ms, then a pause of 500 to 1004 ms. | High / Medium | ● active | [EXP-0742](../experiments/EXP-0742-rom1-client-6/) |
| MENU-366 | The detailed page's three command labels use ramp `[L09922]`, top (255,255,116), while hovered and `[L09928]`, top (185,159,73), otherwise; a press moves the label 1 px and does not change the ramp. | High | ● active | [EXP-0742](../experiments/EXP-0742-rom1-client-6/) |
| MENU-367 | No room title was found in the tavern, shop or school: the text draws in their painters are captions, numbers, cell texts and the unit card, and the 15 room pictures seen show no lettering (Medium). | High / Medium | ● active | [EXP-0742](../experiments/EXP-0742-rom1-client-6/) |
| MENU-368 | Esc in Game Options returns to the mission map, not to the Esc menu: that menu closed before the options message was posted, and the close tail posts no `0x416`. What the screen shows is Medium. | High / Medium | ● active (amended) | [EXP-0742](../experiments/EXP-0742-rom1-client-6/) |
| MENU-369 | The save dialog's name field is the generic edit, vtable `L06349`; its Backspace arm `L06489` removes the byte before the caret and leaves the selection fields as they are. | High | ● active | [EXP-0742](../experiments/EXP-0742-rom1-client-6/) |
| MENU-370 | Tips keep their 640x480 size and shift by the page origin, (80,60) at 800x600 and (192,144) at 1024x768; the mission tip stays at (10,20). Rows past the list height are not drawn; of 40 shipped tips one is cut (Medium). | High / Medium | ● active (amended) | [EXP-0742](../experiments/EXP-0742-rom1-client-6/) |

### MENU-364

Listings `evidence/nav/r1-rom1/q1-*.txt` and `evidence/nav/r4-rom1/q1-startup.txt`.

- Hit test. `R1148` reads one byte of the bitmap `[+0xbc]`, 640 bytes a row, at the pointer. Bytes `0x80`, `0x90` ..
  `0xf0` give regions 0..7 in `+0xd8` (byte table `L23011`, targets `L23012`); any other byte gives -1. Its three
  callers are the move, press and release slots of the main menu: `R2330`, `R2119`, `R0820`.
- Release. `R0820` switches through table `L14391`. The eight messages are `0x425`, `0x426`, `0x43b`, `0x428`,
  `0x418`, `0x422`, `0x429`, `0x10`. Region 2 reaches `L14388` and posts `0x43b`, unless bit 4 of `+0xe4` is set.
- The switch reads `+0xdc`, set by the last move or press, not the region of the release itself. While the button is held
  (first argument 1) `R1148` keeps in `+0xe0` the first region it meets (`L23013`..`L23014`). Over that region
  `+0xdc` holds it; over any other region or none it is -1 (`L23015`..`L22968`).
- So a press on another button and a release over region 2 post nothing. A press outside every region that is then dragged
  into region 2 does post; if it crosses another region first, it does not.
- The mask picture was not read here. `MENU-MASK-004` maps `0xa0` to button 3, and `MENU-ROUTE-163` saw the Cutscenes
  button open the list.
- Posters. The dword `0x43b` stands at three places of the code: this arm (`L23016`), the list's OK arm (`L23017`)
  and the inside of a jump at `L23018`.
- Movie routine. `R1658` has five direct calls and no pointer: `L14394` (start-up), `L14395`, `L14396`,
  `L14397`, `L14392` (list OK). `VIDEO-095` gives the last four arguments.
- Start-up argument. `L14394` pushes EBX, cleared at `L23019` and not loaded again, so it asks for row 0. The call runs only when `[L03937]`
  is not 0, the command line holds none of `-startserver`, `-internetserver` and `-aslfile`, and the logo routine
  `R2035` returns nonzero.

**Confidence.** High for the table, the messages, the three sites and the five calls. Medium that no other poster
exists: a computed message number is outside the search.

**Extends.** `MENU-MASK-004`, `MENU-STATE-007`, `MENU-168`. **Amends.** `VIDEO-094`, `VIDEO-095`.

**Amended.** `MENU-729`: the rule of the first region holds for a mouse word of exactly 1. With Shift or Ctrl held a press on another button and a release over region 2 do post `0x43b`.

### MENU-365

Listings `evidence/nav/r1-rom1/q2-*.txt`. `R1474` was read whole, to `L23020`.

- Clock. `[L23021]` holds a `timeGetTime` value, `[L23022]` the pause, `[L23023]` the first-use flags.
- While the frame `+0x74` is not 0 the paint draws sprite `+0x70` at the page origin plus (`+0x78`,`+0x7c`). After more
  than 63 ms (`L23024`) the frame becomes (frame + 1) mod count. At frame 0 nothing is drawn. Both times are tested in
  the paint only, so they are lower bounds.
- The start of a run does not store the clock, so frame 1 is drawn by one paint only: the next paint finds the old time
  stamp and steps at once.
- When the pause has passed, `L23025`..`L23026` picks a rectangle of the list `+0x84` as `rand / (0x7fff / count)`
  and a point `left + rand / (0x7fff / width)`, `top + rand / (0x7fff / height)`. The frame becomes 1 and the next pause
  is 500 + rand/65 ms.
- The list holds five rectangles: three levels and two more, the amulet and OK by `TOWN-521` (`L23027`..`L23028`).
- `0x7fff / 5` is 6553, so a rand value of 32765 or more gives index 5, one past the list: 3 of 32768 values.

**Confidence.** High for the arithmetic and the order. Medium for the effect of index 5: the memory after the list was
not read.

**Extends.** `TOWN-521`.

### MENU-366

Listings `evidence/nav/r2-rom1/q6-*.txt`. The painter `R1993` was read whole.

- For button i the painter takes `[L09922]` when the hover field `+0xc4` equals i and `[L09928]` when not.
- The pressed look needs `+0xc0` and `+0xc4` both equal to i. It changes the button picture and puts the label 1 px
  lower. The ramp is still the hover ramp.
- `R0572` builds both ramps: 256 entries, entry i being the top colour times i / 255.
- The rectangles are (484,44)-(624,90), (484,91)-(624,137) and (484,138)-(624,184) (`L23029`).

**Confidence.** High: the painter and the rectangle writer are whole routines, and `MENU-139` and `TOWN-535` agree.

**Extends.** `MENU-139`, `TOWN-535`.

### MENU-367

Listings `evidence/nav/r2-rom1/q7-*.txt`. "Room" means the tavern, the shop and the school. The network waiting room is
outside this card.

- Searched: every direct call of the text draws `R0571` and `R0765`, and every load of the fonts `[L06186]`
  (font4), `[L02677]` (font2), `[L03615]` (font1) and `[L10053]` (font3), inside the code of the three rooms. Font1
  and font3 have no load there (`evidence/nav/r4-rom1/q7-*.txt`).
- Tavern. The left panel draws the unit card, or two fixed lines (`main.txt` 47 and 48, EN "No units" / "selected") at
  x + 0x58, y + 0x36 and y + 0x42 when nothing is selected (`L20662`). The button panel draws three captions and two
  numbers. The centre draws a price, a pool text and one word per cell.
- School. The button panel draws two captions and two numbers (`R1905`).
- Shop. The button panel draws the captions and numbers of its four buttons (`R1027`); the grids draw quantity and price.
- Pictures. Fifteen were viewed once from the Russian archive; the English files are byte-equal. None holds lettering.
  In `graphics.res::interface/`: `shopbutton1`, `shopframe`, `shopinv`, `shopitem`, `shopmenu`, `shoptable`;
  `inn/buttonsarea`, `inn/centerarea`, `inn/leftpicture`, `inn/leftstats`; `shopanim/myitem`, `shopanim/shopitem`,
  `shopanim/shopmain`; `training/buttonsarea`, `training/trnhall`.
- Roster. The cells stand as `TOWN-467` says: 18 rectangles of 48x64 at x = 176 + 48 * (i mod 6),
  y = 480 - 64 * (i / 6 + 1) on the 640x480 page. `R1903` was read again whole.

**Confidence.** High for the listed draws and the roster. Medium that no title exists: a draw through a computed font
pointer is outside the search, and the pictures were judged by eye.

**Extends.** `TOWN-467`, `TOWN-391`, `SHOP-SCREEN-035`.

### MENU-368

Listings `evidence/nav/r3-rom1/q9-*.txt` and `evidence/nav/r4-rom1/q9-*.txt`.

- A row of the Esc menu sends `0x47a`. The panel's handler `R1300` first calls `R0716(0x445)`, which hides the menu
  and posts `0x44c`; then it posts the row's own message, `0x41b` for Game Options.
- `0x44c` is therefore handled first. Its close tail clears bit 3 of `+0x3dc` (9 to 1) and deletes the menu. The arm of
  `0x41b` at `L06414` needs `+0x3dc` equal to 1 and only then builds the options dialog.
- Esc in the options goes `R0818`, `0x446`, `R0716`, `0x44c` and the same tail `L03359`..`L03639`. The tail
  clears bit 3, restarts the pacing clock when the word is then 1 and `+0x6bc` is 2 (`L23030`..`L23031`), deletes the
  dialog and sends `0x408` to `[+0xd4]`.
- The tail repaints the root at once only when `+0x3dc` is not 1 or `map+0x80` is not 0. Otherwise the next map frame
  paints over the dialog.
- The tail posts no `0x416`, the message that builds the Esc menu. The cutscene list differs: its OK arm posts its own
  opening message again.

**Confidence.** High for the messages, their order and the tail. Medium for the picture on the screen: no original was
run.

**Unknown.** The screen itself. Run: EN original, any mission, Esc, Game Options, Esc; note whether the map or the Esc
menu is shown.

**Extends.** `MENU-282`: the close of the mission Esc menu, Medium there, is read here. **Amends.** `MENU-151`.

**Amended.** `MENU-430` answers the run line.

### MENU-369

Listings `evidence/nav/r3-rom1/q11-*.txt`.

- The builder `R1221` calls the edit constructor `L06347` at `L13388` with id 1. The constructor has seven call
  sites; the class vtable is `L06349`.
- Key-down slot `+0x6c` is `R1260`. Key 8 goes to `L06489`..`L08052`.
- With the caret `+0x70` at 0 the arm changes nothing and the slot returns 0. Otherwise the caret drops by one, the byte
  there leaves the text, the blink phase restarts (`R1265`), the field repaints and the slot returns 1. The parent gets
  `0x46d` in both cases.
- The selection ends `+0x68` and `+0x6c` are neither read nor written in this arm, so Backspace deletes one byte even
  when text is selected.
- The name field of the character generator (vtable `L07729`) and the chat line (`L06361`) are other classes.

**Confidence.** High: constructor call, slot and arm were read.

**Extends.** `MENU-088`, `MENU-126`, `MENU-091`.

### MENU-370

Listings `evidence/nav/r3-rom1/q12-*.txt`; row counts from `tools/tiprows` on both roots.

`L23032`..`L23033` stores the page rectangle: origin ((W - 640) / 2, (H - 480) / 2). The page constructors pass it
to the base window, and `R1224` adds the parents' corners to a child's rectangle.

| Tip | 640x480 | 800x600 | 1024x768 |
|---|---|---|---|
| town | (328,0)-(640,200) | (408,60)-(720,260) | (520,144)-(832,344) |
| tavern | (160,0)-(472,200) | (240,60)-(552,260) | (352,144)-(664,344) |
| school | (0,0)-(456,200) | (80,60)-(536,260) | (192,144)-(648,344) |
| shop | (164,162)-(476,298) | (244,222)-(556,358) | (356,306)-(668,442) |
| detailed page | (160,280)-(472,480) | (240,340)-(552,540) | (352,424)-(664,624) |
| pre-create page | (232,0)-(640,136) | (312,60)-(720,196) | (424,144)-(832,280) |
| mission | (10,20)-(370,188) | same | same |

- The mission tip is a child of the map view, whose corner is (0,0) at every size.
- Text. The list constructor `R0699` wraps the whole text at the list width. The row pitch is the font height plus 2,
  12 px for font2. The number of visible rows is the smaller of the list height divided by the pitch and the row count
  (`+0x8c`).
- The painter `R0763` draws from the first row for that many rows. Further rows are not drawn, not shrunk and not
  marked.
- The tip has no scroll bar: the routine that adds one, `R1184`, has two callers, `L23034` and `L23035`, and neither
  is the tip. The popup returns 0 for a key press (`R1478`), so a key does not scroll it.
- Shipped text. 39 of the 40 nodes (20 per root) fit. RU `town.txt` needs 13 rows and shows 11, so its last two rows are
  not drawn; EN `town.txt` needs 11 of 11.

**Confidence.** High for the origins, the list arithmetic and the callers. Medium for the absolute rectangles, which join
`TOWN-480`, `TOWN-516` and `MENU-137` with the origin, and for the row counts, which come from a transcription of the wrapper.

**Unknown.** The picture itself. Run: RU original with `-800` and `-1024`, tips on, enter the town; compare the rectangle
and count the text rows.

**Amends.** `MENU-137`.

**Amended.** `MENU-435` measures the EN tips at 800x600; the RU run stays open.

## The paint order of a mission frame (EXP-0703)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-236 | In a mission each idle pass sends 0x402 once to the root `campaign+0xcc` by a direct slot `+0x48` call when `campaign+0xbc` is nonzero: after the pacer's step loop and edge scroll, or on the paused path (Medium: other senders unread). | High / Medium | ● active | [EXP-0703](../experiments/EXP-0703-rom1-paint-layers/) |
| MENU-237 | 0x402 goes to the root's children in list order: the map view offers it to its own children and runs its frame routine only if they all return 0 (`jne L01232`), then the column passes it to its four children, each under its own gate. | High / Medium | ● active | [EXP-0703](../experiments/EXP-0703-rom1-paint-layers/) |
| MENU-238 | The map view frame routine ends with edge fills, a 16-px strip, damage numerals, message lines, the F12 box, its children in list order (if `vt+0x20(this,0x20)` returns 0), the hover cursor choice, then presents of the dirty rectangle. | High / Medium | ● active (amended) | [EXP-0703](../experiments/EXP-0703-rom1-paint-layers/), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |
| MENU-239 | The paint and 0x402 walks go from index 0 up and read no position or z field (walks read in older claims); a later-appended sibling paints over an earlier one if AddChild appends (Medium: its array insert was not read). | High / Medium | ● active | [EXP-0703](../experiments/EXP-0703-rom1-paint-layers/) |
| MENU-240 | The mission tip popup is child 0x10 of the map view and paints in the frame's child walk after the message lines; both Esc menus and Drop Gold are root children that share its paint slot (31 dword locations hold it; 27 unclassified). | High / Medium | ● active | [EXP-0703](../experiments/EXP-0703-rom1-paint-layers/) |
| MENU-241 | Message lines are drawn in the map frame routine before its children, so its popups and the chat entry cover them; the chat entry's bottom edge is laid out at the owner's bottom minus the open inventory and spellbook heights (Medium). | High / Medium | ● active | [EXP-0703](../experiments/EXP-0703-rom1-paint-layers/) |
| MENU-242 | Showing an Esc menu or event panel darkens the screen once at level 3, presents it, then paints the panel; bit 3 stops the idle pacers (no 0x402 from them); the Drop Gold opener `R1243` has no remap (Medium: modal paint unread). | High / Medium | ● active | [EXP-0703](../experiments/EXP-0703-rom1-paint-layers/) |
| MENU-243 | On the route read, no further paint call follows the right column's children except a shown panel's darkening, a panel overlapping the column and the cursor; Medium: the population is the route read, not a census. | Medium | ● active | [EXP-0703](../experiments/EXP-0703-rom1-paint-layers/) |

### MENU-236

Population: windows `evidence/n4/listings/w-L02630.txt` (`L02630`..`L21665`, 62 instructions, to `ret`),
`evidence/n3/listings/w-L20622.txt` and `evidence/n3/listings/w-L09412.txt` (`L09412`..`L21666`, to `ret 4`);
`evidence/n6/listings/w-R0260.txt` and `w-R0640.txt`. Older claims used: `SESS-PACE-018`, `SESS-IDLE-019`,
`SESS-PAUSE-020`, `DLG-STOP-012`, `MENU-208`, `MISSION-087`, `TEXT-151`.

- Normal arm `R0454`, after the catch-up branch `jbe L03368` (`L02630`): when `[L00210]` is zero and
  `campaign+0x3dc` is 1 (`L21667`..`L21668`), the pointer cells `[L01257]` and `[L01258]` are compared with 0
  and with the screen width and height minus 2; each edge hit calls `R1678` or `R1679` on `campaign+0xd0` with
  -1 or 1, and any hit sends 0x408 to `campaign+0xd8` through slot `+0x48` (`L21669`..`L21670`; `MISSION-087`:
  0x408 sets the minimap's `+0x6c` to -100).
- Then `campaign+0xbc` is tested (`L21671`, `je L21672`); when nonzero `ECX` is loaded from `campaign+0xcc`
  (`L21673`) and 0, 0, 0x402 are pushed before the call through slot `+0x48` (`L21674`..`L21675`). The cursor
  poll `R0370` on `L01181` follows (`L21676`) and the routine returns.
- Paused path (bit 0 of `+0x3dc` clear, `SESS-IDLE-019` branch 2): the same test of `campaign+0xbc` (`L21677`),
  `ECX` from `campaign+0xcc` (`L21678`) and the same call with 0x402 (`L21679`..`L02964`), then `R0370`.
- Common tail `L03336`, reached by all five idle branches (`DLG-STOP-012`): `R2085` on `L00625` and on
  `L00522`, `R0370`, then 0, 0, 0x462 to `campaign+0xcc` through slot `+0x48` (`L21680`..`L21681`), and
  the handler returns 1.
- The other two pacer arms (`SESS-PACE-018`), read whole in `evidence/n6/listings/w-R0260.txt` (80 instructions)
  and `w-R0640.txt` (105), end the same way: `campaign+0xbc` tested (`L21682`, `L21683`), `ECX` from
  `campaign+0xcc`, 0, 0, 0x402 pushed and the call through slot `+0x48` (`L13537`..`L21684`,
  `L20623`..`L21685`), then `R0370`; `R0260` also calls `R1200` after the send (`L21686`).

**Confidence.** High for every instruction named (five windows to their returns): every pacer arm and the paused
path send at most one 0x402 to the root per idle callback. Medium for "once per idle pass" in every mission state:
the writer of `campaign+0xbc` was not read. Medium for these being the only 0x402 senders to the root: `MENU-208`
lists eight `push 0x402` sites, four of them (`L20624`, `L20625`, `L20626`, `L20627`) in routines not read,
and other forms of 0x402 (register moves, posts) were not searched.

**Unknown.** Settle with the EN original in a running mission: count 0x402 arrivals at `campaign+0xcc` per second and
compare with the 0x401 steps, then pause and compare again.

**Amends.** `TEXT-151` (the 0x402 call of the paused path goes to the object at `campaign+0xcc`; `campaign+0xbc` is
only its gate). **Extends.** `MENU-208`.

### MENU-237

Population: windows `evidence/n1/listings/w-R0333-0.txt` (`R0333`..`L01626`, to `ret 0xc`) and
`evidence/n2/listings/w-L21687.txt` (whole, 21 instructions); the four column-child slots in the committed EXP-0685
listings `experiments/EXP-0685-rom1-div-ready/evidence/n6/listings/h R1204.txt`, `h R1206.txt`, `h R1205.txt`,
`h R0350.txt`; slot and case locations in `evidence/n2/dwordrefs.tsv`, `evidence/n2/switches.tsv` and
`evidence/n5/dwordrefs.tsv`. Older claims used: `TOWN-139`, `MENU-086`, `MENU-179`, `MENU-COMBAT-017`,
`AI-CURSOR-177`, `MENU-208`, `MISSION-087`, `TOWN-063`, `AI-CURSOR-219`, `MENU-088`, `AI-1282`, `TOWN-480`, `SESS-COMPOSE-059`; slot
locations of the map view's children in `evidence/n7/dwordrefs.tsv`.

- Root (class `L03640`): slot `+0x48` is `R0390` (its dword at `L21688`). For a code other than keys and mouse
  it offers the message to each child's slot `+0x48` in list order until one returns nonzero (`TOWN-139`,
  `MENU-086`, `MENU-179`). The list at mission entry is map view `+d0`, column `+d4` (`MENU-COMBAT-017`).
- Map view slot `R0333` (dword at `L01628`, class `L03067` + 0x48): it calls `R0390` first (`L03068`),
  which offers 0x402 to the map view's own children; a nonzero result jumps to the return (`cmp`, `jne L01232`
  at `L21689`, `L03078`). On zero the switch takes 0x402 to `L01234` (the jump table of the map view's switch is `AI-CURSOR-177`'s;
  it is not committed here), which calls
  `R0379` (`L20558`) and returns the stored base result, 0 (`L01232`).
- Column slot `L21687` (dword at `L21690`, class `L06482` + 0x48): for 0x200 with `[L00210]` set it calls
  `R0367` on `L01181`; every code then goes to `R0390` (`L21691`) and its result is returned.
- Column children in list order `d8`, `dc`, `e0`, `e4` (`MENU-COMBAT-017`). Each slot calls `R0390` first and
  switches only on a zero result; its 0x402 case is index 0 (dwords `L20616` at `L21692` and `L21693` at
  `L21694`, the first cell of each jump table; composed switches `ch` and `fl` selector 0 give `L11919` and
  `L21695`). Each returns the base result.
  - minimap `R1204` (dword at `L21696`): `+0x3dc` = 1 (`L20616`, `jne`) calls its slot `+0x34`
    (`L21697`), then `R0319`;
  - command panel `R1206` (`L21698`): `+0x3dc` = 1 (`L20617`) and `+0x6c` nonzero call `+0x34` (`L21699`),
    then `R0336`;
  - character panel `R1205` (`L20950`): `+0x3dc` 1 or 3 (`L11919`..`L21700`) and `+0x60` nonzero call
    `+0x34` (`L21701`), then `R0338` when `+0x3dc & 3`;
  - filler `R0350` (`L21702`): `+0x3dc` = 1, its own height at least the character panel's
    (`L21703`..`L21704`) and `+0x5c` nonzero call `+0x34` (`L21705`), then `R0337` when `+0x3dc` = 1.
- Slot `+0x34` of all eight mission classes (root, map view, column, its four children, tip popup) is `R0366` and
  slot `+0x38` is `R0354` (`evidence/n5/dwordrefs.tsv`): the own paint slot `+0x2c`, then a present of the own
  rectangle (`TOWN-063`). The paint slots are `R0310` (`L21706`), `R0316` (`L21707`), `R0389`
  (`L12710`) and `R0349` (`L21708`).
- So one 0x402 paints and presents the map view with its children first, then each column child in the order
  minimap, command panel, character panel, filler, each only when its gate passes; the cursor is composited at each
  present (`AI-CURSOR-219`).

- The map view's children: the inventory grid class `L06494` has slot `+0x48` `R1259` (dword at `L21709`;
  five other tables hold it) and the spellbook class `L16050` has `R0096` (`L21269`). Both were read whole
  (`evidence/n7/listings/w-R1259.txt`, 17 instructions; `w-R0096.txt`, 102): for 0x402 each calls the base
  router `R0390` (`L21710`; `L21711` after the switch on 0x411 and 0x417 falls through) and returns its
  result, so each returns what its own children return.

**Confidence.** High for the slots, cases, gates and returns named. Medium that the map view's children return 0 for
0x402: the inventory grid and the spellbook return their own children's result (children not read); the tip popup's
slot `R1478` (dword at `L21712`) forwards 0x402 to `R0716` (`TOWN-480`), whose 0x402 result was not read;
the chat entry's slot was not read. A nonzero return would skip the map frame and end the root walk.

**Unknown.** Settle with the EN original in a mission: breakpoints on `R0379`, `R0310`, `R0316`,
`R0389`, `R0349` and `R0351`; record their order within one idle pass with the inventory and a tip open.

**Amends.** None. **Extends.** `MENU-208` (the paint calls of the four 0x402 arms), `MISSION-087` (the minimap's 0x402
route), `SESS-COMPOSE-059` (the 93 and 96 vtables hold `R0366` and `R0354`).

### MENU-238

Population: windows `evidence/n1/listings/w-L19595-0.txt` (256 instructions, capped) and `w-L19595-1.txt` (to the
routine's `ret` at `L01621`); `evidence/n2/listings/w-L13751.txt`; imports in `evidence/n2/iat.tsv`. Older claims
used: `TERR-SPR-137`, `MENU-176`, `ANIM-NUM-020`, `MISSION-MSGLINE-056`, `MENU-060`, `MENU-081`, `SESS-COMPOSE-057`,
`AI-CURSOR-233`, `TOWN-208`, `TOWN-356`, `TOWN-605`, `MENU-COMBAT-017`.

After the ten map phases (`TERR-SPR-137`) the routine runs, in this order:

1. `R0370` on the cursor manager (`L19595`, `MENU-176`), the back-surface lock `R0346` (`L21713`), and
   `R0373` with the dirty rectangle `view+0xf4` (`L10863`).
2. Up to two calls of the fill `R0718` with last pushed argument 0 (`L21714`..`L21715`; the signature of
   `R0718` was not read), chosen by the locals
   `[ebp-0x64]`, `[ebp-0x38]` and, in one arm, a screen width of 800 (`cmp [L00618], 0x320`).
3. A 16-px strip at x = `[ebp-0x40]` - 0x10 (`MENU-081` reads that local as the view width), drawn through slot
   `+0x38` of sprite objects: `[L21716]`, height 0x9e, at y offset 0; `[L21717]` when `view+0x140` is zero or
   `view+0x144 & 0x24` is nonzero, else `[L21718]`, height 0x50, at 0x9e; `[L11832]` when `L20656` on
   `campaign+0xe0` returns nonzero, else `[L11982]`, height 0xf2, at 0xee; at 0x1e0, `[L21719]` and `[L11982]`
   when the screen height exceeds 600, `[L21720]` when it exceeds 480. The heights 158, 80 and 242 are the
   minimap, command and character rows of the column (`MENU-COMBAT-017`); `[L11832]` holds
   `graphics\interface\HumanBackL.bmp` (`TOWN-356`, `TOWN-605`).
4. `R0373` with the local rectangle at `[ebp-0x48]` (`L21721`); the damage numerals `R0570` on `view+0x3f3c`
   (`L02674`, `ANIM-NUM-020`); the message lines `R1276` on `view+0xa10` (`L06503`, `MISSION-MSGLINE-056`).
5. The draw counter and, when `[L06275]` is set, the F12 box and its text (`L06472`..`L21722`, `MENU-060`,
   `MENU-081`).
6. `R0373` with `[ebp-0x30]` (`L21723`), then the child paint walk `R1991` on the view (`L21724`): when
   `vt+0x20(this,0x20)` returns 0 (`TOWN-208`), every child of the map view in list order through its slot `+0x2c`;
   with a nonzero return the walk paints no child.
7. The unlock `R0312` (`L21725`) and the hover cursor choice `R0219` (`L01619`, `AI-CURSOR-233`).
8. When `[ebp-0x50]` equals `view+0x104`: `SubtractRect` takes `[ebp-0x60]` out of `view+0xf4` and, when
   `IsRectEmpty` is false, `[ebp-0x60]` is presented (`L21726`..`L09621`); `view+0x104` takes `[ebp-0x50]`;
   `view+0xf4` is presented (`L09622`); with F12 set, (360,0)-(450,24) is presented (`L09623`).
9. `view+0x74`, `+0x78`, `+0x7c` are cleared, `+0x5c` and `+0x60` are copied to `+0xec` and `+0xf0`, and it returns.

The map view's paint slot `+0x2c` is `L13751` (dword at `L21727`): it sets `view+0x74` to 1 and calls
`R0379` (whole, 11 instructions), so a subtree paint redraws the whole map and the same tail.

**Confidence.** High for the order and every call site (the tail read to its `ret`). Medium for the art of the strip
pieces other than `[L11832]`, the fill rectangles, the contents of the three clip rectangles (`R0373` is not
read) and the meaning of `[ebp-0x50]`.

**Unknown.** Settle with the EN original at 640x480: F12 on, inventory and a tip open; capture one frame and record
whether the tip and the inventory cover the message lines and which pixels at x 464..479 are filled.

**Amends.** None. **Extends.** `MISSION-MSGLINE-056`, `MENU-060`, `SESS-COMPOSE-057`, `TERR-SPR-137`.

**Amended.** EXP-0813. The clip rectangle is read. `R0373` copies four numbers into the clip words `L01503` to `L01506`; right and bottom are outside (`R1251`). For the numerals and the message lines it is set at `L21721` to the rectangle of the map view on the screen, (0, 0) to (W-160, H): 480 x 480, 640 x 600 and 864 x 768 in the three modes. The 16-px strip, x from W-176 to W-161, lies inside and is drawn before them, so a long line is painted over the strip. The panel from x = W-160 on lies outside. The children come later with a clip rectangle of their own frame (`R1975`), so an open tip, (10, 20) to (370, 188), covers the lines under it and never reaches the strip. This replaces the Medium on the contents of the clip rectangle set at `L21721` and answers the Unknown, except the pixels of the strip's pieces. High.

### MENU-239

Population: `evidence/n1/dwordrefs.tsv`, `evidence/n1/callers.tsv`, `evidence/n2/dwordrefs.tsv`,
`evidence/n5/dwordrefs.tsv`, `evidence/n2/listings/w-R1244.txt`; the RemoveChild listing of `MENU-209`
(`experiments/EXP-0685-rom1-div-ready/evidence/n7/listings/rm R0384.txt`). Older claims used: `TOWN-208`,
`MENU-INPUT-016`, `MENU-209`, `MENU-086`, `MENU-179`, `MENU-COMBAT-017`, `AI-CURSOR-234`, `MENU-137`, `MENU-080`,
`MENU-087`, `TOWN-087`, `TOWN-063`.

- One list per widget at `+0x1c`. AddChild `R0385` appends and stores the owner at the child's `+0x30`
  (`MENU-INPUT-016`; Medium: `MENU-179` did not read its array insert `L19631` or `L19634`, and this experiment
  read no listing of `R0385`); RemoveChild `R0384` removes the matching entry and clears its `+0x30`
  (`MENU-209`, listing read there). Neither takes a position. A sibling reaches the end of the list only by a removal
  and a new append, the sequence the tavern uses (`TOWN-087`).
- The paint walk `R1991` calls each child's slot `+0x2c` from index 0 to count - 1 and reads only the count and the
  elements (`TOWN-208`); it is skipped when `vt+0x20(this,0x20)` is nonzero (`TOWN-208`). The message walk for 0x402
  goes in the same order (`MENU-086`, `MENU-179`, `MENU-237`). If AddChild appends, a later sibling paints after, and
  over, an earlier one. The two walks read no position or z field; the listings of `R1991`, `R0642` and
  `R0390` were read by the older claims, not here (this experiment holds caller and dword censuses only).
- The base class `L03640`, the root's, has `R1991` itself as slot `+0x2c` (dword at `L21728`): the root draws
  nothing of its own. The column's slot `+0x2c` `L21729` (dword at `L21730`) is a jump to `R1991` (`L21729`,
  `evidence/n1/callers.tsv`). Slot `+0x34` of the root is `R0366` (`evidence/n5`), so a root subtree paint runs
  the map view's `L13751` (the whole map and its children, `MENU-238`), the column's four children, any later root
  child, then one present of the root rectangle (`TOWN-063`). The chat attach calls it (`L21731`).
- The mission lists. At entry the root holds map view, column; the column holds minimap, command panel, character
  panel, filler (`MENU-COMBAT-017`). Later appends: to the map view, the inventory grid `+0xe8` and the spellbook
  `+0xec` on `0x40e` and `0x40f` (`AI-CURSOR-234`), the tip popup id `0x10` (`MENU-137`) and the chat entry `+0x124`
  (`L21732`); to the root, every panel `R0361` shows (`MENU-INPUT-016`) and the Drop Gold modal (`MENU-080`).

**Confidence.** High for the walks as `TOWN-208` and `MENU-179` read them, for the removal, the slots by dword
location and the entry lists. Medium for the append: `L19631` and `L19634` were not read (`MENU-179`). Medium that
no other routine inserts into a child list at a position: the 235 AddChild sites and the callers of the array add
`L19631` were not censused.

**Unknown.** Settle with the EN original: open the spellbook, then a tip where they overlap, then close and reopen the
spellbook; record which of the two covers the other.

**Amends.** None. **Extends.** `TOWN-208`, `MENU-INPUT-016`.

### MENU-240

Population: `evidence/n2/dwordrefs.tsv` (31 dword locations holding `R1311`, count in
`evidence/derived/d1-counts.tsv`), `evidence/n1/listings/w-L19595-1.txt`, `evidence/n2/listings/w-R0361.txt`.
Older claims used: `MENU-137`, `TRIG-TIPS-087`, `TRIG-TIPS-088`, `MENU-127`, `TOWN-208`, `TOWN-209`, `DLG-WIN-001`,
`DLG-PANEL-035`, `DLG-STOP-012`, `MENU-ESC-010`, `MENU-INPUT-016`, `MENU-059`, `MENU-080`, `AI-CURSOR-234`,
`TOWN-062`, `TOWN-165`.

- Builder: the tip popup class `L06362` is built by `R1261`; the mission site is `L11819`, id `0x10`, parent
  `[campaign+0xd0]`, the map view, rectangle (10,20)-(370,188) relative to it (`MENU-137`). A new mission tip deletes
  the older popup first, so at most one is open (`TRIG-TIPS-087`); Close posts `0x45a` and the campaign arm deletes it
  (`MENU-137`).
- Paint: its slot `+0x2c` is `R1311` (dword at `L21733`): the own rectangle, the own slot `+0x30` (a tiled frame,
  `TOWN-209`; lm frames 9..17 without the dialog snap, `MENU-127`), then the child walk over list, Close and check
  box (`TOWN-208`). As a child of the map view it is painted by the frame routine's walk at `L21724`, after the
  message lines and the F12 box and before the map view's present (`MENU-238`), in its list position among the
  inventory grid, the spellbook and the chat entry (`MENU-239`).
- Shared paint slot, not shared list: `R1311` is held by 31 dword locations in `.rdata`
  (`evidence/n2/dwordrefs.tsv`); four are identified as slot `+0x2c` of a class: both Esc menu classes `L06202` and
  `L06201` (dwords at `L21734` and `L21735`), the Drop Gold class `L01485` (`L21736`; `MENU-080` names that
  class) and the tip popup. The other 27 were not classified, nor was it read whether they are root or map view
  children; code immediates of the address were not searched. The paint of `R1311` is `TOWN-208`'s read. The three
  named panels are root children (`MENU-INPUT-016`, `MENU-080`), so they paint after the right column, never between
  the map view's children (`TOWN-062` and `TOWN-165` read `R1311` as a shared epilogue). Their rectangles differ: the Esc menus (100,60)-(440,400)
  and (100,100)-(440,340) (`MENU-ESC-010`).
- The mission event text panel (`MENU-110`) is the dialogue panel of `DLG-WIN-001`, whose caller list holds the
  mission event text arm of `R0701`; `R0361` shows it: a
  snapped nine-piece lm frame with an 8 px shadow, 488x232 at (76,124) at 640x480 (`DLG-PANEL-035`). Its class
  table was not identified here, so whether it also uses `R1311` is not read.
- Notices are rows of the message line (`MENU-059`), not popups (`MENU-241`).
- Two at once: two tips cannot coexist. A panel shown over a tip remaps the whole screen, the tip included, presents
  it and draws the panel (`MENU-242`); with bit 3 set the idle pacers stop (`DLG-STOP-012`), so the idle repaint
  does not reach the tip while the panel is up (other repaint routes were not read, `MENU-242`). A tip and the inventory, spellbook or chat entry stack in list order.

**Confidence.** High for the parent, the paint slot, the place in the frame and the 31 dword locations. Medium for the
class of the other 27 locations, whether they are root or map view children, for the
event-text panel's paint slot and for what is repainted when a panel closes (not read).

**Unknown.** Settle with the EN original in mission 1 at 640x480: trigger a tip, open the inventory and an event text;
record which pixels of the tip survive under the panel and whether the tip returns intact when the panel closes.

**Amends.** None. **Extends.** `MENU-137`, `TOWN-062`, `TOWN-165`.

### MENU-241

Population: windows `evidence/n1/listings/w-L19595-1.txt`, `evidence/n1/listings/w-R0333-0.txt`,
`evidence/n2/listings/w-R1244.txt` (whole, 19 instructions) and `evidence/n3/listings/w-L21737.txt` (whole, 64
instructions). Older claims used: `MISSION-MSGLINE-056`, `MISSION-MSGLINE-057`, `MENU-059`, `MENU-080`, `MENU-087`,
`AI-CURSOR-234`, `AI-CURSOR-229`, `TOWN-354`, `MENU-238`, `MENU-239`.

- Message lines: the list `view+0xa10` is drawn by `R1276` (`MISSION-MSGLINE-056`) at `L06503`, inside the frame
  routine, after the map, strip and numerals and before the F12 box and the child walk `L21724` (`MENU-238`). Every
  child of the map view (tip popup, inventory grid, spellbook, chat entry) is painted after it, over it where they
  overlap. The `0x401` arm also calls `R1281` on the same list (`L06534`; not read). Notices are rows of this
  list (`MENU-059`).
- Chat entry attach `R1244`: stores 1 at `view+0xe0` (`L21738`), appends `campaign+0x124` to the map view
  (`L21732`), lays it out with `L21737` (`L21739`), calls the entry's slot `+0x80` (`L21740`), calls the
  root's slot `+0x34` (`L21731`: the whole tree is repainted and presented, `MENU-239`) and stores 1 at
  `campaign+0xc0` (`L21741`). The entry builds one text child (`MENU-087`).
- Layout `L21737`: with h the entry's own height and w its width from its own rectangle at `+0x8`, B the sum of
  the heights of the spellbook (when `R0317` on the owner is nonzero, `L21742`..`L21743`) and of the inventory
  grid (when `R0380` is nonzero, `L21744`..`L21745`), and P the owner's `+0x14`, it stores left 0, top
  P - h - B, right w, bottom P - B (`L21746`..`L21747`); with no band open its bottom is P. The owner is the map
  view (`AddChild` sets `+0x30`). The band heights are read from `[session+0xec]` and `[session+0xe8]`, the session
  object being the result of `R0347` slot `+0x7c` (`L21748`..`L21749`). `AI-CURSOR-234` names the two tests
  the inventory and spellbook presence tests. The bands' own rectangles (set by constants off `this+0x10` and
  `+0x14`, `AI-CURSOR-234`) and the host redirect of the spellbook to `[sess+0xf0]` when `sess+0x3dc & 2`
  (`AI-CURSOR-229`, `TOWN-354`) were not read, so the entry's position relative to the bands is Medium.
- Relative to the right column: the map view and its children are painted and presented before the column's
  children (`MENU-237`); their rectangles were not shown to overlap the column (`MENU-243`).

**Confidence.** High for the order, the attach sequence and the layout arithmetic of `L21737` (whole routines).
Medium for the screen position in pixels and for "above the bands": the entry's own size, the band heights, the
bands' rectangles and whether a band is open at a given moment were not read.

**Unknown.** Settle with the EN original at 640x480: open the chat entry with and without the inventory open and
record its rectangle and whether message lines show through it.

**Amends.** None. **Extends.** `MISSION-MSGLINE-056`, `MENU-087`, `AI-CURSOR-229`, `TOWN-354`.

### MENU-242

Population: windows `evidence/n2/listings/w-R0361.txt` (`R0361`..`L19599`, whole, 49 instructions),
`evidence/n3/listings/w-L09412.txt`; `evidence/n2/callers.tsv` (19 rel32 sites of `R0361`). Older claims used:
`DLG-DIM-013`, `DLG-STOP-012`, `SESS-IDLE-019`, `DLG-DRAW-015`, `DLG-MODAL-017`, `AI-CURSOR-221`, `MENU-INPUT-016`,
`MENU-208`, `MENU-ESC-010`, `DLG-WIN-001`, `MENU-080`, `MENU-126`, `AI-CURSOR-177`, `MENU-STOP-015`. Found by a ledger
search and not re-read here: `MENU-051`, `MENU-052` (F1 and the session word).

- Order inside `R0361`: compare the panel with `campaign+0x3a8` (`L03405`); OR 0x8000 into `+0x3dc` when equal
  (`L03406`), else OR 8 (`L03329`); store the word (`L03330`); append the panel to the root (`L07717`); the
  panel's slots `+0x78` and `+0x80` (`L07718`, `L07719`); lock (`L21750`); remap level 3 over (0,0) to the
  screen width and height (`L03337`..`L03338`, `DLG-DIM-013`); unlock (`L01481`); present the whole screen
  (`R0364`, `L01482`; `R0364` as a whole-screen present is `AI-CURSOR-221`'s read); the panel's slot `+0x34`, its own paint and present (`L01483`); clear `campaign+0x41c`;
  the cursor setter with `[L01211]` (`L19601`, `MENU-208`); with `[L00210]` set, `R0367` and `R0111`; return.
  The darkening is therefore below the panel and above everything painted before it, the right column included.
- Both Esc menus (`MENU-ESC-010`, `AI-CURSOR-221`) and the event-text dialogue panel (`DLG-WIN-001`) are shown this way.
  The panel stored at `campaign+0x3a8` gets bit 15 and runs a nested message loop instead (`DLG-MODAL-017`).
- Beneath it: with bit 3 set the idle handler runs no pacer arm and sends no 0x402 or 0x401 (`SESS-IDLE-019` branch
  4, `DLG-STOP-012`), so the map frame routine and the column children are not reached by the idle repaint; the gates
  they test also need the word 1 (`MENU-237`). `MENU-208` lists four `push 0x402` sites (`L20624`, `L20625`,
  `L20626`, `L20627`) in routines not read, and other forms of 0x402 (register moves, posts) were not searched.
  The root's slot `+0x34` subtree paint is a route to a repaint that bit 3 does not halt (the Drop Gold opener uses
  it). Nothing else draws differently on the route read (`DLG-DRAW-015`). The darkened pixels stay in the back
  surface until something repaints them.
- Still running: the idle tail sends 0x462 to the root in every branch (`L21680`..`L21681`, `MENU-236`). The map
  view's own switch sends 0x462 to its default arm (`AI-CURSOR-177`), and 0x462 lies outside the four column
  children's switch ranges (0x402 plus at most 0x10, `MENU-237`'s listings). 0x462 is the caret step of the text edit class (`MENU-126`), so an edit inside a
  panel can repaint on it; the panel classes' own 0x462 handling was not read. Under the `+0x3a8` panel the nested loop
  bypasses the idle handler, so not even 0x462 is sent.

- The Drop Gold modal is shown another way. Its opener `R1243`, read whole (`evidence/n6/listings/w-R1243.txt`,
  88 instructions to `ret 0xc`; the whole routine is also `MENU-080`'s read): it runs only when `cmp word [eax+6],
  0xffff` is equal (`L21751`, `jne L21752`) and the count at `[[edx+0x9b4]+0xc]` is above zero (`L21753`,
  `jle L21754`); it then ORs 8 into `campaign+0x3dc` (`L21755`, stored at `L06457`), appends
  `campaign+0x10c` to the root (`L21756`), stores the slot index at the modal's `+0x68`, calls the modal's slot
  `+0x80` (`L21757`) and then the root's slot `+0x34` (`L21758`): the whole tree, map view, column and the modal
  last, is painted and presented once (`MENU-239`). There is no lock, no remap and no whole-screen present in the
  opener; the modal's slot `+0x80` (`L21757`) and its paint slot were not read.
  Then the cursor setter with `[L01211]` (`L21759`), `R0367` when `[L00210]` is set, and `campaign+0x41c`
  cleared. Bit 3 halts the pacer as for the other panels.

**Confidence.** High for the order in `R0361` and in `R1243` (whole routines) and for the halt of the idle
pacer arms (older High claims). Medium that nothing else repaints beneath a panel: four `push 0x402` sites of
`MENU-208` are in routines not read, the root's slot `+0x34` is not halted, no panel class's 0x462 or pointer
handling was read, and the Drop Gold modal's own slot `+0x80` and paint slot (not read) may darken the screen.

**Unknown.** Settle with the EN original: record two frames one second apart under the Esc menu and under the Drop
Gold modal and compare them with each other and with the frame before the panel opened.

**Amends.** `DLG-STOP-012` ("bit 3 for every panel it is handed": the `+0x3a8` panel gets `0x8000`; already stated
by `MENU-STOP-015` and `DLG-MODAL-017`). **Extends.** `DLG-DIM-013`, `AI-CURSOR-221`, `DLG-DRAW-015`, `MENU-080`,
`MENU-208`, `MENU-STOP-015`.

### MENU-243

Population: the frame route of `MENU-236`, `MENU-237` and `MENU-238`, the lists of `MENU-239`, the panel show of
`MENU-242`. Older claims used: `MENU-COMBAT-017`, `TOWN-086`, `MENU-ESC-010`, `DLG-PANEL-035`, `MENU-137`, `MENU-081`,
`AI-CURSOR-219`, `SESS-COMPOSE-057`, `MENU-208`, `MENU-STOP-015`.

- The interface panels are the right column (`MENU-COMBAT-017`): minimap (W-160,0)-(W,158) on top, then command
  panel, character panel and filler; on the route read there is no panel bar along the top edge (Medium). On that
  route the column's children are the last widgets the frame paints (`MENU-237`), and the root and column paint
  nothing of their own (`MENU-239`).
- Over the column, in order: a shown panel's whole-screen darkening, then that panel where it overlaps the column,
  then the cursor (`MENU-242`, `AI-CURSOR-219`). At 640x480 the event-text panel, 488x232 at (76,124)
  (`DLG-PANEL-035`), reaches x 564 and covers part of the command and character panels; the Esc menus end at x 440
  (`MENU-ESC-010`, `AI-CURSOR-221`) and do not reach the column at x 480 (at 640x480 only).
- Along the top edge of the map view, in paint order: message lines from (8,8), the F12 box at (map width - 120, 0)
  (`MENU-081`), the tip popup at (10,20)-(370,188) (`MENU-137`), then the map view's present, the cursor last.
- Negative scope: the paint calls on the route read (the frame routine's tail, the column children's 0x402 arms, the
  panel show) and the entry lists. Not covered: the clip rectangle of the map view's child walk (`[ebp-0x30]`, not
  read), the rectangles of the inventory grid, spellbook, chat entry and tip popup, the present call sites `L09624`
  and `L09625` (`SESS-COMPOSE-057`), whose routines were not read, the four `push 0x402` sites of `MENU-208` in
  routines not read, every other child appended to the root and every other caller of the root's slot `+0x34`.

**Confidence.** Medium. The order on the route read and the column's place in it follow the claims above at their
weakest link; the negative covers the route read, not a census of paint calls.

**Unknown.** Settle with the EN original at 640x480 and 1024x768: open the inventory, the spellbook and a tip, then an
event text; record whether any pixel of the column changes other than by the darkening, the panel and the cursor.

**Amends.** None. **Extends.** `AI-CURSOR-220`, `MENU-208`, `MENU-STOP-015`.

## Option hints, the character panel's halves, message 0x419 and the mission-start wait (EXP-0730)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-280 | ROM1 Sound Options hints 23 and 75 go to control ids 2, 4, 5 and 6 (random order, play, stop, music slider); patch.txt 52..54 are hint and caption of Game Options ids 0x1f..0x21 (shadows, dynamic lighting, object animations). | High / Medium | ● active | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |
| MENU-281 | The 16 columns left of the ROM1 character panel are `HumanBackL.bmp` or `TextBackL.bmp` (16x242), chosen by the flag that picks the panel's 160x242 background; the 160x240 figure is copied at (0,2), so it never covers rows 0 and 1. | High | ● active | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |
| MENU-282 | One ROM1 push sends message 0x419, `L14109`, after clearing mask bit 8. The mask there (Medium) is 1 from the in-game Esc menu and the failure panel, 0 from the town Esc menu and the main menu, 1 or 0 from the load key. | High / Medium | ● active | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |
| MENU-283 | In ROM1 only the `-aslfile` line read was found to fill `frame+0x3b4`. With the map file absent a local start logs the error, and the wait loop ends only after 60,000 ms or on WM_QUIT (Medium: no other message arrives). | High / Medium | ● active | [EXP-0730](../experiments/EXP-0730-rom1-client-2/EXP-0730.md) |

### MENU-280

Windows `evidence/nav/r1-rom1/q2-*.txt`, `evidence/nav/r4-rom1/q2-options-builder-3.txt`.

- Sound Options builder `L06329`. The object stored in each stack slot is the one the setter pair is later called on:
  `[ebp-0x1c]` from `L06338` (`L06339`), `[ebp-0x24]` from `R0700` (`L06341`, and again `L06342`), and
  `[ebp-0x44]` from `R1185` (`L06343`). Their ids are 2, 4, 5 and 6.
- Text 23 is set when `[config+0x20]` is 0. Text 75 is set when the candidate list is empty (`L23036` calls
  `R0729`). The test for 75 comes second, so 75 stands when both hold. Each set follows a call that disables the
  control.
- The setter is slot `+0x18`, `L11132`, which assigns the string at `+0x3c`; the getter `L06345` returns it.
- Game Options builder `R1217`. Strings 52, 53 and 54 of `L06351` are the last constructor argument of the controls
  with ids 0x1f, 0x20 and 0x21, bound to the words at `L06416`, `L06417` and `L05659`. `L06338` passes that
  argument to its base `L23037` as the hint. The same strings go to the caption setter `L06358`.
  The ids, texts and bound words are those of `MENU-073`; this read adds that the last constructor argument reaches the base
  as the hint.

**Confidence.** High for the receivers, ids and texts of both dialogs: the stack slots are followed from constructor to
setter. Medium for the English control names, which follow `MENU-073` and `MENU-075`.

**Unknown.** The other receivers of the setter, as in `MENU-068`.

**Amends.** `MENU-068` (its Medium on the four receivers is now High).

### MENU-281

Windows `evidence/nav/r1-rom1/q6-*.txt`; operand census `q6-refs-backs.txt`.

- The map view's painter copies a 16x242 picture to (W - 16, 0xee), W being the map view's width: `[L11832]` when
  `L20656` on the character panel returns nonzero, else `[L11982]` (`L23038..L23039`). The loader stores
  `HumanBackL.bmp` and `TextBackL.bmp` there (`q6-loader.txt`, `TOWN-628`).
- `L20656` returns the panel's word `+0x70`. The panel painter `R0389` uses the same word to choose its background,
  `[L11975]` (`HumanBackR.bmp`) or `[L11976]` (`TextBackR.bmp`), and draws it at the panel's origin. The panel is
  160x242 at (W, 0xee) (`MENU-COMBAT-017`). So the two halves form one 176x242 picture and change together.
- The figure or structure picture is a separate 160x240 surface, `panel+0x74`. The painter copies it to the panel's
  origin plus (0,2) with size 0xa0 by 0xf0 (`L23040..L09795`, `L23041..L09796`). It covers rows 2 to 241. The
  figure leaves rows 0 and 1 to the background and to the 28x38 icon `[L11964]`, drawn at (0,0) when `R0317` returns
  nonzero and mask bit 0 or 1 is set (`L11978..L23042`, `q6-panel-head.txt`). When it returns zero the
  icon is `[L11965]`, 28x37, from row 4.

**Confidence.** High for the pictures, the shared flag, the sizes and the offset.

**Unknown.** Whether the first two rows of the shipped background differ visibly from the figure's first row.

**Amends.** `TOWN-628` (its Unknown on the readers `R0379` and `R0389`).

**Extends.** `MENU-COMBAT-017`.

### MENU-282

Windows `evidence/nav/r2-rom1/q11-*.txt`, `evidence/nav/r4-rom1/q11-*.txt`; value scans `evidence/nav/imm-419.txt`,
`imm-418.txt`.

- The value 0x419 stands at 99 places of the image, aligned or not. Five lie in `.text`; four of them are parts of jump
  or call displacements and one is the push at `L14109`. The others lie in `.rdata`, `.data` and `.rsrc`.
- The push stands in the close handler `R0709`, in the branch for the load panel `frame+0x128` with result 0x445,
  after `and mask, ~8` is stored (`L23043`).
- The panel is built by the arm of message 0x418 and shown by `R0361`, which sets bit 8. The mask at sending is so
  the mask at 0x418, less bit 8:

| Opener of 0x418 | Guard | Mask at 0x419 |
|---|---|---|
| in-game Esc menu, `L23044` | menu opens only at mask 1 (`L06190`) | 1 (Medium) |
| town Esc menu, `L23045` | menu opens only at mask 0 | 0 (Medium) |
| load key arm, `L23046` | phase 2, mask 1 or 0 | 1 or 0 (Medium) |
| failure panel, `L23047` | its close clears bit 8 first (`L23048`) | 1 (Medium) |
| main menu button, `R0820` | the menu posts 0x418, then its own close 0x44c (`L23049`), whose arm clears bit 0x80 | 0 (Medium) |

- The five openers are the message immediates 0x418 that the value scan finds in `.text`: four pushes and the load at
  `L23050`. The remaining hits are field displacements, stack offsets, jump displacements and one allocation size
  (`L23051`).
- `R0361` sets bit 8 for the Esc menus too (`L01476`). That their close clears it again, which leaves the mask they were
  opened at, is part of the Medium.
- The load arm `L06707` tears the mission down at mask 1. After it, or from mask 0, it takes the branch that sends
  0x445 to `frame+0x100` (`MISSION-LOAD-060`).

**Confidence.** High for the single push, the cleared bit and the guards. Medium for every mask at sending: that no other
bit is up is composed from the guards read, not from a census of every mask writer.

**Unknown.** The mask as observed. Run: log `frame+0x3dc` at `L14109` for a load from each of the five openers.

**Amends.** `MISSION-LOAD-060` (its Unknown on the in-game Esc menu).

### MENU-283

Windows `evidence/nav/r2-rom1/q12-*.txt`; censuses `q12-disp-3b4.txt`, `q12-callers-*.txt`.

- Writer. Nine operands carry the displacement `0x3b4` and none is a store. The constructor makes the string empty
  (`L20460`). `R0816` looks for `-aslfile` in the command line. Only when it is found and `frame+0x3ac` is empty
  does it open the named file and read three lines, into `+0x3ac`, `+0x3b0` and `+0x3b4` (`L20461`).
- The strings `default.srv` and `.srv` in the same routine go to the object at `L23052`, not to this field. A normal
  start leaves the field empty.
- Absent map, local start. `R0099` calls `R0512` and drops its result (`L06688`). `R0128` finds the loader
  without a file, logs `Map error : File not found` and returns nonzero. `R0512` returns before it sets the running
  word `server+0x2c`.
- The pass `R0147` returns at once while that word is 0. Message 0x06 is built only in `R0131`, whose one caller
  lies in the command drain behind that pass. So the client's wait loop (`L12825..L12826`) receives nothing.
- The loop keeps its start time and leaves when more than 60,000 ms have passed (`L23053`) or on WM_QUIT. The arm
  `L06739` stores error 0x1005.
- Shipped install. The archive holds a map for each of the 28 campaign numbers (`ALM-LOC-007`, `DLG-MISSION-026`), so no
  shipped mission start meets this case.

**Confidence.** High for the line read and the loop's exits. Medium that no other writer exists: the census sees the
displacement 0x3b4, not a pointer to a neighbouring field. Medium that no other message reaches the client before the
timeout, that a new server object starts with `+0x2c` 0, and for the shipped install, which rests on cited claims.

**Unknown.** What the player sees during the wait. Run: on a scratch copy of the install remove one mission's `.alm`
from `scenario.res`, start that mission and time the screen until it changes; read `L06740`.

**Amends.** `SESSION-121` and `MISSION-121` (which start fills the field; where `default.srv` goes).

**Extends.** `MISSION-069`, `MISSION-068`.

## Client screens, options and dialogs (EXP-0735)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-316 | F12 switched on mid-session shows the last completed sample: the toggle writes only its flag, and the only stores found for the count, elapsed and time fields are the view constructor's and the draw's own sampler (Medium). | High / Medium | ● active (amended) | [EXP-0735](../experiments/EXP-0735-rom1-client-4/) |
| MENU-317 | The music player is built in random mode 1; that start-up never copies the stored SoundRandom to it is Medium. The mode setter's one caller outside the player is the Random Order checkbox. | High / Medium | ● active (amended) | [EXP-0735](../experiments/EXP-0735-rom1-client-4/) |
| MENU-318 | In both exit panels "Exit to Main Menu" posts 0x41e and "Exit to Windows" posts WM_CLOSE 0x10; both end the session through R1283. The settings save opens its key for reading, so Windows NT to 11 stores nothing (Medium). | High / Medium | ● active (amended) | [EXP-0735](../experiments/EXP-0735-rom1-client-4/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-319 | Readers of the four render option dwords by absolute operand: Shadows 1 routine, Lighting 4, Animation 12, Smoothing 8 plus its key arm. That the list is complete is Medium. | High / Medium | ● active | [EXP-0735](../experiments/EXP-0735-rom1-client-4/) |
| MENU-320 | Partial answer: the screen builder uses frame-sized or frame-edge rectangles, 640x480 pages centred by four words, literals in the 160 px column, and a literal Drop Gold box at x 100, y H-200. Other builders are not swept. | High / Unknown | ● active (amended) | [EXP-0735](../experiments/EXP-0735-rom1-client-4/), [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md) |
| MENU-321 | Drop Gold reopens with text "0", the caret and selection of its last use, and focus on the next focusable child (Medium as seen); held gold released on the map is the only other caller of its command sender. | High / Medium | ● active (amended) | [EXP-0735](../experiments/EXP-0735-rom1-client-4/) |
| MENU-322 | The bits of `+0x3dc` are named by routine and child; bit 3 has several setters and bit 8 no sender found (Medium). `inn_ssi.wav` is the credits' track; `tune=N` is a track index, and an N outside the list leaves the current index. | High / Medium | ● active (amended) | [EXP-0735](../experiments/EXP-0735-rom1-client-4/), [EXP-0805](../experiments/EXP-0805-families-a/) |

### MENU-316

Listings `evidence/nav/r1-rom1/q1-*.txt`. View fields: count `+0xc4`, elapsed ms `+0xc8`, last time `+0xcc`, rate `+0xd0`.

- Writers. With the view as base the constructor `R0391` stores 0 in all of them (`L23054..L23055`) and the draw
  `R0379` stores them at `L06473`, `L23056`, `L23057`, `L06475`, `L06285`, `L23058` and `L06287`. The
  F12 arm (`L06277`, `L06278`) writes only `[L06275]`. The view is built once, at start-up.
- Order. The sampler runs before the flag test `L06279`, so it runs with the box hidden. The first box after a toggle
  therefore prints the last completed sample; `0.0` only when no sample has completed yet.
- Residue. A sample is taken when elapsed exceeds 1000 (unsigned, `L23059`); it subtracts 1000 once and clears the
  count. After an interval of T ms without a draw, elapsed holds the residue, and each following draw samples again with
  a count of 1 until the residue is 1000 or less. The printed rate is then `1000 / elapsed`, near 0.

**Confidence.** High for the writers with the view as base, the block order and the arithmetic. Medium for "only": the
displacement census (`q1-fields.txt`) sees neither block copies nor computed addresses.

**Unknown.** Whether a shipped path leaves such an interval. Run: EN original, a mission, F12 on, open and close the
inventory and the Esc panel after 10 s; photograph the box in the first two seconds after each close.

**Extends.** `MENU-083`, `MENU-081`.

**Amended.** `MENU-432` shows a settled rate at once; the age of the sample stays open.

### MENU-317

Listings `evidence/nav/r1-rom1/q3-*.txt`.

- Start-up order in InitInstance: screen builder `R0315` (`L13470`), settings load `R1985` (`L12222`, its only
  caller), then `R2048` (`L13607`), which calls `R0576` (`L23060`) and builds the player `R2108`
  (`L23061` or `L23062`).
- The player constructor stores 1 in mode `+0x20` (`L23063`). `R2048` then stores the player in campaign `+0xc8`
  and reads the music volume `[L22960]`; it does not read `[L03126]`, the stored SoundRandom.
- `R2048` also runs from two arms of the frame's message routine (`L23064`, `L23065`) and builds a new player in
  mode 1, so a clicked choice does not survive that rebuild. No sender was found for either route: `0x435` has none, and
  the other is a step of the child that `0x427` shows (`MENU-322`).
- The displacement census (`r5-rom1/q3-mode.txt`) shows two stores to `+0x20` in the player's code range
  `R2108..L23066`: `L23063` and `L23067` in the setter.
- The setter `R1230` has two direct callers: the Random Order handler (`L14385`) and the row setter
  (`L14386`), which passes the player's own `+0x20`. So a stored 0 is applied only when the checkbox is clicked; until
  then the list is shuffled, whatever the checkbox shows.
- The swaps draw `rand()%n` twice each (`L22860`, `L22861`). Three routines call `srand` (`q3-srand.txt`):
  `R0576` with `timeGetTime`, which runs just before the player is built, `R1716` with `timeGetTime` and
  `R0124` with `time(0)`. The seed of a shuffle is the last of these run on the calling thread (`SESS-083`).

**Confidence.** High for the order, the stores and the two callers. Medium for "never copies": the four references to `L03126` (`q3-config.txt`) are immediates that pass the config
object, and its aliases were not followed everywhere. Medium for the missing senders: the census sees literal ids only.

**Unknown.** The audible first track with SoundRandom stored as 0. Run: EN original, set the checkbox off, quit, check
the registry value, start and read player `+0x20` at the main menu.

**Amends.** `MENU-152`, `VIDEO-093`, `VIDEO-076` (their open point on the stored value at start-up).

**Amended.** `MENU-425` observes mode 1 with the config word 0. No value was stored, so a start with a stored 0 stays
open.

### MENU-318

Listings `evidence/nav/r2-rom1/q7-*.txt`.

- Rows. Five-row panel `R1171`: text 0x2a or 0x2b posts `0x41d` (`L03813`, `L03814`), 0x2c (main menu) posts
  `0x41e` (`L23068`), 0x2d (Windows) posts `0x10` (`L23069`), 0x28 posts `0x446`. Three-row panel `R1172`: 0x2c
  posts `0x41e` (`L23070`), 0x2d posts `0x10` (`L23071`), 0x28 posts `0x446`.
- Main menu. Arm `L07930` calls `R1283`, then posts `0x421`; its arm calls `R0816` when the screen word is 0,
  and that routine calls `R1303` (`L23072`), which destroys the session object `[L00285]`.
- Windows. `WM_CLOSE` reaches `R1322`: `R1283`, screen word 0, then the base close.
- `R1283` runs `R0826` on the session in phase 1 or 2 with a map up, `R1301(1)` when the transport is live
  outside phase 3, and `R1302` (leave the map) when bit 0 of the screen word is set.
- Stored values. Game Options exports on OK only (`MENU-074`); Sound Options acts at once (`MENU-151`). The registry
  save `R1984` has two callers, the application teardown `L12953` and the cutscene entry `L12943`. It opens
  `HKLM\SOFTWARE\1C\Allods` by `RegOpenKeyExA` with access `0x20019`, the mask the load `R1985` uses, and tests
  neither the open nor the writes. That mask is `KEY_READ`; it lacks the set-value right.

**Confidence.** High for the messages, the two routes, the callers and the access mask.

**Amends.** `MENU-ITEM-012` (its clause that both exit rows post `0x41e`); `TOWN-186`, `MENU-135`, `VIDEO-093` (they
take the registry save as effective).

**Amended.** `MENU-426` saw no change of the key in one faulting exit; the run line stays open.
EXP-0810. The save `R1984` opens the key with access 0x20019 (KEY_READ), tests no result and calls the value setter for each value (imports `[L27910]`, `[L10640]`, `[L27911]`). Windows of the NT line refuses a value write through such a handle, for an administrator too; Windows 95 and 98 do not check the right. The same routine serves the exit (`L12953`) and the film start (`L12943`). So no option, connection setting, phone number or film bound outlives the program on Windows NT to 11 (Medium: rule of the system); on 95 and 98 all do.

### MENU-319

Listings `evidence/nav/r2-rom1/q8-*.txt`: every dword operand in `L06416..L23073` and `L04367`.

| Option | Dword | Reading routines (loads) |
|---|---|---|
| Shadows | `L06416` | `R0379` (7) |
| Animation | `L05659` | `R1657` (2), `R0539`, `R1814`, `R1815`, `R1816`, `R1095`, `R0379` (2), `R1794`, `R1840`, `R1405`, `R1406`, `R2160`; the options handler `R1226` also loads it |
| Lighting | `L06417` | `R1657`, `R1095`, `R0379` (2), `R2310` |
| Smoothing | `L04367` | `R0379` (2), `R1795`, `R1794`, `R1840`, `R1843`, `R1844`, `R0552` (2), `R0553` (2); the key arm in `R0819` toggles it |

- Minimap. Its widget is (0,0,160,158) in the right column. The map picture stands inside it at `72 - width/2`,
  `82 - height/2`; the paint loads those terms at `L23074..L23075`, as `MISSION-083` states.
- Thresholds. `R0105` compares health `+0x94` with dword `+0x44` of the record at actor `+0x158` (Wimpy, `L23076`);
  `R0106` compares it with `+0x40` (Withdraw, `L23077`).

**Confidence.** High for the loads listed. Medium that they are all: the census sees absolute operands only, not a
pointer to the option block.

**Unknown.** What each listed routine changes on screen per option; only the loads were read.

**Extends.** `MISSION-083`, `MENU-074`.

### MENU-320

Listings `evidence/nav/r3-rom1/q10-*.txt`. Screen words: W `[L00618]`, H `[L01259]`; centring words
`[L09808..L09811]` = ((W-640)/2, (H-480)/2, W-(W-640)/2, H-(H-480)/2), stored only in `R0341`
(`L23032..L09815`) from W x H of 640x480, 800x600 or 1024x768.

| Child of the screen builder `R0315` | Rectangle |
|---|---|
| root `+0xcc` | 0, 0, W, H |
| map view `+0xd0` | 0, 0, W-160, H |
| right column `+0xd4` | W-160, 0, W, H |
| column widgets `+0xd8`, `+0xdc`, `+0xe0` | literal, column-relative: (0,0,160,158), (0,158,160,238), (0,238,160,480) |
| column filler `+0xe4` | 0, 480, 160, H |
| pack strip `+0xe8`, spellbook strip `+0xec` | 0, B-90, W-160, B with B the map view's bottom |
| pages `+0xf0` `+0xf4` `+0xf8` `+0xfc` `+0x100` `+0x104` `+0x108` `+0x11c` `+0x120` `+0x358` `+0x35c` `+0x360` `+0x3a4` | the four centring words |
| chat entry `+0x124` | 0, 0, W-160, 30 |
| Drop Gold `+0x10c` | origin literal x 100, y H-200; size 296x168 |

- Option dialogs are built elsewhere with literal rectangles, which the base class snaps to its tile grid and centres
  on W and H (`R0707`, `MENU-077`).
- Of the 254 references to `L03339..L23078`, 63 are in the builder.

**Confidence.** High for the table: every argument push of `R0315` was read.

**Unknown.** The question's text is cut in the set; the part present was answered. Its sweep of every shipped rectangle: the children the pages build for themselves and the
literal rectangles of the in-play menus were not traced. Run: EN original with `-1024`, open each page and panel once
and record its corner.

**Extends.** `MENU-081`, `MENU-077`, `TOWN-086`, `TOWN-091`.

**Amended.** `MENU-433` gives the corner of Drop Gold only; the other pages stay open.

**Amended.** Picture of the EN original at 1024x768: the document page fills x 192 to 831 and y 144 to 623, the 640x480
rectangle of the four centring words.

### MENU-321

Listings `evidence/nav/r3-rom1/q11-*.txt`. One dialog object, built at start-up (`L23079`, `L23080`).

- Strings (`dialogs.txt`, 0-based): labels 48 "How much gold do" and 49 "you want to drop ?"; button hints 46 "Drop
  money" and 47 "Cancel drop"; button captions 0 and 1. The text on opening is the constant "0".
- Caret and selection. The open `R1262` sets only the edit's string (`R1263`). No store of the edit's `+0x68`,
  `+0x6c` or `+0x70` lies on the open route, so all three keep the values of the last use. First open: caret 0, before
  the "0", so typing 500 gives "5000". Later: a caret past the end inserts at the end, because the string slices clamp
  (`R1777`, `R1257`), and Backspace only steps the caret back until it stands inside the text.
- Focus. The close `R1228` leaves the dialog's own focus pointer `+0x38` set. The next open runs `R0787(1,0)`,
  which starts at that child and takes the next one with flags 1 and 2, in the order edit, action, cancel. After an
  Enter typed in the edit the reopened dialog has focus on the action button; after a click on the action button, on
  Cancel. A mouse move over the edit or a button moves the focus there (`L23081`, `L23082`).
- Purse routes. Command 0x23 is sent by `R0112`, with two callers: the dialog's action (`L08004`) and the map
  view's release arm `R0239` (`L23083`) when the held item is gold. Gold is taken in hand by a drag of the pack's
  gold cell (`L22586`, `R1271`): at most 1000, or the whole purse with Shift, subtracted from the client purse at once
  (`L23084`). A drop back on the pack adds it again (`R0242`).
- Cell. The dialog sends the cell of `[view+0x3f54]`, the player's own drawable (`L23085..L23086`), whatever unit is
  selected. The map release needs exactly one selected object and sends the cell of the primary `[view+0x138]`
  (`L23087..L23088`), except when the pointer is over a unit with mask 0x1 of `+0x18c` within 2 cells of the primary
  on both axes: then it sends that unit's cell (`L23089..L23090`). It never sends the clicked ground cell.

**Confidence.** High for the strings, the stores and the two senders. Medium for the reopened focus as the player sees
it: it is composed from the read bodies, and a mouse move changes it.

**Unknown.** The displayed state. Run: EN original, a purse above 0, double-click the gold, type 500, Enter; repeat
without moving the mouse, and record text, caret and which control answers a digit and Enter.

**Amends.** `MENU-088` (first eligible child on a reopen), `MENU-090` (its Unknown on caret and selection), `ITEM-315`
(its Unknown on the cell a gold drag sends), `ITEM-311` (its "clicked cell" for a gold drop).

**Amended.** `MENU-433` observes text 0 and the first caret as stated. Against the headline, a digit typed after a
reopening by Enter reached the edit; which child had the focus was not read.

**Amended.** By `MENU-438`: the primary of a map release can be a raised Ghost on blocked ground, by key sequences read statically and not seen; then the gold is lost (Medium).

### MENU-322

Listings `evidence/nav/r4-rom1/q12-*.txt`, `r5-rom1/q12-*.txt`; frame messages through the table at `L12998`, `L12997`.

| Bit of `+0x3dc` | Routine | Child | Entered from |
|---|---|---|---|
| 0 | `R1149` | map view | map start `R0099` |
| 1 | `R1315`, `R2034` | `+0xf0` shop | `0x42a`, town button |
| 2 | `R1318` | `+0xfc` inn | `0x42b`, town button |
| 3, 15 | `R0361` | the modal passed in | 19 direct calls; bit 3 also by `R1243` (Drop Gold, `L06457`) and, without a child, by the arms `L14384` (`0x436`, set `L11956`, cleared `L03317`) and `L23091` (`0x443`) |
| 4 | `R1317` | `+0xf4` world map | `0x42d`; end of a mission |
| 5 | `R1319` | `+0x104` school | `0x42c`, town button |
| 6 | `L08084` | `+0x11c` credits | `0x428` |
| 7 | `R0816` | `+0xf8` main menu | `0x421` |
| 8 | `L12044` | `+0x120` timed sequence | `0x427`; no sender found |
| 9 | `R1321` | `+0x358` statistics page | accept of page `+0x360` |
| 10 | `R1316` | `+0x35c` character list | `0x426`; Back from `+0x360`; Cancel of `+0x33c` |
| 11 | `R0909` | `+0x360` hero creation | `0x425`; accept of page `+0x35c` |
| 12 | `L06738` | `+0x108` hall of fame | `0x429` |
| 13 | `R2036`, `R1658`, `R2035` | logos and films | start-up; before a campaign, after a mission |
| 14 | `R1165` | `+0x3a4` documents | `0x463` |
| none | `R1320` | `+0x100` town | `0x42e` |

- The close routine `R0709` clears each bit when its child closes.
- `inn_ssi.wav` has one use, in `L08084`. The child it shows loads `Nival.bmp`, `Buka.bmp` and `credits.txt`
  (`R1551`). `0x428` is posted by main-menu button 4 and by the mission-end arm (`L23092`) when campaign `+0x664`
  is nonzero and `+0x660` is a multiple of 10. The credits close to the hall of fame when `+0x664` is nonzero, else
  to the main menu (`L09345..L23093`).
- `tune=N`. The page routine `R0711` passes a value of 0 or more to `R2331` on the player: fixed-source mode on,
  a 2000 / 8000 fade request, N in `+0x1c`. At the next track `R1233` hands N to `R1232`, which looks for N in
  the bank's rebuilt order list, stores its place in `+0x58` and starts there. `R1233` sets the mode word `+0x18` again
  (`L23094`), so the choice repeats at each later change. No test against the bank's size stands on this route: when no
  entry equals N the loop ends without a store to `+0x58` (`L23095`).

**Confidence.** High for the routines, children, callers and the credits. Medium for the page names of `+0x35c`, `+0x108`
and `+0x360`, which other claims give, and for the missing sender of `0x427`: the census sees literal ids only.

**Unknown.** An N not in the order list leaves player `+0x58` as it is, and the track at that index of the rebuilt order
plays; which track that is depends on the shuffle. The mode word `+0x18` is set again, so the choice repeats. No shipped
text uses the tag (`VIDEO-MUSIC-009`).

**Amends.** `TOWN-373` (its Unknown bits 3, 8, 10, 12, 14, 15), `VIDEO-076` and `MISSION-174` (their
"second inn").

**Amended.** EXP-0805 adds the following ROM1 entry points. Two slots read +0x3dc through the result of slot +0x7c on the object from 573196. The first uses exact equality, the second tests mask 8.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27085 | If +0xd8 is zero and +0x3dc equals 1, send 0x405 via +0x48. Clear +0xd8, query +0x20(8), call +0x24(0) on success, return 1 | 0 | 597088+0x64 |
| L27086 | Return 0 for +0x3dc bit 3 set, else 1 | 0 | 597088+0x74 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The equality check uses the entire dword. The second slot isolates one bit and reverses the result. The validity of the returned object at runtime remains open.

## Runs of the original: town rooms, menu, mission 10 to its win (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-424 | EN run: while an axe is held in the shop for 3 s, cursor frame count `L23000` is 1 and frame `L23001` is 0 in four reads. The held axe did not animate. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |
| MENU-425 | EN run, no SoundRandom in the registry: at the main menu the music player has mode `+0x20` 1 while config word `L03126` is 0 and the checkbox is empty. Stop calls the fade with 2000 and 8000; the player stops 0.68 and 0.74 s later. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |
| MENU-426 | EN run under the debugger, plain user, Windows 11: after a music volume change and Exit to Windows the settings key held its two old values. The process ended by an access violation of unread cause; whether the save ran is unread. | Medium | ✔ promoted (amended) | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-427 | EN run: Escape in the Hall of Fame opened from the main menu left the page on screen, in pictures 10 s after a first press and 2 s after a second; its Ok button returned to the main menu. | Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |
| MENU-428 | EN run: a double click on New Game starts one game. The main menu release `R0820` is entered once, the start arm `L20532` once; the second release does not reach the closed menu. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |
| MENU-429 | EN run: under one breakpoint on `R1474` the character page was painted 2610 times a second with the pointer still and about 2400 with it moving. This is a lower bound; the rate without a breakpoint is unread. | Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |
| MENU-430 | EN run: Escape in the mission Game Options closes the panel and shows the map; the mission menu does not come back. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |
| MENU-431 | EN run: a pacer pass `L02626` came every 125 ms at speed position 0, 62 to 63 ms at 4 and 31 to 32 ms at 8 (medians under a breakpoint). A few passes came 1 to 12 ms after the last, then a gap of up to double length. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### MENU-424

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 2, an axe lifted from the pack and held still over the table:
four reads, one second apart.

**Confidence.** High for this item. Medium for other items.

**Amends.** `MENU-344`.

### MENU-425

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 2, no stored sound settings on this machine. Table
`evidence/derived/fade.tsv`.

- Main menu: config word `L03126` is 0, player `+0x20` is 1. In the town the Random Order box is empty with the same
  two values.
- Stop: `L06448(2000, 8000)` is entered; `+0x14` 1, `+0x60` 2000, `+0x64` 8000. The stop `R1233` follows after
  0.684 s and, in a second trial, 0.735 s. The music volume `[L22960]` was -700 in the first and -1244 in the
  second.

**Confidence.** High for the words, which the listings give. Medium for the times: two trials.

**Unknown.** A start with a stored SoundRandom of 0. The first audible track.

**Amends.** `MENU-317`, `MENU-345`.

### MENU-426

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 2. The volume word `L22960` went from -700 to -1244 by two
clicks.

- `HKLM\SOFTWARE\WOW6432Node\1C\Allods` held CD and INSTALLDIR before the run and after it, nothing else. The user's
  VirtualStore had no entry for the key. Both listings were read by hand; the raw files of the launch do not hold them.
- After the click on Exit to Windows the display mode returned. 0.8 s after the button release came an access violation at
  address 0, on another thread than the log's first; the process ended with code 0xc0000005. No stack and no module
  were recorded.
- The process ran under the harness's debugger with a redirected installation path and with a `ddraw.dll` in its
  directory that names itself "aqrit's ddraw helper".
- No probe stood on the registry save `R1984`. So the unchanged key does not test the read-only access of
  `MENU-318`.
- `MENU-ROUTE-166` records an exit fault of the same code under the debugger, at another address.

**Confidence.** Medium: one exit, one account.

**Unknown.** The module and stack of the fault.

**Amends.** `MENU-318`. **Extends.** `MENU-ROUTE-166`.

**Amended.** EXP-0810. The two old values need no fault: the save cannot write through a key opened for reading (`MENU-318`). An administrator gets the same.

### MENU-427

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3: two presses of Escape, a picture 10 s after
the first and 2 s after the second. The second
press came after the pointer had moved over the page. The click on Ok showed the main menu.

**Confidence.** Medium: one opening, no message log.

**Unknown.** The hall shown at the end of the campaign.

### MENU-428

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3: two clicks 0.23 s apart. `R0820` was entered once and
`L20532` once; the opening film played. A second double click in the same process also entered `L20532` once.

**Confidence.** High for the counts. Medium for faster clicks.

**Amends.** `MENU-340`.

### MENU-429

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3: 26100 entries in 10.0 s with the pointer still; 5179 in 2.16
s with five moves. A breakpoint stop costs time, so the rate without one is higher.

**Confidence.** Medium: one machine, a lower bound.

**Amends.** `MENU-342`.

### MENU-430

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3, mission 10: Escape, Game Options, Escape, a picture 1.2 s
later.

**Confidence.** High: the listing gives the route and the picture agrees.

**Amends.** `MENU-368`.

### MENU-431

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 3, mission 10, one hero at rest. Table
`evidence/derived/pacer.tsv`.

- Counts: 121 passes in 15 s at position 0, 161 in 10 s at 4, 483 in 15 s at 8. The slider's arrows step one position
  a click; the mission starts at 4.
- About once in 15 to 20 passes one pass follows the last by 1 to 6 ms, once 12 ms, and the next comes after a double
  gap. Its cause was not read.

**Confidence.** High for the three medians. Medium for the other positions.

**Unknown.** Positions 1 to 3 and 5 to 7.

**Extends.** `SESS-PACE-018`.

## Runs of the original: saves, loads and a second campaign (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-432 | EN run: F12 pressed after 10 s in a mission shows a settled rate, 597.4 fps, in the first picture after the key. The text stays while the mission menu opens and closes. | Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### MENU-432

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 4, map 141 with four heroes from a save the original wrote,
speed position 0. Mission 10 for F12 after 10 s; launch 3 for the menu: 614.8 before it, 552.4 after it.

- With the load dialog open the text read 152.0 fps.
- The sampler's words were not read, so the picture does not tell an old sample from a new one.

**Confidence.** Medium: two launches.

**Unknown.** The age of the first shown sample.

**Amends.** `MENU-316`.

## Runs of the original: hired men, the Drop Gold and document panels (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-433 | EN run: Drop Gold stands at x 100, y H-200 and opens with the text 0. At its first use typing 500 gave 5000. Reopened after an Enter, pointer still, it took a typed 7 as 07, against the focus in `MENU-321`; Enter dropped 7. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |
| MENU-434 | EN run: in the document panel Escape, Page Up, Up and Down do nothing and Enter closes it. The forward arrow shows the next document; the backward arrow at the first page of that one returns to the document before it. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### MENU-433

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 6, mission 31 from a town save the original wrote, two heroes
and three hired clubmen. Pictures of the panel and of the purse line. Opened by two clicks on the pack's gold cell.

- First use, purse 4580: `0`; after the keys 5, 0, 0 the field reads 5000, the caret before the last 0. Enter closes
  the panel and the pack shows 0 gold.
- The server had kept the money: after 3000 more by the typed `#create` the pack shows 7580. So an amount above the
  purse empties the shown purse only.
- Reopened: text 0. Backspace, 7, Enter: the purse goes from 7580 to 7573.
- Reopened again without a pointer move: a typed 7 stands after the 0. Enter drops 7, purse 7566. So a digit reaches
  the edit although the last panel was closed by Enter.

**Confidence.** High for the pictures and amounts. Medium for the focus: which child has it was not read.

**Amends.** `MENU-321`: against its headline, the reopened panel took a digit in the edit. **Extends.** `MENU-320`.

### MENU-434

EN `rom.exe`, 1024x768, run by `tools/origrun`; launch 6, mission 31 from a town save the original wrote, two heroes
and three hired clubmen. Panel opened by two clicks on the document item of the pack; two documents at least.

- After the four keys the picture is the one before them.
- Page Down was not pressed. The backward step inside a document of several pages was not tried.

**Confidence.** High for the five keys. Medium for the arrows in other documents.

**Amends.** `MENU-346`.

## EXP-0745: success panel after LOAD, Sound Options, mission menu phases, Drop Gold text

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-388 | A resumed mission also clears the Player's sent mark, and the win counter is saved. So after a LOAD at counter 1 with a living hero the server sends the success message again (Medium). No stored Continue bit was found. | High / Medium | ● active (amended) | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |
| MENU-389 | Sound Options is 488 by 360, centred, children at fixed offsets; its list ends on a whole row. The settings object lives as long as the process. A missing picture ends the program; a missing `dialogs.txt` throws at start-up. | High / Medium | ● active | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |
| MENU-390 | Behind an open mission menu the idle routine holds the game steps only in phase 2; in phases 0 and 1 they go on (Medium in play), 16 steps in no fewer than 16 intervals. Reach, slider and times are those of `MENU-376` and `MISSION-183`. | High / Medium | ● active | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |
| MENU-391 | Drop Gold copies its text literally and scans it with `%f`: digits, point, exponent; a comma, `%` or letter ends the number. Text without digits converts an older stack value (Unknown). At 2^31 and above the low 32 bits are used. | High / Medium / Unknown | ● active (amended) | [EXP-0745](../experiments/EXP-0745-rom1-client-7/) |

### MENU-388

Windows and tables `evidence/nav/r1-rom1/q1-*.txt`.

- Reporter. `R0132` (one caller, `L23778`) sends `0xb5` through `R0623` (`L23779`) and stores Player `+0x3c` = 1
  (`L08287`) when the session counter `+0xb3ac` is 1 and Player `+0x3c` is not 1. It also needs Player `+0x3d` nonzero
  and `+0x28` zero, a hero in Player `+0x34` whose byte `+0x13c` is 0 (`L23780`..`L23781`), and a lose counter
  `+0xb3b4` other than 1, because that branch comes first (`L08292`..`L07924`).
- Entry. `R0131` stores Player `+0x3c` = 0 (`L07357`) after its exit for a player without a hero and before any test
  of the resume argument; that argument is tested later, for the placement (`L16793`). `+0x3d` = 1 follows
  (`L07359`). A resumed mission takes this route: `R1284` calls `R0099` with 1 (`L06711`), which sends opcode 4
  (`L03843`), and the server arm `L06671` calls the entry.
- The counter survives. The session's archive routine `R0270` stores `+0xb3ac` (`L23782`) and loads it
  (`L23783`). The displacement census has one clear, in the constructor helper `R1289`.
- So the loaded `+0x3c` = 1 is overwritten with 0, and a report under the conditions above sends again.
- Client. Arm `L23784` posts `0x430`. The main window arm `L16599` posts `0x41d` at once when campaign `+0x664` is
  nonzero and `+0x660` is a multiple of 10, and no panel is built; else it builds the panel `R2335` and adds it
  through `R0361`. Both ways end with campaign `+0x3bc` = 1.
- End Quest. `+0x3bc` is cleared on entry (`L06704`, `L06705`), so Victory is disabled only until the repeated
  `0x430`.
- A counter of 2 or more sends nothing; two win actions in one trigger pass give that (`MISSION-LATCH-014`). The census
  also finds increments of `+0xb3ac` at `L23785` and `L13162`; no direct call and no stored address of `L20458`,
  `L13162` or `L23786` was found (`evidence/nav/r4-rom1/q1-*.txt`).

**Confidence.** High for the stores, the tests, the archive pair and the arm. Medium for the course
after LOAD, which is composed from bodies: the order of the posted `0x430` against the clear of `+0x3bc` was not observed,
and an indirect write of the counter is not excluded.

**Unknown.** The run: EN original, win a mission, press Continue, save, load that save, and watch for the panel in the
first second.

**Amends.** `MISSION-VICTORY-034` (the loaded value does not stand), `MISSION-LATCH-014` (its list of writers).
**Extends.** `MISSION-VICTORY-036`, `SAV-1825`, which states the cleared mark and the repeated message. New here are the
resumed route by opcode 4, the archive pair of the counter and the branch of the panel.

**Amended.** `SESS-307` answers the run line.

### MENU-389

Windows and tables `evidence/nav/r2-rom1/q4-*.txt`.

- Frame. The arm `L23787` passes the rectangle (100,30)-(640,450). The snap `R0707` makes the width
  `((w-8)/96)*96+8` and the height `((h-104)/64)*64+104`, 488 by 360, and centres it on the screen words `[L00618]` and
  `[L01259]`: (76,60) at 640 by 480. It runs before the children exist and moves none.
- Children. The builder `L06329` passes dialog-relative rectangles with W = 488. They are the ones `MENU-075` lists. The
  control base `R0773` stores them and the append `R0385` changes no rectangle.
- List. The constructor `R0762` takes the row height as the font's height plus 4 and sets the bottom to
  `top + rows*rowHeight + 2`, rows being `90/rowHeight`. With the font1 height 15 (`FAME-030`) that is 4 rows of 19 and
  the list is (40,80)-(424,158), not down to 170.
- Scrollbar. `R1185` gets the list's right edge, its top, the right edge plus 24 and its snapped bottom:
  (424,80)-(448,158).
- Text. `dialogs.txt` is loaded once at start-up (`L23788`). The loader `R0661` does not test the open `R0535`;
  for a missing file the read `R0533` throws file error 6. The getter `R0668` reads an index with no bound test, so
  a file with too few lines gives a neighbouring table entry.
- Pictures. The panel art `lm.256` is loaded once at start-up (`L23789`). The loader `R0753` tests the open: on a
  miss it shows `FATAL ERROR: can't load` with the name and calls the abort `R0754`.
- Settings object. `L03126` is static. `L23790` runs its constructor before the program starts, `R1985` loads the
  stored values once (`L12222`), the dialog keeps its address, and the save routine `R1984` is called at the
  teardown (`L12953`) and before a cutscene (`L12943`). That routine opens the key with access 0x20019, read access;
  that the values reach the registry is not shown here. Opening or closing the dialog neither makes nor frees it. The
  `-nomusic` switch and one start-up arm clear `+0x20` (`L23791`, `L12954`).

**Confidence.** High for the operands, the two failure routes and the lifetime. Medium for the 4 rows and the bottom 158,
which take the font height from `FAME-030`.

**Unknown.** Where the exception of a missing `dialogs.txt` is caught and what Windows shows.

**Amends.** `MENU-075` (the drawn list bottom and the scrollbar rectangle). **Extends.** `MENU-077`, `VIDEO-077`,
`VIDEO-093`.

### MENU-390

Windows and tables `evidence/nav/r3-rom1/q9-*.txt`.

- The game goes on. The idle selector tests the modal bits `0x4008` of the state word only in phase 2
  (`L03332`..`L03334`), so in phases 0 and 1 the steps continue behind the menu. `MENU-272` reads the same gate for
  the documents panel.
- The pacer `R0454` runs only with `+0x40c` = 0; otherwise `R0260` runs (`L23792`..`L23209`). A session with
  `+0x6b8` = 0 uses `R0640`, which does not read the interval: the slider value does not pace it.
- 16 paced steps take no fewer than 16 intervals: step 0 stores the current time as its base (`L02632`..`L03369`), so
  lateness up to step 0 is not made up.
- That phases 0 and 1 reach the menu and Game Options, the disabled speed slider, the two keys and the time of each speed
  position are read in `MENU-376` and `MISSION-183`; the windows here agree.

**Confidence.** High for the tests. Medium in play: the route is composed, and the meaning of the phases is that of
`MENU-256`.

**Unknown.** Measured times, with the run of `MENU-376`. The run for the menu: EN original, a hosted map, open the mission
menu while a unit walks and watch whether it goes on.

**Amends.** `MENU-148`. **Extends.** `MENU-376`, `MISSION-183`.

### MENU-391

Windows and tables `evidence/nav/r3-rom1/q12-*.txt`; replay of the original scan and conversion instructions
`evidence/replay/gold-text.tsv` (`replay.py`, control word 0x27f, synthetic).

- Copy. The getter `R1268` calls `R1604`, a string copy with no format. So `%` in the text has no special meaning.
- Scan. `R1269` calls `R1270` with `%f` and does not test its result. The scanner takes a sign, digits, one point,
  digits and an exponent written with `e` or `E`. The number passes through a 32-bit float, which is why large numbers
  change. Its decimal point is the byte `[L23793]`, `.` in the image; the one
  store of it is in the runtime's locale routine, and no game call to it was found (Medium).

| Text | Amount |
|---|---|
| `500`, ` 500`, `0500`, `500%`; `5abc` | 500; 5 |
| `1.9`; `1,5`; `.5`; `0x10` | 1; 1; 0; 0 |
| `1e3`, `1E3`, `1e+3`; `1e-3`; `1e` | 1000; 0; 1 |
| `-5` | -5 |
| `16777217` | 16777216 |
| `2147483647`, `2147483648` | -2147483648 |
| `3000000000`; `4294967296`; `5000000000` | -1294967296; 0; 705032704 |
| `1e19`, `1e39`, `1e400` | 0 |
| empty, blank, `abc`, `%`, `%d`, `-`, `.`, `inf`, `nan` | an older stack value, converted |

- No digits. The scanner stores nothing, and the local `[ebp-8]` was not set before. What it holds depends on earlier
  calls on the stack: Unknown.
- Use of the amount. `R1271` subtracts it from the purse entry with 32-bit wrap. A signed remainder above 0 leaves the
  amount unchanged; else the whole purse is taken. So an amount above the purse, and also -2147483648, take all of it. The
  dialog then subtracts the taken amount from the client purse and sends command 0x23. The server refuses an amount of 0
  or below and one above its own purse (`L23794`..`L23795`). So a small negative amount raises the client's shown
  purse and drops nothing on the server (Medium: composed).

**Confidence.** High for the copy, the missing test, the conversion table as instruction results and the two purse tests.
Medium for the decimal point staying `.` and for the effect of a negative amount, which is composed from two bodies.

**Unknown.** The amount after a text without digits. The run: EN original, purse above 0, clear the edit, press the
action, and read the dropped sack and the purse; repeat after a drop of 7.

**Amends.** `MENU-092`. **Extends.** `MENU-093`.

**Amended.** By `MENU-437`: after a text without digits and Enter the converted word is 0, the top of the root view, so nothing drops (Medium: it rests on the system's `PtInRect`). The action button was not read.

## Rate of the held-button poll (EXP-0753)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-412 | ROM1 cursor poll `R0370` has no rate of its own: 260 direct call sites run it. It posts the held-button repeat when more than 150 ms passed since the last mouse message, then more than 66 ms after each repeat. | High / Unknown | ✔ promoted | [EXP-0753](../experiments/EXP-0753-both-misc-1/) |

### MENU-412

Windows `r2-rom1/q8-cursor-poll.txt`, `q8-cursor-callers.txt`; import `r4-rom1/q8-post.txt`.

- The poll returns at once while the surface lock depth is nonzero. It reads `timeGetTime` on each call.
- It posts message 0x400 with `wParam` 1 when the left-button word `[L12191]` is set and the elapsed time since `+0x34` is greater
  than `+0x38`. The word `+0x38` is 150 after a mouse message (`R2192`, `r6-rom1/q8-press-timer.txt`; `MENU-143`)
  and 66 after a repeat.
- The callers are the idle arms of the frame, loaders and paint routines. A long loader or paint without a call delays the repeat.

So 66 ms is a lower bound of the period and the call rate of the screen decides the rest.

**Confidence.** High for the test and the two values; the caller count covers rel32 calls only.

**Unknown.** The delivered rate on a character screen. Run: EN original, character creation, hold a statistic button for 10 seconds
and count the steps.

**Extends.** `MENU-143`, `VIDEO-SFX-059`.

## EXP-0757: the 31st speech latch and the gold drop

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-436 | ROM1 school: the 31st speech latch lies one dword past the size the school object asks for; no store that sets it was found (Medium). It read 0 and the speech was skipped in three EN starts under a debugger; a normal start was not read. | High / Medium / Unknown | ● active (amended) | [EXP-0757](../experiments/EXP-0757-rom1-client-9/EXP-0757.md), [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md) |
| MENU-437 | ROM1 Drop Gold with the 0 deleted and Enter pressed: the converted stack word is 0, the top of the root view, so the request is 0 and nothing drops. It rests on the system rectangle test writing at most two dwords there (Medium). | High / Medium | ● active | [EXP-0757](../experiments/EXP-0757-rom1-client-9/EXP-0757.md) |
| MENU-438 | ROM1, by static reading only, not seen in play: one way was found to send a gold drop for blocked ground. A raised Ghost, first in the map walk, becomes the sole selected unit while gold is in hand (Medium). | High / Medium | ● active (amended) | [EXP-0757](../experiments/EXP-0757-rom1-client-9/EXP-0757.md), [EXP-0758](../experiments/EXP-0758-rom1-runs-3/EXP-0758.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### MENU-436

Windows `evidence/nav/r1-rom1/q4-*.txt`; census `q4-disp.txt` (20 operands with displacement `0x3e4`, none in the school code).

- Which latch. The handler addresses `school+0x36c + 24*(skill-1) + 8*tier + 4*(class bit 2)` (`L24113..L24114`). The 31st is
  skill 5, mage, tier 2 (skill above 50): `school+0x3e4`, the key `npc34s5l3`.
- Size. The builder asks for `0x3e4` bytes (`L24115`), so the last own dword is `+0x3e0`. The reset `L12282` writes
  `+0x36c..+0x3e0`. The constructor `R2021`, its layout part `R1940` and the
  base constructors `R0759` and `R0773` write nothing above in their own bodies; their small callees were not read
  (`evidence/nav/r2-rom1/q4-ctor-base.txt`).
- Memory. The allocator rounds the size to `0x3f0` (`L24116`), and asks the heap for that size. The dword lies inside the
  request. A request above `[L08240]` = 480 bytes goes to `HeapAlloc` with flags 0 (`L24117..L08241`), which does not
  promise zeros. Only the first content is open.
- Writer. The handler `R1548` reads the dword (`L24118`). Nonzero: it plays the speech and stores 0 (`L12283`). Zero: it
  goes to `L14368` without speech. The object is built once per process, and neither a new game nor a LOAD resets this
  dword.
- Result. With a zero left by the heap the mage's master speech of the fifth skill is never heard. With anything else it is
  heard once per process, and after that in no campaign.

**Confidence.** High for the address, the size, the reset and the handler. Medium that nothing else writes the dword:
the census sees the displacement `0x3e4` only, and the handler's own store is indexed and outside it; bulk writes were not
swept.

**Unknown.** The value. The run: EN original, a mage with skill 5 above 50 and money for one step; read the dword at
`[[main window+0x104]+0x3e4]` before the first training step; train skill 5 and listen for `npc34s5l3`; read the dword again;
repeat in three starts of the program.

**Amends.** `TOWN-544`: the initialization of `+0x3e4`. **Extends.** `TOWN-702`, `TOWN-730`.

**Amended.** Runs of the EN original, table `latch.tsv`. In three starts without the debug heap the dword read 0 at the
main menu, before any campaign. In each of them one paid lesson of the fifth skill by a mage at 52 passed `L24118` and
did not enter the speech arm `L24139`; the dword stayed 0. In a fourth start, whose heap the debugger had filled, the
dword read 0xbaadf00d four times before the lesson, the arm was entered and the dword read 0 after it. So the heap's
content decides. A player's start without a debugger was not read; that it gives 0 too is Medium. No sound was recorded.

### MENU-437

Windows `evidence/nav/r1-rom1/q7-*.txt`; emulated route `evidence/slot.tsv` (`slot.py`).

- Route. Enter in the dialog posts message `0x445` (`L24119`, `R1990`). The frame passes it to the root view (`L03627`),
  the root's child walk `R0642` offers it to each child, and the dialog's `R0716` calls the action `R1269`. The action
  scans an empty text, so its local `[ebp-8]` keeps the last older write at that stack address.
- The write. For each child the walk first computes the child's screen rectangle (`R1224`). The helper `R1212` pushes the
  parent's rectangle top (`L24120`) onto exactly that address. The parent is the root view, built with left 0 and top 0
  (`L24121..L06470`).
- After it only the rectangle test `PtInRect` (`L11248`) could write deeper. The emulated route gives:

  | Dwords `PtInRect` writes below its return address | Local | Amount |
  |---|---|---|
  | 0, 1, 2 | 0, written by `L24120` | 0 |
  | 3 | the third dword | 0 for a pointer below `0x3f800000` |

  The 32-bit `user32.dll` of Windows 11 (SHA-256 `0fe581f31a0dbf84cea60e796aeda5a74c35b8b4ad97f4238e41e772c12102ed`) writes one.
- So the amount is 0. The client takes 0 gold and sends the command with 0; the server refuses 0 (`L23794..L23795`). No gold
  drops and the purse stays. An earlier drop of another amount does not change it: the walk writes the word again.
- A value above 0 needs a word from `0x3f800000` up. Only the system routine could leave one.

**Confidence.** High for the route and the program's last write. Medium for the amount on every Windows version: it needs the
body of `PtInRect`, read on one machine, before Amendment 1, with no listing committed.

**Amends.** `MENU-391`: its Unknown on a text without digits, for Enter only. **Extends.** `MENU-092`, `MENU-093`.

### MENU-438

Windows `evidence/nav/r1-rom1/q8-*.txt`. Two senders build command `0x23` (census `q8-callers.txt`, `MENU-321`).

- Dialog. It sends the cell of the player's own hero. A hero stands only on open ground, so the gold is not lost there.
- Release over the map. `R0239` sends the cell of the primary selected object. A figure under the pointer replaces it only
  when it is a composed human within 2 cells, who also stands on open ground. The pointed cell is never sent.
- Who can be primary on blocked ground. The pack gives gold only when the primary is the player's own (`L24122..L22644`). A
  Ghost raised by Control Spirit belongs to the player (`MAGIC-249`). Its mask `0x44` lacks bit 0 (`MOVE-394`), so it may stand on
  Water. Bit 0 is the bit that refuses the sack (`ITEM-311`).
- The guard. `L13346` returns the held gold to the pack when the primary's own flag is cleared (`L24123..L24124`). A plain
  digit key that selects the Ghost's group instead of the hero therefore cancels the hold.
- The gap. The map view handles digit keys with gold in hand (`L09546..L24125`). Shift+digit adds the Ghost and clears
  nothing (`L24126`). The primary is then recomputed as the first flagged object of the map walk (`L24127..L07750`): bucket
  `(id >> 4) mod 17` ascending, newest first in a bucket (`DLG-ORDER-085`). If the Ghost comes first, it is the primary, and the
  plain digit key then clears the hero without the guard. One object is selected, and the release sends the Ghost's cell.
- Population: the two senders, the digit arms and key E (`L24128`, `L24129`; `evidence/nav/r2-rom1/q8-*.txt`). E flags
  every unit of the player (`L24130..L24131`) and so does the work of Shift+N. The other key arms of `R0819`, the
  client's message arms that change a selection, and the removal of the primary while gold is held were not searched for this.
- Server. `L06500` debits the purse (`L23923..L18954`), then accepts a cell within 2 of the player's first actor
  (`L24132`, `L24133`) and calls `R0472`, which loses the gold on bit 0. Farther away the drop goes to the first actor's
  own cell.
- Input: a Ghost alone in digit group N, standing on Water within 2 cells of the hero; hero selected; press on the pack's gold,
  hold the button and move the mouse over that cell; Shift+N or E; N; release over the map.
- No loss on the server: a release with a selection count other than 1 deletes the held gold and sends no command
  (`L24134..L24135`, `L24136..L24137`). The client's purse stays reduced; the server's does not change.

**Confidence.** High for the two senders, the guard, the digit arms, the primary rule and the server test. Medium for the whole
way: it is read statically and not seen, and the Ghost's id decides it.

**Unknown.** Whether a map places a player's own structure or another mover without bit 0 in a digit group.

**Amends.** `MENU-321`: the primary may stand on blocked ground. **Extends.** `ITEM-311`, `ITEM-315`, `UNIT-440`.

**Amended.** Run of the EN original, table `golddrop.tsv`. The release over open ground four cells away sent the cell of
the selected hero, 1000 gold. With his cell made to refuse a sack by a memory write, the server debited the purse and
the gold was gone once (`ITEM-311`); the pack showed 1000 less. The Ghost's own way was not run; whether a Ghost on
Water loses it stays Unknown.

**Amended.** By `MENU-460`: the input line said "press the pack's gold and hold the button". The press takes nothing; the gold comes into
hand with the first mouse move over its cell while the button is held (`L22586`), so that move must precede the key.
EXP-0810. The Ghost's way is read to its end. The plain digit (`R1682`, `L24126`) clears the flags of the others; the guard `L24123` returns the gold only when the primary unit loses its flag. If the Ghost is primary nothing is returned, the count is 1 and the release sends the Ghost's cell; the server debits the purse and `R0472` refuses the sack on bit 0: the gold is lost. The primary unit is the first of the map walk. The hero has id 1, bucket 0 of 17, so the Ghost leads only with an id in bucket 0 (2..15, 272..287 and so on) that an earlier actor or sack has freed. With another id the hero is primary and the second key puts the gold back. High for the routines, Medium in play.

## Runs of the original: graves, a sack of value 0, the damage rectangle and the tips at 800x600 (EXP-0755)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-435 | EN run at 800x600: the seven tips stand where `MENU-370` puts them. The rows and columns in which most pixels change at Close lie 2 to 10 px inside the stated rectangle, for two character pages, mission, town, inn, school and shop. | High / Medium | ✔ promoted | [EXP-0755](../experiments/EXP-0755-rom1-runs-2/EXP-0755.md) |

### MENU-435

EN `rom.exe`, 800x600, run by `tools/origrun`; launch 7. Table `evidence/derived/tips.tsv`: a picture with the tip and
one after Close.

- The table takes the rows and columns with more than 60 percent of the largest count of changed pixels, in the stated
  rectangle and 10 to 15 px around it. They start 2 to 7 px inside the left and top edges and end 6 to 10 px inside the
  right and bottom ones; 9 and 10 px are the right edges of the school and shop tips.
- Pixels elsewhere on the screen change too, by animation and the pointer.
- The Drop Gold panel stands at 100,400 here and at 100,568 at 1024x768: x 100, y H-200.
- All rows of the EN texts are on screen.

**Confidence.** High for the places at 800x600. Medium for 1024x768: town and inn only were measured, in launch 6.

**Unknown.** The RU town tip, whose last two rows should be missing; no RU run was made.

**Amends.** `MENU-370`.

## Mission pack gestures (EXP-0760)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-460 | ROM1 mission pack: a mouse move with the left button held takes the item, not the press; no distance is tested. Release puts it at the cell under the pointer. Release over the Esc menu does nothing: the item stays in hand (Medium). | High / Medium | ✔ promoted (amended) | [EXP-0760](../experiments/EXP-0760-rom1-misc-2/EXP-0760.md), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md), [EXP-0808](../experiments/EXP-0808-gaps-town/) |

### MENU-460

Windows and tables `evidence/nav/r1-rom1/q1-*.txt`, `r2-rom1/q1-*.txt`, `r3-rom1/q1-*.txt`, `r4-rom1/q1-*.txt`, `r5-rom1/q1-*.txt`,
`r7-rom1/q1-*.txt`, `r9-rom1/q1-*.txt`, `r10-rom1/q1-*.txt`. The pack grid is the class with table `L06494`; the held item is
`session+0x3cc`.

Messages. The router `R0390` calls one slot per message (`L24177`..`L24178`, table `L24179`).

| Message | Slot | Pack routine | Effect |
|---|---|---|---|
| `0x201`, press | `+0x54` | `L10015` | scrolls when the point is on an arrow; takes nothing |
| `0x400`, repeat | `+0x50` | `L24180` | calls the press slot again |
| `0x200`, move | `+0x4c` | `L22586` | takes, when bit 0 of the flags is set, the hand is empty and the take does not refuse (`MENU-271`) |
| `0x202`, release | `+0x58` | `L18866` | puts the held item; with an empty hand nothing |
| `0x203`, double click | `+0x5c` | `R1243` | takes one unit and uses it (`UNIT-346`); on the gold element it takes nothing and opens the amount dialog (`L22584`..`L21757`, `SHOP-226`) |

- The move handler reads the cell under the point of that move (`L24181`). It compares no distance and reads no cell of the press.
- The way to it. `L22586` has no direct call and one image dword, `L24182`, slot `+0x4c` of the pack table. The window calls slot `+0x48`
  of the root (`L24183`), which is `R0390` (`L21688`). The map view's `R0333` starts with a call of `R0390` (`L03068`). The pack's
  own slot `R1259` acts on `0x401` only and forwards the rest to `R0390`. None of them compares a distance or a time.
- The press calls `R1751` or `R1752` (`L24184`, `L24185`). Both only shift the visible cells and move the scroll base by 1.
- The take changes the client's state only: its list and, for gold, its purse (`L24186`..`L23084`). A whole item leaves the list; a part
  is a copy and the count falls (`R1271`). No command is sent. The release sends it.
- The main window passes `0x200` on as it comes (`L24187`..`L24183`). The image has 14 pushes of the
  immediate `0x200`, and that one alone sends it as a message. The other 13 were opened: sizes, masks and library arguments
  (`r3-rom1/q1-winproc-b.txt`, `r10-rom1/q1-push-*.txt`).

Release of an item taken from the pack:

| Over | Routine | Result |
|---|---|---|
| a pack cell | `R0242` | in front of the item at the pointed index; an equal item takes the count instead. Command `0x22`, pack to pack |
| the cell it came from | the same | a whole item returns before the item that moved up; a part joins its stack. The command is still sent |
| the left or right margin of the strip | the same | index of the first or of the last visible cell (`L24188`, `L24189`) |
| past the last item | the same | the end, before a last gold element (`SHOP-236`) |
| the map | `R0239` | one object selected: to the ground by `0x22` target 3, gold by `0x23`; any other count: no command, and the client deletes it (`MENU-438`) |
| any point of the character panel | `R0332` | worn or used by its own class, whatever the point (`R0240`). A refusal puts it back at its old index (`L24190`) |
| the book panel | `L09951` | back into the pack at its old index (`L24191`) |
| panels 5 and 6, `(0,0)-(160,158)` and `(0,158)-(160,238)` | `L24192`, `L24193` | the hold is cleared (`R0340`): no insert and no command |
| panel 8, below the character panel | `R1812` | returns 0, and the release slots of the column and of the root are the same routine (`L24194`, `L24195`): the item stays held |

- After a release over panel 5 or 6 the client's pack lacks the item, and the server was told nothing. Message `0x76` builds the pack list
  again (`SHOP-236`), so the item should be back with the next one (Medium). Gold released there leaves the client's purse reduced as
  well: neither release routine adds it back (`MENU-321` for the subtraction). What restores the purse was not read.
- Message `0x76` also ends a hold: when its container code equals the origin code of the held item, the item is deleted and the hold
  cleared before the rebuild (`L24196`..`L24197`).
- Pack elements carry stamp 2, from the message (`L19878`) and from both insert slots (`L09885`, `L09886`), so the panel takes its equip
  arm.

The latch `[L00670]`. Key-down of virtual key `0x10`, Shift, stores 1; its key-up and the loss of focus store 0 (`AI-KEYMOD-059`). The pack
reads it twice, both in the move handler (`L23274`, `L23280`). At the take it gives the whole count in place of 1, and all coins in place of
1000. The pack's press, release and double click do not read it, so a change of the key after the take has no effect on the
amount. Other routines read the latch too (census `q1-latch-refs.txt`).

**Confidence.** High for the message table, the handlers, the receivers and the latch. Medium that a press with a still pointer takes nothing in
play: the system may deliver a move message with no motion of the hand. Medium for the return of an item lost over panel 5 or 6.

**Unknown.** Whether a press with a still pointer takes nothing in play. Run: EN original, mission 10, pack open. Press and release on cell 0
with no move and count the hits of `R1264`.

**Amends.** `MENU-271`, `SHOP-226`, `SHOP-250`, `SHOP-204`: `L22586` is the move handler, not the press. `MENU-438`: its input line needs a
mouse move over the gold before the key; a press alone puts nothing in hand. **Extends.** `UNIT-346`, `SHOP-225`, `SHOP-264`.

**Amended.** EXP-0809. A pack item released on panel 5 or 6 comes back (High): message 0x76 list 2 rebuilds the pack from the server's (`R0670`) after each command 0x22 that changes the pack.

**Amended.** EXP-0808 Q12. What the player sees: the item hangs on the pointer until the menu is closed and he releases it elsewhere. The menu holds the pointer messages, so the pack gets no release. The menu's own release slot returns zero and a button that was not pressed does nothing. Opening the menu (`L23104`, `R0361`, `R0362`) does not touch the hand word `+0x3cc`. In a campaign the open menu stops the messages that could clear the hand; in a network game they go on, and message 0x76 (`L24197`) or a deselection can clear it (Medium).

## Save dialog, world-map Esc, music player, hover bit and empty pack (EXP-0762)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-472 | ROM1 Save dialog: list row 0 is "<<< Empty Slot >>>" and makes a new file `gameNNNN.sav` with the lowest free number from 0. A typed title equal to a listed one overwrites that file, unasked. Delete asks first. | High | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |
| MENU-473 | ROM1 campaign key-down, Esc: mission alone (screen mask 1) posts 0x416, no screen (mask 0) posts 0x41f unless a server name is set. At the world map it is forwarded like Return and ends a running route. | High / Medium | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |
| MENU-474 | ROM1 music player: stop keeps the buffer and its position, and start plays on from there; neither opens a track, except the stop in fixed-track mode. After a film from the cutscene list the menu music therefore goes on where it stopped. | High | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |
| MENU-475 | ROM1: opening the Load dialog, the cutscene list or the hall of fame does not stop the music. The stop method has 10 direct calls, none in their arms or show routines; the film and the server page call it. | High | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |
| MENU-476 | ROM1 music fade `L06448` has two callers, both with 2000 ms and depth 8000: the Sound Options Stop and the fixed-track routine `R2331`. 8000 is the level, minus 80 dB, at which the music stops, not a volume to reach. | High | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |
| MENU-477 | ROM1 detailed character page: each mouse move over the skill panel clears the hover bit of all five skills, then sets it for the skill under the pointer. A move outside the panel does not reach it, so the last bit stays (Medium in play). | High / Medium | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |
| MENU-478 | ROM1 mission pack strip: unless exactly one unit is selected and it is hero-shaped, the strip has no list and draws one centred text, `main.txt` row 51 (EN "No hero selected"). A selected hired man gives this text, no other pack. | High | ✔ promoted | [EXP-0762](../experiments/EXP-0762-rom1-client-10/EXP-0762.md) |

### MENU-472

Windows `evidence/nav/r1-rom1/q3-*.txt`. Class table `L06376`; constructor `R1245`, builder `R1221`, message slot `R0738`.

- Row 0 is row 28 of `dialogs.txt` (`L24270..L24271`). The saves follow, from the scan `L14116`. The Save dialog asks it to leave out `game9999.sav`; with the
  other flag, for the Load dialog, it is listed.
- New name. The four digits of each listed file name become a number. The numbers are sorted and compared with 0, 1, 2 and so on; the first gap is
  taken, else the last number + 1, else 0 with no save (`L24272..L24273`). The name is `game` and the number in four digits (`L24274..L24275`).
- Text. Selecting row 0 empties the edit line; another row copies its title. Save is disabled while the line is empty (`L24276`).
- Save. The typed text becomes the title. It is compared with each listed title (`L24277..L24278`). An equal one selects its file. With no equal
  one the selected row's file is used: row 0 gives the new file, a save's row gives that save's file with the new title.
- No question. The dialog closes with result `0x445` and the frame calls the save driver `R0084` (`L24279..L03820`).
- Delete (button 6, message `0x474`) does nothing on row 0. On a save it asks row 50 of `patch.txt`, the title and row 51 (EN "Are you sure you want to delete game
  '...' ?"). Only the answer `0x447` deletes the file and the row (`L24280..L24281`).
- The Load dialog `R0737` has the same Delete, on every row.

**Confidence.** High: the bodies are read whole and the texts are read in both roots.

**Extends.** `MENU-144`, `TEXT-314`.

### MENU-473

Windows `evidence/nav/r1-rom1/q5-*.txt`. Handler `R0231`; the selector of key `0x1b` is 5 and its arm is `L03621`.

- Arm. Screen mask `frame+0x3dc` = 1: post `0x416`. Mask 0 and an empty string at `frame+0x3b4`: post `0x41f`. In every other case it jumps to
  `L03620`, which hands `0x100` and the key to the root's message slot.
- World map. Its opening `R1317` sets bit 4 of the mask (`L11944`), so the mask is neither 0 nor 1 and Esc is forwarded.
- The world map's key slot `L12202` runs the helper `R1948` without looking at the key. With progress `+0x120` nonzero the helper sets both counters past
  their ends, and the next paint completes the travel. With progress 0 it does nothing. The arm tests neither the route nor the progress.
- So Esc on a running route does what Return, a click and the arrow keys do. On an idle world map it opens no menu.

**Confidence.** High for the arm, the mask bit and the helper. Medium for the route from the root to the world map, as in `TOWN-487`: focus and an earlier child
could take the key.

**Unknown.** Run: EN original, start a mission from the world map, press Esc while the route is drawn, and record `+0x120` and the time of the mission's start.

**Amends.** `MENU-233`: Esc has its own arm that ends in the same forward. **Extends.** `TOWN-485`, `TOWN-486`.

### MENU-474

Windows `evidence/nav/r1-rom1/q9-*.txt`, `r2-rom1/q9-*.txt`, `r3-rom1/q9-*.txt`; censuses `r1-rom1/q9-callers.txt`, `r3-rom1/q9-openers.txt`.

- Stop `R1233`: stores 1 in `+0x0c` and calls the buffer's stop (slot `+0x48`). It moves no position. With the fixed-track word `+0x18` set it opens that track instead.
- Start `R2086`: with the word `L06447` nonzero it clears `+0x0c` and calls the buffer's play (slot `+0x30`). It opens and seeks nothing.
- List replace `R2050`: stop, copy of the list, a random index `rand() % n`, then `R1232`. That opens the entry through `L24282`, refills the buffer and sets
  its position to 0 (`L24283`).
- Openings. `R1232` is called by the list replace, by the track pick in Sound Options (`L23444`) and by the stop in fixed-track mode (`L24284`). The
  buffer refill `L24285`, at the end of a stream, opens the next entry (`L24286`), or the same one in fixed-track mode (`L24287`).
- The film routine `R1658` stops the music at its start. It holds no start call.
- Cutscene list. Its OK plays the film and posts `0x43b`, so the list opens again in silence. Its Cancel posts `0x421`. The main menu routine
  `R0816` replaces the list only when the player's list is empty or its first entry differs from the menu's (`L24288..L12821`), and then
  calls start in any case (`L12822`). The menu's list is unchanged there, so the track goes on.
- Two other screens have the same test: the town `R1320` and hero creation `R0909`. The mission `R2087`, shop, tavern, school, world map and credits always replace.
  After a mission film the next mission therefore begins a random track.
- All of this runs only with `[L12817]` nonzero.

**Confidence.** High: the routines are read whole and the direct calls of the stop, the start, the list replace and the two openers are enumerated. The film result holds
outside fixed-track mode.

**Unknown.** Whether the buffer resumes at the exact sample. Run: EN original, main menu, note the music, play one film from the list, press Cancel and
compare.

**Extends.** `MENU-345`, `MENU-364`, `TEXT-208`, `VIDEO-MUSIC-009`.

### MENU-475

Windows `evidence/nav/r1-rom1/q10-*.txt`; censuses `q9-callers.txt`, `q10-panels.txt`.

| Message | Arm | Shows through |
|---|---|---|
| `0x418` Load dialog | `L12823` | `R1246`, `R0361` |
| `0x43b` cutscene list | `L12931` | `L12939`, `R0361` |
| `0x429` hall of fame | `L24289` | `L06738` |

- The arms and the two show routines are read whole. None calls `R1233`, `R2086` or `R2050`.
- Calls of the stop: Sound Options `L24290` and `L24291`, the service `L13585`, the list replace `L23445`, the destructor `L24292`, the mission start `L12824`,
  the world release `L12820`, the films `L24293` and `L24294`, and the arm of message `0x451` (`L24295`).
- The arm `L20463` of `0x451` stops the music and shows the page `L17947` in `frame+0x354`, only with an empty server name and mask 0.
- No aligned dword of the image equals the address of the stop method.

**Confidence.** High for the arms and the census of direct calls. The count above is of `call rel32` sites; a computed call would not appear.

**Extends.** `MENU-168`, `MENU-322`, `MENU-364`.

### MENU-476

Windows `evidence/nav/r1-rom1/q11-*.txt`; census `q11-callers.txt`.

- `R2331` stores 1 in `+0x18`, calls the fade with 2000 and 8000 and stores its argument in `+0x1c`. Its callers are the document pager `R0711`
  (`L23443`) and `R2337` (`L24296`).
- `R2337` looks a name up in the player's list and passes its index on. The census finds no call of it and no stored address.
- The other caller of the fade is `L24297`, the Stop button.
- The fade stores the depth in `+0x64`. The service `L13584` lowers the volume step by step and calls the stop when the volume is below -8000. The unit is the
  sound buffer's hundredth of a decibel.
- The duration is not above the time left in the stream (`+0x60`). It sets the slope, not the length (`MENU-345`, `MENU-425`).

**Confidence.** High for the callers, the two constants and the test.

**Unknown.** Whether `R2337` is reached at all: no direct reference was found.

**Extends.** `TEXT-208`, `MENU-345`, `MENU-425`.

### MENU-477

Windows `evidence/nav/r1-rom1/q12-*.txt`.

- Move slot. The panel's table `L11783` holds `R2170` at `+0x4c`. It ands the five words `+0x10c..+0x11c` with `0xfffffffd`, calls the hit test `R1216` and
  sets bit 1 of the word of the hit skill. On -1, no skill, it sets none.
- So the bit is cleared by the next move inside the panel, on a skill or beside it. No timer and no leave message is involved.
- Panel. `R1215` builds it as child `0x45a` with the rectangle (160,0)-(480,480), between the page's left and right children.
- Routing. `R0642` gives a mouse message to the first child whose rectangle holds the point, and to no other. A move over a side child goes there.
- The page's own move slot `R2338` clears two words of the right child `+0x78` when the point is outside that child. It does not touch the skill panel.

**Confidence.** High for the two slots, the rectangle and the routing. Medium in play: whether the pointer can leave the panel straight from a skill depends on the
hit mask and on how fast the pointer moves.

**Unknown.** Run: EN original, detailed page, move the pointer in one jump from a skill to the right column, and look whether the skill keeps its hover
picture.

**Extends.** `TOWN-521`, `TOWN-522`.

### MENU-478

Windows `evidence/nav/r1-rom1/q17-*.txt`.

- Test. The selection summary's end (`L23110..L23111`) hands the strip the first selected unit when `view+0x140` is 1 and flag 8 of `view+0x144` is set. In every other case
  it hands 0. Flag 8 copies bit 0 of the drawable's class word `+0x18c`; a hired human has that bit clear.
- Binder `L09915`: with 0 it stores 0 in the strip's list `+0x84` and offset `+0x90`. With a unit it stores the unit's own list `+0xc8` and offset `+0xdc`.
- Paint `R1772`: with list 0 it draws the background, no arrows and no cells (`L24298..L24299`), then the text `[[L04369]+0xcc]`, entry 51
  of `main.txt`, centred (`L24300..L24301`). The Russian text is "Герой не выбран".
- The same text shows for no selection, for two or more units, and for a single unit of any other class.

**Confidence.** High: the test, the binder and the paint are read, and the row is read in both roots.

**Extends.** `PARTY-072`, `MENU-270`.

## Focus, options dialogs, music fade, minimap paint and frames (EXP-0765)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-496 | ROM1 without focus: the idle routine's paced and repaint-only paths stop sending map paint `0x402`; the pointer is not followed; both resume on focus. No sound is stopped. That DirectSound mutes the buffers meanwhile is Medium. | High / Medium | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-497 | ROM1: the drawn pointer takes its position from `GetCursorPos` in the poll `R0370`, not from mouse-move messages, and a move alone is copied to the visible surface at once, without a map paint. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-498 | ROM1 dialog `L06385` is "Serial Settings", the serial-port page of a network game. Message `0x454` opens it, after OK in Select Connection with connection kind 0. A single-player route was not found. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-499 | ROM1 music player word `+0x10` means "a track is open", not "a track plays": a successful open sets 1; a new open, a failed read and the constructor set 0. Stop and play never write it. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-500 | ROM1 music fade: each due service pass lowers the volume by one computed step until below -8000. At 2000 ms, period 100 ms: 20 steps, 2 s when on time, from start volumes 0, -700 and -1244; a late service catches up faster (Medium). | High / Medium | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-501 | ROM1 options dialogs: Up and Down inside a radio group move its row and stop at its ends, the focus stays. Checkbox groups of one row pass arrows on; the dialog then follows fixed neighbour links. Tab walks the controls in the order added. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-502 | ROM1 slider: a press between the two end caps always maps the pointer to a value first. Only when the point then lies in the new knob rectangle does a drag start; there is no earlier test for the knob. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-503 | ROM1 options labels at full strength: radio rows (210,210,210), the selected row of a focused group (185,159,73); checkbox rows (185,159,73) with focus, else (210,210,210); tip checkbox (150,90,0) under the pointer, else (185,159,73). | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-504 | ROM1 Drop Gold dialog: two lines, `dialogs.txt` rows 48 and 49 (EN "How much gold do" / "you want to drop ?"), centred at x 20..276, y 20 and y 40, colour (210,210,210). They hold no number: the purse does not change them. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-505 | ROM1 minimap: the full root paint ending mission start, before the first idle pass, paints terrain and marks of objects received by then (which ones: not checked). It does not wait for the opening message (Medium in play). | High / Medium | ✔ promoted (amended, partially retracted) | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-506 | ROM1 frames: Drop Gold uses nine `lm.256` pieces, centre as fill. Pack strip `InvFrame.bmp`, spell panel `SpellBook.bmp`; no code-drawn border seen in the panel or the part of the strip painter read. Wider screens add side pictures. | High / Medium | ✔ promoted (amended) | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |
| MENU-507 | ROM1 music lists: hero creation, the main menu and the town compare the first name of the list and keep a running track; the campaign map, shop, tavern, school and credits always replace the list and start a new track. | High | ✔ promoted | [EXP-0765](../experiments/EXP-0765-rom1-client-11/EXP-0765.md) |

### MENU-496

Windows `evidence/nav/r1-rom1/q3-*.txt`.

- Loss `R0230` clears the active flag `frame+0xbc` and the key latches. Gain `R0221` sets the flag.
- The repaint-only path `L09412` and the paced arm `R0454` of the idle routine `R0560` send `0x402` only with `+0xbc` nonzero. The arms `R0260`,
  `R0455` and `R0640` were not read in this experiment. The same test guards the pointer poll's placement (`MENU-497`). The idle routine still runs the
  receive and server step `R0509`, the poll `R0370` and message `0x462`, so the world does not pause.
- Neither handler calls a stop of a sample or of the music.
- The sample buffers are created with flags `0xea` or `0xe6`, the music buffer with `0xe2`. None holds `0x4000` (sticky focus) or `0x8000` (global
  focus). The cooperative level is 3.

**Confidence.** High for the handlers, the idle test and the flags. Medium for the sound: that DirectSound silences such buffers while another window has the focus,
with the play position running on, follows from the flags and was not observed.

**Unknown.** What is heard. Run: EN original, main menu, let a track play, switch to another window for 10 s and back; record the sound and the buffer's play position.

**Extends.** `MENU-401`.

### MENU-497

Windows `evidence/nav/r1-rom1/q7-*.txt`.

- `L11141` writes the position `+0x10`/`+0x14`. Its only direct caller is `L19574` in the poll `R0370`.
- The poll places the pointer only when the surface lock depth is 0, the right button is up and `frame+0xbc` is nonzero.
- A changed position restores the old rectangle (`R0322`, `R0325`) and draws the new one (`R0323`, `R0324`) on the primary surface in the same call.
- The move handler `R2192` restarts the hover delay and moves nothing.

**Confidence.** High: the bodies are read to their ends and the caller census is bounded to direct calls.

### MENU-498

Windows `evidence/nav/r1-rom1/q12-*.txt`, `evidence/nav/r4-rom1/q12-*.txt`. Text rows of `dialogs.txt` in `evidence/census/pictures-and-rows.txt`.

- Class table `L06386`, slot `+0x78`. The constructor `L17953` has one direct call, `L24392` in the arm of `0x454`.
- Title row 148 (EN "Serial Settings", RU "Параметры соединения"). Labels 106..110: port, baud rate, parity, flow control, stop bits. Hints 111..115. The OK hint is
  row 128 (join) or 129 (host).
- `0x454` is posted by the OK arm of Select Connection for kind 0 (`L24393`), by the network panel at `L24394` and by the arm of `0x45c` at `L24395`
  when `[L06743]` is 0. Kind 1 posts `0x455`, kind 2 `0x452`.
- The five fields are drop lists built by `L11133`. Its tables `L06366` and `L06365` are the value box and the list, so their hints show in this dialog only.
- `L06367` is the base of the checkbox and radio groups `L06340` and `L13387`; both give it a hint text. `L06368` is the panel base with the empty text cell.
  `L06363` and `L06364` have constructors without a direct call.

**Confidence.** High for the dialog, its rows, its callers and the tables.

**Unknown.** A computed call of the two constructors without a direct call.

**Extends.** `MENU-069`, `TEXT-105`.

### MENU-499

Windows `evidence/nav/r2-rom1/q15-*.txt`; census `evidence/census/q15-field10-L24396-L24397.txt`.

- 1 is stored at `L24398`, the end of a successful open in `L24282`.
- 0 is stored at `L24399` (start of an open), `L24400` and `L24401` (failed reads, with message `0x485`), `L24402` (failed refill) and `L24403` (constructor).
- The stop `R1233` and the play `R2086` test the word and do not write it. It therefore stays 1 while a loaded list is silent.

**Confidence.** High within the census of the displacement over `L24396..L24397`; the other hits belong to other classes.

**Extends.** `MENU-345`, `MENU-474`.

### MENU-500

Windows `evidence/nav/r2-rom1/q17-*.txt`.

- `L06448(duration, depth)` stores the depth in `+0x64`, the buffer volume in `+0x74` and in `+0x60` the smallest of three times: the argument, the unplayed length of
  the stream and the filled part of the buffer.
- Period `+0x5c` = min(100, trunc(bufferBytes / bytesPerSecond) * 1000 / 16) ms, the first division whole. The shipped 22050 Hz stereo tracks give 100 ms with
  either buffer size (`0x56000`, `0xac000`).
- The step for volume V with start volume v0 and depth d is trunc(floor(d * period / `+0x60`) * (d + v0) / d * (0.3 * (d/4 + V)^4 / (d/2)^4 + 0.9)). The new
  volume is V - step.
- For d = 8000 the last factor is 0.919 at 0, 0.9 at -2000 and 2.4 at -8000: the volume falls evenly in decibels, then faster.
- A due pass raises the due time `+0x8` by one period from the old due time, not from now (`L24404..L24405`).
- Computed steps to the stop: 20 from 0, from -700 and from -1244.

**Confidence.** High for the formula, the period and the due time. Medium for the time in play: `MENU-425` measured 0.68 and 0.74 s with `+0x60` = 2000, about 35 ms
per step. A due time that lies behind the clock explains it; the backlog itself was not read.

**Unknown.** The backlog at a fade. Run: EN original, main menu, Sound Options, Stop; log `+0x8`, `timeGetTime` and the volume at every entry of `L13584`.

**Extends.** `MENU-476`, `MENU-425`, `MENU-345`.

### MENU-501

Windows `evidence/nav/r2-rom1/q20-*.txt`. Game Options builder `R1217`.

- Radio group `L24406`: Down and Up change the row `+0x80` within the first and last row and report the key as used. Space (`L24407`) commits and posts `0x46d`. The slot handles no other key of the four arrows.
- Checkbox group `L24408`: with one row Up and Down are reported unused. The dialog `R0818` turns Esc into `0x446` and hands the rest to `R0717`.
- Tab (`R0787`) takes the next child with flags 1 (enabled) and 2 (takes the focus), or the previous one while Shift is held, and wraps.
- Left, Up, Right and Down use the links `+0x50`, `+0x48`, `+0x54` and `+0x4c`. A missing link keeps the focus. The arrow arms test only
  that the link exists, not whether its control is enabled.
- Game Options, order of the controls: 2, 0xc, 3, 0x1f, 0x20, 0x21, 4, 5, 0xe, 0xd, 7, 9, 0xa (OK), 0xb (Cancel). Labels are skipped.
- Vertical chain by links: 2, 0xc, 3, 0x1f, 0x20, 0x21; and 4, 5, 0xd, 9. Horizontal: 2 and 4; 7 and 9; OK and Cancel; 0xe has 5 on its left, and 0xc, 3 and 5 each
  have 0xe on their right.

**Confidence.** High: the key slots and the builder are read to their ends.

**Extends.** `MENU-123`, `MENU-124`.

### MENU-502

Windows `evidence/nav/r3-rom1/q23-*.txt`. Rectangle L, T, R, B; W and H its width and height; N the maximum.

- Step down zone (L, T, L+H-4, B); step up zone (R-H+4, T, R, B). The step is max(trunc(N/16), 1).
- Between them: position = trunc(N * (x - L - H - 2) / (W - 2H - 4)), limited to 0..N.
- Knob: K = L + H - 4 + trunc(position * (W - 2H - 4) / N), rectangle (K, T, K+16, B). `0x46d` is posted.
- With N = 8, W = 192 and H = 24 the positions are 17.5 pixels apart and the knob is 16 wide, so some presses move the knob and start no drag.

**Confidence.** High: the four routines are read to their ends.

**Extends.** `MENU-118`, `MENU-304`.

### MENU-503

Windows `evidence/nav/r3-rom1/q24-*.txt`; ramps `evidence/census/ramps.tsv`.

- The cells `[L06235]`, `[L23880]` and `[L13372]` hold the ramps `L03668`, `L03614` (white) and `L03616`.
- Radio painter `R2150`: no pointer colour; the pointer is read and not used. Checkbox painter `R2153`: neither the pointer nor the check mark changes
  the colour. Tip checkbox painter `R2155`: the pointer row uses `L03617`.
- A disabled control is drawn as usual. Then `R0732` darkens its rectangle, one pixel larger on each side, to 13/16 of each channel.

**Confidence.** High: painters read to their ends, ramps computed from the program's constants.

**Extends.** `MENU-123`, `MENU-124`, `MENU-125`.

### MENU-504

Windows `evidence/nav/r3-rom1/q21-*.txt`. Builder `R1222`; dialog 296 by 168.

- RU rows: "Сколько монет вы" / "хотите выбросить ?".
- Label rectangles (20,20,276,40) and (20,40,276,60), font `[L03615]`, ramp `L03668`, flags 2: centred across, top aligned, with the 1 pixel shadow.
- The edit field is at (30,65,266,85). The builder and the open routine format no purse value into a text.

**Confidence.** High: builder and label painter read to their ends, rows read in both roots.

**Extends.** `MENU-391`.

### MENU-505

Windows `evidence/nav/r3-rom1/q22-*.txt`, `evidence/nav/r4-rom1/q22-*.txt`.

- The map load `R0514` gives the view to the minimap (`0x403`) and asks for the terrain picture (`0x404`), which `R2203` builds.
- At its end the mission start `R0099` sends `0x408`, which sets the minimap's last paint count to -100, and then paints the root (`L24409`). The paint
  `R0310` passes its three gates and draws terrain, fog and marks in one call.
- Marks exist for the objects whose messages have been received by then.
- An opening message arrives later, as a posted `0x433` from a script pass. While its panel is open the view mask is not 1, so `0x402` does not repaint the
  minimap.

**Confidence.** High for the sends, the gates and the order in `R0099`. Medium for what the screen shows, which no run recorded.

**Unknown.** The marks of the first paint. Run: EN original, mission 1, stop at the return of `R0310` and compare the list with the frame.

**Extends.** `MISSION-087`, `MISSION-083`.

**Amended.** By `MENU-508`: the first paint draws no mark, and on a new mission no terrain, because no cell is in sight or seen yet (Medium).
The sends, the gates and the order stand. See `retracted.md`.

### MENU-506

Windows `evidence/nav/r3-rom1/q25-*.txt`, `evidence/nav/r4-rom1/q25-sack.txt`; sizes `evidence/census/pictures-and-rows.txt`.

- Dialog frame `R0760`: frames 0..8 of `lm.256`, with a shadow 8 pixels right and down at level 6. Drop Gold (table `L01485`) uses it.
- Pack strip `R1772`: `InvFrame.bmp` (480x90, black transparent): its columns 0..271, then columns 192..271 repeated for each 80 pixels above 640, then columns
  272..479. Above 600 lines `inv1024l.bmp` (32x90) and `inv1024r.bmp` (48x90) stand at the ends.
- Spell panel `R1059`: `SpellBook.bmp` (480x85), `SpellBack.bmp` (36x36) over each unknown spell, `spb800l/r.bmp` (80 and 96 wide) for 481..600 lines and
  `spb1024l/r.bmp` (192 and 208) above.
- Hover panel `R0349`: `TextBackR.bmp` (160x242), copied opaque before the object is looked up, so for structures and units alike. For a unit `R0877` then
  draws the card over it.
- Hero creation: `Inn\ButtonsArea.bmp` (160x238) at (480,0) behind the page buttons.
- The hover box of an item is the one drawn by code (`MENU-128`, `TEXT-326`).

**Confidence.** High for the painters named and the sizes. Medium that they are all the frames of these screens.

**Unknown.** Whether the unit card `R0877` draws a picture of its own; its window holds only the first lines. The pack-strip painter after `L24410` was not read.

**Extends.** `MENU-128`, `MENU-139`, `MENU-070`, `MAGIC-ICON-025`.

**Amended.** By `MENU-509`: the unit card `R0877` is read to its end and draws no picture.

### MENU-507

Windows and censuses `evidence/nav/r1-rom1/q13-*.txt`. The compare is `R0751`, the replace `R2050`.

| Screen | Routine | Rule |
|---|---|---|
| hero creation | `R0909` | compare |
| main menu | `R0816` | compare |
| town | `R1320` | compare |
| campaign map | `R1317` | replace |
| shop | `R1315` | replace |
| tavern | `R1318` | replace |
| school | `R1319` | replace |
| credits | `L08084` | replace |

**Confidence.** High: the eight routines are read to their ends.

**Extends.** `VIDEO-MUSIC-066`, `MENU-474`.

## Options, the held gold, New Game of the demo and the credits

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-484 | ROM1: a SAVE right after OK in Game Options writes the new values, not the commands' effect. A LOAD posts formation and retreat again from the view, autohealing from global `[L06258]`, before it reads the file's options. | High / Medium | ✔ promoted (amended) | [EXP-0764](../experiments/EXP-0764-rom1-misc-3/EXP-0764.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-485 | ROM1: gold held in the hand stays in the hand through Escape and F1 to F3, and the saved purse still holds it whole. LOAD empties the hand: the message with the pack of an own hero deletes the held gold. | High / Medium | ✔ promoted (partially retracted) | [EXP-0764](../experiments/EXP-0764-rom1-misc-3/EXP-0764.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md), [EXP-0829](../experiments/EXP-0829-first-town/EXP-0829.md) |
| MENU-486 | ROM1 demo: the 0x425 arm (release New Game, `MENU-168`; demo menu not read) shows no character page. It makes fighter "Danath" (40, 36, 25, 17) and starts mission 41; its map adds one companion, NPC row 22 (Medium). | High / Medium | ✔ promoted | [EXP-0764](../experiments/EXP-0764-rom1-misc-3/EXP-0764.md) |
| MENU-487 | ROM1: the file of a new network character is `game%04d.chr`: the prefix `game` and the slot number in decimal, padded with zeros to four digits. A new character takes the lowest number from 0 that no listed file has. | High | ✔ promoted | [EXP-0764](../experiments/EXP-0764-rom1-misc-3/EXP-0764.md) |
| MENU-488 | ROM1 generator's first page: besides Enter, Escape and the name's letters its key slot acts on Backspace, Tab and the four arrows. Tab and the arrows only move the focus; no key changes the lit portrait or the difficulty. | High / Medium | ✔ promoted | [EXP-0764](../experiments/EXP-0764-rom1-misc-3/EXP-0764.md) |
| MENU-489 | ROM1 credits: the pictures of Nival and Buka roll with the text. Each stands at the line whose text is that word, centred on the page's middle; the line "Monolith" is left blank (Medium). Speed, pitch and end are those of FAME-030. | High / Medium | ✔ promoted | [EXP-0764](../experiments/EXP-0764-rom1-misc-3/EXP-0764.md) |

### MENU-484

Windows `evidence/nav/r3-rom1/q11-*.txt`, `r4-rom1/q11-optptr.txt`, `r5-rom1/q11-*.txt`, `r2-rom1/q1-*.txt`.

- OK (`R1226`) stores the values through pointer cells straight into the view (`+0xa98` formation, `+0xa9c` retreat, `+0xaa0`, `+0xaa4`) and into `[L06258]`
  (autohealing). Then it posts three 0x46 records (`L24411`, `L16845`, `L21862`).
- The records wait for the next drain. SAVE does not drain them (`SAV-1951`). So the file's `GameOptions` leaves hold the new values, and the actors in it still
  hold the old orders. In the running game the commands act at the next sub-tick.
- After a LOAD the entry `R0099` posts retreat (`L14417`, view `+0xa9c`) and formation (`L14418`, view `+0xa98`) from the view and autohealing (`L14419`)
  from the global `[L06258]` (`L21864`), which the save does not hold. The file's options are read later in the same routine (from `L08119`).
- So the commands carry the values held before the LOAD: the player's new setting in the same session; in a fresh process formation 1 and retreat 0 from the view's
  constructor (`L16846`). The start value of `[L06258]` was not read. The file's values reach the view but no command.

**Confidence.** High for the stores, the posts and the order in `R0099`. Medium for the constructor's values as what a fresh process sends: a start-up read of stored
settings was not looked for.

**Extends.** `MENU-074`, `SAV-1951`, `AI-720`, `SAV-1470`.

**Amended.** By `MENU-693`: the options are read from the registry at the start (`R1985`), so a fresh process sends the stored formation and retreat; 1 and 0 hold only without stored values.
EXP-0810. After a restart the option is not kept on Windows of the NT line (`MENU-318`) (Medium: rule of the system). LOAD sends the retreat level of the process (`L14417`) before it reads the file's (`L27912`) and sends none afterwards. The units then use the level of before the LOAD, while Game Options shows the file's, until OK is pressed. High for the order, Medium in play.

### MENU-485

Windows `evidence/nav/r19-rom1/q12-*.txt`; censuses `r18-rom1/q12-hold.txt`, `q12-3cc.txt`.

- The hand is `[session+0x3cc]`. Stores in the image: the constructor's 0 (`L09859`), the three routines that take an item (`L01228`, `L09861`, `L09862`)
  and the clear `R0340` (17 call sites). None of the 17 stands in the key handler `R0231`, in the panel opener `R0361` or on the SAVE route. One stands on the LOAD route (`L24197`, amended below).
- Escape posts 0x416, F1 0x434, F2 0x41a and F3 0x418. The handler reads neither the hand nor the mouse button.
- `R0361` shows the panel and changes the pointer picture. The hand stays, and the client purse stays reduced by the held amount.
- The server's purse falls only when command 0x23 runs (`MENU-321`), and the release sends it. SAVE writes the server's purse, so the file holds the whole sum.
- After the panel closes, a release over the pack adds the gold to the client purse again (`R0242`) and a release over the map drops it (`R0239`).
- The map's release arm asks that campaign `+0x3dc` is exactly 1, so a release over an open panel reaches no drop.

**Confidence.** High for the stores, the clears, the key arms and LOAD, whose drain of message 0x76 is read to the clear. No run showed the hand after a LOAD.

**Extends.** `MENU-321`, `SAV-1951`, `MENU-307`.

**Amended.** EXP-0810, withdrawn by EXP-0829 below except for the purse message. Its former text: After LOAD the hand still holds the amount: `[session+0x3cc]` is cleared by neither `R1301` nor `R0099`, and `L13346` clears it only when the flag of the current primary unit goes to 0. The purse message sets the client's purse to the file's whole sum (`L04963`). The pointer over the map shows gold (`[0x3d8]`, `L01543`). A release over the pack adds the held amount to the shown purse (`L09917`): the client shows the sum plus the held gold until the next purse message, the server's purse is unchanged. High for the stores, Medium in play.

**Amended.** EXP-0829: LOAD empties the hand (High). The clear `R0340` has a call at `L24197`, in the arm of message 0x76 of `R0509`, and LOAD runs that routine (`L03785` for a mission, `L03782` for a town). The server sends each own hero with his pack, code 2 (`R0670`). Gold and a pack thing have code 2 (`L09871`), so the arm deletes the held object and builds the list and the gold element anew (`MENU-460`, `SHOP-236`). This replaces the EXP-0810 amendment on the hand, the pointer and the release after a LOAD, the former clause that none of the 17 calls stands on the LOAD route, and the former Medium for LOAD. That the purse message sets the client's purse to the file's whole sum (`L04963`) stands.

### MENU-486

Demo `rom.exe` SHA-256 `0efdb795...e019` (`evidence/identity/demo/`); windows `evidence/nav/d1-demo/q13-*.txt`, `d2-demo/q13-*.txt`; data: the demo's `scenario.res`.

- The arm for message 0x425 is `L24412`: byte 15 (0x425 - 0x416) of the table `L24413` is 12, and entry 12 of the table `L24414` is that address. The dispatch
  instructions that hold the base 0x416 are in no committed window.
- The release's arm for the same message opens the hero page (`R0909`); the demo's arm has no such call.
- It makes 40 the current main mission (`L24415`), accepts mission 41 (`L24416`, `L24417`) and puts the party on that mission's map point.
- `L24418` prepares the character. The program's switches `-female`, `-mage` and `-name` are read there; without them the class word is 0.
- `L24419` stores 40, 36, 25, 17 and skill 1 in `+0x90..+0xa0` and builds the template `PC_Danath` for class word 0. The name text is `Danath` (`L24420`).
- It posts 0x42f, the message that starts the mission.
- The archive holds three maps: 41, 51 and 91. In 41.alm one type-6 record has owner 1; its person row is 22. The two other maps have none.
- `graphics.res` of the demo has no picture of the pre-create or generator pages, though the program still names them.

**Confidence.** High for the arm, the values and the archive. Medium for the companion as a member of the party: the demo's spawner was not read; the demo's own
`game9999.sav` holds a second hero under the same owner. Medium that this arm is the path of the demo's New Game button.

**Unknown.** Which control of the demo posts 0x425. Two posters exist: the two-button dialog `L24421` (push at `L24422`) and an arm of the main dispatcher
(push at `L24423`). A run of the demo shows it.

**Extends.** `REG-118`, `HERO-STAT-001`.

### MENU-487

Windows `evidence/nav/r14-rom1/q17-*.txt`, `r15-rom1/q17-*.txt`, `r16-rom1/q17-fnhead.txt`.

- The text at `L17914` is `game%04d.chr`. `R2315` formats it; its callers are `L24424`, `L24425`, `L24426` and `L24427` (the writer).
- The number is the element `[+0x10c]` of the list at `+0xe8` of the character object.
- `L19225` returns the smallest number, starting at 0, that is in neither of the lists `+0xe8` and `+0xfc`. `R1553` stores it for a new character.
- So the first file in an empty directory is `game0000.chr`. A campaign save has the same prefix and another extension.

**Confidence.** High: the text, the builder and the choice of the number are read.

**Unknown.** Nothing the question asks.

**Amends.** `HERO-213` (names the fixed prefix it left out).

### MENU-488

Windows `evidence/nav/r24-rom1/q21-*.txt`, `r23-rom1/q21-*.txt`, `r25-rom1/q21-child.txt`, census `r25-rom1/q21-1d4.txt`.

- Key slot `R2168`: 0xd runs the OK routine `R2116`, 0x1b the Back routine `R2117`, and every other code goes to the shared page router `R0717`.
- The router knows 9 (Tab, backwards with Shift) and 0x25 to 0x28. Tab gives the focus to the next focusable child. An arrow gives it to the neighbour named by the focused
  child's links `+0x48..+0x54`, if there is one.
- The page builds one child, the name field (`R0597`). So these keys have nowhere to go (Medium: the field's links are not read).
- The name field's key slot `R1874` acts on 8 (Backspace) alone. Its character slot `R1480` adds a character while the text is shorter than 10.
- The chosen difficulty `+0x1d4` and portrait `+0x1d8` have ten stores in the page's code: two in the open routine `R1475` and eight in the mouse routine
  `R1878`. No key route reaches them.

**Confidence.** High for the arms and the stores. Medium for "nowhere to go".

**Unknown.** Nothing the question asks.

**Extends.** `TEXT-CHARGEN-028`, `VIDEO-SFX-058`.

### MENU-489

Windows `evidence/nav/r25-rom1/q22-*.txt`, `r29-rom1/q22-word2.txt`.

- `FAME-030` gives the rest: one pixel per draw at least 23 ms after the last, a start at y 480, a line pitch of 15 (Medium there) and an end when the first visible line index
  reaches the line count.
- The loader `R1551` keeps the last line equal to `Nival` in `+0x88`, to `Buka` in `+0x8c` and to `Monolith` in `+0x90`.
- A picture's top is the page's top plus the offset plus its line index times the pitch, as for the text line. Its x is the page's left plus 320 minus half its width
  (`L24428..L24429`, `L24430..L24431`). It is drawn while a part of it is between 0 and 480.
- The text loop skips these three words.
- The third picture `+0x70` is set to 0 by the constructor and has no loader. EN has a line `Monolith` (index 157), so nothing stands there; RU has none.
- Line indices, from 0: EN Nival 0 and Buka 127 of 207; RU Nival 8 and Buka 141 of 166.
- The own end, any key (`L03802`) and a mouse press (`L03803`) all send 0x445, so the page closes in the same way.

**Confidence.** High for the arithmetic and the skipped words. Medium for the line indices, read from the installed text by a private reader, and for the third picture: its
absence rests on the routines of the page's class.

**Unknown.** Nothing the question asks.

**Extends.** `FAME-030`, `MENU-322`.

## Marks of the first minimap paint and the frames of three boxes (EXP-0766)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-508 | ROM1 minimap: the first paint of a mission marks no object (Medium: no cell in sight before the first map step; other sight-bit writers, computed stamp calls not excluded). New mission: empty background; LOAD: seen cells at half strength. | High / Medium | ✔ promoted | [EXP-0766](../experiments/EXP-0766-rom1-route-leftovers/) |
| MENU-509 | ROM1 boxes: the outcome page has the nine `lm.256` pieces, 296x168 after a win and 488x168 after a loss, centred. The minimap box and the character box have no pieces; each is one picture. | High / Medium | ✔ promoted | [EXP-0766](../experiments/EXP-0766-rom1-route-leftovers/) |

### MENU-508

Windows `evidence/nav/r5-rom1/q3-*.txt`, `r6-rom1/q3-*.txt`, `r7-rom1/q3-*.txt`, `r8-rom1/q3-*.txt`, `r9-rom1/q3-*.txt`, `r10-rom1/q3-*.txt`, `r16-rom1/q3-*.txt`.

- Objects. The start `R0099` sends message 4, runs one server step and reads messages until the first 0x64 (`L24465..L03785`, exit test `L02770..L02948`). The
  server handles the entry inside that step and sends 0x64 at its end (`R0193`). The entry sends every actor of the world list, every dead one below stage 5 and
  every structure (`L03114`), with no test of sight. So the client holds all of them at the first paint.
- Gates of a mark. A unit (`R1308`): stage `+0x15a` at most 1, `+0x18c` bit 0x80 clear, and both bits 0xc000 in the OR of the four corner words of its cell. A
  structure (`R1307`): the corner test alone.
- Sight. Bit 14 of a corner word is set by the stamp `L02578`. The followed routes are drawable slots `+0x44`, `+0x48` and `+0x3c`, called from the map step
  `R0334` and the clear `R0374` inside it; the other indirect calls at these displacements were not each traced to a receiver class. The map step has one caller, the arm of message 0x401 (`L02477`), which the idle pass sends. The new-body arm of the message reader calls
  none of these slots.
- So at the first paint bit 14 is clear on every cell and no mark passes (Medium).
- Ground. The map load sets the fog flag `view+0xdc` (`L24466`). On a new mission the words hold neither bit (`TERR-FOG-145`), and `MISSION-084` keeps the background
  `CrystalR.bmp` there. A LOAD puts back bit 15 only (`L07966`, value 0x8000 or 0), so seen cells are averaged with the background.
- The white view outline is drawn in both cases.
- Next paint. The minimap paints again when the step counter has moved by 11 (`MISSION-087`) or after message 0x408.

**Confidence.** High for the gates, the message order, the entry's sends and the LOAD's bit. Medium for "no cell is in sight": a second writer of the bit is not
excluded (`ANIM-TICK-011`), the callers of the stamp are followed only as direct calls and table slots, and a computed route was not excluded.

**Unknown.** The first frame on the screen. Run: EN original, mission 1, stop at the return of `R0310` after the start, save the frame and read the corner word of the
hero's cell.

**Amends.** `MENU-505` (its clause on terrain and marks). **Extends.** `MISSION-084`, `MISSION-085`, `MISSION-087`, `TERR-FOG-235`, `ANIM-259`.

### MENU-509

Windows `evidence/nav/r11-rom1/q4-*.txt` to `r16-rom1/q4-*.txt`; sizes and rows `evidence/census/pictures-and-rows.txt`.

| Box | What is drawn | Rectangle at 640x480 |
|---|---|---|
| Outcome page after a win, table `L24467` | pieces 0..8, title row 140 "Mission Completed" | (172,156)-(468,324) |
| Outcome page after a loss, table `L06593` | pieces 0..8, title row 141 "Mission Failed" | (76,156)-(564,324) |
| Minimap | `CrystalR.bmp`, 160x158 | the widget, (480,0)-(640,158) |
| Character pane of the mission | `TextBackR.bmp`, 160x242; `HumanBackR.bmp`, 160x242, in the tall layout | the pane's origin, (480,238) |
| Character box of the detailed page of hero creation | `chrgen\FullStatsL.bmp`, 160x242 | (0,238) |

- Pages. The openers pass (128,200)-(512,380) for a win (`L24468..L24469`) and (32,200)-(608,380) for a loss (`L24470..L24471`). The snap `R0707` makes the width
  96k + 8 and the height 64k + 104 and centres the page: 384x180 becomes 296x168, 576x180 becomes 488x168.
- Pieces of a page. The body is 8 less on the right and the bottom, 288x160 or 480x160. Corners 1, 3, 6, 8 are 48x48, the upper and lower edges 2 and 7 repeat 2 or 4
  times at 96x48, the sides 4 and 5 stand once at 48x64, the fill 0 stands 2 or 4 times at 96x64 (sizes `MENU-129`). The shadow is 8 pixels right and down.
- Owners of the pieces. `lm.256` (`L03604`) is read by two painters only: `R0760`, in 28 dialog tables, and the tip panel `R1975`, in one. Neither the minimap nor a
  character box is among them.
- Unit card. `R0877` is read to its end. It draws texts (41 calls of `R0571`) and no picture.
- The minimap's view outline is a one-pixel line drawn by code (`MISSION-086`).

**Confidence.** High for the pictures, the two pages and the painters' owners. Medium for the places of the character boxes: they take their parents' origins as (0,0)
(`TOWN-232`, `TOWN-346`).

**Unknown.** Nothing the question asks.

**Amends.** `MENU-506` (its Unknown on the unit card). **Extends.** `MENU-127`, `MENU-ART-014`, `MISSION-DEFEAT-046`, `TOWN-539`.

## Dialog frames, the Save window and the diplomacy lines (EXP-0767)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-516 | ROM1: the Esc panels, the objectives sheet and Save share one dialog base (`R0758`, frame `R0760`) that snaps the size and centres. At 640x480: Esc 296x296, town 296x232, objectives 488 wide, Save 488x360. | High / Medium | ✔ promoted (amended) | [EXP-0767](../experiments/EXP-0767-rom1-client-routes/EXP-0767.md), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |
| MENU-517 | ROM1 message 0xb9: the client compares its old row with the new one. Bit 3 set posts texts 142+143, cleared 144+145; bit 0 set 148+149, cleared 146+147, 3 s each, sound slot 15. The first row after a join gives no line (Medium). | High / Medium | ✔ promoted (amended) | [EXP-0767](../experiments/EXP-0767-rom1-client-routes/EXP-0767.md), [EXP-0808](../experiments/EXP-0808-gaps-town/) |

### MENU-516

Windows `evidence/nav/r1-rom1/q4-*.txt`.

- Classes. Mission Esc panel: table `L06202`. Objectives sheet: `L24496`, built over the message box `R1180`. Save: `L06376`. Each constructor ends in the base `R0758` (table `L03623`); slot `+0x30` is the frame painter `R0760`.
- Snap `R0707`: W = trunc((W-8)/96)*96+8, H = trunc((H-104)/64)*64+104, then centred on the screen.

| window | requested | drawn at 640x480 |
|---|---|---|
| Esc in a mission | (100,60)-(440,400) | 296x296 at (172,92) |
| Esc in the town | (100,100)-(440,340) | 296x232 at (172,124) |
| objectives (`0x420`, mission state only) | (32,0)-(608,500) | 488 wide; height from the text |
| Save | (100,30)-(600,450) | 488x360 at (76,60) |

- Objectives height. The body text starts at y 68 with 17 pixels per row (font pitch + 2). When the text fits, H = trunc((108+17r)/64)*64+104 for r rows. When it does not, the first height 488 stays and a scroll bar stands beside the text. Title: `dialogs.txt` row 68.
- Save window, relative to its corner, W = 488:

| control | rectangle | id, message |
|---|---|---|
| title (`dialogs.txt` 29) | (40,32)-(448,56) | 2 |
| name field | (40,68)-(448,92) | 1 |
| label (row 144) | (40,104)-(448,128) | 0 |
| file list | (40,128)-(424,263) | 3 |
| scroll bar | (424,128)-(448,263) | 10 |
| save button | (73,287)-(170,311) | 4, `0x478` |
| delete button | (195,287)-(292,311) | 6, `0x474` |
| cancel button | (317,287)-(414,311) | 5, `0x479` |

- The list's lower edge is 128 + 7 rows * 19 + 2 (font height 15 + 4). The buttons stand 24 below it.

**Confidence.** High for the classes, the snap and the arithmetic. Medium for the list's lower edge and the button rows: they use the font height 15 of `FAME-030`.

**Amends.** `MENU-ESC-010` (the drawn size), `MENU-ART-014` (the 44-pixel band). **Extends.** `MENU-127`, `MENU-ITEM-011`, `MENU-ITEM-012`.

**Amended.** EXP-0815. Row 144 of `dialogs.txt` is "Saved Games" in EN and "Сохраненные игры" in RU; row 31 holds the same words in both. Save (`R1221`) draws row 144 over its list (`L27994`) and gives row 31 to the list as its hint (`L27995`). Load (`R1220`) uses neither: row 24 stands over its list ("Load the Game", "Сохраненные игры") and row 25 is the hint. High.

### MENU-517

Windows `evidence/nav/r1-rom1/q3-*.txt`.

| bit of the receiver's cell for player X | texts | line |
|---|---|---|
| 3 set | 142, name, 143 | Player X is now in alliance with you |
| 3 cleared | 144, name, 145 | Player X is no more in alliance with you |
| 0 set | 148, name, 149 | Player X is now in war with you |
| 0 cleared | 146, name, 147 | Player X is no more in war with you |

- Client arm `L07805..L24497`: for each known player from 16 up whose `+0x30` bit 0 is clear. The two bits are tested apart, so one player can give two lines. Each line goes out for 0xbb8 ms and requests slot 15 at the effects volume, pan 0, priority 100.
- Sender `R0127`: the row of the receiving Player. Bit 3 of a cell is set when the other side's cell for the receiver has bit 1. So bit 3 tells that X has allied himself with the receiver, not the reverse.
- Command 0x45 (`L09393`) sends each Player whose cell in the changer's row changed his own row. An alliance given by A shows B the alliance line. Bit 0 of B's row does not follow A's enemy mark, so B gets no war line from it; if the same change drops A's alliance to B, B gets 144 and 145.
- A blow (`R0126`) sets bit 0 in each of the two cells that holds neither bit 0 nor bit 1 (`L00251`, `L00252`). For each cell it sets it sends that side, if its `Player+0x28` is 0, its row.
  Where both cells were set, each side reads that the other declared war.

**Confidence.** High for the message: the arm, the row builder and the two senders are read to their ends; the texts are rows 142 to 149 of `main.txt` of both installs. Medium for the first row, which joins the order of three messages.

**Unknown.** Whether an index at or above the client's count is met at a join; such an index is skipped (`L27913`).

**Extends.** `UNIT-673`, `SESS-DIPLO-025`, `ANIM-439`.

**Amended.** EXP-0808 Q18. A player who joins sees no line for the other humans: the announcement sets their cells to 0 (`AI-1307`) and the first row brings 0 again (Medium). Entry clears the cells of the other humans both ways. The update path `R0132` runs after a hero's death and writes 2 between that player and the Player `Self`, whose number is below 16; the client compares only from 16 up, so this gives no line.

## Network character page, connection pages and the chat line (EXP-0772)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-550 | ROM1 network character page: Enter accepts, or stores the name when a name field is open; Up and Down step one row, stop at the ends and are not blocked by the field; Escape only closes the field; Tab does nothing (Medium). | High / Medium | ✔ promoted | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md) |
| MENU-551 | ROM1 network character list: a press chooses the row under the pointer; a double click is one more press and opens nothing; an arrow moves the choice by one per press, without repeat; 14 rows show (Medium); an open field blocks all this. | High / Medium | ✔ promoted | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md) |
| MENU-552 | ROM1 character rename: only the Rename button opens the field. Enter writes the text into bytes 0x0c..0x2b of the same `.chr` file; Escape writes nothing; an empty name is accepted; the limit is pixel width, 11 to 49 characters (Medium). | High / Medium | ✔ promoted | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md) |
| MENU-553 | ROM1 character page buttons: Accept, Delete, Rename, Cancel. Delete removes the file at once, without a question. On New Character Delete and Rename do nothing and Accept starts a creation. A release outside the pressed button does nothing. | High | ✔ promoted (amended) | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md) |
| MENU-554 | ROM1 character page sounds: Accept, Delete and Cancel sound at the press, Rename only at the release. The press on Accept asks for `Click_Ok.wav` twice in a row; the second request is refused while the first plays, so one sound is started. | High | ✔ promoted | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md) |
| MENU-555 | ROM1 character files appear newest first, ties in Windows find order. Row 0 opens chosen. Played characters show a figure, card, gold and three counters. New Character has an empty sheet. | High / Medium | ✔ promoted (amended) | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md), [EXP-0822](../experiments/EXP-0822-unknown-rows/EXP-0822.md) |
| MENU-556 | ROM1 game list: rows hold the session name only, in byte order. A name "-COMPUTER-" would stand first, but no server start read adds the dashes (Medium). The second list holds the chosen game's players; the chosen name survives a search. | High / Medium | ✔ promoted (amended) | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md) |
| MENU-557 | ROM1 Escape: in the game list it only stops a running search (Medium). The serial, address and phone pages return to Select Connection, which, like the map dialog, takes it as Cancel. The page with two fields has no caller found. | High / Medium | ✔ promoted (amended) | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md) |
| MENU-558 | ROM1 remembers connection kind, address and serial settings in memory at each page's Ok, before the connection is tried, and asks the registry to store them at exit or a cutscene. Windows of the NT line refuses that write (Medium). | High / Medium | ✔ promoted (amended) | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md), [EXP-0805](../experiments/EXP-0805-families-a/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-559 | ROM1 chat line: unsent text is lost when the line closes, and the line opens empty. Up brings back all rows of the last message sent, one message only. Enter on an empty line clears that memory. | High | ✔ promoted (amended) | [EXP-0772](../experiments/EXP-0772-mp-pages/EXP-0772.md), [EXP-0805](../experiments/EXP-0805-families-a/) |

### MENU-550

Windows `evidence/nav/r1/{key,back,fwd,sel,keysw}.txt`, `r2/*.txt`, `r3/{init,build,vt-page}.txt`, `r6/{edkey,edchar}.txt`, `r7/edkeytail.txt`, `r29/pkey.txt`.

| Key | No field open | Field open |
|---|---|---|
| Enter | sends 0x445, the message of the Accept button | the text goes to `L24533`, the field closes (`MENU-552`), the page stays |
| Escape | nothing | the field closes, nothing is written |
| Up, Down | the row before or after is chosen | the same; the field stays at the screen place where it was opened |
| others | nothing in the list | the field takes the characters, Backspace, Delete, Home, End, Left and Right |

- Routing. `R0390` gives a key to the focused child, then to every child, then to the page's own slot, and stops at a nonzero answer. The list routine is
  `L24534`. The sheet and the buttons answer 0 (`R1248`).
- Ends of the list. `L24535` does nothing on row 0 and `L24536` nothing on the last row; both still answer 1. There is no jump to the other end. The top row `+0xa0`
  moves only when the chosen row would leave the visible part.
- Field open. The field's own key slot `R1260` answers 0 for Enter, Escape, Up and Down, and the list routine does not test the open flag `+0xd8` for Up and Down. So the
  choice moves below the open field, and Enter then stores the text for the row chosen now. On the last row, New Character, no file is read, so the last file read
  before it gets the text.
- Escape. The list answers 0 in both cases and the page's own slot is `R0717`, which knows Tab and the arrows only. The page stays.
- Tab. The character pane, table `L00722`, is a child of the page. Its key slot `R1249` answers 1 for Tab, and with bit 0x200 or 0x400 of `frame+0x3dc` it does nothing else.
  The page is shown with bit 0x400 (`MENU-168`).

**Confidence.** High for the keys of the list and the field. Medium for Tab and for Escape beyond the page: that the pane is an active child in this state rests on the
page's opening code, and the frame's own key handlers were not read here.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the pane's constructor, key slot and Tab (r28, r29).

**Unknown.** Nothing the question asks.

**Amends.** `MENU-171` (Escape on the character page).

### MENU-551

Windows `evidence/nav/r1/{hover,press,rel,rowat,arrows,layout}.txt`, `r4/dbl.txt`, `r7/listpaint.txt`, `r26/pics.txt`, `r27/p-*.txt`; `evidence/assets.txt`.

- Press `L24537`: a row becomes the chosen one through `L24538`; a press on the chosen row applies it again. The double-click slot `L24539` calls the press.
- Arrows, page coordinates: up (120,0)-(200,60), down (120,392)-(200,444). A press steps the choice by one row, as the keys do (`MENU-550`). No timer is used, so a held arrow
  makes one step.
- Rows: x 56..262 of the list and 236 pixels high from y 56. The height of a row is that of font 4, so 236 / 16 = 14 rows are visible.
- The row under the pointer is drawn in the hover colour; the chosen row has a bar behind it.

| Picture, `interface\chrgen\loader\` | Size | Shown |
|---|---|---|
| `CenterArea.bmp` | 320x480 | always |
| `up\shine.bmp` | 80x60 | pointer on the up arrow, button up |
| `up\shine_on.bmp` | 80x60 | up arrow pressed |
| `down\shine.bmp` | 80x52 | pointer on the down arrow, button up |
| `down\shine_on.bmp` | 80x52 | down arrow pressed |

- An arrow picture shows only while the row in that direction exists. Without it the arrow is only what `CenterArea.bmp` holds.

**Confidence.** High for the presses, the rectangles and the pictures. Medium for 14 rows: the list takes the height of font 4 by its slot +0x24, and that this slot answers the first
glyph record's height, 16 in both installs, rests on `SPR16A-FONT-018`.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the five picture names and their loader (r26, r27).

**Extends.** `MENU-168`.

### MENU-552

Windows `evidence/nav/r1/{open,close,rename}.txt`, `r4/editctor.txt`, `r6/*.txt`, `r7/insert.txt`, `r26/{cwrite,cseek}.txt`, `r30/copen.txt`; `evidence/assets.txt`.

- Opening. `L24540` has one caller in a census of direct calls and aligned address dwords, the Rename arm `L24541`. The last row, New Character, gets no field. The field starts with the row's present name.
- Accepted characters. `R1267` inserts a character from 0x20 up while text width + 8 is less than the field width 206. Font 4 has advances of 4 to 17 pixels in both installs,
  which gives 49 characters of the narrowest and 11 of the widest kind. No count of bytes is tested.
- Enter. `L24533` copies the text into the object at `+0x10` and into the list, opens `game%04d.chr` for writing without creating it, seeks to 0x0c and writes 32 bytes. Every other
  byte stays; the file is neither renamed nor made anew.
- Later order. The write renews the file's time, so the character stands first when the list is built again (`MENU-555`).
- Empty text. No test stops it; the name is then empty.
- Escape closes the field without a write. While it is open the list ignores the mouse and the four buttons do nothing, so a click elsewhere leaves it open. Closing the page drops the text.
- A text of 32 bytes or more overwrites object fields behind the name, and the 32 bytes in the file have no end mark.

**Confidence.** High for the instructions, the file offset and the count. Medium for 11 to 49: it is computed from the font tables, not typed in a run.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the write of 32 bytes, the seek, and the opening without creation (r26, r30).

**Unknown.** The file after a real rename, and what a name without an end mark does at the next reading. Run: EN original, one stored character; copy its `.chr` file, rename it to
"Ab", compare the two files; then rename it to 40 letters "i", leave the page and open it again.

**Extends.** `HERO-241`.

### MENU-553

Windows `evidence/nav/r3/{btn*,ok*,msg,cancel,pagehover,teardown,router}.txt`, `r7/delete.txt`; captions `evidence/assets.txt`.

| Region | Caption row of `main.txt` | On release |
|---|---|---|
| 0 | 238 "Accept" | 0x445: a stored character goes on, the last row starts a new one (`HERO-240`) |
| 1 | 240 "Delete" | `L24542` calls `DeleteFileA`; no box is built |
| 2 | 241 "Rename" | opens the name field (`MENU-552`) |
| 3 | 78 "Cancel" | 0x446 (`MENU-171`) |

- Conditions. All four do nothing while a name field is open. On the last row Delete and Rename do nothing. The painter `L23950` has no disabled look.
- After Delete the same index is chosen: the next character, or New Character when the last stored one went.
- `R2115` acts only when the region of the release is the region of the press. Another release changes nothing. Leaving the button area with the button held
  clears the remembered region (`L24543`), so coming back and releasing does nothing either.
- Row 239 "Reset" captions none of these four regions.

**Confidence.** High: the press, release and painting routines were read to their ends, and the delete routine holds the call and no message box.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the import name `DeleteFileA` (r26).

**Extends.** `HERO-240`, `MENU-168`.

**Amended.** By `MENU-590`: a release elsewhere inside the button area does nothing but keeps the press stored, so the button shows its pressed picture when next pointed at (Medium).

### MENU-554

Windows `evidence/nav/r3/{sounds,btnpress,btnrel}.txt`, `r8/{playing,start}.txt`.

| Region | Press, `R2114` | Release, `R2115` |
|---|---|---|
| 0 Accept | `Click_Ok.wav`, `+0x88`, asked for twice (`L13048`, `L13049`) | none |
| 1 Delete | `Delete.wav`, `+0x90` | none |
| 2 Rename | none | `Rename.wav`, `+0x8c` |
| 3 Cancel | `Undo.wav`, `+0x94` | none |

- Both requests of region 0 give the same sound object with the same arguments. Each stands behind `R1476`, which answers nonzero while a buffer of that object plays. The second one
  starts the sound only when the first start failed.
- The press tests neither the open name field nor the chosen row. So the three press sounds also start when the button then does nothing.
- `Rename.wav` also starts on New Character, where no field opens. It does not start while a field is open.

**Confidence.** High for the calls, their arguments and the guard.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the four sound file names (r29).

**Unknown.** What is heard. Run: EN original with sound, character page, one short click on each button, sound output recorded.

**Extends.** `MENU-553`.

### MENU-555

Windows `evidence/nav/r1/{reset,sel}.txt`, `r3/{init,setsel}.txt`, `r7/{rebuild,fname}.txt`, `r8/*.txt`, `r9/*.txt`; captions `evidence/assets.txt`.

- List. `L16632` reads `game????.chr`, keeps files with the tag `AlCh` and the mode dword `+0x6c` equal to `frame+0x3b8`, and inserts by `CompareFileTime` on the last write time, newest
  first. The last row is `main.txt` row 120 "New Character". A row shows the name only.
- Opening. `L24544` chooses row 0, the newest character, or New Character when there is none.
- Choosing. `R0592` reads the file into the object at `frame+0x420` and into the preview drawable; the character pane shows the figure with the stored items.
- Sheet `R2017`, for a stored row with flags bit 0 clear: the unit card `R0877` and four numbers.

| Object field | File | Caption row of `main.txt` |
|---|---|---|
| `+0x78` | `+0x8c` | 89 "gold" |
| `+0x7c` | `+0x90` | 244 "Monsters Killed" |
| `+0x80` | `+0x94` | 245 "Players Killed" |
| `+0x84` | `+0x98` | 246 "Died" |

- A character that was created and never played (flags bit 0 set, `HERO-241`) shows its figure and an empty sheet.
- New Character hides the figure and leaves the sheet empty.
- Hover. `L24545` asks the unit card's text routine `R0916` with x - 12 and y - 238. That gives the card's texts, on an empty sheet too.
- Damaged file. A file without the tag or with another mode is not listed. `R0592` tests neither the tag nor the count of bytes read.

**Confidence.** High for the order, the row at opening, the four fields and the empty cases. Medium that the hover texts appear on an empty sheet: no gate was found in the two routines
read, and the end of `R0916` was not read.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the wildcard and the import name `CompareFileTime` (r26).

**Unknown.** What a shortened file shows. By the code, fields behind its end keep the values of the character read before. Run: EN original, two played characters; cut the older file to
0x100 bytes, open the page, choose the newer row, then the older, read the figure and the four numbers.

**Amends.** `MENU-168` (its Unknown on the rows), `HERO-247` (the three scalars).

**Amended.** ROM1 keeps equal write times in Windows enumeration order. At L28082 CompareFileTime(new, kept) must return at least 1 to stop the scan. Both name arrays use the resulting index. High for this reading. See EXP-0822, question 1.

### MENU-556

Windows `evidence/nav/r10/*.txt` to `r16/*.txt`, `r18/edkey2.txt`, `r30/{nm1,nm2,setrow,eq}.txt`; captions `evidence/assets.txt`.

- Captions of `dialogs.txt`: 142 "Create or Join Game", 82 "Available games", 83 "Games", 84 "Players list", 85 "Players", 86 "Create" (0x44e), 87 "Join" (0x44f), 1 "Cancel" (0x446). The
  "Games" button sends 0x450 and searches again.
- Search. `L24546` enumerates the sessions; `L24547` keeps each GUID once. The time given is 1500 ms for kind 3, 300 ms for kind 2, 60000 ms for kind 1 and the driver's own for kind 0.
- Order. `L24548` puts a name equal to "-" + computer name + "-" first and compares the others with `strcmp`: byte order, capitals before small letters.
- Own computer. The starts read pass `frame+0x430`, the character's name, or for the Server button the computer name or the `-session` value; none of these starts adds dashes, and the text itself was not tested for them. So by these starts a game on the own computer has no place of its own.
- Second list. `R1607` enumerates the players of the chosen session; each row is a name. It stays empty for kind 4.
- After a search `L24549` chooses the row with the former name; without one it chooses row 0.
- Nothing found. The list is empty, Join is disabled and no routine read puts up a text. For kinds 0 and 1 a waiting box stands during the search (163 "Connecting...", 119 "Dialing now. Please wait..."),
  then a box with 124 "Game not started."; a game that is found is joined at once.

**Confidence.** High for the comparison, the rows, the captions and the empty case. Medium that no game bears the dashed name: the name argument at `L24550` was not read, and another
program's session can bear any name. Medium that this is the page of `MENU-170`: its constructor `L17936` was not read here.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the import name `GetComputerNameA`, two server starts, the row setter and the list comparison (r26, r30).

**Unknown.** The picture. Run: two EN originals on one LAN, one game of each, both lists captured before and after a second search.

**Extends.** `MENU-170`, `UNIT-440`.

**Amended.** By `SESSION-475`: with two games of one name a search chooses the last row of that name.

### MENU-557

Windows `evidence/nav/r2/{keydlg,keybase}.txt`, `r3/router.txt`, `r10/esc.txt`, `r17/*.txt`, `r18/*.txt`, `r19/*.txt`, `r20/*.txt`, `r23/{pages,connpage}.txt`.

| Page, table | Escape sends | Result |
|---|---|---|
| game list, `L24551` | 0x47b | calls `L24552`; the page stays |
| Select Connection, `L24553` | 0x446 | its Cancel (`MENU-171`): character page, main menu in phase 3 |
| serial, `L06386` | 0x446 | posts 0x451: Select Connection |
| phone, `L06384` | 0x446 | posts 0x451 |
| address, `L24554` | 0x446 | closes the connection, posts 0x451 |
| map dialog, `L06390` | 0x446 | ends the map search, posts 0x45c (`MENU-171`) |
| two fields, `L06364` | 0x446 | would post 0x421 |

- `R0818` turns Escape into 0x446 for the page's own event slot. The fields, lists and buttons of these pages answer 0 for Escape, so the focus does not matter.
- `L24555` sends 0x47b instead, and `L24556` answers it with a call of `L24552`. The search `L24557` makes an event at `+0x194`, waits on it in steps of 10 ms and clears
  the handle at its end. Its Cancel does leave the list: 0x455 for kind 1, 0x454 for kind 0, 0x453
  for kind 3, 0x451 otherwise.
- The constructor `L24558` of the two-field page has no direct call and no address constant in the image (`r18/two-callers.txt`).
- After the map dialog 0x45c leads on by phase and kind (`MENU-169`).

**Confidence.** High for the messages and the arms. Medium that `L24552` sets the search event: its body was not read in this evidence. Medium for the page the player lands on where it rests on `MENU-169` and `MENU-171`, and that the two-field page is never shown: a
computed call is not excluded.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the import names of the event, the wait and the clock behind the search (r26).

**Unknown.** Escape on the creation pages was not a question here.

**Amends.** `MENU-171` (its Unknown on Escape).

**Amended.** `SESSION-381`: `L24552` was read. It sets the event `+0x194` of the search, so "it only stops a running search" is High.

**Amended.** By EXP-0783: the message slot of the two-field page, `L24889`, would on 0x445 copy its children 2 and 3 into the buffer its field `+0x78` points to, at 0 and at 0x100, post 0x425 (New Game) and then 0x421; on 0x446 it would post 0x421 and copy nothing. Its only reference is the page's own table, so it runs as little as the page (Medium, as before). Which texts the two fields hold was not identified.

### MENU-558

Windows `evidence/nav/r21/*.txt`, `r22/*.txt`, `r23/{connpage,addredit,conncombo,lastip-frame}.txt`, `r26/i-{query,set,open}.txt`.

| Value | Memory | First run | Set at |
|---|---|---|---|
| `lastprotocol` | `frame+0x354`, 4 bytes | 0 | Ok of Select Connection |
| `comportsettings` | `frame+0x384`, 20 bytes | 1, 14400, 0, 0, 4 | Ok of the serial page and the phone page |
| `lastip` | `frame+0x398` | empty | Ok of the address page |

- `lastprotocol` is the number of the row in the list shown, not the kind. The list leaves out kind 4, and kinds 0 and 1 in phase 3, so a number stored on one path can mean another kind on
  the other. A number past the end becomes the last row.
- Moments. `R1984` stores the values; its callers are the teardown `L12953` and `L12943` before a cutscene. A connection that fails is remembered as well.
- The read routine does not test the type of a stored value, and the answers of the queries are ignored. A shorter `lastprotocol` fills the low bytes, a shorter `comportsettings` replaces the first
  bytes; a longer one is refused by the query and the default stays.
- `lastip`. `L24559` passes a size variable that it never sets. Its caller runs the serial query `L24560` directly before, with the same stack depth, so the variable holds that query's
  size, 20. An address of up to 19 characters comes back, which covers every dotted address; a longer host name does not.

**Confidence.** High for memory, first values, order of the calls and the unset variable. Medium for the size 20: it rests on the stack slot being the same and on the serial query leaving
20 there. Unknown for the registry write: the key is opened with read access (`MENU-318`, `MENU-426`).
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the registry import names, including the open that gives read access (r26).

In one EN run on Windows 11 a changed music volume did not reach the key (`MENU-426`).

**Extends.** `VIDEO-077`, `MENU-498`.

**Amended.** EXP-0805 adds the following ROM1 entry points. The settings helpers distinguish binary serial data, a protocol dword and a terminated address. The address page keeps its sixth argument at +0x78.
EXP-0810. The key is opened for reading only (`MENU-318`). On Windows of the NT line the address page shows the registry's old value after a restart, on 95 and 98 the last one confirmed.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27087 | Initialize five dwords to 1, 14400, 0, 0, 4 | 2 (L24560) | - |
| L27088 | Submit comportsettings as type 3, 20 bytes | 1 (R1984) | - |
| L27089 | Zero destination and request four bytes of lastprotocol | 1 (R1985) | - |
| L27090 | Submit lastprotocol as type 4, four bytes | 1 (R1984) | - |
| L27091 | Copy address to stack, submit lastip as type 1, length plus one | 1 (R1984) | - |
| L27092 | Request text indices 0x95 and 0x74, call R1180, install L24554, set +0x78 | 1 (473110) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The key pointers, imported query and setter and explicit sizes distinguish the directions. These requests do not settle registry acceptance.

### MENU-559

Windows `evidence/nav/r24/{clear,settext,rowsout,keep,back,key,char,blink,openchat,closechat}.txt`, `r26/chatsw.txt`.

- Opening. `R1254` calls `L24561`, which empties the rows `+0x70` and the text `+0x84` and sets the recipient index to -1.
- Enter. `R1255` adds a non-empty text to the rows, `L24562` copies the rows to `+0x5c`, and 0x445 closes the line.
- Escape sends 0x446. Nothing is copied, so the text is gone and the earlier message stays in memory.
- Up. `L24563` puts all rows of `+0x5c` back; the last one becomes the text under the caret.
- A new message replaces the memory. Enter with no text copies zero rows and so clears it.
- Caret. `L24564` turns the "_" on or off when more than 500 ms have passed.

**Confidence.** High: every writer of `+0x5c` in the panel's routines was read. A writer outside them was not searched for.
Read past the preregistered window limit (plans r26 to r30, `AMENDMENT.md`): the key table of the chat line, so which key reaches which arm (r26 `chatsw`).

**Extends.** `MENU-087`.

**Amended.** EXP-0805 adds the following ROM1 entry points. The chat painter uses a temporary for the current text. It selects a distinct first-row routine even when there are no preceding rows.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27093 | Run R2023, then delete self on bit 0 | 0 | L06361+0x4 |
| L27094 | Convert argument through R0473, assign +0x84 and release temporary | 0 | L06361+0x44 |
| L27095 | First row via L24645, later rows via renderer +0x14. With +0x9c set combine +0x84 with underscore for drawing. With no earlier row draw current via L24645 | 0 | L06361+0x2c |
| L27096 | Run L27097, then delete self on bit 0 | 0 | L26015+0x4 |
| L27098 | Clear +0xc0 of the object returned via +0x7c and own +0x16c, forward argument to R1228 | 0 | L26015+0x84 |
| L27099 | Pass all three arguments to R0716 | 0 | L26015+0x48 |
| L27100 | Transfer to R1311 only when +0x16c is nonzero | 0 | L26015+0x2c |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The two paths join on the temporary. Only the nonzero flag arm passes character 0x5f. This does not measure blink timing.

## Selection frame, command panel, spell book, help text and diplomacy list under the mouse (EXP-0771)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-542 | ROM1 selection frame: the pointer is confined to the map view, whose bottom becomes the top of the spell book if open, else of the pack if open. Button up, both toggles and any panel restore the older clip; the focus handlers do not. | High / Medium / Unknown | ● active | [EXP-0771](../experiments/EXP-0771-mission-screen/) |
| MENU-543 | ROM1 command panel: a mouse move with the left button down is a press. Attack, Move, Defend, Cast, Swarm and Patrol arm once per entry; over Guard, Stand Ground, Retreat each move orders again. Right up cancels, right down is idle. | High / Medium | ● active (amended) | [EXP-0771](../experiments/EXP-0771-mission-screen/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| MENU-544 | ROM1 spell book: a move with the left button down picks each available cell it crosses, one with the right button down clears the choice. A double click is a press. Of these events only moves go on to the map view. | High | ● active (amended) | [EXP-0771](../experiments/EXP-0771-mission-screen/), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |
| MENU-545 | ROM1 help text: a held left button moves it a line per repeat, up in the upper half, down in the lower. Only the two help builders call its enabler, when a scroll bar is needed; tips do not (Medium: writers of `+0x90`). Real rate: Unknown. | High / Medium / Unknown | ● active | [EXP-0771](../experiments/EXP-0771-mission-screen/) |
| MENU-546 | ROM1 diplomacy: above 8 rows (font line: Medium) it scrolls. A row click only selects. Hidden rows' boxes are not drawn, but the first row below still takes clicks (same Medium font line). Enemy and alliance exclude. No key acts (Medium). | High / Medium | ● active (amended) | [EXP-0771](../experiments/EXP-0771-mission-screen/) |

### MENU-542

Windows `evidence/nav/q1-*.txt`; import and call census `q1-abs-clip.txt`, `q1-callers.txt`; message maps `evidence/scan/msgmap.tsv`.

- Rectangle. The start of a frame `L22931` calls `R2110`. It copies the map view's rectangle (`[+0xd0]+8`). If the book is open (`R0317`, tested first) the bottom is
  the top of the book window (`[+0xec]+0xc`). Only if not, and the pack is open (`R0380`), it is the top of the pack window (`[+0xe8]+0xc`). Then it calls `ClipCursor`.
- Numbers. H is the bottom of the map view. The pack lies at H-90..H. The book lies at H-85..H alone and at H-175..H-90 with the pack open (`R0382`, `R0381`,
  `R0383`). At 640x480, view (0,0)-(480,480) by `SESS-VIEW-028`:

| Open | Bottom | Rectangle |
|---|---|---|
| nothing | H | (0,0)-(480,480) |
| pack | H-90 | (0,0)-(480,390) |
| book | H-85 | (0,0)-(480,395) |
| both | H-175 | (0,0)-(480,305) |

- The older clip. `L24565` stores `GetClipCursor` in `+0x6c0` at the program's start (`L24566`) and after each mode set (`L24567`, `L24568`). `R0111` puts it back.
- Who restores. `R0367` ends a frame and has ten call sites. Six call `R0111` next: the pack toggle, the book toggle, the left button up (`L24569`), the shop
  (`L24570`), the documents (`L24571`) and `R0361`, the one door of panels over the screen (`L01490`, 19 callers, the two outcome pages among them). The two
  toggles also finish the selection at the pointer's last place (`R0211`).
- Who does not. The pack's double click, a move over the pack, over the right column and over the book end the frame and leave the clip. The clip itself keeps the
  pointer off these four places while a frame lasts.
- Another program. The two focus handlers `R0221` (message 7) and `R0230` (message 8) are read whole. They touch neither the clip nor the frame flag `[L00210]`. The
  message maps hold no entry for messages 6 and 0x1c of the game's own code.

**Confidence.** High for the rectangle, the order of the tests, the six restores and the focus handlers. Medium that no other code changes the clip during a frame: of the five
direct uses of the two import slots, `L24572` reads the clip, `L24573`, `L24574` and `L24575` are the frame's set and restore, and `L24576` (in `L01321`) also sets it,
to (0,0) through the two sizes `+0x6c`, `+0x70` of the entry of table `+0x910` that its argument names, read here as the display mode's width and height (`q1-modeclip.txt`); when
`L01321` runs was not read; a call through a copied pointer was not excluded.

**Unknown.** The clip after a switch to another program and back. Run: EN original, 640x480, mission 10, hold the left button on open ground, press Alt+Tab, come back with
Alt+Tab, still holding; read `GetClipCursor` in each state and `[L00210]`; then release the button and read again.

**Extends.** `SESS-INPUT-037` (it names the rectangle without its numbers), `SESS-VIEW-028`.

### MENU-543

Windows `evidence/nav/q3-*.txt`; table `L01177` in `q3-vtable.txt`.

| Event | Routine | Effect |
|---|---|---|
| move, left button down | `L24577` | the press `R0101`, then 0 |
| move, no button | `L24577` | nothing |
| repeat 0x400 of a held button | `R1888` | nothing |
| double click, left | `L24578` | the press |
| right down, right double click | `L24579`, `L24580` | consumed, nothing |
| right up | `L24581` | sends 0x405 to the map view |

- The press does nothing while an item is held or while the panel's `+0x68` is 0. It looks for the enabled cell under the point. The cell that is already current (`+0x60`)
  does nothing. Cast is refused while the book is open. Any other enabled cell becomes current and is sent as 0x40c. A point on no enabled cell sets -1 and sends -1.
- 0x40c reaches `R0097` with the cell plus 1 (`L01237..L24507`). Guard, Stand Ground and Retreat (3, 7, 8) give their order at once and send 0x40b back; that sets
  `+0x60` to -1. The next move inside the same button is again a new cell, so it orders again.
- The other five buttons keep `+0x60`, so they arm once per entry. A drag across the panel leaves the last armed mode in force.
- Leaving all cells clears the highlight but not the armed mode, except that Cast closes the book.
- 0x405 goes to `R0318`. An armed mode is cleared (Cast also closes the book); with none armed the selection is cleared.

**Confidence.** High for the seven slots, the press, the route and the return of 0x40b. The effect of a repeated order is in `MENU-731`.

**Unknown.** How many moves Windows delivers while the pointer crosses a button. Run: EN original, mission 10, select two men, hold the left button on Move and drag slowly over
Guard; count the commands 0x17 sent.

**Amends.** `AI-PANEL-158` (its Unknown, the path from 0x40c to `R0097`). **Extends.** `AI-PANEL-053`, `AI-PANEL-123`, `MENU-COMBAT-019`.

**Amended.** `MENU-731` reads the effect of a repeated order: it clears the pending orders of the group, so it is not without effect.

### MENU-544

Windows `evidence/nav/q4-*.txt`; table `L16050` in `q4-vtable.txt`.

| Event over the book | Routine | Effect | Passed on |
|---|---|---|---|
| move, left button down | `L24582` | the press `R1209` | yes |
| move, right button down | `L24582` | choice `+0x60` = -1 | yes |
| repeat 0x400, double click | `L24583`, `L24584` | the press | no |
| right down, right up | `R1194`, `R1195` | choice = -1 | no |
| right double click | `L24585` | nothing | no |

- The press takes the cell under the point. It is stored only when it is a cell and its spell is available (bit in `view+0x148`); otherwise the earlier choice stays. So a drag
  with the left button picks each available cell it crosses, and covers keep the last one.
- A move also ends a selection frame if one is open.
- The move returns 0, so the router `R0390` offers it to the map view's own slot `R1680`. That routine acts only while the right button is down: it sends 0x406 and pans.
- A press of the map's right button sets a capture (`L24586`); one on the book does not.

**Confidence.** High for the book's handlers and what they return. A drag with the right button that begins on the book pans the map (EXP-0815): the start point
`[L01257]`, `[L01258]` stands still while the button is down (`R0370`).

**Unknown.** Closed by EXP-0815, below.

**Extends.** `AI-1282`, `MENU-065`, `AI-INPUT-127`.

**Amended.** EXP-0815. The pan is followed to the picture. The book answers 0 to the move, the map view's own slot `R1680` takes the distance from the start point, `R1677` clamps it, and the painter adds it to the corner of the view (`L27996`). High for the path; it was not seen in a run. How such a pan ends: `MENU-749`.

### MENU-545

Windows `evidence/nav/q5-*.txt`; table `L06234` in `q5-vtable.txt`.

- The press on the text does nothing (`L12176`). The repeat 0x400 reaches `L24587`. It acts only with the left button down and `+0x90` not 0.
- A point below the middle of the text box moves the text one line down (`R0784`). A point on or above the middle moves it one line up (`R0783`), while the current line is
  above 0. `R0730` holds the line between 0 and the last full page.
- The current line starts at -1, so the first step down gives line 0 and shows no change (`MENU-078`).
- Repeat. The cursor poll sends 0x400 when more than 150 ms passed since the last mouse message, then when more than 66 ms passed since the last repeat (`MENU-412`). A mouse
  move restarts the 150 ms.
- Enabled by `R1184` alone. It sets `+0x90` and adds the scroll bar when the lines do not fit the box. It has two direct callers (`q5-callers.txt`): the titled panel
  (`L23034`) and the help body (`L23035`). Both constructors of the class leave `+0x90` at 0. The tips window and the event dialogue build the class without this call, so a
  held button does nothing there.

**Confidence.** High for the direction, the step, the guard and the two direct callers. Medium that nothing else writes `+0x90`, so that no other window scrolls this way: its
writers were not censused. Medium that no other class with this slot serves a scrolling text: the slot was followed for table `L06234` only.

**Unknown.** The rate in play, since the poll has no rate of its own. Run: EN original, F1 in a mission, hold the left button in the lower half for 5 seconds without a move; count
the lines passed.

**Extends.** `MENU-412`, `MENU-078`.

### MENU-546

Windows `evidence/nav/q6-*.txt`; tables `L24588` (list) and `L06340` (box) in `q6-vtable.txt`, `q6-box.txt`; the box press `L06426` in `q6-boxpress.txt`, its slot `+0x20`
(`R0772`) in `q6-boxslot20.txt`.

- Rows. The pitch is the font line, at least 24, plus 8: 32 pixels. The panel is (30,0)-(610,480) and has a title and a column line, so its body is 300 high. The base
  constructor rounds that to 15 font lines and 2 pixels, 287 (font line 15 by `MENU-079`). 287 / 32 gives 8 visible rows.
- Scroll bar. `L24589` runs once when the panel is built. It adds a bar 24 wide and narrows the list by 26 when rows times pitch exceed the height, so from 9 rows on.
- Row click `L24590`. It stores the row under the point as selected (`+0x88`), paints and moves the bar. A drag with the left button repeats it. No box and no relation
  changes. The line buttons of the bar move the selection by one row.
- Hidden rows. `L24591` places the three boxes of each row at 32 times its distance from the top row and marks rows outside the visible ones with flag 0x20. The paint
  skips flag 0x20 (`R0366`). The router and the box's press `L06426` do not look at it.
- The strip left under row 8 is 31 pixels high and a box is 24 high, so the boxes of the first hidden row below lie whole inside the list: not drawn, no text, but a click
  toggles them. A row above the top lies outside the list and gets nothing.
- Exclusion. `L24592` takes the box's message 0x46d. With both Enemy and alliance of a row ticked it clears the one that was not clicked. Silence stands alone.
- Keys. The list's key slot is an empty stub (`L24593`). A box acts on Space and on the arrows only while it holds the focus (flag 4). Tab gives the focus to children of
  the panel, and the boxes are children of the list.

**Confidence.** High for the pitch, the bar, the row click, the flag, the click test and the exclusion. Medium for the numbers 287 and 8 (the font line is an older claim's) and
for the keys: a direct setter of a box's focus flag was not excluded.

**Unknown.** Nothing the question asks. Run that settles the hidden click: EN original, a hosted game with nine or more listed players, F3, click 12 pixels under the last visible
row's Enemy box, scroll down and look at the box of row 9.

**Amends.** `AI-1611` (its Unknown on one box clearing another). **Extends.** `AI-1612`, `MENU-079`, `MENU-501`.

**Amended.** By `MENU-645`: a line button of the bar moves the first shown row together with the selection, and stops at the count less the rows shown. The knob and the page buttons do the same.

## Main menu sound, the hall button and dragging over controls (EXP-0769)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-532 | ROM1 main menu: `Ok.wav` is requested on a left press with no Shift, Ctrl or other button over any of its eight regions, disabled too. Release or drag into a region requests nothing. An accepted release closes the menu and stops the sound. | High / Medium | ● active (amended) | [EXP-0769](../experiments/EXP-0769-rom1-menus-town/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| MENU-533 | ROM1 hall of fame, Ok: no picture unless the pointer is on it; the off picture under the pointer, the on picture with the left button down there. A press there plays `Ok.wav`. A release there closes, wherever the press was. | High / Medium | ● active | [EXP-0769](../experiments/EXP-0769-rom1-menus-town/) |
| MENU-534 | ROM1: dragging onto a radio group with the left button down selects the row under the pointer, again at every move, as if pressed (delivery Medium). A check box ignores the drag. In Game Options nothing is stored before OK. | High / Medium | ● active | [EXP-0769](../experiments/EXP-0769-rom1-menus-town/) |

### MENU-532

Windows `evidence/nav/r1-rom1/q3-*.txt`. The file is `SFX\ChrGen\Ok.wav`, holder menu `+0xc0`.

- Press `R2119` runs the hit test `R1148` and then tests the latched region `+0xe0`. When it is not -1 and the sample is not sounding,
  it requests it with the effects volume `[L02733]`, no loop, priority 0x80 (`L24594`..`L13073`).
- The mask of disabled regions `+0xe4` is not read there. Only the release tests it (`MENU-364`).
- The move `R2330` and the release `R0820` have no request.
- An accepted release posts the command and calls the leave slot `L23049`, whose `L24595` stops the sample and frees it. The sound is
  heard from the press to the release at most.

**Confidence.** High for the place of the request and for the stop. Medium for "is cut in play": no run was made.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-340`, `MENU-364`.

**Amended.** `MENU-729`: with Shift or Ctrl held the press asks for no sound; with Alt it does.

### MENU-533

Windows `evidence/nav/r1-rom1/q4-*.txt`. The rectangle is `+0xa8` = 0x230, 0x1a0, 0x25c, 0x1c0. `+0xbc` is `Ok_l_off.bmp`, `+0xc0` is
`Ok_l_on.bmp`, `+0xc4` is the picture the paint shows; 0 shows none.

| Event | Point inside | Point outside |
|---|---|---|
| move `R2340`, left button up | off picture | none |
| move, left button down | on picture | none |
| press `R0814` | on picture; `Ok.wav` when it is not sounding | none |
| release `R0815` | closes with message 0x445 | nothing |

- The release tests only its own point. A press elsewhere that is let go over Ok closes the page. A press on Ok that is let go elsewhere does
  nothing.
- The close runs the leave slot `L24596`, whose `R2341` stops the sound.
- Enter closes the page through the zero-size button (`FAME-031`), without a picture and without a sound.

**Confidence.** High for the pictures, the tests and the request. Medium for the sound being cut at the release: no run was made.

**Unknown.** What the background `hall.bmp` shows at the place of the button while no picture is drawn; it was not opened.

**Extends.** `FAME-031`.

### MENU-534

Windows `evidence/nav/r6-rom1/q11-*.txt`; the options handler `evidence/nav/r8-rom1/q11-option-end.txt`.

- Radio group, table `L13387`. The move slot `L24597` calls `L24598`. With bit 0 of the flags clear it only sets the hover mark. With it set it
  calls the press slot `R2151`, which stores the row under the pointer, repaints and sends 0x46d to the parent.
- There is no test of where the press was and none for "same row". Each move message sends 0x46d again, also inside one row.
- Check box, tables `L06340` and `L12175`. The move slot `L12186` does not read the button flag. It sets the hover mark and changes no bit. So
  a drag onto the box, or from one row to the next, leaves the setting as it was; only the press toggles.
- The drag reaches a group only when no other control holds the capture; a slider that is dragged keeps the moves (`MENU-401`).
- Game Options copies its controls to the settings at 0x445 only (`R1226`). A row chosen by a drag is lost with Cancel, as a pressed one.

**Confidence.** High for the slots. Medium for the delivery of the moves to the group after a press outside: the router was read, no run was made.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-123`, `MENU-124`, `MENU-073`.

## Words after a hero's fall and the controls of the outcome pages (EXP-0773)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-564 | ROM1 network map: no line names the death of a player's primary hero (Medium). The teardown exports the hero; a client, and a host who plays (Medium), then sees main.txt row 203 "Your character is saved", grey, 30 seconds. | High / Medium | ✔ promoted (amended) | [EXP-0773](../experiments/EXP-0773-left-rows-1/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |
| MENU-565 | ROM1 outcome pages: a loss has Exit at (137,228) and Load at (137,252), 366x24; a win has Victory at (212,240) and Continue at (212,264), 208x24. Esc is Load or Continue, and on the loss page it works with no save. | High / Medium | ✔ promoted (amended) | [EXP-0773](../experiments/EXP-0773-left-rows-1/) |

### MENU-564

Windows `evidence/nav/r1-rom1/q1-*.txt`.

- Teardown `R0208`: for the actor in `Player+0x34` it adds 1 to `Player+0x54`, sends the actor with `R0059`, in network mode calls
  the export `L12802` and stores health -50 (`L17186..L22200`). In network mode this arm sends no mission message: message 0xb4 has the
  test `[L00285]+0xc` equal to 0.
- `L12802` sends message 0xbe to the owner of the hero when `Player+0x3e` is not 0 (`L24765..L24766`). A join sets that byte.
- Client `R0509`: the arm `L17925..L24767` writes the character file outside town phase 2 and then posts main.txt row 203 (0xcb), colour
  grey, 30000 ms (`L24768..L06583`). The row is "Your character is saved" in English.
- The other exports use the same message, so the line is not a sign of death: it also comes after a join and a disconnect (`HERO-214`).
- The 45 posts of `MISSION-MSGPOST-058` have no line for a death, and the program's strings about killing are those of `Stats.lst` and of
  the cheats.
- The count of deaths stands on the character sheet, beside main.txt row 246.

**Confidence.** High for the teardown, the export and the client arm. Medium for "no line names the death": it joins an older census of posts with a search of the program's strings. Medium for the playing host: nothing was run.

**Unknown.** Nothing the question asks.

**Extends.** `HERO-214`, `HERO-215`, `MISSION-MSGPOST-058`.

**Amended.** EXP-0808 Q20. What the player sees: the host who plays gets the same grey line about his saved character as his guests, and nothing that says he died. He enters by the same join as they do, which sets `Player+0x3e` (`L27914`); only the making of a Player and the end of his line clear it (`L27915`, `L27916`). The export tests that byte before it sends 0xbe.

### MENU-565

Windows `evidence/nav/r1-rom1/q8-*.txt`. Rectangles are for a 640x480 screen; the frame is `MENU-509`'s.

| Page | Page box | Title | First button | Second button |
|---|---|---|---|---|
| Loss `L06594` | (76,156)-(564,324) | (116,188)-(308,212) | (137,228)-(503,252), Exit to Main Menu, 0x445 | (137,252)-(503,276), Load Game, 0x446 |
| Win `R1671` | (172,156)-(468,324) | (212,188)-(404,236) | (212,240)-(420,264), Victory, 0x41d | (212,264)-(420,288), Continue, 0x446 |

- Places. The base constructor `R0758` snaps and centres the box before a page places its controls. The loss page then takes 1/8 to 7/8 of the
  snapped width and the heights H-96, H-72 and H-48. The win page takes the row strip that `R1177` cuts to x 40..W-48 (`L24769..L24770`); each
  row starts at the bottom of the one before (`R1168`).
- Keys. A button's letter is the one behind `~` in its label. Victory and Continue also carry the fixed letters V and C. Tab moves the focus on both
  pages; Up and Down move it on the win page (`R1178`).
- Esc sends 0x446 to the page itself (`R0818`). That is Load on the loss page and Continue on the win page. It does not look at the button.
- Load with no save. The loss page clears the enabled bit of Load when `R1169` finds no `game*.sav` (`L24771..L24772`), so a click does
  nothing. Esc still closes the page with 0x446, and the close arm posts 0x418 for every result but 0x445 (`L03391..L24773`).
- 0x418 then opens the load list without a test for a save (`L12823..L24774`). With an empty list its Load button is disabled too
  (`L24775..L24776`).

**Confidence.** High for the rectangles, the results, the enabled bit and the route of Esc. Medium for the letters in play: the label parse was read,
the delivery of a letter was not followed for these two pages.

**Unknown.** Nothing the question asks.

**Amends.** `MISSION-VICTORY-029` (places). **Extends.** `MISSION-DEFEAT-046`, `MENU-509`, `MENU-144`.

**Amended.** By `MENU-588`: on the loss page Down takes the focus off Exit and leaves no button with it until Tab or a pointer move over a button; the arrows never reach Load Game. By `MENU-656`: Continue has no working letter, because its label has no mark and the fixed capital C is never met by the typed letter, which is made small; the way of the letters is read there.

## Buttons and question of the Save window (EXP-0773)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-566 | ROM1 Save window: Ok (id 4), Delete (id 6), Cancel (id 5), 97x24, texts from dialogs.txt with tips. Only Delete asks: a box 296 wide with Yes (0x447, default) and No (0x448), 84x24. The box's height follows its text (Medium: rows). | High / Medium | ✔ promoted | [EXP-0773](../experiments/EXP-0773-left-rows-1/) |

### MENU-566

Windows `evidence/nav/r3-rom1/q22-*.txt`. Rectangles are for 640x480; the window is `MENU-516`'s, 488x360 at (76,60). A button's constructor `L18595` takes id, rectangle, text, font 1,
0, message, 0, tip.

| Button | Rectangle in the window | Text, `dialogs.txt` row | Message | Tip row |
|---|---|---|---|---|
| 4 | (73,287)-(170,311) | 0 "Ok" | 0x478 | 32 "Commit selection" |
| 6 | (195,287)-(292,311) | 157 "Delete" | 0x474 | 158 "Delete selected#saved game" |
| 5 | (317,287)-(414,311) | 1 "Cancel" | 0x479 | 33 "Do nothing" |

- Left and right edges are 3/20 and 7/20, 8/20 and 12/20, 13/20 and 17/20 of the width. Button 4 has the default flag (0x10); it is off while the name is empty
  (`MENU-472`).
- Question. Delete on a save builds the message box `R1179` with (1, left 64, top 100, right 380, bottom 594, text, no title, button set 4) (`L24777..L24778`). The Load window makes
  the same call (`q22-boxcallers.txt`, `L24779`). The text is row 50 of `patch.txt`, the title of the save and row 51.
- Box size. Width 316 snaps to 296. The text stands at (40,56), 236 wide, 17 pixels per row. For r rows the height is trunc((96 + 17r) / 64) * 64 + 104: 168 for one row,
  232 for two to five. The box is centred: 296x232 at (172,124).
- Button set 4 (`L24780..L24781`): Yes, id 4, message 0x447, `main.txt` row 75; No, id 5, message 0x448, row 76. Yes has the default flag. They stand from 1/7 to 3/7 and
  from 4/7 to 6/7 of the width, 60 to 36 above the lower edge. In a box of 296x232 that is (42,172)-(126,196) and (169,172)-(253,196).
- Only 0x447 deletes. A title equal to a listed one is written over with no question.

**Confidence.** High for the ids, messages, texts and the arithmetic of the edges. Medium for the height in play: the number of text rows depends on the title and the font, and no frame
was looked at.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-516`, `MENU-472`, `MENU-052`.

## Runs of the original, set 4 (EXP-0768)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-524 | EN run: a click on a hired man with a scroll in hand dropped it and showed his figure and card: the hover of an empty hand, not a selection. The hero stays selected. A release over the statistics panel keeps the scroll. | High / Medium | ✔ promoted (amended) | [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md), [EXP-0824](../experiments/EXP-0824-rom1-runs-12/) |
| MENU-525 | ROM1: the mission tip is one box. It passes from mission 10 to 20 with its last text. It also outlives the town and stands in mission 30, unless a Close pressed in a room has removed it (MENU-770). The next tip replaces the text. | Medium | ✔ promoted (amended) | [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md), [EXP-0823](../experiments/EXP-0823-rom1-runs-11/) |
| MENU-526 | EN run: the last page of New Game shows the figure of the chosen hero in a framed oval in the lower right, 466..640 by 238..480 of the 640 by 480 page (the frame; 14 px left of x 480). | Medium | ✔ promoted | [EXP-0768](../experiments/EXP-0768-rom1-runs-4/EXP-0768.md) |

### MENU-524

Launch 8, mission 20, one of three scrolls lifted from the hero's strip. Rows Q15 of `evidence/runs/readings-b.tsv`.

- The scroll was made by the typed `#create`. After the release over the panel below the figure the scroll was still on the pointer and the strip showed 2.
- The click on the hired man: his figure and card came up, the hand was empty, two commands went out within 3 ms, the hero's strip still showed 2.
- `#pickup all` then named the scroll with the count 3, so it had been on the ground.
- So a click on him does not bring his figure up with the item still in the hand.
- The figure and card take the object under the pointer first (`MENU-070`, `MENU-207`, `UNIT-1010`), so with an empty hand they show the man the pointer rests on. A selected hired man leaves the strip saying No hero selected (`PARTY-102`); here it still showed the hero's 2.

**Confidence.** High for the drop on the ground: `ITEM-366` reads the release, and the run shows the drop. Medium that the figure and card were the hover and not a selection: read, and the
strip of the run kept the hero's count; `MENU-772` made the case again.

**Unknown.** The selection by a group key with this item. Run: EN, a scroll held, the hired man's group key; `UNIT-603` has it for an axe.

**Extends.** `ITEM-366`, `UNIT-603`, `MENU-438`.

**Amended.** EXP-0810. By reading, a click on a hired man with the scroll held leaves the holder selected. The scroll goes to the hired man's cell when an own human stands within 2 cells of it, else to the holder's cell. Medium: read; the one run shows the other selection.

**Amended.** EXP-0824, `MENU-772`: the case was made again six times with one press, once, with a sword, in the steps and pauses of the run above. The thing fell at the holder's cell each time and the hero stayed selected. A second press selects the hired man, because the hand is empty then.
The two commands are one drop: 0x22 always comes with a 0x64. The run above selected nobody: what it saw is the figure and card of the man under the pointer. Its reading "selected him", and the `EXP-0810` sentence that the one run shows the other selection, are withdrawn.
The `EXP-0810` cell clause is also narrowed: the thing goes to the cell of a unit under the pointer only if that unit has bit 0 of `+0x18c`, which a hired man has not, and is within 2 cells of the primary; else to the primary's cell (`MENU-592`, `L23089..L23090`).

### MENU-525

Launch 6. Rows Q17 of `evidence/runs/readings-a.tsv`.

- Mission 10: a second tip came while the first was open. One box was seen, with the new text.
- Mission 10 won with the box open: it stands over the first pictures of mission 20 behind the speech. In mission 20 its own tip took the box.
- Mission 20 won with the box open: the town shows the town's tip in its own place and the mission's box is not there.
- Through the gate with the town's tip open: the first picture of mission 30 has no tip box.

**Confidence.** Medium: one run.

**Extends.** `SESS-308`.

**Amended.** EXP-0823: the box of mission 20 is not lost in the town by itself. With no tip closed in the town and the inn it stood over mission 30 from the first drawn picture, with the text of mission 20, and still at sub-tick 334; mission 30 has no
speech at its start that would bring another tip. In the older run Close had been pressed in the school and the inn, and the first press deleted the hidden mission tip (`MENU-770`). With the town tip closed by two presses mission 30 began with no box, as here.

### MENU-526

Launch 6, a fighter and a mage. Row Q23 of `evidence/runs/readings-a.tsv`.

- The page stands centred on the 1024 by 768 screen. The oval lies at 658..832 by 382..624 of the screen, which is 466..640 by 238..480 of the page, with the
  hero, his weapon and nothing else in it.

**Confidence.** Medium: pictures of two of the four heroes. `MENU-215` reads that the sheet painter is not a child of this stage.

**Extends.** `MENU-215`.

## Drop lists, remembered numbers, order of the saves, text line, music buffer, map search (EXP-0781)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-580 | ROM1 Serial Settings drop lists: the arrow button or Down opens one, Up, Down, Page Up, Page Down or a press moves the row, and only Enter or a mouse release on it takes it. A press beside it keeps the old value; Escape leaves the page. | High | ● active (branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/) |
| MENU-581 | ROM1 phone page: Dial puts a new number first before dialling; a known one keeps its place. Delete drops the chosen row unasked, even with focus on a button. A stored number over 63 characters would come back as the one before it (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/), [EXP-0805](../experiments/EXP-0805-families-a/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-582 | ROM1 Load and Save dialogs list saves by last write time, newest first. Files of one time have no order of their own; a file with another tag gets no row (an empty file does, MENU-677), and the reading sets no limit of rows. | High | ● active (amended, branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/), [EXP-0805](../experiments/EXP-0805-families-a/) |
| MENU-583 | ROM1 text line: a press puts the caret before the letter under the pointer and drops the selection; a drag selects. A typed letter first deletes the selection, even if it finds no room. A drag back over its start leaves letters selected. | High | ● active (branch candidate, amended) | [EXP-0781](../experiments/EXP-0781-unread-client/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| MENU-584 | ROM1 music buffer: 8 s, or 4 s under 24,000,000 bytes of physical memory (times Medium), refilled by halves. Concluded: a pause under about half is not heard, one of the whole or more repeats old sound, else the position decides. | High / Medium | ● active (branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/) |
| MENU-585 | ROM1 map dialog: its map search runs in a thread of its own, and the list can be used meanwhile. Ok, Cancel and the start by message 0x45e each tell the thread to stop and wait for it without a limit; it asks once per file. | High / Medium | ● active (branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/) |

### MENU-580

Windows `q1-*` of `evidence/windows.tsv`. Class table `L11134`, built by `L11133` from a value field, a list and an arrow button; five of them stand on the page (`MENU-498`).

- **Open.** The arrow button sends its message at the release on it (`L16066`). The key slot `L24890` takes Down (0x28) alone, and only while the control has the focus. Both
  call `L24891`, which takes the pointer, shows the list under the field and gives it the focus. A second click on the arrow closes the list as a press beside it does.
- **Move.** Keys 0x21, 0x22, 0x26 and 0x28 step the row (`R0731`). A press on a row, and a movement with the button down, set it (`L13920`, `L13919`). The field does not
  follow: it still shows the old value.
- **Take.** Enter (`L24892`) and the release over the list (`L12177`, message 0x472) call `L11239`, the one routine of the open list that writes the row's text into the field.
- **Leave.** A press outside the control closes the list by `L11237` and is then handed to the page at the same point, so the button or list under it acts at once. The field keeps
  the old value, but the list keeps the moved row.
- **Escape.** The list and the control answer 0 for it, so the page takes it as its Cancel (`MENU-557`). An open list is no protection: the whole page is left.
- **Ok.** `L21227` reads the text of each field and compares it with the captions. The list's row number is not read, so a moved row that was not taken has no effect.
- **Enter on a closed control.** The list's key slot tests neither the focus nor whether the list is open. While the control has the focus, Enter therefore writes the list's row into
  the field and never reaches the page's Ok button. After a list left by a press outside this puts the moved row into the field after all. If the pointer has been on the arrow button,
  that button is asked first and posts its message to the main window instead.
- The value field itself has its enable flag cleared by the constructor; it takes neither press nor key.

**Confidence.** High: each slot, the message router and the Ok routine were read whole.

**Unknown.** What the main window does with the arrow button's message 0x456.

**Extends.** `MENU-498`, `TEXT-105`, `MENU-557`.

### MENU-581

Windows `q2-*` of `evidence/windows.tsv`. Class table `L06384`; the list has the key slot `L24893` (table `L24894`). Captions of `dialogs.txt`: 120 "Dial", 121 "Answer".

- **Entry.** The page fills the list from the phone book `frame+0x368`, chooses row 0 and puts the first number into the text line. A choice of a row copies it into the line; a double
  click also dials.
- **Dial** (0x47c, `L24895`). The text becomes the last number. It is compared with each stored number byte by byte. With no equal one it is inserted at index 0; an equal one is
  left where it stands. Only then is the connection prepared, so a number that fails is remembered too. "Answer" (0x47d) stores nothing.
- **Delete** (0x2e). The slot removes the chosen row from the list and from the phone book in memory. It asks nothing and tests no focus. The text line takes the key first while it has
  the focus. A button answers 0 for it, and the router then asks the children in order, the list among the first. So Delete with the focus on a button drops the chosen number,
  which is row 0 after the page opens.
- After it the same row number is chosen, or the last row. The text line keeps the removed number, and Dial would store it again.
- **Limits.** The list grows without a limit in the routines read. The store writes the count `phonebooksize` and the values `phone0`, `phone1` and so on; values past the count stay
  in the registry and are not read.
- **Reading back** (`L24896`). Each value is asked for with a buffer of 64 bytes and the answer is not tested. A longer one is refused by the query, and the buffer still holds the
  number before it, which is added a second time. The first entry would add what the stack held.
- The five values go out in the order `lastprotocol`, phone book, `comportsettings`, `lastip`, `Using VxD` (`R1984`).

**Confidence.** High for the page and the key. Medium for the return of a long number: it rests on the rule of the registry call, that a refused query writes nothing.

**Extends.** `MENU-558`, `MENU-557`, `TOWN-548`.

**Amended.** EXP-0805 adds the following ROM1 entry points. The phone book writer passes a four-byte count and one terminated string per index. The list constructor and its paired deletion entries identify the table used on the page.
EXP-0810. On Windows of the NT line the registry takes none of the numbers (`MENU-318`) (Medium: rule of the system); the list lasts as long as the program.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27101 | Use array +0x8, submit phonebooksize then phone%d from index zero with length plus one | 1 (R1984) | - |
| L27102 | Call R1183, store eighth argument at +0x94 and install 598698 | 1 (L06383) | - |
| L27103 | Run L27104, delete via 401960 on bit 0 | 0 | 598698+0x4 |
| L27104 | Call 448200 on list | 1 (L27103) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The loop compares each unsigned index with the saved count. The import identifies the value setter. Successful persistence remains unverified.

### MENU-582

Windows `q3-*` of `evidence/windows.tsv`.

- **Order.** The scan `L14116` collects the find record of each `game*.sav` and sorts the records with the C library sort and the comparison `L24897`. That compares the last write
  time (offset 0x14 of the record), the second record first, so the later file goes to the front. Neither the name nor the title nor the time of making takes part.
- So a file that is copied or touched outside the game moves; a file that is saved again goes to row 0 of the Load dialog and row 1 of the Save dialog, behind the empty slot (`MENU-472`).
- **One time.** The comparison returns 0 and the sort keeps no order of equals (`SHOP-357`). The same folder gives the same rows again.
- **Which files.** Each file is opened and its first eight bytes are read. When the first four are not the tag 0x26677341, nothing is added; no text says so. The title is 256 bytes from
  the place that the second word names.
- **Limit.** The record array grows by an eighth of its size, at least 4 and at most 1024 records at a time, and no count is tested in the scan or in the two row loops.
- The comparison `L24898` sorts the four-digit numbers of the names for the search of a free one, not the rows.

**Confidence.** High for the comparison, the scan and both row loops.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-472`, `SESS-087`, `MENU-144`.

**Amended.** By `MENU-677`: an empty file does get a row, with the title of the file read before it.

**Amended.** EXP-0805 adds the following ROM1 entry points. For an existing buffer with default increment the capacity becomes the larger of the request and old capacity plus count/8 clamped to 4..1024 when reallocation is needed.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27105 | Resize +0x4 buffer with 320-byte stride, walk L27106, fill L27107, copy old count times 320 on reallocation | 2 (L25025) | - |
| L27107 | Zero 320n bytes then call R2253 per record | 3 (L27105) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The old count sets the copy length and only the growth sets the trailing fill length. Allocation failure was not exercised.

### MENU-583

Windows `q4-*` of `evidence/windows.tsv`. Class table `L06349`: Save, Drop Gold, the phone and address pages.

- **Press** (`L24899`). `L24900` counts the letters whose right edge, plus 4 pixels, lies left of the pointer. The count goes to the caret `+0x70` and to both ends of the selection
  `+0x68` and `+0x6c`.
- **Drag** (`L24901`). Each movement with the left button down moves the caret by the same measure and stretches the selection between the old and the new caret. There is no stored
  start point. When the pointer turns back, the near end follows only while it stays inside the selection. A drag that comes back over its start keeps what lay between the start
  and the last position before it: one letter with a slow pointer, all of the first stretch with one jump.
- **Release.** It does nothing. A movement without the button only gives the focus (`MENU-321`).
- **Typing** (`R1267`). With a selection its text is cut out first (`L24902`) and the caret goes to its start. Then the letter is inserted if the new text plus 8 pixels is
  narrower than the line. If not, the letter is dropped and the cut stays.
- **Delete.** With a selection it cuts it; without one it removes the letter behind the caret. Backspace removes one letter before the caret, with a selection too (`MENU-369`).
- **Empty line.** The count starts with one letter, so a press more than 4 pixels right of the line's left edge puts the caret at 1 in an empty text. Text typed then goes in at the end
  and the caret stays one too far, and the first Backspace removes nothing (`MENU-321` for the clamped slices).
- The key table holds codes from 8 to 0x2e. No key of it copies or pastes.

**Confidence.** High: the four routines and the key slot were read whole.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-091`, `MENU-321`, `MENU-369`, `MENU-126`.

**Amended.** `MENU-730`: the near-end rule belongs to the mouse drag alone; the Shift keys keep the fixed end.

### MENU-584

Windows `q11-*` of `evidence/windows.tsv`.

- **Size.** `L24903` asks the low-memory word `[L03346]` and takes 0xac000 or 0x56000 bytes. At 88,200 bytes a second, the shipped format, that is 7.99 or 3.99 s. The word is set when physical memory is under 24,000,000 bytes (`TOWN-538`).
- **Who fills it.** The service `L13584` stands in the word `+0xc4` of the main window; the pointer poll `R0370` calls it at its end. No thread and no timer does. The poll leaves early while a surface is
  locked. The idle loop, the loading loops and the waits call the poll (`MENU-412`), so the music depends on their passes.
- **Halves.** When the play position enters one half, the next pass fills the other with new sound. A pass comes due every 100 ms.
- **Late.** After a pass that refilled, the buffer holds between one half and the whole of new sound. So a pause of less than about 3.9 s (1.9 s) is never heard, and one of 8 s (4 s) or more always is. Between the two the play position decides. What is then heard is the half
  played before, not silence. This is concluded from the halves and was not heard.
- **After the pause.** The service knows only which half it filled last. If the position is again in the half whose refill was missed, it waits for the next half, so old sound can go on for up to a whole buffer. No piece of the track
  is skipped: the new sound goes on where the file was left.
- **End of a track.** The refill reads the rest of the file, opens the next entry of the list and fills the same half on from there (`L24286`, `MENU-474`). The next track follows at once, without silence.
- The due time grows by one period for each pass (`MENU-500`), so after a pause the passes follow each other without a wait until it has caught up.

**Confidence.** High for the size, the hook and the halves. Medium for the times: they rest on the format of the shipped files. Medium that nothing else fills the buffer: a computed call is not excluded.

**Unknown.** Which loads take that long on today's machines.

**Extends.** `MENU-474`, `MENU-499`, `MENU-500`, `MENU-412`, `TOWN-538`.

### MENU-585

Windows `q14-*` of `evidence/windows.tsv`. Class table `L06390`, message slot `R0526`.

- **Start.** The page makes the event `+0xe8` and starts the thread as the last thing of its building (`L24904..L24905`). The thread goes through the `.alm` files of the map folder and posts each accepted map as message 0x461; the
  page adds its row at the end (`ALM-MAPLIST-310`), so a chosen row keeps its number.
- **End by itself.** With no further file the thread leaves; nothing tells the player that the list is complete.
- **Ok** (0x445, only with the button enabled), **Cancel** (0x446, Escape too: `MENU-557`) and **0x45e** in phase 0 call `L24906`. It sets the event, waits for the thread with no time limit, and closes the event. Only then does the page go
  on.
- **Length of the wait.** The thread tests the event after each file, before the next is opened. The program therefore stands still for the reading of one map's head at most; a folder that does not answer, as on a lost network
  drive, holds it as long.
- **A choice** of a row does not stop the search. Outside phase 0 it sends the map's name to the others as record 0xae.

**Confidence.** High for the event, the wait and the arms. Medium for "one map's head": the reader is `ALM-MAPLIST-310`'s.

**Unknown.** Nothing the question asks.

**Extends.** `ALM-MAPLIST-310`, `MENU-171`, `MENU-557`.

## Unread window routines: diplomacy, links between controls, character pages, documents (EXP-0783)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-586 | ROM1 diplomacy window: when a player joins or leaves, or a relation message comes, while it is open, its list is built anew from the stored relations. Ticks not yet confirmed by Ok are lost; the list starts at row 0, no row chosen. | High / Medium | ● active (branch candidate) | [EXP-0783](../experiments/EXP-0783-unread-client-b/) |
| MENU-587 | ROM1 Load and Save: Right goes from Ok to Cancel and Left to Delete, against the screen order; the list's downward link goes to Cancel, and no arrow follows that link (MENU-602). Other dialogs link only where four routines write (Medium). | High / Medium | ● active (branch candidate, amended) | [EXP-0783](../experiments/EXP-0783-unread-client-b/) |
| MENU-588 | ROM1 page after a lost mission: Down on Exit to Main Menu takes the focus from the button and gives it to the page itself, so no button has it until Tab or a pointer move over a button. No arrow key leads to Load Game. | High | ● active (branch candidate) | [EXP-0783](../experiments/EXP-0783-unread-client-b/) |
| MENU-589 | ROM1 network character list: a row under the pointer gets the select pointer and hover colour. With a name field open its row colour, pointer picture and arrow picture do not follow the pointer. A held arrow looks pressed, steps nothing. | High / Medium | ● active (branch candidate) | [EXP-0783](../experiments/EXP-0783-unread-client-b/) |
| MENU-590 | ROM1 character pages (detailed, network): a pressed button acts only on release there. Leaving the button area forgets the press; a release beside the button inside the area does not, and it looks pressed when next pointed at (Medium). | High / Medium | ● active (branch candidate) | [EXP-0783](../experiments/EXP-0783-unread-client-b/) |
| MENU-591 | ROM1 documents panel: it always opens at the first document, line 0. The left arrow is never lit at the first document, nor the right one at the last, even where they turn pages. A release on an arrow or OK acts without a press there. | High | ● active (branch candidate) | [EXP-0783](../experiments/EXP-0783-unread-client-b/) |

### MENU-586

Windows `q1-*` of `evidence/windows.tsv` (plans r1 to r6).

- Opening. The frame's arm builds the rows (`L24228`), makes the window (`R2345`: title row 0x4f, rectangle (30,0)-(610,480)) and keeps it at campaign `+0x130`
  (`L24907..L24908`). The build slot `L24909` makes the list `R1190`, child 2, over the row array, and its scroll bar (`L24589`).
- Three arms of the client's message routine rebuild the rows with `L24228` and, when `+0x130` is set, call the window's slot `+0x44` and its paint: a player's
  announcement (`L24910..L24911`), a relation row (`L24912..L24913`) and a player's leaving, after his slot of the player list is set to 0
  (`L24914..L24915`).
- Slot `+0x44` is `L24916`. It takes the rectangle of the old list, removes and frees that list (`L24917`) and makes a new one over the new rows. Nothing is read
  back from the old boxes. The new boxes show bits 0, 1 and 2 of the stored word (`L24918` copies the name and the three flags).
- The new list has first row 0 and chosen row -1 (`L24919..L24920`), and the window's fields for focus and capture are cleared (`L24921..L24922`).
- Ok. The message slot `L24923` acts on 0x445 only: `L24924` copies the three boxes of each row into the row's dwords `+4`, `+8` and `+0xc`. The close arm then writes the
  relations (`AI-1611`). Every other close copies nothing.
- The close arm pairs the k-th row with the k-th listed player without a compare of the counts (`L24925..L24926`). The three rebuilds keep both in step.
- More than the visible rows. The new list takes the width of the old one, which the bar had already narrowed by 26. The old bar is not removed: only child 2 goes. The new list narrows
  by 26 again and adds a second bar beside the first (`L24927..L24928`).

**Confidence.** High for the three arms, the loss of the ticks, the first row and the copy at Ok: each body is read to its end. Medium for the second bar on the screen: the geometry is read, no frame was looked at.

**Unknown.** The look with nine or more rows. Run: EN original, a hosted game with nine listed players, F3, tick a box, let one player leave; note the ticks and the bars.

**Extends.** `AI-1611`, `AI-1612`, `MENU-546`.

### MENU-587

Windows `q3-*` of `evidence/windows.tsv` (plans r7 to r11); the census `callers` of the four routines that write a pair of neighbours.

The routines: `L24929` (left and right), `L24930` (right and left), `L24931` (up and down), `R1234` (down and up). Each writes both controls. The dialog's key routine `R0717` reads them: Left `+0x50`,
Right `+0x54`, Up `+0x48`, Down `+0x4c`.

| Dialog | Links |
|---|---|
| Load `R1220` | Ok (4): Left Delete (6), Right Cancel (5), Up the list. Cancel: Left Ok, Up the list. Delete: Right Ok. The list: Down Cancel |
| Save `R1221` | the same, and the name field above the list: field Down list, list Up field |
| Question and message boxes `R1181` | two buttons: 4 Right 5; three buttons: 4 Right 5 Right 6, and back. The ends have no neighbour. Up from each button goes to the text or field, and Down from there to button 4 |
| Sound Options `L06329` | Button 4 Right button 5, and back. Up from each goes to check box 0x28, Down from each to control 1. Up from control 1 and Down from check box 0x28 both lead to button 4. The three volume bars 6, 7, 8 are a column; bar 8 has control 1 on its left |
| Game list `L06382` | a row 0x11, 0xf, 0xe, 0x10 |
| Serial Settings `L06385` | a column 0xa, 0xb, 0xc, 0xd |
| Host page `L06389` | button 0x15 has 0x14 on its left; one more pair joins a list and the control under it |

- On screen the three buttons of Load and Save stand Ok, Delete, Cancel from left to right (`MENU-566`). Right from Ok therefore jumps over Delete, and Left from Ok goes to the button on its right.
- A pair is written in both directions, so a later pair overwrites one side of an earlier one. That is why the list's downward link ends at Cancel, not at Ok.
- Game Options: `MENU-501`. The page after a lost mission: `MENU-588`. No other builder calls one of the four routines.
- The two routines that give the number of the next and of the previous child, `L24932` and `L24933`, have no direct call and no stored address. No key uses them; Tab has its own search (`R0787`).

**Confidence.** High for the pairs and for the order of the writes. Medium that no other dialog has links: a store into the four fields outside the four routines was not searched. The list and the
name field take the arrows first (`MENU-120`); when they pass one on: `MENU-602`.

**Extends.** `MENU-501`, `MENU-566`.

**Amended.** `MENU-602`: the list answers Up and Down at its ends too, so its links to Cancel and to the name field are never followed from the list; only Tab leaves it.

### MENU-588

Windows `q3-cut*`, `q3-focus`, `q3-hand`, `q3-tab`, `q3-detach` and `q3-leave` of `evidence/windows.tsv` (plans r9 to r12); `q3-over` and `q3-overslot` (plan r45).

- The builder `L06594` makes the text (child 1), Exit (child 2) and Load Game (child 3). It then links one pair with `L24931`, and the receiver is the page, not child 3 (`L24934..L24935`): the page's
  upper neighbour is Exit and Exit's lower neighbour is the page.
- Down with the focus on Exit calls `R1885` with the page as target. Exit gives the focus back: the page's field `+0x38` takes the saved former holder `+0x44`, which is 0. The page then takes the focus of its own
  parent, where it already is the holder (`R0777`).
- With `+0x38` at 0 the four arrows do nothing (`R0717` tests it first). Tab and Shift with Tab search from the first child and give Exit the focus again (`L24936..L24937`).
- Exit has no other neighbour and Load Game has none, so only Tab, the letter or the pointer reaches Load Game.
- A button's move slot `R0771` (`+0x4c` of the table `L03644`) hands the focus to an enabled button that does not hold it (`R1885`).
- Closing. The parent's two focus fields both name the page after such a Down. `R1228` and `R0384` clear both, so no freed page stays in them.

**Confidence.** High: the builder, the hand-over, the focus setter and the removal are read to their ends. The alternative, a link between the two buttons, would need child 3 as the receiver.

**Extends.** `MENU-565`, `MENU-501`.

### MENU-589

Windows `q4-*` of `evidence/windows.tsv` (plans r13 and r14).

- Only the list's move slot tests `+0xd8`. The page slot `L24938` and the button area's move slot `L24939` do not, so the button hover and the pointer over the sheet still follow.
- Move slot of the list, `L24940`. With the field flag `+0xd8` set it returns at once: row colour, pointer and arrow picture stay as they were. Otherwise it stores the row under the point in `+0xd4`, or
  -1 (`L24941`), sets the pointer `select` over a row and `default` elsewhere (`R0320`), and chooses the arrow pictures.
- Rows. The search starts at the first shown row `+0xa0` and ends at the number of whole rows of the list's height, or at the last row.
- Arrows, `L24942`. An arrow has a picture only while a row stands in its direction and the point is in its rectangle: `shine.bmp` with the button up, `shine_on.bmp` with it down. The button state is the message's own
  bit 0, not a remembered press. So a move onto an arrow with the button held shows the pressed picture; the step is made by the press slot only (`MENU-551`).
- Release slot `L24943`: it only takes the button-up picture; with the field open it does nothing.
- Page slot `L24938`, called after the child under the point. Over the left part (the character's sheet) it sets the pointer `default`. Outside the button area it clears that area's two marks (`MENU-590`).
  It does not touch the list's row `+0xd4`. A pointer that jumps from a row out of the list in one move leaves the row in the hover colour until the next move in the list.
- The five pictures are loaded when the page is entered (`L24944`) and freed when it is left (`L24945`).
- The open field is closed by `L24946`, on Enter, on Escape and with the page: it clears the flag, removes the field from the list and clears the list's focus and capture.
- A chosen row is handed over by `L24947`, which stores the character as the page's selected unit and draws his values anew.

**Confidence.** High for the slots, read to their ends. Medium for the row left in the hover colour on the screen: it rests on moves that skip the edge of the list, which no run showed.

**Extends.** `MENU-551`, `MENU-550`.

### MENU-590

Windows `q5-*` of `evidence/windows.tsv` (plans r15 to r17). The two areas have the same slots: press, move, release, and a page slot for a move outside.

| | Detailed page | Network page |
|---|---|---|
| Move | `R2346` to `L13518` | `L24948` to `L24939` |
| Point test | `L24949`, three rectangles | `L24950`, four rectangles |
| Pressed and pointed button | `+0xc0`, `+0xc4` | `+0xd8`, `+0xdc` |
| Page slot that clears both | `R2338` with `L24951` | `L24938` with `L24543` |
| Pictures loaded, freed | `R2014`, `L24952` | `L24953`, `L24954` |

- Move with the button up: the pointed button is the one under the point, or none. Move with the button held: it is the pressed one while the point is in it, otherwise none. Another button entered with the
  button held shows nothing.
- Release `R2166` and `R2115`: they act only when the point is in the pressed button, and only then clear the press.
- Press, move off inside the area, come back, release: it acts. Press, leave the area, come back, release: nothing, for the page slot cleared the press.
- Release on another button or in a gap of the area: nothing acts and the press stays stored. A later move with no button held onto that button makes both numbers equal, which is the condition for the
  pressed picture (`MENU-139`). It stays so until the next press or until the pointer leaves the area.
- Rectangles of the network page (`L24955`), screen pixels: Accept (494,15)-(614,67), Delete (483,67)-(623,113), Rename (483,114)-(623,160), Cancel (494,160)-(614,212).

**Confidence.** High for the slots and the conditions, read to their ends on both pages. Medium for the pressed look after a release beside the button: the paint condition is an older claim's, and no frame was looked at.

**Extends.** `MENU-139`, `MENU-553`, `MENU-554`.

### MENU-591

Windows `q6-*` of `evidence/windows.tsv` (plans r17 to r19).

- Opening `R2347`: it loads the pictures, builds every document (`L23119`, `R1292`, which stores line 0), sets the document index `+0xb8` to 0 and takes the unlit pictures. Closing `L24956` frees the
  pictures (`L24957`) and the documents' contents (`L24958`) and forgets the list. So nothing of the last place is kept.
- After each move, press and step `R2348` puts picture 0, the unlit one, at the left arrow when the index is 0, and at the right arrow when it is the last. It looks at the index only. A text of more than 21 lines
  at the first place still turns back, and one at the last place still turns on (`MENU-346`), with an unlit arrow. With one document both arrows are always unlit.
- The slots of the table `L02275`: `+0x4c`, move, is `L24959`; `+0x54`, press, is `L24960`; `+0x58`, release, is `L23008`. The move draws the panel again on every move over a region, the press does not
  draw.
- The state of the button comes with each message. A move with the button held gives the region under the point its pressed picture, wherever the press was.
- The release tests only where the point is. Pressing beside an arrow, moving onto it and releasing turns the page; the same on OK closes the panel.

**Confidence.** High: the slots, the opening and the closing are read to their ends.

**Extends.** `MENU-DOC-009`, `MENU-178`, `MENU-346`.

## Ten named questions about the first game (EXP-0784)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-592 | ROM1, item held, one unit selected: a release after a press on the pack strip changes no selection. After a press on the map a click selects nobody; only a frame over an own unit does. The unit under the pointer is never tested for it. | High / Medium | ● active (branch candidate, amended) | [EXP-0784](../experiments/EXP-0784-last-rows-rom1/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md), [EXP-0824](../experiments/EXP-0824-rom1-runs-12/) |
| MENU-593 | ROM1 statistic panel, right column (x 0x4a to 0x9e, y 0x7a to 0xab): from level 6 the hover text of row r is main.txt slot 176 + r (r 0 to 4), for every unit type. At level 7 the left column answers first for x below 0x50. | High | ● active (branch candidate) | [EXP-0784](../experiments/EXP-0784-last-rows-rom1/) |
| MENU-594 | ROM1 documents panel is silent: opening, turning a page or a document, OK and closing ask for no sound, and neither do the methods of the document records (Medium for the system calls and the repaint of the screen). | High / Medium | ● active (branch candidate) | [EXP-0784](../experiments/EXP-0784-last-rows-rom1/) |

### MENU-592

Windows `q2-*` of `evidence/windows.tsv`. View table `L03067`: press `L22931`, release `R0239`, double click `L25084` (goes to the press).

- **Press on the map** starts the frame and confines the pointer. It changes no selection and tests no unit. It is the only place that sets the word `[L00210]`.
- **(a) Button down on the strip.** The word is 0, so the release does not call the click dispatcher `R0211`. No call that changes a selection is on that path. It sends the item (command 0x22, or 0x23 for gold) and
  empties the pointer.
- **(b) Button down on the map.** The release ends the frame, sets the cursor anew (`R0219`) and calls `R0211`.
  - Frame no wider and no higher than `[L00618] * 10 / 640` pixels: a click. The rectangle is first normalised (`L25085`, `R2311` exchanges the edges where they are the wrong way round), and both sides are then right - left and bottom - top. So the direction of the drag does not matter.
    With a unit selected the dispatcher only compares the cursor in use with its order cursors, and six of them lead to the selecting routine `R0212`.
    With an item held the cursor is the item's own picture, or the sack cursor `[L01212]` when a unit is under the pointer and the pointed cell is within 2 of a lone own holder with bit 0 of `+0x18c` (`L28096..L28097`). Neither is an arm. So nobody is selected.
  - Larger frame: `R0212`. Without Shift it needs an own unit (owner = `view+0x9b4`, no structure) more than half covered; with none it returns and changes nothing. With one it clears the flag of every object and sets it on the covered own units.
    Clearing the holder gives the item back to the pack (`L13346`), so the release then has nothing to drop.
  - With Shift nothing is cleared and each covered own unit changes its flag. If the count is then not 1 and the item is still held, the release sends no command and only empties the pointer.
  - After either frame the selection is counted (`R0082`). With the Ctrl latch `[L00632]`, one unit selected and a group number at its `+0x80`, the whole group is selected (`R1682`).
- **The unit under the pointer** (`view+0x98c`) is tested for the drop only: bit 0 of `+0x18c` and at most 2 cells from the holder on both axes give its cell as the target.

**Confidence.** High for the three routines and their conditions. Medium that a held item always has a cursor object of its own: each such object makes its picture anew, and no route that gives it one of the shared cursors was found.

**Unknown.** Whether a held item ever gets one of the shared order cursors. Routine not read: the construction of the item's cursor object for every item class. The run behind `MENU-524` needs no explanation: it selected nobody (`MENU-772`).

**Extends.** `ITEM-366`, `MENU-524`, `UNIT-440`, `MENU-542`.

**Amended.** EXP-0810. The other half of the click is read. With the sack pointer `[L01212]` the dispatcher `R0211` matches no arm, so neither a drag from the strip nor a map click changes the selection. The scroll goes to the clicked cell when an own human stands within 2 cells of it, else to the holder's cell.

**Amended.** EXP-0824, `MENU-772`: the run the earlier Unknown asked for was made. The pointer at the release is the sack or the thing, no arm answers, and the selected flags do not change. The next press selects the hired man through `L12880`.
The `EXP-0810` cell clause is narrowed: the thing goes to the cell of a unit under the pointer only if that unit has bit 0 of `+0x18c`, which a hired man has not, and is within 2 cells of the primary; else to the primary's cell, as the body reads (`L23089..L23090`).
The sack is not asked "over an own hero": it asks for the pointed cell within 2 of a holder with bit 0 (`L28096..L28097`); the run showed it over a hired man.

### MENU-593

Window `q3-*` of `evidence/windows.tsv`: `R0916`, read whole. Texts by `tools/uitext`. x and y from the corner of the panel.

The routine gives nothing right of x 0x9e. The level is 7 for a unit without owner, for one whose owner has bit 8 of his row, or with `[L01661]` set; else it comes from the table of the known monsters.

| y | x | Level | Slot | Unit types |
|---|---|---|---|---|
| 0x70..0x79 | from 0x4a | 6, 7 | 169 | all |
| 0x7a..0xab | 0x4a..0x9e | 6 | 176 + row | all |
| 0x7a..0xab | 0x50..0x9e | 7 | 176 + row | all |
| 0x7a..0xab | 0x4a..0x4f | 7 | 171 + row; 176 + row for types 0x17, 0x18 | as said |
| 0xae..0xb7 | 0x10..0x8f | | 165 | own hero |
| 0xba..0xc3 | 0x10..0x8f | | 170 | own hero |
| 0xae..0xb7 | 0x10..0x8f | | list of the spells, names from slot 192 | no hero, spell mask `+0x1c` not 0 |
| 0xc8..0xdb | 0x29..0x77 | 2 and more | 166 + (y - 0xc8) / 10 (slots 166 and 167) | all; tested before the rows |

- Row = (y - 0x7a) / 10, five rows of 10 pixels.
- Slots 176 to 180 are the texts of the five magic spheres. The captions drawn in these rows are slots 41 to 45 under the heading for resistance. The hover text names the sphere, not the resistance.
- Own hero: bit 0 of `+0x18c` and owner = `view+0x9b4`.
- Between the listed bands the routine gives nothing.

**Confidence.** High: one routine, read to its end.

**Extends.** `TEXT-209` (a claim of the text ledger, whose number range was not open).

### MENU-594

Windows `q8-*` of `evidence/windows.tsv`; census `q8-play`, all calls of the sound start `R0386`.

- **Opening.** Message 0x463 (`L22650`), `R1165`, then the panel's slot `+0x80` = `R2347`. It loads eleven pictures and the documents.
- **Turning.** Move `L24959`, press `L24960`, release `L23008`; forward `R1163`, back `R1164`.
- **Closing.** `L25086` sends 0x445 to the panel; `R0716` calls the slot `+0x84` = `L24956` and posts 0x44c; its arm in `R0709` (`L25087`) clears bit 0x4000, sends 0x408 to the right column and paints. The three
  widgets that take 0x408 store one word each (`MENU-180`).
- **Records.** Load `R1292`, free `L23121`, line forward `R1161`, line back `R1162`, paint `R2322`.
- **Key.** The hidden button (`R0713`) posts 0x445 on Enter.

None of these holds a call of `R0386` or reads the list of sounds `[L01636]`. A closure over the direct calls and jumps from all slots of the panel's table reaches 274 routines, and none of the 19 routines that name that list is among them.

The senders of 0x463 found are the use of an item on the figure (`R0240`) and two builders of controls. None of them starts a sound itself.

**Confidence.** High for the routines named. Medium for the rest: calls through a table inside the pictures, the paint of the other widgets and the library were followed by the registry's listings only.

**Extends.** `MENU-591`, `MENU-DOC-009`, `MENU-180`.

## Unread routines of the client, third part (EXP-0785)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-599 | ROM1 detailed and network character pages are built once per run. Each opening loads pictures and sounds, reads hero or files anew and resets marks and row. Not reset: a button held while Enter closes the page (look: Medium). | High / Medium | ● active (branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/) |
| MENU-600 | ROM1 detailed character page: Enter is Play, also with a tip open, and Escape does nothing (panels' own keys unread: Medium). Message 0x402 here, on the network page, credits and hall of fame is the draw step. | High / Medium | ● active (amended, branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/), [EXP-0805](../experiments/EXP-0805-families-a/) |
| MENU-601 | ROM1 message boxes, objectives sheet: each button closes with its own code, which stays in the box for the caller (two callers read); Escape gives the code of Cancel, in a Yes/No box too. The sheet cannot open over itself or another panel. | High / Medium | ● active (branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/) |
| MENU-602 | ROM1 Save and Load: the list answers Up and Down also at its ends, so no arrow leaves it; Tab does. In Save, Down on the last row writes its title over a typed one. The name field keeps editing keys; Up, Down, Tab and Enter pass on. | High / Medium | ● active (branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/) |
| MENU-603 | ROM1 map list of the host page: a map the search finds goes to the end; choice and view stay. With no choice the first row becomes chosen, without the message of a choice. Of the page's two lists only the chat list follows its last line. | High / Medium | ● active (branch candidate) | [EXP-0785](../experiments/EXP-0785-unread-c/) |

### MENU-599

Windows `q6-*` of `evidence/windows.tsv` (plan r6).

- **Built once.** Both pages are made with the root view, one call each (`L06735`, `L21340`), and their panels with them.
- **Detailed page, opening `R1870`.** It takes the hero again, reads his four statistics, the face lists and all pictures and sounds, sets the points left to 0, clears the five skill marks and sets the mark of the hero's skill. A new tip box
  is made if tips are on.
- **Network page, opening `L14910`.** It reads the list of files again, sets the chosen row to none, the first shown row to 0 and the name field to closed (`L24544`), then loads sounds and pictures.
- **Closing** `L13551` and `L19205` frees pictures, sounds and the tip box, and closes the name field.
- **Left over.** The number of the pressed button (`+0xc0` of the detailed page's button area, `+0xd8` of the other) is set to none by the constructor, by a release in the button and by leaving the area (`MENU-590`). No opening or closing
  writes it. If the page closes by Enter while the mouse button is held on one of its buttons, the number stays.
- **Effect.** At the next opening that button has its pressed picture as soon as the pointer is on it, with no mouse button held (Medium), until the next press or until the pointer leaves the area.

**Confidence.** High for the calls, the resets and the writers of the two fields. Medium for the look: no frame was looked at.

**Unknown.** Run: EN original, new game, detailed page; hold the left button on Reset, press Enter, come back to the page in the same run, move the pointer over Reset and read its picture.

**Extends.** `MENU-590`.

### MENU-600

Windows `q7-*` of `evidence/windows.tsv` (plan r7).

| Page | Key slot | Accept | Escape | Draw message 0x402 |
|---|---|---|---|---|
| detailed `R1314` | `R2354` | Enter: 0x445, as the first button | nothing | draws, then passes it to the children |
| network `L21318` | base routine; the list has `L24534` | Enter: 0x445 (`MENU-550`) | nothing, or closes the name field | draws and ends there |
| credits | `L03802` | any key (`FAME-031`) | as any key | draws, then passes it on |
| hall of fame | base routine, a hidden button | Enter (`FAME-031`) | nothing | draws, then passes it on |

- The detailed page's three buttons send 0x445 (Play), reset the statistics, or send 0x446 (Cancel). Cancel has no key.
- The tip box answers 0 to a key press, to 0x445 and to 0x446 (`R1478`). So Enter with a tip open does not close the tip; it goes on to the page and starts the game.
- 0x402 is sent once in a frame to the root view (`L21684`). It calls the draw slot `+0x34`.
- Every other code goes to `R0716`, where 0x445 and 0x446 close an open page.

**Confidence.** High for the slots, the arms and the button codes. Medium that no panel of the detailed page takes Enter or Escape first: the key slots of its panels were not read one by one.

**Extends.** `MENU-550`, `FAME-031`.

**Amended.** EXP-0805 adds the following ROM1 entry points. The two draw handlers differ in forwarding. Two button helpers both send 0x445 through slot +0x48 with zero payload.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27108 | Send 0x445 from R2166 | 2 (R2166) | - |
| L27109 | On 0x402 call +0x34 and return 1, otherwise forward to R0716 | 0 | 597920+0x48 |
| L27110 | Send 0x445 from R2115 | 2 (R2115) | - |
| L27111 | On 0x402 call +0x34, then forward this or any other message to R0716 | 0 | L08083+0x48 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The credits branch rejoins the router call. The character page returns directly. The earlier qualification on keyboard delivery still applies.

### MENU-601

Windows `q8-*` of `evidence/windows.tsv` (plan r8).

- **Family.** The plain box `R1179`, the objectives sheet `R2355`, the diplomacy window and four more classes share the message slot `L25221`.
- **Closing.** Any code from 0x445 to 0x44b closes the box. The slot passes 0x446 to the base for the closing, then stores the code itself in `+0x60` and calls the class's own slot `+0x8c` with it.
- **Codes.** Ok 0x445, Cancel 0x446, Yes 0x447, No 0x448; the three-button box of kind 2 has 0x449 and 0x44a.
- **The caller.** The base posts 0x44c with the box. That message is read later, so the frame's close routine `R0709` finds the final code in `+0x60`, compares it and deletes the box. A question from Load or Save runs a message loop of its
  own (`R0736`) and reads the same field.
- **Escape.** The key slot `R0818` sends 0x446 for Escape. In a box with only Yes and No this is neither; the callers read here compare with Yes alone, so it counts as No.
- **Sheet.** Message 0x420 builds it only when the state word `[frame+0x3dc]` is exactly 1. Opening any such panel sets bit 8 there (`R0361`). A second 0x420, or one with another panel open, is dropped without a sign.

**Confidence.** High for the slot, the codes, the state test and the two callers named. Medium that every caller treats Escape as No: the other callers of the plain box were not read.

**Extends.** `MENU-516`.

### MENU-602

Windows `q9-*` of `evidence/windows.tsv` (plan r9).

| Focus | Keys it takes | Keys it passes on |
|---|---|---|
| name field `R1260` | Backspace, Delete, Home, End, Left, Right; Left at the start and Right at the end pass on | Up, Down, Tab, Enter, Escape |
| list `R0731` | Up, Down, Page Up, Page Down, always answered | Left, Right, Tab, Enter, Escape, Home, End |
| button | Enter | the rest |

- **Down in the name field** gives the focus to the list. **Up on the top row of the list** does nothing and does not go back to the field; Shift+Tab does. The links of the list to its neighbours (`MENU-587`) are never followed by its Up and Down.
- **Every step reports.** The list's setter `R2143` cuts the row to the last one and always sends 0x46d. Down on the last row therefore sends it again, and the Save dialog copies that row's title into the name field: a typed title is lost. Up on the
  top row does not call the setter.
- **Enter.** A key that the focused control refuses goes to the other controls in the order they were added. The Ok button takes Enter without having the focus. In Save, Delete and Cancel are of a class (`L25222`, key slot `L25223`) that takes
  Enter only with the focus. So Enter in the name field or in the list is Ok, and nothing when the title is empty and Ok is off.
- **Load** uses the plain class for all three. With no save in the list Ok is off, the next control, Delete, takes Enter, finds no chosen row and does nothing. After the last save was deleted there, Delete is off too and Enter is Cancel.

**Confidence.** High for the key arms, the setter and the two button classes. Medium for the order of the controls as the order of the answer: it is the order of the child walk, compared with the builders.

**Amends.** `MENU-587`: whether the list passes Down on. **Extends.** `MENU-120`, `MENU-472`.

### MENU-603

Windows `q10-*` of `evidence/windows.tsv` (plan r10).

- **New row.** Message 0x461 goes to `R2271`. It puts the entry at the end of the array, adds the row's text to the list, gives the bar the chosen row and the new count, and paints the list. It writes neither the first shown row `+0x84` nor
  the chosen row `+0x88`, unless the chosen row is below 0.
- **Bar.** Its knob stands for the chosen row among all rows. It moves towards the start as rows are added.
- **No choice yet.** The chosen row goes up by one, from none to row 0. The list's setter is not called, so no 0x46d is sent.
- **Chat list.** The conditional step `L25224` has one call, in the arm 0x45f, which adds a chat line. When the chosen line was the last one before the new line, the list goes on by one screen and is cut to the new last line. When the player has chosen an
  older line, the view stays.

**Confidence.** High for the two arms and the fields they write. Medium for the knob's look, which was not read in its paint.

**Extends.** `ALM-MAPLIST-310`, `MENU-585`.

## Unread routines of the client and the network (EXP-0786)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-604 | ROM1: a window gets its place from four numbers at 209 places in the code and from a ready rectangle at 56, all of these in the builders of dialogs and of the generation screen. The third constructor, without a place, is never run (Medium). | High / Medium | ● active (branch candidate) | [EXP-0786](../experiments/EXP-0786-unread-d/) |
| MENU-605 | ROM1 list boxes: new content replaces only the rows. The first shown row and the choice keep their numbers, also when the new list is shorter; a missing row is not drawn. In the diplomacy list a press below its rows changes nothing. | High / Medium | ● active (branch candidate, amended) | [EXP-0786](../experiments/EXP-0786-unread-d/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-606 | ROM1 scroll bars and sliders: end pieces and knob get their places from a message posted at the making, not at once. With no value set the knob stands at the start of the bar: the top of a vertical one, the left of a horizontal one. | High | ● active (branch candidate) | [EXP-0786](../experiments/EXP-0786-unread-d/) |
| MENU-607 | ROM1 main menu: its 18 pictures and its sound are read from the archives each time it opens and freed each time it closes; nothing stays during a game. A missing picture ends the program, a missing sound is silent (Medium). | High / Medium | ● active (branch candidate) | [EXP-0786](../experiments/EXP-0786-unread-d/) |

### MENU-604

Table `evidence/census/windows.tsv` (whole image, 167 constructors); windows `q1-*`.

- **Base.** The window base class has three constructors: `R0773` takes a number, four coordinates and a text, `R1218` a number and a rectangle, `R1219` nothing. All three set the flag word `+0x18` to 1 and clear
  the same fields. The last gives the number -1 and leaves the rectangle as the memory held it.

| Kind | Constructors | Called outside constructors | Call sites |
|---|---|---|---|
| four numbers | 84 | 73 | 209 |
| rectangle | 35 | 12 | 56 |
| no place | 48 | 0 | 0 |

- **Rectangle.** The 56 sites stand in the builders of dialogs and in the generation screen `R1166`: the class `L03644` (34 sites), list boxes, texts, an edit box and the small pages inside a dialog.
- **No other way.** No word of `.rdata` or `.data` holds the address of one of the 167.
- **Later change.** The slot that sets a rectangle can move a window after it is made. The sweep counts the first place only.

**Confidence.** High for the counts of direct calls. Medium for "never run": a call through a computed address is outside the sweep.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-320`, `MENU-119`.

### MENU-605

Windows `q5-*`.

- **Replacement.** The slot `+0x44` of the list class `L13377`, `L25225`, empties the array at `+0x64` and copies the new one. It does not touch the first row `+0x84` or the choice `+0x88`.
- **Drawing.** `R2147` asks the slot `+0x78` before it draws a row. `L25226` passes a row from 0 to count - 1. So a choice past the end of a shorter list shows nothing marked.
- **Use of the old number.** A double click sends the stored choice (`MENU-144`), with no test in the list.
- **Press on an empty part.** In the common list a press below the last row but inside the visible rows chooses the last row, and in an empty list -1; in the thin strip under the last visible row the stored value is the unwritten one of `MENU-144`. The diplomacy list, `L24590`, does the same inside its visible rows. Below them, in the
  rest of its box, it keeps the old choice, and still repaints and sends the message 0x46d.

**Confidence.** High for the routines. Medium that a dialog replaces the content of a list already shown: the slot is reached through the walk over all children `L25227`, whose use in an open dialog was not read.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-144`, `MENU-119`.

**Amended.** EXP-0810. The strip of up to 2 pixels under the last row is an exception: the stored choice is the pointer's window y (`MENU-144`).

### MENU-606

Windows `q6-*`. The class is `L06344`.

- **Making.** The constructor `R1185` sets value `+0xc4` and range `+0xc8` to 0 and posts the message 0x46e. Nothing is placed yet.
- **Message.** `L25228` answers 0x46e with `L22936`: end pieces at `+0x74` and `+0x84`, then the knob by `R2141`. Every other message goes on to the common router.
- **Vertical.** The paint `R2140` works out the knob each time. With a range below 2 its offset is 0: the knob touches the upper end piece. So a range of 0 or 1 looks the same.
- **Horizontal.** With range 0 `R2141` puts the knob at left + height - 4, beside the left end piece. With another range that is the start, and value * (width - 2 * height - 4) / range is added.
- **Setting a value.** `R1241` takes the value only when it is from 0 to range - 1.
- **Fast second press.** The double-click slot `L25229` runs press and then release, so a fast second click counts as one more press.

**Confidence.** High. The making, the message, both placements and the vertical paint were read.

**Unknown.** Nothing the question asks.

**Amends.** `MENU-078`: its first Unknown, the knob before the first scroll command. **Extends.** `MENU-079`, `MENU-119`, `MENU-304`.

### MENU-607

Windows `q8-*`; census `q8-callers`.

- **Opening.** `L25230` calls `R1151`: first `L25231` frees what is held, then `MenuMask.bmp`, `menu_.bmp` and eight pairs of button pictures are read. `R2356` then takes `SFX\ChrGen\Ok.wav`. The hit fields are cleared, the screen is made black and
  the menu is shown.
- **Closing.** `L23049` frees the pictures, stops and frees the sound and posts 0x44c. These two routines and the destructor are the only callers.
- **Return from a game** is a new opening, so changed files are seen at once.
- **Missing picture.** The makers `R1176` and `R1152` show "FATAL ERROR: can't load " with the path and call `R0754`, which ends the program. **Missing sound.** The request does nothing (`TOWN-728`).

**Confidence.** High for the loads, the frees and the callers. Medium for the silent sound: it is the rule of the common request (`TOWN-728`), not read again here.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-532`, `MENU-ASSET-001`, `TOWN-728`.

## Unread routines of the client, fourth part (EXP-0788)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-614 | ROM1 dialogs of the tables L25232 to L12929 are made anew at each opening and deleted at the closing, so an unconfirmed entry is lost. Two objects stay: the Drop Gold box and the server console. No third was found (Medium). | High / Medium | ● active (branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/) |
| MENU-615 | ROM1 dialog controls each hand over 4 bytes: a number, a text address or a row list. A list's row test lets a number equal to or above the row count read one past the end; a damaged stored serial setting reaches it (effect: Unknown). | High / Medium / Unknown | ● active (amended, branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/), [EXP-0805](../experiments/EXP-0805-families-a/) |
| MENU-616 | ROM1 credits and hall of fame read pictures and text anew at each opening and free them at the closing. A missing picture ends the program with a box; a missing Ok.wav is silent; a missing credits.txt raises a file error (its look: Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0788](../experiments/EXP-0788-unread-f/), [EXP-0805](../experiments/EXP-0805-families-a/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| MENU-617 | ROM1 Sound Options marks the first title at every opening, not the track that plays. Play then starts that title unless the player is on it. With an empty track list Play, Stop, Random Order and the music slider are off. | High / Medium | ● active (branch candidate, amended) | [EXP-0788](../experiments/EXP-0788-unread-f/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### MENU-614

Windows `q6-*` of `evidence/windows.tsv` (plan r6).

- **Opening.** The arms of the frame's message routine `R0701` allocate and build the dialog, then hand it to `R0361`. Read: Load, Save, the mission menu, the exits, Sound Options, Game Options, diplomacy, objectives, the
  connection pages, mission failed, mission completed, the cutscene list. The message box is built by `R1179`.
- **Closing.** Message 0x44c runs `R0709`. Its arms call the destructor of the open dialog. All destructors of these tables end in the base `L25233`.
- **Names in Load and Save.** The two text buffers of the frame are emptied before each opening, so a typed name does not come back.
- **The two that stay.** The Drop Gold box (table `L01485`) is built once with the main view at `L23079` and keeps its last cursor (`MENU-321`). The console of a server (table `L06670`) is built at the mission start (`L13239`).
- **Settings.** A dialog that applies a change at once, as Sound Options does (`MENU-076`), keeps it: the deletion loses only what was held in the dialog.
- **Without a caller.** The tables `L06363` and `L06364` have constructors that nobody calls (`MENU-498`).

**Confidence.** High for the arms, the closing routine and the two exceptions. Medium for the absence of a third: the arms were read by their allocation and their constructor.

**Unknown.** None.

**Extends.** `DLG-LIFE-005`, `DLG-MODAL-017`, `MENU-321`.

### MENU-615

Windows `q7-*` of `evidence/windows.tsv` (plan r7).

- **Walk.** `R1696` adds the lengths of all controls, `L09644` reads them into one buffer, `L25227` sets them from one buffer. The slots are `+0x3c`, `+0x40` and `+0x44`. Each control with a value says 4 bytes.

| Control | Read | Set |
|---|---|---|
| check box | the number at `+0x80` | the same |
| radio group | the chosen button | the number, kept twice |
| text line | copies the text to the address in the buffer | takes the text from the address |
| lists | copies all rows into the caller's array | replaces all rows |

- **Row test.** `L25234` gives row min(number, count). The last row has the number count - 1, so count and all above it read the entry after the last. A negative number is not caught either.
- **Callers.** Delete in Load and in Save and the game list test the number first. The connection list uses its own limit, count - 1 (`MENU-558`). The drop list `L25235` does not test.
- **Serial Settings.** The page sets its drop lists from the stored `comportsettings`: port - 1, parity, flow control and stop bits without a test; a baud rate that is not in the list gives the first row. By `MENU-558` the
  start-up read tests neither the type of a stored value nor the answer of the query; no range test of these numbers is known (Medium). So a port 0, a port above 4 or another damaged number reads outside the rows.

**Confidence.** High for the walk, the lengths, the row test and the five calls of it. Medium that a damaged value arrives unchanged: it rests on `MENU-558`.

**Unknown.** What the player sees then: a wrong text or a fault. Run: EN original on a test machine, registry value `comportsettings` with the first number 9; open a network game, Select Connection, serial; read the port field.

**Extends.** `MENU-498`, `MENU-558`, `MENU-580`.

**Amended.** EXP-0805 adds the following ROM1 entry points. Four slot +0x40 implementations each return four bytes.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27112 | Return 4 | 0 | L06361+0x40 |
| L27113 | Return 4 | 0 | L27114+0x40 |
| L27115 | Return 4 | 0 | L06340+0x40 |
| L27116 | Return 4 | 0 | 598698+0x40 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The slot pointers and constant returns agree across these text, selection and list controls. The row test has its own bounds.

### MENU-616

Windows `q10-*` of `evidence/windows.tsv` (plan r10).

| Part | Opened | Freed | Missing file |
|---|---|---|---|
| hall: `hall.bmp`, two pictures of Ok | `L25236`, at each opening, after a release of the old ones | `L25237`, at the closing and in the destructor | fatal box "can't load", then abort |
| hall: `Ok.wav` | bound by name at each opening, read at the first press | `R2341`, which also stops it | silence |
| hall: rows of the table | filled from the memory of the frame, no file | at the closing | none |
| credits: pictures of Nival and Buka | `R1551`, at each opening | `L25238`, at the closing | the same fatal box |
| credits: `credits.txt` | the same routine | its lines leave the common table | a file error |

- Nothing of either page is kept for the next opening. Both release routines set the pointers to 0, so the second release in the destructor does nothing.
- `R0661` does not test whether the text file was found; the first read raises the error. By `SESS-339` the library then shows a box without a text, and the game goes on.

**Confidence.** High for the opening, the release and the untested read. High for the fatal box (`SESS-339`). Medium for what is seen after the file error: nothing was run.

**Unknown.** The state of the credits page after the box. Run: a copy of the EN install without `main\text\credits.txt`; open the credits; read the box; press Escape.

**Extends.** `MENU-489`, `MENU-533`, `SESS-339`.

**Amended.** ROM1 RU and EN, High for the listed instructions. The Hall of Fame table is 599078. The sound path at L27117 identifies the binding. The deletion flag governs the outer allocation only.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27118` | Run 455170, then 572860 on bit 0. Return receiver. | pointer L27119 |
| `L27120` | Restore 599078. Call 455780 then 455800. Free non-null buffers of +94, +80, +6c in order, then call L26013. | call 455093 |
| `R2374` | Bind the Ok wave path to +c8 through R2107. | call L27121 |
| `L27122` | For message 402 first call virtual +34. Forward all three arguments to R0716 in either case. | pointer L27123 |
| `L27124` | Slot at L27125 returns without work, dropping four argument bytes. | pointer L27125 |

**Amended.** EXP-0805 adds the following ROM1 entry points. The credits destructor releases pictures before its embedded text table and the page base. The standalone table shares the inner cleanup.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27126 | Run 438070, then delete self on bit 0 | 0 | L08083+0x4 |
| L27127 | L08083 calls 438800, installs L26012 at +0x74, calls 468780 there, restores L00575 there, calls L26013 on page | 1 (L27126) | - |
| L27128 | Install L26012, call 468780 and restore L00575 | 1 (L27129) | - |
| L27129 | Run 438860, then delete self on bit 0 | 0 | L26012+0x4 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The receiver changes to +0x74 only for the table. The earlier missing-file qualification stands.

### MENU-617

Windows `q14-*` of `evidence/windows.tsv` (plan r14).

- **Opening.** `L06329` stores 0 as the chosen row (`+0x6c`), gives it to the list and adds the titles of the track list in their own order. The number of the playing track is not asked.
- **Play.** The arm of message 0x476 compares the chosen row with the track the player stands on. Equal: the stream is started without a new opening of the file. Different: the player stops and opens the chosen track.
  So Play straight after the opening changes to the first title when another one plays.
- **After Random Order.** The setter `R1230` fills the order table anew but leaves the place in it. The compared number can then differ from the track that sounds (Medium), and Play can go on with it under another chosen title.
- **Track not in the list.** The test reads the order table at the player's place. The rows come from the same track list, so the page has no arm for a track without a row.
- **Empty list.** No row is added. The four controls are off and show the hint of line 75 (`MENU-075`).

**Confidence.** High for the builder, the Play arm and the setter. Medium for the case after Random Order: it joins two routines and was not run.

**Extends.** `MENU-075`, `MENU-076`, `MENU-152`, `MENU-474`.

**Amended.** EXP-0810. After Random Order, first title chosen. The order table is filled anew, the place `+0x58` stays, and the sound goes on. Play compares 0 with the new number at that place (`L26088`). Equal: `R2086` starts the running buffer, which changes nothing, whatever title sounds. Different: the player stops and opens the first title from its beginning, also when that title was sounding. Random Order off: equal only at place 0. On: equal by chance, about 1 in n. High for the routines, Medium in play.

## Unread routines of windows, Shop, network and archives (EXP-0790)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-624 | ROM1 page of picture logos: message 0x427 opens it, and no found instruction sends it (Medium). It would show Buka, Nival, Allods and Intro, then the main menu; no route read shows Web.bmp or the four splash pictures. | High / Medium | ● active (branch candidate) | [EXP-0790](../experiments/EXP-0790-unread-h/) |
| MENU-625 | ROM1 windows: the 84 class tables found to reach the common teardown free the inner windows first to last. It does not tell the parent, so the caller must take the window out first; the routes read do. No route to a freed one seen (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0790](../experiments/EXP-0790-unread-h/), [EXP-0806](../experiments/EXP-0806-families-b/) |
| MENU-626 | ROM1 in a mission: a right press, release or double click on the pack strip does nothing and does not reach the map under it. The buttons and the roster of the Inn and the documents page have no hover text of their own. | High | ● active (branch candidate) | [EXP-0790](../experiments/EXP-0790-unread-h/) |

### MENU-624

Windows `q1-*`; census `q1-send`. The class table is `L24608`, the field `campaign+0x120`.

- **Start.** The arm of 0x427 (`L25239`) opens the page (`L12044`) and shows picture 1 for 4000 ms. Pictures 0 and 5 to 9 are in the table and on no route read.
- **End of a picture.** The time limit, a left press (`L25240`) and a key down (`L25241`) each post 0x438 with the number of the picture. The page's button sends 0x445.
- **What follows** (the arm `L25242`, table `L25243`):

| Picture that ended | Next |
|---|---|
| 0 `SSS256.bmp`, 1 | the next picture, 4000 ms |
| 2 `Nival256.bmp` | picture 3 for 6000 ms, and `R2048` loads the game's data and sound meanwhile |
| 3 `Allods.bmp` | picture 4 for 30000 ms |
| 4 `Intro.bmp` | the page closes, message 0x421: the main menu |
| 5 `Web.bmp` | the page closes, message 0x10: the program ends |
| 6 to 9 `splash1.bmp` to `splash4.bmp` | the page closes, message 0x425: the creation of a hero |

- **Freeing.** The leave slot `L25244` and the destructor `L25245` free the picture shown. The message 0x43a loads the next one without freeing the one before: that memory is lost.
- **No sender.** No instruction of the program holds the number 0x427 as an immediate value.

**Confidence.** High for the page and the order. Medium for "no sender": a number that is worked out or read from a table would not be found.

**Unknown.** Nothing the question asks.

**Amends.** `SESS-337` (the starter of the page), `MISSION-181` (partially retracted: the routine, the field and the bit of the hall of fame). **Extends.** `VIDEO-126`, `MENU-322`.

### MENU-625

Windows `q2-*`; table `evidence/census/teardown.tsv` (84 class tables, 167 routines). A table is in the sweep only if its slot `+4` reaches `L25246` in at most four direct calls or jumps. 148 other tables with the same first word do not and were not read.

- **Teardown.** `L25246` takes the first inner window out of the list and frees it through its slot `+4`, until the list is empty. Then it frees the window's text and the list. The destructors of the classes free their own objects before it.
- **Parent.** `L25246` does not read the parent field `+0x30`. The parent's list, focus `+0x38` and capture `+0x34` would keep the address.
- **Removal.** `R0384` takes a window out of the list and clears focus and capture that name it. It leaves the saved capture `+0x40` and the saved focus `+0x44`.
- **Saved focus** left behind is not used: the next window that takes the focus writes the current holder, 0, over it (`R0777`).
- **Three ways to free inner windows of a living parent.** `L25247` frees them all and clears all four fields; its one caller is the connection window `L22605`. `L24917` clears the capture only; its one caller, the rebuild of the diplomacy list `L24916`, clears the four
  fields itself. `L25248` frees one by its number and has no caller; `L20629`, which only takes out, has none either.

**Confidence.** High for the teardown, the sweep and the removal routines. High is for the 84 tables of that sweep, not for a census of all window classes. Medium for "no freed window is reached": the 34 routines that call the removal were counted, not read.

**Unknown.** The saved capture: if window A holds the capture, B takes it over, A is removed and freed, and B then gives it back, the parent gets the address of A. No route with this order was found or searched for.

**Extends.** `TOWN-715`, `MENU-401`, `MENU-586`, `MENU-588`.

**Amended.** ROM1 RU and EN, High for the listed instructions. L25246 drains +1c before ending +3c and +1c. Three tail jumps contrast with the conditional calls through the two extra holders.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27130` | Run L27131, then 572860 on flag bit 0. Return receiver. | pointer L27132 |
| `L27131` | Tail call L25246. | call L27133 |
| `L27134` | After R1219 set L01176 and zero +60 and +64. | unresolved |
| `L27135` | Run L27136, then 572860 on flag bit 0. Return receiver. | pointer L27137 |
| `L27136` | Set L01176. Call slot +4 with 1 on non-null +60 then +64. Finish at L25246. | call L27138 |
| `L27139` | Run L27140, then 572860 on flag bit 0. Return receiver. | pointer L27141 |
| `L27140` | Tail call L25246. | call L27142 |
| `R2375` | Run 492820, then 572860 on flag bit 0. Return receiver. | pointer L27143 |
| `L27144` | Tail call L25246. | call 492803 |

**Amended.** By `MENU-690`: the order was looked for in two of the 35 callers of the removal and not found.

### MENU-626

Windows `q3-*`: eleven class tables and the routines with a fixed answer. The event slots are those of `TOWN-211`.

| Slot | What asks it | Fixed answers |
|---|---|---|
| `+0x60`, `+0x64`, `+0x68` | right press, release, double click | the mission pack strip `L06494` answers 1, "taken" (`L25249`, `L25250`, `L25251`). The common answer of other windows is 0 (`L12104`), and the event goes on |
| `+0x14` | the hover text | none for the Inn's buttons `L08008`, the Inn's roster `L10203`, the documents page `L02275` and the plain grid `L17209`. Other windows give the text at `+0x3c` (`L06345`) |
| `+0x30` | a paint under the inner windows, asked by `R1311` | nothing for the documents page, the school page `L03653` and the common window; the Shop page fills a rectangle here |
| `+0x4c` | pointer move | the school's button panel works out its lit button and answers 0 (`L25252`), so the move goes on |
| `+0x78` | the area number of a Shop panel | 100 for the merchant, 101 for the buttons; a move stores it at page `+0x104` and repaints on a change |
| `+0xb4`, `+0xb8` | load and free a grid's own pictures | nothing for the Shop's figure strip `L09925` and pack `L09923` |
| `+0x88`, `+0x8c`, `+0xa8` | cell under a point, arrow under a point, list code | -1 in the plain grid, from which the others come. The mission strip keeps the -1 of `+0x8c` |

- A click on a grid of the Shop is taken in the same way (`SHOP-356`).

**Confidence.** High. The tables and the routines were read.

**Unknown.** Nothing the question asks.

**Extends.** `SHOP-356`, `TOWN-211`, `MENU-195`, `MENU-069`.

## Unread routines of the client, sixth part (EXP-0792)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-634 | ROM1 Sound Options: after Esc the player goes on posting title and time; no arm that was read uses them, and the page's own is empty, so no time is shown. A seen effect of Esc against OK: none found (Medium). | High / Medium | ● active (branch candidate) | [EXP-0792](../experiments/EXP-0792-unread-j/) |
| MENU-635 | ROM1: a held mouse button repeats in 7 of 96 window classes: characteristics panel, pack, two item strips of the shop, spell book, text box, scroll bar. The panel acts on the button now under the pointer. | High / Medium | ● active (branch candidate) | [EXP-0792](../experiments/EXP-0792-unread-j/) |
| MENU-636 | ROM1: without a capture a pointer event goes to the first child whose area holds the point and to no second one, even after 0. The owner's handler comes next, so the map scrolls under the open pack while the right button is held. | High | ● active (branch candidate, amended) | [EXP-0792](../experiments/EXP-0792-unread-j/), [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |

### MENU-634

Windows `q1-*` of `evidence/windows.tsv` (plan r1).

- **Switch.** The last step of the builder `L25253` sets player `+0x68` to 1. Only the OK arm (0x475, `L25254`) sets it back to 0. The setter `L25255` has these two callers.
- **Post.** While it is 1, the player's service `L13584` posts message 0x466 to the main window at each due pass, at most 100 ms apart. The parameters are the entry of the track list and the played seconds (`L25256`).
- **Way.** The frame `R0701` has no arm for 0x466 and hands it to the root view.
- **On the page.** The byte table of the page's message routine `L03131` leads 0x466 to `L25257`. This arm returns 1 and does nothing.
- **After Esc.** The map view and seven other message routines whose tables cover the number give 0x466 the same arm as an unused neighbour number.

**Confidence.** High for the switch, the post and the empty arm. Medium for "no effect": a handler reached through a computed number was not excluded, and nothing was run.

**Unknown.** None for a player beyond this.

**Amends.** `MENU-076`: its Unknown on player `+0x68` after Esc.

**Extends.** `MENU-617`.

### MENU-635

Windows and tables `q3-*` of `evidence/windows.tsv` (plan r3). The population is the 96 tables whose slot `+0x10` is `L06492`. The time between repeats is that of `MENU-412`.

| Table | Class | Slot `+0x50` |
|---|---|---|
| `L06316` | characteristics panel | `R2357` |
| `L06494` | pack | `L24180` |
| `L09867` | item strip of the shop | `R1749` |
| `L09923` | pack strip of the shop (`MENU-145`) | `L13926` |
| `L16050` | spell book | `L24583` |
| `L06234` | text box | `L24587` |
| `L06344` | scroll bar | `L14371` |

- The other 89 tables hold the empty routine `R1888`.
- **Characteristics panel.** A repeat with the left button down is a full press (`R2164`) at the present place of the pointer. It asks again which button lies there. Button 1 raises (`R0830`), button 2 lowers (`R0831`).
- So a held button walks the value until the pool cannot pay, or until 45 or 15. A pointer moved to another button while held changes that one.
- Each step stops the click sound and starts it again.
- A double click (`R2193`) also counts as a press.
- The repeats of the pack, the spell book, the text box, the scroll bar and the pack strip were known (`MENU-460`, `MENU-544`, `MENU-545`, `MENU-304`, `MENU-145`). New are the census of the 96 tables and the panel.

**Confidence.** High for the tables (`evidence/tables-L06492.tsv`) and the panel. Medium for the name of the class `L09867`.

**Unknown.** None.

**Extends.** `MENU-412`, `MENU-145`, `MENU-304`, `MENU-460`, `MENU-544`, `MENU-545`, `MENU-138`, `HERO-BUY-003`.

### MENU-636

Windows and tables `q12-*` of `evidence/windows.tsv` (plan r12).

- **Walk.** `R0642` passes over a child without the point. After the first call it leaves the loop for messages 0x200 to 0x206 and 0x400, whatever the answer is (`L06297..L25258`). Other messages go on until an answer that is not 0.
- **Owner.** `R0390` calls the own slot of the asked view when the answer is 0. A window that lies below in the same list gets nothing.
- **Over the map.** The pack and the spell book are children of the map view. Their press, release, double click and right button slots all answer 1, so none of these reaches the map.
- **Move.** The move slots of the pack (`L22586`) and of the book (`L24582`, `MENU-544`) end with 0. The map's own move slot `R1680` then runs. It acts only with the right button held: it moves the view by an eighth of the way from the stored pointer place.
- The shared empty routines, such as `L25259`, answer 0. In a view with such a slot the event therefore ends with the owner of the view, not with a window below it.

**Confidence.** High for the walk, the router and the slots. The scrolling is read to the painter (EXP-0815).

**Unknown.** Closed by EXP-0815, below.

**Amends.** `TOWN-715`: the walk does not go on after an answer of 0 to a pointer message.

**Extends.** `MENU-544`, `SHOP-200`, `SESS-VIEW-031`.

**Amended.** EXP-0815. The map moves under an open pack and an open book: both are children of the map view and answer 0 to the move, and the pan is read to the painter (`MENU-544`). The pack itself does nothing with the right button (`L25249`, `L25250`, `L22586`); the book clears the choice. The figure is a child of the root view (`L09790`), so the map does not move under it. High as read; no run.

## Unread routines of messages, connections and tables (EXP-0794)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-644 | ROM1 Serial Settings: the focused drop field shows it only by the colour of its text. Its arrow has a second picture while pressed. The first row added is the value shown. A press on the field itself does nothing. | High | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |
| MENU-645 | ROM1: every command of the diplomacy scroll bar (knob, line, page) sets the first shown row and the chosen row to the same number, held between 0 and the count less the rows shown. | High | ● active (branch candidate) | [EXP-0794](../experiments/EXP-0794-unread-l/) |

### MENU-644

Windows `q6-*`; class tables `L11228` (arrow), `L11134` (field), `L06366` (value).

- **Value.** `L25260` draws a frame of four lines, two dark (8, 8, 8) and two light (0x5e, 0x73, 0x65), and the text in the middle of the height. The text has one colour table with the focus and another without it. Nothing else differs.
- **Arrow.** `L25261` draws the picture `+0x7c`, or the next one when the button's mark `+0x68` is set. `L25262` hands the moving pointer to the common button, which sets the mark.
- **Pointer.** `L25263` lets the arrow take the pointer for the whole field, and gives it back only when no list is open.
- **Rows.** `L25264` adds a row to the list; the first one also becomes the value. `L25265` gives a text to the value.
- **Press.** `L25266` swallows a press on the field beside the arrow. `L25267` lets the page draw the ground behind the field. `L25268` is the field's message routine.

**Confidence.** High: the paint routines were read to their ends.

**Unknown.** The two text colours as numbers; they stand in the palettes of the font. The look of the open list, and whether the arrow keeps its pressed picture while the list is open, are not stated here.

**Extends.** `MENU-580`.

### MENU-645

Windows `q11-*`; class table `L24588`.

- **Knob.** The bar's message 0x468 calls the slot `+0x80`, `L25269`. It holds the number between 0 and the count less the rows shown, and writes it as the first row `+0x84` and as the chosen row `+0x88`. Then it places the boxes, paints, moves the bar and sends message 0x46d.
- **Buttons.** `R0783` and `R0784` pass the chosen row less or plus one (up only when it is above 0). `R0781` passes the first row, or, when the chosen row already is the first, the first row less the rows shown. `R0782` passes the last row shown, or, when
  that row is chosen, the first row plus twice the rows shown less one. Each goes to `L25269`.
- **Rows.** `L25270` tests whether a row is shown and `L25271` paints one. `L25272` frees the boxes with the list.
- **Relations.** None of these routines changes a relation.

**Confidence.** High for the routines.

**Unknown.** Nothing the question asks.

**Amends.** `MENU-546`: a line button also moves the first shown row, and stops at the count less the rows shown. **Extends.** `MENU-586`, `MENU-605`.

## Unread routines of the town windows, the lists and the menu (EXP-0793)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-639 | ROM1 main menu: picture and lit button are painted only while the screen word is exactly 0x80; press and release do not test it. Outside its 640x480 rectangle the paint would keep the last lit button. | High | ● active (branch candidate) | [EXP-0793](../experiments/EXP-0793-unread-k/) |
| MENU-640 | ROM1 documents page: one object per run, made with the campaign's root window and freed with the main window. Each opening reads every document's picture or text again; closing frees them and forgets the list. | High | ● active (branch candidate) | [EXP-0793](../experiments/EXP-0793-unread-k/) |

### MENU-639

Windows `q5-*`, `q11-children`.

- **Paint.** Slot `+0x2c` of the table `L22964` is `L25273`. It compares `campaign+0x3dc` with 0x80 (`L25274`). If any other bit is set too, it draws nothing. Otherwise it draws the background `+0xb8` at the menu's place and then the picture `+0xc4`, if there is one, at `+0xc8`, `+0xcc`.
- **Which picture.** `R1148` looks at the mask under the pointer. No button held: the pointed button's normal picture. A button held: the pressed picture, and only while the pointer is on the button that took the press. A button whose bit is set in `+0xe4` gets none.
- **Outside.** The first test of `R1148` is the menu's rectangle. Outside it the routine returns before it clears `+0xc4`, so the picture stays until the pointer is inside again. The menu is 640 by 480 (`MENU-ASSET-001`); at that size the pointer has no outside.
- **No test of the word.** The move slot `R2330`, the press slot `R2119` and the release slot `R0820` do not read `+0x3dc`. The release posts the message of the button and closes the menu.
- **Repaint.** Message 0x402 calls slot `+0x34` (`R0366`), which paints the menu and its inner windows, and then goes the common way (`L25275`). Slot `+0x30` is empty.
- **Life.** The constructors `L25276` and `L25277` differ in the place only. The destructor `L25278` frees the pictures, the sound and four lists.

**Confidence.** High: the slots were read to their ends. That the menu gets a press while another window covers it is not said here.

**Unknown.** Whether a screen wider than 640 can show the main menu.

**Extends.** `MENU-GEOM-005`, `MENU-607`, `MENU-532`.

### MENU-640

Windows `q8-*`.

- **Made.** The root's constructor makes it at `L06187` (`R2358`) and stores it at root `+0x3a4`. The constructor without a place, `L02280`, has no caller by address.
- **Opening** `R2347`: it takes the campaign record's address, reads the panel's pictures (`R1156`) and calls `L23119`. That one first frees every document's content (`L24958`) and then reads each document of the list (`R1292`): kind 0 `graphics\interface\Docs\<n>.bmp`, else `main\text\Docs\<n>.txt`, broken into lines anew.
- **Closing** `L24956`: pictures and contents are freed, the record's address is set to 0.
- **Consequence.** A file changed between two openings is seen at the next one. All documents are read at each opening, not only the shown one, and a missing picture file ends the program even if the player does not turn to it (`R1176`).
- **Which documents.** The list belongs to the campaign record, not to the page. Documents of an earlier campaign of the same run therefore stand in it (`MISSION-261`).
- **End.** The destructor `L25279` runs the two frees of the closing and frees the three lists. Message 0x402 repaints (`L25280`).

**Confidence.** High for the object, the opening and the closing. The list's life is `MISSION-261`.

**Extends.** `MENU-591`, `MENU-DOC-009`, `MISSION-261`.

## Unread routines of the client, seventh part (EXP-0796)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-654 | ROM1 phone page: Dial is always on, even with an empty number. Answer is off if music.res was missing at start and the video archives were not. Without a modem neither is switched off (Medium). | High / Medium | ● active (branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/) |
| MENU-655 | ROM1 Delete in Load and Save: afterwards the row that moved up is chosen, or the last one. A file that Windows does not delete gets no message: its row goes and is back at the next opening. | High | ● active (branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/) |
| MENU-656 | ROM1 outcome pages, EN letters: with no Alt, V (either case) presses Victory; only small e, l press Exit, Load Game; Continue has no working letter. At opening Enter presses Victory or Exit. RU letters: Medium. | High / Medium | ● active (branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/) |

### MENU-654

Windows `q4-*` of `evidence/windows.tsv` (plan r4).

- **While building.** The builder `L06383` switches Dial (child 10) and Answer (child 11) off when `[L03937]` is 0.
- **Dial again on.** Its last step calls `L25985` with the first number of the phone book, or with an empty text. That routine asks `L25986` whether the number is good. `L25986` hands its argument back, a pointer that is never 0. So Dial is switched on every time. The
  arm that would switch it off is never reached. The two other calls, after a choice of a row and after a change of the text, do the same.
- **An empty number.** Dial takes the text without a test (`L24895`). An empty number is put first into the phone book like any new one (`MENU-581`), and the connection is prepared with it.
- **Answer.** Nothing switches it on again after the builder.
- **The flag.** It is not the modem's. The start sets it to 1 (`L23404`, `L23405`, `L23406`, `L23407`). When `music.res` cannot be opened, the catch at `R0879` sets it to 0; when a video archive cannot be opened after that, the catch at `R0878` sets it to 1
  again. Nine direct stores write it (`TAVERN-089`; `q4-abs-L03937`: 22 operands). Besides those above, `L23403` (no caller found) and `L23412` write 1, and `L23413` writes 0. The last two are in the routine that writes a network character; it skips the check when the
  flag is already 0 (`L25987..L25988`). The store of 0 comes when the value `CD` of the program's registry key cannot be read (`L23413`); a box follows and the main window gets 0x41e.
- So with all archives in place Answer is on. A program that started without `music.res` (`DAT-081`) and has its video archives shows Answer off and Dial on.
- **No modem.** The builder fills the kinds' list from the modems found (`L24983`) and tests no count for the buttons.

**Confidence.** High for Dial, the always true check and the flag's stores. Medium for Answer in play and for the page with no modem: no run was made, and a store through a computed address is not excluded.

**Unknown.** What a press on Dial does with no modem in the list. Run: EN original on a machine without a modem, Multiplayer, Modem, phone page, Dial with an empty line; read the box.

**Extends.** `MENU-581`, `SESSION-374`, `DAT-081`, `TAVERN-089`.

### MENU-655

Windows `q5-*` of `evidence/windows.tsv` (plan r5). The question box is that of `MENU-472`.

- **After Yes.** Both dialogs call `DeleteFileA`, then take the name out of the list of files and the row out of the list (`L25989..L25990`, `L25991..L25992`). The answer of `DeleteFileA` is not looked at.
- **Not deleted.** A read-only file or one held open keeps its place on the disk. The row is gone all the same and no text comes. The folder is read again at the next opening, so the row is back then.
- **Chosen row.** The number of the chosen row stays, so the next older save is chosen. Behind the last row the new last row is chosen (`R2143`). The names and the rows are cut at the same place, so a second Delete hits the file of the row that is shown.
- **Last save, Load.** With no row left the chosen number is -1, and Load and Delete are switched off.
- **Last save, Save.** Row 0, the empty slot, stays and becomes the chosen row. The title line is emptied, and Save is off until a letter is typed. Delete stays on and does nothing on row 0.
- **Building the list.** Files without the save tag are taken out of the file records one by one (`L25993`), after the rows were made; no other record moves its place.

**Confidence.** High: both handlers, the row's removal and the setter are read to their ends.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-472`, `MENU-582`.

### MENU-656

Windows and tables `q11-*` of `evidence/windows.tsv` (plan r11); letters in `evidence/census/letters.tsv`, made by `letters.py`.

| Page | Button | Letter EN | Letter RU | Answers to |
|---|---|---|---|---|
| Win | Victory | V | П | both cases |
| Win | Continue | none | none | nothing |
| Loss | Exit to Main Menu | E | Г | the small letter |
| Loss | Load Game | L | В | the small letter |

- **Way.** The character goes to the child with the focus, then to the children in order, then to the page (`MENU-179`). The first button that takes it ends the walk.
- **Letter field.** The constructor `L18595` puts the letter behind `~` of the label into `+0x74`, made small. With no `~` the letter given by the builder stays.
- **Win.** The builder gives V and C, both capital. The label of Victory has a `~`, so its letter becomes the small one. The label of Continue has none, so its field keeps the capital C. The matcher `R1852` makes the typed letter small before it compares. The capital C is
  therefore never met, by c or by C.
- **Loss.** The two buttons are of the plain class. Its matcher `R0780` turns the code page only and does not make the letter small. With Shift or Caps Lock the letter does nothing. Load Game with no save is off and takes no letter.
- **Alt.** A letter with Alt comes as another message, for which the main window has no entry (`MENU-082`).
- **Enter.** At the opening the page gives the focus to its first button (`R0775`). On the loss page Enter presses Exit when the key goes down (`R0713`). On the win page the key itself does nothing and the character that follows presses Victory. With the focus on Continue
  or Load Game, Enter presses that one. With no focus it goes to the first button that is on.

**Confidence.** High for the fields, the two matchers and the letters in the files. Medium for Enter on the loss page with Load Game in focus after a pointer move, and for the Russian letters, which need the matching keyboard code page.

**Unknown.** Nothing the question asks.

**Amends.** `MENU-565`: the fixed letter C of Continue never answers, and the delivery of the letters is read. **Extends.** `MENU-116`, `MENU-179`, `MENU-588`.

## Unread routines at L06464 to L25849 (EXP-0798)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-664 | ROM1: a press that changes the inner windows of its page asks no window twice and reads none past the end: the walk stops at the first window under the pointer. A key or notice walk goes on over the changed list and can pass one over. | High / Medium | ● active (branch candidate) | [EXP-0798](../experiments/EXP-0798-unread-p/) |

### MENU-664

Windows `q10-*` of `evidence/windows.tsv`; census `q10-callers`.

- **Walk.** `R0642` takes the inner windows from place 0 up. Before each step it reads the length of the list again and takes the address again by its place (`R1869`). It works on no copy.
- **Pointer.** For moves, presses and releases it asks only a window that contains the pointer, and returns after that one, whatever the answer. Nothing is read from the list after the window has acted.
- **Keys and notices** go to every window until one answers. If a window takes itself or an earlier one out, `L20643` closes the gap and the next place now holds the window after next, so one is passed over. If windows are added, they are asked at the end of the same walk.
- **Growth.** A list that grows can move to other memory (`L25994`). The walk does not keep the old address.
- **Painting** (`R1991`) also reads length and address at each step. The search for the window under the pointer (`R0791`) goes from the last to the first with a length read once, and calls nothing that changes the list.
- **After the walk.** When no window answered, `R0390` calls the page's own slots. A page freed by its own inner window during a walk that gives 0 would be read there.

**Confidence.** High for the walks and the list. Medium for what play meets: the 34 callers of the removal were counted and not read, so neither a passed-over window nor a freed page was tied to a screen.

**Unknown.** Which screens take a window out during a key or notice walk.

**Extends.** `MENU-086`, `MENU-239`, `MENU-625`.

## Unread routines at L25878 to L15278 (EXP-0801)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-679 | ROM1: seven more routines of windows and text are never called (Medium: computed calls). Four stream routines stand only in class tables. The routine that lists the players of a found DirectPlay session is live and leaves out empty names. | High / Medium | ● active (branch candidate) | [EXP-0801](../experiments/EXP-0801-unread-s/) |
| MENU-680 | ROM1 diplomacy list: its number of rows has no limit of its own. A rebuild deletes the old list with all its boxes and arrays, so no old box takes a press. Only the old scroll bar stays in the window, and the new list does not answer it. | High | ● active (branch candidate) | [EXP-0801](../experiments/EXP-0801-unread-s/) |
| MENU-681 | ROM1: a pointer set again restarts at frame 0, unless the caller or the setter `L09894` finds the same picture shown. A thing in the hand does not animate: all its shipped pictures have one frame. | High | ● active (branch candidate, amended) | [EXP-0801](../experiments/EXP-0801-unread-s/), [EXP-0806](../experiments/EXP-0806-families-b/) |

### MENU-679

Windows `q6-*` of `evidence/windows.tsv`; censuses `q6-c-dead`, `q6-c-stream`, `q6-c-ec6f4`.

| Routines | What they are |
|---|---|
| `L25995` | locks a picture surface and frees it again |
| `L25996`, with `L25997` | turn a place on the screen into a place inside a window |
| `L25998`, `L25999`, `L26000` | constructors without arguments of a text, a label and a cue |
| `L25167`, `L25168`, with `L26001` | second constructors of a list and a slider (`DAT-102`) |

- **Class tables only.** `L26002`, `L26003`, `L26004` and `L26005` write or read an array in a file. Each stands once, in the table of its array class. `L26006` and `L26007` are called by the first two only.
- **Live.** `R1607` hands `L26008` to DirectPlay, which calls it once for each player of the session chosen in the list (`L26009`). It adds the short name to the list of names. An empty name is left out; without a name the listing ends there.

**Confidence.** High for the census: no call, jump or stored address in the image. Medium for "never": a computed call would not be seen.

**Unknown.** Whether a virtual call reaches the four stream routines of the class tables was not read.

**Extends.** `DAT-102`, `SESSION-392`.

### MENU-680

Windows `q8-*` of `evidence/windows.tsv`.

- **Rows.** `R1190` makes three arrays of the length of the player rows and three boxes for each row. It compares the number with nothing.
- **Rebuild.** `L24916` takes the old list out of the window and deletes it (`L24917`). The list's end `L25272` deletes the three arrays; its base `L25246` then takes out each child and deletes it, and the boxes are its children.
- **Scroll bar.** The bar is a child of the window, not of the list (`L24928`), so it stays (`MENU-586`). `L24589` gives a new bar the number "children plus 1" (`L26010`). The old bar is still a child and is counted, so the numbers differ.
- **A press on the old bar** sends the window a message with the old number (`R1235`). The list compares it with the number of its own bar (`R1238`) and leaves.

**Confidence.** High: the making, the end, the rebuild and the compare were read whole.

**Unknown.** The look of two bars beside each other; the run stands in `MENU-586`.

**Extends.** `MENU-586`, `MENU-546`, `MENU-645`.

### MENU-681

Windows `q13-*` of `evidence/windows.tsv`; census `q13-c-pointer`.

- **Always anew.** `R0320` hands the pointer to `R0321`, which sets frame and time to 0, also when the same picture is already shown. The next draw steps at once, so a pointer of several frames is first seen at frame 1 (`MENU-344`).
- **With a compare.** `L09894` compares the picture shown with the new one and sets nothing when they are equal. Five calls use it, all with one-frame pointers (`MENU-344`).
  Other callers of `R0320` make such a compare themselves (`AI-CURSOR-192`), others do not (`L26011`).
- **In the hand.** `R0331` makes the pointer of a held thing. Its frame count comes from the picture file (`R0330`) and its period is 1,000,000,000 ms.
- **Pictures.** All 416 files of `inventory` and `interface\money\money.16a` in `graphics.res`, EN and RU, have one frame. A mod's picture with more frames would stand still too, except for at most one step on a computer that runs longer than 11 days.

**Confidence.** High: both setters, the maker and the frame counts were read. The clause on a mod's picture follows from the compare of the time with the period.

**Unknown.** Nothing the question asks.

**Amends.** `MENU-344`: the held thing's pointer, there unread, does not animate. **Extends.** `AI-CURSOR-172`, `AI-CURSOR-192`.

**Amended.** ROM1 RU and EN, High for the listed instructions. L09894 skips a null argument. Equal values skip the setter, unequal values reach R0320.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27145` | Read +4 on global L01181. | call L27146 |
| `L27147` | Read +4 on the supplied object. | call L27148 |

## Unread routines at L25859 to L25860 (EXP-0800)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-674 | ROM1: of 60 class tables no dialog's end posts a message or stores a setting; one end, of the school room's cell view, stops its sound. The map dialog's end also closes the handle of its search thread. | High / Medium | ● active (branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/) |
| MENU-675 | ROM1: pages and panels under the root window are made at the start and deleted with the main window. Of 32 ends read, eight stop sounds (menu, fame, two character pages, shop, inn, training, town); none stores an entry. | High / Medium | ● active (branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/) |
| MENU-676 | ROM1: map end and LOAD do not disarm a pressed command: neither reset writes the armed command or the panel's lit cell. A selecting or ordering click, the right button or a no-target command ends it (in play: Medium). | High / Medium | ● active (branch candidate, amended) | [EXP-0800](../experiments/EXP-0800-unread-r/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-677 | ROM1 Load and Save rows: file name whole, title 256 bytes, neither cut nor counted. The read is not tested: an empty save gets a row with the title of the file read before it; a file that cannot be opened faults (Medium). | High / Medium | ● active (amended, branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/), [EXP-0805](../experiments/EXP-0805-families-a/) |
| MENU-678 | ROM1 host map page: a map found just before Ok or Cancel still reaches the page (order of delivery: Medium): the page waits for the search and only then posts its closing message. All entries are freed with the page. | High / Medium | ● active (branch candidate) | [EXP-0800](../experiments/EXP-0800-unread-r/) |

### MENU-674

Census `evidence/census/ends-dialogs.tsv` over the tables of `evidence/plans/ends-dialogs.txt` (L25232 to L06362): dialogs, their controls and the entry of the common text table `L26012`; instrument `ends.py`.

- **Course.** Each end runs its own part, then `L25233` and `L26013`, then `L25246`. The last one deletes every child through slot `+4` and frees the list. Own parts free texts, lists and pictures.
- **Not found in any end.** A posted or sent message, a store to the settings, a write to a file, a call that moves or changes the pointer. One end calls sound: that of table `R2020`, the cell view of the school room (`TOWN-261`), where `R2042` stops and releases its sample. The only fixed address written is the count of the common text table `L11114` (`L25490`,
  table `L26012`).
- **Map dialog.** `L26014` also ends the thread object of the map search, which closes the thread's handle.
- **So** an answer or a setting belongs to the message arm that closes the dialog, not to its deletion. A dialog that is deleted with the main window sends no answer.
- **Pages.** The ends of eight pages stop their sounds (`MENU-675`).

**Confidence.** High for the direct calls and the stored addresses in the closure of the ends. Medium for the class of each child: its end is entered through a slot, and the tables of the common controls were read for it.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-614`, `TOWN-261`.

### MENU-675

Windows `q5-*` of `evidence/windows.tsv` (plan r15), `q6-made` (r7); census `evidence/census/ends-pages.tsv` over the 32 tables of `evidence/plans/ends-pages.txt`: the pages, the panels and parts inside them. The Drop Gold box (`L01485`) stands in `ends-dialogs.tsv`.

- **Made.** `R0315` has one caller, `L13470`, in the start of the main window. It makes the root `+0xcc` and under it 23 objects: the map view, the column, the minimap, the command panel, the figure, the item panel, the pack, the book, the shop, the global map,
  the main menu, the inn, the town, the training house, the hall of fame, the Drop Gold box, the credits, the logo, the detailed and the network character page, the pre-create page, the documents and a small child of table `L26015` (`+0x124`, `R2024`).
- **Deleted.** As children of the root, when the main window closes. Leaving a page keeps the object (`TOWN-730`, `MENU-640`).
- **Ends.** The detailed page (table `R1312`), the network character page (`L21316`), the hall of fame (`L03805`), the main menu (`L22964`), the shop (`L03649`), the inn (`L09234`), the training house (`L03653`) and the town
  (`L11548`, set by the constructor `R0602` that `L12220` calls) stop their sounds through `R1476`. The other ends free memory. No end posts a message, writes a file or stores a setting.
- **Entries.** Something typed or chosen on a page and not confirmed is lost at the end of the program. During the run it stays in the page's object until the next opening sets it.
- **Without a caller.** The default constructors `L26016`, `L26017`, `L26018`, `L26019` and `L26020`.

**Confidence.** High for the one routine, its caller and the direct calls of the ends. Medium for a page's field that no opening sets: the openings were not all read here.

**Unknown.** Nothing the question asks.

**Extends.** `TOWN-730`, `MENU-599`, `MENU-616`, `MENU-640`.

### MENU-676

Windows `q6-*` of `evidence/windows.tsv` (plans r7, r15).

| State | Where | Set | Cleared |
|---|---|---|---|
| armed command | map view `+0x99c` | `L00641` | selection by a click `L01241`; an order click `L00643`; right button `L21281`; a command that needs no target `L01242`, `L01243`, `L01244`; the minimap `L00716`; a removed thing that was selected `L01245`, `L21280` |
| lit cell | command panel `+0x60` | message 0x40d | message 0x40b, sent beside most of the clears above |

- **One panel, one view.** Both are made once per run (`MENU-675`).
- **Resets.** The clean-up at a map's end `R0809` and the full reset `R1301`, which a LOAD runs, neither write `+0x99c` nor send 0x40b.
- **Hiding.** With nothing selected the panel gets message 0x40a. It hides and keeps its lit cell. While it is hidden the messages 0x40b and 0x40d do nothing.
- **So** a command armed when the map ends or a save is loaded is still armed on the new map. With no selection the hover and the first click do what `AI-1286` says; the click that selects a unit disarms it.
- **The two conditional clears.** A thing that leaves the map disarms the command only when it was selected (its field `+0x7c`).

**Confidence.** High for the stores, the senders and the two resets as read. Medium for play: nothing was run, a LOAD's other routines were searched only through the census of the displacement `+0x99c`, and a selection by a number key was not followed.

**Extends.** `AI-1284`, `AI-1286`, `AI-CURSOR-178`, `AI-PANEL-053`, `MENU-543`.

**Amended.** EXP-0810. The armed command acts after LOAD. `view+0x99c` = 1 stays, and the selection comes from the file (`SAV-1822`). The first click on the ground sends Move 0x16 to that cell for the selected units (`L27917`, `R0215`: the attack pointer's ground arm) and then ends the mode (`L00643`). A file with nobody selected gives no order. High for the routines, Medium in play.

### MENU-677

Windows `q7-*` of `evidence/windows.tsv` (plan r8).

- **Record.** The scan `L14116` copies the system's whole find record, 320 bytes, for each `game*.sav`. The record holds the name in 260 bytes, so no name is cut.
- **Row.** A row holds the title alone. The name goes to a second list of the dialog. The time decides the order (`MENU-582`) and is not shown; no size, map or date stands in the row.
- **Title.** The dialogs read 256 bytes from the place that the second word of the file names (`L26021`, `L13384`) and hand them on as a text. The program writes a zero within them. A file without a zero there would give a row with the bytes behind the buffer.
- **Not tested.** The routine takes the file object from the opening without a test for 0 and never looks at the count that a read gives back. The tag and the title stand in two buffers that are not cleared between files.
  - A short read overwrites only the bytes the file has. An empty file leaves the tag and the place of the file before it, passes the test and gets a row with the former title. A short file whose bytes differ from the tag gets no row. A save cut to 1
    to 4 bytes does as an empty one; for 5 to 7 bytes the place is mixed and the title was not determined.
  - A file that is listed but cannot be opened, for example one that another program holds, gives 0. The reader then enters the lock of a file object at address 0 (`L26022`): an access error.
- The typed title is bounded by the width of its line, not by a count (`SAV-1576`).

**Confidence.** High for the bodies. Medium for the wrong row and for the access error as play: nothing was run, and the frames above were not searched for a handler.

**Unknown.** The picture of both cases. Run: a copy of the EN install with two good saves; add an empty file `game0500.sav` with an older time than theirs; open Load. Then hold `game0001.sav` open without sharing in another program and open Load.

**Amends.** `MENU-582`: a file without the tag gets no row, but an empty file is taken for the one before it. **Extends.** `MENU-472`, `SAV-1576`.

**Amended.** EXP-0805 adds the following ROM1 entry points. The file scan calls the append routine twice in its code, once at L27149 and once at L27150. Appending returns the old count. Indexing and copying use the same stride.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27151 | Copy 80 dwords by value to L27152 at old count | 2 (L14116) | - |
| L27153 | Forward index to L27154 | 4 (R1220) | - |
| L27154 | Return pointer at +0x4 plus 320 times index | 1 (449930) | - |
| L27152 | Grow through L27105 if index reaches count, store 80 dwords | 1 (L27151) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

High for these static paths. The 80-dword copy length equals the 320-byte index multiplier. This copy does not test the title read.

### MENU-678

Windows `q9-*` of `evidence/windows.tsv` (plan r10).

- **Order.** Ok, Cancel and 0x45e call `L24906`, which waits for the search thread. After it the page's router `R0716` posts the closing message 0x44c. Each map's message 0x461 was posted by the thread before it ended (`L26023`), to the same window. So
  every 0x461 is delivered while the page still stands, and its row is added.
- **Choice.** Ok takes the chosen map by the number of the row at that moment. Rows are only added at the end, so a late row changes nothing.
- **Entries.** An entry is a block of 0x1c bytes with three texts. The page's end `L26014` frees each one through `L26024`. The thread itself frees the entry of a file that is not accepted.
- **A map posted with no page.** `R0526` is the arm that keeps the entry. When no page takes the message, nothing frees it.
- **Program closed over the page.** The page's end does not stop the thread first; only the arms above do.

**Confidence.** High for the arms, the wait and the freeing. Medium for the order of delivery: it rests on the system's one queue for posted messages. Medium for the last point: the way of closing the window was not followed.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-585`, `MENU-603`.

## Unread routines at L25878 to L06030 (EXP-0804)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-694 | ROM1: 18 classes of inner windows free at their end the texts, lists, boxes and pictures their constructors made. Only a talk window's script text is not among them: its closing step frees that. | High | ● active (branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/) |
| MENU-695 | ROM1: the town and training pages free pictures and sounds when closed and again at their end; closing the training page frees the school view's too, closing the Shop the merchant view's. A lightning's arrays are freed on every way out. | High | ● active (branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/) |

### MENU-694

Windows `q1-*` of `evidence/windows.tsv`. The common parts are the list of inner windows `+0x1c` and the text `+0x3c`, made by `R1219`, `R1218` and `R0773` and ended by `L25246` (`L26025`, `R1687`).

| Class table | Made by | Of its own | End |
|---|---|---|---|
| `L25720` text | `L25998`, `L18594`, `L25719` | text `+0x5c` | `L26026`, `L26027` |
| `L06234` wrapped text | `R1182`, `R0699` | text `+0x94`, lines `+0x64` | `L26028`, `L26029` |
| `L03644` label | `L25999`, `R0700`, `L18595` | text | `L26030`, `L26031` |
| `L06349` cue | `L26000`, `L06347`, `L21331` | text | `L26032`, `L26033` |
| `L06367` list | `L26001`, `L23037`, `L25166` | string array `+0x64` | `L26034`, `L26035` |
| `L13377` | `L25169`, `R0762`, `R1183` | string array | `L26036`, `L26037` |
| `L24588` diplomacy | `R1190` | three arrays `+0x98`, `+0x9c`, `+0xa0` | `L26038`, `L25272`; arrays `L26039`, `L26040` |
| `L06344` slider | `L25170`, `R1185`, `L25171` | nothing | `L26041`, `L26042` |
| `L26043` picture | `L25172`, `R0698`, `L25173` | the picture it is handed, `+0x5c` | `L26044`, `L26045` |
| `L06368` panel | `R2009`, `L26046`, `R0759` | its picture | `L26047`, `L26013` |
| `L03623` | `R0758` | its panel part | `L26048`, `L25233` |
| `L03624` talk | `R0696` | name `+0x6c` | `L26049`, `L25735` |
| `L11228` | `L11227`, `L25174` | text | `L26050`, `L26051` |
| `L11134` | `L11133` | nothing | `L26052`, `L26053` |
| `L06365` | `L11224` | string array | `L26054`, `L26055` |
| `L06366` | `L11221` | text | `L26056`, `L26057` |
| `L06362` tip | `L13510`, `L13511`, `R1261` | the panel's | `L16063`, `L26058`, `L26013` |

The eighteenth, `L03640`, has the common parts only (deleting routine `L26059`).

- **Talk window.** Its script text is a block at `+0x74`, taken by `R0720`. The class end does not free it. The closing slot does (`L12197`, `L25734`), called by the router `R0716`. `TOWN-867` found no other way to close it.
- **Face.** At a page turn `R0711` takes the old picture (`L26060`), deletes it and sets the new one (`L26061`). The last one goes with the picture control.
- **List of inner windows.** `L26062` empties it; `L26063` is its deleting routine.
- Several constructors without arguments have no caller (`MENU-604`, `MENU-679`, `DAT-102`).

**Confidence.** High: the constructors and the ends were read to their last instruction.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-625`, `TOWN-867`, `MENU-679`, `DAT-102`.

### MENU-695

Windows `q2-*` of `evidence/windows.tsv`. The pages are made once a run by `R0315` and end with the main window (`MENU-675`).

| Page or part | When closed | At its end |
|---|---|---|
| town `R0602` | `R1912` calls `L11518`, `R1913` | `L26064`, `L11519`: the same two |
| training `R2021` | `R1915` | `L11524` |
| pages of pictures `L26065` | `L25244` | `L26066`, `L25245`: picture `+0x68` |
| school view | `R1915`: `R1976`, `R2042` | `L26067`, `L12088`: `R1976`, `R2042` |
| Shop grid | sounds, by the Shop's closing `R1700`: `L16081` for each of three grids (`TOWN-836`) | `L25679`: `+0x20c4`, `+0x90`, four sounds (`L26068`, `L16081`) |
| merchant view `L09658` | `R1700`: `L25656`, `L26069` | `L26070`: `L25656`, `L26069` |
| spell book `L16050` | - | `L26071`, `L26072`: only the common parts of a window |

- **Pages of pictures.** `L26073` starts the show. A message 0x43a would lose a picture; the page is not reached (`MENU-624`).
- **Merchant view.** Its constructor without arguments `L13174` has no caller.
- **A fixed object** `L26074`, made by `L06464`, ends by `L26075`, `L26076`.
- **Lightning.** The helper `L13626` makes six arrays, `L13627` ends them. `R0610` has seven arms and one common exit; each arm ends its helper there. `R1089` does the same. The dividing routine `R1091` calls itself and frees its two arrays at its only return. The point arrays `L26077` end by `L26078`, `L26079`.

**Confidence.** High for the bodies named here.

**Unknown.** Nothing the question asks.

**Extends.** `TOWN-446`, `TOWN-907`, `TOWN-384`, `SHOP-249`, `SHOP-423`, `MENU-624`, `MENU-675`.

## Unread routines at L25865 to L25866 (EXP-0803)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-689 | ROM1: a dialog closes once, at its first answer; a box or sheet would keep a later one. The main window never forgets the address of the loss page and of the film list, so a later window there could act as they do (Medium). | High / Medium | ● active (branch candidate, amended) | [EXP-0803](../experiments/EXP-0803-unread-u/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MENU-690 | ROM1 windows remember one former holder of capture and focus. No order bringing a freed window back was found, with 2 of 35 callers of the removal read (Medium). After a third window the lowest has neither again. | High / Medium | ● active (branch candidate) | [EXP-0803](../experiments/EXP-0803-unread-u/) |
| MENU-691 | ROM1 Sound Options during the two-second fade after Stop: a second Stop ends the music at once, Play ends the fade and sets the slider's loudness, and a moved slider is stored but not heard until Play. | High | ● active (branch candidate) | [EXP-0803](../experiments/EXP-0803-unread-u/) |
| MENU-692 | ROM1 host map page: each opening reads the folder anew and chooses the first map found, not the map of the former game. A map whose file goes after that stays in the list and can be chosen; the start then fails (Medium). | High / Medium | ● active (branch candidate) | [EXP-0803](../experiments/EXP-0803-unread-u/) |
| MENU-693 | ROM1: a stored value outside a Game Options button group is kept: no row is marked and Ok stores it again. Play takes a wrong retreat as 0, a wrong formation as 1, an autohealing of 3 to 100 as that per cent of mana. | High / Medium | ● active (branch candidate) | [EXP-0803](../experiments/EXP-0803-unread-u/) |

### MENU-689

Windows `q1-*` of `evidence/windows.tsv` (plan r1); censuses `q1-loss`, `q1-film`.

- **First answer.** `R0775` marks a dialog open (`+0x5c` = 1). The router `R0716` acts on 0x445 and 0x446 only while the mark stands: `R1228` clears the mark, gives capture and focus back and stores the answer in `+0x60`, and one closing
  message 0x44c with the dialog's address goes to the main window. A second answer finds the mark at 0 and does nothing.
- **Boxes and sheets.** Their router `L25221` hands each code to the common router and then stores the code in `+0x60`, also when the dialog is already closed. The last code before the closing message is read would count.
- **In play.** Buttons post their code (`R0779`, `R0713`). The closing message is posted before a later click is read, and posted messages come first (Medium: the rule of the system). So no second answer was found to come between.
- **One deletion.** `R0709` takes the window out, finds it among some 25 stored addresses by comparison and deletes it once. A question asked inside a dialog runs its own loop, `R0736`, which ends at the closing message.
- **Addresses that stay.** Most places are set to 0 when their window goes. The place of the loss page, `+0x110`, has one store (`L16615`), and that of the film list, `+0x3a0`, one store (`L26080`). Neither is ever set to 0. Census: every use of the
  two offsets in the code of the main window, `L26081` to `L01460`.
- **What a chance would do.** A window without a place of its own, for example Game Options, Sound Options or a message box, that gets the address of the deleted loss page runs that page's arm. Its Ok then posts 0x41e (the mission is torn down, main
  menu), its Cancel 0x418 (Load). In the place of the film list Ok plays a film and Cancel posts 0x421 (main menu).
- The sizes are close: loss page 0x6c bytes, film list 0x78, Game Options 0x68, Sound Options 0x74, message box 0x78.

**Confidence.** High for the routers, the closing routine and the missing clearing. Medium for the effect in play: it needs the library to give the same address again, and nothing was run.

**Unknown.** Whether the two addresses meet in play: that follows from every allocation between the loss page and Game Options. Run: EN original, lose a mission, choose Load and load a save, open Game Options, press Ok; compare the address of the window with the dword `+0x110` of the main window.

**Extends.** `MENU-601`, `MISSION-DEFEAT-046`, `DLG-KEYS-040`.

**Amended.** EXP-0810. The sizes allow it; whether it happens is Unknown. The allocator is the program's own, not the system's: `R1567` rounds a request up to 16 bytes and serves it from its pages (`R1568`). The loss page (0x6c) and Game Options (0x68) both take 0x70 bytes, so a free place of the first fits the second exactly. With equal addresses `R0709` finds the loss page first (`L27918`): Ok posts 0x41e and the mission ends, Cancel posts 0x418. The LOAD between them makes and frees many small objects, which can take the place first. High for the sizes and the arm; whether the places meet is Unknown.

### MENU-690

Windows `q2-*` of `evidence/windows.tsv` (plans r1, r8); census `q2-remove`.

- **Taking.** `R0776` (capture) and `R0777` (focus) store the present holder of the parent in one field (`+0x40`, `+0x44`) and put the window in its place. The next taker writes over that field.
- **Giving back.** The former holder returns only if the window that gives back is the present holder.
- **Taking out.** `R0384` sets the capture to 0 if the window holds it; the focus goes to the kept former holder, or to 0 if the kept one is the window itself. The kept capture `+0x40` is not touched.
- **Three windows one over the other.** The first is forgotten when the third opens. After the third and the second have closed, capture and focus of the parent are 0, not the first window.
- **Controls.** They are freed with their window (`L25246`), whose fields go too. None is freed alone in the routes read.
- **The order that would bring a freed one back** (`MENU-625`): a lower window is taken out and freed while an upper one holds the capture and gives it back later. In the two routines read,
  `R0709` frees a window after it gave the capture back, and the message routine `R0701` frees the tip boxes (`L26082` to `L26083`), which never take it. The same routine takes the window at `+0x120` out at three more places
  (`L26084`, `L26085`, `L26086`), each time after its closing slot `+0x84`. `L23853`, at the end of the main window, takes the kept pages out and frees them (read for its calls only). Frees were not counted over the program. The census counts 35 routines that call `R0384`; the others were not read.

**Confidence.** High for the four routines. Medium for "no way found": two of the 35 callers were read.

**Unknown.** What the parent holds of a tip shown for a freed control was not read. Whether the lowest of three open windows still takes keys at once. Run: EN original, three windows open one over the other, close two with Escape, press Tab.

**Amends.** `MENU-625`: its order was looked for in two of the 35 callers of the removal and not found. **Extends.** `MENU-086`, `MENU-588`.

### MENU-691

Windows `q6-*` of `evidence/windows.tsv` (plan r3). Handler `L03131`.

- **State.** `R1170` gives 1 plays, 2 fades, 3 stopped, 4 no track open, 5 no sound buffer.
- **Stop.** In state 1 it starts the fade (`L06448`, 2000 ms). In state 2 it calls `R1233` and the music stops at once. In both cases the word `L06447`, "music wanted", becomes 0.
- **Play.** The word becomes 1 and `L26087` ends the fade. If the chosen row is the track the player is on (`L26088`), the slider's loudness is set (`R1231`) and the music goes on (`R2086`). Another row stops the old track, opens the
  chosen one (`R1232`), sets the loudness and starts it.
- **Slider.** The new loudness is compared with the present one of the buffer (`L26089`). An equal one is not stored. Another is stored; it is set at once in every state but 2. So a fade is not disturbed.
- **Slider at the fade's own value.** During a fade the buffer is quieter than the setting. A slider moved exactly to the loudness of that moment is not stored.
- **No buffer.** `L26089` then returns a value nobody has set, and nothing can be heard anyway.
- The titles come from the table by number (`L26090`, `L26091`).

**Confidence.** High: the handler and the called routines were read whole.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-076`, `MENU-474`, `MENU-476`, `MENU-617`.

### MENU-692

Windows and tables `q12-*` of `evidence/windows.tsv` (plan r6).

- **New page.** `L15881` and `L06389` make the page, empty lists and a new search thread (`R0511`). They set the chosen row to 0 and nothing else.
- **Former map.** Its name stays in the main window (`+0x6b4`), but the page only gets the address of that text and writes to it at Ok (`R0526`). Census: the page never reads it to choose a row.
- **First choice.** The first map found becomes the chosen one (`R2271`, `MENU-603`). The order is the one in which the system lists the folder.
- **No limits to keep.** The page has no control for limits or marks besides the list, the players and the chat. `L26092`, called at the first choice, does nothing.
- **Cancel** leaves the former name in the main window.
- **File gone before the opening:** it is not in the list. **File gone after it was found:** its row stays, Ok hands its name over without a test, and the mission entry `R0099` fails at the map (`MISSION-068`, `SESSION-122`).

**Confidence.** High for the page. Medium for the failed start, which rests on the older claims for this route.

**Unknown.** Nothing the question asks.

**Extends.** `MENU-603`, `MENU-585`, `SESS-100`, `ALM-MAPLIST-310`.

### MENU-693

Windows and tables `q13-*` of `evidence/windows.tsv` (plan r6).

- **Reading.** At the start `R1985` fills the options from the registry (`R1227`, `R1983`), 13 numbers of 4 bytes, and tests none. `R1982` writes them back the same way.
- **Group of three buttons.** `L26093` takes the number, the paint `R2150` marks the row that is equal to it, so none, and `L06425` gives the number back at Ok (`R1226`). A press on a row puts it right (`R2151`).
- **Arrows** (`L24406`). Up lowers a number above the rows by one at each press; Down leaves it. A negative number goes up with Down and stays with Up.
- **Check box.** The box shows bit 0 of its number (`MENU-124`), the game asks whether the number is 0. A stored 2 shows an empty box and counts as on.
- **Speed.** `R0559` cuts it to 0 to 8.
- **Play.** The numbers go to the server unchanged (`R1191`, `R0078`, `R1192`). Its arms from `L07739`:

| Setting | 0, 1, 2 | Any other number |
|---|---|---|
| retreat | 0, 10, 30 | as 0 |
| formation | 0, 2, 1 | 2, as for 1 |
| autohealing | 100, 50, 0 | 3 to 100: itself; else the old value stays (`SAV-726`) |

- **Keys.** The keys that step through a setting add 1 and take the rest of a division by 3 (`L26094` to `L21868`), which puts a positive wrong number right. A negative one can stay negative, and the notice is then a line outside the
  three texts (Medium).

**Confidence.** High for the reading, the group and the server's arms. Medium for the sight of the notice.

**Unknown.** Whether an unmarked group looks like that on the screen. Run: EN original, registry value `WimpyMode` = 5, start, open Game Options in a mission.

**Amends.** `MENU-484`: a fresh process does read stored settings at its start, so its first mission sends the formation and the retreat of the registry, not always 1 and 0. **Extends.** `MENU-073`, `MENU-074`, `MENU-123`, `MENU-124`, `MENU-501`, `MENU-135`, `MENU-615`.

## Empty handlers and fixed replies

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-704 | ROM1 distinguishes bare returns that leave the result register alone from handlers that explicitly supply a constant. The bare returns also differ in argument cleanup. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### MENU-704

ROM1 distinguishes bare returns that leave the result register alone from handlers that explicitly supply a constant. The bare returns also differ in argument cleanup.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27155` | Return, dropping c argument bytes. | pointer L27156 |
| `L27157` | Return zero. | pointer 599290 |
| `L27158` | Return zero. | pointer 599294 |
| `L27159` | Return, dropping c argument bytes. | pointer 599298 |
| `L27160` | Return, dropping c argument bytes. | pointer L27161 |
| `L27162` | Return immediately without dropping arguments. | pointer L27163 |
| `L27164` | Return one. | pointer 599300 |
| `L27165` | Return one. | pointer 599304 |
| `R2376` | Return 0x50 (80 decimal). | pointer 599404 |
| `L27166` | Return immediately without dropping arguments. | pointer L27167 |
| `L27168` | Return immediately without dropping arguments. | pointer L27169 |
| `L27170` | Return immediately without dropping arguments. | pointer L27171 |
| `L27172` | Return immediately without dropping arguments. | pointer L27173 |
| `L27174` | Return zero. | pointer L27175 |
| `L27176` | Return zero. | pointer L27177 |
| `L27178` | Return zero. | pointer L27179 |
| `L27180` | Return, dropping four argument bytes. | pointer L27181 |
| `L27182` | Return, dropping four argument bytes. | pointer L27183 |
| `L27184` | Return zero. | pointer L27185 |
| `L27186` | Return zero. | pointer L27187 |
| `L27188` | Return 100 decimal. | pointer L27189 |
| `L27190` | Return 101 decimal. | pointer L27191 |
| `L27192` | Return, dropping four argument bytes. | pointer L27193 |
| `L27194` | Return, dropping c argument bytes. | pointer L27195 |
| `L27196` | Return immediately without dropping arguments. | call L27197 |
| `L27198` | Return immediately without dropping arguments. | call L27199 |
| `L27200` | Return immediately without dropping arguments. | call L27201 |
| `L27202` | Return immediately without dropping arguments. | call L27203 |
| `L27204` | Return immediately without dropping arguments. | call L27205 |

**Unknown.** Which callers use each result. A pointer hit alone does not demonstrate dispatch.

## Window deletion and forwarding

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-705 | The listed ROM1 page and text wrappers call distinct cleanup bodies before testing bit 0. The control message wrapper instead passes all three arguments to the same receiver. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### MENU-705

The listed ROM1 page and text wrappers call distinct cleanup bodies before testing bit 0. The control message wrapper instead passes all three arguments to the same receiver.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27206` | Run L11122, then 572860 on flag bit 0. Return receiver. | pointer 599634 |
| `L27207` | Run L25278, then 572860 on flag bit 0. Return receiver. | pointer L27208 |
| `L27209` | Run L25279, then 572860 on flag bit 0. Return receiver. | pointer L27210 |
| `L27211` | Pass three arguments to R1238 and return its result. | pointer L27212 |

**Unknown.** The specific controls selected by the forwarded message.

## Control number arrays

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-706 | ROM1 uses the same dword array methods on the objects at +0x98, +0x9c and +0xa0 in R1190. Element address and store both use a four-byte stride with no local range test. | High | ● active (branch candidate) | [EXP-0806](../experiments/EXP-0806-families-b/) |

### MENU-706

ROM1 uses the same dword array methods on the objects at +0x98, +0x9c and +0xa0 in R1190. Element address and store both use a four-byte stride with no local range test.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27213` | Read count +8. | call L27214 |
| `L27215` | Set +10 unless hint is -1. Zero count frees +4 and clears +4,+8,+c. Reuse up to capacity +c. On growth initialize new entries through L27216. | call L27217 |
| `L27218` | Write argument two to buffer +4 indexed by argument one. | call L27219 |
| `L27220` | Pass index directly to L27221. | call L27222 |
| `L27221` | Return [+4] plus four times index. | call L27223 |
| `L27224` | On removal advance local cursor by four per element without touching elements. | call L27225 |

**Unknown.** Validation by other callers.


## Constant and empty slots

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-699 | In ROM1, the selected callbacks return 0, 1 or 2 or leave the return register unspecified. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### MENU-699

The empty entries discard either no argument or one dword. Constant results below apply to these bodies alone.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27226 | Return 0 | 0 | 599270+0x18 |
| L27227 | Return 0 | 0 | 599270+0x1c |
| L27228 | Empty, plain return | 0 | 599270+0x50 |
| L27229 | Empty, plain return | 0 | 597390+0x2c |
| L27230 | Return 2 | 0 | 597390+0x30 |
| L27231 | Return 1 | 0 | L09601+0x30 |
| L26999 | Empty, plain return | 1 (L26998) | - |
| R2377 | Return 0, pop three arguments | 0 | L11783+0x58 |
| L27232 | Empty, plain return | 1 (L26013) | 597730+0x7c |
| L27233 | Empty, pop one argument | 0 | 597920+0x30 |
| L27234 | Empty, pop one argument | 0 | L07691+0x30 |
| L27235 | Empty, pop one argument | 0 | L26015+0x30 |
| L27236 | Empty, pop one argument | 0 | L08083+0x30 |
| L27237 | Empty, pop one argument | 0 | 598228+0x8c |
| L27238 | Return 0 | 1 (441742) | - |
| L27239 | Return 1 | 3 (441742) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** Comparison of the result register and stack adjustment separates the stubs. The jump at L27240 goes directly to the epilogue.

**Unknown.** The meaning assigned by each indirect caller.

## Page cleanup chains

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-700 | In ROM1, slot +0x4 wrappers call the page cleanup before testing bit 0 for deletion. Two pages destroy +0x6c before the shared base. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### MENU-700

The scalar wrappers pass the original pointer to 401960 on the low flag bit and return that pointer. Table stores and call targets separate paths that end in L25233 directly, through L27241 or through L27242.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27243 | Install 598118, call L26013 | 1 (L27244) | - |
| L27242 | Install 598228, call L25233 | 7 (L27245) | - |
| L27246 | Install 598348, call L27247 | 1 (L27248) | - |
| L27245 | Install L06364, call L27242 | 1 (L27249) | - |
| L27250 | Install 598468, call L27242 | 1 (L27251) | - |
| L27252 | Run 447800, then 401960 on self if bit 0 | 0 | L06363+0x4 |
| L27253 | Forward receiver to L25233 | 1 (L27252) | - |
| L27254 | Run 447850, then 401960 on self if bit 0 | 0 | L06374+0x4 |
| L27255 | Forward receiver to L25233 | 1 (447820) | - |
| L27256 | Run L27257, then 401960 on self if bit 0 | 0 | L06375+0x4 |
| L27257 | Destroy +0x6c via R2040, then L25233 | 1 (447870) | - |
| L27258 | Run L27259, then 401960 on self if bit 0 | 0 | L06376+0x4 |
| L27259 | Destroy +0x6c via R2040, then L25233 | 1 (447980) | - |
| L27260 | Run L27261, then 401960 on self if bit 0 | 0 | L16067+0x4 |
| L27261 | Forward receiver to L26031 | 1 (L27260) | - |
| L27262 | Run L27263, then 401960 on self if bit 0 | 0 | L06202+0x4 |
| L27263 | Forward receiver to L27241 | 1 (L27262) | - |
| L27264 | Run L27265, then 401960 on self if bit 0 | 0 | L27266+0x4 |
| L27265 | Forward receiver to L27241 | 1 (L27264) | - |
| L27267 | Run L27268, then 401960 on self if bit 0 | 0 | 598008+0x4 |
| L27268 | Forward receiver to L27241 | 1 (L27267) | - |
| L27269 | Run L27270, then 401960 on self if bit 0 | 0 | 598090+0x4 |
| L27270 | Forward receiver to L27241 | 1 (L27269) | - |
| L27244 | Run L27243, then 401960 on self if bit 0 | 0 | 598118+0x4 |
| L27271 | Run L21867, then 401960 on self if bit 0 | 0 | L06377+0x4 |
| L27272 | Run L27242, then 401960 on self if bit 0 | 0 | 598228+0x4 |
| L27273 | Run L27247, then 401960 on self if bit 0 | 0 | L06233+0x4 |
| L27247 | Forward receiver to L27242 | 2 (L27246) | - |
| L27248 | Run L27246, then 401960 on self if bit 0 | 0 | 598348+0x4 |
| L27249 | Run L27245, then 401960 on self if bit 0 | 0 | L06364+0x4 |
| L27251 | Run 440239, then 401960 on self if bit 0 | 0 | 598468+0x4 |
| L27274 | Run L27275, then 401960 on self if bit 0 | 0 | L24553+0x4 |
| L27275 | Forward receiver to L27242 | 1 (L27274) | - |
| L27276 | Run L27241, then 401960 on self if bit 0 | 0 | L27277+0x4 |
| L27241 | Forward receiver to L25233 | 6 (L27263) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** Each wrapper has two direct targets with the test between them. The +0x6c paths change receiver for the first call.

**Unknown.** Flags supplied at each indirect call in play.

## Selection controls

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-701 | In ROM1, two direct cleanup paths converge on L26035. A third reaches it through L27278. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### MENU-701

Each of the three tables uses a distinct slot +0x4 wrapper. The extra forwarding step belongs to table L12175.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27279 | Run L27278, then 401960 on self if bit 0 | 0 | L06340+0x4 |
| L27278 | Forward receiver to L26035 | 2 (L27279) | - |
| L27280 | Run L27281, then 401960 on self if bit 0 | 0 | L12175+0x4 |
| L27281 | Forward receiver to L27278 | 1 (L27280) | - |
| L27282 | Run L27283, then 401960 on self if bit 0 | 0 | L13387+0x4 |
| L27283 | Forward receiver to L26035 | 1 (L27282) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The target of L27281 is the cleanup already used by the first pair.

**Unknown.** Which deletion flags each screen supplies.

## List accessors

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-703 | In ROM1, seven direct index helpers return the address of a four-byte slot. The count accessors return the value at +0x8. The helper at R2378 returns dword +0x8 minus dword +0x0. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### MENU-703

For four-byte storage the indexed result is the pointer at +0x4 plus four times the index. The accessors that forward an index do so unchanged.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27284 | Return address of slot i | 1 (447940) | - |
| R2378 | Return dword +0x8 minus dword at offset zero | 168 (L06329) | - |
| L27285 | Pass index to 448430 | 3 (L23366) | - |
| L27286 | Return address of slot i | 1 (448410) | - |
| L27287 | Return dword +0x8 | 4 (441742) | - |
| L27288 | Pass index to L27289 | 7 (441742) | - |
| L27290 | Return dword +0x8 | 4 (L26014) | - |
| L27291 | Return dword +0x8 | 5 (L14116) | - |
| L27292 | Return storage pointer +0x4 | 1 (L14116) | - |
| L27293 | Return dword +0x8 | 10 (L26440) | - |
| L27294 | Pass index to L27295 | 4 (L26440) | - |
| L27296 | Return address of slot i | 1 (L08152) | - |
| L27289 | Return address of slot i | 1 (449520) | - |
| L27297 | Return address of slot i | 1 (L15876) | - |
| L27298 | Return address of slot i | 0 | - |
| L27295 | Return address of slot i | 1 (L27294) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The seven address calculations return without a load through the computed pointer. The count getters load the field itself.

**Unknown.** Bounds enforcement by callers.

## Keys held over the main menu, text line stretch, repeated panel orders (EXP-0811)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-729 | ROM1 main menu: with Shift or Ctrl held, a press on a button gives no sound and no pressed picture. The release then posts the command of the button under the pointer, even after a press elsewhere. Alt changes nothing. | High | ✔ promoted | [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| MENU-730 | ROM1 text line: only a mouse drag uses the routine that loses the start point. Shift with Left, Right, Home or End keeps the fixed end. A double click marks nothing, a press with Shift does not extend, and Ctrl with a letter does nothing. | High | ✔ promoted | [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |
| MENU-731 | ROM1: a repeated Guard, Stand Ground or Retreat record clears the orders pending in its group, so units fed with one each sub-tick stand and take none (Medium). Repeats within one sub-tick act as the last. Swarm only arms. | High / Medium | ✔ promoted (amended) | [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |

### MENU-729

- The window routine `R0701` hands the key word of the mouse message on unchanged. The hit test `R1148` treats the button as held only when that word is
  exactly 1 (`L27919`). Shift makes it 5 and Ctrl 9. Alt is not in the word.
- With the word 1 the first region touched is kept in `+0xe0`; `+0xdc`, the region the release posts, is that region or -1.
- With Shift or Ctrl nothing is kept. `+0xdc` follows the pointer as without a button. The press finds `+0xe0` = -1, so it asks for no `Ok.wav`.

| Press, release | no key or Alt | Shift or Ctrl held all the time |
|---|---|---|
| A, A | sound, command of A | no sound, command of A |
| A, B | sound, nothing | command of B |
| A, empty ground | sound, nothing | nothing |
| empty ground, B | command of B | command of B |

- A key first pressed during the hold leaves the kept region alone. The pointer can then leave the button and `+0xdc` keeps the last region, so the release still posts it.
- The disabled buttons (`+0xe4`) are refused at the release in both cases.

**Confidence.** High: the path from the window message to the three handlers is read whole; the table is the output of a model of it.

**Amends.** `MENU-532`, `MENU-364`. **Extends.** `MENU-340`.

### MENU-730

- `L24901` has no direct call. It stands in the mouse-move slot of three classes of text line, and it acts only with the left button down.
- The four Shift arms of the key routine `R1260` (`L06495`, `L06496`, `L06497`, `L06498`) move the end that holds the caret and keep the other. When the
  caret crosses the fixed end the first stretch is dropped.
- Example, start at 5, out to 8, back to 2: the drag leaves 2..8 marked, Shift with the arrows leaves 2..5.
- Without Shift the four keys drop the stretch. Left or Home at place 0, and Right or End at the last place, do nothing and leave it.
- A double click reaches a stub (`L12103`). A press (`L24899`) does not look at Shift and drops the stretch.
- Ctrl with a letter: the key table has no arm for letters, and the character it makes lies below a space and is refused (`L19793`). Stretch, text and caret stay.

**Confidence.** High: the callers are counted by calls, jumps and stored addresses, and the arms are read whole.

**Amends.** `MENU-583`. **Extends.** `MENU-091`.

### MENU-731

- **Sending.** Each mouse move inside the button sends one record (`R0223`, `R0224`, `R0102`) and asks for the voice reply again. Swarm keeps the panel's current
  cell, so it arms once and sends nothing until the click on the map.
- **Taking.** The server empties the whole queue in every sub-tick (`R0191`). Every record makes a new Group of the same units and writes the same mode words again.
- **Not the same as the first.** The record also sets the pending order `ord+8` to 0. The group pass that writes a pending order runs once in 16 sub-ticks,
  in the same sub-tick before the queue is emptied. A record that comes later takes that order away.
- **Bound.** The repeats of one sub-tick end as the last one. At most one group decision falls in 16 sub-ticks. After the last record the units wait up to 16 sub-ticks for the next pass.

**Confidence.** High for the sending, the queue and the stores of a record. Medium that a stream of records holds the units still: it joins the read bodies, and no run was made.

**Unknown.** How many mouse moves Windows delivers in a second. Run: the one named in `MENU-543`.

**Amends.** `MENU-543`.

**Amended.** EXP-0813. The mode words are the same, the places are not: each Guard record takes centre, radii and home cells from where the units stand, and each Stand Ground record the home cells (`AI-1838`).

## Questions left open by cited claims, third part (EXP-0815)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-748 | ROM1 options dialogs: unless a text button has the focus, Enter goes to the first enabled text button in the list of controls. That is OK in Game Options and in Sound Options, where Play and Stop take Enter only with the focus. | High | ✔ promoted | [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |
| MENU-749 | ROM1: a map pan let go over the open pack or book leaves the pan mark set, so the next right click on the map cancels nothing. A right click on the figure cancels the armed mode or, with none, drops the selection. | High | ✔ promoted | [EXP-0815](../experiments/EXP-0815-cited-asks-1c/EXP-0815.md) |

### MENU-748

- **Who is asked.** The dialog offers the key to the child in focus (`R0390`). If that one answers 0, it asks all children in the order they were added (`R0642`), and only then its own key slot, which knows Esc, Tab and the arrows (`R0818`, `R0717`).
- **Who takes Enter.** Only the text button (`R0713`): it posts its command and answers 1, and it does not ask whether it has the focus. The check box (`L24408`) and the radio row (`L24406`) know Up and Down alone, the slider and the scroll bar (`R1187`) Left and Right, the list (`R0731`) the eight keys 0x21 to 0x28. A label answers 0.
- **Game Options** (`R1217`): OK is added at `L27997`, Cancel at `L27998`. Enter exports all options, sends the three party commands and closes. With Cancel in focus Enter is Cancel.
- **Sound Options** (`L06329`), order of the list: two labels, OK (id 1, `L27999`), check boxes 2 and 0x28, list 3, scroll bar 0xa, Play (id 4, `L28000`), Stop (id 5, `L28001`), then the labels and sliders 6, 7, 8. OK stands before Play and Stop. Its arm `L25254` stores 0 through `L25255` and the check box 0x28, and closes.

**Confidence.** High: the walk and every key slot of the controls named are read whole. That the window procedure hands the key to the dialog is `MENU-501`.

**Extends.** `MENU-501`, `MENU-124`.

### MENU-749

- A pan stores 1 at view `+0xd8` (`L28002` in `R1680`). Only the right release of the map view clears it (`L27085`): it then sends no cancel message `0x405`.
- Pack (`L25250`) and book answer 1 to the right release, so the map view does not get it. The mark stays until the next right release on the map.
- The figure answers 1 to the right press (`R2029`). Its right release (`R2030`) sends `0x405` to the map view, in a mission: `R0318` clears the armed mode and the chosen scroll or, with no mode, drops the selection.
- A press that begins on the map takes the capture (`L24586`). Its release comes to the map view, whose router gives it to the open pack or book under the point (`R0333`, `R0390`); the view's own slot `L27085` then does not run, so the mark stays and the capture is not given back. What the kept capture does to later clicks outside the map view was not read.

**Confidence.** High: the three releases, the mark's store and its clear are read whole. Nothing was run.

**Extends.** `MENU-544`, `MENU-636`.

## The Close button of a tip in the town (EXP-0823)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-770 | ROM1: Close on a tip in the town first deletes a mission tip that is still open and out of sight. The town tip stays; a second press closes it. | High / Medium | ● active (branch candidate) | [EXP-0823](../experiments/EXP-0823-rom1-runs-11/) |

### MENU-770

Readings `evidence/runs/readings.md`, "The tip box".

- Arm. Close posts 0x45a. The campaign arm `L12180` looks for child `0x10` of the map view `[campaign+0xd0]`. It deletes that child when there is one and is done (`L28086..L28087`). Only without one does it send the message on to
  the root view `[campaign+0xcc]` (`L28088..L28089`), where the room deletes its own tip (`MENU-137`).
- So with a mission tip left open at the win, the first Close in any room takes the mission tip, which the player does not see there.
- Seen, EN, town after mission 20, tip of mission 20 left open: first press, child `0x10` gone, the town tip still on the screen; second press, the town tip gone.
- A next mission that opens with a speech: from mission 10 to 20, with no town between, the old box stood behind the speech and the new tip replaced it at the speech's end (`MENU-525`). Through a town into such a mission was not run.
- An older run agrees: the school tip stood after the first press on its Close and was gone after a later one (`MENU-525`).

**Confidence.** High for the arm: read, and one run agrees. Medium for the shop, the inn and the school: the arm is one for all rooms (`TOWN-480`), the child was not read there.

**Unknown.** A next mission with an opening speech reached through a town. Run: leave a mission tip open, pass the town into such a mission, read child `0x10` at the speech's end.

**Extends.** `MENU-137`, `TOWN-480`, `SESS-259`.

## A click on a hired man with a thing in the hand (EXP-0824)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-772 | ROM1: a lone holder's click on a hired man drops the scroll, sword or potion at his own cell and selects nobody. The man's figure and card then show because he is under the pointer; the next press selects him. | High / Medium | ● active (branch candidate) | [EXP-0824](../experiments/EXP-0824-rom1-runs-12/) |

### MENU-772

Readings `evidence/runs/readings.md`, "A click with a thing in the hand". EN, the scene of `MENU-524`: hero at 11,11, hired men at 13,13 and 13,14.

| Thing | Man | Pointer at the release | Result |
|---|---|---|---|
| scroll, three times: a short press, a press of 700 ms, the first press of a double click | 13,13, 2 cells away | sack `[L01212]` | command 0x22 with cell 11,11; the hero stays the selected one |
| sword, in the exact steps and pauses of the older run | 13,13 | sack | the same |
| potion | 13,13 | sack | the same |
| scroll | 13,14, 3 cells away | the scroll's own picture | the same |
| scroll, second press of a double click | 13,13 | select pointer `[L06217]` | he is the one selected unit |
| nothing in the hand | 13,13 | select pointer | he is the one selected unit |

- **The word that differs** is the pointer in use, `[L00619]`, at `L28098` in the dispatcher `R0211`. The thing in the hand (`campaign+0x3cc`) makes `R0219` take the thing's picture or the sack (`L28099..L01544`), and no arm answers to these.
  With the hand empty and one unit selected the pointer over a hired man is `[L06217]`; its arm `L12880` calls the selecting routine `R0212`.
- A double click reaches `L25084`, which passes it to the press `L22931`. So its second half is a full click with an empty hand.
- The cell is the holder's, not the hired man's, also at 2 cells: bit 0 of the hired man's word `+0x18c` is 0 (read: 0x10 and 0x18), and `L28100..L28101` asks for it.
- Each command to the server came as a pair, 0x22 and 0x64, 1 to 3 ms apart. The two commands that `MENU-524` counts are thus one drop.

**Confidence.** High for the dispatcher, the pointer and the bit: read, and each case logged. Medium for a weapon and a potion: one try each.

- **The older run** (`MENU-524`) selected nobody. After the drop the hand was empty and the pointer still rested on the hired man, and the figure and card take the object under the pointer first (`MENU-070`, `MENU-207`, `UNIT-1010`). Its hero's strip still showed 2; a selected hired man leaves No hero selected.
  Two pictures of these runs show the same: the clubman's figure and card over the hero's pack, with the hero the selected unit in the log. After a real selection the strip says No hero selected.

**Unknown.** A weapon or a potion over a man 3 cells away, and a book. Run: the same scene, one press each.

**Amends.** `MENU-524`, `MENU-592`, `ITEM-366`. **Extends.** `PARTY-102`.

## A release while a page of the town covers the map (EXP-0829)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MENU-774 | ROM1: while the town or one of its rooms is up, a mouse release gives no order on the mission map. The root sends it to the shown page alone, and the map's own release handler works only when the page word is 1. | High | ✔ promoted (branch candidate) | [EXP-0829](../experiments/EXP-0829-first-town/EXP-0829.md) |

### MENU-774

RU and EN are one file. Windows of question 5 in `windows.tsv` of EXP-0829.

- **Delivery.** The town page, the shop, the inn and the school take the capture of the root view when they are shown (`R0775`, `R0776`). The root router `R0390` then gives pointer messages to that page alone (`TOWN-715`)
- **Second lock.** The map view stands under the town in the root's list. Without a capture it could be offered the release. Its handler `R0239` returns 0 unless `campaign+0x3dc` is exactly 1; the town clears that bit (`R1660`)
- **So** a held thing is not dropped on the map, a selection does not change and an armed command or Scroll gives no order (`SHOP-524`)
- **Other calls** of the order routine `R0211`: two, in the messages 0x40e and 0x40f of the map view (`R0333`). They stand behind the frame word `[L00210]`, not behind the page word. The figure in the shop can send 0x40f (`R0332`). But only the press on the map starts a frame, and it asks for the page word 1 (`L22931`); the opening of the shop ends a frame that is left (`R1315`). In the town the other senders of the two messages ask for bit 0 of the page word. So neither call gives an order there

**Confidence.** High. All three calls of the order routine, the test in the handler, the start of a frame and the senders of the two messages as constants are read.

**Extends.** `TOWN-715`, `ITEM-USE-112`.
