<a id="hero--character-generation-and-the-derived-stat-graph"></a>

# Human characters and combat

Human state includes four primary attributes, six skill/experience slots,
equipment, modifiers and derived combat fields. Character generation and
map placement populate different initial inputs; the derive routine and
later consumers have explicit ordering. — HERO-STAT-001, HERO-COST-002,
HERO-BUDGET-004, HERO-EQUIP-017 (amended), HERO-MOD-016

Combat cadence is specified by HERO-CADENCE-112 through HERO-CADENCE-115 (amended). One actor routine runs a blow, a hand cast and an item cast on one phase byte and one
countdown; the branch differences are HERO-196, the distance term
HERO-197 (a blow adds it; Medium for the meaning of the distance; an item cast diverted at the phase-5 zero keeps it), the damage moment HERO-198 and shipped repeat intervals HERO-199.
Spell behavior is in [MAGIC](../magic/format.md); saved raw state is in
[SAV](../sav/format.md).

## Inputs and state transitions

| Input/state | Consumer |
|---|---|
| Body, Reaction, Mind, Spirit | Derived-stat graph, with caps before dependent formulas |
| Six skill/experience slots | Active weapon/school skill and award rules |
| Equipment and modifier block | Add/remove folds followed by the applicable derive path |
| Health, mana, target and action time | Regeneration, admission and ordered combat phases |

Character generation assigns class/sex/name and purchased attributes; map
placement has separate overrides. Equipment, spell effects and experience
can change inputs later. Apply each producer's specified recompute order;
restoring serialized state is a separate path, not a request to recreate all
fields from definitions. — HERO-STAT-001, HERO-EQUIP-017 (amended), HERO-MOD-016

## Reference map

| Reference | Contents |
|---|---|
| <a id="integer-conventions--read-this-before-any-formula-below"></a><a id="1--the-four-primary-stats"></a><a id="2--character-generation"></a><a id="6--the-class-discriminator"></a><a id="the-name-hero-name-079-hero-typed-080"></a><a id="integer-conventions"></a><a id="primary-attributes"></a><a id="character-generation"></a><a id="what-character-generation-puts-in-his-hand"></a><a id="class-discriminator"></a><a id="name-hero-name-079-hero-typed-080"></a><a id="character-generation-controls-hero-chargen-082hero-chargen-085"></a><a id="starting-templates-and-non-item-state"></a> [Character generation and identity](generation.md) | Attribute purchase, class/sex/name and identity |
| <a id="3--the-six-skill-slots"></a><a id="4--experience-and-how-a-skill-level-moves"></a><a id="skill-slots"></a><a id="experience-and-skill-levels"></a><a id="the-raise--R0810-vt0x5c-of-both-human-classes"></a><a id="the-loss--R0825-charged-by-conditional-repair"></a><a id="the-purchase--R0838-one-command"></a> [Skills and experience](experience.md) | Six-slot storage, level rules and awards |
| <a id="5--the-derive-R0280-vt0x50-of-both-human-classes"></a><a id="5a--step-15-the-modifier-fold-R0840actor0xd4-actor"></a><a id="5b--who-fills-the-modifier-block"></a><a id="derived-stat-sequence-R0280-vt0x50-of-both-human-classes"></a><a id="step-0-in-full--what-bounds-a-stat-in-principle"></a><a id="when-the-derive-runs-on-a-map-placed-person-and-what-its-inputs-are-hero-hp-071-hero-hp-072"></a><a id="modifier-fold-R0840actor0xd4-actor"></a><a id="modifier-producers"></a><a id="local-equipment-sequence"></a> [Derived attributes and modifiers](derived.md) | Ordered formulas, caps, equipment and effect folds |
| <a id="6a--how-the-character-is-drawn-hero-appear-040hero-appear-046"></a><a id="6b--the-twelve-slots-the-u16-in-each-and-where-the-sheets-come-from-hero-appear-047hero-appear-055-hero-figure-062"></a><a id="6c--composing-the-figure-two-surfaces-and-one-of-them-is-a-hit-map-hero-figure-057hero-figure-064"></a><a id="world-appearance-hero-appear-040hero-appear-046"></a><a id="figure-equipment-slots-hero-appear-047hero-appear-055-hero-figure-062"></a><a id="figure-composition-and-hit-map-hero-figure-057hero-figure-064"></a> [World and character-panel appearance](appearance.md) | World sprite and panel selection |
| <a id="6d--persistent-companion-joins"></a><a id="persistent-companion-joins"></a> [Persistent companion joins](party.md) | NPC/mercenary joins and mission continuity |
| <a id="7--resolving-one-hit-R0265-the-actors-vt0x4c"></a><a id="8--regeneration-R0654-the-actors-vt0x14"></a><a id="10--the-combat-loop-around-that-hit"></a><a id="hit-resolution-R0265-the-actors-vt0x4c"></a><a id="regeneration-R0654-the-actors-vt0x14"></a><a id="combat-loop"></a> [Combat and regeneration](combat.md) | Attack phases, damage, regeneration and callbacks |
| <a id="9--what-a-consumer-still-cannot-reproduce"></a><a id="unknowns"></a> [Unknowns](limits.md) | Unspecified fields and bounded execution paths |

Runtime member offsets identify original in-memory fields. Wire offsets and
byte order are stated separately in the relevant layouts.

## Network character file

A network character lives in the network character file in the current directory. Its name is
built from the format string at `L17914`: a fixed prefix, the slot index as four zero-padded
decimal digits, and the character-file extension. The text was read outside the committed
evidence (Medium). — HERO-213

| order | source | bytes | note |
|---|---|---|---|
| 1 | tag `AlCh` (`0x68436c41`) | 4 | the list accepts only this tag |
| 2 | store `+0x08` | 8 | file `+0x04`; an import value set when the character is made (HERO-240) |
| 3 | store `+0x10` | 32 | file `+0x0c`; the name, NUL-terminated |
| 4 | store `+0x30` | 32 | file `+0x2c`; the draft path stores nothing into these object bytes (no store found in the two zones searched); value Unknown (HERO-241) |
| 5 | flags `+0x70` | 4 | file `+0x4c`; bit 0 set ends the file here after row 8 |
| 6 | store `+0x74` | 4 | file `+0x50`; class/sex: bit 7 female, bit 6 mage |
| 7 | store `+0x90` | 28 | file `+0x54`: Body, Reaction, Mind, Spirit, skill index, face, main frame `+0x3b8` (HERO-241) |
| 8 | store `+0xac` | 28 | file `+0x70`; the draft path stores nothing into these object bytes (no store found in the two zones searched); value Unknown (HERO-241) |
| 9 | store `+0x78` | 56 | file `+0x8c`: money (`Player+0x38`), then `Player+0x48`, `+0x4c`, `+0x54` at `+0x90..+0x98`, copied from the payload's first 16 bytes; `+0xa4..+0xbf` repeat the creation fields (HERO-247). The character page shows the last three as monsters killed, players killed and deaths (MENU-555). The null-argument write stores 100, 0, 0, 0 in the object; a new character's file stops before this row (HERO-241) |
| 10 | six blocks of the client primary drawable | 16, 32, 16, 16, 4, 4 | file `+0xc4`; meanings unread (HERO-247) |
| 11 | store `+0xac` | 32 | file `+0x11c` |
| 12 | store `+0x8c` | 4 | file `+0x13c`; four bytes packed from the frame |
| 13 | twelve slot dwords, each nonzero one followed by its item entry | 48 + entries | file `+0x140`; a stored dword only marks the slot occupied; entries from `+0x170` (HERO-247, ITEM-281) |
| 14 | payload count, then the payload | 4 + 2 × count | 16 Player bytes, then the compressed archive of the hero (HERO-247) |

Gold is the dword at file `+0x8c` and again the payload's first dword (Medium: copy order).
No named field of the file holds experience or the carried items, which are in the compressed
archive (Medium): the archived Human's experience total and per-skill dwords and its
inventory, worn references and Spellbook. The unread spans of this table (`+0x9c`, `+0xa0`,
`+0xc0`, `+0xc4..+0x11b`, `+0x11c..+0x13b`, `+0x13c`) are not excluded as holders. Row 13
copies only the worn items shown on the figure. Sizes and offsets follow the pushed sizes;
that the write helper writes the pushed number of bytes is Medium (HERO-247).

| item entry | bytes | meaning |
|---|---|---|
| `+0` | 2 | picture word, `item+0x40` |
| `+2` | 1 | flags: `0x80` `item+0x14` nonzero, `0x40` pickup pending, `0x20` effects shown, `0x10` a kind-41 effect |
| `+3` | 1 | attribute count |
| `+4` | 1 | stream length L in bytes |
| `+5` | L | the element's attribute stream: a tag byte and a dword for tag 1 (price), a tag byte and a byte for the Armor, Shield, Weapon, marker and Effect attributes |

The entry is the compact item record without its count, which reads back as 1 (ITEM-281).
The meanings of the flags and the price wording are Medium; whether a worn item's stream
carries tag 1 is Unknown.

New Character, the last row of the character page, makes a draft: flags 1, class bits from
the `-female` and `-mage` switches, the name from `-name` or `Unnamed`, four stats 25 and skill
index 1 (HERO-240). Pre-create and the detailed page then set the name, the class bits, the
stats, the skill index and the face; Play sets flag bit 2 and writes the 140-byte short form
with flags 5 (HERO-241). No read field holds a weapon; the `0x48` message and the hero build
take none (HERO-244). File `+0x6c` holds main frame `+0x3b8`, which the dispatcher stores from
client message 14's dword `+0xa`; the list shows only files whose `+0x6c` equals it (HERO-242,
Medium: the value a server sends and the main-frame identity of the target are unread).

### Joining a hosted map with a stored file

On join the client sends message `0x48` when the stored flags have bit 0 set (the short form)
or the phase is 2. With bit 0 clear it sends `0xbe` with the stored payload when the payload
count is nonzero, and no character message when it is 0 (HERO-243).

| file field | `0x48` hero (`R0823`), for a participant with no primary hero |
|---|---|
| `+0x50` bits 6, 7 and `+0x68` low six bits | one of four templates and the face suffix; the template's equipment |
| `+0x54..+0x60` | hero `+0x84..+0x8a`, all four set to 25 when `140 - ΣT(stat)` is negative |
| `+0x64` | skill slot; value 10 unless `[L03937] == 2` and `server+0x0c == 0` (then 20); on a hosted map 10 (Medium); the weapon is the slot's literal on the value-10 arm (Medium) |
| `+0x0c` | the name, through the join packet and `Player+0x18` |
| none | money: `Player+0x38` keeps the join's value, 100 for a fresh participant (Medium on a hosted map) |

The table is HERO-244. Fields `+0x04`, `+0x2c`, `+0x4c`, `+0x6c` and `+0x70` are not carried.
A stat of 0 stays 0, since `T(0) = 0`; skill index 0 trains `General` and, on the value-10
arm, leaves a fighter with no weapon (Medium); a class/face byte of 0 (the packed byte of
message `0x48`) gives the suffix `.f5`; a skill index above 5 is
stored past the six slots, with an unread effect (HERO-245).

`0xbe` goes to the importer: the archived Human gives class, sex, stats, skills and items, the
payload's first 16 bytes give `Player+0x38` (money; Medium for the join's value being
replaced), `+0x48`, `+0x4c` and `+0x54`, and the
hero takes the participant's name. A server file for the participant, when present, is
imported instead. A zero import result refuses the character in network mode with
`server+0x150 == 0`, or builds a `0x48` hero with stats 25, skill index 1 and class/face
byte 1 (HERO-246).

The creation pages are shared with the campaign; outside the campaign phase Play writes this
file. In the campaign phase the writer `R2314` returns at once; other writers of the file
were not searched (Medium). The client rewrites the file when it is connected and `L17915`
accepts a character packet; the match of the server's packet to that handler is Medium. The
server exports from six direct call sites: join, reporter (network mode), the primary's
teardown (network mode, after adding 1 to `player+0x54`), the actor tick, disconnect (when
`server+0x150 == 0` in network mode) and `R2129`, a function that sets four stats to 10,
10, 10, 1 (its role is unread). Register-indirect calls were not searched. — HERO-214, HERO-215

The Player's counters: `+0x48` kills of types outside 0x21..0x3f, `+0x4c` kills of types inside, `+0x54` deaths of the primary hero. A kill counts only for a
killer of type 0x21..0x3f with health not below 0. The constructor writes 0, the character file and LOAD restore all three, and SAVE cuts `+0x4c` and `+0x54` at 32767. That
no other writer exists is Medium, and a second raise of `+0x48` has no found way. — HERO-286, HERO-215 (amended)

The client's hero arm takes class ids 32..63. A raised Ghost has class 69 and does
not reach it. — HERO-253 (amended). A figure made by the chat word
`#summon hero` with a name has class 0x21 to 0x24 and does reach it. — UNIT-741

## Name of the network character file

The name is `game%04d.chr`. A new character takes the lowest number from 0 that no listed file has. (MENU-487, HERO-213, High)

## Readings of routines without a claim (first game)

- First game: a server started with "-internetserver" checks a login, name and password, against `passbase.txt`; without the file, and on other servers, the login is refused with code 0. An accepted login gets command 14 with the server number, the one after "-serverid" or 28, and command 100 with server `+4`. The number ties a character to a server (SESSION-386, SESSION-379, High / Medium, amending HERO-242).
- First game: the server answers a join only on a line with a login mark. Own TCP/IP lines get it from an accepted login, all others when they open. A join whose "CD" word is above 0 and differs from the server's is refused; so is one with a taken name and other numbers, unless server `+0xc` is 0. The shop commands 0x32 to 0x36 carry one word, the unit; it must be the sender's own and stand at a Shop (SESSION-407, High / Medium, amending SESSION-379).

## Readings of routines without a claim, part s (first game)

- First game: the number in command 100 is the server's count of sub-ticks. The client keeps it as its clock and takes the time of day from it (SESSION-480, High).
- First game, map shop: without an open visit Buy and Sell do nothing and Undo logs a line. Leave on a network map seats the unit again though it never left, so that it stands in the list of units twice (Medium in play). A visit belongs to the Player, not to the unit (SHOP-462, High / Medium).

The login file check reloads records when the new signed time value is greater than the saved value (SESSION-379).

## Additional branch conditions

ROM1 keeps equal write times in Windows enumeration order. At L28082 CompareFileTime(new, kept) must return at least 1 to stop the scan. Both name arrays use the resulting index. (MENU-555)
