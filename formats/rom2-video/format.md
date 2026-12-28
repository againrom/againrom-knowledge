# ROM2 completion report and movie consumers

These contracts describe selected EN/RU single-player client consumers. They
do not specify the third-party SMK decoder, complete campaign scheduling or
rendered media equivalence.

## Selection and source families

The selected fresh campaign route reaches type-1 mission ID 10 after the
initial town interaction. Its success report acknowledgement calls the DLL
LeaveLocation output route. The enabled movie dispatcher indexes cutpaths.txt,
uses stem 1 `teleport`, tries numbered files 01..99, skips missing resources
and stops the batch on player return zero. Startup logos have a separate
dispatcher. The source families and index meaning are conditional native
contracts. R2-ENGINE-073 is partially retracted only for its world-map
record-choice clause; the clauses here stand. — R2-ENGINE-073, R2-ENGINE-074,
R2-ENGINE-075

Startup plays `video\logos\publisher.smk` and then `video\logos\nival.smk`
(EN and RU), then the intro cutscene. A key press, a click or a close in
either logo ends the logos and skips the intro (Medium: no original ran; the
movie opener is unread); a failed open counts as finished. The tail runs logos and intro only when the init flag is set and the
application string holds none of `-startserver`, `-cfg` and `.asl` (Medium).
— R2-ENGINE-1650, R2-ENGINE-1651

The success report uses general flat text slot 0x8c. The selected startup
join identifies main.res:text/main.txt row 140 and dialogs.txt rows 43/154.
Report initialization stores the supplied text pointer and constructs labels
with commands 0x41d and 0x446. These sources differ from the cached mission
text used by the selected failure report. Live table mutation remains
Unknown; the report's font, frame and input are in Outcome pages below.
— R2-ENGINE-093

## Outcome pages

Both outcome reports are popups placed by the snap of R2-ENGINE-608: the
width becomes 96k + 8 and the height 64k + 104, placed by the snap at
x = (screen width - w) >> 1, y = (screen height - h) >> 1 (arithmetic High;
that this is the drawn rectangle is Medium, the rectangle setter `L2.00637`
being unread). Children are page-relative. Measured in EN; RU is Medium except where noted.

| Page | Built | Placed size | Children (page-relative) |
|---|---|---|---|
| victory | (128,200,512,380) | 296x168, at (172,156) on 640x480 (Medium) | text (40,32,232,80); buttons (40,84,248,108), (40,108,248,132) |
| first failure | (32,100,608,380) | 488 wide, height from the text, then 64 more below | title (40,48,448,64); text area (40,68,448,h-76), h = 232, the height of the first placement, cut to y 68..146 by the text control, step 17 a line; buttons (61,H-96,427,H-72), (61,H-72,427,H-48) |

The failure text wraps at 408 pixels, or at 382 beside a scroll bar when its
lines (15 each) are higher than the control, 78. — R2-ENGINE-1300, R2-ENGINE-1301, R2-ENGINE-5379, R2-ENGINE-5438

The title starts at the left edge of its rectangle, not at the centre, in light grey. — R2-ENGINE-5552, amending R2-ENGINE-1303. RU does the same, and no stored offset takes part. — R2-ENGINE-5584

The failure page is 232 high for one wrapped text line, 296 for two to four, 360 for five, and 296 with a scroll bar
from six on (font height 15; arithmetic High, drawn rectangles Medium; EN and RU). — R2-ENGINE-5438
An EN run measured the two-line page: 296 rows from y 124, title and text rows as computed, the art behind it at 13/16. — R2-ENGINE-5438

Showing a report remaps the whole screen once through row 3 of table
`L2.07326`, which multiplies each colour channel by 13 / 16, rounded down (High; R2-ENGINE-5438), then the page paints `interface/lm.256` frames 0..8 on
its rectangle less 8 pixels at the right and bottom: a level-6 shadow pass
offset by 8 (10/16 of each channel stays, R2-ENGINE-5747), the four 48x48 corners, the 96x48 top and bottom edges every 96
pixels, the 48x64 side edges every 64 pixels and the 96x64 fill. The
children are painted after the frame, in ascending list index (High; that
the index is the append order, that a later append paints on top and that no
depth field exists are Medium: the list helpers `L2.00797`, `L2.03558` and
`L2.03557` are unread). A text child repaints the frame
under its own rectangle before its words (High). — R2-ENGINE-1302,
R2-ENGINE-4177, R2-ASSET-244

Every word uses font1. The victory words (main row 140) are anchored at the
centre of their rectangle's top edge (the anchor is High; the centring by
the font method is Medium); the failure title (slot 0x8d) is left-aligned
and the failure body is wrapped. Captions are dialogs rows 43 and 154
(victory) and indices 0x2c and 0x23 (failure). The rows main 140 and
dialogs 43 and 154 carry the Medium of R2-ENGINE-093. Normal colour is
table `L2.05264`, whose values are Unknown. RU rows reach glyphs through
the font1 mapper of R2-ENGINE-052. — R2-ENGINE-1303

| Input | Victory page | Failure page |
|---|---|---|
| release inside fires the button (High); Enter and the `~` hot letter fire it in the button's own key arm (High); that a key reaches the focused button, and the key value of the letter, are Medium | Victory! sends 0x41d (Leave route), Continue sends 0x446 | first button (0x445): main menu; Load Game (0x446): load page |
| Esc | closes with 0x446; the application's next step is Unknown | as Load Game |
| Tab, arrows | focus moves; Up and Down step focus | focus moves |
| first focus | the first child by `L2.03078` (1,0); that it is a button is Medium (the text child is child 1; the step body is read for 80 instructions) | first button (id 4, High) |

The Load Game button is set by slot +0x1c (Medium: disabled) when no save
file is found. — R2-ENGINE-1304, R2-ENGINE-1305

The victory report plays sound entry 0xe and the failure report entry
0x10 (sfx.reg Sfx14 and Sfx16, Medium) right after the page is shown; no
click sound was found in the button bodies read. — R2-ENGINE-1306

Both measured video archives contain teleport/01.smk with 6753596 bytes;
the EN/RU payload hashes differ. Only this one key exists among the 99
selected numbered teleport SMK keys in each archive. Both same-stem REG
companions are 476 bytes and have equal hashes. This bounded archive-node
measurement does not establish loose override precedence or media equality.
— R2-ENGINE-096

## Companion numeric plan

The selected open replaces the SMK suffix with `.reg`. It requests Common
startx, starty, nFadings and nPanaramings with zero defaults. Fading and
Panaraming names are one-based; preserve the native spelling Panaraming.
— R2-ENGINE-077

Selected getters mask kind with 0xe and shift right one. Result 1 selects
integer DWORD +4; result 2 selects double QWORD +4/+8. The movie consumer
stores double endpoints as float values in a 16-byte segment array. The
measured first companion has 14 records and no pool bytes. Common gives
startx=0, starty=0 and nFadings=2. Its absent nPanaramings requests the zero
default if lookup returns missing. — R2-ENGINE-097

| Segment | Start frame | End frame | Start fade | End fade |
|---|---:|---:|---:|---:|
| Fading1 | 0 | 5 | 0 | 1 |
| Fading2 | 161 | 166 | 1 | 0 |

Fading triggers when descriptor+0x374 equals the next start frame, passes
end minus start and the stored endpoints, then advances the plan index.
Panaraming sets steps at start equality, clears them and advances at end
equality; after SmackNextFrame its step adds to destination coordinates.
The first measured companion has no Panaraming records. Complete lookup,
sort and malformed-input acceptance remain Unknown. — R2-ENGINE-097

The fade step is (end - start) / frames; each frame adds it and scales the movie's 768 palette bytes. A
segment whose start frame is missed never starts, because the test is equality (R2-ENGINE-5256, High).

## Backing stream and return boundaries

The selected resource source retains member base, length and cursor. A
zero-count read positions the backing stream at base plus cursor before
returning zero. Nonzero reads clamp to the member's remaining length.
Movie open passes the source's backing handle to SmackOpen with flags
0xff000 and argument -1. Codec reads through that handle are not shown to
use the member clamp. — R2-ENGINE-096

The library `smackw32.dll` is one file in EN and RU. It takes the handle's position as the movie's start and reads
without a gap: the 104-byte header (straight into the descriptor), 4 bytes a frame of sizes, 1 byte a frame of types,
the tables (header dword +0x34), then each frame by its size dword. It never knows the member's length: once
its ring buffer exists, its 4,096-byte read-ahead passes the member's end into the next archive bytes, which no frame uses. When the file ends
inside a frame it sets descriptor +0x3a8; later frames are counted but not decoded and the wait returns at once, so
the movie ends with the last good picture (the visible effect is Medium, no run). — R2-ENGINE-5440

The outer player removes messages with PeekMessageA. IDs 0x12, 0x10,
0x201, 0x204, 0x100 and 0x104 return zero after player cleanup; 0x12/0x10
are translated/dispatched first. Other queued messages are dispatched and
the loop continues. With no queued message the player calls its tick with
argument 1. A terminating tick and an unsuccessful open both clean up and
return one. Thus one is a batch continuation value, not proof of successful
decode. The dispatcher clears its temporary presentation bit and retains
the seen bit set by this method. — R2-ENGINE-094

The active tick waits through the named SmackWait import, processes frame
plans, calls SmackDoFrame and uses presentation receiver slots +0x64/+0x80.
An unfocused buffer returns one without advancing; a receiver failure
returns zero. After processing, equality of descriptor DWORD +0x374 with
DWORD +0xc minus one returns zero. Otherwise SmackNextFrame and pan step
run. Descriptor +0xc is the header's frame count and +0x374 the current frame from 0 (R2-ENGINE-5440), so the player
ends on the last frame before the library would rewind. Hardware receiver behavior and media
fidelity remain Unknown. — R2-ENGINE-095, R2-ENGINE-5440

The receiver is a DirectDraw surface: +0x64 locks it and +0x80 unlocks it. With a sound track the next
frame waits until the played sound, plus 8 ms, reaches the frame's time. Without one it waits for a
millisecond deadline and does not catch up when late by more than a frame. The movies run at 66.66 ms a
frame, two RU ones at 40 ms (R2-ENGINE-5256, High / Medium).

## Teleport movie presentation

`teleport/01.smk` is SMK2, 640x360, 167 frames at 15 frames a second, with
one 22050 Hz 16-bit stereo compressed track; EN and RU members differ in
bytes but not in these fields. — R2-ASSET-243

The player opens the movie for a 640x360 target (the one call in the player
reached through the dispatcher) with its destination at the screen's
640x480 centring offset plus 60 rows. Its doubling branch is taken only
when twice the SMK width or twice its height fits the target. The player
does not take its doubling branch for a 640x360 SMK (High, EN); that the
blit then draws 1:1 is High: the library ignores flag 1 and doubles only on flag 2 (R2-ENGINE-5439). The destination is (0,60) on 640x480 (High) and is centred on the
640x360 target in larger modes: (80,120) on 800x600 and (192,204) on
1024x768. A 480-high SMK would be placed at the offset itself. The source
rectangle starts at the companion's startx, starty. Before the first file
and after the batch the dispatcher calls the fill with colour 0 over
`L2.07341..L2.00629`, the whole screen, and presents, so the area around the picture is colour 0: at 1024x768
192 pixels left and right and 204 above and below (Medium: the clip at that moment was not read; R2-ENGINE-5439). Three frames of an EN run have exactly this
picture and black around it (R2-ENGINE-5439). The doubling test and
the destinations are read in EN only; RU is Medium outside the three equal
player bodies. — R2-ENGINE-1307, R2-ENGINE-5439

Sound plays through the movie library with its own DirectSound choice
(argument 0) and sound switched on. The object at `L2.02992` gets two calls
before the batch and one after it; they step a counter and update an input
position, and call no music-player method (R2-ENGINE-1635). The cutscene body
stops the music player before it tests the movie-enable word, so a disabled
movie still stops the music, and no start call occurs in the body
(R2-ENGINE-1636, R2-ENGINE-1637; the unread tails, the movie library and
indirect calls are not excluded). The town gate exit (message 0x42d)
plays no movie (R2-ENGINE-1640). The movie's Fading segments ramp a 0x300-byte table frame
by frame and touch no audio (R2-ENGINE-1638). A
key press, a left or right mouse press, close or quit ends the player with
zero, which ends the whole teleport batch. The victory route then
continues as in the campaign flow, after the same fill (Medium). — R2-ENGINE-1308

Second-game multiplayer screen controls. An enabled base button requests sound entry 2 at the mouse press and none at
the release or on Enter or its hotkey; a button with bit 1 clear requests no sound and posts nothing on press, release
or the Enter and hotkey arms; its painter calls the remap `L2.03082` with 3 over its rectangle (Medium that this darkens
it), and the caption takes the other colour in the arm where +0x64 is 0 (R2-ENGINE-3933). On the Inn right panel (EN;
RU Medium), pressing Exit requests `SFX\Out.wav`; outside campaign mode (Medium), releasing About quest requests
`SFX\Talk.wav` when offers or rewards are listed; Get has no direct call of the play routine (R2-ENGINE-3930). Once
drawn (page +0x110 nonzero), a plaque's picture and caption style change only with press and hover; the caption text
depends on the page state (R2-ENGINE-3931). On panel +0x78 of the EN character page (the multiplayer page: Medium),
the presses of Accept, Delete and Cancel request Click_Ok, Delete and Undo, Rename's release requests Rename, and its
painter compares no row (R2-ENGINE-3932). The EN builders `L2.16933`, `L2.16934` and `L2.16935` create base buttons
with the listed commands; child 0xa of view `L2.08707` is disabled while its +0x68 is 0, and which screens and buttons
the owner's names denote is Unknown (R2-ENGINE-3934). These claims amend R2-ENGINE-246, R2-ENGINE-1304,
R2-ENGINE-1306, R2-ENGINE-1844, R2-ENGINE-1845 [mode names partially retracted, R2-ENGINE-5220 and R2-ENGINE-5288], R2-ENGINE-1852 and R2-ENGINE-2759.

The application mode word +0x5d8 is 0 for a joined client, 1 for a host with its own player, 2 for the campaign and 3 for a server-only process (R2-ENGINE-5220, High / Medium; the mode names in R2-ENGINE-1845, R2-ENGINE-5011 and R2-ENGINE-5016 are partially retracted).

- Second game: a message without a part 1 for the hero opens with "Nothing to say"; Ok goes on to part 2 when there is one (R2-ENGINE-5833, High / Medium, amending R2-ENGINE-2759).
- Second game: a page of six pictures of `graphics\interface\logo` opens on window message 0x427 only, which no instruction holds, so it is not shown (Medium) (R2-ENGINE-6116, High / Medium).
- Second game: a film on a screen of another format than 555 or 565 shows "Unsupported pixel format." once for each file and goes on with mask 0 (at 8 bits mask 0 and no box); only `-window` on a 24- or 32-bit desktop leads there (Medium) (R2-ENGINE-6117, High / Medium).
- Second game: the name field of the multiplayer character list is in font4, x 216 to 422 of the page, 20 high. In EN no routine tests the length: first part, bar and name of 32 bytes or more write over the flags of the character file, of 36 over the class too, of 40 over a saved pointer (the end of the program: Medium); RU cuts the typed name to 11 characters (R2-ENGINE-6140, High / Medium, amending R2-ENGINE-5860, R2-ENGINE-3932).
- Second game: the pictures of the Inn's and the shops' panels, arrows, buttons and keeper are read at each visit and freed at the close. While a shop is open the ground of its page is filled black from y 388 down, before the controls are painted (what stays visible of it: Medium) (EN; RU bodies compared) (R2-ENGINE-6497, High / Medium, partially retracted: the name of the release at the Druids).
- Second game: a film that ends, is broken off or cannot be opened goes the same way out: buffer, film and blitter closed, sound off, fades and pans freed. Each film has its own object, so the next takes over no picture, palette or place; the screen is not cleared (EN; RU bodies equal) (R2-ENGINE-6500, High / Medium).
- Second game: a lost screen surface is restored in the present, in a loop without a count and only with the focus, the ground surface once in its lock and unlock; map and working picture lie in system memory (EN) (R2-ENGINE-6463, High / Medium, amending R2-ENGINE-6002).
- Second game: lines are cut at the clip rectangle point by point; the shaded line darkens what lies under it; the light added to a dimmed bar cannot pass a channel's maximum (EN) (R2-ENGINE-6464, High / Medium).

- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).

- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
- Second game: the parts of a shop answer a number: 2 the hero's row, 4 the deal table, 5 to 8 the shelves, 100 the keeper, 101 the buttons; the order that moves an item carries the numbers of both places and is not sent when an item is put back on the shelf it came from; 100 and 101 move no goods; when the pointer comes to the keeper the lit button is taken back (R2-ENGINE-6734, High / Medium).
- Second game (EN = RU) film: while the main window has no focus the film stands: no frame, fade or pan goes on, and it resumes at the same frame. Alt or any key pressed before the switch has already ended it. Sound and a lost screen: Medium (R2-ENGINE-6942, High / Medium).

- Second game: Alt+S with a file that cannot be made or written gives a box (as seen: Medium), the program goes on and the number is spent; a cut file stays when the disk is full. In the shots of each tick a file that cannot be made ends the program (R2-ENGINE-6915, High / Medium).
- Second game (EN; RU in part): in a film the main thread serves only window messages: no session tick, no client message is taken in; network threads were not read. It waits without a pause (High). No film over a running map (Medium) (R2-ENGINE-7033, High / Medium).

- ROM2 EN movie tick with argument bit 0 set calls a loop that reads the movie pointer anew on each SmackWait attempt. (R2-ENGINE-5256)

- ROM2 EN movie plan cleanup frees the blocks at relative offsets 0, 0xc and 0x18 in that order. (R2-ENGINE-6500)

EN victory Esc preserves app+3e4 on ordinary page close. Play resuming is Medium under mask 1 and mode 2. (R2-ENGINE-1305)

EN for W 488 (Medium), OK, Delete and Cancel x edges are 73/170, 195/292 and 317/414. Load y edges 308/332, Save 287/311. Thumb 24 square at x 424, top 112..240 or 148..219 (R2-ENGINE-5826). The old Save y values are retracted (R2-ENGINE-2804).

EN inventory drag distinguishes Shift for gold (R2-ENGINE-5557, R2-ENGINE-5586). A completed ground drop of a buckler remains Unknown. (R2-SESSION-228)

EN Victory and Exit to Windows dispatch 0x41d and 0x10. No explicit save or confirmation in the inspected dispatch. Later handlers remain Unknown. (R2-SESSION-227)

## Client observations

EN frees the pointer on release by putting the saved system rectangle back. Alt+Tab alone has no demonstrated game-side release. Actual escape depends on desktop focus and capture. (Medium / Unknown, R2-ENGINE-6030)

EN requests an error box on failed capture. Whether it is visible and accepts input over fullscreen depends on display and focus. (Medium / Unknown, R2-ENGINE-6915)


## Static findings and limits

EN, High for continuation after the per-file pixel format warning and the seen bit. Visible pixels remain Unknown. Whether the logo is blank or coloured needs the external decoder and the actual display surface. See R2-ENGINE-6117.


- Second game: with an open quest of the Inn its page has no offer: About quest opens nothing, sends nothing and makes no direct sound, the first plaque reads `Cancel quest` and the second is empty (EN) (R2-ENGINE-3930, R2-ENGINE-3931, High).
- Second game: the middle panel of an Inn frees its pictures at the close of the page in all three Inns (R2-ENGINE-6497, High, partially retracted: the name of the release at the Druids).
- Second game: a slider and a scroll bar have no click of their own; the Close button of the tip window clicks at the press like every button (EN) (R2-ENGINE-5963, R2-ENGINE-3933, High).

- Second game: seen in play, a `first|name` of 34 bytes is written cut to 32 and the character list still opens; one of 39 bytes is written with wrong flags and ends the program at the next opening of the list; one of 43 bytes ends it at Enter (EN) (R2-ENGINE-6140, Medium).

With the single line title the film list has nine rows from (40,68) to (328,241), scroll bar to (352,248), OK at (56,300)..(168,324) and Cancel at (224,300)..(336,324). Only the selected row has a shade 10 bar (R2-ENGINE-6408).
