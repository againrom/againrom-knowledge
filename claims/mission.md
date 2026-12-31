# MISSION — starting a campaign mission and ending it in a win

Claims about what a campaign mission is end to end: where the player's units
come from, what puts them on a cell, which shipped file each placed person is
read out of, what carries the dialogue, and which engine parts a consumer must
build before a mission can start and finish. [`alm.md`](alm.md) says what a map
stores; [`trigger.md`](trigger.md) says what the evaluator does with the compiled
script. Spec: [`formats/mission/format.md`](../formats/mission/format.md).
Format of this file: [registry.md](registry.md).

## Map message line

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-MSGLINE-056 | In a campaign session the message line draws its oldest line at (8, 8) and each next one 17 px lower, left-aligned in font1 with a 1-px dark shadow, in the colour its post chose; the text width moves nothing. | High | ● active | [EXP-0408](../experiments/EXP-0408-price-message-line/) |
| MISSION-MSGLINE-057 | In a campaign session the line keeps at most ⌊⌊H/17⌋/2⌋ lines for a map view H pixels high, 14, 16 or 22 at 640, 800 or 1024 wide; a post appends at the bottom, drops the oldest past that, and lines expire oldest first. | High / Medium | ● active | [EXP-0408](../experiments/EXP-0408-price-message-line/) |
| MISSION-MSGPOST-058 | Forty-five call sites post to the map message line: 22 only under the `-trace` switch, and 23 for key toggles, game speed, skill increases, pickups, gold, chat, player and diplomacy notices, a save notice and phase-3 console lines. | High | ● active | [EXP-0408](../experiments/EXP-0408-price-message-line/) |

### MISSION-MSGLINE-056

- The line is the list object at `view+0xa10` of the map view
  (`SESS-VIEW-028`): vtable `L06501`, constructed once by `R1275`
  (1 call, `L06502` in `R0391`). It holds a text array at `+0x04`
  (count `+0x0c`), a colour-ramp array at `+0x18`, a lifetime array at
  `+0x2c`, the last tick time `+0x40`, the elapsed time `+0x44`, the capacity
  `+0x48`, a rectangle at `+0x4c` and a redraw flag `+0x5c`.
- `R1276` draws it. It has 2 calls, 0 in orphan code: the view's
  message `0x402` arm through `R0379` (`L06503`), and `L06504` in
  `R1277` on an object read from `+0x68`.
- For `i = 0 .. count−1` it calls `R0571(x, y + off, text[i], 0,
  ramp[i], 1)` and then adds the font's frame-0 height plus 2 to `off`
  (`L06505`..`L06506`). While `campaign+0x6bc != 3`, which includes the
  campaign session, phase 2 (`SESS-PHASE-002`), `x = 8`, `y = 8` and the
  font is font1 `[L03615]`; with 3, `x = 0`, `y = 220` and font2
  `[L02677]` (`L06507`..`L06508`). Font1 cells are 15 pixels high
  and font2 cells 10 (`SPR16A-FONT-015`, `SPR16A-FONT-018`), so the pitch is
  17 or 12.
- Flag 0 leaves `x` alone in `R0767`: bit 0 subtracts the text width
  and bit 1 half of it (`L06509`..`L06510`). Every line starts at the
  same `x`, whatever its width.
- `R0571` draws the text twice: at `(x+1, y+1)` with the ramp that
  the font's `vt+0x18` returns, `L03613` (`R1278`), then at `(x, y)`
  with the line's ramp (`L06511`..`L06512`). `R0767` hands the
  ramp to the glyph blit.
- `R0572` fills each ramp once as 16 words, entry `k` packing the
  channels as `TERR-LIGHT-019` does: `L03614` white, `17k` per channel
  (`L06513`); `L03668` grey, `14k` (`L06514`); `L03616`,
  `(185k/15, 159k/15, 73k/15)` (`L06515`); `L03613`, 8 per channel in
  every entry (`L06516`..`L06517`). A player's ramp is
  `L02665 + 32·n` (`ANIM-NUM-020`).
- A line is drawn as posted. A carriage return in it would split it at
  `L06518`, but both post routines replace every carriage return with a
  space (`L06519`, `L06520`).

**Confidence.** High: the origin, the pitch, the alignment flag, the shadow
and the ramps are named instructions in complete routine listings, and the
cell heights are measured atlases.

**Unknown.** Which object the second draw call at `L06504` reaches, and on
which screen. Phase 3 is named only by its writers (`SESS-PHASE-002`); its
paced idle arm draws no map view (`SESS-IDLE-007`).

### MISSION-MSGLINE-057

- `R1279(rect)` copies the rectangle to `+0x4c` and sets the capacity
  `+0x48` (`R1279`..`L06521`). While `campaign+0x6bc != 3` it is
  `((bottom − top) / (h1 + 2)) / 2`, signed division, with `h1` font1's
  frame-0 height; with 3 it is `(screenH − 480) / (h2 + 2) + 14`, with `h2`
  font2's.
- It has 2 calls. `R1280` passes the view rectangle `view+0x8`
  (`L06522`) after snapping its bottom to whole 32-pixel rows (`L06523`);
  `R1280` has one call, `L06524` in the view's constructor.
  `L06525` in `R0099` resizes it in phase 3 from the screen
  rectangle `L03339` less 72 at the bottom.
- The map view is 480, 576 or 768 pixels high at 640×480, 800×600 and
  1024×768 (`SESS-VIEW-028`): ⌊480/17⌋ = 28 → 14, ⌊576/17⌋ = 33 → 16,
  ⌊768/17⌋ = 45 → 22. Phase 3 gives 14, 24 and 38. The panel-driven row
  writer `L06526` (`SESS-VIEW-028`) does not resize the list.
- `R0588(text, ramp, lifetime)` sets the redraw flag, word-wraps the
  text with `R0726` against the list rectangle, 480, 640 or 864 wide
  in a map session, and appends every piece with the same ramp and lifetime
  (`L06527`..`L06528`). When the count is then 1 it restarts the clock:
  `+0x40 = timeGetTime()`, `+0x44 = 0` (`L06529`..`L06530`). While the
  count exceeds the capacity it removes entry 0 from all three arrays
  (`L06531`..`L06532`) and leaves `+0x44` unchanged.
- `R1193` is the same post with font1 always. It drops a one-piece post
  equal to the newest line (`strcmp` at `L06268`, `L06533`..`L06269`).
- `R1281`, called once, from the view's message `0x401` arm
  (`L06534`), adds `now − last` to `+0x44`. When `+0x44` exceeds the
  lifetime of entry 0 (unsigned, `L06535`) it zeroes `+0x44` and removes
  entry 0: one line per call (`R1281`..`L06536`).
- Derived from those instructions: lifetimes run one after another, each from
  the call that removed the line above it; an overflow removal passes the time
  already counted to the new top line; and a post of two or more pieces into an
  empty list does not restart the clock, so its first piece is measured from the
  last tick before the list emptied.

**Confidence.** High for the capacity formula, the three sizes, the append
order, the overflow rule and the one-per-call expiry: named instructions and
the view heights of `SESS-VIEW-028`. Medium for the derived timing clauses:
they follow from the instructions, but the interval between `0x401` messages
was not measured.

**Unknown.** The interval between `0x401` messages, and the value `+0x40`
holds before the first post. The phase when the view is constructed, and
whether a campaign session can follow the phase-3 resize, which no call
undoes.

### MISSION-MSGPOST-058

- Census (`evidence/refs.txt`, `evidence/callsites.tsv`): `R0588` has
  44 direct calls from 3 owners and `R1193` 1, 0 in orphan code. A
  `rel32` scan of every executable byte finds the same 44 and 1 calls and no
  jump.
- The switch: `R0326` searches the command line for `-trace`
  (`L06537`) with `R1282` and stores 1 in `[L04662]` on a match
  (`L06538`..`L06539`). `R1282` returns the address of the match:
  the `-session"` parse adds 9 to its result (`L06540`..`L06541`). The
  flag lies in the zero-filled tail of `.data` and has 1 write and 22 reads,
  all in `R0509`, 0 in orphan code. Each read's `JZ` skips one post.
- The 22 posts under `-trace`: message `0x92` subtype 1, string 129 (`No way`),
  white, 3000 ms (`L06542`); and 21 grey diagnostics formatted from the
  literals `L06543`..`L06544` (`evidence/literals.tsv`): 30 000 ms at
  `L06545`, `L06546`, `L06547`, `L06548`, `L06549` and `L06550`;
  10 000 ms at `L06551` (`ITEM-PICT-049`); 5000 ms at `L06552`,
  `L06553`, `L04668` (`ITEM-APPEAR-024`), `L06554`, `L06555`,
  `L06556`, `L06557`, `L06558`, `L06559`, `L06560`, `L06561`,
  `L06562`, `L06563` and `L06564`.
- The 23 posts without the switch:
  1. Seven toggles in `R0819`, each under the Ctrl latch
     `[L00627]` (`AI-KEYMOD-059`), grey, 2000 ms, with the new state's
     string: vkey `0x57` strings 94..96 (`L06565`), `0x46` 97..99
     (`L06566`), `0x48` 100..101 (`L06567`), `0x55` 218..220 (`L06568`),
     `0x4c` 102..103 (`L06569`, `ANIM-NUM-020`), `0x4e` 104..105
     (`L06570`) and `0x4f` 106..107 (`L06571`).
  2. Game speed: vkeys `0x6b` and `0x6d` without the latch, while
     `campaign+0x6bc == 2` and `campaign+0x3dc == 1`, post string 108 plus the
     new speed through `R1193`, grey, 2000 ms (`L06262`..`L06271`).
  3. Skill increase: message `0x92` subtype 2 posts string `129 + k`, or
     `134 + k` when `[[view+0x3f54]+0x18c] & 2`, with `k = msg+0xe`, white,
     3000 ms (`L06572`, `L06573`). Strings 130..134 are the five weapon
     skills and 135..139 the five magic spheres.
  4. Message `0x92` subtypes 3..7: `"%s %s %s"` from strings 204..209 and
     221..226 around a player name, white, 5000 ms (`L06574`, `L06575`,
     `L06576`, `L06577`, `L06578`).
  5. The pickup (`L04948`) and gold (`L04965`) lines of
     `ITEM-PICKTEXT-145`, white, 3000 ms.
  6. Chat, message `0x91`: a sender id of 0, past the player count or naming
     no player posts the text grey for 10 000 ms (`L06579`); a known sender
     posts `name: text` in its player ramp for 10 000 ms (`L06580`), unless
     mask 4 of that player's word in `[[view+0x9b4]+0x38]` is set.
  7. Diplomacy, message `0xb9`: `"%s %s %s"` from strings 142..149, white,
     3000 ms, each followed by a sound call (`L06581`, `L06582`).
  8. Message `0xbe`: string 203 (`Your character is saved`), grey, 30 000 ms
     (`L06583`).
  9. Frame message `0x471`, only in phase 3: `n|text` posts `text` in player
     ramp `n & 0xf`, and a text without `|` posts grey, both 30 000 ms
     (`L06584`).
- Vkey letters are the Windows naming, as in `AI-KEYMOD-059`: `0x57` W, `0x46`
  F, `0x48` H, `0x55` U, `0x4c` L, `0x4e` N, `0x4f` O, `0x6b` and `0x6d` the
  keypad plus and minus.

**Confidence.** High: both censuses have 0 orphan hits and agree with the
`rel32` scan, the flag has one write, and every gate, string, colour and
lifetime is a named instruction.

**Unknown.** Callers through a code pointer outside `.rdata`. Which unit
`view+0x3f54` holds, and so whose flag selects the magic strings. Which
producers send message `0x92` subtypes 3..7, message `0xbe` and frame message
`0x471` in a single-player session.

## Start scatter

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-SCATTER-053 | Mission entry seats each unit around the drop cell at radius trunc(max(5, sqrt(n)+4)) of the flat unit count, passed as its low byte; the hero first tries radius 0. | High / Unknown | ✔ promoted (amended) | [EXP-0365](../experiments/EXP-0365-start-scatter/), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |

### MISSION-SCATTER-053

- Mission-entry range L06585..L06586 computes trunc(max(5, sqrt(n)+4)) from
  the flat unit-list count n. The referenced doubles L03914/L03956 are
  4.0/5.0.
- Caller L06587 passes the computed radius low byte, r=R&255. A controlled
  n=63504 computes R=256 but calls placement with r=0.
- Primitive R1145 makes at most floor(r*r/2)+2 random attempts. Each attempt
  draws y before x through the inclusive R0861, and each offset equals
  -floor(r/2)+draw(0..r). At odd r=5 the sampled offsets are -2..+3; the
  fallback instead scans -2..+2, x outer and y inner.
- Caller L06588..L06589 tries the hero at radius 0 and keeps a success. A
  hero failure and every nonhero enter the computed-radius call.
- A primitive refusal returns 0 without the occupancy commit.
- Controls: seventeen population controls and fifteen placement controls per
  identical EN/RU executable distinguish the expression, endpoints, axis order,
  fallback and hero retry. Mutations change the additive constant and the
  inclusive retry branch.
- Evidence files: `evidence/instructions.tsv`, `evidence/measurements.json`.

**Confidence.** High for the selected original instruction ranges and the
controlled service inputs.

**Unknown.** Native RNG seeding, the full collision/footprint rules, the native
scheduler and the subsequent off-map actor lifetime. Native reachability of the
n=63504 count.

**Amended.** EXP-0684 (`SESSION-124`): the native seeding is `srand` at `L00376` through `R0124`, and the cell test and clamp are read (`R1287`, `R0290`); the off-map actor lifetime stays Unknown.

**Amended.** EXP-0813. The fate of a refused member is read (`MISSION-401`). The Unknown on it is closed.

## Defeat branches and the failure panel

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-DEFEAT-045 | Primary fall, scripted outcome and automatic recovery are separate ordered branches of reporter `R0132`; campaign maps load mode zero and cannot take the recovery branch. | High | ● active | [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| MISSION-DEFEAT-046 | The actual failure panel offers Exit to Main Menu and Load Game, and neither choice is an automatic repair command. | High | ● active (amended) | [EXP-0274](../experiments/EXP-0274-defeat-modes/) |

### MISSION-DEFEAT-045

- Reporter `R0132` first requires player `+0x3d != 0` and `+0x28 == 0`.
- For unsigned latch byte `+0x3c >= 2`, only actual mode `server+0x0c != 0`,
  entry-active byte `player+0x3f != 0` and signed primary HP `< -53` reach the
  `R0823` repair at `L03850`, then `R0065` placement at `L06590`, then
  latch zero. Campaign maps load mode zero and cannot take this path. This arm
  dereferences `player+0x34` and has no null-primary guard.
- Below latch 2, a null primary or a nonzero primary stage `+0x13c` writes latch
  2, sends `0xb4` only when joined byte `+0x3e != 0` and actual mode is zero,
  then calls `L06591`, which sets HP to -50 for every actor in the flat
  ownership index.
- Otherwise script loss counter `+0xb3b4 == 1` wins over success `+0xb3ac == 1`.
  These arms have no mode test.
- Network-mode primary fall therefore suppresses this failure packet, not every
  possible scripted failure.
- Latch 2 cannot reach either counter arm. Raising the loss count beyond 1
  cannot by itself produce a later win.
- Primary means `player+0x34`, not any companion.

**Confidence.** High for the ordered gates, the counterexamples and the caller
linkage. The evidence includes no wall-clock recovery delay, no null-primary
recovery safety and no original runtime witness.

### MISSION-DEFEAT-046

- `0xb4 -> client L06592 -> window 0x433/0xff -> 0x431` constructs `L03302`,
  stores the panel at `frontend+0x110` and shows it via `R0361`.
- Constructor vtable `L06593` has `+0x48 = L03304`, a forwarder to
  `R0716`. That base accepts `0x445/0x446`, stores the result through slot
  `+0x84 = R1228`, and posts `0x44c`.
- Close `R0709` matches the actual `+0x110` pointer. Result
  `0x445 -> 0x41e -> R1283` teardown -> `0x421` -> `R0816` main menu when
  the screen word is zero. Any other result -> `0x418`, the save-selection
  panel.
- A later successful selection `0x419` takes the campaign load path `R1284`,
  not the dead-primary repair helper.
- Draw/init slot `+0x78 = L06594` uses title main[141], dialogs[44] for
  `0x445` and dialogs[35] for `0x446`. EN labels are `~Exit to Main Menu` and
  `~Load Game`; RU labels are `Выйти в ~главное меню` and `~Восстановить игру`.
- Load is disabled when `R1169` finds no `game*.sav`.
- The neighboring vtable's handler `R0708` does post `0x41d`, but it is not
  this panel's.

**Confidence.** High for the raw PE vtable/message tables, the localized text
identities and the complete close-selector paths. This is static dispatch, not a
witnessed GUI or a successful load.

**Amended.** By `MENU-565`: Esc closes the page with the result of Load and is not stopped by the disabled Load button.

## Party entry and the drop cell

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-START-001 | `R0065` puts the player's own unit list on the map and never reads the type-6 array; a campaign map usually places nobody for the player, but 4 of the 28 do. | High | ● active (amended, partially retracted, superseded) | [EXP-0096](../experiments/EXP-0096-campaign-mission/), [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |
| MISSION-DROP-002 | The map's whole contribution to the start is one packed cell, and the engine picks from the drop array at random rather than taking the first entry. | High | ● active (amended, superseded) | [EXP-0096](../experiments/EXP-0096-campaign-mission/) |

### MISSION-START-001

- `R0065`, the routine that puts the player on the map, never reads the
  type-6 array. It iterates the player's own unit list at `player+0x20`
  (list-iteration calls to `R0028` at `L06595` and `R0029` at `L06596`) and calls the
  placement routine `R1145` on each.
- The hero (`player+0x34`, tested at `L06597`) goes to the exact drop cell
  with radius `0`. Everything else goes to the same cell with a computed radius
  `ftol(max(5.0, sqrt(nUnits) + [L03914]))` (`L06598`…`L06586`). The
  routine logs `"Error - can't place hero from previous mission on map."`
  (`L06599`) when both attempts fail.
- Its second half is the only place a map could contribute a starting unit, and
  it is dead on shipped data. It looks up a node named `"Humans"`
  (the string argument `L06600` pushed at `L06601`, then the call to `R0475` at `L06602` on `server+0x44`,
  `MISSION-DROP-002`'s map sub-object) and builds one unit per child from a
  `name#id` string. No shipped map has such a node: a label sweep over all 1477
  nodes of all 38 maps finds two containing "human", both ordinary leaf nodes
  bound to triggers (`evidence/audit.txt` §1).
  That entry point is the `World\Mission\<n>.ini` overlay's (`TRIG-INI-012`),
  which the install does not ship.
- Over all 28 campaign maps of both roots the player's slot owns 9 of 2333 type-6
  records, on `41.alm`, `71.alm`, `150.alm` and `151.alm` (`MISSION-389`).
- The type-6 spawner `R0151` installs each record into its owner's own
  containers (`L06603`, `L00295`, `PARTY-WRITE-011`), and the placement walk
  then runs over that container and skips those units (`MISSION-389`).

**Confidence.** High for the positive half: the walk's instruction sequence is
read whole, the `"Humans"` node's corpus absence has its denominator, and
`R0065`'s three callers are enumerated (`EXP-0100`).

**Amended.** EXP-0100 narrowed the headline. The absence clause, that a campaign
map places nobody for the player, is retracted, and so is the discriminator
built on it: "the alternative predicts a nonzero slot-1 count and is excluded
outright" was an argument from a one-map sample, and the corpus has four nonzero
maps. [`retracted.md`](retracted.md) records the clause as superseded. The `"Humans"` lookup's base read "on `mapObj+0x44`".
`R0065`'s `this` is the server singleton (EXP-0100, `MISSION-DROP-002`),
so the lookup runs on `server+0x44`, the map sub-object; its instructions and
behaviour are unchanged. The positive half is otherwise unamended.

**Amended.** `MISSION-389`: the count by the colour id and the clause that the drop overwrites the places of the map are retracted. The owner word is the slot number, the player owns 9 records on 4 maps, and the walk skips each ground unit that stands on the map. `retracted.md` holds the wording.

**Amended.** EXP-0813. A member for whom the search finds no cell is still put into the world list, with the last cell searched as his place (`MISSION-401`).

### MISSION-DROP-002

- `R0065`'s `this` is the server singleton `[L00285]`, not a map
  object. Its caller `R0131` passes its own `this` (`L06604`); that
  `this` carries the mission number at `+0x80` and `SESS-LOAD-009`'s three
  sub-objects at `+0x14`, and it is reached with `ECX = [L00285]` at
  `L06605`.
- The gate is `server+0x0c` and the array is `server+0x6c`, the same memory as
  `(server+0x44)+0x28`, since `server+0x44` is the map sub-object `R0128`
  is invoked on.
- Before the array is consulted, `player+0x60` is a per-player override, gated
  on `server+0x0c` being nonzero (`L06606`…`L06607`); when it is taken the
  array is not read. `server+0x0c` is `arg0 < 2` from the server's constructor
  (`L06608`/`L06609`/`L06610`), and the campaign start passes 2. On the
  campaign path `player+0x60` is therefore never read, and the drop always comes
  from the array or the random fallback (`PARTY-PERSIST-014`,
  `MISSION-DROP-011`).
- The index is `R0861(GetSize() - 1)` (`L06611`…`L06612`), a uniform
  random pick over the array, not `[0]`. On the shipped corpus every map carries
  exactly one word, so the pick is degenerate; an authored map with two would
  diverge from any consumer that hard-codes the first.
- The zero-coordinate fallback is `R0861(0x46) + 0x1e` on each axis
  independently. `R0861(n)` is `(rand() * (n+1)) / 32768`
  (`L06613`…`L06614`: the product is sign-extended to 64 bits, masked with 0x7fff and shifted right by 15) and is therefore
  inclusive of `n`. The range is 30..100, not the `rand() % 70 + 30` that
  `TRIG-DROP-013` published, which is 30..99 and differently distributed. This
  corrects two clauses of `TRIG-DROP-013`.
- Corpus: 38 of 38 shipped maps carry exactly one `0x10002` instant node,
  campaign and loose alike (`evidence/drop-locations.txt`). On 9 of the 10 loose
  root maps it is the map's only script node.

**Confidence.** High. The random index, the override and the RNG's inclusive
bound are each named instructions in two routines read at instruction level; the
38/38 census is exhaustive over the corpus. The amendment touches none of it,
because a displacement's number is what those instructions carry.

**Amended.** EXP-0100: every `mapObj+…` in this claim is `server+…`. The gate
first written as `mapObj+0xc != 0` is `server+0x0c`, identified by its
constructor rather than only located. The behaviour is unchanged; the base name
was not. [`retracted.md`](retracted.md) records the old base name as superseded.

## Win and lose authoring

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-WIN-003 | Every campaign map is won by exactly one authored action, and none of the 10 loose maps outside the campaign can be won at all. | High | ● active (amended, partially retracted) | [EXP-0096](../experiments/EXP-0096-campaign-mission/) |
| MISSION-VIP-004 | A trigger can exist only for the side effect of evaluating its conditions; that is how a protect-this-unit objective is authored, and authorship, not reference, arms it. | Medium | ● active (amended, partially retracted) | [EXP-0096](../experiments/EXP-0096-campaign-mission/) |

### MISSION-WIN-003

- Over the 28 maps in `scenario.res`, the count of instant-4
  (`Force "Mission Complete" state`) nodes is 1, on 28 of 28. Over the 10 loose
  maps at the install root it is 0, on 10 of 10 (`evidence/audit.txt` §5).
- The trigger that carries it is `once = 1` on 28/28 and takes one to three
  condition pairs.
- The action is not unique to one trigger: on `81.alm` four distinct triggers
  reference the same win node and on `130.alm` two do. A consumer binds by node
  id and does not assume a one-to-one map.
- Instant 5 (lose) is authored on 15 of 28 maps, identically on both roots
  (`MISSION-TYP-028`). Check 18 is authored on 7 of 28 EN maps and 6 of 28 RU
  maps (`MISSION-LOSE-025`).
- This is the corpus half of `TRIG-END-009`'s "there is no evaluator for
  victory". A map with two win actions, or a campaign map with none, would have
  refuted the one-authored-action reading.

**Confidence.** High. The enumeration is exhaustive over both corpora with the
instrument named: a whole-payload type-7 walk that tiles every map exactly, so
no node can be missed. The loose-map half is the discriminating case: it
predicts that a skirmish map never ends in victory, which any instant 4 there
would have refuted.

**Amended.** The lose-arm figures read "Instant 5 (lose) appears on 14 of 28 and
check 18 on 8 of 28". [EXP-0161](../experiments/EXP-0161-mission-30/) replaces
them: `MISSION-TYP-028` counts 15 instant-5 maps and `MISSION-LOSE-025` counts 7
EN and 6 RU check-18 maps, the difference being `100.alm`. The same two EXP-0096
figures are already corrected in `MISSION-TYP-010` and `MISSION-VIP-004`
([`retracted.md`](retracted.md)). The win-action census stands.

### MISSION-VIP-004

- `10.alm`'s trigger 11 compares two check-18 nodes with `!=` and has no action
  at all.
- Check 18 writes no slot (`TRIG-COND-003`), so both operands read cells nothing
  ever writes and the pattern is permanently false. Its entire effect is check
  18's own side effect, `session+0xb3b4++`, a loss, when the named unit is dead.
- Being authored arms it, not being referenced. `R0067`'s second pass
  walks every check node and gives each one the next slot in list order whether
  a trigger names it or not (`R0067` decompile, `local_a0` incremented in
  both the runtime arm and the `0x10002` arm). `TRIG-EVAL-001`'s pass evaluates
  every check once per full tick.
- `10.alm` carries one further unreferenced check node, a distance test, which
  is likewise evaluated harmlessly.
- Corpus: 10 check-18 nodes over 7 of the 28 campaign maps.

**Confidence.** Medium. The compile order and the evaluator are read at
instruction level, and the check-18 arm is `TRIG-COND-003`'s. Not discriminated:
whether the compiled check list is the whole node list or only the subset that
passes the builder's per-node validation. The builder skips its slot increment
on a validation failure, and nothing in the shipped corpus separates the two
readings.

**Amended.** The corpus clause's map count was 8;
[EXP-0161](../experiments/EXP-0161-mission-30/) (`MISSION-LOSE-025`) corrects it
to 7 ([`retracted.md`](retracted.md)). The node count 10 stands.

## Dialogue files

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-TEXT-005 | Mission dialogue is not in the map: `Send message` takes a number and the engine opens `main.res::text/battle/m<mission>/event<NN>.txt`. | High / Medium | ● active | [EXP-0096](../experiments/EXP-0096-campaign-mission/) |

### MISSION-TEXT-005

- `R0701` formats `"battle\m%d\event%02d"` (`L03546`) from the
  mission number and the message number, prefixes `"main\text\"` (`L06615`)
  and appends `".txt"` (`L03430`), in three calls at `L06616`, `L06617`,
  `L06618`. It then opens the result at `L03305`.
- The same string block holds `"main\text\battle\m%d\briefing.txt"`,
  `briefmap.txt`, `title.txt` and `tips%02d.txt`. `EnumRefs imm:` gives each
  literal 1 hit, 1 owner, 0 in orphan code.
- The message numbers a map's script raises should be exactly the event files
  shipped for that mission. Over the 28 campaign maps, 223 of 242 raised numbers
  name a shipped file; 19 raised numbers on 7 maps ship no file, and 2 shipped
  files are never raised. `10.alm` is exact both ways, 11 of 11
  (`evidence/message-files.txt`).
- The failure path of `R0701` (EXP-0098) does nothing at all: no window,
  no fallback, no message, no blocked state (`DLG-ABSENT-003`). The 19 unshipped
  raises are 19 silent no-ops, not a discrepancy. Three of them are EN-only: RU
  ships `m100/event09`, `m130/event07` and `m150/event10` from identical scripts
  (`DLG-LANG-010`).
- The files are markup with `<NPC=n,…>` tags whose `n` is an `npc.reg` section
  number, the id space `MISSION-ARM-006`'s npc arm uses.

**Confidence.** High for the path construction: the format string, both
concatenations and the open are named instructions, and the literal's reference
set is enumerated with its instrument's blind spot named. Medium for the
number→file mapping: 223/242 is corpus agreement with 21 exceptions, and the 21
exceptions are still unexplained as authoring.

## Placement arms and the definition lookup

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-ARM-006 | A type-6 placement resolves down one of four arms; the class key, not a flag, is the outer discriminator, and the NPC arm is tested before the definition id. | High | ● active | [EXP-0096](../experiments/EXP-0096-campaign-mission/) |
| MISSION-DEF-007 | The Humans definition lookup searches backwards, never tests index 0 and returns 0, a valid index, on a miss; `DataBinID == 26` is a sentinel, not an id. | High / Medium | ● active (amended) | [EXP-0096](../experiments/EXP-0096-campaign-mission/) |

### MISSION-ARM-006

- `R0151`: `CMP local_34[2],0x1a` splits the record set first.
  `+0x08 >= 0x1a` builds a `Unit` (`new(0x198)`, `R0501`) out of the
  Units collection of `world.res:data/data.bin`, keyed on parameters
  `0x1d`/`0x1e`. Everything below builds a `Human` (`new(0x1e8)`,
  `R0497`) out of the Humans collection.
- Inside the humans band the tests nest
  `if ((flags & 1) == 0) { if (defID == 0 || defID == 0xcdcdcdcd) typeID-arm else definitionId-arm } else npc-arm`.
  A record carrying both the NPC flag and a nonzero `+0x10` takes the NPC arm,
  and its own `+0x10` is never read.
- The NPC arm reaches a definition through `scenario.res::npc.reg`:
  `R1285(L02112, +0x0a)` fetches the npc record and `R0918`
  returns its `DataBinID` at `npc+0x14`.
- Corpus, all 8094 type-6 records of all 38 maps: 6672 Units, 1405
  Humans-by-definition-id, 15 Humans-by-npc, 2 Humans-by-typeID
  (`evidence/placement-arms.txt`).
- This makes `ALM-CLS-038`'s "two overriding paths" precise: they are ordered,
  and the order decides two of `10.alm`'s three script-named units.

**Confidence.** High. The branch order is the routine's own nesting read at
instruction level, and it discriminates against the standing reading directly.
The two records it disagrees about are `10.alm`'s escortee and its mage; the npc
arm's answers are the two people the shipped dialogue names, while `+0x10`'s
answers are generic.

### MISSION-DEF-007

- `R0498(id)` walks the collection at `defs+0xa0` from `GetCount()-1`
  downward (`L06619`…`L06620`). The loop stops at `> 0`, so entry 0 is never
  compared (`L06621 JLE`).
- It compares parameter `0x18`, the Humans `serverID` column, against the
  argument (the parameter number 0x18 is pushed at `L06622` and the comparison is at `L06623`) and falls out with a zero return value
  (`L06624`) on a miss.
- A consumer that treats the return as "index or error" silently places entry 0
  for every unresolved id.
- `R0918` reads `npc+0x14` and returns it unless it equals `0x1a`. In
  that case it composes the template from the npc's own `Flags` tokens: `"Mage"`
  `L06625`, `"Female"` `L06626`, `"MySex"` `L06627`, `"MyClass"`
  `L06628`, each tested by `R1286` (`L06629`…`L06630`).
- This answers what `REG-NPC-058` left Unknown. The ten `DataBinID` values it
  measured as naming nothing in `Templates.ini` include four `26`s, and 26 is
  the sentinel. `[npc21]`, `Flags="Hero,Me,Start"`, is the player's own record.

**Confidence.** High for the lookup's direction, its skipped index and its miss
value: all four are named instructions in a routine read whole. Medium for the
sentinel's meaning: the `== 0x1a` test, the four token literals and their tester
are read, but the arithmetic that turns the tokens into an id is not, and the
remaining six unresolved `DataBinID` entries, `npc25`…`npc30`, are still
unexplained. They carry the five values `42..46`, with `46` twice.

**Amended.** The Confidence paragraph read "the remaining six unresolved
`DataBinID` values `42..46`", which is five integers. EXP-0043's
`evidence/values-scenario_npc.csv` (the table behind `REG-NPC-058`) lists the
six entries: `npc25` 42, `npc26` 43, `npc27` 44, `npc28` 45, `npc29` 46 and
`npc30` 46. The count of six entries and the range `42..46` stand.

## Check slots and mission variables

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-SLOT-008 | A mission variable and a compiled check result share one array, and the shipped corpus already contains a collision, on `60.alm`. | Medium | ● active | [EXP-0096](../experiments/EXP-0096-campaign-mission/) |

### MISSION-SLOT-008

- `R0067`'s second pass assigns `local_a0`, reset to 0 at the head of the
  pass, to each check node in list order. It increments it for both a runtime
  check and a `0x10002` constant (`R0067` decompile: the two increments and
  the preset write `slot[local_a0] = value[0]`).
- `TRIG-COND-003`'s variable read (check 19) and `TRIG-ACT-004`'s variable
  writes (instants 3 and 8) address `session[0xbd34 + p0*4]` with `p0` the
  authored number.
- The two id spaces are therefore the same 100-int array. Any authored variable
  index below a map's check-node count names a cell a check overwrites every
  full tick.
- Corpus, 17 maps use variables. `60.alm` uses indices 32 and 33 while carrying
  64 check nodes, both inside the compiled range; every other map's indices sit
  above its own count (`evidence/audit.txt` §2).
- Shipped maxima: 64 check nodes of 100, 37 triggers of 1000.
- `SAV-711`: a resolution-rejected normal check does not advance the shared
  cursor `R0067` keeps at `[EBP-0x9c]` (`local_a0` above).
  The compare at `L06631` of the local flag at frame offset -0x1ac with 1, branching to `L06632` when unequal, gates the increment at
  `L06633`, so a validation failure shifts every later assignment down by one
  slot.

**Confidence.** Medium. The slot law is read from the builder's own counter, and
the register file is `TRIG-STORE-002`'s. `SAV-711` settles the question this
claim left open and confirms, rather than tightens, the general boundary's
status as an upper bound: a map's check-node count remains the ceiling, but its
highest used slot can sit below it whenever its own build rejected a check. How
many shipped maps' builds did so was not remeasured. The collision remains
established for `60.alm` on the compiled-order reading.

## `10.alm`, the first mission

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-M10-009 | `10.alm`, the campaign's first mission, decodes end to end into 13 triggers, and its win is a two-step escort gated on a kill. | High | ● active | [EXP-0096](../experiments/EXP-0096-campaign-mission/) |
| MISSION-TYP-010 | `10.alm` is structurally typical of the campaign and exceptional in one respect: its win depends on a variable set by walking a placed unit to a coordinate. | Medium | ● active (amended, partially retracted) | [EXP-0096](../experiments/EXP-0096-campaign-mission/) |

### MISSION-M10-009

- 80×80, 28 instant nodes, 16 check nodes (2 of them constants, `0` and `3`), 13
  triggers, 35 placements, 18 structures, 5 roster slots. The type-7 payload
  tiles exactly.
- The win chain is three triggers:
  - Trigger 2 fires when the hero is within 3 of `(36,51)` and the two-member
    group 1 has zero live units. It raises message 1 and hands group 2 to player
    1: the escortee joins the player.
  - Trigger 3 fires when that unit is within 3 of `(56,21)`. It raises message
    2, hands the unit back to player 2, empties its inventory into the hero
    (instant 28) and does `slot[50]++`.
  - Trigger 4 fires when the hero is within 3 of `(66,16)` and `slot[50] != 0`.
    It raises message 3 and wins.
- Trigger 1 carries the drop location `(17,66)`. Trigger 0 is `FALSE == FALSE`,
  the editor's "always" idiom, and starts two patrols. Triggers 5..10 and 12 are
  message-only. Trigger 11 is the VIP pair of `MISSION-VIP-004`.
- The two script-named units resolve through `npc.reg`: `[npc51]`
  `Flags="Human,Female,!Mage,Face"` `DataBinID=509` and `[npc52]`
  `Flags="Human,Mage,!Female,Face"` `DataBinID=510`, which `Templates.ini`
  labels `M10_Witch` and `M10_Merchant`.
- Full rendering, with the map-authored label strings withheld:
  `evidence/trigger-10.txt`.

**Confidence.** High. The whole type-7 payload is consumed exactly, every node
and every trigger is rendered against the install's own
`Description Checks.ini`/`Description Instants.ini` vocabularies, and every
parameter resolves. The win chain is a complete reading of one map, not a
sample.

### MISSION-TYP-010

- Typical: exactly one win action and exactly one drop location, like all 28; a
  `once=1` win trigger, like all 28; message-per-objective as the dominant
  action, with instant 2 at 254 of the 797 shipped instant nodes;
  group-count-is-zero (check 1, 96 nodes) and distance (checks 7 and 15, 184
  nodes) as the dominant tests.
- Exceptional: it is the only campaign map whose win depends on a variable set
  by walking a placed unit to a coordinate rather than by killing something or
  reaching somewhere.
- It carries no instant 5, which 15 of 28 maps do.
- The vocabulary the campaign uses is far narrower than the vocabulary the
  editor declares: 26 of 34 instant arms and 17 of 22 check arms appear at all.
  The tail is long: 9 instant opcodes appear fewer than 10 times each
  (`evidence/audit.txt` §4).

**Confidence.** Medium. This is corpus agreement over an exhaustive walk of both
corpora. Nothing here discriminates against a rival model of what "typical"
means, and the exceptional clause is an observation about 28 maps, not a
statement about the engine.

**Amended.** The instant-5 map count was 14 of 28;
[EXP-0161](../experiments/EXP-0161-mission-30/) (`MISSION-TYP-028`) corrects it
to 15. The 14 is in [`retracted.md`](retracted.md).

## Drop override and seating

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-DROP-011 | Exactly one instruction writes `player+0x60`, in session opcode `0x32`, and its value is the current cell of one of the player's own units; the campaign path never reads it. | High / Medium | ● active (amended) | [EXP-0100](../experiments/EXP-0100-party-origin/) |
| MISSION-SEAT-012 | Seating a unit is a bounded random-then-raster search around the drop cell; it can fail per unit, leaving the surplus off the map, and the mission starts anyway. | High / Medium | ● active (amended, partially retracted) | [EXP-0100](../experiments/EXP-0100-party-origin/), [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md) |

### MISSION-DROP-011

- This is the open item `formats/mission/format.md` names.
- Instrument: `EnumRefs disp:60`, whole image, 602 hits over 318 owners, 2 in
  orphan code: the address computation at stack offset +0x60 at `L06634` and the load from offset 0x60 of an object at `L06635`,
  both in the code-region region, far from any `Player` method, one of them a
  stack displacement.
- Reduced by the field's own `u16` width, per the rule EXP-0066 set: 42 of the
  602 are byte-wide or 16-bit-wide, and five are 16-bit-wide. They are three reads in
  `R0065` (`L06636`, `L06637`, `L06638`), the constructor's zero
  (`L06639`, `R0201`) and the 16-bit store to offset 0x60 at `L06640` in
  `R0061`.
- Not one of the 37 byte-wide hits is on a `Player`. The only two that store
  (`L06641`/`L06642`, `R1138`) write an object whose `+0x54` was set
  to `0xe` two instructions earlier and whose `+0x61` is the next field; a
  `Player`'s `+0x64` is a `CString`.
- No dword hit at displacement `0x60` lies in `L06643..L06644` or
  `L06645..L06646`, the ranges the `Player` methods occupy. A dword store
  there would have to span `+0x60` and `+0x64`.
- The writing arm (`SESS-CMD-016`'s `0x32`, at `L06647`) resolves an actor
  from the command's `(slot, unit id)` pair and reads that actor's own cell as
  two bytes (`R0299`/`R0300`). It packs them `x | (y << 8)`, the
  packing `R0065` unpacks, and stores the word on `[actor+0x14]`, the
  actor's owning `Player` (`L06648`…`L06640`).
- The override is "start the next map where this unit is standing now" where it
  is read at all. `R0065` reads it only when `server+0x0c` is nonzero,
  and the campaign start leaves that field 0, so on the campaign path the
  override is never read (`MISSION-DROP-002`). `SESS-CMD-016` graded `0x32`
  Medium for want of a name; this is the name.

**Confidence.** High that the writer is unique: a whole-image displacement
sweep, the width filter stated with both halves, its two orphan hits read and
excluded by address, and the dword band checked inside the owning class's own
ranges. High for what the arm computes: nine consecutive named instructions. High
that the campaign path never reads it: the gate at `L06606`…`L06607` and
the campaign start's argument 2 are instruction-level (`MISSION-DROP-002`).
Medium that the meaning is "enter the next mission here" where `server+0x0c` is
nonzero: the packing and the destination are read, the command's provenance is
not, and `SESS-CMD-015` already says nothing shows what fills the command pool.
This sweep's own blind spot: a `memcpy`/`REP MOVSD` over a `Player` carries no
displacement at all.

**Amended.** EXP-0155 (`TRIG-CAST-033`) identifies the object of the two byte
stores in `R1138` as the temporary casting actor for trigger instant 21,
not a message record ([`retracted.md`](retracted.md)). The writer enumeration
and the `Player+0x60` conclusion are untouched. `MISSION-DROP-002` (EXP-0100)
bounds the override's reach: `R0065` reads `player+0x60` only when
`server+0x0c` is nonzero (`L06606`…`L06607`), that field is `arg0 < 2` from
the server's constructor, and the campaign start passes 2. The clause "start the
next map where this unit is standing now" was stated without that gate; it holds
only where `server+0x0c` is nonzero, and on the campaign path the drop comes from
the array or the random fallback.

### MISSION-SEAT-012

- `R1145(x, y, r)` has two phases.
  - Phase one: `tries = r·r/2 + 1`, `half = r/2`, then up to `tries + 1` random
    attempts at `(x − half + rand(r), y − half + rand(r))`, each tested by
    `R1287` on the world (`L06649`…`L06650`).
  - Phase two, only if `r > 0`: an exhaustive raster of the whole square
    `[x ± half] × [y ± half]`, x outer and y inner; the first free cell wins
    (`L06651`…`L06652`).
- If neither phase finds a cell the routine returns 0 without committing, and
  the caller logs `"Error - can't place hero from previous mission on map."`
  (`L06599`) for any member, although the string names only the hero. On
  success `R0050` commits the actor to the world (`L06653`).
- Order and radius come from the walk: the flat index in list order. The hero
  (`player+0x34`) is tried first at the exact cell with `r = 0`, where the box
  is one cell and both attempts are that cell, since `R0861(0)` is 0. A
  hero seated there keeps that cell. A hero that fails there, and every other
  member, is tried at `r = ftol(max(5.0, sqrt(n) + [L03914]))` with `n` the
  flat index's own count (`L06654`…`L06586`, `L06597`…`L06655`;
  `MISSION-SCATTER-053`).
- The drop cell applies to all members, not one, and the box grows with the
  party. The seat is a search over a bounded box, so a party larger than the
  box's free cells leaves the surplus in the collections and off the map, with a
  log line and no other consequence. Neither the walk nor `R0131` tests
  the count against anything.

**Confidence.** High for both phases, the failure return and the radius: three
routines read at instruction level, each bound named by its own instruction.
Medium that a failed seat has no further consequence: the walk's per-actor tail
runs unconditionally afterwards and nothing there re-tests the return, but the
actor's later behaviour off-map was not followed.

**Amended.** The order clause read "Every member is then tried at
`r = ftol(max(5.0, sqrt(n) + [L03914]))`". `MISSION-SCATTER-053` (EXP-0365,
`evidence/instructions.tsv`) replaces it: a nonzero return from the hero's
radius-0 call at `L06656` skips the computed-radius call (`L06657`,
the branch to `L06589` at `L06658`). A seated hero keeps radius 0; only a failed hero and
every nonhero enter the computed-radius call. Both phases, the radius expression
and the failure return stand.

**Amended.** EXP-0813. The member without a place is followed (`MISSION-401`): he keeps the last cell of the scan, is in the world list but in no cell, and enters the map's cells with his first step.

## Mission end: counters, latch, close and stepping

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-END-013 | The reporter's outcome equality tests sit behind an earlier latch and mode branch; they are not symmetric outcome-change notifications. | High | ● active (partially retracted, amended) | [EXP-0101](../experiments/EXP-0101-mission-end/), [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| MISSION-LATCH-014 | The outcome counters only rise, nothing clears them inside a mission, and check 18 increments on every evaluation, so "outcome > 0" is the wrong predicate. | High / Medium | ● active (amended) | [EXP-0101](../experiments/EXP-0101-mission-end/) |
| MISSION-PATH-015 | The failure panel closes to the main menu or to save selection through the base close handler, not through its own `0x41d` post. | High | ● active (partially retracted, amended) | [EXP-0101](../experiments/EXP-0101-mission-end/), [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| MISSION-STOP-016 | Panel pause and session teardown are different gates: campaign idle skips the stepper while an outcome panel is shown, although the run dword stays 1. | High | ● active (partially retracted, amended) | [EXP-0101](../experiments/EXP-0101-mission-end/), [EXP-0274](../experiments/EXP-0274-defeat-modes/) |

### MISSION-END-013

- `R0132` requires `player+0x3d != 0` and `player+0x28 == 0`.
- Latch byte `+0x3c >= 2` enters a separate recovery arm and cannot reach the
  counters in that invocation. Actual `server+0x0c == 0` skips recovery without
  clearing the latch. Nonzero mode additionally requires `player+0x3f != 0` and
  signed primary HP below -53.
- Below latch 2, an absent primary or a nonzero primary stage takes precedence.
  Otherwise loss `session+0xb3b4 == 1` precedes win `+0xb3ac == 1`, with
  announcements `0xb4`/`0xb5` and latches 2/1. Neither counter arm tests mode.
- Win-to-loss is locally admissible.
- `MISSION-DEFEAT-045` and `SESS-DEFEAT-064` carry the complete caller and mode
  scope.

**Confidence.** High for the named instruction paths and the discriminating
branch/vtable counterexamples. No original runtime timing or GUI observation is
claimed.

**Amended.** EXP-0274 refutes two clauses ([`retracted.md`](retracted.md)):
loss-to-win merely because the loss count passes 1, and unqualified automatic
latch clearing. Latch at least 2 is an earlier branch that cannot reach the
counters; actual mode zero skips replacement; nonzero mode needs entry-active
and HP below -53 before reset; incrementing the loss count beyond 1 is
insufficient.

### MISSION-LATCH-014

- All four writers are increments, never stores:
  - instant arm 4, `L06659`, an in-place increment of the field at `+0xb3ac`;
  - instant arm 5, `L06660`, an in-place increment of the field at `+0xb3b4`;
  - check arm 18, `L06661`, an in-place increment of the field at `+0xb3b4` (`R1288`, gated on the
    unit's state being `0x10`);
  - a fourth in orphan code: `L06662` load, `L06663` increment, `L06664`
    store, of `+0xb3ac`, inside `ORPHAN[L06665..L06666]`.
- The only routine that clears either is `R1289` (`L06667`,
  `L06668`), whose callers are three constructors (`EnumRefs callto:R1289`: 3
  hits / 3 owners / 0 orphan). No mission-end, win or lose path resets them.
- Check 18's increment is a side effect of evaluating the check, and
  `TRIG-EVAL-001` evaluates every check once per full tick. One dead VIP drives
  the counter up without bound, and the reporter matches on exactly one tick.
- Consumer consequence: a reader that fires on `counter > 0` announces a loss
  every tick. One that lets two win actions execute in the same trigger pass
  steps `0 → 2` and announces nothing.
- Corpus (`evidence/outcome-census-en.txt`, `-ru.txt`): of 28 campaign maps, 8
  EN / 7 RU can drive lose past 1, and 2 can drive win past 1: `81.alm` with 4
  win-firing triggers, `130.alm` with 2.

**Confidence.** High for the writer set and the clearing set. Both enumerations
name their instrument: `disp:` sees orphan code and is what printed the fourth
writer, and `callto:` runs on the repaired table with 0 orphan. That writer's
increment carries no displacement of its own, the case `AGENTS.md` rule 5 names.
Medium for the fourth writer's role: its dispatcher was not located, its jump
table at `L00517` has 0 references by immediate and 0 by displacement
image-wide, and 163 of the 165 bytes before its first case are never
disassembled, so its reachability is open.

**Amended.** By `MENU-388`: the displacement census also finds increments of `+0xb3ac` at `L23785` and `L13162`. No
direct call or stored address of `L20458`, `L13162` or `L23786` was found. That the counters only rise stands.

### MISSION-PATH-015

- `0xb4 -> 0x433/0xff -> 0x431` builds the panel at `frontend+0x110`.
- Constructor `L03302` installs vtable `L06593`; slot `+0x48` contains
  `L03304`, forwarding the base close handler.
- Handler `R0708` belongs to the neighboring class (slot `L06669`).
- The actual close dispatcher `R0709` matches `+0x110`, then posts `0x41e`
  for result `0x445`, otherwise `0x418`. Exit takes teardown
  `R1283 -> 0x421`; with screen word zero, `R0816` opens the main menu.
  Load opens save selection.
- The separate `0x41d` phase-2 zero-win-flag branch still targets `0x41e`, but
  it is not the actual failure panel's upstream hop.
- `MISSION-DEFEAT-046` is the corrected failure programme. Success Continue's
  control and result `0x446` are `MISSION-VICTORY-029`, its handler
  `MISSION-VICTORY-030`, its input programme `MISSION-VICTORY-031` and the
  reachability it leaves `MISSION-VICTORY-033`.

**Confidence.** High for the named instruction paths and the discriminating
branch/vtable counterexamples. No original runtime timing or GUI observation is
claimed.

**Amended.** EXP-0274 refutes the clause that the failure panel's class handler
`R0708` posts `0x41d` ([`retracted.md`](retracted.md)). The failure
constructor installs `L06593`, whose message slot is `L03304`; the base
close and the `+0x110` pointer arm choose `0x41e` or `0x418`; the borrowed
`R0708` is in the neighboring vtable `L06670`. The success cross-reference
read "`MISSION-VICTORY-034` owns success Continue". `MISSION-VICTORY-034` is
mission-completion restore and the latch reset; Continue's control, result and
handler are EXP-0233's `MISSION-VICTORY-029`…`031` and `MISSION-VICTORY-033`.

### MISSION-STOP-016

- Stepper `R0147` requires `server+0x2c != 0`. Start `R0512` sets it, and
  teardown `R0826` clears it and both clocks. Construction and `R0414`
  deserialization also write this field.
- Campaign idle `R0560` skips the stepper while phase `frontend+0x6bc == 2`
  and screen mask `+0x3dc & 0x4008 != 0`. Both outcome panels use `R0361`,
  which sets bit 8 for them. The world therefore does not keep stepping until
  dismissal merely because the run dword remains 1.
- Network authority/client paths do not inherit this campaign-only idle gate
  (`SESS-DEFEAT-065`).
- Teardown clears participant `+0x3d`. Retained human-type actors in
  `[0x21,0x3f]` have HP/MP restored and stage cleared without the XP-loss leaf.
  This teardown does not clear player outcome byte `+0x3c`.

**Confidence.** High for the named instruction paths and the discriminating
branch/vtable counterexamples. No original runtime timing or GUI observation is
claimed.

**Amended.** EXP-0274 refutes two clauses ([`retracted.md`](retracted.md)): that
nothing about the outcome stops the simulation, and the old exhaustive claim of
exactly two writers of `server+0x2c`. Campaign idle checks phase 2 and screen
`0x4008` before calling the stepper, and outcome panels set bit 8. Construction
and deserialization also write the run dword, and pause precedes teardown
without requiring a run-dword write.

## Outcome scripts across the two roots

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-ROOT-017 | `rom.exe` is identical in the two releases but the campaign script is not, so a mission-outcome measurement names its root or it is not made. | Medium | ● active (amended, partially retracted) | [EXP-0101](../experiments/EXP-0101-mission-end/) |
| MISSION-VIP-018 | A protect-this-unit objective can announce its loss only because no shipped map names one unit in two VIP nodes, and that is a corpus fact, not a rule. | Medium | ● active | [EXP-0101](../experiments/EXP-0101-mission-end/) |

### MISSION-ROOT-017

- `rom.exe` is identical: sha256
  `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`, 1 977 344
  bytes, byte for byte in `gameversions\en\rom.exe` and
  `gameversions\ru\ROM.EXE`. Every instruction this experiment cites holds on
  both.
- The scripts are not. Comparing each campaign map's type-7 payload byte for
  byte, 26 of 28 are identical.
  - `140.alm` differs with every counted quantity equal, so its 42 816 bytes
    differ only where the census does not read: the 64-byte label and name
    fields.
  - `100.alm` differs in substance: EN 65 596 bytes with 1 VIP node and 2
    lose-firing triggers, against RU 63 636 bytes with 0 and 1.
- The loose maps differ too: EN ships 10 at the install root, RU ships 6.

**Confidence.** Medium. The census is exhaustive, byte-exact over both
corpora, with its instrument named: a whole-payload type-7 walk that tiles 38/38
on EN. It does not establish why `100.alm` was re-authored, and the `140.alm`
reading that only text differs is inferred from the counts agreeing, not from
decoding the label fields.

**Amended.** [EXP-0124](../experiments/EXP-0124-script-arms/) refutes the clause
"RU's `Horror.alm` is the one map of either corpus whose type-7 payload does not
tile exactly", and with it the instrument figure "33/34 on RU"
([`retracted.md`](retracted.md)). `ru/Horror.alm` has no type-7 record: it holds
four records, typeIds 0..3, and tiles exactly. The RU corpus is 28 campaign maps
plus the 5 loose files that carry a script, and an independent walk reports
33/33 with nothing unparsed. `ALM-CORP-060` publishes the file, two-byte diff
included. The `rom.exe` identity, the 26/28 identical scripts, `140.alm`,
`100.alm` and the 10-vs-6 loose-map counts stand.

### MISSION-VIP-018

- `MISSION-VIP-004` establishes what check 18 does; this claim measures what its
  repetition costs.
- k VIP nodes naming the same unit add k to `session+0xb3b4` in one trigger
  pass, and `MISSION-END-013`'s reporter matches only `== 1`. A map with two VIP
  nodes on one unit could never announce that unit's death.
- Census over both roots, grouping every check-18 node by its `Par0`; the
  install's own `Description Checks.ini` `[Group18]` gives `Name=VIP`,
  `Par0_Value=Target_Unit`. EN: 7 maps carry check-18 nodes
  (`10 20 31 91 100 110 150`), 10 nodes over 10 distinct units. RU: 6 of the
  same set (`100.alm` carries none there).
- The maximum number of nodes on any one unit is 1 on every map of both roots.
  The predicted failure is reachable in the format and absent from the shipped
  data.

**Confidence.** Medium. A census with its denominator can show that a shape does
not occur, never that it is impossible. The mechanism half rests on
`MISSION-END-013`'s `== 1` and `TRIG-EVAL-001`'s once-per-pass, both High, but
the boundary it draws for an authored map is an upper bound.

## Opening view

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-VIEW-019 | At mission start the engine brings the view to the hero through network message `0xab`, not through a store to the view, so a whole-image sweep on the view's own fields cannot find it. | High / Medium | ● active | [EXP-0118](../experiments/EXP-0118-map-view/) |
| MISSION-VIEW-020 | The view position is also persisted under `[View] X` / `[View] Y` and restored on the mission-entry routine itself, so the opening camera is not one decision. | Medium | ● active | [EXP-0118](../experiments/EXP-0118-map-view/) |

### MISSION-VIEW-019

The chain, all of it named instructions:

1. Session command opcode `0x4`, the byte at `cmd+0x9`, reaches the arm at
   `L06671`, which calls `R0131` (`L06672`, `callto:` 1 hit / 1
   owner). The opcode is resolved by brute force over `R0061`'s own index
   table: `L02521`-style dispatch at `L06673`…`L06674`, byte table
   `L00564`, arm table `L03265`, both roots identical on all 189
   entries.
2. `R0131` is `MISSION-DROP-002`'s routine: it runs `MISSION-START-001`'s
   placement walk `R0065` (`L06675`).
3. Immediately after the walk, gated on the player having a hero
   (the 32-bit compare with zero at `L06676`, `MISSION-START-001`'s
   `player+0x34`), it fills the static message object at `L02444`, the
   buffer `DLG-PATH-002` names. It writes opcode `0xab`
   (a byte store at message offset 0x9 at `L06677`), the player's slot at `+0x7`
   (`L06678`), and the hero's own cell at `+0xa` and `+0xe`, read by
   `R0299`/`R0300` (`L06679`, `L06680`), the pair
   `MISSION-DROP-011` names for reading an actor's cell as two bytes. It then
   dispatches the message (`L06681`).
4. On the client, `R0509`'s arm for opcode `0xab` and for no other value
   (byte table `L02523`, arm table `L02524`, 189 entries, both roots
   identical) computes `ScrollTo(pkt[+0xa] − visCols/2, pkt[+0xe] − visRows/2)`
   (`L06682`…`L06683`). It is gated on `campaign+0x3c8 == 0` (`L06684`);
   mission entry sets that field from its own argument at `L06685`. This is
   `SESS-VIEW-031`'s message `0x406` and the centring expression the Alt+digit
   group hotkey uses.

The opening origin is therefore `clamp(heroCell − viewportSpan/2)` under
`SESS-VIEW-030`'s band: at 640×480 that is `hero − (7,7)`, at 800×600
`hero − (10,9)`, at 1024×768 `hero − (13,12)`.

Only two instructions in the whole image write `0xab` into a message opcode
(`EnumRefs re:.*0xab$`, 2 hits / 2 owners / 0 orphan). The second, `L06686` in
`R1290`, builds the same message on the `server+0x00 % 5 == 0` sub-tick
from a unit's cell, and no instruction in that routine hands it to a dispatcher.
Its constructor chain `R0546`→`R1291` only zeroes fields and
installs vtables `L02445`/`L06687`, so there is no self-enqueue either,
and the object dies in the frame.

**Confidence.** High for the whole chain: four routines read at instruction
level, both dispatch tables resolved by brute force over their own index bytes
rather than transcribed, and every cited address re-read from both roots. Medium
for the ordering against `SESS-VIEW-029`'s `[View] X/Y` restore: both writers
exist on the mission-entry path, and which lands last was not established
because the command queue between `R0131` and the client arm was not
followed. Medium that `R1290`'s message is inert: the absence of a
dispatch is read from that routine and its two constructors, an absence over
three routines and not over the image.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

### MISSION-VIEW-020

- `R0099` is `SESS-LOAD-009`'s only campaign caller of `R0512`
  (`L06688`) and the routine that clears the view's landscape pointer on the
  way in (`L06689`). It later reads both keys through the `.reg` int getter
  `R0452` and stores the results straight onto the view
  (`L06690`…`L06691`).
- `R0098` does the same (`L06692`…`L06693`), and `R0084`
  writes the pair back out (`L06694`…`L06695`).
- The same store carries `CurrentState/InBattle`, `Character/Name`,
  `GameOptions/*`, `Objects/Group%d`, `Inventory/IsOpen`, `SpellBook/IsOpen`,
  `Projectiles/*` and `Fog/*` (`StrDump fnstr:R0099`). It is the session's own
  persisted state, not a map or a registry key.
- The restore is a no-op when the key is absent: the default handed to the
  getter is the field's current value, and the getter returns it on a miss
  (`L06696`). The pair can only carry a previously saved origin forward.
- Two entries later the same routine restores the two panels (`L01648`,
  `L01649`), which re-enters `R0387`, recomputes `visRows` and
  re-clamps the vertical origin (`SESS-VIEW-028`).
- A consumer that models the opening camera as one decision will be wrong on one
  of the two paths.

**Confidence.** Medium. Every instruction in the chain is named and re-read on
both roots, but three inputs a High grade needs are not established: which file
backs the store, whether a shipped save carries a `[View]` section at all, and
where this restore falls relative to `MISSION-VIEW-019`'s packet. The weakest
input is the store's own contents, which is not a fact about the image.
The EN and RU `rom.exe` are one image (SHA-256 `942e9b72…`), so their agreement
on this code read is not independent corroboration.

## Documents and payment

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-DOC-021 | A document's value is formatted straight into a resource path, and the document collection is campaign state that a save carries. | High / Medium | ● active (amended) | [EXP-0151](../experiments/EXP-0151-mission-documents/) |
| MISSION-MONEY-022 | A per-mission `Payment` is a completion grant, not an entry grant. | High / Medium | ✔ promoted (amended) | [EXP-0152](../experiments/EXP-0152-money-cycle/) |
| MISSION-DOC-023 | Mission 10's three text-document entries exist before hero creation and before the first playable tick. | High | ✔ promoted | [EXP-0154](../experiments/EXP-0154-campaign-start/) |

### MISSION-DOC-021

- `R1292` forks on the element's kind and builds the path with one
  `sprintf` each: kind 0 → `graphics\interface\Docs\%d.bmp` (`L06697`), kind
  1 → `main\text\Docs\%d.txt` (`L06698`). The first component names the
  archive.
- Both resolve exactly. `main.res` ships `text/docs/1.txt`…`4.txt` and
  `graphics.res` ships `interface/docs/1.bmp`, on both roots, and the registry's
  4 text and 1 picture values cover them 5/5, with no unused file and no
  unresolved value.
- A text document is read whole by `R1293` (open, read the node's whole
  length, append one NUL, assign to element `+0x0c`) and wrapped by
  `DLG-WRAP-009`'s `R0726(element+0x24, text)` into the string array at
  `+0x10`. A picture is loaded into `+0x08` with no layout.
- Lifetime is the whole campaign, and the record is in the save file.
  `R1294` writes the collection as `u32 count` then `count` pairs of
  dwords; `R1295`/`R1296` push exactly `(this,4)` and
  `(this+4,4)`, the value and the kind, and nothing else. It runs with
  `ECX = app+0x548`, the campaign record, called at `L06699` from
  `R0084`, whose string operands are the save tail store's own keys
  (`Fog/Data`, `Projectiles/*`, `View/*`, `Character/Name`).
- `R0434` reads the collection back from `R0098` and
  `R0099`, the two mission-entry routines (`MISSION-VIEW-020`).
- Measured on all 15 preserved saves: the run sits uncompressed at the end of
  the file. Exactly three (trailer, count) readings fit every file, and only
  `trailer=32 count=3 (1,1)(2,1)(3,1)` reproduces `[Mission10] AddTextDocument`;
  the other two are sub-runs of it. The 32-byte trailer's first dword is 10, 20
  or 30 across the corpus, the campaign's mission number.
- The save's tail key-value store carries no document leaf: 19 leaves on 14
  saves, 15 on the town-screen save.

**Confidence.** High for the two path rules and the 5/5 resolution: two literals
are read from the section bytes, and the resource sets are exhaustive on both
roots. High for the record's field set and its 8-byte stride: the serializer and
both element helpers are read whole. Medium for the save location: the run was
found by walking backwards from EOF, the 32-byte trailer between it and EOF is
unattributed, and no save from a campaign past mission 30 was available. A save
past mission 50 must read count=4 with (4,1) appended, and past mission 60
count=5 with (1,0).

**Amended.** `SAV-1783`: the fork tests the kind against 0 only, so every nonzero kind is the text path, not kind 1 alone.

### MISSION-MONEY-022

- `R1297` loads `[Mission<n>] Payment` into mission-record `+0x0c`. The
  mission-completion path passes that field to `R1298`, while mission
  entry has no corresponding read (`REG-SCN-067`).
- Both preserved roots carry 24 mission sections, 9 with non-zero `Payment`:
  `1000, 700, 3000, 5000, 70000, 40000, 120000, 350000, 700000`, total
  1,289,700.
- G2: `Payment` is one 32-bit REG scalar; widening it changes `scenario.reg`
  bytes and the mission-record layout.

**Confidence.** High for the key, the field, the timing and the two-root corpus.
Medium for interpreting the value as a purse credit: `R1298` was not read
through, so the evidence identifies timing and source but does not independently
prove sign, recipient or that the callee reaches `Player+0x38`.

**Amended.** `MISSION-103` reads `R1298` and the session arm it feeds: the value reaches `Player+0x38` unnegated. The sign and recipient clause is read (High for the arm); the transport stays Medium.

### MISSION-DOC-023

- The new-campaign state machine constructs the session, resets the campaign
  record, and calls `R0755(10)`. Its loader appends
  `[Mission10] AddTextDocument = {1,2,3}` as `(1,1)`, `(2,1)`, `(3,1)` to the
  collection at campaign record `+0x144..+0x154`.
- The panel reads that collection. The separate access item is not implied by
  its contents.
- Both roots carry the same values.

**Confidence.** High: instruction ordering plus both-root registry reproduction.

## `30.alm` and its side mission `31.alm`

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-M30-024 | `30.alm` decodes end to end, byte-identical on both roots, and its win is one distance test with no precondition. | High | ● active (amended) | [EXP-0161](../experiments/EXP-0161-mission-30/) |
| MISSION-LOSE-025 | `30.alm` has no script-authored way to lose, and eleven of the 28 campaign maps, the same set on both roots, are in the same position. | High / Medium | ● active (amended) | [EXP-0161](../experiments/EXP-0161-mission-30/), [EXP-0633](../experiments/EXP-0633-sav-load-reads/) |
| MISSION-CURE-026 | `30.alm` hands the hero a quest item and consumes it at the destination, but nothing in the map ever tests for it. | High / Medium | ● active (amended) | [EXP-0161](../experiments/EXP-0161-mission-30/) |
| MISSION-PAIR-027 | `31.alm` is a standalone side mission attached to mission 30's town phase, not a stage of mission 30, and the `N`/`N+1` pairing does not cover the campaign. | Medium | ● active | [EXP-0161](../experiments/EXP-0161-mission-30/) |
| MISSION-TYP-028 | `30.alm` is structurally typical of the campaign and exceptional in being unlosable; `MISSION-TYP-010`'s instant-5 map count is 15, not 14. | High / Medium | ● active | [EXP-0161](../experiments/EXP-0161-mission-30/) |

### MISSION-M30-024

- 80x80, format version 990, 10 records, container and type-7 payload both
  tiling exactly: 15 instant nodes, 10 check nodes, 8 triggers.
- The same bytes on both roots: sha256 `56a10d9d…` for the archive member on EN
  and RU alike, which is stronger than `MISSION-ROOT-017`'s payload-level
  census.
- `trig[0]` is dropped by `TRIG-BIND-010`'s zero-left rule, and its drop cell
  (15,69) reaches the start through the build-time drop table instead, leaving 7
  live triggers.
- `trig[7]` is `constant 0 <= constant 0`, always true, and runs instant 12 with
  `Unit=10001`, `Item=6`.
- `trig[6]` carries the map's only instant-4 node. Its only condition is check
  node opcode 6 (`Distance between units`, `TRIG-DIST-014`'s Chebyshev metric,
  `0xff` when either unit is dead) between unit 10001, the first hero ordinal
  (`TRIG-REC-011`), and unit 56, compared `<= 3`. Unit 56 is `npc.reg [npc53]`,
  `DataBinID=511`, placed at cell (65,15). The trigger's action list is message
  16, two instant-13 removals, then the win.
- `trig[1]` and `trig[3]` read the same check node, `c1` on group 8, both
  `== constant 0` and both `once=1`, so messages 7 and 8 fire together when that
  group dies. The group-5 check node the second trigger is named after is read
  by nothing.
- Three check nodes and four instant nodes are named by no trigger, including a
  `+1000` money grant to player 1. A fifth instant, the drop location, is named
  only by the trigger the builder drops and reaches the start through the drop
  table instead.
- One label disagrees with its own opcode, and the corpus says a label is not
  evidence: of 1467 nodes, 103 carry the catalogue name of their own opcode,
  1362 carry author free text, and 2 carry a catalogue name belonging to a
  different opcode.
- Rendering with the map-authored strings withheld: `evidence/script-30-31.txt`.

**Confidence.** High. The whole type-7 payload is consumed exactly on both
roots, every node and every trigger renders against the install's own
`Description Checks.ini` / `Description Instants.ini` vocabularies, and every
parameter resolves. The same walk reproduces `MISSION-M10-009`'s reading of
`10.alm` and ten separately published corpus counts before it is pointed at this
map.

**Amended.** `10001` is the primary character, not a roster position, and an ordinal above it names a role (`TRIG-HEROORD-075`, `TRIG-HEROTPL-076`); the wording "the first hero ordinal" in this card is positional.

### MISSION-LOSE-025

- The map authors one instant-5 node that no trigger names, and it authors no
  check-18 node at all.
- Both halves matter because the two arms are armed differently. An instant-5
  node fires only when a trigger's action list reaches it. A check-18 node is
  armed by being authored (`MISSION-VIP-004`): the builder gives every check
  node a slot and the evaluator runs every check once per full tick. The lose
  test is therefore referenced instant-5 nodes plus authored check-18 nodes, and
  for this map both are zero.
- Corpus (`evidence/outcome-census.txt`): 15 of 28 maps author an instant-5 node
  and 12 of those reach it. The check-18 nodes sit on 7 EN maps (10 nodes) and 6
  RU maps (9 nodes). The difference is `100.alm`, whose EN copy carries a
  check-18 node and whose RU copy does not, an independent reproduction of
  `MISSION-ROOT-017`'s "EN … with 1 VIP node … against RU … with 0".
- `MISSION-VIP-004`'s "10 check-18 nodes over 8 of the 28 campaign maps" is
  corrected to 7 here.
- The maps with neither are `30`, `41`, `51`, `61`, `80`, `90`, `120`, `121`,
  `131`, `140`, `141`: 11 of 28, and the set is identical on both roots.
- Every one of the 28 authors exactly one instant-4 node, and every one is
  reached.

**Confidence.** High for the census: it is exhaustive over both roots, and a
second independent instrument, EXP-0155's `tools/trigclosure`, reports the same
authored and referenced counts. Medium for "the mission cannot be lost", which
is scoped to the map's own script. This experiment did not search for an
engine-level loss condition such as the loss of the whole party, and nothing it
establishes rules out `MISSION-END-013`'s counter being reached from outside the
script.

**Amended.** "An instant-5 node fires only when a trigger's action list reaches it" is
narrowed: an Outpost linked to an instant runs it without a trigger, a link that the
nonzero-mode builder `R0431` (the only linker found) or a SAV's restored `+0x8c` supplies
(`MISSION-099`). For `51.alm` in mode zero no such
route exists (`MISSION-098`).

### MISSION-CURE-026

- `trig[7]`, the always-true start trigger, runs instant 12 with `Unit=10001`
  and `Item=6`. By `TRIG-ADDITEM-027` that creates class 14 index 30 from
  `ITEM-CODE-029`'s factory and adds it to the first hero's own container,
  taking nothing from anywhere.
- The win trigger's action list then runs two instant-13 nodes,
  `resolve and destroy item` (`TRIG-ACT-004`), with the same code, against unit
  10001 and unit 10002. 10002 is the second hero ordinal, which exists because
  `[Mission30] AddHero=22` inserts a companion before the mission starts. The
  pair covers both possible carriers.
- The item is not a condition of anything. The editor vocabulary contains check
  17, `Item in inventory`, and the campaign authors 23 of them; `30.alm` authors
  none. Its ten check nodes are four group-population tests, two constants, two
  point-to-unit distances and two unit-to-unit distances, and no node in the map
  reads an inventory.
- The map's own type-8 loot is four records at cells (28,56), (32,31), (39,64)
  and (36,42), none of them the script's item and none at the destination.

**Confidence.** High for the mechanism: both arms are published claims, the node
parameters resolve exactly, and the absence of an inventory test is an
exhaustive enumeration of ten check nodes rather than a search. Medium for what
the object is: `ITEM-CODE-029` records the three constructor arguments as
Unknown, so beyond class 14 index 30 the only evidence for the object's identity
is the map author's own label text, and `evidence/label-audit.txt` shows author
label text is unreliable in this corpus.

**Amended.** `10002` is a mage of the sex opposite the primary's, not a second roster position, and `10001` is the primary character (`TRIG-HEROORD-075`, `TRIG-HEROTPL-076`); "the second hero ordinal" and "the first hero" in this card are positional wording.

### MISSION-PAIR-027

- `scenario.res` holds 28 maps: fifteen numbered in tens from 10 to 150, and
  thirteen `N+1` maps. `10.alm` and `20.alm` have no partner.
- `scenario.reg` `[Mission30]` carries `ShopMission=31`, which `REG-SCN-064`
  reads as the shop building's offer list, and `[Mission31]` carries
  `Payment=700`.
- The two maps share no node: a record-by-record and node-by-node comparison
  differs at every compared position (`evidence/diff-30-31.txt`). `31.alm`'s
  type-4 record is empty where `30.alm`'s is 560 bytes, and `31.alm` carries its
  own single instant-4 node, its own trigger-run instant-5 node and three
  check-18 nodes.
- Its win is a three-step rescue: three `check 15` (`TRIG-NEAREST-029`) arrivals
  at cells (17,52), (27,43) and (66,37), each handing one placed unit to player
  1 with instant 19 and incrementing mission variable 50 with instant 8, then a
  trigger on `variable 50 == 3`. Its lose is a check-18 trigger over the same
  three units.
- `main.res` ships `text/battle/m30/event{04,07,08,09,13,15,16,17}.txt` and
  `text/battle/m31/event{01..06}.txt`, matching each map's authored instant-2
  numbers exactly, including the two `30.alm` nodes no trigger reaches.

**Confidence.** Medium. The registry key, the map counts and the two scripts are
exact and exhaustive, but the reading of what the pairing means rests on
`REG-SCN-064`'s offer-list result rather than on anything this experiment
discriminates, and only 5 of the 13 side maps are named by a `ShopMission` or
`TCMission` key at all.

### MISSION-TYP-028

- Typical: exactly one instant-4 node and exactly one drop location, like all
  28; a `once=1` win trigger, like all 28; message-per-objective as the dominant
  action, 8 of its 15 instants; group-population and distance checks as its
  whole condition vocabulary.
- The map's entire executable surface is five instant arms and four check arms:
  instants 2, 4, 12, 13 and the build-time `0x10002`; checks 1, 6, 7 and the
  build-time `0x10002`. `TRIG-CLOSURE-037`'s matrix already grades every one of
  them `full`.
- Exceptional: it is one of 11 of 28 maps with no script-authored lose path
  (`MISSION-LOSE-025`), and one of only 5 maps authoring an instant-12 item
  creation.
- Corrected: `MISSION-TYP-010` says an instant-5 node is authored on 14 of 28
  maps. It is 15, identically on both roots, and two independent walks agree.

**Confidence.** High for the corrected count: an exhaustive census reproduced by
two instruments that share no code. Medium for the rest: corpus agreement over
an exhaustive walk of both corpora, which is what "typical" can be measured
against and no more.

## Success panel and Continue

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-VICTORY-029 | The ordinary campaign-success panel is a 384×180 compiled surface at `(128,200)-(512,380)` with two 288×24 buttons, Victory above Continue. | High | ● active (amended) | [EXP-0233](../experiments/EXP-0233-victory-continue/) |
| MISSION-VICTORY-030 | Victory and Continue are stored results, not state writers: Victory queues `0x41d` and tears the mission down, and Continue queues `0x446` without touching `campaign+0x3bc`. | High | ● active | [EXP-0233](../experiments/EXP-0233-victory-continue/) |
| MISSION-VICTORY-031 | The success panel's static input programme starts on Victory, but Escape is not a Continue click. | High / Medium | ● active | [EXP-0233](../experiments/EXP-0233-victory-continue/) |
| MISSION-VICTORY-032 | At construction, End Quest's first row is disabled exactly when `campaign phase == 2 && copied campaign+0x3bc == 0`. | High / Unknown | ● active | [EXP-0233](../experiments/EXP-0233-victory-continue/) |
| MISSION-VICTORY-033 | At construction, “Victory after Continue” is reachability, not a `completed && continued` predicate. | High / Unknown | ● active | [EXP-0233](../experiments/EXP-0233-victory-continue/) |
| MISSION-VICTORY-034 | Mission completion is restored through `Player+0x3c`, and mission entry, resumed entry included, explicitly resets the delayed-Victory latch. | High / Medium / Unknown | ● active (amended) | [EXP-0233](../experiments/EXP-0233-victory-continue/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MISSION-VICTORY-035 | Failure and loose maps do not share the success Continue transition: failure offers Exit to Main Menu and Load Game, and loose maps author no success action. | High | ● active (partially retracted, amended) | [EXP-0233](../experiments/EXP-0233-victory-continue/), [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| MISSION-VICTORY-036 | The customisation boundary splits resource wording in `main.res` from compiled choices in `rom.exe` and from the traced load semantics of the delayed-Victory latch. | High / Unknown | ● active (amended) | [EXP-0233](../experiments/EXP-0233-victory-continue/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### MISSION-VICTORY-029

- The panel is 384×180 at `(128,200)-(512,380)`. Its two buttons are 288×24
  each: Victory at `(176,284)-(464,308)` and Continue at `(176,308)-(464,332)`.
- Its constructor is called once, from the `0x430` success arm, and its builder
  is the sole target of success-vtable slot `+0x78`.
- Victory is control 2, local dialogue string 43, result `0x41d`. Continue is
  control 3, local string 154, result `0x446`.
- The selected bytes read `Mission Completed`, `~Victory!`, `Continue` on EN and
  `Миссия выполнена`, `~Победа!`, `Продолжить` on RU.
- Both roots carry the same executable hash, so geometry and control programme
  are common.

**Confidence.** High for the constructed object, rectangles, order and selected
resource bytes: two distinct controls refute the one-control/shortcut rival, the
sole constructor and vtable populations are enumerated, and both resource roots
are read. Exact rendered pixels remain unwitnessed and are not part of the
claim.

**Amended.** By `MENU-509` and `MENU-565`: (128,200)-(512,380) is the box the opener asks for. The page snaps it to 296x168 at (172,156) on a 640x480 screen, and the
buttons stand at (212,240)-(420,264) and (212,264)-(420,288), 208x24. The order, texts and results stand.

### MISSION-VICTORY-030

- Button activation posts `0x47a` with `button+0x70`. Success handler
  `R1299` delegates to `R1300`, which closes the panel with
  `0x445` and queues the non-zero result.
- Victory therefore queues `0x41d`, reaches the already-published win-latch test
  and tears the mission down.
- Continue queues `0x446`, closes the panel and does not touch `campaign+0x3bc`.
- Generic close builds `0x44c` with the panel pointer for teardown; it does not
  mutate campaign outcome state.

**Confidence.** High. The two stored constants, the delegate, the shared handler
and the generic close arm are read whole, and neither handler appears among the
nine exact direct-displacement hits for `campaign+0x3bc`.

### MISSION-VICTORY-031

- Base controls start with flags 1, buttons add bit 1, and panel show walks
  children forward requiring both bits. The caption is skipped and Victory, the
  first button, is focused.
- A focused button accepts Return or its accelerator and posts its stored
  result.
- The tilde makes Victory's stored accelerator `V` on EN and the CP866 byte for
  `П` on RU. Continue has no tilde and keeps explicit Latin `C`.
- Escape invokes the panel handler directly with `0x446`, which takes generic
  close without queuing the Continue button's result. It leaves the same latch
  value by a different dispatch trace.

**Confidence.** High for child order, flag tests, stored accelerators and the
Escape branch. Medium that real Return and accelerator delivery produce those
actions: the generic focus/key chain is complete, but no running-original
keyboard result was witnessed.

### MISSION-VICTORY-032

- Phases 0, 1 and 3 construct Change Map; phase 2 constructs Victory; all have
  result `0x41d`.
- Immediately after adding that row, `L06700..L06701` calls its
  `vt+0x1c(1,0)` when the copied latch is zero and phase is 2; that virtual
  clears enabled bit 0.
- All three direct callers create a fresh confirmation and copy the current
  latch into it.
- Disabled paint applies the generic shade-level-3 overlay over the full control
  rectangle.

**Confidence.** High for the constructor-time predicate and the paint operation:
the bounded predicate arm, all three direct-call inputs, the setter and the
disabled paint arm are read.

**Unknown.** This establishes the initial row state only. Whether later code
re-enables the row: post-construction enable mutators were not enumerated. The
exact visible pixels: the disabled paint's palette pixels were not observed.

### MISSION-VICTORY-033

- Both success branches set `campaign+0x3bc = 1` before either immediate `0x41d`
  or panel construction. Continue and Escape leave it 1.
- Immediate Victory makes a later menu unreachable by tearing down. Dismissal
  leaves the completed mission open, so a later fresh End Quest constructor
  receives 1 and does not take its disable arm.
- There is no Continue bit in the bounded handlers or the constructor predicate.
  The smaller model, in which completion sets the constructor input and
  dismissal preserves reachability, explains every observed pre-save transition.

**Confidence.** High for the ordering, the bounded choice chain and the
constructor input.

**Unknown.** Later post-construction presentation, because its enable-mutator
population was not enumerated.

### MISSION-VICTORY-034

- `Player+0x3c` is stored at `L06702` and loaded at `L06703`, and the
  preserved corpus contains three value-1 saves.
- The exact nine-hit direct-displacement census for `campaign+0x3bc` contains no
  serializer access. It does not cover aliases, address arithmetic, whole-object
  copies or a different serialized field.
- `R0098` resets the latch at `L06704`, and resumed mission entry
  resets it at `L06705`.
- The load-game path has already set campaign phase 2 at `L06706`, so the
  traced End Quest constructor receives latch 0 and initially disables Victory
  even though the Player record still says complete.

**Confidence.** High for the Player field, the explicit resets, the load
ordering and the resulting constructor input. Medium for the player-visible
save-after-Continue presentation, because it was not witnessed and
post-construction enable mutators were not enumerated.

**Amended.** By `SAV-1825` and `MENU-388`: mission entry stores 0 at Player `+0x3c` for a Player with a hero, on the resumed route too
(`L07357`), so the loaded completion value stands only until entry. With a win counter `session+0xb3ac` of 1 and a living hero the
server then sends the success message again (Medium after LOAD).
EXP-0810. `SESS-307` answers the open question from a run: in that run nothing restored Continue; the panel appears again within 3 s of the LOAD.

### MISSION-VICTORY-035

- Failure selects `Mission Failed` / `Миссия провалена` and constructs Exit to
  Main Menu (`0x445`) plus Load Game (`0x446`), not Continue or Restart.
  `MISSION-DEFEAT-046` fixes both localized resource indices, the actual class
  handler and the close route.
- The loose-map negative control remains: `MISSION-WIN-003` finds no authored
  success action on all ten.
- Success announcement/Continue need not clear the server run dword, but the
  shown campaign panel blocks idle stepping via bit 8 (`SESS-DEFEAT-065`).
- Success Continue remains `MISSION-VICTORY-029` (control and result `0x446`),
  `MISSION-VICTORY-030` (handler), `MISSION-VICTORY-031` (input programme) and
  `MISSION-VICTORY-033` (the reachability it leaves).

**Confidence.** High for the named instruction paths and the discriminating
branch/vtable counterexamples. No original runtime timing or GUI observation is
claimed.

**Amended.** EXP-0274 refutes the failure label, handler and continued-stepping
clauses ([`retracted.md`](retracted.md)): the former Restart label, the
failure-handler `0x41d` hop, and unqualified continued stepping of the completed
world. The first label is Exit to Main Menu in EN and RU, the actual handler is
`L03304`, and campaign outcome panels pause idle stepping. The distinct
success Continue and the prior loose-map census stand. The success
cross-reference read "Success Continue remains `MISSION-VICTORY-034`".
`MISSION-VICTORY-034` is mission-completion restore and the latch reset;
Continue's control, result and handler are EXP-0233's
`MISSION-VICTORY-029`…`031` and `MISSION-VICTORY-033`.

### MISSION-VICTORY-036

- `main.res` supplies the EN/RU title and button bytes.
- `rom.exe` fixes the two-button count, order, rectangles, results, focus rules,
  constructor predicate and explicit load-time latch reset; no campaign map
  authors them.
- `Player+0x3c` carries the three-valued mission result, while the traced load
  path does not restore delayed permission into `campaign+0x3bc`. A consumer
  that restores that latch before the traced constructor changes this load
  behaviour and needs an explicit derivation or representation.

**Confidence.** High for the resource selections, compiled operands, Player
serializer and explicit reset behaviour.

**Amended.** EXP-0810. `SESS-307` shows in one run that Continue is not restored: after the LOAD the success message is sent again.

## Failure-panel exits and the LOAD entry

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-DEFEAT-059 | Cancelling the save-selection dialog opened from the failure panel behaves as Exit to Main Menu, because the failure arm leaves `frame+0x414 = 0xff` and the dialog's close arm posts `0x41e` for it. | High / Medium | ● active (amended) | [EXP-0426](../experiments/EXP-0426-loss-load-music/) |
| MISSION-LOAD-060 | The `0x419` LOAD arm tears the mission screen down first only when the mask equals 1; from a zero mask it skips the teardown and still sends `0x445` to `frame+0x100` and runs the load path. | High / Medium | ● active (amended) | [EXP-0426](../experiments/EXP-0426-loss-load-music/) |
| MISSION-LOAD-061 | When the load path's join call `R0912` returns zero, it posts `0x421`, which reaches the menu surface only for a zero mask; nothing in the load path itself stops the music on that exit. | High / Medium | ● active (amended) | [EXP-0426](../experiments/EXP-0426-loss-load-music/) |

### MISSION-DEFEAT-059

- The `0x433` arm at `L03537` stores its wParam in `frame+0x414`; the failure message
  carries `0xff` (`MISSION-DEFEAT-046`).
- The close arm of the dialog at `frame+0x128` clears mask bit 8, then branches on the
  dialog's result `+0x60`. Result `0x445` posts `0x419`. Any other result posts `0x421`
  when the session pointer `L00285` is zero, and `0x41e` when it is non-zero and
  `frame+0x414 == 0xff`; a non-zero session with another `frame+0x414` posts nothing.
- `0x41e` is the Exit arm: teardown, then `0x421` (`VIDEO-MUSIC-062`).

**Confidence.** High for the close arm's three branches. Medium that nothing rewrites
`frame+0x414` between the failure arm and the dialog's close, which was not swept.

**Unknown.** Which input produces a result other than `0x445` in the dialog (Cancel, Escape
or a window close).

**Amended.** The Unknown clause is answered by `MISSION-067`: Cancel, Escape and Load with no selection return `0x446`; a window close is not a dialog result.

### MISSION-LOAD-060

- Arm `L06707` calls `R1283` when `frame+0x3dc == 1`. `R1283` calls session teardown
  `R0826` when the phase is 1 or 2, the session exists and mask bit 0 is set, calls
  `R1301(1)` when `L06708` is non-zero and the phase is not 3, and calls `R1302` when
  bit 0 is set. `R1302` clears bit 0.
- The arm then calls `R1303`. For mask zero, which a taken teardown leaves, it calls
  `R1301(1)` and sends command `0x445` to the object at `frame+0x100`. It ends with
  `R1284`.
- From the main menu the mask is expected to be zero, so the teardown is skipped. From the
  mission screen or the failure flow it is expected to be 1 (`VIDEO-MUSIC-063`).
- `SAV-972` states that selected LOAD completion requests `0x419 -> R1284`; this claim adds
  the mask-dependent teardown in front of it.

**Confidence.** High for the arm's branches and `R1283`'s guards. Medium for the mask
values, which are inferred from `MISSION-STOP-016` and `VIDEO-MUSIC-062`, not read at runtime.

**Unknown.** The mask at LOAD from the in-game Esc menu.

**Amended.** By `MENU-282`: the mask at LOAD from the in-game Esc menu is 1 (Medium: no census of the mask writers), since that menu opens only at mask 1 and the close handler clears the panel's bit 8 before it sends 0x419.

### MISSION-LOAD-061

- `R1284` calls the join routine `R0912` at `L06709` after `R1304(2)` and the
  document call `R1305`. A zero result sets the message to
  `0x421` and posts it at `L06710`; a non-zero result branches on `InBattle`
  (`VIDEO-MUSIC-064`, `VIDEO-MUSIC-065`).
- The `0x421` arm calls `R0816` only when the mask is zero, so a failed join from the
  main menu requests the menu list and a failed join with a non-zero mask requests nothing.
- No stop or replace precedes the post inside `R1284`.

**Confidence.** High for the failure branch and its message. Medium for the mask clause.

**Unknown.** What a zero return means for the session object left behind, and whether the
original shows an error before the menu.

**Amended.** The Unknown clause on the zero join `R0912` stands: `R0099` is called at `L06711` only after the join succeeds. The amendment adds the later zero return of `R0099` in the LOAD path, which `MISSION-068` covers.

## Minimap paint, structure selection and cursor surfaces

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-063 | `[view+0x9bc]` in the minimap paint is the bucket array of the map view's object map; the paint calls every node's slot `+0x34`: structures, bridges, units and air units draw a one-colour rectangle, three classes nothing. | High / Medium / Unknown | ● active (amended, partially retracted)  | [EXP-0455](../experiments/EXP-0455-mission-screen/), [EXP-0536](../experiments/EXP-0536-minimap-paint/) |
| MISSION-064 | The minimap's masked pixel loop works per fog block: four tile words with no bit in `0xc000` replace the block from a second pixel buffer, an OR of `0x8000` averages it with that buffer, any other value leaves it. | High / Medium / Unknown | ● active | [EXP-0455](../experiments/EXP-0455-mission-screen/) |
| MISSION-065 | A structure with `Indestructible` clear is selected by a plain click, never by a rectangle, through the ordinary `+0x7c` flag write (`R1306`); hit-mask bit `0x20` is read at four sites, all in `R0219`. | High / Medium / Unknown | ● active | [EXP-0455](../experiments/EXP-0455-mission-screen/) |
| MISSION-066 | No direct load applies cursor slot 25 `dice`; its one non-registry read is a default-or-`dice` guard, slot `+0x2c` of the view at `campaign+0x358`. Slot 26 `wait` is loaded in 12 campaign view entries, 11 of which also load default. | High / Medium / Unknown | ● active | [EXP-0455](../experiments/EXP-0455-mission-screen/) |

### MISSION-063

- `R0310` (`evidence/disasm-minimap-paint-R0310.txt`) reads the map view through `[this+0x5c]` (`L06712`). Its displacements `+0x80` (tile plane), `+0x9bc`, `+0x9c0`, `+0x9c4` and `+0xa70` match the view layout of `AI-SELECT-065`, `AI-CURSOR-231` and `AI-CURSOR-202`. The array is therefore the bucket array of the object map `view+0x9b8` (count `+0x9c0`), not a field of the widget.
- The walk at `L01170`..`L01171` is the `GetNextAssoc` bucket scan of that map: for every node it calls `[[node+0xc]]+0x34` with a destination point from `this+0x60`/`+0x64`/`+0x68` and the scale `this+0x68`, then loops back (branch to `L06713`). `AI-MINIMAP-156` took the first non-empty entry only and left the array's identity open.
- Slot `+0x34` per class (`evidence/dwords-vtables-slot34.txt`, `evidence/disasm-getruntimeclass-L13155.txt`): `R1307` for `CStructure`, `CBridge` and both wooden bridges; `R1308` for `CUnit` and `CAirUnit`; `R1309` (a bare return popping 0xc argument bytes, no code) for `CGameObject`, `CBackPack` and `CProjectile`.
- `R1307` ORs the fog words of the four cells at the object's position (object fields `+8` and `+0xc`, each shifted right by 8) and draws only when the OR masked with `0xc000` equals `0xc000`; `R1308` adds two conditions, byte `+0x15a` at most 1 and `+0x18c` bit `0x80` clear. Both call `R0718(x0, y0, x1, y1, colour)`, a clipped solid fill of a 16-bit rectangle in the surface `[L01168]`. The colour load follows the owner's interface CPlayer shade selector into palette-derived storage; its exact chain is MISSION-085.
- After the walk one of two closing arms draws the viewport outline through R0311 with white built from the channel masks (`L01173`..`L01174`, `L01175`..`L01160`).

**Confidence.** High for the walk, the three slot targets, the conditions and the fill arguments (instructions read). Medium that `this+0x5c` is the `CMapView` itself: five displacements agree with that view's layout, but the store of `this+0x5c` is not read here. The fog reading of `0xc000` as visible is `TERR-FOG-082`'s, Medium.

**Unknown.** Null-owner behaviour remains untraced. MISSION-085 supplies the extent getters and shade-storage colour chain.

**Amended.** MISSION-085 retracts the player-record identity of the +0x1148 storage; the owner selector and colour load stand. MISSION-086 retracts the closing same-fill clause: it calls the outline primitive. The walk, class set and fog conditions stand. See retracted.md.

### MISSION-064

- Per fog block (`L06714`..`L01170`) the loop ORs `& 0xc000` of four neighbouring tile words of `[view+0x80]`'s plane (`L06715`..`L06716`). Zero: `REP MOVSW` copies the block's rows from the second buffer into the surface `[L01168]` (`L06717`..`L06718`). `0x8000`: each destination word becomes `((src >> 1) & m) + ((dst >> 1) & m)` with `m` built from the channel bit counts (`[ebp-0x54]`, `L06719`..`L06720`), a 50 per cent average per channel (`L06721`..`L06722`). Other values, including `0xc000`: untouched.
- The second buffer is the pixel data of the object at global `L01161`, `[obj+0x10] + 8` (`L06723`); the paint blits that same object first (`L01162`, slot `+0x18`).
- `TOWN-091` calls the unit a masked 2x2 block; it is a fog block of side `[ebp-0x14]` pixels.
- The routine returns at once when `[sess+0x3dc]` bit `0x2` is set (`L06724`) and repaints only when `[this+0x6c]` differs from `[view+0xa70]` by at least 11 (`L06725`..`L06726`).

**Confidence.** High for the three branches and the arithmetic. Medium for the fog reading: this loop shows that `0x8000` is a distinct third case, and the meaning of the three cases rests on `TERR-FOG-082`'s state mapping.

**Unknown.** Which picture the object `L01161` holds; whether the second buffer is a shroud, so that the three cases draw unseen, explored and visible cells.


### MISSION-065

- Plain click and rectangle: `AI-SELECT-122` (a plain click selects a structure only when its class `+0x64` is zero). The rectangle path skips every structure: `R0212` tests each candidate with `R0214` against `L06401` and a hit leaves its accept flag unset (`L06727`..`L06728`, `evidence/disasm-box-select-structure-skip-L13156.txt`).
- The select method for `CStructure`, `CBridge`, both wooden bridges, `CGameObject`, `CBackPack` and `CProjectile` is `R1306` (vtable `+0x14`; the seven vtable slots that hold it are listed by a whole-image dword search over the EN image): it stores its argument in `+0x7c` and `1` in `+0x10c`. `CUnit` and `CAirUnit` bind another routine. The selection rebuild counts the objects with `+0x7c` set (`AI-CURSOR-202`), so a selected structure gives `view+0x140 == 1` and `view+0x138` its object, which is what widget 8 reads (`MENU-070`).
- Bit `0x20` of the hover hit mask is set for every hit `CStructure` (`AI-CURSOR-231`). `R0218` has six direct callers, all in `R0219`. The sites that test bit `0x20`: `L06729` and `L06730` (mask test against 0x23; no selection or a selection with summary bits `0x24`) choose slot `select` `[L06217]`; `L01526` (mask test against 0x20, under mask bit `0x4` and a zero gate) chooses `select` when set, else slot `attack` `[L00628]`; `L01529` (mask test against 0x23) belongs to the same cascade without bit `0x4`.
- `R0211`'s selection and order arms read `view+0x98c` and `+0x990`, not the mask (`evidence/disasm-click-dispatch-town-L13157.txt`).

**Confidence.** High for the box skip, the select method, the six callers and the four test sites (listings read). Medium that no other routine receives the mask: the callers are direct `E8` calls and an indirect call is outside the search (`AI-CURSOR-231`'s bound).

**Unknown.** What mask bit `0x4` means (`AI-CURSOR-231` lists it without a name); the click path that calls `vt+0x14` for a single structure click was not read to its call.

### MISSION-066

- Slot 25 `dice`, `L06731` (`evidence/scan-cursor-slots.txt`, direct displacement loads over the EN image): three references. The registry store (`L06732`) and the registry teardown (`L06733`, a `vt+4` delete) belong to the registry. The third, `L06734` in `R1310`, loads the slot's `+4` and compares it with the current cursor `[L00619]`: if the current cursor is neither slot 0 `default` nor `dice`, it calls `R0320` with the default slot, then `R1311`.
- `R1310` is slot `+0x2c` of vtable `R1312` (`evidence/dwords-vtable-R1312.txt`), whose constructors are `R1313` and `R1314`. `R1314` is called at `L06735` in the campaign screen constructor with id `0x456` and stored in `campaign+0x358` (`L06736`, `evidence/disasm-view-construction-L13158.txt`); `TOWN-140` names it as the fourth view of the gate `0x226` and `TOWN-242` as the final or detailed character-generation view.
- Slot 26 `wait`, `L06737`: 14 references, the registry's two and 12 loads, in `R1315`, `R1316`, `L06738`, `R1165`, `R1317`, `R0816`, `R1318`, `R1319`, `R1320`, `R0099`, `R1321` and `R0909`. Each load is followed by `R0320` early in the routine and by the build of one campaign view; `R1315`, `R1318`, `R1319` and `R1321` set `[sess+0x3dc]` bits `0x2`, `0x4`, `0x20` and `0x200` (`TOWN-140`). Eleven of the 12 also load slot 0 `default` later in the same routine (the call after it was read in four, see Confidence) (`evidence/scan-cursor-slots.txt`); `R0816` does not.

**Confidence.** The clauses carry their own grades. `dice`: High for the reference census (three direct displacement loads in the EN image), the compare in `R1310` and the construction chain; Medium that slot `+0x2c` is called as the view's cursor hook, since the slot is read from the table and its caller was not searched; Unknown for the applier. `wait`: High that 12 routines load the slot and that 11 also load slot 0; the call that follows the slot-0 load (`R0320`) is read in four of them (`R1316`, `L06738`, `R1165`, `R1321`), so "restores default" is established for those four only. Medium that all 12 are view entries: the first lines of each were read, the bodies of `R0816`, `R1320`, `R0099` and `R0909` only partly.

**Unknown.** Which instruction applies the `dice` cursor: no direct slot load does, so the one reader is a guard, not an applier, and the five set sites with no static slot load (`AI-CURSOR-175`) are not excluded. Whether any entry draws a wait picture of its own: only the cursor slot was searched.

## Load cancel routes and mission-start wait exits

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-067 | The save-selection dialog returns `0x446` for Cancel, Escape and Load with no selection, and `0x445` only for Load with a selection; Delete and list selection leave it open; a window close is not a dialog result. | High / Medium / Unknown | ● active | [EXP-0459](../experiments/EXP-0459-start-exits/) |
| MISSION-068 | A zero return of `R0099` is dropped by the `0x42f`, `0x467` and LOAD callers; only the `0x457` arm shows an error panel and posts `0x45c`; none of the three clears mask 1 itself, `0x45c` does in phases 0 and 1. | High / Medium | ● active | [EXP-0459](../experiments/EXP-0459-start-exits/) |
| MISSION-069 | On a single-player start the wait loop's three zero exits need a quit message, 60,000 ms of silence or a failed map open; a type-`0x0b` error posts `0x45c`, which ends the loop through `WM_CLOSE` or leaves it to the timeout. | High / Medium / Unknown | ● active (amended) | [EXP-0459](../experiments/EXP-0459-start-exits/) |

### MISSION-067

- The dialog (vtable `L06375`) has three buttons: Load (id 4, message `0x478`), Cancel (id 5, `0x479`) and Delete (id 6, `0x474`). Its handler `R0737` sends `0x444` and `0x478` to the base with `0x446` when the selection `+0x80` is negative and with `0x445` when it is not. `0x479` sends `0x446`. List selection (`0x46d`, wParam 3) stores `+0x80`. `0x474` deletes the selected save after a confirm panel and the dialog stays.
- The base `R0716` handles only `0x445` and `0x446`. When the open flag `+0x5c` is set it stores the message as the result `+0x60`, hides the dialog and sends `0x44c` to the frame; the frame's `0x44c` arm calls the close handler `R0709` (`MISSION-DEFEAT-059`).
- The key slot `R0818` maps VK `0x1b` to `0x446` through the dialog's message slot. Other keys reach `R0717`, which handles only Tab and the four arrows; Enter is not mapped there.
- A window close does not reach the dialog. The frame's `WM_CLOSE` entry calls `R1322`: teardown `R1283`, mask set to zero, then the MFC base close. No result is stored and `0x41e` and `0x421` are not posted.
- The dialog is a game UI object shown with `R0361`, not an operating-system window, so it has no title-bar close of its own.

**Confidence.** High for the handler arms, the base and the close handler's use of the result. Medium for Escape: the key slot is read, the container dispatch that calls it was read only in part. Unknown for any other input (mouse on a non-button area, list-control messages, a held key).

**Unknown.** Whether another message reaches `0x446` through the container's child dispatch.

### MISSION-068

- `R0099` returns zero at `L06739` (timeout, after storing `0x1005` in `L06740`) and at `L06741` (pumped `0x12`; zero `R0509(0x64)`). The last two leave `L06740` unwritten.
- The `0x457` arm (`L06742`; call at `L03842`, argument 0; `L06740` zeroed by `R0821` before the call when the phase is not 3) on zero shows the error panel with row `L06740 & 0xff` (`R0736`, a modal message loop that ends on `0x44c`), then posts `0x45c`. The row is main.txt line `192 + index` for index 10 or lower and a row of the patch text object above that. Index 0 is a stale label, index 4 the missing current map file (`0x1004`), 5 the map-switch packet wait (`0x1005`), 7, 8 and 9 the player-list, character-login and server-response waits. EN and RU have 11 non-empty rows each, with different lengths and digests (`evidence/errrows.txt`).
- The `0x45c` arm posts `WM_CLOSE` when the CString at `frame+0x3b4` is non-empty. Otherwise phase 0 and 1 run `R1301(1)`, `R1302` when mask bit 0 is set and `R1303`, then post `0x454`, `0x455` or `0x452` by `L06743`; phase 3 posts `0x453` or `0x451`; phase 2 does nothing.
- The `0x42f` arm (`L06744`, argument 0) and the `0x467` arm for a non-zero wParam call `R0099` and ignore the result: no panel, no post. The LOAD path (`R1284`, call `L06711`) ignores it and goes on to `L06745`, which stores `L06746 = 1`.
- After the timeout and the zero-dispatcher exits the rebuilt mission containers (`R1149`) stay on screen with mask 1, `frame+0x3c8` keeps the start argument, `world+0x80` is zero or not as the exit left it, and nothing posts `WM_QUIT` again. A `0x12` exit from the frame close runs `R1322`, `R1283` and `R1302`, which clear mask bit 0 and tear down (`MISSION-067`).

**Confidence.** High for the exits' return paths, the three callers' branches and the row selection. Medium for the surface and state left, which are read from the code and were not observed, and for the row meanings (index 4, 7, 8, 9): they were read from the installed text in a private run, and `evidence/errrows.txt` holds lengths and digests only.

**Unknown.** What the idle stepper (`R0260`, `R0454`), which runs while mask bit 0 is set, does with `world+0x80` zero.

### MISSION-069

- The single-player start is phase 2 of `frame+0x6bc`. Its callers of `R0099` are the `0x42f` arm (after the `0x358`-dialog OK) and the LOAD path; both drop the zero (`MISSION-068`). The `0x457` arm tests only phase 3 before its call. Its five posters are `L06747`, `L06748`, `L06749`, `L06750` and `L06751`; the guards of `L06747` (the `0x459` command-line arm) and `L06749` (`R1323`) were read, the phase of the other three was not, so the exclusion of phase 2 from the panel route is Medium.
- Pumped `0x12` needs a quit message: the frame close, another `AfxPostQuitMessage` caller in the MFC code, the game's own exit routine `L06752`, or a `WM_CLOSE` posted by the `0x45c` arm when the CString at `frame+0x3b4` is non-empty.
- The 60,000 ms timeout is tested only when the receive count `L06753(L00625)` is zero. Nothing in the loop reads installed data to shorten or lengthen it.
- A dispatcher zero is a type-`0x06` message whose world load leaves `world+0x80` zero (`0x1004`); the map is the file named by the session's map name under the `scenario\` prefix in phase 2. A type-`0x0b` message stores its code with `0x1000` set. With mask bit 0 set (as `R1149` leaves it) it sends `0x446` to the container and posts `0x45c`, then the loop continues and dispatches `0x45c`: in phase 2 the arm posts `WM_CLOSE` when `frame+0x3b4` is non-empty, which leads to the `0x12` exit, and does nothing when it is empty, which leaves the loop to the timeout. With the mask clear the arm drains the queue and returns zero. Which branch a shipped start takes is not established.
- The `0x1004` condition and the `frame+0x3b4` writers were not checked against the shipped mission list of either install. The EN and RU executables are byte-identical (`evidence/program-digest.tsv`).

**Confidence.** High for the conditions each exit tests and for the `0x0b` arm's mask branch. Medium that no shipped-data condition was found feeding them: the search covered the loop's own reads and the type-`0x06` path; the dispatcher's closure has 574 functions, 162 of them with computed calls that were not read. Unknown at runtime, since no run was made.

**Unknown.** The writers of `frame+0x3b4`, which decide the `0x45c` branch, and the container's handling of `0x446` at `frame+0xcc`. The sender of a type-`0x0b` message (no immediate store of `0x0b` at `msg+9` was found), the arms of `R0509` other than types `0x06`, `0x0b`, `0x64`, `0xb4`, `0xb5` and `0xb6`, and whether a shipped mission's map file is absent on any install.

**Amended.** EXP-0684 (`SESSION-121`): `frame+0x3b4` has no direct store in the code zone; one routine passes the field's address to a line-read helper (`R0816`); the Unknown on its writers narrows there (Medium).

## Mission 70 opening report

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-REPORT-070 | In the preserved EN/RU 70.alm, event 1 has one incoming trigger: start compares condition 1 with itself using equality and has once=1; its authored pairs contain no combat or proximity condition. | High | ● active | [EXP-0471](../experiments/EXP-0471-m70-start-report/) |

### MISSION-REPORT-070

Both `scenario.res::70.alm` payloads are 131772 bytes with SHA256
`c29e635bc43716bd3551bbe8d8eae036b483a0515edfc9359b9e1f76c3a6dcae`.
The complete selected type-7 payload is 39080 bytes: 24 actions, 23 conditions
and 9 triggers, with no residue and unique IDs in each node list.

One action has opcode 2 and first plain operand 1: ID24, array index 20.
Exactly one of the nine triggers names it: index 1, label `start`. Its pairs
are `(1,1),(0,0),(0,0)`, comparison words `(0,0,0)`, action order
`25,24,27,0`, and once word 1. Condition ID1 has opcode `0x10002`, plain
value 10 and no authored object references. Actions 25 and 27 precede and follow
the report; their effects are not part of this claim.

`TRIG-BIND-010` retains the nonzero first pair and omits the two zero pairs.
`TRIG-COND-003` binds the variable condition to a slot. `TRIG-CMP-006`'s code 0
compares the same slot with itself, so this pair is true whenever evaluated.
`TRIG-FIRE-007` still requires the once latch to admit evaluation. The
authored predicate therefore needs no battle state; this does not establish
when a native script pass or a client dialogue occurs.

**Confidence.** High for this bounded authored graph and conditional equality.
The stdlib archive/script parser tiles every record of the selected payload
and enumerates all 24 actions and all 9 incoming-reference candidates. The
absence clause concerns only the retained pairs of this one trigger. It does
not enumerate executable writers or the virtual filesystem. Published binder,
comparison and latch claims supply the compiled semantics; no engine code
or inferred entry time supplies an input.

**Unknown.** Native first-seconds presentation, script-pass admission,
current or saved latch state, effects of actions 25/27, client admission and
delivery order, archive overrides and the owner's save lineage. A reached
native trigger evaluation and report-open observation are the next proof.

## Original mission survey: world-map objects and the troll drop

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-MAP-073 | `[MissionObjects] Mission<n>` in `globalmap.reg` names `MapObject<value>`; five main missions (50, 60, 70, 100, 110) have a picture overlay on that object, and missions 90, 120 and 140 have none. | High | ● active | [EXP-0478](../experiments/EXP-0478-mission-scripts/) |
| MISSION-DROP-074 | A dying unit leaves `p39 + U[0,p40]` gold when `U[0,100] < p38` of its own Data.bin Units row, chosen by class and `class2`; Troll rows 84..87 pay 200+300 up to 266200+399300 at p38 90; only `actor+0xe > 0x40` pays. | High / Medium | ● active | [EXP-0478](../experiments/EXP-0478-mission-scripts/) |

### MISSION-MAP-073

`R1324` returns the 1-based `Mission<n>` value minus 1 and `R1325` reads `MapObject<index+1>`, so mission n uses `MapObject<value>`. Values: 10 to 4, 20 to 20, 30 to 10, 40 to 21, 50 to 19, 60 to 18, 70 to 3, 80 to 22, 90 to 15, 100 to 13, 110 to 14, 120 to 17, 130 to 11, 140 to 2, 150 to 2, 41 to 23, 51 to 24, 61 to 25, 71 to 35, 81 to 27, 91 to 28, 101 to 29, 111 to 30, 121 to 31, 141 to 32, 151 to 33, 31 to 34, 131 to 26. The five picture objects 3, 13, 14, 18, 19 are the targets of missions 70, 100, 110, 60 and 50, with the overlays `onmap03`, `onmap13`, `onmap14`, `onmap18`, `onmap19` (640x480, transparent). `GMap.bmp` is static and carries every named town; mission 70 adds the monastery picture, not a label. MapObject 2 serves both 140 and 150.

**Confidence.** **High** (decoded registry, two locales, decompiled value routine and marker builder).

### MISSION-DROP-074

Population: Data.bin Units rows 72, 74, 80, 82, 84..87 on EN, rows 84 and 86 on RU (`mission0478 -mode row`). `R0208` (actor death, entered for `actor+0xe > 0x40`, so class 64 Goblin never pays whatever its row holds) draws `R0861(100)` and, when it is below parameter 0x26, sets gold to parameter 0x27 plus `R0861(parameter 0x28)`. `R0861(n)` is `(rand*(n+1))/32768`, so inclusive. The comparison is strict, so the chance is `p38/101` for `p38` of 90. The Units collection has four rows per monster, keyed on parameters 0x1d (class) and 0x1e (tier) (`MISSION-ARM-006`); the type-6 `class2` field is the tier. The actor's own row is read (`HERO-KILL-027`).

Parameter indices are those of `mission0478 -mode row`; its column labels are not relied on.

| Row | Name | p0x1d | p0x1e | p38 | p39 | p40 | Gold |
|---|---|---|---|---|---|---|---|
| 84 | Troll | 68 | 1 | 90 | 200 | 300 | 200 to 500 |
| 85 | Troll.2 | 68 | 2 | 90 | 2200 | 3300 | 2200 to 5500 |
| 86 | Troll.3 | 68 | 3 | 90 | 24200 | 36300 | 24200 to 60500 |
| 87 | Troll.4 | 68 | 4 | 90 | 266200 | 399300 | 266200 to 665500 |
| 80 | Ogre | 66 | 1 | 90 | 50 | 250 | 50 to 300 |
| 82 | Ogre.3 | 66 | 3 | 90 | 6050 | 30250 | 6050 to 36300 |
| 72 | Orc_Sword | 80 | 1 | 80 | 30 | 90 | 30 to 120 |
| 74 | Orc_Sword.3 | 80 | 3 | 80 | 3630 | 10890 | 3630 to 14520 |

Mission 111 places the Troll (unit 119, class 68, `class2` 3), the Ogre (unit 53, class 66, `class2` 3) and the Orc at (87,36) (class 80, `class2` 3), so each uses its tier 3 row: unit 119 draws `24200 + U[0,36300]` with chance 90/101 and nothing with chance 11/101. The gold goes through `R0871` into the corpse sack. Items come from the actor's inventory, not these columns (`ITEM-DEATH-012`); the magic treasure columns 41..43 are not read in this routine.

**Confidence.** **High** for the draw, compare, range and the tier rows dumped (84 and 86 on both roots, the others on EN). **Medium** that rows 85 and 87 feed the draw identically (the draw reads the actor's own row; only rows 84 and 86 were dumped on both roots) and that the item and magic columns are unused (not searched outside the routine).

## Mission 100: the quest amulet

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-M100-079 | In 100.alm the amulet 0x0e23 starts as loot of unit 146; T10 takes it from 10001 at (78,132), the win pass from roles 10001..10005; a kept companion no role names carries it into the first town save. | High / Medium | ● active (amended) | [EXP-0511](../experiments/EXP-0511-m100-servant-amulet/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### MISSION-M100-079

`100.alm`, EN and RU. Every node is opcode 12 or 13 with item value 11, which is code `0x0e23` (`0xe18 + 11`), class 14, `MagicItems` row 35.

- Placement: unit 146 (owner 6 "Enemies", group 24, (120,112)) carries `[0x0e14, 0x0e23]` in its type-6 loot list. Action 22 (opcode 12, add the amulet to 10001) is in no trigger slot.
- T10 (once): the nearest Self unit is at most 3 from (78,132) (C25 <= C18), and C37, the item check for item 11 on 10001, equals TRUE. It runs message 7, action 21 (opcode 13 on 10001), and hands groups 15 and 20 to player 1.
- T3 (once): C14 == C7 (FALSE) and C43 (check opcode 4, "D - 4th health", on unit 245) > C1 (0). It runs message 8, unit 245 to player 1, Mission Complete (instant 9) and action 36 (opcode 13 on 10001). T16 has the same conditions and runs opcode 13 on 10002, 10003, 10004 and 10005 in the same pass (`TRIG-M100-097`).
- Opcode 13 reaches only the pack (`ITEM-169`). An unresolved role's slot runs action 2 instead (`TRIG-M100-096`).

At the end the amulet's fate follows its holder:

1. A holder the matching role resolves to loses one amulet from its pack. **High** that opcode 13 takes from that holder's pack; **Medium** that the amulet is there (`ITEM-169`'s container clause, and the amulet not consumed by use).
2. A mercenary or other holder no role resolves to keeps it in the mission. The culls destroy that holder with its pack unless it is a kept player character (`PARTY-CULL-004`, `PARTY-ENDCULL-026`). A kept player character holds the amulet through both culls (**Medium**, `ITEM-170`'s closure). Whether it reaches town with it is **Unknown**: the arm's continuation at `L08133`, the `0x428` handler and town entry were not searched (`ITEM-170`).
3. An amulet in the cast slot of a kept actor returns to the pack only under the conditions of `PARTY-M100-034` (castSpell effect, item byte `+0x44` not 2, state not 0xd or 0xe with `+0x136` = 0, matching spell id); otherwise it is deleted at the reset when `+0x136` is 0.
4. An amulet on the ground is not carried. This rests on the culls emptying the document's other objects (`PARTY-CULL-004`).

**Confidence.** **High** for the authored placement, triggers and nodes (decoded whole, both roots; the comparison codes read from the pass's table, `compare-table.tsv`). **Medium** for outcomes 2 to 4 within the culls, which depend on `ITEM-170`'s closure and on which roles resolve. **Unknown** for the amulet's fate after the culls.

**Unknown.** Which hero a role resolves to in a given roster (`TRIG-HEROORD-075`).

**Amended.** EXP-0809. Outcome 2 is closed: the item stays in his pack in the first town save (Medium: no routine that removes an item without these three was searched for). This also closes the Unknown of the amulet's fate for this holder. Items leave a pack only through `R0095`, `R1522` and `R2068`. Their callers are the script opcode, commands of the player, the shop, a dismissal and the merge of packs. None runs between the cull and the town screen, and the SAVE writes the whole pack. He is kept if his class word lies in 0x21..0x3f and his Player is a human one.

## Mission minimap raster contract

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-083 | ROM1 mission minimap terrain comes from tile words and MiniMapData.bmp, excludes eight cells per edge and uses 4, 2, 1 or half pixels per cell around (72,82). | High / Medium | ● active | [EXP-0536](../experiments/EXP-0536-minimap-paint/) |
| MISSION-084 | Dirty minimap fog restores CrystalR.bmp for OR zero, averages it with terrain for OR 0x8000 and keeps terrain otherwise; finished pixels refresh a separate cache. | High | ● active | [EXP-0536](../experiments/EXP-0536-minimap-paint/) |
| MISSION-085 | Structure and bridge marks use scaled extent getters; unit and air-unit marks use a scaled one-cell square. Colour follows the owner CPlayer shade selector; null-owner output is Unknown. | High / Unknown | ● active | [EXP-0536](../experiments/EXP-0536-minimap-paint/) |
| MISSION-086 | The white minimap view outline follows cell origin and spans, halves them separately at half scale and clips original edges per pixel to the global clip; the widget-edge clip is untraced. | High / Medium | ● active | [EXP-0536](../experiments/EXP-0536-minimap-paint/) |
| MISSION-087 | Minimap paint requires an absolute counter difference of at least 11; background, base and dirty fog precede object marks and view outline. Local rebuild arms are read; all senders remain open. | High / Medium | ● active (amended) | [EXP-0536](../experiments/EXP-0536-minimap-paint/) |
| MISSION-088 | ROM1 EN/RU executables and the consulted MiniMapData.bmp, CrystalR.bmp and human.pal payloads are byte-identical; maps, display format and runtime paint delivery were not compared. | High / Unknown | ● active | [EXP-0536](../experiments/EXP-0536-minimap-paint/) |

### MISSION-083

The static builder R2203 reads light landscape P=[view+0x80]:
W/H at +4/+8, tile words at +0xc and brightness bytes at +0x18
(ALM-TILEVIEW-122, TERR-LIGHT-012). Tile t&0x1fff samples top-origin
(t>>4,t&15) from [L14402], loaded as graphics/interface/MiniMapData.bmp.
The selected resource is 52x14 BGR24 on both ROM1 roots. It is a colour
lookup image, separate from the main view's rendered pixels.

With d=max(W,H), e is 2 at d<=48, 1 at 48<d<=80, 0 at 80<d<=144,
and -1 above 144. Interior source dimensions are W-16,H-16. Nonnegative
e replicates each source cell into a 2^e square. Negative e allocates half
dimensions and adds four adjacent source words after each right-shift by
two and per-channel mask. The builder samples brightness at stride one
or two, derives factor=96-trunc(four leading adjacent bytes/4), multiplies
quantized channels by factor, shifts by five, expands, saturates and repacks.

Absolute widget origin (L,T) receives picture offset (72-width/2,
82-height/2) for nonnegative e. Negative e instead uses
(72-((W-16)>>2),82-((H-16)>>2). These are native arithmetic shifts.
The terrain excludes the eight-cell border and keeps aspect ratio.

**Confidence.** High for named lookup, dimensions, scale thresholds and
local arithmetic in committed build/paint/converter listings. A shipped
preview and a reduction of the main rendered view are excluded by the
tile lookup and independent allocations. Medium for a complete native
mission raster: only the consulted paths and resources were measured.

**Unknown.** Shipped tile-ID population against the unchecked 52x14 lookup,
odd interior-dimension raster bounds, brightness refresh timing and actual
native pixels. A bounded map census and a named original mission frame
would settle these inputs and presentation outcomes.

### MISSION-084

R0310 first blits [L01161], loaded from
graphics/interface/CrystalR.bmp: 160x158 BGR24, identical in ROM1 EN/RU.
MISSION-064's second raw buffer is this object's converted pixels at
[[L01161]+0x10]+8. Two different RGB samples exclude a flat black buffer.

Dirty flag view+0xdc selects fresh shaded base widget+0x60; zero selects
fog cache widget+0x64 and skips the masked loop. At i=y*W+x, the exact
masked words are i,i+1,i+W+1,i+W+2. The lower pair is shifted right;
these are not the ordinary object-mark quad. OR 0 copies the aligned
background block, OR 0x8000 stores ((background>>1)&mask)+((terrain>>1)&mask),
and OR 0x4000/0xc000 preserves terrain. The channel mask prevents cross-channel
carry. Block side is 1<<max(e,0); map stride is one or two from MISSION-083.
The completed raster rows enter the bottom-up cache before view+0xdc is cleared.
Object marks and the view outline are drawn after that copy and are not cached.

TERR-TILE-079 and the retained TERR-FOG-082 mapping supply ordinary state
names. ALM-TILEVIEW-122 admits raw01; mixed raw01/raw10 can produce OR 0xc000
without a raw11 sample. The exact OR cases do not require global raw01 absence.

**Confidence.** High for the constructor/path, representative resource values,
complete local fog branches and row-cache copy. Terrain/uniform-shroud rivals
are excluded by the concrete background resource and pixel-pointer chain.

**Unknown.** Complete alias-based background writers and first dirty-event
delivery were not searched. Runtime entry or a bounded writer/notification
trace would settle them.

### MISSION-085

MISSION-063 supplies the object-map traversal and class set. Fresh vtables
bind CStructure/CBridge/wooden bridges to R1307, and CUnit/CAirUnit
to R1308. Object fixed-point coordinates +8/+0xc shift right by eight.
For e>=0, mark origin is picture origin plus (cell-8)<<e. For e<0 it uses
arithmetic (cell-8)>>1.

R2204/R2205 obtain structure extent fields +0x10/+0x14
from [L01425][obj+0x20]. Bridge getters R2206/R2207
read obj+0x138/+0x13c. Nonnegative e shifts extents left by e;
negative e leaves extent results unscaled. Unit paint uses side 1<<e
or literal one for negative e. R0718 fills [left,right)x[top,bottom)
intersected with the current global clip.

Structures/bridges require the ordinary four-corner OR&0xc000==0xc000.
Units additionally require byte +0x15a<=1 and +0x18c&0x80==0.
The raw01/raw10 mixing alternative remains admitted by this OR too.

Colour is word[[[L05816][[obj+0x14]+8]+8]+0x1148]. The owner is
interface CPlayer (UNIT-VPLAYER-022), and its +8 is the shade selector
(PAL-OWN-007, PAL-SHADE-012). The selected object is palette-derived
shade storage, not another player record. Both local paint routines
dereference the owner without a null test or ownerless fallback.

**Confidence.** High for the fresh dispatch/getter readings, every local
gate, scale branch, colour load and half-open clipping. Fixed-pixel
structures and halved negative-scale extents are excluded by those branches.
Unknown for the picture of a null-owner object: the successful upstream
population and any neutral assignment have not been traced.

**Unknown.** Null-owner reachability, neutral ownership assignment and its
colour. A bounded construction/registration trace or an original frame
with a named ownerless structure would distinguish the live alternatives.

### MISSION-086

R0310 uses view scroll +0x5c/+0x60 and visible spans +0x64/+0x68
(SESS-VIEW-028). At nonnegative e, left/top are picture origin plus
(scroll-8)*(1<<e), and inclusive right/bottom add span*(1<<e)-1.
At negative e, origin-minus-eight and span are each divided toward zero
by two separately, then one is subtracted from the far endpoint.
This differs from halving the summed far origin when values are odd.

Colour packs full white through the live channel widths/shifts.
The closing calls are R0311, not R0718. The outline calls
R0769 for four inclusive axis-aligned edges; each pixel satisfies
the half-open global rectangle L01503..L01506. A clipped edge is
removed pixel by pixel; it does not move to the clipping boundary.
The minimap paint contains no picture/widget clip setter. Its Lock/Unlock
are surface operations (AI-CURSOR-225).

**Confidence.** High for arguments, rounding, white and primitive clipping,
read through both paint arms and the complete outline/line routines.
Separate origin/span halves and original-edge clipping rule out the
summed-half and newly-clamped-outline alternatives. Medium for the
complete widget-edge clipping result because the active caller clip is untraced.

**Unknown.** The active clip through the complete widget traversal and
native pixels outside picture/widget edges. Trace that caller population
or inspect a named mission frame with an edge-positioned view.

### MISSION-087

R0310 returns for null view, session+0x3dc&2, missing landscape,
or signed abs(widget+0x6c-view+0xa70)<11. After the counter gate it stores
view+0xa70 in widget+0x6c before testing the landscape. ANIM-CLOCK-001
identifies that source as presentation ticks; no 11-ms timer is read here.

Admitted layer order is CrystalR background, fresh shaded terrain or fog
cache, conditional dirty fog/cache refresh, object-map marks, white view
outline and unlock. Only terrain/fog pixels enter the cache.
R1204 and its seven-entry message table map 0x404 to builder
R2203, 0x403 to the bound-view store and 0x408 to widget+0x6c=-100.
TERR-TILECLEAR-169 establishes one fog-dirty writer, not the complete set.

**Confidence.** High for local gates/order/message dispatch in committed
listings. Every-frame and timer-only rivals are excluded locally by
the explicit counter and dirty gates. Medium for a complete runtime
trigger inventory: notification senders and aliased dirty writers were not swept.

**Unknown.** First admitted paint, elapsed-time cadence, all terrain rebuild
notifications and all fog-dirty writers. A bounded sender/writer inventory
or timed original observation would settle them.

**Amended.** By `ANIM-387`: message `0x404` has one sender to the minimap found, `L22919` in `R0532`, every 320 ticks, on the Ctrl+N day/night key and at the map load (Medium that no register form exists). The other Unknowns stand.

### MISSION-088

The two lawful ROM1 rom.exe files are 1,977,344 bytes and share SHA-256
942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03.
Only EN instructions were decoded; RU equality is an identity check, not
independent corroboration. Both graphics.res directories were parsed and
exactly these payloads measured: interface/MiniMapData.bmp (2,240 bytes),
interface/CrystalR.bmp (75,896 bytes), units/humans/human.pal (16,384 bytes).
Their corresponding SHA-256 hashes agree even though archive offsets differ.

**Confidence.** High for this complete executable and selected-member
population; hashes exclude a locale code/resource difference there.
Unknown for equal runtime pictures, which also depend on unmeasured inputs.

**Unknown.** Map tile/fog/brightness/owner populations, display-format
selection and native frame delivery. A matched-state map/input comparison
and original runtime observation would settle those differences.

## Route observation: into the first mission

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-ROUTE-092 | In one EN run, Accept on the detailed page plays a movie that ends without input and then opens the first mission with a modal message from the hero; no town, map or briefing screen was captured (shots 4 s and 28 s after Accept). | High / Medium | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |
| MISSION-ROUTE-093 | On the EN first mission with the hero selected, the eight command cells show ATTACK <A>, MOVE <M>, GUARD <G>, DEFEND <D>, an empty cell, SWARM <S>, STAND GROUND <T>, RETREAT <R>; the sheet shows XP 1593 and Weight 2.9. | High / Medium | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |

### MISSION-ROUTE-092

One EN run, `-1024`. Catalogue steps `A06`, `B01`..`B16`.

- Accept starts a letterboxed movie; with no input the mission screen follows: the map view at
  the left and the 160-pixel right column (`MENU-COMBAT-017`) at window x 864..1024.
- A modal message with the hero's portrait and an Ok button is shown over the map by the first
  capture of the mission, 28 s after Accept. Eight captures over about 75 s with no input are pixel-identical (`B01`..`B08`): nothing
  on the screen moves while it is shown.
- Ok closes it and a tip popup opens at the top left (SHOW TIPS NEXT TIME, CLOSE); the view
  then animates. CLOSE closes the tip.
- The hero stands in the teleport circle; clicking his figure selects him: a health bar over
  him, the command panel, his portrait and his sheet.
- The original wrote `game9999.sav` in the disposable copy between Accept and the first
  mission capture; no other copy file changed during the run.

**Confidence.** High for what the captures show: the movie at 4 s, the mission with its message
at 28 s, eight identical mission captures. Medium for the absence of a town, map or briefing
screen between them: captures were taken 4 s and 28 s after the Accept click; a screen that
waits for input would have persisted to the 28 s capture, but one that advanced by itself
inside the 24 s gap is not excluded.

**Unknown.** The sub-tick at which the message opens and the hero's memory values were not
read. Whether a town is reached after this mission was not run.

### MISSION-ROUTE-093

Catalogue steps `X01`..`X13`, `Y01`..`Y13`.

- Command cells, row-major (`MENU-COMBAT-018`), hovered: ATTACK <A>, MOVE <M>, GUARD <G>,
  DEFEND <D>; cell 5 shows nothing; SWARM <S>, STAND GROUND <T>, RETREAT <R>.
- Right-column icons: the book OPEN SPELLBOOK <Q>,<B>; the bag OPEN INVENTORY <~>,<I>; the
  right icon MAIN MENU <ESC>. The minimap and the portrait show no tooltip.
- The sheet: Danath, Body 41, Agility 35, Mind 20, Spirit 15, Health 130/130, Mana 0/0,
  Dmg 9-14, Attack 50, Absorb 0, Defense 17, Blade 10, every resistance 7, Weight 2.9,
  XP 1593, Sight 6.1, Speed 19. Weight and XP differ from the detailed page's 0.0 and 0.
- The bag opens a strip along the bottom of the map view with two items: VALUABLE DOCUMENTS
  and MONEY with 100 under it. The book opens an empty strip. Each icon closes its strip.
- The main-menu icon opens a panel: Save Game, Load Game, Game Options, Sound Options, Quest
  Objectives, End Quest, Return to Game. Quest Objectives shows a text panel closed by Ok.
  End Quest shows Victory! in the disabled colour, Exit to Main Menu, Exit to Windows and
  Return to Game; Exit to Main Menu returns to the main menu.

**Confidence.** High for the layout, the tooltip texts and the panels. Medium for the
small-font digit values of the sheet (XP 1593, Weight 2.9 and the others): read by eye from
the 1:1 captures, not re-read in a zoomed crop.

**Unknown.** Game Options, Sound Options, Save Game and Load Game were not opened here.

## Route observation: the mission menu and Game Options

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-ROUTE-094 | Game Options was found in the EN mission menu, not in the main or town menu (three menus opened); Game Options shows speed, eight switches and three modes, and Cancel closes it and the menu. | High / Medium | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |

### MISSION-ROUTE-094

Steps `V015`..`V025`, opened by the menu icon at window (1002,454) in a mission entered from a
loaded town file. Game Options was found in this menu and not in the other two menus opened:
the main menu has no options button (`MENU-ROUTE-162`) and the town menu offers Sound Options
only (`TOWN-ROUTE-558`). The world map, the shop, inn and school screens and the pre-create and
detailed pages were not searched for an Esc menu (Esc was pressed in the town and the mission
only): Unknown.

- The mission menu lists Save Game, Load Game, Game Options, Sound Options, Quest
  Objectives, End Quest and Return to Game.
- Game Options: a Game Speed slider; check boxes Day/Night changes, Smoothing, Shadows,
  Dynamic lighting, Object animations, Show Health, Show flying damage and Tips, all shown
  checked; AutoHealing No, Standard, Often (Standard set); Formation Mode Off, Auto, On (Auto
  set); Retreat Mode Never, Low Health, Medium Health (Never set); Ok and Cancel.
- Tooltips: GAME SPEED, DAY/NIGHT CHANGES, TIPS, AUTOHEALING MODE, FORMATION MODE, RETREAT
  MODE. Ok and Cancel show none.
- Cancel (`V025`) returned to the mission view with no menu open. No option was changed.

**Confidence.** High for the menu's items and the dialog. Medium for the absence of Game
Options elsewhere: three menus were opened (mission, main, town). The options shown are this
install's stored settings, not program defaults.

**Unknown.** The tooltips of the other switches; Quest Objectives and Load Game in this menu.

## Failure without input after a LOAD

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-098 | Of the paths read, three can fail `51.alm` in mode zero without input after a LOAD: the reporter's primary arm (posts only if `Player+0x3e != 0`), its loss-counter arm and the death teardown `R0208`; other `0xb4` posters were not traced. | High / Medium / Unknown | ● active (amended) | [EXP-0633](../experiments/EXP-0633-sav-load-reads/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |
| MISSION-099 | In nonzero mode each Outpost build runs the first instant (`R0262`) whose `+0x34` (first group) or `+0x3c` (later group, repeated player or unit) is its object. The 16 installed loose maps link none: no instant names a group (High). | High / Medium | ● active (amended) | [EXP-0633](../experiments/EXP-0633-sav-load-reads/), [EXP-0808](../experiments/EXP-0808-gaps-town/) |

### MISSION-098

- Script, both roots, identical (`tools/mis30 -mode dump`, labels omitted): 10 instants, 9
  checks, 7 triggers. The one LOSE node (instant opcode 5, index 4, id 5) is named by no
  trigger. No check has opcode 18 and none has opcode `0x10003`. The WIN node (id 7) runs from
  the trigger whose check is group 5's live count equal to 0 (`MISSION-LOSE-025`).
- Writers of the loss counter `session+0xb3b4`: the reset `R1289` (0); the instant dispatcher
  `R0262`, type 5 (`INC`, slot 4 of table `L00566`); the check evaluator `R0433`'s type
  18 arm `R1288` (`INC` when the checked actor's `+0x54 == 0x10`, slot 17 of table
  `L12295`); and the session serializer `R0270`, called from both arms of the world
  serializer `R0414`. `R0262`'s callers are the trigger runner `R0428` and the two
  Outpost routes of `MISSION-099`.
- For `51.alm` in mode zero none of these runs a loss unless the SAV supplies it: no trigger
  names the LOSE node, no check-18 exists, the map builds no Outpost from its checks
  (`SAV-1373`), and the Outpost link needs nonzero mode or a saved `+0x8c`. The counter itself
  can be 1 in the SAV.
- The reporter `R0132` runs per Player from `R1663`, which `R1576` calls when
  `server+0x158 == 0`. The stepper `R0147` calls `R1576` after the sub-tick `R0193`
  when the sub-tick counter `server+0x04` modulo 16 is 15: once per full tick, 992 ms at the
  default speed. `R0075` also calls it after a wait of up to 1000 ms.
- Reporter gates and arms: `MISSION-END-013`, `MISSION-DEFEAT-045`. Below latch 2, a null
  primary `player+0x34` or a nonzero primary stage `+0x13c` latches 2 and sets HP -50 on every
  actor in the flat ownership index (`L06591`); it posts the failure message `0xb4` only
  when joined byte `Player+0x3e` is nonzero and the actual mode is 0 (`L17250..L17251`).
  With `+0x3e == 0` the arm posts nothing. Otherwise `+0xb3b4 == 1` sets latch 2; that arm
  needs no `+0x3e`.
- A third writer of latch `+0x3c`: byte stores of 2 occur at three sites in the image,
  `L08290` and `L08289` (the reporter) and `L17252`. `L17252` is in the death
  teardown `R0208`, called at `L01924` from the actor routine `R0037` when signed
  health `+0x94` is at most -10. When the actual mode is 0, the owner Player's `+0x28` is 0
  and the dying actor's word `+0x0e` is in `0x21..0x3f`, it stores latch 2 and posts `0xb4`
  itself (`push 0xb4` at `L17253`, `call R0623`), with no reporter pass and no
  `+0x13c` test. This site was found at the confidence review of this experiment by an
  image scan; its instructions are not in the committed listings (Medium). Other posters of
  `0xb4` (`L17254`, `L17255`, `L17256`, `L00963`, `L17257`; `L16718` carries the
  immediate) were not traced.
- SAV sources of these inputs: Player `+0x28`, `+0x3c`, `+0x3d`, `+0x3e` and the saved
  reference `+0x34`; the primary actor's `+0x13c` (Unit programme); session `+0xb3b4` and
  `+0xb3ac` (session block); for the death teardown, the dying actor's health `+0x94` and
  word `+0x0e`. LOAD reads both clocks from the file and loads no map (`SESS-084`).
- Timing, inferred: a SAV whose state already meets a reporter arm fails at the first
  reporter pass, within 16 sub-ticks of the first step after LOAD (about 1 s at the default
  speed). «Mission Failed» about 10 s after LOAD needs a state change after LOAD, such as
  the primary reaching a nonzero stage, an actor of the listed type dying in the teardown
  `R0208` (which posts the message at the death, with no reporter pass), or a delay between
  latch 2 and the panel; none was measured.

**Confidence.** High for the script census and the code paths read. Medium for "of the
failure paths read, three" and for the headline's bound: the search covers the writers of
`+0xb3b4`, the callers of `R0262` and the three byte stores of latch `+0x3c`, not the other
posters of `0xb4`, every writer of Player `+0x34` or actor `+0x13c`, or every route to an
actor's death. The teardown site is Medium (one reading, not committed). Unknown which arm
failed the owner's runs.

**Unknown.** The values of the failing SAV and so the path that fires. The file is not in the kept saves: no SAV there names `51.alm` (searched again, 461 files). Run: load that SAV and read per full tick Player `+0x3c`, `+0x3e`, the primary's `+0x94` and `+0x13c` and `session+0xb3b4`.

**Amended.** `MISSION-184` commits the teardown window `L23096..L23097`: the third loss path is High. It tests
neither the latch nor the primary.

EXP-0809. The order of the paths within a tick is fixed. The actor walk runs in every sub-tick and the reporter only in the one whose number modulo 16 is 15, after the walk. So a primary or companion of class 0x21..0x3f with health of -10 or less and a dying count of 0 fires the teardown first (`L17252`). Otherwise the reporter tests the primary (absent, or stage not 0) before the loss counter equal to 1.

### MISSION-099

- `R0128` (called from `R0512`) calls `R1603` only when `[L00285]+0x0c != 0`.
  `R1603` walks the Players at `L00380`; for each with `+0x28 != 0` it resolves `+0x24`
  and passes the object to `R0431`.
- `R0431` builds an Outpost (`new 0xac`, `L14269`) and stores in `+0x8c` the result of
  `R2174(object)`: the first index in the instant collection `session+0xc2b0` whose record
  `+0x34` or `+0x3c` equals the object, else -1. When that is not negative it calls
  `R0262` at once.
- Each time the Outpost's countdown expires, `R0432` builds the actors of its `+0x6c`
  entries and then calls `R0262(+0x8c)` when `+0x8c >= 0` (`SAV-1388`).
- The other two callers of the Outpost constructor, `R0067` and the `.ini` reader
  `R0474`, hold no instruction with displacement `0x8c`: the whole-image enumeration of
  that displacement (390 hits, 206 owners; `listings/disp-8c.txt`) lists no owner `R0067` or
  `R0474`. The stores to an Outpost's `+0x8c` in it are the constructor's `L17258` (-1)
  and `L17259` (the link); the enumeration does not match an address built by `ADD` or a
  pointer held by other code. Outpost's serializer `L08390` restores a saved `+0x8c` from the
  file. In mode zero the link comes only from a SAV that holds an Outpost record (none in the
  116 files, `SAV-1374`).
- `R0262`'s type 5 increments the loss counter and type 4 the win counter. An instant-5
  node can therefore fail a mission with no trigger naming it: in nonzero mode, or after a LOAD
  of an Outpost whose saved `+0x8c` is that node's index.

**Confidence.** High for the calls and stores read and for the count. Medium that a hosted game plays only such loose maps; the campaign maps were not counted.

**Unknown.** Which instant a map made by another author would link; the rule above answers it for a given map.

**Amended.** EXP-0808 Q4. In the map binder the first type-2 group goes to instant `+0x34`. Further groups and repeated players or units share `+0x3c`. The Outpost search `R2174` returns the first instant with the group's pointer in either slot. The 16 loose maps of the two installs, 12 distinct files, hold 11 instants in 11 files and 1,631 groups under a computer's Player; no instant has a group parameter (`evidence/instgroups.tsv`).

## Network-mode reporter export

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-100 | Below latch 2 the reporter exports the character when network mode, a primary with stage 0 and `R0547() >> 4 == 0x14` hold, before its loss and win arms; those arms test counters whose writers were not searched. | High / Medium | ● active (amended, branch candidate) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |

### MISSION-100

- Reporter `R0132` (`listings/ranges.txt`, `L17979..L17980`): a null primary or a
  nonzero stage byte `+0x13c` takes the latch-2 arm (`MISSION-DEFEAT-045`). Otherwise, when
  `[server]+0x0c != 0`, the primary is non-null and `R0547(primary) >> 4 == 0x14`, it calls
  `L12802(player)` at `L17928` (`HERO-214`).
- Then loss counter `+0xb3b4 == 1` logs the message at `L08291` (`L17981`; a
  mission-failed message), sends `0xb4` and stores latch 2 unless the latch is already 2;
  success counter `+0xb3ac == 1` logs the message at `L08288` (`L17982`; a
  mission-complete message), sends `0xb5` and stores latch 1 unless it is already 1. The
  latch-2 arm stores latch 2 (`L08290`) and, when the player's `+0x3e` is 0, calls
  `L06591` (`L17983`); whether the map then ends was not read.
- On the 10 EN loose maps no instant-4 node exists (`MISSION-WIN-003`). The writers of the
  counters `+0xb3b4` and `+0xb3ac` were not searched in this experiment.
- `R1290` (`L17984..L17985`) decrements `[L08257]`; at 0 it stores 2 and calls the
  placement `R0065`, otherwise it logs the message at `L17986` (`L17987`; a wait for
  new heroes).
- `R2318` (`R2318..L17988`) returns unless `[server] >= 0x708`, then calls a function
  with argument `0x3001` (unread; taken as a file open, Medium) and formats a message
  (`L17989`, pushed at `L17990`; a session-statistic title) with `[server]`. No direct
  caller was found (`listings/refs.txt`, `callto:R2318`, 0 hits), so whether it runs is
  Unknown.
- The texts at these addresses were read from the string table in an uncommitted pass; the
  committed listings hold the addresses and the pushes.

**Confidence.** High for the gates and the order. Medium for the meaning of `0x14`: `R0547`
was not read. Medium that only scripted code writes the counters `+0xb3b4` and `+0xb3ac`:
their writers were not searched. Medium that the loose maps of `MISSION-WIN-003` are the maps
the dialog offers: the dialog's directory is unread (`SESS-100`). Medium that `[server]`
counts seconds: the unit rests on the hour, minute and second formatting of `R2318`.
Medium for the texts named by address.

**Unknown.** Whether a network map ever ends for a lone player. A run of the EN original that
hosts one loose map alone for 40 minutes, with a capture each 10 minutes and the root listed at
the end, settles it.

**Amends.** `MISSION-DEFEAT-045` reads the reporter's gates; this card adds the export call
between the latch-2 arm and the counter arms.

**Amended.** `MISSION-244`: no direct call and no dword at any byte offset names `R2318`, so the statistics file is not written (Medium for a computed call). Its body was read whole.

## The payment of a finished mission as a session command (EXP-0667)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-103 | `R1298` sends session command 0x3e with its argument at `+0x0a`; the arm adds it unscaled to the named Player's purse, and refuses it when `server+0x0c` is nonzero (the map declares more than one participant). | High / Medium | ● active | [EXP-0667](../experiments/EXP-0667-rom1-goods-inns/) |

### MISSION-103

Listings EXP-0667 `evidence/p9/listings/w-R1298.txt`, `evidence/p6/op3e.tsv`, `evidence/p9/callers.tsv`; EXP-0249 `evidence/route-listings.txt` (`L08146..L18873`).

- `R1298` fills the shared packet `L02444`: byte `+9` = 0x3e, word `+5` = word `+4` of the client's Player, word `+7` = 0, dword `+0x0a` = the argument. It submits it through `R0217` on `L00625`.
- Its one rel32 caller is `L07509`, the mission-end arm that passes the finished mission's `Payment` (`MISSION-MONEY-022`, `REG-SCN-067`). `R1298` is the one immediate store of 0x3e at `+9` in `.text` (`evidence/p6/op3e.tsv`); three `push 0x3e` sites (`L18874`, `L18875`, `L18876`) and register-sourced stores of the byte into the shared packet were not read (Medium).
- The arm `L08146` compares dword `server+0x0c` with 0 (`L18877`); it applies only when `server+0x0c` is 0, the map header not declaring more than one participant (`SESS-DEFEAT-064`, `ALM-MODE-070`, `L02087`); not equal leaves the arm (`je L18878`, else `jmp L08617`). It resolves the Player through `R0079`; zero leaves the arm (`L18879`).
- It pushes 1 and dword `cmd+0x0a` and calls the purse routine `R0449` (`L18880..L04969`): the amount is added as it stands, with flag 1. The client arm of the purse message prints its gold line for flag 0 only (`ITEM-PURSECALLER-216` section).
- So the gold of a mission taken at the campaign's inn is one registry value paid in one step when the mission ends; no increment is computed on this path.

**Confidence.** High for the builder, the arm and the one immediate store. Medium for the producer census (the `push 0x3e` sites and register-sourced stores) and for the whole chain as seen in play: the transport between `R0217` and the arm is at its claims' grades.

**Amends.** `MISSION-MONEY-022`, `REG-SCN-067` (both left `R1298` unread): narrows the sign and recipient clause, which is read for the arm (High); the transport stays Medium.

## The x87 control word from process start to the pursuit pass

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-107 | The entry point runs hook `L03697` before the call at `L20329` (`L20330`, not read); it requests 53-bit precision; later runtime requests (`FAME-027`) were not read. The word at `R0435`'s slope store stays Unknown. | Medium / Unknown | ✔ promoted (amended) | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### MISSION-107

Listings in `experiments/EXP-0683-rom1-sav-sim/evidence/` (`n1`, `n2`, `n3`, `n6`, `n7`, `n8`, `n9`; census `fpcensus.tsv`; header `pe-info.tsv`). Instrument: capstone linear decode of the EN `rom.exe` (SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`); no Ghidra project, so call-site sets are rel32 and dword-reference sweeps.

- Order from the entry point `L03695`: the calls at `L20331`, `L20332`, `L20333`, `L20334`, `L20335`, `L20336`, `L20337` and `L20164` (`R0803`) precede the command-line scan and the call at `L20329` (`L20330`, not read). Bodies of `R0803` and the other callees except the two named below were not read as FPU routines; the census below bounds them.
- `R0803` loads the dword `[L03696]`, tests it and calls it (`R0803`..`L20165`). The `.data` dword at `L03696` holds `L03697` in the image (sweep for the value `L03697` finds that one site, none in `.text`). Then two calls of `R2324` over `L20338..L20339` and `L14049..L20340` (not read).
- `L03697` calls `L20167` (six pointer stores at `L20341..L20342`), `L20168` (an `IsProcessorFeaturePresent(0)` probe through `kernel32`, tail `jmp L20343`, not read), stores `[L20169]`, calls `L03714` and executes `fnclex` (`L20344`).
- `L03714` pushes `0x30000` then `0x10000` and calls `L03715` (`L03760`..`L20170`), whose only call is `L03716` (`L20345`). `L03716` reads the hardware word with `fnstcw` (`L20171`), converts it with `L20172`, forms `(value & mask) | (old & ~mask)` (`L20173`..`L03759`), converts back with `L20174` and loads it with `fldcw` (`L20151`). In `L20174` the precision field `0x30000` maps value `0x10000` to bit 9 (`or ah, 2`, `L20346`) and value 0 to bits 8 and 9 (`or ah, 3`, `L20347`); the rounding field is outside the mask, so the setter leaves it as inherited.
- Census (`fpcensus.tsv`): 71 control or environment instructions in `.text` (36 `fldcw`, 23 `fnstcw`, 3 `fnclex`, 2 each `fldenv`, `fnsave`, `fnstenv`, `frstor`, 1 `fninit`), the same count as `FAME-027`. One `fldcw` below `R0544` is the jump-table word at `L03741`. The import table lists no `_controlfp` or `_fpreset` name (`pe-info.tsv`); the `fninit` at `L03717` sits in entry `L03762`, which `FAME-027` reports without a direct call or dword reference (not re-derived here).
- `FAME-027` lists four requests of `0x133f` (64-bit) at `L03754`, `L03755`, `L03756` and `L03757` and 16 saved-word callers of `L03753`; none was read here.
- The census is a count of control instructions, not a classification of what each does; the claim that no instruction outside the hook's chain changes the word in force at `R0435` is not made.
- The runtime entries `R0812` (tangent), `L03746` (base-10 logarithm, `fyl2x`) and `L03748` load `0x027f` from `L03744` only when the word read by `fnstcw` differs (`L03745`, `L03751`, `L03752`) and leave through `L18474`, which compares the saved word at `[ebp+8]` with `0x27f` and reloads it with `fldcw` when different (`L20348`..`L20349`). Their net effect on the persistent word is none.
- DirectDraw: `L20350` calls the thunk `L20351` (`jmp [L20352]`, the `DirectDrawCreate` import slot) at `L20353`, then calls slot `+0x50` of the object at `[L20354]` with the pushes `8`, `ecx`, `eax` (`L20355`..`L20356`); `L20357` calls the same slot after `push 0x11`. Neither flag value has bit `0x1000`. That slot is the cooperative-level call by the interface layout, which is outside knowledge and not read from the program.

**Confidence.** Medium for the hook, its call order and the requested precision, read as instructions in the EN image only (no RU window) and from a linear decode. Unknown for the precision and rounding field in force at `R0435`'s slope store: the hardware word at process start, the loaded libraries (`ddraw.dll`, `dsound.dll`, `smackw32.dll`, and the install's own `ddraw.dll`) and the DirectDraw cooperative-level call can change it after the hook, and none of that code was read. The 16 saved-word callers of `L03753` (`FAME-027`) and the sites at `L20358`, `L20359` were not read.

**Unknown.** The control word at `R0435`. The program asks for 53 bits at start and changes the word nowhere in between for good. DirectDraw and the driver run after that request, and the program does not ask them to keep the word: the cooperative level is set with 8 in a window and 0x11 in full screen, without 0x1000. Run: read the word at `R0435` in both modes.

**Extends.** `MOVE-230`, `FAME-027`, `FAME-025`, `MAGIC-481`: orders the setter against the entry point and reads the two `+0x50` call sites; their Unknown on the native word stays.

**Amended.** EXP-0809. The choice of the cell does not depend on 53 or 64 bits. The slope is stored as a single; for coordinates of a map of up to 160 cells no product comes close enough to an integer for the two to differ, and 200,000 random cases agree. With 24 bits 4 of the 200,000 cases move the first probed cell, by one cell (`models.txt`); `MOVE-098` counted 7 of 20,000 in its own set.

## The equipment message against the server tick

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-108 | In one sub-tick `R0193` the item-move command runs in the drain before the actor walk and the flush; on the local path the client dispatcher dequeues its equipment message after the flush in the same timer step (0 ticks). | High / Medium | ● active (amended) | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |

### MISSION-108

Listings: `experiments/EXP-0683-rom1-sav-sim/evidence/n10` (`w01`..`w06`, `callers.tsv`) and `evidence/n11` (EN `rom.exe`, linear decode). The three productions of the question, `R0059`, `R0208` and `R0003`, were not re-read; their placement comes from the sub-tick body and the older claims named.

- The order of the actor walk and the flush inside the sub-tick is `SESS-TICK-006`'s; this card re-reads it and adds the drain loop and the client side. Order of the sub-tick `R0193`, by the calls in its body: `server+0x04` is incremented (`L05394`); the drain `R0191` (`L09146`); the list pass `R0426` on `server+0x14` (`L01866`); the actor walk `R0427` on the owner at `[L00240]` (`L01867`), which calls each actor's slot `+0x18` (`SESS-TICK-006`); the flush `R0611` on `L00522` with the counter as argument (`L09336`).
- The drain `R0191` loops `R0513` on `L00522` and passes each record to the command dispatcher `R0061` until `R0513` returns 0 (`L09378`..`L09379`). The item-move arm of `R0061` therefore runs, with its serializer call at `L03270` (`HERO-189`), before `R0426`, before the actor walk and before the flush. A server production inside the actor walk of the same sub-tick runs after the command and before the flush, hence before any client can dequeue the message. Whether `R0059` (called from `R0208` and `R0003` per the registry and `HERO-215`) reads the equipment fields the command wrote was not read here.
- Sub-tick calls: `R0193` has two call sites, `L01864` and `L01863` (`callers.tsv`); `R0147` has one call of `R0193`, at `L01863`; the four calls at `L04423`, `L18978`, `L06009` and `L14432` precede it only when the compare at `L04422` against `0xc` holds, because the `jne` at `L14105` lands on `L20360`, the instruction before `L01863`, so the sub-tick runs on every pass through that point of the routine (the branches before `L04422`, including the `jmp` at `L02034`, were not followed). The routine of `L01864` was not read.
- `R0147` has four callers: `L03062`, `L02626`, `L03779`, `L03780`. The client dispatcher `R0509` has 15 call sites (`callers.tsv`), among them `L03063` and `L02960`, which follow `L03062` and `L02626` in `R0260` and `R0454` (`ANIM-113`). The handler of `L03779` (window `R0455`..`R0640`) contains no call of `R0509` and no virtual call at `+0x48`; the message flushed in that step stays queued until a later step runs the dispatcher. The routine of `L03780` and its dispatcher site `L03785` were not read as a pair.
- Delivery on the local path: the flush appends the packets to the client endpoint's receive list in the same call (`ANIM-121`, High / Medium), so the client dequeue of the same timer step handles them: 0 ticks. Latency on the socket path of the same code is Unknown (`ANIM-121`).
- The client producers that read the new class (`R0603`, `R0620`; `HERO-187`) run in the `0x401` pass after the dispatcher in `R0260` and `R0454` (`ANIM-113`). On those two timer paths no client producer runs between the command and the client's handling of its message; the server productions in the actor walk can.

**Confidence.** High for the sub-tick order and the drain loop, read as instructions. Medium for the delivery latency (`ANIM-121` read the append and the dequeue; the socket path and the unread timer handlers are open) and for the claim that no client producer intervenes on paths other than `R0260` and `R0454`.

**Unknown.** Whether a `0x401` pass without a preceding dispatcher exists on a path the saved play uses (the `R0455` and `L03780` paths); the latency on the socket path; whether `R0059` reads the fields the command wrote. Settle with the original: in a session with a second network player, put a sword on a bow-armed hero during the wind-up and log, per timer step, the dequeue of the equipment message and the first `0x401` pass.

**Amends.** `HERO-189` (its Unknown on the interval: this claim places the command, the actor walk, the flush and the dequeue in order for the local path). **Extends.** `ANIM-113`, `ANIM-121`, `SESS-TICK-006`.

**Amended.** `ANIM-602`: the item move does not stop a running strike or cast, so its release can fall in the unit walk of the same step, before the client has the new class.

## A computer group's Outpost: build at map load and the members' return (EXP-0692)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-112 | With [L00285]+0x0c nonzero, map load gives each nonempty group of each Player with +0x28 nonzero one Outpost at the truncated mean member cell: one entry per member (class byte, kind, 1, larger extent), countdown 120. | High / Medium | ● active (amended) | [EXP-0692](../experiments/EXP-0692-rom1-mage-outpost/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |
| MISSION-113 | A computer group's Outpost rebuilds it at the 121st phase-12 step after its last member's teardown: one new actor per entry, seated by R1145 around the Outpost cell at radius = the entry's low byte; a failed seat drops it. | High / Medium | ● active (amended) | [EXP-0692](../experiments/EXP-0692-rom1-mage-outpost/) |

### MISSION-112

Committed listings: `EXP-0670` `n1/listings/w-R1603-multi.txt`, `w-R0431-multi.txt`, `n7/listings/w-L17038.txt`;
`EXP-0668` `n7/listings/w-L21166-multi.txt`, `n8/listings/w-L19039-multi.txt`; `EXP-0633` `out/listings/functions.txt` (`L17269`).
No window of this experiment.

- Gate and moment. The map loader `R0128` calls `R1603` at `L19032..L17598`, after the `.alm` spawner call
  `L00958`, only when `[L00285]+0x0c` is nonzero (`MISSION-099`, `SAV-1429`, `AI-LOAD-099`).
- Players. `R1603` walks the Players at `L00380` and, for each Player whose `+0x28` is nonzero, calls `R0431`
  for every group of its `+0x24` list. `+0x28` nonzero is read as computer control, Medium (`AI-633`, `AI-678`; the `.alm` type-5
  `+0x04` word, `ALM-PLAYER-069`); the builder tests no other Player field.
- Geometry. `R0431` skips a group whose member count (`R0197`, `L21167`) is 0. Over the members it sums, and
  takes the least and greatest of, the cell x (`R0299`) and y (`R0300`) of `member+0x10`; it divides each sum by
  the member count with `idiv` (`L21168`, `L21169`; truncation toward zero). The spread is the x extent when it is
  greater than the y extent, else the y extent (`L21170..L21171`). It sets a Position from the low bytes of the two
  means (`R0289`, `L18406`) and clamps it (`R0290`, `L21172`; 8..size-9, `SESSION-124`).
- Outpost. It builds a `0xac` Outpost through `L14269` (`L14467`), stores `+0x14` = the group's `+0x44` (its Player,
  `AI-449`) and `+0x80` = the group's key `+0x1c` (`L18983`, `L19067`) and copies `+0x84` into `+0x88`
  (`L05118`).
- Entries. For each member it calls `L17038` with the member's class byte `+0xc`, the member's virtual `+0x30` result
  (no argument pushed), 1 and the spread (`L21173..L19071`). `L17038` passes the count of the `+0x6c` array as
  the index to `L17269`, so every member appends its own entry; `L17269` stores the words `+0` class, `+2` kind,
  `+4` count, `+6` radius and sets `+0x84` and `+0x88` to `0x78` (120).
- A second route builds Outposts for opcode-`0x10003` nodes in the LOAD binder (`SAV-1373`, `SAV-1430`); it is not
  part of this claim.

**Confidence.** High for every step above: each is an instruction in a committed listing. Medium for the gate's game
meaning: `[L00285]+0x0c` nonzero is the hosted-session condition the join walk also tests (`PARTY-056`); no other
reader of it was classified here. Medium that `+0x28` nonzero means computer control (`AI-377`, `AI-678`, `MAGIC-430`;
`UNIT-OWNER-009` is partly retracted) and that `R0197` returns a member count (`SAV-1410`, `SAV-1337`).

**Extends.** `SAV-1388`, `MISSION-099`, `SAV-1429`: the build's geometry and entries.

**Amended.** EXP-0809. The gate word is set by the map itself. The server start stores 0 for a campaign and 1 for a host (`R0119`: phase below 2). The map load then overwrites it with 1 when the map's type-0 dword `+0x70` is above 1, else 0 (`L02087..L02089`), before the call at `L17598`. All 28 campaign maps of each root hold 1 there, so in a campaign the word is 0 and `R1603` does not run. The installed multiplayer maps hold 4 to 16, so in a hosted game it is 1 and the routine runs. The one exception is the RU `Horror.alm` with 1: hosted, it runs with 0 and gets no Outposts.

### MISSION-113

Committed listings: `EXP-0668` `n12/listings/w-L12568.txt`, `n12/listings/w-R0432.txt`; `EXP-0684`
`n18/listings/w R1145.txt`; `EXP-0490` `bodies/player-remove-unit-R2059.txt`. No window of this experiment.

- Emptying. The teardown takes the actor out of its group in the sub-tick it fires (`TRIG-REAP-017`). The detach
  `R2059` removes an empty group from `Player+0x24` only when the owner's `+0x28` is 0 (`PARTY-042`), so a computer
  group stays, with its key `+0x1c`.
- Counting routine. In each `R0147` call whose old sub-tick counter `& 0xf` is 12, `R0860` runs, then `L18977`
  walks the Outposts and calls slot `+0x14`, `L12568`, before `R0193` runs the actors' sub-tick slot `+0x18`, where
  a teardown happens (`SAV-1409`, `SAV-1427`). `L12568` finds the group record whose key equals `+0x80`; a positive
  member count returns with `+0x88` untouched; with count 0 it decrements `+0x88` and returns when the old value was
  positive; otherwise it calls `R0432` and stores `+0x84` into `+0x88` (`SAV-1410`, `SAV-1427`).
- Delay. `+0x88` is 120 while the group has members (`MISSION-112`; a build reloads it from `+0x84`, 120). The first
  phase-12 step after the last teardown is the first empty step; steps 1..120 count 120 down to 1 and step 121 (old
  value 0) builds. Phase 12 comes once per full tick, so the members return 120 full ticks after the first empty step.
- Build `R0432`. For each entry, kind 0 builds a `0x198` Unit through `R0501` from the name of class record
  `+0` of table `L02114` (`L21174..L09223`); a nonzero kind builds a `0x1e8` actor through `R0497` from table
  `L02111`. An actor whose `+0xe` is 0 is deleted (`L21175..L21176`). It is seated by `R1145` with the Outpost
  Position's x and y and the low byte of the entry's radius (`L21177..L21178`); a failed seat deletes it and goes to
  the next entry (`L21179`, `L21180`). A seated actor is registered (`R0411`), gets `+0x14` = the Outpost's
  Player, joins the Player's flat list (`R0032`) and the group record (`R0152`), then `R0811` runs. After the
  entries `R0125` runs and the instant `+0x8c` when not negative (`MISSION-099`).
- Who returns. Every entry, so every member present at map load, comes back at the same step as a new actor of its
  class (its slots are written at construction, `MAGIC-633`); a member that joined later has no entry.
- Cell rule `R1145`. With `r` the radius low byte: `T = r*r/2 + 1` (`L21181..L21182`), `h = r/2`
  (`L21183`). It first sets the actor's Position to the Outpost cell (`L14136`). Random phase, `T + 1` tries
  (`jle` at `L06650`): `y' = y - h + R0861(r)`, then `x' = x - h + R0861(r)` (`R0861(n)` gives 0..n and
  draws nothing for 0, `MAGIC-284`), clamped by `R0290` and tested by `R1287` (the whole footprint in the dynamic
  and static planes, `MISSION-109`). Raster phase only when `r > 0` (`L14139`): x from `x - h` to `x + h` outer,
  y from `y - h` to `y + h` inner, each clamped and tested. The first free cell is occupied (`R0050`, `L06653`);
  otherwise it returns 0.
- Taken cell. With `r = 0` (a one-member group, or a spread whose low byte is 0) the Outpost cell is tested twice and a
  taken cell drops the member, as does a zero return of the occupy. With `r > 0` the search ends without a cell when
  the `T + 1` random cells and every raster cell are refused; `R1145` also returns the occupy `R0050`'s result
  (`L06653`), which `MISSION-109` and `MOVE-121` read as 0 on a taken cell-record slot, and a zero return drops the
  member the same way (the build deletes the actor on a zero return, `L21179`). A dropped member is retried only at the next build: when no member was seated the
  group stays empty and the next build is the 121st step after; when some were seated, after the group empties again.
- A ground body left at health exactly 0 is never torn down (`HERO-ZERO-070`; a flier, `movementType` above 1, is set
  to -1000 at its countdown's end and is torn down; the card is bounded by block copies and continuous health
  effects), so a group whose members include one never empties and nothing returns.

**Confidence.** High for `L12568`, `R0432`, `R1145` and the step order: each is an instruction in a committed
listing or a cited High claim. Medium for the composition: that the walked container holds the Outposts is Medium in
`SAV-1427`, and stores to `+0x88` outside the read zones are unclassified (`SAV-1431`); `TRIG-ACTIONWRITE-135`'s action
31 stores `+0x88` of a payload whose `+0x80` matches a parameter, a shape that fits an Outpost, with its payload class
Unknown. Medium that `+0x28` nonzero means computer control (`AI-377`, `AI-678`, `MAGIC-430`; `UNIT-OWNER-009` is
partly retracted) and that `R0197` returns a member count (`SAV-1410`, `SAV-1337`), which the "computer group" of the
headline rests on.

**Unknown.** Whether script action 31 resets an Outpost's countdown. Run that settles the timing: `rom.exe` EN, a hosted
multiplayer map with a computer Player's monster group, all members killed at one tick; record the sub-tick counter at
the last teardown and at the members' reappearance and compare with 121 phase-12 steps; repeat with a unit standing on
the Outpost cell of a one-member group and confirm the member stays away.

**Extends.** `SAV-1388`, `SAV-1410`, `MISSION-SEAT-012` (the seat rule), `MOVE-121` (the occupy result): the delay in phase-12 steps from the last teardown, who returns, and the seat rule
and its failure.

**Amended.** By `UNIT-759`: script action 31 stores its second number into the countdown `+0x88` of each Outpost of the named Group (High); the run named above still stands for the timing.

## The footprint test of the occupy and the claim routines' call sites (EXP-0683)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-109 | `R1287` tests the whole footprint in the dynamic and static planes against `mover+5`; in `R0050` a 0 only calls two no-op stubs, so a size-2 unit is refused by a taken cell-record slot, never by a claim bit. | High / Medium | ● active | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |
| MISSION-110 | The next cell's claim is written in the first `R0054` call that meets it, before the heading comparison; cleared at the seven direct `R0046` sites `AI-888` reads (indirect calls outside the sweep); `R1287` reads the bits. | High / Medium | ● active | [EXP-0683](../experiments/EXP-0683-rom1-sav-sim/) |

### MISSION-109

Listing `w01-R1287.txt` of `experiments/EXP-0683-rom1-sav-sim/evidence/n24/`. Instrument: capstone linear decode of the EN `rom.exe`; no Ghidra project.

- `R1287(this = world, unit)` reads the side n through vtable `+0x1c` (`L20361`) and the packed cell word at position `+2` (`L20362`). Two passes of the same loop run over the n by n square, x outer and y inner (`L20363`..`L20364`, `L20365`..`L20366`): the first reads the byte at `world + 0x20000 + cell` (`add ebx, 0x200`, `shl ebx, 8`, `L20367`..`L20368`), the second at `world + 0x10000 + cell` (`add ebx, 0x100`, `L20369`..`L20370`), each `test` against byte `mover+5` (`[unit+0x154]+5`, `L20371`, `L20372`). A nonzero result jumps to the return of 0 (`L20373`, `L20374`, `L20375`..`L20376`); a clear square returns 1 (`L20377`).
- In `R0050` a 0 from `R1287` with mover `+0x80` different from the packed cell calls the stubs `R1361`, `R0459` and continues to the per-cell `R0458` loop (`MOVE-121`, `MOVE-088`). The occupy returns 0 only on a taken cell-record slot (`TERRAIN-315`).
- A size-2 unit routed beside a held cell that blocks only the far corner of its first step, composed: the relaxers test the plane byte of one neighbour cell per step (`AI-882`, one cell, not the square) and label it when that byte is clear; the footprint tests are `R1055`, `R0048` and the occupy (`AI-887`), so the label search does not exclude the step. The step `R0047` (when the cell changes) releases the old footprint, claims the old cell and calls the occupy, whose return it does not test (`MOVE-088`). The occupy fills the cells before the taken one and stops (`TERRAIN-315`, restating `SAV-CELLFAIL-583`), and the unit continues the transit; the next release loop at a cell whose slot is empty ends there (`MOVE-088`, `MOVE-095`). The fields written on the call are `mover+0x72`, `+0x82`..`+0x85` (`MOVE-121`).

**Confidence.** High for the `R1287` body (whole, 97 instructions). The statements that `R0050` refuses only on an occupied slot and that its 0 path calls only two empty stubs are not read in this experiment (no window of `R0050` or of the stubs): they are `MOVE-121`'s (whole read of `R0050`) and `MOVE-088`'s (the stubs are one return each). Medium for the composed sequence: it takes the far corner as a slot already taken by another unit, which the question leaves open (a claim bit alone is not a refusal here), and relies on `AI-882`, `AI-887`, `MOVE-088`, `MOVE-095`, `MOVE-121` at their grades. The 68 direct callers of `R0045` (`evidence/n24/callers.tsv`) were counted, not read, and none was assigned to this case.

**Unknown.** Settle with the original: a size-2 unit routed beside a held cell, recording the four cell-record slots and the plane bytes on each tick.

**Amends.** None. **Extends.** `AI-882`, `AI-887` (their Unknown on the native run), `MOVE-121`, `MOVE-088`, `SAV-CELLFAIL-583`, `SAV-CELLENTRY-582`.

### MISSION-110

Listings `w01-R1287.txt` and `callers.tsv` of `evidence/n24/`; older claims `MOVE-219`, `AI-888`, `MOVE-CLAIM-007`, `AI-882`, `AI-887` (rows `R0054`, `R0257`, `R0046` of `older-claims.tsv`). Instrument: capstone rel32 sweep of `.text` (554,587 decoded instructions); no Ghidra project.

- Census, direct `call rel32` sites: `R0257` one (`L07007`); `R0046` seven (`L01756`, `L07136`, `L07167`, `L07168`, `L07005`, `L14774`, `L18318`); `R0058` three (`L01945`, `L07126`, `L02037`); `R0048` three (`L18308`, `L18309`, `L18300`); `R1055` three (`L16009`, `L17475`, `L17476`); `R0050` six (`L06653`, `L17469`, `L07127`, `L02042`, `L07169`, `L17470`); `R0045` 68. `AI-883` named eight sites in its Unknown; `AI-888` reads seven and closes it. This rel32 sweep finds the same seven; an indirect call is outside the sweep. The claim does not assert seven as the whole population.
- This card restates the census of `AI-888` and the order of `MOVE-219` (High / Medium, read from listings not re-read here); the sweep reproduces `AI-888`'s seven sites and its 68 callers of `R0045`.
- Timing: the claim of the next cell is made by `R0257` at `L07007` in the first `R0054` call whose head cell differs from `mover+0x80`, before the facing comparison at `L07009` and the turn call (`MOVE-219`); the turn calls that follow find `+0x80` equal and write nothing. It is cleared at the seven sites above, among them `L07005` (when the head cell changes) and the release `R0045` (`MOVE-219`, `AI-888`).
- Size and class: the OR covers the n by n block at the claimed cell with bit `0x40` for class 1 or 2 and `0x80` for class 3, except cells inside the unit's current footprint (`AI-888`); both unit sizes and the flyer follow the same order, since no class test precedes the claim in `R0054` (`MOVE-219`).
- A second unit asking for the same square during the turn: `R1287` (`MISSION-109`), `R0048` and `R1055` test the plane byte against its own `mover+5`, and the dynamic relaxers skip a neighbour whose byte meets their mask (`AI-882`, `AI-887`). Whether a ground unit's `mover+5` includes bit `0x80` or a flyer's includes `0x40` was not read, so which class sees which claim is Unknown.

**Confidence.** High for the census and for the order in `R0054` (`MOVE-219`). Medium for the effect on the second unit: the mask byte `mover+5` and the plane content are `MOVE-PLANE-005`'s and were not re-read.

**Unknown.** The mask byte per class. Settle with the original: order a large ground unit and a flyer to step beside a second unit's route, record plane bytes on each tick during the turn.

**Amends.** None (`AI-888` already narrows `AI-883` to seven sites; this census agrees). **Extends.** `MOVE-219`, `AI-888`, `MOVE-CLAIM-007`.

## Cell tests for a unit with its own start position (EXP-0711)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-115 | A placed unit's own start cell gets radius 0: clamp to 8..size-9, the n-by-n footprint against both planes and Mover `+5`, occupy; a failure destroys it; Group lookup and stances come after placement | Medium | ● active | [EXP-0711](../experiments/EXP-0711-rom1-sim-static/EXP-0711.md) |

### MISSION-115

Composed from published bodies; no window of this experiment. Census `evidence/n1/callers.tsv` (13 rel32 sites of
`R1145`, 5 of `R0290`, 3 of `R1287`). Older claims used: `MOVE-120`, `MISSION-109`, `SESSION-124`,
`MISSION-SCATTER-053`, `PARTY-056`, `MOVE-197`, `TERR-228`, `AI-476`, `AI-LOAD-099`, `AI-GROUP-009`, `SAV-1356`.

- Guard. The type-6 start path skips a record whose owner names no Player before construction, placement, Group
  lookup or order stores (`AI-476`).
- Before placement the spawner writes the authored overrides and calls `vt+0x50` (`L04446`), then calls
  `R1145(rec+0x00 >> 8, rec+0x04 >> 8, 0)` (`L12752..L11042`, `MOVE-120`).
- Radius 0. `R1145` stores the requested cell through `R0289` and makes `(r*r)/2 + 2` = 2 attempts; with r = 0
  the draw returns without drawing, so both attempts test the requested cell, and the square scan runs only for a
  positive radius (`MOVE-120`, `MISSION-SCATTER-053`). The clamp `R0290` bounds the cell to 8..size-9 and its flag
  result is not used (`SESSION-124`).
- Width and occupancy. `R1287` reads the side n through `vt+0x1c` and tests every cell of the n by n footprint in
  the planes at `grid + 0x20000` and `grid + 0x10000` against Mover byte `+0x05`, failing on any common bit
  (`MISSION-109`, `MOVE-120`). On success `R1145` occupies the footprint (`L06653`, `MOVE-197`, `TERR-228`).
- Failure. A zero return logs and destroys the actor through `vt+0x04` (`MOVE-120`).
- After placement the spawner finds the Group whose key equals the record's `+0x40` or builds one
  (`L00292..L00296`, `AI-GROUP-009`), and the map load sets stances after the placements (`AI-LOAD-099`).
- A carried party member instead goes to the drop cell at radius `trunc(max(5, sqrt(n) + 4))`, the hero first at
  radius 0 (`PARTY-056`, `MISSION-SCATTER-053`); the walk reads the carried Mover's word `+0x80` before it replaces
  Mover `+0x154` and Order `+0x158` (`SAV-1356`).

**Confidence.** Medium: composed from `MOVE-120`, `MISSION-109` and `SESSION-124` (High for their bodies) and from
`AI-476`, `PARTY-056` and `SAV-1356` (High / Medium); no body was re-read here.

**Unknown.** Which fields beyond the Group and the stance the spawner writes after `L11042`. Settle with the
original: start a mission whose type-6 record cell is blocked by a structure footprint and record whether the unit
appears; dump one placed unit's block before and after the spawner's return.

**Extends.** `MOVE-120`, `MISSION-109`, `SESSION-124`, `MAGIC-539`. **Amends.** None. Root: EN `rom.exe`; the RU
image has the same SHA-256.

## Subscript 0 of eight campaign maps, the `dice` cursor and the start file (EXP-0715)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-118 | In 30.alm (EN, RU) subscript 0 is action id 2, send message 4; with 10002 unresolved the Healer trigger sends message 16, runs id 13 on 10001, sends message 4 in place of id 14, then WIN (slot order Medium) | High / Medium | ● active (amended) | [EXP-0715](../experiments/EXP-0715-div-research-1/EXP-0715.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MISSION-119 | First instant in file order, built always only in 90.alm (message 1) and 130.alm (WIN); in 60 (op 16 unit 70), 81 (op 10), 120 (op 16 unit 150), 131 (group 4 move), 151 (group 1 stand ground) subscript 0 only if its record exists at binding | High / Medium | ● active (partially retracted) | [EXP-0715](../experiments/EXP-0715-div-research-1/EXP-0715.md) |
| MISSION-120 | No operand without a base register and no immediate in the census loads cursor slot 25 `dice`: the 28-slot registry `L01211..L22334` has no indexed or immediate reference, and slot 25 has only its store, its teardown and one compare | High / Medium | ● active | [EXP-0715](../experiments/EXP-0715-div-research-1/EXP-0715.md) |
| MISSION-121 | Neither shipped root holds a `.srv` or `.asl` file, so the line read that fills `frame+0x3b4` has no shipped file at a start without `-aslfile`; the field keeps its constructed value | Medium | ● active (amended) | [EXP-0715](../experiments/EXP-0715-div-research-1/EXP-0715.md) |

### MISSION-118

Table `evidence/subscripts.tsv` (generator `subscripts.py` over `tools/mis30 -mode dump`, both roots); trigger excerpt
`evidence/m30-healer.txt` (generator `healer.py` over the same dumps).

- Instants of 30.alm in file order: id 1 opcode `0x10002` (Drop Location, no subscript), then id 2 opcode 2 (send
  message 4, label "Message: Cemetery/Swamp"), id 3 opcode 2 (message 7). Opcode 2 carries no unit, group,
  structure or player parameter, so it is built whatever the roster (`TRIG-BIND-010`) and holds subscript 0
  (`TRIG-M100-096`).
- Trigger "Healer" (once) runs id 8 (message 16), id 13 (opcode 13 on 10001, item 6), id 14 (opcode 13 on 10002,
  item 6) and id 10 (opcode 4, WIN). The 3 dump lines naming 10002 per root are node id 14, its parameter line and
  its use in this trigger.
- With 10002 unresolved, id 14 is unbuilt (`TRIG-HEROFAIL-078`) and its slot runs subscript 0: message 4 is sent
  again; the WIN node is built and runs.

**Confidence.** High for the instants (`subscripts.tsv`) and the Healer trigger (`m30-healer.txt`), identical in EN
and RU. Medium for the run order: subscript order
equal to file order is Medium (`TRIG-BINDORDER-101`), and the slot order within a trigger is the file's.

**Amended.** `TRIG-228` reads the binder's slot loop and the runner: the slots of a trigger run in file order (High).
That subscript 0 is the first node of the file stays Medium.
EXP-0810. What is seen: the text of message 16 (`text/battle/m30/event16.txt`, EN 1259 and RU 1117 bytes). Message 4 (`event04.txt`) does not appear after it: its request comes while the panel of 16 is open and the arm drops it (`L27920`). The win arm has no such test and opens its page over the panel. High for the arms, Medium in play.

### MISSION-119

Table `evidence/subscripts.tsv`; same generator.

- First instant below opcode `0x10002` in file order, then the next: 60.alm id 2 opcode 16 Unit 70 ("Phase out unit
  ogr70"), then id 3 message 1; 81.alm id 2 opcode 10 (First player 2, Second player 1, Diplomacy 0), then id 3
  opcode 10 (1, 2, 0); 90.alm id 2 message 1, then id 3 group command 14 on group 45; 120.alm id 2 opcode 16 Unit 150,
  then id 3 opcode 16 Unit 151; 130.alm id 8 opcode 4 (WIN, label "Force Mission Complete state"), then id 31
  message 1; 131.alm id 2 group command 4 to (14,15) on group 4, then id 3 message 2; 151.alm id 2 group command 3 on
  group 1, then id 3 group command 3 on group 5. EN and RU agree row for row.
- Subscript 0 is the first of these that is built (`TRIG-M100-096`). Message and WIN nodes are always built; a node
  naming unit 70, unit 150, groups 4 or 1, or players 1 and 2 is built when that record exists at binding.
- In 130.alm a trigger slot naming an unbuilt node runs the WIN node, which forces the mission-complete state
  (composed from `subscripts.tsv` and `TRIG-M100-096`; Medium, the slot order rule).

**Confidence.** High for the file content. Medium for subscript order equal to file order (`TRIG-BINDORDER-101`) and
for which first node is built at a later binding (`SAV-1705`).

**Unknown.** Which slots of these maps name a node that a shipped roster leaves unbuilt. Settle with original runs of
151.alm and 130.alm without the named roles, logging the binder's unresolved text and the actions run.

**Amended.** `TRIG-217` (`claims/retracted.md`): the 81.alm node names its players as plain integers (parameter type 1), so
it needs no player record. The unit and group conditions of the other maps stand.

### MISSION-120

Census `evidence/nav/p1/q12-cursor-registry.txt` (memory operands with no base register, index allowed, and
immediates in `L22335..L22336`, one linear decode of `.text`); window `evidence/nav/p3/q12-dice-store.txt`.

- Slot 0 is `L01211` and slot 25 `L06731`. The census has no indexed operand on the registry and no immediate
  inside it; the indexed operand `[ecx*4 + L07204]` (`L12615`) and the immediate `L22337` (`L22338`) lie past
  slot 27.
- `L06731` has three operands: the store `L06732`, the teardown load `L06733` and the compare at `L06734`
  (`MISSION-066`). The constructed cursor at the store goes only to `L06731` and a stack slot
  (`L22339..L06732`).

**Confidence.** High for the census over its population. Medium for global absence: operands with a base register
were not in the census, the stack slot written at `L06732` was not followed, and the constructor `R0330` was not
read.

**Unknown.** Whether `R0330` registers the object elsewhere. Settle with a read of `R0330`.

### MISSION-121

Search: every file under both shipped roots, recursively, for the extensions `.srv` and `.asl`: 0 files
(`evidence/q1-start-files.txt`); census `evidence/nav/p1/q1-defaultsrv.txt` (the text `default.srv` once, at
`L20472` in `.data`).

- The field has no direct store; its one filler is the line read in `R0816` (`SESSION-121`), which pushes
  `-aslfile` and `default.srv`.
- With no such file in either root, a start from the install without arguments gives that read no shipped file, and
  the `0x45c` arm finds the constructed value (`MISSION-069`).

**Confidence.** Medium: the file search is complete for the files on disk of the two roots (EN 139, RU 42). Archive
members were not searched for these extensions; the read's directory and name resolution (`default.srv`), the guard
branches of `R0816` and the behaviour of its read on a missing file were not read.

**Unknown.** Whether any shipped campaign map file is missing. `ALM-LOC-007` counts 28 campaign maps in the archive;
the campaign's own list of map names was not compared with them here.
**Amended.** By `MENU-283`: the read runs only when the command line holds `-aslfile`; `default.srv` goes to the object at `L23052`, not to `frame+0x3b4`.

## World steps, selection, the hall file, ambient calls, seating, payment and the pane (EXP-0729)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-168 | Of six world-step sites with no client pump beside them, three pump in their own wait loop, two return to the idle pass, which pumps except on its paused route (mode 2, state 0x4008), and one is the server mode, which has none. | High / Medium | ✔ promoted | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |
| MISSION-169 | A mission LOAD selects from the save: each 16-bit id of `Objects/Selection` found in the map view's drawable table gets slot `+0x14`(1), a missing id is skipped, and the selection summary is rebuilt once at the end. | High / Medium | ✔ promoted (amended) | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |
| MISSION-170 | `famehall.dat` is written in one place, first in the main frame's `WM_DESTROY` handler. The main menu's Quit and the frame's close lead to it (Medium); closing the hall, Esc on it and a new game do not. | High / Medium | ✔ promoted | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |
| MISSION-171 | The mission's bird and crow calls are drawn by `R0484` in the map view's frame routine `R0379`, which paint arm 0x402 runs and step arm 0x401 does not call directly, with the shared CRT `rand`; message 0x484 forces one more pass. | High / Medium | ✔ promoted | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |
| MISSION-172 | A seating candidate is clamped, not skipped, and as a byte: below 8 it becomes 8, but a value below 0 wraps to a high byte and becomes the far edge, size - 9. The footprint must then be clear in two bit planes. | High / Medium | ✔ promoted | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |
| MISSION-173 | No shipped campaign map declares more than one participant: all 28 type-0 capacity words are 1, RU and EN alike. Nine missions carry a nonzero `Payment`, so the refusal of `MISSION-103` never meets shipped campaign data. | High | ✔ promoted | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |
| MISSION-174 | The character pane paints when `campaign+0x3dc` has a bit of 0x627; its hit test has no such gate and asks 1, 3, 0x600 and 0x226 per rectangle. With mission and shop both open (3) two corner buttons answer though not drawn. | High / Medium | ✔ promoted (amended) | [EXP-0729](../experiments/EXP-0729-rom1-campaign-1/EXP-0729.md) |

### MISSION-168

Windows `evidence/nav/r1-rom1/q2-step-*.txt`, `evidence/nav/r2-rom1/q6-idle.txt`, `evidence/nav/r4-rom1/q6-frame.txt`,
`evidence/nav/r3-rom1/q2-missionend.txt`,
`evidence/nav/r9-rom1/q2-idlewhole.txt`, `q6-gate280.txt`. The sites are those of `FAME-028`; `R0509` is the pump and `L06753` the
receive count.

| Step call | Where | What drains the packets |
|---|---|---|
| `L03772` | connect | loop until a packet waits, 15,000 ms limit; pump at `L03783` |
| `L03778` | character hand-over wait | the same loop, 15,000 ms; pump at `L03787` |
| `L03780` | mission start | loop, 60,000 ms; pump at `L03785` |
| `L03779` | step loop `R0455`, mode 3 only (`L09410`) | nothing; the idle pass skips every client route |
| `L03775` | message 0x41d, after request 0x3f | returns; the next idle pass |
| `L03777` | LOAD of a town save, after request 0x3f | posts 0x42e and returns; the next idle pass |

- Idle pass `R0560`. With bit 0 of `campaign+0x3dc` clear it steps the world and pumps with argument 0 (`L03774`,
  `L02962`). With the bit set and
  `+0x6b8` nonzero, mode 2 with a bit of 0x4008 takes no route: no step and no pump until the bit clears
  (`L03332..L03334`, `SESS-IDLE-019`). Otherwise it takes `R0260`, `R0454` (a pump only when a step is due,
  `L02625`) or `R0640` (only when a packet waits, `L22657`), and these pump (`L03063`, `L02960`, `L03784`).
- The three pumps of the table, `L03063`, `L02960` and `L03784` pass 0x64, so one call ends at a packet with that code; the idle call with
  argument 0 ends on an empty queue.
- None of these windows empties the queue without the pump; a packet waits until one of the calls above (Medium).

**Confidence.** High for the control flow of each site and of the idle pass. Medium that nothing between the return and
the next idle pass empties the queue: the message handlers in between were not enumerated.

**Unknown.** The order in which one step's packets arrive, and how many stage 5 actors stay on the actor list
(`FAME-028`). Run: the EN original, finish a mission with fresh corpses; log each packet code at the pump and the actor
list of `[L00240]` once per step.

**Extends.** `FAME-028`, `SESS-IDLE-019`.

### MISSION-169

Windows `evidence/nav/r6-rom1/q4-gate.txt`, `evidence/nav/r3-rom1/q4-resume.txt`; census `evidence/nav/r3-rom1/q4-callers.txt`,
`q4-selection-refs.txt`.

- Gate. `R0099` reads the save's named records only when `campaign+0x6bc` is 2 and its argument is nonzero
  (`L13472..L13473`). The LOAD driver passes 1 (`L22658`, `L06711`).
- Selection. The word list `Objects`/`Selection` is read at `L09126`. For each id the loop searches the table at map view
  `+0x9b8` by id (`L22659..L22660`). A hit calls slot `+0x14` of the drawable with 1 (`L22661..L22662`); a miss goes
  to the next id. The loop has no type, owner or health test.
- Groups. The lists `Group0` to `Group9` follow from `L19511`.
- Summary. One call of `R0082` at `L22663` rebuilds the view's selection fields after the records.
- The save's records replace nothing by themselves: this block does not clear a selection first. Whether the old table is emptied
  first was not read; `MISSION-LOAD-060` gives only the teardown's conditions.
- A LOAD of a town save selects from the same list in `R0098` (`SAV-1360`; only the reference `L16806` was found
  here).

**Confidence.** High for the gate, the loop, the skip and the call order. Medium for slot `+0x14` being the
select routine of every drawable class. Unknown whether an earlier selection survives.

**Unknown.** Whether the drawable table is empty before the resumed session fills it: log its count at `R0099` on a
LOAD from a mission with a selection. The other parts of question 4 are listed in `EXP-0729.md`. A windowed or scaled frame needs a run of the EN original with `-window`, a
frame capture and the client rectangle.

**Extends.** `SAV-1360`.

**Amended.** The slot and the earlier selection are read in `SAV-1822`: the slot sets `+7c`, and the LOAD arm empties the drawable table first when the screen mask is 0 or 1.

### MISSION-170

Windows `evidence/nav/r2-rom1/q5-ondestroy.txt`, `evidence/nav/r3-rom1/q5-onclose.txt`, `q5-baseclose.txt`,
`evidence/nav/r4-rom1/q5-destroywin.txt`, `q5-quitpost.txt`, `q5-pqm.txt`,
`evidence/nav/r9-rom1/q5-hallread.txt`, `q5-baseclose.txt`; census `evidence/nav/r3-rom1/q5-famehall-refs.txt`;
table `evidence/data/msgmap.tsv` (`tables.py`).

- Two instructions name the file: `L22664` in the start-up routine, which reads it (`FAME-SEED-015`), and `L22665` in
  `R0805`. The writer `R0801` has one call, `L22666`.
- `R0805` is the `WM_DESTROY` entry of the main frame's message map at `L22667`. The table it writes is the frame's own
  object `campaign+0x548`. The hall screen is a control inside that frame and has no part in the write.
- Close. The frame's `WM_CLOSE` entry is `R1322`: it tears the session down, clears `campaign+0x3dc` and calls
  `L22668`, whose last arm ends in slot `+0x60` (`L22669`), read as the frame's destroy call. The routine has six exits
  before it (`L22670`, `L22671`, `L22672`, `L22673`, `L22674`, `L22675`), and the slot was not resolved in the
  frame's table.

| Exit | Written | Why |
|---|---|---|
| Quit in the main menu | yes (Medium) | hotspot 7 posts message 0x10, `WM_CLOSE` (`L22676`, `L14390`) |
| close box of the frame | yes (Medium) | system close, then `WM_CLOSE` |
| Ok on the hall | no | ends the screen only (`FAME-031`) |
| Esc on the hall | no | the hall ignores it (`FAME-031`, Medium there) |
| new game | no | the frame stays; the table stays in memory (Medium: message 0x425 not read) |
| process kill | no | no window message is sent (Medium: system behaviour) |

- A score entered into the table is therefore lost when the process ends without the frame's `WM_DESTROY`.
- The write is the first act of the handler, and only if the file opens (`L22677`).

**Confidence.** High for the one writer, the handler, the `WM_CLOSE` entry and the Quit post. Medium for the way from
`WM_CLOSE` to `WM_DESTROY` and for the rows so marked.

**Unknown.** The quit routine `L06752` (four calls in `L22678`) posts a quit message without `WM_CLOSE`; whether the
frame is still destroyed on that way out was not read. Whether the fault seen after Quit under a debugger
(`MENU-ROUTE-166`) comes before the write: `R1322` tears the session down first. Run: the EN original on a disposable
install copy, a changed table, then Quit; compare the file time.

**Extends.** `FAME-WRITE-007`, `FAME-SEED-015`, `FAME-031`.

### MISSION-171

Windows `evidence/nav/r1-rom1/q6-R0333.txt`, `q6-R0374.txt`, `evidence/nav/r2-rom1/q6-idle.txt`, `evidence/nav/r4-rom1/q6-frame.txt`,
`q6-push484.txt`; census `evidence/nav/r1-rom1/q6-callers.txt`, `evidence/nav/r2-rom1/q6-msg484.txt`, `evidence/nav/r9-rom1/q6-framecallers.txt`,
`q6-ownpaint.txt`, `q6-gate280.txt`; table
`evidence/data/viewarms.tsv` (`tables.py`).

- The map view's message routine `R0333` sends 0x401 to `L01233`, 0x402 to `L01234` and 0x484 to `L01240`.
- Arm 0x402 calls the frame routine `R0379` (`L20558`). The frame routine is also called from the view's own-paint
  slot `+0x2c` (`L13751`, `L20557`, table word `L21727`; `R0333` stands at `L01628`, slot `+0x48`; its callers were not read). It calls the sound owner at `L20544` when `campaign+0x3dc`
  is 1. Arm 0x484 stores -1 in the cached view position `+0x3f6c` and `+0x3f70` and calls the owner at `L20545`. These are
  the owner's only two direct calls; arm 0x401 has none.
- The game loop `R0454` sends 0x401 once after each world step and 0x402 once after the loop (`L02628`, `L21675`).
  The draws therefore follow painted frames, not simulation steps: several steps can pass between two of them. The route `R0260` sends one 0x401 and, when
  `campaign+0xbc` is nonzero, one 0x402 per step (`L09415`, `L13537`).
- Inside the owner the draws are `VIDEO-105`'s: which of the counted birds and crows, which bird sample, then the delay
  of 10,000 ms plus half a `rand`. All three are raw `rand()` with an inline division, not the range wrapper, and happen
  only when a bird or crow is counted and the deadline or the view position asks for a pass.
- `R0179` is the CRT `rand` that the simulation also calls, and both run in the frame's own message and idle routines,
  so the calls take values from the stream the mission's other draws use (`SESS-083`).
- The one push of 0x484 is `L22679` in the sound options routine `L03131`, in the arm that converts a volume.

**Confidence.** High for the arms, the two callers, the draw form and the order of 0x401 and 0x402. Medium that no paint through
slot `+0x2c` runs inside the step arm. Medium for the shared stream, which adds the thread of the simulation from `SESS-083`.

**Unknown.** The exact number of draws between two simulation draws in play, which depends on the frame rate. Run: the EN
original with a log of every `rand` call and its caller over 60 seconds near counted birds.

**Amends.** `VIDEO-105`: the call `L20545` lies in `R0333`, not in `R0374`.

### MISSION-172

Windows `evidence/nav/r1-rom1/q7-seat.txt`, `evidence/nav/r7-rom1/q7-clamp.txt`, `q7-test.txt`.

- Draw. `R1145(x, y, r)` with `r` a byte: up to `r*r/2 + 2` random cells (`L21181..L21182`, `L22680`, `L06650`).
  Each draws y first and x second: `y - r/2 + draw(r)`, `x - r/2 + draw(r)` (`L22681`, `L22682`). Radius 0 tests the drop
  cell itself. If none is free it scans the square of `r/2` around the cell, x outer, y inner.
- Edge. `R0290` compares unsigned bytes. A byte below 8 becomes 8 (`L22683..L00970`); a byte above `size - 9` becomes
  `size - 9` (`L22684..L22685`); y is treated alike. The caller passes the signed sum, so a sum of -1 arrives as 255
  and lands on the far edge. The routine returns whether it clamped; no caller here tests that.
- The wrap needs `r/2` above the drop coordinate. From a drop at 8 or more that is `r` of 18 or more, a party of about
  196 units (`PARTY-056`), so a campaign party does not reach it from such a drop (Medium).
- Admission. `R1287` tests every cell of the unit's n by n footprint in both planes against the mover byte `+5`
  (`SESSION-124`). No owner, height or path test follows. A free candidate is occupied by `R0050` (`L06653`).
- Seed (cited, Medium for the order). The last seed before these draws is `srand(time(0))` at `L00376` during the map
  load (`SESSION-124`, `SESS-083`).

**Confidence.** High for the draw order, the counts, the byte clamp and the test. Medium for the reach of the wrap in play.

**Amends.** `SESSION-124`: a candidate below 0 goes to the far edge, not to the nearest allowed cell.

**Extends.** `MISSION-SCATTER-053`, `MISSION-SEAT-012`.

### MISSION-173

Table `evidence/data/campaignbind-ru.tsv` (`tools/campaignbind`; the EN table is byte-identical). Population: every `.alm` of
`scenario.res`, 28 maps per root, and every `Mission<n>` section of `scenario.reg`.

- The word is type-0 payload `+0x70`, the operand of the loader's test `> 1` (`ALM-MODE-070`, `L02087`).
- Missions with a payment: 30 (1000), 31 (700), 51 (3000), 61 (5000), 90 (70000), 91 (40000), 100 (120000), 121 (350000)
  and 131 (700000). Each has its map in the archive.
- The arm of `MISSION-103` refuses the payment when that test is true. With the word 1 it is false on every one of the nine.

**Confidence.** High: complete files on both roots, one 32-bit word and one registry integer per mission.

**Extends.** `MISSION-103`, `ALM-MODE-070`.

### MISSION-174

Windows `evidence/nav/r2-rom1/q11-paint.txt`, `q11-hit.txt`, `q11-pick.txt`, `evidence/nav/r4-rom1/q11-hittail.txt`; census
`evidence/nav/r1-rom1/q11-3dc.txt`. Paint is `R0389`; the release of the left button is `R0332`, the pane's real hit test.
`R1205` is its message routine (`TOWN-351`). Rectangle letters are `TOWN-346`'s.

| Part | Drawn when | Answers when |
|---|---|---|
| whole pane | any bit of 0x627 (`L03384`) | no gate, except a held item (below) |
| A, backpack | no bit of 0x226 and not 0x400 | bit 0 (`L22686`) |
| B, book | bit 0 or 1 | bit 0 or 1 (`L11977`) |
| C, switch | no bit of 0x600, and not the tall layout | the same (`L22687`, `L22688`) |
| D, E, party arrows | a bit of 0x226, except bit 9 in mode 2 | a bit of 0x226 (`L03383`) |
| F, menu | as A | bit 0 (`L11882`) |

Values, with the screens named by the routine that sets the bit (`TOWN-373`):

| Value | Screen | Drawn | Answers |
|---|---|---|---|
| 0x1 | mission | A B C F | A B C F |
| 0x3 | shop over a mission | B C D E | A B C D E F |
| 0x2 | shop from the town | B C D E | B C D E |
| 0x4, 0x20 | inn, school | C D E | C D E |
| 0x200 | unnamed, `R1321` | D E; none in mode 2 | D E |
| 0x400 | unnamed, `R1316` | background only | none |
| 0x8, 0x10, 0x40, 0x80, 0x100, 0x800 and up | panels, map, second inn, main menu and others | nothing | C only |

- The tall layout is value exactly 1 with more than one pane height left below the pane; then C is neither drawn nor live.
- A held item (`campaign+0x3cc`) of kind 1, 2 or 5 to 8 takes the release before the rectangles are tested
  (`L22689..L22690`).
- The right button posts 0x405 only at value exactly 1 (`L22691`); the message routine redraws on 0x402 at 1 or 3
  (`TOWN-351`).

**Confidence.** High for every gate expression. Medium for the screen names and for the rows other than 0x1, 0x2 and 0x3: the
pane is known as a child of the mission column and of the shop only (`TOWN-344`, `TOWN-353`), so the other rows state
what the gates would admit.

**Unknown.** Whether a click reaches the pane in those other states. Run: the EN original at 640x480, open the inn, the
school and the map from the town and click the rectangle of C.

**Extends.** `TOWN-351`, `TOWN-352`, `TOWN-354`, `TOWN-355`.

**Amended.** By `MENU-322`: in the value table 0x40 is the credits screen, not a second inn; 0x200 is the statistics page and 0x400 the character list. The gates stand.

## Travel, the hall's keys, the pack, Game Options, loss and decay (EXP-0740)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-180 | At a mission end with a queued request the road ends at the main mission's map object; slot `+0xc` (`R0678`) returns that number. The map opened on arrival is the selected mission's, `+0x118`, which differs after a side mission. | High | ✔ promoted | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md) |
| MISSION-181 | With the hall of fame open an Escape key-down posts nothing: the main frame's arm forwards it to the root, and neither the hall and its button nor the main menu, map view or right column acts on it (child list Medium). | High / Medium | ✔ promoted (partially retracted) | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md) |
| MISSION-182 | The pack and spellbook keep their open or closed state between missions: no mission start or end was found to change it (Medium). A fresh process has both closed, entering a shop or inn closes the book, a mission LOAD sets both. | High / Medium | ✔ promoted (amended) | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |
| MISSION-183 | The mission menu's Game Options button is built enabled in every phase; the arm it reaches asks only for state word 1, which the menu's own close restores. The 19 control rectangles read again equal `MENU-073` (Medium). | High / Medium | ✔ promoted | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md) |
| MISSION-184 | In mode 0 every teardown of an actor of type `0x21..0x3f` whose Player has `+0x28` = 0, companion or primary, sends the loss message with no latch test; the client's latch `frame+0x3c0` lets one failure panel open per mission. | High | ✔ promoted (amended) | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md), [EXP-0834](../experiments/EXP-0834-spell-after-order/EXP-0834.md) |
| MISSION-185 | The decay walk runs before the world step in the same stepper call, when the sub-tick counter modulo 16 is 12, so a body torn down in a call is first walked 1 to 16 calls later. The teardown itself runs the decay routine once. | High | ✔ promoted | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md) |
| MISSION-186 | A request below the main mission writes nothing and the party walks to the main object: from that object no arrival follows (Medium), after a side mission the side map opens again. A higher request becomes main and selected first. | High / Medium / Unknown | ✔ promoted (amended) | [EXP-0740](../experiments/EXP-0740-rom1-campaign-2/EXP-0740.md) |

### MISSION-180

Windows `evidence/nav/r1-rom1/q1-*.txt`, `evidence/nav/r9-rom1/q1-town-arm.txt`.

- Slot. The campaign record's vtable is `L10123`; its dword `+0xc` is `R0678`: `mov eax,[ecx+4]; ret`. The value is
  record `+0x04`, the current main mission. The table of the child record, `L07494`, has `L23098` there.
- Use at the mission end. The message `0x41d` arm `L17970` asks `R1411`. On 1 it calls the slot, turns the number `m`
  into an index with `R1324` (`MissionObjects`, key `Mission<m>`, less 1; default 1, so index 0), takes the MapPoint at
  view `+0xc4` by that index, stores its cell in view `+0x100/+0x104` and calls the mover `R1947` (`L19913`).
- The slot opens nothing. Its other use read is `L23099`, which adds 10 to it for the next main mission.
- Arrival. The world map paint `R1530` posts `0x467` with the MapPoint index of the end. The arm `L23100` sends index 0
  to the town (`R1320`, `TOWN-121`); any other index calls `R0099(0)`, which in phase 2 (`L03553`) formats `%d.alm`
  from campaign `+0x660` (`L03548`). That dword is record `+0x118`, the selected mission.
- The two numbers are equal after a main mission or a higher request. They differ after a side mission: the road ends at the main mission's object and the side mission's map opens
  (`MISSION-186`).

**Confidence.** High: the slot, its table, the arm to the mover call and the arrival arm to the file name are read as
instructions.

**Extends.** `SAV-1329` (its Medium on slot `+0xc`), `SAV-1094`, `SAV-891`, `TOWN-121`, `ANIM-133` (which reads the same
getter).

### MISSION-181

Windows `evidence/nav/r4-rom1/q3-*.txt`, `evidence/nav/r9-rom1/q3-hall-close.txt`.

- Frame. The key-down routine `R0231` has an Escape arm at `L03621`. State word `campaign+0x3dc` = 1 posts `0x416`; word
  0 with an empty `+0x3b4` posts `0x41f`; every other word goes to `L03620`, which calls the root's event slot `+0x48` with
  `0x100` and posts nothing.
- State. The hall is `+0x108`: `L06738` opens it on message 0x429 and sets bit `0x1000`; its close arm `L25281` posts 0x421. With
  that bit the word is neither 0 nor 1.
- Root children. `R1660` puts the map view and the right column in the root; the main menu opener `R0816` calls it and adds
  the main menu `+0xf8`. The hall is added last.
- What each does with the key. Hall: key slot `R0813` runs the base handler `R0717`, whose Escape entry is the default
  arm. The buttons of the hall and the main menu: `R0713` acts on Enter only. Main menu: the base handler again. Map view:
  `R0819` without word 1 returns through `L23103` with 0. Right column: a stub `R1248`; its pane `R1249` acts on
  Tab. The pack and the spellbook, if left in the map view, have the stub too.
- The character message that follows goes by `R0774` to the root as `0x102`; the hall's slot `L03832` returns 0 and the
  button compares the character with its own letter.

**Confidence.** High for the frame's arm, the hall's open and close arms and each listed handler. Medium for the list of root children,
which rests on the two routines read and not on a census of every add to the root.

**Extends.** `FAME-031` (its Medium on other root children), `FAME-032`.

**Amended.** By `MENU-624`: `L12044`, `+0x120`, bit `0x100` and message 0x427 belong to the page of picture logos. Naming them, and the arm `L23102`, as the hall of fame is retracted ([`retracted.md`](retracted.md)). The headline stands.

### MISSION-182

Windows `evidence/nav/r5-rom1/q5-*.txt`; call census `q5-calls.txt`.

- The two are children of the map view, pack `campaign+0xe8` and book `campaign+0xec`. The view is built once, in the frame
  constructor `R0315` (one caller, `L13470`); its constructor adds neither, so a new process starts with both closed.
- Pack. Add `R0382`: the toggle `L01632` (message `0x40e`) and the restore `L19507`. Remove `R0381`: `L01631` and
  `L19508`.
- Book. Add `R0383`: the toggle `L01635` (`0x40f`), `L20642` and the restore `L01648`. Remove `R0335`: the toggle
  `L01634`, `L20637`, `L20638`, `L20639`, the restore `L01649`, the shop entry `L20640`, the inn entry
  `L20641` and the shop exit `L09755`.
- Four of these belong to the view's mode word `+0x99c`: the mode setter `R0097` opens a closed book on entering mode 5 and
  closes it on leaving (`L20642`, `L20639`); `L20637` and `L20638` close it when mode 5 ends. They act on play.
- In a shop (bit value 2 of the state word) the book is a child of the shop object `campaign+0xf0`: the book routines
  test the bit (`R0317`, `R0335`), and the shop exit `L09755` removes it there (`TOWN-347`).
- The toggle messages `0x40e` and `0x40f` are pushed only by the map view's key routine `R0819` and the character pane's
  release `R0332` (`evidence/data/pushes.tsv`; the two other hits are allocation sizes).
- Mission start `R1149` and end `R1660` empty the root and the right column, not the map view. The view's child list is
  emptied only in the frame's `WM_DESTROY`.
- The restore calls are in `R0099` behind phase 2 and a nonzero argument, the LOAD gate of `MISSION-169`. A New Game and a
  walk from the town or the world map call it with 0 and skip them.
- So a New Game after an earlier session in the same process carries its state over as well.

**Confidence.** High for the routines, the direct call census and the push census. Medium that nothing else changes the state: a
call through a pointer or a message number built in a register would not show.

**Extends.** `MISSION-169`, `TOWN-347`.

**Amended.** EXP-0810. The state on the screen was seen in the run of `SESS-308` for missions 10 and 20: both stayed.

### MISSION-183

Windows `evidence/nav/r6-rom1/q6-*.txt`.

- Menu. It opens only at state word 1 (`L23104`). The builder `R0362` reads phase `campaign+0x6bc`. Button 1 (Save,
  `0x41a`) is disabled in phases 0 and 1. Button 2 (Load, `0x418`) is built only in phase 2 and disabled there when `R1169`
  returns 0; otherwise button 7 (Diplomacy, `0x43c`) stands in its place. Button 5 (Quest Objectives) is disabled outside phase 2,
  button 4 (Sound Options) when `R1170` returns 5. Button 3, which posts `0x41b`, is built with no phase test and no
  disable.
- Order. A pressed button first closes the menu (`0x445`); the close tail `L03359..L03360` clears bit 8 of the state word.
  Then `0x41b` is handled: its arm `L06414` returns unless the word is exactly 1. It tests no phase.
- So the dialog opens from the menu in phases 0, 1, 2 and 3 alike when the mission alone is on screen. Bit value 2 (shop) or
  any other bit left in the word refuses it.
- Difference by phase inside the dialog: only the speed slider, disabled in phases 0 and 1 (`MENU-147`).
- Frame. The arm's rectangle 560 by 480 snaps to 488 by 424, at (76,28) on a 640 by 480 screen (`MENU-077`). Every control
  rectangle of `MENU-073` was computed again from the builder `R1217`; all 19 agree. They are relative to the frame. OK is
  (69,368)-(209,392) and Cancel (278,368)-(418,392): on that screen (145,396)-(285,420) and (354,396)-(494,420).

**Confidence.** High for the menu's branches, the close order and the arm's one test. Medium for the rectangles as drawn: they
are constructor arguments, and the control constructors were not read for a later change.

**Unknown.** Whether a network session shows this menu with word 1 in phases 0 and 1. Run: a hosted two-player map of the EN
original, Escape, then Game Options on both sides.

**Extends.** `MENU-147` (its Unknown on phases 0 and 1), `MENU-073`, `MENU-077`, `MENU-ITEM-011`, `MENU-256`.

### MISSION-184

Windows `evidence/nav/r2-rom1/q7-*.txt`; the latch census is `q7-latch.txt` (5 accesses at that offset, one of another object).

- Threshold. The teardown runs from the actor's tick, after the countdown `+0x6c`, at health -10 or less (`L01925`, `L01924`).
  An actor at -9 to 0 sends nothing yet. An actor with domain `+0x4a` above 1 first gets health -1000.
- Teardown. The tail `L23096..L23097` of `R0208` tests mode 0, owner `Player+0x28` = 0 and the dying actor's type word in
  `0x21..0x3f`. It stores `Player+0x3c` = 2 and sends `0xb4` at `L23097`. It does not read `+0x3c` first and does not compare the
  actor with the primary `Player+0x34`: a second such teardown sends again, and a companion's teardown loses the mission.
- Who. A companion counts once he belongs to the Player (his type is in the range, `HERO-JOIN-120`). A hired unit's type is
  outside it.
- Reporter. `R0132` tests the one primary `Player+0x34` only, and does nothing in mode 0 once `+0x3c` is 2 or more.
- Client. Each `0xb4` posts `0x433` (`L06592`); its arm `L03537` stores `+0x414` and posts `0x431`. The arm `L12819`
  returns when `frame+0x3c0` is nonzero. Otherwise it sets it to 1, builds the panel (`L03302`, one caller), shows it and
  plays its sound.
- The latch is cleared at `L23105` (town entry `R0098`) and `L23106` (mission entry `R0099`).
- The panel sets bit value 8 of the state word, and the idle pass `R0560` does not step the world in phase 2
  (`campaign+0x6bc`) while it is set (`MENU-272`).

**Confidence.** High: every clause is read as instructions, and the latch's accesses are a full operand census of the offset.

**Extends.** `MISSION-098` (its Medium on the teardown site), `HERO-207` (which states the branch), `MISSION-DEFEAT-045`,
`HERO-JOIN-120`, `VIDEO-MUSIC-061`.

**Amended.** EXP-0834: a death by the own side's spell, or by one's own, is such a teardown. The teardown reads neither the noted attacker `+0x40` nor his player, so the loss is the same whoever killed him (High).

### MISSION-185

Windows `evidence/nav/r2-rom1/q9-*.txt`, `evidence/nav/r9-rom1/q9-*.txt`.

- Order in the stepper `R0147`. It reads the old counter `server+0x04`; at remainder 12 it calls `R0860` (`L04423`). Then it
  calls the sub-tick `R0193` (`L01863`), which increments the counter and runs the world step `R0427`.
- The walk `R0860` runs slot `+0x14` of each live actor and then the decay `R0867` for each member of the dead list.
- The teardown happens inside the world step, in the actor's own tick (`L01924`). In the same pass the step sees
  `+0x54` = 0x10, unlinks the actor from the world list (`L01926`) and appends it to the dead list (`L01927`).
- So a body torn down in the call with remainder 12 missed that walk and waits 16 calls; with remainder 11 it is walked in the
  next call.
- Before that, the teardown's tail calls `R0867` itself (`L04404`). The routine takes 1 health only when the full counter
  `server+0` is even; the stage tests run each time.
- The decay `R0867` has two callers, `L04404` and `L04405`. The walk has two, `L04423` and `L12768`.
- The second is the loop of `R0075`. A turn of it runs the walk once (`L12768`) and then 16 sub-ticks
  (`L23107..L23108`), so the same 1 to 16 counts there in sub-ticks.

**Confidence.** High: both orders and the list moves are read as instructions, and the callers are a direct call census.

**Extends.** `AI-1361` (dead-list membership after the pass), `AI-719`, `HERO-207`, `HERO-DECAY-069`.

### MISSION-186

Windows `evidence/nav/r1-rom1/q1-*.txt`; data `evidence/data/heroes-*.tsv`.

- Fork. `R1411`: request -1 completes the mission; any other value calls `R0755` and ignores its result.
- Equal to the main mission: selected becomes main. Below: `R0755` returns 0 and writes neither `+0x04` nor `+0x118`. Above: it
  calls the loader `R1297` and stores the number in both, whatever the loader answers.
- Position. The party starts at its present cell and goes to the main mission's object (`MISSION-180`).
  - After the main mission it stands there already (`SAV-1331`; at an arrival the paint stores it, `L13718`). The mover
    `R1947` builds a route between equal ends only for the city; for another object it stores no target index. No arrival
    message follows and the party stays, which would explain the owner run of `SAV-1094` (Medium).
  - After a side mission `+0x118` still names it. The party walks to the main object and the side mission's map opens.
  - An equal request behaves the same way, except that after a side mission the main mission's map opens.
- Higher values. The loader refuses a number above `ScenarioMissionCount` * 10, 150 in both roots. A number with no
  `MissionObjects` key resolves to index 0: the party goes to the city and the arrival opens the town. All 24 campaign sections
  have a key; four keys (81, 101, 141, 151) have no section of their own name.
- The side arm: with request -1 a selected number that is no multiple of 10 leaves the child table (`L23109`) and
  `R0755(-1)` selects the main mission.

**Confidence.** High for the stores, the refusal and the city default. Medium for no arrival at equal ends: the
target index is then an uninitialised local, and a leftover that is a valid index would give a route.

**Unknown.** That leftover value, and what the record holds after a refused or missing section. Run: the EN original, a mission 10
save with `AutoGetMission` 0, 25 and 35 in turn; finish the mission and read the party's cell, `+0x118` and the map opened.

**Extends.** `SAV-1329`, `SAV-1094`, `SAV-1331`, `SAV-891`, `TOWN-119`, `REG-SCN-059`, `REG-SCN-065`.

**Amended.** `MISSION-240`: that no arrival follows from the main object is High: the counter the arrival needs stays 0 whatever the leftover word is (writers of `+0x128` as swept in `TOWN-530`). No scroll is shown and no input moves on. The leftover is 0, so a road may be drawn (Medium).

## The key reader of a mission `.ini` (EXP-0770)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-222 | In a ROM1 mission `.ini` a key matches any line that begins with it, in exact case, and the first such line wins. A missing key, or a line with no "=", gives empty text, which as a number is 0; a word where a number is expected is 0 too. | High / Medium | ✔ promoted | [EXP-0770](../experiments/EXP-0770-start-files/) |

### MISSION-222

Windows `evidence/nav/r16-rom1/q13-*.txt`, `r17-rom1/q13-*.txt`, `r18-rom1/q13-*.txt`.

- Search. `L24599` and `R0168` take the first line of the section in which the key is found at place 0. `Groups2=3` above `Groups=1` therefore answers for `Groups`. A space before the key hides the line.
- Value. `L24600` takes what follows the first "=" and removes spaces before it. Spaces after it stay, so "Yes " is not "Yes".
- Numbers. `L24601` uses `atoi`.
- Keys read by `R0429`. `HumanFriend` must be exactly "Yes". An empty or missing `Groups` loads the section itself as one group; `Groups=abc` or `Groups=0` loads none.
- Sections. A line starting with `[` opens one. The name is the line without its first and last character, so a space after `]` spoils it. A second section of the same name replaces the first. Section names are compared exactly.
- Lines. Under 2 characters, or starting with `;` after the first section, are skipped. Everything before the first `[` is ignored.
- An absent file, or one without a section, changes nothing; the result is not read (`L24602`).

**Confidence.** High for the keys and the values: whole bodies, and the constants for the empty results have no other reference in the image. Medium that section names are compared exactly: the library's map
(`L24603`) was not read to its comparison.

**Extends.** `TRIG-INI-012`.

## A hard-coded mission controller with no call found (EXP-0771)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-226 | ROM1 `L24604` files Groups by number (the last one wins, 0 is left out) and picks four human-owned actors. Its one direct call is in `L00518`, a fixed controller for session word `+0x80` 5 and 6, and no call of that was found (Medium). | High / Medium | ● active | [EXP-0771](../experiments/EXP-0771-mission-screen/) |

### MISSION-226

Windows `evidence/nav/q8-*.txt`; field census `q8-disp.txt`; jump tables `q8-tables.txt`.

- Reach. The one direct call of `L24604` is `L24605`, inside `L00518`. `L00518` has no direct call and its address stands in no dword of the image. So no path from map
  load, LOAD or play to either was found (Medium).
- The indexed object is a Group: the lists `+0x24` of the Players at `+0xbd1c`. The index is the word `[Group+0x3c]+0x3c`. The array `+0xbd0c` holds one Group per index. Two Groups
  of one index: the later one in list order stays. A Group of index 0 is not stored.
- Four pointers, over actors whose owner has `+0x28` = 0 (a human, `AI-633`):

| Field | Actor | Several |
|---|---|---|
| `+0xbd24` | `+0x140` is not 0 (a spell book, `UNIT-SPELL-007`) | the last |
| `+0xbd28` | equal to its owner's `+0x34` | one per owner, the last |
| `+0xbd2c` | extent (slot `+0x1c`) above 1 | the first |
| `+0xbd30` | extent above 1, after the first | the last |

- With no such actor a pointer keeps its earlier value; the constructor `R1289` sets 0. The field census (`q8-disp.txt`) found no read of the four fields outside `L00518`,
  `L24604` and the constructors.
- What the controller would do. It runs only when `[L00285]+0x11c` is 0 and `[L00285]+0x80` is 5 or 6. A step counter at `+0xbcb0` walks a table of 10 entries (`L00520`) or its
  second table (`L15053`). A step waits until fixed Groups are empty and sends a fixed line of text. It raises the lose counter `+0xb3b4` when the actor of `+0xbd24` or `+0xbd28` is
  dying (`+0x54` = 0x10) and the win counter `+0xb3ac` at the end.

**Confidence.** High for the two bodies and the field census. Medium for "nothing calls": direct calls and whole dwords were searched, a computed address was not excluded. Medium that
`+0x80` is the mission's number: its writers were not read here.

**Unknown.** Nothing the question asks.

**Extends.** `AI-ORDER-031`, `AI-1363`, `MISSION-LATCH-014`, `SAV-658`.

## A stale automatic mission; a script message over a Shop page (EXP-0778)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-240 | ROM1: with an automatic mission at or below the won main one the world map opens and nothing moves on: no scroll or arrival; Esc, Return and clicks do nothing. A road may be drawn (Medium; none seen in two runs). | High / Medium / Unknown | ● active (branch candidate, amended) | [EXP-0778](../experiments/EXP-0778-last-reads-1/), [EXP-0774](../experiments/EXP-0774-rom1-runs-5/EXP-0774.md) |
| MISSION-241 | ROM1: in the campaign no Shop or Inn page opens over a mission. On a network map only the Shop opens; a script message is drawn above it, is not queued, is dropped while a panel is up, and the steps go on. | High / Medium | ● active (amended, branch candidate) | [EXP-0778](../experiments/EXP-0778-last-reads-1/) |

### MISSION-240

Windows `q8-*` of `evidence/windows.tsv`; `evidence/census/globalmap.tsv`.

- **The arm.** The mission end (`L17970..L24829`) opens the world map, bit 4 of the screen word, and asks `R1411`. A request at or below the main mission writes nothing new (`MISSION-186`), and the answer 1 skips the completion and
  the city. The party's target becomes the main mission's map object, where it already stands.
- **No scroll.** The entry `R1409` makes scroll entries only when the party stands on map point 0, the city. Here the list stays empty, although the main mission is latched again.
- **No arrival.** The paint raises the counter `+0x128` only when the target differs from the present place or that place is the city (`L24830..L13735`). The entry has set the counter to 0, so it stays 0, and the arrival needs a
  value above the frame count of the cross plus 1 (`L21998`). No message 0x467 is posted, and neither a mission nor the town opens.
- **Input.** Esc, Return and the arrows go to the helper `R1948`, and a click ends there too, because the hit test finds no entry. With progress 0 the helper does nothing. With a road it sets the counter to the frame count plus 1, which is still not
  above it. F1 to F3 and Pause test the screen word and do nothing. No key or click read moves the campaign on.
- **The road.** With equal ends the builder `R1947` leaves the target node unset: it takes a word of the stack that the registry object of the call before (`R1324`) filled with the file's dword at offset 0x14
  (`R1389`). In `GlobalMap.reg` of both roots that is 0, a valid node of the 81. So a road from the party's place to node 0 may be drawn (Medium). The arrival fails all the same.

The only way out found is to end the program and LOAD an earlier file. The owner's run of `SAV-1094`, a world map with nothing further, agrees.

**Confidence.** High for the empty list, the failed arrival and the helper. Medium for the road: it follows a stack word through two routines without a run.

**Unknown.** What closing the window does, and F1 to F3 in this state. Why no road was seen, against the stack-word reading above.

**Amends.** `MISSION-186`: "no arrival follows" is High and does not depend on the leftover word. **Extends.** `SAV-1094`, `SAV-1329`, `TOWN-788`, `MENU-473`, `MOVE-319`.

**Amended.** EXP-0774. Seen in play (EN, launches 2 and 5): mission 10 won with the request word written to 10 and, in the other launch, to 1. Both times the world map opened after
Continue, with the party's mark at the lower right, no scroll and no road. `R0755` was called once with the written value; request, mission and main words stayed 10 or 1, 10, 10.
In the case of 10 the map stood 60 s more under clicks on the mark and on the town, a right click, Space, Return and Escape. In the case of 1 it was watched for 20 s with one Escape.
With the loaded value 20 the same save opened mission 20. So no road was drawn in these two runs.

### MISSION-241

Windows `q9-*` of `evidence/windows.tsv`.

- **Pages.** The Shop message 0x42a over a mission needs mode 0 or 1 (`L19842`), and the campaign has 2. The Inn (0x42b, `L12115`) and the school (0x42c) need a screen word of 0, which is the town. So the case exists for a Shop on a
  network map only.
- **Drawn above.** The client arm of message 0xb6 posts 0x433. Its arm (`L03537..L03545`) reads the text file `battle\m<mission>\event<number>` and hands the panel to `R0361`. That routine appends the panel after the page to the
  root's list, darkens the whole screen, page included, and paints the panel last. Later repaints go through the list in order.
- **Not queued.** With bit 3 of the screen word set, that is, with another panel open, the arm leaves at once and the message is lost (`L03312`). The Shop page sets bit 1, not bit 3, so it does not hold the message back.
- **Steps.** The idle routine tests a panel only in mode 2 (`L03332`). In modes 0 and 1 the steps go on behind the page and behind the panel.
- **Which text.** The arm does not test the mode. The mission number is that of the campaign record, which is 10 in a program that has played no other mission (`R0757`). So a map's message N shows mission 10's text N,
  or nothing when that file is missing.

A line of text of the map view, unlike the panel, lies below the page: the view is painted before it.

**Confidence.** High for the gates, the opening order and the idle test. Medium for later repaints, which rest on the order of the child list, The number 10 on a freshly started network map is High since EXP-0827 (see Amended).

**Unknown.** The picture. Run: a hosted map with a Shop and a script message; stand in the Shop when it comes.

**Extends.** `DLG-LIFE-005`, `DLG-MISSION-026`, `DLG-STOP-012`, `SESS-IDLE-019`, `SHOP-202`, `SHOP-203`, `MENU-322`, `MENU-239`.

**Amended.** EXP-0827: the number is 10 after every opening of the main menu, not only in a program that has played no other mission. The menu routine `R0816` calls the record reset `R0757` (`L03810`), which ends by advancing to mission 10 (`L28119..L09715`); the program start calls the same reset (`L09120`). So a network map opened from the menu after campaign play shows mission 10's text (High for the value on a map started fresh). A load of a save reads the number back from the file (`DLG-MISSION-026`). The end of a network map does not advance it: the `0x41d` arm (`L17970`) reaches the advance only in mode 2 (`L28126`); a client posts `0x452`, a host or server `0x459`, so the next network map reads 10 too (Medium: the handlers of those two messages were not read).

## The statistics file (first game) (EXP-0781)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-244 | ROM1 `Stats.lst` is never written: no direct call and no byte offset of the image holds the writer's address (High; a computed call is Medium). It would list the session once the server's counter `+0x00` (`SESS-086`) reaches 1800. | High / Medium | ● active (branch candidate) | [EXP-0781](../experiments/EXP-0781-unread-client/) |

### MISSION-244

Windows `q6-*` of `evidence/windows.tsv`.

- **Reach.** `R2318` has no direct call or branch in the decoded code. No dword at any byte offset of any section equals its address. The same census finds the helpers of the routine only inside
  it. This closes the open end of `MISSION-100`.
- **Condition.** It returns while the server's counter `+0x00` is below 1800 (0x708); `MISSION-100` reads it as seconds (Medium).
- **Content it would have.** The file is opened for writing in the current folder. It holds the title "Session statistic.", the map name, the time, the number of players, the living monsters, a table of dead
  monsters by kind with a total, and for each player his kills and, with a hero, five lines: max HP, to Hit, AC, Kills, Rating.
- **Tables.** "Best Rating" sorts by the hero's dword `+0x1c`, printed as Rating, "Most Violent" by kills, "Most Expirienced" (spelled so) by the sum of the hero's six dwords from `+0x1cc`. Each goes from the greatest down, at
  most ten rows, and ends at the first zero. They are left out with fewer than two names collected.
- A player who bears the mark `+0x28` is not collected; records of one name are added together.

**Confidence.** High for the census and the body. Medium that no computed call reaches the writer.

**Unknown.** Nothing the question asks.

**Extends.** `MISSION-100`, `AI-1179`, `SESS-086`.

## Unread routines at L02478 to L15278 (EXP-0787)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-266 | ROM1: an outpost's stock has no upper limit. Entries are added at the end only, so none is ever empty in between, and nothing takes one out: each return of the group builds every entry again. | High / Medium | ● active (branch candidate) | [EXP-0787](../experiments/EXP-0787-unread-e/) |

### MISSION-266

Windows `q8-*` of `evidence/windows.tsv`; census `q8-callers`.

- **Entry.** Four words at Outpost `+0x6c`: type, two more words and a number of units. `L17038` adds one at the place equal to the present count; its five callers are the map loader's building routine, the script binder and the reader of the mission `.ini`.
- **Growth.** `L17269` grows the array to place + 1 (`L25282`), keeps the old entries and clears new ones (`L25283`). It tests no limit. `L17269` could leave empty entries behind a skipped place, but its one caller never skips.
- **Removal.** Only the destructor `L25284` frees the array. The fill `R0432` reads entries and changes none.
- **An empty entry** would do no harm: the fill makes as many units as the entry's number, here none.
- **Seats.** When no cell is found for a unit, the rest of that entry is left out and the next entry goes on.
- `L25285` is a class slot of the Outpost that returns 1.

**Confidence.** High for adding, growing and freeing. Medium that nothing else writes an entry: the callers of the address routine `L25286` were read, stores through a kept address were not searched.

**Unknown.** Nothing the question asks.

**Extends.** `MISSION-113`.

## Unread routines of the client and the network (EXP-0786)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-261 | ROM1: a new campaign begun in the same run of the program keeps the documents of the one before. Sub-missions, offers and map markers are emptied; the top ten stays. A LOAD replaces the documents with those of the file. | High / Medium | ● active (branch candidate) | [EXP-0786](../experiments/EXP-0786-unread-d/) |

### MISSION-261

Windows `q4-*`; censuses `q4-doc-size-callers`, `q4-doc-count`, `q4-doc-frame`.

| List of the campaign record | New campaign, `R0757` | LOAD, `R0434` |
|---|---|---|
| sub-missions, `+0x48` (`REG-SCN-065`) | emptied | from the file |
| six lists of mission and person numbers, `+0x98`, `+0xac`, `+0xc0`, `+0xd4`, `+0xe8`, `+0xfc` | emptied | from the file |
| map markers, `+0x158` | emptied | emptied, then from the file |
| documents, `+0x144`, count `+0x14c` | **not touched** | set to the file's count, each number and kind overwritten |
| top ten, `+0x130` | not touched | not touched |

- **Documents.** The uses of `+0x148` and `+0x14c` in the record's routines are the constructor, the two adders `R1403` and `R1404`, the save writer, the load and the readers of the documents page. None empties the list between two campaigns. Its size routine `L25287`
  is called by the destructor alone.
- **What the player sees.** Mission 10 adds texts 1 to 3; an entry already there is not added twice (`REG-SCN-097`). So after a first campaign that passed missions 50 and 60 the new one shows text 4 and picture 1 from its start, and a SAVE stores them.
- **Without a restart only.** The list is made empty when the program starts.

**Confidence.** High that the reset does not empty the list and that LOAD replaces it. Medium for the page the player sees: it follows from the readers and was not run.

**Unknown.** The run that settles it: EN original, load a town save after mission 60, open the documents page, leave to the main menu, begin a new campaign, open the page and count the documents (expected 5, not 3).

**Amends.** `REG-SCN-097`: the collection outlives a campaign. **Extends.** `SAV-CAMPAIGN-085`, `SAV-1159`, `SAV-1783`, `TOWN-MARKER-508`.

## Unread routines of windows, Shop, network and archives (EXP-0790)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-281 | ROM1 reads the lists of objects, structures and shots anew at each mission start and frees them at its end. The unit list (Medium) and the character table are read once per run. Unit pictures load when first drawn, go at the mission's end. | High / Medium | ● active (branch candidate) | [EXP-0790](../experiments/EXP-0790-unread-h/) |

### MISSION-281

Windows `q6-*`; callers `q6-loadby`.

| Data | Read | Freed |
|---|---|---|
| `graphics\units\units.reg` | `R0395` in the start step `R2048` | `R1367`, when the main window is destroyed (`R0805`) |
| the pictures of a unit class | `R1825`, called by the two drawing routines `R0552` and `R0553` | `L25288`, for every class, at the end of a mission |
| `graphics\objects\objects.reg` | `R1395` in the mission start `R0099` | `L25289` at the end of a mission |
| structures, projectiles | `R1400`, `R0606`, there too | `L25290`, `R1366`, there too |
| `scenario\npc.reg` | `R0499` at the program start; a later call returns when the table has entries | the exit slot `R2342` |

- The end of a mission is `R1302`. The messages 0x419 and 0x41e and the closing of the window reach it through `R1283`, the arms of 0x41d, 0x45c and 0x45d call it themselves.
- So a changed file of objects, structures or shots counts from the next mission or LOAD; a changed list of units or characters from the next start of the program.
- At the closing `R1322` also frees the object `L02998` (`L25291`) and leaves its address in place. Its one user `R0556` draws a flying spell with it, and the mission is over by then.
- **Second read.** The end of a mission leaves the lists of objects and structures empty, so the next read starts at 0. The unit loader does not empty its list: it appends (`L25292..L25293`). If the start step ran a second time in one run, the list would hold every class twice. Its two other callers are the messages 0x435 and 0x438 with 2; no sender was found for the first by a search of the file for the number, and the second belongs to the page of `MENU-624`.

**Confidence.** High for the routines and their callers. Medium for the unit list being read once: a message number that is worked out would not be found.

**Unknown.** Nothing the question asks.

**Extends.** `MISSION-068`, `MISSION-LOAD-060`.

## Unread routines at L06645 to L15278, and the rows of a mission text file (EXP-0791)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-286 | ROM1: a row of section `Outposts` in a mission's `<n>.ini` is `name;count;x;y;radius`: a text and four whole numbers. An absent number is 0, an empty one -1, a word 0. Every row makes one outpost, even with an unknown name. | High | ● active (branch candidate) | [EXP-0791](../experiments/EXP-0791-unread-i/) |
| MISSION-287 | ROM1: the rows of a group section in a mission's `<n>.ini` are `name;count;x;y;radius` too. An `x` of -1 (empty) takes the place of the first row whose `x` is not 0; an absent `x` is 0. An unknown name makes no unit; the next rows go on. | High | ● active (branch candidate) | [EXP-0791](../experiments/EXP-0791-unread-i/) |

### MISSION-286

Windows `q1-*` of `evidence/windows.tsv`; census `q1-callers`; text `q1-text`.

| Column | Type | Effect |
|---|---|---|
| 1 `name` | text up to the first `;`, spaces kept | row of the Units table, else of the Humans table; exact text, the last row of that name (`DAT-NAMEROW-036`) |
| 2 `count` | whole number, low word, signed | units of this kind built at each return; 0 or less builds none |
| 3 `x` | whole number, low byte | cell of the outpost, first axis |
| 4 `y` | whole number, low byte | cell of the outpost, second axis |
| 5 `radius` | whole number, low byte | how far from the cell the units may be set |

- **Reader.** `R0474`, called once, at the start of a mission from its map (`L19043`), when the server's word `+0x124` is 0. A LOAD takes the other branch and does not read the section. The section name is exactly `Outposts`.
- **Which lines are rows.** `R0475` leaves out only a line in which `=` stands before a `{`. Every other line of the section is a row, a `key=value` line without `{` too: in `Outposts` such a line is a row whose name is its
  text up to the first `;`, so it makes one outpost with nothing to build and the text "Invalid outpost production!" goes out.
- **Parser.** `R0688` puts a `;` at the end of the line, sets the array to four zeros (`L24857`) and takes the text up to each `;`. The first part is the name. Each of the next four goes through `L16857`: an empty part gives -1,
  any other the library's decimal reading (`L19726`), so a word gives 0. Parts after the fifth are dropped.
- **Missing.** Columns that are not there keep 0. A line without any `;` is a name with four zeros. Nothing is reported.
- **A final `;`.** A row that ends in `;` has one more part, an empty one: `name;2;10;20;` has radius -1, read as 255, not 0.
- **Effect of a missing or empty place.** No place is refused. An absent `x` or `y` is cell 0 and an empty one 255; the cells a unit may take are cut to 8 .. size - 9 (`MISSION-113`), so the units come at that edge of the map. An
  empty radius is 255.
- **Unknown name.** The text "Invalid outpost production!" goes out and the outpost is made with nothing to build.
- **Owner.** The Player named `Outposts`; when there is none it is made, with control word `+0x28` = 1, the computer.
- **First build.** The outpost gets a number of its own for its group (`+0x80`), no instant (`+0x8c` = -1) and the countdown 120. So the first units come at the 121st step of the outposts after the start, in a new group, and again
  after the last one is gone (`MISSION-113`). When a unit finds no cell, the rest of that row is not built this time.
- An absent section, or one without rows, does nothing.

**Confidence.** High: the reader, the parser, the array and the build are read to their ends, with the callers. Neither install holds such a file (`TRIG-INI-012`), so no row of the authors was seen.
**Extends.** `TRIG-INI-012`, `MISSION-113`, `MISSION-222`, `DAT-NAMEROW-036`.

### MISSION-287

Windows `q2-*` and the parser in `q1-line`, `q1-array`; censuses `q2-callers`, `q2-second-caller`.

- **Which sections.** `R1575` runs at the start of a mission from its map when the server's word `+0x11c` is 0, not at a LOAD. It reads `Players=` in section `Mission`, names split at `;`, and takes `Monsters` when the key is absent.
  Each named player that has a section is found or made (`R0429`). With `Groups=N` the groups stand in sections `<Player>.Group1` to `<Player>.GroupN`. Without it the player's own section is one group with number 0.
  The one other caller of `R1575`, `L25294`, has no direct call and no stored address.
- **Rows.** `R0062` uses the parser of `MISSION-286`: a name and four whole numbers; absent 0, empty -1, a word 0. A line in which `=` stands before a `{` is not a row. Every other line
  is, a key line such as `Patrol=...` or `StandGround=Yes` too: without `;` its name is the whole line and its numbers are 0, so it makes no unit. The keys are still read by their names (`MISSION-222`). A section that holds only
  key lines counts as having rows.

| Column | Effect |
|---|---|
| 1 `name` | a row of the Units table makes a unit; any other name goes to the maker of humans; exact text |
| 2 `count` | that many units, the whole number is used; 0 or less makes none |
| 3 `x`, 4 `y`, 5 `radius` | low bytes: the cell and how far from it a unit may be set |

- **Default place.** The first row gives its `x`, `y` and `radius` to the group as default. While the default `x` is 0 the next row gives it again. A row whose `x` is -1, empty or written so, takes all three from the default; the test looks
  at `x` alone. The values 0, 0 and 8 that stand there before are overwritten by the first row and are never used.
- **Consequences.** An empty `x` in the first row makes the default 255, the far edge. An absent `x` is 0 and is not the default: the units come at the near edge with that row's own radius, 0 when absent.
- **Unknown name.** The unit made from it has type word 0 and is deleted at once. The loop goes on with the same row and then with the next.
- **No free cell.** That unit is deleted and the next of the count is tried.
- **Each unit made** goes through `R1634`, joins the Player and the group. A unit with a book gets spell 13.
- **After the rows.** `Patrol=<section>` loads a path (`AI-PATROL-013`). Without it `StandGround=Yes` holds the group; any other text, or none, gives it a post where it stands. These orders are given when there are rows, even if no unit came out.
- A section without rows, or an absent one, leaves an empty group without orders.

**Confidence.** High: the reader is read to its end. Neither install holds such a file (`TRIG-INI-012`).
**Extends.** `MISSION-222`, `AI-PATROL-013`, `TRIG-INI-012`, `DAT-NAMEROW-036`.

## Unread routines of the town windows, the lists and the menu (EXP-0793)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-296 | ROM1: a side mission's record gives -1 as its number, and no caller that asks one was found (Medium). The seven places found ask the campaign record and get the main mission, also while a side mission is selected. | High / Medium | ● active (branch candidate) | [EXP-0793](../experiments/EXP-0793-unread-k/) |

### MISSION-296

Windows `q7-*`.

| Slot | Campaign record `L10123` | Side mission `L07494` | Base class `L14979` |
|---|---|---|---|
| `+0x4`, payment | `R1418` | `R1419` | `L25295`: the dword `+0xc` |
| `+0x8` | `L25296`: -1 | -1 | -1 |
| `+0xc`, number | `R0678`: main mission `+0x4` | `L23098`: slot `+0x8` of the campaign record, so -1 | not present |

- **Seven places** call slot `+0xc` on the campaign record:
  - `L02787`, the drawable's state-sync arm (`ANIM-133`);
  - `L25297`, the roster message 0x37;
  - `L25298`, the message with the hired men;
  - `L19908`, the road on the world map (`MISSION-180`);
  - `L23385`, a talk in the Inn when the listed mission is 0 (`TAVERN-113`);
  - `L23099`, the next main mission: the number plus 10;
  - `L25299`, the end of a mission.
- **Side missions are told apart otherwise.** `R1669` compares the selected mission `+0x118` with the main number. If they differ it searches the side missions by their own field `+0x4`. The payment routine `R1420` searches the same way and returns 0 for a number in neither.
- **Consequence.** The roster message and the hire message carry the main mission's number, not that of a selected side mission.

**Confidence.** High for the slots and the seven calls. Medium for "no caller" and for seven as the whole number: the places were found in the registry's listings by the record's address `campaign+0x548` and in the record's own routines, and `L02787` from `ANIM-133`; a call through a copied pointer elsewhere was not searched.

**Extends.** `MISSION-180`, `REG-SCN-067`, `TAVERN-113`, `ANIM-133`.

## Unread routines at L13259 to L15278 (EXP-0795)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-306 | ROM1 mission text file: one rule makes the rows of `Outposts`, `Items`, `Humans` and unit sections: a line is dropped only when `=` stands before `{`. `StandGround=Y` is a row too. In `Items` braces hold effects. Rows are freed after use. | High | ● active (branch candidate) | [EXP-0795](../experiments/EXP-0795-unread-m/) |
| MISSION-307 | ROM1 keeps no table of kills by kind for the unused statistics file: its writer would count the dead list at that moment. Each player's number of killed monsters is kept in play, goes into the save and is shown on the character page. | High | ● active (branch candidate, amended) | [EXP-0795](../experiments/EXP-0795-unread-m/), [EXP-0806](../experiments/EXP-0806-families-b/) |

### MISSION-306

Windows `q5-*` of `evidence/windows.tsv`; census `q5-callers`.

- **Rule.** `R0475` looks in each line for the first `=` and the first `{`. A line without `=` becomes a row. With `=`, it is passed over only when the place of `=` is not behind that of `{`. A missing `{` has the place -1, so a line with `=` and
  no `{` becomes a row too.
- **Which sections.** Four callers: `Outposts` (`R0474`), `Items` (`R0946`), a section of units (`R0062`) and `Humans` (`R0065`, which sets the party on the map).
- **`{` part.** The rule only lets such a line through: `R0475` cuts nothing off, so an effect with `=` inside the braces does not cost the row. In `Items` the item maker `R0947` splits the text at `{` and takes what follows as the item's effects, which hold `=` themselves. What the other readers do with a `{` in a name was not read.
- **Scope.** What a row of a particular section holds belongs to the card of that section; this card owns the line rule for all four callers, the effects in braces and the release of the rows.
- **Rows and memory.** A row is an object of 28 bytes (`L25300`), filled by `L25301`. Each caller deletes the row after it has used it, through slot `+4` (`L25302`, `L25303`), which ends the name and the list of numbers (`L25304`, `L25305`, `L25306`; `L25307` does
  nothing). `L25308` and `L25309` are the same for the base class and for rows with real numbers.

**Confidence.** High: the rule, the four callers and the ends were read whole.

**Unknown.** A `{` part outside `Items`.

**Extends.** `TRIG-INI-012`, `ITEM-SPAWN-013`, `DAT-NAMEROW-036`.

### MISSION-307

Windows `q12-*` of `evidence/windows.tsv`; census `q12-callers`.

- **By kind.** The writer `R2318` clears an array on its stack, walks the server's list `+0x0c`, the dead list (`AI-1658`), and adds 1 at the kind byte `+0x0c` of each unit. It prints the kinds 65 to 99 with a count above 0. A unit that has left the list is not
  counted.
- **By player.** For each player it takes the dword `+0x48`. `L25310` adds it to a row under his name. The array of rows stands in the server at `+0x30`; `L25311` adds a row, `L25312` gives the room and `L25313` clears it.
- **Never filled.** Only the writer adds rows, and nothing calls the writer (`MISSION-244`). The array is empty in every session; `L25314` and `L25315` end it with the server. `L25316`, the form for an archive, is a slot of the class and has no direct call.
- **What is kept.** `Player+0x48` grows by 1 with each monster killed (`AI-1658`). `R0415` writes it into the save and reads it back. The character page shows it as monsters killed (`MENU-555`). The Diary keeps the counts by kind that the
  player sees (`UNIT-147`).

**Confidence.** High: the writer's count, the users of the array and the two archive lines were read.

**Unknown.** Nothing the question asks.

**Extends.** `MISSION-244`, `AI-1658`, `UNIT-147`, `HERO-247`, `MENU-555`.

**Amended.** ROM1 RU and EN, High for the listed instructions. L25314 indexes through L27299 and frees each held row with flag 1. Its final 517050 frees the buffer after a four-byte walk. The file writer uses additional field and virtual call helpers.

| Entry | Operation (hex offsets) | Example reference (hex) |
|---|---|---|
| `L27300` | Call 517050 then 401960 on flag bit 0. | pointer L27301 |
| `L27302` | Return count +8 minus one. | call L27303 |
| `L27299` | Forward index to L27304. | call L27305 |
| `L27304` | Return address [+4] plus four times index. | call L27306 |
| `L27307` | Call L27308 then 572860 on bit 0. | call L27309 |
| `L27308` | Forward to R1687, the same helper used to end text holders. | call L27310 |
| `L27311` | Writer calls slot +30 with 0 and 2. | call L27312 |
| `L27313` | Return dword +8. | call L27314 |
| `L27315` | Return dword +4. | call L27316 |
| `L27317` | Forward to L27318. | call L27319 |
| `L27318` | Return dword +c. | call L27320 |

## Unread routines at L26095 to L26096 (EXP-0797)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-316 | ROM1 campaign lists: documents and map markers refuse a second entry with the same number. Side missions and the top ten do not. A doubled side mission shows one card: only its first copy is marked. A copied document keeps its text. | High | ● active (branch candidate) | [EXP-0797](../experiments/EXP-0797-unread-o/) |
| MISSION-317 | ROM1: the table of persons has 256 places, 0 to 255; a section `npc.reg` lacks is an empty place. Only the search for a unit in play tests for it. Dialog, portrait, map, hire and companion read on, through address 0. | High / Medium | ● active (branch candidate) | [EXP-0797](../experiments/EXP-0797-unread-o/) |

### MISSION-316

Windows `q7-*` of `evidence/windows.tsv` (plan r4).

| List of the campaign record | How an entry comes | The same entry again |
|---|---|---|
| documents, `+0x144` | `R1403` (text), `R1404` (picture) | refused when number and kind are equal; a text and a picture may share a number |
| map markers, `+0x158` | `R1325` | refused when the mission's number is equal |
| side missions, `+0x48` | `R1297`, at the opening of a main mission | added without a test |
| top ten, `+0x130` | `L03688` | put in its order by score; equal names and scores stand side by side |

- **Side missions twice.** Three keys of the main mission give their numbers. One number in two of the keys, or in the keys of two main missions one after the other, makes two entries: an entry lives until the second opening after its own (`REG-SCN-065`).
- **What the player sees.** `R1410` marks the first entry with the number and stops, and `R1416` with `R1408` give only marked entries. So the global map has one card. `R1414` takes the first entry out when the mission is finished; the second stays unmarked until its age ends it, or until a talk offers the mission again.
- **Copies.** `R2363` copies a document: the numbers and, by `R0906`, a share in its text. The text has a counter and goes only with its last holder, so the end of the first entry takes nothing from the copy. The picture of a document is not loaded before it is opened, and a new entry has none.
- **A side mission's copy** (`L26097`, `L26098`) has its own two lists of numbers.

Parts: `R2364`, `L26099`, `R2365`, `R2366` (a document); `L26100`, `L26101` (a side mission); `L26102` (pictures of the markers); `L26103`, `L26104`, `L26105`, `L26106`, `L26107` with their deleting forms `L26108`, `L26109`, `L26110`, `L26111`, `L26112` (the five lists); `L26113`,
`L26114`, `L26115`, `L26116` (single entries).

**Confidence.** High. The adders, the marking, the taking out and the copies were read.

**Unknown.** Nothing the question asks. Whether the shipped registry has a number twice is `REG-SCN-062`'s matter.

**Extends.** `REG-SCN-065`, `REG-SCN-097`, `MISSION-261`, `TOWN-041`, `FAME-INSERT-011`.

### MISSION-317

Windows `q11-*` of `evidence/windows.tsv` (plan r6); censuses `q11-callers`, `q11-table-uses`.

- **The table.** `R0499` looks for the sections `npc0` to `npc255` and stores a person, or 0 when the section has no `Flags`. It reads once in a run; a later call finds the table filled and returns. A section above 255 is never read.
- **The place.** `R2246` (through `R1285`) works out the address of a number and tests nothing. The other readers take the table's address themselves and test nothing either.

| Who asks | Number | An empty place |
|---|---|---|
| the text of a dialog, `L26117` | `<npc=N>`, up to five characters | read at once, when it looks for the word `Start` |
| who speaks, `R0742` | the same | the one test: "nobody" |
| the stand-in for a speaker not in play, `R0743` | the same | read |
| portrait, `L03666` | the same | read |
| a person set on a map, `L03198` | cut to one byte, 0 to 255 | read |
| hired men, `L26118` | the place in the list of kinds, from 1 | read |
| a companion, `R1155` | from the campaign's list | read |
| a person's numbers for a client, `L26119` | one byte; 0 is left out | read |
| the script's companions, `L12514` | 21 and the ordinal | read |

- **Result of "read".** The routine takes a field through address 0. Windows stops such an access. No default person is made.
- **Past the table.** Only a dialog's number and a companion's can be above 255. Then the memory behind the table is taken as the address of a person.
- **In the shipped file** the sections are sparse (`REG-NPC-058`), so a wrong number in a changed dialog or map meets this at once.

Parts: `R2367`, `L26120`, `L26121`, `L26122`, `L26123` (the table, made before the start); `L26124`, `L26125` (one person).

**Confidence.** High for the table, the readers and the missing tests. Medium for what the player sees: the access error was not run.

**Unknown.** The end of the program after such an access. Run: a copy of the install where a dialog of the first mission names `<npc=133>`; play to the dialog and read what appears.

**Extends.** `DLG-NPCTAG-018`, `TRIG-HEROTPL-076`, `REG-NPC-058`, `REG-NPC-088`.

## Unread routines at L06464 to L25849 (EXP-0798)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-321 | ROM1: when a script turns a computer group into an outpost's stock, it counts by class and by the row's low byte: Units first, then Humans, not in the map's order. Rows 256 apart would count as one kind. | High / Medium | ● active (branch candidate) | [EXP-0798](../experiments/EXP-0798-unread-p/) |

### MISSION-321

Windows `q3-*` of `evidence/windows.tsv`; census `q3-callers`.

- **Two tables.** The arm for instant 0x10003 of the binder `R0067` (`L17034..L12310`) walks the group and asks each member's class (slot `+0x30`: 0 for a Unit, 1 for a Human). It adds 1 at the member's row number in the table of that class.
- **Key.** The number is the one byte `+0x0c` of the member. The place is its high four bits, modulo 17 (`L26126`), and the compare is of the one byte (`L26127`).
- **Order of the stock.** All kinds of Units go in first, then all kinds of Humans (`L17038`). Inside a class the kinds come by sixteens, 0 to 15 first. Within one sixteen the kind met last in the group comes first, because a new entry goes to the head of its chain.
- **Entry.** Kind, class word 0 or 1, number of members, and one more value of the node. The members are then deleted.
- **Why the order counts.** The outpost sets the entries out one after the other, and a unit without a free cell ends its entry (`R0432`), so the kinds at the end are the first to find the cells taken.
- **Network.** Outposts made from every group of a hosted map take another way, one entry for each member in the group's order (`MISSION-112`).

**Confidence.** High for the tables, the key and the order. Medium that two rows 256 apart are ever met: the shipped tables are shorter, and no shipped map is known with this instant (`SAV-1430`).

**Unknown.** Nothing the question asks.

**Extends.** `MISSION-112`, `MISSION-113`, `MISSION-266`, `SAV-1430`.

## Unread routines at L25878 to L15278 (EXP-0801)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-336 | ROM1 key `Humans`: the number of rows and people has no limit. People are seated in file order after the party. One without a free cell is deleted without a message and the next is tried. Each seating of the party makes them anew (Medium). | High / Medium | ● active (branch candidate) | [EXP-0801](../experiments/EXP-0801-unread-s/) |

### MISSION-336

Windows `q10-*` of `evidence/windows.tsv`; census `q10-c-seatparty`.

- **Row.** `name#number;count;x;y;radius` (`AI-453`). The rows are kept in a list that grows by ten; each is appended at the end and taken from the front, so the order is that of the file.
- **Count.** The loop runs from 1 to the count. A missing count is 0 and an empty one -1 (`MISSION-286`): both make nobody.
- **Place.** With `x` = -1, an empty part, the person is seated around the party's own cell with radius 8. Else the low bytes of `x`, `y` and `radius` are used. An absent `x` is 0 and is taken as a cell (`MISSION-172`).
- **No free cell.** The person is deleted at once (`L26128`). Nothing is logged, and the loop goes on with the next one. A member of the party in the same case stays in play and a warning is logged.
- **Unknown name.** Neither a person nor a unit of that name: deleted without a message.
- **Again.** `R0065` reads the key at each call. It is called when a player enters who is not seated yet (`L06675`), when the reporter makes a hero anew (`L06590`, `MISSION-DEFEAT-045`) and by the watchdog (`L13863`, `HERO-255`).

**Confidence.** High for the rows, the order, the failed place and the callers. Medium for the people made again in play: no shipped file has the key, and the last two calls were not run.

**Unknown.** Nothing the question asks.

**Extends.** `AI-453`, `MISSION-306`, `MISSION-286`, `MISSION-172`, `HERO-255`.

## Unread routines at L06645 to L16114 (EXP-0802)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-341 | ROM1: the table that keeps the sections of all missions' `.ini` files has no limit of sections or lines. A replaced section is never freed. The table and the sections it still holds end with the session. | High | ● active (branch candidate) | [EXP-0802](../experiments/EXP-0802-unread-t/) |

### MISSION-341

Windows `q12-*` of `evidence/windows.tsv`; census `q12-callers`.

- **Table.** The server object holds one hash table of section name to section, made with it (`R0967`). Its nodes come in blocks of ten that are added as needed. More sections only make the search longer.
- **Section.** An object with an array of lines that grows by one line at a time (`L26129`). No count is compared.
- **Replaced.** `L09069` stores the new section over the old pointer. Only two routines delete a section, its own `L26130` and the table's end `L25744`; neither is called there. So the old section stays in memory until the program ends (`TRIG-338`).
- **End.** `R1540`, the end of a session, calls `L25744`. That walks the whole table, deletes each section with its lines and then the table. The end of a mission does not touch it.
- **Lists of entries.** The rows of a section are copied to a list of the caller (`R0475`, `L26131`). That list ends with the caller's routine and frees nothing of the table.
- **Another object.** `L25157` and `L25159` make and end an array with one text at `L26132` at the program's start and end. It is not this table.
- **Routines read for this.** Table, section and list of entries: `L26133`, `L26134`, `L26135`, `L26136`, `L26137`, `L26130`, `L26138`, `L26139`, `L26140`, `L26141`, `L26131`, `L26142`, `L26143`, `L26144`, `L26145`, `L26146`.

**Confidence.** High: the makers, the one store, both ends and their callers were read. The library's hash table was read in its walk and its clear only.

**Unknown.** Nothing the question asks.

**Extends.** `TRIG-338`, `MISSION-222`, `MISSION-286`.

## Unread routines at L25878 to L06030 (EXP-0804)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-351 | ROM1: "Rating" in the unused statistics file is the hero's field for what killing him is worth: 1% of his skill experience when he was made or last used an item. So "Best Rating" would have rows. | High / Medium | ● active (amended, partially retracted, branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/), [EXP-0830](../experiments/EXP-0830-leaves-price/EXP-0830.md) |

### MISSION-351

Windows `q12-*` of `evidence/windows.tsv`; censuses `q12-callers-*`.

- **The number.** `L26147` prints the dword `+0x1c` of the hero as "Rating" and `L25310` puts it into the player's row at `+0x0c`. It is the field of the XPvalue (`HERO-349`).
- **Who has one.** Every thing starts with 0 (`R1624`). `R0184` stores column 37 of the unit table, when above 0. It is called only by `R0185` for a name that is not empty. A person's maker `R0902` goes through `R0901`, which hands over the empty text. The makers of a hero `L08215` and `R0497` hold no store there themselves; see Amended.
- **What changes it.** Slot `+0x54` of a human (`R0978`) and a price effect (`L18680`). The save keeps the value it finds.
- **The tables.** The three comparers take the first row's number from the second's: `L26148` for Best Rating, `L26149` and `L26150` for the two others. So the greatest stands first, 0 behind it and a negative number last. A table ends at the first 0 (`MISSION-244`), so a negative number is never printed either.

**Confidence.** High for the source, the order and the store at the making. Medium that Best Rating would have rows: the file is never written.

**Unknown.** Whether a page shows the same field: the client's part was not searched.

**Extends.** `MISSION-244`, `MISSION-307`, `HERO-349`.

**Amended.** `HERO-453`: `R0497` calls `R0656`, which ends with slot `+0x54` (`L13975`), and that stores 1% of the skill experience at `+0x1c`. The clauses that a person's value is never set, that nothing raises it and that Best Rating has no row are withdrawn. Alt+U shows the same field (`AI-1452`).

## Status and outcome page cleanup

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-356 | In ROM1, the deleting wrappers of the server console, both outcome pages and the cutscene list lead to four different cleanups. The button of table L13371, built by 447580, uses a fifth. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### MISSION-356

Table L06670 (server console, SESSION-400) reaches L26013, L06593 (outcome page after a loss, MENU-509) reaches L25233, L12929 (cutscene list, VIDEO-075) reaches L27242 and L24467 (outcome page after a win, MENU-509) reaches L27241.

All five wrappers return the incoming pointer after conditional deletion through 401960. The button constructor supplies the table that contains its wrapper.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27321 | Run L27322, then 401960 on self if bit 0 | 0 | L06670+0x4 |
| L27322 | Forward receiver to L26013 | 1 (448970) | - |
| L27323 | Run L27324, then 401960 on self if bit 0 | 0 | L06593+0x4 |
| L27324 | Forward receiver to L25233 | 1 (L27323) | - |
| L27325 | Run L27326, then 401960 on self if bit 0 | 0 | L12929+0x4 |
| L27326 | Forward receiver to L27242 | 1 (L27325) | - |
| L27327 | Run L27328, then 401960 on self if bit 0 | 0 | L24467+0x4 |
| L27328 | Forward receiver to L27241 | 1 (L27327) | - |
| L27329 | Pass eight arguments to L18595, install L13371 | 2 (447580) | - |
| L27330 | Run 449230, then 401960 on self if bit 0 | 0 | L13371+0x4 |
| L27331 | Forward receiver to L26031 | 1 (L27330) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The first targets lead to distinct forwarding bodies. Each slot pointer agrees with the image.

**Unknown.** Whether the different cleanups change anything a player sees.

## Units the map places for the player (EXP-0811)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-389 | ROM1: entering a mission leaves standing each ground unit the map itself placed; only units not standing on the new map are set at the drop. The installed campaign maps give the player 9 units, on maps 41, 71, 150, 151. LOAD moves nobody. | High | ✔ promoted | [EXP-0811](../experiments/EXP-0811-cited-asks/EXP-0811.md) |

### MISSION-389

- **Test.** The entry walk `R0065` asks for the ground unit in the cell where the listed unit has its place (`R1826`, `L24806`). When that is the unit itself, it goes to the next one.
  The spawner `R0151` has put every map unit into its cell before (`R1145` with radius 0, `R0050`), so the walk skips a ground unit. A unit of the air, if a map gave the player one,
  would not be found this way and would be set at the drop (Medium: the air slot was not followed; the nine installed records were not affected).
- **Who is set.** A unit carried over from the last mission. The hero goes to the drop cell; each other one to a free cell in a square around it, side
  trunc(max(5, square root of n + 4)), n the length of the whole list, map units included.
- **What stays.** Place, facing and orders. The facing is the random one of the constructor; the direction word `+0x1c` of the record is not read. The orders are those of the
  map load (`MISSION-115`).

| Map | Records, unit ids | Cells | Direction in the record |
|---|---|---|---|
| 41 | 36, 37, 38: 64, 65, 66 | 41,67; 44,66; 46,67 | 0 |
| 71 | 0, 1, 2, 62: 41, 42, 43, 107 | 15,18; 52,66; 55,68; 39,9 | 6, 12, 12, 8 |
| 150 | 0: 13 | 14,103 | 0 |
| 151 | 158: 589 | 67,130 | 6 |

- **Map 120.** Its ten records of the older count have owner word 5. That word is the number of the Player slot (`ALM-OWN-039`), here `Village`; the player's own slot is 1 and
  only has the colour id 5. They are not the player's units.
- **LOAD.** `R0131` runs the walk only for a Player whose byte `+0x3d` is 0; a save holds 1.
- **Saves.** Unit 589 stands at 67,130 in a save of mission 151 and unit 13 at 14,103 in three of mission 150. The drops are 72,132 and 14,104.

**Confidence.** High: the test, the spawner's placing and the owner word are read, both map sets give the same nine records, and the saved cells agree.

**Amends.** `MISSION-START-001`.

## A party member without a place (EXP-0813)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-401 | ROM1: a party member with no free cell keeps the last cell searched, in the world list but in no cell's list. Orders move him; his first step lists him (seen, Medium) and by code clears the old cell blindly. | High / Medium | ✔ promoted (amended) | [EXP-0813](../experiments/EXP-0813-cited-asks-1b/EXP-0813.md), [EXP-0814](../experiments/EXP-0814-rom1-runs-7/EXP-0814.md) |

### MISSION-401

- **Cell.** `R1145` writes each try into his position record. The last try is the last cell of the scan: (x + r/2, y + r/2), each axis clamped to 8..size-9. The drop at (20, 30) with a party of
  1 leaves (22, 32), with 4 to 5 (23, 33), with 16 (24, 34). Every refused member of one entry keeps the same cell.
- **State.** The walk does not test the answer. He gets the same tail as the others (`L20498` to `L14161`): a place in the world list `[L00240]`, a new mover and order record, and Stand Ground with
  this cell as his post. The off-map bit 8 of `actor+0x4c` is not set. Only the entry in the cell is missing: `R0050` is not called, so cell searches do not find him and others may
  walk through or stop on his cell.
- **Orders.** The world walk `R0427` ticks him like any other. The route search `R0053` labels the start cell 0 with no test of its ground (`L01965`), so a route from a blocked
  cell is found if a free cell lies next to it.
- **First step.** On the change of cell the stepper clears the old cell (`L07125`, `L07020`, `L28003`), writes the new position and calls `R0050` (`L07127`, `L02042`,
  `L07169`). From then on he is listed. The clearing `R0057` does not compare the holder. With an empty record it returns 0 and changes nothing; with another unit in that cell it takes that unit out of the
  list, as in `AI-387`.
- He stays unlisted until he changes his cell.

**Confidence.** High for the cell, the tail, the missing entry, the start label and the clearing: the bodies are read. Medium for the course of the first step in play: it was seen once per member (`MISSION-407`); the clearing of a cell that holds another unit was not seen.

**Unknown.** Closed by `MISSION-407`; why a click takes the first of two on one spot stays open there.

**Amends.** `MISSION-SEAT-012`, `SESSION-124`, `MISSION-SCATTER-053`, `MISSION-START-001`: the open fate of a member without a place.

**Amended.** EXP-0814, seen in play: the kept cell, the order, the first step and the entry in the list are as read. `MISSION-407` answers the Unknown.

## Party members without a cell, in play (EXP-0814)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| MISSION-407 | ROM1: two party members left without a cell at the start stand on one spot and are drawn as one figure. A click or a marquee takes one of them. When he has walked away, the other can be selected, and his own first step lists him. | Medium | ● active | [EXP-0814](../experiments/EXP-0814-rom1-runs-7/EXP-0814.md) |

### MISSION-407

Readings `evidence/runs/readings.md`, "Two party members without a cell". EN, mission 120, the start cell written to 60,63, where the square of 7 by 7 cells has two free
cells. Two entries.

- Members 3 and 4 both keep 63,66. No cell lists them. Each has a drawable; the two are drawn over each other.
- A click on the spot and a marquee around it select member 3. A marquee around two members who stand apart selects both.
- An order moves member 3; at his first new cell he is in its list. Member 4 stays unlisted, and now a click and a marquee select him.
- His first step enters him too. No fault and no message was seen.

**Confidence.** Medium: one map, one pair. The pick routine was not read, so why the first of the two wins is not known.

**Unknown.** A member who shares his kept cell with a unit that is listed there.

**Amends.** `MISSION-401`.
