<a id="session--the-games-own-lifecycle--specification-partial"></a>

# Session state, clocks and command dispatch

A session owns phase/screen state, two simulation counters and the command
pool. Map load and mission completion cross separate simulation and frontend
paths. — SESS-OBJ-001, SESS-CLOCK-005, SESS-CMD-008, SESS-HERO-014.
SESS-HERO-014's default-name array clause is superseded by SESS-DEFNAME-032
and SESS-NAMEGATE-033; its command and suffix clauses stand.

- First game: Ctrl with keypad plus alone starts the unlimited loop and Ctrl with keypad minus alone ends it; in the campaign, bare keypad plus and minus then change only the stored speed and its message (SESS-556, High / Medium).

The [trigger runtime](../trigger/format.md) defines script outcomes, and
[dialogue](../dialogue/format.md) defines the resulting panels. The network
client's complete clock and pre-create button rectangles remain Unknown.

## Defeat mode and stepping

Frontend phase (`+0x6bc`), local authority (`+0x6b8`), actual server mode (`+0x0c`) and
participant entry/join bytes are distinct. New/load campaign allocates with argument 2;
phase-3 authority starts pass 0, and phase-1 host start passes 1. Initialization writes
`server+0x0c = (arg < 2)`, but successful ALM load overwrites it from type-0 payload
`+0x70 > 1`. These stores reload the **global server pointer**: the map sub-object's
`+0x44` base adjustment does not apply to them (`SESS-MAP-010` (its own blanket "every other
displacement is 0x44 low" is retracted), `SESS-DEFEAT-064`).
All 28 maps per campaign root load zero. RU loose Horror.alm also loads zero; all 10 EN
loose maps and the other 5 RU loose maps load one. Save deserialization does not restore
this mode dword. Constructor-only and loose-map-equals-network rules are invalid.

With an active human participant, automatic reporter repair requires actual mode nonzero,
latch at least 2, entry-active byte `player+0x3f != 0` and signed primary HP below -53.
Joined byte `+0x3e` instead gates the primary-fall failure packet. Session opcode 5 clears
entry-active without changing the mode (`MISSION-DEFEAT-045`, `HERO-DEFEAT-136`).

Campaign idle skips stepping when phase is 2 and screen mask intersects `0x4008`.
Outcome panels set bit 8 without clearing the server run dword. Network authority/client
branches occur outside that campaign pause condition. The ordinary stepper's four callers
are paced idle, unpaced idle, phase-3 idle and bootstrap. A separate thread loop can report
too, but its launcher has no discovered incoming direct/stored reference. The optional
five-full-tick watchdog has independent `server+0x148/+0x13c` flags and calls placement,
not XP repair; nondefault runtime activation is Unknown (`SESS-DEFEAT-065`).

## Mission input ownership

The root input object is `campaign+0xcc`. Its children are the map `+d0`, then the fixed-width
right column `+d4`. The column's children are minimap `+d8`, command panel `+dc`, character panel
`+e0`, then the resolution filler `+e4`. Mouse dispatch goes to the capture object when one is
set; otherwise to the first child containing the point, with no bubbling after that hit. Keyboard
dispatch goes first to the focused child. This hierarchy, not independent hit tests, decides
precedence: a column click cannot reach the map; text entry suppresses map shortcuts; an Esc
popup handles Esc before the mission root (SESS-INPUT-037). Its former
inventory-parent clause is partially retracted; the measured inventory-open
parent is the map view (MENU-088).

Only map right down sets the engine capture object, for a right-button pan; right up clears it.
When marquee global `[L00210]` is zero, left down instead calls `R2110`, which reaches
OS `ClipCursor` with a computed map rectangle and establishes the marquee; another down while it
is nonzero is a consumed no-op. Left up closes the marquee only while the global is nonzero and
then calls `R0111`; its raw body adds `0x6c0` to the session pointer and passes that stored
rectangle to `ClipCursor`. It does **not** pass NULL, and neither left edge calls the engine
capture helper. An unmatched left up skips the close/hit/selection path, but the selected-item
handling located after that gate still runs. The command panel and minimap do neither. The image has no mission
`WM_CANCELMODE` or `WM_CAPTURECHANGED` handler, so an implementation must separately choose safe
handling for interruption before the normal left-up rectangle replacement and for external loss
of the right-pan capture, and record both as authored rather than as ROM1 behaviour.

The measured inventory-open route appends campaign `+e8`, the inventory grid, to the map view (MENU-088). The former character-panel parent clause of SESS-INPUT-037 is partially retracted; alternate attachment routes remain Unknown. Its physical left-up hit-tests through vslot
`+0x88`; with live grid content and a selected item at `session+0x3cc`, it passes that result to
vslot `+0xa4` and emits transfer `0x22/0x32` to destination code 2. A `-1` hit merges or appends
rather than cancelling. Physical double-click also maps the point to a cell. A regular item can
enter the character-panel Cast/transfer vmethod; a sentinel gold cell (`item+6 == 0xffff`) with a positive purse attaches the always-created Drop Gold dialog at
`campaign+0x10c`. That 296x168 modal takes focus. Its button left-up or Enter action emits item
opcode `0x23` at the current cell after subtracting the resolver-returned amount; cancel-button left-up or
Esc closes without an order. While attached, the root's focus/last-child rules give it precedence
over map shortcuts (SESS-INPUT-037).

The same grid's left-down handler scrolls one position through viewport-dependent left and right
edge strips. Its mouse-move handler begins a drag only with `MK_LBUTTON`, live content, no existing
selected item and a live-cell hit. Shift clear requests one regular item or 1000 gold; Shift set
requests the source stack's quantity. A successful gold selection debits the purse when the drag
is built. No command is emitted until left-up. Right down, up and double-click return consumed
without changing selection or issuing a command.

Drop Gold opening sets edit text to `0`; the later selection helper separately
tests existing selection and current-actor ownership. Its generic byte edit and
floating parse do not establish safe numeric validation (MENU-090, MENU-092).
MENU-088's explicit Backspace selection-reset clause is partially retracted;
the local branch changes text/caret without endpoint stores (MENU-091).
The modal's own Enter requests action, while a focused Cancel button consumes
Enter as cancel. Successful action changes client selected-object/purse state
before enqueuing `0x23`; modal cancel bypasses it. Full drag refund and native
delivery chronology remain Unknown (MENU-093).

<a id="the-one-thing-a-consumer-must-not-get-wrong"></a>

## State and identity

**There are two clocks, and every published "tick" belongs to one of them.**

- `server+0x04` — the **sub-tick**. Incremented once per `R0193`. Commands, the world
  update and every actor's `vt+0x18` run here. `R0547` measures against it; the actor's
  action deadline `actor+0x138` is in these units. Turn, step and the start of a swing store
  the clock plus a duration there; the three cast senders store the clock alone. — UNIT-535
  The number is raised before the actor pass, so a cast stores the number of its own sub-tick. The cast record is queued in that
  pass and leaves at the end of the sub-tick. — UNIT-661
- `server+0x00` — the **full tick**. Incremented once per **16** sub-ticks. Regeneration
  (`vt+0x14`), corpse decay, the shop restock divisor and the lose watchdog are filtered on it.

A consumer that treats the two as one will run regeneration sixteen times too often or the shop
restock sixteen times too slowly.

**Start values.** The constructor, the mission end and the fresh-map mission start each store 0 in
both counters; SAV LOAD reads both from the file (`SESS-084`). A mission whose map is loaded holds
(0, 0) before its first sub-tick on every route that loads the map: new game, town, world map and
mission-to-mission (`SESS-085`, `SESS-088`). LOAD keeps the file's pair and loads no map. `game9999.sav` is saved at (1, 0);
a defeat restart is probably a LOAD of it, but a restart through `R0099(0)` would give (0, 0), and
the caller of `L14116` that offers the slot settles which (`SESS-087`, Medium). The mission start itself runs the
first sub-tick, so the first playable state is one sub-tick later (`SESS-086`).

<a id="the-rate"></a>

## Tick rate

`campaign+0x3f0` = `1000 / R` milliseconds per sub-tick, `R` selected by `campaign+0x3f4 ∈ [0,8]`,
default **4**. A full tick is 16 sub-ticks.

| speed index | sub-ticks/s | ms/sub-tick | ms/full tick |
|---|---|---|---|
| 0 | 8 | 125 | 2000 |
| 1 | 10 | 100 | 1600 |
| 2 | 12 | 83 | 1328 |
| 3 | 14 | 71 | 1136 |
| **4 (default)** | **16** | **62** | **992** |
| 5 | 20 | 50 | 800 |
| 6 | 24 | 41 | 656 |
| 7 | 28 | 35 | 560 |
| 8 | 32 | 31 | 496 |

The pacing is a **deadline** loop with catch-up, so the figure is a ceiling. Under
`campaign+0x40c != 0` there is no deadline at all.

A LOAD of a local game runs one sub-tick before play and handles the client messages up to its closing message
(`SAV-1797`). A mission end keeps the server and each Player with `+0x28` = 0 and a name other than `Self`, and deletes the AI session and the map (`SESS-235`).
The effect walk of a sub-tick fixes the next node before it ticks the current one (`SESS-239`).

In one EN run nine SAVE and LOAD pairs went on from the next counter with mover bytes equal to those of the unbroken
run, for walking, turning, casting and resting heroes; the turn sent no new 0x6d (SAV-1879, High for these pairs).

A SAVE in the middle of a turn holds the facing reached (mover `+0`) and the facing wanted (`+1`). After the LOAD the turn goes on. An order given before the first sub-tick lets the server facing take one more step of the old turn (the drawn figure does not show it; one man, order behind him); then the man
turns to the new side from where he stands (SAV-2219, High / Medium). Stand Ground or Guard stops him a step on, on the server between two of 16 directions, while the figure keeps its built one; an attack on a man behind him first ends the old turn and its step (one LOAD; SAV-2223, High / Medium).

The campaign's end, seen in one EN run: the film of mission 150 (40.0 s), the credits (82.8 s) with the music `inn_ssi.wav`, the credits ending alone; the film was cut by a click in that run and ran whole (40 s) in another; then the hall of fame, which waits, then on Enter the
main menu. The credits need the LastMission word 1. Only the record of mission 150 holds it, and only the step to the next chapter loads it; with 0 the film leads to the world map (SESS-551, High / Medium;
SESS-260).

<a id="the-objects"></a>

## Object ownership

| Object | Where | Size | What it is |
|---|---|---|---|
| session window | `AfxGetThread()->vt+0x7c()`, = `app+0x1c` | `0x6d0` | the MFC main frame; carries the phase, the screen mask, the clock, the campaign state and the chargen inputs |
| server singleton | `[L00285]` | `0x174` | the simulation's own root; carries both counters, the participant flags and the difficulty (`UNIT-GATE-012`); [SAV](../sav/format.md)'s own "world" names this row, not the "world" row below (`SAV-657`) |
| world | `[L04624]` | `0xa4558` | built by `R0118` from the loaded map |
| session/AI | `[L00004]` | `0xc320` | built by `R0077`; carries the 50×50 diplomacy matrix at `+0xa9c4` |

<a id="the-session-windows-fields-as-far-as-read"></a>

## Session-window fields

| Offset | Meaning |
|---|---|
| `+0x1c` | `HWND` (also published to `[L06446]`) |
| `+0x3dc` | screen-state **bitmask**; bit 0 = a map session owns the frame and ticks; the whole word `0` is the town/home state (`SHOP-TOWN-023`) |
| `+0x3e4` | sub-tick phase 0..15 |
| `+0x3ec` | epoch, `timeGetTime` at the last phase-0 |
| `+0x3f0` | ms per sub-tick |
| `+0x3f4` | game-speed index, saved as `[GameOptions] Speed` |
| `+0x40c` | non-zero selects the unpaced loop |
| `+0x494` | hero class bits: **6 = mage, 7 = female** |
| `+0x4b0/4b4/4b8/4bc` | the four point-buy stats |
| `+0x4c0` | fifth chargen byte |
| `+0x4c4` | appearance index (low 6 bits of the wire byte) |
| `+0x548` | the mission record (`SHOP-MISSION-018`) |
| `+0x65c` | difficulty index 0..2 (`UNIT-GATE-012`) |
| `+0x660` | mission number; `% 10 == 0` is a main mission |
| `+0x66c` | accumulated play time, in **full ticks** |
| `+0x6b8` | this process owns the simulation |
| `+0x6bc` | phase: 2 campaign, new or loaded; 0 network client; 1 host that plays; 3 server (MENU-256); Game Options speed is locally disabled for 0/1 (MENU-147), and a mission start there sets position 4 (MENU-376) |

<a id="the-lifecycle"></a>

Phase 0 appears on the named transport setup/shutdown and shared menu-tail
writes. Phase 1 appears on transport-backed session construction. These local
paths do not establish complete player-facing phase names. The opening arm of
Game Options checks screen mask 1 and not the phase. — MENU-147, MENU-376

## Lifecycle

```
InitInstance              new(0x6d0) -> R0341 -> app->m_pMainWnd
                          campaign+0x65c = 1, campaign+0x3f4 = 4
logo / intro              R2036, R2035
chargen                   R0909 ("music\chrgen.wav")
                            precreate+0x1d0 -> campaign+0x65c   (difficulty 0..2)
                            precreate+0x1cc -> T[] -> <<6 -> campaign+0x494 (mage, female)
                            portrait arrows -> campaign+0x4c4
new campaign              R1382: campaign+0x6bc = 2, +0x494 = 0 | -female | -mage
create the hero           R0822  -> command 0x48 -> R0823
                            cmd+0x0f = appearance | classBits
                            "PC_Danath" / "PC_Naira" / "PC_Fergard" / "PC_Reniesta" + ".m|.f<n>"
                            budget 140; over budget -> all four stats := 25
start a session           R0512(name)
                            mission number := atoi(name before ".alm")   (no ".alm" -> error 3)
                            R0966: World\Mission\<n>.ini
                            server+0x154 ? restore game0000.sav (error 4)
                                         : R0128 (error 5)
load the map              R0128            [base = server+0x44; every
                                                     server+N below is 0x44 low]
                            server+0x20 ? "Scenario\" + name : name   (= server+0x64,
                                                     the mission number)
                            map -> server+0x0c, +0x120 -> players -> WORLD -> type-4
                            -> SESSION -> diplomacy -> type-6 spawn -> ... -> server+0x14c
playing                   R0560 -> one of four idle arms -> R0147 per sub-tick
finish mission            command 0x41d -> R0701 case 0x41d, arm by phase
                            campaign+0x66c += server+0x04 / 16
                            tear down, cutscene, then command 0x3f (shop cap) on the way to town
```

### Restoring game0000.sav

The LOAD arm passes `game0000.sav` to `R1305`, which in its own instructions opens only that file, checks the magic
and version, decodes the block and runs the session serializer in load mode; a failure on the paths read returns 1,
which the arm turns into result 4 (one call near `L21117` has no listed target). — SAV-1643

The serializer restores the name text `server+0x28` and the mission number `server+0x80` from the
save, then builds the map object from that text, with `Scenario\` prefixed when the number is nonzero (Medium for the
roles of the string and map callees).
In the instructions read no name is built from the number on this path and the text and number are not compared; the
save's terrain section is read over the map's world afterwards. — SAV-1642, SAV-1575

The client receives the same text and builds its map from it, with `scenario\` before it in campaign mode; no read of the
Mission word was found there. When text and word disagree the text's map opens (Medium in play). — SAV-1760

When `R0131` runs (SAV-948) the server sends tag 6 carrying `server+0x28` at `+0xf` and `server+0x80` at
`+0xa`. The client loads that text only when its map holder `+0x80` is 0 (Medium that 0 means no map; Medium that the
server object is the one the serializer restores) and does not read the
number. — SAV-1644

### New-campaign start state

The new-campaign arm constructs the session, resets the campaign record, and loads mission 10 in
that order. Mission 10's text-document entries 1, 2, and 3 therefore exist on the campaign record
before command `0x48` creates the hero and before the first simulation tick. The participant purse
is separate state on the `Player`. Its constructor sets it to zero, then participant factory
`R0913` replaces zero with **100** before hero creation. Join next applies a zero delta and
sends opcode `0x67`, so the first playable client state and the first-sub-tick automatic save both
carry 100 (`PARTY-MONEY-024`, correcting `SESS-START-034`'s former constructor-only reading).

### Authored Player control and join

`Player+0x28` retains the full authored dword when roster transfer copies
`CPlayer+0x30`. Reuse requires server+0x0c zero, roster slot1 and exactly
one manager entry; it selects the first entry and leaves its ordinal+0x08
unchanged. A new entry receives the authored ordinal before registration.
Participant factory instead queries `Self` only in mode zero, then writes
control zero on its reused or new entry. Only a new entry is registered.
Native order and object identity across these transactions remain Unknown.
— SESS-072

Manager registration derives the scan-mask word+0x2c only for control zero
and clears it for nonzero control. Its matrix call is conditional on a
nonnull session global. The matrix stores the control low byte, then forces
that byte to zero only for complete value2. It chooses relations by the
stored byte's zero/nonzero class. Thus `0x100` and `2` yield column0 zero,
while `0x102` yields two; all three are nonzero to the manager's dword test.
Map transfer precedes the new session's construction and the authored
relation-row loop, so a matrix result cannot be inferred solely from the
transfer store. — SESS-073

Message96 emits full-word `!=0` as a bit, and its interface receiver changes
only `CPlayer+0x30` bit0. Player persistence instead writes and reads four
bytes unchanged on the selected buffered path. These projections do not
establish a universal Boolean schema. Full native load/join, UI, save/reload
and aliases outside the selected population remain Unknown. — SESS-074,
SESS-075

<a id="the-map-load-in-order"></a>

## Network map list and join files (SESS-100…SESS-102)

Switch, file and message names below are given by their string addresses; their texts were
read outside the committed evidence and are Medium (SESS-100, SESS-101, SESS-102).

- Map list (SESS-100): the map dialog scans the map-file wildcard (`L15880`) in one
  directory (helper unread), skips subdirectories and hides a map whose type-0 `+0x70 < 2`;
  the accept test also needs the magic, `recordCount >= 2` and a type-0 record. A row has five
  `#`-separated fields (format `L15886`): name, width − 16, height − 16 and two unread
  fields. The 10 EN root maps have `+0x70 >= 4`. Of the 6 RU root maps, four are hash-equal to
  EN maps, RU `Horror.alm` has 1 and is hidden, and RU `LUMOIR.ALM`'s value is inferred
  (Medium). So 10 EN and 5 RU maps are offered only if the root is the scanned directory
  (Medium).
- Host switches (SESS-101): the map switch (`L17968`), five protocol switches
  (`L17948`..`L17949`), the session switch (`L17975`), the address switch
  (`L17977`) and the wait switch (`L17963`); the server-save switch (`L17992`) or the
  internet-server switch (`L17993`) stores 0 into `server+0x150`.
- Join file (SESS-102): a per-name server character file (`L17994`) guarded by a lock file
  in the same directory (`L17995`), or a bare two-number file (`L17996`). With
  `server+0x150 == 0` in network mode a failed import refuses the character; otherwise the
  join logs an invalid character and calls the accepter with four values 25, skill index 1
  and class/face byte 1 (HERO-246). The pass
  `R1132` deletes the lock file of a Player with a name when it removes that Player; it runs
  at sub-tick 12 of a full tick (SESS-248).
- Client file (HERO-213, HERO-214): the network character file (name format `L17914`) in the
  current directory, written at creation. A new character's file is the 140-byte short form
  with flags 5 (HERO-240, HERO-241); its field `+0x6c` holds main frame `+0x3b8`, which the
  dispatcher stores from client message 14's dword `+0xa`, and the character list shows only
  files whose `+0x6c` equals it (HERO-242, Medium: the value a server sends and the main-frame
  identity of the target are unread).
  The client rewrites it when it is connected and
  `L17915` accepts a character packet; the match of the server's packet to that handler is
  Medium. The server exports from six direct call sites; register-indirect calls were not
  searched.
- Join with a stored client file: flags bit 0 set (the short form) or phase 2 sends `0x48`;
  bit 0 clear sends `0xbe` with the stored payload when its count is nonzero and nothing when
  it is 0 (HERO-243). For a participant with no primary hero, `0x48` builds a new hero from
  the class bits, face, four stats, skill index and, through the participant, the name; no
  field sets money (HERO-244). Empty and out-of-range fields follow HERO-245. `0xbe` imports
  the archived hero and the four Player scalars, money first (Medium for the join's value being
  replaced; HERO-246).

## Random stream

The CRT seed is per thread. Six secondary thread entries have creator code:
the server loop, a map-list scanner, three Winsock threads and the DirectPlay
receive thread. The server loop reaches `rand` and `srand`, and its launcher
has no reference (High). The five others reach neither by direct calls and the
classified computed calls; library routines and one destructor call are not
followed (Medium). Sound and video run on no thread the image creates. Placed
`rand` sites, range-wrapper calls, float-wrapper calls and `srand` sites run
on the main thread: 47 by a direct path (High), 88 by exclusion (Medium); the
orphan site `L13438` is not placed. — SESS-082, MAGIC-283

The main thread starts at seed 1. Start-up draws 9 values for the default
hall of fame when `famehall.dat` is missing or empty, then 2048 for each of
four item-star grids, before sound initialisation calls
`srand(timeGetTime())`. Frame messages `0x435` and `0x438` repeat that
reseed. The scenario constructor reseeds from `timeGetTime`; frame message
`0x44c` reaches it and the `time(0)` reseed. Mission load
reseeds from `timeGetTime`, then the AI manager constructor reseeds from
`time(0)` before the first directly reached draw; save deserialisation reaches
the same `time(0)` reseed. Computed calls between the listed calls are not
excluded, so the exact seed-1 count is Medium. — SESS-083

The generator state is the dword `+0x14` of the thread block returned by
`R0228`. `rand` (`R0179`) and `srand` (`R0291`) read and write it. No
code outside the C runtime calls the block getter `R0228` by a direct call
(27 callers, all in `L19091..L19092`); a call through a register and a
direct read of the thread slot are not searched. The save writer's 36 setter
call sites include no seed key. A save therefore stores no seed
in the application store; whether any other part of the save holds one is
Medium. — SAV-1440, SAV-1437

| Form | Contract |
|---|---|
| range wrapper `R0861(n)` | n = 0: 0, no draw; otherwise one draw, 32-bit `rand()*(n+1)` divided by 32768 toward zero; exact for 0 ≤ n ≤ 65537, above that the product can wrap |
| `R1715(n)` | `1 + R0861(n-1)`; n = 1 makes no draw |
| float wrapper `L13564` | one draw, `rand()/32767.0` |
| dice `L13565` | no caller |

— MAGIC-284

Consumers draw through raw `rand()` with an inline scale (`n*rand()/32767`,
`n*rand()/AImgr[0]` with `AImgr[0] = 0x8000`, `rand()/511 + 8`,
`rand()/10`, `rand()/16`, shifts, `rand()%k`), the range wrapper or the float
wrapper. The random item kind draws one float: Weapon below 0.4, Armor below
0.65, Shield below 0.8, otherwise Potion. — MAGIC-285

A music list replace draws its start track as `rand()%n` after the stop and
before the order build. An order build draws 2n times (n swaps of two
`rand()%n` indices) only in Random Order mode, and the start track does not
depend on the order. — MAGIC-286

On a fresh-map mission start the `timeGetTime` reseed opens the load, and no
direct draw follows it before the map loader's `time(0)` reseed, which comes
after the world and the type-4 walker. The first direct draws after that reseed
are the type-6 spawner's constructions, one facing each, in record order; the
binder, the later map passes, the mission-start readers and the start's own
sends add none on a single-player map without a mission `.ini`. Computed calls
on the path are not excluded (Medium). — SESS-090

In the first stepper call only the sub-tick runs, and only its command drain
draws: the join walk draws for its start cell (one draw when the start list
holds two or more entries, two when the chosen cell is zero) and two per
placement attempt above radius 0, plus a facing for each cell-entry caster its
placements build. The three `0x46` settings commands draw nothing directly (Medium: their subtype
callees were not rooted and their delivery is unread), and
an actor with positive health, no effect, no order and action 0 draws nothing in
its tick; order 11 draws one or two values per tick. Delivery order of the
queued commands, the ownerless `rand` site `L13438` and direct calls outside the
scan's inventory (uncounted) are not closed (Medium); the dead-actor arm is Unknown.
— SESS-091

## Map-load sequence

`R0128` receives `server+0x44` as its map sub-object. Its
receiver-relative+0x20 test is therefore server+0x64, the mission number;
nonzero selects the campaign Scenario path. Mode stores instead reload the
global server pointer and use actual server+0x0c,+0x120,+0x14c. The blanket
0x44 adjustment in `SESS-MAP-010` is retracted; apply the base belonging to
each access. — SESS-MAP-010, SESS-DEFEAT-064

`R0128` is the only routine that turns a map into a session, and its order is normative:
`map+0xd4` → `server+0x0c`/`+0x120`; `server+0x170 = map+0x94`; players (type-5); **the world**;
the type-4 walker; **the session and its diplomacy matrix**; the type-6 spawner; two further
passes; multiplayer-only `R1603`; `server+0x14c`. The world exists before any placement is
walked, and the diplomacy matrix before any unit is spawned.

The six load failures the engine names for itself: *File not found*, *Not a map file*, *Wrong block
number*, *Map version too new (update loader!)*, *Tiles block not found*, *Altitudes block not
found*. The last two are `ALM-REQ-055`'s required pair, named from the loader's own side.

<a id="where-an-embedded-campaign-map-comes-from"></a>

## Map resource selection

`server+0x20 != 0` prefixes `"Scenario\"`, which is `RES-IDENT-034`'s dispatch to `scenario.res`;
the campaign names its map `"%d.alm"` from the mission number. A loose map keeps its bare name and
falls to the loose-file tier. **The field is `server+0x64`** — see the base warning above; the
routine runs on `server+0x44`, and the field it tests is the mission number itself.

## Commands

Everything the simulation is told is a byte opcode executed inside a sub-tick. `R0061`
dispatches on `cmd+0x04`: `>= 1` selects the **order** space, opcodes `0x14..0x26` over 19 direct
dwords at `L00529` ([AI](../ai/format.md) has the vocabulary); `== 0` the **session** space, opcodes
`0x02..0xBE` through a 189-byte index at `L00564` into a 29-entry table at `L03265`, of which
**28 opcodes are live** and 161 map to the exit. The two spaces are disjoint and share the opcode
byte, so an opcode has no meaning without `cmd+0x04`. `SESS-CMD-008`, `SESS-CMD-015` and
`SESS-CMD-016` carry the full independently read tables and their opcode-for-opcode agreement.

**It is fed by a pool, not dispatched directly by the interface.** `R0061` has one caller, `R0191`,
which is a drain loop: sets the this pointer to the constant L00522, calls the routine at R0513, dispatches the result if it is non-null, and repeats. No
routine dispatches a command it synthesised. `AI-INPUT-121`, `AI-SELECT-122`, `AI-PANEL-123`,
`AI-MINIMAP-124`, `AI-KEY-125`, `AI-CURSOR-126` and `AI-INPUT-127` establish the mission input enqueuers in
[AI](../ai/format.md), including the Drop Gold dialog's `0x23`. Other non-input command producers
are outside that input mapping; no universal producer list is established.

The drain runs after the counter step and before the actor walk of the same sub-tick, so an order acts at once. The
group pass runs before the drain, at old counter 6 mod 16, and sees the order 1 to 16 sub-ticks later. Trap cells and scripts write the action of a temporary caster directly (`SESS-283`).

The command's shape, from the instructions that read it: `+0x04` space, `+0x05` a `u16` player,
`+0x09` the opcode, `+0x0a`/`+0x0c` a column and a row (a `u32` parameter id under session `0x46`),
`+0x0e` a `u16` id or slot (a signed `u32` parameter value on all four live arms of session
`0x46`, spanning `+0x0e..+0x11` and overlapping the `+0x10` index below), `+0x10` a `u16`
index, `+0x12` a `u8` member count and `+0x13 + 2i` the `u16` member ids. **That `u8` is a
real ceiling: one order commands at most 255 units.**

Session opcode `0x46` is a generic **set-parameter** with its own sub-switch on the `u32` at
`cmd+0x0a`: 128 ids in range, four live (`1`, `2`, `3`, `0x80`), 124 on a default that prints the
engine's own `"Request to set unknown parameter "`. Id 1 is the withdraw knob (`AI-CLASS-030`);
id 3 writes Player+0x58, mapping 0/1/2 to 100/50/0 and accepting raw 3..100 while retaining
the prior value outside that range — id 3's value is the same `+0x0e` dword above, so a
`+0x10` index fill with `+0x0e = 1` reads above 100 there and stores nothing.
The earlier "parameter 3 is the withdraw knob" wording is corrected. — SESS-PARAM-017
(partially retracted), SAV-726

**Saving place.** The structure of class 66 reads the connection mode `[L06743]`. In mode 4 it
disconnects the player and the server removes a Player whose byte `+0x3d` is set; in any other mode it exports the character
as message `0xbe`. — SESS-248

The removal takes every unit of the Player's list off the map, hired men and raised Ghosts too, with owner 0 and health -50. None becomes a body. Only the hero
is written to the character file. The raise gives a Ghost no timer. A body stays, since a torn-down unit leaves the list at the next pass. — UNIT-765

First game network: a hand cast aimed at the unit of a player who departs goes on to the unit's last cell. An area spell hits whoever stands there. Teleport moves the caster to the cell, Control Spirit raises another's body that lies on it, every other spell on the unit does nothing. A computer's mage with an attack order keeps casting there, one under a group order chooses anew among the units still on the map (Medium). A Prismatic Spray admitted after the unit was taken off reads a null owner (Medium: no run) (AI-1896, High / Medium, amending MAGIC-949). The objects of the units taken off are not freed (UNIT-765).

First game: an errand of the tavern does not end when a network player leaves. The program's own campaign record keeps errands and the departure writes none. The leaver's units go; the map's own units, script and marks stay. No way for a network player to take an errand was found, at the town's inn or at a map's (SESS-572, High / Medium).

**Customisation.** 161 empty session opcodes, 4 empty order opcodes and 124 empty parameter ids
are all *absent implementation* and free: no shipped `.alm`, `.res` or save carries a command
opcode, so adding an arm changes the bytes of nothing the original wrote. The ceilings `0xbe`
and `0x26` are compiled constants over bytes that already hold `0..0xff`. What is **not** free is
the command's own layout — it is the multiplayer wire.

## Player announcements at a mission entry (first game)

The map load appends the Players of the type-5 records before the client's record 0x04 is posted. The walk that sends 0x96 follows that record, so the client gets one message for each Player except the one that enters. A LOAD has the same order. That every entry reaches the loop of the walk is Medium. (SAV-1955, SESSION-149, High / Medium)

On a hosted map a joined human gets a new Player with control 0 and a number from 0x10; the map's player 1 stays a separate Player. (ALM-410, High / Medium). With a playing host an owner-1 unit is the host's; on a server without a player it is the map player's.

## Program start, missing files and written pictures (first game)

- Three logo movies play in turn, then the intro. A left or right press or a key ends the current one and skips the rest and the
  intro. No timer is set. — SESS-337
- A display that cannot be started ends the program without a retry, after "Error initializing video" (preceded by "Unable to set video
  mode" when the mode call inside that step failed) or, at the second mode call, "Unable to set video mode" alone. A lost primary
  surface is asked for again without end. — SESS-338
- A missing picture gives a fatal box and the abort. A missing text or font throws: in a window message a library box appears and
  play goes on, in the idle step the program ends. A missing registry file ends the program (Medium), except in the loaders that handle its
  type. A missing sound, movie or mission script gives no report at the open; a missing map leads to the error panel. — SESS-339
- The figure picture is kept in `%TEMP%\allods<N>.$$$`, a private form, deleted at a normal exit. — SESS-340
- The checked bitmap reader and the `.ppm` reader have no picture that reaches them (Medium). — SESS-341, SESS-342
- A save by a network client would be a message 0x07 with the file name; the server writes the file on its own disk and sends no answer. The greyed menu row keeps a client from it (Medium). — SESSION-391

## Receivers of a chat line (first game)

The client compares the text before the first colon with the players' names, whole and with case. With a match it sends the text behind the colon and the player's number, and the server sends it to
that player and to the sender. Otherwise the whole line goes to all, except "#" commands and ":" team lines. A line that begins with ":" goes to the players toward whom the sender's relation byte has bit 2, colon kept. A match with
entry 0 of the player list counts as none. The receivers' screens were not seen. (SESS-349, High / Medium)

## Program end and sound start (first game)

A normal end deletes every file `allods*.$$$` in the Windows temporary folder, also those of another running copy (Medium). A refused delete is passed over. The files
are the figure pictures of the inn page and the character page. A fatal error does not reach the delete. (SESS-332, High / Medium)

When the sound device does not open, a box "Error Initializing Sound:" with a reason appears, possibly again on a later start arm (Medium), and the game goes on silent. Later failures of the music
buffer, a file, a sample, a channel or the play call show nothing. (SESS-333, High / Medium / Unknown)

- First game: the steps of a host stop neither for the pause key nor for an open window, with or without other players (SESSION-363, High).
- First game: a joining player gives every other machine one white line for 5 seconds: "New player <name> has joined the game", or "Player <name> returned to the game" for a known name. The arm plays no sound (SESSION-364, High / Medium).
- First game: only a server started with `-internetserver` has a list of logins, `passbase.txt`, with four lines per record and an exact match. Any other server refuses a login record. A missing file refuses everybody. The refused player reads "Incorrect login name or password." and his game ends (SESSION-379, High / Medium).
- First game: the line "Turn %d. %d players online" is never shown. It belongs to the loop of a separate world thread whose launcher has no caller and no stored address (SESSION-380, High / Medium).
- First game: during the search for games the page answers, one waiting message per pass of about 10 ms. Cancel ends the search and leaves at once; Escape only ends it. A program close ends it too, but its quit message is lost (SESSION-381, High / Medium).
- First game: each record class has one static object, for server and client and for sending and reading; some server arms build a record of their own. Its bytes are copied at once, so a later record cannot change a sent one. The receiver field keeps the old number when a sender does not set it (SESSION-385, High / Medium).
- First game: a server started with "-internetserver" checks a login, name and password, against `passbase.txt`; without the file, and on other servers, the login is refused with code 0. An accepted login gets command 14 with the server number, the one after "-serverid" or 28, and command 100 with server `+4`. The number ties a character to a server (SESSION-386, SESSION-379, High / Medium, amending HERO-242).
- First game: a join without the CD mark needs 1, 2, 3 or 4 marked players for 0 to 2, 3 to 5, 6 to 9 or 10 and more human players in the game, else it is refused with "too few CDs". The player panel and the text file print the number of human players; a computer player is never counted (SESSION-387, High / Medium).
- First game: when a line of the own TCP/IP mode ends, the units of the player stay 300 full ticks (Medium: the flag `+0x3d` is set), about 298 s at the default speed; a return under the same name with the same character stops the time. In the other modes they go at the next pass (SESSION-388, High / Medium, amending SAV-1359).
- First game: of the steps that wait together the server carries out those of the first connection first, then those of the next; the connections stand in the order of joining, the host first (Medium). A step that has not arrived whole holds up nobody else (SESSION-410, High / Medium).
- First game: no routine was found that copies a network record as an object (Medium); each receiver gets a copy of the bytes. Eight of the 21 copy routines would lose content or take a wrong length (SESSION-411, High / Medium).

## Network connection (first game)

- Connection list as the driver builds it (which rows the page leaves out: MENU-558): own TCP/IP first, then the DirectPlay kinds. Serial has fixed rows COM1 to COM4, modem the DirectPlay modems, own TCP/IP the adapters printed by `ipconfig`, else one row "Default adapter" 0.0.0.0. (SESSION-374, High)
  On Windows of the NT line the connection settings do not outlive the program. (MENU-558)
- Own TCP/IP uses the ports 16415 and 16671 on the wire: 8000 and 8001 are stored without byte swap. No page changes them. A joining player may type a host name. (SESSION-375, High)
- The player name goes in the join record, kind 0x02. (SESSION-375, High)
- Limit: 2 connections on serial and modem, 16 otherwise (ANIM-607, High; Medium that the host is not counted). One too many over TCP is closed at once.
- The 39 network warnings are built and dropped. The failure texts found are page boxes at a failed setup, search, connect, join or start: rows of `main.txt` (152, 154, 193 to 202), box 124
  "Game not started." after a search of kinds 0 and 1 that finds nothing (MENU-556), and rows of `patch.txt` (Medium). The list is of the routes read. (SESSION-376)
- Loss of a client over own TCP/IP: the host closes him at its next pump, exports the character if it keeps files, and removes the Player (Medium). The others play on. The client's side at the loss of the host is Unknown. (SESSION-377)
  When the host's process ends, a client leaves the map for a menu page after about 1 second without a text; progress since the host's last snapshot is lost (Medium: read, not seen). (SESSION-377)

## Network packets and records (first game)

- A packet has 8 bytes of head and at most 2024 bytes of data. A record of any size is cut over packets. The receiver reads only when record 0x64, the end of a step, is in the packets that wait. (SESSION-378, High)
- Packets go uncoded; `Packer1.dat` and `Packer2.dat` are neither needed nor written (Medium: no caller of the mode setter was found). (SESSION-373) The unused coder gives a block of up to 2024 bytes back exact at codes of up to 31 bits. (ANIM-608, amended by ANIM-700)
- Over DirectPlay without guaranteed delivery a packet is resent until confirmed. A peer whose oldest packet waits over 3 s, on a modem 10 s, is dropped. (ANIM-607, High)
- No record carries its total length: the kind byte fixes it, 1 to 45 bytes, or names a record that counts its own list. An unknown kind is taken as one byte, and the next bytes are read as the next record. The table of kinds is in the
  claim. (ANIM-610, High)
- Text record: one length byte. 255 characters arrive whole; of 256 + k characters the first k + 1 arrive without an end mark. A typed line can reach 465 bytes at 640x480 with the narrowest sign. (ANIM-609)
- Order record: 253 units at most; marked units past the first 253 in the selection table's walk get no order and no message appears (High for the 12 selection senders, at most one record per invocation).
  (AI-FANOUT-064, AI-1676)
  The walk goes over 17 buckets by (id >> 4) mod 17, rising, the newest unit first in a bucket. (AI-1828)
  The first of them is the primary (UNIT-440). At a mission start of a party of numbers 1 to 15 never reordered by a LOAD the companion who joined last is first and the hero last (UNIT-1011). An order writes that walk into a new Group, and a LOAD sends the units by Group, so the first
  one can change (UNIT-1012). A hidden unit keeps its place (UNIT-1013). For two or more the panel names no selected unit; a hovered object is shown instead (UNIT-1010).
- Item list record: 7 bytes or more per item in a field of 16384 bytes, with no test of the length on either side. With a count word of 0 the reader takes no item bytes. That play reaches the end is Unknown. (ITEM-398)
- State record of a unit: [state projector](../anim/state-projector.md). (UNIT-802)
- First game: one record of each kind is made before the program starts and none is freed in play. Each entry of a player into a mission makes one more record of 1039 bytes and never frees it. (SESSION-420, High / Medium)

- First game: a new client's line number is a free place (low word) plus a serial number (high word) that starts at 0x3bef and grows by 1 with each join. A lost client's place is used again, his number is not. The new line starts with empty queues (SESSION-430, High).
- First game: for each line the server counts the bytes sent: this tick, last tick, sum, maximum and number of ticks. Nothing acts on the counters (Medium) (SESSION-431, High / Medium).
- First game: a line gets a login mark when it is opened: 0 on connection kind 4 (`-internetserver`), -1 on every other kind. Only 0 blocks a player's entry, so other servers let a client in without a login (SESSION-432, High, amending SESSION-379).
- First game: a line that fails twice is closed once; its player ends once and its object is freed once (Medium for two threads at one moment) (SESSION-433, High / Medium).

## Unread routines of the client, third part (first game)

- First game console panel of a server without a player: a row of 10 pixels per connected player, in the order of a hash table by connection number, not player number. No scroll (Medium); a 17th row, if any, runs into the rule below (Medium) (SESSION-400, High / Medium).
- First game screenshot (Alt+S): numbers restart at Allods0000.bmp in each run and overwrite older files. On a full disk the program raises a box "write error" (its sight over the game: Medium), the cut file stays and the game goes on; a file that cannot be made gives another box (Medium) (SESSION-401, High / Medium, amended: SESSION-477).

## Readings of routines without a claim (first game)

- First game: when a host ends a game, the bytes that wait for each client and the end message are handed to the send routine before the close. On own TCP/IP they reach Windows before the line closes; on DirectPlay a packet still held back, which may be among them, is dropped (Medium) (SESSION-405, High / Medium).
- First game: the record with a fixed block of 158 bytes, one word and three rows of 26 words, has no routine that was found to make, send or read one, and no routine read puts a text into it (SESSION-406, High / Medium).
- First game: the server answers a join only on a line with a login mark. Own TCP/IP lines get it from an accepted login, all others when they open. A join whose "CD" word is above 0 and differs from the server's is refused; so is one with a taken name and other numbers, unless server `+0xc` is 0. The shop commands 0x32 to 0x36 carry one word, the unit; it must be the sender's own and stand at a Shop (SESSION-407, High / Medium, amending SESSION-379).
- First game: before its first own step the program fills memory, asks for the current folder and checks it on the disk, and starts COM; after its last step it frees memory, closes the network and stops COM. No file or registry entry was found to be written (Medium) (SESSION-408, High / Medium, amended by SESSION-465).
  From Quit to the end of the window no question is asked and no fault was found. (SESSION-408)
  No fault was found by reading the routines from Quit to the end of the window (Medium). (SESSION-465)
- First game, network: the server answers 0x08 and 0x09 with a text (0x09 also asks it to end) and 0x1c with a move order, but nothing was found that sends them. Eight more kinds are known to the reader alone. No kind is made without a reader (all Medium) (SESSION-445, High / Medium).
- First game, orders: the record of an order is not cleared, so 0x14, 0x17 to 0x1b, 0x1e and 0x1f carry bytes of an earlier order. In the server arms read (all but 0x1f) only fields the sender set are read; the server looks up a target for 0x19, 0x1b, 0x1e and 0x25 alone (SESSION-446, High / Medium, amending SESSION-385).
- First game: the lists of connection kinds, modems and found games grow without a limit; a refused memory request is not tested. Without DirectPlay only the own TCP/IP kind is listed (SESSION-447, High / Medium).
- First game, own TCP/IP: a program that connects and stays silent holds one of the places as long as its line stands; no timer was found. It gets no message meant for all players (Medium). A player who stops reading may hold the host (Medium: no run; the send runs on the thread of his window) (SESSION-448, High / Medium, amended by SESSION-466).
- First game, DirectPlay without promised delivery: a late or doubled packet is dropped, an early one waits. The own TCP/IP kind takes packets as they arrive and does not look at the number (SESSION-449, High).
- First game: the loader of Items, Shapes, Materials, Buildings and Spells from `.reg` files has no caller (Medium). It would leave a failed file out and read the next (DAT-102, High / Medium).
- First game: a missing registry file and a wrong first number each end in an exception. A registry cut short is not noticed. Each opening makes a new object (DAT-103, High / Medium).

- First game: the lists of side missions, documents, markers and window pictures have no largest number of entries. They grow by an eighth, 4 to 1024 places at a time. If memory is refused an error is thrown and the old entries stay (Medium: the handler at run time); that it ends the game is Medium (SESSION-440, High / Medium).
- First game: Alt+F4 in a mission closes without a question (Medium) and no save was found on that way (Medium); the mission is ended first. When the system ends its session, only the last step of the program runs: no end of the mission and no `famehall.dat` (Medium: what the system sends afterwards was not read) (SESSION-441, High / Medium).
- First game, Inn figure window: the picture goes into a fixed table of 160 by 240 cells and its size is not tested. A file of more than 38,400 pixels is written past the table's end (effect Medium), one with fewer leaves old cells. All 167 shipped pictures are 160 by 240 (TAVERN-196, High / Medium).
- First game, Inn: its windows are made once per run; at each entry pictures, sounds and lists are made anew and the first cell is chosen. The last figure picture stays with its name (Medium) (TAVERN-197, High / Medium).
- First game: of 24 catch blocks in the routines L09260..L25614, 19 belong to the second display class, unused (Medium). In the live code outside the start there is one, in the frame step, and it hands the error on (VIDEO-170, High / Medium).

- First game: the 21 ready-made network records are built before the program starts. Six get a kind there (0x91, 0x76, 0x6b, 0x86, 0x87, 0x82), the others hold kind 0 until a sender sets one; unset fields are 0 before the first use. The one at `L24872` is used by nobody (Medium) (SESSION-450, High / Medium).
- First game, network game: a joining human not named `Self` gets the lowest free number from 16 to 31. With none free he gets the next number of a counter and a warning is logged; the 17th human would share a sight bit (Medium that 17 humans can join). 9999 marks only the line of a refused player (SESSION-451, High / Medium).

## Unread routines of the client, fourth part (first game)

- First game's ordinary closing releases the map lists and the text tables and sets their pointers to 0. The clean-ups registered with the runtime come after that and find these empty. A second release was not found (Medium) (SESSION-415, High / Medium).

## Readings of routines without a claim (first game)

- First game: message 0x427 opens the page of picture logos, and no found instruction sends it (Medium). It would show Buka, Nival, Allods and Intro, then the main menu; no route read shows `Web.bmp` or the four splash pictures. The hall of fame is another page: message 0x429, bit 0x1000 of the state word (MENU-624, High / Medium, amending SESS-337; MISSION-181 is partially retracted).
- First game, network: shots, blows, steps, damage, effect marks, areas, sacks and buildings go to every player, wherever they happen (Medium: the callers were read for shots, blows and damage only). No sender tests sight; hiding is left to the player's own machine (SESSION-425, High / Medium).
  A blow out of sight is heard, in a mission played alone too: its volume depends on the distance to the centre of the view only, and from 37 cells it is silent. (SESSION-425)
- First game: a second start on the same computer is not noticed and runs like the first. The start does not test whether the main window was made (SESSION-426, High / Medium).

## Unread routines of the client, sixth part (first game)

- First game network map page: each change of the host's choice goes to all players, and a joined player's mark follows (as seen: Medium); his click does not choose. A name missing from his list leaves the old mark (SESSION-435, High / Medium).
- First game network map page: a new filling of the player list keeps every second old row. Players arriving one by one, one filling each: 3 give 4 rows, 4 give 6, and the colours shift (as seen: Medium) (SESSION-436, High / Medium).
- First game: the figure picture read back from the temporary folder equals the painted one in colours and pointer areas. The reader checks neither owner nor size; the unit number in the name is the only tie (SESSION-437, High / Medium).
- First game main window: no frame, at 0,0, 640x480, 800x600 or 1024x768 by a start option, else by the value `RESOLUTION` in the system's registry. The class name is the framework's `Afx:` form; the title is line 150 of `main.txt` (SESSION-460, High).

- First game: a return to the main menu deletes the server object with its lists, script, map and spells; the next game makes them anew. The emptied holder of the world lists and the `Data.bin` tables stay (SESSION-467, High / Medium).
- First game, unused byte coder: codes stay within 32 bits while the sums of the counts stay below 2^31. A code of exactly 32 bits at the start of a word spoils the block; it needs counts of about 2^31 bytes in all (ANIM-700, High).
- First game: at the program's end the network closes in the order of use: ready-made records, connection, client packet store, server packet store. No end was found that uses freed memory (Medium) (SESSION-465, High / Medium).
- First game, own TCP/IP: the host sends on the thread of his window over a socket that waits. A client whose machine stops taking data should stop the host's game and the packets of all others (Medium: no run); the program has no packet queue and no send time limit (SESSION-466, High / Medium).

- First game: 16 record classes of the network have a fixed length of 1 to 159 bytes, the kind byte included; six take it from fields of the record. No sender or reader read compares a length with the room. Medium that play cannot pass it (the word list holds 65,536 words), except for goods, where play may (SHOP-403, Medium) (SESSION-470, High / Medium).
- First game: a second network game of one run starts with new lines, places and byte counters. Kept are the serial number of joins, the spare packets, the drop time of a modem (10 s) or of `-waitforever` (none) and, after an earlier local game, the old local line, for whose waiting records no reading path was found (Medium; Medium that they grow in number) (SESSION-471, High / Medium).
- First game: a campaign opens no network session. Its commands go over two line objects inside the program. Pump, send and close test the connection's state first and do nothing (Medium after a visit to the network pages) (SESSION-472, High / Medium).
- First game, DirectPlay without guaranteed delivery: a packet is sent again after the latency the driver reports, 1 s for a modem; no answer time is measured. The command-line option `-waitforever` turns the drop off for a joining client (ANIM-705, High, amending ANIM-607).

- First game, list of games: two games of one name are two rows, and Join takes the chosen row by its number. After a new search the last row of the chosen name is chosen, perhaps the other game (SESSION-475, High / Medium, amending MENU-556).
- First game screenshot: the whole visible screen in 24 bits, with the pointer (Medium). Rows are taken at the screen width, not at the row length the system reports. Ctrl and numpad plus store a picture in each frame until Ctrl and numpad minus (SESSION-477, High / Medium, amending SESSION-401).

## Unread routines of the client, seventh part (first game)

- First game: the screenshot picture class reads no .bmp for a player: no direct call or stored address leads to its second reader or writer (computed call: Medium). The screenshot only makes, writes and destroys a picture (SESSION-455, High / Medium).
- First game host map search: an .alm whose first record claims a length past some 60 bytes and holds them ends the program, as does an empty one (Medium). A right head with no map record or under two records is passed over with no text (SESSION-456, High / Medium).
- First game: in a host the server part and the client part run in turn on the main thread, so they never use one shared record at once. The other threads reach no record by direct calls. Indirect calls and server passes nested in client calls are Medium (SESSION-495, High / Medium, amending SESSION-385).
- First game: no network record is kept whole through the copy routine of its class. Only 10 of 720 calls through slot +4 hand over no delete argument, and none is on a record; a target in a register would not be seen (SESSION-496, High / Medium, amending SESSION-411).
- First game: the record of a unit's changed fields holds at most 66 bytes of fields, 73 in all, in a room of 1024 (SESSION-497, High, amending SESSION-470).
- First game: the byte coder, which play leaves off, would not notice that two machines have different tables. Only a result above 2024 bytes drops the packet (SESSION-498, High).
- First game: by the code, not run, only a normal end of the program runs the network's end steps. A fatal picture box and an uncaught error exit past them, and so, inferred, does a fault (Medium) (SESSION-499, High / Medium).
- First game: for a template name that begins with "Hero" and has no dot the code reads address 0xfffffff4 instead of giving a name. A fault is concluded from that, not run; the end of the game is Medium. No shipped name begins so (HERO-389, High / Medium, amending SESS-NAMEGATE-033).

## Readings of routines without a claim, part s (first game)

- First game: the number in command 100 is the server's count of sub-ticks. The client keeps it as its clock and takes the time of day from it (SESSION-480, High).
- First game, map shop: without an open visit Buy and Sell do nothing and Undo logs a line. Leave on a network map seats the unit again though it never left, so that it stands in the list of units twice (Medium in play). A visit belongs to the Player, not to the unit (SHOP-462, High / Medium).
- First game, DirectPlay host: a packet whose sender has left the table of lines is dropped with a warning. So a late packet of a gone player does not reach the one who took the place (Medium: it needs that DirectPlay gives no old number again). A program with one line does not look at the sender (SESSION-481, High / Medium).
- First game: a player who enters a running game is told of units, bodies below stage 5, structures with durability, sacks, lasting spells on units and spells lying on cells; not of shots in flight (SESSION-482, High; shots: Medium).

## Readings of routines without a claim, part t (first game)

- First game: a packet can hold 404 step ends at most and counts them in one byte. Play stays far below 256; repeated commands that add a bare step end (0x48 for a player with a hero, 0x4a for one with no unit) can pass it, and that client then lags for good (SESSION-485, High / Medium).
- First game, network: a line's packets, the free packets, the new and closed lines and the table of connections each have a lock; all other lists are used by the main thread only. A line cannot be closed twice by two threads. A modem close or a failed thread start can stand still (SESSION-486, High; the standstills Medium).

The figure panel installs its own table before preparing its two picture buffers (TAVERN-196).

The login file check reloads records when the new signed time value is greater than the saved value (SESSION-379).

Entry checks the whole connection mark at +0x1050 against zero (SESSION-432).

The width of the changed-field mask selects the record code. Widths one through four select 0x6e, 0x6f, 0x70 and 0x6c respectively (SESSION-497).

The map browser initializes four numeric fields to zero before filling a file entry (SESS-100).

Nine copy slots allocate distinct record layouts. Two use a destination count before copying the source (SESSION-411).

The selected scalar deletion slots call the record end first, then release the receiver only on the low flag bit (SESSION-420).

The record at L25633 sets table L27455. Its end helper, like the other listed end wrappers, installs the common base table (SESSION-450).

## Dialogs, pages and settings of the client, unread routines (first game)

- First game: titles of music, item names, help text and picture paths are made once at the start and never change. The text of the objectives and the two unit lists of the global map change; nothing of a former game was found to be shown (Medium) (SESSION-490, High / Medium).
- First game, list of games: the players of every found game are asked for once, at the end of the search, and kept. Another chosen game shows its kept list; who joins or leaves later appears only after a new search (SESSION-491, High).
  Join on an ended game shows a box "Unknown Error." and then the page Select Connection. (SESSION-491)
- First game screenshot: all memory of a picture is given back when its file could be opened. If it cannot be opened, three bytes per pixel stay lost until the end of the program. If the memory is refused, the copy writes to address 0 and no file is made (as seen: Medium) (SESSION-492, High / Medium).
- First game, last line of the server console: "monsters" counts all living units on the map, heroes too; corpses and sacks have their own numbers, and a sack counts as one. "cpu" is the time spent in 16 world steps, in ms, divided by 10: a per cent only at 16 steps a second. It is painted once in 16 steps while the window has the focus (Medium) (SESSION-493, High / Medium).
- First game, diplomacy window: the rows are made anew from the present players at each opening. The old rows stay in memory after a game and are not shown before the next making, so a second network game shows only its own players (Medium). When the host is lost the client deletes every player; only when the host ends a map do the humans stay, being still in the session (SESSION-494, High / Medium).

## List traversal and object lifetime

The console iterator follows a connection link before scanning later buckets (SESSION-400). The map page removes one row per iteration and tests the updated count. Advancing the index leaves alternate old rows. The visible effect remains Medium (SESSION-436).

The map page builds four controls. Two construct an object at +0x94, one stores an argument there (SESSION-502). Two four-byte resizers keep storage on a positive shrink and release it at zero (SESSION-504). Four connection pages share conditional deletion, one after an extra array cleanup (SESSION-501). The settings writer submits a protocol dword and a 20-byte serial record (MENU-558).

Two static cleanup callbacks use the receivers from initialization (SESSION-415). A separate cleanup helper removes the list head after processing its nonnull second field (SESSION-503).

## ROM1 program paths

The playing host uses a pair of local ends (SESSION-472) and takes none of the 16 TCP places (High).
The server's admission counts no players, so 17 humans can be in one TCP game (Medium, never seen).
By DirectPlay the host's own player probably takes one place (Medium). (SESSION-451)

At the start a client that cannot open the map is refused with 0x1004 (High, SESSION-122). No arm of
the client's record table takes a map file and no request for one is in the server's table (Medium),
so nobody gets the map from the host. (SESSION-435)

When the host is lost the client deletes every player, closes the line and shows the list of games.
When the host ends a map the client keeps the humans: the line stays open, they are still in the
session, and the page of maps follows (High). (SESSION-494)

The chat edit takes a byte while the row plus an underscore is narrower than the screen less 160
pixels. It holds two stored rows and a current row; Enter joins them. In font 1 a full stop fills
465 bytes at 640x480 and an `e` 174; at 1024x768 849 and 318. So a line can pass 255 bytes and lose
its end (Medium: not run). A single tilde before a different byte costs no width. (ANIM-609)
