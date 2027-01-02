# Claim registry — HERO (character generation and the derived-stat graph)

Level 2 ledger. Index: [registry.md](registry.md) · spec: [`formats/hero/format.md`](../formats/hero/format.md). Legend: `✔ promoted` (also in the spec) · `● active` · `✖ retracted`. IDs are permanent.

Not a file format — the **simulation area** that turns a player's four numbers into a hero. It sits on
top of the placeable-definition database (`DAT-ACT-006` gives the actor its `Data.bin` row and the
field map `+0x84…+0x134`) and feeds the mover (`TERR-MOVE-056`). Opened by
[EXP-0063](../experiments/EXP-0063-hero-stats/), which read every routine below at instruction level.
The **spell** side of the same actor is [`magic.md`](magic.md); two rows here
(`HERO-REGEN-021`, `HERO-DAMAGE-022`) came out of that round and stayed in this ledger because their
subject is the actor's own fields.

Vocabulary is the **engine's own** wherever the image supplies a name: `Body` / `Reaction` / `Mind` /
`Spirit` are `scenario\npc.reg` key literals, the six skills are `Data.bin` column titles. Where the
image supplies no name the field is described, not christened.

Two integer conventions hold throughout and are stated once here rather than in every row:
`__ftol` (`R0279`) sets x87 rounding-control to **11, truncate toward zero**, and `IDIV` and the
`CDQ`/`SUB`/`SAR 1` idiom truncate toward zero as well. The **only** rounding-to-nearest in the whole
area is `R0824`'s `+0.5` before its truncate.

## Character generation and the derived-stat graph

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-DEFEAT-136 | The six-slot XP penalty belongs to one conditional repair operation, not to every death or campaign reload. | High / Unknown | ● active | [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| HERO-STAT-001 | A hero has exactly four primary stats, and their names come from the game's own registry keys. | High | ● active | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-COST-002 | One cost function serves the whole point-buy, and it is cumulative, not per-step. | High | ● active | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-BUY-003 | What a click does, and the four bounds. | High | ● active | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-BUDGET-004 | The budget is the literal 140, and it is `ΣT(stat) ≤ 140`. | High | ● active | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-HP-005 | Health maximum, three steps. | High | ● active (partially retracted) | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-MP-006 | Mana maximum, the same three steps on a different stat and the opposite class multiplier. | High | ● active | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-SIGHT-007 | Sight and carry capacity. | High / Unknown | ● active (amended, superseded, contested) | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-SPEED-008 | Speed, and the overload penalty that is the only place load touches anything. | High / Unknown | ● active (amended, partially retracted) | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-SKILL-009 | Six skill slots, not five and not ten — one shared set of five that the class renames, plus a `General` slot the sheet does not show. | High | ● active (amended) | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-XP-010 | RETRACTED twice over by EXP-0135. | High | ✖ retracted | [EXP-0063](../experiments/EXP-0063-hero-stats/), [EXP-0069](../experiments/EXP-0069-combat-loop/), **[EXP-0135](../experiments/EXP-0135-skill-raise/)** |
| HERO-COMBAT-011 | Attack, damage and defence — and two of the three are barely derived at all. | High | ● active (partially retracted) | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-RESIST-012 | The five elemental resistances share one source, and it is Spirit halved. | High | ● active | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-CLASS-013 | The derive has exactly two class-conditional edges, and `actor+0x4c` bit 2 is the fighter/mage discriminator. | High | ● active (amended, partially retracted, superseded) | [EXP-0063](../experiments/EXP-0063-hero-stats/), [EXP-0133](../experiments/EXP-0133-person-health/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |
| HERO-ORDER-014 | The recompute is one virtual method, it is reached only virtually, and its order is load-bearing. | High | ● active | [EXP-0063](../experiments/EXP-0063-hero-stats/) |
| HERO-CAP-015 | What bounds a stat after character generation: `stat = min(stat, 50 + (int8)actor[0xd4+i])`, the 50 hardcoded, the modifier written by effects alone, and the same for both classes. | High | ● active | [EXP-0064](../experiments/EXP-0064-hero-equipment/) |
| HERO-MOD-016 | `R0840` is not "the equipment pass" — it is a 27-instruction fold of a 0x40-byte modifier block, and the actor carries three parallel copies of one layout. | High | ● active | [EXP-0064](../experiments/EXP-0064-hero-equipment/) |
| HERO-EQUIP-017 | Equipment has separate attach and removal routines; Armor and Shield add into both defensive copies, while Weapon changes modifiers and invokes the derive. | High | ● active (amended, partially retracted) | [EXP-0064](../experiments/EXP-0064-hero-equipment/), [EXP-0288](../experiments/EXP-0288-equipment-event-order/) |
| HERO-ARMOUR-018 | `БРОНЯ` is `actor+0xc0` and its source is armour, through the second word of the 0x16 block; the sheet's two EXP-0063 mismatches reproduce exactly. | High / Medium | ● active (amended, partially retracted) | [EXP-0064](../experiments/EXP-0064-hero-equipment/), **[EXP-0104](../experiments/EXP-0104-combat-columns/)** |
| HERO-EFFECT-019 | An effect is one typed increment, and the game's own data file names all 49 kinds. | High | ● active | [EXP-0064](../experiments/EXP-0064-hero-equipment/) |
| HERO-CLASS-020 | The class bit reaches fifteen more edges than the derive's two, all of them in the effect dispatch — and `R0859` is its exact negation. | High | ● active | [EXP-0064](../experiments/EXP-0064-hero-equipment/) |
| HERO-REGEN-021 | Arithmetic/store amendment (EXP-0284): | High | ● active (amended, partially retracted) | [EXP-0065](../experiments/EXP-0065-magic/), **[EXP-0076](../experiments/EXP-0076-session-lifecycle/)**, **[EXP-0122](../experiments/EXP-0122-corpse-clock/)**, **[EXP-0284](../experiments/EXP-0284-regen-store-semantics/)** |
| HERO-DAMAGE-022 | The unit-target resolver uses a `(base, spread)` damage pair, not `(min, max)`. | High | ● active (amended, partially retracted) | [EXP-0065](../experiments/EXP-0065-magic/), **[EXP-0104](../experiments/EXP-0104-combat-columns/)**, [EXP-0270](../experiments/EXP-0270-structure-attacks/) |
| HERO-CADENCE-023 | An attack uses a per-actor three-phase countdown, but `attackChargeTime` and `attackRelaxTime` seed rather than equal its whole repeated interval. | High / Medium | ● active (amended, partially retracted) | [EXP-0069](../experiments/EXP-0069-combat-loop/), [EXP-0072](../experiments/EXP-0072-unit-stats/), [EXP-0234](../experiments/EXP-0234-action-cadence/) |
| HERO-TARGET-024 | The combat target is a second field, `actor+0x5c`, and the one auto-acquisition route read here uses the actor's own reach as its radius — not sight. | High | ● active (amended, partially retracted, contested) | [EXP-0069](../experiments/EXP-0069-combat-loop/), [EXP-0074](../experiments/EXP-0074-target-acquisition/) |
| HERO-REACH-025 | Reach is footprint-aware and lives in `actor+0x12c`; out of range the actor paths toward the target and leaves the attack state. | High / Medium | ● active (amended) | [EXP-0069](../experiments/EXP-0069-combat-loop/) |
| HERO-DEATH-026 | Death is a three-stage arm of the actor's own tick; the corpse keeps its cells until the dying countdown expires *and* its health is at or below −10, and `MOVE-ID-016`'s id release is confirmed from the death path's own instructions. | High | ● active (amended, superseded) | [EXP-0069](../experiments/EXP-0069-combat-loop/), **[EXP-0076](../experiments/EXP-0076-session-lifecycle/)**, **[EXP-0121](../experiments/EXP-0121-death-row/)** |
| HERO-KILL-027 | Experience is paid per landed blow in proportion to the health removed, only to a human class, and a kill also pays gold from three template columns. | High / Unknown | ● active (amended) | **[EXP-0069](../experiments/EXP-0069-combat-loop/)**, **[EXP-0135](../experiments/EXP-0135-skill-raise/)** |
| HERO-AGGRO-028 | Being struck does not give the victim a target — it makes the two *players* mutually hostile, and acquisition does the rest. | High / Medium | ● active (amended) | [EXP-0069](../experiments/EXP-0069-combat-loop/), [EXP-0074](../experiments/EXP-0074-target-acquisition/) |
| HERO-DMG2-029 | The `+0xb7`/`+0xb8` pair is a class's `physicalMin`/spread routed by the `attackKind` column; it is reduced by `target+0xc6` and never by absorption — and no shipped class takes that arm. | High / Medium | ● active (partially retracted) | [EXP-0069](../experiments/EXP-0069-combat-loop/) |
| HERO-CLAMP-030 | The blow's three components carry three different clamps, and only the physical one can leave its block negative. | High / Medium | ● active | [EXP-0104](../experiments/EXP-0104-combat-columns/) |
| HERO-AUTOHIT-031 | The auto-hit bit does two things, and the second one is published nowhere: it skips absorption. | High / Medium | ● active | [EXP-0104](../experiments/EXP-0104-combat-columns/) |
| HERO-HEALTH-032 | What reaches the health field, read at the write: `max(total, 0)`, subtracted 16-bit, with no guard on either side. | High | ● active (amended) | [EXP-0104](../experiments/EXP-0104-combat-columns/), **[EXP-0122](../experiments/EXP-0122-corpse-clock/)** |
| HERO-FOLD-033 | `R0845` folds fourteen fields, not two — the six damage-kind bytes among them, 8-bit and unclamped. | High | ● active (amended) | [EXP-0104](../experiments/EXP-0104-combat-columns/), [EXP-0433](../experiments/EXP-0433-effect-arms/) |
| HERO-DERIVE-034 | A hero's melee pair and its to-hit sibling are built by one routine out of additive terms, and the two ends of the pair do not carry the same terms. | High | ● active | [EXP-0105](../experiments/EXP-0105-damage-fold/) |
| HERO-FOLD-035 | The equipment fold into the `+0xa6` block is seven plain `ADD`s and one assignment — there is no multiply anywhere on the path from an item to a damage number. | High | ● active (amended, partially retracted) | [EXP-0105](../experiments/EXP-0105-damage-fold/) |
| HERO-STATDMG-036 | Of the four stats, only Body reaches damage and only Body and Reaction reach to-hit — established by an exhaustive read census inside the sole writer, not by failing to find one. | High | ● active | [EXP-0105](../experiments/EXP-0105-damage-fold/) |
| HERO-BARE-037 | The unarmed hero is the same routine with one gate closed, and below Body 32 he does literally zero damage. | High | ● active | [EXP-0105](../experiments/EXP-0105-damage-fold/) |
| HERO-SHEET-038 | The character sheet prints `[base, base + spread]`, which closes `HERO-ARMOUR-018`'s open display clause and makes every figure in this ledger directly comparable with what the owner reads on screen. | High | ● active | [EXP-0105](../experiments/EXP-0105-damage-fold/) |
| HERO-START-039 | A new campaign hero is handed exactly one weapon, chosen from ten string literals by a jump table on his one trained skill; which of the two sets he gets is a conjunction of two tests. | High / Medium | ● active (amended, partially retracted) | [EXP-0105](../experiments/EXP-0105-damage-fold/) |
| HERO-APPEAR-040 | What the wire carries about a hero's appearance is the actor's `typeID` and a face byte, under one mask bit — and the class accessor is nine instructions with no arithmetic in it. | High | ● active | [EXP-0113](../experiments/EXP-0113-hero-appearance/) |
| HERO-APPEAR-041 | The id range `[0x20, 0x40)` is the hero range, and for it the client throws the shipped class away: it banks two bits and forces the drawn class to `1`. | High | ● active | [EXP-0113](../experiments/EXP-0113-hero-appearance/) |
| HERO-APPEAR-042 | A player's character is drawn as whatever its visible equipment says, through a seventeen-arm name chain — the drawn class is DERIVED, and the derivation is a string comparison. | High / Medium | ● active (amended) | [EXP-0113](../experiments/EXP-0113-hero-appearance/) |
| HERO-APPEAR-043 | A hero's pixels do not come through `units.reg`'s `File` at all: the sheet is loaded by a composed path, and the directory is an armour material's `Path` out of `material.reg`. | High | ● active | [EXP-0113](../experiments/EXP-0113-hero-appearance/) |
| HERO-APPEAR-044 | It changes while the game runs: the appearance is recomputed on the ordinary per-actor state message, not only at creation, and the server picks the carrying opcode on the same hero range. | High / Unknown | ● active (amended) | [EXP-0113](../experiments/EXP-0113-hero-appearance/) |
| HERO-APPEAR-045 | Of `HERO-CLASS-013`'s two axes only one reaches the drawing: the sex bit is put on the drawable and neither routine that turns a drawable into pixels reads it. | High | ● active | [EXP-0113](../experiments/EXP-0113-hero-appearance/) |
| HERO-APPEAR-046 | The name-to-class mapping is confirmed by frame counts: every hero body sheet holds the frame count its assigned class record predicts, and the two that fall short lack only blocks a hero never reaches. | High / Medium | ● active | [EXP-0113](../experiments/EXP-0113-hero-appearance/) |
| HERO-APPEAR-047 | Only a humanoid actor ever ships visible equipment, the sender fans out one message per player, and the wire slot is the equipment slot minus one. | High | ● active | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-APPEAR-048 | The two equipment opcodes do not carry the same thing: `0x9c` carries twelve bare `u16`, `0x76` carries twelve serialised item records. | High | ● active | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-APPEAR-049 | The visible-equipment `u16` has four fields and every bit of it is consumed. | High | ● active | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-APPEAR-050 | Field B is the equipment slot number, and the corpus discriminates that against every neighbouring offset. | High / Unknown | ● active | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-APPEAR-051 | All twelve visible-equipment slots are read — by a routine `callto:` cannot see — and each occupied one contributes a per-item sheet under one of four figure directories. | High | ● active | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-APPEAR-052 | The ordered list slot 0 indexes is a shipped text file — `main\text\heropicture.txt`, 25 lines — and it is why one arm of the name chain is unreachable. | High / Unknown | ● active (amended) | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-APPEAR-053 | Nothing is composited over the world sprite: a held weapon is visible because the whole body sheet changes. | High / Medium | ● active | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-APPEAR-054 | The client's slot array is twelve wide, its entries are `0x24`-byte objects, and nothing outside the two message arms edits it. | High / Medium | ● active (amended) | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-APPEAR-055 | Slot 0's presence and the sex bit together select one of eight 48-byte blocks. | High / Unknown | ● active | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-APPEAR-056 | `spritesb.256` is drawn in the world, by the frame selector, at the same frame index as `sprites.256`. | High | ● active (partially retracted) | [EXP-0115](../experiments/EXP-0115-held-item/) |
| HERO-FIGURE-057 | The figure compositor renders the character TWICE, and the second rendering is not a picture. | High | ● active | [EXP-0119](../experiments/EXP-0119-figure-compositor/) |
| HERO-FIGURE-058 | The byte the stencil paints is the EQUIPMENT SLOT NUMBER, so the second surface is a hit map. | High | ● active (amended) | [EXP-0119](../experiments/EXP-0119-figure-compositor/) |
| HERO-FIGURE-059 | The draw order is program order, it differs between a mage and everything else, and the difference is three separate things. | High | ● active (amended) | [EXP-0119](../experiments/EXP-0119-figure-compositor/) |
| HERO-FIGURE-060 | Which of the two held layers is painted last is decided by a six-name predicate on the body the weapon selects. | High / Medium | ● active (amended) | [EXP-0119](../experiments/EXP-0119-figure-compositor/) |
| HERO-FIGURE-061 | The eight 48-byte blocks `HERO-APPEAR-055` selects between are VOICE BANKS, not geometry — and visible-equipment slot 0 is one of the four selectors. | High | ● active (amended) | [EXP-0119](../experiments/EXP-0119-figure-compositor/), **[EXP-0405](../experiments/EXP-0405-hurt-voice-bank/)** |
| HERO-FIGURE-062 | The second world blit is GATED, and `0x26` is the gate's key rather than the blit's argument — correcting `HERO-APPEAR-056`. | High / Unknown | ● active (amended) | [EXP-0119](../experiments/EXP-0119-figure-compositor/) |
| HERO-FIGURE-063 | The shipped name list is indexed with no bound in either direction, by both of its readers. | High / Unknown | ● active (amended) | [EXP-0119](../experiments/EXP-0119-figure-compositor/) |
| HERO-FIGURE-064 | Two of the thirty-four trigger arms are the only path to the equipment send outside the actor serializer, and NEITHER IS AUTHORED on either root. | High / Medium | ● active | [EXP-0119](../experiments/EXP-0119-figure-compositor/) |
| HERO-DWELL-065 | The dying countdown is a floor on the dwell, not the whole of it: the teardown fires on the first tick at which health is at or below −10, which may be the tick the countdown expires or any tick after it. | High | ● active (amended, superseded) | [EXP-0121](../experiments/EXP-0121-death-row/), **[EXP-0122](../experiments/EXP-0122-corpse-clock/)** |
| HERO-FINISH-066 | A corpse can still be struck, and −10 is where the image stops treating a body as a thing being fought — three sites say so, and the death arm's guard is the third. | High / Unknown | ● active | [EXP-0121](../experiments/EXP-0121-death-row/) |
| HERO-DYETICK-067 | `dyingTime` counts sub-ticks, not full ticks — the routine that decrements it is `vt+0x18` on three sibling vtables, and `vt+0x18` is what the server dispatches once per sub-tick. | High | ● active (amended) | [EXP-0121](../experiments/EXP-0121-death-row/) |
| HERO-REVIVE-068 | A body that has not been torn down is still a live actor with non-positive health, and the heal path is written to expect exactly that. | High | ● active | [EXP-0121](../experiments/EXP-0121-death-row/) |
| HERO-DECAY-069 | A corpse that has not been torn down is still on the live list, and the regeneration tick is what decays it: `vt+0x14` removes one health point every fourth full tick while health is strictly negative. | High | ● active (amended) | [EXP-0122](../experiments/EXP-0122-corpse-clock/) |
| HERO-ZERO-070 | Health exactly 0 is a fixed point of the entire tick: a ground unit reduced to it is a corpse that never decays, is never torn down and never returns its runtime id. | High | ● active | [EXP-0122](../experiments/EXP-0122-corpse-clock/) |
| HERO-HP-071 | `HERO-HP-005`'s gate clause is a misreading, and the `Data.bin HealthMax` column does not survive creation at all on the `Humans` arm — it is neither the value nor a gate. | High | ● active | [EXP-0133](../experiments/EXP-0133-person-health/) |
| HERO-HP-072 | What a map-placed person's health maximum actually is, and that the derivation runs at creation — twice. | High / Medium | ● active | [EXP-0133](../experiments/EXP-0133-person-health/) |
| HERO-SKILLUP-073 | A skill level does move in play, it moves by exactly one, and the routine that moves it is `R0810` — `vt+0x5c` on both hero vtables (`L04458`, `L04459`). | High | ● active | [EXP-0135](../experiments/EXP-0135-skill-raise/) |
| HERO-SKILLGATE-074 | Skill gain first requires `actor+0x0e` in `[0x21,0x3f]`; this admits player-character constructor mode, not every Human. | High | ● active (amended, partially retracted) | [EXP-0135](../experiments/EXP-0135-skill-raise/), [EXP-0192](../experiments/EXP-0192-mission20-party-boundary/) |
| HERO-SKILLLOSS-075 | An admitted repair charges all six experience slots; this is not a campaign defeat/next-entry rule. | High / Medium | ● active (amended, partially retracted) | [EXP-0135](../experiments/EXP-0135-skill-raise/), [EXP-0187](../experiments/EXP-0187-general-skill/), [EXP-0274](../experiments/EXP-0274-defeat-modes/) |
| HERO-SKILLBUY-076 | A level can also be bought, for gold, on one command — and this is the only shipped server operation that can raise `Skill.General`. | High / Unknown | ● active (amended, partially retracted) | [EXP-0135](../experiments/EXP-0135-skill-raise/), [EXP-0187](../experiments/EXP-0187-general-skill/) |
| HERO-XP-077 | `actor+0x130` is `Σ xp[i]` over the six per-slot experiences, maintained incrementally, and it equals `Σ S(skill[i])` only at creation. | High | ● active | [EXP-0135](../experiments/EXP-0135-skill-raise/) |
| HERO-DOLL-078 | The doll's face leaf is `graphics\equipment\<figure>\<face>.256`, and both halves of it are read off the drawable rather than out of any registry. | High | ● active | [EXP-0138](../experiments/EXP-0138-actor-pictures/) |
| HERO-START-081 | The character-generation command, selected templates, positional equipment cells and direct starting-weapon branch do not encode the document access item or change the purse. | High / Unknown | ✔ promoted (amended, partially retracted) | [EXP-0154](../experiments/EXP-0154-campaign-start/), [EXP-0221](../experiments/EXP-0221-valuable-documents/) |
| HERO-NAME-079 | `actor+0x80` is a `CString` and it is the actor's name — every actor has one, monster included, and it is per-instance rather than per-class. | High / Medium | ● active | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| HERO-TYPED-080 | The player's typed character name does not travel in the six-byte `0x48` command: it arrives beside it, as a `CString` at the request object's `+0x18`. | High / Medium | ● active | [EXP-0143](../experiments/EXP-0143-actor-names/) |
| HERO-CHARGEN-082 | Reset preserves the selected skill and every identity choice, but reconstructs the whole preview selected by them. | High | ● active | [EXP-0158](../experiments/EXP-0158-chargen-controls/) |
| HERO-CHARGEN-083 | Detailed Back is a return to pre-create, not a cancel of the campaign draft; stat and skill edits are discarded one transition later. | High / Unknown | ● active (amended) | [EXP-0158](../experiments/EXP-0158-chargen-controls/) |
| HERO-CHARGEN-084 | Name validation occurs at final Play's participant join, not at pre-create Forward: positive length, an exact two-name forbidden table, then duplicate and returning-character gates. | High / Medium | ● active | [EXP-0158](../experiments/EXP-0158-chargen-controls/) |
| HERO-CHARGEN-085 | The typed field becomes a live actor only in successful command `0x48`, after participant validation; a rejected Play has already consumed UI and preview state. | High / Unknown | ● active | [EXP-0158](../experiments/EXP-0158-chargen-controls/) |
| HERO-GENERAL-086 | `Skill.General` is slot 0 of the six-word hero skill vector: live `actor+0xa8`, experience `+0x1cc`; it has no maintained base copy. | High | ● active (amended) | [EXP-0187](../experiments/EXP-0187-general-skill/) |
| HERO-GENERAL-087 | The shipped `Humans` corpus uses General as authored data, not a constant or reserved column. | Medium | ● active | [EXP-0187](../experiments/EXP-0187-general-skill/) |
| HERO-GENERAL-088 | General's shipped hero producers are initialization, death loss, opcode `0x3d`, and archive load; no play award raises it. | High / Medium | ● active (amended) | [EXP-0187](../experiments/EXP-0187-general-skill/) |
| HERO-GENERAL-089 | The shipped pre-create, detailed generation, character information, and school paths do not display or select General. | High / Medium | ● active (amended) | [EXP-0187](../experiments/EXP-0187-general-skill/) |
| HERO-GENERAL-090 | General is the ranged-weapon accuracy skill. | High | ● active | [EXP-0187](../experiments/EXP-0187-general-skill/) |
| HERO-GENERAL-091 | General experience also contributes indirectly to maximum health and mana. | High | ● active | [EXP-0187](../experiments/EXP-0187-general-skill/) |
| HERO-GENERAL-092 | The two General bonus effect kinds are inert on a recomputing human, and there is no alternate live-General arm. | High | ● active (amended) | [EXP-0187](../experiments/EXP-0187-general-skill/) |
| HERO-GENERAL-093 | G2 has eight fixed-stage numeric boundaries, plus a dynamic aggregate boundary, fixed six-slot storage, a decoupled slot-0 price word, and data-indexed Sphere 0. | High / Unknown | ● active (amended) | [EXP-0187](../experiments/EXP-0187-general-skill/) |
| HERO-ITEMSKILL-096 | Item-spell experience belongs to the actor class arm, not to an item proficiency: plain Units receive none, and only player-character-band Humanoids can receive it. | High | ● active | [EXP-0191](../experiments/EXP-0191-itemcast-training/) |
| HERO-104 | The sheet's row formatter, its two fractional conventions, and what each reads. | High / Medium / Unknown | ● active (amended) | [EXP-0209](../experiments/EXP-0209-carried-weight/) |
| HERO-CADENCE-112 | A retained physical order applies again after `charge + rangedExtra + relax + U[0,3] + humanoidPenalty + 2` actor ticks; the final two ticks are scheduler boundary, not a stored cooldown. | High | ● active | [EXP-0234](../experiments/EXP-0234-action-cadence/) |
| HERO-CADENCE-113 | An equipped Humanoid adds a clamped weapon-weight/Reaction penalty to every attack or cast recovery. | High / Medium | ● active | [EXP-0234](../experiments/EXP-0234-action-cadence/) |
| HERO-CADENCE-114 | Player and AI ownership does not select a second attack/cast executor after an order is armed, and the two weapon-spell routes keep different cadence identities. | High / Medium | ● active | [EXP-0234](../experiments/EXP-0234-action-cadence/) |
| HERO-CADENCE-115 | Death cancels an in-flight action before dispatch; physical attack target validity is rechecked at start and application, but target death alone does not cancel the strike. | High / Unknown | ● active (amended, partially retracted) | [EXP-0234](../experiments/EXP-0234-action-cadence/), [EXP-0270](../experiments/EXP-0270-structure-attacks/) |
| HERO-JOIN-120 | The shipped persistent-companion population has five producer origins and ten conditional source variants. | High / Medium | ● active | [EXP-0242](../experiments/EXP-0242-joined-hero-payload/) |
| HERO-JOIN-121 | Brian's source is mission-40 unit 6 `npc25`, Humans row/server id 42 `PC_Paladin`, not a campaign `AddHero` grant. | High | ● active | [EXP-0242](../experiments/EXP-0242-joined-hero-payload/) |
| HERO-JOIN-122 | Mission-70 Naira exists only for a male primary and uses Humans row/server id 31 `PC_Naira_2`. | High | ● active | [EXP-0242](../experiments/EXP-0242-joined-hero-payload/) |
| HERO-JOIN-123 | Brian's six source levels are `[0,25,3,0,0,1]`, with per-skill XP `[0,9834,331,0,0,100]` and aggregate 10265. Mission-70 Naira's are `[0,24,5,0,0,38]`, `[0,8849,610,0,0,36404]`, and aggregate 45863. | High | ● active | [EXP-0242](../experiments/EXP-0242-joined-hero-payload/) |
| HERO-JOIN-124 | Brian's source-initial derived payload is B/R/M/S `41/39/25/21`, max HP/MP `157/0`, speed 18 and sight 1679 raw; mission-70 Naira's is B/R/M/S `39/41/22/26`, max HP/MP `177/0`, speed 20 and sight 1669. | High / Unknown | ● active | [EXP-0242](../experiments/EXP-0242-joined-hero-payload/) |
| HERO-JOIN-125 | Brian joins with zero carried and seven worn count-1 instances: | High | ● active | [EXP-0242](../experiments/EXP-0242-joined-hero-payload/) |
| HERO-JOIN-126 | Every shipped join variant becomes a full permanent Human hero owned by player 1, but not the primary hero. | High | ● active | [EXP-0242](../experiments/EXP-0242-joined-hero-payload/) |
| HERO-JOIN-127 | Only the town producer has an explicit consumed campaign grant: mission 30 `AddHero=22`, cleared after activation. The four map transfers contain no destination-roster identity guard. | High / Medium | ● active | [EXP-0232](../experiments/EXP-0232-sav-campaign-state/), [EXP-0242](../experiments/EXP-0242-joined-hero-payload/) |
| HERO-JOIN-128 | EN and RU select the same ten conditional source rows and produce identical numerical, progression, spell, item, price, presentation-selector and ownership payloads; only localized display-text bytes differ. | High | ● active | [EXP-0242](../experiments/EXP-0242-joined-hero-payload/) |
| HERO-FIGURE-144 | The hero fighter's large figure has a separate colour-only background. | High / Unknown | ● active | [EXP-0368](../experiments/EXP-0368-hero-back/EXP-0368.md) |
| HERO-DYINGTICK-145 | The per-tick actor routine's dying branch never reaches the order machine and force-clears `actor+0x50`/`actor+0x54` to 0 on every dying tick, not only the first. | High | ● active | [EXP-0385](../experiments/EXP-0385-dying-and-crossing-tick/EXP-0385.md) |
| HERO-CROSSHOLD-146 | A crossing tick cancels the attack cycle's own phase rather than freezing it, and the permitted archive holds no crossing actor with a live countdown; LOAD still repairs neither `actor+0x6c` nor `ord+0x09`. | High / Unknown | ● active | [EXP-0385](../experiments/EXP-0385-dying-and-crossing-tick/EXP-0385.md) |

### HERO-DEFEAT-136

**The six-slot XP penalty belongs to one conditional repair operation, not to every death or campaign reload.** `R0825` has one direct caller `R0823@L03849`. The accepter's existing-primary arm zero-extends stage byte `actor+0x13c` (a zero-extending byte load) and charges only when it is nonzero; it then restores HP/MP and the loss leaf clears stage through `R0672`. The leaf multiplies each of six signed-dword XP values by 9, divides by 10 with truncation, recomputes their total and inverse-derived levels, and snapshots bases 1..5. The accepter has exactly three direct sites and no additional stored-address candidate in the PE scan: reporter `L03850` (mode nonzero plus latch, entry-active and HP gates), session-space opcode `0x48@L03847` (resolved player, no mode/latch predicate; existing staged primary is chargeable if such a command is delivered), and `0xbe@L03851` (reachable only inside `player+0x34 == 0`, hence fresh creation, not repair of an existing dead primary). The observed `0x48` producer `R0822` is reached by character acceptance `R0821`; no failure-menu replay of it was found. Direct heal wrapper `R0671`, retained-character teardown `R0826` and imported-character continuation `L03852` clear stage/restore without the XP leaf. Campaign exit therefore does not establish deferred penalty on next entry.

**Confidence.** High for complete discovered call-site set, opcode table and distinct local gates; producer exclusivity beyond the stated scan and delivery of a staged-primary `0x48` from ordinary UI remain Unknown. No runtime XP loss is claimed

### HERO-STAT-001

*(amended by EXP-0066: **two further independent witnesses of the same crossed order**, neither of them the chargen panel. The object serialiser pair carries the four stats over the wire as **single bytes** — `R0059` reads `byte [actor+0x88]` at `L03853` and `byte [actor+0x8a]` at `L03854` under the dirty bit `0x20000000`, and `R0151` reads them back `MOVZX` from stream bytes `+0x28 → +0x84 Body`, `+0x2b → +0x86 Reaction`, **`+0x29 → +0x88 Mind`**, **`+0x2a → +0x8a Spirit`** (`L03855`/`L03856`/`L03857`/`L03858`), each write skipped when the byte is 0. And `R0590` writes the campaign record from the live actor in the same crossing — `+0x84→+0x138`, `+0x88→+0x139`, `+0x86→+0x13b`, `+0x8a→+0x13a` (`L03859`…`L03860`). So the binding now rests on the registry key literals, the effect dispatch's kind names (`HERO-EFFECT-019`), the serialiser's field order and the record copy — four directions. The **byte width of the wire** is a second ceiling on a stat independent of `HERO-CAP-015`'s.)* **A hero has exactly four primary stats, and their names come from the game's own registry keys.** `R0591` reads one of `scenario\npc.reg`'s four archetype sections — `MaleFighter` / `MaleMage` / `FemaleFighter` / `FemaleMage`, selected by `screen+0x74 & 0xc0` — and the key literals bind the slots: `Body → screen+0x90` (`L03861`), `Reaction → +0x94` (`L03862`), `Mind → +0x98` (`L03863`), `Spirit → +0x9c` (`L03864`), plus `Skill → +0xa0` and `Face → +0xa4`. `R0808` carries those four words into the `Human` actor at **`+0x84 / +0x86 / +0x88 / +0x8a` (u16)** and, truncated to a byte, into the campaign character record at **`+0x138 / +0x13b / +0x139 / +0x13a`** (`L03865…L03866`, four `MOV`-pair sequences). The chargen panel reads them back in **display order** `0x138, 0x13b, 0x139, 0x13a` → rows 0..3 (`R0827`), so the screen's Сила / Ловкость / Разум / Дух are **Body / Reaction / Mind / Spirit** in that order. Four and only four: the panel loop bound is 4 (the compare at `L03867`), the record bytes are contiguous `0x138..0x13b`, and the acceptance test charges exactly four costs

**Confidence.** High (every hop is a named instruction and the naming rests on the registry's own key strings, not on order or on testimony)

### HERO-COST-002

**One cost function serves the whole point-buy, and it is cumulative, not per-step.** `R0824(n) = ftol(0.349 × pow(1.15, n−1) + 0.5)` — `1.15` is the double constant pushed inline as the dwords `0x3ff26666` and `0x66666666` and is `pow`'s **first** argument, i.e. the base; `0.349` is `[L03868]` (the multiply at `L03869`), `0.5` is `[L02973]` (`L03870 FADD`), and `R0279` truncates. It returns the **total** cost of one stat standing at `n`. A `+` click charges the first difference `T(v+1) − T(v)` (`R0828`) and a `−` click returns `T(v) − T(v−1)` (`R0829`), so **the refund is exactly symmetric by construction**: `refund(v) == cost(v−1)` on every `v ∈ [16..45]` (`evidence/point-buy.txt`). The cost **escalates**: 1 point per step through the low twenties, 22 points for the last step 44 → 45. Instrument: `EnumRefs callto:R0824` on the repaired table — **8 hits, 3 owners, 0 in orphan/undisassembled code**, covering `.rdata` slots, so no second cost function exists on any enumerated route; blind to a call through a register Ghidra resolved to no target

**Confidence.** High (the routine is read instruction by instruction, the two callers are read, and the symmetry is an algebraic consequence of the shape rather than an observation)

### HERO-BUY-003

**What a click does, and the four bounds.** `R0830(panel,row)`: read `v = panel[0x1d0 + 4·row]`, compute `cost`, **refuse if `panel+0x1f0 < cost`** (`L03871`/`L03872`), **refuse if `v ≥ 0x2d = 45`** (`L03873`/`L03874`), else `v += 1` and `pool -= cost`. `R0831(panel,row)`: compute `refund`, **refuse if `v ≤ 0x0f = 15`** (`L03875`/`L03876`), else `v -= 1` and `pool += refund`. Both then call `R0832`, which writes the four values back to `screen+0x90…+0x9c` and rebuilds the preview actor. **The counter on screen counts what remains**, not what was spent — the same word `panel+0x1f0` that both handlers move is the one `R0833` draws. The start is `R0834`: **all four stats 25** (`L03877…L03878 MOV …,0x19`) and **pool 100** (`L03879`); it is the only writer of a nonzero pool in the image. `R0835` greys the buttons on the same two tests, so the disabled state and the refusal are one rule. **Nothing here depends on class, race, or the other three stats**

**Confidence.** High (both handlers and the initialiser are read whole; the bound immediates are the `CMP` operands themselves)

### HERO-BUDGET-004

**The budget is the literal 140, and it is `ΣT(stat) ≤ 140`.** The accepting side `R0823` loads `0x8c` (`L03880`), subtracts `T()` of each of the four submitted bytes (`L03881`, `L03882`, `L03883`, `L03884`), and **forces all four stats to `0x19 = 25` if the remainder is negative** (`L03885 CMP …,0 ; JL L03886`). The client's pool is the same number: `4 × T(25) + 100 = 40 + 100 = 140`, so `pool = 140 − ΣT(stat)` identically. No registry key, class table or race modifier is read on either side. **Consequences, from `evidence/point-buy.txt`:** one stat rises alone to **42** with the others left at 25 and to **43** with the others floored at 15; all four together reach **34**; and the click-time cap **45 is unreachable in character generation**, since `T(45) = 164` exceeds the 134 that remain after flooring the other three. **Unknown:** the accepting side tests the budget and *no bound at all* — no `CMP` against 15 or 45 appears between `L03880` and `L03887` — so whether an out-of-range stat can reach it by another route was not established

**Confidence.** High (the constant, the four subtractions and the clamp are named instructions; the `4·T(25) + 100 = 140` identity is arithmetic on two independently read constants)

### HERO-HP-005

**Health maximum, three steps.** In `R0280` (the actor's `vt+0x50`): `h = body × (fighter ? 2 : 1)` (`L03888 IMUL`), **and if the `Data.bin` `HealthMax` column is 0 the whole arm is skipped** (`L03889 JZ`); then `h = ftol(h + log₁.₁(XP/5000 + 1) × (fighter ? 2 : 1))` (`L03890` FILD `actor+0x130`, `L03891` FDIV `[L03892] = 5000`, `L03893` FADD `1`, `L03894` CALL the log, `L03895` FADD, `L03896` ftol); then `h = ftol(h × (pow(1.1, body)/100 + 1))` (`L03897`, `L03898` FDIV `[L02972] = 100`, `L03899` FADD `1`, `L03900` FMUL, `L03901` ftol) → `actor+0x96`. **Every intermediate is truncated and stored as a `word`, so the truncations compound.** The current health `+0x94` is clamped to it at `L03902` and is live state, not a derived value

**Confidence.** High (read instruction by instruction; the two class multipliers are the same `SETNZ`/`INC` idiom on the `R0442` result, whose identity is `HERO-CLASS-013`)

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

### HERO-MP-006

**Mana maximum, the same three steps on a different stat and the opposite class multiplier.** `m = spirit × 2` (the shift left by 1 at `L03903`), gated on the `Data.bin` `ManaMax` column being nonzero — **and if it is zero the current mana `+0x9a` is set to 0 instead** (`L03904`); then `m = ftol(m + log₁.₁(XP/5000 + 1) × (fighter ? 1 : 2))` — note `NEG`/`SBB`/`ADD 2` at `L03905` where health used `SETNZ`/`INC`, which is what inverts the multiplier; then `m = ftol(m × (pow(1.1, spirit)/100 + 1))` → `actor+0x9c`. **The base `spirit × 2` does not depend on class**; only the experience term does. `actor+0xa0` is a further product `manaMax × [actor+0x14]+0x58 / 100` (`L03906…L03907`) — *(amended by EXP-0072: **`+0xa0` is the AI's mana floor.** The same two arms are the whole body of the non-hero `vt+0x50` `R0836` (`UNIT-DERIVE-003`), and an `EnumRefs disp:a0` sweep — a `u16` field, so every byte/word-wide hit is a candidate and all were read — leaves three actor-module readers: the deserializer `R0210`, `R0305`, and `R0015`, the heal AI, which returns unless the actor has a spellbook, has nonzero current mana, and **`mana > +0xa0`** (`L03908`, a sign-extending load, then the signed compare at `L03909` with a less-or-equal exit), before fetching spell 6 from the book. So the column-free product is a per-player reserve the caster will not spend below. `R0305` was located, not read.)*

**Confidence.** High (the arithmetic and both multipliers are named instructions; the gate that consumes `+0xa0` is a named `CMP`/`JLE` and the reader enumeration states its instrument)

### HERO-SIGHT-007

**Sight and carry capacity.** Sight: `ftol(((mind + reaction)/25 + 4) × 256)` → `actor+0xa4` as a **u16** (`L03910` ADD, `L03911` FDIV `[L03912] = 25`, `L03913` FADD `[L03914] = 4`, `L03915` FMUL `[L03916] = 256`, `L03917` ftol, `L00919` MOV word). The `× 256` is the sub-cell unit `MOVE-STEP-010` names, so the whole-cell radius is the **high byte** — which is also the byte `DAT-ACT-006` records the `Data.bin` `ScanRange` column landing in (`+0xa5`); the recompute overwrites both. Carry capacity: `body × 10 + 1` → `actor+0x92` (the multiply by 0xa at `L03918` and the add of 1 at `L03919`). Carried load: own weight `actor+0x8e`, plus **half the container's running weight sum** `[actor+0x7c]+0x20` (*amended by EXP-0079: this row said “half the carried money”. `[actor+0x7c]` is the inventory container and `+0x20` is `Σ (weight × count)` over its elements, maintained by four `IMUL` sites inside the container class; money is `Player+0x38` and is never an item — `ITEM-LOAD-005`, `ITEM-CONT-004`, retracted.md. The arithmetic below is unchanged.*) when that is `< 0xfa00 = 64000`, else the load is set to `0x7d00 = 32000` (`L03920…L03921`); the halving is `CDQ`/`SUB`/`SAR 1`, truncating toward zero

**Confidence.** High (named instructions throughout; the field's identity is now carried by the four writers inside the container class, `ITEM-CONT-004`) / **High** for sight's own divisor (amended by EXP-0209: the sheet's row formatter reads the full `actor+0xa4` u16 — not the high byte alone — and prints `whole.frac` with `whole = raw >> 8`, `frac = ((raw & 0xff) × 10) >> 8`, one digit truncated toward zero, via a literal `%d.%d` — `HERO-104`) / **Unknown**, narrowed (whether carried load is ever rendered as a decimal at all: EXP-0209 read the character-screen module `R0808` whole and found no *direct* access to `actor+0x8e`, `+0x90` or `+0x92` anywhere in its body — the function does make one indirect call, the virtual call through slot offset 0x50 at `L03922`, into `R0280`, the same routine cited above for sight and carried load, so the fields are reached transitively even though the fill routine's own body never touches them; if the sheet's Weight row has a fractional form its source is still unlocated)

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

### HERO-SPEED-008

**Speed, and the overload penalty that is the only place load touches anything.** `speed = reaction` when `reaction < 12`, else `speed = reaction/5 + 12` (the compare with 0xc at `L03923`, the division by 5 at `L03924`, the add of 0xc at `L03925`); `+10` when `typeID (actor+0xe) == 0x13 or 0x15` (`L03926`/`L03927`). Then, **only if `load ≥ capacity`** (`L03928`): `speed -= load/capacity` (the division at `L03929`) and `speed = max(speed, 6)` (the compare with 0x6 at `L03930`). The result is finally copied as a **byte** into the mover at `[actor+0x154]+0xa` (`L03931`/`L03932`) — the same field `TERR-MOVE-056` reads for the per-step duration, which is how a stat reaches the movement system at all. **Unknown:** no human `typeID` is in `{0x13, 0x15}` (`HERO-CLASS-013` puts humans at `0x21..0x24`, and `R0810` bounds the family at `0x21..0x3f`), so which class takes the `+10` arm is not established

**Confidence.** High (every branch and constant is a named instruction) / **Unknown** (the `+10` arm's reachability for a human)

**Amended.** `TAVERN-090`: 16 Humans rows have type 0x13 or 0x15, so the `+10` arm is reached by placed lancers and by hired squads 8 and 9. The clause that no human has such a type is withdrawn (`claims/retracted.md`).

### HERO-SKILL-009

*(amended by EXP-0065: the mage half of the five shared slots now has a consumer — `MAGIC-POWER-004` reads `skill[Sphere]` off this array, so the dual naming is not decorative.)* **Six skill slots, not five and not ten — one shared set of five that the class renames, plus a `General` slot the sheet does not show.** Storage is `actor+0xa8 + 2i` for `i = 0..5`, ending at `+0xb3`; `+0xb4` is written as the damage byte by the same routine, so **ten slots would not fit**. `Data.bin`'s own column titles for the six are `Skill.General`, `Skill.Blade (Fire)`, `Skill.Axe (Water)`, `Skill.Bludgen (Air)`, `Skill.Pike (Earth)`, `Skill.Shooting (Astral)` (`EXP-0049/evidence/databin-schema.csv`, group `F humans`, indices 11..16) — **the game's own text gives each of the five its warrior label and its mage label in one string**, and the chargen screen loads `chrgen\fighter\{sword,axe,Mace,Pike,Bow}` or `chrgen\mag\{fire,water,air,earth,astral}` for the same five positions off the one class bit (`R0133`, arm selected by `param_2 = record+0x18c & 2`). Slots 1..5 are restored from a base copy at `+0x116 + 2i`, have a bonus `+0xe8 + 2i` added, and are clamped to `[0,100]` **twice** (`L03933`, `L03934`); **slot 0 is in neither loop** but is in the experience sum. Character generation sets exactly one slot: `R0837` zeroes 1..5 (`L03935`) then writes one (`L03936`), with the value **20** when `[L03937] == 2` and **10** otherwise (`L03938`/`L03939`; the same pair at `L03940`/`L03941`), and a value above 10 also runs the starting-equipment arm (`L03942`). *Origin note:* the owner's «5 навыков воина, 5 навыков мага» and their hedged «возможно это всегда просто 5 полей» both aimed this reading; the record decides it, and the second is the one the record agrees with

**Confidence.** High (the slot count is bounded by the next field's writer, the loop bounds are the `CMP` operands, and the dual naming is the shipped file's own column titles)

**Amended.** `HERO-244`: at `L03940`/`L03941` the server builder pushes 20 only when
`[L03937] == 2` and `server+0x0c == 0` (`L03887..L19199`); otherwise 10.

### HERO-XP-010

**RETRACTED twice over by EXP-0135.** The headline it carried — *"Experience is a function of the six skill levels, not an accumulated counter"* — is false for a hero in play, and so is EXP-0069's repair of it, *"the field is the **monster's** accumulator and the hero's is still recomputed"*. `actor+0x130` is incremented on a **hero** in the very routine this row named as the gain, at `L03943`/`L03944`/`L03945` (book arm) and `L03946`/`L03947`/`L03948` (weapon arm), and a third time in `R0838` at `L03949`/`L03950`/`L03951`; all six loads and stores are plain `MOV`s at displacement `0x130` and the `ADD` between them carries none, which is `docs/INSTRUMENT.md` rule 5 and this field is the rule's own example. What is true instead is `HERO-XP-077`. The two tables `S(n)` and its inverse, the Mind multiplier and the type band survive unchanged and are restated there

**Confidence.** **retracted** — it carried High, and so did the repair, which was written at the end of a round with the same instrument that produced the error

### HERO-COMBAT-011

*(absorption and the damage spread: source published in `HERO-EQUIP-017`/`HERO-ARMOUR-018`, EXP-0064. **The "degenerate range" clause is RETRACTED by EXP-0065** — `actor+0xb5` is the roll's spread, not its maximum, so an unequipped hero rolls `[d, 2d]`; see `HERO-DAMAGE-022` and retracted.md. Everything else below stands.)* **Attack, damage and defence — and two of the three are barely derived at all.** `toHit = ftol((pow(1.1, body) + pow(1.1, reaction)) / 5)` → `actor+0xa6` (`L03952`, `L03953`, `L03954` FADD, `L03955` FDIV `[L03956] = 5`). Bare damage: `ftol(pow(1.1, body) / 20)` → byte `actor+0xb5`, **and `actor+0xb4` is copied from it** (`L03957`) — ~~so an unequipped hero's damage is a degenerate range~~ *(retracted: the pair is `(base, spread)`, so the roll is `[d, 2d]`)*. The **active skill** `actor+0xb6`, when nonzero, then adds `3 × skill[active]` to toHit (the multiply by 3 at `L03958`) and `skill[active] / 5` to the damage **base only** (the division by 5 at `L03959`) — a term that has **no counterpart for a spell**, whose school skill buys `MAGIC-POWER-004`'s power instead. Defence: `reaction / 3` → `actor+0xbe` (`L03960`, the division by 3), floored at 0 later (`L03961`). **Absorption (`actor+0xc0`, the sheet's `БРОНЯ`) is derived from nothing**: `R0839` is `memset(actor+0xbe, 0, 0x16)` (`L03962`/`L02418`), zeroing it, and no instruction in `R0280` writes it again. So `БРОНЯ` and `ЗАЩИТА` are two separate fields with two different sources, and the damage spread a player sees is the weapon's

**Confidence.** High (each formula is a named instruction sequence; the "derived from nothing" clause is bounded by the routine, not by the image)

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

### HERO-RESIST-012

**The five elemental resistances share one source, and it is Spirit halved.** `R0280` writes `prot[i] = spirit / 2` — `CDQ`/`SUB`/`SAR 1`, truncating toward zero — into `actor+0xc2 + 2i` for `i = 1..5`, i.e. `+0xc4 … +0xcc`, the five `u16`s `DAT-ACT-006` records the units table's `prot Fire..Astral` columns landing in (`L03963…L03964`, one loop body, five identical stores). Later each is clamped `prot[i] = clamp(min(spirit/2 + 70, prot[i]), 0, 100)` (`L03965…L03966`, `0x46` = 70, `0x64` = 100). Because the equipment pass `R0840` runs between the two, the clamp is what an item bonus is bounded by. The five damage-kind resistances `+0xcf..+0xd3` fall inside the same `memset` and **are never re-derived for a human**. Prediction the owner's sheet then satisfied: on an unequipped character all five read the same number

**Confidence.** High (one loop, one expression, five stores; the shared source is the loop body itself rather than an inference from equal values)

### HERO-CLASS-013

**The derive has exactly two class-conditional edges, and `actor+0x4c` bit 2 is the fighter/mage discriminator.** `R0442` returns that bit; `R0841` tests `typeID ∈ {0x22,0x24}`. In non-zero player-character constructor mode, the typeID overwrite is `gender+0x23` for a mage and `gender+0x21` otherwise, so gender is the addend and class the base; map Humans constructed in zero mode retain their table typeID and are outside that four-value sex test (`PARTY-M20-031`). The chargen screen independently uses two bits for the four sex/class combinations. Bit 2 is derived from positive streamed mana, not copied from Data.bin (`HERO-HP-071`), and `R0842` also sets it with a spellbook and non-zero mana. The two derive edges are fighter-double health and mage-double mana; fifteen effect edges lie outside it (`HERO-CLASS-020`)

**Confidence.** High for the class bit and the conditional addend/base split; mission 20 original saves discriminate the player-character mode from every-Human wording

**Amended.** Corrected.

### HERO-ORDER-014

*(the cap's own value and its writer are `HERO-CAP-015`; what `R0840` does is `HERO-MOD-016`, EXP-0064.)* **The recompute is one virtual method, it is reached only virtually, and its order is load-bearing.** `R0280` is `vt+0x50` of the two human classes — `EnumRefs callto:R0280` on the repaired table returns **2 hits, both `.rdata` slots (`L03967`, `L03968`), 0 direct callers, 0 orphan** — so a reader looking for call sites finds none, and the `L00001` base family's `vt+0x50` is a different body. Order matters at four points and a consumer that reorders them gets different numbers: the **stat caps run first**, so every later formula sees the capped value; **health and mana are computed before the skills are restored**, so a skill change reaches them only through the next recompute; the **`memset(actor+0xbe, 0, 0x16)` runs after defence's inputs are read but before defence is written**, so defence, absorption, the five protections and the five damage-kind resistances all start from zero each time; and the **equipment pass `R0840(actor+0xd4, actor)` runs at `L03969`, between the bare values and the clamps**, which is why the clamps bound equipment rather than the stats. The current health and mana are clamped to their maxima at the end (`L03902`, `L03970`) — they are live state, and only the maxima are derived

**Confidence.** High (the enumeration states its instrument and covers `.rdata` slots; the ordering claims are the instruction addresses themselves)

### HERO-CAP-015

*(amended by EXP-0066: the row's `disp:d5` enumeration is **reproduced field for field on Mind's and Spirit's own modifiers** — `EnumRefs disp:d6` and `disp:d7` each return **4 hits / 2 owners / 0 in orphan or undisassembled code**, the same two owners, `R0280` reading twice (`L03971`/`L03972`; `L03973`/`L03974`) and `R0843` reading and writing (`L03975`/`L03976`; `L03977`/`L03978`). The compare with 0x64 this row cites for Body at `L03979` exists identically in all four arms: Reaction `L03980`, **Mind `L03981`**, **Spirit `L03982`**. Two consequences the row implies and did not state: **100 is a stat's hard ceiling in any reachable state**, and because the cap is step 0 of the recompute and every effect arm ends in a full recompute, **an untouched stat is 50 whenever anything reads it** — which is what bounds Mind's contribution to spell power to 20 points, `MAGIC-CEIL-013`.)* **What bounds a stat after character generation: `stat = min(stat, 50 + (int8)actor[0xd4+i])`, the 50 hardcoded, the modifier written by effects alone, and the same for both classes.** Step 0 of `R0280` is four instruction-for-instruction identical blocks — `MOVSX` the **signed byte** `actor+0xd4+i`, `ADD …,0x32` (`L03983` Body / `L03984` Reaction / `L03985` Mind / `L03986` Spirit), `CMP`/`JGE` against the stat, and **write the smaller back into the stat** (`L03987` and siblings), so the clamp is destructive. No registry key, `Data.bin` column or level term is read: the cap is those two operands. **Not class-conditional** — the class flag is computed into `frame-0xc` at `L03988…L03989` and first *read* at `L03990`, past all four blocks, which is what discriminates "no branch" from "the flag is not available yet". The modifier's **only writer** is the effect dispatch's four stat arms, which add the same magnitude to stat and modifier (byte-wide, unclamped) unless `effect+0x3d & [L03991] = 0x08` is set, and clamp **the stat alone to 100** (the compare with 0x64 at `L03979`). So: **untouched by any effect a stat is capped at 50; the ceiling in principle is 100; both figures are identical for fighters and mages.** Instrument for the modifier's writer set: `EnumRefs disp:d5` (a `disp:` sweep, so structure displacements are covered), whole image, **4 hits / 2 owners / 0 in orphan or undisassembled code** — `R0280` reads it twice, `R0843` reads and writes it; blind only to bytes never disassembled. Consequences of the arithmetic, in `EXP-0064/evidence/stat-caps.txt`: the gated form's raise is undone by the next recompute, and the ungated form's byte modifier wraps at +127, taking the cap to −78..−76 with it. *Origin note:* `EXP-0063/evidence/worked-examples.txt` case F labels 50 "the storage cap"; that was a chosen sweep input with no instruction and no ledger row behind it, and it happens to be right — this row rests on `L03983`, not on it

**Confidence.** High (four named immediates, a `disp:` enumeration that states its instrument and its blind spot, and the class question settled on the flag's first *read* rather than on an absence)

### HERO-MOD-016

*(amended by EXP-0065: the layout's damage bytes are `[dmgBase][dmgSpread]`, not `[dmgMin][dmgMax]` — `HERO-DAMAGE-022`.)* **`R0840` is not "the equipment pass" — it is a 27-instruction fold of a 0x40-byte modifier block, and the actor carries three parallel copies of one layout.** `R0844(actor+0xd4)` memsets `0x40` bytes (the size 0x40 pushed at `L03992`), so the block is exactly `actor+0xd4 … +0x113`; all five constructors of the `L00001` actor family build it beside `actor+0xa6`, `actor+0xbe` and `actor+0x114` (`L03993`, `L03994`, `L03995`, `L03996`, `L03997`). The layout repeats three times: **live** `+0xa6` / **modifier** `+0xe6` / **base** `+0x114` for `[toHit u16][6 skill u16][dmgBase u8][dmgSpread u8][active u8][5 u8]`, the last five being `[?][?][elemBase u8][elemSpread u8][elemKind u8]`, and **live** `+0xbe` / **modifier** `+0xfe` for the 0x16-byte `[defence u16][absorption u16][6 protection u16][6 damage-kind u8]`. The fold does five scalar adds — `+0x8c += +0xd8` speed, `+0x92 += +0xda` capacity, `+0x96 += +0xdc` healthMax, `+0x9c += +0xe0` manaMax, `+0xa4 += +0xe4` sight — then `R0845(actor+0xbe, actor+0xfe)` and `R0846(actor+0xa6, actor+0xe6)`. `R0847` is `R0845` with `SUB` at all four sites. Two quirks are instructions, not readings: a resulting **negative speed zeroes the modifier `actor+0xd8`, not the speed** (`L03998`), and `R0846`'s last field is **assigned, not added** (`L03999`). The six skill words are *not* in `R0846`; the derive adds `actor+0xe8+2i` itself at `L04000`/`L04001`. Instrument: `callto:R0840` on the repaired table — 2 hits / 2 owners / 0 orphan (`L04002` in the spawn `R0184`, `L03969` in the derive); `callto:R0846` — 1 hit

**Confidence.** High (the routine is read whole; the block size is its own `memset` argument; the three copies are the constructors' own four calls)

### HERO-EQUIP-017

**Equipment has separate attach and removal routines; Armor and Shield add into both defensive copies, while Weapon changes modifiers and invokes the derive.** `Armor::Equip R0848` (string `"Illegal armor"`) takes the item's own slot byte `item+0x50`, evicts `actor+0x198 + 4·slot` through that item's `vt+0x3c`, stores itself there, and adds `item+0x52` into **both** `actor+0xfe` and `actor+0xbe`. `Shield::Equip R0849` (`"Invalid shield"`) is the same with the block at `shield+0x50`, the single slot `actor+0x78`, and a two-handed test (`def column 0xe == 2`) that first drops the weapon in `actor+0x74`. `Weapon::Equip R0850` branches on `def column 5` — the shipped title `@.attackType`: **melee (`< 10`)** does `actor+0xf4 += w+0x60`, `actor+0xf5 += w+0x61`, `actor+0xfe += w+0x6a`, `actor+0xe6 += w+0x52`, assigns `actor+0xf9/+0xfa/+0xfb` from `w+0x65/+0x66/+0x67` and sets **`actor+0xb6` — the active skill — to the low byte of definition parameter5 cached in `[frame-4]`** (`L04005..L04006`, `L04007/L04008`), not the serialized Weapon byte `+0x50`; **ranged (`0xb`/`0xc`)** puts the damage in `actor+0xf9/+0xfa`, writes `actor+0xfb = 1` or `2`, sets `actor+0xe6 = actor+0xa8` and `actor+0xb6 = 0`. `R0851` / `R0852` / `R0853` are removal routines, not universal mathematical inverses: the ranged equip assigns `+0xe6` from General, but weapon removal subtracts `w+0x52` from that word (`SAV-HUMEQUIP-447`), the last also restoring the bare-hands pair `actor+0x134 = 8`, `actor+0x135 = 4`. The six accepted item-class paths call load refresh `R0451` with signed item weight (negated on removal) and an Effect walker, but not in one common order. Weapon removal runs `R0854` before its direct fields and derives; Armor/Shield refresh negative weight before their block subtraction, with different slot-clear placement around Effects. `R0855/R0854` walk item `+0x20` calling Effect `+0x40/+0x44` respectively (`SAV-EQUIPORDER-552`, `SAV-EQUIPEFFECT-553`). **The retained defensive modifier copy survives the later live-block clear; Weapon calls the derive at `L04009` after its direct modifier stores.** The weapon's three numbers are built by `R0856` as `ftol(column × shape × material)` — `w+0x60` from column 6, `w+0x61` from 7, `w+0x52` from 8, `w+0x6a` from 9, `w+0x4a` from 3 — and since the shipped titles put `@.physicalMin`/`@.physicalMax`/`@.toHit`/`#.deIrnce`/`weight` at 7/8/9/10/4, **runtime column *i* is title *i+1***, the same 1-based skip `DAT-GRAM-003` found in the entry arrays

**Confidence.** High (each routine is read whole and each field pair is a named `ADD`/`SUB`; the class of each routine is fixed by the error string it prints, not by its address)

**Amended.** Weapon inverse, direct-write scope and selector provenance corrected. *(amended by EXP-0065: the fill's second damage byte **subtracts** the first — `L04003` loads the byte at `+0x60` and `L04004` performs the subtraction, so `w+0x61 = round(physicalMax × shape × material) − w+0x60`, a spread. `HERO-DAMAGE-022`.)*

### HERO-ARMOUR-018

*(**the `УРОН` half of the reconciliation is RETRACTED by EXP-0065** — it fitted `actor+0xf5 = 16` on the reading that the second damage byte is a maximum, which `HERO-DAMAGE-022` refutes; under the read fill the same sheet requires `+0xf5 = 8` **if** the client prints `[base, base+spread]`, and that display routine is still unread, so the row now bounds nothing on that line. `ЗАЩИТА` and `БРОНЯ` are untouched. retracted.md.)* **`БРОНЯ` is `actor+0xc0` and its source is armour, through the second word of the 0x16 block; the sheet's two EXP-0063 mismatches reproduce exactly.** `R0845` adds `src+0` into `dst+0` and `src+2` into `dst+2` (`L04010`, `L04011`), so with `dst = actor+0xbe` the armour/shield block's first word is **defence** and its second is **absorption** — the shipped titles `#.deIrnce` and `#.absorbtion`, adjacent, in that order. On the owner's sheet (mage 19/23/30/42, no armour): `ЗАЩИТА = reaction/3 + actor+0xfe = 7 + 10 = 17`; `УРОН = [ftol(1.1^body/20) + skill[active]/5 + actor+0xf4, ftol(1.1^body/20) + actor+0xf5] = [0+0+8, 0+16] = 8–16`; `БРОНЯ = 0 + actor+0x100 = 0`. **Bounded:** which item the owner carried is not recorded, so those three modifier values are what the sheet requires rather than what a decoded item was measured to hold — what is shown is that the arithmetic needs exactly one word and two bytes of the modifier block and nothing else. Corpus, EN `Data.bin`: `#.deIrnce` is nonzero on four of the 27 weapon rows (6, 10, 10, 99) and on all 9 shield and all 30 armour rows, so a `+10` defence is an ordinary value; `#.absorbtion` is 0 on 22 of the 30 armour rows, which is why an armoured character can read `БРОНЯ 0`

**Confidence.** High for the field identification and the arithmetic (named adds, the block's own two stores) / **Medium** for the sheet reconciliation, which is a fit of three unknown item values to three known sheet values rather than a measurement of the item

**Amended.** *(amended by EXP-0104: `R0845` adds **fourteen** fields, not the two named below — six `u16` at `+0x04 + 2i` and six `u8` at `+0x10 + i` before `+0x00` and `+0x02` — so the six damage-kind bytes `+0xce…+0xd3` have an unclamped 8-bit adder. Nothing this row concludes changes; what it used the routine for is defence and absorption. `HERO-FOLD-033`.)*

### HERO-EFFECT-019

*(amended by EXP-0065: the three `+0x3d` gate constants are the game's own duration words — `[L04012] = 1` duration, `[L04013] = 2` continuous, `[L04014] = 4` charges, `[L03991] = 8` single use, parsed by `R0857` (`MAGIC-EFFMODE-009`); `teachSpell`'s container is `MAGIC-BOOK-002`; and **`castSpell` is dead here because it is never applied — it is read as data by `R0858`** (`MAGIC-ITEM-007`), so "dead arm" must not be read as "unused kind".)* **An effect is one typed increment, and the game's own data file names all 49 kinds.** `R0843(effect, target, magnitude)` — reached **only** virtually (`callto:R0843`: 2 hits, both `.rdata` slots `L04015`/`L04016`, 0 direct callers) — computes `v = param × effect+0x40` (read `(i16)` when `effect+0x3d` meets any of `[L04012] = 1`, `[L04014] = 4`, `[L04013] = 2`, else `(i32)`), takes `kind = effect+0x3c` bounded `0..0x31` (`L04017`), and jumps through a **50-entry table at `L04018`** (46 distinct arms). Every arm ends in the virtual call through `target->vt+0x50` — one increment triggers a full recompute. The table's slot *i* corresponds one-for-one to `Data.bin`'s **Magic** row *i*, whose label column is the kind's own label: `price`, `body`/`mind`/`reaction`/`spirit`, `health`/`healthMax`/`healthRegeneration`, `mana`/`manaMax`/`manaRegeneration`, `toHit`, `damageMin`/`damageMax`, `defence`, `absorbtion`, `speed`, `rotationSpeed`, `scanRange`, `protection0`+five elements, `fighterSkill0`+five, `mageSkill0`+five, `itemLore`/`magicLore`/`creatureLore`, `castSpell`/`teachSpell`, `damage`+five elements, `damageBonus` — and the arms match field for field, **including the crossed pair `3 mind → +0x88`, `4 reaction → +0x86`**, which corroborates `HERO-STAT-001`'s binding from a second, independent direction. Three structural facts: **fifteen arms branch on `target->vt+0x30()`**, writing the *modifier* copy when the target recomputes and the *live* field when it does not, so one dispatch serves heroes and non-recomputing actors; **`itemLore`/`magicLore`/`creatureLore` are dead** (all three point at the arm printing `"Effect affects not implemented yet parameter"`) and so is `castSpell` (a bare `JMP` to the epilogue), while `teachSpell` is what adds to the spellbook `actor+0x140`; and **`actor+0xe8+2i` has no other writer** — `EnumRefs disp:e8`, whole image, 148 hits / 68 owners / 0 orphan, of which the actor family is eight lines: two reads in `R0810`, two in `R0280`, two read/write pairs here. Equipment reaches the skill bonuses only through an item's effect list. `evidence/effect-kinds.txt` reads the 50 slots out of the image rather than off the listing, so the mapping is not a memory-order assumption

**Confidence.** High (the table is read from the image, the arms are read at instruction level, and the kind↔label alignment is checked on a case where the two orders disagree)

### HERO-CLASS-020

**The class bit reaches fifteen more edges than the derive's two, all of them in the effect dispatch — and `R0859` is its exact negation.** `R0442` returns `actor+0x4c & 4`; `R0859` returns `NEG`/`SBB`/`INC` of the same expression, i.e. 1 exactly when the bit is clear. `HERO-HP-005`'s health arm doubles when `R0442` returns 0, so **`R0442 != 0` is the mage and `R0859 != 0` is the fighter**. In `R0843`: **six fighter-gated arms** (`L04019`, `L04020`, `L04021`, `L04022`, `L04023`, `L04024`) and **six mage-gated arms** (`L04025`, `L04026`, `L04027`, `L04028`, `L04029`, `L04030`) write **the same six fields** `actor+0xe8 … +0xf2` — the two names of one skill set that `HERO-SKILL-009` found in `Data.bin`'s column titles, now with a code path each, so an effect naming `skillBlade` does nothing to a mage and one naming `skillFire` does nothing to a fighter. Three further arms are mage-only: `manaMax` (`L04031`) and `manaRegeneration` (`L04032`) — and the manaMax arm is the only place where a mage-only gate gates a *current* value as well as a modifier. `HERO-CLASS-013`'s count is unchanged where it is scoped: **two** class-conditional edges *inside* `R0280`

**Confidence.** High (both predicates are three-instruction bodies; the polarity is fixed by `HERO-HP-005`'s already-read multiplier rather than by naming)

### HERO-REGEN-021

**Arithmetic/store amendment (EXP-0284):** the formulas below are ordinary-range shorthand only. Operands are signed words except zero-extended remainder bytes; intermediate products and accumulators wrap at 32 bits. Remainder low byte is stored first, quotient low word second, then the stored signed word is upper-bounded without a lower clamp or remainder reset. `SAV-REGENWIDTH-528` through `SAV-REGENWIRE-532` give the exact arithmetic, guard, fault and serialization limits. The regeneration route requires positive health; a callback lies between its health stores and mana reads, so composed runtime effects remain Unknown. *(amended by EXP-0066: **no stat is read by the tick.** `EnumRefs disp:88` and `disp:8a`, whole image, place no hit in `R0654`, so Spirit reaches mana regeneration only as a **proportional factor through `manaMax`** (`HERO-MP-006`) and Mind not at all; the rate modifier `actor+0xe2`, the period `actor+0x9e` and `R0547`'s `> 0x50` test are stat-free. `MAGIC-SPIRIT-011`.)* **What ticks health and mana: the actor's own `vt+0x14`, with a 1/100 remainder byte each, and the two regeneration modifiers enter as a percentage.** `R0654` is reached only virtually — `EnumRefs callto:R0654` on the repaired table returns **3 hits, all `.rdata` slots (`L04033`, `L04034`, `L04035`), 0 direct callers, 0 orphan** — the `+0x14` of the same three vtables whose `+0x50` is `HERO-ORDER-014`'s `R0280`. It returns at once when `actor+0x54 == 0x10`. `rate = 3` when `R0547(actor) > 0x50`, else `1` (`L04036`). Health, gated on `health < healthMax`, `actor+0x98 != 0` **and `(*[L00285] % 4) == 0`**: `acc = health×100 + actor[0xa2] + healthMax×2 × (actor+0xde + 100) × rate / actor+0x98`, then `actor[0xa2] = acc % 100` and `health = min(acc / 100, healthMax)` (`L04037`…`L04038`). Mana, gated **only** on `mana < manaMax`: the same shape on `manaMax × 1` and `actor+0xe2`, dividing by `actor+0x9e` and keeping its remainder in `actor[0xa3]` (`L04039`…`L04040`). `actor+0xde` and `actor+0xe2` are exactly the two modifier fields `HERO-EFFECT-019`'s `healthRegeneration` / `manaRegeneration` arms write, and `+ 100` before the multiply makes each a **percentage of the base rate, not an addend**. Three asymmetries are instructions, not readings: health is doubled and mana is not (the shift left by 1 at `L04041`); health advances on one tick in four and mana on every tick; and a dying actor (`health < 0`) loses one point per four ticks (`L04042`). `actor+0x98` and `actor+0x9e` are the two periods and are divisors; health has the stated nonzero guard, while mana does not. *(amended by EXP-0072: **what fills them is answered.** The base constructor `R0160` sets `+0x98 = 100` and `+0x9e = 50` (`L04043`, `L04044`), and the **Units** table overrides them per class from its `HP regeneraton` / `MP regeneraton` columns, slots 5 and 7 (`L04045`, `L04046`) — the **Humans** table has no such column, so a hero's class-template initialization carries 100 / 50; the serializer can restore other period values. Why the EXP-0065 sweep could not see it: every template store goes through a helper that takes a pointer (`R0662`, a 16-bit store through the pointer), so it carries **no displacement** and no `disp:98`/`disp:9e` sweep can contain it — the same shape as this ledger's own `HERO-XP-010` lesson, one level further out. Re-swept: `disp:9e` is 6 hits image-wide, 0 orphan, and the only actor-module ones are the constructor default, this tick and the deserializer. The zero-divisor hazard is real and unexercised: 50 of 56 unit classes ship `MP regeneraton = 0` and the mana arm has no `!= 0` gate, but **0 of 56** pair that with a nonzero `manaMax`, and the two classes with `HP regeneraton = 0` are covered by the health arm's own `+0x98 != 0` gate.)* ~~**Unknown:** what `R0547` measures, and what advances `[L00285]`'s counter.~~ — **both closed by [EXP-0076]** (`SESS-TICK-004`, `SESS-TICK-006`, `SESS-CLOCK-005`). `R0547` has eleven instructions, with a four-instruction value-bearing slice, and returns `[L00285]+0x04 − actor+0x138` (`L04047`…`L04048`) — **sub-ticks since the actor's current action run was due to end** — so `> 0x50` is *idle for more than 80 sub-ticks*, i.e. five full ticks ≈ 5 s at the shipped default speed, and the rate-3 arm is an out-of-action bonus with no stat input, consistent with this row's own "stat-free" amendment. `[L00285]+0x00` is the **full-tick** counter: advanced by one instruction sequence, `L04049`…`L04050` in `R0147`, gated on the **sub-tick** counter `+0x04 % 16 == 15`; `+0x04` itself is advanced at `L04051` in `R0193`, once per paced sub-tick of `1000/R` ms with `R = 16` by default, so a full tick ≈ 992 ms. The cadence of *this* routine is now named from the other side as well: `R0654` is `vt+0x14` and its caller — Unknown when this row was written — is `R0860`, which the server tick runs **once per full tick** (`server+0x04 % 16 == 12`). So "health advances on one tick in four and mana on every tick" is right as written with *tick* = **full** tick ≈ 1 s at default speed. This closes EXP-0064's open item 3 *(amended by EXP-0122: the last of those three asymmetries — *"a dying actor (`health < 0`) loses one point per four ticks (`L04042`)"* — is the whole of what happens to a corpse before the teardown, and it is what `HERO-DWELL-065` needed and did not have. Read out: `L04052 JLE` enters the arm on `health <= 0`, `L04053` (a greater-or-equal branch) leaves it on `health >= 0`, so **0 is admitted and untouched**; the mask-with-3 filter is on the **full**-tick counter `[L00285]+0x00`. `HERO-DECAY-069`, `HERO-ZERO-070`.)*

**Confidence.** High (the routine is read whole; both accumulators, both periods and the `% 4` filter are named instructions, and the enumeration states its instrument; the two fills are named stores in the constructor and the streamer) / High for the two former Unknowns ([EXP-0076]: three routines read whole, both increments named instructions, the rate table re-read out of the PE through its own section table)

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

### HERO-DAMAGE-022

**The unit-target resolver uses a `(base, spread)` damage pair, not `(min, max)`.** The former universal headline is narrowed by EXP-0270: Building targets use `R0653` instead (`UNIT-STRUCTDAMAGE-064`), not this unit resolver. `R0265` is the actor's `vt+0x4c` (`EnumRefs callto:R0265`: **3 hits, all `.rdata` slots `L04059`/`L04060`/`L04061`, 0 direct callers, 0 orphan**), signature `(this = target, A = a 0x16-byte combat block, attacker)`. The melee strike `R0246` passes `attacker+0xa6`, the live block, (the add of 0xa6 at `L04062`), to the virtual call through slot offset 0x4c at `L02047`, and subtracts the result from `target+0x94`. In order: `dmg = A+0x0e + U[0, A+0x0f]` (`L04063`, `R0861(n)` being inclusive, `rand()×(n+1) >> 15`); **hit iff `A+0x00 + U[−100,100] > target+0xbe`, or `attacker+0x4c & 0x10`, or the roll `>= 90`** (`L04064`, `L04065`, `L04066` — the `roll < −90` arm at `L04067` assigns 0 to a variable already 0 and is inert); then `dmg −= target+0xc0` **absorption, flat and physical-only**; then `dmg = ftol(dmg × (100 − target[0xce + A+0x10])/100 + 0.75)`, so the six bytes this ledger's `HERO-RESIST-012` calls "damage-kind resistances, never re-derived for a human" are **resistance indexed by the attacker's own active skill slot** — blade/axe/bludgeon/pike/shooting. **Bless and Curse are the roll**: `R0254(attacker, n)` is `(1 << n) & actor+0x144`, a bitmask of active spells by id, and on `rand(100) < the effect's +0x40` spell 23 takes the maximum damage without rolling (`L04068` adds the whole spread) while spell 27 takes the minimum. The routine's last act is `target+0x40 = the attacker` and `target+0x48 = A+0x15` when the attacker is a mage. **The pair's second byte is a spread**, which is why `HERO-COMBAT-011`'s "degenerate range" is retracted: both fills subtract the first from the second — `L04004 FSUBP` in the Weapon fill, `L04069 FSUBP` in the spell fill (`MAGIC-DMG-005`) — and the corpus test at spell power 0 reproduces `Data.bin`'s own `damageMin … damageMax` columns on 9/9 damage spells under that reading and 0/9 under the rival

**Confidence.** High (the routine is read whole and its second argument is fixed by the call site rather than by inference; the (base, spread) reading is discriminated by two independent fills and a corpus re-execution)

**Amended.** *(amended by EXP-0104 on two points, neither of them a correction of what this row states: the absorption subtraction is **gated** — `L04054 JNZ L04055` jumps past it whenever the attacker carries `+0x4c & 0x10`, and a null attacker takes the same exit (`HERO-AUTOHIT-031`) — and it is followed **immediately by a clamp at 0**, `L04055` / `L04056` / `L04057`, so an over-absorbed physical blow contributes exactly 0 and never a negative (`HERO-CLAMP-030`). This row's silence about that clamp, beside `HERO-DMG2-029`'s explicit one, is what blocked an implementation story; the resolver also returns `max(total, 0)` at `L04058`.)*

### HERO-CADENCE-023

**An attack uses a per-actor three-phase countdown, but `attackChargeTime` and `attackRelaxTime` seed rather than equal its whole repeated interval.** `R0037`, actor `vt+0x18`, holds phase at `actor+0x58` and a byte countdown at `actor+0x6c`: phase 0 calls `R0245`, loads charge `actor+0x134` plus the ranged extra and enters phase 5; phase 5 decrements once per actor tick and calls the single strike path when the byte reaches exactly zero; phase 7 loads relax `actor+0x135`, inclusive `U[0,3]`, and for an equipped Humanoid the weight/Reaction penalty of `HERO-CADENCE-113`. At recovery zero it sets phase 0 and completion byte `actor+0x136`; the order machine consumes that byte on the next tick and can re-arm the retained order one tick later. The uninterrupted physical application interval is therefore `charge + rangedExtra + relax + U[0,3] + humanoidPenalty + 2 actor ticks`, not the former `charge + relax + U[0,3] + extra`. The two base bytes come from Units params 17/18 and Humans params 19/20, with equipped-item slots 12/13 overriding non-`-1` values. Simulation does not wait for the client animation: both attack notifications send charge+relax, but the client sizes the visible run from registry art and does not consume that byte as the animation length. Global speed changes tick duration, not these stored tick counts

**Confidence.** High for the phase machine, arithmetic through recovery and two-tick order boundary: the routines are read whole, the application path has one caller and EXP-0234 re-reads the decisive spans as raw bytes on both byte-identical executables. Medium for shipped population and speed-family corpus clauses

**Amended.** The complete-period formula and the worked intervals are retracted. *(amended by EXP-0072: equipped weapons can override the template charge and relax columns. Amended by EXP-0234: the old complete-period formula and its three worked intervals are retracted; `HERO-CADENCE-112` and `HERO-CADENCE-113` add the omitted recovery and re-entry terms.)*

### HERO-TARGET-024

**The combat target is a second field, `actor+0x5c`, and the one auto-acquisition route read here uses the actor's own reach as its radius — not sight.** The movement destination lives in the mover `actor+0x154` and the order block `actor+0x158`; the strike reads only `+0x5c` (`L04070`). Writers of `+0x5c` in the actor module (`EnumRefs text:0x5c],E`, whole image): the deserializer `R0210` (`L04071`), `R0016` (`L04072`, `L00104`, `L04073`), `R0005` (`L04074`), `R0013` (`L00037`) — each storing `order+0xc` and setting `actor+0x54 = 3`. A **player order** takes `R0016`'s attack arms, gated on `R0041(mover, actor, target, actor+0x12c)`, which itself requires the actor to be **already facing** the target (`L00577`, a byte compare against `R0051`'s 16-way direction) and the surface distance `R0036` to be within the reach. **Auto-acquisition** is `R0004`, whose only call site is `R0016` @`L00011` (`callto:R0004`: 1 hit), taken when the mover raises an event (`mover+0x98 != 0`) with `actor+0x50` not in {1, 0xa, 0x17}: it walks the world list at `+0xa4554`, keeps candidates whose whole-cell Chebyshev distance `R0255` is `<= actor+0x12c` (`L00797`), filters them through `R0021` — which unlinks everything whose diplomacy byte `ai[0xa9c4 + 50·myPlayer + hisPlayer] & 1` is 0, and unlinks an invisible candidate (`+0x144 & 0x8000`) unless a group member is inside that member's `order+0x71` (`See invisible`) — takes the nearest, writes `order+0xc` and `order+0x8 = 6`, and either attacks (`R0005`, state 3) or walks to it (`R0250`, state 1). One clause fires first: `(actor+0x4c & 4) && actor+0x12c < 2 && player+0x28 == 0` clears the order and returns (`L00811`…`L04075`). `scanRange` is **not** this radius — the streamers put it at `actor+0xa5` (`L04076`, `L00923`; ctor default 5 at `L00260`) and its eight readers all sit in the AI module (`L00268`, `L00270`, `L00267`, `L04077`, `L04078`, `L00263`, `L04079`, write `L00261`), none on this route

**Confidence.** High (the field's identity and the two order-machine roads: the store shape was enumerated image-wide and every hit read) / ✖ (that this is *the* acquisition rule — **refuted** by EXP-0074, which read the other fourteen callers and `world+0xa4554`: acquisition happens in three places and this is the least used of them, `AI-ACQUIRE-002`) / ✖ ("takes the nearest", and the ordering of the stand-down clause — both corrected above)

**Amended.** *(amended by EXP-0074: **`R0004` is not the acquisition rule and this row's Medium is refuted, not lifted.** The other fourteen callers of `R0021` were read. The filter is a **diplomacy predicate with the wanted bit as a parameter** — it unlinks an element when `(diplo & 1) == wantBit`, so "unlinks everything whose byte is 0" describes the `wantBit = 0` sites only; `R0015` and `R0113` pass **1** and heal what survives (`AI-FILTER-001`). Twelve of the fifteen sites filter an occupancy block, not the world. And the route an **unordered** unit actually runs is `R0022` — 13 callers against `R0004`'s one — which builds its candidate set from what the unit can **see** (`R0114`, `actor+0xa5`) and only then discards everything past reach (`AI-ACQUIRE-002`, `AI-SIGHT-006`). `R0004` is the **player-order** variant. Two mechanism corrections inside this row's own text: it does **not** take the nearest — both routes break the distance tie on turn cost `R0115(dir, mover[0])`, and `R0004`'s list keeps every candidate that was `<=` the running minimum when it was seen, so a farther candidate can win on facing; and the `(actor+0x4c & 4) && actor+0x12c < 2 && player+0x28 == 0` clause fires **after** `order+0xc` and `order+8 = 6` are written, leaving the target pointer behind and the order idle (`L00121`, `L00122`, `L00123`), rather than "first". `world+0xa4554` is answered by `AI-LIST-003`: the global on-map actor list `[L00240]`, walked linearly. See `claims/ai.md`.)*

### HERO-REACH-025

**Reach is footprint-aware and lives in `actor+0x12c`; out of range the actor paths toward the target and leaves the attack state.** The strike's own gate is `reach = (u8)attacker+0x12c` against `R0247(attacker, target)` (`L00735` the load, `L02044` the call, `L02045` the signed compare with a greater-or-equal exit). That function computes `d = max(|Δx|, |Δy|)` in 1/256-cell units (`R0862`/`R0863` per axis, `R0376` the abs), subtracts `((attacker->vt+0x1c() + target->vt+0x1c()) << 7) − 0x100` (the shift left by 7 at `L04080` and the subtraction of 0x100 at `L04081`) and returns **1** for `d <= 0x180`, else `(d + 0x40) >> 8` (`L04082`…`L04083`). `vt+0x1c` is `R0256`, returning `actor+0x49` — the `tokenSize` column (`L04084`, `L04085`). `+0x12c` is **1** by construction (the byte store of 1 to `+0x12c` at `L00325`) and neither streamer writes it, so a unit's reach comes from its weapon (`HERO-EQUIP-017`, `weapon[0x50] − 1`) — which closes this ledger's open item 9. *(amended by EXP-0072: the weapon's `+0x50` is `Data.bin` **slot `0x0b`, the `@.range` column**, or 1 when that cell is `−1` (`L04086`/`L04087`), and `Weapon::Equip` **adds** rather than assigns — `L04088` loads the byte at `+0x50`, `L04089` subtracts 1, `L04090` adds it and `L04091` stores — with `R0853` subtracting the same term. A whole-image `disp:12c` sweep on the repaired table returns 130 hits / 81 owners / 1 orphan; the field is a byte, so every byte-wide hit is a candidate and the four **writes** are the complete population: the constructor, that pair, and `L00278` in `R0146`, which sets reach **and** scanRange to 5 for an actor whose `+0x0e` is `0x18` — a typeID no shipped Units row carries, so what reaches it is Unknown. Blind spot, stated: `+0x12c` lies outside all three `HERO-MOD-016` blocks, so no wholesale fold can touch it.)* When `R0041` fails, `R0042` issues a move-to-**actor** order (`R0043`) and sets `actor+0x54 = 1`, so the approach tracks a live target and is re-evaluated at the mover's next event, on top of the per-cell dynamic re-plan `claims/move.md` records; the strike sub-phases run only under state 3

**Confidence.** High (the range function and both gates are read at instruction level, and the footprint term is an instruction rather than an inference) / **Medium** on the re-path cadence — `R0043`'s own body was not read here

**Amended.** `AI-716` finds class word `0x18` on 57 `Data.bin` Humans rows, and the state-`0x17` arm that tests it has no writer of its state (`AI-STATE-043`); `AI-714` lists the reach writers and the install-save values.

### HERO-DEATH-026

**Death is a three-stage arm of the actor's own tick; the corpse keeps its cells until the dying countdown expires *and* its health is at or below −10, and `MOVE-ID-016`'s id release is confirmed from the death path's own instructions.** On `(s16)actor+0x94 <= 0` (`R0864`) the tick takes its death arm. **First tick**: `actor+0x13c == 0` → set it to 1, interrupt the cast (`R0014`), **halve the defence** `actor+0xbe` (the arithmetic shift right by 1 at `L04092`), load `actor+0x6c = vt+0x6c() − 1` — the `dyingTime` column (`R0691` slot `0x21` for units; `R0692` slot `0x17` for humans, **defaulting to 8** when the column is −1) — and broadcast 0x409. **Each tick after**: decrement while positive (`L04093`). **When it expires**: `if ((u8)actor+0x4a > 1) actor+0x94 = −1000` (`L02546`; `+0x4a` is `movementType`, above 1 on exactly Ghost/Bee = 2 and Bat_Sonic/Dragon = 3, so those four leave no corpse), then `if (actor+0x94 <= −10)` set `actor+0x54 = 0x10` and call the teardown `R0208` (`L04094`, its only caller). **Occupancy is released there and nowhere earlier**: `R0865(world, actor)` loops the `vt+0x1c() × vt+0x1c()` footprint into `R0057`, which finds the cell record in the hash table at `world+0x540b4`, clears the mover's slot by the block class `vt+0x20()` and, when no occupant is left, writes the static block bytes back into the two planes; then it frees the **reserved next cell** `mover+0xa6` through `R0046` and zeroes `mover+0xa6`/`+0x80`/`+0x76` (`L04095`…`L04096`). `R0866` snaps the position's sub-cell offsets to `0x80`. `R0208` ends in `R0867`, the decay machine: `−1` health on every tick whose global counter `[L00285]` has its low bit clear (`L04097`…`L04098`), stage `actor+0x13c` = 2/3/4 as health passes −10/−20/−40, and **below −600** stage 5, health pinned to −10001 *(narrowed 2026-08-12 by [EXP-0147]: a save disagrees. Of the eight stage-5 records in the corpus (23 files at the landing; the eight added there carry none) four read −10001 and four read −10007, each stably - the same identity key carries the same value across saves minutes apart. The stage ladder, the −600 threshold and the id release are intact and `+0x13c == 5` coincides with `+0x04 == 0` 8/8; what falls is that −10001 is what a stage-5 corpse carries in a file. `SAV-DEATH-051`, retracted.md.)*, `R0868(actor+0x4)` freeing the id bitmap bit and `actor+0x4 = 0` (`L04099`…`L04100`); every stage change is broadcast as message 9. *(amended by [EXP-0076]: **the counter is named and so is the decay's cadence.** `[L00285]+0x00` is the **full-tick** counter, advanced once per **16** sub-ticks (`SESS-TICK-004`), so "every tick whose low bit is clear" is every second full tick ≈ 2 s at the shipped default speed. And `R0867`'s caller — not stated here — is `R0860`, which the server tick runs on the sub-tick phase `% 16 == 12`, i.e. **once per full tick**, over the dead list at `[L00285]+0x14 → +0x0c`. So the corpse loses 1 health every two full ticks and reaches −600 in ≈ 20 minutes at default speed.)* *(amended by [EXP-0121](../experiments/EXP-0121-death-row/): **"when it expires" is a floor, not a moment.** `actor+0x6c` is decremented only while positive (`L04101 JLE L04102`) and nothing else writes it while the actor is dying, so once it reaches 0 it stays 0 and the tick re-runs `L04102`…`L04103` — the `movementType` arm and the `<= −10` test — on **every** invocation. The teardown fires on the first tick at which health is at or below −10, which may be the tick the countdown expires or any tick after it. `HERO-DWELL-065`. Health can still move because the strike does not require a live target (`HERO-FINISH-066`), and the countdown is in **sub-ticks**, not full ticks (`HERO-DYETICK-067`). "its only caller" now rests on a raw dword scan as well as `callto:` — `R0208` and `R0867` each appear **zero** times in the image as data, so no pointer table reaches either. A corpse is still a **live actor** and a heal reverses this arm's first tick — the stage byte is cleared and the halved defence doubled back (`HERO-REVIVE-068`), which also corrects one address above: the halving's arithmetic shift right by 1 is at `L04104`, and the `L04092` cited here is the subtraction of the sign word in the sign-extend/subtract/shift idiom, one instruction earlier.)*

**Confidence.** High (every hop is a listed instruction, `R0208` has a single caller, and the id release is re-derived here rather than cited) / High for the cadence ([EXP-0076], three routines read whole) / High for the corrected dwell ([EXP-0121](../experiments/EXP-0121-death-row/), the countdown's complete writer set plus the branch's own `rel8`)

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md). `HERO-207`: the stage tests are strict (< -10, < -20, < -40, < -600), the machine returns at once below -10000, and a Player's primary hero enters the ladder at -50.

### HERO-KILL-027

**Experience is paid per landed blow in proportion to the health removed, only to a human class, and a kill also pays gold from three template columns.** `R0246`'s last act is `attacker->vt+0x64(target, dmg, 0)` (the virtual call through slot offset 0x64 at `L04105`), gated on `dmg > 0`, the target having been **alive before the blow** (the flag at frame offset −0x8, set at `L04106` from the pre-hit health) and `target+0x94 > −10` (`L04107`…`L04108`). On the base actor class `vt+0x64` is `R0869` — three instructions and a return popping 0xc argument bytes, so a **monster gains nothing**; on both human classes it is `R0870`, which computes `xp = ftol(target+0x1c × 0.5 × dmg / (s16)target+0x96 + 1)` (`L04109` loads `target+0x1c` as an integer, `L04110` multiplies by the double `[L02973] = 0.5`, `L04111` by the integer `dmg`, `L04112` loads the integer divisor, `L04113` divides, `L04114` adds the double `[L04115] = 1`, `L04116` truncates; the constants are read out of the image, `evidence/rom-constants.txt`) and passes it to `vt+0x5c` = `R0810`. `target+0x1c` is the units table's **`XPvalue`** (`L04117`, the streamer's last store) and `+0x96` is `healthMax`, so a kill pays `XPvalue/2` spread across the blows by the fraction of maximum health each removed, plus 1 per blow — before the `Mind/30 + 0.25` scaling (`HERO-SKILLGATE-074`; `HERO-XP-010`, cited here when this row was written, is **retracted** and replaced by `HERO-XP-077`). Two refusals sit in `R0810`: attacker and target sharing a player (`L04118`), and the diplomacy byte's bit 1 (`L04119`). Gold: `R0208`, for `actor+0xe > 0x40` (`L04120`), pays `treasureMin.1 + U[0, treasureMax.1]` when `treasure.1 Gold` exceeds `U[0,100]` (params `0x26`/`0x27`/`0x28` = titles 39/40/41, `L04121`…`L04122`) and builds the sack via `R0871` when that or the corpse's inventory is non-empty

**Confidence.** High (both vtable slots are dumped and read, the guard is the strike's own compares, and the two field identifications ride `HERO-CADENCE-023`'s offset law) / ~~**Unknown** which skill absorbs the gain~~ — **closed by [EXP-0135]** (`HERO-SKILLGATE-074`): with the bit **set** the slot is the spell's `Sphere` and a blow, which carries spell id 0, is dropped outright; with it **clear** the slot is `actor+0xb6`, the weapon's own attack type. So this row's per-blow experience reaches a **weapon** skill for a fighter and reaches **nothing at all** for a spellbook carrier

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md). `MAGIC-473`: on the kill feed the slot is the Sphere of the Spells row whose id equals the victim's damage-kind byte `+0x48`, which is Fire for kinds 1..5.

### HERO-AGGRO-028

**Being struck does not give the victim a target — it makes the two *players* mutually hostile, and acquisition does the rest.** `R0265`'s tail stores the attacker in `target+0x40` (`L04123`), copies `A+0x15` into `target+0x48` when the attacker has `+0x4c & 4` and zeroes it otherwise (`L04124`…`L04125`), and — when both actors have a player — calls `R0226([L00004], attacker, target)` (`L04126`). That routine sets the victim's `order+0x54 = 1`, records the attacker's cell in `order+0x58` and clears `order+0x5a` (`L00652`…`L00654`), then calls `R0126(ai + 0xa9bc, attacker, target)`, which indexes the **same diplomacy matrix the acquisition filter reads** at `[attackerPlayer][victimPlayer]` and at the mirrored `[victimPlayer][attackerPlayer]` and, for each cell whose low two bits are clear, **sets bit 0** and notifies a human player (`L04127`…`L04128`). Since `R0021` keeps exactly the candidates whose byte has bit 0 set, one blow on a neutral turns his whole faction hostile, symmetrically and permanently

**Confidence.** High (the hook, its arguments and the matrix arithmetic are read at instruction level, and the matrix address `ai+0xa9c4` is the one the acquisition filter indexes) / **Medium** that this is the *only* retaliation mechanism — the victim's own AI arms were not enumerated, the same limit `HERO-TARGET-024` carries / ✖ ("for each cell whose low two bits are clear, **sets bit 0**" was right about the instruction and wrong about the consequence stated beside it: "one blow on a neutral turns his whole faction hostile" holds only where bit 1 is clear)

**Amended.** *(amended by EXP-0074: **the flip is not unconditional — the test of the low 2 bits at `L00251` guards it, so a cell whose bit 0 *or* **bit 1** is already set is left alone.** Bit 1 is the scenario's "allied, and it stays that way": the `.alm` loader writes it from the type-5 row and forces it on the diagonal, and **37 of the 866 ordered off-diagonal pairs in the shipped corpus carry it** — on those, one blow turns nobody hostile (`AI-DIPLO-004`, `AI-DIPLO-005`). "Symmetrically" also needs a bound: the *flip* writes both directions, but the authored relation the flip acts on is **not** symmetric — 102 of those 866 pairs disagree with their mirror on bit 0.)*

### HERO-DMG2-029

*(re-tested by EXP-0072 with the Units schema decoded, and it holds — on **two** shipped roots, EN and RU, whose `Data.bin` files differ: `attackKind` is `−1` on 48 classes and `3` on eight, never 1 or 2, and the Units collection is byte-for-byte identical between the roots. One mechanism the row asserted implicitly is now an instruction: `−1` does **not** reach arm 0 by being `≤ 0`, because the helper `R0872` skips the store entirely on `−1` — it reaches arm 0 because the local is **pre-set to 0** at `L04076`, before the read. A consumer that treats an absent `attackKind` as anything but 0 diverges.)* **The `+0xb7`/`+0xb8` pair is a class's `physicalMin`/spread routed by the `attackKind` column; it is reduced by `target+0xc6` and never by absorption — and no shipped class takes that arm.** In `R0265` the second component is gated only on `A+0x11 + A+0x12 > 0` (`L04129`), rolled `A+0x11 + U[0, A+0x12]` (`L04130`), reduced by `ftol(v × (100 − target+0xc6)/100 + 0.75)` clamped at 0 (`L04131`…`L04132`) and added to the total; the absorption subtraction of `target+0xc0` at `L04133` is inside the physical block only, and no hit-roll gate stands on this path. A third component follows — `A+0x13`/`A+0x14`, with `A+0x15` selecting a protection through a five-way jump table at `L04134` (1→`+0xc4`, 2→`+0xc6`, 3→`+0xc8`, 4→`+0xca`, 5→`+0xcc`; anything else takes the error string at `L04135`). The **writer** is `R0180`'s `attackKind` switch: `<= 0` → `+0xb4`/`+0xb5`; `== 1` → `+0xb7`/`+0xb8` (`L04136`/`L04137`); `== 2` → `+0xb9`/`+0xba` **negated**; `== 3` → `+0xb4`/`+0xb5` **and `actor+0x4c |= 0x10`** (the OR with 0x10 at `L04138`) — which identifies `HERO-DAMAGE-022`'s auto-hit override as that arm. The shipped population of the column is exactly `−1` on 48 unit classes and `3` on eight (Bat_Sonic ×4, Bee ×4, which therefore **never miss**), and **1 and 2 on none**, so on a shipped map the second component is zero and its own gate skips it. Instrument: `EnumRefs disp:b7`, whole image on a repaired table — **3 hits, 0 orphan**; the field is a byte, so every byte-wide hit is a candidate and the whole population is listed (a read in `R0059`, the writer above, and `R0280`'s zeroing store at `L04139`). `disp:b8` adds only those same two stores inside the actor module; `disp:bb` (`A+0x15`) returns **0 hits anywhere in the image**. **Blind spot, stated:** `+0xb7` is offset 0x11 inside the 0x40-byte live block at `actor+0xa6` that `HERO-MOD-016` shows being folded wholesale from a modifier copy, and a store through that base carries no displacement — so "one writer" is a claim about displacement-addressed writers only

**Confidence.** High (the resolver's three components are read whole, the switch is read whole, and the population is a corpus census of the column) / **Medium** on "never non-zero in play", which the modifier-fold blind spot bounds

**Amended.** The jump-table mapping for attack kinds 2 and 4 is corrected in [`retracted.md`](retracted.md): the table `L04134` leads kind 2 to `+0xc6` and kind 4 to `+0xca` (`MAGIC-453`); the clause above listed the arms by address. The table, its five arms, the writer and the other clauses stand.

### HERO-CLAMP-030

**The blow's three components carry three different clamps, and only the physical one can leave its block negative.** `R0265`, read whole. **Physical**: `dmg = A+0x0e + U[0, A+0x0f]`, the hit test, then `dmg -= target+0xc0` (`L04133`) — and **immediately a clamp at 0**: (`L04055` compares the 32-bit damage local with zero, `L04056` jumps to `L04140` when it is not negative, `L04057` stores zero into it). So an over-absorbed physical blow contributes exactly **0**, and `HERO-DAMAGE-022`'s silence beside `HERO-DMG2-029`'s explicit clamp is filled. The clamp sits **before** the damage-kind multiply and there is **none after it**, while components two and three clamp **after** theirs with the branchless `XOR`/`CMP`/`SETL`/`DEC`/`AND` idiom (`L04141`…`L04132`, and the same five times over in the jump-table arms at `L04142`, `L04143`, `L04144`, `L04145`, `L04146`). The asymmetry is load-bearing because the physical divisor is read **unsigned** — a zero-extended byte load (`L04147`, from the table at offset 0xce) — while the other two read theirs sign-extended (`L04148`, `L04149`): a damage-kind byte above 100 makes `(100 − res)` negative, and the physical component is added to the total **unconditionally** at `L04150` while the third is gated `> 0` at `L04151`. **Two rivals killed by instructions, not by argument.** The clamp is not redundant against the multiply, because `L04152`/`L04153` skip the multiply entirely when the resistance byte is 0 — the shipped majority, 42…54 of 56 classes per column — and a negative would pass through untouched; and it is not redundant against the return clamp `L04058`/`L04154`/`L04155` (`return max(total, 0)`), because a negative physical component cancels a positive elemental one and `max` cannot restore that. Reachability, censused on **both** roots: **0 of 56** classes carry a `res.*` cell above 100 (max 80) and **0** a protection above 100 (max 100), so no shipped *template* reaches the negative path — but `HERO-FOLD-033`'s fold adds the six damage-kind bytes 8-bit with no clamp, so the live field is not bounded by that census

**Confidence.** High (the routine is read whole, each clamp is its own named instruction sequence, and both live rivals are refuted by cited instructions) / **Medium** on "no blow in play reaches the negative path", which is a template census the modifier fold bounds

### HERO-AUTOHIT-031

**The auto-hit bit does two things, and the second one is published nowhere: it skips absorption.** `L04156`/`L04157` test the hit result against zero and jump to `L04055` on zero, and `L04158`…`L04054` load the byte at `+0x4c`, mask it with 0x10 and jump to `L04055` when it is set — and the jump target is **past** the subtraction at `L04133`, so an attacker carrying `actor+0x4c & 0x10` is reduced by no absorption at all, on top of never missing (`L04159`…`L04160`). A **null** attacker takes the same exit, so a source-less blow is also unabsorbed. `HERO-DMG2-029` fixes the bit's writer as the units streamer's `attackKind == 3` arm (the OR with 0x10 at `L04138`), whose shipped population is **8 of 56** — `Bat_Sonic` ×4 and `Bee` ×4, identical on both roots — so those eight classes ignore armour *and* never miss. A consumer that applies absorption unconditionally over-protects every target of those eight, and `Bee` is 11 of mission 1's 21 hostile placements (`UNIT-M10-018`)

**Confidence.** High for the skip (one `JNZ` whose target address is the whole of the claim) / **Medium** that `attackKind == 3` is the only writer of the bit: the sweep covered the register-destination OR-with-0x10 forms (three byte registers) — 11 / 5 / 4 hits, 0 in orphan code, exactly one of them in the actor module at `L04138` — and is blind to the memory-destination OR-with-0x10 at `+0x4c` and to a wholesale copy of the containing block

### HERO-HEALTH-032

**What reaches the health field, read at the write: `max(total, 0)`, subtracted 16-bit, with no guard on either side.** The resolver's last act is a compare of the total with zero at `L04058`, a jump to `L04161` when positive at `L04154` and a zeroed return value at `L04155`, so it returns 0 for any non-positive total. The melee strike then does `L04162` loads the 16-bit health at `+0x94`, `L04163` subtracts the 16-bit damage local and `L04164` stores it back — a **16-bit** read/subtract/store, with no floor at 0, no cap at `healthMax` and no re-read. Three consequences a consumer must carry. A blow **can never raise** health, which is why both readings of the physical clamp agree at the write and why the clamp's real effect is *inside* the total rather than at the field. Health goes arbitrarily negative, which is exactly what `HERO-DEATH-026`'s decay machine and its `−1000` / `−10001` pins consume. And the subtraction is modulo 2^16 — unreachable on shipped numbers, since three components of at most `255 + 255` cannot reach 32 768, but a real width. `R0246` is the **only** `vt+0x4c` call site in the actor module: an instruction-pattern search for indirect calls through offset +0x4c over the whole image returns **34 hits / 26 owners / 1 in orphan code**, and `L02047` is the sole one in `004f….`; blind to a call through a register Ghidra resolved to no target

**Confidence.** High (every step is a named instruction and the return clamp is read at the return, not inferred from the arithmetic). **This row does not claim the strike is the only writer of `+0x94`**: `disp:94` word-wide names `R0003`, `R0564`, `R0565`, `R0843`, `R0873` and `R0043` as further stores, none of them read here. *(amended by EXP-0122: all six are read, and the complete word-wide writer set of `+0x94` is **36 stores**, each attributed to what causes it — six of them the server clock's and thirty needing a blow, a spell, an effect, a heal, a removal from the map, a constructor, a template, a load or a script action. Two instruments reduced independently agree on the same 36 with nothing on either side. `HERO-ZERO-070`.)*

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

### HERO-FOLD-033

**`R0845` folds fourteen fields, not two — the six damage-kind bytes among them, 8-bit and unclamped.** Read whole, `R0845`…`L04165`: a first loop `i = 0..5` adds `src[+0x04 + 2i]` into `dst[+0x04 + 2i]` as `u16` (`L04166` / `L04167` / `L04168`, bound `L04169 CMP …,0x5`); a second loop `i = 0..5` adds `src[+0x10 + i]` into `dst[+0x10 + i]` as `u8` (`L04170` loads the source byte at `+0x10`, `L04171` adds the destination byte and `L04172` stores it); then `+0x00` and `+0x02` as `u16` (`L04010`…`L04173`). With `dst = actor+0xbe` that is defence, absorption, the **six** protections `+0xc2…+0xcc` — index 0 at `+0xc2` filled by no column, exactly like `+0xce` — and the **six** damage-kind bytes `+0xce…+0xd3`: `2 + 2 + 12 + 6 = 0x16`, the block's own `memset` size. `HERO-ARMOUR-018` describes this routine as adding `src+0` into `dst+0` and `src+2` into `dst+2`; those are two of the fourteen adds, and that row is amended rather than retracted because what it used the routine for — identifying defence and absorption — is untouched. What is new is the consequence: the damage-kind resistance `HERO-CLAMP-030`'s physical block reads **unsigned** has an unclamped 8-bit adder, so an item or effect modifier can carry the live field past 100 — and past 255, wrapping

**Confidence.** High (the routine is read end to end, both loop bounds are its own `CMP …,0x5`, and the block size is the `memset` argument `HERO-MOD-016` already cites)

**Amended.** *(amended by EXP-0433: the closing consequence, that an item or effect modifier can carry the live field past 100, is narrowed. The Armor and Shield blocks add zero there (`ITEM-ARMFOLD-033`) and no effect arm stores into the modifier damage-kind bytes (`ITEM-EFFARM-146`); the writers are listed in `HERO-MODDK-161`. The fold itself, its widths and the unclamped 8-bit adder stand.)*

### HERO-DERIVE-034

**A hero's melee pair and its to-hit sibling are built by one routine out of additive terms, and the two ends of the pair do not carry the same terms.** `R0280` (the actor's `vt+0x50`) writes, in this order: `actor+0xb5 = ftol(1.1^Body / 20)` at `L04174`, then `actor+0xb4 = actor+0xb5` at `L04175` — the **spread is computed and the base copied from it**, so the bare pair is equal; then `actor+0xa6 = ftol((1.1^Body + 1.1^Reaction) / 5)` at `L04176`; then, gated on `actor+0xb6 > 0` by one `JLE` at `L04177`, `actor+0xa6 += 3 x skill[actor+0xb6]` (`L04178`) and `actor+0xb4 += skill[actor+0xb6] / 5` (`L04179`, `IDIV` by 5, truncating); then the modifier fold at `L03969`. So `base = ftol(1.1^Body/20) + skill/5 + mod(+0xf4)` and `spread = ftol(1.1^Body/20) + mod(+0xf5)`, and since the roll is `base + U[0,spread]` the **Body term enters the minimum once and the maximum twice** while the **skill term reaches the base alone**. The three constants are read from the shipped bytes through the PE section table rather than from a decompiler: `[L04180] = 20` (`L04181`), `[L03956] = 5` (`L03955`), and `R0874`'s base is `0x3FF199999999999A` = 1.1, assembled by the two `PUSH`es at `L04182`/`L04183`. `__ftol` (`R0279`) sets `RC=11` before `FISTP`, so it truncates toward zero and every `x + 0.5` in this chain is round-half-up. Both bytes are **u8, wrapping, never clamped** — the store is a byte store of the low byte of a 32-bit `ftol` result, and the resolver reads both ends unsigned (`L04184`, a zero-extended byte load of `+0xe`; `L04185` the same for `+0xf`), so a Body above 110 wraps the term. `Weapon::Equip` calls `vt+0x50` itself at `L04009`, which is why a sheet is right the instant an item is equipped

**Confidence.** High (every term is a named store inside the one routine that writes these fields for a hero; the constants are read out of the image; and the two live rivals — a multiplicative stat factor, and a term symmetric across the pair — are each killed by an instruction rather than by absence, see `HERO-FOLD-035`)

### HERO-FOLD-035

**The equipment fold into the `+0xa6` block is seven plain `ADD`s and one assignment — there is no multiply anywhere on the path from an item to a damage number.** `R0840(this = actor+0xd4, arg = actor)` dispatches to two block folds: `R0875` to `R0845` for the `+0xbe` block (`HERO-FOLD-033`), and **`R0846(dst = actor+0xa6, src = actor+0xe6)`** for this one. That routine is 53 instructions, read end to end over `R0846`…`L04186`: `dst+0x00 += src+0x00` as u16 (to-hit), then `dst+0x0e`, `+0x0f`, `+0x11`, `+0x12`, `+0x13`, `+0x14` each `+=` as u8, then `dst+0x15 = src+0x15` **assigned**. It contains no `IMUL`, no `FMUL` and no shift. `dst+0x10`, the attack kind, is **not** folded — `Weapon::Equip` writes the live field directly at `L04008`. The consequence a consumer needs is that every contribution to a damage number is an integer addition, so the only non-linearity in the whole chain is `1.1^Body` and two truncations. **Instrument and blind spot, stated.** The complete byte-wide writer set of `actor+0xb4`/`+0xb5` is `EnumRefs disp:b4 disp:b5` on a repaired table — 159 and 8 hits, of which 18 and 8 are byte-wide, 0 in orphan code — and it is `R0280` (this row), `R0180` (the **Units** streamer, `HERO-DMG2-029`, which a hero never reaches) and `R0876` (the constructor defaults, 1 and 1). **This fold is invisible to that sweep**, because it stores through a pointer rebased to `actor+0xa6` and therefore carries displacement `0x0e`/`0x0f`; it is enumerated here positively instead, by reading `R0840`'s two calls, which is the blind spot `HERO-DMG2-029` named and did not close. A wholesale `memcpy` of the actor would carry no displacement at all and no displacement sweep can see one. The modifier pair `+0xf4`/`+0xf5` has exactly three contributors — `R0850` (Weapon::Equip, `ADD`), `R0853` (Weapon::Unequip, `SUB`) and `R0843` (the effect apply/remove pair) — and **no armour or shield routine is among them**, so a shield or a breastplate can never move a damage number

**Confidence.** High (the fold is read whole, and its absence of a multiply is a property of 53 transcribed instructions rather than of a search; the writer sets are complete populations under the field's own width, with the one blind spot named and then closed by direct reading)

**Amended.** Instruction counts corrected. *(The ADD and whole-body instruction counts are corrected by SAV-HUMFOLD-446; the seven destinations and assignment below stand.)*

### HERO-STATDMG-036

**Of the four stats, only Body reaches damage and only Body and Reaction reach to-hit — established by an exhaustive read census inside the sole writer, not by failing to find one.** In `R0280`, the only routine that writes `actor+0xb4`/`+0xb5`/`+0xa6` for a hero, the stat words are read as follows. **Mind** (`+0x88`): **four** reads — `L04187`, `L04188`, `L04189`, its own cap clamp, and `L03910`, the sight term. **Spirit** (`+0x8a`): its cap clamp (`L04190`/`L04191`/`L04192`), mana (`L04193`, `L04194`), the five protections (`L04195`) and their clamps in the tail. Neither appears on the damage arm or the to-hit arm at all. **Body** (`+0x84`): eight reads, among them the damage term at `L04196` and the to-hit term at `L04197`. **Reaction** (`+0x86`): nine reads — cap, sight, speed, defence, and the to-hit term at `L04198` — and **none of them is the damage arm**. So no stat enters multiplicatively, through a table, or through a threshold: the only stat expressions on these two paths are `ftol(1.1^Body/20)` and `ftol((1.1^Body + 1.1^Reaction)/5)`. That is why the two outputs move together in play, Body raising both, while the pair's own ends do not — Body is added to base and to spread, the skill only to base. **The census is over one routine rather than over the image**, which is what makes it decisive: the fields' complete writer set is fixed separately by `HERO-FOLD-035`, so no other routine can introduce a stat term for a hero

**Confidence.** High (a positive enumeration inside the only writer, every read attributed to a named output, rather than an absence inferred from a whole-image sweep)

### HERO-BARE-037

**The unarmed hero is the same routine with one gate closed, and below Body 32 he does literally zero damage.** `Weapon::Unequip R0853` subtracts the three modifier fields its inverse added and writes **`actor+0xb6 = 0`** at `L04199`, then calls `vt+0x50` at `L04200`. With `actor+0xb6 = 0` the `JLE` at `L04177` skips **both** skill terms, and with the modifier pair back at `(0,0)` the fold adds nothing — so `base = spread = ftol(1.1^Body / 20)` and the roll is `[d, 2d]`, which is the reading `HERO-DAMAGE-022` retracted `HERO-COMBAT-011`'s degenerate range in favour of. `1.1^Body >= 20` first at **Body 32**, so a bare-handed hero rolls `0-0` at Body 15, `1-2` at 32, `2-4` at 39 and `3-6` at 43. There is **no hidden bare-hands weapon**: `Data.bin` does ship a Weapons row `BareHands` (`@.physicalMin` 1, `@.physicalMax` 2, `@.attackType` 3) which would have made this row wrong, and a `StrDump range:400000:L13137` ASCII census over the whole mapped image finds **0** occurrences of that string, so no instruction can reference it — the row is reachable only from a Units `EquipItem` column, i.e. a monster template. Instrument: a string census over the image's mapped range, which is immune to the function-table blind spots a `callto:`/`disp:` sweep has; what it cannot see is a string assembled at runtime from fragments

**Confidence.** High (both halves are instructions — the `0xb6` clear and the gate it closes — and the one live alternative, an implicit `BareHands` equip, is excluded by a whole-image string census rather than by not having found it)

### HERO-SHEET-038

**The character sheet prints `[base, base + spread]`, which closes `HERO-ARMOUR-018`'s open display clause and makes every figure in this ledger directly comparable with what the owner reads on screen.** `R0877` formats the damage line through the literal `%d-%d` at `L04201` (`EnumRefs refto:L04201`: **2 hits, 1 owner, 0 orphan**). At `L04202`…`L04203` it zero-extends both bytes and **adds** them before pushing: the sum, then the first byte, then the format string `L04201`. The same shape repeats at `L04204`…`L04205` over an adjacent pair of stack bytes. `+0x148`/`+0x149` are the block `R0808` fills from `actor+0xb4`/`actor+0xb5` at `L04206`/`L04207`, after calling `vt+0x50` at `L03922`. So the first number on the sheet is the base and the second is base+spread — **exactly the roll's own bounds** — and this is a third, independent kill of the `(min, max)` reading, alongside the resolver and the weapon fill that `HERO-DAMAGE-022` used. `HERO-ARMOUR-018`'s residual, *under the read fill the same sheet requires `+0xf5 = 8` if the client prints `[base, base+spread]`, and that display routine is still unread*, is discharged: it does. *Origin:* the owner's 8–16 sheet reading is consistent with a weapon whose scaled pair is `(8,8)`, of which `Data.bin` admits several; which item he carried is still not recorded, so that row's Medium on the reconciliation is unchanged and nothing here rests on it

**Confidence.** High (the format literal's reference set is complete at 2 hits, and the arithmetic is three transcribed instructions ending in the `PUSH` order)

### HERO-START-039

**A new campaign hero is handed exactly one weapon, chosen from ten string literals by a jump table on his one trained skill — and which of the two sets he gets is a conjunction of two tests, neither of which a shipped campaign is here shown to satisfy.** `R0837(slot, value)` zeroes skill slots 1..5 (`L03935`), writes `skill[slot] = value` (`L03936`), recomputes, then the compare with 0xa at `L03942` picks between two arms. The **ordinary** arm (`value <= 10`) dispatches on `slot - 1` through a five-entry jump table at `L04208` (`L04209`) and `new(0x84)`s a `Weapon` from that slot's literal: **`Iron Short Sword`** (`L04210`, slot 1 Blade), `Uncommon Bronze Axe`, `Uncommon Bronze Mace`, `Bronze Pike`, `Uncommon Wood Short Bow`, plus `Wood Staff {castSpell=Fire_Arrow:10}` on the mage arm. The **high** arm (`value > 10`) gives `Uncommon Steel Two Handed Sword`, `Uncommon Steel Axe`, `Uncommon Steel Mace`, `Uncommon Steel Pike`, `Uncommon Magic Wood Short Bow` and the `Fire_Arrow:20` staff. All ten resolve **10/10** through `R0665`'s two lookups on both roots (`ITEM-SCALE-017`). The value is chosen at `L04211`…`L04212` by a **conjunction**: `[L03937] == 2` **and** `campaign+0x6bc == 2` push `0x14`; anything else pushes `0x0a`. So `HERO-SKILL-009`'s *20 when `[L03937] == 2`* is amended with the second condition it was missing. `EnumRefs refto:L03937` returns **seven writes and not one of them is the immediate 2**; the only two writers that could deposit it, `R0878` and `R0879`, are reachable solely as `.rdata` slots `L04213`/`L04214`, i.e. MFC message-map handlers. Instrument blind spot: `refto:` is reference-manager based and would miss a write from undisassembled code or through a computed address

**Confidence.** High for the dispatch, the ten literals and the conjunction, each read at instruction level / **Medium** for *a shipped single-player campaign takes the skill-10 arm*, which rests on the absence of an immediate-2 writer rather than on reading the menu chain that sets the mode

**Amended.** `TAVERN-089`: `R0878` and `R0879` are not handlers that could deposit a 2. They are catch blocks that store 1 and 0. The global has nine direct stores, not seven, and none writes 2 (`claims/retracted.md`).

### HERO-APPEAR-040

**What the wire carries about a hero's appearance is the actor's `typeID` and a face byte, under one mask bit — and the class accessor is nine instructions with no arithmetic in it.** `R0059`, the actor serializer, gates two pushes on bit `0x4000` of the field mask at `[frame+0x10]`: `R0880(actor)` at `L04215`, then `byte [actor+0x4b]` at `L04216`, each handed to the byte writer `R0881` with `0x4000` as its tag. `R0880` is the whole of the class computation and it is a 16-bit load of `+0xe` (`L04217`) — the `typeID` `HERO-SPEED-008` already reads at that displacement — so **nothing is derived on the producing side**. The client decodes the pair into two globals, `[L03223]` and `[L04218]`, at `L04219` and `L04220`, both gated on the same `0x4000`, and `EnumRefs refto:L03223` returns **8 hits, 1 owner, 0 orphan**: that one write and seven reads, all inside `R0509`

**Confidence.** High (the mask test, both pushes and the accessor's single load are named instructions; the class global's writer set is a whole-image reference enumeration with its instrument and its 0-orphan count stated)

### HERO-APPEAR-041

**The id range `[0x20, 0x40)` is the hero range, and for it the client throws the shipped class away: it banks two bits and forces the drawn class to `1`.** `drawable+0x20` is assigned the wire class byte at `L02143` and is the subscript the frame selector uses on the `units.reg` class array (`L04221` loads `drawable+0x20`, `L04222` indexes the array of 4-byte entries). `R0590`, called one instruction later at `L03117`, splits on it: the compare with 0x40 and greater-or-equal exit (`L03166`) and the compare with 0x20 and below exit (`L03167`) send everything outside the range to `L03170` — both branch targets fixed by their own `rel8`, `0x51` and `0x4c`, so the hero block is exactly the 76 bytes `L04223..L03170`. Inside it: `typeID − 0x21` (`L04224`), then bit 0 of it sets bit 2 and bit 1 of it sets bit 1 of `drawable+0x18c` (with bits 0 and 3 set unconditionally by an OR with 0x9), then the 32-bit store of 1 to `+0x20` (`L03169`). By `HERO-CLASS-013`'s constructor arithmetic `typeID - 0x21` is `gender` for a fighter and `gender + 2` for a mage, so `+0x18c` **bit 2 is the sex axis and bit 1 the fighter/mage axis**; `1` is `units.reg` `ID 1`, `Unarmed Fighter`. The shipped roster occupies `1..27` and `64..80` only, so `[0x20,0x40)` is a range no class ever holds and the discard costs nothing

**Confidence.** High (every branch, immediate and store is a named instruction, and the two range tests are settled by branch displacements in their own listing rather than by a second decode; the bit-to-axis mapping is `HERO-CLASS-013`'s already-published addend/base split applied to a `LEA`)

### HERO-APPEAR-042

**A player's character is drawn as whatever its visible equipment says, through a seventeen-arm name chain — the drawn class is DERIVED, and the derivation is a string comparison.** `R0551` (`L03209`, the instruction after `R0590`) returns immediately unless `drawable+0x18c & 1` (`L03171`), the bit the hero arm sets. It then builds a body name: slot 0 of a twelve-entry array at `drawable+0x15c` gives `(byte[slot+6] & 0x1f) - 1` (`L04225`…`L04226`), which indexes a registry string through `R0668` on the section object `L04227` (`L04228`); a non-null slot 1 (`+0x160`, `L04229`) appends `"_"`; and when `+0x18c & 2` (mage) turns the name out as `"unarmed"` it is replaced by `"mage"` (`L04230`), or by `"mage_st"` when the action code `+0x84` is `6`, the dying action (`L04231`, `L04232`). The name then runs a chain of seventeen compare-and-store arms over `L04233..R0882`, each a 32-bit immediate store to `+0x20`, mapping `unarmed→1 unarmed_→2 swordsman→3 swordsman_→4 swordsman2h→5 axeman→7 axeman_→8 axeman2h→9 clubman→10 clubman_→11 pikeman→12 pikeman_→13 archer→14 bowman→14 xbowman→15 mage_st→24 mage→23` — **sixteen distinct `units.reg` ids from seventeen names**. Both roots, reproduced by a second instrument that reads the `BE`/`BF` literal loads and the 32-bit stores at displacement `0x20` as raw bytes through the PE section table with no disassembler in the path (`tools/heroappear -mode image`)

**Confidence.** High (the gate, the two slot expressions, the three special cases and all seventeen arms are named instructions, and the arm table is reproduced by a second instrument from the image's own bytes) / **Medium** for reading slots 0 and 1 as *weapon* and *shield*: what is established is that slot 0 supplies the name and slot 1 the `"_"`, and the labels come from `UNIT-EQUIP-005` and from the sheet names, which are not evidence

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the named instructions and the raw-byte read of the arm table, which uses no disassembler.

### HERO-APPEAR-043

**A hero's pixels do not come through `units.reg`'s `File` at all: the sheet is loaded by a composed path, and the directory is an armour material's `Path` out of `material.reg`.** `R0551` assembles `graphics\units\` (`L04234`) + a directory + a separator + the body name + `\sprites.256` (`L04235`), and the same with `\spritesb.256` (`L04236`), then `operator new(0x24)` — `CGameBitmap`, `UNIT-RTTI-024` — twice through the `.256`/`.16a` constructor `R0753` (`SPR16A-RDR-017`) into `drawable+0x194` and `+0x198` (`L04237`, `L04238`). The directory is a three-way: a mage always takes `heroes` (`L04239`, a bit-1 test, `L04240`); a fighter with no object in slot 7 (`+0x178`) takes `heroes_l` (`L04241`, a zero branch, `rel8 = 0x4f`, target fixed at `L04242`); otherwise `stringPool[[L04243] + (word[slot+6] >> 12)]` (`L04244`…`L04245`), the top four bits of slot 7's `u16`. `L04243` has **1 reference image-wide** and is BSS, so its table is not readable statically; it is `units/material.reg`, whose sixteen `Material0..15` blocks (`REG-MAT-042`) carry `Path` values that are **`heroes` for 0–7 and 14 and `heroes_l` for 8–13 and 15**, byte-identical on both roots. `+0x19c` caches the last name and `+0x1ac` the last material index, and the routine returns before releasing anything when neither changed (`L04246`). Corpus, both roots: `graphics.res` ships **64** `units/heroes*` nodes over exactly two directories and sixteen body names; the cross product leaves **8 of 68** combinations without a complete sheet pair, and they are exactly `bowman` (no sheet anywhere, an arm sharing `archer`'s id) and `mage`/`mage_st` under `heroes_l`, the directory a mage can never take. No shipped body directory lacks an arm; the two roots' node sets are identical

**Confidence.** High (the path segments, the three-way and the shift are named instructions, one branch target fixed by its own displacement; `material.reg`'s content is read with the published framing on both roots; the cross product is an exact set comparison whose two gaps are each explained by an instruction)

### HERO-APPEAR-044

**It changes while the game runs: the appearance is recomputed on the ordinary per-actor state message, not only at creation, and the server picks the carrying opcode on the same hero range.** `EnumRefs callto:R0551` returns **10 hits, 5 owners, 0 orphan**. Six are inside `R0509`, and attributed against the dispatcher's own two tables (`ANIM-MSG-005`'s instrument, re-run) four fall in arm `L02530` — opcodes **`0x6c`, `0x6e`, `0x6f`, `0x70`**, the field-masked state sync that also carries health, mana, facing, position and the corpse stage — one in arm `L04247` (**`0x9c`**) and one in arm `L04248` (**`0x76`**). Those last two are the arms that rebuild the slot array: `0x9c` loops twelve slots (`L04249 CMP …,0xc`), releases each old entry, allocates `0x24` bytes per non-zero `u16` at `msg+0xc+2i` and stores it at `slot+0x6` (`L04250`), sets `+0x18c` bit 3 and calls the recompute. The four remaining owners are character-screen routines — `R0592`, `R0339`, `R0240` and `R0591`, the last being the routine `HERO-CLASS-013` names as the setter of the chargen bits. On the producing side `R0669` chooses between the two opcodes with the **same** range test, the compare with 0x21 and below exit (`L04251`) and the compare with 0x40 and below exit (`L04252`) over `R0880`'s result: `0x76` when the typeID is in `[0x21,0x40)` or when the receiving player owns the actor (`L04253`), `0x9c` otherwise. It is called from the actor serializer `R0059` (`L03240`), recursively over participants (`L04254`), and twice from `R0262`

**Confidence.** High for the call enumeration, the opcode attribution and both range tests (the attribution uses static table decoding with no disassembler in the path, and the enumeration states its instrument and 0-orphan count) / ~~**Unknown** what `R0262` is: it was located as the non-broadcast trigger and not read, so *which player action* schedules the send is not established here~~ — *discharged twice. [EXP-0114] read it: it is `TRIG-ACT-004`'s 34-arm instant dispatcher, so **no player action schedules a re-send — a script action does**. [EXP-0119] then bounded it from the corpus (`HERO-FIGURE-064`): the two arms are opcodes **14** and **15**, they are the only arms that reach `R0669`, and **neither is authored on either root** — so on shipped content the equipment message is only ever produced by the actor serializer*

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

### HERO-APPEAR-045

**Of `HERO-CLASS-013`'s two axes only one reaches the drawing: the sex bit is put on the drawable and neither routine that turns a drawable into pixels reads it.** `R0590` writes `+0x18c` bit 2 from `typeID - 0x21` bit 0 (`L04255`/`L04256`). `R0551` reads `+0x18c` at `L03171`, `L04257`, `L04258` and `L04239` and tests **only bits 0 and 1**; `R0553` reads `+0xe0`, `+0x6c`, `+0x20` and `+0x74` and does not read `+0x18c` at all, the one `+0x18c` test in the draw path being `REG-UNITS-061`'s bit `0x80` in `CUnit::vt+0x38`. Both routines were read end to end. So the body name, the directory, the sheet pair and the drawn class id are all **independent of the character's sex**, and the four archetypes reduce to two for drawing purposes. Which of `R0841`'s two values is male is not established and is not needed

**Confidence.** High for the scoped statement — an exhaustive read of the two named routines, each in full, rather than an absence in a sweep. **The unscoped form is deliberately not claimed:** `disp:18c` returns 232 hits over 81 owners across several classes and cannot discriminate, so whether bit 2 is read anywhere else in the image is open

### HERO-APPEAR-046

**The name-to-class mapping is confirmed by a quantity neither side of it was fitted to: every hero body sheet holds exactly the frame count its assigned class record predicts, and the two that fall short fall short by exactly the blocks a hero can never reach.** For each of the sixteen shipped `units/heroes*/<name>/sprites.256`, the frame count walked by the verified `.256` reader is compared against `SPR256-UNIT-024`'s block arithmetic applied to the `units.reg` record `HERO-APPEAR-042`'s chain assigns that name — a number computed in EXP-0039 from the class's own `*Phases` scalars, years of experiments before this mapping existed. **Fourteen of sixteen are exact**: `unarmed` 129, `swordsman`/`swordsman2h`/`axeman`/`axeman_`/`axeman2h`/`clubman`/`clubman_`/`unarmed_`… 152, `pikeman`/`pikeman_` 136, `archer`/`xbowman` 168, `mage` 144, `mage_st` 216. The two exceptions are `unarmed_` (id 2) and `swordsman_` (id 4), each **56 short of its predicted 208** — and `8 × DyingPhases(4) + 8 × BonePhases(3) = 56` on both, `Flip = 0` giving eight stored directions (`REG-UNITS-051`). Those two ids are exactly the classes `REG-UNITS-050` makes the *corpse* sheets for the whole human family, and a hero never dies in either body: `R0551` forces the name to `"unarmed"` while the action code is 6, or to `"mage_st"` for a mage (`L04231`, `L04232`). So the shipped art carries the dying and bone blocks in precisely the two bodies a dying hero is forced into and omits them from precisely the two it is forced out of. This is the strongest single check in the experiment because **neither number was chosen to fit the other**: the mapping comes from seventeen `MOV` immediates in `rom.exe`, the prediction from a registry's scalars, and the measurement from an archive's bytes

**Confidence.** High (three independent measurements — an image's instruction immediates, a registry's `*Phases` fields through already-published block arithmetic, and a walked sprite payload — agreeing on 14 of 16 with both residuals equal to an independently derived constant; the alternative that the agreement is coincidental is excluded by the residual being *exactly* `56` on both and by the two exceptions being the two classes an unrelated claim already singles out) / **Medium** for the causal gloss that the art was *authored* to the dying rule rather than the rule written to the art — the arithmetic is symmetric and this experiment cannot order them

### HERO-APPEAR-047

**Only a humanoid actor ever ships visible equipment, the sender fans out one message per player, and the wire slot is the equipment slot minus one.** `R0669` returns at `L04259` without sending anything unless `actor->vt+0x30()` is true at `L04260` — `ITEM-EQUIP-006`'s humanoid predicate, `R0182` (returns 0) on the base actor class and `R0183` (returns 1) on both human classes. With no named recipient (`arg2 == 0`) it walks the player list at `[L00380]` and **calls itself** once per player (`L04254`). Both of its arms then visit the same fields in the same order: `actor+0x74`, `actor+0x78`, and `actor+0x198+4i` for a loop whose induction variable runs **3..12** (`L04261` sets 3, `L04262 CMP …,0xc / JG`; the `0x76` arm repeats it at `L04263`/`L04264`). The `0x9c` arm writes them to `msg+0x0c`, `msg+0x0e` and `msg+0xa+2i` (`L04265`, `L04266`, `L04267`), so the twelve wire slots `k = 0..11` sit at `msg+0xc+2k` and carry equipment slot `k+1` in the numbering the take-off arm of command `0x22` uses — `slot == 1` is `actor+0x74`, `slot == 2` is `actor+0x78`, `3 <= slot <= 12` is `[actor + slot*4 + 0x198]`. An empty slot is sent as `0` rather than omitted (`L04268`, `L04269`, `L04270`)

**Confidence.** High (the gate, the two loop bounds, every store and every source displacement are named instructions in a routine read end to end; `EnumRefs callto:R0669` = 4 hits / 3 owners / 0 orphan)

### HERO-APPEAR-048

**The two equipment opcodes do not carry the same thing: `0x9c` carries twelve bare `u16`, `0x76` carries twelve serialised item records.** `HERO-APPEAR-044` describes the `0x9c` shape; the `0x76` arm was read here and differs. It writes `msg+0x9 = 0x76`, `msg+0xc = 1`, and then calls the item record writer `R0883` once per slot (`L04271`, `L04272`, `L04273`); an **empty** slot is not omitted but filled by constructing a throwaway `Item` on the stack (`R0884`), serialising it and destroying it (`L04274`/`L04275`/`L04276`). The record is `7 + len` bytes: `rec+0` is `R0885(item)`, nine instructions returning `word[item+0x40]` — the same value the `0x9c` arm sends; `rec+2` is `item+0x42`, the stack count; `rec+4` bit 7 is `item+0x14 != 0` and bit 6 is `item+0x8 != 0`; `rec+6` is a length and `rec+7..` a blob. The client arm at `L04248` starts at `msg+0x13` (offset 0x13 added at `L04277`), loops twelve (`L04278`), and maps the record onto the slot object: `rec+0` to `slot+0x6` (`L04279`), `rec+2` to `slot+0x10`, `rec+4`/`rec+5`/`rec+6` to `slot+0x8`/`+0x9`/`+0xa`, and `malloc(len)` + `memcpy` of `rec+7` into `slot+0xc` (`L04280`, `L04281`), advancing by `7 + len` (`L04282`). A `rec+0` of zero means the slot is empty (`L04283`). **A consumer that decodes `0x76` as twelve `u16` at `msg+0xc` decodes garbage**

**Confidence.** High (both arms read end to end at instruction level, producer and consumer, with every field's source and destination a named instruction)

### HERO-APPEAR-049

**The visible-equipment `u16` has four fields and every bit of it is consumed.** `R0886` reads `word[slot+0x6]` at `L04284` and formats it two ways. When `(v & 0x0f00) == 0x0e00` (`L04285`/`L04286`) it uses `"%02d%02d%03d"` (`L04287`) on `v>>12`, `(v>>8)&0xf` and `v & 0xff`; otherwise `"%02d%02d%1d%02d"` (`L04288`) on `v>>12`, `(v>>8)&0xf`, `(v>>5)&7` and `v & 0x1f` (`L04289`…`L04290`). Both forms produce exactly seven digits. Calling the fields **A** = bits 15..12, **B** = 11..8, **C** = 7..5, **D** = 4..0: A is `HERO-APPEAR-043`'s `material.reg` index, read from slot 7 by `R0551` as `word[slot+6] >> 12`, and D is the same five bits that routine reads from slot 0 as `(byte[slot+6] & 0x1f) - 1`. So `HERO-APPEAR-042`'s nine consumed bits are D of one slot and A of another, and the other seven bits of each are consumed here. The value is assembled by `R0667`, twenty-one instructions: `((arg3 & 0xff) << 12) | ((arg1 & 0xff) << 8) | ((arg2 & 0xff) << 5) | (arg4 & 0xff)`

**Confidence.** High (the formatter and the builder were each read whole; the inversion of all 928 shipped leaf names through the formatter over the entire 65 536-value domain produced 928, with 0 unproduced and 0 ambiguous, so a layout off by one bit anywhere is excluded)

### HERO-APPEAR-050

**Field B is the equipment slot number, and the corpus discriminates that against every neighbouring offset.** The figure compositor `R0745` builds a `secondary` sheet only for drawable slots 3, 8 and 9 (`L04291`, `L04292`, `L04293`) and for slot 7 when `drawable+0x18c & 2` (`L04294`, `L04295`); drawable slot `k` is equipment slot `k+1` (`HERO-APPEAR-047`), so under `B = equipment slot` the shipped `secondary` sheets must occupy `B` in `{4, 8, 9, 10}` exactly. They do, on both roots. The probe prints the predicted set at five offsets, `-2..+2`, and only `+1` matches. The two sides were not fitted to each other: one is a chain of compares with an immediate in `rom.exe`, the other a directory listing in `graphics.res`. Over `primary` sheets B occupies `{1, 2, 4, 5, 6, 7, 8, 9, 10, 12}` — **ten** of the twelve slots carry shipped content and slots 3 and 11 carry none. B is written from the item's own kind: the literal `1` in the `Weapon` builder `R0887` (which also stores it at `item+0x50`), `2` in `R0888`, `1` in `R0889`, `byte[item+0x50]` in `R0890` and the caller's argument in the base `Item` builder `R0891`

**Confidence.** High (a discriminating corpus test against an instruction-level rule, reproduced on both roots, where four of the five candidate offsets are excluded) / **Unknown** what distinguishes the two builders that both push the literal 1

### HERO-APPEAR-051

**All twelve visible-equipment slots are read — by a routine `callto:` cannot see — and each occupied one contributes a per-item sheet under one of four figure directories.** `R0745` loops an index `i = 0..11` over `drawable+0x15c+4*i` (`L03443`, `L03444`), skipping an empty slot (`L03445`), and for each occupied one composes `graphics\equipment\` (`L04296`) + a figure directory + `primary\` (`L04297`) + `R0886(slot)` + `.256`, allocates `0x24` bytes and hands the path to the `.256` constructor `R0753` (`L04298`, `L04299`, `L04300`). The figure is one of four literals behind the indirect jump through the 4-byte table at `L04301` on `(drawable+0x18c & 6)` (`L04302`…`L04303`): `mfighter\`, `mmage\`, `ffighter\`, `fmage\` — **the mage bit and the sex bit together**. A `secondary\` sheet (`L04304`) is built only at index 3, 8, 9 and at 7 for a mage. After the loop it composes `"%s%d.256"` (`L04305`) from the figure directory and `drawable+0x24`, the face byte, and for a drawn class in `[0x11, 0x15]` (`L04306`/`L04307`) it loads `graphics\infowindow\horse.bmp`. `L04308 JL` carries `rel32 = 0xfffffd7d` from `L04309`, fixing the loop body at exactly `L04310..L04309`

**Confidence.** High for the routine (read at instruction level, its loop bound fixed by its own `rel32`). The caller enumeration needed a **second instrument**: `EnumRefs callto:R0745` returns 2 hits / **0 distinct owners**, both `RDATA-SLOT` (`L03438`, `L03439`) — the routine is virtual slot `+0x80` of two vtables and `callto:` is structurally blind to an indirect call. A regex over indirect calls through offset +0x80 returns 55 hits / 41 owners / 0 orphan; only four were identified

### HERO-APPEAR-052

**The ordered list slot 0 indexes is a shipped text file — `main\text\heropicture.txt`, 25 lines — and it is why one arm of the name chain is unreachable.** `HERO-APPEAR-042` left the order Unknown because the object at `L04227` is BSS-backed and built at run time. It is built **from a file**: `R0326` pushes the string `L04311` (`L04312`, `"main\text\heropicture.txt"`), loads the receiver `L04227` (`L04313`) and calls `R0661` (`L03189`) — a `__thiscall` with one stack argument, in the middle of three consecutive triples of the same shape loading `main.txt` into `L04314`, this file into `L04227`, and `stats.txt` into `L04315`. The payload is 248 bytes with the same content on both roots, 25 non-blank lines, and `R0551` indexes it with `D - 1`: `0 unarmed`, `1..4 swordsman`, `5 swordsman2h`, `6..9 clubman`, `10 axeman`, `11 axeman2h`, `12..13 mage_st`, `14..16 pikeman`, `17 axeman`, `18 axeman2h`, `19..20 archer`, `21 xbowman`, `22 Sonic Beam`, `23 Flame Thrower`, `24 swordsman`. **`bowman` never occurs**, which is why `HERO-APPEAR-042`'s seventeenth arm is dead and why EXP-0113's cross product found a sheetless arm: nothing can produce the word. Two lines (`Sonic Beam`, `Flame Thrower`) name no shipped body directory, and the list being 25 long while D is five bits wide means a slot-0 item with `D > 25` indexes past its end

**Confidence.** High (the load is three named instructions whose pairing is fixed by the calling convention and repeated three times over in the same block; the file is a shipped payload read by this repo's own reader on both roots) / **Unknown** what the reader does with an index past the end

**Amended.** *(amended by EXP-0431 `ANIM-108`: the loader keeps blank lines as entries, so the list has **26** entries, entry 22 is blank, and `Sonic Beam`, `Flame Thrower` and the last `swordsman` are entries **23, 24 and 25**, not 22, 23 and 24; Weapons rows 24 and 25 reach their own names; the first index past the file is D = 27. The 248-byte payload and the 25 non-blank lines stand.)*

### HERO-APPEAR-053

**Nothing is composited over the world sprite: a held weapon is visible because the whole body sheet changes.** The `graphics\equipment` sheets `HERO-APPEAR-051` loads are, walked by the verified `.256` reader on both roots, **928 sheets of exactly one frame each, every frame 160x240** (780 of 784 `primary` and 144 of 144 `secondary` parse whole; the four that do not yield 0 frames). The sixteen hero body sheets under `units/heroes*` are 129, 136, 144, 152, 168 or 216 frames of 24x40 to 40x48 — one frame per direction and phase, as `SPR256-UNIT-024`'s block arithmetic requires. A world-space overlay would have to carry the body's frame count at the body's scale; none of the 928 does. So the per-item sheets are the **info window's** figure — of the compositor's callers, `R0892` and `R0389` carry the literals `graphics\infowindow\%s.bmp` and `allods%d.$$$` — and what makes a weapon visible in the world is the body name `HERO-APPEAR-052`'s list yields: `swordsman`, `axeman`, `clubman`, `pikeman`, `archer`, `xbowman` and the two-handed variants are weapon words and they are the whole figure. **A character holds a visible weapon exactly when slot 0 is occupied and its D names a body other than `unarmed`**; with slot 0 empty the index is 0, which is `unarmed`

**Confidence.** High for the world half — an exhaustive frame-count measurement over both trees with the same verified reader, and a separation of 129..216 frames against 1 that no reading was fitted to / **Medium** for "the compositor is the info window": the caller set is a regex over one indirect-call form with four of 41 owners identified by their string operands

### HERO-APPEAR-054

**The client's slot array is twelve wide, its entries are `0x24`-byte objects, and nothing outside the two message arms edits it.** The constructor `R0593` clears twelve dwords at `drawable+0x15c` (the count 0xc at `L03455`, then a repeated dword store starting at `drawable+0x15c`) and nulls `+0x194`/`+0x198`; the destructor `R0893` releases twelve through `vt+0x04` (the count 0xc at `L04316`); both stamp the same vptr `L02468`, which fixes the owning class. The entry's constructor is `R0894`, sixteen instructions: vptr `L04317`, `+0x4` from its argument, `+0x10 = 1`, `+0x1c = +0x20 = -1`, the rest zero; `+0x6` is the appearance `u16`, `+0xc` a heap blob of `+0xa` bytes. Sweeping all twelve displacements and keeping the hits whose owner lies in the class's own method extent `L04318..L04319`, plus `R0509`: the **writers** are the four message stores (`L04320`, `L04321`, `L04322`, `L04323`) and the constructor and destructor; the **readers** are `R0551` (slots 0, 1, 7), `R0745` (all twelve, indexed), `R0577` and `R0877` (slot 0 only), and `R0595`'s copy path. There is no client-local edit: an equipment change reaches the drawable only by a re-send

**Confidence.** High for the array width, the entry layout and the classified hit list (each is a named instruction and the extent is fixed by the vptr the constructor and destructor both store) / **Medium** for "nothing outside the two arms edits it": a displacement sweep cannot see a wholesale `REP MOVSD` of the containing object, and the twelve raw counts (86/77/74/70/47/48/36/33/45/39/45/90 hits) are shared with unrelated object families and with stack frames, so only the extent-filtered sub-list was read

**Amended.** `ITEM-281`: the network character file reader `R0592` also edits the array. It
deletes each slot object, reads the twelve dwords into `drawable+0x15c` (`L19200..L19201`)
and replaces each nonzero one with an object from the second constructor `R1026` and the
entry reader `L19202` (`L19203..L19204`).

### HERO-APPEAR-055

**Slot 0's presence and the sex bit together select one of eight 48-byte blocks.** `R0577`, whole function, computes `((drawable+0x18c) & 4) != 0` (`L04324`…`L04325`), scales it by 48 (times 3, then shifted left by 4) and adds one of four bases: `L02750` when `+0x18c & 2` (mage), else `L02746` when `+0x18c & 1` (hero-shaped), else `L02748` when `drawable+0x15c` is non-null (`L04326`), else `L02752`. Its callers are six routines in the same class, `R0575` (three times), `R0578`, `R0579`, `R0580`, `R0581`, `R0582` — 8 hits / 6 owners / 0 orphan. This **bounds the natural reading of `HERO-APPEAR-045`**, which is correct as scoped: the sex bit is unread by the sheet builder and the frame selector, but two further routines read it — this one, and `R0745`'s figure-directory jump table (`HERO-APPEAR-051`)

**Confidence.** High for the selector (the routine is nine effective instructions, read whole, and its caller enumeration states its instrument and 0-orphan count) / **Unknown** what the four 96-byte regions hold — they were not read

### HERO-APPEAR-056

**`spritesb.256` is drawn in the world, by the frame selector, at the same frame index as `sprites.256`.** `HERO-APPEAR-043` established that `R0551` builds both sheets into `drawable+0x194` and `+0x198`; EXP-0113 did not trace the second one's consumer. `R0553` blits both, behind one gate, the bit-0 test of `drawable+0x18c` (`L04327`): `+0x194` through `vt+0x3c` at `L04328`, then `+0x198` through `vt+0x3c` at `L04329`, with the same frame index kept in a register. The second blit derives its own centre from the sheet's own width and height (`vt+0x20` at `L04330`, `vt+0x24` at `L04331`) and the `units.reg` class record's `+0x30`/`+0x38` (`L04332`, `L04333`), and takes two arguments the first does not: the constant `0x26` (`L04334`) and the global `[L04335]` (`L04336`). **⚠ The `0x26` clause is WRONG and is corrected by `HERO-FIGURE-062`: `0x26` is not an argument of the blit at all — it is the single argument of `R0615` at `L04337`, an effect-list lookup whose result at `L04338 JGE` decides whether the second blit runs.** `[L04335]` is the blit's fourth argument and is `TERR-SPR-066`'s shroud level, which does place the second sheet in the silhouette family

**Confidence.** High for the fact that it is blitted, the gate, the shared frame index and the `[L04335]` operand (all named instructions in one routine) / **the `0x26` operand is retracted** — an argument attributed to the wrong call, corrected by `HERO-FIGURE-062` from the raw bytes on both roots

**Amended.** The `0x26` operand is retracted; the rest stands.

### HERO-FIGURE-057

**The figure compositor renders the character TWICE, and the second rendering is not a picture.** `R0745` takes two surfaces (`[stack+0x8a0]`, `[stack+0x8a4]`), binds each with `vt+0x28` and runs a complete pass of layer calls into it: the first through `vt+0x18` with five zero arguments, the second through `vt+0x40` with `(0,0,0,n)`. The two are different blitters of the same layer class (vtable `L04339`, constructor `R0753`). `vt+0x18` = `R0794` (returning with 0x14 argument bytes popped) reaches `R0895`/`R0796` passing `this+0x1c + (arg4 << 9)`, a 512-byte palette row. `vt+0x40` = `R0896` (returning with 0x10 argument bytes popped; `L04340` loads the stack argument at offset 0x10, `L04341` pushes it) passes `n` as the **sixth** argument of `R0897` — and `R0897` walks the same `.256` run stream (`L04342`, the mask 0xc03f) but for an opaque run copies **nothing**: `L04343` loads the constant byte argument (incoming argument slot `0x1c`) and `L04344` stores it to the destination pixel, one constant byte per pixel into `[L01168]` at stride `[L01511]`. So the second surface is a byte-per-pixel **stencil** and `n` is a value painted into it — not a z-order key and not a selector, because an ordering key or an index would have to be *read* somewhere and this one never is

**Confidence.** High (both methods and both blitters read end to end, to the store that consumes the argument rather than to the call that passes it; the live rival is killed by `L04344` rather than by inference)

### HERO-FIGURE-058

**The byte the stencil paints is the EQUIPMENT SLOT NUMBER, so the second surface is a hit map.** Over all **28** indirect-call sites through slot offset +0x40 in `R0745` the value is the drawable array index **plus one**, the head layer taking **0**; `primary[i]` and `secondary[i]` paint the same `i+1`. Read from raw PE bytes on **both roots** by `tools/figurecomp -mode layers`, a scanner over a fixed instruction subset with **no disassembler in the path**, which takes the two arrays' displacements from the routine's own zero-init stores (`L03448` primary, `L04345` secondary: stores of zero into the two arrays at frame offsets +0x28 and +0x5c) rather than assuming them, and prints an `UNRESOLVED` row rather than dropping a hit it cannot classify — **28 sites, 0 unresolved**. This is an **independent confirmation of `HERO-APPEAR-050`**: that row derived wire slot `k` = equipment slot `k+1` from the secondary-sheet rule against shipped sheet names, and this derives the same `+1` from a chain of compares with an immediate and thirteen pushed byte immediates in a routine that round did not read

**Confidence.** High (a second instrument, with its blind spot named and its unresolved count printed beside the table; a one-slot error would break the identity at 27 of the 28 sites, not at one)

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the scan of all 28 sites with 0 unresolved.

### HERO-FIGURE-059

**The draw order is program order, it differs between a mage and everything else, and the difference is three separate things.** The split is the bit-1 test of `drawable+0x18c` at `L04346`, the non-mage half at `L04347` read from the zero branch's own `rel32`. Mage: `p7 head p11 p9 s9 p3 s3 p6 p4 p8 p0 p5 s7`. Non-mage: `p11 p10 p6 p3 p4 p8 p9 p0 p7 s3 p5 s8 s9`, then `p1` **or** `p0` (`HERO-FIGURE-060`). Three asymmetries, each a presence or absence in `evidence/layer-table.txt`: **(a)** drawable index **2** (equipment slot 3) is drawn by **neither** half, and `HERO-APPEAR-050`'s corpus ships no primary sheet for it — dead in both directions; **(b)** index **10** (slot 11) is drawn only in the non-mage half and ships no sheet — a live call with no content; **(c)** index **8** (slot 9) is **tagged but never colour-blitted in the mage half**, so on a mage figure whatever occupies that slot is clickable and invisible. (c) cannot be seen in the tag pass alone, which is why both passes are printed

**Confidence.** High for the order and for all three (both passes reproduced from raw bytes; the mage colour pass carries 12 objects against the tag pass's 13 and the one it lacks is `primary[8]`)

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the two passes of the routine, read from raw bytes.

### HERO-FIGURE-060

**Which of the two held layers is painted last is decided by a six-name predicate on the body the weapon selects.** `L04348` passes visible-equipment slot 0 to `R0898`, which takes `byte[slot + 6] & 0x1f` — field D (`HERO-APPEAR-049`) — less one, indexes the shipped `heropicture` list through `R0668`, and compares the name against six literals, returning 1 on any match: `bowman` (`L04349`), `archer` (`L04350`), `xbowman` (`L04351`), `axeman2h` (`L04352`), `swordsman2h` (`L04353`), `mage_st` (`L04354`). The non-mage tail then paints **drawable index 0 last** when the predicate is 1 (the argument 1 pushed at `L04355`) and **index 1 last** when it is 0 (the argument 2 pushed at `L04356`). Those six are every two-handed and ranged body in `HERO-APPEAR-042`'s seventeen-arm chain except `mage`, which this code is never reached with. `bowman` is a **second** dead reference to a word `HERO-APPEAR-052`'s shipped list never yields — the chain's dead arm and this one are dead for the same reason, in two different routines. **`EXP-0115` graded index 1 = *shield* Medium on an argument; this is the instruction that argument wanted**

**Confidence.** High for the predicate, its six literals and the swap (one routine read end to end, both `PUSH`es verified against raw bytes) / **Medium** for the words *weapon* and *shield*, which the swap makes mechanically certain and lexically no more certain than `EXP-0115` left them

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the routine read end to end.

### HERO-FIGURE-061

**The eight 48-byte blocks `HERO-APPEAR-055` selects between are VOICE BANKS, not geometry — and visible-equipment slot 0 is one of the four selectors.** `R0585`, a C++ static initializer, fills them in a two-iteration loop whose prefix char is `0x6d` less 7 times the loop counter (`L04360` loads 0x6d, `L04361` loads 7) — `'m'` then `'f'` — concatenated with four literals, each followed by the bank constructor `R0583`: `"f_hero"` → `L02746`, `"f_merc"` → `L02748`, `"_mage"` → `L02750`, `"_peasant"` → `L02752`; the bound (the compare with `L02755` at `L04362`) from `L02750` at step `0x30` fixes it at exactly two iterations. `R0583` fills each block from `sfx\%s\select%d.wav`, `sfx\%s\command%d.wav` and `sfx\<name>\` + `retreat` / `defend` / `idle` / `easy` / `hard` / `die` `.wav`. **Corpus, both roots: 80 of 80 (bank, leaf) pairs present, 0 absent**, and those eight are exactly the human directories in `sfx.res` — the rest are `monsters/*`, `town/*`, `units/*`, `magic`, `ambient`, `chrgen`. The blocks are not file-backed content: the image holds their addresses, the run time their values. Consumers: `callto:R0577` = **8 hits / 6 owners / 0 orphan** — `R0575` (a `0x5dc`-ms-throttled emitter), `R0578`, `R0579`, `R0580`, `R0581`, `R0582` — and the compositor is not among them

**Confidence.** High (the initializer and the selector are read end to end, every literal and immediate is verified against raw bytes, and the corpus half is an exact set comparison between two artifacts never fitted to each other — a one-character error in the prefix would have missed all eight)

**Amended.** *(amended by EXP-0405: the corpus below counts ten leaves per bank, with `command1` and `command2` only. The constructor's `command%d` loop runs three times (`L04357`..`L04358`, the bound 3 compared at `L04359`), so each bank has eleven leaves, `command3` at `+0x14` among them, and all 88 are present on both roots (`ANIM-094`). The initializer, the bank names, the selector and the consumer census stand.)*

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the two routines read end to end and the exact set comparison with the archive.

### HERO-FIGURE-062

**The second world blit is GATED, and `0x26` is the gate's key rather than the blit's argument — correcting `HERO-APPEAR-056`.** the push of 0x26 at `L04334` is followed by no further push before the call to `R0615` at `L04337`, so it is that routine's single argument. `R0615` is six instructions of linear search over `[this + 0x128]`, count `[this + 0x12c]`, matching `dword >> 16` (the shift right by 16 at `L04363`) and returning the index or **−1** (`L04364`, setting the return value to all ones); the caller's greater-or-equal branch to `L04365` at `L04338` **skips the second blit when the key is found**, and a second gate at `L04366` (the global `[L04367]` tested for zero) follows. The blit's own six arguments are, last-push-first, `dstX`, `dstY`, frame, `[L04335]`, sun shear, mirror flag — exactly `TERR-SPR-038`'s push list, so the fourth is `TERR-SPR-066`'s **shroud level** and `spritesb.256` belongs to the silhouette family, as `TERR-STRUCT-103` already reports of the structure `b`-overlay through the same global. The first blit passes `[L04368]` on its ordinary arm and `[L04335]` on its alternate one This claim corrects `HERO-APPEAR-056`.

**Confidence.** High (every push and both gates transcribed from raw bytes, and `R0615` read whole) / **Unknown** what the keys `0x26` and `0x30` name — the list at `+0x128` was read as a structure and its id space was not cross-walked

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the transcribed pushes and gates and `R0615` read whole.

### HERO-FIGURE-063

**The shipped name list is indexed with no bound in either direction, by both of its readers.** `R0668` loads the base offset at `+0xc`, adds `i`, indexes the table at `[L04369]` in 4-byte entries and returns popping 4 argument bytes — six instructions, **no test**. Both callers pass `(byte[slot + 6] & 0x1f) − 1`: `R0551` (`HERO-APPEAR-042`) and `R0898` (`HERO-FIGURE-060`). `HERO-APPEAR-052` already notes that the list is 25 long while field D is five bits wide, so `D ≥ 26` reads past the end; the other end is new — `R0898` runs only when slot 0 is **occupied** (`L04370`, a compare with zero and a zero branch), so an occupied slot whose `D` is **0** indexes at **−1**, one dword before the first entry. A consumer must clamp; the engine does not

**Confidence.** High for the accessor and both call sites (each a named instruction, verified against raw bytes) / **Unknown** whether a shipped definition row index of 0 or ≥ 26 occurs — that is `item+0x0c`'s `Data.bin` source, which this round does not open

**Amended.** *(amended by EXP-0431 `ANIM-108`: the list is 26 entries long, so the first past-the-end index is D = 27, not 26; the bound-free accessor and the index -1 case stand.)*

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the accessor and the two call sites as named instructions.

### HERO-FIGURE-064

**Two of the thirty-four trigger arms are the only path to the equipment send outside the actor serializer, and NEITHER IS AUTHORED on either root.** The table at `L00566` was read out of the PE as data by `tools/figurecomp -mode trigger`, each arm scanned only to its own terminating jump to `L00892`: **arm 13 (opcode 14) → `L04371`** and **arm 14 (opcode 15) → `L04372`**, calling `R0669` at `L04373` and `L04374`; no other arm reaches it. `callto:R0669` = **4 hits / 3 owners / 0 orphan** — those two, the actor serializer `R0059` (`L03240`), and the sender's own per-player recursion (`L04254`). The two arms are semantically identical and differ only in instruction scheduling; both pass `(actor, actor+0x14)`, the owning participant, so a script send is aimed at the owner. **Corpus, both roots** (`tools/almrt -mode vocab`, EXP-0080's instrument, re-run per root): EN **797** action nodes over 38 maps, RU **792** over 34, **27** distinct opcodes each and the same 27 — **14 and 15 in neither**. So on shipped content the equipment message is only ever produced by the actor serializer. This discharges `HERO-APPEAR-044`'s Unknown from the corpus side, as `EXP-0114` discharged it from the image side

**Confidence.** High for the table, the two arms and the caller enumeration (the table is data read through the PE section table, each arm is bounded by its own terminator, and the read reproduces `TRIG-ACT-004`'s dead arm 9 and `TRIG-DIPLO-019`'s arm 10 without having been built from them) / **Medium** for the negative, a corpus histogram over the `.alm` maps: `TRIG-INI-012` establishes that mission `.ini` overlays do not ship, but a save file's own trigger state was not examined

### HERO-DWELL-065

**The dying countdown is a floor on the dwell, not the whole of it: the teardown fires on the first tick at which health is at or below −10, which may be the tick the countdown expires or any tick after it.** `actor+0x6c` is decremented **only while positive** — `L04375` loads the signed byte at `+0x6c`, `L04376` tests it and `L04101` jumps to `L04102` when it is not positive — and nothing else writes it while the actor is dying. `EnumRefs disp:6c` + `imm:6c` over the whole image, restricted to the simulation module, returns **eight byte-wide stores** and all eight are inside `R0037`: two in the death arm (`L04377`, loading `vt+0x6c() − 1`; `L04378`, the decrement) and six in the attack arms (`L04379`, `L04380`, `L04381`, `L04382`, `L04383`, `L04384`), which a dying actor never reaches because `L04385 JG` on `health > 0` fails forever. The only other byte-wide hit is a **read**, `L04386` in the deserializer; every remaining `+0x6c` hit in the module is `dword`-wide and belongs to a different object. So once the byte reaches 0 it stays 0 and `L04102`…`L04103` — the `movementType` arm and the `<= −10` test — **re-runs on every invocation of the tick, indefinitely**. The guard itself is `L04387` loads the signed 16-bit health at `+0x94`, `L01925` compares it with −0xa (an `imm8` sign-extended) and `L04103` branches when greater (rel8 `0x17`), whose target `L04388` is fixed **by the branch displacement itself**, so the 0x17 bytes it skips are checked by the encoding rather than by a second decode; both arms jump to the same address, so the guard's entire effect is the `actor+0x54 = 0x10` and `CALL R0208` between them. The dwell is `dyingTime − 1` invocations **and then a standing condition**, and on a body felled at −1…−9 that nothing strikes again it never ends: cells, reserved next cell and id are held for the rest of the mission at corpse stage 1. Amends `HERO-DEATH-026`. *(amended by EXP-0122: **the standing condition does end by itself, and the value it never ends at is 0 rather than −1…−9.** The complete writer set this row establishes is of `+0x6c`; the guard tests `+0x94`, and nothing enumerated here bears on what moves health afterwards — a complete enumeration of the wrong field. `vt+0x14`'s dying arm at `L04389` removes one point every fourth full tick while health is **strictly** negative, and it reaches the actor because a body that has not been torn down is still on the live list phase 12 walks (`HERO-DECAY-069`). So a ground unit felled at −1…−9 is carried to −10 in at most **36 full ticks ≈ 36 s** and torn down then. The rest-of-the-mission case is real and is `health == 0` exactly (`HERO-ZERO-070`).)*

**Confidence.** High (the countdown's complete writer set at the field's own width, plus the branch's own `rel8`, every cited byte re-read from the raw file) / the completeness clause is bounded in one direction only (`docs/INSTRUMENT.md` rule 8): a `REP MOVSD` of the containing structure, or a store through a pointer the sweep cannot attribute, would not appear

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the writer sweep at the field's width and the branch's own displacement.

### HERO-FINISH-066

**A corpse can still be struck, and −10 is where the image stops treating a body as a thing being fought — three sites say so, and the death arm's guard is the third.** The only aliveness test in the strike `R0246` is on `[frame+ 0x8]`, the **attacker** (`L04390` loads the signed 16-bit health, `L04391` tests it, `L04392` continues when positive, else it jumps to `L04393`) — the same operand whose reach (the byte load of `+0x12c` at `L00735`) is read (`HERO-REACH-025`). The **target**'s health is read once, at `L04394`, and only into the flag `wasAlreadyDead` (`L04395` sets the flag when health is not positive, `L04396` stores it); the subtraction that follows is **unconditional** — `L04162` loads the 16-bit health at `+0x94`, `L04163` subtracts the 16-bit damage local and `L04164` stores it back. The tick's attack arm adds no test of its own: `R0037` touches `+0x94` three times and all three are on the actor itself (`L04397`, `L04398`, `L04387`). The other two `-0xa` compares are in the strike and each suppresses something once the body is past the line: the damage numeral (the call to `R0561` at `L02654`; `L04399` compares health with −0xa and exits on less-or-equal, under `wasAlreadyDead`) and the experience/retaliation call the virtual call through slot offset 0x64 at `L04400` (`L04401` compares with −0xa and exits on less-or-equal). This is what dissolves `HERO-DEATH-026`'s apparent deadlock — health is **not** fixed between the killing blow and the teardown, so the guard was never a proposition about the killing blow

**Confidence.** High (three compares and the unconditional subtraction read at instruction level in one routine, and the tick's own health reads enumerated) / **Unknown** how often a body is in fact finished off: whether an attacker retains a dead actor as its `+0x5c` is decided in the order/AI layer, which this round did not read

### HERO-DYETICK-067

**`dyingTime` counts sub-ticks, not full ticks — the routine that decrements it is `vt+0x18` on three sibling vtables, and `vt+0x18` is what the server dispatches once per sub-tick.** A raw little-endian **dword scan of the whole image** for each routine address — the instrument `docs/INSTRUMENT.md` rule 7 asks for, because `callto:` cannot see a pointer table — puts `R0037` at exactly three `.rdata` sites, each carrying the same neighbour quadruple `L04402, R0654, R0037, R0256`. Two of the three place that pair at `+0x14`/`+0x18` of a 33-slot table outright; the third's run detection merged it with the table above it, so its base is `L03030 − 0x18 = L00001` and it is 33 slots as well. `R0654` at `vt+0x14` is fixed **independently** — `HERO-REGEN-021` identifies it, `SESS-TICK-006` reads the indirect call through offset 0x14 at `L04403` — so the entry four bytes above it is `vt+0x18`, and `vt+0x18` is what `R0427` calls at `L01868`, once per sub-tick (`SESS-TICK-004`/`006`). At the shipped default speed index 4 a sub-tick is `1000/16 = 62.5` ms, so the human default `dyingTime = 8` (`DAT-HUMANS-008`) loads `actor+0x6c = 7` and floors the dwell at **≈ 437 ms** — not the ≈ 7 s a full-tick reading gives. The same scan returns **0** occurrences of `R0208` and of `R0867` anywhere in the image as data, so no vtable, static-init table, jump table or callback array reaches either: `HERO-DEATH-026`'s *"its only caller"* (`callto:R0208`, 1 hit) and the decay machine's two callers (`callto:R0867`: `L04404` in the teardown, `L04405` in `R0860`) are complete sets rather than `callto:` artefacts

**Confidence.** High (the slot is pinned by an independently identified neighbour, and the scan is over the raw bytes of the whole image, with three hits)

**Amended.** EXP-0776: EN and RU `rom.exe` are one file, so a read on the second root is no second
witness. High rests on the raw dword scan of the image and the identified neighbour slot.

### HERO-REVIVE-068

**A body that has not been torn down is still a live actor with non-positive health, and the heal path is written to expect exactly that.** `R0671` captures `wasDead = health <= 0` **before** it adds (`L04406` sets the flag, then `L04407` adds the 16-bit argument and the `+0x96` cap follows), and on a crossing back to `health > 0` calls `R0672` (`L04408`, a branch on less-or-equal to `L04409`, then the call at `L03253`), which clears the corpse stage (the byte store of 0 to `+0x13c` at `L03255`), **doubles** the defence the death arm halved (the shift left by 1 at `L04410` against the death arm's arithmetic shift right by 1) and floors health at 1 (`L04411`, a greater-or-equal branch, and the 16-bit store to `+0x94` at `L04412`). The death arm's first-tick effects are therefore written as **reversible**, and the window in which they can be reversed is exactly `HERO-DWELL-065`'s standing condition. One address correction while this row is next to it: that shift sits at **`L04104`**, and the `L04092` `HERO-DEATH-026` cites is the subtraction of the sign word in the sign-extend/subtract/shift idiom this ledger's header names, one instruction earlier — the four-instruction sequence (signed 16-bit load, sign-extend, subtract, shift) from `L04413`, identical on both roots

**Confidence.** High (both halves read at instruction level, and the halve/double pair is one shift against another) / the *consumer* side — which spell or item reaches `R0671` with a dead target — is not enumerated here

### HERO-DECAY-069

**A corpse that has not been torn down is still on the live list, and the regeneration tick is what decays it: `vt+0x14` removes one health point every fourth full tick while health is strictly negative.** `R0654`'s entry test `L04414` loads the signed 16-bit health, `L04415` tests it and `L04052` jumps to `L04389` when it is not positive sends every **non-positive** health to an arm at `L04389`, whose own first branch (`L04416` test, `L04053` greater-or-equal jump to `L04417`) acts only on `health < 0`. The arm then filters on `[L00285]+0x00` — the **full**-tick counter (`SESS-CLOCK-005`), not the `+0x04` sub-tick counter the dwell is measured in — with the mask 0x3 at `L04418` and a non-zero exit at `L04419`, and does the subtraction of 1 at `L04042` and the 16-bit store to `+0x94` at `L04420`, notifying at `L03113`. It reaches the actor through the **live** list: phase 12 of the full tick (`L04421` mask 0xf, `L04422` compare with 0xc) calls `R0860(M)` at `L04423`, and that routine is **two loops over two different lists** — the first walks `M+4`, which `R0427` removes an actor from only after the teardown sets `actor+0x54 = 0x10`, calling `vt+0x14` at `L04403`; the second walks the dead list and calls the decay machine at `L04405`. They cannot overlap, because `R0654` returns at `L04424` whenever `actor+0x54 == 0x10`. So a ground unit felled to `−h` for `1 <= h <= 9` is carried to −10 in `(10 − h) × 4` full ticks — at most **36 full ticks ≈ 36 s** at the shipped default speed — at which point `HERO-DWELL-065`'s standing guard fires, and the dead-list ladder continues at one point per **two** full ticks. Two clocks and two rates on one field, and the corpse stage byte does not move in the first of them. Amends `HERO-DWELL-065`; promotes `HERO-REGEN-021`'s dying-arm parenthesis to the mechanism it is

**Confidence.** High (the arm is read whole at instruction level, both its branch displacements are `rel8` onto the same epilogue at `L04417` so the skipped blocks are fixed by the encoding (`docs/INSTRUMENT.md` rule 6), and phase 12's two loops are read with the list each is handed; 148/148 cited bytes re-read from the raw file on both roots)

**Amended.** By `HERO-283`: in an EN run the one point per fourth full tick held from the poke to -10 and not below; from -11 the run read one per two full ticks.

### HERO-ZERO-070

**Health exactly 0 is a fixed point of the entire tick: a ground unit reduced to it is a corpse that never decays, is never torn down and never returns its runtime id.** `L04052 JLE` admits `health <= 0` to the dying arm and `L04053 JGE` rejects `health >= 0` inside it, so **0 is the one value that enters and does nothing** — re-entered every fourth full tick, indefinitely. The sub-tick arm cannot move it either: the comparison with −0xa at `L01925` and the greater-than branch at `L04103` is false at 0, and the only health store in `R0037` is the 16-bit store of `0xfc18` to `+0x94` at `L04398` under the byte load of `+0x4a` at `L04425`, the compare with 1 at `L04426` and the less-or-equal exit at `L04427` — `movementType > 1` — which is why this is a **ground-unit** state and the four flying classes `ANIM-DEATH-007` names never reach it. The decay machine is unreachable, being called only from phase 12's dead-list loop (`HERO-DECAY-069`). And 0 is reachable: the strike's subtraction is unconditional with no floor (`HERO-HEALTH-032`), so a blow whose resolved total equals the target's remaining health lands exactly on it. **The enumeration behind the negative**, two instruments reduced independently: `EnumRefs disp:94` returns 419 hits / 191 distinct owners / 4 in orphan code, of which **36** are word-wide stores; and a raw-encoding scan of `.text` for every ModRM destination whose `disp32` overlaps the field — `go run ./tools/corpseclock -mode stores`, which never disassembles and so has no blind spot for code no pass reached — returns 147 stores, of which **the same 36** are word-wide, with nothing on either side. `disp:93` and `disp:95` are **0 hits**; `disp:92`'s 10 hits are all word-wide at `+0x92` and none reaches `+0x94`. The four orphan hits are named rather than counted: two `[stack+ 0x94]` stack accesses and two word-wide `CMP` **reads**. All **49** `LEA`s taking the field's address lie outside the actor module, so nothing there holds a pointer a displacement-free store could arrive through. Of the 36, six belong to the clock and thirty need a blow, a spell, an effect, a heal, a removal from the map, a constructor, a template, a load or a script action (`evidence/writer-attribution.md`). Closes the open clause `HERO-HEALTH-032` states about itself

**Confidence.** High (two instruments that fail differently, agreeing exactly, with every unnamed hit named) / **bounded twice, and neither bound is closed here**: a wholesale `REP MOVSD`/`memcpy` of the containing structure carries no displacement at all and neither instrument can see it; and what re-runs `R0843` for an effect whose duration word is `continuous` was not read, so an attached continuous `health` effect is outside this claim

### HERO-HP-071

**`HERO-HP-005`'s gate clause is a misreading, and the `Data.bin HealthMax` column does not survive creation at all on the `Humans` arm — it is neither the value nor a gate.** In `R0280` the store and the test are two instructions apart in one routine: `L04428` loads the signed 16-bit field at `+0x84`, `L03888` multiplies it, **`L04429` stores the 16-bit product at `+0x96`**, then `L04430` reloads the signed 16-bit `+0x96`, `L04431` tests it and `L03889` jumps to `L04432` on zero — both operands are the same field of the same `this` (`[frame-0x14]`), so the zero branch tests **`body × multiplier`**, and the streamed column was destroyed one instruction earlier. The **mana** arm nine instructions later is the shape the clause describes and is genuinely different: `L04433`, `L04434` and `L04435` (a signed 16-bit load of `+0x9c`, a test and a zero branch) read the streamed `ManaMax` column **before** the 16-bit store to `+0x9c` at `L04436` overwrites it, so the mana column *is* a gate and the health column is not — the clause reads one arm's shape onto the other. Nothing recovers the column afterwards: the clamp `L03902` computes `actor+0x94 = min(+0x94, +0x96)` while `+0x94` still holds it, and `L04437` overwrites that with `+0x96` before the constructor returns. **The corpus discriminates rather than agreeing**: over the 215 shipped `Humans` rows, **6 pairs** hold identical Body, ManaMax and all six skill columns while differing in the `HealthMax` column, and **0** of those pairs derive a different maximum; derived equals the column on **1** row of 215 (128 above, 86 below, both roots). Also corrected: `HERO-CLASS-013` calls `L04438`/`L04439` *"copied verbatim out of the `Data.bin` definition"* — those two addresses are the read and the write of the OR with 0x6 at `L04440`, a read-modify-write gated on the test at `L04441` and the less-or-equal exit at `L04442` over the streamed `ManaMax` column, and the streamer's 23-slot map has no `+0x4c` destination at all

**Confidence.** High (the store/reload pair is two instructions apart in one listing read end to end; the mana arm supplies the second model and the ordering of `TEST` and store discriminates between them; the corpus test is a positive same-inputs/different-column experiment with no split, not an absence)

### HERO-HP-072

**What a map-placed person's health maximum actually is, and that the derivation runs at creation — twice.** `R0656` calls it itself: the call to `R0899` at `L04443` and the virtual call through slot offset 0x50 at `L04444`, then `L04445`/`L04437` `actor+0x94 := actor+0x96`; the spawner calls it again at `L04446` after its stat overrides (`UNIT-PLACE-034`). So `ITEM-EQUIP-006`'s load-bucket call is not the only invocation, and `UNIT-DERIVE-003`'s *"reached only virtually"* is about the linkage, not the frequency — `EnumRefs callto:R0280` is 2 hits, both `.rdata` slots `L03967`/`L03968`, 0 owners, and slot `+0x50` of `L00002` **and** `L00003` is `R0280` while `L00001`'s is `R0836` (all 22 slots of all three tables resolve to functions on a repaired table). The number, in order: `body = min(bodyColumn, (s8)actor+0xd4 + 50)` (`L04447`…`L03987`, and the same three-instruction idiom for `+0x86`/`+0x88`/`+0x8a`); `mult = 2` iff `actor+0x4c & 4` is **clear** — the routine's first act is `L04448 CALL R0442` / `L04449 NEG` / `L04450 SBB` / `L04451 INC`, a logical NOT into `[frame-0xc]`, which `L03990 CMP`/`SETNZ`/`INC` then reads, so the doubling belongs to a row with **no** mana and `HERO-CLASS-013`'s `health × (fighter ? 2 : 1)` is right as written; the bit itself is set on this path by `L04439` exactly when the `ManaMax` column is positive and by nothing else — the base constructor's `L04452` writes 0 and `EnumRefs disp:4c` places no third writer on the path; `xp = Σ ftol((1.1^skill − 1) × 1000)` over the six skill columns (`R0899` at `L04453`…`L04454`, term `R0900`); `h = (word)(body × mult)`; and if `h ≠ 0`, `h = (word)ftol(h + log₁.₁(xp/5000 + 1) × mult)` then `h = (word)ftol(h × (1.1^body/100 + 1))`; finally `h += modifier+0x08` at `L04455`, reached from `L03969` **inside** the derive rather than once at the end of creation as on the units arm. The `0x40`-byte modifier block is `memset` to 0 by `R0844` and no placement-path instruction writes it (`imm:d4`/`disp:d4`: five family constructors, `R0901`, the two fold sites, two in the magic module), so at spawn the stat cap is a flat **50** and the health addend **0**. Constants read out of the PE at their cited addresses and censused whole-file: `5000` occurs **once** in 1 977 344 bytes, `1000` twice, `100` three times, and the `1.1` base is a `PUSH`-pair immediate occurring **zero** times as an f64. The `-1` default is also not `UNIT-CTOR-004`'s: a human runs a **second** defaults routine, `R0876` from `R0902`, which raises Mind and Spirit 20 → 30, healthMax and health 30 → **50** (`L04456`, `L04457`) and speed 10 → 16. Consequence for the shipped table: the sum of the 215 derived maxima is 31 828 against 20 809 of column (EN), the largest single ratio is **20.2×** (`M151_SuperAxemen`, 607 against 30), a caster loses the doubling instead of gaining it (`ManMage_Unarmed`, 10 against a column of 50), and EN and RU differ on exactly one row, `M120_BrigandChief` (654 against 604), because its skill columns differ

**Confidence.** High (the vtable slot, the whole body, the two call sites and the complete `[reg+0x96]` writer set are each read at instruction level; the constant census is over the file rather than a code sweep) / Medium (that `actor+0x4c` bit 2 *means* one archetype rather than the other — this row states the condition under which it is set, and the direction of the multiplier, without depending on the label)

### HERO-SKILLUP-073

**A skill level does move in play, it moves by exactly one, and the routine that moves it is `R0810` — `vt+0x5c` on both hero vtables (`L04458`, `L04459`).** The level is its own `u16` at `+0xa8 + 2i`, not a display of the experience: the raise is a 16-bit increment of the live word (`L04460` book arm, `L04461` weapon arm) with no loop, so **no single event can carry a slot up two levels**, and it fires only when `xp[slot] > S(skill[slot])` — a strict `SETG` at `L04462`/`L04463` against `R0900` of the **current** level. The slot must already be under 100 (`L04464`/`L04465` `CMP …,0x64 ; JGE` to `L04466`/`L04467`), and that test runs **before** the award, so a slot at 100 banks nothing either. Two consequences of shape rather than of any one instruction: the award is capped at one level's worth (`HERO-SKILLGATE-074`), and `R0899` sets `xp[i] = S(skill[i])` **exactly** at creation while the test is strict, so **the first award of one point or more into any slot always raises it**, once per slot per character. On a raise the routine re-snapshots the base copy `+0x116 + 2i` for `i = 1..5` and calls `vt+0x50`, the whole derive (`L04468`), so health, mana, sight, damage, to-hit, defence and the five protections move with it; on the book arm it also runs `R0903`, which hands every non-null spellbook entry to `R0904` and rewrites its cached power as `clamp(skill[Sphere] + Mind − 30, 0, 100)` (`L04469`, an address-style sum with the constant −0x1e), so `MAGIC-POWER-004`'s expression is a **cache maintained on a raise**, not a cast-time computation. Where nothing was raised the tail instead folds the modifier copy back, `skill[i] = min(base[i] + mod[i], 100)` for `i = 1..5` (`L04470`…`L04471`)

**Confidence.** High (the routine is read end to end, both arms and the shared tail; every cited address is byte-verified against the shipped file and the two arm entries are settled by the `rel32` displacements in the same bytes, `evidence/code-identity.txt`; the rival *recompute-from-experience* model is ruled out at the write and by the inverse having exactly one caller in the image, `callto:R0905` = 1 hit / 1 owner / 0 orphan)

### HERO-SKILLGATE-074

**Skill gain first requires `actor+0x0e` in `[0x21,0x3f]`; this admits player-character constructor mode, not every Human.** Mission 20's transferred Humans retain `0x17/0x0a` and fail this gate as well as the boundary culls (`PARTY-M20-031`). Once admitted, the amount is `ftol(amount × (mind/30 + 0.25))`. A live source then refuses same-owner and treaty-protected awards; an already-dead source bypasses both. One award is capped at the next-level delta, or one fifth in the multi-participant mode. The class bit and spell id select the skill slot: a spellbook mage uses the spell Sphere when positive; otherwise the active weapon skill must be positive. The three feeds remain kill, hit and cast, while the plain actor vtable's three stubs award nothing

**Confidence.** High for the gate order, slot selection and feeds; the narrowed population is directly witnessed by mission-20 save typeWords

**Amended.** Corrected. `MAGIC-473`: on the kill feed the slot is the Sphere of the Spells row whose id equals the victim's damage-kind byte `+0x48`, which is Fire for kinds 1..5. `HERO-209`: Mind is the signed word `+0x88`, 30.0 and 0.25 are binary64 constants, the scaled amount truncates toward zero, and no award body reads an earlier kill before the cap; the cap reads the current level.

### HERO-SKILLLOSS-075

**An admitted repair charges all six experience slots; this is not a campaign defeat/next-entry rule.** `R0825` zeroes `+0x130`, then for **`i = 0..5`** (`L04472 CMP …,0x6` — `Skill.General` included, unlike every other loop in the area) does `xp[i] = xp[i] × 9 / 10` (`L04473`: multiply by 9 then divide by 10, truncating), re-accumulates the total, and writes back `skill[i] = R0905(xp[i]) = ftol(log₁.₁(xp/1000 + 1))` (`L04474`/`L04475`) before rebuilding the base copy for `i = 1..5`. It has **one caller**: `R0823` at `L03849`, gated on the **zero-extended byte** `actor+0x13c != 0` (`L04476`/`L04477`) — the byte the dying tick `R0037` (`vt+0x18`, `HERO-DYETICK-067`) sets to 1 at `L04478` and which `R0672`, called from the loss's own tail, clears. The same arm then sets `health = healthMax` and `mana = manaMax` (`L04479`/`L04480`). So this helper's penalty and restore are one act, not an operation of the dying tick itself. **EXP-0274 refutes unqualified next-entry timing:** automatic reporter repair needs actual `server+0x0c != 0`, participant `+0x3f != 0`, latch at least 2 and primary HP below -53. The other call sites are session opcode `0x48` (no mode restriction inside its handler; an existing staged primary can be charged if delivered) and `0xbe` (the call requires a null primary, therefore creates without penalty). Campaign failure exit instead reaches teardown, restoring retained actors and clearing their stage without this XP leaf (`HERO-DEFEAT-136`). Its size is not a tenth of a level: because a raise leaves the level one ahead of the experience, a slot at level *n* holds `xp ∈ (S(n−1), S(n)]`, and re-deriving from nine tenths of that costs **1–2 levels below 26 and 2–3 from 26 up** — the boundary being algebraic and rounding-independent, `0.9 × S(n) < S(n−1)` exactly when `1.1ⁿ > 10`, i.e. from level 25 (`evidence/skill-ladder.txt`). *(partially retracted by EXP-0187: the concluding claim that General “can only fall” was false. This play-award worker cannot raise slot 0, but opcode `0x3d` can raise live General when supplied slot 0; the shipped school cannot supply it. The arithmetic and all-six-slot helper mutation stand; the generic timing was separately refuted by EXP-0274.)*

**Confidence.** High for arithmetic, corrected zero-extended gate and the three enumerated call sites, not universal next-entry timing; High for the algebraic threshold / **Medium** for the 1–3 band at its edges: the image evaluates `pow` and `log` through the CRT and the probe through Go's, and the truncation in `S` makes the boundary cases FP-dependent — the band's interior does not depend on that, its edges might

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

### HERO-SKILLBUY-076

**A level can also be bought, for gold, on one command — and this is the only shipped server operation that can raise `Skill.General`.** `R0838(slot)` restores `1..5` from their base copies, increments the selected level with no test against 100, sets `xp[slot] = S(new level) + 1`, updates `+0x130`, snapshots base slots `1..5` and derives. Server opcode 61 (`0x3d`) is single-participant only, accepts `0 ≤ slot ≤ 5`, checks the purse, charges and broadcasts the refresh. *(amended by EXP-0187: both price arms index `actor+0x116+2*slot`, but every base-maintenance loop starts at 1. Thus `ftol(1.1^base[slot] × 200)` is exact only for slots 1..5; slot 0 uses a serialized shadow word not maintained from live General. The purchase raises live General and its experience without refreshing its next price input. The first crossing of each fixed-width stage, ordered by numeric level/base input, is: per-slot XP signed-`i32` at new level 153 and `u32` wrap at 161; price signed-`i32` at maintained base 170 and `u32` wrap at 178; XP and price `FISTP qword` input range at 386 and 403; level signed-`i16` interpretation at `0x8000`; and `u16` storage wrap at `0xffff + 1`. The six-slot total can cross its dword boundaries earlier depending on the other five slots.)* The school Train widget is the sole direct opcode-61 producer, but its five-choice mapping yields only slots `1,2,4,3,5`. General is accepted by the server operation and unreachable through the shipped school UI

**Confidence.** High for the operation, opcode, bounds, price source, the eight fixed-stage boundary encodings and their order, and completed school chain; Unknown for downstream runtime consequences after any unexecuted transition, including the exact original conversion result beyond signed-qword range

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

### HERO-XP-077

**`actor+0x130` is `Σ xp[i]` over the six per-slot experiences, maintained incrementally, and it equals `Σ S(skill[i])` only at creation.** Replaces `HERO-XP-010`, whose headline and whose EXP-0069 repair are both retracted. `S(n) = R0900 = ftol((pow(1.1, n) − 1) × 1000)` (`L04481` pow, `L04482` FSUB `[L04115] = 1`, `L04483` FMUL `[L04484] = 1000`, `L04485` ftol) and `R0905` is its inverse. **Four routines write the pair and every one preserves `+0x130 == Σ xp[i]`**: `R0899` zeroes the total and sets `xp[i] = S(skill[i])` for `i = 0..5` (`L04486`, `L04487`), and it runs at creation and nowhere else — `callto:R0899` = 2 hits / 2 owners / 0 orphan, the chargen setter `R0837` and the placement builder `R0656`; the gain `R0810` and the purchase `R0838` add one amount to one slot **and** to the total; the loss `R0825` rebuilds both from the cut slots. So a hero's experience is a running counter of what six slots have been paid, and it stops being a function of the six *levels* the moment the first raise lands, because the raise moves the level and leaves the experience where it is (`HERO-SKILLUP-073`) — a slot at level *n* holds `xp ∈ (S(n−1), S(n)]`. Every consumer of `+0x130`, `HERO-HP-005`'s health term among them, reads the counter and not the level sum

**Confidence.** High (the four writers are read whole, the invariant is arithmetic on their own stores, and the three increments the retracted row denied are byte-verified against the shipped file — `evidence/code-identity.txt`, 114 cited instructions, 0 mismatches)

### HERO-DOLL-078

**The doll's face leaf is `graphics\equipment\<figure>\<face>.256`, and both halves of it are read off the drawable rather than out of any registry.** `R0745` — virtual `+0x80` of both drawable vtables `L02468` and `L02585` (`UNIT-FIGURE-032`) — loads `L04296` `"graphics\equipment\"` (the constant loaded at `L04488`), then `L04302` loads `+0x18c`, masks it with 0x6, compares with 0x6 and jumps to `L04489` when above, and `L04303` jumps through the 4-byte-entry table at `L04301`. The table at `L04301` reads `L13138 L04489 L13139 L04489 L13140 L04489 L13141`, and each live target loads one directory-string constant: **0 → `mfighter\` (`L04490`), 2 → `mmage\` (`L04491`), 4 → `ffighter\` (`L04492`), 6 → `fmage\` (`L04493`)** — bit 1 the fighter/mage axis and bit 2 the sex axis, exactly `HERO-APPEAR-041`'s reading of those two bits, now with the four directory names they select. The leaf is then `L03526` (the load of the face byte at `+0x24`) and `L04494` (the push of the format string `L04305`) `"%s%d.256"`, i.e. `sprintf(buf, "%s%d.256", dirPath, face)` — which is exactly the shape `SPR256-EQUIP-042` measured as face sheets named `1.256`..`31.256` directly under a figure directory, now with its selector. **And one node of the *portrait* tree is a doll layer**: the range test of `+0x20` against 0x11 and 0x15 at `L04495` guards the string `L04496` pushed at `L04497` (`"graphics\infowindow\horse.bmp"`), and the only shipped ids in `[0x11,0x15]` are 19 and 21, whose own `DescText` reads `Hero of the Sword` and `Hero of the Lance`. `HERO-APPEAR-045` is untouched: it scopes its "neither routine reads the sex bit" to `R0551` and `R0553`, and this is a third routine

**Confidence.** High (the jump table is read as four dwords out of the raw image through the section table, each live target one named `MOV`; the formatter, the range test and the face load are named instructions; the corpus shape this leaf produces was measured independently by `SPR256-EQUIP-042` before the selector was read)

### HERO-START-081

**The character-generation command, selected templates, positional equipment cells and direct starting-weapon branch do not encode the document access item or change the purse.** The packed command carries five stat bytes and one appearance/class/sex byte, while the name is a separate `CString`. The four combinations select `PC_Danath`, `PC_Naira`, `PC_Fergard`, or `PC_Reniesta`. Their equipment cells are interpreted positionally as Weapon, Shield, and Armor, and the direct `R0837` branch constructs one of 14 weapon literals. All 909 non-empty `Humans` equipment cells in each root contain no `Quest` string. No measured branch writes `Player+0x38` or calls the purse delta helper. After these paths, `R0823` calls the conditional string producer `ITEM-DOC-069`; whether its `[L03937] != 2` gate passes in a fresh campaign remains Unknown

**Confidence.** High for the packed command, template/equipment population, direct weapon branch and scoped purse negative / **Unknown** for actual fresh-campaign access-item presence

**Amended.** *(amended by EXP-0221: the broad statement that character generation cannot supply the access item is withdrawn. The packed inputs and equipment paths remain negative; a separate gated helper is called during live-hero construction.)*

### HERO-NAME-079

**`actor+0x80` is a `CString` and it is the actor's name — every actor has one, monster included, and it is per-instance rather than per-class.** The field is constructed and destroyed in all six routines `UNIT-DERIVE-003` enumerated for the base actor vptr store — `L04500` (`R0901`), `L04501` (`R0501`, the `Units` arm's `new(0x198)`), `L04502`, `L04503`, `L04504` and `L04505` (the destructor-shaped sixth) — plus `L04506` on the human path, each a local slot plus the offset 0x80 passed to an MFC `CString` constructor or destructor (an `EnumRefs` pattern search for add-0x80 forms, 75 hits / 42 owners; the seven above are exactly the actor family). **Four writers, and they are the whole authoring surface.** (1) `R0656` at `L04507` assigns the literal `"Unknown"` (`L04508`, `EnumRefs refto:L04508` = 1 hit) and at `L04509`/`L04510` an element of a default-name array (`SESS-DEFNAME-032`). (2) `R0823` at `L04511`..`L04512` — which passes the request object's `+0x18` and the destination's `+0x80` to `R0906` — copies a `CString` from the request object's `+0x18`. (3) the `.alm` spawner `R0151` at `L04513`, immediately after the `Humans` constructor `R0497`. (4) `R0907` at `L04514`, on the key literal `"Name"` (`L04515`). **One consumer is known and it uses the field as a presence test, not as a lookup key:** `R0508` walks an actor list and at `L04516`/`L04517` calls `GetLength(actor+0x80)`, skipping every actor whose name is empty before evaluating a sex/class predicate (`R0908`, whose own literals are `Female`, `MySex`, `MyClass`, `Mage`). So an unnamed actor is invisible to that scan

**Confidence.** **High** that the field is a `CString` at `+0x80` on the actor and that the seven ctor/dtor sites are the actor family (each is a cited two-instruction idiom, and the owner set is identical to a set published independently for the vptr store) / **High** for the four writers (each disassembled, not decompiled) / **Medium** for "these four are the whole authoring surface": the instrument is a regex over `ADD E.X,0x80`, which cannot see a write through a pointer already advanced past `+0x80`, and no such write was hunted separately

### HERO-TYPED-080

**The player's typed character name does not travel in the six-byte `0x48` command: it arrives beside it, as a `CString` at the request object's `+0x18`.** `SESS-HERO-014` reads the command builder `R0822` as five bytes into `cmd+0x0a..0x0e` and one packed byte into `cmd+0x0f`, and the accepting routine `R0823` as taking six bytes. The name is not among them. What `R0823` does with the name is `L04511`, which takes the first argument plus 0x18 — the **first argument**, not the byte block — pushed into `CString::operator=` on `actor+0x80`, three instructions after the last stat store (`L04518`, a 16-bit store to `+0x9a`) and immediately before the `+0x130`/`+0x8c` autohit test. So on the campaign path the actor's name is **exactly** what the field held, with no fixup, no case change and no truncation beyond the ten bytes `TEXT-NAMEIN-024`'s control already refused to store; and the default-name arrays are not consulted at all, because `R0656`'s gate (`SESS-NAMEGATE-033`) fails on a `PC_<name>.<sex><face>` template. The G2 limits that follow, stated as limits: **length** 10 bytes, enforced at the keystroke; **charset** whatever the input converter can emit, which is `0x20..0xFF` minus the unreachable stored values `0xC0..0xDF` and `0xF0..0xFF` under selector 1 (`TEXT-COLL-025`); **storage** an MFC `CString` on the actor, so no fixed buffer to overflow; and **key-ness** — the name gates `R0508`'s scan by being non-empty (`HERO-NAME-079`), so an empty name is not merely cosmetic

**Confidence.** **High** for the assignment and its position (the whole window is disassembled, and `[frame+0x8]` is the argument the frame receives) / **Medium** that the `+0x18` `CString` is the *typed* name rather than a name the accepting side composed: the producer side of that request object was not read this round, and what discriminates it is only that no other writer of `actor+0x80` is on the campaign path and the field is a `CString` at a fixed offset of the same argument the six bytes ride in

### HERO-CHARGEN-082

**Reset preserves the selected skill and every identity choice, but reconstructs the whole preview selected by them.** `R0834` writes pool `100` and four stats `25`, reads `skillPanel+0x134`, adds one and passes that same index to `R0832`. With `this = main-frame+0x420`, the setter writes the four stats at `main-frame+0x4b0..+0x4bc` and the unchanged skill at `+0x4c0`, then `R0808` creates a fresh one of the four archetype actors, zeroes the five class skills and sets the chosen one, derives all combat mirrors, releases all twelve preview equipment objects and rebuilds the starting objects. No instruction in the handler or reconstruction writes name `+0x430`, difficulty `+0x65c`, class/sex `+0x494` or appearance `+0x4c4`; no live actor or `Player+0x34` is installed

**Confidence.** **High.** The direct handler is read whole, its only direct caller is enumerated with zero orphan, and the reconstruction routine is read to its return. The rival “only four scalar writes” is killed by the twelve-object release/rebuild loop; the rival “full draft reset” is killed by the current-index read and the disjoint identity fields

### HERO-CHARGEN-083

**Detailed Back is a return to pre-create, not a cancel of the campaign draft; stat and skill edits are discarded one transition later.** Closing `main-frame+0x358` with `0x446` calls `R0909`, which copies name `+0x430`, difficulty `+0x65c` and `+0x494 >> 6` back into pre-create `+0x360` and opens it; the opener's enter then stores 0 to the hero slot `+0x1cc` (`L04519`), so the copied class/sex is never read and only the difficulty and a typed name reach the screen (`TEXT-073`; amended by EXP-0488). It does not destroy `server+0x3f54` or write stats `+0x4b0..+0x4bc`, skill `+0x4c0` or appearance `+0x4c4`. But the next pre-create Forward unconditionally calls `R0591`, reloading archetype defaults into those stat/skill fields before reopening detailed generation. Pre-create Back is a different arm: it destroys the temporary record and opens the participant/lobby screen at `main-frame+0x35c`

**Confidence.** **High** for the object transitions and write set (both close arms and both openers read whole; the two models are separated by the temporary-record destructor appearing only on pre-create Back) / **Unknown** for the user-visible label of `+0x35c`, which the image does not name

**Amended.** Corrections to this claim are recorded in [`retracted.md`](retracted.md).

### HERO-CHARGEN-084

**Name validation occurs at final Play's participant join, not at pre-create Forward: positive length, an exact two-name forbidden table, then duplicate and returning-character gates.** The ten-byte control remains `TEXT-NAMEIN-024`'s only upper bound. Join command 2 carries the field at packet `+0x16`; `R0910` first requires `CString::GetLength > 0` (error 1), then loops exactly two pointers at `L04520`, the image strings `Self` and `Computer`, through case-insensitive `R0911` (error 2), then compares each `Player+0x18` byte-exact through `R0751`, permitting only the same returning connection (error 3 otherwise), and rejects a returning participant already bound to a character (error 12). The local-server `Self` sentinel is substituted with the first participant's name before the forbidden loop. Thus, apart from that sentinel arm, the shipped keyboard accepts every non-empty 1..10-byte sequence its converter can store except ASCII-case variants of those two whole strings and a byte-exact conflicting participant name. Client `R0912` selects localized `stringTable[192+error]`, closing the former open consumers at indices 193/194/195

**Confidence.** **High** for the ordered predicates, table extent and comparison semantics (the join routine, both compare bodies and the one table reference are read; its pointers resolve to two strings and no third slot is indexed) / **Medium** for the complete visible refusal experience because no original window was driven after an error

### HERO-CHARGEN-085

**The typed field becomes a live actor only in successful command `0x48`, after participant validation; a rejected Play has already consumed UI and preview state.** Producer chain: pre-create Forward copies its input `CString` to `main-frame+0x430`; `R0644` copies that to join packet `+0x16`; `R0910` passes it into `R0913`, which stores the participant name at `Player+0x18`; the sole caller `R0821` then sends `0x48`, whose dispatcher resolves that Player and whose `R0823` copies `Player+0x18` unchanged to `actor+0x80` while constructing and installing the `Human`. This promotes `HERO-TYPED-080`'s producer half from Medium. Before an invalid name is rejected, detailed chargen has closed, the ready bit is set, networking is reset and `server+0x3f54` is released; the rejection calls neither participant factory nor actor constructor. The generic close latches screen `+0x5c` to zero before posting the transition, so repeat Back/Play while inactive cannot repeat it; Reset remains active but converges to the same reconstructed draft

**Confidence.** **High** for producer, commit point, object non-creation and close idempotence (each hop is a named copy/call, `R0822` and `R0913` each have one direct owner on the relevant path, and actor installation is after all join rejects) / **Unknown** for the visible screen after a dismissed rejection because the main handler ignores the Boolean return and runtime was not driven

### HERO-GENERAL-086

**`Skill.General` is slot 0 of the six-word hero skill vector: live `actor+0xa8`, experience `+0x1cc`; it has no maintained base copy.** The `Humans` loader reads the six `Data.bin` titles in order into `+0xa8+2i`; creation writes `S(level[i])` to `+0x1cc+4i` for `i=0..5`. Both roots carry the same title order. The loader then copies live General to the preceding to-hit word `+0xa6`, excluding that field as the stored skill. The word at `+0x116` is serialized and both price arms index it for slot 0, but all twelve base restore/snapshot/fold loops initialize their index to 1 and end at 5: five in `R0810`, two each in `R0838` and `R0280`, and one each in `R0657`, `R0899`, and `R0825`. It is a decoupled shadow, not a live-General base maintained like `+0x118..+0x120`

**Confidence.** High (two independent six-slot loops fix the live/xp alignment; all twelve loop initializers and bounds are raw-byte assertions that refute the rival base-copy model)

**Amended.** Corrected after two independent falsifications.

### HERO-GENERAL-087

**The shipped `Humans` corpus uses General as authored data, not a constant or reserved column.** In each root, 210 rows have a full parameter block; General is 0 on 128 and nonzero on 82: 10×4, 20×12, 30×7, 40×14, 50×6, 60×8, 80×21, 99×10. Starting templates 26..29 all store 0

**Confidence.** Medium (exhaustive dual-root corpus measurement; distribution alone does not identify behaviour)

### HERO-GENERAL-088

**General's shipped hero producers are initialization, death loss, opcode `0x3d`, and archive load; no play award raises it.** The `Humans` load initializes live slot 0 and creation initializes `xp[0] = S(level)`; death reduces all six live/xp slots; purchase accepts selected slot 0..5 and raises both live level and experience. Kill, hit and cast awards exclude slot 0. `Unit::Serialize` sends fixed 24-byte blocks beginning `+0xa6` and `+0x114` through the same helper in both archive directions, while the human tail preserves six experience dwords (`SAV-HEROSKILL-064`); this preserves live General and the separate `+0x116` price shadow, not a maintained General base. Two generic seams are unexercised by shipped inputs: `R0914` calls `R0915`, whose complete body reads byte 0 of Spell-row parameter 2 (`Sphere`); the caller masks it to a byte, then `L04521` writes `live[Sphere]`, so custom Sphere 0 touches General; the chargen helper can write its caller's slot although every shipped caller supplies 1..5

**Confidence.** High for the named routines, the complete Sphere-accessor-to-indexed-store chain, and fixed archive blocks; Medium for image-wide completeness because a wholesale actor copy is the stated field-sweep blind spot

**Amended.** Corrected after two independent falsifications.

### HERO-GENERAL-089

**The shipped pre-create, detailed generation, character information, and school paths do not display or select General.** Pre-create stores identity choices only. Detailed generation loads and updates five class icons beginning at slot 1, and every shipped caller of its selected-slot helper supplies 1..5. The information streamer and renderer transfer five words `+0xaa..+0xb2`. The school exposes five indices and maps them to `1,2,4,3,5` for either class. The whole-image `disp:a8` result is 260 hits / 118 owners / 1 unrelated orphan; all fifteen actor-family owners are classified, and none is another UI owner

**Confidence.** High for the four complete read paths / Medium for the image-wide negative because a pointer advanced outside its owner remains invisible to the displacement sweep

**Amended.** Expanded after independent falsification.

### HERO-GENERAL-090

**General is the ranged-weapon accuracy skill.** The ranged arms of `Weapon::Equip` copy `actor+0xa8` to to-hit modifier `actor+0xe6` (`L04522`/`L04523`) and set active skill `+0xb6` to 0. The modifier fold adds `+0xe6` to live to-hit `+0xa6`. Melee instead selects slots 1..5 through the weapon attack type

**Confidence.** High (the equip arm and modifier fold are read at instruction level; the two weapon models write different fields)

### HERO-GENERAL-091

**General experience also contributes indirectly to maximum health and mana.** Creation and every experience writer preserve `actor+0x130 = sum(xp[0..5])`; `R0280` reads `+0x130` in both maximum-stat formulas. General does not contribute to the victim XP value, whose reducer sums slots 1..5 only

**Confidence.** High (the six-slot sum, both derived reads, and the five-slot control are named instruction loops)

### HERO-GENERAL-092

**The two General bonus effect kinds are inert on a recomputing human, and there is no alternate live-General arm.** The dispatch has two contiguous six-arm groups, `fighterSkill0..5` and `mageSkill0..5`. Their slot-0 arms at `L04019` and `L04025` use the opposite class predicates and add only to modifier `actor+0xe8`; the other ten arms are controls using `+0xea..+0xf2`. The human derive restores and folds only indices 1..5, so it never reads `+0xe8`. Contrary to the first EXP-0187 candidate, these arms do not contain a non-recomputing-target branch that writes live `+0xa8`

**Confidence.** High (both six-arm groups and the derive loop bounds are re-read at instruction level)

**Amended.** Corrected after independent falsification.

### HERO-GENERAL-093

**G2 has eight fixed-stage numeric boundaries, plus a dynamic aggregate boundary, fixed six-slot storage, a decoupled slot-0 price word, and data-indexed Sphere 0.** Levels are six `u16`; experiences are six `i32`; save helpers copy fixed 24-byte blocks beginning `+0xa6` and `+0x114`, while the experience tail has six dwords. General has no live clamp and purchase has no 100 test. Ordered by numeric level/base input, the first fixed-stage crossings are: **(1)** per-slot XP signed-`i32` at new level 153, storing `S(153)+1 = 0x8056f100`, signed `-2,141,785,856`; **(2)** per-slot XP `u32` at 161, wrapping `4,615,536,784` to `0x131b8090`; **(3)** price signed-`i32` at maintained base 170, comparing `0x81bce163`, signed `-2,118,327,965`; **(4)** price `u32` at 178, wrapping `4,665,819,714` to `0x161ac242`; **(5–6)** XP and price first leave the signed-qword input range of `FISTP` at 386 and 403; **(7)** new level `0x8000`, where the sign-extending load passes `-32768` to `S`; **(8)** old level `0xffff`, where the 16-bit increment stores `0x0000`. Live General and its serialized price shadow are independent inputs, so this ordering is not one execution timeline. The six-slot total is another signed dword and can cross its sign and wrap boundaries earlier depending on the other five values. The full `__ftol` body truncates through `FISTP qword` and returns the 64-bit result as a high:low register pair; XP and price callers use only the low half. Signedness changes are engine-policy changes within existing widths. Lifting the per-slot/total dword wrap requires wider actor and save fields but no `Humans` level-schema change; lifting the price wrap requires wider price, purse, and message state; extending the conversion range requires a conversion-policy change; lifting the level wrap requires wider actor, `Humans`, and save fields. Exact downstream behaviour after these unexecuted transitions, including the original conversion result beyond signed-qword range, remains Unknown. Adding a seventh slot changes the `Humans` schema, overlaps following actor fields and changes save bytes. Making `+0x116` a maintained General base fits the existing save width and requires no shipped data-file rewrite, but changes price behaviour and newly written saves. Shipped spells have 0/28 Sphere 0 on both roots, yet the complete `R0915` parameter-2 accessor and `L04521` writer, plus `R0253`, `R0904`, and `R0003`, accept index 0: custom Sphere 0 changes only the authored spell row, not the schema or save width. Adding General to school is a code/UI mapping change, not a data-format lift

**Confidence.** High for widths, all eight fixed-stage boundary encodings and their order, the dynamic total-width classification, all loop bounds, and raw indexed seams; the exact boundary values are a reproducible IEEE-754 probe whose wide margins make the ordering insensitive to last-bit `pow` differences; Unknown for downstream runtime behaviour after any unexecuted transition

**Amended.** Corrected after four independent falsifications.

### HERO-ITEMSKILL-096

**Item-spell experience belongs to the actor class arm, not to an item proficiency: plain Units receive none, and only player-character-band Humanoids can receive it.** Damage and kill caller gates apply before the sink: damage requires a victim owner with `+0x28 != 0`, while kill omits that participant test; both require a victim owner and refuse owner `+0x5c != 0` in multiplayer. Plain Unit vtable `L00001` maps kill, damage and cast award slots to three empty stubs; the shipped Catapult and Ballista can release their rider but never train. The sink first requires `actor+0x0e` in `[0x21,0x3f]`; transferred low-type Humans train nothing. After that gate, `actor+0x4c & 4` set maps a nonzero spell id through `Spells[id].Sphere`; with it clear, the damage routine passes slot zero and the sink substitutes `actor+0xb6`, the currently equipped weapon's attack skill. The sink scales the incoming signed amount by `trunc(amount*(Mind/30+0.25))`; it has no zero or negative refusal, and a negative value below the positive cap reduces slot and aggregate XP without lowering the level. It refuses live same-owner and protected-relation sources, caps one award at `S(n+1)-S(n)` or one fifth in a multi-participant session, and refuses a slot already at 100. It writes `Humanoid+0x1cc+4*slot` and aggregate `Unit+0x130`; a strict threshold crossing raises `Unit+0xa8+2*slot` exactly once and re-derives the actor. The six levels, six per-skill values and aggregate are restored directly by the save reader. On a fighter route, admitted spell-side awards run before the physical XP test and all use the current weapon skill; the physical award is then absent if the spell moved target health to `-10` or below. An admitted caster's item spell changes its school only through damage or pseudo-damage, never for release alone.

**Confidence.** **High.** The EXP-0191 raw probe asserts the recipient band, class selection, slot and skill ceilings, both cap calls, the school-arm writes, rider-before-physical order and the serializer fields. `HERO-SKILLUP-073` and narrowed `HERO-SKILLGATE-074` independently establish the Mind, ownership, relation and participant gates plus both arms' complete write paths. A separate caller census excludes an item-specific writer on the complete item release graph. Save persistence is independently established by `SAV-HEROXP-063` and `SAV-HEROSKILL-064`.

### HERO-104

**The sheet's row formatter, its two fractional conventions, and what each reads.** `R0877` (`R0877`..`R0916`, one `ret` at `L04524`, confirmed both by its own SEH prologue and by the next function's SEH prologue starting exactly at `R0916`) is the character sheet's row-by-row string builder. Five `sprintf`-style literals are referenced from inside this function, at 18 push sites total, each confirmed by a whole-image reference count and an in-function range count (`evidence/refs-range-format-literals-in-R0877.txt`): `%d` (`L02664`, 37 whole-image refs, 11 inside this function, not traced to source fields), `%d.%d` (`L04525`, 2 whole-image, 2 inside), `%d-%d` (`L04201`, 2 whole-image, 2 inside, `HERO-SHEET-038`'s damage line), `%d/%d` (`L04526`, 5 whole-image, 2 inside), and `#%s: %d-%d` (`L04527`, 6 whole-image, 1 inside at `L04528`, pushing the field at `+0x1d8` off a global pointer loaded from `L04369` — not traced to an actor field). Both `%d/%d` sites push the drawable's health/healthMax (`[frame+0xfc]`/`[frame+0x100]`) and mana/manaMax (`[frame+0x13c]`/`[frame+0x13e]`) pairs — `panel-fields.csv`'s own offsets — printing current before max, plain integers. The first `%d.%d` site (`L04529`) reads `[frame+0x102]`, the drawable's **whole** sight u16 copied verbatim from `actor+0xa4` (not the high byte alone), and prints `whole = raw >> 8` then `frac = ((raw & 0xff) × 10) >> 8` — one decimal digit, truncated toward zero. This closes `HERO-SIGHT-007`'s divisor Unknown for sight: the sub-cell scale it already names (`× 256`) is exactly this display's divisor. The second `%d.%d` site (`L04530`) reads `[frame+0x106]` and prints `raw / 10` then `raw % 10` — decimal tenths, a different convention from the first, so the sheet does not format every fractional row through one rule. `[frame+0x106]` is not a field `panel-fields.csv` names. The character-screen fill `R0808` writes it to a literal 0 (`L04531`, word) immediately after filling sight and speed, together with the following dword `+0x108` (`L04532`), rather than sourcing either from an actor field on the pass this round read. Besides that zero-fill, one other writer of `drawable+0x106` is confirmed: a propagating copier at `L04533`/`L04534` reads `+0x106` off one object and stores it into `+0x106` of another, and a third writer sits at `L04535` (a 16-bit store to `+0x106`, a non-zero source) inside the network-record filler `R0509`, the third cache-filling routine `UNIT-PANEL-011` already names — not traced further this round. That site's true source field remains unidentified. Weight is drawn by neither identified fractional site. `R0808` (`R0808`..its one `ret` at `L04536`) was read whole: no instruction *directly* resolves `actor+0x8e`, `actor+0x90` or `actor+0x92` (`ITEM-LOAD-005`'s own weight, load and capacity fields) off a base register holding the actor `this`. A raw byte-pattern search for the disp32 encoding of each of the three offsets, range-filtered to the function's real span (`evidence/refs-range-0x8e-0x90-0x92-in-R0808.txt`), finds zero occurrences of `0x8e` or `0x92` and exactly one of `0x90` (`L04537`, resolving to the displacement `+0x90` off the frame base, an unrelated local written into `actor+0x84`). This is one occurrence, not two: an earlier, unbounded sweep's second `0x90` hit (the displacement `+0x90` off a base pointer, a caption-pointer array element, disp32 at `L04538`) sits past this function's own `ret`, inside the *next* function's body — that function's SEH prologue begins at `R0591`, after `R0808`'s own jump table (`L04539`..`L04540`, five case targets) and 193-byte index table (`L04540`..`L04541`). Because `0x8e`, `0x90` and `0x92` all exceed 127, no `mod=01` (disp8) encoding can carry them as a displacement; every base-plus-displacement form that can (`mod=10` disp32, or the SIB-less absolute `mod=00,rm=101` case) writes the four displacement bytes literally into the instruction stream regardless of which base register is used, so the range-bounded scan is exhaustive over every possible base register for these three offsets, not only the register used here. The function does make one indirect call reaching those fields transitively: `L03922`, the virtual call through slot offset 0x50 on the actor's own vtable (the vtable pointer is loaded at `L04542`, and the actor `this` is the receiver set immediately before the call). `UNIT-DERIVE-003` gives the human vtable's `+0x50` slot as `R0280`, and `HERO-SIGHT-007` already cites that same routine for both sight (`actor+0xa4`, `L03910`..`L00919`) and carried load (`actor+0x8e`/`0x90`, `L03920`..`L03921`) — so this call reaches all three excluded fields one level down, even though `R0808`'s own body never touches them directly; what the recompute does with them, and whether either fractional site's value passes through it, was not traced this round. The tag-list appender (`R0917`, `ITEM-PANEL-022`) is called from this function with tags including `0x0d`/`0x0e` (the weapon's own damage pair, matching `ITEM-PANEL-022`) and `0x26`/`0x29`/`0x32` (a weapon-range byte and a two-byte property pair read from an object a call on the equipped weapon returns, not the actor); none of the tags this pass located reads a load- or capacity-shaped field. `UNIT-DERIVE-003`'s "load/encumbrance routine" independently confirmed at instruction level, not carried forward from either prior transcription: `R0451` is `actor+0x8e += param` (a signed word), `actor+0x90 = actor+0x8e`, then, if `actor+0x7c` is non-null, `actor+0x90 += (actor+0x7c)+0x20 / 2` under the identical `0xfa00`/`0x7d00` guard `ITEM-LOAD-005` gives for the full derive, followed by a load/capacity bucket-change test that conditionally calls `this->vt+0x50()` — the same formula as `R0280`'s, reproduced by a second routine rather than assumed from its callers

**Confidence.** High for the row table, the sight divisor, the corrected addresses and the five-literal/18-site count (every cited site is a named literal with its whole-image and in-function reference counts given, both fractional sources are read at instruction level, and every address in this row was independently re-derived from a raw byte-pattern search against the shipped executable, not carried from a single hand transcription) / High for the `R0808` direct-access absence: the function's real span was read, the range-bounded scan is exhaustive for these three displacements under any base register, and the one raw `0x90` hit inside the true function bounds was individually resolved by base register / Medium that the field is unreachable at all: the `vt+0x50` call demonstrates one indirect path from `R0808` into `R0280`, a routine independently cited as writing exactly these fields, so carried load, sight and capacity are all reachable from this function through that one call — whether either fractional site's printed value passes through that call's result was not traced / **Unknown**: where, or whether, Weight is drawn as its own row on the sheet, and the true source of the second `%d.%d` site's field. Plain `%d`-only format sites (11 inside this function, none paired with a divisor) were not traced to their source fields and could carry Weight as an unadorned integer — not searched

**Amended.** `HERO-254` (`EXP-0681`): the Unknown on the source of the second `%d.%d` site is now the signed word at drawable `+0x106`, printed as quotient and remainder of a division by 10 at detail level 7 for a drawable whose `+0x18c` bit 0 is set (`L19674..L19675`).

### HERO-CADENCE-112

**A retained physical order applies again after `charge + rangedExtra + relax + U[0,3] + humanoidPenalty + 2` actor ticks; the final two ticks are scheduler boundary, not a stored cooldown.** `R0037` calls `R0016` before dispatching the actor state. Phase 5 applies when countdown byte `actor+0x6c` reaches zero, then phase 7 loads recovery. At recovery zero `L04543`..`L04544` writes phase 0 and completion byte `actor+0x136 = 1`, after the order machine has already run. On the following tick progress arm 1 sees the completion byte and `L00095`/`L02015` clears progress and actor state. On the next tick pending order 2 re-arms state 3, and phase 0 can load charge. This ordering excludes zero or one boundary tick. The fields are per actor; the client animation clock and global tick counter do not release them

**Confidence.** High (both routines are read whole; the decisive order-before-action, completion store and shared progress tail are raw-byte anchors on both byte-identical executables, and the rival zero/one-tick boundaries cannot satisfy their order)

### HERO-CADENCE-113

**An equipped Humanoid adds a clamped weapon-weight/Reaction penalty to every attack or cast recovery.** Behind `actor+0x74 != 0` and the Humanoid `vt+0x30` predicate, `L04545`..`L04546` computes `clamp(IDIV(runtimeWeaponWeight + 5*(30 - Reaction), 12), 0, 12)` and adds it before relax and `U[0,3]`; signed `IDIV` truncates toward zero. Non-Humanoids and unarmed Humanoids add zero. Each shipped root has 210 Human rows: all 156 non-empty primary-weapon strings resolve, 54 are empty, and the authored-Reaction/runtime-weight result over all 210 is `0:147, 1:13, 2:24, 3:8, 4:13, 5:1, 7:2, 10:2`. Reaction effects can therefore change later cadence; Haste and Slow write the separate speed effect and do not enter this arithmetic

**Confidence.** High for the formula and gates (the complete repeated expression, both clamps and the predicate call are named instructions and raw-byte anchors) / Medium for the dual-root population and effect reachability (exhaustive shipped data plus prior effect/derive claims)

### HERO-CADENCE-114

**Player and AI ownership does not select a second attack/cast executor after an order is armed, and the two weapon-spell routes keep different cadence identities.** Pending order 2 installs progress 1, actor state 3 and target `actor+0x5c`; pending orders 8 and 9 install progress 2 and state `0x0d`/`0x0e`. `R0016` and the common action routine `R0037` contain no ownership fork on those arms. Upstream player and AI code can fill different orders, but the armed bytes converge here. A caster with a Spell-bearing weapon is diverted from state 3 into state `0x0d` before the physical strike and takes the cast-state base recovery. Application then clears the item and Spell pointers at `L04547`..`L04548`, before the complication gate, so this route adds no `Complication Level`. A non-caster's weapon Spell is a rider inside the physical strike and does not replace that physical action's cadence

**Confidence.** High for the shared executor and route distinction (the relevant order arms and action routine are read whole; the caster diversion, pointer clears and complication gate are read in their execution order, and the physical strike has one caller) / Medium for the ownership-negative wording beyond the two complete executor routines, because upstream order selection remains source-specific

### HERO-CADENCE-115

**Death cancels an in-flight action before dispatch; physical attack target validity is rechecked at start and application, but target death alone does not cancel the strike.** `R0037` tests health before calling the order machine, clears actor/action state and enters death processing on health `<= 0`, so neither wind-up application nor recovery dispatch runs afterward. `R0245` and `R0246` each refuse null or unlinked actor/target and a dead attacker. **Corrected by EXP-0270: only application (`R0246`) rejects a target outside current reach; start (`R0245`) computes distance for extra delay without comparing it to reach**, agreeing with `AI-FACE-066` and `UNIT-STRUCTREACH-063`. The application path has no target-health refusal, agreeing with `HERO-FINISH-066`; the group routine instead cancels the retained attack when the target reaches teardown state `0x10` and can reacquire. This row does not generalise those target rules to every Spell arm and does not claim what every external command writer does to progress 1 or 2

**Confidence.** High for death-before-dispatch and the named physical checks (complete routines and raw-byte anchors) / Unknown for mid-action external order replacement and spell-specific target loss, explicitly outside the completed search

**Amended.** The start/reach clause is corrected. `AI-638` and `AI-632` answer the Unknown on external order replacement mid-action for the 34 external order writers read there: none stores progress, counter, phase, completion or countdown, and action only 0 (Medium beyond the read bodies); other writers and spell-specific target loss stay open.

### HERO-JOIN-120

**The shipped persistent-companion population has five producer origins and ten conditional source variants.** The complete 28-node instant-19/22 campaign census reduces to four `Hero` npc records whose constructor-overwritten type is in `[0x21,0x40)`: mission 40 unit 6/group 14/player 2 `npc25`; mission 70 unit 151/group 105/player 6 `npc23`; mission 100 unit 245/group 113/player 7 `npc24`; and mission 140 unit 443/group 16/player 5 `npc26`. The separate shipped town population has one `AddHero` entry, mission 30 value 22. Fixed ids select rows 42 and 43. For `DataBinID=26`, `R0918` selects `26 + sex/class selector + 4*floor(mission/40)`, producing two town, two mission-70 and four mission-100 variants.

**Confidence.** **High** for the four map records, selector formula and sole shipped `AddHero` entry (complete parsed data populations plus the selector, spawner, constructor and cull instruction paths) / **Medium** for image-wide producer completeness because a direct constructor reachable only through an unclassified callback or containing-object copy is outside the reference searches; no additional shipped data producer was found

### HERO-JOIN-121

**Brian's source is mission-40 unit 6 `npc25`, Humans row/server id 42 `PC_Paladin`, not a campaign `AddHero` grant.** The source actor is owned by player 2 in group 14. It is a male fighter, actor type `0x21`, definition type 5, face 1, figure `mfighter`, weapon body `swordsman2h`, geometry id 5. Its localized instance name is EN `Brian` (`427269616e`) and RU `Бриан` (`81e0a8a0ad`).

**Confidence.** **High.** The complete map source record, fixed `DataBinID`, constructor mode, localized-name lookup and both shipped data rows agree; the separate town producer excludes the `AddHero` model

### HERO-JOIN-122

**Mission-70 Naira exists only for a male primary and uses Humans row/server id 31 `PC_Naira_2`.** `npc23` applies `!Mage,!MySex,Start`; the male-primary selector is 1, and the mission tier adds 4. Unit 151 begins under player 6 in group 105. The selected actor is a female fighter, actor type `0x22`, definition type 14, face 1, figure `ffighter`, weapon body `archer`, geometry id 14. Her instance name is EN `Naira` (`4e61697261`) and RU `Найра` (`8da0a9e0a0`). A female primary instead selects row 30 `PC_Danath_2`.

**Confidence.** **High.** The raw selector instructions discriminate row 31 from base `PC_Naira` and later saves; both roots supply the same map, registry and Humans values

### HERO-JOIN-123

**Brian's six source levels are `[0,25,3,0,0,1]`, with per-skill XP `[0,9834,331,0,0,100]` and aggregate 10265. Mission-70 Naira's are `[0,24,5,0,0,38]`, `[0,8849,610,0,0,36404]`, and aggregate 45863.** Slot order is General, Blade/Fire, Axe/Water, Bludgeon/Air, Pike/Earth, Shooting/Astral. There is no separate overall hero-level scalar in this payload. The aggregate is the sum of the six exact `S(level)` values at construction. Naira's known-spell mask is zero. The value 1593 belongs to the base mission-30 mage templates selected by `AddHero`, not to mission-70 Naira.

**Confidence.** **High.** The selected source rows carry all six levels; the complete six-slot construction loop fixes each XP value and aggregate, and the selector path excludes the row whose aggregate is 1593

### HERO-JOIN-124

**Brian's source-initial derived payload is B/R/M/S `41/39/25/21`, max HP/MP `157/0`, speed 18, sight 1679 raw 1/256-cell, capacity/load `411/457`, to-hit/defence/absorption `97/76/5`, physical base/spread `20/15`, and protection `0/10/10/10/10/10`. Naira's is `39/41/22/26`, `177/0`, 20, 1669, `391/179`, `177/88/1`, `17/11`, and `0/32/13/29/13/13`.** Protection order is physical, fire, water, air, earth, astral. The initial current pools equal the maxima. A map join does not restore those current pools: Brian is an authored attack target before transfer, so current HP at his transfer is combat-dependent.

**Confidence.** **High** for source-initial values and the transfer-preservation boundary (exact selected inputs through the instruction-level Human derive; complete transfer routine has no reset) / **Unknown** for one constant live current-HP value at every transfer because such a constant does not exist

### HERO-JOIN-125

**Brian joins with zero carried and seven worn count-1 instances:** slots `1:0201106` Uncommon Steel Two Handed Sword, `6:0206110` Plate Helm, `7:0207116` Chain Mail, `8:0208119` Plate Cuirass, `9:0209122` Plate Bracers, `10:0210126` Scale Gauntlets, `12:0212130` Plate Boots; all have no magic effect and stored prices `4800,2700,1020,4200,1800,1200,2400`. **Naira joins with zero carried and nine worn count-1 instances:** `1:0901220` Rare Magic Wood Short Bow (to-hit +22, stored 91488), `4:0504201` Rare Mithrill Ring (air +16, 37245), `5:0505202` Amulet (3200), `6:0506208` Chain Helm (4480), `7:0207116` Chain Mail (1020), `8:0508218` Cuirass (8000), `9:0509220` Bracers (3200), `10:1110124` Uncommon Hard Leather Soft Gauntlets (16), `12:0212129` Chain Boots (fire +19, 52822).** Empty slots are the complement through slot 12. The evidence table also records every weight, defence, absorption, damage, intrinsic hit, base price and destination offset.

**Confidence.** **High.** The selected Humans positional cells resolve through the established item grammar and exact shipped definition/material/shape/effect rows on both roots; all non-empty cells resolve and all empty cells are enumerated

### HERO-JOIN-126

**Every shipped join variant becomes a full permanent Human hero owned by player 1, but not the primary hero.** Map actions transfer the same actor object: `R0064` removes it from the old owner/group, rewrites ownership, appends it to player 1 and a new group, and does not reconstruct the Human or write `Player+0x34`. The town path constructs and inserts a full Human. Types `0x21..0x24` pass the persistence cull. Inventory `+0x7c`, all worn slots, progression, spellbook capability and serializer remain the ordinary Human fields. Fighters' empty spellbooks are source state, not producer loss.

**Confidence.** **High.** Both complete insertion paths, the complete transfer write set, constructor type overwrite and persistence band exclude reduced-actor, reconstruction and primary-replacement models

### HERO-JOIN-127

**Only the town producer has an explicit consumed campaign grant: mission 30 `AddHero=22`, cleared after activation. The four map transfers contain no destination-roster identity guard.** Ordinary mission progress and once-only trigger state prevent normal replay. Map transfer preserves the allocator-dependent runtime actor id; save `Token` values remain file-internal object keys, not durable hero ids. Forced replay is not refused by name, source row or actor identity inside the complete transfer routine.

**Confidence.** **High** for the town key/clear, lack of a guard inside the complete transfer and identity-field meanings / **Medium** for the final forced-replay roster because the running original was not forced into that state

### HERO-JOIN-128

**EN and RU select the same ten conditional source rows and produce identical numerical, progression, spell, item, price, presentation-selector and ownership payloads; only localized display-text bytes differ.** The ten variants are two mission-30 town rows, Brian, two mission-70 rows, four mission-100 rows and Rood Glaen. `payloads.tsv` and `items.tsv` enumerate every value and instance.

**Confidence.** **High** for equality of the measured inputs and outputs (field-by-field comparison of both preserved roots, plus byte-identical executables) / release agreement is not used as evidence for selector or transfer semantics

### HERO-FIGURE-144

**The hero fighter's large figure has a separate colour-only background.** Loader `L04549` constructs `graphics\interface\heroback\backm.256` and `backf.256` through `R0753`, storing the returned objects in `[L04550]` at `L04551` and `[L04552]` at `L04553`. In `R0745`, `(drawable+0x18c & 3)==1` admits the layer; bit2 selects backf when set and backm when clear. Existing identity claims make this the hero/non-mage arm, not ordinary-human bit4 or a primary-protagonist-pointer test. Calls `L04554`/`L04555` occur after optional horse and before fighter face/equipment, through colour slot `+0x18` with `(0,0,0,0,0)`. Setup `R0919(1,1,0)` uses the resource's BGR0 palette, one packed-16-bit row, mode1 and zero global colour additions; draw selects row0 without mirroring. All 31 colour and 28 mask calls in the complete compositor were enumerated; neither background stamps the separately cleared item mask. Background-only pixels retain tag0, while overlapping equipment can stamp its own tag. The four selected EN/RU backm/backf payloads are identical, each one 160×240 frame with 3547 literal pixels and inclusive bbox `(31,123)..(115,199)`.

**Confidence.** High for the named static producer/gates/colour arguments/composition and mask boundary; exact equality is limited to the four selected payloads. Native captured colours, untraced alias writes, runtime arrival and surrounding panel decoration remain Unknown.

### HERO-DYINGTICK-145

**The per-tick actor routine's dying branch never reaches the order machine and force-clears `actor+0x50`/`actor+0x54` to 0 on every dying tick, not only the first.** `R0037` tests health at `R0864`/`L04385 JG` (health `> 0` skips the branch, until teardown, or until a heal lifts health above 0 — `R0672` clears `actor+0x13c` and floors health at 1, `HERO-REVIVE-068`); on the fall (health `<= 0`) `L04556`/`L04557` (a store of 0 to `+0x50`) and `L04558` (a store of 0 to `+0x54`) run unconditionally, before the stage-0-first-tick/else split at `L04559` — every dying tick clears both fields, not just the tick health first crossed zero. All four of the branch's own exits (`L04560`, `L04561`, `L04562`, `L04388`) jump directly to the shared tail `L02936`; none falls through to `L04563`, where the health-`>`-0 arm conditionally calls the order machine `R0016` at `L00086`. `actor+0x158` (the order pointer) is dereferenced nowhere across the branch's own 65 instructions (`R0864`..`L04388`, read whole). The permitted archive's 48 dying (`actor+0x13c != 0`, not yet torn down) records — `loadSaves` reads 59 saves in 7 of the eleven pinned `gameversions/saves/<date>` directories, non-recursively and admitting only a direct-child `.sav` with the `Asg&` header (R5, `EXP-0385`) — are consistent with this: all Human, all `actor+0x54 == 0` (none torn down), `ord+0x0c` zero in all 48 (4 original, `2026-08-24/game9999.sav`; 44 in `2027-09-07`, ROM1 resaves of Againrom-produced/modified documents, `SAV-1059`). `AI-332` reads what does keep writing `ord+0x08` on these same records

**Confidence.** High for the negative (the branch's own 65 instructions read whole, every exit traced to its own target) and for the every-tick force-writes (unconditional, ahead of the branch's own first-tick/else split). The corpus's own 48-record dying population contains no nonzero `ord+0x0c`, so what a nonzero value there would mean and how LOAD would treat it is not established by this experiment — `ord+0x0c` is in `SAV-HUMRESUME-460`'s own repair-slot list (`ord+0x08` is not), but a nonzero `actor+0x13c` skips the helper entirely (`L04564`/`L04565`/`L04566`), so a dying record's `ord+0x0c` loads raw and is not repaired regardless — this bears on the mechanism but is not a corpus observation of the dying case

### HERO-CROSSHOLD-146

**A crossing tick cancels the attack-cycle's own phase rather than freezing it, and the permitted archive holds no example of a crossing actor carrying a live countdown — LOAD still repairs neither `actor+0x6c` nor `ord+0x09`, but nothing in the corpus shows what, if anything, that would discard.** The order machine's own progress-3 (crossing) arm forces `actor+0x54 = 1` unconditionally at `L04567`, before the arrival test (the call to `R0040` at `L04568`); on arrival it clears to idle, `L04569`, a store of 0 to `+0x54`, not directly to an attack state (`MOVE-STEP-040`'s own cited mechanism, re-read whole this experiment). `R0037`'s own action-state dispatch (`L04570`..`L01797`, a byte-remap jump table not previously published under any claim — `go run ./tools/claim -k "L01777"` returns no row) sends value `1` to `L01777`: the call to `R0550` at `L04571`, then the 32-bit store of 0 to `+0x58` at `L04572`, then the jump to `L02936` at `L04573` — every state-1 tick stores the attack sub-phase `actor+0x58 = 0` and jumps to the shared tail without ever executing an instruction inside `L00005`..`L02936`, the exact span holding all six of `HERO-DWELL-065`'s own non-death `actor+0x6c` writers, so a crossing tick cannot itself read or consume `+0x6c`. That `+0x58 = 0` store cancels the phase rather than merely bypassing it: the sub-phase switch's own `0` arm (`L00005`..`L04574`) never reads `+0x6c` either, on any later tick — it exits untouched (`L04575`, `L04576`) or starts a fresh charge, storing `+0x136 = 0` and `+0x58 = 5` before overwriting `+0x6c` with the charge base at `L04379` or `L04380`. So `+0x6c`'s old value sits stale through a crossing and is overwritten, not resumed, at the next charge start, with nothing reading it in between. On LOAD: `SAV-HUMRESUME-460`'s own order-repair slot list (`R0170`, called only when `actor+0x13c == 0`) is `{+0c,+10,+18,+20,+28,+30,+68}` — `ord+0x09` is not in it, and `actor+0x6c` is an actor field, not an order-object field, so neither is repaired; `MAGIC-ACTGATE-079`'s own complete `ord+0x09` writer census (157 hits/111 owners) names no LOAD-side writer either. `Order::Serialize` (`R0199`, read whole this experiment) copies its own 0x94-byte block through one raw archive read/write pair, so a file's `ord+0x09` sits at the same offset as in memory. A crossing actor is action state 1 **and** `ord+0x09 = 3` together, not state 1 alone: `MOVE-STEP-040`'s own progress-3 arm is what sets state 1 for a transit, but state 1 is also the arrival state the idle-turn arms `0x0a` (`L04577`) and `0x0b` (`L01973`, `R0205`) store at a different progress value, so state 1 by itself does not identify a crossing. Of the permitted archive's alive (`actor+0x13c == 0`) population, 38 stage-0 state-1 records carry `ord+0x09 = 3`, and every one has `actor+0x6c = 0` — the corpus holds no example of the brief's own Q7 scenario, a crossing actor with a live countdown. Two further records, `2026-08-15/game0017.sav` offset 24416 (runID 155, `actor+0x6c = 193`) and offset 25039 (runID 164, `actor+0x6c = 173`), are state 1 at `ord+0x09 = 0`, `ord+0x08 = 0x0b` — the idle-turn arm, not a crossing. Their `actor+0x136 = 1` with `actor+0x58 = 0` is the state a completed relax cycle leaves (`L04578`..`L04544`), reached only once `actor+0x6c` has already counted to 0, and a charge start clears `+0x136` before loading `+0x6c`, so 193 and 173 are not a live countdown and their own writer is Unknown; the same combination recurs on 248 other alive records outside state 1 (165 in action state `0x1a`, 83 in state 0), so it is not unique to these two either

**Confidence.** High for the dispatch-table disjointness (a raw byte-level jump-table decode, cross-referenced against `HERO-DWELL-065`'s own complete writer census), for the phase-cancellation mechanism (the `+0x58 = 0` store and the sub-phase switch's own non-reading `0` arm, both read whole) and for the LOAD-side absence (three independent citations, none naming a writer). The corpus contains no example of the Q7 scenario itself: none of the 38 crossing (state 1, progress 3) records carries a nonzero `actor+0x6c`, so this experiment does not establish what LOAD would discard if one existed, and the writer of `actor+0x6c` on the 250 alive records that carry `+0x136 = 1` with a nonzero byte outside state 1 is Unknown

## Hero construction without a template row

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-163 | When `R0656` finds no `Humans` row with the template name, it neither fails nor takes another row: it skips every row-dependent store and finishes the actor from constructor defaults. | High / Medium | ● active (amended) | [EXP-0519](../experiments/EXP-0519-hero-build-fallbacks/) |
| HERO-164 | A hero built without its template row is a fighter-class actor of the chosen sex with the purchased stats, zero mana and no template equipment; no shipped root reaches that arm. | Medium / Unknown | ● active | [EXP-0519](../experiments/EXP-0519-hero-build-fallbacks/) |

### HERO-163

`R0656` is the `Humans` constructor body; `R0497` passes it the name, the mode and
the equipment flag unchanged (`L13958`..`L04704`). The chargen arm `R0823` calls it with
one of the four `PC_*` names plus the face suffix, mode 1 and flag 0 (`L13959`..`L13960` and its
three siblings; `SESS-HERO-014`).

- The lookup runs `i = 1 .. size-1` over the collection at `L02111` (taking
  `R2194`, not read, as the element count): `L03505` sets 1,
  `L13961`..`L13962` compares `i` with `R2194`'s result and leaves the loop for
  `L13963` when `i >= size`, and `L13964` compares the name with element `i`'s name through
  `R0750`. A mismatch goes `L03506` → `L13965` → `L13966` (`i + 1`). Element 0 is not
  tested, and the body holds no second name, no index fallback and no error branch on the loop
  exit.
- Every row-dependent store sits on the match path `L13967`..`L13968` and is skipped when no
  row matches: the `Humans` ordinal byte `actor+0x0c` (`L08151`), the row pointer `actor+0x3c`
  (`L13969`), the row streamer `R0657` (`L03160`), the row's gender slot 18
  (`L03516`..`L03517`) and the ten-cell equipment loop (`L13970`..`L13968`).
- The common tail then runs with constructor values:
  - the spellbook arm is gated on `word[actor+0x9c] > 0` (`L04499`..`L04442`); `R0160`
    stores 0 there (`L13971`) and the later constructor `R0876` does not write it. By
    inference from those bodies, the arm is skipped and the mage bit it sets (`L04440`..`L04439`)
    stays clear; this holds only if the callees not read leave `+0x9c` and `+0x4c` alone
    (see Confidence);
  - the suffix face, when above 0, goes to `actor+0x4b` (`L13972`..`L03511`);
  - with a non-zero mode, `R0442` (`actor+0x4c & 4`) reads clear by inference, because
    `R0185` stores `+0x4c = 0` (`L04452`), so the type id is `gender + 0x21` (`L13973`..`L03165`)
    and a Diary is allocated at `+0x1e4` (`L13974`);
  - `R0899` (`L04443`), `vt+0x50` (`L04444`), the two pool copies and `vt+0x54`
    (`L13975`) follow.
- The gender local is 1 by default (`L03515`) and, with the suffix, `1` exactly when the
  character after the dot is `f` (`L13976`..`L03513`); only the skipped slot-18 read could
  replace it.
- The literals at `L13977` and `L13978` are `Invalid human ` and ` created`. That report
  (`L13979`..`L13980`, a call to `R1347`, not read) runs only when `word[actor+0x0e]`
  is 0 (`L13981`). On the mode-1 path the type id was just stored as `0x21` or `0x22`, so a
  missing template row produces no report.
- `actor+0x3c` stays 0 from `R0185` (`L06151`). `actor+0x0c` has no store in the four
  constructor bodies read (`R0902`, `R0901`, `R0923`, `R0185`), and the
  allocation goes through `R1147` to `R0747` with no clearing in between, so its value
  on this path is not established.

**Confidence.** High for the loop's compare and jump to `L13963`, and for the skipped and
executed stores inside `R0656` and `R0497`, both read whole, every cited effect a
named instruction. Medium for the constructor defaults ("mage bit clear", `+0x9c` and `+0x4c`
zero): they come from five constructor bodies read whole (`R0902`, `R0901`,
`R0876`, `R0185`, `R0160`), but those bodies call routines that were not read.
`R0185` calls `R0184` at `L00493` when `L04697` of its string argument is
above 0; the argument is the literal at `L06853`, pushed at `L13982`, which is not in
`strings.txt`, and `L04697` is not read. `R0184` is the routine that writes `+0x4c`
bits and the spellbook. `R0901` also calls `R1044`, `R0977`, `R0844`, `R1545`
twice, `L08171`, `L09050`, `L07102` and `R1624`; `R0876` calls `R0471`;
`R0185` calls `R0206`, `R0286`, `R0861`, `R0403` and `L04697`, none read.
Medium for the loop bound, which rests on `R2194`. Medium that nothing in the tail faults on the missing row: the
direct operand forms of `R0899`, `R0280` (`vt+0x50`) and `R0978` (`vt+0x54`)
were read whole and none loads `actor+0x3c` or `actor+0x0c` as data, but their callees were not
followed. The EN and RU `rom.exe` are one image, so their agreement on this code read is not
independent corroboration.

**Unknown.** The value of `actor+0x0c` on this path; what `R1347` does.

**Amended.** ALM-OUTCOME-323 settles what R1347 itself does: it calls R2275, which copies text and submits message0x471 to the window at[L06446]. The handler and visible outcome remain Unknown. Constructor and missing-template clauses retain their grades.

### HERO-164

What `R0823` builds after `R0656` returns without a row, from the routine read whole:

- it does not test the result for a row; it stores the four purchased stats or the forced 25s
  (`L13983`..`L09377`), calls `R0837` (`L13984` or `L13985`), `vt+0x50`
  (`L13986`), copies the pools, sets the name (`L04512`), calls `R0993`
  (`L13987`), assigns the runtime id, owner and group (`L13988`..`L07349`), stores
  `player+0x34` (`L07350`) and sends the state message (`L03848`);
- the actor's type id is `0x21` or `0x22` by the suffix's sex letter, never `0x23` or `0x24`,
  by inference that the mage bit stays clear (`HERO-163`, Medium);
- its mana maximum is 0 by inference: the derive's mana arm tests the streamed `+0x9c`
  (`L04433`..`L04435`, `HERO-HP-071`), and `L13971` stores 0 there, so the arm skips the store
  at `L13989` unless an unread constructor callee sets `+0x9c`;
- it carries none of the row's ten equipment cells and none of the row's streamed columns; the
  direct starting weapon of `R0837` (`HERO-START-039`) and, when the two gates of
  `ITEM-DOC-069` pass, `Quest Documents` are still given;
- `actor+0x3c` is 0 for the actor's life unless a later writer sets it.

Population: `tools/humanclass -mode pcrows` over the shipped `world.res` `Data.bin` of each root.
The `Humans` collection stores 216 elements and, taking `R2194` as its count, the loop
scans 215. `PC_Danath`, `PC_Naira`,
`PC_Fergard` and `PC_Reniesta` each match exactly once, at elements 26, 27, 28 and 29, in EN and
in RU. So the not-found arm is reachable only with a `Data.bin` whose `Humans` collection lacks
the name, and the two roots do not differ in either the code or this data.

**Confidence.** High for the caller's stores (`R0823` read whole) and for the census
(exact byte compare over every scanned element of both roots). Medium for "fighter type id" and
"zero mana": they rest on the unread constructor callees named in `HERO-163`, and the same
callees bound "scans 215 elements". Medium for "fighter of the chosen sex" as what the player
sees: the client's figure choice from the type id and the face byte is not read here.

**Unknown.** What later code does with `actor+0x3c == 0`: no reader of `+0x3c` outside the
constructor path was enumerated, so whether the first such reader faults, and when, is open.
Settling it needs a `disp:3c` reader census over the `Human` vtable and the actor routines, or a
runtime with a modified `Data.bin`.

## Equipment-derived state across LOAD

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-170 | LOAD keeps equipment-derived state as stored: no LOAD body read calls an equip or remove routine, R0451 or the derive, and +0x8e, +0x90 and the modifier object come from the file. | Medium | ● active (branch candidate) | [EXP-0575](../experiments/EXP-0575-load-cast-fault/) |
| HERO-171 | After LOAD the first derive reads the stored +0x8e, and removing a worn weapon or shield subtracts that item's weight from it and the shield's block from the stored modifier object. | Medium | ● active (branch candidate, amended) | [EXP-0575](../experiments/EXP-0575-load-cast-fault/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### HERO-170

Inputs: EN windows f08 (lifecycle R1482 and its callee list) and f09 (Humanoid and Human Serialize R0954 and L08212) in `out/native/`; the direct call edges of `docs/functions/data/calls.tsv` (program SHA256 942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03).

**Observation.** The lifecycle calls R1560, R1108 (twice), L04868 (twice), L04869, L08765 and R0170. Humanoid Serialize calls R0210 (Unit::Serialize), R1123, R0271, R1110 (twice), R0272, R2291 (the 12 equipment references) and L08077 (the diary). Human Serialize calls R0954, R1123, R0496 (twice) and R0996. In the registry R0210 has 28 direct callees, among them the modifier-object archive R1570 (HERO-MODDK-161); R2291 and L08077 each call only L05928. None of these callees is an equip or remove routine (R0850, R0853, R0848, R0851, R0849, R0852), R0451 or the derive R0280. The six equip and remove routines and the derive have no direct caller in the registry. Unit::Serialize's load arm reads +0x8e and +0x90 from the file and the original keeps them (SAV-794).

**Inference.** LOAD does not run an equip routine for a worn item and does not recompute +0x8e, +0x90 or the modifier object; it keeps the stored values.

**Confidence.** Medium. The bodies listed are exact, but the equip routines and the derive are reached only through indirect calls, which the registry's direct edges do not show, and R0210's other callees were not read. SAV-794's runtime witness covers +0x8e and +0x90 only.

**Unknown.** An indirect call to an equip routine or to vt+0x50 below R0210's callees.

### HERO-171

Inputs: HERO-170, SAV-792 (R0451), ITEM-LOAD-005 (the derive), HERO-EQUIP-017 and HERO-MODDK-161 (the equip, remove and fold routines), and `out/pair/pair.txt`.

**Observation.** The derive R0280 stores +0x90 from +0x8e (ITEM-LOAD-005). The weapon and shield remove routines R0853 and R0852 call R0451 with the item weight negated, which adds to +0x8e and recomputes +0x90 (SAV-792, HERO-EQUIP-017). The Shield remove routine subtracts the shield's 0x16-byte block from the modifier object through R0845 or R0847; the weapon remove routine stores no byte of the block (HERO-MODDK-161). In A of SAV-1263, Human 4 carries a worn weapon and +0x8e = 0; the seven Orc_Bow, Goblin_Sling and Goblin_Pike Units the pair lists carry a worn weapon and equal +0x8e and +0x90 (6, 5 and 0x14 by name).

**Inference.** After LOAD the first derive and every remove start from the stored +0x8e and modifier object. A SAV whose +0x8e or modifier object lacks a worn item's contribution gives, after that item's removal, a value below the one the same actor holds after the original's own equip and remove.

**Confidence.** Medium: the chain composes cited claims and HERO-170; no remove after LOAD was observed at run time.

**Unknown.** What made Human 4's +0x8e zero in game0030: that file is not among the original-written saves and not on the machine.

**Amended.** EXP-0810. In the 31 saves the original wrote, all 351 living Humans with worn items hold `+0x8e` equal to the sum of the worn `+0x4a` (`worn.py`). Removing the weapon after LOAD subtracts its weight from `+0x8e` and `+0x90`; the speed changes only when the quotient of load by capacity does. Example: 39 with a sword of 20 becomes 19, load 56 becomes 36, speed 19 stays. Human 4's stored 0 becomes minus the weapon's weight and his speed stays, for his load is below his capacity.

## Sheet rows of a spell-weapon wearer

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-172 | From knowledge level 3 the sheet gives a mage-bit drawable one damage row, the spell damage of its slot-0 weapon element's tags 0x29 and 0x32, and others damage and attack rows from actor fields; no body read has a Weapon +0x80 operand. | High / Medium | ✔ promoted (branch candidate) | [EXP-0600](../experiments/EXP-0600-weapon-spell-display/) |

### HERO-172

Inputs: EXP-0600 windows w06, w07, w08, w09, w10 and e01 in `out/native/`.

- `R0877` skips the block below level 3 (`L16530`, UNIT-145) and tests drawable
  `+0x18c & 2`, the mage bit (`L16531`; ITEM-WEAR-055).
- Mage bit set: with no slot-0 element at `+0x15c`, or a zero entry count, no attack or damage
  row is drawn. Otherwise the spell id is `R0997(0x29)` and the power `R0997(0x32)`, each
  the last operand of that tag or 0 (e01); `R0463` builds a local Spell and `R0625` fills
  it (`L16532..L16533`). When byte `+0xe` plus byte `+0xf` is nonzero the sheet draws label
  `main[23]` (`+0x5c`) and `"%d-%d"` of B and B+S (`L16534`, `L16535`). A `#%s: %d-%d`
  string formatted at `L16536` is destroyed undrawn. No attack row is drawn.
- Mage bit clear: label `main[23]` with `"%d-%d"` of drawable `+0x148` and `+0x148 + +0x149`,
  and label `main[25]` (`+0x64`) with `"%d"` of `+0x146` (`L16537..L16538`).
- The sheet draws no range row from a weapon or a Spell; its drawable reads in w07 include no
  reach or Spell field.
- For a mission or town unit the slot-0 element comes from the server's message stores
  (HERO-APPEAR-054), whose source is the worn Weapon's descriptor stream (ITEM-211): tag 0x29
  is the castSpell Effect's `+0x40` low byte and tag 0x32 its `+0x42` low byte. The
  character-generation fill `R0808` (w06) builds the element itself from a template
  Human's worn Weapon: code, tags 12, 15, 38, 13 with 14, then 0x29 and 0x32 from the first
  kind-41 Effect (`L16116..L16539`), with no marker.
- `+0x146`, `+0x148` and `+0x149` come from actor `+0xa6`, `+0xb4` and `+0xb5` in the
  generation fill (`L16540..L16541`) and from the state projection in a mission
  (SAV-HUMPROJECT-461). The derive `R0280` (w09) and the projection `R0059` (w08)
  have no `[reg+0x80]` operand except the frame slot `[ebp-0x80]` in w09.
- Dependence: the mage bit selects the source; the level gate depends on control (UNIT-145); EN
  and RU share one image and differ only in the `main.txt` labels.

**Confidence.** High for the sheet's branch, sources and formats: complete body read as
instructions. The `+0x80` negative covers the bodies read (w06 to w09) and the operands they
pass. Their callees are not read: the Spell builder `R0463` and fill `R0625`, and the
derive's `R0840`, `R0874`, `R0839` and `R0903`, which feed the non-mage rows. That
none of them reads a Weapon `+0x80` is Medium: the Spell routines take a Spell, not a Weapon,
and the Weapon constructor stores 0 at `+0x80` (ITEM-187), which is inference, not a read. Medium that slot 0 holds the worn Weapon's packer stream for every drawable: the
message stores in `R0509` are named by HERO-APPEAR-054 and were not read here. Medium for a
mage whose weapon has no castSpell Effect: the id-0 behaviour of `R0463` and `R0625` is
not read.

**Unknown.** The EN and RU strings of `main[23]` and `main[25]`. A native screenshot of a
mage's sheet with a Fire Arrow Staff, before and after a LOAD that leaves `+0x80` null, would
settle the player-visible row.

## Open items

1. **The magnitude's provenance** — `effect+0x3c` / `+0x3d` / `+0x40` are read by `HERO-EFFECT-019`
   but not sourced. `Data.bin`'s Magic row carries `affectMin` / `affectMax` / `UsableBy` and a
   per-slot column set, and `SHOP-MAGIC-007`'s enchantment stage builds the effects; neither hop
   was followed.
2. **`target->vt+0x30()`** — the predicate fifteen effect arms and every equip path branch on.
   *Narrowed by EXP-0069*: it is `R0182` (returns 0) on the base actor class and
   `R0183` (returns 1) on both human classes, so it is a constant class discriminator, not
   state; what it is *called* is still unnamed.
3. ~~**Regeneration**~~ — *closed by EXP-0065*: the tick is the actor's `vt+0x14`, `R0654`,
   and the two modifiers enter as percentages of `healthMax × 2` / `manaMax` (`HERO-REGEN-021`).
   What is left of it is narrower: what fills the two periods `actor+0x98` / `actor+0x9e`, what
   `R0547` measures against `0x50`, and what advances `[L00285]`'s counter.
4. **The shape/material factor block** at `element+0x20` — `R0856` multiplies by doubles at
   `+0x38`, `+0x40`, `+0x48`, `+0x50`, `+0x60`, so an item's numbers cannot yet be predicted from
   its template row, which is why `HERO-ARMOUR-018`'s reconciliation is a fit.
5. ~~**The school's skill training**~~ — *closed by EXP-0187*: selection sends opcode `0x40` and
   displays the server price; enabled Train sends opcode `0x3d`, whose purchase raises the selected
   live level and sets its experience to `S(new level) + 1`. The five shipped choices map to slots
   `1,2,4,3,5`, so they cannot select General (`TOWN-GENERAL-107`, `TOWN-GENERAL-108`,
   `HERO-SKILLBUY-076`).
6. **The experience distribution** — `R0810`'s two class arms at `L04498`.
6a. **Both stat sweeps are now on record** and neither found a hop this ledger did not already
    own: `MAGIC-MIND-010` (`disp:88`, 461/235/4) and `MAGIC-SPIRIT-011` (`disp:8a`, 36/13/0). What
    they leave open for *this* ledger is `actor+0x13c`, the byte `Control Spirit` selects a victim
    by, and the blind spot both share — a wholesale actor copy carries no displacement.
7. **The character sheet's display divisors** for load and sight, and `actor+0xa0` — now with a
   sharper case: `R0059` ships `actor+0xb4`/`+0xb5` over the wire raw, so whether the sheet
   prints `[base, base+spread]` is a client question, and settling it closes rather than bounds
   `HERO-ARMOUR-018`'s `УРОН` line.
8. ~~**`typeID 0x13 / 0x15`**~~ — *closed by EXP-0737* (`TAVERN-090`): 16 Humans rows have these types, so
   `HERO-SPEED-008`'s `+10` arm is reached.
9. ~~**`actor+0x12c`**~~ — *closed by EXP-0069* (`HERO-REACH-025`): it is the reach, the ctor
   default is 1 (`L00325`), neither actor streamer writes it, and `R0247` compares it
   against a footprint-adjusted Chebyshev distance. It is also the radius of the one
   auto-acquisition route read so far (`HERO-TARGET-024`).
10. ~~**The `+0xb7`/`+0xb8` damage pair**~~ — *closed by EXP-0069* (`HERO-DMG2-029`): the writer
    is `R0180`'s `attackKind == 1` arm, the component is not gated on the hit roll, no
    absorption touches it, and no shipped class takes that arm. What is left of it is one
    bounded question: whether any **modifier block** sets its offset 0x11 through
    `HERO-MOD-016`'s wholesale fold, which a `disp:` sweep cannot see.
11. ~~**`actor+0x4c` bit 2** — no located writer~~ — *the writer is located by EXP-0133*
    (`HERO-HP-071`): on the placement path `L04439` ORs it in, gated on the streamed `ManaMax`
    column being positive (`L04499`…`L04442`), and the base constructor's `L04452` writes 0.
    So the bit is **derived from the mana column, not authored per row**, and it cannot be set
    independently of mana on that path. What is still Unknown is which way the archetype name runs
    on the **chargen** path, where a different object supplies it (`R0591`), and whether a
    chargen actor can carry the bit with a zero mana maximum. The four consumers are unchanged.
12. **`world+0xa4554`** — the actor list `R0004` scans. Written by the sim world
    constructor, read by fourteen routines; what determines its membership is unread, so
    `HERO-TARGET-024`'s candidate set is bounded only by its radius test.

`HERO-105`..`HERO-111` were allocated to EXP-0209 and are returned unused. The allocation
section in `claims/registry.md` is authoritative.

`HERO-GENERAL-094`..`HERO-GENERAL-095` were allocated to EXP-0187 and are returned unused. The
allocation section in `claims/registry.md` is authoritative.

`HERO-165`..`HERO-166` were allocated to EXP-0519 and are returned unused.

## Network character file

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-213 | Outside phase 2, `R2314` writes the network character file (name format `L17914`): tag `AlCh`, name, flags, the four creation stats; with flag bit 0 clear also 16 Player-scalar bytes, slots and the archive. | High / Medium | ● active (branch candidate, amended) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |
| HERO-214 | Connected, with `L17915` accepting, the client rewrites its file from a character packet (match Medium); `L12802` exports from six direct sites: join, reporter, teardown, actor tick, disconnect, `R2129`. | High / Medium | ● active (branch candidate) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |
| HERO-215 | When a Player's primary hero is torn down, `R0208` adds 1 to `player+0x54`, calls `R0059` (unread), in network mode exports the character, and then sets health -50. | High / Medium | ● active (branch candidate, amended) | [EXP-0652](../experiments/EXP-0652-rom1-mp-solo/) |
| HERO-240 | New Character (last row of the multiplayer character page, close code `0x445`) calls `R1553(0, 0, 0)`: flags 1, class bits from `-female`/`-mage`, name from `-name` or `Unnamed`, stats 25, skill index 1. | High / Medium | ● active | [EXP-0674](../experiments/EXP-0674-rom1-mp-character/) |
| HERO-241 | A new network character is the 140-byte short form with flags 5: name at `+0xc`, class/sex bits at `+0x50`, Body, Reaction, Mind, Spirit at `+0x54..+0x60`, skill index `+0x64`, face `+0x68`; no read field holds a weapon. | High / Medium / Unknown | ● active (amended) | [EXP-0674](../experiments/EXP-0674-rom1-mp-character/) |
| HERO-242 | Main frame `+0x3b8`, copied into file `+0x6c` and matched by the character list, has three `.text` stores: zero-register stores in the constructor and `R1664`, and client message 14's dword `+0xa`. | High / Medium | ● active (amended) | [EXP-0674](../experiments/EXP-0674-rom1-mp-character/) |
| HERO-243 | On join `R0821` sends `0x48` when flags bit 0 is set or the phase `+0x6bc` is 2; otherwise `0xbe` with the stored payload when its count `+0x118` is nonzero, and no character message when the count is 0. | High | ● active | [EXP-0674](../experiments/EXP-0674-rom1-mp-character/) |
| HERO-244 | A short form joins via `0x48` and `R0823`: class bits and face pick the template, stats stay unless over budget (then 25), the skill index gets 10 and its weapon on a hosted map (Medium); name via `Player+0x18`; no field sets money. | High / Medium | ● active | [EXP-0674](../experiments/EXP-0674-rom1-mp-character/) |
| HERO-245 | Empty short-form fields: a stat of 0 stays 0 (`T(0) = 0`), skill index 0 trains General and gives a fighter no weapon (Medium), a class/face byte of 0 gives the suffix `.f5`; a skill index above 5 is stored outside the six slots. | High / Medium / Unknown | ● active | [EXP-0674](../experiments/EXP-0674-rom1-mp-character/) |
| HERO-246 | A long form joins through `0xbe` and `R1378`: the archive gives the hero, 16 payload bytes give `Player+0x38` (money), `+0x48`, `+0x4c`, `+0x54`; a zero import result refuses or builds stats 25, skill index 1, class/face byte 1. | High / Medium | ● active | [EXP-0674](../experiments/EXP-0674-rom1-mp-character/) |
| HERO-247 | Long form: money (`Player+0x38`) and three Player scalars at file `+0x8c`, repeated at the payload start; worn-item entries after twelve slot dwords at `+0x140`; no named field holds experience or carried items (Medium). | High / Medium / Unknown | ● active (amended) | [EXP-0674](../experiments/EXP-0674-rom1-mp-character/) |

### HERO-213

- Caller: the dispatcher row for the detailed creation page calls `R2314(0)` outside phase
  2 (`MENU-169`); the client packet handler calls it with a packet archive (`HERO-214`).
  `obj` is `frame+0x420`.
- `R2314` (`listings/functions.txt`) returns at once in phase 2. When `[L03937]` is
  nonzero it re-reads a registry value; a failed read stores 0 there, shows a message box,
  posts `0x41e` and writes nothing.
- It packs the low bytes of `[frame+0xec]+0x64..+0x70` into `obj+0x8c`. With a null argument (or an
  argument whose `+8` is 0) it stores `obj+0x78 = 100` and `+0x7c = +0x80 = +0x84 = 0`;
  otherwise it copies the archive into `obj+0x110`, clears flag bit 0 of `obj+0x70`, and copies
  four dwords from the argument into `obj+0x78..+0x84`.
- The file name is built by `R2315` from the format at `L17914` (pushed at `L17916`:
  a fixed prefix, the selected index as four zero-padded decimal digits, the character-file
  extension). Write order and sizes:
  tag `0x68436c41` (4); `obj+0x8` (8); `obj+0x10` (32, the name `L16632` reads at file
  `+0xc`); `obj+0x30` (32); flags `obj+0x70` (4, file `+0x4c`); `obj+0x74` (4); `obj+0x90` (28;
  its first four dwords are the creation stats `R0832` stores, `HERO-BUY-003`); `obj+0xac`
  (28). With flag bit 0 set the file ends here.
- With bit 0 clear it continues: `obj+0x78` (56, beginning with the four dwords above); six
  blocks of the second object (`+0xfc` 16, `+0x138` 32, `+0xe4` 16, `+0xf0` 16, `+0x20` 4,
  `+0x24` 4); `obj+0xac` (32); `obj+0x8c` (4); twelve dwords from `+0x15c`, each nonzero one
  followed by `L17917`'s record; the count `obj+0x118` (4) and `2 * count` bytes from
  `obj+0x114`.
- `L17918` deletes network character files (wildcard `L17919`, pushed at `L17920`)
  whose flag has bit 0 set and bit 2 clear; no direct caller was found.
- Campaign comparison: the creation pages are the same frame pages in both phases
  (`MENU-169`); in phase 2 `R2314` returns at once, and its two call sites
  (`listings/refs.txt`, `callto:R2314`) are the creation row and the client handler. Other
  users of the name builder `R2315` were not searched (no `callto:R2315` section).
- The texts at `L17914` and `L17919` were read from the string table in an uncommitted
  pass; the committed listings hold the addresses and the pushes.

**Confidence.** High for the order, the sizes, the branches and the tag. The file calls
`R1453` (mode `0x1001`) and `R2316` were not read; they are taken as create and write from
their arguments (Medium). Medium for every field meaning beyond the name and the stats: the 16
copied bytes match `PARTY-CARRY-005`'s Player-scalar count but their source in the packet was
not read; `obj+0x78 = 100` matches the 100-gold participant value of `PARTY-MONEY-018`. Medium
for who sets flag bit 0: the creation code that does was not read. Medium for the file name's
text (uncommitted string read). Medium that the campaign writes no such file: only the
`R2314` path was read.

**Unknown.** The stored skill and weapon of a new network hero (`HERO-START-039` gives the
phase-2 condition only). Whether a new file holds the 100, 0, 0, 0 that the null-argument
write stores in the object (`obj+0x78..+0x84`): the file holds them only when flag bit 0 is
clear (`TEST byte [EDI],1` at `L17921` jumps to `L17922`), the null-argument arm does not
clear the bit (only the packet arm does, `L17923`..`L17924`), and the bit's setter was
not read. A run of the EN original that creates one network character, with a copy of the new
file (index 0) kept outside the repository and a field read of it, settles both.

**Amends.** `PARTY-CARRY-005` calls the carried form the character file. That holds for the
server's per-profile two-number file; the client's network character file is a second form
with its own header and blocks around the archive.

**Amended.** `HERO-240` names the flag setter: the draft `R1553` stores flags 1, so a new
character's file ends after row 8. `HERO-241` gives the short form's fields: the 28 bytes from
`+0x90` also hold the skill index, the face and the value of main frame `+0x3b8`. `HERO-247`
gives the file offsets of rows 9 to 14: money and the three Player scalars at `+0x8c`, repeated
at the payload start. `ITEM-281` gives row 13's records: item entries of 5 + L bytes.

**Amended.** By `MENU-487`: the fixed prefix of the file name is `game`; the format is `game%04d.chr`.

### HERO-214

- Client: in `R0509` (`L17925..L02957`) the character packet (`+0xa` count, data at
  `+0xe`) becomes a memory archive. Outside phase 2, when connected and `L17915` on
  `+0x9b8` returns nonzero, it calls `R2314` on `frame+0x420` with it (`L17926`).
- Server: `L12802` (`listings/functions.txt`) returns when `player+0x28 != 0` or
  `player+0x34 == 0`. Otherwise it stores `[L00285]` into `player+0x1c`, calls the exporter
  `R1375(player+0x34)` (`PARTY-CARRY-005`), stores the Player's id into packet `L07299`,
  and sends it through `R0217` when `player+0x3e != 0`.
- Callers of `L12802` (`listings/refs.txt`, `callto:L12802`, six sites):
  - join `R0061@L17927`;
  - reporter `R0132@L17928`, in network mode with a primary whose `R0547() >> 4 ==
    0x14`;
  - teardown `R0208@L17929`, in network mode (`HERO-215`);
  - actor tick `R0037@L17930`, on a message with word `+0xe == 0x42` when
    `R2288` on `L12800` is not 4 (when it is 4 the tick stores `[server]` into
    `player+0x50` instead);
  - disconnect `L09306@L17931`, when `server+0x150 == 0` and network mode;
  - `R2129@L17932`, a function that sets the hero's four stats to 10, 10, 10, 1 and
    clears `+0x130` before the call; its role is unread (no caller section for `R2129`).
- The six are the direct calls `EnumRefs callto:L12802` found, none in orphan code; calls
  through a register are outside that search. `R1375` has one direct caller,
  `L12802@L17933`.

**Confidence.** High for the six direct call sites and their gates. Medium for the meanings of
`R0547`'s value `0x14`, of message `0x42` and of `L17915`: none was read. Medium that a
send reaches the client handler above: the packet's id was not matched across the two, so
"the client rewrites its file from each packet the server sends" is Medium.

**Unknown.** How often a running network map writes the file. A run of the EN original that
hosts one map, plays one hero to one level-up, one death and a disconnect, with the file's
write time and size listed after each, settles it.

**Amends.** `PARTY-CARRY-005` names the exporter `R1375` and leaves its timing; this card
gives its six direct call sites.

### HERO-215

- Teardown `R0208` (`listings/ranges.txt`, `L17934..L17935`), reached from the actor
  tick `R0037@L01924`: when `player+0x34` is the torn-down actor, it adds 1 to
  `player+0x54`, calls `R0059(actor, player, 0x80)`, calls `L12802(player)` when
  `[L00285]+0x0c != 0`, and stores -50 into `actor+0x94`.
- `player+0x54` is one of `PARTY-CARRY-005`'s four carried scalars, so the next export carries
  the new count.

**Confidence.** High for the order and the gate. Medium that `player+0x54` counts deaths: only
this increment was read. Medium for what `R0059` does: it was not read. The stored -50 is
above `MISSION-DEFEAT-045`'s -53 gate, so this store alone does not reach that accepter; what
the teardown leads to was not read.

**Unknown.** None beyond `HERO-214`'s run.

**Amends.** None.

**Amended.** By `HERO-286`: `+0x54` counts the deaths of the Player's primary hero. All writers found are the constructor (0), this raise, the character file and LOAD. The medium
premise "only this increment was read" is narrowed: the displacement census of `HERO-286` found no other writer (Medium).

### HERO-240

- The character page's close routine `L19205` (`evidence/n6/listings/w-L19205.txt`; reached
  through the `.rdata` slot `L19206`, `evidence/n6/dwordrefs.tsv`) compares the selected row
  `[[this+0x7c]+0xd0]` with the row count of the character object minus 1 (`L19207`, `jne`
  at `L19208`) and the close code with `0x445` (`L19209`, `jne` at `L19210`). When both
  are equal it calls `R1553(0, 0, 0)` on the character object (`L19211`). The arm `0x425`
  makes the same call (`L11305`, `TEXT-073`).
- `R1553` (`evidence/n2/listings/w-R0592-1.txt`, `w-R0592-2.txt`, read to its `ret 0xc` at
  `L19212`), with `this` = main frame `+0x420`:
  - copies main frame `+0x3b8` into `+0xa8` before any test (`L19213`, `L19214`; `HERO-242`);
  - with a null name argument (`test` at `L19215`, `je` at `L19216`) stores 0 into `+0x74`
    (`L19217`), ORs `0x80` when the command line holds `-female` (`L19218`..`L19219`) and
    `0x40` when it holds `-mage` (`L19220`..`L19221`); the name `+0x10` is the text after
    `-name`, at most 31 bytes, cut at the first space (`L19222`..`L11310`), else `Unnamed`
    (`L11295`, `L11313`..`L11314`); strings in `evidence/n3/cstr.tsv`;
  - stores into `+0x8` the 8-byte result of the import called through `L18230`, or, when it
    returns 0, the dword returned by the import called through `L00849` (`L19223`..`L19224`);
  - appends the name to the list at `+0xcc` and the file index returned by `L19225` to the
    list at `+0xe4`, stores 1 into the flags word `+0x70` (`L19226`) and the last row into the
    selection `+0x10c` (`L19227`);
  - builds a preview drawable when view `+0x3f54` is 0, then calls `R0832(25, 25, 25, 25, 1)`
    (`L19228`..`L19229`): the four stats 25 and skill index 1 (`HERO-BUY-003`).
- With flags bit 2 clear, the page close reaches the pre-create opener `R0909` (`TEXT-073`).

**Confidence.** High for the two tests of `L19205`, the call and every store listed: each is
an instruction of the windows named. Medium that the last row is the row labelled New
Character: the label comes from `MENU-168`'s route capture, not from the code. Medium for the
two imports (their names were not read) and for `L19225` (not read).

**Amends.** `HERO-213`'s Unknown "the bit's setter was not read": `R1553` stores the whole
flags word as 1.

**Amends.** `SAV-1332`: `R1553` is read to its return (`L19212`); the other two routines
named there stay unread.

### HERO-241

- Path from the draft (`HERO-240`) to the file, each step read:
  - pre-create Forward (arm of `R0709`, `L19230`..`L19231`, EXP-0652 committed listing
    `listings/functions.txt`) copies the typed name with an unbounded string copy into main
    frame `+0x430` = object `+0x10`, stores `T[pre+0x1cc] << 6` as a whole dword into `+0x494` =
    object `+0x74` (`L09357`..`L09358`; `T` = {0, 2, 3, 1}, `SESS-HERO-013`), then calls
    `R0591`;
  - `R0591` reloads Body `+0x90`, Reaction `+0x94`, Mind `+0x98`, Spirit `+0x9c` (default 25),
    Skill `+0xa0` (default 1) and Face `+0xa4` (default 1) from the `npc.reg` section chosen by
    `+0x74 & 0xc0` (`HERO-STAT-001`; EXP-0549 committed listing `m27-fn-L04539.txt`);
  - the detailed page writes stats and skill through `R0832` (`HERO-BUY-003`,
    `HERO-CHARGEN-082`);
  - Play ORs 4 into main frame `+0x490` = flags (`L19232`, `L19233`) and, outside phase 2,
    calls `R2314(0)` (`L19234`; `MENU-169`).
- With a null argument `R2314` leaves flags bit 0 as the draft set it, writes rows 1 to 8 of
  `HERO-213` and stops at `L17921`/`L19235`. The file is the short form, 140 bytes:

  | file offset | bytes | source | value for a new character |
  |---|---|---|---|
  | `+0x00` | 4 | tag | `AlCh` |
  | `+0x04` | 8 | `+0x8` | the draft's import value |
  | `+0x0c` | 32 | `+0x10` | the name, NUL-terminated |
  | `+0x2c` | 32 | `+0x30` | no store found on this path; value Unknown |
  | `+0x4c` | 4 | `+0x70` | flags 5 (bit 0 draft, bit 2 Play) |
  | `+0x50` | 4 | `+0x74` | 0 male fighter, `0x80` female fighter, `0xc0` female mage, `0x40` male mage |
  | `+0x54` | 16 | `+0x90..+0x9c` | Body, Reaction, Mind, Spirit (dwords) |
  | `+0x64` | 4 | `+0xa0` | skill index |
  | `+0x68` | 4 | `+0xa4` | face |
  | `+0x6c` | 4 | `+0xa8` | main frame `+0x3b8` (`HERO-242`) |
  | `+0x70` | 28 | `+0xac` | no store found on this path; value Unknown |

- The draft path stores nothing into the object bytes that the writer puts at file
  `+0x2c..+0x4b` and `+0x70..+0x8b` (no store found in the two zones searched); the file holds
  32 and 28 bytes there, values Unknown.
- No read field holds a weapon; the `0x48` message and the hero build take none (`HERO-244`):
  the hero build derives the weapon from the skill index and the class bits (`HERO-START-039`,
  `HERO-192`).
- Stores at `+0x70` and `+0x490` (`evidence/n1/dispstores.tsv`, zones `L09260-L01460` and
  `L19236-L19237`): the census lists 23 stores at `+0x70` in the two zones (and 153 outside
  them) and one at `+0x490`. Three are on the character object by their listing: the draft's
  `L19226`, the packet arm's clear `L19238` and the Play arm's `L19233`. The other 20 were
  not attributed to an object; Medium that none is on it. No store at `+0xa8`/`+0x4c8` other than
  the draft's, and none at `+0x30`/`+0x450` or `+0xac`/`+0x4cc` on the character object, was
  found in those zones (`evidence/n3/dispstores.tsv`).

**Confidence.** High for the order of the path, the file offsets and the values written by
the routines read. Medium that nothing between the draft and Play changes flags bit 0: the
census prints only two zones, 20 of its 23 `+0x70` stores there were not attributed to an
object, and block copies and stores through other displacements are outside it; the reader
`R0592` replaces the flags only when a stored row is selected. Unknown for the values of the
two spans with no store found.

**Unknown.** The bytes at `+0x2c` and `+0x70` of a new file. A run of the EN original that
creates one network character and keeps a copy of `game0000.chr` outside the repository,
compared field by field with this table, settles them and the import value at `+0x04`.

**Amends.** `HERO-213`: the file holds the four stats and also the skill index, the face and
`+0xa8`; for a new character it ends after row 8.

**Amended.** By `PARTY-055`: the constructor `L20297` and the displacement census store nothing into the two spans, and the allocation requests no zeroing, so their values stay Unknown.

### HERO-242

- `.text` displacement census of stores at `+0x3b8` (`evidence/n6/dispstores.tsv`, zone the
  whole code range): three. The main frame constructor tail `R0341` stores `edi`
  (`L19239`), the register it stores into a run of fields set to zero
  (`evidence/n5/listings/w-R0341.txt`). The routine `R1664`, the arm of message `0x441`
  (`L19240`, EXP-0652 `listings/jt.tsv`), stores `ebp` (`L19241`), then repeats a message
  pump and the client dispatcher `R0509` until `+0x3b8` is nonzero (`L19242`, `je` at
  `L19243`) or 15000 ms pass (`L19244`, `ja` at `L19245`), and posts `0x426`.
- The client dispatcher stores the dword at message `+0xa` into `[ebp-0x10]+0x3b8` (`L19246`,
  `evidence/n7/listings/w-R0509-0.txt`) in the arm the switch on message byte `+9` minus 3
  gives selector 11, so message byte 14 (`evidence/n8/switch-rows.tsv`).
- The draft copies this value into file `+0x6c` (`HERO-240`), and the character list keeps only
  files whose `+0x6c` equals it (`MENU-168`).

**Confidence.** High for the three stores and the store at `L19246`. Medium that the
constructor's and `R1664`'s values are 0: the registers were not traced to their loads.
Medium that `[ebp-0x10]` is the main frame: its load is outside the window. The meaning of
message 14 and who sends it are not read.

**Builds on.** `MENU-147` reads `R1664` as the transport acquisition with the 15000 bound and
the `0x426` post; this card adds its `+0x3b8` store (`L19241`); the Unknown of `SESS-101`
about the wait switch stays.

**Unknown.** The value a server sends in message 14. A run of the EN original that opens the
multiplayer page with and without a connection and keeps both new `game*.chr` files settles
the value at `+0x6c` in each case.

**Amended.** `SESSION-386`: the sender is the server's arm of the login, client command 0x0c. The value is the number after "-serverid", 28 if none or 0; an accepted client never gets 0.

### HERO-243

- Inputs: the committed listing of `R0821` (EXP-0652 `listings/ranges.txt`; list of sources in
  `evidence/q2/sources.tsv`).
- `R0821` tests flags bit 0 (`test` of `[esi+0x70]` at `L19247`, `jnz` at `L19248`) and
  compares the phase `+0x6bc` of the frame object with 2 (`L19249`, `jz` at `L19250`). Either
  jump goes to `R0822` (`L03845`), the `0x48` builder (`SESS-HERO-014`).
- With bit 0 clear outside phase 2 it loads the count `+0x118` of the array at `+0x110`
  (`L08711`) and tests it (`L07302`, `jz` at `L19251`). A nonzero count sends `0xbe` through
  `R1377(+0x110)` (`L07301`); a zero count jumps to `L19252`, past both sends, so no
  character message is sent.
- A selected stored row is read into the character object by `R0592`, flags included
  (`HERO-241`; the reader passes `+0x70` and 4 to the read call at `L19253`..`L19254`,
  `evidence/n2/listings/w-R0592-0.txt`). A short form has
  flags 5 and takes `0x48` (through `HERO-241`, Medium). A long form has bit 0 clear
  (`HERO-213`) and takes `0xbe` or nothing.

**Confidence.** High: one routine read whole, each branch an instruction.

**Amends.** `PARTY-CARRY-005`: the `0x48` send is chosen by flags bit 0 or phase 2, not by an
absent payload; with bit 0 clear outside phase 2 and no payload nothing is sent.

**Amends.** `MENU-170`: its arm `0x457` text sends the stored character through `R1377` when
flags bit 0 is clear and else through `R0822`; `R0821` sends `0x48` also in phase 2 and
sends no character message when bit 0 is clear and the count `+0x118` is 0.

### HERO-244

- Inputs: committed listings of `R0823` (EXP-0549 `m47-fn-R0823.txt`); sources in
  `evidence/q2/sources.tsv`.
- Message `0x48` carries file `+0x54`, `+0x58`, `+0x5c`, `+0x60` (Body, Reaction, Mind, Spirit),
  `+0x64` (skill index) as five bytes and one byte of file `+0x68` (face) OR file `+0x50`
  (class/sex bits): `R0822` copies them from main frame `+0x4b0..+0x4c4` and `+0x494`
  (`SESS-HERO-014`), where the reader puts the file's fields (`HERO-241`). File `+0x04`, `+0x2c`,
  `+0x4c`, `+0x6c` and `+0x70` are not in the message.
- `R0823`, with `Player+0x34` zero, picks one of four templates by class bits 6 and 7 and a
  face suffix by the low six bits (`SESS-HERO-014`), then equips the template (`HERO-192`).
- Stats: it stores the four bytes at hero `+0x84`, `+0x86`, `+0x88`, `+0x8a` (`L13983..L19255`)
  unless `140 - ΣT(stat)` is negative (`cmp` at `L03885`, `jl` at `L19256`), which stores 25
  in all four (`L03886..L09377`; `HERO-BUDGET-004`).
- Skill and experience: it calls `R0837(skill index, value)`. The value is 20 only when
  `[L03937] == 2` (`cmp` at `L03887`, `jne` at `L19257`) and `server+0x0c == 0` (`cmp` at
  `L19258`, `jne` at `L19199`), pushed at `L03940`; otherwise 10 (`L03941`).
  `R0837` zeroes slots 1 to 5, stores the value in the indexed slot (`HERO-SKILL-009`) and
  calls `R0899` (`L19259`), which sets each skill's experience to `S(level)` and the total
  to their sum (`HERO-XP-077`): `S(10) = 1593` for the chosen skill. Slot 0 keeps the template's
  level unless the index is 0.
- Items: `R0837` replaces the template weapon with the literal of the slot (`HERO-START-039`,
  `HERO-192`); `server+0x138` adds `PlasmaSword` (`HERO-192`); the `Quest Documents` producer
  `R0993` builds its item only when `server+0x0c == 0` (`PARTY-037`).
- Name: file `+0x0c` reaches main frame `+0x430`, the join packet `+0x16` and `Player+0x18`
  (`HERO-CHARGEN-085`); `R0823` copies `Player+0x18` into hero `+0x80` (`L04511..L04512`).
- Money: no field of the file or of `0x48` sets it. The join's participant factory `R0913`
  stores 100 into `Player+0x38` when it is 0 (`PARTY-MONEY-024`).
- Scope: a `Player` whose `+0x34` is nonzero takes the existing-primary arm (`HERO-DEFEAT-136`)
  and is not built from the file's fields; this card states the build for `+0x34` zero.

**Confidence.** High for the fields carried and the stores of `R0823`. Medium that a
multiplayer hero gets value 10, no `Quest Documents` and money 100: the first two rest on the
reading of `server+0x0c` nonzero as a multiplayer map (Medium in the AI and menu cards), and the
purse value on `PARTY-MONEY-024`, whose join was observed in a campaign, not on a hosted map.

**Unknown.** A native witness. A run of the EN original that hosts a map with the server-save
switch, joins with a stored short form of known stats and skill index, leaves, and decodes the
server's character file (stats, skill slots, worn weapon, the 16 Player bytes) settles the
value, the money and the items.

**Amends.** `HERO-SKILL-009`: the server pair `L03940`/`L03941` pushes 20 only when
`server+0x0c == 0` as well as `[L03937] == 2`.

### HERO-245

- Inputs: the listings of `R0823` and `R0837` (EXP-0519 `bodies.txt`) and the `T(n)`
  annotation of EXP-0063 (`evidence/q2/sources.tsv`).
- Stat 0: `T(n) = trunc(0.349 × 1.15^(n-1) + 0.5)` gives `T(0) = 0`, so four stats of 0 pass the
  budget and the hero keeps 0; `R0823` tests no lower bound (`HERO-BUDGET-004`).
- Skill index 0: `R0837` stores the value in slot 0, `General` (`L03936`; `HERO-SKILL-009`).
  On the value-10 arm (`cmp` with 10 at `L03942`, `jle` at `L19260`), when `R0442`
  returns 0 (`test` at `L19261`, `je` at `L19262`), the slot minus 1 is compared with 4
  (`L19263`, unsigned `ja` at `L19264`); slot 0 and slots above 5 jump to `L19265`, which
  passes 0 to actor `vt+0x3c` (`L19266`). When `R0442` returns nonzero the staff arm runs for
  any slot.
- Skill index above 5: the store `+0xa8 + 2 × index` has no bound (`L19267..L03936`;
  `SAV-899`); index 6 writes `+0xb4`, past the six slots. The creation page supplies only 1 to 5
  (`SAV-934`); a stored file can hold any value.
- A class/face byte of 0 (the packed byte of message `0x48`) gives `.f5` (`SESS-HERO-014`): the
  file's face dword reaches the message as one byte.
- Name: an empty file `+0x0c` gives an empty `Player+0x18`, which `R0823` copies.

**Confidence.** High for the stores and branches named. Medium that `R0442` tests the mage
class (its body was not read; the staff literals sit on its nonzero arm) and that the fighter is
left with no weapon: the template weapon is removed first (`HERO-192`), and what actor
`vt+0x3c` does with 0 was not read. The unarmed fighter is read on the value-10 arm only; the
value-20 arm from `L19268` was not read.

**Unknown.** Whether the join accepts an empty name, and the effect of a skill index above 5. A
run of the EN original that hosts a map and joins with stored files edited to skill index 0, 6
and an empty name, with a save or server file of each hero, settles them.

### HERO-246

- Inputs: committed listings of the server arm (EXP-0249 `route-listings.txt`,
  `L19269..L17244`); sources in `evidence/q2/sources.tsv`.
- Client: a long form with a nonzero payload count sends `0xbe` (`HERO-243`); `R1377` puts the
  payload at packet `+0x0e` and its word count at `+0x0a` (`PARTY-CARRY-005`).
- Server: when its own character file for the participant opens, it reads that file into the
  same packet field and imports it instead (`SESS-102`). The importer `R1378` reads one archive
  graph with one root actor and assigns the payload's first 16 bytes to `Player+0x38` (money),
  `+0x48`, `+0x4c`, `+0x54` (`PARTY-CARRY-005`). The archived Human gives class, sex, stats,
  skills and items; the importer then names it from `Player+0x18`, fills its pools and clears
  its map state (`PARTY-LOSS-006`). A nonzero result is stored at `Player+0x34` (`L17244`).
- A zero result (`cmp` at `L19270`, `jnz` at `L17227` for nonzero) with `server+0x150 == 0`
  (`cmp` at `L19271`, `jnz` at `L19272`) and `server+0x0c` nonzero (`cmp` at `L19273`,
  `jz` at `L19274`) logs a refusal and builds no hero (`SESS-102`). Otherwise it calls `R0823(player, 25, 25, 25, 25, 1, 1)` (`L19275..L03851`):
  stats 25, skill index 1 and class/face byte 1 (no mage bit, no female bit, face 1).
- Money: the stored dword replaces the join's value, so a stored 0 gives 0.

**Confidence.** High for the client choice, the importer's stores and the fallback arguments,
each an instruction. Medium for "replaces the join's value": it assumes the join's factory runs
before the `0xbe` arm, which the client order (`HERO-CHARGEN-085`) supports but no server listing
of both was read. The meanings of `+0x48`, `+0x4c`, `+0x54` are not read (`HERO-215` adds 1 to
`+0x54` when the primary hero is torn down).

**Unknown.** A native witness of the refusal and the fallback. A run of the EN original that
hosts a map without the server-save switch and joins with a long form whose archive is cut
short settles which branch a corrupt file takes.

**Amends.** `SESS-102`: the fallback call passes skill index 1 and class/face byte 1 besides the
four values 25.

### HERO-247

- Inputs: the committed listing of `R2314` (EXP-0652 `listings/functions.txt`), the reader
  windows `evidence/n2/listings/w-R0592-0.txt` and `w-R0592-1.txt`, and `evidence/n9`.
- Called with a payload array (data `+4`, count `+8`) that is not null (`cmp` at `L19276`, `jz`
  at `L19277`) and not empty (`cmp` at `L19278`, then `cmp` at `L19279`, `jnz` at
  `L19280`), the writer copies it into the array at `+0x110` (`L19281`), clears flags bit 0 (`L17924..L19238`) and copies the
  payload's first four dwords into `+0x78`, `+0x7c`, `+0x80`, `+0x84` (`L19282..L19283`).
  Without one it stores 100, 0, 0, 0 there (`L19284..L19283`).
- File offsets of the rows written when bit 0 is clear (`L19285..L19286`), after the 140
  bytes of the short form:

  | file | bytes | source |
  |---|---|---|
  | `+0x8c` | 4 | `+0x78`: money, `Player+0x38` (`PARTY-CARRY-005` order) |
  | `+0x90`, `+0x94`, `+0x98` | 4 each | `+0x7c`, `+0x80`, `+0x84`: `Player+0x48`, `+0x4c`, `+0x54` |
  | `+0x9c` | 4 | `+0x88` (unread) |
  | `+0xa0` | 4 | `+0x8c`: four low bytes of `[frame+0xec]+0x64..+0x70` (`L19287..L19288`) |
  | `+0xa4` | 28 | `+0x90..+0xab`: the creation fields of file `+0x54..+0x6f` again (`HERO-241`) |
  | `+0xc0` | 4 | `+0xac` |
  | `+0xc4` | 88 | drawable `[[frame+0xd0]+0x3f54]` `+0xfc` (16), `+0x138` (32), `+0xe4` (16), `+0xf0` (16), `+0x20` (4), `+0x24` (4) |
  | `+0x11c` | 32 | `+0xac..+0xcb` |
  | `+0x13c` | 4 | `+0x8c` |
  | `+0x140` | 48 | the twelve slot dwords of drawable `+0x15c`, written raw (`L19289..L19290`) |
  | `+0x170` | 5 + L per entry | one item entry per nonzero slot dword (`ITEM-281`) |
  | next | 4 | payload count `+0x118`, in words |
  | next | 2 × count | payload `+0x114`: 16 Player bytes, then the compressed archive (`PARTY-CARRY-005`) |

- The reader `R0592` reads the twelve dwords (`L19291..L19201`) and, for each nonzero
  one (`cmp` at `L19203`, `je` at `L19292` for zero), builds a new slot object and reads an
  entry (`L19293..L19204`), so a stored dword only marks a slot as occupied.
- Gold is the dword at `+0x8c` and the payload's first dword. Experience is the archived Human's
  total `+0x130` and per-skill dwords `+0x1cc + 4i`, with levels at `+0xa8` (`SAV-HEROXP-063`,
  `SAV-HEROSKILL-064`). Items are the archived Human's inventory `+0x7c`, worn references and
  Spellbook (`SAV-CARRY-050`); the entries at `+0x170` copy only the worn items shown on the
  figure (`HERO-APPEAR-047`, `ITEM-281`).
- No named field of the file holds experience or the carried items, which are in the
  compressed archive (Medium); the unread spans of this table (`+0x9c`, `+0xa0`, `+0xc0`,
  `+0xc4..+0x11b`, `+0x11c..+0x13b`, `+0x13c`) are not excluded as holders.

**Confidence.** High for the sequence of pushed sizes and addresses; Medium that `R2316` and
the file slots `+0x40`, `+0x3c` write and read the pushed number of bytes: the callees are unread
and are taken from their argument shape, as in `HERO-213`. The offsets follow from the pushed
sizes of one routine read whole. Medium for gold at both places: it rests on the copy order and
on `PARTY-CARRY-005`'s 16-byte block. Medium for experience and items inside the archive: the
archive is one `WriteObject` of the hero (`PARTY-CARRY-005`), and no stored file was decoded.

**Unknown.** The meanings of `+0x88`, the drawable blocks and the span `+0xac..+0xcb`. A run of
the EN original that hosts a map, joins, gains gold and experience, leaves, and keeps the long
`game*.chr` outside the repository settles them: compare `+0x8c` with the gold shown, and the
decompressed archive's experience with the character page.

**Amends.** `HERO-213`: file offsets of rows 9 to 14; the 16 Player bytes are stored twice.

**Amended.** `MENU-555`: the character page shows file `+0x90`, `+0x94` and `+0x98` as monsters killed, players killed and deaths.

## Route observation: hero creation

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-ROUTE-181 | In EN, New Game plays a movie that ends without input and opens pre-create with a tip; hovers name the four portraits, the three levels EASY, MEDIUM, HARD, the amulet RETURN TO MAIN MENU and the OK CONTINUE. | High | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |
| HERO-ROUTE-182 | With the opening pre-create values, the EN detailed page shows a male fighter, Body 41, Agility 35, Mind 20, Spirit 15, pool 0, Blade 10; Reset sets every statistic to 25 and the pool to 100 and keeps the weapon skill. | High / Medium | ● active | [EXP-0625](../experiments/EXP-0625-rom1-route/) |

### HERO-ROUTE-181

One EN run, `-1024`, page origin (192,144). Catalogue steps `N01`..`N06`, `R01`..`R11`,
`K01`..`K09`, `A01`..`A03`.

- New Game starts a movie; about 24 s after the click, with no input, pre-create shows. The
  same happens on a second New Game in the same process (`A02`).
- Pre-create opens with a tip popup at the top right (a SHOW TIPS NEXT TIME check box, checked,
  and CLOSE) and the four portraits cycling a highlight (`TOWN-519`). The name field reads
  Danath with a caret.
- Hover tooltips, at the pointer: portrait 0 MALE FIGHTER, 1 FEMALE FIGHTER, 2 FEMALE MAGE,
  3 MALE MAGE; level 0 EASY, 1 MEDIUM, 2 HARD; amulet RETURN TO MAIN MENU; OK CONTINUE.
  Region codes are `TOWN-520`'s.
- A portrait click draws it chosen and replaces the name: 1 Naira, 2 Reniesta, 3 Fergard,
  0 Danath. A level click draws that level lit and the previous one at rest; the lit level
  stays with the pointer off the page.
- The amulet click returns to the main menu with no question.

**Unknown.** Which level the opening state holds: no level is drawn lit on opening, and none
was read from memory. Typing into the name field was not tested.

### HERO-ROUTE-182

Catalogue steps `D01`, `E01`..`E12`, `F01`..`F06`, `A04`..`A05`.

- CONTINUE with no portrait or level clicked opens the detailed page for a male fighter
  named Danath. The sheet reads Health 130/130, Mana 0/0, Dmg 9-14, Attack 50, Absorb 0,
  Defense 17, Blade 10 and every other weapon skill 0, every resistance 7, Weight 0.0,
  XP 0, Sight 6.1, Speed 19. A second pass from a fresh New Game gives the same page (`A04`;
  only a caption area differs).
- Tooltips: Body + shows -15, Body - shows +12, the pool readout FREE POOL. Accept, Reset and
  Back brighten their captions and show no tooltip; the five weapon pictures show none.
- Body - makes Body 40, pool 12, Health 123/123, Attack 49; Body + restores 41 and pool 0 and
  draws every + disabled. A click on the bow picture moves the 10 points from Blade to
  Shooting (Dmg 7-11, Attack 55). Reset sets every statistic to 25 and the pool to 100 and
  keeps Shooting 10 (Health 60/60, Dmg 5-7, Attack 44, Defense 14; resistances 12, 12, 12,
  12, 10), as `MENU-139` and `HERO-CHARGEN-082` read. Back returns to pre-create with the tip
  shown again.
- The page opens with its own tip popup at the bottom centre; its CLOSE closes it.

**Confidence.** High for the layout, the controls and the behaviours (which buttons change
which statistic, the tooltips, Reset). Medium for the small-font digit values: they were read
by eye from the 1:1 captures and not re-read in a zoomed crop.

**Unknown.** The axe, mace and spear pictures' hit areas: one click at (512,292) on the axe
changed nothing.

## The class a projectile and a cast read

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-187 | The unit shot R0603 and the cast producer R0620 take a hero's class only from the client drawable's 32-bit +0x20; the server keeps its own typeID at actor+0xe, which neither origin window reads. | High | ✔ promoted (branch candidate) | [EXP-0630](../experiments/EXP-0630-hero-class-read/) |
| HERO-188 | On a CUnit drawable +0x20 is written at creation (L02143), by the hero-range force (L03169), by the 17 arms of R0551, by the virtual init L17134 and by the base copy L17135; the image-wide store census is unreduced. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0630](../experiments/EXP-0630-hero-class-read/) |
| HERO-189 | A weapon put on, taken off or dropped by the item-move command sends an equipment message in that command; the class first changes when the client handles it, and a later producer reads it; whether one runs before that handling is Unknown. | High / Medium / Unknown | ✔ promoted (branch candidate, amended) | [EXP-0630](../experiments/EXP-0630-hero-class-read/) |
| HERO-190 | Outside action 6, an empty weapon slot derives `unarmed`: class 1, 2 with a shield, 23 for a mage without a shield; R0551 skips every store when the body name is unchanged, and a name no arm matches keeps the class held before. | High | ✔ promoted (branch candidate) | [EXP-0630](../experiments/EXP-0630-hero-class-read/) |
| HERO-191 | A hero's drawable taking the stage 0→1 or 1→1 arm holds 1 or 24 (mage) while its action stays 6, whatever its items; after LOAD a hero dead at stage 1 does too, one at stage 2 to 4 gets no action 6 and derives from its body's slots. | High / Medium | ✔ promoted (branch candidate) | [EXP-0630](../experiments/EXP-0630-hero-class-read/) |

### HERO-187

- Unit shot `R0603` (shooter in `edi`): `L13450`, `L17136` and `L17137` load
  `dword [edi+0x20]` and index the class array `[L02113]` with it, for the picture
  (`class+0xd4`) and the two ShootOffset coordinates (`class+0xec`, minus `class+0x34`/`+0x38`).
- Cast producer `R0620` (caster in `ebp`): `L17138`, `L17139` and `L17140` load
  `dword [ebp+0x20]` into the same array for the ShootOffset branch and the Selection fallback
  (MAGIC-261).
- Both windows read only the shooter's `+0x08`/`+0x0c` or `+0x58`/`+0x5c`, `+0x6c`, `+0xa4` and
  `+0x20`: no equipment slot, no flag word and no field of the simulation actor. `CProjectile`
  and both producers are client objects (SAV-1129); the producers have no direct call site and
  are reached through CUnit and CAirUnit vtable slots `+0x58`/`+0x5c` (MAGIC-CASTSPAWN-033).
- The simulation actor's `typeID` at `actor+0xe` (ANIM-106, HERO-CLASS-013) reaches the client
  only in the creation store of HERO-188. A player hero's `typeID` is `0x21..0x24`, which names
  no `units.reg` class (HERO-APPEAR-041); the drawn class is the derived `+0x20`.

**Confidence.** High: six named loads in two windows listed whole, with no other class source.

### HERO-188

- Creation (`R0509`, field-masked state arm). A drawable found by id skips to `L16032`, and
  `L17141` then skips the class block, so `L02143` (wire class `[L03223]`), the force
  `R0590` (`L03117`) and the derive `R0551` (`L03209`) run only for a drawable the arm
  has just constructed. `R0590` has this one call site.
- Force. For an id in `[0x20,0x40)` `R0590` stores `id-0x21` at `L03168` and `1` at
  `L03169`, and sets `+0x18c` bits 0 and 3 plus the class and sex bits (HERO-APPEAR-041).
- Derive. `R0551` stores immediates at 17 sites `L17142`..`L17143` (HERO-APPEAR-042). Its
  10 call sites: `L03209`; `L03210`, `L03211` and `L03212` in the life-state switch on
  `+0x15a` (HERO-191); `L03213` (arm `0x9c`) and `L03214` (arm `0x76`), each after the
  twelve slots at `+0x15c` are rebuilt; `L17144`, `L17145`, `L17146` and `L17147` in
  character-screen routines on their own drawables.
- Virtual init `L17134` stores an argument; `R0664` is CUnit and CAirUnit slot `+0x54`
  (dwords at `L17148`, `L17149`) with no direct call. The drawable base copy constructor
  `R2159` copies `+0x20` at `L17135`; its CUnit-family caller `R0595` has one call site,
  `L02805`.
- Census (`probe.py sweep`, Capstone linear sweep of every executable section): 1665 stores whose
  operand covers any byte `0x1d..0x23`, widths 1, 2 and 4; 401 have a base other than `esp` or
  `ebp`. In the bands `L17150..L17151`, `L17152..L17153`, `L17154..L17155` and
  `L17156..L01461`, the 39 hits with a base other than `esp` are the writers above, two
  stores at `+0x1c` and one byte at `+0x1e` that do not reach `+0x20`, five picture stores into
  new `CProjectile` records (`L03226`, `L03015`, `L03017`, `L13662`, `L05372`), one
  into a `0x138`-byte object (`L03224`), a bitmap pointer (`L17157`), the character screen's
  own `L17158`/`L17159`, and five in one dispatcher arm: `L17160`/`L04893` store
  `msg+0xd`, capped at 5, into `+0x20` of a drawable found in the id hash at world `+0x9b8`, and
  `L04898` (the initialiser `R1015`, called once at `L04897`), `L17161` and `L04895`
  do the same for a drawable that arm sets up.

**Confidence.** High for the named writers, their call sites and the new-drawable gate. Medium
for completeness: the arm at `L17160` writes `+0x20` of a drawable taken from the same hash
the creation arm fills, and its object family was not established; the 1543 stores outside
the bands and the 83 `esp`-based stores inside them were not each classified, 971 `REP MOVS`
sites were not classified, and callers of the vtable slot `+0x54` were not enumerated.

**Unknown.** Which opcode reaches the arm at `L17160` and whether its drawable can be a CUnit
hero (settle by tracing the server sender of that opcode); who calls `R0664` through slot
`+0x54` and with what value (settle by enumerating register-based `+0x54` calls whose object is
a CUnit); who calls `L17162` (settle by a caller search for `L17162`, including vtable
dwords). Two further CUnit constructions, a static
object (`L02806`) and `L02808`, are followed by no force or derive call.

**Amended.** `HERO-329` answers the three Unknowns: the arm at `L17160` is that of kind 0x7a and holds sacks; `R0664` is called at `L25199` and `L25200` with the value 1; `L17162` is a jump to the destructor, and the copy routine is `R0596`, which has no caller.

### HERO-189

- Server. The item-move arm of the command handler `R0061` (`L17163`..`L03270`) clears a
  local mask and `actor+0x150`. Source byte `msg+0xc == 1` takes the item off the actor's own
  body through `vt+0x40` from slot `msg+0xe + 1` (1 `+0x74`, 2 `+0x78`, 3..12
  `+0x198 + 4*slot`) and sets bit `0x80` (`L17164`); destination `msg+0xd == 1` puts it on
  through `vt+0x38` and sets `0x208080` (`L17165`). Destinations 2 (sack), 4 (another
  container) and 3 (the ground) add `0xa08000` or `0x208000`. One serializer call then sends
  `local | actor+0x150` to every player (`L03270`); a move that yields no item exits first.
- The Armor, Shield and Weapon attach and removal routines OR `0x0c00` or `0x0700` into
  `actor+0x150` (`L17166`, `L17167`, `L17168`, `L17169`, `L17170`, `L17171`) and
  never `0x80`.
- Serializer `R0059` sends the field message at `L03237` and only then calls the equipment
  sender at `L03240` (bit `0x80`), which sends `0x76` for a `typeID` in `[0x21,0x40)` or to the
  owner, else `0x9c` (HERO-APPEAR-044, HERO-APPEAR-047).
- Client. Arm `0x9c` looks the drawable up and returns when it is absent (`L17172`); arms
  `0x9c` and `0x76` rebuild the slots, set `+0x18c` bit 3 and call `R0551` (`L03213`,
  `L03214`). Among the writers HERO-188 names, that call is the first write of the new class. The shot and the cast producer read `+0x20`
  at their ShootDelay tick (HERO-187, MAGIC-CASTSPAWN-033), so a shot or cast whose producer
  runs after that call uses the new class, also when its attack or cast began before.

**Confidence.** High for the arm's branches, the mask bits, the send order and the client call
sites, read as listings. Medium for "first": it rests on the writer census of HERO-188, whose
arm at `L17160` is open. Unknown for the interval: the delivery of a queued message to the
client dispatcher was not read, so whether a producer can run between the command and the
client arm is open.

**Unknown.** The delivery latency of the server message queue, and other senders of bit `0x80`
outside the 51 direct serializer call sites (`0x80` alone at `L03277`, `-1`, and the
register masks at `L03270`, `L03249` and the four in `R0674`). Settle the interval with
the original: a bow-armed hero (archer class 14) ordered to shoot, a sword put on during the
wind-up, recording the saved `Prj` start point against MAGIC-263's archer and sword deltas.

**Amended.** By `MISSION-108`: on the local path the command, the actor walk, the flush and the client dequeue run in that order within one timer step (0 ticks); the socket path and whether a production reads the written fields stay Unknown.

### HERO-190

- Empty slot. `L17173` loads slot 0 (`+0x15c`); when it is null the index pushed is the 0 of
  `L17174`, `heropicture` entry 0, `unarmed`. A non-null slot 1 (`+0x160`) appends `_`. Only an
  exact `unarmed` with `+0x18c` bit 1 (mage) becomes `mage` (`L04258`..`L17175`). The chain
  maps `unarmed` to 1, `unarmed_` to 2 and `mage` to 23 (HERO-APPEAR-042), so a mage with an empty
  weapon slot and a shield gets 2. The value derives from slot 0 being empty, the presence of
  slot 1 and the mage bit; the SAV and the server `typeID` are not read.
- Early exit. The name is compared with the cache `+0x19c` (`L17176`..`L17177`). A mage
  exits on an equal name; a fighter also needs slot 7 (`+0x178`) present exactly when
  `+0x1ac != -1`. Equal means `L04246` jumps to `L03172`, the epilogue, before any store.
- No default. The 17 arms are the only `+0x20` stores in `R0551`
  (`sweep-20.txt`). A name no arm matches leaves `+0x20` as it was: on the first equipment
  message after creation that is 1 for a fighter and 23 for a mage; later it is the class held
  before the message.
- Creation. A new drawable has empty slots (`L17178`), an empty cache (`L17179`) and action 0
  (`L02485`), so its creation derive builds `unarmed` or `mage` and stores 1 (`L17142`) or 23
  (`L17143`). An unmatched name first arises on an equipment message. This narrows ANIM-107's
  unmatched-name clause.

**Confidence.** High: the gate, the null branch, the cache test and the store population of the
routine are named instructions in its listing.

### HERO-191

- Stage. The client state arm saves the old stage `+0x15a` to `[ebp-0xc8]` (`L02542`,
  `L02763`) and, under message mask bit 8, stores the new one (`L02541`); the sender writes the
  server stage `+0x13c` under the same mask bit (`L17133`).
- Client. The life-state switch on the new `+0x15a` (table `L02543`, six entries) sends 1 to
  `L16036`. Its branch for old stage 0 (`L17180`) and its branch for old stage 1 (`L17181`)
  set action `+0x84 = 6` (`L17128`, `L17129`), call slot `+0x68` (`R0575`) with 3 or 2 and
  call `R0551`. With action 6 the derive copies `unarmed` for a fighter or `mage_st` for a mage
  (`L04231`..`L17182`) and reads no slot, so the class is 1 or 24 (HERO-APPEAR-042,
  MAGIC-262). Entry 0, when the old stage is non-zero, sets action 0 and, for a hero (`+0x18c`
  bit 0), calls the derive (`L07732`, `L17127`, `L03210`). Entries 2, 3 and 4 go to
  `L02767`, which may bump a counter, stores `+0x80 = -1` and, when `+0x7c` is set, calls
  `vt+0x14` and `R0082`; it stores no `+0x84` and calls no `R0551`
  (`L02767`..`L17183`).
- While the action stays 6 a later derive builds the same name: the cache exit of HERO-190, or
  the same arm when the armour presence changed. Items leaving the body do not move the class.
- Server. The item-move arm sets `0x80` only for the acting actor's own body (HERO-189), so taking
  an item out of another body sends no equipment message for that body from this arm.
- Teardown. Routine `R0208` (one call site, `L01924`) moves the shield `+0x78` into the sack
  `+0x7c` unconditionally and the weapon `+0x74` only when its definition parameter 15 is
  non-zero (`L17184`..`L17185`), and sends `0x80` alone only to the owner whose `+0x34` is
  this actor (`L17186`..`L03277`). A body past the teardown (stage 2 to 4, HERO-DEATH-026)
  can therefore still hold its weapon.
- LOAD. The SAV loader `R0099` constructs `CProjectile` records and no CUnit drawable (the six
  `R0593` call sites are `L02806`, `L02807`, `L02808`, `L02802`, `L02809`,
  `L02810`). A loaded hero's drawable is built by the creation arm: the wire `typeID`, the force
  to 1, the derive over empty slots, then the life-state switch with old stage 0 (`L10347`). The
  session-entry join sends every dead actor below stage 5 with mask `-1` (SAV-1118), and the
  field message precedes the equipment message (`L03237`, `L03240`). At stage 1 the 0→1
  branch sets action 6. At stage 2 to 4 `L02767` sets no action, the action stays the 0 of the
  base constructor (`L02485`), and arm `0x76` derives from slot 0 and slot 1 (`L03214`). The
  SAV holds `typeID` at `actor+0xe` (ANIM-106) and no drawn class.
- In play, the 0→1 branch sets action 6 and the 1→2 transition leaves it alone, so a body that
  died in the session keeps 1 or 24 at stages 2 to 4 unless a `+0x84` writer not read here runs.

**Confidence.** High for the arms and the table: the switch entries and their old-stage tests,
the action-6 stores, the forced names, the new drawable's stage, cache and action, and the
loader's constructor population. Medium for LOAD: the entry send's mask is SAV-1118's, the
client stage byte `[L02532]` is taken to be the server stage the sender writes under mask
bit 8, and other `+0x84` writers were not enumerated.

**Unknown.** Settle with the original: LOAD a SAV with a dead party hero at stage 1 and one at
stage 2 to 4 whose body still holds a weapon with parameter 15 zero; record `+0x15a`, `+0x84` and
`+0x20` of each client drawable.

## A generated hero's worn spell weapon

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-192 | With no hero at `Player+0x34`, `R0823` builds its Human by template equip, then `R0837` removes and deletes that Weapon and wears a literal one; only the four mage staffs carry castSpell, so a mage starts with a Fire_Arrow Spell. | High / Medium | ✔ promoted (branch candidate) | [EXP-0631](../experiments/EXP-0631-spell-weapon-builders/) |

### HERO-192

Inputs: EXP-0631 windows w05 to w07, w15, w17 to w19, w47 and w49 to w51 in `out/native/`.

- `R0823`, read whole, builds nothing when `Player+0x34` is nonzero: it returns that
  hero (`L07351`, `L13992`, `L13993`; PARTY-037). On the arm taken when `Player+0x34` is 0
  (`L09370` onward) it names the Human `PC_Danath`, `PC_Naira`, `PC_Fergard` or
  `PC_Reniesta` plus a face suffix (SESS-HERO-014) and calls `R0497(name, 1, 0)`. Template
  equip of cell 0 runs (ITEM-203): for `PC_Fergard` and `PC_Reniesta` it builds a Fire_Arrow Spell
  at Weapon `+0x80` (ITEM-241); the `PC_Danath` and `PC_Naira` weapons carry no `castSpell`, so
  equip leaves the constructor's 0.
- It then calls `R0837`, read whole. That routine first passes the worn Weapon
  `actor+0x74` to `actor vt+0x40`; Human `vt+0x40` (`R0934`) calls Weapon removal, which deletes
  the Spell and stores `+0x80 = 0` (`L04889`). It deletes the returned Weapon through `vt+4`.
- It builds one Weapon by `R0665` from one of 14 literals (HERO-START-039) and passes it to
  `actor vt+0x3c`, which reaches Weapon equip. The four staff literals carry
  `castSpell=Fire_Arrow:10` (value 10) or `:20` (value 20); the other ten literals carry no tail,
  so those Weapons keep `+0x80 = 0`.
- When `[server+0x138] != 0`, `R0823` builds a Weapon `PlasmaSword` (`L17225`, no
  tail) and passes it to `actor vt+0x3c` (`L17226`). Equip removes the staff (its Spell deleted,
  `+0x80 = 0`), and Human `vt+0x3c` appends it to the pack.
- `R0823` is reached from the `0x48` arm (SESS-HERO-014) and from the `0xbe` carry arm,
  there only after the importer returned 0 (`L17227`; ITEM-244). The client routine
  `R0808` selects one of four construction arms by a jump table on `[ebp+0x74] & 0xc0`
  (`L17228..L17229`), runs `R0497` once in the arm taken and `R0837` once (`L17230`);
  that Human is not the server's hero.

**Confidence.** High for the order of the builds and their values: both routines and the
literals are read whole. Medium for the first frame of the first mission, if the player does not equip or remove the
weapon in town (out of frame, ITEM-SPELLMOVE-132): no read routine writes the reference in
between (ITEM-242, ITEM-244), with the grades those cards give.

**Unknown.** `PlasmaSword`'s own `+0x80`; settled by reading its Weapons row for a kind-41 Effect
and by finding what sets `server+0x138`. A native witness. Settled by an owner run: create a mage in a new campaign, SAVE on
the first mission's first frame, and decode the worn staff's `+0x80` (a Spell reference with the
Fire_Arrow id).

## Own weight of a Human the map places

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-194 | A Human the map places starts `+0x8e` = 0 in Unit init; each equip adds the worn item's `+0x4a` through `R0451` after storing the slot and each removal subtracts it, so its first STORE holds the worn items' sum. | High / Medium | ✔ promoted (branch candidate, amended) | [EXP-0634](../experiments/EXP-0634-sav-town-fields/), [EXP-0810](../experiments/EXP-0810-runs-1b/EXP-0810.md) |

### HERO-194

- Writers: the non-stack write census at `+0x8b..+0x8f` over the seeded decode of every
  committed function entry holds 111 rows. Word `+0x8e` is written by Unit init `R0160`
  (`L08713`, 0) and the helper `R0451` (`L08720`). LOAD forms the address of `+0x8e`
  at `L08728` (`add ecx, 0x8e`); that row is the only `add` or `lea` with displacement
  `0x8d` or `0x8e` in `400000..L17271`, and the 68 `0x8c` rows in `q1-addr-takers.tsv`
  include the three in the Unit serializers (`L17272`, `L17273`, `L17274`), each of
  which passes the `+0x8c` address to one call and forms the next field's address next.
  A block copy, or an address built from another register, is outside the scan. The dword
  `+0x8c` stores belong to other objects: client
  code below `L17275`, the object `R0431` builds, the mover `R1336`, the map reader
  `R0478`, three routines with no caller or dword reference (`R0523`, `R0504`,
  `R0524`) and library code. No byte store hits `+0x8d` or `+0x8f`.
- The helper's 13 direct call sites: equip pushes the item's `+0x4a` (Armor `L17276`, Shield
  `L17277`, Weapon `L17278`); removal pushes it negated (`L17279`, `L17280`,
  `L17281`); seven sites push 0 (`L16593`, `L04617`, `L08210`, `L17282`, pickup
  `L17215`, `L08233`, `L17283`).
- Order: Human constructor `R0497` → Humanoid `R0902` → Unit `R0901` → `R0185` →
  `R0160`, so `+0x8e` = 0. Then `R0497` installs vtable `L00003` and calls `R0656`,
  whose template-cell loop reaches each item's equip slot `vt+0x38` (`ITEM-HUMEQ-030`).
- Each equip stores the slot first (Weapon `+0x74` `L04707`, Shield `+0x78` `L04708`, Armor
  `+0x198+4*slot` `L04720`), after calling the displaced item's removal `vt+0x3c` when the
  slot is occupied (`L17284`, `L17285`, `L04719`), and then calls the helper.
- Map items: `R0461` gives a type-8 record attached to a unit with a nonzero equip
  selector to actor `vt+0x3c` (`L04684`), which equips; otherwise `R0929` adds it to the
  pack, which leaves `+0x8e` unchanged. The spawner `R0151` passes `flags&0x80` as the
  third constructor argument; template equip runs only when it is 0 and the name does not
  start with `Hero` (`ALM-FLAGPATH-109`, `ITEM-203`).
- The derive `R0280` does not write `+0x8e` (`SAV-792`). EN and RU `rom.exe` are one image.

**Confidence.** High for the writer census, the call arguments and the construction order.
Medium that every worn item reaches its slot through an equip routine:
`q1-slot-writes.tsv` holds the 46 non-stack writes at `+0x74`, `+0x78` and `+0x198` over
`L17286..L00552`. The actor-class rows are Unit init (`R0185`), the destructor-side zeros
(`R1136`), the three equip and three removal routines, the name init `R0184` (its
`[+0x158]+0x78+4*n` store goes into the object behind `+0x158`, not a worn slot) and the
zero stores in `R0876` and `R0982`. The other rows lie in client routines, the shop
class (`L17287`, `R1499`, `L17288`, `R1498`) and stores of a flag or a word array
into other objects (`L17289`, `L17290`, `L17291`, `L17292`, `L17293`); those classes
were placed by reading the store forms and are not a committed table. A block copy is
outside the census.

**Amended.** EXP-0810. The comparison is made: in the 31 saves the original wrote, 351 of 351 living Humans with worn items hold `+0x8e` equal to the sum of the worn items' `+0x4a`; 48 without worn items hold 0 (`worn.py`). High.

## Phases of a blow, a hand cast and an item cast

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-196 | Blow (state 3) and cast (0xd unit, 0xe cell) run in one routine, `R0037` arm `L00005`, on one phase byte 0, 5, 7, 0 and one countdown `+0x6c`; branches differ in admission, wind-up term, release and recovery term. | High / Medium | ● active (branch candidate) | [EXP-0645](../experiments/EXP-0645-rom1-phases-guard/EXP-0645.md) |
| HERO-197 | A blow's wind-up adds `(d*256+128) IDIV 200` actor ticks when `d` from `R0247` exceeds 1, else 0: d = 2..10 add 3, 4, 5, 7, 8, 9, 10, 12, 13. A hand cast adds none; an item cast diverted at the phase-5 zero keeps it. | High / Medium | ● active (branch candidate) | [EXP-0645](../experiments/EXP-0645-rom1-phases-guard/EXP-0645.md) |
| HERO-198 | Damage and spell release happen at the phase-5 zero, the end of the wind-up; phase 7 and the recovery countdown are stored at `L05340` on every path out of it, so a blow that fails the strike's reach recheck pays the full recovery. | High | ● active (branch candidate) | [EXP-0645](../experiments/EXP-0645-rom1-phases-guard/EXP-0645.md) |
| HERO-199 | Nominal repeat intervals (EN = RU in charge, relax, penalty): Orc_Sword and Man_Sword 13-16 actor ticks, Goblin_Pike 12-15, Goblin_Sling 27-30 plus distance term, Ogre 20-23, Catapult 42-45; staff casts 14-20; hand casts 18-21 to 45-48. | Medium | ● active (branch candidate) | [EXP-0645](../experiments/EXP-0645-rom1-phases-guard/EXP-0645.md) |

### HERO-196

- Body: EXP-0234 `listings.txt`, `R0037`. The arm `L00005` serves states 3, 0xd and
  0xe and switches on the phase byte (`L00005`..`L04574`): phase 0 to `L16037`, phase 5
  to `L13484`, phase 7 to `L04543`.
- Phase 0, state 3. When the worn weapon `+0x74` is set, its Spell is nonzero (`R0408`,
  item `+0x80`) and the actor is a mage (`R0442`, `actor+0x4c & 4`), the arm stores
  `+0x64` = that Spell, `+0x68` = the weapon and state 0xd (`L17629`..`L13664`): the item
  cast. Otherwise it calls the swing start `R0245(actor, target, &extra)` (`L05237`)
  and stores completion `+0x136` = 0, phase 5 and `+0x6c` = byte `+0x134` (charge) + extra
  (`L09264`..`L04380`, `HERO-197`).
- Phase 0, states 0xd and 0xe. Admission `R0268(spell, actor, target, 0, 0)`
  (`L01994`), or with the cell bytes `+0x60`, `+0x61` (`L01995`). A zero return jumps to
  `L14659` with no store, so the phase stays 0. A nonzero return stores `+0x136` = 0, phase
  5 and `+0x6c` = byte `+0x134` with no distance term (`L15296`..`L04379`). Mana is
  subtracted inside admission when the caster's mage bit is set and `+0x68` is zero
  (`MAGIC-310`, High; `MAGIC-317`, High / Medium).
- Phase 5 decrements `+0x6c` once per actor tick. At zero, state 3 tests the item-cast
  conversion again (`L15299`..`L15270`), else calls the strike `R0001` (`L00006`,
  `HERO-198`). States 0xd and 0xe release through `R0002` (unit target, `L00007`) or
  `R0003` (cell, `L00008`). After a release with `+0x68` set, an item whose `R1056` class
  (`(word +0x40 >> 8) & 0xf`) is 14 is deleted with its Spell (High); that class 14 is the
  scroll is Medium (`MAGIC-317`). Every item cast clears `+0x68` and `+0x64`
  (`L04547`..`L00044`).
- Phase 7 recovery, stored at `L05340`: the Humanoid weapon penalty when `+0x74` is set and
  `vt+0x30` is true (`L04545`..`L04546`), plus `R0861(3)`, plus byte `+0x135` (relax),
  into `+0x6c` (`L17630`..`L04382`); for state 0xd or 0xe with `+0x64` still set, plus the
  low byte of `R0476(spell, 0)`, the Spell's Complication Level (`L17631`..`L04383`). At
  zero, phase 0 and `+0x136` = 1 (`L08584`, `L04544`).
- Differences, per branch. Blow: admission is the swing start, wind-up charge + distance term,
  strike, no Complication. Hand cast: admission can refuse with no store, wind-up charge,
  release, Complication. Item cast (a mage's spell weapon, or a scroll, Medium): state 3
  diverted to 0xd, release, pointers cleared, so no Complication (`MAGIC-CADENCE-126`,
  High / Medium). A diversion at phase 0 winds up charge alone. A diversion at the phase-5
  zero comes after a swing start, so that wind-up was charge plus the distance term for `d` > 1,
  and the release follows in the same tick with no admission and no mana. Which route a shipped
  mage takes needs the conditions to change between the two tests and is not read here. A fighter's spell weapon stays a blow; its Spell is a rider of the strike
  (`MAGIC-AUTOCAST-020`, High).
- Ends and interrupts are older claims: a new pending order does not cancel phase-5 progress,
  but the executor tail can replace active fields (`AI-354`, High / Medium / Unknown); being
  struck only turns the victim (`AI-RETAL-056`, High / Medium); in casts the struck hook does
  not reset the wind-up and caster HP at most 0 bypasses release (`AI-666`, High / Medium);
  command state 0x17 with `mover+0x98` set ends a cast, cause unread (`MAGIC-341`, Medium).
- Unit of time: one actor tick per sub-tick (`SESS-TICK-006`, High / Unknown); a sub-tick is
  1000/R ms, 62 ms at the default speed (`SESS-CLOCK-005`, High).

**Confidence.** High for the phase byte, the stores and the branch sites: the arm is read
whole in a committed listing of the one image (EN and RU `rom.exe` share a SHA-256). Medium
for the helper meanings: `R0408`, `R0442`, `R1056` (EXP-0512) and `R0476`
(EXP-0106) are read in other experiments' committed listings, and `R0861`'s random source
`R0179` is not read here, so `U[0,3]` rests on `HERO-CADENCE-112` (High). The interrupt bullet carries its claims'
grades.

**Unknown.** None for the routine. Whether an interrupt that replaces active fields mid-phase
leaves recovery unpaid is settled by an original run: order a melee attack, issue a move order
during the wind-up, SAVE on each tick and record the phase byte and `+0x6c`.

### HERO-197

- `R0245` (EXP-0234 `listings.txt`): `d` = `R0247(attacker, target)`; when `d` > 1,
  extra = `(d*256 + 128)` signed `IDIV` 200 (`L09262`..`L14865`); else extra stays 0. The
  arm adds extra to charge in `+0x6c` (`L09264`..`L04380`).
- `R0247` (EXP-0527 listing) returns 1 when `max(|dx|, |dy|) - ((s_a + s_b) * 0x80 - 0x100)`
  is at most `0x180`, else that value plus `0x40` shifted right by 8, where `dx`, `dy` come from
  `R0862` and `R0863` (unread; read as fine coordinates), `s_a`, `s_b` are the bytes
  returned by each actor's `vt+0x1c` (unread) and `R0376` is unread; that `d` is an edge
  distance in whole cells is Medium.
- Values: d = 1 adds 0; d = 2..10 add 3, 4, 5, 7, 8, 9, 10, 12, 13
  (`evidence/table/ranged-extra.tsv`).
- The cast admission path (`L15296`..`L04379`) loads `+0x134` alone, and the item-cast
  diversion at phase 0 leaves state 3 before the swing start, so it adds no term; the diversion
  at the phase-5 zero follows a swing start whose wind-up already held the term
  (`L09264`..`L04380`, `L15299`..`L15270`).

**Confidence.** High for the arithmetic and the values: both bodies are read. Medium for
the meaning of `d`: `R0247` calls the coordinate helpers `R0165`, `R0166` and the
footprint `vt+0x1c`, whose bodies are not read here, so "edge distance in cells" is inferred
from the constants.

**Unknown.** The distance at which a shipped ranged row swings. Settle with an original run:
order a Goblin_Sling at a target 6 cells away and record the ticks from the order to the
hit; the term predicts 8 more than at contact.

### HERO-198

- At the phase-5 zero the arm calls `R0001(actor, target)` (`L00006`) and does not
  test its return. `R0001`: a null target does nothing; target `vt+0x2c` true calls
  `R0246`; `vt+0x34` true calls `R0563` (a structure); otherwise an error log.
- `R0246` (EXP-0234 `listings.txt`) needs both actors non-null with `+0x14` set and the
  attacker's health `+0x94` above 0, then rechecks reach: byte `attacker+0x12c` at least
  `R0247` (`L05243`..`L00736`), else no hit. Damage is target
  `vt+0x4c(attacker+0xa6, attacker)`, subtracted from the target's `+0x94`.
- The cast branches release at the same phase-5 zero (`L00007`, `L00008`); a projectile
  spell's effect may arrive later through its delivery (`MAGIC-DELIVERY-170`, High).
- Phase 7 and its countdown are stored at `L05340` and `L04382` after the strike, the
  release and the item-pointer clear, on every path; no branch from phase 5 skips them.

**Confidence.** High: the arm and the three strike routines are read whole, and the only
paths out of the phase-5 zero join before `L05340`.

**Unknown.** None for the static path.

### HERO-199

- Input: the committed derived tables EXP-0234 `actor-cadence.csv` (SHA-256
  `d97cbebc9246ebb31c3eb127c7ca6dc786ee4ab791d6d584c3cfb161090e31a2`, charge, relax and Humanoid
  penalty per row and root) and EXP-0067 `catalogue.txt` (SHA-256
  `07332effd3b9970ce47063a78cbd2c9db4bad243f7df7da039da822279f82200`, Complication Level per
  Spell), joined by `table.py` into `evidence/table/table.tsv`.
- Formula: the retained repeat interval `charge + relax + humanoidPenalty + U[0,3] + 2`, plus
  the distance term for a blow (`HERO-CADENCE-112`, High) and plus Complication Level for a
  hand cast (`MAGIC-CADENCE-126`, High / Medium); penalty source `HERO-CADENCE-113`
  (High / Medium).
- Blows at contact: Orc_Sword 13-16, Goblin_Pike 12-15, Goblin_Sling 27-30, Ogre 20-23,
  Catapult 42-45, Man_Sword 13-16, Man_Axe2Handed 18-21, Man_Club 16-19 actor ticks.
- Item casts (staff): ManMage_Staff 15-18, PC_Elf 14-17, NPC_Scrakan 17-20.
- ManMage_Staff hand casts: Fire Arrow (Complication 3) 18-21, Fire Ball (10) 25-28,
  Invisibility (25) 40-43, Fire Sacrifice (30) 45-48.
- Times are nominal at 62 ms per actor tick (`SESS-CLOCK-005`, default speed): Orc_Sword is
  806-992 ms and Fire Sacrifice 2790-2976 ms.
- The 15 EN rows equal the 15 RU rows in charge, relax and penalty; the Complication column is
  one EN reading used for both (the RU histogram agrees, `MAGIC-CADENCE-126`).
- The Catapult takes the blow path because it has no mage bit (`MAGIC-247`); the staff rows
  assume the mage bit (`HERO-CLASS-013`). The ManMage_Staff hand-cast rows are computed for the
  named spells and do not show that the row owns them.

**Confidence.** Medium, the weakest link: the penalty source is High / Medium, and the
Complication Levels were read from the EN `world.res` only (SHA-256
`7b44c5261db4e01a0e47b47b66cfd191944a39b2165b0f82bbbae8c109fa28c9`); the RU file
(`8ba0d479f5ebcad587b9edd7921327382e99a23c28ffc3726cf1865ef26e4051`) agrees with it only in
EXP-0234's Complication histogram. The arithmetic over the committed tables is exact.

**Unknown.** The approach and turn before the first wind-up are not included. Settle with an
original run: order an Orc_Sword at an adjacent enemy, SAVE each tick and count the ticks
between two consecutive health drops of the target.

## The damage resolver with no attacker and the effect-bit test

Evidence is a static read of committed listings of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`, identical on the EN and RU installs) under `experiments/EXP-0649-rom1-magic-five/evidence/nav/`; no process was run. In `R0265` `this` is the target, `[ebp+8]` the attack record A and `[ebp+0xc]` the attacker.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-205 | `R0265` with a null attacker skips Bless, Curse, the auto-hit bit, the flat absorption and the attribution tail but still rolls and returns damage; a null attack record returns 0. | High | ✔ promoted (branch candidate) | [EXP-0649](../experiments/EXP-0649-rom1-magic-five/) |
| HERO-206 | `R0254` has no null test, it computes `(1 << n) & this+0x144`; of its four direct callers three test the receiver first and the fourth reads it through `R0442` first; register calls are unread. | High / Medium | ✔ promoted (branch candidate) | [EXP-0649](../experiments/EXP-0649-rom1-magic-five/) |

### HERO-205

`evidence/nav/p1/r0265a.txt`, `r0265b.txt`. A null attack record returns 0 at `L17726..L17727`. A null attacker is tested at four places and takes the skip arm at each:

- `L17728` (`cmp [ebp+0xc], 0`, `je L17729`) jumps over the Bless (id 0x17) and Curse (id 0x1b) tests (`L17730..L17731`). A nonnull attacker whose `+0x14` is zero jumps there too (`L17732`). The spread draw `rand(A+0xf)` still runs, because the local at `[ebp-4]` starts at 1 (`L17733`, `L17734..L17735`).
- `L17736` (`cmp [ebp+0xc], 0`, `je L04066`) skips the auto-hit test of `attacker+0x4c & 0x10`, so only the compare and the roll of 90 or more can give the physical hit.
- `L04156` (`je L04055`) skips the flat absorption subtraction of target `+0xc0` (`L17737..L17738`), the exit `HERO-AUTOHIT-031` names for an auto-hit attacker.
- `L16253` (`cmp [ebp+0xc], 0`, `je L04058`) skips the attribution tail: no call of `R0416`, no store to target `+0x40` or `+0x48`, and no call of `R0226` with target and attacker.

The class reduction by `target+0xce + A+0x10` (`L04140..L17739`), the second component (`L05089..L17740`) and the elemental component run as for any attacker. The return value is the sum when positive, else 0 (`L04058..L17741`).

**Confidence.** High: every skip is a compare of the attacker argument with zero in the listing, and the arms are read whole. The callee `R0416` is unread; the claim names only that the tail is jumped over before it.

**Amends.** None. `HERO-AUTOHIT-031` states the absorption clause for a null attacker (High / Medium) and this read confirms it.

### HERO-206

`R0254` (`evidence/nav/p1/r0254.txt`, 13 instructions `R0254..L17742`) loads `1`, shifts it left by the argument, and ands it with the dword at `this+0x144` taken from the saved `ecx`; it reads no other field and tests nothing. `HERO-DAMAGE-022` names the bit test. Direct callers by a rel32 scan of `.text` and an aligned dword scan of every section (`evidence/nav/p1/c4f4c25.txt`): four sites, no dword reference.

- `L17743` in `R0245`: argument 0xf (`L14863`), receiver `[ebp+8]`, tested at `L16242..L17744`.
- `L17745` and `L17746` in `R0265`: arguments 0x17 and 0x1b, receiver the attacker, tested at `L17728` and `L17732`.
- `L15399` in `R0268`: argument 0xf (`L05058`), receiver `[ebp+8]`, passed first to `R0442` at `L17747..L01998`, which reads `actor+0x4c & 4` (`MAGIC-AUTOCAST-020`) without a test in the listing (`evidence/nav/p4/fe6d3.txt`).

So no read site of the four reaches `R0254` with a null receiver unless `R0442` already faulted; the body of `R0442` is not in the listings of this experiment.

**Confidence.** High for the body and for the four rel32 sites. Medium for the fourth site: the body of `R0442` is not in the listings of this experiment and its lack of a null test rests on `MAGIC-AUTOCAST-020`. Medium for the census: a call through a register or a computed target and an unaligned immediate are outside the scans.

**Amends.** None.

## Decay ladder of a dead actor

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in the windows of `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/` and in committed listings of earlier experiments. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-207 | Decay stages 2, 3, 4 and 5 begin at health < -10, < -20, < -40 and < -600, all strict, for every actor of the dead-list loop and the teardown call; no hero floor exists, and a Player's primary hero is set to -50 at teardown. | High / Medium | ● active | [EXP-0651](../experiments/EXP-0651-rom1-fidelity-batch4/) |

### HERO-207

Listings EXP-0490 `evidence/bodies/decay-machine-R0867.txt`, EXP-0385 `evidence/teardown-R0208-body.txt` and `evidence/reap-sweep-R0427-body.txt`, and `evidence/nav/p1/q2-reap-loops-R0860.txt`.

- Machine. `R0867` returns at once when health is below -10000. Otherwise it subtracts 1 when the counter `[L00285]` is even (the full-tick counter in `HERO-DECAY-069`'s read), then sets stage 2 when health < -10, stage 3 when < -20 and stage 4 when < -40, each test strict and applied in that order. Below -600 it sets stage 5, writes health -10001, releases the runtime id through `R0868` and stores `+0x4` = 0. A stage change sends message 9.
- Callers. The dead-list loop `R0860` calls the machine for every entry with no class or Player filter; the teardown `R0208` calls it once at `L04404`.
- Primary hero. When `Player+0x34` (the Player's primary hero) is the actor, the teardown adds 1 to `Player+0x54`, sends message 0x80, calls `L12802` only when the multiplayer flag is set, and then always stores health -50 (`L16827`) before the machine call at `L04404`, so the body enters stage 4 on its teardown. Without multiplayer, with `Player+0x28` zero and type 0x21..0x3f, it stores `Player+0x3c` = 2 and sends message 0xb4.
- Before the teardown, health exactly 0 is a fixed point (`HERO-ZERO-070`). No branch of the machine or the teardown tests a class to stop the decay.
- Removal. The client deletes the actor's drawable at stage 5 (`ANIM-163`). The server actor stays on the dead list at health -10001; its retention until SAVE is `SAV-1238` (Medium / Unknown).

**Confidence.** High for the machine, the two callers and the teardown branch, read as instructions. Medium for the body's disappearance from the screen, which rests on the client stage-5 arm of `ANIM-163`. Medium for the cadence of one point per two full ticks (the counter's identity is `HERO-DECAY-069`'s, nothing was run).

**Amends.** `HERO-DEATH-026`: the stage tests are strict, the machine returns at once below -10000, and a Player's primary hero enters the ladder at -50.

**Unknown.** Settle with the original: let a Player's primary hero and an ordinary unit die on one map at the default speed, save before and after about 20 minutes of game time, and compare each body's health, stage and presence on screen.

## Kill experience and earlier kills

Evidence is a static read of `rom.exe` (one image, SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03` on both roots) in the windows of `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/` and in committed listings of earlier experiments. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-209 | Before the cap, kill experience keeps no history: `ftol(XPvalue × 0.5)` scaled by `ftol(a × (Mind/30.0 + 0.25))`; the cap `R2313` then bounds it by the killer's current level span, which earlier kills raised. | High / Medium | ● active | [EXP-0651](../experiments/EXP-0651-rom1-fidelity-batch4/) |

### HERO-209

Listings `evidence/nav/p1/q3-kill-award-R1054.txt`, `q6-sink-a-R0810.txt`, `q6-sink-b.txt`, `q6-cap-R2313.txt`; decoded constants `evidence/nav/p2/q6-constants-L02973.txt`; EXP-0647 `evidence/listings.txt`; EXP-0385 `evidence/reap-sweep-R0427-body.txt`.

- Kill award `R1054`. With a victim Player (`victim+0x14`), and unless the victim Player's `+0x5c` and the global `[L00285]+0xc` are both set, it pays `ftol((double)victim+0x1c × 0.5)` (`L02973` = 0.5) to `vt+0x5c(amount, victim, slot)`. `victim+0x1c` is the `XPvalue` the actor carries.
- Sink `R0810`. It converts the signed word Mind `+0x88` to double, divides by 30.0 (`L05069`), adds 0.25 (`L17887`), multiplies by the amount and truncates through `R0279` (toward zero). The scaling comes before the refusals and before the cap.
- Cap `R2313`. The amount becomes `min(amount, S(L+1) - S(L))`, with `L` its second parameter, the killer's current level (`S` is `R0900`), divided by 5 (`idiv`) when `[L00285]+0xc` is non-zero (`HERO-SKILLGATE-074`).
- Blow award `R0870`: `ftol(XPvalue × 0.5 × dmg / healthMax + 1)` (`HERO-KILL-027`).
- No history before the cap. None of the four bodies reads the Player kill counters `+0x48`/`+0x4c` or the Player Diary. The death processor `R0427` updates those after the award: it adds 1 to killer Player `+0x4c` (victim type 0x21..0x3f) or `+0x48` (other types), then calls `R1484`, the per-type Diary tally (`SAV-842`, `SAV-845`).
- Example: XPvalue 100 and Mind 30 give 50, then `ftol(50 × 1.25)` = 62 before the cap, the same for the first and the hundredth kill of that type; the cap reads the current level.

**Confidence.** High for the four bodies and the constants. Medium that `XPvalue` stays constant across kills: no census of writes to `+0x1c` was run. Medium that the Mind word stays constant: whether earlier gains change it was not read. The paid amount depends on earlier kills through the level the cap reads.

**Amends.** `HERO-SKILLGATE-074`: the Mind word is signed 16-bit, the divisor 30.0 and the addend 0.25 are binary64 constants, and the scaled amount is truncated toward zero.

**Unknown.** Settle with the original: a hero with known Mind kills ten units of one type in a row; record the skill experience after each kill.

## The valuation a kill reads after skill experience

Evidence is a static read of the EN `rom.exe` (SHA256 `942e9b72610eeba2f3d74930ee47cbc4476b85a942c14348f874ec7b7d367d03`; the RU image was not read in this experiment): the census `experiments/EXP-0665-rom1-spell-items/evidence/p2/text.tsv` (one linear sweep of `.text`, 554587 decoded instructions) and its derived tables `evidence/derived/zone-sites.tsv` and `counts.tsv`, with committed listings of earlier experiments. No original run was made.

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-216 | The kill award reads the victim's `+0x1c`; a human's `vt+0x54` stores it, the skill-experience sink does not, so a kill reads the last `vt+0x54` call or a price Effect; no other `+0x1c` store found reaches a living human. | High / Medium | ● active (amended) | [EXP-0665](../experiments/EXP-0665-rom1-spell-items/), [EXP-0830](../experiments/EXP-0830-leaves-price/EXP-0830.md) |

### HERO-216

Listings `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/p1/q6-sink-a-R0810.txt`, `q6-sink-b.txt`, `q3-kill-award-R1054.txt`, `experiments/EXP-0549-route-refusal-and-hit/evidence/listings/m52-fn-R0280.txt`, `experiments/EXP-0651-rom1-fidelity-batch4/evidence/nav/p2/q10-item-use-R0935.txt`; the census of this experiment. Composed with `HERO-209`, `HERO-KILL-027`, `ITEM-ARMFOLD-033`, and `ITEM-EFFARM-146`.

- Reader. The kill award `R1054` loads the victim's `+0x1c` (`fild dword ptr [edx + 0x1c]` at `L18678`, census row) and pays half of it as the base of the reward (`HERO-209`, `HERO-KILL-027`).
- Writer on a human. The humanoid `vt+0x54`, `R0978`, stores `ftol(0.01 × Σ actor+0x1cc+4i, i = 1..5)` at `L04739` (`mov dword ptr [ecx + 0x1c], edx`; `ITEM-ARMFOLD-033`).
- Skill experience. The sink `R0810` adds to `+0x1cc+4i` (`L08072`, `L08075`), has no register-base store at `+0x1c` and calls `vt+0x50` at `L04468`, not `vt+0x54`. The derive `R0280` has no register-base store at `+0x1c` (`HERO-209`, listings above). "Skill experience does not recompute the value" is bounded by the sink `R0810` and the derive `R0280` as read, and by none of their direct callees in the zone having a slot-`0x54` call or a `+0x1c` store in the census.
- A recompute caller. Item use `R0935` calls the actor's `vt+0x54` at `L18679` after applying the item's Effects.
- Census. The census matches `mov`-class stores and reads with a `[reg + 0x1c]` operand and calls of the form `call dword ptr [reg + 0x54]` over `.text`; an operand with an index and a slot pointer called through a register are not matched. Inside `L02478..L06646` the sweep finds 142 hits, among them 10 virtual calls through slot `0x54` in 10 functions of the function index and 36 stores whose destination is a register base plus `0x1c` in 20 functions (`derived/counts.tsv`; the rows are `derived/zone-sites.tsv`). A further 3467 hits lie outside the zone and are counted, not classified; the sink's callees `R1561`, `R1343` and `R0059` lie outside the zone. `L04739` is one of the 36 stores; another is `L18680` in the effect dispatcher `R0843`, whose kind 1 (`price`) arm adds an Effect operand to `actor+0x1c` (`ITEM-EFFARM-146`).

So a human gaining skill experience keeps its `+0x1c`; a kill reads the value of the last `vt+0x54` call or of an applied price Effect (or of another `+0x1c` store, if one of the other 34 reaches a human).

**Confidence.** Medium. The reader, `R0978`, the sink and the derive are read whole. Not read: the base object of the other 34 stores (a register-base `+0x1c` operand does not name its struct; 18 further functions hold them), the kind 1 arm of `R0843` beyond the table of `ITEM-EFFARM-146`, the bodies of the 7 other functions that call slot `0x54` (`R0932`, `R0184`, `R0656`, `R0883`, `R1038`, `R1035`, `R1627`; `R0931` and `R0976` are read in EXP-0651 listings and only call it after an item use or give), the sink's callees (`R1561`, `R1343`, `R0903`, `R0059`), the derive's callees (`R0874`, `R2109`, `R0840`, `R0839`, `R0903`), the construction and load paths that first set `+0x1c`, and any caller outside the zone (the sweep lists 3467 further hits for the same patterns, not classified here).

**Unknown.** Settle with the original: a hero of known valuation gains skill experience, then another hero kills it; compare the killer's gain with half the valuation before and after the gain. Statically: windows of the 7 unread slot `0x54` callers and of the 18 unread functions with `+0x1c` stores.

**Amended.** `HERO-268`: the Human and Humanoid equip and remove slots `+0x38`, `+0x3c`, `+0x40` (`R0933`, `R0975`, `R0934`) are read to their returns; these three bodies call no slot `0x54` and store nothing at `+0x1c`; the item's own `vt+0x38` bodies other than the weapon's are not read.

**Amended.** `HERO-453` reads the bases of the other `+0x1c` stores, the callers of slot `0x54` and the item bodies. Only `L04739` and `L18680` act on a living human; a LOAD puts back the saved word. High for these reads, Medium for stores by an index or a block copy. The Unknown is closed by reading; the run stands as a check.

## Join walk retry and the singleton word +0x11c

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-255 | The join walk `R0065` is also called at `L13863` in the watchdog `R1290`, once per three firings; of 16 `0x11c` stores one is the singleton constructor's 0, the rest unclassified, and the SAV restore writes it by reference (Medium). | High / Medium / Unknown | ● active (branch candidate) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/) |

### HERO-255

Instrument: Capstone linear decode of the EN image, passes N21, N23 and N26; counts in `evidence/derived/b5-b14-counts.tsv`.

- The routine. `R1290` was decoded whole (window `w R1290`, 138 instructions). It divides `[this]` by 5 (`idiv` at `L20432`) and returns unless the remainder is 0 (`test edx,edx; je` at `L20433`, `L20434`). It takes the first node of the list at `[L00380]` whose `+0x28` is 0 (`L20435`, `L20436`), calls `R0070` on `[node+0x20]+4` (`L20437`), and when that returns a record builds a new record tagged `0xab` at `+9` (`L06686`) and returns.
- The call at `L13863`. When the lookup returns 0 (`L20438`, `je L20439`), `this+0x13c` is nonzero (`L20440`) and the node is non-null (`L20441`), the routine reads `[L08257]`, stores it minus 1 (`L20442..L20443`) and tests the value it read (`L20444`). Only when that value was 0 does it store 2 in `[L08257]` (`L20445`) and call `R0065(this, node)` at `L13863`, then `L03114` at `L03116`; otherwise `L20446` jumps to `L17987`, which calls `R0443`. Read values run 2, 1, 0 after the store, so the walk is called once per three firings that reach this branch after the countdown has reloaded to 2; the initial value of `[L08257]` and its other writers were not read. The routine is the watchdog: its callers and the surrounding session clock are in `SESS-LOSE-012`, `SESS-DEFEAT-065`, `MISSION-100`, `SAV-WHEADWATCH-524` and `AI-889`. The walk's three direct callers (`MOVE-114`: `L06675`, `L06590`, `L13863`) are therefore all classified: `L13863` is a retry of the placement when `R0070` returns no record for the node (`SESS-LOSE-012`: empty selected-character result).
- Order against the binder. `MOVE-114` places the join command's send at `L03843`, after the session start `R0512` ran the spawner and the binder. The order against the binder is `MOVE-114`'s (High through the stepper, caller `R1576`).
- The word `+0x11c` of the singleton `[L00285]`. The code zone holds 16 stores with displacement `0x11c` (`evidence/n21/dispstores.tsv`). One, `mov dword ptr [ecx+0x11c], 0` at `L08242`, lies in `R0967`, the singleton's constructor (`UNIT-GATE-012`); `ecx` is reloaded from a local at `L20447`, which was not traced. Eleven others are stores through a copy of `ecx` (the `this` of the call) made at entry, in routines of unidentified class (`evidence/n23/regdefs.tsv`: `L16617`, `L16618`, `L16619`, `L13722`, `L13721`, `L16623`, `L20448`, `L07486`, `L16624`, `L16625`, `L16626`); three (`L16620`, `L16621`, `L16622`) are in `R0893`, where `ebp` is written 110 times and was not resolved; one is a byte store to a stack slot (`L16627`). Four `lea` forms take its address (`evidence/n26/dispany.tsv`: `L20449`, `L20450`, `L20451`, `L20452`). The readers that bear on the spawner are `cmp dword ptr [edx+0x11c], 0` at `L08256` and the spawner gate at `L08254`. No instruction found stores a nonzero value into the singleton. `TRIG-DROPGATE-109` classes the 15 non-server stores from six-instruction windows and adds the SAV restore (`L13895`) as a second writer by reference to the constant `0x11c`, which a displacement search cannot see (Medium); that restore is not in this census.
- The actors' words `+0x4b`, `+0x4c`, `+0x0e` after the binder. Not read in this experiment for a hired unit, an unnamed member or a join followed by LOAD. Published: the family constructor `R0185` sets `+0x0e = 0`, `+0x4b = 1`, `+0x4c = 0` (`UNIT-CTOR-004`), `Unit::Serialize` writes and reads the three (`TRIG-HEROBIND-077`).

**Confidence.** High that `L13863` lies in `R1290` under the guards listed (the routine whole, each branch cited). The order against the binder is `MOVE-114`'s. Medium for the value 0 of `[[L00285]+0x11c]` in a campaign session: of 16 stores with displacement `0x11c` in the code zone one is the singleton constructor's 0 (`L08242`); eleven are stores through a copy of `ecx` in routines of unidentified class, three are in `R0893` with `ebp` unresolved and one is a stack byte; the SAV restore of `TRIG-DROPGATE-109` is a second writer by reference to the constant and is not in this census; the four `lea` targets and any block copy into the singleton were not followed, and the constructor's `ecx` is not traced.

**Unknown.** The three words of a built actor for a hired unit, an unnamed member and a join followed by LOAD. The run that settles them: the EN original in a campaign mission with a hired unit and an unnamed member, reading `+0x4b`, `+0x4c` and `+0x0e` of each actor after the session start, then a join, SAVE and LOAD, and the same read.

**Amends.** `MOVE-114` and `TRIG-MAPORD-105`: adds the exact guards of `L13863` in the watchdog `R1290`: lookup result 0 at `L20453`, `this+0x13c` nonzero, node non-null, then the countdown `[L08257]`.

## Experience award before the Heal refusal

| ID | Public functional claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-256 | In `R0003` the caster's `vt+0x68` call (`L02776`) precedes the arm dispatch, so a refused Heal still reaches it when `[ebp-0x10]` and caster `+0x68` are both zero (`MAGIC-465`; `[ebp-0x10]` not read); the Heal arm calls no award. | High / Medium | ● active (branch candidate, amended) | [EXP-0684](../experiments/EXP-0684-rom1-client-editor/) |

### HERO-256

Instrument: Capstone linear decode of the EN image, passes N26, N27 and N28.

- The prelude call. In window `w R0003` (`R0003..L20454`, 206 instructions from the entry) the sequence `L05223 cmp [ebp-0x10],0` / `jne L20455`, `L05224 cmp [eax+0x68],0` / `jne L20455` (`eax = [ebp+8]`, the caster) guards a call through the caster's vtable slot `+0x68`: it pushes `byte [spell+8]` (`L20456`, `spell = [ebp-0x158]`) and the target `[ebp+0xc]` (`L17704`) and calls `[edx+0x68]` at `L02776`. This precedes the indirect jump through `L05081` at `L19086` that selects the per-spell arm, so every spell reaching the prelude passes it before any arm's tests. `MAGIC-ITEMTRAIN-116` names this call the half-mana award and says an item context (`actor+0x68 != 0`) skips it; the guard at `L05224` is that test. `MAGIC-465` reads the same prelude call and guards (the book-cast training call, `MAGIC-TRAIN-018`).
- The Heal arm. Window `w L20457` (`L20457..L17370`) is the Heal arm from `L20457`; its entry `L17705` and the jump table `L05081` are not in a window, so the link from the prelude to the arm is `MAGIC-450` and `MAGIC-465`'s (Medium). The arm tests the diplomacy byte (`L17883 je L17370`, low bit 1 of the diplomacy byte, `MAGIC-465`), health at or below -10 (`L17369..L18641`, `movsx` word `+0x94`, `cmp -0xa`, `jle L17884`) and a zero word `+0x98` (`L05221..L03246`), and a refused target jumps to `L05879`; an accepted one computes the amount (`R1715`), stores it through `R0671`, sends the projection `R0059` (`L03249`) and also jumps to `L05879`. No call through `vt+0x64` or `vt+0x68` and no award routine lies between `L20457` and `L17370`. `L05879` is the routine's epilogue (`ret 0x10`, window `w L05879`).
- Answer. Experience is awarded, when the guard at `L05223`/`L05224` passes, before the Heal arm's refusal test and independently of it; it is not awarded by the arm after the refusal. The body of `vt+0x68` is `MAGIC-TRAIN-018`'s: `R1053` on the hero vtables, a stub on the plain actor vtable. The local `[ebp-0x10]` tested at `L05223` was not traced.

**Confidence.** High for the order of the prelude call and the dispatch jump in one window and for the arm's body from `L20457` to its exit. Medium for the link from the prelude to the arm (`MAGIC-450`, `MAGIC-465`) and for the local `[ebp-0x10]`: the call is reached when `[ebp-0x10]` and caster `+0x68` are both zero.

**Unknown.** The value of `[ebp-0x10]` on a Heal cast. The run that settles it: the EN original, Heal cast on a target at -10 or below, comparing the caster's school experience before and after.

**Amended.** `MAGIC-682`: `[ebp-0x10]` is stored 0 for a caster whose `+0x4c` bit 2 is set (`L05222..L21837`; the span `L21838..L05223` is `MAGIC-TRAIN-018`'s and `MAGIC-465`'s read); the per-spell arm is selected by the jump at `L03243` (the table link to the arm read is Medium, `MAGIC-404` gives `L03244`), and the jump at `L19086` is a five-way switch on `[ebp-0x14]` on the path to `L14298`.

## Experience total and maxima

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-230 | Both maximum-health and maximum-mana formulas of the human derive `R0280` read the saved total `actor+0x130`, never the six slot dwords or skill levels; a load restores the total as its own field; the maintained total sums all six slots. | High / Medium | ● active | [EXP-0671](../experiments/EXP-0671-rom1-battle-xp/) |

### HERO-230

Composed from published bodies; no new window.

- Read. `R0280` reads `actor+0x130` in the health term `log(XP/5000 + 1)` (`HERO-HP-005`) and in the mana term `log1.1(XP/5000 + 1)` (`HERO-MP-006`, `HERO-GENERAL-091`). In the formula bodies of that routine it reads no per-slot dword and no skill level for either term. The non-hero `vt+0x50` `R0836` is outside this claim.
- Saved total. `Unit::Serialize` stores and restores `+0x130` as its own dword; the six slot dwords at `Humanoid+0x1cc+4i` are separate fields, and the load does not derive the total from them (`SAV-HEROXP-063`, 306 of 306 saved records agree with their sum).
- Slots in the sum. The maintained total equals the sum of all six slot counters, slot 0 (General) included; it equals the sum of the level prices only at creation (`HERO-XP-077`, `HERO-GENERAL-091`). The victim valuation sums slots 1..5 only (`HERO-GENERAL-091`).
- So a hand-edited or otherwise differing total changes the maxima by its own value, not by the slot sum.

**Confidence.** High for both formulas (`HERO-HP-005`, `HERO-MP-006`, `HERO-GENERAL-091`), the load fields (`SAV-HEROXP-063`) and the six-slot sum (`HERO-XP-077`). Medium that no routine other than the four writers of `HERO-XP-077` and the loader changes `+0x130` between a load and a derive: no run with a differing total exists.

**Unknown.** The saved population has no total that differs from its slot sum. Settle with the original: load a save whose total field was raised by a known amount (a copy, not an owner save) and read the hero's maximum health and mana; compare with the formula for the total and for the slot sum.

## Character setup section and equip-helper derive calls (EXP-0681)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-250 | `R0591` passes `MaleFighter` for `this+0x74 & 0xc0` = 0, `MaleMage` for 0x40, `FemaleFighter` for 0x80 and `FemaleMage` for 0xc0 as the `scenario\npc.reg` section; 0x40 selects mage names and 0x80 female. | High / Medium | ● active | [EXP-0681](../experiments/EXP-0681-rom1-town-save-reads/) |
| HERO-251 | `R0280` has no direct call (vtable slot `+0x50`). Armor and Shield equip and removal reach it through `R0451` (when the quotient of `+0x90` by `+0x92` changes) and the walkers `R0855`, `R0854`. | High / Medium | ● active | [EXP-0681](../experiments/EXP-0681-rom1-town-save-reads/) |

### HERO-250

Listing `evidence/listings/pass02/functions.txt` (the whole body, 151 instructions) and `evidence/listings/tables/q1-R0591.tsv`.

- `L19676` loads `this+0x74`, `L19677` masks it with `0xc0`, `L19678` compares it with `0xc0` and `L19679` jumps above to `L19680`; the masked value cannot exceed `0xc0`, so that jump is not taken. `L19681` reads a byte index at `L19682 + value` and `L19683` jumps through the dword table at `L19684`.
- The decoded table sends value 0 to `L19685`, 0x40 to `L19686`, 0x80 to `L19687` and 0xc0 to `L19688`. Each arm loads one string address into `EDI`: `L19689` `L19690` for `MaleFighter`, `L19691` `L19692` for `MaleMage`, `L19693` `L19694` for `FemaleFighter`, `L19695` `L19696` for `FemaleMage` (`evidence/listings/pass02/strings.txt`).
- All four arms join at `L19697`..`L19698`, a string-length scan and a copy of `EDI` into the stack buffer at `ESP+0x10`. Each of the six key reads (`L19699`, `L19700`, `L19701`, `L19702`, `L19703`, `L19704`) pushes that buffer as its first argument, then the key string and the default, and calls `R0452` on the table loaded from `scenario\npc.reg` (`L19705`, `R1452`).
- The two bits therefore mean: bit 0x40 mage, bit 0x80 female. The writers of the bits are `R1382` (command-line `-mage` and `-female`) and the pre-create Play arm (button slot to bits through a four-entry table, shifted left by 6), both read in `SESS-HERO-013`; this experiment did not re-read them.

- Older claims cited: `HERO-STAT-001`, `HERO-241`, `SESS-HERO-013`, `PARTY-FLAG-003`, `TERR-194`, `MENU-169`.

**Confidence.** High for the value-to-section map and for the copy-to-lookup path: every step is a named instruction and the jump table is decoded rather than inferred from the string order. Medium that `R0591` is the only reader of the bits with this meaning and for the writer set: the writers are cited from `SESS-HERO-013` and `HERO-241`, not censused here.

**Unknown.** The bit values written by a network-created or loaded character; `HERO-241` gives the file value for a new character only.

**Extends.** `HERO-STAT-001` (names the four sections, not the value map), `SESS-HERO-013`, `HERO-241`, `PARTY-FLAG-003`, `TERR-194`, `MENU-169`.

### HERO-251

Listings `evidence/listings/pass05/refs.txt`, `evidence/listings/pass06/functions.txt` and `refs.txt`, `evidence/listings/tables/q6-vt-50.tsv`, `evidence/derived/q6-call-sites-disp50.tsv`.

- `EnumRefs callto:R0280` finds 0 direct calls and 2 dword references, `L03967` and `L03968`: the vtable slot `+0x50` of the tables at `L00002` and `L00003` (`q6-vt-50.tsv`; the table at `L00001` holds `R0836` in that slot, the non-hero derive of `UNIT-DERIVE-003`).
- The census `EnumRefs disp:50` over the whole image has 50 `CALL [reg+0x50]` sites in 41 owners (`q6-call-sites-disp50.tsv`). Three are attributed by their listing: `L08234` in `R0451`, and `L04009` in the Weapon equip routine `R0850` and `L04200` in the Weapon removal routine `R0853`. The other 47 sites are not attributed to a receiver class.
- `R0451` (56 instructions) divides `+0x90` by `+0x92` (`L19706`), adds its argument to `+0x8e`, stores `+0x90 = +0x8e`, then, when `[+0x7c]` is nonzero, adds half of `[[+0x7c]+0x20]` to `+0x90` or stores `0x7d00` when that value is `0xfa00` or more (`L19707..L19708`), divides again (`L19709`) and calls `[vtable+0x50]` at `L08234` only when the two quotients differ (`L19710` compare, `L19711` jump on equal).
- Armor equip `R0848` (call at `L17276`), Shield equip `R0849` (`L17277`), Armor removal `R0851` (`L17279`) and Shield removal `R0852` (`L17280`) each read whole (84, 90, 48 and 36 instructions): none holds a `CALL [reg+0x50]` or a call to `R0280`; each calls `R0451`. The Weapon routines contain the direct `vt+0x50` calls above and also call `R0451` (`L17278`, `L17281`).

- The effect walkers `R0855` (equip) and `R0854` (removal) are callees of the four routines that this experiment did not read; older claims read them: their effect arms end at the `vt+0x50` recompute (`ITEM-EFFDISP-075`, `ITEM-EFFARM-146`, `ITEM-255`). Armor and Shield equip and removal therefore reach the slot through `R0451` and through these walkers.
- Older claims cited: `HERO-194`, `HERO-EQUIP-017`, `SAV-792`, `SAV-EQUIPCALL-554`, `HERO-DERIVE-034`, `UNIT-DERIVE-003`, `ITEM-ARMFOLD-033`, `ITEM-EFFDISP-075`, `ITEM-EFFARM-146`, `ITEM-253`, `ITEM-255`.

**Confidence.** High for the absence of direct calls, the slot identity and the helper's conditional call. High / Medium for the walker paths as the older claims grade them. Medium for the callees `R0476`, `R0845`, `R0847`, `R0929` and the `vt+0x30`, `vt+0x3c` and `vt+0x40` calls: they were not read here, and a call through a pointer loaded from the slot and called by register is outside the `CALL [reg+0x50]` census.

**Unknown.** The receiver class of 47 of the 50 `vt+0x50` sites. The run that settles it: in the original, equip and remove an Armor and a Shield on a hero with a carried load that does and does not change the integer load ratio, and compare the derived values (hit and damage words) after each.

**Extends.** `HERO-194` (call arguments of `R0451`), `HERO-EQUIP-017`, `SAV-792`, `ITEM-EFFDISP-075`, `ITEM-EFFARM-146`, `ITEM-253`, `ITEM-255`.

## Humans constructor mode, the hero arm and the sheet row of slot 35 (EXP-0681)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-252 | The Humans constructor `R0497` takes its mode as the second stack argument: the four `R0823` sites pass 1, `L12808` the number after `#`, `L12810` its caller's argument, `L12809`, `L12811` and `L12812` pass 0. | High / Medium | ● active | [EXP-0681](../experiments/EXP-0681-rom1-town-save-reads/) |
| HERO-253 | The hero arm of `R0590` is taken for class ids in `[0x20,0x40)`; a LOAD reaches it for a loaded Human whose saved class word lies there; no summon creation path was found to reach it. | Medium | ● active (amended) | [EXP-0681](../experiments/EXP-0681-rom1-town-save-reads/) |
| HERO-254 | The sheet row of slot 35 (`[L04369]+0x8c`) in `R0877` prints the signed word at drawable `+0x106` as `quotient.remainder` of a division by 10, only at detail level 7 for a drawable whose `+0x18c` bit 0 is set. | High / Medium | ● active | [EXP-0681](../experiments/EXP-0681-rom1-town-save-reads/) |

### HERO-252

Listings `evidence/listings/pass14/functions.txt` (`R0823`, `R0065`, `R0066`, `R0062`), `pass15/functions.txt` (`R0497`), `pass15/refs.txt`, `pass16/ranges.txt`; table `derived/q11-constructor-sites.tsv` (19 sites).

- `R0497` ends `RET 0xc` (`L19712`), so it takes three arguments: the name `[ebp+8]`, the mode `[ebp+0xc]`, `[ebp+0x10]`; it pushes the last two with the name into `R0656` (`L13958..L04704`), where a nonzero mode enters the overwrite of `ANIM-106` and `PARTY-M20-031`.
- The census `callto:R0497` has 19 hits in 9 routines (`derived/q11-constructor-sites.tsv`).
- `R0823`: four sites `L13960`, `L19713`, `L19714`, `L19715`, each preceded by `PUSH 0`, `PUSH 1` (`L13959/94`, `L19716/49`, `L19717/aff`, `L19718/b5`) and the name pushed last; the five pushes before the concatenation call `L09565` (three arguments, registry reading) leave `0` and `1` for the constructor, so mode 1 (third argument 0). Each site sets one bit of a local mask (`OR 1`, `2`, `4`, `8` at `L19719`, `L19720`, `L19721`, `L19722`), the four primary heroes.
- `R0065`: `L12809` pushes `0`, `0` (`L19723`, `L19724`); `L12808` pushes `0`, `[ebp-0x58]`, the name, where `[ebp-0x58]` is `-1` (`L19725`) replaced by the result of `L19726` (conversion routine, body not read) on the text after `#` (`0x23` search at `L19727`); the `#` branch runs only when the search finds one (`L19728..L19729`), otherwise the `0, 0` site runs.
- `R0066`: `L12810` pushes `0`, `[ebp+0x10]`, `[ebp+8]` under a guard that `[ebp+0x10]` is nonzero (`L19730`); `L12811` pushes `0`, `0` for the zero case. Its two callers push the third argument as `1` (`L14434`, in `R0061`, pushed at `L19731`) and `[ebp-0x40]` of `R0430` (`L19732`, not traced).
- `R0062`: `L12812` pushes `0`, `0`.
- Sites outside the read set keep `UNIT-140`'s statement: character-screen previews push 1 (`R0808`), tavern hires push 0, the map spawner `R0151` passes 0 or the `Hero` flag (`PARTY-M20-031`). Older claims cited: `DAT-HUMANS-008`, `HERO-BUDGET-004`, `HERO-DEFEAT-136`, `ITEM-197`, `ITEM-244`, `ITEM-DOC-069`, `MOVE-141`, `PARTY-ADDHERO-017`, `SAV-1339`, `SESS-091`, `HERO-163`, `HERO-192`, `SESS-HERO-014`, `HERO-194`, `ANIM-106`. `HERO-163` and `HERO-192` read the `R0823` pushes; this card re-reads them.

**Confidence.** High for the pushes and the argument count. Medium for the composed mode of `L12808` (the parsed value needs the unread `L19726`), of `L12810` (one caller untraced) and for the sites cited from `UNIT-140`.

**Unknown.** The mode of the `R0430` caller and the value `L19726` returns. The run that settles it: start a mission with a hero name carrying `#2` and read the created unit's class id.

**Extends.** `UNIT-140` (its Not traced list), `HERO-163`, `HERO-192`, `SESS-HERO-014`, `HERO-194`, `ANIM-106`.

### HERO-253

Listing `pass14/functions.txt` (`R0590`, 150 instructions), `pass10/ranges.txt` (`L19733..L19734`), `pass01/refs.txt` (`callto:R0590`).

- Arm test. `R0590` loads the drawable class `[this+0x20]` (`L16880`), leaves to `L03170` for `>= 0x40` (`CMP EDX,0x40`, `JGE`, `L03166`) and for `< 0x20` (`CMP EDX,0x20`, `JL`, `L03484`); the arm between stores `class - 0x21` to `+0x20` (`L03168`), ORs `0x9` into `+0x18c` (`L03173`, setting bit 0), adds `0x4` and `0x2` by the low bits of the result (`L04255..L19735`) and stores class 1 (`L03169`).
- Reach. The only direct caller is `L03117` in `R0509` (census, 1 hit); the LOAD route `R0099` pumps `R0509` (`L03785`; `SAV-1118`). The creation packet carries the actor's class word (`HERO-APPEAR-040`), and 93 of 161 saved player Humans carry a word in `0x21..0x24` (`ANIM-106`). A LOAD therefore reaches the arm for such a hero; the join from the saved word to the packet is the cited claims', not decoded here.
- Summon. None of the 19 callers of the Humans constructor is a spell routine (owners in `derived/q11-constructor-sites.tsv`); no summon creation path was read, so no statement is made for the Units constructor path.

**Confidence.** High for the arm test. Medium for the LOAD reach (composed of one read link and two cited High / Medium claims). Unknown for a summon.

**Unknown.** A summoned unit's creation path. The run that settles it: cast a summon in a mission and read the new unit's class id and `+0x18c` bit 0.

**Extends.** `UNIT-140`, `TERR-194`.

**Amended.** By `UNIT-524`: the raise arm builds a Units body of class 69, so creation leaves bit 0 clear for it.

**Amended.** By `UNIT-741`: the chat word `#summon hero` builds a Human in mode 1 with class 0x21 to 0x24, so its creation reaches the hero arm. No spell does so in the paths read.

### HERO-254

Listing `pass14/functions.txt` (`R0877`, 950 instructions), `pass14/strings.txt`, `pass15/ranges.txt` (`L19736..L19737`).

- The row at `L17092..L19738`: after the test of `[ebp+0x18c]` bit 0 (`L17079`) and the level `EDI == 7` (`L19739`), it loads `MOVSX ECX, word [ebp+0x106]` (`L19674`), computes the signed quotient and remainder by 10 (`IDIV` by `0xa` at `L19740`, quotient `IMUL 0x66666667`, `SAR 2`, sign fix at `L19741..L19742`), pushes the remainder, then the quotient, then the literal `L04525 = "%d.%d"` (`L19675`) and formats through `R1196`. The row's position word is `[L04369]+0x8c`, slot 35 of the table (`L19743`).
- A negative word prints a negative remainder (the remainder of `IDIV` keeps the dividend's sign).
- The store of `+0x106` in the client pump is at `L04535`, a word read from the packet stream when the creation mask bit `0x8000` is set (`L19744..L19745`). The character screen writes it as 0 (`HERO-104`). `HERO-104` states Weight is drawn by neither fractional site and that the second site reads `+0x106`; `TEXT-UI-035` (High) reads slot 35 of the caption table as Weight from this routine; this card does not re-read the table, and shows the row's slot index `0x8c / 4 = 35`. That the packet word is `actor+0x90` is not shown. The level compared at `L19739` is the register `EDI`, whose stores were not read here (`UNIT-145`: the level is an unclamped nibble); the listing shows a stack slot `[ESP+0x14]` stored at `L17088` (0), `L17089` (7), `L17090` (a register) and `L17091` (7), and this card does not show that `EDI` is loaded from it.

**Confidence.** High for the arithmetic and the format. High / Medium that the row is the Weight row: the slot index is read here and the caption comes from `TEXT-UI-035` (High), not re-read; the source of the level variable and the sender's field were not read.

**Unknown.** The source of the level variable and the server field the `0x8000` word carries. The run that settles it: open a hero sheet at level 7 with a known carried weight and read the row.

**Extends.** `HERO-104`, `HERO-SHEET-038`, `TEXT-UI-034`, `TEXT-UI-035`, `UNIT-145`.

## The sheet weight word on the wire (EXP-0685)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-260 | State-packet bit `0x8000` carries the actor's load word `+0x90` into drawable `+0x106`; a recipient that is not the owner loses the bit unless the actor's slot `+0x30` is nonzero and its class word `+0xe` lies in `0x21..0x3f`. | High / Medium | ● active (branch candidate) | [EXP-0685](../experiments/EXP-0685-rom1-div-ready/) |

### HERO-260

Listings `evidence/n3/listings/ser-0.txt`, `ser-1.txt`, `ser-2.txt` (`R0059..L20573`, 256, 256 and 193
instructions; counts in `evidence/derived/d3-counts.tsv`).

- The push. `L20574` tests mode bit `0x8000` (`AND EDX,0x8000`, `JE L20575` at `L20576`); taken, `L17054`
  loads the word `[actor+0x90]` and `L20577` appends it through the word writer `R2231` with tag `0x8000`. No other
  instruction in the three windows pushes tag `0x8000`. The client stores that packet word at drawable `+0x106`
  (`L04535`, `HERO-254`), the word the sheet prints as `quotient.remainder` of a division by 10 (`HERO-254`).
- The reductions. After slot `+0x30` (`CALL [EAX+0x30]`, `L20578`): zero, and the owner `[actor+0x14]` differs from
  the recipient (`CMP`, `JE L20579` at `L20580`), gives `mode &= 0x507b` (`L03731`), which clears `0x8000`;
  nonzero, and the owner differs (`JE L03235` at `L20581`), keeps the mode when the class word `[actor+0xe]` lies in
  `0x21..0x3f` (`JL L20582` at `L20583`, `JLE L03235` at `L03734`) and otherwise gives `mode &= 0x50fb`
  (`L03732`), which also clears `0x8000`. A recipient equal to the owner keeps the mode in both branches.
- The field. `+0x90` is the load word `R0451` sets to the own weight `+0x8e` plus half the container's load
  (`HERO-104`), not the own-weight word `+0x8e`.
- Character screen. The character-screen fill writes `+0x106` as 0 (`HERO-104`), so a sheet drawn there shows `0.0`.
- After LOAD. Session entry sends every tick-list actor with a full mask (`SAV-1118`) and LOAD keeps `+0x8e` and
  `+0x90` as stored (`HERO-170`), so the owner's Human drawable gets the saved load word.

**Confidence.** High for the push, the field and the two reductions (instructions in the committed windows). Medium for
a nonowner Human: what slot `+0x30` returns for a Human was not read. Medium for the after-LOAD value, composed with
`SAV-1118` and `HERO-170` at their grades (`HERO-170` is Medium).

**Unknown.** The run that settles the nonowner case and the after-LOAD display: the EN original, load a SAV with a
hero carrying a known load, open the sheet at detail level 7 for the own hero and for another player's hero, and
compare the row with the saved `+0x90` divided by 10.

**Extends.** `HERO-254` (answers its Unknown on the sender's field), `HERO-104`, `ANIM-129`.

## Maximum mana and the events that recompute it (EXP-0686)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-264 | A Human's maximum mana `+0x9c` is computed by the derive `R0280`: Spirit×2, plus log1.1(XP total/5000+1)×1 or ×2 by class bit, times (1.1^Spirit/100+1), each step truncated, plus modifier `+0xe0`. | High / Medium | ● active (amended, branch candidate) | [EXP-0686](../experiments/EXP-0686-rom1-owner14/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md) |

### HERO-264

Composed from published bodies; no new window.

- Routine. `R0280` is slot `+0x50` of the two Human vtables and has no direct call (`HERO-ORDER-014`, `HERO-251`,
  `HERO-HP-072`). A plain Unit's slot `+0x50` is `R0836`, which derives nothing (`UNIT-DERIVE-003`).
- Inputs, in the order the routine uses them:
  1. Spirit, capped first at `min(Spirit, 50 + (int8) modifier byte)` (`HERO-CAP-015`, `HERO-ORDER-014`).
  2. The gate. The stored word `+0x9c` is tested before the arm overwrites it; when it is 0 the arm is skipped and
     current mana `+0x9a` is set to 0 (`L03904`) (`HERO-MP-006`, `HERO-HP-071`). On a fresh actor that word is the
     streamed `Data.bin` `ManaMax` column (`HERO-HP-071`); on a later derive it is the maximum the previous derive
     left (inference: the same field is loaded before it is stored).
  3. `m = (word)(Spirit × 2)`, the same for both classes (`HERO-MP-006`).
  4. `m = (word)ftol(m + log1.1(XP/5000 + 1) × k)`. `XP` is the dword total `actor+0x130`, the sum of all six slot
     experiences with General included; no skill level and no single slot enters (`HERO-230`, `HERO-GENERAL-091`,
     `HERO-XP-077`). `k` is 1 when class bit `actor+0x4c & 4` is clear and 2 when it is set (`HERO-MP-006`); on the
     Humans constructor path the bit is set exactly when the `ManaMax` column is positive (`HERO-HP-072`).
  5. `m = (word)ftol(m × (1.1^Spirit / 100 + 1))`, stored at `+0x9c` (`HERO-MP-006`).
  6. Later in the same routine the fold `R0840` (called at `L03969`) adds modifier word `+0xe0` to `+0x9c`
     (`HERO-MOD-016`, `HERO-ORDER-014`); effect key 10 (manaMax) writes `+0xe0`, for a mage only (`ITEM-EFFKEY-147`).
  7. Then current mana `+0x9a` is clamped to the maximum (`L03970`, `HERO-ORDER-014`) and the AI reserve `+0xa0` is
     `maximum × Player+0x58 / 100` (`L03906..L03907`, `HERO-MP-006`).
- Rounding. Each step goes through the float-to-integer call and a 16-bit store, so the truncations compound
  (`HERO-HP-005` for the shared idiom, `HERO-MP-006`).
- Events that run the derive, as the cited claims read them:
  - creation: `R0656` at `L04444`, and the map spawner again at `L04446` after its stat overrides
    (`HERO-HP-072`); the `#modify` setter `R1562` at `L08131` (`HERO-MODDK-161`, `ITEM-EFFKEY-147`);
  - mission start and LOAD resume: command `0x46` subtype 3 calls slot `+0x50` of every actor in the player's list at
    `L08636` (`MOVE-142`, `MAGIC-420`);
  - a skill level rise: `R0810` (slot `+0x5c`) calls the derive at `L04468` only when a level rises; an award that
    raises no level does not derive (`HERO-SKILLUP-073`). The total `+0x130` grows with every award
    (`HERO-XP-077`), so maximum mana follows the total only at the next derive;
  - a bought level (command `0x3d`): `R0838` derives at its end (`HERO-SKILLBUY-076`);
  - Weapon equip and removal call slot `+0x50` directly; Armor and Shield equip and removal, and a load change, reach
    it through `R0451` when the load quotient changes, and through the effect walkers (`HERO-251`, `MOVE-142`);
  - an effect arm's tail in `R0843` (`ITEM-EFFARM-146`);
  - a revive: `R0672`, reached when health crosses back above 0, calls slot `+0x50` at `L14422`
    (`HERO-REVIVE-068`, `MOVE-142`).
- Completeness. The `CALL [reg+0x50]` census of `HERO-251` has 50 sites in 41 owners. The sites above are the ones the
  cited claims attribute to a Human receiver. The sites in owners `R2129..L03852` and in the item-list routines
  `R1743..L20714` are not attributed here. `MOVE-142` counts `L14423` and `L14424` in `R0930` among the
  derive calls on the death arm; their receiver is not read in this experiment.
- Other writers of `+0x9c` (`SAV-1380`): the init `R0160`, `L17042` (caller unidentified), the fold `R0840`
  through its second caller `R0184`, and the LOAD copy; no other writer is excluded (Medium).

**Extends.** `SAV-1380` (the writers of `+0x9c`; this card gives the derive's formula and events).

**Confidence.** High for the routine, the inputs, their order and the rounding, at the grades of the cited claims
(`HERO-230` is Medium on writers of `+0x130` between a LOAD and a derive). Medium for the event list as a complete
list: 47 of the 50 census sites were not attributed to a receiver class by a listing.

**Amended.** EXP-0809. The lag is read to the end. The award `R0810` adds to one slot and to the total `+0x130`, and calls the derive only when a level rises. Without one it copies the skill words and leaves `+0x9c` as it was. The next weapon change derives twice, at the removal and at the wearing, and both use the new total. So the maximum jumps then to the formula's value, plus the manaMax of the worn items. Current mana is only cut to the maximum, not raised.

## Repeated kills and the experience award (EXP-0686)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-265 | A kill's experience reads no list of earlier kills in the four bodies read; they act through the killer's level in the cap (Medium). The Player Diary tally is written after the award and saved; its readers are the cited claims (Medium). | High / Medium | ● active (branch candidate) | [EXP-0686](../experiments/EXP-0686-rom1-owner14/) |

### HERO-265

Composed from published bodies; no new window.

- The award. The kill award `R1054` pays `ftol(XPvalue × 0.5)` from the victim's `+0x1c`; the sink `R0810`
  scales it by `Mind/30.0 + 0.25` and truncates; the cap `R2313` bounds it by `S(L+1) - S(L)` for the killer's
  current level L, divided by 5 when `[L00285]+0xc` is nonzero (`HERO-209`). None of the four bodies (award, two
  sinks, cap) reads the Player kill counters `+0x48`, `+0x4c` or the Diary (`HERO-209`).
- The rule. The same victim pays the same amount the first and the hundredth time, until the cap binds; earlier kills
  change the result only by having raised the killer's experience and so its level L (`HERO-209`). A victim's
  `XPvalue` comes from its own row and, for a hero, from its experience slots 1..5 (`HERO-GENERAL-091`), not from the
  killer's history.
- The list that exists. After the award the death processor `R0427` adds 1 to the killer Player's `+0x4c` (victim
  type 0x21..0x3f) or `+0x48` (other types) and calls the Diary tally `R1484` (`HERO-209`). The tally raises the
  victim row's dword to at most 17 and lowers its word toward zero (`SAV-842`); on a change of the count's half it
  sends opcode 186, whose words set the client's per-type knowledge level for the unit panel (`SAV-845`, `SAV-996`).
  The Diary is read by the tally notice, the join send and `#modify +knowledge` in the claims cited (`SAV-845`,
  `UNIT-148`, `MENU-114`); no census of readers of `Player+0x40` was made (Medium). The nibble `min(kills>>1, 7)` for
  hero-typed kills is the older read of the same consumer (`UNIT-147`).
- Another object. The actor Diary at `actor+0x1e4` (`SAV-982`, `SAV-983`) is a different Diary; it is not covered by
  this card.
- SAV record and field. The Diary is `Player+0x40`, written by the third tail call of `Player::Serialize`
  (`SAV-PLDIARY-054`): a dword array of kill counts per Units and Humans row (119 entries, capped at 17), a word array
  of remainders and a trailing reference that LOAD remaps (`SAV-1172`, `SAV-847`, `SAV-DIARY-042`). So it is kept
  across SAVE and LOAD.
- Mission change. Single-player mission entry reuses the campaign participant Player and the cull keeps it and its
  Diary; a new campaign builds a fresh Player with a zero Diary (`UNIT-148`).

**Extends.** `HERO-209` (the Diary's persistence and its readers are added), `UNIT-148`, `UNIT-147`.

**Confidence.** High for the award, sink and cap bodies and for the Diary's place in `Player::Serialize`. Medium that
no other routine adjusts the paid amount by kill history: the population is the four bodies of `HERO-209`, not a
census of experience writers. Medium that the paid amount depends on earlier kills only through the level: `XPvalue`
(`+0x1c`, no census of writes; `HERO-216`) and Mind were not shown constant (`HERO-209`). Medium for the carry across mission entry (`UNIT-148`: not every entry path traced) and
for the save of `+0x48` and `+0x4c`, which is not read here.

**Unknown.** The run that settles it: in the original, a hero with fixed Mind kills ten units of one type in a row;
record the experience after each kill; save, load and kill one more; then enter the next mission and kill one more.

## The relation an experience award reads

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-XPCELL-202 | Experience is refused on bit 1 of `matrix[source player][payer player]`: the struck or killed side's row, not the payer's. | High | ● active (branch candidate) | [EXP-0647](../experiments/EXP-0647-rom1-xp-relation/) |
| HERO-XPKILL-203 | Both refusals need source health >= 0: a kill award that is paid, and a strike leaving -9..-1, skip them (spell producers: `AI-1916`). | High / Medium | ● active (amended, branch candidate) | [EXP-0647](../experiments/EXP-0647-rom1-xp-relation/), [EXP-0809](../experiments/EXP-0809-runs-1a/EXP-0809.md), [EXP-0817](../experiments/EXP-0817-rom1-runs-8/EXP-0817.md), [EXP-0834](../experiments/EXP-0834-spell-after-order/EXP-0834.md) |
| HERO-XPMAP-204 | Loader-written bit 1 is one-sided in 9 ordered player pairs over 4 of 38 EN maps and in 6 over 3 of 34 RU maps (33 of which yield a type-5 record under this parser; `Horror.alm` yields none). | High | ● active (branch candidate) | [EXP-0647](../experiments/EXP-0647-rom1-xp-relation/) |

### HERO-XPCELL-202

- The sink `R0810` is `vt+0x5c` of both human vtables `L00002` and `L00003`
  (dwords read in both roots). It takes `(amount, source, slot)` and `RET 0xc`; `this`, saved at
  `L17653`, is the paying actor.
- After the type gate and the Mind scaling, with `source != 0` and `R1561(source)` false
  (`L17654`..`L17655`; `HERO-XPKILL-203`): `L17656`/`L04118` compare the two Player
  pointers at `+0x14`; equal jumps to the epilogue `L17657` and nothing is paid.
- A zero session pointer `[L00004]` skips the relation test (`L17658`/`L17659`).
- Row: `(i16)[source+0x14]+0x04` (`L17660`, `L17661`) times 50 (`IMUL …,0x32`, `L17662`),
  added to `[L00004] + 0xa9c4` (`L17663`). Column: `(i16)[this+0x14]+0x04` (`L17664`,
  `L17665`). The byte is read signed (`L04119`) and masked with 2 (`L17666`). Set: `JMP
  L17657` (`L17667`), no award and no later test. Clear: `L17668`, the award path.
- The cell is therefore `matrix[sourcePlayer][payerPlayer]`. The `.alm` loader writes row `idx`
  from player `idx`'s own scenario record (`AI-DIPLO-005`), so the refusal follows the struck or
  killed side's authored relation toward the payer. Bit 1 held only in the payer's row does not
  refuse; bit 1 held only in the source's row does.
- The award routines pass the struck or killed actor as `source`: the blow award `R0870`
  (`vt+0x64`) pushes its target (`L17669`/`L17670`), the kill award `R1054`
  (`vt+0x60`) its victim (`L17671`/`L17672`). The cast award `R1053` (`vt+0x68`)
  leaves `EDX`, `0` and the amount as the sink's three arguments, on the reading that `L16239`
  (unread) takes the two pushes `(EAX, 1)` as at its two other call sites; the sink's `RET 0xc`
  fixes the count. Medium for the helper's argument count; the sink's own refusal, which tests
  `source != 0` at `L17654`, is High.
  These are the three callers read; direct callers of `vt+0x5c` other than the three award
  routines were not enumerated.
- In the sink's 339 listed instructions the only `[L00004]` loads are `L17658` and
  `L17673`; the later `+0x14` reads (`L17674`, `L17675`, `L17676`, `L17677`) follow
  the award store `L08072`/`L03945`
  (`experiments/EXP-0342-effect-source-consequence/evidence/instructions.tsv` lines 1581-1919,
  339 rows).
- EN and RU `rom.exe` are one image (equal SHA-256); the windows holding these bodies hash equal
  in both roots.

**Confidence.** High. The refusal window is read in two decoders (a Ghidra listing and an
independent Capstone audit, every instruction PASS), and the jumps, the stride, the base and the
mask are byte-verified against the image by an earlier code-identity check. The reverse
orientation is excluded instruction by instruction: the row is computed from the stack argument
`[EBP+0xc]`, the source, and the column from `[EBP-0x24]`, `this`.

**Amends.** `AI-DIPLO-005` and `HERO-AGGRO-028`'s amendment say the engine indexes `[me][him]`.
That is the acquisition filter's orientation. The experience refusal indexes the other way from
the payer's view: row = the struck or killed actor's player. `HERO-KILL-027` names this bit-1
refusal without its cell.

### HERO-XPKILL-203

- `R1561` returns `(i16)actor+0x94 < 0` (`L17678`..`L17679`). The sink tests it on the
  source at `L17680` and, when true, jumps past both refusals to `L17668`. A source at
  exactly 0 keeps both refusals.
- Blow: the strike `R0246` records `preHealth <= 0` (`L04106`..`L04396`), subtracts the
  damage from `target+0x94` (`L04164`), may run a weapon-borne spell `R0002`
  (`L03045`), and calls `vt+0x64` only when damage > 0, the target was alive before the blow
  and `target+0x94 > -10` now (`L04107`..`L04400`). Through the strike `R0246`, a blow
  leaving -9..-1 pays and skips both refusals, 0 or more keeps them and -10 or below pays no blow
  award. Other producers of `vt+0x64` (effect-side damage, Drain Life, Slow, Stone Curse, Curse,
  Poison Cloud) were not followed; their source health at the call is unread.
- Kill: the death arm of the actor tick sets `actor+0x54 = 0x10` and tears the actor down only
  when `actor+0x94 <= -10` (`L04387`..`L01924`; non-ground movers are first set to -1000 at
  `L04398`). The delayed death processor `R0427` acts on `+0x54 == 0x10`
  (`L17681`..`L17682`). The kill award is paid only for a credited actor at `victim+0x40`
  whose Player is non-null (else the credit is cleared, `L17683`..`L17684`), with type
  `0x21..0x3f` (else skipped) and non-negative health (else the credit is cleared, `L17685`);
  the kill award itself needs the victim's Player non-null (`L17686`) and refuses on `+0x5c`
  with multiplayer (`L17687`..`L17688`). Then the processor calls the killer's
  `vt+0x48(victim)` (`L08088`, no field store in its 27 instructions; its callee `R0449` was
  not read) and `vt+0x60(victim, (i8)victim+0x48)` (`L17689`). A kill award that is paid
  reaches the sink with the victim's signed health below zero and so passes neither refusal (High
  for the predicate and the death-arm test; Medium that no other writer of `+0x54 = 0x10` and no
  unread helper changes this). The award itself has further gates.
  The teardown's one `+0x94` store writes -50 (`L16827`).
- A ground actor felled to -9..0 is not torn down by this arm while its health stays above -10,
  so, through this arm, the kill award waits for that (Medium: writers of `+0x54 = 0x10` other
  than `L01710` and the teardown were not censused); the blow award of the felling blow is paid
  at once.
- Other reads on the path, none a relation cell: the blow award needs the victim's Player
  non-null with `+0x28 != 0` (`L16266`..`L16267`); the blow and kill awards refuse when that
  Player's `+0x5c` and `[L00285]+0x0c` are both nonzero (`L12729`..`L17690`,
  `L17686`..`L17688`); the cap `R2313` divides by 5 on `[L00285]+0x0c`. The damage
  routine `R0265` (`vt+0x4c` of all three vtables) references neither `L00004` nor
  `0xa9c4` in its 424 listed instructions except the tail call `R0226` (`L00875`), the
  flip `HERO-AGGRO-028` describes: it sets bit 0 only where bits 0 and 1 are clear, so it cannot
  create the bit-1 refusal.
- All named bodies hash equal in the EN and RU images.

**Confidence.** High for the predicate, the two thresholds and the instructions of both routes /
Medium that no other relation read changes the payment: the helpers of `R0265`
(`R0254`, `R1050`, `R0861`, `R0416`, `R0442`, `R0473`, `R1347`), the
weapon-spell call `R0002`, the notification `R0561`, the callee `R0449` of
`L08088` and the death processor's calls before `L17689` were not read; and that the kill award always sees a source below zero:
writers of `actor+0x54 = 0x10` other than `L01710` and the teardown it calls were not censused.

**Amends.** `HERO-SKILLGATE-074`'s "an already-dead source bypasses both" is exactly a signed
health below zero; a source felled to exactly 0, dead by the death arm's `<= 0`, keeps both
refusals. `HERO-KILL-027`'s two refusals never apply to the kill award.

**Amended.** `MAGIC-1139`: between health below 0 and the release from the live list a spell, and as read a weapon blow, can still rewrite the credit; two kill awards went to a mage whose bolt hit the body in that span.

**Amended.** EXP-0809. The blow that leaves an allied victim at -9 to -1 pays x = chop(0.5 * V * d / M + 1) with V the victim's `+0x1c`, d the whole damage of the blow, not cut to the health that was left, and M its maximum health; the sink pays min(chop(x * (Mind/30 + 0.25)), step), step being the experience between the current skill level and the next, a fifth of it in a network game. It needs a victim whose Player has `+0x28` nonzero, a fighter whose skill of the weapon is below 100, and a victim above 0 before the blow. A mage's plain blow pays 0. So a blow of yours that leaves your own party member at -9 to -1 pays nothing, because your Player's `+0x28` is 0; the award is for an allied Player with `+0x28` nonzero.

**Amended.** `AI-1916` follows the other producers. Direct damage and the poison tick store the loss before the offer, so a hit that leaves the victim below 0 skips both refusals. Drain Life offers before the loss. Slow, Stone Curse and Curse take no health and offer trunc(0.03 x greatest health) as if lost, with the present health.

### HERO-XPMAP-204

- Input: every `*.alm` in each root's directory and every `M7R` entry of its `scenario.res`; EN 38
  maps, 191 player records; RU 34 maps, 166 records. Each map's SHA-256 is in
  `evidence/probe/maps.tsv`.
- Method: replay of the loader store `AI-DIPLO-005` names (`matrix[idx][k+1]` = low byte of the
  record's word `k`, then `matrix[idx][idx] = 2`), then a count of ordered pairs `(p, q)`,
  `p != q`, with bit 1 set at `[p][q]` and clear at `[q][p]`.
- EN: 866 ordered pairs, 37 with bit 1, 9 one-sided, on `Cross.ALM` (3), `scenario.res:90.alm`
  (4), `scenario.res:60.alm` (1) and `scenario.res:131.alm` (1). RU: 744 ordered pairs, 30 with
  bit 1, 6 one-sided, on `SCENARIO.RES:90.alm` (4), `:60.alm` (1) and `:131.alm` (1). The EN
  totals 866, 37 and 102 bit-0 disagreements equal `AI-DIPLO-005`'s.
- Example pairs `[row][column]`: `Cross.ALM` player 2 to 3 is 2 and 3 to 2 is 0;
  `scenario.res:131.alm` 7 to 3 is 2 and 3 to 7 is 1. On the second, by `HERO-XPCELL-202`, a
  player-3 actor striking a player-7 actor is refused and a player-7 actor striking a player-3
  actor is paid.
- Roots: 30 maps hash equal; `scenario.res:100.alm`, `:140.alm` and `LuMoir.alm` differ with
  equal counts; `Cross.ALM`, `Tomb.ALM`, `Beast.ALM` and `Kids2.ALM` are EN only; RU
  `Horror.alm` (262 876 bytes, other bytes than EN) yields no type-5 record under the record walk,
  so it contributes no pair.

**Confidence.** High for the counts over the loader-written matrix: the store is replayed as read
and the EN totals reproduce an independent earlier count.

**Unknown.** A mission join rewrites cells between human participants and a reference player
(`AI-DIPLO-005`), and script action 10 can change a cell; the counts are the loader's, not those
of a running mission. Whether RU `Horror.alm` loads players by another route is not read.

## A Human's kill value against skill gain and item change (EXP-0705)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-268 | Human equip and remove slots (`R0933`, `R0975`, `R0934`) call no actor slot `0x54`; using up an item does and rewrites kill value `+0x1c`. An equip or a removal leaves `+0x1c` alone unless the item has a price Effect. | High / Medium | ● active (amended) | [EXP-0705](../experiments/EXP-0705-rom1-magic-2/), [EXP-0808](../experiments/EXP-0808-gaps-town/), [EXP-0830](../experiments/EXP-0830-leaves-price/EXP-0830.md) |

### HERO-268

Listings `evidence/n5/listings/w-R0933.txt` (25 instructions to `ret 4`), `w-R0975.txt` (21, to `ret 4`),
`w-R0934.txt` (18, to `ret 4`); census `evidence/n5/dwordrefs.tsv`. Older claims: `HERO-216`, `ITEM-EQUIP-006`,
`SAV-EQUIPCALL-554`, `ITEM-HUMEQ-030`, `ITEM-162`, `MOVE-309`, `UNIT-PLACEFRONTIER-099`, `HERO-209`, `ITEM-ARMFOLD-033`,
`ITEM-USE-113`, `ITEM-CORPSE-034` (`older-claims.tsv`).

- Slots. The image holds `R0933` at `L17891` and `L17890`, `R0975` at `L21839` and `L21840`, `R0934`
  at `L21841` and `L21842`, and `R0978` at `L21843` and `L21844` (`dwordrefs.tsv`, `.rdata`): slots `+0x38`,
  `+0x3c`, `+0x40` and `+0x54` of the tables `L00002` and `L00003`.
- `R0933` (slot `+0x38`) tests the item with `R0214` against the string at `L04584` and on both branches calls
  the item's `vt+0x38` with the actor (`L21845`, `L21846`), then returns.
- `R0975` (slot `+0x3c`) calls the actor's own `vt+0x38` with the item (`L21847`) and, for a non-null result, calls
  `R0929` on the container `[actor+0x7c]` with it (`L21848`), then returns.
- `R0934` (slot `+0x40`) returns 0 for a null item; otherwise it calls the item's `vt+0x3c` with the actor
  (`L21849`) and returns the item.
- None of the three calls a slot of the actor other than `+0x38`, and none stores at `+0x1c`. The recompute is slot
  `+0x54`, `R0978`: `ftol(0.01 x` the five skill-experience dwords `+0x1d0..+0x1e0)` stored at `+0x1c`
  (`HERO-216`, `ITEM-ARMFOLD-033`). The Unit table's wrappers `R0931`, `R0976`, `R0932` do call slot `0x54`
  (`HERO-216`), where the Unit's slot is a stub; the Human table replaces them with these three.
- Skill gain. The sink `R0810` adds to `+0x1cc+4i` and calls `vt+0x50`, not `vt+0x54`; the derive `R0280` stores
  no `+0x1c` (`HERO-216`). An item's own `vt+0x38` (the weapon's `R0850`) calls the actor's `vt+0x50`
  (`UNIT-PLACEFRONTIER-099`), the derive, not `vt+0x54`.
- So after a skill gain a Human's `+0x1c`, which the kill award halves (`HERO-209`), holds the value of the last slot
  `+0x54` call: the template build (`R0656`) or an item use (`R0935` at `L18679`), or a price Effect's add
  (`L18680`, `HERO-216`). The three bodies read here do not change it. The recompute sources named are the item use
  (`L18679`), the template build and a price Effect (`HERO-216`); the 34 other `+0x1c` stores stay unread. An equip or
  removal leaving the value unchanged is Medium, since the item's own `vt+0x38` and `vt+0x3c` bodies other than the
  weapon's are not read.

**Confidence.** High for the three bodies, the slot positions and the item use, each read to its return or listed by the census. Medium for the conclusion: the 34 other `+0x1c` stores of `HERO-216` and calls through a pointer are not read here.

**Unknown.** Nothing the question asks.

**Amends.** `HERO-216`: the Human equip and remove slots are read and call no slot `0x54` and store nothing at `+0x1c`.
**Extends.** `ITEM-EQUIP-006`, `SAV-EQUIPCALL-554`; both already say the Humanoid and Human wrappers omit the trailing
`+0x54` call (High / Medium), which this read confirms from the bodies. `ITEM-USE-113` (potion use commits through
`Item::Equip`) and `ITEM-CORPSE-034` (the strip call at death) are older reads of the same slots.

**Amended.** EXP-0808 Q2. What the player sees: a potion drunk before he falls brings his price up to date for the killer; changing weapons does not. Use at `R0935` calls actor `+0x54` after the effect loop on positive health. Of the seven callers of slot `0x54` that `HERO-216` left, `R0883`, `R1038`, `R1035` and `R1627` call it on an item or an Effect, `R0932` is the Unit wrapper that the Human table replaces, and `R0184` and `R0656` build an actor. The price arm adds its operand at `L18680`.

**Amended.** `HERO-453`: the Armor, Shield and Weapon bodies of both slots are read whole. None stores at `+0x1c` or calls slot `0x54`; only the walk over the item's Effects can. The clause on an equip is High. No installed item has a price Effect.

## Serializer call sites and a map-placed hero's first equipment message (EXP-0706)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-271 | No rel32 call of R0059 lies in R0128..L16573 (51 sites: 20 push -1, 23 a register); whether a placed hero's first equipment message comes from outside is Medium. | High / Medium | ● active | [EXP-0706](../experiments/EXP-0706-rom1-magic-3/) |

### HERO-271

Census `evidence/n4/pushes.tsv` (51 rel32 call sites of `R0059` with the push immediates of the 8 preceding
instructions); derived `evidence/derived/d1-counts.tsv` (`n4_rel32_sites_R0059` 51, `n4_sites_R0128_L16573`
0). Older claims: `MAGIC-426`, `HERO-189`, `HERO-191`, `ANIM-129`, `ANIM-117`, `UNIT-239`, `MISSION-108`
(`older-claims.tsv`).

- Masks. Taking the first push of six or more hex digits as the mask: `ffffffff` at 20 sites, `bf7fff7f` at 5,
  `1f001304` at 2, `a08000` at 1, and no such immediate (a register or a stack value) at 23 (20 + 5 + 2 + 1 + 23 =
  51; a recount of `pushes.tsv`). `MAGIC-426` counts "27 of the 51 sites pass -1 or a register mask"; here -1 is 20 and
  a register or stack value 23, 43 in all. The two readings differ and `MAGIC-426` does not state its rule for a
  "register mask"; the committed `pushes.tsv` gives 43 under the first-push rule above, and the disagreement is left
  Unknown.
- Map placement. No rel32 call site lies in `R0128..L16573`, which holds the loader `R0128` and the spawner
  `R0151` (`UNIT-239`). The census covers rel32 calls of `R0059` only; calls through a register or a vtable
  slot, and other senders of `0x76` or `0x9c`, are outside it. That the first field and equipment messages of a
  map-placed hero are sent by a caller outside the zone is therefore Medium: the spawner derives the class and places
  the actor without a rel32 serializer call of its own.
- Order. `MAGIC-426` reads one serializer call queuing the field message before the equipment message, and a
  creation that derives class 1 or 23 over empty slots; on the local path the command, the actor walk, the flush and
  the client dequeue run in that order in one timer step (`MISSION-108`). Which caller sends first for a placed hero,
  and whether a producer runs before that equipment message is handled, is not read.

**Confidence.** High for the census and its zone count (51 sites, 0 in the zone). Medium for "the first message comes
from outside the zone": a call through a register or a vtable slot, and other senders of `0x76` or `0x9c`, are outside
a rel32 census, and the zone end `L16573` is the older zone of `EXP-0705`, not a routine boundary read here.

**Unknown.** Settle with the original: a map placing an npc with the `Hero` flag and a weapon; on the first frames
record the drawable's `+0x20`, the first `0x76` or `0x9c` message for that unit and the first attack or cast it
starts.

**Amends.** None; the count of `MAGIC-426` (27) is stated beside this one (43) and left Unknown. **Extends.**
`MAGIC-426`, `HERO-189`.
## Spellbook array allocation sites (EXP-0707)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-274 | `R0842` has no rel32 call site and no image dword; of 8 rel32 calls of `R0462` (the Spellbook constructor, SAV-EMBED-039), 7 are followed by a `+0x140` store, `L21949` in `R0656` among them. | High / Medium | ● active | [EXP-0707](../experiments/EXP-0707-rom1-magic-4/) |

### HERO-274

Tables `evidence/n1/callers.tsv`, `evidence/n1/dwordrefs.tsv`, `evidence/n2/callers.tsv`,
`evidence/n3/dispstores.tsv`; counts `evidence/derived/d1-counts.tsv`. Older claims: `MAGIC-BOOK-002`, `SAV-1029`, `AI-842`, `SAV-EMBED-039`, `UNIT-167`, `UNIT-SPELL-007`
(`older-claims.tsv`).

- `R0842`: 0 rel32 call or jump sites and 0 image dwords equal to its address (`d1-counts.tsv`).
- `R0462`: 8 rel32 sites (`L21950`, `L21951`, `L21952`, `L21953`, `L21954`, `L21955`, `L21956`,
  `L21957`). Within about 0x40 bytes after each, a dword store to displacement 0x140 follows seven of them:
  `L21958`, `L21959`, `L21960`, `L17378`, `L21961` (inside `R0842`), `L21949`, `L21962`. None follows
  `L21956`.
- First learn. `SAV-1029`'s census of the setter `R0464` (33 sites) places one in `R0656` (`L08852`), one in
  the routine holding `L21958` (`L08848`) and one after `L21959` (`L08851`); the spawn routine `R0184`
  holds 26.

**Confidence.** High for the two censuses (direct rel32 sites and image dwords; a call through a register formed
elsewhere is outside both). Medium that each `+0x140` store writes the constructed array into a unit's book: the
base registers are not traced. Which of these routines builds a generated companion, and whether its first learn is
the `L08852` setter call, is not read here (the registry's description of `R0656` is a finding aid only). Read in the EN `rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`, `rom_exe_ru_equals_en`), which is not a second witness.

**Unknown.** Settle with the original: generate a companion, then dump its `+0x140` array and spell slots before and
after its first level-up.

**Amends.** None. **Extends.** `MAGIC-BOOK-002` (its `callto` census of `R0842` finds 0 hits; this card adds the dword census, also 0), `SAV-1029`, `AI-842` (the 8 sites of `R0462` and the receiver at `actor+0x140`), `SAV-EMBED-039` (`R0462` builds the Spellbook, not re-read here).

## Spellbook allocation conditions at the eight constructor sites (EXP-0708)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-277 | Of 8 `R0462` sites, 3 allocate only when `+0x140` is 0 (`L21951`, `L21953`, `L21954`); `L21952`, `L21955`, `L21957` allocate on other tests; `L21950` and `L21956` on none. | High / Medium | ● active | [EXP-0708](../experiments/EXP-0708-rom1-magic-5/) |

### HERO-277

Listings `evidence/n2/listings/w-L22009.txt`, `w-L22010.txt`, `w-R0842.txt`, `w-R0184-0.txt`, `w-R0656-0.txt`,
`w-R0656-1.txt`, `w-L22011.txt`, `w-L19450.txt`; census `evidence/n1/callers.tsv`, `evidence/n1/dispany.tsv`,
`evidence/n1/entries.tsv`; counts `evidence/derived/d1-counts.tsv`. Older claims: `HERO-274`, `AI-843`, `AI-842`,
`HERO-271`, `HERO-163`, `MAGIC-BOOK-002`, `AI-969`, `AI-1268`, `MAGIC-484`, `UNIT-169` (`older-claims.tsv`).

- Absent-book sites. Each compares `+0x140` with 0 and skips the allocation when it is nonzero, then allocates 0x1c
  bytes (`R1147`), constructs with `R0462` and stores the result at `+0x140`:
  - `L21951` (routine `R0461`): `cmp dword ptr [eax + 0x140], 0` at `L22009`, `jne L22012` at `L22013`;
    store `L21959` to `[[ebp-0x1c]+0x140]`; then byte `+0x4c` |= 2 (`L22014`).
  - `L21953` (routine `R0184`): `cmp dword ptr [edx + 0x140], 0` at `L22010`, `jne L22015` at `L22016`;
    store `L17378` to `[[ebp-0x124]+0x140]`.
  - `L21954` (routine `R0842`, receiver `ecx` saved at `L22017`): `cmp dword ptr [eax + 0x140], 0` at
    `L22018`, `jne L22019` at `L22020`; store `L21961`; byte `+0x4c` |= 2 (`L22021`). `HERO-274`: `R0842`
    has no rel32 site and no image dword.
- Sites with another test and no `+0x140` operand before the store (`d1-counts.tsv`: 0 in each chain from the entry):
  - `L21952` (`R0184`, chain from the entry): `cmp dword ptr [eax], 0`, `jle L22022` (`L22023`, `L20289`) on
    the dword returned by `R0476` with `[[ebp-0x124]+0x3c]+8` and 0x30 (`L20288..L12604`; `R0476`'s body is
    not read); then `+0x4c` |= 2 and the allocation; store `L21960`.
  - `L21955` (`R0656`, chain from the entry): `movsx ecx, word ptr [eax + 0x9c]`, `test ecx, ecx`,
    `jle L13972` (`L04499..L04442`); then `+0x4c` |= 6 and the allocation; store `L21949`.
  - `L21957` (`Unit::Serialize` `R0210`): the byte `R1581` reads from the archive into `[ebp-0x14]`
    (`L22024`), `test eax, eax`, `je L22025` (`L22026`, `L17062`); store `L21962`, then `+0x140` is read
    again (`L22027`).
- No test: `L21950` in the builder `R0914`, which stores `+0x140` in an actor it has just built (`AI-843`; no window
  here); `L21956` in `L22011`, read whole (30 instructions to `ret` at `L22028`): it allocates, constructs and
  returns the object and stores nothing at `+0x140`.

**Confidence.** High for the listed compares, branches and stores, and for the absence of a `+0x140` operand before the
store in the two chains read from their entries. Medium that each compare and its store address one object: the
compare's base register and the store's frame local are not traced to one value. Medium for which units reach each
routine: the callers of `R0461` and `L22011` are not censused, and what `R0476` returns for slot 0x30 is not
read. The four untested stores write `+0x140` without reading it first; whether an older book can be there at that
moment is not read. Medium for the no-test of `L21950`, which is `AI-843`'s (High / Medium), not read here. Read in
the EN `rom.exe`; the RU `rom.exe` has the same SHA-256 (`d1-counts.tsv`), which is not a second witness.

**Unknown.** Settle with the original: place a unit whose Units row has a spell slot and load a party hero with mana;
dump `+0x140` before and after each, and after a save and load.

**Amends.** None. **Extends.** `HERO-274` (the condition before each of its 8 sites), `AI-843`.

## Original corpse decay cadence run (EXP-0710)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-283 | EN run: a monster poked to -1 health took stage 1, ran its timer 11 to 0 one per sub-tick, lost 1 health per 4 full ticks to -10, then 1 per 2; stage 2, 3, 4 came at -11, -21, -41; one poked to 0 stayed at stage 1. | High / Medium | ● active | [EXP-0710](../experiments/EXP-0710-rom1-runs-stories/) |

### HERO-283

Setup and tables as `SAV-1695` (`evidence/derived/l1/corpse.tsv`, `cadence.tsv`): the trace of `R0193` (every
sub-tick) read the tracked corpse block; 16 sub-ticks make a full tick.

- Run 83, poked to -1 at full tick 4551. The next sub-tick set stage `+0x13c` 1 and timer `+0x6c` 11; the timer fell
  by 1 on each following sub-tick to 0 (full tick 4552). From the first decrement to -10, 8 gaps of 4 full ticks,
  then -11 in the same full tick as -10 with stage 2, and from there one step per 2 full ticks (102 steps before the
  first SAVE/LOAD, 25 and 21 after the two LOADs). Stage 3 at -21 (full tick 4604), stage 4 at -41 (4644).
- Run 79, poked to 0, first traced at full tick 4413 with stage 1 and timer 11; the timer ran to 0 as above; health
  stayed 0 and stage 1 for 376 full ticks, and for 51 and 44 traced full ticks after the LOADs of C and B; it stayed
  on the tick list.

**Confidence.** High for the values of this run. Medium as a rule: one run on EN, two monsters of one type, deaths by
a health poke; the 4-to-2 change is read as the move to the dead list from the list membership after LOAD
(`SAV-1695`), not from a breakpoint on the move.

**Unknown.** The cadence for a blow that leaves health far below zero, for a Human, and the routine that moves the corpse
at -10. Settle with a breakpoint on the dead-list insert during an original run.

**Amends.** `HERO-DECAY-069`: its one point per fourth full tick holds from the poke to -10 in this run and not below; from -11 the run reads one per two. **Extends.** `SAV-1695`. **Consistent with.** `HERO-207`, `HERO-ZERO-070`, `AI-1260`.

## The counters of a Player (EXP-0773)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-286 | ROM1 Player counters: +0x48 kills of other types, +0x4c kills of types 0x21..0x3f, +0x54 deaths of the primary hero. One reached raise each (Medium: a census; +0x48 has a second, no way found). Else constructor, character file, LOAD. | High / Medium | ✔ promoted | [EXP-0773](../experiments/EXP-0773-left-rows-1/) |

### HERO-286

Windows `evidence/nav/r3-rom1/q21-*.txt`; censuses `q21-disp-48.txt`, `q21-disp-4c.txt`, `q21-disp-54.txt`.

| Writer | `+0x48` monsters | `+0x4c` players' characters | `+0x54` deaths |
|---|---|---|---|
| constructor `R0201` | 0 at `L24734` | 0 at `L24735` | 0 at `L24736` |
| raise by 1 | `L24737` | `L17306` | `L22274` |
| character file or join, `R1378` | `L24738` | `L07311` | `L23865` |
| LOAD `R0415` | `L24739` | `L17307` | `L24740` |

- Kills. The death pass `R0427` raises only when the victim's credit `+0x40` names a unit of type 0x21..0x3f with health not below 0 (`L24741..L24742`). The victim's type
  picks the counter. So a kill by a hired man or a creature is not counted, and a hero of the computer counts as a player's character.
- Deaths. The teardown adds 1 to the Player whose `+0x34` is the torn-down unit, in every mode.
- A second raise of `+0x48` stands in `R1495`, the experience slot `+0x5c` of the plain Unit class (`q21-unittable.txt`). The three calls of that slot found for units are in the
  Human's award bodies, so no way to it was found (Medium).
- SAVE writes `+0x54` and `+0x4c` as 16-bit words, not above 32767 (`L24743..L24744`), and `+0x48` as a whole dword mixed with a constant (`L24745..L24746`).
- Neighbours. `+0x50` is the full tick at which the player left (`L16797`), 0 from the constructor. `+0x58` starts at 95 (0x5f) and is the autoheal setting (`MENU-221`). The export takes `+0x38`, `+0x48`, `+0x4c`, `+0x54`
  (`L24747..L24748`).

**Confidence.** High for each writer named and for the meaning of the three words. Medium that no other writer exists: the censuses list operands with these displacements, and a copy of
a whole block would not show.

**Unknown.** Nothing the question asks.

**Amends.** `HERO-215` (`+0x54` counts deaths, now High). **Extends.** `HERO-209`, `HERO-265`, `PARTY-CARRY-005`, `MENU-555`.

## Unread routines of windows, Shop, network and archives (EXP-0790)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-319 | ROM1 voices of the eight hero banks: the start makes only the names. A file is read at the first request for it and kept until the program ends. A missing file is silent, with no message, and is looked for again at each request. | High | ● active (branch candidate) | [EXP-0790](../experiments/EXP-0790-unread-h/) |

### HERO-319

Windows `q7-*`; callers `q7-who`.

- **Names.** `R0585` in the start step `R2048` calls `R0583` eight times. That makes eleven sample objects per bank from the patterns of `HERO-FIGURE-061`. The constructor `R0584` stores the name and two zeros and opens nothing.
- **First request.** `R0386` calls the loader `L22792` while the object's loaded field `+0xc` is 0. The loader opens the file, makes the sound buffers and sets the field.
- **Missing file.** The loader returns with the field still 0, and the request ends without a sound. The next request opens the file again.
- **End.** `L23745` frees the table of effects and then the eight banks, eleven samples each (`L25201`). Its one caller is the destruction of the main window. No end of a mission frees a voice.
- **Users of the banks.** `R0577` picks one; it is called at eight places.

**Confidence.** High. The loader, the request and the freeing were read.

**Unknown.** Nothing the question asks.

**Extends.** `HERO-FIGURE-061`, `ANIM-439`, `TOWN-731`.

## Unread routines of the client, sixth part (EXP-0792)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-329 | ROM1: only loading a character file and making a character set a unit drawable's look through class slot +0x54, always to 1 ("only": Medium). The arm L17160 belongs to sacks, L17162 is a destructor. | High / Medium | ● active (branch candidate) | [EXP-0792](../experiments/EXP-0792-unread-j/) |

### HERO-329

Windows, tables and censuses `q6-*` of `evidence/windows.tsv` (plan r6).

- **Slot `+0x54`.** `R0664` takes ten values (`evidence/slot54-callers.tsv`). The second goes to `+0x20` and `+0x24`. Two calls through the slot pass ten values: `L25199` (a character file is loaded) and `L25200` (a character is made). Both follow the constructor `R0593` at once, and
  both pass 1 for the look, 1 for the number and the first entry of the player table.
- **Sack.** Kind 0x7a leads to `L04890`. Its drawable is found by number; if there is none, the sack constructor `R1014` makes one (`L04896`). `+0x20` there is the size step of the sack (`ITEM-136`), at most 5. A hero is not meant.
- **`L17162`.** One jump to the destructor `R0893`. Its caller is the deleting destructor `L25202` in the flyer table. The copy routine at `L02805` is a separate one, `R0596`; no call and no address of it was found in the image.
- **Bridges.** In the tables of the two wooden bridges and of the structure with its own size, the slot stores width and height (`L25203`). No call with two values was found.

**Confidence.** High for the two calls, the sack and the destructor. Medium for "only": the calls of this slot number are 41 routines, sorted by the values they pass and by the class of the object.

**Unknown.** The 1543 stores outside the bands of `HERO-188` stay unsorted.

**Amends.** `HERO-188`: its three open points.

**Extends.** `ITEM-136`, `TERR-STRUCT-105`.

## Unread routines of the client, seventh part (EXP-0796)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-349 | ROM1 multiplayer: a kill of a non-humanoid creature pays its whole XPvalue in gold to the killer's Player, if the killer is a humanoid or a hero. The creature's owner is not asked and loses nothing. A creature that kills pays nobody. | High | ● active (branch candidate) | [EXP-0796](../experiments/EXP-0796-unread-n/) |

### HERO-349

Windows and tables `q2-*` of `evidence/windows.tsv` (plan r2).

- **Who kills.** The death step `R0427` (one call, `L01867`) takes the killer from the victim's field `+0x40`. The killer needs a Player, a type word from 0x21 to 0x3f and health that is not negative. Its class slot `+0x48` is then called with the victim, before the
  slot of the experience.
- **The killer** is the actor last stored at the victim's `+0x40`: a blow stores it even on a failed roll (`AI-801`), and spell damage stores its caster (`MAGIC-473`). A dead caster whose spell lands later is paid nothing if its health is negative at the death step. On the
  two paths of the Drain Life arm read by `AI-826` nothing is stored (Medium beyond the arm), so an earlier attacker stays in the field.
- **Payment.** `L08088` fills that slot for the humanoid and the hero classes (`L00002`, `L00003`). It pays only while `[L00285]+0xc` is not 0, that is in a multiplayer game, only for a victim that is not of a humanoid class (slot `+0x30`), and only while the
  killer's health is not negative.
- **Amount.** The victim's `+0x1c`, whole, is added to the money `+0x38` of the killer's Player (`R0449`). That field is the last of the type record's stream and is the XPvalue column (`HERO-KILL-027`). There is no factor and no draw.
- **No text.** The money goes out as message 0x67 with the flag that keeps the "gold" line away (`ITEM-PICKTEXT-145`).
- **Owner.** No compare of the two Players was found on the way. A creature of another player, and the killer's own creature, pay the same. On this path the owner's money is not touched, and no third player gets a share.
- **A creature as killer.** The plain unit class has an empty slot `+0x48` (`L08087`) and an empty experience slot (`R1554`), so a monster or a summoned creature pays nobody, its owner neither.
- **Single player.** This route pays nothing there.
- **Besides.** The gold sack that a dead creature leaves is a different matter (`ITEM-DEATH-012`). Of the 14 direct calls of `R0449`, this one alone follows a kill (`q2-callers-R0449`).

**Confidence.** High: the step, the payment and the three class tables are read to their ends, and no other of the 14 direct calls of `R0449` follows a kill; a direct store to Player `+0x38` elsewhere was not censused.

**Unknown.** Nothing the question asks.

**Extends.** `HERO-KILL-027`, `HERO-XPKILL-203`, `SAV-958`, `ITEM-PICKTEXT-145`, `AI-801`, `AI-826`, `MAGIC-473`.

## Unread routines at L25878 to L06030 (EXP-0804)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-389 | ROM1: for a "Hero" template name with no dot the code takes the dword before the female names, 0 at start, for a text and reads address 0xfffffff4. Not run: a fault is concluded from that; the end of the game is Medium. | High / Medium | ● active (branch candidate) | [EXP-0804](../experiments/EXP-0804-unread-v/) |

### HERO-389

Windows `q13-*` of `evidence/windows.tsv`; census `q13-abs-L25945`. The claim stands here because the session range is used up.

| Template name | Name of the person |
|---|---|
| `Hero...` without a dot | number -1, female: the dword `L09567` is taken for a text; no name |
| `Hero....f0`, `Hero....m0`, or a dot, a letter and no number | place 0 of the list: empty |
| `Hero....f1` to `f6`, `Hero....m1` to `m9` | that name of the list |
| `f7` and more, `m10` and more | "Unknown" |

- **Parts.** `R0656` sets the number to -1 and the sex to female, then looks for a dot. The letter behind it is the sex (`f` female, else male), the digits behind that the number.
- **Test.** The number is compared with 7 or 10 with a sign and only from above. So -1 passes.
- **The dword `L09567`.** The female list begins at `L07955`. In front of it stands the text `L25945` of 4 bytes, made by `L25145`. No instruction names `L09567`. The file has no bytes for this part of the data, so it starts as 0.
- **The read.** `R0906` copies a text by its counter 12 bytes before the letters. For the address 0 that is `0xfffffff4`, from which a fault is concluded.
- **Lists.** `L25946` makes the female one (`R1519`) and enters its end (`L25947`); `L25948` does so for the male one (`R1520`, `L25949`).
- **Reach.** No shipped name begins so (`SESS-NAMEGATE-033`). A changed map or `Data.bin` can have one: `R0497` is called for map units, script groups and men for hire.

**Confidence.** High for the number, the test and the read. Medium that the game ends: no handler above was looked for, and nothing was run.

**Unknown.** Nothing the question asks.

**Amends.** `SESS-NAMEGATE-033`: its Unknown is answered. **Extends.** `SESS-DEFNAME-032`.

## Panel ownership

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-394 | In ROM1, eight panel cleanups end at L25246 and three page cleanups, of tables R1312, L21316 and L07691, end at L26013. The members released before the common end differ. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### HERO-394

The eleven wrappers test bit 0 after cleanup. The 597550 wrapper calls R2006, which releases the array at +0x1bc and calls L25246 at L26993. Pointer cleanup through slot +0x4 passes 1 for each nonnull object. The group at +0x120 is a separate path from the arrays at +0x78.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L26994 | Run R2006 (597550, ends at L25246), then delete self on bit 0 | 0 | 597550+0x4 |
| L26995 | Run L26996, then delete self on bit 0 | 0 | L11781+0x4 |
| L26996 | L11781 calls L26997, zeroes +0x5c, calls L25246 | 1 (L26995) | - |
| L26998 | Call empty L26999, zero +0x60 | 2 (L25701) | - |
| L26997 | Release +0x60 through slot +0x4 and clear it | 3 (L26996) | - |
| L27000 | Run L27001, then delete self on bit 0 | 0 | 597640+0x4 |
| L27001 | 597640 calls L24952, clears +0x5c, destroys +0x60 via R2040, calls L25246 | 1 (L27000) | - |
| L27002 | Run L27003, then delete self on bit 0 | 0 | L11783+0x4 |
| L27003 | L11783 calls L27004 then L25246 | 1 (L27002) | - |
| L27004 | Release and clear +0x60/+0x68/+0x6c/+0x70, clear +0x74, release and clear +0x64, then five triples at +0x78/+0x8c/+0xa0 with step 4 | 3 (L27003) | - |
| R2372 | For +0x120..+0x130 step 4, resolve by R1476, invoke slots +0x48 then +0x34 through nonnull result member +0x8 and clear it, release and clear outer pointer | 1 (L13551) | - |
| L27005 | Run L27006, then delete self on bit 0 | 0 | 597730+0x4 |
| L27006 | 597730 passes +0x68 value to R0384, clears it, calls R2350, passes +0xa0, 0x14, 4 and L10166 to R1686, ends at L26013 | 1 (L27005) | - |
| L27007 | Run L21325 (L14068, ends at L25246), then delete self on bit 0 | 0 | L14068+0x4 |
| L27008 | Release and clear +0x60/+0x64/+0x8c | 3 (L21325) | - |
| L27009 | Run L27010, then delete self on bit 0 | 0 | 597830+0x4 |
| L27010 | 597830 calls 431340, clears +0x5c, destroys +0x60 via R2040, calls L25246 | 1 (L27009) | - |
| L27011 | Run 431480, then delete self on bit 0 | 0 | L27012+0x4 |
| L27013 | L27012 calls 431980 then L25246 | 1 (L27011) | - |
| L27014 | Run 432030 (597920, ends at L26013), then delete self on bit 0 | 0 | 597920+0x4 |
| L27015 | Run R1884 (L07729, ends at L25246), then delete self on bit 0 | 0 | L07729+0x4 |
| L27016 | Run 433150 (L07691, ends at L26013), then delete self on bit 0 | 0 | L07691+0x4 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The member offsets and loop limits separate the two five-way walks. Slot +0x4 pointers connect the deletion wrappers to their tables.

**Unknown.** Contents of the indirect targets at runtime.

## Display lookup

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-395 | In ROM1, the L11781 panel returns zero when its owner field +0x104 is zero and otherwise subtracts a further 12 pixels on each axis before the lookup. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### HERO-395

Slot +0x14 uses owner [+0x5c]. The coordinates come from L01257 and L01258 minus the first two outputs of R1224 on the rectangle at +0x8, minus 12 each.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27017 | Gate on owner +0x104, return zero or result of R0916 on owner pointer +0x94 | 0 | L11781+0x14 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The early return precedes both subtractions and both arguments reach the same call.

**Unknown.** The text returned for a particular character and pointer position.

## Character card layout

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-396 | In ROM1, the card reset prepares four text slots and four 32 by 32 rectangles separated vertically by one pixel. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### HERO-396

The reset sets +0x60/+0x64/+0x8c to zero and copies four fields at +0x3c through +0x48 of the object at L04369 into the resized array. Two geometry helpers distinguish translation from construction.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27018 | Return dword +3f54 through +0x6c | 1 (R1870) | - |
| L27019 | Resize +0x68 to four, set +0x7c..+0x88 to 30..33, build four rectangles from +0x90 with x=112..144 and top=49+33i | 2 (L21321) | - |
| L27020 | Translate a temporary copy through OffsetRect and return the output pointer | 12 (R1211) | - |
| L27021 | Store left, top, left plus width, top plus height. Return receiver | 8 (433390) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** The four pairs of edges give width and height 32 and a top increment of 33. The import identifies the translation operation.

**Unknown.** Which four labels appear in a given game.

## Generator tables

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-397 | In ROM1, two loops clear mask 2 on three and four consecutive dwords respectively. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### HERO-397

The paired operations called from R1879 preserve the other bits of each dword.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27022 | Through +0x14c, offsets 0, 4, 8 | 1 (R1879) | - |
| L27023 | Through +0x138, offsets 0, 4, 8, c | 1 (R1879) | - |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** Both use the same mask. Loop exits compare the byte index against 12 and 16.

**Unknown.** Meaning of this bit for each row.

## Page arrays

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-398 | In ROM1, two helpers called by 433390 resize 16-byte and four-byte rows with the same capacity rule. | High | ● active | [EXP-0805](../experiments/EXP-0805-families-a/) |

### HERO-398

Both update +0x10 unless the second argument is −1. Zero size releases storage and clears +0x4/+0x8/+0xc. Initial allocation uses the request. Growth past capacity copies old rows, zeroes the added rows and frees the old buffer. The increment defaults to count/8 clamped to 4..1024 when +0x10 is zero.

| Entry | Role | Listed rel32 sites (first caller) | Sample slot |
|---|---|---|---|
| L27024 | Separate counted walk, call supplied function on successive receivers at supplied stride, skip if count minus one has sign bit set | 10 (L13174) | - |
| L27025 | Step 16, capacity becomes max(request, capacity plus increment) on reallocation | 12 (433390) | - |
| L27026 | Install L11778, free nonnull +0x4, install L00575 | 1 (L27027) | - |
| L27028 | Step 4, same capacity rule | 18 (433390) | - |
| L27027 | Run L27026, then delete self on bit 0 | 0 | L11778+0x4 |

Sites are five-byte calls and jumps in the first listing block of 7,607 registry entries. The slot column covers 196 selected dwords. A 0 and a dash do not show that no call or stored address exists.

**Confidence.** Allocation and copy lengths distinguish the strides. The independent walker takes a stride parameter and calls a register.

**Unknown.** Record contents and the callback chosen at each call site.

## What a worn thing does to the value of a human (EXP-0830)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-453 | First game: what a human wears does not change what killing him pays. Only a price effect could, and no installed thing has one (no other store found: Medium). The value is 1% of his skill experience when made or last using an item. | High / Medium | ✔ promoted (branch candidate) | [EXP-0830](../experiments/EXP-0830-leaves-price/EXP-0830.md) |

### HERO-453

Windows of question 3 in `windows.tsv`, stores, reads and calls in `census.tsv`, the routine and the object of each in `value-operands.tsv`, the installed data in `price-effects.tsv`.

- **The bodies of the item classes.** All are read whole.

| Class | Slot `+0x38` | Slot `+0x3c` | What it does to the wearer's `+0x1c` |
|---|---|---|---|
| general item | `R0935`, use | `R0924`, a diagnostic | a use calls the wearer's slot `+0x54`, which stores the value anew |
| Armor | `R0848` | `R0851` | nothing of its own |
| Shield | `R0849` | `R0852` | nothing of its own |
| Weapon | `R0850` | `R0853` | nothing of its own |

- **The one way in.** Each putting on ends or begins with a walk over the item's effects: `R0855` adds each (slot `+0x40`), `R0854` takes each back (slot `+0x44`). Both reach `R0843` with 1 or -1. Its arm for the kind `price` adds the operand times that number to `+0x1c` (`L28139..L18680`). No other arm stores there.
- **What such an effect would do.** Worn, it changes the base of a kill's award by half its operand. A use of any item while it is worn stores the value from the skills and so drops the addition; taking the thing off then still subtracts, and the value ends below the skills' value. A human built from a row is safe: `R0656` puts his things on first and stores the value last (`L13975`).
- **No installed thing has it.** In EN and in RU `world.res` holds 266 effects in its equipment texts, none of the kind `price`, and `price=` stands in no `.res`, `.alm` or `.ini` file of either root. None of the 128 EN and 120 RU item recipes of the maps has kind 1. The maker of enchanted goods cannot draw it: all 24 weights of its row are 0 (`R1035`).
- **Other stores.** The census has 47 stores at a register plus `+0x1c` in `L23800..L25980`. On a living human act two: `L04739` (slot `+0x54`) and `L18680`. The constructor stores 0 (`L21827`), a LOAD puts back the saved word (`L28140`). The rest act on a monster from its row (`L18413`), items, effects, packs, sacks, Players, tables and timing records. The copy `L21831` serves effects and items.
- **The getter** of `+0x1c` in the Unit table, `R0979`, has no call and no jump. Its one reference is slot `+0x54` of that table (`L28141`); in the tables of Humanoid and Human `R0978` stands there, so it never reads a human.
- **The price of hiring** is another number (`MERC-PRICE-004`). The server reads PriceA and PriceB from the record of the mercenary's type in `npc.reg` (`+0x18`, `+0x1c` of the record, getters `R1800` and `R1801`), the number hired and the chapter. Neither his `+0x1c` nor what he wears enters.
- **Slot `+0x54`** has ten calls. On a human act `L13975`, his making, and `L18679`, the use of an item. The three calls in the wrappers of the Unit table do not run for him.

| Reader of a human's `+0x1c` | What it gives | Does a worn thing enter |
|---|---|---|
| `R1054`, `R0870` | experience of a kill and of a blow | only by a price effect |
| `R0400` | the xp of the Humans line of Alt+U, a report for testers (`AI-1452`) | the same |
| `L26147`, `L25310` | "Rating" in the statistics file that nothing writes (`MISSION-351`) | the same |
| `L08524` | the SAVE | the same |
| `L13578`, slot `+0x58` of Human | at the making of a group from an `.ini` section (`L28142`, `L28143`): the price limits of a random thing for his pack | no, the value was just stored from the skills |
| `L08088` | gold for a kill: a human victim is refused (`HERO-349`) | - |

- **No sum over the worn things.** The census has 21 operands on the worn slots `+0x198` on. They lie in the item bodies, the constructor and the end of a human, his SAVE (`R0954`), the sender of his things (`R0669`), two collectors (`R0981`, `R0983`), one arm of the client's messages and three routines of network objects. None adds up prices; the sum `R0937` walks a pack.

**Confidence.** High for the item bodies, the effect arm, the installed data and the readers named. Medium for "no other store or reader". Each of the 47 stores and 162 reads of the census is placed by its routine and object; those outside the bodies read here rest on the instruction and the registry's line. Three reads are not classified (`L28144`, `L28145`, `L28146`); two of them use the field as an address, not as a number. An operand with an index, a block copy, a call through a register, and the client's code outside `L23800..L25980` were not searched. The effect of a price effect on play is read, not run.

**Unknown.** Nothing the question asks.

**Amends.** `HERO-216`, `HERO-268`, `MISSION-351`. **Extends.** `ITEM-EFFARM-146`, `ITEM-EFFSHIP-149`, `SHOP-163`, `HERO-209`, `AI-1452`.

## A worn addition to a weapon skill (EXP-0837)

| ID | Claim | Confidence | Status | Evidence |
|---|---|---|---|---|
| HERO-459 | ROM1: what a worn thing adds to a fighter's weapon skill stands once in the skill he fights with, at most 100 in all, after putting on, taking off, a gain, a mission start and a LOAD. A man made from a row with such gear: HERO-460. | High / Medium | ✔ promoted (branch candidate) | [EXP-0837](../experiments/EXP-0837-mage-skill-swap/) |
| HERO-460 | ROM1: a person made from a Humans row whose own things add to a weapon skill has the addition twice, and keeps one copy when the thing is off. One shipped row: M71_HorseLancers, pike 45 and a ring of 15, comes to 75 (in play: Medium). | High / Medium | ✔ promoted (branch candidate) | [EXP-0837](../experiments/EXP-0837-mage-skill-swap/) |

### HERO-459

Three words per skill, i = 1 to 5 (blade, axe, bludgeon, pike, shooting): live `actor+0xa8+2i`, base `+0x116+2i`, modifier `+0xe8+2i`.

| Event | Stores | Times |
|---|---|---|
| put on | the effect's arm adds to the modifier (`R0565`, +1), then a derive (`L04870..L06977`) | 1 |
| take off | the same arm with -1 (`R1004`), then a derive | 0 |
| derive `R0280` | live = base (`L22708..L22709`), live = min(100, live + modifier) (`L03933..L22877`), then 0 to 100 (`L03934..L22878`) | 1 |
| experience without a level, `R0810` | live = base (`L22879..L22880`), then the tail adds the modifier, at most 100 (`L22881..L04471`) | 1 |
| experience with a level | live + 1, base = live, a derive, and a jump past the tail (`L04468..L17657`) | 1 |
| school, loss at a death | base only (`R0838`, `R0825`), then a derive | 1 |
| mission start | the person kept in memory (`PARTY-PERSIST-014`, Medium), or read from the packed graph as at a LOAD and derived (`R1378`, the call at `L17245`; `PARTY-CARRY-005`). Neither way puts a thing on. Then the start order derives every unit of the player (`L08635..L14420`, `UNIT-1005`) | 1 |
| LOAD | the three blocks come back as raw bytes (`R0210`), the worn things by reference (`R0954`); nothing is put on and nothing is derived | as saved |

- The arms 27 to 31 of `R0843` add only for a fighter (`R0859`).
- Readers in a fight. The derive takes the live word of the worn weapon's skill, index `+0xb6`, and adds 3 times it to the to-hit word `+0xa6` and a fifth of it to the damage byte `+0xb4` (`L08263..L04179`). The blow reads those two. Experience without a level does not renew them.
- Census of the three words (`census.tsv`). Two routines load a modifier and store a live word: the derive and the gain of experience. Each begins from the base. The other stores: the two row loaders, the class skills of creatures `R0184`, the hero maker, the maker of a temporary caster `R0914`, the school, the loss at a death, and the placement.
- The placement `R0151` writes a nonzero skill byte of the map over the live word after its derive (`L12755`), with no addition. The next derive drops it (`UNIT-321`).
- Saves. All 242 files the original wrote were read; they hold 4,376 records of persons. 7 have a modifier that is not 0. In 2 files a companion holds axe 13 with base 9 and modifier 4: once. In the other 5 the live word is 100, which once and twice both give. No file disagrees (`saved1.tsv`).

**Confidence.** High for the stores and their order in the named routines. A second sum over a live word that already holds the modifier would refute it; the census shows none. Medium that no other routine stores the live word: a pointer formed elsewhere and a block copy are outside the census. Medium for the way a person takes to the next mission; each way read gives once.

**Unknown.** Nothing the question asks.

**Extends.** `HERO-SKILLUP-073`, `ITEM-EFFARM-146`, `ITEM-EFFKEY-147`. **Builds on.** `PARTY-PERSIST-014`, `PARTY-CARRY-005`, `UNIT-1005`, `UNIT-321`.

### HERO-460

- Order in the constructor `R0656`:
  1. the row's skill goes to the live and the base word (`L03160`);
  2. the row's things are put on (`L24787..L24788`); each effect ends in a derive, so live = 45 + 15 = 60;
  3. `R0899`, called at `L04443`, stores base = live = 60 (`L28204..L22876`) and counts the experience from it;
  4. a derive (`L04444`): live = 60 + 15 = 75.
- With the ring off, live is 60: one copy stays in the base.
- A made hero does not get it. His maker zeroes the five words, sets one and calls `R0899` after that (`R0837`).
- Things that a map gives to a placed person go on after the constructor, so they count once (`UNIT-764`).
- Rows, EN = RU (`rows.tsv`): 78 Humans rows have a thing with an effect, and one has an effect on a skill: `M71_HorseLancers` (row 191, id 500) with a ring of pike 15. The id stands on no campaign map. The EN network map `beast.alm` has 2; no RU map has one.

**Confidence.** High for the order of the stores and for the rows. Medium for 75 in play: it is the sum by this order, no such man was read in a run or a save.

**Unknown.** Run: EN, `beast.alm`, read `+0xb0`, `+0x11e` and `+0xf0` of a unit made from id 500.

**Amends.** `UNIT-352`: the base words are those of the row only when the row's own things add to no skill. **Extends.** `UNIT-764`.
