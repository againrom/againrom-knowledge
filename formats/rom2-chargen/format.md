# ROM2 character generator

A fresh ROM2 campaign creates its hero on two screens: pre-create
(character, difficulty, name) and detail (attributes and the chosen
skill). The scope is selected native paths in the preserved EN/RU clients
and the stored Humans templates; the original game was not run.

## Route

Main-menu New Game posts 0x425; its handler enters campaign mode 2 and
shows pre-create with `music\chrgen.wav`. OK (or Enter) with a non-empty
name shows detail; Cancel (or Esc) returns to the main menu. Detail
Accept (or Enter) commits the hero, sets scenario slots 776 and 781 and
the session difficulty, and posts 0x42e, which shows town 1. Detail Back
returns to pre-create. Only pre-create handles Esc. Every compared EN/RU
body pair is equal or differs in numeric operands (RU application fields
+0x18), except pre-create OK: its mode-2 arm, the New Game path, is the
same, while the RU arm for other modes also checks the name's length and
leading space. Six bodies on the route have no located RU entry, so their
RU equality is not measured: New Game, the campaign-mode switch, the
application command with the Accept arm, the detail show, the commit and
the cursor loader. The RU SetVar 776/781 pair sits at `L2.01108` and
`L2.01109`, EN at `L2.01106` and `L2.01107`. — R2-ENGINE-283

## Multiplayer route

By the bodies read (Medium for the order a player sees; no run): main-menu button 1 (0x426),
whose name Multiplayer is inferred (Medium), shows the EN character list view (three panels, ids
0x462, 0x461 and 0x463; what each shows is Unknown). The list holds the matching `.a2c` files of the current
directory and one last text entry. OK on that entry runs the same creation routine as New Game.
After any OK the application shows pre-create when its flag +0x480 bit 4 is clear, else a
further view (message 0x489) or the protocol list (0x451); which entry sets the bit is not read.
Cancel posts 0x421 or closes the program, by whether an application string is empty. Medium that
this route offers the campaign's choices: no mode test on it was read. — R2-ENGINE-1840,
R2-ENGINE-1844

Creation sets list object +0x30 (application +0x480) to 1. The Detail Accept ORs 4 into it and,
when the mode is not 2, writes the new character's first file from the pre-create texts and code,
the chosen statistics and skill, and the preview unit's statistics, skill experience and 12 worn
items; its section A +0x2f is 5. The pre-create and detail stores read carry no mode test.
— R2-SESSION-670 (partially retracted: the staff of a new mage)

Cross-reference (R2-ENGINE-2157): a mission started from one map constructs owners with `+0x38` cleared when Session `+0x74` is nonzero (set by mode below 2 or by map dword 0x84 above 1; Medium, R2-ENGINE-108, R2-ENGINE-334); the join refuses a character outside the bound read from map dword 0x88 (Medium for that identity, R2-ENGINE-1842); party placement draws from a drop list at Session `+0xc0` whose writer is not found; a Player without a hero joins with no party; a campaign mission is marked and targeted only for records on the `scenario.dll` available list (R2-ENGINE-430) and entered through the 0x468 case (R2-ENGINE-523), and IsMissionAvailable has no client caller (Medium, R2-ENGINE-421), so no further availability test is shown.

## Pre-create screen

| Control | Rectangle | Mask | Art |
|---|---|---|---|
| Difficulty 0..2 | (8,0), (296,0), (580,0), 48x72 | 20, 40, 60 | `level{n}on` selected, `level{n}l` hover, `level{n}lon` both |
| Heroes 0..3 | (116,44), (180,44), (392,44), (456,44), 64x244 | 80, 100, 120, 140 | `h{n}on` hover; `h{n}sel` 268x340 selected at (112,44) or (260,44); pair art `h1sel2`, `h2sel1`, `h3sel4`, `h4sel3` |
| Cancel | (16,400), 64x76 | 160 | `cancell` while hovered or lit |
| OK | (548,400), 80x76 | 180 | `okl` while hovered or lit |
| Name | (300,433)-(464,449) | – | label main.txt 365 |

The background is `mainarea` with two 15-frame torches and a `blind`
sprite played over the levels, Cancel and OK. — R2-ENGINE-284

Hero indexes 0..3 are male fighter, female fighter, female mage and male
mage (Start_MF, Start_FF, Start_FM, Start_MM). The defaults are hero 0,
difficulty index 1 and npcnames line 20; a hero click replaces a default
name with npcnames 23, 24, 26 or 25. Difficulty changes no other control.
— R2-ENGINE-285

The name is replaced only when the hero differs from the last one and the
field holds a default byte for byte: npcnames 23, 24, 25, 26 or `Unnamed`.
Line 20 has the bytes of line 23. An empty or a typed name stays (High).
— R2-ENGINE-5735

Typed characters go to the focused name field wherever the pointer rests. The
second press of a double click does nothing on the first page (High for EN; the
RU slot table was not listed). — R2-ENGINE-5748

On the detail page a press steps a statistic. A held button steps it again
after more than 150 ms and then each time more than 66 ms have passed; the
held second press of a double click does not repeat (High). — R2-ENGINE-5736

## Detail screen

| Child | Rectangle | Art |
|---|---|---|
| Stats | (0,0,160,238) | localized `graphics/chrgen/leftup.bmp`; plus and minus 20x20 |
| Stat sheet | (0,238,160,480) | `FullStatsL` and the shared stat-sheet painter |
| Skills | (160,0,480,480) | class `column`; skill `on`, `shine_off`, `shine_on` |
| Buttons | (480,0,640,238) | Inn `ButtonsArea` and `button{1,2,3}{on,off}`: Accept, Reset, Back |
| Inventory | (480,238,640,480) | the inventory panel |

Stats rows Body, Agility, Mind and Spirit have a value at (82,54+32i),
plus at (107,54+32i) and minus at (132,54+32i); the free pool sits at
(46,181). Activation shows the template with pool 0. EN Reset sets all
four to 25 with pool 100; RU Reset restores the template with pool 0.
— R2-ENGINE-286

Cost is F(v) = trunc(0.349·1.15^(v−1) + 0.5). Plus needs pool ≥
F(v+1)−F(v) and v < 45; minus needs v > 15 and refunds F(v)−F(v−1). The
producer accepts 140 − ΣF ≥ 0, else all four become 25. Every Start row
sums to 140. — R2-ENGINE-287

| Class | Selectable index 0..3 | Not selectable |
|---|---|---|
| Fighter | sword, axe, mace, pike | bow |
| Mage | fire, water, air, earth | astral |

The hit test compares four mask bytes only; the fifth skill has no click
and no art. The template main skill 1 (sword or fire) is lit until a
click. — R2-ENGINE-288

## Guidance

Under the tips mode, pre-create shows town.txt `#tips8`, then `#tips9`
after the first hero click and `#tips10` after the next difficulty click.
Detail shows `#tips5` (fighter) or `#tips6` (mage), then `#tips7` after
the first skill click. Two cycles light hero, level and button targets or
the four skills while the player hesitates. Tooltips come from main.txt
155..158, 171..180 and 273. Pre-create uses the select cursor and detail
the default cursor. The detail panel stands at (160,280)-(472,480) of the page:
its parent is the skills child. — R2-ENGINE-289, R2-ENGINE-5370

## Hero at town 1

The producer loads the Start row, sets the chosen school skill to 20,
skill 5 to 10 and the others to 0, equips a weapon for the chosen skill
and recomputes derived values; HP and mana start at their maxima. A
fighter gets an iron weapon or the Uncommon Wood Long Bow. A mage gets a
staff casting the school's spell at 20: Wood Staff for the female mage
and Uncommon Wood Staff for the male mage. Hero word +0xe is 0x21 for MF,
0x22 FF, 0x23 MM and 0x24 FM; 0x22 and 0x24 are female for both the staff
and the attribute caps.

| Template | Experience | HP max | Mana max | Speed | Sight byte |
|---|---|---|---|---|---|
| Start_MF | 7320 | 142 | – | 19 | 6 |
| Start_FF | 7320 | 123 | – | 19 | 6 |
| Start_FM | 7320 | 29 | 157 | 16 | 6 |
| Start_MM | 7320 | 42 | 99 | 16 | 6 |

Values are for template attributes before item modifiers and load.
— R2-ENGINE-290

The four Start rows store the attributes, school skill 1 at 20 and their
items; the three data.bin payloads agree. — R2-ASSET-076. The generator's
art, masks and sounds are equal in EN and RU except the localized stats
art. — R2-ASSET-075

A town-1 save carries slots 776 and 781 at scenario bank offsets 0xC20
and 0xC34. Player gold 1000 at +0x3c is Medium: the server sets 1000 when
the field is 0, but the order of that call before the first save was not
traced. Which bytes hold the hero record remains Unknown. — R2-SESSION-131

## Unknown boundaries

Item modifiers and load on HP, mana and speed, a displayed level, the
inventory content, the hero record in the SAV and live timing remain
Unknown. The sheet now has Medium local presentation contracts; its
caller admission and downstream clipping remain Unknown (R2-ENGINE-388).

## Presentation contracts

[Generator presentation](presentation.md) supplies the fixed help keys,
help-box drawing, name input, detail values, sheet anchors and tip bounds.
Local composed drawing contracts are Medium; literal guidance bounds are
High. Downstream clipping, RU shared help/sheet bindings and other panel
consumers remain Unknown. — R2-ENGINE-384, R2-ENGINE-385, R2-ENGINE-386,
R2-ENGINE-387, R2-ENGINE-388, R2-ENGINE-389

## Mana, relations, retreat, targets, cells and shields (additions)

- Maximum mana (EN recompute): when the maximum is nonzero it is rebuilt as 2·Spirit, plus k·log1.1(experience sum/5000 + 1) with k 2 for a mage and 1 otherwise, truncated, then multiplied by 1.1^Spirit/100 + 1 and truncated; a zero maximum stays and sets current mana 0; the item mana total is added after, and current mana is bounded by the maximum (R2-ENGINE-2965). The recompute is reached through slot `+0x58`; the census finds 42 indirect calls of that form (Medium: direct and register-form calls were not searched), which older claims place in the creation, equip, weight, effect, skill-raise and cheat paths (R2-ENGINE-2966).
- Relations on a direct blow: the EN blow resolver calls the hit hook with F = 0, hit or miss (R2-ENGINE-2967); between owners neutral both ways both directions turn hostile at once, and a direction whose low bits are already set, war or alliance, is left (R2-ENGINE-2968).
- Retreat against a flyer: the back-off test lists the radius-2 area list after the relation filter (R2-ENGINE-2969); a lone hostile of movement type 3 starts neither flight nor back-off, because both tests list only cell entry `+4` (R2-ENGINE-2970).
- Group target range of a caster: the selected spell's range while the caster can pay for it, else the weapon reach, when a group member holds a nonzero command byte `+0x78` (a computer-side writer of that byte is Unknown, and without one every group member uses its weapon reach); within range the distance counts as 1 (R2-ENGINE-2971).
- Cell occupants: one walking unit at entry `+4`, one flyer at `+8`, one building at `+0xc`; an instant area hits all three, a lasting area only entry `+4` (R2-ENGINE-2972).
- Shield and two-handed weapons: equipping either moves the other to the bag when the weapon's parameter 14 ("2 handed") is 2; neither equip refuses because of the opposite slot (a shield with word `+0xc` = 0 and the parameter 15 test still refuse); parameter 14 as the 2 handed column is Medium, so bows and the crossbow are never worn with a shield (R2-ENGINE-2973).

## Divergence answers: hire placement, thresholds, raised unit (additions)

- Session +0x74: the creator is called with 2 at both campaign starts, 0 at host start and restart, and app +0x5d8 at one more site; init's store +0x74 = (mode < 2) and the map build's (type-0 dword 0x84 > 1) are older claims' (Medium); the callers of L2.00283 are unread (R2-ENGINE-3708).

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

## Relation row 0, server map time and arena limit, hero return, purse, roster sweep and Church transport (additions)

- A registration writes, of row 0 and column 0 of the relation matrix, M[n][0] (the Player's +0x2c byte, 0 when it is
  2) and M[0][n] = 1; its loop writes row n and column n for each present i from 1 to 69, then M[n][n] = 0x12. A Player
  left at number 0 would have every store land in row 0 and column 0. RU `allods2.exe` is masked-equal to EN
  (R2-ENGINE-4580; amends R2-ENGINE-2073).
- RU `a2server.exe`, once in 16 frames: when the current `[Maps]` entry E has a value and E x 60000 minus the elapsed
  milliseconds is between 0 and one 16-frame step (unsigned) while the map is not marked ended, the index advances and
  wraps to the first entry, 0xc3 goes to every connection and the map is marked ended; the next map is the name at the
  new index. E is trunc(v x 60.0), so v counts hours (Medium) (R2-ENGINE-4581; amends R2-ENGINE-3052 and R2-SESSION-507).
- Before that change, gametypes 0 (cooperative) and 3 (arena) send message 0x92 code 0xc with the seconds left to every
  connection at each whole minute below 11 minutes and every 15 seconds in the last minute; gametypes 1 and 2 send
  none (R2-ENGINE-4582).
- Arena (gametype 3): when ArenaTimeLimit (minutes; below 1 means none) x 60000 is not above the arena's elapsed time,
  with the map not ended, the server sends 0x5c, writes and clears the score table, restarts the arena time and sets
  word +0x94 (health: Medium) to -50 on every unit of each human Player; it tests no flag of a started fight and does
  not change the `[Maps]` index (a map load from an unread part is not excluded) (R2-ENGINE-4583).
- At a fallen hero's return a Player that holds a unit gets that unit back; the RU server's producer reaches its
  new-character build only from a Player with no unit. Whether the returning Player still holds its unit is Medium
  (R2-ENGINE-4584; amends R2-ENGINE-1909).
- A Player made or reused with purse 0 gets 1000; a loaded character file then sets the stored purse, 0 included
  (load order: Medium). The RU server has one more, unconditional 1000 store in an unidentified arm (R2-ENGINE-4585;
  amends R2-SESSION-131).
- The multiplayer character list deletes no file; a "BlCh" file fails its magic test and stays unlisted. A sweep that
  deletes "BlCh" files whose dword at 0x4c has bit 0 set and bit 2 clear exists in EN and RU; neither holds a
  direct reference to it (R2-ENGINE-4586, R2-ENGINE-5614; amends R2-ENGINE-1852).
- Transport kind 4 is Winsock; the other kinds open COM objects. The Multiplayer Church acts only under kind 4, so under
  a COM provider a use does nothing after the kind test (R2-ENGINE-4587; amends R2-ENGINE-2632 and R2-ENGINE-3083).

A New Character's A +0x2d is the chosen face, stored through `L2.03694`; E +0x18 and E +0x1c are 0, also after a joined game (R2-ENGINE-5226, High / Medium / Unknown; amends R2-SESSION-670). The application mode word +0x5d8 is 0 for a joined client, 1 for a host with its own player, 2 for the campaign and 3 for a server-only process (R2-ENGINE-5220, High / Medium; the mode names in R2-ENGINE-1845, R2-ENGINE-5011 and R2-ENGINE-5016 are partially retracted).

- Second game: a client that is removed by record 0x97 or loses its link closes its windows, ends the mission and opens the session window of its transport; no page tells why (Medium). The RU server has the arm of the Multiplayer Church (R2-ENGINE-5613, High / Medium, amending R2-ENGINE-5436 and R2-ENGINE-1913).
- Second game: no relative branch, stored address or RVA reaches the sweep of flagged character files in RU or EN; that it never runs is Medium (R2-ENGINE-5614, High / Medium, amending R2-ENGINE-4586).
- Second game: in EN and RU the number of a `[maps]` entry limits a map's time in the server-only mode to number x 57600 session ticks; its parser has no key for a game type or another time limit (R2-ENGINE-5616, High / Medium).
- Second game: the RU client shows notice codes 0xc and 0xd as a countdown for 5000 ms, keeps the arena score through 0x5a, 0x5b and 0x5c and leaves the map on 0xc3; the EN client has no arm for them (R2-ENGINE-5617, High / Medium, amending R2-ENGINE-4582 and R2-ENGINE-4583).
- Second game: in the arena of the RU server a kill of a person by a living person gives the killer 1, allies included; a death by a monster, or by a killer who has fallen, takes 1 from the dead. The key `fraglimit` of `[settings]` sets the limit; the shipped files have none (R2-ENGINE-5760, High / Medium, amending R2-ENGINE-5617).
- Second game: the arena's result window is centred, with a title by the reason (1 score, 2 time), the players by falling score, the own row in another colour. The -50 of the round's end does not reach a hero whose fall is over (state 0x10): he left the owner's unit list; his score is cleared and he asks for the return as usual (R2-ENGINE-5761, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4583, partially retracted: when a living hero dies).
- Second game: unit word +0x94 is the current health and +0x96 its maximum: the damage object subtracts the blow from it (R2-ENGINE-5762, High, amending R2-ENGINE-4583).
- Second game: the countdown line plays `Sfx15` "message" and has the common colour of message lines, white by default (R2-ENGINE-5763, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: the RU server loads the next `[Maps]` entry by itself after the last human Player is gone, in a new session; the clients have to join again. The server-only mode of the EN `allods2.exe` goes to its main state (both Medium) (R2-ENGINE-5766, High / Medium, amending R2-ENGINE-5616, R2-ENGINE-4581).
- Second game: `allods2.exe` sends no countdown, in its server-only mode neither (R2-ENGINE-5767, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-4582).
- Second game: a message without a part 1 for the hero opens with "Nothing to say"; Ok goes on to part 2 when there is one (R2-ENGINE-5833, High / Medium, amending R2-ENGINE-2759).
- Second game: the network New Character page changes the face by two 32 x 32 arrows of the hero panel at (481, 205) and (599, 205); each release steps one list per class and sex and wraps; before a click, with the record's face 0, the start row's face stands, the list's first (Medium) (R2-ENGINE-5900, High / Medium, amending R2-ENGINE-5226 as amended).
- Second game: the character list's arrows are 80 x 60 at (280, 0) and 80 x 52 at (280, 392); a press moves the selection one row and stops at the ends; RU lights them as EN does (R2-ENGINE-5901, High, amending R2-ENGINE-5861).
- Second game: on the New Character detail page Enter is Accept and tests no points left; Escape does nothing and no attribute or skill moves by a key (R2-ENGINE-6054, High).
- Second game: plus and minus of the generator act on the press and repeat while held; a skill acts on the press; Accept, Reset and Back sound on the press and act on the release (R2-ENGINE-6055, High, partially retracted: the first delay).
- Second game: the hero sheet's hints are rows 155 to 180, 188 and 192 of `text/main.txt` by place, the same on every page (R2-ENGINE-6056, High).
- Second game: the name field plays `Letter1.wav` for every accepted character and Backspace; `Letter2.wav` and `Letter3.wav` are never chosen (R2-ENGINE-6057, High).
- Second game: the network character list shows 14 rows of 16 pixels; a held arrow does not repeat, a double click is one more press, a press on an empty place changes nothing (R2-ENGINE-6058, High, amending R2-ENGINE-5901).

## Shop, square and inn rooms (additions, set 5)

- ROM2 (EN; RU equal but for offsets) shop: a press or a held button moves the shelf by two cells and the hero's row by one; Page Up and Page Down move only the shelf, by six. Near an end the step moves what is left. (R2-ENGINE-6081, High / Medium)
- ROM2 (EN; RU equal but for offsets) shop strips: putting on the deal table requests Put_On, lifting from it Put_Off, every scroll input Scroll, even at the end; lifting from shelf or row, or putting there, none; a refused drop nofit. (R2-ENGINE-6084, High / Medium)
- Second game: the name field of the multiplayer character list is in font4, x 216 to 422 of the page, 20 high. In EN no routine tests the length: first part, bar and name of 32 bytes or more write over the flags of the character file, of 36 over the class too, of 40 over a saved pointer (the end of the program: Medium); RU cuts the typed name to 11 characters (R2-ENGINE-6140, High / Medium, amending R2-ENGINE-5860, R2-ENGINE-3932).
- Second game: after an arena round (reason 3) the RU client closes its connection as the window opens; after OK the mission ends and the connect window opens, where the player must press OK; no routine read joins the next map by itself (Medium) (R2-ENGINE-6141, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761, R2-ENGINE-5766).
- Second game: a player who leaves by the menu and one who loses his link get the same mark, Player +0xa50; no leave record was found (Medium). The hero is gone 14 to 29 ticks after the server sees the end of the link (Medium); over Winsock the mark is the clock + 300, about 4800 ticks more (EN) (R2-ENGINE-6142, High / Medium, amending R2-ENGINE-5992, R2-ENGINE-3083, R2-ENGINE-5613).
- Second game: the RU client draws score record 0xc2 in a panel at (10,20) that key W toggles in a score game from the server list; in the arena F2 or control 5 of the game menu opens the full list (R2-ENGINE-6259; the older clause on a button of the panel is retracted) (R2-ENGINE-6144, High / Medium, amending R2-ENGINE-5617, R2-ENGINE-5761).
- Second game: notices 0x100 to 0x107 of the runes are rows 0xc2 to 0xc9 of patch.txt; units of the map players `Red` and `Blue` count kills for the sides; who takes a sack with a rune gets the rest of the sack (RU) (R2-ENGINE-6145, High / Medium, amending R2-ENGINE-5615, R2-ENGINE-5863, R2-ENGINE-5760).
- Second game (RU client): a row of the arena's full list is "place. name" at the left and the score at the right edge; the panel has one line, "own place/number of names own name", and the own score apart at its right edge, or before the start patch.txt row 0xb7 or 0xb6 (R2-ENGINE-6439, High, amending R2-ENGINE-6144 [a button of the panel and the unit under the flag partially retracted]).
- Second game: the pictures of the Inn's and the shops' panels, arrows, buttons and keeper are read at each visit and freed at the close. While a shop is open the ground of its page is filled black from y 388 down, before the controls are painted (what stays visible of it: Medium) (EN; RU bodies compared) (R2-ENGINE-6497, High / Medium).
- Second game: the main window has two menu commands (close; the options box with speed and kick), but their menu 101 is loaded only by the hidden second form, and the program has no accelerator table; in play neither can come (Medium). The application itself has only the message table of the library (EN; RU bodies compared) (R2-ENGINE-6501, High / Medium).
- ROM2 EN motion with button bit 0 set selects the difficulty or hero under the pointer. The difficulty sound and tip dispatch remain on the press path. Motion alone neither replays the sound nor advances the tip. (R2-ENGINE-6469 as amended)
- Second game: on the second generator page plus costs F(v + 1) - F(v) and minus gives F(v) - F(v - 1); the steps 16 to 17 and 18 to 19 cost 0 and work with an empty pool (EN; the RU step routines are equal but for the form of one compare) (R2-ENGINE-6470, High / Medium).

- Second game: the generator's detail page and the network character list read their pictures and sounds anew at each opening; a missing picture ends the program with a message (Medium) (R2-ENGINE-6620, High / Medium).
- Second game: the ground under a hint is kept in a picture of 640 x 117 pixels, 8 lines. No test limits a hint; a ninth line, or a hint over 640 wide, writes outside the picture (damage Medium). The 50 shipped map texts stay far below (EN) (R2-ENGINE-6621, High / Medium, amending R2-ENGINE-385).

- Second game: EN: each opening of the generator page shows the first figure and keeps the difficulty. A default name is replaced by line 20 of `npcnames`, always the same (R2-ENGINE-6791), an empty one stays. In a network game a return from the sheet loses the typed name, statistics, skill and face, not the clan line; a clan line without ":" leaves the old player number. The RU routines of the opening differ in field offsets only (R2-ENGINE-6552, High / Medium; its random name is withdrawn by R2-ENGINE-6791).
- Second game (EN = RU): every OK of the character page builds a new hero from the figure. So after a return from the sheet statistics, skill and face are the figure's first ones again; outside the campaign only the clan line and the difficulty stay (R2-ENGINE-6552, High).
- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).

- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
- Second game: the parts of a shop answer a number: 2 the hero's row, 4 the deal table, 5 to 8 the shelves, 100 the keeper, 101 the buttons; the order that moves an item carries the numbers of both places and is not sent when an item is put back on the shelf it came from; 100 and 101 move no goods; when the pointer comes to the keeper the lit button is taken back (R2-ENGINE-6734, High / Medium).
- Second game: a default hero name is replaced at the opening of the character page by line 20 of `npcnames`, always the same; outside the campaign the field opens empty; a click on a figure writes its own line over a default name only (R2-ENGINE-6791, High).

- Second game (EN; RU in part): the character sheet and the character list keep the lit mark of a button at the close: the button that closed the page is lit at the next opening until the pointer moves (as seen: Medium) (R2-ENGINE-6911, High / Medium).
- Second game (EN): the flash of the generator's first page jumps among five places, three levels, Cancel and OK; 3 of 32768 draws take a sixth record that is not there (outcome Unknown) (R2-ENGINE-6921, High / Medium).
- In ROM2 EN the picture buttons and skills ignore the second press of a fast pair on the generator's second page and the character page. They store nothing and ignore its release. Plus, minus and the character list accept the second press (R2-ENGINE-7000, High).
- Second game (EN): under a box over the generator's pages or the character page no ground is kept, and the next idle step paints the page again; no trace of the box and no motion under it (Medium: parts cover the page, every box uses one loop) (R2-ENGINE-7010, High / Medium).
EN L2.00160 copies maximum health into current health after recomputation. Its role in the change from 139 to 142 is Medium. (R2-SESSION-202)

- Second game: the generator's detail page shows the `default` pointer on opening and after its first painting (R2-ENGINE-289, High).


## Static findings and limits

EN, Medium for successful template item resolution. Fresh C has nine empty keys. A previous file read supplies its keys until edited. D is rebuilt for each preview. Fighter slots 1/7/8/9/10/12 predict Iron Long Sword, Hard Leather Mail, Iron Plate Cuirass, Iron Plate Bracers, Iron Scale Gauntlets and Iron Plate Boots. Mage 1/7/8 predict the staff of the chosen skill with power 20, Uncommon Robe and Uncommon Cloak. Other slots carry word 0 and flag 0x81. See R2-SESSION-670 (partially retracted: the staff of a new mage).

EN, Medium for other screens assuming continued rendering. No immediate in-mission removal on the traced path. The hero can remain through a blocked send or retry until removal with 0x97 after the clock passes the mark. Winsock adds 300 clock steps. DirectPlay TCP/IP stops a client over 65536 queued bytes; equality alone passes. Delay depends on link and scheduling. See R2-ENGINE-5992.

- Second game: with an open quest of the Inn its page has no offer: About quest opens nothing, sends nothing and makes no direct sound, the first plaque reads `Cancel quest` and the second is empty (EN) (R2-ENGINE-3930, R2-ENGINE-3931, High).
- Second game: the middle panel of an Inn frees its pictures at the close of the page in all three Inns (R2-ENGINE-6497, High, partially retracted: the name of the release at the Druids).
- Second game, arena: a living hero who gets the -50 of a round's end dies when his fall is over; with a monster as last attacker his player's score word is then -1 while the list still shows 0 (R2-ENGINE-5760, R2-ENGINE-5761, High; R2-ENGINE-5761 partially retracted: when he dies).

- Second game: a new network mage enters with the staff of the chosen skill: Fire Arrow, Ice Missile, Lightning, Diamond Dust or Drain Life with power 20, the man with an Uncommon Wood Staff, the woman with a Wood Staff (R2-SESSION-672, R2-SESSION-670, High, partially retracted: the staff of a new mage).
- Second game: Credits opened from the main menu close to the Hall of Fame while campaign variable 768 is 120 or more, as after the last mission until New Game, a LOAD or the end of the program; else to the main menu (R2-ENGINE-442, High).
- Second game: plus and minus of the generator repeat while held, first after more than 150 ms, then after more than 66 ms each (R2-ENGINE-6055, High, partially retracted: the first delay).
- Second game: a slider and a scroll bar have no click of their own; the Close button of the tip window clicks at the press like every button (EN) (R2-ENGINE-5963, R2-ENGINE-3933, High).

- Second game: seen in play, a `first|name` of 34 bytes is written cut to 32 and the character list still opens; one of 39 bytes is written with wrong flags and ends the program at the next opening of the list; one of 43 bytes ends it at Enter (EN) (R2-ENGINE-6140, Medium).
- Second game: seen in play, a new character always starts with the first face of the list for his class and sex; no face carries over from a listed or an earlier character (EN) (R2-ENGINE-5226 as amended, Medium).
- Second game: the face arrows of the New Character page stand at y 445 to 477 of the 640 x 480 page, the panel's 205 to 237 counted from its top at 240 (EN) (R2-ENGINE-5900, Medium).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).

## Additional branch conditions

ROM2 EN preview displays signed words +0x104 and +0x108 copied from +0x94 and +0x96. Each successful stat edit rebuilds a template. Recompute caps current at the new maximum. Raising the cap alone does not refill health. (R2-ENGINE-7643)
- Second game, seen in play: a new hero's page shows less health than the greatest value (139/142, 120/123, 41/42, 28/29) because the chosen skill raises the greatest value after the template has filled both; Accept fills him (R2-SESSION-202, High / Medium).
- Second game, seen in play: Body one lower shows 132/135, raised again 139/142; the page builds the hero anew at each change and nothing heals him there (R2-ENGINE-7643, High / Medium).

## Second-game client questions: pointers, shade, shop and help (additions)

- Second game: the generator flash shows frames 1 to 14 of 15, one a paint more than 63 ms apart; no generator page draws sparkle dots (High). (R2-ENGINE-6921)

On the first page Escape requests `SFX\ChrGen\Ok.wav` if idle. On the detail page a skill double click gives one sound request and no second tip step in both editions (R2-ENGINE-283, R2-ENGINE-7000).

Campaign Accept ignores the commit return, including timeout. The normal click precedes the request and the close branch still posts 0x42e (R2-ENGINE-283).
