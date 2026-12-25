# ROM2 music

ROM2 plays music from one archive, `music.res`, through one streaming
player. Screens request fixed keys; a mission requests a 17-entry list
and a map's type-12 music areas choose entries within it. These contracts
cover the EN and RU `allods2.exe` client; runtime audio was not observed.

## Archive

EN `music.res` and RU `MUSIC.RES` are identical. They hold 21 keys at the
archive root: `b00.wav`..`b16.wav`, `chrgen.wav`, `credit.wav`,
`map.wav` and `menu.wav`. Every entry is a 44-byte RIFF WAVE header and
one data chunk: PCM format 1, 2 channels, 22050 Hz, 16 bits, block align
4. Durations run from 38.973 s (`map.wav`) to 137.989 s (`b13.wav`).
— R2-ASSET-083

The client requests keys with the prefix `music\`; the mission list uses
upper-case `B00`..`B16`. Key lookup is therefore inferred to ignore case.
— R2-ENGINE-335

In the EN root no `music.res` name also occurs in another startup archive.
The startup archives include `graphics.res`; a `cs.res` is not among them, and the clause of
R2-ENGINE-1094 that names it is retracted. — R2-ENGINE-1094, R2-ENGINE-6001
In one EN run the source object at player +0x80 held offset and size equal
to the `music.res` entry of `menu.wav` and of `b08.wav`; the field meaning is
Medium. — R2-ENGINE-1095

## Names and Music.ini

`main.res` `text/tunes.txt` maps each key to a display name, one
`key=name` line per key. The sound panel shows a list entry's name by
dropping the `music\` prefix and looking the rest up in this map. The
file names `credits.wav`, not the archive key `credit.wav`, so the
credits entry has no name. — R2-ASSET-083, R2-ENGINE-340

Root `Music.ini` has `[Global]` with `Count=17` and `Melody1`..`Melody17`,
the EN names of `b00`..`b16`. No game executable or library names the
file; the map editor does. No game image contains `music.ini` or the key
token `melody` in ASCII, ignoring case; UTF-16 and fully composed names
were not searched.
— R2-ASSET-083

## Screen keys

| Screen | Message | Key | Same key already set |
|---|---|---|---|
| Main menu | 0x421 | `menu.wav` | resume |
| Pre-create (New Game) | 0x425 | `chrgen.wav` | resume |
| Town 1 / 2 / 3 | 0x42e, 0x468 | `b14.wav` / `b16.wav` / `b15.wav` | resume |
| World map | 0x42d, 0x41d | `map.wav` | restart |
| Credits | 0x428 | `credit.wav` | restart |
| Mission | mission entry | list `B00`..`B16` | set again; see Mission music |

"Resume" starts the paused player without changing the list. "Restart"
sets the list again and plays an entry from its first byte. Each request
does nothing while music is unavailable. — R2-ENGINE-335, R2-ENGINE-336

## Mission music

1. Mission entry stops the player, sets the list `B00`..`B16`, opens
   entry rand() mod 17 and clears the area pick to -1.
2. If the hero exists, area select runs at once, before start, and then
   every 16 mission ticks on the hero position.
3. Area select takes the nearest type-12 area whose radius·256 exceeds
   the distance to (x·256, y·256); the head record at (0,0) is the
   default when no area holds the hero. Areas with all themes -1 are
   ignored.
4. The pick is theme[(rand()·4)>>15], drawn again while it is -1. It is
   a list index: theme t plays `b<t>.wav`.
5. A pick replaces the random entry before start, and later picks take
   effect at the end of the current entry.

Nothing but a new list set clears the pick. On a campaign map, whose
head record is admitted, every area select leaves a pick, so every
mission entry is a theme of the area holding the hero or of the head;
the random entry plays only when no hero exists at mission entry. On a
map without an admitted head the list plays in order from its random
start until the hero first enters an area. Closing certain in-mission
views sets the list again. EN head preservation is established below;
clearing between missions remains Medium because the full cleanup
contexts are unread.
— R2-ENGINE-336

The EN pointer-array helpers preserve the admitted head before appending
area pointers. The EN initialization stores counter zero; the tick
increments before its mask test, so without another writer the first
periodic check is tick 16. The counter is cleared only by the view constructor (R2-ENGINE-5250).
In mode 2 the position-object selector tests actor word +0x1dc == 0x15;
in any other mode it compares actor +0x14 with view+0x9cc and requires
flag 1 at +0x1b8. The source-container callee `L2.05014` has an unread
body. The position object's hero identity and unit, and clearing on
every transition, remain Medium. The two cleanup loops
are listed, but their complete event contexts are unread.
— R2-ENGINE-834

The six close-tested windows are EN's generic/druid/Kaarg shops and
inns. Their close branches rebuild the mission list only outside
campaign mode 2. The entry selectors have a branch for modes other than 2;
no open was observed. Continuation of the square's b14/b16/b15 inside
those rooms is Medium: their selected
entry bodies make no direct music request, but their virtual descendants
were not fully traced. Other room routes remain Unknown.
— R2-ENGINE-835, R2-ENGINE-838

The type-12 record shape and the shipped areas are in
[ALM type 12](../rom2-alm/format.md#music-areas-type-12).
— R2-ASSET-084

Every type-12 theme index `t` in `0..16` directly selects entry `t` of the
17-entry list pushed in ascending order by EN `L2.01375` / RU `L2.01376`,
copied by `SetList` (`L2.01377`/`L2.01403`), picked by area select
(`L2.01380`/`L2.01381`) into `L2.01378`/`L2.01379`, and opened by
`SelectEntry` (`L2.01404`/`L2.01405`) -> `OpenTrack` (`L2.06189`/`L2.08298`)
(all five routines masked-equal across EN and RU; High for the program's index
from theme to list entry; what plays is Medium: archive opener unread, no original
run). — R2-ENGINE-1672

| Theme `t` | Mission list literal | `music.res` key | Bytes | Seconds | EN head / area | RU head / area | Claim |
|---:|---|---|---:|---:|---|---|---|
| 0 | `music\B00.wav` | `b00.wav` | 7688332 | 87.169 | 18 / 85 | 18 / 85 | R2-ENGINE-1672 |
| 1 | `music\B01.wav` | `b01.wav` | 6920696 | 78.465 | 23 / 133 | 23 / 134 | R2-ENGINE-1672 |
| 2 | `music\B02.wav` | `b02.wav` | 8564176 | 97.099 | 4 / 29 | 4 / 31 | R2-ENGINE-1672 |
| 3 | `music\B03.wav` | `b03.wav` | 6669132 | 75.613 | 4 / 136 | 4 / 137 | R2-ENGINE-1672 |
| 4 | `music\B04.wav` | `b04.wav` | 8899164 | 100.897 | 6 / 26 | 6 / 32 | R2-ENGINE-1672 |
| 5 | `music\B05.wav` | `b05.wav` | 6655172 | 75.455 | 16 / 118 | 16 / 120 | R2-ENGINE-1672 |
| 6 | `music\B06.wav` | `b06.wav` | 8874020 | 100.612 | 1 / 17 | 1 / 22 | R2-ENGINE-1672 |
| 7 | `music\B07.wav` | `b07.wav` | 7371544 | 83.577 | 18 / 168 | 18 / 169 | R2-ENGINE-1672 |
| 8 | `music\B08.wav` | `b08.wav` | 5924884 | 67.175 | 32 / 91 | 32 / 93 | R2-ENGINE-1672 |
| 9 | `music\B09.wav` | `b09.wav` | 4810760 | 54.543 | 15 / 77 | 15 / 82 | R2-ENGINE-1672 |
| 10 | `music\B10.wav` | `b10.wav` | 4348964 | 49.307 | 5 / 41 | 5 / 43 | R2-ENGINE-1672 |
| 11 | `music\B11.wav` | `b11.wav` | 4619292 | 52.372 | 1 / 112 | 1 / 115 | R2-ENGINE-1672 |
| 12 | `music\B12.wav` | `b12.wav` | 9261044 | 105.000 | 1 / 63 | 1 / 67 | R2-ENGINE-1672 |
| 13 | `music\B13.wav` | `b13.wav` | 12170708 | 137.989 | 0 / 9 | 0 / 13 | R2-ENGINE-1672 |
| 14 | `music\B14.wav` | `b14.wav` | 4467500 | 50.651 | 0 / 3 | 0 / 8 | R2-ENGINE-1672 |
| 15 | `music\B15.wav` | `b15.wav` | 7404536 | 83.951 | 0 / 2 | 0 / 4 | R2-ENGINE-1672 |
| 16 | `music\B16.wav` | `b16.wav` | 6050536 | 68.600 | 0 / 1 | 0 / 6 | R2-ENGINE-1672 |

## Player

The player streams the open entry into a looping DirectSound buffer. At
an entry's end it opens the area pick when there is one, else the held
entry, else the next entry of the list. A one-key screen therefore
repeats its key; the mission list advances in order only while the pick
is -1. Stop pauses the buffer at its position; start resumes it.
— R2-ENGINE-337

Selected paths stop music for the startup logos, movies, mission entry
and mission end; a later screen request resumes it. EN's 0x451 arm stops
only when its readiness helper returns nonzero and application+0x404 is
zero. The EN decoded-operand sweep of `.text` finds seven `push 0x451`
sites: `L2.05019`, `L2.05020`, `L2.05021`, `L2.05022`, `L2.05023`,
`L2.05024` and `L2.05025`; the last two are view-close routes.
RU was not swept; ids held in
data or built in registers were not searched. The linear sweep can lose
instruction alignment after data. The first site posts to a window whose
forwarding to this arm is unread. Complete event identities remain Medium.
The 0x41d, 0x45c and 0x45d arms reach mission end under different mode
and app+0x404 bit-0 tests. The 0x41d failure branch posts menu 0x421 in
mode 2; modes 1/3 post 0x459 and mode 0 posts 0x452. Mission end calls
stop only when the music-available word is nonzero. These messages are
not interchangeable pause commands.
A stream read failure closes the application. — R2-ENGINE-338,
R2-ENGINE-836

A dialogue tag `tune=N` cross-fades to list entry N and sets a hold flag
that only the random flag clears. While it is set, each of the stops
above restarts the held entry instead of stopping, and a track end
repeats the held entry only while the area pick is -1. No shipped file
uses the tag. — R2-ENGINE-338, R2-ENGINE-341

## Fade and player state

The dialogue tune and EN state-1 music-off paths call fade(2000,8000).
The first argument caps an effective time T in milliseconds; the second
sets the positive magnitude F of the negative volume threshold -F.
The buffer uses hundredths of a dB under its DirectSound identification.
T is capped by source and buffered-time calculations too; the exact
remaining-source interpretation is Medium because its virtual getters
were not fully read. — R2-ENGINE-839

The timer interval is
`delta=min(100,(floor(bufferBytes/bytesPerSecond)*1000)>>4)` ms.
The player timer callback reads timeGetTime. In EN, the head accepts a
callback when now >= due and advances due by delta once, and the tail
applies the step and stop test. The code between them
(`L2.05031..L2.05032`) and the RU head are unread, so a step on every due
callback is Medium. The step uses the stored delta.
With captured initial volume V0, positive T and F and
ordinary inputs without product overflow, each step computes:

```text
q = floor(F*delta/T)
next(v) = v - trunc_toward_zero(
  q*(F+V0)/F * (0.3*(v+F/4)^4/(F/2)^4+0.9))
```

A negative base with exponent 4.0 follows the listed even-integer branch
of the pow entry; its half-constant is unread, so the fourth-power
interpretation depends on that constant. The timer tail calls stop when
the volume before a step is less than -F; equality still attempts a step.
After a crossing, stop occurs when the tail is next reached; composition
through the next due callback is Medium. No final write forces exactly
-F. Setup, step and tail arithmetic in EN/RU remain High; actual callback
cadence and audible duration remain Unknown. Zero-T handling, x87 edge
rounding and the native V0 = -8000 case remain Unknown: the model gives
zero step forever at that volume, so the stop test never holds.
— R2-ENGINE-839

States 1 and 2 are computed results: with a buffer and open source,
unpaused music returns 1 with fade clear or 2 with fade set. Paused wins
and returns 3. Start clears paused; fade sets its flag; ordinary stop
sets paused and leaves fade set. Held stop instead clears fade,
reselects the held entry from the beginning and restores configured
volume. These are positive writers, not a complete alias census.
— R2-ENGINE-840

List set with hold first reselects the old list's held entry through
stop, then selects a random entry of the replacement list. Hold and
the old held index remain, and the area pick becomes -1. In EN, the final
selection resets the buffer cursor to zero without a Play call;
immediate audio depends on the prior buffer state. Empty lists and an
out-of-range held index remain Unknown. — R2-ENGINE-840

## Town comparison and LOAD

EN's town music body has only IDs 1/2/3 selecting b14/b16/b15. Other
IDs append no key to its temporary empty list; a default track or silence
is not established. Its same-key comparison is byte-sensitive and
compares element zero. This does not establish archive lookup casing.
— R2-ENGINE-835

The EN LOAD entry writes application mode 2 and routes to mission
entry(1) or town 0x42e. The mission entry's mode-3 bypass is not a LOAD
flag; selected mode-3 writers initialize connection setup. If intervening
work preserves mode 2 and succeeds, a mission LOAD rebuilds B00..B16
and picks from the restored position, while a town LOAD requests its
town key with the same-key resume rule. Both composed playback results
are Medium. A LOAD inside the same town plays on with no position store; from a menu or another town the
track starts at 0 (R2-ENGINE-5255, High / Medium). Cold LOAD audio and cursor remain Unknown,
including in the two observed LOADs below, which read the player's timer
accumulation only. — R2-ENGINE-837

In one EN run of the mission save `game0009`, cold LOAD ran mission entry's
stop, then set list with an interim select of index 2, then select of index 8
from the mission body, then start; the first read showed 17 entries, index 8,
`music\b08.wav`, area pick 8 and the player's timer accumulation restarted
at 700. The result holds for that run and that save. — R2-ENGINE-1096

In one EN run of the town save `game0008`, cold LOAD set a one-entry list
from the town body and selected index 0, with first read `music\b14.wav`,
area pick -1 and accumulation 800. Closing the inn in that run called start
from the town body with no set list, stop or select: the key and index stayed,
and the accumulation continued across the close. — R2-ENGINE-1097, R2-ENGINE-1098
A lower timer accumulation of a one-entry track was read with no select-entry
hit, in two runs (High); a single restart near the entry's computed end is
derived (Medium). The absence of a select hit is not evidence for or against a
track end. — R2-ENGINE-1099

## Track at each screen change

Every row is a call the bodies make, in order; each lists the player methods
only. The screen bodies (R2-ENGINE-335) and the mission-end stop test the
music-available word; the cutscene stop does not. Each row was read in EN. RU
was read for the cutscene body, the 0x42d and 0x41d arms, mission end, fail
cleanup, the fade callback and method, the LOAD entry and the first 40
instructions of mission entry; the RU helpers, the 0x430 arm and mission entry
after its mode test were not read. Audible output was not observed in any
row.

| Case | Step | Player call | Track after the step |
|---|---|---|---|
| Leave a town by the gate | gate click, message 0x42d | none; the DLL's type-2 leave output stays -1, so no movie (R2-ENGINE-1640) | the square track, unchanged |
| | map body | set list stops the player, selects entry 0, start | `map.wav` from its first byte, repeating (R2-ENGINE-1641, R2-ENGINE-335) |
| | travel end, message 0x468 | mission entry: stop, set list B00..B16; or the town body | a mission list, or the town key restarted from byte 0 (R2-ENGINE-1641) |
| Movie | cutscene body entry | stop (a call), before the movie-enable test | none; the movie's own sound; the buffer is paused only while the hold flag is clear (Medium) (R2-ENGINE-1636, R2-ENGINE-1637) |
| | after the batch | no start call found in the bodies read | none until the next screen's request (R2-ENGINE-1637) |
| Victory | mission end (needs the music-available word and bit 0 of application +0x404, RU +0x41c) | stop | none |
| | transition, LeaveLocation | none | none |
| | movie | stop again | none |
| | next screen | credits, mission entry, town body or map body | `credit.wav`, a mission list, a town key or `map.wav` (R2-ENGINE-1642, R2-ENGINE-422) |
| Loss | fail cleanup, mission end (needs the music-available word and bit 0 of application +0x404, RU +0x41c) | stop | none |
| | post 0x421 | menu body: set list, start | `menu.wav` from its first byte (R2-ENGINE-1643) |
| Fade | the screen changes read | no fade call (direct-call scan, Medium); stop, then set list and start in one handler | the next track at once (R2-ENGINE-1639, R2-ENGINE-1638) |
| Load, mission save | mission entry(1) | stop, set list B00..B16, area select, start | a theme of the area at the restored position (observed on one EN save; the same-key branch is read, not observed) (R2-ENGINE-1645, R2-ENGINE-1096) |
| Load, town save | town body | key of the town ID; set list and start unless the key is at element 0 | `b14`, `b16` or `b15` (observed on one EN save; the same-key branch is read, not observed) (R2-ENGINE-1645, R2-ENGINE-1097) |
| Load, failed | post 0x421 | menu body | `menu.wav` (R2-ENGINE-1644) |

The movie Fading ramp scales a 0x300-byte table frame by frame and calls no
player method. — R2-ENGINE-1638

Other ways a town is left (the senders of 0x42f, 0x457 and 0x468, message
0x436) were not read; the music and movie at those exits are Unknown. Closing
the inn called start only in one EN run; a shop close and other rooms are not
read. — R2-ENGINE-1641, R2-ENGINE-1098

In the bodies read in both clients, EN and RU differ in application-field
displacements, the address of the music-available word and, outside the
campaign mode, in a RU branch of the 0x41d arm; no difference in player calls,
keys or order was found there. The first teleport member of `video.res` differs by hash between the
locales; `music.res` is equal. — R2-ENGINE-1645, R2-ENGINE-1644

## Settings

| Registry value | Meaning | Default |
|---|---|---|
| SoundRandom | random flag; clears a held entry | 0 |
| SoundMusPos | music volume, hundredths of a dB | -700 |
| SoundSfxPos | effects volume | -700 |
| SoundSpeechPos | speech volume | -700 |
| MusicEnabled | music on | 1 |
| Acknowledgement | unit acknowledgement voices on | 1 |

The values live under the client's HKLM key, are read once at startup
and are written at exit and after a movie. After `-nomusic` or a failed
`music.res` mount music is unavailable: screen requests, the mission list
and the mission tick are ignored. The sound panel's music-on command does
not test this; its effect then is Unknown. MusicEnabled gates start only.
— R2-ENGINE-339

Acknowledgement belongs to the options object of R2-ENGINE-311's load and
store, not the settings object, and is the Sound Options checkbox (Medium:
control 0x28, the only checkbox in the windows read). With it 0, or outside
application mode word 2, no unit voices a selection or an order at the 13
call sites of the speaker picker, which returns 0 under those tests. A
gesture slot called by other code (Medium: none found) is not gated by it.
The `P` key sends pick-up through a sender that calls the picker. Complete
EN/RU digit-group bodies contain no direct picker/click call; silence
through every indirect descendant remains Medium. In EN, rectangle-tested
portrait-panel branches send 0x40e/0x40f to a view whose handlers can call
the ordinary click routine while a command collection is nonempty. This
composed route is Medium, not every portrait click; full RU parity is open.
Gesture voices play at SoundSpeechPos. — R2-ENGINE-720, R2-ENGINE-806,
R2-ENGINE-869

The letter keys reach their senders only when Ctrl is not held, the
selection count is nonzero and view +0x144 & 0x24 is 0; C also needs
`L2.03135()` to return 0; with a nonzero result the key is consumed with no
effect.
— R2-ENGINE-1179

The unit slot that plays the easy, hard and dead files has five callers in
the client message pump (Medium: some call encodings were not scanned), not
through the picker, and no test of Acknowledgement or the mode word guards
the calls. The slot plays the voice subject to its 1500 ms gate. The arm for
message types 0x6c, 0x6e, 0x6f and 0x70 calls it with `dead` when a unit's
health falls from above 0 to -10..0 and with `hard` while it stays there
(Medium that all four types reach the calls). The read state-2..4 and
state-5 arms contain no direct slot call; absence through their descendants
remains Medium. A
health update calls it with the unit type's sound when the health is
unchanged, makes no slot +0x74 call at -10 or below, and calls `hard` below
half health and `easy` otherwise. These tests use health before the update.
R2-ENGINE-804 is partially retracted only for its unsupported label of
`[L2.00450]` as another sound call: its target remains Unknown. The RU
application +0x3f4/+0x3bc/+0x3c8 condition is after the state-1 voices.
In RU, with mode != 2, the current-unit match, new state 4 and old state < 4, text 0x44 is inserted when any of application +0x3f4/+0x3bc/+0x3c8 is zero; all three nonzero skip it. Text 0x45 follows under the same preceding conditions, independently of those three field tests.
The field meanings remain Unknown; this is not a proven hurt-voice gate.
— R2-ENGINE-804, R2-ENGINE-721, R2-ENGINE-863

Both wrappers supply 0x73. In EN, the read builder writes unit +0x94 to payload +0xc and the ID to +0xa; EN serialization selects 0x6e/0x6f/0x70/0x6c for one/two/three/four mask bytes. The corresponding RU helper/table and builder relationships remain Medium, with those bodies unread.
Selected EN 0x73 senders follow subtraction from unit +0x94;
complete game-event identities remain Medium/Unknown. Selected EN voice
word writers include zero, copies, packet/server transfer, supplied
fallback NPC and server template reductions. They do not establish the
word of every creature or hire; RU server-template event parity is open.
— R2-ENGINE-863, R2-ENGINE-864

A sound object returns without playing when no sound
device is open, its file open fails, its load is incomplete, it has no
buffers or every buffer is playing; a failed load leaves the object unloaded,
so each play retries it. A gesture whose file is absent is therefore silent
in both roots (High for the exits; that nothing is logged is Medium, since the
callees are unread; Medium for failures inside the WAV parse). — R2-ENGINE-913

Composed (Medium): hires carry their ID 1..7 as the voice word. EN hires 1..6 play
only easy, hard and dead, and the EN catapult plays no voice. RU hires 1..6
also play select, attack, move, swarm, retreat and defend, never pickup; the
RU catapult plays only its generic voice's easy, hard and dead. The weakest
links are the hire creator and the catapult's generic voice, which bears on the
voice name only, not on the counts. The file counts come from the complete
`characters/` key lists of `sfx.res` and the `speech.res` statement; other
archives and the mounted lookup were not searched, and no `.wav` lies loose in
the install trees (not the save folders). The EN "none" is Medium for that
reason. Hires 8..20 are Unknown. — R2-ENGINE-914

## Shop speech

The known EN/RU speech grid has page getter 4, so only the middle shared
left-release +0xa4 call dispatches its speech method. Read EN stock and
page-2 grids use other methods. Full admission and receiver coverage are
Medium. The request requires mode 2, source page 5..8 and draw(100)<30;
it is not conditioned on an established successful purchase.
— R2-ENGINE-861

Pointer comparisons select `shop`, `shop_druid` or `shop_kaarg`. The
first recognized tag in 2..11,21..25,27..31,33..37 selects
`speech\<shop>\effects\<tag:02>.wav`; otherwise a nonzero last tag-42
value selects `books\<value:02>.wav`. Otherwise it forms
`speech\<shop>\s<kind:02>i<subtype:02>p<p>.wav`, with
kind `(u16(item+6)>>8)&15`, subtype `u16(item+6)&31`, p=draw(3)+1.
The draw uses `floor(r*N/32767)%N` for these small positive N, so the
core endpoint r=32767 wraps to zero. Core seeding and complete live-item
decoding remain open. The filename literals and three shop stems are read in EN; the six RU literals equal them (R2-ENGINE-5165). High covers numeric operands and
attribute precedence in both roots. — R2-ENGINE-862

Each root's 491 itemname-record projection forms 852 distinct normalized
names, 283 present and 569 absent from its speech key set. This is not
the shop-admitted/mutated population and proves neither universal key
coverage nor 569 actual failed requests. — R2-ASSET-212

## Speaker list endpoint and sound availability

The EN/RU picker can choose index count when rand15=32767. The read grow bodies request no extra logical element for a sentinel. The initial EN zero-fill covers the supplied logical range. No initialized sentinel is established (Medium: the EN initialization tail and RU L2.05133 are unread). data[count] remains Unknown.
The accessor has no bounds check. The following DWORD, speaker pointer
and native outcome remain Unknown. Selected EN speaker-field masks
preserve 0x1/0x10, and extra +0x78 stores include an object pointer;
neither field sweep establishes every unit owner or alias writer.
— R2-ENGINE-867, R2-ENGINE-868

Sound load/play use an object pointer cleared on listed EN/RU startup
failures and release. The EN factory thunk reaches DSOUND.dll ordinal 1;
the external body and complete pointer lifetime remain open. Zero there
means no usable pointer on these paths, not an options-checkbox value.
— R2-ENGINE-866

The sound panel's music-on command resumes or restarts the chosen melody;
the EN music-off arm stops or fades the player. The panel also sets the
chosen melody, the random flag and the three volumes, clamped to -10000..0.
— R2-ENGINE-340

## Request census and dispatch

A byte scan of each client (absolute dwords, rel32 calls, jumps and
conditional jumps, short branches) finds 32 references to the seven player
entries, all direct calls: from the sound panel, the player itself, the
0x451 arm, the screen bodies above and the dialogue page. No table in the
scanned `allods2.exe` holds a player entry. The screen bodies are called
from the application dispatcher, the view-close body (RU has a third
pre-create call there), the EN startup initializer (logos, cutscene), the
load entry (mission entry) and mission-end callers outside the dispatcher
(in the EN `L2.02060` and the fail-cleanup routine of each client).
Completeness is Medium: computed addresses are outside the scan. The EN
install has one DLL and the RU install three; none imports DSOUND or WINMM
(High), but an import table does not exclude `LoadLibrary`, so that no DLL
plays sound itself is Medium.
— R2-ENGINE-917, R2-ENGINE-838, R2-ENGINE-335

| Message | Music body called |
|---|---|
| 0x421, 0x425, 0x428 | menu, pre-create, credits |
| 0x42e | town |
| 0x42f, 0x457 | mission entry |
| 0x468 | mission entry for location kind 1, else town |
| 0x41d | mission end, cutscene, map |
| 0x42d | cutscene, map |
| 0x436 | cutscene |
| 0x45c, 0x45d | mission end |

The table is the dispatcher's own calls; other callers exist. The 0x42d arm
contains the cutscene call, but its condition is never met for a type-2
record, so the call does not run in the arm (R2-ENGINE-1640). RU makes the
same calls for the targets scanned (cutscene and logos were not scanned in
RU) and also calls mission end for 0x48e. Arm boundaries and the meaning of location kind 1 are Medium.
— R2-ENGINE-918

A town ID other than 1, 2 or 3 leaves the town body's temporary list empty
with data pointer 0. When the player list is nonempty, the same-key test
reads address 0 (when the music-available word is set); when it is empty,
list set divides by the count 0 if the player's +0x9c is set. Both clients take these paths; what follows the
fault is Unknown. The RU same-key compare is byte-exact, like EN.
— R2-ENGINE-916, R2-ENGINE-835

Both town bodies link a C++ exception frame through fs:[0] in the prologue;
whether a try range covers the bad-ID read is not read, both images import
SetUnhandledExceptionFilter, and the handler table and the filter are unread,
so the outcome stays Unknown. The list set has 6 and the start 8 direct call
sites per root (byte scan of `E8`/`E9` and dwords). — R2-ENGINE-4047

The 0x451 stop needs the EN readiness helper to see a zero dword 8 bytes
before the pointer at application+0x3d4. Each client has seven decoded
`push 0x451` sites and one undecoded hit; the RU helper is unread. The
EN hit is a call displacement. The sites are Cancel in four connection windows, message 0x45c in mode 3,
and a close other than Cancel of two character pages (event names Medium); none is a pause (R2-ENGINE-5253, High /
Medium). — R2-ENGINE-919, R2-ENGINE-836

Cross-reference (R2-ENGINE-2142): `L2.01986`, read as an empty-string test, also chooses between the `mapname=no map` text and the map-name text of the mode-3 announcement.

In the EN `values` scan the only direct-displacement store of 0 to the tick
counter is in the view constructor, which one call site runs; the tick stores it.
No direct store resets it at a mission or a LOAD, and the view is built once per process (R2-ENGINE-5250,
High / Medium). One EN run saw it grow through four LOADs and a second mission (R2-ENGINE-5250).
In an EN run through two towns, an inn, two shops, the map and a mission every player call came from a known site (R2-ENGINE-5251). — R2-ENGINE-920, R2-ENGINE-834

## Unknowns

Audible output, complete indirect
screen inventory, panel layout and RU tune-name build remain Unknown. So do
the fault result for an unknown town ID, which archive wins a shared name,
the RU readiness helper, what sets bit 0 of application +0x404 (which gates
the mission-end stop) and whether a screen change fades the display.
Both client byte scans find six/eight/ten rel32 set-list/start/stop
candidates. This is a byte census with Medium completeness; computed
pointers and other jump routes were not closed there. A later scan finds no route through near operands,
relative dwords or EN `Scenario.dll` calls (completeness Medium) (R2-ENGINE-5251, High / Medium).
— R2-ENGINE-338, R2-ENGINE-340, R2-ENGINE-836, R2-ENGINE-838

## Divergence answers: hire placement, thresholds, raised unit (additions)

- Session +0x74: the creator is called with 2 at both campaign starts, 0 at host start and restart, and app +0x5d8 at one more site; init's store +0x74 = (mode < 2) and the map build's (type-0 dword 0x84 > 1) are older claims' (Medium); the callers of L2.00283 are unread (R2-ENGINE-3708).

- After Animate Dead places its unit the EN arm sets +0x1a0 = 1, then calls L2.04536 (id), sets the owner, lists, Group, recount and a send call L2.01056 with mask 0xa31fffff (bodies unread); the corpse's health -10001 and mask-1 send are older claims' (RU), not read in EN (R2-ENGINE-3710).

- Second game: the speaker bits 0x1 and 0x10 of a client unit are set once, from its class word, when the client makes the unit (R2-ENGINE-5830, High / Medium, amending R2-ENGINE-868).
- Second game: the backpack and book icons of the portrait panel act on the left button's release; a selection box being dragged then ends as a map click (R2-ENGINE-5831, High / Medium, amending R2-ENGINE-869).
- Second game: the hurt cues follow weapon blows, spell and area damage, effect type 6 and key U; key U takes 1 health from the player's hero (R2-ENGINE-5832, High / Medium, amending R2-ENGINE-863, R2-ENGINE-3814, R2-ENGINE-4448).
- Second game (EN): `srv_send.txt` is not read: its reader has no direct call or stored address (a computed call: Medium). The server-only game reports to the `reporttowww` addresses at map start and end, join, loss, removal, every 300 s, and waits (R2-ENGINE-5998, High / Medium, amending R2-ENGINE-2142).
- Second game: `update.lst` in the start folder lists paths; each is marked in its archive and then opened from the disk only. Neither install ships it. Each archive holds only paths under its own name, so no two start archives compete for a path (R2-ENGINE-6001, High / Medium, amending R2-ENGINE-921 (partially retracted), R2-ENGINE-1094 (partially retracted)).

- Second game: entry 0 of a unit type's `Sound` plays when the counter reaches `AttackDelay`, at the blow or shot. The volume loss is (exp(cells / 8) - 1) x 100 with the distance in both directions; (10000 - loss) / 100 is the slot priority (R2-ENGINE-6024, High / Medium, amending R2-ENGINE-446, R2-ENGINE-720).

## Shop, square and inn rooms (additions, set 5)

- ROM2 (EN; RU equal but for offsets) shop strips: putting on the deal table requests Put_On, lifting from it Put_Off, every scroll input Scroll, even at the end; lifting from shelf or row, or putting there, none; a refused drop nofit. (R2-ENGINE-6084, High / Medium; amends R2-ENGINE-5165)
- ROM2 (EN; RU equal but for offsets) shop drag: over hero's row and hero panel a shop item gets the cantput pointer, over the shelf an own item does. A release on keeper or buttons, or outside, returns the item to its source and index. (R2-ENGINE-6085, High / Medium)
- Second game: the dead cue of a unit comes only with the record that turns its state from 0 to 1. A blow that takes it from above 0 to below -10 in one step brings at most the hurt cue of message 0x73, chosen by the health before the blow (Medium; one run agrees: a Troll.4's blow from 20 to -99 started the hurt sound alone, a staff's from 5 to -3 the death sound) (EN) (R2-ENGINE-6172, High / Medium, amending R2-ENGINE-5832).
- Second game: Cancel in a connection window, a refused join and a character page closed without a choice always stop the music and open the list again: the address text +0x3d4 is always empty (Medium) and the page word +0x404 is 0 by then. The character list asks for no track (EN) (R2-ENGINE-6440, High / Medium, amending R2-ENGINE-919).
- Second game: the client's 144 start and exit routines of fixed objects make empty lists and texts. Only the options (+0x10, +0x18, +0x1c, +0x20, +0x34 = 1, +0x24 = 25), the sound settings (three pairs 5000 and -700, two flags 1) and "No Name" start with values. By direct calls no exit writes the registry, a file or a message; 27 indirect calls were not followed (Medium) (EN; RU bodies equal) (R2-ENGINE-6492, High / Medium).
- Second game: pages are made once at the start and ended only when the main window closes; leaving a page does not end it, but its close slot releases pictures and sounds. By direct calls none of the 165 ends writes the registry; files, messages and the network are reached only through the end of the server object; 147 indirect calls outside it were not followed (Medium) (EN; RU bodies compared) (R2-ENGINE-6493, High / Medium).
- Second game: the sound and voice tables of the client are filled once at the start and freed when the main window closes. The select, attack, move or swarm line of a unit is drawn from 1 to n, where n is the number of files found among 1 to 4; with a gap in the numbers the missing one is silent and the highest never sounds. All four share one stamp: attack, move and swarm are silent within 3000 ms of it, select within 2000 ms (EN; RU bodies equal) (R2-ENGINE-6494, High / Medium).
- Second game: with no sound output the program runs silent, no message found (Medium); in the sound window Play, Stop and the music slider are disabled with the hint "Music is not available." (EN) (R2-ENGINE-6465, High / Medium, amending R2-ENGINE-339).
- Second game: the music clock counts in the timer step only, stands while the music is paused and is shown nowhere (R2-ENGINE-6466, High / Medium).
- Second game: Game Options, Drop Gold and the name window take their values at Ok only. In the sound window volumes act at once, the box Acknowledgments only at Ok, and Escape drops its change (EN) (R2-ENGINE-6472, High / Medium, amending R2-ENGINE-340).

- Second game: files read through the archive reader are read-only: copy, new length, write and lock raise file error 5, flush and abort do nothing. No use of these was found (Medium). A loose file that cannot be opened for another reason than being absent raises the error. The end of the archive list closes loose files still open; an object for an archived entry is not in that list and cannot be read after its archive is gone (Medium) (R2-ENGINE-6551, High / Medium).
- Second game: `-latency` (50 to 10000 ms) is told to the server at a join; `-timeout` (1 to 120 s, else 15) limits the waits for the join, a mission's entry and the upload. Without the word a DirectPlay link's limit for a record without an answer is 3 s, raised to 16 s on modem and TCP/IP (R2-ENGINE-6555, High / Medium).
- Second game: the titles of the music list come from `main\text\tunes.txt`, lines key=value. The last of two equal keys counts, a line without "=" is kept under an empty key, a missing key gives an empty row (as seen: Medium) (R2-ENGINE-6557, High / Medium).
- Second game: seven client routines have no caller in EN (Medium; RU bodies equal): a box with a free text, a colour rule that rounds instead of cutting, the removal of an aimed scroll from the pack at the client, and four helpers. None holds a text, picture or sound that a player misses (R2-ENGINE-6560, High / Medium).

- Second game EN: the 5000 beside each of the three volumes is its slider's length on the sound page, not a volume (Medium: other uses not excluded). The start value -700, -7 dB, holds until the registry or the player gives another (R2-ENGINE-6704, High / Medium).

- Second game: closing the program inside a town writes famehall.dat and the settings, log lines only in the server-only mode, and makes no save and no character file (Medium: indirect calls were not followed); goods on the deal table or in the hand, a typed text and all since the last save are lost (R2-ENGINE-6732, High / Medium).
- Second game: the data of an effect or voice is read whole at its first play and kept until its page closes or, for the common effect and voice tables, until the program ends; neither volume 0 nor switching the music off gives it back; each first play leaves 4096 bytes unfreed (R2-ENGINE-6733, High / Medium).
- Second game (EN; RU but the opening) sound page: the first row is always marked, whatever plays; the mark never follows. Play on the first row resumes the playing melody, not the first; on another row it starts that one anew (Medium: list fill) (R2-ENGINE-6831, High / Medium, amending R2-ENGINE-340).

- Second game: a tune missing in `music.res` raises a file exception; in a window message that gives a box without text, cuts the page's opening short, and the program goes on (both: Medium); in the step of the game loop it ends. A missing effect is silent and tried at each play (R2-ENGINE-6914, High / Medium).
- Second game EN sound page: a moved volume counts at once, even mid-drag; stopped music takes it at its next start. Ok and Escape keep volumes, random mark and a melody started by Play, not one only marked. Only Ok stores the Acknowledgments box (R2-ENGINE-6984, High / Medium, amending R2-ENGINE-572 and R2-ENGINE-720).
- Second game: the pointer's step runs the music, so a missing next tune ends the program in the game loop (no outer catcher: Medium); inside a window message a box comes and the program goes on (R2-ENGINE-7146, R2-ENGINE-6914, High / Medium).
- Second game: choosing units by a digit key or a portrait gives no voice; all 13 gesture calls of the order and selection code stand behind the speaker picker (R2-ENGINE-720, High / Medium).

- ROM2 EN music list entries occupy four bytes and the list count is read at player +0x48. (R2-ENGINE-6984)

## Client observations

EN five accepted U commands at full 142 health give 141 through 137 and five easy cue requests. Starts are limited to one per 1500 ms per unit. (High / Medium, R2-ENGINE-5832)


## Static findings and limits

EN, Medium assuming an attack reaches or remains on the client. A nonzero blow can sound under fog. The event has no sight gate. This network sender withholds fresh unseen state. Single player bypasses that gate. Actual audibility depends on channel availability and mixer output. See R2-ENGINE-6024.

- Second game (EN = RU): goods laid on the deal table while the keeper's phrase on goods runs do not cut it; the new phrase is dropped, the sound of laying plays each time (R2-ENGINE-7544, R2-ENGINE-862, High).
