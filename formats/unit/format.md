<a id="unit--the-non-hero-actor-template--instance--combat-inputs-partial"></a>

# Non-hero actors and structures

Actor creation binds Data.bin definitions, ALM overrides and owner state to
simulation fields. The Units arm streams its defined slots once and has no
Human derive routine. Building interaction and cell registration follow
separate class predicates. — UNIT-STREAM-001, UNIT-EQUIP-005,
UNIT-SPELL-007

Human state is in [HERO](../hero/format.md); item effects and equipment are
in [ITEM](../item/format.md).

<a id="what-this-covers-and-what-owns-the-rest"></a>

## Creation and interaction inputs

| Input | Role |
|---|---|
| Data.bin Units row | Base actor slots, equipment and spell definitions |
| ALM placement | Class, cell, owner, group and conditional overrides |
| Owner and difficulty | Creation-time health/combat adjustments |
| Building class and cell references | Interaction, damage and footprint registration |

Construct the actor, bind its definition, stream the Units slots, construct
equipment/spells and perform the one-time fold. The Units arm has no Human
derive routine. Later combat and Building operations use their own class
gates, while presentation consumes separate drawable state.
— UNIT-STREAM-001, UNIT-EQUIP-005, UNIT-SPELL-007

A `-1` cell skips its slot's store and the stream still advances; slots 0..37 are streamed, the builder reads slots 37 and 48..53 beyond them, and a unit built from the `Ghost` row therefore gets no item array and no spell and leaves every offset no slot writes to the constructor and to the builder tail (`R0840`, virtual slot `+0x54`, `R0471`, `R0181`), which are unread (Medium). — UNIT-191

In `R0037`, health 0 takes the wind-down arm: action and state 0; with `+0x13c` = 0 it sets stage 1 and a count, and at the count's end a movement byte above 1 sets health -1000 and, at -10 or below, action 0x10; no executor call lies on that path. Whether a raised Ghost starts with `+0x13c` = 0 and on which tick the routine first runs are unread (`UNIT-224`, Medium). A unit's blow that misses or deals 0 still records the attacker in the victim's `+0x40` and writes no `+0x44` in the strike and resolver range (`UNIT-225`). For a Ghost born at health 0 the arm lasts 13 ticks and ends at stage 5.

## Reference map

| Reference | Contents |
|---|---|
| <a id="which-file-carries-which-number"></a><a id="creation-in-order"></a><a id="the-slot-map-units"></a><a id="there-is-no-derive"></a><a id="the-combat-inputs"></a><a id="corpus-both-shipped-roots-en-and-ru-worldres-different-files"></a><a id="the-owner-actor0x14"></a><a id="the-setting-that-scales-a-unit"></a><a id="what-the-placement-record-overrides"></a><a id="open"></a><a id="definition-sources"></a><a id="creation-sequence"></a><a id="units-slot-map"></a><a id="derived-state-boundary"></a><a id="combat-inputs"></a><a id="installed-units-definitions"></a><a id="owner-field-actor0x14"></a><a id="unit-scaling-setting"></a><a id="placement-overrides"></a><a id="unknowns"></a> [Definitions and creation](creation.md) | Definition streams, constructors, equipment and difficulty |
| <a id="clickable-structures"></a><a id="scope-and-interaction"></a><a id="physical-orders-against-a-building"></a><a id="multi-cell-building-area-targets"></a><a id="mission-10-cell-entry-caster"></a> [Buildings, interaction and cell casters](structures.md) | Interaction selectors, damage, casters and footprint cells |
| <a id="what-the-information-display-is-given"></a><a id="what-class-it-is-drawn-as-unit-appear-030"></a><a id="the-name-a-unit-is-shown-by-unit-name-039unit-nametab-041"></a><a id="information-display-state"></a><a id="drawable-class-unit-appear-030"></a><a id="display-names-unit-name-039unit-nametab-041"></a> [Actor presentation and names](presentation.md) | Panel fields, names and drawable selection |

Runtime member offsets identify original in-memory fields. Wire offsets and
byte order are stated separately in the relevant layouts.

EN run: `#summon hero` with `F_Kadagan` and with `M141_MageTooth` makes persons of drawn classes 0x22 and 0x24. SAVE and LOAD keep figure, class, place and
health. — UNIT-747 (Medium)

EN run: the five skill words at `+0xaa` of two placed persons of mission 41 held 70 five times (unit 38) and 50 five times (unit 40) at the first tick and 9 s
later; word 0 was 0x14. — UNIT-749 (Medium). A lone Shooting value of 3 is stored the same way (UNIT-787).

EN run: a unit a script took off the map leaves nothing in its cell: no figure, no map dot, no pointer change, no id under the pointer. An attack order there
goes out as a move and the hero walks onto the cell. — UNIT-750 (Medium)

- First game: a script stores defence or absorption in the live word only. A person loses it at his next derive, as at a protection's start and end; a creature keeps it through a derive. A SAVE writes the live word and LOAD restores it (UNIT-786, High / Medium).
- First game, mission 151: the script renews four Protections on four guards every 16 sub-ticks; the four Protection words read 95, also in a SAVE and after its LOAD; Astral reads 25. Its absorption of 200 stands for 2 sub-ticks of each 16 (UNIT-997, High / Medium).

## Unread routines of the client, third part (first game)

- First game reads unit records at the start (and again in two message arms, sender unread), records of map objects, structures and shots at each mission. Pictures load at first use, also in mid-mission, and go at its end only (Medium); a missing file then ends the program (UNIT-831, High / Medium).
- First game: 29 calls of the game ask for the class of an object: a Shop, a Sack, a laid area, a damage effect or Armor, and on the client a unit, a structure or a flier. No rule was found that asks for a hero, a humanoid or a player by class (Medium) (UNIT-876, High / Medium).

## Unread routines of the client, fourth part (first game)

- First game: a thing deleted from the map frees its own lists and children; a dressed unit also its worn-item records and its own two picture sheets, a shot its trail list. Pictures of the kind stay. No own memory left behind was found (Medium) (UNIT-847, High / Medium, amended: ANIM-725).
- First game: no size limit found for picture, record, palette and shot lists (Medium). A structure, or a unit of a type outside 0x20..0x3f, without a record is not made, told only under -trace. A map object code is read with no bound test (UNIT-848, High / Medium).

## Readings of routines without a claim, part t (first game)

- First game: when the world is emptied each thing leaves its list before it ends, and an end that reaches map or script tests a pointer that is 0 once these are gone. No double end was found (UNIT-916, High / Medium).

## Dialogs, pages and settings of the client, unread routines (first game)

- First game: a shot asks for its target by number, so a new thing under that number gives it a new aim. A deletion counts the selection anew; the walk of the map things also drops an armed command. A damage number keeps the address of its unit and reads freed memory until its second is over (what is seen: Medium). Other holders were not read (ANIM-725, High / Medium, amending ANIM-635 and UNIT-847).

## Array and bucket operations

Six array destructors walk buffers with strides of 2, 4, 16 or 36 bytes. Only the last stride calls a cleanup for each record (UNIT-931). Word append returns the old count. A separate dword buffer replacement can retain a count without allocating storage (UNIT-933).

Two lookups shift an unsigned word right by four before taking the remainder by bucket count. Both compare the full word. One copies the matched value and one returns the node and reports the bucket even on a miss (UNIT-932).

## ROM1 program paths

Mission end and server shutdown call the same map destructor L27961. It clears the scratch list of
the cast search, the cell records (TERR-423) and four containers that were found unused (SAV-2013),
before the wrapper frees the map. A call on member +0x585cc returns immediately. (UNIT-953)
