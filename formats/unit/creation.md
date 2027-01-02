# Definitions and creation

[Reference](format.md)

## Definition sources

`units.reg` is the **client drawable's** class record (`REG-UNITS-049`) and the simulation
module never reads that array (`REG-UNITS-061`, amended; this simulation-domain clause is retained). `Data.bin` **Units** is the **simulation
actor's**. The join is `units.reg ID == Data.bin typeID`; the tier `face` (1..4) exists only
on the `Data.bin` side, so one `units.reg` class covers a whole tier family. Tracks of different length end with the shorter list; the steps are the sum of the paired times.

Drawable and simulation fields have different consumers:

| looks the same | drawable (`units.reg`) | actor (`Data.bin`) |
|---|---|---|
| footprint | `TileSize` → `CUnit vt+0x20` | `tokenSize` → `actor+0x49` (`TERR-MOVE-054`) |
| attack timing | `AttackDelay` / `ShootDelay` | `attackChargeTime` / `attackRelaxTime` → `+0x134`/`+0x135` |
| death | `Dying` / `DyingPhases` — a corpse **sheet** | `dyingTime` — how long the corpse holds its cells |

## Creation sequence

1. **Allocate `0x198` bytes and run a family constructor.** All five install vtable
   `L00001`; `R0501` also builds the four blocks: live `+0xa6` (0x16 B), live
   `+0xbe` (0x16 B), modifier `+0xd4` (0x40 B), base `+0x114`.
2. **`R0185`** sets the container fields — `+0x3c = 0`, `+0x0e = 0`, `+0x49 = 1`,
   `+0x4a = 1`, `+0x4b = 1`, `+0x4c = 0` — allocates the mover (`+0x154`), the order block
   (`+0x158`) and the inventory (`+0x7c`), then calls `R0160`:

   ```
   body 30  reaction 30  mind 20  spirit 20     speed 10   rotation 8 (mover+0x0a)
   scanRange 5  sight 0   capacity = body*10    health 30 / healthMax 30
   healthRegenPeriod 100   manaMax 0 / mana 0 / +0xa0 = manaMax   manaRegenPeriod 50
   attackCharge 8   attackRelax 4   reach 1
   ```

   **Every `−1` cell in the template leaves exactly these values.**
3. **Find the class by name** (`R0184`): the Units collection is walked from index
   26, jumping 28 → 63, which is exactly the shipped non-empty band. On a match,
   `actor+0x0c` = the index and `actor+0x3c` = the entry.
4. **Stream 38 slots** (`R0180`) — the map below.
5. **Equip the `EquipItem` strings** (up to two): a name containing `"Shield"` becomes a
   Shield, otherwise a Weapon; each goes through `actor->vt+0x3c`. The name is
   `[<Shapes name> ][<Materials name> ]<Weapons name>`.
6. **Build the spellbook** if `Spell 1 > 0`: `actor+0x4c |= 2`, a `Spellbook` at
   `actor+0x140`, and per pair `[actor+0x158]+0x78+4i` = spell id,
   `[actor+0x158]+0x84+4i` = probability × `0x147`.
7. **Special arms:** `face == 4` sets the five live skill words to 30; `typeID ∈ {0x47,
   0x48}` (Dragon, Daemon) ORs `actor+0x4c |= 6` and forces a spellbook. The Dragon and
   Daemon books are fixed in `rom.exe`, not taken from Data.bin, whose Spell columns for these
   rows are −1, so their class slots stay zero (`UNIT-167`). Skill word `i` is
   `actor+0xa8 + 2i` (1 Fire, 2 Water, 3 Air, 4 Earth, 5 Astral):

   | class row | spell ids | skill words stored |
   |---|---|---|
   | Dragon (face 1) | 2, 3, 13 | Fire 30, Air 30 |
   | Dragon.2 | 2, 3, 13, 11, 27 | Fire 50, Air 50, Water 60, Astral 20 |
   | Dragon.3 | 2, 8, 11, 14, 27 | Fire 50, Water 50, Air 50, Astral 50 |
   | Dragon.4 | 2, 8, 11, 14, 17, 20 | Fire 90, Water 90, Air 90, Earth 0 (Astral 30 from the face-4 loop) |
   | Daemon | 2, 8, 11, 14, 17, 20 | Fire 99, Water 99, Air 99, Earth 20 |

   After the arm, `R0903` sets each book spell's power to skill + Mind − 30, clamped
   0..100, from the values before the fold and the placement overrides; release recomputes it
   from the current values. The arms run only through `R0185` for a non-empty class
   name; which construction routes pass a Dragon name, and whether LOAD reruns the arm, are
   Unknown (`UNIT-168`).
8. **Fold the modifier block once** — `R0840(actor+0xd4, actor)` — onto the streamed
   values, with **no zeroing first**. This is the one structural difference from the hero,
   whose fold runs inside a derive that has just `memset` the `+0xbe` block.
9. `XPvalue` re-read into `actor+0x1c`; the mover is registered.
10. **The scenario-setting adjustment**, applied by the `.alm` spawner `R0151` to the actor
    it has just built — see *Unit scaling setting*. **Non-heroes only**: the humans arm
    of the same routine jumps over the block (`L12639`).

## Units slot map

Slot `i` is column title `i+1`. Store width is the helper's: `u16` `R0662`/`R0663`,
`u8` `R0281`, `u32` `R0872`. **Every helper skips its store when the value is
`−1` and advances the cursor anyway.**

```
 0 body            -> +0x84 u16      19..23 prot Fire..Astral -> +0xc4 +0xc6 +0xc8 +0xca +0xcc u16
 1 reaction        -> +0x86 u16      24..28 res.Blade..Shooting-> +0xcf +0xd0 +0xd1 +0xd2 +0xd3 u8
 2 mind            -> +0x88 u16      29 typeID              -> +0x0e  u16
 3 spirit          -> +0x8a u16      30 face                -> +0x4b  u8
 4 healthMax       -> +0x96 (+0x94)  31 tokenSize           -> +0x49  u8
 5 HP regen period -> +0x98 u16      32 movementType        -> +0x4a  u8
 6 manaMax         -> +0x9c (+0x9a, +0xa0)
 7 MP regen period -> +0x9e u16      33 dyingTime           -> dropped; re-read by vt+0x6c
 8 speed           -> +0x8c u16      34 Withdraw            -> [+0x158]+0x40 u32
 9 rotationSpeed   -> [+0x154]+0x0a  35 Wimpy               -> [+0x158]+0x44 u32
10 scanRange       -> +0xa5 u8       36 See invisible       -> [+0x158]+0x71 u8
11 physicalMin     -> local          37 XPvalue             -> +0x1c  u32
12 physicalMax     -> local; spread = max - min
13 attackKind      -> local PRE-SET TO 0; routes the pair:
                        <= 0 (and -1) -> +0xb4 base / +0xb5 spread
                          1           -> +0xb7 / +0xb8
                          2           -> +0xb9 / +0xba, both negated
                          3           -> +0xb4 / +0xb5 and actor+0x4c |= 0x10 (auto-hit)
14 toHit           -> +0xa6 (then +0xa8 <- +0xa6)
15 defence         -> +0xbe u16      slots 38..54 (treasure, Power, Spell/Probability,
16 absorbtion      -> +0xc0 u16      Spell Power) are NOT streamed; other routines read them
17 attackChargeTime-> +0x134 u8
18 attackRelaxTime -> +0x135 u8
```

The **Humans** streamer `R0657` consumes 23 slots and differs as `UNIT-DIFF-002`
records — six skills instead of a damage pair, `toHit = Skill.General`, and no regeneration,
absorption, protection or resistance column at all.

## Derived-state boundary

`vt+0x50` on `L00001` is `R0836`, whole:

```
if (actor+0x14) actor+0xa0 = (u16)actor+0x9c * [actor+0x14]+0x58 / 100
else            actor+0xa0 = actor+0x9c
```

`actor+0xa0` is the mana floor the heal AI `R0015` will not cast below. Nothing else
is recomputed, ever. It is invoked whenever `load/capacity` changes bucket
(`R0451` @`L08234`), which every equip path reaches.

## Combat inputs

| input | non-hero source | moved by an item? |
|---|---|---|
| damage `(base, spread)` `+0xb4`/`+0xb5` | `physicalMin`, `physicalMax − physicalMin`, via `attackKind` | yes, through the fold |
| absorption `+0xc0` | the `absorbtion` column | yes (armour/shield) |
| `target+0xc6` | the `prot Water` column | yes |
| five protections `+0xc4…+0xcc` | the `prot *` columns | yes |
| damage-kind resistance `+0xce + k` | `res.*` fill `+0xcf…+0xd3`; **`+0xce` (k = 0) is filled by nothing** | no |
| the attacker's `k` = `actor+0xb6` | 0 unless a **melee** weapon sets it to `@.attackType` | yes |
| reach `+0x12c` | **1**, then `+= @.range − 1` per weapon — `@.range = −1` stores 1, so a `Pike` or `Long Sword` stays at 1, and reach is **independent** of the melee/projectile arm | yes |
| attack period `+0x134`/`+0x135` | the two template columns, **assigned over** by `@.charge`/`@.relax` | yes |
| speed `+0x8c` | the `speed` column (ctor 10) — no `reaction` formula on this arm | via the fold's `+0xd8` |
| healthMax `+0x96` | the `healthMax` column (ctor 30) — no XP term on this arm | via the fold's `+0xdc` |

## Installed Units definitions

The installed Units table has 56 parameterized rows with 55 parameters each.
attackKind is−1 or 3; Bat_Sonic and Bee use 3. Equipment strings contain at
most one weapon and no Shield. Installed reach values are 1,4,5,8,20;
Pike and Long Sword retain reach 1 because their range column is−1. These
are installed data values, not arbitrary-template limits. The constructor
and slot map above determine behavior for each authored field.

## Owner field, `actor+0x14`

Set by the ALM spawner from the placement's type-5 group id through the player manager
`[L00380]` (`L02121`…`L06024`). It is a **`Player`** (`0x70` B, ctor `R0201`).
Three of its fields are read outside the shop:

| field | meaning | who reads it |
|---|---|---|
| `+0x28` | Full control dword. Join writes 0, the constructor writes 1, and one scenario arm writes 2; authored copies accept other patterns. `UNIT-OWNER-009` is partially retracted for its universal value/authorship interpretation | The bounded catalog has 27 actor reads,26 of which feed predicates; zero gates route-budget eligibility and victim experience exclusion — ALM-140, SESS-072 |
| `+0x38` | money (`SHOP-BUY-009`); defaulted to 100 on the join path | the shop |
| `+0x58` | `95`, the percentage `vt+0x50` scales `manaMax` by into `actor+0xa0` | `R0836`, `R0280` |

Control zero reaches the footprint test for the flat1000-generation route
budget; the override still requires that test to pass. A victim with control
zero is excluded from experience payout. Nonzero values with a zero low
byte, including `0x100`, remain nonzero at both dword consumers. These local
predicates retain the supported clauses of the partially retracted
`UNIT-OWNER-009`. — ALM-140

## Unit scaling setting

`[L00285]+0x84` is a dword on the server singleton with **exactly three values**. A consumer
that instantiates a map must carry it; a consumer that resolves a hit need not, because the state
is read at spawn and thereafter lives in the actor's own stat fields.

| `+0x84` | what the spawner does to the actor |
|---|---|
| 1 | `actor+0x96 := ftol(healthMax × 0.66)`, then `actor+0x94 := actor+0x96` |
| 2 | nothing |
| 3 | `actor+0xa6 += 50`, `actor+0xbe += 50`, `actor+0x96 := ftol(healthMax × 1.5)`, then `actor+0x94 := actor+0x96` |

`0.66` and `1.5` are the doubles at `L12641` / `L12642` (the display uses a second pair with
the same values). The spawner's second guard is `server+0x0c == 0`, the single-player condition.

**Where the value comes from.** The constructor defaults it to `2`; three sites in the campaign
module set it to `campaign+0x65c + 1`; the save's load arm restores it but **only when
`1 <= v <= 3`**, which is where the value set is stated by the image rather than inferred.
`campaign+0x65c` is the selected index of a **three-button control on the character pre-create
screen**, drawn from `graphics\interface\chrgen\PreCreate\Levels\level0..2`. The control carries
no text, so what it is *called* is not established (`UNIT-GATE-012`…`014`).

## Placement overrides

The `.alm` spawner `R0151` applies guarded type-6 overrides after
the difficulty adjustment. The four base-stat bytes precede its explicit
re-derivation call (the virtual call through slot offset 0x50 at `L04446`); current health,
mana, +0xbe/+0xc0, protection and skill overrides follow that call.
Sentinels suppress their individual stores. This is an ordering within the
spawner, not an unconditional initialization or first-tick contract
(`UNIT-PLACE-034`, `UNIT-PLACEFRONTIER-099`).

| runtime record | actor | absent value |
|---|---|---|
| `+0x28`, `+0x2b`, `+0x29`, `+0x2a` | `+0x84` Body, `+0x86` Reaction, `+0x88` Mind, `+0x8a` Spirit | `0` |
| `+0x20` u16 | `+0x94` current health | `-1` |
| `+0x24` u16 | `+0x9a` current mana | `-1` |
| `+0x2d`, `+0x2e` | `+0xbe`, `+0xc0` | `0` |
| `+0x37 + i`, `i = 0..4` | `+0xc4 + 2i`, the five elemental protections | `0` |
| `+0x31 + i`, `i = 1..5` | `+0xa8 + 2i`, five of the six skill words | `0` |

The two byte-run loops differ in one place: the protection loop initialises its index to
**0** and the skill loop to **1**. So all five protection bytes the record carries are
applied and only five of the six skill bytes are — `Skill.General`, slot 0 at `+0xa8`, is
the one a placement record cannot set, although the record carries a byte for it and three
shipped placements author it (`UNIT-PLACESKILL-086`, `UNIT-PLACERESIST-087`). Because the
two-run block follows the explicit re-derivation, its stores follow that local
call. Human derive can rebuild protections and skills; Units bind the separate
mana-floor routine instead (`UNIT-DERIVE-003`, `UNIT-PLACEFRONTIER-099`).
No later native lifetime guarantee follows from this local order.

Installed placements leave current mana and the actor+0xbe override absent.
Other tail values can be authored, including actor+0xc0 and skill overrides;
absence in most records does not remove their consumer rules.
— UNIT-PLACEIDLE-088

The placement flags have arm-specific scope. Inside the Human band, bit 0
selects NPC. Ordinary Human constructors receive exactly `flags & 0x80`
as a separate third argument; their initializer uses zero to allow the
ordinary definition-equipment loop and nonzero to skip it. NPC passes zero
there and uses a separate Hero-mode argument. The secondary-key/bit-2
stores to actor+0x4b apply on the type-key Human arm, and only for a nonzero
secondary low word on the definition-ID arm. Neither store applies to NPC
or Units (`ALM-FLAGPATH-109`, `UNIT-PLACEGEAR-098`).

The direct initialization caller processes structures and loot after the
placement spawner. A loot item selected for actor equip can reach Human
virtual +0x3c, then actor virtual +0x38, then Weapon virtual +0x38. Weapon
equip directly invokes actor virtual +0x50 after installation, admitting
another Human derive before initialization returns. This is a conditional
original dispatch chain; no particular installed placement or native first
tick was observed reaching it. First-tick override survival, complete actor
lifetime and later save persistence remain Unknown (`UNIT-PLACEFRONTIER-099`).

Order for a placed Human: the stock record with its ten items, a derive, the map's attributes, a derive, then the map's nonzero defence, absorption,
protection and skill bytes as stores, and last the bag. An item of a bag entry with a unit id is put on when its word at `+0x28` is not 0, else it goes to the pack; an
entry with no unit id becomes a sack. A weapon put on derives again and removes the authored words. Armour or a shield adds its block to the
authored defence, after the block of a replaced piece is taken off it. It derives too, and drops the authored words, when the whole number load / capacity changes, when
a piece put on or taken off carries an effect, or when the shield takes a two-handed weapon off. (UNIT-764)

## Client drawable creation

The client builds a unit's drawable in the message dispatcher `R0509`. It allocates `0x1b0`
bytes and constructs a `CUnit`; it constructs a `CAirUnit` only when the creation mask lacks the hero
range and the class record's `Z` is nonzero. Four other routines allocate or construct `CUnit` objects
(the dialogue-speaker synthesizer, the character screen and its helper, a static scratch object);
none constructs a `CAirUnit` (`UNIT-141`).

Drawable flag word `+0x18c` bit 0 is set in play by one unit-path store: the hero arm of
`R0590` for an id in `[0x20,0x40)`. An id reaches the arm through a Humans constructor mode
other than 0, which replaces `typeID` with `gender + 0x21` or `+ 0x23`. No Humans or Units row holds
an id in `[32,64)`, so a table-driven unit cannot reach the arm. The character-screen previews pass mode 1, the
three tavern-hire sites pass 0, and 4 of the 464 shipped map placements have mode 1. The modes of the primary-hero
and `AddHero` sites were not traced; loaded units are not established (`UNIT-140`, amended). The hero whom the map of mission 100
places was seen: bit 0 is set at the first paint (`UNIT-140`, `ANIM-797`).

A person called by `#summon hero` with a name that has no `Humans` row (`F_Kadagan`) has 0 at `+0x3c`; the program ends when he dies (seen with health written; `UNIT-1007`, High / Medium).

A body from the Units constructor `R0501` has no mode, so creation leaves bit 0 clear (Medium that no
later store sets it) and the class table draws it: every `#summon` name that matches a Units row, and the Ghost of Control Spirit. The Ghost
is sent once, with class 69, stage 0 and no equipment message. It stands in an ordinary unit's place
from the first frame, with no fade or rise (Medium for the picture) (`UNIT-524`).

## Unknowns

`R0665`'s tier/material parse and the `{castSpell=…}` suffix; the six unread constructor
call sites, i.e. whether any path creates a unit without the fold; `R0146`, the only
routine outside the equip pair that writes reach; `R0590`, the client-side consumer of
the prototype cache; `Player+0x5c`, the second gate on the experience payout; and whether
anything changes `Player+0x28` after setup.

## Missing Player and temporary casters

The selected map start path refuses a type-6 record whose owner names no
existing Player before actor construction. That record has no actor, Group
or order fields (`AI-476`).

The composed script-cast creation interpretation is Medium: a temporary
Unit retains null Player `+0x14`, Group `+0x70` and admission `+0x3c` through
the named route. The local zero stores, explicit separate-list append and
direct action stores `0xd`/`0xe` remain High. Unread same-actor calls
`R1624` and `R0184`, and builder helpers `R0289`, `R0462`,
`R0463`, `R0915` and `R0464`, leave later assignment or registration
open. Conversion binding to a resolved Player is Medium; its parameter
table `L12450` is not decoded as semantic table values. Resolver miss,
publication predicate and transfer/removal instructions remain High.
Full scheduling, indirect registration, null-owner spell outcomes and
persistence remain Unknown (`AI-477`).

## Attack kind above 3

The Units streamer stores a damage pair for attack kinds 3 and below only: kind 0 or below to `+0xb4`/`+0xb5`, kind 1 to `+0xb7`/`+0xb8`, kind 2 negated to `+0xb9`/`+0xba`, kind 3 to `+0xb4`/`+0xb5` with `actor+0x4c` bit `0x10`. A kind above 3 stores nothing in the streamer window `R0180..L19142` and the constructor default stands; no parameterised Units row of the shipped `Data.bin` has one (UNIT-176).

## Defence bytes at creation

For a creature built by the Units constructor chain, the strike reduction byte `+0xce` is cleared with the block at `+0xbe` and is not streamed (slots 24 to 28 land `+0xcf..+0xd3`); the end-of-creation fold adds the modifier byte `+0x10e` onto it; `L17042`, `R0657`, `R0210` and the equip routines also write the `+0xbe` block and are not excluded (`UNIT-196`, Medium). The protection bytes `+0x10e..+0x113` are cleared with the modifier block; the only direct store is the constant 100 from three routines (`R0823`, `R0065`, `R0430`; four call sites; `HERO-MODDK-161` names them as the chargen and fresh-hero routine, the `.ini` Humans arm and the `+god` order arm); the join `R0064` is not a caller (`UNIT-197`, Medium). Shipped Armor and Shield blocks add zero to these bytes (`ITEM-ARMFOLD-033`, whose event-order clause is retracted; only its block-fold statement is cited here), no effect arm stores into them (`ITEM-EFFARM-146`) and weapon equip stores none (`HERO-MODDK-161`); the attach slot `+0x3c` of a Units creature, a block loaded from a save and the callees of `vt+0x50` are unread.

## Mana floor at placement

The type-6 spawner calls the class derive (`vt+0x50`) before it stores the owner at `actor+0x14`; the base
constructor stores `+0x14` = 0, so at that call the derive takes its null arm and the floor word `+0xa0` is maximum
mana `+0x9c`. The loader's loot setup can derive again with the owner set (an equipped weapon's `vt+0x50` call), so the
floor of a unit with an equipped weapon after load is not shown to be maximum mana (UNIT-239, High / Medium). — UNIT-239

First-game Humanoid order bytes at mission start: `+0x40` 0, `+0x44` 0 and `+0x71` 1, from the order constructor, unless a start script issues Wimpy; the Humans streamer writes none of the three, and a save census of 131 Humans agrees (`AI-1381`, High / Medium).

In EN runs all Humans of missions 10, 60 and 151 had the order bytes `+0x40`, `+0x44` and `+0x71` at 0, 0 and 1 at
sub-ticks 5 to 7 (AI-1534).

First-game regeneration visits only the on-map list. An actor a script took off the map is saved with bit 0x8 of `+0x4c`, comes
back from LOAD still off the map and does not regenerate until it is placed again. — UNIT-391

A map can equip a placed unit: an owned type-8 element whose 16-bit word is nonzero goes through the unit's equip slot. By the
code a flagged potion is drunk while the map loads (Medium). Stored saves of unrecorded writers show both outcomes, so the
runtime outcome is Unknown. — UNIT-392

A shield given to an actor of the Units table is put on: the slot tests the shield's row number only, nothing of the wearer. The old
shield, or a two-handed weapon in hand, goes to the pack. — ITEM-364

Units of classes 0x47 and 0x48 get their spells from constants in the code. Class 0x47 has four lists by its tier byte `+0x4b`:
1 has 2, 3, 13; 2 has 2, 3, 11, 13, 27; 3 has 2, 8, 11, 14, 27; 4 has 2, 8, 11, 14, 17, 20. Class 0x48 always has the last list. — MAGIC-884

In one EN run a script number still named its actor after the LOAD, though a memory edit had brought its health below 0 before the SAVE (UNIT-387). In another
EN run the number of a unit whose body was gone (death by a write) still named an object that is not in the actor list (SAV-1968).

## Numbers and placement of made actors (first game)

- First game: a person made from a Humans row whose own things add to a weapon skill has the addition twice, and one copy stays in the base when the thing is off (HERO-460, High; UNIT-352 as amended). One shipped row has such a thing; it stands on no campaign map, only on one EN network map (HERO-460, High; the number in play: Medium).
- First game: known spells -1 in a Humans row means all 28 spells, if the row gives maximum mana above 0: the word is used as a bit mask, and no skill, level, difficulty or map is read. At mana 0 or below no book is made (MAGIC-1163, High).
- The map spawner stores the unit number `+0x08`; no store by another maker is known (Medium). The heap block is not cleared, so a hero, a hired man and a
  summoned creature then hold leftover memory there (Medium). It was 0 in 33 saved records of made heroes. LOAD restores the saved number (UNIT-697, High / Medium).
  No trigger of a shipped campaign map names the number of a person carried to it (UNIT-735, High / Medium).
- `#summon` places a creature within -1 to +2 cells of the hero by 6 random tries, then in the 3 by 3 square in order. No free cell: the creature is deleted.
  In mode 1 a Humans row becomes a player character with type 0x21 or 0x23 plus the sex bit (UNIT-698, High / Medium).

## The unused check of a map object (first game)

The map objects of the client carry a check of position, offsets and picture number. X and Y must lie from 7 cells inside the near edge to 7 cells before the far edge, the picture
number in 0..256, the offsets from -1 cell to 8 cells before the far edge. Its nine tables share one body. No call of it was found, so no path that shows its report was found
(UNIT-758, High / Medium).

- First game: no code read writes a creature's authored Shooting byte after placement (Medium: no block copy); a person loses it at his first derive. The two mission-110 files read that hold 0 have no recorded writer (UNIT-787, High / Medium / Unknown, amending UNIT-352). A fresh mission 110 saves 3 for units 7, 9, 16 and 47 to 54. A creature keeps its authored Shooting value (UNIT-787).

## Unread routines of the client, seventh part (first game)

- Map file unit on a border cell: moved into 8..size-9, then tested; only a taken or blocked cell removes it (ROM1, mission and multiplayer). ROM2 EN moves it too, but with Session +0x74 set a row under 12 is refused (R2-ENGINE-2094) (TERR-408, High / Medium).
