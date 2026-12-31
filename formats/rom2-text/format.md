<a id="rom2-text--identity-survey"></a>

# ROM2 text resources

ROM2 has CRLF-delimited string resources under `main.res:text/` and
`patch.res:patch.txt`. Their container form matches the positional resource
family. The native mission/dialogue conversion and selection paths below are
bounded separately from resource identity. Named character encoding and
rendered glyph identities remain Unknown. — R2-ASSET-010, R2-ASSET-011,
R2-ENGINE-049, R2-ENGINE-052

<a id="container-result"></a>

## Resource families

The fifteen ROM1 table names from `main.txt` through `credits.txt` remain
present, together with patch.txt. Additional resources include numbered
`missionNN.txt` files and `globalmap.txt`, `help.txt`, `itemserv.txt`,
`quest.txt`, `town.txt`, `docs/1.txt`. The installed mission numbers are sparse;
do not derive a contiguous list from the filename pattern. — R2-ASSET-010

<a id="encoding-result"></a>

## Stored-byte domain

The preserved ROM2 text-like archive nodes (`.txt`, `.ini`, `.lst` and
extensionless) contain high bytes in `0xe0..0xff` and 31 values of
`0xc0..0xdf` (`0xda` absent). They contain none in `0x80..0xbf`.
This is a property of that input population, not a valid-byte restriction.
— R2-ASSET-011

Only the `0xe0..0xef` portion overlaps the two source ranges of the ROM1
Russian display transform. ROM1 TEXT-CONV-001 is partially retracted and is
not a ROM2 conversion rule. A matching byte range does not establish a
matching encoding or atlas. — R2-ASSET-011, TEXT-CONV-001

<a id="not-yet-surveyed"></a>

## Reading and rewriting

Keep source strings as bytes and preserve resource/table ordering. Do not
convert using a guessed code page or reverse a presumed glyph transform.
Independent text-writer acceptance and consumers outside the paths below remain
Unknown. — R2-ASSET-010, R2-ASSET-011, R2-ENGINE-037, R2-ENGINE-052

## Campaign source and section spans

Campaign mode selects `main\text\mission%d.txt` using scenario current
location; other mode selects `main\text\quest.txt`. The whole source is
converted before CString storage. Plain briefing finds the first `#briefing`
substring and begins eleven bytes later. Failure and subobjective readers
format numbered keys and begin at match plus key length plus two. Each cuts
at next `#` or EOF; a missing key produces an empty string. This is a substring
parser, with no line anchoring or numeric token-boundary check.
— R2-ENGINE-049, R2-ENGINE-052

Failure caching begins at two. Empty entries two through four use text-table
slot `0x118 + number`; the first empty entry above four stops the cache.
Subobjective caching begins at zero and stops at the first empty entry. The
two installed mission 10 files each contain one briefing, two failure and
eleven event tags, and no subobjective section. An objective state value does
not supply a missing source label. UI failure selection uses `reason - 2`
as the cache index. Initial dispatch to the briefing request remains Unknown.
— R2-ENGINE-049

The 0x431 arm passes cache entry `reason - 2`, through an accessor with no
bound, to the failure report, so a mission whose cache holds E entries
covers reasons 2..1+E: the `#failure<reason>` section, or text-table slot
`0x118 + reason` for an empty 2..4. A reason below 2 or above 1+E indexes
past the filled entries; what the screen shows then is Unknown. That entry
i holds the i-th filler result and that the report shows it under title
slot 0x8d are Medium (unread helpers). After one report the arm sets
+0x3e8 = 1 and shows no further report until +0x3e8 is cleared; where it is
cleared is Unknown. — R2-ENGINE-629

In both roots the 46 mission texts yield 214 cache entries, equal in key and
source: 3 to 8 per mission, with slot entries only in missions 10, 20 (3
and 4), 30, 32 and 40 (4). Every reason a triggered instant 5 stores has its
`#failure<reason>` section except mission 96's 5, past its three entries.
Mission 110 also holds a bare `#failure` tag. — R2-ENGINE-630

The events that fail a mission and the section each selects are composed in
R2-ENGINE-631.

## Event and page selection

At UI message `0x433`, ordinary IDs format `event%d` and construct a dialogue
when UI bit eight is clear; otherwise the ID enters a deferred collection.
IDs 250, 253, 254 and 255 use separate branches; 255 forwards a failure reason.
Packet reachability is outside this bounded UI contract; the replay is below.
The dialogue loader lowercases its formatted `#<key>` search key, takes its
first substring match plus key length plus two, and cuts at next `#`. An
absent section creates an empty body. The copied body retains loaded bytes;
the `npc` control test uses a temporary lowercase copy. — R2-ENGINE-050

The loader tests no byte after the key. A header with a trailing space is accepted
in EN and RU: the two skipped bytes are the space and CR, the body starts with LF,
and the part scan passes it on the way to the first `<`. EN ships 137 such headers
and RU 136 (3 event, 93 and 92 failure, 41 briefing headers), among them event14, event15 and event16 of mission40.txt. The
subobjective and failure readers skip and cut in the same way and keep the LF (High;
its look Medium); the briefing reader is R2-ENGINE-049's (Medium). — R2-ENGINE-5321

The deferred collection is a queue. An ID that arrives with bit eight set goes
to its end. The finished-child close arm clears bit eight; when the UI word is
then exactly 1 and the queue is not empty, it reposts element 0 as `0x433` and
removes it. One close reposts one ID, the oldest; with another UI bit set the
ID waits for a later close. Bit eight is set by the modal push that ends the
builder, so a second event ID that arrives before the first dialogue closes is
queued and reposted at that close (EN and RU; the arrival in one tick, bit 8
set by the builder and the array helpers Medium; the screen Unknown).
— R2-ENGINE-3531

With an absent section the dialogue holds one text row and one button. The
row is 0x98 bytes, id 0xa in EN (0xb in RU), at x 0x30, y 0x24, width 0x1ac,
height 0xac, with the literal `Nothing to say` in font1. Its constructor stores the string at +0x94 and splits it into
lines with font1; its paint draws the lines through font1's draw slot +0x14
(Medium for the paint as the row's slot; the screen is Unknown). — R2-ENGINE-3532

The search runs on one shared text buffer that holds `town.txt`,
`globalmap.txt`, `quest.txt` or a mission file, whichever loader ran last;
which file it holds when TALK runs is Unknown. The RU destination of the mission
text is the same global string (RU L2.01456; R2-ENGINE-1682); the 14 and 2
unclassified references to the EN buffer stay Unknown. When the find returns -1 the
loader leaves a one-byte empty body and a clear control flag (EN High; RU
Medium, the RU find was not read). That the find returns -1 for an absent
section rests on an unread callee (Medium). The first-town TALK body
appears to ignore the builder's result and still call TalkTo (Medium).
Whether the page then draws an empty box or closes is Unknown.
— R2-ENGINE-343, R2-ENGINE-344, R2-ENGINE-1682

Cross-reference (R2-ENGINE-2141): the only formatted text-file names in the client and server images are `main\text\mission%d.txt` and `main\text\Docs\%d.txt`; no text file named after a map is found (Medium).

The part counter starts at zero and advances before reading. `<...>` headers
are scanned in source order; temporary lowercase headers match the substring
`part=<number>`. The first admissible alternative is selected. Hero flag bit
four satisfies `iamfemale`, its absence `iammale`; bit two satisfies
`iammage`, its absence `iamfighter`. `npc=` reads a decimal ID from five
characters. `npcalive=` requires a controlled-unit lookup result by NPC ID;
`npcdead=` requires no result. A combat-health meaning is not established.
— R2-ENGINE-051

After a matching header the body begins after LF and ends at NUL or before
the next header after backing up to CR. `sound=` reads a quoted name through
the next quote or an unquoted name through semicolon. Missing sound clears
the name; missing tune yields minus one. `tips=` updates a retained value.
Malformed headers, LF-only input and numeric-prefix collisions remain
acceptance Unknowns. — R2-ENGINE-051

Selected bodies enter a wrapped text control and can select an NPC portrait.
The button emits `0x470` to advance; exhaustion optionally posts `0x45b` with
tips and closes through `0x445`. Nonempty speech names form
`speech\<name>.wav`; default names exist for particular town-dialogue key
families. The two mission 10 files have no explicit sound headers and their
event keys match none of those default families, so this page route selects
no speech name. EN event7 has four parts; RU has three. — R2-ENGINE-051

The page plays its name at SoundSpeechPos on the first page and on each
Next. An empty name takes the first family word of the section key in the
order talk, about, accept, reject, then keeper, man or guard, and becomes
`<family>\%04d%c%sp%02d` (`about\%04dt000p%02d`; keeper, man and guard use
`town\`): the header's NPC, a letter, the key's trailing digits padded with
`0` to three, and the part. The letter is `t` unless the header has a hero
token or the NPC is 21; then the hero's female and mage bits give `f`, `a`,
`m` or `s`. Only `town.txt` sections carry a family word (EN 176, RU 174; Medium: the
census model, while the unit lookup it needs is unread); the global-map, quest and
mission files request no speech through this page route; other script audio
routes are not characterized. Every requested name equals a `speech.res` key
in both roots after the census's mapping of `\` to `/` and its case fold (the
archive lookup is unread, Medium); EN holds 12 and RU 20 keys that no
page or shop name format can request. The shop name formats and the shop
route are outside this page. — R2-ENGINE-802, R2-ASSET-208

The ordinary event dialogue starts as a 580x240 rectangle at (30, 120). Its
placement rounds the width to 8 + 96k and the height to 104 + 64k (488x232)
and centres the box on the screen: (268, 268) at 1024x768 (the numbers on
screen are Medium). Enter and Esc post `0x470` as the button does. The modal
push sets UI bit eight (EN +0x404, RU +0x41c), so later events defer while
the box is open; in EN the bit also stops the edge routine and six panel
redraws per pass (seven call sites, two of them alternatives). Whether the simulation stops is Unknown. — R2-ENGINE-608,
R2-ENGINE-609

The first-mission signpost, 10.alm Pointer id 42, runs node 25: operation 2,
parameter 19, event 19 (the node step is Medium). `#event19` occurs once in
each mission10.txt; each body is one `<` header line and one text line, both
ended by CR LF. The EN line is the 29 bytes of "To Great Mage Skrakan's
Tower"; the RU line is 23 bytes. — R2-ASSET-152

## Mission conversion and font1 index

The native whole-file mission loader appends NUL and calls
`CharToOemA(buffer, buffer)` before storing the converted string. Static
evidence identifies that import, not a named Windows code page or its result.
The font selector is initialized from the last non-NUL byte of `main\id`
minus ASCII zero; it is zero in installed EN and one in installed RU.
Other selector writers remain unenumerated. — R2-ENGINE-052

When the selector equals one, the byte mapper adds `0x30` to `0x80..0xaf`
and `0x10` to `0xe0..0xef`; other bytes pass through. Under other selector
values all bytes pass through. Drawing then subtracts `0x20` and truncates to
a byte for the glyph/advance index. Width measurement uses the same mapper;
space and tilde paths have separate handling. — R2-ENGINE-052

The dialogue selects font1 with spacing two and the resource base
`graphics\font1\font1`; `.16` supplies sprites and `.dat` four-byte advances.
The two installed font1 nodes match across locales and the advance node has
224 entries. Pixel identity, Unicode glyph labels, the source encoding and
runtime Windows conversion remain Unknown. — R2-ENGINE-052

`help.txt` and fourteen CR LF row tables, `npcnames.txt` among them, take the
same conversion at start-up. The program names no code page. Every RU source
byte above `0x7f` is a letter of code page 1251, `0xc0..0xff`. With OEM page
866 (Medium: a system setting) these become `0x80..0xaf` and `0xe0..0xef`,
the two ranges the mapper moves; the first byte of `main.txt` row 140 goes
from `0xcc` to `0x8c`. — R2-ENGINE-5373

### Documents page

`docs/1.txt` is the text of the documents panel. Item `0xe4d`
(`Quest Documents`), put on a sheet slot, opens that 640x480 page; the text
wraps in (92,72)-(548,416), 21 lines a page. The picture page
`interface/docs/1.bmp` has no found add (Medium). The item goes back to the
strip. — R2-ENGINE-5377, R2-ENGINE-5672

Glyph index of a byte above 0x7f (EN and RU read; glyph shapes Unknown):

| Byte | EN (selector 0) | RU (selector 1) |
|---|---|---|
| 0x80..0xaf | glyph 0x60..0x8f | glyph 0x90..0xbf |
| 0xb0..0xdf | glyph 0x90..0xbf | glyph 0x90..0xbf |
| 0xe0..0xef | glyph 0xc0..0xcf | glyph 0xd0..0xdf |
| 0xf0..0xff | glyph 0xd0..0xdf | glyph 0xd0..0xdf |

The draw advances x by the glyph's advance plus the font's spacing. A `~`
followed by another byte draws a line and no glyph; `~~` draws one `~`; a space
adds half of slot +0x24 before its advance. The RU input ranges 0x80..0xaf and
0xe0..0xef are the 64 Cyrillic letters of code page 866, so RU maps a byte
above 0x7f onto the glyph range of a code page 866 letter, EN onto glyph
b - 0x20 (the 866 reading is Medium, an inference from the ranges; glyph shapes
Unknown). — R2-ENGINE-3533

| font1 advances (`graphics.res` `font1/font1.dat`) | EN zero / nonzero | RU zero / nonzero |
|---|---|---|
| glyphs 0x00..0x5f | 1 / 95 | 1 / 95 |
| glyphs 0x60..0x8f | 15 / 33 | 15 / 33 |
| glyphs 0x90..0xbf | 0 / 48 | 0 / 48 |
| glyphs 0xc0..0xcf | 15 / 1 | 15 / 1 |
| glyphs 0xd0..0xdf | 0 / 16 | 0 / 16 |

The 64 glyphs that RU letters reach all have a nonzero advance. — R2-ASSET-472

Map text reaches the clients as raw bytes: the Player builder copies the
type-5 name to Player +0x18 with no conversion, and the type-7 arms read node
names and texts raw. EN maps a byte above 0x7f onto glyph b - 0x20, RU onto the
glyph range of the code page 866 letter of the table above (the 866 reading is
Medium). Neither map editor imports `CharToOemA`, `OemToCharA` or their buffer
forms from USER32 (a scan of ten named imports in USER32 and KERNEL32; 24
conversion references, `GetOEMCP` and the wide-character calls, unread); what
the editor stores is Medium (the system's ANSI code page). — R2-ENGINE-3535
No type-5 player name, node name, node text or trigger prefix of the 59 EN and
83 RU installed maps holds a byte above 0x7f. — R2-ASSET-471

## Controlled NPC keys and membership

Selected EN/RU native paths populate the lookup word at client unit+0x1dc
from zero, a builder argument, a copied unit word, server-unit u16+0x14c or
an optional packet WORD. This NPC word differs from packet u16+0x12, the
entity key used to insert/remove the controlled map at receiver+0x9d0.
The selected synthetic builder body contains no direct map insertion.
— R2-ENGINE-069, R2-ENGINE-070

The selected packet branch creates an absent unit when flags&0xa0 is nonzero.
State byte 5, selected by unit i16+0x104 below -600, reaches removal only for
entity keys below 0x6000. A reset loop separately deletes/removes map entries.
Units leave the map on state 5, on two messages, when their tick ends, at an area reset and at an inn reset.
The NPC word is never tested for uniqueness: 113 (map, number) pairs occur more than once, over 30 of 46 campaign maps (R2-ENGINE-5258,
High / Medium). Among several units with one word a lookup returns the first in bucket order of the entity
key (R2-ENGINE-5254, High / Medium). Combat-death-to-absence equivalence remains Unknown. Preserve the lookup meaning of `npcalive=` and `npcdead=`.
— R2-ENGINE-070

Native name parsers transfer parameter slots 55/24 into server-unit+0x14c;
the second replaces a WORD above 10000 by (word/10)%1000. The association
with the Data.bin Units/Humans serverID schema is Medium. A native load-time
join, NPC registry section-ID equality and arbitrary authored key domains
remain Unknown. — R2-ENGINE-072

## First campaign dialogue and result routes

The selected fresh campaign takes initial raw type 2/ID 1 from the DLL.
Stage-10 EnterInn supplies packed 0x300a0205. TALK formats npc517talk10
from low-word ID and 12-bit topic, then immediately forwards that packed
value to TalkTo. Its three-bit kind 3 unlocks type-1 ID 10. Both town
resources contain that header once. Page acknowledgement is not the unlock
gate in this selected body. Availability supplies the location pointer and
its ID supplies the mission path; the two IDs are distinct. R2-ENGINE-073 is
partially retracted only for its world-map record-choice clause; the clauses
here stand. — R2-ENGINE-073

In both selected result ticks, the session failure register takes priority
over the win counter. Victory's general-table report uses slot 0x8c and
its button sends 0x41d. With campaign mode and win flag set, the client
calls DLL LeaveLocation and consumes its outputs. Failure's first report
instead uses cached mission text at reason minus two. Its selected close
choices lead to menu or save-slot selection; those branch bodies contain
no direct call through the bound LeaveLocation pointer. Other failure
selectors, actual later loading and automatic initial briefing dispatch
remain Unknown. The claim's
repeated mission-10 reason 19 is retracted; the failure sources are
composed in R2-ENGINE-631. — R2-ENGINE-074

## First campaign movie table

The enabled native dispatcher indexes cutpaths.txt by DLL movie output.
The table's CRLF rows supply stems; installed index 1 is teleport. The
dispatcher tries files 01..99 under the selected stem, skips missing files
and stops on native player return zero. Mission-10 Leave supplies output 1.
This establishes a conditional first-movie route, not later movie ordering
or audiovisual equivalence between locales. — R2-ENGINE-075

## Selected success report sources

The native report stores the supplied general-table text pointer at +0x7c;
its actual vtable initialization method passes that pointer to a text
control. The selected startup source join maps flat slot 0x8c to main.txt
row 140. Both main sources have 369 CRLF rows. The report's dialogs
table indices 0x2b and 0x9a select rows 43 and 154 in 176-row sources;
their constructed commands are 0x41d and 0x446. Selected EN strings are
`Mission Completed`, `~Victory!` and `Continue`. RU row hashes and lengths
differ; a named encoding or rendered correspondence is not established.
The CRLF loader calls CharToOemA. Live table mutation, the full startup
schedule and complete generic input bindings remain Unknown. — R2-ENGINE-093

Both outcome reports draw every word in font1. The victory words are
anchored at the centre of their rectangle's top edge (the anchor is High;
the centring by the font method is Medium); the failure title,
general-table slot 0x8d (main row 141, Medium), is left-aligned above the
wrapped cached failure text. The failure buttons use dialogs indices 0x2c
and 0x23 (row 35 is the load caption); the caption of row 44 is not read
here. A RU row reaches the glyphs through the font1 byte mapper.
— R2-ENGINE-1303

The failure title has alignment 0 and starts at (40,48). Colour table L2.05264 is (14i, 14i, 14i), so the outcome words are light grey, 210
at entry 15 (amending R2-ENGINE-1303). — R2-ENGINE-5552
The font draw moves a text only for alignment bits 1, 2, 4 and 8. RU passes 0 for this title too. — R2-ENGINE-5584

A chat text of one line feed gives one blank row; line feeds at the start of a text are trimmed (amending R2-ENGINE-5260). — R2-ENGINE-5551
Alt+U posts, in order: heading, one line feed, broken units, Humans, types 1 to 199, the monster total, the mission total. — R2-ENGINE-5583

Outside the campaign the mission entry loads `text\quest.txt` in place of `mission<N>.txt`; in the campaign it loads `mission<N>.txt`
alone (amending R2-ENGINE-613 and R2-ENGINE-2141). `quest.txt` holds #quest and #treasure sections only, so the
briefing and objective texts are not filled. — R2-ENGINE-5588

## Inn card and unit-type rows

The inn statistics card uses zero-based `main.res:text/main.txt` rows 15..20
(attribute, Health and Mana labels), 83 and 84 (`Enemy`, `Mercenary`), 190
(`spellcaster`) and 191 (`Armor piercing`) in EN and RU. Unit type names are
`text/unitname.txt` rows indexed by the type number: rows 1, 15 and 24 are
Peasant, Crossbowman and Mage. — R2-ASSET-145

## Unit names from npcnames.txt

`main.res:text/npcnames.txt` has 2371 CRLF lines in each root (EN 2030 empty,
RU 2021). Lines 0..19 are `Mercenary` / `Наемник`, except RU line 6
`Катапульта`; lines 20..26 hold the hero and companion names; lines 2107..2110
are `Peasant` (RU `Крестьянин`, `Крестьянка`, `Крестьянин`, `Крестьянка`) and line 2111 is `Elder` /
`Староста`. — R2-ASSET-218

EN client unit messages 0x6c, 0x6e, 0x6f and 0x70 store the optional word as
unit +0x1dc and split a 24-byte packet name at `|` into +0xec and +0xf8. When
+0xec is then empty and +0x1dc is nonzero, +0xec takes `npcnames.txt` line
+0x1dc - 1 (zero-based line index Medium: accessor `L2.02400` unread; that all four
message types reach the step is Medium). A packet name wins over the word's line. — R2-ENGINE-908

RU runs the same step; its line index is Medium because the RU pool loader is
unread. — R2-ENGINE-909

The EN server sends the packet name only when the server unit's string +0x80
is non-empty; the RU sender `L2.00060` equals it under the address
mask (R2-ENGINE-5168). — R2-ENGINE-910

The sheet's first-line test is strlen of +0xec in both roots, so the sheet
draws +0xec and +0xf8 when +0xec is non-empty and the type label otherwise.
The objective formatter names a unit by line +0x1dc - 1 when +0x1b8 & 0x11 is
set, else by its type name (kinds 1, 4 and 11 by the case tables; Medium). No EN
hover or dialogue-heading reader of +0xec was found among the 161 linear-sweep
sites, of which the sheet, formatter, message line and overlay were opened
(Medium; RU not censused). — R2-ENGINE-911

The shared hint box shows no unit name (Medium). A hover stores the entity in view +0x9a8, and the side panels draw its
sheet with the same lines (R2-ENGINE-5259, High / Medium). In its picture state the panel shows the hovered unit's full picture and no name; one run saw this for a companion, a hired knight and a hostile animal (R2-ENGINE-5259).
In the sheet one villager had the single line Peasant, another Elder (R2-ENGINE-5259, R2-ENGINE-912).

Composed (Medium): the 34 placed headmen show line 2111, `Elder` / `Староста`;
their type label, `unitname.txt` line 1 (`Peasant` / `Крестьянин`), shows only
with an empty +0xec and word 0. The server name is witnessed empty only for 3
EN placements on maps 20 and 30; the RU sender is Unknown. — R2-ENGINE-912

Composed (Medium; IDs 1..7): a hire with an empty server name
shows line ID - 1, `Mercenary` in EN and `Наемник` in RU (`Катапульта` for ID 7),
not the type label. No RU save exists. IDs 8..20 would show lines 7..19, but no row of the installed data has them
(R2-ENGINE-5259, Medium). — R2-ENGINE-915

Unknown: the RU server-name sender; the writer of server `+0x80` for placed
units; the unit-message arm's earlier exits. — R2-ENGINE-910, R2-ENGINE-908, R2-ENGINE-914

## Hover text rows and label hotkeys

Game Options takes hover texts from `text/dialogs.txt` rows 0x33 (Speed), 0x3b
(Formation), 0x40 (Retreat) and 0xae (auto-cast). The titles are rows 0x32,
0x3a, 0x3f, 0xa6, 0xaa and 0x96. The 12 check boxes have no hover text (High).
— R2-ENGINE-5730

In a button label the character after the first single tilde, in lower case, is
the hotkey and replaces the one the caller passed; `~~` is skipped (High).
— R2-ENGINE-5746

## Menu, save and load page rows

`main.res:text/dialogs.txt` has 176 CRLF rows in EN and RU. The save and
load pages use zero-based rows 0 and 1 (`Ok`, `Cancel`), 24..28 (load page
texts and `<<< Empty Slot >>>`), 29..33 (save page texts), 144, 151
(`Load Saved Game`), 157 and 158 (`Delete` and its tip). The in-game menu
uses rows 34, 35, 37, 77 and 40 for Save, Load, Sound Options, Abort Game and
Return; the Cut Scenes popup uses row 153 (`View Cutscenes`).
`patch.res:patch.txt` has 119 EN and 214 RU rows; rows 50 and 51 belong to
the delete confirmation around the save label, and rows 102 and 103 to the
web server list popup. The row texts are not quoted. The RU row roles are
Medium.
— R2-ASSET-098, R2-ENGINE-441

The application key routine posts 0x41f for Esc only when application
+0x404 is 0 and the mode is 2; in a mission Esc posts 0x416. F2 posts 0x41a,
and F3 posts 0x418, when the mode is 2 and application +0x404 is 0 or 1. — R2-ENGINE-1181

## Automatic-casting labels

The installed `main.res:text/dialogs.txt` source uses zero-based rows 167..169
for EN `Own`, `Allies`, `Neutral`; row 170 is `AutoCast mode:` and rows
171..173 are `Minimum`, `Average`, `Maximum`. A CP1251 view of the corresponding
RU source gives `Своих персонажей`, `Союзников`, `Нейтральных`, `Автокастинг:`,
`Минимальный`, `Средний`, `Максимальный`. Selected RU options code requests
rows 171..173 for control `0x8d`. The source-to-native-table binding is Medium;
runtime code page and rendered RU glyphs remain Unknown. — R2-ASSET-085

EN stored ASCII labels and indices retain High. The explicit RU source view
and source-to-native binding retain Medium. Their first support predates the
160-window limit; the later completed comparison at a conservative minimum
of 169 windows is excluded from confidence. — R2-ASSET-085

The separate `text/main.txt` rows 218..220 name EN `Autohealing off`,
`Occasional autohealing on`, `Frequent autohealing on`; they are not established
as the three options labels by the selected binding. Their input-dispatch and
feedback correspondence remain Unknown. — R2-ASSET-085

The selected RU loader binds the options dialogs receiver to
main/text/dialogs.txt. Target checkbox IDs 0x83/0x84/0x85 use source indices
167/168/169; combo 0x8d uses 171/172/173. A separate key-feedback receiver
loads patch/patch.txt and requests indices 115..117. That patch text population
was not read, so its feedback labels remain Unknown. The main.txt autohealing
labels cannot supply those values. Native pool mutation, conversion and
rendered glyphs remain Unknown. — R2-ASSET-088

## Spell text

`spell.txt` holds 29 spell names and a final empty line in both roots; spell
row r is line r-1 on items, in spell lists and in the mask-driven `Spells: `
list. The EN names of lines 15 and 21 differ from the data rows' names.
`spells.txt` holds 24 hover entries and a final empty line, in spellbook
slot order; a fixed 24-entry executable table lists one row number for each
slot, and the match of those numbers to the `spells.txt` names, which rests
on an uncommitted name order, is Medium. Rows 9, 14, 15, 28 and 29 have no
slot. Hover lines add `main.txt` labels 117, 118,
123, 124, 182..187 and 217. Both files have the same line counts in EN and
RU and differ in text bytes. — R2-ASSET-103, R2-ENGINE-444, R2-ENGINE-449

## Mission speaker picture and crop operands

The read EN/RU dialogue route resolves a client unit by its NPC word. For
the non-paperdoll branch it forms `graphics\infowindow\<InfoPicture><N>.bmp`
from the unit type and its +0x28 value, omitting N when it is 1. The composed
route is Medium: string/registry helpers and the creature variant tail remain
open. Missing NPC-registry records do not by themselves select an empty
portrait. Failed bitmap-open handling reaches error/termination calls;
an unresolved actor's allocated surface has no established pixel contents.
— R2-ENGINE-582, R2-ENGINE-818

The read face builders pass native destination `(8,7)`. Source operands are
`(36,140,108,232)`, or `(X,144-Y,X+72,240-Y)` for type 0x40..0x66 when
its program-table pair has Y other than -1. These operand tuples are High;
their mapping to decoded BMP and final child pixels is Medium. The requested
boxes are 72 by 92 or 72 by 96 in an 88 by 108 result surface. The child painter
repaints the background, clears (8,7)-(80,101) and draws the whole surface at the child's
corner. It sets no clip; only the global clip rectangle applies (that it is the whole
screen then is Medium). — R2-ENGINE-819, R2-ENGINE-5319

Mission 10 names keys 21,616,623,651,2000 in both languages. Conditional on
the measured placements reaching matching client units and variants, keys
616,623,651 select Ogre.bmp, Troll4.bmp, Dragon4.bmp; predicted top-origin
BMP boxes are `(10,44,82,140)`, `(15,21,87,117)`, `(7,49,79,145)`.
The join, variant conversion and pixel prediction are Medium. Exact hero
and paperdoll layers for 21 and 2000 remain Unknown. — R2-ENGINE-821

The painter itself cuts no pixel of these three pictures: each fills (8,7)-(80,103) of the
surface. — R2-ENGINE-5319

The mission info panel uses the same picture names. For a hovered creature with
`+0x28` = 2 it draws the text sheet without a picture when its flag `+0x70` is 0, and only
`<InfoPicture>2.bmp` when the flag is nonzero; 30 unit types ship picture 2 (High /
Medium). — R2-ENGINE-5311

Speaker 23 is Dina (npcnames line of 23). In mission 40 the one placed record with that
identity is the map's own Mage_Hero. No town key with a 23 header has a number below 49; EN
mission43 event8 names 23 and RU does not (High / Medium). — R2-ENGINE-5312

The read npc.reg and units.reg key-name census supplies no key containing
rect, crop or portrait. This is a bounded Medium negative; other names,
registries and reader routes remain open. — R2-ENGINE-820

Cross-reference (R2-ENGINE-2113): the string census over EN and RU
`allods2.exe`, RU `a2server.exe` and EN and RU `scenario.dll` finds no string
matching `variab`, `vars`, `regist` or `.reg` other than the loader keys, the
unread `VariableSize`, REG paths, error texts and imports; register names that
match none of the patterns are not searched (Medium).

## Dialogue page speech opening

The selected EN/RU dialogue open constructs part counter zero and calls
modal open, which invokes the real dialogue +0x80 method after a no-op
+0x78. The page increments to part 1; 0x470 advances it later. Explicit
nonempty sound= wins over the talk/about/accept/reject/keeper/man/guard
family default; the request is speech\<name>.wav at SoundSpeechPos.
The helper for NPC word 21 searches for a class-tested object with that word
and has a fallback call. EN's read fallback writes flags 0x56, selecting
speaker letter s. The RU body is equal. The file of letter s exists for all
ten town sections whose first part names 21, in both roots; whether it is heard
is Unknown. Full living-hero identity and composition through collection/modal
helpers remain Medium. — R2-ENGINE-802, R2-ENGINE-865, R2-ENGINE-5320

The sound loader/play code depends on an object pointer cleared on
selected EN/RU startup failures and release. Complete lifetime and audible
output remain open. Name resolution has a disk fallback after archive
miss in the read EN path; normalized archive-key equality is not the
whole contract. — R2-ENGINE-866, R2-ENGINE-870

In both main.res files, zero-based text/main.txt rows 288 and 289 contain %s. Row 290 contains %d, %02d, %s in order. The three quest section keys and five reward section keys are present at the listed rows. The committed measurements leave the argument meanings, recovery advice and on-screen use unconfirmed. %02d specifies a minimum width of two. R2-ASSET-215 records the reward headers and R2-ENGINE-344 the earlier dialogue-builder references (R2-ENGINE-2370).

## Companion names and identities 22 and 23 after LOAD (additions)

In EN SAV every unit keeps its name string and its identity word: SAVE writes the name length-prefixed and the identity word packed in one dword, and LOAD reads both back (R2-ENGINE-3093). The Player's LOAD appends every actor of its groups to its unit list again, so a companion held in a Player group is listed again by the code read, the producer's test finds it at the next inn entry and builds no second one (Medium; one original-written Kaarg save holds identity 23, R2-ENGINE-3247) (R2-ENGINE-3093, R2-SESSION-302, R2-SESSION-296). The identity is the client's name word; with an empty name the client shows lines 21 and 22 of the NPC name text, and a non-empty name is sent instead (R2-ENGINE-3093, R2-ENGINE-910). No writer found gives an existing companion a custom name: names come from the character record, the player character, "Hero" template keys, one unit-creating message, copy and LOAD (R2-ENGINE-3093, R2-ENGINE-910).

In one run of the original (one save, one LOAD, one inn entry) on an original-written Kaarg save holding identity 23, LOAD gave one unit of word 23 with an empty name, the inn entry ran the producer's found arm (the word it searched is not read) and not its build, and SAVE after the visit held the same three units; message 0x49, which makes and names one unit, showed no sender in the immediate scan of EN `allods2.exe` (the calls of its five `push 0x49` rows are unread) (R2-ENGINE-3247, R2-ENGINE-3093). A second EN run on another Kaarg save read the producer's first record word 23, equal to the found unit's `+0x14c`, with no build (consistent with R2-ENGINE-1229) and one unit of word 23 at the save after the visit; that the found arm searched that word is a reading (Medium) (R2-ENGINE-3281, amending R2-ENGINE-3247; R2-ENGINE-1228, R2-ENGINE-3093).

## Inn records, formation byte, mana bound, attack cuts and book IDs in runs (additions)

In runs of the EN original on original-written saves (a poke is a memory write standing in for a game event and is named where it bears on the answer): the Kaarg inn list held one companion word (22) and six words outside 21..30, which each took the arm at `L2.15403`; in the second visit the Human constructor ran six times (the first visit's builds were not counted) and none of the six was serialized, and no word 23 was held (R2-ENGINE-3370, amending R2-ENGINE-3281 and R2-ENGINE-1229). The Player block's `+0x1f` read 2, 2, 1, 2 in town, after mission entry, after the lane set Formation Mode On and after the abort load (the option names are the lane's reading of the dialog, Medium), `+0x20` read 25 and the other 34 bytes 0 (R2-ENGINE-3371, amending R2-ENGINE-3092). Mana raised above the maximum by a poked cost of -1 is lowered by the recompute's store `L2.10754` at its next run (the `new` column of the `rc9a` rows is byte-reversed), and 17 casts in one launch with the unit's `+0x68` nonzero were not charged (R2-ENGINE-3372, amending R2-ENGINE-3278 and R2-ENGINE-2914). With hostile attack bytes and the hero's water word poked, the water word cut attack kind 1 after the spread was drawn (the draw's distribution is Unknown) and kind 2 of element byte 2; kind 2 of element byte 0 and kind 0 were not cut (R2-ENGINE-3373, amending R2-ENGINE-3274). An element whose ID byte was written to 40 was cast and a fault at `L2.15402` followed; the saved file written after the write, loaded, gave an element with ID 40 that was cast and a fault at `L2.13578` followed (faults read from launch logs, not committed: Medium); an element whose ID byte was written to 3 was cast and charged its own cost word, and the spell it shows is not identified; no run reaches an element of ID 40 or 3 by play (R2-ENGINE-3374, amending R2-ENGINE-3245, R2-ENGINE-3280 and R2-ENGINE-3086).

A hired knight's first and second equips (a shield, a Long Bow) each read parameter 14 = 2 of the weapon in hand and the other item left the hands; after the third equip the hands and the bag are in the lane's notes only (Medium; R2-ENGINE-3375, amending R2-ENGINE-3200 and R2-ENGINE-2973). A potion Effect poked to tag 2 with value -5 lowered Body and its modifier byte by 5 for less than 82 s, and a potion whose list count was poked to 0 changed neither (R2-ENGINE-3376, amending R2-ENGINE-3046). With Agility poked to 1, a step with vector (-1, 0) ran its counter `+0xac` from 1 to 255 and cleared, while a walk record read at a zero-vector step re-planned every 33 actor steps until the next order; no committed row shows the hero's cell (R2-ENGINE-3377, amending R2-ENGINE-3275 and R2-ENGINE-3106). After LOAD a walk record read at a zero-vector step equalled the at-save read in nine fields and four `+0x1c8` list entries; the `+0x1e4` list is rebuilt at each re-plan (R2-ENGINE-3378, amending R2-ENGINE-3279). Both addresses where a cast of a written ID 40 faulted lie on the path of ordinary cost-10 casts, 0.25 s apart, nine of ten logged casts before any poke (R2-ENGINE-3379, amending R2-ENGINE-3374 and R2-ENGINE-2807).

## Book element IDs, step cells, death at health 0 and teach scrolls in runs (additions, second set)

In runs of the EN original on original-written saves with memory writes: an element whose ID byte was poked to 3 was
cast on the target its own row picks and attached an Effect object of ID word 3, and an element of ID 16 poked to ID 21
was cast at hostiles (R2-ENGINE-3490, amending R2-ENGINE-3374 and R2-ENGINE-3245). `L2.15402` reads a dword through the
record that the table at L2.05912 gives for the cast ID and `L2.13578` a dword of the element's row (R2-ENGINE-3491,
amending R2-ENGINE-3379); the process ended at `L2.15410` after an ID byte was poked to 40. With the Agility poked to 1 a
click left the step counter at 1 of 256 for 56 s (the zero-vector state of R2-ENGINE-3106); at speed word 15 a one-cell
step changed the cell byte between counter 9 and 10 of 19 (R2-ENGINE-3492, amending R2-ENGINE-3377). A health word
poked to 0 ran no death in the 10 s before a cast reached it (R2-ENGINE-3493, amending R2-ENGINE-3206). A bag scroll
poked to a teach first Effect ran no item use when dropped on the mage's portrait (R2-ENGINE-3494, amending
R2-ENGINE-3112).

## Divergence answers: hire placement, thresholds, raised unit (additions)

- Session +0x74: the creator is called with 2 at both campaign starts, 0 at host start and restart, and app +0x5d8 at one more site; init's store +0x74 = (mode < 2) and the map build's (type-0 dword 0x84 > 1) are older claims' (Medium); the callers of L2.00283 are unread (R2-ENGINE-3708).

- The two type-54 effects of a Teleport release take keys k and k + 1 of client +0xa24 in the 17-bucket effect map; the render draws all effects in bucket order, each chain newest first, after the grid +0x8c units, so, for a person of vtable L2.03340 in state below 2, they are drawn over it (Medium: slot +0x38 call unread, hero's vtable unread) (R2-ENGINE-3712).

- The executor step arm sets +9 = 0 and state 0 only when L2.00491 reports the position idle; the common tail returns at once unless the empty-route flag +0x98 is set, then acts on the order in +0x50; a new order is stored by its setter (Medium), and the step arm runs on until the advance routines store 0x80 in the offset bytes (R2-ENGINE-3713).

- The cast message 0x86 carries the caster id (type 0x8b with its cell in place of the id when the caster has class word 0), the spell ID 2n+8, the target id and the delay, and no power; a computer mage draws among the book slots 1..28 that its mana pays, with flag +0xa clear (uniform at divisor 0x8000, Medium) (R2-ENGINE-3714).

## Session tick phases, Guard B arm in EN, walk driver, resolver presence test and RU chat names (additions)

- The EN session tick runs the turn routine, and so the script tick, when its counter is 6 mod 16 at entry, and the
  result chain for each Player after storing a counter of 15 mod 16: the two are not in one call of this tick, the
  result tick eight ticks after the script tick; that no other caller runs them is Medium (R2-ENGINE-3832; amends
  R2-ENGINE-624 and R2-ENGINE-627). On map 10, after unit 32 reaches state 0x10, the next script tick adds 1 and the
  result tick eight ticks later sends reason 1, a cycle later reason 2; a death after a cycle's script tick adds one
  cycle with no send (Medium, composed; R2-ENGINE-3833; amends R2-ENGINE-627 and R2-ENGINE-631).
- The EN Guard B arm walks a stamped member to word `+0x9c` while the stamp distance is below 0x1e (hurt) or 0xa, before
  the attack case; its calls are 16 ticks apart for one member (R2-ENGINE-3831; amends R2-ENGINE-3585 and
  R2-ENGINE-828). The EN grid accessor paired with RU `L2.05180` and the range byte store nothing into the command
  (R2-ENGINE-3830).
- The EN walk driver's own instructions read no occupant kind before it calls the step (its callees unread); a flier
  walked by this driver reaches the event-23 centre branch (Medium); only kinds 1 and 2 store command `+0xb0` at entry
  (R2-ENGINE-3834; amends R2-ENGINE-1778).
- In the EN resolver a zero sum of block bytes `+0x13` and `+0x14` skips the magic part; entry also needs the roll or
  the physical flag; kind bytes 0 and 6..255 take the default arm (R2-ENGINE-3835; amends R2-ENGINE-3475 and
  R2-ENGINE-2920). 99 EN writes can overlap unit byte `+0x4c` (33 indirect calls at 0x4c are not writes); beyond the
  four bit-0x08 stores of R2-ENGINE-1920 they are not classified (Medium; R2-ENGINE-3836; amends R2-ENGINE-1122).
- RU `L2.16442`, through the registry pair with the EN `#create` resolver, matches an item name in three tables, then
  the item entry table, from the last entry down to index 1 (R2-ENGINE-3837; amends R2-ENGINE-781); the RU name compare
  is R2-ENGINE-781's byte compare (Medium). RU `L2.05721`, the pair of the EN `#summon` builder, keeps a Unit by name
  when its word `+0xe` is nonzero, else a Human; RU byte `+0x13c` has the EN value set 0 to 5; 30 E8 rel32 byte matches
  reach the RU fog word-buffer accessor (R2-ENGINE-3838).

Failure texts (EN and RU). A reason with no entry in the mission's list is not replaced by a default: the page takes the word
at the reason's place as a text pointer. On map 96, reason 5, that word is leftover heap data (R2-ENGINE-5435, High / Medium /
Unknown; amends R2-ENGINE-629). The failure page wraps its text at 408 pixels, 17 pixels a line, and shows a scroll bar from
six lines on (R2-ENGINE-5438, High).
The failure texts of missions 10 and 20 for the hero's death take two lines each in EN (R2-ENGINE-5438). The message log keeps 14 entries and drops the oldest;
only the first entry ages (R2-ENGINE-5523, High / Medium).

## Notice text 0x81 and Russian words in a script message (additions)

Text 0x81 is "No way" in EN and "Путь не найден" in RU. The RU arm of message 0x92 code 1 shows it for 3000 ms, only with the `-trace` flag set, and
requests no sound (R2-ENGINE-5501, High / Medium).

The word "Привет" in a script message picks its own glyphs only as code page 866 bytes in the RU client. As code page 1251 bytes the RU client draws
six other letters. The EN client draws other glyphs with either page: three of the six have advance 0 with 1251 and three with 866
(R2-ENGINE-5505, Medium: map text is taken as unconverted, and no glyph shape was seen).

The client reads `scenario\npc.reg` at one site, for four multiplayer face keys. A speaker record added there opens no dialogue
(Medium: a file name built from parts was not searched). The server program holds the name too and was not read (R2-ENGINE-5503, High / Medium).

- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).
- Second game: the spell book's popup has up to five lines: name, description and mana cost, Damage, Range, Duration, one special line; a spell known by a scroll alone has none (R2-ENGINE-5821, High / Medium, amending R2-ENGINE-444).
- Second game: in a network game a hero below -10 health is deselected and the panel draws the two lines for an empty selection (Medium); with the picture panel a creature whose picture level is not shipped ends the program with a message (Medium) (R2-ENGINE-5909, High / Medium, amending R2-ENGINE-5484, R2-ENGINE-5311).
- Second game: the times of Alt+I are microseconds; no store of the fields behind Segment and Scripted was found; by the text and the divisor Segment is a time over a turn's ticks and Scripted a unit count (Medium) (R2-ENGINE-5910, High / Medium, amending R2-ENGINE-5260).
- Second game: a name typed in the mission's chat line is completed by Tab after folding A-Z and, in RU, the capitals of code page 866 but Yo; button letters fold the same way, the other compares read fold A-Z only (Medium), and code page 1251 is not folded (R2-ENGINE-6119, High / Medium).

- Second game: the order buttons read Attack, Move, Guard, Defend, Cast, Swarm, Stand Ground, Retreat. A button the selected units cannot use has no caption; shop, inn, a modal box and an item in the hand hide all (R2-ENGINE-6028, High / Medium, amending R2-ENGINE-5103).
- Second game: the script tables by player, group and unit number serve only `World\Mission\scr_*.reg`, whose loader has no caller (Medium). A map's script resolves by the map's own IDs, so more than 256 groups or units meets no limit there (R2-ENGINE-6035, High / Medium, amending R2-ENGINE-2113).
- Second game: in a run of the EN original event 8 of mission 43, raised by a chat code before mission 40, ends the program with a runtime error at the first Ok after part 1, where part 2 (speaker 23) is due (part 2 not seen; that speaker 23 is the cause: Medium); no trigger of the map raises it (R2-ENGINE-5938, High / Medium, amending R2-ENGINE-5312).
- Second game: in a run of the EN original mission 96 failed by reason 5 shows the title, an empty body and the two buttons, on two starts of the mission (R2-ENGINE-5939, High / Medium, amending R2-ENGINE-5435 and R2-ENGINE-629).
- Second game: with the message colours at 1, chat lines of type 0 and 4 are yellow (255, 255, 64), 1 purple (174, 87, 228), 2 green (131, 228, 87), 3 blue (87, 120, 228), ordinary lines red (228, 87, 124); 0 sets back only the ordinary ink (white) and the second receiver ink (210, 210, 210), and a chat line then has the speaker's player ink (R2-ENGINE-6053). The option line's caption is patch.txt row 0x57 (R2-ENGINE-6258, High / Medium, amending R2-ENGINE-6152, R2-ENGINE-6053 and R2-ENGINE-1195).
- Second game: when a player connects to a running map the others read main.txt rows 0xcc, name, 0xcd (new) or 0xce, name, 0xcf (his name was still on the server) for 5000 ms, without a sound; one who returns reads rows 0xd0, name, 0xd1 (R2-ENGINE-6263, High / Medium).
- Second game: on the failure page reasons 1 and 0 read 4 and 8 bytes before the text array, memory outside the array; one above the last entry reads an unfilled slot of the array's own block. No mission text stands there for them (value: Unknown) (R2-ENGINE-6264, High / Unknown, amending R2-ENGINE-5435, R2-ENGINE-629 and R2-ENGINE-631).
- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. Neither the victory routine nor the party placement of the next mission clears it (no such town save was found: Medium) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).
- Second game: the message log holds 14, 17 or 22 lines at 640x480, 800x600 or 1024x768 (Medium: the view is as high as the screen), in a network game 14, 24 or 38 (R2-ENGINE-6467, High / Medium, amending R2-ENGINE-5523).

- Second game: the start makes a spare unit, the pointer, a class record and a pair of lists before the first window; the end frees three of them and nine fonts and writes no file or setting (Medium) (R2-ENGINE-6616, High / Medium).
- Second game: a layout that sets text to both margins and cuts it at its box, and a book of pictures, have no way in (Medium) (EN) (R2-ENGINE-6617, High / Medium).
- Second game: the ground under a hint is kept in a picture of 640 x 117 pixels, 8 lines. No test limits a hint; a ninth line, or a hint over 640 wide, writes outside the picture (damage Medium). The 50 shipped map texts stay far below (EN) (R2-ENGINE-6621, High / Medium, amending R2-ENGINE-385).
- Second game: font1 to font3 are one class with `.16` letters, font4 a second with `.16a`; slot +0x14 draws, slot +0x18 gives a colour table. A missing letter file ends the program (Medium), a missing width table is not tested for (EN) (R2-ENGINE-6622, High / Medium).

- Second game: the growing lists of the client have no limit but memory; by default they grow by an eighth of the count, 4 to 1024 entries. Refused memory raises an exception. Reads and plain stores test no number; only the growing store lengthens the list (R2-ENGINE-6559, High / Medium).
- Second game: seven client routines have no caller in EN (Medium; RU bodies equal): a box with a free text, a colour rule that rounds instead of cutting, the removal of an aimed scroll from the pack at the client, and four helpers. None holds a text, picture or sound that a player misses (R2-ENGINE-6560, High / Medium).

- Second game: each opening of the credits reads `credits.txt` and its pictures anew; closing lets them go (EN) (R2-ENGINE-6674, High).
- Second game: the message log shows a line break as a blank and breaks a long text into rows at blanks, one word unsplit (the cut at its width is withdrawn, R2-ENGINE-6795); the way in used for the speed notices (Medium) drops a one-row text equal to the last row (EN) (R2-ENGINE-6676, High / Medium).

- Second game: the objectives window makes its rows and marks once, when it opens; a change that comes while it is open, possible in a network game, is not shown until it is opened again (Medium), while the quest list on the map reads the quests at each paint (R2-ENGINE-6735, High / Medium).
- Second game (EN; RU readers equal) 14 line tables and help.txt are read at the start; no read routine fills the map-hint table. A row number past a file's end reads the next file's lines. A missing file raises an exception (program ends: Medium) (R2-ASSET-638, High / Medium).
- Second game EN: outside the campaign a page or mission replaces only its own text; briefing, objectives and failure texts of the last campaign mission stay in memory. Item names, melody titles and the folder names of the materials are filled once, at the start (R2-ENGINE-6820, High / Medium, amended by R2-ENGINE-6973).

- Second game: a word wider than the message log is not cut; it takes a row of its own and is wider than its row (what is drawn past the edge: Medium). A last word exactly as wide as the log makes EN loop without end, RU takes it (R2-ENGINE-6795, High / Medium).
- Second game: at the program's end the fixed objects are let go in the reverse order of their making, the spare unit after the pointer, before six earlier library entries; none of the ends read touches an object already gone (R2-ENGINE-6800, High / Medium).
- Second game: item cards are shown as hints, and no test holds them to the 8 lines the kept ground has room for. Shop items end at 8 (Medium); the ring of 86 people of map 82 needs 9 (that all its effects are sent: Medium) (R2-ENGINE-6801, High / Medium).

- Second game (EN): menu, question and settings boxes are made anew by their message and freed at the close, so a chosen row or a half typed name in one is gone (every one: Medium); twenty pages (squares, shops, inns, character pages, map, credits, Hall of Fame and others) are kept (R2-ENGINE-6910, High / Medium).
- Second game (EN; RU in part): a box opens with the keys on its first enabled control that takes keys, by order of making. Enter at once says Yes to the deletion of a save or a character (as seen: Medium) (R2-ENGINE-6912, High / Medium).
- Second game: fonts 1, 2 and 4 have 224 letters from 0x20 up, font 3 has 64; an empty letter other than the blank draws nothing and moves on 2 pixels; a code below 0x20 is not measured but drawn from outside the tables (outcome Unknown) (R2-ENGINE-6917, High / Medium).
- Second game EN: no routine catches the error of a text file missing at the start. The program ends with code 3 and the C library's box "Runtime Error!", which names no file (box seen: Medium); the routines registered for the exit do not run (R2-ENGINE-6970, High / Medium, amending R2-ASSET-638).
- Second game EN: heropicture.txt gives no face. Its line, chosen by the weapon, names the map body folder of a hero, so a longer file adds nothing past line 30. The list L2.19966 holds not hero pictures but the 16 folders of the materials (R2-ENGINE-6973, High, amending R2-ENGINE-6820).
- Second game EN campaign texts: an empty failure text 2 to 4 is replaced by a common line. From 5 on, and for objectives from 0 on, the first gap ends the list; later sections are never loaded. A reason past the list is not tested (result: Medium) (R2-ENGINE-6974, High / Medium).

- Second game (EN): the pointer is seen while its count +0x20 is not 0; its flag +0xa0 only allows hints. Fifteen openings switch hints off while they run; the credits, the Hall of Fame and the main menu have none for their whole stay (Medium) (R2-ENGINE-7001, High / Medium).
- Second game (EN): server texts with a number reach a log window and a log file in the server-only mode alone, never a player (Medium); eight other texts are thrown away in every mode (R2-ENGINE-7007, High / Medium).
- Second game (EN): the credits with an empty file close at once; a last row without a line end is not shown; a missing picture ends the program and too wide a row loses both ends (both: Medium) (R2-ENGINE-7009, High / Medium).
- Second game: the wait between two shouts, `ShoutDelay`, falls by 1 once in 16 session ticks (R2-ENGINE-6053, High).
- Second game: Ctrl and A in the spell book makes Summon or Wall of Earth the automatic spell in EN only; RU ignores the key for these two (R2-ENGINE-449, High).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-929, High).

- ROM2 EN save button L2.25646 requires slot +0x20 to accept 4 before the Enter handler can send the control message. (R2-ENGINE-6912)

- ROM2 EN string helpers: a join path passes 15 for each input append, while the control helpers assign or release individual string members. (R2-ENGINE-7062)

- ROM2 EN three script lookups choose a bucket with the key shifted right four bits, then compare the entire key at node +8. (R2-ENGINE-6035)

- ROM2 EN two growth routines use the same count and capacity rule for different element widths. They zero new slots in units of eight and four bytes respectively. (R2-ENGINE-6559)

## State across actions and saves

- EN (High) Enter with the initial focus after Delete confirms the request immediately. Filesystem success is Unknown. (R2-ENGINE-6912)
- EN (Medium) LOAD passes the unterminated 256 bytes to a length scan. Later rows remain possible with a readable suffix. Display depends on memory. (R2-ENGINE-7012)
- EN (High) Empty Slot with a fresh label and duplicate 0 among 0, 1, 2 selects game0001.sav without asking. Duplicates 1 and 2 give slots 2 and 3. (R2-ENGINE-6802)

## Client observations

EN blocks the worn ring hint with the starting relations of map 82. With access and six effects the hint needs nine lines. Later access and safe display remain unproved. (Medium, R2-ENGINE-6801)

EN reason 1 selects the preceding heap dword even for unit 32. The body depends on allocation history. (High / Unknown, R2-ENGINE-6264)

EN at 1024 by 768 uses (268,268) to (756,500) for the signpost page in either selection. Frame layout uses right 748 and bottom 492. (High / Medium, R2-ENGINE-608)

- Second game: the line under a key letter is one pixel longer than the letter and one shorter than the step to the next (R2-ENGINE-6917, High).
- Second game: Ctrl+T shows a joined client a box `Traffic (IN)` with the present, mean and highest rate in bps; it changes no pointer (EN) (R2-ENGINE-7493, R2-ENGINE-1180, R2-ENGINE-1195, R2-ENGINE-4176, High).
- Second game: Alt+U counts the units of the world's list, standing and fallen; the dead, units off the map and buildings are not in it, and idle and group choices take their candidates from the same list (R2-ENGINE-5551, R2-ENGINE-5051, High).
- Second game: key E selects every unit of the player on the map, with fliers, summoned and fallen ones, and drops all else; an ally's units, the dead and those inside a shop are left out (R2-ENGINE-7517, R2-ENGINE-1180, High).

- Second game: a character file is written without a word; no use asks for the text row for it by a fixed number (Medium: computed rows) (R2-ENGINE-7540, High / Medium).
- Second game: a click order for a sack that is gone is dropped without a word to any player; the unit gets a new group and goes on with what it did (R2-ENGINE-7566, R2-ENGINE-2977, R2-ENGINE-7007, High).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game: a failure page whose text address cannot be read has an empty body; the program does not fault (R2-ENGINE-5435, High for the length call, Medium for the outcome).
- Second game, mission 10: after the death of unit 32 the failure page has its title and an empty body, seen twice (R2-ENGINE-6264, Medium).

## Additional branch conditions

ROM2 EN with an admitted order 2, matching centre, no cell event and clear movement +0x98, the lift and stop precede idle targeting for every arrival phase. Failed routing can instead call the target search before completion. (R2-ENGINE-7566)

## Second-game client questions: pointers, shade, shop and help (additions)

- Second game: help.txt is read whole as one string, so a zero byte ends it; the shipped EN and RU files hold none (High). (R2-ASSET-777)

## Unit and pack numbers

The grade 7 sheet uses main row 191 when unit flags & 0x11 are clear and type 70, 73 or 104 supplied the piercing byte. The mission stack and purse numbers use font2 with gold ink and shadow at (+1,+1) (R2-ENGINE-2760, R2-ENGINE-7877).

## Mission notices and selection

Without a viewed object, main rows 47 and 48 describe an empty selection. Rows 49 and 50 precede a multiple selection count. Pickup, gold, skill and changed relation rows each get 3000 ms at the head of the queue. Sight changes use patch rows 70 to 73, war main rows 146 to 149 and alliance main rows 142 to 145 (R2-ENGINE-4988, R2-ENGINE-5521, R2-ENGINE-7878).

## Fighter backdrop

The large figure adds the male or female heroback only with human flag 1 set and mage flag 2 clear (R2-ENGINE-582).

In mission mode F1 opens help. The focused text scrolls with Up, Down, Page Up and Page Down. Escape closes, as does Enter on OK. With chat closed Backspace clears the map log. F12 uses the ninth quick slot. No direct writer of the frame rate flag was found (R2-ENGINE-1181, R2-ENGINE-1178, R2-ENGINE-7901).

Delete wraps the label between patch rows 50 and 51 at 216 pixels before overflow. Yes and No use main rows 75 and 76. The Save name field spans (40,68)..(448,92). The ten-row description is retracted. Its list ends at y 263 after seven rows (R2-ENGINE-2804).

Named incoming chat requests entry 15, order message 0x40c entry 8 including a miss (R2-ENGINE-6053, R2-ENGINE-1191).

- Second game (EN = RU): a press on the Cast button of the order panel does nothing while the spell book is open: no light, no message (R2-ENGINE-1191, High).
