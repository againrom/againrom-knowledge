<a id="town-reactions-and-tavern-interior-animation"></a>

# Town rooms, reactions and animation

Town pointer handlers and paint routines maintain click targets, entrance
state, ambient episodes, tavern selection and school-training pictures. These
contracts are conditional on the named handlers being reached. Physical-pointer
delivery and audio-device results remain Unknown.

## World-map Return input

The world-map key-down and character slots call the same progress helper
without testing the key value; each returns handled. Return is one admitted
value. The world-map key-up slot returns unhandled and changes no travel
field. These are local message-slot contracts, not a physical keyboard
observation. (`TOWN-485`)

At zero route progress, the helper writes nothing. At nonzero progress it
assigns route-count-plus-one to progress and Cross-frame-count-plus-one to
Cross. It reads neither selected mission nor destination or current position,
and it neither builds a route nor posts arrival. Even when the route has been
fully revealed, a remaining Cross animation takes this same assignment.
Completion and destination entry belong to later paint. Outward/homeward
coordinates do not change the helper's local rule. Native admission of the
supplied idle and ready-counter states remains Unknown. (`TOWN-486`)

The inspected campaign Return key-down and character handlers forward to the
root with the third parameter replaced by zero. The root offers keyboard
messages to focus first. A nonzero result stops the route; zero permits the
ordered child pass and then the root's own slot. Mouse capture does not
select that keyboard recipient. Live focus, child identity, physical
main/keypad Return translation, system keys and the campaign key-up route
remain Unknown. The instruction-bound input does not establish native paint
cadence or a completed transition. (`TOWN-487`)

The campaign key-down switch sends Up and Down to the same forwarding arm as
Return, so at the world map they run the same helper: idle changes nothing; a
route reveal or a Cross animation jumps past its end and the next paint
completes the travel. The route from the root to the world-map slot is Medium,
and no wheel route was found (Medium). (`MENU-233`)
Esc has its own arm. With the mission alone on screen it posts the mission menu's message, with no screen bit set the
town menu's; at the world map it is forwarded like Return, so it ends a running route and does nothing on an idle map (route Medium). (`MENU-473`)

The world-map message slot paints on message 0x402 only when `timeGetTime()`
minus a static stamp is at least 100 ms (unsigned compare), and restamps after
the paint returns; every message then goes on to the control router. The
cadence of 0x402 itself remains Unknown. (`MENU-234`)

## World-map marker pictures

The chapter loader fills the lists `ShopMission` and `TCMission`; shop and school
entry each pass their first word to the marker routine and remove it. The inn's
leave passes the missions whose talk was opened during the visit. World-map setup
passes none. The map paint draws `gmap.bmp` and then every marker picture at the
view origin plus the entry's two offsets, which are 0 for a new entry. All five
marker sheets are 640x480 like the map, transparent except for a label at its
place. A smaller picture would lie at the top left (Medium; none is installed).
(`TOWN-718`)

## World-map task flag and destination cross

`Flag1` is drawn at the MapPoint of the stored scroll object index while that
index is above zero and the party stands on MapPoint 0, offset (-4,-32) from
the view origin plus the point. The whole paint runs only while the view's
paint-enable word is set: enter sets it and the view's slot `+0x84` clears
it. The pointer's hit test sets the index to the hovered scroll's object or
-1 only while no scroll is chosen. A click marks its scroll chosen. In the
searched code window no writer clears that mark or rewrites the index before
the next enter, so on a click-started route the flag stays on the chosen
destination until arrival moves the party off MapPoint 0. A campaign-started
route sets no index; writers outside the window remain Unknown. World-map
enter does not reset the index. (`TOWN-528`)

During a click-started route every later click misses in the swept window `L13700..L13701` (Medium outside it; the chosen entry's `+0x48` makes the hit test return −1), the destination's scroll included, and calls the miss routine: with progress nonzero it sets progress to route count + 1 and the Cross counter past its end, so the next paint arrives; with progress 0 it writes nothing. (`MOVE-318`) Route progress `+0x120` is 0 after construction and after each arrival and grows by 8 per paint; enter and the click write none of it in the swept window. (`MOVE-319`)

`Flag1` and the current-position `Flag` draw from counters that wrap modulo
their sheet's frame count and advance on every enabled paint, drawn or not.
`Flag1`'s counter is zeroed at view init, `Flag`'s at each enter. `Flag` is
drawn on every enabled paint at the current point, offset (-10,-24).
(`TOWN-529`)

`Cross` is drawn only while a route exists, at the destination offset
(-10,-12). Its counter is zeroed at each enter and advances only on paints
that draw it. The drawn index is the counter clamped to the last frame, so the
animation plays once and holds its last frame. Arrival needs route progress
above route count and the counter above frame count plus one. (`TOWN-530`)

In both installs `Flag1` has 9 frames of 32x32, `Flag` 4 of 20x24 and `Cross`
13 of 20x24. `Cross`'s drawn-pixel count rises on every frame and peaks at
frame 12, the held frame. (`TOWN-531`)

## Tavern entry ordering boundary

The located campaign tavern helper calls the command 37 sender before its
computed view activation. On the reached server command 37 arm, Player+04
selects the Player and a miss bypasses stock construction. A match first
changes Player+38 for the refund and requests its event. That local ordering
does not establish the earliest operation after a city click: earlier UI
callbacks, transport, actual command category and active client key remain
Unknown, as does the instruction behind the reported N3 tavern failure.
(SAV-918)

## Selector and labels

Message `200h` can reach town vtable `L11548+4c`, wrapper `L11549`, then
`L11546`. Each delivered update samples the mask and writes `town+b4`;
there is no enter-only comparison. Mask bytes map to selectors
`80h→2`, `90h→1`, `a0h→8`, `b0h→16`, `c0h→4`; other values map to `-1`.
Selectors 1, 2 and 4 draw Shop, Tavern and School label pictures respectively.
A delivered blank-mask update removes those labels but does not reset active
shop/tavern/school frames or enable bits. Focus loss is not that proved update.
(`TOWN-399`)

## Click targets

A left click in the town view reaches slot `+54`, `R0704`, which samples the
picture `townmask.bmp` and tests nothing else: no drawn figure has a rectangle,
sprite bound or test of its own there. The right button and the other click
slots are default stubs. Five mask values act: `80h` tavern, `90h` shop, `a0h`
gate, `b0h` statue, `c0h` school. Every path returns 1, and a click on any
other pixel does nothing in that routine. The mask is 640x480 at 8 bits. Each
value forms one large connected region, and `80h`, `90h` and `a0h` also hold
single stray pixels elsewhere. While the tips option is on, its initial value,
the tip popup over (328,0)-(640,200) is offered a click first, with its text
area, Close button and checkbox. The list/body passes left-down below; the
checkbox consumes it and writes the tips flag, while Close consumes it and
posts `45ah` on release inside. The list consumes left-up; the checkbox passes
it below. Delivery of Close's command to the room depends on campaign child
`10h`. The popup message slot returns 0 for `100h`, `445h` and `446h` and
forwards the rest; this corrects TOWN-186's former forwarding clause.
The tips word is saved through a key opened for reading, and Windows of the NT
line refuses the write (Medium, `TOWN-186`).
(`TOWN-185`, `TOWN-186`, `TOWN-207`, `TOWN-473`, `TOWN-480`)

Ten painted figures overlap a region: tavern door and label (`80h`),
shopkeeper and label (`90h`), gate door and guards (`a0h`), statue star
(`b0h`), school fighter, mage and label (`c0h`). Horses 2 and 4 reach `80h` and
`c0h` with 7 and at most 167 pixels. Sign, weathervane, birds,
horses 1, 3 and 5, baba and dervish overlap none. Outside the tip popup, a
figure is clickable where it lies on a region and inert elsewhere. A region is
larger than the figures on it, so it is not their outline. (`TOWN-474`)

Each region posts one message: tavern `42bh`, shop `42ah`, school `42ch`, gate
`42dh`, statue `41fh`. Tavern and school open only while campaign state `+3dc`
is 0, and the shop while it is 0 or is 1 with phase word `+6bc` at most 1.
The gate and statue have no `+3dc` condition. The gate first asks the offer
helper: with nothing on offer it opens the dialogue `inn\mercenary\npc35` and
posts nothing, otherwise it posts. The statue opens the town menu. The four
room arms send `445h` first, which leaves the town view. The shop and the
school speak on entry when the campaign holds an offer for them. No separate
mercenary hall is reached from the town. (`TOWN-475`)

The reached school show tail tests offer count `campaign+64c`, reads the head
word through array header/data `+644/+648`, and builds
`training\npc34m<word>`. After normal builder return it registers that word
and removes array element 0, count 1, without testing the builder result.
The shop tail has the same order using `+630/+634/+638` and
`shop\npc31m<word>`. Earlier room initialization, resource exceptions and
native offer-array contents remain Unknown. (DIALOGUE-048)

Inside the shop the merchant panel tests four shelf rectangles and two prompt
rectangles, and the painted merchant is not tested in that panel. The school
view tests the mage panel in one state and the fighter panel in another through
their class masks. A click on one of the five skill icons of the shown panel
changes that icon's state, plays its sound and selects its skill. The school
slots read do not test the trainers, the diamond or the column picture; the
remaining constructor children have bounded figure routes with the tip popup
absent. The merchant passes left-down: it is inert only with the prompt arm
disabled or a proved prompt miss. An enabled prompt hit clears bit `80h` and
returns the held item, still passing down; live prompt state and geometry are
Unknown. Merchant left-up is consumed and acts only while an item is carried.
The school view consumes figure presses and acts only inside a class panel.
School left-up returns 0 except for the fighter's 608-pixel button-child overlap
at x 464..479, y 200..237, which returns 1 without a button action. These are
painter rectangles and assume no capture child. (`TOWN-478`, `TOWN-479`)

With the shop tip popup shown, its checkbox (204,258)-(352,274) intersects the
merchant figure and writes the tips flag on down. The base figure no-action
result excludes this known overlay action. (`TOWN-479`, `TOWN-480`)

## Entrance state

| entrance | arm and retained state | advance and end | conditional sound request |
|---|---|---|---|
| Shop | Selector 1: `rand()%100 > 95` sets bit 1 if clear. Sprite `+1d8`, frame `+1e0`, shipped count 30. | One increment per admitted hub; equality with sprite count resets frame 0 and clears bit 1. Leave does not stop the active cycle. | Sound latch `+ac=0` permits `SFX/Town/Shop/Enter.wav`; clears school latch. (`TOWN-400`) |
| Tavern | Selector 2 ORs bit 2 on every delivered update. Sprite `+160`, frame `+168`, count 10. | One increment per admitted hub; count equality resets frame 0 and clears bit 2. Another update can rearm. | Frame 0 before increment permits `SFX/Town/Point.wav` and cancellation calls for shop/school sounds. (`TOWN-401`) |
| School exterior | Selector 4 ORs bit 4 without resetting fighter/mage frames `+1cc/+1d4` or static directions `L11559/L11560`. Both sprites have 11 frames. | At endpoint 0, remainder 96..99 starts +1; at 10 it starts -1, otherwise endpoint wait. Return to 0 with -1 clears shared bit 4. The hub still calls the second helper that tick; either clear can pause both thereafter. | Latch `+b0=0` permits `SFX/Town/School/Point.wav`; clears shop latch. Leave does not itself reverse the figures. (`TOWN-402`) |
| Gate | The hub always calls the gate helper. If availability helper returns -1, select `door/T08.bmp` and return. Otherwise poll current pointer mask every update. | Inside selector 8 decrements `+1a0` toward 0, outside increments toward 8; `+19c` selects `door/T00..T08.bmp`. Pointer re-entry reverses existing progress. Town entry sets progress 8, the shut door (`ANIM-503`). | Latch `+1a4` changes request `GateUp.wav`/`GateDn.wav`. (`TOWN-403`) |

Town entry sets every one of these frames, so no picture continues from the
last visit: shop 0, tavern 0, door 8, each school figure 0. A school figure
starts at 1 instead when its kept direction is +1 or a draw above 95 of 100
starts it. The entry then clears the arm bits. With the pointer on an available
gate the first door frame seen can be 7 (Medium). (`ANIM-503`)

Guard animation is separate from the door: eight-frame sprite `+e4`, frame
`+e8`, direction `+ec`. Pointer updates over an unavailable gate set -1;
other recovered arms set +1. Its unconditional hub helper clamps at endpoints,
stops on overshoot, and uses `Guard1.wav`/`Guard2.wav` on direction-latch changes.
The same hub can request then release a guard sound. (`TOWN-403`)

In the town routines read, the guards start moving only when a pointer message
is delivered. The hub then moves the frame one step per admitted hub, at most
one hub per 68 ms. With the pointer on the gate and nothing on offer the sweep
runs frames 6 to 0 over seven hubs and clamps on the eighth. Any other message
sets +1, which reverses a sweep in progress from the current frame. Entry sets
frame 7, step 0 and latch 0 and reloads the sheet, so the guards start every
visit at rest. Leaving the view frees the sheet and sounds and writes none of
those fields. The town routines hold no timer, loop or return trigger for the
guards. (`TOWN-476`, `TOWN-477`)

The shop page leaves the same way: messages `0x445` and `0x446` through the base handler
calls the shop view's slot `+0x84`, which with an item held clears the shop
view's word `+0x144` (`SHOP-194`, partially retracted; this clause stands).

All sound requests above are conditional calls to `R0386`, not guarantees
of audible output. Null pointers, status lookup, audio availability and indirect
buffer operations can prevent playback. Latch behavior is separate from the
animation frame. (`TOWN-399`, `TOWN-400`, `TOWN-401`, `TOWN-402`, `TOWN-403`)

## Town screen sounds by event

The square's sounds follow pointer updates. The click slot requests none; a
sound after a click belongs to the screen it opens. The statue selector arms
`Stars.wav`. Entry requests `Crowd.wav` with repeat 1. The timed hub step arms
`Flag.wav` on a draw above 94 and `Flugel.wav` on a draw above 97; entry
priming requests nothing because the sound fields are still null.
(`TOWN-549`, `TOWN-550`)

| school event | sample | condition |
|---|---|---|
| enter | `School\Enter.wav` | once per enter |
| class-panel press | the icon's `ChrGen\Skill` sample | press only; hover is silent |
| figure turn | `School\Rotate.wav` | direction-latch change; old object replaced |
| press of the leave button | `SFX\Out.wav` | release, refusals and Escape request nothing |
| yard, 1.5 s after a fight ends | `Command1` | once |
| yard, after 3500..4499 ms | `Command2` and looping `Fight1` or `Fight2` | rotation column decides the fight |
| yard, after 40000..79999 ms of fight | `Command3` | both fights stopped first |

(`TOWN-551`, `TOWN-552`)

At the sites these claims cover, room and square effects request only an idle sample at priority 128.
`click01.wav` (220), `Rotate.wav`/`teach.wav` and teacher speech have no status
check; the last two replace their old object. All 78 requested paths exist in
both roots' `sfx.res` or `speech.res`, none in `patch.res`; 48 effect files are
byte-equal EN/RU and the 30 teacher voices differ. (`TOWN-553`, `TOWN-554`)

## Room return, gate latches and dialogue

Town enter calls a synchronous repaint before queued pointer delivery. When
the view's `+18` bit `20h` is clear and more than 67 ms passed, that repaint
admits the hub with guard step 0. The first process paint only primes the
clock. Re-entry flags and native timing remain unmeasured. The room-close and
enter routines read make no window/capture/cursor/clip call; the executable's
cursor pump posts `400h`. This does not decide OS-generated pointer messages
after a room closes. (`TOWN-481`)

The root view gives pointer messages to its capture child `+34` alone; without
one it calls the first child in list order whose rectangle holds the point, and no
second one (`MENU-636`). A shown view
takes capture and focus and saves the former holder one level deep; hiding gives
them back. A room's exit posts `42Eh`. The routine that brings the town back empties
the root view and clears its capture and focus, and the town takes both again, so
neither survives a visit. A panel or dialogue over the town takes both: the town gets no pointer
message until it closes. (`TOWN-715`, partially retracted: its walk that goes on after a zero result; see `MENU-636`)

The 96 guard-displacement stores outside the town/merchant clusters belong to
33 owners. None is reached by the direct-call closure of 62 town roots and
567 functions; the ten stores in six owners first left open write other objects. Frames 0 and 1
of the eight-frame guard sheet show crossed halberds. In the measured closing
sweep a request starts at tick 1 and reaches frame 0 at tick 7. Guard1's
418.14-ms sample can remain active there only with mean intervals below
69.69 ms; Guard2's 356.96-ms sample cannot under the strict >67-ms hub gate.
The fresh-enter latch suppresses Guard1's first closing request. Actual audio
output and native hub intervals remain Unknown. (`TOWN-482`, `TOWN-727`)

The gate offer helper returns -1 exactly when the main latch and all child
latches are zero. Hearing does not latch; acceptance does. Loading the next
main record clears its latch, ages children and deletes them at age 2, so a
retained latched child can still be offered. The last-main-win arm posts
`428h` and skips that town-entry route. `428h` opens the credits view; its close
posts `429h` after the last mission and `421h` otherwise (`SESS-260`). A loaded
last-mission town state is not established. (`TOWN-483`) Seen: the film of mission
150, 40 s, then the credits, 83 s, the credits ending alone; the film was cut by a
click in that run and ran whole (40 s) in another; then the hall of fame, which
waits, then on Enter the main menu (`SESS-551`, High / Medium).

The unavailable gate opens the npc35 dialogue with one pager button.
Its voice starts when the panel is shown and stops at the next pager call,
including the last-page press. The town's `402h` repaint skips while the whole
campaign `+3dc` dword is nonzero; other paint sources are not closed.
A missing node throws to the default exception handler without constructing
a panel; the displayed error text remains Unknown. (`TOWN-484`, partially
retracted: its press outside the button; see `TOWN-715`) The open dialogue sets
mask 8 of that dword, so guards, birds and flags stand still until it closes. Town entry sends the guards no
message: the first step needs a pointer message. (`TOWN-727`, `TOWN-481`)

In one EN run no pointer message arrived after the shop closed until the mouse moved: the town showed no hover, and
the guards did not step in the 5.4 s in which their words were read; the first 1 px move gave both (TOWN-750, Medium).
In a second EN run a still pointer on the shop got two such messages in 45 s, and the shopkeeper's picture did not start (TOWN-750, Medium).

## Clock and independent ambience

Paint admits a single hub when unsigned elapsed time is strictly greater than
67 ms. No catch-up loop exists in that block. Sign and fluger are independent
random triggers, bits `40h`/`20h`, with 10/8 frames and conditional Flag/Flugel
sounds. They are not shop entrance reactions. Birds and the other town wildlife
retain separate arming mechanisms. Stars belong to selector 16, outside the
four entrance selectors. (`TOWN-404`)

The hub has nine non-bird tested flag bits, invoking ten gated helpers because
bit 4 calls two. Gate and guard helpers are unconditional. This corrects only
the eight-count clause of `TOWN-158` (partially retracted). (`TOWN-405`)

### Bird episode

Bird state is split between the view and process statics. The view owns clock
`+b8`, group `+bc`, count `+c0`, a nine-pointer array `+c8`, three progress
words `+d8/+dc/+e0`, and active bit `80h`. Process statics `L11525/bc/c0`
own the once latch, admitted-hub clock and next episode delay. Paint arms only
when strict elapsed exceeds the retained 1000..2999-ms delay and bit `80h` is
clear. Entry clears the view flags and resets the view clock; the next arm
zeros all progress, while no direct exact-address static reset is known.
(`TOWN-415`, `TOWN-417`) The active bit is also cleared when a flight ends. A missing bird sheet aborts the program.
(`TOWN-732`, `TOWN-416`)

Every active paint stores the current time in the clock at its end, the paint
that ends the flight included. So the delay counts from the end of the flight;
its length was drawn when that flight was armed. (`ANIM-502`, `TOWN-157`)

The loader binds nine `TownBirds/Birds1..9/sprites.16a` sheets, each 57
frames. An arm selects group 0..2 and count 1..3; composition uses
`array[group*3+i]` for `i<count`. Every admitted hub increments all three
progress words once while active. Paint draws each selected nonterminal bird
through the class-specific `.16a` frame-draw slot+18, then draws keyed
`Town_add.bmp`, including on
the final active paint. It clears bit `80h` only after every selected sprite is
terminal. Count 1 conditionally requests `Birds1.wav`; count 2/3 requests
`Birds2.wav`, both repeat0. (`TOWN-415`, `TOWN-416`)

### Horse, baba and dervish

The exterior loader selects one of five horse positions, one of four baba
positions and a different one of four dervish positions. It binds the chosen
horse's A1..A3 sheets at `+128`, baba's A1..A2 at `+fc`, and the selected
dervish sheet at `+150`. All installed horse sheets have 15 frames, baba A1
has 31 and A2 has 32, and dervish has 30. (`TOWN-439`)

| family | entry and activation | admitted hub progression | terminal / idle |
|---|---|---|---|
| Baba | selects A1, current -1 and delay2000..3999 ms; a strict elapsed paint test rerolls A1/A2 and delay2000..6999, then sets bit `200h` | one forward frame through the selected sheet | count 31/32 clears the bit and writes -1; retained sheet draws frame 0 until another delay |
| Horse | selects A1, current -1 and its own delay2000..3999 ms; a separate strict test rerolls A1/A2/A3 and delay2000..6999, then sets bit `100h` | one forward frame through a 15-frame sheet | count 15 clears the bit and writes -1; retained sheet draws frame 0 until another delay |
| Dervish | current0 and bit `400h` are set on entry | `(current+1)%30` | wraps without clearing; a null sheet writes -1 but retains the bit |

Every eligible own-paint runs the two delay tests; the admitted hub gives each
active family at most one step and has no catch-up loop. Horse selector `+144`
is retained but dormant at entry current -1, then overwritten by every horse
arm before its frame-specific sound gates. Baba and horse therefore combine
entry selection with independent paint-time reselection; dervish is
entry-active and continuously cyclic. (`TOWN-440`, `TOWN-441`, `TOWN-442`,
`TOWN-443`, `TOWN-444`)

The sound loader binds Horse2/Horse3/Horse1 to `+a0/+a4/+a8`. Non-null and
status 0 gates request Horse1 at A3 frame 1 and Horse2 at A1 frame 14, A2
frames 8/14 and A3 frame 14, repeat0 and priority128. No direct Horse3 request
receiver or baba/dervish-specific request is present in the bounded town
closure; indirect/computed and runtime audio results remain open.
(`TOWN-445`)

Leave and destruction release the three family assets and horse sound
objects; re-entry reloads positions/assets, restores horse and baba idle A1
state and arms dervish at 0. The families share only flag word `+208` and the
process-static admitted-hub clock. Exhaustive mask-selector outputs are
-1/1/2/4/8/16, so its default OR does not directly arm bits
`100h/200h/400h`; horse/baba delay arms and dervish entry arm remain separate.
(`TOWN-446`, `TOWN-447`)

The painter draws horse, baba and dervish last, in that order, after the main
picture, the bird layer, the door labels and nine static sprite fields. The
direct blit census of the town range is 16 painter sites and 2 bird-layer
sites. (`TOWN-489`) Every frame of a sheet has one size, and a sheet is drawn
at a view-relative table position with no per-frame offset. All 27 canvases lie
inside 640x480 from the view origin. Horse bounding boxes overlap baba in 5 and
dervish in 3 of 20 position pairs; baba and dervish never overlap at a
reachable pair. (`TOWN-490`) The view's `+8` and `+0xc` are left and top, set
once by the constructor from screen globals and zero on the default 640x480
configuration; the first pair of each position table is x, the second y. The
origin is constant after construction in the town class table, a bounded
result. (`TOWN-503`) The entry roll is a scaled quotient followed by a modulo
or mask, not a plain modulo. (`TOWN-004`, `TOWN-505`)

A horse or baba episode arms when strict elapsed time since its clock exceeds
its delay. Every hub step refreshes the clock, so the wait runs from the
previous episode's last step. The entry delay is 2000..3999 ms and later delays
are 2000..6999 ms; a pause longer than the delay restarts a running episode.
(`TOWN-491`) A family changes frame at most once per admitted hub, at least 68
ms apart. Horse frames 1..14 take at least 14 hub intervals, baba A1 and A2 at
least 30 and 31, and one dervish revolution at least 30. Delivered paint
cadence is Unknown. (`TOWN-492`)

Horse1, Horse2, Horse3 and Crowd are 22050 Hz mono 16-bit samples of 538.8,
44.7, 29.2 and 3664.6 ms. Horse requests use repeat 0 and priority 128; the
crowd request uses repeat 1. (`TOWN-493`) A horse request is tested on every
eligible paint while its frame gate holds and passes only when no buffer of the
sample plays, so Horse2 can start again inside one frame dwell. (`TOWN-494`)
No town-range code other than sound cleanup (called from entry reload, leave
and destruction) stops these buffers; the shared channel allocator can stop a
lower-priority playing sound. (`TOWN-495`) The leaves of the training page and of the shop stop
their own sounds in the same way. (`TOWN-836`) The horse volume is the effects
volume of the sound configuration, written by its initializer, the registry
load and the options slider. A priority-128 request takes an idle channel or
stops a strictly lower-priority sound and is otherwise dropped. (`TOWN-504`)

No `srand` call lies in the town range; three direct sites seed the process
random generator from the clock in sound initialisation, the scenario
constructors and the AI manager constructor, and the direct-call closures of
entry, painter and click handler reach none of them. That the town does not
reseed is Medium: computed calls were not followed. Town entry draws at least
five times in a fixed order. (`TOWN-505`) A sheet that
fails to open reports a fatal error naming its path and aborts the process; the
loader never skips or stubs it. (`TOWN-506`) The four inn picture series and the
four school families follow the same rule: a file that does not open ends the
process with its path. (`TOWN-717`) The shop's pictures follow it too. A missing tip text throws and a missing sound is
silent. A failed allocation throws under the default handler (Medium). (`TOWN-728`) Without that handler the loaders store
a null frame; the school's turning families test it before drawing, the series do not. (`TOWN-717`)

After a town LOAD the square's three families stand, Medium, at positions the
entry loader draws at random; the entry path takes no save input, and four
loads of four saves showed the horse position not carried from the screen
before the load. That a LOAD reaches entry rests on captures; the static path
from the Load dialog is not traced. (`TOWN-565`)

### Statue star and crowd

The star loader binds nine 64×44 `Town/stars/S00..S08.bmp` pictures at `+1ac`,
initializes current `+1c0` through `-1→0`, and stores S00 in selected pointer
`+1bc`. That pointer draws at view-relative `(340,288)` whenever non-null.
Selector 16 ORs bit `10h`; the admitted hub then advances S01..S08. A step
beginning at current0 conditionally requests `Stars.wav`, repeat0. The step
reaching current9 hides the pointer and clears the bit; it does not wrap.
(`TOWN-418`)

Each terminal star call increments process-static `L11528`. On the tenth it
resets current and the static to 0, but still ends hidden; a subsequent selector
arm begins the visible sequence again. Entry independently restores S00 and
does not directly clear that exact static. Thus the star is rearm-driven, not
an autonomous cycle. Alias/bulk reset and physical pointer delivery remain
Unknown. (`TOWN-419`)

Crowd has no reached paint/progression owner in the bounded 39-function town
range. Entry loads `Crowd.wav` at `+74` and conditionally requests repeat1;
reload, leave and destruction reach detach/release/zero cleanup. This is a
bounded sound-route result, not a whole-image absence of a visual crowd.
Bird and star share only the admitted hub after separate activation; crowd
bypasses it on the measured route. (`TOWN-420`) No node path of either root
contains the stem `crowd` except the sound, and the `TownBirds` directory holds
41 nodes in nine groups; a crowd under another name is not excluded.
(`TOWN-496`) Every direct call through slots `0x18` and `0x38` in the town
range is one of 18 sites, and no other town-range routine on the painter route
calls those slots; the hook's child walk paints the tip popup child
(`TOWN-208`), which was not examined for a crowd. A crowd drawn inside a named
picture or through another slot is not excluded. (`TOWN-497`) The 462
undisassembled bytes of the town range are padding and four switch tables, and
the range's child widgets and helpers hold no sprite draw. (`TOWN-507`) None of
the 42 pictures under `interface/town` shows a crowd: `townmain.bmp` is an empty
square with a statue. The 41 `TownBirds` sheets show single figures, carts, birds,
a door leaf and one pair of guards; not every frame was looked at. (`TOWN-714`)

For mouse-family routing, a non-null `control+34` handler bypasses the child
broadcast, including after a zero return. Zero still permits the final vtable
slot decision. With a null handler, the broadcast runs. The keyboard `+38`
path differs: a zero handler result permits a child broadcast. This corrects
the identical-fallback clause of `TOWN-211` (partially retracted). (`TOWN-406`)

## Limits

Complete residence behavior depends on event delivery. No static conclusion
here proves that a stationary physical pointer receives no updates. Frame and
latch persistence through focus changes, screen reuse, untaken indirect calls,
or changing gate availability is not closed. School interiors are outside this
contract. (`TOWN-399`, `TOWN-402`, `TOWN-403`)

The room figure and popup routes assume the enumerated constructor/enter
children and no capture child at the press. The merchant's live prompt
rectangles and children added by other paths remain Unknown. The guard-store
closure leaves ten stores unattributed and does not exclude code-pointer or
bulk-copy paths. Guard audibility is conditional on timing and a successful
audio request; OS-side pointer messages remain Unknown.
(`TOWN-479`, `TOWN-480`, `TOWN-481`, `TOWN-482`)

## Tavern interior draw and clocks

The central child owns four interior sequences. Its painter first draws
`CenterArea.bmp`, then candle and cauldron, then a mode-selected tender episode.
Coordinates below are relative to the parent origin. Each sequence stores an
index at `+18` and a cached picture pointer at `+14`; drawing uses the pointer,
not a fresh index lookup. Loaded pointers must be non-null. (`TOWN-407`)

| series | child offset | loaded files | position | progression when the central painter runs |
|---|---|---|---|---|
| Candle | `1dc` | `candle/t0000..t0009.bmp` | `(160,48)` | Draw current, then share the strict >100-ms gate with cauldron; `(index+1) % (count-1)` visits 0..8. (`TOWN-408`) |
| Cauldron | `20c` | `cauldron/t0000..t0020.bmp` | `(420,160)` | The same admitted step visits 0..19. Neither series selects its last loaded entry through this cycle. (`TOWN-408`) |
| Tender breath | `23c` | `tender/breath/br0001..br0024.bmp` | `(240,152)` | Mode2 draws before one strict >83-ms forward step. Completion clears mode/index but retains the last cached picture. (`TOWN-410`) |
| Tender drink | `26c` | `tender/drink/dr0001..dr0040.bmp` | `(240,152)` | Mode1 draws before a bounded forward/reverse step. The top step immediately reverses to index 38; reverse completion at 0 disables the episode. (`TOWN-411`) |

Tender delay is `3000 + rand()/16`, range 3000..5047 ms from the measured
15-bit random result. Strict elapsed >delay arms mode 1/direction 1 for odd
delay, or mode 2 for even delay. That test does not require idle mode. The
>83-ms tender gate resets the same tender timestamp after one step; completion
chooses the next delay. Mode0 draws neither tender series. These are conditional
gates, not measured frame rates or uniform random probabilities. (`TOWN-409`)

Two consequences matter. A long paint gap can rearm a descending drink toward
ascent. A completed breath retains cached `br0024.bmp` while its index is 0;
the next episode first draws that cached last picture and then selects
`br0002.bmp`, unless a reload or another writer intervenes. No catch-up loop
is present in either measured animation gate. (`TOWN-408`, `TOWN-410`, `TOWN-411`)

## Tavern roster grid and number grouping

The roster child fills 18 rects of 48x64 in its constructor, bottom row
first. List position `i` is column `i%6` and row `⌊i/6⌋` counted up from the
bottom: `x = 176 + 48·(i%6)`, `y = 480 − 64·(⌊i/6⌋+1)`. Paint and hit test
address the rect at `0x60 + 0x10·i`. The ÷3 slot formula `TOWN-065` published
is retracted. — TOWN-467

Mercenary cells come first and talk-only cells after them; the hit test covers
both halves and stores the selection. The bound below which a selection is a
mercenary is the mercenary count, not the `InnNPC` size. — TOWN-468

Nineteen call sites in nine routines group a decimal string with commas: the
character generator's remaining points and stat cost, the hall of fame score,
the tavern button values and mercenary price, one item-grid money cell, the
shop grid quantity and price, the shop button values and the school widget
values. Grouping inserts `,` before each three trailing digits and keeps a
leading `-` or `+` without a comma after it (`-1000` → `-1,000`, `-999` →
`-999`). The tavern pool count, the hall of fame rank and the generator's
`"%s = %d"` text are drawn ungrouped; the character/unit panel calls no
grouping. Whether a second grouping routine exists is Medium. — TOWN-469

`graphics.res` ships 28 inn sheets per root: `HeroFighter`, `HeroMage`,
`Unit1`..`Unit15`, `Unit29`, `Unit30`, `Unit32`, `Unit41`..`Unit44`,
`Unit52`, `Unit61`, `Unit62`, `Unit64`. The sheets above 15 are keyed by npc
id; that 29, 42, 43, 44 and 61 serve talk cells is Medium. — TOWN-470

## Tavern lifetime and sound boundary

Entry reloads all four arrays and resets each index and cached picture to the
first entry. Timestamps, mode and direction reside at static addresses, not in
those arrays. (`TOWN-412`) All 40 references to that block belong to the central
painter, and neither entry nor leave resets it, so the clocks, mode, direction
and random delay last from visit to visit. After an absence longer than the
delay the first paint can start an episode (Medium). (`TAVERN-103`)

In one EN run the innkeeper went on with his interrupted episode at the next entry, and after an absence longer than
the pending wait started a new one at once (TAVERN-125, Medium).

Leave deletes the pictures of the button panel, the centre child and the left
panel, empties the centre child's arrays, then empties the four series and sets
each index to -1. It writes no
selection and no clock. (`TAVERN-105`)

Conditional requests are steam (>10000-ms separate clock), chair and
`Town/Shop/Breath.wav` (breath arm), drink (index 30 on every paint, either
direction), glotok (reverse completion), water (parent own-paint, repeat1),
and enter (entry, repeat0). Other named requests use repeat0. A non-null sound,
status-zero result and further audio-buffer gates are required. Request
sites do not prove audible playback. (`TOWN-413`)

The local painter is time-driven; its rate in play is not measured. The
selected-character preview is outside this contract. (`TOWN-414`) The centre
child is painted by the parent's paint, which walks its children. The inn
repaints itself on `402h` only while the campaign `+3dc` dword is 4, so an open
panel stops that route; a repaint of the root view still paints the inn.
(`TAVERN-102`) The party pickers and the centre child's click and double click
change the selection, the hire flag and totals, the heard list and the caption. No callee
that was read writes the series or the clocks; the absence is Medium.
(`TAVERN-104`)

## School training presentation

The four `movies/training/{mage,fighter}/{m,tr}` BMP series belong to the
school-room object. The school loader calls the only direct family loaders:
mage `tr0000..tr0022` fills pointer array `+e4/+e8`, mage `m0001..m0011`
builds sequence `+164`, fighter `tr0000..tr0018` fills `+198/+19c`, and
fighter `m0001..m0009` builds sequence `+218`. Both shipped roots contain
these four gapless groups, 62 BMPs per root. (`TOWN-427`)

The room painter gives each class one lower-area anchor. The mage side is
room-relative `(0,200)` and fighter side `(320,200)`. On each side an active
`m` bit selects the sequence's cached picture; otherwise the current `tr`
picture is drawn at the same anchor. The modes replace one another; they are
not layered and are not a separate movie surface. (`TOWN-428`)

| family | activation | admitted progression | terminal behavior |
|---|---|---|---|
| Mage `tr` | entry/current-class transition, bit 1 | one modulo-23 step under strict elapsed `>83` ms | wrap to index 0 clears bit 1 |
| Fighter `tr` | entry/current-class transition, bit 4 | one modulo-19 step under the same gate | wrap to index 0 clears bit 4 |
| Mage `m` | idle side, strict elapsed `>3000+rand()/10`, bit 2 | forward indices 0..10; terminal cached 10 hold; reverse starts from index 8 to 7 | reverse terminal 0 clears bit 2 before the `m` draw |
| Fighter `m` | independent idle side, same delay shape, bit 8 | forward 0..8; terminal cached 8 hold; reverse 7..0 | reverse terminal 0 clears bit 8 before the `m` draw |

`tr` starts after a class change and participates in the pending-transition
input block until its counter returns to zero and the column reaches that
class endpoint. Mage index at least 5 can start column step+1; fighter index at
least 6 can start step-1. Those starts conditionally request
`SFX\Town\School\Rotate.wav`. (`TOWN-429`)

Each idle armer requires both the `tr` and `m` bit for its own side to be
clear. A busy side refreshes its timestamp. With the accepted 15-bit random
result, `3000+rand()/10` spans 3000..6276 ms; the comparison is strict.
Arming sets direction 1 and sequence index -1. The shared paint gate admits at
most one step per side and has no elapsed-time catch-up. (`TOWN-430`)

At mage `m` ascent completion, the direction changes to reverse and samples
hold threshold `((rand()*20)/0x7fff)%20 + 20`, range 20..39. This is not
`20+rand()%20`, and no uniform distribution is established. The sequence
index is then set to 8 while the cached pointer remains terminal index 10. The
terminal stays selected during hold; the first reverse selection is index 7,
so return omits indices 9 and 8. Fighter samples the same threshold, retains
index 8 at its terminal and reverses normally to 7. An active same-side `tr`
forces an ascending `m` toward reverse rather than instantly removing it.
(`TOWN-431`, `TOWN-432`)

Entry rebuilds both sequences, resets the local flags/counters and primes the
two `tr` pointers at index 0. Leave and destruction call both family cleanup
routines. The idle clocks, random extras and hold counters are static state
and are not explicitly cleared by the read lifecycle bodies; alias writers
remain Unknown. (`TOWN-433`) The town, school and shop views are built once, with the main window, and deleted when it closes;
a new game, a load or a visit builds no other. (`TOWN-730`)

The room painter consumes the school object's fields. No direct `m`
arm/step/draw body requests a sound. Computed filenames and targets, other
school audio paths, delivered paint cadence, visible output and audible
results remain Unknown. — TOWN-434

### Records sent for a paid step

A paid step sends the new purse total and then the actor's state record; on that actor's first send to the Player, effect
records `0x88` and a record `0x74` can follow. No text post was found in the server's calls read (Medium), and a refused
step sends nothing. The client's purse arm writes a line only when the total rises; the client arm of the state record was
not read. — TOWN-690

In one EN run a refused purchase, training step and hire entered neither message-line post; pictures 0.7 s (purchase,
hire) and 10.5 s (training) later showed no text, and the shop panel already showed the negative total (SHOP-275,
Medium).

## Tavern initial selection boundaries

An empty collected mercenary list sets the inn's selection to -1. Its direct
activation caption call and paint-time price refresh contain signed upper-bound
checks that do not exclude this negative index. The local condition is High;
preservation across intervening UI/resource calls is Medium. A nonempty NPC
list does not change the measured empty-mercenary selection store. (SAV-929)

Initial party selection is separate. Its helper returns the first primary
party index with bit 0x20, or -1, and activation then indexes the party array
without checking that sentinel. A live marked party entry is therefore an
additional local prerequisite. (SAV-930)

Native click continuation, resource lifetime, first paint and first-failure
attribution remain Unknown. — SAV-932

## Game Options consumers

OK exports the tested Game Options values; Cancel alone leaves them unchanged.
Smoothing, Shadows, Lighting and Animation have distinct flags. Committing
Animation off also turns Lighting off. The global AutoCasting control emits
an autohealing mode command, separate from selected-spell autocast.
— TOWN-OPTIONS-457

Autohealing modes No/Standard/Often (0/1/2) set mana-floor percentages100/50/0.
The actor floor is truncated maximum mana times percentage divided by 100.
The recovered heal request requires current mana strictly above the floor;
equality does not pass. Direct percentages3..100 are accepted by the command;
invalid values leave the prior percentage. Complete targeting and scheduler
rules remain separate from this threshold. — TOWN-AUTOHEAL-458,
SAV-PLAYER-028, HERO-MP-006

Shadows gates the named unit shadow pass without suppressing its body.
Lighting gates the named dynamic-light body independently of day/night.
Animation off freezes the tested scenery frame at 0. These are bounded
consumers; the full water, town, interface and moving-actor populations remain
Unknown. — TOWN-GRAPHICS-459

In the recovered backpack painter, Smoothing enables `spritesb.256` after
its `sprites.256` base. Opaque indexed boundary pixels half-mix destination and palette colours
in the original 16-bit surface, masking each shifted half before addition:
mask 0x7bef for RGB565 or 0x3def for RGB555. Clipped pixels remain untouched.
This is an extra sprite pass; native complete-screen equivalence and coverage
of every drawable family remain Unknown. The painter pairs the overlay draw
`vt+0x34` with the five-argument base draw `vt+0x18` (`SPR256-077`), so
`SPR256-OVL-014`'s `vt+0x14` pairing is narrowed; that claim's no-path-read
clause is superseded. — TOWN-SMOOTH-460, SPR256-OVL-014

## Tip popups

Each locale ships 20 tip nodes in `main.res`:

- 11 under `text/tips/`;
- `text/battle/m10/tips01..07`;
- `text/battle/m20/tips01..02`.

`patch.res` holds none. Every popup text is one of these nodes. The text-node
reader has 16 call sites: 11 read tips and 5 read the title, briefing map,
help, objectives and documents. — TEXT-111, TEXT-112

`TipsMode` is one process-wide word. Its default is 1. It is loaded at
startup from `HKLM\SOFTWARE\1C\Allods` value `TipsMode` and saved there. After
the startup load, only the popup checkbox and Game Options OK write it, and no
SAV holds it.
It gates every tip construction and every tip step. It does not gate the
`shop2` retext or the detailed-page skill cycle. Clearing it deletes no open
popup. — MENU-135, MENU-136
On Windows of the NT line the tips word does not survive the program: the key is opened for reading only (Medium: rule of the system). (MENU-135)

Seven sites construct the one popup class, each with a literal rectangle.
The panel keeps that size. Its list, Close and checkbox are laid out from the
panel size, and its text is `font2` wrapped at the list width. Close posts
`45ah`. The campaign arm deletes the mission popup (child `10h`) when one
exists; otherwise the owner deletes its own popup. A mission end and a LOAD leave
an open mission popup in the map view (Medium), where the next Close or tip
deletes it; SAVE leaves it too (Medium). At 800x600 and 1024x768 a popup keeps
its size and shifts with its page by (80,60) or (192,144) (rectangles Medium).
The mission popup stays at (10,20). The list shows as many 12 px rows as fit;
later rows are not drawn, and the popup has no scroll bar. Of the 40 shipped tips
only RU `town.txt` is cut, 11 rows of 13 (counts Medium).
— MENU-137, SESS-259, MENU-370

In one EN run at 800x600 the seven tips stood at the stated rectangles, and EN town text took 11 rows (MENU-435, High
for the places).

In EN runs an open mission tip stayed on screen over a SAVE and a LOAD of one process and over a mission end; a LOAD
in a new process showed none (SESS-309, Medium).
With such a tip open and out of sight, the first press on Close in the town deletes it and leaves the town's tip; the second press closes that one (MENU-770, High / Medium).

The town, tavern, school and shop build their popup at every room enter while
the flag is set. No latch exists, so a closed tip returns at the next enter.
An enter with the flag clear deletes a leftover popup. The shop replaces
`shop1` with `shop2` at most once per activation. It does so on its idle
message, when the tray getter returns nonzero, without reading the flag.
— TOWN-516, TOWN-517 The getter is the entry count of the trade table's list, and
the check waits while mask 8 of the campaign `+3dc` dword is set, as it is while a
panel is up; a film and message `443h` set it too. — TOWN-716

A mission tip shows when a dialogue closes on its last page and its shown part
carried `tips=N`. The dialogue posts `45bh`. While the flag is set, the
campaign arm reads `m<mission>\tips<NN>.txt` into popup `10h` at
(10,20)-(370,188), replacing an older one. The shipped tags are 12 blocks per
locale, in m10 and m20 event nodes. Fire-once triggers post them: m10 at
mission start, at the sack cell, at the rogue, bee and ghost kills, and near
the woman and her destination; m20 at start and at the squirrel kill. The
trigger latch is in SAV, so a tip shown before SAVE does not return after
LOAD. A missing tips file leaves an older popup in place and opens none.
— TRIG-TIPS-087, TRIG-TIPS-088, MENU-306

The popup's one sound is `click01.wav`, requested when Close is pressed, by
the shared click routine at priority 220 with no status check. The release
that posts `45ah`, Enter, the check box, the list, opening and the `shop2`
retext request none, the virtual slots of the window, its list and its check box
included (High). Every press of the base button class and of the town menu's table
(reached from the statue) requests the same file, and (Medium) so does a press
of two more tables that reuse its press slot. — TOWN-547 (amended), TOWN-548

## School idle slot and speech boundaries

Idle shine draws into a slot rectangle with the school origin added.
Mage uses its raw cycle counter for state, picture and rectangle; it discards
the permutation return. Fighter uses the permutation minus one. Both tables
are `(1,2,4,3,5)`. The initialized second mage rectangle has height -16;
later writers, negative-height handling and final native geometry remain
Unknown. (`TOWN-541`)

The two clocks have distinct roles. Below 500 ms of clock A, processing returns
and refreshes clock B. A marked slot resets both clocks; a remembered slot
seeds the next counter. Drawing requires the class column endpoint and a
non-null tip child. After draw or its local skip, elapsed B strictly greater
than 300 ms advances the counter once. The 500 ms cycle-period clause of
TOWN-500 is retracted. The clocks and the counter are process statics that no
visit resets, and the routine runs once per yard paint. Native paint cadence
remains Unknown. (`TOWN-542`, `TOWN-500`, `TOWN-729`)

In one EN run the school painted its yard once per idle call and called the shine once per paint, 1241 to 1766 times a
second under one breakpoint each; the unloaded rate was not read (TOWN-751, High for the ratios).

Shop and school select the same two caption colour objects and block 0.
Each mode-4 object contains 16 blocks of 256 words; source records have
stride 4. The initialized source law and conditional divisor are established,
and the glyph word selects the block. A fully inked caption pixel is
RGB(185,159,73), or (255,255,116) on hover, before packing, with no shadow.
(`SHOP-130`, `SHOP-248`) In the character generator a pressed and hovered
command button draws its on picture and its caption one pixel lower in the
hover colour. (`TOWN-726`)

The reset writes 1 to 30 speech-latch dwords. Each of two constructors calls
it once; one session-child stream path also calls it. The double-call clause
for one constructor in TOWN-502 is retracted. The child path is the load of a
campaign record. A new game in the same process resets no latch (Medium), so a
speech used in one campaign stays used until a save is loaded or the program
restarts; alias writers are open. The school view is built once, with the main
window. (`TOWN-543`, `TOWN-502`, `TOWN-702`, `TOWN-730`)

The handler reads the skill byte after training-command return. Its tiers
are 0..20, 21..50 and 51..255. A clear speech latch still reaches the common
teach.wav request. The paid-step completion clause of TOWN-502 is superseded:
the command is only queued at that moment, so the tier follows the skill before
the step (`TOWN-702`, Medium). Latch arithmetic aliases several class/tier combinations
and can address one dword beyond the reset's 30 positions: the mage's master
speech of the fifth skill. That dword lies behind the requested object size and
no store that sets it was found (Medium), so the heap decides its value. Zero there means
the speech is never heard; any other value means once per process. It read 0 in three EN starts under
a debugger with its heap fill off, and a lesson then skipped the speech; a normal start was not read.
(`TOWN-544`, `TOWN-502`, `MENU-436`)

In one EN run a speech latch cleared in one campaign was still clear in a second campaign of the same process, with no
LOAD between (TOWN-752, High for the words).

## School Exit caption and lit rows

The Exit string is purse minus the selected price, a signed decimal with no
clamp and comma grouping; Train shows the price. A purse below the price puts
a negative decimal into the Exit string, and the button paint chooses its
colour object and picture without reading the sign; the drawn caption is
Unknown. The Train release then returns without a request or sound. A price
of 0 or less also refuses. A purse at or above a positive price shows Exit 0
or more, and Train sends the `0x3d` training request, the `teach.wav`
request, and the trainer speech request while its latch (`TOWN-544`) is set.
(`TOWN-563`)

With the purse -100 the Exit string is `-100` with no selection and purse
minus price with one, grouped with the sign kept (`-670` for price 570,
`-1,100` for 1000). It draws in font 4, whose record 13, the byte `-`, is a
nonblank glyph of advance 4 in both roots; the mission pack readout draws
`-100` in font 2, whose record 13 is nonblank as well. A shop buy of an item
priced 10 does not complete: the client refuses it with nofit and sends no
`0x33` (`TOWN-615`, High as code; Medium for the drawn picture and the client mirror, `TOWN-616`).

Each skill row has a state: none, selected, hover, or selected and hover,
drawn as no picture, `on`, `shine` and `shine_on`. A pointer message inside
the view, while the timed block word is 0, clears every hover bit, then
marks the row under the pointer; two full resets clear every state; a
press toggles selection on that row and clears it on the others. With the
cursor elsewhere a row is lit only when selected or when it is the idle
shine row of `TOWN-541` and `TOWN-542`. Skill level, price and purse do not
reach the row paint. A hover bit left while the cursor moves onto a child
control remains Unknown. (`TOWN-564`)

## Tavern campaign candidates

Main-record load supplies new InnNPC/InnMission pairs before aging and erasing
old side records. Normal inn exit removes an accepted pair separately; side
completion supplies no explicit reinsertion in the read body. Arbitrary record
deletion and complete town LOAD continuation remain Unknown. The fresh table
has 22 pairs, not a proof that all cells draw in every state.
— TOWN-569, TAVERN-ACCEPT-041, TAVERN-PEOPLE-044

The read side-completion route applies its unlock while retaining the current
main chapter. The next tavern activation can expose a type already named there,
with positive pool. Native journey remains open.
— TAVERN-UNLOCK-043 The unlock comes before the routing, so `AutoGetMission`
and the town return change only when the next inn opens. The last-mission arm
makes no unlock. — TAVERN-106
Side mission 41 adds type 10: chapter 40 then offers 14, 6 and 10, chapter 50 offers 14, 6, 10 and 13. (TAVERN-UNLOCK-043)

The tavern left panel blits its stats bitmap at the panel origin and its picture
bitmap 238 px below it at 640x480 (Medium by origin); the routine draws further
pictures whose destinations are Unknown. — TOWN-583

The centre paint ends with keyed 16-column strips: `LUOver.bmp` (16x238) and
`LDOver.bmp` (16x242) at x 160, rows 0 and 238 from the parent origin, and
`RUOver.bmp` plus one of two shared pictures at x 464. `CenterArea.bmp` (320x480)
and the candle are drawn earlier at x 160. The left panel's figure picture is a
keyed 160x240 blit at `(x+11, y+240)`, reaching x 170; the order of the two
sibling paints is Unknown. — TOWN-605

Of the 18 published rectangles silent on their coordinate space, 13 are parent-,
widget- or page-relative and equal the screen only at 640x480 or after a named
offset (the tavern tip popup lands at `(160,0)-(472,200)`, the character
generator's at `(160,280)-(472,480)`), 3 are absolute screen, 1 (TOWN-233, amended and partially retracted) is
split between an absolute and a parent-relative child, and the tip
popup's three controls stay Unknown. The tavern centre and button panels add
their parent's origin in one hop; the precreate stage is built at the page
rectangle `((screenW − 640)/2, (screenH − 480)/2)`. — TOWN-606

A mission scroll card stacks a top piece, record `+0x20` middle pieces and a
bottom piece. The title is drawn at the middle of the first middle piece, 2 px
low (Medium: text primitives unread), with no trailing-byte test; the text rows
are drawn only when there is more than one middle piece, centred (Medium) in the
record's second rectangle one font height apart, each row losing a trailing CR
(Medium). — TOWN-607

## Paint order against the mission

The EN and RU `rom.exe` images are byte-equal, so the mission listings hold for
both (High; data files of the RU install were not compared). Town rooms follow
the same list rule (Medium, composed from older claims; no town room was read
here): a view's own content, then its children in list order, then a present of
its rectangle; a shown panel darkens and covers both screens alike. The
differences, from older claims: no town room was read to use the mission's map
frame routine and each room has its own painter; the world map repaints on
`0x402` at most once per 100 ms; the tavern, town and school popups are room
children rebuilt at every enter, the shop popup is `0x3f3` under the merchant
panel, the mission tip a map view child; and when bit 1 of the session word is
set the spellbook hangs under another parent (that this bit is the town was not
read). Medium: whether a room repaints on each `0x402` was not read. — TOWN-618

The school room's painter draws the strip x 464..479 beside the class widget before its children: `inn\RUOver.bmp` (16x238)
at (464,0), and at (464,238) `HumanBackL.bmp` (16x242) or `TextBackL.bmp` (16x242), chosen by `L20656` and drawn only when the room's `+0x68` is nonzero. In the tavern the
centre child draws `RUOver.bmp` at x 464. — MENU-268

The pre-create page is a child of the root with origin ((W-640)/2, (H-480)/2); its tip popup is the page's child at
(232,0)-(640,136) relative to it. — MENU-273

## School entry, generator stream, ids and sack timing

School entry sets the `Command1` latch and backdates the wait stamp by 1,000,000 ms. The first eligible paint therefore starts
`Command2` and a fight. The wait is drawn at entry and at each fight start, the fight length at entry and at each fight end. The
yard is painted at most once per idle call of the program, and not while a dialog is open; that rate is Unknown. (`TOWN-678`)

The town shop is generated before the town is entered. After the load of a town save the last seed is `timeGetTime` of the new
server, followed by one draw for each saved unit (`SHOP-547`). After a mission no seed was found (Medium), so the generator continues the running random stream, moved by the draws
of the world map's music. (`TOWN-679` as amended, partially retracted: it had named
`time(0)` for the town save; Medium for the draws and the absence of a seed)

Town units take the lowest free id of the one id bitmap the process has; the inn rebuild frees and retakes ids. A map node with
opcode `0x10003` names a group key, and the first match in player order wins. (`TOWN-680`)

A sack can reach a cell between two slot calls of an actor there. (`TOWN-681`)

A picker step to a hero of the other class sets a marker. The yard paint uses it once, more than 200 ms after the step and with the
column at rest, to start the turn, and then clears it. In the town the idle routine sends one repaint message per call with no
timer; the number of calls per second is Unknown. (`TOWN-703`)

A shop or school offer is shown once. The entry shows the first element of the chapter's list and removes it, whatever the answer;
the next entry shows the next element. The chapter load fills the lists from `ShopMission` and `TCMission`. (`TOWN-704`)

The screen word `+0x3dc` is 0 in the town; each building sets its own bit and its close clears it: shop 1, inn 2, world
map 4, school 5. `inn_ssi.wav` belongs to the credits screen (bit 6), not to the inn. — MENU-322

Every town and tavern sound effect ends in one request routine. The music does not pass it. The routine is silent without a sound device, a loaded file, a free copy of the
sample or a channel of lower priority. The crowd loops at priority 0x80. What is heard remains Unknown. (`TOWN-731`)
A device that does not open is reported in a box; the start routine has three calls, so the box can come again (Medium). (`SESS-333`)

The school ignores presses in the class panel while the word `+0x328` is nonzero. The painter sets it when a requested class change
starts, more than 200 ms after the stamp `+0x340`, and clears it when the figure and column animations have ended. (`TOWN-738`)

World-map scrolls stand from x 4 in steps of 166. The town card is drawn last at x 520..640 and covers part of the fourth; a fifth stands at x 668.
A card unrolls whole under the pointer, and the last card wins an overlap. The unrolled height is trunc(rows * fontHeight / 16 + 0.9) + 1 middle pieces of 16 pixels.
(`TEXT-328`)

The town card's title is `sites.txt[0]` and its row is global slot 261. (`TEXT-327`)

One mission card at left edge V: rolled rectangle (V+4, 0)-(V+154, 40), unrolled part (V+8, 28)-(V+158, 12+16n) with n middle pieces. The title comes from
`title.txt` without its last two characters. The text is `briefmap.txt` wrapped to 150 pixels, one array of rows in one rectangle, plus a payment row when the sum is not
0. The town card has n = 2 and the rectangles (520, 0)-(640, 40) and (524, 28)-(631, 44). (`TEXT-338`, High / Medium)

A route's pixel list holds the start node, the corridor pixels and the end node. The walk tries neighbours x-1, x, x+1 and inside each y-1, y, y+1, and
ends at the first other node pixel. (`UNIT-724`, partially retracted: what follows a branch without a node)

A walk follows one chain and never goes back to an earlier pixel. Where no free neighbour is left it ends without a node. The builder then keeps the list and starts
the next walk from the same node, so the pixels of the dead end stand in front of the next segment. The shipped map has two such segments of 90. The builder goes to the
next node when the list holds the node alone. (`UNIT-733`)

A segment is start node, the listed pixels of one or more walks and end node; the search adds the list's count (`TOWN-802`). A node shared by two segments counts twice
and stands twice in the route.

## World-map entry at the city and the route

At MapPoint 0 the entry lists the latched missions as scroll entries and builds no route. A click or the mission's end builds one. It is walked at once and drawn with a mark at every eighth point. (TOWN-788, High / Medium)

On the way to the city the client sends record 0x3f with two dwords. The server uses the second for the new shop stock and does not read the first. (TOWN-788, High)

In one EN run the star of the statue played once, nine pictures 70 ms apart, at the first rest of the pointer. It did not start again in 30 s, nor in 45 s of a
second rest. Fewer than ten terminal calls were made; the replay after the tenth was not reached. (TOWN-419, Medium for the run)

With the mouse at rest a mouse-move message still comes 1 to 4 times a minute through the queue, with the same point. None of twelve logged window calls was made; the sender is Windows (Medium). Each one is a step of the statue without a picture once the star
has played. (TOWN-826, TOWN-1009, High / Medium)

EN run: Close takes away the tip of the school or the inn, not the town's, which stands again on the way out. The room's tip was back at the next entry; the box
for next time was not changed in the run. — TOWN-806 (Medium)

## World-map right button and sounds, keys in the school and the town (first game)

A right press inside one 10x20 zone of the world map empties the region hover text until the right button is released. Nothing is drawn and no list is
shown. No write of the zone's place was
found; where it lies is Unknown. (TOWN-814, High / Unknown)

`ScrollUp.wav` is requested when the pointer opens a mission card and `ScrollDn.wav` when it leaves the card. While a route is walked `Point2.wav` and
`Point1.wav` follow each other. A sample that still sounds is not restarted; leaving the map stops all four. (TOWN-815, High / Medium)

Escape leaves the school at once and without a question. An unpaid choice is forgotten and costs nothing; bought training stays (Medium). No other key
acts in the school view. Space can turn the open tip's check box (Medium). (TOWN-816, High / Medium)

The town picture takes Enter without an action. Tab and arrows only move the focus between a hidden button and the tip window. No building opens by a key.
The tip window passes no key-down to its children, so Enter does not press its Close; a typed Space still turns its check box while the box has
the focus (Medium). (TOWN-817, TOWN-207, MENU-124, High / Medium)

- First game: no found code sends or posts 0x200. The one game `SetCursorPos`, `L25035`, runs only after a received 0x200, and no found call on the town's idle path moves a window or the pointer. A late one is Windows' own (Medium) (TOWN-826, High / Medium, amending TOWN-750).
- First game, talk window: each turn first stops the old voice; Enter and Escape turn like the button; the turn after the last page stops the voice and closes. A close by another way would leave the voice playing (Medium: none was found) (TOWN-867, High / Medium).

## Unread routines of the client, third part (first game)

- First game global map: each opening reads its 12 pictures, sounds, route matrix, titles and marker pictures anew; closing frees them. Old cards go at the next opening. The places are read at the start of the program and in one message arm (TOWN-842, High / Medium).
- First game: the lists of side missions, documents, markers and window pictures have no largest number of entries. They grow by an eighth, 4 to 1024 places at a time. If memory is refused an error is thrown and the old entries stay (Medium: the handler at run time); that it ends the game is Medium (SESSION-440, High / Medium).
- First game, Inn: its windows are made once per run; at each entry pictures, sounds and lists are made anew and the first cell is chosen. The last figure picture stays with its name (Medium) (TAVERN-197, High / Medium).
- First game, main menu: the picture and the lit button are painted only while the screen word is exactly 0x80. The press and release slots do not test the word (MENU-639, High).

## Unread routines of the client, fourth part (first game)

- First game global map: a route passes no place twice. If no chain of roads joins two places, the route is empty: no dots, no moving mark, no arrival; the card stays chosen. The lists have no size limit (Medium). Shipped pairs: not checked (TOWN-857, High / Medium / Unknown).
- First game page before the character generator: the choice changes on the press, not on the release, and also when the held button is dragged over a picture. Off all pictures the pointer mark goes and the choice stays (TOWN-858, High / Medium).

## Unread routines of the client, sixth part (first game)

- First game: without a capture a pointer event goes to the first child whose area holds the point and to no second one, even after 0. The owner's handler comes next, so the map scrolls under the pack while the right button is held (MENU-636, High).
- First game hero name field: every accepted letter and every Backspace plays one sound, Letter1, unless it still sounds. Letter2 and Letter3 are loaded and never chosen ("never": Medium) (TEXT-391, High / Medium).
- First game: each new campaign begun in one run appends the places of `GlobalMap.reg` once more; the marks, hover and clicks take the first copy, so nothing changes on the screen and a changed file needs a restart (TOWN-902, High).
- First game global map: mission cards are made anew at each entry. The last two characters of `title.txt` are always cut. A missing `title.txt` or `briefmap.txt` stops the entry: no card from there on (look after it Medium) (TOWN-903, High / Medium).

- First game: the school reads its 62 figure pictures from the archive at each entry and frees them when the player leaves (TOWN-907, High).

## Unread routines of the client, seventh part (first game)

- First game: leaving the network character page cuts its four sounds, as on the other pages. Accept and Cancel sound at the press and leave at the release, so a fast click cuts them (Medium) (TOWN-897, High / Medium).
- First game: the town and training pages free their pictures and sounds when closed and again at their end. Closing the training page frees the school view's too, closing the Shop the merchant view's (MENU-695, High).

## Dialogs, pages and settings of the client, unread routines (first game)

- First game, global map: on arrival the map closes itself within the same paint and then posts the start of the place. A click or key after that does nothing; one arrival gives one start (order of messages: Medium) (TOWN-932, High / Medium).

## Frame state checks

The dispatch guard checks the entire frame dword at +0x3dc for one. The second callback returns one when bit 3 is clear (MENU-322).

## ROM1 program paths

While the world map is open the player cannot save: the save key and the save dialog are refused
(High, MISSION-240). No other way to save during travel was found (Medium). A save holds no route
progress, so none is restored. (TOWN-124)

The 15 installed chapters in both languages have no offer shared across inn, shop and school within
a chapter. The sole automatic offer is 20 from chapter 10. So a mission already accepted does not
come up again in shop or school (Medium). (TOWN-704)

Each ordinary chapter adds at most one side offer. Age two removes an unfinished child. With the
main mission that bounds announced entries at three (High for ordinary play). Medium for reaching
three by carrying 31 into chapter 40 and accepting 40 and 41. (TEXT-328)

## Items used in the town (first game)

- First game: a carried Potion used in the town shop works at once and is deleted, also without a gain. Health and mana potions fill to the maximum. Body, Reaction, Mind and Spirit add 1 to the live stat, up to 50 plus its modifier. (TOWN-1013, High)
- First game: the gain of a stat from a Potion in the town goes into the town save and the next mission and stays. A timed effect waits in the town and starts to run in the mission with its whole time. Health and mana do not grow in the town by themselves; a recompute can raise their maxima above them. (TOWN-1014, High)
- First game: the inn, the school and the square give no way to take a carried thing in hand: no pack is shown and a worn thing cannot be lifted there. The figure panel never shows a hired man; his picture in the inn takes no click. A thing a map left in the hand goes to the own hero's pack at the first room; with a command armed it stays, and a figure there takes it. LOAD and the next mission empty the hand. (TOWN-1015, High / Medium)
- First game: a mouse release while the town or one of its rooms is up gives no order on the mission map. The page takes the pointer, and the map handler works only when the page word is 1. (MENU-774, High)
