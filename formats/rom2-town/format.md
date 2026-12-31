# ROM2 town presentation

The named fresh campaign route enters generic town ID 1, then Kaarg town
ID 2. The second town uses Kaarg square, inn and shop art. Route confidence
is Medium; positive resource and square instruction contracts are High.
The scope is selected native paths in the preserved EN/RU clients
(`R2-SESSION-115`, `R2-ENGINE-231`).

## Town selection and resources

The current record's ID at +4 selects the view. EN dispatcher `L2.00266`
and RU `L2.00267` use these arms. Playback depends on the music-enable
word; the three music keys exist in both music archives
(`R2-ENGINE-231`, High). The dispatcher skips the list set when the
player already holds the town's key, so re-entering a town resumes its
track; [ROM2 music](../rom2-music/format.md) gives the player rules
(`R2-ENGINE-335`, High).

| ID | EN / RU arm | Member | Art | Music key | EN / RU loader |
|---|---|---|---|---|---|
| 1 | `L2.00279` / `L2.00281` | +0x110 | generic | `music\b14.wav` | `L2.00565` / `L2.00566` |
| 2 | `L2.00264` / `L2.00265` | +0x118 | Kaarg | `music\b16.wav` | `L2.00567` / `L2.00568` |
| 3 | `L2.00280` / `L2.00282` | +0x114 | druid | `music\b15.wav` | `L2.00569` / `L2.00570` |

The loaders push the following graphics keys. Paths are relative to
`graphics.res`; native strings prefix them with `graphics\`. Brace groups
enumerate literal keys; percent expressions preserve filename formats.
Continuation paths in a cell retain its leading interface directory
(`R2-ENGINE-231`).

| Art | Background and mask | Highlights and additions | Animations |
|---|---|---|---|
| generic | `interface/town/{townmain,townmask}.bmp` | `interface/town/{Tavern_l,Trener_l,Shop_l,Town_add}.bmp` | `interface/town/sign/V%.2d.bmp`, `door/T%.2d.bmp`, `stars/S%.2d.bmp`, `fluger/F%.2d.bmp`; `interface/townbirds/{tavern,fighter,mage,shopie,Guards}/sprites.16a`, `Birds%d/sprites.16a`, `HORSE%d/A%d/sprites.16a`, `BABA%d/A%d/sprites.16a`, `DERVISH%d/sprites.16a` |
| druid | `interface/town_druid/{townmain,townmask}.bmp` | `interface/town_druid/{hili_tavern,hili_shop}.bmp` | `interface/town_druid/woman/a%d%04d.bmp`, `man/a%d%04d.bmp`, `bug/sprites.16a`, `Lizard/sprites.16a` |
| Kaarg | `interface/town_kaarg/{townmain,townmask}.bmp` | `interface/town_kaarg/{hili_tavern,hili_shop}.bmp` | `interface/town_kaarg/dervish/d%04d.bmp`, `guard/g%04d.bmp`, `girl1/g%d%03d.bmp`, `girl2/g%d%03d.bmp`, `maingates/m%04d.bmp` |

The named stage path admits ID 1 at stage 10. Ordinary departures from
missions 10 and 20 admit ID 2 at stage 30. Ordinary Leave50 adds ID 3;
nonzero bank775 restoration can append IDs 2 and 3 independently of stage.
Availability does not establish a player's later visit order
(`R2-SESSION-115`, Medium).

The declared town/room archive population has 1101 keys per locale, with
1099 matching payloads. The two differences are druid lizard BMPs. All
measured Kaarg square and room payloads match between EN and RU. This is
a bounded archive comparison, not an asset-use census (`R2-ASSET-049`, High).

## Square layers and rectangle

The Kaarg view is 640x480. The measured EN initializer centers it inside
640x480, 800x600 or 1024x768 screens, giving origins (0,0), (80,60) or
(192,144). A nonzero force word selects 640x480. Otherwise the initializer
tests command-line -800, -1024 and -640 in that order, then the RESOLUTION
registry buffer for -800 and -1024. The fallback is 640x480; a failed
registry query supplies -640. A stored registry value can therefore select
a larger screen without a command-line switch (`R2-ENGINE-238`, amended, High).
The painter destinations in the following table add to the view origin.

Active painter EN `L2.00571` / RU `L2.00572` draws these opaque bitmap
layers in order. A zero active word returns before painting. Visible
source BMPs are uncompressed 24-bpp; native device conversion does not
establish a fixed RGB565 display (`R2-ENGINE-232`, `R2-ASSET-051`, High).

| Order | Layer | Destination | Condition |
|---|---|---|---|
| 1 | `townmain.bmp` | (0,0) | active view |
| 2 | `hili_shop.bmp` or `hili_tavern.bmp` | (328,256) or (480,196) | selector 1 or 2 |
| 3 | girl1 | (216,284) | episode frame; otherwise first frame |
| 4 | girl2 | (260,284) | episode frame; otherwise first frame |
| 5 | guard | (140,152) or (184,156) | first position for active cursor 13..37; second otherwise |
| 6 | dervish | (416,328) | episode frame; otherwise first frame |
| 7 | main gates | (152,256) | retained gate cursor |
| 8 | own overlay, then children | delegated | own overlay target is empty; child paint remains |

Conditional entry creates child ID 0x467 with rectangle bounds
(left=328, top=0, right=640, bottom=200), passed through SetRect.
Its extent is 312x200. These operands are High. The child is the tips
panel class built when the TipsMode option is nonzero. Its bounds are relative to the view (Medium)
(`R2-ENGINE-273`, `R2-ENGINE-274`). Live visibility is Unknown. The tip getter supplies text
keys, but the final receiver, status line, buttons and their destinations
are not established. No absence of these elements is claimed
(`R2-ENGINE-238`, amended, High / Unknown).

## Mask, hotspots and clicks

Sampler EN `L2.00581` / RU `L2.00582` rejects a missing mask or an
out-of-view point, subtracts the view origin and samples a top-origin byte
at `x+640*y`. Sprite bounds do not determine the region. Both masks have
307200 cells: 217863 zero and 89337 in eight action regions. Byte 80 maps
to selector 0x1000 but has no pixel in either preserved mask; the remaining
247 byte values return -1 (`R2-ENGINE-233`, amended, `R2-ASSET-050`, High).

Hover stores a changed selector at +0xb4. Shop selector 1 starts
`sfx\town_kaarg\Kenter2.wav` under latch +0xac and stops the inn slot;
inn selector 2 starts `Kenter1.wav` under latch +0x250 and stops the shop
slot. Gate selector 8 stops both under latch +0x254. Selector -1 resets
and clears the latches. These arms do not write the animation flag word
at +0x208. Person selectors take a switch no-op arm. Among the named
selectors, only 0, 3, 16 and 0x1000 reach the OR into +0x208; the sampler
emits only 16 and 0x1000 from that group. Other arbitrary values can take
the default OR arm. The inherited EN slot +0x4c calls hover +0x98, so hover
is also reachable outside the painter's 100 ms arm (`R2-ENGINE-233`, amended, High).

| Byte | Selector | Pixels | Region | Hover art | Click |
|---|---|---|---|---|---|
| 144 | 1 | 3792 | shop | `hili_shop.bmp`, 40x76 | 0x42a: Kaarg shop |
| 128 | 2 | 18424 | inn | `hili_tavern.bmp`, 140x128 | 0x42b: Kaarg inn |
| 160 | 8 | 4415 | gates | gate frame series | 0x442(1,0), then 0x42d: navigation posting |
| 176 | 16 | 40667 | main menu | no separate highlight in selected painter | 0x41f: main-menu popup |
| 96 | 0x200 | 3180 | girl1 | no person-hover animation arm | `kaargwoman%d` dialogue |
| 192 | 4 | 3823 | girl2 | no person-hover animation arm | `kaargwoman%d` dialogue |
| 64 | 0x800 | 4751 | guard | no person-hover animation arm | `kaargguard%d` dialogue |
| 32 | 0x400 | 10285 | dervish | no person-hover animation arm | `kaargman%d` dialogue |

Click EN `L2.00590` / RU `L2.00591` uses Scenario variable 0x300 as the
dialogue suffix. Shop, inn and gate clicks prepare departure before
posting. Selector 16 opens a 440x340 main menu at (100,100), not a school.
Its native constructor binds save, load, sound, quest end, return and exit
labels. The posted 0x442 and 0x42d have the receivers described under
Town 1 gate navigation (`R2-ENGINE-234`, `R2-ENGINE-271`, `R2-ENGINE-272`).

Tip indices are 233/236/237/235 for shop/inn/gates/menu and
359/360/361/362 for girl1/girl2/guard/dervish. The last region is labelled
sleeping man in EN and beggar in RU; the mask is identical. Final text
drawing positions are Unknown (`R2-ENGINE-234`, `R2-ENGINE-238`, amended).

## Animation frames and clocks

Kaarg has 218 numbered BMPs in seven series, plus background, mask and two
building highlights. Its selected loader and painter contain no TownBirds
key or sprite draw. This absence is local (`R2-ASSET-051`, `R2-ENGINE-231`).

| Figure | Files under `interface/town_kaarg` | Count | Geometry |
|---|---|---|---|
| dervish | `dervish/d0000..d0029.bmp` | 30 | 112x148 |
| guard | `guard/g0000..g0054.bmp` | 55 | 72x68 or 76x68 |
| girl1 subset 1 / 2 | `girl1/g1000..g1030.bmp` / `g2001..g2030.bmp` | 31 / 30 | 44x108 |
| girl2 subset 1 / 2 | `girl2/g1000..g1030.bmp` / `g2001..g2030.bmp` | 31 / 30 | 68x104 |
| gates | `maingates/m0000..m0010.bmp` | 11 | 60x84 |

Painter time uses `timeGetTime`. Unsigned elapsed time strictly greater
than 100 ms admits one advance and sets the baseline to current time;
there is no catch-up loop. The episode scheduler runs on every active
paint, including paints without advancement (`R2-ENGINE-235`, High).

Define `R(n)=floor(rand()*n/32767)%n` for the measured 15-bit helper.
It yields 0..n-1; uniformity and independence are not established. A family
starts when unsigned elapsed time exceeds its retained wait, records
current time, sets its flag and resets its cursor. Girls choose one of two
subsets with `R(2)` (`R2-ENGINE-235`).
The elapsed-wait arms do not check the family flag; a slow redraw cadence
can restart an episode that is still running (`R2-ENGINE-235`, High).

| Family | Initial wait, ms | Later wait, ms | Flag |
|---|---|---|---|
| girl1 | 2000..3999 | 3500..8499 | 0x200 |
| girl2 | 2000..3999 | 3500..8499 | 4 |
| guard | 2000..3999 | 7500..12499 | 0x800 |
| dervish | 4000..4499 | 3700..4199 | 0x400 |

An admitted advance increments each active person's cursor by one.
Equality with the vector count clears its flag and restores idle state.
Cursor zero of a girl's second subset selects `g2001.bmp`. Hovering does
not start person episodes. Delivered redraw cadence and the baseline
before re-entry are Unknown (`R2-ENGINE-235`, `R2-ENGINE-233`, amended).

Audible background ambience is Unknown. The selected scheduler requests
one of slots +0x20c/+0x210/+0x214 after 2000+R(2000) ms with R(3), one
of +0x218..+0x224 after a separate 2000+R(2000) ms with R(4), +0x234
after more than 45000 ms, and +0x238..+0x24c at guard cursor states.
These are bounded request clocks; playback was not observed (`R2-ENGINE-235`,
amended). The square sound table below names their keys.

Each admitted advance samples the pointer for gates. Selector 8 increments
the cursor toward 10; other selectors decrement it toward 0. Selector 8 with
the gate latch clear requests `SFX\Town_kaarg\Kdoor1.wav` and sets the latch;
another selector with the latch set requests `Kdoor2.wav` and clears it, in
both roots (`R2-ENGINE-1357`, `R2-ASSET-271`, High; Medium that these are the
pointer entering and leaving the gate; playback Unknown). Endpoint clamps operate independently of the gate flag. Highlighting
uses these frames rather than a separate bitmap (`R2-ENGINE-236`, High).

## Room art and shared bodies

Campaign ID 2 selects Kaarg shop and inn pages at controller members
+0x100 and +0x10c. People open dialogue, gates post navigation, and the
menu opens a popup (`R2-ENGINE-234`, `R2-ENGINE-237`).

| Room | Background and other art | Own animation art |
|---|---|---|
| inn | `interface/inn_kaarg/TavernMain.bmp`, 320x480; generic `interface/inn/{manback,ManBackTalk,LUOver,LDOver,RUOver}.bmp` | `interface/inn_kaarg/taverner/a1%04d.bmp` (1..15), `a2%04d.bmp` (1..25), `a3%04d.bmp` (1..3), `a4%04d.bmp` (0..6), `a5%04d.bmp` (0..28) |
| shop | `interface/shop_kaarg/ShopMain.bmp`, 288x288; `ShopFrame.256`, one 316x303 sprite envelope; `hili_{armor,magic,potion,weapon}.bmp` | six `fire/{dark,select}/{lite,burn,cicle}` families, each six 80x88 BMPs; `movies.res:shop_kaarg/a10000.bmp`, `a1%04d.bmp`, `a2%04d.bmp` keeper art, 72x84 |

Inn taverner geometry is 248x296 / 184x188 / 44x20 / 64x64 / 84x116
for its five series. The shop movie population has a1 indices 0000..0020
and a2 indices 0001..0020. No `inn_kaarg` subtree occurs in either complete
156-node movie listing; the measured inn animation art is in graphics.res
(`R2-ASSET-049`, `R2-ASSET-052`, High).

Shop keeper updater EN `L2.00621` / RU `L2.00622` increments a counter
modulo 20. Flags 0x10/0x20 choose a1/a2 with filename index counter+1;
otherwise it uses a10000. Counter zero clears episode flags outside the
low nibble (`R2-ENGINE-237`, amended, High).

The Kaarg inn page/center and shop page/center/header call shared bases.
Selected page builds retain the corresponding child rectangle arguments;
Kaarg centers are larger and the shop center constructs five rectangle
members again after the base call. Shared structure does not establish
whole room field equality. The bounded construction operands are High;
whole room reuse remains Medium (`R2-ENGINE-237`, amended,
`R2-ENGINE-353`, `R2-ENGINE-354`). The taverner, fire and keeper
schedules follow (`R2-ASSET-052`, amended).

### Shared child construction and Kaarg fields

The table gives the four bounds arguments in the selected shared and
Kaarg page builds. It does not give observed screen coordinates. Inn
center allocation changes 0x3cc to 0x4d0 and shop center 0x25c to 0x304;
other listed child allocations are equal. The derived inn page, shop
page and header forward their shared constructor arguments and replace
the class table (`R2-ENGINE-353`, `R2-ENGINE-354`, High).

| Room / page member | Child ID | Bounds arguments (left,top,right,bottom) |
|---|---|---|
| inn +0x70 | 0x44d | (0,0,160,480) |
| inn +0x74 | 0x44e | (480,0,640,238) |
| inn +0x7c | 0x450 | (160,0,480,480) |
| shop +0x70 | 0x3eb | (0,303,480,390) |
| shop +0x6c | 0x3e9 | (0,390,480,480) |
| shop +0x68 | 0x3ea | (0,0,164,303) |
| shop +0x74 | 0x3ed | (164,0,480,303) |
| shop +0x78 | 0x3ee | (464,0,640,238) |

Kaarg inn center adds five frame objects +0x3cc/+0x3fc/+0x42c/+0x45c/+0x48c
and initializes ambience clocks/waits +0x4c0..+0x4cc. Shared page and
center state initialization remains on the base path
(`R2-ENGINE-353`, High for the named direct fields).

For the shop, let P be the center's stored first two rectangle dwords
at +8/+0xc. EN constructs each of these rectangles from a point and size,
then calls USER32 OffsetRect(5,5). The operation translates the bounds;
it preserves their size. The values below subtract P. The shared
constructor passes different four operands to its unread rectangle helper;
its final output is unproved (`R2-ENGINE-354`, High for EN Kaarg arithmetic).

| Center member | Kaarg EN bounds relative to P |
|---|---|
| +0x60 | (5,5,65,207) |
| +0x70 | (65,63,113,213) |
| +0x80 | (65,5,189,63) |
| +0x90 | (195,5,293,265) |
| +0xe0 | (125,113,197,209) |

Seventeen construction bodies and six geometry helpers have matching
relocated EN/RU shapes and small operands. RU external import identities,
shared header/inventory initialization, nested helpers and later writers
remain unread. Extending these local matches to complete layout equality
is Medium; final coordinate reference and live pixels remain Unknown
(`R2-ENGINE-353`, `R2-ENGINE-354`).

### Kaarg inn taverner

The center painter draws the taverner only in campaign mode. A process
static holds the state; -1 is idle. At idle the same paint draws
r=((rand()*21)>>15)+1 and maps 1, 2 and 5 to themselves, 3, 4 and 6 to 3
and 7..21 to 4. There is no idle wait. Each series runs once: one step
per paint after more than 100 ms, ending at its last element, then idle.
Reset keeps the cached bitmap, so a restarted series first draws its
previous terminal image. Entry rebinds the vectors but keeps the state
(`R2-ENGINE-277`, High / Medium).

| State | Series | Center-local destination | Steps | Source values of 32768 | Start sound |
|---|---|---|---|---|---|
| 1 | a1 0001..0015 | (72,88) | 15 | 1561 | `Inn\Kman3.wav` |
| 2 | a2 0001..0025 | (72,88) | 25 | 1560 | `Inn\Kman2.wav` |
| 3 | a3 0001..0003 | (112,112) | 3 | 4682 | none |
| 4 | a4 0000..0006 | (200,136) | 7 | 23405 | none |
| 5 | a5 0000..0028 by a 95-step index table | (88,84) | 95 | 1560 | none |

State 5 shows the a5 element given by a 96-entry index table, equal in EN
and RU: steps 0 to 3 show elements 0 to 3; steps 4 to 12 element 4; 13 to
15 elements 5 to 7; 16 to 27 element 8; 28 to 35 elements 5 to 12; 36 to
46 element 13; 47 to 52 elements 14 to 19; 53 to 63 element 20; 64 to 66
elements 21 to 23; 67 to 76 element 24; 77 to 79 elements 5 to 7; 80 to 90
element 24; 91 to 94 elements 25 to 28; step 95 holds -1 and ends the
episode. A step ends at the first paint more than 100 ms after the previous
advance, so a run of k equal entries keeps its picture for more than k times
100 ms; the paint interval, and so the length in milliseconds, is Unknown, and
the first interval of an episode can be shorter (`R2-ASSET-269`, High; Medium
for the first interval).

Unlike the druid taverner (`R2-ENGINE-258`), Kaarg has no idle wait and
no static pose. The same painter requests `Kvox6..8` with R(3) and
`Kdish1..4` with R(4) on two 2000+R(2000) ms clocks (`R2-ENGINE-277`).

### Kaarg shop fire and keeper

The center paints only while the page is active. One tick runs per paint
after at least 100 ms. Center-local draw order is ShopFrame (0,0),
ShopMain (5,8), the category highlight at (5,8), (49,72), (49,8) or
(153,8), the keeper at (125,116) and the fire at (193,204)
(`R2-ENGINE-278`, High).

Fire cells 0..5 are lite1..6, 6..11 burn1..6 and 12..17 cicle1..6. Weapons
(category 3) draw the select family, other categories the dark family.
Each tick moves the cursor: with no direction, lite loops 0..5 and cicle
loops 12..17; direction +1 runs up to 17, direction -1 down to 0. Choosing
weapons below cell 12 sets +1; choosing another category above cell 0 sets
-1. Entry resets the fire to cell 0 and the first category choice sets no
direction (`R2-ENGINE-278`, High).

The keeper uses one counter modulo 20 for both series. Every tick draws a
new threshold 5000+1000*(rand()%5) ms; an idle start comes at the first
tick whose elapsed time since the last episode reaches it, so at one tick
per 100 ms about 0.20 of starts fall at 5000 ms and 0.936 by 6000 ms. It
sets a1 or a2 by R(2); affordable buys and credited sales set a2. An episode from counter 0 shows files 0002..0020
and returns to a10000 at the wrap; `Shop\Kman4.wav` is requested at
counter 1. Refusals and category clicks start no episode. The generic
first-choice and exit clears apply; they leave the counter, so a later
episode can start part-way (`R2-ENGINE-279`, High / Medium).

### Kaarg square sounds

| Slot | Key under `sfx\town_kaarg\` | Request |
|---|---|---|
| +0x20c..+0x214 | `Kvox2..4.wav` | voice clock, R(3) |
| +0x218..+0x224 | `Kbird1..4.wav` | bird clock, R(4) |
| +0x228 | `Kvox1.wav` | entry, looping |
| +0x22c / +0x230 | `Kenter2.wav` / `Kenter1.wav` | shop / inn hover |
| +0x234 | `Kman1.wav` | more than 45000 ms since the last request |
| +0x238..+0x24c | `Ksteps2`/`21`, `Ksteps1`/`11`, `Ksteps3`/`31` | guard cursors 5, 13, 21, 47 / 9, 17, 23, 51 / 31; second key when R(4) is 0 |

A latch requests each guard cursor once per pass; table cells at cursors
55..69 are unreachable with 55 guard frames. The loader's missing
pre-load release changes no slot state: each slot load releases its slot
first, and leave releases the same 17 slots. Clock baselines and waits
survive leaving the square; before the first request the baselines are unset
heap bytes, whose value in play is Unknown (`R2-ENGINE-280`, `R2-ENGINE-281`,
`R2-ENGINE-5192`, High / Medium / Unknown). Two room keys,
`Inn\Kin1.wav` and `Shop\Kin2.wav`, are absent from both sound archives;
the found keys are mono 16-bit 22050 Hz PCM (`R2-ASSET-073`).

## Unknown boundaries

Shell text, status and buttons need a native trace from the active Kaarg
tip getter to the final renderer and destinations. Live room and square timing needs
original observation. Authorized original observation would
settle live pixels, device conversion and elapsed-time appearance.
Exhaustive campaign order needs the availability/event graph or an
observed route (`R2-ENGINE-238`, `R2-ENGINE-234`, `R2-ENGINE-237`,
`R2-ENGINE-235`, `R2-SESSION-115`; R2-ENGINE-238 is amended).

## First town ID 1

### First-town art

The selected first-town art has 339 keys per locale and equal EN/RU
payloads. Its 640x480 town mask contains 150 original index values;
39816 pixels use the nine recognized byte codes and 267384 use default
codes, including 266003 zero cells. The other nonzero default values
occupy 1381 cells. R2-ASSET-057.

The generic square has 36 numbered BMP animation pictures and 41 .16a
resources containing 1180 frames. These populations do not establish
native use. R2-ASSET-058. Selected .16a frames fit the native WORD-run
commands. BMP opaque copying and zero-WORD-key copying use separate
methods. Normal-palette RGB composition remains Medium because display
quantization, reduced-mode state and live frames are unobserved.
R2-ASSET-059.

The generic inn has 154 art keys. Generic shop graphics have 47 BMPs and
its movie subtree has 54 BMPs. R2-ASSET-060 (amended). ShopFrame.256 is
one 316x303 byte-RLE frame over a 1024-byte palette; its 1743-byte tail is
not read by the shop reader and its purpose remains Unknown. R2-ASSET-070.

## Town 1 square

Town ID 1 binds the generic native view through member+0x110. EN constructor `L2.00559` installs vtable `L2.00562` and calls initializer `L2.00709`; RU uses `L2.00700`. EN enter/painter/loader are `L2.00710`/`L2.00711`/`L2.00565`. The view is 640x480, centered in 640x480,800x600 or 1024x768 at (0,0),(80,60),(192,144). The shared initializer selects the dimensions from its force word, command-line flags and retained resolution buffer (`R2-ENGINE-239`, High).

Town 1 music is `music\b14.wav`, archive `music.res` key `b14.wav`. Playback is conditional on the music-enable word. The square loader has 19 graphics-interface literal keys. The populations below use paths relative to `graphics.res`. The school highlight and fighter/mage sprites load but have no use in the complete selected painter or advance bodies (`R2-ENGINE-240`, High).

| Resource below interface/ | Loaded population |
|---|---|
| `town/{townmain,townmask,Tavern_l,Trener_l,Shop_l,Town_add}.bmp` | six fixed files |
| `town/sign/V%.2d.bmp`, `town/door/T%.2d.bmp`, `town/stars/S%.2d.bmp`, `town/fluger/F%.2d.bmp` | indices 00..09,00..08,00..08,00..07 |
| `townbirds/{tavern,fighter,mage,shopie,Guards}/sprites.16a` | five fixed files |
| `townbirds/Birds%d/sprites.16a` | variants 1..9 |
| `townbirds/HORSE%d/A%d/sprites.16a` | selected variant 1..5, actions 1..3 |
| `townbirds/BABA%d/A%d/sprites.16a` | selected variant 1..4, actions 1..2 |
| `townbirds/DERVISH%d/sprites.16a` | selected variant 1..4 unequal to selected BABA variant |

The active painter follows this order. Destinations add to the view origin. Town_add uses a converted-zero-pixel skip receiver; other selected BMP layers use the ordinary copy receiver. Device conversion does not establish a fixed RGB565 display (`R2-ENGINE-240`, High).

| Order | Layer | Destination | Condition |
|---|---|---|---|
| 1 | townmain | (0,0) | loaded |
| 2 | selected birds | (0,0) | active group and incomplete frame |
| 3 | Town_add | (0,0) | active bird-paint branch |
| 4 | Shop_l / Tavern_l | (264,264) / (144,332) | selector 1 /2 |
| 5 | tavern sprite | (124,312) | retained frame |
| 6 | sign/V | (360,232) | retained bitmap |
| 7 | gate/T | (180,148) | retained bitmap |
| 8 | stars/S | (340,288) | bitmap non-null |
| 9 | shopie sprite | (276,296) | retained frame |
| 10 | weather vane/F | (308,64) | retained bitmap |
| 11 | guards sprite | (184,158) | retained frame |
| 12 | HORSE | selected position | episode frame, otherwise 0 |
| 13 | BABA | selected position | episode frame, otherwise 0 |
| 14 | DERVISH | selected position | retained frame |
| 15 | shared children | delegated | after square layers |

The initializer attaches child 0x445. Entry attaches child 0x467 with native rectangle (328,0,640,200), extent 312x200, when TipsMode is nonzero; Town 1 tips panel describes it (`R2-ENGINE-274`). The generic own-overlay method is empty; shared child dispatch remains. No absence of other shell text, status or buttons is claimed (`R2-ENGINE-239`).

The selected EN delayed-tip receiver calls the child at the pointer and its tip slot. Text appears when its elapsed accumulator crosses 500 ms while below 25500 ms and the native admission fields allow it. For pointer (x,y), maximum line width w and line count n, the initial box is (x,y-5-14n,x+w+11,y); right/top overflow is shifted inside maintained screen bounds. Text begins at (left+5,top+4+14i). Live admission and other shell visibility remain Unknown (`R2-ENGINE-239`, High for the selected native receiver).

### Town 1 mask and actions

The 640x480 mask has 307200 cells and 150 distinct raw indices. The sampler subtracts view origin and reads byte[x+640*y] through a finite selector table. Every present positive selector is below; all other present indices total 267384 cells and return -1 (`R2-ENGINE-241`, High).

| Byte | Selector | Pixels | Tip | Click |
|---|---|---|---|---|
| 32 | 0x400 | 17 | none | no action |
| 64 | 0x800 | 18 | none | no action |
| 80 | 0x1000 | 4 | none | no action |
| 96 | 0x200 | 6 | none | no action |
| 128 | 2 | 5764 | inn | leave-and-remove request 0x445, post 0x42b |
| 144 | 1 | 5771 | shop | leave-and-remove request 0x445, post 0x42a |
| 160 | 8 | 7911 | gates | flag 0x301 true: leave-and-remove request 0x445, 0x442(1,0), 0x42d; false:`plagatguard` |
| 176 | 0x10 | 5592 | main menu | post 0x41f |
| 192 | 4 | 14733 | school | no room or other click action |

Only shop/inn draw separate hover highlights. Shop starts its enter sound under a latch and can start shopie when `rand()%100>95`. School takes an explicit hover no-op after common selector/guard-direction writes. Other ordinary selectors OR their value into animation flags; inn activates tavern, menu activates stars,0x200 can set BABA and 0x400 sets DERVISH. The complete selected advance has no receiver for 0x800/0x1000. Gate hover controls guard direction through flag 0x301. Tip indices 233/236/234/237/235 identify shop/inn/school/gates/menu (`R2-ENGINE-241`, High for finite native dispatch). Town 1 gate flag and Town 1 gate navigation give the flag value and the receivers of the posted messages.

The remaining EN input slots +0x48/+0x4c/+0x50/+0x58..+0x70 contain no direct selector+0xb4 read that opens a room. Motion delegates to the measured hover; the key body accepts Enter/Escape and forwards other keys. The school and four figure click result is bounded to these input bodies and the finite click table (`R2-ENGINE-241`, amended).

### Town 1 gate flag

Flag 0x301 is Scenario bank slot 769. In both DLL images its only literal store sets 1 in the kind-3 TalkTo arm when the topic is 10. NewGame clears the bank and Load restores it raw. No indexed DLL store and no client SetVar call through the ordinal cells reaches slot 769. Indirect client calls outside those cells are not searched (`R2-SESSION-127`, High).

| Campaign point | Slot 769 | Gate |
|---|---|---|
| first town-1 entry after NewGame | 0 | T08, guard reversed, click shows `plagatguard` |
| after the stage-10 inn talk with NPC 517, topic 10 | 1 | cursor follows the pointer, click posts 0x442(1,0) then 0x42d |
| any later point | 1 until NewGame or Load | town 1 is no longer available |

ScenarioSave writes the bank raw, so the flag is at byte 0xC04 of that record. Live inn admission of NPC 517 is unobserved (`R2-SESSION-128`, High / Medium).

### Town 1 gate navigation

The application dispatcher routes 0x442 and 0x42d through its switch tables to fixed arms in both locales.

1. 0x442 copies `patch.txt` zero-based line index 55 (wParam 0) or 95 (otherwise) to a 256-byte application label, formats `game%d.sav` with 9999-wParam and calls the single-player save driver. With application mode word 2 the driver works on the named file and appends the label at its end. With any other mode it puts the name into a type-7 record and passes it to a recipient-list dispatcher; what the recipients do is Unknown. The gate's wParam 1 gives `game9998.sav`. The label as a restore-point description and the meaning of mode 2 are Medium (`R2-ENGINE-271`, High for the branch structure).
2. 0x42d reads the current location. For a town it moves the map position to the town's coordinates and calls LeaveLocation; a nonnegative output plays `video\%s\%02d.smk`, and leaving town 1 outputs -1. Leaving town ID 1 also sets the map's route mode. A current record that is not type 2 skips the position set, LeaveLocation, the cutscene and the town-ID test. It then opens the global map and sets application bit 0x10; it requests `music\map.wav` only when EN global `L2.00878` is nonzero, and the map enter loads `main\text\globalmap.txt` (`R2-ENGINE-272`, High).
3. In route mode the map routes to the first available location, then posts 0x468 and calls EnterLocation on that location. 0x468 runs the mission path for a type-1 location and the town dispatcher otherwise. After the stage-10 talk that location is mission 10 (`R2-ENGINE-272`, Medium).

Neither receiver refuses navigation. A false flag stops the click before posting.

### Town 1 tips panel

The TipsMode option global starts at 1, is read from the registry value `TipsMode`, and is written by the options dialog's Tips checkbox and the panel's own checkbox (`R2-ENGINE-273`, High). When it is nonzero, town-1 entry builds child 0x467, a 312x200 panel at (328,0) relative to the view (`R2-ENGINE-274`, High / Medium for the screen position).

| Control | Rectangle in the panel | Content |
|---|---|---|
| text | (20,24)-(284,164) | `town.txt` section `#tips1` |
| button | (192,160)-(272,178) | `main.txt` index 127, EN "Close" |
| checkbox | (40,160)-(188,176) | `main.txt` index 128, EN "Show tips next time", initially checked |

Text indices are zero-based line indices.

The panel draws a frame of `graphics\interface\lm.256` pieces with a shadow pass, corners, tiled edges and a fill, then its children. It takes mouse input. Close posts 0x45a; the application passes it to the room stack, which offers it to its children, and the square deletes the panel (`R2-ENGINE-275`, Medium for that delivery). The checkbox state goes to TipsMode, so a cleared box skips the panel at later town entries (`R2-ENGINE-274`, `R2-ENGINE-275`, High).

[Tip popups](#tip-popups) gives every tip surface, its trigger, the setting's persistence and the text layout.

### Town 1 animation

The painter admits one step when unsigned elapsed time exceeds 67 ms, sets a new baseline and performs no multi-frame catch-up loop. Actor scheduling runs every paint. R(n) = floor(rand()*n/32767)%n yields 0..n-1; uniformity and independence are unestablished. Live redraw cadence and sound playback are Unknown (`R2-ENGINE-242`, High for the bounded native mechanisms).

| Element | Frames | Admission and advance |
|---|---|---|
| tavern | 10 sprite frames | inn bit 2; increment, at 10 reset 0/clear bit; old 0 requests Point.wav |
| sign | V00..09 | R(100)>94 sets bit 0x40; increment, at 10 reset 0/clear bit; old 0 requests Flag.wav |
| stars | S00..08 | menu bit 0x10; increment and display below 9; later calls set null and increment persistent blank counter; its tenth such call resets index 0/counter 0 but remains null; old 0 requests Stars.wav |
| shopie | 30 sprite frames | special shop bit 1; increment, at 30 reset 0/clear bit |
| weather vane | F00..07 | R(100)>97 sets bit 0x20; increment, at 8 reset 0/clear bit; old 0 requests Flugel.wav |

These five rules are native episode state, not a promised live frame rate. Entry requests Crowd.wav through its loop-start helper. The lazy step baseline and stars blank counter persist across entry (`R2-ENGINE-242`).

Gates use T00..08 at (180,148). Flag 0x301 false selects T08 immediately. The visual "closed" label for T08 is unmeasured. With the flag true, pointer gate 8 decrements toward 0; away increments toward 8, with endpoint clamps. Direction changes request GateUp/GateDn. Guards use eight frames at (184,158), begin at 7 and add hover direction. Common hover sets 1; gate hover with flag false sets -1. Endpoints 0/7 stop motion and release the guard sound handle; direction transitions request Guard1/Guard2 (`R2-ENGINE-243`, amended, High for selected native cursor rules). Town 1 gate flag gives the flag value.

| Variant | HORSE position | BABA position | DERVISH position |
|---|---|---|---|
| 1 | (104,404) | (216,364) | (224,364) |
| 2 | (104,404) | (308,424) | (324,424) |
| 3 | (256,344) | (384,424) | (392,420) |
| 4 | (448,400) | (580,384) | (592,388) |
| 5 | (140,400) | no variant | no variant |

The loader chooses one HORSE with R(5), one BABA with R(4), and a DERVISH with R(4) unequal to BABA. HORSE A1/A2/A3 have 15 frames each; BABA A1/A2 have 31/32; DERVISH has 30. Initial waits are 2000..3999 ms for BABA/HORSE; later waits are 2000..6999 ms. Strict elapsed>wait chooses an action and resets frame 0. Active frames update their baseline; completion restores idle frame -1, drawn as 0. Elapsed start arms do not test the active flag. DERVISH enters with bit 0x400 and advances modulo 30 (`R2-ENGINE-244`, High).

HORSE requests Horse2 at A1 frame 14 and A2 frames 8/14, Horse1 at A3 frame 1 and Horse2 at A3 frame 14. Horse3 loads but has no request in the complete selected painter. Birds1..9 each have 57 frames; after 1000..2999 ms an inactive group chooses one of three groups of three and a prefix of one/two/three birds. Frames advance once per admitted step. They draw at view origin, then Town_add occludes them. All selected completions clear bit 0x80; bird painting updates the next-wait baseline. One bird requests Birds1, otherwise Birds2. Actual random choices, actor state and audible playback remain Unknown (`R2-ENGINE-244`, High for the finite native populations and schedules).

## Town 1 rooms

Campaign town ID 1 selects the generic inn and shop in both preserved clients. Their selected EN constructors share page or child bases with Kaarg. Shared inn receivers supply buttons, talk and exit. Generic table `L2.00739` uses enter +0x80 `L2.00552`; Kaarg table `L2.00741` replaces it with `L2.00613`. Roster handling belongs to each page's enter body. Per-town center/art methods supply backgrounds, overlays and animation episodes. Detailed geometry below is EN-only. Complete layout equality and differences limited to art remain unproven (`R2-ENGINE-245`, High).

The inn page builds left (0,0,160,480), right-button (480,0,640,238) and center (160,0,480,480) panels. It also attaches the campaign hero panel at (640-panelWidth,0). Its primary graphics are `interface/inn/{LeftStats,LeftPicture,ButtonsArea,CenterArea,manback,ManBackTalk,LUOver,LDOver,RUOver}.bmp` and on/off art for three buttons. The center painter draws background, candle, cauldron, conditional tender, seated actors, edge overlays, a conditional lower-right image and shared children, in that order. The lower-right image is `graphics/interface/HumanBackL.bmp` when hero-panel field +0x70 is nonzero and `TextBackL.bmp` otherwise (`R2-ENGINE-5070`, High; amends `R2-ENGINE-246`); the left stat drawing is the shared sheet below (`R2-ENGINE-577`). The RU inn builders, panel constructors and painters equal EN after masking hexadecimal numbers of five or more digits and one field displacement, so these rectangles hold in RU (`R2-ENGINE-1385`, High).

The primary inn destinations add to the page origin (`R2-ENGINE-246`, High for selected EN operands):

| Layer | Destination | Condition |
|---|---|---|
| LeftStats / LeftPicture | (0,0) / (0,238) | left painter |
| ButtonsArea | (480,0) | page+0x110 nonzero |
| CenterArea | (160,0) | center painter |
| candle / cauldron | (160,48) / (420,160) | retained frames |
| tender | (240,152) | retained episode |
| seat back then actor | populated seat origin | hire entries before talk entries |
| LUOver / LDOver / RUOver | (160,0) / (160,238) / (464,0) | after seated actors |
| lower-right shared art | (464,238), crop 16x242 | `HumanBackL.bmp` when hero-panel +0x70 is nonzero, else `TextBackL.bmp` (`R2-ENGINE-5070`) |
| shared children | delegated | after center layers |

Inn button rectangles are (484,44,624,90), (484,91,624,137) and (484,138,624,184). A selected talk actor gives a blank first caption, Talk and Exit. A selected hire entry gives Hire or Fire according to option bit 31. Matching press/release selects the local action; Talk formats actor/topic text, and Exit starts room removal (`R2-ENGINE-246`, High). The RU Talk release adds one test that EN lacks: a negative selection index skips the hire-list lookup; EN passes the index to it. After the test, 32 rows of the RU tail use other registers for the same operations. Whether Talk can be pressed with a negative index is Unknown (`R2-ENGINE-1386`, High / Medium).

The generic inn enter `L2.00552` consumes DLL options in order, with kinds 1/2 assigned to hire entries and other kinds to talk entries. The conditional stage-10 speakers are NPC 207/topic 9, NPC 2108/topic 8 and NPC 517/topic 10. Three rows of six 48x64 seats use corners `(176+48*c,480-64*(r+1),224+48*c,480-64*r)`. Only populated seats participate in the hit receiver. Selection updates the actor index and buttons; talk formats `npc%dtalk%d` from the first matching copied option and calls DLL TalkTo. The actor is the client object with the option number, or a Unit1 fallback on a miss (`R2-ENGINE-5070`). The live flags of the first speakers and the state-gated roster continuation remain Unknown (`R2-ENGINE-247`, High / Medium / Unknown).

### Town 1 inn card and dialogue faces

The left painter `L2.00745` draws the card when application+0x5d8 is 2 and the selected actor has flags+0x1b8 bit 0x40 clear; it calls the shared sheet `L2.01119` with the client actor. The sheet prints Body, Agility, Mind and Spirit (main.txt 15..18) from bytes +0x144, +0x147, +0x145 and +0x146 at grade 5 or more, Health and Mana (19, 20) as +0x104/+0x108 and +0x148/+0x14a at grade 1 or more, and the closing lines at grade 7. The grade's inputs rest on the unread helper `L2.02956` (`R2-ENGINE-577`, High / Medium).

The stage-10 speakers 207, 2108 and 517 equal the serverID of the installed Humans rows NPC07_2, 2U_PeasantMale and M141_MageTooth in both roots; the census printed matching rows only, so the absence of other rows is Medium, as is the join to the live units (`R2-ENGINE-578`, High / Medium).

| Line | Condition | Source |
|---|---|---|
| main.txt 190 spellcaster | flags bit 1 clear, dword +0x1c nonzero, grade 7 | `R2-ENGINE-580` |
| main.txt 191 Armor piercing | flags 0x11 clear, byte +0x156 nonzero, grade 7 | `R2-ENGINE-580` |
| heading 1 and 2 | `L2.02949`(+0xec) nonzero: strings +0xec, +0xf8 | `R2-ENGINE-581` |
| heading 1 | else flags 0x11: main.txt 84 Mercenary or 83 Enemy | `R2-ENGINE-581` |
| heading 2 | else: unitname.txt line +0x24 | `R2-ENGINE-581` |

The writer of +0x1c remains Unknown (`R2-ENGINE-580`). The heading test `L2.02949` (RU `L2.05308`) is strlen (`R2-ENGINE-911`, High). +0xec and +0xf8 come from the EN unit message: the packet name, else `npcnames.txt` line +0x1dc - 1 (`R2-ENGINE-908`, High / Medium); RU runs the same step (`R2-ENGINE-909`, High / Medium). The EN server sends a name only when its unit string +0x80 is non-empty (`R2-ENGINE-910`, High / Unknown). By that rule the stage-10 peasant, word 2108, shows line 2107, `Peasant` / `Крестьянин` (`R2-ENGINE-912`, Medium), and a hire with an empty server name shows line ID - 1, `Mercenary` / `Наемник` (`R2-ENGINE-915`, Medium). Of the 19 `add reg, 0xec` sites per root (no `lea`), the classified EN ones besides the message step write the context `+0x3f6c` object or the character loader's object; among the 11 classified EN sites only the message step writes a non-hero unit such as a town NPC (Medium), with eight EN sites and all RU sites unclassified (`R2-ENGINE-4643`, High / Medium).

The sheet is the same in RU (`L2.02952`, masked-equal over all 1,250 instructions). Its grade gates the field groups: the headings at every grade; Health and Mana at 1; Sight and Speed at 2; Damage and Attack (or line 118 for a +0x188 object) at 3; Absorption and Defence at 4; Body, Agility, Mind and Spirit at 5; heading 28 and resistances 41..45 at 6; the skill heading and five skill rows at 7; at exactly 7 Weight and Experience, 190 or 191 by the flags above (`R2-ENGINE-1268`, High).

The damage group at grade 3 draws Attack as the signed word +0x152 of the displayed object and Damage as the bytes +0x154 and +0x155 as (a', a' + b'): when bit 0x80 of a is set and flags +0x1b8 & 0x11 is zero, a' is 15 times the low seven bits of a and b' is 15 times b, else a' = a and b' = b; with flags & 2 set the numbers come from the +0x188 object and line 118 instead (`R2-ENGINE-1607`, High for the sheet's reads and arithmetic; Medium for the tie of the client bytes to the server bytes +0xb4/+0xb5 and for the flags object being the displayed object with +0x1b8 & 0x11 clear). For the ROM2 Units rows, with attackKind -1 on 165 rows and 3 on 15, the decode gives, at Medium, the row's min and max on 167 rows; these 12 rows would show other digits and F_Skeleton.5, whose max is below its min, has no model (`R2-ASSET-343`, High for the stored table, Medium for the sheet column):

| Row | attackKind | Row min..max | Sheet min..max |
|---|---:|---|---|
| Goblin_Pike.5 | -1 | 131..262 | 120..240 |
| Orc_Sword.5 | -1 | 262..517 | 255..510 |
| Orc_Bow.5 | -1 | 197..393 | 195..390 |
| Ogre.5 | -1 | 655..910 | 645..900 |
| Troll.5 | -1 | 492..747 | 480..735 |
| Dragon.5 | -1 | 328..492 | 315..465 |
| Orc_Shaman.5 | -1 | 131..262 | 120..240 |
| F_Zombie.5 | -1 | 197..393 | 195..390 |
| A_Skeleton.5 | -1 | 197..393 | 195..390 |
| Wolf.5 | -1 | 131..262 | 120..240 |
| Spider.5 | 3 | 131..262 | 45..2010 |
| Dino.5 | -1 | 262..517 | 255..510 |

The grade is half the byte at the viewer's client copy +0x3f70 indexed by the unit's word +0x1dc (copied from the server word +0x14c by one client update) for words 1..0x9ff, else 0; it is 7 when the owner key is 0, when the relation word for the owner has value 0x8 set, or under #show map. A counted kill adds 1 to the killer's Player byte for the victim's word up to 14, and every even value is sent to the client copy, so a never-fought creature without an override shows the headings only and each two kills open the next group, all groups at 14 kills (`R2-ENGINE-1269`, Medium: a composition). The key is the serverID, not the type or face (`R2-ENGINE-1274`, Medium). A unit placed from a Units row carries its own row's serverID low WORD at +0x14c, because the name walk of the unit loader finds every named row first at itself, given the table's index alignment (Medium for the placement chain to the loader); so each row of the 13 shared typeID/face pairs keeps its own grade, and the 22 shared-pair rows whose word lies outside 1..0x9ff (CatapultBase and the Mercenary rows) are never counted and show grade 0 unless an override applies (`R2-ENGINE-1712`, High for the walk in EN, Medium in RU, whose tables are equal but whose loader is not read). The sheet body holds no test of a per-kind level: of its 37 `cmp` and `test` instructions per root, the grade compares open the groups, the kind +0x24 meets only 0x40 (the name prefix), 0x17 and 0x18 (the skill labels), and none separates kinds above and below 80 (`R2-ENGINE-1710`, High for the census, Medium that no unread callee hides a group and for the absence of a per-kind level in the whole sheet). Unknown: the owner key of placed wild creatures; a key of 0 would make their card always complete.

Cross-reference (R2-ENGINE-2153, R2-ENGINE-1712): the EN named Unit constructor `L2.01063` passes its argument to init `L2.01793` (committed listing; the chain's grade is unchanged), and a type-6 record changes its unit's definition values only through 0x24 and 0x26, which, when not -1, replace health `+0x94` and healthMax `+0x96` after the row load and, in the Units arm when `+0xd8` is not 2 and `+0x74` is 0, after the difficulty factor (0.5 or 1.5); the person arm drops an equal pair; the stores run only for an actor whose word `+0x0e` is nonzero (Medium for the composition).

A dialogue page with a portrait calls face builder `L2.02950` once, at `L2.02964`, with a number from the unread part parser `R2.0048`. The builder resolves the actor through `R2.0071`, building a fallback actor (flags 0x56, +0x28 = number-0x50) when no unit matches; flags 0x11 select the paperdoll slot +0x88 under `graphics\equipment\<mfighter|mmage|ffighter|fmage>\`, other actors `graphics\infowindow\<name><+0x28>.bmp`. The crop is a 72 x 92 cut from (36, 140) placed at (8, 7) (`R2-ENGINE-5257`, High / Medium); the drawn frame remains Unknown (`R2-ENGINE-582`, High / Medium / Unknown). The gate refusal `plagatguard` (npc=97) has no installed row; if no live unit carries 97, its face is the fallback's `equipment\fmage\17.256` (`R2-ENGINE-583`, Medium). In an EN run the refusal showed the bust of a knight in a closed helmet (`R2-ENGINE-583`).

The generic inn loads 10 candle pictures, 21 cauldron pictures, 24 breath pictures and 40 drink pictures at (160,48), (420,160), (240,152) and (240,152). Candle/cauldron advance once after elapsed time exceeds 100 ms; active tender motion advances once after 83 ms. Its odd/even retained delay selects drink/breath; reset delay is 3000..5047 ms from the bounded 15-bit source, without a probability claim. Drink runs forward then reverse; breath returns to idle after forward completion. Only the selected seated actor advances after 125 ms. Each container holds as many pictures as its names list (10 and 21) and the wrap helper cycles over that count minus one, so the last candle and cauldron picture is not selected by it (`R2-ENGINE-1358`, `R2-ASSET-272`; Medium for the names-list count and the wrap). The EN painter draws candle, then cauldron, advances both, then draws drink and breath. Complete visible cadence and audible playback are unobserved (`R2-ENGINE-248`, High / Medium / Unknown).

Inn animation archive keys use `interface/inn/candle/t0000.bmp`..`t0009.bmp`, `cauldron/t0000.bmp`..`t0020.bmp`, `tender/breath/br0001.bmp`..`br0024.bmp` and `tender/drink/dr0001.bmp`..`dr0040.bmp`. Actor art selects `interface/inn/Unit%d/sprites.16a` or HeroMage/HeroFighter. The missing-controlled-actor fallback selects Unit1; its use by every fresh actor remains Unknown (`R2-ENGINE-248`, `R2-ENGINE-247`).

The shop builds inventory (0,303,480,390), hero inventory (0,390,480,480), item information (0,0,164,303), main art (164,0,480,303) and buttons (464,0,640,238). Its selected painter draws ShopFrame at (164,0), ShopMain at (169,8), enabled category layers 0..3 at (353,108), (197,108), (313,20), (201,20) and the keeper at (277,112), then shared children. Support art includes myitem/shopitem, cost and inventory-background families. State-supplied items populate the panels (`R2-ENGINE-249`, amended, High / Medium); the stock, price text and keeper episodes follow below. The RU shop builder equals EN after masking hexadecimal numbers of five or more digits, so these rectangles hold in RU (`R2-ENGINE-1385`, High).

In the EN generic shop (center 1), category c (0 to 3) loads `interface/shopanim/0(4-c)/1..11.bmp`, so category 0 uses directory 04 and category 3
directory 01; its frame index is center +0x244 + 4c and bit c of +0x240 enables its layer. Choosing a category shows
file 1, then one file per 100 ms paint update, 2 to 9, then 4 to 9 in a loop while it stays chosen. The category it
replaces shows file 10 until the next update, which clears its bit and frees its frames; file 11 is loaded but no
read arm draws it. The first choice after entry shows no closing frame (`R2-ENGINE-2674`: High for the loader formula, the choice arms
and the draw condition; Medium for the step rule, the frame sequence and other frame writers; `R2-ENGINE-249`
amended). The Kaarg and druid art children are other bodies, not read for the frame index; their frame behaviour is
Unknown.

Selected shop archive keys are `graphics.res:interface/ShopFrame.256`, `interface/shopanim/ShopMain.bmp` and `interface/shopanim/01..04/1..11.bmp`; keeper pictures use `movies.res:shopanim/{Pose2-3,Yes,No}/`. Support keys are `interface/{myitem,shopitem}.256`, `costs1..7.bmp`, `costm1..7.bmp` and `backinv{g,b,s}.bmp`. Buttons append the per-town prefix and ShopButton1..4.bmp under interface/. The generic empty prefix remains a Medium inference; Kaarg supplies its own prefix (`R2-ENGINE-249`).

Shop hit rectangles are Undo (494,15,614,67), Buy (483,67,623,113), Sell (483,114,623,160) and Exit (494,160,614,212). These are finite local targets. They do not establish all transaction side effects (`R2-ENGINE-249`, High, amended).

The button text has no rectangle of its own. With P the page origin and hit rectangle i = (l, t, r, b), each paint draws
label i (text key 72 Undo, 70 Buy, 71 Sell, 73 Exit) at x = l + (r - l)/2 and y = t + (b - t)/4 + 6 (Sell + 8), and the
page dword +0x150, +0x154, +0x158 or +0x15c as `%d` with commas at the same x and y = t + 3(b - t)/4 - 2 (Sell + 0):
labels at P + (554,34), (553,84), (553,133), (554,179) and values at P + (554,52), (553,99), (553,148), (554,197).
Button i uses font [`L2.12493`] when button field +0xfc = i, else [`L2.12494`]. When +0xf8 = +0xfc = i, the paint
draws pressed picture i over hit rectangle i and redraws its label and value one pixel lower. The x is the text centre
if flags 0xa centre the text as flags 2 do in `R2-ENGINE-1653` (Medium); the rest is High in EN
(`R2-ENGINE-2672`).

The rectangles are immediates of the button constructor (EN `L2.00766`, RU `L2.19477`), and each of the three builders
found by the push 0x3e9 census passes the button child (464,0,640,238) in both roots, so for a shop built by one of them
the anchors above do not depend on the town or the install; which town uses which builder is not read, and the page
values and the art prefix are not compared here (R2-ENGINE-249). RU draws the same labels and values; its pressed redraw of
buttons 1 to 3 is Medium (`R2-ENGINE-4640`, High / Medium).

Entering the shop or inn sends square leave-and-remove request 0x445. It invokes leave +0x84, clears the active word, removes the optional child and releases square art and containers. Message 0x44c removes the square from the application stack. The square is not retained there while the room is open. Inn and shop Exit/Escape also remove their room through 0x445/0x44c. A separate conditional 0x42e post calls the town dispatcher and enters the square again: shop Exit/Escape require application+0x404=2, and inn Exit/Escape require +0x404=4 (`R2-ENGINE-250`, partially retracted, High for selected EN instructions).

Re-entry reloads square art and repeats HORSE/BABA/DERVISH variant and position selection; random draws may select the same variants again. It clears per-window animation flags, initializes tavern/sign/stars/shopie/vane frame selections, restores BABA/HORSE idle frames with new initial waits and starts DERVISH at frame 0 under bit 0x400. Gates initialize to cursor 8/T08 with a cleared direction latch. The guard returns to frame 7 with step 0 and a cleared sound-direction latch; the pointer selector resets to -1. Global painter clock state, bird delay and the stars blank counter are not cleared by the selected loader/enter/release (`R2-ENGINE-250`, partially retracted).

The composed visible return remains Medium. Application+0x404 writers and values, the subsequent no-0x42e outcome, complete input/queue admission and visible return timing remain Unknown (`R2-ENGINE-250`, partially retracted).

### Town 1 shop stock

Scenario.dll ordinal 15 returns the town's assortment record; the client
fills four category lists from data.bin tables under it. Town 1 has these
new-game values, copied verbatim by save and load, with no other town-1
writer in the DLL (`R2-ENGINE-263`, High):

| Category | Price range | Draws | Quantity bound | Admitted candidates |
|---|---|---|---|---|
| 0 | 0..1500 | 100 | 2 | 57 armor and 13 shield rows |
| 1 | 0..1500 | 100 | 2 | 44 weapon rows |
| 2 | 0..1500 | 20 | 1 | 4 weapon rows, enchanted per draw |
| 3 | 0..1500 | 20 | 1 | 5 books and per-fill scroll rows; six potions preloaded |

Mask bits select materials, classes and item tables; admission price is
trunc(column2 x material factor x class factor) within the range
(`R2-ENGINE-264`, High). Each draw picks a random admitted candidate.
Stackable items take quantity 1 plus a random 0..bound and merge with
equal items. Books enter one copy each and the six potions at 51..100.
Category 2 adds one tag-41 spell effect from five usable spells at a
random level, giving 160 possible variants priced 649..1442 (`R2-ENGINE-265`,
High). Every fill is random.

A fill replaces all four lists, only while no deal is open: on entering with an empty category 0, and on refill message 0x3f,
which the client's 0x468 handler sends on a non-mission arrival and the
load entry sends in a town; New Game sends none (`R2-ENGINE-470`, High /
Medium). The former campaign-start label of the load entry is partially
retracted. The stock events are in Shop stock events below. Buy stops at
the first pending shop item the hero cannot afford, debits q*P and moves
each bought item to the hero. Sale credits floor(q*P/2+0.5) and places the
item on a shelf, merging with an equal stackable entry.
Undo returns pending items. Finite stock is implied by these bodies, not
read as one. How a selection splits a stack into the pending list remains
Unknown (`R2-ENGINE-266`, partially retracted, High / Medium / Unknown);
a load draws the lists again (`R2-SESSION-187`). Its former fallback rule
for a sold item is retracted; the shelf rule is in Shop pool in every
town.

### Town 1 shop prices and text

Names come from `main.res` `text/itemname.txt` joined to `world.res`
`data/itemname.bin` IDs. Descriptions format item attributes with
`stats.txt`, `spell.txt` and `main.txt` keys. Equipment price P is
trunc(column2 x material factor x class factor + 0.5) plus effect prices;
magic items use MagicItems column 0 and books spell column 21. Each shop
item cell shows a unit price: P, or (P+1)/2 for an item offered for sale.
The pending totals are P*q for purchases and ((P+1)/2)*q for sales, with
the resulting gold balance. Settlement debits P*q and credits
floor(P*q/2+0.5), floor(q/2) less than the client total for odd P. The measured consumers apply no town or campaign
factor. The whole rendered description is Medium (`R2-ENGINE-267`,
High / Medium).

The effect prices of armour, shields and weapons are one surcharge on the summed effect size S, the sum of each
effect's value times its tag weight, added once (`R2-ENGINE-1764`, High in both clients; Medium that S is the size
the item text shows). The power routine returns first^second, so the surcharge is trunc((1.5^(S/70) + 1) * S * 50):
one effect of size 70 adds 8750 and two of size 70 add 22750 (`R2-ENGINE-1824`, High for the argument order; Medium
for every price, and for the exact value when the product is an integer). A tag-1 effect replaces the price; a weapon's castSpell effect adds its own price outside
S, while an armour's or shield's castSpell effect enters S; the total is capped at 19999999.

### Town 1 shop keeper

The keeper draws at page (277,112) from 29 Pose2-3, Yes 2..12 and No 2..12
movie BMPs, 76x176 (`R2-ASSET-069`, High). A paint call advances it once
after 100 ms. Each advance draws a fresh 5000+1000*(rand()%5) ms idle
threshold; reaching it with no episode running starts the random episode,
which shows Pose2-3 2..28 and returns to file 1. Yes and No episodes show
files 2..12 and end at counter 12 (`R2-ENGINE-268`, High; live timing
Unknown). A changed category, an affordable buy or a credited sale starts
Yes; an unaffordable buy starts No. The first category choice after entry
and leaving the shop clear every episode bit but not the counter, so a
response episode starts from the inherited counter value; the outcome of a
start at counter 12 or more is Unknown (`R2-ENGINE-269`,
High / Medium / Unknown).

## Shop pool in every town

Scenario.dll holds four shop records, one per location ID 0..3, zero at
load; town IDs 1, 2 and 3 read records 1, 2 and 3. No direct store writes
record 0; loading a save restores every record from the saved bytes.
Writes through the record pointer, in the client or the DLL, were not
searched (`R2-ENGINE-329`, High / Unknown). New game writes records 1 and 2.
Leaving a mission rewrites record-2 masks after missions 30, 40, 60, 80
and 90 and writes record 3 after mission 50; the stage reached raises the
record-2 and record-3 maximum price at stages 30..110 and the record-2
minimum at stages 90 and 100 (`R2-ENGINE-330`, High / Medium):

| Record | Price range over the campaign | Draws | Quantity bound |
|---|---|---|---|
| 1 | 0..1500, fixed | 100/100/20/20 | 2/2/1/1 |
| 2 | 0..5000 at new game, up to 40000..10000000 | 100/20/20/100 | 2/1/1/2 |
| 3 | 499..150000 up to 499..10000000 (category 2 from 0) | 100/20/20/100 | 2/1/1/2 |

Record 3's fourth category has no class bit until one druid inn talk
(NPC 0x2a3, topic 0x4e) adds class 4; the inn offers that talk in town 3
after mission 70 (`R2-ENGINE-331`, High / Medium).

Under the record values the Scenario.dll's direct stores write, the shops
can admit 458 keys from the installed data.bin: 190 armour, 35 shield and
146 weapon keys, 64 MagicItems rows and 23 books. None of those masks
selects class 5 or 6. EN and RU are equal. Record values from pointer
writes, a loaded save or a deal source are outside this population, and
which enchanted keys survive the draw outside town 1 is Unknown
(`R2-ENGINE-332`, High / Unknown; narrowed by `R2-ENGINE-711`).

Armour admission excludes three (class, material, row) keys by program
constants: Magic Beard, Beard and Gold Crown (`R2-ENGINE-327`, High). The
two beards are the only beard items, so no shop fill admits a beard from
any record, and the draw takes only admitted keys. Whether a beard the player sells can reach a shelf depends on
the client's sale selection, which is Unknown (`R2-ENGINE-328`,
High / Unknown).

A sold item goes to its tagged category; otherwise a non-stackable
non-book goes to the first enchanted category, else category 3, and a
stackable item or book to the first category of its kind without the
enchanted bit, else the first of its kind, else category 3. Class,
material and row are not tested (`R2-ENGINE-333`, High). The server
object's init makes fills read the Scenario.dll record for mode 2 and
above and a deal source below it (High); that campaign start passes mode 2
and network paths pass 0 is Medium (`R2-ENGINE-334`, High / Medium).

Cross-reference (R2-ENGINE-2157): a mission started from one map constructs owners with `+0x38` cleared when Session `+0x74` is nonzero (set by mode below 2 or by map dword 0x84 above 1; Medium, R2-ENGINE-108, R2-ENGINE-334); the join refuses a character outside the bound read from map dword 0x88 (Medium for that identity, R2-ENGINE-1842); party placement draws from a drop list at Session `+0xc0` whose writer is not found; a Player without a hero joins with no party; a campaign mission is marked and targeted only for records on the `scenario.dll` available list (R2-ENGINE-430) and entered through the 0x468 case (R2-ENGINE-523), and IsMissionAvailable has no client caller (Medium, R2-ENGINE-421), so no further availability test is shown.

## Shop shelves, order and cells in every town

A shop page has four shelves, one per fill category of the town's record.
The tab tooltip returns `main.txt` key 0x3e+k in town 1, and 0x116+k or
0x112+k in the other two towns; the keeper rectangle returns key 61
(`R2-ENGINE-709`, High; Medium which of the last two serves town 2; the
three tooltips were read in EN only). Tab k shows list k
(`R2-ENGINE-798`, High):

| Town | Category 0 | Category 1 | Category 2 | Category 3 |
|---|---|---|---|---|
| 1 | Armor: armour and shields | Weapons: mode-2 weapons | Magic Items: enchanted mode-8 weapons | Scrolls, Books & Potions: MagicItems |
| 2 | Armors: armour and shields | Magic items: enchanted armour, shields and weapons | Scrolls, spellbooks and potions: MagicItems | Weapons: mode-2 weapons |
| 3 | Armors and weapons: armour, shields and mode-2 weapons | Magic items: enchanted armour, shields and weapons | Scrolls, spellbooks and potions: MagicItems | Elven goods: no key until the druid inn talk |

Rings and amulets are armour rows. A sold item returns to its tagged
category. An untagged armour piece or shield goes to category 0 when
stackable, an untagged stackable weapon to category 1, 3 or 0 in towns 1,
2 and 3, any untagged non-stackable equipment to category 2, 1 or 1, and a
potion, scroll or book to category 3, 2 or 2 (`R2-ENGINE-709`, High).
Stackable means that the item's virtual +0x50 returns nonzero: for types 3
and 4 and for items with an empty effect list; a book takes the stackable
path whatever it returns. Under the directly stored masks no fill or
untagged sale puts an item without effects on a magic-items shelf (EN: the fill `L2.00813`; a second draw routine `L2.04790` accepts an unenchanted pick at a draw of 50 or less and has no direct call or absolute reference in the EN image, Medium that it is unreached), and
every MagicItems fill adds the six potions of rows 69..74, 50 plus a draw by `L2.04697(50)` each (51..100 by `R2-ENGINE-265` and `R2-ENGINE-790`; helper body unread)
(`R2-ENGINE-800`, High / Medium). The kind bits of the record-2 categories
do not change in the departure rewrites of `R2-ENGINE-330`. Kaarg's NewGame
record admits 47 armour and 9 shield keys on Armors, 41 armour, 7 shield
and 27 weapon keys on Magic items, 7 books and 32 MagicItems rows on
Scrolls, and 33 weapon keys on Weapons, from both data files
(`R2-ENGINE-801`, High / Medium / Unknown).

Each fill sorts every category once with the C library's quicksort: a
partition with a selection-of-the-maximum short sort for eight or fewer
items, so n equal items rotate left by one for n = 2..8 and positions 0 and
n/2 exchange for n >= 9. Items whose row column 15 has bit 0 set come first
among armour, shields and weapons, then the row index rises, then the price
rises. For a pair whose second item is not armour, a shield, a weapon or
type 7, the comparator reads a stale stack slot whose value static reading
does not fix, so a MagicItems shelf has no defined server order. A sale or
Undo merges into an equal entry or appends at the tail, and nothing
re-sorts until the next fill (`R2-ENGINE-710`, High / Medium / Unknown;
`R2-ENGINE-799`, High / Medium / Unknown).

The client re-sorts each shop list it receives for tabs 0..3 (wparams 5 to 8), in EN and in RU (the RU install, comparator, sort, price, kind, group, quicksort, short sort, swap, painter and tab bodies equal EN after masking hexadecimal numbers of five or more digits; the RU decoder before the install is Medium: `R2-ENGINE-1382`, High / Medium), and the shelf shows that order:
items whose itemname.pkt flag has bit 0x2 set first, then the item kind
(weapon, shield, ring, amulet, head, body, bracers, gloves, boots,
MagicItems), then for weapons the row group (swords and daggers, axes,
polearms, clubs and hammers, bows, others), then the shown price
ascending. The shown price is the record's own for an item sent without
effects and the server's for one with effects. The decoder masks the stream
flag byte to 0x40 or 0x60 in two of its three arms; in the third the sender
writes 0 or 0x40, so flag bit 0x2 comes only from the record. Cell i shows entry i plus
the scroll; that cells fill row by row is Medium (`R2-ENGINE-798`, High /
Medium). Among items equal under these keys the final order is a fixed
function of the server order and the list size, because the client sort
permutes equal items again (`R2-ENGINE-799`). itemname.pkt holds 491 records; flag bit 0x2 is clear on cloth
armour, staffs, books and quest items (`R2-ASSET-207`, High / Medium).

The hero strip below the shelves receives its list unsorted in the generic
shop page handler. Message 0x413 with
wparam 2 installs the received list 2 into the hero grid (page +0x6c, ID
0x3e9): the client stamps each item with grid kind 2, destroys the old
entries and copies the new ones in list order, and cell i shows entry i plus
the scroll (`R2-ENGINE-1384`, High in EN, Medium in RU). Wparam 4 calls the
same slot on the deal table (page +0x70, grid kind 4, so no kind stamp) and
then `L2.00847`. The wparam is the packet's
list byte (`R2-ENGINE-1384`, amended). List 2 is bag message 0x76 with list
id 2, built by EN `L2.00497` (RU `L2.00496`) from the unit's bag walked head
to tail. The client's id-2 arm rebuilds the unit's list +0xd0 in message
order and, when unit +0x1b8 bit 0x20 is set, appends one gold entry last
(word +6 = 0xffff, value the player's money); it then posts 0x413 with
wparam 2, and the hero strip shows +0xd0. So the strip shows the bag in its
list order with the gold pile after the last item (`R2-ENGINE-2671`, High for the sender; Medium for the walk
order, the EN client arm, the gold entry and the RU client arm; `R2-ENGINE-402`). Seven of the sender's
eight calls are in the script actions and one in the unit-state sender;
which call sends list 2 during a shop visit is Unknown.

An enchanted category gives each pick one to three effects drawn by the
data.bin group B weights of its part and column-15 bit. A second pick is
attempted when a draw is below 50 (50 of 101) and a third when a later draw
is below 25 (25 of 101); a failed or castSpell second or third pick ends the
chain, and a pick that is not added does not count. Only the fighter-weapon column
weights castSpell, so armour and shields are never stocked with a
castspell. A weapon with column-15 bit 0 clear gets one castspell. Books
carry teachSpell for their spell; scrolls and potions carry their row's
effect string. The effect values and the picker's final-price failures
rest on unread helpers (`R2-ENGINE-711`, High / Medium). This narrows the
enchanted-draw Unknown of `R2-ENGINE-332`.

The hover caption is Money for a money cell, otherwise the item
description: the name; a scroll's or book's spell on the name line (EN
"Scroll of Fire Arrow", RU "Свиток с заклинанием Огненная стрела"); then
`#` lines produced per tag, such as "Defense +4" and "Damage 9-19". A pair
of tags 13 or 44..48 gives one line for two pairs, tags 41 on kind 14 and 42
extend the name, tag 50 gives up to four lines, and a tag whose name is
empty gives none. Tag 51 prints "Magic:" and tag 41 prints "casts <spell>"
on kinds other than 14. The client writes the item's own template tags, then
tag 51, then the server's pairs in effect-list order, and the card prints in
that order (`R2-ENGINE-5315`, `R2-ENGINE-5318`, High / Medium). The
caption function prints no price (`R2-ENGINE-712`, High / Medium).

The shop hover and the hero inventory strip build the card with the same
routine (`R2-ENGINE-997`, `R2-ENGINE-712` amended, High / Medium). A tag-50
pair fills the last tag-41 spell at its value byte L and adds, in order,
"Damage: a-b" when the spell has a damage spread, "Range: r", "Duration: d"
and one stat line. Spell 18 is the only spell the description routine's own code compares. The stat line is
chosen by six getters that compare spells 4, 8, 11, 13, 14, 15, 19, 20, 21 and 28, and the
shared fill branches on 12, 18 and 23. Spell 18 shows "Duration: 0.0 - d" with half
the fill's duration (`R2-ENGINE-998`, High / Medium). With truncating division the
stat line is L/15 + 1 for spell 21, 4L/5 + 20 percent for 20 and 28, L/2 for 4, 8, 13
and 19, min(L/20 + 2, 7) for 11 and -1 - L/30 for 14 and 15; the Duration is the word
divided by 16.0; a scroll takes its range from the spell, other kinds from the item
(`R2-ENGINE-5314`, High / Medium). In EN the item factory
builds a weapon only for ID kind (ID >> 8) & 0xf equal to 1, so a staff, a
Weapons row, takes the weapon branch (`R2-ENGINE-1141`, High dispatch, Medium
for the staff's stored ID; RU not read). A weapon with spell 18
at level L therefore reads "casts Stone Curse", "Range: r" with the weapon's
own range column, or 1, and "Duration: 0.0 - d" with d = floor(2.4·L)/16
printed as `%5.1f`, and no tag-50 Damage or stat line. The weapon's own template tags
print before `Magic:`; the 154 weapon templates hold no spell tag (`R2-ENGINE-5315`). At exact ties of the first decimal (the halved word modulo 16 equal to 4 or 12) the digit
depends on the CRT rounding of the unread format helper; the examples L = 10, 50, 100 are
not ties. When the record reaches the card through the client reader's flag-0x20 path, the reader
stores tag 51 before the packet pairs, so a `#Magic:` line (main.txt 189) precedes
`#casts Stone Curse` (`R2-ENGINE-5318`). The server sends the pairs (0x29, 18) and (0x32,
low byte of the power) and no duration; the client computes the Duration text
(`R2-ENGINE-5317`, High / Medium). EN and RU
print the same lines in their own text (`R2-ENGINE-999`, `R2-ASSET-228`,
High / Medium). If L is the item cast's power, d is the server's Stone Curse
duration for a target that takes the draw, before Earth resistance, in units
of 16 timer counts, and the RU timer decrements once per actor step
(`R2-ENGINE-1000`, Medium); seconds per step are Unknown.

The character sheet of a mage with no staff shows no Damage and no Attack row. With
flag 2 of `+0x1b8` set the group is drawn only for an item in the weapon slot whose spell
has a nonzero damage sum, and then draws Damage alone (`R2-ENGINE-5313`, High).

The shop loader stores `myitem.256`, `shopitem.256`, the cost sheets, `backinvg.bmp`, `backinvb.bmp` and `backinvs.bmp` in the page. The hero, shelf and table cells share one painter, which uses `backinvg` or `backinvs` as the back (for an item of page 5..8 under a flag test, `backinvs`), a picture at a global in one more arm, and never reads `backinvb` (`R2-ENGINE-1356` amended, `R2-ASSET-270`; High in EN, Medium in RU).

The hero strip in EN (`R2-ENGINE-2673`, High for the paint order and the arms; Medium for the name tails, the global classes and the flag body):

| Cell | Back | Picture |
|---|---|---|
| Under all cells | `[L2.12411]`, a name ending `InvFrame.bmp`, drawn over the whole strip before the cells | - |
| Empty (past the list or slot 0) | not painted by the cell loop of `L2.00845`: the strip back shows; whether the routines called before and after the loop draw into it is Unknown | - |
| Money entry | `[L2.03933]`, a name ending `backinv.bmp` | `[L2.03934]`, a `.16a` name ending `money\money.16a` |
| Item, flag of `L2.03935` = 1 | `[L2.03933]` (`backinv.bmp`) | the item picture |
| Item, flag = 0 | page +0xc8, `backinvg.bmp` | the item picture |
| Entry with dword +0x10 = 0, not money | page +0xc8, `backinvg.bmp` | none |

The flag is 1 when item byte +8 has bit 2 and unit +0x1b8 lacks bit 2, or the item has bit 4 and the unit has
bit 2. That flag 0 marks an item the hero cannot use, and the directory of the three names, are Medium; RU is not
read. A shelf item (+0x18 5..8) takes `backinvs.bmp` when page +0x150 is not below its price helper's value and the
flag is 1, else `backinvg.bmp`. Which of these files shows the observed colours of `R2-ENGINE-576` is not read.

A cell draws, in order, an opaque 80x80 back, the `.16a` item picture with
its skipped pixels transparent, an overlay for item flag 0x20, the
quantity, the price plate keyed on 16-bit pixel 0, and the price
(`R2-ENGINE-714`, High / Medium, amended: the money back and its overlay are read in `R2-ENGINE-2673`). The plate is `costs<d>` for a d-digit
price, or `costm<d>` for an item whose +0x18 is 2, which shows half the
price rounded up; 8 digits keep plate 7. The price is font2 text with a
comma every three digits, right-aligned, its text box (advance plus 2 pixels of spacing per character)
ending at column 54 of the 60x10 plate, 6 pixels in from the plate's right
edge (`R2-ENGINE-713`, High / Medium / Unknown). Plate drawn columns and
font2 advances are in `R2-ASSET-182` (High): the pen of a 1..7 digit figure
starts at or right of its plate's first drawn column and the pen of an
8-digit figure 1 pixel left of `costs7`'s; where glyph ink lies in its cell
is Unknown. The space advance of `font2.dat` is entry 0, not entry 0x20
(`R2-ASSET-081`, amended; the drawn width of a space is Medium).

EN and RU have the same shop bodies under an operand mask except item
offsets 4 larger in RU, one allocation size and one annotation
(`R2-ENGINE-715`, High). The three tab tooltips (all three towns), the
scans and the table loaders `L2.03950`, `L2.03951` and `L2.01762` were read
in EN only; the RU caption keys follow from the RU `main.txt`, not from a
read of an RU tooltip.

## Shared town class and overrides

The generic town constructor calls the native page base. Druid and Kaarg
call the generic town constructor, then assign different tables. Each square
has 44 slots from +0x00 through +0xac. Generic inherits 23 native page
slots, overrides 11 and adds 10; druid inherits 32 generic slots and
overrides 12; Kaarg inherits 31 and overrides 13. High applies to table
identity and constructor binding. Data/logic classification is bounded by
selected methods; universal behavior equivalence remains Medium
(`R2-ENGINE-251`, `R2-ENGINE-252`).

| Class | EN / RU table | Direct base | Per-town changed slots |
|---|---|---|---|
| generic, ID 1 | L2.00562 / L2.00700 | native page L2.00651 / L2.00701 | baseline town methods and ten extensions |
| druid, ID 3 | L2.00564 / L2.00702 | generic | 04,2c,54,80,88,8c,90,98,9c,a0,a4,a8 |
| Kaarg, ID 2 | L2.00563 / L2.00703 | generic | same set plus 14 |

| Slot | Role | Druid / Kaarg relation to generic |
|---|---|---|
| 04 | deleting destructor | same wrapper with different destruction target; deeper member ownership differs |
| 14 | tip | druid inherits; Kaarg extends selector-to-text data |
| 2c,54,80,98,9c,a8 | paint, click, entry, hover, schedule, advance | distinct native control flow |
| 88 | sound load | druid changes keys and local state; Kaarg also omits the pre-load virtual release, with no different slot state (`R2-ENGINE-281`) |
| 8c,90,a4 | sound release, ambience start, art release | owned lists/fields and counts differ |
| a0 | art load | both per-town data and distinct loading programs |
| remaining slots | shared native callbacks | exact same-locale targets inherited |

Druid art release `L2.00652` and Kaarg `L2.00653` call a subset of generic
`L2.00654` cleanup primitives. Generic also calls `L2.00655`, `L2.00656`
and `L2.00657` (`R2-ENGINE-252`, Medium for the data/logic label).

The generic gate click tests Scenario variable 0x301. Kaarg advances
reversible gate frames. Druid starts selected people from hover and uses
bug/lizard sprite routes. These are positive town-specific programs.
The selected generic click, shared town input and menu paths do not open
a school; trainer art and a tooltip alone do not establish a school page.
Unexamined global window callbacks remain outside that bounded negative
(`R2-ENGINE-252`).

## Druid square composition

Druid art has 204 keys in its selected square subtree, 82 in its inn,
19 in its shop and 61 in the movie shop subtree. The four subtrees total
366 keys per locale; 364 payloads match. The two differing lizard BMPs
are not selected by the measured square loader, which loads the matching
sprite member. No global unused-resource claim follows
(`R2-ASSET-063`, High).

The background and indexed mask are 640x480. Shop/inn highlights are
152x164 and 152x96. Woman subsets contain 15/20/20 BMPs; man subsets
19/19/20, all numbered from 1. The native loader attempts 1..20 and
stops a subset on failed lookup. Bug and lizard sprite envelopes contain
183 and 42 frames at 640x268 and 100x120. Presence and native selection
are separate contracts (`R2-ASSET-065`, `R2-ENGINE-256`, High).

The active painter adds the view origin to these destinations. Define
q=trunc(s/2) for person subset s=0..2. Each episode indexes its retained
subset vector (`R2-ENGINE-253`, High).

| Order | Layer | Destination | Condition |
|---|---|---|---|
| 1 | townmain | (0,0) | active |
| 2 | shop highlight | (420,224) | hover 1 or woman subset 2 active |
| 3 | woman | (336+4q,244-20q) | active subset; idle hover 1 uses subset 2/file 1 at (340,224), otherwise subset 0/file 1 at (336,244) |
| 4 | inn highlight | (0,184) | hover 2 or man subset 2 active |
| 5 | man | (164-12q,200-16q) | active subset; idle hover 2 uses subset 2/file 1 at (152,184), otherwise subset 0/file 1 at (164,200) |
| 6 | lizard sprite | (0,300) | sequence value minus 1; otherwise frame 0 |
| 7 | bug sprite | (0,212) | nonnegative route/cursor, frame 61*route+cursor |
| 8 | own overlay, then children | delegated | own overlay target is empty |

The native sprite constructor binds slot +0x18 to L2.00641, forwarding
these zero-flag square calls to L2.00642. Selected ROM2 code establishes
the palette-bearing envelopes, word-run geometry and conditional full-table
memory-mode blend. All 450 bug/lizard frames across EN/RU fit that geometry.
Source-RGB composition is Medium: native 16-bit packing, alternative
memory mode, truncation, children and device presentation remain unobserved
(`R2-ASSET-066`, High / Medium).

### Druid hotspots

Both original masks have the same 307200 indexed cells: 262188 zero and
five nonzero regions. No other byte occurs; this includes byte 176 despite
the menu click arm. The inherited sampler uses view-relative mask pixels,
not figure rectangles (`R2-ASSET-064`, `R2-ENGINE-254`, High).

| Byte | Selector | Pixels | Native hover | Click |
|---|---|---|---|---|
| 144 | 1 | 24098 | shop highlight and woman subset 2 | 0x42a, druid shop |
| 128 | 2 | 3397 | inn highlight and man subset 2 | 0x42b, druid inn |
| 160 | 8 | 9952 | latched Dout sound request | 0x442(1,0), then 0x42d |
| 96 | 0x200 | 2144 | no episode start | druidinnkeeper%d dialogue |
| 80 | 0x1000 | 5421 | no episode start | druidshopkeeper%d dialogue |

Changed shop/inn admission starts subset 2 unless it is already running:
set cursor -1, set flag 1/2, then advance immediately to cursor 0 and
reset the family clock. Denter2/Denter1 and Dout have separate latches.
The arm stops and then replays the same family sound: +248 Ddruid1 for
selector 1 at `L2.00662`, +24c Ddruid2 for selector 2 at `L2.00663`.
Scheduler person starts stop/replay these keys at `L2.00664`/`L2.00665`
and `L2.00666`/`L2.00667`, respectively.
The inherited +0x4c also forwards hover outside the painter
(`R2-ENGINE-254`, High).

The two dialogue suffixes use Scenario variable 0x300. They call the
shared dialogue entry. Shop, inn and navigation prepare departure first;
menu 0x41f does not. The complete selected druid loader, painter and
advance contain no gate frame operation. Navigation posting and Dout
remain present. Acceptance after posting is Unknown. The inherited tip
has indices 233/236/237/235 for shop/inn/navigation/menu and no text
for the two keeper selectors (`R2-ENGINE-255`, High / Unknown).

### Druid episodes

One frame advance is admitted after more than 100 ms; the process baseline
is reset without catch-up. Scheduling runs every active paint. R(n) is
the bounded 15-bit helper defined above, without a uniformity claim
(`R2-ENGINE-256`, High).

| Family | Initial / later wait, ms | Start / completion |
|---|---|---|
| woman/man | 2000+R(2000) / 3500+R(5000) | strictly elapsed wait replaces clock/wait; start only when idle, select hover subset 2 or R(2), cursor 0; equality with vector count ends |
| bug | 7000+R(5000) / 10000+R(10000) | choose R(3), retain cursor, set 0x80; each admitted increment ends at 61 |
| lizard | no elapsed wait | when idle, R(15)+1 selects routes 1/2/3 for values 1/2/3, otherwise route 0; cursor 0, sentinel -1 ends |

Bug entry cursor -1 delays its first visible frame until an admitted
advance. Later starts retain cursor 0 after normal completion. The start
arm can reschedule an active bug route without resetting its cursor.
Lizard vectors have 8/11/25/47 values before -1, with repeated holds and
one-based sprite ordinals. The scheduler also requests bird/tree sounds
after separate 2000+R(2000) waits and wolf after more than 60000 ms.
Delivered timing and audible output remain Unknown (`R2-ENGINE-256`).

The druid square keeps its 21 sound keys in slots +0x20c+4i in this
order: Dlizard1-4, Dbug1-3, Dbird1-3, Dtree1-4, Dforest1, Ddruid1, Ddruid2,
Denter2, Denter1, Dout, Dwolf1. The scheduler arms request these keys, in
EN and RU (`R2-ENGINE-1387`, High):

| Arm | Requested key |
|---|---|
| woman start | Ddruid1 |
| man start | Ddruid2 |
| bird | Dbird R(3)+1 |
| tree | Dtree t+1, t = R(4) through a slot table |
| wolf | Dwolf1 |
| bug start | Dbug R(3)+1 |
| lizard start | Dlizard2/3/4 for routes 1/2/3, otherwise Dlizard1 |
| page slot 0x90 | Dforest1 |

The bird and tree waits are two process globals, set once under a
first-use flag and again after each request; no per-visit reset was read
(`R2-ENGINE-1387`, High / Medium). Whether each request plays, and which
hover region requests which person key, remain Unknown.

### Druid campaign availability

The positively identified type-2 town ID 3 record is added on ordinary Leave50.
Nonzero bank775 restoration adds towns 2 and 3 independently of bank768.
Type-2 town ID 3 departure preserves its availability. The measured EnterLocation
setter stores the supplied current pointer without an admission test;
the preceding client's accepted visit remains Unknown. The named fresh
town1-to-town2 path plus the later Leave50 addition is a conditional route,
not an exhaustive visit order (`R2-SESSION-123`, amended, High / Medium).
The named continuation takes Leave30 and Leave40 before Leave50. With no
intervening stage writer it offers town 3 at stage 60; admitted side missions
can change the timing. SAV availability represents this town by ID 3, kind 2.
Current is a list ordinal, not a fixed town value (`R2-SESSION-155`, High for
identity, Medium for the composed route).

## Druid rooms and shared children

Campaign selection binds inn pointers +0x104/+0x10c/+0x108 and shop
pointers +0xf8/+0x100/+0xfc for town IDs 1/2/3. The inn page/center
and shop page/center/header variants inherit native room bases. Shared
inn sides, shop lists, actions and inventory bases retain their positively
bound tables. Exact pointer reuse is High; a complete data/logic taxonomy
and whole room composition are Medium (`R2-ENGINE-257`).

| Classes | Callable slots | Data overrides against town 1 | Logic overrides | Equivalent cleanup overrides |
|---|---|---|---|---|
| inn pages 2/3 | 00..8c | 04,78,88,8c | 80,84 | none |
| inn centers 2/3 | 00..84 | 04,80,84 | 2c | none |
| shop pages 2/3 | 00..94 | 04,78,8c,90,94 | 80,88 | none |
| shop center 2 | 00..a8 | 04,14,7c,88 | 2c,54,78,80,84,8c,a4 | 90,94,98,9c,a0 |
| shop center 3 | 00..a8 | 04,14,78,7c,88 | 2c,54,80,84,8c,a4 | 90,94,98,9c,a0 |
| shop headers 2/3 | 00..b8 | 04,b4 | none | none |

These ten derived classes have 396 slots per locale: 326 inherited,
37 data, 23 logic and 10 equivalent overrides. Across both locales that
is 652 inherited, 74 data, 46 logic and 20 equivalent rows
(`R2-ENGINE-257`, Medium for semantic labels).

All ten derived +04 wrappers retain the base's 17 instructions and change
only the destructor call target. The data label covers the wrapper. Derived
destructor bodies were read only for the headers: druid `L2.00673`
forwards to `L2.00674`; other derived room destructor bodies remain
unclassified. Shared widget and shell +04 have the same deleting-destructor
wrapper shape; window +04 semantics remain Unknown. Shop-center +14
changes only the text-index base from 0x3e to 0x116 or 0x112, retaining
the base's four-category rectangle loop (`R2-ENGINE-257`, Medium).

Every remaining derived slot has its direct base's exact target. The five
shop cleanup overrides have identical native instruction sequences after
normalizing local branch targets. Other changed addresses alone do not
prove changed behavior. Shared callback purposes that were not interpreted
remain Unknown (`R2-ENGINE-257`, `R2-ENGINE-260`).

The EN shared character panel is stored at application +0xe0 by constructor
L2.00696, with table L2.00699 and direct base L2.00671. Its prefix has
33 nonzero targets through +0x80, followed by zero +0x84 and the next
table at +0x88. It has 18 reused targets, 12 changed targets and three
extensions against the 30-target window prefix. The zero cell's role and
changed method purposes remain Unknown; no per-town panel class follows
from this binding (`R2-ENGINE-260`, High / Unknown).

### Druid inn

The inn draws `interface/inn_druid/TavernMain.bmp`, shared inn manback,
ManBackTalk, LUOver, LDOver and RUOver bitmaps, druid waterdrop and
taverner art. Let P be the page origin and C=(160,0) the center offset.
Background is P+C, water P+C+(168,144), taverner a1/a2 P+C+(40,128)
and static a30001 P+C+(104,152). Shared portraits, selection/quest
presentation, edges and children follow. The lower-right edge chooses
one of two global bitmaps. The page+0x6c child's DWORD +0x70 selects
EN `L2.00747` / RU `L2.01612` when nonzero and EN `L2.00748` / RU
`L2.01613` when zero. Both draw source (0,0), extent 16x242, at P+(464,238).
The field is set to 1 by the panel constructor, by a second class routine and by the panel painter (when the space below the panel exceeds its height and the application flag word is 1), and toggled by message 0x412; the panel painter draws EN global `L2.07477` when it is nonzero and `L2.07478` otherwise (`R2-ENGINE-1359`, `R2-ENGINE-1360`, High; EN and RU equal).
The field's gameplay meaning and live visibility remain Unknown; R2-ENGINE-5073 names the senders of 0x412
(`R2-ENGINE-258`, amended, `R2-ENGINE-368`, High for bounded draw rules;
`R2-ASSET-089` for the literal resource evidence).
The first chain pushes `graphics\interface\HumanBackL.bmp`; the second
pushes `graphics\interface\TextBackL.bmp`, in both locales. Allocation-null
arms store zero. Both keys are shared interface resources
(`R2-ASSET-089`, High for the selected binding).

| Animation | Installed files | Native rule |
|---|---|---|
| waterdrop | d0001..d0010, 116x96 | >100 ms; (cursor+1) mod (count-1), steady files 1..9 |
| taverner a1 | a10001..a10040, 128x196 | state 1, >100 ms, one-shot cursor through 39 |
| taverner a2 | a20001..a20030, 128x196 | state 2, >100 ms, one-shot cursor through 29 |
| static taverner | a30001, 32x24 | states 3/4 at a separate destination |

The initial wait is rand()/16+3200, or 3200..5247 ms on the selected
15-bit source. Idle expiry chooses (wait&3)+1, mapping 4 to 3. A1/a2
completion returns to idle. State 3 changes to 4 and stores a wait of
1000..3047 ms (`R2-ENGINE-5194`); the next admitted >100-ms state-4 tick returns to idle. Cursor
reset preserves the cached bitmap, so a restarted episode need not first
display file 1. Water uses a count-minus-one helper despite ten loaded
names. Tooltip, mouse and click methods are inherited
(`R2-ENGINE-258`, `R2-ASSET-065`, High).

### Druid shop

The center loads ShopFrame.256, ShopMain.bmp, elven.bmp and
hili_armor/magic/potion/elven.bmp under `interface/shop_druid`, plus
`movies.res:shop_druid/a10001.bmp` and a1/a2 keeper series. The header
loads druid ShopInv and four ShopArrow bitmaps. Shared inventory/action
widgets remain native classes (`R2-ENGINE-259`, `R2-ASSET-065`).

With C=(164,0) relative to page P, center order/destinations are frame
P+C+(0,0), background +(5,8), admitted elven +(93,172), selected armor
+(5,112), magic +(5,52) or potion +(121,36), keeper +(197,92), then
children. Campaign query 0x302 admits elven paint/click/selection only
on nonzero return; outside campaign the predicate admits it. Tooltip
still scans four rectangles. Original ScenarioGetVar reads bank770 for
0x302; ordinary Leave70 stores it to 1. This enables the gate without
an intervening writer. Druid inn TalkTo kind 0, NPC 0x2a3, topic 0x4e
sets it to 2. NewGame clears it; the selected ScenarioLoad transfers its
saved raw bytes from Scenario-prefix offset 0xC08. Indexed SetVar and
kind-1 TalkTo can also address it. Complete producers and post-load client
mutation remain Unknown (`R2-ENGINE-259`, amended, `R2-ENGINE-367`,
`R2-SESSION-154`, High for positive local operations). The stock in that category is
empty until the druid inn talk adds class 4 (`R2-ENGINE-331`).

Keeper ticks require at least 100 ms. Each tick samples a fresh
5000+1000*(rand()%5) idle threshold, then chooses episode flag 0x10/0x20
when idle and admitted. Update increments counter modulo 30 and uses
counter+1 as the a1/a2 filename. Zero clears the episode; default is
a10001. An initialized episode starts its updated sequence at file 2,
passes file 30 and returns to default file 1. Kaarg instead uses modulus
20/default a10000 and additional fire transitions. Shared shell/button
art, audible timing and live pixels remain Unknown (`R2-ENGINE-259`, amended).

The druid shop's buttons come from the class constructor shared by all three shop builders, so a Buy (affordable: flag 0x20; refused: 0x40) and a Sell (credited: 0x20) use the shared responses and a Buy or Sell shows the a2 series; a refused Buy shows no keeper picture, and a category press sets no keeper flag, in EN and RU (`R2-ENGINE-1362`, `R2-ASSET-273`, High; Medium for the shared responses in this shop). A category press in the Kaarg and druid shops stores the category in page +0x132, rebinds the shelf list through `L2.00965` and repaints the header (`R2-ENGINE-1361`, High). Dropping an item of page 5..8 on the deal table may play speech (`R2-ENGINE-803`; the draw below 30, campaign mode, the page values and the shop pick are Medium); the keeper episodes request `Ddruid5` and `Ddruid6` (`R2-ENGINE-5194`, High / Medium).

The selected campaign entry stores EnterShop's return at page+0x160.
Installed EN/RU EnterShop returns zero, so the named ordinary entry does
not initiate pending dialogue. The client's nonzero branch formats
`shop\npc31m%d` from bits 16..27 and immediately calls TalkTo with the
same handle after requesting show. It contains no local progression
counter or ordered multi-key loop. Nonzero producers, pointer replacement,
other callbacks and a delivered sequence remain Unknown. The complete
DLL stub and local branch are High; composed entry is Medium
(`R2-ENGINE-369`).

## Tip popups

ROM2 ships twelve tips as sections `#tips1`..`#tips12` of `main.res` `text/town.txt`, once each in EN and RU; no other archive entry, map, library or executable holds a `#tips` key or a `tips=` value (`R2-ASSET-080`, High). Each client creates a tip panel at 12 sites and retexts one at 4 (`R2-ENGINE-307`, High). The generator tips `#tips5`..`#tips10` and their highlight cycles are in `R2-ENGINE-289`.

| Tip | Surface | Raised by | Panel rectangle on the page |
|---|---|---|---|
| `#tips1` | town 1 square | enter, TipsMode set | (328,0)-(640,200) |
| `#tips12` | Kaarg square | enter, TipsMode set | (328,0)-(640,200) |
| `#tips11` | druid square | enter, TipsMode set | (328,0)-(640,200) |
| `#tips2` | each inn | enter, TipsMode set and mode 2 | (160,0)-(472,200) |
| `#tips3` | each shop | enter, TipsMode set and mode 2 | (164,162)-(476,298) |
| `#tips4` | the open shop tip | idle message 0x402 with flag +0x404 bit 8 clear and a nonempty deal-table list, once per shop entry | replaces the `#tips3` text |
| `#tips<N>` | mission view | message 0x45b from a dialogue `tips=N`; no shipped text has one | (10,20)-(370,188) |

Sources: `R2-ENGINE-308` (High; Medium that 0x402 reaches the shop as a room-stack child), `R2-ENGINE-309` (High), `R2-ENGINE-312` (High for the rectangles; Medium for page positions). The gate shows no tip.

The list `#tips4` counts is the deal table's own list (no read code rebinds it; the callers of slot 0x90 were not censused; Medium), empty at each entry and filled by dropping an item on the table; opening a shelf rebinds the shelf header's list in the bodies read. While application flag +0x404 bit 8 is set the shop runs neither the tip nor its child callbacks. The tip body and the latch writers read the same in EN and RU (`R2-ENGINE-1352`, High; Medium for the delivery chain). In an EN run the first item on the table replaced the open `#tips3` by `#tips4`; a second item after Undo brought no tip (`R2-ENGINE-1352`). The table gains items through its drop slot (`R2-ENGINE-1353`, High; the effect of take, buy and sell on the list is Unknown). The census finds four sites and four whole-word zero stores; one of the four, `L2.07526`, sets bit 0x800 instead (`R2-ENGINE-1354`, amended; completeness Medium). The bit is read as "modal box open", and the greeting dialogue of a campaign shop enter sets it (`R2-ENGINE-5080`, High / Medium). In EN no shop child's vtable or direct call reaches the money-cell setter `L2.07528`; the pre-create view `L2.01100` and the modal push `L2.03080` have no direct caller in the shop code, though an application-level modal box may still set the bit while the shop is shown; the routine of the fourth site `L2.07529` is not placed (`R2-ENGINE-2675`, High for the references, Unknown for a live shop visit). In the bodies read (`L2.00965`, `L2.07476` itself, `L2.01897`, slot a4 and the shelf-header slot a4 rows read), open shelf, put on table and leave do not store the latch or the bit; the callees listed in the card were not read (`R2-ENGINE-1355`, Medium).

### Tip latches and persistence

No tip has a show-once latch. Close (0x45a) and the room leave delete the panel, and an entry that builds no panel deletes a leftover one, so a room tip shows again at each entry while TipsMode is set. A LOAD into a town uses the same entry, so its tip appears again (R2-ENGINE-5737, High). The mission tip is deleted by Close and by the next tip message with TipsMode on; no deletion by a LOAD or by the end of a mission was found (EN, Medium; R2-ENGINE-5753). The shop's `#tips4` latch and the generator latches reset at each entry (`R2-ENGINE-310`, High). No tip state is saved; SAVE and LOAD neither keep nor reset a tip (`R2-SESSION-140`, High / Medium).

TipsMode is the HKLM value `TipsMode` under EN `SOFTWARE\Rage of Mages 2` and RU `SOFTWARE\1C\Allods 2`, default 1. It is read once at startup and written at exit and after a cutscene through a handle opened with KEY_READ; inferred from that access mask, not observed, the write would be refused on Windows NT, so changes may not persist (`R2-ENGINE-311`, High; Medium for persistence). It gates every panel creation and the generator retexts, not the `#tips4` retext. Clearing it leaves an open popup until Close, leave or the next entry (`R2-ENGINE-311`).

### Tip panel look and text

Every tip popup is one panel class: an `lm.256` frame tiled over the panel less 8 pixels at the right and bottom, `font2` gold text, a Close button and a checked Show-tips box. The panel never sizes to its text, and no room or mission tip lights another control (`R2-ENGINE-313`, High; `R2-ASSET-081`, High).

Text splits at CR LF, drops blank lines, wraps greedily at spaces to the panel width minus 48, indents each paragraph 6 pixels, justifies non-final lines and clips past (panel height minus 60)/12 lines. No shipped tip clips: the longest, RU `#tips5` and `#tips6`, fill 11 of 11 lines on a 312x200 panel (`R2-ENGINE-314`, High for the rules; Medium for the line counts). Live pixels are Unknown.

## Selected town-2 and town-3 shop operation

The selected Kaarg and druid-town selectors enter their shop page and then
reach the common shop-entry request. The installed zero EnterShop result
controls the later dialogue branch. Composed trading reachability is Medium;
completed buy/sell and dynamic binding replacement remain Unknown
(`R2-ENGINE-373`).

Selected shop-owner constructors hold one shop pointer with four category
lists. Entry fills when category 0 is empty; the named explicit and deferred
refill paths share that pool. Per-town delivery, all owner replacements and
the meaning of every campaign event remain Medium or Unknown
(`R2-ENGINE-374`). A Scenario record change alone is not
evidence of an immediate list refill.

### Shop stock events

In a campaign every town's shop entry and refill reach one static shop
owner, built once per process; the shop holds no town (`R2-ENGINE-472`,
High / Medium). Every fill empties all four category lists and draws all
four from the record of Scenario's current location at that moment; it
skips while a deal is open (`R2-ENGINE-471`, High / Medium).

| Event | Draw |
|---|---|
| travel end through the map, opened by a mission end or a town exit, then 0x468 in a town (the mission-end arm posts 0x468 directly only when IsTownAvailable(0) returns 0) | all four categories, from that town's record |
| arrival at a mission | none |
| load of a save made in a town | all four, from the restored town's restored record |
| load of a save made in a mission | none until the next town arrival |
| New Game | none; the first entry draws only if category 0 is empty |
| shop entry with category 0 empty | all four |
| shop entry otherwise, shop leave, time in the shop | none in a campaign; the 180-tick pending refill needs server +0x74 nonzero |

The refill message 0x3f has one builder per root and two callers, the 0x468
arm and the load entry (`R2-ENGINE-470`, High / Medium). Returning to a
town draws its stock again; an earlier visit's stock does not come back
(`R2-ENGINE-472`). Departure and stage writes to a record reach the
shelves at the next town arrival; the druid inn TalkTo write reaches them
only at the next fill while town 3 is current (`R2-ENGINE-473`, Medium).
A sold item stays through entries and leaves until the next fill
(`R2-ENGINE-474`, High / Medium for EN bodies; the RU entry, leave, tick
and pending-refill bodies equal EN after masking hexadecimal numbers of five or more digits, and the RU fill
has the same three callers: `R2-ENGINE-1383`, High / Medium). A load through the load entry redraws stock at the town refill.
The static shop owner has four `.text` references per root. Its presence in the
saved graph remains Unknown (R2-SESSION-187). EN `L2.01660` serializes Pointer (R2-ENGINE-2757). A second EN New Game can retain stock
if category 0 survives and no refill intervenes (`R2-SESSION-188`). EN and RU agree in
the bodies read in both roots (`R2-ENGINE-475`, High / Unknown).

For valid positive requests and successful allocation, the selected category
split subtracts n-1 and its clone subtracts one, leaving Q-n in the source
and n in the clone. An exhausted category slot remains present. Pending
whole-stack removal removes the object. The selected display producer
receives n and assigns it to the selected display object; its branch
predicate, full server delivery and RU UI/clone bindings remain Unknown.
The composed contract is Medium (`R2-ENGINE-375`).

## Command image population

The graphics.res interface basename filter button/buttonsarea/panel has
24 BMP keys per locale, with equal EN/RU payloads. The two ButtonsArea
pictures are 160x238. Inn button1..3 on/off pictures are 140x46; its
left/right navigation pictures are 32x28. Generic, druid and Kaarg shops
each ship ShopButton1..4: 1/4 are 120x52 and 2/3 are 140x46. These are
High header and equality measurements over that filtered registry
population. Names outside the filter, other town/menu consumers and
shop caption font/ink remain Unknown (R2-ASSET-090).

## Inn option refresh and repeated seats

The option words come from EnterInn's code: 46 constant words chosen by stage 768, the town ID
and bank cells, plus up to 20 hire words. On a campaign inn entry the selector passes them, in
that order, to the addition producer, which walks them once by low word before the inn page
(Medium for the order against the page) (R2-ENGINE-1228, High / Medium).

The three inn entry builders preserve copied-option order within hire and talk vectors and
select seat 0 when either vector is populated, otherwise -1. TALK itself requests dialogue,
calls TalkTo and leaves the selection index unchanged. Its local body does not rebuild the
list. The application's close-message consumer remains unread, so the moment of a rebuild
after conversation is Unknown (R2-ENGINE-967, High / Medium / Unknown).

Each admitted option appends a vector element without key deduplication on the local path.
With successful allocation, repeated keys retain repeated elements. TALK finds the first
matching low16 word in the full copied list; duplicate talk seats request that first topic.
Actual duplicated seats remain Medium. Party membership is not a predicate in the read
builders/resolver; an option still needs its campaign-bank admission. Joining and consuming a
one-shot topic are separate changes (R2-ENGINE-968, R2-ENGINE-973, High / Medium).

Kaarg and druid page control slots +48/+4c/+54 and center slots +4c/+54 exactly reuse the
generic targets within each root. Shared button release runs Hire/Fire by copied bit31 on
hire seats, about text on their Talk button, and first-topic TALK on talk seats. A talk seat
has no first-button action. Composed dispatch is Medium; a visible Hire caption does not
guarantee kind1 admission, and first-key collisions retain their rejection rule
(R2-ENGINE-970, High / Medium).

### Empty dialogue and unavailable templates

On find=-1 the loader supplies one NUL byte and the builder takes the no-speaker branch.
TALK still reaches TalkTo. Empty parsing returns zero; entry ignores that return, whereas
the dismiss message requests close after another zero. An empty page with a dismiss action
is Medium; missing town-file buffer initialization and delivered pixels remain Unknown
(R2-ENGINE-969, High / Medium / Unknown).

The mission-entry candidate loop examines 20 hire pairs. Allocation sizes are not party
limits, and complete capacity/refusal behavior remains Unknown (R2-ENGINE-971). EN missing
template matches can reach second-table ordinal0, whose accessor computes a table address;
that is not proof of a NULL actor or an accepted fallback. Row0 contents, constructors and
the RU accessor cores remain Unknown (R2-ENGINE-972).

### Choice, death and town LOAD

Fire clears copied bit31 and calls TalkTo. Kind1 toggles selection, so a consistent selected
choice becomes clear; kind2 stores no bank value. The local Fire body does not delete a live
actor or write a disk save. Restored binding and final mission placement remain Unknown
(R2-SESSION-366, High / Medium / Unknown).

A received unit update with ID1..20 and state>1 clears availability. A subsequent successful
SAVE transfers the current bank; death alone proves no disk write. Delivery, intervening
writers and the next-visit composition remain Medium (R2-SESSION-367). Raw restoration of
4096 bank bytes leaves the first cold-LOAD town-frame roster, party, selected seat and
buttons Unknown; stored-value examples do not establish that frame (R2-SESSION-368).

Among 44 paired inn-area windows, two have equal bytes: TalkTo and the selected Scenario
SAVE/LOAD range. Twenty have equal address-masked instruction text, which hides callee and
global identity. Complete EN/RU behavior equality is Unknown (R2-ENGINE-974).

## Book and item casts, potions, school experience and kill value

A cast subtracts mana only when the caster's byte +0x4c has bit 4 set and the cast uses no item (+0x68 is 0); it then subtracts the spell's cost word +0xc from mana +0x9a. In the cast routine of the EN client, the RU client and the RU server, a caster whose byte +0x4c lacks bit 4 has no cost compared or subtracted; a caster with bit 4 and no item pays the word +0xc. That no other path charges mana for a cast is Medium: only word stores to +0x9a were censused (R2-ENGINE-2255, amending R2-ENGINE-544 and R2-ENGINE-018).

In RU, the school experience of a cast takes its cost from parameter 1 of the row the spell ID selects in the table at L2.08633, and the slot body reads no spell word +0xc. That this table is the Spells table and parameter 1 the Mana Cost column is Medium (R2-ENGINE-2256).

In RU, the bodies read of a Stone Curse cast from a staff (cast routine, point apply, Stone Curse arm, common suffix) call no award slot: the point apply's +0x70 call needs caster +0x68 = 0. The callees listed in the card are unread, and the census attributes calls to the nearest prologue, so the whole path is Medium (R2-ENGINE-2257, amending R2-ENGINE-487).

In RU, a kill pays the killer trunc(0.5 x V), where V is the victim's stored value +0x1c. For a human, Human slot +0x5c stores V = trunc(0.01 x the sum of the five school experiences). Template load, the item routines and item use call that slot; the award, a skill raise and recompute do not in the RU bodies read (Medium for completeness). Experience gained since the last call therefore does not count in V in those bodies (R2-ENGINE-2258, amending R2-ENGINE-480).

In RU, the item cast takes one unit of the bag item at the message's bag position. The arm that takes the bag item reads no item class; whether the client sends the message for an item without a castSpell first effect is unread. It casts only when the item's first Effect has tag 0x29 (castSpell). An empty Effect list or another first tag ends the arm after the take; no code in the arm puts the item back (Medium that it is lost). On the cell path, a spell whose row parameter 4 is not 2 returns the item to the bag (R2-ENGINE-2259, amending R2-ENGINE-405).

Item use reads no charge count. A potion Effect with flags 0 becomes singleuse (8). An Effect with neither bit 1 nor bit 2 in its flags, such as singleuse or charges alone, fails the entry test of attach and starts directly, once. A health Effect raises health up to the maximum, and a mana Effect raises mana up to the maximum. A drinker at health 0 or below gets the item back unchanged. No installed MagicItems or Spells row uses the charges keyword (R2-ENGINE-2260, amending R2-ENGINE-1831).

Such an Effect starts without a record, so a repeat does not renew it. Its stat delta adds again: attribute words cap at 100, and modifier bytes add unless the singleuse flag is set. No maximum is taken and the Effect is never linked, so no timer ends it; whether recompute (slot +0x58, unread) drops the added value is Medium, and no installed row reaches the case. The same-ID renewal applies only to Effects that pass the entry test (R2-ENGINE-2261, amending R2-ENGINE-1164).

Potion Medium Mana holds mana=+30 and Potion Big Mana holds mana=+100; Potion Big Healing holds health=+100. A living fighter with a mana maximum gains up to the potion's amount, capped at the maximum. Neither item use nor the mana arm tests the caster's class; the Human slot +0x40 gate of R2-ENGINE-1831 tests the mage bit only for Armor, Shield and Weapon items, and that a potion passes it is Medium (R2-ENGINE-2262, amending R2-ENGINE-1695).

## Goods, inns and transfers

A map scroll's price is MagicItems column 0 of its row: the base item price slot reads the effect list only for type 5 (a book, Spells parameter 21 of the first effect, 0 with no effect). A type-9 element's spell power does not enter. High for the slot in EN and RU, Medium for every scroll in play (R2-ENGINE-2335, amending R2-ENGINE-267 and R2-ENGINE-941).

An enchanted weapon, from a map or a shop, costs its base product plus each castSpell (0x29) effect's own price, plus one surcharge on the sum S of the other effects' sizes; then a signed compare holds the total at 19999999. The spell price takes the type-9 power without the shop's level bound (R2-ENGINE-265); the word is 16 bits, signed. A tag-1 effect returns its own dword at once, with no cap. High for the slot, Medium for prices in play (R2-ENGINE-2336, amending R2-ENGINE-267).

Enchanted armour, of a town or of a map, is priced by one slot. The first tag-1 effect in list order ends the walk and its dword is the price, uncapped. A negative S adds the negative surcharge trunc((1.5^(S/70) + 1) x S x 50), and no lower-bound compare stands in the slot. High for the walk and the signed arithmetic, Medium for exact prices (R2-ENGINE-2337, amending R2-ENGINE-267 and R2-ENGINE-1824).

A pack move from entry s to entry d unlinks the entry and inserts it before entry d of the shortened list: it ends at d, and the entries between s and d shift one place. An index at or above the shortened count appends, a negative one inserts first. A stackable item joins the first stackable entry of equal ID, so a part of a stack returns to its entry. High for the bodies, Medium for the order seen in play (R2-ENGINE-2338, amending R2-ENGINE-402).

A sale skips a pending item of price 0: no credit, no unlink, owner kept, so it stays in the pending list. Undo returns it to the customer's pack; the EN leave message runs undo and then leave. A leave without undo (the shop tick for a customer with owner byte +0x43 = 0, the victory transition) destroys it with the deal (R2-ENGINE-5077). High for sale and undo, Medium for the shown table (R2-ENGINE-2339, amending R2-ENGINE-266, which is partially retracted for two other clauses).

In EN, an item taken from a shelf by a base-item or armour clone keeps tag byte +0x4d = the shelf number 1 to 4 that insert and fill stored. Undo places an item with a tag on shelf tag - 1 (0-based) before any type rule, so a cancel returns it to the shelf it came from. High in EN, and for undo and placement in RU; the RU weapon and shield copies, constructor, fill and pending insert keep the tag too (R2-ENGINE-5077, High) (R2-ENGINE-2340, amending R2-ENGINE-333 and R2-ENGINE-375).

After the entry exits of R2-ENGINE-536 (finished quest, open quest of this player and Inn, an existing offer list), a ROM2 map Inn adds an item-delivery offer when the quest helper holds more than one Inn and the Inn's 11a word +0xd4 is nonzero; the offer holds that word as item (Medium: the ID reading) and another Inn's ID. A message delivery needs another Inn that the building list holds. No test of owner, distance or item stands in the helper, block 10 or the item arm read. Taking an item delivery builds an item of kind 0xe with the word and puts it in the hero's pack. High for the gates, Medium for the message kind and the ID reading (R2-ENGINE-2341, amending R2-ENGINE-536 and R2-ASSET-132). RU periodic item and timed-arrival handlers are identified (R2-ENGINE-2365, R2-ENGINE-2367). Other completion paths, observed play and matching EN/server transitions remain Unknown.

An Inn's gold reward is trunc(R / 250) x 250, R being the finished quest's reward dword held to 250..16383000. The whole amount is paid at once when the reward is chosen. High for the arithmetic, Medium for the shown number (R2-ENGINE-2342, amending R2-ENGINE-536 and R2-ENGINE-1912). The clamp and payment apply if construction proceeds. A first matching entry with zero reward reaches the same owner-byte gate as no entry (R2-ENGINE-2369).

An Inn's skill training spreads A = 250 x trunc(R / 250) over skills 1 to 5 in order with a carry c: the main skill and skill 5 do c += trunc(A / 5), each other sets c = (c >> 3) + trunc(A / 40). Experience is held at T(100); the excess passes to the next skill and what remains after skill 5 is lost. The level is written only for a skill left below T(100). High for the arithmetic, Medium for the meaning in play (R2-ENGINE-2343, amending R2-ENGINE-489 and R2-ENGINE-536).

For each listed player passing the flag, hero, distance and bag-ID tests, the RU check calls extract once. It deletes a non-null result and records the last player whose lookup succeeded, including on a null extraction. One-unit stack splitting is verified for Weapon. The map check includes four cells. Event 7 uses the last matching player's ID. With matching item and destination, the owner can finish an active entry and a different last player can fail it. The on-screen message is Unknown (R2-ENGINE-2365, R2-ENGINE-2341).

The periodic RU check uses the resolved unit's position and an inclusive four-cell map radius. In RU, event 6 with matching unit and destination skips states 1 and 2. Compare the current unsigned clock T to K = u32(S + (u32(D × 1000) >> 4)). T < K queues 1. T >= K queues 2. Applying the result requires state zero. Acceptance sets S, and event 16 with this quest ID sets S again. For S = 4294967280 and D = 16, K = 984. T = S already takes failure. The table at L2.11191 returns kind 6. Its assignment by the block-9 constructor is Medium on the published windows. The end-to-end message interpretation is Medium. Expiry away from the destination is Unknown (R2-ENGINE-2367, R2-ENGINE-2341).

An Inn reads a hero's spell book in its offer generator only as a gate: for a mage hero, with Inn +0xd0 nonzero and bit 22 of the book mask set, EN block 7 draws one of three offer classes by L2.00939(2) and appends one offer; no loop walks the book in block 7 and the offer's init stores hold no spell field (R2-ENGINE-4641, High / Medium). That offer's init stores +0x1c = 3 + L2.00939(6) (3 to 9, Medium), +4 the key, +8 the player word, +0xc and +0x18 the Inn's +4, and then L2.19480(3) sets +0x10 = 3 (Medium); the reader of +0x1c for these classes is Unknown (R2-ENGINE-4642, High / Medium).

RU tests the resolved escort unit's position within four Chebyshev cells of the registered inn. Event 6 compares full unit key and destination. The hero's position is outside this periodic test. The examined RU kill path, on reaching this tail with a non-null victim and victim +0x148 zero, queues event 4 with the victim's key. On an active escort with the same full key this can queue failure without a destination test. Coverage of other death paths is Unknown. The RU call at L2.06291 is in the escort owner-change routine (R2-ENGINE-2368, R2-ENGINE-1124).

RU uses the first entry matching player, giving inn and state 1. A zero reward value, including no matching entry, proceeds only for owner byte +0xa78 > 0x32. Selection requires a visitor-ID hit. It looks up the requesting unit's owner and uses that unit's pack. For an extracted ordinary item, unsigned index < u32(getter − 1) calls pack insert. Calling this boundary the last list position is Medium. For class 0xfffd, a null constructed unit or a zero placement result bypasses insertion. The preceding table lookup has no null test of its own. The visible effect at or beyond the ordinary-item boundary is Unknown. The RU call at L2.06295 is in the reward request routine (R2-ENGINE-2369, R2-ENGINE-2342, R2-ENGINE-1124).

## Creature attack kinds 1 and 2 (additions)

A Units row of attack kind 1 puts the low bytes of min and max - min into the blow's second pair, which the resolver adds on every call with no hit test and cuts by the target word `+0xc6`, the resistance word of magic kind 2 (the water kind of Sphere 2 spells, Medium for the name). A row of kind 2 puts the negated low bytes into the magic part and leaves the magic kind 0 (the kind byte `+0xbb` is unwritten and the zero block is read in RU only, Medium), so the EN default arm adds the positive part uncut when `L2.01042` returns (unread; the RU twin is a diagnostic call under `+0x63c` = 3, R2-ENGINE-2592), with no school, resistance or absorption: min 10, max 20 gives 246..492 under those two premises. No installed Units row uses either kind. High for the EN stores and the default arm's add, Medium for the composed damage (R2-ENGINE-2920).

## Teleport scroll in melee (additions)

In EN the item-cast arm parks a scroll's spell at unit `+0x44` and the scroll at `+0x68`; on the cell form the group method `L2.04337` gives every listed unit that holds a parked spell the order 0xe setter and every other listed unit the stand-down `L2.03312`, then clears `+0x44` (R2-ENGINE-2952). The relocation `L2.03593` that the Teleport arm calls ends, after a passed cell test, with the stand-down `L2.03312`: order 0xc at the new cell and pending kind 0; a refused cell leaves the unit untouched (R2-ENGINE-2953). So a mage in melee that uses a Teleport scroll at a cell loses its attack order at the use (order 0xe, pending kind 0) and stands with order 0xc after the arrival; command `+0xc` keeps the hostile; no body read re-arms the attack order, and a unit at order 0xc can still take a hostile through the idle planner (R2-ENGINE-1078, R2-ENGINE-1018, R2-ENGINE-1120), so whether the mage strikes again without a new order is Unknown (Medium) (R2-ENGINE-2954).

## Mana, relations, retreat, targets, cells and shields (additions)

- Maximum mana (EN recompute): when the maximum is nonzero it is rebuilt as 2·Spirit, plus k·log1.1(experience sum/5000 + 1) with k 2 for a mage and 1 otherwise, truncated, then multiplied by 1.1^Spirit/100 + 1 and truncated; a zero maximum stays and sets current mana 0; the item mana total is added after, and current mana is bounded by the maximum (R2-ENGINE-2965). The recompute is reached through slot `+0x58`; the census finds 42 indirect calls of that form (Medium: direct and register-form calls were not searched), which older claims place in the creation, equip, weight, effect, skill-raise and cheat paths (R2-ENGINE-2966).
- Relations on a direct blow: the EN blow resolver calls the hit hook with F = 0, hit or miss (R2-ENGINE-2967); between owners neutral both ways both directions turn hostile at once, and a direction whose low bits are already set, war or alliance, is left (R2-ENGINE-2968).
- Retreat against a flyer: the back-off test lists the radius-2 area list after the relation filter (R2-ENGINE-2969); a lone hostile of movement type 3 starts neither flight nor back-off, because both tests list only cell entry `+4` (R2-ENGINE-2970).
- Group target range of a caster: the selected spell's range while the caster can pay for it, else the weapon reach, when a group member holds a nonzero command byte `+0x78` (a computer-side writer of that byte is Unknown, and without one every group member uses its weapon reach); within range the distance counts as 1 (R2-ENGINE-2971).
- Cell occupants: one walking unit at entry `+4`, one flyer at `+8`, one building at `+0xc`; an instant area hits all three, a lasting area only entry `+4` (R2-ENGINE-2972).
- Shield and two-handed weapons: equipping either moves the other to the bag when the weapon's parameter 14 ("2 handed") is 2; neither equip refuses because of the opposite slot (a shield with word `+0xc` = 0 and the parameter 15 test still refuse); parameter 14 as the 2 handed column is Medium, so bows and the crossbow are never worn with a shield (R2-ENGINE-2973).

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

## Kill school, second scroll, cell hits, worn element, neutral area damage and a negative purse (additions)

Kill school (R2-ENGINE-3565, R2-ENGINE-3566, R2-ENGINE-3567, R2-ENGINE-3568): after the hit, the single-target carrier
(an owned caster, `L2.03453`(caster) zero, object byte +0x41 nonzero) and the area occupant (row not 14, the tests of
R2-ENGINE-985 steps 4 to 6 passed) store victim byte +0x48 = the spell id, overwriting the kind the resolver wrote
(amending R2-ENGINE-2533, R2-ENGINE-2534, R2-ENGINE-1826 and R2-ENGINE-1158); on the other branches the kind stays. A
mage's Lightning kill credits Sphere 3 (row 10) and a Blizzard kill Sphere 2 (row 7) (Medium in play); each hit's
payment is the damage object's call of slot +0x6c with the spell id, not the +0x48 store. A mage's blow pays skill 0,
which the award refuses; its kill reads Spells row k for the live element kind k, so kind 0 pays nothing, kinds 1 to 4
Sphere 1 and kind 5 Sphere 2. No instruction in the item code (L2.15650..L2.15651) and no base constructor stores
weapon bytes +0x69..+0x6b by displacement; eight other rows are unclassified, so a plain weapon's kind is what its
allocation leaves (Medium). RU L2.08633 and EN L2.05912 are each the immediate of 17 `mov ecx` instructions (14 before
the row getter); EN L2.08633 is not referenced. That it is the Spells table is Medium.

- Second game (EN): the death of a unit comes only at health -10 or less, where the award passes over owner and ally; so the kill of a companion or an ally pays the one noted last on him, that of a summoned creature nobody (R2-ENGINE-1158, High for this point).

Second scroll (R2-ENGINE-3569, amending R2-ENGINE-2976): EN, the target form installs the order 0xd setter as the cell
form installs 0xe. EN, each scroll read takes one scroll out and none returns (with no earlier spell at +0x64). EN, a
second read while walking to an out-of-reach target replaces the first cast and loses the first scroll; mana is
unchanged. EN, a second read during the wind-up waits; a third read before the first release makes the third spell
follow the first with mana charged, after the release with no mana; the second spell does not take effect when a third
read replaces its order before it starts (Medium).

Cell hits (R2-ENGINE-3570): the three EN cell getters return record entries +4 (kinds 1 and 2), +8 (kind 3, the
flier) and +0xc (the building). RU, Fire Ball damages the walker and the flier of one cell (Medium; the Fire Ball stage
is RU); a unit two cells wide is in entry +4 of each covered cell and is hit once per covered cell inside the square, at
damage divided by the size byte squared, / 4 for width 2 (Medium; the Fire Ball stage is RU).

Worn element (R2-ENGINE-3571): EN, an armour's fire element survives the armour's removal (Medium); changing the sword
stores 0 in the element slot for a weapon of parameter 5 below 10 and the dagger's equip copies its own bytes. EN, Unit
SAVE and LOAD move the 64-byte block +0xd4 raw. No read routine re-applies the worn items after LOAD (Unknown).

Neutral area damage (R2-ENGINE-3572, reading the copy of R2-ENGINE-1399): EN, Fire Ball's local copy carries the caster
and the block to the resolver; its F = 0 hook sets bit 0 of both relation bytes, and the occupant's later F = 1 hook
changes neither byte and does not increment victim command +0xac (Medium).

Negative purse (R2-ENGINE-3573, R2-ENGINE-3574): EN, the purse adder has no bound. EN, the shop buy (`cmp`, `jge`), the
hand gold drop (`jle`, `jle`) and the client buy response (`test`, `jge`) compare signed; at a purse of -100 a buy
priced 10 is refused by the client and would be refused by the server, and the hand drop is refused. EN, the Undo plaque
(page +0x150, Medium that it holds the purse) is drawn through `%d`.

## Planner slots in combat and a low-health Teleport caster beside dead hostiles (additions)

Planner slots in combat (R2-ENGINE-3585, amending R2-ENGINE-651, R2-ENGINE-1244, R2-ENGINE-1246, R2-ENGINE-1120 and
R2-ENGINE-2695): EN, one computer druid whose Mind (100), slots 5 and 0x1b with thresholds 0x4000 and 0x2000 and
relation bytes were set by memory writes, 4 or 5 cells from its target. Its top-level planner calls, all from the call
site `L2.15708` (placed in the Group mode-18 arm by a registry entry, not read), came every 16 ticks; the druid's group
programme and the planner's other callers were not observed. In each planner level both slots were drawn and the last
slot drawn below its threshold went to the special cast and the preparer; no cast routine probe ran. With no pick, a
Mind draw below 30 called the planner again on the same target and the outer level stored `+8` = 5 (byte `+8` was 8
before the store in 24 of 28 outer levels, 5 in 4); what the druid did after `+8` = 5 is Unknown. A draw of 30 or more
reached the book draw. The path to the store reads no distance to the target, so the same holds in melee reach (Medium;
not run). Medium that a creature whose Mind and slots come from the game's data does the same.

Teleport beside dead hostiles (R2-ENGINE-3586, amending R2-ENGINE-1440, R2-ENGINE-3424, R2-ENGINE-3429, R2-ENGINE-2690,
R2-ENGINE-2691 and R2-ENGINE-3001): EN, a computer druid with a Teleport object made by writes in slot 0x17, health 10
and `+0x44` 50 written, and, by a reading of two scans whose unit rows are not committed, only dead hostile units within
the list radius (10 cells if the byte is 5, Medium). The flee test was called once in each dead-hostile phase and
returned 0; the cause of the few calls is not read. The flee body and its Teleport exit were not reached. The druid
cast Heal on itself once when Heal was booked; "otherwise stood" is read from 0 hits at every probe, not observed. So
the corpses were not in the list the flee test counts. In a control with units made hostile by a write (the planner's
target was the druid itself in 45 of 47 calls; no living enemy of another owner in range) the flee test returned 1 and
the Teleport exit cast Teleport at a cell away from the druid. Medium for a druid at low health by the game's own
`+0x44`.

## Scroll reads during a cast and a worn fire Effect across SAVE and LOAD (additions)

Scroll reads during a cast (R2-ENGINE-3587, amending R2-ENGINE-3569, R2-ENGINE-2976 and R2-ENGINE-1261): EN, a mage
hero reading Scrolls of Stone Missile (a short cast) at a party member; the stack's count was set to 3 by a memory
write before each case; one spell and one target. Each read took one scroll out of the bag; none returned to the
stack. A cast starts in substate 0 of state 0xd, holds substate 5 for 8 ticks and is released on the next tick
(substate 7); the release cleared `+0x64` and `+0x68` for a cast fed by a parked scroll and kept `+0x64` for a book
cast. A second read before the first cast starts left one cast, with the second spell; the first scroll left the bag and
its pointer was overwritten; what became of the item is Medium. A read at the last tick of substate 5 of a scroll-fed
cast did not stop that cast; its release removed the scroll the read parked, and the read's spell then started with
`+0x68` = 0 and was charged (one event). A read after a release started its own cast after the recovery, uncharged.
Reads at earlier ticks of substate 5, during a book cast, two reads inside one wind-up, a long-cast spell and a hostile
target were not run (Unknown).

Worn fire Effect across SAVE and LOAD (R2-ENGINE-3588, amending R2-ENGINE-3571 and R2-ENGINE-2975): EN, a warrior with
a plain sword and a helm whose Effect was set by writes to key 44 (bytes 5 and 10). The helm's equip and its removal
each ran the key-44 arm and wrote the modifier slot 5, 10, 1; blows then carried kind 1 with 5 and 10, with the helm on
and after it came off. After sword to axe (bytes 0) the slot read 0, 0, 0 and blows carried kind 0; the removal and the
equip are not separated. After a SAVE and a LOAD of each state the slot and the blows were unchanged. In five LOADs no
key-44 Effect arm, equip or child start ran on the three heroes (the armour equip was probed at three of them only);
each LOAD equipped items on two other units. A worn robe whose Effect had been set to key 44 while worn stayed
unapplied through a SAVE and a LOAD. Other Effect keys, shield and second hand stay Unknown.

## Grid hit test, range call for 0, script player key, book getter and swing start on a Building (additions)

- The EN grid hit test (slot `+0x8c` of six grid tables; the RU body is equal) returns, for the first cell i in row-major
  order whose rectangle holds the point less the view origin (`PtInRect`), i plus the scroll base, when that sum is not
  above list size - 1 and the entry's word `+6` is not 0xffff; otherwise -1. The 80 by 80 size is read in two EN
  builders; which table is the shop page's pack grid is Medium (R2-ENGINE-3765; amends R2-ENGINE-2338).
- The EN range helper returns 0 for an argument of 0 without calling the generator, as R2-ENGINE-959 states, and the RU
  helper is equal; a death pick over one entry then draws nothing (Medium, composed); the sort keys and the stack test stay
  as read before (R2-ENGINE-3766; confirms R2-ENGINE-959; the formula of R2-ENGINE-1150 holds unchanged).
- The EN script compile resolves a type-3 value v to the Player whose `+8` equals v, for the first owner element read;
  none of its four direct EN calls is a type 9..12 arm; the RU calls and indirect calls are unread (Medium)
  (R2-ENGINE-3767; amends R2-ENGINE-1680 and R2-ENGINE-3530).
- The book getter indexes the book by spell id; order 8 (Defend) asks it for id 0x18 and casts when the cost is at most
  the defender's mana; a mage following at 2 cells up to its distance reaches the idle heal choice (R2-ENGINE-5796); an escort is Unknown (R2-ENGINE-3768).
- The EN actor-step arm calls the strike check for a state-3 target with no class test in the arm: the attacker's
  Invisibility counter is set only when the target `+0x14` is nonzero and the attacker passes its tests and the id-12 mask,
  and an ownerless Building exits first; whether an attack order on a Building reaches state 3 is Medium
  (R2-ENGINE-3769; amends R2-ENGINE-2919).

## Divergence answers: hire placement, thresholds, raised unit (additions)

- A hire that joins the owner list is placed by party placement when the join flag is set (Medium for a campaign hire; the flag in a campaign is unread); Fire is from older claims (R2-ENGINE-3706).

- Session +0x74: the creator is called with 2 at both campaign starts, 0 at host start and restart, and app +0x5d8 at one more site; init's store +0x74 = (mode < 2) and the map build's (type-0 dword 0x84 > 1) are older claims' (Medium); the callers of L2.00283 are unread (R2-ENGINE-3708).

- A unit raised by Animate Dead: the arm tail stores no timer, caster field or summon key (the calls are unread); the Unit class award slots +0x68 and +0x6c return at once, so a creature's kill of it pays no experience (Medium); of 27 calls through [reg+0x64], 3 are classified; the victory transition detaches it by class (older claims) (R2-ENGINE-3709).

- A building caster leaves the caster list (Session +0x7c, +0x10) by the structure resolver (a blow or Blizzard on its building) or, among the direct calls found, when the whole list is drained: the victory world clear, and L2.15974 (whose callers are shutdown and the container destructor by registry name); its built Unit casts at most once, with mana 0 and no cooldown (R2-ENGINE-1561, 1740, 1562; Medium) (R2-ENGINE-3711).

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

## Multiplayer Inn right panel and character panel controls

Sounds are requests through the play routine (direct calls; what is heard is Unknown). Inn rows: EN read, RU Medium;
the non-campaign arms are those with app +0x5d8 not 2 (Medium). Character rows: EN panel +0x78 (the multiplayer page:
Medium).

| Control | Press (0x201) | Release (0x202) | Look | Claim |
|---|---|---|---|---|
| Inn Get (plaque 0) | no direct call | stores the choice; no direct call | press and hover only (painter returns when page +0x110 is 0); caption row 0x15f, 0x164, the session-query caption or empty | R2-ENGINE-3930, R2-ENGINE-3931 |
| Inn About quest (plaque 1) | no direct call | requests `SFX\Talk.wav` (page +0xb4) after the offer or treasure text, when offers or rewards are listed | press and hover only (painter returns when page +0x110 is 0); caption row 0x160, 0x165 or empty | R2-ENGINE-3930, R2-ENGINE-3931 |
| Inn Exit (plaque 2) | requests `SFX\Out.wav` (page +0xb0); again on a double click | leaves through `L2.00751`; no direct call | press and hover only (painter returns when page +0x110 is 0); caption row 0xe8 | R2-ENGINE-3930, R2-ENGINE-3931 |
| Character Accept | requests `SFX\Click_Ok.wav` | 0x445 | press and hover only (painter returns when view +0x98 is 0) | R2-ENGINE-3932 |
| Character Delete | requests `SFX\Delete.wav` | question and delete; nothing on the last row | press and hover only (painter returns when view +0x98 is 0) | R2-ENGINE-3932 |
| Character Rename | no direct call | edit field (not on the last row), then requests `SFX\Rename.wav` | press and hover only (painter returns when view +0x98 is 0) | R2-ENGINE-3932 |
| Character Cancel | requests `SFX\Undo.wav` | 0x446 | press and hover only (painter returns when view +0x98 is 0) | R2-ENGINE-3932 |
| Base button (`L2.07351`) | requests sound entry 2 when enabled | posts its command inside; no sound (Enter and hotkey: no sound) | bit 1 clear: remap `L2.03082` with 3 (Medium that it darkens); other caption colour in the arm +0x64 = 0 | R2-ENGINE-3933 |

R2-ENGINE-3931 amends R2-ENGINE-246's caption keys for multiplayer pages.

## Inn intercept and raid quests: order at take, no time limit, failure and notices (additions)

Taking a kind-11 (intercept) or kind-12 (raid) quest gives the target's group, in EN and RU, programme 2 with point +0xa = cell +0x10 of the request's receiver (the receiver is the Inn: Medium) and group record +0x48 = 1, through the group method of script action 6 p0 2 (R2-ENGINE-4520); what programme 2 does on the way is unread (R2-ENGINE-882: sight, planner on a target, else a walk to the point; its callees are unread). The request tail's kind table has nine words (kinds 4 to 12): the three-word
reading of R2-ENGINE-2341 and the statement of R2-ENGINE-3785 that the classes of blocks 4 and 5 have no taken arm are
amended. The quest bodies read give no order before a take (the only direct callers of `L2.08414` are the two take arms and script action 6; other order setters are not censused); whether a map's own AI or scripts move the target is not read.

| Situation | What the EN program does | Claim |
|---|---|---|
| Target not killed for a long time | No clock or step limit in the bodies read (the handlers, the Inn step, the Inn checks); in the bodies read an open entry ends by a kill, by arrival, by another's kill or by the Inn page's request 0xaaaaaaaa; the two take arms of the quest bodies read call `L2.08414`; script action 6 can too | R2-ENGINE-4521 (EN parity of R2-ENGINE-3786) |
| Target or group killed, credit to the quest's player | finish (queued; state 1 is set by slot +0x1c `L2.19038`, unread), notice code 0x20 | R2-ENGINE-4521, R2-ENGINE-4523 |
| Killed with another credit | per-player bit 0x80, entry removed with no state change, notice code 0x80 | R2-ENGINE-4521, R2-ENGINE-4523 |
| Target within radius +0x3c of the Inn (RU map build stores 4, R2-ENGINE-2365; the EN store is unread) (events 6 and 11 of R2-ENGINE-3852) | state 2, per-player bit 0x40, notice code 0x40; unit and group untouched; no payment | R2-ENGINE-4522 |
| Inn page closed with page +0x13c nonzero | request 0xaaaaaaaa: event 0x11 for the player and the Inn, then event 2 on the entry found: state 2, per-player bit 0x40 as above; the button that toggles +0x13c is unread | R2-ENGINE-4522 |
| Failed entry | kept with state 2 until its player enters the giving Inn, which deletes that player's state-2 entries of that Inn before it builds offers; whether it blocks a new offer of the same unit is read through event 0xc and `L2.02773` only in RU (R2-ENGINE-3850) and is Unknown in EN (R2-ENGINE-4522) | R2-ENGINE-4522 |
| What the client shows | notice rows 0x58 (code 0x10), 0x59 and 0x5a (0x20), 0x5b (0x40), 0x5c (0x80) for 5000 ms; panel rows of states 0, 1, 2 in grey, white and red colour tables with frames 0, 1, 2 | R2-ENGINE-4523 |

## Inn escort quest (kind 4): take, arrival handover, commands, owner 0 and death (additions)

Taking an escort offer hands the escorted unit, in EN and RU, to the owner of the unit that made the request (the hero's player: Medium) through the owner-change routine: the unit leaves its Group and its old owner's unit list, gets the new owner, joins a new Group in that owner's list, and the Group gets order 0xc in each member and programme 3 (R2-ENGINE-4530, amending R2-ENGINE-2341 and R2-ENGINE-4520). No quest routine read orders the unit after the hero; it may move by its new owner's commands, by programme 3 or by a routine not read (Medium).

At each Inn step with the unit within four cells of the Inn that holds the entry (the target Inn: Medium), the arrival check looks up, at the Inn's own location, the building with nonzero byte +0x40 at the smallest distance, the last of equals, and hands the unit to that building's owner; if the Inn is a member of the list `[[Session +0x7c]]` (Medium), the Inn itself is at distance 0 and nothing is nearer, so only a later building at the Inn's cell can take its place. Byte +0x40 is the Building constructor's first argument, the type-4 kind for an Inn. The handover runs again at every step inside the radius, whatever the quest's state (R2-ENGINE-4531, amending R2-ENGINE-3850 and R2-ENGINE-2368).

Unit commands find a unit only in the unit list of the player named by message word `+5`, the list the handover moves it into: after arrival, when the returned building's owner is not the taker's player, only the new owner's commands reach the unit (R2-ENGINE-4532, Medium; amending R2-ENGINE-1198).

When the returned building's owner pointer is 0, the routine stores 0 as the unit's owner and reads through it four instructions after the store (`L2.19083`, read at `L2.19084`), with no test before; what follows is Unknown (R2-ENGINE-4533). No installed map holds an Inn with owner word 0 or above the map's player count; whether every lower number has a Player was not read (R2-ASSET-237, R2-ENGINE-5864).

In RU the kill tail queues event 4 for a victim with `+0x148 = 0`, which fails a state-0 escort (state 2) when the death reaches that tail (Medium); the EN kill routine is not read; the EN slot `L2.19085` is equal. The arrival check reads no unit field other than `+0x10` and `+0x14`; the unit lookup tests no state, but the kill walker (R2-ENGINE-831, R2-ENGINE-1696) unlinks a unit of state 0x10 from the owner's unit list and the session unit list and moves it to the corpse list, so after the walker has run the lookup no longer finds it; the arrival check reaches the dead unit only through the cached pointer set earlier. Whether a unit that dies inside the radius gets the handover and event 6 depends on that cache and on the order of the kill walker and the Inn step (Unknown) and the corpse object's lifetime (Medium) (R2-ENGINE-4534).

Magic reads next to this machine's spell claims (EN): the Poison Cloud arm and its first 256 suffix instructions write no
Effect +0x42, the suffix tail and helpers being unread, and the Effect holds the parser's 128 (Medium) (R2-ENGINE-4730, High
/ Medium; amends R2-ENGINE-1575); the spell table takes the binary route when either data file opens, and both failing
returns 1, which runs the text parser (no other case runs it, Medium); where the mana charge runs, a Mana Cost of -1 passes
the signed compare and adds 1 to mana (R2-ENGINE-4731, High / Medium; amends R2-ENGINE-3111); item use `L2.06444` itself
reads no charge and tests no class or mage bit, its callees and the Human slot +0x40 gate of R2-ENGINE-1831 being unread,
and a charges-only Effect fails the entry test only if the mask bytes exclude flag 4 (unread, Medium) (R2-ENGINE-4732,
High / Medium); the shop phase two picks MagicItems row i+5 when a 1..2 draw is 1 and row i+34 otherwise (R2-ENGINE-4733,
High / Medium); qsort writes neither stale comparator slot by the named stack stores before its first compare
(R2-ENGINE-4734, High / Unknown); the slot-5 restoration list is the kill walker's list, whose removal at state 0x10 is
R2-ENGINE-772's and 830's, other paths unread (R2-ENGINE-4735, High / Medium; amends R2-ENGINE-3749); and 7 unit-range
stores cover effect-mask byte 0x146 (R2-ENGINE-4736, High / Medium).

## Second-game town set 2: actors, clicks, dialogue, offers, hero death, shop leave and registry (additions)

Inn actors and page state. An inn option resolves to the first client unit object whose word +0x1dc is its number, else to a fallback drawn as Unit1; on a talk seat, flags bit 0 selects hero art and bit 1 the mage. All three inn pages set page +0x110 to 1 at enter and 0 at reset, and the shared button painter draws nothing while it is 0 (R2-ENGINE-5070, High / Medium).

Clicks. One press on a seat selects it; in campaign mode a double click (Medium) also hires, fires or talks; a release does nothing. The generic, druid and Kaarg pages share these slots. On a talk seat the first button is blank, the second is Talk (R2-ENGINE-5071, High / Medium).

Dialogue box. One layout serves every town. Child corners are the constructor operands, read as relative to the box (Medium) (R2-ENGINE-5072, High / Medium):

| Part | Corners | Condition |
|---|---|---|
| box | (30,120,610,360) | always |
| portrait | (30,54,118,168) | the section has a speaker value |
| text | (128,36,428,172) | with a portrait |
| text | (48,36,428,172) | without a portrait |
| button | (200,172,280,198) | always; next page, then close |

Hero panel. The panel's two views are switched only by a button release in its top strip (x from left + 0x80 to the right edge, 0x24 high) and by the Tab key, both while application bits 0x200 and 0x400 are clear (R2-ENGINE-5073, High / Medium).

Delivery time. Timed (message) delivery, generator block 9; the item delivery of block 10 has no time (R2-ENGINE-2341). D = trunc(sqrt(dx x dx + dy x dy) x 256 x (r + 1.5) / speed), with r = rand / 32767 and speed the hero's word +0x8c; the limit is (D x 1000) >> 4 ms from the start and is tested only on arrival (R2-ENGINE-5074, High / Medium).

Hero death (EN `allods2.exe`). The shield, the weapon (under a data parameter) and slots 1 to 12 go into the bag; a non-empty bag falls as a sack in the death call, without gold, unless the cell refuses it (R2-ENGINE-2910): then the sack, the bag and the equipment in it are destroyed. The hero has a new empty bag. The return body gives no item back and does not touch the purse (Medium); durability is Unknown (R2-ENGINE-5075).

Hire seats. The generic painter has no town or stage test and draws no hire while the selection is -1 (R2-ENGINE-497): seat back, `Unit%d` by actor +0x24, and main.txt row 0x101 on a hired seat. The stage reaches the picture only through the actor's template row (Medium) (10000 + 10 x ID, or 9998 + 10 x ID + stage / 10 where the family has suffix rows) and is also the number in `npc%daccept%d` (R2-ENGINE-5076, High / Medium).

Shop cancel and leave. Cancel uses the shelf tag in RU and EN for every copied item class read. The leave message undoes the deal first. The shop tick for a customer with owner byte +0x43 = 0 and the victory transition do not: they delete the deal and the items on the table. In EN the byte is set at the join and cleared when the player's connection is lost; an ordinary tick destroys nothing (R2-ENGINE-5077, High / Medium).

Inn registry. Every inn the map's building loader makes has a record; the records are visited by bucket (id >> 4) mod 17 upwards, the newest first within a bucket, then the queued events run. Event 7 takes one item from every carrier in range and credits the last in player-list order. Entries of other owners with the same item and inn fail, so an earlier carrier loses the item and the quest (R2-ENGINE-5078, High / Medium).

Offer clean-up. An inn's counter runs without a start condition; above 120 passes with no visitor the inn's offers are deleted. The request 0xaaaaaaaa comes only from closing an inn page with +0x13c nonzero. The player-wide delete `L2.03151` runs at a map load and at a disconnect; no inn or unit destructor and no mission end calls it. Single entries are also removed by another player's kill (R2-ENGINE-4521) and at the giving Inn's entry when failed (R2-ENGINE-4522) (R2-ENGINE-5079, High / Medium). A SAVE does not hold the counter: after LOAD it is 0 (Medium for writes through an index or a block copy, R2-ENGINE-5772) (R2-ENGINE-5676, High / Medium).

Modal bit. Application +0x404 bit 8 is read as "modal box open". In a campaign each shop enter opens the greeting `shop\npc31m%d` when the DLL returns a topic, so the bit is set while that greeting covers the shop (R2-ENGINE-5080, High / Medium).

Hero strip. Buy and sell send list 2 again. A purchase goes to the bag's tail or into an equal stack, earlier entries keep their order, and the gold entry stays last (Medium) (R2-ENGINE-5081, High / Medium).

Campaign mode. Application mode 2 is stored only by New Game and Load. A companion that joins in an inn enters the owner's list and a new group with order and state 0 and no cell; the party placement gives the cell at mission entry (Medium) (R2-ENGINE-5082 [+0x50 of a companion partially retracted, R2-ENGINE-5854], High / Medium).

Second-game town set 2: inn actors and page state, seat clicks, dialogue box, hero panel toggle, delivery time, hero death and return, hire seat, shop cancel and leave, inn registry order, offer clean-up, the modal bit, the hero strip list and campaign mode (R2-ENGINE-5070, R2-ENGINE-5071, R2-ENGINE-5072, R2-ENGINE-5073, R2-ENGINE-5074, R2-ENGINE-5075, R2-ENGINE-5076, R2-ENGINE-5077, R2-ENGINE-5078, R2-ENGINE-5079, R2-ENGINE-5080, R2-ENGINE-5081, R2-ENGINE-5082 [+0x50 of a companion partially retracted, R2-ENGINE-5854]; grades on those claims; they amend R2-ENGINE-246, R2-ENGINE-247, R2-ENGINE-496, R2-ENGINE-1354, R2-ENGINE-2339, R2-ENGINE-2340, R2-ENGINE-2675, R2-ENGINE-3851, R2-ENGINE-497, R2-ENGINE-521, R2-ENGINE-1359, R2-ENGINE-1866, R2-ENGINE-2365, R2-ENGINE-2366, R2-ENGINE-2671, R2-ENGINE-4105, R2-ENGINE-4853, R2-ENGINE-4882).

## Town talk, shop doll, inn seats, clocks and mode words (additions)

Addresses are EN `allods2.exe`; the installed rows and files are equal in EN and RU.

**Speakers.** A town number becomes a unit through four lookups in order: key 10000 + 10 x number in Humans, the same key in
Units, the raw number in Humans, the raw number in Units. The highest-numbered named row wins (R2-ENGINE-5017, High /
Medium).

| Number | Row | Portrait | Claim |
|---|---|---|---|
| 22 | Humans `Fighter_Hero`, key 10220 | `equipment\mfighter\49.256` | R2-ENGINE-5014, Medium |
| 23 | Humans `Mage_Hero`, key 10230; not `ManMage_Unarmed`, whose serverID is 23 | `equipment\fmage\20.256` (class Medium) | R2-ENGINE-5010, High / Medium |
| 675, 677, 680, 681 | Units `Druid`, `MercenaryOrc`, `Druid_Mercenary`, `Druid_Preacher` | type picture with face 7, 1, 4, 7 (Medium) | R2-ENGINE-5017 |
| 90..94, 97, 99 | none; the fallback actor | `equipment\fmage\10..14`, `17`, `19` (Medium that no live unit has the number) | R2-ENGINE-5018, High / Medium |

The talk page holds a portrait, one text field and one button. It has no name caption (R2-ENGINE-5018).

**Rooms on a hosted map.** A shop ORs 2 and an inn ORs 4 into application +0x404. Bit 0 stays set, and the session tick keeps
running (R2-ENGINE-5011 [mode 3 name partially retracted, R2-ENGINE-5220], High / Medium; that mode 1 is the hosted game is Medium).

**Shop doll.** The whole hero panel accepts a drop. An item of the hero is equipped, used or returned to the bag, and a shelf
item goes back to its shelf. A double click on a worn item takes it off to the bag; on a hero-row item it equips or uses one; on a shelf item
it moves one to the deal table; on a deal item it moves one back (R2-ENGINE-5012, High / Medium; EN).

**Book mask.** After a book is learned the server sends field 0x100000, and the client stores it in the sheet unit's +0x1c
(R2-ENGINE-5013, High / Medium).

**Kaarg inn sound.** Entry requests the absent `Kin1` and loops `Kvox5`; a1 requests `Kman3`. The Pause key opens no pause box on
the inn page. The seat clock is first stored on the page's first paint after the program starts (R2-ENGINE-5015, High / Medium /
Unknown).

**Mode word +0x5d8.** Every campaign town entry finds 2: New Game and LOAD (names Medium) store it, and travel, mission leave, room return
and the game menu do not store it (R2-ENGINE-5016 [mode 3 names partially retracted, R2-ENGINE-5220], High / Medium).

**Word +0x404 at the gates.** The square of town 2 or 3 stores nothing there. The gate posts 0x442 and then 0x42d, and the global
map ORs 0x10 until it closes. The click arm and the 0x42d arm hold no refusal box. The drawn map after the gate is Unknown (R2-ENGINE-5022, High / Medium /
Unknown).

**Town 1 square.** The idle dispatcher requests a paint on every pass, and a paint admits at most one step after more than
67 ms. A step draws R(100) twice, and once more while the pointer is over the shop. The hover bits 0x200, 0x400, 0x800 and 0x1000 change nothing visible (R2-ENGINE-5021, High /
Medium / Unknown).

**Goods.** The largest value of an enchant follows two logarithm formulas of its price budget. The stored value is a roll
from 1 to that maximum, raised to the effect row's minimum for most effects. Two items with effects, kinds 3 and 4 aside, merge only when their effect lists are equal in the same order
(R2-ENGINE-5020, High / Medium). In a
death drop whose list holds no item of type 1, 2 or 7 the sort compares a stale stack value, so the order of the list and the
dropped item are Unknown (R2-ENGINE-5019, amended, High / Unknown).

## Reward list, map travel, talk text, shop speech and button ink (additions)

Addresses are EN `allods2.exe`. RU bodies equal the EN ones under a mask of addresses unless a line says otherwise.

**Reward list.** The inn's list has nine possible entries: bag A item, bag B item, named item, spell item (mage), potion, gold,
training, ally, enchant copy. The enchant copy adds one step to the first effect of a copy of one worn piece. The step is
X x L / 8,000,000, at least 1 and at most L. In EN L is 1, 5, 8 or 20 by effect tag; in RU five of the six capped cases also cut L
to the distance from the maximum (R2-ENGINE-3890, R2-ENGINE-4234). EN changes no worn piece; RU rewrites two of its words
(R2-ENGINE-5160, High / Medium).

**Random draws.** Draw (n) gives 0..n: (rand x (n + 1)) >> 15. The enchant gates pass 50 and 25 of 101 values. The weighted pick
compares 1..total with running sums; a draw that falls in an unnamed row is repeated, at most 100 times in the enchant roll
(R2-ENGINE-5161, High).

**Global map travel.** With L route points, each map paint draws up to point min(c, L - 1) and adds 8 to c. The travel ends when
c > L and the frame count has run out. The 100 ms timer paints the map; a repaint of the whole view stack also advances the
travel. A press starts c at 8 and a second press skips to the end (R2-ENGINE-5162, High / Medium). The first paint after the press
draws up to 8 dots and leaves 16; only the page's entry clears the Cross counter (R2-ENGINE-5734, High). A skip with no travel
running writes nothing (R2-ENGINE-5733, High).

**Map text in select mode.** Name: font 4, brown (65,47,20), centred at (230,27). Description: font 2, a 16-step ramp from
(192,180,120) to (32,32,32), centred at x 230, first line y 48, step 10. Lines break at spaces only. A word that with the
space after it is wider than the box stands alone and passes the edge, and extra lines pass the bottom. In EN a first word that with
its space is exactly as wide as the box, or such a last word without a space, never leaves the loop; RU takes it (R2-ENGINE-5166,
High / Medium). Whether an installed text has such a word is Unknown.

**Talk without text.** A missing `town.txt` section gives a page with the program's line "Nothing to say" and the close button, in
RU too. A missing `town.txt` raises file error 6; who catches it is Unknown (R2-ENGINE-5163, High / Medium / Unknown).

**Three inns.** The inns of towns 1, 2 and 3 share the child rectangles, the 18 seat rectangles, the captions and the button class.
Art, animations, sounds and clocks differ (R2-ENGINE-5164, High / Medium).

**Inn headings.** The client fills an empty heading +0xec with line number - 1 of `npcnames.txt`. The town's persons arrive without
a name in EN and RU. At stage 10 number 2108 is headed Peasant / Крестьянин; 207 and 517 show the type label in EN and
Арбалетчица and Волшебница in RU (R2-ENGINE-5168, High / Medium).

**After a hire.** The hero pane does not change (Medium). Its list holds own living units of types 0x20..0x3f and is filled when a room
opens; a hire has another type and is built at mission entry. The eye, previous hero and next hero icons play entry 1 of the
sound table `L2.02160`; the upper left icon plays none in the pane and sends nothing in a room (R2-ENGINE-5169, High / Medium).

**Shop speech.** A line can be spoken only when a held shelf item of nonzero price is dropped on the deal table, with 30
chances in 100, in campaign mode (Medium that no other path speaks). The table refuses an item when all its cells are used and no stack matches. The six name patterns are the same in the RU
program (R2-ENGINE-5165, High / Medium).

**Item text.** The stat slot holds one line by spell:

| Spell | Line of main.txt | Value for strength v |
|---|---|---|
| 21 | 182 | `%d`: v / 15 + 1 |
| 20, 28 | 185, 187 | `+%d%%`: 4v / 5 + 20 |
| 4, 8, 13, 19 | 183 | `+%d`: v / 2 |
| 11 | 186 | `%d`: v / 20 + 2, at most 7 |
| 14, 15 | 184 | `%d`: -(v / 30) - 1 |

Damage is `%d-%d`, Range `%d`, Duration `%5.1f` (R2-ENGINE-5167, High / Medium).

**Kaarg shop art.** The centre loads `hili_armor.bmp`, `hili_magic.bmp`, `hili_potion.bmp` and `hili_weapon.bmp` from
`graphics\interface\shop_kaarg\`. The shelf header, the deal table and the buttons load their own files there; the hero strip has
none and uses a shared back picture (R2-ENGINE-5170, High).

**Button ink.** The painters choose the ink by the hover index only: yellow (255,255,116) for the hovered button, gold (185,159,73) for
the others, one pixel lower while pressed. Captions are
centred at (554,67), (554,114) and (554,161) in the inn. No painter tests whether a button can act: an inn button without an action
has a blank caption, and an unpayable Buy looks usual (R2-ENGINE-5171, High / Medium).

**Town 3 and the save.** Town 3 has a square, an inn and a shop; no separate services page was found (Medium). The square is app
+0x114. The town save is
written by the driver EN `L2.00860` / RU `R2.0166` (R2-ENGINE-5172, High / Medium).

The application mode word +0x5d8 is 0 for a joined client, 1 for a host with its own player, 2 for the campaign and 3 for a server-only process (R2-ENGINE-5220, High / Medium; the mode names in R2-ENGINE-1845, R2-ENGINE-5011 and R2-ENGINE-5016 are partially retracted).

## Inn mode, gates, clocks, keepers and goods (additions, set 4)

Addresses are EN `allods2.exe`.

**Inn mode.** The client calls EnterInn only while application +0x5d8 is 2, at the inn selector and again at the page entry. The
member's eight stores hold 0, 1, 2 or 3 (R2-ENGINE-5190, High / Medium).

**Gates.** Selector 8 is the pointer inside the gate region in every town (R2-ENGINE-5191, High / Medium).

| Town | Pointer enters | Pointer leaves |
|---|---|---|
| 1, flag 0x301 set | `GateUp.wav` | `GateDn.wav` |
| 1, flag 0x301 clear | none | none |
| 2 | `Kdoor1.wav` | `Kdoor2.wav` |
| 3 | `Dout.wav` | none |

**Square state.** The Kaarg square is one view object for the life of the program; its entry zeroes the flags +0x208 and the gate
latch +0x1a4. The paint baseline and the voice and bird waits are process statics. The sound baselines are unset heap bytes before
the first request (R2-ENGINE-5192, High / Medium / Unknown).

**Quests in a save.** A save holds no map Inn offer and no quest entry in any state (Medium: virtual calls in the serializers).
What a quest already changed in the Player, a unit or a pack stays (Medium). What a LOAD does to the entries of the running
program is Unknown (R2-ENGINE-5193, High / Medium / Unknown). The campaign town inn keeps its state in the saved Scenario.dll bank
(R2-SESSION-031, R2-SESSION-158).

**Druid inn and keepers** (R2-ENGINE-5194, High / Medium).

- Entry requests `Din1` and loops `Dforest2`. The other sounds of the page need application +0x5d8 = 2. Series a1 requests `Ddruid4` and, at cursor 30, `Ddruid41`; series a2 requests
  `Ddruid3`. The water requests one of `DWater1..4` when its cursor is 0.
- Every keeper steps after at least 100 ms and starts an idle episode past a threshold of
  5000 + 1000 x (rand % 5) ms, drawn again at each step.
- A paid buy and a credited sale start an answer in all three towns. A refused buy and a changed category do so in town 1 only.
- At counter 1 the keepers request `Povorot1` (town 1, idle episode only), `Kman4` (Kaarg) and `Ddruid5` or `Ddruid6` (Druid).

**Area cells.** Fire Ball sends one effect that lives 22 client updates, Acid Stream one of 18 per cell. The walls, Poison Cloud,
Light and Darkness send a start and a stop and no life (R2-ENGINE-5195, High / Medium).

**Goods.** A shield has type byte 1 and ID kind 2 (R2-ENGINE-5196, High). An armour with one effect of size 70 costs 8750 more
than the plain one, not 8749 (R2-ENGINE-5197, High / Medium). MagicItems rows 1..5 are books, 6..34 scrolls, 35..63 super
scrolls and 64..76 potions in EN and RU; a shop book takes the row its literal name equals, so its ID is 0x0e00 + row, and its
spell is an effect (R2-ENGINE-5199, High / Medium).

**Shop without a record.** On a map with Session +0x74 set, a Shop without a type-11b entry of its id reads an unset record, so
its stock is undefined. No installed map has one (R2-ENGINE-5198, High / Medium / Unknown).

## Second-game client set 1

**Portrait.** The 88 x 108 portrait shows a 72 x 92 cut from (36, 140) of a 160 x 240 drawing, placed at (8, 7). Types 0x40..0x66
with a table pair use a 72 x 96 cut at that pair. A fallback face is number - 80 with no byte limit. No person placed on a campaign
map carries number 97, so 97 always shows the fallback there (R2-ENGINE-5257, High / Medium).

**Which speaker.** The lookup takes the first client unit whose number matches, in the bucket order of the entity key. It prefers
neither the hero nor a living unit (R2-ENGINE-5254, High / Medium). Numbers are not unique (R2-ENGINE-5258, High / Medium).

**Music after a LOAD.** A LOAD inside the same town plays the running track on with no position store; from a menu or another town the track
starts at 0 (R2-ENGINE-5255, High / Medium).

**Hover.** For a town or map unit the shared hint box shows no unit name (Medium); the side panel draws its sheet (R2-ENGINE-5259, High / Medium). In the panel's picture state it draws the unit's picture instead (R2-ENGINE-5259).

**EnterInn gate (RU).** The caller compares the application mode word +0x63c with 2, the campaign. When it differs, the caller skips
EnterInn, the list of returned offers, variable 0x300, the town person producer that gets that list and one client dispatch, and sends a
record whose byte +9 is 0x38 (R2-ENGINE-5403, High).

## Card grade, sell guard and mission strip (additions)


A map-placed creature's owner is a registered Player, whose key is at least 1 while one of 1..31 is free, so the card is not complete through owner key 0. Its grade is 0
with 0 or 1 credited kills and 1 with 2 or 3 (R2-ENGINE-5500, High / Medium; amends R2-ENGINE-1269).

The sell button recomputes the total and sends nothing when it is 0; a negative total would pass, and whether installed goods give one is Unknown. The server adds the payout to the purse
without comparing the sum with 0 (R2-ENGINE-5507, High).

A release over the mission strip takes the cell from x only: index = (x - 32 - m) / 80 + first shown cell, m = ((width - 240) mod 80) / 2. For y of 0
or more the first shown cell answers left of the strip, and the last shown cell right of it when it holds an item. Both ends give -1 for y below 0, and so
does a cell past the end of the list: the item is then appended, or goes before a last gold entry (R2-ENGINE-5508, High).

**Runs of the original (EN).** Inn: one click selects a hire seat, a double click runs Hire; an accepted hire gets the red word on the seat and button 0 changes to Fire (R2-ENGINE-5071). The hired person and the mission unit have the same five numbers (R2-ENGINE-5076). In three presses, one full round, the next-hero button went through the party and did not show the hired person (R2-ENGINE-5169). The hero panel swaps on Tab and in the rectangle x 608..639, y 238..273 at 640x480 (R2-ENGINE-5073; bounds measured to 2 to 6 pixels).
Shop: each buy enters the strip at the bag index +0x1c, here third, in front of the earlier buys (R2-ENGINE-5524, High / Medium: that the index and not a sort gives the place is Medium).
Square and map: the Kaarg gate requested one sound on entering and one on leaving; the shut gate of town 1 requested none (R2-ENGINE-5191). Escape during a travel skips it and opens no menu (R2-ENGINE-5162).

The Drop Gold window reads its text as a decimal number with fraction and exponent, clamps it to 0..purse and drops the fraction; what a text without a digit gives is Unknown (R2-ENGINE-5550, High / Unknown).
A gold drag starts at a purse of 0 or below too, with 0 or the negative sum in the hand; the amount window opens only on a double click (Medium) with a purse above 0, never by Shift (R2-ENGINE-5557).
Variable 0x301, which the gate of town 1 needs, has one store of 1, the inn talk of topic 10; in play that is the stage-10 speaker in that town (Medium) (R2-ENGINE-5558).
The click on the gate of town 1 asks for variable 0x301 only: 0 opens the dialogue `plagatguard`, else it leaves for the global map; no places are counted (R2-ENGINE-5738, High, amending R2-ENGINE-5558).
Town 1 square: the pointer requests a sound at the shop, the inn, the gate and the menu, not at the school or the four figures; the first hover of a visit off a shut gate requests Guard2, wherever it is (R2-ENGINE-5739, High).
Town square with the pointer at rest: the paint makes the first hover call once more than 67 ms have passed since the last one (R2-ENGINE-5752, High).
Shop shelf: a whole item taken leaves an empty record at its index and an empty cell; later items stay. The hero row and the deal table close the gap (R2-ENGINE-5740, High).
The mission strip shows the pack of the one selected unit with the human bit (types 0x20..0x3f); otherwise it draws main.txt row 0x33. Hires 1..7 have other types and get the text, and the hero panel does not serve them (R2-ENGINE-5754, High / Medium, amending R2-ENGINE-5671, partially retracted: hired men have other classes).
Every well that is not full gains one charge per 960 session ticks, in sight or not (R2-ENGINE-5556, amending R2-ENGINE-1817).
On a networked map the death call of a hero sends the sack, if one is made, and then the health; the two lines normally come with that health record (Medium). The return waits for Space, and the sack stays until a pickup (Medium) (R2-ENGINE-5559, High / Medium, amending R2-ENGINE-5075).
That gold rule is the mission strip's. In the hero row of the shop a press stores the cell, motion takes 1 gold, with Shift all, at any purse, and no amount window opens; a double click takes 1 and puts it back. Let go, the gold returns to the row and raises the client's own purse number by the held sum (Medium: no run). The item the strips refuse is Quest Treasure, not money. The inn has no strip (R2-ENGINE-5586, High / Medium, amending R2-ENGINE-5557 and R2-ENGINE-5012).
In the shop's hero row a double click (Medium) gives a potion to the same use routine as in a mission; whether an effect that lasts for ticks runs on in a town was not read (Medium). A scroll goes back to the row and leaves the view in the cast mode with no aiming pointer; the step to the next person ends the mode but leaves both persons selected, so the hero panel refuses items (Medium: no run). A book is used up only by a mage without the spell. The RU place routine has one more test, for a game joined through its connect window (R2-ENGINE-5672, High / Medium, amending R2-ENGINE-5012). The mission strip and the mission's hero panel follow the same item rules (R2-ENGINE-5670, R2-ENGINE-5671, partially retracted: hired men have other classes).

The click pickup order carries the first shown cell of the hero's strip; the server stores it as the bag's insert index +0x1c and inserts picked-up items there, while equal stackables merge (R2-ENGINE-5705, High / Medium, amending R2-ENGINE-2977 and R2-ENGINE-5524).

- Second game: the death call of `allods2.exe` makes a hero's sack before it reads a mode, in single player as on a network, without gold. The RU server keeps the worn items in game types 1 to 3; the bag falls in 1 and 2 and stays in 3 (R2-ENGINE-5768, High / Medium, amending R2-ENGINE-5075, R2-ENGINE-1864).
- Second game: a cell refuses a sack when bit 0 of plane two is set: blocking building cells, statics, impassable tiles and water, the map's border and a Wall of Earth (Medium: no other setter was found); a unit does not refuse it (R2-ENGINE-5769, High / Medium, amending R2-ENGINE-2910).
- Second game: no durability was found in items (Medium: byte +0x47 has no known use, copied pointers and worn armour were not followed): no field read is lowered in a fight or by a death (R2-ENGINE-5770, High / Medium, amending R2-ENGINE-5075, R2-ENGINE-2340, R2-ENGINE-1867).
- Second game: a network hero whose body was raised by a spell can still return (Medium: his object is never reused): the raise builds another unit and leaves the hero's health at -10001 (R2-ENGINE-5771, High / Medium).
- Second game: no step of a LOAD was found to write the inn's offer counter after the constructor's 0 (Medium) (R2-ENGINE-5772, High / Medium, amending R2-ENGINE-5676).
- Second game: item casts and creature casts reach the client through record 0x86 and its caster arm, but for a fighter who casts from his held weapon, row 11, class word 0 and, for a spell that does not fly, a caster without a data row (R2-ENGINE-5775, High / Medium, amending R2-ENGINE-2807, R2-ENGINE-929).
- Second game: the damage of every area spell with damage (Fire Ball, Wall of Fire, Blizzard, Acid Stream) reaches the blow resolver and its hook with the caster; the area routine then calls the hook a second time (R2-ENGINE-5777, High / Medium, amending R2-ENGINE-2534).
- Second game: a message without a part 1 for the hero opens with "Nothing to say"; Ok goes on to part 2 when there is one (R2-ENGINE-5833, High / Medium, amending R2-ENGINE-2759).
- Second game: the four picture lists of the square's lizard and the draw among them (R2-ENGINE-5834, High, amending R2-ENGINE-256).
- Second game: the item under the pointer on the inn's left portrait is found by a pixel map of slot numbers, not by rectangles (R2-ENGINE-5835, High / Medium, amending R2-ENGINE-5070).
- Second game: the Druids' shop centre has five rectangles and lights the fourth shelf by another picture at the same place (R2-ENGINE-5836, High, amending R2-ENGINE-259).
- Second game (EN): after a conversation the inn is repainted and its page's enter is not called, so the seats stay until the next entry; Medium: repaint callees not listed (R2-ENGINE-5838, High / Medium, amending R2-ENGINE-967).
- Second game: the map's quest panel draws `subobj.256`: an empty box, a check, a cross for states 0, 1, 2, depiction Medium (R2-ENGINE-5839, High / Medium, amending R2-ENGINE-4523).
- Second game: a duration of n + 0.25 s prints n.3 and n + 0.75 s prints n.8 (R2-ENGINE-5842, High, amending R2-ENGINE-5314).

- Second game: after a victory the kept party members hold 0 in +0x50, a companion newly made in a town 12, and only a hero who has entered no mission 11 (that no read routine stores 11 in a kept member after a victory is Medium); the next mission's placement stores 12 in all; the stamp +0x138 is kept while the session clock starts at 0 (R2-ENGINE-5854, High / Medium, amending R2-ENGINE-5082 [+0x50 of a companion partially retracted]).
- Second game: a shop enchant whose later pick repeats an effect tag of the item replaces that effect's value; nothing is added and no second entry is made (R2-ENGINE-5856, High, amending R2-ENGINE-711, R2-ENGINE-5020).
- Second game: no installed map holds an Inn whose owner word is 0 (EN 50, RU 132 Inns, owners 2 to 15); the loader would build one, if no Player has the number 0 (not read), with a null owner and a warning text (R2-ENGINE-5864, High, amending R2-ENGINE-4533).
- Second game: a creature's physical damage stays coded in unit bytes +0xb4 (base) and +0xb5 (spread). The resolver decodes it at each blow into locals: with bit 7 of the base set, base = (low 7 bits) x 15 and spread x 15. A kind-3 row of 128 or more is decoded too. No other server decoder was found (Medium) (R2-ENGINE-5880, High / Medium, amending R2-ENGINE-483).
- Second game: a creature's weapon of attack type below 10 from its Units row is added once, at the end of the template loader, as raw bytes modulo 256 onto the coded pair, and the sum is not coded again: each weapon point counts 15 for a coded pair. A_Skeleton.5 with its bow strikes 300 to 600 before armour, not 195 to 390 (R2-ENGINE-5881, High, amending R2-ASSET-343). Files the original wrote hold such sums (R2-ENGINE-5881).
- Second game: Units row F_Skeleton.5 has minimum 262 and maximum 197. Its spread wraps in one byte, the pair is 145, 252, and he strikes 255 to 4035 before armour (R2-ASSET-343, High; the sheet's 255-4035: Medium).
- Second game: the server sends a creature's damage only to its owner, as two bytes: the coded pair plus the second and elemental parts. For another player's creature the panel decodes the client's own copy of the row pair, without the weapon: A_Skeleton.5 reads 195 to 390 (other senders: Medium) (R2-ENGINE-5887, High / Medium, amending R2-ENGINE-1607, R2-ASSET-343).
- Second game (EN): eleven text tables in `World\Data\` are read only when data.bin is neither loose there nor in world.res; all eleven must exist, then a loose Data.bin is written. The .reg route has no direct caller or stored address (Medium) (R2-ASSET-495, High / Medium, amending R2-ENGINE-4731).

## Second-game menu controls and shop refusals (additions)

- ROM2 (EN = RU) list keys: Up and Down move the choice by one row and scroll by one at an edge; Page Up and Page Down go to the first or last visible row, then a page on; no wrap. Page Up near the top leaves no row chosen (R2-ENGINE-5960, High / Medium).
- ROM2 (EN = RU) list mouse: a press takes the row under the pointer, below the last entry the last row; the view stays. Press sends 0x46e, release 0x473, double click 0x444. With the button down the choice follows the pointer (R2-ENGINE-5961, High / Medium).
- ROM2 (EN = RU) scroll bar: arrows move the choice one row, the track a page, the thumb drags. A still held button repeats after more than 150 ms, then after more than 66 ms. A drag ends over a bar's width outside (R2-ENGINE-5962, High).
- ROM2 (EN = RU) slider: the page gets every value of a drag (0x46e) and 0x474 at the release. Arrows and the Left and Right keys step by range/16, at least 1. The three sound volumes change at once, game speed only on Ok (R2-ENGINE-5963, High / Medium).
- ROM2 text field (EN; RU also drops ~): a typed character or Delete removes the selected text first, Backspace takes only the character left of the caret. The caret turns over after more than 500 ms; press, motion or key restarts the time (R2-ENGINE-5964, High / Medium).
- Second game: a drag in a text field that passes back over its start does not keep the start as the fixed end; it keeps the last pointer position before the pointer reached or passed the start (R2-ENGINE-5964, High).
- ROM2 check box: Space toggles, arrows only move an undrawn mark. Radio group: Up and Down change the choice itself; both stop at the ends. A press counts anywhere in the row. EN reports no 0x46e for a radio arrow, RU does (R2-ENGINE-5965, High / Medium).
- ROM2 (EN = RU) menu focus: moving the pointer over a list, field, box, radio group, slider or button gives it the focus; a scroll bar never takes it, a drop-down only by a press. Tab skips disabled controls, not hidden ones (R2-ENGINE-5966, High).
- ROM2 (EN = RU) drop-downs: only the serial-link page has them, five. The button or Down opens; a release in the list or Enter takes a row; a press outside closes without taking and also presses what lies there (Medium: read, not run) (R2-ENGINE-5967, High / Medium).
- ROM2 (EN = RU) open tips panel: it keeps only its button and box. In a mission and on the square a press beside them acts on what lies beneath. A held item let go over it is dropped through, on the map or in the shop (R2-ENGINE-5968, High / Medium).
- ROM2 (EN = RU) diplomacy page: only the first two boxes of a row (word bits 1 and 2) exclude each other; setting one clears the other at once on the page. Boxes three and four are free. Ok stores all four, none set stores zeros (R2-ENGINE-5969, High).
- ROM2 (EN = RU) diplomacy page with more players than rows: a scroll bar appears, boxes move with the names, rows outside are hidden. A hidden box still answers: a press just under the last row (Medium: font height), or Space, can change it (R2-ENGINE-5970, High / Medium).
- ROM2 (EN, RU) server, shop request with no shop found or by a hero who is no customer: buy, sell and shelf moves change nothing and get no answer. An item moved from pack or body to the table is lost: unlinked first, then not inserted (R2-ENGINE-5971, High / Medium).
- ROM2 (EN) item record bit 0x40 means "just picked up": the client posts a "Picked up" line for it, with the count for a stack, and clears it. Items from a sack and quest rewards set it; place and look do not change (Medium: sweep) (R2-ENGINE-5972, High / Medium).
- ROM2 (EN) never makes an item from a person's own value (Medium: call-site search): L2.22176 has no direct call and no call of its slot on a person was found. It would draw a price from value/10 (0 for a value up to 1000) to the value (R2-ENGINE-5973, High / Medium).
- ROM2 (EN) turns no price into an effect value by L2.22177 in play (Medium: call-site search): its one caller L2.22178 has none. Its formula is logarithmic, full by 10000 x weight; a cast spell gets price x 10 / spell cost, at most 100 (R2-ENGINE-5974, High / Medium).
- The hop from the item-move message to the shop's table is read in listings (R2-ENGINE-404, amended by R2-ENGINE-5971).
- Sound Options: the box has three volume sliders and no Cancel (R2-ENGINE-572, amended by R2-ENGINE-5963).
- The shop lookup without the static shop searches by the unit's cell: the first building at most 2 cells from (x - 1, y - 1), if it is a Shop (R2-ENGINE-472, amended by R2-ENGINE-5971).

## Shop, square and inn rooms (additions, set 5)

- ROM2 (EN; RU equal but for offsets) a shortened strip shows its last full view at once, no empty cell after the last item while the list fills it (Medium that no path skips the clamp). Place is per unit; a new shelf category starts at 0. (R2-ENGINE-6080, High / Medium)
- ROM2 (EN; RU equal but for offsets) shop: a press or a held button moves the shelf by two cells and the hero's row by one; Page Up and Page Down move only the shelf, by six. Near an end the step moves what is left. (R2-ENGINE-6081, High / Medium)
- ROM2 (EN; RU equal but for offsets) a shop scroll arrow is drawn only when its side can still scroll. Its second picture shows under the pointer, whatever the button does. A list that fits its strip has no arrow. (R2-ENGINE-6082, High)
- ROM2 (EN; RU equal but for offsets) shop captions: rows 0x38 and 0x39 over the shelf's arrows, 0x36 and 0x37 over the row's, 0x3c, 0x3a and 0x3b over empty cells of shelf, row and deal table; same in three towns, also where nothing scrolls. (R2-ENGINE-6083, High)
- ROM2 (EN; RU equal but for offsets) shop strips: putting on the deal table requests Put_On, lifting from it Put_Off, every scroll input Scroll, even at the end; lifting from shelf or row, or putting there, none; a refused drop nofit. (R2-ENGINE-6084, High / Medium; amends R2-ENGINE-5165)
- ROM2 (EN; RU equal but for offsets) shop drag: over hero's row and hero panel a shop item gets the cantput pointer, over the shelf an own item does. A release on keeper or buttons, or outside, returns the item to its source and index. (R2-ENGINE-6085, High / Medium)
- ROM2 (EN; RU equal but for offsets) the 1,024 random pairs of a strip place the magenta sparkle on items with flag 0x20: up to seven dots per cell, one pair further for each two steps. They are drawn once per strip object. (R2-ENGINE-6086, High; amends R2-ENGINE-714, R2-ENGINE-2673)
- ROM2 (EN; RU equal but for offsets) the strip routine that takes a unit by item code uses the first stack with the code and leaves no empty stack; no call of it was found (Medium). Quick keys search the pack by the key's binding instead. (R2-ENGINE-6087, High / Medium)
- ROM2 shop: previous and next hero wrap at both ends; purse, category, shelf, table stay; the row shows that hero's pack. EN Undo and Exit move own goods to the shown hero's row on the client (the final holder is the shown hero on successful delivery, Medium, R2-ENGINE-6088); RU jumps over that loop. (R2-ENGINE-6088, High / Medium; amends R2-ENGINE-249)
- ROM2 (EN = RU; the release differs in offsets) shop buttons: only Undo and Exit sound on the press, in every town the same two files. Each has two dead corners 20 pixels high beside its narrow part. A release elsewhere does nothing. (R2-ENGINE-6089, High)
- ROM2 (EN, RU) shop sounds are fixed by town; chance picks Druids' and Kaarg's ambient files and the Druids' idle move (Ddruid5 or 6). There and in Kaarg a buy or sale also sounds the keeper. Town 1 never requests step2, breath (Medium). (R2-ENGINE-6090, High / Medium)
- ROM2 (EN; RU equal under the mask) town square: captions are off while the square's word +0x204 is 0. The three entries set it to 1 near their end; the constructor and the leave clear it. School row 0xea has one more text line in RU. (R2-ENGINE-6091, High; amends R2-ENGINE-241)
- ROM2 (EN = RU) town 1 square: the two back-and-forth counters +0x1cc and +0x1d4 move nothing. Each routine runs once, from the loader, and no painter reads the counters; the fighter and mage sprites are loaded and never drawn. (R2-ENGINE-6092, High / Medium; amends R2-ENGINE-240)
- ROM2 (EN = RU) inn: the two routines that step the shown person have no call and no stored address, so nothing reaches them (Medium). The person is chosen by a click on a seat; neither path touches the centre picture. (R2-ENGINE-6093, High / Medium)
- ROM2 (EN = RU) the 1,024-double table is a bell curve, 1/exp(x^2) for x from -1.6 to 1.6, in the generator of the shop stock. The only search in it serves a fill routine without a caller, so no goods are chosen by it (Medium). (R2-ENGINE-6094, High / Medium)
- Second game: the braces of a Units weapon text hold only castSpell, in 46 rows; the effect apply skips that tag and these weapons have pair 0, so the creature's damage pair stays that of its row (R2-ENGINE-6173, High, amending R2-ENGINE-5881).

- Second game: the name field of the multiplayer character list is in font4, x 216 to 422 of the page, 20 high. In EN no routine tests the length: first part, bar and name of 32 bytes or more write over the flags of the character file, of 36 over the class too, of 40 over a saved pointer (the end of the program: Medium); RU cuts the typed name to 11 characters (R2-ENGINE-6140, High / Medium, amending R2-ENGINE-5860, R2-ENGINE-3932).
- Second game: the fourth picture list of the Druids' lizard has 47 entries: 2 to 7, 8 thirteen times, 9 to 18, 19 ten times, 20 to 27 (R2-ENGINE-6153, High, amending R2-ENGINE-5834).
- Second game: in a run of the EN original one Stone Curse cast from the book at a creature out of range is order 0x0d: he walks until the target is within range and then casts, with order 0xc again (R2-ENGINE-5933, High / Medium).
- Second game: an event text that comes while a Shop or Inn page is open is drawn at once above the darkened page and takes mouse and keys; its close gives both back to the page. Further texts wait until the page is left (R2-ENGINE-6261, High / Medium, amending R2-ENGINE-5138).
- Second game: a tips panel sent by a town dialogue goes into the mission view, which stays the first child of the root but is not drawn while the town or a room is open; it would appear on the next map (Medium) (R2-ENGINE-6265, High / Medium, amending R2-ENGINE-309).
- Second game: menu lists mark the chosen row with a dark bar (6/16 of each channel) whether or not the list has the focus; its text is gold only with the focus, except for rows of the server and map lists that fail a test of the list; the map list also marks one row by a picture (R2-ENGINE-5862). With no row chosen there is no bar. The two coloured lists of the map choice view keep one ink per row; the diplomacy list has no bar. A radio group marks by its button picture (R2-ENGINE-6408, High / Medium, amending R2-ENGINE-5960).
- Second game: the counter of the town 1 keeper's pictures outlives a visit: leaving while he turns and getting an answer at once in the next visit makes the counter pass its end, and the paint reads outside the answer's array, through an empty pointer from 12 to 23 (the end of the program: Medium). A Yes that comes during a No goes on from the picture reached, then the No plays whole (R2-ENGINE-6412, High / Medium, amending R2-ENGINE-269).
- Second game: in a shop the open spell book takes the place of the deal table; the goods stay on it, a double click still adds to it, and Buy and Sell work with it covered. An item let go over the book goes back. Leaving the shop closes the book first (R2-ENGINE-6413, High / Medium).
- Second game: on a drop an item joins the first equal stack of the strip, else it stands before the item under the pointer; past the end it stands before the money. On the deal table own goods and shop goods never join, goods of two shelves do; an item with flag 0x20 never joins. A full table with no equal stack refuses the drop (R2-ENGINE-6419, High / Medium).

- Second game: cell event 23: a flier tries once at each arrival at the cell's centre and stores no word. A ground unit tries at the centre and once more from command +0xb0; the word is then 0, moved or not. A SAVE between entry and centre keeps the word and LOAD brings it back (R2-ENGINE-6291, High / Medium, amending R2-ENGINE-3834).
- Second game: the stale word that the sort of a death list of books and potions compares was last in reach of the last enchant or weapon copy or, with neither, of the effect text of the last potion made (Medium: reach by a linear count over the text, abort branches left out). In EN the potion parser can store a local address there. The final word and item remain Unknown (R2-ENGINE-6294, High / Medium / Unknown, amending R2-ENGINE-5019).
- Second game: the page of a Shop on a map asks for the player's own hero, whichever unit came; the server answers only when a Shop is at the hero's cell. The message of a second unit is dropped while the page is open. The page changes the selection (EN, R2-ENGINE-6442) (R2-ENGINE-6296 [the kept selection partially retracted], High / Medium).
- Second game: a party member whom a script took off the map returns to town with the rest and keeps bit 0x08 of byte +0x4c in the town save. In EN, the victory and next placement paths leave it set. Roster lookup accepts the bit after redeployment (Medium given successful placement) (R2-ENGINE-6297, High / Medium, amending R2-ENGINE-1920).

- Second game (EN = RU) text tables: a short row leaves 0, an empty cell -1 (Shapes, Materials: 0 for both), extra columns and members drop. Keywords count in small letters only. A row over 2,560 bytes overruns (Medium) (R2-ASSET-554, High / Medium, amending R2-ASSET-495).
- Second game (EN; RU in part) Inn quests: the ID joins Inn, player and kind, so no two open quests share it (EN). Kill and escort events skip the ID: if one player's quests of two Inns name one target, one death counts in both (EN CROSS2 Inns 60 and 180 can share candidate 196 given skill and draws, Medium) (R2-ENGINE-6380, High / Medium).
- Second game (EN = RU) shop: customers share the stock, each has his own shelf lists and table; no turns. Goods on one's table are out of stock for all at once. A new kind sold is seen by others after re-entry. The shop's end destroys all tables (R2-ENGINE-6381, High / Medium).
- Second game (EN = RU) Inn on the map: the object made for it hears no event. It asks each quest for a check number and acts on 6 to 11 only; 0 and all others pass. Its base class does nothing for any of them (R2-ENGINE-6382, High).
- Second game: the opening of a shop page and each step to another hero deselect all units and select the hero shown; with a pointer order armed, that order is cancelled instead and the hero is added. Closing stores nothing, so the hero shown last stays selected (Medium) (EN) (R2-ENGINE-6442, High / Medium, amending R2-ENGINE-6296 [the kept selection partially retracted]).
- Second game: with no Shop at the hero's cell the server sends no answer: shelves and deal table stay empty, Buy and Sell have no effect, and an item of the pack laid on the table is taken out of the server's pack and kept nowhere. With the hero fallen and another unit in the Shop the opening reads through an empty list (the end of the program: Medium) (EN) (R2-ENGINE-6443, High / Medium, amending R2-ENGINE-6296 [the kept selection partially retracted]).
- Second game: the right button does nothing on the Inn, the shop buttons, texts, main menu and documents page (Medium where controls overlap). On the pack and goods strips press and release are swallowed. Released on the order panel it sends 0x405 (cancels an armed pointer order, else deselects all), on the hero panel only while application +0x404 is 1. On the spell book press and release drop the picked spell (EN; RU bodies compared) (R2-ENGINE-6491, High / Medium).
- Second game: the pictures of the Inn's and the shops' panels, arrows, buttons and keeper are read at each visit and freed at the close. While a shop is open the ground of its page is filled black from y 388 down, before the controls are painted (what stays visible of it: Medium) (EN; RU bodies compared) (R2-ENGINE-6497, High / Medium).
- Second game: a page has routines that hand out and take in the values of all its controls, in the order of adding and with 4 bytes for a list, a text, a box or a radio group and 0 for controls without a value; a scroll bar or slider hands out 8 bytes and counts 0. No call of them was found (Medium); the pages read ask one control at a time. A text field copies its whole text without a limit (EN; RU bodies equal) (R2-ENGINE-6498, High / Medium).
- Second game: arrow keys move the focus along links that a page sets between its controls: save, load, options, sound panel, network list, serial link, connect window, map choice and the text box have them; no other page calls the link routines (direct stores into the fields were not searched). A link sets its way back, and a later link can replace it: on the save page Up leads from button 4 to the list, Down from the list to button 5 (Medium: the numbers) (EN) (R2-ENGINE-6499, High / Medium).
- Second game: Game Options, Drop Gold and the name window take their values at Ok only. In the sound window volumes act at once, the box Acknowledgments only at Ok, and Escape drops its change (EN) (R2-ENGINE-6472, High / Medium, amending R2-ENGINE-340).

- Second game: 16 second makers of pages and controls have no way in; they would give the same page at an empty place. A box with the title "Static text" is never made (Medium) (R2-ENGINE-6613, High / Medium).
- Second game: in the 23 ends read, closing gives memory, pictures and sounds back and stores no setting (Medium); the music object's end also stops the music (R2-ENGINE-6614, High / Medium).
- Second game: of the 57 page and control tables L2.05507 to L2.01935 none answers a key's release or a right double click; among them right press and release act on the map and the global map only (EN) (R2-ENGINE-6615, High).
- Second game: the client keeps 0x24 bytes for a carried item with its own copy of the effects, at most 255 bytes; a part split off a stack is a full copy (R2-ENGINE-6618, High, amending R2-ENGINE-375).

- Second game: five sounds of `sfx.res` hold no sample in EN and RU: the Druids' `Din1`, `Din2`, `Ddruid5`, `Ddruid6` and `dout`. The greeting of the Druids' Inn and shop and the shop's keeper are silent there (Medium as heard); Kaarg's `Kin2` is missing (R2-ASSET-584, High / Medium).
- Second game: the main menu reads its 27 pictures anew at each opening and frees them at the close. The picture at (480,360) has one frame, so it stands still. A second, larger set of button rectangles is used by nothing (Medium) (R2-ENGINE-6550, High / Medium).
- Second game: the spell book keeps its picked spell into the next mission and the next game of the same run; the right button clears it and a LOAD sets the saved one. The pack strip's first cell is kept per unit; the documents page opens at its first page (R2-ENGINE-6553, High / Medium).
- Second game: the arrow of a drop-down has two pictures, plain and pointed at, none for held or open. Its line is 24 high, the arrow 20 by 20, the list hangs below at full width. The page picks each list's row from a stored setting; an unknown speed gives the first row (R2-ENGINE-6554, High / Medium).
- Second game: a second game in the same run finds the rule tables and the server settings of the first, and after a LOAD may find old quest entries of the server (Medium). The world's lists are emptied at the end of a session; the loading of a new map deletes all quest entries (R2-ENGINE-6558, High / Medium).
- Second game: seven client routines have no caller in EN (Medium; RU bodies equal): a box with a free text, a colour rule that rounds instead of cutting, the removal of an aimed scroll from the pack at the client, and four helpers. None holds a text, picture or sound that a player misses (R2-ENGINE-6560, High / Medium).

- Second game: each of 54 delete steps of pages, controls and lists runs an end of its own class; no class found has a list, text or picture of its own and only the general end (Medium) (EN) (R2-ENGINE-6678, High / Medium).

- Second game: in the text tables of the rules a row is numbered by its place among the lines not passed over; Materials and Shapes have room for 16 and 7 rows and a longer file runs past it; the column titles are saved in data.bin, and only those of Humans are used afterwards (R2-ASSET-620, High / Medium).
- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
- Second game: the parts of a shop answer a number: 2 the hero's row, 4 the deal table, 5 to 8 the shelves, 100 the keeper, 101 the buttons; the order that moves an item carries the numbers of both places and is not sent when an item is put back on the shelf it came from; 100 and 101 move no goods; when the pointer comes to the keeper the lit button is taken back (R2-ENGINE-6734, High / Medium).
- Second game: the objectives window makes its rows and marks once, when it opens; a change that comes while it is open, possible in a network game, is not shown until it is opened again (Medium), while the quest list on the map reads the quests at each paint (R2-ENGINE-6735, High / Medium).
- Second game EN shop: each opening starts anew: shelves refilled, deal table empty, first shelf chosen, first cell 0, no lit button. The hero row opens at the first member's place, not always the shown hero's; the keeper's counter is kept too (R2-ENGINE-6850, High / Medium).
- Second game (EN = RU): a shop always opens with its first shelf, fixed by the program: town 1 Armor, Kaarg Armors, the Druids Armors and weapons. Neither the last visit nor the goods decide (R2-ENGINE-6850, High).
- Second game EN first Inn: each visit starts lists, chosen person, buttons, candle and cauldron anew. The keeper's running gesture is kept and restarts from its first picture without the starting sound (as seen: Medium) (R2-ENGINE-6851, High / Medium).
- Second game EN town squares: nothing of an episode survives leaving. Each entry clears all running marks, sets every episode to rest and draws new waiting times; a cut episode neither goes on nor sounds again. Only town 1 starts one at once (R2-ENGINE-6852, High / Medium).
- Second game EN dialogue figure: made anew on each page whose header has npc=. A page without npc= leaves the figure of the page before. The place for it is made only when the first page has npc=; a later npc= without it is a fault (Medium) (R2-ENGINE-6862, High / Medium).

- Second game EN: the main window's close routine writes the Hall of Fame and the settings, ends the server and stops the music; the end of the window object after it only frees windows, texts and lists (Medium: ends in slots unfollowed) (R2-ENGINE-6822, High / Medium, amending R2-ENGINE-6471).
- Second game EN: nine second makers of inn parts and picture records have no way in (Medium: computed calls). Those of the inn set no rectangle, and those of its four parts no page either; the picture ones leave fields unset (R2-ENGINE-6828, High / Medium).
- Second game (EN = RU) inn: the ends of page and parts run as the program closes, free pictures, sounds, offers and rewards and send nothing (Medium: child ends unread). The one key answered is Escape. The character panel takes no left press (R2-ENGINE-6829, High / Medium).

- Second game EN shop: a sold-out piece reaches every customer's screen as an entry of number 0: its place shows bare ground, no picture, price or text, and nothing can be taken there. One with effects may move to another place (Medium) (R2-ENGINE-6941, High / Medium).
- Second game EN hero row of shop and inn: people stand in the walk order of the client's table: of the numbers 1 to 15 the last put in is first. The fallen are left out, the petrified are not. The second list, of hires, is used by nothing (Medium) (R2-ENGINE-6979, High / Medium).
- Second game EN diplomacy page left open: a player who comes or goes, or new relations from the server, make the list anew. Boxes changed and not yet confirmed are lost, the list goes back to its first row, and the row of the one who left is gone (R2-ENGINE-6981, High, amending R2-ENGINE-4489).
- Second game EN "Create or Join Game": over modem or serial line a small box, "Dialing now. Please wait..." or "Connecting...", with Cancel; no game: "Game not started."; one found is joined unasked. Else the page, empty until games are found (R2-ENGINE-6982, High).
- Second game EN server page: the table shows 16 players and nothing scrolls it (Medium). Every key but Enter goes to the typed line, so Escape and Tab do not act. Enter sends even an empty line to all; an unknown # order is dropped without a word (R2-ENGINE-6983, High / Medium).

- Second game (EN): a full deal table takes an item only beside one of the same item word and source without flag 0x20; effects and price are not compared. A worn item is refused beside the hero's own equal one (in play: Medium) (R2-ENGINE-7006, High / Medium).
- Second game (EN = RU) shop page: ground, shelf, heroes' row, deal table, keeper, buttons, painted so. Arrows come after the goods and beside them. Only the buttons lie over another part: 16 columns of the keeper's (repaints of one part: Medium) (R2-ENGINE-7032, High / Medium).
- Second game (EN = RU) shop: Buy and Sell take a thing out of the table by the thing itself, not by kind or name. The search would pay for a thing it does not find, but both take each thing from the same list they search, so it is always there (R2-ENGINE-7034, High).
- Second game: an empty line sent from the server page adds no row to the chat of a client (R2-ENGINE-6983, High).
- Second game (EN; RU but the client record arm): a turn sends one record with the final heading and the number of steps; the client eases the picture, and a spell keeps the direction reached (R2-ENGINE-7151, R2-ENGINE-929, High).
- Second game: the generator's detail page shows the `default` pointer on opening and after its first painting (R2-ENGINE-289, High).

- ROM2 EN diplomacy constructs an empty 20-byte row container. Each entry takes four bytes. (R2-ENGINE-6981)

- ROM2 EN connection kinds 0 and 1 center a 296 × 168 box after rounding down a 380 × 196 request. (R2-ENGINE-6982)

- ROM2 EN server window helpers target the handle at +0x1c. Message 0xb1 takes two unsigned halves of one argument. (R2-ENGINE-6983)

- ROM2 EN shop and inn hero insertion passes the previous count as the slot and returns that index. (R2-ENGINE-6979)

- ROM2 EN shop row arrows test the opposite picture pointer on the same side before drawing. The shelf hover paths test their own picture. (R2-ENGINE-6082)

- ROM2 EN the eight individual strings and the eight text tables have separate end callbacks. The table end guards each call with its own bit. (R2-ENGINE-6558)

- ROM2 EN item generator comparator orders signed prices at +0x1c ascending and returns zero on a tie. Use in play remains unconfirmed. (R2-ENGINE-6094)

- ROM2 EN three shop deleting wrappers run the type end before testing flag bit 0 for release of the receiver. (R2-ENGINE-6381)

- ROM2 EN wrapper L2.18632 forwards three arguments through +0x6c to the shop path that first searches for the customer. (R2-ENGINE-5971)

EN the gate opens the map without a place count. Skip with +12c zero and clearing the map bit on close do not establish a return without travel. (R2-ENGINE-5738)

EN the +0x6c transfer in L2.01660 belongs to Pointer (R2-ENGINE-2757). Membership of the static shop owner in the saved graph remains Unknown. (R2-SESSION-157, R2-SESSION-187)

EN selector 4 opens no school in the three square handlers. Kaarg uses a dialogue branch (R2-ENGINE-234, R2-ENGINE-241). (R2-SESSION-216)

## State across actions and saves

- EN (Medium) A capped single weapon at 19999999 sells for 10000000. A fixed tag of 30000000 bypasses the cap and pays 15000000. Preview assumes the same client price. A shop shows 19999999 (fixed tag: 30000000) as the stock price and 10000000 (15000000) on the selling side, if the client record holds the same price (Medium). (R2-ENGINE-2336)
- EN (Medium) Interrupted scroll preparation can leave the old spell address in command +0x30 at town serialization if no intervening command rewrites it. (R2-ENGINE-6254)
- EN (High for the body L2.01887, Medium that it is the double click) Normal double click returns the Fire Arrow book to both a fighter and a mage who knows it (R2-ENGINE-5672). Teardown requires reaching item use. (R2-ENGINE-3050, R2-ENGINE-3112, R2-ENGINE-3494, R2-ENGINE-4317, R2-ENGINE-4760)
- EN (Medium) An offer is outside the saved pack. On a persistent server an older file can restore it only if still current. A successful write during absence excludes it (R2-ENGINE-7103, R2-ENGINE-5285). (R2-ENGINE-4105, R2-ENGINE-5077)
- EN (Medium) The potion parser can leave a local address at comparator depth 0x240. Later calls and the thread draw leave the selected item Unknown. Literal Necromancer has no generated item roll. (R2-ENGINE-5019, amended, R2-ENGINE-6294)
- RU (Medium) For the same unmerged piece expect the same key and +0x47 in pack, equipped and reloaded. Made key zero, copied key and initial +0x47 depend on memory (R2-ENGINE-6150). (R2-ENGINE-2437, R2-ENGINE-2458)
- EN (Medium) Training omits the total feeding maximum health and mana. Equipment uses that old total. Character reconstruction sums the trained values before recomputing maxima. (R2-ENGINE-4471)

## Static cases and limits


- EN Load with list focus: after selecting row two and pressing Page Up twice, Enter does nothing, assuming normal key routing. (Medium, R2-ENGINE-5960).

- EN Undo returns owned goods to the newly selected hero on successful delivery. RU clears pending goods during server cancellation and then sends a refresh. (Medium, R2-ENGINE-6088).

- EN cold LOAD shows the fourth Druid category for both 770 values. Ordinary 1 leaves it empty and 2 admits stock if the matching grid was saved and filled. (Medium, R2-SESSION-154).

## Client observations

EN reopens on a fresh shop notice after the screen clears, subject to delivery. Closing alone does not replay the discarded notice. (Medium, R2-ENGINE-6296 partially retracted on selection only)

EN reopens the shown pack at member zero's stored offset, subject to row bounds. Stepping heroes rebinds the offset. (High / Medium, R2-ENGINE-6850)

EN paints zero deal cells through the shop repaint while the spellbook is open, including after a third item is added. (High, R2-ENGINE-6413)

EN statue menu accepts Esc to close and S, L, N, E, R for Save, Load, Sound, Abort and Return respectively on enabled controls. (High, R2-ENGINE-569)

With seat index -1 RU Talk skips conversation. EN reads before the hire array (High); a fault from that value is possible but was not seen (Medium). The preceding word determines the result. (High / Medium / Unknown, R2-ENGINE-1386)

EN shops request Put_On and Put_Off for deal transfers, Scroll even at a limit, nofit for refusal and Out on exit. Output depends on playback. (High / Unknown, R2-ENGINE-6084, R2-ENGINE-6090)

EN Druid keeper contributes no sample on idle, buy or sale. The ordinary buy, sell, nofit and Dotdel cues are separate. Device clicks remain unknown. (High / Unknown, R2-ASSET-584, R2-ASSET-273)

EN campaign missions at 640 by 480 and 1024 by 768 use the same seven controls and centred panel. The town uses five. (High, R2-ASSET-148)

EN requests Kdoor1 once on entering selector 8 and Kdoor2 once on leaving. Both have samples in both editions. Audibility is device dependent. (High / Unknown, R2-ASSET-271)

EN failed Kin1 and Kin2 lookups never reach playback. Neither key exists in either installed sfx.res. Entry can still play Kvox5. (High, R2-ASSET-073)


## ROM2 conditions in play

- EN the draw and residual comparator word are independent missing inputs. For up to eight unkeyed items, positive preserves order and negative rotates left by one. The potion assignment can leave a temporary pointer there. Later draws may overwrite it. (R2-ENGINE-6294, Medium).
- EN and RU Hire toggles an independent flag for kind 1. Seven shipped keys and twenty selection slots do not prove a simultaneous party cap. Other kinds produce rejection text. (R2-ENGINE-971, Medium).
- EN equal client keys rotate a short list left by one. The first two stale server words and server order still depend on the fill history. (R2-ENGINE-799, Medium).
- EN a remote shop exit cannot restore the removed server potion. A later drop uses the current pack index and can miss or select another item. (R2-ENGINE-6443, Medium).
- EN a second New Game can retain nonempty shelf zero. The clear at 522426 belongs to destruction. Entry fills on empty, subject to deals and pending refill. (R2-SESSION-188, Medium).


## Static findings and limits

EN, Medium assuming the static shelf survives and no pending refill. A purchase can affect the next campaign. With category 0 still nonempty, L2.00823 keeps the changed shelf. Emptying category 0 instead triggers a draw of all four categories on normal entry. See R2-SESSION-188.

EN, High for parsing. With both binary sources absent, missing trailing cells stay zero. Shapes lines shorter than 12 or starting with a tab are skipped. Blade in place of blade in weapon column 6 gives 0. Accepted Shapes row eight writes past seven rows. Completion after that write is Unknown because adjacent memory matters. See R2-ASSET-554, R2-ASSET-495.

EN, Medium for the whole transition. At each health from -10 through 0 the update preserves hire availability. A selected eligible hire becomes 2 on ordinary departure and town LOAD keeps it, but the mission actor is detached. An already zero bank entry stays zero. See R2-SESSION-367.

EN, Medium for file lookup and the installed error handler. With no unit for speaker 23 the fallback requests fmage body -57. A failed open reports a fatal load error with the file name and takes the abort path. Exact dialog visibility depends on the handler. See R2-ENGINE-5010.


- Second game: with an open quest of the Inn its page has no offer: About quest opens nothing, sends nothing and makes no direct sound, the first plaque reads `Cancel quest` and the second is empty (EN) (R2-ENGINE-3930, R2-ENGINE-3931, High).
- Second game: a worn weapon or shield cannot be lifted or taken off by a double click while the last step drawn was a blow, a shot or a cast; armour can (R2-ENGINE-5671, High).
- Second game: on the world map the last step sound starts 9 to 40 points before the end of the route; a route of fewer than 18 points has none (R2-ENGINE-5162, High).
- Second game: of two item slots in one action or check the last is used (EN) (R2-ENGINE-1680, High).
- Second game: a group's order is written into the command block of a dying member too, but his order word is set back to 0 at each step and is saved as 0 (R2-ENGINE-1696, High).
- Second game: a press on the shelf that is already open leaves the list where it is; another shelf opens at its first cell (R2-ENGINE-1355, High).
- Second game: the middle panel of an Inn frees its pictures at the close of the page in all three Inns (R2-ENGINE-6497, High, partially retracted: the name of the release at the Druids).
- Second game: in Game Options and Sound Options Enter is Ok, whether a check box, a radio row, a slider or nothing has the focus; only a button in focus takes it first (R2-ENGINE-7515, R2-ENGINE-5965, High).
- Second game: no poison heals with the installed tables, as protection from water is at most 100 (other writers: Medium); a heal gives a fallen man order 0xc (R2-ENGINE-7519, R2-ENGINE-1696, High / Medium).
- Second game: of two building slots in one script action or check the last is kept (R2-ENGINE-1680, High).

- Second game: 19 of the 20 quest things cost -1; such a thing can be laid on the deal table by a drag from the hero's row that crosses no shelf, merchant's picture or command button, or by a double click, counts 0 and alone cannot be sold (EN; RU but the server's message arm) (R2-ENGINE-7541, R2-ENGINE-5507, High).
- Second game (EN = RU): a shop's shelf gets one copy of each admitted book, with quantity 1 (R2-ENGINE-265, R2-ENGINE-5199, High).
- Second game: Credits opened from the main menu close to the Hall of Fame while campaign variable 768 is 120 or more, as after the last mission until New Game, a LOAD or the end of the program; else to the main menu (R2-ENGINE-442, High).
- Second game: a worn thing let go over the pack, in a mission or in a shop, joins the first equal stack, else stands in front of the thing under the pointer; past the end it goes last, before the money (R2-ENGINE-5671, High; R2-ENGINE-5671 partially retracted: hired men have other classes).
- Second game (EN = RU): goods laid on the deal table while the keeper's phrase on goods runs do not cut it; the new phrase is dropped, the sound of laying plays each time (R2-ENGINE-7544, R2-ENGINE-862, High).
- Second game: a slider and a scroll bar have no click of their own; the Close button of the tip window clicks at the press like every button (EN) (R2-ENGINE-5963, R2-ENGINE-3933, High).
- Second game: a click order for a sack that is gone is dropped without a word to any player; the unit gets a new group and goes on with what it did (R2-ENGINE-7566, R2-ENGINE-2977, R2-ENGINE-7007, High).
- Second game: hired men 1 to 7 have class words 15, 5, 100, 102, 101, 23 and 26, so with one of them alone selected the pack stays shut, the figure gives nothing and he lifts no sack (EN) (R2-ENGINE-7567, R2-ENGINE-5671, R2-ENGINE-5754, High; R2-ENGINE-5671 partially retracted: hired men have other classes).
- Second game: in the 25 saves that the original wrote in its own play a fallen member has order 0 and may keep a prepared order (1 or 11) (R2-ENGINE-7519, High).

- Second game: seen in play, a save made between the edge and the centre of an event cell keeps the word +0xb0, and the move goes on after LOAD (EN) (R2-ENGINE-6291, Medium).
- Second game: seen in play, a `first|name` of 34 bytes is written cut to 32 and the character list still opens; one of 39 bytes is written with wrong flags and ends the program at the next opening of the list; one of 43 bytes ends it at Enter (EN) (R2-ENGINE-6140, Medium).
- Second game: an item held in the hand goes back to its cell of the hero's strip as soon as another unit is chosen, so it cannot be put on that unit; the release over the figure does nothing (EN) (R2-ENGINE-5671, Medium; R2-ENGINE-5671 partially retracted: hired men have other classes).
- Second game: seen in play in mission 53, cell (15, 121) moves a ground unit and a flier to (13, 22) without message or change of the view; a unit standing on (13, 22) stops ground units, not a flier (EN) (R2-ENGINE-1778, Medium).
- Second game: seen in play at the Dragon's goods, the stale word that stands for the key of a book or potion is 0 or a positive address, never below 0 (EN) (R2-ENGINE-5019, Medium).
- Second game: an item's key and +0x47 stay the same through SAVE and LOAD; a traded piece may hold a key other than 0 (EN) (R2-ENGINE-2458, High / Medium).
- Second game: 164 of 353 items of the players in 36 saves hold a key other than 0, and several share one (EN) (R2-ENGINE-6150, Medium).
- Second game, seen in play: the Dragon of mission 10, his drop forced by a memory write (as shipped he drops nothing), had lists with no book and no potion in the three read; the stale slot was 0 or above; all four draws gave a costly staff (R2-ENGINE-5019, Medium).
- Second game, seen in play: a death on a closed ground cell leaves no sack; its item and gold are lost (the drop forced by a memory write) (R2-ENGINE-2910, Medium).
- Second game, one run: a hero's experience sum was raised by a memory write far above a mission's gain, with no new skill level. His largest health and mana moved only at the next recompute, an effect laid or ended; the victory, the town and the next mission's entry alone did not move them (R2-ENGINE-2966, Medium).

## Additional branch conditions

ROM2 EN death lists of 2 to 8 reuse one comparator slot. B starts as the first entry of each remaining prefix. A positive comparison replaces B with A. A comparison with B of type 1, 2 or 7 initializes the slot for later comparisons too. An initial B of another type can expose pre-sort residue. When the first entry of the list is of type 1, 2 or 7, the first comparison writes the slot and the input alone fixes the order. When B has another type, A's key is 0 even if A is keyed. A result of 0 or below keeps B. (R2-ENGINE-5019, amended)

In both games an admitted double click checks the client's flags at +8. Bits 1 and 0x10 together arm aiming. Bit 1 alone among those two sends one use by 0x22. With bit 1 clear the panel takes the equipment path, also 0x22. A spell first on a weapon does not by itself enable casting. (ITEM-570)

ROM2 EN with an admitted order 2, matching centre, no cell event and clear movement +0x98, the lift and stop precede idle targeting for every arrival phase. Failed routing can instead call the target search before completion. (R2-ENGINE-7566)
- Second game, seen in play: in five mixed drop lists of 86 to 110 entries no comparison read a word from before the sort; a stale word was the last key or a pointer, never negative (R2-ENGINE-5019, amended, High / Medium / Unknown).

## Second game: a lost player, shop, orders, routes and fallen units

- Second game: after a lost link the shop deal ends without undo; all goods on the table are destroyed and the shelf counts stay reduced (R2-ENGINE-7738, High / Unknown).

## Figure and item rendering

The fighter draws the sex-specific heroback before body and equipment. Mage and fighter orders differ and two-handed weapons move to the front of the fighter stack. An item sparkles on the retained long-form flag. Compact quantities 32 through 63 lose their count bit before display (R2-ENGINE-6086, R2-ENGINE-582, R2-ENGINE-730).

## Party selection through town

Victory selects the hero. Inn and shop select the member displayed, adding when an order was armed. Medium for that choice surviving fresh entry with the same keys and no intervening selection change (R2-ENGINE-6442).

In all three shops the deal table holds five stacks in one row. The centred town menu is 296 by 232. Its five buttons span local x 40..248, each 30 high from y 40 in Save, Load, Sound Options, Abort and Return order (R2-ENGINE-7714, R2-ENGINE-2797, R2-ENGINE-441).

The main menu selects the select pointer after the wait pointer (R2-ENGINE-7902).

Dialogue uses at most seven rows of pitch 17. Paragraphs start 10 pixels in, the Font1 advance of `@`. Continuing lines justify. OK uses button ink L2.01250 or L2.01252 on hover. Check frames are 2 and 3. The gold entry field spans (30,65)..(266,85) in a 296 by 168 box (R2-ENGINE-5072, R2-ENGINE-7903).

Strip end presses scroll by one within bounds. A held move tests the current cell with negated screen y. For positive y neither outer margin lifts an item (R2-ENGINE-5670).

Druid seat selection requests Helper. Hire requests Add on either dialogue outcome, Fire requests NoAdd, Talk requests Talk and Exit presses request Out (R2-ENGINE-3930).
