# Spell objects and casting

[Reference](format.md)

## Arithmetic

`ftol` truncates toward zero (`R0279`, rounding-control 11); `IDIV` truncates toward zero.
`rand(n)` is `R0861`. For spell byte bounds it maps the CRT 15-bit draw
r to `floor(r*(n+1)/32768)` on `[0,n]` inclusive. Bound zero returns zero
without a draw. Exactly equal buckets require n+1 to divide 32768; a shared
CRT stream can have preceding consumers. — MAGIC-284, MAGIC-301

The effect dispatcher zeroes a speed modifier above 24 before each arm, and protection arms
floor their modifier word at 0; no arm caps it. — MAGIC-476

The modifier protections reach a live block only through the fold at creation and the Human derive;
a monster's live resistance does not change under a protection spell (Medium). — MAGIC-484

The x87 precision at the fill is not established; if it is PC53, 10 of the 909 book damage cells
differ from exact arithmetic (Medium for the precision). — MAGIC-481

The image requests 53-bit precision at startup (the dispatcher `R0803` calls `L03697`, whose chain loads the merged word at `L20151`). Read: the setter, three reloads of 0x27F, the merge helper, the chop pair and the `fninit` entry; four of the 20 merge-helper sites hold 64-bit with a restore site; 2 `fldenv`, 2 `frstor`, most other `fldcw` and 16 merge-helper sites are unread, so 53-bit at the fill is not established against the loader, a library or an unrestored exit (Medium). — MAGIC-572

Runtime `Data.bin` column *i* is title *i+1* throughout.

## Spell definitions

Direct-damage effect delivery to a Building differs from a physical actor action:
`R0564` selects the Building resolver, subtracts from word `+0x42`, clamps a
negative result to zero and notifies only for positive damage. The physical Building
strike does not clamp and has a different notification predicate. The shared resolver
does not make the two delivery paths interchangeable (`UNIT-STRUCTDELIVERY-065`). This
does not establish every spell's Building admission or area-effect multiplicity.

`World\Data\Data.bin` group **H spells** ships **28** rows, indices 1..28. `rom.exe` carries the
same names as a 29-entry array at `L05034` whose entry 0 is `unused_spell_0`; the names agree
and the ID is the array index. Spell 0 is refused at every entrance.

```
 1 Fire Arrow            2 Fire Ball             3 Wall of Fire        4 Fire Sacrifice
 5 Protection from Fire  6 Heal                  7 Freezing Cloud      8 Poison Cloud
 9 Acid Stream          10 Protection from Water 11 Drain Life        12 Light
13 Lightning            14 Prismatic Spray      15 Invisibility      16 Protection from Air
17 Darkness             18 Shield               19 Wall of Earth     20 Stone Curse
21 Meteor Storm         22 Protection from Earth 23 Bless            24 Haste
25 Control Spirit       26 Teleport             27 Curse             28 Slow
```

The columns the cast path reads, by runtime index (title in quotes):

| idx | title | used for |
|---|---|---|
| 0 | `Complication Level` | added when cast state `0x0d`/`0x0e` still has a non-null `actor+0x64` Spell at recovery; weapon-diverted casts clear it first |
| 1 | `Mana Cost` | the whole cost, cached at `spell+0x0c` |
| 2 | `Sphere` | the school, 1..5 = Fire/Water/Air/Earth/Astral — also the damage kind |
| 5 | `Delivery System` | 1 = attach now, 2 = a flying missile |
| 6 | `Max Range` | cached at `spell+0x09`, then raised by the power |
| 7 | `Spell Effect Speed` | the missile's speed; the delay is `distance / speed` |
| 8 | `Distribution system` | 1 = a point effect on one unit, else an area effect |
| 9 | `Radius, Length/2` | the area effect's size |
| 11 | `Area Effect Duaration` | the fallback duration when `Spell Duration` is 0 |
| 14 | `Spell Duration` | the duration in game seconds, ×16 for ticks |
| 16, 17 | `damageMin`, `damageMax` | the damage pair, scaled by the power |
| 18 | `Defensive` | cached at `spell+0x0a` as `(value == 1)` |

## Spell objects and spellbooks

```
Spell        0x14 bytes, vtable L05044
  +0x00  vtable
  +0x04  pointer to the Data.bin Spells row   (restored from the id on load)
  +0x08  u8   spell id 1..28
  +0x09  u8   stored cast range -- initialized from Max Range; updated by R0904 -> R0625;
              restored by LOAD; in the EN LOADs measured, rewritten at the first sub-tick
              (MAGIC-420)
  +0x0a  u8   Defensive
  +0x0c  u16  Mana Cost
  +0x0e  u8   per-cast scratch: damage base
  +0x0f  u8   per-cast scratch: damage spread
  +0x10  u16  per-cast scratch: duration times 16 -- no routine that takes a Spell* reads it
              (each arm that needs a duration recomputes it from the column; over those
              twelve routines the only `word ptr [reg + 0x10]` is a stack argument); the
              spellbook hover fold reads it from a record (TEXT-096, partially retracted
              only for universal popup/cast equality).
Serialize stores +0x08, +0x09, +0x0a as bytes and +0x0c as a word. Nothing else.

Spellbook    0x1c bytes, at actor+0x140
  +0x00  vtable
  +0x04  CObArray (0x14 B) SUBSCRIPTED BY SPELL ID; a null element means "not known"
  +0x18  int, the id of the last successful lookup
```

Learning a spell is the effect kind `teachSpell` (42) and nothing else: with no book it does
nothing, with the id already present it does nothing, otherwise it constructs `Spell(id)` and
stores it at `book[id]`, then sets `actor+0x150 |= 0x400000`. Allocating a book sets `actor+0x4c`
bit 1, and bit 2 — the mage bit — when the actor has a nonzero `manaMax`.

## Spell power

```
power = clamp( skill[Sphere] + Mind - 30, 0, 100 )       skill[] is actor+0xa8 + 2i
      = the item's castSpell effect +0x42                when casting from an item -- UNCLAMPED
f     = power/30 + 1

damage pair   base   = ftol( damageMin * f )   ONLY when the column is > 0, else 0
              spread = ftol( damageMax * f ) - base    ditto -- a SPREAD, not a maximum
              so a -1 column scores 0, which is what lets a spell reach its own arm at all
duration      ftol( 1.025^power * SpellDuration * 16 ) ticks
              invisibility instead: min( ftol(1.05^power * 3 * 16), 65000 ) -- the literal 3,
              NOT its own SpellDuration column, which is read only as the > 0 gate
              when SpellDuration is 0: (AreaEffectDuaration << 4) + (power << 4)/10
cast range    MaxRange + power/30       (Teleport: MaxRange + power/3)
              ONLY when the MaxRange column is nonzero (L05191): Fire Sacrifice and
              Shield ship 0 and gain nothing at any power
spray victims min( power/20 + 2, 7 ) final victims, primary included
              This lives in R0269, whose only caller is the cast's spell-14 arm. It is
              PRISMATIC SPRAY's output-list cap, not a radius. The ten AreaEffect spells take
              their radius from the Radius column, unscaled; Prismatic secondaries instead
              come from the caster group's visibility population.
```

Mind is worth exactly as much as the school skill. **There is no `+3 × skill` to-hit term and no
`skill/5` damage-floor term for a spell** — the weapon-skill terms of [HERO](../hero/format.md) step 11 have no
counterpart here, and a spell's damage never passes the to-hit roll at all.

**The domain, and the one place the clamp is missing.** Both terms are hard-bounded: a school skill
is clamped to `[0,100]` twice in the derive and a stat is clamped to 100 by every effect arm, so
`skill + Mind - 30` runs over `[-30, 170]` and **the `[0,100]` clamp binds from `skill + Mind = 130`
upward — it is reachable, not defensive**. Three routines compute the expression and they do not
agree: `Spell::Apply` and the Prismatic Spray fan clamp; `R0253` returns `max(x, 0)` as a byte
with **no upper clamp**, and its single caller uses it for the spray victim cap. That makes no observable
difference — the victim count saturates at 7 at power 100, exactly where the clamp begins, and over all
10 201 reachable `(skill, Mind)` pairs the two forms never disagree — but a consumer that clamps
everywhere is right by luck, not by construction. An untouched stat is capped at **50**
([HERO](../hero/format.md) step 0), so **without a cap-raising effect Mind contributes at most 20 points of
power**.

At the ceiling, in the integers the engine stores: `f` tops at **4.333**, so damage is 4.25×–4.33×
the `Data.bin` columns; a duration column multiplies by `1.025^100 = 11.81`; range gains at most
**3** cells and Teleport **33**; Prismatic Spray reaches **7 total victims**. Nothing overflows its store on the
shipped table — the largest damage base is 43 and spread 87 against byte fields, the largest
duration 6 312 against a `u16`.

## Cast distance and client target form

The shipped Fire Ball definition has Sphere1 and Max Range10. The resolver
initializes Spell+9 from Max Range; the ordinary power producer calculates
10+floor(clamp(skill[Sphere]+Mind-30,0,100)/30), hence 10..13. Its general
non-Teleport branch leaves a zero base unchanged. Player-command handlers
and the unit-order constructor **copy the stored Spell+9** into order+0x14,
replacing weapon reach. These copies do not prove that current power was
recomputed before the distance decision (`MAGIC-REACH-178`). The admitted
manual setters clear order+0x60 from the register their heads zero. Parent
states 0x0d/0x0e reissue kind 8/9 and reload reach from the saved Spell+9 on
each evaluation, preserving the progress byte and the zero flag. This is a stored-value reload, not a power
recalculation (`MAGIC-253`). After LOAD that byte belongs to the current power.

In the EN LOADs measured, the stored byte did not reach an order. These were
LOADs of a hero with a Spell book on the path where the resume sends the
`0x46` subtype-3 command. That command runs each listed actor's derive, and
the derive's book walk rewrote every slot's Spell+9 at the current clamped
power at the first sub-tick (`MAGIC-420`). The sender and frontend `+6bc`
were not read live; the path is inferred from the executor's return. A LOAD
with frontend `+6bc` = 3, which skips the sender, and a town LOAD remain
Unknown (`MAGIC-420`). Between LOAD and a book order, Spell+9 is written by the
derive and skill-raise book walks and by the application. The application
writes after the reach test, so its value first serves the next order. The
walk has one arm for id 26 and one for every other id (`MAGIC-422`). In five EN Teleport
casts after LOAD, including the first, order+0x14 held 3 during the approach,
where the reach is tested. The power was 6 or 7 and the SAV byte was 1
(`MAGIC-421`, `SAV-1361`). Whether another spell's reach follows the same
rule live is Medium: no non-Teleport order separated a refreshed byte from a
stale one (`MAGIC-422`). A skill raise before the first cast gives that cast the new range.

For child order8, a non-self target must first match the mover's current
facing. The typed actor predicate then uses Position cell bytes+0/+1,
fractions+4/+5 and virtual+0x1c tokenSize. For each axis:

```
centre = u16(((size + 2*cell + 511) << 7) + fraction)
gap = max(abs(centreCaster-centreTarget) - (sizeCaster+sizeTarget)*128, 0)
distance = 1 + floor(max(gapX, gapY)/256)
```

The low byte of distance must be <= order+0x14. This is a maximum-axis
footprint-gap comparison; it differs from the melee strike distance formula.
Self-target bypasses facing and distance. Success installs action0x0d with
Spell/target; failure reaches the unit approach entry (`MAGIC-REACH-179`).

Every cast ordered at a unit uses this measure: player, scroll, computer player, automatic heal and creature. A cast at a cell
and a cast of a building count whole cells. Script instants 21 and 24 and the spell of a map cell measure nothing (`MAGIC-1109`, High).

For child order9, facing comes from current Position+0/+1 to the point, but
the distance is max(abs(dx),abs(dy)) from Position+2/+3. It does not use
footprint size or fraction bytes in that metric. Success installs action0x0e
with Spell/cell; failure reaches the point approach entry. Neither selected
typed predicate nor its heading helpers reads the world or altitude. With
matching facing, centred1x1 actors and stored range10, axis and diagonal
distance10 admit and 11 fail on flat/up/down synthetic height configurations;
range11 and 13 move the boundary to 11/12 and 13/14. This is conditional on
reaching those child-order arms, not proof of unchanged whole-game casting
when height changes (`MAGIC-REACH-180`).

Ordinary Fire Ball click selection uses the **point** builder even over an
actor: selector index1 has target-type0, click adds 1, and the command remap
retains spell2. An explicit unit-target cast order therefore does not describe
the ordinary Fire Ball click. The selected spell cursor arm also has a
separate visibility-field gate: four tile words OR/masked to0xc000 retain
the cast choice; a different aggregate sets capability0x400 and changes it
to move. Mixed0x8000/0x4000 corners satisfy the aggregate, so this is not an
individual-corner visibility rule. These fragments have no caster-distance
comparison (`MAGIC-REACH-181`).

Unknown: gates between the parent AI state and these child orders; which
power snapshot the next order receives; altitude-to-client visibility and
projected screen-picking updates for a particular map; complete arrival and
native release. Existing altitude-sensitive sight evidence does not supply
that missing joined cast route. The local no-altitude result must not erase
an upstream visibility or order gate.

### Spell-weapon attack distance

A mage (`actor+0x4c & 4`) whose worn weapon carries a Spell, ordered to
attack, takes the physical pursuit path, not a cast order. Engage stores
pending 5 with stop distance `ord+0x14 = actor+0x12c`. The approach stands
at the first cell centre whose edge distance to the target is at most
`ord+0x14`; the act gate then needs the facing byte equal to the heading and
the same edge distance at most `actor+0x12c`. The action body turns the
admitted attack into cast state `0x0d` with the weapon's Spell, and the
admission and release test no distance. The Spell's Max Range (`Spell+9`) is
not an operand of the stop or the gate on this path (`MAGIC-409`, `MAGIC-410`).

Against a Building the same stop applies, with the Building measured as a one-cell token; the guard of the attack setter cannot refuse a member whose reach is above 1 (Medium, `MAGIC-617`). In runs of the EN original, at one Tower with one hero, a main-view click built a move and two minimap clicks built no order, so no attack order on a Building was received and the weapon Spell did not strike the Tower; group and script orders and other Buildings were not tried. The weapon wrapper counted 3 releases elsewhere, and the mana word read 145 before and after (Medium, `MAGIC-622`).

```
reach    = 1 + (weapon @.range - 1)      @.range -1 counts as 1
stop     = first cell centre with edgeDistance(caster, target) <= reach
wind-up  = countdown actor+0x134, the weapon @.charge
```

The shipped spell weapons are the Weapons rows Staff (`@.range` 5) and Shaman
Staff (`@.range` 4). Their authored spells reach `Spell+9` 6..11, above the
weapon reach in every authored cell, so the shipped staffs give the same
distance under a weapon-reach rule and a `min(reach, Spell+9)` rule; the code
decides for weapon reach. Fire Ball on the Catapult and Ballista rides a
non-mage strike (`MAGIC-411`).

Control changes the opening. A mage with reach below 2 under a Player whose
`+0x28` is zero is diverted to standing acquisition and loads no attack. A
mage under a Player whose `+0x28` is non-zero (read as computer control,
Medium) can first receive a kind-8 book cast whose stop distance is the
`Spell+9` held at the order. That value may carry the skill and Mind power
term, and the Mind word gates the re-entry. On the weapon path no sex or skill
test was found (`AI-678`).

An automatic cast ordered at a unit uses the range of the spell. That is every pick of a computer's mage, and a creature's drawn spell of ids 1, 11, 13, 14, 20, 27
and 28. The choice compares no distance. The order keeps `Spell+9`; the
caster walks until the gap between the edges of both footprints, in whole cells plus 1, is not above it, and he faces the target. A creature's drawn point spell
(ids 2, 3, 7, 8, 12, 17, 19, 21) measures the larger of |dx| and |dy| from his Position cell to the target's instead. Ids 9 and 26 aim at the cell next to the caster;
ids 4 and 25 store no order. — AI-1646

Unknown: a native observation of the first wind-up distance, the save-load
restore of `actor+0x12c`, and callee effects during the approach.

## Cast sequence

```
Spell::Cast(caster, target, x, y)                                   R0268
  if the caster is a mage AND caster+0x68 == 0   (i.e. not an item cast):
        if spell.manaCost > caster.mana:  refuse, nothing happens
        caster.mana -= spell.manaCost
  a fighter is never charged; an item cast is never charged; the cost never scales
  casting at anyone but yourself sets any active invisibility's remaining duration to 1
  DeliverySystem == 2:  delay = distance(caster, target) / SpellEffectSpeed
                        Lightning and Prismatic Spray: delay = 5, flat
  else                  delay = 0
  send the cast-animation packet carrying that presentation delay
  ordinary phase5 later prepares the simulation payload after charge
```

The packet delay is not a simulation apply queue. Delivery2 creates a separate
SpellTransport whose own countdown releases its child effect. IDs13/14 set that
counter to 10; ID14 selects and prepares its victim list during admission, while
the later unit-target wrapper suppresses a duplicate. — MAGIC-DELIVERY-170,
MAGIC-CASTCLOCK-171

The cast itself runs through the actor's common action phases. Phase 0 loads charge
`actor+0x134`; phase 5 applies when that countdown reaches zero; phase 7 loads relax
`actor+0x135 + U[0,3]` and the equipped-Humanoid weight/Reaction penalty from
the [hero format](../hero/format.md). It also adds this Spell row's `Complication Level` when
state is `0x0d` or `0x0e` and `actor+0x64` is still non-null. For an uninterrupted retained
order cast, application-to-application cadence is

```
charge + relax + U[0,3] + humanoidPenalty + ComplicationLevel + 2 actor ticks
```

The caster weapon-diversion route enters state `0x0d`, but application clears `actor+0x68` and
`actor+0x64` before phase 7 tests the Spell pointer. Its cadence therefore omits
`ComplicationLevel`:

```
charge + relax + U[0,3] + humanoidPenalty + 2 actor ticks
```

The final two ticks are the completion latch crossing the order-before-action boundary, not another
stored timer. Insufficient mana returns from phase 0 before changing phase, countdown or the
completion latch, so it writes no failed-cast recovery. If a prior completion left that latch set,
the retained order attempts admission for three actor ticks, skips one while progress consumes the
stale latch, then repeats. With a zero latch, refusal continues to be attempted every actor tick.

A failed kind-8 gate calls the actor approach `R0042(actor, ord+0x28)`, which calls `R0043` with the reach
byte `ord+0x14`; a failed kind-9 gate calls the point approach `R0087(actor, ord+0x3c, ord+0x14)`, which stores
`mover+0x6c` = 1, stores `mover+9` = 0xff when `mover+0x74` differs from the cell, and calls `R0178`. Only the
actor path's bodies store `mover+0x7c` (Medium for the callees) (`MAGIC-538`).

On the first distant approach pass a kind-8 order holds `ord+8` = 8, `ord+0x28` = the target and `ord+0x14` = `Spell+9`, and a
kind-9 order holds `ord+8` = 9, `ord+0x3c` = the cell and `ord+0x14` = `Spell+9`; the mover words each path stores, by
empty or found route, are in `MAGIC-569`. The five callees of the approach are read, and a refused route ends a cast state in
`ord+8` = 0 and the order replacement `R0004` (`AI-1163`). Five dword stores of 1 write `mover+0x6c`; no reader found (Medium)
(`MOVE-250`). The attack arm guards each member with the scorer `R0225`, which reads no book or weapon-spell operand
(`AI-1161`; Medium that no operand depends on the book). In the Mind-gated walk of `R0393`, an empty kept list falls to the id-28 lookup: a book that holds id 28
casts it, any other returns 0 (`MAGIC-568`). None of the nine callees of the computer cast chain that `AI-862` lists as
unread counts units on a cell (`AI-1162`, Medium).

In one EN run four book Fire Ball casts by click reached `R0003` with a null target and the clicked cell; the area record was that cell with fine 128, and the stored facing matched the sector rule (`MAGIC-723`, High / Medium). A click on an ogre, a creature of size 2, also gave a cast on its anchor cell (seen once, MAGIC-245). A weapon-borne release was not observed. Fire Ball transports started at 2, 3, 5 and 9 with client flight lengths equal to them, and Lightning transports at 10, each falling by 1 per hit, no tick number read (`MAGIC-724`, High / Medium). In one EN run a Fire Ball order on a cell beyond range gave on its first approach sub-tick `ord+8` 9, `ord+0x14` 13 and `ord+0x3c` the cell, with mover `+0x6c` 1 and `+9` 13 (`MAGIC-725`, High / Medium); the distant creature stays Unknown. For a two-cell creature the record is in MAGIC-449.

A player's book cast zeroes `mover+0x7c` and stores none of the four words the first approach pass writes (`MAGIC-658`, Medium). A Teleport scroll used in melee stops the strike action at the use and leaves phase 7 after relocation (`MAGIC-659`, Medium).

## AI cast selection

**A creature can reach a cast through two of at least four independent mechanisms, not only the
Mind-gated mage check below.** The two this page traces are the engage selector's own three-slot
loop and the Mind-gated walk. Two more are published elsewhere: the defender's own Heal path
(`R0305`, `AI-FOLLOWHEAL-118`), and the support arms of a member with no group-assigned
target (`AI-784`). A computer Player's mage holding Heal heals itself or the first kept damaged unit
within Heal's range, else may cast a Defensive spell other than Heal at one drawn unit of its own
Player (`R0113` → `R0394`; `AI-785`, `AI-786`, random reachability `AI-340`). `R0015` (a human participant's unit with no group-assigned target) and `R0305` (the defender) cast only Heal (`AI-789`); each of the first two heals its own mage whenever his health differs from its maximum, also above it (`AI-785`); the engage class-slot draw is a separate route (`MAGIC-322`). `R0018` searches
for its own target only when passed none (`AI-787`). Per spell row, the 17 non-Defensive rows go at
enemies, Heal at the caster and at units the diplomacy filter keeps, and the other 10 Defensive rows at units of the caster's
own Player (`AI-788`).

For an actor without the mage bit, the engage selector's own three-slot loop over
`ord+0x78`/`+0x7c`/`+0x80` (each paired with a probability dword at `ord+0x84`/`+0x88`/`+0x8c`) is
unconditional inside `R0009`; a mage-bit actor with reach `< 2` and owner `+0x28 == 0` skips
it instead (`AI-341`). The loop draws one independent `rand()` per non-empty slot and compares it
against that slot's own stored threshold — the threshold is the class's Probability column scaled
by 327 (`UNIT-SPELL-007`), so a slot's own match probability is `P = p·327/32768` (99.8 % at
`p = 100`) — a match short-circuits straight into the cast dispatcher (`R0209`) with the
slot's spell id; no mage bit, no Mind gate, no mana or `Defensive` filter, and the loop always runs
all three slots so a later slot's match can overwrite an earlier one (`AI-341`). These three slots
are not a separate cache: they are the same class-spellbook columns ([UNIT](../unit/format.md),
`UNIT-SPELL-007`) every one of the twelve spellbook classes carries, set once at spawn; within the
AI module, no writer other than that spawn setup and `Order::Serialize`'s own raw LOAD copy on a
SAV load was found (`AI-341`, `SAV-1066`). Of the twelve unit classes `R0184` sets up, only
Dragon and Daemon receive the mage bit there that can reach the second mechanism below; a Human
with positive streamed `ManaMax` also carries the same bit through a different writer
(`HERO-CLASS-013` as amended, `MAGIC-AI-012`). Only when the loop finds no match does the actor fall through
toward the mage-only choice.

Only a **mage** reaches that choice (`actor+0x4c & 4`, `[actor+0x14]+0x28 != 0`, and a non-null
target after acquisition, `L13016`), and then:

```
if (Mind > 59 and rand()*100/0x8000 < 30):
        re-run the engage selector (R0009) in full; this call itself orders nothing, but
        the re-entered call can find a slot match, or reach this same branch again and recurse
otherwise, over ids 1..28 through Spellbook::Get:
        keep a spell iff  ManaCost <= current mana  AND  Defensive == 0
        if the kept list is non-empty: pick one by rand()*n/[session+0], order it
        if it is empty: cast id 28 (Slow) anyway if the spellbook holds it — unfiltered by mana
                or Defensive, because it is only the walk's own last-tested id, not a deliberate
                fallback spell — otherwise cast nothing
```

So **a monster never casts a defensive spell** through the ordinary pick, never chooses by school,
skill or power, and Mind above 59 makes it cast *less often*, not better. `0x8000` is the AI
class's own RNG range, so both rolls are exact. The "hand back" branch re-runs the engage selector
rather than simply returning, so this tick can still end in a cast through that selector's own slot
loop, or recurse into the same Mind-gated choice again. The "otherwise" branch is a second,
independent cast attempt over the full spellbook (not the three slots above) that can itself issue
an order (`MAGIC-AI-012`).

The two mechanisms do not share one choke point. `R0209`'s own 28-entry jump table
(`L05156`, keyed by spell id) sends 16 of its 28 ids to the shared writer `R0018`, which
writes `ord+0x08 = 8`, the Spell pointer at `ord+0x30`, and the target at `ord+0x28` (`MAGIC-221`) —
the same fields [ORDERS](../ai/orders.md) documents for a player-issued cast; 10 ids reach a kind-9
order (`ord+0x08 = 9`, target's own cell at `ord+0x3c`) that `R0209` writes itself, bypassing
`R0018`; the remaining 2 ids write no order at all, only `ord+0x60 = 1`. A null
`Spellbook::Get` lookup writes nothing, not even `ord+0x60` (`MAGIC-221`). The per-slot loop's own
match reaches this table through `R0209`; the Mind-gated walk's own match bypasses
`R0209` entirely and calls `R0018` directly, so it can only ever produce a kind-8,
target-actor order — never the kind-9, target-cell order the slot path's own table arms can
produce for the identical spell id (`MAGIC-221`).

Each table arm fixes the target of a slot-drawn cast (`MAGIC-237`). Fire Arrow, Drain Life,
Lightning, Prismatic Spray, Stone Curse, Curse and Slow are aimed at the engage victim. The
Protections, Heal, Invisibility, Shield, Bless and Haste are aimed at the caster itself. Fire Ball,
Wall of Fire, Freezing Cloud, Poison Cloud, Light, Darkness, Wall of Earth and Meteor Storm are
aimed at the cell the victim stands on. Acid Stream and Teleport are aimed at the cell one step
from the caster toward the victim; Teleport's search for a free cell around the victim runs but
its result is overwritten (`MAGIC-238`). Fire Sacrifice and Control Spirit write no order. No
slot-drawn spell is aimed at an ally; none of the 28 arms is.

The step cell is formed by two 8-bit adds: cell 0 with step −1 gives the byte 255, and no compare
or clamp instruction lies between the adds and the store in the listing (`R0051`, `R0299`,
`R0300` are not read here). An accepted order reaches the area generator unadjusted, which
applies only stage cells inside 8..width−9 and 8..height−9; an Acid Stream whose step cell lies
outside that range applies no cell (High / Medium). — MAGIC-714

No body of the computer's cast chain counts units on the cells a spell would hit: an area spell goes to
the victim's cell as the arm fixes it (`AI-796`, Medium: callee bodies of the arms were not read).
`R0293` lists the units at a cell with `L17710` and draws one (`AI-797`); callers of `L17710` and
other selectors of this kind were not searched. It is reached from the session-list cast routine
`R1139` (the entries are VirtualCasters, `SAV-1860`), and that it is not a computer unit's cast from its
spell book is Medium (`AI-797`).

A failed kind-8/9 reach or facing test selects approach rather than immediate
release. Approach whose route search leaves a non-empty path re-evaluates the
cast. The former unconditional pending-order-retention wording is narrowed by
two paths. A route search that leaves the path list empty sets mover+0x98
(`L01720` point, `L00161` actor); for a manual cast's parent state
0x0d/0x0e the executor epilogue then clears the pending kind and calls
reacquisition, which writes kind 6, 0x0b or 0.
The point helper's obstacle branch can write pending kind 10 or 0; that local
replacement does not itself clear the parent cast command. Whether a later
parent evaluation reissues the cast after either path, native route
completion and feedback remain Unknown (`MAGIC-239`, amended). `ord+0x60` is read by the two cast install arms: a zero value runs the
stop-and-reset at install, a nonzero value keeps the order armed, and every creature cast selector
found writes 1 (`MAGIC-240`). A selector pass that finds no slot match writes a kind-5 engage order and
leaves `ord+0x60` alone; the cast already in flight runs from actor fields and is not cancelled by
it (`AI-376`). The selector body does not read the creature's own cast state; its callers' gates were read only in part (`AI-376`): in the 25 bodies censused by literal displacement, including the 10 routines holding its 14 call sites, no operand tests the creature's own progress, phase, countdown or completion, while callee gates and computed bases are not covered (Medium, `AI-764`). A zero slot id is
skipped before `rand()`, a zero threshold never matches, and a non-mage creature is neither refused
nor charged by `R0268` (`AI-377`). In `L21782..L21783` the AI pass that leads to the draw tests no side,
owner or Player field: it walks each group of each listed element and calls the group walker when `+0xb388` (the
safe-mode word of `AI-378`) or the group's AI byte `+0x45` is set, so over the rel32 paths of `AI-1267` an owner-0
actor reaches the draw as such a group's member (Medium, `AI-1310`). The slot path also issues its order with no
mana test at selection, unlike the Mind-gated walk and `R0305`. Unknown: whether repeated path failure ends the walk, a null target at the cell arms from the unguarded call site `L01988`, whether the selector is reached during a strike or a cast, and what a repeat does with a target pointer after teardown. Whether the cast applies identically to a player's after the cast state begins was not traced.

A Dragon or Daemon has empty class slots and a fixed book (`UNIT-167`), so for a nonzero
`Player+0x28` each draw reaches the Mind-gated walk: its Mind of 75 to 99 hands back on 30 in
100 draws (CRT `rand()` scaled by `0x8000`: 9831 of 32768 values), which ends in kind 5 at
weapon reach, and otherwise it orders a pick among its affordable book spells with equal weight
up to the modulus, as kind 8 at the victim, Fire Ball, Wall of Fire and Poison Cloud included.
Frequencies over time depend on mana, which the static read does not give. A Dragon's reach is
8 from its Flame Thrower; the Daemon's is 1 (Medium, `MAGIC-430`).

Each repeat of a retained kind-8 cast calls the range gate with the target at that pass (the
facing byte must match and the distance be within reach) and releases at the target's position
at release, so the cast follows a moving target; spell id 14 (Prismatic Spray) bypasses that
release call and is applied once per list entry from the admission (`MAGIC-450`; static reading of the listings, Medium: `R0619`'s callees are unread and `MAGIC-241` grades the admission path Medium), and a kind-9 repeat keeps the cell stored at the draw. No
HP or sight test gates the arm, the install or the release call, so a repeat keeps a dying
target until its teardown; the application's effect arms test the target's health in places and
which spells reach them is unread (High / Medium, `MAGIC-428`). A repeat that needs an approach
waits for the step to reach a cell centre and is cast from there, except where command state
0x17 with `mover+0x98` set ends it (Medium, `MAGIC-429`).

## Mind and Spirit

Enumerated image-wide (`EnumRefs disp:88`: 461 hits / 235 owners / 4 orphan, all four stack frames;
`disp:8a`: 36 / 13 / 0), with the actor's `u16` width used as the filter and every byte- and
word-wide hit read:

```
Mind    -> the power term, one for one with the school skill    (the three spell-power sites above)
        -> Prismatic Spray's victim cap, through the one unclamped helper
        -> whether an AI mage casts at all                      (AI cast selection above)
        -> Control Spirit copies the TARGET's Mind into the Ghost
Spirit  -> the mana pool, through manaMax        \ each in ONE hop, inside the derive
        -> the five protections, through spirit/2 /
        -> Control Spirit copies the TARGET's Spirit into the Ghost
```

Neither stat is read directly by the mana-cost comparison in `Spell::Cast`
(`R0268`). In that specific body, the explicit refusal is the mana gate;
there is no separate cooldown, interruption or random-failure check. These
local observations do not describe the earlier order range/facing and client
visibility gates. Mind contributes to the stored-range producer. An order
receives the power of the slot's last refresh: the LOAD derive, a skill
raise or the previous application (`MAGIC-REACH-178`, `MAGIC-REACH-179`,
`MAGIC-REACH-180`, `MAGIC-REACH-181`, `MAGIC-420`, `MAGIC-422`). Whether code
outside the listed writers also writes Spell+9 remains Unknown (`MAGIC-422`). A LOAD always sends the record that refreshes the reach. The first order after LOAD takes the reach of the current power. Each group pass copies the byte again.

The separate spellbook result remains: **the book's capacity is not bounded
by a stat, what may be learned is not chosen by one, and learning is not
gated by one**.

The blind spot this enumeration cannot close: a wholesale `REP MOVSD` copy of an actor would carry
no displacement and no `disp:` sweep can see it.

## Prismatic Spray heading and facing

The heading the selector uses is one of eight bytes, multiples of 0x20, from the signs and a 2:1 magnitude test of
the fine centres of caster and candidate; each centre is the fine point plus 128 per extra footprint cell, so
the sub-cell offset is included. The score is the edge gap shifted left 8 plus the folded facing difference, masked
to 16 bits: a ranking term (`MAGIC-242`). The edge gap measures a candidate larger than one cell from its nearest
footprint cell: per axis the centre distance less `(n1+n2) << 7`, floored at 0, the larger axis shifted right 8 plus
1 (`AI-813` has the per-axis arithmetic; `MAGIC-736` adds the nearest-cell form). No facing test is found in the three routines read: the cast routine, its Prismatic Spray
helper and the selector. Book and scroll casts are gated before the cast by the executor's unit-target
and point-target rows, a weapon cast by the attack rows but not by the plain row that installs action 3
(`MAGIC-243`, the arm-to-row map Medium). Which code issues that plain row is Unknown.

## Cast damage operands and popup agreement

The 24 book ids contain seven row-driven harmful DirectDamage ids:
1,2,3,9,13,14,21. Apply reads the row and current signed caster power,
fills Spell+0e/+0f with low-byte base/spread, and copies those bytes into
payload+5b/+5c with elemental kind at+5d. The target consumer reads that
payload, not the popup aggregate. Fire Sacrifice 4, Poison 8 and Heal 6 have
separate HP arms. The whole release-to-target timing join is Medium.
— MAGIC-300, MAGIC-302

Heal's arm gates on health above −10 and a nonzero regeneration period `+0x98`, which only Catapult and Ballista lack. — MAGIC-485

For a PointEffect target whose `vt+0x2c` is true (a unit), the tick jumps from `L18629` or
`L18631` to `L18628`, past the child's `vt+0x3c`, so a unit whose owner is 0 takes no damage.
For a target whose `vt+0x2c` is false and `vt+0x34` is true the child's `vt+0x3c` is called at
`L05868` with no owner test (target classes not read, Unknown). — MAGIC-483

A Prismatic Spray cast, from a scroll or a book, reaches the id 0xe arm through the delivery-2 branch
(`L03034`; the other branch returns at `L06150` when `R0416(caster)` is nonzero) and selects its secondaries and applies every ray at
admission, before the wind-up countdown is loaded; the release at the countdown's end skips spell
14. — MAGIC-487

The kind at+5d also reaches the victim's attacker record `+0x48` when the caster is a mage, and
the kill award looks it up as a Spells id (High as code; Medium for the school paid in play).
— MAGIC-473

For ordinary actor input, power is signed skill[Sphere]+Mind-30 clamped
to 0..100. Popup preparation instead keeps byte addition before its clamp:
unchanged 0..100 inputs with skill+Mind<30 give popup power 100 and cast
power 0. The alternate item-power arm is signed16 and unclamped; Spell
fill receives its low byte, while status scaling receives the full value.
Equal power proves only matching pre-resistance formula inputs. Applied
HP can differ through resistance, building reduction or Heal's interval;
duration can use separate counters. — MAGIC-300, TEXT-117

The two installed EN/RU executable images and 28 Spells rows, including
Effects strings, match. Whole Data.bin hashes differ. The agreement is
limited to those code and Spells inputs. — MAGIC-305

## Player Teleport destination admission

The read client slot 18 selects a point over actor hits and empty ground;
selection+1 supplies wire selector 19. The decoded remap value is Teleport
ID 26 under the established dispatcher contract. The arming producers and
complete dispatcher representation chain remain Medium. — MAGIC-TELEPORT-364

Book and item point casts share the coordinate builder. Ordinary selection
writes opcode 0x1f; nonnegative item selection writes 0x26 and its stored
item selector. The complete cell setter keeps coordinate low bytes and parks
the Spell. The 0x26 sender Unknown is narrowed; unit sender 0x25 and lower
reception remain unread. — MAGIC-TELEPORT-365, AI-617

The parked Spell `actor+0x44` lives inside one command. The reception stores it,
the setter moves it to order `+0x30` and stores 0. A scroll order refused at a
cell deletes the Spell and stores 0. A book order refused at a cell clears
nothing, so the Spell stays named there: this happens when a spell that needs a
unit is clicked on an object that is no unit, a building for example. The
refused order still puts its units into a new Group of order 0, so an earlier
Stand Ground or Guard of the Group is gone; what the player sees of it is
Unknown. An automatic cast does not touch the field. The next book order
overwrites it. A scroll order given to a group makes a member that
still holds one cast it. — SAV-1545 as amended, AI-617 (High for the code, Medium in play)

A nonzero key can also come from LOAD. Five ROM1 saves repeat the same
five keys. Four belong to mages of another Player whom the local order
cannot select. An earlier LOAD explains those four keys (Medium).
The earlier writer is Unknown. (`SAV-1545` as amended)

An item-cast order takes one unit from the pack before the item's record is tested; a null record
from the getter `R2173` (a list whose dword `+0xc` is zero) ends the order without starting a cast
(High) and without returning the unit (Medium: the exit is read through ITEM-250 and ITEM-WHOLE-128). — ITEM-259, AI-617

A second scroll used during a running scroll cast is taken from the pack and overwrites the scroll pointer; in the guarded state (action word 0xd or 0xe, completion 0) the first cast completes, the first scroll is not returned, and the second cast, queued as the next order, finds the pointer cleared by the first cast's tail and pays mana at admission as a book cast (Medium across ticks). In the install-to-admission gap and at the exit tick a matching scroll cancels the first cast and returns the first scroll (`AI-490`). — AI-1222

Pending kind 9 at progress zero tests the returned heading and maximum
unsigned-byte coordinate difference against reach. Failure calls approach;
success calls the install helper. Shared admission subsequently compares
sign-extended cost and mana words and subtracts before presentation on its
book branch. A nonzero scroll pointer skips that branch. The cell setter
and admission are read, while interruption and the actor setter remain open.
No global absence of walking reachability is established: the heading,
lower approach, install and phase bodies are outside the acquired set.
— MAGIC-TELEPORT-366, MAGIC-317

## Admitted cast release and interruption

Phase 5 decrements the byte countdown; exactly zero calls R0002 for
actor aim or R0003 for cell aim. This local branch repeats no mana,
reach, facing, visibility or sight gate and has no approach/retry arm.
The actor wrapper skips Spell ID 14; other IDs forward to application.
High local calls do not promise a delivered payload. — MAGIC-403. The cases of a removed target are in MAGIC-949.

Admission and its retry contract retain their earlier scope. — MAGIC-340

Application uses the actor target's current Position or the supplied cell.
Heal rejects signed HP at most -10 or target+0x98 zero; PointEffect checks
class/ownership. The three ordinary actor classes return 1 from virtual
+0x2c without reading HP. Null target with unit distribution reports and
exits. Removed-target lifetime and callbacks remain Unknown. Literal
predicates are High; composed target-loss outcomes are Medium. — MAGIC-404

A spell-weapon release at the blow countdown's zero tests only the worn
weapon and the caster, ignores the application's return and stores phase 7
on every path; phases 5 and 7 hold the executor's progress until recovery
stores phase 0 and completion 1. A killed, removed or distant target is
passed to the release as it is (composed, Medium). — MAGIC-540

A kind-8 cast at a dead or off-map target proceeds and a distant one is
approached; a vetoed Teleport landing leaves the caster in place while the
0x20 update is still sent; an admission refused for mana retries until
`ord+0x15` exceeds 2 with completion 1 (the retained-order cadence of
`MAGIC-CADENCE-127`; a manual order is dropped at that exit, `MAGIC-340`), which is set to 1 at the end of recovery
(`L08584`, `L04544`) and by the cancel routine `R1380` (`L16092`, `L16093`; amending MAGIC-340). A
killed or departed target stays allocated while the caster holds its pointer, in the bodies read (Medium; narrowed by
MAGIC-660); a repeat at an object deleted through the deleting wrapper is Unknown. Composed, Medium. — MAGIC-541

The deleting wrapper `R1388` deletes an actor through its vtable slot `+4` with flag 1: slot `+4` of each of the
three vtables `L00001`, `L00003`, `L00002` runs a destructor body and, for bit 0 of its argument, the free, which
reaches `HeapFree` or an internal small-block release (`L21484`, `L21486`). Its two rel32 sites are the mission-end discard and the
binder's Outpost conversion; the Group destructor (AI-1111) and the session teardown (SAV-1387) also delete actors and are not
censused. In the bodies read, the death and departure routines free nothing, so a kind-8 target that dies or leaves the
map is still an allocated object when the armed cast proceeds at it (Medium), and a deleted target's pointer stays with
the caster. High (bodies, import) / Medium (composition). — MAGIC-660

The application's Position for a target is a copy of the Position record that the pointer at `target+0x10` designates. When the target's body size n
(the low byte of `vt+0x1c`) is 2 or more, each axis word becomes cell*256 + fine + (n-1)*128 - 1 modulo
65536 and is split back into cell and fine; sizes 0 and 1 are not adjusted. A unit at rest has fine 128 (`MOVE-087`, Medium: 13 writer bodies unread),
so a size-2 target gives its anchor cell at fine 255 and a size-3 target the next cell at fine 127 for such a unit.
The release point of a spell at a unit wider than one cell was not observed in the original. — MAGIC-449. For a creature of side 2 at rest the record is its anchor cell with fine 255 on both axes, and a SAVE in the flight holds it.

The application has three callers: the actor tick's cast release, the weapon rider, and the loop that
applies each Prismatic Spray list entry. Each target passes the same adjustment. Only the area spells
(ids 2, 3, 4, 7, 8, 9, 12, 17, 19 and 21), Teleport and Control Spirit read the adjusted point; the
other spells act through the target pointer (High for the instructions and table rows; Medium for completeness: three
instruments agree and a call through a computed address is not covered, 62 Units rows carry no value and are read as
size 1, and the receivers of `vt+0x1c` are the 20 vtables of `AI-557` only). — MAGIC-450

Of the shipped Units rows, 11 have size 2 and 4 have size 3; Humans, heroes and structures have size 1,
and a loaded actor takes its saved byte (High for the 15 listed rows and the histograms; Medium for the 62 Units rows
with no value, which are read as size 1, and for "only these rows": other writers of `+0x49` and 220 vtables are not
enumerated). — MAGIC-451

Admission has charged the eligible book caster before wind-up; local release
has no second payment. Helper R0014 preserves a loaded cast. Cut routine
R1380 clears Spell, phase, action and command state but directly retains
countdown, target and progress. No direct refund occurs in these finite
bodies; whole-image refunds remain Unknown. — MAGIC-405, MAGIC-406

A book cast keeps its Spell in `+0x64` after the release and after recovery. The only test at the release looks at the item
`+0x68`: an item cast clears both references, a book cast clears neither. The next cast install, a mage's weapon cast or
`R1380` ends the hold; the strike's weapon arm runs only for an actor that is no mage. — UNIT-373

The bearing, distance and approach helpers add no direct spell payment or
refund branch and are not called by phase-5 release. Path/step callbacks
and native approach outcomes remain Medium or Unknown. — MAGIC-407

Positive-HP damage, a new pending order and the progress-zero Stone Curse
gate do not directly reset the acquired progress-2 cast. Nonpositive caster
HP bypasses release and replaces the countdown for dying. The failure tail
and external writers prevent a universal continuation rule. Player/creature
kind-8/9 installs share release; retention and aim can differ. Local branches
are High; composed outcomes are Medium. — AI-666, AI-667

With a Building victim the swing start runs as for a unit: an invisible attacker's id-15 counter is set to 1 at `L14864` when the Building has an owner, and left when its owner word is 0 (AI-1278, Medium).

At a cast release the stored target `actor+0x5c` is passed as is; the prelude of the apply tests the target only against null (MAGIC-644; arms of ids 20, 6, 11 read it further, MAGIC-482); what a deleted target does is Unknown.

Of the shipped weapon spells, Fire Arrow, Lightning and Stone Curse read the target's virtual predicates `vt+0x2c` and `vt+0x34`, its owner and, for Stone Curse, the word `+0xca` at application, and, in the bodies read, no distance or sight; Prismatic Spray's selector ranks by distance and gates by visibility; the transport flight of Fire Arrow and Lightning is unread (MAGIC-645, Medium).

The defend arm's escort healer `R0305` (59 instructions, no exception frame) casts id 6 when the protected unit is
damaged (below half health when the floor word is non-zero; skipped when that floor is at least `+0x9c` + 3), the
book's id-6 record is looked up without a null test and its cost word is not above mana `+0x9a`; it tests no range,
position or floor at that compare (AI-1316, High; AI-FOLLOWHEAL-118). An admission refusal is expected to repeat the
install (AI-1316, Medium; the cadence is Unknown). — AI-1316, AI-FOLLOWHEAL-118

## Admission target reads, scroll Teleport message and the scroll arm exit

The admission `R0268` has no health operand on its target in its window, and its one return of 0 (`L15295`) is the
mana refusal; the target pointer also goes to `R0269` and `R0617`, unread. Admission: no refusal of Heal at a
target at maximum health (MAGIC-694, High / Medium). In one EN run a click with Heal on a unit at maximum health
reached the admission, took the paid branch and lowered the caster's mana by the cost 5, with the target's health
unchanged; no refund seen (Medium; a read of 337 then 342 in 0.19 s is the pattern of a refund of 5) (MAGIC-722, High / Medium); the hover gate and the cast message stay Unknown. The Heal arm adds 0 for a full target (MAGIC-485). A scroll Teleport skips the mana step and sends the cell message `R0618` in the admission's own tick,
unless the caster's `+0x3c` is 0 or a non-mage's `+0x74` equals `+0x68`, which return 1 with no message, and only when
the spell's Spell Target is not 1 and its Delivery is not 2 (MAGIC-695, High / Medium; MAGIC-287, MAGIC-DELIVERY-170). The scroll arm's exit `L08617` only restores the frame and returns without a call; that a scroll taken from
the pack whose first effect is null or not kind 0x29 is not put back is Medium (ITEM-329, High for the exit; ITEM-259).
— MAGIC-694, MAGIC-695, ITEM-329, MAGIC-722

In one EN run four Heal casts whose target read 380 at the apply (one cast after a poke to 380 in a hold; in another a poke to 360 did not hold and the apply hold read 380) all ran the apply and the experience call with spell id 6; the mana charge per cast was not bounded by the reads (`MAGIC-727`, High / Medium; with `MAGIC-722` and `MAGIC-485`).

## Mage support casts, scrolls, sight below zero and the dead hero

- A computer mage's draw reads only the mana cost and the Defensive byte. Control Spirit drawn at a victim without a corpse of kind 2 on its cell does nothing, and Teleport drawn at an own ground unit normally fails on the occupied cell; the mana is spent (outcomes Medium) (MAGIC-852, High / Medium).
- A scroll leaves the pack at use and is destroyed at the wind-up's end. Death during the wind-up clears the action before the return helper runs, so the scroll goes back into the dead caster's pack, also after the rays of Prismatic Spray were applied (outcome in play Medium) (MAGIC-853, High / Medium).
- The book getter tests no receiver, so a null book reads address 0xC and faults (Medium for the unmapped page). Every live writer of the mage bit read also stores a book; only a failed allocation or a changed save separates them (MAGIC-854, High / Medium).

## Casts of map structures (first game)

- A type-9 structure entry casts through a temporary actor whose skill plus Mind minus 30 is payload byte 1. Power is that number clamped to 100. No mana
  is tested or charged, no item is used, and the reach is the entry's range byte, not the spell's range column. Damage, duration and the
  target's resistance follow the common rules (Medium), but Fire Sacrifice and Control Spirit read the caster. A cell trap or script cast of
  equal power is equal (MAGIC-862, High / Medium).
- Fire Sacrifice: base min(health + mana, 255) of the caster plus a draw of 0 to power, then the target's fire resistance. The caster is left with
  health 1 and mana 0. A caster with 30 health and 0 mana deals 30 to 30 + power before resistance (MAGIC-873, High / Medium).
- A cast at a body is sent, shown and applied as at a living unit (Medium). Heal does nothing at health -10 or less; Drain Life takes at most health + 10;
  Control Spirit uses the first stage 2 body on the cell (MAGIC-872, High / Medium).
- The installed maps hold 206 EN and 60 RU such entries with 25 and 14 spells. 33 EN and 4 RU entries hold a Defensive spell, which goes to the owner's
  own side, allies and neutrals; the rest go to units the owner holds hostile (MAGIC-863, High / Medium; AI-1578). The three Prismatic Spray casters of the EN Horror.alm end the program when a hostile unit comes into range.
- Three EN entries of `Horror.alm` hold Prismatic Spray. Its cast by an ownerless caster reads address 4 and ends the program (MAGIC-241, Medium;
  seen once on mission 120 with the spell written in memory). The structure casters of the EN Horror.alm take this path when a hostile unit enters their range.
- One EN entry of `Cross.ALM` holds Control Spirit. Its cast is predicted to read address 0x20 when it raises a corpse on the target's cell (MAGIC-862, Medium). A living ground unit on the body refuses the raised unit, so nothing is raised and the null owner is not read.

## Mana refusal and a scroll in a staff blow (first game)

- The client sends a cast order without a look at the caster's mana. The server's refusal sends nothing, and the order is tried again (MAGIC-897, High / Medium).
- A scroll used between the start and the release of a staff blow is lost when no further command or death comes before the release. The release overwrites `+0x68` with the staff. The scroll's Spell is cast later and
  the mage pays its mana, since `+0x68` is then 0 (MAGIC-896, High / Medium).

ROM1: Raise Spirit on a body with health maximum 1 makes a Ghost of maximum 0; the heal search of a mage near it divides by that maximum at `L00068` and the
program ends. The 1 was a write (Medium). — MAGIC-916 (High / Medium). With no healer near it enters stage 1, then 5; a blow can reach it, and an enemy chooses it only when he has no other victim in reach.

EN run: a Teleport asks for one sound through `L13062`, at the cell the mage stands on after the apply, within 120 ms of it, from the book and from a scroll
whose effect was written. Off the screen it was asked at volume -10544 and nothing was heard. — MAGIC-914 (High / Medium)

EN run: a warrior's double click on a scroll that carries no effect uses it up: the scroll goes to body slot 0x0e by command 0x22, leaves the pack, and nothing
is cast. — MAGIC-917 (Medium)

- First game: a hand cast at a unit that dies, is torn down or leaves the map before the install goes on: the caster walks to its last cell, the cast installs and the order ends there. No found release path returns the mana (no run: Medium) (MAGIC-949, High / Medium, amending MAGIC-541). The target object is not freed (MAGIC-949).
- First game network: a hand cast aimed at the unit of a player who departs goes on to the unit's last cell. An area spell hits whoever stands there. Teleport moves the caster to the cell, Control Spirit raises another's body that lies on it, every other spell on the unit does nothing. A computer's mage with an attack order keeps casting there, one under a group order chooses anew among the units still on the map (Medium). A Prismatic Spray admitted after the unit was taken off reads a null owner (Medium: no run) (AI-1896, High / Medium, amending MAGIC-949 and UNIT-765).
- First game: a mage on the way asks for his own life, an idle group, a hold, a new order, facing and reach, and the route; for mana only when the cast begins. Up to the start of the cast he does not ask whether the target lives or whether a wall stands between (AI-1910, High / Medium). A second cast order replaces the spell on the way at no cost (AI-1911, High / Medium). A Scroll as the first spell is excepted: it can be lost, or the program ends (AI-1273, AI-1644).
- First game: an attack spell but Fire Sacrifice, ordered at a companion, an ally, a neutral or the caster himself, is cast for its full mana and harms as on an enemy (AI-1915, High).
- First game: a helping spell works on anyone it is ordered at, an enemy too. Only Heal refuses a target its caster's side is at war with, after the mana is gone. Shield has range 0: ordered from the book or a scroll, it is never cast on another unit. A weapon's spell that comes with a blow passes no gate of the spell's range (AI-1917, High).
- First game, a spell at one's own side: experience AI-1916; the Cast controls AI-1918 (High / Medium).
- First game, seen once each: a target that dies on the walk is cast at as a body; one that teleports within reach is cast at in its new cell (MAGIC-1138, High / Medium).
- First game: a scroll with no spell effect goes by command 0x22 and is used up, for warrior and mage alike. One whose spell is not its first effect arms a cast; the server then drops the scroll and nothing is cast, seen in play for both with made scrolls (ITEM-394, High / Medium, amending MAGIC-917 and ITEM-USE-113). A scroll for units clicked on empty ground sends nothing, yet leaves the strip while the server keeps it; the next drag then moves the wrong thing (the drag seen once, with made scrolls; ITEM-567, High / Medium).

## ROM1 program paths

For pickup refusal, see the [related rule](../sav/world.md#rom1-program-paths) (ITEM-250).
