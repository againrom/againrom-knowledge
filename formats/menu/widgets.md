# Repeated interface widgets

The selected push buttons, sliders, scroll bars and lists are executable
classes with shared painters. Resource art supplies frame pixels; constructor
arguments and local handlers supply geometry and interaction. The contracts
below identify selected callers and leave native delivery and a complete
widget census open. — MENU-115, MENU-117, MENU-121, MENU-129

## Push buttons

The in-play menu wrapper `R1167` and dialogue pager use generic button
painter `R0768`. It draws a procedural bevel, a centered label and a
label shadow; there is no button sprite or interior fill. Bevel RGB requests
are light `(41,69,63)` and dark `(7,12,9)`. A pressed latch while inside
swaps the bevel and changes shadow distance from 2 to 4. The label stays
at the same anchor. Disabled painting applies level-3 remapping afterward.
— MENU-115

For half-open rectangle `(L,T,R,B)`, the label anchor is
`(L+trunc((R-1-L)/2)+1,T+trunc((B-1-T)/2))`, with anchor flags 10.
Menu rows are `(40,40+30*(n-1),width-48,40+30*n)` relative to the panel.
The menu's zero-color argument selects an initial grey label ramp, or gold
when enabled and hovered or focused. Focus has no separate outline here.
The dialogue pager's nonzero-color argument selects gold idle and brown
hover. Initial requested RGB is grey `(210,210,210)`, gold `(185,159,73)`
and brown `(150,90,0)`; runtime cell replacement and native quantization
remain Unknown. — MENU-115, MENU-ART-014, DIALOGUE-065

The menu button class shares the painter and the down latch but not the
release, key and character handlers. In both classes enabled down with a
parent latches and captures, and a prior latch followed by up inside
activates; outside up clears without activation. Right/bottom are
exclusive. The generic button sends its command field as the message; the
menu button sends `0x47a` carrying the command field. The menu release
handler does not recheck parent or enabled state. The menu character
handler accepts Enter (byte 13) and the lowercased caption accelerator
when enabled with a parent; its key handler declines every key. In the
generic button Enter arrives through the key handler, and parent
focus-first dispatch lets focused Cancel consume Enter before default OK.
Space has no separate local button arm. Native delivery of Enter as a
character, capture replacement and disable/deletion between events remain
Unknown. — MENU-116, DIALOGUE-045, MENU-KEY-013, MENU-086, MENU-093

## Sliders and scroll bars

Constructor `R1185`, table `L06344` and painter `R2140` are shared.
The painter reads `graphics.res::interface/scrlbars.256`. All 26 indexed
frames are 24x24. Each selected part requests shadow at offset `(4,4)`,
mode 4, then body mode 0. Disabled presentation requests level-3 remapping.
— MENU-117, MENU-129

| Orientation | First cap | Track | Last cap | Thumb | Cap state variants |
|---|---:|---:|---:|---:|---|
| Horizontal | 0 | 7 | 8 | 10 | 3 / 11 |
| Vertical, width less than height | 18 | 19 | 20 | 22 | 21 / 23 |

Mouse move writes the endcap state fields from pointer membership. These
variants are not established as press-only art. The thumb is fixed art,
without a visible/total-row size fraction in this painter. — MENU-117

For horizontal width `W`, height `H`, left `L`, top `T`, maximum `N` and
position `p`, knob hit-left is
`K=L+H-4+trunc(p*(W-2H-4)/N)` for nonzero `N`, otherwise `L+H-4`.
Hit width is 16, although the artwork is 24 wide: body is requested at
`(K+1,T)`, shadow at `(K+5,T+4)`. Pointer mapping is
`clamp(trunc(N*(x-L-H-2)/(W-2H-4)),0,N)`.
Track down and drag use that mapping. Endcaps and focused Left/Right
step `max(trunc(N/16),1)`, so speed `N=8` steps one level. Changes post
`0x46d`; release posts `0x473` and clears capture. Volume attenuation
conversion and speed-at-OK application are separate owner contracts.
The speed setter clamps 0..8 and uses rates `8,10,12,14,16,20,24,28,32`,
with integer `1000/rate` sub-tick intervals. — MENU-148

No press, drag or release of a slider asks for the shared click: every slot of
its class is followed (High). Captured effects/speech release invokes the dialog
preview; music and speed release have none. The effects change's `0x484` runs one ambient scan (ANIM-448). Capture outlives a
focus loss (MENU-401). — MENU-149 (amended), MENU-150
— MENU-118, MENU-074 (amended), MENU-076 (amended; row-retention clause partially retracted)

The sound configuration initializer sets all three volume maxima to 5000
and initial attenuation to -700. Their default arrow/endcap step is therefore
312 position units; it is not a fixed attenuation step under the quadratic
conversion. Later arbitrary range writers remain outside the selected read.
— MENU-118

The dialog stores a volume as a signed 32-bit whole number of hundredths of a
decibel, truncated from the quadratic conversion of the integer position: 0 down
to -5000 at the default range (Medium: range writers not searched). The position
itself is not stored. — MENU-308

The selected settings builders request these 24-pixel-high rectangles.
They are constructor geometry, with the existing owner confidence limits; the
Game Options rectangles are High. — MENU-073 (amended), MENU-075, MENU-400

Every Game Options check box, the speed slider and each radio group holds a
hover tip over its requested rectangle. — MENU-073 (amended)

| Owner / slider | Requested rectangle |
|---|---|
| Game speed | `(40,84,232,108)` |
| Music volume | `(258,190,W-40,214)` |
| Effects volume | `(258,240,W-40,264)` |
| Speech volume | `(258,290,W-40,314)` |

For the vertical bar, thumb travel is
`q=trunc(p*(H-3W+8)/(N-1))` for `N>=2`, otherwise zero.
Body is `(L,T+W+q-4)` and shadow `(L+4,T+W+q)`.
Arrows request `0x469/0x46a`; track above/below requests `0x46b/0x46c`.
The nondegenerate drag request `0x468` carries
`clamp(trunc((N-1)*(y-T-24)/(H-3*(W-4))),0,N-1)`.
Drawing and drag use different denominators. Vertical key arms belong
to the associated list/text control. A held-left move can be offered
to down again. While the button stays down the poll's message 0x400 does the
same, first after more than 150 ms, then more than 66 ms apart: a held arrow
repeats its request, and a held track repeats its own until the thumb lies under
the pointer, where the press becomes a drag. On a horizontal slider only a held endcap repeats. The
observed interval is Unknown. — MENU-118, MENU-119, MENU-304

Degenerate geometry, negative ranges, zero-range first paint, native drag
delivery and wheel routing outside the named help dispatcher population
remain Unknown. The bounded help wheel result does not establish global
wheel absence. — MENU-118, MENU-119, MENU-078

## Scrollable lists

SAVE/LOAD, Sound Options and cutscene builders construct shared list
table `L13377` through `R0762` or `R1183`, and shared bar class
`R1185`. These are three positive caller links, not a count of every
list in the image. — MENU-121

| Owner | List id | Initial list rectangle | Bar id |
|---|---:|---|---:|
| Save | 3 | `(40,128,W-64,272)` | 10 |
| Load | 3 | `(40,92,W-64,284)` | 10 |
| Sound Options | 3 | `(40,80,W-64,170)` | 10 |
| Cutscene chooser | 2 | builder rectangle, right reduced by 24 | `0x29b` |

Each passes font1. Pitch is font height plus 4; the list bottom becomes
`top+floor(height/pitch)*pitch+2`. Its attached bar is 24 wide and uses
that adjusted bottom. — MENU-120, MENU-121

The Load dialog is 488 x 360, centred: at 640 x 480 it is (76,60)..(564,420).
Its list paints the parent's background and four bevel lines for every visible
row, with or without an entry: (8,8,8) at the top and left, (94,115,101) at the
bottom and right. An empty row has nothing else. The selected row is darkened at
level 10 before its text at (left+4, row top). The buttons start 24 below the
adjusted bottom and are 24 high: Load at 3..7, Delete at 8..12 and Cancel at
13..17 twentieths of the width. Each is background, centred label, dark lines at
the right and bottom and light lines at the top and left. The label takes the active ink under the
pointer too, and the line colours swap only while pressed with the pointer inside.
A disabled one is darkened at level 3. — SESS-296

Selection is clamped to the item count and brought into view. The bar
position/count pair is `(selection,count)`, rather than `(top,count-visible)`.
Negative selection resets top to zero and retains the negative index.
Focused Up/Down select one row. Page Up first selects the top visible row,
then targets `top-visible`; Page Down first selects the last visible row,
then targets `top+2*visible-1`. Home/End/Left/Right have no action in this
selected key table. Down selects and posts `0x46d`, up `0x472`, and
double-click `0x444`. Help uses a derived text control with a different
top-line setter/range; its contract is separate. — MENU-120, MENU-078, MENU-079

The saved header title is appended to the list string bank, by the Save builder at
`L13385` and by the Load builder at `L23754`. Paint slot
`+2c`, `R2146`, calls row slot `+7c`, `R2147`, which retrieves the
string and draws it through `R0571`. Font1 slot `+14`, `R0767`,
reaches byte converter `R0793`. This establishes an in-image renderer;
native glyph pixels and malformed-label clipping remain Unknown.
— MENU-122, SESS-296

## Double clicks

A double click is the operating system's `0x203`. The frame's window class
carries `CS_DBLCLKS` (style `0xb`), and the frame forwards `0x203` to the root
control, whose router calls slot `+0x5c`. The game sets no double-click time
or rectangle, so the system's settings decide. Under the documented Win32
contract for a class with `CS_DBLCLKS` the message order is press, release,
`0x203`, release; that order was not read from the game or observed. The
game's press timer (`timeGetTime`, 150 ms delay), restarted by the press,
release and `0x203` arms, serves the held-button repeat; no routine read
compares press times to form a double click, a negative bounded to the routines
read. The `0x203` arm sets no left-button flag, so no held-button repeat
follows it. The game building a `0x203` of its own is excluded for literal
message ids only. — MENU-143

The poll `R0370` posts the held-button repeat (message 0x400, `wParam` 1) when more than 150 ms passed since the last mouse message
and then more than 66 ms after each repeat. It runs from 260 direct call sites and has no rate of its own; the delivered rate on a
screen is Unknown. — MENU-412

| Screen | First press (`+0x54`) | Double click (`+0x5c`) |
|---|---|---|
| Load list | selects the row under the pointer, sends `0x46d` | sends `0x444` with the stored selection; the dialog loads it, or cancels on a negative selection (an empty list) |
| Shop backpack | scroll arrow, else the grid's base press | selects the hit item; a carried item runs the borrowed character panel's item action |
| Tavern roster | selects an occupied cell | runs the press again at the `0x203` point, then hires, dismisses or opens the talk dialogue |
| Chargen statistic panel | attempts one `+` or `-` step | runs the press again at the `0x203` point: a second step attempt within the cost and 15..45 bounds; a refused step is silent |

Push buttons, list rows, Esc-panel buttons, school cells and the main menu have a stub in slot `+0x5c`. After it a
button or a cell finds no pressed state, so its second release does nothing. The main menu's release tests no latch, but
posts nothing when the held pointer left the pressed item; whether it still gets the second release after closing is Unknown. — MENU-340, MENU-195

In one EN run a double click on New Game started one game: the second release did not reach the menu (MENU-428,
Medium).

The list's double click reads no point. The other character-generation panels
have no double-click action. — MENU-144, MENU-145, MENU-146
A press on the strip under the last row stores the pointer's window y as the selection; a double click there reads past the list and most likely stops the program. (MENU-144)

## Radio buttons and check boxes

The common art is `graphics.res::interface/radiob.256`. Normal radio and
checkbox frames are 24x24; the tip variant is 16x16. Coordinates below
are draw requests relative to absolute rectangle `(L,T,R,B)`, with row `i`.
Final sprite-wrapper placement and runtime label ramp colors remain Unknown.
— MENU-123, MENU-124, MENU-125, MENU-129

| Kind / painter | Clear / selected frame | Pitch | Body | Shadow | Label |
|---|---|---:|---|---|---|
| Radio `R2150` | 0 / 1 | 24 | `(L+1,T+24*i)` | `(L+5,T+24*i+4)` | `(L+30,T+24*i+5)` |
| Checkbox `R2153` | 2 / 3 | 24 | `(L+1,T+24*i)` | `(L+5,T+24*i+4)` | `(L+30,T+24*i+5)` |
| Tip checkbox `R2155` | 4 / 5 | 16 | `(L+1,T+16*i)` | `(L+5,T+16*i+4)` | `(L+22,T+16*i+3)` |

Body mode is 0; shadow mode 4. Disabled groups apply level-3 destination
remapping. Radio selection plus focus changes the selected row's label
ramp; standard checkbox focus changes the whole group's label ramp.
The tip painter tests each row under the pointer and selects its own
inside/outside ramps. No additional pressed sprite is selected in these
three local painters. — MENU-123, MENU-124, MENU-125

Radio down selects and sends `0x46d`; focused Up/Down change the local
selection and repaint without a local notification, while Space copies
the keyboard row and notifies. Standard checkbox down and focused Space
toggle a bit and notify; Up/Down move only its keyboard row. Release is
a no-op. Tip checkboxes inherit those inputs with a 16-pixel row selector.
Parent persistence after radio key-only changes remains Unknown.
— MENU-123, MENU-124, MENU-125

## Text input

Save Game constructs generic edit table `L06349`, painter `R2157`,
requested rectangle `(40,68,W-40,92)`, id 1, font1 and its supplied ramp.
Gold uses the same edit class. Character-generation name entry is a
different class with a glyph caret and ten-byte limit. — MENU-126,
MENU-088, MENU-090, TEXT-075, TEXT-076, TEXT-NAMEIN-024
MENU-088's explicit Backspace selection-reset clause is retracted.
Backspace removes the byte before the caret, also when text is selected, and
leaves the selection fields unchanged; at caret 0 it does nothing. — MENU-369
TEXT-NAMEIN-024's former vtable base, slot index and caret-clock clauses
are partially retracted; the name-field limit and corrected class identity stand.

The generic edit asks its parent to repaint, then draws a procedural
bevel: top/left RGB `(8,8,8)`, bottom/right `(94,115,101)`. It loads
no frame art and has no own uniform background fill. Text starts at
`L+4`, vertically anchored at `T+trunc((B-T)/2)`, flag 8. — MENU-126

Selection requests level-12 remapping over the prefix-width interval,
from `T+2` to `B-2`, before text. It has no local focus gate. Focus plus
blink phase requests a white two-pixel caret at
`L+4+width(prefix(caret))`, over the same vertical interval. Message
`0x462` toggles phase when unsigned elapsed time exceeds 500 ms; reset
sets phase visible. Native visible blink interval includes delivery/repaint
cadence and remains Unknown. — MENU-126

Mouse down sets caret and selection endpoints by prefix-width hit testing;
held-left move changes selection. Left/Right/Home/End, Backspace/Delete
and Shift selection use the generic edit handlers. Native overflow clipping,
runtime glyph/ramp pixels, final Save rectangle and reopen/post-load state
remain Unknown. — MENU-126, MENU-091

## Window and dialog frames

Two concrete `lm.256` frame painters are identified in a bounded population
of 96 raw aligned static base-widget tables. This is not a global count
of every ROM1 window kind. Nonmatching or computed tables, slot `+2c`
decoration and supplied background-bitmap callers remain outside that count.
— MENU-127

| Family | Painter | Frame indices | Sizing | Selected owners |
|---|---|---|---|---|
| Normal decorative frame | `R0760` | 0..8 | normal-dialog snap below; Esc uses its own requested rectangle | Esc, dialogue, Save/Load, Game/Sound Options, cutscene chooser |
| Room-tip decorative frame | `R1975` | 9..17 | bypasses normal-dialog snap | four room-tip owners |

Normal dialogs snap `W'=trunc((W-8)/96)*96+8`,
`H'=trunc((H-104)/64)*64+104`, then center. At supplied 640x480, Game
Options is 488x424 at `(76,28)`, Sound Options 488x360 at `(76,60)` and
cutscene chooser 392x360 at `(124,60)`. These frame requests have 48-pixel
corners, 96x64 center tiles and an 8-pixel shadow band. — MENU-127,
MENU-077, MENU-ART-014, DLG-PANEL-035

Room-tip frames use 32-pixel corners, 48x32 center/horizontal tiles and
32x32 vertical tiles. Body right/bottom are reduced by 8. Interior counts
truncate `(bodyW-64)/48` and `(bodyH-64)/32`; right/bottom shadows are
requested first, offset `(8,8)`, mode 6. A nonzero normal-panel background
pointer instead paints the supplied bitmap, without local stretching.
The full owner map, bitmap-caller population and native cropping/remap
pixels remain Unknown. — MENU-127, MENU-129, TOWN-480

## Normal tooltips and hover boxes

Painter `R0371` requests green RGB `(36,44,39)` fill over
`(L+1,T+1,R-1,B-2)`, a two-color bevel `(160,120,50)` / `(80,60,24)`,
and 4x4 `Ball.bmp` corner copies at `(L,T)`, `(R-3,T)`, `(L,B-4)` and
`(R-3,B-4)`. These are requested colors/coordinates; native keying and
pixels remain Unknown. — MENU-128, MENU-129

Authored `#` breaks split lines. There is no local word wrap in the normal
split/layout/paint routines. Width is maximum measured line width plus 11,
height `14*lineCount+5`; font2 text uses inset `(5,4)` and pitch 14.
Placement starts above the pointer, shifts left for right overflow and
down for top overflow. No additional left/bottom clamp is present locally.
Oversized authored lines, other hover paths and runtime label ramp colors
remain Unknown. Stationary-pointer timing and hide transitions are separate.
— MENU-128, TEXT-HOVERPAINT-053, TEXT-HOVER-048

## Resource population and limits

The measured direct interface population excludes subdirectories: 87 EN
and 85 RU entries, with seven byte-identical `.256` banks and 54 indexed
frames per root. `lm.256` has 18, `radiob.256` 6, `scrlbars.256` 26;
`t_border.256` has one 88x108 frame. `Ball.bmp` is 4x4, 24-bit,
`t_back.bmp` 160x240, 24-bit. Indexed frames and appended data are counted
separately. A sprite header has no origin field; literal-pixel bounds are
not a widget origin. The metadata establishes this resource population,
not a complete widget/frame catalogue or native malformed-stream behavior.
— MENU-129

## Usable structure health ratios

In the installed ROM1 EN/RU population, Buildings parameter 3 is 3 for usable
classes 15/16, 1 for 28/29 and 0 for 34/35/39/40/66. With the established
structure notification and widget-8 gates, wells display current/3, switches
current/1 and the last five classes 1000/1000. Both current notification and
maximum readout substitute 1000 when the simulation maximum is zero.
That displayed value is not a simulation pool. Native first-frame visibility
and first publication after LOAD remain Unknown. — MENU-072, UNIT-155

Widget 8 skips the hover lookup while session `+0x3cc` is nonzero and then reads the primary selected object only
when exactly one object is selected; with no object it draws only its backgrounds. A non-structure object is passed
to the unit card routine, which draws the unit card text. — MENU-207

Literal localized building.txt labels for classes 15, 16, 28 and 29 remain
Unknown in this measurement. Their definition names do not supply those UI
strings. Reading rows 14, 15, 27 and 28 through the text resolver on both
roots would settle the labels. — UNIT-155

A typed character reaches the menu rows through the frame's character route and a
child walk that stops at the first row answering; two rows with the same
accelerator resolve to the earlier row in append order (Medium: L19634 unread),
unless the focus child answers first (Medium: the writer of +0x38 was not traced);
Enter matches any row. — MENU-179, MENU-116, MENU-KEY-013

In the read route (the frame's character entry, the container walk, the menu button
slot) the character is the code the operating system posts for a character
message; the image's import directory has no layout, scancode or virtual-key
translation entry (ToAscii, MapVirtualKey, VkKeyScan and the others TEXT-140
lists), and thunk callers and dynamically resolved entries were not enumerated.
The program's selector converts bytes of 0x80 and above through a string-set
word and folds every byte to lower case before the accelerator compare. Medium
that the byte depends on the layout. — TEXT-140, TEXT-LOWER-006

## Keys, slider, colours and frames of the options dialogs (first game)

- Up and Down inside a radio group move its row and stop at its ends; the focus stays. A checkbox group of one row passes the arrows on, and the dialog moves the focus
  along fixed neighbour links. Tab walks the enabled controls in the order they were added, backward with Shift. — MENU-501
- Enter goes to the text button in focus, else to the first enabled text button in the order of adding: OK in Game Options and in Sound Options, where it stands before Play and Stop. — MENU-748
- Links of the other dialogs. Load and Save: Right from Ok to Cancel, Left from Ok to Delete, Up to the list. The list's downward link goes to Cancel, but the list answers Up and Down itself, and no arrow follows that link (MENU-602). Question boxes: left to right, no way round the ends. No link was found in a
  dialog that is not named in the claim (Medium). — MENU-587
- A press on the slider between its end zones first maps the pointer to a value and moves the knob. A drag starts only when the point then lies in
  the knob. — MENU-502
- Label colours at full strength: radio rows (210,210,210), the selected row of a focused group (185,159,73); checkbox rows (185,159,73) with the focus,
  else (210,210,210); tip checkbox (150,90,0) under the pointer, else (185,159,73). A disabled control is darkened to 13/16. — MENU-503
- Drop Gold shows `dialogs.txt` rows 48 and 49 in two centred lines at y 20 and y 40, (210,210,210). The purse does not change them. — MENU-504
- Drop Gold's frame is the nine pieces of `lm.256`. The pack strip is `InvFrame.bmp`, the spell panel `SpellBook.bmp`; wider screens add side
  pictures (Medium that no other frame is drawn). — MENU-506
- The outcome page has the nine `lm.256` pieces: 296x168 after a win, 488x168 after a loss, centred. The minimap box is `CrystalR.bmp` (160x158). The character pane is
  `TextBackR.bmp` or, in the tall layout, `HumanBackR.bmp`; the character box of hero creation is `FullStatsL.bmp` (all 160x242, places Medium). — MENU-509
- The hover box of `MENU-128` draws its text at (160,120,50) with a shadow of (8,8,8), for items, spells and commands alike. `Ball.bmp` is drawn with black
  transparent. — TEXT-326

## Selection frame, panels, book and lists under a held button (first game)

- While a selection frame is drawn the pointer stays in the map view, above the spell book if it is open, else above the pack if that is open. The release, both toggles and
  any panel over the screen restore the older limit. — MENU-542
- The left button held on the text of a help panel moves it one line per repeat of the cursor poll, down in the lower half and up in the upper. It needs a text long enough for
  a scroll bar. Tips and the event dialogue were not found to scroll this way (Medium); the real rate is Unknown. — MENU-545
- In the diplomacy window Enemy and alliance of one row exclude each other; silence stands alone (MENU-546, High; it settles the Unknown of AI-1611). Above 8 rows the list
  scrolls (number Medium). The boxes of the first row below the visible ones are not drawn but take clicks (MENU-546, High / Medium).
- A player who joins or leaves, or a relation message, makes the open diplomacy window build its list anew from the stored relations. Ticks not yet confirmed by Ok are lost, and the list starts at
  its first row. Cancel and Escape copy nothing. (MENU-586, High; a second scroll bar with more than 8 rows: Medium)

## Dragging over radio groups and check boxes (first game)

A move with the left button down over a radio group acts as a press: it selects the row under the pointer and sends `0x46d`, again at every move, wherever
the press was. A check box ignores the button flag of a move, so a drag changes no bit. Game Options stores the result only with OK. — MENU-534

## Unread routines of the client, third part (first game)

- First game Save and Load: the list answers Up and Down also at its ends, so no arrow leaves it; Tab does. In Save, Down on the last row writes its title over a typed one. The name field keeps editing keys; Up, Down, Tab and Enter pass on (MENU-602, High / Medium).

## Readings of routines without a claim (first game)

- First game: a window gets its place from four numbers at 209 places in the code and from a ready rectangle at 56, all of these in the builders of dialogs and of the generation screen. The third constructor, without a place, is never run (Medium) (MENU-604, High / Medium).
- First game: new content of a list box replaces only the rows; first shown row and choice keep their numbers, and a missing row is not drawn. In the diplomacy list a press below its visible rows changes nothing (MENU-605, High / Medium).
  On the 2-pixel strip under the last row the choice becomes the pointer's window y. (MENU-605)
- First game: the end pieces and the knob of a scroll bar get their places from a message posted at the making. Before a value is set the knob stands at the start: the top of a vertical bar, the left of a horizontal one (MENU-606, High, amending MENU-078).
- First game: a plain dialog text stands at the upper edge of its rectangle: 21 calls place it at the left edge and 24 centred. Right and bottom are possible and never used. A text wider than its rectangle is neither cut nor wrapped (Medium) (TEXT-361, High / Medium).
- First game, Serial Settings: a drop field with the focus differs only in the colour of its text; its arrow has a second picture while pressed; the first row added is the value shown (MENU-644, High).
- First game, diplomacy: every command of the scroll bar (knob, line, page) sets the first shown row and the chosen row to the same number, held between 0 and the count less the rows shown (MENU-645, High, amending MENU-546).

## Unread routines of the client, fourth part (first game)

- First game dialog controls each hand over 4 bytes: a number, a text address or a row list. A list's row test lets a number equal to or above the row count read one past the end; a damaged stored serial setting reaches it (effect: Unknown) (MENU-615, High / Medium / Unknown).

## Readings of routines without a claim (first game)

- First game: a window that is freed frees its inner windows first to last and does not tell its parent; the caller takes it out before. The 84 class tables found to reach the common teardown end there. No route to a freed window was seen (Medium) (MENU-625, High / Medium, amended: MENU-690).
- First game: in a mission a right press, release or double click on the pack strip does nothing and does not reach the map under it. The buttons and the roster of the Inn and the documents page have no hover text of their own (MENU-626, High).

## Unread routines of the client, sixth part (first game)

- First game Sound Options: after Esc the player goes on posting title and time; no arm that was read uses them, and the page's own is empty, so no time is shown. A seen effect of Esc against OK: none found (Medium) (MENU-634, High / Medium).
- First game: a held mouse button repeats in 7 of 96 window classes: characteristics panel, pack, two item strips of the shop, spell book, text box, scroll bar. The panel acts on the button now under the pointer (MENU-635, High / Medium).

## Unread routines of the client, seventh part (first game)

- First game hover box: its under-picture buffer is 640 by 117, room for 8 lines; no test guards it, and from 9 lines the copy would write before the buffer. No item of the shipped tables, maps or shops has more than 8, its name included (Medium: sources). Box and drag frame are never drawn together (TEXT-411, High / Medium).
- First game outcome pages, EN letters: with no Alt, V (either case) presses Victory; only small e, l press Exit, Load Game; Continue has no working letter. At opening Enter presses Victory or Exit. RU letters: Medium (MENU-656, High / Medium).
- First game: 18 classes of inner windows free at their end the texts, lists, boxes and pictures their constructors made. The script text of a talk window is freed by its closing step (MENU-694, High).
- First game: the town and training pages free their pictures and sounds when closed and again at their end. Closing the training page frees the school view's too, closing the Shop the merchant view's (MENU-695, High).

## Readings of routines without a claim, part s (first game)

- First game, diplomacy list: no limit of rows. A rebuild deletes the old list with its boxes; the old scroll bar stays in the window without effect (MENU-680, High).

Three panel destructors go straight to child cleanup. The panel with table L01176 releases two held objects first (MENU-625).

## Dialogs, pages and settings of the client, unread routines (first game)

- First game: a parent window remembers one former holder of capture and one of focus. In the two routines read, of 35 that take a window out, no way was found for a freed window to come back as holder (Medium); after three windows one over the other the lowest has neither (MENU-690, High / Medium, amending MENU-625).

## Control slots and list storage

The four selected size slots return four bytes (MENU-615). Other slots return constants or leave the result register unspecified (MENU-699). The selection controls share a cleanup target, one through an extra forwarding step (MENU-701). Seven index helpers return a slot address at four-byte pitch. Count accessors read the field at +8. The helper at R2378 subtracts the dword at offset zero from the dword at +8 (MENU-703).

## ROM1 program paths

For item line counts, see the [related rule](../text/hover.md#rom1-program-paths) (TEXT-411).

For initial name input, see the [related rule](../hero/generation.md#rom1-program-paths) (TEXT-075).
