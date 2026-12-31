<a id="mission--starting-a-campaign-mission-and-ending-it-in-a-win--specification-partial"></a>

# Mission start, party placement and outcomes

Mission setup binds campaign state to an ALM, Player/Group objects, class
definitions and the authored script. Drop selection, placement, outcome and
party retention are separate steps. — MISSION-DROP-002 (map-object base name
superseded; drop behaviour retained), PARTY-ORIGIN-010 (its only-reader clause
for the flat index partially retracted; the two containers stand),
PARTY-GATE-013

`server` denotes the singleton whose map subobject is at `server+0x44`.
`server+0x6c` is therefore `(server+0x44)+0x28`; those are not offsets from
an independent map object. — MISSION-DROP-002 (its former `mapObj` base
name is superseded by `server`)

The arithmetic behind the DataBinID 26 sentinel, the complete compiled-check
population and full inter-mission state-machine arm remain Unknown.

<a id="the-one-thing-a-consumer-must-not-get-wrong"></a>

## State and identity

**The map does not contain the player.** Not the hero, and — on 23 of the 28 campaign maps — not
one unit for him either; the five exceptions supply **19 units in total** and the walk moves even
those to the drop cell. What a map contributes is **one packed cell**, and the engine's job at load
is to take units that already exist on the player object and stand them on it. A consumer that
looks for the player's units among the map's placements starts every mission with an empty army.

**And "the player object" holds two containers, not one** (`PARTY-ORIGIN-010`, its clause that
only the placement walk reads `+0x20` partially retracted):

```
Player +0x20  -> a flat index of every actor I own      <- the placement walk reads THIS
       +0x24  -> a list of groups, each with its own actor list   <- the SAVE stores this
       +0x34  -> the hero; null here means the mission is refused outright
```

`+0x20` is derived: `Player::Serialize`'s load arm rebuilds it by walking `+0x24`. Every routine
that gives the player a unit writes both, plus a fresh group, plus `actor+0x14` and `actor+0x70`.
The walk is not the only reader of `+0x20`: the server's end-of-mission cull walks it, and the
join removes an actor from the old owner's index (`PARTY-ENDCULL-026`, `PARTY-JOIN-025`). The
complete reader set of `+0x20` is Unknown (`PARTY-ORIGIN-010`, as partially retracted).

At a mission end emptying the world's list of living units deletes no unit. A deleted Player's units are deleted as members of his
groups (Medium: every unit is in one). A kept Player's units outside type words 0x21 to 0x3f are deleted too. Sacks, dead units, effects, structures and casters are deleted with their lists. At a session end the same
holds for every Player (first game). — `UNIT-841`

## Starting

```
0. gate                    R0131   ; session opcode 0x04. player+0x34 == 0 -> REJECT,
                                          ; "You can't enter mission without Hero", nothing placed.
                                          ; then a once-latch, byte player+0x3d, which is SAVED
1. compile the script      R0067   ; also appends the 0x10002 cells to server+0x6c
2. group hygiene           R0065   ; no groups -> make one ("Oops - player has no groups");
                                          ; then remove zero-count heads while group-list count exceeds one
3. decide the drop cell    R0065   ; player+0x60 override IF server+0x0c != 0 -- which the
                                          ; campaign path never is -- else a RANDOM array element,
                                          ; else rand 30..100 on each axis + a logged warning
4. position the party      R1145   ; walk player+0x20 in list order; hero (player+0x34)
                                          ; first tries r=0; on failure uses the same radius
                                          ; as every other member: R=trunc(max(5,sqrt(nUnits)+4))
                                          ; transmitted as byte r=R&255
5. import the .ini's own units             ; node named "Humans"; no shipped map has one
```

The order matters: step 3 reads what step 1 wrote, through the same object
(`(server+0x44)+0x28` == `server+0x6c`).

**Seating can fail, per unit, and the mission starts anyway.** `R1145(x,y,r)` makes
`floor(r·r/2) + 2` random attempts at each coordinate minus `floor(r/2)` plus an
inclusive draw in 0..r. The y draw comes before the x draw. Then, only if r>0,
it scans `[x ± floor(r/2)] × [y ± floor(r/2)]`, x outer and y inner, first free
cell wins. At r=5 the random offsets are -2..+3 while the fallback is -2..+2.
The hero tries the computed radius only after its radius 0 attempt fails.
The caller takes the computed radius's low byte. Controlled population 63,504
computes 256 and calls placement with 0; native reachability of that population
is Unknown. Constants and controlled original execution: MISSION-SCATTER-053.
A refused member keeps the last cell of the scan and joins the world list, but no cell lists him. An order moves him, and the first change of
cell enters him in the new one; the old cell is cleared without a look at its holder. Two such members stand on one spot and are drawn as one figure;
a click takes one of them, and the other can be selected when the first has left (Medium: one run). — MISSION-407, MISSION-401, MISSION-SCATTER-053, SESSION-124
A candidate is clamped, not skipped, as an unsigned byte per axis: below 8 it becomes 8, above
`size - 9` it becomes `size - 9`, and a value below 0 wraps to a high byte and so becomes the far
edge. The footprint must then be clear in two bit planes against the mover byte `+5`; owner, height
and path are not tested (MISSION-172).
If nothing is free it returns 0, the engine logs
`"Error - can't place hero from previous mission on map."` **for any member, not just the hero**,
and the walk carries on: the surplus stays in the collections and off the map. Nothing anywhere
compares the party size against what the box can seat.

**What writes `player+0x60`** (the old open item): exactly one instruction, `L06640`, in session
opcode `0x32`. It packs the *current cell* of one of the player's own units as `x | (y<<8)` and
stores it on that unit's owning `Player` — "start the next map where this unit is standing". On the
campaign path `server+0x0c` is 0, so the value is written and never read.

## Ending

```
instant 4  ->  win     one authored node per installed campaign map, all
                       are reached by a trigger
                       zero on all ten loose maps -> a skirmish map cannot be won
instant 5  ->  lose    authored on 15 of 28, reached by a trigger on 12 of those
                       (was published as 14 of 28; MISSION-TYP-028 corrects it)
check   18 ->  lose    when its unit is dead; writes no slot, so the trigger that
                       carries it usually has NO action at all
                       authored on 7 EN maps (10 nodes), 6 RU maps (9 nodes)
```

A win node may be referenced by more than one trigger — four on `81.alm`, two on `130.alm` — so
resolve `THEN` slots by node **id**, never by position.

In network mode the reporter exports the primary's character before its loss and win arms
when the primary has stage 0 and `R0547() >> 4 == 0x14` (MISSION-100). On the 10 EN loose
maps no instant-4 node exists (MISSION-WIN-003; its win-action census stands, its lose-arm map
counts are superseded). The reporter's loss and win arms test the
counters `+0xb3b4` and `+0xb3ac`; their writers were not searched (Medium that only scripted
code writes them). Whether a lone player's network map ends is Unknown. A session-statistic
routine runs only when `[server] >= 0x708`, but no direct caller of it was found, so whether
it runs is Unknown (MISSION-100).

**The two lose arms are armed differently, and a consumer that treats them alike will get one
of them wrong.** In mode zero an instant-5 node fires when a trigger's action list reaches it,
or when an Outpost whose saved `+0x8c` holds its index builds actors; `R0431`, the only
code found that stores a new instant link in an Outpost and runs it at once, runs only
in nonzero mode (`MISSION-099`). A
check-18 node is armed by being **authored**: the builder gives every check node a slot and the
evaluator runs every check once per full tick, so an unreferenced check-18 node still loses the
mission when its unit dies (`MISSION-VIP-004`; its corpus map count is partially retracted, the
arming rule stands). The test for "can this map be lost by its script" is therefore
*referenced* instant-5 nodes plus *authored* check-18 nodes.

Eleven of the 28 campaign maps have neither, on both roots — `30`, `41`, `51`, `61`, `80`, `90`,
`120`, `121`, `131`, `140`, `141` — so their scripts can only ever produce a win
(`MISSION-LOSE-025`). Independently of scripts, primary-character fall reaches the campaign
failure branch under the participant gates in `MISSION-DEFEAT-045`.

After a LOAD of `51.alm` in mode zero, of the failure paths read, three can fail
the mission without input. The reporter's primary arm, for an absent primary or a
nonzero primary stage `+0x13c`, latches 2 and sets HP -50 on every actor; it posts
the failure message only when `Player+0x3e` is nonzero. The reporter's
loss-counter arm fires when `session+0xb3b4` is 1. The death teardown `R0208`
latches 2 and posts the message itself for an actor of type `0x21..0x3f` whose
owner Player has `+0x28 == 0`. Other posters of the message were not traced, so
"three" is bounded by the paths read (Medium). The reporter inputs are SAV fields;
no trigger names the map's LOSE node, and only a saved Outpost `+0x8c` could run
it. The reporter runs once per full tick (992 ms at the default speed), so a SAV
that already meets a reporter arm fails at the first pass. A failure about 10 s
later needs a change after LOAD, such as the primary's death or an actor's death in
the teardown, or a panel delay that was not measured (`MISSION-098`). Within a full tick the death teardown comes first, then the reporter's test of the primary, then its loss counter.

The teardown's message has no latch test and no test for the primary. In mode 0 each teardown (health -10 or less) of an actor of
type `0x21..0x3f` whose Player has `+0x28 == 0` sends it, so a companion's teardown loses the mission and several teardowns
send several messages. An actor at -9 to 0 sends nothing yet. The guard is on the client: the panel arm returns when `frame+0x3c0` is set and sets it otherwise, so
one failure panel opens per mission. The latch is cleared at a mission entry and at a town entry. The teardown does not read who killed him: a death by the own side's
spell loses the mission like any other. — MISSION-184

## `30.alm`, worked end to end

The smallest complete campaign mission read so far, and a useful conformance target: its whole
executable surface is five instant arms and four check arms.

```
build time   trig[0] has a zero left id in its first condition pair -> TRIG-BIND-010 drops
             the whole trigger. Its drop-location node still reaches the start, because
             the drop table is built from the node array, not through the trigger.
             (TRIG-BIND-010's slot-0 clause is partially retracted; this drop rule stands.)

start        trig[7]  constant 0 <= constant 0        (always true, once=1)
                 do   instant 12  Unit=10001 Item=6   create item, add to hero ordinal 1

win          trig[6]  check 6 (unit 10001, unit 56) <= constant 3      (once=1)
                 do   instant  2  message 16
                 do   instant 13  Unit=10001 Item=6   resolve and destroy
                 do   instant 13  Unit=10002 Item=6   resolve and destroy
                 do   instant  4  WIN

lose         none reachable: one instant-5 node, referenced by nothing; no check-18 node

authored     trig[1] and trig[3] read the SAME check node (group 8 population == 0),
defect       so their two messages fire together. The group-5 check node the second
             trigger is named after is read by nothing. A consumer that "repairs"
             this diverges from the shipped map.
```

Check 6 is the Chebyshev metric of `TRIG-DIST-014` and answers `0xff` when either unit is dead.
Unit 10001 is the primary character and 10002 selects a mage of the other sex by the typeID and class-bit tests
(`TRIG-HEROTPL-076`); `[Mission30] AddHero=22` inserts such a companion before the mission starts, and whether its
typeID and class bit satisfy those tests is not established. Unit 56 is a
placed NPC at cell (65,15).

**Nothing tests the created item.** The vocabulary has check 17, `Item in inventory`, and the
campaign authors 23 of them; this map authors none. The item is given, carried and destroyed,
and the win depends only on where the hero is standing (`MISSION-CURE-026`).

## Who is on the map, and out of which file

```
+0x08 >= 0x1a                          data.bin Units,  params 0x1d/0x1e     6672 / 8094
+0x08 <  0x1a and +0x0c bit 0          npc.reg [npc<+0x0a>].DataBinID
                                       -> data.bin Humans, param 0x18          15 / 8094
+0x08 <  0x1a, bit0 clear, +0x10 != 0  data.bin Humans, param 0x18 = +0x10   1405 / 8094
+0x08 <  0x1a, bit0 clear, +0x10 == 0  data.bin Humans, param 0x10 (typeID)     2 / 8094
```

The npc test is **outside** the definition-id test. A record with both takes the npc arm and its
own `+0x10` is dead. Two traps in the lookup:

- `R0498` walks the definition collection **backwards from the last entry**, never tests
  index 0, and **returns 0 on a miss** — so an unresolved id silently becomes entry 0.
- `R0918` returns `npc+0x14` (`DataBinID`) **unless it is 26**, which is a sentinel meaning
  "compose the template from this npc's own `Flags` tokens" — `Mage`, `Female`, `MySex`,
  `MyClass`. `[npc21]`, `Flags="Hero,Me,Start"`, is the player.

## Dialogue

`instant 2` carries a number. The engine opens
`main.res::text/battle/m<mission>/event<NN>.txt`, and the same family gives
`briefing.txt`, `briefmap.txt`, `title.txt`, `tips<NN>.txt`. The files are markup with
`<NPC=n,Part=k,…>` tags; `n` is an `npc.reg` section number, the same id space the npc placement
arm uses. Over the campaign, 223 of 242 raised numbers name a shipped file. **The 19 that do not are
silent**: `DLG-ABSENT-003` establishes that the failure path has no fallback, no message and no state
change ([DIALOGUE](../dialogue/format.md)). Three of the 19 are English-only — the Russian root ships
`m100/event09`, `m130/event07` and `m150/event10` from identical scripts.

## The register file is one array

Check node *i* gets slot *i* (constants included) and an authored **variable** indexes the same
`session[0xbd34 + p0*4]`. A variable number below the map's check-node count is clobbered every
full tick. `60.alm` ships that collision.

## `scenario.res`'s three registries

Beside the 28 maps: `scenario.reg` (the per-mission campaign parameters — shops, inn, mercenary
pool, payment, `AutoGetMission`, `LastMission`; `REG-SCN-059`), `npc.reg` (110 sections; the
placement arm above, the four chargen archetypes, and the `<NPC=n>` tag space; `REG-NPC-058`),
`globalmap.reg` (the world map and its mission→object mapping).
A mission's object may carry no `Picture`: mission 90 is `MapObject15`, a 27x36 hit rectangle over the
`GMap.bmp` background, which draws the castle, with no marker picture (`TERR-GMAP-206`).

## Mission 70 opening report

In the preserved EN/RU `70.alm`, event 1 has one incoming trigger, `start`.
Its retained authored pair is condition 1 compared with itself using equality;
its once word is 1. Thus the authored pair supplies no battle or proximity
requirement. The script pass, once latch, surrounding actions and client
delivery still decide whether and when a report opens. Native entry timing
and the reported save lineage remain Unknown. — MISSION-REPORT-070

## Money across the boundary

Each `Player` owns one 32-bit purse at `+0x38`. It is not a hero field. A save writes it in the
campaign half as `u32(value ^ 0x5c073f4d)`, and the character carry transports it separately from
the actor graph as the first of four `Player` dwords. A mission transition must therefore preserve
the participant's purse even when it rebuilds or re-homes the hero (`PARTY-MONEY-016`).

`scenario.reg`'s per-mission `Payment` is passed on the completion path, not at mission entry
(`MISSION-MONEY-022`). The callee sends session command 0x3e, whose arm adds the value unnegated to the
Player's purse and refuses it when `server+0x0c` is nonzero, that is when the map declares more than one
participant (High for the arm; Medium for the transport and for the producer census, `MISSION-103`). Both roots carry 24 mission
sections and nine non-zero values, totalling 1,289,700. All 28 campaign maps declare a capacity of 1 on both
roots, so no shipped campaign payment meets that refusal (`MISSION-173`).

## Added companion at mission 30

Mission 20 makes mission 30 current before the town view activates. The first activation consumes mission 30's `AddHero = 22` and clears the array. The companion therefore exists before mission 30 starts.

Command `0x49` assigns the existing player as owner, inserts the actor into the player's flat actor index, creates a group, inserts that group into the player's group list, and inserts the actor into the group. It does not replace the primary character pointer and does not use the mercenary path. The companion is a persistent player character with separate actor state and inventory. Save persistence follows from the serialized group list. Complete mission-to-mission in-memory persistence remains Medium.

## New-campaign state at mission 10

The new-campaign path constructs the session, resets the campaign record, and loads mission 10
before the character-generation command creates the hero and before the first simulation tick.

The human participant's `Player+0x38` purse starts play at **100**. `Player::Player` stores a
32-bit zero, and participant factory `R0913`, whose only direct caller is join, then
replaces a zero purse with 100 before hero creation and preserves a nonzero one. Join applies a
zero delta and sends opcode `0x67`. Chargen opcode `0x48` carries no purse and the factory reads no
chargen field, so fighter or mage, sex, face, stats, entered or default name, and starting weapon
do not affect the purse. Two original-runtime mission-10 saves, at sub-tick 1 and sub-tick 129,
both decode 100. That the typed writer list is complete image-wide is Medium; the start chain does
not depend on it (`PARTY-MONEY-024`). `PARTY-MONEY-018`'s conclusion that play starts with a zero
purse is partially retracted; its constructor, field-width and chargen-packet observations stand.

Mission 10 appends three text-document entries to the campaign record before hero creation:
`(value=1,kind=1)`, `(2,1)`, and `(3,1)`. The collection is independent of the inventory item that
opens its panel. Hero construction calls a producer that appends `Quest Documents` to the hero only
when `server+0x0c == 0` and `[L03937] != 2`, before runtime-id assignment. The first gate holds
on the campaign construction path; the second was not measured in a fresh campaign. The document
collection is present regardless, while actual access-item presence remains Unknown
(`MISSION-DOC-023`, `ITEM-DOC-054`, `ITEM-DOC-069`).

## Defeat: primary character, mode and frontend

The reporter requires an active human participant (`player+0x3d != 0`, `+0x28 == 0`).
Latch `+0x3c >= 2` takes a recovery branch and cannot fall through to script counters.
Actual mode `server+0x0c == 0` returns without resetting that latch. Nonzero mode additionally
requires `player+0x3f != 0` and primary signed HP below -53 before repair, placement and latch
zero. All shipped campaign map loads and campaign save entry use mode zero; the mode is not
equivalent to archive membership or transport ownership (`SESS-DEFEAT-064`).

Below latch 2, absent primary `player+0x34` or nonzero primary stage `+0x13c` wins over scripts.
The branch sets latch 2, sends `0xb4` only with joined byte `player+0x3e != 0` and mode zero,
and sets all actors in the flat ownership index to HP -50. It does not test whether any companion
is alive. Otherwise script loss `== 1` precedes success `== 1`, without a mode predicate.
Win-to-loss is locally admissible; loss-to-win merely because loss count exceeds 1 is not
(`MISSION-END-013` (amended), `MISSION-DEFEAT-045`).

The actual failure panel uses vtable `L06593`, handler `L03304`, and these two actions:

| Label (EN / RU) | Result and route |
|---|---|
| Exit to Main Menu / Выйти в главное меню | `0x445 -> 0x44c -> 0x41e`, session teardown, `0x421`, then main menu when screen word is zero |
| Load Game / Восстановить игру | `0x446 -> 0x44c -> 0x418`, save selection; disabled when no `game*.sav` is found |

Neither is Restart, Continue or a dead-primary repair command. The neighboring class's
`R0708 -> 0x41d` is not this panel (`MISSION-PATH-015` (amended), `MISSION-VICTORY-035`
(amended), `MISSION-DEFEAT-046` (amended)). The button places after the snap and Esc are in `MENU-565`. The shown panel sets screen bit 8, which pauses campaign idle stepping
even while the run dword stays 1 (`MISSION-STOP-016` (amended), `SESS-DEFEAT-065`). Runtime delay, packet
backlog and ordinary-UI delivery of a repair command after fall remain Unknown.

## Mission minimap paint

The terrain picture uses the light landscape tile-word plane and brightness
plane. `t=tile&0x1fff` selects top-origin `(t>>4,t&15)` in the 52×14
`graphics.res::interface/MiniMapData.bmp` colour image. Its BGR24 samples are
converted to the live 16-bit display channel layout. The terrain texture
palette and the main rendered view do not supply this picture. — MISSION-083

Let map dimensions be W,H and d=max(W,H). The exponent e is 2 at d<=48,
1 at 48<d<=80, 0 at 80<d<=144, and -1 above 144. Excluding eight cells per
edge, nonnegative e allocates `((W-16)<<e,(H-16)<<e)` and replicates source
cells. Negative e allocates half dimensions and combines each 2×2 source
block with per-channel masked quarter sums. Brightness uses four adjacent
leading vertices, factor `96-trunc(sum/4)`, channel multiplication and shift
by five, expansion, saturation and repacking. The map sampling stride is one
for nonnegative e and two for negative e. — MISSION-083

At absolute widget origin L,T, picture placement is
`(L+72-((W-16)<<e)/2,T+82-((H-16)<<e)/2)` for nonnegative e with arithmetic
shifts; half scale uses `(L+72-((W-16)>>2),T+82-((H-16)>>2))`. It keeps aspect
ratio. The unchecked colour lookup's complete shipped tile-ID population,
odd-dimension raster bounds and native pixels remain Unknown. — MISSION-083

The first layer is the 160×158 `interface/CrystalR.bmp`. This nonuniform
background is also the second pixel buffer for fog. A nonzero view+0xdc selects
the fresh shaded terrain and applies fog; zero selects a separate cached result.
For map index i, fog OR reads `i,i+1,i+W+1,i+W+2`, each masked by 0xc000:
the lower pair is one cell right of an ordinary quad. OR zero restores the
aligned background block; OR 0x8000 stores
`((background>>1)&channelMask)+((terrain>>1)&channelMask)`; OR 0x4000 or 0xc000
keeps terrain. Block side is `1<<max(e,0)`. Finished rows enter the fog cache
before the dirty flag is cleared. Raw01 remains possible; mixed raw01/raw10
can produce OR 0xc000 without a raw11 word. — MISSION-084

Object marks follow the object-map traversal. At object cell cx,cy, their origin
is picture origin plus `((cx-8)<<e,(cy-8)<<e)` for nonnegative e, or arithmetic
`((cx-8)>>1,(cy-8)>>1)` at half scale. — MISSION-085

| Class | extent source | nonnegative e | negative e |
|---|---|---|---|
| Structure | type-selected record fields +0x10/+0x14 | extents << e | unscaled extents |
| Bridge and wooden bridges | object fields +0x138/+0x13c | extents << e | unscaled extents |
| Unit and air unit | literal one | (1<<e) square | 1×1 |

Marks require their ordinary four-corner OR&0xc000==0xc000. Units additionally
require byte +0x15a<=1 and +0x18c&0x80==0. Fills are half-open and use the global
clip. Colour follows object+0x14 to interface CPlayer, its +8 shade selector,
the selected shade object and word +0x1148 in that object's +8 storage.
The local paints have no null-owner test. Ownerless reachability, neutral
assignment and resulting pixels remain Unknown. — MISSION-085

The final white outline uses view scroll origin and visible cell spans. For
nonnegative e, left/top add `(scroll-8)*(1<<e)` to picture origin and inclusive
right/bottom add `span*(1<<e)-1`. Half scale divides origin-minus-eight and
span separately toward zero by two, then subtracts one at the far endpoint.
Each pixel of the four original inclusive edges is tested against the half-open
global clip; a removed side is not moved to the clip boundary. The paint sets
no separate picture or widget clip. The caller's active clip, and therefore
widget-edge clipping, remain untraced. — MISSION-086

Paint returns for null view, session+0x3dc&2, missing landscape or absolute
counter difference below 11. The counter is presentation ticks. An admitted
paint draws background, fresh terrain or fog cache, conditional dirty fog/cache
refresh, object marks, white outline, then unlocks. Marks and outline are not
cached. Local messages 0x404 rebuild terrain, 0x403 bind the view, and 0x408
set the remembered counter to -100. Dirty writers, first paint and elapsed-time
cadence remain Unknown. — MISSION-087

Message 0x404 is sent every 320 ticks, on the Ctrl+N day/night key and at the
map load (Medium that no other sender exists). — ANIM-387

In one EN run with a still party the damage rectangle covered the seen part of the view with Animation on and was
empty with it off (ANIM-482, Medium).

The complete ROM1 EN/RU executables and the consulted MiniMapData.bmp,
CrystalR.bmp and human.pal payloads are byte-identical. Equal runtime pictures
also require equal map state and display format, which were not compared.
— MISSION-088


## Empty Group boundaries

The read join prefix tests the current head's member count for zero and the
Group-list count for more than one before invoking removal. A nonempty head or
count at most one leaves that prefix. Collection unlink is read; post-callback
progression remains Medium. — AI-479, AI-629

The server's discarded-actor path reaches Player removal. It requests deletion
of a newly empty Group when the Player reached through Group+44 has +28 zero.
This local predicate does not establish every town-return callback or a complete
Group reorder/rebuild rule. Those wider boundaries remain Unknown. — PARTY-042

The join walk `R0065`, read whole, stores nothing at Player `+0x5e..+0x61` in its own body, so the join keeps the recorded drop word; its own calls of the range wrapper are the random `.alm` entry and the two coordinates of the drop block; the placements it calls draw further (SESSION-126, SESS-091; High / Medium).
The drop word of a joiner stays 0; he starts on a random entry of the drop list, and every shipped map has one entry. (SESSION-126)

A placed unit with its own start cell is placed at radius 0: the clamp to 8..size-9, the n by n footprint test of both planes against Mover byte `+0x05`, then the occupy; a failure destroys it, and the Group lookup and stances follow placement (`MISSION-115`, Medium, composed from `MOVE-120`, `MISSION-109` and `SESSION-124`).

## A LOAD's selection

A mission LOAD (mode word `campaign+0x6bc` = 2 and a nonzero argument) reads the 16-bit id list
`Objects/Selection`. Each id found in the map view's drawable table is selected through the drawable's
slot `+0x14`; a missing id is skipped, with no type, owner or health test. The ten group lists follow, and
one call rebuilds the selection summary at the end. The LOAD arm empties the drawable table first when the
screen mask is 0 or 1, and an earlier selection goes with it. The mask at a LOAD from the in-game menu is Unknown, and
with another mask the arm skips the clear (Medium that the selection is always gone).
— MISSION-169, SAV-1822

In one EN run the selection after LOAD was the saved one, from the town and from the mission menu, whatever was
selected before (SESS-310, Medium).

## Client pump around a world step

Three of the six world-step sites without an adjacent client pump wait in their own loop for a packet and
pump there: 15,000 ms at connect and at the character hand-over, 60,000 ms at mission start. The
mission-end step and the step of a town LOAD return, and the next idle pass that is not
paused (mode 2 with a bit of 0x4008) pumps. The sixth is the step
loop of mode 3, whose idle pass has no client pump. — MISSION-168

## Ambient bird and crow calls

The calls are drawn in the map view's frame routine, run by the paint message 0x402 and by the view's own-paint
slot. The step message 0x401 does not call it directly, so several steps can pass between two passes. The draws are raw CRT `rand()`, on the stream the simulation uses
(Medium). Message 0x484, sent by the sound options volume arm, forces one more pass. — MISSION-171

## Character pane bits

The pane tests the state word `campaign+0x3dc`. It paints when a bit of 0x627 is set; its hit test has no
such gate, but a held item of kind 1, 2 or 5 to 8 takes the release first. The backpack and menu buttons answer on bit 0 and are drawn without 0x226 and 0x400; the book is
drawn and live on bits 0 and 1; the switch without 0x600 and outside the tall layout; the party arrows on
0x226, not drawn for bit 9 in mode 2. In a mission (1) the first four are drawn and live. With the shop over a
mission (3) the backpack and menu buttons answer though they are not drawn. In a town shop (2) the book, the
switch and the arrows are drawn and live. The other states are what the gates admit; whether the pane
receives input there is Unknown. — MISSION-174

## Travel after a mission

With a queued request (`AutoGetMission` other than -1) the party walks from its present cell to the map object of the
**main** mission, record `+0x04`. On arrival the city opens for object 0; for any other object the **selected** mission's map
opens, record `+0x118`. The two differ after a side mission. — MISSION-180

| request | main | selected | what follows |
|---|---|---|---|
| -1 | next main mission after a main mission, else kept | the main mission | completion and the city |
| equal to main | kept | main | after the main mission no arrival (MISSION-240, High); after a side mission a walk to the main object, where the main map opens |
| below main | kept | kept | after the main mission no arrival (MISSION-240, High); after a side mission a walk to the main object, where the side map opens |
| above main | the request | the request | walk to its object; without a `MissionObjects` key, the city |

The registry loader refuses a number above 150, but the number is stored all the same. What the record then holds is
Unknown. — MISSION-186

## Pack and spellbook between missions

No mission start or end was found to open or close them (Medium). A new process has both closed; after that each keeps its state, over a New
Game too. Entering a shop or an inn closes the book, and a LOAD of a mission save sets both. The casting mode of the map
view opens the book and closes it again. In a shop the book belongs to the shop's own object. — MISSION-182
The run from mission 10 to 20 left pack and book as they were. (MISSION-182)

## Decay walk and teardown

When the sub-tick counter modulo 16 is 12 the stepper first walks the live actors and the dead list, then runs the world
step. The teardown happens in the world step, which moves the body to the dead list in the same pass. The body's first
walk is therefore 1 to 16 stepper calls later; the teardown itself has run the decay routine once. — MISSION-185

In one EN run a mission won, continued and saved showed the Mission Completed panel again right after the LOAD (SESS-307, Medium). Continue itself did not bring
it back during 8 s of play. After a win by the typed command (not the trigger win), 13 s of play and a SAVE, the LOAD showed no panel; what decides is Unknown
(SESS-307, Medium).
Mission Failed after a second Continue in mission 10 is the script's guard on unit 21 (check 18): she was dying at the SAVE. It does not need the LOAD. (SESS-307)

In one EN run the open pack, the open spell book, the open tip box and the selected hero were carried from mission 10
into mission 20 (SESS-308, Medium).
Through a town the pack strip stays, a visit to shop or inn closes the book, one hero is selected, and the tip box stays, unseen
in the rooms, until the next tip of a mission replaces it (SESS-308). Mission 30 has no opening speech, so the box of mission 20 stood there on. The first Close pressed in a room of the town deletes it (MENU-770, High / Medium).

In EN runs a mission tip left open stayed in place over the mission menu, the End Quest panel, a SAVE and a
LOAD of one process, even one of another mission; a new process showed no tip (SESS-309, Medium).

## Success report after a LOAD

A resumed mission runs the ordinary mission entry, which stores Player `+0x3c` = 0. The saved completion value therefore does
not stand. With an outcome counter of 1, a lose counter other than 1 and a living hero the server reports success again
(Medium). — `MISSION-VICTORY-034` (amended), `MISSION-LATCH-014` (amended), `MENU-388`,
`SAV-1825`
After Continue, SAVE and LOAD of a mission won by its trigger the panel appears again; see `SESS-307`. (SAV-1825)
In one run nothing restored Continue: the panel came again after the LOAD (`SESS-307`). (MISSION-VICTORY-034)

Nothing of a script reaches the next mission: the mission end deletes the script object with its registers, marks, counters, lists
and tables, and the map loader makes a new one whose registers, marks, counters and lists start empty (first game). — `TRIG-328`

## First minimap paint and the terrain light (first game)

The mission start paints the whole root at its end, before the first idle pass. It does not wait for the opening message (Medium in play). — `MENU-505`
(partially retracted: its marks and terrain in that paint)

That paint marks no object on the minimap, although the client holds all of them: no cell is in sight before the first map step (Medium). A new mission shows the
minimap's empty background, a LOAD the seen cells at half strength. — `MENU-508`

Minimap terrain is darkened per cell by 96 minus a quarter, cut toward zero, of the sum of the four corner light bytes. At half a pixel per cell the first cell of each
2x2 block gives the light. — `ANIM-573`

## Keys of a mission `.ini` file (first game)

A key matches the first line of its section that begins with it, in exact letter case; `Groups2=3` above `Groups=1` answers for
`Groups`. The value is the text after the first `=` without its leading spaces. A missing key or a line without `=` gives empty
text, and as a number 0. A later section of the same name replaces the earlier one. — MISSION-222

### Rows of `Outposts` and of a group

A line of these sections is left out only when `=` stands before a `{` in it; every other line is a row, a key line too. A row is
`name;count;x;y;radius`. The name is
taken exactly, spaces included. The other columns are whole numbers: an absent one is 0, an empty one -1, a word 0. A `;` at the end of a row opens
one more column, an empty one: `name;2;10;20;` has radius -1. Columns after the fifth are dropped. Nothing is reported for a missing or malformed column. The rows are read at the start of a mission from its map, not at a LOAD.

| Column | `Outposts` | Group |
|---|---|---|
| `name` | Units row, else Humans row; unknown: a text is logged and the outpost builds nothing | Units row, else Humans; unknown: no unit |
| `count` | units built at each return, low word, signed | number of units |
| `x`, `y` | cell of the outpost, low bytes | cell, low bytes; `x` = -1 takes the place and radius of the first row whose `x` is not 0 |
| `radius` | how far from the cell a unit may be set, low byte | the same |

Every row of `Outposts` makes one outpost, owned by the computer Player `Outposts`. Its first units come at the 121st step after the start. A cell
outside the map is moved to the nearest one inside its border. — MISSION-286, MISSION-287

## A fixed controller without a caller (first game)

- `L00518` is a fixed mission controller with its own Group index and four picked actors (`L24604`). No call of it was found (Medium), so no path that makes a Group follow it
  in play was found (MISSION-226, High / Medium).
- First game: with an automatic mission at or below the won main one the world map opens and nothing moves on: no scroll, no arrival, and no key or click helps. A road to another place may be drawn (Medium); two runs showed none (MISSION-240, High / Medium / Unknown, amending MISSION-186).
- First game: over a mission only a network map opens the Shop page, and no page opens in the campaign. A script message is drawn above the page, is not queued, is dropped while a panel is up, and does not stop the steps there (MISSION-241, High / Medium).
- First game: the mission number of the campaign record is 10 after every opening of the main menu, so a network map's script message takes mission 10's text even after campaign play (MISSION-241, High / Medium).
- First game: an errand of the tavern does not end when a network player leaves. The program's own campaign record keeps errands and the departure writes none. The leaver's units go; the map's own units, script and marks stay. No way for a network player to take an errand was found, at the town's inn or at a map's (SESS-572, High / Medium).
- First game: `Stats.lst` is never written. The writer has no direct caller, and no byte offset of the image holds its address (MISSION-244, High / Medium).
- First game: a new campaign begun in the same run of the program keeps the documents of the one before; sub-missions, offers and map markers are emptied. A LOAD replaces the documents with those of the file. The page the player then sees was not run (MISSION-261, High / Medium).
- First game: the lists of objects, structures and shots are read anew at every mission start and freed at its end; the unit list (Medium) and the character table are read once per run. Unit pictures load at the first drawing and go at the mission's end (MISSION-281, High / Medium).

- First game: a side mission's record gives -1 as its number. The roster message, the hire message, the road on the world map, the talk in the Inn, the next main mission, the end of a mission and one arm of the drawable's state sync ask the campaign record, so they get the main mission's number also while a side mission is selected; no caller that asks a side mission was found (Medium) (MISSION-296, High / Medium).
- First game: the lists of side missions, documents, markers and window pictures have no largest number of entries. They grow by an eighth, 4 to 1024 places at a time. If memory is refused an error is thrown and the old entries stay (Medium: the handler at run time); that it ends the game is Medium (SESSION-440, High / Medium).
- First game, documents page: made once per run. Each opening reads the picture or text of every document of the list again, closing frees them; a missing picture ends the program at the opening, whichever document is shown (MENU-640, High).

- First game: in a section of rows of a mission's `.ini` file (`Outposts`, `Items`, `Humans`, units) a line is passed over only when it has both `=` and `{` with `=` first. A line with `=` and no `{` is a row, with the whole text up to `;` as its name (MISSION-306, High).
- First game: kills by kind are not kept for the unused `Stats.lst`. Each player's number of killed monsters is kept, saved and shown on the character page (MISSION-307, High).
- First game campaign lists: documents and map markers refuse a second entry with the same number; side missions and the top ten do not. A doubled side mission shows one card, since only the first copy is marked (MISSION-316, High).
- First game: the table of persons has the places 0 to 255; a section that `npc.reg` lacks is an empty place. Only the search for a unit in play tests for it; dialog, portrait, map, hire and companion read through address 0 (what follows Medium) (MISSION-317, High / Medium).

- First game: a group that a script turns into an outpost's stock is counted by class and by the low byte of the row: Units first, then Humans, by sixteens of the row number. Rows 256 apart would count as one kind (Medium that such rows are met) (MISSION-321, High / Medium).

## Unread routines of the client, seventh part (first game)

- Map file unit on a border cell: moved into 8..size-9, then tested; only a taken or blocked cell removes it (ROM1, mission and multiplayer). ROM2 EN moves it too, but with Session +0x74 set a row under 12 is refused (R2-ENGINE-2094) (TERR-408, High / Medium).
- First game outcome pages, EN letters: with no Alt, V (either case) presses Victory; only small e, l press Exit, Load Game; Continue has no working letter. At opening Enter presses Victory or Exit. RU letters: Medium (MENU-656, High / Medium).
- First game: "Rating" in the unused statistics file is the hero's field for what a kill of a creature is worth. For a person it is 1% of his skill experience when he was made or last used an item, so "Best Rating" would have rows (MISSION-351, High / Medium, amended by HERO-453).

## Readings of routines without a claim, part s (first game)

- First game, key `Humans` of a mission's `.ini` file: no limit of rows. People are seated in file order after the party; one without a free cell is deleted without a message (MISSION-336, High; made again at a new seating of the party: Medium).

## Readings of routines without a claim, part t (first game)

- First game: when the world is emptied each thing leaves its list before it ends, and an end that reaches map or script tests a pointer that is 0 once these are gone. No double end was found (UNIT-916, High / Medium).
- First game: the sections of all missions' `.ini` files share one table without a limit. A replaced section stays in memory; the table ends with the session (MISSION-341, High).

The statistics array cleanup walks backward from count minus one and releases each non-null row before ending the array (MISSION-307).


## Status and outcome controls

The server console, loss page, cutscene list and win page have distinct cleanup targets. The button wrapper of table L13371 uses a fifth target. All five call cleanup before testing the low bit for deletion (MISSION-356).

## ROM1 program paths

In the map binder the first type-2 group goes to instant +0x34. Further groups and repeated players
or units share +0x3c. An Outpost takes the first instant with its group in either slot. The 16 loose
maps of the two installs, 12 distinct files, hold 11 instants and none has a group parameter, so
none is linked there. (MISSION-099)
