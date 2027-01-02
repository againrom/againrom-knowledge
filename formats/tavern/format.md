<a id="tavern--mercenary-hire--specification-partial"></a>

# Tavern mercenary selection and hire

Campaign registry lists, persistent unlocks and per-type pool counts determine
the mercenary shelf. Hiring selects complete pools by type; mission end
updates losses/recovery and clears hire flags. Actor definitions come from
[Data.bin](../databin/format.md). MERC-SHELF-002's early-display inference
is retracted: being named in a roster does not display a locked type.
— MERC-TYPE-001, MERC-SHELF-002,
MERC-HIRE-003, MERC-PRICE-004, MERC-LEVEL-005, MERC-DEATH-006

No delivery quest, gold reward or skill-training reward of a map inn was found in the direct-call and
word searches; the result is Medium (`TAVERN-046`).

In the use arm `L00196` the path for kinds 43..45 and 49..51 holds no store, message call, purse, item or
experience call of its own (High; `AI-485` reads the same path for kinds 39 and 40); the lookup helpers' effects,
a nearby second receiver and mission scripts are not excluded (Medium). The kinds are not usable, so the order
builder's one direct caller, on the `town` cursor path, issues no use order for them; computed references to the
builder and the other branches of a click on a building were not read (`TAVERN-047`).
No map building was found to be an object of the Tavern class: the exact address of the class's static object
occurs only in its init, its exit and session arms 0x37 and 0x38, which test no participants dword; a reference to a
field inside the object was not searched (`TAVERN-048`, Medium for the absence).
Of 35 kind comparisons none has an immediate of 43..45 or 49..51; 14 compare word `+0x0e` with 0x21, 0x3f or
0x40, a band that contains both kind sets, and whether the object tested there can be a Building was not read
(Medium). No purse call or traced purse write belongs to a map's inn (`TAVERN-049`, Medium).

First game: an errand of the tavern does not end when a network player leaves. The program's own campaign record keeps errands and the departure writes none. The leaver's units go; the map's own units, script and marks stay. No way for a network player to take an errand was found, at the town's inn or at a map's (SESS-572, High / Medium).

The multiplayer tavern path remains Unknown. The flat price 450 needs the value 2
in the flag of the CD check, and no store of 2 was found: the nine direct stores write 1
or 0 (`TAVERN-089`, Medium for "never"). Room drawing is specified by [TOWN](../town/format.md).

## Entry and saved Player prerequisites

The located campaign helper sends command 37 before computed tavern activation.
Its reached server arm resolves the command key against signed Player+04 and
exits without stock construction on a miss. A match reaches the stock handler's
refund: wrapped 32-bit addition to Player+38, followed by event67 even when the
refund is zero, before the old roster is inspected. This is a local static
order. Earlier UI/transport effects, actual client key and absolute first
runtime consumer remain Unknown. (SAV-918)

Saved Player slot and colour values alone do not identify a failing tavern
operation or establish the native construction prerequisites. — SAV-920

<a id="at-a-glance"></a>

## Structure

```
type t            1..15, the [npc<t>] section number and the MercenaryCount subscript
                  t = 1,2  -> Unit  "Catapult", "Ballista"
                  t = 3..15 -> Human "NPC%02d_%d" % (t, level(mission))
pool[t]           campaign record +0x5c, fifteen u16; starts at [General] MercenaryCount[t-1];
                  written to a save and restored from one
hired[t]          0/1; persists in a save between a hire and mission end (SAV-614, SAV-615),
                  cleared at the end of every mission, so a town save made after it
                  holds zeros (SAV-1798)
enabled           a set of t, grows only, from [Mission<n>] EnableMercenary on completion
shelf(mission)    { t in [Mission<mission>] Mercenaries : t in enabled and pool[t] > 0 }
cost(t, mission)  (PriceA[t] + pool[t] * PriceB[t]) * unitPrice(mission)
level(mission)    m10..m50 -> 1   m60..m90 -> 2   m100..m120 -> 3   m130..m150 -> 4
unitPrice(m)      m30..m150 -> 10 15 20 40 60 80 100 600 800 1000 6000 8000 10000
                  anything else -> 0
```

<a id="the-type-space"></a>

## Type identity

There are fifteen mercenary types and they are one index space shared by four files:
`[General] MercenaryCount`'s fifteen elements, `npc.reg`'s `[npc<t>]` sections, the runtime
object's own byte (`CUnit +0x15b` on the client, the server object's `+0x14c`), and the
`Data.bin` template name. Two of the fifteen ship empty — `MercenaryCount` is 0, no `PriceA` /
`PriceB`, no mission offers them, none unlocks them.

A consumer implementing this needs no separate "mercenary table": the type id **is** the npc
id, and `MercenaryCount[t-1]` **is** the headcount.

<a id="what-the-tavern-shows"></a>

## Shelf filters

Three independent gates, in this order:

1. `[Mission<n>] Mercenaries` — the mission's shelf, a list of type ids. Reloaded whenever the
   main mission record loads, so the town shows the *upcoming* mission's shelf (the record has
   already advanced when the party comes home — `SHOP-TOWN-022`). The shop's shelves are
   rebuilt on the same homecoming, which, read from the code, drops an item sold on a mission's shop page (`SHOP-195`, Medium).
2. the **enabled** set — a permanent accumulation of every `EnableMercenary` element of every
   mission the player has *completed*. Never cleared short of a new campaign.
3. `pool[t] > 0`.

**A `Mercenaries` key may *name* a type that is not enabled yet, and then the tavern does not
show it at all** — the filter runs before the list is built. The shipped campaign does exactly
that for four types, whose unlocks are the reward for side missions 41, 71, 111 and 121:

```
type   named by Mercenaries from   unlocked by   next forward-main-ladder checkpoint
 10    mission 40                  mission 41    mission 50
  8    mission 70                  mission 71    mission 80
  1    missions 10, 20, 110        mission 111   mission 120
  5    mission 120                 mission 121   mission 130
```

A consumer must therefore keep the two apart: *named by this mission* and *hireable in this
mission's town* are different sets, and only the second is what the player sees. The right-hand
column is a forward-main-ladder checkpoint, not an earliest possible chapter.
On the read ordinary side-completion route the current main record is kept,
so the next tavern activation can show type 10 after mission 41 in chapter 40,
type 8 after 71 in 70, type 1 after 111 in 110 and type 5 after 121 in 120,
provided its pool is positive. This composition is Medium; native timing
remains open. — TAVERN-UNLOCK-043. MERC-SHELF-002 is amended
for this former within-chapter Unknown. Every win arm unlocks before it routes,
except the last-mission arm, which unlocks nothing. After mission 10
`AutoGetMission` leads straight to mission 20, so the first inn that can offer
its nine types is the one after mission 20. — TAVERN-106
Side mission 41 adds type 10: chapter 40 then offers 14, 6 and 10, chapter 50 offers 14, 6, 10 and 13. (TAVERN-UNLOCK-043)

Mission 20 is a useful boundary case. Its record names type 1, but type 1 is not enabled until
side mission 111, so the mission-20 shelf is empty. The next main mission, 30, names type 14;
type 14 was enabled by mission 10 and has a positive pool, so it appears. Its level-1 constructor
uses `Humans[58] NPC14_1`, the same template and equipment as three map actors transferred and then
culled in mission 20. Those map actors do enter the client bit-4 bucket read by the live tally, but
their server and client mercenary-type bytes remain zero and the tally matches only types 1..15, so
they increment no pool slot. The agreement is template reuse, not conversion or identity
persistence (`PARTY-M20-032`).

A Human template key does not establish that an actor was hired. Mission 20
can transfer template 58 (`NPC14_1`) while its tavern has no eligible type-14
shelf. Side mission 41 directly places template 54 (`NPC10_1`) under the
Player's group; this does not enable type 10 or make those actors hires.
Use mission identity, the actual mercenary-type byte and the unlock/pool
relations. — PARTY-M20-032, SAV-623, SAV-624, SAV-625, SAV-626, SAV-627

## Hiring

The hire button toggles `hired[t]`, one flag per **type**. Leaving the inn sends the vector
`pool[t] * hired[t]` for `t = 1..15` together with the mission number, and the simulation
spawns that many of each type. **There is no way to hire one man of a type with four.**

Money is checked locally against `player.money − Σ cost(t) over already-hired t`, and is
actually debited once, on the simulation side, as the spawn runs. A hire never survives past
the mission it was made for.

<a id="the-price"></a>

## Price

```
cost(t, mission) = (PriceA[t] + n * PriceB[t]) * unitPrice(mission)
```

`n` is the number actually taken, which for a hire is the whole pool. `PriceA` is the constant
term, `PriceB` the per-head term; the five pool-1 types all ship `PriceB = 0`. `unitPrice`
depends on the **mission number only** — the type id is passed to the routine and never read.

## Levels

A mercenary's level is a step function of the mission number, and it selects a **different**
`Data.bin` template (`NPC03_1` … `NPC15_4`), not a scaling of one. All sixty names ship,
including the four for each of the two empty types, because the town roster builder constructs
every type unconditionally.

## Death and recovery

In ROM1 EN and RU the client counts its own stage-zero units before the cull.
A unit with bit 0 of `+0x18c` takes the first list. Of the rest, only those
with bit 4 enter the list used for the tally. Bit 1 splits this list for
other counts. Each matching `+0x15b` in 1..15 adds one to that type’s word.
A zero byte adds nothing, even on a placed Human with a hire template.
(`PARTY-FLAG-003` as amended, `PARTY-M20-032`, `PARTY-106`)

On fresh drawables, classes below 26 get bit 4. A surviving NPC hire
contributes one. Catapult and Ballista have classes 26 and 27 and contribute
zero even before LOAD. The type arrives separately under mask `0x40000000`
when nonzero on the full owner update. An omitted byte leaves the initial
zero or an existing value. These branch results are High. Their application
through a win is Medium because delivery and intervening writes were not
observed. (`PARTY-106`)

Only the class rule sets bit 4 on a fresh mission drawable. A separate
speaker can get the bit and a copy can inherit it. No other direct flag
store examined introduces it (High for the 45 stores, Medium for excluding
other writes). (`PARTY-106`)

```
for t in 1..15:
    if hired[t]:
        pool[t] = tally[t]
    else if pool[t] < cap[t]:
        pool[t] += 1
clear all 15 hire flags
```

The hired actors leave the party. A squad wiped out at full strength takes
as many missions to recover as it lost men. It gains one man per mission
only while left at home. Hiring it again stops recovery for that mission.
(`MERC-DEATH-006`, `PARTY-MERC-007` as amended)

After a win with a hired Catapult or Ballista, even a surviving engine
leaves its pool at zero. Its type disappears from the shelf. The next
mission end without it restores one engine. The type can appear again
where the roster and unlock allow it (Medium in play). All 242 original
campaign records have both siege pools at their caps. None shows a flag
cleared after a known siege hire, so the files do not test this outcome.
(`PARTY-106`, `MERC-POOL-011`)

## Pool storage and persistence

The pool is one fifteen-element `CWordArray` inside the campaign record at `+0x5c`
(`m_pData +0x60`, `m_nSize +0x64`). The shelf filter and the inn's count/price preview read
the same element of it, `m_pData[t-1]`; the preview also reads the pristine array beside it
(`+0x70`, `m_pData +0x74`) into a second value, so the inn holds both the current and the
full headcount and prices on the first. The server's own per-head factor is a different
storage: an element of the command `0x38` vector, whose contents are `pool[t] * hired[t]`.
— MERC-POOL-011, MERC-HIRE-003

Nothing inside the tavern writes the pool. Hire and dismiss set and clear one dword in the
hire-flag array at `+0x84` and touch nothing else. The stored headcounts change at three
events — the record reset, which copies `[General] MercenaryCount` onto them; mission end;
and a LOAD — and the array's storage is additionally created at record construction and
released at record destruction. Neither reader range-checks its subscript against `m_nSize`.
— MERC-POOL-012

A SAVE writes the pool as one count taken from the working array's `m_nSize`, then both
arrays' payloads under that same count, so the two can never carry different lengths on the
wire. A LOAD sizes both arrays from the document's own count and reads both payloads out of
the document. No load path re-reads `MercenaryCount` and no constructor supplies a default,
so a loaded pool survives unchanged — including one that disagrees with the registry — and a
serialized count of 0 loads as two empty arrays that nothing repopulates. — SAV-1084, SAV-1085

## Bio text and voice

Each mercenary type's flavor bio lives at `main.res::text/inn/mercenary/npc<NN>.txt`, with voice
at `speech.res::inn/mercenary/npc<NN>p<N>.wav`. Over this experiment's three data roots (EN, RU
and a fourth, owner-supplied pre-release snapshot), the fourteen `inn/mercenary` text files ship on
all three alike — 0 asymmetric — but voice does not: most `inn/mercenary/*.wav` parts are EN/RU-only,
two differ EN-vs-RU inside the same bio, and where the pre-release root does carry mercenary voice its
byte size matches EN's exactly rather than RU's (`TAVERN-MERCVOICE-008`). Thirteen of the fourteen are
type bios, for types 1..10, 12, 13 and 14; the fourteenth, `npc35`, is the town gate line
(`TAVERN-BUTTON-020`). The npc35 panel has one pager button; show starts the
voice, and the next pager call stops it, including the last-page press. While it
is up the town gets no pointer message (`TOWN-715`). A
missing node takes the exception path without building a panel; native error
text remains Unknown. (`TOWN-484`, partially retracted: its press outside the
button)

In one EN run no pointer message arrived after the shop closed until the mouse moved: the town showed no hover, and
the guards did not step in the 5.4 s in which their words were read; the first 1 px move gave both (TOWN-750, Medium).

## Roster progress and selected-entry prerequisites

Command37 constructs types 1..15 independently of the eligible shelf. Its
fixed construction loops and empty-old-group conditional return do not prove
all constructors or callbacks complete. A missing owner group differs from a
valid empty group; cleanup needs a finite live chain. Identifier allocation
has an unbounded first dword scan, and null actor allocation can reach an
unchecked type store. Ordinary reach of those controls remains Unknown.
(SAV-926, SAV-927)

The client eligible collector can return empty. It still walks a nonempty
document map, so coherent buckets and acyclic stable chains matter even when
no type is eligible. Matching a supplied type does not validate its type-1
pool index. (SAV-928)

Activation copies the mercenary pointers, setting selection to 0 for nonzero
count and -1 for zero. The separate NPC list supplies no fallback selection in
that loop. Caption and price refresh admit -1 through signed upper-bound-only
checks; the local zero-storage controls read data[-1]. Preserving that state
through the complete intervening UI/resource work is Medium, and a later
selection write remains a live alternative. (SAV-929)

The separate party list must contain an entry marked with bit 0x20. Its helper
returns -1 if no marked entry exists; activation uses that index without an
absent-selection guard. Nonempty mercenary stock does not supply this party
prerequisite. (SAV-930)

A saved eligible set does not establish successful stock construction, list
activation or full click completion. The original first failing operation
across those paths remains Unknown. — SAV-931, SAV-932

## Roster presentation

The roster lists mercenary cells first, then one talk-only cell per `InnNPC`
element in array order at position `mercCount + j`. List position `i` is rect
`i` of the grid [TOWN](../town/format.md#tavern-roster-grid-and-number-grouping)
specifies. — TOWN-467, TOWN-468, SAV-1112

No title of the room was found, as text or in a picture; the same holds for the shop
and the school (Medium). — MENU-367

The mercenary cells are the live `CUnit` stock in the order of the document
actor-map walk: buckets from index 0, each chain from its head, with head
insertion keyed by `(id & 0xffff) >> 4`. The `Mercenaries` list, the unlock
list and the pools decide membership only, not order. A save stores none of
the stock ids that fix the order: tavern entry sends the command that rebuilds
types 1..15 in fixed type order after any load. Where the id-block split falls
is fitted to one original screenshot and is Medium. — TAVERN-ORDER-015,
SAV-1111, MERC-CMD-007, SAV-918, SAV-926

| cell kind | background | sheet | text | animation |
|---|---|---|---|---|
| mercenary | `manback.bmp` | `Unit<type>` | grouped price at the top, `working/pristine` pool at the bottom; a glyph when the type is hired | selected cell only |
| talk-only | `ManBackTalk.bmp` | `HeroMage` or `HeroFighter` for a Hero object, else `Unit<+0x15b>` | none | selected cell only |

The selected cell steps `(frame+1) % frameCount` when more than 125 ms have
passed on one global clock both loops reset; other cells hold their frame.
While the selection is −1, which activation stores when no mercenary is
eligible, neither loop draws any cell. — TOWN-468 A talk object is the
live actor passing the npc section's `Flags` terms, or else a synthesised
object whose `+0x15b` is the npc id. A synthesised non-Hero candidate without a
shipped `Unit<id>` sheet aborts the original with a fatal load message.
— TAVERN-TALKPIC-016 npc90 and npc59 are the shipped candidates in that position.
The inn builds stock units of types 1..15 before the talk list, with client
stage 0, and the stock units of type 10 and type 8 pass every term, so these cells
draw `Unit10` and `Unit8`. That no other Human non-hero unit matches earlier
is Medium; a party hero cannot match.
— TAVERN-101
After a town LOAD too, NPC10_1 gives picture and statistics of npc90 and NPC08_2 those of npc59. (TAVERN-101)

A mercenary not yet hired uses the same `Unit<id>` sheet as a hired one. In the cell the hired flag only adds text 257. The
middle button and a double click on a talk cell open the talk through one routine. — TAVERN-113

Selecting a talk-only cell shows statistics in the left panel only when the
object's `+0x18c` bit `0x40` is clear. A synthesised object is created with
`0x48`, so it shows no statistics; a live actor's class flags clear the bit.
That the bit survives the object's lifetime is Medium. Below the panel a
synthesised `Hero` or `Human` object shows its composed face figure; one with
neither, npc2 in the shipped campaign, takes the `infowindow` picture arm, and
which picture it shows is Unknown. — TAVERN-TALKSTATS-017

The picture of a hired and of a talk-only selection is one 160x240 draw at panel left + 11, top + 240. — TAVERN-065

The `Platoon` term compares the npc id with the unit's mercenary type. npc2 is type 2, `Ballista`, so a Ballista the client
knows answers it in place of a synthesised object (Medium). — TAVERN-066

The shared card's SPELLCASTER flag is `main.txt[190]`. It requires a non-hero
drawable (`+0x18c & 1 == 0`), a nonzero received spell-mask dword `+0x1c`
and disclosure selector exactly 7. The flag is a separate row below skills;
it is not part of the unit name and is not a direct mage-bit or mana test.
— TEXT-135

In the read stock construction path, the mission selects an `NPCxx_k` Human
template. Positive maximum mana opens book construction; parameter 25 selects
spell ids 1..28. The sender derives a mask from occupied book slots and the
client's masked receive writes drawable `+0x1c`; its base constructor starts
that dword at zero. The read teaching path conditionally adds a missing spell
to an existing book and requests an update on every pass, including with no
book or an already known spell. A loaded campaign can select a template; it
is not a direct copy of this dword on the fresh-stock path. The complete lifetime writer set and
intervening updates are Medium, with pointer aliases and bulk copies open.
— TAVERN-035

The writers found are the same two (`TAVERN-035`); aliases and bulk copies were not excluded, and no census of
`+0x140` writers for creatures was run. The sender packs the mask only when the actor
has a book at `+0x140` and the call's mask holds bit `0x400000`; a creature, whose book pointer Unit initialization
zeroes, gets no packed mask and its drawable keeps the constructor zero. Of the 51 call sites of the sender, 25 push
an immediate holding that bit among the 8 preceding instructions (not matched to the mask argument), 17 only
immediates without it and 9 no immediate other than 0 (Medium). — UNIT-231

The same receiver arm then zeroes drawable `+0x18` and, for a drawable of the local player only, ORs one table entry
per known spell into it, the mask the book strip folds. — AI-1358

Among 16 inspected EN card states, the two mercenary mages show SPELLCASTER
and 14 other cards do not. Template masks predict the two positive cards;
Reniesta's hero branch predicts no flag even though her mask is unread.
These are visible readings plus Medium template/object reconciliation, not
native memory measurements. The shots do not separate the nonzero-mask rule
from positive maximum mana or a mage class: neither a positive-mana/zero-mask
nor a zero-mana/nonzero-mask case is present. The rule's High comes from
TEXT-135's code. Unselected roster cells remain untested.
— TAVERN-036

The raw linear `.text` decode (554,699 instructions, 23 bytes skipped) found
no second direct caption-slot site. Another indirect or image-based caption
path remains Unknown. — TEXT-136

## Roster and button clicks

A click on an occupied roster cell selects it and refreshes the first button
caption. Only occupied cells are tested, mercenary cells first. A double click
on a mercenary cell hires or dismisses its type, and on a talk-only cell opens
its talk dialogue. With the tip popup absent, figure presses reach the
roster's occupied-cell test:
with 18 cells, none of the candle's pixels select, 5456 of the cauldron's
15120 and 13680 of the tender's 38160 select. Other figure pixels pass the
press and release without a message, dialogue, sound or state write. These
counts use painter rectangles, not opaque masks, and assume no capture child.
With the tip popup shown, list/body passes down below, checkbox consumes down
and writes the tips flag, and Close consumes down and can post `45ah` on release
inside. Checkbox overlaps 320 candle and 1728 tender pixels; Close overlaps
1224 tender and 216 cauldron pixels. These known actions lie outside every
roster cell. — TAVERN-CLICK-019, TAVERN-FIGURE-021, TOWN-480

The button column has three rectangles that act on release over the pressed
one. The upper hires or dismisses the selected mercenary and does nothing for a
talk-only cell. The middle opens the bio dialogue `inn\mercenary\npc<NN>` for a
mercenary cell, where `NN` is the type, or the talk dialogue for a talk-only
cell. The lower leaves the tavern and returns to the town view. The talk
dialogue is `inn\NPC\npc<NN>m<M>`, with `M` from `InnMission` or, when that
entry is 0, the live main mission. The roster's double-click slot runs the
occupied-cell test before its hire/dismiss/talk action; native delivery and
hover capture remain Unknown. — TAVERN-BUTTON-020, TAVERN-CLICK-019,
TAVERN-FIGURE-021

## Pending mission identities

A nonzero heard `InnMission` value is appended to the inn view's dword array
at `+0x110`, whose data and count are `+0x114` and `+0x118`. The append routine
grows the array and stores at the old count, with no mission-identity comparison.
Repeating a heard identity therefore retains two pending entries. The exit
commit visits every entry in order and calls campaign registration for each,
including repeats. A zero offer opens its dialogue without appending. Native
event ordering and reentry remain Unknown. — TAVERN-023

Each registration removes the first matching InnMission/InnNPC pair. A second
registration searches the remaining offers again, so offer-array multiplicity
and pending-array multiplicity are separate. An already-current main identity
takes a setter equality arm without reloading the mission. Side registration
finds the first matching campaign record; its announce flag is latched to 1.
The offered-mission consumer walks flagged campaign records, not the inn
pending array. — TAVERN-024

The journal insertion routine separately compares identities and skips an
identity already present. That guard does not deduplicate the pending array or
the commit calls. Complete reward effects, preexisting duplicate campaign
records, outside aliases and native interleaving remain Unknown. — TAVERN-024

## Refusals, sound slots and message-line boundary

The tavern, school, shop and town routines read post no message line. Hire
refusal requests sound slot `+a0`; success uses `+98`, dismiss `+9c`, helper
`+a8` (`Helper.wav`), exit `+b0` (`Out.wav`) and talk `+b4` (`Talk.wav`).
The two read training refusal conditions are silent. The imported Sleep
calls belong to four network owners; the shipped text search found no tavern
Sleep action. These are bounded searches and instruction-level sound requests,
not observations of native playback or every indirect caller.
(`TAVERN-LINES-022`)

Slot files and request events:

| slot | file | requested when |
|---|---|---|
| `+a4` | `SFX\Town\Inn\enter.wav` | once per enter; the enter opens no dialogue |
| `+90` | `SFX\Town\Inn\water.wav` | room slot `+2c`, repeat 1 |
| `+a8` | `SFX\Town\Inn\Helper.wav` | press of a roster cell, and the previous and next steppers; the double click repeats the press; that both cell kinds reach it is Medium (cell test unread) |
| `+b0` | `SFX\Out.wav` | press of the lower button; its release and Escape request nothing in the bodies read |
| `+a0` | `SFX\Town\Shop\nofit.wav` | hire with too little money |
| `+98` | `SFX\Add.wav` | hire after the hire command |
| `+9c` | `SFX\NoAdd.wav` | dismiss after the dismiss command |
| `+b4` | `SFX\Talk.wav` | requested after builder `R0695` returns, for the talk or bio dialogue |

Every request uses effects volume and priority 128 and is skipped while the
sample plays. Presses of the upper and middle buttons request nothing in the bodies read; the
lower-button hit test, the builder's callee `R0361` and virtual callees are unread, which
keeps these absences and the order of `Talk.wav` Medium. The tip popup's sounds are the town page's. (`TAVERN-027`, `TAVERN-028`)

No table or immediate in the image holds the address of either message-line post, and no tavern routine calls one directly;
an address computed at run time is not excluded (Medium). No Sleep action was found in the tavern handlers read (Medium).
— TAVERN-078, TAVERN-LINES-022

In one EN run a refused purchase, training step and hire entered neither message-line post; pictures 0.7 s (purchase,
hire) and 10.5 s (training) later showed no text, and the shop panel already showed the negative total (SHOP-275,
Medium).

## Group allocation on hire

The command-0x38 handler creates one fresh Player Group per nonzero hired type,
then appends every new actor of that type to it. A mixed vector creates as many
Groups as it has positive type counts. Catapult and Ballista use Unit constructors
and the same Group insertion suffix as the Human types. These are successful
local allocation/insertion rules; failure and later callbacks remain Unknown.
— PARTY-040


## Hire commit and rebuild refund

The read handler commits Group creation, ownership and membership before one
debit. Rebuild credits the last tracked cost before detaching marked mercenaries.
The local detach paths contain no explicit empty-Group deletion arm; retention
through flat destruction and event callbacks is Medium. — PARTY-041, PARTY-043

Entry sends rebuild before activation; exit sends hire before closing. A
same-visit undo control and its runtime delivery remain Unknown. The command
refund alone does not establish that UI operation. — PARTY-043

The server hires by the row numbers of the message (first game). It does not look at the list of men it offered, the offer of the
mission or the purse. A row past the price table is read from the memory behind it (effect Medium). Its list has 16 places: 0 empty,
1 and 2 the engines, 3 to 15 the men. — TAVERN-166

## Allocation and one-stay boundaries

Stock refresh constructs types 1..15 in ascending type order and explicitly
takes the lowest clear bitmap bit after each constructor. Roster cells follow
ascending actor-map buckets and head-first chains, not authored type order.
The bucket is ((id & 0xffff) >> 4) modulo the map's stored bucket count; IDs
can wrap from the last bucket to the first. Exact first IDs after LOAD depend
on the restored bitmap, removed typed actors and intervening construction.
The composed rule is Medium; a universal concrete order is not established.
— TAVERN-ORDER-038

The id bitmap is cleared when a world is constructed, as a new campaign does, and at LOAD. A mission's start or end does
not clear it in a campaign; other session starts construct a world and do. Each tavern entry marks 15 stock ids, and no
release of them was found: the hire commit on exit deletes the stock (Medium: the actor destructors are unread). Only the hired men's ids are released, at the next
entry. Exact ids at a given entry remain Unknown. — TAVERN-077

Read hire/dismiss changes a type flag. Talk retains the pair until exit commits
its heard mission; the next activation reads the shortened pairs. Activation
rebuilds the roster and clears the view's pending heard array. Native re-entry
and SAVE requested before the exit/commit remain Unknown.
— TAVERN-STAY-039, TAVERN-ACCEPT-041

The named local hire bodies compare money with squad price and check unlock
membership. No explicit party-headcount comparison occurs in those bodies or
the read spawn loop, nor on the page before them or in the list appends (High).
No ceiling on the party's size was found (Medium: indirect routes). — TAVERN-LIMIT-040

A price above the purse does not disable or dim the Hire button: paint and press compare no price. The release does, and plays the refusal
sound. — SHOP-322

The complete fresh campaign table contains 22 paired cells per root over all
24 mission sections: 12 npc ids, 19 nonzero offers and 3 zero offers. Each
addressed conversation ships. A loaded shortened array is not the fresh table,
and selection/actor/sprite construction still gates visible drawing. Main
record load replaces the pairs before aging side records; arbitrary same-chapter
record deletion and the full native lifetime table remain open.
— TAVERN-PEOPLE-044, TOWN-569

The shared constructed-panel rule applies when a readable bio has no accepted
first page. Missing-resource presentation is a separate Unknown: the payload
loader ignores the open return before asking for length. — TAVERN-BIO-042

Both roots have the same executable and campaign registry payload. Localized
archives differ, with seven unaddressed RU NPC dialogue nodes. Equal code
does not settle the remaining native behavior or voice. — TAVERN-ROOTS-045

The client gate `R0240` (one route) lets a unit read a spell book only when it is a unit of the local player whose client flag word has the mage bit `0x2` and whose
received known-spell mask `+0x1c` lacks the book's spell; the read is command `0x22`, the server's item use deletes the
book, and a spell already known is not taught again (`ITEM-353`, repeated-read outcome Medium).
Of two copies of a new book one remains, one second apart or in quick succession; only two releases inside one pacer step use up both. (ITEM-353)

A hired or map-placed person of a class below 0x1a is drawn with the class of its type word, not from its equipment. The spawn body tests only a
nonzero count per element, neither shelf, unlock list nor a head limit; those bound the offer in the inn view, and the hire also
compares the money with the price. — UNIT-361

Hired squads 8 and 9 are mounted: their rows have type 0x15 and 0x13, which add 10 to the speed. Squad 8 has a computed speed of 28, or 27 at
level 4 through its load; squad 9 has 29. The lancers placed on map 71 have 28. (`TAVERN-090`, Medium for the load)

EN run: with one kind of mercenary the inn's order is the same at each entry. With two kinds the first entry after mission 30 shows clubmen, archers and every
later entry of that stay archers, clubmen. — TAVERN-149 (Medium)

EN run: a town SAVE made before the inn, after a mission won with three hired men, loads with the men gone and on offer again. Entering and leaving the inn
changes no gold. — TAVERN-150 (High / Medium)

- First game: with no earlier inn visit, LOAD or companion the stock after mission 10 has ids 2 to 16 (from the code, no file shows a stock; the inn after mission 10 and the numbers: Medium). A Building frees its id, an undecayed actor does not (TAVERN-153, High / Medium, amending TAVERN-077 and TAVERN-ORDER-038).
- First game: no found code sends or posts 0x200. The one game `SetCursorPos`, `L25035`, runs only after a received 0x200, and no found call on the town's idle path moves a window or the pointer. A late one is Windows' own (Medium) (TOWN-826, High / Medium, amending TOWN-750).

- First game, buttons of the Shop and the Inn: with the button held only the pressed one can be lit. In the panel, off it, all are dark; back on it, lit again. Entering another area of the page (for the Inn, any place outside the panel) forgets the press; a release there does nothing (Medium) (SHOP-387, High / Medium).
- First game, Inn figure window: the picture goes into a fixed table of 160 by 240 cells and its size is not tested. A file of more than 38,400 pixels is written past the table's end (effect Medium), one with fewer leaves old cells. All 167 shipped pictures are 160 by 240 (TAVERN-196, High / Medium).
- First game, Inn: its windows are made once per run; at each entry pictures, sounds and lists are made anew and the first cell is chosen. The last figure picture stays with its name (Medium) (TAVERN-197, High / Medium).
- First game: a side mission's record gives -1 as its number. The roster message, the hire message, the road on the world map, the talk in the Inn, the next main mission, the end of a mission and one arm of the drawable's state sync ask the campaign record, so they get the main mission's number also while a side mission is selected; no caller that asks a side mission was found (Medium) (MISSION-296, High / Medium).

## Unread routines of the client, sixth part (first game)

- First game: without a capture a pointer event goes to the first child whose area holds the point and to no second one, even after 0. The owner's handler comes next, so the map scrolls under the pack while the right button is held (MENU-636, High).

## Readings of routines without a claim, part t (first game)

- First game: nine Humans rows hold -1 with mana 70, none of them on an installed map (MAGIC-1164, High). The inn can offer one, NPC05_3, at main mission 120: a mage with all 28 spells and skills of 0 (MAGIC-1164, Medium).
- First game, hire list: the 15 units shown are made for the visit and stand in no list of the world. The hire or the building's end deletes them; a repeated list request before that leaves them in memory. Their 15 thing numbers come back only with the next game or a LOAD (TAVERN-241, High).

The figure panel installs its own table before preparing its two picture buffers (TAVERN-196).

The inn formats the working count over the full count and prints the price separately as a signed decimal (MERC-POOL-011).

## ROM1 program paths

The page's hire button reads one flag per squad type: set, it dismisses; clear, it tests the purse
and hires. Neither the page nor the hire routine nor the appends compare a head count (High). Each
squad on offer can be hired once a visit while the money lasts; no other test was found (Medium).
(TAVERN-LIMIT-040)

For the refund on rebuild, see the [related rule](../sav/groups.md#rom1-program-paths) (PARTY-043).
